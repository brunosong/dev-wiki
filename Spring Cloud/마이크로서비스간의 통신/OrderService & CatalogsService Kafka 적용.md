# OrderService & CatalogsService Kafka 적용

지금까지는 OrderService에서 주문하면 CatalogsService가 직접 재고를 줄였습니다. 이번에는 OrderService가 주문 정보를 kafka에 넣고, CatalogsService가 그 값을 읽어 수량을 바꾸도록 바꿔 보겠습니다.

---

## 1. CatalogsService (consumer)

### 1.1 라이브러리 추가

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

---

### 1.2 카프카 컨피그 파일 생성

```java
package catalogs_service.messagequeue;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.annotation.EnableKafka;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.ConsumerFactory;
import org.springframework.kafka.core.DefaultKafkaConsumerFactory;

import java.util.HashMap;
import java.util.Map;

/* 컨슈머 -> 데이터를 소비하는 역할 (topic을 구독해두고 값이 변경되면 데이터를 읽는 역할) */
@EnableKafka
@Configuration
public class KafkaConsumerConfig {

    @Bean
    public ConsumerFactory<String,String> consumerFactory() {

        Map<String,Object> properties = new HashMap<>();

        properties.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,"127.0.0.1:9092");
        properties.put(ConsumerConfig.GROUP_ID_CONFIG,"consumerGroupId");
        properties.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class );  //DESERIALIZER는 SERIALIZER를 풀어주는 것이다.
        properties.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class );
        return new DefaultKafkaConsumerFactory<>(properties);

    }

    /* Topic에 변경 사항이 생겼을때 데이터를 읽어들이는 역할 */
    /* 값을 읽어 들이기 때문에 DESERIALIZER를 사용해서 String을 읽어 들인다. */
    @Bean
    public ConcurrentKafkaListenerContainerFactory<String,String> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String,String> kafkaListenerContainerFactory = new ConcurrentKafkaListenerContainerFactory<>();
        kafkaListenerContainerFactory.setConsumerFactory(consumerFactory());
        return kafkaListenerContainerFactory;
    }

}
```

CatalogsService 는 OrderService에서 주문이 들어오면 topic을 읽어 데이터를 업데이트합니다.

`properties.put(ConsumerConfig.GROUP_ID_CONFIG,"consumerGroupId");`

컨슈머를 그룹으로 묶을 수 있습니다. 특정 컨슈머 그룹의 값을 가져오려는 설정인데, 지금은 쓰지 않습니다.

---

### 1.3 KafkaConsumer 생성

```java
package catalogs_service.messagequeue;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.study.catalogs_service.jpa.Catalog;
import com.study.catalogs_service.jpa.CatalogRepository;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

import java.util.HashMap;
import java.util.Map;

@Service
@Slf4j
public class KafkaConsumer {

    CatalogRepository repository;

    @Autowired
    public KafkaConsumer(CatalogRepository repository) {
        this.repository = repository;
    }

    @KafkaListener(topics = "example-catalog-topic")
    public void updateQty(String kafkaMessage) {
        log.info("Kafka Message : -> ", kafkaMessage);

        Map<Object,Object> map = new HashMap<>();
        ObjectMapper mapper = new ObjectMapper();

        try {
            map = mapper.readValue(kafkaMessage, new TypeReference<Map<Object, Object>>(){});
        } catch (JsonProcessingException ex) {
            ex.printStackTrace();
        }

        String productId = (String) map.get("productId");
        Integer qty = (Integer) map.get("qty");

        Catalog entity = repository.findByProductId(productId);

        if(entity != null) {
            entity.setStock(entity.getStock() - qty);
            repository.save(entity);
        }

    }

}
```

```java
@KafkaListener(topics = "example-catalog-topic")
    public void updateQty(String kafkaMessage) {
```

이 부분이 `example-catalog-topic` 에서 정보를 받아오는 곳입니다. 모든 값이 String 으로 들어오기 때문에 ObjectMapper 로 Map 객체로 바꿔 줍니다.

---

## 2. OrderService (producer)

### 2.1 라이브러리 추가

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

---

### 2.2 KafkaProducerConfig 생성

```java
package com.study.orderservice.messagequeue;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.annotation.EnableKafka;
import org.springframework.kafka.core.DefaultKafkaProducerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.core.ProducerFactory;

import java.util.HashMap;
import java.util.Map;

/* 프로듀서 -> 데이터를 카프카 Topic에 등록하는 역할 */
@EnableKafka
@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String,String> producerFactory() {

        Map<String,Object> properties = new HashMap<>();

        properties.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,"127.0.0.1:9092");
        properties.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class );
        properties.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class );
        return new DefaultKafkaProducerFactory<>(properties);

    }

    /* 데이터를 전달할 때 사용하는 템플릿 */
    @Bean
    public KafkaTemplate<String,String> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }

}
```

컨슈머는 읽어 들이기 때문에 `DESERIALIZER` 를 사용하고

`properties.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class );`

프로듀서는 값을 입력하기 때문에 `SERIALIZER` 를 사용합니다.

`properties.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class );`

---

## 3. 테스트

### 3.1 OrderService에서 주문

![[OrderService & CatalogsService Kafka 적용 01.png]]

![[OrderService & CatalogsService Kafka 적용 02.png]]

---

### 3.2 CatalogsService 에서 확인

재고 기본값

![[OrderService & CatalogsService Kafka 적용 03.png]]

![[OrderService & CatalogsService Kafka 적용 04.png]]

자동으로 업데이트됐습니다.

---

### 3.3 DB 확인

![[OrderService & CatalogsService Kafka 적용 05.png]]

OrderService에서 주문하면 CatalogsService의 수량이 자동으로 줄어듭니다. CatalogsService 쪽에는 업데이트를 해주는 컨트롤러가 없습니다.

---

## 4. DB에 직접 카프카로 데이터 밀어넣기

![[OrderService & CatalogsService Kafka 적용 06.png]]

주문 마이크로서비스가 여러 개일 때 각 서비스가 카프카로 데이터를 보내고, 카프카가 DB로 전달해 저장하도록 합니다.

확인 필요: 이 방식과 각 주문 마이크로 서비스가 마리아 DB에 직접 저장하는 방식의 차이(장단점)를 찾아서 적어야 합니다.

CQRS 패턴을 쓰면 더 효율적이라고 합니다.

생각난 장점 하나는, 카프카로 데이터를 밀어 넣으면 DB가 여러 개여도 같은 데이터로 동기화할 수 있다는 점입니다.

카프카 sink-connect 로 값을 넣으려면 규격이 필요합니다. 앞에서 한 것처럼 정해진 규격의 string을 topic으로 보내면 consumer가 그 값을 읽습니다.

![[OrderService & CatalogsService Kafka 적용 07.png]]

위 규격대로 json 값을 카프카에 밀어 넣으면 sink-connect가 자동으로 db에 저장합니다.

---

### 4.1 OrderService

규격을 맞추기 위해 클래스를 생성합니다.

`Field.class`

```java
/* 테이블에 저장되는 컬럼에 정보를 넣는다. */
@Data
@AllArgsConstructor
public class Field {

    private String type;
    private boolean optional;
    private String field;

}
```

`Payload.class`

```java
/* 실제 디비에 저장될 값 */
@Data
@Builder
public class Payload {

    private String order_id;
    private String user_id;
    private String product_id;
    private int qty;
    private int unit_price;
    private int total_price;

}
```

`Schema.class`

```java
/* 테이블에 이름과 필드들에 정보 및 타입 정보를 넣는다. */
@Data
@Builder
public class Schema {

    private String type;
    private List<Field> fields;
    private boolean optional;
    private String name;

}
```

`KafkaOrderDto.class`

```java
/* 카프카에 값을 밀어넣기 위한 실질적인 규격 */
@Data
@AllArgsConstructor
public class KafkaOrderDto implements Serializable {

    private Schema schema;
    private Payload payload;

}
```

`OrderProducer.class` 생성. 카프카로 값을 실제로 전달하는 클래스입니다.

```java
package com.study.orderservice.messagequeue;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.study.orderservice.dto.*;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

import java.util.Arrays;
import java.util.List;

@Service
@Slf4j
public class OrderProducer {

    private KafkaTemplate<String,String> kafkaTemplate;

    /* 디비에 실질적인 컬럼 정보 */
    private List<Field> fields = Arrays.asList(  new Field("string",true,"order_id")
                                        ,new Field("string",true,"user_id")
                                        ,new Field("string",true,"product_id")
                                        ,new Field("int32",true,"qty")
                                        ,new Field("int32",true,"unit_price")
                                        ,new Field("int32",true,"total_price"));

    /* 테이블에 대한 정보 */
    private Schema schema = Schema.builder()
            .type("struct")
            .fields(fields)
            .optional(false)
            .name("orders")
            .build();

    @Autowired
    public OrderProducer(KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public OrderDto send(String topic, OrderDto orderDto) {

        /* 카프카로 전달할 Payload(값)를 만들어 준다. */
        Payload payload = Payload.builder()
                .order_id(orderDto.getOrderId())
                .user_id(orderDto.getUserId())
                .product_id(orderDto.getProductId())
                .qty(orderDto.getQty())
                .unit_price(orderDto.getUnitPrice())
                .total_price(orderDto.getTotalPrice())
                .build();

        KafkaOrderDto kafkaOrderDto = new KafkaOrderDto(schema, payload);

        ObjectMapper mapper = new ObjectMapper();
        String jsonInString = "";

        try {
            jsonInString = mapper.writeValueAsString(kafkaOrderDto);
        } catch (JsonProcessingException e) {
            e.printStackTrace();
        }

        kafkaTemplate.send(topic, jsonInString);

        log.info("Order Producer sent data from the order microservice : {}", kafkaOrderDto);

        return orderDto;
    }
}
```

`OrderController.class` 수정

```java
@PostMapping("/{userId}/orders")
public ResponseEntity<ResponseOrder> createOrder(@RequestBody RequestOrder order ,
                                                 @PathVariable String userId) {

    ModelMapper mapper = new ModelMapper();
    mapper.getConfiguration().setMatchingStrategy(MatchingStrategies.STRICT);

    OrderDto orderDto = mapper.map(order, OrderDto.class);
    orderDto.setUserId(userId);

    /* 카프카로 변경하기 위해서 주석 */
    //OrderDto creOrderDto = orderService.createOrder(orderDto);

    /* kafka */
    orderDto.setOrderId(UUID.randomUUID().toString());
    orderDto.setTotalPrice(order.getQty() * order.getUnitPrice());

    /* 카프카로 오더 데이터를 전달한다. */
    kafkaProducer.send("example-catalog-topic", orderDto );

    /* 카프카로 값을 보낸다. */
    orderProducer.send("orders", orderDto);

    ResponseOrder responseOrder = mapper.map(orderDto, ResponseOrder.class);
    return ResponseEntity.status(HttpStatus.CREATED).body(responseOrder);
}
```

```java
/* kafka */
orderDto.setOrderId(UUID.randomUUID().toString());
orderDto.setTotalPrice(order.getQty() * order.getUnitPrice());
```

앞서 JPA로 DB에 직접 저장할 때 `createOrder` 서비스 안에서 처리하던 부분을 밖으로 꺼내 처리했습니다.

```java
/* 카프카로 값을 보낸다. */
orderProducer.send("orders", orderDto);
```

---

### 4.2 Kafka Sink-Connect 등록

```json
{
    "name" : "my-order-sink-connect",
    "config" : {
        "connector.class":"io.confluent.connect.jdbc.JdbcSinkConnector",
        "connection.url":"jdbc:mariadb://localhost:3306/mydb",
        "connection.user":"root",
        "connection.password":"my-song1234",
        "auto.create" : "true",
        "auto.evolve" : "true",
        "delete.enabled" : "false",
        "tasks.max" : "1",
        "topics" : "orders"
    }
}
```

![[OrderService & CatalogsService Kafka 적용 08.png]]

정상적으로 등록됐습니다.

---

### 4.3 테스트

주문 마이크로 서비스를 2개 띄웁니다.

![[OrderService & CatalogsService Kafka 적용 09.png]]

한 번 눌렀을 때

![[OrderService & CatalogsService Kafka 적용 10.png]]

두 번 눌렀을 때

번갈아 가면서 정상적으로 동작합니다.

디비를 확인해 보겠습니다.

![[OrderService & CatalogsService Kafka 적용 11.png]]

값이 정상적으로 등록됐습니다.

컨슈머를 확인해 보겠습니다.

```bash
./kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic orders --from-beginning
```

![[OrderService & CatalogsService Kafka 적용 12.png]]

컨슈머에도 정상적으로 값이 보입니다.
