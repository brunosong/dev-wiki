# Kafka 컨슈머의 실패 경로 설계

> 관련 문서: [[저장소를 나눌 때 공유 모듈과 메시지 계약]], [[Transactional outbox Pattern]], [[이벤트 중심 아키텍처에서 메시지 전달의 의미]], [[Saga 패턴]]

카프카를 붙일 때 어려운 것은 잘 돌 때가 아니라 실패했을 때입니다. 정상 경로는 설정 몇 줄이면 도는데, 한 건이 실패했을 때 무슨 일이 벌어지는지는 기본값에 맡겨 두면 대개 원하지 않는 쪽으로 굴러갑니다.

개인 프로젝트(데이터 이관 시스템)에서 실제로 그 상태였고, 그것을 고치면서 정리한 글입니다. 참조 아키텍처에서 설정을 그대로 가져왔는데 실패 경로만 통째로 비어 있었습니다.

이 글에서는 다음을 다룹니다.

1. 실패 경로가 비어 있으면 무슨 일이 생기는가
2. 깨진 메시지가 컨슈머를 멈춰 세웁니다
3. 배치 리스너에서 한 건이 실패하면
4. 재시도와 DLT를 어디에 두는가
5. 중복은 사고가 아니라 정상 경로입니다
6. 설정 값은 프로젝트마다 다릅니다

> [!info] 미리 알아둘 용어
> - **DLT**: Dead Letter Topic입니다. 처리에 계속 실패한 메시지를 따로 모아 두는 토픽이고, 보통 원본 토픽 이름 뒤에 `.DLT` 를 붙입니다.
> - **at-least-once**: 메시지가 최소 한 번은 전달되지만 두 번 이상 올 수도 있는 보장 수준입니다. 카프카와 아웃박스 조합의 기본값입니다.
> - **배치 리스너**: 레코드를 한 건씩 받지 않고 한 번에 여러 건을 리스트로 받는 방식입니다.
> - **poison pill**: 역직렬화 자체가 안 되는 메시지입니다. 처리 로직에 도달하지도 못합니다.

---

## 1. 실패 경로가 비어 있으면 무슨 일이 생기는가

고치기 전 상태는 이랬습니다.

```java
factory.setBatchListener(true);
factory.setConcurrency(3);
//factory.setCommonErrorHandler(commonErrorHandler());
```

마지막 줄이 주석입니다. 이러면 스프링 카프카의 기본 `DefaultErrorHandler` 가 붙습니다. 기본값은 간격 없이 열 번 재시도하고, 그 뒤에는 로그만 남기고 넘어갑니다.

리스너는 이렇게 생겼습니다.

```java
public void receive(@Payload List<DataMigrationRequestAvroModel> message, ...) {
    message.forEach(model -> {
        listener.migration(mapper.toRequest(model));
    });
}
```

`max-poll-records` 가 500이니 한 번에 최대 500건이 들어옵니다. 여기서 250번째가 실패하면 이렇게 됩니다.

```
1) 배치 전체가 재시도됩니다. 1번부터 다시 돕니다
   1 ~ 249 가 두 번 처리됩니다
2) 열 번을 소진하면 로그만 남기고 배치 전체를 건너뜁니다
   251 ~ 500 은 아예 처리되지 않습니다
3) 오프셋이 커밋됩니다. 다시 읽을 방법이 없습니다
```

한 건이 실패했는데 앞은 중복되고 뒤는 사라집니다. 그리고 어느 것이 사라졌는지 알 방법도 없습니다. 로그 한 줄뿐입니다.

---

## 2. 깨진 메시지가 컨슈머를 멈춰 세웁니다

더 나쁜 경우가 하나 더 있습니다. 역직렬화가 안 되는 메시지입니다.

Avro 역직렬화기를 그대로 값 역직렬화기로 걸어 두면, 깨진 메시지를 만났을 때 `poll` 단계에서 예외가 납니다. 리스너에 도달하지도 못합니다.

컨테이너는 그 레코드를 건너뛸 방법이 없습니다. 오프셋을 넘길 수가 없으니 다시 `poll` 하고, 또 같은 레코드를 만나고, 또 터집니다. **한 건 때문에 그 파티션이 영구히 멈춥니다.**

해결은 역직렬화를 한 겹 감싸는 것입니다.

```java
props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
          ErrorHandlingDeserializer.class.getName());
props.put(ErrorHandlingDeserializer.VALUE_DESERIALIZER_CLASS,
          kafkaConsumerConfigData.getValueDeserializer());
```

`ErrorHandlingDeserializer` 가 실제 역직렬화기를 안에 두고 감쌉니다. 실패하면 예외를 던지는 대신 값을 null로 두고 예외를 헤더에 담아 넘깁니다. 그러면 에러 핸들러가 그 레코드를 잡아 DLT로 보낼 수 있습니다.

설정 파일은 안 건드려도 됩니다. 원래 적어 두었던 역직렬화기가 그대로 안쪽 위임 대상이 됩니다.

> [!warning] 이건 설정 값이 아니라 구조입니다
> 트래픽이 얼마든 팀이 몇이든 상관없이 필요합니다. 참조 아키텍처에서 안 가져왔으면 직접 넣어야 합니다.

---

## 3. 배치 리스너에서 한 건이 실패하면

1장의 문제는 리스너가 **어디서 실패했는지 알려 주지 않기 때문**에 생깁니다. 그냥 예외가 올라가면 컨테이너는 배치 전체가 실패했다고 볼 수밖에 없습니다.

`BatchListenerFailedException` 에 인덱스를 담아 던지면 달라집니다.

```java
for (int index = 0; index < message.size(); index++) {
    DataMigrationRequestAvroModel avroModel = message.get(index);
    try {
        listener.migration(mapper.toRequest(avroModel));
    } catch (RuntimeException e) {
        throw new BatchListenerFailedException(
                "이관 요청 처리에 실패했습니다. transferId=" + avroModel.getTransferId(), e, index);
    }
}
```

이제 컨테이너가 이렇게 합니다.

```
1) 인덱스 앞의 249건은 성공했으므로 오프셋을 커밋합니다
2) 실패한 250번째만 재시도합니다
3) 그래도 안 되면 250번째만 DLT 로 보내고 오프셋을 넘깁니다
4) 251 ~ 500 은 정상 처리됩니다
```

중복도 유실도 없습니다. 실패한 한 건만 따로 남습니다.

배치를 쓰지 않고 단건 리스너로 바꾸는 것도 답입니다. 처리량이 크지 않으면 그쪽이 더 단순합니다. 배치를 유지할 거면 인덱스를 알려 주는 일은 선택이 아닙니다.

---

## 4. 재시도와 DLT를 어디에 두는가

에러 핸들러 하나에 재시도 정책과 마지막 처리를 함께 답니다.

```java
@Bean
public CommonErrorHandler kafkaErrorHandler(ObjectProvider<KafkaOperations<?, ?>> provider) {
    ExponentialBackOff backOff = new ExponentialBackOff(1000L, 2.0);
    backOff.setMaxElapsedTime(30_000L);

    KafkaOperations<?, ?> kafkaOperations = provider.getIfAvailable();
    ConsumerRecordRecoverer recoverer = new DeadLetterPublishingRecoverer(kafkaOperations,
            (record, exception) -> new TopicPartition(record.topic() + ".DLT", -1));

    DefaultErrorHandler errorHandler = new DefaultErrorHandler(recoverer, backOff);
    errorHandler.addNotRetryableExceptions(
            DeserializationException.class,
            MessageConversionException.class,
            ClassCastException.class);
    return errorHandler;
}
```

여기서 정한 것이 넷입니다.

**간격을 둡니다.** 기본값은 간격 없이 열 번입니다. 상대 서비스가 잠깐 죽었을 때 그 열 번이 눈 깜짝할 사이에 소진됩니다. 1초에서 시작해 두 배씩 늘리고 30초에서 그만둡니다.

**다시 해도 소용없는 것은 재시도하지 않습니다.** 역직렬화 실패나 타입 불일치는 백 번을 해도 같습니다. 바로 DLT로 보냅니다. 재시도가 값을 하는 것은 상대가 일시적으로 응답하지 않는 경우뿐입니다.

**파티션을 -1로 둡니다.** `DeadLetterPublishingRecoverer` 는 기본적으로 원본과 같은 파티션 번호로 보냅니다. DLT 토픽의 파티션이 더 적으면 발행이 실패하고, 그러면 실패를 처리하다 실패하는 상황이 됩니다. -1을 주면 카프카가 알아서 고릅니다.

**DLT 토픽을 미리 만들어 둡니다.** 자동 생성에 기대면 브로커 기본 설정에 따라 만들어지거나 아예 안 만들어집니다.

```
kafka-topics --create --if-not-exists --topic data-migration-request.DLT \
             --replication-factor 3 --partitions 1
```

DLT는 파티션이 하나여도 됩니다. 순서도 처리량도 중요하지 않고, 사람이 들여다보는 자리입니다.

> [!tip] DLT에 넣고 끝이 아닙니다
> DLT에 쌓이는 것을 아무도 안 보면 조용히 버리는 것과 같습니다. 건수를 지표로 뽑아 알림을 걸거나, DLT를 읽어 다시 넣는 재처리 경로를 두어야 그때부터 의미가 생깁니다. 이 프로젝트는 아직 거기까지 안 갔습니다.

---

## 5. 중복은 사고가 아니라 정상 경로입니다

아웃박스로 발행하면 at-least-once가 됩니다. 발행 어댑터가 브로커 응답을 받은 뒤에 상태를 COMPLETED로 적기 때문입니다. 보내고 나서 그 응답을 처리하기 전에 프로세스가 죽으면, 다음 주기가 같은 행을 다시 집어 또 보냅니다.

이걸 없앨 수는 없습니다. 상태를 먼저 닫으면 이번엔 유실이 생깁니다. 브로커가 못 받았는데 보냈다고 적히기 때문입니다. 둘 중 하나를 골라야 하고, 유실보다 중복이 낫습니다.

그래서 중복을 막는 자리는 발행이 아니라 **소비**입니다.

고치기 전에는 이랬습니다.

```java
transferChunksJpaRepository.save(transferChunkEntity);
```

같은 청크가 두 번 오면 두 번 저장됩니다. 막을 것이 없습니다.

두 겹으로 막았습니다.

```sql
CONSTRAINT uk_transfer_chunk UNIQUE (transfer_log_id, chunk_offset)
```

```java
if (transferChunksJpaRepository.existsByLog_IdAndChunkOffset(transferLogId, chunkOffset)) {
    log.info("이미 저장된 청크라 건너뜁니다. transferId={} chunkOffset={}", transferLogId, chunkOffset);
    return;
}
```

**제약이 마지막 방어선이고 조회가 평상시 처리입니다.** 제약만 두면 중복이 올 때마다 예외가 올라가고, 그 예외가 재시도와 DLT를 태웁니다. 중복은 오류가 아니라 예상된 일이므로 조용히 건너뛰는 것이 맞습니다.

반대로 조회만 두면 동시에 두 건이 들어왔을 때 둘 다 통과합니다. 그래서 제약이 필요합니다.

여기서 쓴 키는 업무 키입니다. 전송 하나의 몇 번째 청크인가입니다. 메시지 ID 같은 것을 쓰면 재발행할 때마다 ID가 달라져 중복을 못 잡습니다.

---

## 6. 설정 값은 프로젝트마다 다릅니다

앞의 다섯은 프로젝트를 안 가립니다. 반면 숫자는 다릅니다. 참조 아키텍처에서 그대로 가져오면 안 맞습니다.

| 설정 | 참조에서 가져온 값 | 무엇을 보고 정하나 |
| --- | --- | --- |
| `concurrency-level` | 3 | 파티션 수가 상한입니다. 파티션보다 크면 남는 스레드는 놉니다 |
| `fetch-min-bytes` | 1048576 | 이만큼 쌓이거나 `fetch-max-wait-ms` 가 지나야 가져옵니다. 트래픽이 적으면 지연만 늘어납니다 |
| `max-poll-records` | 500 | 한 건 처리 시간 곱하기 이 값이 `max-poll-interval-ms` 를 넘으면 리밸런스가 납니다 |
| `max-request-size` | 15000000 | 브로커의 `message.max.bytes` 와 맞아야 합니다. 안 맞으면 브로커가 거부합니다 |

`concurrency` 와 파티션 수가 어긋나 있던 것이 이 프로젝트의 실제 상태였습니다. 설정에는 3이 적혀 있는데 토픽 생성 스크립트는 다른 이름의 토픽을 만들고 있었습니다. 실제로 쓰는 토픽은 아무도 만들지 않아 브로커 기본값으로 자동 생성되고 있었습니다.

`fetch-min-bytes` 1MB도 그렇습니다. 초당 수천 건이 흐르는 시스템을 전제한 값입니다. 요청이 하루에 몇 번 오는 시스템에서는 매 폴마다 대기 시간만 붙습니다.

---

## 정리

- 정상 경로는 설정 몇 줄로 돕니다. 어려운 것은 실패했을 때이고, 기본값에 맡기면 대개 원하지 않는 쪽으로 굴러갑니다.
- 역직렬화기를 `ErrorHandlingDeserializer` 로 감싸지 않으면 깨진 메시지 한 건이 파티션을 영구히 멈춥니다.
- 배치 리스너는 `BatchListenerFailedException` 에 인덱스를 담아야 합니다. 안 그러면 한 건 실패가 배치 전체의 중복과 유실이 됩니다.
- 재시도는 간격을 두고, 다시 해도 소용없는 예외는 재시도 목록에서 뺍니다. 마지막은 DLT로 보냅니다.
- DLT 토픽은 미리 만들고 파티션을 -1로 보냅니다. 그리고 쌓이는 것을 누가 보는지 정해야 의미가 생깁니다.
- 중복은 사고가 아닙니다. at-least-once를 골랐으면 소비 쪽에서 막습니다. 업무 키로 유니크 제약을 걸고, 평상시에는 조회로 건너뜁니다.
- 앞의 것들은 프로젝트를 안 가리는 구조이고, 숫자는 파티션 수와 트래픽을 보고 정합니다. 참조에서 그대로 가져오면 안 맞습니다.
