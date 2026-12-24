---
tags:
  - OpenTelemetry
---

# SpringBoot에서 OpenTelemetry Collector로 보낸 후 Promethus로 스크랩하기

SpringBoot에서 OpenTelemetry gRpc로 컬렉터에 보내는 방법은 앞에서 정리했습니다. 이번에는 컬렉터로 전송된 otlp 메트릭을 프로메테우스가 받아서 쓰는 방법을 다룹니다.

---

## 1. 설정

스프링 프로젝트에서 설정할 것은 없습니다. 컬렉터 설정과 프로메테우스 설정만 바꾸면 됩니다.

docker-compose.yml

```yaml
version: '3.8'

services:
  otel-collector:
    image: otel/opentelemetry-collector:latest
    ports:
      - "4317:4317"
      - "8989:8989"
    volumes:
      - ./collector-config.yaml:/etc/otel/config.yaml
    command:
      --config /etc/otel/config.yaml

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

```

- 프로메테우스가 메트릭을 스크랩해 갈 수 있도록 `"8989:8989"` 포트를 엽니다.
- `prometheus` 이미지를 만들고 대시보드 화면 포트 `"9090:9090"`을 엽니다.

    ```yaml
    global:
      scrape_interval: 15s
    
    scrape_configs:
      - job_name: 'otel-collector'
        static_configs:
          - targets: ['otel-collector:8989']
    ```

    - 프로메테우스가 15초에 한 번씩 컬렉터를 스크랩하도록 설정합니다.
    - 도커 컴포즈를 썼기 때문에 `otel-collector:8989`를 입력합니다.
    - 도커 컴포즈가 아니면 `컬렉터주소:8989`를 입력하면 됩니다.

---

## 2. 컬렉터 설정

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: "0.0.0.0:4317"  # 명시적으로 설정
      http:
        endpoint: "0.0.0.0:4318"  # 명시적으로 설정

exporters:
  logging:
    loglevel: debug
  prometheus:
    endpoint: "0.0.0.0:8989"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: []
      exporters: [logging]
    metrics:
      receivers: [otlp]
      processors: []
      exporters: [logging, prometheus]
```

여기서 중요한 부분은 특별한 설정 없이 프로메테우스 양식으로 바꿔 준다는 것입니다.

- `service.metrics.receivers`가 `otlp`이고 `exporters`를 `logging`, `prometheus`로 설정해서 두 가지로 메트릭을 export합니다.

### 2.1 Logging 확인

![[SpringBoot에서 OpenTelemetry Collector로 보낸 후 Promethus로 스크랩하기 01.png]]

### 2.2 Prometheus metric 확인

![[SpringBoot에서 OpenTelemetry Collector로 보낸 후 Promethus로 스크랩하기 02.png]]

### 2.3 Prometheus Target 확인

![[SpringBoot에서 OpenTelemetry Collector로 보낸 후 Promethus로 스크랩하기 03.png]]

전체적으로 잘 동작합니다.
