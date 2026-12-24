---
tags:
  - JPA
---

# RoutingDataSourceTest

## 1. RoutingDataSource

RDBMS 리플리케이션 환경에서 마스터와 슬레이브 DataSource를 만들고, Select를 슬레이브에서 하도록 해 디비 부하를 줄일 때 쓰는 방법입니다.

구현은 `AbstractRoutingDataSource`를 상속받아  `determineCurrentLookupKey` 를 오버라이드하여 구성을 합니다. 실제 서비스에 구성을 한다면 다음과 같습니다.

### 1.1 RoutingDataSource 작성

```java
public class RoutingDataSource extends AbstractRoutingDataSource {

    private static final ThreadLocal<DataSourceType> CONTEXT = new ThreadLocal<>();

    public static void setDataSourceType(DataSourceType dataSourceType) {
        CONTEXT.set(dataSourceType);
    }

    public static void clearDataSourceType() {
        CONTEXT.remove();
    }

    @Override
    protected Object determineCurrentLookupKey() {
        return CONTEXT.get();
    }

}
```

### 1.2 DataSourcType 작성

```java
public enum DataSourceType {
    RDMS_REAL,RDMS_DEV
}
```

### 1.3 DataSource Setting

```java
@EnableJpaRepositories(
        basePackages = "com.brunosong.cms.infrastructure", 
        entityManagerFactoryRef = "...EntityManager",
        transactionManagerRef = "...JpaTransactionManager"
)
@Configuration
public class BrunoSongJpaConfig {

    @Bean(name = "dynamicDataSource")
    public DataSource dynamicDataSource(@Qualifier("dataSourceRdmsReal") DataSource dataSourceRdmsReal,
                                        @Qualifier("dataSourceRdmsDev") DataSource dataSourceRdmsDev) {

        RoutingDataSource routingDataSource = new RoutingDataSource();

        Map<Object, Object> dataSourceMap = new HashMap<>();
        dataSourceMap.put(DataSourceType.RDMS_REAL, dataSourceRdmsReal);
        dataSourceMap.put(DataSourceType.RDMS_DEV, dataSourceRdmsDev);

        routingDataSource.setTargetDataSources(dataSourceMap);
        routingDataSource.setDefaultTargetDataSource(dataSourceRdmsDev);

        return routingDataSource;
    }
    
}
```

---

## 2. 테스트

위와 같은 상황이라면 어떻게 테스트해야 할까요? `@SpringBootTest`로 통합테스트를 하면 쉽게 테스트할 수 있습니다.

```java
@SpringBootTest
@ActiveProfiles("local")
class RoutingDataSourceTest {

    @Autowired @Qualifier("dynamicDataSource")
    DataSource dynamicDataSource;
    
    ...
}
```

DataSource가 여러 개이므로 `@Qualifier("dynamicDataSource")`를 지정해야 합니다. 그리고 JPA와 프로퍼티 등 전반적인 스프링 프레임워크 기능이 동작해야 테스트할 수 있습니다.

### 2.1 Test Target

지금은 테스트 타깃을 DataSource로 잡았습니다. 이게 맞는 선택일까요? DataSource를 테스트해야 하는 이유가 있을까요? 저도 의문이지만, DataSource가 제대로 동작하는지 테스트를 작성해 보겠습니다.

데이터소스가 잘 동작하는지 확인하려면 `HikariDataSource dataSource = new HikariDataSource();`를 만들어 테스트할 수도 있습니다.

```java
@Bean(name = "userDataSource")
@ConfigurationProperties(prefix = "spring.datasource.user")
public DataSource dataSource() {
    return DataSourceBuilder.create().build();
}
```

위처럼 DataSource가 있다면 @ConfigurationProperties가 잘 동작해서 정확한 정보를 가진 DataSource 객체가 만들어졌는지 테스트할 수 있습니다. 이때는 스프링 기능이 잘 동작하는지가 테스트 타깃이 됩니다.

하지만 제가 테스트해야 하는 것은 `RoutingDataSource`가 정상 동작하는지입니다. `DataSource`는 연결이 잘 되었는지, 설정이 잘 되었는지 정도만 확인하면 됩니다. 반면 `RoutingDataSource`는 특정 요청을 했을 때 제대로 된 DataSource를 꺼내 오는지 테스트해야 합니다.

### 2.2 TestCase

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = RoutingDataSourceTest.DataSourceConfig.class)
class RoutingDataSourceTest {

    @Autowired
    DataSource dataSource;

    @Test
    public void DBPC가_REAL_DATABASE를_바라본다() throws Exception {
        RoutingDataSource.setDataSourceType(DataSourceType.BCMS_REAL);
        try (Connection connection = dataSource.getConnection()) {
            Assertions.assertThat("REAL").isEqualTo(connection.getCatalog().toUpperCase());
        }
    }

    @Test
    public void DBPC가_DEV_DATABASE를_바라본다() throws Exception {
        RoutingDataSource.setDataSourceType(DataSourceType.BCMS_DEV);
        try (Connection connection = dataSource.getConnection()) {
            Assertions.assertThat("DEV").isEqualTo(connection.getCatalog().toUpperCase());
        }
    }

    @TestConfiguration
    public static class DataSourceConfig {

        @Bean
        public DataSource dataSource() {
            Map<Object, Object> dataSourceMap = new HashMap<>();
            dataSourceMap.put(DataSourceType.BCMS_REAL, realDataSource());
            dataSourceMap.put(DataSourceType.BCMS_DEV, devDataSource());

            RoutingDataSource routingDataSource = new RoutingDataSource();
            routingDataSource.setTargetDataSources(dataSourceMap);
            routingDataSource.setDefaultTargetDataSource(devDataSource());

            return routingDataSource;
        }

        @Bean
        public DataSource realDataSource() {
            return DataSourceBuilder.create()
                    .url("jdbc:h2:mem:real")
                    .username("sa")
                    .password("")
                    .driverClassName("org.h2.Driver")
                    .build();
        }

        @Bean
        public DataSource devDataSource() {
            return DataSourceBuilder.create()
                    .url("jdbc:h2:mem:dev")
                    .username("sa")
                    .password("")
                    .driverClassName("org.h2.Driver")
                    .build();
        }

    }

}
```

위와 같이 MockDataSource를 새로 만들어 테스트해도 크게 무리가 없어 보입니다.

### 2.3 TestCase 2

MockDataSource를 만들지 않고 기존 설정으로 단위테스트처럼 쓰고 싶다면 어떻게 해야 할까요? `BrunoSongJpaConfig`는 JPA를 설정하는 클래스인데 그 안에 DataSource가 함께 있습니다. 그래서 `BrunoSongJpaConfig`를 import해 테스트하면 JPA 관련 정보를 전부 띄워야 합니다. 정작 테스트하고 싶은 것은 `dynamicDataSource`뿐입니다. 그래서 `dynamicDataSource`를 분리합니다.

```java
@Configuration
public class RdmsDataSource {

    @Bean(name = "dynamicDataSource")
    public DataSource dynamicDataSource(@Qualifier("dataSourceRdmsReal") DataSource dataSourceRdmsReal,
                                        @Qualifier("dataSourceRdmsDev") DataSource dataSourceRdmsDev) {

        RoutingDataSource routingDataSource = new RoutingDataSource();
				...
        return routingDataSource;
    }
    
    @Bean(name = "dataSourceRdmsReal")
    ...
    
    @Bean(name = "dataSourceRdmsDev")
    ...
}
```

`BrunoSongJpaConfig` 클래스는 이름 그대로 JPA 관련 설정인데 그 안에 DataSource가 들어가 있었습니다. 크게 문제가 되지 않을 수도 있습니다. 하지만 좋은 구조는 테스트가 쉬운 구조일 가능성이 높습니다. 분리하면 테스트가 쉬워집니다.

`dataSourceRdmsReal`, `dataSourceRdmsDev`, `dynamicDataSource`는 `RdmsDataSource`라는 클래스 한 곳에서 관리합니다.

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = {RdmsDataSource.class})
@TestPropertySource(
        locations = {"classpath:application-db.properties"}
)
class RoutingDataSourceTest {

    @Autowired @Qualifier("dynamicDataSource")
    DataSource dynamicDataSource;

    @Test
    public void DBPC가_REAL_DATABASE를_바라본다() throws Exception {
        RoutingDataSource.setDataSourceType(DataSourceType.BCMS_REAL);
        try (Connection connection = dynamicDataSource.getConnection()) {
            Assertions.assertThat("REAL").isEqualTo(connection.getCatalog().toUpperCase());
        }
    }

    @Test
    public void DBPC가_DEV_DATABASE를_바라본다() throws Exception {
        RoutingDataSource.setDataSourceType(DataSourceType.BCMS_DEV);
        try (Connection connection = dynamicDataSource.getConnection()) {
            Assertions.assertThat("DEV").isEqualTo(connection.getCatalog().toUpperCase());
        }
    }

}
```

![[RoutingDataSourceTest.png]]

성공적으로 처리할 수 있게 되었습니다.
