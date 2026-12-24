---
tags:
  - OpenTelemetry
---

# OpenTelemetry와 SpringBoot

오픈텔레메트리와 스프링 부트를 연결하는 과정을 정리했습니다. 설정, 컬렉터 기동, Trace 전송 테스트 순으로 다룹니다.

---

## 1. 설정

springboot : `2.7.12`

### 1.1 라이브러리

```xml
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-api</artifactId>
    <version>1.21.0</version>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-sdk</artifactId>
    <version>1.21.0</version>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
    <version>1.21.0</version>
</dependency>
```

오픈텔레메트리를 쓰려면 필요한 라이브러리를 디펜던시에 넣습니다.

### 1.2 컨피그 설정

예제에서는 Trace만 씁니다.

```java
@Configuration
public class OpenTelemetryConfig {

    @Bean
    public OpenTelemetrySdk openTelemetrySdk() {

        OtlpGrpcSpanExporter spanExporter = OtlpGrpcSpanExporter.builder()
                .setEndpoint("http://localhost:4317")
                .build();

        SdkTracerProvider tracerProvider = SdkTracerProvider.builder()
                .addSpanProcessor(SimpleSpanProcessor.create(spanExporter))
                .build();

        return OpenTelemetrySdk.builder()
                .setTracerProvider(tracerProvider)
                .buildAndRegisterGlobal();
    }

    @Bean
    public Tracer tracer(OpenTelemetrySdk openTelemetrySdk) {
        return openTelemetrySdk.getTracer("com.brunosong.opentelemetryexam");
    }

}
```

스프링 부트에서 오픈텔레메트리를 쓰려면 설정 파일을 등록합니다.

- `OtlpGrpcSpanExporter` : gRpc 프로토콜을 이용하여 익스포터를 생성합니다.
    - `http://localhost:4317` 이 URL은 Collector의 gRpc포트번호를 설정하여 컬렉터와 연결을 설정합니다.
    - 중요한 부분입니다. 오픈텔레메트리 컬렉터와 gRpc 프로토콜로 실시간 연결을 맺기 때문에 컬렉터 주소를 적습니다. 내부 동작을 자세히 봐야 알겠지만 TCP 연결로 실시간 데이터를 주고받는 것으로 보이고, 컬렉터가 풀링해 가져가는 것이 아닌가 싶습니다. 이 부분은 나중에 더 알아보고 정리하겠습니다.
- `SdkTracerProvider` :  트레이스 데이터를 관리하고, `OtlpGrpcSpanExporter`를 사용하여 데이터를 전송합니다.

---

## 2. OpenTelemetry Collector 기동

오픈텔레메트리 컬렉터를 도커로 기동합니다.

### 2.1 도커컴포즈

```yaml
version: '3.8'

services:
  otel-collector:
    image: otel/opentelemetry-collector:latest
    ports:
      - "4317:4317"
    volumes:
      - ./collector-config.yaml:/etc/otel/config.yaml
    command:
      --config /etc/otel/config.yaml
```

### 2.2 collector-config.yaml

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:
```

일단 이 부분만 설정합니다. 헷갈리기 쉬운 부분이라 따로 봅니다.

스프링부트는 여러 익스포터 라이브러리로 오픈텔레메트리 컬렉터에 gRpc 프로토콜로 데이터를 보냅니다.

이때 사용하는 설정이 `receivers:` 입니다.

- `otlp`는 OpenTelemetry Protocol을 뜻합니다. 오픈텔레메트리 수집기(Collector)가 데이터를 받거나 내보낼 때 쓰는 프로토콜입니다.
    - 주의할 점은 otlp가 전송 프로토콜이 아니라 otlp 데이터 규격에 가깝다는 것입니다. 그렇게 보면 이해가 쉽습니다.
- 요약하면 otlp 규격으로 들어온 데이터 중 grpc와 http 전송 프로토콜로 들어온 것을 수집한다는 설정입니다.

하지만 위 상태로 기동하려고 하면 기동되지 않습니다.

```yaml
otel-collector  | Error: invalid configuration: no exporter configuration specified in config
otel-collector  | collector server run finished with error: invalid configuration: no exporter configuration specified in config
```

exporter가 하나도 없어서 나는 에러입니다.

### 2.3 exporter

logging이라는 익스포터를 추가합니다.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:

exporters:
  logging:
    loglevel: debug
```

하지만 여전히 아래와 같은 에러가 발생합니다.

```yaml
otel-collector-1  | Error: invalid configuration: service::pipelines config validation failed: service must have at least one pipeline
otel-collector-1  | collector server run finished with error: invalid configuration: service::pipelines config validation failed: service must have at least one pipeline
```

이번에는 `service::pipelines`가 없다는 에러가 났습니다. service를 추가합니다.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:

exporters:
  logging:
    loglevel: debug

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: []
      exporters: [logging]
```

이제는 에러가 나지 않습니다. 이런 에러가 왜 났을까요? 이유는 간단합니다. 오픈텔레메트리 컬렉터는 수집한 데이터를 저장하지 않습니다.

이게 가장 중요한 부분입니다. 중계 역할을 해서 어딘가로 보내 줄 뿐, 프로메테우스처럼 데이터를 저장하지는 않습니다.

그래서 A에서 컬렉터, 컬렉터에서 B로 가는 경로를 정확하게 설정해 줘야 합니다.

```yaml
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: []
      exporters: [logging]
    metrics:
      receivers: [otlp]
      processors: []
      exporters: [logging]
```

이 설정 파일은 여러 파이프라인을 구성하는 방법을 보여 줍니다. 오픈텔레메트리 컬렉터의 큰 장점 중 하나는 여러 익스포터에 데이터를 전송할 수 있다는 점입니다.

각 파이프라인은 데이터를 수집하고 처리하고 내보내는 단계를 포함합니다. 예를 들어 `traces` 파이프라인은 `otlp` 수신기로 데이터를 받고, 필요하면 중간에 변환 프로세스를 넣고, 최종적으로 `logging` 익스포터로 내보냅니다. 덕분에 데이터를 유연하게 처리하고 전송할 수 있습니다.

다시 기동해 보면 정상적으로 올라옵니다.

![[OpenTelemetry와 SpringBoot.png]]

---

## 3. Trace 전송 테스트

### 3.1 Trace 서비스 등록

Trace가 전송되는지 테스트하려고 서비스를 등록합니다.

```java
@Service
public class HelloService {

    private final Tracer tracer;

    @Autowired
    public HelloService(Tracer tracer) {
        this.tracer = tracer;
    }

    public String sayHello(String name) {
        Span span = tracer.spanBuilder("sayHello").startSpan();
        try {
            // 비즈니스 로직 수행
            return "Hello, " + name + "!";
        } finally {
            span.end();
        }
    } 
}

```

컨트롤러에서 서비스를 호출하도록 설정합니다.

```java
private final HelloService helloService;
...
@GetMapping("/hello")
public String hello(@RequestParam(value = "name", defaultValue = "World") String name) {
    return helloService.sayHello(name);
}
```

### 3.2 Collector 로그 확인

```java
otel-collector-1  |      -> service.name: Str(unknown_service:java)
otel-collector-1  |      -> telemetry.sdk.language: Str(java)
otel-collector-1  |      -> telemetry.sdk.name: Str(opentelemetry)
otel-collector-1  |      -> telemetry.sdk.version: Str(1.21.0)
otel-collector-1  | ScopeSpans #0
otel-collector-1  | ScopeSpans SchemaURL:
otel-collector-1  | InstrumentationScope com.brunosong.opentelemetryexam
otel-collector-1  | Span #0
otel-collector-1  |     Trace ID       : 336b2870be5eaf0f1154e5bd5f5993a1
otel-collector-1  |     Parent ID      :
otel-collector-1  |     ID             : cb491dee30d0d4ad
otel-collector-1  |     Name           : sayHello
otel-collector-1  |     Kind           : Internal
otel-collector-1  |     Start time     : 2024-07-26 05:52:08.0496242 +0000 UTC
otel-collector-1  |     End time       : 2024-07-26 05:52:08.0502806 +0000 UTC
otel-collector-1  |     Status code    : Unset
otel-collector-1  |     Status message :
otel-collector-1  |     {"kind": "exporter", "data_type": "traces", "name": "logging"}
```

Trace 로그가 logging으로 정상 출력되는 것을 확인할 수 있습니다.
