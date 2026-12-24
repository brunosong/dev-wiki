---
tags:
  - REDIS
  - 캐시
---

# 캐시 쓰기 전략 (Write-through, Write-back)

> 관련 문서: [[캐시 스템피드]], [[Redis command]], [[ShedLock으로 스케줄러 중복 실행 막기]], [[DDD 기술적 핵심 개념]]

데이터를 쓸 때 캐시와 DB를 어떻게 맞추는지에 대한 두 방식, Write-through와 Write-back을 정리했습니다. 뜻만이 아니라 Redis와 스프링으로 실제로 어떻게 짜는지, 그리고 자주 나오는 "응용 계층에서 구현한다"는 말이 무슨 뜻인지까지 적었습니다.

이 글에서는 다음을 다룹니다.

1. 두 방식이 하는 일
2. "응용 계층"이 무슨 말인가
3. Write-through를 실제로 짜기
4. Write-back을 실제로 짜기
5. 어떤 걸 고르나

> [!info] 미리 알아둘 용어
> - **Cache-Aside:** 앱이 캐시를 먼저 보고, 없으면 DB에서 읽어 캐시에 넣는 방식입니다. 쓸 때는 DB를 고치고 캐시를 지웁니다.
> - **응용 계층(Application Layer):** 계층형 구조에서 컨트롤러와 도메인 사이에 있는 서비스 계층입니다. "주문한다", "가격을 바꾼다" 같은 일 하나를 처음부터 끝까지 맡습니다.
> - **커밋(commit):** 트랜잭션 안에서 한 변경을 DB에 확정하는 것입니다. 커밋 전에 실패하면 롤백되어 없던 일이 됩니다.
> - **afterCommit:** 스프링에서 "트랜잭션이 커밋된 뒤에만 이 코드를 실행하라"고 걸어 두는 자리입니다.
> - **HINCRBY:** Redis Hash 안의 필드 하나를 숫자만큼 올리는 명령입니다.
> - **RENAME:** Redis 키 이름을 바꾸는 명령입니다. 한 번에 처리되어 중간에 다른 명령이 끼어들지 못합니다.
> - **TTL:** 키가 살아 있는 시간입니다. 지나면 Redis가 키를 지웁니다.

---

## 1. 두 방식이 하는 일

둘 다 쓰기 요청이 왔을 때 캐시와 DB를 언제 맞추느냐의 차이입니다. 가게로 비유하면 DB는 장부, 캐시는 계산대 옆 메모장입니다.

- Write-through: 손님이 오면 메모장과 장부에 그 자리에서 둘 다 적습니다. 둘 다 적어야 손님을 보냅니다.
- Write-back: 메모장에만 적고 손님을 바로 보냅니다. 장부에는 가게 문 닫을 때 몰아서 옮겨 적습니다. Write-behind라고도 부릅니다.

```
Write-through
쓰기 요청 → 캐시에 씀 → DB에 씀 → 성공 응답     (둘 다 끝나야 응답)

Write-back
쓰기 요청 → 캐시에 씀 → 성공 응답                (바로 응답)
            ... 1분 뒤 ...
스케줄러   → 캐시에 모인 것을 DB에 한 번에 씀
```

Write-through는 캐시와 DB가 거의 늘 같은 값이고, 고친 직후 첫 조회도 캐시에서 나옵니다. 대신 쓰기마다 두 군데를 다 기다리니 쓰기가 느립니다.

Write-back은 쓰기가 아주 빠르고 DB에 가는 횟수가 확 줄어듭니다. 대신 DB로 옮기기 전에 캐시가 죽으면 그 사이 데이터를 잃습니다.

---

## 2. "응용 계층"이 무슨 말인가

자료마다 "Write-through는 응용 계층에서 구현한다"는 말이 나옵니다. 이 말을 이해하려면 먼저 교과서 그림과 Redis 현실이 다르다는 걸 알아야 합니다.

### 2.1 교과서의 Write-through는 "캐시가 DB에 써 준다"

교과서 그림에서 앱은 캐시에만 씁니다. DB에 쓰는 일은 캐시가 대신 합니다.

```
앱  ──put──▶  캐시  ──store──▶  DB
              (캐시가 DB를 부름)
```

이게 가능한 캐시 도구가 실제로 있습니다. 자바 쪽에서는 Ehcache, Hazelcast, JCache(JSR-107)가 그렇습니다. 캐시에 "DB에 쓰는 법"을 클래스로 넘겨 두면, 앱이 `put`할 때 캐시가 그 클래스를 불러 DB에 씁니다.

Hazelcast를 예로 들면 이런 모양입니다. 이 코드는 돌려 보지 않았고, 모양만 보기 위한 것입니다.

```java
// Hazelcast에 넘겨 두는 클래스. map.put(1L, 2000)을 하면 Hazelcast가 store()를 부릅니다
public class ProductMapStore implements MapStore<Long, Integer> {
    public void store(Long id, Integer price) {
        jdbc.update("update product set price = ? where id = ?", price, id);
    }
    // storeAll, delete, load 같은 나머지 메서드도 채워야 합니다
}
```

Hazelcast는 설정의 `write-delay-seconds`가 0이면 Write-through(바로 DB에 씀), 0보다 크면 Write-behind(모았다가 씀)로 동작합니다. 같은 클래스로 두 방식을 다 합니다.

### 2.2 Redis는 DB를 모른다

Redis 서버는 MySQL이 어디 있는지도, 어떻게 쓰는지도 모릅니다. 오픈소스 Redis에는 "SET 하면 DB에도 써 주는" 기능이 없습니다. (Redis Enterprise 쪽에는 RedisGears 기반 연동이 따로 있었지만 이 글에서는 다루지 않습니다.)

그래서 Redis로 Write-through를 하려면 "캐시와 DB에 둘 다 쓰는" 일을 우리 앱 코드가 직접 해야 합니다. 그 코드를 어디에 두느냐가 응용 계층, 즉 서비스 클래스입니다.

```
교과서                          Redis로 짤 때
컨트롤러                        컨트롤러
   │                               │
서비스 ─▶ 캐시 ─▶ DB            서비스(응용 계층) ─┬─▶ DB      1. DB에 씀
         (캐시가 DB를 씀)                        └─▶ Redis   2. 캐시에 씀
```

"응용 계층에서 구현한다"는 말은 결국 이것입니다. 캐시 도구가 해 주지 않으니, 서비스 메서드 안에서 DB에도 쓰고 Redis에도 쓴다는 뜻입니다.

### 2.3 계층형 구조에서 응용 계층의 자리

계층형 구조는 보통 이렇게 나눕니다.

| 계층  | 하는 일                               | 예                              |
| --- | ---------------------------------- | ------------------------------ |
| 표현  | 요청을 받고 응답을 돌려줌                     | `ProductController`            |
| 응용  | 일 하나를 처음부터 끝까지 맡음. 트랜잭션, 캐시 처리가 여기 | `ProductService`               |
| 도메인 | 비즈니스 규칙                            | `Product.changePrice()`        |
| 인프라 | DB, Redis에 실제로 붙는 코드               | `ProductRepository`, Redis 어댑터 |

캐시를 언제 쓰고 언제 지울지는 "가격을 바꾼다"는 일의 순서에 속하므로 응용 계층이 정합니다. 실제 `SET`, `DEL` 명령을 보내는 코드는 인프라 계층에 두고, 응용 계층은 그걸 부르기만 하는 게 깔끔합니다.

`D:\STUDY\redis-lab`이 이렇게 나눠져 있습니다. `basic/application/BasicLessonService.java`가 응용 계층이고, 여기에 `updateWriteThrough()`가 있습니다. 실제 Redis 명령은 `basic/adapter/out/redis`에 있습니다.

---

## 3. Write-through를 실제로 짜기

이 장과 4장의 코드는 scratchpad에 만든 Spring Boot 3.5.6 프로젝트에서 brunosong-redis(6379)와 H2로 실제로 돌렸습니다. 테이블은 이렇게 만들었습니다.

```sql
create table product (
    id    bigint primary key,
    name  varchar(100),
    price int check (price >= 0)    -- 음수 가격이면 DB가 거부함. 실패를 일부러 만들려고 넣음
);
create table post (
    id    bigint primary key,
    views bigint not null default 0
);
```

### 3.1 코드

```java
package com.example.cachewrite;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.support.TransactionSynchronization;
import org.springframework.transaction.support.TransactionSynchronizationManager;

import java.time.Duration;

@Service
public class ProductService {

    private final JdbcTemplate jdbc;
    private final StringRedisTemplate redis;

    public ProductService(JdbcTemplate jdbc, StringRedisTemplate redis) {
        this.jdbc = jdbc;
        this.redis = redis;
    }

    // 읽기: 캐시 먼저, 없으면 DB
    public int findPrice(long id) {
        String cached = redis.opsForValue().get(key(id));
        if (cached != null) return Integer.parseInt(cached);

        int price = jdbc.queryForObject("select price from product where id = ?", Integer.class, id);
        redis.opsForValue().set(key(id), String.valueOf(price), Duration.ofMinutes(10));
        return price;
    }

    // Write-through: DB에 쓰고, 커밋되면 캐시에도 새 값을 씀
    @Transactional
    public void changePrice(long id, int price) {
        jdbc.update("update product set price = ? where id = ?", price, id);   // 1. DB

        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
            @Override
            public void afterCommit() {                                        // 2. 커밋된 뒤에만
                redis.opsForValue().set(key(id), String.valueOf(price), Duration.ofMinutes(10));
            }
        });
    }

    // 잘못된 순서: 캐시에 먼저 쓰고 DB에 씀
    @Transactional
    public void changePriceCacheFirst(long id, int price) {
        redis.opsForValue().set(key(id), String.valueOf(price), Duration.ofMinutes(10));
        jdbc.update("update product set price = ? where id = ?", price, id);
    }

    private String key(long id) {
        return "lab:product:" + id;
    }
}
```

볼 것은 두 가지입니다.

첫째, DB에 먼저 씁니다. 교과서 그림은 "캐시 → DB" 순서지만, Redis로 직접 짤 때는 DB가 원본이므로 DB를 먼저 확정합니다.

둘째, 캐시는 커밋된 뒤에 씁니다. `@Transactional` 메서드 안에서 바로 `SET`하면, 그 뒤에 DB가 롤백되어도 캐시에는 새 값이 남습니다. `afterCommit`에 걸어 두면 커밋이 성공했을 때만 실행됩니다.

### 3.2 돌려 본 결과

> [!example]- 정상: 가격을 1000원에서 2000원으로
> ```
> [결과] 읽은 뒤 -> DB: 1000, Redis: 1000
> [결과] changePrice(1, 2000) 뒤 -> DB: 2000, Redis: 2000
> ```
> 고친 직후 캐시에도 2000이 들어 있어서, 다음 조회가 DB에 가지 않습니다. Cache-Aside(지우는 방식)라면 이 시점에 캐시가 비어 있고, 다음 조회 한 번은 DB에 갑니다.

> [!example]- 잘못된 순서: 캐시에 먼저 쓰고 DB가 실패하면
> 가격을 -500원으로 바꾸려 하면 DB의 `check (price >= 0)`에 걸려 실패합니다.
> ```
> [결과] 예외: DataIntegrityViolationException
> [결과] changePriceCacheFirst(1, -500) 뒤 -> DB: 1000, Redis: -500
> [결과] findPrice(1) = -500
> ```
> DB는 롤백되어 1000원인데, 캐시에는 -500이 남았습니다. Redis는 DB 트랜잭션과 상관없으니 롤백되지 않습니다. TTL 10분 동안 모든 사용자가 -500원을 봅니다.

> [!example]- 올바른 순서: DB 먼저, 캐시는 커밋 뒤
> ```
> [결과] changePrice(1, -500) 뒤 -> DB: 1000, Redis: 1000
> [결과] findPrice(1) = 1000
> ```
> DB가 실패해서 커밋이 안 됐으니 afterCommit도 실행되지 않았습니다. 캐시는 원래 값 1000 그대로입니다.

### 3.3 애너테이션으로 쓰면

스프링 캐시 추상화에서는 `@CachePut`이 같은 일을 합니다. 메서드를 항상 실행하고, 돌려준 값으로 캐시를 덮어씁니다.

```java
@Transactional
@CachePut(cacheNames = "product", key = "#id")
public Product changePrice(long id, int price) {
    return productRepository.changePrice(id, price);   // 반드시 새 값을 return 해야 함
}
```

여기서도 커밋 뒤에 쓰게 하려면 캐시 매니저를 `transactionAware()`로 만들어야 합니다. 안 그러면 메서드가 끝나는 즉시, 커밋 전에 캐시를 씁니다. redis-lab의 `updateWithCachePut()`과 `BasicCacheConfig`에 이 모양이 있습니다.

### 3.4 그래도 남는 약점

Write-through를 "정합성이 좋다"고 말하지만, Redis로 직접 짜면 완벽하지는 않습니다.

1. DB 커밋은 됐는데 Redis `SET`이 실패할 수 있습니다. Redis가 잠깐 끊긴 경우입니다. 그러면 캐시에는 옛 값이 남습니다. DB와 Redis를 한 트랜잭션으로 묶을 방법이 없기 때문입니다. 그래서 캐시에는 늘 TTL을 걸어서, 어긋나도 정해진 시간 뒤엔 바로잡히게 합니다.
2. 두 명이 거의 동시에 고치면 순서가 꼬입니다. A가 1000원, B가 2000원으로 바꿨는데 캐시 `SET`이 B, A 순서로 도착하면 DB는 2000, 캐시는 1000이 됩니다. 이 장면은 [[11 주제별 꼭 알아야 할 것]]의 5.6 자세히와 redis-lab의 manual 시나리오 "지우지 않고 새 값으로 덮어쓰면"에 있습니다.

2번 때문에 많은 팀이 쓰기는 "DB를 고치고 캐시는 지우는" Cache-Aside를 기본으로 씁니다. 지우기는 순서가 바뀌어도 결과가 "캐시 없음"으로 같기 때문입니다. Write-through는 고친 직후 바로 많이 읽히는 데이터에 골라서 씁니다.

---

## 4. Write-back을 실제로 짜기

조회수가 대표 예입니다. 인기 글 하나가 1분에 1만 번 조회되는데, 조회마다 `UPDATE post set views = views + 1`을 하면 같은 행에 락이 계속 걸려서 DB가 버티기 어렵습니다. 그래서 Redis에서 세고, 1분마다 모아서 DB에 한 번 씁니다.

### 4.1 Redis에서 일어나는 일

먼저 redis-cli로 흐름을 봅니다. brunosong-redis에서 실제로 친 결과입니다.

```
127.0.0.1:6379> HINCRBY lab:views 1 1
(integer) 1                    # 글 1번 조회 1
127.0.0.1:6379> HINCRBY lab:views 1 1
(integer) 2                    # 글 1번 조회 2
127.0.0.1:6379> HINCRBY lab:views 2 1
(integer) 1                    # 글 2번 조회 1
127.0.0.1:6379> HGETALL lab:views
1) "1"
2) "2"
3) "2"
4) "1"                         # {글1: 2, 글2: 1}

# 1분이 됐다고 치고, DB로 옮길 것을 떼어 냅니다
127.0.0.1:6379> RENAME lab:views lab:views:flushing
OK
127.0.0.1:6379> HINCRBY lab:views 1 1
(integer) 1                    # 옮기는 중에 들어온 조회는 새 lab:views에 쌓임
127.0.0.1:6379> HGETALL lab:views:flushing
1) "1"
2) "2"
3) "2"
4) "1"                         # 옮길 것은 그대로
127.0.0.1:6379> HGETALL lab:views
1) "1"
2) "1"

# DB에 다 쓴 뒤에 지웁니다
127.0.0.1:6379> DEL lab:views:flushing
(integer) 1

127.0.0.1:6379> RENAME lab:nothing lab:x
(error) ERR no such key        # 없는 키는 RENAME 못 함. 그래서 코드에서 먼저 확인
```

`RENAME`이 핵심입니다. 키 이름을 한 번에 바꾸니까, 바꾼 순간부터 새 조회는 새 `lab:views`에 쌓이고, 옮길 숫자는 `lab:views:flushing`에 고정됩니다. 옮기는 동안 들어온 조회가 섞이거나 사라지지 않습니다.

### 4.2 코드

```java
package com.example.cachewrite;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;

@Service
public class ViewCountService {

    static final String PENDING = "lab:views";            // 지금 쌓이는 곳
    static final String FLUSHING = "lab:views:flushing";  // DB로 옮기는 중인 것

    private final JdbcTemplate jdbc;
    private final StringRedisTemplate redis;

    public ViewCountService(JdbcTemplate jdbc, StringRedisTemplate redis) {
        this.jdbc = jdbc;
        this.redis = redis;
    }

    // 조회할 때: Redis에서만 셈 (HINCRBY lab:views 1 1)
    public void view(long postId) {
        redis.opsForHash().increment(PENDING, String.valueOf(postId), 1);
    }

    // 1분마다: 쌓인 숫자를 떼어 내서 DB에 한 번에 반영
    @Scheduled(fixedDelay = 60_000, initialDelay = 60_000)
    public int flush() {
        // 1. 지난번에 옮기다 실패한 것이 없을 때만 새로 떼어 냄
        if (!Boolean.TRUE.equals(redis.hasKey(FLUSHING))) {
            if (!Boolean.TRUE.equals(redis.hasKey(PENDING))) return 0;   // 쌓인 게 없음
            redis.rename(PENDING, FLUSHING);   // 이름만 바꿈. 이 뒤 조회는 새 lab:views에 쌓임
        }

        // 2. 떼어 낸 것을 DB에 한 번에 씀
        Map<Object, Object> counts = redis.opsForHash().entries(FLUSHING);
        List<Object[]> rows = counts.entrySet().stream()
                .map(e -> new Object[]{Long.parseLong((String) e.getValue()), Long.parseLong((String) e.getKey())})
                .toList();
        jdbc.batchUpdate("update post set views = views + ? where id = ?", rows);

        // 3. DB에 들어간 뒤에야 지움. 2에서 실패하면 FLUSHING이 남아 다음 번에 다시 함
        redis.delete(FLUSHING);
        return rows.size();
    }
}
```

`@Scheduled`가 돌려면 애플리케이션 클래스에 `@EnableScheduling`을 붙여야 합니다.

볼 것은 지우는 시점입니다. DB에 다 쓴 뒤(3번)에 Redis에서 지웁니다. 먼저 지우고 DB에 쓰다 실패하면 그 숫자는 어디에도 없게 됩니다. [[11 주제별 꼭 알아야 할 것]] 5.7 자세히의 예제는 `getAndDelete`로 먼저 꺼내고 지운 다음 DB에 쓰기 때문에, DB가 실패하면 그 숫자를 잃습니다. 이 글의 코드는 그 틈을 막은 모양입니다.

### 4.3 돌려 본 결과

> [!example]- 스레드 10개로 조회 10,000번, 그리고 flush
> ```
> [결과] 조회 10,000번 뒤 -> DB: 0, lab:views: 10000, lab:views:flushing: null
> [결과] flush가 DB에 쓴 행 수: 1
> [결과] flush 뒤 -> DB: 10000, lab:views: null, lab:views:flushing: null
> ```
> 조회 10,000번 동안 DB에는 한 번도 안 갔습니다. flush에서 UPDATE 한 줄로 10,000을 더했습니다. 동시에 올려도 하나도 안 사라진 건 Redis가 명령을 한 스레드로 하나씩 처리하기 때문입니다.

> [!example]- DB가 잠깐 죽었다가 살아나면
> 조회 300번 뒤 테이블 이름을 바꿔서 DB 장애를 흉내 내고 flush를 불렀습니다. 그다음 테이블을 되돌리고 조회를 5번 더 했습니다.
> ```
> [결과] flush 실패: BadSqlGrammarException
> [결과] 실패 뒤 5번 더 조회 -> DB: 0, lab:views: 5, lab:views:flushing: 300
> [결과] 첫 번째 flush 뒤 -> DB: 300, lab:views: 5, lab:views:flushing: null
> [결과] 두 번째 flush 뒤 -> DB: 305, lab:views: null, lab:views:flushing: null
> ```
> 실패한 300은 `lab:views:flushing`에 그대로 남아 있다가, 다음 flush에서 먼저 처리됐습니다. 그 사이 조회 5번은 새 `lab:views`에 따로 쌓였다가 그다음 flush에서 들어갔습니다. 잃은 숫자가 없습니다.

### 4.4 그래도 남는 약점

1. Redis가 죽으면 아직 안 옮긴 숫자를 잃습니다. Write-back의 본질적인 약점입니다. AOF를 켜 두면 재시작할 때 되살릴 수 있지만, `appendfsync everysec`(brunosong-redis 설정)이면 마지막 1초 정도는 잃을 수 있습니다. 원본이 죽어서 복제본으로 넘어가는 경우에도 복제가 비동기라 막 쌓인 숫자를 잃을 수 있습니다.
2. DB에 쓴 직후, `DEL` 전에 앱이 죽으면 같은 숫자가 두 번 더해집니다. 다음 flush가 남은 `lab:views:flushing`을 또 옮기기 때문입니다. 잃는 쪽 대신 중복되는 쪽을 고른 것이고, 조회수라서 감수합니다.
3. 서버가 여러 대면 스케줄러가 서버마다 돕니다. 두 대가 동시에 flush하면 같은 숫자를 두 번 옮길 수 있습니다. 한 대만 돌게 하려면 [[ShedLock으로 스케줄러 중복 실행 막기]]를 씁니다.

그래서 Write-back은 조회수, 좋아요 수, 마지막 접속 시각처럼 조금 잃거나 조금 틀려도 괜찮은 데이터에만 씁니다. 주문, 결제, 재고처럼 정확해야 하는 데이터에는 쓰지 않습니다.

숫자가 아닌 값(마지막 접속 시각 같은 것)도 같은 모양으로 합니다. `HINCRBY` 대신 `HSET lab:last-seen 사용자ID 시각`으로 최신 값만 덮어 두고, flush에서 그 값을 DB에 씁니다.

---

## 5. 어떤 걸 고르나

| | Cache-Aside (쓸 때 삭제) | Write-through | Write-back |
| --- | --- | --- | --- |
| 쓸 때 | DB 고치고 캐시 삭제 | DB 고치고 캐시에 새 값 | 캐시에만 쓰고 나중에 DB |
| 쓰기 속도 | 보통 | 조금 느림(두 군데) | 아주 빠름 |
| 고친 직후 조회 | 한 번은 DB에 감 | 캐시에서 바로 | 캐시에서 바로 |
| 동시 수정 | 순서가 바뀌어도 안전 | 순서가 꼬일 수 있음 | 캐시가 원본이라 해당 없음 |
| 데이터를 잃나 | 안 잃음 | 안 잃음(DB가 원본) | 캐시가 죽으면 잃음 |
| 맞는 데이터 | 대부분 | 고친 직후 많이 읽히는 것 | 조회수, 좋아요처럼 쓰기가 많고 조금 잃어도 되는 것 |

처음 고를 때는 Cache-Aside가 기본입니다. 고친 직후 miss 한 번이 문제가 될 만큼 많이 읽히면 Write-through를, DB 쓰기 횟수가 문제면 Write-back을 고릅니다.

---

## 정리

- Write-through는 쓸 때 캐시와 DB에 같이 쓰고, Write-back은 캐시에만 쓰고 DB에는 나중에 모아서 씁니다.
- 교과서의 Write-through는 캐시가 DB에 대신 써 주는 구조입니다. Ehcache, Hazelcast 같은 도구는 이게 됩니다.
- Redis는 DB를 모르므로, 캐시와 DB에 둘 다 쓰는 일을 서비스 클래스(응용 계층)가 직접 합니다. "응용 계층에서 구현한다"는 말이 이것입니다.
- Redis로 짜는 Write-through는 DB를 먼저 쓰고, 캐시는 커밋된 뒤(afterCommit)에 씁니다. 캐시를 먼저 쓰면 DB가 롤백돼도 캐시에 틀린 값이 남습니다.
- Write-through도 Redis `SET` 실패와 동시 수정 순서 꼬임이 있어서 TTL을 늘 겁니다.
- Write-back은 `HINCRBY`로 세고, `RENAME`으로 떼어 내서 DB에 한 번에 쓰고, DB에 들어간 뒤에 지웁니다.
- Write-back은 Redis가 죽으면 그 사이 데이터를 잃으므로 조회수처럼 조금 잃어도 되는 데이터에만 씁니다.

---

## 복습

> [!quote] 한 줄 요약
> Redis는 DB를 모르니까, Write-through는 서비스가 DB 먼저 쓰고 커밋 뒤 캐시를 쓰고, Write-back은 Redis에 모았다가 스케줄러가 떼어 내서 DB에 씁니다.

외울 골격:

```
Write-through (응용 계층에서)
  1. DB update
  2. afterCommit → Redis SET (TTL)

Write-back
  조회 → HINCRBY lab:views id 1
  1분마다 → RENAME lab:views → lab:views:flushing
          → DB batch update
          → DEL lab:views:flushing   (DB에 들어간 뒤에)
```

> [!question]- 1. "Write-through는 응용 계층에서 구현한다"는 말은 무슨 뜻인가요?
> Redis 서버는 DB에 대신 써 주는 기능이 없어서, 캐시와 DB에 둘 다 쓰는 일을 앱의 서비스 클래스(응용 계층)가 직접 한다는 뜻입니다. Ehcache나 Hazelcast처럼 캐시가 DB를 불러 주는 도구에서는 캐시 계층이 그 일을 합니다.

> [!question]- 2. Write-through에서 캐시에 먼저 쓰면 어떤 일이 생기나요?
> DB 쓰기가 실패해서 롤백되어도 Redis는 롤백되지 않아 캐시에 틀린 값이 남습니다. 실습에서 DB는 1000원인데 캐시는 -500원이 남았습니다. 그래서 DB를 먼저 쓰고, 캐시는 커밋 뒤에 씁니다.

> [!question]- 3. Write-back flush에서 Redis 값을 먼저 지우고 DB에 쓰면 왜 안 되나요?
> DB 쓰기가 실패하면 그 숫자가 Redis에도 DB에도 없게 됩니다. DB에 다 쓴 뒤에 지우면, 실패한 숫자가 Redis에 남아 다음 flush에서 다시 옮겨집니다.

> [!question]- 4. Write-back flush에서 RENAME을 쓰는 이유는 무엇인가요?
> 이름을 바꾸는 한 번의 명령으로 옮길 숫자를 고정하기 위해서입니다. 바꾼 뒤 들어온 조회는 새 키에 쌓이므로, 옮기는 동안 들어온 조회가 섞이거나 지워지지 않습니다.

> [!question]- 5. Write-back을 주문이나 결제에 쓰지 않는 이유는 무엇인가요?
> DB로 옮기기 전에 Redis가 죽으면 그 사이 데이터를 잃기 때문입니다. AOF를 켜도 마지막 1초 정도는 잃을 수 있고, 복제본으로 넘어갈 때도 잃을 수 있습니다.
