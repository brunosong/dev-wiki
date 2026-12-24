---
tags:
  - Mapper
---

# @Mapper 단위테스트

서비스 간 의존성을 약하게 만들려고 쓰는 `org.mapstruct`를 테스트하는 방법을 정리했습니다.

### 1. 예제

1.1 Mapper

```java
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.IGNORE)
public interface ChapMapper {

    @Mapping(source = "gcSeq", target = "questionSeq" )
    @Mapping(source = "goodsSeq", target = "chapSeq" )
    @Mapping(source = "contentsSeq", target = "questionCode" )
    ChapQuestionCreateDto toChapQuestionCreateDto(TranVo tranVo);

}
```

![[@Mapper 단위테스트 01.png]]

`componentModel = "spring"`으로 스프링 빈에 등록합니다. `@Mapper`를 붙이고 컴파일하면 아래처럼 Impl이 붙은 클래스가 자동으로 만들어집니다.

```java
@Component
public class ChapMapperImpl implements ChapMapper {
    public ChapMapperImpl() {
    }

    public ChapQuestionDto.ChapQuestionCreateDto toChapQuestionCreateDto(TranVo tranVo) {
        if (tranVo == null) {
            return null;
        } else {
            ChapQuestionDto.ChapQuestionCreateDto chapQuestionCreateDto = new ChapQuestionDto.ChapQuestionCreateDto();
            if (tranVo.getGcSeq() != null) {
                chapQuestionCreateDto.setQuestionSeq(Long.parseLong(tranVo.getGcSeq()));
            }
            ...
        }
        ...
		}
}
```

![[@Mapper 단위테스트 02.png]]

Maven 사용 시 설정

```xml
<plugin>
		<groupId>org.apache.maven.plugins</groupId>
		<artifactId>maven-compiler-plugin</artifactId>
		<version>3.8.1</version>
		<configuration>
			<source>8</source> 
			<target>8</target>

			<annotationProcessorPaths>
				<path>
					<groupId>org.mapstruct</groupId>
					<artifactId>mapstruct-processor</artifactId>
					<version>1.5.2.Final</version>
				</path>
				<path>
					<groupId>org.projectlombok</groupId>
					<artifactId>lombok</artifactId>
					<version>1.18.26</version>
				</path>
				<path>
					<groupId>org.projectlombok</groupId>
					<artifactId>lombok-mapstruct-binding</artifactId>
					<version>0.2.0</version>
				</path>
			</annotationProcessorPaths>
		</configuration>
</plugin>
```

### 2. 테스트 목적

이 Mapper는 어떤 부분을 테스트해야 할까요? 크게 두 가지가 있을 것 같습니다.

- 변환(맵핑)기능이 잘 작동을 하는가?
- `@Mapping(source = "gcSeq", target = "questionSeq" )` 이런 어노테이션은 잘 작동하는가?

`@Mapping` 같은 기능은 라이브러리를 만든 사람들이 충분히 테스트했을 테니 굳이 테스트할 필요가 있나 싶을 수 있습니다. 하지만 어노테이션 때문에 자동으로 생성되는 Impl 클래스에 기능이 들어갑니다.

그래서 원하는 대로 매핑이 잘 되었는지에 초점을 맞춰 테스트하겠습니다.

### 3. 테스트 방법

예제를 찾아보면 대부분 `@SpringBootTest`로 테스트합니다. 하지만 서비스가 기동될 때 엄청나게 많은 설정이 함께 올라옵니다. `application-test.yml` 같은 프로퍼티를 가볍게 만들어 처리할 수도 있지만, `@SpringBootTest`는 기본적으로 시스템의 모든 `@Configuration`을 읽어 들입니다. 그래서 최대한 가볍게 테스트해 보겠습니다.

3.1 Junit 스프링 기능 확장

`@ExtendWith(SpringExtension.class)`로 스프링 기능을 쓸 수 있게 합니다.

3.2 설정 파일 셋팅

`@Mapping`은 컴파일 시점에 Impl 클래스를 만들고, 스프링이 기동되면서 `@ComponentScan`으로 빈에 등록됩니다. 이 Bean만 가져와서 테스트하겠습니다.

```java
@TestConfiguration
@ComponentScan(basePackages = "com.brunosong.mapper")
public class MapperConfig {}
```

TestConfiguration을 만들고 `@ContextConfiguration(classes = MapperConfig.class)`로 특정 경로의 빈만 스캔하도록 설정합니다.

### 4. 실행

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = MapperConfig.class)
class ChapMapperTest {

    @Autowired
    ChapMapper chapMapper;

    @Test
    void Mapping_어노테이션_변환_테스트() {

        TranVo tranVo = new TranVo();
        tranVo.setGcSeq("500");
        tranVo.setGoodsSeq("10000");
        tranVo.setContentsSeq("12345");

        ChapQuestionCreateDto createDto = chapMapper.toChapQuestionCreateDto(tranVo);

        Assertions.assertThat(createDto.getQuestionSeq()).isEqualTo(500L);
        Assertions.assertThat(createDto.getChapSeq()).isEqualTo(10000L);
        Assertions.assertThat(createDto.getQuestionCode()).isEqualTo("12345");
    }

}
```

![[@Mapper 단위테스트 03.png]]

테스트가 정상적으로 성공했습니다.

스프링 기능을 쓰면서 테스트할 때 `@SpringBootTest`가 편하기는 하지만 시간이 많이 걸립니다. 이런 방식이 조금 더 빠르고 목적이 분명한 테스트라고 생각합니다.

### 5. Gradle 설정

5.1 build.gradle

```groovy
...
annotationProcessor 'org.mapstruct:mapstruct-processor:1.5.2.Final'
annotationProcessor 'org.projectlombok:lombok:1.18.26'
annotationProcessor 'org.projectlombok:lombok-mapstruct-binding:0.2.0'

testImplementation 'org.projectlombok:lombok'
testImplementation 'org.springframework.boot:spring-boot-starter-test'
testImplementation 'org.springframework.kafka:spring-kafka-test'

testAnnotationProcessor 'org.projectlombok:lombok'
testAnnotationProcessor 'org.mapstruct:mapstruct-processor:1.5.2.Final'
testAnnotationProcessor 'org.projectlombok:lombok-mapstruct-binding:0.2.0'
...
```

위처럼 `testAnnotationProcessor`를 써서 테스트할 때 어노테이션 프로세서가 동작하게 합니다.

5.2 실행

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = ChapMapperTest.Config.class)
class ChapMapperTest {

		@TestConfiguration
		@ComponentScan(basePackageClasses = ChapMapper.class)
		static class Config {}

    @Autowired
    ChapMapper chapMapper;

    @Test
    void Mapping_어노테이션_변환_테스트() {
				...
    }
}
```

이번에는 `@TestConfiguration`을 테스트 클래스 안에 작성해서 테스트하면 정상 동작합니다.
