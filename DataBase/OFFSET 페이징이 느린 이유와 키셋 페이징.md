---
tags:
  - DataBase
  - 페이징
  - 배치
---

# OFFSET 페이징이 느린 이유와 키셋 페이징

> 관련 문서: [[INDEX]], [[Clustered Key ( 클러스터형 인덱스 )]], [[코난테크놀로지 - 면접 준비 (11-03)]]

배치로 수백만 건을 읽을 때 `LIMIT ... OFFSET ...`으로 페이지를 넘기면 뒤로 갈수록 느려집니다. 이 글은 왜 느려지는지, 배치에서는 어떤 문제가 더 있는지, 대신 무엇을 쓰는지를 정리합니다.

예제는 큰 서비스의 강의 표 `lesson`을 가정합니다. 몇백만 줄이 쌓여 있고, 밤마다 배치가 `READY`인 줄을 읽어 처리한 뒤 `DONE`으로 바꿉니다. 원리는 작은 표로 손으로 따라가 보고, 시간 차이는 7장에서 직접 잽니다.

이 글에서는 다음을 다룹니다.

1. DB는 N번째 행으로 바로 가지 못한다
2. 전체를 돌면 비용이 제곱으로 늘어난다
3. 버리는 행도 공짜가 아니다
4. 배치에서는 행을 빠뜨린다
5. 키셋 페이징
6. Spring Batch 리더와의 관계
7. 직접 재 보기

> [!info] 미리 알아둘 용어
> - OFFSET 페이징: "앞에서 몇 건을 건너뛰고 몇 건"으로 페이지를 잡는 방식입니다. MySQL은 `LIMIT 1000 OFFSET 1000000`, MSSQL은 `OFFSET ... FETCH`, MongoDB는 `skip()`입니다.
> - 키셋 페이징: "마지막으로 읽은 키 다음부터 몇 건"으로 페이지를 잡는 방식입니다. 커서 페이징, no-offset 방식이라고도 부릅니다. 여기서 "커서"는 API에서 다음 페이지 위치를 넘기는 값이라는 뜻이고, 6장의 DB 커서(`JdbcCursorItemReader`)와는 다른 것입니다.
> - filesort: 인덱스로 정렬을 못 할 때 MySQL이 결과를 따로 정렬하는 작업입니다.
> - 커버링 인덱스: 쿼리에 필요한 칼럼이 인덱스에 다 들어 있어서 본 테이블을 찾아가지 않아도 되는 경우입니다. InnoDB의 보조 인덱스에는 PK 값이 같이 들어 있습니다.

---

## 1. DB는 N번째 행으로 바로 가지 못한다

```sql
SELECT * FROM lesson ORDER BY id LIMIT 1000 OFFSET 1000000;
```

이 쿼리를 받으면 DB는 `id` 인덱스(B+Tree)를 맨 앞부터 따라가면서 행을 하나씩 셉니다. 1,000,000개를 세어서 버리고, 그다음 1,000개만 돌려줍니다.

바로 건너뛰지 못하는 이유는 B+Tree가 "이 행이 몇 번째인지"를 저장하지 않기 때문입니다. 인덱스로 "id = 1000001이 어디 있는지"는 바로 찾지만, "1,000,001번째 행이 무엇인지"는 세어 보기 전에는 모릅니다.

MySQL, MSSQL, PostgreSQL, MongoDB 모두 같습니다. 한 페이지를 읽는 비용은 `OFFSET + LIMIT`에 비례합니다. 첫 페이지는 1,000건을 읽지만 1,000번째 페이지는 1,000,000건을 읽습니다. 돌려주는 양은 같은데 읽는 양만 늘어납니다.

### 예제: id에 구멍이 있으면 왜 "몇 번째"를 계산할 수 없나

id가 1부터 빈틈없이 이어진다면 "1,000,001번째는 id 1000001"이라고 계산할 수 있을 것 같습니다. 실제 표는 그렇지 않습니다.

| id | title |
| --- | --- |
| 1 | 자바 기초 |
| 2 | 스프링 입문 |
| 5 | JPA 실전 |
| 9 | 쿠버네티스 |
| 10 | Kafka 입문 |

3, 4, 6, 7, 8은 지워졌거나, 롤백된 INSERT가 AUTO_INCREMENT 번호만 써 버린 자리입니다. 이 표에서 `ORDER BY id LIMIT 1 OFFSET 3`의 답은 id 9입니다. DB가 이걸 알려면 1, 2, 5를 직접 지나가 봐야 합니다. 큰 서비스의 표는 지우기와 롤백이 계속 일어나니, 번호로 위치를 계산하는 방법은 쓸 수 없습니다.

---

## 2. 전체를 돌면 비용이 제곱으로 늘어난다

300만 건을 1,000건씩 읽는 배치로 계산해 봅니다.

- 페이지 수: 3,000번
- k번째 페이지에서 읽는 행: 약 1,000 × k
- 전체 읽는 행: 1,000 × (1 + 2 + ... + 3,000) = 1,000 × 4,501,500, 약 45억 건

필요한 건 300만 건인데 약 1,500배를 읽습니다. 데이터가 2배가 되면 시간은 4배가 됩니다.

그래서 "처음엔 빨랐는데 뒤로 갈수록 느려지다가 끝이 안 난다"는 증상이 나옵니다. 개발 DB에서 몇만 건으로 돌릴 때는 티가 안 나다가 운영 데이터에서 터지는 경우가 많습니다.

### 예제: 데이터 양별로 읽는 행 수

페이지 크기는 1,000건으로 같고, 전체 건수만 바꿔서 계산한 값입니다. 계산식은 `1,000 × n(n+1)/2`(n은 페이지 수)입니다.

| 전체 건수 | 페이지 수 | OFFSET 방식으로 읽는 행 | 키셋 방식으로 읽는 행 |
| --- | --- | --- | --- |
| 3만 (개발 DB) | 30 | 465,000 | 30,000 |
| 300만 | 3,000 | 4,501,500,000 | 3,000,000 |
| 3,000만 | 30,000 | 450,015,000,000 | 30,000,000 |

개발 DB에서는 15배 남짓이라 눈에 안 띕니다. 운영에서 300만 건이면 1,500배, 3,000만 건이면 15,000배가 됩니다. 건수가 10배가 될 때 OFFSET 쪽은 약 100배씩 늘어납니다.

---

## 3. 버리는 행도 공짜가 아니다

세는 동안 인덱스만 훑으면 그나마 낫습니다. 아래 경우는 버릴 행에도 비용이 크게 듭니다.

`SELECT *`이고 정렬 기준이 보조 인덱스일 때(예: `ORDER BY created_at`)는 MySQL InnoDB가 버릴 행까지 본 테이블(클러스터드 인덱스)을 찾아가 행 전체를 읽는 경우가 있습니다. 버릴 100만 건에 랜덤 I/O가 100만 번 생깁니다.

이렇게 되는 이유는 MySQL에서 OFFSET을 세는 곳이 스토리지 엔진(InnoDB)이 아니라 그 위의 서버 층이기 때문입니다. InnoDB는 행을 통째로 서버 층에 넘기고, 서버 층이 받은 행을 세다가 버립니다. 옵티마이저가 이 랜덤 I/O가 더 비싸다고 보면 아예 테이블 전체를 읽고 정렬하는 쪽(filesort)을 고르기도 합니다.

`ORDER BY` 컬럼에 인덱스가 없으면 쿼리마다 대상 전체를 정렬(filesort)한 뒤 앞을 버립니다. 3,000번의 쿼리가 매번 300만 건을 정렬합니다.

조금 더 정확히 말하면, MySQL 8은 `OFFSET + LIMIT`가 작을 때 300만 건을 다 정렬하지 않고 앞쪽 `OFFSET + LIMIT`개만 우선순위 큐로 추려 냅니다. 그래도 300만 건을 전부 읽는 것은 같고, 뒤 페이지로 갈수록 이 큐도 커집니다.

### 예제: OFFSET을 꼭 써야 할 때 버리는 비용 줄이기 (지연 조인)

관리자 화면처럼 페이지 번호가 꼭 필요하면 OFFSET을 버릴 수 없습니다. 이때는 "세는 일"을 보조 인덱스 안에서만 하게 만들어 랜덤 I/O를 줄입니다.

```sql
-- 인덱스: (created_at, id)  ※ InnoDB 보조 인덱스에는 PK(id)가 이미 들어 있어서 (created_at)만 있어도 됩니다

-- 원래 쿼리: 버릴 100만 건도 본 테이블에서 행 전체를 읽을 수 있습니다
SELECT * FROM lesson ORDER BY created_at, id LIMIT 1000 OFFSET 1000000;

-- 지연 조인: 안쪽 쿼리는 인덱스만 보고 id 1,000개를 고릅니다(커버링 인덱스)
SELECT l.*
FROM lesson l
JOIN (
    SELECT id FROM lesson
    ORDER BY created_at, id
    LIMIT 1000 OFFSET 1000000
) page ON page.id = l.id
ORDER BY l.created_at, l.id;
```

안쪽 쿼리도 100만 개를 세는 것은 같습니다. 달라지는 것은 그 100만 개를 작은 보조 인덱스 안에서만 센다는 점이고, 본 테이블은 마지막 1,000건만 찾아갑니다. OFFSET이 커질수록 느려지는 성질 자체는 남으니, 배치에는 5장의 키셋 방식을 씁니다.

---

## 4. 배치에서는 행을 빠뜨린다

OFFSET은 위치를 "몇 번째"로 잡습니다. 그래서 읽는 도중 대상 집합이 바뀌면 위치가 밀립니다. 배치에서는 속도보다 이게 더 큰 문제입니다.

```sql
-- 처리 대상을 읽고, 처리하면 status를 DONE으로 바꾸는 배치
SELECT * FROM lesson WHERE status = 'READY' ORDER BY id LIMIT 1000 OFFSET ?;
```

1. 첫 페이지(OFFSET 0)에서 1~1000을 읽고 DONE으로 바꿉니다.
2. 이제 READY의 첫 행은 1001입니다.
3. 두 번째 페이지(OFFSET 1000)는 READY 중 1,001번째부터 읽으므로 2001부터 가져옵니다.
4. 1001~2000은 처리되지 않습니다. 끝까지 돌면 절반만 처리됩니다.

반대로 처리 중에 앞쪽에 행이 추가되면 같은 행을 두 번 읽습니다. 둘 다 에러 없이 조용히 틀리기 때문에 더 위험합니다.

### 예제: 10건, 페이지 크기 3으로 손으로 따라가기

처음 상태입니다. 10건 모두 READY입니다.

```sql
CREATE TABLE lesson (
    id     BIGINT PRIMARY KEY,
    status VARCHAR(10) NOT NULL
);
INSERT INTO lesson VALUES
 (1,'READY'),(2,'READY'),(3,'READY'),(4,'READY'),(5,'READY'),
 (6,'READY'),(7,'READY'),(8,'READY'),(9,'READY'),(10,'READY');
```

배치는 페이지마다 아래 쿼리를 날리고, 읽은 행을 DONE으로 바꿉니다.

```sql
SELECT id FROM lesson WHERE status = 'READY' ORDER BY id LIMIT 3 OFFSET ?;
UPDATE lesson SET status = 'DONE' WHERE id IN (...);  -- 방금 읽은 id
```

| 회차 | OFFSET | 그 순간 READY인 행 | 읽은 행 | 처리 후 READY |
| --- | --- | --- | --- | --- |
| 1 | 0 | 1~10 | 1, 2, 3 | 4~10 |
| 2 | 3 | 4~10 | 7, 8, 9 (4, 5, 6을 세어서 버림) | 4, 5, 6, 10 |
| 3 | 6 | 4, 5, 6, 10 (4건뿐) | 없음, 배치 종료 | 4, 5, 6, 10 |

끝난 뒤의 표입니다.

| id | status |
| --- | --- |
| 1, 2, 3 | DONE |
| 4, 5, 6 | READY (빠짐) |
| 7, 8, 9 | DONE |
| 10 | READY (빠짐) |

에러는 하나도 나지 않았는데 10건 중 4건이 남았습니다. 배치 로그에는 "읽을 행이 없어 정상 종료"로만 찍힙니다.

같은 배치를 키셋으로 돌리면 이렇게 됩니다. 쿼리는 `WHERE status = 'READY' AND id > :lastId ORDER BY id LIMIT 3`입니다.

| 회차 | lastId | 읽은 행 |
| --- | --- | --- |
| 1 | 0 | 1, 2, 3 |
| 2 | 3 | 4, 5, 6 |
| 3 | 6 | 7, 8, 9 |
| 4 | 9 | 10 |
| 5 | 10 | 없음, 종료 |

10건 모두 처리됩니다. 앞쪽 행이 DONE이 되어 READY에서 빠져도, 위치를 "id 6 다음"으로 잡았으니 밀리지 않습니다.

> [!tip] 상태를 바꾸는 배치에서 OFFSET을 꼭 써야 한다면
> 처리한 행이 대상에서 빠지는 배치라면 OFFSET을 늘리지 말고 매번 `OFFSET 0`으로 첫 페이지만 다시 읽는 방법도 있습니다. 처리한 행이 빠지니 첫 페이지가 계속 새 행이 됩니다. 다만 처리에 실패해 READY로 남은 행이 있으면 같은 행을 계속 다시 읽으니, 실패한 행은 상태를 따로 바꿔 둬야 합니다.

---

## 5. 키셋 페이징

```sql
SELECT * FROM lesson
WHERE id > :lastId
ORDER BY id
LIMIT 1000;
```

마지막으로 읽은 `id`를 기억했다가 다음 쿼리 조건으로 씁니다. DB는 인덱스에서 `lastId` 위치를 바로 찾고(트리 깊이만큼, 보통 3~4번), 거기서 1,000건만 읽고 멈춥니다.

첫 페이지든 3,000번째 페이지든 비용이 같습니다. 300만 건 전체를 돌아도 300만 건만 읽습니다.

위치를 "어느 값 다음"으로 잡기 때문에, 앞쪽 행이 DONE으로 바뀌거나 지워져도 밀리지 않습니다. 4번의 누락 문제도 같이 사라집니다.

자바로 쓰면 이런 모양입니다.

```java
long lastId = 0;
while (true) {
    List<Lesson> page = jdbcTemplate.query(
        "SELECT * FROM lesson WHERE id > ? ORDER BY id LIMIT 1000",
        lessonRowMapper, lastId);
    if (page.isEmpty()) {
        break;
    }
    process(page);
    lastId = page.get(page.size() - 1).getId();
}
```

조건과 한계는 다음과 같습니다.

- 정렬 키가 유일해야 합니다. `created_at`처럼 값이 겹칠 수 있으면 `id`를 붙여 유일하게 만듭니다.
  ```sql
  WHERE created_at > :lastAt
     OR (created_at = :lastAt AND id > :lastId)
  ORDER BY created_at, id
  LIMIT 1000;
  ```
- 그 정렬 키에 인덱스가 있어야 합니다. 위 쿼리라면 `(created_at, id)` 인덱스입니다.
- "37페이지로 바로 가기"는 못 합니다. 배치처럼 처음부터 끝까지 도는 경우나 무한 스크롤에는 문제가 없습니다. 페이지 번호가 꼭 필요한 화면은 OFFSET을 쓰되, 너무 뒤 페이지는 막는 식으로 타협합니다.

### 예제: 정렬 키가 겹칠 때 무슨 일이 생기나

같은 시각에 여러 행이 들어간 표입니다. 큰 서비스에서는 1초에 수천 건이 들어오니 `created_at`이 겹치는 것이 보통입니다. 페이지 크기는 2로 잡습니다.

| id | created_at |
| --- | --- |
| 1 | 10:00 |
| 2 | 10:01 |
| 3 | 10:01 |
| 4 | 10:01 |
| 5 | 10:02 |

틀린 방법 1, `created_at > :lastAt`만 쓰는 경우입니다.

| 회차 | 조건 | 읽은 행 | 다음 lastAt |
| --- | --- | --- | --- |
| 1 | 없음 | 1, 2 | 10:01 |
| 2 | `created_at > 10:01` | 5 | 10:02 |
| 3 | `created_at > 10:02` | 없음 | |

id 3, 4가 빠집니다. 2와 같은 10:01이라 "10:01보다 큰 것"에 걸리지 않습니다.

틀린 방법 2, 빠지는 게 싫어서 `>=`로 바꾸는 경우입니다.

| 회차 | 조건 | 읽은 행 | 다음 lastAt |
| --- | --- | --- | --- |
| 1 | 없음 | 1, 2 | 10:01 |
| 2 | `created_at >= 10:01` | 2, 3 | 10:01 |
| 3 | `created_at >= 10:01` | 2, 3 | 10:01 |

같은 페이지를 끝없이 읽습니다. 배치가 끝나지 않습니다.

맞는 방법, `(created_at, id)` 두 값을 같이 기억하는 경우입니다.

| 회차 | 조건 | 읽은 행 | 다음 (lastAt, lastId) |
| --- | --- | --- | --- |
| 1 | 없음 | 1, 2 | (10:01, 2) |
| 2 | `created_at > 10:01 OR (created_at = 10:01 AND id > 2)` | 3, 4 | (10:01, 4) |
| 3 | `created_at > 10:01 OR (created_at = 10:01 AND id > 4)` | 5 | (10:02, 5) |
| 4 | `created_at > 10:02 OR (created_at = 10:02 AND id > 5)` | 없음 | |

다섯 건이 빠짐없이, 한 번씩만 나옵니다.

같은 조건을 행 값 비교로 짧게 쓸 수도 있습니다.

```sql
WHERE (created_at, id) > (:lastAt, :lastId)
ORDER BY created_at, id
LIMIT 1000;
```

PostgreSQL은 이 형태를 `(created_at, id)` 인덱스 범위 검색으로 잘 씁니다. MySQL에서 이 형태가 인덱스를 제대로 타는지는 버전마다 달라서 `EXPLAIN`으로 확인이 필요합니다. 확실하게 하려면 위의 `OR` 형태를 씁니다.

정렬 방향을 섞을 때도 조심합니다. `ORDER BY created_at DESC, id DESC`면 조건도 `<`로 바꿉니다. `created_at DESC, id ASC`처럼 방향이 섞이면 행 값 비교 한 줄로는 못 쓰고 `OR` 형태로 풀어야 합니다.

### 예제: 키셋을 써도 빠지는 경우

키셋은 "마지막 키보다 큰 것"만 봅니다. 그래서 배치가 도는 중에 이미 지나간 위치에 행이 새로 들어오면 그 행은 이번 배치에서 안 읽힙니다.

| 시각 | 배치 | 다른 요청 |
| --- | --- | --- |
| 1 | `created_at` 10:05까지 읽음 | |
| 2 | | `created_at`을 10:03으로 넣는 행 INSERT (늦게 도착한 이벤트) |
| 3 | 10:05 다음부터 읽음 | |

10:03짜리 행은 다음 배치에서 읽힙니다. `id`처럼 계속 커지는 값을 키로 쓰면 새 행은 항상 뒤에 붙으니 이 문제가 거의 없습니다. 시각을 키로 쓸 때는 이 점을 알고 써야 합니다.

### 예제: MongoDB에서도 같은 모양

MongoDB의 `skip()`도 OFFSET과 같이 앞을 세어서 버립니다. 키셋은 `_id`로 씁니다. 자바 드라이버로 쓰면 이런 모양입니다.

```java
ObjectId lastId = null;
while (true) {
    Bson filter = (lastId == null) ? new Document() : Filters.gt("_id", lastId);
    List<Document> page = lessons.find(filter)
            .sort(Sorts.ascending("_id"))
            .limit(1000)
            .into(new ArrayList<>());
    if (page.isEmpty()) {
        break;
    }
    process(page);
    lastId = page.get(page.size() - 1).getObjectId("_id");
}
```

---

## 6. Spring Batch 리더와의 관계

`JdbcPagingItemReader`는 이름은 페이징이지만, 지정한 sortKey로 `WHERE id > ?` 꼴의 키셋 쿼리를 만듭니다. 그래서 sortKey는 유일해야 합니다.

`JpaPagingItemReader`는 `setFirstResult`, 곧 OFFSET을 씁니다. 대량 데이터에서 뒤로 갈수록 느려지고, 읽으면서 상태를 바꾸는 배치에서는 4번처럼 행을 빠뜨립니다.

커서 리더(`JdbcCursorItemReader`)는 쿼리를 한 번 날리고 결과를 흘려 읽어서 OFFSET 문제가 없습니다. 대신 끝날 때까지 커넥션 하나를 계속 쥡니다.

### 예제: JdbcPagingItemReader에 정렬 키 두 개 주기

`created_at`으로 읽고 싶다면 `id`를 함께 sortKey로 줍니다. 순서가 중요하니 `Map.of`가 아니라 `LinkedHashMap`을 씁니다. `Map.of`는 넣은 순서를 지키지 않아서 `id, created_at` 순으로 정렬될 수 있습니다.

```java
@Bean
public JdbcPagingItemReader<Lesson> lessonReader(DataSource dataSource) {
    Map<String, Order> sortKeys = new LinkedHashMap<>();
    sortKeys.put("created_at", Order.ASCENDING);
    sortKeys.put("id", Order.ASCENDING);

    return new JdbcPagingItemReaderBuilder<Lesson>()
            .name("lessonReader")
            .dataSource(dataSource)
            .selectClause("SELECT id, status, created_at")
            .fromClause("FROM lesson")
            .whereClause("WHERE status = 'READY'")
            .sortKeys(sortKeys)
            .rowMapper(new DataClassRowMapper<>(Lesson.class))
            .pageSize(1000)
            .build();
}
```

두 번째 페이지부터 MySQL에 나가는 쿼리는 대략 이런 모양입니다. 5장에서 손으로 짠 조건과 같습니다.

```sql
SELECT id, status, created_at FROM lesson
WHERE (status = 'READY')
  AND ((created_at > ?) OR (created_at = ? AND id > ?))
ORDER BY created_at ASC, id ASC
LIMIT 1000
```

이 리더는 처리 중에 writer가 status를 DONE으로 바꿔도 위치가 밀리지 않습니다. 키로 위치를 잡기 때문입니다. sortKey 칼럼은 selectClause에 들어 있어야 합니다. 리더가 마지막 행에서 그 값을 꺼내 다음 쿼리에 넣기 때문입니다.

### 예제: JpaPagingItemReader가 내보내는 쿼리

```java
@Bean
public JpaPagingItemReader<Lesson> lessonJpaReader(EntityManagerFactory emf) {
    return new JpaPagingItemReaderBuilder<Lesson>()
            .name("lessonJpaReader")
            .entityManagerFactory(emf)
            .queryString("SELECT l FROM Lesson l WHERE l.status = 'READY' ORDER BY l.id")
            .pageSize(1000)
            .build();
}
```

이 리더는 페이지마다 `setFirstResult(페이지 번호 × 1000)`, `setMaxResults(1000)`을 걸어서, MySQL에는 `... ORDER BY id LIMIT 1000 OFFSET 0`, `... LIMIT 1000 OFFSET 1000`, `... LIMIT 1000 OFFSET 2000` 순으로 나갑니다. 4장의 표와 똑같은 일이 생깁니다. `RepositoryItemReader`도 `Pageable`로 페이지 번호를 넘기니 같은 OFFSET 방식입니다.

### 커서 리더를 쓸 때 알아 둘 것

커서 리더는 OFFSET 문제는 없지만 대신 챙길 것이 있습니다.

- MySQL Connector/J는 기본 설정에서 결과를 한 번에 전부 메모리로 받습니다. 300만 건을 흘려 읽으려면 `fetchSize`를 `Integer.MIN_VALUE`로 주거나, 접속 URL에 `useCursorFetch=true`를 넣고 `fetchSize`를 양수로 줘야 합니다. PostgreSQL JDBC도 자동 커밋이 꺼져 있고 `fetchSize`가 양수일 때만 나눠서 받습니다.
- 쿼리 하나가 배치 내내 열려 있습니다. MySQL InnoDB는 그동안 undo 기록을 못 치우고, PostgreSQL은 그동안 VACUUM이 죽은 행을 못 치웁니다. 몇 시간짜리 배치라면 운영 DB에 부담이 됩니다.

```java
@Bean
public JdbcCursorItemReader<Lesson> lessonCursorReader(DataSource dataSource) {
    return new JdbcCursorItemReaderBuilder<Lesson>()
            .name("lessonCursorReader")
            .dataSource(dataSource)
            .sql("SELECT id, status, created_at FROM lesson WHERE status = 'READY' ORDER BY id")
            .rowMapper(new DataClassRowMapper<>(Lesson.class))
            .fetchSize(Integer.MIN_VALUE)   // MySQL에서 한 줄씩 흘려 받기
            .build();
}
```

---

## 7. 직접 재 보기

MySQL 8에서 300만 건을 만들고 OFFSET과 키셋을 비교합니다. 시간은 장비마다 다르니 빈칸에 직접 잰 값을 적습니다.

```sql
CREATE TABLE lesson (
    id         BIGINT AUTO_INCREMENT PRIMARY KEY,
    status     VARCHAR(10) NOT NULL,
    title      VARCHAR(100) NOT NULL,
    created_at DATETIME NOT NULL,
    KEY idx_created (created_at)
);

SET SESSION cte_max_recursion_depth = 3000000;
INSERT INTO lesson (status, title, created_at)
WITH RECURSIVE seq (n) AS (
    SELECT 1 UNION ALL SELECT n + 1 FROM seq WHERE n < 3000000
)
SELECT 'READY', CONCAT('lesson-', n), '2026-01-01' + INTERVAL (n DIV 10) SECOND
FROM seq;
```

`created_at`은 일부러 10건씩 같은 값이 되게 만들었습니다. 5장의 정렬 키 겹침을 같이 볼 수 있습니다.

아래 쿼리를 각각 돌리고 걸린 시간을 적습니다.

```sql
-- A. OFFSET, 앞쪽
SELECT * FROM lesson ORDER BY id LIMIT 1000 OFFSET 0;
-- B. OFFSET, 중간
SELECT * FROM lesson ORDER BY id LIMIT 1000 OFFSET 1500000;
-- C. OFFSET, 끝
SELECT * FROM lesson ORDER BY id LIMIT 1000 OFFSET 2999000;
-- D. 키셋, 끝 (C와 같은 행)
SELECT * FROM lesson WHERE id > 2999000 ORDER BY id LIMIT 1000;
-- E. 보조 인덱스 정렬 + OFFSET
SELECT * FROM lesson ORDER BY created_at, id LIMIT 1000 OFFSET 1500000;
-- F. E를 지연 조인으로
SELECT l.* FROM lesson l
JOIN (SELECT id FROM lesson ORDER BY created_at, id LIMIT 1000 OFFSET 1500000) p ON p.id = l.id
ORDER BY l.created_at, l.id;
```

| 쿼리 | 걸린 시간 | 예상 |
| --- | --- | --- |
| A | (직접 재 보기) | 빠름 |
| B | (직접 재 보기) | A보다 확실히 느림 |
| C | (직접 재 보기) | B보다 느림 |
| D | (직접 재 보기) | A와 비슷 |
| E | (직접 재 보기) | B보다 느릴 수 있음 |
| F | (직접 재 보기) | E보다 빠름 |

`EXPLAIN ANALYZE`를 붙이면 각 단계가 실제로 몇 행을 읽었는지 나옵니다. C에서는 읽은 행 수가 300만 근처, D에서는 1,000 근처로 나와야 1장의 설명과 맞습니다. E에서 `Using filesort`가 나오면 옵티마이저가 인덱스 대신 전체 정렬을 고른 것입니다.

---

## 정리

- OFFSET은 앞의 행을 처음부터 세어서 버립니다. 인덱스가 "몇 번째"를 저장하지 않기 때문입니다.
- 한 페이지 비용은 `OFFSET + LIMIT`이라 뒤로 갈수록 느려지고, 전체를 돌면 읽는 양이 제곱으로 늘어납니다.
- 보조 인덱스 정렬에 `SELECT *`이거나 정렬 인덱스가 없으면 버리는 행에도 큰 비용이 듭니다. OFFSET을 꼭 써야 하면 지연 조인으로 세는 일을 인덱스 안에 가둡니다.
- 읽으면서 대상을 바꾸는 배치에서는 위치가 밀려 행을 빠뜨리거나 두 번 읽습니다.
- 키셋 페이징은 마지막 키 다음부터 인덱스로 바로 찾아 읽어서, 페이지마다 비용이 같고 데이터가 바뀌어도 밀리지 않습니다. 대신 유일한 정렬 키와 인덱스가 필요하고 페이지 번호로 바로 가지 못합니다.
- 정렬 키가 겹치면 `(created_at, id)`처럼 두 값을 같이 기억합니다. `>`만 쓰면 빠지고 `>=`를 쓰면 끝나지 않습니다.
- Spring Batch에서 `JdbcPagingItemReader`는 키셋, `JpaPagingItemReader`와 `RepositoryItemReader`는 OFFSET, 커서 리더는 커넥션과 열린 쿼리를 배치 내내 쥡니다.

> [!quote] 한 줄 요약
> OFFSET은 앞을 세어서 버리느라 느리고 배치에서는 행을 빠뜨리니, 대량은 마지막 키 다음부터 읽습니다.

외울 골격

- 세어서 버림, 인덱스는 순번을 모름
- 페이지 비용은 OFFSET + LIMIT, 전체는 제곱
- 읽으면서 상태를 바꾸면 누락
- 마지막 키 다음, 유일한 정렬 키, 인덱스
- 겹치는 키는 (값, id) 둘 다 기억, `>`는 누락, `>=`는 무한 반복
- JdbcPaging은 키셋, JpaPaging은 OFFSET, 커서는 커넥션을 쥠

> [!question]- OFFSET 1000000이면 DB가 왜 바로 그 위치로 가지 못하나요?
> B+Tree 인덱스는 키 값으로 위치를 찾지, 몇 번째 행인지는 저장하지 않기 때문입니다. 그래서 앞에서부터 세어야 합니다.

> [!question]- id가 1부터 이어진다면 1,000,001번째는 id 1000001이라고 계산하면 되지 않나요?
> 실제 표의 id에는 구멍이 있습니다. 지운 행, 롤백된 INSERT가 써 버린 AUTO_INCREMENT 번호 때문입니다. 그래서 몇 번째인지는 세어 보기 전에는 알 수 없습니다.

> [!question]- 300만 건을 1,000건씩 OFFSET으로 다 읽으면 대략 몇 건을 읽나요?
> 1,000 × (1 + 2 + ... + 3,000)으로 약 45억 건입니다. 필요한 양의 약 1,500배입니다.

> [!question]- status를 READY에서 DONE으로 바꾸며 OFFSET으로 읽는 배치는 어떻게 되나요?
> 처리한 행이 대상에서 빠지면서 다음 페이지 위치가 밀려, 한 페이지씩 건너뛰게 됩니다. 끝까지 돌면 절반만 처리됩니다. 10건을 3건씩 읽으면 1, 2, 3, 7, 8, 9만 처리되고 4, 5, 6, 10이 남습니다.

> [!question]- created_at으로 키셋 페이징을 할 때 주의할 점은 무엇인가요?
> 같은 시각의 행이 여러 개면 경계에서 빠지거나 겹칩니다. `(created_at, id)`처럼 유일한 조합으로 정렬하고 조건을 걸고, 그 조합에 인덱스를 둡니다.

> [!question]- 키셋에서 빠지는 게 걱정되어 `created_at >= :lastAt`으로 바꾸면 어떻게 되나요?
> 같은 시각의 행이 한 페이지보다 많으면 같은 페이지를 계속 다시 읽어 배치가 끝나지 않습니다. 같은 시각이 적어도 경계의 행을 두 번 읽습니다. `id`를 함께 기억해야 풀립니다.

> [!question]- 페이지 번호가 꼭 필요한 관리자 화면에서 뒤 페이지가 느리면 어떻게 하나요?
> 지연 조인을 씁니다. 안쪽 쿼리에서 보조 인덱스만 보고 id만 골라 OFFSET을 세고, 바깥에서 그 id로 본 테이블을 찾습니다. 세는 비용은 남지만 버릴 행의 본 테이블 랜덤 I/O가 사라집니다. 너무 뒤 페이지는 아예 막는 것도 같이 씁니다.

> [!question]- JdbcPagingItemReader와 JpaPagingItemReader 중 대량 배치에 맞는 것은 무엇인가요?
> JdbcPagingItemReader입니다. sortKey로 키셋 쿼리를 만들기 때문입니다. JpaPagingItemReader는 OFFSET을 써서 뒤로 갈수록 느려지고 상태를 바꾸면 누락이 생깁니다.

> [!question]- JdbcPagingItemReader에 sortKey를 두 개 줄 때 `Map.of`를 쓰면 안 되는 이유는요?
> `Map.of`는 넣은 순서를 지키지 않아서 정렬 키 순서가 바뀔 수 있습니다. `LinkedHashMap`에 `created_at`, `id` 순으로 넣습니다.

> [!question]- MySQL에서 JdbcCursorItemReader로 300만 건을 읽는데 메모리가 터졌습니다. 왜 그럴까요?
> MySQL Connector/J는 기본으로 결과를 전부 메모리에 받습니다. `fetchSize`를 `Integer.MIN_VALUE`로 주거나 `useCursorFetch=true`와 양수 `fetchSize`를 써야 한 줄씩 흘려 받습니다.
