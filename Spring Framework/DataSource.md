---
tags:
  - JDBC
library: "Spring-Jdbc"
선택: "Yes"
---

# DataSource

dataSource를 좀 더 확실하게 알아볼 필요가 있어서 차근차근 정리했습니다.

먼저 알아야 할 것이 있습니다. 자바는 어떻게 여러 종류의 DB에서 필요한 정보를 가져올 수 있을까요?

[[JDBC 심화|JDBC 알아보기]]

Hikari로 분석해 보겠습니다.

Q : DataSource로 Connection을 가져왔을 때 그 커넥션을 close하면 어떻게 될까요?

```
  TCP    0.0.0.0:5432           0.0.0.0:0              LISTENING       13096
  TCP    127.0.0.1:5432         127.0.0.1:49377        ESTABLISHED     13096
  TCP    127.0.0.1:5432         127.0.0.1:49380        ESTABLISHED     13096
  TCP    127.0.0.1:5432         127.0.0.1:49381        ESTABLISHED     13096
  TCP    127.0.0.1:49377        127.0.0.1:5432         ESTABLISHED     13864
  TCP    127.0.0.1:49380        127.0.0.1:5432         ESTABLISHED     13864
  TCP    127.0.0.1:49381        127.0.0.1:5432         ESTABLISHED     13864
  TCP    [::]:5432              [::]:0                 LISTENING       13096
  TCP    [::1]:5432             [::]:0                 LISTENING       16152
```

커넥션 3개를 가진 풀이 실행되었습니다.

A :

`connection = dataSource.getConnection();`을 하면 연결이 하나 더 생길까요? 그렇지 않습니다.

이미 만들어 놓은 커넥션을 풀에서 꺼낸 것이기 때문입니다. 여기까지는 흔히 배운 대로 풀에서 커넥션을 꺼내 쓴다고 볼 수 있습니다.

`connection.close();`를 하면 어떻게 될까요? 이게 가장 궁금한 부분입니다. DBCP에서 꺼낸 커넥션을 close하면 DB와의 연결이 끊길까요?

실행해 보면 연결에 변함이 없습니다.

```
...
  TCP    127.0.0.1:5432         127.0.0.1:49377        ESTABLISHED     13096
  TCP    127.0.0.1:5432         127.0.0.1:49380        ESTABLISHED     13096
  TCP    127.0.0.1:5432         127.0.0.1:49381        ESTABLISHED     13096
  TCP    127.0.0.1:49377        127.0.0.1:5432         ESTABLISHED     13864
  TCP    127.0.0.1:49380        127.0.0.1:5432         ESTABLISHED     13864
  TCP    127.0.0.1:49381        127.0.0.1:5432         ESTABLISHED     13864
...
```

DBCP를 쓰지 않고 커넥션을 가져와 종료하면 TIME_WAIT으로 바뀌고 디비에서는 연결을 바로 끊습니다. 그런데 DBCP에서 커넥션을 가져와 close하면 아무 변화가 없습니다. close를 해도 왜 연결이 끊기지 않는지 보겠습니다.

지금 쓰는 JDBC 드라이버는 `postgresql-42.7.3.jar`입니다. close()를 하면 `org.postgresql.jdbc.PgConnection`이 구현체가 됩니다.

```java
package org.postgresql.jdbc;

public class PgConnection implements BaseConnection {
	...
	public void close() throws SQLException {
      if (this.queryExecutor != null) {
          this.openStackTrace = null;

          try {
              this.cleanable.clean();
          } catch (IOException var2) {
              throw new PSQLException(GT.tr("Unable to close connection properly", new Object[0]), PSQLState.UNKNOWN_STATE, var2);
          }
      }
  }
  ...
}
```

DBCP를 쓰지 않고 Connection을 가져오면 close 메소드가 실행됩니다.

하지만 DBCP를 쓰면 저 close 메소드는 실행되지 않습니다. 어떻게 했길래 커넥션을 가져와 종료시켰는데도 종료되지 않을까요?

![[DataSource.png]]

Connection 객체를 보면 예상대로 Proxy를 씁니다.

`HikariProxyConnection`

```java
public final class HikariProxyConnection extends ProxyConnection 
			implements Wrapper, AutoCloseable, Connection { ... }
```

HikariProxyConnection은 프록시 객체이고 close를 가지고 있지 않습니다.

`ProxyConnection`

```java
package com.zaxxer.hikari.pool;

public abstract class ProxyConnection implements Connection {
   ...
	 @Override
   public final void close() throws SQLException
   {
      // Closing statements can cause connection eviction, so this must run before the conditional below
      closeStatements();

      if (delegate != ClosedConnection.CLOSED_CONNECTION) {
         leakTask.cancel();

         try {
            if (isCommitStateDirty && !isAutoCommit) {
               delegate.rollback();
               lastAccess = currentTime();
               LOGGER.debug("{} - Executed rollback on connection {} due to dirty commit state on close().", poolEntry.getPoolName(), delegate);
            }

            if (dirtyBits != 0) {
               poolEntry.resetConnectionState(this, dirtyBits);
               lastAccess = currentTime();
            }

            delegate.clearWarnings();
         }
         catch (SQLException e) {
            // when connections are aborted, exceptions are often thrown that should not reach the application
            if (!poolEntry.isMarkedEvicted()) {
               throw checkException(e);
            }
         }
         finally {
            delegate = ClosedConnection.CLOSED_CONNECTION;
            poolEntry.recycle(lastAccess);
         }
      }
   }
   ...
}
```

`ProxyConnection` 클래스가 close를 가지고 있습니다.

정리하면 close를 하면 HikariPool로 반환됩니다.

결국 DataSource에서 connection을 꺼내고 close()를 하지 않으면, 풀에서는 사용 중인 커넥션으로 봅니다.
