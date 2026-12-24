# Multiple environments

## 1. Config Git

`ecommerce-dev.yml , ecommerce-prod.yml` 추가 생성

`secret: user_token_dev, secret: user_token_prod, secret: user_token_default` 로 변경

![[Multiple environments 01.png]]

---

## 2. USER-SERVICE

`bootstrap.yml`

```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
      name: ecommerce       #컨피그 서버에서 ecommerce.yml 파일을 말하는것이다.
  profiles:
    active: dev
```

---

## 3. API GATEWAY

`bootstrap.yml`

```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
      name: ecommerce       #컨피그 서버에서 ecommerce.yml 파일을 말하는것이다.
  profiles:
    active: prod
```

![[Multiple environments 02.png]]

이 상태로 회원을 저장하고 로그인을 한 후 health_check 를 하면 권한에 막힙니다.

user-service는 ecommerce-dev.yml 을, Api-gateway는 ecommerce-prod.yml 을 읽었기 때문입니다. 서로 `token.secret` 값이 달라 인증이 되지 않습니다.

이렇게 profiles 값에 따라 읽어오는 yml 이 달라집니다.

```yaml
profiles:
    active: prod
```

이 부분을 지우고 인텔리제이에서 넣어줍니다.

![[Multiple environments 03.png]]

![[Multiple environments 04.png]]

이렇게 해도 똑같은 결과가 나옵니다.

---

## 4. 확인

![[Multiple environments 05.png]]
