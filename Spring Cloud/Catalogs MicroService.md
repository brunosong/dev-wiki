# Catalogs MicroService

| 기능 | 마이크로서비스 | URI | HTTP METHOD |
| --- | --- | --- | --- |
| 상품 목록 조회 | Catalogs Microservice | /catalogs-service/catalogs | GET |
| 사용자 별 상품 주문 | Orders Microservice | /catalogs-service/{user_id}/orders | POST |
| 사용자 별 주문 내역 조회 | Orders Microservice | /catalogs-service/{user_id}/orders | GET |

---

## application.yml

```yaml
server:
  port: 0

spring:
  application:
    name: catalog-service
  h2:
    console:
      enabled: true
      settings:
        web-allow-others: true
      path: /h2-console
  datasource:
    driver-class-name: org.h2.Driver
    url: jdbc:h2:mem:testdb
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
    generate-ddl: true
    defer-datasource-initialization: true

eureka:
  instance:
    instance-id: ${spring.cloud.client.hostname}:${spring.application.instance_id:${random.value}}
  client:
    fetch-registry: true
    register-with-eureka: true
    service-url:
      defaultZone: http://localhost:8761/eureka

```

---

## pom.xml

```xml
<properties>
        <java.version>11</java.version>
        <spring-cloud.version>2021.0.8</spring-cloud.version>
</properties>
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.modelmapper</groupId>
        <artifactId>modelmapper</artifactId>
        <version>3.1.1</version>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

## /resources/data.sql

```sql
insert into catalog( product_id, product_name , stock , unit_price )
values ('CATALOG-001','Berlin',100, 1500);
insert into catalog( product_id, product_name , stock , unit_price )
values ('CATALOG-002','Tokyo',100, 900);
insert into catalog( product_id, product_name , stock , unit_price )
values ('CATALOG-003','Stockholm',100, 1200);
```

이 상태에서 서버를 기동하면 테이블이 없다고 나옵니다. JPA가 테이블을 만들기 전에 data.sql 이 먼저 실행되기 때문입니다.

스프링부트 2.5 부터는 data.sql 을 실행하려면 두 가지 방법 중 하나를 써야 한다고 합니다.

1. application.yml 에 `spring.jpa.defer-datasource-initialization` 을 true로 합니다.
2. schema.sql 을 추가해서 hibernate 가 스키마를 만드는 과정보다 먼저 실행되게 하고, 그 스키마에 data.sql 을 채우는 방법

그래서 일단 1번 방법을 사용해 보기로 했습니다.

![[Catalogs MicroService 01.png]]

톰캣을 구동할 때 에러도 뜨지 않고 잘 반영됩니다.

---

## /jpa/Catalog.java

```java
@Entity
@Table(name = "catalog" )
public class Catalog {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 120, unique = true)
    private String productId;

    @Column(nullable = false)
    private String productName;

    @Column(nullable = false)
    private Integer stock;

    @Column(nullable = false)
    private Integer unitPrice;

    @Column(nullable = false, updatable = false, insertable = false)
    @ColumnDefault(value = "CURRENT_TIMESTAMP")
    private Date createdAt;

}
```

---

## /dto/CatalogDto.java

```java
@Data
public class CatalogDto {

    private String productId;
    private Integer qty;
    private Integer unitPrice;
    private Integer totalPrice;

    private String orderId;
    private String userId;

}
```

---

## /vo/ResponseCatalog.java

```java
@Data
@JsonInclude(JsonInclude.Include.NON_NULL)
public class ResponseCatalog {

    private String productId;
    private String productName;
    private Integer unitPrice;
    private Integer stock;
    private Date createdAt;

}
```

---

## /controller/CatalogController.java

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/catalog-service")
public class CatalogController {

    private final Environment env;
    private final CatalogService catalogService;

    @GetMapping("/health_check")
    public String status() {
        return String.format("It's work PORT : %s" , env.getProperty("local.server.port"));
    }

    @GetMapping("/catalogs")
    public ResponseEntity<List<ResponseCatalog>> getCatalogs() {
        Iterable<Catalog> catalogList = catalogService.getAllCatalogs();

        List<ResponseCatalog> result = new ArrayList<>();

        ModelMapper mapper = new ModelMapper();
        mapper.getConfiguration().setMatchingStrategy(MatchingStrategies.STRICT);

        catalogList.forEach( catalog -> {
            result.add(mapper.map(catalog,ResponseCatalog.class));
        });

        return ResponseEntity.status(HttpStatus.OK).body(result);
    }

}
```

---

## api gateway 등록

```yaml
routes:
  ... 생략
  - id: catalog-service
    uri: lb://CATALOG-SERVICE
    predicates:
      - Path=/catalog-service/**
```

---

## 결과

![[Catalogs MicroService 02.png]]

![[Catalogs MicroService 03.png]]

![[Catalogs MicroService 04.png]]
