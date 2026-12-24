---
tags:
  - REDIS
  - 캐시
---

# 블룸 필터 (Redisson getBloomFilter)

> 관련 문서: [[캐시 스템피드]], [[캐시 쓰기 전략 (Write-through, Write-back)]], [[Redis command]]

`redisson.getBloomFilter("이름")`이 무엇인지, 블룸 필터가 어떻게 동작하는지, 캐시 관통을 막는 데 실제로 어떻게 쓰는지 정리했습니다. 예제는 Redisson 3.45.1로 brunosong-redis(Redis 7.4.9)에서 직접 돌렸습니다.

이 글에서는 다음을 다룹니다.

1. 블룸 필터가 무엇인가
2. 안에서 어떻게 동작하나
3. Redisson getBloomFilter 써 보기
4. 캐시 관통 막기에 실제로 쓰기
5. 쓸 때 조심할 것
6. 다른 선택지

> [!info] 미리 알아둘 용어
> - **블룸 필터(Bloom filter):** "이 값이 집합에 있나"를 아주 적은 메모리로 답하는 구조입니다. "없다"는 확실하고, "있다"는 가끔 틀립니다.
> - **오탐(false positive):** 실제로는 없는데 "있다"고 답하는 것입니다. 블룸 필터는 오탐이 있습니다.
> - **미탐(false negative):** 실제로는 있는데 "없다"고 답하는 것입니다. 블룸 필터는 미탐이 없습니다.
> - **비트 배열:** 0과 1만 담는 긴 칸 줄입니다. Redis에서는 String 하나에 `SETBIT`, `GETBIT`으로 칸을 켜고 읽습니다.
> - **해시 함수:** 값을 넣으면 정해진 숫자를 돌려주는 함수입니다. 같은 값은 늘 같은 숫자가 나옵니다.
> - **캐시 관통(cache penetration):** DB에도 없는 키를 계속 물어서, 캐시에 안 들어가고 매번 DB까지 가는 현상입니다.
> - **Redisson:** 자바용 Redis 클라이언트입니다. 락, 블룸 필터 같은 것을 객체로 쓸 수 있게 만들어 둔 라이브러리입니다.

---

## 1. 블룸 필터가 무엇인가

클럽 입구의 문지기를 떠올리면 됩니다. 문지기는 회원 명부를 다 외우지 못하고, 회원들의 특징 몇 개만 기억합니다. 그래서 처음 보는 특징의 사람은 "회원 아님"이라고 확실히 돌려보냅니다. 특징이 다 맞는 사람은 "회원일 수도 있다"며 안으로 보내고, 안에서 명부(DB)를 확인합니다.

블룸 필터가 답하는 것은 두 가지뿐입니다.

| 필터의 답 | 뜻 | 틀릴 수 있나 |
| --- | --- | --- |
| 없다 | 확실히 없음 | 안 틀림 |
| 있다 | 있을 수도 있음 | 가끔 틀림(오탐) |

이게 쓸모 있는 이유는 메모리입니다. 상품 번호 10만 개를 넣고 오탐 1%로 만들면 약 117KB입니다(3장에서 실제로 잰 값). 같은 번호를 Redis Set에 다 넣는 것보다 훨씬 작습니다. 대신 "정확히 있다"는 답은 포기합니다.

---

## 2. 안에서 어떻게 동작하나

### 2.1 넣기와 찾기

블룸 필터는 처음에 전부 0인 비트 배열 하나입니다. 값 하나를 넣을 때는 해시 함수 여러 개로 위치 여러 개를 구해서 그 칸을 1로 켭니다.

칸 16개, 해시 3개짜리로 손으로 따라가 봅니다. 위치 숫자는 예로 든 것입니다.

```
처음          0000 0000 0000 0000

"사과" 넣기   해시 → 1, 5, 11
              0100 0100 0001 0000

"포도" 넣기   해시 → 3, 5, 14
              0101 0100 0001 0010     (5번 칸은 이미 1이라 그대로)

"수박" 찾기   해시 → 2, 5, 11
              2번 칸이 0  →  "없다" (확실함)

"배" 찾기     해시 → 1, 3, 14
              셋 다 1     →  "있다"  하지만 "배"는 넣은 적 없음. 이게 오탐
```

"없다"가 확실한 이유는, 넣었다면 그 칸들이 반드시 1로 켜져 있어야 하기 때문입니다. 칸 하나라도 0이면 넣은 적이 없는 것입니다.

"있다"가 틀릴 수 있는 이유는, 다른 값들이 켜 둔 칸이 우연히 겹칠 수 있기 때문입니다. "배"의 칸 1, 3, 14는 "사과"와 "포도"가 나눠서 켠 칸입니다.

### 2.2 지울 수 없다

"사과"를 지우려고 1, 5, 11번 칸을 0으로 끄면, 5번 칸을 같이 쓰던 "포도"도 "없다"가 됩니다. 넣은 값을 "없다"고 하면 블룸 필터의 약속(미탐 없음)이 깨집니다. 그래서 블룸 필터는 넣기만 되고 지우기가 안 됩니다. Redisson의 `RBloomFilter`에도 지우는 메서드가 없습니다.

### 2.3 크기는 미리 정한다

비트 배열이 작은데 값을 많이 넣으면 칸이 거의 다 1이 되고, 아무거나 물어도 "있다"가 나옵니다. 그래서 만들 때 "몇 개 넣을지(n)"와 "오탐을 몇 %까지 받을지(p)"를 정하면, 거기에 맞는 칸 수(m)와 해시 개수(k)가 정해집니다.

```
m = -n × ln(p) / (ln 2)²
k = (m / n) × ln 2
```

n = 10만, p = 1%를 넣으면 m은 958,505칸, k는 6.6이라 7개입니다. 3장에서 Redisson이 돌려준 값과 같습니다. 대략 "1% 오탐이면 값 하나에 약 9.6비트"로 기억하면 됩니다.

| 넣을 개수 | 오탐 1% 크기 |
| --- | --- |
| 10만 개 | 약 117KB |
| 100만 개 | 약 1.1MB |
| 1억 개 | 약 114MB |

1억 개 줄은 위 식으로 계산한 값입니다. 직접 만들어 보지는 않았습니다.

---

## 3. Redisson getBloomFilter 써 보기

### 3.1 Redis 7.4에는 블룸 필터 명령이 없다

brunosong-redis에서 블룸 필터 명령을 쳐 보면 이렇게 나옵니다.

```
127.0.0.1:6379> BF.ADD lab:x a
(error) ERR unknown command 'BF.ADD'
127.0.0.1:6379> MODULE LIST
(empty array)
```

`BF.ADD`는 RedisBloom 모듈의 명령이라 오픈소스 Redis 7.4에는 없습니다. Redisson의 블룸 필터는 이 모듈을 쓰지 않습니다. Redis의 기본 명령인 `SETBIT`, `GETBIT`으로 클라이언트 쪽에서 블룸 필터를 직접 만듭니다. 그래서 아무 Redis에서나 됩니다.

### 3.2 준비

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson</artifactId>
    <version>3.45.1</version>
</dependency>
```

```java
package com.example.cachewrite;

import org.redisson.Redisson;
import org.redisson.api.RedissonClient;
import org.redisson.config.Config;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RedissonConfig {

    @Bean(destroyMethod = "shutdown")
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useSingleServer().setAddress("redis://localhost:6379");
        return Redisson.create(config);
    }
}
```

stock-lab처럼 `redisson-spring-boot-starter`를 쓰면 이 빈을 스타터가 만들어 줍니다.

### 3.3 메서드

```java
RBloomFilter<Long> ids = redisson.getBloomFilter("lab:product-ids");   // 1. 이름으로 객체를 얻음. 아직 Redis에는 아무것도 안 생김

ids.tryInit(100_000L, 0.01);     // 2. 10만 개, 오탐 1%로 만듦. 처음이면 true, 이미 있으면 false
ids.add(1L);                     // 3. 하나 넣기. 칸이 새로 켜졌으면 true
ids.add(List.of(2L, 3L, 4L));    // 4. 여러 개 한 번에 넣기. 새로 켜진 개수를 돌려줌
ids.contains(1L);                // 5. 있나? true면 "있을 수도", false면 "확실히 없음"
ids.count();                     // 6. 지금까지 넣은 개수의 추정값
```

`getBloomFilter()`는 객체를 돌려줄 뿐이고, `tryInit()`을 불러야 Redis에 설정이 생깁니다.

`tryInit()` 없이 부르면 어떻게 되는지도 돌려 봤습니다.

```
add(1)      → RedisException: Unexpected exception while processing command
contains(1) → false     # 예외 없이 "없다"
```

`add()`는 예외라서 바로 알아챕니다. 문제는 `contains()`입니다. 조용히 false를 돌려주니, 필터를 안 만든 채 배포하면 있는 상품까지 전부 "없음"으로 나갑니다.

### 3.4 돌려 본 결과

10만 개, 1%로 만들고 1부터 10만까지 넣은 뒤, 넣은 10만 개와 안 넣은 10만 개(100만 1 ~ 110만)를 하나씩 물어봤습니다.

> [!example]- 실행 결과
> ```
> 첫 tryInit = true
> getSize(비트 수) = 958505
> getHashIterations(해시 개수) = 7
> getExpectedInsertions = 100000, getFalseProbability = 0.01
> add(1) = true, 다시 add(1) = false
> contains(1) = true, contains(99999999) = false
> 2 ~ 100,000 한 번에 add, 새로 켜진 것 = 99798, 걸린 시간(ms) = 1895
> count(추정 개수) = 100002
> 넣은 10만 개 중 '없다'고 한 것 = 0
> 안 넣은 10만 개 중 '있다'고 한 것 = 1125 (1.125%)
> ```

볼 것은 네 가지입니다.

1. 넣은 10만 개 중 "없다"는 0개입니다. 미탐이 없습니다.
2. 안 넣은 10만 개 중 1,125개(1.125%)가 "있다"였습니다. 정한 1%와 비슷합니다.
3. 99,999개를 넣었는데 "새로 켜진 것"은 99,798개입니다. 201개는 넣기 전에 이미 칸이 다 켜져 있어서 "이미 있다"로 판단된 것입니다. 그래서 `add()`가 false라고 "진짜 중복"이라는 뜻은 아닙니다.
4. `count()`는 100,002로, 정확한 개수가 아니라 켜진 칸 수로 거꾸로 계산한 추정값입니다.

### 3.5 Redis에 무엇이 생겼나

같은 상태에서 redis-cli로 봤습니다.

```
127.0.0.1:6379> TYPE lab:product-ids
string                           # 비트 배열은 그냥 String
127.0.0.1:6379> STRLEN lab:product-ids
(integer) 119814                 # 958,505비트 ÷ 8 = 약 117KB
127.0.0.1:6379> BITCOUNT lab:product-ids
(integer) 496739                 # 켜진 칸. 전체의 약 절반
127.0.0.1:6379> HGETALL {lab:product-ids}:config
1) "size"
2) "958505"
3) "hashIterations"
4) "7"
5) "expectedInsertions"
6) "100000"
7) "falseProbability"
8) "0.01"
127.0.0.1:6379> TTL lab:product-ids
(integer) -1                     # 만료 없음
```

Redisson은 키 두 개를 만듭니다. 비트 배열(`lab:product-ids`)과 설정 Hash(`{lab:product-ids}:config`)입니다. 설정 키 이름의 `{}`는 클러스터에서 두 키가 같은 노드에 놓이게 하는 해시 태그입니다.

`add()`를 부르면 Redisson이 값의 해시로 칸 위치 7개를 계산해서, Lua 스크립트 하나로 설정을 확인하고 `SETBIT`을 7번 합니다. 3.6의 에러 메시지에 그 스크립트가 보입니다.

---

## 4. 캐시 관통 막기에 실제로 쓰기

캐시 관통은 DB에도 없는 번호를 계속 묻는 것입니다. 캐시에 넣을 값이 없으니 매번 DB까지 갑니다. 누가 일부러 없는 번호를 바꿔 가며 보내면 캐시가 소용없습니다. 블룸 필터를 캐시 앞에 두면 "확실히 없는" 번호는 캐시도 DB도 안 보고 돌려보냅니다.

```
요청 → 블룸 필터 ─ 없다 → 바로 "없음" 응답
              └─ 있다 → 캐시 → (없으면) DB
```

### 4.1 코드

```java
package com.example.cachewrite;

import org.redisson.api.RBloomFilter;
import org.redisson.api.RedissonClient;
import org.springframework.boot.context.event.ApplicationReadyEvent;
import org.springframework.context.event.EventListener;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.util.List;
import java.util.NoSuchElementException;
import java.util.concurrent.atomic.AtomicInteger;

@Service
public class ProductQueryService {

    private final JdbcTemplate jdbc;
    private final StringRedisTemplate redis;
    private final RBloomFilter<Long> productIds;
    final AtomicInteger dbQueries = new AtomicInteger();   // DB에 몇 번 갔나 세려고 둠

    public ProductQueryService(JdbcTemplate jdbc, StringRedisTemplate redis, RedissonClient redisson) {
        this.jdbc = jdbc;
        this.redis = redis;
        this.productIds = redisson.getBloomFilter("lab:bf:product-ids");
    }

    // 앱이 뜰 때 한 번: 필터를 만들고, DB에 있는 상품 번호를 전부 넣음
    @EventListener(ApplicationReadyEvent.class)
    public void loadFilter() {
        if (productIds.tryInit(1_000_000L, 0.01)) {                 // 처음 만들 때만 true
            List<Long> ids = jdbc.queryForList("select id from product", Long.class);
            productIds.add(ids);
        }
    }

    // 상품을 새로 만들 때마다 필터에도 넣음
    public void create(long id, String name, int price) {
        jdbc.update("insert into product values (?, ?, ?)", id, name, price);
        productIds.add(id);
    }

    public String findName(long id) {
        // 1. 필터가 "없다"고 하면 확실히 없음. 캐시도 DB도 안 봄
        if (!productIds.contains(id)) {
            throw new NoSuchElementException("상품 없음: " + id);
        }

        // 2. "있을 수도 있다"면 평소처럼 캐시, 그다음 DB
        String cached = redis.opsForValue().get("lab:bf:product:" + id);
        if (cached != null) return cached;

        dbQueries.incrementAndGet();
        List<String> rows = jdbc.queryForList("select name from product where id = ?", String.class, id);
        if (rows.isEmpty()) {
            throw new NoSuchElementException("상품 없음: " + id);    // 필터가 틀린 드문 경우
        }
        redis.opsForValue().set("lab:bf:product:" + id, rows.get(0), Duration.ofMinutes(10));
        return rows.get(0);
    }
}
```

볼 것은 세 군데입니다.

1. `loadFilter()`: 필터는 처음에 비어 있으니, DB에 이미 있는 번호를 한 번 다 넣어야 합니다. 안 넣으면 있는 상품도 "없다"가 됩니다. 실무에서 수천만 건이면 `select id` 한 번에 다 읽지 않고 나눠서 읽어 넣습니다.
2. `create()`: 새 상품을 만들 때 필터에도 넣습니다. 빠뜨리면 새 상품이 "없음"으로 나갑니다. 이건 오탐이 아니라 진짜 장애입니다.
3. `findName()`의 `rows.isEmpty()`: 필터가 "있다"고 했는데 DB에 없는 경우입니다. 1% 오탐이 여기로 옵니다. 이것도 처리해 둬야 합니다.

### 4.2 돌려 본 결과

DB에 상품 1,000개(1 ~ 1000번)를 넣고 앱을 띄운 뒤 조회했습니다.

> [!example]- 실행 결과
> ```
> DB 상품 수 = 1000
> findName(5) = item-5, DB 조회 수 = 1
> findName(5) 다시 = item-5, DB 조회 수 = 1
> 없는 번호 1만 개 조회 -> 없음 응답 10000개, DB 조회 수 = 1
> 새 상품 뒤 findName(2000000) = new-item, DB 조회 수 = 2
> ```

없는 번호 1만 개를 물었는데 DB 조회 수는 1에서 늘지 않았습니다. 필터가 없었다면 1만 번 DB에 갔을 것입니다. 새로 만든 상품은 필터에 들어갔으니 정상으로 조회됐습니다.

---

## 5. 쓸 때 조심할 것

### 5.1 예상 개수를 넘기면 오탐이 폭발한다

10만 개로 만든 필터에 30만 개를 넣고 다시 쟀습니다.

> [!example]- 실행 결과
> ```
> 30만 개 넣은 뒤 안 넣은 10만 개 중 '있다' = 43868 (43.868%)
> ```

1%로 만든 필터가 44%를 틀립니다. 이 정도면 없는 번호의 절반 가까이가 DB로 갑니다. 그래서 `tryInit`의 예상 개수는 지금 개수가 아니라 앞으로 늘어날 개수까지 넉넉히 잡습니다.

### 5.2 크기는 나중에 못 바꾼다

이미 만든 필터에 다른 값으로 `tryInit`을 또 부르면 false가 나오고 아무것도 안 바뀝니다. 그런데 그 객체로 `add()`를 하면 에러가 납니다.

> [!example]- 실행 결과
> ```
> 첫 tryInit = true
> 두 번째 tryInit = false
> add 실패: ERR user_script:1: Bloom filter config has been changed ...
> 새로 얻은 객체로 add = true
> ```

실패한 `tryInit`이 객체 안의 값(칸 수, 해시 개수)만 새 값으로 바꿔 놓아서, Redis에 있는 설정과 어긋났기 때문입니다. `getBloomFilter()`로 객체를 새로 얻으면 다시 됩니다. 이건 Redisson 3.45.1에서 직접 본 동작입니다.

크기를 늘려야 하면 새 이름으로 더 큰 필터를 만들고, DB 번호를 다시 다 넣은 뒤, 코드가 새 이름을 보게 바꿉니다.

### 5.3 지운 데이터는 필터에 남는다

상품을 지워도 필터에서는 못 뺍니다. 그 번호는 계속 "있을 수도"가 나와서 DB까지 갑니다. 틀린 답은 아니고 DB에 한 번 더 갈 뿐입니다. 지운 것이 많이 쌓이면 오탐이 늘어난 것과 같으니, 5.2처럼 주기적으로 새로 만들어 바꿉니다.

### 5.4 "없다"를 믿는 곳에만 쓴다

필터에 빠진 번호가 있으면 있는 상품을 "없음"으로 돌려보냅니다. 처음 적재, 새 상품 추가를 하나라도 빠뜨리면 생기는 일이라, 이 두 곳이 가장 중요합니다. 필터가 비었거나 Redis가 죽었을 때 "없음"으로 막을지, 필터를 건너뛰고 DB로 갈지도 정해 둬야 합니다. 3.3에서 본 것처럼 `tryInit()`을 안 한 필터는 `contains()`가 예외 없이 false를 돌려주므로, 처음 적재가 끝나기 전에는 필터를 건너뛰게 해 두는 편이 안전합니다.

---

## 6. 다른 선택지

| | Redisson RBloomFilter | RedisBloom (`BF.ADD`) | Guava BloomFilter |
| --- | --- | --- | --- |
| 어디에 있나 | Redis (SETBIT으로 직접 만듦) | Redis 모듈 명령 | 앱 메모리 |
| Redis 요구 | 아무 Redis | 모듈이 있어야 함 | 필요 없음 |
| 서버 여러 대 | 같이 씀 | 같이 씀 | 서버마다 따로 만들어야 함 |
| 앱 재시작 | 남아 있음 | 남아 있음 | 사라짐, 다시 만들어야 함 |
| 크기 | 처음에 고정 | 다 차면 새 층을 붙여 늘릴 수 있음 | 처음에 고정 |

RedisBloom은 Redis Stack에 들어 있었고, Redis 8부터는 기본 Redis에 들어갔습니다. brunosong-redis는 7.4.9라서 3.1처럼 `BF.ADD`가 없습니다. RedisBloom에는 지우기가 되는 쿠쿠 필터(`CF.ADD`, `CF.DEL`)도 있습니다.

캐시 관통만 막을 거라면 블룸 필터 전에 더 간단한 방법이 있습니다. DB에 없다는 결과를 "없음" 값으로 30초쯤 짧게 캐시하는 것입니다. 다만 공격자가 번호를 계속 바꿔 보내면 "없음" 키가 끝없이 늘어나서, 그때 블룸 필터를 앞에 둡니다. 이 흐름은 [[캐시 스템피드]] 3장에도 있습니다.

---

## 정리

- 블룸 필터는 "있나?"에 "확실히 없다" 또는 "있을 수도 있다"로 답합니다. 미탐은 없고 오탐은 있습니다.
- 값을 넣으면 해시 여러 개로 구한 칸을 1로 켜고, 찾을 때 칸 하나라도 0이면 "없다"입니다. 칸을 같이 쓰기 때문에 지우기가 안 됩니다.
- `redisson.getBloomFilter(이름)`은 Redisson의 블룸 필터 객체를 얻는 메서드입니다. `tryInit(예상 개수, 오탐률)`을 한 번 불러야 만들어집니다.
- Redisson은 RedisBloom 모듈 없이 String 하나에 `SETBIT`으로 비트 배열을 만들고, 설정은 `{이름}:config` Hash에 둡니다. 10만 개, 1%는 약 117KB였습니다.
- 캐시 관통을 막으려면 앱이 뜰 때 기존 번호를 다 넣고, 새로 만들 때마다 넣고, 조회 맨 앞에서 `contains`가 false면 바로 돌려보냅니다.
- 예상 개수를 넘기면 오탐이 크게 늘고(3배 넣으니 44%), 크기는 못 바꾸므로 새 이름으로 다시 만들어 바꿉니다.

---

## 복습

> [!quote] 한 줄 요약
> 블룸 필터는 "확실히 없다"만 믿을 수 있는 작은 비트 배열이고, Redisson getBloomFilter는 그걸 Redis String 위에 만들어 캐시 앞에서 없는 키를 걸러 냅니다.

외울 골격:

```
넣기: 해시 k개 → 칸 k개를 1로
찾기: 칸 하나라도 0 → 확실히 없음 / 다 1 → 있을 수도
크기: n개, 오탐 p → 칸 수 m, 해시 k (1%면 값 하나에 약 9.6비트)

RBloomFilter<Long> f = redisson.getBloomFilter("product-ids");
f.tryInit(1_000_000L, 0.01);   // 한 번만
f.add(id);                     // 처음 적재 + 새로 만들 때
if (!f.contains(id)) → 바로 "없음"
```

> [!question]- 1. 블룸 필터가 "없다"고 하면 믿어도 되는 이유는 무엇인가요?
> 넣은 값이라면 그 값의 칸들이 반드시 1로 켜져 있어야 합니다. 칸 하나라도 0이면 넣은 적이 없는 것이라 "없다"는 틀리지 않습니다.

> [!question]- 2. 블룸 필터에서 값을 지울 수 없는 이유는 무엇인가요?
> 여러 값이 같은 칸을 나눠 쓰기 때문입니다. 한 값의 칸을 0으로 끄면 그 칸을 같이 쓰던 다른 값도 "없다"가 되어 미탐이 생깁니다.

> [!question]- 3. brunosong-redis에는 BF.ADD가 없는데 Redisson 블룸 필터는 왜 되나요?
> Redisson은 RedisBloom 모듈을 쓰지 않고, Redis 기본 명령인 SETBIT과 GETBIT으로 String 하나에 비트 배열을 만들기 때문입니다. 설정은 `{이름}:config` Hash에 따로 둡니다.

> [!question]- 4. 캐시 관통을 블룸 필터로 막을 때 꼭 챙겨야 하는 두 곳은 어디인가요?
> 앱이 뜰 때 DB에 있는 번호를 전부 넣는 처음 적재와, 새 데이터를 만들 때마다 넣는 것입니다. 하나라도 빠지면 있는 데이터를 "없음"으로 돌려보냅니다.

> [!question]- 5. 10만 개로 만든 필터에 30만 개를 넣으면 어떻게 되나요?
> 칸이 대부분 1이 되어 오탐이 크게 늘어납니다. 실습에서는 1%로 만든 필터가 44%를 틀렸습니다. 크기는 바꿀 수 없으니 새 이름으로 더 큰 필터를 만들어 다시 넣고 바꿉니다.
