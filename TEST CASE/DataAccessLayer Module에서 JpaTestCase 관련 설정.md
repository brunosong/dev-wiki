---
tags:
  - JPA
---

# DataAccessLayer Module에서 JpaTestCase 관련 설정

헥사고날 아키텍처로 개발하던 중 DataAccess Layer 모듈에서 Jpa를 테스트하는 방법을 정리했습니다. metaupload 도메인을 개발하는 중입니다.

```
metaupload-service
├── metaupload-application
├── metaupload-dataaccess
├── metaupload-domain
└── pom.xml
```

---

## 1. 환경설정

### 1.1 Pom.xml

```xml
<dependencies>
      <dependency>
          <groupId>com.brunosong.msa</groupId>
          <artifactId>common-domain</artifactId>
      </dependency>
      <dependency>
          <groupId>com.brunosong.msa</groupId>
          <artifactId>metaupload-application-service</artifactId>
      </dependency>
      <dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-data-jpa</artifactId>
      </dependency>
      <dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-data-redis</artifactId>
      </dependency>
      <dependency>
          <groupId>com.fasterxml.jackson.core</groupId>
          <artifactId>jackson-databind</artifactId>
      </dependency>
      <dependency>
          <groupId>com.h2database</groupId>
          <artifactId>h2</artifactId>
          <scope>test</scope>
      </dependency>
</dependencies>
```

DDD 패턴으로 개발했기 때문에 모든 서비스에 모듈로 추가해서 씁니다. 그래서 pom.xml에는 외부에 접근하는 라이브러리만 추가합니다.

### 1.2 JpaRepository

```java
package com.brunosong.msa.system.metaupload.service.dataaccess.metaitem.repository;

...
@Repository
public interface MetaUploadLogJpaRepository extends JpaRepository<MetaUploadLogEntity,Integer> {

}
```

이 Repository를 테스트해 보겠습니다.

### 1.3 패키지 구조

```
metaitem
├── adaptor
├── entity
├── exception
├── mapper
└── repository
    ├── MetaItemRedisRepository
    └── MetaUploadLogJpaRepository
```

### 1.4 TestCase

```java
class MetaUploadLogJpaRepositoryTest {
    @Test
    void test() {
    }
}
```

위와 같이 테스트하고 싶습니다. 그럼 어떤 어노테이션을 써야 할까요?

### 1.5 @DataJpaTest

JPA 통합 테스트에는 보통 `@DataJpaTest`를 씁니다.

```java
@DataJpaTest
class MetaUploadLogJpaRepositoryTest {}
```

정상 동작할까요?

```java
java.lang.IllegalStateException: Unable to find a @SpringBootConfiguration, you need to use @ContextConfiguration or @SpringBootTest(classes=...) with your test
```

이런 오류를 내고 종료됩니다.

이유는 간단합니다. `@SpringBootConfiguration` 어노테이션이 없으면 SpringBoot 오토컨피그레이션이 동작하지 않아 관련 빈이 생성되지 않기 때문입니다.

`@DataJpaTest`는 JPA 통합테스트를 위해 Jpa 관련 빈과 Datasource 관련 빈만 골라 쓰기 때문에 `@SpringBootTest`보다 가볍게 동작합니다. 하지만 결국 스프링 부트 통합테스트라서 `@SpringBootApplication`이나 `@SpringBootConfiguration`이 필요합니다.

이 부분은 나중에 자세히 보겠습니다.

### 1.6 @SpringBootTest

이것도 마찬가지로 `@SpringBootConfiguration`이 필요하다는 에러를 냅니다. @SpringBootTest에는 classes로 컨피그를 임포트할 수 있습니다.

```java
@SpringBootConfiguration
public class MockJpaConfig {...}
```

```java
@SpringBootTest(classes = MockJpaConfig.class)
class MetaUploadLogJpaRepositoryTest {...}
```

이제는 오류가 나지 않습니다. 다만 Jpa 통합테스트를 위한 설정을 직접 해줘야 합니다.

### 1.7 @SpringJUnitConfig

이 설정을 쓴다는 것은 필요한 설정을 직접 로드해서 붙이겠다는 뜻입니다. 제가 필요하다고 생각하는 부분은 DataSource와 Jpa 설정입니다. `@DataJpaTest`를 쓰면 모든 설정을 자동으로 해줘서 편하지만, 여기서는 이 방식으로 하겠습니다.

```java
@SpringJUnitConfig(value = {DataSourceAutoConfiguration.class})
class MetaUploadLogJpaRepositoryTest {...}
```

![[DataAccessLayer Module에서 JpaTestCase 관련 설정 03.png]]

DataSource 관련 설정은 자동으로 올라온 것으로 보입니다.

```java
@SpringJUnitConfig(value = {DataSourceAutoConfiguration.class})
class MetaUploadLogJpaRepositoryTest {
    @Autowired
    DataSource dataSource;

    @Test
    void 데이터소스_생성확인() {
        Assertions.assertThat(dataSource).isNotNull();
    }
}
```

정상적으로 생성되었습니다. 하지만 test/resources/application.yml의 정보는 읽어 들이지 않은 것으로 보입니다.

![[DataAccessLayer Module에서 JpaTestCase 관련 설정 04.png]]

spring.datasource.hikari에 설정을 넣었는데도 동작하지 않습니다. `application.properties`를 읽지 못한 것으로 보입니다.

```java
@SpringJUnitConfig(value = {DataSourceAutoConfiguration.class})
@TestPropertySource(locations = "classpath:application.properties")
class MetaUploadLogJpaRepositoryTest {...}
```

@TestPropertySource를 추가하면 원하는 설정을 쓸 수 있습니다.
