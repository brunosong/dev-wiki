# @SpringBootTest 사용 안하고 테스트

MockMvcBuilders를 쓸 때 `@SpringBootTest`를 빼고 테스트해 봤습니다.

---

## @SpringBootTest 제거

이전 방법은 `@SpringBootTest`가 들어가기 때문에 전체를 로드한 뒤 테스트하는 방식이었습니다. `@SpringBootTest`를 빼고 해보겠습니다.

```java
@Slf4j
@ExtendWith(MockitoExtension.class)
public class ControllerBasicExam2_1Test {

    MockMvc mockMvc;

    @Mock
    private ServiceBasicExam1 service;

    @Test
    void mockMvcBuildersStandaloneSetupTest() throws Exception {

        this.mockMvc = MockMvcBuilders.standaloneSetup(new ControllerBasicExam1(service))
                                                        .defaultResponseCharacterEncoding(StandardCharsets.UTF_8)
                                                        .setMessageConverters(new StringHttpMessageConverter(StandardCharsets.UTF_8))
                                                        .build();
        when(service.addHelloMessage(any())).thenReturn("BrunoSong Hello");

        mockMvc.perform(
                        get("/exam/method-get-no-argument")
        ).andExpect(status().isOk())
        .andExpect(content().contentType(MediaType.valueOf("text/plain;charset=UTF-8")))
        .andDo(print());

    }

}
```

이렇게 하면 전체를 로드하지 않고 컨트롤러 부분만 테스트할 수 있습니다.

---

## 필터와 인터셉터는 동작하지 않는다

### @ExtendWith(MockitoExtension.class)

중요한 것은 `@ExtendWith(MockitoExtension.class)`입니다. 이게 없으면 동작하지 않습니다. 이게 있어야 `@Mock` 부분에 Mock 객체를 주입해 주는 것으로 보입니다.

`@ExtendWith`는 테스트 기능을 확장해 주는 어노테이션이고, `MockitoExtension.class`가 그 확장 기능을 가진 클래스입니다.

`package org.springframework.boot.test.mock.mockito.MockBean`

```java
@MockBean
private ServiceBasicExam1 service;
```

@MockBean을 쓰면 NullPointerException이 발생합니다.

`package org.mockito.Mock`

```java
@Mock
private ServiceBasicExam1 service;
```

@Mock는 쓸 수 있습니다.
