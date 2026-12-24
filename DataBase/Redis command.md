---
tags:
  - REDIS
---

# Redis command

> 관련 문서: [[캐시 스템피드]], [[NoSQL]]

레디스 자료구조별 명령을 정리했습니다. redis-cli로 실행한 결과와 Jedis로 같은 동작을 하는 코드를 같이 적었습니다. 명령마다 큰 서비스에서 실제로 쓰는 모양의 예제를 하나씩 붙였습니다.

redis-cli 결과는 Redis 7.4에서 직접 친 값입니다. Jedis 코드는 Jedis 4 이상 기준입니다.

이 글에서는 다음을 다룹니다.

1. Strings
2. Lists
3. Sets
4. Sorted sets
5. Hashes
6. Geospatial
7. Bitmap
8. 운영에서 조심할 명령

> [!info] 미리 알아둘 용어
> - **원자적 연산:** 중간에 다른 명령이 끼어들 수 없는 연산입니다. 레디스는 명령을 하나씩 차례로 처리하므로 INCR 같은 명령이 원자적입니다.
> - **키 네이밍:** `users:100:name`처럼 콜론으로 계층을 표현하는 것이 레디스의 관례입니다.
> - **TTL:** 키가 살아 있는 시간입니다. 지나면 키가 지워집니다.
> - **시간 복잡도:** 데이터가 N개일 때 명령이 얼마나 오래 걸리는지입니다. O(1)은 N과 상관없이 일정, O(N)은 N에 비례, O(log N)은 N이 커져도 조금씩만 늘어납니다.
> - **Pipeline:** 여러 명령을 응답을 기다리지 않고 몰아서 보내는 방식입니다.

---

## 1. Strings

- 거의 캐시 목적으로 씁니다
- 가장 기본 타입으로 text, byte를 저장합니다. 값 하나는 최대 512MB입니다
- 증가와 감소에 대한 원자적 연산(increment/decrement)을 제공합니다

| 명령 | 시간 복잡도 |
|---|---|
| SET, GET, SETNX, INCR, DECR | O(1) |
| MGET | O(N), N은 키 개수 |

### SET

값을 저장합니다.

```
127.0.0.1:6379> SET users:100:name "bruno"
OK
127.0.0.1:6379> GET users:100:name
"bruno"
```

```java
try (var jedisPool = new JedisPool("127.0.0.1", 6379)) {
    try (Jedis jedis = jedisPool.getResource()) {
        jedis.set("users:500:email", "user@example.com");
    }
}

// Redis Monitor
1732420624.304776 [0 172.17.0.1:35986] "SET" "users:500:email" "user@example.com"
1732420624.307111 [0 172.17.0.1:35986] "QUIT"
```

### SET에 만료 걸기: EX, TTL

캐시는 거의 다 만료 시간을 같이 겁니다. `EX`는 초, `PX`는 밀리초입니다.

```
127.0.0.1:6379> SET product:1 "{\"name\":\"keyboard\"}" EX 60
OK
127.0.0.1:6379> TTL product:1
(integer) 59
127.0.0.1:6379> TTL users:100:name
(integer) -1
127.0.0.1:6379> TTL nokey
(integer) -2
127.0.0.1:6379> GET nokey
(nil)
```

- TTL이 양수면 남은 초입니다. 친 시점에 따라 60이나 59가 나옵니다.
- `-1`은 키는 있는데 만료가 없다는 뜻입니다.
- `-2`는 키가 없다는 뜻입니다.

없는 키를 GET하면 `(nil)`이 옵니다. Jedis에서는 `null`이 옵니다. 캐시 miss를 이것으로 판단합니다.

#### 예제: 상품 상세 캐시 (Cache-Aside)

```java
public String getProduct(Jedis jedis, long id) {
    String key = "product:" + id;
    String cached = jedis.get(key);
    if (cached != null) {
        return cached;                          // hit
    }
    String json = productRepository.findJson(id);   // miss -> DB
    jedis.setex(key, 600, json);                // SET key json EX 600
    return json;
}
```

초당 수만 번 읽히는 상품이면 이 코드에서 키가 만료되는 순간 DB로 요청이 몰립니다. 이 문제는 [[캐시 스템피드]]에 따로 정리했습니다.

### SETNX

값이 없을 때만 저장합니다.

```
127.0.0.1:6379> set users:100:name "bruno"
OK
127.0.0.1:6379> setnx users:100:name song
(integer) 0
127.0.0.1:6379> setnx users:300:name kim
(integer) 1
127.0.0.1:6379> set users:300:name kim nx // SET에서 옵션으로 사용가능
(nil)
```

SETNX는 성공하면 `1`, 이미 있으면 `0`을 돌려줍니다. `SET ... NX`는 성공하면 `OK`, 이미 있으면 `(nil)`입니다. 같은 일을 하는데 돌려주는 값이 다릅니다.

Redis 문서는 SETNX를 2.6.12부터 쓰지 말 것(deprecated)으로 적고 `SET ... NX`를 권합니다. `SET ... NX EX 3`처럼 만료를 한 명령에 같이 걸 수 있기 때문입니다. SETNX 다음에 EXPIRE를 따로 보내면, 그 사이에 서버가 죽었을 때 만료 없는 키가 남습니다.

반대로 `XX`는 키가 있을 때만 저장합니다.

```
127.0.0.1:6379> SET users:300:name lee XX
OK
127.0.0.1:6379> GET users:300:name
"lee"
```

#### 예제: 분산 락

서버 수십 대 중 한 대만 어떤 일을 하게 할 때 `SET NX EX`를 씁니다.

```
127.0.0.1:6379> SET lock:stampede:lesson:1 a1b2 NX EX 3
OK
127.0.0.1:6379> SET lock:stampede:lesson:1 c3d4 NX EX 3
(nil)
```

먼저 보낸 쪽만 `OK`를 받습니다. 3초 뒤에는 키가 저절로 사라집니다. 락을 풀 때 주의할 점은 [[캐시 스템피드]] 4.2에 있습니다.

### GET

조회합니다.

```
127.0.0.1:6379> SET users:100:name "bruno"
OK
127.0.0.1:6379> SET users:100:name song
OK
127.0.0.1:6379> get users:100:name
"song"
```

SET은 이미 있는 키를 그냥 덮어씁니다. 그래서 마지막에 넣은 `song`이 나옵니다. 덮어쓰면 그 키에 걸려 있던 TTL도 사라집니다.

```java
try (var jedisPool = new JedisPool("127.0.0.1", 6379)) {
    try (Jedis jedis = jedisPool.getResource()) {
        jedis.set("users:500:email", "user@example.com");

        String userEmail = jedis.get("users:500:email");
        System.out.println(userEmail);
    }
}

// Console
user@example.com
```

### MGET

여러 개의 키를 한 번에 가져옵니다.

```
127.0.0.1:6379> set users:200:name bruno
OK
127.0.0.1:6379> set users:200:email user2@example.com
OK
127.0.0.1:6379> mget users:200:name users:200:email
1) "bruno"
2) "user2@example.com"
```

없는 키가 섞여 있으면 그 자리에 `(nil)`이 옵니다. 결과 순서는 요청한 키 순서와 같습니다.

```
127.0.0.1:6379> mget users:200:name users:200:email users:999:name
1) "bruno"
2) "user2@example.com"
3) (nil)
```

```java
 try (var jedisPool = new JedisPool("127.0.0.1", 6379)) {
    try (Jedis jedis = jedisPool.getResource()) {
        jedis.set("users:300:email", "user@example.com");
        jedis.set("users:300:name", "brunosong");
        jedis.set("users:300:age", "40");

        List<String> userInfo = jedis.mget("users:300:email", "users:300:name", "users:300:age");
        System.out.println(userInfo);
    }
}

// Console
[user@example.com, brunosong, 40]
```

#### 예제: 피드 화면의 상품 20개

피드 화면 하나에 상품 카드가 20개 있으면, GET을 20번 보내는 대신 MGET 한 번으로 가져옵니다. 왕복이 20번에서 1번이 됩니다. 결과 리스트에서 `null`인 자리만 DB에서 읽어 채웁니다.

Redis Cluster에서는 MGET의 키가 모두 같은 슬롯에 있어야 합니다. 키 이름에 `{user:200}:name`처럼 중괄호(해시 태그)를 넣으면 중괄호 안 글자로만 슬롯을 정해서 같은 슬롯에 모을 수 있습니다.

### INCR, DECR

INCR은 원자적으로 숫자를 증가시키고, DECR은 감소시킵니다.

```
127.0.0.1:6379> incr counter
(integer) 1
127.0.0.1:6379> incr counter
(integer) 2
127.0.0.1:6379> incr counter
(integer) 3
127.0.0.1:6379> incrby counter 10
(integer) 13
```

아래 Java 코드는 위 redis-cli에서 `counter`를 13까지 올린 다음에 돌린 결과입니다. 그래서 14부터 나옵니다.

```java
try (var jedisPool = new JedisPool("127.0.0.1", 6379)) {
    try (Jedis jedis = jedisPool.getResource()) {
        long counter = jedis.incr("counter");
        System.out.println(counter);
        
        counter = jedis.incrBy("counter", 10L);
        System.out.println(counter);
        
        counter = jedis.decr("counter");
        System.out.println(counter);

        counter = jedis.decrBy("counter", 10L);
        System.out.println(counter);
    }
}

//Console
14
24
23
13
```

숫자가 아닌 값에 INCR을 하면 에러가 납니다. 없는 키에 INCR을 하면 0에서 시작해서 1이 됩니다.

```
127.0.0.1:6379> SET name bruno
OK
127.0.0.1:6379> INCR name
(error) ERR value is not an integer or out of range
```

#### 예제: 사용자별 분당 요청 수 제한

API 하나를 사용자마다 1분에 100번까지만 허용한다고 해 보겠습니다. 키에 분 단위 시각을 넣고 INCR합니다.

```
127.0.0.1:6379> INCR rate:user:1:202612041010
(integer) 1
127.0.0.1:6379> EXPIRE rate:user:1:202612041010 60
(integer) 1
127.0.0.1:6379> INCR rate:user:1:202612041010
(integer) 2
```

```java
public boolean allow(Jedis jedis, long userId) {
    String minute = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMddHHmm"));
    String key = "rate:user:" + userId + ":" + minute;

    long count = jedis.incr(key);
    if (count == 1) {
        jedis.expire(key, 60);      // 처음 만든 요청만 만료를 걺
    }
    return count <= 100;
}
```

서버가 수십 대여도 INCR은 원자적이라 같은 사용자의 101번째 요청은 어느 서버로 오든 101을 받습니다. GET으로 읽고 +1 해서 SET하면, 두 서버가 같은 값을 읽고 둘 다 같은 값을 써서 숫자가 빠집니다.

INCR과 EXPIRE 사이에 서버가 죽으면 만료 없는 키가 남을 수 있습니다. 키에 분이 들어 있어서 그 키는 다시 쓰이지 않지만 메모리에 남습니다. 꼼꼼하게 하려면 두 명령을 Lua 스크립트나 MULTI로 묶습니다.

### Pipeline

명령을 한 번에 몰아서 보낼 때 씁니다. 명령마다 왕복하지 않으므로 네트워크 왕복 횟수가 줄어듭니다.

```java
Pipeline pipeline = jedis.pipelined();
pipeline.set("users:700:email", "user@example.com");
pipeline.set("users:700:name", "brunosong");
pipeline.set("users:700:age", "40");
List<Object> objects = pipeline.syncAndReturnAll();
objects.forEach(System.out::println);

// Redis Monitor
1732421811.102600 [0 172.17.0.1:58446] "SET" "users:700:email" "user@example.com"
1732421811.102618 [0 172.17.0.1:58446] "SET" "users:700:name" "brunosong"
1732421811.102652 [0 172.17.0.1:58446] "SET" "users:700:age" "40"
1732421811.105575 [0 172.17.0.1:58446] "QUIT"

/// Console
OK
OK
OK
```

Pipeline은 보내는 방식만 바꿉니다. 세 명령이 하나로 묶여 원자적으로 도는 것은 아니라서, 다른 클라이언트의 명령이 중간에 끼어들 수 있습니다. 묶어서 원자적으로 돌려야 하면 MULTI/EXEC 트랜잭션이나 Lua 스크립트를 씁니다.

#### 예제: 왕복이 왜 문제인가

앱 서버와 Redis 사이 왕복이 1ms라고 해 보겠습니다. 명령 1,000개를 하나씩 보내면 왕복만 1,000ms입니다. Pipeline으로 몰아 보내면 왕복은 몇 번으로 줄어듭니다. Redis가 명령을 처리하는 시간은 그대로지만, 보통 왕복 시간이 훨씬 큽니다.

| 방식 | 왕복 횟수 | 왕복에 드는 시간 (1ms 가정) |
|---|---|---|
| 하나씩 1,000번 | 1,000 | 1,000ms |
| Pipeline 한 번 | 1 (보내는 양이 크면 몇 번으로 나뉨) | 몇 ms |
| 내 결과 | | |

---

## 2. Lists

- 순서가 있는 문자열 목록입니다. 양 끝에 넣고 빼는 것이 빠릅니다
- Queue와 Stack을 구현할 수 있습니다

내부는 Linked List 구조입니다. 정확히는 Redis 3.2부터 작은 배열 덩어리를 연결 리스트로 이은 quicklist이고, 원소가 적으면 listpack 하나에 담깁니다. 그래서 양 끝 넣고 빼기는 O(1)이고, 가운데 n번째를 찾는 LINDEX는 O(N)입니다.

| 명령 | 시간 복잡도 |
|---|---|
| LPUSH, RPUSH, LPOP, RPOP, LLEN | O(1) (넣는 값 하나당) |
| LRANGE | O(S+N), S는 시작 위치까지 거리, N은 가져오는 개수 |
| LTRIM | O(N), N은 지우는 개수 |
| LINDEX | O(N) |

### LPUSH, RPUSH

LPUSH는 왼쪽(머리)에, RPUSH는 오른쪽(꼬리)에 값을 넣습니다. 돌려주는 값은 넣은 뒤 리스트 길이입니다.

```
127.0.0.1:6379> rpush list1 100
(integer) 1
127.0.0.1:6379> lpush list1 50
(integer) 2
127.0.0.1:6379> lrange list1 0 -1
1) "50"
2) "100"
```

### RPUSH + RPOP: Stack

같은 쪽으로 넣고 같은 쪽에서 빼면 스택이 됩니다.

```
127.0.0.1:6379> rpush stack1 100
(integer) 1
127.0.0.1:6379> rpush stack1 200
(integer) 2
127.0.0.1:6379> rpush stack1 300
(integer) 3
127.0.0.1:6379> rpop stack1
"300"
127.0.0.1:6379> rpop stack1
"200"
127.0.0.1:6379> rpop stack1
"100" 
```

```java
 try (var jedisPool = new JedisPool("127.0.0.1", 6379)) {
    try (Jedis jedis = jedisPool.getResource()) {
	    // stack
        jedis.rpush("stack2", "a");
        jedis.rpush("stack2", "b");
        jedis.rpush("stack2", "c");
		
        System.out.println(jedis.rpop("stack2"));
        System.out.println(jedis.rpop("stack2"));
        System.out.println(jedis.rpop("stack2"));				
   }
}
// Console
c
b
a
```

### RPUSH + LPOP: Queue

한쪽으로 넣고 반대쪽에서 빼면 큐가 됩니다.

```
127.0.0.1:6379> rpush queue1 100
(integer) 1
127.0.0.1:6379> rpush queue1 200
(integer) 2
127.0.0.1:6379> rpush queue1 300
(integer) 3
127.0.0.1:6379> rpush queue1 400
(integer) 4
127.0.0.1:6379> lpop queue1
"100"
127.0.0.1:6379> lpop queue1
"200"
127.0.0.1:6379> lpop queue1
"300"
127.0.0.1:6379> lpop queue1
"400"
```

```java
// 2. queue
jedis.rpush("queue2", "1");
jedis.rpush("queue2", "2");
jedis.rpush("queue2", "3");

System.out.println(jedis.lpop("queue2"));
System.out.println(jedis.lpop("queue2"));
System.out.println(jedis.lpop("queue2"));

// Console
1
2
3
```

### LLEN

리스트의 길이를 돌려줍니다. 아래는 큐에 100 ~ 400을 넣고 아직 빼기 전에 친 결과입니다.

```
127.0.0.1:6379> rpush queue1 100 200 300 400
(integer) 4
127.0.0.1:6379> llen queue1
(integer) 4
```

큐 소비가 밀리는지 볼 때 LLEN을 주기적으로 찍어 봅니다. 길이가 계속 늘면 넣는 속도를 빼는 쪽이 못 따라가는 것입니다.

### LTRIM

지정한 범위만 남기고 나머지를 지웁니다. 최근 N개만 남기는 용도로 자주 씁니다.

```
127.0.0.1:6379> lrange queue1 0 -1
1) "400"
2) "500"
3) "501"
4) "502"
5) "503"
127.0.0.1:6379> ltrim queue1 0 2
OK
127.0.0.1:6379> lrange queue1 0 -1
1) "400"
2) "500"
3) "501"
127.0.0.1:6379> rpush queue1 507
(integer) 4
127.0.0.1:6379> lrange queue1 0 -1
1) "400"
2) "500"
3) "501"
4) "507"
```

**LTRIM은 한 번 자르고 끝입니다.** 리스트에 "최대 3개" 같은 제한이 걸리는 게 아닙니다. 위에서 자른 뒤 RPUSH 하니 다시 4개가 됐습니다. 개수를 유지하려면 넣을 때마다 LTRIM을 같이 보내야 합니다.

자르는 쪽도 봐야 합니다. 위 예제는 RPUSH로 넣었는데 `0 2`로 잘라서 앞쪽, 즉 가장 오래된 3개를 남겼습니다. RPUSH로 넣으면서 최근 3개를 남기려면 뒤에서 세서 `-3 -1`로 자릅니다.

```
127.0.0.1:6379> RPUSH search:user:1 a b c d e
(integer) 5
127.0.0.1:6379> LTRIM search:user:1 -3 -1
OK
127.0.0.1:6379> LRANGE search:user:1 0 -1
1) "c"
2) "d"
3) "e"
```

#### 예제: 사용자별 최근 본 상품 10개

LPUSH로 머리에 넣고 `0 9`로 자르면 최근 것이 앞에 오는 10개 목록이 됩니다. 아래는 3개만 남기는 모습입니다.

```
127.0.0.1:6379> LPUSH recent:user:1 "/item/1"
(integer) 1
127.0.0.1:6379> LPUSH recent:user:1 "/item/2" "/item/3" "/item/4"
(integer) 4
127.0.0.1:6379> LTRIM recent:user:1 0 2
OK
127.0.0.1:6379> LRANGE recent:user:1 0 -1
1) "/item/4"
2) "/item/3"
3) "/item/2"
```

```java
public void addRecent(Jedis jedis, long userId, String itemPath) {
    String key = "recent:user:" + userId;
    Pipeline p = jedis.pipelined();
    p.lpush(key, itemPath);
    p.ltrim(key, 0, 9);                 // 최근 10개만
    p.expire(key, 60L * 60 * 24 * 30);  // 30일 안 들어오면 키째 정리
    p.sync();
}
```

사용자가 수천만 명이면 키도 수천만 개라, 10개 제한과 만료가 없으면 메모리가 끝없이 늡니다.

### LRANGE

범위를 지정해 조회합니다. `0 -1`이면 전체입니다. `-1`은 마지막, `-2`는 마지막에서 두 번째입니다.

```
127.0.0.1:6379> lrange queue1 0 -1
1) "100"
2) "200"
3) "300"
4) "400"
```

원소가 수십만 개인 리스트에 `0 -1`을 치면 전부를 끌고 옵니다. 화면에 필요한 만큼만 `0 19`처럼 끊어서 가져옵니다.

### BRPOP, BLPOP

값이 없으면 지정한 시간(초) 동안 기다립니다. 폴링 없이 큐를 소비할 때 씁니다.

```
127.0.0.1:6379> lrange queue1 0 -1
1) "400"
2) "500"
3) "501"
4) "507"
127.0.0.1:6379> brpop queue1 30 
1) "queue1"
2) "507"
127.0.0.1:6379> brpop queue1 30 
1) "queue1"
2) "501"
127.0.0.1:6379> brpop queue1 30 
1) "queue1"
2) "500"
127.0.0.1:6379> brpop queue1 30 
1) "queue1"
2) "400"
127.0.0.1:6379> brpop queue1 30 
(nil)
// 30초 동안 대기하다 값이 없으면 (nil)을 돌려줌
```

- 돌려주는 값은 두 개입니다. 값을 꺼낸 키 이름과 값입니다. 키를 여러 개 걸어 두고 기다릴 수 있어서 어느 키에서 나왔는지 같이 알려 줍니다
- 대기 시간을 `0`으로 주면 값이 올 때까지 끝없이 기다립니다
- block이 여러 개라면 먼저 block을 시작한 쪽에 값을 전달합니다
- 메시지 전달 채널로도 쓸 수 있습니다

```java
// 3. block brpop, blpop
List<String> blpop = jedis.blpop(10, "queue:blocking");
if (blpop != null) {
  blpop.forEach(System.out::println);
}

// 계속 기다리면서 받는 예제
while (true) {
    List<String> blpop = jedis.blpop(10, "queue:blocking");
    if (blpop != null) {
        blpop.forEach(System.out::println);
    }    
}
```

10초 동안 값이 올 때까지 기다린 뒤 종료합니다. 그전에 값이 들어오면 출력하고 종료합니다. 값이 왔다면 `blpop`에는 `["queue:blocking", 값]` 두 개가 들어 있어서 두 줄이 찍힙니다. 10초 안에 안 오면 `null`입니다.

BLPOP을 기다리는 동안 그 Jedis 연결은 다른 명령을 못 보냅니다. 소비자 스레드마다 연결을 하나씩 따로 씁니다.

#### 예제: 꺼낸 뒤 죽으면 메시지가 사라진다

BLPOP은 꺼내는 순간 리스트에서 지웁니다. 소비자가 값을 꺼내고 처리하다 죽으면 그 메시지는 어디에도 남지 않습니다.

그래서 꺼내면서 "처리 중" 리스트로 옮기는 LMOVE(블로킹은 BLMOVE, Redis 6.2부터)를 씁니다. 처리가 끝나면 "처리 중"에서 지우고, 소비자가 죽으면 "처리 중"에 남은 것을 다시 넣습니다.

```
127.0.0.1:6379> RPUSH q 1 2
(integer) 2
127.0.0.1:6379> LMOVE q q:processing LEFT RIGHT
"1"
127.0.0.1:6379> LRANGE q:processing 0 -1
1) "1"
```

잃으면 안 되는 메시지가 많고 소비자가 여럿이면 Redis Streams나 Kafka 같은 전용 도구를 쓰는 편이 낫습니다.

---

## 3. Sets

- 순서가 없고 값이 중복되지 않는 문자열 집합입니다
- 쓰는 곳: SNS 팔로우, 블랙리스트, 태그

| 명령 | 시간 복잡도 |
|---|---|
| SADD, SREM | O(1) (값 하나당) |
| SISMEMBER, SCARD | O(1) |
| SMEMBERS | O(N) |
| SINTER | 최악 O(N×M), N은 가장 작은 집합 크기, M은 집합 개수 |

### SADD

값을 추가합니다. 순서를 보장하지 않습니다. 돌려주는 값은 새로 들어간 개수입니다.

```
127.0.0.1:6379> sadd users:100:follow 150 130 120
(integer) 3
127.0.0.1:6379> smembers users:100:follow
1) "120"
2) "130"
3) "150"
```

위에서 정렬된 것처럼 나온 것은 우연에 가깝습니다. 값이 전부 작은 정수이고 개수가 적으면 Redis가 정렬된 정수 배열(intset)에 담아서 그렇습니다. 문자열을 넣으면 넣은 순서와도, 정렬 순서와도 다르게 나올 수 있습니다.

```java
jedis.sadd("users:500:follow", "100","200","300","400");
```

#### 예제: 좋아요 중복 막기

같은 사용자가 같은 글에 좋아요를 두 번 눌러도 한 번만 세야 합니다. SADD가 돌려주는 값으로 처음인지 바로 압니다.

```
127.0.0.1:6379> SADD like:post:1 130
(integer) 1
127.0.0.1:6379> SADD like:post:1 130
(integer) 0
127.0.0.1:6379> SCARD like:post:1
(integer) 1
```

```java
boolean first = jedis.sadd("like:post:" + postId, String.valueOf(userId)) == 1;
if (first) {
    // 처음 누른 경우에만 알림 보내기, 집계 이벤트 보내기
}
```

"이미 눌렀나?"를 먼저 SISMEMBER로 보고 SADD 하면, 두 요청이 동시에 와서 둘 다 "안 눌렀음"을 볼 수 있습니다. SADD 하나로 넣으면서 확인하면 이 틈이 없습니다.

### SREM

값을 삭제합니다.

```
127.0.0.1:6379> srem users:100:follow 120
(integer) 1
```

```java
jedis.srem("users:500:follow","100");
```

### SISMEMBER

값이 있는지 확인합니다.

```
127.0.0.1:6379> sismember users:100:follow 130
(integer) 1
127.0.0.1:6379> sismember users:100:follow 400
(integer) 0
```

```java
boolean sismember1 = jedis.sismember("users:500:follow", "200");
System.out.println(sismember1);
boolean sismember2 = jedis.sismember("users:500:follow", "900");
System.out.println(sismember2);

// Console
true
false
```

집합이 아무리 커도 O(1)입니다. 차단한 사용자 목록(블랙리스트)처럼 "들어 있나?"만 묻는 데 맞습니다.

### SMEMBERS

집합의 값을 전부 조회합니다. 원소가 많으면 한 번에 다 끌고 오므로 주의해야 합니다.

```
127.0.0.1:6379> smembers users:100:follow
1) "130"
2) "150"
```

팔로워가 수백만 명인 계정의 팔로워 집합에 SMEMBERS를 치면, 그걸 다 보내는 동안 Redis가 다른 요청을 못 받습니다. 큰 집합은 SSCAN으로 나눠서 읽습니다 (8장).

### SINTER

두 집합의 공통된 값을 찾습니다. 함께 아는 친구 같은 기능에 씁니다.

```
127.0.0.1:6379> sadd users:200:follow 130 700 800 900
(integer) 4
127.0.0.1:6379> SINTER users:100:follow users:200:follow
1) "130"
```

```java
Set<String> sinter = jedis.sinter("users:500:follow", "users:100:follow");
```

#### 예제: 교집합, 차집합, 결과 저장

```
127.0.0.1:6379> SADD a 1 2 3
(integer) 3
127.0.0.1:6379> SADD b 2 3 4
(integer) 3
127.0.0.1:6379> SINTER a b
1) "2"
2) "3"
127.0.0.1:6379> SDIFF a b
1) "1"
127.0.0.1:6379> SINTERSTORE c a b
(integer) 2
```

- SDIFF a b: a에만 있는 것입니다. "내가 팔로우하는데 나를 팔로우하지 않는 사람"이 이 모양입니다.
- SINTERSTORE: 교집합을 새 키 `c`에 저장하고 개수를 돌려줍니다. 결과를 여러 번 쓸 때 매번 다시 계산하지 않으려고 씁니다.

### SCARD

원소 개수를 조회합니다.

```
127.0.0.1:6379> scard users:100:follow
(integer) 2
```

개수는 Redis가 따로 들고 있어서 O(1)입니다. 개수만 필요할 때 SMEMBERS로 가져와서 세지 않습니다.

---

## 4. Sorted sets

- 값이 중복되지 않으면서 score라는 점수로 정렬되는 집합입니다
- 쓰는 곳: 랭킹, 최근 검색어, 우선순위 큐
- score가 같으면 값의 사전 순으로 정렬됩니다

| 명령 | 시간 복잡도 |
|---|---|
| ZADD, ZINCRBY, ZREM, ZRANK | O(log N) |
| ZRANGE | O(log N + M), M은 가져오는 개수 |
| ZSCORE, ZCARD | O(1) |

### ZADD

score와 값을 함께 넣습니다. 같은 값을 다시 넣으면 score만 갱신됩니다.

```
127.0.0.1:6379> zadd ranking 100 bruno
(integer) 1
127.0.0.1:6379> zadd ranking 300 kim
(integer) 1
127.0.0.1:6379> zadd ranking 200 song
(integer) 1
```

```java
jedis.zadd("ranking", 100, "bruno");
jedis.zadd("ranking", 300, "kim");
jedis.zadd("ranking", 200, "song");
```

돌려주는 값은 새로 들어간 개수입니다. score만 갱신된 경우는 세지 않아서 `0`이 나옵니다. 아래는 bruno를 250으로 바꿨다가 다시 100으로 돌려 놓은 것입니다.

```
127.0.0.1:6379> ZADD ranking 250 bruno
(integer) 0
127.0.0.1:6379> ZADD ranking 100 bruno
(integer) 0
```

### ZRANGE

score가 낮은 순으로 조회합니다. `WITHSCORES`를 붙이면 점수도 같이 나옵니다.

```
127.0.0.1:6379> zrange ranking 0 -1
1) "bruno"
2) "song"
3) "kim"
127.0.0.1:6379> zrange ranking 0 -1 withscores
1) "bruno"
2) "100"
3) "song"
4) "200"
5) "kim"
6) "300"
```

높은 순으로 보려면 `REV` 옵션을 붙입니다(Redis 6.2부터). 랭킹은 대부분 이쪽입니다. 6.2 전에는 ZREVRANGE를 씁니다.

```
127.0.0.1:6379> zrange ranking 0 2 rev withscores
1) "kim"
2) "300"
3) "song"
4) "200"
5) "bruno"
6) "100"
```

점수로 범위를 잡으려면 `BYSCORE`를 붙입니다. 150점 이상 300점 이하입니다.

```
127.0.0.1:6379> ZRANGE ranking 150 300 BYSCORE WITHSCORES
1) "song"
2) "200"
3) "kim"
4) "300"
```

같은 점수는 이름 사전 순입니다. `ranking`을 건드리지 않으려고 따로 `tie` 키에 넣어 봅니다. 넣은 순서와 상관없이 `amy`, `bruno`, `zed` 순으로 나옵니다.

```
127.0.0.1:6379> ZADD tie 100 zed 100 amy 100 bruno
(integer) 3
127.0.0.1:6379> ZRANGE tie 0 -1 WITHSCORES
1) "amy"
2) "100"
3) "bruno"
4) "100"
5) "zed"
6) "100"
```

### ZRANK, ZREVRANK

특정 값이 몇 번째인지 돌려줍니다. 0부터 시작합니다. 없는 값이면 `(nil)`입니다.

```
127.0.0.1:6379> zrank ranking song
(integer) 1
127.0.0.1:6379> zrevrank ranking song
(integer) 1
127.0.0.1:6379> zrank ranking nobody
(nil)
```

ZRANK는 낮은 점수부터 센 순위, ZREVRANK는 높은 점수부터 센 순위입니다. 위에서 둘 다 1인 것은 song이 세 명 중 가운데라서입니다. 화면에 "3등"처럼 보여 줄 때는 +1을 합니다.

### ZINCRBY

score를 증가시킵니다. 조회수나 점수를 누적할 때 씁니다. 돌려주는 값은 바뀐 score입니다.

```
127.0.0.1:6379> zincrby ranking 50 bruno
"150"
```

### ZREM, ZCARD

값을 지우고, 개수를 셉니다.

```
127.0.0.1:6379> zrem ranking song
(integer) 1
127.0.0.1:6379> zcard ranking
(integer) 2
```

#### 예제: 실시간 인기 검색어 TOP 10

검색이 한 번 일어날 때마다 그 검색어의 점수를 1 올리고, 화면에는 위에서 10개를 보여 줍니다. 시간대별로 키를 나눠서 지난 시간 키는 만료로 버립니다.

```java
public void onSearch(Jedis jedis, String keyword) {
    String key = "search:rank:" + LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMddHH"));
    Pipeline p = jedis.pipelined();
    p.zincrby(key, 1, keyword);
    p.expire(key, 60L * 60 * 25);       // 하루 지나면 정리
    p.sync();
}

public List<Tuple> top10(Jedis jedis, String hourKey) {
    return jedis.zrevrangeWithScores(hourKey, 0, 9);   // 높은 순 10개, 점수 포함
}
```

검색어가 수백만 종류여도 ZINCRBY와 TOP 10 조회는 O(log N)이라 빠릅니다. DB에서 `GROUP BY keyword ORDER BY COUNT(*) DESC LIMIT 10`을 매번 돌리는 것과 비교하면, 정렬된 상태를 늘 유지하고 있다는 점이 다릅니다.

---

## 5. Hashes

- 하나의 키 안에 field와 value 쌍을 여러 개 담습니다
- 객체 하나를 키 하나에 담고 싶을 때 씁니다. `users:100:name`, `users:100:email`처럼 키를 여러 개 만드는 대신 `users:100` 하나로 묶는 방식입니다

| 명령 | 시간 복잡도 |
|---|---|
| HSET, HGET, HDEL, HINCRBY | O(1) (field 하나당) |
| HMGET | O(N), N은 요청한 field 수 |
| HGETALL | O(N), N은 hash 안 field 수 |
| HLEN | O(1) |

### HSET, HGET

HSET은 새로 생긴 field 개수를 돌려줍니다. 이미 있는 field에 다시 넣으면 세지 않아서 `0`입니다.

```
127.0.0.1:6379> hset users:100 name bruno email user2@example.com age 40
(integer) 3
127.0.0.1:6379> hget users:100 name
"bruno"
127.0.0.1:6379> hset users:100 name bruno
(integer) 0
```

```java
jedis.hset("users:100", "name", "bruno");

Map<String, String> user = new HashMap<>();
user.put("email", "user2@example.com");
user.put("age", "40");
jedis.hset("users:100", user);
```

### HMGET, HGETALL

여러 field를 가져오거나 전부 가져옵니다.

```
127.0.0.1:6379> hmget users:100 name email
1) "bruno"
2) "user2@example.com"
127.0.0.1:6379> hgetall users:100
1) "name"
2) "bruno"
3) "email"
4) "user2@example.com"
5) "age"
6) "40"
```

```java
Map<String, String> all = jedis.hgetAll("users:100");
System.out.println(all);

// Console (HashMap이라 순서는 다를 수 있음)
{name=bruno, email=user2@example.com, age=40}
```

### HINCRBY

field 값을 증가시킵니다. Strings의 INCR과 같은 역할입니다.

```
127.0.0.1:6379> hincrby users:100 age 1
(integer) 41
127.0.0.1:6379> hincrby users:100 name 1
(error) ERR hash value is not an integer
```

### HDEL, HLEN

field를 지우고, field 개수를 셉니다.

```
127.0.0.1:6379> hdel users:100 age
(integer) 1
127.0.0.1:6379> hlen users:100
(integer) 2
```

### field 단위 만료: HEXPIRE (Redis 7.4부터)

> [!tip]
> Redis 7.4 전에는 Hash의 field 단위로 TTL을 걸 수 없습니다. 만료는 키 전체에만 걸리고, field마다 만료가 필요하면 Strings로 나눠서 저장해야 했습니다. 7.4부터는 HEXPIRE, HTTL, HPERSIST로 field마다 만료를 걸 수 있습니다.

```
127.0.0.1:6379> HEXPIRE users:100 60 FIELDS 1 email
1) (integer) 1
127.0.0.1:6379> HTTL users:100 FIELDS 2 email name
1) (integer) 60
2) (integer) -1
127.0.0.1:6379> HEXPIRE users:100 60 FIELDS 1 nofield
1) (integer) -2
```

- HEXPIRE는 field마다 결과를 하나씩 돌려줍니다. `1`은 만료가 걸림, `-2`는 그 field가 없음입니다.
- HTTL에서 `-1`은 field는 있는데 만료가 없다는 뜻입니다. 키 단위 TTL과 같은 규칙입니다.

운영 Redis 버전이 7.4보다 낮으면 이 명령은 `unknown command` 에러가 납니다. 버전은 `INFO server`의 `redis_version`으로 확인합니다.

#### 예제: 장바구니

사용자 한 명의 장바구니를 Hash 하나에 담습니다. field는 상품 번호, value는 수량입니다.

```
127.0.0.1:6379> HSET cart:user:1 1001 1 2002 3
(integer) 2
127.0.0.1:6379> HINCRBY cart:user:1 1001 2
(integer) 3
127.0.0.1:6379> HDEL cart:user:1 2002
(integer) 1
127.0.0.1:6379> HGETALL cart:user:1
1) "1001"
2) "3"
```

```java
public void addToCart(Jedis jedis, long userId, long productId, int qty) {
    String key = "cart:user:" + userId;
    jedis.hincrBy(key, String.valueOf(productId), qty);
    jedis.expire(key, 60L * 60 * 24 * 7);   // 7일 손 안 대면 장바구니째 정리
}
```

같은 내용을 JSON 문자열 하나로 Strings에 넣으면, 수량 하나를 바꿀 때마다 전체를 읽고 고쳐서 다시 써야 합니다. 두 기기에서 동시에 담으면 한쪽 변경이 덮어써질 수도 있습니다. Hash는 field 하나만 원자적으로 바꿉니다.

---

## 6. Geospatial

위경도 데이터를 담을 수 있습니다. 내부적으로는 Sorted set이고, 위경도를 52비트 geohash 정수로 바꿔서 score로 저장합니다.

```
127.0.0.1:6379> TYPE stores
zset
127.0.0.1:6379> ZRANGE stores 0 -1 WITHSCORES
1) "gangnam"
2) "4077553489665188"
3) "cityhall"
4) "4077564854911468"
```

그래서 ZREM, ZCARD 같은 Sorted set 명령이 그대로 먹힙니다. GEO 전용 삭제 명령은 없고 ZREM으로 지웁니다.

| 명령 | 시간 복잡도 |
|---|---|
| GEOADD | O(log N) (넣는 값 하나당) |
| GEODIST, GEOPOS | O(1) |
| GEOSEARCH | O(N + log M), N은 찾는 범위 안 원소 수, M은 전체 수 |

### GEOADD

경도, 위도, 이름 순서로 넣습니다. 경도가 먼저인 점을 헷갈리기 쉽습니다.

```
127.0.0.1:6379> geoadd stores 127.0276 37.4979 gangnam
(integer) 1
127.0.0.1:6379> geoadd stores 126.9780 37.5665 cityhall
(integer) 1
```

넣은 좌표를 다시 꺼내 보면 아주 조금 다릅니다. geohash로 바꾸면서 생기는 오차입니다.

```
127.0.0.1:6379> GEOPOS stores gangnam
1) 1) "127.02759772539138794"
   2) "37.4979006128308967"
```

### GEODIST

두 지점 사이의 거리를 구합니다. 단위는 m, km, mi, ft를 씁니다. 단위를 안 주면 m입니다.

```
127.0.0.1:6379> geodist stores gangnam cityhall km
"8.7953"
127.0.0.1:6379> geodist stores gangnam cityhall m
"8795.3163"
```

Redis는 지구를 완전한 구로 보고 계산합니다(haversine 공식). 그래서 지도 서비스의 직선거리와 조금 다를 수 있습니다.

### GEOSEARCH

특정 지점 기준 반경 안의 항목을 찾습니다. 근처 매장 찾기에 씁니다. Redis 6.2부터 있고, 그 전에는 GEORADIUS를 썼습니다.

```
127.0.0.1:6379> geosearch stores frommember gangnam byradius 10 km asc
1) "gangnam"
2) "cityhall"
127.0.0.1:6379> geosearch stores frommember gangnam byradius 5 km asc
1) "gangnam"
```

강남에서 시청까지가 8.8km 정도라, 10km 안에는 들고 5km 안에는 안 듭니다. `WITHDIST`를 붙이면 거리도 같이 나옵니다.

```
127.0.0.1:6379> GEOSEARCH stores FROMMEMBER gangnam BYRADIUS 10 km ASC WITHDIST
1) 1) "gangnam"
   2) "0.0000"
2) 1) "cityhall"
   2) "8.7953"
```

#### 예제: 내 위치에서 가까운 매장 20개

사용자 위치는 매장 이름이 아니라 좌표이니 `FROMLONLAT`을 씁니다. `COUNT`로 개수를 자릅니다.

```
GEOSEARCH stores FROMLONLAT 127.0276 37.4979 BYRADIUS 3 km ASC COUNT 20 WITHDIST
```

```java
// 확인 필요: Jedis 4.x의 GeoSearchParam 기준. 버전에 따라 메서드 이름이 다를 수 있음
GeoSearchParam param = GeoSearchParam.geoSearchParam()
        .fromLonLat(127.0276, 37.4979)          // 경도, 위도
        .byRadius(3, GeoUnit.KM)
        .asc()
        .count(20)
        .withDist();
List<GeoRadiusResponse> nearby = jedis.geosearch("stores", param);

for (GeoRadiusResponse r : nearby) {
    System.out.println(r.getMemberByString() + " " + r.getDistance());
}
```

매장이 전국 수만 개여도 GEOSEARCH는 반경 안 후보만 훑습니다. 매장을 지역별 키로 나누지 않아도 되는 이유입니다.

---

## 7. Bitmap

0 또는 1의 값으로 이루어진 비트열입니다. 메모리를 적게 써서 대량의 데이터를 저장할 때 유용합니다. 따로 있는 타입은 아니고 Strings 값을 비트 단위로 다루는 명령들입니다.

사용자 1000만 명의 오늘 방문 여부를 담아도 약 1.25MB(1,250,000바이트)면 됩니다. 사용자 ID를 비트 위치로 쓰는 방식입니다. 1000만 비트를 8로 나누면 125만 바이트입니다.

| 명령 | 시간 복잡도 |
|---|---|
| SETBIT, GETBIT | O(1) |
| BITCOUNT | O(N), N은 바이트 수 |
| BITOP | O(N), N은 가장 긴 키의 바이트 수 |

### SETBIT

시간 복잡도는 O(1)입니다. 돌려주는 값은 바꾸기 전 비트 값입니다.

```
127.0.0.1:6379> SETBIT marketing:users-visit01 101 1
(integer) 0
127.0.0.1:6379> SETBIT marketing:users-visit01 105 1
(integer) 0
127.0.0.1:6379> SETBIT marketing:users-visit01 105 1
(integer) 1
```

세 번째 줄은 이미 1인 자리에 또 1을 넣어서 이전 값 `1`이 나왔습니다. 같은 사용자가 하루에 여러 번 와도 비트는 하나라 한 번으로 셉니다.

### GETBIT

```
127.0.0.1:6379> GETBIT marketing:users-visit01 105
(integer) 1
127.0.0.1:6379> GETBIT marketing:users-visit01 101
(integer) 1
127.0.0.1:6379> GETBIT marketing:users-visit01 90
(integer) 0
127.0.0.1:6379> GETBIT marketing:users-visit01 80
(integer) 0
```

### BITCOUNT

1로 세팅된 비트의 개수를 셉니다. 방문자 수를 구할 때 씁니다.

```
127.0.0.1:6379> bitcount marketing:users-visit01
(integer) 2
```

```java
long visitCount = jedis.bitcount("marketing:users-visit01");
```

### 메모리는 가장 큰 비트 위치만큼 잡힌다

Bitmap은 켠 비트 수가 아니라 가장 뒤에 켠 비트 위치만큼 메모리를 씁니다. 사용자 한 명(ID 10,000,000)만 켜도 1.25MB가 잡힙니다.

```
127.0.0.1:6379> SETBIT visit:big 10000000 1
(integer) 0
127.0.0.1:6379> STRLEN visit:big
(integer) 1250001
```

그래서 사용자 ID가 1부터 촘촘하게 붙는 서비스에 맞습니다. ID가 듬성듬성하거나 매우 크면(예: 64비트 무작위 ID) Set이나 HyperLogLog를 씁니다.

#### 예제: 이틀 연속 방문한 사용자 수

날짜별로 키를 하나씩 두고 BITOP AND로 겹치는 비트만 남깁니다.

```
127.0.0.1:6379> SETBIT visit:20261203 101 1
(integer) 0
127.0.0.1:6379> SETBIT visit:20261203 105 1
(integer) 0
127.0.0.1:6379> SETBIT visit:20261204 101 1
(integer) 0
127.0.0.1:6379> SETBIT visit:20261204 200 1
(integer) 0
127.0.0.1:6379> BITOP AND visit:both visit:20261203 visit:20261204
(integer) 26
127.0.0.1:6379> BITCOUNT visit:both
(integer) 1
127.0.0.1:6379> BITOP OR visit:any visit:20261203 visit:20261204
(integer) 26
127.0.0.1:6379> BITCOUNT visit:any
(integer) 3
```

| 사용자 | 12-03 | 12-04 | AND (이틀 다) | OR (하루라도) |
|---|---|---|---|---|
| 101 | 1 | 1 | 1 | 1 |
| 105 | 1 | 0 | 0 | 1 |
| 200 | 0 | 1 | 0 | 1 |
| 합 | 2 | 2 | 1 | 3 |

BITOP이 돌려주는 26은 결과 키의 바이트 수입니다. 가장 긴 키(비트 200까지 쓴 12-04, 200 / 8 = 25를 넘으니 26바이트)에 맞춰집니다.

```java
jedis.setbit("visit:" + today, userId, true);   // 로그인할 때

jedis.bitop(BitOP.AND, "visit:both", "visit:20261203", "visit:20261204");
long both = jedis.bitcount("visit:both");
```

사용자 1000만 명이면 날짜 키 하나가 1.25MB이고, 30일치를 둬도 약 37.5MB입니다. 같은 걸 DB의 방문 로그 표에서 `COUNT(DISTINCT user_id)`로 구하는 것과 비교하면 훨씬 가볍습니다.

---

## 8. 운영에서 조심할 명령

Redis는 명령을 한 스레드에서 하나씩 처리합니다. 그래서 O(N) 명령 하나가 오래 돌면 그동안 다른 클라이언트의 명령이 전부 기다립니다. 초당 수만 건을 받는 Redis라면 1초만 막혀도 수만 건이 밀립니다.

| 조심할 명령 | 왜 | 대신 쓰는 것 |
|---|---|---|
| `KEYS *` | 키 전체를 훑음. 키가 수천만 개면 그동안 Redis가 멈춤 | `SCAN` |
| 큰 집합의 `SMEMBERS`, 큰 hash의 `HGETALL` | 원소 전부를 한 번에 보냄 | `SSCAN`, `HSCAN` |
| 큰 키의 `DEL` | 원소를 지우는 동안 막힘 | `UNLINK` (Redis 4.0부터, 메모리 정리를 뒤로 미룸) |
| `FLUSHALL`, `FLUSHDB` | 전부 지움 | 운영에서는 rename-command나 ACL로 막아 둠 |

### SCAN 예제

SCAN은 커서를 주고받으며 조금씩 훑습니다. 처음에는 커서 0으로 시작하고, 돌려받은 커서로 다시 부르다가 0이 오면 끝입니다.

```
127.0.0.1:6379> SCAN 0 MATCH users:* COUNT 100
1) "다음 커서 값"
2) 1) "users:100:name"
   2) "users:300:name"
   ...
```

커서 값과 한 번에 나오는 키 수는 그때그때 다릅니다. COUNT는 "대략 이만큼 훑어 봐라"이지 "이만큼 돌려 달라"가 아닙니다.

```java
ScanParams params = new ScanParams().match("users:*").count(100);
String cursor = ScanParams.SCAN_POINTER_START;   // "0"
do {
    ScanResult<String> result = jedis.scan(cursor, params);
    result.getResult().forEach(System.out::println);
    cursor = result.getCursor();
} while (!cursor.equals(ScanParams.SCAN_POINTER_START));
```

SCAN은 도는 사이에 키가 바뀌면 같은 키가 두 번 나올 수 있습니다. 결과를 쓰는 쪽이 중복을 견디게 짭니다.

---

## 정리

- Strings는 캐시와 카운터에 씁니다. INCR, DECR이 원자적입니다. 캐시는 `SET ... EX`로 만료를 같이 겁니다.
- 락은 SETNX보다 `SET ... NX EX`로 겁니다. 만료가 한 명령에 같이 들어갑니다.
- Lists는 큐와 스택이 됩니다. BRPOP, BLPOP으로 폴링 없이 소비할 수 있고, LTRIM으로 최근 N개만 유지할 수 있습니다. LTRIM은 넣을 때마다 같이 보내야 합니다.
- Sets는 중복 없는 집합입니다. SINTER로 교집합을 바로 구할 수 있고, SADD가 돌려주는 값으로 처음인지 압니다.
- Sorted sets는 score로 정렬되는 집합이라 랭킹에 씁니다. 대부분 O(log N)입니다.
- Hashes는 객체 하나를 키 하나에 담을 때 씁니다. field 단위 TTL은 Redis 7.4부터 HEXPIRE로 됩니다.
- Geospatial은 속이 Sorted set입니다. GEOADD는 경도가 먼저입니다.
- Bitmap은 사용자 단위 플래그를 아주 적은 메모리로 담을 때 씁니다. 가장 큰 비트 위치만큼 메모리를 씁니다.
- 명령을 여러 개 보낼 때는 Pipeline으로 묶어서 네트워크 왕복을 줄입니다. Pipeline은 원자적이지 않습니다.
- 운영에서는 KEYS 대신 SCAN, 큰 키 DEL 대신 UNLINK를 씁니다.

---

## 셀프 체크

> [!quote] 한 줄 요약
> 넣을 데이터의 모양(값 하나, 줄, 집합, 점수판, 객체, 좌표, 플래그)에 맞는 자료구조를 고르고, O(N) 명령은 큰 키에 치지 않습니다.

### 외울 골격

1. Strings: 캐시(`SET EX`), 카운터(`INCR`), 락(`SET NX EX`)
2. Lists: 큐(RPUSH + LPOP), 스택(RPUSH + RPOP), 최근 N개(LPUSH + LTRIM)
3. Sets: 중복 없음, SISMEMBER O(1), SINTER
4. Sorted sets: score 정렬, 랭킹, O(log N)
5. Hashes: 객체 하나, field 하나만 원자적으로 바꿈
6. Geo: 속은 Sorted set, 경도 먼저
7. Bitmap: ID = 비트 위치, BITCOUNT, BITOP
8. 운영: KEYS, 큰 SMEMBERS/HGETALL, 큰 DEL 조심

> [!question]- `SETNX key v` 다음에 `EXPIRE key 3`을 보내서 락을 걸면 무엇이 문제인가요?
> 두 명령 사이에 서버가 죽으면 만료 없는 락이 남아서 아무도 락을 못 잡습니다. `SET key v NX EX 3` 한 명령으로 보냅니다.

> [!question]- RPUSH로 넣는 리스트에 `LTRIM key 0 9`를 걸면 어떤 10개가 남나요?
> 가장 오래된 10개가 남습니다. RPUSH는 꼬리에 넣으니 앞쪽이 오래된 것입니다. 최근 10개를 남기려면 `LTRIM key -10 -1`이거나, LPUSH로 넣고 `0 9`로 자릅니다.

> [!question]- `LTRIM key 0 2`를 한 번 쳐 두면 그 뒤로 리스트가 3개를 넘지 않나요?
> 넘습니다. LTRIM은 그 순간 한 번 자를 뿐입니다. 넣을 때마다 LTRIM을 같이 보내야 합니다.

> [!question]- Pipeline으로 보낸 명령 세 개 사이에 다른 클라이언트 명령이 끼어들 수 있나요?
> 끼어들 수 있습니다. Pipeline은 왕복을 줄이는 방법이지 원자성을 주지 않습니다. 원자적으로 묶으려면 MULTI/EXEC나 Lua 스크립트를 씁니다.

> [!question]- `zrank ranking song`과 `zrevrank ranking song`이 둘 다 1이 나왔습니다. 이상한가요?
> 아닙니다. 원소가 셋이고 song이 가운데라 앞에서 세도 뒤에서 세도 1(0부터 셈)입니다.

> [!question]- Redis 7.2를 쓰는데 Hash field 하나에만 만료를 걸고 싶습니다. 어떻게 하나요?
> 7.4 전에는 HEXPIRE가 없어서 field 단위 만료가 안 됩니다. 그 field를 따로 Strings 키로 빼서 `SET ... EX`로 저장합니다.

> [!question]- 사용자 ID가 무작위 64비트 숫자인 서비스에서 Bitmap으로 방문자를 세면 어떻게 되나요?
> 가장 큰 비트 위치만큼 메모리를 잡으니 쓸 수 없습니다. 게다가 SETBIT의 위치는 2^32 미만만 받습니다. Set이나 HyperLogLog를 씁니다.

> [!question]- 운영 Redis에서 `users:*` 키를 전부 찾고 싶습니다. 무엇을 쓰나요?
> `KEYS users:*`는 키 전체를 한 번에 훑느라 그동안 Redis를 멈추게 하니, `SCAN 0 MATCH users:* COUNT 100`으로 커서를 돌려 가며 나눠 찾습니다.
