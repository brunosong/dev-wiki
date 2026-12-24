# API GATEWAY 도커

## 1. 도커 파일 생성

```dockerfile
FROM openjdk:17-ea-jdk-slim

VOLUME /tmp

COPY target/api_gateway-1.0.jar ApiGateway.jar

ENTRYPOINT ["java" , "-jar" , "ApiGateway.jar" ]
```

```xml
<version>1.0</version>
```

버전 정보를 바꿉니다.

---

## 2. Config-service 변경

```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
      name: ecommerce
```

컨피그 서비스를 찾는 uri는 컨테이너 기동 시 넘겨 주도록 합니다.

---

## 3. 유레카 설정 변경

```yaml
eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka
```

컨피그 서비스와 마찬가지로 url은 컨테이너 기동 시 넘겨 주도록 합니다.

---

## 4. RabbitMQ 설정 변경

```yaml
rabbitmq:
  host: 127.0.0.1
  port: 5672
  username: guest
  password: guest
```

컨피그 서비스와 마찬가지로 host는 컨테이너 기동 시 넘겨 주도록 합니다.

---

## 5. 컨테이너 빌드 & 런

```bash
docker build -t airtrack1234/api-gateway:1.0 .

docker run -d -p 8000:8000 \
  -e "spring.cloud.config.uri=http://config-service:8888" \
  -e "spring.rabbitmq.host=rabbitmq" \
  -e "eureka.client.service-url.defaultZone=http://discovery-service:8761/eureka" \
  --name api-gateway --network ecommerce-network airtrack1234/api-gateway:1.0
```
