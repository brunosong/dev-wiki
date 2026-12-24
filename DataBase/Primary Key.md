---
tags:
  - INDEX
  - PK
---

# Primary Key

> 관련 문서: [[INDEX]], [[Clustered Key ( 클러스터형 인덱스 )]], [[Auto Increment]]

프라이머리 키에 대해 궁금했던 점을 정리했습니다. PK가 무엇인지 짚고, PostgreSQL로 직접 테스트해 본 내용을 이어서 씁니다. 같은 질문을 MySQL(InnoDB)에 던지면 답이 달라지는 곳이 있어서, 그 부분은 MySQL 8.0으로 따로 해 봅니다.

예제는 회원과 주문이 수억 건씩 쌓이는 큰 서비스를 가정합니다.

이 글에서는 다음을 다룹니다.

1. 프라이머리 키란?
2. PK는 테이블 생성 시 꼭 만들어야 하나?
3. PK가 없으면 인덱스는 어떻게 되나
4. 인덱스 종류는 어떻게 구분되나
5. PK가 없는 테이블에 나중에 PK를 추가할 수 있나
6. PK와 UNIQUE는 무엇이 다른가
7. PK가 없으면 실무에서 생기는 일

> [!info] 미리 알아둘 용어
> - 제약 조건(constraint): 테이블에 들어갈 수 있는 값을 DB가 막아 주는 규칙입니다. PK, UNIQUE, NOT NULL, FOREIGN KEY가 있습니다.
> - 복합 키: 컬럼 두 개 이상을 묶어서 만든 키입니다.
> - UNIQUE 인덱스: 같은 값이 두 번 들어가지 못하게 막는 인덱스입니다.
> - 클러스터형 인덱스: 테이블 데이터 자체가 그 키 순서로 정렬되어 저장되는 인덱스입니다. [[Clustered Key ( 클러스터형 인덱스 )]]에 정리했습니다.
> - 힙(heap) 테이블: 행을 키 순서 없이 빈자리에 쌓아 두는 테이블 구조입니다. PostgreSQL의 테이블이 이 구조입니다.
> - 복제(replication): 원본 DB의 변경을 다른 DB 서버에 똑같이 따라 적용하는 것입니다.

---

## 1. 프라이머리 키란?

프라이머리 키, 즉 기본키는 DB에서 특정 레코드를 유일하게 식별하는 데 쓰는 필드 또는 필드의 집합입니다. PK 컬럼에는 같은 값이 두 번 들어갈 수 없고, NULL도 들어갈 수 없습니다. 테이블당 PK는 하나만 둘 수 있습니다.

### 필드

MEMBER_ID를 PK로 잡고 AUTO_INCREMENT로 멤버 아이디를 관리한다면 이렇게 됩니다.

| MEMBER_ID | MEMBER_NAME | … |
| --- | --- | --- |
| 1 | BrunoSong | … |
| 2 | BrunoSong | … |

MEMBER_ID는 유일한 값으로만 넣을 수 있습니다. 이름은 같아도 MEMBER_ID가 다르니 서로 다른 회원입니다.

| MEMBER_ID | MEMBER_NAME | … |
| --- | --- | --- |
| 1 | BrunoSong | … |
| 1 | KIM | … |

이런 식으로는 저장할 수 없습니다.

직접 넣어 보면 이렇게 막힙니다.

```sql
-- MySQL 8.0
CREATE TABLE member (
    member_id   BIGINT       NOT NULL AUTO_INCREMENT,
    member_name VARCHAR(100) NOT NULL,
    PRIMARY KEY (member_id)
);

INSERT INTO member (member_id, member_name) VALUES (1, 'BrunoSong');
INSERT INTO member (member_id, member_name) VALUES (1, 'KIM');
```

```
ERROR 1062 (23000): Duplicate entry '1' for key 'member.PRIMARY'
```

MySQL 8.0.19부터는 키 이름 앞에 테이블 이름이 붙어서 `member.PRIMARY`로 나옵니다. 그 전 버전은 `'PRIMARY'`만 나옵니다.

PostgreSQL에서는 같은 상황에서 이렇게 나옵니다.

```
ERROR:  duplicate key value violates unique constraint "member_pkey"
DETAIL:  Key (member_id)=(1) already exists.
```

PostgreSQL은 PK 제약 이름을 따로 안 주면 `테이블명_pkey`로 붙입니다.

NULL도 넣을 수 없습니다. MySQL은 PK 컬럼을 NULL 허용으로 선언하는 것부터 막습니다.

```sql
CREATE TABLE member_null (id BIGINT NULL, PRIMARY KEY (id));
```

```
ERROR 1171 (42000): All parts of a PRIMARY KEY must be NOT NULL; if you need NULL in a key, use UNIQUE instead
```

### 필드의 집합

ORDER_ID와 ITEM_ID를 PK로 잡은 ORDER_ITEM 테이블이 있다면 이렇게 됩니다.

| ORDER_ID | ITEM_ID | … |
| --- | --- | --- |
| ORDER_1 | ITEM_1 |  |
| ORDER_1 | ITEM_2 |  |

위처럼 입력할 수 있습니다. 한 주문에 상품이 여러 개 들어가니 ORDER_ID는 겹쳐도 됩니다.

| ORDER_ID | ITEM_ID | … |
| --- | --- | --- |
| ORDER_1 | ITEM_1 |  |
| ORDER_1 | ITEM_1 |  |

하지만 두 컬럼에 들어간 값이 모두 같다면 입력할 수 없습니다.

```sql
-- MySQL 8.0
CREATE TABLE order_item (
    order_id VARCHAR(20) NOT NULL,
    item_id  VARCHAR(20) NOT NULL,
    quantity INT         NOT NULL,
    PRIMARY KEY (order_id, item_id)
);

INSERT INTO order_item VALUES ('ORDER_1', 'ITEM_1', 1);
INSERT INTO order_item VALUES ('ORDER_1', 'ITEM_2', 1);  -- 들어감
INSERT INTO order_item VALUES ('ORDER_1', 'ITEM_1', 3);  -- 막힘
```

```
ERROR 1062 (23000): Duplicate entry 'ORDER_1-ITEM_1' for key 'order_item.PRIMARY'
```

복합 키 값은 `-`로 이어서 보여 줍니다.

복합 PK에서는 컬럼 순서도 중요합니다. `(order_id, item_id)`로 만든 PK는 [[INDEX]]의 복합 인덱스처럼 왼쪽부터 정렬됩니다. 그래서 `WHERE order_id = 'ORDER_1'`은 PK로 빨리 찾지만, `WHERE item_id = 'ITEM_1'`만으로는 PK를 범위로 쓰지 못합니다. "이 상품이 들어간 주문"을 자주 찾는다면 `item_id`로 시작하는 인덱스를 따로 만듭니다.

JPA로 복합 PK를 매핑하면 이렇게 됩니다.

```java
@Embeddable
public class OrderItemId implements Serializable {
    private String orderId;
    private String itemId;
    // equals, hashCode 필수
}

@Entity
@Table(name = "order_item")
public class OrderItem {
    @EmbeddedId
    private OrderItemId id;
    private int quantity;
}
```

같은 키로 두 번 `persist` 하면 DB가 1062 오류를 내고, 스프링에서는 `DataIntegrityViolationException`(하위 타입 `DuplicateKeyException`)으로 바뀌어 올라옵니다.

여기까지는 다들 아는 내용이니 이제 궁금했던 것들을 보겠습니다. 2장부터 5장까지는 전부 PostgreSQL로 테스트했습니다.

---

## 2. PK는 테이블 생성 시 꼭 만들어야 하나?

```sql
create table member (
		id BIGINT not null,
		name varchar(100) not null
);
```

PK를 설정하지 않고 테이블을 생성해도 테이블은 만들어집니다.

PK가 있는지 확인해 보겠습니다.

```sql
SELECT A.* 
	 , B.*
  FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS       A
     , INFORMATION_SCHEMA.CONSTRAINT_COLUMN_USAGE B
 WHERE 1=1 
   AND A.TABLE_SCHEMA    = 'public'  -- 스키마 명
   AND A.TABLE_NAME      = 'member'
   AND A.CONSTRAINT_TYPE = 'PRIMARY KEY'
   AND A.TABLE_CATALOG   = B.TABLE_CATALOG
   AND A.TABLE_SCHEMA    = B.TABLE_SCHEMA
   AND A.TABLE_NAME      = B.TABLE_NAME
   AND A.CONSTRAINT_NAME = B.CONSTRAINT_NAME
;
```

![[Primary Key 01.png]]

PK가 존재하지 않습니다.

> [!info] 원래 쿼리의 조건 오류
> 원래 적어 뒀던 쿼리는 `A.TABLE_CATALOG = 'public' --데이터베이스 명`이었습니다. PostgreSQL에서 `TABLE_CATALOG`는 데이터베이스 이름(여기서는 `postgres`)이고, `public`은 스키마 이름이라 `TABLE_SCHEMA`에 넣어야 합니다. 5장 캡처(Primary Key 04)를 보면 `table_catalog`가 `postgres`, `table_schema`가 `public`으로 나옵니다.
>
> `TABLE_CATALOG = 'public'`으로 조회하면 PK가 있어도 결과가 항상 비어 나옵니다. 그래서 위 캡처의 빈 결과는 "PK가 없다"는 증거가 되지 못합니다. 결론(PK가 없음)은 맞지만 고친 쿼리로 다시 확인해야 합니다.

PostgreSQL 전용 카탈로그로 보면 더 짧습니다.

```sql
SELECT conname, contype
  FROM pg_constraint
 WHERE conrelid = 'public.member'::regclass;
```

`contype`이 `p`인 줄이 PK입니다. 지금은 NOT NULL 말고 걸린 제약이 없어서, PK 줄이 나오지 않습니다(PostgreSQL 18부터는 NOT NULL도 이 카탈로그에 `n`으로 나옵니다. 버전에 따라 결과가 다르니 확인 필요).

### MySQL은 PK 없는 테이블을 막을 수도 있습니다

MySQL도 기본값으로는 PK 없는 테이블을 만들어 줍니다. 다만 8.0.13부터는 `sql_require_primary_key`를 켜면 막을 수 있습니다.

```sql
SET SESSION sql_require_primary_key = ON;
CREATE TABLE member_nopk (id BIGINT NOT NULL, name VARCHAR(100) NOT NULL);
```

```
ERROR 3750 (HY000): Unable to create or change a table without a primary key, when the system variable 'sql_require_primary_key' is set. ...
```

클라우드 관리형 MySQL이나 그룹 복제(Group Replication)를 쓰는 곳은 PK가 사실상 필수라 이 값을 켜 두는 경우가 많습니다. 이유는 7장에 적었습니다.

---

## 3. PK가 없으면 인덱스는 어떻게 되나

### Q

PK를 만들면 인덱스가 같이 만들어집니다. 그럼 위처럼 PK가 없을 때는 어디에선가 자동으로 INDEX를 만들었을까요?

### A

```sql
select * from pg_catalog.pg_indexes where tablename like 'member%';
```

인덱스를 조회해 봤지만 인덱스는 없었습니다.

> [!info]
> 원래 적어 뒀던 쿼리는 테이블명이 `memeber%`로 오타가 나 있었습니다. 그 상태로는 어떤 테이블도 안 걸리니 결과가 항상 비어 나옵니다. `member%`로 고쳐서 다시 확인해야 정확한 결과입니다.

PostgreSQL에서는 이 답이 맞습니다. 테이블이 힙 구조라서 인덱스가 하나도 없어도 테이블이 존재할 수 있습니다. 행은 빈자리에 쌓이고, 찾을 때는 처음부터 끝까지 훑습니다.

### MySQL에서 같은 질문을 하면

MySQL InnoDB는 답이 다릅니다. InnoDB는 테이블 자체가 클러스터형 인덱스라서 인덱스 없는 테이블이 있을 수 없습니다. PK를 안 주면 InnoDB가 숨은 키를 만들어 씁니다.

```sql
-- MySQL 8.0
CREATE DATABASE pk_lab;
USE pk_lab;

CREATE TABLE member_nopk (
    id   BIGINT       NOT NULL,
    name VARCHAR(100) NOT NULL
);

SHOW INDEX FROM member_nopk;   -- 결과 없음
```

`SHOW INDEX`에는 아무것도 안 나옵니다. 그런데 InnoDB 내부 카탈로그를 보면 인덱스가 하나 있습니다.

```sql
SELECT t.NAME AS table_name, i.NAME AS index_name
  FROM information_schema.INNODB_INDEXES i
  JOIN information_schema.INNODB_TABLES  t ON t.TABLE_ID = i.TABLE_ID
 WHERE t.NAME = 'pk_lab/member_nopk';
```

| table_name | index_name |
| --- | --- |
| pk_lab/member_nopk | GEN_CLUST_INDEX |

`GEN_CLUST_INDEX`가 InnoDB가 몰래 만든 클러스터형 인덱스입니다. 키는 6바이트짜리 숨은 행 번호(`DB_ROW_ID`)이고, SQL로는 볼 수도 조건에 쓸 수도 없습니다. 정확한 규칙은 [[Clustered Key ( 클러스터형 인덱스 )]]에 있습니다.

### 다른 테이블 조회

![[Primary Key 02.png]]

PK가 걸린 다른 테이블을 조회해 보면 인덱스가 잡혀 있는 것이 보입니다. `tbl_test`의 PK 인덱스 `pk_tbl_test`가 `CREATE UNIQUE INDEX ... USING btree (test_code)`로 나옵니다.

---

## 4. 인덱스 종류는 어떻게 구분되나

### Q

클러스터형 인덱스와 논클러스터형 인덱스는 어떻게 구분될까요?

### A

tbl_test 테이블에 인덱스를 추가합니다.

`CREATE INDEX tbl_test_test_name_idx ON public.tbl_test (test_name);`

![[Primary Key 03.png]]

조회해 보면 PK 쪽은 UNIQUE INDEX로, 방금 만든 쪽은 그냥 INDEX로 나옵니다.

처음에는 이 차이를 클러스터형과 논클러스터형의 차이라고 봤는데, 다시 확인해 보니 그게 아니었습니다. UNIQUE는 중복을 허용하지 않는다는 제약일 뿐이고 물리적 저장 순서와는 관계가 없습니다.

애초에 PostgreSQL에는 클러스터형 인덱스라는 개념이 없습니다. 테이블이 힙 구조라서 인덱스 순서와 실제 저장 순서가 따로 놉니다. `CLUSTER` 명령으로 한 번 재정렬할 수는 있지만 그 뒤에 들어오는 데이터는 다시 순서 없이 쌓입니다.

클러스터형과 논클러스터형을 나눠서 볼 수 있는 건 MySQL InnoDB나 SQL Server 쪽입니다. 이 내용은 [[Clustered Key ( 클러스터형 인덱스 )]]에 정리했습니다.

PostgreSQL에서 인덱스가 PK용인지, UNIQUE인지 보려면 `pg_index`를 봅니다.

```sql
SELECT c.relname AS index_name, i.indisprimary, i.indisunique, i.indisclustered
  FROM pg_index i
  JOIN pg_class c ON c.oid = i.indexrelid
 WHERE i.indrelid = 'public.tbl_test'::regclass;
```

| index_name | indisprimary | indisunique | indisclustered |
| --- | --- | --- | --- |
| pk_tbl_test | true | true | false |
| tbl_test_test_name_idx | false | false | false |

`indisclustered`는 "마지막으로 `CLUSTER`를 돌릴 때 이 인덱스를 기준으로 썼다"는 표시일 뿐입니다. `CLUSTER tbl_test USING pk_tbl_test;`를 돌리면 `true`로 바뀌지만, 이후 들어오는 행의 저장 순서를 지켜 주지는 않습니다.

---

## 5. PK가 없는 테이블에 나중에 PK를 추가할 수 있나

### Q

PK가 없는 기존 테이블에 PK를 추가할 수 있을까요?

### A

PK를 추가해 보겠습니다.

`ALTER TABLE public."member" ADD CONSTRAINT member_pk PRIMARY KEY (id);`

![[Primary Key 04.png]]

PK가 생성되었습니다.

그럼 인덱스도 같이 생성되었을까요?

```sql
select * from pg_catalog.pg_indexes where tablename like 'member%';
```

![[Primary Key 05.png]]

PK를 지정하자마자 인덱스가 생성되는 것을 확인할 수 있습니다. PostgreSQL은 PK 제약을 걸 때 그 컬럼에 UNIQUE B-tree 인덱스를 자동으로 만들어 줍니다. 캡처를 보면 인덱스 이름이 제약 이름과 같은 `member_pk`이고, 정의가 `CREATE UNIQUE INDEX member_pk ON public.member USING btree (id)`입니다.

> [!tip]
> 다른 분들과 이야기하다 보면 PK가 인덱스라고 말하는 경우가 가끔 있습니다. 정확히는 "PK를 만들면 그 컬럼에 UNIQUE 인덱스가 자동으로 생성된다"가 맞는 표현입니다.
>
> 여기에 한 가지 더 붙여야 합니다. MySQL InnoDB에서는 그 인덱스가 클러스터형이라 테이블 데이터 자체가 PK 순서로 저장되지만, PostgreSQL에서는 그냥 일반 UNIQUE 인덱스입니다. 같은 PK인데 DBMS에 따라 저장 구조가 다릅니다.

### 이미 중복이 있으면

PK를 나중에 거는 경우는 대개 PK 없이 쌓인 테이블이라, 중복이나 NULL이 이미 들어 있을 수 있습니다. 그러면 PK 추가가 실패합니다.

```sql
-- PostgreSQL
CREATE TABLE member2 (id BIGINT, name VARCHAR(100));
INSERT INTO member2 VALUES (1, 'BrunoSong'), (1, 'KIM');

ALTER TABLE member2 ADD CONSTRAINT member2_pk PRIMARY KEY (id);
```

```
ERROR:  could not create unique index "member2_pk"
DETAIL:  Key (id)=(1) is duplicated.
```

PK를 걸기 전에 중복부터 찾아서 정리합니다.

```sql
SELECT id, COUNT(*) FROM member2 GROUP BY id HAVING COUNT(*) > 1;
```

`id`에 NULL이 있으면 PK가 컬럼을 NOT NULL로 바꾸려다 실패합니다(`column "id" of relation "member2" contains null values` 류의 오류. 정확한 문구는 확인 필요).

### 수억 건 테이블에 PK를 걸 때

위 `ALTER TABLE ... ADD PRIMARY KEY`는 인덱스를 만드는 동안 테이블에 가장 강한 락(ACCESS EXCLUSIVE)을 잡습니다. 이 락이 걸려 있는 동안은 SELECT도 기다립니다. 수억 건이면 인덱스를 만드는 데 오래 걸리니, 운영 중인 테이블에 그대로 돌리면 그동안 서비스가 멈춥니다.

PostgreSQL에서는 인덱스를 먼저 락 없이 만들고, 그 인덱스를 PK로 붙이는 두 단계로 나눕니다.

```sql
-- 1단계: 쓰기를 막지 않고 UNIQUE 인덱스를 만듭니다. 트랜잭션 블록 안에서는 못 돌립니다.
CREATE UNIQUE INDEX CONCURRENTLY member_id_uidx ON public.member (id);

-- 2단계: 만들어 둔 인덱스를 PK로 붙입니다. 인덱스를 새로 만들지 않아서 금방 끝납니다.
ALTER TABLE public.member ADD CONSTRAINT member_pk PRIMARY KEY USING INDEX member_id_uidx;
```

2단계가 끝나면 인덱스 이름이 제약 이름(`member_pk`)으로 바뀝니다. 컬럼이 NULL 허용이면 2단계에서 NOT NULL로 바꾸느라 테이블을 한 번 훑으니, 컬럼을 미리 NOT NULL로 만들어 두는 편이 낫습니다.

MySQL InnoDB에서는 PK를 추가하면 클러스터형 인덱스가 바뀌는 것이라 테이블 전체를 PK 순서로 다시 만듭니다(rebuild). 온라인 DDL로 돌리면 그동안 읽기와 쓰기는 되지만, 수억 건이면 디스크를 테이블 크기만큼 더 쓰고 오래 걸립니다. 그래서 InnoDB 테이블은 처음부터 PK를 잡고 만드는 것이 원칙입니다.

---

## 6. PK와 UNIQUE는 무엇이 다른가

둘 다 중복을 막고, 둘 다 UNIQUE 인덱스를 만듭니다. 다른 점은 셋입니다.

| | PK | UNIQUE |
| --- | --- | --- |
| NULL | 못 넣음 | 넣을 수 있음. 여러 개도 됨 |
| 테이블당 개수 | 하나 | 여러 개 |
| InnoDB 저장 구조 | 클러스터형 인덱스(테이블 본체) | 보조 인덱스 |

UNIQUE 컬럼에 NULL이 여러 개 들어가는 것은 MySQL과 PostgreSQL 둘 다 같습니다. NULL은 "모르는 값"이라 NULL끼리는 같다고 보지 않기 때문입니다.

```sql
-- MySQL 8.0
CREATE TABLE member_email (
    id    BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(100) NULL,
    UNIQUE KEY uk_email (email)
);

INSERT INTO member_email (email) VALUES (NULL);             -- 들어감
INSERT INTO member_email (email) VALUES (NULL);             -- 또 들어감
INSERT INTO member_email (email) VALUES ('a@example.com');  -- 들어감
INSERT INTO member_email (email) VALUES ('a@example.com');  -- 막힘
```

```
ERROR 1062 (23000): Duplicate entry 'a@example.com' for key 'member_email.uk_email'
```

PostgreSQL 15부터는 `UNIQUE NULLS NOT DISTINCT`로 NULL도 하나만 들어가게 할 수 있습니다.

### PK로 무엇을 고르나

큰 서비스의 회원 테이블이라면 이메일이나 전화번호를 PK로 쓰지 않습니다. 이메일은 바뀔 수 있고, PK가 바뀌면 그 PK를 들고 있는 모든 테이블(주문, 결제, 로그 수억 건)을 같이 고쳐야 하기 때문입니다.

그래서 보통은 의미 없는 번호(대리 키)를 PK로 두고, 이메일처럼 업무상 유일해야 하는 값에는 UNIQUE를 겁니다. 위 `member_email` 테이블이 그 모양입니다. 번호를 어떻게 만드는지는 [[Auto Increment]]에 정리했습니다.

---

## 7. PK가 없으면 실무에서 생기는 일

PostgreSQL에서 PK 없는 테이블은 "인덱스 없는 테이블"이라 찾을 때마다 다 훑는 문제가 있습니다. MySQL에서는 숨은 키 덕에 테이블은 돌아가지만, 큰 서비스에서는 다른 문제가 더 큽니다.

**복제 지연**이 대표적입니다. MySQL은 기본으로 바뀐 행 자체를 바이너리 로그에 남기고(row 기반 복제), 복제 서버는 그 행을 찾아서 똑같이 바꿉니다. PK가 있으면 PK로 바로 찾지만, PK도 다른 인덱스도 없으면 행을 찾으려고 테이블을 훑어야 합니다.

예를 들어 PK 없는 1억 건 테이블에서 원본이 `DELETE ... WHERE created_at < '2026-01-01'`로 10만 건을 지웠다고 해 보겠습니다. 원본에서는 문장 하나지만, 복제 서버는 "이 행을 지워라" 10만 개를 받습니다. MySQL 8.0은 기본 설정에서 해시를 써서 이 부담을 줄이긴 하지만, 그래도 PK로 바로 찾는 것과는 비교가 안 됩니다. 그동안 복제 서버는 원본보다 뒤처지고, 복제 서버에서 읽는 화면은 옛날 데이터를 보여 줍니다.

그 밖에도 이런 일이 생깁니다.

- 그룹 복제(Group Replication)와 InnoDB Cluster는 PK가 없는 테이블에 쓰기를 거부합니다.
- 숨은 행 번호(`DB_ROW_ID`)는 PK 없는 모든 테이블이 같이 쓰는 전역 카운터라, 이런 테이블에 동시에 많이 넣으면 그 카운터에서 경합이 생길 수 있습니다(버전마다 개선 여부가 달라 확인 필요).
- 중복된 행이 들어가도 DB가 막지 않습니다. 나중에 "같은 주문이 두 번 결제됨" 같은 데이터를 손으로 골라내야 합니다.

MySQL 8.0.30부터는 `sql_generate_invisible_primary_key`를 켜 두면 PK 없이 만든 테이블에 `my_row_id`라는 보이지 않는 AUTO_INCREMENT PK를 MySQL이 자동으로 붙여 줍니다. 그래도 직접 PK를 잡는 것이 먼저입니다.

```sql
-- 실습 정리 (MySQL)
DROP DATABASE pk_lab;
```

---

## 정리

- PK는 레코드를 유일하게 식별하는 컬럼 또는 컬럼의 조합이고, 중복과 NULL이 들어갈 수 없으며 테이블당 하나입니다.
- PostgreSQL에서는 PK 없이도 테이블이 만들어지고, 그때는 인덱스도 만들어지지 않습니다.
- MySQL InnoDB는 PK가 없으면 숨은 클러스터형 인덱스(`GEN_CLUST_INDEX`)를 만듭니다. `SHOW INDEX`에는 안 보입니다.
- PostgreSQL에서 PK를 나중에 `ALTER TABLE ... ADD CONSTRAINT`로 추가할 수 있고, 그 순간 UNIQUE 인덱스가 자동으로 생깁니다. 큰 테이블은 `CREATE UNIQUE INDEX CONCURRENTLY` 뒤에 `USING INDEX`로 붙입니다.
- UNIQUE 인덱스인지 아닌지와, 클러스터형인지 아닌지는 서로 다른 얘기입니다. 섞으면 안 됩니다.
- PostgreSQL에는 유지되는 클러스터형 인덱스가 없습니다. 이 개념은 MySQL InnoDB와 SQL Server 쪽 얘기입니다.
- PK와 UNIQUE의 차이는 NULL 허용, 개수, InnoDB에서의 저장 구조입니다.
- MySQL에서 PK가 없으면 복제 서버가 행을 찾느라 뒤처지는 문제가 생깁니다.

> [!quote] 한 줄 요약
> PK는 행을 하나로 짚는 키이고 UNIQUE 인덱스를 데려오지만, 그 인덱스가 테이블 본체인지(InnoDB) 따로 있는지(PostgreSQL)는 DB마다 다릅니다.

외울 골격

- 중복 불가, NULL 불가, 테이블당 하나
- PostgreSQL: PK 없으면 인덱스도 없음, PK 추가 시 UNIQUE B-tree 생성
- InnoDB: PK 없으면 GEN_CLUST_INDEX(6바이트 숨은 키)
- 큰 테이블 PK 추가: CONCURRENTLY로 인덱스 먼저, USING INDEX로 붙이기
- PK와 UNIQUE: NULL, 개수, 저장 구조
- PK 없음 → 복제 지연, 중복 데이터

> [!question]- PostgreSQL에서 PK 없이 만든 테이블에는 인덱스가 있나요? MySQL InnoDB에서는요?
> PostgreSQL에는 없습니다. 힙 테이블이라 인덱스 없이도 존재합니다. InnoDB는 숨은 클러스터형 인덱스 `GEN_CLUST_INDEX`를 만들어 둡니다. `SHOW INDEX`에는 안 나오고 `information_schema.INNODB_INDEXES`에서 보입니다.

> [!question]- `information_schema`로 PK를 찾을 때 `TABLE_CATALOG = 'public'`으로 조회하면 왜 안 되나요?
> PostgreSQL에서 `TABLE_CATALOG`는 데이터베이스 이름이고 `public`은 스키마 이름이기 때문입니다. PK가 있어도 결과가 비어 나옵니다. `TABLE_SCHEMA = 'public'`으로 조회해야 합니다.

> [!question]- UNIQUE 컬럼에 NULL을 두 번 넣으면 어떻게 되나요?
> 둘 다 들어갑니다. MySQL과 PostgreSQL 모두 NULL끼리는 같은 값으로 보지 않습니다. PostgreSQL 15부터는 `NULLS NOT DISTINCT`로 막을 수 있습니다.

> [!question]- 운영 중인 수억 건 PostgreSQL 테이블에 PK를 바로 `ALTER TABLE ... ADD PRIMARY KEY`로 걸면 무엇이 문제인가요?
> 인덱스를 만드는 동안 ACCESS EXCLUSIVE 락을 잡아서 SELECT까지 막힙니다. `CREATE UNIQUE INDEX CONCURRENTLY`로 인덱스를 먼저 만들고 `ADD CONSTRAINT ... PRIMARY KEY USING INDEX`로 붙입니다.

> [!question]- 회원 테이블의 PK로 이메일을 쓰지 않는 이유는 무엇인가요?
> 이메일은 바뀔 수 있고, PK가 바뀌면 그 PK를 참조하는 모든 테이블을 같이 고쳐야 하기 때문입니다. 의미 없는 번호를 PK로 두고 이메일에는 UNIQUE를 겁니다.

> [!question]- MySQL에서 PK 없는 큰 테이블이 복제 지연을 만드는 이유는 무엇인가요?
> row 기반 복제에서 복제 서버는 바뀐 행을 찾아서 똑같이 적용하는데, PK가 없으면 행마다 찾을 방법이 없어 테이블을 훑어야 하기 때문입니다.
