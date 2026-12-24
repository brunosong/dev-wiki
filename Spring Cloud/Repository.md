---
상위:
  - "[[Project Setting]]"
---

# Repository

## 1. 로컬 GIT 리포지토리 생성

- `git init`
    - 원하는 곳에 폴더를 만들고 git 형상관리를 시작하는 init 명령어를 실행합니다.
    - 예) `cd C:\Temp\CONFIG_SERVER_GIT` 후 `git init`
- ecommerce.yml 파일 작성

    ```yaml
    token:
      expiration_time: 864000000
      secret: user_token

    gateway:
      ip: 192.168.0.8
    ```

- 커밋
    - `git add .`
    - `git commit -m "upload a default application yml file"`
    - git push 는 하지 않습니다. 로컬에서만 사용을 하려고 하기 때문입니다.

이때 이런 에러가 났습니다.

![[Repository 01.png]]

main 브랜치가 없다는 뜻인가?

master → main 으로 브랜치 이름을 변경하겠습니다.

`git branch -M main`

으로 바꾸고 다시 기동해 보니 에러가 나지 않습니다. 요즘은 기본 브랜치가 `main` 인 것 같습니다.

---

## 2. Remote Repository 설정

`Config-service 에 application.yml 파일 변경`

```yaml
spring:
  application:
    name: config-service
  cloud:
    config:
      server:
        git:
          uri: https://github.com/brunosong/spring-cloud-config_yml
          #uri: file://C:\Temp\CONFIG_SERVER_GIT  #파일 프로토콜을 이용해서 로컬 깃리포지토리를 활용한다.
#          username:
#          password:
```

![[Repository 02.png]]

가져오는 곳이 바뀐 것을 알 수 있습니다.

---

## 3. Native Repository

```yaml
server:
  port: 8888

spring:
  application:
    name: config-service
  profiles:
    active: native
  cloud:
    config:
      server:
        native:
          search-locations: file:///C:\Temp\CONFIG_SERVER_NATIVE_REPO
```

![[Repository 03.png]]

![[Repository 04.png]]

![[Repository 05.png]]

이런 식으로 네이티브 Repository를 쓸 수 있습니다.
