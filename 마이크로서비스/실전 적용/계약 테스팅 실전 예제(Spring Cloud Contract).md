# 계약 테스팅과 HTTP 경계 테스트 (auth ↔ subject-service)

> auth-service 가 customer-service / employee-service 를 HTTP 로 호출하는 경계를, 실제 상대 서비스 없이 검증하는 방법을 기록합니다. WireMock(손스텁)부터 Spring Cloud Contract(계약 테스팅)까지 지금 레포의 실제 구조와 예제를 그대로 담습니다. 나중에 같은 패턴을 다른 경계에 적용할 때 참고용입니다.


## 0. 무엇을 테스트하나 (이음새)

auth 가 외부를 호출하는 지점은 아웃바운드 포트 `SubjectProvisionPort` 하나뿐이고, 실제 HTTP 는 `auth-integration` 의 `HttpSubjectProvisionAdapter` 가 칩니다.

```
findByEmail(email) -> GET  {base}/api/customers?email=...   -> 200 {"customerUuid":"..."} | 404 

provision(info)    -> POST {base}/api/customers {email,name} -> 200 {"customerUuid":"..."}
```

(employee 는 식별자 필드가 `id` 이고 경로가 `/api/employees` 입니다.)

이 "요청 모양과 응답 모양"이 곧 auth 와 subject-service 사이의 계약(contract)입니다.

테스트 레벨은 이음새를 어디서 끊느냐로 나뉩니다.

| 레벨        | 무엇을 검증                     | HTTP              | 위치                     | 파일                                |
| --------- | -------------------------- | ----------------- | ---------------------- | --------------------------------- |
| 유스케이스(단위) | 오케스트레이션                    | 없음(포트 Mockito 목)  | auth-application       | `RegisterWithPasswordServiceTest` |
| 어댑터 통합    | RestClient, URL, JSON, 404 | 가짜 HTTP(WireMock) | auth-integration       | `HttpSubjectProvisionAdapterTest` |
| 계약        | 위 항목 + 제공자와의 합의            | 계약 스텁(WireMock)   | auth-integration + 제공자 | `*ContractTest` 및 제공자 측           |

## 1. WireMock (가짜 HTTP 서버)

테스트 중 실제 포트를 여는 진짜 HTTP 서버를 띄우고, "이런 요청에는 이렇게 응답한다"를 코드로 등록합니다. 어댑터는 자기가 customer-service 에 붙은 건지 WireMock 에 붙은 건지 알지 못합니다.

핵심 동사는 네 가지입니다. `stubFor`(스텁 등록), 요청 매칭(`get`, `withQueryParam`, `withRequestBody`), 응답(`willReturn`, `okJson`), `verify`(요청이 실제로 왔는지 사후 검증).

예시는 `auth-integration/.../HttpSubjectProvisionAdapterTest.java` 입니다.

```java
@BeforeAll
static void startServer() {
    // WireMock 2.x(stub-runner 가 제공)는 HTTP/1.1 전용이라 JDK HttpClient 의 h2c POST 이슈가 없다.
    wireMock = new WireMockServer(options().dynamicPort());
    wireMock.start();
}

@Test
void findByEmail_whenFound_returnsSubjectId() {
    UUID expected = UUID.fromString("11111111-1111-1111-1111-111111111111");
    wireMock.stubFor(get(urlPathEqualTo("/api/customers"))
            .withQueryParam("email", equalTo("alice@example.com"))
            .willReturn(okJson("{\"customerUuid\":\"" + expected + "\"}")));

    Optional<SubjectId> result = customerAdapter.findByEmail("alice@example.com");

    assertThat(result).isPresent();
    assertThat(result.get().value()).isEqualTo(expected);
}
```

POST 는 요청 바디까지 검증해서 요청 측 계약을 고정합니다.
```java
```java
wireMock.verify(postRequestedFor(urlPathEqualTo("/api/customers"))
        .withRequestBody(equalToJson("{\"email\":\"bob@example.com\",\"name\":\"Bob\"}")));
```

한계는 드리프트입니다. 이 스텁의 응답은 우리가 손으로 적은 가정이므로, 실제 customer-service 가 `customerUuid` 를 `uuid` 로 바꿔도 이 테스트는 계속 통과합니다(거짓 초록불). 그것을 막는 것이 계약 테스팅입니다.


## 2. Spring Cloud Contract (계약 테스팅)

소비자(auth)와 제공자(customer-service)가 같은 계약에 합의하는지를, 둘을 동시에 띄우지 않고 검증합니다.

WireMock 손스텁과의 결정적 차이는, 스텁이 제공자 검증과 같은 계약에서 파생된다는 점입니다. 제공자가 계약을 어기면 빌드가 깨집니다.

### 2.1 SCC 는 "서버"가 아니다

SCC 는 Maven 플러그인(빌드 시점)과 stub-runner 라이브러리(테스트 시점) 두 조각뿐입니다. 상시 떠 있어야 할 SCC 서버나 데몬은 없습니다. 계약을 공유하려고 별도 서버를 띄우는 것은 Pact 의 Pact Broker 이야기이고, SCC 는 기존 Maven 이나 Git 인프라를 재사용합니다.

### 2.2 전체 흐름
```
[계약 .groovy]  (제공자 모듈: customer-web/src/test/resources/contracts)
     |  spring-cloud-contract-maven-plugin
     |--> (1) 제공자 검증 테스트(CustomerTest) 자동 생성 및 실행
     |        실제 컨트롤러가 계약대로 응답하는지 검증 (실패하면 빌드 중단)
     |
     +--> (2) 같은 계약 -> WireMock 스텁(JSON) -> customer-web-...-stubs.jar 패키징 및 설치
                                                     |
[소비자 auth-integration] StubRunner 가 stubs.jar 의 JSON 을 꺼내 임베디드 WireMock 기동
                          HttpSubjectProvisionAdapter 가 진짜 HTTP 호출하여 검증
```
요점은 (2)의 스텁이 (1)에서 "제공자도 정말 이렇게 응답함"이 검증된 것이라, 드리프트가 빌드에서 잡힌다는 것입니다.


## 3. 제공자 측 셋업 (customer-web, employee-web)

제공자마다 세 가지를 갖춥니다. (1) 계약, (2) 베이스 클래스, (3) 플러그인 설정.

### 3.1 pom (플러그인과 의존성)

`customer-service/customer-web/pom.xml` 입니다.

```xml
<dependencies>
    ...
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-contract-verifier</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build><plugins>
    <plugin>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-contract-maven-plugin</artifactId>
        <version>4.1.4</version>
        <extensions>true</extensions>   <!-- stubs 산출물을 빌드 라이프사이클에 붙임 -->
        <configuration>
            <testFramework>JUNIT5</testFramework>
            <baseClassForTests>com.brunosong.system.customer.web.contract.CustomerContractBase</baseClassForTests>
        </configuration>
    </plugin>
</plugins></build>
```

### 3.2 계약 (Groovy DSL)

위치는 `customer-web/src/test/resources/contracts/customer/` 입니다. 예시는 `shouldReturnCustomerUuidWhenFoundByEmail.groovy` 입니다.

```groovy
package contracts.customer
import org.springframework.cloud.contract.spec.Contract

Contract.make {
    description "이메일로 고객을 찾으면 200 과 customerUuid 를 반환한다"
    request {
        method GET()
        urlPath('/api/customers') {
            queryParameters { parameter('email', 'found@example.com') }
        }
    }
    response {
        status OK()
        headers { contentType(applicationJson()) }
        body(customerUuid: '9b8e7d6c-5a4b-3c2d-1e0f-a1b2c3d4e5f6')
    }
}
```

POST 계약은 요청 바디를 auth 가 보내는 `{email,name}` 과 정확히 맞춥니다. 그래야 스텁이 매칭됩니다.
```groovy
request {
    method POST(); url '/api/customers'
    headers { contentType(applicationJson()) }
    body(email: 'bob@example.com', name: 'Bob')
}
response {
    status OK(); headers { contentType(applicationJson()) }
    body(customerUuid: '11111111-2222-3333-4444-555555555555')
}
```

### 3.3 베이스 클래스 (컨트롤러와 Mock 포트)

생성된 검증 테스트가 `extends` 하는 클래스입니다. standalone MockMvc 로 컨트롤러만 띄우고 포트를 목킹합니다. Mock 이 돌려주는 값은 계약의 응답과 정확히 일치해야 합니다. 일치하지 않으면 생성된 테스트가 실패하는데, 이것이 의도된 안전장치입니다.

`customer-web/src/test/java/.../contract/CustomerContractBase.java` 입니다.

```java
public abstract class CustomerContractBase {
    @BeforeEach
    void setUp() {
        RegisterCustomerUseCase registerCustomer = mock(RegisterCustomerUseCase.class);
        UpdateCustomerUseCase updateCustomer = mock(UpdateCustomerUseCase.class);
        DeleteCustomerUseCase deleteCustomer = mock(DeleteCustomerUseCase.class);
        CustomerFinder customerFinder = mock(CustomerFinder.class);

        when(customerFinder.findCustomerUuidByEmail("found@example.com"))
                .thenReturn(Optional.of("9b8e7d6c-5a4b-3c2d-1e0f-a1b2c3d4e5f6"));   // 계약과 동일
        when(customerFinder.findCustomerUuidByEmail("missing@example.com"))
                .thenReturn(Optional.empty());
        when(registerCustomer.register(any()))
                .thenReturn("11111111-2222-3333-4444-555555555555");

        RestAssuredMockMvc.standaloneSetup(
                new CustomerController(registerCustomer, updateCustomer, deleteCustomer, customerFinder));
    }
}
```

employee 는 `EmployeeController` 가 POST 등록 후 `finder.findByEmail` 로 재조회해 응답하므로, 베이스에서 `register` 와 `finder` 를 둘 다 목킹합니다(`EmployeeContractBase`).

### 3.4 install 이 만드는 것

```bash
mvn install -pl customer-service/customer-web -am
```

```
META-INF/com.brunosong/customer-web/1.0-SNAPSHOT/
  contracts/customer/*.groovy   원본 계약(참고 및 추적용)
  mappings/customer/*.json      WireMock 스텁 (auth StubRunner 가 실제 사용)
```
위 명령은 (1) 생성된 `CustomerTest` 를 실행하고, (2) `customer-web-1.0-SNAPSHOT-stubs.jar` 를 만들어 `~/.m2` 에 설치합니다. 제공자 검증이 실패하면 install 자체가 실패하고 stubs jar 도 나오지 않습니다.

## 4. stubs.jar 의 정체 (코드가 아니라 데이터)

`customer-web-1.0-SNAPSHOT-stubs.jar` 안에는 자바 클래스가 없고, 계약과 매핑 데이터만 들어 있습니다.
```
META-INF/com.brunosong/customer-web/1.0-SNAPSHOT/
  contracts/customer/*.groovy   원본 계약(참고 및 추적용)
  mappings/customer/*.json      WireMock 스텁 (auth StubRunner 가 실제 사용)
```

소비자 좌표 `("com.brunosong","customer-web","1.0-SNAPSHOT","stubs")` 가 곧 이 경로입니다. `groupId/artifactId/version` 이 폴더가 되고, classifier `stubs` 가 이 jar 를 가리킵니다.


mappings JSON 예시(GET 조회 성공)는 표준 WireMock 스텁입니다.

`{   "request": {     "urlPath": "/api/customers", "method": "GET",     "queryParameters": { "email": { "equalTo": "found@example.com" } }   },   "response": {     "status": 200,     "body": "{\"customerUuid\":\"9b8e7d6c-5a4b-3c2d-1e0f-a1b2c3d4e5f6\"}",     "headers": { "Content-Type": "application/json" }   } }`

POST 는 바디 매칭이 JsonPath 로 들어갑니다. 예: `"matchesJsonPath": "$[?(@.['email'] == 'bob@example.com')]"`.

## 5. 소비자 측 셋업 (auth-integration)

### 5.1 pom (stub-runner 와 스텁 jar 의존성)

`auth-service/auth-integration/pom.xml` 입니다.

![](http://localhost:63342/markdownPreview/1140205105/docs)

`<dependency>     <groupId>org.springframework.cloud</groupId>     <artifactId>spring-cloud-starter-contract-stub-runner</artifactId>     <scope>test</scope> </dependency> <!-- 스텁 jar 를 test 클래스패스에 직접 의존으로(견고화): 리액터 순서 강제, 클래스패스 확보.     스텁 본체(매핑 JSON)만 필요하므로 전이 의존은 전부 제외. --> <dependency>     <groupId>com.brunosong</groupId>     <artifactId>customer-web</artifactId>     <version>1.0-SNAPSHOT</version>     <classifier>stubs</classifier>     <scope>test</scope>     <exclusions><exclusion><groupId>*</groupId><artifactId>*</artifactId></exclusion></exclusions> </dependency> <!-- employee-web 도 동일 -->`

### 5.2 계약 테스트 (StubRunner 와 어댑터)

`auth-integration/.../HttpSubjectProvisionAdapterContractTest.java` 입니다.

![](http://localhost:63342/markdownPreview/1140205105/docs)

`@RegisterExtension static StubRunnerExtension stubRunner = new StubRunnerExtension()         .downloadStub("com.brunosong", "customer-web", "1.0-SNAPSHOT", "stubs")         // CLASSPATH: 스텁이 test 의존성으로 클래스패스에 있으므로 .m2 설치 순서에 안 흔들림         .stubsMode(StubRunnerProperties.StubsMode.CLASSPATH); @BeforeEach void setUp() {     int port = stubRunner.findStubUrl("com.brunosong", "customer-web").getPort();     RestClient client = RestClient.builder().baseUrl("http://localhost:" + port).build();     customerAdapter = new HttpSubjectProvisionAdapter(client, "/api/customers", "customerUuid"); } @Test void findByEmail_whenFound_returnsSubjectId() {     Optional<SubjectId> result = customerAdapter.findByEmail("found@example.com");     assertThat(result).isPresent();     assertThat(result.get().value())             .isEqualTo(UUID.fromString("9b8e7d6c-5a4b-3c2d-1e0f-a1b2c3d4e5f6")); }`

employee 는 같은 어댑터를 `(client, "/api/employees", "id")` 로 구성해 employee-web 스텁에 붙입니다 (`HttpSubjectProvisionAdapterEmployeeContractTest`).

## 6. 실행 방법

견고화(스텁을 test 의존성으로 선언하고 CLASSPATH 사용) 덕분에 리액터가 순서를 알아서 맞춥니다.

![](http://localhost:63342/markdownPreview/1140205105/docs)

`[![](http://localhost:63342/markdownPreview/828188604/commandRunner/runrun.png)](http://localhost:63342/markdownPreview/828188604/markdown-preview-index-4n607q6i4qimuq1hq7g1nn8akn.html#)# 권장: 루트에서 한 번. auth-integration 이 customer/employee-web 의존이라 그들이 먼저 빌드됨 mvn install # 또는 명시적으로 mvn install -pl customer-service/customer-web,employee-service/employee-web -am   # 스텁 생성 및 설치 [![](http://localhost:63342/markdownPreview/828188604/commandRunner/run.png)](http://localhost:63342/markdownPreview/828188604/markdown-preview-index-4n607q6i4qimuq1hq7g1nn8akn.html#)mvn test    -pl auth-service/auth-integration                                     # 그 스텁으로 검증 [![](http://localhost:63342/markdownPreview/828188604/commandRunner/run.png)](http://localhost:63342/markdownPreview/828188604/markdown-preview-index-4n607q6i4qimuq1hq7g1nn8akn.html#)`

이 프로젝트의 mvn 실행 환경은 `JAVA_HOME` 이 JDK21, mvn 은 IntelliJ 번들 경로이며 PowerShell 로 실행합니다.

현재 통과 현황(auth-integration)은 수동 WireMock 5건, customer 계약 3건, employee 계약 3건으로 합계 11건입니다. 제공자 측은 `CustomerTest` 3건, `EmployeeTest` 3건(생성됨)입니다.

## 7. 버전과 의존 관계

- Spring Boot 3.3.5, Spring Cloud 2023.0.3(BOM 관리), spring-cloud-contract-maven-plugin 4.1.4.
- SCC stub-runner 가 가져오는 WireMock 은 wiremock-jre8-standalone 2.35.1(HTTP/1.1 전용)입니다. 그래서 수동 WireMock 테스트도 이 WireMock 을 공유합니다. 중복 클래스를 피하려고 `wiremock-standalone` 직접 의존은 제거했습니다.
- 제공자 검증 어셈블은 RestAssured MockMvc standalone 입니다. 실 DB 나 컨텍스트 없이 컨트롤러만 띄우고 포트를 Mockito 목으로 둡니다.

## 8. 운영 규칙과 주의

- 계약이 바뀌면 제공자를 다시 빌드해야 새 스텁이 나옵니다. test 의존성 선언으로 리액터가 자동 처리합니다.
- 베이스 클래스의 Mock 값은 계약 값과 같아야 합니다. 어긋나면 생성된 제공자 테스트가 실패하며, 이는 의도된 안전장치입니다.
- 제공자 검증은 컨트롤러와 계약 사이만 봅니다(라우팅, DTO 직렬화, 상태코드). 포트 아래(서비스, DB)는 목킹돼 빠집니다. DB 매핑까지 보려면 `@SpringBootTest` 기반 베이스로 바꿉니다. 느리지만 더 넓게 봅니다.

## 9. 배포 형태별 변형

### 9.1 모노레포(현재) vs 별개 레포

스텁 공유 채널만 다르고, 새로 띄울 서버는 없습니다.

||stubsMode|스텁 출처|
|---|---|---|
|모노레포(현재)|`CLASSPATH`(또는 `LOCAL`)|test 의존성 또는 로컬 `~/.m2`|
|별개 레포|`REMOTE`|공유 Maven 저장소(Nexus, Artifactory) 또는 Git 계약 레포|

별개 레포면 제공자가 `[![](http://localhost:63342/markdownPreview/828188604/commandRunner/run.png)](http://localhost:63342/markdownPreview/828188604/markdown-preview-index-4n607q6i4qimuq1hq7g1nn8akn.html#)mvn deploy` 로 stubs jar 를 Nexus 에 올리고, 소비자는 `REMOTE` 와 `repoRoot` 로 받습니다.

![](http://localhost:63342/markdownPreview/1140205105/docs)

`new StubRunnerExtension()     .downloadStub("com.brunosong", "customer-web", "1.0-SNAPSHOT", "stubs")     .stubsMode(StubRunnerProperties.StubsMode.REMOTE)     .repoRoot("https://nexus.example.com/repository/maven/");`

### 9.2 Maven 방식 vs 웹 방식(스텁 실행)

- Maven 방식(현재): 스텁을 jar 로 배포하고, 테스트 내 임베디드 WireMock 으로 잠깐 실행합니다.
- 웹 방식: Stub Runner Boot 입니다. 스텁들을 독립 HTTP 서비스로 상시 띄웁니다(비-JVM 소비자나 공용 dev 환경용).

### 9.3 제공자가 모놀리식이면

계약 테스팅의 트리거는 "마이크로서비스인가"가 아니라 "독립 배포 + HTTP 경계가 있는가"입니다.

- customer 가 모놀리식이지만 auth 가 여전히 HTTP 로 부른다면 그대로 적용합니다. 플러그인, 계약, 베이스를 그 모놀리식 모듈에 두고, 좌표만 모놀리식 GAV 로 바꿉니다(`downloadStub("...","customer-monolith",...)`).
- auth 와 customer 가 한 모놀리식이고 인-프로세스로 호출한다면 계약 테스팅은 불필요합니다. `HttpSubjectProvisionAdapter` 대신 인-프로세스 어댑터가 `SubjectProvisionPort` 를 구현하고(같은 앱의 유스케이스 직접 호출), 일반 단위 및 통합 테스트로 검증합니다. 포트는 그대로 두고 어댑터만 교체하는 헥사고날 방식입니다.

## 10. 현재 파일 맵

![](http://localhost:63342/markdownPreview/1140205105/docs)

`제공자   customer-service/customer-web/    pom.xml                                   # SCC 플러그인, verifier    src/test/resources/contracts/customer/    # 계약 3건 (.groovy)    src/test/java/.../contract/CustomerContractBase.java  employee-service/employee-web/    pom.xml    src/test/resources/contracts/employee/    # 계약 3건 (.groovy)    src/test/java/.../contract/EmployeeContractBase.java 소비자   auth-service/auth-integration/    pom.xml                                   # stub-runner, customer/employee-web:stubs 의존    src/main/java/.../adapter/subject/HttpSubjectProvisionAdapter.java   # 테스트 대상(SUT)    src/test/java/.../adapter/subject/      HttpSubjectProvisionAdapterTest.java                  # 수동 WireMock (5건)      HttpSubjectProvisionAdapterContractTest.java          # customer 계약 (3건, CLASSPATH)      HttpSubjectProvisionAdapterEmployeeContractTest.java  # employee 계약 (3건, CLASSPATH)  auth-service/auth-application/    src/test/java/.../registration/RegisterWithPasswordServiceTest.java  # 유스케이스 단위 (3건, Mockito)`