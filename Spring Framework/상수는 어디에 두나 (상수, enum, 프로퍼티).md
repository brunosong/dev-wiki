---
tags:
  - Constant
  - Enum
  - ConfigurationProperties
---

# 상수는 어디에 두나 (상수, enum, 프로퍼티)

> 관련 문서: [[Static 사용시 나쁜 예]]

오래된 프로젝트에는 `XxxConstant` 같은 상수 클래스가 하나씩 있고, 그 안에 코드값, 도메인 주소, 메일 제목, API 키까지 전부 `public static final String`으로 들어가 있는 경우가 많습니다. 이 글은 그렇게 몰아 두면 무엇이 문제인지, 값마다 어디에 두는 게 맞는지를 코드로 정리합니다. 예시의 값은 전부 지어낸 값입니다.

이 글에서는 다음을 다룹니다.

1. 흔히 보는 상수 클래스
2. 주소와 키를 상수에 넣으면 생기는 문제
3. 값의 성격에 따라 담는 곳
4. 코드값은 enum으로
5. 진짜 고정값은 작은 final class로
6. 환경값은 프로퍼티로
7. 비밀값은 밖에서 주입한다
8. 바꾼 뒤 쓰는 쪽

> [!info] 미리 알아둘 용어
> - 컴파일 타임 상수: `static final`이면서 기본형이나 `String`이고, 리터럴로 초기화된 필드입니다. 컴파일러가 쓰는 쪽 코드에 값을 직접 복사해 넣습니다.
> - 프로필(profile): `dev`, `prod`처럼 실행 환경 이름입니다. 스프링은 활성 프로필에 맞는 설정 파일을 골라 읽습니다.
> - `@ConfigurationProperties`: 설정 파일의 값을 자바 객체 필드에 묶어 주는 스프링 부트 기능입니다.
> - TypeHandler: MyBatis에서 자바 타입과 DB 컬럼 값을 서로 바꿔 주는 클래스입니다.

---

## 1. 흔히 보는 상수 클래스

대략 이런 모양입니다. 쇼핑몰을 예로 들었습니다.

```java
public class Shop_Constant {

    // 공통코드 테이블의 코드값
    public static final String ORDER_READY    = "OS010";   // 주문 접수
    public static final String ORDER_PAID     = "OS020";   // 결제 완료
    public static final String ORDER_SHIPPING = "OS030";   // 배송 중
    public static final String ORDER_CANCEL   = "OS090";   // 취소

    public static final String PAY_CARD = "PM101";         // 카드
    public static final String PAY_BANK = "PM102";         // 계좌이체

    // 도메인
    public static final String CDN_DOMAIN     = "https://cdn.example-shop.com";
    public static final String DEV_PG_DOMAIN  = "https://dev-pg.example-pay.com";
    public static final String PG_DOMAIN      = "https://pg.example-pay.com";
    //public static final String DEV_SSO_SITE = "https://dev-sso.example.com/realms/shop";
    public static final String SSO_SITE       = "https://sso.example.com/realms/shop";
    public static final String IMAGE_SERVER   = "http://10.0.0.15";

    // 인증
    public static final String API_KEY_HEADER = "X-Shop-Api-Key";
    public static final String API_KEY_VALUE  = "a1b2c3d4-0000-1111-2222-333344445555";

    // 메일
    public static final String MAIL_ORDER_TITLE = "[예제몰] 주문이 접수되었습니다.";

    public static final String JSON_TYPE = "application/json";

    public String getOrderReady() { return ORDER_READY; }
    public String getCdnDomain() { return CDN_DOMAIN; }
    // ... 상수마다 getter
}
```

한 파일에 성격이 전혀 다른 값이 섞여 있습니다. 코드값은 환경과 상관없이 같지만, 도메인과 키는 개발 서버와 운영 서버에서 달라야 합니다.

상수마다 붙은 getter는 대개 JSP에서 `<jsp:useBean>`으로 이 클래스를 꺼내 `${constant.cdnDomain}`처럼 쓰려고 만든 것입니다.

---

## 2. 주소와 키를 상수에 넣으면 생기는 문제

### 2.1 환경별로 값을 바꿀 수 없습니다

위 코드에 이미 흔적이 있습니다. `DEV_PG_DOMAIN`과 `PG_DOMAIN`이 둘 다 있고, `DEV_SSO_SITE`는 주석 처리돼 있습니다. 개발 서버에서 돌릴 때 누군가 주석을 바꾸거나 참조하는 코드를 고쳐서 전환했다는 뜻입니다.

이 상태로 커밋되면 운영 서버가 개발 SSO나 개발 PG를 바라보게 됩니다. 결제처럼 돈이 오가는 곳이면 사고가 큽니다.

### 2.2 값 하나 바꾸려면 다시 빌드해야 합니다

CDN 도메인이 바뀌면 상수를 고치고, 빌드하고, 배포해야 합니다. 코드는 그대로인데 주소 하나 때문에 배포 절차를 다 밟습니다.

### 2.3 쓰는 쪽 클래스에 값이 복사됩니다

이게 가장 덜 알려진 함정입니다. `static final String`을 리터럴로 초기화하면 컴파일 타임 상수가 되고, 컴파일러는 이 상수를 쓰는 다른 클래스에 값을 직접 복사해 넣습니다.

```java
public class AppConstant {
    public static final String CDN_DOMAIN = "https://old-cdn.example.com";
}

public class ImageService {
    public static void main(String[] args) {
        System.out.println(AppConstant.CDN_DOMAIN + "/img/a.png");
    }
}
```

두 파일을 같이 컴파일한 다음, `AppConstant`의 값만 `new-cdn`으로 바꾸고 `AppConstant.java`만 다시 컴파일해 봤습니다.

```
$ javac AppConstant.java ImageService.java
$ java ImageService
https://old-cdn.example.com/img/a.png

# AppConstant의 old-cdn을 new-cdn으로 바꾸고 AppConstant만 다시 컴파일
$ javac AppConstant.java
$ java ImageService
https://old-cdn.example.com/img/a.png     # 여전히 옛날 값
```

`javap -c ImageService`로 열어 보면 이유가 보입니다.

```
3: ldc  #15  // String https://old-cdn.example.com/img/a.png
```

`AppConstant` 필드를 읽으러 가는 코드가 아예 없습니다. 문자열 연결까지 컴파일할 때 끝내서 완성된 문자열이 `ImageService.class` 안에 들어가 있습니다.

전체를 다시 빌드하면 문제가 없습니다. 하지만 `.class` 파일 몇 개만 서버에 바꿔 끼우는 식으로 패치하는 레거시 운영에서는 상수 클래스만 올리고 "바꿨다"고 생각하기 쉽고, 쓰는 쪽은 계속 옛날 값을 씁니다.

### 2.4 비밀값이 소스와 Git 이력에 남습니다

`API_KEY_VALUE`가 소스에 있으면 저장소를 읽을 수 있는 사람은 모두 키를 압니다. 나중에 코드에서 지워도 Git 이력에는 남습니다. 키가 새어 나가서 바꾸려 해도 코드 배포를 해야 바꿀 수 있습니다.

네 문제 중 가장 심각한 것이 이것입니다.

---

## 3. 값의 성격에 따라 담는 곳

기준은 "이 값이 환경마다 달라지나, 코드와 상관없이 바뀔 수 있나"입니다.

| 값의 성격 | 예시 | 담는 곳 |
|---|---|---|
| 정해진 목록의 코드값 | `OS010`, `PM101` | enum |
| 절대 안 바뀌는 고정값 | `X-Shop-Api-Key` (헤더 이름) | 작은 `final class` |
| 환경마다 다른 값 | CDN, PG, SSO 주소 | 프로퍼티 (`application-{profile}.yml`) |
| 비밀값 | API 키 값, 토큰 | 환경변수, Vault, AWS Secrets Manager |
| 화면이나 메일 문구 | `MAIL_ORDER_TITLE` | `messages.properties` |
| 이미 라이브러리에 있는 값 | `JSON_TYPE` | 직접 만들지 않음 (`MediaType.APPLICATION_JSON_VALUE`) |

상수와 프로퍼티의 차이는 값이 언제 정해지느냐입니다. 상수는 컴파일할 때 정해지고, 프로퍼티는 실행할 때 정해집니다. 그래서 프로퍼티를 쓰면 같은 빌드 결과물 하나를 개발 서버와 운영 서버에 그대로 올리고, 실행할 때 프로필만 다르게 줄 수 있습니다.

---

## 4. 코드값은 enum으로

### 4.1 기본 모양

`String` 상수는 타입이 막아 주지 않습니다. 결제수단 자리에 주문상태 코드 `"OS010"`을 넣어도 컴파일이 됩니다.

```java
void pay(String payMethod) { ... }

pay(Shop_Constant.ORDER_READY);   // 결제수단 자리에 주문상태. 컴파일 통과
```

enum으로 바꾸면 메서드가 그 타입만 받으니까 다른 그룹의 코드가 들어갈 수 없습니다.

```java
public enum PayMethod {
    CARD("PM101", "카드"),
    BANK("PM102", "계좌이체");

    public static final String GROUP_CODE = "PM100";   // 공통코드 테이블의 상위 코드

    private static final Map<String, PayMethod> BY_CODE =
            Arrays.stream(values()).collect(Collectors.toMap(PayMethod::getCode, m -> m));

    private final String code;
    private final String label;

    PayMethod(String code, String label) {
        this.code = code;
        this.label = label;
    }

    public String getCode() { return code; }
    public String getLabel() { return label; }

    public static PayMethod fromCode(String code) {
        PayMethod method = BY_CODE.get(code);
        if (method == null) {
            throw new IllegalArgumentException("알 수 없는 결제수단 코드: " + code);
        }
        return method;
    }
}
```

```java
void pay(PayMethod payMethod) { ... }

pay(PayMethod.CARD);              // 통과
pay(OrderStatus.READY);           // 컴파일 에러
```

DB에서 읽은 `"PM101"`은 `fromCode`로 enum이 되고, DB에 쓸 때는 `getCode()`를 씁니다. 상위 코드(`PM100`)도 같은 enum 안에 두니까 그룹코드와 하위 코드가 파일 여기저기 흩어지지 않습니다.

`fromCode`가 맵을 쓰는 이유는 코드 수가 많을 때 `values()`를 매번 돌지 않으려는 것입니다. 모르는 코드가 들어오면 조용히 `null`을 주지 않고 바로 예외를 던져서, 공통코드 테이블과 enum이 어긋난 걸 빨리 알게 합니다.

### 4.2 상태에 붙은 규칙은 enum 안에

코드값마다 따라다니는 규칙이 있으면 enum에 메서드로 넣습니다.

```java
public enum OrderStatus {
    READY("OS010"),
    PAID("OS020"),
    SHIPPING("OS030"),
    CANCEL("OS090");

    private final String code;

    OrderStatus(String code) { this.code = code; }

    public String getCode() { return code; }

    public boolean isCancelable() {
        return this == READY || this == PAID;
    }
}
```

서비스 코드 여기저기 있던 조건문이 한 줄이 됩니다.

```java
// 전
if ("OS010".equals(order.getStatus()) || "OS020".equals(order.getStatus())) { ... }

// 후
if (order.getStatus().isCancelable()) { ... }
```

"취소 가능한 상태"의 정의가 바뀌면 enum 한 곳만 고치면 됩니다.

### 4.3 MyBatis와 이어 붙이기

MyBatis는 기본으로 enum을 이름(`READY`)으로 저장합니다. DB에는 `OS010`이 들어 있으니 TypeHandler로 코드값과 이어 줍니다.

```java
@MappedTypes(OrderStatus.class)
public class OrderStatusTypeHandler extends BaseTypeHandler<OrderStatus> {

    @Override
    public void setNonNullParameter(PreparedStatement ps, int i, OrderStatus p, JdbcType t) throws SQLException {
        ps.setString(i, p.getCode());
    }

    @Override
    public OrderStatus getNullableResult(ResultSet rs, String col) throws SQLException {
        return toStatus(rs.getString(col));
    }

    @Override
    public OrderStatus getNullableResult(ResultSet rs, int idx) throws SQLException {
        return toStatus(rs.getString(idx));
    }

    @Override
    public OrderStatus getNullableResult(CallableStatement cs, int idx) throws SQLException {
        return toStatus(cs.getString(idx));
    }

    private OrderStatus toStatus(String code) {
        return code == null ? null : OrderStatus.fromCode(code);
    }
}
```

`OrderStatus`에도 `PayMethod`처럼 `fromCode`가 있다고 봅니다. enum이 많아지면 `getCode()`를 가진 인터페이스를 하나 두고 TypeHandler를 제네릭으로 하나만 만드는 방법도 있습니다.

---

## 5. 진짜 고정값은 작은 final class로

환경과 상관없고 바뀔 일도 없는 값만 상수 클래스에 둡니다. 다만 파일 하나에 다 몰지 않고, 그 값을 쓰는 기능 가까이에 작게 만듭니다.

```java
public final class ShopApiHeaders {

    public static final String API_KEY = "X-Shop-Api-Key";   // 헤더 이름만. 값은 비밀이라 여기 두지 않음

    private ShopApiHeaders() {}   // 인스턴스 생성 막기
}
```

지킬 것은 이렇습니다.

- `final class`와 `private` 생성자로 둡니다. 상수만 담은 `interface`는 쓰지 않습니다. 그 인터페이스를 구현한 클래스마다 상수가 섞여 들어가서 어디서 온 값인지 흐려집니다.
- getter를 만들지 않습니다. 화면에 필요한 값은 컨트롤러가 모델에 넣어 줍니다.
- 라이브러리에 이미 있는 값은 새로 만들지 않습니다. `application/json`은 스프링의 `MediaType.APPLICATION_JSON_VALUE`를 씁니다.

---

## 6. 환경값은 프로퍼티로

### 6.1 스프링 부트

공통 값과 환경별 값을 파일로 나눕니다.

```yaml
# application.yml (모든 환경 공통)
shop:
  site-url: https://www.example-shop.com

# application-dev.yml
shop:
  cdn-domain: https://dev-cdn.example-shop.com
  pg-domain: https://dev-pg.example-pay.com
  sso-site: https://dev-sso.example.com/realms/shop
  image-server: http://10.0.1.15

# application-prod.yml
shop:
  cdn-domain: https://cdn.example-shop.com
  pg-domain: https://pg.example-pay.com
  sso-site: https://sso.example.com/realms/shop
  image-server: http://10.0.0.15
```

값을 묶을 객체를 만듭니다.

```java
@Validated
@ConfigurationProperties(prefix = "shop")
public record ShopProperties(
        @NotBlank String siteUrl,
        @NotBlank String cdnDomain,
        @NotBlank String pgDomain,
        @NotBlank String ssoSite,
        @NotBlank String imageServer,
        @NotBlank String apiKey
) {}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class ShopApplication { ... }
```

쓰는 쪽은 생성자로 주입받습니다.

```java
@Service
@RequiredArgsConstructor
public class SsoClient {

    private final ShopProperties props;

    public String tokenUrl() {
        return props.ssoSite() + "/protocol/openid-connect/token";
    }
}
```

실행할 때 프로필만 다르게 줍니다.

```
java -jar shop.jar --spring.profiles.active=dev
java -jar shop.jar --spring.profiles.active=prod
```

`@Validated`와 `@NotBlank`를 붙여 두면 값이 빠졌을 때 서버가 아예 뜨지 않습니다. 운영에서 빈 주소로 요청을 보내다 한참 뒤에 발견하는 것보다, 기동할 때 바로 실패하는 편이 낫습니다.

`@Value("${shop.cdn-domain}")`를 필드마다 붙이는 방법도 있지만, 값이 여러 개면 `@ConfigurationProperties`로 묶는 편이 오타를 잡기 쉽고 한곳에서 보입니다. `record`로 받는 방식은 스프링 부트 2.6 이상(자바 16 이상)에서 됩니다.

### 6.2 부트가 아닌 레거시 스프링 MVC

`@PropertySource`로 환경별 파일을 읽고 `@Value`로 꺼냅니다.

```java
@Configuration
@PropertySource("classpath:config/shop-${spring.profiles.active}.properties")
public class ShopConfig {
}
```

```properties
# config/shop-prod.properties
shop.cdn-domain=https://cdn.example-shop.com
shop.pg-domain=https://pg.example-pay.com
```

```java
@Component
public class ShopUrls {

    private final String cdnDomain;

    public ShopUrls(@Value("${shop.cdn-domain}") String cdnDomain) {
        this.cdnDomain = cdnDomain;
    }

    public String image(String path) {
        return cdnDomain + path;
    }
}
```

`spring.profiles.active`는 톰캣 실행 옵션(`-Dspring.profiles.active=prod`)으로 줍니다.

여기서 하지 말아야 할 것이 하나 있습니다. 설정 파일 값을 `static` 필드에 넣어서 예전처럼 `ShopUrls.CDN_DOMAIN`으로 쓰려는 것입니다. 그러면 스프링 컨테이너가 뜨기 전에 값을 읽으려다 깨지고, 테스트에서 바꿔 끼우기도 어려워집니다. 실제로 겪은 사례가 [[Static 사용시 나쁜 예]]에 있습니다.

---

## 7. 비밀값은 밖에서 주입한다

API 키와 토큰은 `application-prod.yml`에도 값을 적지 않습니다. 자리만 만들고 실제 값은 서버 환경변수에서 받습니다.

```yaml
# application-prod.yml
shop:
  api-key: ${SHOP_API_KEY}
```

```
export SHOP_API_KEY=운영서버에만있는값
java -jar shop.jar --spring.profiles.active=prod
```

이러면 저장소에는 `${SHOP_API_KEY}`라는 이름만 남고, 값은 운영 서버를 관리하는 사람만 압니다. 키를 바꿀 때도 환경변수만 바꾸고 재기동하면 되고 코드 배포는 필요 없습니다.

서버가 많거나 키를 주기적으로 바꿔야 하면 Vault나 AWS Secrets Manager 같은 비밀 저장소에서 기동할 때 읽어 옵니다. 쿠버네티스라면 Secret을 환경변수로 넣습니다.

이미 소스에 키가 커밋돼 있었다면, 코드에서 지우는 것만으로는 부족합니다. Git 이력에 남아 있으니 키 자체를 새로 발급해야 합니다.

---

## 8. 바꾼 뒤 쓰는 쪽

```java
// 전
if (Shop_Constant.ORDER_PAID.equals(order.getStatus())) {
    String url = Shop_Constant.CDN_DOMAIN + order.getThumbnailPath();
    headers.add(Shop_Constant.API_KEY_HEADER, Shop_Constant.API_KEY_VALUE);
}

// 후
if (order.getStatus() == OrderStatus.PAID) {
    String url = props.cdnDomain() + order.getThumbnailPath();
    headers.add(ShopApiHeaders.API_KEY, props.apiKey());
}
```

코드값은 타입이 막아 주고, 주소는 실행 환경이 정해 주고, 비밀값은 저장소 밖에 있습니다. 거대한 `Shop_Constant` 하나 대신 `OrderStatus`, `PayMethod`, `ShopApiHeaders`, `ShopProperties`가 각자 맡은 값만 들고 있습니다.

---

## 정리

- 상수 클래스 하나에 코드값, 주소, 키, 문구를 다 몰면 환경 전환을 주석으로 하게 되고, 값 하나에 재배포가 필요하고, 비밀값이 Git에 남습니다.
- `static final String` 리터럴은 쓰는 쪽 클래스에 복사됩니다. 상수 클래스만 다시 컴파일해서 바꿔 끼우면 쓰는 쪽은 옛날 값을 씁니다.
- 정해진 목록의 코드값은 enum으로 둡니다. 타입이 잘못된 코드를 막고, 상태에 붙은 규칙도 enum 안에 둡니다. DB와는 `fromCode`와 TypeHandler로 잇습니다.
- 환경과 상관없는 고정값만 기능 가까이의 작은 `final class`에 둡니다.
- 환경마다 다른 값은 프로필별 설정 파일에 두고 `@ConfigurationProperties`로 묶어 주입받습니다. 같은 빌드 결과물을 모든 환경에 그대로 올립니다.
- 비밀값은 설정 파일에도 적지 않고 환경변수나 비밀 저장소에서 받습니다.

> [!quote] 한 줄 요약
> 코드와 함께 바뀌는 값은 코드(enum, 상수)에, 환경과 함께 바뀌는 값은 설정에, 아무도 보면 안 되는 값은 저장소 밖에 둡니다.

외울 골격

- 기준: 환경마다 다른가, 코드와 상관없이 바뀌나
- 코드값은 enum: 타입 안전, `fromCode`, 상태 규칙은 메서드로, MyBatis는 TypeHandler
- 고정값은 작은 `final class`: private 생성자, getter 없음, 상수 인터페이스 안 씀
- 환경값은 프로퍼티: `application-{profile}.yml`, `@ConfigurationProperties`, `@Validated`로 기동 시 실패
- 비밀값은 `${ENV}`: 환경변수, Vault, 이미 커밋됐으면 재발급
- 함정: 컴파일 타임 상수는 쓰는 쪽에 복사된다

> [!question]- 상수 클래스에 도메인 주소를 넣으면 무엇이 문제인가요?
> 환경마다 주소가 달라야 하는데 코드에 하나만 박혀 있어서, 주석을 바꾸거나 코드를 고쳐서 전환하게 됩니다. 주소 하나 바꾸려고 다시 빌드하고 배포해야 하고, 잘못 커밋되면 운영이 개발 주소를 바라봅니다.

> [!question]- 상수 클래스의 값만 고쳐서 그 클래스 파일만 다시 배포하면 어떻게 되나요?
> `static final String`을 리터럴로 초기화한 컴파일 타임 상수는 쓰는 쪽 클래스에 값이 복사돼 들어갑니다. 그래서 쓰는 쪽 클래스를 다시 컴파일하지 않으면 계속 옛날 값을 씁니다.

> [!question]- 코드값을 String 상수 대신 enum으로 두면 무엇이 좋아지나요?
> 메서드가 enum 타입만 받으니까 다른 그룹의 코드를 넣으면 컴파일 에러가 납니다. 상태에 붙은 규칙(취소 가능 여부 등)을 enum 메서드로 두면 조건문이 흩어지지 않고 한 곳만 고치면 됩니다.

> [!question]- DB에는 OS010이 저장돼 있는데 enum을 어떻게 이어 붙이나요?
> enum에 코드값 필드와 `fromCode` 메서드를 두고, MyBatis면 TypeHandler에서 읽을 때 `fromCode`, 쓸 때 `getCode()`를 부르게 합니다.

> [!question]- 상수와 프로퍼티의 근본적인 차이는 무엇인가요?
> 상수는 컴파일할 때 값이 정해지고 프로퍼티는 실행할 때 정해집니다. 그래서 프로퍼티를 쓰면 같은 빌드 결과물을 여러 환경에 올리고 프로필만 바꿔 실행할 수 있습니다.

> [!question]- @ConfigurationProperties에 @Validated를 붙이는 이유는 무엇인가요?
> 필수 설정이 빠졌을 때 서버가 기동 단계에서 바로 실패하게 하려는 것입니다. 빈 값으로 떠서 운영 중에 오류가 나는 것보다 빨리 알 수 있습니다.

> [!question]- API 키는 application-prod.yml에 적어 두면 되지 않나요?
> 설정 파일도 저장소에 들어가니 소스에 적은 것과 같습니다. 파일에는 `${SHOP_API_KEY}`처럼 자리만 두고 값은 환경변수나 비밀 저장소에서 받습니다. 이미 커밋된 키는 Git 이력에 남으니 새로 발급해야 합니다.
