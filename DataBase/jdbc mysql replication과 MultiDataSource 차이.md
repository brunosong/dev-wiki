---
tags:
  - replication
---

# jdbc:mysql:replication과 MultiDataSource 차이

> 관련 문서: [[리플리카]], [[JDBC 심화]]

`jdbc:mysql:replication`을 쓰면 JDBC 드라이버가 마스터와 슬레이브를 알아서 분리해 줍니다. 하지만 스프링 부트에서는 대부분 DataSource를 따로 분리해서 씁니다.

두 방식의 차이를 다음 순서로 정리했습니다.

1. `jdbc:mysql:replication`은 어떻게 동작하는지
2. 스프링 부트의 MultiDataSource 방식 (실습용 도커 컴포즈 구성 포함)
3. 실제로 소켓이 어떻게 맺히는지
4. 커넥션 객체가 어느 시점에 마스터와 슬레이브를 바꾸는지
5. 두 방식을 나란히 놓고 보기

애플리케이션 코드 관점에서 어느 쪽을 고를지는 [[리플리카]]에 정리했습니다. 여기서는 드라이버가 실제로 무엇을 하는지만 봅니다. 실습은 MySQL Connector/J 8.0.33 기준이고, 5.1과 다른 곳은 따로 적었습니다.

> [!info] 미리 알아둘 용어
> - **MASTER / SLAVE:** MySQL 공식 문서의 지금 이름으로는 source / replica입니다. 드라이버 소스에도 `sourceHosts`, `replicaHosts`처럼 새 이름이 쓰입니다.
> - **ReplicationConnectionProxy:** `jdbc:mysql:replication://` URL로 커넥션을 만들면 드라이버가 만드는 객체입니다. MASTER용 커넥션과 SLAVE용 커넥션을 둘 다 들고 있습니다.
> - **LoadBalancedConnectionProxy:** 여러 호스트 중 하나를 골라 붙는 커넥션입니다. ReplicationConnectionProxy 안의 MASTER 쪽, SLAVE 쪽이 각각 이것입니다.
> - **currentConnection:** ReplicationConnectionProxy가 "지금 쿼리를 보낼 곳"으로 가리키는 커넥션입니다. `setReadOnly`가 이 값을 바꿉니다.
> - **동적 프록시:** `java.lang.reflect.Proxy`로 런타임에 만든 객체입니다. 메서드 호출을 전부 `InvocationHandler` 하나로 모아 줍니다.
> - **MultiDataSource:** MASTER용과 SLAVE용 DataSource를 따로 만들고 애플리케이션이 골라 쓰는 방식입니다.
> - **netstat:** 소켓 연결 상태를 보는 명령입니다.

---

## 1. jdbc:mysql:replication은 어떻게 동작하나

`jdbc:mysql:replication`을 url로 쓰면 MySQL JDBC 드라이버가 자동으로 master와 slave를 나눠 처리합니다. 공식 예제를 보겠습니다.

```java
public class ReplicationDemo {

  public static void main(String[] args) throws Exception {
  
    Properties props = new Properties();

    // We want this for failover on the replicas
    props.put("autoReconnect", "true");

    // We want to load balance between the replicas
    props.put("roundRobinLoadBalance", "true");

    props.put("user", "foo");
    props.put("password", "password");

    Connection conn =
        DriverManager.getConnection("jdbc:mysql:replication://source,replica1,replica2,replica3/test",
            props);

    conn.setReadOnly(false);
    conn.setAutoCommit(false);
    conn.createStatement().executeUpdate("UPDATE some_table ....");
    conn.commit();

    conn.setReadOnly(true);

    ResultSet rs =
      conn.createStatement().executeQuery("SELECT a,b FROM alt_table");

     .......
  }
}
```

URL의 호스트 목록에서 첫 번째(`source`)가 MASTER, 나머지가 SLAVE입니다.

처음에는 "readOnly와 autoCommit이 false면 master로, readOnly가 true면 slave로 연결한다"고 적었는데, autoCommit은 기준이 아닙니다. 갈림길은 **readOnly 하나**입니다. 예제의 `setAutoCommit(false)`는 UPDATE를 트랜잭션으로 묶으려고 넣은 것뿐입니다. autoCommit이 true여도 readOnly가 false면 MASTER로 갑니다.

| readOnly | autoCommit | 가는 곳 |
|---|---|---|
| false | false | MASTER |
| false | true | MASTER |
| true | false | SLAVE |
| true | true | SLAVE |

예제의 두 속성도 짚어 둡니다.

- `autoReconnect`: 끊긴 커넥션을 다음 쿼리 때 다시 붙이는 옵션입니다. Connector/J 문서 스스로 쓰지 말라고 권하는 옵션입니다. 트랜잭션 중간에 끊겼다가 다시 붙으면 앞부분이 사라진 채로 이어질 수 있기 때문입니다. 커넥션 풀을 쓰면 풀의 커넥션 검증으로 대신합니다.
- `roundRobinLoadBalance`: 주석에는 "replica끼리 부하를 나누려고"라고 되어 있습니다. 그런데 8.x 소스에서 SLAVE 쪽 커넥션은 `LoadBalancedConnectionProxy`이고, 이것이 SLAVE를 고르는 방식은 `ha.loadBalanceStrategy`(기본값 `random`)가 정합니다. 이 속성이 replication 커넥션에 실제로 영향을 주는지는 확인 필요입니다.

### 드라이버 소스: URL 접두사로 갈라진다

드라이버 소스를 보면 URL 접두사로 갈라집니다. 아래는 Connector/J **5.1**(`com.mysql.jdbc.NonRegisteringDriver`)의 코드입니다.

```java
...
public Connection connect(String url, Properties info) throws SQLException {
        if (url == null) {
            throw SQLError.createSQLException(Messages.getString("NonRegisteringDriver.1"), "08001", (ExceptionInterceptor)null);
        } else if (StringUtils.startsWithIgnoreCase(url, "jdbc:mysql:loadbalance://")) {
            return this.connectLoadBalanced(url, info);
        } else if (StringUtils.startsWithIgnoreCase(url, "jdbc:mysql:replication://")) {
            return this.connectReplicationConnection(url, info);
        ...
}
...
```

실습에 쓴 8.0.33은 패키지가 `com.mysql.cj.jdbc`로 바뀌었고, 문자열을 직접 비교하는 대신 URL을 먼저 해석해서 종류(type)로 나눕니다. 4장 디버거 화면의 `ReplicationConnectionUrl`, `HostInfo`가 이 해석 결과입니다. 8.x `com.mysql.cj.jdbc.NonRegisteringDriver.connect()`를 줄이면 이렇습니다.

```java
public java.sql.Connection connect(String url, Properties info) throws SQLException {
    if (!ConnectionUrl.acceptsUrl(url)) {
        return null;   // 내 URL이 아니면 null. DriverManager가 다음 드라이버로 넘어감
    }
    ConnectionUrl conStr = ConnectionUrl.getConnectionUrlInstance(url, info);
    switch (conStr.getType()) {
        case SINGLE_CONNECTION:
            return ConnectionImpl.getInstance(conStr.getMainHost());
        case FAILOVER_CONNECTION:
            return FailoverConnectionProxy.createProxyInstance(conStr);
        case LOADBALANCE_CONNECTION:
            return LoadBalancedConnectionProxy.createProxyInstance(conStr);
        case REPLICATION_CONNECTION:
            return ReplicationConnectionProxy.createProxyInstance(conStr);
        default:
            return null;
    }
}
```

DNS SRV용 type(`..._DNS_SRV_CONNECTION`)과 예외 처리는 뺐습니다. 어느 버전이든 MySQL JDBC 드라이버 소스를 보면 url에 따라 생성하는 커넥션 객체가 다릅니다.

| URL | 만들어지는 커넥션 (8.x) | 소켓 |
|---|---|---|
| `jdbc:mysql://host/db` | `ConnectionImpl` | 1개 |
| `jdbc:mysql://host1,host2/db` | `FailoverConnectionProxy` | 1개 (붙은 곳이 죽으면 다음 호스트로) |
| `jdbc:mysql:loadbalance://host1,host2/db` | `LoadBalancedConnectionProxy` | 처음엔 1개, 바꿀 때마다 늘어날 수 있음 |
| `jdbc:mysql:replication://src,rep1/db` | `ReplicationConnectionProxy` | MASTER 1개 + SLAVE 1개 (3장) |

---

## 2. 스프링 부트의 MultiDataSource

스프링 부트로 리플리케이션을 처리할 때는 데이터소스를 여러 개 만들어서 씁니다.

```java
@Bean(MASTER_DATASOURCE)
public DataSource masterDataSource() {
    return DataSourceBuilder.create()
            .driverClassName(masterDriverClassName)
            .url(masterJdbcUrl)
            .username(masterUsername)
            .password(masterPassword)
            .build();
}

@Bean(SLAVE_DATASOURCE)
public DataSource slaveDataSource() {
    return DataSourceBuilder.create()
            .driverClassName(slaveDriverClassName)
            .url(slaveJdbcUrl)
            .username(slaveUsername)
            .password(slavePassword)
            .build();
}
```

드라이버 방식이 커넥션 객체 하나 안에서 갈라지는 것과 달리, 이쪽은 아예 DataSource가 두 개입니다. 그래서 커넥션 풀도 각각 따로 생깁니다. 여기서 `jdbcUrl`은 평범한 `jdbc:mysql://` URL이라, 드라이버는 리플리케이션을 전혀 모릅니다. 어느 DataSource를 쓸지는 `AbstractRoutingDataSource`와 `LazyConnectionDataSourceProxy`로 애플리케이션이 정합니다. 그 설정은 [[리플리카]] 3장에 있습니다.

같은 일을 두 방식으로 하면 커넥션이 이렇게 다르게 잡힙니다. 풀 크기는 둘 다 예제로 정한 값입니다.

| | 드라이버 방식 | MultiDataSource |
|---|---|---|
| DataSource | 1개 (`jdbc:mysql:replication://...`) | 2개 (master, slave) |
| HikariCP 풀 | 1개, 크기 20 | master 풀 5 + slave 풀 15 |
| 앱 한 대가 MASTER에 여는 소켓 | 20 | 5 |
| 앱 한 대가 SLAVE에 여는 소켓 | 20 | 15 |

### 도커 컴포즈로 MySQL Replication 구성

3장과 4장의 실습 환경입니다. MASTER는 호스트의 3306, SLAVE는 호스트의 3307로 열고, GTID 기반 복제로 붙입니다.

아래 파일과 명령은 직접 돌린 결과를 옮긴 것이 아니라 실습 환경을 다시 만들 수 있게 정리한 예시입니다. 처음 띄울 때 각 단계 결과를 확인 필요입니다. 실습 표 `testtable`의 원래 구조도 기록이 없어서, 아래는 예제용으로 만든 구조입니다.

`docker-compose.yml`

```yaml
services:
  mysql-source:
    image: mysql:8.0
    container_name: mysql-source
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root
    command:
      - --server-id=1
      - --log-bin=mysql-bin
      - --gtid-mode=ON
      - --enforce-gtid-consistency=ON

  mysql-replica:
    image: mysql:8.0
    container_name: mysql-replica
    ports:
      - "3307:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root
    command:
      - --server-id=2
      - --log-bin=mysql-bin
      - --gtid-mode=ON
      - --enforce-gtid-consistency=ON
    depends_on:
      - mysql-source
```

- `server-id`: 복제에 참여하는 서버마다 달라야 합니다. 같으면 복제가 안 붙습니다.
- `gtid-mode`, `enforce-gtid-consistency`: GTID로 "어디까지 받았나"를 서버가 스스로 계산하게 합니다. 그래서 binlog 파일 이름과 위치를 손으로 적을 필요가 없습니다.
- `read-only`는 여기서 켜지 않았습니다. 이미지의 초기화 스크립트가 시작할 때 root 계정을 만들어야 하는데, `super-read-only`를 시작 옵션으로 주면 그 작업까지 막힙니다. 복제를 붙인 다음 SQL로 켭니다.

```bash
docker compose up -d
```

MASTER에서 할 일입니다.

```bash
docker exec -it mysql-source mysql -uroot -proot
```

```sql
-- 이미지 초기화 때 생긴 binlog와 GTID 기록을 비움.
-- 안 비우면 SLAVE가 그 초기화 작업까지 따라 하려다 충돌할 수 있음
RESET MASTER;

-- 복제 전용 계정
CREATE USER 'repl'@'%' IDENTIFIED BY 'repl1234';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';

-- 애플리케이션 계정과 실습 표. 이것들은 binlog를 타고 SLAVE에도 그대로 생김
CREATE DATABASE songsworld;
CREATE USER 'song'@'%' IDENTIFIED BY '1234';
GRANT ALL ON songsworld.* TO 'song'@'%';

CREATE TABLE songsworld.testtable (
    id   BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    text VARCHAR(100) NOT NULL
);
INSERT INTO songsworld.testtable (text) VALUES ('test_ROW');
```

SLAVE에서 할 일입니다.

```bash
docker exec -it mysql-replica mysql -uroot -proot
```

```sql
RESET MASTER;

CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'mysql-source',
    SOURCE_PORT = 3306,
    SOURCE_USER = 'repl',
    SOURCE_PASSWORD = 'repl1234',
    SOURCE_AUTO_POSITION = 1,
    GET_SOURCE_PUBLIC_KEY = 1;

START REPLICA;

-- 복제가 아닌 쓰기는 root까지 전부 막음
SET GLOBAL super_read_only = ON;

SHOW REPLICA STATUS\G
```

- `SOURCE_HOST = 'mysql-source'`: SLAVE 컨테이너가 MASTER를 찾을 때는 호스트의 3306이 아니라 컴포즈 네트워크 안의 서비스 이름과 컨테이너 포트 3306을 씁니다.
- `GET_SOURCE_PUBLIC_KEY = 1`: MySQL 8.0의 기본 인증 방식(`caching_sha2_password`)은 SSL 없이 비밀번호를 보낼 때 서버의 공개키가 필요합니다. 이 옵션이 없으면 SSL을 안 쓰는 이 구성에서 복제 접속이 인증 에러로 실패합니다.
- `CHANGE REPLICATION SOURCE TO`, `START REPLICA`는 8.0.22~8.0.23부터 쓰는 이름입니다. 그 전 버전은 `CHANGE MASTER TO`, `START SLAVE`입니다.

예상되는 결과는 `SHOW REPLICA STATUS` 출력에서 아래 두 줄이 `Yes`인 것입니다.

```
Replica_IO_Running: Yes
Replica_SQL_Running: Yes
```

마지막으로 복제가 실제로 되는지 봅니다.

```sql
-- MASTER에서
INSERT INTO songsworld.testtable (text) VALUES ('from_source');

-- SLAVE에서 (조금 뒤)
SELECT * FROM songsworld.testtable;   -- 'from_source'가 보이면 복제 성공

-- SLAVE에서 쓰기를 해 보면
INSERT INTO songsworld.testtable (text) VALUES ('x');
-- ERROR 1290 (HY000): The MySQL server is running with the --super-read-only option ...
```

애플리케이션은 호스트에서 돌리니 `localhost:3306`(MASTER), `localhost:3307`(SLAVE)로 붙습니다. 3장의 URL이 이 구성입니다.

---

## 3. DB 커넥션 연결 확인

커넥션을 만들 때 어느 DB와 연결하는지 보겠습니다. 이 예제에서 마스터는 192.168.176.2, 슬레이브는 192.168.176.3입니다. 두 주소는 도커가 컴포즈 네트워크에서 컨테이너에 준 주소이고, 애플리케이션은 이 주소 대신 호스트의 `localhost:3306`, `localhost:3307`로 붙습니다.

```java
Connection conn =
                DriverManager.getConnection("jdbc:mysql:replication://localhost:3306,localhost:3307/songsworld",
                        props);

conn.setReadOnly(false);
conn.setAutoCommit(false);
conn.createStatement().executeUpdate("UPDATE testtable set text = 'UPDATE TEXT' WHERE text = 'test_ROW'");
conn.commit();

====================================================

Connection conn =
                DriverManager.getConnection("jdbc:mysql:replication://localhost:3306,localhost:3307/songsworld",
                        props);

ResultSet resultSet = conn.createStatement().executeQuery("SELECT * FROM testtable");
```

readOnly 설정을 바꿔 가며 비교해 보겠습니다.

### 현재 DB 소켓 상태

Master

```
> netstat -nao | grep 3306
tcp6       0      0 :::3306                 :::*                    LISTEN      off (0.00/0/0)
tcp6       0      0 :::33060                :::*                    LISTEN      off (0.00/0/0)
tcp6       0      0 192.168.176.2:3306      192.168.176.3:33814     ESTABLISHED keepalive (2011.17/0/0)
```

`tcp6       0      0 192.168.176.2:3306      192.168.176.3:33814     ESTABLISHED` 이 부분은 마스터와 슬레이브가 연결된 소켓이라 여기서는 신경 쓰지 않아도 됩니다. 정확히는 SLAVE의 I/O 스레드가 MASTER에 붙어서 binlog를 받아 가는 연결입니다. MASTER에서 `SHOW PROCESSLIST;`를 치면 이 연결이 `Binlog Dump GTID` 명령으로 보입니다. 33060은 MySQL X Protocol 포트라 이 실습과는 상관없습니다.

리눅스 `netstat`의 `-o`는 타이머를 보여 줍니다. 마지막 칸의 `keepalive (2011.17/0/0)`이 그것이고, 윈도우 `netstat`의 `-o`가 PID를 보여 주는 것과 뜻이 다릅니다.

Slave

```
> netstat -nao | grep 3306
tcp        0      0 192.168.176.3:33814     192.168.176.2:3306      ESTABLISHED keepalive (1823.70/0/0)
tcp6       0      0 :::3306                 :::*                    LISTEN      off (0.00/0/0)
tcp6       0      0 :::33060                :::*                    LISTEN      off (0.00/0/0)
```

첫 줄은 위의 같은 연결을 SLAVE 쪽에서 본 것입니다. 마찬가지로 애플리케이션과 연결된 것은 없습니다.

### ReadOnly 사용

Master

```
> netstat -nao | grep 3306
tcp6       0      0 :::3306                 :::*                    LISTEN      off (0.00/0/0)
tcp6       0      0 :::33060                :::*                    LISTEN      off (0.00/0/0)
tcp6       0      0 192.168.176.2:3306      192.168.176.3:33814     ESTABLISHED keepalive (1657.71/0/0)
tcp6       0      0 192.168.176.2:3306      192.168.176.1:49142     ESTABLISHED keepalive (7141.02/0/0)
```

Slave

```
> netstat -nao | grep 3306
tcp        0      0 192.168.176.3:33814     192.168.176.2:3306      ESTABLISHED keepalive (1688.65/0/0)
tcp6       0      0 :::3306                 :::*                    LISTEN      off (0.00/0/0)
tcp6       0      0 :::33060                :::*                    LISTEN      off (0.00/0/0)
tcp6       0      0 192.168.176.3:3306      192.168.176.1:40430     ESTABLISHED keepalive (7171.28/0/0)
```

새로 생긴 줄의 상대 주소가 둘 다 192.168.176.1입니다. 이 주소는 도커 네트워크의 게이트웨이, 즉 호스트 쪽입니다. 호스트에서 돈 애플리케이션의 연결이 도커의 포트 포워딩을 거쳐 들어오기 때문에 컨테이너 안에서는 이렇게 보입니다.

애플리케이션

```
> netstat -nao | findstr "3306"
  TCP    0.0.0.0:3306           0.0.0.0:0              LISTENING       6636
  TCP    127.0.0.1:3306         127.0.0.1:60438        ESTABLISHED     6636
  TCP    127.0.0.1:60438        127.0.0.1:3306         ESTABLISHED     4208
  TCP    [::]:3306              [::]:0                 LISTENING       6636
  TCP    [::1]:3306             [::]:0                 LISTENING       27308
> netstat -nao | findstr "3307"
  TCP    0.0.0.0:3307           0.0.0.0:0              LISTENING       6636
  TCP    127.0.0.1:3307         127.0.0.1:60436        ESTABLISHED     6636
  TCP    127.0.0.1:60436        127.0.0.1:3307         ESTABLISHED     4208
  TCP    [::]:3307              [::]:0                 LISTENING       6636
  TCP    [::1]:3307             [::]:0                 LISTENING       27308
```

PID 4208이 자바 애플리케이션이고, 3306과 3307 양쪽에 하나씩 ESTABLISHED가 있습니다. 3306과 3307을 같은 PID 6636이 듣고 있으니 6636은 MySQL이 아니라 도커의 포트 포워딩 프로세스로 보입니다. PID 27308이 무엇인지는 이 기록만으로는 알 수 없어서 확인 필요입니다(`tasklist | findstr 27308`).

JDBC 드라이버가 두 커넥션을 모두 만듭니다.

### ReadOnly 사용 안 함

위와 똑같이 두 개씩 커넥션을 만들어 씁니다. 정리하면 이렇습니다.

- 커넥션을 생성할 때 마스터와 슬레이브에 동시에 소켓으로 연결합니다.
- 커넥션 객체 하나에 커넥션(소켓) 두 개를 연결시킨 것으로 보입니다.

즉 `Connection` 하나가 소켓 하나라는 통념이 이 방식에서는 깨집니다. readOnly를 바꿔도 소켓을 새로 맺는 게 아니라 이미 열려 있는 두 소켓 중 하나를 가리키게 바꾸는 것입니다. 8.x 소스에서도 `ReplicationConnectionProxy` 생성자가 MASTER 쪽 커넥션과 SLAVE 쪽 커넥션을 둘 다 바로 만듭니다.

### SLAVE가 여러 대면 소켓은 몇 개인가

실습은 SLAVE가 한 대라 "MASTER 하나, SLAVE 하나"였습니다. SLAVE가 세 대면 처음부터 세 대에 다 붙지는 않습니다. SLAVE 쪽은 `LoadBalancedConnectionProxy` 하나이고, 이것은 처음에 SLAVE 한 대만 골라 붙습니다. 4장 디버거 화면에서 `liveConnections`의 `size = 1`이 그것입니다. 다른 SLAVE로 바꿀 일이 생기면(트랜잭션 경계에서 다시 고를 때) 그때 그 SLAVE에 새로 붙고, 붙은 커넥션은 `liveConnections`에 쌓아 두고 다시 씁니다.

| 구성 | 커넥션 하나가 처음 여는 소켓 | 오래 쓰면 |
|---|---|---|
| MASTER 1 + SLAVE 1 (실습) | 2 | 2 |
| MASTER 1 + SLAVE 3 | 2 (MASTER 1 + SLAVE 중 1) | 최대 4 |

### 큰 서비스에서는

풀까지 곱하면 차이가 커집니다. API 서버 300대가 각각 `jdbc:mysql:replication://` URL로 HikariCP 풀 30을 잡았다고 하겠습니다.

| | 계산 | MASTER가 받는 커넥션 |
|---|---|---|
| 드라이버 방식, 풀 30 | 300대 × 30 | 9,000 |
| MultiDataSource, master 풀 5 + slave 풀 25 | 300대 × 5 | 1,500 |

드라이버 방식은 커넥션 하나하나가 MASTER 소켓을 들고 있어서, 읽기만 하는 커넥션도 MASTER의 커넥션 자리를 차지합니다. 읽기가 대부분인 서비스일수록 이 낭비가 큽니다. MultiDataSource는 MASTER 풀을 쓰기 양에 맞춰 따로 작게 잡을 수 있습니다.

---

## 4. 애플리케이션 테스트

### Q

Connection 객체는 무엇을 쓸까요?

### A

`Connection conn`에서 가져온 객체는 `com.mysql.cj.jdbc.ha.ReplicationConnectionProxy`입니다. 더 정확히 말하면 `conn` 자체는 `java.lang.reflect.Proxy`로 만든 동적 프록시(`$Proxy`)이고, 그 프록시의 `InvocationHandler`(디버거에서 `h` 필드)가 `ReplicationConnectionProxy`입니다. 아래 화면은 그 handler 안을 펼친 것입니다.

![[jdbc mysql replication과 MultiDataSource 차이 01.png]]

Master인 localhost:3306이 `sourceHosts`로, Slave인 localhost:3307이 `replicaHosts`로 쓰이고 있습니다. URL에서 첫 호스트가 `sourceHosts`, 나머지가 `replicaHosts`로 들어간 것입니다.

아무 설정 없이 바로 쓰면 readOnly가 false라 마스터에서 셀렉트를 하게 됩니다. 처음에는 이걸 "`mysql-connector-java:8.0.33`을 쓰는 상태에서는"이라고 적었는데, 버전 문제가 아닙니다. JDBC 커넥션은 원래 readOnly가 false로 시작합니다. 참고로 메이븐 좌표 `mysql:mysql-connector-java`는 8.0.31부터 `com.mysql:mysql-connector-j`로 바뀌었고, 옛 좌표는 새 좌표로 넘겨 주는 껍데기로 남아 있습니다.

### Q

그럼 어느 시점에 마스터로 갈지 슬레이브로 갈지 결정할까요?

### A

ReadOnly를 true로 해서 Slave로 가야 하는 상황을 보겠습니다.

```java
Connection conn =
        DriverManager.getConnection("jdbc:mysql:replication://localhost:3306,localhost:3307/songsworld",
                props);

//기본 상태
System.out.println(conn);

//슬레이브로 가기위한 변경
conn.setReadOnly(true);

//현재 상태
System.out.println(conn);
```

`conn.currentConnection`을 보면 데이터를 전송할 DB 정보를 가지고 있습니다. 기본 상태는 마스터인 localhost:3306입니다.

![[jdbc mysql replication과 MultiDataSource 차이 02.png]]

화면을 보면 `currentConnection`도 `$Proxy0`이고, handler(`h`)가 `LoadBalancedConnectionProxy`입니다. MASTER 쪽 커넥션 자체가 "MASTER 호스트 목록 중 하나에 붙는 로드밸런싱 커넥션"이라서 그렇습니다. 그 안의 `liveConnections`에 실제로 붙은 `localhost:3306 -> ConnectionImpl`이 하나 들어 있습니다. 소켓을 가진 진짜 커넥션은 이 `ConnectionImpl`입니다.

setReadOnly(true)로 바꾸고 다시 보면 이렇습니다.

![[jdbc mysql replication과 MultiDataSource 차이 03.png]]

슬레이브인 localhost:3307로 바뀐 것을 확인할 수 있습니다. 같은 객체 안의 호스트 값이 바뀐 게 아니라, 미리 만들어 둔 SLAVE 쪽 로드밸런싱 커넥션으로 `currentConnection`이 갈아 끼워진 것입니다(소스는 아래). 두 화면은 `transactionStartTime` 값을 보면 서로 다른 실행에서 찍은 것이라, 객체 주소를 비교해서 이걸 확인할 수는 없습니다. 한 번 실행 안에서 `setReadOnly` 앞뒤로 `currentConnection` 주소를 비교해 보면 바로 보입니다.

| 시점 | `currentConnection` | 그 안의 `liveConnections` |
|---|---|---|
| `getConnection()` 직후 | MASTER 쪽 `LoadBalancedConnectionProxy` | `localhost:3306` |
| `setReadOnly(true)` 뒤 | SLAVE 쪽 `LoadBalancedConnectionProxy` | `localhost:3307` |
| 다시 `setReadOnly(false)` 하면 | MASTER 쪽으로 돌아감 | `localhost:3306` |

결정 시점은 쿼리를 날릴 때가 아니라 `setReadOnly`를 부른 순간입니다. 스프링의 트랜잭션 매니저가 트랜잭션을 시작할 때 `setReadOnly`를 먼저 부르고 그다음 `setAutoCommit(false)`를 부르기 때문에, 트랜잭션이 시작되기 전에 갈 곳이 정해집니다.

### setReadOnly 소스 따라가기

setReadOnly의 상태에 따라 `currentConnection` 값이 바뀝니다. 소스로 확인하면 이렇습니다.

`ReplicationMySQLConnection`의 `setReadOnly`

```java
public void setReadOnly(boolean readOnlyFlag) throws SQLException {
      try {
          this.getThisAsProxy().setReadOnly(readOnlyFlag);
      } catch (CJException var3) {
          throw SQLExceptionsMapping.translateException(var3, this.getExceptionInterceptor());
      }
  }
```

`ReplicationConnectionProxy`(위의 `this.getThisAsProxy`)의 `setReadOnly`

```java
public synchronized void setReadOnly(boolean readOnly) throws SQLException {
        boolean switched;
        SQLException exceptionCaught;
        if (readOnly) {
            if (!this.isReplicasConnection() || this.currentConnection.isClosed()) {
                switched = true;
                exceptionCaught = null;

                try {
                    switched = this.switchToReplicasConnection();
                    ...
}
```

`setReadOnly`에 따라 커넥션을 바꿔 줍니다. 위 코드는 디컴파일한 앞부분만 옮긴 것이라, 뒷부분을 줄여서 뜻만 적으면 이렇습니다. 세부 줄은 버전마다 조금씩 다릅니다.

```java
public synchronized void setReadOnly(boolean readOnly) throws SQLException {
    if (readOnly) {
        // 이미 SLAVE 쪽이면 아무것도 안 함
        if (!isReplicasConnection() || currentConnection.isClosed()) {
            boolean switched = switchToReplicasConnection();        // SLAVE로 갈아 끼움
            if (!switched && readFromSourceWhenNoReplicas) {
                switchToSourceConnection();                          // SLAVE가 다 죽었으면 MASTER로
            }
        }
    } else {
        // 이미 MASTER 쪽이면 아무것도 안 함
        if (!isSourceConnection() || currentConnection.isClosed()) {
            switchToSourceConnection();                              // MASTER로 갈아 끼움
        }
    }
    this.readOnly = readOnly;
}
```

`switchToReplicasConnection()` 안에서는 지금 커넥션의 autoCommit, 격리 수준, 현재 데이터베이스 같은 세션 상태를 SLAVE 쪽 커넥션에 옮긴 다음(`syncSessionState`) `currentConnection`을 바꿉니다. 그래서 `setReadOnly(true)` 전에 `setAutoCommit(false)`를 해 뒀어도 SLAVE 쪽에서 그대로 이어집니다.

호출이 어떻게 흘러가는지 한 줄로 이으면 이렇습니다.

| 순서 | 어디 | 하는 일 |
|---|---|---|
| 1 | `conn.setReadOnly(true)` | `conn`은 동적 프록시라 handler로 넘어감 |
| 2 | `ReplicationConnectionProxy.invoke()` | 호출을 `ReplicationMySQLConnection`에 넘김 |
| 3 | `ReplicationMySQLConnection.setReadOnly()` | 다시 `getThisAsProxy().setReadOnly()` 호출 |
| 4 | `ReplicationConnectionProxy.setReadOnly()` | `switchToReplicasConnection()` |
| 5 | `switchToReplicasConnection()` | 세션 상태 옮기고 `currentConnection = replicasConnection` |
| 6 | 다음 `createStatement()` | `currentConnection`(SLAVE 쪽)으로 감 |

---

## 5. 두 방식 나란히 놓기

| | `jdbc:mysql:replication` | MultiDataSource (`AbstractRoutingDataSource`) |
|---|---|---|
| 누가 고르나 | 드라이버 | 애플리케이션 (스프링) |
| DataSource와 풀 | 1개 | master용, slave용 따로 |
| 커넥션 하나의 소켓 | MASTER 1 + SLAVE 1 이상 | 1 |
| 기준 | `setReadOnly` 값 | `determineCurrentLookupKey()`가 돌려준 키 (보통 readOnly 트랜잭션 여부) |
| 고르는 시점 | `setReadOnly`를 부른 순간 | 첫 쿼리 때 (`LazyConnectionDataSourceProxy`) |
| SLAVE 여러 대 | 드라이버가 나눠 줌 (기본 `random`) | 직접 구현하거나 앞단 프록시, 관리형 reader 엔드포인트 |
| "최근 쓴 사용자는 master로" 같은 규칙 | 넣기 어려움 | `determineCurrentLookupKey()`에 넣음 |
| 쓸 수 있는 DB | MySQL Connector/J 전용 (MariaDB 드라이버에도 `jdbc:mariadb:replication://`이 따로 있음) | 드라이버와 상관없음 |
| MASTER 커넥션 수 | 풀 전체 크기만큼 | master 풀 크기만큼 |

어느 쪽이든 기준이 결국 readOnly라는 점은 같습니다. 그래서 `@Transactional(readOnly = true)`를 빠뜨리거나, 같은 클래스 안에서 불러서 애노테이션이 안 먹는 문제는 두 방식에 똑같이 생깁니다. 이 함정들은 [[리플리카]] 4장과 6장에 정리했습니다.

---

## 정리

- `jdbc:mysql:replication://`을 쓰면 드라이버가 `ReplicationConnectionProxy`를 만들어 줍니다. 일반 커넥션 객체가 아닙니다. 정확히는 동적 프록시이고, 그 handler가 `ReplicationConnectionProxy`입니다.
- 이 프록시는 커넥션을 만들 때 마스터와 슬레이브에 소켓을 동시에 열어 두고, `setReadOnly` 값에 따라 `currentConnection`이 가리키는 대상을 바꿉니다. 기준은 readOnly 하나이고 autoCommit은 상관없습니다.
- MASTER 쪽, SLAVE 쪽 커넥션은 각각 `LoadBalancedConnectionProxy`입니다. SLAVE가 여러 대면 처음엔 한 대에만 붙고, 다른 SLAVE는 바꿀 때 붙습니다.
- 기본값은 readOnly=false라 아무 설정 없이 쓰면 SELECT도 마스터로 갑니다. 드라이버 버전과 상관없는 JDBC 기본값입니다.
- 5.1은 `com.mysql.jdbc`, 8.x는 `com.mysql.cj` 패키지입니다. 8.x는 URL을 먼저 해석해서 type으로 커넥션 종류를 나눕니다.
- MultiDataSource 방식은 DataSource 자체가 둘이라 커넥션 풀도 따로 생깁니다. 대신 라우팅 기준을 직접 정할 수 있고, MASTER 커넥션 수를 쓰기 양에 맞춰 작게 잡을 수 있습니다.

---

## 셀프 체크

> [!quote] 한 줄 요약
> 드라이버 방식은 커넥션 하나에 소켓 둘을 열어 두고 `setReadOnly`로 갈아 끼우고, MultiDataSource는 풀을 둘 두고 스프링이 고릅니다.

외울 골격:

1. URL 접두사 `jdbc:mysql:replication://` → `ReplicationConnectionProxy` (동적 프록시의 handler)
2. 첫 호스트가 MASTER, 나머지가 SLAVE
3. 커넥션 생성 때 MASTER, SLAVE 소켓을 둘 다 엶
4. `setReadOnly(true)` 순간 `currentConnection`을 SLAVE 쪽으로 교체 (세션 상태도 옮김)
5. 기준은 readOnly 하나, 기본값 false라 그냥 쓰면 전부 MASTER
6. 큰 서비스에서는 MASTER 커넥션 수가 풀 전체만큼 늘어나는 게 단점

> [!question]- `setReadOnly(false)`, `setAutoCommit(true)` 상태에서 SELECT는 어디로 가나요?
> MASTER입니다. 기준은 readOnly 하나이고 autoCommit은 상관없습니다.

> [!question]- 커넥션 풀 크기 20에 `jdbc:mysql:replication://` URL을 쓰면 MASTER에는 소켓이 몇 개 붙나요? (SLAVE 1대)
> 20개입니다. 풀 커넥션 하나하나가 MASTER 소켓과 SLAVE 소켓을 둘 다 열기 때문에 SLAVE에도 20개가 붙습니다.

> [!question]- MASTER/SLAVE를 고르는 건 쿼리를 날릴 때인가요?
> 아닙니다. `setReadOnly`를 부른 순간 `currentConnection`이 바뀝니다. 이후 쿼리는 그 커넥션으로 갑니다.

> [!question]- 디버거에서 `currentConnection`이 `LoadBalancedConnectionProxy`로 보이는 이유는?
> MASTER 쪽과 SLAVE 쪽이 각각 "호스트 목록 중 하나에 붙는 로드밸런싱 커넥션"이기 때문입니다. 실제 소켓은 그 안 `liveConnections`의 `ConnectionImpl`이 가집니다.

> [!question]- 도커로 복제를 붙일 때 `GET_SOURCE_PUBLIC_KEY = 1`은 왜 넣나요?
> MySQL 8.0 기본 인증 방식 `caching_sha2_password`는 SSL 없이 비밀번호를 보낼 때 서버 공개키가 필요합니다. 이 옵션이 없으면 SSL 없는 구성에서 복제 접속이 인증 에러로 실패합니다.

> [!question]- 읽기가 대부분인 큰 서비스에서 MultiDataSource가 유리한 점 하나는?
> MASTER 커넥션 수를 master 풀 크기로 따로 작게 잡을 수 있습니다. 드라이버 방식은 읽기 전용으로 쓰는 커넥션도 MASTER 소켓을 하나씩 들고 있습니다.
