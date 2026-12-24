---
tags:
  - 자바
  - FTP
  - 커넥션풀
  - commons-pool2
---

# FTP 접속 풀 (Apache Commons Pool2)

> 관련 문서: [[DataSource]]

FTP 로 파일을 많이 주고받을 때, 파일마다 접속하고 로그인하면 그 시간이 쌓입니다. 줄이는 방법은 두 가지입니다. 한 스레드가 차례로 처리한다면 **접속 하나를 열어 둔 채 계속 쓰면** 됩니다. 여러 스레드가 같이 쓴다면 DB 커넥션 풀처럼 **접속을 몇 개 열어 두고 빌려 쓰고 돌려줍니다**. 두 방법을 Spring Integration 없이 만드는 법을 정리합니다. 풀은 Apache Commons Pool2 로 만듭니다.

이 글에서는 다음을 다룹니다.

1. 왜 필요한가
2. 가장 단순한 방법: 접속 하나 열어 두기
3. 풀의 큰 그림
4. 풀 설정과 코드
5. 풀에서 빌려 쓰고 돌려주기
6. 주의할 것
7. CDN 이관 앱은 어떻게 했나

> [!info] 미리 알아둘 용어
> - Commons Pool2: "아무 객체나" 풀로 관리해 주는 라이브러리입니다. DBCP2(DB 커넥션 풀)도 이것 위에 만들어져 있습니다.
> - `PooledObjectFactory`: 풀에 넣을 객체를 만들고, 살아 있는지 보고, 버리는 방법을 풀에 알려 주는 객체입니다.
> - `GenericObjectPool`: 실제 풀입니다. `borrowObject()` 로 빌리고 `returnObject()` 로 돌려줍니다.
> - `FTPClient`: Apache Commons Net 의 FTP 접속 객체입니다. 접속 하나가 `FTPClient` 하나입니다.

---

## 1. 왜 필요한가

접속 하나를 여는 데는 TCP 연결, 로그인, UTF-8, BINARY, 패시브 모드 설정이 듭니다. 파일 하나를 보는 데 몇 밀리초면 끝나는데, 접속을 여는 데 그보다 오래 걸리기도 합니다.

| 건수    | 매번 접속                | 풀             |
| ----- | -------------------- | ------------- |
| 수천 건  | 괜찮다                  | 굳이 필요 없다      |
| 수십만 건 | 로그인 시간만 몇 시간이 될 수 있다 | 접속 몇 개로 계속 쓴다 |

CDN 이관 앱(`FtpStorageAdapter`)은 지금 stat, 열기, 쓰기마다 접속하고 끊습니다. 1차는 2천 건이라 그대로 두었습니다. 큰 볼륨을 다룰 때 이 문서대로 안쪽만 바꾸면 됩니다.

---

## 2. 가장 단순한 방법: 접속 하나 열어 두기

한 스레드가 파일을 **하나씩 차례로** 처리한다면 풀까지 갈 필요가 없습니다. 접속을 한 번 열고, 끝날 때까지 그 접속으로 계속 처리하면 됩니다. 끊겼으면 그때 다시 엽니다. 로그인은 처음 한 번(과 끊긴 뒤 한 번)뿐입니다.

```java
/**
 * 한 스레드가 차례로 쓰는 FTP 접속 하나. 처음 쓸 때 열고, 끊겼으면 다시 연다.
 * 여러 스레드가 같이 쓰면 안 된다 (FTPClient 는 스레드에 안전하지 않다)
 */
public class ReusableFtpConnection implements AutoCloseable {

    private final FtpProperties.Account account;
    private FTPClient ftp;   // 아직 안 열었거나, 끊겨서 버렸으면 null

    public ReusableFtpConnection(FtpProperties.Account account) {
        this.account = account;
    }

    /** 살아 있는 접속을 준다. 없거나 죽었으면 새로 연다 */
    public FTPClient get() throws IOException {
        if (ftp != null && isAlive(ftp)) {
            return ftp;
        }
        closeQuietly();
        ftp = connect(account);   // 접속, 로그인, UTF-8, BINARY, 패시브 설정 (4절의 create() 와 같다)
        return ftp;
    }

    /** 명령이 IOException 으로 실패했을 때 부른다. 다음 get() 이 새로 연다 */
    public void broken() {
        closeQuietly();
    }

    @Override
    public void close() {
        closeQuietly();
    }

    /** NOOP: 서버에 "아무것도 안 함"을 보내 답이 오는지만 본다 */
    private static boolean isAlive(FTPClient ftp) {
        try {
            return ftp.isConnected() && ftp.sendNoOp();
        } catch (IOException e) {
            return false;
        }
    }

    private void closeQuietly() {
        if (ftp == null) {
            return;
        }
        try { if (ftp.isConnected()) ftp.logout(); } catch (IOException ignored) { }
        try { if (ftp.isConnected()) ftp.disconnect(); } catch (IOException ignored) { }
        ftp = null;
    }
}
```

쓰는 쪽은 처리를 시작할 때 열고, 다 끝나면 닫습니다.

```java
try (ReusableFtpConnection conn = new ReusableFtpConnection(account)) {
    for (String path : paths) {
        try {
            FTPClient ftp = conn.get();
            Calendar modified = ftp.mdtmCalendar(path);
            ...
        } catch (IOException e) {
            conn.broken();     // 끊겼을 수 있다. 다음 건은 새 접속으로
            // 이 건은 실패로 남기고 다음 건으로 간다
        }
    }
}   // 여기서 로그아웃하고 끊는다
```

이 방법에서 조심할 것:

- **한 스레드만 씁니다.** `FTPClient` 는 여러 스레드가 같이 쓰면 명령과 답이 섞입니다. 스레드가 여럿이면 3절의 풀로 갑니다.
- **볼륨(위치)마다 하나씩 둡니다.** 계정이 같아도 위치가 다르면 따로 둡니다. 예를 들어 통합 볼륨에서 백업으로 복사할 때는 통합 볼륨에서 **읽으면서** 백업에 **쓰므로** 두 전송이 동시에 일어납니다. 둘이 한 계정이어도 접속은 둘이 있어야 합니다.
- **`completePendingCommand()` 를 꼭 부릅니다.** 받기나 보내기가 끝난 뒤 서버의 "전송 끝" 응답을 받아야 다음 명령이 꼬이지 않습니다. 풀이 아니어도 같습니다.
- **NOOP 도 왕복 한 번입니다.** `get()` 마다 NOOP 을 보내면 건마다 왕복이 하나 늘어납니다. 건수가 아주 많으면 "마지막으로 쓴 지 30초가 넘었을 때만 NOOP" 처럼 줄일 수 있습니다. 처음엔 위처럼 매번 보내는 쪽이 단순합니다.

### 어느 쪽을 쓸까

| 상황            | 방법                            |
| ------------- | ----------------------------- |
| 수천 건, 가끔      | 매번 접속 (지금 이관 앱). 가장 단순하다      |
| 한 스레드가 차례로 많이 | **접속 하나 열어 두기** (이 절)         |
| 여러 스레드가 동시에   | **Commons Pool2 풀** (아래 3~5절) |

---

## 3. 풀의 큰 그림

```
GenericObjectPool<FTPClient>
  │  borrowObject()  ─▶ 놀고 있는 접속이 있으면 그것을, 없으면 factory.create() 로 새로
  │                       (testOnBorrow 면 빌려주기 전에 factory.validateObject() 로 살아 있는지 봄)
  │  returnObject(c) ─▶ 다시 놀고 있는 접속으로
  │  invalidateObject(c) ─▶ 고장 난 접속. factory.destroyObject() 로 버림
  │
  └ 뒤에서 가끔 (evictor): 오래 논 접속을 닫는다. FTP 서버가 먼저 끊기 전에
```

DB 커넥션 풀(HikariCP)과 생각은 같습니다. 다른 점은 **FTP 를 위한 풀이 따로 없어서 "만들기, 확인, 버리기"를 직접 적어 준다**는 것입니다.

---

## 4. 풀 설정과 코드

### 의존성

```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
    <!-- 스프링 부트가 버전을 관리하므로 적지 않는다 -->
</dependency>
<dependency>
    <groupId>commons-net</groupId>
    <artifactId>commons-net</artifactId>
    <version>3.11.1</version>
</dependency>
```

### 팩토리: 만들기, 확인, 버리기

```java
public class FtpClientFactory extends BasePooledObjectFactory<FTPClient> {

    private final FtpProperties.Account account;

    public FtpClientFactory(FtpProperties.Account account) {
        this.account = account;
    }

    /** 새 접속. 지금 FtpStorageAdapter.connect() 가 하는 일 그대로 */
    @Override
    public FTPClient create() throws Exception {
        FTPClient ftp = new FTPClient();
        ftp.setControlEncoding("UTF-8");          // 접속 전에
        ftp.connect(account.host(), account.port());
        if (!ftp.login(account.username(), account.password())) {
            ftp.disconnect();
            throw new IOException("FTP 로그인 실패: " + account.username());
        }
        ftp.sendCommand("OPTS UTF8 ON");
        ftp.setFileType(FTP.BINARY_FILE_TYPE);
        ftp.enterLocalPassiveMode();
        return ftp;
    }

    @Override
    public PooledObject<FTPClient> wrap(FTPClient ftp) {
        return new DefaultPooledObject<>(ftp);
    }

    /** 아직 살아 있나. NOOP 은 서버에 "아무것도 안 함"을 보내 답이 오는지만 본다 */
    @Override
    public boolean validateObject(PooledObject<FTPClient> p) {
        try {
            return p.getObject().isConnected() && p.getObject().sendNoOp();
        } catch (IOException e) {
            return false;
        }
    }

    /** 버리기 */
    @Override
    public void destroyObject(PooledObject<FTPClient> p) {
        FTPClient ftp = p.getObject();
        try { if (ftp.isConnected()) ftp.logout(); } catch (IOException ignored) { }
        try { if (ftp.isConnected()) ftp.disconnect(); } catch (IOException ignored) { }
    }
}
```

### 풀 만들기

```java
GenericObjectPoolConfig<FTPClient> config = new GenericObjectPoolConfig<>();
config.setMaxTotal(4);                                       // 최대 접속 수. 계정당 동시 접속 한도보다 작게
config.setMaxIdle(4);
config.setMinIdle(0);                                        // 놀 때는 다 닫아도 된다
config.setMaxWait(Duration.ofSeconds(30));                   // 다 빌려 갔으면 이만큼 기다린다
config.setTestOnBorrow(true);                                // 빌려줄 때 NOOP 으로 확인
config.setTestWhileIdle(true);                               // 놀고 있는 것도 가끔 확인
config.setTimeBetweenEvictionRuns(Duration.ofSeconds(30));   // 30초마다 정리
config.setMinEvictableIdleDuration(Duration.ofMinutes(2));   // 2분 논 접속은 닫는다. 서버 유휴 제한(보통 5분)보다 짧게

GenericObjectPool<FTPClient> pool = new GenericObjectPool<>(new FtpClientFactory(account), config);
```

**계정(볼륨)마다 풀 하나**를 둡니다. 15개정, 통합, 백업 계정이 다르면 풀도 셋입니다. 앱이 꺼질 때 `pool.close()` 로 닫습니다 (스프링 빈이면 `@PreDestroy` 나 `@Bean(destroyMethod = "close")`).

---

## 5. 풀에서 빌려 쓰고 돌려주기

```java
public Optional<StoredFile> stat(StorageLocation location, String path) throws Exception {
    GenericObjectPool<FTPClient> pool = pools.get(location);
    FTPClient ftp = pool.borrowObject();
    boolean broken = false;
    try {
        Calendar modified = ftp.mdtmCalendar(fullPath(path));
        ...
    } catch (IOException e) {
        broken = true;             // 접속이 끊겼을 수 있다. 풀에 돌려주면 다음 사람이 고장 난 것을 받는다
        throw e;
    } finally {
        if (broken) {
            pool.invalidateObject(ftp);
        } else {
            pool.returnObject(ftp);
        }
    }
}
```

**내려받기(`open`)는 다 읽은 뒤에 돌려줍니다.** 스트림을 돌려주는 메서드라 그 자리에서 돌려줄 수 없습니다. 지금 `FtpStorageAdapter.open()` 의 `close()` 에서 끊던 자리에서 돌려주면 됩니다.

```java
@Override
public void close() throws IOException {
    super.close();
    if (ftp.completePendingCommand()) {   // 서버의 "전송 끝" 응답을 꼭 받고
        pool.returnObject(ftp);           // 돌려준다
    } else {
        pool.invalidateObject(ftp);       // 응답이 이상하면 버린다
    }
}
```

---

## 6. 주의할 것

- **접속 하나에 전송 하나.** 한 `FTPClient` 로 두 파일을 동시에 보낼 수 없습니다. 빌린 쪽만 쓰고, 다 쓰면 돌려줍니다. 한 곳에서 읽으면서 다른 곳에 쓰는 복사는 접속이 둘 듭니다 (풀에서 두 번 빌리거나, 위치마다 풀을 따로).
- **돌려주기 전에 깨끗하게.** 받기나 보내기 뒤에 `completePendingCommand()` 를 안 부르고 돌려주면, 다음에 빌린 쪽의 명령과 답이 하나씩 밀려 꼬입니다.
- **경로는 늘 절대 경로로.** `changeWorkingDirectory()` 로 폴더를 옮기면 그 상태가 접속에 남아 다음 사람에게 넘어갑니다. 절대 경로만 쓰면 이 걱정이 없습니다.
- **서버가 먼저 끊는다.** FTP 서버는 몇 분 동안 아무 일이 없으면 접속을 끊습니다. `testOnBorrow` 와 `minEvictableIdleDuration` 을 서버 제한보다 짧게 두는 이유입니다.
- **계정당 동시 접속 한도.** `maxTotal` 을 그 아래로 둡니다. 넘으면 로그인이 거절됩니다.
- **실패하면 버린다.** IOException 이 난 접속은 `invalidateObject()` 로 버립니다. 돌려주면 다음 사람이 고장 난 접속을 받습니다.

---

## 7. CDN 이관 앱은 어떻게 했나

| 방법 | 1차 이관에 맞나 |
|---|---|
| 명령마다 접속하고 끊기 | **골랐다** |
| 접속 하나 열어 두기 | 건수가 늘면 다음 후보 |
| Commons Pool2 풀 | 지금은 과하다 |
| Spring Integration 의 `CachingSessionFactory` | 흐름 전체를 Spring Integration 으로 짤 때나 맞다 |

**고른 것:** `FtpStorageAdapter` 의 `stat`, `open`, `write`, `delete` 가 부를 때마다 접속하고 로그인하고 끝나면 끊는다. 한 건을 옮기는 데(백업 전 확인 → 백업 → 백업 MD5 → 복사 → 검증 MD5) 접속이 약 10번, 1,945건이면 약 2만 번이다.

**이유:**
- 1차는 2천 건이 안 되고, 한 건씩 차례로 옮긴다. 로그인 시간이 더해져도 몇 번에 나눠 돌리면 되는 정도다.
- 매번 새 접속이라 앞 건에서 접속이 꼬여도(전송 중 끊김, 답이 밀림) 다음 건에 넘어가지 않는다. 파일을 덮어쓰는 일이라 이 단순함이 더 중요했다.
- 옮기기 흐름(`TransferRunService`)은 `FileStoragePort` 만 본다. 나중에 2절 방식으로 바꿔도 `FtpStorageAdapter` 안쪽만 고치면 된다.

**바꿀 때:** 실제로 옮겨 보고 느리면 먼저 로그인 한 번이 몇 초인지 잰다. 그다음 2절 방식으로 위치(15개정, 통합, 백업)마다 접속을 하나씩 두면, 한 건에 10번이던 로그인이 처음 3번으로 줄어든다.
