# Prometheus

- 어디서 썼나: [[02 Observability 구축]] (웅진씽크빅), [[01 Observability 구축]] (비상교육 프리랜서)
- 한 줄: 수치 데이터를 주기적으로 긁어와 시계열로 쌓고, PromQL로 조회하거나 알림을 거는 도구입니다.

---

## 왜 이걸 썼나

두 회사에서 썼고 상황이 달랐습니다.

**웅진씽크빅**에서는 관측 체계가 아예 없었습니다. Scouter만 있었고 장애가 나면 파드 재시작이 유일한 대응이었습니다. 그런데 제약이 하나 있었습니다. K8s 클러스터 안에 Prometheus를 설치할 수 없었습니다.

Prometheus는 **풀 방식**이라 자기가 대상에 찾아가서 긁습니다. 클러스터 밖에 있으면 파드를 직접 못 긁습니다. 긁는다 해도 K8s가 로드밸런싱을 하니 같은 인스턴스의 메트릭을 계속 가져온다는 보장이 없습니다. 그래서 [[Pushgateway]]로 우회하는 구조부터 시작했습니다.

**비상교육 프리랜서**에서는 상용 APM(WhaTap)이 이미 있었습니다. 그런데도 Prometheus를 쓴 이유는 셋입니다. exporter 생태계가 열려 있어 아무 대상이나 붙일 수 있고, 메트릭이 우리 쪽에 쌓여 보관 기간과 쿼리를 우리가 정하고, 호스트 단위 과금과 벤더 종속에서 자유롭습니다.

---

## 기본 개념

**Pull 방식**입니다. 대상이 보내는 게 아니라 Prometheus가 정해진 간격으로 `/metrics`를 가지러 갑니다. 이게 다른 도구와 가장 다른 점입니다.

Pull이라 얻는 것이 있습니다.

- 대상이 살아 있는지 자연히 알 수 있습니다. 긁으러 갔는데 응답이 없으면 `up 0`이 됩니다.
- 대상 쪽에 전송 로직을 심지 않아도 됩니다. 엔드포인트만 열면 됩니다.
- 수집 주기를 Prometheus가 통제합니다.

Pull이라 못 하는 것도 있습니다.

- 짧게 살다 죽는 배치 작업은 긁을 시간이 없습니다. 이때 [[Pushgateway]]를 씁니다.
- 방화벽 안쪽이나 클러스터 밖에서는 대상에 접근하지 못합니다.

**시계열(Time Series)** 하나는 메트릭 이름과 레이블 조합으로 식별됩니다.

```
http_server_requests_seconds_count{job="api", instance="10.0.1.5:8080", uri="/orders", status="200"}
```

메트릭 이름이 같아도 레이블이 다르면 다른 시계열입니다. 그래서 레이블을 함부로 늘리면 시계열이 폭증합니다(카디널리티 문제). 사용자 ID 같은 것을 레이블에 넣으면 안 되는 이유입니다.

메트릭 타입은 넷입니다.

| 타입 | 무엇 | 예 |
| --- | --- | --- |
| Counter | 증가만 함 | 총 요청 수 |
| Gauge | 오르내림 | 활성 커넥션 수, 메모리 |
| Histogram | 구간별 분포. 버킷에 담김 | 응답 시간 분포 |
| Summary | 분위수를 앱에서 계산 | p95 응답 시간 |

---

## 예제

### 기본 설정 (K8s가 아닌 환경)

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'customer-service'
    metrics_path: /actuator/prometheus   # 기본값은 /metrics
    static_configs:
      - targets: ['10.0.1.10:8080']
        labels:
          env: prod
          app: customer-service
```

`static_configs`는 IP가 고정일 때만 씁니다.

### K8s 서비스 디스커버리

파드는 IP가 계속 바뀌므로 `static_configs`를 쓸 수 없습니다. `kubernetes_sd_configs`로 API 서버에 물어봅니다.

```yaml
scrape_configs:
  - job_name: 'k8s-pods'
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
            - service-prod
            - service-staging
    relabel_configs:
      # 포트가 없는 파드는 제외
      - source_labels: [__meta_kubernetes_pod_container_port_number]
        action: keep
        regex: \d+
      # 메트릭 경로 고정
      - target_label: __metrics_path__
        replacement: /actuator/prometheus
      # 쓸 만한 라벨 붙이기
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
```

`role`은 pod 외에 service, endpoints, node, ingress를 쓸 수 있습니다.

### relabel_configs 이해하기

처음 보면 헷갈리는 부분입니다. 요지는 이렇습니다.

- `__`로 시작하는 라벨은 **내부용**이고 수집이 끝나면 사라집니다. `__address__`, `__metrics_path__`, `__scheme__` 같은 것들입니다.
- `__meta_`로 시작하는 라벨은 서비스 디스커버리가 붙여 준 정보입니다. 이걸 실제 라벨로 옮겨야 대시보드에서 씁니다.
- `action`이 무엇을 할지 정합니다.

| action | 무엇 |
| --- | --- |
| `keep` | regex에 맞는 대상만 남김 |
| `drop` | regex에 맞는 대상을 버림 |
| `replace` | 라벨 값을 바꿈 (기본값) |
| `labelmap` | 라벨 이름 패턴을 다른 이름으로 |

어노테이션 기반으로 수집 대상을 고르는 흔한 패턴입니다.

```yaml
    relabel_configs:
      # prometheus.io/scrape: "true" 인 파드만
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      # prometheus.io/path 로 경로 지정
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      # prometheus.io/port 로 포트 지정
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__
```

### 실제로 쓴 PromQL

```promql
# DB 커넥션 상태 (HikariCP)
hikaricp_connections_active{job="$job", instance=~"$instance", pool=~"HikariPool-.*"}

# 초당 요청 수
sum by(instance)(rate(http_server_requests_seconds_count{job="$job"}[1m]))

# 파드별 요청 증가량 (루트 경로 제외)
sum by(exported_instance) (
  increase(http_server_requests_seconds_count{exported_job="$job", uri!="/"}[1m])
)

# Spring Cloud Gateway 요청 수
spring_cloud_gateway_requests_seconds_count{exported_job=~"$gatewayService"}

# 노드 네트워크 수신, 송신율
rate(node_network_receive_bytes_total[1m])
rate(node_network_transmit_bytes_total[1m])

# p95 응답 시간 (히스토그램에서)
histogram_quantile(0.95,
  sum by(le, uri) (rate(http_server_requests_seconds_bucket[5m]))
)

# 에러율
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
  / sum(rate(http_server_requests_seconds_count[5m]))
```

### rate와 increase의 차이

Counter를 다룰 때 헷갈리는 부분입니다.

- `rate(x[5m])`: 5분 구간의 **초당** 증가율
- `increase(x[5m])`: 5분 동안의 **총** 증가량

`increase`는 사실상 `rate * 구간초`입니다. Counter는 재시작하면 0으로 돌아가는데, 둘 다 그 리셋을 감지해 보정합니다. 그래서 Counter에는 raw 값이 아니라 `rate`나 `increase`를 씁니다.

`irate`도 있는데 마지막 두 샘플만 봅니다. 급변을 잡을 때 쓰지만 그래프가 튑니다. 보통 `rate`를 씁니다.

### MySQL 장애 요인 지표

비상교육에서 mysqld_exporter로 정의한 것입니다. 커넥션 고갈은 결과이고 원인은 슬로우 쿼리와 락 경합이라는 관점으로 짰습니다.

```promql
# 슬로우 쿼리 발생률
rate(mysql_global_status_slow_queries[5m])

# 실행 중 스레드 (급증하면 위험 신호)
mysql_global_status_threads_running

# 커넥션 사용률
mysql_global_status_threads_connected
  / mysql_global_variables_max_connections

# 락 대기
rate(mysql_global_status_innodb_row_lock_waits[5m])
mysql_global_status_innodb_row_lock_time_avg
```

---

## 내가 부딪힌 것

**클러스터 밖에서는 파드를 못 긁습니다.** Pull 방식의 한계입니다. Pushgateway로 우회했는데 그것대로 문제가 있었습니다([[Pushgateway]] 참고). 결국 클러스터 안으로 들어가는 게 정답이라 2단계에서 [[OpenTelemetry]] Collector 방식으로 옮겼습니다.

**레이블을 늘리면 시계열이 폭증합니다.** 사용자 ID나 요청 파라미터를 레이블로 넣으면 시계열이 값의 가짓수만큼 생깁니다. 저장 공간과 쿼리 속도가 같이 나빠집니다. 레이블은 값의 종류가 제한적인 것만 넣어야 합니다.

**Counter를 그냥 그리면 우상향 직선만 보입니다.** 처음에 이걸 모르고 그래프를 그려서 아무것도 안 보였습니다. `rate`나 `increase`로 감싸야 의미가 나옵니다.

---

## 면접에서 나올 질문

**Prometheus가 Pull 방식인 이유와 장단점은 무엇입니까**

Prometheus가 대상의 `/metrics`를 주기적으로 가지러 갑니다. 대상이 보내는 게 아닙니다.

장점은 대상의 생존을 자연히 알 수 있다는 것입니다. 긁으러 갔는데 응답이 없으면 `up 0`이 됩니다. 대상 쪽에 전송 로직을 심을 필요도 없고 수집 주기를 중앙에서 통제할 수 있습니다.

단점은 짧게 살다 죽는 작업을 못 잡는다는 것과, 네트워크상 접근할 수 없는 대상은 수집이 안 된다는 것입니다. 제가 겪은 게 후자입니다. 클러스터 밖에 Prometheus가 있어서 파드를 못 긁었습니다.

**클러스터 밖에서 파드 메트릭을 어떻게 수집했습니까**

Spring Actuator의 Pushgateway export 기능으로 애플리케이션이 Pushgateway에 메트릭을 밀어 넣고, Prometheus가 Pushgateway를 긁는 구조로 우회했습니다.

다만 Pushgateway는 원래 배치 작업용이라 메트릭을 지우지 않고 계속 들고 있습니다. 죽은 파드가 살아 있는 것처럼 보이는 문제가 생겨서 preStop 훅으로 파드 종료 시 메트릭을 삭제하게 했습니다. 임시방편이라 클러스터 내부 설치 권한을 얻은 뒤에는 OpenTelemetry Collector 방식으로 옮겼습니다.

**relabel_configs는 무엇을 하는 것입니까**

수집하기 전에 대상과 라벨을 가공하는 단계입니다. 세 가지 용도로 씁니다.

첫째, 수집 대상을 고릅니다. `keep`이나 `drop`으로 조건에 맞는 파드만 남깁니다.

둘째, 서비스 디스커버리가 붙여 준 `__meta_` 라벨을 실제 라벨로 옮깁니다. 이걸 안 하면 대시보드에서 어느 네임스페이스의 어느 파드인지 알 수 없습니다.

셋째, `__address__`나 `__metrics_path__` 같은 내부 라벨을 바꿔 어디를 어떻게 긁을지 정합니다. Blackbox Exporter를 쓸 때 이걸로 대상 URL을 파라미터로 넘깁니다.

**카디널리티 문제란 무엇입니까**

시계열은 메트릭 이름과 레이블 조합으로 식별됩니다. 레이블 값의 가짓수가 많으면 시계열이 그만큼 늘어납니다. 사용자 ID를 레이블에 넣으면 사용자 수만큼 시계열이 생깁니다.

메모리와 저장 공간이 늘고 쿼리가 느려집니다. 레이블은 값의 종류가 제한적인 것만 넣어야 합니다. 상세 정보가 필요하면 로그나 트레이스 쪽에서 봅니다.

**rate와 increase의 차이는 무엇입니까**

`rate`는 초당 증가율이고 `increase`는 구간 총 증가량입니다. 둘 다 Counter의 리셋(앱 재시작)을 감지해 보정합니다.

Counter를 그냥 그리면 우상향 직선만 보이므로 반드시 이 함수들로 감싸야 합니다. `irate`는 마지막 두 샘플만 보는데 그래프가 튀어서 보통은 `rate`를 씁니다.

---

## 더 볼 것

- [[Pushgateway]] 클러스터 밖에서 우회할 때 쓴 것
- [[Blackbox Exporter]] 밖에서 찔러 보는 쪽
- [[OpenTelemetry]] 2단계에서 옮겨간 방식
- [[docker-compose]] 이 스택을 올린 구성
- [[02 Observability 구축]] 왜 2단계로 갔는지
