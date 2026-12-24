---
tags:
  - INDEX
---

# INDEX

> 관련 문서: [[Primary Key]], [[Clustered Key ( 클러스터형 인덱스 )]], [[정규화를 잘 하면 3억 테이블 조회속도는 좋아질까]], [[파티션 실습 (MySQL)]], [[OFFSET 페이징이 느린 이유와 키셋 페이징]]

디비에서 속도를 개선하려면 무엇을 알아야 할까요? 잘 설계된 테이블은 기본입니다. 그럼 테이블을 잘 설계하려면 무엇이 필요할까요? 여기서는 INDEX를 정리했습니다.

예제는 큰 쇼핑몰의 주문 테이블 `orders`를 가정합니다. 실제 서비스에서는 수억 건이 쌓이는 테이블이지만, 노트북에서는 100만 건으로 줄여서 해 보고 건수가 커지면 무엇이 달라지는지 따로 적습니다. SQL은 MySQL 8.0(InnoDB) 기준입니다.

이 글에서는 다음을 다룹니다.

1. INDEX 란?
2. 디스크 I/O (랜덤 I/O와 순차 I/O)
3. 인덱스와 정렬
4. B-Tree로 찾아 내려가는 모습
5. 실습: 인덱스가 있을 때와 없을 때
6. 인덱스를 만들어도 못 타는 경우
7. 인덱스의 분류

> [!info] 미리 알아둘 용어
> - 풀 테이블 스캔(full scan): 테이블을 처음부터 끝까지 다 읽는 것입니다. `EXPLAIN`의 `type`에 `ALL`로 나옵니다.
> - 인덱스 레인지 스캔: 인덱스에서 조건에 맞는 구간만 읽는 것입니다. `type`에 `range`, `ref` 같은 값으로 나옵니다.
> - 순차 I/O, 랜덤 I/O: 디스크에서 붙어 있는 곳을 이어서 읽는 것과, 흩어진 곳을 하나씩 찾아가서 읽는 것입니다.
> - 페이지: InnoDB가 디스크와 메모리 사이에서 데이터를 주고받는 단위입니다. 기본 16KB입니다. 행 하나만 필요해도 그 행이 든 페이지 전체를 읽습니다.
> - B-Tree: 대부분의 RDBMS 인덱스가 쓰는 정렬된 나무 모양 자료구조입니다. 정확히는 잎(leaf)에만 데이터가 있는 B+Tree입니다.
> - EXPLAIN: 쿼리를 실제로 돌리지 않고 DB가 어떤 방법으로 읽을지 계획만 보여 주는 명령입니다.
> - 커버링 인덱스: 쿼리에 필요한 컬럼이 전부 인덱스 안에 있어서 테이블 본체를 안 읽어도 되는 경우입니다. `Extra`에 `Using index`로 나옵니다.

---

## 1. INDEX 란?

추가적인 쓰기 작업과 저장 공간을 써서 데이터베이스 테이블의 검색 속도를 높이는 자료구조를 인덱스라고 합니다.

책에서 원하는 내용을 찾을 때 모든 페이지를 넘겨 보면 오래 걸립니다. 그래서 책의 저자들은 맨 앞이나 맨 뒤에 색인을 넣습니다. 데이터베이스의 인덱스가 책의 색인과 같습니다. 책의 내용은 파일에 해당하고, 색인으로 알아낼 수 있는 페이지 번호는 데이터 파일에 저장된 레코드의 주소에 비유할 수 있습니다.

데이터베이스도 테이블의 모든 데이터를 검색하면 시간이 오래 걸리기 때문에, 데이터와 데이터의 위치를 담은 자료구조를 만들어 빠르게 조회할 수 있게 돕습니다.

![[INDEX.png]]

위 그림은 인덱스가 `company_id` 값과 행의 주소(pointer)를 들고 있는 모습입니다. `company_id = 18`을 찾으면 인덱스에서 18이 모인 네 줄만 보고, 그 주소로 테이블의 행 네 개를 찾아갑니다.

이 그림은 PostgreSQL이나 MyISAM처럼 테이블과 인덱스가 따로 있는 구조(힙 구조)에 딱 맞습니다. MySQL InnoDB는 조금 다릅니다. InnoDB의 보조 인덱스는 행의 주소 대신 **PK 값**을 들고 있고, 그 PK로 클러스터형 인덱스를 한 번 더 찾아 내려갑니다. 자세한 내용은 [[Clustered Key ( 클러스터형 인덱스 )]]에 있습니다.

인덱스를 활용하면 데이터를 조회하는 SELECT뿐 아니라 UPDATE, DELETE의 성능도 함께 올라갑니다. 그 연산을 수행하려면 대상을 먼저 조회해야 하기 때문입니다.

InnoDB에서는 속도보다 더 큰 문제도 있습니다. 인덱스 없이 UPDATE, DELETE를 하면 InnoDB는 대상을 찾으려고 훑은 행에 전부 락을 겁니다. 그래서 조건에 맞는 행이 몇 개 안 되어도 테이블 전체가 잠긴 것처럼 됩니다. 5장 마지막에서 직접 확인합니다.

INDEX가 없는 컬럼을 조회해야 한다면 전체를 훑는 full scan을 해야 합니다. 풀스캔은 전체를 비교하며 탐색하기 때문에 처리 속도가 떨어집니다.

---

## 2. 디스크 I/O (랜덤 I/O와 순차 I/O)

랜덤 I/O는 디스크 드라이브의 플래터(원판)를 돌려서 읽어야 할 데이터가 있는 위치로 디스크 헤드를 옮긴 다음 데이터를 읽는 것을 말합니다. 사실 순차 I/O도 하는 작업은 같습니다. 그렇다면 둘의 차이는 무엇일까요?

순차 I/O는 연속된 3개의 페이지에 접근하는 방식이라 디스크에 기록할 때 시스템 콜을 한 번만 요청합니다. 반면 랜덤 I/O는 3개의 페이지를 기록하려고 시스템 콜을 3번 합니다.

> [!info] 시스템 콜이란?
> 시스템 호출(system call)은 운영 체제의 커널이 제공하는 서비스에 대해, 응용 프로그램의 요청에 따라 커널에 접근하기 위한 인터페이스입니다. C나 C++로 작성된 프로그램도 보통 시스템 호출을 직접 부르지 않고, C 표준 라이브러리의 `read()`, `write()` 같은 함수를 거쳐서 부릅니다.

즉 디스크에 기록할 위치를 찾기 위해 순차 I/O는 디스크 헤드를 1번 움직였고, 랜덤 I/O는 3번 움직인 것입니다.

디스크에 데이터를 쓰고 읽는 데 걸리는 시간은 디스크 헤드를 읽고 쓸 위치로 옮기는 단계에서 결정됩니다. 그래서 이 예에서는 순차가 랜덤보다 거의 3배 빠르다고 볼 수 있습니다. 디스크의 성능은 헤드의 위치 이동 없이 얼마나 많은 데이터를 한 번에 기록하느냐로 결정된다고 볼 수 있습니다.

그래서 여러 번 쓰기나 읽기를 요청하는 랜덤 I/O 작업의 부하가 훨씬 큽니다. 데이터베이스는 대부분의 작업에서 이런 작은 데이터를 빈번히 읽고 쓰기 때문에, MySQL 서버에는 그룹 커밋이나 바이너리 로그 버퍼, InnoDB 로그 버퍼 같은 기능이 내장되어 있습니다.

### SSD에서는 어떻게 되나

위 설명은 헤드가 있는 HDD 기준입니다. 요즘 DB 서버는 대부분 SSD(NVMe)를 쓰는데, SSD에는 움직이는 헤드가 없습니다.

그래도 SSD에서도 랜덤 I/O가 순차 I/O보다 느립니다. 차이가 HDD만큼 크지 않을 뿐입니다. 그리고 1장에서 본 것처럼 DB는 행 하나가 필요해도 16KB 페이지를 통째로 읽기 때문에, "페이지를 몇 번 읽느냐"가 비용이라는 점은 SSD에서도 그대로입니다.

정확한 차이는 장비마다 다릅니다. 이 글에서는 "랜덤 I/O 한 번은 순차로 페이지 여러 장을 읽는 것보다 비싸다"까지만 가져갑니다.

### 쓰기와 동기화

랜덤 I/O든 순차 I/O든 파일에 쓴 내용을 디스크에 확실히 남기려면 동기화(fsync 또는 flush)가 필요합니다. 그런데 순차 I/O라도 파일 동기화가 빈번히 발생하면 랜덤 I/O처럼 비효율적으로 처리될 때가 많습니다.

기업용 데이터베이스 서버에는 캐시 메모리가 달린 RAID 컨트롤러를 일반적으로 씁니다. RAID 컨트롤러의 캐시 메모리는 파일 동기화가 아주 빈번히 호출되는 순차 I/O를 효율적으로 처리하도록 바꿔 주는 역할을 합니다. 전원이 나가도 캐시 내용을 지키도록 배터리(BBU)가 달린 컨트롤러를 씁니다.

### 쿼리 튜닝과 랜덤 I/O

쿼리를 튜닝해서 랜덤 I/O를 순차 I/O로 바꾸는 방법은 사실 그리 많지 않습니다. 일반적으로 쿼리 튜닝의 목적은 랜덤 I/O 자체를 줄이는 것입니다. 여기서 랜덤 I/O를 줄인다는 것은 쿼리를 처리하는 데 꼭 필요한 데이터만 읽도록 개선한다는 뜻입니다.

인덱스 레인지 스캔은 데이터를 읽을 때 주로 랜덤 I/O를 쓰고, 풀 테이블 스캔은 순차 I/O를 씁니다. 정확히 말하면 인덱스 자체는 정렬된 순서로 이어서 읽지만, 보조 인덱스에서 찾은 행마다 본체를 찾아가는 부분이 랜덤 I/O입니다.

그래서 큰 테이블의 레코드 대부분을 읽는 작업에서는 인덱스를 쓰지 않고 풀 테이블 스캔을 하도록 유도할 때도 있습니다. 순차 I/O가 랜덤 I/O보다 훨씬 빨리 많은 레코드를 읽어올 수 있기 때문입니다. 이런 방식은 OLTP처럼 데이터 갱신 위주의 웹서비스보다 데이터 웨어하우스나 통계 작업에서 자주 씁니다.

몇 퍼센트부터 풀스캔이 나은지는 정해진 값이 없습니다. Real MySQL 책은 전체의 20~25%를 넘게 읽으면 풀스캔이 낫다는 어림값을 듭니다. MySQL 옵티마이저는 이 비율을 그대로 쓰지 않고, 통계로 두 방법의 비용을 계산해서 고릅니다. 5장의 `status` 예제에서 직접 봅니다.

> [!info]
> OLTP: On-Line Transaction Processing (데이터 갱신 위주)
> 네트워크상의 여러 이용자가 실시간으로 데이터베이스의 데이터를 갱신하거나 조회하는 등의 단위 작업을 처리하는 방식입니다. 주문, 결제, 회원 정보 변경처럼 짧은 트랜잭션이 아주 많이 들어옵니다.
>
> OLAP: On-Line Analytical Processing (데이터 조회 위주)
> 정보 위주의 처리 분석을 뜻합니다. 의사결정에 활용할 정보를 얻게 해주는 기술입니다. "지난달 지역별 매출"처럼 많은 행을 한 번에 읽어 집계합니다.

---

## 3. 인덱스와 정렬

DBMS도 테이블의 모든 데이터를 검색해서 원하는 결과를 가져오려면 시간이 오래 걸립니다. 그래서 컬럼의 값과 해당 레코드가 저장된 주소를 키와 값의 쌍(key-value pair)으로 만들어 인덱스로 두는 것입니다. InnoDB의 보조 인덱스는 이 "주소" 자리에 PK 값을 둡니다.

책의 찾아보기와 DBMS 인덱스의 중요한 공통점은 정렬입니다. 책의 찾아보기도 내용이 많아지면 원하는 검색어를 찾는 데 시간이 걸립니다. 그래서 최대한 빠르게 찾아갈 수 있도록 "ㄱ", "ㄴ", "ㄷ" 순서로 정렬해 둡니다. DBMS의 인덱스도 마찬가지로 컬럼의 값을 주어진 순서로 미리 정렬해서 보관합니다.

> [!info]
> 프로그래밍 언어의 자료구조와 비교하면 이렇습니다. SortedList는 DBMS의 인덱스와 같은 자료구조이고, ArrayList는 데이터 파일과 같은 자료구조입니다. SortedList는 저장되는 값을 항상 정렬된 상태로 유지하고, ArrayList는 저장되는 순서 그대로 유지합니다. DBMS의 인덱스도 SortedList처럼 컬럼의 값을 항상 정렬된 상태로 유지하고, 데이터 파일은 ArrayList처럼 저장된 순서대로 정렬 없이 그대로 저장합니다.
>
> 자바에는 `SortedList`라는 클래스가 없습니다(C#에 있는 이름입니다). 자바로 치면 키 순서를 유지하는 `TreeMap`이 인덱스에 가깝습니다. 그리고 InnoDB의 데이터 파일은 ArrayList가 아니라 PK 순서로 정렬된 `TreeMap`에 가깝습니다. 이 차이는 [[Clustered Key ( 클러스터형 인덱스 )]]에 정리했습니다.

SortedList 자료구조는 데이터가 저장될 때마다 정렬해야 하므로 저장 과정이 복잡하고 느립니다. 대신 이미 정렬되어 있어서 원하는 값을 아주 빨리 찾아올 수 있습니다. DBMS의 인덱스도 마찬가지입니다. 인덱스가 많은 테이블은 INSERT, UPDATE, DELETE 처리가 느려지지만, 이미 정렬된 색인을 가지고 있어서 SELECT는 매우 빠르게 처리할 수 있습니다.

결론적으로 DBMS에서 인덱스는 INSERT, UPDATE, DELETE 성능을 희생하고 읽기 속도를 높이는 기능입니다. 그래서 인덱스를 하나 더 추가할지 말지는, 저장 속도를 어디까지 희생할 수 있는지와 읽기 속도를 얼마나 더 빠르게 만들어야 하는지에 따라 결정해야 합니다.

SELECT 쿼리의 WHERE 조건절에 쓰이는 컬럼이라고 전부 인덱스로 만들면 데이터 저장 성능이 떨어지고 인덱스 크기가 비대해져서 오히려 역효과가 납니다.

### 쓰기 비용 예제

`orders`에 인덱스가 PK 말고 4개 있다고 해 보겠습니다.

```sql
INSERT INTO orders (member_id, status, coupon_code, phone, amount, ordered_at)
VALUES (4242, 'DONE', NULL, '01012345678', 39000, '2026-12-04 10:00:00');
```

이 INSERT 한 번에 InnoDB가 고치는 B-Tree는 5개입니다. 클러스터형 인덱스(테이블 본체) 하나와 보조 인덱스 4개입니다. 보조 인덱스마다 정렬된 자리를 찾아 끼워 넣어야 합니다.

UPDATE는 바뀌는 컬럼이 들어 있는 인덱스만 고칩니다. `UPDATE orders SET amount = 0 WHERE id = 7`은 `amount`가 든 인덱스가 없으면 본체만 고칩니다. `UPDATE orders SET member_id = 1 WHERE id = 7`은 `member_id`가 든 인덱스에서 옛 항목을 지우고 새 자리에 다시 넣습니다.

하루 주문이 수백만 건인 서비스라면 "보조 인덱스 하나 추가"는 하루 수백만 번의 B-Tree 수정이 더 생긴다는 뜻입니다. 인덱스를 늘리기 전에 그 인덱스를 실제로 쓰는 쿼리가 있는지부터 봅니다.

---

## 4. B-Tree로 찾아 내려가는 모습

인덱스가 왜 빠른지는 "몇 페이지를 읽느냐"로 보면 잡힙니다.

B-Tree는 맨 위 루트 페이지, 중간 페이지, 맨 아래 잎(leaf) 페이지로 되어 있습니다. 루트와 중간 페이지는 "이 값 이상은 아래 몇 번 페이지로 가라"는 안내판만 들고 있습니다. 실제 값은 잎 페이지에 정렬되어 있습니다.

```
                 [루트: ~ 500만 | 500만 ~ ]
                 /                        \
    [중간: ~ 100만 | 100만 ~ ...]      [중간: ...]
        /         \
 [잎: 1, 2, 3 ... ]  [잎: ... 100만, 100만1 ... ]  ...
```

`member_id = 4242`를 찾을 때 DB는 루트에서 한 번, 중간에서 한 번, 잎에서 한 번 페이지를 읽습니다. 데이터가 아무리 많아도 나무의 높이만큼만 내려갑니다.

### 높이는 얼마나 될까

어림 계산입니다. 16KB 페이지에 BIGINT 키를 안내판으로 넣으면 키 하나에 대략 14바이트(키 8바이트, 자식 페이지 번호 4바이트, 레코드 헤더 등)가 듭니다.

| 높이 | 계산 | 담을 수 있는 키 수 (어림) |
| --- | --- | --- |
| 2 | 1,100 × 1,100 | 약 120만 |
| 3 | 1,100 × 1,100 × 1,100 | 약 13억 |
| 4 | 1,100의 4제곱 | 약 1조 4천억 |

16KB ÷ 14바이트로 한 페이지에 안내판이 1,100개쯤 들어간다고 놓고 곱한 값입니다. 잎 페이지에 행 전체가 들어가는 클러스터형 인덱스는 잎 하나에 들어가는 행이 훨씬 적어서 높이가 한 단계쯤 더 생깁니다.

그래서 수억 건짜리 테이블도 인덱스로 한 건을 찾을 때는 페이지 3~4개를 읽습니다. 그리고 루트와 중간 페이지는 자주 쓰여서 거의 항상 메모리(버퍼 풀)에 있습니다. 디스크까지 가는 것은 대개 잎 페이지 한두 개입니다.

풀스캔은 다릅니다. 행이 200바이트인 3억 건 테이블이면 데이터만 60GB, 16KB 페이지로 약 370만 장입니다. 인덱스로 찾으면 3~4장, 풀스캔이면 370만 장입니다.

---

## 5. 실습: 인덱스가 있을 때와 없을 때

### 준비

연습용 데이터베이스를 따로 만들고, 주문 100만 건을 넣습니다. 회원은 10만 명이라 한 사람당 평균 10건입니다.

```sql
CREATE DATABASE index_lab;
USE index_lab;

CREATE TABLE orders (
    id          BIGINT      NOT NULL AUTO_INCREMENT,
    member_id   BIGINT      NOT NULL,
    status      VARCHAR(10) NOT NULL,     -- 95%가 DONE, 5%가 CANCEL
    coupon_code VARCHAR(20) NULL,         -- 1,000건에 1건만 쿠폰 사용
    phone       VARCHAR(20) NOT NULL,
    amount      INT         NOT NULL,
    ordered_at  DATETIME    NOT NULL,
    PRIMARY KEY (id)
) ENGINE=InnoDB;

SET SESSION cte_max_recursion_depth = 1000000;

INSERT INTO orders (member_id, status, coupon_code, phone, amount, ordered_at)
WITH RECURSIVE seq (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 1000000
)
SELECT FLOOR(1 + RAND() * 100000),
       IF(RAND() < 0.95, 'DONE', 'CANCEL'),
       IF(n % 1000 = 0, CONCAT('CP', n % 7), NULL),
       CONCAT('010', LPAD(n, 8, '0')),
       FLOOR(1000 + RAND() * 100000),
       TIMESTAMP('2026-09-01') + INTERVAL FLOOR(RAND() * 90 * 24 * 3600) SECOND
FROM seq;

ANALYZE TABLE orders;
```

`cte_max_recursion_depth`는 재귀 CTE가 몇 번까지 돌 수 있는지 정하는 값이고 기본이 1,000입니다. 100만 번 돌려야 해서 이 세션에서만 늘립니다.

`RAND()`를 쓰기 때문에 데이터는 돌릴 때마다 조금씩 다릅니다. 아래에 적은 `rows` 값은 통계로 추정한 값이라 내 화면과 조금 다를 수 있습니다.

### 실습 1: 인덱스 없이 회원의 주문 찾기

```sql
EXPLAIN SELECT * FROM orders WHERE member_id = 4242;
```

| 항목 | 값 | 뜻 |
| --- | --- | --- |
| type | `ALL` | 풀 테이블 스캔 |
| key | `NULL` | 쓴 인덱스 없음 |
| rows | 100만 안팎 | 이만큼 읽을 거라고 추정 |
| Extra | `Using where` | 다 읽으면서 조건으로 걸러냄 |

10건을 찾으려고 100만 건을 다 읽습니다. 실서비스 규모(수억 건)면 `rows`도 수억이 됩니다.

### 실습 2: 인덱스를 만들고 다시

```sql
CREATE INDEX idx_member ON orders (member_id);

EXPLAIN SELECT * FROM orders WHERE member_id = 4242;
```

| 항목 | 값 | 뜻 |
| --- | --- | --- |
| type | `ref` | 인덱스에서 같은 값을 찾아 읽음 |
| key | `idx_member` | 방금 만든 인덱스를 씀 |
| rows | 10 안팎 | 회원 한 명의 주문 수만큼 |
| Extra | (비어 있음) | |

실제 시간도 재서 적어 둡니다. `EXPLAIN`을 빼고 쿼리를 그대로 돌리면 mysql 클라이언트가 끝에 `(0.xx sec)`를 찍어 줍니다.

| 쿼리 | 인덱스 없음 | 인덱스 있음 |
| --- | --- | --- |
| `SELECT * FROM orders WHERE member_id = 4242` 내 결과 | | |

`EXPLAIN ANALYZE`를 쓰면 계획과 함께 실제로 걸린 시간과 읽은 행 수도 나옵니다. 이건 쿼리를 실제로 돌립니다.

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE member_id = 4242;
```

### 실습 3: 커버링 인덱스

```sql
EXPLAIN SELECT id, member_id FROM orders WHERE member_id = 4242;
```

`Extra`에 `Using index`가 나옵니다. InnoDB 보조 인덱스에는 `member_id`와 PK인 `id`가 같이 들어 있어서, 이 쿼리는 인덱스만 읽고 끝납니다. 본체를 찾아가는 랜덤 I/O가 없습니다.

`SELECT *`로 바꾸면 `Using index`가 사라집니다. `amount`, `ordered_at` 같은 컬럼은 본체에만 있어서, 찾은 10건마다 본체를 한 번씩 찾아가야 합니다.

### 실습 4: 복합 인덱스와 왼쪽부터 규칙

"회원의 최근 한 달 주문"은 아주 흔한 쿼리입니다. 두 컬럼을 묶어서 인덱스를 만듭니다.

```sql
CREATE INDEX idx_member_time ON orders (member_id, ordered_at);

EXPLAIN SELECT * FROM orders
WHERE member_id = 4242 AND ordered_at >= '2026-11-01';
```

`type`은 `range`, `key`는 `idx_member_time`이 나옵니다. 인덱스 안에서 `member_id = 4242`인 묶음으로 가고, 그 안이 `ordered_at` 순으로 정렬되어 있으니 11월 1일부터만 읽습니다.

이 인덱스는 전화번호부와 같습니다. 성으로 먼저 정렬하고 같은 성 안에서 이름으로 정렬한 책입니다. "김씨 중 이름이 민으로 시작하는 사람"은 빨리 찾지만, "이름이 민수인 사람"은 성을 모르면 책을 다 넘겨야 합니다.

```sql
EXPLAIN SELECT * FROM orders WHERE ordered_at >= '2026-11-01';
```

이 쿼리는 `type`이 `ALL`입니다. 인덱스의 첫 컬럼 `member_id` 조건이 없어서 `idx_member_time`을 범위로 쓸 수 없습니다.

MySQL 8.0.13부터는 스킵 스캔이 있어서 조건이 맞으면 첫 컬럼 없이도 인덱스를 쓰기도 합니다(`Extra`에 `Using index for skip scan`). 다만 필요한 컬럼이 전부 인덱스에 있어야 하는 등 조건이 까다로워서 `SELECT *`에서는 안 나옵니다.

`(member_id, ordered_at)` 인덱스가 생기면 `(member_id)` 하나짜리 인덱스는 필요 없어집니다. `member_id`만 쓰는 쿼리도 복합 인덱스의 왼쪽 부분으로 처리되기 때문입니다. 겹치는 인덱스는 지웁니다.

```sql
DROP INDEX idx_member ON orders;
```

### 실습 5: 대부분이 같은 값이면 인덱스를 안 씀

```sql
CREATE INDEX idx_status ON orders (status);

EXPLAIN SELECT * FROM orders WHERE status = 'DONE';
EXPLAIN SELECT * FROM orders WHERE status = 'CANCEL';
```

`DONE`은 전체의 95%입니다. 인덱스로 95만 건을 찾고 한 건씩 본체를 찾아가느니 처음부터 쭉 읽는 편이 싸서, 옵티마이저는 보통 `ALL`을 고릅니다. 2장에서 본 "대부분을 읽을 땐 풀스캔"이 이 경우입니다.

`CANCEL`(5%, 약 5만 건)은 `ref`가 나올 수도 있고 `ALL`이 나올 수도 있습니다. 통계와 버전에 따라 갈려서 여기에는 답을 적지 않습니다.

| 쿼리 | type 내 결과 | key 내 결과 |
| --- | --- | --- |
| `status = 'DONE'` | | |
| `status = 'CANCEL'` | | |

값의 종류가 적고 한 값에 몰린 컬럼(상태, 성별, 삭제 여부)은 단독 인덱스로 효과가 적습니다. 이런 컬럼은 복합 인덱스의 뒤쪽에 붙여서 씁니다.

### 실습 6: 인덱스 없는 UPDATE는 테이블을 잠근다

세션 두 개를 엽니다. `coupon_code`에는 아직 인덱스가 없습니다.

```sql
-- 세션 A
BEGIN;
UPDATE orders SET status = 'CANCEL' WHERE coupon_code = 'CP3';
-- 아직 COMMIT 하지 않습니다
```

```sql
-- 세션 B
SET SESSION innodb_lock_wait_timeout = 5;
UPDATE orders SET amount = amount + 1 WHERE id = 7;
```

`id = 7`은 쿠폰을 안 쓴 주문이라 세션 A의 대상이 아닙니다. 그런데도 세션 B는 기다리다가 5초 뒤에 이 오류를 냅니다.

```
ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

세션 A는 `coupon_code = 'CP3'`인 행을 찾으려고 100만 건을 다 훑었고, 기본 격리 수준(REPEATABLE READ)에서 InnoDB는 훑은 행에 전부 락을 겁니다. 조건에 맞는 행은 140건쯤인데 잠긴 행은 100만 건입니다.

세션 A를 `ROLLBACK` 하고, 인덱스를 만든 뒤 같은 순서로 다시 해 봅니다.

```sql
-- 세션 A
ROLLBACK;
CREATE INDEX idx_coupon ON orders (coupon_code);
BEGIN;
UPDATE orders SET status = 'CANCEL' WHERE coupon_code = 'CP3';
```

이번에는 세션 B의 UPDATE가 바로 끝납니다. 세션 A가 인덱스로 140건만 찾아서 그 행들만 잠갔기 때문입니다. 확인이 끝나면 세션 A도 `ROLLBACK` 합니다.

격리 수준이 READ COMMITTED면 InnoDB는 조건에 안 맞는 행의 락을 바로 풀어 줘서 이 현상이 훨씬 덜합니다. 그래도 100만 건을 훑는 비용은 그대로입니다.

---

## 6. 인덱스를 만들어도 못 타는 경우

인덱스가 있어도 쿼리를 어떻게 쓰느냐에 따라 못 씁니다. 실무에서 가장 자주 보는 두 가지입니다.

### 컬럼을 함수로 감싼 경우

```sql
CREATE INDEX idx_time ON orders (ordered_at);

-- 인덱스를 못 씀: type ALL
EXPLAIN SELECT * FROM orders WHERE DATE(ordered_at) = '2026-11-01';

-- 인덱스를 씀: type range, key idx_time
EXPLAIN SELECT * FROM orders
WHERE ordered_at >= '2026-11-01' AND ordered_at < '2026-11-02';
```

인덱스에는 `ordered_at` 값이 정렬되어 있지, `DATE(ordered_at)` 값이 정렬되어 있지 않습니다. 그래서 DB는 행마다 함수를 계산해 봐야 해서 다 읽습니다. 컬럼은 그대로 두고 값 쪽을 범위로 바꿉니다.

MySQL 8.0.13부터는 함수 결과로 인덱스를 만들 수도 있습니다(`CREATE INDEX idx_day ON orders ((DATE(ordered_at)));`). 다만 쿼리를 범위로 고치는 쪽이 인덱스를 하나 덜 만들어서 보통 낫습니다.

### 타입이 달라 몰래 변환되는 경우

```sql
CREATE INDEX idx_phone ON orders (phone);

-- 문자열 컬럼에 숫자를 넣음: type ALL
EXPLAIN SELECT * FROM orders WHERE phone = 01000000001;

-- 문자열로 비교: type ref, key idx_phone
EXPLAIN SELECT * FROM orders WHERE phone = '01000000001';
```

`phone`은 VARCHAR인데 숫자와 비교하면, MySQL은 행마다 `phone`을 숫자로 바꿔서 비교합니다. 컬럼을 함수로 감싼 것과 같은 상황이라 인덱스를 못 씁니다. 첫 번째 쿼리 뒤에 `SHOW WARNINGS;`를 치면 타입 변환 때문에 `idx_phone`을 못 썼다는 경고가 나옵니다(경고 문구는 버전에 따라 다를 수 있어 직접 확인 필요).

자바에서 `Long` 타입으로 전화번호를 바인딩하면 이 일이 그대로 생깁니다. 결과는 똑같이 나오니 개발할 때는 모르고, 데이터가 쌓인 운영에서 느려진 뒤에 찾게 됩니다.

```java
// 잘못된 예: 문자열 컬럼에 숫자를 바인딩
jdbcTemplate.queryForList("SELECT * FROM orders WHERE phone = ?", 1000000001L);

// 맞는 예: 컬럼 타입과 같은 문자열로 바인딩
jdbcTemplate.queryForList("SELECT * FROM orders WHERE phone = ?", "01000000001");
```

### 치우기

```sql
DROP DATABASE index_lab;
```

---

## 7. 인덱스의 분류

인덱스를 역할별로 나누면 프라이머리 키(Primary Key)와 보조 키(Secondary Key)로 구분할 수 있습니다.

데이터 저장 방식(알고리즘)별로 나누면 분류가 상당히 많지만, 대표적으로 B-Tree 인덱스와 Hash 인덱스로 구분합니다. 그 외에 Fractal-Tree 인덱스 같은 알고리즘도 있습니다.

DB마다 실제로 쓸 수 있는 것은 다릅니다.

| 종류 | 어디서 쓰나 | 특징 |
| --- | --- | --- |
| B-Tree (B+Tree) | MySQL InnoDB, PostgreSQL, Oracle, SQL Server 기본 | 같은 값, 범위, 정렬 모두 됨 |
| Hash | PostgreSQL(`USING hash`), MySQL MEMORY 엔진 | 같은 값만 찾음. 범위와 정렬은 못 함 |
| Fractal-Tree | TokuDB(Percona) | 쓰기에 강했지만 TokuDB는 지금 지원이 끝난 엔진 |
| 전문 검색(Full-text) | MySQL `FULLTEXT`, PostgreSQL GIN | 문장 속 단어 검색 |
| 공간(R-Tree 등) | MySQL `SPATIAL`, PostgreSQL GiST | 좌표, 영역 검색 |

InnoDB 테이블에 `USING HASH`를 적어도 오류 없이 B-Tree로 만들어집니다. InnoDB에는 "어댑티브 해시 인덱스"라는 것이 따로 있는데, 자주 찾는 페이지를 InnoDB가 알아서 메모리에 해시로 만들어 두는 내부 기능이라 사용자가 만드는 인덱스가 아닙니다.

```sql
CREATE TABLE hash_test (code VARCHAR(10), INDEX idx_code (code) USING HASH) ENGINE=InnoDB;
SHOW INDEX FROM hash_test;   -- Index_type 칸에 BTREE가 나옵니다
```

프라이머리 키는 [[Primary Key]]에, 물리적 저장 순서를 정하는 클러스터형 인덱스는 [[Clustered Key ( 클러스터형 인덱스 )]]에 따로 정리했습니다.

---

## 정리

- 인덱스는 쓰기 비용과 저장 공간을 더 써서 읽기 속도를 얻는 자료구조입니다. 공짜가 아닙니다.
- 인덱스가 없으면 DB는 풀스캔을 해야 하고, 인덱스가 너무 많으면 INSERT, UPDATE, DELETE가 느려지고 인덱스 크기도 비대해집니다.
- InnoDB에서 인덱스 없이 UPDATE, DELETE를 하면 훑은 행이 전부 잠깁니다. 인덱스는 속도뿐 아니라 동시성 문제이기도 합니다.
- HDD의 성능은 헤드를 얼마나 적게 움직이느냐로 결정됩니다. SSD는 차이가 작지만, 랜덤 I/O가 순차 I/O보다 비싸다는 점은 같습니다.
- 쿼리 튜닝의 목표는 랜덤 I/O를 순차 I/O로 바꾸는 것이 아니라 랜덤 I/O 자체를 줄이는 것, 즉 꼭 필요한 데이터만 읽게 만드는 것입니다.
- 테이블의 대부분을 읽어야 하는 작업에서는 오히려 풀 테이블 스캔이 빠를 수 있고, 옵티마이저도 그렇게 고릅니다.
- B-Tree는 수억 건이어도 높이가 3~4라서, 인덱스로 한 건을 찾을 때 읽는 페이지는 몇 장뿐입니다.
- 복합 인덱스는 왼쪽 컬럼부터 써야 하고, 컬럼을 함수로 감싸거나 타입이 다른 값과 비교하면 인덱스를 못 씁니다.
- 인덱스는 역할별로 프라이머리 키와 보조 키로, 알고리즘별로 B-Tree와 Hash 등으로 나뉩니다. InnoDB는 사용자 인덱스를 B-Tree로만 만듭니다.

> [!quote] 한 줄 요약
> 인덱스는 정렬해 둔 색인이라 몇 페이지만 읽고 찾게 해 주지만, 쓰기마다 비용을 내고 쿼리를 잘못 쓰면 못 탑니다.

외울 골격

- 정렬된 색인, 쓰기 비용과 공간을 내고 읽기를 삼
- 페이지 단위로 읽음, 랜덤 I/O를 줄이는 게 튜닝
- B-Tree 높이 3~4, 대부분을 읽을 땐 풀스캔
- EXPLAIN: type(ALL, ref, range), key, rows, Extra(Using index)
- 복합 인덱스는 왼쪽부터, 함수와 형변환은 인덱스를 못 탐
- 인덱스 없는 UPDATE는 훑은 행을 다 잠금

> [!question]- `EXPLAIN` 결과에서 `type`이 `ALL`이고 `key`가 `NULL`이면 무슨 뜻인가요?
> 인덱스를 쓰지 않고 테이블을 처음부터 끝까지 읽는다는 뜻입니다. 조건에 맞는 인덱스가 없거나, 옵티마이저가 풀스캔이 더 싸다고 판단한 경우입니다.

> [!question]- 인덱스가 있는데도 `WHERE status = 'DONE'`이 풀스캔으로 나오는 이유는 무엇인가요?
> DONE이 전체의 95%라서, 인덱스로 찾고 행마다 본체를 찾아가는 랜덤 I/O보다 처음부터 쭉 읽는 순차 I/O가 싸다고 옵티마이저가 판단했기 때문입니다.

> [!question]- `(member_id, ordered_at)` 인덱스가 있을 때 `WHERE ordered_at >= '2026-11-01'`만 쓰면 왜 인덱스를 못 쓰나요?
> 인덱스는 `member_id`로 먼저 정렬되어 있어서, 첫 컬럼 조건 없이는 `ordered_at`의 범위가 인덱스 여기저기에 흩어져 있기 때문입니다. 성을 모르고 이름으로 전화번호부를 찾는 것과 같습니다.

> [!question]- `SELECT id, member_id FROM orders WHERE member_id = ?`에 `Using index`가 나오는 이유는 무엇인가요?
> InnoDB 보조 인덱스에는 인덱스 컬럼과 함께 PK가 들어 있어서, `member_id`와 `id`를 인덱스만 읽고 다 얻을 수 있기 때문입니다.

> [!question]- `WHERE DATE(ordered_at) = '2026-11-01'`을 인덱스를 타게 고치면 어떻게 되나요?
> `WHERE ordered_at >= '2026-11-01' AND ordered_at < '2026-11-02'`입니다. 컬럼을 함수로 감싸지 않고 값 쪽을 범위로 씁니다.

> [!question]- 인덱스 없는 컬럼으로 `UPDATE`를 하면 속도 말고 어떤 문제가 생기나요?
> REPEATABLE READ에서 InnoDB가 훑은 행 전부에 락을 걸어서, 대상이 아닌 행을 고치려는 다른 트랜잭션도 기다리게 됩니다. 길어지면 `Lock wait timeout exceeded` 오류가 납니다.
