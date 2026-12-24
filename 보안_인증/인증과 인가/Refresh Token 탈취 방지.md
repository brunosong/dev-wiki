# Refresh Token 탈취 방지

서버에서 탈취 시도를 감지하고 차단하는 것도 중요하지만, 그 이전에 **쿠키 자체가 탈취되지 않도록 막는 방법**부터 정리합니다.

---

## 1. HttpOnly Cookie

**핵심 개념**
HttpOnly 플래그가 붙은 쿠키는 JavaScript로 접근 자체가 불가능합니다.
```javascript
// 공격자가 XSS로 심은 악성 스크립트
document.cookie        // refresh_token 안 보임
localStorage.getItem() // 여기도 없음
// → 탈취할 방법 자체가 없음
```

**쿠키 플래그 조합**
```
Set-Cookie: refresh_token=xxx;
  HttpOnly;          ← JS 접근 차단
  Secure;            ← HTTPS에서만 전송
  SameSite=Strict;   ← 다른 도메인 요청 시 쿠키 미전송 (CSRF 방어)
  Path=/api/auth/reissue;  ← reissue 엔드포인트에만 전송
  Max-Age=604800     ← 7일
```

#### SameSite 옵션 차이

| 옵션       | 설명                                                       | 실무    |
| -------- | -------------------------------------------------------- | ----- |
| `Strict` | 다른 도메인에서 오는 요청엔 쿠키 아예 미포함                                | 가장 안전 |
| `Lax`    | 사용자가 직접 링크 클릭한 top-level GET만 허용, POST, iframe, AJAX 등은 차단 | 절충안   |
| `None`   | 모두 허용 (Secure 필수)                                        | 위험  |

#### Spring Boot 구현
```java
ResponseCookie cookie = ResponseCookie
    .from("refresh_token", refreshToken)
    .httpOnly(true)
    .secure(true)
    .sameSite("Strict")
    .path("/api/auth/reissue")
    .maxAge(Duration.ofDays(7))
    .build();

response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
```

#### 한계
```
XSS는 막지만 → CSRF는 별도 대응 필요
다만 SameSite=Strict면 CSRF도 거의 차단됨
```

---

## 2. Sender Constraint (발신자 제약)

**핵심 개념**
RT를 발급받은 클라이언트만 사용 가능하도록, RT에 클라이언트 정보를 묶어버리는 방식입니다.
> 탈취해도 "내 것"임을 증명하지 못하면 무효

### 방식들

**방식 A. IP 바인딩**
IP를 토큰에 포함해 검증하는 방법이지만, 기지국 변경이나 네트워크 전환 시 매번 재로그인이 필요해 실무에서는 거의 쓰이지 않습니다.

**방식 B. User-Agent 바인딩**
```java
// RT 발급 시
String ua = request.getHeader("User-Agent");
String uaHash = sha256(ua);

redisTemplate.set("RT:" + userId, refreshToken + "|" + uaHash);

// 재발급 시
String savedHash = getSavedUaHash(userId);
String requestHash = sha256(request.getHeader("User-Agent"));

if (!savedHash.equals(requestHash)) {
    throw new InvalidTokenException(); // UA 다르면 차단
}
```
**한계:** UA는 위조하기 매우 쉽습니다.
```
curl -H "User-Agent: Mozilla/5.0 Chrome/..." → 통과 (막지 못함)
```

**방식 C. 디바이스 핑거프린트 바인딩**
```java
// 클라이언트에서 수집해서 서버로 전송
String fingerprint = hash(
    userAgent +         // 브라우저 종류
    acceptLanguage +    // "ko-KR"
    timezone +          // "Asia/Seoul"
    screenResolution +  // "1920x1080"
    installedFonts +    // 폰트 목록
    canvasFingerprint   // Canvas API 렌더링 값
);
```
수집 항목이 많을수록 위조 난이도가 올라갑니다. 완벽하진 않지만 현실적인 절충안입니다.

**방식 D. mTLS (Mutual TLS) 바인딩 (RFC 8705)**
클라이언트 인증서를 RT에 묶는 방식으로, 인증서 없이는 RT를 사용할 수 없습니다.
```
RT 발급 시 → 클라이언트 인증서의 thumbprint를 RT에 포함
재발급 시 → TLS 핸드셰이크의 인증서 thumbprint 비교
```
```java
// RT payload에 thumbprint 포함
{
  "sub": "userId",
  "cnf": {                        // confirmation claim
    "x5t#S256": "abc123..."       // 인증서 thumbprint
  }
}
```
**장점:** 인증서 없인 물리적으로 사용 불가 → 매우 강력
**단점:** 클라이언트에 인증서 설치가 필요 → 브라우저 앱엔 부적합, **B2B/서버 간 통신**에 주로 사용

#### 실무 선택 기준

| 상황                | 추천                   |
| ----------------- | -------------------- |
| 일반 웹/앱 서비스        | 디바이스 핑거프린트           |
| 보안 중요한 금융앱        | 디바이스 핑거프린트 + 추가 인증   |
| 서버 간 통신           | mTLS                 |
| 간단한 서비스           | HttpOnly Cookie만으로 충분 |

---

## 3. DPoP (Demonstration of Proof-of-Possession), RFC 9449

#### 핵심 개념

```
클라이언트가 공개키/개인키 쌍을 직접 생성
→ RT를 공개키에 묶어버림
→ 요청 시마다 개인키로 서명한 증명을 함께 전송
→ 개인키 없이는 RT 사용 불가
```

> 탈취해도 **개인키가 없으면 쓸모없는 RT**

---

#### 전체 흐름

```
[클라이언트]                          [서버]
    │
    │ 1. 공개키/개인키 쌍 생성 (브라우저 내)
    │    privateKey (절대 외부로 전송 안 함)
    │    publicKey  (서버에 전달)
    │
    │── 로그인 + publicKey ──────────→ RT 발급
    │                                   RT에 publicKey thumbprint 묶음
    │← RT 발급 ────────────────────────│
    │
    │ 2. 재발급 요청 시
    │    DPoP Proof 생성 (privateKey로 서명)
    │    = "나 이 키 가진 사람 맞아" 증명서
    │
    │── RT + DPoP Proof ─────────────→ 검증
    │                                   ① RT의 thumbprint == DPoP의 publicKey?
    │                                   ② DPoP 서명 유효한가?
    │                                   ③ DPoP 재사용 아닌가? (nonce 확인)
    │← 새 AT ──────────────────────────│
```

---

#### DPoP Proof 구조 (JWT)

```json
// Header
{
  "typ": "dpop+jwt",
  "alg": "ES256",
  "jwk": {              // 공개키 포함
    "kty": "EC",
    "x": "...",
    "y": "..."
  }
}

// Payload
{
  "htm": "POST",                            // HTTP 메서드
  "htu": "https://api.example.com/reissue", // 요청 URL
  "iat": 1234567890,                        // 발급 시각
  "jti": "unique-id-abc"                    // 재사용 방지 nonce
}

// Signature: privateKey로 서명
```

---

#### 클라이언트 구현 (브라우저 Web Crypto API)

```javascript
// 1. 키쌍 생성 (최초 1회)
const keyPair = await crypto.subtle.generateKey(
    { name: "ECDSA", namedCurve: "P-256" },
    false,        // ← 개인키 외부 export 불가!
    ["sign", "verify"]
);

// 2. DPoP Proof 생성 (요청마다)
async function createDpopProof(method, url) {
    const header = {
        typ: "dpop+jwt",
        alg: "ES256",
        jwk: await exportPublicKey(keyPair.publicKey)
    };
    const payload = {
        htm: method,
        htu: url,
        iat: Math.floor(Date.now() / 1000),
        jti: crypto.randomUUID()  // 매 요청마다 다른 값
    };
    return signJwt(header, payload, keyPair.privateKey);
}

// 3. 요청 시 헤더에 포함
fetch("/api/auth/reissue", {
    headers: {
        "DPoP": await createDpopProof("POST", "/api/auth/reissue")
    },
    credentials: "include" // RT 쿠키 포함
});
```

---

#### 서버 검증 (Spring Boot)

```java
@PostMapping("/reissue")
public TokenResponse reissue(
    @CookieValue("refresh_token") String rt,
    @RequestHeader("DPoP") String dpopProof
) {
    // 1. DPoP Proof에서 공개키 추출
    PublicKey publicKey = extractPublicKey(dpopProof);

    // 2. DPoP 서명 검증
    if (!verifySignature(dpopProof, publicKey)) {
        throw new InvalidDpopException();
    }

    // 3. RT의 thumbprint == DPoP 공개키 thumbprint?
    String rtThumbprint = getThumbprintFromRt(rt);
    String dpopThumbprint = computeThumbprint(publicKey);
    if (!rtThumbprint.equals(dpopThumbprint)) {
        throw new InvalidDpopException(); // 키쌍 불일치
    }

    // 4. jti 재사용 체크 (Redis로 단기 보관)
    if (redisTemplate.hasKey("DPOP_JTI:" + jti)) {
        throw new DpopReplayException();
    }
    redisTemplate.set("DPOP_JTI:" + jti, "used", 1, TimeUnit.MINUTES);

    // 검증 통과 → 새 AT 발급
    return new TokenResponse(jwtProvider.createAccessToken(userId));
}
```

---

#### Sender Constraint vs DPoP 비교

|              | 디바이스 핑거프린트 | DPoP             |
| ------------ | ---------- | ---------------- |
| 위조 가능성       | 어느 정도 가능   | 사실상 불가 (개인키)     |
| 구현 복잡도       | 낮음         | 높음               |
| 브라우저 지원      | 모두         | Web Crypto API 필요 |
| 표준           | 없음         | RFC 9449       |
| 실무 사용        | 많음         | 증가 추세            |

---

#### DPoP의 핵심 강점

```
개인키는 브라우저 메모리에서 export 불가 옵션으로 생성
→ XSS로도 개인키 탈취 불가
→ RT를 가져가도 서명을 못 만듦
→ 그냥 쓸모없는 문자열
```

---

## 4. RT 유효기간 짧게

#### 핵심 개념

```
탈취를 완전히 막을 수 없다면
→ 탈취되더라도 피해 시간을 최소화
```

> 기술적 방어가 아닌 **시간적 방어**

#### 유효기간 전략

| 서비스 성격         | AT      | RT      |
| ------------- | ------- | ------- |
| 일반 웹서비스       | 15분~1시간 | 7일~30일  |
| 금융/보안 중요      | 5~15분   | 1~24시간  |
| 관리자 페이지       | 5분      | 1~4시간   |
| 모바일 앱 (자동로그인) | 30분     | 90일~1년  |

#### 유효기간을 짧게 잡을 때의 UX 문제

```
RT 1시간짜리 서비스 → 1시간마다 재로그인
→ 사용자 불편
```

**해결책: Silent Refresh**

```
[클라이언트]                    [서버]
    │
    │ AT 만료 5분 전 감지 (타이머)
    │── /reissue 자동 호출 ──────────→
    │← 새 AT + 새 RT ────────────────│
    │
    │ 사용자는 아무것도 못 느낌
```

```javascript
// AT 디코딩해서 만료 시각 확인
function scheduleRefresh(accessToken) {
    const { exp } = parseJwt(accessToken);
    const now = Date.now() / 1000;
    const delay = (exp - now - 300) * 1000; // 만료 5분 전

    setTimeout(async () => {
        const res = await fetch("/api/auth/reissue", {
            method: "POST",
            credentials: "include" // RT 쿠키 자동 포함
        });
        const { accessToken: newAt } = await res.json();
        // 새 AT을 메모리에 저장하는 처리...
        scheduleRefresh(newAt); // 재귀적으로 반복
    }, delay);
}
```

#### 유효기간 + RTR 조합

```
RT 유효기간 1시간 + RTR
→ 탈취 후 1시간 내 미사용 시 자동 만료
→ 사용 시도하면 RTR로 감지
→ 피해 window가 매우 좁아짐
```


#### 활동 기반 RT 갱신 (Sliding Expiration)

```
사용자가 활동 중이면 RT 유효기간 계속 연장
비활동 시 짧은 시간 내 만료
```

```java
// 재발급 시 Redis TTL 갱신
redisTemplate.set(
    "RT:" + userId,
    newRefreshToken,
    7, TimeUnit.DAYS  // 사용할 때마다 7일 리셋
);

// 비활동 감지: 별도 lastActivity 키 관리
redisTemplate.set("LAST_ACTIVE:" + userId,
    Instant.now().toString(),
    7, TimeUnit.DAYS
);
```

---

## 4가지 방법 최종 정리

| 방법                    | 막는 것       | 한계                |
| --------------------- | ---------- | ----------------- |
| **HttpOnly Cookie**   | XSS 탈취     | CSRF (SameSite로 보완) |
| **Sender Constraint** | 탈취 후 사용    | 핑거프린트 위조 가능성      |
| **DPoP**              | 탈취 후 사용    | 구현 복잡             |
| **유효기간 짧게**           | 피해 시간 최소화  | 탈취 자체는 못 막음       |

---

## 실제 업계 사용 현황

#### 압도적 표준 조합

```
HttpOnly Cookie + RTR + Silent Refresh
```

대부분의 서비스는 여기서 끝납니다.

#### 일반적으로 알려진 패턴

대형 서비스의 내부 구현은 외부에서 정확히 알기 어렵지만, 공개된 가이드, 기술 블로그, OAuth 사양에 기반한 통상적인 패턴은 다음과 같습니다.

| 유형               | 일반적인 방식                       |
| ---------------- | ----------------------------- |
| 대형 포털/소셜 로그인     | HttpOnly Cookie + RTR         |
| 금융/핀테크           | HttpOnly Cookie + RTR + 추가 인증 (디바이스 등록, 2FA 등) |
| 일부 스타트업          | LocalStorage + RTR (보안 취약)    |

#### 솔직히 말하면

```
DPoP        → 아직 도입률 낮음, 증가 추세
mTLS        → B2B/핀테크 서버 간 통신에서만
핑거프린트     → 금융권 일부만
```

> 대부분의 개발자들이
> **DPoP, Sender Constraint 존재는 알지만 구현은 안 함**

#### 그 이유

```
HttpOnly Cookie만 잘 써도
XSS 탈취 자체가 불가능
→ 나머지는 over-engineering이 될 수 있음
```

#### 결론

> **"HttpOnly Cookie + RTR + Silent Refresh"**
> 이 세 개만 제대로 구현하면 99% 서비스에선 충분합니다.
