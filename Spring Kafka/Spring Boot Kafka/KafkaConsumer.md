---
tags:
  - KafkaConsumer
---

# KafkaConsumer

카프카에서 가장 중요하고 복잡한 구성 요소 중 하나인 컨슈머를 정리했습니다.

컨슈머의 역할은 브로커에서 토픽의 메시지를 읽어오는 것입니다. 모든 컨슈머는 고유한 그룹 아이디인 `group.id`를 가지는 컨슈머 그룹에 속해야 합니다. 한 컨슈머 그룹 안에서 여러 컨슈머는 토픽의 파티션별로 메시지를 나눠 받아 처리합니다.

---

## Consumer Group을 갖는 이유

토픽 A가 파티션을 여러 개 가지고 있을 때, 여러 파티션의 메시지를 빠르고 대량으로 가져오려면 컨슈머들이 그룹 안에 속해 서로 협력해야 하기 때문입니다.

![[KafkaConsumer 01.png]]

그래서 파티션을 3개 만들었다면 컨슈머 3개를 만들어 토픽 파티션별로 분배하는 것을 최적의 성능을 내기 위한 요건으로 봅니다.

---

## 1. 동작방식

### 1.1 subscribe()

컨슈머는 subscribe()를 호출해 토픽을 구독하겠다고 로컬에 등록합니다. 이후 브로커에게 해당 토픽의 메타데이터를 요청해 파티션 정보 등을 얻습니다. 이제 서로 메타 정보를 받은 상태가 됩니다.

토픽 입장에서는 Consumer Group A에 Consumer1이 들어왔다는 것을 메타 정보로 가지고 관리하기 시작합니다.

```java
KafkaConsumer<String,String> kafkaConsumer = new KafkaConsumer<>(props);
kafkaConsumer.subscribe("transfer_topic");
```

![[KafkaConsumer 02.png]]

```java
//KafkaConsumer.java
@Override
public void subscribe(Collection<String> topics, ConsumerRebalanceListener listener) {
		...
      if (this.subscriptions.subscribe(new HashSet<>(topics), listener))
          metadata.requestUpdateForNewTopics();
		...
} finally {
    release();
}
```

자세히 보지는 않았지만 토픽에 대한 메타데이터를 브로커에서 받아와 업데이트하는 로직으로 보입니다.

![[KafkaConsumer 03.png]]

디버그로 poll() 메소드 실행 직전 상태를 보면 metadata 객체가 생성되어 있는 것을 확인할 수 있습니다.

### 1.2 poll()

poll() 메서드로 브로커에서 메시지를 주기적으로 가져옵니다. 메시지를 성공적으로 가져왔으면 commit으로 내부 토픽인 `__consumer_offsets`에 다음에 읽을 offset 위치를 기록합니다.

이런 방식을 쓰는 이유는 이렇습니다. 컨슈머가 메시지 3개를 읽어갔을 때 그 사실을 offset에 기록해 두면, 다음에 무엇을 읽을지 알 수 있습니다. 리밸런싱이 일어나거나 컨슈머가 내려가거나 브로커가 내려가는 상황에서도 어디서부터 정보를 가져와야 할지 알 수 있습니다.

### 1.3 HeartBeat Thread

Heartbeat Thread는 Fetcher, ConsumerNetworkClient와는 별개의 스레드로 동작합니다. 컨슈머가 활성화되어 있는지를 계속 브로커의 Group Coordinator에게 알리는 역할입니다. 컨슈머가 살아 있다는 신호를 지속적으로 보내야 합니다. 주로 poll() 메소드가 실행될 때 함께 동작합니다.

Heartbeat Thread가 Group Coordinator에게 요청을 보내지 않으면, Group Coordinator는 Consumer Group에 리밸런싱을 요청하고 해당 컨슈머는 컨슈머 그룹에서 빠지게 됩니다.
