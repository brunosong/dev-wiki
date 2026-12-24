---
tags:
  - Controller
---

# @AutoConfigureMockMvc

`@AutoConfigureMockMvc`를 붙였을 때 어디까지 실행되는지 확인했습니다.

```java
@SpringBootTest
@AutoConfigureMockMvc
public class ControllerBasicExam3Test {

    @Autowired
    MockMvc mockMvc;

    @Test
    void autoConfigureMockMvcTest() throws Exception {

        mockMvc.perform(
                        get("/exam/method-get-no-argument")
        ).andExpect(status().isOk())
        .andExpect(content().contentType(MediaType.valueOf("text/plain;charset=UTF-8")))
        .andExpect(content().string("Hi Hello"))
        .andDo(print());

    }
}
```

이 테스트를 실행하면 `filter`와 `interceptor`까지 동작합니다.

![[@AutoConfigureMockMvc.png]]

공식 문서는 이렇습니다.

```java
In this test, the full Spring application context is started but without the server.
```

스프링 컨텍스트는 로드하지만 서버는 띄우지 않고 진행한다고 되어 있습니다.

`@MockBean`도 함께 써 봤습니다.

```java
@SpringBootTest
@AutoConfigureMockMvc
public class ControllerBasicExam3Test {

    @Autowired
    MockMvc mockMvc;

    @MockBean
    ServiceBasicExam1 serviceBasicExam1;

    @Test
    void autoConfigureMockMvcTest() throws Exception {

        given(serviceBasicExam1.addHelloMessage(any()))
                .willReturn("BrunoSong Hello");

        mockMvc.perform(
                        get("/exam/method-get-no-argument")
        ).andExpect(status().isOk())
        .andExpect(content().contentType(MediaType.valueOf("text/plain;charset=UTF-8")))
        .andExpect(content().string("BrunoSong Hello"))
        .andDo(print());

    }
}
```

`@MockBean`도 정상적으로 쓸 수 있습니다.
