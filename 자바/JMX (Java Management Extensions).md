JMX는 **자바 애플리케이션을 모니터링하고 관리하기 위한 표준 기술** 입니다. 실행 중인 JVM의 상태를 들여다보고, 설정을 동적으로 변경하고, 성능 지표를 수집할 수 있게 해주는 표준 API 입니다.

## 핵심개념
JMX의 중심에는 MBean(Managed bean)이 있습니다. MBean은 관리 가능한 리소스를 나타내는 자바 객체로, 외부에 노출할 속성(attribute)과 메서드(operatiron)를 정의합니다. 이 MBean들은 Mbean Server에 등록되어 관리됩니다.

전체 구조를 세 층으로 나뉩니다 :
* Instrumentation 계층 : 관리할 리소스를 MBean으로 만드는 계층
* Agent 계층 : MBean Server가 MBean들을 등록하고 관리하는 계층
* Remote Management 계층 : JMX 커넥터를 통해 원격에서 접근하는 계층

### MBean의 종류
```
Standard MBean - 인터페이스 + 구현 클래스 (가장 일반적)
Dynamic MBean - 런타임에 속성/메서드를 동적으로 정의
Open MBean - 표준 타입만 사용해 이식성 보장
Model Mbean - 메타데이터 기반, 가장 유연
MXBean - JDK에서 제공, 플랫폼 정보 노출용
```

### 간단한 예제

Standard MBean을 만드는 방식입니다. 인터페이스 이름은 반드시 `~MBean`으로 끝나야 합니다.
```java
public interface HelloMBean {
    String getMessage();
    void setMessage(String message);
    void sayHello();
}

public class Hello implements HelloMBean {
    private String message = "Hello JMX";

    public String getMessage() { return message; }
    public void setMessage(String m) { this.message = m; }
    public void sayHello() { System.out.println(message); }
}

// 등록
MBeanServer server = ManagementFactory.getPlatformMBeanServer();
ObjectName name = new ObjectName("com.example:type=Hello");
server.registerMBean(new Hello(), name);
```

### 활용 사례
JVM 자체가 많은 MBean을 기본 제공합니다. 메모리 사용량 (`java.lang:type=Memory`), 스레드 정보(`java.lang:type=Threading`), GC 통계, 클래스 로딩 정보 등을 모두 JMX로 노출하고 있습니다. 
톰캣, Kafka, Cassandra 같은 미들웨어도 자체 MBean을 제공해 운영자가 실시간으로 상태를 들여다 볼 수 있게 합니다.
실무에서는 주로 이런 용도로 씁니다. 운영 중인 어플리케이션의 로그 레벨을 재시작 없이 변경하거나, 캐시를 비우거나, 커넥션 풀 크기를 조정하거나, 비즈니스 지표(주문 수, 처리 시간 등)를 실시간으로 노출하는데 유용합니다. 


### 접근 도구
* **JConsole**: JDK 기본 제공, GUI로 MBean 탐색 가능
![[Pasted image 20260519143938.png|375]]
[https://docs.oracle.com/en/java/javase/13/management/using-jconsole.html#GUID-77416B38-7F15-4E35-B3D1-34BFD88350B5](https://docs.oracle.com/en/java/javase/13/management/using-jconsole.html#GUID-77416B38-7F15-4E35-B3D1-34BFD88350B5)

* **VisualVM**: 더 강력한 모니터링 도구, MBeans 플러그인 설치 필요
* **JMC (Java Mission Control)**: 상용급 프로파일링까지 지원
* **Prometheus JMX Exporter**: JMX 지표를 Prometheus 메트릭으로 변환 (요즘 가장 많이 쓰는 조합)

원격 접근을 활성화하려면 JVM 시작 시 다음 옵션을 줍니다:
```
-Dcom.sun.management.jmxremote
-Dcom.sun.management.jmxremote.port=9010
-Dcom.sun.management.jmxremote.authenticate=false
-Dcom.sun.management.jmxremote.ssl=false
```
운영 환경에서는 반드시 인증과 SSL을 켜야 하고, 보안 정책상 JMX 포트를 외부에 직접 노출하지 않는 것이 일반적입니다.