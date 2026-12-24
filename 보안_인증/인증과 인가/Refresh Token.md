JWT Refresh Token에 대해 정리해보겠습니다. Refresh Token을 이해하려면 먼저 토큰의 생명주기를 알아야 합니다.

## 1. 생명주기
```
[로그인 시점]
    POST /api/auth/login
    ← 응답:
       • access token  → 응답 body로 받음 → JS 메모리에 저장
       • refresh token → Set-Cookie (HttpOnly) → 브라우저가 자동 보관
                         JS는 절대 못 읽음

  [API 호출할 때마다]
    fetch('/api/employees', {
      headers: { Authorization: `Bearer ${memoryAccessToken}` }
    })

  [access token 만료 (예: 15분)]
    → 401 응답 받음
    → POST /api/auth/reissue (credentials: 'include' → 쿠키 자동 동봉)
    ← 새 access token → 메모리 갱신
    → 원래 요청 재시도

  [새로고침 / 새 탭]
    → 메모리 날아감 (access token 사라짐)
    → 부팅 시 자동으로 POST /api/auth/reissue
    ← 새 access token → 메모리에 채움
    → 사용자는 로그인 유지된 것처럼 느낌

  [로그아웃 / refresh token도 만료]
    → /reissue 호출 시 401
    → 로그인 페이지로
```

로그인 시점에 access token과 refresh token을 함께 생성합니다. refresh token은 유효기간을 길게 잡고 쿠키로 사용자에게 전달하는 반면, access token은 응답 body로 전달한다는 점이 중요합니다. access token은 SPA 프론트엔드에서 메모리에만 저장해 사용하므로 JS에 노출되는 문제를 근본적으로 막을 수 있습니다.

이후 API를 호출할 때마다 access token을 헤더에 붙여 보내면 인증이 이뤄집니다. access token이 만료되면 401을 받게 되는데, 이때 refresh token으로 access token을 재발급받아 원래 요청을 재시도하면 사용자 입장에서는 인증이 끊김 없이 이어진 것처럼 동작합니다.

SPA에서 새로고침이나 새 탭 진입 시에도 부팅 시점에 자동으로 refresh token을 사용해 access token을 받아오므로, 로그인 상태가 자연스럽게 유지됩니다.


### 그럼 refresh token 없이 access token만 쓰면 되는 거 아닌가?

자연스럽게 떠오를 수 있는 질문입니다. access token이 탈취된 상황과 refresh token이 탈취된 상황을 비교해보겠습니다.

**access token 탈취**
```
사용자
access token ------------------------ 서버 (인증)

공격자
access token 탈취 후 ----------------- 서버 (인증)
```
한번 탈취되면 별다른 제재 없이 그대로 사용 가능합니다.
대응법은 사실상 없으며, 토큰 만료 시점까지 계속 악용될 수 있습니다.


**refresh token (RTR, Refresh Token Rotation)**
```
정상 유저 (A)       공격자 (B)         서버
     │                  │               │
     │── RT 탈취 ──────→│               │  (XSS/MITM 등으로 유출)
     │                  │── /reissue ──→│ 새 AT+RT 발급
     │                  │               │ Redis: 새 RT로 교체
     │                  │               │
     │── /reissue ─────────────────────→│ RT 검증
     │                  │               │ Redis 저장값 != 요청 RT
     │←── 401 ──────────────────────────│ 탈취 감지!
```
공격자가 refresh token을 탈취해 새 access token을 발급받았다고 가정합시다. 그 직후 서버의 Redis에는 새 RT가 저장되므로, 정상 사용자가 (자신이 들고 있던 옛 RT로) 재발급을 요청하면 Redis의 RT와 일치하지 않아 탈취 정황을 감지할 수 있습니다.

이때 서버가 취할 수 있는 대응은 다음과 같습니다.
```java
String savedRt = redisTemplate.opsForValue().get("RT:" + userId);
if (!rt.equals(savedRt)) {
    // 주의: 이미 누군가 RT를 사용했다 = 탈취 의심
    // 해당 유저의 모든 RT 삭제 → 강제 재로그인
    redisTemplate.delete("RT:" + userId);
    throw new TokenStealingException("모든 세션을 만료시켰습니다");
}
```


## 2. Refresh Token 운용 방식

#### 언제 생성하나?
```java
// AuthService
public TokenResponse login(LoginRequest request) {
    // 인증 처리 ...

    String accessToken  = jwtProvider.createAccessToken(userId);
    String refreshToken = jwtProvider.createRefreshToken(userId);
}
```
로그인 시점에 refresh token을 생성합니다.

#### 어디에 저장하나?
```java
// Redis에 저장: key=userId, value=RT, TTL=7일
redisTemplate.opsForValue()
    .set("RT:" + userId, refreshToken, 7, TimeUnit.DAYS);
```
DB 혹은 Redis에 저장합니다. 빠른 조회와 TTL 관리가 필요하므로 보통 Redis를 선호합니다.


#### 사용자에게는 어떻게 전달하나?
```java
// RT는 HttpOnly Cookie로 전달
ResponseCookie cookie = ResponseCookie.from("refresh_token", refreshToken)
    .httpOnly(true)
    .secure(true)
    .sameSite("Strict")
    .path("/api/auth/reissue")  // reissue 엔드포인트에만 전송
    .maxAge(Duration.ofDays(7))
    .build();

response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
```
HttpOnly 쿠키에 담아 전달해 JS에서 접근할 수 없도록 합니다.

#### access token은 어떻게 전달하나?
```java
return new TokenResponse(accessToken); // AT만 Body로
```
access token은 응답 body로 단 한 번 전달합니다. 클라이언트는 이 값을 메모리에만 두고 사용합니다.
