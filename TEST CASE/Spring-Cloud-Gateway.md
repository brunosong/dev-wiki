---
tags:
  - WebFlux
---

# Spring-Cloud-Gateway

스프링 클라우드 게이트웨이(scg) 테스트를 정리했습니다.

---

## 1. Route Test

각 라우트를 테스트하려면 어떻게 해야 할까요? scg는 WebFlux 기반이라 일반적인 서블릿 테스트 방법을 쓸 수 없습니다.

WebFlux는 모든 것이 비동기라서 SpringWebFlux는 전용 테스트 어노테이션인 `@WebFluxTest`를 제공합니다.

그리고 사용자로부터의 Web 요청을 테스트하기 위한 `WebTestClient`가 자동으로 생성이 되어 주입됩니다.

### 1.1 application-test.yml

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: test
          uri: http://localhost:8080
          predicates:
            - Path=/test/**
```

테스트를 위해 /test/resources/application-test.yml을 작성했습니다. /test route를 만듭니다.

### 1.2 Testcase

```java
@ActiveProfiles("test")
@WebFluxTest
class WebFluxTestSample {

    @Autowired
    private WebTestClient webTestClient;

    @Test
    void route_test1() {
        webTestClient.get().uri("/test/brunosong")
            .exchange()
            .expectStatus().isEqualTo(HttpStatus.NOT_FOUND);
    }
}
```

/test route를 호출하고 NOT_FOUND 상태값을 기대하며 테스트합니다. 성공했다고 나옵니다. 하지만 중요한 사실은 `application-test.yml`에 설정한 route 정보를 쓰지 않았다는 점입니다.

- `@WebFluxTest`는 webflux 테스트에 쓰는 어노테이션이지 scg 테스트용이 아니라서 scg 기능이 올라오지 않습니다.

그래서 scg의 모든 기능이 로드되지 않고 webflux 부분만 테스트합니다. /test로 시작하는 외부 서버를 띄우고 테스트해도 scg 라우팅 기능은 쓰이지 않습니다.

### 1.3 Testcase2

그럼 scg 기능을 띄우고 webTestClient로 호출해 보겠습니다.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureWebTestClient
@ActiveProfiles("test")
@TestPropertySource(properties = {"spring.profiles.active=test"})
class WebFluxTestSample {

    @Autowired
    private WebTestClient webTestClient;

    @Test
    void route_test1() {
        webTestClient.get().uri("/test/brunosong")
            .exchange()
            .expectStatus().isEqualTo(HttpStatus.OK);
    }

}
```

실제 외부 서버는 동작하고 있는 상태입니다.

```
[통과] WebFluxTestSample (com.example.gateway.exception.handler)   624 ms
  [통과] route_test1()                                              624 ms
```

이렇게 하면 테스트가 성공합니다. 다만 의문이 드는 것은, 전체 시스템을 띄우고 요청을 보내 결과를 확인하는 것은 scg의 동작을 테스트하는 것이지 webflux 테스트는 아니라는 점입니다.

> [!tip]
> 여기서 생각해 볼 것은 route를 굳이 테스트해야 하느냐입니다. route는 설정만 잘 해두면 별문제 없이 동작합니다. 그런데도 테스트해야 하는지 고민해 볼 필요가 있습니다.
