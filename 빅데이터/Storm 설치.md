---
tags:
  - 설치
  - 전처리
---

# Storm 설치

Storm 설치 과정과, 설치 중에 만난 에러 두 가지를 정리했습니다.

공식 다운로드는 [Apache Storm downloads](https://storm.apache.org/downloads.html)에서 받습니다.

---

## 설치

```
# 버전은 선택
wget https://dlcdn.apache.org/storm/apache-storm-2.3.0/apache-storm-2.3.0.tar.gz

# 압축해제
tar -xvzf apache-storm-2.3.0.tar.gz

# 폴더명 변경
mv apache-storm-2.3.0 storm
```

---

## Path 설정

```bash
cd ~
vi .bashrc

export STORM_HOME=/home/brunosong/storm
export PATH=$PATH:$STORM_HOME/bin
```

---

## 설정 파일 수정

```
# 경로는 $STORM_HOME/conf/storm.yaml
vi storm.yaml

storm.local.dir: "/home/brunosong/storm-data"

# 주키퍼 서버 주소
storm.zookeeper.servers:
    - "localhost"

# Nimbus    
nimbus.seeds: ["localhost"]

# 여러개의 포트를 지정할 수 있다.
supervisor.slots.ports:
    - 6700
#    - 6701
#    - 6702
#    - 6703

# Netty를 사용
storm.messaging.transport: "org.apache.storm.messaging.netty.Context"

# 메시징의 버퍼 크기 (5MB)
storm.messaging.netty.buffer_size: 5242880

# 클라이언트가 메시지 전송에 실패했을 때 재시도하는 최대 횟수
storm.messaging.netty.max_retries: 100

# 메시지 전송 재시도 시 최대 대기 시간을 밀리초 단위
storm.messaging.netty.max_wait_ms: 1000

# 메시지 전송 재시도 시 최소 대기 시간을 밀리초 단위
storm.messaging.netty.min_wait_ms: 100

# Netty 서버에서 사용하는 워커 스레드 수
storm.messaging.netty.server_worker_threads: 1

# Netty 클라이언트에서 사용하는 워커 스레드 수
storm.messaging.netty.client_worker_threads: 1

```

---

## 시작 스크립트 작성

```
#!/bin/bash

# Storm 홈 디렉토리 설정 ( $PATH 설정했으면 안해도 무관 )
STORM_HOME="/home/brunosong/storm" 

# Nimbus 서비스 시작
echo "Nimbus 시작 중..."
$STORM_HOME/bin/storm nimbus &
sleep 5

# Supervisor 서비스 시작
echo "Supervisor 시작 중..."
$STORM_HOME/bin/storm supervisor &
sleep 5

# Storm UI 시작
echo "Storm UI 시작 중..."
$STORM_HOME/bin/storm ui &
sleep 5

echo "Apache Storm 서비스가 시작되었습니다."
```

---

## Python 에러

storm을 실행할 때 파이썬 관련 에러가 날 수 있습니다. 환경은 WSL Ubuntu 20.04.6입니다.

```
./storm: line 42: 10 * ‘python’: + ‘python’:: syntax error: operand expected (error token is "‘python’: + ‘python’:")
./storm: line 43: ((: < 26 : syntax error: operand expected (error token is "< 26 ")
/usr/bin/env: ‘python’: No such file or directory
```

우분투에는 기본적으로 파이썬이 설치되어 있습니다. `python3 --version`으로 확인할 수 있습니다.

하지만 storm 스크립트를 보면 `python` 명령어로 파이썬을 실행하려 하기 때문에 문제가 생깁니다.

`sudo ln -s /usr/bin/python3 /usr/bin/python`으로 심볼릭 링크를 걸어 주면 해결됩니다.

---

## Worker 에러

```
Unrecognized VM option 'PrintGCDateStamps'
[0.001s][warning][gc] -Xloggc is deprecated. Will use -Xlog:gc:artifacts/gc.log instead.
Error: Could not create the Java Virtual Machine.
Error: A fatal exception has occurred. Program will exit.
```

Spout에서 Bolt로 넘어가지 않는 현상이 있어 워커 로그를 확인해 보니 이런 에러가 나고 있었습니다.

`Unrecognized VM option 'PrintGCDateStamps'`는 최신 JVM에서 일부 옵션이 바뀌었거나 더 이상 쓰이지 않아 지원되지 않는다는 뜻입니다.

해결 방법은 이렇습니다.

1. PrintGCDateStamps 옵션 변경
    - `PrintGCDateStamps` 옵션은 최신 JVM에서 `Xlog` 옵션으로 대체되었습니다.
    - 대신 `Xlog:gc*:time` 옵션으로 GC 로그에 타임스탬프를 추가할 수 있습니다.
2. 전체 GC 로깅 옵션 업데이트
    - `Xlog:gc` 형식으로 GC 로그 옵션을 설정합니다.

storm.yaml에 이렇게 추가하면 해결됩니다.

```
worker.childopts: "-Xmx1g -Xms1g -Xlog:gc*:file=artifacts/gc.log:time -XX:+UseG1GC"
```

워커는 스레드가 많기 때문에 `-Xmx1g -Xms1g` 옵션을 씁니다.

이렇게 쓸 수도 있습니다.

```
storm nimbus -J-Xmx1g -J-Xms1g -J-Xlog:gc*:file=artifacts/gc.log:time -J-XX:+UseG1GC
storm supervisor -J-Xmx1g -J-Xms1g -J-Xlog:gc*:file=artifacts/gc.log:time -J-XX:+UseG1GC
```
