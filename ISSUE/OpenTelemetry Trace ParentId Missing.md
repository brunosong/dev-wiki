---
tags:
  - OpenTelemetry
---

# OpenTelemetry Trace ParentId Missing

SpringBoot에서 오픈텔레메트리를 셋팅하던 중 Trace가 1 Depth만 보여지는 문제가 발생하였습니다. 기본적으로 Trace는 한 요청에 여러 Depth가 ParentId로 관리하게 됩니다.

오픈텔레메트리 컬렉터에 찍힌 로그부터 보겠습니다.

- CollectorLog

    ```java
    info    TracesExporter  {"kind": "exporter", "data_type": "traces", "name": "logging", "resource spans": 1, "spans": 1}
    info    ResourceSpans #0
    Resource SchemaURL: https://opentelemetry.io/schemas/1.23.1
    Resource attributes:
         -> host.arch: Str(amd64)
         -> host.name: Str(MY-PC)
         -> os.description: Str(Windows 10 10.0)
         -> os.type: Str(windows)
         -> process.command_line: Str(C:\DEV\JAVA\jdk-17\bin\java.exe -XX:TieredStopAtLevel=1 -Dspring.output.ansi.enabled=always -Dcom.sun.management.jmxremote -Dspring.jmx.enabled=true -Dspring.liveBeansView.mbeanDomain -Dspring.application.admin.enabled=true -javaagent:C:\Program Files\JetBrains\IntelliJ IDEA 2022.2.3\lib\idea_rt.jar=62169:C:\Program Files\JetBrains\IntelliJ IDEA 2022.2.3\bin -Dfile.encoding=UTF-8 com.brunosong.opentelemetryexam.OpenTelemetryApplication)
         -> process.executable.path: Str(C:\DEV\JAVA\jdk-17\bin\java.exe)
         -> process.pid: Int(23396)
         -> process.runtime.description: Str(Oracle Corporation OpenJDK 64-Bit Server VM 17+35-2724)
         -> process.runtime.name: Str(OpenJDK Runtime Environment)
         -> process.runtime.version: Str(17+35-2724)
         -> service.instance.id: Str(testInstance)
         -> service.name: Str(brunosong-dev)
         -> telemetry.distro.name: Str(opentelemetry-spring-boot-starter)
         -> telemetry.distro.version: Str(2.1.0-alpha)
         -> telemetry.sdk.language: Str(java)
         -> telemetry.sdk.name: Str(opentelemetry)
         -> telemetry.sdk.version: Str(1.34.1)
    ScopeSpans #0
    ScopeSpans SchemaURL:
    InstrumentationScope io.opentelemetry.spring-webmvc-5.3 2.1.0-alpha
    Span #0
        Trace ID       : ad3cb6a98c5661eb64cfbb1832b73b0f
        Parent ID      :
        ID             : 0b16e795adf5d376
        Name           : GET /hello
        Kind           : Server
        Start time     : 2024-10-23 02:17:24.789992 +0000 UTC
        End time       : 2024-10-23 02:17:24.8200564 +0000 UTC
        Status code    : Unset
        Status message :
    Attributes:
         -> network.protocol.version: Str(1.1)
         -> server.port: Int(8080)
         -> network.peer.port: Int(62190)
         -> http.route: Str(/hello)
         -> http.request.method: Str(GET)
         -> http.response.status_code: Int(200)
         -> url.path: Str(/hello)
         -> server.address: Str(localhost)
         -> client.address: Str(0:0:0:0:0:0:0:1)
         -> user_agent.original: Str(Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0.0.0 Safari/537.36)
         -> network.peer.address: Str(0:0:0:0:0:0:0:1)
         -> url.scheme: Str(http)
        {"kind": "exporter", "data_type": "traces", "name": "logging"}
    ```

Controller 부분만 Trace가 잡혔고 Service, Repository에서 호출된 Trace 정보가 없습니다. 위 정보는 `ScopeSpans #0`으로 Parent Id가 되는 Trace 정보입니다. 왜 하위 Trace 정보가 따라오지 않았는지 확인해 봅니다.

---

## 1. 설정

- pom.xml

    ```xml
    ...
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.7.12</version>
    </parent>
    ...
    <properties>
    	<java.version>17</java.version>
      <opentelemetry-instrumentation.version>2.1.0-alpha</opentelemetry-instrumentation.version>
    </properties>
    
    <dependencyManagement>
        <dependencies>
    			<dependency>
    			    <groupId>io.opentelemetry.instrumentation</groupId>
    			    <artifactId>opentelemetry-instrumentation-bom-alpha</artifactId>
    			    <version>${opentelemetry-instrumentation.version}</version>
    			    <type>pom</type>
    			    <scope>import</scope>
    			</dependency>
       </dependencies>
    </dependencyManagement>
    
    <dependencies>
    	<dependency>
    	    <groupId>io.opentelemetry.instrumentation</groupId>
    	    <artifactId>opentelemetry-spring-boot-starter</artifactId>
    	    <version>${opentelemetry-instrumentation.version}</version>
    	</dependency>
    </dependencies>
    ```

- application.yml

    ```yaml
    otel:
      propagators: tracecontext
      service:
        name: brunosong-dev
      exporter:
        otlp:
          traces:
            endpoint: http://localhost:4317
            protocol: grpc
          metrics:
            endpoint: http://localhost:4317
            protocol: grpc
          logs:
            protocol: grpc
            endpoint: http://localhost:4317
      instrumentation:
        annotations:
          enabled: true
        micrometer:
          enabled: true
        spring-web:
          enabled: true
      metric:
        export:
          interval: 10s
      javaagent:
        enabled: true
      metrics:
        exporter: otlp
      traces:
        exporter: otlp
        sampler:
          probability: 1.0
      logs:
        exporter: otlp
      springboot:
        resource:
          attributes:
            service.instance.id: ${HOSTNAME:testInstance}
    ```

    SpringBoot 3~ 부터는 설정이 많이 달라졌기에 2버전으로 사용하고 있습니다.

- controller, service

    ```java
    @RestController
    public class HelloController {
    
        private final HelloService helloService;
    
        @Autowired
        public HelloController(HelloService helloService) {
            this.helloService = helloService;
        }
    
        @GetMapping("/hello")
        public String hello(@RequestParam(value = "name", defaultValue = "World") String name) {
            return helloService.sayHello(name);
        }
    }
    
    @Service
    @Slf4j
    public class HelloService {
    
        public String sayHello(String name) {
            log.info("TEST");
           return "Hello, " + name + "!";
        }
    }
    ```

---

## 2. Trace 구조

Trace가 어떤 구조로 동작하는지 보겠습니다. 오픈텔레메트리 Trace는 `SdkTracerProvider`로 컬렉터에 Trace 정보를 전달합니다.

---

## 2.1 자동설정

- AutoConfiguration.import (opentelemetry-spring-boot-2.1.0-alpha.jar)

    ```java
    io.opentelemetry.instrumentation.spring.autoconfigure.OpenTelemetryAutoConfiguration
    io.opentelemetry.instrumentation.spring.autoconfigure.exporters.logging.LoggingMetricExporterAutoConfiguration
    io.opentelemetry.instrumentation.spring.autoconfigure.exporters.logging.LoggingSpanExporterAutoConfiguration
    io.opentelemetry.instrumentation.spring.autoconfigure.exporters.otlp.OtlpLogRecordExporterAutoConfiguration
    io.opentelemetry.instrumentation.spring.autoconfigure.exporters.otlp.OtlpMetricExporterAutoConfiguration
    io.opentelemetry.instrumentation.spring.autoconfigure.exporters.otlp.OtlpSpanExporterAutoConfiguration
    io.opentelemetry.instrumentation.spring.autoconfigure.exporters.zipkin.ZipkinSpanExporterAutoConfiguration
    ```

- OpenTelemetryAutoConfiguration

    ```java
    package io.opentelemetry.instrumentation.spring.autoconfigure;
    
    @Configuration
    @EnableConfigurationProperties({SamplerProperties.class, OtlpExporterProperties.class, PropagationProperties.class})
    public class OpenTelemetryAutoConfiguration {
    	...
    	  @Configuration
        @ConditionalOnMissingBean({OpenTelemetry.class})
        @ConditionalOnProperty(
            name = {"otel.sdk.disabled"},
            havingValue = "false",
            matchIfMissing = true
        )
        public static class OpenTelemetrySdkConfig {
            public OpenTelemetrySdkConfig() {
            }
    				...
    
            @Bean(destroyMethod = "")
            @ConditionalOnMissingBean
            public SdkTracerProvider sdkTracerProvider(SamplerProperties samplerProperties, 
    																						        ObjectProvider<List<SpanExporter>> spanExportersProvider, 
    																						        io.opentelemetry.sdk.resources.Resource otelResource) {
                SdkTracerProviderBuilder tracerProviderBuilder = SdkTracerProvider.builder();
                Stream var10000 = ((List)spanExportersProvider.getIfAvailable(Collections::emptyList)).stream().map((spanExporter) -> {
                    return BatchSpanProcessor.builder(spanExporter).build();
                });
                Objects.requireNonNull(tracerProviderBuilder);
                var10000.forEach(tracerProviderBuilder::addSpanProcessor);
                return tracerProviderBuilder.setResource(otelResource).setSampler(Sampler.traceIdRatioBased(samplerProperties.getProbability())).build();
            }
            ...
    		}
    }
    ```

`ObjectProvider<List<SpanExporter>> spanExportersProvider`를 보겠습니다. `ObjectProvider`는 Bean을 가져올 때 씁니다. `SpanExporter`를 구현한 Bean들을 List로 받아 여러 Exporter를 쓸 수 있게 해줍니다. 어떤 SpanExporter가 있는지 보겠습니다.

![[OpenTelemetry Trace ParentId Missing 01.png]]

Exporter가 여러 가지 있지만 여기서는 Otlp와 Grpc를 쓰기 때문에 `OtlpSpanExporterAutoConfiguration`을 보겠습니다.

- OtlpSpanExporterAutoConfiguration

    ```java
    package io.opentelemetry.instrumentation.spring.autoconfigure.exporters.otlp;
    
    @Configuration
    @AutoConfigureBefore({OpenTelemetryAutoConfiguration.class})
    @Conditional({CustomCondition.class})
    @ConditionalOnClass({OtlpGrpcSpanExporter.class})
    public class OtlpSpanExporterAutoConfiguration {
        public OtlpSpanExporterAutoConfiguration() {}
    
        @Bean(destroyMethod = "")
        @ConditionalOnMissingBean({OtlpGrpcSpanExporter.class, OtlpHttpSpanExporter.class})
        public SpanExporter otelOtlpSpanExporter(ConfigProperties configProperties) {
            return (new OtlpSpanExporterProvider()).createExporter(configProperties);
        }
    
        static final class CustomCondition implements Condition {
            CustomCondition() {}
    
            public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
                return ExporterConfigEvaluator.isExporterEnabled(context.getEnvironment(), "otel.exporter.otlp.enabled", "otel.exporter.otlp.traces.enabled", "otel.traces.exporter", "otlp", true);
            }
        }
    }
    
    ```

`@ConditionalOnMissingBean({OtlpGrpcSpanExporter.class, OtlpHttpSpanExporter.class})` 조건 때문에 `otelOtlpSpanExporter` 빈이 `SpanExporter` 타입의 빈으로 생성됩니다. 이렇게 생성된 Provider가 `ObjectProvider<List<SpanExporter>> spanExportersProvider`로 주입되고, 프로퍼티와 함께 Build되어 `SdkTracerProvider` 빈이 만들어집니다.

---

## 2.2 Provider

- OtlpSpanExporterProvider

    ```java
    public class OtlpSpanExporterProvider implements ConfigurableSpanExporterProvider, AutoConfigureListener {
        private final AtomicReference<MeterProvider> meterProviderRef = new AtomicReference(MeterProvider.noop());
        public OtlpSpanExporterProvider() {
        }
    
        public SpanExporter createExporter(ConfigProperties config) {
            String protocol = OtlpConfigUtil.getOtlpProtocol("traces", config);
            
            ...
            if (protocol.equals("http/protobuf")) {
              OtlpHttpSpanExporterBuilder builder = this.httpBuilder();
              ...
    	        return builder.build();
            } else if (protocol.equals("grpc")) {
    	        OtlpGrpcSpanExporterBuilder builder = this.grpcBuilder();
    	        ...
    	        return builder.build();
            } else {
                throw new ConfigurationException("Unsupported OTLP traces protocol: " + protocol);
            }
        }
    
        public String getName() {
            return "otlp";
        }
    
        OtlpHttpSpanExporterBuilder httpBuilder() {
            return OtlpHttpSpanExporter.builder();
        }
    
        OtlpGrpcSpanExporterBuilder grpcBuilder() {
            return OtlpGrpcSpanExporter.builder();
        }
    
        public void afterAutoConfigure(OpenTelemetrySdk sdk) {
            this.meterProviderRef.set(sdk.getMeterProvider());
        }
    }
    ```

`OtlpSpanExporterProvider`를 보면 설정값에 따라 Grpc 또는 Http Exporter를 생성합니다. 제 설정은 Grpc이므로 `OtlpGrpcSpanExporter`를 보겠습니다.

- OtlpGrpcSpanExporter

    ```java
    package io.opentelemetry.exporter.otlp.trace;
    
    @ThreadSafe
    public final class OtlpGrpcSpanExporter implements SpanExporter {
        private final GrpcExporterBuilder<TraceRequestMarshaler> builder;
        private final GrpcExporter<TraceRequestMarshaler> delegate;
    
        public static OtlpGrpcSpanExporter getDefault() {
            return builder().build();
        }
    
        public static OtlpGrpcSpanExporterBuilder builder() {
            return new OtlpGrpcSpanExporterBuilder();
        }
    
        OtlpGrpcSpanExporter(GrpcExporterBuilder<TraceRequestMarshaler> builder, GrpcExporter<TraceRequestMarshaler> delegate) {
            this.builder = builder;
            this.delegate = delegate;
        }
    
        public OtlpGrpcSpanExporterBuilder toBuilder() {
            return new OtlpGrpcSpanExporterBuilder(this.builder.copy());
        }
    
        public CompletableResultCode export(Collection<SpanData> spans) {
            TraceRequestMarshaler request = TraceRequestMarshaler.create(spans);
            return this.delegate.export(request, spans.size());
        }
    
        public CompletableResultCode flush() {
            return CompletableResultCode.ofSuccess();
        }
    
        public CompletableResultCode shutdown() {
            return this.delegate.shutdown();
        }
    
        public String toString() {
            return "OtlpGrpcSpanExporter{" + this.builder.toString(false) + "}";
        }
    }
    ```

    실제로 Export를 해주는 클래스로 보입니다.

이 Exporter가 동작하면서 Trace 정보를 만듭니다. 그걸 컬렉터로 전달하는 역할은 `OpenTelemetrySdk`가 맡습니다.

여기까지를 그림으로 나타내면 이렇습니다.

![[OpenTelemetry Trace ParentId Missing 02.png]]

---

## 2.3 Trace 정보 만들기

- TraceRequestMarshaler

    ```java
    
    package io.opentelemetry.exporter.internal.otlp.traces;
    
    public final class TraceRequestMarshaler extends MarshalerWithSize {
        private final ResourceSpansMarshaler[] resourceSpansMarshalers;
    
        public static TraceRequestMarshaler create(Collection<SpanData> spanDataList) {
            return new TraceRequestMarshaler(ResourceSpansMarshaler.create(spanDataList));
        }
    
        private TraceRequestMarshaler(ResourceSpansMarshaler[] resourceSpansMarshalers) {
            super(MarshalerUtil.sizeRepeatedMessage(ExportTraceServiceRequest.RESOURCE_SPANS, resourceSpansMarshalers));
            this.resourceSpansMarshalers = resourceSpansMarshalers;
        }
    
        public void writeTo(Serializer output) throws IOException {
            output.serializeRepeatedMessage(ExportTraceServiceRequest.RESOURCE_SPANS, this.resourceSpansMarshalers);
        }
    }
    ```

- ResourceSpansMarshaler

    ```java
    
    package io.opentelemetry.exporter.internal.otlp.traces;
    
    public final class ResourceSpansMarshaler extends MarshalerWithSize {
        private final ResourceMarshaler resourceMarshaler;
        private final byte[] schemaUrlUtf8;
        private final InstrumentationScopeSpansMarshaler[] instrumentationScopeSpansMarshalers;
    
        public static ResourceSpansMarshaler[] create(Collection<SpanData> spanDataList) {
            Map<Resource, Map<InstrumentationScopeInfo, List<SpanMarshaler>>> resourceAndScopeMap = groupByResourceAndScope(spanDataList);
            ResourceSpansMarshaler[] resourceSpansMarshalers = new ResourceSpansMarshaler[resourceAndScopeMap.size()];
            int posResource = 0;
    
            Map.Entry entry;
            InstrumentationScopeSpansMarshaler[] instrumentationScopeSpansMarshalers;
            for(Iterator var4 = resourceAndScopeMap.entrySet().iterator(); var4.hasNext(); resourceSpansMarshalers[posResource++] = new ResourceSpansMarshaler(ResourceMarshaler.create((Resource)entry.getKey()), MarshalerUtil.toBytes(((Resource)entry.getKey()).getSchemaUrl()), instrumentationScopeSpansMarshalers)) {
                entry = (Map.Entry)var4.next();
                instrumentationScopeSpansMarshalers = new InstrumentationScopeSpansMarshaler[((Map)entry.getValue()).size()];
                int posInstrumentation = 0;
    
                Map.Entry entryIs;
                for(Iterator var8 = ((Map)entry.getValue()).entrySet().iterator(); var8.hasNext(); instrumentationScopeSpansMarshalers[posInstrumentation++] = new InstrumentationScopeSpansMarshaler(InstrumentationScopeMarshaler.create((InstrumentationScopeInfo)entryIs.getKey()), MarshalerUtil.toBytes(((InstrumentationScopeInfo)entryIs.getKey()).getSchemaUrl()), (List)entryIs.getValue())) {
                    entryIs = (Map.Entry)var8.next();
                }
            }
    
            return resourceSpansMarshalers;
        }
    
    		...
        private static Map<Resource, Map<InstrumentationScopeInfo, List<SpanMarshaler>>> groupByResourceAndScope(Collection<SpanData> spanDataList) {
            return MarshalerUtil.groupByResourceAndScope(spanDataList, SpanData::getResource, SpanData::getInstrumentationScopeInfo, SpanMarshaler::create);
        }
    }
    
    ```

이 부분에서 SpanData가 생성되는 것으로 보입니다. 지금 문제가 되는 부분은 `InstrumentationScope`입니다. 다행히 이 클래스 안에 `InstrumentationScopeInfo`가 있어서, 여기를 보면 힌트를 얻을 수 있을 것 같습니다.

그전에 먼저 `MarshalerUtil.groupByResourceAndScope`를 보겠습니다.

- MarshalerUtil

    ```java
    package io.opentelemetry.exporter.internal.marshal;
    
    public final class MarshalerUtil {
        private static final int TRACE_ID_VALUE_SIZE = CodedOutputStream.computeLengthDelimitedFieldSize(TraceId.getLength() / 2);
        private static final int SPAN_ID_VALUE_SIZE = CodedOutputStream.computeLengthDelimitedFieldSize(SpanId.getLength() / 2);
        private static final boolean JSON_AVAILABLE;
        private static final byte[] EMPTY_BYTES;
    
        public static <T, U> Map<Resource, Map<InstrumentationScopeInfo, List<U>>> groupByResourceAndScope(Collection<T> dataList, 
    																																																  	   Function<T, Resource> getResource, Function<T, InstrumentationScopeInfo> getInstrumentationScope, Function<T, U> createMarshaler) {
            IdentityHashMap<Resource, Map<InstrumentationScopeInfo, List<U>>> result = new IdentityHashMap(8);
            Iterator var5 = dataList.iterator();
    
            while(var5.hasNext()) {
                T data = var5.next();
                Map<InstrumentationScopeInfo, List<U>> scopeInfoListMap = (Map)result.computeIfAbsent((Resource)getResource.apply(data), (unused) -> {
                    return new IdentityHashMap(8);
                });
                List<U> marshalerList = (List)scopeInfoListMap.computeIfAbsent((InstrumentationScopeInfo)getInstrumentationScope.apply(data), (unused) -> {
                    return new ArrayList();
                });
                marshalerList.add(createMarshaler.apply(data));
            }
    
            return result;
        }
        ...
    }
    ```

이 부분에서 Scope의 기본 정보가 만들어집니다.

![[OpenTelemetry Trace ParentId Missing 03.png]]

이제 /hello를 요청해 보겠습니다.

![[OpenTelemetry Trace ParentId Missing 04.png]]

여기에서 Span 정보가 만들어지는 것을 확인할 수 있습니다.

---

## 3. Controller는 왜 Trace에 포함될까?

여기서 의문이 생깁니다. Controller 정보는 수집되는데 Service, Repository의 Trace 정보는 왜 수집되지 않을까요?

어딘가에서 Aspect를 써서 컨트롤러나 MVC가 호출될 때 AOP를 적용하는 것이라고 가설을 세우고 접근해 보겠습니다.

- InstrumentationAnnotationsAutoConfiguration

    `@WithSpan`은 이 클래스가 등록되면서 AOP를 쓰게 됩니다. 자동으로 Aspect가 되는 이유를 알려면 이 클래스를 봐야 합니다.

    ```java
    
    package io.opentelemetry.instrumentation.spring.autoconfigure.instrumentation.annotations;
    
    import io.opentelemetry.api.OpenTelemetry;
    import io.opentelemetry.instrumentation.annotations.WithSpan;
    import org.aspectj.lang.annotation.Aspect;
    import org.springframework.boot.autoconfigure.condition.ConditionalOnBean;
    import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
    import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import org.springframework.core.DefaultParameterNameDiscoverer;
    import org.springframework.core.ParameterNameDiscoverer;
    
    @ConditionalOnBean({OpenTelemetry.class})
    @ConditionalOnClass({Aspect.class})
    @ConditionalOnProperty(
        name = {"otel.instrumentation.annotations.enabled"},
        matchIfMissing = true
    )
    @Configuration
    public class InstrumentationAnnotationsAutoConfiguration {
        private final ParameterNameDiscoverer parameterNameDiscoverer = new DefaultParameterNameDiscoverer();
    
        public InstrumentationAnnotationsAutoConfiguration() {
        }
    
        @Bean
        @ConditionalOnClass({WithSpan.class})
        InstrumentationWithSpanAspect otelInstrumentationWithSpanAspect(OpenTelemetry openTelemetry) {
            return new InstrumentationWithSpanAspect(openTelemetry, this.parameterNameDiscoverer);
        }
    }
    ```

    `InstrumentationWithSpanAspect` 클래스를 생성할 때 어떤 일이 일어나는지 보겠습니다.

InstrumentationWithSpanAspect

```java
package io.opentelemetry.instrumentation.spring.autoconfigure.instrumentation.annotations;

@Aspect
class InstrumentationWithSpanAspect extends WithSpanAspect {
    InstrumentationWithSpanAspect(OpenTelemetry openTelemetry, ParameterNameDiscoverer parameterNameDiscoverer) {
        super(openTelemetry, parameterNameDiscoverer, new JoinPointRequest.InstrumentationAnnotationFactory(), new WithSpanAspectParameterAttributeNamesExtractor.InstrumentationAnnotationAttributeNameSupplier());
    }

    @Around("@annotation(io.opentelemetry.instrumentation.annotations.WithSpan)")
    public Object traceMethod(ProceedingJoinPoint pjp) throws Throwable {
        return super.traceMethod(pjp);
    }
}
```

WithSpanAspect

```java

package io.opentelemetry.instrumentation.spring.autoconfigure.instrumentation.annotations;

import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.context.Context;
import io.opentelemetry.context.Scope;
import io.opentelemetry.instrumentation.api.annotation.support.MethodSpanAttributesExtractor;
import io.opentelemetry.instrumentation.api.annotation.support.ParameterAttributeNamesExtractor;
import io.opentelemetry.instrumentation.api.annotation.support.async.AsyncOperationEndSupport;
import io.opentelemetry.instrumentation.api.incubator.semconv.code.CodeAttributesExtractor;
import io.opentelemetry.instrumentation.api.instrumenter.Instrumenter;
import org.aspectj.lang.ProceedingJoinPoint;
import org.springframework.core.ParameterNameDiscoverer;

abstract class WithSpanAspect {
    private static final String INSTRUMENTATION_NAME = "io.opentelemetry.spring-boot-autoconfigure";
    private final Instrumenter<JoinPointRequest, Object> instrumenter;
    private final JoinPointRequest.Factory requestFactory;

    WithSpanAspect(OpenTelemetry openTelemetry, ParameterNameDiscoverer parameterNameDiscoverer, JoinPointRequest.Factory requestFactory, WithSpanAspectParameterAttributeNamesExtractor.SpanAttributeNameSupplier spanAttributeNameSupplier) {
        ParameterAttributeNamesExtractor parameterAttributeNamesExtractor = new WithSpanAspectParameterAttributeNamesExtractor(parameterNameDiscoverer, spanAttributeNameSupplier);
        this.instrumenter = Instrumenter.builder(openTelemetry, "io.opentelemetry.spring-boot-autoconfigure", JoinPointRequest::spanName)
														        .addAttributesExtractor(CodeAttributesExtractor.create(JointPointCodeAttributesExtractor.INSTANCE))
														        .addAttributesExtractor(MethodSpanAttributesExtractor
														        .create(JoinPointRequest::method, parameterAttributeNamesExtractor, JoinPointRequest::args))
														        .buildInstrumenter(JoinPointRequest::spanKind);
        this.requestFactory = requestFactory;
    }

    public Object traceMethod(ProceedingJoinPoint pjp) throws Throwable {
        JoinPointRequest request = this.requestFactory.create(pjp);
        Context parentContext = Context.current();
        if (!this.instrumenter.shouldStart(parentContext, request)) {
            return pjp.proceed();
        } else {
            Context context = this.instrumenter.start(parentContext, request);
            AsyncOperationEndSupport<JoinPointRequest, Object> asyncOperationEndSupport = AsyncOperationEndSupport.create(this.instrumenter, Object.class, request.method().getReturnType());

            try {
                Scope ignored = context.makeCurrent();

                Object var8;
                try {
                    Object response = pjp.proceed();
                    var8 = asyncOperationEndSupport.asyncEnd(context, request, response, (Throwable)null);
                } catch (Throwable var10) {
                    if (ignored != null) {
                        try {
                            ignored.close();
                        } catch (Throwable var9) {
                            var10.addSuppressed(var9);
                        }
                    }

                    throw var10;
                }

                if (ignored != null) {
                    ignored.close();
                }

                return var8;
            } catch (Throwable var11) {
                asyncOperationEndSupport.asyncEnd(context, request, (Object)null, var11);
                throw var11;
            }
        }
    }
}

```

이 클래스에서 가장 중요한 역할은 `Instrumenter.builder`가 아래 패키지를 등록시켜 준다는 것입니다.

![[OpenTelemetry Trace ParentId Missing 05.png]]

MVC가 SPAN으로 Aspect가 된 이유가 이것입니다.

![[OpenTelemetry Trace ParentId Missing 06.png]]

`InstrumentationScope io.opentelemetry.spring-webmvc-5.3 2.1.0-alpha`

그래서 무엇이 쓰였는지가 이렇게 표시된 것입니다. 등록이 어떻게 되는지 알았습니다. RestTemplate도 쓰이면 Aspect가 걸리도록 설정되어 있었으니 시도해 보겠습니다.

```java
@Service
@Slf4j
public class HelloService {

    @Autowired
    private RestTemplate restTemplate;

    public String sayHello(String name) {
        String url = "http://localhost:8080/property";
        log.info(restTemplate.getForObject(url, String.class));
       return "Hello, " + name + "!";
    }
}
```

```java
ScopeSpans #0
ScopeSpans SchemaURL:
InstrumentationScope io.opentelemetry.spring-webmvc-5.3 2.1.0-alpha
Span #0
    Trace ID       : c592d236c1b366c96881fb7246c19948
    Parent ID      : c3477af8599e9672
    ID             : 1229ba9a59e12a2e
    Name           : GET
    Kind           : Server
    Start time     : 2024-10-23 07:16:00.4447483 +0000 UTC
    End time       : 2024-10-23 07:16:00.458349 +0000 UTC
    Status code    : Unset
    Status message :
Attributes:
     -> url.scheme: Str(http)
     -> http.request.method: Str(GET)
     -> server.port: Int(8080)
     -> network.protocol.version: Str(1.1)
     -> network.peer.port: Int(60497)
     -> network.peer.address: Str(127.0.0.1)
     -> server.address: Str(localhost)
     -> client.address: Str(127.0.0.1)
     -> user_agent.original: Str(Java/17)
     -> url.path: Str(/property)
     -> http.response.status_code: Int(200)
Span #1
    Trace ID       : c592d236c1b366c96881fb7246c19948
    Parent ID      :
    ID             : 15aacd71db981858
    Name           : GET
    Kind           : Server
    Start time     : 2024-10-23 07:16:00.40679 +0000 UTC
    End time       : 2024-10-23 07:16:00.4629787 +0000 UTC
    Status code    : Unset
    Status message :
Attributes:
     -> url.scheme: Str(http)
     -> http.request.method: Str(GET)
     -> server.port: Int(8080)
     -> network.protocol.version: Str(1.1)
     -> network.peer.port: Int(60495)
     -> network.peer.address: Str(0:0:0:0:0:0:0:1)
     -> server.address: Str(localhost)
     -> client.address: Str(0:0:0:0:0:0:0:1)
     -> user_agent.original: Str(Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/129.0.0.0 Safari/537.36)
     -> url.path: Str(/hello)
     -> http.response.status_code: Int(200)
ScopeSpans #1
ScopeSpans SchemaURL:
InstrumentationScope io.opentelemetry.spring-web-3.1 2.1.0-alpha
Span #0
    Trace ID       : c592d236c1b366c96881fb7246c19948
    Parent ID      : 15aacd71db981858
    ID             : c3477af8599e9672
    Name           : GET
    Kind           : Client
    Start time     : 2024-10-23 07:16:00.4392828 +0000 UTC
    End time       : 2024-10-23 07:16:00.4600503 +0000 UTC
    Status code    : Unset
    Status message :
Attributes:
     -> url.full: Str(http://localhost:8080/property)
     -> http.request.method: Str(GET)
     -> server.port: Int(8080)
     -> server.address: Str(localhost)
     -> http.response.status_code: Int(200)
    {"kind": "exporter", "data_type": "traces", "name": "logging"}
```

드디어 ParentID가 만들어졌습니다. 무엇이 문제인지 감이 잡혔습니다.

- SpringWebMvc5InstrumentationAutoConfiguration

    ```java
    package io.opentelemetry.instrumentation.spring.autoconfigure.instrumentation.webmvc;
    
    import io.opentelemetry.api.OpenTelemetry;
    import io.opentelemetry.instrumentation.spring.webmvc.v5_3.SpringWebMvcTelemetry;
    import javax.servlet.Filter;
    import org.springframework.boot.autoconfigure.condition.ConditionalOnBean;
    import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
    import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import org.springframework.web.filter.OncePerRequestFilter;
    import org.springframework.web.servlet.DispatcherServlet;
    
    @ConditionalOnBean({OpenTelemetry.class})
    @ConditionalOnClass({Filter.class, OncePerRequestFilter.class, DispatcherServlet.class})
    @ConditionalOnProperty(
        name = {"otel.instrumentation.spring-webmvc.enabled"},
        matchIfMissing = true
    )
    @Configuration
    public class SpringWebMvc5InstrumentationAutoConfiguration {
        public SpringWebMvc5InstrumentationAutoConfiguration() {
        }
    
        @Bean
        Filter otelWebMvcFilter(OpenTelemetry openTelemetry) {
            return SpringWebMvcTelemetry.create(openTelemetry).createServletFilter();
        }
    }
    ```
