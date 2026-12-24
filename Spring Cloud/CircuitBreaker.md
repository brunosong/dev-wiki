# CircuitBreaker

Microservice 통신 시 연쇄 오류

Userservice 의 조회기능을 사용하려고 하는데 Orderservice에서 장애가 발생하여 Userservice까지 장애가 발생하는 사태가 일어납니다.

이걸 어떻게 해결해야 할까요?

Userservice에서 사용하는 FeignClient에서 장애가 발생했을 때 임시로 지정을 해놓은(대신할 수 있는, 정상적으로 보여줄수 있는) Fallback method를 실행시켜 사용자는 문제가 없었던것 처럼 정상적인 화면을 보게 해야 합니다.

그리고 문제가 있었던 Orderservice가 복구되었다면 자동으로 정상로직으로 수행하도록 해줘야 합니다.

이러한 것들을 해결해 줄 수 있는 것이 CircuitBreaker 입니다.

요약

- 장애가 발생하는 서비스에 반복적인 호출이 되지 못하게 차단
- 특정 서비스가 정상적으로 동작하지 않을 경우 다른 기능으로 대체 수행 → 장애 회피
- https://martinfowler.com/bliki/CircuitBreaker.html

![[CircuitBreaker 01.png]]

서킷브레이커가 닫혔다는 얘기는 정상적인 상태를 얘기하고 서킷브레이커가 열렸다는 얘기는 장애가 발생했다는 얘기입니다.

---

## 1. 정상 처리 시

Service Consumer → Circuit Breaker(Closed) → Microservice → Circuit Breaker(Closed) → Service Consumer

---

## 2. 비정상 처리 시 (Microservice 로 가지 않음)

Service Consumer → Circuit Breaker(Open) → Service Consumer

![[CircuitBreaker 02.png]]

---

## 3. 실습

Orderservice를 종료 시킨상태에서 사용자 조회를 합니다.

![[CircuitBreaker 03.png]]

![[CircuitBreaker 04.png]]

![[CircuitBreaker 05.png]]

Orderservice 를 읽어올 수 없어서 장애가 발생했습니다.

이제 CircuitBreaker 를 적용해보겠습니다.

---

## 4. UserService 에 적용

`pom.xml`

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

`UserServiceImpl` 추가

```java
...
private final CircuitBreakerFactory circuitBreakerFactory;
...

@Override
public UserDto getUserByUserId(String userId) {
    ...
    //주석처리를 한다.
    //List<ResponseOrder> orderList = orderServiceClient.getOrders(userId);

    /* 새로 생성 */
    CircuitBreaker circuitbreaker = circuitBreakerFactory.create("circuitbreaker");
    List<ResponseOrder> orderList = circuitbreaker.run(() -> orderServiceClient.getOrders(userId),
                                                        throwable -> new ArrayList<>());

    userDto.setOrders(orderList);

    return userDto;
}

...
```

다시 시도를 해보면 로그에는 에러를 출력해주고 있지만

![[CircuitBreaker 06.png]]

설정한 대로 나오는 것을 확인할 수 있습니다.

![[CircuitBreaker 07.png]]

---

## 5. 컨피그 파일 생성

```java
@Configuration
public class Resilience4jConfiguration {

    @Bean
    public Customizer<Resilience4JCircuitBreakerFactory> globalCustomConfiguration() {

        CircuitBreakerConfig circuitBreakerConfig = CircuitBreakerConfig.custom()
                .failureRateThreshold(4)
                .waitDurationInOpenState(Duration.ofMillis(1000))
                .slidingWindowType(CircuitBreakerConfig.SlidingWindowType.COUNT_BASED)
                .slidingWindowSize(2)
                .build();

        TimeLimiterConfig timeLimiterConfig = TimeLimiterConfig.custom()
                .timeoutDuration(Duration.ofSeconds(4))
                .build();

        return factory -> factory.configureDefault(id -> new Resilience4JConfigBuilder(id)
                .timeLimiterConfig(timeLimiterConfig)
                .circuitBreakerConfig(circuitBreakerConfig)
                .build()
        );

    }

}
```

컨피그 파일을 생성한 후 다시 재기동을 합니다.

그리고 Orderservice를 기동시킨 후 조회해 보면 정상적으로 나옵니다.

![[CircuitBreaker 08.png]]

이 상태에서 다시 Orderservice를 종료 시키고 다시 조회를 시도해 보겠습니다.

![[CircuitBreaker 09.png]]

정상적으로 CircuitBreaker가 동작을 한 것을 확인 할 수 있습니다.
