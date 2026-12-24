# Changed configuration Values

## 1. yml 값이 변한다면

- 서버 재기동
    - 컨피그가 바뀔 때마다 서버를 재기동하는 건 좋은 방법이 아닙니다
    - 컨피그 서비스를 쓰는 의미가 없어집니다
- Actuator refresh
    - actuator 옵션 중 refresh 를 쓰면 재기동 없이 컨피그를 갱신할 수 있습니다
- Spring cloud bus 사용
    - 이게 가장 효과적인 방법입니다.

---

## 2. actuator refresh 로 확인

user-service 에 actuator 를 붙여서 재기동 없이 적용되는지 확인해 보겠습니다.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

actuator 추가

```java
http.authorizeRequests().antMatchers("/actuator/**").permitAll(); // 추가
http.authorizeRequests().antMatchers("/**")
                .access("hasIpAddress('127.0.0.1')")
                .and()
                .addFilter(getAuthenticationFilter());
```

user-service 에는 security가 걸려 있어서 `/actuator/**` 요청은 권한 없이 통과하도록 열어 줍니다.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh, health, beans
```

엔드포인트에서 무엇을 쓸지 정해 줍니다. 여기서는 refresh 가 가장 중요합니다. config-service 에서 값이 바뀌었을 때 다시 갱신해 주는 것이 refresh 입니다.

![[Changed configuration Values 01.png]]

actuator 가 적용됐고 권한을 묻지 않습니다.

![[Changed configuration Values 02.png]]

실제 refresh 를 하려면 POST로 요청해야 합니다. 정상적으로 refresh 됐습니다. 이제 값을 바꾼 뒤 서버를 내리지 않고도 반영되는지 확인해 보겠습니다.

`expiration_time: 864000000`   → `expiration_time: 864550000`  로 변경 시키고 commit

refresh를 요청하고 health-check 를 들어가서 보겠습니다.

![[Changed configuration Values 03.png]]

refresh를 요청하자 갱신된 값이 표시됩니다.

![[Changed configuration Values 04.png]]

서버를 재기동하지 않고 바로 변경되었습니다.

---

## 3. user-service 자체 application.yml 은 어떨까

user-service 에 있는 application.yml 내용을 바꿔도 적용될지 궁금했습니다.

여러 가지로 테스트해 봤지만 서버에 있는 application.yml 을 수정하고 refresh 를 돌려도 적용되지 않습니다. config-service 와 연동된 값에만 동작하는 것 같습니다.
