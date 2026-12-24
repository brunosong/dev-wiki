# Spring-Cloud-Gateway OpenTelemetry Export metrics Not working

SCG에서 오픈텔레메트리로 prometheus에 메트릭을 전달하려는데 반응이 없는 이슈를 정리했습니다.

```yaml
DEBUG i.o.s.m.export.PeriodicMetricReader - No metric data to export - skipping export.
```

---

## 1. 설정

- application.yml

    ```yaml
    management:
      export:
        prometheus:
          enabled: true
      endpoints:
        web:
          exposure:
            include: "*"
      metrics:
        export:
          prometheus:
            enabled: true
    
    otel:
      service:
        name: brunosong-dev
      exporter:
        otlp:
          protocol: grpc
          endpoint: http://localhost:4317
      instrumentation:
        micrometer:
          enabled: true
      metric:
        export:
          interval: 10s
      metrics:
        exporter: otlp
      traces:
        exporter: none
      logs:
        exporter: none
      springboot:
        resource:
          enabled: true
          attributes:
            service.instance.id: ${HOSTNAME:gatewayTestInstance}
    ```

- pom.xml

    ```xml
    <properties>
      <java.version>1.8</java.version>
      <spring-cloud.version>2021.0.8</spring-cloud.version>
      <opentelemetry.version>1.35.0</opentelemetry.version>
      <opentelemetry-instrumentation.version>2.1.0-alpha</opentelemetry-instrumentation.version>
    </properties>
    
    <dependencies>
    		<dependency>
             <groupId>org.springframework.boot</groupId>
             <artifactId>spring-boot-starter-actuator</artifactId>
          </dependency>
          <dependency>
             <groupId>org.springframework.cloud</groupId>
             <artifactId>spring-cloud-starter-gateway</artifactId>
          </dependency>
          <dependency>
             <groupId>org.springframework.boot</groupId>
             <artifactId>spring-boot-starter-test</artifactId>
             <scope>test</scope>
          </dependency>
          <dependency>
             <groupId>io.micrometer</groupId>
             <artifactId>micrometer-registry-prometheus</artifactId>
             <version>1.10.6</version>
          </dependency>
          <dependency>
             <groupId>io.opentelemetry.instrumentation</groupId>
             <artifactId>opentelemetry-spring-boot-starter</artifactId>
             <version>${opentelemetry-instrumentation.version}</version>
          </dependency>
    </dependencies>
    
    <dependencyManagement>
    	  <dependencies>
    	     <dependency>
    	        <groupId>org.springframework.cloud</groupId>
    	        <artifactId>spring-cloud-dependencies</artifactId>
    	        <version>${spring-cloud.version}</version>
    	        <type>pom</type>
    	        <scope>import</scope>
    	     </dependency>
    	     <dependency>
    	        <groupId>io.opentelemetry</groupId>
    	        <artifactId>opentelemetry-bom</artifactId>
    	        <version>${opentelemetry.version}</version>
    	        <type>pom</type>
    	        <scope>import</scope>
    	     </dependency>
    	     <dependency>
    	        <groupId>io.opentelemetry.instrumentation</groupId>
    	        <artifactId>opentelemetry-instrumentation-bom-alpha</artifactId>
    	        <version>${opentelemetry-instrumentation.version}</version>
    	        <type>pom</type>
    	        <scope>import</scope>
    	     </dependency>
    	  </dependencies>
    </dependencyManagement>
    ```

Spring MVC에서는 위와 같이 설정하면 메트릭을 정상적으로 수집합니다. 하지만 SCG에서는 `DEBUG i.o.s.m.export.PeriodicMetricReader - No metric data to export - skipping export.` 로그를 내면서 메트릭을 수집하지 못합니다.

---

## 2. Actuator

SCG는 MVC가 아니라 Webflux를 쓰기 때문에 프로메테우스에 메트릭이 수집되지 않은 게 아닐까 생각할 수 있습니다. 하지만 micrometer는 SCG의 요청 메트릭을 잘 수집하고 있습니다.

```xml
spring_cloud_gateway_requests_seconds_count{httpMethod="GET",httpStatusCode="500",outcome="SERVER_ERROR",routeId="study-new",routeUri="http://localhost:7503",status="INTERNAL_SERVER_ERROR",} 1.0
spring_cloud_gateway_requests_seconds_sum{httpMethod="GET",httpStatusCode="500",outcome="SERVER_ERROR",routeId="study-new",routeUri="http://localhost:7503",status="INTERNAL_SERVER_ERROR",} 2.1712868
# HELP spring_cloud_gateway_requests_seconds_max  
spring_cloud_gateway_requests_seconds_max{httpMethod="GET",httpStatusCode="500",outcome="SERVER_ERROR",routeId="study-new",routeUri="http://localhost:7503",status="INTERNAL_SERVER_ERROR",} 2.1712868
```

---

## 3. OpenTelemetry Metric 수집방식

오픈텔레메트리가 마이크로미터의 메트릭을 어떻게 수집하는지 확인해 보겠습니다. 또 `OpenTelemetryAutoConfiguration`을 봅니다.

- OpenTelemetryAutoConfiguration

    ```java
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
    ...
    ```

Metric을 담당하는 sdkMeterProvider를 봅니다. Trace와 똑같이 `ObjectProvider<List<MetricExporter>> metricExportersProvider`로 메트릭을 수집하는 도구들을 주입받습니다.

`createPeriodicMetricReader()`에서 메트릭을 export하는 주기를 설정할 수 있습니다. 그다음 `PeriodicMetricReaderBuilder`로 `PeriodicMetricReader`를 생성합니다.

- PeriodicMetricReaderBuilder

    ```java
    
    private volatile CollectionRegistration collectionRegistration = CollectionRegistration.noop();
    ...
    public PeriodicMetricReader build() {
        ScheduledExecutorService executor = this.executor;
        if (executor == null) {
            executor = Executors.newScheduledThreadPool(1, new DaemonThreadFactory("PeriodicMetricReader"));
        }
    
        return new PeriodicMetricReader(this.metricExporter, this.intervalNanos, executor);
    }
    ...
    ```

`metricExporter`를 주입받아 `PeriodicMetricReader`를 만듭니다. 이게 처음에 오류를 뱉었던 클래스입니다. 오류가 어디서 났는지 보겠습니다.

- PeriodicMetricReaderBuilder.Scheduled

    ```java
    private final class Scheduled implements Runnable {
          private final AtomicBoolean exportAvailable;
    
          private Scheduled() {
              this.exportAvailable = new AtomicBoolean(true);
          }
    
          public void run() {
              this.doRun();
          }
    
          CompletableResultCode doRun() {
              CompletableResultCode flushResult = new CompletableResultCode();
              if (this.exportAvailable.compareAndSet(true, false)) {
                  try {
                      Collection<MetricData> metricData = 
                        PeriodicMetricReader.this.collectionRegistration.collectAllMetrics();
                      if (metricData.isEmpty()) {
                          PeriodicMetricReader.logger.log(Level.FINE, "No metric data to export - skipping export.");
                          flushResult.succeed();
                          this.exportAvailable.set(true);
                      } 
                      ...  
    	        }
          CompletableResultCode shutdown() {
              return PeriodicMetricReader.this.exporter.shutdown();
          }
    }
    ```

`metricData.isEmpty()`면 위와 같은 로그를 냅니다. SpringMVC에서는 마이크로미터로 메트릭을 가져왔는데 webflux에서는 왜 안 되는지 봐야겠습니다.

`PeriodicMetricReader.this.collectionRegistration.collectAllMetrics()`에서 메트릭 정보를 가져오는 것으로 보입니다.

- CollectionRegistration

    ```java
    public interface CollectionRegistration {
        static CollectionRegistration noop() {
            return new CollectionRegistration() {
            };
        }
    
        default Collection<MetricData> collectAllMetrics() {
            return Collections.emptyList();
        }
    }
    ```

`CollectionRegistration`은 인터페이스입니다. 실제 구현체는 `SdkMeterProvider.SdkCollectionRegistration`입니다.

- SdkMeterProvider.SdkCollectionRegistration

    ```java
    private static class SdkCollectionRegistration implements CollectionRegistration {
        private final List<MetricProducer> metricProducers;
        private final MeterProviderSharedState sharedState;
    
        private SdkCollectionRegistration(List<MetricProducer> metricProducers, MeterProviderSharedState sharedState) {
            this.metricProducers = metricProducers;
            this.sharedState = sharedState;
        }
    
        public Collection<MetricData> collectAllMetrics() {
            if (this.metricProducers.isEmpty()) {
                return Collections.emptyList();
            } else {
                Resource resource = this.sharedState.getResource();
                if (this.metricProducers.size() == 1) {
                    return ((MetricProducer)this.metricProducers.get(0)).produce(resource);
                } else {
                    List<MetricData> metricData = new ArrayList();
                    Iterator var3 = this.metricProducers.iterator();
    
                    while(var3.hasNext()) {
                        MetricProducer metricProducer = (MetricProducer)var3.next();
                        metricData.addAll(metricProducer.produce(resource));
                    }
    
                    return Collections.unmodifiableList(metricData);
                }
            }
        }
    }
    ```

![[Spring-Cloud-Gateway OpenTelemetry Export metrics Not working 01.png]]

디버그를 찍어 보면 `MetricProducer`는 `SdkMeterProvider.LeasedMetricProducer`입니다. 이 `MetricProducer`가 데이터를 수집해 줘야 하는데 계속 데이터가 없다고 나옵니다.

- SdkMeterProvider.LeasedMetricProducer

    ```java
    private static class LeasedMetricProducer implements MetricProducer {
        private final ComponentRegistry<SdkMeter> registry;
        private final MeterProviderSharedState sharedState;
        private final RegisteredReader registeredReader;
    
        LeasedMetricProducer(ComponentRegistry<SdkMeter> registry, MeterProviderSharedState sharedState, RegisteredReader registeredReader) {
            this.registry = registry;
            this.sharedState = sharedState;
            this.registeredReader = registeredReader;
        }
    
        public Collection<MetricData> produce(Resource unused) {
            Collection<SdkMeter> meters = this.registry.getComponents();
            List<MetricData> result = new ArrayList();
            long collectTime = this.sharedState.getClock().now();
            Iterator var6 = meters.iterator();
    
            while(var6.hasNext()) {
                SdkMeter meter = (SdkMeter)var6.next();
                result.addAll(meter.collectAll(this.registeredReader, collectTime));
            }
    
            this.registeredReader.setLastCollectEpochNanos(collectTime);
            return Collections.unmodifiableCollection(result);
        }
    }
    ```

exporter에 정해진 주기에 맞춰 produce()가 실행됩니다. 하지만 registry에서 가져온 meters에는 아무 값도 없습니다.

![[Spring-Cloud-Gateway OpenTelemetry Export metrics Not working 02.png]]

레지스트리를 등록하는 로직은 이렇습니다.

```java
this.registry = new ComponentRegistry((instrumentationLibraryInfo) -> {
    return new SdkMeter(this.sharedState, instrumentationLibraryInfo, this.registeredReaders);
});
```

여기까지 파고들면 너무 길어지니 본론으로 들어가겠습니다.

---

## 4. MicrometerBridgeAutoConfiguration

앞의 내용은 이 브릿지와 어떻게 연결되는지 확인하려던 것이었습니다. 이 클래스가 있어야 마이크로미터의 메트릭을 읽어 export합니다. 그런데 어떤 이유에서인지 이 클래스가 생성되지 않습니다.

- MicrometerBridgeAutoConfiguration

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
        MeterRegistry MicrometerBridgeAutoConfiguration (OpenTelemetry openTelemetry, Clock micrometerClock) {
            return OpenTelemetryMeterRegistry.builder(openTelemetry).setClock(micrometerClock).build();
        }
    }
    ```

자동 설정 로그를 보겠습니다.

```yaml
 MicrometerBridgeAutoConfiguration:
      Did not match:
         - @ConditionalOnBean (types: io.micrometer.core.instrument.Clock,io.opentelemetry.api.OpenTelemetry; SearchStrategy: all) did not find any beans of type io.opentelemetry.api.OpenTelemetry (OnBeanCondition)
      Matched:
         - @ConditionalOnClass found required class 'io.micrometer.core.instrument.MeterRegistry' (OnClassCondition)
         - @ConditionalOnProperty (otel.instrumentation.micrometer.enabled) matched (OnPropertyCondition)
```

의외로 `OpenTelemetry` 빈이 생성되지 않아 생긴 문제였습니다. 빈을 찾아보겠습니다.

```java
"openTelemetry": {
  "aliases": [
    
  ],
  "scope": "singleton",
  "type": "io.opentelemetry.sdk.OpenTelemetrySdk",
  "resource": "class path resource [io/opentelemetry/instrumentation/spring/autoconfigure/OpenTelemetryAutoConfiguration$OpenTelemetrySdkConfig.class]",
  "dependencies": [
    "io.opentelemetry.instrumentation.spring.autoconfigure.OpenTelemetryAutoConfiguration$OpenTelemetrySdkConfig",
    "sdkTracerProvider",
    "sdkMeterProvider",
    "sdkLoggerProvider"
  ]
},
```

이미 등록되어 있는데 찾지 못하는 걸 보니 타이밍 문제로 보입니다. 오픈텔레메트리 AutoConfiguration을 보겠습니다.

- org.springframework.boot.autoconfigure.AutoConfiguration.imports

    ```
    io.opentelemetry.instrumentation.spring.autoconfigure.OpenTelemetryAutoConfiguration
    ...
    io.opentelemetry.instrumentation.spring.autoconfigure.instrumentation.micrometer.MicrometerBridgeAutoConfiguration
    ```

순서로 봐도 OpenTelemetryAutoConfiguration이 먼저입니다.

아래는 gateway 쪽 정보인데, MetricsEndpointAutoConfiguration이 prometheusMeterRegistry 하나만 가지고 있습니다.

```
"metricsEndpoint": {
    "aliases": [
      
    ],
    "scope": "singleton",
    "type": "org.springframework.boot.actuate.metrics.MetricsEndpoint",
    "resource": "class path resource [org/springframework/boot/actuate/autoconfigure/metrics/MetricsEndpointAutoConfiguration.class]",
    "dependencies": [
      "org.springframework.boot.actuate.autoconfigure.metrics.MetricsEndpointAutoConfiguration",
      "prometheusMeterRegistry"
    ]
  },
```

반면 SpringMVC에서는 여러 meterRegistry를 담은 compositeMeterRegistry가 등록되어 있습니다.

```
"metricsEndpoint": {
    "aliases": [
      
    ],
    "scope": "singleton",
    "type": "org.springframework.boot.actuate.metrics.MetricsEndpoint",
    "resource": "class path resource [org/springframework/boot/actuate/autoconfigure/metrics/MetricsEndpointAutoConfiguration.class]",
    "dependencies": [
      "org.springframework.boot.actuate.autoconfigure.metrics.MetricsEndpointAutoConfiguration",
      "compositeMeterRegistry"
    ]
  },
```

---

## 5. 해결

그럼 `MeterRegistry otelMeterRegistry`를 강제로 등록해 주겠습니다.

```xml
<dependency>
	<groupId>io.opentelemetry.instrumentation</groupId>
	<artifactId>opentelemetry-spring-boot-starter</artifactId>
	<version>${opentelemetry-instrumentation.version}</version>
</dependency>

<dependency>
	<groupId>io.opentelemetry.instrumentation</groupId>
	<artifactId>opentelemetry-micrometer-1.5</artifactId>
</dependency>
```

`opentelemetry-spring-boot-starter`만 등록하면 어쩐 일인지 인텔리제이가 클래스를 찾지 못합니다. 그래서 다시 정의해 줍니다.

openTelemetry 빈이 있어야 실행되도록 바꿨습니다.

```java
@Configuration
public class OtelConfig {

    @Bean
    @DependsOn("openTelemetry")
    MeterRegistry otelMeterRegistry(OpenTelemetry openTelemetry, Clock micrometerClock) {
        return OpenTelemetryMeterRegistry.builder(openTelemetry).setClock(micrometerClock).build();
    }

}
```

다시 기동하면 메트릭을 컬렉터로 정상적으로 보냅니다.

```
2024-10-30 17:04:10 Metric #29
2024-10-30 17:04:10 Descriptor:
2024-10-30 17:04:10      -> Name: application.started.time
2024-10-30 17:04:10      -> Description: Time taken (ms) to start the application
2024-10-30 17:04:10      -> Unit: seconds
2024-10-30 17:04:10      -> DataType: Gauge
2024-10-30 17:04:10 NumberDataPoints #0
2024-10-30 17:04:10 Data point attributes:
2024-10-30 17:04:10      -> main.application.class: Str(com.example.gateway.GatewayApplication)
2024-10-30 17:04:10 StartTimestamp: 2024-10-30 07:58:40.346 +0000 UTC
2024-10-30 17:04:10 Timestamp: 2024-10-30 08:04:10.365 +0000 UTC
2024-10-30 17:04:10 Value: 11.553000
2024-10-30 17:04:10 Metric #30
2024-10-30 17:04:10 Descriptor:
2024-10-30 17:04:10      -> Name: spring.cloud.gateway.routes.count
2024-10-30 17:04:10      -> DataType: Gauge
2024-10-30 17:04:10 NumberDataPoints #0
2024-10-30 17:04:10 Value: 12.000000
2024-10-30 17:04:10 Metric #31
2024-10-30 17:04:10 Descriptor:
2024-10-30 17:04:10      -> Name: system.cpu.count
2024-10-30 17:04:10      -> Description: The number of processors available to the Java virtual machine
2024-10-30 17:04:10      -> DataType: Gauge
2024-10-30 17:04:10 NumberDataPoints #0
2024-10-30 17:04:10 Value: 16.000000
```

이렇게 SpringGateway에서 오픈텔레메트리로 메트릭을 보내는 문제를 해결했습니다.

어떤 빈들이 엮여서 순서 문제가 생겼는지 더 자세히 보고 싶지만, 다른 할 일이 많아 시간이 되면 다음에 정리하겠습니다.
