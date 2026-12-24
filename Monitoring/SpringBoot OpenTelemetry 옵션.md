---
tags:
  - OpenTelemetry
---

# SpringBoot OpenTelemetry 옵션

스프링 부트에서 오픈텔레메트리가 어떻게 동작하는지 정리했습니다.

---

## 1. OtlpMetricExporterAutoConfiguration

오픈텔레메트리 자동 설정을 봅니다.

```java
@Configuration
@AutoConfigureBefore({OpenTelemetryAutoConfiguration.class})
@Conditional({CustomCondition.class})
@ConditionalOnClass({OtlpGrpcMetricExporter.class})
public class OtlpMetricExporterAutoConfiguration {}
```

`@Conditional({CustomCondition.class})`로 가장 먼저 판단합니다.

```java
static final class CustomCondition implements Condition {
    CustomCondition() {
    }

    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        return ExporterConfigEvaluator.isExporterEnabled(context.getEnvironment(), 
						        "otel.exporter.otlp.enabled",
						        "otel.exporter.otlp.metrics.enabled",
						        "otel.metrics.exporter",
						        "otlp", 
						        true
					        );
    }
}

//////////////////////////////////

public static boolean isExporterEnabled(Environment environment, 
		@Nullable String oldAllKey, 
		String oldKey, 
		String exportersKey, 
		String wantExporter, 
		boolean defaultValue) {...}
```

실제 설정은 이렇게 합니다. (application.yml)

```yaml
otel:
  exporter:
    otlp:
      enabled: true
```

이렇게 설정하면 동작합니다.

프로퍼티 파일의 프리픽스는 이렇습니다.

```java
@ConfigurationProperties(
    prefix = "otel.exporter.otlp"
)
public final class OtlpExporterProperties {}
```

---

## 2. OpenTelemetryAutoConfiguration

오픈텔레메트리 오토컨피그에서 메트릭을 Export하는 설정을 봅니다.

```java

@Configuration
@EnableConfigurationProperties({SamplerProperties.class, OtlpExporterProperties.class, PropagationProperties.class})
public class OpenTelemetryAutoConfiguration {
	 ...
   @Bean(destroyMethod = "")
   @ConditionalOnMissingBean
   public SdkMeterProvider sdkMeterProvider(ConfigProperties configProperties, ObjectProvider<List<MetricExporter>> metricExportersProvider, io.opentelemetry.sdk.resources.Resource otelResource) {
      SdkMeterProviderBuilder meterProviderBuilder = SdkMeterProvider.builder();
      Stream var10000 = ((List)metricExportersProvider.getIfAvailable(Collections::emptyList)).stream().map((metricExporter) -> {
          return createPeriodicMetricReader(configProperties, metricExporter);
      });
      Objects.requireNonNull(meterProviderBuilder);
      var10000.forEach(meterProviderBuilder::registerMetricReader);
      return meterProviderBuilder.setResource(otelResource).build();
   }

   private static PeriodicMetricReader createPeriodicMetricReader(ConfigProperties properties, MetricExporter metricExporter) {
      PeriodicMetricReaderBuilder metricReaderBuilder = PeriodicMetricReader.builder(metricExporter);
      Duration interval = properties.getDuration("otel.metric.export.interval");
      if (interval != null) {
          metricReaderBuilder.setInterval(interval);
      }

      return metricReaderBuilder.build();
   }
  ..
}
```

하지만 이렇게 설정해도 오픈텔레메트리 컬렉터로 마이크로미터 메트릭이 전달되지 않습니다. 그 이유를 봅니다.

---

## 메트릭은 어디서 수집할까요?

스프링부트 오픈텔레메트리는 기본적으로 마이크로미터를 활성화하지 않습니다.

```java
@AutoConfigureAfter({MetricsAutoConfiguration.class})
@AutoConfigureBefore({CompositeMeterRegistryAutoConfiguration.class})
@ConditionalOnBean({Clock.class, OpenTelemetry.class})
@ConditionalOnClass({MeterRegistry.class})
@ConditionalOnProperty(
    name = {"otel.instrumentation.micrometer.enabled"}
)
@Configuration
public class MicrometerBridgeAutoConfiguration {
    public MicrometerBridgeAutoConfiguration() {
    }

    @Bean
    MeterRegistry otelMeterRegistry(OpenTelemetry openTelemetry, Clock micrometerClock) {
        return OpenTelemetryMeterRegistry.builder(openTelemetry).setClock(micrometerClock).build();
    }
}
```

여러 기능을 가지고 있습니다.

![[SpringBoot OpenTelemetry 옵션 01.png]]

스프링 웹을 잠깐 보겠습니다.

```java
@ConditionalOnBean({OpenTelemetry.class})
@ConditionalOnClass({RestTemplate.class})
@ConditionalOnProperty( 
    name = {"otel.instrumentation.spring-web.enabled"},
    matchIfMissing = true
)
@Configuration
public class SpringWebInstrumentationAutoConfiguration {
    public SpringWebInstrumentationAutoConfiguration() {
    }

    @Bean
    static RestTemplateBeanPostProcessor otelRestTemplateBeanPostProcessor(ObjectProvider<OpenTelemetry> openTelemetryProvider) {
        return new RestTemplateBeanPostProcessor(openTelemetryProvider);
    }
}
```

여러 프로바이더를 설정할 수 있습니다. 이렇게 등록된 프로바이더는`sdkMeterProvider(ConfigProperties configProperties, ObjectProvider<List<MetricExporter>> metricExportersProvider, io.opentelemetry.sdk.resources.Resource otelResource)`

`metricExportersProvider`로 전달받아 메트릭을 수집할 수 있게 됩니다. 자세한 설정은 아래와 같습니다.

![[SpringBoot OpenTelemetry 옵션 02.png]]

### MetricsAutoConfiguration

`MetricsAutoConfiguration`은 `org.springframework.boot.actuate.autoconfigure.metrics` 소속으로, 스프링 부트 액추에이터에 설정되어 있습니다.

오픈텔레메트리에서 마이크로미터를 쓰려면 결국 스프링 액추에이터가 먼저 있어야 합니다.

```java
@ConfigurationProperties("management.metrics")
public class MetricsProperties {...} 
```

액추에이터는 쓰는 메트릭에 대한 설정을 `MetricsProperties`에 저장합니다. 이런 부분이 설정되어 있어야 오픈텔레메트리 마이크로미터도 쓸 수 있습니다.

### MeterRegistry

오픈텔레메트리는 `MeterRegistry`를 빈으로 등록해야 마이크로미터가 수집한 데이터를 쓸 수 있습니다. 기본 설정이 false라서 바로 쓸 수 없었던 것입니다.

```yaml
otel:
  instrumentation:
    micrometer:
      enabled: true
  metric:
    export:
      interval: 10s
  javaagent:
    enabled: true
  metrics:
    exporter: otlp
  traces:
    exporter: none
  logs:
    exporter: none
```

이렇게 하면 마이크로미터가 수집한 메트릭을 오픈텔레메트리가 쓸 수 있게 됩니다.

### OpenTelemetryMeterRegistry

오픈텔레메트리에서 마이크로미터를 쓰려고 MeterRegistry를 상속해서, 마이크로미터 메트릭을 오픈텔레메트리에서 쓸 수 있게 해줍니다.

```java
package io.opentelemetry.instrumentation.micrometer.v1_5;

...
import io.micrometer.core.instrument.MeterRegistry;
...

public final class OpenTelemetryMeterRegistry extends MeterRegistry {...}
```

오픈텔레메트리 자동 설정을 쓰기 전에는 아래와 같이 라이브러리를 추가해야 했습니다.

```xml
<dependency>
	<groupId>io.micrometer</groupId>
	<artifactId>micrometer-registry-otlp</artifactId>
	<version>1.9.0</version>
</dependency>

@Bean
MeterRegistry otelMeterRegistry(OpenTelemetry openTelemetry, Clock micrometerClock) {
    return OpenTelemetryMeterRegistry.builder(openTelemetry).setClock(micrometerClock).build();
}
```

그리고 컨피그를 잡아 줘야 쓸 수 있었습니다. 지금은 오토컨피그레이션이 자동으로 설정해 줍니다.

비슷한 예로, 액추에이터가 마이크로미터를 프로메테우스로 바꿔 주려고 쓰는 라이브러리가 있습니다.

```xml
<dependency>
	<groupId>io.micrometer</groupId>
	<artifactId>micrometer-registry-prometheus</artifactId>
	<version>1.10.6</version>
</dependency>
```

이것처럼 마이크로미터를 써서 프로메테우스 메트릭으로 바꿔 주는 것입니다.

### 마이크로미터 공식 사이트

https://micrometer.io/

---

## 확인

액추에이터에 표시된 메트릭입니다.

![[SpringBoot OpenTelemetry 옵션 03.png]]

프로메테우스에 표시된 메트릭 상태입니다.

![[SpringBoot OpenTelemetry 옵션 04.png]]

이렇게 하면 마이크로미터 메트릭을 오픈텔레메트리 컬렉터로 보내고, 컬렉터에서 프로메테우스로 보낼 수 있습니다.
