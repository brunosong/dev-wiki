# Discovery-Service 도커

## 1. 도커 파일 생성

```dockerfile
FROM openjdk:17-ea-jdk-slim

VOLUME /tmp

COPY target/discovery_service-1.0.jar discovery_service.jar

ENTRYPOINT ["java" , "-jar" , "discovery_service.jar" ]
```

```xml
<version>1.0</version>
```

pom.xml 에서 프로젝트 버전을 수정합니다.

---

## 2. Config-service 사용

```yaml
spring:
  application:
    name: discovery_service
  cloud:
    config:
      uri: http://127.0.0.1:8888
      name: ecommerce
```

---

## 3. 도커 빌드 & 런

```bash
docker build -t airtrack1234/discovery-service:1.0 .

docker run -d -p 8761:8761 --name discovery-service --network ecommerce-network \
  -e "spring.cloud.config.uri=http://config-service:8888" \
  airtrack1234/discovery-service:1.0
```
