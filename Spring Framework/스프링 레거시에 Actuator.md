# 스프링 레거시에 Actuator 통합: 설계와 결정의 기록

> 운영 코드 리뷰를 돕기 위한 문서. **"무엇을 했나"보다 "왜 그렇게 했나"** 가 중심.
> 이 PR/변경에 대해 팀에서 받을 만한 의문(검증 부담, Boot 도입 여부, 라우팅 영향 등)을 미리 짚어 답한다.

---

## 0. 한 줄 요약

Spring Boot **앱**을 도입한 것이 아니라, **`spring-boot-actuator` 라이브러리만 가져다 수동 와이어링**해 `/actuator/health`, `/actuator/metrics`, `/actuator/prometheus` 등 표준 모니터링 엔드포인트를 노출했다. `SpringApplication.run()` 호출 0건, `@SpringBootApplication` / `@EnableAutoConfiguration` 0건. **기존 `ContextLoaderListener` 기반 부팅 경로는 그대로**.

---

## 1. 왜 했나

운영 모니터링(Prometheus 스택, 그라파나, 사내 대시보드 등)에 표준 메트릭을 흘려보내려면 다음이 필요했다.

- JVM 메모리 / GC / 스레드
- **HikariCP connection pool**: active / idle / pending / acquire latency (DB 병목 원인 분석의 핵심)
- **HTTP 요청 latency**: endpoint별 p50/p95, status별 분포
- Health 체크: DB 접근 가능 여부

선택지를 비교해 봤다.

| 옵션                                         | 평가                                             |
| ------------------------------------------ | ---------------------------------------------- |
| A. 직접 메트릭 수집 컨트롤러 작성                       | 표준 안 됨, 유지보수/확장 부담                             |
| B. Spring Boot 풀스택 도입                      | 변경 폭이 너무 큼. 부팅 메커니즘 자체가 바뀌고 자동설정이 기존 구성과 충돌 우려 |
| **C. Spring Boot Actuator 라이브러리만 수동 와이어링** | **채택.** Boot의 부팅/자동설정은 안 들여오고 메트릭 구현체만 빌려 씀   |

---

## 2. "Boot 도입한 거 아니야?"에 대한 답

이게 가장 자주 받을 질문이라 먼저 짚어둔다.

### 결론: 아니다. 라이브러리만 썼다.

`spring-boot-actuator` JAR는 그냥 **엔드포인트 클래스 + Web 인프라 클래스** 모음이다. Spring Boot의 "자동설정 마법"은 다음 트리거 중 **하나라도** 있어야 활성화된다.

| Boot 활성화 트리거                                                          | 본 PR에서                                                              |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `SpringApplication.run(...)` 호출                                      | 없음. `ContextLoaderListener` 그대로                                     |
| `@SpringBootApplication` / `@EnableAutoConfiguration`               | 없음                                                                  |
| `@SpringBootConfiguration`                                          | 없음                                                                  |
| `META-INF/spring.factories`의 `EnvironmentPostProcessor` 등           | `SpringApplication` 경유 시에만 로드됨. `XmlWebApplicationContext`는 무시    |
| Boot의 `LoggingApplicationListener` (logback 가로채기)                   | 같은 이유로 비활성                                                        |
| `ConfigFileApplicationListener` (application.properties 자동 로딩)      | 비활성                                                               |

→ `spring-boot` JAR가 클래스패스에 있어도 **실제로는 죽은 코드.** 우리가 호출하는 건 `Health.up()`, `HealthEndpoint(...)`, `WebMvcEndpointHandlerMapping(...)` 같은 **개별 클래스의 정적/생성자 호출**뿐이다.

### pom.xml의 명시 의존성

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-actuator</artifactId>
    <version>2.7.18</version>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-core</artifactId>
    <version>1.9.17</version>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
    <version>1.9.17</version>
</dependency>
```

`spring-boot` 본체는 `spring-boot-actuator`의 transitive로 따라오므로 명시하지 않는다.

---

## 3. 버전 결정

Java 8 / Spring Framework 5.3.x 호환을 지키는 **마지막 라인**.

| 라이브러리                                                  | 선택         | 이유                                                                                                           |
| ------------------------------------------------------ | ---------- | ------------------------------------------------------------------------------------------------------------ |
| `spring-boot-actuator`                                 | **2.7.18** | Boot 3.x는 Java 17+ 강제 → 사용 불가. 2.7.x가 Java 8 / Spring 5.3.x와 호환되는 마지막. 2.7.18이 2.7 라인 최종 패치 (2023-11)         |
| `micrometer-core` / `micrometer-registry-prometheus`   | **1.9.17** | Micrometer 1.10+는 Java 11 요구. 1.9.x가 Java 8 마지막. Boot 2.7.x도 Micrometer 1.9.x 사용                             |

→ JDK / Spring 업그레이드 없이 가능한 **유일한 조합**.

---

## 4. 컨텍스트 배치 결정: Root vs Dispatcher

가장 중요한 설계 결정. 빈을 **어느 컨텍스트에 두느냐**가 동작 여부를 가른다.

### 4.1 분리가 강제된 두 가지 이유

**(a) `HikariDataSource`는 생성자에서 즉시 sealed**

```java
public HikariDataSource(HikariConfig configuration) {
    ...
    pool = new HikariPool(this);   // 즉시 start
    this.seal();                   // ← config가 잠김.
                                   //   이후 setMetricsTrackerFactory() 호출 시
                                   //   IllegalStateException
}
```

→ `MetricsTrackerFactory`는 **`HikariConfig`가 생성되는 그 시점에 이미 주입돼 있어야** 한다. `HikariConfig`는 root 컨텍스트(`database-context.xml`) → `MicrometerMetricsTrackerFactory`도 root → 그게 의존하는 `MeterRegistry`도 root.

**(b) `DelegatingFilterProxy`는 기본적으로 root WebApplicationContext만 본다**

`web.xml`에서 등록한 `DelegatingFilterProxy`는 `ServletContext`에 저장된 root WebApplicationContext에서 빈을 찾는다. dispatcher 컨텍스트의 빈은 별도 `contextAttribute` 지정 없이는 못 본다.

→ `WebMvcMetricsFilter`도 **root**에.

### 4.2 책임 분할 결과

| 컨텍스트                                  | 등록처                                                | 담당 빈                                                                                                                                |
| ------------------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Root** (`application-context.xml`)  | `com.example.shop.actuator.RootMetricsConfig` | `PrometheusMeterRegistry`, `MicrometerMetricsTrackerFactory`, `WebMvcTagsProvider`, `WebMvcMetricsFilter`                          |
| **Dispatcher** (`dispatcher-servlet.xml`) | `com.example.shop.actuator.ActuatorConfig`    | `MetricsEndpoint`, `PrometheusScrapeEndpoint`, `HealthEndpoint` + 친구들, `InfoEndpoint`, `WebEndpointDiscoverer`, `WebMvcEndpointHandlerMapping`, 운영 토글 빈들 |

Dispatcher 컨텍스트의 빈들이 root의 `MeterRegistry`를 `@Autowired` 메서드 파라미터로 받는 건 Spring 부모-자식 컨텍스트의 표준 동작 (자식이 부모를 lookup).

---

## 5. 왜 컴포넌트 스캔에 `<exclude-filter>`를 넣었나

shop_pc는 **root와 dispatcher 양쪽이 같은 패키지 `com.example.shop`을 스캔**한다.

```xml
<!-- application-context.xml -->
<context:component-scan base-package="com.example.shop">
    <context:include-filter ... @Service />
    <context:include-filter ... @Component />
    <context:include-filter ... @Repository />
</context:component-scan>

<!-- dispatcher-servlet.xml -->
<context:component-scan base-package="com.example.shop">
    <context:include-filter ... @Controller />
</context:component-scan>
```

`@Configuration`은 메타애너테이션으로 `@Component`를 갖고 있어서 **두 스캔 모두에 잡힌다.** 그대로 두면 `RootMetricsConfig`와 `ActuatorConfig`가 양쪽 컨텍스트에 모두 등록되고, 같은 `MeterRegistry`가 두 번 만들어지고, `HealthContributorRegistry`가 충돌한다.

**해법**: 두 component-scan에 아래 한 줄을 추가. Actuator 패키지의 클래스는 component-scan의 자동 등록 대상에서 제외하고, 명시적 `<bean class="..."/>` 등록만 받게 한다.

```xml
<context:component-scan base-package="com.example.shop">
    <!-- Actuator @Configuration들은 root/dispatcher 양쪽 스캔에 잡히면
         중복 등록되므로 제외하고, 아래에서 명시적으로 등록(root) 또는
         dispatcher-servlet.xml에서 등록(dispatcher)한다. -->
    <context:exclude-filter type="regex"
                            expression="com\.example\.shop\.actuator\..*" />
</context:component-scan>
```

→ 컨텍스트 배치를 우리가 통제. 빈 중복 0.

---

## 6. Property placeholder: 왜 두 개를 같이 쓰나

shop_pc의 `ShopProperties`는 **레거시 `PropertyPlaceholderConfigurer` 기반**.

```java
public class ShopProperties extends PropertyPlaceholderConfigurer { ... }
```

이 클래스는 XML `<bean>`의 `${...}` 치환만 처리하고, **자바 코드의 `@Value("${...}")`는 못 풀어준다** (`Environment`에 `PropertySource`를 등록하지 않기 때문).

본 PR에서 추가한 `RootMetricsConfig` / `ActuatorConfig`는 `@Value("${actuator.web.base-path:/actuator}")` 같은 패턴을 광범위하게 쓴다. → 별도로 `PropertySourcesPlaceholderConfigurer`가 필요.

**해법**: 기존 `ShopProperties` 빈은 **건드리지 않고**, 동일 properties 파일을 가리키는 `<context:property-placeholder>` 한 줄을 root/dispatcher 양쪽에 추가.

```xml
<context:property-placeholder
    location="classpath:com/example/shop/resources/properties/shop_${spring.profiles.active}.properties"
    ignore-unresolvable="true" />
```

→ 같은 파일을 두 번 읽지만 (한 번은 `ShopProperties`로 XML 치환용, 또 한 번은 `PropertySourcesPlaceholderConfigurer`로 Environment 등록용) **부수효과 없음.** 기존 `ShopProperties.getProperty(key)` 정적 호출 동작도 동일.

`ignore-unresolvable="true"`가 핵심이다. 두 configurer가 협업할 수 있게 해준다.

---

## 7. web.xml `<url-pattern>/</url-pattern>` 추가

운영 측면에서 가장 sensitive한 변경. 별도 섹션으로 자세히.

### 7.1 왜 필요한가

`WebMvcEndpointHandlerMapping`은 액추에이터 핸들러를 **풀패스**(`/actuator/health`)로 등록한다. DispatcherServlet의 `lookupPath`가 풀패스와 일치해야 매칭이 된다. Servlet 매핑 종류에 따라 `lookupPath`가 깎인다.

| Servlet mapping                                | `GET /actuator/health`일 때                                                                                |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `<url-pattern>*.do</url-pattern>` (extension)  | 매칭 안 됨 (.do 없음)                                                                                         |
| `<url-pattern>/actuator/*</url-pattern>` (prefix) | servletPath=`/actuator`, pathInfo=`/health`, **lookupPath=`/health`** ← prefix가 깎임 → 핸들러 매칭 실패 (404)    |
| **`<url-pattern>/</url-pattern>` (default)**   | servletPath=`/actuator/health`, pathInfo=null, **lookupPath=`/actuator/health`** ← 일치                    |

→ `/` 매핑이 유일한 자연스러운 해법. (이게 Spring Boot의 임베디드 톰캣이 기본으로 하는 방식이기도 함)

### 7.2 Plan C: 기존 매핑을 **유지하면서** `/`만 **추가**

```xml
<servlet-mapping>
    <servlet-name>appServlet</servlet-name>
    <url-pattern>*.do</url-pattern>           <!-- 유지 -->
    <url-pattern>/healthcheck</url-pattern>   <!-- 유지 -->
    <url-pattern>/</url-pattern>              <!-- 추가 -->
</servlet-mapping>
```

Servlet spec 매핑 우선순위는 **exact > prefix > extension > default(`/`)**. 따라서:

| 요청                  | 매칭되는 패턴                  | 어디로       | lookupPath          | 변경?    |
| ------------------- | ------------------------ | --------- | ------------------- | ------ |
| `/foo.do`           | `*.do` (extension, 더 구체적) | appServlet | `/foo.do`           | 동일     |
| `/healthcheck`      | `/healthcheck` (exact, 최고 구체) | appServlet | `/healthcheck`      | 동일     |
| `/static.js`        | default 서블릿의 `*.js` (extension) | default 서블릿 | 해당 없음            | 동일     |
| `/ibook/foo`        | default 서블릿의 `/ibook/*` (prefix) | default 서블릿 | 해당 없음            | 동일     |
| `/actuator/health`  | (다른 매칭 없음) → `/`        | appServlet | `/actuator/health`  | **신규** |

→ **기존 라우팅의 lookupPath는 한 글자도 안 바뀐다.** `/`는 다른 매핑이 잡지 못한 요청만 받는 catch-all 역할.

### 7.3 왜 다른 옵션이 아니었나

| 옵션                                                                | 장점                                  | 단점                                                                                                  |
| ----------------------------------------------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------- |
| **`/` 추가 (선택)**                                                   | 기존 lookupPath 그대로 유지, Boot 표준 패턴과 동일, web.xml 한 줄 | 없음                                                                                                |
| `/actuator/*` prefix + `UrlPathHelper.alwaysUseFullPath=true`     | web.xml 변경 최소                       | 모든 `RequestMappingHandlerMapping`의 path lookup 동작을 글로벌하게 바꿈. 기존 `*.do` 컨트롤러 매칭에도 영향. 검증 폭이 너무 큼 |
| 별도 DispatcherServlet 띄움                                          | 기존 dispatcher 미수정                   | 별도 컨텍스트 / XML / 빈 중복 정리 부담                                                                          |

영향 범위가 가장 작은 `/` 추가 선택.

### 7.4 함께 추가된 필터

```xml
<filter>
    <filter-name>webMvcMetricsFilter</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
    <init-param>
        <param-name>targetBeanName</param-name>
        <param-value>webMvcMetricsFilter</param-value>
    </init-param>
</filter>
<filter-mapping>
    <filter-name>webMvcMetricsFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

필터 체인 **맨 앞**에 배치했다. 다른 필터들의 처리 시간까지 포함한 전체 요청 latency를 측정하기 위함. Boot의 `WebMvcMetricsFilter`도 `HIGHEST_PRECEDENCE + 1`로 동작.

`DelegatingFilterProxy`는 root WebApplicationContext에서 `webMvcMetricsFilter` 이름의 빈을 찾아 위임한다. 이 빈은 `RootMetricsConfig`에 정의돼 있다 (§4.1 (b) 참조).

---

## 8. 노출되는 엔드포인트 / 메트릭

### 엔드포인트 (기본값 = `actuator.web.exposure.include=*`)

| URL                            | 응답                                                                       |
| ------------------------------ | ------------------------------------------------------------------------ |
| `GET /actuator`                | HAL+JSON 디스커버리 (전체 엔드포인트 링크 목록)                                         |
| `GET /actuator/health`         | `{"status":"UP","components":{"db":{...,"details":{...}},"ping":{...}}}` |
| `GET /actuator/info`           | `{"app":"shop","description":"..."}`                                  |
| `GET /actuator/metrics`        | 메트릭 이름 전체 목록 (JSON)                                                     |
| `GET /actuator/metrics/{name}` | 개별 메트릭 값/태그 (JSON)                                                      |
| `GET /actuator/prometheus`     | Prometheus 텍스트 포맷 (스크레이프용)                                              |

### 자동 수집되는 메트릭 패밀리

- **`jvm_*`**: 메모리 영역별 used/committed/max, GC pause, classes loaded/unloaded, threads (live/peak/daemon), buffer pool
- **`process_*`**: CPU usage, uptime, start time
- **`system_*`**: CPU count, system load
- **`hikaricp_*`**: connections (total/active/idle/pending/max/min), acquire/usage/creation timer, timeout counter. **DB 병목 분석에서 가장 중요**
- **`http_server_requests_seconds_*`**: 요청 latency. 태그: `method` / `uri`(Spring MVC 패턴으로 정규화) / `status` / `exception` / `outcome`(SUCCESS/CLIENT_ERROR/SERVER_ERROR)

---

## 9. 프로파일별 운영 토글

`shop_<profile>.properties`의 `actuator.*` 키로 환경별 분기.

| 키                                  | Boot 등가 (`management.*`)              | 기본값        | 의미                                       |
| ---------------------------------- | ------------------------------------- | ---------- | ---------------------------------------- |
| `actuator.web.base-path`           | `endpoints.web.base-path`             | `/actuator` | 노출 경로                                    |
| `actuator.web.exposure.include`    | `endpoints.web.exposure.include`      | `*`        | `*` 또는 콤마 목록                             |
| `actuator.web.exposure.exclude`    | `endpoints.web.exposure.exclude`      | (빈값)       | 위에서 차감                                   |
| `actuator.health.show-details`     | `endpoint.health.show-details`        | `always`   | `never` / `when-authorized` / `always`   |
| `actuator.health.show-components`  | (동일)                                  | `always`   | 동일                                       |
| `actuator.health.roles`            | `endpoint.health.roles`               | (빈값)       | `when-authorized` 시 통과시킬 롤                |
| `actuator.metrics.common-tags`     | `metrics.tags.<k>=<v>`                | (빈값)       | `key:value,key:value`                    |
| `actuator.prometheus.descriptions` | `prometheus.metrics.export.descriptions` | `true`     | `# HELP` 라인 포함 여부                        |
| `actuator.prometheus.step-seconds` | `prometheus.metrics.export.step`      | `60`       | 집계 step                                  |

### 운영(prod) 권장값

```properties
# 운영: 외부 추측 회피, 디테일 노출 차단, 인스턴스 태그
actuator.web.base-path=/internal/actuator
actuator.web.exposure.include=health,info,prometheus
actuator.health.show-details=when-authorized
actuator.health.show-components=when-authorized
actuator.health.roles=ACTUATOR_ADMIN
actuator.metrics.common-tags=app:shop,env:prod
actuator.prometheus.descriptions=false
actuator.prometheus.step-seconds=60
```

> **주의:** `/actuator/**` 자체의 외부 노출 차단은 **방화벽 / nginx allowlist 등 인프라 레벨**에서 처리 권장. `show-details=when-authorized`만으로는 "디테일이 안 보일 뿐" 엔드포인트는 노출됨.

---

## 10. 운영 배포 전 검증 체크리스트

이론적으로 안전한 변경이지만, 정직하게 짚어 운영 배포 전에 한 번씩 확인할 것.

### 의존성

- [ ] `mvn dependency:tree`: 새로 들어온 transitive (snakeyaml, jackson, spring-boot 본체 등)가 기존 라이브러리와 버전 충돌 없는지. 특히 **jackson** 버전이 기존 `${fasterxml.jackson.version}` (2.9.8)와 충돌 없이 해결되는지.
- [ ] WAR 크기: actuator + micrometer 합쳐 약 3MB 추가. 운영 배포 절차 영향 없는지.

### 부팅

- [ ] 부팅 로그에 다음 한 줄이 나오는지 (root, dispatcher 컨텍스트 각각 하나씩 둘 다 나와야 함):
      ```
      o.s.b.a.e.web.EndpointLinksResolver - Exposing N endpoint(s) beneath base path '/actuator'
      ```
- [ ] HikariCP가 정상 시작하는지: `HikariCP - Start completed`
- [ ] Spring 컨텍스트 초기화 시간이 기존 대비 큰 변화 없는지

### 라우팅 (기존 동작 보존)

- [ ] 메인 진입 페이지 정상 (`/main.do` 또는 동등 경로)
- [ ] 로그인 / 세션 흐름 정상
- [ ] 주요 API 몇 개 (`*.do`) 200 응답
- [ ] 정적 리소스 (`*.js` / `*.css` / `/basic04/*`) 정상 서빙
- [ ] `/ibook/*` 등 prefix 매핑된 경로 정상

### 액추에이터

- [ ] `GET /actuator` 200, HAL JSON
- [ ] `GET /actuator/health` 200, `db` 컴포넌트가 UP
- [ ] `GET /actuator/prometheus` 200, `text/plain` 컨텐츠 타입
- [ ] `/actuator/prometheus` 출력에 다음 라인 존재:
  - `jvm_memory_used_bytes`
  - `hikaricp_connections{pool="HikariCP"}`
  - `http_server_requests_seconds_count{uri="...",method="GET",status="200"}` (몇 번 호출 후)
- [ ] `common-tags`가 실제 라벨로 부착돼 있는지 (`app="shop",env="..."`)

### 기존 글로벌 필터와의 상호작용

기존 filter-mapping 중 `/*`인 것들이 `/actuator/*` 요청에도 동작한다. 무해해야 한다.

- [ ] `deviceResolverRequestFilter`: 모바일 디바이스 체크. 액추에이터 응답에 영향 없음 (확인)
- [ ] `xssEscapeServletFilter`: XSS 이스케이프. 액추에이터 JSON 응답에 무해해야 함 (확인)
- [ ] `CorsFilter`: `/api/themeplace/*`만 매핑돼 있어 액추에이터엔 영향 없음
- [ ] `healthcheckExcludeFilter`: 기존 `/healthcheck` 예외 처리. `/actuator/health`와 별개라 영향 없음
- [ ] `springSessionRepositoryFilter`: 액추에이터 호출 시 세션이 생성/조회되는지 확인. 운영 트래픽 노이즈 우려 시 액추에이터 호출자(Prometheus 스크레이퍼) IP allowlist + 세션 미생성 처리 검토

### 컨텐츠 협상 (선택 검증)

shop_pc `dispatcher-servlet.xml`에 커스텀 `ShopContentNegotiatingViewResolver`가 있다. `/actuator/*` 응답이 이 resolver를 통과하지 않고 직접 `WebMvcEndpointHandlerMapping → ResponseBody`로 흘러가는지 확인. (확인됨. actuator 핸들러는 자체 `ResponseEntity` 반환)

---

## 11. 미적용 / 의도적 미지원

| 항목                                | Boot에서                                 | 본 통합에서                                                                              |
| --------------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------- |
| 운영 중 동적 프로퍼티 reload               | `@RefreshScope` + `/actuator/refresh`  | 미지원. WAR 재배포 필요                                                                     |
| `management.server.port`로 별도 포트 노출 | 임베디드 톰캣 별도 띄움                          | 외부 톰캣 WAR라 불가. Tomcat connector 분리 + 인프라 방화벽으로 처리                                  |
| Health 그룹 (`liveness` / `readiness`) | 프로퍼티만 추가하면 자동                          | 향후 확장 가능. `RootMetricsConfig.healthEndpointGroups(...)`의 두 번째 인자 맵에 group 추가     |
| 메트릭 단위 disable                    | `management.metrics.enable.<name>=false` | `RootMetricsConfig.meterRegistry()` 안에서 binder 호출 라인 제거 또는 `MeterFilter.deny(...)` |
| `Loggers` 엔드포인트 (런타임 로그 레벨 조정)    | 자동 등록                                  | 미등록. 필요 시 `LoggersEndpoint` 빈 추가                                                    |
| Spring Security와의 자동 통합           | 자동                                     | 본 PR 범위 외. `/actuator/**` 보안은 인프라 레벨 권장                                             |

운영에서 자주 건드릴 토글 위주로만 1차 노출.

---

## 12. 변경 파일 요약

```text
pom.xml                                                                  (+15: actuator + micrometer-core + micrometer-registry-prometheus)
src/main/java/com/example/shop/actuator/RootMetricsConfig.java      (신규 ~110줄) root 컨텍스트: MeterRegistry + Hikari 트래커 + WebMvc 필터
src/main/java/com/example/shop/actuator/ActuatorConfig.java         (신규 ~230줄) dispatcher 컨텍스트: 엔드포인트 + Web 인프라 + 운영 토글
src/main/resources/config/spring/context/application-context.xml         (exclude-filter + RootMetricsConfig 등록 + property-placeholder)
src/main/resources/config/spring/context/database-context.xml            (hikariConfig에 metricsTrackerFactory ref 한 줄)
src/main/resources/config/spring/servlet/dispatcher-servlet.xml          (exclude-filter + ActuatorConfig 등록 + property-placeholder)
src/main/resources/com/example/shop/resources/properties/shop_local.properties  (+24: actuator.* 키)
src/main/webapp/WEB-INF/web.xml                                          (appServlet 매핑에 / 추가 + webMvcMetricsFilter DelegatingFilterProxy)
```

**다른 운영 코드(컨트롤러, 서비스, JSP, 인터셉터, 기존 필터, MyBatis 매퍼, 스케줄러)는 변경 0건.**

---

## 13. 운영자 / 다음 작업자가 할 일

1. **타 프로파일 properties에 키 복사**: `shop_dev.properties`, `shop_prod.properties`, `shop_winDev.properties`, `shop_winProd.properties` 등에 `actuator.*` 9키 추가. 운영(prod)은 §9 권장값 참고.
2. **§10 검증 체크리스트 수행**: 운영 배포 전 한 번.
3. **`/actuator/**` 외부 노출 차단**: 인프라 레벨 (nginx allowlist 또는 보안 그룹).
4. **Prometheus 스크레이프 설정**: `prometheus.yml`의 `scrape_configs`에 `metrics_path: '/actuator/prometheus'`로 등록.
5. **그라파나 대시보드**: `app="shop"` 라벨 필터로 인스턴스 분리. 권장 패널: `hikaricp_connections_active` vs `max`, `http_server_requests_seconds` p95 by uri, `jvm_memory_used` heap, `jvm_gc_pause`.

---

## 14. 참고

- 동일 패턴을 적용한 경량 검증용 프로젝트: `shop_lite` (`D:\work\shop_lite`). H2 in-memory DB로 부팅까지 모두 확인.
- 그쪽 문서: `shop_lite/docs/actuator-without-spring-boot.md`. 메커니즘과 구현 디테일이 더 길게 다뤄져 있어 깊게 보고 싶다면 참고.
