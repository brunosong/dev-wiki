---
tags:
  - OpenTelemetry
---

# SpringBoot OpenTelemetry Resources

오픈텔레메트리 리소스를 정리했습니다. 리소스가 프로메테우스 레이블로 어떻게 바뀌는지, 원하는 레이블을 어떻게 추가하는지 다룹니다.

오픈텔레메트리 컬렉터가 수집해 프로메테우스에 저장한 메트릭 정보는 다음과 같습니다.

```
http_server_requests_seconds_sum{exception="None", exported_job="test_job", instance="otel-collector:8989", job="otel-collector", method="GET", outcome="REDIRECTION", status="304", uri="/actuator"}
```

`exception`, `exported_job` 같은 것들을 `label`이라고 부릅니다. 그라파나에서 모니터링을 구성할 때 아주 중요한 정보입니다.

스프링부트에서 오픈텔레메트리 컬렉터로 메트릭을 제공할 때는 `otlp` 프로토콜을 사용해서 `grpc` 네트워크 프로토콜을 타고 데이터를 전송합니다.

컬렉터는 `otlp`로 전송된 데이터를 받아 프로메테우스 메트릭 규격에 맞게 가공합니다. 이때 컬렉터가 알아서 레이블을 넣어 줍니다.

![[SpringBoot OpenTelemetry Resources.png]]

어떤 정보로 Label을 만드느냐면, OpenTelemetry Resource 정보를 확인해 Label을 붙입니다.

---

## 기본 사용법

```java
public class Main { 
    public static void main(String[] args) {
        // Resource 생성
        Resource resource = Resource.create(
            Attributes.of(
                ResourceAttributes.SERVICE_NAME, "my-service",
                ResourceAttributes.SERVICE_VERSION, "1.0.0",
                ResourceAttributes.HOST_NAME, "my-host"
            )
        );

        // Resource를 OpenTelemetry SDK에 적용 (예시)
        OpenTelemetrySdk sdk = OpenTelemetrySdk.builder()
            .setResource(resource)
            .build();
    }
}
```

스프링 부트를 쓰지 않고 Sdk를 직접 쓸 때는 위와 같이 하면 됩니다.

---

## 스프링부트 AutoConfiguration 사용

### 1. OpenTelemetryAutoConfiguration

```java

@Configuration
@EnableConfigurationProperties({SamplerProperties.class, OtlpExporterProperties.class, PropagationProperties.class})
public class OpenTelemetryAutoConfiguration {
	...
	@Bean
	@ConditionalOnMissingBean
	public io.opentelemetry.sdk.resources.Resource otelResource(ConfigProperties config, ObjectProvider<List<ResourceProvider>> resourceProviders) {
	    io.opentelemetry.sdk.resources.Resource resource = io.opentelemetry.sdk.resources.Resource.getDefault();
	
	    ResourceProvider resourceProvider;
	    for(Iterator var4 = ((List)resourceProviders.getIfAvailable(Collections::emptyList)).iterator(); var4.hasNext(); resource = resource.merge(resourceProvider.createResource(config))) {
	        resourceProvider = (ResourceProvider)var4.next();
	    }
	
	    return resource;
	}
	...
}
```

오픈텔레메트리 전체 AutoConfiguration에서 Resource를 활성화하는 부분입니다.

### 2. OtelResourceAutoConfiguration

```java
@Configuration
@EnableConfigurationProperties({OtelSpringResourceProperties.class, OtelResourceProperties.class})
@AutoConfigureBefore({OpenTelemetryAutoConfiguration.class})
@ConditionalOnProperty(
    prefix = "otel.springboot.resource",
    name = {"enabled"},
    matchIfMissing = true
)
public class OtelResourceAutoConfiguration {
	...
	@Bean
  public ResourceProvider otelResourceProvider(OtelSpringResourceProperties otelSpringResourceProperties, OtelResourceProperties otelResourceProperties) {
      return new SpringResourceProvider(otelSpringResourceProperties, otelResourceProperties);
  }
	...
}
```

`otel.springboot.resource` 설정이 `application.yml`에 없어도 기본적으로 활성화됩니다.

### 3. Bean 활성화 상태

```json
"sdkMeterProvider": {
  "ALIASES": [
    
  ],
  "SCOPE": "singleton",
  "TYPE": "io.opentelemetry.sdk.metrics.SdkMeterProvider",
  "RESOURCE": "class path resource [io/opentelemetry/instrumentation/spring/autoconfigure/OpenTelemetryAutoConfiguration$OpenTelemetrySdkConfig.class]",
  "DEPENDENCIES": [
    "io.opentelemetry.instrumentation.spring.autoconfigure.OpenTelemetryAutoConfiguration$OpenTelemetrySdkConfig",
    "configProperties",
    "otelResource"
  ]
}
```

`SdkMeterProvider`는 메트릭을 전달하는 Provider입니다. 여기뿐 아니라 `SdkTracerProvider`, `SdkLoggerProvider`에도 otelResource가 주입되어 쓰입니다.

---

## Request 리소스 정보

그럼 기본 리소스 정보로는 무엇을 보낼까요? 컬렉터 로그를 확인해 어떤 리소스 정보가 왔는지 보겠습니다.

```
info    MetricsExporter {"kind": "exporter", "data_type": "metrics", 
				"name": "logging", "resource metrics": 1, "metrics": 60, "data points": 103}
info    ResourceMetrics #0
Resource SchemaURL: https://opentelemetry.io/schemas/1.23.1
Resource attributes:
-> host.arch: Str(amd64)
-> host.name: Str(MY-PC)
-> os.description: Str(Windows 10 10.0)
-> os.type: Str(windows)
-> process.command_line: Str(C:\DEV\JAVA\jdk1.8.0_351\jre\bin\java.exe -XX:TieredStopAtLevel=1 -Xverify:none -Dspring.profiles.active=local -Dspring.output.ansi.enabled=always -Dcom.sun.management.jmxremote -Dspring.jmx.enabled=true -Dspring.liveBeansView.mbeanDomain -Dspring.application.admin.enabled=true -javaagent:C:\Program Files\JetBrains\IntelliJ IDEA 2022.2.3\lib\idea_rt.jar=63586:C:\Program Files\JetBrains\IntelliJ IDEA 2022.2.3\bin -Dfile.encoding=UTF-8 com.bruno.song.TestApplication)
-> process.executable.path: Str(C:\DEV\JAVA\jdk1.8.0_351\jre\bin\java.exe)
-> process.pid: Int(20520)
-> process.runtime.description: Str(Oracle Corporation Java HotSpot(TM) 64-Bit Server VM 25.351-b10)
-> process.runtime.name: Str(Java(TM) SE Runtime Environment)
-> process.runtime.version: Str(1.8.0_351-b10)
-> service.name: Str(test_job)
-> telemetry.distro.name: Str(opentelemetry-spring-boot-starter)
-> telemetry.distro.version: Str(2.1.0-alpha)
-> telemetry.sdk.language: Str(java)
-> telemetry.sdk.name: Str(opentelemetry)
-> telemetry.sdk.version: Str(1.35.0)
...
```

컬렉터가 받은 메트릭 정보 중에 리소스 관련 부분만 뽑았습니다. 변환된 부분을 보겠습니다.

- service.name → exported_job="test_job"
- job과 instance는 프로메테우스에서 레이블을 설정 해줍니다.

    ```yaml
    scrape_configs:
      - job_name: 'otel-collector'
        static_configs:
          - targets: ['otel-collector:8989']
    ```

여기서 컬렉터가 하는 일은 service.name을 exported_job으로 바꿔 주는 것입니다. 컬렉터 한 대에서 수집하다 보니 서비스가 여러 개면 구분이 되지 않기 때문에 컬렉터가 자동으로 설정해 주는 것으로 보입니다.

### Instance 레이블을 수정하려면?

여기가 핵심입니다. 스프링 애플리케이션을 쿠버네티스에 올리면 파드마다 아이디가 생깁니다. 하지만 지금 상태로는 구분할 방법이 exported_job뿐입니다. 우리는 Job 안에서 인스턴스로 파드를 구분하고 싶습니다.

그러려면 인스턴스별로 구분할 수 있는 구분자를 리소스에 넣어 주면 될 것 같습니다.

```yaml
otel:
  service:
    name: test_job
  springboot:
    resource:
      enabled: true
      attributes:
        test.label.show: BrunoSong
```

리소스 Attributes에 `test.lable.show: BrunoSong`을 추가하면 프로메테우스 레이블이 추가될 것 같아 넣어 봅니다.

### Collector log

```yaml
...
> test.label.show: Str(BrunoSong)
...
```

리소스가 컬렉터에 정상적으로 전달된 것으로 보입니다.

### 프로메테우스 메트릭

```yaml
http_server_requests_seconds_sum{...}
```

하지만 레이블은 전혀 추가되지 않습니다. 이유는 차차 확인해 보겠습니다.

### Instance로 구분할 수 있는 레이블을 추가하려면?

그나마 다행인 것은 컬렉터에 특정 리소스 값을 넣어 주면 자동으로 레이블로 변환해 준다는 점입니다.

```yaml
otel:
  service:
    name: test_job
  springboot:
    resource:
      enabled: true
      attributes:
        service.instance.id: testWasNumber
```

otlp resource는 콤마로 구분합니다. 그래서 언더바는 리소스에 추가되더라도 컬렉터가 구분해 주지 않습니다.

```yaml
...
-> service.instance.id: Str(testWasNumber)
...
```

컬렉터를 다시 보면 리소스 값이 출력되었습니다.

```yaml
http_server_requests_seconds_sum{exception="None", exported_instance="testWasNumber", exported_job="bc-study", instance="otel-collector:8989", job="otel-collector", method="GET", outcome="REDIRECTION", status="304", uri="/actuator/beans"}
```

다시 프로메테우스 메트릭을 확인해 보면 `exported_instance="testWasNumber"`가 정상적으로 추가되었습니다. 결국 컬렉터는 자기가 아는 리소스 정보를 레이블로 변환하는 로직을 가지고 있는 것입니다.

다음에는 컬렉터의 `Processor`를 정리하겠습니다. `Processor`에는 리소스를 조작하는 기능이 있어서, 그 기능으로 원하는 레이블을 만들 수 있는지 확인해 보려고 합니다.
