---
tags:
  - Controller
---

# @WebMvcTest

문서의 only the web layer by using이라는 부분을 보면 웹 레이어 영역만 테스트하는 어노테이션으로 보입니다. 필터와 인터셉터가 어디까지 동작하는지 확인했습니다.

먼저 간단하게 돌려 보겠습니다.

```java
@WebMvcTest(ControllerBasicExam1.class)
public class ControllerBasicExam4Test {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void webMvcTestTest() throws Exception {

        mockMvc.perform(
                        get("/exam/method-get-no-argument")
        ).andExpect(status().isOk())
        .andExpect(content().contentType(MediaType.valueOf("text/plain;charset=UTF-8")))
        .andDo(print());

    }

}
```

![[@WebMvcTest 01.png]]

동작하지 않습니다. 문서를 보면 이렇게 되어 있습니다.

We use `@MockBean` to create and inject a mock for the `GreetingService` (**if you do not do so, the application context cannot start**), and we set its expectations using `Mockito`.

`@MockBean`을 쓰지 않으면 시작할 수 없다는 내용입니다.

`@WebMvcTest`를 쓰면 웹 레이어 영역만 테스트하기 때문에 `@MockBean`을 써야 합니다.

다시 시도해 보겠습니다.

```java
@WebMvcTest(ControllerBasicExam1.class)
public class ControllerBasicExam4Test {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    ServiceBasicExam1 serviceBasicExam1;

    @Test
    void webMvcTestTest() throws Exception {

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

![[@WebMvcTest 02.png]]

정상적으로 성공했고 필터와 인터셉터도 동작했습니다.

```java
...
@TypeExcludeFilters({WebMvcTypeExcludeFilter.class})
@AutoConfigureCache
@AutoConfigureWebMvc
@AutoConfigureMockMvc
@ImportAutoConfiguration
public @interface WebMvcTest {
    String[] properties() default {};

    @AliasFor("controllers")
    Class<?>[] value() default {};

    @AliasFor("value")
    Class<?>[] controllers() default {};

    boolean useDefaultFilters() default true;

    ComponentScan.Filter[] includeFilters() default {};

    ComponentScan.Filter[] excludeFilters() default {};

    @AliasFor(
        annotation = ImportAutoConfiguration.class,
        attribute = "exclude"
    )
    Class<?>[] excludeAutoConfiguration() default {};
}
```

설정할 수 있는 것이 많아 보입니다.

### 필터를 제거하려면

```java
@WebMvcTest(
        value = ControllerBasicExam1.class,
        excludeFilters = @ComponentScan.Filter(
                    type = FilterType.ASSIGNABLE_TYPE,
                    classes = ExamFilter.class ))
public class ControllerBasicExam4Test {...}
```

![[@WebMvcTest 03.png]]

필터가 정상적으로 제거되었습니다. 그런데 `FilterType.ASSIGNABLE_TYPE`을 `FilterType.ANNOTATION`으로 바꾸면 에러가 납니다. 이유는 간단합니다.

`ASSIGNABLE_TYPE`은 지정한 타입(ExamFilter)과 그 자식 타입을 인식해서 동작합니다.

```java
import jakarta.servlet.Filter;

@ComponentScan.Filter(
                    type = FilterType.ASSIGNABLE_TYPE,
//                  classes = ExamFilter.class )
									  classes = Filter.class )
```

이렇게 해도 동작합니다.

`ANNOTATION`은 어노테이션(@Controller, @Service 등)을 인식해서 동작합니다.

```java
import org.springframework.stereotype.Controller;

excludeFilters = @ComponentScan.Filter(
                    type = FilterType.ANNOTATION,
                    classes = Controller.class ))
```

이런 식으로 쓰면 됩니다.

```java
public enum FilterType {
    ANNOTATION,
    ASSIGNABLE_TYPE,
    ASPECTJ,
    REGEX,
    CUSTOM;

    private FilterType() {
    }
}
```

여러 가지가 있지만 다 다루지는 않고, `@ComponentScan`을 이야기할 때 더 보겠습니다.

### 인터셉터를 제거하려면

필터와 마찬가지로 특정 클래스를 exclude하고 싶었습니다.

```java
@WebMvcTest(
        value = ControllerBasicExam1.class,
        excludeFilters = @ComponentScan.Filter(
                    type = FilterType.ASSIGNABLE_TYPE,
                    classes ={ ExamInterceptor.class, Filter.class }))
```

하지만 동작하지 않습니다.

```java
@Component
@Slf4j
public class ExamInterceptor implements HandlerInterceptor {
```

저 설정은 단순히 `ComponentScan`에서 `ExamInterceptor` 클래스를 로드하지 않는다는 뜻입니다.

인터셉터 설정을 보면 이렇습니다.

```java
@Configuration
@RequiredArgsConstructor
public class WebMvcConfig implements WebMvcConfigurer {

    private final ExamInterceptor examInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(examInterceptor)
                .addPathPatterns("/exam/*");
    }
}
```

examInterceptor를 주입받아 쓰고 있습니다. 이 클래스를 로드하지 않으면 일단 돌아갈 것으로 보입니다.

```java
@WebMvcTest(
        value = ControllerBasicExam1.class,
        excludeFilters = @ComponentScan.Filter(
                    type = FilterType.ASSIGNABLE_TYPE,
                    classes ={ WebMvcConfig.class } ))
									  // classes ={ WebMvcConfigurer.class } ))
```

```java
c.b.s.config.filter.ExamFilter           : EXAM FILTER START
c.b.s.c.example.ControllerBasicExam1     : healthcheck : BrunoSong Hello
c.b.s.config.filter.ExamFilter           : EXAM FILTER END
```

인터셉터가 제거되었습니다. 다만 `WebMvcConfig`에는 여러 설정이 들어갈 수 있기 때문에, 전체를 쓰지 않는 것은 좋은 선택이 아닙니다.

테스트 케이스를 종류별로 여러 개 만들어 쓰면 가능할 것 같습니다.

### 필터와 인터셉터를 모두 제거

```java
@WebMvcTest(
        value = ControllerBasicExam1.class,
        excludeFilters = {
                @ComponentScan.Filter( type = FilterType.ASSIGNABLE_TYPE, classes ={ WebMvcConfig.class } ),
                @ComponentScan.Filter( type = FilterType.ASSIGNABLE_TYPE, classes ={ Filter.class } )
        })
```

![[@WebMvcTest 04.png]]

이제 필터와 인터셉터가 모두 제거되었습니다.
