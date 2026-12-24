---
tags:
  - FileAppender
  - logback
library: "Log"
선택: "No"
---

# FileAppender로 File log 남기기

A에서 B를 거쳐 kinesis로 보내던 요청을 A에서 바로 kinesis로 보내고, 에러가 나면 파일로 남겨 달라는 요청을 받았습니다. 시스템적으로 제대로 처리하는 게 최선이겠지만, 빨리 처리해 달라는 요청이었고 자주 쓰는 기능도 아니라 간단하게 해달라는 지시를 받았습니다.

에러가 났을 때 logback으로 파일에 에러를 남기는 방법을 정리했습니다.

이 프로젝트는 프로필에 따라 로그 처리가 되어 있습니다.

`logback-local.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- 60초마다 설정 파일의 변경을 확인 하여 변경시 갱신 -->
<configuration scan="true" scanPeriod="60 seconds">

    <!-- Environment 프로퍼티 -->
    <springProperty scope="context" name="LOG_PATH" source="logging.file.path"/>
    <springProperty scope="context" name="LOG_FILE_NAME" source="logging.file.name"/>

    <property name="LOG_PATTERN" value="%-5level %d{yy-MM-dd HH:mm:ss}[%thread] [%logger{0}:%line] - %msg%n"/>

    <include resource="logback-appender/logback-console-appender.xml"/>

    <root level="info">
        <appender-ref ref="CONSOLE" />
    </root>
    
</configuration>
```

Appender는 세 개를 쓰고 있고 상황에 맞게 조절해 씁니다.

![[FileAppender로 File log 남기기 01.png]]

로컬이라 Console로만 출력하는 Appender를 씁니다.

에러를 파일로 남기는 Appender가 있는지 찾아보니 `FileAppender`가 있었습니다. `RollingFileAppender`는 `FileAppender`를 상속받고 있습니다.

`logback-kinesis-appender.xml` 파일을 만듭니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<included>
    <timestamp key="bySecond" datePattern="yyyyMMdd'T'HHmmss"/>

    <!-- 에러의 경우 파일에 로그 처리 -->
    <appender name="KINESIS_ERROR" class="ch.qos.logback.core.FileAppender">
        <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <level>error</level>
        </filter>
        <file>${KINESIS_ERROR_PATH}/kinesis_error_log_${bySecond}.txt</file>
        <encoder>
            <pattern>%logger{35} - %msg%n</pattern>
        </encoder>
    </appender>
</included>
```

파일이 언제 생성됐는지 알려고 bySecond라는 타임스탬프를 만들어 파일 이름에 적용했습니다.

파일 경로를 정해야 했는데 서버의 `/server/logs/kinesis`에 담기로 했습니다.

`application-test.yml`

```yaml
logging:
  config: classpath:logback-local.xml
  ...
  kinesis:
    error:
      path: /server/logs/kinesis
  ...
```

`src/test/resources/logback-test.xml`

```xml
<configuration scan="true" scanPeriod="60 seconds">

    <property name="KINESIS_ERROR_PATH" value="/server/logs/kinesis"/>
    <property name="LOG_PATTERN" value="%-5level %d{yy-MM-dd HH:mm:ss}[%thread] [%logger{0}:%line] - %msg%n"/>

    <include resource="logback-appender/logback-console-appender.xml"/>
    <include resource="logback-appender/logback-kinesis-appender.xml"/>

    <!-- 로그레벨 설정은 설정파일에서 셋팅해주면 된다. -->
    <root level="debug">
        <appender-ref ref="CONSOLE" />
    </root>

    <logger name="....KinesisApi" level="ERROR" >
        <appender-ref ref="KINESIS_ERROR" />
    </logger>

</configuration>
```

`KinesisApi`

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class KinesisApi {

    private final KinesisAsyncClient kinesisAsyncClient;

    void send(String bodyJsonMessage, String awsName) {
				...
        try {
            PutRecordResponse response = kinesisAsyncClient.putRecord(request).get();
        } catch (InterruptedException | ExecutionException | NullPointerException e) {
		        //여기서 로그를 파일에 저장이 된다.
            log.error(bodyJsonMessage, e);
						...
        }
        ...
    }
}    
```

`TestCase`

```java
@Test
void 키네시스_전송_에러시_로그파일_생성_테스트(){

    Map<String, Object> data = new HashMap<>();
    data.put("CS", "Post1");
    data.put("Linux", "Post1");
    data.put("Kotlin", "Post1");

    String bodyJsonMessage = KinesisApiUtil.createBodyJsonMessage(data);

    KinesisApi kinesisApi = new KinesisApi(null);

    kinesisApi.send(bodyJsonMessage,"ERROR");

}
```

`NullPointerException`을 일부러 발생시킵니다.

---

## 결과

![[FileAppender로 File log 남기기 02.png]]

원하는 위치에 파일이 정상적으로 생성되었습니다.

```
c.e.s.c.d.KinesisApi - {"CS":"Post1","Linux":"Post1","Kotlin":"Post1"}
java.lang.NullPointerException: null
	at com.example.study.common.domainCommonApi.KinesisApi.send(KinesisApi.java:37)
	at com.example.study.common.domainCommonApi.KinesisApiLoggerTest.키네시스_전송_에러시_로그파일_생성_테스트(KinesisApiLoggerTest.java:56)
	at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.lang.reflect.Method.invoke(Method.java:498)
	at org.junit.platform.commons.util.ReflectionUtils.invokeMethod(ReflectionUtils.java:725)
```

로그도 원하는 대로 남았습니다.
