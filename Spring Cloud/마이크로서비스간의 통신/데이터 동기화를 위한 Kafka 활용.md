# 데이터 동기화를 위한 Kafka 활용

카프카는 Apache Software Foundation의 오픈 소스 메시지 브로커 프로젝트입니다. Scala로 만들어졌습니다.

카프카가 나오기 전 데이터 연동은 이런 문제가 있었습니다.

- End-to-End 연결 방식의 아키텍처
- 데이터 연동의 복잡성 증가 (HW, 운영체제, 장애 등)
- 서로 다른 데이터 Pipeline 연결구조
- 확장이 어려운 구조

카프카는 이 문제를 이렇게 풀었습니다.

- 모든 시스템으로 데이터를 실시간 전송하여 처리할 수 있는 시스템
- 데이터가 많아지더라도 확장이 용이한 시스템
- Producer/Consumer 분리
- 메시지를 여러 Consumer 에게 허용
- 높은 처리량을 위한 메시지 최적화
- Scale-out 가능
- Eco-system

Kafka Broker

- 실행 된 Kafka 애플리케이션 서버
- 3대 이상의 Broker Cluster 구성
- Zookeeper 연동
    - 역할 : 메타테이터 (Broker ID, Contoller ID 등) 저장
    - Controller 정보 저장
- N 개 Broker 중 1대는 Controller 기능 수행
    - Contoller 역할
        - 각 Broker 에게 담당 파티션 할당 수행
        - Broker 정상 동작 모니터링 관리

---

## 1. 카프카 설치

[https://kafka.apache.org/downloads](https://kafka.apache.org/downloads)    다운로드

[https://cwiki.apache.org/confluence/display/KAFKA/Clients](https://cwiki.apache.org/confluence/display/KAFKA/Clients)   카프카 위키

/config 안에 각종 카프카 설정 파일이 존재함

/bin 실행파일들이 존재함

---

## 2. 카프카 실행

`$KAFKA_HOME/bin/zookeeper-server-start.sh`  주키퍼 시작 쉘

`$KAFKA_HOME/bin/zookeeper-server-stop.sh`  주키퍼 정지 쉘

`$KAFKA_HOME/bin/kafka-server-start.sh`  카프카 시작 쉘

`$KAFKA_HOME/bin/kafka-server-stop.sh`  카프카 정지 쉘

- Zookeeper 및 Kafka 서버 구동
    - `$KAFKA_HOME/bin/zookeeper-server-start.sh $KAFKA_HOME/config/zookeeper.properties`
    - `$KAFKA_HOME/bin/kafka-server-start.sh $KAFKA_HOME/config/server.properties`
    - start 시 프로퍼티를 옵션으로 넣어줍니다.

- Topic 생성
    - `$KAFKA_HOME/bin/kafka-topics.sh --create --topic quickstart-events --bootstrap-server localhost:9092 --partitions 1`

- Topic 목록 확인
    - `$KAFKA_HOME/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list`

- Topic 정보 확인
    - `$KAFKA_HOME/bin/kafka-topics.sh --describe --topic quickstart-events --bootstarp-server localhost:9092`

![[데이터 동기화를 위한 Kafka 활용 01.png]]

토픽(테이블)을 만들고 토픽 리스트를 검색

- 메시지 생산 (topic이 생산된 시점에서 테스트를 해볼 수 있습니다.)
    - `$KAFKA_HOME/bin/kafka-console-producer.sh --broker-list localhost:9092 --topic quickstart-events`

- 메시지 소비
    - `$KAFKA_HOME/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic quickstart-events --from-beginning`

- 주키퍼는 카프카를 관리해주는 코디네이터다
- `-bootstrap-server` 는 브로커에 위치를 알려주는 것입니다.

---

## 3. OrderService Maria DB 로 변경

도커로 Maria DB 만들기

`docker run --detach --name mariadb -p 3306:3306 --env MARIADB_USER=brunosong --env MARIADB_PASSWORD=song1234 --env MARIADB_ROOT_PASSWORD=my-song1234  mariadb:latest`

도커 mariadb 로 접속합니다.

`docker exec -it mariadb /bin/bash`

root 로 접속해서 외부에서 접속할 수 있도록 변경합니다.

`mariadb -u root -p`

`use mysql;`

`SET PASSWORD FOR 'root'@'%' = PASSWORD( 'my-song1234' );`

이제 root로 외부 접속이 가능해집니다.

---

## 4. Kafka Connect

- kafka connect 를 통해 데이터를 Import/Export 가능
- 코드 없이 설정만으로 데이터를 이동
- Standalone mode, Distributed mode 지원
    - Restful Api 통해 지원
    - Stream 또는 Batch 형태로 데이터 전송 가능
    - 커스텀 Connector 를 통한 다양한 Plugin 제공 (file, s3, Hive, Mysql, etc …)

전체 흐름은 SourceSystem → KafkaConnect Source → Kafka Cluster → Kafka Connect Sink → Target System(S3, mysql 등) 입니다.

---

## 5. Kafka Connect 설치

### 5.1 다운로드

```bash
curl -O http://packages.confluent.io/archive/6.1/confluent-community-6.1.0.tar.gz
curl -O http://packages.confluent.io/archive/5.5/confluent-community-5.5.2-2.12.tar.gz
```

압축을 푼 경로를 `$KAFKA_CONNECT_HOME` 으로 잡습니다.

### 5.2 설정

`$KAFKA_CONNECT_HOME/etc/kafka/connect-distributed.properties` 를 씁니다.

### 5.3 실행

```bash
./bin/connect-distributed ./etc/kafka/connect-distributed.properties
```

### 5.4 Topic 목록 확인

```bash
./bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

---

## 6. 윈도우에서 Kafka Connect 실행

윈도우 환경에서

`./bin/windows/connect-distributed.bat ./etc/kafka/connect-distributed.properties`

입력하게 되면

`Classpath is empty. Please build the project first e.g. by running 'gradlew jarAll'`

이런 오류가 뜹니다. 환경에 따라 안 뜰 수도 있습니다.

해결 방법은 `/bin/windows/kafka-run-class.bat`   파일을 수정해줘야 합니다.

```bat
rem classpath addition for LSB style path
if exist %BASE_DIR%\share\java\kafka\* (
call:concat %BASE_DIR%\share\java\kafka\*
)
```

이 부분을  `for core` 로 검색해서 그 위쪽 부분에 넣어주면 됩니다.

그리고 다시 실행 해보니 `java.io.FileNotFoundException: C:\DEV\KAFKA\confluent\config\connect-log4j.properties (지정된 경로를 찾을 수 없습니다)`

이런 오류가 발생하는데 이 부분은 `connect-distributed.bat` 파일에 들어가 경로를 /config → /etc/kafka 로 변경하면 해결됩니다.

`./bin/windows/connect-distributed.bat ./etc/kafka/connect-distributed.properties`를 실행시키면 8083포트로 Connect가 작동이 됩니다.

토픽의 목록을 확인해 보면 connect-* 가 정상적으로 만들어졌습니다.

![[데이터 동기화를 위한 Kafka 활용 02.png]]

---

## 7. Kafka Connect JDBC 설치

작업에 순서는 다음과 같습니다.

1. [Confluent Hub](https://www.confluent.io/hub/confluentinc/kafka-connect-jdbc)에서 jdbc Connector를 내려받습니다.

    압축을 해제합니다.

    ![[데이터 동기화를 위한 Kafka 활용 03.png]]

2. Kafka Connect 의 `$KAFKA_CONNECT_HOME/etc/kafka/connect-distributed.properties` 끝 부분에 쪽에 있는 `plugin.path` 에 `$HOME\confluentinc-kafka-connect-jdbc-10.7.4\lib\` 경로를 입력 지정하여 jdbc Connector의 라이브러리를 Kafka Connect 가 사용 할 수 있게 해줍니다.

3. .m2로 들어가서 `mariadb-java-client-2.7.4.jar` 파일을 복사한 후 `$KAFKA_CONNECT_HOME\share\java\kafka\` 에 복사를 합니다.

제대로 추가가 됐는지 확인 하려면 `http://localhost:8083/connector-plugins` 을 요청합니다.

![[데이터 동기화를 위한 Kafka 활용 04.png]]

`"class": "io.confluent.connect.jdbc.JdbcSourceConnector"` 가 정상적으로 등록됐습니다.

---

## 8. Kafka Source Connect 테스트

POSTMAN을 활용해서 요청을 날립니다.

Kafka Source Connect 를 추가합니다.

```json
{
    "name" : "my-source-connect",
    "config" : {
        "connector.class":"io.confluent.connect.jdbc.JdbcSourceConnector",
        "connection.url":"jdbc:mariadb://localhost:3306/mydb",
        "connection.user":"root",
        "connection.password":"my-song1234",
        "mode" : "incrementing",
        "incrementing.column.name" : "id",
        "table.whitelist" : "users",
        "topic.prefix" : "my_topic_",
        "tasks.max" : "1"
    }
}
```

![[데이터 동기화를 위한 Kafka 활용 05.png]]

이런 장애가 난다면 플러그인 경로가 제대로 잡히지 않은 것입니다.

(윈도우에서 / 를 하나만 쓰면 동작하지 않아 // 두 개로 바꾸니 정상 동작했습니다.)

예) `plugin.path=C:\\DEV\\KAFKA\\confluentinc-kafka-connect-jdbc-10.7.4\\lib`

그리고 `connection.url` 을 `connector.url` 이라고 잘못 적어서 계속 에러가 났습니다.

---

### 8.1 다시 시도

![[데이터 동기화를 위한 Kafka 활용 06.png]]

제대로 등록됐는지 확인해 봅니다.

![[데이터 동기화를 위한 Kafka 활용 07.png]]

![[데이터 동기화를 위한 Kafka 활용 08.png]]

소스 커넥터 하나를 등록했습니다.

### 8.2 DB에 INSERT해서 Kafka에 topic이 생겼는지 확인

기존 topic 리스트

![[데이터 동기화를 위한 Kafka 활용 09.png]]

생성되길 기대했던 `my_topic_` 으로 시작하는 topic이 아직 없습니다.

테이블에 INSERT 합니다

`insert into users(user_id,pwd,name) values ('admin',"admin1111","Brunosong");`

그리고 다시 topic을 조회합니다.

![[데이터 동기화를 위한 Kafka 활용 10.png]]

my_topic_users 라는 topic이 생겼습니다.

그럼 이제 `kafka-console-consumer.sh` 로 컨슈머에서 보여지는지 확인해 보겠습니다

![[데이터 동기화를 위한 Kafka 활용 11.png]]

INSERT를 할 때마다 값이 들어오는 것을 확인할 수 있습니다.

여기까지가 SourceSystem → KafkaConnect Source → Kafka Cluster 구간입니다.

이제 Kafka Connect Sink → Target System 을 구현해 보겠습니다.

---

## 9. Connector 관리 API

connector 목록 조회

```bash
curl -X GET "http://localhost:8083/connectors/"
```

connector 상세 정보 조회

```bash
curl -X GET "http://localhost:8083/connectors?expand=status&expand=info"
```

connector config 조회

- GET 으로도 동일하게 동작함

```bash
curl -X PUT "http://localhost:8083/connectors/{connector_name}/config
```

특정 connector 상태 조회

```bash
curl -X GET "http://localhost:8083/connectors/{connector_name}/status"
```

connector 재시작

- ※ task는 재시작되지 않음

```bash
curl -X POST "http://localhost:8083/connectors/{connector_name}/restart"
```

connector 일시중지 (pause)

- 비동기 방식이므로 상태 조회시 바로 PAUSE 를 리턴하지 않을 수 있음

```bash
curl -X PUT "http://localhost:8083/connectors/{connector_name}/pause"
```

connector 복귀 (resume)

- pause 상태인 connector 를 복귀시킵니다.
- 비동기 방식이므로 상태 조회시 바로 RUNNING을 리턴하지 않을 수 있음

connector 삭제

```bash
curl -X DELETE "http://localhost:8083/connectors/{connector_name}
```

---

## 10. Kafka Sink Connect 테스트

카프카 싱크 커넥트 등록

```json
{
    "name" : "my-sink-connect",
    "config" : {
        "connector.class":"io.confluent.connect.jdbc.JdbcSinkConnector",
        "connection.url":"jdbc:mariadb://localhost:3306/mydb",
        "connection.user":"root",
        "connection.password":"my-song1234",
        "auto.create" : "true",
        "auto.evolve" : "true",
        "delete.enabled" : "false",
        "tasks.max" : "1",
        "topics" : "my_topic_users"
    }
}
```

여기서 중요한 건 `"topics" : "my_topic_users"` 이 부분으로써 `users` 테이블에 자료를 넣게 되면 my_topic_users  topic에 자료가 쌓이게 됩니다. 그 부분을 이용하겠다고 선언한 것입니다.

![[데이터 동기화를 위한 Kafka 활용 12.png]]

정상적으로 등록되었습니다.

디비를 확인해보면 my_topic_users 라는 테이블이 생겼습니다.

![[데이터 동기화를 위한 Kafka 활용 13.png]]

users 테이블을 조회 해보면 이렇습니다.

![[데이터 동기화를 위한 Kafka 활용 14.png]]

my_topic_users 테이블을 조회 해보면

![[데이터 동기화를 위한 Kafka 활용 15.png]]

그전에 입력했었던 값들이 카프카 topic에 저장되어 있었기 때문에 그 값들이 입력이 되었습니다.

먼저 `my_topic_users` 에 값을 넣어보면

```sql
INSERT INTO mydb.my_topic_users (id,user_id, pwd, name, created_at)
VALUES(222 ,"test", "test1234", "테스터1", now());
```

`my_topic_users`에는 insert 되었지만 `users` 테이블에는 변화가 없습니다.

그럼 `users` 에 값을 넣어보겠습니다

```sql
INSERT INTO users( id,user_id, pwd, name, created_at)
VALUES(333 ,"test33333", "test1234", "테스터3", now());
```

`users 테이블`

![[데이터 동기화를 위한 Kafka 활용 16.png]]

`my_topic_users 테이블`

![[데이터 동기화를 위한 Kafka 활용 17.png]]

`users` 테이블에 값을 넣게 되면 `my_topic_users` 에 값이 추가가 됩니다.

정상적으로 작동을 하는 것 같습니다.
