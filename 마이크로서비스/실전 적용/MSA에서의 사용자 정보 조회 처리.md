# MSA에서의 사용자 정보 조회 처리

이 문서는 실제 프로젝트에서 쓰던 설계를 정리한 것입니다. 지금은 모놀리식(호스트 + 라이브러리 모듈) 구조이지만, 나중에 실제 MSA로 쪼개질 때 그대로 이어지도록 사용자 신원(인증된 사용자 정보)을 어떻게 주고받게 만들었는지를 설명합니다.

> [!tip] 핵심 목표 (이것만은)
> 도메인 코드(컨트롤러, 서비스)는 인증 방식을 모르게 두고, **신원을 받는 통로만 한 곳에 캡슐화**하는 것입니다. 그래야 MSA로 전환할 때 그 한 곳만 바꾸면 됩니다.

> [!info] 미리 알아둘 용어
> - **JWT**: 인증서버가 서명해 발급하는 토큰입니다. 안에 사용자 식별자, 권한 같은 정보(클레임)가 들어 있습니다.
> - **JWKS**: 인증서버의 공개키 모음입니다. 서비스는 이걸로 JWT 서명을 검증하며, 캐시해 두면 매번 인증서버에 묻지 않아도 됩니다.
> - **게이트웨이**: 시스템의 입구입니다. 들어오는 요청의 토큰을 검증하고 알맞은 서비스로 보냅니다.
> - **거친 단위 인가(coarse-grained)**: "이 사람이 이 자원 영역에 접근해도 되는가" 수준의 권한 판단(스코프/롤, URL 단위)입니다. 반대로 "이 자원이 본인 것인가" 같은 세밀한 판단은 도메인 서비스가 합니다.
> - **신뢰 헤더**: 게이트웨이가 토큰 검증 후 서비스로 넘기며 붙이는 `X-User-Id` 같은 헤더입니다. 외부에서 위조해 보낸 같은 이름의 헤더는 게이트웨이가 제거하거나 덮어씁니다.
> - **CallerInfo / @CurrentUser / ArgumentResolver**: 우리 설계에서 신원을 컨트롤러로 넘기는 통로입니다. 4장에서 설명합니다.

## 1. 실제 MSA에서 신원은 어떻게 흐르나

먼저 진짜 MSA 환경에서 신원이 어떻게 흘러가는지부터 봅시다.

```
[클라이언트] --로그인--> [인증서버] --발급--> JWT(서명된 토큰)
[클라이언트] --토큰 지참--> [게이트웨이] --검증 + 거친 단위 인가--> [서비스]
```

- 토큰 검증은 **엣지(게이트웨이)에서 한 번만** 합니다. 여기서 서명, 만료, 거친 단위 권한(스코프/롤)을 확인합니다.
- 서비스는 보통 사설망 안에 있어 게이트웨이를 통해서만 도달할 수 있습니다. 그래서 서비스는 게이트웨이를 신뢰합니다.
- 서비스는 매 요청마다 인증서버에 다시 묻지 않습니다. **이 점이 핵심입니다.**

## 2. 서비스가 사용자 정보를 받는 방법

표준적인 방식은 두 가지인데, 둘 다 인증서버를 다시 조회하지 않습니다.

### (A) 게이트웨이가 신뢰 헤더 주입

게이트웨이가 토큰을 검증한 뒤 `X-User-Id`, `X-User-Roles`, `X-Channel` 같은 헤더를 붙여 서비스로 보냅니다. 클라이언트가 직접 보낸 `X-User-*` 헤더는 게이트웨이가 제거하거나 덮어쓰기 때문에 위조를 막을 수 있습니다. 서비스는 헤더만 읽으면 되니 언어와 무관하고 가장 가볍습니다.

### (B) JWT 릴레이 (resource-server)

게이트웨이가 토큰을 그대로 통과시키고, 각 서비스가 인증서버의 공개키(JWKS)로 **서명만 로컬에서 검증**한 뒤 클레임을 읽습니다. 공개키는 캐시해 두므로 인증서버에 매 요청 가지는 않습니다.

> [!note] "인증서버에 매번 요청해서 받아오나?"
> 대부분 **아니오**입니다. (A)는 헤더만 읽고, (B)도 공개키를 캐시해 로컬에서 검증합니다. opaque 토큰을 introspection 하는 경우에만 인증서버에 묻는데, 그것마저도 캐시합니다.

## 3. portal인지 admin인지 구분

어느 앱에서 들어온 요청인지도 인증서버를 다시 조회하지 않고 **토큰이나 헤더로** 구분합니다.

- **토큰 클레임**: `aud`, `azp`/`client_id`, `scope`/`roles`, 또는 커스텀 `channel`.
- **게이트웨이 주입 헤더**: 어느 라우트로 들어왔는지에 따라 `X-Channel: portal|admin`.

사실 실무에서는 "어느 앱이냐"보다 **"누구이고 무슨 역할이냐"**가 더 중요한 경우가 많습니다. 같은 `/resumes` 라도 버디(customer 토큰, 소유권 규칙)와 admin(staff 토큰, 임의 조회)은 role/scope로 갈립니다. 채널 자체가 필요할 때만 그때 `channel` 클레임이나 헤더를 보면 됩니다.

## 4. 지금 우리 설계 (모놀리식이지만 MSA 호환)

이제 우리가 실제로 어떻게 짜 두었는지 봅시다.

### 호스트가 게이트웨이 역할

지금은 모듈이 따로 배포된 게 아니라 **호스트(admin/portal) 프로세스 안에 라이브러리로** 들어가 있습니다. 외부에 열린 입구는 admin 앱과 portal 앱 둘뿐이고, 그 입구에서 호스트의 Spring Security가 인증(JWT 검증, SecurityContext 구성)과 URL 인가를 담당합니다. 다시 말해 **호스트가 곧 게이트웨이이자 엣지 인증** 역할을 합니다. 프론트는 자기 호스트로만 요청하고 모듈을 직접 호출하지 않습니다(지금은 모듈이 따로 떠 있지 않으니 이건 자동으로 지켜집니다).

호스트가 게이트웨이 역할을 한다는 건, 모듈을 import하면 그 모듈의 컨트롤러가 전부 컴포넌트 스캔으로 켜진다는 뜻이기도 합니다. 그래서 **어떤 엔드포인트를 노출하고 막을지를 호스트의 보안정책으로 직접 통제**해야 합니다.

### 서비스 모듈은 인증을 모른다 (auth-agnostic)

서비스 모듈(예: `recruitment-service`)은 `SecurityContext`나 `@AuthenticationPrincipal`을 읽지 않습니다. 대신 도메인 메서드가 신원을 **명시적인 인자로** 받습니다.

```java
// recruitment-service: 신원을 인자로 받음. 시큐리티 의존 없음.
resumeCommandService.createResume(customerUuid, command);
```

자원 소유권(본인 것인가) 검증은 넘겨받은 신원을 가지고 서비스가 도메인 규칙으로 처리합니다(`resume.customerUuid == customerUuid`). RBAC 같은 거친 단위 인가는 호스트가 맡습니다.

> [!tip] 왜 모듈을 인증에서 떼어 놓나
> 같은 모듈을 portal과 admin 두 호스트가 함께 쓰고, 나중에는 단독 MSA가 될 예정이기 때문입니다. 모듈이 특정 인증 메커니즘에 묶이면 안 되고, 신원은 **호출자가 넘겨주는 값**이어야 합니다.

### 시큐리티에서 컨트롤러로 신원 전달: CallerInfo + @CurrentUser + Resolver

호스트 컨트롤러는 시큐리티 코드 없이 신원을 받습니다. 이때 전달의 정석이 `HandlerMethodArgumentResolver`입니다. 이게 바로 게이트웨이가 토큰을 검증한 뒤 핸들러로 신원을 넘겨주는 그 자리의 **모놀리식 버전**이라고 보면 됩니다.

```
[Security 필터체인]            앞단 인증/인가 (게이트웨이 역할)
        |
        v
[CurrentUserArgumentResolver]  신원을 꺼내 @CurrentUser CallerInfo 로 주입 (전달 지점)
        |
        v
[컨트롤러]                     시큐리티 import 0. CallerInfo 받아 customerUuid 를 도메인 서비스에 넘김
```

```java
// 호스트 컨트롤러: 시큐리티 코드 없음
@PostMapping
public ResponseEntity<...> create(@CurrentUser CallerInfo caller, @RequestBody ResumeCommand cmd) {
    return ResponseEntity.ok(resumeCommandService.createResume(caller.customerUuid(), cmd));
}
```

세 조각의 역할은 이렇습니다.

- **CallerInfo**: 시큐리티 의존이 없는 평범한 값 객체입니다(`userId`, `customerUuid` 또는 `esntlId`, `roles`, `channel` 등).
- **@CurrentUser**: spring-security 애노테이션이 아니라 **호스트가 직접 소유한 마커**입니다. 덕분에 컨트롤러가 시큐리티에 묶이지 않습니다.
- **CurrentUserArgumentResolver**: 신원을 어디서 뽑아 오는지 아는 **유일한 곳**입니다. 지금은 호스트 인증에서 뽑고(portal은 JWT 쿠키 → `LoginUserHelper`, admin은 `SecurityContext`), MSA에서는 게이트웨이가 박은 헤더에서 읽게 됩니다.

> [!warning] @AuthenticationPrincipal을 안 쓴 이유
> 그걸 쓰면 컨트롤러에 `org.springframework.security.*` import가 박혀, 그 컨트롤러를 **시큐리티 없는 서비스로 옮길 수 없게** 됩니다. 반면 커스텀 `@CurrentUser` + 리졸버는 신원의 출처를 한 곳에 가둬 두고, 컨트롤러를 시큐리티에서 떼어 놓습니다.

## 5. 지금에서 MSA로 가는 매핑

지금 구조의 각 조각이 MSA로 가면 어디에 대응되는지 정리하면 다음과 같습니다.

| 관심사 | 지금 (모놀리식) | MSA 전환 후 |
| --- | --- | --- |
| 인증(토큰 검증) | 호스트 Security 필터체인 | 인증서버 + 게이트웨이 |
| 거친 단위 인가(RBAC/URL) | 호스트 보안정책 | 게이트웨이 라우팅 규칙 |
| 신원 출처 | SecurityContext / JWT 쿠키 | 게이트웨이가 박은 신뢰 헤더(`X-User-Id` 등) |
| 신원을 꺼내는 코드 | `CurrentUserArgumentResolver` | 같은 리졸버, 출처만 헤더로 교체 |
| 컨트롤러 | `@CurrentUser CallerInfo` | 무수정 |
| 도메인 서비스 | `method(customerUuid, ...)` | 무수정 |

결국 바뀌는 곳은 **리졸버 내부(그리고 필요하면 헤더를 읽는 얇은 필터) 한 곳**뿐입니다. 컨트롤러와 도메인 서비스 시그니처는 그대로 둡니다.

## 6. MSA 분리 시 반드시 챙길 것

호스트(admin 또는 portal)를 독립 서비스로 쪼갤 때는 다음 네 단계를 지켜야 합니다.

1. 그 호스트의 `CallerInfo`, `@CurrentUser`, `CurrentUserArgumentResolver`를 분리되는 서비스로 **함께 가져갑니다.** 이 셋을 공용 모듈에 두지 않고 호스트마다 복제해 둔 이유가 바로 이것입니다. 각 서비스가 자기 신원 처리를 독립적으로 소유하고 손볼 수 있어야 하기 때문입니다.
2. **리졸버의 신원 출처만** 바꿉니다. 호스트 인증(SecurityContext/쿠키)에서 게이트웨이가 박은 헤더(`X-User-Id` 등)로 교체합니다.
3. 그 서비스에서는 무거운 로그인/Security 필터체인을 들어내고, **헤더를 읽는 얇은 단계만** 남깁니다.
4. 컨트롤러와 도메인 서비스는 **손대지 않습니다.**

> [!warning] 이 네 단계가 안 지켜지면
> 신원 처리가 서비스에 따라가지 못해서, 그 서비스는 단독으로 뜨지 못합니다.

## 7. 신뢰 모델과 보안 주의

헤더만 읽고 서비스 안에서 인증을 따로 돌리지 않는 방식(2-A)이 안전한 이유는 두 가지 전제가 받쳐 주기 때문입니다.

- **네트워크 격리**: 서비스가 외부에 직접 노출되지 않고, 게이트웨이를 통해서만 도달할 수 있습니다.
- **헤더 정리**: 게이트웨이가 클라이언트發 `X-User-*` 헤더를 제거하거나 덮어씁니다.

만약 사내망 안에서도 서로 못 믿는 zero-trust로 가야 한다면, 서비스에 로그인은 두지 않되 **JWT 서명만 로컬에서 재검증하는 얇은 단계(2-B)**를 추가합니다. 공개키 캐시 덕분에 인증서버를 다시 조회하지 않으면서도, 헤더 위조나 게이트웨이를 우회한 직접 호출까지 막을 수 있습니다. 보통 내부 MSA는 헤더 신뢰로 시작하고, 민감한 서비스만 JWT 재검증을 켜는 식으로 갑니다.

> [!warning] import하면 admin성 엔드포인트까지 다 켜진다
> 호스트가 모듈을 import하면 그 모듈의 admin성 엔드포인트까지 전부 켜집니다. 그래서 호스트(게이트웨이)는 자기 클라이언트에게 노출할 엔드포인트를 보안정책으로 직접 통제해야 합니다.
>
> 예를 들어 portal이 `recruitment-service`를 import하면, recruitment의 `/api/resumes`(customerUuid 파라미터만 받고 소유권 검증이 없음)가 portal에도 켜집니다. 이게 버디에게 무방비로 열리지 않도록 막고, 버디는 `/api/my/resumes`(인증 + 소유권)를 쓰게 합니다.

## 8. 코드 위치

- **portal**: `portal.config.security.{CallerInfo, CurrentUser, CurrentUserArgumentResolver}`, 등록은 `portal.config.EgovLoginWeb#addArgumentResolvers`. 신원 출처는 `portal.config.LoginUserHelper`(JWT 쿠키의 `uniqId` = customerUuid).
- **admin**: `admin.manage.config.security.{CallerInfo, CurrentUser, CurrentUserArgumentResolver}`, 등록은 `admin.manage.config.WebConfig#addArgumentResolvers`. 신원 출처는 `JwtAuthenticationFilter`가 채운 `SecurityContext`(principal=email, credentials=esntlId).
- **버디 적용 예**: `portal.bff.recruitment.MyResumeApiController`(`/api/my/resumes`)가 `@CurrentUser`로 customerUuid를 받아 `recruitment-service`의 도메인 서비스에 전달.
- **관련 규칙**: `CLAUDE.md` 9장 (서비스 라이브러리는 MSA 승급 전제, 핵심 로직은 service 안에, 모듈은 인증을 모르고 신원을 인자로 받음).

## 정리

- 신원을 받는 통로(`CallerInfo` + `@CurrentUser` + 리졸버)를 **한 곳에 캡슐화**하고, 컨트롤러와 도메인 서비스는 인증을 모르게 둡니다.
- 도메인 서비스는 신원을 **인자로 받고**, 소유권은 도메인 규칙으로, 거친 단위 인가는 호스트(게이트웨이)가 처리합니다.
- MSA 전환 시 바뀌는 곳은 **리졸버의 신원 출처 한 곳**(SecurityContext/쿠키 → 게이트웨이 신뢰 헤더)뿐이고, 컨트롤러와 도메인 서비스는 그대로 둡니다.
- 서비스는 인증서버를 매 요청 조회하지 않습니다. 헤더 신뢰(2-A)로 시작하고, zero-trust가 필요한 민감 서비스만 JWT 로컬 재검증(2-B)을 켭니다.
- 호스트가 모듈을 import하면 모듈의 엔드포인트가 전부 켜지므로, **노출 범위는 호스트 보안정책으로 직접 통제**합니다.
