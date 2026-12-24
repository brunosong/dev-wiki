---
tags:
  - OpenTelemetry
---

# SpringBoot Actuator Metric을 OpenTelemetry Collector로 보내기

SpringBoot Actuator가 제공하는 메트릭을 오픈텔레메트리 컬렉터로 전달하는 과정을 정리했습니다.

---

## 1. 설정

springboot : `2.7.12`

이번에는 오픈텔레메트리가 제공하는 오토컨피그레이션으로 테스트해 보겠습니다. 오픈텔레메트리 설정에 앞서 액추에이터와 프로메테우스 설정을 먼저 봅니다.

### 1.1 Actuator Metric

스프링 액추에이터를 쓰면 기본적으로 메트릭 정보를 제공해 줍니다.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

=========
application.yml

management:
  endpoints:
    web:
      exposure:
        include: refresh, health, info, metrics
```

**metrics**를 추가하고  `http://localhost:8080/actuator/metrics` 를 호출하면

![[SpringBoot Actuator Metric을 OpenTelemetry Collector로 보내기 01.png]]

이런 식으로 메트릭을 제공합니다. 이게 Actuator가 기본으로 제공하는 메트릭입니다.

### 1.2 Prometheus Metric

이 메트릭을 프로메테우스에서 쓸 수 있는 형태로 보여 주려면 프로메테우스용 마이크로미터 라이브러리를 쓰면 됩니다.

```xml
<dependency>
	  <groupId>io.micrometer</groupId>
	  <artifactId>micrometer-registry-prometheus</artifactId>
	  <version>1.10.6</version>
</dependency>

=========
application.yml

management:
  export:
    prometheus:
      enabled: true
  endpoints:
    web:
      exposure:
        include: prometheus
```

`micrometer-registry-prometheus`를 추가하고 `/actuator/prometheus`를 호출하면, Actuator가 Micrometer의 메트릭을 프로메테우스 메트릭으로 바꿔 주는 프로메테우스 클래스를 호출해 메트릭을 제공합니다.

- actuator가 prometheus 메트릭으로 바꿔 준다고 볼 수도 있습니다. actuator 라이브러리 안에서 프로메테우스 클래스를 호출하기 때문입니다.

    ```java
    class PrometheusMetricsExportAutoConfiguration {
    	...
    	@Bean
    	@ConditionalOnMissingBean
    	public PrometheusScrapeEndpoint prometheusEndpoint(CollectorRegistry collectorRegistry) {
    	    return new PrometheusScrapeEndpoint(collectorRegistry);
    	}
    	...
    }
    ```

- actuator는 가공된 메트릭을 제공하는 역할을 합니다.

1.2.1 Prometheus Metric 예제

```
# HELP jvm_memory_max_bytes The maximum amount of memory in bytes that can be used for memory management
# TYPE jvm_memory_max_bytes gauge
jvm_memory_max_bytes{area="heap",id="G1 Survivor Space",} -1.0
jvm_memory_max_bytes{area="heap",id="G1 Old Gen",} 1.2817793024E10
jvm_memory_max_bytes{area="nonheap",id="Metaspace",} -1.0
jvm_memory_max_bytes{area="nonheap",id="CodeCache",} 5.0331648E7
jvm_memory_max_bytes{area="heap",id="G1 Eden Space",} -1.0
jvm_memory_max_bytes{area="nonheap",id="Compressed Class Space",} 1.073741824E9
# HELP system_cpu_usage The "recent cpu usage" of the system the application is running in
# TYPE system_cpu_usage gauge
system_cpu_usage 1.0
# HELP tomcat_sessions_active_max_sessions  
# TYPE tomcat_sessions_active_max_sessions gauge
tomcat_sessions_active_max_sessions 0.0
# HELP tomcat_sessions_alive_max_seconds  
# TYPE tomcat_sessions_alive_max_seconds gauge
...
```

이런 식으로 프로메테우스용 메트릭을 제공합니다. 이렇게 동작하는 이유는 오토컨피그레이션 설정 때문입니다.

1.2.2 Actuator Prometheus 지원

```java
package org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus;
...

@ConfigurationProperties(
    prefix = "management.metrics.export.prometheus"
)
public class PrometheusProperties {...}
```

액추에이터가 프로메테우스 메트릭으로 변환하도록 지원해 줍니다.

### 1.3 OpenTelemetry 라이브러리

```xml
<dependency>
	  <groupId>io.opentelemetry.instrumentation</groupId>
	  <artifactId>opentelemetry-instrumentation-bom</artifactId>
	  <version>2.6.0</version>
	  <type>pom</type>
	  <scope>import</scope>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-otlp</artifactId>
    <version>1.9.0</version>
</dependency>

<dependency>
    <groupId>io.opentelemetry.instrumentation</groupId>
    <artifactId>opentelemetry-spring-boot-starter</artifactId>
    <version>1.31.0-alpha</version>
</dependency>
```

다행히 스타터를 지원해 줘서 쉽게 설정할 수 있습니다. 예전에는 찾기가 어려웠습니다.

여기서 중요한 부분은 `micrometer-registry-otlp`입니다. 마이크로미터는 JDBC와 비슷한 것이라고 생각하면 이해하기 편합니다. 나중에 따로 정리해서 링크하겠습니다.

### 1.4 OpenTelemetry 설정

```yaml
management:
  export:
    otlp:
      enabled: true
      endpoint: http://localhost:4317
      protocol: grpc
```

위와 같은 설정으로 동작할 것 같지만 동작하지 않습니다.

![[SpringBoot Actuator Metric을 OpenTelemetry Collector로 보내기 02.png]]

Actuator 오토컨피그레이션은 프로메테우스를 포함해 여러 라이브러리를 지원하지만 otlp는 지원하지 않습니다. 이 부분은 아래에서 다시 보겠습니다. 라이브러리를 추가하고 기동한 뒤 컬렉터 로그를 확인해 보면 액추에이터의 메트릭이 정상적으로 출력됩니다. 몇 초 간격인지는 아직 확인하지 못했습니다.

```
otel-collector-1  | Descriptor:
otel-collector-1  |      -> Name: jvm.gc.memory.promoted
otel-collector-1  |      -> Description: Count of positive increases in the size of the old generation memory pool before GC to after GC
otel-collector-1  |      -> Unit: bytes
otel-collector-1  |      -> DataType: Sum
otel-collector-1  |      -> IsMonotonic: true
otel-collector-1  |      -> AggregationTemporality: Cumulative
otel-collector-1  | NumberDataPoints #0
otel-collector-1  | StartTimestamp: 2024-07-28 09:19:43.737623 +0000 UTC
otel-collector-1  | Timestamp: 2024-07-28 09:31:43.7468632 +0000 UTC
otel-collector-1  | Value: 2022912.000000
otel-collector-1  |     {"kind": "exporter", "data_type": "metrics", "name": "logging"}
```

컬렉터 설정

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: "0.0.0.0:4317"
      http:
        endpoint: "0.0.0.0:4318"

exporters:
  logging:
    loglevel: debug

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

### 1.5 OpenTelemetry Spring boot 설정

![[SpringBoot Actuator Metric을 OpenTelemetry Collector로 보내기 03.png]]

오픈텔레메트리의 오토컨피그레이션을 보면 `prefix = "otel.exporter.otlp"`로 시작합니다. 기본적으로 `enabled`가 `true`라서 자동으로 동작합니다. 프로퍼티 설정은 아래와 같아야 합니다.

```yaml
otel:
  exporter:
    otlp:
      enabled: true
      
  management:
    endpoints:
      web:
        exposure:
          include: metrics #이 설정이 꼭 필요
```

이 프로퍼티가 실제로 동작하는지 확인하려고 `otel.exporter.otlp.enabled = false`로 바꿔 보겠습니다. 바꾸고 실행하면 동작하지 않습니다.

- Actuator는 아직 OpenTelemetry를 지원하지 않습니다. 3.X도 마찬가지입니다.
    - 지원하지 않는다는 것은 `/actuator/otlp` 같은 엔드포인트가 없다는 뜻입니다.
- Actuator는 프로메테우스를 지원하기 때문에, Actuator 설정에서 프로메테우스 메트릭을 보여 주는 기능을 제공합니다.
- Actuator와 OTLP는 현재로선 관계가 없습니다.
- 그럼 otlp는 어떻게 액추에이터의 메트릭을 수집해 컬렉터로 보낼까요? 이 부분은 나중에 정리하겠습니다.

> [!tip]
> Micrometer
>
> Actuator는 Micrometer를 이용해 메트릭을 보여 줍니다. 메트릭을 수집하는 것은 Actuator가 아니라 Micrometer입니다. 요약하면 이렇습니다.
>
> - **메트릭 수집**: Micrometer가 담당합니다.
> - **메트릭 노출**: Spring Boot Actuator가 담당합니다.

1.4.1 OpenTelemetry와 Spring Boot Actuator

`spring-boot-starter-actuator` 없이 `micrometer-registry-otlp` 라이브러리만 있으면 메트릭을 컬렉터로 전송하지 않습니다.

- `micrometer-registry-otlp`에는 micrometer를 동작시키는 소스가 없는 것으로 보입니다.
- 그래서 `spring-boot-starter-actuator`가 micrometer를 동작시켜야 `micrometer-registry-otlp`도 micrometer에서 메트릭을 수집해 컬렉터로 전송할 수 있습니다.

### 1.6 기동

![[SpringBoot Actuator Metric을 OpenTelemetry Collector로 보내기 04.png]]

이제 컬렉터를 보면 메트릭 로그가 찍힙니다.

### 1.7 구성도

![[SpringBoot Actuator Metric을 OpenTelemetry Collector로 보내기 05.png]]
