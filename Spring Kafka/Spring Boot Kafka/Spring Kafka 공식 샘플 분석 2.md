---
tags:
  - Kafka-Docs
---

# Spring Kafka 공식 샘플 분석 2

스프링 카프카 공식 샘플 소스를 분석했습니다.

[https://github.com/spring-projects/spring-kafka/blob/main/samples/sample-02](https://github.com/spring-projects/spring-kafka/blob/main/samples/sample-02)

---

## 토픽 생성

```java
@Bean
public NewTopic foos() {
    return new NewTopic("foos", 1, (short) 1);
}

@Bean
public NewTopic bars() {
    return new NewTopic("bars", 1, (short) 1);
}
```

---

## Converter 설정

```java
@Bean
public RecordMessageConverter converter() {
    JsonMessageConverter converter = new JsonMessageConverter();
    DefaultJackson2JavaTypeMapper typeMapper = new DefaultJackson2JavaTypeMapper();
    typeMapper.setTypePrecedence(TypePrecedence.TYPE_ID);
    typeMapper.addTrustedPackages("com.example.sample02.common");
    Map<String, Class<?>> mappings = new HashMap<>();
    mappings.put("foo", Foo2.class);
    mappings.put("bar", Bar2.class);
    typeMapper.setIdClassMapping(mappings);
    converter.setTypeMapper(typeMapper);
    return converter;
}

```

이번 샘플에서 가장 중요한 설정입니다.

- `RecordMessageConverter`는 컨슈머에서 동작합니다.
- `mappings.put("foo", Foo2.class)`, `mappings.put("bar", Bar2.class)`
    - json 메시지가 `{"foo" : "XXX"}`면 Foo2 클래스로 컨버팅해 줍니다.
    - json 메시지가 `{"bar" : "XXX"}`면 Bar2 클래스로 컨버팅해 줍니다.

---

## Application.yaml 설정

```yaml
spring:
  kafka:
    producer:
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      properties:
        "[spring.json.type.mapping]": foo:com.example.sample02.common.Foo1,bar:com.example.sample02.common.Bar1
    consumer:
      value-deserializer: org.apache.kafka.common.serialization.ByteArrayDeserializer
```

---

## Consumer 설정

```java
@Slf4j
@Component
@KafkaListener(id = "multiGroup" , topics = { "foos" , "bars" })
public class MultiMethods {

    private final TaskExecutor executor = new SimpleAsyncTaskExecutor();

    @KafkaHandler
    public void foo(Foo2 foo) {
        log.info("call foo() : {}", foo);
        terminateMessage();
    }

    @KafkaHandler
    public void bar(Bar2 bar) {
        log.info("call bar() : {}", bar);
        terminateMessage();
    }

    @KafkaHandler(isDefault = true)
    public void unknown(Object object) {
        log.info("call unknown() : {}", object);
        terminateMessage();
    }

    public void terminateMessage() {
        executor.execute(() -> {
            System.out.println("call terminateMessage");
        });
    }
}

```

- 클래스에 `@KafkaListener`를 적용한 뒤 토픽 "foos", "bars"를 가져옵니다.
- `spring.json.type.mapping`에서 설정한 ID를 가지고 `mappings.put("foo", Foo2.class)`를 해줘야 동작합니다.
- 아래와 같은 클래스가 있다고 해보겠습니다.

    ```java
    public class Song1 {
        public String foo;
        public String bar;
    }
    ```

    - `mappings.put("song", Song2.class)`로 매핑을 등록하고 `spring.json.type.mapping`을 등록하지 않으면 Handler를 찾지 못합니다. `{"foo":"brunosong"}`이 있을 때 key 값으로 Handler를 분리해 주는 것이 아니라는 뜻입니다.
    - `spring.json.type.mapping`으로 타입에 ID를 지정해 줘야 mapping에서 TypeId로 찾을 수 있습니다. `typeMapper.setTypePrecedence(TypePrecedence.TYPE_ID);` 부분입니다.

---

## Controller 설정

```java
@RestController
public class Controller {

    @Autowired
    private KafkaTemplate<Object, Object> template;

    @PostMapping(path = "/send/foo/{what}")
    public void sendFoo(@PathVariable String what) {
        this.template.send("foos", new Foo1(what));
    }

    @PostMapping(path = "/send/bar/{what}")
    public void sendBar(@PathVariable String what) {
        this.template.send("bars", new Bar1(what));
    }

    @PostMapping(path = "/send/unknown/{what}")
    public void sendUnknown(@PathVariable String what) {
        this.template.send("bars", what);
    }

}
```

`$ curl -X POST http://localhost:8080/send/foo/bar`

- `@KafkaHandler public void foo(Foo2 foo)` 실행
- `call foo() : Foo2 [foo=bar]`

`$ curl -X POST http://localhost:8080/send/bar/baz`

- `@KafkaHandler public void bar(Bar2 bar)` 실행
- `call bar() : Bar2 [bar=baz]`

`$ curl -X POST http://localhost:8080/send/unknown/xxx`

- `@KafkaHandler(isDefault = true) public void unknown(Object object)` 실행
- `call unknown() : xxx`

---

## 분석

`curl -X POST localhost:8080/send/foo/brunosong` 요청을 하면 `@KafkaHandler foo(Foo2 foo)` 메소드가 호출됩니다. 그 이유를 보겠습니다.

producer 설정

```yaml
producer:
  value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
  properties:
    "[spring.json.type.mapping]": foo:com.example.sample02.common.Foo1,bar:com.example.sample02.common.Bar1
```

`template.send("foos", new Foo1(what))`를 하면 `foo:com.example.sample02.common.Foo1` 설정 때문에 `{"foo":"brunosong"}`으로 매핑됩니다.

```java
$ kafka-console-consumer --bootstrap-server localhost:9092 --topic foos --from-beginning --property print.key=true
null    {"foo":"brunosong"}
```

### Q

Foo1 클래스의 멤버 변수 이름이 foo로 되어 있어서 `{"foo":"brunosong"}`으로 매핑된 걸까요?

```java
public class Foo1 { private String foo;		... }
```

### A

멤버 변수 이름을 name으로 바꾸고 다시 해보겠습니다.

```java
public class Foo1 { private String name;		... }
```

```java
$ kafka-console-consumer --bootstrap-server localhost:9092 --topic foos --from-beginning --property print.key=true
null    {"name":"brunosong"}
```

`foo:com.example.sample02.common.Foo1` 설정 때문에 `{"foo":"brunosong"}`으로 나올 것 같지만 그렇지 않고 `getter`의 이름으로 설정됩니다.

### Q

Foo1 클래스에 멤버 변수가 두 개라면 어떻게 될까요?

```java
public class Foo1 { private String foo; private String name; }
```

### A

`{"foo":"brunosong","name":"brunosong"}`으로 출력되고 컨슈머인 `@KafkaHandler foo(Foo2 foo)`도 정상적으로 동작합니다.

- `@KafkaHandler foo(Foo2 foo)`는 Json 메시지에서 `"foo"` 부분만 읽어 Foo2로 컨버팅해 줍니다. 중요한 부분입니다.
- 다만 Foo1에 foo라는 이름의 변수가 없으면 컨슈머는 동작하지만 `call foo() : Foo2 [foo=null]`처럼 null을 반환합니다.

    ```java
    public class Foo1 { private String test; private String name; }
    ---
    {"test":"brunosong","name":"brunosong"} 
    ```

- 결국 멤버 변수가 하나일 때 `"[spring.json.type.mapping]"`을 적용할 수 있습니다.
