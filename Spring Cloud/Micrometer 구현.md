---
tags:
  - 모니터링
---

# Micrometer 구현

## 1. UserService

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh, health, beans, busrefresh, info, metrics, prometheus
```

`info, metrics, prometheus` 추가

`UserController` 수정

```java
@GetMapping("/health_check")
@Timed(value = "users.status" , longTask = true )
public String status() {
    ...
}

@GetMapping("/welcome")
@Timed(value = "users.welcome" , longTask = true )
public String welcome() {
    ...
}
```

`@Timed` 추가

---

## 2. API GATEWAY

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh, health, beans, httptrace, busrefresh, info, metrics, prometheus
```

`info, metrics, prometheus` 추가

---

## 3. OrderService

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

`application.yml` 에 추가

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh, health, beans, httptrace, busrefresh, info, metrics, prometheus
```

![[Micrometer 구현 01.png]]

실제로 호출을 해야 값이 보입니다.

![[Micrometer 구현 02.png]]

![[Micrometer 구현 03.png]]

`@Timed` 에 넣은 `users.status` 는 prometheus 에서 `users_status_` 로 표시됩니다.
