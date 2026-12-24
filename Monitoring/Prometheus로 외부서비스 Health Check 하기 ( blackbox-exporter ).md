---
tags:
  - Prometheus
---

# Prometheus로 외부서비스 Health Check 하기 (blackbox-exporter)

회사 내부에서 관리하는 서비스가 아니라 외부 서비스를 Health Check 하고 싶다는 요청을 받았습니다. 여러 방법을 생각하다가 프로메테우스로 구성해 보기로 했습니다.

---

## 요건

---

## 프로메테우스를 쓸 수 있을까

프로메테우스는 설정 파일을 통해 풀링하는 방식으로 메트릭을 수집합니다. 외부 서비스가 메트릭을 제공해 준다면 그냥 풀링해 오면 되지만, 외부 서비스는 메트릭을 제공하지 않습니다.

단순하게 생각하면 어차피 풀링 방식이니, 외부 서비스를 풀링해서 리턴 코드만 확인한 뒤 설정에서 커스텀해 메트릭을 만들어 저장할 수 있을 것 같았습니다.

찾아보니 프로메테우스 자체에 그 기능은 없고 `blackbox-exporter`라는 프로메테우스 모듈이 있었습니다. `blackbox-exporter`를 보기 전에 Whitebox Monitoring과 Blackbox Monitoring을 잠깐 정리하겠습니다.

> [!info]
> Whitebox Monitoring & Blackbox Monitoring
>
> - Whitebox Monitoring은 보통 에이전트나 소프트웨어를 설치해서 모니터링하는 것을 말합니다. Zabbix, PRTG, Prometheus 등 일반적인 모니터링 기술이 여기에 속합니다.
> - Blackbox Monitoring은 시스템 내부가 어떻게 동작하는지보다 관측 가능한 행위에 초점을 두는 모니터링 기법입니다.
>     - CPU가 어떻게 동작하는지보다는 CPU 사용량이 얼마인지
>     - 메모리가 어떻게 동작하는지보다는 메모리 사용량이 얼마인지
>     - TCP가 어떻게 동작하는지보다는 실행 중인 프로세스에 TCP 연결이 가능한지

---

## blackbox-exporter

프로메테우스 재단은 Blackbox Monitoring을 지원하려고 공식적으로 blackbox-exporter를 제공합니다. HTTP, HTTPS, TCP, ICMP, DNS 등의 프로토콜 위에서 동작하는 엔드포인트에 대해 Blackbox Monitoring을 할 수 있게 해줍니다.

### blackbox-exporter 설정

도커 허브 공식 이미지입니다.

[Docker](https://hub.docker.com/r/prom/blackbox-exporter/)

다른 이미지들은 보통 이미지 안에 설정 파일이 있지만 이 이미지는 그렇지 않습니다. 설정 파일을 만든 뒤 마운트하고, 옵션으로 설정 파일 경로를 지정해 줘야 합니다.

```yaml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2"]
      valid_status_codes: []  # 2xx status codes are considered valid by default
      method: GET
      no_follow_redirects: false
      fail_if_ssl: false
      fail_if_not_ssl: false
```

위처럼 blackbox.yml 파일을 만듭니다.

그리고 아래와 같이 도커를 기동합니다.

```bash
docker run -d -p 9115:9115 --name blackbox_exporter -v ${pwd}:/config prom/blackbox-exporter --config.file=/config/blackbox.yml
```

### Prometheus 설정

```yaml
- job_name : "blackbox"
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
        - http://example.com/health
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter:9115
```

프로메테우스 Targets 화면에 이렇게 나옵니다.

| Endpoint | State | Labels | Last Scrape | Scrape Duration |
| --- | --- | --- | --- | --- |
| `http://<blackbox-exporter 주소>:9115/probe` (module="http_2xx", target="http://example.com/health") | UP | instance="http://example.com/health", job="blackbox" | 12.602s ago | 3.769ms |

정상적으로 메트릭을 수집하고 있습니다.
