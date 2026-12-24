# Pushgateway

- 어디서 썼나: [[02 Observability 구축]] (웅진씽크빅 1단계)
- 한 줄: Prometheus가 긁어갈 수 있도록 메트릭을 대신 받아 들고 있는 중계소입니다.

---

## 왜 이걸 썼나

K8s 클러스터 안에 Prometheus를 설치할 수 없는 상황이었습니다. 클러스터 밖에 있으니 파드를 직접 긁을 수 없고, 긁는다 해도 로드밸런싱 때문에 같은 인스턴스를 계속 본다는 보장이 없습니다.

[[Prometheus]]는 푸시를 받는 기능이 없습니다. 그래서 중간에 다리를 놓아야 했고, 후보가 둘이었습니다.

| | OpenTelemetry + Collector | Spring Actuator + Pushgateway |
| --- | --- | --- |
| 설정 난이도 | 복잡함 | 쉬움 |
| 별도 인스턴스 | Collector 필요 | Pushgateway 필요 |
| Actuator 기본 지원 | 없음 | 있음 (Spring Boot 2.3 이상) |
| 수집 범위 | 메트릭, 트레이스, 로그 | 메트릭 중심 |

확장성만 보면 OpenTelemetry가 나았습니다. 그런데 그때 우선순위는 **빨리 관측 체계를 세워 장애를 잡는 것**이었습니다. 주 2회씩 장애가 나는데 원인을 못 찾는 상황이었으니까요.

그래서 가장 빨리 붙일 수 있는 Actuator와 Pushgateway를 골랐습니다. 설정 몇 줄이면 되니까요. 이 판단은 2단계에서 뒤집었습니다.

---

## 기본 개념

원래 용도는 **배치 작업 메트릭 수집**입니다.

배치는 짧게 돌다 끝납니다. Prometheus가 15초마다 긁으러 가는데 배치가 3초 만에 끝나면 잡을 수가 없습니다. 그래서 배치가 끝나면서 Pushgateway에 결과를 밀어 넣고, Prometheus는 Pushgateway를 긁습니다.

여기서 중요한 성질이 나옵니다. **Pushgateway는 받은 메트릭을 지우지 않습니다.** 배치는 끝났어도 그 결과가 남아 있어야 하니까요. 이건 결함이 아니라 설계입니다.

문제는 이 성질이 상시 서비스에는 안 맞는다는 것입니다. 아래에서 다룹니다.

메트릭은 `job`과 `grouping key`로 구분됩니다.

```
/metrics/job/<JOB_NAME>/instance/<INSTANCE>
```

같은 job과 instance로 다시 밀어 넣으면 덮어씁니다.

---

## 예제

### Spring 쪽 설정

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus
  metrics:
    export:
      prometheus:
        enabled: true
        pushgateway:
          enabled: true
          base-url: PUSHGATEWAY주소:9091
          job: brunosong-api
          push-rate: 5000          # 5초마다 push
          grouping-key:
            instance: ${HOSTNAME}   # 파드 이름으로 구분
```

`grouping-key`에 `${HOSTNAME}`을 넣는 게 핵심입니다. K8s에서 HOSTNAME은 파드 이름이라 파드별로 메트릭이 구분됩니다. 이게 없으면 모든 파드가 같은 자리에 덮어써서 한 파드 값만 남습니다.

### Prometheus 쪽 설정

```yaml
scrape_configs:
  - job_name: 'pushgateway'
    honor_labels: true
    static_configs:
      - targets: ['pushgateway:9091']
```

`honor_labels: true`가 중요합니다. 이게 없으면 Prometheus가 `job`과 `instance` 라벨을 Pushgateway 자신의 값으로 덮어씁니다. 그러면 어느 앱에서 온 메트릭인지 알 수 없게 됩니다.

### 수동으로 밀어 넣기

```bash
echo "batch_last_success_timestamp $(date +%s)" \
  | curl --data-binary @- http://pushgateway:9091/metrics/job/nightly-batch/instance/worker-1
```

### 메트릭 삭제

```bash
curl -X DELETE http://pushgateway:9091/metrics/job/brunosong-api/instance/pod-abc123
```

---

## 내가 부딪힌 것

### 죽은 파드의 메트릭이 계속 남는 문제

이게 가장 큰 문제였습니다. 시나리오로 보면 이렇습니다.

```
00:01  앱이 메트릭을 Pushgateway에 보냄. Pushgateway가 저장
00:02  Prometheus가 그 메트릭을 수집
       앱에 장애가 나서 더 이상 메트릭을 보내지 못함
00:03  Prometheus가 다시 수집 → 00:01의 옛 메트릭을 가져감
00:04  또 같은 값
```

**죽은 파드가 살아 있는 것처럼 보입니다.** 장애를 감지하려고 만든 체계가 장애를 가리는 셈입니다. 공식 문서도 이 점 때문에 운영에서 신중히 쓰라고 말합니다.

해결책을 두 가지 시도했습니다.

**시도 1. 레이블로 만료를 표시하기 (실패)**

`grouping-key`에 `expire` 레이블을 넣고 PromQL에서 걸러 내는 방법입니다.

```yaml
grouping-key:
  instance: ${HOSTNAME}
  expire: 현재시간
```

```promql
test-service{expire!~".*"} or (test-service and on(expire) (expire > time()))
```

시도해 봤지만 제대로 동작하지 않았고 방식 자체도 깔끔하지 않았습니다. 쿼리가 복잡해지고 대시보드마다 이 조건을 붙여야 합니다.

**시도 2. preStop 훅으로 삭제 (채택)**

Pushgateway가 삭제 API를 제공하므로 파드가 죽을 때 자기 메트릭을 지우게 했습니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: brunosong-deploy
spec:
  template:
    spec:
      containers:
        - name: app
          env:
            - name: HOSTNAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          lifecycle:
            preStop:
              exec:
                command:
                  - "/usr/bin/curl"
                  - "-X DELETE"
                  - "pushgateway:9091/metrics/job/$(JOB_NAME)/instance/$(HOSTNAME)"
      terminationGracePeriodSeconds: 1
```

파드가 사라지면 메트릭도 사라지므로 Prometheus 풀링과 비슷하게 동작합니다.

**다만 이것도 완전하지 않습니다.** 파드가 정상 종료 절차를 밟지 않고 죽으면(OOMKilled, 노드 장애) 훅이 안 돕니다. 그러면 같은 문제가 다시 생깁니다. 운영에서 Pushgateway를 계속 쓰는 한 최신 데이터 반영은 보장되지 않습니다.

이게 2단계에서 [[OpenTelemetry]]로 옮긴 이유 중 하나입니다.

### SpringCloudZuul이 Boot 2.0이라 export를 못 쓴 문제

Actuator의 Pushgateway 지원은 Spring Boot 2.3부터입니다. Zuul은 2.0을 쓰고 있어서 그 기능이 없었습니다.

상위 버전의 해당 클래스를 복사해 오버라이드하는 방식으로 적용했습니다. 이후 버전을 올리면서 Zuul을 WebFlux로 바꿨기 때문에 지금 그 코드는 돌지 않습니다.

---

## 면접에서 나올 질문

**Pushgateway를 운영 서비스에 쓰면 안 된다고 하는데 왜 썼습니까**

맞습니다. Pushgateway는 배치 작업용으로 설계됐습니다. 메트릭을 지우지 않고 계속 들고 있는 성질이 상시 서비스에는 안 맞습니다. 죽은 인스턴스가 살아 있는 것처럼 보입니다.

그런데 당시 상황은 클러스터 안에 Prometheus를 설치할 수 없었고, 주 2회씩 장애가 나는데 원인을 못 찾고 있었습니다. 관측 체계가 아예 없는 것보다는 한계를 알고 쓰는 편이 낫다고 판단했습니다.

한계를 알았으니 보완도 했습니다. preStop 훅으로 파드 종료 시 메트릭을 삭제해 풀링과 비슷하게 동작시켰고, [[Blackbox Exporter]]로 밖에서 생존을 따로 확인했습니다. 그리고 클러스터 내부 설치 권한을 얻자마자 OpenTelemetry Collector 방식으로 옮겼습니다.

**preStop 훅으로 완전히 해결됩니까**

아닙니다. 파드가 정상 종료 절차를 밟을 때만 훅이 돕니다. OOMKilled나 노드 장애로 갑자기 죽으면 훅이 실행되지 않아 메트릭이 남습니다.

그래서 문서에도 임시방편이라고 적어 뒀습니다. 근본 해결은 Prometheus가 직접 긁을 수 있는 구조로 가는 것입니다.

**honor_labels는 왜 필요합니까**

Prometheus는 기본적으로 수집한 메트릭에 `job`과 `instance` 라벨을 자기 기준으로 붙입니다. Pushgateway를 긁으면 모든 메트릭이 `job="pushgateway"`가 되어 버립니다. 어느 앱에서 온 것인지 사라집니다.

`honor_labels: true`를 주면 원래 메트릭에 있던 라벨을 유지합니다. 앱이 밀어 넣을 때 붙인 `job`과 `instance`가 살아남습니다.

**grouping-key에 HOSTNAME을 넣은 이유는 무엇입니까**

같은 job으로 여러 파드가 밀어 넣으면 서로 덮어씁니다. 마지막에 보낸 파드의 값만 남습니다.

K8s에서 HOSTNAME은 파드 이름이라 이걸 grouping key로 쓰면 파드별로 자리가 구분됩니다. 삭제할 때도 이 키로 특정 파드 것만 지웁니다.

---

## 더 볼 것

- [[Prometheus]] 이걸 긁어가는 쪽
- [[OpenTelemetry]] 2단계에서 옮겨간 방식
- [[Spring Actuator와 Micrometer]] 메트릭을 만들어 내는 쪽
- [[02 Observability 구축]] 왜 이 방식으로 시작했는지
