---
tags:
  - Kafka
---

# @EmbeddedKafka를 도커 대신 로컬에서 사용해보기

@EmbeddedKafka를 이용해 로컬 환경에서 도커 없이 카프카를 띄워 봤습니다.

보통 로컬에서 카프카를 쓸 때는 도커 컴포즈를 씁니다. 하지만 로컬에 도커가 없다면 어떻게 해야 할지 고민하다가 이 방법을 시도해 봤습니다.

먼저 테스트 케이스에서 카프카를 메모리에 잠깐 띄웠다가 테스트가 끝나면 사라지는 @EmbeddedKafka부터 봅니다.

```java
@EmbededKafka
public class KafkaTeset {
    @Test
	void test() {
	}
}
```

위 예제만으로도 임베디드 카프카가 기동되었다가 사라집니다.

어떻게 가능할까요? 너무 깊이 들어가면 길어지니 적당한 선에서 정리하겠습니다.

```java
public EmbeddedKafkaCondition implements ... {
  private EmbeddedKafkaBroker createBroker(EmbededKafka embedded) {
		...
		if (embedded.kraft()) {
			broker = this.kraftBroker(embedded, ports);
		} else {
			broker = this.zkBroker(embedded, ports);
		}
	}
}
```

총 두 종류에 EmbeddedKafkaBroker가 존재합니다.

- EmbeddedKafkaKraftBroker
    - 주키퍼 없이 기동이 되는 브로커
- EmbeddedKafkaZKBroker
    - 주키퍼 사용 브로커

그럼 @SpringBootApplication에서 기동하려면 어떻게 해야 할까요? 이게 이 글의 핵심입니다.

```java
@EmbededKafka
@SpringBootApplication
public class TestApplication {...}
```

위와 같이 설정하면 동작하지 않습니다. EmbeddedKafkaCondition 설정이 테스트 케이스일 때만 작동하도록 되어 있기 때문으로 보입니다. 확인 필요합니다.

내부에서는 EmbeddedKafkaZKBroker나 EmbeddedKafkaKraftBroker를 실행해서 씁니다. 그걸 따라 해보겠습니다.

```java
public void main(){
	EmbeddedKafkaZKBroker broker = new EmbeddedKafkaZKBroker(1, true, "test-topic");
	broker.kafkaPorts(9092);
	broker.afterPropertiesSet();
}
```

실행해 보면 브로커가 뜨는 것을 확인할 수 있습니다. ZKBroker라서 주키퍼가 먼저 실행됩니다. 내장 주키퍼로 보이지만 확인하지는 않았습니다.

옵션도 설정할 수 있습니다.

```java
Map<String, String> properties = new HashMap<>();
properties.put("listeners", "PLAINTEXT://localhost:9092");
properties.put("bootstrap.servers", "localhost:9092");
broker.brokerProperties(properties);
```

옵션 설정이 가능해졌습니다.

로컬 환경에서만 띄울 것이기 때문에 이렇게 설정합니다.

```java
@SpringBootApplication
public class TestApplication {
	
	EmbeddedKafkaZKBroker broker;
	
	public static void main() {...}
	
	@PostConstruct
	public void start() {
		broker = new EmbeddedKafkaZKBroker(1, true, "test-topic");
		broker.kafkaPorts(9092);
		broker.afterPropertiesSet();
	}
	
	@PreDestroy
	public void stop() {
		broker.destroy();
	}
}
```

이제 스프링을 기동하면 임베디드 카프카가 자동으로 실행됩니다. 저는 도커가 깔려 있지 않은 환경에서 작업해야 해서 임시방편으로 해본 것이고, 로컬 테스트 용도로만 쓰면 될 것 같습니다.

더 자세히 파고들어 보고 싶지만 나중에 시간이 나면 하겠습니다.

@PostConstruct가 부담스럽다면 main 클래스를 하나 실행해 놓고 써도 전혀 문제없습니다.
