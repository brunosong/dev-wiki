# Loki와 Promtail

- 어디서 썼나: [[02 Observability 구축]], [[01 레거시 현대화와 시스템 안정화]] (웅진씽크빅)
- 한 줄: 로그를 메타데이터 중심으로 인덱싱해 싸게 저장하고, Grafana에서 메트릭과 같이 보게 해 주는 로그 스택입니다.

---

## 왜 이걸 썼나

이전 회사(비상교육)에서 Filebeat와 Logstash, Elasticsearch를 써 봤습니다. 익숙한 건 그쪽이었습니다. 그런데도 Loki를 골랐습니다.

이유가 셋입니다.

- **Grafana와 붙이기 쉽습니다.** 메트릭과 로그를 한 화면에서 봐야 했습니다. 그래프에서 이상한 시점을 찾고 바로 그 시각의 로그로 넘어가는 흐름이 필요했습니다.
- **저장 비용이 적습니다.** Loki는 로그 본문을 풀텍스트 인덱싱하지 않고 레이블만 인덱싱합니다.
- **서버가 넉넉하지 않았습니다.** 인스턴스 한 대로 시작한 상황이라 저장 비용이 곧 제약이었습니다.

풀어야 할 문제도 있었습니다. K8s 파드 로그는 특정 서버에 일정 기간만 남고, 새 파드가 생기면 기존 로그가 사라집니다. 장애가 나도 어느 파드에서 났는지 확인할 방법이 없었습니다.

---

## 기본 개념

**Loki는 Elasticsearch와 인덱싱 방식이 다릅니다.**

| | Elasticsearch | Loki |
| --- | --- | --- |
| 인덱싱 | 로그 본문 전체를 역색인 | 레이블만 인덱싱 |
| 저장 비용 | 큼 | 작음 |
| 검색 방식 | 어떤 단어든 빠르게 찾음 | 레이블로 좁힌 뒤 본문을 grep |
| 적합한 상황 | 임의 검색이 잦을 때 | 어느 서비스의 로그인지 알고 그 안에서 찾을 때 |

Loki는 "어느 서비스, 어느 파드"까지는 인덱스로 빠르게 좁히고, 그 안에서 문자열을 찾는 건 순차 탐색입니다. 그래서 레이블 설계가 중요합니다. 레이블이 너무 적으면 좁혀지지 않아 느리고, 너무 많으면 [[Prometheus]]와 같은 카디널리티 문제가 생깁니다.

**Promtail**은 로그 파일을 읽어 Loki로 보내는 에이전트입니다. Prometheus의 서비스 디스커버리와 relabel 개념을 그대로 씁니다. 설정이 Prometheus와 닮은 이유입니다.

---

## 예제

### Promtail 설정

파드 로그를 서버에 폴더별로 모아 두고 폴더마다 Job을 만드는 구성입니다.

```yaml
server:
  http_listen_port: 9080

positions:
  filename: /tmp/positions.yaml    # 어디까지 읽었는지 기록

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: shop-api
    static_configs:
      - targets: [localhost]
        labels:
          job: shop-api
          env: prod
          __path__: /var/log/services/shop-api/*.log

  - job_name: shop-cms
    static_configs:
      - targets: [localhost]
        labels:
          job: shop-cms
          env: prod
          __path__: /var/log/services/shop-cms/*.log
```

`positions.yaml`이 중요합니다. Promtail이 재시작해도 이 파일 덕에 이어서 읽습니다. 이게 없으면 처음부터 다시 보내 중복이 생깁니다.

### 여러 줄 로그 합치기

Java 스택 트레이스는 한 줄이 아닙니다. 그대로 두면 로그 한 줄이 수십 개로 쪼개집니다.

```yaml
    pipeline_stages:
      - multiline:
          # 타임스탬프로 시작하는 줄이 새 로그의 시작
          firstline: '^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}'
          max_wait_time: 3s
      - regex:
          expression: '^(?P<time>\S+ \S+)\s+(?P<level>\w+)\s+.*'
      - labels:
          level:
```

`multiline`으로 스택 트레이스를 한 덩어리로 만들고, `regex`로 로그 레벨을 뽑아 레이블로 붙입니다. 그러면 `{level="ERROR"}`로 에러만 볼 수 있습니다.

### LogQL

PromQL과 문법이 닮았습니다.

```logql
# 특정 서비스의 로그
{job="shop-api"}

# 문자열 포함 (레이블로 좁힌 뒤 본문 검색)
{job="shop-api"} |= "OrderService"

# 제외
{job="shop-api"} != "health"

# 정규식
{job="shop-api"} |~ "timeout|refused"

# 에러만
{job="shop-api", level="ERROR"}

# 로그를 메트릭으로 (분당 에러 수)
sum(rate({job="shop-api"} |= "ERROR" [1m]))

# 서비스별 에러 발생률
sum by(job) (rate({env="prod"} |= "ERROR" [5m]))

# JSON 로그 파싱 후 필드로 필터
{job="shop-api"} | json | duration > 1000
```

`|=`는 포함, `!=`는 제외, `|~`는 정규식입니다. 앞의 `{}` 부분이 인덱스로 좁히는 곳이고 뒤가 순차 탐색이라, `{}`를 최대한 좁게 잡아야 빠릅니다.

`rate`로 감싸면 로그를 메트릭처럼 다룰 수 있습니다. 에러 로그 발생률에 알림을 걸 때 씁니다.

### Logback Loki Appender

나중에 Promtail을 거치지 않고 앱에서 바로 보내는 방식으로 바꿨습니다.

```xml
<appender name="LOKI" class="com.github.loki4j.logback.Loki4jAppender">
    <http>
        <url>http://loki:3100/loki/api/v1/push</url>
    </http>
    <format>
        <label>
            <pattern>app=${APP_NAME},host=${HOSTNAME},level=%level</pattern>
        </label>
        <message>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </message>
        <sortByTime>true</sortByTime>
    </format>
</appender>
```

파일을 거치지 않으니 수집 지연이 줄고 Promtail을 관리할 필요가 없습니다. 대신 앱이 Loki에 직접 의존하게 됩니다.

---

## 내가 부딪힌 것

**파드 로그가 사라지는 문제가 애초의 출발점이었습니다.** K8s 파드 로그는 특정 서버에 일정 기간만 남고 새 파드가 생기면 지워집니다. 며칠 전 배포에서 난 에러를 찾으려 해도 폴더가 없습니다. Loki로 모으면서 이게 해결됐습니다.

**로그가 너무 많아서 못 보는 상태였습니다.** 요청 하나에 로그가 10개 이상 찍혔습니다. Loki를 붙이기 전에 무분별한 `logger.info()`를 걷어내는 작업이 먼저였습니다. 수집 도구를 붙인다고 로그가 읽히는 게 아닙니다. 이 작업으로 로그 파일 크기가 최대 50퍼센트 이상 줄었습니다.

**레이블 설계를 잘못하면 느립니다.** `{env="prod"}`처럼 넓게 잡고 본문 검색을 하면 전체를 훑습니다. `{job="shop-api", level="ERROR"}`처럼 좁힌 뒤 찾아야 합니다.

**Promtail과 Loki Appender는 트레이드오프가 있습니다.** Promtail은 앱과 독립적이라 앱이 죽어도 남은 로그를 보내지만, 새 서비스가 생길 때마다 설정을 추가해야 합니다. Appender는 자동이지만 앱이 Loki에 의존하고 Loki가 죽으면 앱 쪽에 영향이 갈 수 있습니다.

---

## 면접에서 나올 질문

**ELK를 써 봤는데 왜 Loki를 골랐습니까**

세 가지였습니다. 메트릭과 로그를 한 화면에서 봐야 해서 Grafana 호환성이 중요했고, 메타데이터만 인덱싱하는 방식이라 저장 비용이 적었고, 모니터링 서버가 인스턴스 한 대뿐이라 그 비용이 곧 제약이었습니다.

익숙한 도구를 고르는 게 늘 맞는 건 아니라고 봤습니다. 그때 상황에서 필요한 게 무엇인지가 먼저입니다.

**Loki와 Elasticsearch의 인덱싱 방식 차이가 무엇입니까**

Elasticsearch는 로그 본문 전체를 역색인으로 만듭니다. 어떤 단어든 빠르게 찾을 수 있지만 인덱스가 원본보다 커지기도 합니다.

Loki는 레이블만 인덱싱하고 본문은 압축해 덩어리로 저장합니다. 검색할 때 레이블로 범위를 좁힌 뒤 그 안을 순차 탐색합니다. 저장은 싸지만 레이블로 좁혀지지 않는 검색은 느립니다.

그래서 "어느 서비스의 로그인지 알고 그 안에서 찾는" 패턴에 맞고, "전체에서 임의의 문자열을 찾는" 패턴에는 ELK가 낫습니다.

**Promtail 대신 Logback Appender로 바꾼 이유는 무엇입니까**

Promtail은 로그 파일을 읽는 방식이라 앱과 독립적입니다. 대신 새 서비스가 생길 때마다 Promtail 설정에 경로를 추가해야 합니다. 서비스가 20개가 넘어가면 이게 일이 됩니다.

Appender는 앱이 직접 보내니 설정 추가가 필요 없습니다. 대신 앱이 Loki에 의존하게 됩니다. 서비스 수가 계속 늘어나는 상황이라 자동 수집 쪽을 골랐습니다.

**로그 수집 도구를 붙이면 로그 문제가 해결됩니까**

아닙니다. 제가 겪은 건 로그가 없어서가 아니라 너무 많아서 못 보는 상태였습니다. 요청 하나에 10개 이상이 찍혀서 개발자들이 로그 보는 것 자체를 포기했습니다.

수집 도구를 붙이기 전에 무분별한 로그를 걷어내고, 프로파일별로 레벨을 나누고, 에러 로그를 따로 분리하는 작업이 먼저였습니다. 그 다음에 Loki를 붙이니 의미가 생겼습니다.

---

## 더 볼 것

- [[Prometheus]] 같은 Grafana에서 함께 보는 쪽
- [[OpenTelemetry]] 로그 수집을 이쪽으로 옮긴 경위
- [[docker-compose]] Loki와 Promtail을 올린 구성
- [[01 레거시 현대화와 시스템 안정화]] 로그를 걷어낸 작업
