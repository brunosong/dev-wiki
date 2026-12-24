---
tags:
  - INDEX
---

# Clustered Key (클러스터형 인덱스)

> 관련 문서: [[INDEX]], [[Primary Key]], [[Auto Increment]]

클러스터형 인덱스가 무엇인지, 그리고 DBMS마다 이 개념이 어떻게 다른지 정리했습니다. 예제는 회원이 수천만 명, 주문이 수억 건인 쇼핑몰을 가정하고, SQL은 MySQL 8.0(InnoDB)과 PostgreSQL을 나란히 씁니다.

이 글에서는 다음을 다룹니다.

1. Clustered
2. DBMS마다 다릅니다
3. 직접 보기: 저장 순서
4. 보조 인덱스는 PK를 들고 있다
5. PK를 어떻게 고르느냐가 성능을 바꾼다

> [!info] 미리 알아둘 용어
> - 클러스터형 인덱스: 인덱스의 잎(leaf)에 행 데이터 전체가 들어 있는 인덱스입니다. 테이블 본체가 곧 이 인덱스입니다.
> - 논클러스터형 인덱스(보조 인덱스): 잎에 인덱스 컬럼 값과 "행을 찾아갈 단서"만 들어 있는 인덱스입니다.
> - 힙(heap): 행을 키 순서 없이 빈자리에 쌓는 테이블 구조입니다. PostgreSQL, Oracle 기본 테이블이 이 구조입니다.
> - 페이지: InnoDB가 데이터를 읽고 쓰는 단위입니다. 기본 16KB입니다.
> - 페이지 분할: 꽉 찬 페이지 가운데에 새 행을 끼워 넣어야 할 때, 페이지를 둘로 나누고 행을 반씩 옮기는 일입니다.
> - 커버링 인덱스: 쿼리에 필요한 컬럼이 전부 인덱스 안에 있어서 테이블 본체를 안 읽어도 되는 경우입니다.

---

## 1. Clustered

> [!tip]
> Cluster는 군집, Clustered는 군집화, Clustered Index는 군집화된 인덱스를 뜻합니다.

클러스터형 인덱스는 데이터가 테이블에 저장되는 순서를 정의합니다. 즉 특정 컬럼을 기준으로 데이터를 정렬시킵니다. 비슷한 키 값을 가진 행끼리 같은 페이지에 모여 있게 된다는 뜻에서 "군집"이라는 이름이 붙었습니다.

흔히 "물리적으로 저장되는 순서"라고 설명하는데, 정확히는 B-Tree 안에서의 논리적 순서입니다. InnoDB는 행을 PK 순서로 이어진 잎 페이지들에 넣지만, 그 페이지들이 디스크에서도 나란히 붙어 있다는 보장은 없습니다. 페이지 분할이 반복되면 PK 순서상 이웃한 페이지가 파일 안에서는 멀리 떨어져 있을 수 있습니다.

테이블 데이터는 한 가지 방법으로만 정렬되기 때문에 테이블당 클러스터형 인덱스는 하나만 존재할 수 있습니다.

인덱스를 타고 내려가면 그 끝에 행 데이터가 바로 있다는 뜻이기도 합니다. 그래서 클러스터형 인덱스로 조회하면 한 번에 데이터까지 도달합니다. 반대로 논클러스터형 인덱스는 끝에 행을 찾아갈 단서만 들어 있어서, 그 단서로 한 번 더 찾아가야 합니다. 이 단서가 DBMS마다 다릅니다. InnoDB는 PK 값이고, PostgreSQL은 행의 위치(페이지 번호와 칸 번호)입니다. 4장에서 자세히 봅니다.

도서관으로 비유하면, 클러스터형은 책을 청구기호 순서대로 꽂아 둔 서가 자체입니다. 논클러스터형은 "저자 이름순 카드 목록"이라, 카드에서 청구기호를 확인한 뒤 서가로 한 번 더 걸어가야 합니다.

---

## 2. DBMS마다 다릅니다

같은 클러스터형 인덱스라는 말을 써도 DBMS마다 동작이 다릅니다. 이 부분을 섞어 두면 헷갈리니 나눠서 봅니다.

MySQL(InnoDB)은 테이블 자체가 클러스터형 인덱스입니다. PK를 잡으면 그 PK 순서로 데이터가 저장됩니다. PK를 안 잡으면 첫 번째 NOT NULL UNIQUE 인덱스를 쓰고, 그것도 없으면 내부적으로 숨은 6바이트 키를 만들어 씁니다. 그래서 InnoDB에서는 PK를 안 잡아도 클러스터형 인덱스가 항상 존재합니다. 숨은 키로 만든 인덱스 이름은 `GEN_CLUST_INDEX`이고, 확인하는 쿼리는 [[Primary Key]] 3장에 있습니다.

```sql
-- MySQL 8.0: PK는 없지만 NOT NULL UNIQUE가 있는 테이블
CREATE TABLE coupon (
    code  VARCHAR(20) NOT NULL,
    owner BIGINT      NULL,
    UNIQUE KEY uk_code (code)
);
```

이 테이블은 `uk_code`가 클러스터형 인덱스가 됩니다. 그래서 `code`가 PK처럼 동작합니다. `SHOW INDEX FROM coupon`에서는 그냥 UNIQUE 인덱스로 보여서 헷갈리기 쉽습니다. 처음부터 PK로 선언하는 편이 읽는 사람에게 분명합니다.

SQL Server는 `CREATE CLUSTERED INDEX`로 직접 지정합니다. PK를 만들면 기본적으로 클러스터형으로 만들어지지만, `NONCLUSTERED`를 붙여서 바꿀 수 있습니다. 클러스터형 인덱스가 하나도 없는 SQL Server 테이블은 힙 테이블이 됩니다.

```sql
-- SQL Server: PK는 id로 두고, 저장 순서는 주문 시각으로
CREATE TABLE orders (
    id         BIGINT    NOT NULL,
    ordered_at DATETIME2 NOT NULL,
    CONSTRAINT pk_orders PRIMARY KEY NONCLUSTERED (id)
);
CREATE CLUSTERED INDEX cx_orders_ordered_at ON orders (ordered_at);
```

InnoDB에서는 이렇게 PK와 저장 순서를 따로 정할 수 없습니다. InnoDB는 PK가 곧 저장 순서입니다.

PostgreSQL에는 클러스터형 인덱스가 없습니다. 테이블이 힙(heap) 구조라 행이 저장된 순서와 인덱스 순서가 아무 관계가 없습니다. `CLUSTER` 명령으로 한 번 물리적으로 재정렬할 수는 있지만, 그 뒤에 들어오는 데이터는 다시 순서 없이 쌓입니다. 계속 유지되는 클러스터형 인덱스가 아니라 일회성 재정렬입니다.

`CLUSTER`는 테이블을 통째로 새로 쓰면서 그동안 가장 강한 락을 잡아서, 수억 건 테이블에 운영 중에 돌리기 어렵습니다. 그래서 실무에서는 락을 짧게 잡는 확장 도구(pg_repack)를 쓰기도 합니다.

Oracle도 기본 테이블은 힙입니다. 대신 `ORGANIZATION INDEX`를 붙여 만든 IOT(Index-Organized Table)는 PK 순서로 B-Tree 안에 행을 저장해서, InnoDB 테이블과 비슷하게 동작합니다.

| DBMS | 기본 테이블 구조 | 클러스터형 인덱스 |
| --- | --- | --- |
| MySQL InnoDB | 클러스터형 | 항상 하나. PK, 없으면 NOT NULL UNIQUE, 없으면 숨은 키 |
| SQL Server | 직접 정함 | `CLUSTERED`로 지정. PK는 기본 클러스터형 |
| PostgreSQL | 힙 | 없음. `CLUSTER`는 일회성 재정렬 |
| Oracle | 힙 | IOT로 만들면 PK 순서 저장 |

> [!info]
> PostgreSQL에서 PK를 만들면 UNIQUE B-tree 인덱스가 생깁니다. 클러스터형 인덱스가 생기는 것이 아닙니다. MySQL 기준으로 알고 있는 내용을 PostgreSQL에 그대로 옮기면 어긋나는 지점입니다.

---

## 3. 직접 보기: 저장 순서

### MySQL: 넣은 순서와 상관없이 PK 순서

```sql
-- MySQL 8.0
CREATE DATABASE cluster_lab;
USE cluster_lab;

CREATE TABLE member (
    id    BIGINT       NOT NULL,
    email VARCHAR(100) NOT NULL,
    PRIMARY KEY (id)
);

INSERT INTO member VALUES (30, 'c@example.com');
INSERT INTO member VALUES (10, 'z@example.com');
INSERT INTO member VALUES (20, 'a@example.com');

SELECT * FROM member;
```

| id | email |
| --- | --- |
| 10 | z@example.com |
| 20 | a@example.com |
| 30 | c@example.com |

30, 10, 20 순서로 넣었는데 10, 20, 30으로 나옵니다. 클러스터형 인덱스를 처음부터 끝까지 읽었기 때문입니다.

다만 ORDER BY 없이 나오는 순서는 SQL 표준이 보장하지 않습니다. 이 결과는 옵티마이저가 클러스터형 인덱스로 훑기를 골랐기 때문이고, 다른 인덱스를 고르면 순서가 바뀝니다. 바로 아래에서 확인합니다.

```sql
CREATE INDEX idx_email ON member (email);

SELECT id FROM member;
EXPLAIN SELECT id FROM member;
```

이번에는 `id`가 이메일 순서(20, 30, 10)로 나올 수 있습니다. `EXPLAIN`의 `key`가 `idx_email`, `Extra`가 `Using index`로 나온다면 그 경우입니다. 보조 인덱스에도 `id`가 들어 있고 클러스터형 인덱스보다 작으니, 옵티마이저가 보조 인덱스를 처음부터 끝까지 읽은 것입니다. 실행 계획은 환경마다 다를 수 있어 내 결과를 적어 둡니다.

| 쿼리 | 나온 순서 내 결과 | EXPLAIN key 내 결과 |
| --- | --- | --- |
| `SELECT * FROM member` | | |
| `SELECT id FROM member` | | |

순서가 필요하면 ORDER BY를 꼭 씁니다.

### PostgreSQL: 쌓인 순서, 그리고 UPDATE하면 자리가 바뀜

```sql
-- PostgreSQL
CREATE TABLE member (
    id    BIGINT       PRIMARY KEY,
    email VARCHAR(100) NOT NULL
);

INSERT INTO member VALUES (30, 'c@example.com');
INSERT INTO member VALUES (10, 'z@example.com');
INSERT INTO member VALUES (20, 'a@example.com');

SELECT ctid, * FROM member;
```

| ctid | id | email |
| --- | --- | --- |
| (0,1) | 30 | c@example.com |
| (0,2) | 10 | z@example.com |
| (0,3) | 20 | a@example.com |

`ctid`는 행이 있는 자리입니다. `(0,1)`은 0번 페이지의 1번 칸이라는 뜻입니다. PK가 있어도 넣은 순서대로 쌓여 있습니다.

```sql
UPDATE member SET email = 'zz@example.com' WHERE id = 30;
SELECT ctid, * FROM member;
```

| ctid | id | email |
| --- | --- | --- |
| (0,2) | 10 | z@example.com |
| (0,3) | 20 | a@example.com |
| (0,4) | 30 | zz@example.com |

PostgreSQL은 UPDATE를 하면 행을 그 자리에서 고치지 않고 새 버전을 새 자리에 씁니다. 그래서 `id = 30`이 `(0,4)`로 옮겨 갔습니다. 옛 버전 `(0,1)`은 나중에 VACUUM이 치웁니다. 작은 테이블에서는 보통 이렇게 나오지만, 정확한 칸 번호는 환경에 따라 다를 수 있습니다.

PK 인덱스는 이 `ctid`를 들고 있습니다. 4장에서 다시 나옵니다.

---

## 4. 보조 인덱스는 PK를 들고 있다

InnoDB의 보조 인덱스 잎에는 인덱스 컬럼 값과 그 행의 **PK 값**이 들어 있습니다. 행의 주소를 들고 있지 않습니다.

`orders` 테이블로 보면 이렇습니다.

```sql
-- MySQL 8.0
CREATE TABLE orders (
    id         BIGINT   NOT NULL,
    member_id  BIGINT   NOT NULL,
    amount     INT      NOT NULL,
    ordered_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    KEY idx_member (member_id)
);

INSERT INTO orders VALUES
  (101, 7, 39000, '2026-12-01 10:00:00'),
  (102, 3, 12000, '2026-12-01 10:01:00'),
  (103, 7,  8000, '2026-12-01 10:02:00');
```

두 인덱스 안에는 이렇게 들어 있습니다.

| 클러스터형 인덱스 (PK 순) | 보조 인덱스 idx_member (member_id 순) |
| --- | --- |
| 101 → (7, 39000, 12-01 10:00) | (3, 102) |
| 102 → (3, 12000, 12-01 10:01) | (7, 101) |
| 103 → (7, 8000, 12-01 10:02) | (7, 103) |

보조 인덱스 항목은 `(member_id, id)`입니다. 같은 `member_id` 안에서는 `id` 순으로 정렬됩니다.

```sql
SELECT * FROM orders WHERE member_id = 7;
```

1. `idx_member`에서 `member_id = 7`을 찾습니다. `(7, 101)`, `(7, 103)`이 나옵니다.
2. PK 101로 클러스터형 인덱스를 루트부터 다시 내려가서 행을 읽습니다.
3. PK 103으로 한 번 더 내려갑니다.

B-Tree를 두 번 내려가는 셈입니다. 회원 한 명의 주문이 10건이면 2, 3번을 10번 합니다. 그 10건은 PK(주문 번호)가 띄엄띄엄이라 클러스터형 인덱스의 서로 다른 페이지에 흩어져 있고, 메모리에 없으면 각각 랜덤 I/O가 됩니다.

```sql
SELECT id FROM orders WHERE member_id = 7;
EXPLAIN SELECT id FROM orders WHERE member_id = 7;
```

이번에는 `Extra`에 `Using index`가 나옵니다. 보조 인덱스에 `id`가 이미 있어서 2, 3번이 없습니다. 이게 커버링 인덱스입니다. `member_id`로 걸러서 `id`만 필요한 쿼리(목록의 첫 단계 같은 것)는 따로 인덱스를 안 만들어도 이렇게 끝납니다.

### 왜 주소가 아니라 PK를 들고 있나

InnoDB에서는 페이지 분할이 일어나면 행이 다른 페이지로 옮겨 갑니다. 보조 인덱스가 주소를 들고 있다면 행이 옮겨 갈 때마다 모든 보조 인덱스를 고쳐야 합니다. PK를 들고 있으면 행이 어디로 가든 보조 인덱스는 그대로입니다.

대가는 위에서 본 "두 번 내려가기"입니다. PostgreSQL은 반대로 보조 인덱스가 `ctid`(자리)를 들고 있어서 한 번에 찾아가지만, 3장에서 본 것처럼 UPDATE로 행이 새 자리로 가면 인덱스에도 새 항목을 넣어야 합니다(같은 페이지 안에서 인덱스 컬럼이 안 바뀌면 HOT 업데이트라는 최적화로 피하기도 합니다).

| | InnoDB 보조 인덱스 | PostgreSQL 인덱스 | SQL Server 비클러스터형 |
| --- | --- | --- | --- |
| 잎에 든 단서 | PK 값 | ctid (페이지, 칸) | 클러스터형 키. 힙 테이블이면 RID(행 위치) |
| 행 찾기 | PK로 한 번 더 내려감 | 자리로 바로 감 | 클러스터형 키면 한 번 더 내려감 |

---

## 5. PK를 어떻게 고르느냐가 성능을 바꾼다

InnoDB에서 PK는 "유일한 값" 이상의 의미가 있습니다. 저장 순서이고, 모든 보조 인덱스에 복사되는 값입니다.

### PK 크기는 모든 보조 인덱스에 곱해진다

주문 10억 건, 보조 인덱스 3개인 테이블에서 PK를 BIGINT(8바이트)로 할 때와 UUID를 BINARY(16)으로 넣을 때를 비교해 봅니다.

| | PK 크기 | 보조 인덱스 3개에 더 들어가는 양 |
| --- | --- | --- |
| BIGINT | 8바이트 | 기준 |
| UUID, BINARY(16) | 16바이트 | 10억 × 3 × 8바이트 = 약 24GB 더 |
| UUID, CHAR(36) | 36바이트 이상 | 10억 × 3 × 28바이트 = 약 84GB 더 |

인덱스 자체의 오버헤드는 빼고 키 크기 차이만 곱한 어림값입니다. 인덱스가 커지면 메모리(버퍼 풀)에 덜 들어가고, 덜 들어가면 디스크 읽기가 늘어납니다. UUID를 쓸 거라면 문자열 대신 `BINARY(16)`으로 넣습니다.

### 넣는 순서가 PK 순서와 맞아야 한다

PK가 계속 커지는 값(AUTO_INCREMENT)이면 새 행은 항상 맨 끝 페이지에 붙습니다. 끝 페이지가 차면 새 페이지를 이어 붙입니다.

PK가 랜덤 값(UUID v4)이면 새 행이 B-Tree 여기저기의 가운데에 끼어듭니다. 끼어들 페이지가 꽉 차 있으면 페이지를 둘로 나눠 반씩 옮깁니다(페이지 분할).

```
순서대로 들어올 때 (AUTO_INCREMENT)
[1 2 3 4 5 ... 꽉 참] [... 꽉 참] [N N+1 ← 여기에만 붙음]

랜덤으로 들어올 때 (UUID v4)
[a3 b7 c1 ... 꽉 참]  ← 사이에 b2가 와야 함
→ [a3 b2 ... 반]  [b7 c1 ... 반]   페이지 분할
```

MySQL 문서에 따르면 순서대로 넣은 페이지는 15/16쯤 차고, 랜덤으로 넣은 페이지는 1/2에서 15/16 사이로 찹니다. 같은 데이터인데 페이지 수가 더 많아지고, 새 행이 들어갈 페이지가 테이블 전체에 퍼져 있어서 그 페이지들을 다 메모리에 올려 둬야 쓰기가 빠릅니다. 테이블이 메모리보다 커지는 순간 INSERT마다 디스크 읽기가 붙습니다.

직접 비교해 보려면 같은 테이블을 두 개 만들고 100만 건씩 넣어 봅니다.

```sql
-- MySQL 8.0
CREATE TABLE seq_pk  (id BIGINT     NOT NULL AUTO_INCREMENT PRIMARY KEY, payload CHAR(100) NOT NULL);
CREATE TABLE uuid_pk (id BINARY(16) NOT NULL PRIMARY KEY,               payload CHAR(100) NOT NULL);

SET SESSION cte_max_recursion_depth = 1000000;

INSERT INTO seq_pk (payload)
WITH RECURSIVE s (n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM s WHERE n < 1000000)
SELECT REPEAT('x', 100) FROM s;

INSERT INTO uuid_pk (id, payload)
WITH RECURSIVE s (n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM s WHERE n < 1000000)
SELECT RANDOM_BYTES(16), REPEAT('x', 100) FROM s;

ANALYZE TABLE seq_pk, uuid_pk;

SELECT table_name, data_length, index_length
  FROM information_schema.TABLES
 WHERE table_schema = 'cluster_lab' AND table_name IN ('seq_pk', 'uuid_pk');
```

`RANDOM_BYTES(16)`은 UUID v4처럼 완전히 랜덤인 16바이트를 만듭니다. `data_length`가 클러스터형 인덱스 크기입니다.

| 테이블 | INSERT 시간 내 결과 | data_length 내 결과 |
| --- | --- | --- |
| seq_pk | | |
| uuid_pk | | |

100만 건은 메모리에 다 들어가서 시간 차이는 작게 나올 수 있습니다. `data_length`는 페이지가 덜 찬 만큼 `uuid_pk`가 더 크게 나올 것으로 예상합니다. 수억 건이 되어 버퍼 풀을 넘으면 시간 차이가 크게 벌어집니다.

PK를 무엇으로 만들지(AUTO_INCREMENT, UUID v7, Snowflake 등)는 [[Auto Increment]]에 정리했습니다.

### PK 범위로 읽으면 빠르다

클러스터형 인덱스는 PK 순서로 이어져 있으니 PK 범위 조회는 잎 페이지를 이어서 읽습니다.

```sql
SELECT * FROM orders WHERE id BETWEEN 1000000 AND 1001000;
```

이 1,001건은 PK가 이어져 있어서 몇 개 페이지에 모여 있습니다. 반면 4장의 `member_id = 7` 같은 보조 인덱스 조회는 결과 행이 여기저기 흩어져 있습니다. 같은 건수라도 PK 범위가 읽는 페이지가 훨씬 적습니다.

그래서 InnoDB에서는 "자주 함께 읽는 행이 PK로 붙어 있게" PK를 정하기도 합니다. 예를 들어 회원별 주문을 가장 많이 읽는 서비스라면 PK를 `(member_id, id)`로 잡아 한 회원의 주문을 한곳에 모을 수 있습니다. 대신 새 주문이 회원별 자리에 끼어들어 쓰기에서는 랜덤 삽입이 되니, 읽기와 쓰기 중 무엇이 중요한지 보고 정합니다.

```sql
-- 실습 정리 (MySQL)
DROP DATABASE cluster_lab;
```

---

## 정리

- 클러스터형 인덱스는 데이터의 저장 순서를 정하는 인덱스이고, 테이블당 하나만 있을 수 있습니다. 정확히는 B-Tree 안의 논리적 순서이고, 디스크의 페이지가 나란히 붙어 있다는 보장은 없습니다.
- 클러스터형 인덱스는 끝에 행 데이터가 바로 있어서, 조회할 때 한 번에 행에 도달합니다.
- MySQL InnoDB는 PK가 곧 클러스터형 인덱스입니다. PK가 없으면 NOT NULL UNIQUE 인덱스를, 그것도 없으면 숨은 6바이트 키를 씁니다.
- SQL Server는 클러스터형인지 아닌지를 직접 지정합니다. Oracle은 기본이 힙이고 IOT를 만들면 PK 순서로 저장합니다.
- PostgreSQL에는 유지되는 클러스터형 인덱스라는 개념 자체가 없습니다. `CLUSTER`는 일회성 재정렬입니다.
- InnoDB 보조 인덱스는 행의 주소 대신 PK 값을 들고 있어서, 행을 읽으려면 클러스터형 인덱스를 한 번 더 내려갑니다. 필요한 컬럼이 보조 인덱스에 다 있으면(커버링) 그 단계가 없어집니다.
- InnoDB에서 PK는 모든 보조 인덱스에 복사되니 작아야 하고, 넣는 순서대로 커지는 값이어야 페이지 분할이 적습니다.

> [!quote] 한 줄 요약
> 클러스터형 인덱스는 테이블 본체가 키 순서로 정렬된 인덱스이고, InnoDB에서는 PK가 그 역할을 해서 PK 선택이 저장 순서, 보조 인덱스 크기, 쓰기 속도를 다 정합니다.

외울 골격

- 잎에 행 전체, 테이블당 하나, 논리적 순서
- InnoDB: PK → NOT NULL UNIQUE → 숨은 6바이트 키
- SQL Server 직접 지정, PostgreSQL 힙(CLUSTER는 일회성), Oracle IOT
- 보조 인덱스 잎 = (인덱스 컬럼, PK), 두 번 내려감, 커버링이면 한 번
- PK는 작게, 증가하는 값으로. 랜덤 PK는 페이지 분할

> [!question]- InnoDB 테이블에 PK도 UNIQUE도 없으면 클러스터형 인덱스는 어떻게 되나요?
> InnoDB가 6바이트 숨은 행 번호로 `GEN_CLUST_INDEX`라는 클러스터형 인덱스를 만듭니다. 그래서 InnoDB 테이블에는 클러스터형 인덱스가 항상 있습니다.

> [!question]- InnoDB 보조 인덱스의 잎에는 무엇이 들어 있나요? PostgreSQL 인덱스와 무엇이 다른가요?
> 인덱스 컬럼 값과 그 행의 PK 값이 들어 있습니다. PostgreSQL 인덱스는 PK 대신 행의 자리(`ctid`)를 들고 있어서 한 번에 찾아갑니다.

> [!question]- `SELECT id FROM orders WHERE member_id = 7`은 왜 테이블 본체를 안 읽어도 되나요?
> `idx_member` 잎에 `member_id`와 PK인 `id`가 같이 있어서 인덱스만 읽고 답을 낼 수 있기 때문입니다. `EXPLAIN`의 `Extra`에 `Using index`가 나옵니다.

> [!question]- InnoDB에서 UUID v4를 PK로 쓰면 무엇이 나빠지나요?
> 랜덤 값이라 새 행이 B-Tree 가운데에 끼어들어 페이지 분할이 잦아지고, 페이지가 덜 차서 테이블이 커집니다. 그리고 PK가 모든 보조 인덱스에 복사되니 16바이트(문자열이면 36바이트 이상) 키가 인덱스 크기를 키웁니다.

> [!question]- ORDER BY 없이 `SELECT * FROM member`를 하면 InnoDB에서 PK 순서로 나오는데, 이걸 믿어도 되나요?
> 안 됩니다. 옵티마이저가 클러스터형 인덱스를 훑었기 때문에 그렇게 나온 것이고, 다른 인덱스를 고르면 순서가 바뀝니다. 순서가 필요하면 ORDER BY를 씁니다.

> [!question]- PostgreSQL에서 `CLUSTER`를 돌리면 클러스터형 인덱스가 생기나요?
> 아닙니다. 그 순간 한 번 인덱스 순서로 테이블을 다시 쓸 뿐이고, 이후에 들어오거나 UPDATE된 행은 다시 빈자리에 쌓입니다.
