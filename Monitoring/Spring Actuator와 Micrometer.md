# Spring Actuator와 Micrometer

- 어디서 썼나: [[02 Observability 구축]] (웅진씽크빅), [[01 Observability 구축]] (비상교육 프리랜서)
- 한 줄: Actuator는 애플리케이션 상태와 메트릭을 엔드포인트로 열어 주고, Micrometer는 그 메트릭을 어느 모니터링 도구로든 내보낼 수 있게 추상화합니다.

---

## 왜 이걸 썼나

관측 체계를 세우려면 애플리케이션이 지표를 내줘야 합니다. 직접 만들 수도 있지만 표준을 쓰는 편이 낫습니다.

Actuator를 쓰면 코드를 안 짜고도 이만큼이 나옵니다.

- JVM 메모리, GC, 스레드
- HikariCP 커넥션 풀 (active, idle, pending, acquire latency)
- HTTP 요청 지표 (엔드포인트별 응답 시간, 상태 코드별 분포)
- Tomcat 세션
- 로그 레벨별 이벤트 수

이 중 **HikariCP 지표가 특히 중요했습니다.** DB 병목을 찾을 때 커넥션이 몇 개 잡혀 있고 얼마나 기다리는지가 핵심 단서입니다. 웅진에서 커넥션 타임아웃 장애를 잡을 때 이 지표로 누적 패턴을 봤습니다.

비상교육에서는 상황이 달랐습니다. **Spring Legacy 프로젝트라 Actuator를 그냥 쓸 수 없었습니다.** 그 이야기는 아래에서 따로 다룹니다.

---

## 기본 개념

**Actuator**는 운영에 필요한 엔드포인트를 열어 주는 모듈입니다. `/actuator/health`, `/actuator/metrics`, `/actuator/prometheus` 같은 것들입니다. 기본적으로 `health`와 `info`만 열려 있고 나머지는 명시적으로 노출해야 합니다.

**Micrometer**는 메트릭 파사드입니다. SLF4J가 로깅에 대해 하는 일을 메트릭에 대해 합니다.

```
코드는 Micrometer API로 작성
      ↓
레지스트리를 갈아 끼우면 백엔드가 바뀜
      ↓
micrometer-registry-prometheus  → Prometheus
micrometer-registry-datadog     → Datadog
micrometer-registry-cloudwatch  → CloudWatch
```

코드는 그대로 두고 의존성만 바꾸면 됩니다.

Micrometer가 제공하는 타입은 [[Prometheus]]와 대응됩니다.

| Micrometer | Prometheus | 언제 |
| --- | --- | --- |
| Counter | Counter | 누적 횟수 |
| Gauge | Gauge | 현재 값 |
| Timer | Histogram | 소요 시간 |
| DistributionSummary | Histogram | 크기 분포 |

---

## 예제

### 기본 설정

```gradle
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus'
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus
  endpoint:
    health:
      show-details: when-authorized
  metrics:
    tags:
      application: ${spring.application.name}
    distribution:
      percentiles-histogram:
        http.server.requests: true      # 히스토그램 버킷 생성
      slo:
        http.server.requests: 100ms, 300ms, 500ms, 1s
```

`percentiles-histogram`을 켜야 `histogram_quantile`로 p95, p99를 계산할 수 있습니다. 안 켜면 버킷이 안 생깁니다.

`tags`에 넣은 값은 모든 메트릭에 공통으로 붙습니다.

### Pushgateway로 밀어 보내기

클러스터 밖 Prometheus를 쓸 때의 설정입니다. 자세한 배경은 [[Pushgateway]]에 있습니다.

```yaml
management:
  metrics:
    export:
      prometheus:
        enabled: true
        pushgateway:
          enabled: true
          base-url: PUSHGATEWAY주소:9091
          job: brunosong-api
          push-rate: 5000
          grouping-key:
            instance: ${HOSTNAME}
```

### 커스텀 메트릭

비즈니스 지표가 필요하면 `MeterRegistry`를 주입받아 직접 등록합니다.

```java
@Service
@RequiredArgsConstructor
public class TransferService {

    private final MeterRegistry registry;

    public void transfer(List<ChapDto> items) {
        Timer.Sample sample = Timer.start(registry);
        try {
            doTransfer(items);
            registry.counter("transfer.result", "status", "success").increment();
        } catch (Exception e) {
            registry.counter("transfer.result", "status", "fail").increment();
            throw e;
        } finally {
            sample.stop(registry.timer("transfer.duration", "type", "chapter"));
        }
    }
}
```

Gauge는 값을 읽어 갈 대상을 등록하는 방식입니다.

```java
@PostConstruct
public void initGauge() {
    Gauge.builder("queue.pending.count", queueRepository, QueueRepository::countPending)
         .description("반영 대기 중인 작업 수")
         .register(registry);
}
```

Gauge는 Prometheus가 긁어갈 때마다 그 함수를 호출합니다. 무거운 쿼리를 넣으면 수집할 때마다 DB를 칩니다.

### Spring Legacy에 Actuator만 수동 와이어링

비상교육 프로젝트가 Spring Legacy였습니다. Actuator는 Boot용만 있고 Legacy용이 없습니다.

선택지가 셋이었습니다.

| 선택지 | 평가 |
| --- | --- |
| 메트릭 컨트롤러 직접 작성 | 표준이 아니고 유지보수 부담 |
| Spring Boot 풀스택 도입 | 부팅 메커니즘이 바뀌고 자동설정이 기존 구성과 충돌 우려 |
| Actuator 라이브러리만 수동 와이어링 | 채택 |

`spring-boot-actuator` JAR는 결국 **엔드포인트 클래스와 Web 인프라 클래스의 모음**입니다. Boot의 자동설정 없이도 그 클래스들을 직접 생성해 등록할 수 있습니다.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-actuator</artifactId>
    <version>2.7.18</version>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

핵심은 Boot의 자동설정을 **건드리지 않았다**는 것입니다. 팀 리뷰에서 "Boot 도입한 거 아니냐"는 질문이 나올 게 뻔해서 근거를 표로 정리해 뒀습니다.

| Boot 활성화 트리거 | 이 변경에서 |
| --- | --- |
| `SpringApplication.run(...)` 호출 | 없음. `ContextLoaderListener` 그대로 |
| `@SpringBootApplication` / `@EnableAutoConfiguration` | 없음 |
| `@SpringBootConfiguration` | 없음 |
| `spring.factories`의 EnvironmentPostProcessor | `SpringApplication` 경유 시에만 로드. `XmlWebApplicationContext`는 무시 |
| `LoggingApplicationListener` (logback 가로채기) | 같은 이유로 비활성 |
| `ConfigFileApplicationListener` (application.properties 자동 로딩) | 비활성 |

즉 `spring-boot` JAR가 클래스패스에 있어도 실제로는 죽은 코드입니다. 호출하는 것은 `Health.up()`, `HealthEndpoint(...)`, `WebMvcEndpointHandlerMapping(...)` 같은 개별 클래스의 생성자와 정적 메서드뿐입니다.

---

## 내가 부딪힌 것

**SpringCloudZuul이 Boot 2.0이라 Pushgateway export를 못 썼습니다.** Actuator의 Pushgateway 지원은 2.3부터입니다. 상위 버전의 해당 클래스를 복사해 오버라이드하는 방식으로 적용했습니다. 나중에 Zuul을 WebFlux로 바꾸면서 그 코드는 없어졌습니다.

**히스토그램을 안 켜면 분위수가 안 나옵니다.** `percentiles-histogram`을 켜야 버킷이 생기고 `histogram_quantile`을 쓸 수 있습니다. 처음에 이걸 몰라서 p95를 못 뽑았습니다.

**Gauge에 무거운 쿼리를 넣으면 수집할 때마다 DB를 칩니다.** Prometheus가 15초마다 긁으면 그 쿼리가 15초마다 돕니다. 캐시하거나 주기적으로 갱신하는 값을 읽게 해야 합니다.

**엔드포인트를 다 열면 안 됩니다.** `include: "*"`로 열면 `/actuator/env`나 `/actuator/heapdump` 같은 것까지 노출됩니다. 환경변수에 든 비밀번호가 보일 수 있습니다. 필요한 것만 열어야 합니다.

---

## 면접에서 나올 질문

**Spring Legacy에 Actuator를 쓴 방법을 설명해 주세요**

`spring-boot-actuator` 라이브러리만 가져다 수동으로 와이어링했습니다. Boot를 도입한 게 아닙니다.

Boot의 자동설정은 `SpringApplication.run()`이나 `@SpringBootApplication` 같은 트리거가 있어야 활성화됩니다. `ContextLoaderListener` 기반의 `XmlWebApplicationContext` 경로에서는 그 트리거들이 로드되지 않습니다. 그래서 JAR가 클래스패스에 있어도 실제로는 죽은 코드이고, 제가 호출하는 것은 엔드포인트 클래스들뿐입니다.

Boot 풀스택 도입은 부팅 메커니즘 자체가 바뀌고 자동설정이 기존 구성과 충돌할 우려가 있어 변경 폭이 너무 컸습니다. 메트릭을 얻는 게 목적이었으니 그 부분만 빌려 왔습니다.

**Micrometer가 무엇이고 왜 필요합니까**

메트릭 파사드입니다. SLF4J가 로깅에서 하는 일을 메트릭에서 합니다.

코드는 Micrometer API로 짜고, 레지스트리 의존성만 바꾸면 백엔드가 Prometheus에서 Datadog이나 CloudWatch로 바뀝니다. 모니터링 도구를 갈아탈 때 애플리케이션 코드를 안 고쳐도 됩니다.

Actuator의 메트릭도 내부적으로 Micrometer를 씁니다. OpenTelemetry로 옮길 때도 Micrometer가 수집한 것을 가져다 썼습니다.

**어떤 지표를 봤습니까**

DB 병목을 볼 때는 HikariCP 지표를 주로 봤습니다. active, idle, pending, acquire latency입니다. 커넥션 타임아웃을 무한으로 설정한 코드 때문에 커넥션이 누적되다 한꺼번에 해제되면서 DB에 과부하가 걸리는 장애가 있었는데, 이 지표로 누적 패턴을 식별했습니다.

그 외에 HTTP 요청의 엔드포인트별 응답 시간과 상태 코드 분포, JVM 메모리와 GC, 스레드 상태를 봤습니다.

**Actuator 엔드포인트를 전부 열어도 됩니까**

안 됩니다. `/actuator/env`는 환경변수를 그대로 보여 주고 거기에 DB 비밀번호가 들어 있을 수 있습니다. `/actuator/heapdump`는 힙 덤프를 내려 줍니다.

필요한 것만 명시적으로 열고, health도 `show-details`를 인증된 사용자에게만 보이게 두는 편이 안전합니다.

---

## 더 볼 것

- [[Prometheus]] 이 메트릭을 긁어가는 쪽
- [[Pushgateway]] 클러스터 밖으로 밀어 보낼 때
- [[OpenTelemetry]] Micrometer 수집분을 가져다 쓰는 쪽
- [[01 Observability 구축]] 레거시 수동 와이어링 배경
