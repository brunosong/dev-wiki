---
tags:
  - PK
---

# Auto Increment

> 관련 문서: [[Primary Key]], [[Clustered Key ( 클러스터형 인덱스 )]]

요즘은 Auto Increment를 잘 쓰지 않는다고 해서 그 이유를 정리해 봤습니다. 크게 샤딩 문제와 채번 경합 문제입니다.

정리하다 보니 "잘 쓰지 않는다"는 말은 절반만 맞았습니다. DB 한 대(또는 원본 한 대와 복제본)로 돌아가는 테이블에서는 MySQL AUTO_INCREMENT가 여전히 가장 흔한 PK입니다. 작고(BIGINT 8바이트), 계속 커져서 InnoDB 클러스터형 인덱스와 잘 맞습니다. Auto Increment가 문제가 되는 것은 DB를 여러 대로 나누거나, DB에 넣기 전에 ID가 필요할 때입니다.

예제는 주문이 하루 수백만 건씩 쌓이는 큰 쇼핑몰을 가정합니다. SQL은 MySQL 8.0, 코드는 Spring Boot와 JPA입니다.

이 글에서는 다음을 다룹니다.

1. Auto Increment는 어떻게 번호를 주나
2. 샤딩 문제
3. 채번 경합 문제
4. 부모 키를 기다려야 한다
5. 그럼 무엇을 쓰나

> [!info] 미리 알아둘 용어
> - 채번: 새 행에 줄 번호(ID)를 정해서 주는 일입니다.
> - 샤딩: 데이터를 여러 DB 서버에 나눠 담는 것입니다. 나뉜 DB 하나를 샤드라고 부릅니다.
> - AUTO-INC 락: InnoDB가 AUTO_INCREMENT 번호를 나눠 줄 때 쓰는 테이블 단위의 특수한 락입니다. 트랜잭션 끝까지가 아니라 INSERT 문장 하나가 끝날 때까지 잡습니다.
> - 대량 삽입(bulk insert): 몇 건이 들어갈지 미리 알 수 없는 INSERT입니다. `INSERT ... SELECT`, `LOAD DATA`가 여기에 들어갑니다.
> - JDBC 배치: 여러 INSERT를 모아서 DB에 한 번에 보내는 것입니다.
> - UUID: 128비트 식별자입니다. v4는 전부 랜덤, v7은 앞부분이 시각입니다.

---

## 1. Auto Increment는 어떻게 번호를 주나

```sql
CREATE DATABASE autoinc_lab;
USE autoinc_lab;

CREATE TABLE member (
    id    BIGINT       NOT NULL AUTO_INCREMENT,
    email VARCHAR(100) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_email (email)
);

INSERT INTO member (email) VALUES ('a@example.com');
SELECT LAST_INSERT_ID();   -- 1
```

`LAST_INSERT_ID()`는 이 커넥션이 마지막으로 받은 번호입니다. 다른 커넥션이 그 사이에 INSERT 해도 섞이지 않습니다.

### 번호에는 구멍이 생긴다

Auto Increment 번호는 "빠짐없이 이어진다"는 보장이 없습니다. 한 번 나눠 준 번호는 그 INSERT가 실패하거나 롤백되어도 돌려받지 않기 때문입니다.

```sql
-- 중복으로 실패한 INSERT도 번호를 하나 씁니다
INSERT INTO member (email) VALUES ('a@example.com');
-- ERROR 1062 (23000): Duplicate entry 'a@example.com' for key 'member.uk_email'

INSERT INTO member (email) VALUES ('b@example.com');

-- 롤백해도 번호는 돌아오지 않습니다
BEGIN;
INSERT INTO member (email) VALUES ('c@example.com');
ROLLBACK;

INSERT INTO member (email) VALUES ('d@example.com');

SELECT * FROM member;
```

| id | email |
| --- | --- |
| 1 | a@example.com |
| 3 | b@example.com |
| 5 | d@example.com |

2번은 중복으로 실패한 INSERT가, 4번은 롤백된 INSERT가 가져갔습니다. 그래서 "주문 번호가 빠짐없이 이어져야 한다" 같은 요구는 AUTO_INCREMENT로 지킬 수 없습니다. `MAX(id)`를 행 수로 쓰면 안 되는 이유이기도 합니다.

### 재시작해도 번호가 유지된다 (8.0부터)

```sql
DELETE FROM member WHERE id = 5;
-- 여기서 MySQL을 재시작합니다
INSERT INTO member (email) VALUES ('e@example.com');
```

MySQL 8.0에서는 `e@example.com`이 6번을 받습니다. 8.0부터 카운터 값이 디스크(redo 로그)에 남기 때문입니다.

MySQL 5.7까지는 재시작할 때 카운터를 `MAX(id) + 1`로 다시 계산해서 5번을 다시 줬습니다. 지운 주문 번호가 다시 쓰이면, 그 번호를 들고 있던 다른 시스템(정산, 로그)과 꼬일 수 있었습니다.

---

## 2. 샤딩 문제

Auto Increment는 테이블 하나가 자기 안에서만 번호를 매깁니다. 그래서 DB를 여러 대로 쪼개는 순간 각 샤드가 1, 2, 3을 따로 발급해서 ID가 겹칩니다.

주문 테이블을 회원 번호로 두 샤드에 나눴다고 해 보겠습니다.

| 샤드 A의 orders | 샤드 B의 orders |
| --- | --- |
| id 1, 회원 1000의 주문 | id 1, 회원 1001의 주문 |
| id 2, 회원 1002의 주문 | id 2, 회원 1003의 주문 |

고객센터 화면에 "주문 1번"을 입력하면 어느 샤드의 1번인지 알 수 없습니다. 주문 번호만 들고 오는 결제, 배송 시스템도 마찬가지입니다.

샤드마다 시작값과 증가폭을 다르게 주는 방법(1번 샤드는 1, 3, 5, 2번 샤드는 2, 4, 6)이 있긴 합니다. MySQL에서는 시스템 변수 두 개로 정합니다.

```sql
-- 샤드 A (my.cnf에 두는 것이 보통입니다)
SET GLOBAL auto_increment_increment = 2;  -- 증가폭
SET GLOBAL auto_increment_offset    = 1;  -- 시작값: 1, 3, 5, ...

-- 샤드 B
SET GLOBAL auto_increment_increment = 2;
SET GLOBAL auto_increment_offset    = 2;  -- 2, 4, 6, ...
```

하지만 샤드를 추가하는 순간 증가폭을 다시 잡아야 해서 손이 많이 갑니다. 샤드를 3개로 늘리려면 증가폭을 3으로 바꿔야 하는데, 이미 나간 번호와 겹치지 않게 시작 지점까지 맞춰야 합니다. 그래서 처음부터 증가폭을 넉넉히(예: 100) 잡아 두기도 합니다.

나중에 데이터를 합칠 때도 곤란합니다. 서로 다른 DB에서 온 1번 행이 여러 개 생기기 때문입니다. 분석용 데이터 웨어하우스로 샤드 데이터를 모으면 `(shard_id, id)`처럼 샤드 번호를 붙여야만 행을 구분할 수 있습니다.

---

## 3. 채번 경합 문제

InnoDB는 AUTO_INCREMENT 값을 발급할 때 AUTO-INC 락이나 그보다 가벼운 잠금(mutex)을 씁니다. `innodb_autoinc_lock_mode` 값에 따라 어느 쪽을 쓰는지가 달라집니다.

| 값 | 이름 | 단순 INSERT | 대량 삽입 (`INSERT ... SELECT`, `LOAD DATA`) |
| --- | --- | --- | --- |
| 0 | traditional | AUTO-INC 락 (문장 끝까지) | AUTO-INC 락 (문장 끝까지) |
| 1 | consecutive | 가벼운 잠금 (번호만 받고 바로 풂) | AUTO-INC 락 (문장 끝까지) |
| 2 | interleaved | 가벼운 잠금 | 가벼운 잠금 |

0이나 1이면 `INSERT ... SELECT` 같은 대량 삽입에서 테이블 단위로 락을 잡고 있어서, 그 문장이 끝날 때까지 다른 INSERT가 밀립니다. 0이면 단순 INSERT끼리도 이 락을 차례로 잡습니다.

값을 2(interleaved)로 두면 이 락을 안 잡아서 동시성이 좋아집니다. 대신 동시에 도는 INSERT끼리 번호가 섞여서, 대량 삽입 한 번으로 들어간 행들의 번호가 연속이 아닐 수 있습니다. 예를 들어 `INSERT ... SELECT`로 1,000건을 넣는 동안 다른 세션이 한 건을 넣으면, 1,000건의 번호 사이에 그 한 건의 번호가 끼어들 수 있습니다.

> [!info] 원래 메모에서 고친 점
> 원래는 "2로 두면 번호에 구멍이 생길 수 있다"고 적었습니다. 구멍은 1장에서 본 것처럼 롤백이나 실패만으로도 모든 모드에서 생깁니다. 2에서 새로 생기는 것은 구멍이 아니라 "한 문장이 받은 번호가 연속이 아닐 수 있다"는 점입니다.

중요한 사실이 하나 더 있습니다. **MySQL 8.0의 기본값은 2입니다.** 5.7까지는 1이 기본이었습니다. 바이너리 로그 기본 형식이 문장 기반에서 행 기반(ROW)으로 넘어간 것(5.7.7부터 ROW가 기본)에 맞춰 8.0에서 바꾼 것입니다. 문장 기반(STATEMENT) 복제에서는 2가 위험합니다. 복제 서버가 같은 문장을 다시 돌릴 때 번호가 원본과 다르게 섞일 수 있기 때문입니다.

```sql
SELECT @@innodb_autoinc_lock_mode, @@binlog_format;
```

| 변수 | 8.0 기본값 | 내 결과 |
| --- | --- | --- |
| innodb_autoinc_lock_mode | 2 | |
| binlog_format | ROW | |

그래서 MySQL 8.0을 기본 설정으로 쓰고 있다면, AUTO-INC 테이블 락 때문에 INSERT가 밀리는 일은 거의 없습니다. 경합 문제는 5.7 이하이거나, 문장 기반 복제 때문에 값을 1로 둔 환경의 이야기입니다.

### 경합을 직접 보려면

`innodb_autoinc_lock_mode`는 실행 중에 못 바꾸는 값이라 MySQL을 띄울 때 정합니다. 도커라면 이렇게 띄웁니다.

```bash
docker run -d --name autoinc-mode1 -e MYSQL_ROOT_PASSWORD=pass mysql:8.0 --innodb-autoinc-lock-mode=1
```

큰 테이블(예: 1,000만 건)을 하나 만들어 두고 세션 두 개로 해 봅니다.

```sql
-- 세션 A: 오래 걸리는 대량 삽입
INSERT INTO member_copy (email) SELECT email FROM member_big;

-- 세션 B: A가 도는 동안 한 건 넣기
INSERT INTO member_copy (email) VALUES ('x@example.com');
```

| 모드 | 세션 B가 기다렸나 (내 결과) | 세션 B INSERT 시간 (내 결과) |
| --- | --- | --- |
| 1 | | |
| 2 | | |

모드 1이면 세션 B가 세션 A가 끝날 때까지 기다릴 것으로 예상합니다. 기다리는 동안 `SELECT * FROM performance_schema.data_locks;`에 `AUTO_INC` 락이 보이는지도 확인해 봅니다(이 뷰에 AUTO-INC 락이 표시되는지는 확인 필요).

확인 필요: 실제로 어느 정도 규모에서 이 경합이 체감되는지는 측정해 보지 않았습니다. 위 표를 채워 보면 내 장비에서의 감은 잡힙니다.

---

## 4. 부모 키를 기다려야 한다

생각해 보면 1:N 테이블이 있을 때, Auto Increment를 쓰면 1쪽을 먼저 넣고 그 키를 가져와야만 N 테이블에 값을 넣을 수 있습니다.

```java
// 부모를 먼저 insert 하고
orderRepository.save(order);
// 채번된 키를 받아야 자식을 넣을 수 있습니다
orderItem.setOrderId(order.getId());
```

하지만 PK를 외부에서 가져온다면 그럴 필요가 없습니다. 부모와 자식의 ID를 애플리케이션에서 먼저 만들어 두고 한 번에 넣을 수 있습니다. 배치로 묶어서 넣기도 편해집니다.

### JPA에서는 배치 INSERT가 꺼진다

JPA에서 Auto Increment를 쓰면 `@GeneratedValue(strategy = GenerationType.IDENTITY)`로 매핑합니다.

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long memberId;
    private int amount;
}
```

```yaml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 1000
```

이렇게 설정하고 주문 1만 건을 `saveAll()` 해도, Hibernate는 INSERT를 1만 번 따로 보냅니다. `batch_size`가 무시됩니다.

Hibernate는 영속성 컨텍스트에 엔티티를 넣으려면 ID가 있어야 합니다. IDENTITY는 INSERT를 해 봐야 ID를 알 수 있어서, `save()`를 부르는 순간 바로 INSERT를 날립니다. 모아서 보낼 틈이 없습니다. 이건 Hibernate 문서에도 적힌 동작입니다.

하루 수백만 건을 넣는 배치라면 이 차이가 큽니다. 1만 건이면 DB 왕복이 1만 번이냐, 10번이냐의 차이입니다.

| 방식 | DB 왕복 횟수 (1만 건) | 걸린 시간 내 결과 |
| --- | --- | --- |
| IDENTITY + `saveAll()` | 1만 번 | |
| 앱에서 만든 ID + JDBC 배치 | 10번 (1,000건씩) | |

ID를 앱에서 먼저 만들면 JDBC 배치로 한 번에 넣을 수 있습니다.

```java
List<Order> orders = ...;  // id를 이미 채워 둔 주문 1만 건

jdbcTemplate.batchUpdate(
    "INSERT INTO orders (id, member_id, amount) VALUES (?, ?, ?)",
    orders, 1000,
    (ps, o) -> {
        ps.setLong(1, o.getId());
        ps.setLong(2, o.getMemberId());
        ps.setInt(3, o.getAmount());
    });
```

MySQL Connector/J는 JDBC URL에 `rewriteBatchedStatements=true`를 붙여야 이 1,000건을 `INSERT ... VALUES (...), (...), ...` 한 문장으로 바꿔 보냅니다. 안 붙이면 배치로 모아도 한 건씩 보냅니다.

```
jdbc:mysql://db-host:3306/shop?rewriteBatchedStatements=true
```

### 전자정부 프레임워크의 방식

돌아보니 전자정부 프레임워크가 이미 그렇게 하고 있었습니다. ID 채번용 테이블이나 시퀀스를 따로 두고 애플리케이션이 먼저 키를 받아 가는 구조입니다.

채번 테이블 방식은 테이블 이름별로 "다음 번호"를 저장해 두고, 앱이 한 번에 여러 개(블록)를 받아 가서 메모리에서 하나씩 씁니다. 블록이 100이면 100건마다 DB에 한 번만 갑니다. JPA의 `GenerationType.TABLE`도 같은 생각입니다.

PostgreSQL과 Oracle에는 시퀀스가 있어서 같은 일을 DB가 해 줍니다. JPA에서 `GenerationType.SEQUENCE`에 `allocationSize = 50`을 주면 Hibernate가 시퀀스에서 50개 단위로 번호를 받아 두고 씁니다. ID를 INSERT 전에 알 수 있으니 배치 INSERT도 됩니다. MySQL에는 시퀀스가 없습니다.

---

## 5. 그럼 무엇을 쓰나

원래는 "요즘은 대부분 레디스로 ID를 관리한다고 합니다"라고 적었는데, "대부분"은 맞지 않습니다. 회사마다 다르고, 근거가 되는 통계도 없습니다. 레디스 INCR은 여러 선택지 중 하나입니다.

### 레디스 INCR

`INCR`이 원자적이라 여러 애플리케이션 인스턴스가 붙어도 번호가 겹치지 않습니다. 다만 레디스가 죽으면 채번이 멈추므로 레디스 자체의 가용성을 챙겨야 합니다.

```
INCR order:id
(integer) 1000001
```

```java
Long id = redisTemplate.opsForValue().increment("order:id");
```

죽는 것보다 더 위험한 문제가 있습니다. 레디스는 메모리 저장소라, 디스크에 남기는 설정(RDB 스냅샷, AOF)에 따라 재시작하면 카운터가 **뒤로 돌아갈 수** 있습니다. 예를 들어 5분마다 스냅샷을 남기는데 1000500에서 죽고 1000000 시점의 스냅샷으로 살아나면, 1000001부터 다시 나눠 줘서 이미 쓴 번호와 겹칩니다. 복제본으로 넘어갈 때(failover)도 복제가 덜 된 만큼 같은 일이 생길 수 있습니다.

그래서 레디스로 PK를 만든다면 AOF를 매번 쓰기(`appendfsync always`)로 두거나, 재시작 뒤 카운터를 DB의 `MAX(id)`보다 크게 다시 맞추는 절차를 같이 둡니다.

### UUID

애플리케이션에서 바로 만들 수 있어 편합니다. 다만 v4는 값이 완전히 랜덤이라 InnoDB 클러스터형 인덱스에 넣으면 삽입 위치가 매번 튀어서 페이지 분할이 잦아집니다. 16바이트라 인덱스 크기도 커집니다. 이 내용과 직접 비교하는 실습은 [[Clustered Key ( 클러스터형 인덱스 )]] 5장에 있습니다.

16바이트는 `BINARY(16)`으로 넣었을 때 이야기입니다. `CHAR(36)` 문자열로 넣으면 36바이트 이상이 되고, 그 PK가 모든 보조 인덱스에 복사됩니다.

```java
UUID id = UUID.randomUUID();   // v4, 완전 랜덤
```

```sql
-- MySQL: 문자열 UUID를 16바이트로 바꿔 넣기
INSERT INTO orders (id, member_id, amount)
VALUES (UUID_TO_BIN('3f2b8c1e-9a4d-4e7b-8c2a-1d5e6f7a8b9c'), 4242, 39000);

SELECT BIN_TO_UUID(id) FROM orders;
```

MySQL의 `UUID()` 함수는 v4가 아니라 시각이 들어간 v1을 만듭니다. 다만 v1은 시각의 낮은 자리가 앞에 와서 그대로는 증가하는 순서가 아닙니다. `UUID_TO_BIN(UUID(), 1)`처럼 두 번째 인자에 1을 주면 시각 부분의 자리를 바꿔서 대체로 증가하는 순서로 저장합니다. 꺼낼 때도 `BIN_TO_UUID(id, 1)`로 같은 값을 줘야 합니다.

### UUID v7, ULID

앞부분이 시간값이라 대체로 증가하는 순서가 됩니다. UUID v4의 페이지 분할 문제를 피하면서 애플리케이션에서 바로 만들 수 있습니다.

```
UUID v7 예: 0193a1b2-7c3d-7e4f-9a8b-1c2d3e4f5a6b
           └ 앞 48비트가 밀리초 시각 ┘
```

UUID v7은 2024년에 RFC 9562로 표준이 됐습니다. 자바 기본 `java.util.UUID`에는 v7을 만드는 메서드가 없어서(최신 JDK에서 추가됐는지는 확인 필요) 라이브러리를 씁니다. 예를 들어 java-uuid-generator(JUG)는 `Generators.timeBasedEpochGenerator().generate()`로 v7을 만듭니다.

ULID는 같은 생각을 UUID 표준 밖에서 먼저 만든 형식입니다. 128비트이고, 문자열로는 26자(예: `01JE8Z3K5N...`)라 사람이 다루기 편합니다.

### Snowflake

시간, 노드 번호, 시퀀스를 조합해 64비트 숫자를 만듭니다. 정렬도 되고 크기도 작지만 노드 번호를 관리해 줘야 합니다. 트위터가 만든 방식이고, 비트 배치는 이렇습니다.

```
| 1비트 | 41비트             | 10비트    | 12비트     |
| 부호0 | 밀리초 시각(기준일부터) | 노드 번호  | 같은 ms 안 순번 |
```

- 41비트 밀리초는 약 69년을 담습니다.
- 노드 번호 10비트라 앱 서버를 최대 1,024대까지 구분합니다.
- 순번 12비트라 노드 하나가 1밀리초에 4,096개까지 만듭니다. 넘치면 다음 밀리초까지 기다립니다.

BIGINT에 들어가서 InnoDB PK로 쓰기 좋고, 시각이 앞에 있어서 대체로 증가합니다. 자바로 최소한만 만들면 이렇습니다.

```java
public class Snowflake {
    private static final long EPOCH = 1735657200000L; // 2025-01-01 00:00:00 KST
    private final long nodeId;          // 0 ~ 1023, 서버마다 다르게
    private long lastMs = -1L;
    private long sequence = 0L;

    public Snowflake(long nodeId) {
        if (nodeId < 0 || nodeId > 1023) throw new IllegalArgumentException("nodeId 0~1023");
        this.nodeId = nodeId;
    }

    public synchronized long nextId() {
        long now = System.currentTimeMillis();
        if (now < lastMs) {
            throw new IllegalStateException("시계가 뒤로 갔습니다: " + (lastMs - now) + "ms");
        }
        if (now == lastMs) {
            sequence = (sequence + 1) & 4095;      // 12비트
            if (sequence == 0) {                    // 이 밀리초에 4,096개를 다 씀
                while ((now = System.currentTimeMillis()) <= lastMs) { }
            }
        } else {
            sequence = 0;
        }
        lastMs = now;
        return ((now - EPOCH) << 22) | (nodeId << 12) | sequence;
    }
}
```

운영에서 챙길 것은 둘입니다.

- 노드 번호: 앱 서버마다 겹치지 않게 줘야 합니다. 쿠버네티스처럼 서버가 자주 뜨고 죽으면 번호를 나눠 주는 장치(DB 테이블, ZooKeeper 등)가 따로 필요합니다. 두 서버가 같은 노드 번호를 쓰면 ID가 겹칩니다.
- 시계: 서버 시계가 NTP 보정으로 뒤로 가면 이미 쓴 번호를 다시 만들 수 있습니다. 위 코드는 그때 예외를 던집니다.

### 무엇을 고르나

| 방식 | 크기 | 정렬 | DB 없이 생성 | 챙길 것 |
| --- | --- | --- | --- | --- |
| AUTO_INCREMENT | 8바이트 | 증가 | 안 됨 | 샤딩, JPA 배치 |
| 레디스 INCR | 8바이트 | 증가 | 레디스 필요 | 레디스 가용성, 재시작 시 되감김 |
| UUID v4 | 16바이트 | 랜덤 | 됨 | 페이지 분할, 인덱스 크기 |
| UUID v7, ULID | 16바이트 | 대체로 증가 | 됨 | 인덱스 크기 |
| Snowflake | 8바이트 | 대체로 증가 | 됨 | 노드 번호, 시계 |

DB 한 대에서 충분하고 JPA 배치가 필요 없다면 AUTO_INCREMENT로 시작하는 편이 가장 단순합니다. 샤딩을 하거나 DB에 넣기 전에 ID가 필요하면 Snowflake나 UUID v7 쪽으로 갑니다.

```sql
-- 실습 정리
DROP DATABASE autoinc_lab;
```

---

## 정리

- Auto Increment는 DB 한 대에서는 지금도 흔한 PK입니다. 작고 계속 커져서 InnoDB 클러스터형 인덱스와 잘 맞습니다.
- Auto Increment 번호에는 실패한 INSERT와 롤백 때문에 구멍이 생깁니다. 빠짐없는 번호가 필요하면 다른 방법을 써야 합니다.
- Auto Increment의 문제는 샤딩할 때 ID가 겹친다는 것과, 대량 삽입에서 AUTO-INC 락 경합이 생긴다는 것입니다. 다만 MySQL 8.0 기본값(`innodb_autoinc_lock_mode = 2`)에서는 테이블 락 경합이 거의 없습니다.
- 부모 키를 받아야 자식을 넣을 수 있어서 삽입 순서가 묶이는 것도 불편한 지점입니다. JPA IDENTITY에서는 Hibernate가 배치 INSERT를 못 합니다.
- 외부에서 키를 먼저 받는 방식(레디스 INCR, UUID v7, ULID, Snowflake)을 쓰면 이 제약이 없어집니다. 레디스는 재시작 때 카운터가 되감길 수 있고, Snowflake는 노드 번호와 시계를 관리해야 합니다.
- UUID v4는 랜덤이라 클러스터형 인덱스에 불리하니, 쓸 거라면 시간순으로 증가하는 v7이나 ULID 쪽이 낫습니다.

> [!quote] 한 줄 요약
> Auto Increment는 DB 한 대에서는 좋은 PK지만 DB가 번호를 줘야 해서 샤딩과 배치 INSERT에 걸리고, 그때는 앱에서 만드는 증가형 ID(Snowflake, UUID v7)로 갑니다.

외울 골격

- 번호에 구멍: 실패, 롤백. 8.0부터 재시작해도 카운터 유지
- 샤딩: 샤드마다 1부터 → 겹침. increment, offset으로 피하지만 샤드 추가가 번거로움
- lock_mode 0, 1, 2. 8.0 기본 2, 5.7 기본 1. 1은 대량 삽입만 테이블 락
- IDENTITY는 Hibernate 배치 불가. 시퀀스나 앱 생성 ID면 배치 가능
- 레디스 INCR(되감김 주의), UUID v4(랜덤), v7과 ULID(시각 앞), Snowflake(41, 10, 12)

> [!question]- AUTO_INCREMENT 테이블에서 INSERT를 롤백하면 그 번호는 어떻게 되나요?
> 돌아오지 않고 버려집니다. 다음 INSERT는 그다음 번호를 받습니다. 중복 키로 실패한 INSERT도 번호를 하나 씁니다.

> [!question]- MySQL 8.0 기본 설정에서 `INSERT ... SELECT`가 도는 동안 다른 세션의 단순 INSERT는 AUTO-INC 락을 기다리나요?
> 기다리지 않습니다. 8.0 기본값은 `innodb_autoinc_lock_mode = 2`라 테이블 단위 AUTO-INC 락을 잡지 않습니다. 값이 1이면 대량 삽입이 문장 끝까지 락을 잡아서 기다립니다.

> [!question]- `innodb_autoinc_lock_mode = 2`에서 새로 생기는 특징은 무엇인가요?
> 동시에 도는 INSERT끼리 번호가 섞여서, 대량 삽입 한 문장이 받은 번호가 연속이 아닐 수 있습니다. 구멍은 2가 아니어도 롤백만으로 생깁니다.

> [!question]- JPA에서 `GenerationType.IDENTITY`를 쓰면 `batch_size`를 줘도 배치 INSERT가 안 되는 이유는 무엇인가요?
> Hibernate가 엔티티를 관리하려면 ID가 필요한데, IDENTITY는 INSERT를 해 봐야 ID를 알 수 있어서 `save()` 때 바로 INSERT를 보내기 때문입니다.

> [!question]- 레디스 INCR로 주문 번호를 만들 때 레디스가 재시작하면 어떤 위험이 있나요?
> 마지막 스냅샷이나 AOF 이후의 증가분이 사라져서 카운터가 뒤로 돌아가고, 이미 쓴 번호를 다시 나눠 줄 수 있습니다.

> [!question]- Snowflake ID가 겹치는 경우는 언제인가요?
> 두 서버가 같은 노드 번호를 쓸 때와, 서버 시계가 뒤로 가서 이미 지난 밀리초로 다시 만들 때입니다.
