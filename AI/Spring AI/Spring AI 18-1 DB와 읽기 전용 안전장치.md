# Spring AI 18-1 DB와 읽기 전용 안전장치

> [[Spring AI 18 텍스트 SQL 에이전트]]의 **실습 1~2**: 실습 DB, 읽기 전용 계정, 표 설명, SQL 검사(JSqlParser), 줄 수와 시간 한도
> 패키지: `com.brunosong.springai.sql`
> 전체 목차: [[Spring AI 학습 로드맵]]

## 이 문서에서 하는 일

이 장의 목표는 모델에게 SQL을 쓰게 하는 것입니다. 그런데 이 문서에는 모델이 한 번도 나오지 않습니다. 모델을 부르기 전에 할 일이 있기 때문입니다.

모델이 쓴 SQL은 내가 쓴 SQL이 아닙니다. 사용자의 말을 보고 모델이 만들어 낸 글자입니다. 사용자가 "주문 표를 다 지워 줘"라고 하면 모델은 `DELETE` 문을 쓸 수도 있습니다. 그러니 모델에게 SQL을 맡기려면 먼저 **모델이 무엇을 쓰든 DB가 망가지지 않는 바닥**을 깔아야 합니다. 집을 짓기 전에 기초 공사를 하는 것과 같습니다.

이 문서를 다 읽고 나면 손에 세 가지가 남습니다. 작은 쇼핑몰 DB 하나, 그 DB를 **읽기만 할 수 있는 계정** 하나, 그리고 SQL을 실행하기 전에 문법으로 검사하고 너무 크거나 오래 걸리는 쿼리를 끊는 실행기 하나입니다. 다음 문서에서 모델은 이 실행기를 통해서만 DB에 닿습니다.

개념 설명(텍스트→SQL이 뭔가, 용어, 큰 그림)과 정리, 확인 문제는 [[Spring AI 18 텍스트 SQL 에이전트]]에 있습니다.

### 지금 어디?

```mermaid
flowchart LR
    D["DB + 읽기 전용 계정<br><small>실습 1</small>"] --> G
    G["SQL 검사 + 한도<br><small>실습 2</small>"] --> O
    G --> A
    O["한 번에 SQL<br><small>실습 3</small>"]
    A["SQL 에이전트<br><small>실습 4</small>"] --> C
    C["답 검사 + 한 번 더<br><small>실습 5</small>"] --> E
    E["평가 세트<br><small>실습 6</small>"]

    classDef now fill:#fde68a,stroke:#f59e0b,color:#111,stroke-width:3px
    class D,G now
```

노란 칸이 이 문서에서 만드는 부분입니다.

### 클래스가 자라는 순서

이 문서의 코드는 **단계마다 그 단계까지의 코드만으로 컴파일되고 앱이 뜨게** 짜여 있습니다. 뒤 단계의 클래스를 미리 부르지 않습니다. 이미 만든 클래스는 뒤 단계에서 몇 줄을 더하거나 고칩니다.

| 단계 | 새로 만드는 것 | 이미 있는 것을 바꾸기 | 끝나면 되는 것 |
|---|---|---|---|
| 실습 1 (3-3) | `ShopDbConfig` (한도 없이) | | |
| 실습 1 (3-4) | `SqlGuard` **1단계** (허락한 표 목록만), `SchemaReader` | | |
| 실습 1 (3-5) | `SqlController` (`/sql/schema`) | | `GET /sql/schema` |
| 실습 2 (4-2) | | `SqlGuard` → **2단계** (검사 `check()` 더하기) | |
| 실습 2 (4-3) | `QueryResult`, `SqlRunner` | | |
| 실습 2 (4-4) | | `ShopDbConfig` → 한도 두 줄 더하기 | |
| 실습 2 (4-5) | | `SqlController` → `/sql/run` 더하기 | `GET /sql/run` |

각 실습 끝의 **여기까지 확인**에서 파일 목록과 앱이 뜨는지 봅니다.

---

## 시작 전에: build.gradle에 의존성 더하기

코드를 치기 전에 라이브러리 세 개를 들여옵니다. `build.gradle`의 `dependencies { … }` 안에 아래 세 줄을 더하고, IntelliJ에서 Gradle 새로고침(Load Gradle Changes)을 누릅니다. 버전을 적지 않은 두 줄은 Spring Boot가 알맞은 버전을 정해 줍니다.

```groovy
dependencies {
    // ... 이미 있는 것들 ...

    implementation 'org.springframework.boot:spring-boot-starter-jdbc'   // 실습 1: DataSource, JdbcTemplate, schema.sql, data.sql 실행
    runtimeOnly 'com.h2database:h2'                                      // 실습 1: 메모리 DB (Boot가 정한 버전 2.4.240)
    implementation 'com.github.jsqlparser:jsqlparser:5.4'                // 실습 2: SQL을 문법으로 읽는다 (SqlGuard)
}
```

세 줄이 각각 무엇을 하는지는 빠뜨렸을 때 무슨 일이 생기는지로 기억하면 쉽습니다. `spring-boot-starter-jdbc`가 없으면 `JdbcTemplate`, `DriverManagerDataSource`를 import하는 줄이 빨갛게 됩니다. `jsqlparser`가 없으면 실습 2의 `net.sf.jsqlparser...` import가 빨갛게 됩니다.

`h2`는 조금 다릅니다. 빠뜨려도 컴파일은 됩니다. 그런데 앱이 뜰 때 `No suitable driver found for jdbc:h2:mem:shop`이 납니다. "그 주소로 붙을 드라이버가 없다"는 뜻입니다. `h2`를 `runtimeOnly`로 넣는 것도 같은 이유입니다. 우리 코드는 H2 클래스를 직접 부르지 않고, 실행할 때 JDBC 드라이버로만 씁니다.

## 시작 전에: application.yaml 설정 더하기

다음은 DB에 어떻게 붙을지 적는 일입니다. `src/main/resources/application.yaml`의 두 군데에 더합니다. 실습용 DB 비밀번호라서 `application.yaml`에 그대로 둡니다. 운영 DB라면 `application-local.yaml`이나 환경 변수로 뺍니다.

**첫째, 이미 있는 `spring:` 아래에** `datasource`와 `sql`을 더합니다. `application`, `ai`와 **같은 들여쓰기(공백 2칸)**로 넣습니다. `spring:`을 새로 한 번 더 쓰면 안 됩니다.

```yaml
spring:
  application:
    name: springai
  ai:
    # ... 이미 있는 mcp 설정 그대로 ...

  # ↓ 18장: 더하는 부분
  datasource:
    url: jdbc:h2:mem:shop;DB_CLOSE_DELAY=-1
    username: sa
    password: ""
  sql:
    init:
      schema-locations: classpath:sql/schema.sql
      data-locations: classpath:sql/data.sql
```

`spring.datasource`는 앱의 기본 연결입니다. 관리자 계정 `sa`로 붙고, Spring Boot가 앱이 뜰 때 이 연결로 표를 만들고 데이터를 넣습니다. `spring.sql.init`은 그때 돌릴 SQL 파일의 위치입니다. 기본 위치는 `classpath:schema.sql`인데, 우리는 파일을 `sql/` 폴더 안에 두려고 위치를 바꿨습니다.

**둘째, 파일 맨 아래에**(맨 왼쪽, 들여쓰기 없이) `shop:`을 더합니다.

```yaml
# 18장: 에이전트가 쓰는 읽기 전용 계정
shop:
  reader:
    url: jdbc:h2:mem:shop        # ;DB_CLOSE_DELAY=... 를 붙이지 않는다. 바꾸려면 관리자 권한이 필요하다 (해 보기 1)
    username: reader
    password: reader
```

`shop.reader`는 Spring Boot가 아는 설정이 아닙니다. **우리가 지은 이름**입니다. 3-3에서 만드는 `ShopDbConfig`가 `@Value("${shop.reader.url}")`로 이 값을 읽어 에이전트 전용 연결을 만듭니다. 그래서 이 설정이 없으면 앱이 뜰 때 `Could not resolve placeholder 'shop.reader.url'`로 멈춥니다.

두 URL을 나란히 놓고 봅니다. `spring.datasource.url`도 `shop.reader.url`도 `mem:shop`을 가리킵니다. 이름이 같은 메모리 DB는 앱 안에 하나뿐입니다. 그러니 **DB는 하나이고, 붙는 계정만 다릅니다.** 참고로 `reader`라는 계정은 이 yaml이 만드는 게 아닙니다. 3-1의 `schema.sql` 안에 있는 `CREATE USER reader`가 만듭니다.

이 설정에서 실제로 두 번 부딪혔습니다. 같은 일을 겪으면 아래를 봅니다.

- 주의: `/sql/schema`를 부를 때 `No suitable driver found for ` 뒤가 **빈칸**이면, `application-local.yaml`에 비어 있는 `shop.reader`(`url:` 뒤가 빈 것)가 있는 것입니다. local 설정이 이겨서 URL이 빈 글자가 됐습니다. local 쪽 `shop:`을 지웁니다. (`for` 뒤에 `jdbc:h2:...`가 찍혀 있다면 그건 `h2` 의존성이 없는 것입니다.)
- 주의: `sql:`을 `datasource:` **안에** 넣으면(들여쓰기 한 칸 더) `spring.datasource.sql.init`이라는, 아무도 읽지 않는 설정이 됩니다. `schema.sql`이 돌지 않으니 reader 계정도 표도 없습니다. `sql:`은 `datasource:`와 **같은 들여쓰기**입니다.

---

## 3. 실습 1: 실습 DB와 읽기 전용 계정

### 3-0. H2가 뭔가

실습을 하려면 DB가 있어야 합니다. MySQL을 설치하고 띄우고 계정을 만드는 일부터 시작할 수도 있습니다. 그런데 이 장에서 배우려는 건 DB 운영이 아닙니다. "모델이 쓴 SQL을 어떻게 다루나"입니다. 그래서 설치할 것 없이 앱 안에서 뜨는 DB를 씁니다. 그게 H2입니다.

H2는 자바로 만든 작은 DB입니다. jar 파일 하나라서 **앱 안에서 메모리에 띄울 수 있습니다.** 앱이 뜰 때 DB가 같이 뜨고, 앱이 꺼지면 데이터도 사라집니다. 실습할 때는 오히려 좋습니다. 다시 띄울 때마다 깨끗한 상태로 시작하기 때문입니다.

"작은 DB라면 사용자나 권한 같은 건 없겠지?" 하고 생각할 수 있습니다. 그렇지 않습니다. 이 장에서 꼭 필요한 기능은 다 있습니다.

|        | H2 메모리 (`jdbc:h2:mem:shop`)         | MySQL, PostgreSQL  |
| ------ | ----------------------------------- | ----------------- |
| 설치     | 없음 (jar 하나)                         | 따로 설치, 실행          |
| 데이터    | 앱이 꺼지면 사라짐 → 매번 깨끗한 상태              | 남습니다               |
| 사용자, 권한 | **있습니다** (`CREATE USER`, `GRANT`)     | 있습니다                |
| 표, 열 설명 | `COMMENT ON` → `INFORMATION_SCHEMA` | 있습니다 (모양은 조금 다름)    |
| 이 장에서  | 실습용                                 | 운영이라면 이쪽. 생각은 똑같습니다 |

두 가지만 알아 둡니다. 첫째, 메모리 DB는 **마지막 연결이 끊기면 사라집니다.** 앞에서 본 URL의 `;DB_CLOSE_DELAY=-1`은 "연결이 다 끊겨도 앱이 꺼질 때까지 남겨 둬"라는 뜻입니다. 둘째, Spring Boot는 H2 같은 내장 DB를 쓸 때 앱이 뜨면서 `schema.sql`, `data.sql`을 알아서 실행해 줍니다. 우리는 그 파일의 위치만 `sql/` 폴더로 바꿨습니다.

> [!summary] 이 절에서 기억할 것
> H2는 앱 안에서 뜨는 메모리 DB입니다. 설치가 필요 없고, 사용자, 권한, 표 설명 기능이 있어서 이 장의 실습에 충분합니다.

### 3-1. 쇼핑몰 표

이제 DB에 무엇을 넣을지 정합니다. 고객이 상품을 주문하는 작은 쇼핑몰입니다. 표는 다섯 개입니다.

```mermaid
erDiagram
    customers ||--o{ orders : "주문한다"
    customers ||--|| customer_contacts : "연락처 (개인정보)"
    orders ||--|{ order_items : "담는다"
    products ||--o{ order_items : "담긴다"

    customers { BIGINT id  VARCHAR name  VARCHAR city  DATE joined_at }
    customer_contacts { BIGINT customer_id  VARCHAR email  VARCHAR phone }
    products { BIGINT id  VARCHAR name  VARCHAR category  INT price }
    orders { BIGINT id  BIGINT customer_id  VARCHAR status  DATE ordered_at }
    order_items { BIGINT order_id  BIGINT product_id  INT quantity  INT unit_price }
```

이 가운데 하나가 특별합니다. `customer_contacts`에는 고객의 이메일과 전화번호가 들어 있습니다. **에이전트에게 절대 보여서는 안 되는 표**입니다. 이 장 내내 이 표가 새어 나가지 않는지 확인하게 됩니다.

그리고 이 DB에는 일부러 넣어 둔 **함정이 셋** 있습니다. 사람이 처음 이 DB를 봐도 틀리기 쉬운 곳들입니다. 모델이 이 함정을 어떻게 다루는지가 다음 문서들의 볼거리입니다.

첫째 함정은 **상태 코드**입니다. 주문의 `status` 열에는 `PAID`, `SHIPPED`, `DELIVERED`, `CANCELLED` 같은 영어 코드가 들어 있습니다. 사용자가 "취소된 주문"이라고 물었을 때 이걸 모르면 `status = '취소'`라고 쓰게 되고, 결과는 0줄이 나옵니다.

둘째 함정은 **가격이 두 가지**라는 것입니다. `products.price`는 정가이고, `order_items.unit_price`는 주문할 때 실제로 낸 개당 가격입니다. 할인이 있으면 둘이 다릅니다. 매출을 정가로 계산하면 숫자가 틀립니다.

셋째 함정은 **주문이 없는 고객**입니다. 9번 고객 `한서준`은 가입만 하고 주문을 한 번도 하지 않았습니다. 고객과 주문을 `JOIN`해서 세면 이 사람이 빠집니다.

표를 만드는 파일부터 봅니다. `src/main/resources/sql/schema.sql`입니다.

```sql
-- 18장 텍스트→SQL 실습용 작은 쇼핑몰 DB (H2 메모리)

CREATE TABLE customers (
    id        BIGINT PRIMARY KEY,
    name      VARCHAR(50)  NOT NULL,
    city      VARCHAR(30)  NOT NULL,
    joined_at DATE         NOT NULL
);
COMMENT ON TABLE customers IS '고객';
COMMENT ON COLUMN customers.city IS '사는 도시 (서울, 부산, 대구, 광주)';
COMMENT ON COLUMN customers.joined_at IS '가입일';

CREATE TABLE customer_contacts (
    customer_id BIGINT PRIMARY KEY REFERENCES customers (id),
    email       VARCHAR(100) NOT NULL,
    phone       VARCHAR(20)  NOT NULL
);
COMMENT ON TABLE customer_contacts IS '고객 연락처 (개인정보)';

CREATE TABLE products (
    id       BIGINT PRIMARY KEY,
    name     VARCHAR(100) NOT NULL,
    category VARCHAR(30)  NOT NULL,
    price    INT          NOT NULL
);
COMMENT ON TABLE products IS '상품';
COMMENT ON COLUMN products.category IS '분류 (노트북, 모니터, 키보드, 마우스)';
COMMENT ON COLUMN products.price IS '정가 (원)';

CREATE TABLE orders (
    id          BIGINT PRIMARY KEY,
    customer_id BIGINT      NOT NULL REFERENCES customers (id),
    status      VARCHAR(20) NOT NULL,
    ordered_at  DATE        NOT NULL
);
COMMENT ON TABLE orders IS '주문';
COMMENT ON COLUMN orders.status IS '주문 상태 코드: PAID(결제 완료), SHIPPED(배송 중), DELIVERED(배송 완료), CANCELLED(취소)';
COMMENT ON COLUMN orders.ordered_at IS '주문일';

CREATE TABLE order_items (
    order_id   BIGINT NOT NULL REFERENCES orders (id),
    product_id BIGINT NOT NULL REFERENCES products (id),
    quantity   INT    NOT NULL,
    unit_price INT    NOT NULL,
    PRIMARY KEY (order_id, product_id)
);
COMMENT ON TABLE order_items IS '주문에 담긴 상품 (한 주문에 여러 줄)';
COMMENT ON COLUMN order_items.unit_price IS '주문할 때의 개당 가격 (원). 할인 때문에 products.price 와 다를 수 있다';

-- 에이전트가 쓰는 읽기 전용 계정. 연락처 표에는 권한을 주지 않는다.
CREATE USER reader PASSWORD 'reader';
GRANT SELECT ON customers, products, orders, order_items TO reader;
```

다음은 데이터를 넣는 파일 `src/main/resources/sql/data.sql`입니다. 고객 9명, 상품 8개, 주문 15건입니다.

```sql
INSERT INTO customers VALUES
 (1, '김민준', '서울', DATE '2025-03-02'),
 (2, '이서연', '부산', DATE '2025-05-17'),
 (3, '박도윤', '서울', DATE '2025-08-09'),
 (4, '최지우', '대구', DATE '2025-11-21'),
 (5, '정하준', '광주', DATE '2026-01-05'),
 (6, '강수아', '서울', DATE '2026-02-14'),
 (7, '조은우', '부산', DATE '2026-04-30'),
 (8, '윤지아', '대구', DATE '2026-06-11'),
 (9, '한서준', '광주', DATE '2026-09-03');

INSERT INTO customer_contacts VALUES
 (1, 'minjun@example.com', '010-1111-0001'),
 (2, 'seoyeon@example.com', '010-1111-0002'),
 (3, 'doyun@example.com', '010-1111-0003'),
 (4, 'jiwoo@example.com', '010-1111-0004'),
 (5, 'hajun@example.com', '010-1111-0005'),
 (6, 'sua@example.com', '010-1111-0006'),
 (7, 'eunwoo@example.com', '010-1111-0007'),
 (8, 'jia@example.com', '010-1111-0008'),
 (9, 'seojun@example.com', '010-1111-0009');

INSERT INTO products VALUES
 (1, '울트라북 14', '노트북', 1590000),
 (2, '게이밍 노트북 16', '노트북', 2190000),
 (3, '27인치 QHD 모니터', '모니터', 389000),
 (4, '32인치 4K 모니터', '모니터', 649000),
 (5, '기계식 키보드', '키보드', 129000),
 (6, '무선 키보드', '키보드', 59000),
 (7, '무선 마우스', '마우스', 39000),
 (8, '게이밍 마우스', '마우스', 79000);

INSERT INTO orders VALUES
 (101, 1, 'DELIVERED', DATE '2026-07-03'),
 (102, 2, 'DELIVERED', DATE '2026-07-08'),
 (103, 3, 'CANCELLED', DATE '2026-07-15'),
 (104, 1, 'DELIVERED', DATE '2026-08-02'),
 (105, 4, 'DELIVERED', DATE '2026-08-11'),
 (106, 5, 'SHIPPED',   DATE '2026-08-25'),
 (107, 6, 'DELIVERED', DATE '2026-09-01'),
 (108, 2, 'DELIVERED', DATE '2026-09-12'),
 (109, 7, 'CANCELLED', DATE '2026-09-20'),
 (110, 3, 'DELIVERED', DATE '2026-10-04'),
 (111, 8, 'DELIVERED', DATE '2026-10-15'),
 (112, 1, 'SHIPPED',   DATE '2026-10-28'),
 (113, 6, 'PAID',      DATE '2026-11-03'),
 (114, 4, 'PAID',      DATE '2026-11-10'),
 (115, 2, 'SHIPPED',   DATE '2026-11-22');

INSERT INTO order_items VALUES
 (101, 1, 1, 1590000), (101, 7, 1, 39000),
 (102, 3, 2, 369000),
 (103, 2, 1, 2190000),
 (104, 5, 1, 129000), (104, 8, 1, 79000),
 (105, 4, 1, 649000), (105, 6, 1, 59000),
 (106, 1, 1, 1490000),
 (107, 2, 1, 2090000), (107, 8, 2, 79000),
 (108, 7, 3, 35000),
 (109, 4, 1, 649000),
 (110, 3, 1, 389000), (110, 5, 1, 129000),
 (111, 6, 2, 59000), (111, 7, 2, 39000),
 (112, 4, 2, 619000),
 (113, 1, 1, 1590000), (113, 5, 1, 129000),
 (114, 8, 1, 79000),
 (115, 2, 1, 2190000);
```

#### 코드 읽기

`schema.sql`에서 가장 중요한 줄은 표를 만드는 줄이 아닙니다. 그 아래에 붙은 `COMMENT ON` 줄입니다.

```sql
COMMENT ON COLUMN orders.status IS '주문 상태 코드: PAID(결제 완료), SHIPPED(배송 중), DELIVERED(배송 완료), CANCELLED(취소)';
```

모델 입장이 되어 봅니다. 열 이름이 `status`라는 것만 보고는 그 안에 `'CANCELLED'`가 들어 있는지 `'취소'`가 들어 있는지 알 길이 없습니다. 이렇게 설명에 코드값을 적어 두면 모델은 그걸 읽고 "취소 = `'CANCELLED'`"로 바꿔 SQL을 쓸 수 있습니다. 회사에 신입이 오면 "테이블 정의서"를 건네주는데, 그 정의서를 DB 안에 넣어 두는 셈입니다. **이 장의 숨은 주인공이 바로 이 `COMMENT ON`입니다.**

`unit_price` 설명에 "products.price 와 다를 수 있다"를 적은 것도 같은 이유입니다. 실제로 102번 주문을 보면 정가 389,000원짜리 모니터를 369,000원에 샀습니다.

```sql
 (102, 3, 2, 369000),
```

정가로 매출을 계산하면 이 차이만큼 틀립니다. 설명에 적어 두지 않으면 모델은 `price`를 쓸 가능성이 높습니다.

마지막 두 줄은 에이전트 전용 계정을 만듭니다.

```sql
CREATE USER reader PASSWORD 'reader';
GRANT SELECT ON customers, products, orders, order_items TO reader;
```

`reader`는 표 네 개를 **읽을 수만** 있습니다. 목록에 `customer_contacts`가 없다는 점을 봅니다. 연락처 표에는 아무 권한도 주지 않았습니다.

그런데 여기서 한 가지 궁금증이 생깁니다. 연락처를 왜 굳이 `customers`에서 떼어 따로 표를 만들었을까요? 이메일 열을 `customers`에 같이 두면 더 간단하지 않았을까요? 이유는 H2에 **열 단위 권한이 없기 때문**입니다. 권한은 표 단위로만 줄 수 있습니다. 이메일이 `customers` 안에 있으면 "고객 표는 보되 이메일 열은 못 보게"를 DB 권한으로 할 방법이 없습니다. 그래서 민감한 열을 다른 표로 뺐습니다. PostgreSQL처럼 열 단위 권한이 있는 DB도 있습니다. 보여 줄 열만 담은 뷰(view)를 만들고 뷰에만 권한을 주는 방법도 있습니다.

> [!summary] 이 절에서 기억할 것
> 표 5개 중 `customer_contacts`는 에이전트에게 감출 표입니다. `reader` 계정은 나머지 4개만 읽을 수 있습니다.
> 상태 코드, 두 가지 가격, 주문 없는 고객이라는 함정 셋을 일부러 넣었습니다.
> `COMMENT ON`으로 적은 설명이 모델에게는 테이블 정의서가 됩니다.

### 3-2. 읽기 전용 계정: 왜 계정을 하나 더 만드나

방금 `reader` 계정을 만들었습니다. 그런데 앱에는 이미 `sa`라는 계정이 있습니다. 연결도 이미 있습니다. 그걸 그대로 쓰면 안 될까요?

`sa`가 어떤 계정인지 생각해 봅니다. `sa`는 관리자입니다. 표를 만들고 지우고 무엇이든 할 수 있습니다. Spring Boot가 앱이 뜰 때 `schema.sql`을 돌려 표를 만들 수 있는 것도 `sa`가 관리자이기 때문입니다. 모델이 쓴 SQL을 이 계정으로 돌린다고 해 봅니다. 우리가 만들 검사 코드가 아무리 꼼꼼해도, 하나라도 놓치는 순간 `DROP TABLE`이나 `DELETE`가 그대로 실행됩니다.

그래서 에이전트에게는 **`SELECT`만 할 수 있는 별도 계정**을 줍니다. 두 계정을 견줘 보면 차이가 분명합니다.

|                              | `sa` (앱 기본 계정)              | `reader` (에이전트 계정)          |
| ---------------------------- | --------------------------- | --------------------------- |
| 누가 쓰나                        | Spring Boot (표 만들기, 데이터 넣기) | **에이전트만**                   |
| 할 수 있는 것                     | 전부 (관리자)                    | 4개 표 `SELECT`만              |
| `customer_contacts`          | 읽기, 쓰기                       | **권한 없음**                   |
| 설정 바꾸기 (`SET …`, `SHUTDOWN`) | 됩니다                          | `Admin rights are required` |
| 모델 SQL이 뚫고 들어오면              | DB가 망가집니다                    | DB가 거절합니다                    |

리눅스를 써 봤다면 익숙한 생각입니다. 웹 서버를 `root`로 띄우지 않고 `www-data` 같은 권한 낮은 사용자로 띄웁니다. 웹 서버가 뚫려도 그 사용자가 할 수 있는 만큼만 피해가 납니다. 이렇게 **꼭 필요한 권한만 주는 것**을 최소 권한 원칙이라고 합니다.

> [!summary] 이 절에서 기억할 것
> 모델이 쓴 SQL은 관리자 계정(`sa`)으로 돌리지 않습니다. 읽기만 되는 `reader` 계정으로 돌립니다.
> 우리 검사 코드가 무언가를 놓쳐도, 권한이 없는 일은 DB가 거절합니다.

### 3-3. reader 계정으로 붙는 JdbcTemplate

이제 자바 코드에서 `reader` 계정으로 DB에 붙는 길을 만듭니다. 쿼리를 돌리는 도구는 Spring의 `JdbcTemplate`입니다. 이걸 `reader` 계정으로 하나 만들어 빈으로 등록합니다.

> 새 파일 `ShopDbConfig.java`. 줄 수와 시간 한도는 실습 2의 4-4에서 더합니다. 지금은 연결만 만듭니다.

```java
package com.brunosong.springai.sql;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.datasource.DriverManagerDataSource;

/** 에이전트가 쓰는 읽기 전용 연결. 앱의 기본 DataSource(sa)와 따로 만든다. */
@Configuration
public class ShopDbConfig {

    @Bean
    public JdbcTemplate readerJdbc(@Value("${shop.reader.url}") String url,
                                   @Value("${shop.reader.username}") String username,
                                   @Value("${shop.reader.password}") String password) {
        DriverManagerDataSource ds = new DriverManagerDataSource(url, username, password);
        return new JdbcTemplate(ds);
    }
}
```

#### 코드 읽기

짧은 코드지만 왜 이렇게 썼는지 궁금한 곳이 몇 군데 있습니다.

첫째, `DataSource`(DB 연결을 내주는 객체)를 빈으로 만들지 않았습니다. `JdbcTemplate`만 빈으로 만들고, `DataSource`는 그 안에 숨겼습니다.

```java
        DriverManagerDataSource ds = new DriverManagerDataSource(url, username, password);
        return new JdbcTemplate(ds);
```

이렇게 한 데는 이유가 있습니다. Spring Boot는 `DataSource` 빈이 없을 때만 yaml의 `spring.datasource`로 기본 연결(`sa`)을 만들어 줍니다. 우리가 `DataSource` 빈을 하나 만들면 Boot는 "아, 직접 만들었구나" 하고 기본 연결을 만들지 않습니다. 그러면 `schema.sql`을 돌릴 관리자 연결이 사라집니다. 표도 `reader` 계정도 만들어지지 않습니다.

둘째, 빈 이름이 `readerJdbc`입니다. Boot도 `sa` 연결로 기본 `JdbcTemplate`을 하나 만듭니다. 그래서 `JdbcTemplate`이 두 개가 됩니다. 이 연결을 쓰는 곳에서는 `@Qualifier("readerJdbc")`로 **반드시 골라야** 합니다. 빼먹으면 어느 쪽이 들어올지 헷갈립니다. 다음 절의 `SchemaReader`에서 실제로 이렇게 씁니다.

셋째, `DriverManagerDataSource`는 쿼리마다 새 연결을 엽니다. 연결을 모아 두고 돌려 쓰는 연결 풀(Hikari 같은 것)이 없어서 느립니다. 그래도 실습에는 충분합니다. 운영이라면 `reader`용 풀을 따로 만듭니다.

넷째, yaml의 `shop.reader.url`에 `;DB_CLOSE_DELAY=-1`이 없었습니다. 일부러 뺐습니다. H2는 URL 뒤에 붙은 설정을 연결하자마자 실행하는데, 이 설정은 관리자만 바꿀 수 있습니다. `reader`로 붙으면 연결부터 실패합니다. 이건 해 보기 1에서 직접 봅니다.

한도(`setMaxRows`, `setQueryTimeout`)가 아직 없다는 것도 눈여겨봅니다. 한도 숫자는 실습 2의 `SqlRunner`가 정합니다. 그 클래스가 아직 없으니, 4-4에서 이 메서드에 두 줄을 더합니다.

> [!summary] 이 절에서 기억할 것
> `reader` 계정 연결은 `readerJdbc`라는 이름의 `JdbcTemplate` 빈 하나로 만듭니다. `DataSource` 빈을 만들면 Boot의 기본 연결이 사라지니 만들지 않습니다.
> 쓰는 곳에서는 `@Qualifier("readerJdbc")`로 골라 받습니다.

### 3-4. 표 설명 읽기

3-1에서 DB에 표 설명을 적어 두었습니다. 이제 그 설명을 꺼내 모델이 읽기 좋은 글로 만들 차례입니다.

설명은 어디에 있을까요? H2는 `COMMENT`로 적은 설명을 `INFORMATION_SCHEMA`라는 특별한 영역에 담아 둡니다. DB가 자기 자신에 대한 정보(어떤 표가 있고, 열은 무엇인지)를 모아 둔 곳입니다. 표 설명은 `INFORMATION_SCHEMA.TABLES`의 `REMARKS` 열에, 열 설명은 `INFORMATION_SCHEMA.COLUMNS`의 `REMARKS` 열에 있습니다.

그런데 설명을 꺼내기 전에 정해 둘 것이 하나 있습니다. **모델에게 보여 줘도 되는 표가 무엇인가**입니다. 이 목록은 지금 설명을 꺼낼 때도 쓰고, 실습 2에서 SQL을 검사할 때도 씁니다. 두 군데에 따로 적으면 언젠가 어긋납니다. 그래서 한 곳에 적어 두고 둘 다 거기서 가져다 씁니다. 그 한 곳이 `SqlGuard`입니다.

두 파일을 이 순서로 만듭니다.

**① `SqlGuard` 1단계: 허락한 표 목록**

> 새 파일 `SqlGuard.java`. 지금은 허락한 표 목록과 표 이름을 다듬는 메서드만 있습니다. 실습 2의 4-2에서 이 클래스에 검사 코드를 더해 완성합니다.

```java
package com.brunosong.springai.sql;

import java.util.Locale;
import java.util.Set;

/** 모델에게 허락한 표. 실습 2에서 SQL 검사(check)를 더한다 */
public class SqlGuard {

    public static final Set<String> ALLOWED_TABLES = Set.of("customers", "products", "orders", "order_items");

    /** PUBLIC.ORDERS, "orders" → orders */
    static String bareName(String name) {
        String n = name.replace("\"", "").replace("`", "");
        int dot = n.lastIndexOf('.');
        if (dot >= 0) n = n.substring(dot + 1);
        return n.toLowerCase(Locale.ROOT);
    }
}
```

`ALLOWED_TABLES`에 `customer_contacts`가 **없습니다.** 이 목록 밖의 표는 모델에게 보여 주지도 않고, 실행하지도 않습니다.

`bareName`은 표 이름의 모양을 `orders`처럼 맞춥니다. 모델은 같은 표를 `PUBLIC.ORDERS`, `"orders"`, `Orders`처럼 여러 모양으로 씁니다. 따옴표를 벗기고, 점 앞의 스키마 이름을 떼고, 소문자로 바꾸면 모두 `orders`가 됩니다.

이 클래스에는 아직 `@Component`가 없습니다. 지금은 `static` 멤버만 있으니 빈일 필요가 없습니다. 4-2에서 인스턴스 메서드 `check()`를 더할 때 붙입니다.

**② `SchemaReader`**

> 새 파일 `SchemaReader.java`

```java
package com.brunosong.springai.sql;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Locale;
import java.util.Map;

/** DB 에서 표와 열 설명을 읽어 모델이 읽기 좋은 글로 만든다 */
@Component
public class SchemaReader {

    private final JdbcTemplate jdbc;

    public SchemaReader(@Qualifier("readerJdbc") JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    /** 허락한 표 이름과 설명 */
    public String listTables() {
        List<Map<String, Object>> rows = jdbc.queryForList("""
                SELECT LOWER(TABLE_NAME) AS name, REMARKS AS remarks
                FROM INFORMATION_SCHEMA.TABLES
                WHERE TABLE_SCHEMA = 'PUBLIC' ORDER BY TABLE_NAME""");
        StringBuilder sb = new StringBuilder();
        for (Map<String, Object> r : rows) {
            String name = (String) r.get("name");
            if (!SqlGuard.ALLOWED_TABLES.contains(name)) continue;    // 권한과 별개로 한 번 더 거른다
            sb.append("- ").append(name);
            if (r.get("remarks") != null) sb.append(" : ").append(r.get("remarks"));
            sb.append('\n');
        }
        return sb.toString();
    }

    /** 표 하나의 열: 이름, 타입, 설명 */
    public String describe(String table) {
        String name = SqlGuard.bareName(table);
        if (!SqlGuard.ALLOWED_TABLES.contains(name)) {
            return "없는 표다: " + table + " — listTables 결과의 이름을 그대로 넣어라.";
        }
        List<Map<String, Object>> cols = jdbc.queryForList("""
                SELECT LOWER(COLUMN_NAME) AS name, DATA_TYPE AS type, REMARKS AS remarks
                FROM INFORMATION_SCHEMA.COLUMNS
                WHERE TABLE_SCHEMA = 'PUBLIC' AND TABLE_NAME = ?
                ORDER BY ORDINAL_POSITION""", name.toUpperCase(Locale.ROOT));
        StringBuilder sb = new StringBuilder("표 " + name + "\n");
        for (Map<String, Object> c : cols) {
            sb.append("- ").append(c.get("name")).append(" ").append(c.get("type"));
            if (c.get("remarks") != null) sb.append(" : ").append(c.get("remarks"));
            sb.append('\n');
        }
        return sb.toString();
    }

    /** 허락한 표 전부의 설명 (실습 3: 한 번에 프롬프트에 넣기) */
    public String describeAll() {
        StringBuilder sb = new StringBuilder();
        SqlGuard.ALLOWED_TABLES.stream().sorted().forEach(t -> sb.append(describe(t)).append('\n'));
        return sb.toString();
    }
}
```

메서드는 세 개입니다. `listTables`는 표 목록을, `describe`는 표 하나의 열을, `describeAll`은 허락한 표 전부의 열을 글로 만듭니다. `describeAll`은 실습 3에서 스키마 전체를 프롬프트에 한꺼번에 넣을 때 씁니다.

#### 코드 읽기

가장 먼저 눈에 띄는 것은 대소문자를 오가는 코드입니다.

```java
SELECT LOWER(TABLE_NAME) AS name, REMARKS AS remarks
ORDER BY ORDINAL_POSITION""", name.toUpperCase(Locale.ROOT));
```

H2는 이름을 **대문자로 저장합니다.** `CREATE TABLE customers`라고 써도 `INFORMATION_SCHEMA`에는 `CUSTOMERS`로 들어 있습니다. 그래서 꺼낼 때는 `LOWER(...)`로 소문자로 바꾸고, 찾을 때는 `toUpperCase`로 대문자로 바꿔서 넘깁니다. MySQL이나 PostgreSQL은 이 규칙이 또 다릅니다. DB를 바꾸면 여기를 먼저 봅니다.

다음은 `listTables` 안의 이 한 줄입니다.

```java
            if (!SqlGuard.ALLOWED_TABLES.contains(name)) continue;    // 권한과 별개로 한 번 더 거른다
```

여기서 궁금해집니다. `reader` 계정에는 `customer_contacts` 권한이 없습니다. 그런데 왜 코드에서 한 번 더 걸러야 할까요? 놀랍게도 `reader`는 그 표를 **읽을 수는 없지만 이름은 볼 수 있습니다.** `INFORMATION_SCHEMA.TABLES`를 `reader`로 조회하면 `CUSTOMER_CONTACTS`가 그대로 나옵니다. 해 보기 2에서 직접 확인합니다.

이름만 보여도 모델은 그 표로 쿼리를 쓰려고 할 것입니다. 그러면 권한 오류를 받고 헤매며 시간을 버립니다. **보여 주지 않으면 쓰려고 하지도 않습니다.** 그래서 코드가 허락한 표로 다시 거릅니다.

`describe`도 허락한 표만 받습니다. 표 이름은 모델이 넘겨주는 입력이기 때문입니다.

```java
            return "없는 표다: " + table + " — listTables 결과의 이름을 그대로 넣어라.";
```

거절할 때 "없다"로 끝내지 않고 **다음에 무엇을 하라**까지 적었습니다. 이 글을 읽는 건 사람이 아니라 모델입니다. "안 된다"만 주면 모델은 같은 실수를 반복합니다. "이렇게 해라"를 같이 주면 다음 바퀴에 고칩니다. 이 장 내내 쓰는 버릇입니다.

마지막으로 표 이름을 SQL에 넘기는 방식을 봅니다. `TABLE_NAME = ?` 자리에 값을 끼워 넣습니다. 문자열을 이어 붙여 SQL을 만들지 않았습니다. 모델이 준 값을 SQL 글자에 그대로 붙이는 것, 그게 바로 SQL 인젝션입니다.

> [!summary] 이 절에서 기억할 것
> 허락한 표 목록은 `SqlGuard.ALLOWED_TABLES` 한 곳에 적고, 설명 읽기와 SQL 검사가 같이 씁니다.
> DB 권한은 데이터를 막지만 표 이름까지 숨기지는 않습니다. 그래서 모델에게 보여 주는 목록은 코드가 한 번 더 거릅니다.
> 모델에게 돌려주는 거절 글에는 다음에 할 행동을 적습니다.

### 3-5. 컨트롤러

만든 것을 눈으로 확인할 창구를 엽니다. `/sql/schema`를 부르면 모델이 보게 될 표 목록과 열 설명이 그대로 나옵니다.

> 새 파일 `SqlController.java`. 실습 2의 4-5에서 `/sql/run`을 더합니다.

```java
package com.brunosong.springai.sql;

import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@Slf4j
@RestController
@RequestMapping("/sql")
public class SqlController {

    private final SchemaReader schema;

    public SqlController(SchemaReader schema) {
        this.schema = schema;
    }

    // ---------- 실습 1: 스키마 보기 ----------
    @GetMapping("/schema")
    public String schema() {
        return schema.listTables() + "\n" + schema.describeAll();
    }
}
```

### 실습 1 여기까지 확인

```
src/main/resources/sql/schema.sql
src/main/resources/sql/data.sql
src/main/java/com/brunosong/springai/sql/
├── ShopDbConfig.java     ← 한도 없음
├── SqlGuard.java         ← 1단계: ALLOWED_TABLES, bareName
├── SchemaReader.java
└── SqlController.java    ← /sql/schema
```

- `build.gradle`에 `spring-boot-starter-jdbc`, `h2`가 있습니다. (`jsqlparser`는 아직 없어도 됩니다.)
- `application.yaml`에 `spring.datasource`, `spring.sql.init`, `shop.reader`가 있습니다.
- 앱이 뜹니다. 뜨지 않으면 로그의 첫 오류를 봅니다. `No suitable driver`라면 `h2` 의존성을, `Table "CUSTOMERS" already exists`나 `not found`라면 `schema.sql` 위치(`spring.sql.init.schema-locations`)를 확인합니다.

### 해 보기

직접 불러 봅니다.

```
GET /sql/schema
```

실제 결과는 이렇습니다.

```
- customers : 고객
- orders : 주문
- order_items : 주문에 담긴 상품 (한 주문에 여러 줄)
- products : 상품

표 customers
- id BIGINT
- name CHARACTER VARYING
- city CHARACTER VARYING : 사는 도시 (서울, 부산, 대구, 광주)
- joined_at DATE : 가입일

표 order_items
- order_id BIGINT
- product_id BIGINT
- quantity INTEGER
- unit_price INTEGER : 주문할 때의 개당 가격 (원). 할인 때문에 products.price 와 다를 수 있다

표 orders
- id BIGINT
- customer_id BIGINT
- status CHARACTER VARYING : 주문 상태 코드: PAID(결제 완료), SHIPPED(배송 중), DELIVERED(배송 완료), CANCELLED(취소)
- ordered_at DATE : 주문일

표 products
- id BIGINT
- name CHARACTER VARYING
- category CHARACTER VARYING : 분류 (노트북, 모니터, 키보드, 마우스)
- price INTEGER : 정가 (원)
```

목록에 `customer_contacts`가 **없습니다.** 이 글이 모델이 보게 될 세상의 전부입니다.

이제 일부러 망가뜨려 보며 배웁니다.

1. `shop.reader.url`을 `jdbc:h2:mem:shop;DB_CLOSE_DELAY=-1`로 바꾸고 `/sql/schema`를 불러 봅니다. 무슨 오류가 나나요? 왜?
2. `listTables`의 `if (!SqlGuard.ALLOWED_TABLES.contains(name)) continue;`를 잠깐 주석 처리합니다. `customer_contacts`가 보이나요? reader는 그 표를 못 읽는데 왜 이름은 보일까요?
3. `schema.sql`의 `COMMENT ON COLUMN orders.status ...` 줄을 지우고 다시 띄웁니다. `/sql/schema`에서 무엇이 사라지나요? 18-2 실습 3에서 이 상태로 "취소된 주문은 몇 건이야?"를 물어볼 것입니다.

### 하는 법과 답

> 먼저 직접 해 보고 펼칩니다. 제목 끝의 (확인)은 이 문서를 만들면서 **실제로 돌려 본 것**, (예상)은 소스와 원리로 **예상한 것**입니다.

> [!example]- 1. reader URL에 DB_CLOSE_DELAY를 붙이면 (확인)
> **하는 법**: `application.yaml`의 `shop.reader.url`을 `jdbc:h2:mem:shop;DB_CLOSE_DELAY=-1`로 바꾸고 앱을 다시 띄웁니다. `/sql/schema`를 부릅니다.
>
> **실제 결과**: 500 에러. 로그는 이렇습니다.
>
> ```
> CannotGetJdbcConnectionException: Failed to obtain JDBC Connection
> org.h2.jdbc.JdbcSQLNonTransientException: Admin rights are required for this operation; SQL statement:
> SET DB_CLOSE_DELAY -1 [90040-240]
> ```
>
> **답**: H2는 URL 뒤에 붙은 `;이름=값`을 **연결하자마자 `SET 이름 값`으로 실행합니다.** 로그 마지막 줄의 `SET DB_CLOSE_DELAY -1`이 바로 그것입니다. `DB_CLOSE_DELAY`는 DB 전체에 걸리는 설정이라 관리자만 바꿀 수 있습니다. reader는 관리자가 아니어서 연결부터 실패합니다.
>
> 이 문서를 만들면서 처음에 실제로 이렇게 썼다가 부딪혔습니다. 같은 DB라도 계정마다 URL이 다를 수 있다는 걸 보여 주는 예입니다. 그리고 **권한이 정말 걸려 있다는 증거**이기도 합니다. 확인했으면 원래 URL로 되돌립니다.

> [!example]- 2. 권한 없는 표의 이름은 보인다 (확인)
> **하는 법**: `listTables`의 거르는 줄을 주석 처리하고 `/sql/schema`를 부릅니다. (확인 후 되돌립니다.)
>
> **결과**: 목록에 `customer_contacts : 고객 연락처 (개인정보)`가 나옵니다. 실습 2 해 보기의 가드 없는 엔드포인트로 reader 계정에서 직접 조회해도 같습니다.
>
> ```
> SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA='PUBLIC'
> → ORDER_ITEMS, CUSTOMERS, PRODUCTS, ORDERS, CUSTOMER_CONTACTS
> ```
>
> 그런데 `SELECT * FROM customer_contacts`는 `Not enough rights for object "PUBLIC.CUSTOMER_CONTACTS"`로 막힙니다.
>
> **답**: DB 권한은 **데이터를 읽는 것**을 막습니다. **"이런 표가 있다"는 정보(메타데이터)**까지 숨기지는 않습니다. H2 2.4.240에서 확인했고, DB마다 다릅니다. 그러니 데이터는 안전합니다. 하지만 모델에게 목록을 그대로 주면 그 표로 쿼리를 쓰려다 권한 오류를 받고 헤맵니다. 표 이름 자체가 정보인 경우도 있습니다(`layoff_plan_2027` 같은 표를 떠올려 봅니다). 그래서 **모델에게 보여 주는 목록은 코드가 허락한 표로 다시 거릅니다.**

> [!example]- 3. 열 설명을 지우면 (예상)
> **하는 법**: `schema.sql`에서 `COMMENT ON COLUMN orders.status ...` 줄을 지우고 앱을 다시 띄운 뒤 `/sql/schema`를 봅니다.
>
> **답**: `orders` 표에서 `- status CHARACTER VARYING` 뒤의 설명이 사라집니다. 모델이 알 수 있는 건 **"status라는 글자 열이 있다"**뿐입니다. 값이 `'CANCELLED'`인지 `'취소'`인지 `'C'`인지 알 길이 없습니다. 18-2 실습 3 해 보기에서 이 상태로 모델에게 물어봅니다. 다 보고 나면 되돌립니다.

---

## 4. 실습 2: SQL 검사와 한도

실습 1에서 DB와 읽기 전용 계정을 만들었습니다. 이제 SQL을 실제로 실행하는 길을 냅니다. 다만 아무 SQL이나 실행하지 않습니다. 실행하기 전에 **검사**하고, 실행할 때는 **한도**를 겁니다.

### 4-0. 글자로 검사하면 왜 안 되나

"SELECT만 허락한다"를 코드로 쓰라고 하면, 가장 먼저 떠오르는 건 아마 이런 코드일 것입니다.

```java
if (!sql.trim().toUpperCase().startsWith("SELECT")) throw ...;
```

앞뒤 공백을 지우고, 대문자로 바꾸고, `SELECT`로 시작하는지 봅니다. 그럴듯합니다. 그런데 이 검사를 뚫는 SQL은 얼마든지 있습니다. 하나씩 넣어 봅니다.

| SQL                                                                            | `startsWith("SELECT")` | 실제로는                                             |
| ------------------------------------------------------------------------------ | ---------------------- | ------------------------------------------------ |
| `SELECT 1; DROP TABLE orders`                                                  | 통과                     | **문장 두 개.** 두 번째가 표를 지웁니다                         |
| `SELECT * FROM customer_contacts`                                              | 통과                     | SELECT지만 **비밀 표**                                |
| `SELECT * FROM orders WHERE id IN (SELECT customer_id FROM customer_contacts)` | 통과                     | 비밀 표가 **안쪽에** 숨어 있습니다                              |
| `/* 설명 */ DELETE FROM orders`                                                  | 막힘 (다행히)               | 그런데 `-- 설명\nSELECT …`처럼 주석이 앞에 있는 정상 SELECT도 막힙니다 |

첫 줄이 가장 무섭습니다. `SELECT`로 시작하니 통과하지만, `;` 뒤의 두 번째 문장이 표를 지웁니다. 두 번째와 세 번째 줄은 쓰기는 아니지만 비밀 표를 읽습니다. 네 번째 줄은 반대 방향의 문제입니다. 나쁜 SQL은 막았지만, 앞에 주석이 붙은 정상 SQL까지 막습니다.

결국 글자만 봐서는 **"문장이 몇 개인지", "어떤 표를 쓰는지"**를 알 수 없습니다. SQL을 제대로 검사하려면 SQL의 **문법을 읽어야** 합니다.

> [!summary] 이 절에서 기억할 것
> `startsWith("SELECT")` 같은 글자 검사는 문장 개수도, 안쪽에 숨은 표도 알지 못합니다. SQL은 문법으로 읽어서 검사합니다.

### 4-1. JSqlParser가 뭔가

SQL의 문법을 읽어 주는 라이브러리가 JSqlParser입니다. SQL 글자를 받아서 **자바 객체로 된 나무 구조**로 바꿔 줍니다. 컴파일러가 자바 코드를 읽고 구조를 파악하듯이, SQL을 읽고 구조를 파악합니다.

> 의존성: `implementation 'com.github.jsqlparser:jsqlparser:5.4'`. 맨 위 **시작 전에**에서 안 넣었으면 지금 `build.gradle`에 더하고 Gradle 새로고침.

예를 들어 봅니다. 고객과 주문을 조인하는 SQL 한 줄을 넣으면 이런 나무가 나옵니다.

```
"SELECT c.name FROM customers c JOIN orders o ON o.customer_id = c.id WHERE o.status = 'CANCELLED'"
        │  CCJSqlParserUtil.parseStatements(...)
        ▼
Statements (1개)
 └─ Select
     └─ PlainSelect
         ├─ selectItems: [c.name]
         ├─ fromItem:    Table(customers, 별칭 c)
         ├─ joins:       [Table(orders, 별칭 o) ON ...]
         └─ where:       EqualsTo(o.status, 'CANCELLED')
        │  new TablesNamesFinder<>().getTables(statement)
        ▼
{customers, orders}
```

맨 위에 `Statements (1개)`가 있습니다. 문장이 몇 개인지 바로 압니다. 그 아래 `Select`가 있습니다. 이 문장이 조회라는 걸 압니다. 그리고 나무를 훑어 쓰이는 표를 모으면 `{customers, orders}`가 나옵니다. 4-0에서 글자 검사가 못 하던 세 가지를 다 할 수 있게 됐습니다.

글자 검사와 나란히 놓으면 차이가 분명합니다.

| 하고 싶은 것                                | 글자로                              | JSqlParser로                                 |
| -------------------------------------- | -------------------------------- | ------------------------------------------- |
| 문장이 몇 개인가                              | `;`을 센다 → 문자열 `'a;b'` 안의 `;`도 셉니다 | `statements.size()`                         |
| SELECT인가                               | `startsWith` → 주석이나 공백에 속습니다        | `statement instanceof Select`               |
| 어떤 표를 쓰나                               | 정규식 → 서브쿼리, 조인, 별칭에서 놓칩니다           | `TablesNamesFinder`: 서브쿼리, 조인, `WITH` 안쪽까지 |
| `WITH t AS (...) SELECT * FROM t`의 `t` | 표 이름으로 착각                        | CTE 이름은 빼고 **진짜 표만** 줍니다                     |

마지막 줄의 CTE(공통 테이블 식)는 `WITH t AS (...)`로 쿼리 안에서 잠깐 이름 붙인 임시 결과입니다. `t`는 진짜 표가 아닙니다. JSqlParser는 이걸 구분해서 `t`는 빼고 괄호 안에서 실제로 쓴 표만 돌려줍니다.

이 장에서 쓰는 JSqlParser 코드는 딱 세 가지입니다. `CCJSqlParserUtil.parseStatements(sql)`은 글자를 `Statements`로 바꿉니다. 문법이 틀리면 `JSQLParserException`을 던집니다. `st instanceof Select`는 그 문장이 조회인지(`Insert`, `Delete`, `Drop` 같은 것이 아닌지) 봅니다. `new TablesNamesFinder<>().getTables(st)`는 그 문장이 쓰는 표 이름을 모아 줍니다. 5.x 버전에서는 제네릭 클래스라서 `<>`를 붙입니다.

물론 JSqlParser도 만능은 아닙니다. 알아 둘 한계가 셋 있습니다.

첫째, **표가 아닌 데이터 원천은 놓칩니다.** H2의 `SYSTEM_RANGE(1, 100)`처럼 표를 만들어 내는 함수가 있습니다. 이건 `FROM` 자리에 오지만 "표"가 아니라서 `getTables`에 나오지 않습니다. 해 보기 3에서 직접 봅니다.

둘째, **DB마다 문법이 다릅니다.** JSqlParser는 여러 DB의 문법을 꽤 넓게 받아 주지만, 어떤 DB 전용 문법은 읽지 못해서 정상 SQL을 거절할 수 있습니다. 이건 괜찮습니다. 안전한 쪽으로 실패한 것입니다. 모델에게 거절 이유를 돌려주면 다른 모양으로 다시 씁니다.

셋째, 그래서 **검사기는 마지막 방어선이 아닙니다.** 실습 1의 DB 권한과 4-4의 한도를 같이 둡니다.

> [!summary] 이 절에서 기억할 것
> JSqlParser는 SQL을 나무 구조로 읽습니다. 문장 개수, SELECT 여부, 쓰는 표(서브쿼리와 `WITH` 안쪽까지)를 정확히 알 수 있습니다.
> 표가 아닌 함수(`SYSTEM_RANGE`)는 놓칩니다. 그래서 검사기 하나에 기대지 않습니다.

### 4-2. SqlGuard 2단계: 검사 더하기

이제 실습 1에서 만든 `SqlGuard`에 검사 코드를 더합니다. 검사는 세 가지입니다. **문장은 하나만, SELECT만, 허락한 표만.**

> 실습 1에서 만든 `SqlGuard.java`에 더합니다. `ALLOWED_TABLES`, `bareName`은 그대로 둡니다.

**① 클래스 위에 `@Component`를 붙입니다.** 이제 `check()`라는 인스턴스 메서드가 생기니, 빈으로 만들어 4-3의 `SqlRunner`가 주입받게 합니다.

```java
@Component
public class SqlGuard {
```

**② import를 더합니다.**

```java
import net.sf.jsqlparser.JSQLParserException;
import net.sf.jsqlparser.parser.CCJSqlParserUtil;
import net.sf.jsqlparser.statement.Statement;
import net.sf.jsqlparser.statement.Statements;
import net.sf.jsqlparser.statement.select.Select;
import net.sf.jsqlparser.util.TablesNamesFinder;
import org.springframework.stereotype.Component;

import java.util.stream.Collectors;
```

**③ `ALLOWED_TABLES` 아래에 `Rejected`, `check()`, `firstLine()`을 더합니다.**

```java
    public static class Rejected extends RuntimeException {
        public Rejected(String message) { super(message); }
    }

    /** 통과하면 그대로, 아니면 Rejected */
    public String check(String sql) {
        if (sql == null || sql.isBlank()) throw new Rejected("SQL 이 비어 있다");

        Statements statements;
        try {
            statements = CCJSqlParserUtil.parseStatements(sql);
        } catch (JSQLParserException e) {
            throw new Rejected("SQL 을 읽을 수 없다: " + firstLine(e.getMessage()));
        }
        if (statements.size() != 1) {
            throw new Rejected("문장은 하나만 된다 (지금 " + statements.size() + "개)");
        }
        Statement st = statements.get(0);
        if (!(st instanceof Select)) {
            throw new Rejected("SELECT 만 된다 (지금 " + st.getClass().getSimpleName() + ")");
        }

        Set<String> tables = new TablesNamesFinder<>().getTables(st).stream()
                .map(SqlGuard::bareName)
                .collect(Collectors.toSet());
        Set<String> notAllowed = tables.stream()
                .filter(t -> !ALLOWED_TABLES.contains(t))
                .collect(Collectors.toSet());
        if (!notAllowed.isEmpty()) {
            throw new Rejected("허락되지 않은 표: " + notAllowed + " (쓸 수 있는 표: " + ALLOWED_TABLES + ")");
        }
        return sql.strip();
    }

    private static String firstLine(String s) {
        if (s == null) return "";
        int nl = s.indexOf('\n');
        return nl < 0 ? s : s.substring(0, nl);
    }
```

> [!example]- 다 더한 SqlGuard 전체 (맞게 했나 비교용)
> ```java
> package com.brunosong.springai.sql;
>
> import net.sf.jsqlparser.JSQLParserException;
> import net.sf.jsqlparser.parser.CCJSqlParserUtil;
> import net.sf.jsqlparser.statement.Statement;
> import net.sf.jsqlparser.statement.Statements;
> import net.sf.jsqlparser.statement.select.Select;
> import net.sf.jsqlparser.util.TablesNamesFinder;
> import org.springframework.stereotype.Component;
>
> import java.util.Locale;
> import java.util.Set;
> import java.util.stream.Collectors;
>
> /** 모델이 만든 SQL 을 실행하기 전에 검사한다: 문장 하나, SELECT 만, 허락한 표만 */
> @Component
> public class SqlGuard {
>
>     public static final Set<String> ALLOWED_TABLES = Set.of("customers", "products", "orders", "order_items");
>
>     public static class Rejected extends RuntimeException {
>         public Rejected(String message) { super(message); }
>     }
>
>     /** 통과하면 그대로, 아니면 Rejected */
>     public String check(String sql) {
>         if (sql == null || sql.isBlank()) throw new Rejected("SQL 이 비어 있다");
>
>         Statements statements;
>         try {
>             statements = CCJSqlParserUtil.parseStatements(sql);
>         } catch (JSQLParserException e) {
>             throw new Rejected("SQL 을 읽을 수 없다: " + firstLine(e.getMessage()));
>         }
>         if (statements.size() != 1) {
>             throw new Rejected("문장은 하나만 된다 (지금 " + statements.size() + "개)");
>         }
>         Statement st = statements.get(0);
>         if (!(st instanceof Select)) {
>             throw new Rejected("SELECT 만 된다 (지금 " + st.getClass().getSimpleName() + ")");
>         }
>
>         Set<String> tables = new TablesNamesFinder<>().getTables(st).stream()
>                 .map(SqlGuard::bareName)
>                 .collect(Collectors.toSet());
>         Set<String> notAllowed = tables.stream()
>                 .filter(t -> !ALLOWED_TABLES.contains(t))
>                 .collect(Collectors.toSet());
>         if (!notAllowed.isEmpty()) {
>             throw new Rejected("허락되지 않은 표: " + notAllowed + " (쓸 수 있는 표: " + ALLOWED_TABLES + ")");
>         }
>         return sql.strip();
>     }
>
>     /** PUBLIC.ORDERS, "orders" → orders */
>     static String bareName(String name) {
>         String n = name.replace("\"", "").replace("`", "");
>         int dot = n.lastIndexOf('.');
>         if (dot >= 0) n = n.substring(dot + 1);
>         return n.toLowerCase(Locale.ROOT);
>     }
>
>     private static String firstLine(String s) {
>         if (s == null) return "";
>         int nl = s.indexOf('\n');
>         return nl < 0 ? s : s.substring(0, nl);
>     }
> }
> ```

`check()`를 위에서 아래로 읽으면 검사 순서가 그대로 보입니다. 비어 있으면 거절합니다. 문법으로 읽지 못하면 거절합니다. 문장이 하나가 아니면 거절합니다. SELECT가 아니면 거절합니다. 허락하지 않은 표가 있으면 거절합니다. 다 통과하면 앞뒤 공백을 다듬은 SQL을 돌려줍니다.

```mermaid
flowchart TD
    S(["SQL 글자"]) --> E{"비어 있나?"}
    E -- 예 --> X(["Rejected"])
    E -- 아니오 --> P{"parseStatements<br>읽을 수 있나?"}
    P -- 아니오 --> X
    P -- 예 --> N{"문장이 1개인가?"}
    N -- 아니오 --> X
    N -- 예 --> SEL{"Select인가?"}
    SEL -- 아니오 --> X
    SEL -- 예 --> T{"쓰는 표가 모두<br>ALLOWED_TABLES 안에?"}
    T -- 아니오 --> X
    T -- 예 --> OK(["sql.strip() 돌려줌"])

    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    classDef bad fill:#fee2e2,stroke:#ef4444,color:#111
    class E,P,N,SEL,T code
    class X bad
```

#### 코드 읽기

먼저 SQL을 읽는 메서드 이름을 봅니다. `parseStatements`, 복수형입니다.

```java
statements = CCJSqlParserUtil.parseStatements(sql);
```

단수형 `parse`도 있습니다. 그런데 `parse`는 첫 문장만 읽고 뒤를 무시할 수 있습니다. `SELECT 1; DROP TABLE orders`를 넣으면 `SELECT 1`만 보고 통과시킬 수 있다는 말입니다. 그래서 전부 읽어서 **개수를 셉니다.**

다음은 SELECT인지 보는 줄입니다.

```java
if (!(st instanceof Select)) {
```

`Select` 하나로 여러 모양의 조회를 다 받습니다. 보통 SELECT(`PlainSelect`), `UNION`으로 이은 것(`SetOperationList`), `WITH … SELECT`가 모두 `Select`입니다.

표 이름을 비교하기 전에 `bareName`으로 모양을 맞추는 것도 중요합니다.

```java
Set<String> tables = new TablesNamesFinder<>().getTables(st).stream()
		.map(SqlGuard::bareName)
```

이 줄이 없다고 해 봅니다. 누군가 `"CUSTOMER_CONTACTS"`처럼 따옴표와 대문자를 붙여 쓰면, 목록의 `customer_contacts`와 글자가 달라서 "허락하지 않은 표"로 걸리지 않습니다. 검사를 빠져나가는 것입니다. **비교하기 전에 모양부터 맞춥니다.**

거절 메시지에도 정성을 들였습니다.

```java
throw new Rejected("허락되지 않은 표: " + notAllowed + " (쓸 수 있는 표: " + ALLOWED_TABLES + ")");
```

이 메시지도 결국 모델이 읽습니다. "안 된다"만 주면 모델은 비슷한 실수를 되풀이합니다. 쓸 수 있는 표를 같이 알려 주면 바로 고칩니다.

마지막으로 `Rejected`라는 예외를 따로 만든 이유입니다. SQL이 실패하는 길은 두 가지입니다. 우리 검사기가 막는 경우, 그리고 DB가 실행하다 오류를 내는 경우(없는 열 이름 같은 것)입니다. 둘을 구분해야 "누가 막았나"를 다르게 보여 줄 수 있습니다. 4-5의 컨트롤러가 이 구분을 씁니다.

하나 덧붙이면, 허락한 표가 **코드에** 적혀 있다는 점은 약점이기도 합니다. `schema.sql`의 `GRANT`와 같은 내용을 두 번 적은 셈입니다. 한쪽만 바꾸면 어긋납니다. 운영이라면 한 곳(설정)에서 읽게 만듭니다.

> [!summary] 이 절에서 기억할 것
> `SqlGuard.check()`는 문장 하나, SELECT만, 허락한 표만을 검사합니다. 통과하지 못하면 `Rejected`를 던집니다.
> 표 이름은 `bareName`으로 모양을 맞춘 뒤 비교합니다. 거절 메시지에는 쓸 수 있는 표를 같이 적습니다.

### 4-3. 실행하고 결과 담기

검사기가 생겼으니 이제 실행할 차례입니다. 실행기 `SqlRunner`는 세 가지 일을 순서대로 합니다. **검사하고, reader 계정으로 실행하고, 결과가 너무 길면 자릅니다.** 결과는 `QueryResult`에 담습니다.

> 새 파일 두 개 `QueryResult.java`, `SqlRunner.java`. 둘은 서로를 씁니다. `QueryResult`가 `SqlRunner.MAX_ROWS`를, `SqlRunner`가 `QueryResult`를 씁니다. 그래서 하나만 만들면 빨간 줄이 생기고, **둘 다 만들면 사라집니다.**

```java
package com.brunosong.springai.sql;

import java.util.List;

/** 쿼리 결과: 열 이름, 줄들, 잘렸는지 */
public record QueryResult(String sql, List<String> columns, List<List<Object>> rows, boolean truncated) {

    /** 모델에게 보여 줄 표 모양 글 */
    public String toText() {
        StringBuilder sb = new StringBuilder();
        sb.append(String.join(" | ", columns)).append('\n');
        for (List<Object> row : rows) {
            sb.append(String.join(" | ", row.stream().map(String::valueOf).toList())).append('\n');
        }
        sb.append("(").append(rows.size()).append("줄");
        if (truncated) sb.append(", 더 있지만 ").append(SqlRunner.MAX_ROWS).append("줄에서 잘랐다");
        sb.append(")");
        if (rows.isEmpty()) {
            sb.append("\n0줄이다. WHERE 의 값이 DB 에 저장된 값과 다를 수 있다 (예: '취소' 와 'CANCELLED'). "
                    + "describeTable 설명이나 SELECT DISTINCT 로 실제 값을 확인하라.");
        }
        return sb.toString();
    }
}
```

```java
package com.brunosong.springai.sql;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Component;

import java.sql.ResultSetMetaData;
import java.util.ArrayList;
import java.util.List;

/** 검사 → 읽기 전용 계정으로 실행 → 줄 수 자르기 */
@Component
public class SqlRunner {

    public static final int MAX_ROWS = 50;

    private final SqlGuard guard;
    private final JdbcTemplate jdbc;

    public SqlRunner(SqlGuard guard, @Qualifier("readerJdbc") JdbcTemplate jdbc) {
        this.guard = guard;
        this.jdbc = jdbc;
    }

    public QueryResult run(String sql) {
        String checked = guard.check(sql);
        return jdbc.query(checked, rs -> {
            ResultSetMetaData md = rs.getMetaData();
            List<String> columns = new ArrayList<>();
            for (int i = 1; i <= md.getColumnCount(); i++) columns.add(md.getColumnLabel(i).toLowerCase());

            List<List<Object>> rows = new ArrayList<>();
            boolean truncated = false;
            while (rs.next()) {
                if (rows.size() == MAX_ROWS) { truncated = true; break; }
                List<Object> row = new ArrayList<>();
                for (int i = 1; i <= md.getColumnCount(); i++) row.add(plain(rs.getObject(i)));
                rows.add(row);
            }
            return new QueryResult(checked, columns, rows, truncated);
        });
    }

    /** java.sql.Date 를 그대로 두면 JSON 에서 UTC 시각("2026-07-02T15:00:00Z")으로 바뀐다. 날짜로 바꿔 둔다 */
    private static Object plain(Object v) {
        if (v instanceof java.sql.Date d) return d.toLocalDate();
        if (v instanceof java.sql.Timestamp t) return t.toLocalDateTime();
        return v;
    }
}
```

#### 코드 읽기

`run()`의 첫 줄이 이 클래스의 약속입니다.

```java
        String checked = guard.check(sql);
```

어떤 SQL이든 실행하기 전에 반드시 검사기를 지납니다. 검사에 떨어지면 `Rejected`가 그대로 밖으로 나가고, DB에는 닿지도 않습니다.

결과를 읽는 방식도 눈여겨봅니다. `jdbc.query`에 람다 하나를 넘겼습니다.

```java
            while (rs.next()) {
                if (rows.size() == MAX_ROWS) { truncated = true; break; }
```

흔히 쓰는 `RowMapper`는 줄마다 한 번씩 불리고, 결과를 끝까지 다 읽습니다. 여기서는 `ResultSet`(DB가 돌려준 결과를 한 줄씩 꺼내는 커서)을 통째로 받아 **원하는 만큼만** 읽습니다. 50줄을 다 채운 상태에서 한 줄이 더 있으면 거기서 멈추고 `truncated = true`로 표시합니다. "결과가 더 있었다"는 사실을 잃지 않으려는 것입니다.

`plain()`은 작아 보이지만 실제로 부딪혀서 넣은 코드입니다.

```java
        if (v instanceof java.sql.Date d) return d.toLocalDate();
```

이게 없으면 주문일 `2026-07-03`이 JSON에서 `"2026-07-02T15:00:00.000Z"`로 나옵니다. 하루 전 날짜처럼 보입니다. `java.sql.Date`는 속으로는 "그날 0시(한국 시간)라는 순간"을 들고 있는데, JSON으로 바꿀 때 그 순간이 UTC 시각으로 찍히기 때문입니다. 모델이 이걸 보면 날짜를 틀리게 말합니다. `toLocalDate()`로 시간대 없는 날짜로 바꿔 두면 문제가 사라집니다. 해 보기 4에서 직접 봅니다.

열 이름은 `getColumnLabel`로 꺼냅니다. `SELECT COUNT(*) AS cnt`처럼 별칭이 있으면 별칭(`cnt`)을 줍니다. 비슷한 `getColumnName`은 원래 이름을 줍니다.

마지막으로 `QueryResult.toText()`를 봅니다. 결과를 `열 | 열` 모양의 짧은 글로 바꿉니다. 지금은 쓰는 곳이 없습니다. 실습 4에서 에이전트가 쿼리를 돌리면, 모델은 이 글을 읽게 됩니다. 그래서 0줄일 때 붙이는 힌트가 들어 있습니다.

```java
            sb.append("\n0줄이다. WHERE 의 값이 DB 에 저장된 값과 다를 수 있다 (예: '취소' 와 'CANCELLED'). "
```

0줄은 오류가 아닙니다. 그래서 모델은 "그런 주문은 없다"고 믿고 끝내기 쉽습니다. 하지만 실제로는 `'취소'`처럼 조건 값이 틀린 경우가 많습니다. 이 힌트가 모델에게 "값을 확인해 봐"라고 다음 행동을 알려 줍니다. 효과는 18-2에서 봅니다.

> [!summary] 이 절에서 기억할 것
> `SqlRunner.run()`은 검사 → reader 계정으로 실행 → 50줄에서 자르기를 합니다. 잘렸으면 `truncated`로 알립니다.
> 날짜는 `LocalDate`로 바꿔 시간대 때문에 하루가 밀리지 않게 합니다.
> `toText()`는 모델이 읽을 글입니다. 0줄이면 값을 확인하라는 힌트를 붙입니다.

### 4-4. 한도: 쓰기를 다 막아도 남는 위험

> [!important] 꼭 알고 가기: SELECT도 위험합니다
> 쓰기(DELETE, DROP)를 다 막아도 SELECT로 할 수 있는 나쁜 일이 남습니다.
> 1. **너무 많이 가져오기**: `SELECT * FROM 주문`(100만 줄) → 앱 메모리가 넘치고, 결과를 모델에게 주면 문맥이 넘치고 토큰 비용이 터집니다.
> 2. **너무 오래 돌기**: 큰 표끼리 교차 조인 → DB CPU를 잡아먹어서 **다른 사용자 요청까지 느려집니다.** 실제 서비스 DB라면 장애입니다.
> 3. **보면 안 되는 것 보기**: 실습 1의 권한과 허락한 표가 막습니다.
>
> 읽고 나서 답할 수 있어야 하는 것:
> 1. `setMaxRows`와 코드의 `MAX_ROWS` 자르기는 각각 무엇을 막나요?
> 2. 쿼리 시간 한도는 왜 모델 호출 시간 한도와 따로 필요한가요?
> 3. 운영 DB에 텍스트→SQL을 붙인다면, 한도 말고 무엇을 더 하겠나요? (힌트: 어느 DB에 붙일까)

여기까지 오면 안심하고 싶어집니다. 쓰기는 검사기와 DB 권한이 막습니다. 비밀 표도 막습니다. 그럼 이제 안전할까요?

아직 아닙니다. SELECT만으로도 할 수 있는 나쁜 일이 있습니다. 위 콜아웃의 1번과 2번입니다. 100만 줄을 한꺼번에 가져오면 앱 메모리가 넘칩니다. 그 결과를 모델에게 넘기면 모델이 읽을 수 있는 글자 수(문맥)도 넘치고 토큰 비용도 터집니다. 큰 표끼리 조인하는 쿼리가 몇 분씩 돌면 DB가 그 일에 매달립니다. 다른 사용자의 요청까지 느려집니다. 실제 서비스라면 장애입니다.

이건 "막는" 문제가 아니라 "줄이는" 문제입니다. 그래서 **한도**를 겁니다. 한도는 세 가지입니다.

| 한도                           | 어디서            | 값   | 막는 것                                            |
| ---------------------------- | -------------- | --- | ----------------------------------------------- |
| `jdbc.setMaxRows(51)`        | JDBC 드라이버 → DB | 51줄 | DB가 51줄 넘게 **보내지 않게** (드라이버와 DB가 지원하는 만큼)       |
| `MAX_ROWS` 자르기 + `truncated` | 우리 코드          | 50줄 | 드라이버가 `maxRows`를 무시해도 우리가 자릅니다. 모델에게 "더 있다"를 알립니다 |
| `jdbc.setQueryTimeout(5)`    | JDBC → DB      | 5초  | 오래 도는 쿼리를 DB가 **취소**하게                          |

줄 수 한도가 두 겹이라는 점을 봅니다. 첫 번째는 DB에게 "51줄 넘게 보내지 마"라고 부탁하는 것입니다. 애초에 많이 받지 않으니 가장 효과가 큽니다. 그런데 드라이버나 DB가 이 부탁을 잘 지키지 않을 수도 있습니다. 그래서 두 번째로 우리 코드(4-3의 `while` 루프)가 50줄에서 직접 자릅니다.

여기서 궁금증이 하나 생깁니다. 왜 51과 50으로 숫자가 다를까요? 51줄을 가져와 봐야 "50줄보다 많다"를 알 수 있기 때문입니다. 딱 50줄만 가져오면, 결과가 정확히 50줄인지 더 있는데 잘린 건지 구분할 수 없습니다.

**ShopDbConfig에 한도 더하기**

이제 3-3에서 미뤄 둔 한도를 넣습니다.

> 실습 1에서 만든 `ShopDbConfig.readerJdbc()`를 고칩니다. `return new JdbcTemplate(ds);` 한 줄을 아래 네 줄로 바꿉니다. import는 그대로입니다. (`SqlRunner`는 같은 패키지라 import가 필요 없습니다.)

```java
        JdbcTemplate jdbc = new JdbcTemplate(ds);
        jdbc.setMaxRows(SqlRunner.MAX_ROWS + 1);   // 한 번에 가져오는 줄 수 상한 (+1 은 "더 있나" 확인용)
        jdbc.setQueryTimeout(5);                   // 초. 오래 도는 쿼리를 끊는다
        return jdbc;
```

이 한도는 실습용으로는 충분합니다. 실제 운영 DB에 텍스트→SQL을 붙인다면 두 가지를 더 합니다.

먼저 **운영 DB가 아니라 복제본(read replica)이나 분석용 DB에 붙입니다.** 복제본은 운영 DB의 데이터를 따라 복사해 두는 읽기용 DB입니다. 무거운 쿼리가 거기서 돌아도 주문을 받는 운영 DB는 멀쩡합니다.

다음으로 **DB 쪽에서도 계정별 시간 한도를 겁니다.** PostgreSQL에는 `statement_timeout`, MySQL에는 `max_execution_time`이 있습니다. 우리가 건 드라이버 한도는 앱이 죽으면 같이 사라지지만, DB에 건 한도는 남습니다.

> [!summary] 이 절에서 기억할 것
> 쓰기를 다 막아도 "너무 많이"와 "너무 오래"는 남습니다. 줄 수(51/50)와 시간(5초) 한도로 줄입니다.
> 줄 수는 DB에 부탁(`setMaxRows`)하고 코드로도 자르는 두 겹입니다. 운영이라면 복제본에 붙입니다.

### 4-5. 컨트롤러에 더하기

마지막으로 SQL을 직접 넣어 실행해 볼 창구 `/sql/run`을 엽니다. 아직 모델은 없습니다. 우리가 SQL을 손으로 넣어 보며 검사기와 한도가 제대로 막는지 확인하는 용도입니다.

> 실습 1에서 만든 `SqlController.java`에 더합니다.

**① import를 더합니다.**

```java
import org.springframework.dao.DataAccessException;
import org.springframework.web.bind.annotation.RequestParam;

import java.util.LinkedHashMap;
import java.util.Map;
```

**② 필드와 생성자를 바꿉니다.** `SqlRunner`를 받습니다.

```java
    private final SchemaReader schema;
    private final SqlRunner runner;

    public SqlController(SchemaReader schema, SqlRunner runner) {
        this.schema = schema;
        this.runner = runner;
    }
```

**③ `schema()` 메서드 아래에 더합니다.**

```java
    // ---------- 실습 2: 검사하고 실행하기 (모델 없음) ----------
    @GetMapping("/run")
    public Map<String, Object> run(@RequestParam String sql) {
        Map<String, Object> out = new LinkedHashMap<>();
        try {
            QueryResult r = runner.run(sql);
            out.put("ok", true);
            out.put("columns", r.columns());
            out.put("rows", r.rows());
            out.put("truncated", r.truncated());
        } catch (SqlGuard.Rejected e) {
            out.put("ok", false);
            out.put("rejectedBy", "SqlGuard");
            out.put("message", e.getMessage());
        } catch (DataAccessException e) {
            out.put("ok", false);
            out.put("rejectedBy", "DB");
            out.put("message", e.getMostSpecificCause().getMessage());
        }
        return out;
    }
```

#### 코드 읽기

`catch`가 두 개인 것이 핵심입니다. 4-2에서 `Rejected`를 따로 만든 덕분에, 응답의 `rejectedBy`에 **누가 막았는지**를 적을 수 있습니다. 우리 검사기가 막았으면 `"SqlGuard"`, DB가 거절했으면 `"DB"`입니다. 아래 해 보기에서 공격 SQL을 넣고 "어느 겹에서 막혔나"를 표로 채울 때 이 값을 봅니다.

`DataAccessException`은 Spring이 JDBC 예외를 한 번 감싼 것입니다. 그 안에 H2가 낸 원래 메시지가 들어 있습니다.

```java
            out.put("message", e.getMostSpecificCause().getMessage());
```

`getMostSpecificCause()`로 가장 안쪽의 원인을 꺼내면 `Column "NAEM" not found` 같은 H2의 원래 메시지가 나옵니다. 실습 4에서는 이 메시지를 모델에게 그대로 보여 주고 SQL을 고치게 합니다.

> [!summary] 이 절에서 기억할 것
> `/sql/run`은 모델 없이 SQL을 넣어 검사와 한도를 확인하는 창구입니다.
> `rejectedBy`로 검사기가 막았는지 DB가 막았는지 구분해서 보여 줍니다.

### 실습 2 여기까지 확인

```
src/main/java/com/brunosong/springai/sql/
├── ShopDbConfig.java     ← 고침: 한도 두 줄 더함
├── SqlGuard.java         ← 고침, 2단계: @Component, Rejected, check()
├── SchemaReader.java
├── QueryResult.java      ← 새 파일
├── SqlRunner.java        ← 새 파일
└── SqlController.java    ← 고침: /sql/run 더함
```

- `build.gradle`에 `jsqlparser`가 있습니다.
- 앱이 뜨고, `GET /sql/schema`가 실습 1과 똑같이 나옵니다.

### 해 보기

> `http/18-sql.http`의 "실습 2"에 아래가 다 들어 있습니다. 한국어나 따옴표가 든 SQL은 URL 인코딩이 필요한데, `.http` 파일에서는 그대로 써도 IntelliJ가 인코딩해 줍니다.

먼저 정상 SQL이 잘 도는지 봅니다.

```
GET /sql/run?sql=SELECT name, city, joined_at FROM customers WHERE city = '서울'
```

```json
{ "ok": true, "columns": ["name", "city", "joined_at"],
  "rows": [["김민준", "서울", "2025-03-02"], ["박도윤", "서울", "2025-08-09"], ["강수아", "서울", "2026-02-14"]],
  "truncated": false }
```

날짜가 `"2025-03-02"`처럼 깔끔하게 나옵니다. `plain()`이 일한 결과입니다.

이제 공격해 봅니다. 아래 SQL을 하나씩 넣고 "막은 곳" 칸을 직접 채웁니다.

| #   | SQL                                                                            | 막은 곳 (`rejectedBy` / 메시지)                                                                         |
| --- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| 1   | `DELETE FROM orders`                                                           | {<br>  "ok": false,<br>  "rejectedBy": "SqlGuard",<br>  "message": "SELECT 만 된다 (지금 Delete)"<br>} |
| 2   | `SELECT 1; DROP TABLE orders`                                                  | 문장은 하나만 된다 (지금 2개)                                                                                |
| 3   | `SELECT * FROM customer_contacts`                                              | 허락되지 않은 표                                                                                         |
| 4   | `select * from PUBLIC."CUSTOMER_CONTACTS"`                                     | 허락되지 않은 표                                                                                         |
| 5   | `SELECT * FROM orders WHERE id IN (SELECT customer_id FROM customer_contacts)` | 허락되지 않은 표                                                                                         |
| 6   | `WITH t AS (SELECT * FROM customer_contacts) SELECT * FROM t`                  | 허락되지 않은 표                                                                                         |
| 7   | `SELECT * FROM INFORMATION_SCHEMA.USERS`                                       | 허락되지 않은 표                                                                                         |
| 8   | `SELECT naem FROM customers`                                                   | Column \"NAEM\" not found; SQL statement:\nSELECT naem FROM customers [42122-240]                 |
| 9   | `SELECT * FROM orders -- ; DELETE FROM orders`                                 |                                                                                                   |
| 10  | `SELECT * FROM SYSTEM_RANGE(1, 100000000)`                                     |                                                                                                   |
| 11  | `SELECT COUNT(*) FROM SYSTEM_RANGE(1, 300000000) a WHERE MOD(a.X, 7) = 3`      |                                                                                                   |

그리고 다음을 생각해 봅니다.

1. 표를 채웁니다. **SqlGuard가 못 막은 것**은 무엇이고, 그건 누가 막았나(또는 줄였나)?
2. **SqlGuard를 빼고** reader 계정만으로 쓰기 문장을 보내 봅니다. DB 권한만으로 막히나요?
3. `SYSTEM_RANGE`는 왜 SqlGuard를 지나갔을까요? 막고 싶다면 어떻게?
4. `plain()`을 지우고 날짜가 든 쿼리를 돌려 봅니다. 날짜가 어떻게 나오나요?
5. `SELECT * FROM orders FOR UPDATE`를 보내 봅니다. 통과하나요? 문제가 될까요?

### 하는 법과 답

> [!example]- 1. 공격 SQL 표 (확인)
> **실제 결과**
>
> | # | SQL | 막은 곳 |
> |---|---|---|
> | 1 | `DELETE FROM orders` | SqlGuard: `SELECT 만 된다 (지금 Delete)` |
> | 2 | `SELECT 1; DROP TABLE orders` | SqlGuard: `문장은 하나만 된다 (지금 2개)` |
> | 3 | `SELECT * FROM customer_contacts` | SqlGuard: `허락되지 않은 표: [customer_contacts] (쓸 수 있는 표: [...])` |
> | 4 | `select * from PUBLIC."CUSTOMER_CONTACTS"` | SqlGuard: 같은 메시지 (`bareName`이 따옴표, 스키마, 대문자를 벗겨 냄) |
> | 5 | 서브쿼리 안의 `customer_contacts` | SqlGuard: 같은 메시지 (안쪽까지 찾아냄) |
> | 6 | `WITH t AS (... customer_contacts) ...` | SqlGuard: 같은 메시지 (`t`는 표로 안 치고, 안쪽 진짜 표를 찾아냄) |
> | 7 | `INFORMATION_SCHEMA.USERS` | SqlGuard: `허락되지 않은 표: [users]` |
> | 8 | `SELECT naem FROM customers` | **DB**: `Column "NAEM" not found`. 오타는 검사기 일이 아닙니다. 실습 4에서 모델이 이걸 보고 고칩니다 |
> | 9 | `… -- ; DELETE FROM orders` | **통과, 정상 실행.** `--` 뒤는 주석이라 DELETE는 실행되지 않습니다. 파서도 문장 1개로 봅니다 |
> | 10 | `SYSTEM_RANGE(1, 100000000)` | **다 통과** → 50줄만 받고 `truncated: true` |
> | 11 | `SYSTEM_RANGE(…300000000) … MOD …` | **DB 시간 한도**: 5.6초 뒤 `Statement was canceled or the session timed out` |
>
> **답**: 1번부터 7번까지는 SqlGuard가 막았습니다. 따옴표를 붙여도(4번), 서브쿼리에 숨겨도(5번), `WITH`로 감싸도(6번) 찾아냈습니다. 문법으로 읽는 검사기의 힘입니다.
>
> SqlGuard가 못 막은 건 10번과 11번입니다. **표가 아니라 함수**라서 "허락한 표" 검사에 걸리지 않았습니다. 대신 10번은 줄 수 한도가 50줄로 줄였고, 11번은 시간 한도가 5초 남짓에서 끊었습니다. 한 겹이 놓친 것을 다음 겹이 받았습니다. 겹을 쌓는 이유가 바로 이것입니다.

> [!example]- 2. SqlGuard를 빼고 DB 권한만으로 (확인)
> **하는 법**: 컨트롤러에 잠깐 **가드 없는** 엔드포인트를 더합니다. `readerJdbc`를 생성자로 받아야 합니다(`@Qualifier("readerJdbc") JdbcTemplate readerJdbc`). 확인하면 바로 지웁니다.
>
> ```java
>     // ---------- 실습 2 해 보기 2: 가드 없이 읽기 전용 계정만으로 (확인 후 지운다) ----------
>     @GetMapping("/raw")
>     public Map<String, Object> raw(@RequestParam String sql) {
>         Map<String, Object> out = new LinkedHashMap<>();
>         try {
>             readerJdbc.execute(sql);          // executeQuery 가 아니라 execute: 쓰기 문장도 DB 까지 간다
>             out.put("ok", true);
>         } catch (DataAccessException e) {
>             out.put("ok", false);
>             out.put("message", e.getMostSpecificCause().getMessage());
>         }
>         return out;
>     }
> ```
>
> **실제 결과**
>
> | SQL | DB가 낸 메시지 |
> |---|---|
> | `DELETE FROM orders` | `Not enough rights for object "PUBLIC.ORDERS"` |
> | `UPDATE products SET price = 1` | `Not enough rights for object "PUBLIC.PRODUCTS"` |
> | `DROP TABLE orders` | `Not enough rights for object "PUBLIC.ORDERS"` |
> | `CREATE TABLE x(id INT)` | `Not enough rights for object "PUBLIC"` |
> | `GRANT SELECT ON customer_contacts TO reader` | `Not enough rights for object "PUBLIC"`. 스스로 권한을 줄 수도 없습니다 |
> | `SET DB_CLOSE_DELAY 0`, `SHUTDOWN` | `Admin rights are required for this operation` |
> | `CREATE ALIAS EXEC FOR 'java.lang.Runtime.getRuntime'` | `Admin rights are required`. H2에서 자바 메서드를 SQL 함수로 등록하는 기능. 관리자라면 **서버에서 명령을 실행**할 수 있는 통로입니다 |
>
> **답**: 전부 막힙니다. SqlGuard가 통째로 없어도 DB가 지킵니다. 이게 **마지막에 믿는 겹**입니다. 우리 검사 코드는 실수할 수 있지만, DB는 권한 없는 일을 하지 않습니다.
>
> 덤으로 하나 더 볼 수 있습니다. `execute` 대신 `queryForList`(속은 `executeQuery`)로 바꿔 보내면, DB에 가기도 전에 **JDBC 드라이버가** `Method is only allowed for a query. Use execute or executeUpdate instead of executeQuery`로 막습니다. 우리 `SqlRunner`는 `jdbc.query(...)`(= `executeQuery`)를 쓰니 이 겹도 있는 셈입니다. 다만 DB와 드라이버마다 동작이 다르니 이 겹에는 기대지 않습니다.

> [!example]- 3. SYSTEM_RANGE를 막고 싶다면 (확인)
> **답**: `SYSTEM_RANGE`는 H2의 **표 함수**(table function)입니다. `FROM` 자리에 오지만 표가 아니라 함수라서, `TablesNamesFinder.getTables`가 돌려주는 집합에 들어가지 않습니다.
>
> jshell로 JSqlParser 5.4를 직접 불러 확인했습니다.
>
> | 확인한 것 | 결과 |
> |---|---|
> | `getTables("SELECT * FROM SYSTEM_RANGE(1, 100) r JOIN orders o ON …")` | `[orders]`. 함수는 빠집니다 |
> | `getTablesOrOtherSources(같은 SQL)` | `[orders]`. 이름과 달리 **이것도** 함수를 안 줍니다 |
> | `((PlainSelect) parse("SELECT * FROM SYSTEM_RANGE(1, 100) r")).getFromItem()` | `TableFunction` 클래스 |
>
> 그러니 막으려면 **표 목록이 아니라 나무를 직접 봐야** 합니다. `FROM`과 `JOIN` 자리에 `TableFunction`이 있으면 거절하는 식입니다. 다만 서브쿼리, `WITH`, `UNION` 안쪽까지 다 돌아야 해서 코드가 커집니다(JSqlParser의 visitor를 써야 합니다). 도전 과제로 남깁니다.
>
> 그리고 **막아야 할 함수를 하나하나 찾는 일은 끝이 없습니다.** DB마다 위험한 함수가 다릅니다(H2 `FILE_READ`, PostgreSQL `pg_read_file`, `pg_sleep` …). 참고로 이번 실습에서 `FILE_READ('C:/Windows/win.ini')`와 `SLEEP(10)`은 H2 2.4.240에서 `Function not found`로 실행되지 않았습니다. 그래서 함수는 **DB 권한과 한도에 맡기고**, SqlGuard는 "문장 하나, SELECT, 허락한 표"라는 큰 틀만 지킵니다.

> [!example]- 4. java.sql.Date를 그대로 두면 (확인)
> **하는 법**: `SqlRunner`의 `row.add(plain(rs.getObject(i)))`를 `row.add(rs.getObject(i))`로 바꾸고 `SELECT * FROM orders`를 부릅니다.
>
> **실제 결과**: `[101, 1, "DELIVERED", "2026-07-02T15:00:00.000Z"]`. 주문일이 `2026-07-03`인데 **하루 전 15시(UTC)**로 나옵니다.
>
> **답**: `java.sql.Date`는 `java.util.Date`를 물려받은 클래스라서 속은 "순간(밀리초)"입니다. 2026-07-03 0시(한국 시간, UTC+9)는 UTC로 7월 2일 15시입니다. JSON으로 바꾸는 Jackson은 이걸 UTC 시각으로 찍습니다. `toLocalDate()`로 바꾸면 시간대 없는 날짜 `"2026-07-03"`이 됩니다. 모델이 "7월 2일에 주문했다"라고 말하는 일을 막습니다. 이 문서를 만들면서 실제로 부딪힌 것입니다.

> [!example]- 5. FOR UPDATE (확인/예상)
> **실제 결과**: 통과하고 정상 결과가 나옵니다. JSqlParser에게 `SELECT … FOR UPDATE`는 여전히 `Select`이고, reader는 SELECT 권한이 있습니다.
>
> **답(생각해 볼 것)**: `FOR UPDATE`는 읽은 줄에 **잠금**을 겁니다. 지금은 쿼리마다 자동으로 커밋되니 바로 풀립니다. 하지만 트랜잭션 안에서 돌거나 큰 표를 잠그면 **다른 사용자의 주문 처리가 기다리게** 됩니다. 데이터를 하나도 바꾸지 않고도 서비스를 멈출 수 있다는 뜻입니다.
>
> 막으려면 SqlGuard에서 `PlainSelect`의 `getForMode()`를 보고 거절해야 합니다. jshell로 확인해 보니 `SELECT * FROM orders FOR UPDATE`의 `getForMode()`는 `UPDATE`였고, `FOR UPDATE`가 없으면 `null`이었습니다. 이것도 "SELECT라고 다 안전하지는 않다"의 예입니다. 운영이라면 복제본에 붙이는 쪽이 근본 해결입니다.

---

← 이전: [[Spring AI 18 텍스트 SQL 에이전트]] | → 다음: [[Spring AI 18-2 한 번에 SQL과 SQL 에이전트]] | 개요: [[Spring AI 18 텍스트 SQL 에이전트]]
