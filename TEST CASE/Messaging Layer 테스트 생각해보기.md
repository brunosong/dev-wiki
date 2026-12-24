---
tags:
  - messaging-layer
---

# Messaging Layer 테스트 생각해보기

헥사고날 아키텍처에서 Kafka로 메시지를 보낼 때 사용하는 **Messaging Layer** 테스트에 대해 이야기해 보겠습니다.

먼저 짚어 둘 것이 있습니다. 실제 Messaging Layer에는 Kafka와 관련된 기능이 전혀 들어 있지 않습니다. 이 레이어는 메시지를 만들고 어떤 방식으로 보낼지 정의하는 로직을 담당합니다. 왜 이렇게 설계했는지 설명하겠습니다.

---

## 1. Messaging Layer

### 1.1 도메인 레이어에서 호출하는 인터페이스

```java
public interface LearningMaterialRequestPublisher {
    void publish(LearningMaterial learningMaterial);
}
```

위 인터페이스는 도메인을 외부 기술에서 고립시키기 위한 messaging output port입니다. 도메인은 Kafka든 AWS Kinesis든 어떤 메시징 기술을 쓰든 도메인 로직에 영향을 받지 않아야 하기 때문입니다.

---

### 1.2 Messaging Layer 구조

![[Messaging Layer 테스트 생각해보기 01.png]]

메시징 레이어 모듈에는 카프카 설정 정보가 들어가지 않습니다.

![[Messaging Layer 테스트 생각해보기 02.png]]

실제 카프카 설정 정보는 infrastructure 모듈이 담당합니다.

---

### 1.3 왜 설정을 분리했을까?

Kafka에서 Kinesis로 변경된다고 가정해 보겠습니다. 이 경우, 다음과 같은 단계로 변경을 적용할 수 있습니다

1. Infrastructure 모듈에 Kinesis 관련 설정 패키지를 만들고, 기존 Kafka 설정과 같은 방식으로 설정 정보를 추가합니다.
2. Messaging Layer 모듈에서는 새 `KinesisPublisher`를 구현합니다.

이 설계 덕분에 도메인 레이어를 변경하지 않고도 애플리케이션 설정만으로 Kafka와 Kinesis를 선택적으로 사용할 수 있습니다. 심지어 두 기술을 동시에 사용하는 설정도 가능합니다.

> [!tip]
> ### **설정을 Messaging Layer에서 처리하지 않는 이유**
>
> Messaging Layer에서 Kafka 설정을 직접 처리하는 것이 더 간단해 보일 수 있습니다. 하지만 이 경우, Kafka와 Kinesis의 설정이 한 모듈에 혼재하게 되어 다음과 같은 문제점이 발생합니다:
>
> 1. 테스트 케이스 작성이 어려워집니다. 기술별 설정이 결합되면 독립적인 테스트를 쓰기 어렵습니다.
> 2. 재사용성이 떨어집니다. 다른 서비스 모듈에서도 같은 설정을 반복해야 합니다.
>
> 따라서, 설정을 Infrastructure 모듈로 분리하는 것이 더 유연하고 유지보수에 용이한 설계입니다.

---

## 2. TestCase

실제 Publisher 소스를 보겠습니다.

---

### 2.1 Target Class

```java
package com.brunosong.transfer.system.transfer.messaging.publisher.kafka.material;

@Slf4j
@Component
public class MaterialSendingPublisher implements LearningMaterialRequestPublisher {

    private final TransferMessagingDataMapper transferMessagingDataMapper;
    private final KafkaProducer<String, LearningMaterialAvroModel> kafkaProducer;
    ...

    @Override
    public void publish(LearningMaterial learningMaterial) {

        LearningMaterialAvroModel learningMaterialAvroModel =
                transferMessagingDataMapper.learningMaterialToLearningMaterialAvroModel(learningMaterial);

        String learningMaterialId = learningMaterialAvroModel.getId();

        kafkaProducer.send(transferServiceConfigData.getMaterialRequestTopicName(),
                            learningMaterialId,
                            learningMaterialAvroModel,
                            kafkaMessageHelper.getKafkaCallback(transferServiceConfigData.getMaterialRequestTopicName(),
                                                                learningMaterialAvroModel,
                                                                learningMaterialId,
                                                                "LearningMaterialAvroModel")
                            );
    }
}
```

그렇다면 Messaging Layer에서는 어떤 부분을 테스트해야 할까요? Kafka가 제대로 동작하는지 확인해야 할까요? Kafka 동작 확인은 Infrastructure 모듈에서 하는 것이 맞다고 봅니다. Messaging Layer에서는 서비스 로직처럼 메시지 생성과 처리 로직만 검증하면 충분합니다.

kafkaMessageHelper 또한 Infrastructure 모듈에서 수행하는 것이 적합하다고 생각합니다.

Infrastructure 모듈에 KafkaProducer가 있습니다.

```java
package com.brunosong.transfer.system.kafka.producer.service;

public interface KafkaProducer<K extends Serializable, V extends SpecificRecordBase> {
    void send(String topicName, K key, V message, ListenableFutureCallback<SendResult<K,V>> callback);
}
```

### Messaging Layer와 Infrastructure 모듈의 테스트 역할 분리

| 테스트 대상 | Messaging Layer | Infrastructure 모듈 |
| --- | --- | --- |
| 메시지 생성 로직 | 담당 (메시지 포맷, 데이터 매핑) | 담당 안 함 |
| Output Port 호출 | 담당 (인터페이스 호출 검증) | 담당 안 함 |
| 외부 메시징 시스템 동작 | 담당 안 함 | 담당 (Kafka 브로커 연결, 주제 생성 등) |
| End-to-End 메시지 흐름 | 담당 안 함 | 담당 (Embedded Kafka 등 활용) |

---

### 2.2 Test Class

```java
LearningMaterialAvroModel learningMaterialAvroModel =
                transferMessagingDataMapper.learningMaterialToLearningMaterialAvroModel(learningMaterial);
```

이 부분은 이미 TestCase가 작성되어 있다고 하겠습니다. 이 로직에서 확인해야 할 부분을 보겠습니다.

- `learningMaterialAvroModel.getId()` Id를 제대로 가지고 왔는지?
    - 이 부분은 `transferMessagingDataMapper` 에 책임이 있습니다.
- `kafkaProducer.send()`
    - 메소드가 호출이 되었는지
    - 메소드에 원하는 값이 매핑이 되었는지

TestConfig

```java

@TestConfiguration
public class TestConfig {

    @Bean
    public TransferMessagingDataMapper transferMessagingDataMapper() {
        return Mockito.mock(TransferMessagingDataMapper.class);
    }

    @Bean
    public KafkaProducer<String, LearningMaterialAvroModel> kafkaProducer() {
        return Mockito.mock(KafkaProducer.class);
    }

    @Bean
    public TransferServiceConfigData transferServiceConfigData() {
        TransferServiceConfigData transferServiceConfigData = new TransferServiceConfigData();
        transferServiceConfigData.setMaterialRequestTopicName("testTopic");
        return transferServiceConfigData;
    }

    @Bean
    public KafkaMessageHelper kafkaMessageHelper() {
        return Mockito.mock(KafkaMessageHelper.class);
    }
}
```

`@MockBean`으로 빈을 만들 수도 있지만, TestConfig를 만들어 다른 테스트 케이스에서도 쓸 수 있게 준비합니다.

MaterialSendingPublisherTest

```java

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@SpringJUnitConfig(classes = { TestConfig.class, MaterialSendingPublisher.class})
class MaterialSendingPublisherTest {

    @Autowired
    public MaterialSendingPublisher sut;

    @Autowired
    public KafkaProducer<String, LearningMaterialAvroModel> kafkaProducer;

    @Autowired
    public TransferServiceConfigData transferServiceConfigData;

    @Autowired
    public KafkaMessageHelper kafkaMessageHelper;

    @Autowired
    public TransferMessagingDataMapper transferMessagingDataMapper;

		...
}
```

메소드가 호출이 되었는지

```java

    @Test
    @DisplayName("send 메소드가 정상적으로 실행된다.")
    void publish_1() {
        // given
        LearningMaterialAvroModel avroModel = LearningMaterialAvroModel.newBuilder()
                .setId("ABCD1234")
                .setTitle("테스트")
                .setDescription("설명")
                .setMetadataList(List.of())
                .build();

        LearningMaterial learningMaterial = LearningMaterial.builder()
                .id(new LearningMaterialId("ABCD1234"))
                .build();

        // when
        when(transferMessagingDataMapper.learningMaterialToLearningMaterialAvroModel(learningMaterial)).thenReturn(avroModel);
        sut.publish(learningMaterial);

        // then
        verify(kafkaProducer, times(1)).send(anyString(), anyString(), any(LearningMaterialAvroModel.class), any());

    }
```

send()가 한 번 호출되었는지, 그리고 원하는 파라미터를 받았는지 테스트합니다.

메소드에 원하는 값이 매핑이 되었는지

```java
@Test
    @DisplayName("send 메소드에 원하는 값이 넘어온다.")
    void publish_2() {
        // given
        LearningMaterialAvroModel avroModel = LearningMaterialAvroModel.newBuilder()
                .setId("ABCD1234")
                .setTitle("테스트")
                .setDescription("설명")
                .setMetadataList(List.of())
                .build();

        LearningMaterial learningMaterial = LearningMaterial.builder()
                .id(new LearningMaterialId("ABCD1234"))
                .build();

        // capture
        ArgumentCaptor<String> topicNameCaptor = ArgumentCaptor.forClass(String.class);
        ArgumentCaptor<String> keyCaptor = ArgumentCaptor.forClass(String.class);
        ArgumentCaptor<LearningMaterialAvroModel> avroModelCaptor = ArgumentCaptor.forClass(LearningMaterialAvroModel.class);

        // when
        when(transferMessagingDataMapper.learningMaterialToLearningMaterialAvroModel(learningMaterial)).thenReturn(avroModel);
        sut.publish(learningMaterial);

        // then
        verify(kafkaProducer).send(topicNameCaptor.capture(),keyCaptor.capture(), avroModelCaptor.capture(), any());

        Assertions.assertThat(topicNameCaptor.getValue()).isEqualTo(transferServiceConfigData.getMaterialRequestTopicName());
        Assertions.assertThat(keyCaptor.getValue()).isEqualTo(avroModel.getId());
        Assertions.assertThat(avroModelCaptor.getValue()).isEqualTo(avroModel);
    }
```

`ArgumentCaptor`로 넘어오는 파라미터 값을 캡처한 뒤, 원하는 값이 들어왔는지 테스트합니다.
