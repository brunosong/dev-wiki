---
tags:
  - Controller
---

# Controller TestCase

컨트롤러를 테스트하려면 무엇이 필요할까요? 스프링은 디스패처 서블릿으로 was에 요청 url을 등록합니다. 디스패처 서블릿도 결국 서블릿이기 때문에 was가 떠 있어야 동작합니다.

그런데 서비스 테스트에서 봤듯이 컨트롤러만 테스트할 수 있게 되어 있습니다. 다만 Repository나 Service 테스트만큼 쉽지는 않습니다.

스프링 웹 프로젝트를 하면 Filter와 Interceptor를 쓰게 됩니다. 인터셉터는 꼭 웹이 아니어도 됩니다. 이런 설정 때문에 컨트롤러 테스트가 더 어렵게 느껴집니다. 그래서 정리해 봤습니다.

공식 문서는 여기 있습니다.

[https://spring.io/guides/gs/testing-web/](https://spring.io/guides/gs/testing-web/)

`Example`

```java
@RestController
@RequiredArgsConstructor
@Slf4j
public class ControllerBasicExam1 {

    private final ServiceBasicExam1 service;

    @GetMapping("/exam/method-get-no-argument")
    public @ResponseBody String methodGetNoArgument() {

        String message = service.addHelloMessage("Hi");
        log.info("healthcheck : {}" , message );

        return message;
    }

}

@Service
public class ServiceBasicExam1 {

    public String addHelloMessage(String message) {
        return message + " Hello";
    }

}
```

`@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)`

이걸 쓰면 서버가 전체적으로 떴다가 다시 시작할 것 같습니다. 작성해서 확인해 보겠습니다.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
//@TestPropertySource(properties = {"spring.config.location = classpath:application-test.yml"})
public class ControllerExam1Test {

    @LocalServerPort
    private int port;

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void methodGetNoArgumentTest() {

        assertThat(this.restTemplate.getForObject("http://localhost:" + port + "/exam/method-get-no-argument",
                String.class)).contains("Hi Hello");

    }

}
```

- 문제없이 성공합니다.
    - `src/main/application.yml` 파일을 참조합니다.
    - 멀티프로필 상황이라면 `@ActiveProfile`을 선언해야 합니다.
- `@SpringBootTest`를 붙이면 was와 모든 스프링 서비스를 띄운다고 보면 됩니다.

    ![[Controller TestCase 01.png]]

- `@TestPropertySource(properties = {"spring.config.location = classpath:application-test.yml"})` 설정으로 특정 프로퍼티를 고를 수 있습니다.

    ![[Controller TestCase 02.png]]

    ```java
    @Bean
    @ConfigurationProperties(prefix = "spring.member-datasource")
    public DataSource memberDatasource() {
        return DataSourceBuilder.create().build();
    }
    ```

    `application-test.yml`에는 `spring.member-datasource` 설정이 없기 때문에 에러가 납니다.

- 이제 `@MockBean` Service가 동작하는지 확인해 봅니다.

    ```java
    @SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
    public class ControllerExam1Test {
    
    		...
    
        @MockBean
        private ServiceBasicExam1 service;
    
        @Test
        void methodGetNoArgumentMockBeanTest() {
    
            given(service.addHelloMessage(any()))
                    .willReturn("BrunoSong Hello");
    
            assertThat(this.restTemplate.getForObject("http://localhost:" + port + "/exam/method-get-no-argument",
                    String.class)).contains("BrunoSong Hello");
    		    }
    	  }
    	  
    	  
        @Test
        void methodGetNoArgumentMockBeanHeaderTest() {
    
            // 헤더를 사용하는 방법
    			  HttpHeaders httpHeaders = new HttpHeaders();
            httpHeaders.set("Customer-Number","test-1234");
    
            HttpEntity request = new HttpEntity(httpHeaders);
    
            ResponseEntity<Object> exchange = restTemplate.exchange(
                    "http://localhost:" + port + "/exam/method-get-no-argument",
                    HttpMethod.GET,
                    request,
                    Object.class
            );
    	  }
    }
    ```

    ![[Controller TestCase 03.png]]

    - 정상적으로 동작합니다.
    - 다만 `methodGetNoArgumentTest()`는 동작하지 않습니다. given()을 설정하지 않았기 때문으로 보입니다.

    > [!tip]
    > `@SpringBootTest`를 쓴다면 `application-test.yml`을 `application.yml`과 맞춰 줘야 합니다.
    > `application-test.yml`이 실패하는 이유는 JPA 설정이 java config로 빠져 있고 `spring.member-datasource`, `spring.order-datasource`가 없기 때문입니다.
    > test 설정에 저 항목을 넣지 않는 이유는 `@DataJpaTest`를 테스트할 때 편하기 때문입니다.
    >
    > 컨트롤러 테스트를 마치고 설정을 바꾸겠습니다.
