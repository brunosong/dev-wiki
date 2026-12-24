---
tags:
  - Log-Aggregator
  - 설치
  - 전처리
---

# Flume 설치

Log Aggregator인 Flume 설치 과정을 정리했습니다. 환경은 WSL2의 Ubuntu 20.04.6 LTS입니다.

---

## 설치

```java
# flume 다운로드
wget https://dlcdn.apache.org/flume/1.11.0/apache-flume-1.11.0-bin.tar.gz

# 압축해제
tar -xvzf apache-flume-1.11.0-bin.tar.gz

# 이름변경
mv apache-flume-1.11.0 flume

# 현재위치
pwd 
/home/brunosong/

# properties 파일은 conf 폴더 안에

```

---

## 설정

conf 폴더의 `flume-env.sh.template`을 `flume-env.sh`로 복사합니다. 플럼이 실행될 때 이 스크립트가 실행됩니다. sh 파일이므로 `chmod +x flume-env.sh`로 실행 권한을 줍니다.

또 하나 중요한 부분이 있습니다. `export JAVA_OPTS="-Xms20m"`을 `Xmx100m`으로 바꿔 줘야 힙 메모리 에러가 나지 않습니다. 그리고 실행할 때 conf 폴더 위치를 지정해 주지 않으면 이 스크립트는 실행되지 않습니다.

Spooldir Source와 Logger Sink 샘플입니다. (conf/sample.properties)

```
# 에이전트이름.sources , .channels , sinks
SampleAgent.sources = SampleInfo_SpooldirSource
SampleAgent.channels = SampleInfo_Channel
SampleAgent.sinks = SampleInfo_LoggerSink

# Source 설정
SampleAgent.sources.SampleInfo_SpooldirSource.type = spooldir
SampleAgent.sources.SampleInfo_SpooldirSource.spoolDir = /home/brunsong/sample.log
SampleAgent.sources.SampleInfo_SpooldirSource.deletePolicy = immediate
SampleAgent.sources.SampleInfo_SpooldirSource.batchSize = 1000

# Channel 설정
SampleAgent.channels.SampleInfo_Channel.type = memory
SampleAgent.channels.SampleInfo_Channel.capacity = 100000
SampleAgent.channels.SampleInfo_Channel.trasactionCapacity = 10000

# Sink 설정
SampleAgent.sinks.SampleInfo_LoggerSink.type = logger
```

`/home/brunsong/sample.log` 파일을 읽어 플럼 로그에 출력되게 하는 설정 파일입니다.

---

## 실행

```
/home/brunosong/flume/bin/flume-ng agent -n SampleAgent -c /home/brunosong/flume/conf -f /home/brunosong/flume/conf/sample.properties &
```

알기 쉽게 전체 경로로 적었습니다.

- `-c` 옵션은 컨피그 폴더의 위치입니다.
- conf 폴더에는 log4j.xml이 있는데, 로그 경로가 `.`으로 현재 디렉터리를 가리키기 때문에 Agent를 실행한 폴더에 로그가 생성됩니다.
- `-n` 옵션은 Agent 이름입니다. sample.properties에 설정한 SampleAgent를 넣어 줍니다.

---

## 하둡 호환 버전

Apache Flume 1.11.0의 릴리스 노트를 보면 이 버전은 Hadoop 2.x 시리즈와 호환됩니다.

- Hadoop 2.x : Flume 1.11.0은 Hadoop 2.2.0부터 2.10.x까지 호환됩니다.
- Hadoop 3.x : 일부 테스트에서는 Hadoop 3.x에서도 동작할 수 있지만 공식 호환성은 보장되지 않습니다. 안정적인 운영 환경이라면 2.x를 쓰는 것이 좋습니다.

권장 Hadoop 버전은 다음과 같습니다.

- Hadoop 2.7.x : 안정적이고 널리 쓰이는 버전으로 많은 환경에서 검증되었습니다.
- Hadoop 2.8.x, 2.9.x : 기능과 성능 개선이 들어가 있고 역시 안정적으로 쓸 수 있습니다.
- Hadoop 2.10.x : Hadoop 2.x 시리즈의 최신 버전으로 최신 기능과 버그 수정이 포함되어 있습니다.
