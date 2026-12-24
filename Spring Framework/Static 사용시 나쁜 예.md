---
tags:
  - Spring-BadCase
library: "Spring-Boot-Change"
선택: "No"
---

# Static 사용시 나쁜 예

Spring 레거시를 SpringBoot로 바꾸다가 만난 아주 힘든 케이스를 정리했습니다. 무엇이 문제였고 어떻게 고치는 게 좋은지 다룹니다.

---

## 1. 문제

```java
public class ServerProfiles {

		public static Properties readServiceConfig() {
			Properties properties = null;
			YamlPropertiesFactoryBean factory = new YamlPropertiesFactoryBean();
			factory.setResources(new ClassPathResource("config/application.yml"));
			properties = factory.getObject();
			return properties;
		}
	
		public static Properties readConstConfig() {
			String active = ServerProfiles.readServiceConfig().getProperty("spring.profiles.active");
			YamlPropertiesFactoryBean factory = new YamlPropertiesFactoryBean();
			factory.setResources(new ClassPathResource("config/const-" + active + ".yml"));
			return factory.getObject();
		}
		
		public static Properties readActiveConfig() {
			Properties properties = null;
			String active = readServiceConfig().getProperty("spring.profiles.active");
	
			YamlPropertiesFactoryBean factory = new YamlPropertiesFactoryBean();
			factory.setResources(new ClassPathResource("config/application-" + active + ".yml"));
			
			properties = factory.getObject();
			
			return properties;
		}
}
```

이런 코드가 있습니다. 문제를 하나씩 분석해 보겠습니다.

### 1.1 멀티프로필을 설정하기가 힘들다

```java
factory.setResources(new ClassPathResource("config/application.yml"));
```

애플리케이션 설정이 하드코딩으로 박혀 있습니다. 이 상황에서는 로컬, 개발, 운영 환경에 따라 설정 파일을 교체하지 않고서는 어떤 방법으로도 해결할 수 없습니다.

### 1.2 설정 파일 교체가 힘들어 DB정보는 JNDI를 쓴다

설정 파일을 환경마다 바꾸는 것도 위험하고 관리가 안 되기 때문에, 디비 정보는 톰캣의 Context.xml에 JNDI 설정으로 관리하게 됩니다.

### 1.3 프로필별로 IF문을 쓴다

```java
String spring_profiles= ServerProfiles.readServiceConfig().getProperty("spring.profiles.active");
if( ((spring_profiles.equals("dev")||spring_profiles.equals("local"))) {...}
```

application.yml에 박혀 있는 정보를 읽어 쓰기 때문에 믿음이 가지 않습니다. 차라리 System.getProperty()를 쓰는 게 더 나은 판단일 수 있다고 생각합니다.

---

## 2. 해결방법 찾기

가장 문제가 되는 클래스가 있습니다.

```java
public class ConstantsManager extends Constants {
	
		public static String ABC_URL = getCodeGlobal("yourUrl");

		// yaml 값 키 조회 
		public static String getCodeConst(String key){		
			return ServerProfiles.readConstConfig().getProperty("const.codeMap." + key , "");
		}
		
		public static String getCodeGlobal(String key){		
			return ServerProfiles.readConstConfig().getProperty("const.global." + key , "");
		}
		...
		
}
```

여기서 가장 큰 문제는 모든 메소드가 static이라는 점입니다. 게다가 정적 멤버 변수를 정적 메소드 호출로 초기화하고 있어서, 클래스가 로드될 때 초기화가 일어납니다.

```java
ConstantsManager.getCodeConst("C000000");
ConstantsManager.ABC_URL + "";
```

대부분 이렇게 쓰고 있습니다. getCodeConst() 메소드가 environment를 가져가게 하면 간단히 해결될 것 같지만, static 메소드라 그것도 쉽지 않아 보입니다. 그래도 해보겠습니다.

먼저 `ConstantsManager`를 스프링 빈으로 관리하도록 바꿉니다.

```java
@Component
public class ConstantsManager extends Constants { ... }
```

그리고 테스트 케이스를 작성합니다. 레거시에 테스트 케이스를 만드는 건 쉽지 않은 작업입니다. 일단 스프링 빈으로 등록했으니 빈이 제대로 동작하는지 보겠습니다.

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = {ConstantsManager.class})
class ConstantsManagerTest {

    @Autowired
    ConstantsManager constantsManager;
    
    @Test
    void test() {
        Assertions.assertThat(constantsManager).isNotNull();
    }
}
```

하지만 에러가 납니다. `ServerProfiles` 클래스에서 파일을 찾을 수 없다는 이유입니다. `ServerProfiles`를 Mock으로 만들어 쓰면 될 것 같지만 static입니다.

Static을 모킹해서 테스트 케이스를 만들어 보겠습니다.

```java
@SpringJUnitConfig(ConstantsManager.class)
class ConstantsManagerTest {

    @Autowired
    ConstantsManager constantsManager;

    @Test
    void test() {
        try (MockedStatic<ServerProfiles> serverProfilesMock = Mockito.mockStatic(ServerProfiles.class)) {

            // ServerProfiles의 spring.profiles.active 값을 반환하도록 모킹
            Properties mockServiceProperties = new Properties();
            mockServiceProperties.setProperty("spring.profiles.active", "dev");
            serverProfilesMock.when(ServerProfiles::readServiceConfig).thenReturn(mockServiceProperties);

            // ServerProfiles의 readConstConfig() 메서드 모킹
            Properties mockConstProperties = new Properties();
            mockConstProperties.setProperty("const.somekey", "somevalue");
            serverProfilesMock.when(ServerProfiles::readConstConfig).thenReturn(mockConstProperties);
            
        }
    }
}
```

Mockito.mockStatic()으로 static 클래스를 모킹합니다. 그리고 when().thenReturn()으로 리턴값을 지정합니다.

얼핏 보면 잘된 것 같습니다. 돌려 보지만 여전히 실패합니다.

`Caused by: java.io.FileNotFoundException: class path resource [config/const-null.yml]`

분명히 모킹했는데 왜 readConstConfig()가 실행됐을까요? static은 메모리에 올라가자마자 모든 메소드를 실행할까요? 그렇지 않습니다. 자바 기초입니다. 그럼 스프링 설정에 문제가 있을까요? 쓰는 설정이 얼마 없어서 특별한 오류는 없어 보입니다.

그렇다면 `ConstantsManager`에 문제가 있을 가능성이 큽니다. 빈이 만들어지자마자 실행되려면 생성자, 정적 초기화 블록, 인스턴스 초기화 블록 정도가 있습니다.

```java
@Component
public class ConstantsManager extends Constants {
	public static String ABC_URL = getCodeGlobal("ABC");
	...
}
```

static 필드에서 메소드를 호출해서 생긴 문제였습니다.

`ConstantsManager`는 타깃 객체인데 이 부분을 어떻게 테스트해야 할까요? `ConstantsManager`를 Mock 객체이면서 동시에 타깃 객체로 쓸 수 있을까요?

### 2.1 Static 필드 테스트하기

먼저 static 필드를 테스트해 보겠습니다. 스프링 빈을 만들지 않고 테스트합니다.

```java
public class ConstantsManagerSample {
		public static String ABC_URL = getCodeGlobalTest("ABC");
		public static String getCodeGlobalTest(String key){		
				return "TEST : " + key;
		}
}
```

이 상황에서 getCodeGlobal()이 모킹되도록 해보겠습니다.

```java
@Test
void test() {
    try(MockedStatic<ConstantsManagerSample> mockStatic = Mockito.mockStatic(ConstantsManagerSample.class)) {
        mockStatic.when(() -> ConstantsManagerSample.getCodeGlobalTest(any())).thenReturn("BRUNOSONG");

        Assertions.assertThat(ConstantsManagerSample.ABC_URL).isEqualTo("TEST : ABC");
        Assertions.assertThat(ConstantsManagerSample.getCodeGlobalTest("ABC")).isEqualTo("BRUNOSONG");
    }
}
```

여기서 중요하게 봐야 할 부분이 있습니다.

`Assertions.assertThat(ConstantsManagerSample.ABC_URL).isEqualTo("TEST : ABC");`

이 부분은 모킹되지 않았습니다. `ABC_URL` 정적 멤버 변수는 클래스 로드 시점에 초기화됩니다. 그래서 모킹을 걸기 전에 이미 메소드를 호출해 값을 가지고 있습니다.

이 부분을 해결할 방법이 있을까요? 이것저것 생각해 볼 수는 있지만 상당히 힘든 일입니다. 그래서 static을 쓰면 테스트가 힘들어집니다. 이 정도면 테스트가 가능하도록 리팩토링을 해야 합니다.

---

## 3. 리팩토링

먼저 `public static String ABC_URL = getCodeGlobal("yourUrl");` 이 정적 멤버 변수를 해결해야 합니다. 그나마 다행인 것은 `ConstantsManager`에서 50개 정도만 쓰이고, 서비스 쪽에서는 `ConstantsManager.XXX` 형태로 쓴다는 점입니다.

```java
@Service
public class SampleService {
		public void method() {
				...
				String url = ConstantsManager.ABC_URL + list.getUrl1() +"/"+ list.getUrl2() +"/";
				...
		}
}
```

서비스 쪽은 스프링 빈으로 관리되기 때문에 `@Value`로 처리하도록 합니다.

```java
@Service
public class SampleService {

		@Value("${abcUrl}")
		private String abcUrl;
		
		public void method() {
				...
				String url = abcUrl + list.getUrl1() +"/"+ list.getUrl2() +"/";
				...
		}
}
```

같은 `ConstantsManager` 클래스 안에서는 이렇게 쓰입니다.

```java
public static String ABC_URL = getCodeGlobal("ABC");

private static ConcurrentHashMap<String, Object> CONT_TRIAL(){
		ConcurrentHashMap<String, Object> returnMap = new ConcurrentHashMap<String, Object>();
		....
		aiMathOrderMap.put("imgNormal", ABC_URL + "trial/TEMP.PNG");
		aiMathOrderMap.put("imgPress", ABC_URL + "trial/TEMP.PNG");
}
```

이 부분도 쓰는 쪽 내부에서 호출하도록 바꿔 줍니다.

```java
private static ConcurrentHashMap<String, Object> CONT_TRIAL(){
		String ABC_URL = getCodeGlobal("ABC");
		ConcurrentHashMap<String, Object> returnMap = new ConcurrentHashMap<String, Object>();
		....
		aiMathOrderMap.put("imgNormal", ABC_URL + "trial/TEMP.PNG");
		aiMathOrderMap.put("imgPress", ABC_URL + "trial/TEMP.PNG");
}
```

여기까지 하면 정적 멤버 변수가 초기화되면서 정적 메소드를 호출하는 문제는 해결됩니다.

### 3.1 다시 테스트

다시 테스트하려는데 또 다른 문제가 생겼습니다.

```java
public static ConcurrentHashMap<String, Object> CONT_TRIAL_MAP = CONT_TRIAL();

private static ConcurrentHashMap<String, Object> CONT_TRIAL(){...}
```

getCodeGlobal("ABC") 메소드를 CONT_TRIAL() 메소드 안에서 호출해서 생긴 문제입니다.

이제 상세 분석이 필요합니다. `CONT_TRIAL_MAP`이 어디서 쓰이는지 확인해 보니 서비스 클래스 하나에서만 쓰고 있었습니다. 그럼 왜 저 부분이 공통 영역 클래스에 들어와 있었을까요? 이것저것 살펴본 결과, 어떤 정보를 디비에 저장하기도 애매하고 파일에 담기도 애매해서 하드코딩으로 담아 둔 것으로 보입니다. `freeOrder.add(ConstantsManager.CONT_TRIAL_MAP);` 부분입니다.

> [!tip]
> `ConstantsManager.CONT_TRIAL_MAP`과 `ConstantsManager.CONT_TRIAL()`은 무엇이 달라서 하나는 public, 다른 하나는 private을 썼을까요?
>
> 초기화해 놓고 쓰면 `ConcurrentHashMap<String, Object>`이 계속 생성되지 않고 재사용되기 때문입니다. 그리고 불변 객체가 되기 때문입니다.

이 문제를 해결하려면 스프링 초기화 시점에 CONT_TRIAL()이 만들어져야 합니다. 클래스 로드 시점에 초기화되면 스프링 프로퍼티 값을 세팅할 수 없기 때문입니다.

`@PostConstruct`로 스프링 초기화 시점에 값이 세팅되도록 바꿉니다.

```java

@Component
public class ConstantsManager extends Constants {
		public static ConcurrentHashMap<String, Object> CONT_TRIAL_MAP;
	
		@PostConstruct
		public void init() {
		    CONT_TRIAL_MAP = CONT_TRIAL();
		}
		...
}
```

하지만 여전히 되지 않습니다. 다른 곳에도 정적 멤버 변수를 정적 메소드의 값으로 초기화하는 같은 문제가 있기 때문입니다.

```java
private static final String DOMAIN = ConstantsManager.getCodeConst("S001");
```

이런 것들은 `@Value`로 간단히 처리할 수 있습니다. 작업하면서 느낀 점은 초반 설정이 정말 중요하다는 것입니다. 한번 이렇게 설정이 시작되면 모두가 그 설정을 쓰게 되고, 프로젝트가 커질수록 지금처럼 힘든 결과를 낳습니다.

> [!tip]
> `ServerProfiles.readConstConfig().getProperty("const.codeMap")`은 프로퍼티에 Code를 설정해 놓고 쓴 경우입니다.
>
> 이처럼 디비에 코드가 없고 어딘가에 코드를 정의해야 한다면 어떤 방식이 좋을까요? 여러 방법이 있습니다.
>
> -  YML, JSON, 프로퍼티 파일에 정의
>    * 파일 수정만으로 코드 변경없이 재배포를 할 수 있는 장점
>
> - 기본인 데이터베이스에 정의
>    * 가장 기본이라 생략 (하지만 디비에 성능이슈가 생길 수 있습니다)
>
> - Enum 클래스에 정의
>    * 코드가 고정적이고 변경될 가능성이 적은 경우에 유리합니다. 다만 수정시 클래스를 재 배포가 필요합니다.

### 3.2 리팩토링

다시 테스트해 봤지만 이 상태로는 답이 없어서 `ServerProfiles`부터 리팩토링해야 할 것 같습니다.

다행히 `ServerProfiles`를 쓰는 곳은 `ConstantsManager`가 전부라, 이곳만 리팩토링하면 해결될 것으로 기대합니다.

`ConstantsManager`를 쓰는 모든 정적 멤버 변수를 제거했으니 이제 초기화 작업을 처리합니다.

```java
@Component
public class ConstantsManager extends Constants {
   	private final Environment env;
		public static Environment staticEnv;
		
		@Autowired
		public ConstantsManager(Environment env) { 
			this.env = env; 
			this.staticEnv = env;
		}
		
		public static String getCodeConst(String key){
			return staticEnv.getProperty("const.codeMap." + key , "");
		}
		
		public static String getCodeGlobal(String key){		
			return staticEnv.getProperty("const.global." + key , "");
		}
		
		public static String getMsgCode(String key){		
			return staticEnv.getProperty("const.msgCode." + key , "");
		}
	...	
}
```

### 3.3 테스트

```java
@SpringJUnitConfig(ConstantsManager.class)
@TestPropertySource(properties = {
        "const.global.brunosong=veryGood"
})
class ConstantsManagerTest {

    @Autowired
    ConstantsManager constantsManager;

    @Test
    void 스테틱_Environment_작동확인() {
        Assertions.assertThat(ConstantsManager.getCodeGlobal("brunosong"))
			        .isEqualTo("veryGood");
    }
}
```

이제 테스트가 정상적으로 동작합니다. 이대로 계속 쓸 것은 아니고, 임시로 쓰면서 문제가 되는 부분을 천천히 없애 나갈 생각입니다. 길었지만 `ServerProfiles`를 쓰지 않고 해결하는 방법을 찾아냈습니다.
