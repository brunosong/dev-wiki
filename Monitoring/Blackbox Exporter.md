# Blackbox Exporter

- 어디서 썼나: [[02 Observability 구축]] (웅진씽크빅)
- 한 줄: 밖에서 HTTP나 TCP로 찔러 보고 살아 있는지, 얼마나 걸리는지를 Prometheus 메트릭으로 내주는 도구입니다.

---

## 왜 이걸 썼나

Actuator로 가져오는 메트릭은 **애플리케이션이 살아 있을 때만** 나옵니다. 앱이 죽거나 아예 안 뜨면 메트릭 자체가 없습니다. 그런데 "없는 것"과 "0인 것"은 다릅니다. 대시보드에서는 둘 다 그래프가 끊긴 것처럼 보입니다.

Blackbox Exporter는 밖에서 두드립니다. 앱이 죽었으면 `probe_success 0`이 나옵니다. 값이 없는 게 아니라 실패했다는 값이 남습니다. 그래서 알림을 걸 수 있습니다.

당시 Pushgateway 방식을 쓰고 있었는데, Pushgateway는 애플리케이션이 메트릭을 안 보내도 옛 값을 계속 들고 있는 문제가 있었습니다. 죽은 파드가 살아 있는 것처럼 보이는 상황이라, 밖에서 직접 확인하는 수단이 따로 필요했습니다.

---

## 기본 개념

이름의 "블랙박스"는 내부를 모른 채 밖에서만 본다는 뜻입니다. 앱에 뭘 심지 않아도 됩니다.

동작 방식이 조금 특이합니다.

1. Prometheus가 Blackbox Exporter의 `/probe`를 호출하면서 대상 URL을 파라미터로 넘깁니다.
2. Blackbox Exporter가 그 URL을 실제로 찔러 봅니다.
3. 결과를 메트릭으로 돌려줍니다.

즉 Prometheus가 대상을 직접 긁는 게 아니라 **Blackbox Exporter를 대신 보내는** 구조입니다. 그래서 Prometheus 설정에 relabel 작업이 들어갑니다.

지원하는 모듈은 `http_2xx`, `http_post_2xx`, `tcp_connect`, `icmp`, `dns` 등입니다.

주요 메트릭입니다.

| 메트릭 | 의미 |
| --- | --- |
| `probe_success` | 성공이면 1, 실패면 0 |
| `probe_duration_seconds` | 전체 소요 시간 |
| `probe_http_status_code` | 응답 코드 |
| `probe_http_duration_seconds` | 단계별 시간 (resolve, connect, tls, processing, transfer) |
| `probe_ssl_earliest_cert_expiry` | 인증서 만료 시각 (유닉스 타임) |

---

## 예제

### Blackbox 설정

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_status_codes: [200]
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      method: GET
      follow_redirects: true
      preferred_ip_protocol: ip4

  http_health:
    prober: http
    timeout: 5s
    http:
      valid_status_codes: [200]
      method: GET
      fail_if_body_not_matches_regexp:
        - '"status"\s*:\s*"UP"'

  tcp_connect:
    prober: tcp
    timeout: 5s
```

`http_health`가 중요합니다. 200만 보고 판정하면 앱이 떠 있지만 DB가 끊긴 상태도 정상으로 봅니다. Actuator health 응답 본문에 `"status":"UP"`이 있는지까지 확인하면 그런 경우를 걸러냅니다.

### Prometheus 쪽 설정

```yaml
scrape_configs:
  - job_name: 'blackbox-http'
    metrics_path: /probe
    params:
      module: [http_health]
    static_configs:
      - targets:
          - https://api.example.com/actuator/health
          - https://admin.example.com/actuator/health
          - https://cms.example.com/actuator/health
    relabel_configs:
      # 원래 target을 __param_target 으로 넘긴다
      - source_labels: [__address__]
        target_label: __param_target
      # 라벨에는 실제 대상 URL 이 남게 한다
      - source_labels: [__param_target]
        target_label: instance
      # 실제로 긁는 곳은 blackbox exporter 다
      - target_label: __address__
        replacement: blackbox:9115
```

이 relabel 세 줄이 핵심입니다. 처음 보면 헷갈리는데 순서대로 읽으면 이렇습니다.

- 원래 `__address__`에 있던 대상 URL을 `__param_target`으로 옮깁니다. 이게 `/probe?target=...`의 쿼리 파라미터가 됩니다.
- 그 값을 `instance` 라벨로도 넣습니다. 대시보드에서 어느 대상인지 보이게 하려고요.
- 마지막에 `__address__`를 Blackbox Exporter 주소로 바꿉니다. Prometheus는 여기를 긁습니다.

### 쓸 만한 쿼리

```promql
# 지금 죽은 대상
probe_success == 0

# 최근 5분 가용률
avg_over_time(probe_success[5m])

# 응답이 느린 대상 (1초 초과)
probe_duration_seconds > 1

# 인증서 만료까지 남은 일수
(probe_ssl_earliest_cert_expiry - time()) / 86400

# 단계별 시간 (어디서 느린지)
probe_http_duration_seconds
```

### 알림 규칙

```yaml
groups:
  - name: blackbox
    rules:
      - alert: EndpointDown
        expr: probe_success == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} 응답 없음"

      - alert: EndpointSlow
        expr: probe_duration_seconds > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.instance }} 응답 지연 {{ $value }}초"

      - alert: SslCertExpiringSoon
        expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 14
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.instance }} 인증서 {{ $value }}일 남음"
```

`for: 2m`이 중요합니다. 한 번 실패했다고 바로 알림을 보내면 일시적인 네트워크 문제에도 시끄러워집니다. 2분간 계속 실패해야 보냅니다.

---

## 내가 부딪힌 것

**200만 보면 반쪽짜리 확인입니다.** 앱은 떠 있는데 DB 커넥션이 안 되는 상태에서도 헬스 엔드포인트가 200을 주는 경우가 있습니다. 응답 본문까지 확인하는 설정을 넣어야 의미가 있습니다.

**Blackbox Exporter 자신이 죽으면 아무것도 안 보입니다.** 감시하는 쪽이 죽는 문제입니다. 모니터링 스택 전체가 인스턴스 한 대에 있던 상황이라 그 서버가 죽으면 관측이 통째로 멈춥니다. `up{job="blackbox-http"}` 메트릭으로 exporter 자체의 생존을 함께 봐야 합니다.

**probe는 밖에서 보는 것이라 내부 사정을 모릅니다.** 응답이 느린 건 알지만 왜 느린지는 안 나옵니다. Actuator 메트릭이나 트레이스와 같이 봐야 원인을 찾습니다. 둘은 대체재가 아니라 보완재입니다.

---

## 면접에서 나올 질문

**Actuator health가 있는데 Blackbox Exporter를 왜 또 씁니까**

관측 지점이 다릅니다. Actuator는 앱 안에서 나오는 값이라 앱이 죽으면 메트릭 자체가 없어집니다. "값이 없는 것"과 "값이 0인 것"은 대시보드에서 비슷하게 보이지만 의미가 다릅니다.

Blackbox는 밖에서 찌르므로 앱이 죽으면 `probe_success 0`이라는 값이 남습니다. 값이 남아야 알림을 걸 수 있습니다.

당시 Pushgateway를 쓰고 있었는데 앱이 메트릭을 안 보내도 옛 값이 남아 있는 문제가 있어서, 밖에서 확인하는 수단이 더 필요했습니다.

**Prometheus가 대상을 직접 긁으면 되지 않습니까**

Blackbox는 Prometheus가 못 하는 일을 합니다. Prometheus는 `/metrics` 같은 메트릭 엔드포인트를 긁는 도구지 임의의 URL이 살아 있는지 확인하는 도구가 아닙니다. TLS 인증서 만료, DNS 해석 시간, TCP 연결 시간 같은 것도 Blackbox가 줍니다.

구조도 특이한데, Prometheus가 Blackbox Exporter를 긁고 Blackbox가 실제 대상을 찌릅니다. 그래서 relabel로 대상 URL을 파라미터로 넘기는 설정이 필요합니다.

**헬스체크 알림을 바로 보내지 않고 for를 두는 이유는 무엇입니까**

일시적인 실패에 알림이 오면 사람들이 알림을 무시하게 됩니다. 한두 번 실패는 네트워크 상황일 수 있으니 일정 시간 계속 실패할 때만 보냅니다.

알림은 많이 오는 것보다 신뢰할 수 있는 게 중요합니다. 무시되기 시작하면 없는 것과 같습니다.

---

## 더 볼 것

- [[docker-compose]] 이 exporter를 띄운 구성
- [[02 Observability 구축]] 전체 관측 체계에서 어디에 있었는지
