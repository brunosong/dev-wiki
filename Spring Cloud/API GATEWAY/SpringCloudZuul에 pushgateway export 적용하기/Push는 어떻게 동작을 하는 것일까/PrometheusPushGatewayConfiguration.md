# PrometheusPushGatewayConfiguration

```java
@Configuration(proxyBeanMethods = false)
@ConditionalOnClass(PushGateway.class)
@ConditionalOnProperty(prefix = "management.metrics.export.prometheus.pushgateway", name = "enabled")
public static class PrometheusPushGatewayConfiguration { ... }
```

`@ConditionalOnClass(PushGateway.class)` 이므로 PushGateway 클래스가 있을 때만 생성됩니다.

![[PrometheusPushGatewayConfiguration.png]]

존재하므로 True 입니다.

`@ConditionalOnProperty(prefix = "management.metrics.export.prometheus.pushgateway", name = "enabled")`

enabled 가 있으므로 True 입니다.

최종적으로 `PrometheusPushGatewayConfiguration` 은 컨피그레이션으로 등록됩니다.

```java
"org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusMetricsExportAutoConfiguration$PrometheusPushGatewayConfiguration": {
    "aliases": [
      
    ],
    "scope": "singleton",
    "type": "org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusMetricsExportAutoConfiguration$PrometheusPushGatewayConfiguration",
    "resource": null,
    "dependencies": [
      
    ]
  },
```

`PrometheusPushGatewayManager` 빈이 없기 때문에 새로 생성합니다.

```java
@Bean
@ConditionalOnMissingBean
public PrometheusPushGatewayManager prometheusPushGatewayManager(CollectorRegistry collectorRegistry,
		PrometheusProperties prometheusProperties, Environment environment) {
		PrometheusProperties.Pushgateway properties = prometheusProperties.getPushgateway();
		Duration pushRate = properties.getPushRate();
		String job = getJob(properties, environment);
		Map<String, String> groupingKey = properties.getGroupingKey();
		ShutdownOperation shutdownOperation = properties.getShutdownOperation();
		PushGateway pushGateway = initializePushGateway(properties.getBaseUrl());
		if (StringUtils.hasText(properties.getUsername())) {
			pushGateway.setConnectionFactory(
					new BasicAuthHttpConnectionFactory(properties.getUsername(), properties.getPassword()));
		}
		return new PrometheusPushGatewayManager(pushGateway, collectorRegistry, pushRate, job, groupingKey,
				shutdownOperation);
}
```

이 부분이 딱 봐도 PushGateway로 쏴주는 메소드로 보입니다.

PrometheusPushGatewayManager이 빈으로 생성되었습니다.

```java
"prometheusPushGatewayManager": {
          "aliases": [
            
          ],
          "scope": "singleton",
          "type": "org.springframework.boot.actuate.metrics.export.prometheus.PrometheusPushGatewayManager",
          "resource": "class path resource [org/springframework/boot/actuate/autoconfigure/metrics/export/prometheus/PrometheusMetricsExportAutoConfiguration$PrometheusPushGatewayConfiguration.class]",
          "dependencies": [
            "org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusMetricsExportAutoConfiguration$PrometheusPushGatewayConfiguration",
            "collectorRegistry",
            "management.metrics.export.prometheus-org.springframework.boot.actuate.autoconfigure.metrics.export.prometheus.PrometheusProperties",
            "environment"
          ]
        },
```
