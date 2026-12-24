---
tags:
  - JDBC
  - JPA
library: "Spring-Jdbc"
선택: "Yes"
---

# 다중 데이터 소스 MyBatis 프로젝트에 JPA 추가하기

## 목적

Datasource를 여러 개 쓰는 Mybatis 프로젝트에 jpa를 적용해 봤습니다.

### 1. Mybatis Example

1.1 application.yaml

```yaml
spring:
  datasource:
    mariaA:
      driver-class-name: com.mysql.jdbc.Driver
      url: jdbc:mysql://testmariadb:3306/a?characterEncoding=UTF-8
      username: master
      password: 1234
    mariaB:
      driver-class-name: com.mysql.jdbc.Driver
      url: jdbc:mysql://testmariadb:3307/a?characterEncoding=UTF-8
      username: master
      password: 1234
    oracleA:
      driver-class-name: oracle.jdbc.driver.OracleDriver
      url: jdbc:oracle:test.com:15001
      username: master
      password: 1234
    oracleB:
      driver-class-name: oracle.jdbc.driver.OracleDriver
      url: jdbc:oracle:test.com:15002
      username: master
      password: 1234
```

한 프로젝트에서 오라클 개발 DB와 운영 DB에 동시에 접근해서 DBCP를 총 4개 가지고 있습니다.

1.2 Mariadb Mybatis Setting

```java
@Configuration
public class ConfigMaria {

   @Bean
   public DataSource dataSourceMariaA() throws IllegalArgumentException {

      HikariDataSource dataSource = new HikariDataSource();
      dataSource.setDriverClassName(
					env.getProperty("spring.datasource.mariaA.driver-class-name"));
      dataSource.setJdbcUrl(env.getProperty("spring.datasource.mariaA.url"));
      dataSource.setUsername(env.getProperty("spring.datasource.mariaA.username"));
      dataSource.setPassword(env.getProperty("spring.datasource.mariaA.password"));
      dataSource.setMaximumPoolSize(20);

      return dataSource;
  }

  @Bean
	public SqlSessionFactoryBean sqlSessionFactoryMariaA() throws Exception {
		  SqlSessionFactoryBean sqlSessionFactory = new SqlSessionFactoryBean();
		  sqlSessionFactory.setDataSource(dataSourceMariaA());
			
			PathMatchingResourcePatternResolver resolver 
									= new PathMatchingResourcePatternResolver();
			Resource[] resources = 
			resolver.getResources("classpath:/mybatis/**/*-mapper.xml");
			
			sqlSessionFactory.setConfigLocation(
						resolver.getResource("classpath:/mybatis-config-maria.xml"));
			sqlSessionFactory.setMapperLocations(resources);

			return sqlSessionFactory;
	}
   

	 @Bean
   public DataSource dataSourceMariaB() throws IllegalArgumentException {
				...
   }

   @Bean
	 public SqlSessionFactoryBean sqlSessionFactoryMariaB() throws Exception {
				...
        sqlSessionFactory.setDataSource(dataSourceMariaB());
        ...
   }

}

```

1.3 OracleDB Mybatis Setting

```java
@Configuration
public class ConfigOracle {

   @Bean
   public DataSource dataSourceOracleA() throws IllegalArgumentException {

      HikariDataSource dataSource = new HikariDataSource();
      ...
      return dataSource;
   }

   @Bean
	 public SqlSessionFactoryBean sqlSessionFactoryOracleA() throws Exception {
			  ...
        sqlSessionFactory.setDataSource(dataSourceOracleA());
        ...
   }

	 @Bean
   public DataSource dataSourceOracleB() throws IllegalArgumentException {
				...
   }

   @Bean
	 public SqlSessionFactoryBean sqlSessionFactoryOracleB() throws Exception {
        ...
        sqlSessionFactory.setDataSource(sqlSessionFactoryOracleB());
        ...
   }
 
}
```

1.4 각 DAO 클래스 생성

```java
@Repository
public class ADao {

	private final SqlSessionTemplate sqlSessionFactoryMariaA;
	
	public MetaBulkCommonDao(@Qualifier("sqlSessionFactoryMariaA") SqlSessionTemplate sqlSessionFactoryMariaA) {
	    this.sqlSessionFactoryMariaA = sqlSessionFactoryMariaA;
	}

	public int insertMembers(List<MemberVo> members ) {
      return sqlSessionFactoryMariaA.insert("insert", members);
  }
  ...
}
```

Dao별로 쓸 `SqlSessionTemplate`을 주입해 씁니다.

---

## 2. JPA 구성

2.1 라이브러리 추가

```xml
<dependency>
	 <groupId>org.springframework.boot</groupId>
	 <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

2.2  jpa 설정

```yaml
spring:
  jpa:
    open-in-view: false
    properties:
      hibernate:
        default_batch_fetch_size: 100
        format_sql: true
    show-sql: true
```

2.3 Entity 생성

```java
package com.bruno.song.domain.jpa.mysqlA;

@Getter
@NoArgsConstructor
@Entity
@Table(name = "member")
public class MemberEntity {
	
		@Id
    private Long master_seq;
    private String item_name;

}
```

2.4 Repository 생성

```java
package com.bruno.song.dao.jpa.mysqlA;

@Repository
public interface MemberJpaRepository extends JpaRepository<MemberEntity, Long> {
}
```

이 상태로 실행하면 동작하지 않습니다. 데이터소스가 하나뿐이라면 `MemberJpaRepository`가 자동으로 엔티티매니저를 주입받아 정상 동작하지만, 지금은 데이터 소스가 4개라 엔티티매니저가 무엇을 주입받아야 할지 알 수 없기 때문입니다.

해결 방법으로는 `@Primary`를 쓰는 방법이 있습니다.

```java
@Configuration
public class DataSourceConfig {

    @Primary
    @Bean(name = "primaryDataSource")
    @ConfigurationProperties(prefix = "spring.datasource.primary")
    public DataSource primaryDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean(name = "secondaryDataSource")
    @ConfigurationProperties(prefix = "spring.datasource.secondary")
    public DataSource secondaryDataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

다른 방법으로는 `@EnableJpaRepositories`를 쓰는 방법이 있습니다.

- 스프링 프레임워크에서 JPA를 활성화하려고 쓰는 어노테이션입니다.
- 스프링 부트에서는 자동으로 설정되기 때문에 보통 따로 설정할 필요가 없습니다.
- JpaRepository 인터페이스를 자동으로 읽어 들입니다.
- 기본적으로 Application을 기준으로 스캔합니다.

---

## 3. JPA @EnableJpaRepositories 셋팅

`@EnableJpaRepositories`를 쓰려면 mysqlA repository와 mysqlB repository의 패키지가 분리되어야 합니다.

3.1 mysqlA Configuration

```java
@EnableJpaRepositories(
    basePackages = "com.bruno.song.dao.jpa.mysqlA",
    entityManagerFactoryRef = "mybatisAEntityManager",
    transactionManagerRef = "mybatisAJpaTransactionManager"
)
@Configuration
public class JpaConfigMariaA {

    DataSource dataSourceMariaA;

    public JpaConfigMaria(@Qualifier("dataSourceMariaA") DataSource dataSourceMariaA) {
        this.dataSourceMariaA = dataSourceMariaA;
    }

    @Bean
    public LocalContainerEntityManagerFactoryBean mybatisAEntityManager() {
        LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
        em.setDataSource(dataSourceMariaWjcms);
        em.setPackagesToScan(new String[]{"com.bruno.song.domain.jpa.mysqlA"});
        em.setJpaVendorAdapter(new HibernateJpaVendorAdapter());
        return em;
    }

    @Bean
    public PlatformTransactionManager mybatisAJpaTransactionManager() {
        JpaTransactionManager transactionManager = new JpaTransactionManager();
        transactionManager.setEntityManagerFactory(mybatisAEntityManager().getObject());
        return transactionManager;
    }

}
```

- basePackages : JpaRepository를 스캔할 경로를 입력합니다.
- entityManagerFactoryRef : 어떤 엔티티 매니저를 쓸지 정합니다.
- transactionManagerRef : 어떤 트랜잭션 매니저를 쓸지 정합니다.
- em.setPackagesToScan : @Entity를 스캔할 위치를 정합니다.

데이터베이스 기준으로 Entity와 JpaRepository를 어떤 것으로 쓸지 지정해 줘야 합니다.

3.2 mysqlB Configuration

```java
@EnableJpaRepositories(
    basePackages = "com.bruno.song.dao.jpa.mysqlB",
    entityManagerFactoryRef = "mybatisBEntityManager",
    transactionManagerRef = "mybatisBJpaTransactionManager"
)
@Configuration
public class JpaConfigMariaB {

    DataSource dataSourceMariaB;

    public JpaConfigMaria(@Qualifier("dataSourceMariaB") DataSource dataSourceMariaB) {
        this.dataSourceMariaB = dataSourceMariaB;
    }

    @Bean
    public LocalContainerEntityManagerFactoryBean mybatisBEntityManager() {
				...
        em.setPackagesToScan(new String[]{"com.bruno.song.domain.jpa.mysqlA"});
        return em;
    }

    @Bean
    public PlatformTransactionManager mybatisBJpaTransactionManager() {
        JpaTransactionManager transactionManager = new JpaTransactionManager();
        transactionManager.setEntityManagerFactory(mybatisBEntityManager().getObject());
        return transactionManager;
    }

}
```

이런 식으로 `JpaConfigOracleA`, `JpaConfigOracleB`를 만들면 오라클 DB에도 JPA를 적용할 수 있습니다.

3.3 Test

```java
@ActiveProfiles("local")
@SpringBootTest
class MemberJpaRepositoryTest {

    @Autowired
    MemberJpaRepository repository;

    @Test
    void memberPaging() {
        PageRequest pageable = PageRequest.of(0, 10);
        Page<GoodsMetaEntity> result = repository.findAll(pageable);

        List<GoodsMetaEntity> content = result.getContent();

        assertThat(content.size()).isEqualTo(10);

    }

}
```

정상적으로 동작하는 것을 확인했습니다.
