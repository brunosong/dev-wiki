---
챕터: "개인생각"
---

# Microservice에서 관리자

지금 모듈러 모놀리식 프로젝트를 만들고 있는데, 여기서 관리자를 어떻게 할 것인지 생각해 봤습니다. 처음부터 MSA로 만드는 방법과 모놀리식에서 옮기는 방법을 함께 다룹니다.

---

## 모놀리식에서 시작하는 경우

예로 들 모놀리식은 관리자와 사용자 프로젝트가 따로 있고 같은 디비를 쓰는 상황입니다. MSA로 전환하려면 먼저 도메인을 분리해야 합니다.

### 사용자

사용자 쪽은 도메인별 기능만 갖추면 됩니다. 회원 도메인(/api/customer)에서 결제 정보를 가져올 때 /api/customer/payment처럼 쓰지는 않습니다.

각 도메인에 역할이 있기 때문에 /payments로 API를 요청하면, 기본적인 restful api는 자기 자신을 가리키므로 로그인한 사용자의 /payments를 불러올 수 있습니다. 사용자가 중심이 되는 설계라서 도메인 영역만 잘 나눠 마이크로서비스를 만들면 됩니다.

### 관리자 (CS 플랫폼)

관리자에서 특정 사용자의 결제내역을 보려면 /payments?customerId={} 식으로 만듭니다. 상세를 보려면 /payments/{paymentId}로 요청합니다. 사용자에게 Command를 보내거나 상태를 바꾼다면 사용자 프로젝트처럼 사용자 도메인이 있고 거기서 처리할 수 있습니다.

여기까지는 사용자 프로젝트와 관리자 프로젝트의 도메인을 비슷하게 나눌 수 있습니다. 관리자의 진짜 문제는 여기서부터입니다.

### 크로스 도메인

관리자의 진짜 문제는 크로스 도메인입니다. 여러 도메인을 합쳐서 보여줘야 합니다. 예를 들어 구독한 사용자 중에 특정 상품을 구매하고, 그 상품에 걸린 제한 횟수만큼 기능을 쓸 수 있게 리스트를 보여주는 식입니다.

완벽한 MSA라면 CQRS로 VIEW 테이블을 만들고 거기에 뷰를 만들어 보여주면 됩니다. ADMIN 프로젝트는 조인이 되어 있는 뷰를 바라보기 때문에 도메인 간 조인을 직접 할 일이 없습니다.

하지만 지금 제가 하는 프로젝트처럼 미래에 MSA로 분리하려고 설계 중인 프로젝트는 막막한 상황입니다.

---

## 첫 번째 방법: CQRS처럼 VIEW 생성

개제요청자(구독, 결제, 회원, 대리점 등)가 엮여 있는 뷰 테이블을 만들고, query 패키지를 두어 공통으로 불러오도록 구성하는 방법입니다.

```
구조

    DB VIEW: v_company_requester     ← DB에 조인 정의
    query/common/                    ← 공통 패키지
    ├── entity/CompanyRequesterView  ← VIEW 매핑 (읽기전용 Entity)
    ├── CompanyRequesterRepository   ← 단순 조회
    └── CompanyRequesterQueryService ← 검색 로직

    사용처:
    ├── 배너 → 개제요청자 팝업
    ├── 채용공고 → 등록 기업 선택 (미래)
    └── 기타 → 대리점 선택이 필요한 곳

  장점

  1. 조인 로직이 DB에 있으니 Java 코드가 단순해짐
  2. 여러 화면에서 같은 VIEW를 공유
  3. DB 레벨 인덱스/최적화 가능
  4. QueryService 구현이 단순 SELECT로 줄어듦

  현재 QueryDSL 방식과 비교

  QueryDSL (현재)
    → 5개 테이블 JOIN이 Java 코드에 존재
    → 다른 곳에서 쓰려면 JOIN 로직 복사 필요

  DB VIEW + 공통 패키지
    → JOIN은 DB에 한 번만 정의
    → Java에서는 WHERE 조건만 바꿔서 조회
    → 팝업 HTML/JS도 fragment로 공유 가능
```

여기서 궁금한 것이 하나 생겼습니다. 도메인 간 관계를 잘 만들면 크로스 도메인을 쓰지 않아도 될 것 같은데, 그 부분을 파헤쳐 봅니다.

---

## 도메인 로직의 소유권

사용자 회원 도메인을 예로 들어 보겠습니다. 사용자 도메인에는 회원 가입 로직이 있고, 관리자에도 회원을 가입시켜 주는 기능이 있다고 해보겠습니다.

이때 관리자 회원 도메인에 회원 가입 로직을 중복으로 만드는 게 아니라, 사용자 회원 서비스의 회원 생성 API를 호출해서 도메인 로직의 소유권을 사용자 서비스가 가져가는 방향을 생각해 볼 수 있습니다.

![[Microservice에서 관리자.png]]

위 그림처럼 되어야 하며, 이 구조는 CQRS(Command Query Responsibility Segregation)와 Event-Driven Architecture의 조합입니다. 이렇게 하지 않으면 관리자가 회원 DB에 직접 접근해야 하는데, MSA에서 관리자 서비스는 다른 서비스의 DB에 직접 쓰지 않습니다.

- 사용자 서비스의 Write DB에서 메시지 브로커로 이벤트를 발행할 때는 Outbox Pattern이나 CDC(Change Data Capture)로 트랜잭션과 이벤트 발행 사이의 정합성을 보장해야 합니다.
- 이벤트를 썼기 때문에 사용자 저장 메시지가 보관되어 기록이 남습니다.
- 관리자의 읽기 전용 DB는 메시지 브로커에서 이벤트를 구독해 현재 상태로 변환해 저장하는 CQRS Read Model(Projection)입니다.

---

## 관리자가 복잡해지는 이유

```
사용자 앱:  회원가입 → CustomerService.create()  → 끝 (단순)

관리자:     회원 직접 생성 → CustomerService.create()
          + 구독 생성    → SubscriberService.create()
          + 할당량 배정  → QuotaService.create()
          + 대리점 연결  → AgencyService.assign()

          → 하나의 관리자 액션이 4개 도메인을 건드림
```

읽기만 복잡한 게 아니라 쓰기도 여러 도메인을 횡단합니다. 그래서 관리자에 DDD를 적용한 것은 맞는 판단이었습니다. 하지 않았다면 이렇게 됩니다.

```java
// DDD 없는 관리자 - God Service
public class AdminService {
    private final CustomerRepository customerRepo;
    private final SubscriberRepository subscriberRepo;
    private final QuotaRepository quotaRepo;
    private final AgencyRepository agencyRepo;
    private final OrderRepository orderRepo;
    private final BannerRepository bannerRepo;
    // ... 30개 Repository

    public void createMember(...) { /* 500줄 */ }
    public void createBanner(...) { /* 300줄 */ }
    public void approveAgency(...) { /* 400줄 */ }
    // → 유지보수 불가능
}
```

---

## 올바른 구조

쓰기는 DDD 도메인 서비스가 비즈니스 규칙을 지키고, 조합은 Facade가 여러 도메인을 오케스트레이션하고, 읽기는 QueryService가 자유롭게 조인합니다.

```
admin/
├── domain/ (각 도메인 - 비즈니스 규칙 보호)
│   ├── customer/service/CustomerService.java       ← 회원 규칙
│   ├── subscription/service/SubscriberService.java ← 구독 규칙
│   ├── banner/service/BannerService.java           ← 배너 규칙
│   └── agency/service/AgencyService.java           ← 대리점 규칙
│
├── facade/ (쓰기 오케스트레이션 - 도메인 조합)
│   ├── MemberFacade.java        ← 회원 생성 + 구독 + 할당량 + 대리점
│   └── BannerFacade.java        ← 배너 생성 + 할당량 차감
│
└── query/ (읽기 - 자유롭게 조인)
    ├── MemberQueryService.java   ← 회원 목록 (여러 테이블 조인)
    └── BannerQueryService.java   ← 개제요청자 팝업 등
```

각 레이어의 역할은 이렇습니다.

```java
// 1. 도메인 서비스 - "나는 내 규칙만 안다"
@Service
public class CustomerService {
    public CustomerDto create(CreateRequest req) {
        // 이메일 중복 체크, 비밀번호 정책 등 내 규칙만
    }
}

// 2. Facade - "나는 여러 도메인을 조합한다" (쓰기)
@Component
public class MemberFacade {
    private final CustomerService customerService;
    private final SubscriberService subscriberService;
    private final QuotaService quotaService;

    public void createMemberWithSubscription(AdminMemberRequest req) {
        CustomerDto customer = customerService.create(...);
        SubscriberResponse sub = subscriberService.createSubscription(...);
        quotaService.createQuotas(sub.subscriberId(), ...);
        // 각 도메인은 서로를 모름. Facade만 흐름을 안다.
    }
}

// 3. QueryService - "나는 화면에 필요한 데이터를 조합한다" (읽기)
@Service
@Transactional(readOnly = true)
public class MemberQueryService {
    private final JPAQueryFactory queryFactory;

    public Page<MemberListView> searchMembers(SearchRequest req) {
        // 도메인 경계 무시하고 자유롭게 조인
    }
}
```

정리하면 이렇습니다.

| | 내용 |
| --- | --- |
| 관리자가 복잡한 이유 | 읽기도 쓰기도 여러 도메인을 횡단 |
| DDD를 적용한 이유 | 도메인별 비즈니스 규칙을 보호하려고 |
| 부족했던 부분 | 도메인 간 조합을 담당하는 레이어 (Facade, QueryService) |

| 레이어 | 역할 | 상태 |
| --- | --- | --- |
| 도메인 서비스 | 규칙 보호 | 이미 있음 |
| Facade | 쓰기 조합 | 추가 필요 |
| QueryService | 읽기 조합 | 추가 필요 |

지금 프로젝트에 도메인은 잘 분리되어 있으니, Facade와 QueryService 레이어만 추가하면 구조가 완성됩니다.

---

## DB View로 조인을 내리기

DB View를 쓰면 QueryDSL 조인을 DB 레벨로 내리고, JPA에서는 단순 테이블처럼 조회만 하면 됩니다.

```
현재 (QueryDSL 조인)
  BannerQueryService → JPAQueryFactory로 5개 테이블 직접 조인

View 방식
  DB VIEW (v_banner_requester) → 5개 테이블 조인 미리 정의
  JPA @Entity(읽기전용)         → VIEW에 매핑
  BannerQueryService           → 단순 SELECT (조건 검색만)
```

### 1단계: PostgreSQL VIEW 생성 (마이그레이션)

```sql
CREATE OR REPLACE VIEW v_banner_requester AS
SELECT
    s.subscriber_id,
    o.order_no,
    o.status         AS order_status,
    c.customer_name,
    c.email,
    a.agency_name,
    g.company_name,
    g.company_type,
    s.owner_uuid,
    s.status,
    s.issued_at,
    s.expired_at
FROM subscriber s
LEFT JOIN customer c     ON s.owner_uuid = c.customer_uuid
LEFT JOIN agency a       ON s.owner_uuid = a.customer_uuid
LEFT JOIN "order" o      ON s.order_id   = o.order_id
LEFT JOIN ga_company g   ON a.ga_company_seq = g.company_seq
WHERE s.owner_type = 'COMPANY';
```

### 2단계: JPA 읽기전용 Entity를 VIEW에 매핑

```java
@Entity
@Table(name = "v_banner_requester")
@Immutable                          // Hibernate 읽기전용 마킹
@Getter
@NoArgsConstructor
public class BannerRequesterView {

    @Id
    @Column(name = "subscriber_id")
    private UUID subscriberId;

    private String orderNo;
    private String orderStatus;
    private String customerName;
    private String email;
    private String agencyName;
    private String companyName;
    private String companyType;
    private String ownerUuid;
    private String status;
    private LocalDateTime issuedAt;
    private LocalDateTime expiredAt;
}
```

### 3단계: Repository (Spring Data JPA)

```java
@Repository
public interface BannerRequesterViewRepository
        extends JpaRepository<BannerRequesterView, UUID> {

    // 키워드 검색
    List<BannerRequesterView> findByCustomerNameContainingIgnoreCase...
    // 또는 QueryDSL로 동적 조건
}
```

### 4단계: QueryService가 단순해짐

```java
@Service
@Transactional(readOnly = true)
public class BannerQueryService {
    private final BannerRequesterViewRepository viewRepository;

    public List<RequesterView> findRequesters(String keyword) {
        // VIEW에서 단순 조회, 조인 로직 없음
    }
}
```

---

## QueryDSL 조인과 DB View 비교

| 항목 | QueryDSL 조인 (현재) | DB View |
| --- | --- | --- |
| 조인 로직 위치 | Java 코드 | DB |
| 성능 최적화 | 애플리케이션에서 제어 | DB 인덱스와 실행계획 활용 |
| 컬럼 변경 시 | Java만 수정 | SQL과 Java 둘 다 수정 |
| 마이그레이션 | 불필요 | VIEW DDL 필요 |
| Materialized View | 불가 | 가능 (캐싱 효과) |

현재 규모에서는 QueryDSL 조인으로 충분합니다. 다만 같은 조인을 여러 곳에서 반복하거나 성능이 중요해지면 View가 유리합니다. MATERIALIZED VIEW로 바꾸면 조인 결과를 캐싱할 수도 있습니다.
