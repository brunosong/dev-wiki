---
tags:
  - Prometheus
---

# SpringBoot Actuator Prometheus 동작 방식 알아보기

Springboot에서 모니터링은 actuator를 많이 씁니다. 여기에 프로메테우스가 가져갈 수 있는 메트릭을 export하는 기능까지 제공합니다. 실제로 메트릭은 마이크로미터가 만들어 가지고 있고, 프로메테우스 라이브러리가 그 메트릭을 가져다 씁니다. 그 부분을 실제 소스로 확인했습니다.

---

## 1. Actuator Autoconfiguration

Actuator 자동 설정을 보겠습니다. 두 종류가 있습니다.

- org.springframework.boot.actuate.autoconfigure.web.ManagementContextConfiguration.imports

    ```
    org.springframework.boot.actuate.autoconfigure.endpoint.web.ServletEndpointManagementContextConfiguration
    org.springframework.boot.actuate.autoconfigure.endpoint.web.reactive.WebFluxEndpointManagementContextConfiguration
    org.springframework.boot.actuate.autoconfigure.endpoint.web.servlet.WebMvcEndpointManagementContextConfiguration
    org.springframework.boot.actuate.autoconfigure.endpoint.web.jersey.JerseyWebEndpointManagementContextConfiguration
    org.springframework.boot.actuate.autoconfigure.security.servlet.SecurityRequestMatchersManagementContextConfiguration
    org.springframework.boot.actuate.autoconfigure.web.jersey.JerseySameManagementContextConfiguration
    org.springframework.boot.actuate.autoconfigure.web.jersey.JerseyChildManagementContextConfiguration
    org.springframework.boot.actuate.autoconfigure.web.reactive.ReactiveManagementChildContextConfiguration
    org.springframework.boot.actuate.autoconfigure.web.servlet.ServletManagementChildContextConfiguration
    org.springframework.boot.actuate.autoconfigure.web.servlet.WebMvcEndpointChildContextConfiguration
    ```

- org.springframework.boot.autoconfigure.AutoConfiguration.imports

    ```
    ...
    org.springframework.boot.actuate.autoconfigure.endpoint.EndpointAutoConfiguration
    org.springframework.boot.actuate.autoconfigure.endpoint.jmx.JmxEndpointAutoConfiguration
    org.springframework.boot.actuate.autoconfigure.endpoint.web.WebEndpointAutoConfiguration
    ...
    ```

양이 너무 많아 필요한 부분만 표시했습니다.

먼저 Endpoint가 어떻게 자동 등록되는지 보겠습니다.

- EndpointAutoConfiguration

    ```java
    
    package org.springframework.boot.actuate.autoconfigure.endpoint;
    ...
    
    @AutoConfiguration
    public class EndpointAutoConfiguration {
        public EndpointAutoConfiguration() {
        }
    
        @Bean
        @ConditionalOnMissingBean
        public ParameterValueMapper endpointOperationParameterMapper(@EndpointConverter ObjectProvider<Converter<?, ?>> converters, @EndpointConverter ObjectProvider<GenericConverter> genericConverters) {
            ConversionService conversionService = this.createConversionService((List)converters.orderedStream().collect(Collectors.toList()), (List)genericConverters.orderedStream().collect(Collectors.toList()));
            return new ConversionServiceParameterValueMapper(conversionService);
        }
    
        private ConversionService createConversionService(List<Converter<?, ?>> converters, List<GenericConverter> genericConverters) {
            if (genericConverters.isEmpty() && converters.isEmpty()) {
                return ApplicationConversionService.getSharedInstance();
            } else {
                ApplicationConversionService conversionService = new ApplicationConversionService();
                converters.forEach(conversionService::addConverter);
                genericConverters.forEach(conversionService::addConverter);
                return conversionService;
            }
        }
    
        @Bean
        @ConditionalOnMissingBean
        public CachingOperationInvokerAdvisor endpointCachingOperationInvokerAdvisor(Environment environment) {
            return new CachingOperationInvokerAdvisor(new EndpointIdTimeToLivePropertyFunction(environment));
        }
    }
    
    ```

`@EndpointConverter` 어노테이션이 달려 있고 `GenericConverter`를 구현한 클래스를 주입받고 있습니다. 아무 설정 없이 서버를 띄우면 `if (genericConverters.isEmpty() && converters.isEmpty())`에 걸립니다. 그러면서 Converter를 가져와 `ConversionServiceParameterValueMapper`에 등록합니다. 크게 중요한 내용은 아닙니다.

![[SpringBoot Actuator Prometheus 동작 방식 알아보기 01.png]]

`EndpointAutoConfiguration`은 엔드포인트가 전역으로 쓸 매퍼와 캐시를 등록해 줍니다.

- WebEndpointAutoConfiguration

    ```java
    
    @AutoConfiguration(after = {EndpointAutoConfiguration.class})
    @ConditionalOnWebApplication
    @EnableConfigurationProperties({WebEndpointProperties.class})
    public class WebEndpointAutoConfiguration {
        private final ApplicationContext applicationContext;
        private final WebEndpointProperties properties;
    
        public WebEndpointAutoConfiguration(ApplicationContext applicationContext, WebEndpointProperties properties) {
            this.applicationContext = applicationContext;
            this.properties = properties;
        }
    
        @Bean
        public PathMapper webEndpointPathMapper() {
            return new MappingWebEndpointPathMapper(this.properties.getPathMapping());
        }
    
        @Bean
        @ConditionalOnMissingBean
        public EndpointMediaTypes endpointMediaTypes() {
            return EndpointMediaTypes.DEFAULT;
        }
    
        @Bean
        @ConditionalOnMissingBean({WebEndpointsSupplier.class})
        public WebEndpointDiscoverer webEndpointDiscoverer(ParameterValueMapper parameterValueMapper, EndpointMediaTypes endpointMediaTypes, ObjectProvider<PathMapper> endpointPathMappers, ObjectProvider<OperationInvokerAdvisor> invokerAdvisors, ObjectProvider<EndpointFilter<ExposableWebEndpoint>> filters) {
            return new WebEndpointDiscoverer(this.applicationContext, parameterValueMapper, endpointMediaTypes, (List)endpointPathMappers.orderedStream().collect(Collectors.toList()), (Collection)invokerAdvisors.orderedStream().collect(Collectors.toList()), (Collection)filters.orderedStream().collect(Collectors.toList()));
        }
    		...
    
        @Configuration(
            proxyBeanMethods = false
        )
        @ConditionalOnWebApplication(
            type = Type.SERVLET
        )
        static class WebEndpointServletConfiguration {
            WebEndpointServletConfiguration() {
            }
    
            @Bean
            @ConditionalOnMissingBean({ServletEndpointsSupplier.class})
            ServletEndpointDiscoverer servletEndpointDiscoverer(ApplicationContext applicationContext, ObjectProvider<PathMapper> endpointPathMappers, ObjectProvider<EndpointFilter<ExposableServletEndpoint>> filters) {
                return new ServletEndpointDiscoverer(applicationContext, (List)endpointPathMappers.orderedStream().collect(Collectors.toList()), (Collection)filters.orderedStream().collect(Collectors.toList()));
            }
        }
    }
    
    ```

Web 엔드포인트 정보는 `WebEndpointsSupplier`를 구현한 `WebEndpointDiscoverer`가 찾아옵니다.

- PathMappedEndpoints

    ```java
    package org.springframework.boot.actuate.endpoint.web;
    ...
    
    public class PathMappedEndpoints implements Iterable<PathMappedEndpoint> {
      ...
    		private Map<EndpointId, PathMappedEndpoint> getEndpoints(Collection<EndpointsSupplier<?>> suppliers) {
            Map<EndpointId, PathMappedEndpoint> endpoints = new LinkedHashMap();
            suppliers.forEach((supplier) -> {
                supplier.getEndpoints().forEach((endpoint) -> {
                    if (endpoint instanceof PathMappedEndpoint) {
                        endpoints.put(endpoint.getEndpointId(), (PathMappedEndpoint)endpoint);
                    }
    
                });
            });
            return Collections.unmodifiableMap(endpoints);
        }
      ...  
    }
    ```

모든 EndpointDiscoverer의 정보를 endpoint로 저장합니다.

> [!tip]
> EndpointsSupplier에는 ServletEndpointDiscoverer, WebEndpointDiscoverer, JmxEndpointDiscoverer, ControllerEndpointDiscoverer 이렇게 네 가지 EndpointDiscoverer가 있습니다.
>
> ![[SpringBoot Actuator Prometheus 동작 방식 알아보기 02.png]]
>
> WebEndpointDiscoverer를 보면 엔드포인트를 담당하는 클래스 정보가 들어 있습니다.

여기까지 /actuator에 endpoint가 어떻게 등록되는지 봤습니다.

---

## 2. Prometheus Metrics

다시 본론으로 돌아와서, /actuator/prometheus endpoint를 호출하면 메트릭을 어떻게 가져오는지 보겠습니다.

앞에서 봤듯이 `/actuator/prometheus`를 호출하면 `PrometheusScrapeEndpoint`가 동작합니다.

- PrometheusScrapeEndpoint

    ```java
    package org.springframework.boot.actuate.metrics.export.prometheus;
    
    @WebEndpoint(id = "prometheus")
    public class PrometheusScrapeEndpoint {
        private static final int METRICS_SCRAPE_CHARS_EXTRA = 1024;
        private final CollectorRegistry collectorRegistry;
        private volatile int nextMetricsScrapeSize = 16;
    
        public PrometheusScrapeEndpoint(CollectorRegistry collectorRegistry) {
            this.collectorRegistry = collectorRegistry;
        }
    
        @ReadOperation(producesFrom = TextOutputFormat.class)
        public WebEndpointResponse<String> scrape(TextOutputFormat format, @Nullable Set<String> includedNames) {
            try {
                Writer writer = new StringWriter(this.nextMetricsScrapeSize);
                Enumeration<Collector.MetricFamilySamples> samples = includedNames != null ? this.collectorRegistry.filteredMetricFamilySamples(includedNames) : this.collectorRegistry.metricFamilySamples();
                format.write(writer, samples);
                String scrapePage = writer.toString();
                this.nextMetricsScrapeSize = scrapePage.length() + 1024;
                return new WebEndpointResponse(scrapePage, format);
            } catch (IOException var6) {
                throw new IllegalStateException("Writing metrics failed", var6);
            }
        }
    }
    
    ```

![[SpringBoot Actuator Prometheus 동작 방식 알아보기 03.png]]

로그에서 볼 수 있듯이 마이크로미터의 레지스트리 정보를 가져와 컨버팅한 뒤 응답합니다. 결국 프로메테우스에 제공하는 메트릭은 마이크로미터가 수집한 데이터라는 것을 확인했습니다.

좀 더 정확히 보려면 `PrometheusMetricsExportAutoConfiguration`을 봐야 합니다.

- PrometheusMetricsExportAutoConfiguration

    ```java
    @AutoConfiguration(
        before = {CompositeMeterRegistryAutoConfiguration.class, SimpleMetricsExportAutoConfiguration.class},
        after = {MetricsAutoConfiguration.class}
    )
    @ConditionalOnBean({Clock.class})
    @ConditionalOnClass({PrometheusMeterRegistry.class})
    @ConditionalOnEnabledMetricsExport("prometheus")
    @EnableConfigurationProperties({PrometheusProperties.class})
    public class PrometheusMetricsExportAutoConfiguration {
        public PrometheusMetricsExportAutoConfiguration() {
        }
    
        @Bean
        @ConditionalOnMissingBean
        public PrometheusConfig prometheusConfig(PrometheusProperties prometheusProperties) {
            return new PrometheusPropertiesConfigAdapter(prometheusProperties);
        }
    
        @Bean
        @ConditionalOnMissingBean
        public PrometheusMeterRegistry prometheusMeterRegistry(PrometheusConfig prometheusConfig, CollectorRegistry collectorRegistry, Clock clock, ObjectProvider<ExemplarSampler> exemplarSamplerProvider) {
            return new PrometheusMeterRegistry(prometheusConfig, collectorRegistry, clock, (ExemplarSampler)exemplarSamplerProvider.getIfAvailable());
        }
    
        @Bean
        @ConditionalOnMissingBean
        public CollectorRegistry collectorRegistry() {
            return new CollectorRegistry(true);
        }
    
        @Bean
        @ConditionalOnMissingBean
        @ConditionalOnBean({SpanContextSupplier.class})
        public ExemplarSampler exemplarSampler(SpanContextSupplier spanContextSupplier) {
            return new DefaultExemplarSampler(spanContextSupplier);
        }
    
        
    
        @Configuration(
            proxyBeanMethods = false
        )
        @ConditionalOnAvailableEndpoint(
            endpoint = PrometheusScrapeEndpoint.class
        )
        public static class PrometheusScrapeEndpointConfiguration {
            public PrometheusScrapeEndpointConfiguration() {
            }
    
            @Bean
            @ConditionalOnMissingBean
            public PrometheusScrapeEndpoint prometheusEndpoint(CollectorRegistry collectorRegistry) {
                return new PrometheusScrapeEndpoint(collectorRegistry);
            }
        }
    }
    
    ```

`after = {MetricsAutoConfiguration.class}`를 보면 Metrics와 연관이 있어 보입니다. 여기서 중요하게 봐야 하는 건 `@ConditionalOnClass({PrometheusMeterRegistry.class})` 부분입니다.

- PrometheusMeterRegistry

    ```java
    package io.micrometer.prometheus;
    
    import io.micrometer.core.instrument.*;
    import io.micrometer.core.instrument.cumulative.CumulativeFunctionCounter;
    import io.micrometer.core.instrument.cumulative.CumulativeFunctionTimer;
    import io.micrometer.core.instrument.distribution.*;
    import io.micrometer.core.instrument.distribution.pause.PauseDetector;
    import io.micrometer.core.instrument.internal.CumulativeHistogramLongTaskTimer;
    import io.micrometer.core.instrument.internal.DefaultGauge;
    import io.micrometer.core.instrument.internal.DefaultMeter;
    import io.micrometer.core.lang.Nullable;
    import io.prometheus.client.Collector;
    import io.prometheus.client.CollectorRegistry;
    import io.prometheus.client.exemplars.Exemplar;
    import io.prometheus.client.exemplars.ExemplarSampler;
    import io.prometheus.client.exporter.common.TextFormat;
    
    ...
    public class PrometheusMeterRegistry extends MeterRegistry {
    
        private final PrometheusConfig prometheusConfig;
    
        private final CollectorRegistry registry;
    
        private final ConcurrentMap<String, MicrometerCollector> collectorMap = new ConcurrentHashMap<>();
    
        @Nullable
        private final ExemplarSampler exemplarSampler;
    
        public PrometheusMeterRegistry(PrometheusConfig config) {
            this(config, new CollectorRegistry(), Clock.SYSTEM);
        }
    
        public PrometheusMeterRegistry(PrometheusConfig config, CollectorRegistry registry, Clock clock) {
            this(config, registry, clock, null);
        }
        ...
    }
    ```

소스가 너무 길어 요약하면, `PrometheusMeterRegistry`가 마이크로미터의 `MeterRegistry`를 상속받아 `CollectorRegistry`에 넣어 주는 것입니다.

그래서 `PrometheusScrapeEndpoint`의 `CollectorRegistry`가 마이크로미터의 정보를 가지고 있을 수 있습니다.
