---
상위:
  - "[[Configuration Service (Spring Cloud Config)]]"
하위:
  - "[[Repository]]"
---

# Project Setting

## 프로젝트 생성

Config Server 프로젝트를 만들고 아래처럼 설정합니다.

```xml
<properties>
    <java.version>11</java.version>
    <spring-cloud.version>2021.0.8</spring-cloud.version>
</properties>
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-config-server</artifactId>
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

```java
@SpringBootApplication
@EnableConfigServer  // 등록해준다.
public class ConfigServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServiceApplication.class, args);
    }
}
```

```yaml
server:
  port: 8888

spring:
  application:
    name: config-service
  cloud:
    config:
      server:
        git:
          uri: file://C:\Temp\CONFIG_SERVER_GIT  #파일 프로토콜을 이용해서 로컬 깃리포지토리를 활용한다.
```

기동을 해 보겠습니다.

![[Project Setting.png]]

`http://localhost:8888/ecommerce/default` 를 호출하면 ecommerce.yml 파일을 잘 읽어 들입니다.
