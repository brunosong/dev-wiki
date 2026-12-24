---
tags:
  - DataBase
  - 락
  - 배치
  - 스케줄러
---

# ShedLock으로 스케줄러 중복 실행 막기

> 관련 문서: [[코난테크놀로지 - 면접 준비 (11-03)]], [[넥스트증권 - 기본기 질문 대응 정리]], [[01 GA 잡코리아 (구인구직 플랫폼)]]
> 같이 볼 문서: [[PostgreSQL 어드바이저리 락으로 스케줄러 한 대만 돌리기]], [[동시 조회에서 로우 선점하기]]

서버를 여러 대 띄우면 `@Scheduled` 작업이 서버마다 같은 시각에 돌아서 같은 배치가 중복 실행됩니다. ShedLock은 공용 DB에 락 행을 두고 먼저 잡은 서버만 실행하게 하는 스프링용 라이브러리입니다. 이 글은 ShedLock의 동작 원리와 설정, 한계, 그리고 Redis 캐시 스탬피드 락과의 차이를 정리합니다.

예제는 큰 서비스를 가정합니다. 같은 애플리케이션이 쿠버네티스 파드 수십 대로 떠 있고, 그 안에 "새벽 2시 정산 마감", "10분마다 만료 쿠폰 정리" 같은 작업이 `@Scheduled`로 들어 있습니다.

이 글에서는 다음을 다룹니다.

1. 왜 필요한가
2. 동작 원리
3. 설정과 코드
4. 한계
5. 캐시 스탬피드 락과 비교
6. 직접 해 보기 (세션 두 개로 락 다투기)

> [!info] 미리 알아둘 용어
> - `@Scheduled`: 스프링에서 정해진 시각이나 주기로 메서드를 실행하는 어노테이션입니다. 서버마다 따로 돕니다.
> - LockProvider: ShedLock이 락을 저장할 곳을 정하는 객체입니다. JDBC, Mongo, Redis 등이 있습니다.
> - `lockAtMostFor`: 락을 최대 얼마나 쥐는지입니다.
> - `lockAtLeastFor`: 작업이 빨리 끝나도 최소 얼마나 쥐는지입니다.
> - 캐시 스탬피드: 캐시가 만료된 순간 많은 요청이 한꺼번에 DB로 몰리는 현상입니다.
> - 시계 차이(clock skew): 서버마다 운영체제 시계가 조금씩 다른 것입니다. NTP로 맞춰도 몇 밀리초에서 몇 초까지 어긋날 수 있습니다.

---

## 1. 왜 필요한가

같은 애플리케이션을 서버 2대에 띄우면, 두 서버의 스케줄러가 각자 새벽 2시에 같은 배치를 실행합니다. 같은 데이터를 두 번 처리하거나, 두 작업이 서로의 결과를 덮어쓰게 됩니다.

흔한 임시방편은 환경변수로 특정 서버에서만 스케줄러를 켜는 것입니다. 이러면 그 서버가 죽었을 때 배치가 아예 돌지 않고, 어느 서버에서 도는지 다른 사람이 알기 어렵습니다.

ShedLock을 쓰면 모든 서버에서 스케줄러를 켜 두고, 실행 직전에 공용 DB의 락을 다투게 합니다. 잡은 서버만 실행하고, 못 잡은 서버는 그 회차를 건너뜁니다. 한 서버가 죽어도 다음 회차에는 다른 서버가 잡습니다.

### 예제: 락이 없을 때 정산 마감이 두 번 돌면

정산 마감 작업이 "어제 주문을 모아 판매자별 정산 행을 INSERT"한다고 해 봅니다.

| 시각 | 서버 A | 서버 B | 결과 |
| --- | --- | --- | --- |
| 02:00:00 | 어제 주문 합계 계산 시작 | 어제 주문 합계 계산 시작 | 둘 다 같은 주문을 읽음 |
| 02:00:05 | 판매자 7번 정산 100만 원 INSERT | | |
| 02:00:06 | | 판매자 7번 정산 100만 원 INSERT | 정산 행이 두 줄, 200만 원 지급 대상 |

`(seller_id, settle_date)`에 유니크 키가 있으면 B의 INSERT가 실패해 돈은 지켜집니다. 하지만 B 쪽 배치는 에러로 끝나고 알람이 울립니다. 유니크 키는 마지막 방어선으로 두고, 애초에 한 대만 돌게 하는 장치가 ShedLock입니다.

---

## 2. 동작 원리

DB에 테이블 하나를 만듭니다.

```sql
CREATE TABLE shedlock (
    name       VARCHAR(64)  PRIMARY KEY,  -- 작업 이름
    lock_until TIMESTAMP    NOT NULL,     -- 이 시각까지 잠김
    locked_at  TIMESTAMP    NOT NULL,
    locked_by  VARCHAR(255) NOT NULL      -- 잡은 서버
);
```

MySQL에서는 `TIMESTAMP`를 그냥 쓰면 초 단위로 잘립니다. ShedLock 문서도 MySQL에는 `TIMESTAMP(3)`(밀리초까지)을 쓰라고 안내합니다.

```sql
-- MySQL
CREATE TABLE shedlock (
    name       VARCHAR(64)  NOT NULL,
    lock_until TIMESTAMP(3) NOT NULL,
    locked_at  TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    locked_by  VARCHAR(255) NOT NULL,
    PRIMARY KEY (name)
);
```

작업 시간이 되면 각 서버는 대략 이런 UPDATE를 날립니다.

```sql
UPDATE shedlock
SET lock_until = 지금 + lockAtMostFor, locked_at = 지금, locked_by = '서버A'
WHERE name = 'lessonSync' AND lock_until <= 지금;
```

DB는 같은 행에 대한 UPDATE를 한 번에 하나씩 처리합니다. 바뀐 행이 1이면 락을 잡은 것이고 작업을 실행합니다. 0이면 다른 서버가 이미 잡은 것이고 건너뜁니다.

조금 더 정확히 말하면, 두 UPDATE가 같은 행을 동시에 건드리면 뒤의 UPDATE는 앞의 UPDATE가 커밋될 때까지 행 락을 기다립니다. 앞이 커밋되면 뒤의 UPDATE는 바뀐 최신 값으로 `lock_until <= 지금`을 다시 따지고, 이미 미래 시각으로 바뀌었으니 0건이 됩니다. ShedLock은 이 UPDATE를 자동 커밋으로 날리니 기다리는 시간은 아주 짧습니다.

행이 아직 없으면 먼저 INSERT를 시도합니다. 두 서버가 동시에 INSERT하면 한쪽은 PK 중복으로 실패하고, 그쪽이 집니다.

작업이 끝나면 `lock_until`을 "지금"과 "locked_at + lockAtLeastFor" 중 늦은 쪽으로 바꿔 락을 풉니다.

새 기술이 아니라 "DB 행 하나를 조건부 UPDATE로 먼저 바꾼 쪽이 이긴다"는 방식입니다.

### 예제: 표가 어떻게 바뀌나

설정은 `lockAtMostFor = 30분`, `lockAtLeastFor = 1분`, 작업은 매일 02:00에 돌고 실제로 5분 걸린다고 해 봅니다.

어제 실행이 끝난 뒤의 표입니다.

| name | lock_until | locked_at | locked_by |
| --- | --- | --- | --- |
| lessonSync | 12-03 02:05:00 | 12-03 02:00:00 | pod-b |

오늘 02:00:00에 서버 A가 이깁니다.

| name | lock_until | locked_at | locked_by |
| --- | --- | --- | --- |
| lessonSync | 12-04 02:30:00 | 12-04 02:00:00 | pod-a |

`lock_until`이 "지금 + 30분"이 되었습니다. 이 사이에 다른 서버의 UPDATE는 `lock_until <= 지금`에 걸리지 않아 0건입니다.

02:05:00에 작업이 끝납니다. "지금(02:05)"과 "locked_at + 1분(02:01)" 중 늦은 쪽인 02:05로 풉니다.

| name | lock_until | locked_at | locked_by |
| --- | --- | --- | --- |
| lessonSync | 12-04 02:05:00 | 12-04 02:00:00 | pod-a |

작업이 10초 만에 끝났다면 "지금(02:00:10)"과 "02:01:00" 중 늦은 02:01:00으로 풉니다. 02:01 전까지는 다른 서버가 잡지 못합니다. 이게 `lockAtLeastFor`의 효과입니다.

---

## 3. 설정과 코드

의존성은 두 개입니다. 버전은 쓰는 스프링 부트 버전에 맞춰 ShedLock 문서에서 확인합니다.

```groovy
implementation "net.javacrumbs.shedlock:shedlock-spring:<버전>"
implementation "net.javacrumbs.shedlock:shedlock-provider-jdbc-template:<버전>"
```

```java
@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "PT30M")
public class SchedulerConfig {

    @Bean
    public LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(
            JdbcTemplateLockProvider.Configuration.builder()
                .withJdbcTemplate(new JdbcTemplate(dataSource))
                .usingDbTime()   // 서버 시계 말고 DB 시계 기준
                .build());
    }
}

@Component
public class LessonSyncJob {

    @Scheduled(cron = "0 0 2 * * *")
    @SchedulerLock(name = "lessonSync", lockAtMostFor = "PT30M", lockAtLeastFor = "PT1M")
    public void run() {
        // 배치 본문
    }
}
```

`lockAtMostFor`는 실행하던 서버가 죽어서 락을 못 풀었을 때를 위한 값입니다. 이 시간이 지나면 락이 저절로 풀려서 다음 회차가 막히지 않습니다.

`lockAtLeastFor`는 작업이 1초 만에 끝났을 때를 위한 값입니다. 락이 바로 풀리면, 시계가 조금 늦은 다른 서버가 그제야 같은 회차를 실행할 수 있습니다. 최소 1분은 쥐고 있어서 이걸 막습니다.

`usingDbTime()`은 서버마다 시계가 다를 때 판단이 어긋나지 않게, 시각 비교를 DB 시계로 합니다. 이걸 켜면 위 UPDATE의 "지금"이 자바에서 넘긴 값이 아니라 DB의 현재 시각 함수로 바뀝니다.

`@EnableSchedulerLock`의 `defaultLockAtMostFor`는 꼭 적어야 하는 값입니다. `@SchedulerLock`에 `lockAtMostFor`를 안 적은 작업은 이 값을 씁니다.

### 예제: usingDbTime을 켜도 lockAtLeastFor가 필요한 이유

`usingDbTime()`이 바꾸는 것은 "락이 풀렸는지 비교하는 시계"뿐입니다. "언제 작업을 시작할지"는 여전히 각 서버의 시계와 스케줄러가 정합니다.

조건: `usingDbTime()` 켬, `lockAtLeastFor` 없음, 작업은 0.5초 걸림. 서버 B의 시계가 실제보다 2초 늦습니다. 아래 시각은 DB 시계(실제 시각)입니다.

| 실제 시각 | 서버 A (시계 정확) | 서버 B (2초 늦음) | shedlock.lock_until |
| --- | --- | --- | --- |
| 02:00:00.0 | 02:00 트리거, 락 잡음 | B 시계로는 01:59:58 | 02:30:00.0 |
| 02:00:00.5 | 작업 끝, 락 풂 | | 02:00:00.5 |
| 02:00:02.0 | | B 시계로 02:00, 트리거. `02:00:00.5 <= 02:00:02.0`이라 락 잡음 | 02:30:02.0 |
| 02:00:02.5 | | 같은 회차를 한 번 더 실행하고 끝 | |

`lockAtLeastFor = 1분`이면 A가 02:01:00까지 쥐고 있으니 B의 UPDATE는 0건이 되고 건너뜁니다.

시계 차이가 없어도 같은 일이 생깁니다. 스프링 부트의 기본 스케줄러는 스레드가 1개(`spring.task.scheduling.pool.size` 기본값 1)라서, 앞의 다른 작업이 오래 걸리면 이 작업의 시작이 늦어집니다. 서버 B만 몇 초 늦게 시작하면 위 표와 같은 그림이 됩니다. 그래서 `lockAtLeastFor`는 "서버 간 시계 차이 + 시작이 늦어질 수 있는 시간"보다 넉넉하게 잡습니다.

### 예제: 프록시를 거치지 않으면 락이 안 걸린다

`@SchedulerLock`은 기본으로 스프링 AOP 프록시가 메서드 호출을 가로채서 동작합니다. 같은 클래스 안에서 자기 메서드를 부르면 프록시를 안 거치니 락이 걸리지 않습니다.

```java
@Component
public class CouponJob {

    @Scheduled(cron = "0 */10 * * * *")
    public void schedule() {
        expire();            // 같은 객체 안에서 직접 호출: 락이 안 걸림
    }

    @SchedulerLock(name = "couponExpire", lockAtMostFor = "PT9M")
    public void expire() {
        // ...
    }
}
```

`@Scheduled`와 `@SchedulerLock`을 같은 메서드에 붙이거나, 락이 붙은 메서드를 다른 빈으로 빼서 부릅니다. 락이 정말 걸렸는지는 작업 안에서 `LockAssert.assertLocked()`로 확인할 수 있습니다. 락 없이 불리면 예외가 납니다.

---

## 4. 한계

- 못 잡은 서버는 그 회차를 건너뜁니다. 작업을 나눠 처리하거나 줄을 세우는 도구가 아니라, 동시에 둘이 돌지 않게 막는 것뿐입니다.
- 작업이 `lockAtMostFor`보다 오래 걸리면 아직 도는 중에 락이 풀려 다른 서버가 또 실행합니다. 최대 잠금 시간은 가장 오래 걸렸던 실행보다 넉넉하게 잡습니다.
- 락을 잡고 실행하는 것까지만 보장합니다. 실패한 회차를 다시 돌리거나 어디까지 처리했는지 기록하는 일은 하지 않습니다. 그게 필요하면 Spring Batch의 JobRepository 같은 실행 기록이 따로 있어야 합니다.
- 서버가 죽었을 때 그 회차는 다시 돌지 않습니다. `lockAtMostFor`가 지나 락이 풀려도, 하루 한 번 도는 작업이라면 다음 실행은 내일 02:00입니다. 오늘 회차를 누가 대신 돌려 주지는 않습니다.

### 예제: lockAtMostFor보다 오래 걸리면

조건: 10분마다 도는 쿠폰 만료 작업, `lockAtMostFor = 15분`. 평소에는 3분이면 끝나는데, 오늘은 DB가 느려서 25분 걸립니다.

| 시각 | 서버 A | 서버 B | lock_until |
| --- | --- | --- | --- |
| 02:00 | 락 잡고 시작 | | 02:15 |
| 02:10 | 아직 도는 중 | 트리거. `02:15 <= 02:10` 아님, 건너뜀 | 02:15 |
| 02:15 | 아직 도는 중 | | 02:15 (여기서 사실상 풀림) |
| 02:20 | 아직 도는 중 | 트리거. `02:15 <= 02:20`, 락 잡고 시작 | 02:35 |
| 02:20~02:25 | 계속 실행 | 같이 실행 | 두 대가 같은 쿠폰을 동시에 만료 처리 |
| 02:25 | 끝. 락을 푸는 UPDATE를 날림 | | 아래 설명 |

마지막 줄도 조심할 부분입니다. A가 끝나면서 락을 푸는 UPDATE를 날리는데, 이 시점의 락 주인은 B입니다. 이때 B의 락까지 같이 풀리는지는 ShedLock 버전과 프로바이더 구현에 따라 확인이 필요합니다.

해법은 셋입니다.

1. `lockAtMostFor`를 가장 오래 걸린 실행보다 넉넉하게 잡습니다. 단, 서버가 죽었을 때 그만큼 아무도 못 돌리니 무작정 늘리지는 않습니다.
2. `KeepAliveLockProvider`로 감싸서, 작업이 도는 동안 락 시간을 주기적으로 늘립니다. 서버가 죽으면 늘리기도 멈추니 락은 결국 풀립니다.
3. 작업 자체를 멱등하게 만듭니다. "만료일이 지났고 아직 ACTIVE인 쿠폰만 EXPIRED로" 같은 조건부 UPDATE면 두 대가 겹쳐도 결과가 같습니다.

```java
@Bean
public LockProvider lockProvider(DataSource dataSource) {
    JdbcTemplateLockProvider jdbc = new JdbcTemplateLockProvider(
        JdbcTemplateLockProvider.Configuration.builder()
            .withJdbcTemplate(new JdbcTemplate(dataSource))
            .usingDbTime()
            .build());
    // 작업이 도는 동안 lockAtMostFor를 주기적으로 연장합니다 (생성자 모양은 버전별로 확인 필요)
    return new KeepAliveLockProvider(jdbc, Executors.newSingleThreadScheduledExecutor());
}
```

---

## 5. 캐시 스탬피드 락과 비교

Redis로 캐시 스탬피드를 막을 때 쓰는 락과 원리는 같습니다. 둘 다 공용 저장소에서 원자적으로 먼저 잡은 하나만 일하게 하고, 잡은 쪽이 죽어도 풀리도록 만료 시간을 둡니다.

|          | 캐시 스탬피드 락(Redis)                   | ShedLock(JDBC)                                 |
| -------- | ---------------------------------- | ---------------------------------------------- |
| 먼저 잡기    | `SET lock:lesson:42 토큰 NX PX 3000` | `UPDATE ... WHERE name=? AND lock_until <= 지금` |
| 잡았는지 판단  | 응답이 OK면 잡음                         | 바뀐 행이 1이면 잡음                                   |
| 죽었을 때 대비 | PX 만료 시간                           | `lockAtMostFor`                                |
| 못 잡은 쪽   | 기다렸다가 캐시를 다시 읽거나 옛 값을 받음           | 그 회차를 건너뜀                                      |
| 락 쥐는 시간  | DB 한 번 읽는 동안, 보통 몇 초               | 배치가 도는 내내, 몇 분에서 몇십 분                          |

ShedLock에도 Redis용 LockProvider가 있고, 내부에서 Redis의 `SET NX`류 명령으로 락을 잡습니다. 저장소만 바꾼 같은 방식입니다.

가장 큰 차이는 못 잡은 쪽입니다. 캐시 스탬피드에서는 요청 1,000개 중 999개를 버리면 안 되므로, 락을 잡은 하나가 채운 결과를 모두가 받아야 합니다. ShedLock에서는 이번 회차 작업이 한 번만 실행되면 되므로, 못 잡은 서버는 할 일이 없습니다.

캐시 스탬피드는 락 말고도 막는 방법이 있습니다. 만료 시간에 무작위 값을 더해 한꺼번에 만료되지 않게 하거나(TTL jitter), 만료 직전에 확률적으로 미리 채우거나, 옛 값을 돌려주면서 뒤에서 새로 채우는 방법입니다. 이 셋은 락을 쓰지 않으니 ShedLock과는 관계가 없습니다.

### 예제: 두 락을 자바로 나란히 놓기

```java
// 캐시 스탬피드 락: 못 잡으면 잠깐 기다렸다 캐시를 다시 읽는다
public Lesson getLesson(long id) throws InterruptedException {
    String cacheKey = "lesson:" + id;
    Lesson cached = cache.get(cacheKey);
    if (cached != null) {
        return cached;
    }
    String token = UUID.randomUUID().toString();
    Boolean locked = redis.opsForValue()
            .setIfAbsent("lock:" + cacheKey, token, Duration.ofSeconds(3));   // SET NX PX 3000
    if (Boolean.TRUE.equals(locked)) {
        try {
            Lesson fresh = lessonRepository.findById(id).orElseThrow();
            cache.put(cacheKey, fresh);
            return fresh;
        } finally {
            releaseIfOwner("lock:" + cacheKey, token);   // 내 토큰일 때만 지운다 (Lua 스크립트)
        }
    }
    Thread.sleep(50);                 // 못 잡은 쪽: 기다렸다가
    return getLesson(id);             // 다시 캐시부터 본다 (실제로는 재시도 횟수 제한을 둔다)
}

// ShedLock: 못 잡으면 메서드 자체가 실행되지 않는다
@Scheduled(cron = "0 0 2 * * *")
@SchedulerLock(name = "lessonSync", lockAtMostFor = "PT30M", lockAtLeastFor = "PT1M")
public void syncLessons() {
    // 잡은 서버 한 대만 여기까지 들어온다
}
```

Redis 쪽은 락을 풀 때 "내 토큰일 때만 지운다"를 꼭 지킵니다. 내 락이 만료된 뒤 다른 요청이 잡은 락을 내가 지워 버리는 일을 막기 위해서입니다. ShedLock의 4장 예제에서 본 "끝난 A가 B의 락을 건드리는" 문제와 같은 종류입니다.

---

## 6. 직접 해 보기 (세션 두 개로 락 다투기)

ShedLock이 날리는 SQL을 손으로 날려 보면 원리가 바로 보입니다. MySQL 8 기준이고, 터미널 두 개를 열어 각각 서버 A, 서버 B라고 생각합니다.

```sql
-- 준비 (아무 쪽에서나)
CREATE TABLE shedlock (
    name       VARCHAR(64)  NOT NULL PRIMARY KEY,
    lock_until TIMESTAMP(3) NOT NULL,
    locked_at  TIMESTAMP(3) NOT NULL,
    locked_by  VARCHAR(255) NOT NULL
);
INSERT INTO shedlock VALUES ('lessonSync', NOW(3), NOW(3), 'init');
```

실습 1. 동시에 UPDATE하면 한쪽만 1건

두 세션 다 자동 커밋을 끄고 시작합니다. 앞 UPDATE가 커밋되기 전에 뒤 UPDATE가 들어오는 순간을 손으로 만들기 위해서입니다.

| 순서 | 세션 A | 세션 B | 결과 |
| --- | --- | --- | --- |
| 1 | `SET autocommit = 0;` | `SET autocommit = 0;` | |
| 2 | `UPDATE shedlock SET lock_until = NOW(3) + INTERVAL 30 MINUTE, locked_at = NOW(3), locked_by = 'A' WHERE name = 'lessonSync' AND lock_until <= NOW(3);` | | A: Rows matched 1, Changed 1 |
| 3 | | 같은 UPDATE, `locked_by = 'B'` | B는 멈춰서 기다림 (A가 행 락을 쥠) |
| 4 | `COMMIT;` | | |
| 5 | | (기다리던 UPDATE가 끝남) | B: Rows matched 0, Changed 0 |
| 6 | | `COMMIT;` | 표에는 locked_by = 'A' |

B는 A가 커밋한 최신 행으로 `lock_until <= NOW(3)`을 다시 따졌고, 30분 뒤 시각이라 걸리지 않았습니다. 이 "0건"을 보고 ShedLock은 이번 회차를 건너뜁니다.

실습 2. 풀고 다시 잡기

```sql
-- A: 작업 끝, lockAtLeastFor = 0이라고 보고 지금으로 풂
UPDATE shedlock SET lock_until = NOW(3) WHERE name = 'lessonSync';
COMMIT;

-- B: 다시 시도하면 이번엔 1건
UPDATE shedlock SET lock_until = NOW(3) + INTERVAL 30 MINUTE, locked_at = NOW(3), locked_by = 'B'
WHERE name = 'lessonSync' AND lock_until <= NOW(3);
COMMIT;
```

실습 3. 서버가 죽은 것처럼 하기

```sql
-- A가 잡은 상태에서, 죽어서 못 푼 것처럼 lock_until을 1분 뒤로만 바꿔 둡니다
UPDATE shedlock SET lock_until = NOW(3) + INTERVAL 1 MINUTE, locked_by = 'A' WHERE name = 'lessonSync';
COMMIT;

-- B: 바로 시도하면 0건, 1분 뒤에 시도하면 1건
```

1분 대신 30분이 `lockAtMostFor`입니다. 서버가 죽으면 그 시간만큼은 아무도 못 잡는다는 것이 손으로 보입니다. [[PostgreSQL 어드바이저리 락으로 스케줄러 한 대만 돌리기]]의 세션 락은 연결이 끊기면 바로 풀리는 것과 비교해 볼 만합니다.

---

## 정리

- 서버가 여러 대면 `@Scheduled` 작업이 서버마다 돌아서 중복 실행됩니다.
- ShedLock은 공용 DB의 락 행을 조건부 UPDATE로 먼저 바꾼 서버만 실행하게 합니다. 못 잡은 서버는 그 회차를 건너뜁니다.
- `lockAtMostFor`는 서버가 죽어도 락이 풀리게, `lockAtLeastFor`는 빨리 끝난 작업이 다른 서버에서 또 돌지 않게 하는 값입니다.
- `usingDbTime()`은 락 비교를 DB 시계로 하게 할 뿐, 작업 시작 시각은 여전히 각 서버 시계입니다. 그래서 `lockAtLeastFor`는 그대로 필요합니다.
- 작업이 `lockAtMostFor`보다 길면 중복 실행되고, 재시도나 진행 기록은 해 주지 않습니다. 길어질 수 있는 작업은 `KeepAliveLockProvider`와 멱등한 작업으로 대비합니다.
- `@SchedulerLock`은 프록시로 동작하니 같은 클래스 안에서 직접 부르면 락이 안 걸립니다.
- Redis 캐시 스탬피드 락과 원리는 같고, 못 잡은 쪽이 결과를 기다리느냐 건너뛰느냐가 다릅니다.

> [!quote] 한 줄 요약
> ShedLock은 공용 DB의 락 행을 먼저 바꾼 서버만 스케줄 작업을 실행하게 하고, 나머지는 그 회차를 건너뛰게 합니다.

외울 골격

- 서버마다 스케줄러, 같은 시각에 중복
- shedlock 테이블, 조건부 UPDATE, 바뀐 행 1이면 실행
- lockAtMostFor는 죽었을 때, lockAtLeastFor는 빨리 끝났을 때, usingDbTime
- usingDbTime은 비교만 DB 시계, 시작은 서버 시계
- 건너뛸 뿐, 재시도와 진행 기록은 없음, 넘치면 KeepAlive
- 같은 클래스 안 호출은 락 없음
- 스탬피드 락과 같은 원리, 못 잡은 쪽은 기다림 대 건너뜀

> [!question]- 환경변수로 한 서버에서만 스케줄러를 켜는 방식의 문제는 무엇인가요?
> 그 서버가 죽으면 배치가 아예 돌지 않고, 어느 서버에서 도는지 다른 사람이 알기 어렵습니다.

> [!question]- 두 서버가 동시에 락을 잡으려 하면 어떻게 하나만 이기나요?
> `lock_until <= 지금` 조건으로 같은 행을 UPDATE하는데, DB가 같은 행의 UPDATE를 하나씩 처리하므로 먼저 바꾼 쪽만 바뀐 행 1을 받습니다. 뒤의 UPDATE는 앞이 커밋될 때까지 기다렸다가 바뀐 값으로 조건을 다시 보고 0건이 됩니다. 행이 없을 때는 INSERT의 PK 중복으로 갈립니다.

> [!question]- 락을 잡은 서버가 작업 도중 죽으면 어떻게 되나요?
> 락이 `lockAtMostFor`가 지나면 저절로 풀려서, 다음 회차에는 다른 서버가 잡습니다. 죽은 회차를 누가 다시 돌려 주지는 않습니다.

> [!question]- lockAtLeastFor는 왜 필요한가요?
> 작업이 금방 끝나 락이 바로 풀리면, 시계가 조금 늦은 다른 서버가 같은 회차를 또 실행할 수 있기 때문입니다.

> [!question]- usingDbTime()을 켰는데도 lockAtLeastFor가 필요한 이유는요?
> `usingDbTime()`은 `lock_until` 비교만 DB 시계로 합니다. 작업을 언제 시작할지는 각 서버 시계와 스케줄러가 정하니, 2초 늦은 서버는 실제로 2초 늦게 트리거됩니다. 작업이 0.5초 만에 끝났으면 그 서버가 풀린 락을 잡고 또 돌립니다.

> [!question]- 작업이 lockAtMostFor보다 오래 걸리면 어떻게 되나요?
> 아직 도는 중에 락이 풀려서 다른 서버가 같은 작업을 또 실행합니다. 그래서 가장 오래 걸린 실행보다 넉넉하게 잡고, 길이가 들쭉날쭉하면 `KeepAliveLockProvider`로 도는 동안 락을 늘리고, 작업을 멱등하게 만듭니다.

> [!question]- `@Scheduled` 메서드 안에서 같은 클래스의 `@SchedulerLock` 메서드를 불렀더니 두 서버에서 다 돌았습니다. 왜 그럴까요?
> `@SchedulerLock`은 스프링 AOP 프록시가 호출을 가로채서 동작합니다. 같은 객체 안에서 부르면 프록시를 안 거쳐서 락이 걸리지 않습니다. 같은 메서드에 붙이거나 다른 빈으로 뺍니다.

> [!question]- Redis 캐시 스탬피드 락과 무엇이 다른가요?
> 원리는 같지만, 스탬피드에서는 못 잡은 요청이 기다렸다가 채워진 캐시나 옛 값을 받고, ShedLock에서는 못 잡은 서버가 그 회차를 건너뜁니다.
