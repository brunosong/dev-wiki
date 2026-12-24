---
tags:
  - Service
---

# Domain-Application-Service Module Test

헥사고날 아키텍처로 구성한 프로젝트에서 도메인 Service를 테스트하는 방법을 정리했습니다.

---

## 1. 패키지 구조

```xml
|─transfer-domain
│  ├─transfer-application-service
│  │  ├─src
│  │  │  ├─main
│  │  │  │  ├─java
│  │  │  │  │  └─com
│  │  │  │  │      └─brunosong
│  │  │  │  │          └─transfer
│  │  │  │  │              └─system
│  │  │  │  │                  └─transfer
│  │  │  │  │                      └─service
│  │  │  │  │                          ├─config
│  │  │  │  │                          ├─dto
│  │  │  │  │                          │  └─excution
│  │  │  │  │                          ├─mapper
│  │  │  │  │                          └─ports
│  │  │  │  │                              ├─input
│  │  │  │  │                              │  └─service
│  │  │  │  │                              └─output
│  │  │  │  │                                  ├─message
│  │  │  │  │                                  │  └─publisher
│  │  │  │  │                                  └─repository
│  │  │  │  └─resources
│  │  │  └─test
│  │  │      └─java
│  │  │          └─com
│  │  │              └─brunosong
│  │  │                  └─transfer
│  │  │                      └─system
│  │  │                          └─transfer
│  │  │                              └─service
│  └─transfer-domain-core
│      ├─src
│      │  ├─main
│      │  │  ├─java
│      │  │  │  └─com
│      │  │  │      └─brunosong
│      │  │  │          └─transfer
│      │  │  │              └─system
│      │  │  │                  └─transfer
│      │  │  │                      └─service
│      │  │  │                          ├─entity
│      │  │  │                          └─exception
```

`transfer-application-service`에 테스트 케이스를 작성해 보겠습니다.

![[Domain-Application-Service Module Test.png]]

헥사고날을 사용하기 때문에 모든 Port들은 인터페이스로 되어있습니다.

---

## 2. TestTarget

테스트를 진행할 클래스 입니다.

```java
package com.brunosong.transfer.system.transfer.service;

@Slf4j
@Component
public class TransferSendRepositoryHelper extends TransferSendHelper {

    private final SaveTargetRepository saveTargetRepository;

    public TransferSendRepositoryHelper(CourseRepository courseRepository, 
																		    ChapterRepository chapterRepository, 
																		    SaveTargetRepository saveTargetRepository) {
        super(courseRepository, chapterRepository);
        this.saveTargetRepository = saveTargetRepository;
    }

    @Override
    public void courseTransferProcess(ExcutionTransferCommand excutionTransferCommand) {

        List<Course> courseList = courseRepository.findAll();

        if(courseList.isEmpty()) {
            throw new CourseNotFoundException("Empty Course");
        }

        saveTargetRepository.saveCourses(courseList);
		}

    @Override
    void chapterTransferProcess(ExcutionTransferCommand excutionTransferCommand) {
	    ...
		}
}
```

헥사고날로 개발하면 도메인 로직에 집중할 수 있습니다. 그래서 로직이 실제로 잘 동작하는지 테스트하기에 아주 좋은 환경이 됩니다.

---

## 3. Setup TestConfiguration

이 도메인 모듈에는 `@SpringBootApplication`이 없습니다. 실제 애플리케이션을 실행하는 컨테이너는 다른 모듈에 있습니다. 하지만 Spring 기능으로 테스트해야 하기 때문에 Test에 맞는 컨피그 클래스를 작성해야 합니다. 먼저 `@SpringBootApplication`을 작성합니다.

### 3.1 TransferTestConfiguration

```java
@SpringBootApplication(scanBasePackages = "com.brunosong.transfer.system")
public class TransferTestConfiguration {...}
```

`@SpringBootTest`를 쓰려면 필요한 어노테이션입니다. 스프링 부트 기능이 특별히 필요하지 않다면 다른 방법도 있습니다. 아래에서 함께 보겠습니다.

다음으로 모든 Repository와 Publisher의 구현체가 없으므로 Mockito.mock으로 Mock 객체를 만들어야 합니다.

```java
@SpringBootApplication(scanBasePackages = "com.brunosong.transfer.system")
public class TransferTestConfiguration {
    @Bean
    public CourseRepository courseRepository() {
        return Mockito.mock(CourseRepository.class);
    }

    @Bean
    public ChapterRepository chapterRepository() {
        return Mockito.mock(ChapterRepository.class);
    }

    @Bean
    public SaveTargetRepository saveTargetRepository() {
        return Mockito.mock(SaveTargetRepository.class);
    }

    @Bean
    public CourseRequestPublisher courseRequestPublisher() {
        return Mockito.mock(CourseRequestPublisher.class);
    }

    @Bean
    public ChapterRequestPublisher chapterRequestPublisher() {
        return Mockito.mock(ChapterRequestPublisher.class);
    }
}
```

### 3.2 TestClass Configuration

실제 테스트를 작성할 클래스에 필요한 어노테이션을 붙입니다.

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
@SpringBootTest(classes = TransferTestConfiguration.class)
class TransferSendRepositoryHelperTest {...}
```

`@TestInstance`로 테스트 클래스 인스턴스를 매번 만드는 비용을 줄이고 인스턴스 값을 공유합니다. 그리고 `@SpringBootTest`로 필요한 설정만 가져와 씁니다.

> [!tip]
> `@SpringBootTest(classes = TransferTestConfiguration.class)`
> classes를 지정하면 SpringBoot AutoConfiguration이 활성화되지 않습니다. 정말 필요한 부분만 가져와 씁니다.
> 예를 들어 DataSource, RestTemplate, Environment, ApplicationContext, WebMvcConfigurer 등이 자동으로 주입되지 않습니다. `@SpringJUnitConfig`와 비슷하다고 보면 됩니다.

---

## 4. Test Class

이 예제는 설정만 보여 주려는 것이라 복잡한 로직 없이 간단한 테스트를 만들겠습니다.

```java

@TestInstance(TestInstance.Lifecycle.PER_CLASS)
@SpringBootTest(classes = TransferTestConfiguration.class)
class TransferSendRepositoryHelperTest {

    @Autowired
    TransferSendRepositoryHelper transferSendRepositoryHelper;
		...
}
```

실제 테스트할 클래스를 가져옵니다. 이 클래스를 Autowired할 수 있는 이유는 scanBasePackages를 지정해 @Component를 읽어 들였기 때문입니다.

그리고 Mock 객체들을 가져옵니다.

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
@SpringBootTest(classes = TransferTestConfiguration.class)
class TransferSendRepositoryHelperTest {

    @Autowired
    TransferSendRepositoryHelper transferSendRepositoryHelper;
		
	  @Autowired
    CourseRepository courseRepository;

    @Autowired
    SaveTargetRepository saveTargetRepository;
}
```

전체 소스입니다.

```java
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
@SpringBootTest(classes = TransferTestConfiguration.class)
class TransferSendRepositoryHelperTest {

    @Autowired
    TransferSendRepositoryHelper transferSendRepositoryHelper;

    @Autowired
    CourseRepository courseRepository;

    @Autowired
    ChapterRepository chapterRepository;

    @Autowired
    SaveTargetRepository saveTargetRepository;

    private ExcutionTransferCommand excutionTransferCommand;
    private List<Course> courseList;

    @BeforeAll
    public void init() {
        excutionTransferCommand = new ExcutionTransferCommand();
        courseList = new ArrayList<>();
        courseList.add(new Course(1L, "테스트 코스1"));

        when(courseRepository.findAll()).thenReturn(courseList);
    }

    @Test
    void COURSE_정상적으로_로직이_흘러갔다() {
        transferSendRepositoryHelper.courseTransferProcess(excutionTransferCommand);
        verify(courseRepository,times(1)).findAll();
        verify(saveTargetRepository,times(1)).saveCourses(courseList);
    }

    @Test
    void COURSELIST_값이없을때_EXCEIPTION을_반환한다() {
        when(courseRepository.findAll()).thenReturn(Collections.emptyList());

        assertThrows(CourseNotFoundException.class, () -> {
            transferSendRepositoryHelper.courseTransferProcess(excutionTransferCommand);
        });

        verify(courseRepository,times(1)).findAll();
    }
}
```

정상 동작했는지와 익셉션이 발생했을 때의 테스트 케이스만 간단히 작성했습니다.

이렇게 헥사고날 아키텍처를 쓰면 코어 도메인 테스트 코드를 훨씬 쉽고 정확하게 작성할 수 있습니다.
