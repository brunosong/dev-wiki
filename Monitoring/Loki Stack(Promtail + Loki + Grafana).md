---
tags:
  - Loki
---

# Loki Stack(Promtail + Loki + Grafana)

Promtail은 로그 파일이 있는 서버에 설치되어, 로그 파일을 관리하는 서버로 로그를 전송합니다. Loki는 Promtail로부터 로그를 수신합니다.

구성은 이렇습니다.

![[Loki Stack(Promtail + Loki + Grafana) 01.png]]

EC2를 쓴다면 promtail을 서버별로 설치해서 씁니다. 다만 promtail 서버를 따로 만들어 여러 서버를 호출하게 할 수도 있어 보입니다.

EC2마다 설치하는 편이, 다른 서버에 영향이 있더라도 독립적으로 로그를 수집할 수 있어 낫다고 생각합니다.

---

## 다운로드

promtail 다운

`wget https://github.com/grafana/loki/releases/download/v2.8.4/promtail-linux-amd64.zip`

promtail 설정 파일 다운

`wget https://raw.githubusercontent.com/grafana/loki/main/clients/cmd/promtail/promtail-local-config.yaml`

[https://github.com/grafana/loki/releases](https://github.com/grafana/loki/releases)  다운로드 releases 정보

---

## 압축파일 해제

`unzip promtail-linux-amd64.zip`

---

## Promtail 실행

`./promtail-linux-amd64 -config.file=promtail-local-config.yaml`

`nohup /home/ubuntu/promtail/promtail-linux-arm64 \ -config.file=/home/ubuntu/promtail/promtail-local-config.yaml \ > /home/ubuntu/promtail/promtail.log 2>&1 &`

`promtail-local-config.yaml`

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://localhost:3100/loki/api/v1/push

scrape_configs:
- job_name: system
  static_configs:
  - targets:
      - localhost
    labels:
      job: varlogs
      __path__: /var/log/*log

# LMS
- job_name: shop-api
  static_configs:
  - targets:
      - localhost
    labels:
      job: tomcatlogs
      __path__: /server/logs/shop-api/*log
#      __path__: /server/logs/shop-api/**/*log #폴더도 가능하다.

```

scrape_configs는 Promtail에서 Loki로 로그를 전송하기 위한 설정입니다.

- `server.http_listen_port` : promtail 포트입니다.
- `server.grpc_listen_port` : 랜덤 포트입니다.
- `clients` : Loki 서버의 위치입니다.
- `job_name` : 로그 그룹을 구별하는 이름입니다.
- `targets` : Promtail 구버전에서는 필수로 작성해야하는 옵션이지만 현재는 아닙니다.

    Prometheus 에서 직접적으로 사용하기위한 코드입니다.

- `labels` : 모든 로그 라인에 대해 해당 라벨을 적용합니다. 주로 애플리케이션 이름을 사용합니다.
- `path` : Promtail을 사용하는 핵심입니다. 읽을 로그의 위치를 지정합니다.

![[Loki Stack(Promtail + Loki + Grafana) 02.png]]

Promtail 서비스 구조입니다.

---

## Loki 란?

Loki는 엘라스틱서치처럼 로그를 저장하는 일종의 데이터베이스입니다.

---

## Loki 설치

도커로 설치합니다.

`docker run -d --restart=on-failure --name=loki -v /home/brunosong/docker_mount/loki:/etc/loki -p 3100:3100 grafana/loki`

아직 볼륨을 어디로 잡아야 할지 몰라서 설정 파일이 있는 곳만 볼륨으로 잡았습니다.

- 데이터를 저장하는 곳의 마운트 정보입니다.
    - 컨테이너 안의 /loki가 데이터 저장소입니다.
    - `v /home/brunosong/docker_mount/loki-data/loki:/loki`
    - 하지만 권한 문제로 제대로 되지 않았습니다. 확인 필요합니다.

기본 설정 파일은 `local-config.yaml`입니다.

```java
auth_enabled: false

server:
  http_listen_port: 3100

# 신규로 추가한 부분 ( promtail 에서 Too Many 오류가 날때 사용함 )
# 다른 부분은 기본으로 되어있음
limits_config:
  ingestion_rate_mb: 64
  ingestion_burst_size_mb: 128
  max_concurrent_tail_requests: 20
  max_cache_freshness_per_query: 10m
  max_streams_per_user: 100000

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2020-10-24
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

ruler:
  alertmanager_url: http://localhost:9093

```

---

## 로그 유지 기간

기본적으로 Loki로 전송된 로그는 영원히 유지됩니다.

하지만 현실적으로 용량 한계가 있어 7일치만 두려고 합니다.

[https://grafana.com/docs/loki/latest/operations/storage/retention/#configuring-the-retention-period](https://grafana.com/docs/loki/latest/operations/storage/retention/#configuring-the-retention-period)

“ [Grafana Loki의 보존은 Table Manager](https://grafana.com/docs/loki/latest/operations/storage/retention/#table-manager) 또는 [Compactor를](https://grafana.com/docs/loki/latest/operations/storage/retention/#compactor) 통해 수행됩니다 .”

라고 적혀 있습니다. 보존 설정은 저 두 가지가 맡고 있다는 얘기입니다.

“기본적으로 `table_manager.retention_deletes_enabled`또는 `compactor.retention_enabled`플래그가 설정되지 않은 경우 Loki로 전송된 로그는 영원히 유지됩니다.”
