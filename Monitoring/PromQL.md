# PromQL

프로메테우스는 시계열 DB이기 때문에 실제로 쿼리를 해서 데이터를 불러올 수 있습니다. 그때 사용하는 언어가 Prometheus Query Language인 **PromQL**입니다.

프로메테우스에 쌓인 시계열 데이터를 조회, 집계, 계산 하기 위한 전용 쿼리 언어입니다.
SQL과는 문법이 많이 다르며, SQL이 "테이블에서 행을 뽑는" 언어라면, PromQL은 "시계열을 골라서 시간축 위에서 계산하는" 언어라고 보면 됩니다.

> 시계열 DB는 자기만의 쿼리 언어가 대부분 존재합니다. 그렇기에 제품이 변경되면 다른 언어를 사용해야 합니다.

## 데이터 모양

데이터는 이렇게 생겼습니다.

```
http_requests_total{method="GET",  status="200", instance="server-1"} → 1523
http_requests_total{method="GET",  status="200", instance="server-2"} → 982
http_requests_total{method="POST", status="500", instance="server-1"} → 3
```

- **http_requests_total** : 메트릭 이름
- `{...}` 안의 `method`, `status` 같은 것 : 레이블(Label)
- 마지막 숫자 → 값

레이블 조합 하나하나가 **별개의 시계열**입니다. 이 부분을 이해해야 프로메테우스에서 쿼리를 하여 데이터를 뽑을 수 있습니다.

## PromQL의 4가지 표현식 타입

PromQL 쿼리는 결과로 이 중 하나를 반환합니다:

1. **Instant vector**: 특정 시점의 시계열들 (각 시계열당 값 1개)
2. **Range vector**: 일정 시간 구간의 시계열들 (각 시계열당 값 여러 개)
3. **Scalar**: 단일 숫자
4. **String**: 문자열 (거의 안 씀)

이 부분이 상당히 중요합니다. 어떤 함수는 range vector만 받고, 어떤 건 instant vector만 받습니다.

## 1단계: 시계열 고르기 (Selector)

**메트릭 이름만**

```promql
http_requests_total
```

→ 모든 `http_requests_total` 시계열을 가져옴

**레이블로 필터링**

```promql
http_requests_total{status="500"}
```

→ status가 500인 것만

```promql
http_requests_total{status=~"5.."}
```

→ 정규식 매칭. 500번대 전부 (`=~`는 정규식, `!~`는 부정 정규식)

**시간 구간 지정 (Range vector)**

```promql
http_requests_total[5m]
```

→ 지난 5분간의 모든 데이터 포인트. 대괄호로 시간을 붙이는 게 핵심 문법입니다.
단위: `s`(초), `m`(분), `h`(시간), `d`(일), `w`(주)

## 2단계: 연산자

**산술 / 비교**

```promql
node_memory_used_bytes / node_memory_total_bytes * 100
```

→ 메모리 사용률(%) 계산

**같은 레이블끼리 짝지어서 계산이 가능합니다.**
`{instance="server-1"}`인 used와 `{instance="server-1"}`인 total이 짝을 이뤄서 나눠지는 식. 레이블이 다르면 매칭이 안 되니 주의해야 해요.

## 3단계: 집계 연산자

여러 시계열을 하나로 묶을 때 사용합니다.

```promql
sum(http_requests_total)
```

→ 모든 시계열 값을 다 더해서 하나로

```promql
sum by (status) (http_requests_total)
```

→ status 별로 묶어서 합산. `status=200`끼리, `500`끼리 따로 합쳐짐

```promql
sum without (instance) (http_requests_total)
```

→ `instance` 레이블만 빼고 나머지로 묶어서 합산

자주 쓰는 집계 함수: `sum`, `avg`, `min`, `max`, `count`, `topk`, `bottomk`, `quantile`

## 4단계: 함수 (가장 중요한 두 개)

### `rate()`: 초당 증가율

```promql
rate(http_requests_total[5m])
```

→ 지난 5분 동안 초당 평균 몇 건 증가했는지

`http_requests_total` 같은 카운터(누적값)는 그냥 보면 의미가 없습니다. "5초 동안 100건 증가했다"가 정보지, "현재 누적 152,214,124건"은 별로 안 중요합니다. 그래서 `rate()`로 변화율을 뽑는 게 카운터 다루는 기본기입니다.

`rate()`는 range vector를 인자로 받습니다. 그래서 항상 `[5m]` 같은 시간 구간이 필요합니다.

### `increase()`: 구간 동안 증가량

```promql
increase(http_requests_total[1h])
```

→ 지난 1시간 동안 총 몇 건 늘었는지

### 그 외 자주 쓰는 것들

- `irate()`: 가장 최근 두 점만으로 계산한 순간 증가율
- `histogram_quantile()`: 히스토그램에서 백분위수(p95, p99 등) 계산
- `avg_over_time()`, `max_over_time()`: 구간 평균/최댓값

---

## 실전 예시 몇 개

**CPU 사용률(%)**

```promql
100 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100
```

**서비스별 초당 에러 수**

```promql
sum by (service) (rate(http_requests_total{status=~"5.."}[5m]))
```

**응답 시간 p95**

```promql
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

**메모리 사용률이 80% 넘는 인스턴스**

```promql
(node_memory_used_bytes / node_memory_total_bytes) * 100 > 80
```

마지막처럼 비교 연산도 PromQL의 일부예요. 조건을 만족하는 시계열만 반환해줘서, 이게 그대로 **알림 규칙**으로 쓰여요.

---

## 정리하면

PromQL을 쓸 때 머릿속에서 도는 흐름은 대체로 이래요:

1. 어떤 메트릭을 볼지 고른다 (selector)
2. 필요하면 시간 구간을 붙인다 `[5m]`
3. 카운터면 `rate()`로 변화율로 바꾼다
4. 여러 시계열을 `sum by (...)` 같은 걸로 묶는다
5. 필요하면 산술 연산이나 비교를 더한다

## 관련 문서

- [[프로메테우스]]
- [[시계열(Time Series)이란]]
- [[데이터 수집]]
