---
tags:
  - Schema-Registry
---

# k8s 환경에서 스키마 레지스트리 등록 시점

쿠버네티스를 쓸 때 스키마 레지스트리를 어느 시점에 등록하는 것이 효율적인지 정리했습니다.

스키마 레지스트리를 등록하는 방법에는 여러 가지가 있습니다.

- 직접 API 호출로 등록
- Maven build로 등록
- 코드로 등록

---

## 문제

풀려는 문제는 어느 시점에 레지스트리를 등록하는 것이 효율적이냐입니다.

1. ConfigMap을 사용해 등록
    - 컨피그맵으로 등록하면 avro 파일의 관리 주체가 ConfigMap.yaml을 배포하는 쪽이 됩니다.
    - 이러면 개발자는 avro 파일을 관리하는 리포지토리를 따로 관리해야 합니다. 로컬에서 실행할 때도 번거로워집니다.
    - 물론 configMap과 deployment yaml 파일을 프로젝트 소스에서 직접 관리하면 크게 문제가 되지 않을 수 있습니다.
2. 프로젝트 컨테이너가 등록되는 시점에 등록
    - 프로젝트에서 직접 avro 파일을 관리하므로 편합니다.
    - 하지만 파드가 8개 배포되면 등록 작업을 스키마 레지스트리에 8번 요청하게 됩니다. 리소스 낭비입니다.
    - 이런 낭비를 막으려면 파드 중에 리더를 선출해 한 번만 요청하게 만들 수 있습니다.

저는 프로젝트 컨테이너를 등록하는 방법으로 시도하겠습니다.

현재 프로젝트 구조는 msa로 만들고 모든 모듈을 분리해서 쓰고 있습니다.

![[k8s 환경에서 스키마 레지스트리 등록 시점 01.png]]

실제 avro 파일을 사용하는 서비스입니다.

![[k8s 환경에서 스키마 레지스트리 등록 시점 02.png]]

라이브러리 사용 순서는 `transfer-container`, `transfer-messaging`, `kafka-model` 순입니다.

---

## Source

실제 서비스 컨테이너에서 kafka-model의 avro 파일을 정상적으로 가져오는지 테스트해 보겠습니다.

```java
@SpringJUnitConfig(classes = SchemaRegistryInitializerTest.TestConfig.class)
@TestPropertySource(properties = {
    "transfer-service.data-migration-schema-subjects=avro/data_migration_request.avsc"
})
class SchemaRegistryInitializerTest {

    @Autowired
    private ResourceLoader resourceLoader;

    @Value("${transfer-service.data-migration-schema-subjects}")
    private List<String> avroSchemaPath;

    @Test
    @DisplayName("avro 파일이 정상적으로 찾아진다.")
    void findAvroFileSuccess() throws IOException {
				Schema.Parser parser = new Schema.Parser();
        for (String avroPath : avroSchemaPath) {
            Schema schema = parser.parse(resourceLoader.getResource("classpath:" + avroPath).getInputStream());
            assertNotNull(schema, "Parsed Avro schema should not be null");
        }
		}
		
		@TestConfiguration
    static class TestConfig {
        @Bean
        public ResourceLoader resourceLoader() {
            return new DefaultResourceLoader();
        }
    }
}
```

![[k8s 환경에서 스키마 레지스트리 등록 시점 03.png]]

kafka-model 라이브러리가 정상적으로 로드되어 avro 파일을 찾을 수 있다는 것을 확인했습니다.

이제 스프링 부트 기동 시에 avro 파일을 API로 호출하도록 만들어 보겠습니다.
