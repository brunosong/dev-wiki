---
tags:
  - Controller
---

# MessageConverters 설정 (Testcase 문제)

웹 레이어를 테스트하던 중 아래와 같은 에러 메시지를 받았습니다.

---

## 문제

```yaml
java.lang.AssertionError: Content type expected:<text/plain> but was:<text/plain;charset=ISO-8859-1>
Expected :text/plain
Actual   :text/plain;charset=ISO-8859-1
```

참고 : [[Controller TestCase]]

```java
public @ResponseBody String methodGetNoArgument() {}
```

`@ResponseBody`는 간단히 말해 디스패처 서블릿이 View를 찾는 게 아니라, 바로 `http body`에 메시지를 담아 응답하는 것입니다.

`@ResponseBody`가 붙으면 스프링은 컨트롤러에서 넘어온 값에 맞는 메시지 컨버터를 자동으로 씁니다. 이 상황에서는 리턴 타입이 `String`이라 `StringHttpMessageConverter`를 씁니다.

```java
public class StringHttpMessageConverter extends AbstractHttpMessageConverter<String> {
    public static final Charset DEFAULT_CHARSET;
    ...

    public StringHttpMessageConverter() {
        this(DEFAULT_CHARSET);
    }

    public StringHttpMessageConverter(Charset defaultCharset) {
        super(defaultCharset, new MediaType[]{MediaType.TEXT_PLAIN, MediaType.ALL});
        this.writeAcceptCharset = false;
    }
		... 

    static {
        DEFAULT_CHARSET = StandardCharsets.ISO_8859_1;
    }
}
```

`StandardCharsets.ISO_8859_1` 때문에 `text/plain;charset=ISO-8859-1`이라는 리턴값이 나옵니다.

스프링 부트에서 `StringHttpMessageConverter`를 자동 설정해 주는 클래스는 `HttpMessageConvertersAutoConfiguration`입니다.

```java
...
public class HttpMessageConvertersAutoConfiguration {
    ...
		@ConditionalOnClass({StringHttpMessageConverter.class})
    protected static class StringHttpMessageConverterConfiguration {
        protected StringHttpMessageConverterConfiguration() {
        }

        @Bean
        @ConditionalOnMissingBean
        public StringHttpMessageConverter stringHttpMessageConverter(Environment environment) {
            Encoding encoding = (Encoding)Binder.get(environment).bindOrCreate("server.servlet.encoding", Encoding.class);
            StringHttpMessageConverter converter = new StringHttpMessageConverter(encoding.getCharset());
            converter.setWriteAcceptCharset(false);
            return converter;
        }
    }
}
```

```java
public class Encoding {
    public static final Charset DEFAULT_CHARSET;
    private Charset charset;
    ...

    public Encoding() {
        this.charset = DEFAULT_CHARSET;
    }

    public Charset getCharset() {
        return this.charset;
    }

    public void setCharset(Charset charset) {
        this.charset = charset;
    }

		...

    static {
        DEFAULT_CHARSET = StandardCharsets.UTF_8;
    }

    ...
}
```

- application.yml의 `server.servlet.encoding`을 읽어 설정 정보로 씁니다.
- 기본 설정은 `Encoding` 클래스의 `StandardCharsets.UTF_8`입니다.

---

## application.yml에 설정 추가

```yaml
server:
  port: 9090
  servlet:
    encoding:
      charset: UTF-8
```

- `MockMvcBuilders.*standaloneSetup`* 으로 실행

    ![[MessageConverters 설정 ( Testcase 문제 ) 01.png]]

    여전히 `ISO-8859-1`로 나옵니다.

- `MockMvcBuilders.*webAppContextSetup`* 으로 실행

    ![[MessageConverters 설정 ( Testcase 문제 ) 02.png]]

    - 여기서는 `UTF_8`로 나옵니다.
    - `standaloneSetup`과 `webAppContextSetup`의 차이였습니다.

- 서버를 구동해서 확인해 보겠습니다.

    ![[MessageConverters 설정 ( Testcase 문제 ) 03.png]]

    - 스프링 부트가 `HttpMessageConvertersAutoConfiguration`을 로드했기 때문에 UTF-8이 나온 것입니다.

---

## 문제 해결

결국 테스트 케이스를 무엇으로 쓰느냐의 문제입니다.

`MockMvcBuilders.standaloneSetup`을 쓰고 mockMvc를 디버그로 찍어 봅니다.

![[MessageConverters 설정 ( Testcase 문제 ) 04.png]]

- `mockMvc`는 `TestDispatcherServlet`을 씁니다.
- `StringHttpMessageConverter`는 `webAppContextSetup`과 `standaloneSetup`에서 같은 것을 씁니다.
- `webAppContextSetup`에서는 `HttpMessageConvertersAutoConfiguration`이 로드되면서 `UTF_8`이 자동으로 쓰입니다.

그럼 `MockMvcBuilders.standaloneSetup(new ControllerBasicExam1(serviceBasicExam1)).build();`

`.build()`로 끝나는 것을 보니 빌더 패턴입니다. `AbstractMockMvcBuilder`를 보겠습니다.

```java
public abstract class AbstractMockMvcBuilder<B extends AbstractMockMvcBuilder<B>> extends MockMvcBuilderSupport implements ConfigurableMockMvcBuilder<B> {
    ... 
    public final <T extends B> T defaultResponseCharacterEncoding(Charset defaultResponseCharacterEncoding) {
        this.defaultResponseCharacterEncoding = defaultResponseCharacterEncoding;
        return this.self();
    }

		...   
    
    public final MockMvc build() {
        WebApplicationContext wac = this.initWebAppContext();
        ServletContext servletContext = wac.getServletContext();
        MockServletConfig mockServletConfig = new MockServletConfig(servletContext);
        Iterator var4 = this.configurers.iterator();

        ...

        return super.createMockMvc(filterArray, mockServletConfig, wac, this.defaultRequestBuilder, this.defaultResponseCharacterEncoding, this.globalResultMatchers, this.globalResultHandlers, this.dispatcherServletCustomizers);
    }

    protected abstract WebApplicationContext initWebAppContext();
}
```

`defaultResponseCharacterEncoding`을 설정해 주면 될 것 같습니다.

```java
this.mockMvc = MockMvcBuilders.standaloneSetup(new ControllerBasicExam1(serviceBasicExam1))
                    .defaultResponseCharacterEncoding(StandardCharsets.UTF_8)
                    .build();
```

이렇게 하고 실행했지만 바뀐 것이 없습니다. `StringHttpMessageConverter`를 직접 설정해 주지 않으면 안 되는 것 같습니다. 직접 설정해 보겠습니다.

```java
this.mockMvc = MockMvcBuilders.standaloneSetup(new ControllerBasicExam1(serviceBasicExam1))
                  .defaultResponseCharacterEncoding(StandardCharsets.UTF_8)
                  .setMessageConverters(new StringHttpMessageConverter(StandardCharsets.UTF_8))
                  .build();
```

이제 UTF-8이 정상적으로 출력됩니다.

![[MessageConverters 설정 ( Testcase 문제 ) 05.png]]

다만 `MessageConverter`가 하나만 등록된다는 문제가 있습니다.

![[MessageConverters 설정 ( Testcase 문제 ) 06.png]]

> [!tip]
> 이 테스트만 놓고 보면 이렇게 써도 괜찮지만, 다른 타입을 쓴다면 다시 설정해야 합니다.
> `MediaType.valueOf("text/plain;charset=UTF-8")`으로 처리하면 됩니다. 그래서 예제 소스를 바꿨습니다.

![[MessageConverters 설정 ( Testcase 문제 ) 07.png]]

![[MessageConverters 설정 ( Testcase 문제 ) 08.png]]

여기까지만 보고 더 자세한 내용은 나중에 정리하겠습니다.
