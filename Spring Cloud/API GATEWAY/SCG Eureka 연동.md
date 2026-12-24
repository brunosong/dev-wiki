---
tags:
  - API-GATEWAY
  - Eureka
Type: "설정"
---

# SCG Eureka 연동

스프링 클라우드 게이트웨이와 디스커버리 서비스인 Eureka를 연동해서 여러 대의 마이크로서비스로 라우팅하는 방법을 정리했습니다.

---

## 1. 설정

### 1.1 Eureka Client 라이브러리 설치

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

### 1.2 Eureka Client에 등록

```yaml
spring:
  application:
    name: api-gateway-service
server:
  port: 8000
  
# Eureka 설정
eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka
```

스프링클라우드 게이트웨이에서 Eureka의 정보를 입력하게 되면 기동시 자동으로 Eureka를 찾아서 등록을 하게 됩니다.

### 1.3 Eureka 확인

![[SCG Eureka 연동.png]]

API-GATEWAY-SERVICE 로 등록된 것을 확인할 수 있습니다. 이름은 대문자로 바뀌어 등록됩니다.

---

## 2. Eureka에서 uri 가져오기

SCG에 마이크로서비스 주소를 직접 적지 않고 Eureka에서 정보를 받아 처리하도록 설정을 바꿔 보겠습니다.

```yaml
spring:
  application:
    name: api-gateway-service
  cloud:
    gateway:
      default-filters:
        ...
      routes:
        - id: first-service
          uri: lb://FIRST-SERVICE
          predicates:
            - Path=/first-service/**
        - id: second-service
          uri: lb://SECOND-SERVICE
          predicates:
            - Path=/second-service/**
```

기존에는 `uri: http://localhost:8081` 처럼 주소를 직접 적었습니다. 이걸 `uri: lb://FIRST-SERVICE` 로 바꾸면 게이트웨이의 Eureka Client가 30초 주기로 Eureka Server에서 인스턴스 목록을 받아 로컬 캐시에 저장합니다. 게이트웨이는 그 로컬 캐시를 조회해서 실제 인스턴스로 요청을 라우팅합니다.

---

## 3. 순서

Client → Api Gateway → Eureka → Api Gateway → Micro Service 라고 생각하기 쉽지만, 실제로는 다음 순서입니다.

1. SCG 기동 시 Eureka에 자신을 등록
    - SCG Eureka Client가 Eureka Server에게 인스턴스 정보를 요청
    - 인스턴스 정보를 로컬 캐시에 저장 (갱신 주기 30초)
2. Client 요청이 SCG에 들어오면 로컬 캐시를 조회해 인스턴스 주소를 확인
    - 로컬 캐시가 갱신되기 전까지는 같은 데이터를 쓰므로, 매 요청마다 Eureka 서버에 질의하지 않습니다 (중요)
3. 인스턴스로 요청을 라우팅
    - 이렇게 해서 네트워크 부하를 줄이고 성능을 올립니다

결과적으로 Client → Api Gateway → Micro Service 로 라우팅하므로 기존과 다르지 않습니다.
