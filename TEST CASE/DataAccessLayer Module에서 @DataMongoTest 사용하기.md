---
tags:
  - MongoDB
---

# DataAccessLayer Module에서 @DataMongoTest 사용하기

헥사고날 아키텍처로 개발하던 중 Common DataAccess Layer 모듈에서 Mongodb를 테스트하는 방법을 정리했습니다.

---

## 1. Setting

### 1.1 프로젝트 구조

```java
TransferSystem
├─common
│  ├─common-dataaccess
└─ └─common-domain
```

---

### 1.2 pom.xml

```xml
<dependencies>
		<dependency>
        <groupId>com.brunosong.transfer.system</groupId>
        <artifactId>common-domain</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-mongodb</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

### 1.3 Entity And Repository

```java
package com.brunosong.transfer.system.dataaccess.meterials.entity;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

import java.util.List;
import java.util.Map;

@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(collation = "learningMaterial")
public class LearningMaterialMongoEntity {

    @Id
    private String id;

    private String title;
    private String description;
    private int learningLevel;

    private List<Map<String,Object>> metadataList;

}
```

```java
package com.brunosong.transfer.system.dataaccess.meterials.repository;

import com.brunosong.transfer.system.dataaccess.meterials.entity.LearningMaterialMongoEntity;
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface LearningMaterialMongoRepository extends MongoRepository<LearningMaterialMongoEntity,String> {
}
```

---

## 2. Test 자동설정 분석

### 2.1 DataMongoTest 상세

Repository에 값이 잘 저장되는지 테스트하겠습니다. JPA와 마찬가지로 MongoDB도 테스트 어노테이션(`@DataMongoTest`)을 지원합니다.

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@BootstrapWith(DataMongoTestContextBootstrapper.class)
@ExtendWith(SpringExtension.class)
@OverrideAutoConfiguration(enabled = false)
@TypeExcludeFilters(DataMongoTypeExcludeFilter.class)
@AutoConfigureCache
@AutoConfigureDataMongo
@ImportAutoConfiguration
public @interface DataMongoTest {}
```

`@AutoConfigureDataMongo`로 Test에서 쓸 MongoDB 설정이 자동으로 이뤄집니다. 이 어노테이션만 붙이면 자동으로 설정되는 것으로 보입니다.

![[DataAccessLayer Module에서 @DataMongoTest 사용하기 01.png]]

---

### 2.2 AutoConfigureDataMongo

SpringBoot의 Test AutoConfiguration 내용을 보면 이렇습니다.

![[DataAccessLayer Module에서 @DataMongoTest 사용하기 02.png]]

`org.springframework.boot.test.autoconfigure.data.mongo.AutoConfigureDataMongo.imports`

```
# AutoConfigureDataMongo auto-configuration imports
org.springframework.boot.autoconfigure.data.mongo.MongoDataAutoConfiguration
org.springframework.boot.autoconfigure.data.mongo.MongoReactiveDataAutoConfiguration
org.springframework.boot.autoconfigure.data.mongo.MongoReactiveRepositoriesAutoConfiguration
org.springframework.boot.autoconfigure.data.mongo.MongoRepositoriesAutoConfiguration
org.springframework.boot.autoconfigure.mongo.MongoAutoConfiguration
org.springframework.boot.autoconfigure.mongo.MongoReactiveAutoConfiguration
org.springframework.boot.autoconfigure.mongo.embedded.EmbeddedMongoAutoConfiguration
org.springframework.boot.autoconfigure.transaction.TransactionAutoConfiguration
```

Test MongoDB 자동설정을 보면 기본 MongoDB 자동설정을 가져옵니다. 그리고 JPA 테스트의 메모리 h2처럼 `embeddedMongo` 자동설정이 있습니다.

---

### 2.3 EmbeddedMongoAutoConfiguration

`EmbeddedMongoAutoConfiguration`을 보겠습니다.

```java
import com.mongodb.MongoClientSettings;
import com.mongodb.reactivestreams.client.MongoClient;
import de.flapdoodle.embed.mongo.MongodExecutable;
import de.flapdoodle.embed.mongo.MongodStarter;
...

@AutoConfiguration(
    before = {MongoAutoConfiguration.class}
)
@EnableConfigurationProperties({MongoProperties.class, EmbeddedMongoProperties.class})
@ConditionalOnClass({MongoClientSettings.class, MongodStarter.class})
@Import({EmbeddedMongoClientDependsOnBeanFactoryPostProcessor.class, EmbeddedReactiveStreamsMongoClientDependsOnBeanFactoryPostProcessor.class})
public class EmbeddedMongoAutoConfiguration {...}
```

자동설정이 동작하는 조건만 보겠습니다.

- `com.mongodb.MongoClientSettings` : starter에 포함되어 존재합니다.
- `de.flapdoodle.embed.mongo.MongodStarter` : starter에 포함되어 있지 않습니다.

결과적으로 embed mongo는 빈을 자동으로 생성하지 않습니다. embed mongo를 쓰려면 pom.xml에 라이브러리를 추가해야 합니다.

```xml
<dependency>
    <groupId>de.flapdoodle.embed</groupId>
    <artifactId>de.flapdoodle.embed.mongo</artifactId>
    <scope>test</scope>
</dependency>
```

여기까지 테스트가 어떻게 구성되어 있는지 봤습니다.

---

## 3. Test 적용

### 3.1 TestConfiguration

```java

@EnableMongoRepositories(basePackages = "com.brunosong.transfer.system.dataaccess")
@SpringBootConfiguration
public class TestDataAccessConfiguration {}
```

`@EnableMongoRepositories`를 적어 Mongo 관련 빈을 스캔하게 합니다. SpringBootConfiguration은 스프링 부트 기본 설정을 로드하는 데 씁니다.

---

### 3.2 외부 MongoDB 사용 TestCase

```java
@ContextConfiguration(classes = TestDataAccessConfiguration.class)
@DataMongoTest
class LearningMaterialMongoRepositoryTest {

    @Autowired
    private MongoTemplate mongoTemplate;

    @Test
    void test() {
        LearningMaterialMongoEntity material = new LearningMaterialMongoEntity();
        mongoTemplate.save(material); // 저장
    }
}
```

테스트를 돌리면 다음 에러가 납니다.

`com.mongodb.MongoSocketOpenException: Exception opening socket`

MongoDB를 찾을 수 없어 나는 에러입니다. 기본 설정을 보겠습니다.

```java
@ConfigurationProperties(
    prefix = "spring.data.mongodb"
)
public class MongoProperties {
    public static final int DEFAULT_PORT = 27017;
    public static final String DEFAULT_URI = "mongodb://localhost/test";
    ...
}
```

기본 설정이 localhost의 27017을 씁니다. 도커로 db를 빠르게 설치하고 접속해 보겠습니다.

1. docker pull mongo:latest
2. docker run -d --name my-mongo -p 27017:27017 mongo

다시 테스트를 돌리면 통과합니다.

![[DataAccessLayer Module에서 @DataMongoTest 사용하기 03.png]]

포트나 설정을 바꾸고 싶다면 `spring.data.mongodb` 프로퍼티를 쓰면 됩니다.

```java
@TestPropertySource(properties = { "spring.data.mongodb.host=mongodb://111.111.111.11/test", 
																	 "spring.data.mongodb.port=9999"})
```

---

### 3.3 Embed mongo 사용 TestCase

embed mongo를 쓰려고 `de.flapdoodle.embed.mongo` 라이브러리를 추가하고 다시 테스트를 돌리면 다음 에러가 납니다.

`Caused by: java.lang.IllegalStateException: Set the spring.mongodb.embedded.version property or define your own MongodConfig bean to use embedded MongoDB`

`Caused by: org.springframework.beans.BeanInstantiationException: Failed to instantiate [de.flapdoodle.embed.mongo.config.MongodConfig]: Factory method 'embeddedMongoConfiguration' threw exception`

`spring.mongodb.embedded.version`을 설정해야 한다는 뜻으로 보입니다. 프로퍼티를 설정합니다.

```java
@TestPropertySource(properties = { "spring.mongodb.embedded.version=3.4.11"})
@ContextConfiguration(classes = TestDataAccessConfiguration.class)
@DataMongoTest
class LearningMaterialMongoRepositoryTest {...}
```

이렇게 하면 정상 동작한다고 문서에 나와 있지만 저는 이런 에러가 납니다.

`Caused by: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target`

확인 필요: 지금 제 컴퓨터에서만 생기는 현상인지 다른 컴퓨터에서 테스트해 보겠습니다.
