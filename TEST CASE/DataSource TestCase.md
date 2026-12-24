---
tags:
  - Controller
---

# DataSource TestCase

MultiDataSource를 어떻게 테스트할지 정리했습니다.

---

## 1. Source

### 1.1 PrimaryDataSourceConfig

```java
@Configuration
public class PrimaryDataSourceConfig {
    @Primary
    @ConfigurationProperties(prefix = "spring.datasource.primary")
    public DataSource dataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

### 1.2. SecondDataSourceConfig

```java
@Configuration
public class SecondDataSourceConfig {
    @Bean(name = "secondDataSource")
    @ConfigurationProperties(prefix = "spring.datasource.second")
    public DataSource secondDataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

### 1.3 application.yml

```yaml
spring:
  datasource:
    primary:
      driver-class-name: oracle.jdbc.driver.OracleDriver
      jdbc-url: jdbc:oracle:thin:@dev.com:15002:TEST
      username: test
      password: 1234
    second:
      driver-class-name: com.mysql.jdbc.Driver
      jdbc-url: jdbc:mysql://test:3306/testDB
      username: test
      password: 1234
```

---

## 2. Test Target

테스트하고 싶은 것은 `@ConfigurationProperties(prefix = "spring.datasource.primary")`가 실제로 잘 동작해서, `@Autowired`했을 때 정상적으로 가져와 쓸 수 있는지입니다.

`@ConfigurationProperties`는 스프링 기능이라 굳이 테스트할 필요가 있나 싶을 수도 있습니다. 하지만 기능 테스트도 할 겸 최대한 가볍게 띄워 테스트해 보겠습니다.

DataSource Test?

보통 DataSource를 테스트할 때는 통합테스트를 해야 합니다. `@SpringBootTest`를 써야 하기 때문입니다. SpringBoot에는 `application.yml`을 읽어 동작하는 부분이 상당히 많습니다.

하지만 `@SpringBootTest`를 그냥 쓰면 모든 클래스를 로드하기 때문에 무겁고, 필요 없는 부분까지 테스트해야 합니다. 그렇다고 `@ExtendWith(SpringExtension.class)`를 쓰면 SpringBoot 기능을 테스트할 수 없습니다. 여러모로 까다롭습니다.

그래서 `@SpringBootTest`를 쓰되 최대한 유닛테스트처럼 써 보겠습니다.

### 2.1 DataSourceConfigTest

```java

@SpringBootTest(classes = {DataSourceAutoConfiguration.class})
class DataSourceConfigTest {

    @Autowired
    DataSource dataSource;

    @Test
    void test() {}
}
```

이렇게 쓰면 어떻게 될까요? 아래와 같은 에러가 납니다.

```java
java.lang.IllegalStateException: Failed to load ApplicationContext
...
Caused by: org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'dataSource' defined in org.springframework.boot.autoconfigure.jdbc.DataSourceConfiguration$Hikari:
```

DataSource를 만들 수 없다는 내용으로 보입니다. 이유는 아래와 같습니다.

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
```

위 부분을 추가하면 `DataSourceAutoConfiguration`이 로드되면서 `DataSource`를 자동으로 만듭니다. 설정에 DataSource 정보가 없기 때문에 오류가 나는 것입니다.

### 2.2 Test Application.yml

```yaml
spring:
  datasource:
    driver-class-name: oracle.jdbc.driver.OracleDriver
    jdbc-url: jdbc:oracle:thin:@dev.com:15002:TEST
    username: test
    password: 1234
```

제대로 동작하는지 보려고 설정을 하나 추가하고 실행해 보겠습니다.

![[DataSource TestCase 01.png]]

테스트가 정상적으로 성공합니다.

이제 `PrimaryDataSourceConfig`를 테스트해 보겠습니다.

```java
@SpringBootTest(classes = {DataSourceAutoConfiguration.class,
													 PrimaryDataSourceConfig.class})
class DataSourceConfigTest {...}

---

@Bean
@ConfigurationProperties(prefix = "spring.datasource.primary")
public DataSource primaryDataSource() {
    return DataSourceBuilder.create().build();
}

```

```yaml
spring:
  datasource:
    driver-class-name: oracle.jdbc.driver.OracleDriver
    jdbc-url: jdbc:oracle:thin:@dev.com:15002:TEST
    username: test
    password: 1234
    primary:
      driver-class-name: oracle.jdbc.driver.OracleDriver
      jdbc-url: jdbc:oracle:thin:@dev.com:15002:TEST
      username: test
      password: 1234
```

```java
...
class DataSourceConfigTest {
		@Autowired
    DataSource dataSource;

    @Autowired
    @Qualifier("primaryDataSource")
    DataSource primaryDataSource;

    @Test
    void test() {
        HikariDataSource connection1 = (HikariDataSource) dataSource;
        HikariDataSource connection2 = (HikariDataSource) primaryDataSource;
        
        Assertions.assertThat(dataSource).isNotNull();
        Assertions.assertThat(primaryDataSource).isNotNull();
        
        Assertions.assertThat(connection1.getUsername()).isEqualTo("test");
        Assertions.assertThat(connection2.getUsername()).isEqualTo("test");
    }
}
```

정상적으로 실행됩니다.

### 2.3 본론 테스트

어떻게 돌아가는지 알았으니 이제 테스트해 보겠습니다.

```yaml
spring:
  datasource:
    primary:
      driver-class-name: oracle.jdbc.driver.OracleDriver
      jdbc-url: jdbc:oracle:thin:@dev.com:15002:TEST
      username: test
      password: 1234
    second:
      driver-class-name: com.mysql.jdbc.Driver
      jdbc-url: jdbc:mysql://test:3306/testDB
      username: test
      password: 1234
```

```java
@Bean
@Primary
@ConfigurationProperties(prefix = "spring.datasource.primary")
public DataSource dataSource() {
    return DataSourceBuilder.create().build();
}
```

```java
@SpringBootTest(classes = {DataSourceAutoConfiguration.class, 
													 PrimaryDataSourceConfig.class })
class DataSourceConfigTest {

    @Autowired
    DataSource dataSource;

    @Test
    void test() {
        HikariDataSource connection1 = (HikariDataSource) dataSource;
        Assertions.assertThat(dataSource).isNotNull();
        Assertions.assertThat(connection1.getUsername()).isEqualTo("test");
    }
}
```

테스트를 돌려 보면 에러가 납니다.

```java
Caused by: org.springframework.beans.factory.support.BeanDefinitionOverrideException: 
Invalid bean definition with name 'dataSource'
```

내용은 이렇습니다. 이미 dataSource가 있는데 왜 다시 만들려고 하느냐는 것입니다. DataSourceAutoConfiguration이 이미 DataSource를 만들어 놓고 있었습니다.

그렇다면 기존에 dataSource라는 Bean이 있으면 bean을 만들지 않겠다는 설정이 어딘가에 있다는 뜻입니다. 그건 나중에 찾아보기로 하고, 해결 방법은 다음과 같습니다.

```java
@SpringBootTest(classes = {PrimaryDataSourceConfig.class, 
													 DataSourceAutoConfiguration.class})
```

순서를 바꾸면 dataSource를 만들어 bean으로 가지고 있기 때문에, DataSourceAutoConfiguration이 dataSource 빈을 새로 만들지 않습니다.

![[DataSource TestCase 02.png]]

이제 테스트가 정상적으로 진행됩니다.

> [!tip]
> DataSourceAutoConfiguration.class를 제거하면 정상 동작하지 않습니다. dataSource Bean만 생성하지 않을 뿐, 다른 많은 부분의 자동설정을 관리하기 때문입니다.

이렇게 `DataSourceAutoConfiguration`과 스프링 부트의 최소 설정만 가져와 테스트했습니다.
