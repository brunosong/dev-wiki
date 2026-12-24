# Config-Service 도커

컨피그 서비스는 RabbitMQ와 한 쌍으로 움직입니다. RabbitMQ를 통해 `busrefresh` 를 처리하기 때문입니다. 컨피그 서비스를 실행하기 전에 RabbitMQ를 먼저 띄워야 합니다.

---

## 1. 키 파일 위치 변경

`bootstrap.yml`

```yaml
encrypt:
  #key: abcdefghijklmnopqrstuvwxyz1234567    #키값으로 쓰기 위한것
  key-store:
    location: file:///C:\DEV\keystore\apiEncryptionKey.jks    #private 키를 사용
    password: 123456
    alias: apiEncryptionKey
```

`apiEncryptionKey.jks` 이 파일을 가져와서 프로젝트 루트에 포함합니다.

컨테이너로 실행하기 때문에 `bootstrap.yml` 에서 참조하는

`location: file:///C:\DEV\keystore\apiEncryptionKey.jks` 부분을 컨테이너 내부 주소로 바꿔 줘야 합니다.

```yaml
encrypt:
  key-store:
    location: file:./apiEncryptionKey.jks
    password: 123456
    alias: apiEncryptionKey
```

---

## 2. 도커 파일 생성

```dockerfile
FROM openjdk:17-ea-jdk-slim

VOLUME /tmp

COPY apiEncryptionKey.jks apiEncryptionKey.jks
COPY target/config-service-1.0.jar config-service.jar

ENTRYPOINT ["java" , "-jar" , "config-service.jar" ]
```

![[Config-Service 도커 01.png]]

---

## 3. RabbitMQ 연결 설정 변경

`rabbitmq` 의 IP를 찾아가는 방법은 여러 가지입니다.

- 호스트 PC(172.18.0.1)로 가서 `-p 5672:5672` 로 열려 있는 포트에 접속합니다
- 도커 네트워크 안에서 호출을 하려면 현재 `rabbitmq`에 할당된 아이피인 `172.18.0.2` 를 사용해도 가능합니다. 하지만 컨테이너 IP는 항상 바뀌는 것이기 때문에 이런 설정은 하지 않아야 합니다.
- 도커 네트워크 안에서는 DNS로 찾아가는 방법도 있습니다. (실제 적용)

`rabbitmq` 를 바라보는 주소를 바꿔줘야 합니다

```yaml
rabbitmq:
  host: 127.0.0.1
```

`127.0.0.1` 로 두면 자기 자신 컨테이너 안에서 포트를 찾습니다.

```yaml
rabbitmq:
  host: 172.18.0.1
```

도커 네트워크의 게이트웨이(호스트 PC)로 두면 호스트 PC의 포트를 찾습니다.

```yaml
rabbitmq:
  host: rabbitmq
```

컨테이너를 실행할 때 이름을 `rabbitmq` 로 지정했기 때문에 DNS로 찾아갈 수 있습니다.

---

## 4. GIT REMOTE 레포지토리로 변경

```yaml
    config:
      server:
        git:
          uri: https://github.com/brunosong/spring-cloud-config_yml
```

깃 리모트 레포지토리에서 설정 파일을 가져오도록 바꿉니다.

---

## 5. 도커 파일 기동

```bash
docker run -d -p 8888:8888 --network ecommerce-network \
  -e "spring.rabbitmq.host=rabbitmq" \
  -e "spring.profiles.active=default" \
  --name config-service airtrack1234/config-service:1.0
```

도커 컨테이너를 기동할 때 `-e "spring.rabbitmq.host=rabbitmq"` 로 값을 넘겨 줄 수 있습니다.

![[Config-Service 도커 02.png]]

정상적으로 기동됐습니다.
