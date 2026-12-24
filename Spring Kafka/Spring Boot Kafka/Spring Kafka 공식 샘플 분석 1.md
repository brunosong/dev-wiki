---
tags:
  - Kafka-Docs
---

# Spring Kafka 공식 샘플 분석 1

스프링 공식 샘플 사이트에 올라온 소스를 분석했습니다.

[https://github.com/spring-projects/spring-kafka/blob/main/samples/sample-01](https://github.com/spring-projects/spring-kafka/blob/main/samples/sample-01)

공식 샘플에는 bootstrap-server 설정이 따로 없습니다. 하지만 기본 카프카 포트인 localhost:9092를 찾아서 씁니다. 주키퍼와 카프카는 미리 기동해 놓아야 합니다.

---

## 토픽 생성

```java
import org.apache.kafka.clients.admin.NewTopic;

@Bean
public NewTopic topic() {
    return new NewTopic("topic1", 1, (short) 1);
}

@Bean
public NewTopic dlt() {
    return new NewTopic("topic1.DLT", 1, (short) 1);
}

---

public NewTopic(String name, int numPartitions, short replicationFactor) {..}
```

`kafka-topics --bootstrap-server localhost:9092 --create --topic topic1 --partitions=1 --replication-factor=1`

토픽 topic1과 장애 발생 시 기록용 토픽인 topic1.DLT가 명령어 없이 자동으로 생성됩니다.

---

## 토픽 조회

```
$ kafka-topics --bootstrap-server localhost:9092 --list
__consumer_offsets
topic1
topic1.DLT
```

---

## Consumer 구현

```java
private final TaskExecutor exec = new SimpleAsyncTaskExecutor();

@KafkaListener(id = "fooGroup", topics = "topic1")
public void listen(Foo2 foo) {
    logger.info("Received: " + foo);

    if (foo.getFoo().startsWith("fail")) {
        throw new RuntimeException("failed");
    }
    this.exec.execute(() -> System.out.println("Hit Enter to terminate..."));
}

@KafkaListener(id = "dltGroup", topics = "topic1.DLT")
public void dltListen(byte[] in) {
    logger.info("Received from DLT: " + new String(in));
    this.exec.execute(() -> System.out.println("Hit Enter to terminate..."));
}
```

- 컨슈머를 `@KafkaListener`로 등록합니다.
- `listen()`은 그룹 ID를 fooGroup으로 하고 토픽은 topic1로 컨슈머를 만듭니다.
- `dltListen()`은 컨슈머가 메시지를 가져온 상태에서 장애가 발생했을 때 쓰입니다.
- `SimpleAsyncTaskExecutor`를 써서 풀에서 스레드를 가져오지 않고 그때그때 새 스레드를 만들어 씁니다.
- Producer가 topic1에 메시지를 보내면 `listen()`이 동작합니다.

---

## ErrorHandler 등록

```java
import org.springframework.kafka.listener.CommonErrorHandler;
import org.springframework.kafka.listener.DeadLetterPublishingRecoverer;
import org.springframework.kafka.listener.DefaultErrorHandler;
import org.springframework.util.backoff.FixedBackOff;

@Bean
public CommonErrorHandler errorHandler(KafkaOperations<Object, Object> template) {
    return new DefaultErrorHandler(
            new DeadLetterPublishingRecoverer(template), new FixedBackOff(1000L, 2));
}

```

`listen()`에서 에러가 났을 때 동작하는 핸들러입니다. 1초 간격으로 최대 2번 `listen()`을 다시 시도하고, 그래도 에러가 나면 `dltListen(byte[] in)`을 실행합니다.

- maxAttempts는 최대 수행 횟수이므로 1을 넣으면 재시도하지 않고, 2를 넣으면 1회 재시도합니다.

로그

```java

// 에러 발생
[ fooGroup-0-C-1] com.brunsong.sample01.KafkaConfig        : Received: Foo2 [foo=fail]
[ fooGroup-0-C-1] fkaConsumerFactory$ExtendedKafkaConsumer : [Consumer clientId=consumer-fooGroup-2, groupId=fooGroup] Seeking to offset 2 for partition topic1-0
[ fooGroup-0-C-1] o.s.k.l.KafkaMessageListenerContainer    : Error handler threw an exception

org.springframework.kafka.KafkaException: Seek to current after exception
...
Caused by: java.lang.RuntimeException: failed

// 한번 더 시도
[ fooGroup-0-C-1] com.brunsong.sample01.KafkaConfig        : Received: Foo2 [foo=fail]
[ fooGroup-0-C-1] fkaConsumerFactory$ExtendedKafkaConsumer : [Consumer clientId=consumer-fooGroup-2, groupId=fooGroup] Seeking to offset 2 for partition topic1-0
[ fooGroup-0-C-1] o.s.k.l.KafkaMessageListenerContainer    : Error handler threw an exception

org.springframework.kafka.KafkaException: Seek to current after exception
...
Caused by: java.lang.RuntimeException: failed

// DLT 사용
[ fooGroup-0-C-1] com.brunsong.sample01.KafkaConfig        : Received: Foo2 [foo=fail]
[ dltGroup-0-C-1] com.brunsong.sample01.KafkaConfig        : Received from DLT: {"foo":"fail"}
```

---

## Controller 등록

```java
@RestController
public class Controller {

    @Autowired
    private KafkaTemplate<Object, Object> template;

    @PostMapping(path = "/send/foo/{what}")
    public void sendTopic1Foo(@PathVariable String what) {
        this.template.send("topic1", new Foo1(what));
    }

}
```

`KafkaTemplate<Object, Object> template`가 자동으로 주입되고 `topic1`으로 메시지를 전송합니다.

- 정상 동작 : `curl -X POST http://localhost:8080/send/foo/brunosong`
- 장애 발생 : `curl -X POST http://localhost:8080/send/foo/fail`

---

## Config 설정

```yaml
spring:
  kafka:
    producer:
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
    consumer:
      value-deserializer: org.apache.kafka.common.serialization.ByteArrayDeserializer
```

producer의 value는 JsonSerializer로 직렬화해 전송하고, consumer에서는 ByteArrayDeserializer로 역직렬화해서 씁니다.

```java
@Bean
public RecordMessageConverter converter() {
    return new JsonMessageConverter();
}
```

JsonSerializer가 사용할 `RecordMessageConverter`를 등록합니다.
