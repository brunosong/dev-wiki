---
tags:
  - Controller
---

# MockMvcBuilders

`MockMvcBuilders`의 `standaloneSetup`과 `webAppContextSetup`이 어디까지 로드하는지 확인했습니다.

```java
@SpringBootTest
public class ControllerBasicExam2Test {

    MockMvc mockMvc;

    @Autowired
    private ServiceBasicExam1 serviceBasicExam1;

    @BeforeEach
    public void setUp() {
        this.mockMvc = MockMvcBuilders.standaloneSetup(new ControllerBasicExam1(serviceBasicExam1)).build();
    }

    @Test
    void mockMvcBuildersTest() throws Exception {

        mockMvc.perform(
											get("/exam/method-get-no-argument")
			  ).andExpect(status().isOk())
        .andExpect(content().contentType(MediaType.TEXT_PLAIN))
        .andDo(print());

    }

}

```

- `MockMvcBuilders`는 spring 3.2부터 쓸 수 있는 웹 레이어 테스트 도구입니다.
- `webAppContextSetup`과 `standaloneSetup` 두 가지가 있습니다.
- `standaloneSetup`은 특정 부분만 로드해서 쓴다고 합니다.
    - 여기가 포인트입니다. 어느 부분만 로드해서 쓸까요?
    - 웹 레이어니까 디스패처 서블릿은 무조건 쓴다고 보면 될까요?
    - 필터는 적용될까요? 필터부터 테스트해 보겠습니다.

        ```java
        @Component
        @WebFilter(urlPatterns = "/exam/*")
        @Slf4j
        public class ExamFilter implements Filter {
        
            @Override
            public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
                log.info("EXAM FILTER START");
                filterChain.doFilter(servletRequest,servletResponse);
                log.info("EXAM FILTER END");
            }
        
        }
        ```

        ![[MockMvcBuilders 01.png]]

        웹 브라우저로 호출하면 필터가 잘 적용됩니다.

        테스트 케이스로 돌려 보겠습니다.

        ![[MockMvcBuilders 02.png]]

        필터를 타지 않습니다. `text/plain;charset=ISO-8859-1` 부분은 나중에 다루겠습니다.

        `standaloneSetup`은 filter를 실행하지 않습니다.

    - 인터셉터는 적용될까요?
        - Handler 호출 전후에 적용되는 것이니 확인해 보겠습니다.

        ```java
        @Component
        @Slf4j
        public class ExamInterceptor implements HandlerInterceptor {
        
            @Override
            public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
                log.info("EXAM INTERCEPTOR PRE 호출");
                return true;
            }
        
            @Override
            public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) throws Exception {
                log.info("EXAM INTERCEPTOR POST 호출");
            }
        }
        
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

        ![[MockMvcBuilders 03.png]]

        브라우저에서는 잘 나옵니다.

        테스트 케이스로 돌려 보겠습니다.

        ![[MockMvcBuilders 04.png]]

        필터와 인터셉터 둘 다 동작하지 않습니다.

        웹 레이어에서 가장 관련이 깊은 것은 `DispatcherServlet`입니다. 그런데 위 로그를 보면 `TestDispatcherServlet`입니다.

        > [!tip]
        > `standaloneSetup`은 `TestDispatcherServlet`을 쓰기 때문에 MVC 설정인 `WebMvcConfig`가 적용되지 않는 것일까요? `webAppContextSetup`을 더 보고 이야기하겠습니다.

- `*webAppContextSetup*`

    ```java
    @Autowired
    WebApplicationContext context;
    
    @Autowired
    private ServiceBasicExam1 serviceBasicExam1;
    
    @BeforeEach
    public void setUp() {
        //this.mockMvc = MockMvcBuilders.standaloneSetup(new ControllerBasicExam1(serviceBasicExam1)).build();
        this.mockMvc = MockMvcBuilders.webAppContextSetup(context).build();
    }
    ```

    ![[MockMvcBuilders 05.png]]

    필터는 동작하지 않지만 인터셉터는 둘 다 동작합니다. 다만 여전히 `TestDispatcherServlet`을 씁니다.

    > [!tip]
    > 필터가 동작하지 않는 이유는, 필터가 `DispatcherServlet`에 붙어 있는데 테스트는 `TestDispatcherServlet`을 쓰기 때문입니다.

      ****

    `WebApplicationContext` 을 살펴보면

    `org.springframework.web.context.support.GenericWebApplicationContext@27f9e982`

    을 씁니다.

    > [!tip]
    > 소스를 보면서 더 분석해야 정확하겠지만, 여기까지 내용을 종합하면 이렇습니다. `webAppContextSetup`과 `standaloneSetup` 모두 `TestDispatcherServlet`을 씁니다. 다만 `webAppContextSetup`은 컨테이너의 모든 내용을 넣어 주고, `standaloneSetup`은 `TestDispatcherServlet`에 자기가 쓸 컨트롤러만 넣어 줍니다.
    > 그래서 `standaloneSetup`이 훨씬 가볍다고 문서에 나온 것으로 보입니다.

확인 필요: 나중에 시간이 되면 코드를 분석해 정리하겠습니다.

[[@SpringBootTest 사용 안하고 테스트]]
