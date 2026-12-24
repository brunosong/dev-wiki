---
tags:
  - JDBC
---

# JDBC 심화

> 관련 문서: [[jdbc mysql replication과 MultiDataSource 차이]], [[리플리카]]

JDBC가 커넥션을 어떻게 만들어 주는지 소스와 소켓 상태로 따라가 봤습니다. 다음 순서로 정리했습니다.

1. JDBC와 드라이버가 어떻게 등록되는지
2. 실제로 TCP 연결이 어떻게 맺히고 끊기는지
3. 커넥션을 닫지 않으면 어떻게 되는지

실습은 윈도우 PC에서 했고, 1장은 H2와 MariaDB 드라이버, 2장과 3장은 로컬 PostgreSQL로 했습니다.

> [!info] 미리 알아둘 용어
> - **JDBC:** 자바가 DB와 이야기하는 표준 API(`java.sql` 패키지의 인터페이스 묶음)입니다. 통신 프로토콜이 아닙니다.
> - **JDBC 드라이버:** `java.sql.Driver` 인터페이스를 DB 벤더가 구현한 라이브러리입니다.
> - **DriverManager:** 등록된 드라이버 목록을 들고 있다가, URL을 받으면 맞는 드라이버를 찾아 커넥션을 만들어 주는 JDK 클래스입니다.
> - **ServiceLoader:** jar 안의 `META-INF/services/인터페이스이름` 파일을 읽어서 구현 클래스를 찾아 주는 JDK 기능입니다. 드라이버 자동 등록이 이걸로 됩니다.
> - **DBCP:** DataBase Connection Pool. 커넥션을 미리 만들어 두고 빌려 쓰는 방식입니다. 여기서는 HikariCP를 씁니다.
> - **netstat:** 소켓 연결 상태를 보는 명령입니다.
> - **TIME_WAIT:** TCP 연결을 먼저 끊은 쪽이 연결을 닫은 뒤에도 한동안 소켓을 남겨 두는 상태입니다.
> - **커넥션 누수:** 풀에서 빌린 커넥션을 `close()`하지 않아 풀로 돌아가지 않는 것입니다.

---

## 1. JDBC 분석

JDBC라는 인터페이스로 필요한 정보를 얻어옵니다. JDBC는 인터페이스이기 때문에 구현체가 필요한데, 그 구현체는 DB를 만든 업체에서 제공합니다. (MySQL, Oracle 등)

업체에서 만든 구현체를 JDBC 드라이버라고 부릅니다.

![[JDBC 심화 01.png]]

애플리케이션은 `Connection`, `Statement`, `ResultSet` 인터페이스만 보고 코드를 짭니다. DB를 MySQL에서 PostgreSQL로 바꿔도 애플리케이션 코드는 그대로 두고 드라이버 jar와 URL만 바꿉니다. 이게 JDBC가 인터페이스인 이유입니다.

```java
// 이 코드는 어느 DB 드라이버가 붙어 있든 그대로입니다. 바뀌는 건 URL뿐입니다.
try (Connection conn = DriverManager.getConnection(url, user, password);
     PreparedStatement ps = conn.prepareStatement("SELECT name FROM member WHERE id = ?")) {
    ps.setLong(1, 1L);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) {
            System.out.println(rs.getString("name"));
        }
    }
}
```

| URL | 실제로 만들어지는 `Connection` 구현체 |
|---|---|
| `jdbc:h2:mem:test` | `org.h2.jdbc.JdbcConnection` |
| `jdbc:mariadb://localhost:3306/test` | `org.mariadb.jdbc.Connection` |
| `jdbc:mysql://localhost:3306/test` | `com.mysql.cj.jdbc.ConnectionImpl` (Connector/J 8.x) |
| `jdbc:postgresql://localhost:5432/test` | `org.postgresql.jdbc.PgConnection` |

JDBC가 무엇인지 봤으니 이제 디비와 연결하는 부분을 확인해 보겠습니다.

애플리케이션 로직에서는 `DriverManager`로 커넥션을 연결합니다. 중요한 부분만 보겠습니다.

```java
package java.sql;

public class DriverManager {

		private final static CopyOnWriteArrayList<DriverInfo> registeredDrivers
													= new CopyOnWriteArrayList<>();
		...
		static {
        loadInitialDrivers();
        println("JDBC DriverManager initialized");
    }
    ...

    final static SQLPermission DEREGISTER_DRIVER_PERMISSION =
        new SQLPermission("deregisterDriver");

    private static void loadInitialDrivers() {
        String drivers;

		    //요부분
        System.getProperty("jdbc.drivers"); ..

		    //요부분
        ServiceLoader<Driver> loadedDrivers = ServiceLoader.load(Driver.class);
        Iterator<Driver> driversIterator = loadedDrivers.iterator();

        println("DriverManager.initialize: jdbc.drivers = " + drivers);

        if (drivers == null || drivers.equals("")) {
            return;
        }
        ...
    }
}
```

위 코드는 **JDK 8**의 `DriverManager`를 줄인 것입니다. 중간을 많이 덜어 내서 순서가 실제와 조금 다릅니다. JDK 8 원본에서 중요한 줄만 순서대로 옮기면 이렇습니다.

```java
private static void loadInitialDrivers() {
    String drivers;
    try {
        drivers = AccessController.doPrivileged(new PrivilegedAction<String>() {
            public String run() {
                return System.getProperty("jdbc.drivers");      // ① -Djdbc.drivers=... 로 준 드라이버 이름
            }
        });
    } catch (Exception ex) {
        drivers = null;
    }

    AccessController.doPrivileged(new PrivilegedAction<Void>() {
        public Void run() {
            ServiceLoader<Driver> loadedDrivers = ServiceLoader.load(Driver.class);   // ② 
            Iterator<Driver> driversIterator = loadedDrivers.iterator();
            try {
                while (driversIterator.hasNext()) {
                    driversIterator.next();                      // ③ 여기서 드라이버 클래스가 실제로 로드됨
                }
            } catch (Throwable t) {
                // Do nothing
            }
            return null;
        }
    });

    println("DriverManager.initialize: jdbc.drivers = " + drivers);

    if (drivers == null || drivers.equals("")) {
        return;                                                  // ④ jdbc.drivers가 없으면 여기서 끝
    }
    // jdbc.drivers에 적힌 클래스들을 Class.forName으로 로드
    ...
}
```

`DriverManager` 안에 있는 `static block`은 클래스가 처음 초기화될 때 딱 한 번만 실행됩니다. 처음에는 "new로 클래스를 생성할 때나 static 메소드를 실행할 때"라고 적었는데, `DriverManager`는 생성자가 `private`이라 밖에서 `new`를 할 수 없습니다. 실제로 초기화를 일으키는 건 `getConnection` 같은 static 메서드를 처음 부를 때, static 필드를 처음 읽을 때, `Class.forName("java.sql.DriverManager")`를 할 때입니다.

결국 처음 쓰이는 순간 `static block`이 제일 먼저 동작합니다.

JDK 버전에 따라 이 부분이 다릅니다. JDK 11, 17의 `DriverManager`에는 이 static 블록이 없고, 대신 `getConnection`, `getDrivers` 같은 메서드가 처음 불릴 때 `ensureDriversInitialized()`가 한 번 드라이버를 찾습니다. 하는 일(① `jdbc.drivers`, ② ③ `ServiceLoader`)은 같고 시점만 "처음 쓸 때"로 늦춰졌습니다. JDK 9과 10 중 어디서부터 바뀌었는지는 확인 필요입니다.

### 드라이버가 등록되는 시점

메이븐으로 테스트했고 h2 드라이버를 디펜던시에 넣었습니다.

```java
public static void main(String[] args) throws Exception {
    DriverManager.getConnection("");
}
```

```java
private static void loadInitialDrivers() {
	...
	ServiceLoader<Driver> loadedDrivers = ServiceLoader.load(Driver.class);
	Iterator<Driver> driversIterator = loadedDrivers.iterator();
	...
}
```

이 부분을 실행하면 `registeredDrivers`에 h2 Driver 정보가 저장됩니다.

![[JDBC 심화 02.png]]

조금 더 정확히 하면, `ServiceLoader.load()`와 `iterator()`만으로는 아직 아무것도 등록되지 않습니다. 등록은 위 원본 코드 ③의 `driversIterator.next()`에서 일어납니다. 한 단계씩 놓으면 이렇습니다.

| 순서 | 누가 | 하는 일 |
|---|---|---|
| 1 | `ServiceLoader` | 클래스패스의 jar마다 `META-INF/services/java.sql.Driver` 파일을 찾음 |
| 2 | `ServiceLoader` | h2 jar의 그 파일에서 `org.h2.Driver`라는 한 줄을 읽음 |
| 3 | `driversIterator.next()` | `org.h2.Driver` 클래스를 로드하고 객체를 하나 만듦 |
| 4 | `org.h2.Driver`의 static 블록 | 클래스가 로드되면서 `DriverManager.registerDriver(INSTANCE)`를 스스로 부름 |
| 5 | `DriverManager.registerDriver` | `new DriverInfo(driver, ...)`를 만들어 `registeredDrivers`에 넣음 |

즉 드라이버를 목록에 넣는 건 `DriverManager`가 아니라 **드라이버 클래스 자신의 static 블록**입니다. `ServiceLoader`는 그 클래스를 로드시키는 계기일 뿐입니다.

h2 jar 안의 서비스 파일은 한 줄짜리 텍스트입니다. 드라이버마다 자기 클래스 이름이 적혀 있습니다.

```
# h2-2.2.224.jar 의 META-INF/services/java.sql.Driver
org.h2.Driver

# mariadb-java-client-3.1.4.jar 의 META-INF/services/java.sql.Driver
org.mariadb.jdbc.Driver

# mysql-connector-j 8.x 의 META-INF/services/java.sql.Driver
com.mysql.cj.jdbc.Driver
```

이 자동 등록은 JDBC 4.0(자바 6)부터 생긴 것입니다. 그 전에는 서비스 파일을 읽어 주는 장치가 없어서, 드라이버 클래스를 직접 로드시켜 static 블록을 돌려야 했습니다. 옛날 코드에 꼭 있던 이 한 줄이 그것입니다.

```java
Class.forName("com.mysql.jdbc.Driver");   // Connector/J 5.1 클래스 이름. 지금은 없어도 됨
```

그다음 DriverManager가 필요한 초기화를 실행합니다.

Jdbc 드라이버를 두 개 디펜던시로 추가하면 어떻게 될까요? mariadb 드라이버를 추가해 봤습니다.

![[JDBC 심화 03.png]]

두 드라이버의 정보를 모두 가지고 있습니다. 목록 순서(h2가 0번, mariadb가 1번)는 `ServiceLoader`가 클래스패스에서 jar를 찾은 순서입니다.

### getConnection이 하는 일

이제 실제로 커넥션을 가져오는 `DriverManager.getConnection()`을 보겠습니다.

```java
private static Connection getConnection(
				String url, java.util.Properties info, Class<?> caller) throws SQLException {
        ...
        for(DriverInfo aDriver : registeredDrivers) {
            // If the caller does not have permission to load the driver then
            // skip it.
            if(isDriverAllowed(aDriver.driver, callerCL)) {
                try {
                    println("    trying " + aDriver.driver.getClass().getName());
                    Connection con = aDriver.driver.connect(url, info);
                    if (con != null) {
                        // Success!
                        println("getConnection returning " + aDriver.driver.getClass().getName());
                        return (con);
                    }
                } catch (SQLException ex) {
                    if (reason == null) {
                        reason = ex;
                    }
                }

            } else {
                println("    skipping: " + aDriver.getClass().getName());
            }

        }

        // if we got here nobody could connect.
        if (reason != null)    {
            println("getConnection failed: " + reason);
            throw reason;
        }

        println("getConnection: no suitable driver found for "+ url);
        throw new SQLException("No suitable driver found for "+ url, "08001");
}
```

`Connection con = aDriver.driver.connect(url, info);` 부분입니다. DriverInfo에서 커넥션을 얻어옵니다.

등록된 드라이버를 순서대로 돌면서 `connect()`를 불러 보고, null이 아닌 것을 처음 돌려준 드라이버가 그 URL의 주인이 됩니다. 드라이버를 두 개 넣어도 충돌하지 않는 이유가 여기 있습니다. `isDriverAllowed`는 그 드라이버 클래스가 호출한 쪽의 클래스로더에서 보이는지 확인하는 검사입니다.

h2와 mariadb가 둘 다 등록된 상태에서 URL을 바꿔 가며 부르면 이렇게 됩니다.

| URL | 0번 h2 `connect()` | 1번 mariadb `connect()` | 결과 |
|---|---|---|---|
| `jdbc:h2:mem:test` | 커넥션 돌려줌 | 부르지 않음 | h2 커넥션 |
| `jdbc:mariadb://localhost:3306/test` | null (내 URL 아님) | 커넥션 돌려줌 | mariadb 커넥션 |
| `jdbc:postgresql://localhost:5432/test` | null | null | `No suitable driver found for ...` (SQLState 08001) |
| `jdbc:mariadb://없는호스트:3306/test` | null | `SQLException` 던짐 | 그 `SQLException`이 그대로 올라옴 |
| `""` (이 실습의 빈 문자열) | null | null | `No suitable driver found for ` |

이 실습의 `DriverManager.getConnection("")`은 드라이버 등록을 일으키려고 부른 것이라, 마지막 줄처럼 예외로 끝납니다.

`DriverInfo`가 드라이버 정보를 가지고 있는 클래스입니다.

```java
package java.sql;
class DriverInfo {

    final Driver driver;
    ...
}

---

// 실제 드라이버들이 구현하는 인터페이스입니다.
package java.sql;
public interface Driver {
		Connection connect(String url, java.util.Properties info) throws SQLException;
    ...
}

```

가장 중요한 부분입니다. H2 DriverInfo를 생성할 때 H2 Jdbc Driver를 driver 멤버 변수에 넣어 줍니다. 이 생성은 위 표 5번, H2의 static 블록이 부른 `DriverManager.registerDriver()` 안에서 일어납니다.

### H2 라이브러리

![[JDBC 심화 04.png]]

```java
package org.h2;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.DriverPropertyInfo;
import java.sql.SQLException;
import java.util.Properties;
import java.util.logging.Logger;
import org.h2.jdbc.JdbcConnection;
import org.h2.message.DbException;

public class Driver implements java.sql.Driver, JdbcDriverBackwardsCompat {
    private static final Driver INSTANCE = new Driver();
    private static final String DEFAULT_URL = "jdbc:default:connection";
    private static final ThreadLocal<Connection> DEFAULT_CONNECTION = new ThreadLocal();
    private static boolean registered;

    public Driver() {
    }

    public Connection connect(String var1, Properties var2) throws SQLException {
        if (var1 == null) {
            throw DbException.getJdbcSQLException(90046, (Throwable)null, new String[]{"jdbc:h2:{ {.|mem:}[name] | [file:]fileName | {tcp|ssl}:[//]server[:port][,server2[:port]]/name }[;key=value...]", null});
        } else if (var1.startsWith("jdbc:h2:")) {
            return new JdbcConnection(var1, var2, (String)null, (Object)null, false);
        } else {
            return var1.equals("jdbc:default:connection") ? (Connection)DEFAULT_CONNECTION.get() : null;
        }
    }
    ...
}
```

`var1.startsWith("jdbc:h2:")`가 아니면 null을 돌려줍니다. 위에서 본 `getConnection`의 반복문이 다음 드라이버로 넘어가는 이유입니다.

`INSTANCE`와 `registered` 필드가 등록에 쓰이는 부분입니다. 위 디컴파일에서는 `...`로 빠졌지만, 같은 클래스에 이런 static 블록이 있습니다.

```java
static {
    load();
}

public static synchronized Driver load() {
    try {
        if (!registered) {
            registered = true;
            DriverManager.registerDriver(INSTANCE);   // 표 4번
        }
    } catch (SQLException e) {
        DbException.traceThrowable(e);
    }
    return INSTANCE;
}
```

### Mariadb 라이브러리

![[JDBC 심화 05.png]]

```java
package org.mariadb.jdbc;

import java.io.IOException;
import java.io.InputStream;
import java.lang.reflect.Field;
import java.sql.DriverManager;
...

public final class Driver implements java.sql.Driver {
    public Driver() {
    }

    public static Connection connect(Configuration configuration) throws SQLException {
        ReentrantLock lock = new ReentrantLock();
        Object client;
        switch (configuration.haMode()) {
            case LOADBALANCE:
            case SEQUENTIAL:
                client = new MultiPrimaryClient(configuration, lock);
                break;
            case REPLICATION:
                client = new MultiPrimaryReplicaClient(configuration, lock);
                break;
            default:
            ...
    }
}
```

위 `connect(Configuration)`은 static 메서드라 `java.sql.Driver`의 `connect(String, Properties)`가 아닙니다. `DriverManager`가 부르는 쪽은 같은 클래스의 아래 메서드이고, 여기서 URL이 내 것인지 먼저 거릅니다(3.x 소스를 줄인 것).

```java
public Connection connect(final String url, final Properties props) throws SQLException {
    Configuration configuration = Configuration.parse(url, props);   // jdbc:mariadb: 가 아니면 null
    return configuration != null ? connect(configuration) : null;
}
```

H2와 똑같이 "내 URL이 아니면 null"입니다. 그리고 `haMode`가 `REPLICATION`일 때 `MultiPrimaryReplicaClient`를 쓰는 부분은, MariaDB 드라이버에도 `jdbc:mariadb:replication://` URL로 MASTER와 SLAVE를 나눠 주는 기능이 있다는 뜻입니다. MySQL 드라이버의 같은 기능은 [[jdbc mysql replication과 MultiDataSource 차이]]에서 따라갔습니다.

### 두 드라이버 중 원하는 드라이버 고르기

앞에서 TODO로 남겨 둔 질문입니다. 두 드라이버 중에서 원하는 드라이버를 어떻게 쓸 수 있을까요?

대부분은 고를 일이 없습니다. URL 접두사(`jdbc:h2:`, `jdbc:mariadb:`)가 다르면 각 드라이버가 자기 URL만 받으니, URL이 곧 드라이버 선택입니다.

문제는 **두 드라이버가 같은 URL을 둘 다 받을 때**입니다. 대표적인 예가 `jdbc:mysql:` URL입니다. MariaDB 드라이버 2.x 이하는 `jdbc:mysql:` URL도 받았습니다. 3.0부터는 URL에 `permitMysqlScheme` 옵션을 주지 않으면 받지 않습니다. 그래서 MySQL 드라이버와 MariaDB 2.x 드라이버가 같이 클래스패스에 있으면, `jdbc:mysql://`을 어느 쪽이 처리할지는 `registeredDrivers` 순서, 즉 클래스패스 순서가 정합니다.

큰 서비스에서는 이런 일이 생길 수 있습니다. 사내 공통 라이브러리 하나가 MariaDB 드라이버를 끌고 들어왔는데, 서비스는 MySQL 드라이버를 쓰고 있었다고 해 보겠습니다. 의존성 버전을 올리다가 jar 순서가 바뀌면, 코드는 한 줄도 안 바꿨는데 `jdbc:mysql://` 연결을 다른 드라이버가 맡게 됩니다. 드라이버마다 기본 옵션(타임존 처리, 배치 동작 등)이 달라서 증상이 엉뚱한 곳에서 납니다.

고르는 방법은 이렇습니다.

1. 누가 고르는지 먼저 봅니다. `DriverManager.getDriver(url)`는 `getConnection`과 같은 순서로 돌면서 `acceptsURL(url)`이 true인 첫 드라이버를 돌려줍니다.

```java
public class WhichDriver {
    public static void main(String[] args) throws Exception {
        // 등록된 드라이버 전체
        Collections.list(DriverManager.getDrivers())
                .forEach(d -> System.out.println("registered: " + d.getClass().getName()));

        // 이 URL을 누가 맡나
        System.out.println(DriverManager.getDriver("jdbc:h2:mem:test").getClass().getName());
        System.out.println(DriverManager.getDriver("jdbc:mariadb://localhost:3306/test").getClass().getName());
    }
}
```

h2와 mariadb를 넣은 이 실습 구성이라면 예상 출력은 아래와 같습니다. 직접 돌린 결과가 아니라 위 표에서 나오는 예상입니다.

```
registered: org.h2.Driver
registered: org.mariadb.jdbc.Driver
org.h2.Driver
org.mariadb.jdbc.Driver
```

2. `DriverManager`를 거치지 않고 드라이버 객체를 직접 씁니다. 목록 순서와 상관없이 그 드라이버로 붙습니다.

```java
java.sql.Driver driver = new org.mariadb.jdbc.Driver();
Properties props = new Properties();
props.setProperty("user", "test_user");
props.setProperty("password", "test1234");
Connection conn = driver.connect("jdbc:mariadb://localhost:3306/test", props);
```

3. 커넥션 풀에 드라이버 클래스를 지정합니다. 실무에서는 이 방법을 씁니다. HikariCP는 `driverClassName`이 있으면 그 클래스를 직접 만들어서 쓰고, 그 드라이버가 URL을 안 받으면 시작할 때 바로 에러를 냅니다. 엉뚱한 드라이버로 조용히 붙는 일이 없습니다.

```yaml
spring:
  datasource:
    url: jdbc:mysql://db-host:3306/shop
    driver-class-name: com.mysql.cj.jdbc.Driver   # HikariCP의 driverClassName으로 들어감
```

4. 근본적으로는 안 쓰는 드라이버를 의존성에서 뺍니다(메이븐 `<exclusions>`). 등록 목록에 없으면 고를 일도 없습니다.

---

## 2. JDBC 연결분석

```java
public class JdbcTest {
    public static void main(String[] args) throws Exception {
        Connection connection =
	        DriverManager.getConnection("jdbc:postgresql://localhost:5432/test_db","test_user","test1234");
    }
}
```

이 예제로 진행하겠습니다.

DB와 애플리케이션은 TCP 통신으로 연결됩니다. 처음에는 "DB와 연결하려면 jdbc protocol로 통신합니다"라고 적었는데, 이건 틀렸습니다. JDBC는 자바 안의 API일 뿐이고, 네트워크로는 **각 DB 고유의 프로토콜**이 오갑니다. PostgreSQL 드라이버는 PostgreSQL 프로토콜(frontend/backend protocol)을, MySQL 드라이버는 MySQL client/server 프로토콜을 TCP 위에서 말합니다. 드라이버가 하는 일이 바로 "JDBC 메서드 호출을 그 DB의 프로토콜 메시지로 바꾸는 것"입니다.

[JDBC 프로토콜 구성 옵션](https://www.ibm.com/docs/ko/dsm?topic=labs-jdbc-protocol-configuration-options)

위 링크는 IBM QRadar(보안 로그 수집 제품)에서 "JDBC"라는 이름의 로그 수집 방식을 설정하는 문서입니다. DB와 드라이버 사이의 통신 프로토콜 설명이 아닙니다.

`getConnection()` 한 번에 PostgreSQL과 오가는 것을 순서대로 놓으면 대략 이렇습니다.

| 순서 | 오가는 것 | 계층 |
|---|---|---|
| 1 | SYN, SYN-ACK, ACK (3-way handshake) | TCP |
| 2 | SSL을 쓸지 묻는 요청 (드라이버의 `sslmode` 설정에 따라) | PostgreSQL 프로토콜 |
| 3 | StartupMessage (사용자 이름, DB 이름) | PostgreSQL 프로토콜 |
| 4 | 인증 요청과 응답 (서버 설정에 따라 SCRAM-SHA-256 등) | PostgreSQL 프로토콜 |
| 5 | 서버 설정값들, ReadyForQuery | PostgreSQL 프로토콜 |
| 6 | 여기서 `getConnection()`이 `Connection`을 돌려줌 | |

커넥션 하나를 만드는 데 왕복이 여러 번 필요하다는 게 핵심입니다. 요청마다 커넥션을 새로 만들지 않고 풀을 쓰는 이유가 이 비용입니다.

정말 연결되었는지 확인해 보겠습니다. 제 PC는 윈도우입니다.

`postgresql`을 실행하고 URL은 `jdbc:postgresql://localhost:5432/test_db`를 씁니다. 포트는 기본 포트인 5432입니다.

처음에는 h2로 해 보려 했는데 잘 되지 않았습니다. 이유는 H2가 보통 내장(embedded) 모드로 돌기 때문입니다. `jdbc:h2:mem:test`나 `jdbc:h2:~/test` 같은 URL은 DB 엔진이 애플리케이션과 같은 JVM 안에서 돌아서, 네트워크를 거치지 않고 메서드 호출로 바로 데이터를 읽습니다. 그러니 netstat에 잡힐 TCP 연결 자체가 없습니다. H2도 서버 모드(`org.h2.tools.Server`로 띄우고 `jdbc:h2:tcp://localhost:9092/~/test`로 접속)로 돌리면 TCP 연결이 생깁니다.

먼저 netstat의 상태값 몇 개만 보겠습니다.

```
LISTEN       : 서버의 데몬이 떠서 접속 요청을 기다리는 상태
ESTABLISHED  : 3 Way-Handshaking 이 완료된 후 서로 연결된 상태
CLOSE_WAIT   : 상대가 먼저 연결을 끊었고(FIN을 받음), 내 쪽 프로그램이 아직 close()를 안 한 상태
TIME_WAIT    : 연결은 종료되었지만 분실되었을지 모를 느린 세그먼트를 위해 당분간 소켓을 열어두고 있는 상태
```

처음에는 CLOSE_WAIT를 "요청하고 회신을 받아 종료하는 과정의 상태"라고 적었는데, 정확하지 않습니다. CLOSE_WAIT는 **상대가 먼저 끊었는데 내 프로그램이 아직 소켓을 안 닫은** 상태입니다. 이게 계속 쌓이면 내 코드가 소켓(커넥션)을 안 닫고 있다는 신호입니다. TIME_WAIT는 반대로 **먼저 끊은 쪽**에 남습니다. 윈도우 `netstat`은 이 상태들을 `LISTENING`, `TIME_WAIT`처럼 조금 다른 철자로 보여 줍니다.

`netstat -nao | findstr "5432"`

```
  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       13096
  TCP    [::]:5432              [::]:0                 LISTENING       13096
  TCP    [::1]:5432             [::]:0                 LISTENING       16152
```

아직 아무도 붙지 않아서 LISTENING만 있습니다. 마지막 칸이 PID입니다(윈도우 `netstat`의 `-o`).

### DBCP 연결 테스트

이제 커넥션 3개를 가진 Hikari DBCP로 연결해 보겠습니다. 풀 설정은 이런 모양입니다.

```java
public class HikariTest {
    public static void main(String[] args) throws Exception {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:postgresql://localhost:5432/test_db");
        config.setUsername("test_user");
        config.setPassword("test1234");
        config.setMaximumPoolSize(3);
        config.setMinimumIdle(3);       // 쓰든 안 쓰든 3개를 미리 만들어 둠

        try (HikariDataSource ds = new HikariDataSource(config)) {
            Thread.sleep(60_000);       // netstat을 볼 시간
        }                               // 여기서 ds.close() → 풀의 커넥션 3개를 close()
    }
}
```

```
  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       13096
  TCP    127.0.0.1:5432         127.0.0.1:52276        ESTABLISHED     13096
  TCP    127.0.0.1:5432         127.0.0.1:52279        ESTABLISHED     13096
  TCP    127.0.0.1:5432         127.0.0.1:52280        ESTABLISHED     13096
  TCP    127.0.0.1:52276        127.0.0.1:5432         ESTABLISHED     29376
  TCP    127.0.0.1:52279        127.0.0.1:5432         ESTABLISHED     29376
  TCP    127.0.0.1:52280        127.0.0.1:5432         ESTABLISHED     29376
  TCP    [::]:5432              [::]:0                 LISTENING       13096
  TCP    [::1]:5432             [::]:0                 LISTENING       16152
```

커넥션 3개가 연결된 것을 확인했습니다. (TCP 연결 확인)

로컬에서 테스트했기 때문에 같은 연결이 DB 쪽 시점과 애플리케이션 쪽 시점으로 두 줄씩 보입니다.

| 연결 | DB 쪽 줄 (PID 13096) | 앱 쪽 줄 (PID 29376) |
|---|---|---|
| 1번 | `127.0.0.1:5432 → 127.0.0.1:52276` | `127.0.0.1:52276 → 127.0.0.1:5432` |
| 2번 | `127.0.0.1:5432 → 127.0.0.1:52279` | `127.0.0.1:52279 → 127.0.0.1:5432` |
| 3번 | `127.0.0.1:5432 → 127.0.0.1:52280` | `127.0.0.1:52280 → 127.0.0.1:5432` |

52276 같은 앱 쪽 포트는 OS가 그때그때 비어 있는 번호를 골라 주는 임시 포트(ephemeral port)입니다. 실행할 때마다 바뀝니다.

애플리케이션을 종료하면 이렇게 됩니다.

```
  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       13096
  TCP    127.0.0.1:52276        127.0.0.1:5432         TIME_WAIT       0
  TCP    127.0.0.1:52279        127.0.0.1:5432         TIME_WAIT       0
  TCP    127.0.0.1:52280        127.0.0.1:5432         TIME_WAIT       0
  TCP    [::]:5432              [::]:0                 LISTENING       13096
  TCP    [::1]:5432             [::]:0                 LISTENING       16152
```

애플리케이션(JAVA)에서 TIME_WAIT이 잠깐 발생합니다. 다만 DB 쪽에서는 연결을 바로 끊어 버립니다. PID가 0인 건 소켓이 이미 어느 프로세스의 것도 아니고 OS만 들고 있다는 뜻입니다.

처음에는 이유를 "커넥션에 close()를 하면 종료 전에 마무리를 위한 시간을 잠깐 갖기 때문"이라고 적었는데, TIME_WAIT은 `close()`나 자바의 특징이 아니라 **TCP 연결을 먼저 끊은 쪽**에 남는 상태입니다. 이 실습에서는 풀이 닫히면서 드라이버가 PostgreSQL에 종료 메시지(Terminate)를 보내고 소켓을 닫았고, 앱 쪽이 먼저 FIN을 보냈습니다. 그래서 앱 쪽 줄에 TIME_WAIT이 남고, 나중에 끊은 DB 쪽 줄은 바로 사라졌습니다. 관찰 결과와 맞는 순서를 놓으면 이렇습니다.

| 순서 | 앱 (127.0.0.1:52276) | DB (127.0.0.1:5432) |
|---|---|---|
| 1 | Terminate 메시지 보내고 소켓 close, FIN 보냄 → FIN_WAIT_1 | |
| 2 | | FIN 받고 ACK → CLOSE_WAIT |
| 3 | ACK 받음 → FIN_WAIT_2 | 서버 프로세스가 소켓 close, FIN 보냄 → LAST_ACK |
| 4 | FIN 받고 ACK → **TIME_WAIT** | ACK 받음 → 소켓 사라짐 |
| 5 | 일정 시간 뒤 소켓 사라짐 | |

```
  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       13096
  TCP    [::]:5432              [::]:0                 LISTENING       13096
  TCP    [::1]:5432             [::]:0                 LISTENING       16152
```

시간이 지나면 애플리케이션 쪽 소켓도 자연스럽게 연결을 종료합니다. 이 "일정 시간"은 OS가 정합니다. 윈도우는 기본 120초(레지스트리 `TcpTimedWaitDelay`로 바꿀 수 있음), 리눅스는 60초로 고정입니다.

### TIME_WAIT이 큰 서비스에서 문제가 되는 이유

커넥션 3개짜리 실습에서는 TIME_WAIT 세 줄이 잠깐 남는 게 전부입니다. 그런데 풀 없이 요청마다 커넥션을 새로 만들고 닫는 서비스라면 이야기가 다릅니다.

앱 서버 한 대가 같은 DB(같은 IP와 포트)로 나가는 연결은 앱 쪽 임시 포트 번호로만 구별됩니다. 그리고 TIME_WAIT 동안 그 포트는 같은 상대에게 다시 못 씁니다. 기본 설정으로 어림하면 이렇습니다.

| OS | 임시 포트 범위 (기본) | 포트 수 | TIME_WAIT | 같은 DB로 초당 새 연결 한계 (어림) |
|---|---|---|---|---|
| 윈도우 | 49152 ~ 65535 | 16,384 | 120초 | 16,384 ÷ 120 ≈ 136 |
| 리눅스 | 32768 ~ 60999 | 28,232 | 60초 | 28,232 ÷ 60 ≈ 470 |

초당 수천 건 요청이 오는 API 서버가 요청마다 커넥션을 새로 열면 금방 이 한계에 닿고, 그때부터 새 연결이 실패합니다. 커넥션 풀은 연결을 만들고 끊는 일 자체를 거의 없애서 이 문제를 피합니다. 풀을 써도 `maxLifetime`(HikariCP 기본 30분)마다 커넥션을 갈아 끼우니 TIME_WAIT이 조금씩 생기지만, 그 수는 풀 크기 수준입니다.

> [!tip]
> DBCP를 쓰는 애플리케이션을 강제로 종료하면 TIME_WAIT 없이 바로 연결을 끊어 버립니다. 이건 윈도우에서 `taskkill /f`로 죽였을 때 본 결과입니다. 프로세스가 죽으면 OS가 남은 소켓을 대신 정리하는데, 윈도우는 이때 FIN 대신 RST로 연결을 바로 끊는 것으로 보입니다. RST로 끊으면 TIME_WAIT이 생기지 않습니다. 이 부분은 Wireshark로 확인 필요입니다. 리눅스에서 `kill -9`로 죽이면 커널이 보통 FIN으로 정상 종료를 해서, 앱 쪽에 TIME_WAIT이 남을 수 있습니다.

### Connection 연결 테스트

```java
public static void main(String[] args) throws Exception {
	  Connection connection = DriverManager
							  .getConnection("jdbc:postgresql://localhost:5432/test_db","test_user","test1234");
}
```

netstat 결과입니다.

```
  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       13096
  TCP    127.0.0.1:5432         127.0.0.1:61267        ESTABLISHED     13096
  TCP    127.0.0.1:61267        127.0.0.1:5432         ESTABLISHED     25632
  TCP    [::]:5432              [::]:0                 LISTENING       13096
  TCP    [::1]:5432             [::]:0                 LISTENING       16152
```

가운데 ESTABLISHED 두 줄이 새로 생긴 연결입니다. 왼쪽의 아이피와 포트가 로컬 연결(Local Address)이고 오른쪽이 외부 연결(Foreign Address)입니다.

`TCP    127.0.0.1:5432         127.0.0.1:61267        ESTABLISHED     13096`

`127.0.0.1:5432`는 5432 포트를 쓰는 DB이고, `127.0.0.1:61267`은 외부에서 연결된 포트입니다. 지금은 JAVA입니다. 13096은 DB의 프로세스 번호입니다.

`TCP    127.0.0.1:61267        127.0.0.1:5432         ESTABLISHED     25632`

`127.0.0.1:61267`은 자바 애플리케이션(main)에서 연결된 포트이고, `127.0.0.1:5432`는 외부에서 연결된 DB입니다.

`DriverManager`로 직접 만든 커넥션 하나는 이렇게 소켓 하나입니다. 다만 모든 드라이버가 그런 건 아닙니다. MySQL의 `jdbc:mysql:replication://` 커넥션은 `Connection` 하나가 MASTER와 SLAVE에 소켓을 하나씩, 두 개를 엽니다([[jdbc mysql replication과 MultiDataSource 차이]] 3장).

> [!info]
> 다른 PC에서 내 서버로 DB 연결을 하면 두 줄이 추가되는 것이 아니라 한 줄만 추가됩니다. 앱 쪽 줄은 그 다른 PC의 netstat에 있기 때문입니다. 처음에는 그 한 줄을 `127.0.0.1:5432  다른PC_IP:61267`로 적었는데, 로컬 주소는 127.0.0.1이 아니라 내 서버의 네트워크 카드 주소가 됩니다. 127.0.0.1(루프백)은 같은 PC 안에서만 쓰는 주소라 다른 PC와의 연결에 나올 수 없습니다. 예를 들어 내 서버가 192.168.0.10이면 `TCP    192.168.0.10:5432      다른PC_IP:61267       ESTABLISHED     13096`처럼 보입니다. 61267은 다른 PC의 OS가 고른 임시 포트라 그때그때 다릅니다.

---

## 3. 커넥션을 닫지 않으면 어떻게 되나

### Q

Main 메서드에서 커넥션을 연결하고 close를 하지 않은 채 애플리케이션을 종료하면 연결은 어떻게 될까요?

### A

```
  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       13096
  TCP    [::]:5432              [::]:0                 LISTENING       13096
  TCP    [::1]:5432             [::]:0                 LISTENING       16152
```

연결은 남아 있지 않았습니다. TIME_WAIT도 남아 있지 않습니다.

`main`이 끝나면 JVM 프로세스가 끝나고, 프로세스가 끝나면 OS가 그 프로세스가 열어 둔 소켓을 전부 정리합니다. 그래서 연결이 남지 않습니다. 다만 이때는 드라이버가 PostgreSQL에 종료 메시지(Terminate)를 보내지 않았습니다. 정상 종료와 달리 TIME_WAIT이 안 남은 것은 위 tip처럼 OS가 RST로 끊었기 때문으로 보이고, 이것도 확인 필요입니다.

DB 쪽에서 어떻게 끊겼는지는 PostgreSQL 서버 로그로 확인할 수 있습니다. 종료 메시지 없이 연결이 FIN으로 닫히면 `unexpected EOF on client connection` 같은 줄이, RST로 끊기면 "connection reset" 계열 줄이 남습니다. 정확한 문구는 버전과 OS마다 달라서 로그를 직접 보고 적어 두는 편이 좋습니다.

### Q

프로세스가 돌고 있는 상태에서 애플리케이션을 강제로 종료하면 연결은 어떻게 될까요?

```java
public static void main(String[] args) throws Exception {
	  Connection connection = DriverManager
							  .getConnection("jdbc:postgresql://localhost:5432/test_db","test_user","test1234");
		Thread.sleep(600000);
}
```

### A

```
> tasklist | findstr "java"
...
java.exe                     25632 Console                    1     48,424 K
...
```

실행 중인 자바 프로세스 번호를 확인하고 프로세스를 죽입니다. `taskkill /f /pid 25632`

```
  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       13096
  TCP    [::]:5432              [::]:0                 LISTENING       13096
  TCP    [::1]:5432             [::]:0                 LISTENING       16152
```

프로세스를 강제로 종료해도 소켓 연결은 바로 끊기는 것을 확인할 수 있습니다.

지금까지 본 경우를 모으면 이렇습니다(윈도우에서 관찰한 결과).

| 상황 | 앱 쪽 TIME_WAIT | 연결 |
|---|---|---|
| 풀을 `close()`하고 정상 종료 (2장) | 남음 | 끊김 |
| `close()` 없이 `main` 종료 | 안 남음 | 끊김 |
| 실행 중 `taskkill /f` | 안 남음 | 끊김 |

### 진짜 문제는 프로세스가 살아 있을 때

위 세 경우는 전부 프로세스가 끝나서 OS가 뒷정리를 해 준 경우입니다. 실제 서비스에서 커넥션을 안 닫는 문제는 **프로세스가 계속 살아 있는 서버**에서 터집니다. 풀에서 빌린 커넥션을 `close()`하지 않으면 그 커넥션은 풀로 돌아가지 않습니다. 소켓은 멀쩡히 ESTABLISHED로 남아 있어서 netstat으로 봐도 이상한 점이 안 보입니다.

```java
// 나쁜 예: 풀에서 빌리고 돌려주지 않음
public int countOrders(long userId) throws SQLException {
    Connection conn = dataSource.getConnection();
    PreparedStatement ps = conn.prepareStatement("SELECT COUNT(*) FROM orders WHERE user_id = ?");
    ps.setLong(1, userId);
    ResultSet rs = ps.executeQuery();
    rs.next();
    return rs.getInt(1);          // conn.close()가 없음
}
```

풀 크기가 10이면 이 메서드가 10번 불린 뒤부터 풀에 빌려줄 커넥션이 없습니다. 11번째 호출은 `connectionTimeout`(HikariCP 기본 30초) 동안 기다리다 예외로 끝납니다. 이때 나오는 예외는 대략 아래 모양입니다(예시입니다. 버전에 따라 뒤에 풀 상태가 붙습니다).

```
java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 30000ms.
```

| 호출 횟수 | 빌려 간 커넥션 | 풀에 남은 커넥션 | 결과 |
|---|---|---|---|
| 1 ~ 10 | 1 ~ 10 (안 돌아옴) | 9 ~ 0 | 정상 응답 |
| 11 | 10 | 0 | 30초 기다린 뒤 예외 |
| 그 뒤 전부 | 10 | 0 | 전부 30초 기다린 뒤 예외 |

큰 서비스에서는 이게 장애로 번집니다. 요청 스레드가 전부 30초씩 커넥션을 기다리며 묶이니, DB와 상관없는 API까지 응답을 못 합니다. 고치는 방법은 try-with-resources로 무조건 돌려주는 것입니다.

```java
public int countOrders(long userId) throws SQLException {
    try (Connection conn = dataSource.getConnection();
         PreparedStatement ps = conn.prepareStatement("SELECT COUNT(*) FROM orders WHERE user_id = ?")) {
        ps.setLong(1, userId);
        try (ResultSet rs = ps.executeQuery()) {
            rs.next();
            return rs.getInt(1);
        }
    }   // 예외가 나도 여기서 close() → 풀로 돌아감
}
```

풀에서 빌린 커넥션의 `close()`는 소켓을 끊지 않습니다. HikariCP가 돌려준 `Connection`은 프록시라서, `close()`를 부르면 소켓은 그대로 두고 풀에 반납만 합니다. 그래서 2장의 netstat에서 풀 커넥션 3개는 앱이 끝날 때까지 ESTABLISHED로 남아 있었습니다.

누수가 의심되면 HikariCP의 `leakDetectionThreshold`를 켭니다. 커넥션을 빌려 간 뒤 이 시간 안에 안 돌려주면, 빌려 간 곳의 스택 트레이스를 경고 로그로 남겨 줍니다.

```yaml
spring:
  datasource:
    hikari:
      leak-detection-threshold: 2000   # 밀리초. 2초 넘게 안 돌아오면 경고 로그
```

2초는 예제 값입니다. 정상적으로 오래 걸리는 쿼리보다 길게 잡아야 엉뚱한 경고가 안 납니다.

---

## 정리

- JDBC는 인터페이스이고, 실제 구현체인 JDBC 드라이버는 DB 벤더가 제공합니다. JDBC는 자바 API이지 네트워크 프로토콜이 아닙니다. 선 위로는 각 DB 고유의 프로토콜이 오갑니다.
- JDK 8의 `DriverManager`는 static 블록에서, JDK 11 이후는 처음 쓸 때 `ensureDriversInitialized()`에서 `ServiceLoader`로 클래스패스의 드라이버를 찾습니다.
- 드라이버를 목록에 넣는 건 드라이버 클래스 자신의 static 블록(`DriverManager.registerDriver`)입니다. `ServiceLoader`는 `META-INF/services/java.sql.Driver` 파일을 읽어 그 클래스를 로드시키는 계기입니다. JDBC 4.0 전에는 `Class.forName`으로 직접 로드했습니다.
- 드라이버를 여러 개 넣어도 됩니다. `getConnection`이 등록된 드라이버를 순서대로 돌면서 URL을 처리할 수 있는 드라이버를 찾습니다. 자기 URL이 아니면 드라이버가 null을 돌려줍니다.
- 두 드라이버가 같은 URL을 받으면 클래스패스 순서가 정합니다. 실무에서는 `driver-class-name`을 지정하고 안 쓰는 드라이버를 의존성에서 뺍니다.
- `DriverManager`로 만든 평범한 커넥션 하나는 TCP 소켓 하나입니다. HikariCP로 커넥션 3개를 잡으면 소켓도 3개가 잡힙니다. MySQL replication 커넥션은 예외로 소켓을 둘 엽니다.
- TIME_WAIT은 먼저 끊은 쪽에 남습니다. 정상 종료에서는 앱이 먼저 끊어서 앱 쪽에 남았고, 윈도우에서 프로세스를 강제로 죽이면 남지 않았습니다. CLOSE_WAIT은 상대가 끊었는데 내가 아직 안 닫은 상태입니다.
- 프로세스가 끝나면 OS가 소켓을 정리해 줍니다. 진짜 문제는 살아 있는 서버에서 풀 커넥션을 `close()`하지 않는 누수이고, try-with-resources와 `leakDetectionThreshold`로 막습니다.

---

## 셀프 체크

> [!quote] 한 줄 요약
> 드라이버는 스스로 등록하고 URL로 골라지며, 커넥션은 소켓이고, 안 닫으면 풀이 마릅니다.

외울 골격:

1. JDBC = 자바 API, 선 위로는 DB 고유 프로토콜
2. 등록: `ServiceLoader`가 서비스 파일 읽음 → 클래스 로드 → 드라이버 static 블록이 `registerDriver`
3. 선택: 등록 순서대로 `connect()`, 내 URL 아니면 null, 처음 non-null이 주인
4. 같은 URL을 둘이 받으면 클래스패스 순서, 그래서 `driver-class-name` 지정
5. TIME_WAIT은 먼저 끊은 쪽, CLOSE_WAIT은 내가 안 닫은 쪽
6. 풀 커넥션 `close()`는 반납, 안 하면 `connectionTimeout` 뒤 예외

> [!question]- `DriverManager.getConnection("jdbc:postgresql://...")`을 불렀는데 h2와 mariadb 드라이버만 있으면 어떻게 되나요?
> 둘 다 `connect()`에서 null을 돌려줘서 `SQLException: No suitable driver found for ...`(SQLState 08001)가 납니다.

> [!question]- `ServiceLoader.load(Driver.class)`만 부르면 드라이버가 등록되나요?
> 아닙니다. 이터레이터의 `next()`로 드라이버 클래스가 실제로 로드될 때, 그 클래스의 static 블록이 `DriverManager.registerDriver()`를 불러서 등록됩니다.

> [!question]- 옛날 코드의 `Class.forName("com.mysql.jdbc.Driver")`는 무슨 일을 했나요?
> 드라이버 클래스를 로드해서 static 블록을 돌리는 일입니다. JDBC 4.0 전에는 서비스 파일 자동 로드가 없어서 이렇게 해야 등록됐습니다.

> [!question]- 서버 netstat에 CLOSE_WAIT이 계속 쌓이면 무엇을 의심하나요?
> 상대(DB 등)는 연결을 끊었는데 내 프로그램이 그 소켓을 `close()`하지 않고 있다는 뜻입니다. 내 코드나 라이브러리의 자원 해제를 봅니다.

> [!question]- 풀 없이 요청마다 커넥션을 새로 여는 서버에서 TIME_WAIT이 왜 문제가 되나요?
> 같은 DB로 나가는 연결은 앱 쪽 임시 포트로만 구별되는데, TIME_WAIT 동안 그 포트를 못 씁니다. 연결을 빠르게 열고 닫으면 임시 포트가 바닥나서 새 연결이 실패합니다.

> [!question]- HikariCP에서 빌린 커넥션의 `close()`는 소켓을 끊나요?
> 끊지 않습니다. 풀이 준 `Connection`은 프록시라 `close()`는 풀에 반납만 합니다. 소켓은 `maxLifetime`이 지나거나 풀이 닫힐 때 끊깁니다.

> [!question]- H2로는 netstat에 연결이 왜 안 보였나요?
> `jdbc:h2:mem:`이나 파일 URL은 내장 모드라 DB가 같은 JVM 안에서 돌고, TCP를 쓰지 않습니다. 서버 모드(`jdbc:h2:tcp://`)로 붙어야 소켓이 생깁니다.
