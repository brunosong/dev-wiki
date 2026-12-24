# docker-compose

- 어디서 썼나: [[02 Observability 구축]] (웅진씽크빅, EC2 한 대에 모니터링 도구 프로비저닝). 예전에는 웅진 개발 환경 CD에도 썼다고 적었지만 확실하지 않아 뺐습니다(2026-10-07)
- 한 줄: 여러 컨테이너를 YAML 하나로 정의하고 함께 띄우는 도구입니다.

---

## 왜 이걸 썼나

모니터링 도구를 올릴 인스턴스 한 대만 받은 상황이었습니다. Prometheus, Grafana, Loki, Promtail, Pushgateway 같은 도구를 한 대에 올려야 하는데, 각각 설치하고 설정하면 재현이 안 됩니다. compose 파일 하나로 묶어 두면 서버가 바뀌어도 그대로 다시 올릴 수 있습니다.

---

## 기본 개념

`docker-compose.yml`에 서비스를 정의하고 `docker compose up`으로 함께 띄웁니다.

| 키워드 | 무엇 |
| --- | --- |
| services | 컨테이너 하나가 서비스 하나 |
| image / build | 이미지를 받아 쓸지 직접 빌드할지 |
| ports | 호스트와 컨테이너 포트 연결 |
| volumes | 호스트 경로나 볼륨을 컨테이너에 붙임 |
| environment | 환경변수 |
| depends_on | 기동 순서 |
| networks | 컨테이너끼리 통신할 네트워크 |

같은 네트워크에 있으면 **서비스 이름으로 서로를 부를 수 있습니다.** `prometheus`에서 `http://pushgateway:9091`로 접근하는 식입니다. 이게 compose를 쓰는 큰 이유입니다.

`-p` 옵션으로 프로젝트 이름을 주면 같은 compose 파일로 여러 벌을 띄울 수 있습니다. 블루그린은 이걸 이용합니다.

---

## 예제

### 모니터링 스택

인스턴스 한 대에 관측 도구를 올린 구성입니다.

```yaml
version: "3.8"

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.retention.time=30d"
    networks: [monitoring]
    restart: unless-stopped

  pushgateway:
    image: prom/pushgateway:latest
    container_name: pushgateway
    ports:
      - "9091:9091"
    networks: [monitoring]
    restart: unless-stopped

  blackbox:
    image: prom/blackbox-exporter:latest
    container_name: blackbox
    ports:
      - "9115:9115"
    volumes:
      - ./blackbox/config.yml:/etc/blackbox_exporter/config.yml
    networks: [monitoring]
    restart: unless-stopped

  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yml:/etc/loki/local-config.yaml
      - loki-data:/loki
    networks: [monitoring]
    restart: unless-stopped

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - ./promtail/promtail-config.yml:/etc/promtail/config.yml
      - /var/log/services:/var/log/services:ro
    depends_on: [loki]
    networks: [monitoring]
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD}
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    depends_on: [prometheus, loki]
    networks: [monitoring]
    restart: unless-stopped

volumes:
  prometheus-data:
  loki-data:
  grafana-data:

networks:
  monitoring:
    driver: bridge
```

짚어 둘 점 몇 가지입니다.

- Prometheus 설정에서 `pushgateway:9091`, `blackbox:9115`처럼 서비스 이름으로 부를 수 있습니다. IP를 몰라도 됩니다.
- 데이터는 named volume에 둡니다. 컨테이너를 지워도 남습니다.
- `restart: unless-stopped`로 서버가 재부팅돼도 다시 뜹니다.
- Grafana 비밀번호는 `.env` 파일이나 환경변수로 주입합니다. compose 파일에 직접 쓰지 않습니다.

### 블루그린 배포 (참고 예제, 실무 경험 아님)

같은 compose 파일을 프로젝트 이름만 바꿔 두 벌 띄웁니다.

```yaml
version: "3.8"

services:
  app:
    image: ${REGISTRY}/${APP_NAME}:${IMAGE_TAG}
    ports:
      - "${APP_PORT}:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      TZ: Asia/Seoul
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 30s
    restart: unless-stopped
```

배포 스크립트입니다.

```bash
#!/usr/bin/env bash
set -e

ACTIVE=$(cat /opt/deploy/active)          # blue 또는 green
if [ "$ACTIVE" = "blue" ]; then
  NEXT=green; NEXT_PORT=8082
else
  NEXT=blue;  NEXT_PORT=8081
fi

echo "[deploy] $ACTIVE -> $NEXT"

# 다음 색 기동
APP_PORT=$NEXT_PORT IMAGE_TAG=$1 \
  docker compose -p "${APP_NAME}-${NEXT}" up -d

# 헬스체크 대기
for i in $(seq 1 30); do
  if curl -sf "http://localhost:${NEXT_PORT}/actuator/health" > /dev/null; then
    echo "[deploy] health ok"
    break
  fi
  if [ "$i" = "30" ]; then
    echo "[deploy] health failed, rollback"
    docker compose -p "${APP_NAME}-${NEXT}" down
    exit 1
  fi
  sleep 2
done

# Nginx upstream 전환
sed -i "s/127.0.0.1:[0-9]*/127.0.0.1:${NEXT_PORT}/" /etc/nginx/conf.d/upstream.conf
nginx -s reload

echo "$NEXT" > /opt/deploy/active

# 이전 색 정리
docker compose -p "${APP_NAME}-${ACTIVE}" down
```

핵심은 세 가지입니다.

- `-p` 프로젝트 이름으로 두 벌을 구분합니다. 컨테이너 이름과 네트워크가 프로젝트별로 따로 생깁니다.
- 헬스체크를 통과해야 Nginx를 바꿉니다. 실패하면 새 컨테이너를 내리고 끝냅니다. 트래픽은 계속 이전 색으로 갑니다.
- 전환 후에 이전 색을 내립니다. 순서가 반대면 잠깐 끊깁니다.

### 자주 쓰는 명령

```bash
docker compose up -d              # 백그라운드로 기동
docker compose ps                 # 상태 확인
docker compose logs -f prometheus # 특정 서비스 로그
docker compose down               # 컨테이너 제거 (볼륨은 남음)
docker compose down -v            # 볼륨까지 제거
docker compose pull               # 이미지만 최신으로
docker compose up -d --no-deps app  # 특정 서비스만 다시 띄움
```

`--no-deps`는 의존 서비스를 건드리지 않고 하나만 재기동할 때 씁니다. 앱만 배포하고 DB는 그대로 둘 때 필요합니다.

---

## 내가 부딪힌 것

**depends_on은 기동 순서만 보장하고 준비 상태는 보장하지 않습니다.** `depends_on: [loki]`라고 써도 Loki 컨테이너가 뜬 것이지 Loki가 요청을 받을 준비가 된 게 아닙니다. Promtail이 먼저 붙으려다 실패할 수 있습니다. `restart: unless-stopped`를 걸어 두면 실패해도 다시 시도합니다. 정확하게 하려면 `healthcheck`와 `depends_on: condition: service_healthy`를 씁니다.

**볼륨 마운트 경로를 상대경로로 쓰면 실행 위치에 따라 달라집니다.** compose 파일이 있는 디렉터리 기준이라 다른 곳에서 실행하면 안 붙습니다.

---

## 면접에서 나올 질문

**depends_on만으로 기동 순서 문제가 해결됩니까**

아닙니다. 컨테이너가 뜬 것과 서비스가 준비된 것은 다릅니다. `healthcheck`를 정의하고 `depends_on`에 `condition: service_healthy`를 붙이거나, `restart` 정책으로 실패 시 재시도하게 해야 합니다.

**모니터링 스택을 compose로 묶은 이유는 무엇입니까**

인스턴스 한 대만 받은 상황이라 도구 여러 개를 그 위에 올려야 했습니다. 각각 설치하면 재현이 안 되고, 서버가 바뀌면 처음부터 다시 해야 합니다. compose 파일 하나로 두면 그대로 다시 올릴 수 있고, 어떤 도구가 어떤 설정으로 도는지 파일 하나에 드러납니다.

컨테이너끼리 서비스 이름으로 통신할 수 있다는 점도 컸습니다. Prometheus 설정에 IP 대신 `pushgateway:9091`을 쓰면 됩니다.

---

## 더 볼 것

- [[Blackbox Exporter]] 위 스택에 포함된 도구
- [[02 Observability 구축]] 모니터링 스택을 왜 이렇게 구성했는지
