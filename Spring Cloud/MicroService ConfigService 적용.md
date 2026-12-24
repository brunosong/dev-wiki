# MicroService ConfigService 적용

## 1. UserMicroService

`application.yml`

```yaml
token:
  # OneDay token
  expiration_time: 864000000
  secret: user_token
```

주석 처리하거나 지웁니다. 이 정보는 이제 config service에서 가져오기 때문에 user-service 에는 더 필요 없습니다.

`pom.xml`

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

라이브러리를 추가해줍니다.

`/resources/bootstrap.yml` 생성

```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
      name: ecommerce       #컨피그 서버에서 ecommerce.yml 파일을 말하는것이다.

```

bootstrap.yml 이 application.yml 보다 먼저 읽힙니다.

`UserController` 수정

```java
@GetMapping("/health_check")
public String status() {

    return String.format("It's Working in User Service"
            + ", (local.server.port) is : " + env.getProperty("local.server.port")
            + ", (server.port) is : " + env.getProperty("server.port")
            + ", Token secret is : " + env.getProperty("token.secret")
            + ", Token expiration time is : " + env.getProperty("token.expiration"));

}
```

User 서비스가 프로퍼티를 잘 가져오는지 확인하려고 수정했습니다.

![[MicroService ConfigService 적용 01.png]]

```
Fetching config from server at : http://localhost:8888
Located environment: name=ecommerce, profiles=[default], label=null, version=0dd33916bc4257c7006f1835469f70d1663a1392, state=null
Located property source: [BootstrapPropertySource {name='bootstrapProperties-configClient'}, BootstrapPropertySource {name='bootstrapProperties-[file://C:\Temp\CONFIG_SERVER_GIT/ecommerce.yml'}]]
```

![[MicroService ConfigService 적용 02.png]]

config-service에 있는 ecommerce.yml 안에 있는 정보 값들을 정상적으로 잘 가져왔습니다.

---

## 2. API GATEWAY 적용

`pom.xml`

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

라이브러리를 추가해줍니다.

`bootstrap.yml 생성`

```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
      name: ecommerce       #컨피그 서버에서 ecommerce.yml 파일을 말하는것이다.
```

`application.yml 추가`

```yaml
# 게이트 웨이 추가
- id: user-service
  uri: lb://USER-SERVICE
  predicates:
    - Path=/user-service/actuator/**
    - Method=GET,POST
  filters:
    - RemoveRequestHeader=Cookie
    - RewritePath=/user-service/(?<segment>.*), /$\{segment}

# Actuator 설정 추가
management:
  endpoints:
    web:
      exposure:
        include: refresh, health, beans, httptrace
        #httptrace : 이것을 사용하기 위해선 httpTraceRepository 을 빈으로 등록해야 한다
```

`ApiGatewayApplication.java`

```java
@Bean
public HttpTraceRepository httpTraceRepository() {
    return new InMemoryHttpTraceRepository();
}
```

`HealthController` 테스트용으로 작성

```java
@RestController
@RequiredArgsConstructor
public class HealthController {

    private final Environment env;

    /* 스프링 클라우드 게이트 웨이도 컨트롤러가 사용 가능하다. */
    @GetMapping("/health_check")
    public String status() {
       return String.format("It's Working in User Service"
                + ", (local.server.port) is : " + env.getProperty("local.server.port")
                + ", (server.port) is : " + env.getProperty("server.port")
                + ", Token secret is : " + env.getProperty("token.secret")
                + ", Token expiration time is : " + env.getProperty("token.expiration_time"));

    }

}
```

![[MicroService ConfigService 적용 03.png]]

정상 출력 됩니다.

여기서 문제가 있습니다. 컨피그 깃의 `token.secret` 을 바꾸면 user-service와 api gateway 각각에 POST로 `/actuator/refresh` 를 보내 갱신해 줘야 합니다. 서비스가 늘어날수록 번거로워집니다.

그래서 나온 것이 [[Spring Cloud Bus]] 입니다.
