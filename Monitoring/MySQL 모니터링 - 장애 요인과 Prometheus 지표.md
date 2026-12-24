
MySQL을 Prometheus에서 모니터링하려면 **mysqld_exporter**가 필요합니다. 모든 메트릭은 exporter가 MySQL에서 수집한 데이터를 기준으로 합니다.

---

### 장애가 발생하는 구조

MySQL 장애의 대부분은 결국 **커넥션 고갈**로 귀결됩니다. 하지만 커넥션 고갈 자체가 원인이 아니라 **결과**입니다. 진짜 원인은 슬로우 쿼리와 락 경합입니다.

```
슬로우 쿼리 / 락 경합
        │
        ▼
커넥션을 오래 점유 (Sleep으로 못 돌아감)
        │
        ▼
Threads_running 급증
        │
        ▼
Threads_connected가 max_connections에 근접
        │
        ▼
신규 커넥션 거절 (Too many connections)
        │
        ▼
애플리케이션 전체 장애
```

모니터링의 목적은 **커넥션 고갈을 보는 것이 아니라, 고갈이 일어나기 전에 슬로우 쿼리와 락 경합을 미리 잡는 것**입니다.

---

### 1. 슬로우 쿼리

슬로우 쿼리가 발생하면 커넥션을 오래 점유하고, 그 커넥션이 Sleep으로 돌아오지 못해 커넥션 고갈로 이어집니다.
```
슬로우 쿼리 → 커넥션 오래 점유 → 가용 커넥션 부족 → 커넥션 풀 고갈 → 외부 대기/타임아웃
```

**Prometheus 지표**
```promql
# 슬로우 쿼리 발생 추이 (증가율로 봐야 의미 있음)
rate(mysql_global_status_slow_queries[5m])
```

**알람 기준**

|조건|심각도|
|---|---|
|슬로우 쿼리 증가율이 지속적으로 상승|Warning|

**대응 방법**: 커넥션 수를 늘리는 것은 임시방편입니다. 오히려 CPU 부하가 폭발해서 더 큰 장애로 이어집니다. 근본 원인인 인덱스 최적화, 쿼리 튜닝, 트랜잭션 범위 축소가 정답입니다.

---

### 2. 커넥션 수

핵심은 **절대값이 아니라 `max_connections` 대비 현재 비율**입니다.

**세 가지 지표를 같이 봐야 합니다**

|지표|의미|
|---|---|
|`max_connections`|DB가 허용하는 최대 커넥션 수|
|`Threads_connected`|현재 DB에 연결된 전체 커넥션 수|
|`Threads_running`|실제로 쿼리를 실행 중인 스레드 수|

**상태별 해석**

```
# 정상
max_connections = 151, connected = 80, running = 4
→ 80개 중 4개만 실제 실행 중, 나머지는 Sleep. 정상 상태.

# 위험 신호 1: Threads_running 급증
max_connections = 151, connected = 80, running = 70
→ 대부분이 쿼리 실행 중. 슬로우 쿼리 또는 락 경합으로
  커넥션이 Sleep으로 못 돌아가고 있음. CPU/IO 한계 신호.

# 위험 신호 2: max_connections 포화
max_connections = 151, connected = 148, running = 10
→ 한계치 근접. 새로운 커넥션 요청이 거절되기 시작.
  애플리케이션에서 "Too many connections" 에러 발생.

# 최악의 상태
max_connections = 151, connected = 151, running = 140
→ 슬로우 쿼리 → running 쌓임 → connected 포화
  → 신규 커넥션 거절 → 앱 전체 장애
```

**Prometheus 지표**

```promql
# 커넥션 포화율 (80% 넘으면 알람)
mysql_global_status_threads_connected 
  / mysql_global_variables_max_connections * 100

# running 스레드 (갑자기 치솟으면 슬로우 쿼리/락 의심)
mysql_global_status_threads_running

# max_connections 초과로 거절된 커넥션 수 (0보다 크면 이미 장애)
mysql_global_status_connection_errors_max_connections
```

**알람 기준**

|조건|심각도|의미|
|---|---|---|
|connected / max_connections > 80%|Warning|여유 커넥션 부족 임박|
|connected / max_connections > 90%|Critical|즉시 대응 필요|
|Threads_running 급증 지속|Warning|슬로우 쿼리 또는 락 경합 의심|
|connection_errors_max_connections > 0|Critical|이미 커넥션 거절 발생 중|

---

### 3. CPU / 스레드 상태

CPU 부하는 **Threads_running과 직결**됩니다. running 상태 스레드가 많을수록 CPU 컨텍스트 스위칭이 늘어나고, 이 오버헤드 자체가 전체 성능을 떨어뜨립니다.

CPU 지표는 mysqld_exporter가 아닌 **node_exporter**에서 수집합니다.
```promql
# CPU 사용률 (node_exporter)
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# running 스레드로 MySQL 내부 부하 확인
mysql_global_status_threads_running
```

**주의**: CPU가 높다고 커넥션을 늘리면 컨텍스트 스위칭이 더 심해져서 오히려 느려집니다. HikariCP 공식 문서에서도 이를 근거로 풀 사이즈를 적게 잡도록 권장합니다 (`CPU 코어 수 * 2 + 디스크 수`).

---

### 4. InnoDB 상태

InnoDB 지표는 **장애의 근본 원인을 찾는 데** 사용합니다.
#### 버퍼풀 히트율

디스크 대신 메모리에서 데이터를 읽는 비율입니다. 히트율이 낮으면 디스크 I/O가 급증하고 슬로우 쿼리로 이어집니다.
```promql
# 버퍼풀 히트율 (99% 미만이면 점검 필요)
(
  mysql_global_status_innodb_buffer_pool_read_requests -
  mysql_global_status_innodb_buffer_pool_reads
) / mysql_global_status_innodb_buffer_pool_read_requests * 100
```

#### Dirty Page 비율

write 부하가 높을 때 메모리에만 수정되고 디스크에 아직 안 쓴 페이지 비율입니다. 이 비율이 높아지면 InnoDB가 강제 flush를 시작하고 I/O가 폭발합니다.
```promql
# Dirty page 비율 (25% 넘으면 점검)
mysql_global_status_innodb_buffer_pool_pages_dirty 
  / mysql_global_status_innodb_buffer_pool_pages_total * 100
```

---

### 5. 락 상태

락 경합이 심해지면 커넥션이 running 상태로 쌓이고 커넥션 고갈로 이어집니다.
```promql
# 현재 락 대기 중인 트랜잭션 수
mysql_global_status_innodb_row_lock_current_waits

# 락 대기 평균 시간 (ms). 이게 치솟으면 락 경합 심각
mysql_global_status_innodb_row_lock_time_avg

# deadlock 발생 추이
rate(mysql_global_status_innodb_deadlocks[5m])
```

**알람 기준**

|조건|심각도|
|---|---|
|row_lock_current_waits > 10 지속|Warning|
|deadlock 발생률 > 0|Critical|

**락 상태 직접 확인 (장애 진단 시)**

```sql
-- 현재 블로킹 체인 확인
SELECT
    r.trx_id         AS 대기_트랜잭션,
    r.trx_query      AS 대기_쿼리,
    b.trx_id         AS 블로킹_트랜잭션,
    b.trx_query      AS 블로킹_쿼리,
    TIMESTAMPDIFF(SECOND, b.trx_started, NOW()) AS 블로킹_지속_초
FROM information_schema.innodb_lock_waits w
JOIN information_schema.innodb_trx r ON r.trx_id = w.requesting_trx_id
JOIN information_schema.innodb_trx b ON b.trx_id = w.blocking_trx_id;
```

---

### 전체 알람 규칙 요약
```yaml
groups:
  - name: mysql_alerts
    rules:
      # 커넥션 포화
      - alert: MySQLConnectionHigh
        expr: mysql_global_status_threads_connected 
              / mysql_global_variables_max_connections * 100 > 80
        for: 1m
        severity: warning

      - alert: MySQLConnectionCritical
        expr: mysql_global_status_threads_connected 
              / mysql_global_variables_max_connections * 100 > 90
        for: 30s
        severity: critical

      # 커넥션 거절 발생 (이미 장애)
      - alert: MySQLConnectionRefused
        expr: mysql_global_status_connection_errors_max_connections > 0
        for: 30s
        severity: critical

      # 슬로우 쿼리 급증
      - alert: MySQLSlowQueryHigh
        expr: rate(mysql_global_status_slow_queries[5m]) > 10
        for: 2m
        severity: warning

      # 락 대기
      - alert: MySQLLockWaitHigh
        expr: mysql_global_status_innodb_row_lock_current_waits > 10
        for: 1m
        severity: warning

      - alert: MySQLDeadlock
        expr: rate(mysql_global_status_innodb_deadlocks[5m]) > 0
        for: 30s
        severity: critical

      # 버퍼풀 히트율 저하
      - alert: MySQLBufferPoolHitLow
        expr: (
                mysql_global_status_innodb_buffer_pool_read_requests -
                mysql_global_status_innodb_buffer_pool_reads
              ) / mysql_global_status_innodb_buffer_pool_read_requests * 100 < 99
        for: 5m
        severity: warning
```

---

### 상황별 대응 흐름

```
평소 (예방)
└─→ Prometheus 알람으로 추이 모니터링

장애 의심 (진단)
└─→ Threads_running 급증 확인
└─→ SHOW PROCESSLIST 로 막힌 세션 확인
└─→ innodb_lock_waits 쿼리로 블로킹 체인 추적

근본 원인 분석
└─→ 슬로우 쿼리 → 인덱스/쿼리 튜닝
└─→ 락 경합 → 트랜잭션 범위 축소, 접근 순서 통일
└─→ 히트율 저하 → innodb_buffer_pool_size 증설
```



