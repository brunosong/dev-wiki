# Storm Topology

스톰 토폴로지는 Spout와 Bolt로 이루어집니다. 실시간 데이터 스트림을 가공하고 처리해 Hbase, Redis, 파일 시스템 등으로 적재하는 실시간 데이터 파이프라인을 만들 수 있습니다.

---

## 사용 방법

storm 명령어로 여러 언어로 작성한 소스를 배포해 토폴로지를 구성합니다.

예) `storm jar com.brunosong.storm.KafkaSpoutPrintBolt`

---

## 토폴로지 구성 이유

1. 확장성과 분산처리
    - Storm 토폴로지는 Spout와 Bolt의 네트워크로 구성되며, 각 컴포넌트는 클러스터 안의 여러 노드에서 병렬로 실행될 수 있습니다.
    - 대규모 데이터 스트림을 병렬로 처리하고 쉽게 확장할 수 있습니다.
2. 실시간 데이터 처리
    - 토폴로지 구조는 데이터를 지속적으로 처리하는 데 최적화되어 있습니다.
    - Spout가 데이터를 계속 수집하고, Bolt가 처리해 실시간으로 결과를 만듭니다.
3. 유연성
    - Spout와 Bolt를 조합해 다양한 데이터 처리 파이프라인을 만들 수 있습니다.
    - 각 Bolt가 특정 작업만 하도록 설계할 수 있어 파이프라인을 세밀하게 제어할 수 있습니다.
4. 관리의 용이성
    - 토폴로지 구조는 시스템 관리와 모니터링을 쉽게 합니다.
    - 각 컴포넌트를 독립적으로 모니터링하기 때문에 문제가 생겼을 때 원인을 파악하기 쉽습니다.
5. 유연한 언어 지원
    - 여러 언어로 Spout와 Bolt를 작성할 수 있어 개발 편의성과 생산성이 올라갑니다.

소스는 https://github.com/songbrunosong/Storm_Topology 에 있습니다.

---

## Kafka Spout에서 LogPrint Bolt로

카프카 토픽에서 실시간 데이터를 받아오는 KafkaSpout와, Storm 로그에 출력해 주는 Bolt를 구성해 보겠습니다.

```java
package com.brunosong.storm;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.storm.Config;
import org.apache.storm.StormSubmitter;
import org.apache.storm.generated.AlreadyAliveException;
import org.apache.storm.generated.AuthorizationException;
import org.apache.storm.generated.InvalidTopologyException;
import org.apache.storm.kafka.spout.KafkaSpout;
import org.apache.storm.kafka.spout.KafkaSpoutConfig;
import org.apache.storm.topology.TopologyBuilder;

public class KafkaSpoutPrintBoltTopology {

    public static void main(String[] args) throws AuthorizationException, InvalidTopologyException, AlreadyAliveException {

        String bootstrapServers = "localhost:9092";
        String kafkaTopic = "SmartCar-Topic";
        String consumerGroupId = "storm-consumer-group";

        KafkaSpoutConfig<String, String> spoutConfig = KafkaSpoutConfig.builder(bootstrapServers, kafkaTopic)
                .setProp(ConsumerConfig.GROUP_ID_CONFIG, consumerGroupId)
                .build();

        TopologyBuilder builder = new TopologyBuilder();
        builder.setSpout("kafka-spout", new KafkaSpout<>(spoutConfig), 1);
        builder.setBolt("print-bolt", new PrintBolt(), 1).shuffleGrouping("kafka-spout");

        Config config = new Config();
        config.setDebug(true);

        StormSubmitter.submitTopology(args[0], config, builder.createTopology());

    }
}
```

```java
TopologyBuilder builder = new TopologyBuilder();
...
# StormSubmitter.submitTopology("토폴로지 이름", 토폴로지 설정정보, 토폴로지);
StormSubmitter.submitTopology(args[0], config, builder.createTopology());
```

토폴로지 구성은 `TopologyBuilder`에 Spout와 Bolt를 설정하고 `StormSubmitter.submitTopology`로 Storm에 전달하는 방식입니다.

pom.xml

```xml
<dependency>
    <groupId>org.apache.storm</groupId>
    <artifactId>storm-core</artifactId>
    <version>2.3.0</version>
    <scope>provided</scope>
</dependency>

<dependency>
    <groupId>org.apache.storm</groupId>
    <artifactId>storm-kafka-client</artifactId>
    <version>2.3.0</version>
</dependency>

<dependency>
    <groupId>org.apache.kafka</groupId>
    <artifactId>kafka-clients</artifactId>
    <version>2.6.0</version>
</dependency>
```

스톰 버전을 2.3.0으로 쓰기 때문에 코어 버전도 지정했습니다. `<scope>provided</scope>`를 지정한 이유는 [[maven-shade-plugin]]에 있습니다.

### Kafka Spout

```java
...
KafkaSpoutConfig<String, String> spoutConfig = KafkaSpoutConfig.builder(bootstrapServers, kafkaTopic)
        .setProp(ConsumerConfig.GROUP_ID_CONFIG, consumerGroupId)
        .build();
...
builder.setSpout("kafka-spout", new KafkaSpout<>(spoutConfig), 1);
...
```

`new KafkaSpout()`는 `org.apache.storm.kafka`에서 제공하기 때문에 바로 쓸 수 있고, 토폴로지에 카프카 Spout를 등록합니다.

### Print Bolt

```java
public class PrintBolt extends BaseRichBolt {

    private OutputCollector collector;

    @Override
    public void prepare(Map<String, Object> map, TopologyContext topologyContext, OutputCollector outputCollector) {
        this.collector = outputCollector;
    }

    @Override
    public void execute(Tuple tuple) {
        String msg = tuple.getStringByField("value");
        System.out.println("Received message: " + msg);
        collector.ack(tuple);
    }

    @Override
    public void declareOutputFields(OutputFieldsDeclarer outputFieldsDeclarer) {

    }
}

```

카프카 Spout에서 가져온 실시간 데이터를 확인하기 위한 Bolt입니다.

```java
...
builder.setBolt("print-bolt", new PrintBolt(), 1).shuffleGrouping("kafka-spout");
...
```

토폴로지 등록은 `setBolt`로 하고, `shuffleGrouping`으로 kafka-spout와 연결합니다. 카프카 Spout에서 받은 자료를 볼트가 여러 개 있을 때 셔플로 던져 주겠다는 설정입니다.

> [!tip] Bolt 종류
> `BaseBasicBolt`
> 단순한 Bolt를 구현할 때 유용합니다. 메시지 처리 결과를 자동으로 Ack 처리해 줍니다. 메시지를 한 번만 처리하며 별도의 실패 처리 로직을 구현하지 않아도 됩니다.
>
> `BaseRichBolt`
> 더 복잡한 Bolt를 구현할 때 씁니다. Ack와 Fail을 명시적으로 호출할 수 있고, `prepare` 메서드로 초기화 작업을 할 수 있습니다.
>
> `IRichBolt`
> Bolt의 기능을 직접 구현하고 싶을 때 쓰는 인터페이스입니다. Storm의 모든 기능을 제어할 수 있지만 기본 편의 기능이 없어 코드를 더 많이 써야 합니다.
>
> `BasicBoltExecutor`
> 병렬 처리를 위해 설계된 Bolt로 `BaseBasicBolt`의 실행 방식과 비슷합니다. 내부적으로 메시지 처리 스레드를 관리합니다.
