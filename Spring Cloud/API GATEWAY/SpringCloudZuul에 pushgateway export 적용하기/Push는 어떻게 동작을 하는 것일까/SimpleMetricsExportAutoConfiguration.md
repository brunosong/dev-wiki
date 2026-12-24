# SimpleMetricsExportAutoConfiguration

```java
@AutoConfiguration(before = CompositeMeterRegistryAutoConfiguration.class, after = MetricsAutoConfiguration.class)
@ConditionalOnBean(Clock.class)
@EnableConfigurationProperties(SimpleProperties.class)
@ConditionalOnMissingBean(MeterRegistry.class)
@ConditionalOnEnabledMetricsExport("simple")
public class SimpleMetricsExportAutoConfiguration {

   @Bean
   public SimpleMeterRegistry simpleMeterRegistry(SimpleConfig config, Clock clock) {
      return new SimpleMeterRegistry(config, clock);
   }

   @Bean
   @ConditionalOnMissingBean
   public SimpleConfig simpleConfig(SimpleProperties simpleProperties) {
      return new SimplePropertiesConfigAdapter(simpleProperties);
   }

}
```

빈을 살펴보아도 존재하지 않습니다.
