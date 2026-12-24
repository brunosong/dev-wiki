---
tags:
  - DataBase
  - PostgreSQL
  - 락
  - 스케줄러
  - 아웃박스
---

# PostgreSQL 어드바이저리 락으로 스케줄러 한 대만 돌리기

> 어디서 썼나: [[02 데이터 이관 시스템 (창작 포트폴리오)]]의 아웃박스 발행 스케줄러 (2026-11-16)
> 같이 볼 문서: [[ShedLock으로 스케줄러 중복 실행 막기]], [[동시 조회에서 로우 선점하기]]

서버를 여러 대 띄우면 `@Scheduled` 작업이 서버마다 돕니다. 어드바이저리 락(advisory lock)은 PostgreSQL이 빌려주는 "번호표 열쇠"입니다. 먼저 열쇠를 집은 서버만 일하고, 나머지는 그 회차를 건너뛰게 할 수 있습니다. 이 글은 이 열쇠가 무엇이고 어떻게 동작하는지, 우리 코드에서 어떻게 썼는지, 그리고 ShedLock이나 SKIP LOCKED와 무엇이 다른지를 처음부터 정리합니다.

이 글에서는 다음을 다룹니다.

1. 왜 필요했나 (아웃박스 스케줄러가 두 대일 때)
2. 락의 기초: 누가 쥐고, 언제 풀리나
3. 세션과 커넥션: 이 락을 이해하는 열쇠
4. 어드바이저리 락 함수들
5. 키는 숫자 하나다
6. 꼭 알아야 할 성질 다섯 가지
7. 직접 해 보기 (psql 두 개로 실습)
8. 우리 코드 한 줄씩 읽기
9. 다른 방법과 비교 (ShedLock, SKIP LOCKED, 트랜잭션 락, k8s 리더 선출)
10. 함정

> [!info] 미리 알아둘 용어
> - **락(lock)**: "지금 내가 쓰는 중"이라는 표시. 다른 쪽은 그동안 기다리거나 포기합니다.
> - **세션(session)**: DB와 연결된 대화 하나. JDBC에서는 **커넥션 하나 = 세션 하나**입니다.
> - **커넥션 풀**: 커넥션을 미리 여러 개 열어 두고 빌려 쓰고 돌려주는 곳. 스프링 부트는 HikariCP가 기본이고 기본 크기는 10입니다.
> - **트랜잭션**: `BEGIN`부터 `COMMIT`/`ROLLBACK`까지 한 덩어리로 처리되는 작업.
> - **아웃박스(outbox)**: 보낼 메시지를 DB 표에 먼저 적어 두고, 스케줄러가 꺼내 Kafka로 보내는 방식. [[Transactional outbox Pattern]]
> - **재진입(reentrant)**: 이미 쥔 락을 같은 주인이 또 잡아도 막히지 않는 성질.

---

## 1. 왜 필요했나

배포 시스템은 "청크를 대상에 반영하라"는 명령을 아웃박스 표(`deployment_outbox`)에 먼저 적습니다. 스케줄러가 1초마다 `STARTED` 행을 `seq` 순서로 100개씩 꺼내 Kafka로 보내고, 보낸 행은 `COMPLETED`로 바꿉니다.

서버가 한 대면 문제가 없습니다. 두 대가 되면 이런 일이 생깁니다.

```
시각   서버 A                         서버 B
0.0s   STARTED 행 읽음: 1,2,3          STARTED 행 읽음: 1,2,3   ← 같은 행을 둘 다 읽음
0.1s   행 1 보냄                       행 1 보냄                 ← 같은 명령이 두 번 나감
0.2s   행 2 보내다 브로커 지연           행 2 보냄
0.3s                                  행 3 보냄                 ← 2가 끝나기 전에 3이 먼저 나갈 수 있음
```

문제는 두 가지입니다.

1. **중복**: 같은 명령이 두 번 나갑니다. 대상이 멱등하게 반영하면 데이터는 괜찮지만 쓸데없는 일입니다.
2. **순서 뒤집힘**: 이게 더 큽니다. 이 시스템에서는 같은 키(커리큘럼 × 대상)의 명령이 **반드시 순서대로** 나가야 합니다. 예를 들어 옛 배포의 명령이 새 배포의 명령보다 늦게 반영되면, 대상에 옛 내용이 덮어써집니다. 스케줄러에는 "같은 키의 앞 행을 못 보냈으면 뒤 행은 기다린다"는 규칙도 있는데, 이 규칙은 **한 서버가 그 키의 행을 모두 볼 때만** 성립합니다.

그래서 정한 것: **어느 순간이든 아웃박스를 발행하는 서버는 한 대뿐이다.** 다른 서버는 그 주기를 건너뜁니다. 그 한 대가 죽으면 다른 서버가 이어받습니다.

이것을 PostgreSQL 어드바이저리 락으로 만들었습니다.

큰 서비스에서도 같은 모양이 흔합니다. 같은 이미지로 뜬 파드 수십 대 안에 아웃박스 발행기, 만료 데이터 정리, 정산 마감처럼 "한 번에 한 곳에서만 돌아야 하는 작업"이 섞여 있습니다. 파드 수는 오토스케일로 수시로 바뀌니 "몇 번 파드에서만 켠다"는 방법은 쓸 수 없고, 다 켜 두고 그때그때 한 대를 뽑아야 합니다.

---

## 2. 락의 기초: 누가 쥐고, 언제 풀리나

락을 이해할 때는 세 가지를 물어봅니다.

| 질문 | 뜻 |
| --- | --- |
| **무엇을** 잠그나 | 행? 표? 그냥 이름표? |
| **누가** 쥐나 | 트랜잭션? 세션(커넥션)? |
| **언제** 풀리나 | 커밋할 때? 직접 풀 때? 연결이 끊길 때? |

평소에 쓰는 락과 비교하면 이렇습니다.

|          | 행 락 (`SELECT ... FOR UPDATE`) | 어드바이저리 락                              |
| -------- | ----------------------------- | ------------------------------------- |
| 무엇을      | 실제 데이터 행                      | **아무 데이터와도 상관없는 숫자 하나**               |
| 누가 쥐나    | 트랜잭션                          | 세션 또는 트랜잭션 (고를 수 있음)                  |
| 언제 풀리나   | 커밋/롤백                         | 세션 락: 직접 풀거나 연결이 끊길 때 / 트랜잭션 락: 커밋이나 롤백 |
| DB가 강제하나 | 예. 다른 쪽이 그 행을 고치려 하면 막힘       | **아니요.** 같은 숫자로 락을 잡으려는 쪽끼리만 막힘       |

마지막 줄이 핵심입니다. "advisory"는 "권고"라는 뜻입니다. DB는 이 숫자가 무슨 의미인지 모릅니다. **"42번 락을 잡은 사람만 아웃박스를 보낸다"는 것은 애플리케이션끼리 한 약속**입니다. 락을 잡지 않고 아웃박스 표를 읽는 코드가 있다면 DB는 막아 주지 않습니다.

> [!tip] 비유: 회의실 열쇠함
> DB가 열쇠함을 하나 관리합니다. 열쇠에는 번호만 적혀 있습니다. "42번 열쇠를 가진 사람만 회의실을 쓴다"는 것은 직원들끼리 정한 규칙입니다. 열쇠함은 "42번은 지금 A가 가져갔다"는 것만 기억합니다. 회의실 문을 잠그지는 않습니다.

---

## 3. 세션과 커넥션: 이 락을 이해하는 열쇠

세션 어드바이저리 락은 **세션(=커넥션)에 붙습니다.** 트랜잭션이 끝나도 풀리지 않습니다. 같은 커넥션에서 직접 풀거나, 커넥션이 끊겨야 풀립니다.

자바에서 이게 왜 까다로운지는 커넥션 풀 때문입니다.

```mermaid
flowchart LR
    subgraph 앱["서버 A (JVM)"]
        T1["스레드: 스케줄러"]
        T2["스레드: API 요청"]
        P[("HikariCP 풀<br/>커넥션 10개")]
    end
    subgraph PG["PostgreSQL"]
        S1["세션 #101"]
        S2["세션 #102"]
        S3["..."]
    end
    T1 -- 빌림 --> P
    T2 -- 빌림 --> P
    P --- S1
    P --- S2
    P --- S3
```

- 스레드가 `jdbcTemplate.query(...)`를 부를 때마다, 풀에서 **아무 커넥션이나** 빌렸다가 돌려줍니다.
- 그래서 "락 잡기"와 "락 풀기"를 따로 부르면, 둘이 **다른 커넥션**으로 갈 수 있습니다.
  - 다른 커넥션에서 풀려고 하면 PostgreSQL은 "너는 그 락을 안 쥐었다"며 풀지 않습니다(경고와 `false`).
  - 락을 쥔 커넥션은 풀로 돌아가고, 그 커넥션을 **다음에 빌린 아무 코드**가 모르는 채 락을 쥐고 있게 됩니다.

그래서 우리 코드는 **커넥션 하나를 빌려서, 그 안에서 잡고 → 일하고 → 풀고, 그다음에 돌려줍니다.** 스프링의 `JdbcTemplate.execute(ConnectionCallback)`이 "커넥션 하나를 빌려 콜백 안에서만 쓰게" 해 줍니다.

또 하나, **세션이 끊기면 락은 저절로 풀립니다.** 서버가 죽거나 네트워크가 끊겨 커넥션이 닫히면, PostgreSQL이 그 세션의 락을 모두 풉니다. 그래서 "서버 A가 락을 쥔 채 죽어도 서버 B가 이어받는다"가 공짜로 됩니다. ShedLock이 `lockAtMostFor`라는 시간을 따로 두는 것과 다른 점입니다.

단, "끊기면"은 PostgreSQL이 끊긴 것을 알아차린 순간입니다. 자바 프로세스만 죽고 서버 머신은 살아 있으면 운영체제가 연결을 바로 닫아 주니 곧바로 풀립니다. 머신 전원이 나가거나 네트워크가 갈라지면 PostgreSQL은 한동안 연결이 살아 있다고 믿습니다. 이 경우는 10절에서 다룹니다.

### 예제: 잡기와 풀기를 따로 부르면 생기는 일

아래는 흔히 처음 짜는 모양입니다. 잘못된 코드입니다.

```java
// 잘못된 예: 잡기와 풀기가 각각 풀에서 커넥션을 새로 빌린다
public void publishIfFree() {
    Boolean got = jdbcTemplate.queryForObject(
            "select pg_try_advisory_lock(?)", Boolean.class, LOCK_KEY);   // 커넥션 #1
    if (!Boolean.TRUE.equals(got)) {
        return;
    }
    try {
        publishStartedRows();
    } finally {
        jdbcTemplate.queryForObject(
                "select pg_advisory_unlock(?)", Boolean.class, LOCK_KEY); // 커넥션 #3일 수 있음
    }
}
```

서버 A의 풀에 커넥션이 #1, #2, #3 있고, 서버 B가 따로 있다고 해 봅니다.

| 순서 | 서버 A | 서버 B | 락 상태 |
| --- | --- | --- | --- |
| 1 | 커넥션 #1로 `pg_try_advisory_lock` → `true`, #1은 풀로 돌아감 | | #1이 쥠 (1번) |
| 2 | 발행 | `pg_try_advisory_lock` → `false`, 건너뜀 | #1이 쥠 |
| 3 | 커넥션 #3으로 `pg_advisory_unlock` → `false`, 서버 로그에 WARNING | | #1이 여전히 쥠 |
| 4 | 다음 주기, 마침 #1을 빌림 → `true` (재진입) | | #1이 쥠 (2번) |
| 5 | | 계속 `false` | 서버 A가 혼자 독점 |

겉보기에는 서버 A가 잘 돌고 있어서 알아채기 어렵습니다. 문제는 서버 A가 죽거나 배포로 내려갈 때 드러납니다. 그 전까지 서버 B는 한 번도 락을 잡지 못합니다. 커넥션 #1이 닫힐 때(HikariCP의 `maxLifetime` 기본값 30분이 지나 풀이 커넥션을 교체할 때 등) 비로소 풀립니다.

`ConnectionCallback`으로 바꾸면 1번과 3번이 같은 커넥션에서 일어나니 이 일이 생기지 않습니다. 8절의 코드가 그 모양입니다.

---

## 4. 어드바이저리 락 함수들

이름 규칙만 알면 외울 것이 적습니다.

```
pg_ [try_] advisory_ [xact_] lock [_shared] (키)
      │                 │               │
      │                 │               └ 붙으면 공유 락(여럿이 동시에 쥘 수 있음). 없으면 배타 락(하나만)
      │                 └ 붙으면 트랜잭션 락(커밋/롤백 때 풀림). 없으면 세션 락
      └ 붙으면 기다리지 않고 바로 true/false. 없으면 잡힐 때까지 기다림
```

| 함수 | 기다리나 | 범위 | 돌려주는 것 |
| --- | --- | --- | --- |
| `pg_advisory_lock(k)` | 잡힐 때까지 기다림 | 세션 | 없음(void) |
| `pg_try_advisory_lock(k)` | **안 기다림** | 세션 | 잡으면 `true`, 남이 쥐었으면 `false` |
| `pg_advisory_unlock(k)` | - | 세션 | 풀면 `true`, 안 쥐었으면 `false`와 경고 |
| `pg_advisory_unlock_all()` | - | 세션 | 이 세션의 세션 락을 모두 풂 |
| `pg_advisory_xact_lock(k)` | 기다림 | 트랜잭션 | 없음 |
| `pg_try_advisory_xact_lock(k)` | 안 기다림 | 트랜잭션 | `true`/`false` |

트랜잭션 락에는 unlock 함수가 없습니다. 커밋이나 롤백 때 저절로 풀리기 때문입니다.

우리는 **`pg_try_advisory_lock` + `pg_advisory_unlock`** (세션, 안 기다림, 배타)를 씁니다.
- 안 기다리는 이유: 다른 서버가 발행 중이면 기다릴 필요 없이 이번 주기를 건너뜁니다. 1초 뒤에 또 돕니다.
- 세션 락인 이유: 9절에서 설명합니다.

---

## 5. 키는 숫자 하나다

어드바이저리 락의 이름은 문자열이 아니라 **숫자**입니다. 두 가지 모양이 있습니다.

- `bigint` 하나: `pg_try_advisory_lock(1234567890123)`
- `int` 두 개: `pg_try_advisory_lock(10, 20)` (예: 앞은 "종류", 뒤는 "대상 ID")

둘은 서로 다른 열쇠입니다. `(10, 20)`과 `bigint` 키가 우연히 겹치지 않습니다.

숫자를 사람이 외우기 어려우니, 우리 코드는 **이름에서 숫자를 만듭니다.**

```java
static final String LOCK_NAME = "deployment-outbox-publisher";
static final long LOCK_KEY = LOCK_NAME.hashCode();
```

- `String.hashCode()`는 자바 명세에 계산 방법이 정해져 있습니다. 어느 JVM, 어느 서버에서 돌려도 같은 값이 나옵니다. 그래서 서버 A와 B가 같은 숫자로 다툽니다.
- 결과는 `int`(약 43억 가지)라 음수일 수도 있습니다. 상관없습니다. `bigint`로 넘깁니다.
- 다른 이름이 우연히 같은 해시가 될 수는 있습니다(충돌). 이 앱에서 락은 몇 개뿐이라 사실상 일어나지 않습니다. 걱정되면 SQL 쪽에서 `hashtext('이름')`을 쓰거나 숫자를 상수로 정해 두는 방법도 있습니다.
- 다만 `hashtext`는 PostgreSQL 문서에 나오지 않는 내부 함수라, 메이저 버전이 바뀔 때 같은 값을 낸다는 보장이 없습니다. 자바 쪽은 `hashCode()`, 운영자가 psql에서 확인할 때는 `hashtext()`처럼 섞어 쓰면 숫자가 달라 서로 다른 락이 됩니다. 큰 서비스에서 락 종류가 늘어나면 숫자를 상수 표로 정해 두는 쪽이 안전합니다.

### 예제: 키를 정하는 세 가지 방법

```java
// 1. 이름의 hashCode: 간단하지만 다른 이름과 겹칠 수 있다
static final long OUTBOX_KEY = "deployment-outbox-publisher".hashCode();   // 음수일 수도 있음

// 2. 상수 표: 사람이 번호를 관리한다. 겹치지 않는다
static final long OUTBOX_KEY_FIXED = 1001L;
static final long COUPON_EXPIRE_KEY = 1002L;

// 3. int 두 개: 앞은 "작업 종류", 뒤는 "대상 번호". 대상별로 락을 나눌 때 쓴다
static final int SETTLEMENT_TYPE = 20;
// select pg_try_advisory_lock(20, 판매자번호)  → 판매자마다 따로 잠긴다
```

3번은 10절의 "키를 나눠 처리량 늘리기"에서 다시 씁니다. 두 번째 숫자가 `int`라서 21억이 넘는 번호는 그대로 넣을 수 없습니다.

```sql
-- psql에서 확인: 같은 숫자라도 bigint 키와 int 두 개 키는 다른 락입니다
select pg_try_advisory_lock(20);        -- t
select pg_try_advisory_lock(0, 20);     -- t  (다른 세션에서 불러도 t. 서로 다른 락이라 막지 않음)
select classid, objid, objsubid from pg_locks where locktype = 'advisory';
-- 0 | 20 | 1   ← bigint 키 20
-- 0 | 20 | 2   ← int 두 개 키 (0, 20)
select pg_advisory_unlock_all();
```

---

## 6. 꼭 알아야 할 성질 다섯 가지

**① 같은 세션은 같은 락을 여러 번 잡을 수 있다 (재진입)**
세션 #101이 42번을 쥔 상태에서 또 `pg_try_advisory_lock(42)`를 부르면 `true`입니다. 대신 **잡은 횟수만큼 풀어야** 실제로 풀립니다. 두 번 잡고 한 번 풀면 여전히 쥐고 있습니다.
→ 그래서 "다시 잡히는지"로 "풀렸는지"를 확인하면 안 됩니다. 같은 커넥션이 다시 빌려지면 안 풀렸어도 `true`가 나옵니다. 우리 테스트가 `pg_locks`를 직접 세는 이유입니다.

**② 세션 락은 트랜잭션과 상관없다**
`BEGIN; select pg_advisory_lock(42); ROLLBACK;` 해도 42번은 그대로 쥐고 있습니다. 직접 풀거나 연결을 끊어야 합니다.

**③ 연결이 끊기면 모두 풀린다**
서버가 죽으면 락이 남지 않습니다. "죽은 서버가 락을 영원히 쥐고 있는" 일이 없습니다.

**④ DB는 아무것도 막지 않는다 (권고일 뿐)**
락을 잡지 않은 코드는 아웃박스 표를 마음대로 읽고 고칠 수 있습니다. 발행하는 코드가 **모두** 이 락을 거쳐야 의미가 있습니다. 우리는 스케줄러 한 곳에서만 발행하므로 그 한 곳만 감쌌습니다.

**⑤ 지금 누가 쥐었는지 볼 수 있다**
```sql
select pid, locktype, classid, objid, objsubid, granted
from pg_locks
where locktype = 'advisory';
```
- `pid`: 쥔 세션의 프로세스 번호(`select pg_backend_pid();`로 내 세션 번호를 알 수 있습니다).
- `bigint` 키는 위 32비트가 `classid`, 아래 32비트가 `objid`에 나뉘어 보이고 `objsubid`는 1입니다. `int` 두 개 키는 `classid`, `objid`에 하나씩, `objsubid`는 2입니다.
- `granted = false`인 줄은 "기다리는 중"입니다(`pg_advisory_lock`처럼 기다리는 함수를 쓴 경우).

---

## 7. 직접 해 보기 (psql 두 개로 실습)

로컬 Postgres 컨테이너(`transfer-postgres`)로 해 볼 수 있습니다. 터미널을 **두 개** 엽니다. 각각이 서로 다른 세션, 즉 서로 다른 서버라고 보고 따라갑니다.

```bash
# 터미널 A, 터미널 B 둘 다
docker exec -it transfer-postgres psql -U brunosong -d transfer
```

그 컨테이너가 없으면 빈 Postgres를 하나 띄워서 해도 같습니다.

```bash
docker run -d --name pg-lab -e POSTGRES_PASSWORD=pw -p 5432:5432 postgres:16
# 터미널 A, 터미널 B 둘 다
docker exec -it pg-lab psql -U postgres
```

**실습 1. 한쪽만 잡힌다**
```sql
-- A
select pg_backend_pid();          -- 내 세션 번호 확인 (예: 101)
select pg_try_advisory_lock(42);  -- t  ← A가 잡음

-- B
select pg_try_advisory_lock(42);  -- f  ← 바로 false. 기다리지 않음

-- 아무 쪽에서나
select pid, objid, granted from pg_locks where locktype = 'advisory';
-- pid=101(A), objid=42, granted=t 한 줄
```

**실습 2. 기다리는 버전과 비교**
```sql
-- B
select pg_advisory_lock(42);      -- 멈춰서 기다림 (커서가 안 돌아옴)

-- A
select pg_advisory_unlock(42);    -- t
-- 이 순간 B의 쿼리가 끝나고 B가 42번을 쥠
```
우리가 `try` 버전을 쓰는 이유가 보입니다. 스케줄러가 기다리면, 앞 서버가 다 보낼 때까지 스레드가 묶여 있을 뿐 얻는 게 없습니다.

기다리는 버전을 꼭 써야 하면 상한을 겁니다. 어드바이저리 락도 PostgreSQL의 일반 락이라 `lock_timeout`이 그대로 걸리고, 교착 상태(서로가 서로의 락을 기다림)도 DB가 찾아내 한쪽을 에러로 끊습니다.

```sql
-- B
set lock_timeout = '3s';
select pg_advisory_lock(42);      -- A가 쥐고 있으면 3초 뒤
-- ERROR:  canceling statement due to lock timeout
```

**실습 3. 재진입**
```sql
-- B (지금 42번을 쥔 상태)
select pg_try_advisory_lock(42);  -- t  ← 또 잡힘 (같은 세션)
select pg_advisory_unlock(42);    -- t  ← 한 번 풂
-- A
select pg_try_advisory_lock(42);  -- f  ← 아직 B가 쥐고 있음! 두 번 잡았으니 두 번 풀어야 함
-- B
select pg_advisory_unlock(42);    -- t  ← 이제 실제로 풀림
```

**실습 4. 연결이 끊기면 풀린다**
```sql
-- A
select pg_try_advisory_lock(42);  -- t
\q                                 -- A 연결 종료 (서버가 죽은 것과 같음)

-- B
select pg_try_advisory_lock(42);  -- t  ← A가 풀지 않았는데도 잡힘
```

**실습 5. 세션 락은 롤백해도 남는다 / 트랜잭션 락은 커밋하면 풀린다**

A는 실습 4에서 `\q`로 나갔으니 위의 `docker exec` 명령으로 다시 접속합니다. 그리고 실습 4에서 B가 잡은 42번이 아직 남아 있으니, 내 세션 것만 보도록 `pid`로 거릅니다.

```sql
-- A (다시 접속한 뒤)
begin;
select pg_try_advisory_lock(7);       -- 세션 락
select pg_try_advisory_xact_lock(8);  -- 트랜잭션 락
rollback;
select objid from pg_locks
where locktype = 'advisory' and pid = pg_backend_pid();
-- 7만 남아 있음. 8은 롤백과 함께 풀림
-- (pid 조건을 빼면 B가 쥔 42번도 같이 보입니다)
select pg_advisory_unlock_all();      -- 정리
```

**실습 6. 기다리는 줄 보기**
```sql
-- B (실습 4에서 잡은 42번을 아직 쥔 상태)
-- A
select pg_advisory_lock(42);          -- 멈춤

-- 새 터미널 C
select pid, objid, granted from pg_locks where locktype = 'advisory' and objid = 42;
-- B의 pid | 42 | t   ← 쥔 쪽
-- A의 pid | 42 | f   ← 기다리는 쪽

-- B
select pg_advisory_unlock_all();      -- 이 순간 A의 쿼리가 끝남
```

운영에서 "스케줄러가 왜 안 도나" 싶을 때 이 쿼리를 날려 보면, 어느 세션이 쥐고 있는지 `pid`가 나옵니다. 그 `pid`로 `pg_stat_activity`를 보면 어느 서버(`client_addr`), 어느 애플리케이션(`application_name`)의 연결인지까지 나옵니다.

```sql
select a.pid, a.client_addr, a.application_name, a.state, a.backend_start
from pg_locks l join pg_stat_activity a on a.pid = l.pid
where l.locktype = 'advisory';
```

실습을 다 하면 2~6절의 내용이 거의 다 손에 들어옵니다.

---

## 8. 우리 코드 한 줄씩 읽기

### 구조

```mermaid
flowchart TB
    S["DeploymentOutboxScheduler<br/>(application-service)"] -- "runIfFree(작업)" --> P["PublishLock 포트<br/>(interface)"]
    P -. 구현 .-> I["PostgresPublishLock<br/>(dataaccess)"]
    I -- "커넥션 하나 빌림" --> DB[("PostgreSQL")]
```

스케줄러는 "락이 Postgres인지" 모릅니다. `PublishLock` 포트만 압니다. 그래서 나중에 MySQL(`GET_LOCK`)이나 쿠버네티스 Lease로 바꿔도 스케줄러는 그대로입니다.

### 포트

```java
public interface PublishLock {
    /** 다른 인스턴스가 쥐고 있지 않으면 잡고 task 를 돌린 뒤 풀고 true. 쥐고 있으면 돌리지 않고 바로 false */
    boolean runIfFree(Runnable task);
}
```

"잡기"와 "풀기"를 따로 내놓지 않고 **"잡고 돌리고 푸는 것"을 한 메서드로 묶은 것**이 요점입니다. 3절에서 본 "다른 커넥션에서 풀기" 실수를 호출하는 쪽이 아예 할 수 없게 됩니다.

### 구현

```java
public boolean runIfFree(Runnable task) {
    Boolean ran = jdbcTemplate.execute((ConnectionCallback<Boolean>) connection -> {   // ①
        if (!tryLock(connection)) {                                                    // ②
            return false;
        }
        try {
            task.run();                                                                // ③
            return true;
        } finally {
            unlock(connection);                                                        // ④
        }
    });
    return Boolean.TRUE.equals(ran);
}
```

| 번호  | 하는 일                                                    | 왜                                                     |
| --- | ------------------------------------------------------- | ----------------------------------------------------- |
| ①   | 풀에서 커넥션 **하나**를 빌려 콜백 안에서만 씁니다. 콜백이 끝나면 돌려줍니다             | 잡기와 풀기가 같은 세션이어야 합니다                                   |
| ②   | 그 커넥션에서 `select pg_try_advisory_lock(?)`. `false`면 바로 끝 | 다른 서버가 발행 중이면 이번 주기는 건너뜁니다                             |
| ③   | 작업(아웃박스 발행)을 돌립니다                                        | 작업 안의 JPA 저장은 **다른 커넥션**을 써도 괜찮습니다. 락은 "누가 발행하나"만 정합니다 |
| ④   | `finally`에서 같은 커넥션으로 `pg_advisory_unlock(?)`            | 작업이 예외를 던져도 반드시 풉니다. 안 풀면 그 커넥션이 풀에 돌아간 뒤에도 락을 쥐고 있습니다   |

③에서 한 가지 조심할 점이 있습니다. `runIfFree`를 부르는 쪽이 이미 `@Transactional` 안이면, `JdbcTemplate.execute`는 새 커넥션이 아니라 그 트랜잭션의 커넥션을 씁니다. 작업 안의 저장도 기본 전파(`REQUIRED`)라면 같은 바깥 트랜잭션에 묶입니다. 그러면 "행마다 바로 커밋한다"는 9-1의 전제가 깨집니다. 스케줄러 메서드에는 `@Transactional`을 붙이지 않습니다.

### 스케줄러

```java
@Scheduled(fixedDelayString = "${deployment-service.outbox-scheduler.fixed-delay:1000}", ...)
public void processOutboxMessages() {
    if (!publishLock.runIfFree(this::publishStartedRows)) {
        log.debug("다른 인스턴스가 발행 중이라 이번 주기는 건너뛴다");
    }
}
```

### 서버 두 대일 때 흐름

```mermaid
sequenceDiagram
    participant A as 서버 A 스케줄러
    participant B as 서버 B 스케줄러
    participant PG as PostgreSQL
    A->>PG: (세션 #101) pg_try_advisory_lock(K)
    PG-->>A: true
    B->>PG: (세션 #205) pg_try_advisory_lock(K)
    PG-->>B: false
    Note over B: 이번 주기는 건너뜀. 1초 뒤 다시
    A->>A: STARTED 행 seq 순서로 발행
    A->>PG: (세션 #101) pg_advisory_unlock(K)
    Note over A: 서버 A가 죽으면 세션 #101이 끊기며 락이 저절로 풀림
    B->>PG: (세션 #205) pg_try_advisory_lock(K)
    PG-->>B: true
    B->>B: 이어서 발행
```

### 테스트가 보는 것

- `PostgresPublishLockTest` (Testcontainers, 실제 Postgres)
  - 스레드 두 개로 서버 두 대를 흉내 냅니다. 스레드마다 다른 커넥션을 받으니 Postgres 입장에서는 다른 서버와 같습니다.
  - 한쪽이 쥔 동안 다른 쪽은 `false`이고 작업도 안 돕니다 → 끝나면 다시 잡힙니다.
  - 작업이 예외를 던져도 `pg_locks`에 어드바이저리 락이 남지 않습니다. (6절 ① 때문에 "다시 잡히나"로는 확인할 수 없어서 직접 셉니다.)
- `DeploymentOutboxSchedulerTest` (가짜 락)
  - 락을 못 잡으면 아웃박스를 읽지도, Kafka로 보내지도 않습니다.

---

## 9. 다른 방법과 비교

### 9-1. 왜 트랜잭션 락(`pg_try_advisory_xact_lock`)이 아닌가

트랜잭션 락은 푸는 코드가 필요 없어 더 간단해 보입니다. 하지만 **주기 전체를 트랜잭션 하나로 감싸야** 합니다.

우리 스케줄러는 일부러 주기 전체에 `@Transactional`을 걸지 않습니다. 행마다 Kafka 응답을 최대 10초 기다리는데, 100행을 보내는 동안 트랜잭션을 열어 두면 DB 커넥션과 트랜잭션이 오래 붙잡힙니다. 그리고 행마다 `COMPLETED`로 바로 커밋해야, 중간에 죽어도 이미 보낸 행이 다시 나가지 않습니다. 그래서 세션 락을 골랐습니다.

### 예제: 트랜잭션 락이 더 맞는 경우

트랜잭션 락은 "짧은 트랜잭션 하나 안에서 같은 대상을 건드리는 요청끼리 줄 세우기"에 맞습니다. 큰 서비스의 예로, 같은 판매자의 정산 금액을 여러 요청이 동시에 고치는 경우가 있습니다. 판매자 행이 아직 없어서 `FOR UPDATE`로 잠글 행이 없을 때도 쓸 수 있습니다.

```java
@Transactional
public void addSettlement(int sellerId, long amount) {
    // (종류 20, 판매자 번호)로 잠급니다. 같은 판매자끼리만 줄을 서고, 다른 판매자는 막지 않습니다
    jdbcTemplate.queryForList("select pg_advisory_xact_lock(?, ?)", SETTLEMENT_TYPE, sellerId);

    Long current = settlementRepository.findTodayAmount(sellerId);   // 없으면 0
    settlementRepository.upsertTodayAmount(sellerId, current + amount);
}   // 커밋이나 롤백 때 락이 저절로 풀립니다. 푸는 코드가 없습니다
```

`pg_advisory_xact_lock`은 돌려주는 값이 `void`라서 `queryForObject`로 타입을 받지 않고 `queryForList`로 실행만 합니다. 트랜잭션이 이미 열려 있으니 잡는 쿼리와 아래 쿼리가 같은 커넥션으로 나갑니다. 3절의 "다른 커넥션" 문제가 생기지 않습니다.

| 시각 | 요청 A (판매자 7) | 요청 B (판매자 7) | 요청 C (판매자 8) |
| --- | --- | --- | --- |
| 1 | 락 (20, 7) 잡음, 금액 100 읽음 | | 락 (20, 8) 잡음 |
| 2 | | 락 (20, 7) 기다림 | 저장, 커밋 |
| 3 | 100 + 30 = 130 저장, 커밋, 락 풀림 | | |
| 4 | | 락 잡음, 130 읽음 → 130 + 50 = 180 저장 | |

락이 없었다면 B도 1번 시점에 100을 읽어 150을 저장하고, A의 30이 사라졌을 것입니다(갱신 손실).

### 9-2. 왜 `SKIP LOCKED`가 아닌가 → [[동시 조회에서 로우 선점하기]]

`SELECT ... FOR UPDATE SKIP LOCKED`는 서버들이 **행을 나눠 가지는** 방식입니다. 처리량은 늘지만 같은 키의 행 1은 서버 A, 행 2는 서버 B로 갈라질 수 있어 순서가 깨집니다. 또 행 락은 트랜잭션에 붙으므로 발행하는 내내 트랜잭션을 열어 둬야 합니다(9-1과 같은 문제).

| | SKIP LOCKED | 어드바이저리 락 (한 대만) |
| --- | --- | --- |
| 무엇을 나누나 | 행을 서버끼리 나눠 처리 | 아예 한 서버만 처리 |
| 처리량 | 서버 수만큼 | 한 대 분량 |
| 같은 키 순서 | 깨질 수 있음 | 지켜짐 |
| 잘 맞는 곳 | 알림, 로그처럼 순서 상관없는 대량 작업 | 순서가 중요하고 양이 적은 작업 (배포) |

### 9-3. 왜 ShedLock이 아닌가 → [[ShedLock으로 스케줄러 중복 실행 막기]]

ShedLock도 "한 대만 돌린다"는 목적은 같습니다. 방식이 다릅니다.

| | ShedLock (JDBC) | 어드바이저리 락 (세션) |
| --- | --- | --- |
| 락이 어디 있나 | `shedlock` **표의 행** (`lock_until` 시각) | PostgreSQL **메모리의 락 목록** (`pg_locks`) |
| 잡는 법 | `UPDATE shedlock SET lock_until=... WHERE name=? AND lock_until <= now()`, 바뀐 행이 1이면 잡음 | `select pg_try_advisory_lock(k)`가 `true`면 잡음 |
| 쥔 서버가 죽으면 | `lockAtMostFor`가 지나야 풀림 (그동안 아무도 못 돌림) | **DB가 연결이 끊긴 걸 알아차리는 즉시** 풀림 (프로세스만 죽으면 바로, 머신이나 네트워크가 죽으면 TCP keepalive가 알아챌 때까지. 10절) |
| 작업이 오래 걸리면 | `lockAtMostFor`를 넘기면 돌고 있는데도 풀려 **두 대가 겹칠 수 있음** | 작업이 끝날 때까지 쥠. 시간 제한이 없음 |
| 준비물 | 라이브러리 의존성, `shedlock` 표 | 없음 (Postgres 함수) |
| DB 종류 | JDBC, Mongo, Redis 등 아무 데나 | PostgreSQL 전용 (MySQL은 `GET_LOCK`으로 같은 일) |
| `@Scheduled` 붙이기 | `@SchedulerLock` 어노테이션 하나로 끝 | 직접 감싸는 코드 (`runIfFree`) |
| 잘 맞는 곳 | 하루 한 번 배치처럼 길고 드문 작업, DB를 가리지 않아야 할 때 | 1초마다 도는 짧은 작업, 이미 Postgres를 쓸 때 |

한 문장으로 하면, **ShedLock은 "시간"으로 락을 관리하고, 세션 어드바이저리 락은 "연결"로 관리합니다.** 우리 작업은 1초마다 돌고 길이가 들쭉날쭉(브로커가 느리면 길어짐)해서, 시간을 미리 정해야 하는 ShedLock보다 연결에 붙는 쪽이 맞았습니다.

### 9-4. 쿠버네티스 리더 선출 (나중에 후보)

쿠버네티스에 올리면 `Lease` 리소스로 파드 중 리더 한 대를 뽑을 수 있습니다(Spring Cloud Kubernetes의 leader election 등). DB와 상관없이 "리더만 스케줄러를 돌린다"를 할 수 있습니다. 지금은 Postgres로 충분해서 쓰지 않았습니다. 바꾸게 되더라도 `PublishLock` 구현만 갈아 끼우고 스케줄러는 그대로 둡니다.

### 9-5. 다른 DB의 같은 기능

| DB | 함수 | 연결이 끊기면 풀리나 |
| --- | --- | --- |
| PostgreSQL | `pg_try_advisory_lock(k)` / `pg_advisory_unlock(k)` | 예 |
| MySQL / MariaDB | `GET_LOCK('이름', 0)` / `RELEASE_LOCK('이름')` (이름이 문자열) | 예 |
| Oracle | `DBMS_LOCK.REQUEST` / `RELEASE` | 예 |
| SQL Server | `sp_getapplock` / `sp_releaseapplock` | 예 |

표에 덧붙일 것이 둘 있습니다.

- MySQL `GET_LOCK`의 두 번째 인자는 기다릴 초입니다. `0`이면 PostgreSQL의 `try`처럼 바로 `1`이나 `0`을 돌려줍니다. 이름은 64자까지입니다. MySQL 5.7부터 한 세션이 여러 이름을 동시에 쥘 수 있고, 같은 이름을 여러 번 잡으면 그만큼 풀어야 합니다.
- SQL Server `sp_getapplock`은 `@LockOwner`를 안 주면 기본이 `'Transaction'`이라 트랜잭션이 끝날 때 풀립니다. 세션 락처럼 쓰려면 `@LockOwner = 'Session'`을 줍니다.

```sql
-- MySQL, 세션 두 개
-- A
SELECT GET_LOCK('outbox-publisher', 0);      -- 1  잡음
-- B
SELECT GET_LOCK('outbox-publisher', 0);      -- 0  남이 쥠, 바로 돌아옴
-- A
SELECT RELEASE_LOCK('outbox-publisher');     -- 1  풂
SELECT IS_USED_LOCK('outbox-publisher');     -- NULL  아무도 안 쥠
```

---

## 10. 함정

- **커넥션 하나를 주기 내내 쥔다.** 풀 크기 10 중 하나를 발행하는 동안 계속 씁니다. 작업 안의 JPA 저장도 커넥션을 하나 더 빌리므로, 순간적으로 두 개를 씁니다. 풀이 아주 작으면(예: 1) 작업이 커넥션을 못 빌려 멈출 수 있습니다.
- **PgBouncer의 transaction 모드에서는 세션 락이 깨집니다.** PgBouncer는 커넥션을 중간에서 나눠 주는 프록시인데, transaction 모드면 트랜잭션마다 **실제 DB 세션이 바뀝니다.** 잡은 세션과 푸는 세션이 달라집니다. 이 앱은 PgBouncer를 쓰지 않지만, 운영에 도입한다면 session 모드로 두거나 다른 락을 써야 합니다.
- **연결이 끊기면 락은 풀리지만, 작업은 모를 수 있습니다.** 네트워크가 잠깐 끊겨 락 커넥션만 닫히면 서버 B가 락을 잡을 수 있는데, 서버 A의 작업은 그 순간에도 돌고 있을 수 있습니다. 아주 드물지만 0은 아닙니다. 그래서 대상 쪽을 멱등하게(같은 명령을 두 번 받아도 결과가 같게) 만들어 두는 것이 함께 필요합니다. ShedLock의 "`lockAtMostFor` 초과" 위험과 비슷한 종류입니다.
- **락을 거치지 않는 발행 경로를 만들면 안 됩니다.** 권고 락이라 DB가 막아 주지 않습니다(6절 ④). 예를 들어 API에서 "지금 바로 보내기"를 만든다면 그것도 `PublishLock`을 거쳐야 합니다.
- **풀었는지 확인할 때 재진입에 속지 마세요.** "다시 잡히니까 풀렸다"는 같은 세션이면 거짓일 수 있습니다(6절 ①). `pg_locks`를 보세요.
- **머신이 통째로 죽으면 락이 한참 남을 수 있습니다.** 3절의 "연결이 끊기면 풀린다"는 PostgreSQL이 끊긴 것을 알아차렸을 때 이야기입니다. 아래 10-2에서 자세히 봅니다.
- **풀이 아주 작으면 작업이 커넥션을 못 빌립니다.** 첫 항목의 연장입니다. 풀 크기가 1이면 락 커넥션이 그 하나를 쥐고, 작업 안의 JPA 저장은 HikariCP의 `connectionTimeout`(기본 30초)만큼 기다리다 예외로 끝납니다.
- **락 하나에 처리량이 묶입니다.** 한 대만 발행하니 발행량이 서버 한 대 분량을 넘을 수 없습니다. 큰 서비스에서 아웃박스가 밀리기 시작하면 아래 10-3처럼 키를 나눕니다.

### 10-1. 예제: PgBouncer transaction 모드에서 깨지는 모습

앱은 PgBouncer 하나에 붙고, PgBouncer 뒤에는 실제 DB 세션 X, Y가 있습니다. JDBC는 자동 커밋이라 쿼리 하나가 트랜잭션 하나입니다.

| 순서 | 앱 (서버 A, 커넥션 하나만 씀) | PgBouncer가 붙여 준 DB 세션 | 결과 |
| --- | --- | --- | --- |
| 1 | `select pg_try_advisory_lock(42)` | X | X가 42번을 쥠 → `true` |
| 2 | (발행 중) 다른 앱의 쿼리가 들어옴 | X를 다른 앱에 빌려 줌 | 다른 앱이 모르는 채 42번을 쥔 세션을 씀 |
| 3 | `select pg_advisory_unlock(42)` | Y | Y는 안 쥐었으니 `false`와 WARNING |
| 4 | | | 42번은 X에 계속 남음. 아무도 못 잡음 |

앱 입장에서는 같은 커넥션 하나로 잡고 풀었는데도 깨집니다. `ConnectionCallback`으로도 막을 수 없습니다. PgBouncer를 쓰는 환경에서는 둘 중 하나를 고릅니다.

- 락을 잡는 커넥션만 session 모드 풀(또는 PgBouncer를 거치지 않는 직접 연결)로 보냅니다.
- 트랜잭션 락(`pg_try_advisory_xact_lock`)을 씁니다. 트랜잭션이 끝날 때까지는 PgBouncer가 같은 DB 세션을 붙여 두니 transaction 모드에서도 맞게 동작합니다. 대신 9-1의 "주기 전체가 트랜잭션 하나" 문제를 받아들여야 합니다.

### 10-2. 예제: 머신이 죽었을 때 락이 남는 시간

| 상황 | PostgreSQL이 알아차리는 때 | 락이 풀리는 때 |
| --- | --- | --- |
| 자바 프로세스만 죽음 (OOM, kill) | 운영체제가 연결을 바로 닫아 줌 | 거의 바로 |
| 파드 정상 종료 (배포) | 풀이 닫히며 연결을 끊음 | 거의 바로 |
| 머신 전원이 나감, 네트워크가 갈라짐 | 끊겼다는 신호가 안 옴. TCP keepalive가 확인할 때까지 모름 | keepalive 설정에 따라 다름 |

PostgreSQL의 `tcp_keepalives_idle` 기본값은 0이고, 0이면 운영체제 기본값을 씁니다. 리눅스 기본값(`net.ipv4.tcp_keepalive_time`)은 7200초, 곧 2시간입니다. 아무것도 손대지 않았다면 머신이 사라진 뒤 2시간 넘게 락이 남을 수 있다는 뜻입니다. 그동안 다른 서버는 계속 `false`를 받습니다.

```sql
-- postgresql.conf 또는 ALTER SYSTEM
tcp_keepalives_idle = 60       -- 60초 조용하면 확인 시작
tcp_keepalives_interval = 10   -- 10초마다 다시 확인
tcp_keepalives_count = 3       -- 3번 응답 없으면 끊음
```

이렇게 두면 대략 60 + 10 × 3 = 90초 안에 끊긴 연결을 정리합니다. 실제 값은 운영 DB 설정과 클라우드 네트워크 환경에 따라 다르니 확인이 필요합니다.

반대 방향도 조심합니다. PostgreSQL 14부터 있는 `idle_session_timeout`을 짧게 걸어 두면, 락 커넥션은 작업 중에 쿼리를 안 날리고 쉬는 동안 "놀고 있는 세션"으로 보여 끊길 수 있습니다. 그러면 작업이 아직 도는데 락이 풀립니다. 기본값은 0(끄기)입니다.

### 10-3. 예제: 키를 나눠 처리량 늘리기

같은 키(커리큘럼 × 대상)의 순서만 지키면 되고, 다른 키끼리는 순서가 상관없다면 락을 여러 개로 나눌 수 있습니다. 아웃박스 행마다 `shard = hash(순서 키) % 16`을 미리 저장해 두고, 서버마다 16개 칸 중 잡히는 칸만 발행합니다.

```java
static final int OUTBOX_TYPE = 10;
static final int SHARDS = 16;

@Scheduled(fixedDelay = 1000)
public void publish() {
    for (int shard = 0; shard < SHARDS; shard++) {
        int s = shard;
        jdbcTemplate.execute((ConnectionCallback<Void>) con -> {
            if (tryLock(con, OUTBOX_TYPE, s)) {          // select pg_try_advisory_lock(10, s)
                try {
                    publishShard(s);                      // where shard = ? order by seq
                } finally {
                    unlock(con, OUTBOX_TYPE, s);
                }
            }
            return null;
        });
    }
}
```

| 시각 | 서버 A | 서버 B | 서버 C |
| --- | --- | --- | --- |
| 1 | 칸 0 잡음, 발행 중 | 칸 0 `false`, 칸 1 잡음 | 칸 0, 1 `false`, 칸 2 잡음 |
| 2 | 칸 0 끝, 칸 3 시도 | 칸 1 발행 중 | 칸 2 발행 중 |

같은 순서 키는 언제나 같은 칸에 들어가고, 한 칸은 한 번에 한 서버만 발행하니 그 키의 순서가 지켜집니다. 서버가 여러 대면 칸이 나뉘어 처리량이 늘어납니다. 위 코드는 칸을 하나씩 차례로 도는 모양이라, 실제로는 칸마다 스레드를 나누거나 시작 칸을 서버마다 다르게 두는 손질이 더 필요합니다.

키를 아주 잘게(예: 판매자마다) 나눠 세션 락을 수만 개 동시에 쥐면 PostgreSQL의 공유 락 표가 찹니다. 이 표의 크기는 `max_locks_per_transaction × (max_connections + max_prepared_transactions)`로 정해지고, 넘치면 `out of shared memory` 에러가 납니다. 키는 수십에서 수백 개 정도로 묶어서 씁니다.

---

## 정리

- 서버가 여러 대면 아웃박스 스케줄러도 여러 대가 돌아 중복 발행과 순서 뒤집힘이 생깁니다. 그래서 한 대만 발행하게 했습니다.
- 어드바이저리 락은 데이터와 상관없는 **숫자 하나**에 거는 권고 락입니다. 같은 숫자를 잡으려는 쪽끼리만 막습니다.
- 세션 락은 **커넥션에 붙습니다.** 그래서 커넥션 하나를 빌려 그 안에서 잡고 → 일하고 → 풉니다. 연결이 끊기면 저절로 풀려, 죽은 서버의 락이 남지 않습니다.
- `try` 버전은 기다리지 않고 `true`/`false`를 돌려줍니다. 못 잡은 서버는 그 주기를 건너뜁니다.
- 같은 세션은 같은 락을 여러 번 잡을 수 있고(재진입), 잡은 횟수만큼 풀어야 합니다.
- ShedLock은 표의 행과 시간(`lockAtMostFor`)으로, 어드바이저리 락은 연결로 락을 관리합니다. SKIP LOCKED는 행을 나눠 가져서 순서가 깨질 수 있습니다.
- "연결이 끊기면 풀린다"는 DB가 끊긴 걸 알아차린 뒤의 이야기입니다. 머신이 통째로 사라지면 TCP keepalive 설정만큼 락이 남습니다.
- PgBouncer transaction 모드에서는 세션 락이 깨지고, 트랜잭션 락은 동작합니다.
- 한 대만 도는 것이 처리량의 한계가 되면 순서 키를 칸으로 나눠 칸마다 락을 잡습니다.

> [!quote] 한 줄 요약
> 커넥션 하나를 빌려 `pg_try_advisory_lock(키)`가 `true`면 일하고 같은 커넥션에서 풀며, 서버가 죽으면 연결이 끊겨 락도 함께 풀립니다.

외울 골격

- 여러 대 → 중복 + 순서 뒤집힘 → 한 대만 발행
- 숫자 하나에 거는 권고 락, DB는 의미를 모름
- 세션 락 = 커넥션에 붙음 → 같은 커넥션에서 잡고 풀기 (`ConnectionCallback`)
- `try` = 안 기다림, 못 잡으면 건너뜀
- 연결 끊기면 자동 해제, 재진입, `pg_locks`로 확인
- ShedLock = 시간, 어드바이저리 = 연결, SKIP LOCKED = 행 나눠 갖기
- 함정: PgBouncer transaction 모드, 락 안 거치는 경로, 커넥션 점유
- 머신이 죽으면 keepalive만큼 남음, 처리량은 키를 칸으로 나눠 늘림

---

## 복습 질문

> [!question]- 어드바이저리 락은 무엇을 잠그나요?
> 아무 데이터도 잠그지 않습니다. 숫자 하나(키)에 대한 표시만 DB가 기억합니다. "이 숫자를 잡은 쪽만 이 일을 한다"는 것은 애플리케이션끼리의 약속입니다.

> [!question]- 세션 락과 트랜잭션 락은 언제 풀리나요?
> 세션 락은 직접 풀거나(`pg_advisory_unlock`) 연결이 끊길 때 풀립니다. 트랜잭션이 끝나도 남습니다. 트랜잭션 락은 커밋이나 롤백할 때 저절로 풀리고, 푸는 함수가 없습니다.

> [!question]- 자바에서 잡기와 풀기를 따로 `jdbcTemplate`으로 부르면 왜 위험한가요?
> 커넥션 풀이 매번 다른 커넥션을 줄 수 있어, 잡은 세션과 푸는 세션이 달라집니다. 그러면 풀리지 않고, 락을 쥔 커넥션이 풀로 돌아가 다음에 빌린 코드가 모르는 채 락을 쥐게 됩니다. 그래서 `ConnectionCallback`으로 커넥션 하나 안에서 잡고 풉니다.

> [!question]- 락을 쥔 서버가 죽으면 어떻게 되나요?
> 서버의 DB 연결이 끊기고, PostgreSQL이 그 세션의 락을 모두 풉니다. 다음 주기에 다른 서버가 잡습니다. ShedLock처럼 만료 시간을 기다리지 않습니다.

> [!question]- 왜 `pg_advisory_lock`이 아니라 `pg_try_advisory_lock`을 썼나요?
> 다른 서버가 발행 중이면 기다려도 얻는 게 없습니다. 바로 `false`를 받고 이번 주기를 건너뛰면, 1초 뒤에 다시 시도합니다.

> [!question]- "다시 잡히니까 풀렸다"로 확인하면 왜 안 되나요?
> 같은 세션은 같은 락을 여러 번 잡을 수 있습니다(재진입). 안 풀렸어도 같은 커넥션이면 다시 `true`가 나옵니다. `pg_locks`에서 `locktype = 'advisory'`를 직접 봐야 합니다.

> [!question]- 왜 트랜잭션 락을 쓰지 않았나요?
> 주기 전체를 트랜잭션 하나로 감싸야 하는데, 스케줄러는 행마다 Kafka 응답을 기다리며 행마다 따로 커밋합니다. 긴 트랜잭션을 피하고, 중간에 죽어도 보낸 행이 다시 나가지 않게 하려고 세션 락을 골랐습니다.

> [!question]- SKIP LOCKED와 무엇이 다른가요?
> SKIP LOCKED는 서버들이 행을 나눠 처리해 처리량이 늘지만, 같은 키의 행이 다른 서버로 갈라져 순서가 깨질 수 있습니다. 어드바이저리 락은 한 서버만 처리해서 순서가 지켜집니다.

> [!question]- ShedLock과 무엇이 다른가요?
> ShedLock은 표의 행에 `lock_until` 시각을 적어 시간으로 관리합니다. 서버가 죽으면 `lockAtMostFor`가 지나야 풀리고, 작업이 그보다 길면 두 대가 겹칠 수 있습니다. 세션 어드바이저리 락은 연결에 붙어 있어 죽으면 바로 풀리고, 작업이 끝날 때까지 쥡니다. 대신 PostgreSQL 전용이고 감싸는 코드를 직접 써야 합니다.

> [!question]- PgBouncer를 쓰면 무엇을 조심해야 하나요?
> transaction 모드에서는 트랜잭션마다 실제 DB 세션이 바뀌어, 잡은 세션과 푸는 세션이 달라집니다. 세션 어드바이저리 락이 제대로 동작하지 않으므로 session 모드로 두거나 다른 방법을 씁니다.

> [!question]- 이 락이 있어도 대상 쪽 멱등성이 필요한 이유는요?
> 네트워크가 잠깐 끊겨 락 커넥션만 닫히면, 앞 서버의 작업이 아직 도는 중에 다른 서버가 락을 잡을 수 있습니다. 드물지만 같은 명령이 두 번 나갈 수 있으므로, 같은 명령을 두 번 받아도 결과가 같게 만들어 둡니다.

> [!question]- 잡기와 풀기를 따로 `jdbcTemplate`으로 불렀더니 겉보기엔 잘 돌았습니다. 무엇이 숨어 있나요?
> 푸는 쿼리가 다른 커넥션으로 가서 실패하고, 락은 처음 커넥션에 계속 남습니다. 그 서버는 재진입으로 계속 잡히니 잘 도는 것처럼 보이지만, 다른 서버는 한 번도 못 잡습니다. 그 서버가 죽거나 커넥션이 교체될 때(HikariCP `maxLifetime` 기본 30분)까지 장애 대비가 안 됩니다.

> [!question]- 서버 머신 전원이 갑자기 나갔습니다. 다른 서버는 언제 락을 잡나요?
> PostgreSQL이 연결이 끊긴 것을 알아차린 뒤입니다. 끊겼다는 신호가 안 오니 TCP keepalive가 확인할 때까지 기다립니다. 설정을 안 했으면 리눅스 기본값 2시간이 적용될 수 있어서, `tcp_keepalives_idle` 같은 값을 줄여 둡니다.

> [!question]- PgBouncer transaction 모드에서도 쓸 수 있는 어드바이저리 락은 무엇인가요?
> 트랜잭션 락(`pg_try_advisory_xact_lock`)입니다. 트랜잭션이 끝날 때까지는 같은 DB 세션이 붙어 있고, 끝나면 락도 같이 풀리니 세션이 바뀌어도 문제가 없습니다.

> [!question]- `hashtext('이름')`으로 키를 만들면 무엇이 걱정되나요?
> 문서에 없는 내부 함수라 PostgreSQL 메이저 버전이 바뀔 때 값이 같다는 보장이 없습니다. 자바의 `hashCode()`와도 값이 다르니 섞어 쓰면 서로 다른 락이 됩니다. 숫자를 상수로 정해 두는 쪽이 안전합니다.

> [!question]- 한 대만 발행하니 아웃박스가 밀립니다. 순서를 지키면서 처리량을 늘리려면요?
> 순서 키를 해시해서 칸(예: 16개)으로 나누고, 칸마다 `pg_try_advisory_lock(종류, 칸 번호)`로 따로 잠급니다. 같은 키는 늘 같은 칸이라 순서가 지켜지고, 칸은 여러 서버가 나눠 가집니다.
