# OpenTelemetry

- 어디서 썼나: [[02 Observability 구축]] (웅진씽크빅 2단계)
- 한 줄: 메트릭, 로그, 트레이스를 한 규격으로 모아 어디로든 내보낼 수 있게 하는 표준입니다.

---

## 왜 이걸 썼나

1단계에서 [[Pushgateway]]로 우회 구성을 만들어 효과를 보였고, 그 뒤에 클러스터 내부에 모니터링 스택을 설치할 권한을 얻었습니다. 그때 방식을 바꿨습니다.

Pushgateway 방식에는 한계가 있었습니다.

- 죽은 파드의 메트릭이 남아 장애를 가립니다. preStop 훅으로 막았지만 비정상 종료에는 안 통합니다.
- 메트릭만 다룹니다. 로그와 트레이스는 따로 관리해야 합니다.
- 새 서비스가 생길 때마다 설정을 추가해야 합니다.

OpenTelemetry로 가면서 얻은 것은 두 가지입니다.

**하나. 셋을 한 파이프라인으로 다룹니다.** 메트릭, 로그, 트레이스를 같은 SDK와 Collector로 처리합니다. 장애를 볼 때 지표에서 이상을 찾고 그 시각의 트레이스로 넘어가고 다시 로그를 보는 흐름이 이어집니다.

**둘. 자동으로 붙습니다.** Collector를 두면 새 인스턴스가 추가 설정 없이 수집됩니다. 20개가 넘는 운영 애플리케이션에 적용했는데, 서비스가 계속 늘어나는 상황에서 이게 컸습니다.

---

## 기본 개념

**규격이자 도구 모음입니다.** 특정 벤더에 묶이지 않는 표준을 만들자는 게 출발점입니다. 코드에 계측을 심어 두면 백엔드(Prometheus, Jaeger, Datadog 등)를 바꿔도 코드를 안 고칩니다.

구성 요소는 셋입니다.

| 이름 | 무엇 |
| --- | --- |
| SDK / API | 앱 안에서 데이터를 만드는 쪽 |
| Collector | 받아서 가공하고 내보내는 중계소 |
| OTLP | OpenTelemetry가 쓰는 전송 규격 (gRPC 또는 HTTP) |

**계측 방식이 둘입니다.**

- **자동 계측(Java Agent)**: `-javaagent:opentelemetry-javaagent.jar`로 붙이면 코드를 거의 안 건드리고 HTTP, DB, 외부 호출까지 잡습니다.
- **SDK 직접 사용**: 코드에 계측을 심어 세밀하게 다룹니다. 비즈니스 로직 단위로 스팬을 나눌 때 씁니다.

**Collector가 있는 이유**는 앱과 백엔드 사이를 끊기 위해서입니다. 앱은 OTLP로 Collector에만 보내면 되고, 어디로 내보낼지는 Collector 설정에서 정합니다. 백엔드를 바꿔도 앱을 다시 배포할 필요가 없습니다.

Collector 파이프라인은 셋으로 나뉩니다.

```
receivers  →  processors  →  exporters
(받고)        (가공하고)       (내보냄)
```

---

## 예제

### Collector 설정

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
  resource:
    attributes:
      - key: env
        value: prod
        action: upsert

exporters:
  prometheus:
    endpoint: "0.0.0.0:8989"
  loki:
    endpoint: "http://loki:3100/loki/api/v1/push"
  otlp/tempo:
    endpoint: "tempo:4317"
    tls:
      insecure: true

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [prometheus]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [loki]
    traces:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [otlp/tempo]
```

한 Collector가 셋을 받아 각각 다른 곳으로 보냅니다. 메트릭은 Prometheus가 긁어가게 익스포터를 열고, 로그는 Loki로, 트레이스는 Tempo로 밀어 넣습니다.

`memory_limiter`를 앞에 두는 게 중요합니다. 트래픽이 몰릴 때 Collector가 메모리를 다 쓰고 죽는 것을 막습니다.

### Prometheus가 Collector를 긁도록

```yaml
scrape_configs:
  - job_name: 'otel-collector'
    static_configs:
      - targets: ['otel-collector:8989']
```

여기서 이점이 나옵니다. **Collector 하나만 등록하면 그 뒤의 모든 앱 인스턴스가 대시보드에 자동으로 붙습니다.** Collector가 메트릭에 붙은 리소스 속성을 라벨로 변환해 주기 때문입니다. 파드가 늘어도 Prometheus 설정을 안 고칩니다.

대신 라벨 이름이 바뀝니다. `job`이 `exported_job`, `instance`가 `exported_instance`가 됩니다. Prometheus가 자기 기준 라벨(`job="otel-collector"`)을 붙이면서 원래 값을 밀어내기 때문입니다. 쿼리를 그에 맞게 써야 합니다.

```promql
# Collector 경유 후에는 exported_ 접두어가 붙는다
sum by(exported_instance) (
  increase(http_server_requests_seconds_count{exported_job="$job", uri!="/"}[1m])
)
```

### Spring Boot 설정

```yaml
otel:
  service:
    name: shop-api
  resource:
    attributes:
      service.instance.id: ${HOSTNAME}
      deployment.environment: prod
  exporter:
    otlp:
      endpoint: http://otel-collector:4317
      protocol: grpc
  metrics:
    exporter: otlp
  logs:
    exporter: otlp
  traces:
    exporter: otlp
    sampler: parentbased_traceidratio
    sampler.arg: 0.1        # 10퍼센트만 샘플링
```

메트릭은 Micrometer가 수집한 것을 가져다 씁니다. 그래서 [[Spring Actuator와 Micrometer]] 엔드포인트를 활성화해야 OpenTelemetry가 읽어 갑니다.

### 로그 수집 (SDK 직접 구성)

오토컨피그레이션으로도 되지만 운영 환경에 맞춰 세부 설정을 직접 잡았습니다.

```java
SdkLoggerProvider loggerProvider = SdkLoggerProvider.builder()
    .setResource(resource)
    .addLogRecordProcessor(
        BatchLogRecordProcessor.builder(
            OtlpGrpcLogRecordExporter.builder()
                .setEndpoint("http://otel-collector:4317")
                .build())
            .setMaxQueueSize(2048)
            .setScheduleDelay(Duration.ofSeconds(1))
            .build())
    .build();
```

`BatchLogRecordProcessor`로 묶어서 보냅니다. 한 건씩 보내면 네트워크 왕복이 너무 많아집니다.

Loki로 넘어가면서 속성 이름이 바뀝니다. `otel.service.name`은 `service_name`으로, `service.instance.id`는 `service_instance_id`로 변환됩니다. LogQL 쿼리를 그 이름으로 씁니다.

```logql
{service_name="$service_name", service_instance_id="$service_instance_id"} |~ "$search"
```

---

## 내가 부딪힌 것

**설정이 복잡하고 자원을 더 씁니다.** Pushgateway는 Actuator 설정 몇 줄이면 됐는데 OpenTelemetry는 Collector를 세우고 파이프라인을 짜야 합니다. 1단계에서 Pushgateway를 고른 이유가 이것이었습니다. 빨리 굴려야 하는 상황에서는 그게 맞았습니다.

**라벨 이름이 바뀌어 기존 대시보드가 깨졌습니다.** Collector를 거치면 `job`이 `exported_job`이 됩니다. 1단계에서 만든 쿼리를 전부 고쳐야 했습니다.

**샘플링을 안 걸면 트레이스가 감당이 안 됩니다.** 모든 요청을 다 저장하면 저장 비용이 큽니다. 비율 샘플링을 걸되, 에러가 난 트레이스는 남기고 싶으면 tail sampling을 Collector에서 설정해야 합니다.

**Promtail과 성격이 다릅니다.** Promtail은 앱과 독립적이라 앱이 죽어도 파일에 남은 로그를 보냅니다. OpenTelemetry는 앱 안에서 보내는 것이라 앱이 죽으면 큐에 남은 로그가 사라질 수 있습니다. 대신 새 서비스가 자동으로 수집됩니다. 서비스가 계속 늘어나는 상황이라 후자를 골랐습니다.

---

## 면접에서 나올 질문

**Prometheus가 있는데 OpenTelemetry를 왜 씁니까**

역할이 다릅니다. Prometheus는 메트릭을 저장하고 조회하는 백엔드이고, OpenTelemetry는 데이터를 만들어 내보내는 규격입니다. 둘은 경쟁 관계가 아니라 OpenTelemetry로 수집해 Prometheus에 넣는 조합이 흔합니다.

제가 옮긴 이유는 메트릭만이 아니라 로그와 트레이스를 한 파이프라인으로 다루고 싶어서였습니다. 그리고 Collector를 두면 새 인스턴스가 설정 없이 자동으로 수집됩니다. 20개가 넘는 앱을 다루는 상황에서 이게 컸습니다.

**Collector를 왜 중간에 둡니까. 앱에서 백엔드로 바로 보내면 안 됩니까**

보낼 수는 있습니다. 그런데 그러면 앱이 백엔드를 알아야 합니다. 백엔드를 바꾸거나 하나 더 붙이면 모든 앱을 다시 배포해야 합니다.

Collector를 두면 앱은 Collector에만 보내고, 어디로 내보낼지는 Collector 설정에서 정합니다. 배치 처리, 필터링, 속성 추가 같은 가공도 여기서 합니다. 앱마다 그 로직을 넣지 않아도 됩니다.

**자동 계측과 SDK 직접 사용의 차이는 무엇입니까**

자동 계측은 Java Agent를 붙이는 방식으로 코드를 거의 안 건드립니다. HTTP 요청, DB 호출, 외부 API 호출 같은 흔한 지점을 자동으로 잡습니다. 빠르게 시작할 때 좋습니다.

SDK 직접 사용은 코드에 계측을 심습니다. 비즈니스 로직 단위로 스팬을 나누거나 도메인 속성을 붙일 때 필요합니다. 저는 로그 쪽에서 배치 크기와 전송 주기를 운영에 맞춰야 해서 SDK로 구성했습니다.

**1단계에서 Pushgateway를 골랐다가 2단계에서 바꿨는데, 처음부터 OpenTelemetry로 가면 안 됐습니까**

그때는 클러스터 안에 아무것도 설치할 수 없었습니다. Collector를 세울 자리가 없었고, 세운다 해도 관측 체계가 필요하다는 것을 설득하는 단계였습니다.

주 2회씩 장애가 나는데 원인을 못 찾고 있어서 속도가 중요했습니다. Actuator 설정 몇 줄로 되는 Pushgateway를 골라 인스턴스 한 대에서 굴리고, 효과를 보인 뒤 권한을 얻어 옮겼습니다.

결과적으로 두 번 만든 셈이지만, 처음부터 완성형을 노렸다면 아무것도 못 했을 것입니다. 라벨 이름이 바뀌어 대시보드를 고치는 비용은 치렀습니다.

---

## 더 볼 것

- [[Prometheus]] 메트릭을 받는 백엔드
- [[Pushgateway]] 1단계에서 쓴 방식
- [[Loki와 Promtail]] 로그를 받는 백엔드
- [[Spring Actuator와 Micrometer]] 메트릭을 만들어 내는 쪽
- [[02 Observability 구축]] 2단계로 나눈 경위
