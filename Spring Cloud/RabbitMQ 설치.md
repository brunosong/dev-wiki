---
tags:
  - Spring-Cloud-Bus
---

# RabbitMQ 설치

윈도우에서는 설치가 까다롭다고 합니다. 로컬에 도커가 있어서 도커로 바로 띄웠습니다.

[https://www.rabbitmq.com/download.html](https://www.rabbitmq.com/download.html)

```java
# latest RabbitMQ 3.12
docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.12-management
```

리눅스는 brew 로 바로 설치가 되는것 같습니다.

문제는 윈도우입니다. 윈도우에서 `RabbitMQ` 를 설치하려면 Erlang 이 먼저 깔려 있어야 하는 것 같습니다. 이럴 때 도커가 정말 편합니다.

Erlang 은 별도로 미리 설치를 해야 합니다.

[https://www.erlang.org/downloads](https://www.erlang.org/downloads)

![[RabbitMQ 설치 01.png]]

Erlang 이 설치된 경로로 환경변수를 잡아줘야 합니다 (`$ERLANG_HOME` 같은 것).

RabbitMQ 인스톨러를 다운받아서 설치합니다.

![[RabbitMQ 설치 02.png]]

설치가 끝나면 서비스에 RabbitMQ 가 자동으로 생깁니다. 그리고 똑같이 환경변수를 잡아줍니다.

저는 도커로 실행했습니다.

이제 localhost:15672 로 접속하면 화면이 나옵니다.

![[RabbitMQ 설치 03.png]]

`초기 아이디 / 비번  : guest / guest`

![[RabbitMQ 설치 04.png]]

잘 접속 되었습니다.

설치 완료입니다.
