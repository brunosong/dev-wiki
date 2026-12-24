---
tags:
  - Spring-Cloud-Bus
---

# MicroService Bus 적용

## 1. Config Service

`pom.xml 추가`

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bus-amqp</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
</dependency>
```

`application.yml` 추가

```yaml
spring:
  application:
    name: config-service
  rabbitmq:
    host: 127.0.0.1
    port: 5672 #이게 amqp 프로토콜 포트
    username: guest
    password: guest
  profiles: ... 생략

management:
  endpoints:
    web:
      exposure:
        include: health, busrefresh
```

---

## 2. User-Service

`pom.xml 추가`

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bus-amqp</artifactId>
</dependency>
```

`application.yml`

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh, health, beans, busrefresh
```

`busrefresh` 추가

`bootstrap.yml : name 변경`

```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
      name: config-service    #config-service의 application.yml 파일을 불러온다.
```

![[MicroService Bus 적용 01.png]]

컨피그 서비스에서 자기 application 이름을 지정하면 그 이름의 application.yml 파일을 읽어옵니다.

---

## 3. API-GATEWAY

`pom.xml 추가`

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bus-amqp</artifactId>
</dependency>
```

`bootstrap.yml : name 변경`

```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
      name: config-service
```

`application.yml`

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh, health, beans, busrefresh
```

`busrefresh` 추가

---

## 4. 테스트

user-service와 api gateway 를 기동합니다.

![[MicroService Bus 적용 02.png]]

잘 나옵니다.

이제 저장소에 있는 컨피그 파일을 수정합니다.

![[MicroService Bus 적용 03.png]]

`secret 변경`

refresh 를 해주고 컨피그 서비스를 확인합니다.

![[MicroService Bus 적용 04.png]]

`"token.secret": "user_token_native_application_changed_#1"` 로 변경되었습니다.

이제 스프링 버스 기능을 써 보겠습니다. 앞에서 얘기했듯이 어느 곳에서든 한 번만 해주면 전체가 바뀌어야 합니다.

User-service에서 변경을 요청 해보겠습니다.

![[MicroService Bus 적용 05.png]]

user-service health-check를 해보겠습니다.

![[MicroService Bus 적용 06.png]]

값이 성공적으로 잘 변경되었습니다. 그러면 이제 api gateway도 변경이 되었는지 확인해 보겠습니다.

![[MicroService Bus 적용 07.png]]

잘 변경되었습니다. 신기합니다

이번에는 처음부터 #2로 바꾸고 API GATEWAY에서 busrefresh를 해봤습니다. 그림은 생략하고 결과만 적으면, 잘 변경됩니다.
