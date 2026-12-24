---
tags:
  - API-GATEWAY
Type: "Example"
---

# SpringCloudZuul에 pushgateway export 적용하기

## 1. 문제

`SpringCloudZuul`을 사용하는 프로젝트에 **pushgateway export** 기능을 적용하려고 합니다.

- SpringCloudZuul은 스프링부트 2.0을 사용하고 있습니다.
- SpringCloudZuul은 스프링부트 2.1 이후 버전으로 넘어갈 수 없습니다.
    - 2.1 부터는 `SpringCloudGateway`를 사용해야 합니다.
    - 2.0과 2.1은 많은 부분이 바뀌었습니다.
- `SpringCloudGateway`는 Tomcat이 아니라 Netty라서 스카우터를 쓸 수 없는 것으로 알고 있습니다. 확인 필요
- 관리자 분들이 Gateway 스카우터를 사용하여 모니터링을 하고 있습니다.

### 문제는 2.0 버전에서 pushgateway export가 동작하지 않는 것

> [!tip]
> "k8s 클러스터에 모니터링을 두면 쉬운 거 아닌가?" 이렇게 생각할 수도 있습니다. 하지만 여러 가지 사정으로 k8s에 프로메테우스, 그라파나를 두는것을 허락받지 못하여 현 방법을 선택 하였습니다.

현재 모니터링 서버는 k8s 내부에 존재하질 않아 외부에서 **Pushgateway**와 함께 사용하고 있습니다.

![[SpringCloudZuul에 pushgateway export 적용하기 01.png]]

다른 프로젝트는 스프링 레거시에서 부트2.7로 전환할 때 springboot-actuator에 export 기능을 사용해서 푸시게이트웨이에 메트릭을 넣어주고 있습니다.

```yaml
# 액츄에이터 설정
management:
  ...
  metrics:
    ...
    export:
      prometheus:
        enabled: true
        pushgateway:
          enabled: true
          base-url: localhost:9091
          job: brunosong-api
          push-rate: 5000
          grouping-key:
            instance: ${HOSTNAME}
```

하지만 2.0에서는 같은 설정으론 동작을 하지 않습니다.

---

## 2. 분석

![[SpringCloudZuul에 pushgateway export 적용하기 02.png]]

Zuul은 actuator를 가지고 다닙니다

![[SpringCloudZuul에 pushgateway export 적용하기 03.png]]

actuator2.0

![[SpringCloudZuul에 pushgateway export 적용하기 04.png]]

`management.metrics.export`

`management.metrics.export.pushgateway` 프로퍼티가 보이지 않습니다. 항목 자체가 많이 없습니다.

### Actuator 2.7

![[SpringCloudZuul에 pushgateway export 적용하기 05.png]]

actuator2.7

![[SpringCloudZuul에 pushgateway export 적용하기 06.png]]

actuator 2.7

항목이 훨씬 많아졌습니다. 2.0에는 거의 없었습니다. PrometheusProperties 를 보겠습니다.

```java
@ConfigurationProperties(prefix = "management.metrics.export.prometheus")
public class PrometheusProperties {

	private boolean enabled = true;
	private boolean descriptions = true;
	private final Pushgateway pushgateway = new Pushgateway();
  ...
}
```

2.7에는 `@ConfigurationProperties`를 사용해서 정보를 담고 있는 것으로 보입니다.

```java
@EnableConfigurationProperties(PrometheusProperties.class)
public class PrometheusMetricsExportAutoConfiguration {
```

```java
@ConditionalOnProperty(prefix = "management.metrics.export.prometheus.pushgateway", name = "enabled")
public static class PrometheusPushGatewayConfiguration {
```

대충 이 둘이 프로메테우스와 푸시게이트웨이 설정을 가지고 있는 것으로 보입니다.

---

## 3. 해결 방법

### 3.1 SpringBootActuator만 2.7로 올리기

어떤 오류가 터질지는 알 수 없지만 일단 시도해 보겠습니다.

---

## 하위 페이지

[[Push는 어떻게 동작을 하는 것일까|Push는 어떻게 동작을 하는 것일까?]]

[[부트 2.0에서 적용 테스트]]
