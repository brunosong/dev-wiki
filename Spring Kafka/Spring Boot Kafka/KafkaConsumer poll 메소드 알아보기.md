---
tags:
  - KafkaConsumer
---

# KafkaConsumer poll 메소드 알아보기

자바에서 컨슈머가 브로커에게 메시지를 요청할 때 쓰는 poll을 상세히 정리했습니다.

---

## poll() 메소드

```java
ConsumerRecord<String,Integer> records = consumer.poll(Duration.ofMillis(1000));
```

### 구성요소

컨슈머의 구성요소로는 Fetcher, ConsumerNetworkClient, SubscriptionState, ConsumerCoordinator, Heartbeat Thread가 있습니다.

이 중 Fetcher와 ConsumerNetworkClient 두 개가 협력해서 브로커로부터 메시지를 읽어옵니다. 그래서 이 둘을 중심으로 보겠습니다.

### 동작 메커니즘

`poll()` 메소드를 실행하면 Fetcher는 먼저 내부의 LinkedQueue에 메시지가 있는지 확인합니다. 큐에 메시지가 없으면 ConsumerNetworkClient에게 브로커로부터 메시지를 가져오도록 요청합니다.
