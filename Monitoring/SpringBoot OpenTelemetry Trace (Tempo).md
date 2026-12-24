---
tags:
  - OpenTelemetry
---

# SpringBoot OpenTelemetry Trace (Tempo)

SpringBoot에서 오픈텔레메트리로 Tempo까지 Trace 정보를 보내는 과정을 정리했습니다.

Trace 도구로는 Zipkin, Jaeger, Tempo 등이 있습니다. 오픈텔레메트리가 Zipkin exporter를 바로 제공하기 때문에 그쪽이 가장 접근하기 쉽습니다. 하지만 저는 그라파나를 쓰고 있어서 Tempo로 Trace를 하는 방법을 정리했습니다.

---

## 1. Tempo 설치

```yaml
services:
  tempo:
    image: grafana/tempo:latest
    container_name: tempo
    ports:
      - "3200:3200"
      - "14017:14017"
      - "14018:14018"
    command: -config.file=/etc/tempo/tempo.yml
    volumes:
      - ./tempo.yml:/etc/tempo/tempo.yml  # 로컬의 tempo.yml을 컨테이너 내에 마운트
      - ./tempo-data:/tmp/tempo/traces  # 로컬의 데이터를 저장할 디렉터리
```

Tempo도 기본적으로 grpc와 http 포트를 지원합니다. 그런데 도커 컴포즈에서 오픈텔레메트리 컬렉터가 이미 4317, 4318 포트를 쓰고 있습니다.

그래서 원래대로라면 14017:4317, 14018:4318을 써야 하는데 아래와 같은 오류가 납니다.

```
 2024-09-26 15:31:31 2024-09-26T06:31:31.228Z    warn    zapgrpc/zapgrpc.go:195  [core] [Channel #1 SubChannel #2] grpc: addrConn.createTransport failed to connect to {Addr: "tempo:14017", ServerName: "tempo:14017", }. Err: connection error: desc = "transport: Error while dialing: dial tcp 192.168.48.5:14017: connect: connection refused"        {"grpc_log": true}
```

그래서 위와 같이 Tempo의 포트를 바꿔 줘야 합니다.

---

## 2. Tempo.yml

tempo의 설정 파일을 만들어야 합니다.

```yaml
storage:
  trace:
    backend: local
    local:
      path: /tmp/tempo/traces

distributor:
  receivers:
    otlp:
      protocols:
        http:
        grpc:

server:
  grpc_listen_port: 14017 # OpenTelemetry gRPC 통신 포트
  http_listen_port: 14018 # OpenTelemetry HTTP 통신 포트
```

storage는 데이터를 어디에 저장할지 정하는 설정입니다. 포트는 `server.grpc_listen_port`, `server.http_listen_port`를 수정하면 됩니다. 그러면 위 에러는 나지 않습니다.

---

## 3. Collector 설정

```yaml
exporters:
  otlp:
    endpoint: http://tempo:14017
    tls:
      insecure: true
      
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: []
      exporters: [logging,otlp]
```

컬렉터의 기본 설정입니다. `tls.insecure` 옵션을 주지 않으면 오류가 나서 실행되지 않습니다.

---

## 4. Test

이제 서버를 호출하고 컬렉터 로그를 보겠습니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 01.png]]

로그에 TraceID가 정상적으로 생성된 것을 확인할 수 있습니다. 하지만 이런 에러가 납니다.

```json
{"kind": "exporter", "data_type": "traces", "name": "logging"}
2024-09-26 15:39:34 2024-09-26T06:39:34.066Z    error   exporterhelper/retry_sender.go:135      Exporting failed. The error is not retryable. Dropping data.    {"kind": "exporter", "data_type": "traces", "name": "otlp", "error": "Permanent error: rpc error: code = Unimplemented desc = unknown service opentelemetry.proto.collector.trace.v1.TraceService", "dropped_items": 1}
```

https://docs.newrelic.com/kr/docs/opentelemetry/best-practices/opentelemetry-otlp-troubleshooting/ 에서 찾아봐도 `opentelemetry.proto.collector.trace.v1.TraceService` 에러는 나오지 않습니다.

이 문제로 상당한 시간을 썼습니다. 버전이 달라서 생기는 문제라거나 4317 포트를 써야 한다는 등 여러 얘기가 있었습니다.

---

## 5. 구성

![[SpringBoot OpenTelemetry Trace (Tempo) 02.png]]

현재 구성은 위와 같습니다.

---

## 6. 에러 해결

에러를 해결하려고 오픈텔레메트리 깃을 봤습니다.

[https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/exporterhelper/README.md](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/exporterhelper/README.md)

### 1. io.opentelemetry.proto

오류 로그를 보면 proto가 없다고 나옵니다. proto가 무엇인지 찾아보니 라이브러리로 존재합니다.

```xml
<dependency>
    <groupId>io.opentelemetry.proto</groupId>
    <artifactId>opentelemetry-proto</artifactId>
    <version>1.3.2-alpha</version>
</dependency>
```

추가해 줍니다. 의문인 것은 SpringStarter로 받았으니 전부 받아졌을 거라고 생각했는데 그게 아니었다는 점입니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 03.png]]

여전히 문제는 있지만 아까와 같은 에러는 나지 않는 것으로 보입니다.

### 2. 해결

이래저래 한참 헤매다가 찾은 해결 방법은 다음과 같습니다.

1. docker-compose

```yaml
services:
  tempo:
    image: grafana/tempo:latest
    container_name: tempo
    ports:
      - "3200:3200"
      - "4317"
      
  otel-collector:
    image: otel/opentelemetry-collector:latest
    ports:
      - "4317:4317"
      - "4318:4318"
      - "8989:8989"
```

컬렉터만 외부에서 4317로 접근할 수 있게 설정합니다. Tempo의 4317 포트를 바꾸면 어떤 이유에선지 정상적으로 동작하지 않는 것으로 보입니다.

2. tempo.yml

```yaml
server:
  http_listen_port: 3200

storage:
  trace:
    backend: local
    local:
      path: /tmp/tempo/traces

distributor:
  receivers:
    otlp:
      protocols:
        http:
        grpc:
```

`server.http_listen_port:=4318`을 원래 설정으로 되돌립니다. `http_listen_port`는 Grafana가 실제 데이터를 가져갈 때 쓰는 포트입니다. 이 부분도 4318로 설정하니 정상적으로 동작하지 않았습니다.

3. collector.yml

```yaml
exporters:
  otlp:
    endpoint: http://tempo:4317
    compression: gzip
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [logging,otlp]
```

이제 컬렉터 로그를 확인해 보면 위와 같은 오류가 나지 않습니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 04.png]]

---

## 7. 그라파나 연결

### 1. Panel 구성

그라파나에 접속해 DataSource를 만듭니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 05.png]]

3200번 포트로 정상 연결이 됩니다.

이제 대시보드로 들어가 대시보드를 만듭니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 06.png]]

새 대시보드에 Panel을 추가하고 DataSource를 Tempo로 하면 TraceQL이 나옵니다.

Search 탭으로 가서 Service Name을 보면 추가한 서비스 이름이 나옵니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 07.png]]

그러면 아래와 같이 Panel에 무언가 생깁니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 08.png]]

오른쪽에 템플릿들이 나오는데 저는 마지막 것을 선택하겠습니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 09.png]]

그러면 패널에 TraceID들이 보입니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 10.png]]

아직 Grafana로 Trace를 어떻게 구성해야 할지 잘 모르는 상태라, 구성이 다 끝나면 다시 정리하겠습니다.

### 2. Trace 검색

단순히 Trace를 보고 싶다면 Home에서 Explore로 들어가면 됩니다.

![[SpringBoot OpenTelemetry Trace (Tempo) 11.png]]
