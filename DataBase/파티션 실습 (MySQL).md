---
tags:
  - DataBase
  - MySQL
  - 파티션
  - 실습
---

# 파티션 실습 (MySQL)

> 관련 문서: [[INDEX]], [[Clustered Key ( 클러스터형 인덱스 )]], [[Primary Key]], [[OFFSET 페이징이 느린 이유와 키셋 페이징]]
> 마지막 정리: 2026-12-04

하루에 1억 건씩 쌓이는 큰 표를 날짜별로 나눠 두면 무엇이 좋아지고, 무엇이 그대로이고, 무엇을 내줘야 하는지 손으로 해 보며 익힙니다.

예제는 큰 서비스의 접속 로그 `access_log`를 가정합니다. 하루 1억 건이 쌓이고, 90일이 지난 날은 버립니다. 노트북에서는 1억 건을 만들 수 없으니 하루 100만 건으로 줄여서 해 보고, 줄 수가 100배가 되면 무엇이 달라지는지는 따로 적습니다.

이 글은 책처럼 앞에서부터 차례로 읽으면서 SQL을 직접 쳐 보도록 짰습니다. 각 장은 **해 보기 → 결과 보기 → 왜 그럴까** 순서입니다.

1. 파티션이 뭔가
2. 실습 준비
3. 파티션 없는 표 만들기
4. 첫 파티션 표: 일부러 틀려 보기
5. 파티션 들여다보기
6. 파티션 프루닝: 필요한 칸만 읽기
7. 지우기 대결: DELETE와 DROP PARTITION
8. 매일 할 일: 칸 만들기와 버리기
9. 칸 바꾸기와 락
10. 값 목록으로 나누기 (LIST)
11. 파티션 종류 정리
12. 꼭 알아야 할 제약과 함정
13. 연습 문제
14. 치우기

> [!info] 미리 알아둘 용어
> - **파티션:** 표 하나를 안에서 여러 칸으로 나눠 저장하는 것입니다. 밖에서 쓰는 사람은 그냥 표 하나로 봅니다.
> - **파티션 키:** 어느 칸에 넣을지 정하는 칼럼입니다. 이 글에서는 주로 `logged_at`(로그가 찍힌 시각)입니다.
> - **프루닝(pruning):** 조건을 보고 필요 없는 칸은 아예 안 읽는 것입니다. "가지치기"라는 뜻입니다.
> - **DDL:** 표 구조를 바꾸는 문장입니다 (`CREATE`, `ALTER`, `DROP`). 데이터를 바꾸는 `INSERT`, `DELETE`는 DML이라 부릅니다.
> - **버퍼 풀:** InnoDB가 표와 인덱스를 메모리에 올려 두는 공간입니다. 여기 없는 부분은 디스크에서 읽어 와야 해서 느립니다.
> - **MVCC:** 줄을 바꿀 때 옛날 버전을 undo에 남겨 두고, 읽는 쪽은 락 없이 자기 시점의 버전을 읽게 하는 방식입니다. 그래서 읽기와 쓰기가 서로 막지 않습니다 (9장).
> - **메타데이터 락:** 표를 쓰는 동안 표 구조를 못 바꾸게 거는 락입니다. 평범한 SELECT도 자동으로 겁니다 (9장).

---

## 1. 파티션이 뭔가

책장을 떠올리면 쉽습니다.

- **파티션이 없는 표:** 큰 책장 하나에 90일치 로그가 다 섞여 꽂혀 있습니다. 색인 카드(인덱스)가 있어서 "12월 2일치"를 찾을 수는 있습니다. 하지만 가장 오래된 날을 버리려면 한 권씩 꺼내서 버리고, 색인 카드도 한 장씩 지워야 합니다.
- **날짜별 파티션:** 책장 칸마다 하루치가 하나씩 들어 있습니다. 가장 오래된 날을 버릴 때는 **칸을 통째로 들어내면** 끝납니다.

MySQL(InnoDB)에서 파티션 하나는 디스크의 **파일 하나**(`.ibd`)입니다. 파티션이 없는 표는 파일 하나, 파티션이 90개인 표는 파일 90개입니다. 그래서 하루치 칸 하나를 지우는 것은 "줄 1억 개를 지우는 일"이 아니라 "파일 하나를 지우는 일"이 됩니다.

인덱스도 파티션마다 따로 만들어집니다. 칸마다 자기 색인 카드 묶음을 갖는 셈입니다.

> [!tip] 먼저 기억할 한 줄
> 파티션은 **"나눈 단위대로 다룰 때"** 빨라집니다. 날짜별로 나눴으면 "하루치를 통째로 지우기, 하루치만 읽기"가 빨라지고, 날짜를 가리지 않는 일은 그대로이거나 오히려 느려집니다.

### 그래서 파티션은 언제 쓰나

파티션은 빠르게 읽으려고 쓰기보다, 큰 표를 칸 단위로 관리하려고 쓰는 기능에 가깝습니다. 쓰는 이유는 셋입니다.

1. 오래된 데이터를 통째로 버리기: 가장 큰 이유입니다. "90일 지난 로그는 버린다" 같은 데이터는 날짜로 나눠 두면 매일 칸 하나를 `DROP`하면 끝납니다. 줄 수와 상관없이 거의 일정한 시간이 듭니다 (7장). DELETE로 지우면 줄 수에 비례해 느려지고, undo, redo, binlog가 쌓이고, 지운 자리는 파일 안에 빈 공간으로 남습니다.
2. 큰 표를 칸 단위로 손보기: 수십억 줄짜리 표 전체를 한 번에 다루면 몇 시간씩 걸리는 작업이 있습니다. 칸 하나만 비우기(`TRUNCATE PARTITION`), 칸 하나만 다시 정리하기(`REBUILD PARTITION`), 칸 하나를 일반 표와 맞바꿔 보관용으로 떼어 내기(`EXCHANGE PARTITION`)처럼 쪼개서 할 수 있습니다.
3. 칸 하나를 통째로 읽는 조회: "하루치 로그 전체 집계"처럼 칸 하나를 처음부터 끝까지 읽는 쿼리라면 그 칸만 훑으면 됩니다.

### 다른 칸을 안 보니 읽기도 훨씬 빨라지지 않나

생각보다 덜 빨라집니다. 프루닝은 "다른 칸을 안 본다"인데, 좋은 인덱스는 파티션이 없어도 이미 "다른 줄을 안 본다"를 해 줍니다.

6장에서 직접 확인합니다. "12월 2일 하루치 건수"를 파티션 표에서 세면 `p20261202` 칸만 읽습니다. 파티션 없는 표에서 세도 `logged_at` 인덱스에서 12월 2일 묶음만 읽습니다. 다른 날은 둘 다 안 읽습니다.

표가 수십억 줄로 커져도 이 관계는 크게 안 바뀝니다. 인덱스는 나무 모양(B-tree)이라 데이터가 100배 늘어도 찾아 내려가는 단계는 조금 늘 뿐이고, 읽는 양은 여전히 "하루치 묶음만큼"입니다.

파티션이 읽기에서 크게 이기는 경우는 둘입니다.

- 파티션 키로 시작하는 인덱스가 없을 때: 90일치 로그에서 하루치를 볼 때, `logged_at` 인덱스가 없으면 파티션 없는 표는 90일치를 전부 훑고, 날짜 파티션이면 하루치 칸만 훑습니다. 다만 이 경우는 인덱스를 만들어도 대부분 풀립니다.
- 칸의 많은 부분을 통째로 읽을 때: 하루치 로그에서 "응답 코드가 500인 것" 건수를 세는 경우입니다. 인덱스로 하루치 줄을 찾아도 줄마다 본체를 하나씩 찾아가야 합니다. 그보다 하루치 칸 하나를 처음부터 쭉 읽는 편이 빠릅니다 (6장에서 재 봅니다).

### 하루 1억 건이 쌓이면

이 규모에서는 날짜 파티션이 사실상 필수입니다. 이유가 읽기 속도보다 지우기와 넣기에 있습니다.

지우기부터 보면, 90일 보관이면 매일 1억 건을 지워야 합니다.

| | DELETE | DROP PARTITION |
|---|---|---|
| 걸리는 시간 | 줄 수에 비례. 7장에서 잰 100만 줄 시간의 100배가 어림값이고, 실제로는 binlog와 복제 지연까지 붙어서 더 무거움 | 줄 수와 상관없이 거의 일정 |
| 남는 흔적 | undo, redo, binlog가 1억 줄만큼 쌓임. 복제 서버도 1억 줄을 똑같이 지워야 함 | 거의 없음 |
| 디스크 | 지운 자리가 빈 공간으로 남아 파일이 안 줄어듦 | 파일이 사라져 바로 돌아옴 |

날짜 인덱스로는 이 문제가 안 풀립니다. 인덱스는 지울 줄을 빨리 찾아 줄 뿐이고, 1억 줄을 하나씩 지우는 일은 그대로 남습니다.

넣기도 이 규모에서는 달라질 수 있습니다. 90일치면 90억 줄이고, 인덱스가 버퍼 풀(메모리)에 다 안 들어갑니다.

- 파티션이 없으면, 줄 하나를 넣을 때마다 거대한 인덱스의 아무 곳이나 고쳐야 합니다. 예를 들어 `user_id` 인덱스는 사용자 번호 순이라, 새 줄이 인덱스 여기저기에 끼어듭니다. 그 부분이 메모리에 없으면 디스크에서 읽어 와야 해서 넣기가 점점 느려집니다.
- 날짜 파티션이면, 오늘 줄은 오늘 칸에만 들어갑니다. 오늘 칸의 인덱스는 하루치라 작아서 메모리에 들어가기 쉽습니다.

이 차이는 인덱스가 메모리를 넘는 규모에서만 나옵니다. 이 글의 실습 규모(300만 줄)에서는 안 보입니다.

읽기는 경우에 따라 다릅니다. 하루치 중 일부를 찾는 쿼리는 날짜 인덱스가 있으면 거의 같고, 하루치 전체를 훑는 집계는 파티션이 낫고, 날짜 조건이 없는 쿼리는 90개 칸을 다 뒤지니 오히려 느립니다.

정리하면, 하루 1억 건짜리 표에 파티션을 거는 이유는 "읽기가 빨라져서"보다 "안 걸면 오래된 데이터를 버릴 방법이 없어서"입니다.

### 실제로 많이 쓰나

어디서 쓰느냐에 따라 다릅니다. 몇 퍼센트가 쓰는지 같은 숫자는 없으니 쓰이는 모양으로만 적습니다.

많이 쓰는 곳은 날짜별로 쌓이는 큰 데이터입니다. 로그, 접속 이력, 결제나 주문 이력처럼 오래된 것을 날짜 단위로 버리거나 옮기는 표입니다. 이 글의 날짜 파티션이 가장 흔한 모양입니다. Hive, BigQuery 같은 분석용 저장소에서도 날짜 파티션이 거의 기본입니다. 구현은 MySQL과 다르지만 칸을 나눈다는 생각은 같습니다.

덜 쓰는 곳은 MySQL로 돌리는 일반 서비스 표(회원, 주문, 상품)입니다. 이런 표는 아무 키로나 찾고 오래 두니, 통째로 버리기라는 가장 큰 이득이 없습니다. 반면 12장의 대가(기본키 바꾸기, 외래키 못 씀, 파티션 키 없는 쿼리는 모든 칸 보기)는 그대로 치릅니다. 그래서 이런 표가 커지면 인덱스와 쿼리부터 손보고, 오래된 데이터는 보관용 표로 옮기고, 그래도 안 되면 서버를 여러 대로 나누는 샤딩으로 갑니다.

하루 1억 건짜리 로그성 데이터는 아예 MySQL에 두지 않고 Elasticsearch, ClickHouse, BigQuery 같은 로그나 분석 전용 저장소로 보내는 경우도 많습니다. 이 비율도 회사마다 다릅니다.

정리하면 파티션이 잘 맞는 데이터는 생김새가 정해져 있습니다.

- 계속 쌓이고
- 일정 단위(날짜)로 통째로 버리고
- 조회도 대부분 그 단위 안에서 하는 데이터

---

## 2. 실습 준비

실습은 노트북 도커의 `brunosong-mysql`(MySQL 8.0)에서 하고, 연습용 데이터베이스 `partition_lab`을 따로 만듭니다. 같은 MySQL에 있는 다른 데이터베이스는 건드리지 않습니다.

`brunosong` 계정에는 데이터베이스를 만들 권한이 없으니 root로 들어갑니다.

```bash
docker exec -it brunosong-mysql mysql -uroot -p
```

```sql
CREATE DATABASE partition_lab;
USE partition_lab;
```

> [!note] 시간 재는 법
> mysql 클라이언트는 문장마다 끝에 `(6.64 sec)`처럼 걸린 시간을 찍어 줍니다. 결과 표의 빈칸에 직접 잰 값을 적어 보세요.

> [!note] 규모 줄이기
> 가정은 하루 1억 건, 90일 보관입니다. 실습은 하루 100만 건, 사흘치(300만 줄)로 줄입니다. 줄 수에 비례하는 일(DELETE, 넣기)은 실습 값에 100을 곱하면 하루치 어림이 나옵니다. 메모리를 넘어서야 생기는 차이(1장 "하루 1억 건이 쌓이면"의 넣기)는 이 규모에서는 안 보입니다.

### 숫자 표 만들기

데이터 100만 줄을 만들려고 0~9가 든 작은 표를 하나 만듭니다. 이 표를 여섯 번 곱하면(CROSS JOIN) 10 × 10 × 10 × 10 × 10 × 10 = 100만 줄이 나옵니다.

```sql
CREATE TABLE digits (d INT PRIMARY KEY);
INSERT INTO digits VALUES (0),(1),(2),(3),(4),(5),(6),(7),(8),(9);
```

---

## 3. 파티션 없는 표 만들기

비교할 기준이 있어야 차이가 보입니다. 먼저 **파티션 없는 표**를 만듭니다. 로그 표에서 흔히 거는 인덱스 두 개(시각, 사용자+시각)도 같이 겁니다.

### 해 보기

```sql
CREATE TABLE access_log_plain (
    id        BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    user_id   BIGINT       NOT NULL,
    url       VARCHAR(200) NOT NULL,
    status    SMALLINT     NOT NULL,
    logged_at DATETIME     NOT NULL
);
CREATE INDEX idx_plain_time ON access_log_plain (logged_at);
CREATE INDEX idx_plain_user ON access_log_plain (user_id, logged_at);
```

12월 1일부터 3일까지 하루 100만 줄씩, 300만 줄을 넣습니다. 실제 로그처럼 시각 순서대로 넣으려고 `ORDER BY`를 붙였습니다. 몇 분 걸릴 수 있습니다.

```sql
INSERT INTO access_log_plain (user_id, url, status, logged_at)
SELECT t.n % 100000                                   AS user_id,
       CONCAT('/item/', t.n % 5000)                   AS url,
       IF(t.n % 100 = 0, 500, 200)                    AS status,
       TIMESTAMP('2026-12-01') + INTERVAL r.d DAY
                               + INTERVAL (t.n % 86400) SECOND AS logged_at
FROM (SELECT a.d + b.d*10 + c.d*100 + e.d*1000 + f.d*10000 + g.d*100000 AS n
      FROM digits a, digits b, digits c, digits e, digits f, digits g) t,
     (SELECT d FROM digits WHERE d BETWEEN 0 AND 2) r
ORDER BY logged_at;

SELECT DATE(logged_at), COUNT(*) FROM access_log_plain GROUP BY DATE(logged_at);
```

### 결과 보기

```
| DATE(logged_at) | COUNT(*) |
| 2026-12-01      |  1000000 |
| 2026-12-02      |  1000000 |
| 2026-12-03      |  1000000 |
```

> [!question]- 쿼리가 어떻게 하루 100만 줄을 만드나요?
> `digits a, digits b, ...`는 콤마로 이은 CROSS JOIN입니다. 줄 수가 곱해져서 10⁶ = 100만 줄이 됩니다. `a.d + b.d*10 + ...`는 각 자리 숫자를 합쳐 0~999,999의 번호 `n`을 만듭니다. 마지막에 `r`(0~2)을 또 곱해서 사흘치가 됩니다. 시각은 `n`을 86,400(하루의 초)으로 나눈 나머지만큼 그날 0시에서 더해서, 하루 안에 고르게 퍼집니다. `status`는 100줄에 한 줄꼴로 500입니다.

---

## 4. 첫 파티션 표: 일부러 틀려 보기

이제 같은 표를 날짜별 파티션으로 만듭니다. **일부러 틀리게** 먼저 만들어 봅니다.

### 해 보기

```sql
CREATE TABLE bad_part (
    id        BIGINT   NOT NULL AUTO_INCREMENT PRIMARY KEY,
    logged_at DATETIME NOT NULL
)
PARTITION BY RANGE COLUMNS (logged_at) (
    PARTITION p20261201 VALUES LESS THAN ('2026-12-02')
);
```

### 결과 보기

```
ERROR 1503 (HY000): A PRIMARY KEY must include all columns in the table's partitioning function (prefixed columns are not considered).
```

### 왜 그럴까

MySQL에는 **"기본키(와 모든 UNIQUE 키)에 파티션 키가 들어 있어야 한다"**는 규칙이 있습니다.

인덱스가 파티션마다 따로라서 그렇습니다. `id`만 기본키이면, 새 줄을 넣을 때 "이 `id`가 다른 칸에 이미 있나?"를 보려고 **모든 칸의 색인**을 뒤져야 합니다. 기본키에 `logged_at`이 들어 있으면 "같은 키는 늘 같은 칸에 있다"가 보장되어 그 칸만 보면 됩니다. MySQL은 앞의 방식을 아예 허락하지 않습니다.

말로만 보면 잘 안 잡히니 칸 두 개로 따라가 봅니다. 기본키가 `id` 하나뿐이라고 치고(실제로는 허락되지 않는 표입니다), 아래 두 줄을 차례로 넣는다고 해 보겠습니다.

| 순서 | 넣는 줄 | 들어갈 칸 | MySQL이 중복을 보려면 |
|---|---|---|---|
| 1 | `id=5, logged_at='2026-12-01 10:00'` | `p20261201` | 처음이라 문제 없음 |
| 2 | `id=5, logged_at='2026-12-02 10:00'` | `p20261202` | `p20261202` 색인만 보면 5가 없음. 그런데 `p20261201`에 5가 있음 |

2번 줄은 `p20261202`로 가는데, 겹치는 5는 `p20261201`에 있습니다. 칸마다 색인이 따로라서 `p20261202` 색인만 보면 겹친 걸 모릅니다. 막으려면 줄 하나 넣을 때마다 모든 칸의 색인을 다 뒤져야 하고, 칸이 90개면 90번 뒤져야 합니다. 하루 1억 번 넣는 표에서는 감당이 안 됩니다.

기본키를 `(id, logged_at)`로 하면 이야기가 달라집니다. 2번 줄의 키는 `(5, '2026-12-02 10:00')`이고, 이 키는 시각이 12월 2일이니 `p20261202`에만 있을 수 있습니다. 그래서 `p20261202` 색인만 보면 겹치는지 확실히 알 수 있습니다.

### 직접 확인하기: 같은 id가 두 칸에 들어간다

작은 표로 바로 확인해 봅니다.

```sql
CREATE TABLE pk_demo (
    id        BIGINT   NOT NULL,
    logged_at DATETIME NOT NULL,
    PRIMARY KEY (id, logged_at)
)
PARTITION BY RANGE COLUMNS (logged_at) (
    PARTITION p20261201 VALUES LESS THAN ('2026-12-02'),
    PARTITION p20261202 VALUES LESS THAN ('2026-12-03')
);

INSERT INTO pk_demo VALUES (5, '2026-12-01 10:00:00');   -- 들어감
INSERT INTO pk_demo VALUES (5, '2026-12-02 10:00:00');   -- 들어감 (id는 같지만 키는 처음)
INSERT INTO pk_demo VALUES (5, '2026-12-01 10:00:00');   -- 에러
```

```
ERROR 1062 (23000): Duplicate entry '5-2026-12-01 10:00:00' for key 'pk_demo.PRIMARY'
```

`id=5`가 두 줄 생겼습니다. 기본키가 `(id, logged_at)`이니 MySQL이 지켜 주는 것은 "`id`와 `logged_at` 짝이 겹치지 않는다"까지입니다. `id`만 놓고 보면 겹칠 수 있습니다. 실제로는 `AUTO_INCREMENT`가 번호를 늘 새로 주니 겹칠 일이 거의 없습니다. 다만 DB가 막아 주지는 않습니다. 12장 1번이 이 이야기입니다.

```sql
DROP TABLE pk_demo;
```

### 바르게 다시

기본키를 `(id, logged_at)`로 바꾸고, 사흘치 칸과 미래용 칸을 만듭니다.

```sql
CREATE TABLE access_log (
    id        BIGINT       NOT NULL AUTO_INCREMENT,
    user_id   BIGINT       NOT NULL,
    url       VARCHAR(200) NOT NULL,
    status    SMALLINT     NOT NULL,
    logged_at DATETIME     NOT NULL,
    PRIMARY KEY (id, logged_at)
)
PARTITION BY RANGE COLUMNS (logged_at) (
    PARTITION p20261201 VALUES LESS THAN ('2026-12-02'),
    PARTITION p20261202 VALUES LESS THAN ('2026-12-03'),
    PARTITION p20261203 VALUES LESS THAN ('2026-12-04'),
    PARTITION p_future  VALUES LESS THAN (MAXVALUE)
);
CREATE INDEX idx_time ON access_log (logged_at);
CREATE INDEX idx_user ON access_log (user_id, logged_at);

INSERT INTO access_log (user_id, url, status, logged_at)
SELECT user_id, url, status, logged_at FROM access_log_plain ORDER BY id;
```

- `PARTITION BY RANGE COLUMNS (logged_at)`: `logged_at` 값을 보고 칸을 고릅니다. 값의 구간(RANGE)으로 나누고, 칼럼 값을 그대로 쓰기(COLUMNS) 때문에 날짜를 그대로 적을 수 있습니다.
- `PARTITION p20261201 VALUES LESS THAN ('2026-12-02')`: 12월 2일 0시 **전까지**인 줄은 `p20261201` 칸으로 갑니다.
- `p_future ... MAXVALUE`: 아직 칸을 안 만든 미래 날짜를 받아 줍니다.

### `PARTITION p20261201 VALUES LESS THAN ('2026-12-02')` 뜯어 보기

| 조각 | 뜻 |
|---|---|
| `PARTITION` | 칸 하나를 만듭니다 |
| `p20261201` | 그 칸의 이름입니다. 제가 붙인 이름이라 아무 이름이나 됩니다. 날짜를 넣어 두면 사람이 보기 편할 뿐입니다 |
| `VALUES LESS THAN ('2026-12-02')` | 이 칸이 받을 값의 끝입니다. `'2026-12-02 00:00:00'`보다 작은 값을 받습니다 |

어느 칼럼의 값을 보는지는 바로 위 줄 `PARTITION BY RANGE COLUMNS (logged_at)`가 정합니다. 둘을 합쳐 읽으면 "`logged_at`을 보고, 12월 2일 0시 전이면 `p20261201` 칸으로"가 됩니다.

칸은 위에서부터 차례로 봅니다. 첫 칸부터 `LESS THAN` 조건에 맞는지 물어서 처음 맞는 칸에 넣습니다.

| 넣는 줄의 `logged_at` | `< 12-02`? (p20261201) | `< 12-03`? (p20261202) | `< 12-04`? (p20261203) | `< MAXVALUE`? (p_future) | 들어가는 칸 |
|---|---|---|---|---|---|
| `12-01 10:00` | 예 | | | | `p20261201` |
| `12-03 23:59` | 아니오 | 아니오 | 예 | | `p20261203` |
| `12-25 00:00` | 아니오 | 아니오 | 아니오 | 예 | `p_future` |
| `11-30 09:00` | 예 | | | | `p20261201` |

마지막 줄을 눈여겨봅니다. 칸 이름은 `p20261201`이지만 실제로 받는 범위는 "12월 2일 전 전부"입니다. 그래서 11월 30일 줄도 첫 칸으로 들어갑니다. MySQL은 칸 이름을 보지 않고 `LESS THAN` 값만 봅니다.

쿼리를 칠 때는 칸 이름을 쓰지 않습니다. 평소처럼 `WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03'`이라고만 쓰면 MySQL이 이 정의를 보고 `p20261202`만 엽니다 (6장 프루닝). 칸 이름을 직접 쓰는 곳은 `DROP PARTITION`, `TRUNCATE PARTITION`처럼 칸을 다룰 때뿐입니다.

### 넣는 시간 재 보기

| 일 | 내 결과 (300만 줄) |
|---|---|
| 파티션 없는 표에 넣기 (3장) | |
| 파티션 표에 복사 (바로 위) | |

이 규모에서는 큰 차이가 안 날 것으로 봅니다. 인덱스가 다 메모리에 들어가기 때문입니다. 인덱스가 메모리를 넘는 규모에서 생기는 차이는 1장 "하루 1억 건이 쌓이면"에서 다뤘습니다.

### MAXVALUE 칸이 없으면

`p_future` 없이 만든 표에 미래 날짜를 넣어 봅니다.

```sql
CREATE TABLE no_future (
    id        BIGINT   NOT NULL AUTO_INCREMENT,
    logged_at DATETIME NOT NULL,
    PRIMARY KEY (id, logged_at)
)
PARTITION BY RANGE COLUMNS (logged_at) (
    PARTITION p20261201 VALUES LESS THAN ('2026-12-02')
);

INSERT INTO no_future (logged_at) VALUES ('2026-12-25 00:00:00');
```

```
ERROR 1526 (HY000): Table has no partition for value from column_list
```

받을 칸이 없으면 넣기가 실패합니다. 로그 표라면 그 순간부터 로그가 안 쌓입니다. 칸을 미리 만들어 두는 일이 왜 중요한지는 8장에서 다룹니다.

```sql
DROP TABLE no_future;
```

---

## 5. 파티션 들여다보기

파티션은 `information_schema.PARTITIONS`에서 봅니다.

```sql
SELECT PARTITION_NAME, TABLE_ROWS, PARTITION_METHOD, PARTITION_EXPRESSION, PARTITION_DESCRIPTION
FROM information_schema.PARTITIONS
WHERE TABLE_SCHEMA = 'partition_lab' AND TABLE_NAME = 'access_log';
```

```
| PARTITION_NAME | TABLE_ROWS | PARTITION_METHOD | PARTITION_EXPRESSION | PARTITION_DESCRIPTION |
| p20261201      | (100만 안팎) | RANGE COLUMNS    | `logged_at`          | '2026-12-02'          |
| p20261202      | (100만 안팎) | RANGE COLUMNS    | `logged_at`          | '2026-12-03'          |
| p20261203      | (100만 안팎) | RANGE COLUMNS    | `logged_at`          | '2026-12-04'          |
| p_future       |          0 | RANGE COLUMNS    | `logged_at`          | MAXVALUE              |
```

> [!warning] TABLE_ROWS는 어림값입니다
> 통계에서 가져온 값이라 정확하지 않습니다. 칸을 비운 뒤에 엉뚱한 칸 값이 바뀌어 보이기도 합니다. 정확히 보려면 `ANALYZE TABLE access_log;`를 한 뒤 다시 보거나, `COUNT(*)`로 셉니다.

### 칸 하나만 열어 보기

`FROM 표 PARTITION (칸이름)`이라고 쓰면 그 칸 안만 읽습니다. 줄이 정말 날짜대로 나뉘어 들어갔는지 눈으로 볼 수 있습니다.

```sql
SELECT DATE(logged_at), COUNT(*) FROM access_log PARTITION (p20261202) GROUP BY DATE(logged_at);
```

```
| DATE(logged_at) | COUNT(*) |
| 2026-12-02      |  1000000 |
```

`p20261202` 칸에는 12월 2일치만 100만 줄 있습니다. 다른 날은 한 줄도 섞여 있지 않습니다. 1장의 "칸마다 하루치가 하나씩"이 이 모습입니다.

칸 여러 개를 쉼표로 같이 지정할 수도 있습니다.

```sql
SELECT DATE(logged_at), COUNT(*) FROM access_log PARTITION (p20261202, p20261203) GROUP BY DATE(logged_at);
-- 12-02 100만, 12-03 100만
```

`WHERE`를 같이 쓰면 두 조건이 다 걸립니다. 지정한 칸 안에서 다시 `WHERE`로 거릅니다.

```sql
SELECT COUNT(*) FROM access_log PARTITION (p20261202) WHERE logged_at < '2026-12-02';
-- 0  (p20261202 칸에는 12월 2일 전 줄이 없음)
```

`SELECT`뿐 아니라 `DELETE`, `UPDATE`, `INSERT`에도 칸을 지정할 수 있습니다. `INSERT`에 칸을 지정했는데 값이 그 칸에 맞지 않으면 에러가 납니다.

```sql
INSERT INTO access_log PARTITION (p20261202) (user_id, url, status, logged_at)
VALUES (1, '/x', 200, '2026-12-03 10:00:00');
```

```
ERROR 1748 (HY000): Found a row not matching the given partition set
```

12월 3일 줄은 `p20261203`으로 가야 하는 값이라 "`p20261202`에만 넣어라"와 맞지 않습니다. 칸 지정은 "이 칸만 봐라"라는 제한일 뿐, 값이 들어갈 칸을 바꿔 주지는 않습니다. 값이 어느 칸에 갈지는 늘 `VALUES LESS THAN` 정의가 정합니다.

이 문법은 확인용으로만 쓰고, 서비스 쿼리에서는 쓰지 않습니다. 날짜 조건만 써도 프루닝(6장)으로 그 칸만 읽으니 속도 차이가 없습니다. 게다가 칸 이름이 쿼리에 박히면 칸이 바뀔 때마다 코드를 고쳐야 합니다. 날짜 칸은 매일 바뀝니다.

### 디스크의 파일 보기

파티션 하나가 파일 하나라는 것도 확인해 봅니다 (root 권한이 필요합니다).

```sql
SELECT NAME, FILE_SIZE
FROM information_schema.INNODB_TABLESPACES
WHERE NAME LIKE 'partition_lab/%';
```

`access_log_plain`은 하나, `access_log`는 `access_log#p#p20261201`처럼 칸마다 하나씩 보입니다. 7장에서 칸을 지운 뒤 다시 보면 그 줄이 사라져 있습니다.

---

## 6. 파티션 프루닝: 필요한 칸만 읽기

`EXPLAIN` 결과의 **`partitions` 칸**이 "이 쿼리가 어느 칸을 읽는지"를 보여 줍니다.

### 해 보기

```sql
-- ① 하루를 집음
EXPLAIN SELECT COUNT(*) FROM access_log
WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03';
-- ② 날짜 조건 없음
EXPLAIN SELECT COUNT(*) FROM access_log;
-- ③ 날짜 없이 사용자로만 찾음
EXPLAIN SELECT * FROM access_log WHERE user_id = 123;
-- ④ 이틀
EXPLAIN SELECT COUNT(*) FROM access_log
WHERE logged_at >= '2026-12-01' AND logged_at < '2026-12-03';
-- ⑤ 날짜 칼럼을 함수로 감쌈
EXPLAIN SELECT COUNT(*) FROM access_log WHERE DATE(logged_at) = '2026-12-02';
```

### 결과 보기

| 쿼리 | partitions | 내 결과 (type) |
|---|---|---|
| ① 하루 | `p20261202` | |
| ② 조건 없음 | `p20261201,p20261202,p20261203,p_future` | |
| ③ `user_id = 123`만 | `p20261201,p20261202,p20261203,p_future` | |
| ④ 이틀 | `p20261201,p20261202` | |
| ⑤ `DATE(logged_at) = ...` | `p20261201,p20261202,p20261203,p_future` | |

### 표 읽는 법

`EXPLAIN` 결과에서 이 장에서 볼 칸은 둘입니다.

- `partitions`: 어느 칸을 여는지입니다. 여기 적힌 칸만 읽고, 안 적힌 칸은 열지도 않습니다.
- `type`: 연 칸 안에서 줄을 어떻게 찾는지입니다.
  - `ref`: 인덱스에서 그 값이 있는 곳으로 바로 가서 그 줄들만 읽습니다. 사전에서 "ㅂ" 쪽을 바로 펴는 것과 같습니다.
  - `range`: 인덱스에서 구간의 시작으로 바로 가서 구간 끝까지 읽습니다.
  - `index`: 인덱스를 처음부터 끝까지 다 훑습니다. 표 본체보다는 작지만 결국 전부 읽습니다.
  - `ALL`: 표 본체를 처음부터 끝까지 다 훑습니다. 가장 무겁습니다.

### 왜 그럴까

- ①과 ④는 조건에 파티션 키(`logged_at`)가 그대로 있어서, MySQL이 필요 없는 칸을 쳐냅니다. 이게 **프루닝**입니다.
- ②와 ③은 파티션 키 조건이 없어서 모든 칸을 다 봅니다.
- ③은 `idx_user` 인덱스가 있어서 칸마다는 빨리 찾습니다(`ref`). 하지만 인덱스가 칸마다 따로라서 칸 수만큼 따로 찾아야 합니다. 여기서는 4번이지만 90일치면 90번입니다. 파티션 없는 표라면 인덱스 하나에서 한 번 찾으면 끝납니다.
- ⑤는 실수하기 쉬운 함정입니다. 뜻은 ①과 같은데, `logged_at`을 `DATE()`로 감싸면 MySQL은 칸의 `LESS THAN` 값과 견줄 수 없어서 프루닝을 못 합니다. `idx_time` 인덱스도 못 씁니다. 날짜 조건은 늘 ①처럼 칼럼을 그대로 두고 범위로 씁니다.

①의 범위를 `< '2026-12-03'`으로 쓴 것도 눈여겨봅니다. `<= '2026-12-02 23:59:59'`로 쓰면 소수점 초가 있는 칼럼에서 틈이 생길 수 있어서, "다음 날 0시 미만"으로 쓰는 편이 안전합니다.

### 파티션 없는 표와 나란히 놓기

그런데 ①을 **파티션 없는 표**에서 해 봐도 빠릅니다.

```sql
EXPLAIN SELECT COUNT(*) FROM access_log_plain
WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03';
```

| | 여는 곳 | 실제로 읽는 것 |
|---|---|---|
| 파티션 표 ① | `p20261202` 칸 하나 | 12월 2일치 100만 줄 |
| 파티션 없는 표 | 표 전체 (300만 줄) | `idx_plain_time` 인덱스의 12월 2일 구간 100만 줄 |

둘 다 읽는 양은 하루치 100만 줄로 같습니다. `logged_at` 인덱스는 시각 순으로 줄을 세워 두었으니 12월 2일 줄들이 이미 한곳에 모여 있습니다. 파티션이 없어도 MySQL은 그 구간의 시작으로 바로 가서 끝까지만 읽습니다.

1장의 책장으로 말하면, 색인 카드가 날짜 순으로 꽂혀 있어서 "12월 2일 카드 묶음"만 집어 들 수 있는 상황입니다. 책장을 칸으로 나눠도 읽는 카드 수는 같습니다. **인덱스 맨 앞 칼럼이 파티션 키와 같으면, 읽기에서 파티션이 더해 주는 것은 거의 없습니다.**

### 파티션이 읽기에서 이기는 경우 재 보기

이번에는 하루치 중 "응답 코드 500" 건수를 셉니다. `status`에는 인덱스가 없습니다.

```sql
-- 파티션 없는 표
EXPLAIN SELECT COUNT(*) FROM access_log_plain
WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03' AND status = 500;
SELECT COUNT(*) FROM access_log_plain
WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03' AND status = 500;

-- 파티션 표
EXPLAIN SELECT COUNT(*) FROM access_log
WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03' AND status = 500;
SELECT COUNT(*) FROM access_log
WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03' AND status = 500;
```

| | 내 결과 (EXPLAIN type) | 내 결과 (시간) |
|---|---|---|
| 파티션 없는 표 | | |
| 파티션 표 | | |

파티션 없는 표는 둘 중 하나를 고릅니다.

- `type`이 `range`면: 인덱스로 하루치 100만 줄을 찾고, 줄마다 본체로 가서 `status`를 확인합니다. 100만 번 찾아가는 셈입니다.
- `type`이 `ALL`이면: 그게 더 비싸다고 보고 표 전체 300만 줄을 훑습니다.

파티션 표는 `p20261202` 칸 하나 100만 줄만 처음부터 쭉 훑으면 됩니다. 90일치 규모라면 파티션 없는 표의 `ALL`은 90일치를 다 훑는 것이라 차이가 훨씬 커집니다. 1장에서 말한 "칸의 많은 부분을 통째로 읽을 때"가 이 경우입니다.

---

## 7. 지우기 대결: DELETE와 DROP PARTITION

파티션이 가장 큰 힘을 내는 곳입니다. 가장 오래된 12월 1일치를 지웁니다.

### 해 보기

```sql
-- 파티션 없는 표: 하루치를 줄 단위로 지움
DELETE FROM access_log_plain WHERE logged_at < '2026-12-02';

-- 파티션 표: 하루치 칸을 통째로 지움
ALTER TABLE access_log DROP PARTITION p20261201;
```

### 결과 보기

| 지운 양 | DELETE | DROP PARTITION |
|---|---|---|
| 100만 줄 (내 결과) | | |
| 1억 줄 (어림: DELETE는 위 값 × 100) | | 위 값과 거의 같음 |

### 왜 그럴까

- **DELETE**는 줄마다 이렇게 합니다. 지운다고 표시하고, 기본키와 보조 인덱스(여기서는 둘)에서 하나씩 빼고, 되돌리기용 기록(undo)과 복구용 기록(redo)을 남깁니다. binlog를 켜 둔 DB면 지운 줄이 binlog에도 다 적힙니다. 그래서 **지울 줄 수에 비례해서** 늘어납니다.
- **DROP PARTITION**은 "이 칸이 있었다"는 표 정보를 고치고 파일 하나를 지웁니다. 줄 수와 상관없이 **거의 일정한 시간**이 듭니다. 대신 표 정보를 고치는 고정 비용이 있어서, 지울 줄이 아주 적으면 DELETE가 더 빠를 수도 있습니다.

하루 1억 줄이면 DELETE 쪽 문제가 시간만이 아닙니다.

- binlog가 1억 줄만큼 늘고, 복제 서버도 같은 1억 줄을 똑같이 지워야 해서 복제가 밀립니다.
- 한 문장으로 지우면 트랜잭션 하나가 몹시 커집니다. 그래서 DELETE로 지운다면 `LIMIT`을 붙여 잘게 나눠 지우는데, 그러면 하루 종일 지우기만 돌아야 할 수도 있습니다.
- 지운 자리는 파일 안에 빈 공간으로 남아 디스크가 안 돌아옵니다.

> [!important] 이 장의 결론
> 파티션은 **크게, 통째로 지울 때** 값을 합니다. 지우는 양이 적거나 일부만 지운다면 이득이 없습니다. 하루 1억 줄을 날마다 버리는 표라면 DROP PARTITION 말고는 현실적인 방법이 거의 없습니다.

### 확인하기

```sql
SELECT DATE(logged_at), COUNT(*) FROM access_log GROUP BY DATE(logged_at);   -- 12-01이 없어야 함
```

5장의 `INNODB_TABLESPACES`도 다시 보면 `#p#p20261201` 파일이 없어져 있습니다.

---

## 8. 매일 할 일: 칸 만들기와 버리기

날짜 파티션 표는 그냥 두면 안 됩니다. 매일 두 가지를 해야 합니다.

- 내일 칸 만들기 (안 만들면 내일 줄이 `p_future`에 쌓이거나, `p_future`가 없으면 넣기가 실패함)
- 보관 기간이 지난 칸 버리기 (90일 보관이면 91일째 칸을 DROP)

### 방법 A: MAXVALUE 칸을 쪼개서 내일 칸 만들기

지금 표에는 `p_future`가 있습니다. 이럴 때는 `p_future`를 쪼개서 내일 칸을 만듭니다.

```sql
ALTER TABLE access_log REORGANIZE PARTITION p_future INTO (
    PARTITION p20261204 VALUES LESS THAN ('2026-12-05'),
    PARTITION p_future  VALUES LESS THAN (MAXVALUE)
);
```

`REORGANIZE`는 `p_future` 칸을 헐고 그 안의 줄을 새 칸들에 다시 나눠 담습니다. `p_future`가 비어 있으면 금방 끝납니다. 하지만 매일 도는 작업이 며칠 빠져서 `p_future`에 며칠치(수억 줄)가 쌓였다면, 그 줄을 전부 다시 담아야 해서 오래 걸리고 그동안 표가 무거워집니다. 그래서 `p_future`는 늘 비어 있게 유지합니다.

`MAXVALUE` 칸이 있는 표에는 `ADD PARTITION`을 못 씁니다. 해 보면 에러가 납니다.

```sql
ALTER TABLE access_log ADD PARTITION (PARTITION p20261205 VALUES LESS THAN ('2026-12-06'));
-- 에러: 칸의 LESS THAN 값은 위에서부터 늘 커져야 하는데, MAXVALUE 뒤에 붙일 수는 없음
```

나오는 에러 번호와 문장을 직접 적어 두세요. MAXVALUE 칸이 있으면 새 칸은 늘 `REORGANIZE`로 만듭니다.

### 방법 B: MAXVALUE 칸 없이 며칠 앞까지 미리 만들어 두기

`p_future` 없이, 오늘부터 며칠 뒤(예: 7일 뒤)까지 칸을 미리 만들어 두고 매일 하나씩 끝에 더하는 방식도 많이 씁니다. 이때는 `ADD PARTITION`을 씁니다. 끝에 칸을 더하는 것이라 기존 줄을 옮기지 않아 가볍습니다.

```sql
-- MAXVALUE 칸이 없는 표라면
ALTER TABLE 표이름 ADD PARTITION (PARTITION p20261211 VALUES LESS THAN ('2026-12-12'));
```

| | 방법 A: `p_future` + REORGANIZE | 방법 B: 미리 만들기 + ADD |
|---|---|---|
| 매일 작업이 빠지면 | 넣기는 안 멈춤. 대신 줄이 `p_future`에 쌓이고, 나중에 쪼갤 때 무거움 | 미리 만든 날수 안에서는 괜찮음. 그 뒤로도 빠지면 넣기가 `ERROR 1526`으로 실패 |
| 칸 만드는 작업 | `p_future`가 비어 있으면 가벼움 | 늘 가벼움 |
| 지켜볼 것 | `p_future`에 줄이 들어오는지 | 남은 미래 칸이 며칠치인지 |

어느 쪽이든 "매일 작업이 제대로 돌았는지"를 따로 지켜봐야 합니다. 이 작업은 MySQL 이벤트 스케줄러나 바깥 배치(cron 같은 것)로 돌립니다.

### 오래된 칸 버리기

7장에서 한 것과 같습니다. 90일 보관이면 매일 91일째 칸을 지웁니다.

```sql
ALTER TABLE access_log DROP PARTITION p20261201;   -- 7장에서 이미 지웠으면 생략
```

### 칸은 두고 안만 비우기

하루치를 잘못 쌓아서 그날만 다시 넣어야 할 때가 있습니다. 이럴 때는 칸은 두고 안만 비웁니다.

```sql
ALTER TABLE access_log TRUNCATE PARTITION p20261203;
SELECT DATE(logged_at), COUNT(*) FROM access_log GROUP BY DATE(logged_at);   -- 12-02만 남음
```

`DROP PARTITION`은 칸까지 없애고, `TRUNCATE PARTITION`은 **칸은 두고 안만 비웁니다**. 속도는 둘 다 DROP 쪽입니다. 비운 칸에는 12월 3일치를 다시 넣을 수 있습니다.

### 지금 칸 모습

여기까지 따라 했다면 칸은 이렇습니다.

| 칸 | 범위 | 안에 든 줄 |
|---|---|---|
| ~~p20261201~~ | 지워짐 (7장) | |
| p20261202 | 12-02 | 100만 줄 |
| p20261203 | 12-03 | 비어 있음 (TRUNCATE) |
| p20261204 | 12-04 (새로 생김) | 비어 있음 |
| p_future | 12-05부터 | 비어 있음 |

---

## 9. 칸 바꾸기와 락

8장의 칸 작업은 전부 `ALTER TABLE`, 즉 DDL입니다. 매일 밤 도는 작업이 DDL을 날린다는 뜻이고, 여기서 락 문제가 생깁니다.

> [!warning] 매일 밤 DDL을 날린다는 것
> `ALTER TABLE`은 그 표에 **메타데이터 락**을 겁니다. 그 표를 읽는 긴 쿼리(예: 몇 분 도는 통계 쿼리)가 돌고 있으면 `ALTER`는 그게 끝날 때까지 기다립니다. 그동안 뒤에 온 다른 쿼리들도 `ALTER` 뒤에 줄을 서서 같이 멈춥니다. 로그 표라면 로그 넣기까지 멈춥니다.

### 직접 해 보기: ALTER가 기다리고, 뒤의 쿼리도 같이 멈춘다

위 경고가 글로만 보면 감이 안 옵니다. 터미널(mysql 창) 세 개를 띄워서 직접 막혀 봅니다. 세 창 모두 `USE partition_lab;`부터 합니다.

긴 통계 쿼리 대신, 트랜잭션을 열어 둔 채로 놔두는 것으로 흉내 냅니다. 트랜잭션 안에서 한 번이라도 읽은 표는 `COMMIT`할 때까지 메타데이터 락을 쥐고 있습니다.

| 순서 | 창 | 칠 것 | 일어나는 일 |
|---|---|---|---|
| 1 | A | `BEGIN;` 다음 `SELECT COUNT(*) FROM access_log WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03';` | 바로 끝남. 하지만 트랜잭션이 열려 있어 락은 계속 쥐고 있음 |
| 2 | B | `ALTER TABLE access_log REORGANIZE PARTITION p_future INTO (PARTITION p20261205 VALUES LESS THAN ('2026-12-06'), PARTITION p_future VALUES LESS THAN (MAXVALUE));` | 안 끝나고 멈춤 (A가 락을 놓기를 기다림) |
| 3 | C | 1번과 같은 SELECT | 1번과 똑같은 쿼리인데 **이것도 멈춤** |
| 4 | A | `SHOW PROCESSLIST;` | B와 C의 `State`가 `Waiting for table metadata lock` |
| 5 | A | `COMMIT;` | B의 ALTER가 끝나고, 이어서 C의 SELECT도 끝남 |

3번이 핵심입니다. C는 그냥 읽기만 하는데도 멈춥니다. 표를 바꾸려는 B가 먼저 줄을 섰기 때문에, 뒤에 온 C는 B 차례가 끝날 때까지 기다립니다.

운영에서는 A 자리에 몇 분 도는 통계 쿼리가 있고, C 자리에 초당 수천 건의 로그 넣기와 조회가 들어옵니다. ALTER 하나 때문에 그 표를 쓰는 쿼리가 전부 멈춰 서는 것입니다.

> [!tip] 기다리는 시간에 상한 두기
> 메타데이터 락을 기다리는 시간은 `lock_wait_timeout`으로 정하고, 기본값은 1년(31,536,000초)입니다. DDL을 날리기 전에 `SET SESSION lock_wait_timeout = 5;`처럼 짧게 두면, 5초 안에 락을 못 얻을 때 ALTER가 에러로 포기하고 뒤의 쿼리들도 풀려납니다. 포기한 작업은 잠시 뒤 다시 시도합니다. 칸 작업을 긴 쿼리가 적은 시간대에 돌리는 것도 같은 이유입니다.

### 평범한 SELECT도 락을 거나

"공유 락"이라는 이름이 두 군데 쓰여서 헷갈리기 쉽습니다. 거는 대상이 다릅니다.

| | 줄 공유 락 | 메타데이터 공유 락 |
|---|---|---|
| 거는 대상 | 줄 하나하나 | 표 하나 통째로 (구조) |
| 언제 걸리나 | `SELECT ... FOR SHARE`처럼 직접 달라고 할 때만 | 표를 건드리는 모든 문장이 자동으로. 평범한 SELECT도 |
| 막는 상대 | 그 줄을 UPDATE, DELETE하려는 쪽 | 표 구조를 바꾸려는 DDL |

평범한 SELECT는 줄에는 락을 걸지 않습니다. 아래 MVCC로 스냅샷을 읽기 때문입니다. 줄에 락을 걸려면 `FOR SHARE`나 `FOR UPDATE`를 붙여야 합니다.

메타데이터 락은 그냥 SELECT만 해도 MySQL이 알아서 겁니다. "내가 이 표를 쓰는 동안 표 모양은 그대로 둬라"라는 기본 장치입니다. 쓰는 쪽은 다 같이 공유로 잡으니 서로 막지 않고, 모양을 바꾸는 DDL만 혼자 써야 해서 기다립니다.

위 실습의 1번 뒤에 다른 창에서 직접 볼 수 있습니다.

```sql
SELECT OBJECT_NAME, LOCK_TYPE, LOCK_DURATION, LOCK_STATUS
FROM performance_schema.metadata_locks
WHERE OBJECT_SCHEMA = 'partition_lab';
```

```
| OBJECT_NAME | LOCK_TYPE   | LOCK_DURATION | LOCK_STATUS |
| access_log  | SHARED_READ | TRANSACTION   | GRANTED     |
```

- `SHARED_READ`: 평범한 SELECT가 건 메타데이터 공유 락입니다. `FOR SHARE` 없이도 걸려 있습니다.
- `TRANSACTION`: 트랜잭션이 끝날 때까지 쥔다는 뜻입니다. 그래서 COMMIT 전까지 안 풀립니다.

2번(B의 ALTER) 뒤에 다시 보면 B의 락 줄이 `PENDING`(기다리는 중)으로 하나 더 보입니다. MySQL 8.0은 이 표가 기본으로 켜져 있어서 따로 설정할 것은 없습니다.

트랜잭션 없이(autocommit) SELECT만 쳤다면 메타데이터 락은 그 문장이 끝나는 순간 풀립니다. 위 실습에서 `BEGIN`을 쓴 이유는 "몇 분 도는 통계 쿼리"를 짧은 쿼리로 흉내 내기 위해서입니다.

### MVCC와는 무슨 관계인가

MVCC와 메타데이터 락은 다른 층의 이야기입니다. MVCC는 줄 내용을 다루고, 메타데이터 락은 표 구조를 다룹니다.

| | MVCC | 메타데이터 락 |
|---|---|---|
| 지키는 것 | 줄 내용 | 표 구조 (칼럼, 칸, 인덱스) |
| 평범한 SELECT가 하는 일 | 락 없이 스냅샷(undo)을 읽음 | 공유 락을 겁니다 |
| 쥐는 기간 | 해당 없음 | 트랜잭션이 끝날 때까지 |
| 막는 상대 | 없음 | 표 구조를 바꾸는 DDL (`ALTER`, `DROP`, `TRUNCATE`) |

A가 트랜잭션 안에서 표를 읽었다면 A는 COMMIT할 때까지 "처음 본 그 모양"을 계속 봐야 합니다. 줄은 MVCC로 옛날 버전을 undo에서 꺼내 보여 줄 수 있습니다. 하지만 칸이 없어지거나 칼럼이 바뀌면 옛날 모양을 보여 줄 방법이 없습니다. 그래서 MySQL은 A가 끝날 때까지 구조 자체를 못 바꾸게 막습니다.

이게 7장의 DELETE와 DROP PARTITION 차이와 바로 이어집니다. A가 트랜잭션을 열어 둔 채로 B에서 각각 쳐 봅니다.

| 순서 | 창 | 칠 것 | 결과 |
|---|---|---|---|
| 1 | A | `BEGIN;` 다음 `SELECT COUNT(*) FROM access_log WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03';` | 1000000 |
| 2 | B | `DELETE FROM access_log WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03' LIMIT 10;` | 바로 끝남 (DML이라 MVCC로 같이 감) |
| 3 | A | 1번 SELECT 다시 | 여전히 1000000 (A는 스냅샷을 봄) |
| 4 | B | `ALTER TABLE access_log TRUNCATE PARTITION p20261202;` | 멈춤 (DDL이라 메타데이터 락에 막힘) |
| 5 | A | `COMMIT;` | B의 TRUNCATE가 이어서 끝남 |

- DELETE(DML)는 오래 도는 읽기와 같이 돌 수 있습니다. MVCC가 줄 버전을 나눠서 서로 막지 않습니다.
- DROP, TRUNCATE PARTITION(DDL)은 오래 도는 읽기가 끝날 때까지 기다립니다. 그 사이 뒤에 오는 쿼리도 같이 멈춥니다.

파티션으로 지우기는 빨라지지만, 지우기가 DML에서 DDL로 바뀝니다. 그래서 이 장의 락 문제가 새로 생깁니다. `DELETE ... LIMIT`으로 잘게 지우면 느리기는 해도 긴 쿼리와 부딪히지 않습니다. 하루 1억 줄 규모에서는 DELETE가 감당이 안 되니, 대신 `lock_wait_timeout`을 짧게 두고 다시 시도하는 식으로 DDL을 다룹니다.

이 실습 끝에 `p20261202`도 비워집니다. 뒤 장에서는 `access_log`의 줄을 쓰지 않습니다.

---

## 10. 값 목록으로 나누기 (LIST)

날짜처럼 이어지는 값이 아니라, 딱 떨어지는 값 몇 개로 나누고 싶을 때는 LIST를 씁니다. 예를 들어 여러 나라에서 서비스하는 회사의 주문 이벤트를 나라별로 나눠 두면, 서비스를 접은 나라의 데이터를 칸째로 정리하거나 나라별로 따로 옮길 수 있습니다.

### 해 보기

```sql
CREATE TABLE order_event (
    id         BIGINT      NOT NULL AUTO_INCREMENT,
    country    CHAR(2)     NOT NULL,
    order_no   BIGINT      NOT NULL,
    created_at DATETIME    NOT NULL,
    PRIMARY KEY (id, country)
)
PARTITION BY LIST COLUMNS (country) (
    PARTITION p_kr  VALUES IN ('KR'),
    PARTITION p_jp  VALUES IN ('JP'),
    PARTITION p_us  VALUES IN ('US'),
    PARTITION p_sea VALUES IN ('SG', 'TH', 'VN')
);

INSERT INTO order_event (country, order_no, created_at) VALUES
    ('KR', 1, NOW()), ('JP', 2, NOW()), ('VN', 3, NOW());
```

기본키에 `country`가 들어간 것은 4장과 같은 규칙 때문입니다.

### `PARTITION p_kr VALUES IN ('KR')` 뜯어 보기

| 조각 | 뜻 |
|---|---|
| `PARTITION` | 칸 하나를 만듭니다 |
| `p_kr` | 그 칸의 이름입니다. 제가 붙인 이름이라 아무 이름이나 됩니다 |
| `VALUES IN ('KR')` | 이 칸이 받을 값의 목록입니다. 여기서는 `'KR'` 하나입니다 |

어느 칼럼의 값을 보는지는 바로 위 줄 `PARTITION BY LIST COLUMNS (country)`가 정합니다. 둘을 합쳐 읽으면 "`country`를 보고, 값이 `'KR'`이면 `p_kr` 칸으로"가 됩니다.

줄을 넣을 때 실제로 이렇게 갈립니다.

```sql
INSERT ... VALUES ('KR', ...);   -- country가 'KR'이니 p_kr 칸으로
INSERT ... VALUES ('VN', ...);   -- 'VN'은 p_sea의 목록에 있으니 p_sea 칸으로
INSERT ... VALUES ('FR', ...);   -- 'FR'을 받는 칸이 없어서 ERROR 1526
```

괄호 안에는 `p_sea`처럼 값을 여러 개 넣을 수 있습니다. 그러면 SG, TH, VN이 같은 칸에 같이 들어가고, `p_sea`를 DROP할 때 세 나라가 한꺼번에 지워집니다. 주문이 적은 나라를 묶어 두는 식으로 씁니다.

### 목록에 없는 값

```sql
INSERT INTO order_event (country, order_no, created_at) VALUES ('FR', 4, NOW());
```

```
ERROR 1526 (HY000): Table has no partition for value from column_list
```

값이 들어갈 칸은 그 순간 그 값을 목록에 가진 칸이 있느냐로 갈립니다.

| 상황 | `country = 'JP'`인 줄을 넣으면 |
|---|---|
| `p_jp VALUES IN ('JP')`가 있을 때 | `p_jp` 칸으로 들어갑니다 |
| `p_jp`를 `TRUNCATE PARTITION`으로 비웠을 때 | 칸은 남아 있으니 다시 `p_jp`로 들어갑니다 |
| `p_jp`를 `DROP PARTITION`으로 없앴을 때 | 받을 칸이 없어서 `ERROR 1526`이 납니다 |

MySQL은 칸 이름 `p_jp`를 보고 고르지 않습니다. `VALUES IN ('JP')`에 적힌 값만 봅니다. 이름이 `abc`였어도 `'JP'`는 그 칸으로 갑니다.

MySQL의 LIST에는 "나머지 값을 다 받는 칸"이 없습니다. 그래서 새 나라를 열기 전에 칸부터 만들어야 합니다.

```sql
ALTER TABLE order_event ADD PARTITION (PARTITION p_fr VALUES IN ('FR'));
INSERT INTO order_event (country, order_no, created_at) VALUES ('FR', 4, NOW());   -- 이제 들어감
```

LIST는 끝에 MAXVALUE 같은 칸이 없으니 `ADD PARTITION`이 바로 됩니다 (8장의 RANGE와 다른 점).

PostgreSQL은 LIST에도 나머지 칸을 둘 수 있습니다 (`CREATE TABLE ... PARTITION OF 표 DEFAULT`). 그래서 PostgreSQL에서는 `'FR'`이 와도 에러 없이 그 칸으로 갑니다.

---

## 11. 파티션 종류 정리

| 종류 | 칸을 고르는 법 | 잘 맞는 곳 | 특정 칸만 지우기 |
|---|---|---|---|
| `RANGE` / `RANGE COLUMNS` | 값의 구간 (`LESS THAN`) | 날짜별 로그, 번호 구간 | 됨 |
| `LIST` / `LIST COLUMNS` | 값 목록 (`IN (...)`) | 나라, 지역, 상태처럼 값이 정해진 것 | 됨 |
| `HASH` | 정수 식을 칸 수로 나눈 나머지 | 고르게 흩기만 할 때 | 안 됨 (한 칸에 여러 값이 섞임) |
| `KEY` | MySQL이 정한 해시 (문자열도 됨) | HASH와 같음 | 안 됨 |

- `RANGE`, `LIST`는 정수 식만 받고, 뒤에 `COLUMNS`가 붙으면 칼럼 값(문자열, 날짜, 여러 칼럼)을 그대로 받습니다.
- `HASH`, `KEY`는 "지우기"가 아니라 "고르게 나누기"용입니다. 그래서 오래된 데이터를 통째로 버리는 목적에는 맞지 않습니다.

### LIST와 RANGE는 어떻게 다른가

둘 다 특정 칸만 지울 수 있어서 헷갈리기 쉽습니다. 차이는 칸을 고를 때 묻는 질문입니다.

- LIST는 "이 값이 목록에 있나?"를 묻습니다. 값이 정확히 맞아야 합니다.
- RANGE는 "이 값이 어느 구간에 드나?"를 묻습니다. 위 칸부터 차례로 `LESS THAN`에 맞는지 봅니다.

이 글의 두 표로 비교하면 이렇습니다.

| | LIST (10장 `order_event`) | RANGE (4장 `access_log`) |
|---|---|---|
| 칸 정의 | `VALUES IN ('KR')` | `VALUES LESS THAN ('2026-12-02')` |
| 칸을 고르는 법 | `country`가 `'KR'`과 같으면 `p_kr` | `logged_at`이 12-02 0시 전이면 `p20261201` |
| 맞는 값 | 나라, 지역, 상태처럼 딱 떨어지고 순서가 없는 값 | 날짜, 번호처럼 이어지고 순서가 있는 값 |
| 목록에 없는 값이 오면 | 받을 칸이 없어 `ERROR 1526` | 마지막에 `MAXVALUE` 칸을 두면 거기로 받음 |
| 새 칸을 만드는 때 | 새 값(새 나라)이 생기기 전 | 새 구간(내일)이 오기 전 |
| 새 칸 만드는 문장 | `ADD PARTITION` | MAXVALUE 칸이 있으면 `REORGANIZE`, 없으면 `ADD PARTITION` |

가장 크게 다른 곳은 "목록에 없는 값"입니다. RANGE는 `MAXVALUE` 칸으로 나머지를 다 받아 줄 수 있습니다. MySQL의 LIST에는 그런 "나머지 칸"이 없습니다. 그래서 LIST는 값이 들어오기 전에 칸을 꼭 먼저 만들어야 합니다.

나라는 `KR`, `JP`처럼 딱 떨어지는 값이고 "KR과 JP 사이"라는 구간이 없습니다. 그래서 LIST가 맞습니다. 날짜는 이어지는 값이라 "어디서부터 어디까지"로 끊는 RANGE가 맞습니다.

---

## 12. 꼭 알아야 할 제약과 함정

1. **기본키와 UNIQUE 키에 파티션 키가 들어가야 합니다** (4장). 그래서 `id`만으로 유일함을 지킬 수 없게 됩니다.
2. **외래키를 못 씁니다.** InnoDB 파티션 표는 외래키를 갖지도, 남이 걸게 하지도 못합니다. 이미 외래키가 걸린 표에 파티션을 거는 것도 막힙니다.

   ```
   ERROR 1506 (HY000): Foreign keys are not yet supported in conjunction with partitioning
   ```

   에러 문장이 "not yet supported"입니다. 4장 기본키 규칙처럼 원리상 막힌 것이 아니라 MySQL이 아직 만들지 않은 기능입니다. PostgreSQL은 파티션 표에도 외래키를 두 방향 다 걸 수 있습니다 (11 버전부터 가리키기, 12 버전부터 가리킴 받기).

   외래키가 없으면 "없는 사용자를 가리키는 로그"를 DB가 막아 주지 않습니다. 필요하면 앱이 직접 지켜야 합니다. 넣기 전에 상대 줄이 있는지 확인하고, 상대 줄을 지울 때 이쪽도 같이 지웁니다 (`ON DELETE CASCADE`가 없으니 앱이 직접). 로그 표는 원래 외래키 없이 두는 경우가 많아서 큰 문제가 안 되기도 합니다.
3. **파티션 키 없는 쿼리는 모든 칸을 봅니다** (6장 ②, ③). 칸이 많을수록 칸마다 인덱스를 따로 뒤져서 오히려 느려집니다. 파티션 키를 함수로 감싸도 마찬가지입니다 (6장 ⑤).
4. **칸 바꾸기는 DDL이라 메타데이터 락을 겁니다** (9장). 긴 쿼리가 돌 때 `DROP`, `TRUNCATE`, `ADD`, `REORGANIZE`는 기다리고, 그 뒤의 쿼리들도 같이 멈춥니다.
5. **칸은 최대 8,192개**(하위 파티션 포함)이고, 칸이 많으면 표를 열 때마다 드는 비용이 커집니다. 하루 단위로 90일이면 90여 개라 괜찮지만, 시간 단위로 1년치를 두면 8,760개라 한도를 넘습니다. 보관 기간이 지난 칸은 꼭 지워야 합니다.
6. **다른 DB와 문법이 다릅니다.** 테스트용으로 많이 쓰는 H2 같은 DB는 MySQL 파티션 문법을 모릅니다. 그래서 같은 마이그레이션 파일(Flyway 등)을 두 DB에 그대로 쓸 수 없고, DB별로 파일을 나눠야 합니다.
7. **넣기는 규모에 따라 다릅니다.** 인덱스가 메모리에 다 들어가는 규모(이 글의 실습)에서는 빨라지지 않습니다. 인덱스가 메모리를 넘는 규모에서는 날짜 파티션이 넣기를 빠르게 할 수 있습니다 (1장 "하루 1억 건이 쌓이면").

### 그래서 데이터가 많으면 파티션부터 하면 되나

데이터 모양에 따라 다릅니다. 하루 1억 건씩 쌓이고 오래된 날을 버리는 로그 표라면, 파티션은 거의 처음부터 넣는 기본 설계입니다. 그 표에서 파티션이 하는 일을 모으면 이렇습니다.

| 일 | 날짜 파티션을 하면 | 근거 |
|---|---|---|
| 오래된 날 지우기 | 사실상 이것 말고는 방법이 없음 | 7장 |
| 하루치 중 일부 읽기 (날짜 인덱스 있음) | 거의 그대로 | 6장. 인덱스가 이미 그 구간만 읽음 |
| 하루치 통째로 집계 | 빨라짐 | 6장 마지막 |
| 날짜 없이 찾기 | 그대로이거나 더 느림 | 6장 ③, 위 3번 |
| 넣기 | 인덱스가 메모리를 넘는 규모면 빨라질 수 있음 | 1장, 위 7번 |

반대로 회원, 주문, 상품처럼 오래 두고 아무 키로나 찾는 표가 커져서 느리다면 파티션은 뒤쪽입니다. 보통 아래 순서로 봅니다.

1. 인덱스: 대부분 여기서 풀립니다. `EXPLAIN`의 `type`이 `ALL`이면 맞는 인덱스부터 만듭니다.
2. 쿼리 고치기: 필요 없는 칼럼까지 읽는 `SELECT *`, OFFSET이 큰 페이징, 칼럼을 함수로 감싼 조건(6장 ⑤) 같은 것입니다 ([[OFFSET 페이징이 느린 이유와 키셋 페이징]]).
3. 지우기와 쓰기 나누기: 한 번에 지우지 않고 `DELETE ... LIMIT`으로 잘게 나눠 지웁니다.
4. 캐시, 읽기 전용 복제본, 미리 집계해 둔 표: DB까지 오는 일 자체를 줄입니다.
5. 파티션: 나눈 단위대로 다룰 때만 빨라집니다. 주로 오래된 것을 통째로 버리는 데이터에 씁니다.
6. 샤딩: DB 서버 한 대로 감당이 안 될 때 데이터를 여러 서버로 나눕니다. 파티션은 서버 한 대 안에서 표를 나누는 것이라 다른 이야기입니다.

1장 tip의 한 줄이 그대로 답입니다. 파티션은 나눈 단위대로 다룰 때 빨라지는 도구이지, 데이터가 많을 때 쓰는 만능 해결책이 아닙니다.

---

## 13. 연습 문제

> [!question]- 1. `access_log`에서 `SELECT * FROM access_log WHERE id = 123;`은 몇 칸을 읽을까요? 왜 그럴까요?
> 모든 칸입니다. 기본키가 `(id, logged_at)`라도 파티션 키인 `logged_at`이 조건에 없으니, MySQL은 123번이 어느 칸에 있는지 모릅니다. `EXPLAIN`의 `partitions`로 확인해 보세요.

> [!question]- 2. 10장 `order_event`에 `country = 'DE'`인 줄을 넣으면 어떻게 될까요?
> `ERROR 1526`이 납니다. `'DE'`를 받을 칸이 없습니다. LIST는 받을 값을 미리 다 적어 둬야 합니다.

> [!question]- 3. `access_log`에 `UNIQUE (user_id, logged_at)`를 걸 수 있을까요? `UNIQUE (url)`은요?
> `(user_id, logged_at)`는 됩니다. 파티션 키 `logged_at`이 들어 있습니다. `(url)`만은 `ERROR 1503` 계열 오류가 납니다. 칸마다 따로인 인덱스로는 "모든 칸에서 url이 하나뿐"을 지킬 수 없습니다. 직접 쳐 보고 오류 문장을 읽어 보세요.

> [!question]- 4. 지울 줄이 아주 적으면 DELETE가 DROP PARTITION보다 빠를 수 있습니다. 그런데도 DROP이 나은 경우가 있을까요?
> 시간 말고 **흔적**을 보면 그렇습니다. DELETE는 지운 줄 수만큼 undo, redo, binlog를 남기고, 지운 자리는 파일 안에 빈 공간으로 남아 파일이 줄지 않습니다. DROP은 파일 자체가 없어져 디스크가 바로 돌아옵니다.

> [!question]- 5. `WHERE DATE(logged_at) = '2026-12-02'`를 프루닝이 되게 고쳐 보세요.
> `WHERE logged_at >= '2026-12-02' AND logged_at < '2026-12-03'`입니다. 칼럼을 함수로 감싸지 않고 범위로 쓰면 프루닝도 되고 `idx_time` 인덱스도 씁니다. `EXPLAIN`의 `partitions`로 두 쿼리를 비교해 보세요.

> [!question]- 6. 하루 1억 건 로그를 1시간 단위 칸으로 1년치 보관하려고 합니다. 문제가 없을까요?
> 1년은 8,760시간이라 칸 한도 8,192개를 넘습니다. 칸이 많을수록 표를 여는 비용도 커집니다. 하루 단위로 나누거나 보관 기간을 줄여야 합니다.

---

## 14. 치우기

실습이 끝나면 연습 DB를 통째로 지웁니다 (root).

```sql
DROP DATABASE partition_lab;
```
