---
tags:
  - Kafka-Docs
---

# Spring Kafka 공식 샘플 분석 3

트랜잭션 처리와 `@KafkaListener`를 Batch로 받는 예제입니다.

[https://github.com/spring-projects/spring-kafka/blob/main/samples/sample-03](https://github.com/spring-projects/spring-kafka/blob/main/samples/sample-03)

---

## 토픽 생성

```java
@Bean
public NewTopic topic2() {
    return TopicBuilder.name("topic2").partitions(1).replicas(1).build();
}

@Bean
public NewTopic topic3() {
    return TopicBuilder.name("topic3").partitions(1).replicas(1).build();
}
```

TopicBuilder로 빌더 패턴을 써서 객체를 생성합니다.

---

## 카프카 설정

```yaml
spring:
  kafka:
    producer:
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      transaction-id-prefix: tx.
    consumer:
      value-deserializer: org.apache.kafka.common.serialization.ByteArrayDeserializer
      properties:
        isolation.level: read_committed
    listener:
      type: batch
```

- transaction-id-prefix: tx.
    - `KafkaTemplate.executeInTransaction`을 쓸 때 트랜잭션 ID에 `tx.`transaction_id_0 식으로 Prefix를 붙이도록 설정합니다.
- consumer.isolation.level: read_committed
    - 컨슈머 트랜잭션 레벨을 read_committed로 설정합니다.
    - `executeInTransaction`을 쓰면 컨슈머에서도 트랜잭션을 쓰겠다는 뜻으로 보면 됩니다.
- listener.type : batch
    - 카프카 리스너가 배치 단위로 브로커에서 메시지를 읽어오도록 설정합니다.
    - 이 설정을 하지 않으면 `@KafkaListener`는 List로 배치 단위를 받을 수 없습니다. `List<Foo>`는 안 되고 `Foo`만 됩니다.

---

## 메시지 컨버터 설정

```java
@Bean
public RecordMessageConverter converter() {
    return new JsonMessageConverter();
}

@Bean
public BatchMessageConverter batchConverter() {
    return new BatchMessagingMessageConverter(converter());
}
```

배치 단위로 컨버팅해 주는 `BatchMessageConverter`를 등록합니다.

---

## Controller 생성

```java
@PostMapping(path = "/send/foos/{what}")
public void sendFoo(@PathVariable String what) {
    this.template.executeInTransaction(kafkaTemplate -> {
        StringUtils.commaDelimitedListToSet(what).stream()
                .map(s -> new Foo1(s))
                .forEach(foo -> kafkaTemplate.send("topic2", foo));
        return null;
    });
}
```

executeInTransaction을 쓰면 로그가 이렇게 나옵니다.

```java
o.a.k.clients.producer.KafkaProducer : [Producer clientId=producer-tx.0, transactionalId=tx.0] Instantiated a transactional producer.
o.a.kafka.common.utils.AppInfoParser : Kafka version: 3.6.2
o.a.kafka.common.utils.AppInfoParser : Kafka commitId: c4deed513057c94e
o.a.kafka.common.utils.AppInfoParser : Kafka startTimeMs: 1715214967749
o.a.k.c.p.internals.TransactionManager : [Producer clientId=producer-tx.0, transactionalId=tx.0] Invoking InitProducerId for the first time in order to acquire a producer ID
```

요청을 `/send/foos/a,b,c,d,e`로 주면 하나씩 분리해서 여러 번 메시지를 전송합니다.

```java
$ kafka-console-consumer --bootstrap-server localhost:9092 --topic topic2 --from-beginning
{"foo":"a"}
{"foo":"b"}
{"foo":"c"}
{"foo":"d"}
{"foo":"e"}
```

---

## Listener(Consumer) 생성

```java
@Slf4j
@Component
public class Listener {

    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;

    @KafkaListener(id = "fooGroup2", topics = "topic2")
    public void listen1(List<Foo2> foos) throws IOException {
        log.info("Received : {}" , foos);
        foos.forEach(f -> kafkaTemplate.send("topic3", f.getFoo().toUpperCase()) );
        log.info("Messages sent, hit Enter to commit tx");
        System.in.read();
    }

    @KafkaListener(id = "fooGroup3", topics = "topic3")
    public void listen2(List<String> in) {
        log.info("Received : {} ", in);
        BatchListenApplication.LATCH.countDown();
    }

}
```

카프카 리스너가 트랜잭션으로 묶인 배치 단위 메시지를 List로 받게 해줍니다.

---

## 정상처리시 Offset

```
$ kafka-consumer-groups --bootstrap-server localhost:9092 --group fooGroup2 --describe

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID                                               HOST            CLIENT-ID
fooGroup2       topic2          0          0               0               0               consumer-fooGroup2-1-f98e5fae-4efb-4d65-a4fe-d3952615112b /172.19.0.1     consumer-fooGroup2-1
```

topic2를 listen1이 구독하고 있고, 현재 토픽에 메시지가 하나도 없는 초기 상태입니다. 이제 트랜잭션을 써서 프로듀서에서 메시지를 보내 보겠습니다.

![[Spring Kafka 공식 샘플 분석 3 01.png]]

`System.in.read();` 부분에서 잠깐 멈추는데, 이때 offset 상태를 확인해 보겠습니다.

```
$ kafka-consumer-groups --bootstrap-server localhost:9092 --group fooGroup2 --describe

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID                                               HOST            CLIENT-ID
fooGroup2       topic2          0          0               6               6               consumer-fooGroup2-1-f98e5fae-4efb-4d65-a4fe-d3952615112b /172.19.0.1     consumer-fooGroup2-1
```

아직 offset 상태가 바뀌지 않았습니다. 커밋이 이뤄지지 않은 것입니다. 이제 enter를 눌러 다음 단계로 진행해 보겠습니다.

```
$ kafka-consumer-groups --bootstrap-server localhost:9092 --group fooGroup2 --describe

Consumer group 'fooGroup2' has no active members.

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID     HOST            CLIENT-ID
fooGroup2       topic2          0          5               6               1      
```

이 예제는 메시지를 한 번 보내고 종료하기 때문에 컨슈머가 빠져나온 상태입니다. 중요한 것은 CURRENT-OFFSET이 5라는 점입니다. 정상적으로 커밋되었습니다. 이제 다른 컨슈머가 파티션 0번에 연결되면 offset 5번부터 메시지를 가져가 처리할 수 있습니다.

---

## 에러시 Offset

앞에서 봤듯이 당연히 current-offset이 0이겠지만 그래도 테스트해 보겠습니다.

```java
/* offset 롤백 테스트 용 */
@KafkaListener(id = "fooFailGroup", topics = "topic_fail")
public void listen1Fail(List<Foo2> foos) {
    log.info("Received : {}" , foos);
    if(foos.size() > 1) {
        throw new RuntimeException();
    }
}
```

익셉션을 던집니다.

```java
$ kafka-consumer-groups --bootstrap-server localhost:9092 --group fooFailGroup --describe

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID                                                  HOST            CLIENT-ID
fooFailGroup    topic_fail      0          0               0               0               consumer-fooFailGroup-1-853cbcbb-73c1-4305-91d5-726ad2403238 /172.19.0.1     consumer-fooFailGroup-1
```

토픽 topic_fail의 초기 상태입니다.

```java
$ kafka-console-consumer --bootstrap-server localhost:9092 --topic topic_fail --from-beginning
{"foo":"a"}
{"foo":"b"}
{"foo":"c"}
{"foo":"d"}
{"foo":"e"}
```

```java
$ kafka-consumer-groups --bootstrap-server localhost:9092 --group fooFailGroup --describe

Consumer group 'fooFailGroup' has no active members.

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID     HOST            CLIENT-ID
fooFailGroup    topic_fail      0          0               6               6               -               -               -
```

예상한 대로 CURRENT-OFFSET이 0입니다.

하지만 익셉션을 던진 Consumer는 메시지를 처리하려고 계속 다시 시도합니다. 얼마나 다시 시도할까요? 예전에 봤던 것 같은데 기억이 나지 않습니다.

`CommonErrorHandler`로 익셉션을 처리하면 어떻게 될까요?

```java
@Bean
public CommonErrorHandler errorHandler(KafkaOperations<Object, Object> template) {
    return new DefaultErrorHandler(((consumerRecord, e) -> {
        log.error("[Error] topic = {}, key = {}, value = {}, error message = {}",
                    consumerRecord.topic(), consumerRecord.key(), consumerRecord.value(), e.getMessage());

    }) , new FixedBackOff(1000L, 2));
}
```

`new DeadLetterPublishingRecoverer(template)`를 쓰면 dlt를 적용할 수 있습니다.

![[Spring Kafka 공식 샘플 분석 3 02.png]]

1초 간격으로 최대 2번 실행하도록 설정해서 두 번 더 실행되었습니다.

```java
sh-4.4$ kafka-consumer-groups --bootstrap-server localhost:9092 --group fooFailGroup --describe

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID                                                  HOST            CLIENT-ID
fooFailGroup    topic_fail      0          5               6               1               consumer-fooFailGroup-1-f24d630f-2c9f-4783-ba52-35d748a87774 /172.19.0.1     consumer-fooFailGroup-1
```

하지만 CURRENT-OFFSET은 브로커에서 메시지를 가져와 처리한 것으로 봅니다.

이런 상황이 생기기 때문에 dlt를 써서 에러가 난 메시지들을 보관합니다.

### Q

ErrorHandler 처리를 하지 않으면 어떻게 될까요? 익셉션이 발생해서 consumer에게 롤백을 요청하여 CURRENT-OFFSET이 0인 상황에서, 컨슈머가 재요청을 하지 않고 그냥 멈춰 있다면 어떻게 될까요?

### A

파티션에 붙어 있던 컨슈머가 장애가 났다고 멈춰 버리면 다른 메시지를 가져올 수 없게 됩니다. 그래서 그런 상황은 없습니다. 컨슈머는 계속 다시 시도하거나, 장애가 난 메시지를 다른 곳에 보관하고 자기 일을 계속해야 합니다.
