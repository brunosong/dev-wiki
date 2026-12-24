# Push는 어떻게 동작을 하는 것일까?

문제를 풀려면 액추에이터 2.7에서 Push 기능이 어떻게 동작하는지부터 봐야 합니다.

```yaml
management:
  metrics:
    export:
      prometheus:
        enabled: true
        pushgateway:
          enabled: true
          base-url: 푸쉬게이트웨이주소:포트
          job: 잡 이름
          push-rate: 5000
          grouping-key:
            instance: ${HOSTNAME}
```

오토컨피그레이션을 보겠습니다.

![[Push는 어떻게 동작을 하는 것일까.png]]

`org.springframework.boot.autoconfigure.AutoConfiguration.imports`

```

...
org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusMetricsExportAutoConfiguration
...
```

`PrometheusMetricsExportAutoConfiguration` 을 사용하는 것으로 보입니다.

```java
@AutoConfiguration(
		before = { CompositeMeterRegistryAutoConfiguration.class, SimpleMetricsExportAutoConfiguration.class },
		after = MetricsAutoConfiguration.class)
@ConditionalOnBean(Clock.class)
@ConditionalOnClass(PrometheusMeterRegistry.class)
@ConditionalOnEnabledMetricsExport("prometheus")
@EnableConfigurationProperties(PrometheusProperties.class)
public class PrometheusMetricsExportAutoConfiguration {
...
}
```

---

## 상세 분석

이번에는 자세히 뜯어 보겠습니다.

```java
@AutoConfiguration(
      before = { CompositeMeterRegistryAutoConfiguration.class, SimpleMetricsExportAutoConfiguration.class },
      after = MetricsAutoConfiguration.class)
```

`before` 에 적힌 `CompositeMeterRegistryAutoConfiguration.class` 와 `SimpleMetricsExportAutoConfiguration.class` 보다 이 오토컨피그가 먼저 적용된다는 뜻입니다.

반대로 `after` 에 적힌 `MetricsAutoConfiguration.class` 보다는 나중에 적용됩니다.

> before 에 걸린 오토컨피그가 만들어지지 않으면 이 오토컨피그도 안 만들어질까요. 아직 정확히는 모르겠지만 그래도 실행은 될 것으로 보입니다. 확인 필요.

### 생성되지 않은 오토컨피그

[[CompositeMeterRegistryAutoConfiguration]]

[[SimpleMetricsExportAutoConfiguration]]

[[PrometheusPushGatewayConfiguration]]

before 에 걸린 오토컨피그레이션들은 작동하지 않았습니다.

```java
@ConditionalOnBean(Clock.class)
...
public class PrometheusMetricsExportAutoConfiguration { ... }
```

`PrometheusMetricsExportAutoConfiguration` 을 실행하는 시점에는 이미 Clock(micrometerClock)이 만들어져 있어 True 입니다.

```java
...
@ConditionalOnClass(PrometheusMeterRegistry.class)
@ConditionalOnEnabledMetricsExport("prometheus")
@EnableConfigurationProperties(PrometheusProperties.class)
public class PrometheusMetricsExportAutoConfiguration { ... }
```

`PrometheusMeterRegistry.class` 는 `io.micrometer.prometheus.PrometheusMeterRegistry` 에 존재하므로 True 입니다.

`@ConditionalOnEnabledMetricsExport("prometheus")`

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ ElementType.TYPE, ElementType.METHOD })
@Documented
@Conditional(OnMetricsExportEnabledCondition.class)
public @interface ConditionalOnEnabledMetricsExport {
	String value();
}

---
class OnMetricsExportEnabledCondition extends OnEndpointElementCondition {
	protected OnMetricsExportEnabledCondition() {
		super("management.metrics.export.", ConditionalOnEnabledMetricsExport.class);
	}
}
```

짐작으로는 프로퍼티에 `management.metrics.export` 가 있어야 작동하는 것으로 보입니다.

`@EnableConfigurationProperties(PrometheusProperties.class)`

프로퍼티 객체를 쓰겠다는 뜻입니다.

최종적으로 보면 `PrometheusMetricsExportAutoConfiguration` 은 생성이 되었습니다.

```java
"prometheusConfig": {
    "aliases": [
      
    ],
    "scope": "singleton",
    "type": "org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusPropertiesConfigAdapter",
    "resource": "class path resource [org/springframework/boot/actuate/autoconfigure/metrics/export/prometheus/PrometheusMetricsExportAutoConfiguration.class]",
    "dependencies": [
      "org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusMetricsExportAutoConfiguration",
      "management.metrics.export.prometheus-org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusProperties"
    ]
  }
```
