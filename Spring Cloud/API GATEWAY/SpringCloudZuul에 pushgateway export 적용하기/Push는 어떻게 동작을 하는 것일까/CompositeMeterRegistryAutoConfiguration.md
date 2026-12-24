# CompositeMeterRegistryAutoConfiguration

## `CompositeMeterRegistryAutoConfiguration.class`

```java
@AutoConfiguration
@Import({ NoOpMeterRegistryConfiguration.class, CompositeMeterRegistryConfiguration.class })
@ConditionalOnClass(CompositeMeterRegistry.class)
public class CompositeMeterRegistryAutoConfiguration {

}
```

`NoOpMeterRegistryConfiguration.class`, `CompositeMeterRegistryConfiguration.class` 이 두 설정 파일을 임포트하고 `CompositeMeterRegistry.class` 가 존재해야 합니다.

- `package io.micrometer.core.instrument.composite.CompositeMeterRegistry`
- spring-boot-starter-actuator에 포함됩니다.

    ![[CompositeMeterRegistryAutoConfiguration.png]]

- CompositeMeterRegistry 클래스가 있으므로 AutoConfiguration 은 동작합니다.

---

## `NoOpMeterRegistryConfiguration.class`

```java
@Configuration(proxyBeanMethods = false)
@ConditionalOnBean(Clock.class)
@ConditionalOnMissingBean(MeterRegistry.class)
class NoOpMeterRegistryConfiguration {

   @Bean
   CompositeMeterRegistry noOpMeterRegistry(Clock clock) {
      return new CompositeMeterRegistry(clock);
   }

}
```

`@ConditionalOnBean(Clock.class)` 는 Clock 인터페이스의 구현체 Bean이 있어야 한다는 뜻입니다.

`@ConditionalOnMissingBean(MeterRegistry.class)` 는 `MeterRegistry` 스프링 빈이 이미 정의돼 있으면 쓰지 않는다는 뜻입니다. 이미 있는 빈을 그대로 씁니다.

- Clock.class 는 이미 어딘가에 정의돼 있어서 `@ConditionalOnBean` 은 True 로 보입니다.

    ```java
    "micrometerClock": {
      "aliases": [
        
      ],
      "scope": "singleton",
      "type": "io.micrometer.core.instrument.Clock$1",
      "resource": "class path resource [org/springframework/boot/actuate/autoconfigure/metrics/MetricsAutoConfiguration.class]",
      "dependencies": [
        "org.springframework.boot.actuate.autoconfigure.metrics.MetricsAutoConfiguration"
      ]
    }
    ```

- MeterRegistry.class는 이미 어딘가에서 정의가 되어 있어 `@ConditionalOnMissingBean` 으로 인해서 NoOpMeterRegistryConfiguration은 작동하지 않습니다.

    ```java
    prometheusMeterRegistry": {
        "aliases": [
          
        ],
        "scope": "singleton",
        "type": "io.micrometer.prometheus.PrometheusMeterRegistry",
        "resource": "class path resource [org/springframework/boot/actuate/autoconfigure/metrics/export/prometheus/PrometheusMetricsExportAutoConfiguration.class]",
        "dependencies": [
          "org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusMetricsExportAutoConfiguration",
          "prometheusConfig",
          "collectorRegistry",
          "micrometerClock"
        ]
      },
    ```

- NoOpMeterRegistryConfiguration 빈은 존재하지 않습니다.

---

## `CompositeMeterRegistryConfiguration.class`

```java
@Configuration(proxyBeanMethods = false)
@Conditional(MultipleNonPrimaryMeterRegistriesCondition.class)
class CompositeMeterRegistryConfiguration {

   @Bean
   @Primary
   AutoConfiguredCompositeMeterRegistry compositeMeterRegistry(Clock clock, List<MeterRegistry> registries) {
      return new AutoConfiguredCompositeMeterRegistry(clock, registries);
   }
	 ...

	}

}
```

- MultipleNonPrimaryMeterRegistriesCondition 조건으로 생성 여부를 판단합니다.
- `CompositeMeterRegistryConfiguration`은 생성이 되지 않았습니다.
