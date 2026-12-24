---
tags:
  - OpenTelemetry
---

# OpenTelemetry Spring Boot Logs

기존에는 `Promtail`이 `Loki`로 로그를 보냈습니다. 이번에는 스프링부트 오픈텔레메트리로 애플리케이션에서 직접 `OpenTelemetry-Collector`에 보내고, 거기서 `Loki`로 전송하도록 바꿔 봤습니다.

---

## 1. SpringBoot 설정

```yaml
otel:
  service:
    name: brunosong-test-dev
  exporter:
    otlp:
      protocol: grpc
      endpoint: http://localhost:4317
  logs:
    exporter: otlp
  springboot:
    resource:
      enabled: true
      attributes:
        service.instance.id: ${HOSTNAME:testWasNumber}
```

logs exporter를 otlp로 설정합니다.

---

## 2. Docker-Compose 설정

```yaml
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./local-config.yaml:/etc/loki/local-config.yaml
```

도커 컴포즈 설정과, 로키가 기본으로 제공하는 `local-config.yaml`에 아래 설정만 추가했습니다.

```yaml
limits_config:
  allow_structured_metadata:true
```

이 설정을 해줘야 `/otlp` 경로가 적용됩니다.

---

## 3. OpenTelemetry-Collector 설정

```yaml
exporters:
  otlphttp:
    endpoint: http://loki:3100/otlp
  logging:
    loglevel: debug

service:
  pipelines:
    logs:
      receivers: [otlp]
      exporters: [logging,otlphttp]
```

https://grafana.com/docs/loki/latest/send-data/otel/

---

## 4. Test

설정을 모두 마쳤는데도 어떤 이유에서인지 아래와 같은 오류가 납니다.

```yaml
error   exporterhelper/queued_retry.go:319      Exporting failed. The error is not retryable. Dropping data.
{
  "kind": "exporter", "data_type": "logs", 
  "name": "otlphttp", 
  "error": "Permanent error: error exporting items, 
            request to http://loki:3100/otlp/v1/logs responded with HTTP Status Code 404", 
  "dropped_items": 4
}
```

기존 `Promtail`은 `http://loki:3100/loki/api/v1/push`로 전송했습니다.

하지만 이번에는 otlp 프로토콜로 전송했기 때문에, Loki는 기존 `/loki` 경로가 아니라 새로운 `/otlp` 경로를 지원한다고 되어 있습니다.

이 문제는 생각보다 간단히 해결됩니다. `image: grafana/loki:latest`에서 Loki 이미지 2.X.X 버전이 이 문제를 일으키므로 3.X.X로 바꿔야 합니다.

현재 기준으로 3.2.X까지 나왔지만 `grafana/loki:3.1.0`으로 바꿨습니다.

### SpringBoot Logs

![[OpenTelemetry Spring Boot Logs 01.png]]

### Opentelemery-Collector logs

![[OpenTelemetry Spring Boot Logs 02.png]]

이렇게 로그가 정상적으로 출력되는 것을 확인할 수 있습니다.

### Grafana

![[OpenTelemetry Spring Boot Logs 03.png]]

`service.instance.id: ${HOSTNAME:testWasNumber}`로 설정한 Label이 `service_instance_id`로 출력되는 것을 볼 수 있습니다.

- `service_id` : `otel.service.name`
- `service_instance_id` : `otel.springboot.resource.attributes.service.instance.id`
