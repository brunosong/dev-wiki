---
tags:
  - API-GATEWAY
Type: "Example"
---

# SpringCloud Gateway 설정

## Spring Cloud Gateway(SCG)란

**API Gateway**란?  **Reverse Proxy** 처럼 클라이언트 요청의 **앞단**에 위치합니다. 클라이언트의 모든 요청을 받아서 특정한 마이크로 서비스로 이동해주는 역할을 합니다.

SCG도 API 게이트웨이 중 하나입니다. 다시 말해 Spring Reactive 환경에 구현된 API Gateway입니다.

넷플릭스 zuul 과의 차이는 이제 스프링클라우드에서는 zuul을 지원하지 않으며 zuul은 동기 방식으로 요청을 처리 하고 scg 는 비동기 (netty) 를 사용하여 처리를 합니다.

|  | scg | zuul |
| --- | --- | --- |
| 역할 | API Gateway | API Gateway |
| Async | 비동기 | 동기 |
| Server | Netty | Tomcat |
| 지원 | Spring boot 2.4 ~ (하위 버전 지원 여부는 확인 필요) | Spring boot 2.4 이하 (2.4 미지원) |

![[SpringCloud Gateway 설정 01.png]]

---

## 1. SCG 설정

### 1.1 pom.xml 설정

![[SpringCloud Gateway 설정 02.png]]

### 1.2 Gateway 흐름도

> [!tip]
> ![[SpringCloud Gateway 설정 03.png]]
>
> 맵핑을 담당하는 영역 :  Gateway Handler Mapping
>
> 조건을 분기하는 영역 :  Predicate
>
> - 요청을 처리하기 전 **HTTP 요청이 정의된 조건에 부합하는지 검사**
>
> 사전 필터 : Pre Filter
>
> 사후 필터 : Post Filter
>
> 작업방법 : 자바 코드, Property

### 1.3 Property 설정 방법

```yaml
spring:
  application:
    name: api-gateway-service
  cloud:
    gateway:
      routes:
        - id: first-service
          uri: http://localhost:8081
          predicates:
            - Path=/first-service/**
          filters:
            - AddRequestHeader=first-request, first-requests-header2
            - AddResponseHeader=first-response, first-response-header2
        - id: second-service
          uri: http://localhost:8082
          predicates:
            - Path=/second-service/**
          filters:
            - AddRequestHeader=second-request, second-requests-header2
            - AddResponseHeader=second-response, second-response-header2
```

### 1.4 JavaConfig 설정 방법

```java
import org.springframework.cloud.gateway.route.RouteLocator;
import org.springframework.cloud.gateway.route.builder.RouteLocatorBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class FilterConfig {

    @Bean
    public RouteLocator gatewayRoutes(RouteLocatorBuilder builder) {
        return builder.routes()
                .route( r -> r.path("/first-service/**")
		                .filters( f -> f.addRequestHeader("first-request", "first-request-header")
		                                .addResponseHeader("first-response", "first-response-header") )
		                .uri("http://localhost:8081/"))
                .route( r -> r.path("/second-service/**")
		                .filters( f -> f.addRequestHeader("second-request", "second-request-header")
		                                .addResponseHeader("second-response", "second-response-header") )
                    .uri("http://localhost:8082/")
                ).build();
    }
}
```

`path` : path 설정을 합니다.

`filters` : 필터 설정을 합니다.

	`addRequestHeader` :  사용자에게서 받은 리퀘스트에 헤더를 추가합니다.

	`addResponseHeader` : 실제로 받는 사용자에게 전달해줄 헤더를 추가합니다.

`uri` : 특정 uri에 연결

### 1.5 Header 확인

![[SpringCloud Gateway 설정 04.png]]

http://localhost:8081(**second-service**) 컨틀롤러에서 헤더 값 확인

![[SpringCloud Gateway 설정 05.png]]

Gateway에서 입력한 `f.addRequestHeader("second-request", "second-request-header")` **request** 헤더 정보가 정상적으로 출력

![[SpringCloud Gateway 설정 06.png]]

Gateway에서 입력한 `f.addResponseHeader("second-response", "second-response-header")` **response** 헤더 정보가 클라이언트에게 전달되었습니다.

---

## 2. Custom Filter 적용

특징 : 필터를 커스텀하여 원하는 기능을 적용할 수 있습니다.

### 2.1 CustomFilter 생성

```java
package config.CustomFilter

import lombok.extern.slf4j.Slf4j;
import org.springframework.cloud.gateway.filter.GatewayFilter;
import org.springframework.cloud.gateway.filter.factory.AbstractGatewayFilterFactory;
import org.springframework.http.server.reactive.ServerHttpRequest;
import org.springframework.http.server.reactive.ServerHttpResponse;
import org.springframework.stereotype.Component;
import reactor.core.publisher.Mono;

@Component
@Slf4j
public class CustomFilter extends AbstractGatewayFilterFactory<CustomFilter.Config> {

    public CustomFilter() { super(Config.class); }

    @Override
    public GatewayFilter apply(Config config) {

        return (exchange, chain) -> {

            ServerHttpRequest request = exchange.getRequest();
            ServerHttpResponse response = exchange.getResponse();

            log.info("Custom PRE filter : request id -> {}" , request.getId());

            // POST 필터
            return chain.filter(exchange).then(
                  Mono.fromRunnable( () -> {
                      log.info("Custom POST filter : response code -> {}" , response.getStatusCode());
                  })
            );
        };
    }
    public static class Config {
        //컨피그레이션 정보를 입력한다.
    }
}
```

### 2.2 CustomFilter 적용

```yaml
spring:
  application:
    name: api-gateway-service
  cloud:
    gateway:
      routes:
        - id: first-service
          uri: http://localhost:8081
          predicates:
            - Path=/first-service/**
          filters:
            - CustomFilter
        - id: second-service
          uri: http://localhost:8082
          predicates:
            - Path=/second-service/**
          filters:
            - CustomFilter
```

### 2.3 CustomFilter 적용 확인

![[SpringCloud Gateway 설정 07.png]]

---

## 3. GlobalFilter (공통필터)

특징 : 호출되는 과정상 공통필터는 **모든 필터 중에 가장 먼저 시작하고 가장 마지막에 종료**가 됩니다.

### 3.1 GlobalFilter 생성

```java
import lombok.Data;
import lombok.extern.slf4j.Slf4j;
import org.springframework.cloud.gateway.filter.GatewayFilter;
import org.springframework.cloud.gateway.filter.factory.AbstractGatewayFilterFactory;
import org.springframework.http.server.reactive.ServerHttpRequest;
import org.springframework.http.server.reactive.ServerHttpResponse;
import org.springframework.stereotype.Component;
import reactor.core.publisher.Mono;

@Component
@Slf4j
public class GlobalFilter extends AbstractGatewayFilterFactory<GlobalFilter.Config> {

    /*
        공통으로 사용할 수 있는 필터 (만드는 법은 기본 필터랑 똑같음)
    */

    public GlobalFilter() { super(Config.class); }

    @Override
    public GatewayFilter apply(Config config) {

        // Pre 필터
        return (exchange, chain) -> {

            ServerHttpRequest request = exchange.getRequest();
            ServerHttpResponse response = exchange.getResponse();

            log.info("Global PRE filter : baseMessage : {}" , config.getBaseMessage() );

            if(config.isPreLogger()) {
                log.info("Global filter Start : request id -> {}" , request.getId() );
            }

            // POST 필터
            return chain.filter(exchange).then(
                    Mono.fromRunnable( () -> {
                        if(config.isPostLogger()) {
                            log.info("Global filter Exit : response code -> {}" , response.getStatusCode());
                        }
                    })
            );
        };
    }

    /* 필요한 컨피그를 설정 한다면 여기에 하면 된다.*/
    @Data
    public static class Config {
        private String baseMessage;
        private boolean preLogger;
        private boolean postLogger;
    }

}
```

Pre, Post (전후) 라는 의미로 리퀘스트가 들어와서 서비스를 실행하기전이 Pre 서비스를 실행하고 나서 사용자에게 리스폰스하기전이 Post 입니다.

### 3.2 GlobalFilter 적용

```yaml
spring:
  application:
    name: api-gateway-service
  cloud:
    gateway:
      default-filters:
        - name: GlobalFilter
          args:
            baseMessage: GlobalFilter BaseMessage
            preLogger: true
            postLogger: true
      routes:
        - id: first-service
          uri: http://localhost:8081
          predicates:
            - Path=/first-service/**
          filters:
            - CustomFilter
        - id: second-service
          uri: http://localhost:8082
          predicates:
            - Path=/second-service/**
          filters:
            - CustomFilter
```

### 3.3 GlobalFilter 적용 확인

![[SpringCloud Gateway 설정 08.png]]

**Global Pre → Custom Pre → Custom Post → Global Post** 순으로 필터가 작동합니다.

---

## 4. Logging Filter

필터의 순서를 알아보기 위해 로깅을 남기는 필터를 생성해 보겠습니다.

### 4.1 LoggingFilter 생성

```java
@Component
@Slf4j
public class LoggingFilter extends AbstractGatewayFilterFactory<LoggingFilter.Config> {

    public LoggingFilter() { super(Config.class); }

    @Override
    public GatewayFilter apply(Config config) {

        GatewayFilter filter = null;

        filter = new OrderedGatewayFilter(new GatewayFilter() {
            @Override
            public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {

                ServerHttpRequest request = exchange.getRequest();
                ServerHttpResponse response = exchange.getResponse();

                log.info("Logging filter : baseMessage : {}" , config.getBaseMessage() );

	              if(config.isPreLogger()) {
	                  log.info("Logging PRE filter : request id -> {}" , request.getId() );
	              }
	
	              Mono<Void> then = chain.filter(exchange)
								                      .then(
							                              Mono.fromRunnable(() -> {
							                                  if (config.isPostLogger()) {
							                                      log.info("Logging filter end : response code -> {}", response.getStatusCode());
							                                  }
							                              })
								                      );
	
	              return then;

            }
        }, Ordered.HIGHEST_PRECEDENCE );

        return filter;

    }

    /* */
    @Data
    public static class Config {
        private String baseMessage;
        private boolean preLogger;
        private boolean postLogger;
    }

}
```

`OrderedGatewayFilter`를 사용하여 `Ordered.HIGHEST_PRECEDENCE` 필터의 순서를 가장 높게 설정하였습니다.

### 4.2 LoggingFilter 적용

```yaml
spring:
  application:
    name: api-gateway-service
  cloud:
    gateway:
      default-filters:
        - name: GlobalFilter
          args:
            baseMessage: GlobalFilter BaseMessage
            preLogger: true
            postLogger: true
      routes:
         ...
          filters:
            - name: CustomFilter
            - name: LoggingFilter
              args:
                baseMessage: Hi, there
                preLogger: true
                postLogger: true
```

### 4.3 원하는 실행 순서

> [!note]
> Gateway Client → Gateway Handler → Global Filter → Custom Filter → Logging Filter → Proxied Service

글러벌 필터가 언제나 가장 먼저 시작을 한다고 하였기에 글로펄 필터가 먼저 시작되길 기대해봅니다.

### 4.4 결과

![[SpringCloud Gateway 설정 09.png]]

예상하셨듯 `Ordered.HIGHEST_PRECEDENCE` 옵션으로 인해 LoggingFilter가 가장 먼저 실행이 되었습니다. 그럼 `Ordered.LOWEST_PRECEDENCE` 로 바꿔보면 어떻게 될까?

![[SpringCloud Gateway 설정 10.png]]

이제는 가장 나중에 로깅 필터가 작동을 하게 됩니다.

---

## 5. Eureka 연동

### 5.1 Eureka Client 라이브러리 설치

![[SpringCloud Gateway 설정 11.png]]

여기서 헷갈리지 말아야 하는게 starter 가 없는놈이 존재합니다.

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-netflix-eureka-client</artifactId>
</dependency>
```

이건 쓰면 안 됩니다. 꼭 starter 가 붙은 것으로 씁니다.

---

### 5.2 Eureka Client에 등록

![[SpringCloud Gateway 설정 12.png]]

Eureka Server 에 Gateway를 등록해줍니다.

```yaml
spring:
  application:
    name: api-gateway-service
```

![[SCG Eureka 연동.png]]

API-GATEWAY-SERVICE 로 등록이 되어있는것을 확인 할 수 있습니다. (대문자로 변경되어서 등록되어 집니다.)

---

### 5.3 Eureka 로 포워딩 설정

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

기존에는 직접적인 uri를  (`uri: http://localhost:8081`) 호출하였지만 `uri: lb://FIRST-SERVICE` 로 바꾸게 되면 Eureka 로 가서 실제 uri 를 가져온 후에 실제 uri 로 포워딩 시켜줍니다.

Eureka 한테 가서 마이크로 서비스가 어디있는지 물어보고 위치를 검색한 다음에 포워딩 하게 됩니다.

---

### 5.4 순서

Client → Api Gateway → Eureka → Api Gateway → Micro Service

Api Gateway 에서 특정 마이크로 서비스가 어느 위치에 있는지를 확인 하는 작업을 한 단계 더 거치게 되는것입니다.
