---
tags:
  - 모니터링
---

# MicroService 분산 추적

## 1. Zipkin

[https://zipkin.io/](https://zipkin.io/)

- Twitter에서 쓰는 분산 환경 Timing 데이터 수집, 추적 시스템입니다 (오픈소스)
- Google Dapper에서 발전했고, 분산 환경에서 시스템 병목을 찾습니다
- Collector, Query Service, Database, WebUI로 구성됩니다
- Span
    - 하나의 요청에 사용되는 작업의 단위
    - 64 bit unique ID
- Trace
    - 트리 구조로 이뤄진 Span 셋
    - 하나의 요청에는 같은 Trace ID를 발급

---

---

## 2. Spring Cloud Sleuth (슬루스)

- 스프링 부트 애플리케이션을 Zipkin과 연동
- 요청 값에 따른 Trace ID, Span ID 부여
- Trace와 Span ids를 로그에 추가 가능
    - servlet filter
    - rest template
    - scheduled actions
    - message channels
    - feign client

로그 파일이 가진 데이터 같은 것을 zipkin 서버로 전달합니다.

누적된 데이터를 Zipkin이 보여줍니다.

![[MicroService 분산 추적 01.png]]

---

## 3. Zipkin 설치

[https://zipkin.io/pages/quickstart.html](https://zipkin.io/pages/quickstart.html) 을 참고했습니다.

```bash
docker run -d -p 9411:9411 openzipkin/zipkin
```

---

## 4. Userservice

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-zipkin</artifactId>
    <version>2.2.8.RELEASE</version>
</dependency>
```

`application.yml`

```yaml
spring:
  zipkin:
    base-url: http://localhost:9411
    enabled: true
  sleuth:
    sampler:
      probability: 1.0
```

---

## 5. OrderService

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-zipkin</artifactId>
    <version>2.2.8.RELEASE</version>
</dependency>
```

```yaml
spring:
  zipkin:
    base-url: http://localhost:9411
    enabled: true
  sleuth:
    sampler:
      probability: 1.0
```

`OrderController`

```java
@PostMapping("/{userId}/orders")
public ResponseEntity<ResponseOrder> createOrder(@RequestBody RequestOrder order ,
                                                 @PathVariable String userId) {

    log.info("Before retrieve orders data");   //추가

    ...

    log.info("After retrieve orders data");     //추가
    return ResponseEntity.status(HttpStatus.CREATED).body(responseOrder);
}
```

```java
@GetMapping("/{userId}/orders")
public ResponseEntity<List<ResponseOrder>> getOrders(@PathVariable String userId) {
    log.info("Before retrieve orders data");

    ...

    log.info("Add retrieve orders data");

    return ResponseEntity.status(HttpStatus.OK).body(result);
}
```

![[MicroService 분산 추적 02.png]]

![[MicroService 분산 추적 03.png]]

OrderService와 UserService의 TraceID가 같습니다.

![[MicroService 분산 추적 04.png]]

트레이싱 정보

![[MicroService 분산 추적 05.png]]

서비스 이름으로도 검색이 가능합니다.

![[MicroService 분산 추적 06.png]]

이런 화면도 볼 수 있습니다.

이제 일부러 OrderService에서 장애를 내보겠습니다.

```java
@GetMapping("/{userId}/orders")
public ResponseEntity<List<ResponseOrder>> getOrders(@PathVariable String userId) throws Exception{
    log.info("Before retrieve orders data");
    Iterable<OrderEntity> orders = orderService.getOrdersByUserId(userId);

    List<ResponseOrder> result = new ArrayList<>();

    orders.forEach( order -> {
        result.add(new ModelMapper().map(order,ResponseOrder.class));
    });

    try {
        Thread.sleep(1000);
        throw new Exception("장애 발생");
    } catch (InterruptedException e) {
        log.warn(e.getMessage());
    }

    log.info("Add retrieve orders data");

    return ResponseEntity.status(HttpStatus.OK).body(result);
}
```

주문을 다시 해 보겠습니다. 이제 에러가 납니다.

![[MicroService 분산 추적 07.png]]

에러가 표시 됐습니다.
