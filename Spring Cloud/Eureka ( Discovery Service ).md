# Eureka (Discovery Service)

## 1. spring cloud Eureka Server

### 1.1 pom.xml

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

### 1.2 eureka 서버로 쓰겠다고 선언

```java
@SpringBootApplication
@EnableEurekaServer
public class DiscoveryServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(DiscoveryServiceApplication.class, args);
    }
}
```

### 1.3 application.yml 설정

```yaml
server:
  port: 8761

spring:
  application:
    name: discovery_service

eureka:
  client:
    # 이넘은 유레카 서버로 사용하는 놈이기에 등록을 하지 않겠다.
    register-with-eureka: false
    fetch-registry: false
```

- `eureka.server.enable-self-preservation`
    - 일시적인 네트워크 장애로 인한 서비스 해제 막기 위한 자기 보호 모드 (디폴트 true, 운영에선 반드시 true 로 설정 필요)
    - 원래는 해당 시간안에 하트비트가 일정 횟수 이상 들어오지 않아야 서비스 해제하는데 false 설정 시 하트비트가 들어오지 않으면 바로 서비스 제거

### 1.4 서버를 띄우고 접속

![[Eureka ( Discovery Service ) 01.png]]

성공적으로 eureka server 가 작동하였습니다.

---

## 2. spring cloud Eureka Client

### 2.1 pom.xml

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

### 2.2 eureka client 를 쓴다고 선언

eureka server 에 등록될 수 있는 상태가 됩니다.

```java
@SpringBootApplication
@EnableDiscoveryClient
public class UserServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }

}
```

### 2.3 application.yml 설정

```yaml
server:
  port: 0

spring:
  application:
    name: user-service

eureka:
  instance:
    instance-id: ${spring.cloud.client.hostname}:${spring.application.instance_id:${random.value}}
  client:
    # 유레카 서버로부터 인스턴스들의 정보를 주기적으로 가져올 것인지를 설정하는 속성. True로 설정하면 갱신된 정보를 받겠다는 설정
    fetch-registry: true
    register-with-eureka: true
    service-url:
      defaultZone: http://localhost:8761/eureka

management:
  endpoints:
    web:
      exposure:
        include: "*"
```

- 서버 포트를 0으로 둔 이유는 포트를 랜덤으로 받기 위해서입니다 (예: 52221)
- `eureka.instance.instance-id` 를 설정하지 않으면 인스턴스를 여러 개 띄워도 eureka server 에 한 개로만 표시됩니다
- 인스턴스마다 ID를 다르게 주어 실제 인스턴스가 몇 개인지 보이게 하려고 설정합니다
- `register-with-eureka: true` : 레지스트리에 자신을 등록할지에 대한 여부 (디폴트 true)
- `fetch-registry: true` : 레지스트리에 있는 정보를 가져올지에 대한 여부 (디폴트 true)

### 2.4 client 를 두 개 띄워놓고 eureka server 에 접속

![[Eureka ( Discovery Service ) 02.png]]

- 인스턴스 두 개가 떠 있는 것을 확인했습니다
