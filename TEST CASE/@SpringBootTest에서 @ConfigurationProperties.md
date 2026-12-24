---
tags:
  - SpringBootTest
---

# @SpringBootTest에서 @ConfigurationProperties

`@SpringBootTest`를 사용하게 되면 프로젝트에 사용되는 모든 AutoConfiguration이 로드가 됩니다. 모든 자동설정들이 다 올라오기 때문에 테스트를 하기에 상당히 부담스럽습니다.

그래서 스프링 부트에 자동설정을 제외한 스프링 기능만 사용하는 테스트를 사용하기 위해`@SpringJUnitConfig` 를 사용하거나 `@SpringBootTest(classes={..})`를 사용하여 단위테스트를 진행하게 됩니다.

그런데 `@SpringBootTest(classes={..})`를 쓰면 스프링 부트의 기본 자동설정은 올라올 것이라고 예상했습니다. 하지만 스프링 부트의 핵심 기능 중 하나인 `@ConfigurationProperties`가 동작하지 않아서 원인을 찾아봤습니다.

---

## Source

아래와 같이 `application.yml`  프로퍼티 값을 `@ConfigurationProperties` 를 사용하게 되면 객체에 자동으로 맵핑을 하게 해주며, 빈으로 관리를 하게 되기에 `@Autowired KafkaConfigData`를 사용할 수 있게 됩니다.

application.yml

```yaml
kafka-config:
  bootstrap-servers: kafka-broker-0.kafka-broker.kafka.svc.cluster.local:9092
  schema-registry-url-key: schema.registry.url
  schema-registry-url: http://schema-registry-0.schema-registry-service.kafka.svc.cluster.local:8081
  num-of-partitions: 1
  replication-factor: 1
```

```java
@Data
@Configuration
@ConfigurationProperties(prefix = "kafka-config")
public class KafkaConfigData {
    private String bootstrapServers;
    private String schemaRegistryUrlKey;
    private String schemaRegistryUrl;
    private Integer numOfPartitions;
    private Short replicationFactor;
}
```

이제 테스트해 보겠습니다.

```java
@SpringBootTest(classes = { KafkaConfigData.class})
class SchemaRegistryInitializerTest {

    @Autowired
    KafkaConfigData kafkaConfigData;
    
    @Test
    @DisplayName("KafkaConfigData가 올바르게 바인딩된다.")
    void kafkaConfigDataBinding() {
        assertNotNull(kafkaConfigData.getSchemaRegistryUrl(), "Schema Registry URL should not be null");
    }
    
}
```

테스트를 돌려 보면 kafkaConfigData.getSchemaRegistryUrl()이 Null을 반환합니다.

`@ConfigurationProperties`가 붙은 객체에 데이터를 매핑해 주는 역할은 `ConfigurationPropertiesBindingPostProcessor`가 합니다.

```java
@SpringBootTest(classes = { KafkaConfigData.class})
class SchemaRegistryInitializerTest {

    @Autowired
    private ConfigurationPropertiesBindingPostProcessor bindingPostProcessor;

    @Test
    void testBindingPostProcessorExists() {
        assertNotNull(bindingPostProcessor);
    }
}
```

위처럼 `ConfigurationPropertiesBindingPostProcessor`가 Null입니다. 결국 @SpringBootTest에 classes를 쓰면 자동설정이 로드되지 않습니다.

`ConfigurationPropertiesBindingPostProcessor`를 만드는 자동설정 파일은 `ConfigurationPropertiesAutoConfiguration`입니다. @SpringBootTest의 동작 방식은 나중에 정리하겠습니다.

`ConfigurationPropertiesBindingPostProcessor`는 `BeanPostProcessor`를 구현하고 있어서 빈이 등록된 뒤에 동작하는 후처리기입니다. 그때 `@ConfigurationProperties`를 스캔해 객체에 데이터를 매핑해 줍니다.

```java
public class ConfigurationPropertiesBindingPostProcessor implements BeanPostProcessor... {

	private void bind(ConfigurationPropertiesBean bean) {
        if (bean != null) {
            Assert.state(bean.asBindTarget().getBindMethod() != BindMethod.VALUE_OBJECT, "Cannot bind @ConfigurationProperties for bean '" + bean.getName() + "'. Ensure that @ConstructorBinding has not been applied to regular bean");

            try {
                this.binder.bind(bean);
            } catch (Exception var3) {
                throw new ConfigurationPropertiesBindException(bean, var3);
            }
        }
    }
    ...
}
```

---

## 문제해결

```java
@SpringBootTest(classes = { ConfigurationPropertiesAutoConfiguration.class, KafkaConfigData.class})
class SchemaRegistryInitializerTest {

    @Autowired
    KafkaConfigData kafkaConfigData;
    
    @Test
    @DisplayName("KafkaConfigData가 올바르게 바인딩된다.")
    void kafkaConfigDataBinding() {
        assertNotNull(kafkaConfigData.getSchemaRegistryUrl(), "Schema Registry URL should not be null");
    }
    
}
```

![[@SpringBootTest에서 @ConfigurationProperties.png]]

이제 정상적으로 동작하는 것을 확인할 수 있습니다.
