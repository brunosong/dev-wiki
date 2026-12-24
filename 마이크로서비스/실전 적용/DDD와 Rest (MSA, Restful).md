# DDD와 Rest (MSA, Restful)

도메인 주도 설계를 도입해 프로젝트를 개발하던 중 rest를 지키는 문제에 부딪혔습니다. 리소스 방식과 컨텍스트 방식, 그리고 MSA 환경에서의 선택을 정리했습니다.

---

## 문제

예를 들어 `/api/offers`라는 리소스가 있습니다. 지금 하는 프로젝트는 구인구직 사이트라 이 리소스가 여러 의미로 쓰일 수 있습니다.

- 일반 회원 : 자신이 이력서를 공개해서 기업으로부터 `offer를 받은` 기록
- 기업 회원 : 기업회원이 개인이 공개한 이력서를 보고 `offer를 요청` 기록

비즈니스 입장에서 DDD를 적용하면 기업 도메인은 `company/offers`, 이력서(구직자) 도메인은 `resume/offers`가 될 수 있습니다.

실질적으로 리소스 앞에 context가 붙습니다. 이런 상황에서 어떻게 하는 게 맞는지 정리해 봅니다.

---

## 권한

현재 스프링 시큐리티를 사용해서 URI를 이용하여 권한을 부여하고 있습니다.

### 리소스 방식

`/api/offers`에 권한을 주려면 어떻게 해야 할까요? 일반회원은 기업회원의 offers에 들어갈 수 없어야 합니다.

1. `/api/offers/job-seeker` ,  `/api/offers/company`
    - 리소스 다음에 컨텍스트를 줘서 처리해도 안 될 것은 없어 보입니다.
    - url 매핑을 `/api/offers/company**`로 잡아서 처리할 수 있습니다. 다만 `api/offers` URL은 권한을 줄 수는 있어도 URL만으로 일반회원과 기업회원을 구분할 수는 없습니다.
    - 하지만 이렇게 쓰는 건 restful하지 않습니다. rest는 계층적 소유를 나타냅니다.
    - 실제로는 "오퍼의 회사?", "오퍼의 구직자?"라는 의미로 읽힙니다.
2. `api/offers`
    - 프론트엔드에서는 일반회원의 오퍼를 볼 때도 /offers, 기업회원의 오퍼를 볼 때도 /offers가 됩니다.
    - 그래서 offers 요청을 처리하는 백엔드에서 권한을 분리해 API를 제공해야 합니다.

### 컨텍스트 방식

1. `/api/job-seeker/offers`
    - 컨텍스트를 먼저 정의하면 권한을 설정하기가 훨씬 쉬워집니다. `/api/companies/**`는 기업회원만 접근할 수 있게 막으면 되기 때문입니다.
    - 다만 프론트엔드 입장에서는 컨텍스트가 붙기 때문에 순수 rest가 되지 않습니다.

---

## MSA 환경

여기서 또 생각해 볼 것은 MSA 환경에서는 어떻게 해야 하느냐입니다. 일반적인 MSA에서는 url 앞의 context로 서비스를 구분합니다. 그래서 프론트엔드는 `/api/job-seeker/offers`를 호출해야 하고, 순수 REST는 아니라고 볼 수 있습니다.

또는 `/api/offers`로 요청이 오면 offer-service로 라우팅할 수 있습니다. 리소스 자체를 서비스에 연결해 버리는 것입니다. 하지만 결국 offer라는 컨텍스트가 되어 버립니다. 제가 하는 채용 서비스에 쓰기에는 부담스럽습니다.

그럼 `/api/job-seeker`를 그냥 리소스로 보면 되지 않느냐고 생각할 수 있습니다.

### /api/job-seeker를 보는 두 가지 관점

관점 1: 컨텍스트

```
/api/job-seeker/offers      // "구직자 컨텍스트의 offers"
/api/company/offers         // "기업 컨텍스트의 offers"

// 의미: 기능적 그룹핑
```

관점 2: 리소스

```
/api/job-seekers/me/offers   // "나(현재 로그인한 구직자)의 offers"
/api/companies/me/offers     // "우리 회사(현재 로그인한 회사)의 offers"

// 의미: 리소스 계층 구조
```

순수 REST에서는 /me 패턴을 씁니다.

```
// ===== GitHub API 실제 사례 =====
GET /user                    // 현재 인증된 사용자 (나)
GET /user/repos              // 내 저장소들
GET /users/{username}        // 특정 사용자
GET /users/{username}/repos  // 특정 사용자의 저장소들

// ===== Spotify API =====
GET /me                      // 현재 사용자
GET /me/playlists            // 내 플레이리스트
GET /users/{user_id}         // 특정 사용자
GET /users/{user_id}/playlists

// ===== Facebook Graph API =====
GET /me                      // 내 정보
GET /me/posts                // 내 게시물
GET /{user-id}/posts         // 특정 사용자 게시물
```

---

## 관리자

관리자에서 쓰는 Rest Api는 또 다른 관점을 가집니다. `/api/job-seekers`

확인 필요: 이 부분은 아직 정리하지 못했습니다.
