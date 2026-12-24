---
tags:
  - docker
---

# Kafka-Connect 컨테이너 기동시 Connector 추가 Shell Script 실행

도커 컴포즈에서 `confluentinc/cp-kafka-connect:7.1.2` 이미지로 connector를 등록하는 shell 파일을 실행해 보겠습니다.

단순하게 생각하면 `command`에 `curl`을 넣으면 될 것 같지만, 그 방법으로는 컨테이너가 정상적으로 기동되지 않습니다.

---

## 작동하지 않는 케이스

여러 옵션은 빼고 보겠습니다.

```yaml
version: '3'
  services:
    kafka-connect:
      image: confluentinc/cp-kafka-connect:7.1.2
      hostname: kafka-connect
      ports:
        - "8083:8083"
      command: ["curl","https://google.com"]
```

실행해 보면 컨테이너가 바로 종료됩니다. 로그를 보겠습니다.

docker logs kafka-connect

```yaml
2024-05-15 18:01:58 <HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">
2024-05-15 18:01:58 <TITLE>301 Moved</TITLE></HEAD><BODY>
2024-05-15 18:01:58 <H1>301 Moved</H1>
2024-05-15 18:01:58 The document has moved
2024-05-15 18:01:58 <A HREF="https://www.google.com/">here</A>.
2024-05-15 18:01:58 </BODY></HTML>
2024-05-15 18:01:57   % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
2024-05-15 18:01:57                                  Dload  Upload   Total   Spent    Left  Speed
100   220  100   220    0     0    960      0 --:--:-- --:--:-- --:--:--   960
```

로그가 이게 전부입니다. curl만 실행하고 기동이 멈췄습니다. 이유가 뭘까요?

컨테이너의 CMD를 보겠습니다. (`docker inspect kafka-connect`)

```yaml
"Cmd": [
      "curl",
      "https://google.com"
    ],
```

도커의 Cmd와 Entrypoint 차이 때문입니다. Cmd는 이미지를 인스턴스화할 때 추가로 작성하면 기존 것이 사라지고 새로운 Cmd만 실행됩니다.

---

## command를 삭제하고 기동

```yaml
version: '3'
  services:
    kafka-connect:
      image: confluentinc/cp-kafka-connect:7.1.2
      hostname: kafka-connect
      ports:
        - "8083:8083"
```

```yaml
2024-05-15 18:08:40 ===> User
2024-05-15 18:08:40 uid=1000(appuser) gid=1000(appuser) groups=1000(appuser)
2024-05-15 18:08:40 ===> Configuring ...
2024-05-15 18:08:46 ===> Running preflight checks ... 
2024-05-15 18:08:46 ===> Check if Kafka is healthy ...
.....
```

로그가 엄청나게 많이 출력되었습니다. 컨테이너 cmd를 다시 보겠습니다.

```yaml
"Cmd": [
      "/etc/confluent/docker/run"
    ],
```

기본으로 실행하는 쉘이 있습니다. 그래서 Cmd를 추가로 넣으면 기동 시 실행되어야 하는 스크립트들이 실행되지 않아 구동되지 않았던 것입니다.

`/etc/confluent/docker/run`의 내용은 이렇습니다.

```yaml
#!/usr/bin/env bash

. /etc/confluent/docker/bash-config

. /etc/confluent/docker/mesos-setup.sh
. /etc/confluent/docker/apply-mesos-overrides

echo "===> User"
id

echo "===> Configuring ..."
/etc/confluent/docker/configure

echo "===> Running preflight checks ... "
/etc/confluent/docker/ensure

echo "===> Launching ... "
exec /etc/confluent/docker/launch
```

`/etc/confluent/docker/launch`에서 카프카 커넥트를 기동합니다. `exec connect-distributed /etc/"${COMPONENT}"/"${COMPONENT}".properties` 부분입니다.

---

## 방법 1. run 스크립트에 쉘 추가

`/etc/confluent/docker/`에 직접 작성한 쉘 스크립트를 넣어서 실행시키면 될 것 같습니다.

- 마운트하기 위해 `docker cp`로 `/etc/confluent/docker/`의 파일들을 호스트 PC로 가져옵니다.
- `echo "===> BrunoSong"` 내용을 담은 test.sh를 만듭니다.

```bash
...
echo "===> Configuring ..."
/etc/confluent/docker/configure

echo "===> BRUNOSONG TEST ... "
/etc/confluent/docker/test.sh

echo "===> Launching ... "
exec /etc/confluent/docker/launch
```

```bash
...
2024-05-15 18:26:29 ===> BRUNOSONG TEST ... 
2024-05-15 18:26:29 ===> BrunoSong : elastic connector register
2024-05-15 18:26:29 ===> Launching kafka-connect ...
...
```

`test.sh`가 정상적으로 실행되었습니다.

```bash
...
echo "===> Launching ... "
exec /etc/confluent/docker/launch

echo "===> BRUNOSONG TEST ... "
/etc/confluent/docker/test.sh
```

하지만 `/etc/confluent/docker/test.sh`가 `exec /etc/confluent/docker/launch` 뒤에 오면 `test.sh`는 실행되지 않습니다.

---

## 방법 2. 커넥터 등록

컨테이너 기동 시 커넥터를 등록하는 방법을 보겠습니다. `curl`로 등록하려고 합니다.

```bash
curl -X POST http://kafka-connect:8083/connectors -H "Content-type:application/json" -d @/usr/share/connector_configs/elasticsearch/ad-elasticsink.json
```

`/etc/confluent/docker/launch`가 실행된 뒤에 커넥터 등록 쉘을 실행해야 합니다. 카프카 커넥트를 기동시키는 명령어는 `launch`에 있습니다.

- `exec connect-distributed /etc/"${COMPONENT}"/"${COMPONENT}".properties`

`exec` 명령 이후에 등록된 쉘은 실행되지 않으니, 모든 exec를 제거하고 실행하면 작동할까요?

```bash
...
echo "===> Launching ... "
exec /etc/confluent/docker/launch

echo "===> BRUNOSONG TEST ... "
/etc/confluent/docker/test.sh

================= # /etc/confluent/docker/launch ====================
connect-distributed /etc/"${COMPONENT}"/"${COMPONENT}".properties
```

모든 exec를 제거했으니 될 것 같지만 `echo "===> BRUNOSONG TEST ... "` 부분은 실행되지 않습니다. 프로세스를 보겠습니다.

```bash
sh-4.4$ ps -ef 
UID        PID  PPID  C STIME TTY          TIME CMD
appuser      1     0  0 10:05 ?        00:00:00 bash /etc/confluent/docker/run
appuser     73     1  0 10:05 ?        00:00:00 bash /etc/confluent/docker/launch
appuser     77    73  5 10:05 ?        00:00:44 java -Xms256M -Xmx2G -server -XX:+UseG1GC -XX:MaxGCPauseMill
```

run에서 launch로, 다시 java를 실행시키고 있습니다. 여기서 `kill -9 77`을 하면 컨테이너가 종료됩니다.

기존 exec를 제거하지 않고 실행하면, run 프로세스가 exec 때문에 launch 쉘로 옮겨 가고 마지막으로 connect-distributed 프로세스로 옮겨 갑니다. 그래서 exec 뒤에 붙은 명령어는 실행되지 않습니다.

```bash
sh-4.4$ ps -ef 
UID        PID  PPID  C STIME TTY          TIME CMD
appuser      1     0 99 10:24 ?        00:00:39 java -Xms256M -Xmx2G -server -XX:+UseG1GC -XX:MaxGCPauseMill
```

---

## 커넥터 등록 스크립트를 백그라운드로 실행

이건 어디까지나 편법입니다. 제대로 된 방법은 다시 정리하겠습니다.

```bash
...
echo "===> Configuring ..."
/etc/confluent/docker/configure

echo "===> BRUNOSONG TEST ... "
/etc/confluent/docker/test.sh &

echo "===> Launching ... "
exec /etc/confluent/docker/launch
```

`/etc/confluent/docker/test.sh &`로 백그라운드에서 쉘을 실행합니다.

test.sh

```bash
sleep 1m
curl -X POST http://kafka-connect:8083/connectors -H "Content-type:application/json" -d @/usr/share/connector_configs/elasticsearch/ad-elasticsink.json
```

이렇게 해두면 1분이면 커넥트가 충분히 올라오기 때문에 커넥터 등록 API를 날릴 수 있습니다.
