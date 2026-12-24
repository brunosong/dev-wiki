---
tags:
  - Kafka
---

# @EmbeddedKafka

## 소개

로컬에 주키퍼와 카프카를 설치하지 않고, 카프카 테스트를 할 때 메모리에서 잠깐 쓰는 `@EmbeddedKafka` 사용법을 정리했습니다.

### 1. 기본사용법

TestCase 클래스 위에 `@EmbeddedKafka` 어노테이션을 붙이면 됩니다. 옵션으로는 `partitions`, `topics`, `brokerProperties` 등이 있습니다.

1.1 Topic

```java
@EmbeddedKafka(topics = { "test_topic1" , "test_topic2" , "test_topic3" })
```

여러 개의 토픽을 지정할 수 있습니다.

1.2 Partitions

```java
@EmbeddedKafka( partitions = 1, topics = { "test_topic1" })
```

1.3 BrokerProperties

```java
@EmbeddedKafka(brokerProperties = { "listeners=PLAINTEXT://localhost:9092", "port=9092" })
```

브로커에서 사용하는 Properties를 지정할 수 있습니다. 이 밖에도 다양한 옵션이 존재합니다.

1.4 기동확인

```java
@EmbeddedKafka(topics = {"test-topic1"}, ports = {9099} ,brokerProperties = {"listeners=PLAINTEXT://localhost:9099"})
public class EmbeddedKafkaTest {
    @Test
    void 임배디드카프카_기동확인() {

    }
}
```

어노테이션만으로 임베디드 카프카를 실행시킬 수 있습니다.
