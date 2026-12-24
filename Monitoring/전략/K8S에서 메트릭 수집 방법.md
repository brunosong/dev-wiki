K8S에서 메트릭을 수집하는 방식을 정리합니다. 


### K8S가 아닌 환경
#### prometheus.yaml
```yaml
scrape_configs: 
	- job_name: 'customer-service'
	  static_configs:
		  - targets : ['localhost:8080']
		    labels: 
			    env: prod 
			    app: shop-notification 
	  metrics_path: /actuator/prometheus # 기본값은 /metrics 
	  scrape_interval: 15s
```
localhost:8080 서버에 /actuator/prometheus path에 15초에 한번 데이터를 읽도록 설정을 합니다.

### K8S 환경
k8s 환경에서는 위와 같은 설정이 불가능 합니다. Pod에 실제 IP를 알아야 하지만 Pod는 매번 IP가 변경이 되기 때문이죠. 그래서 다양한 방식들이 존재합니다.

참고 :  [[Prometheus SD Configs]] 
#### 방법 1. namespace 필터링 (relable_configs)
Annotaion 조건 없이 네임스페이스만으로 타겟 필터링
``` yml
scrape_configs:
  - job_name: 'customer-pods'
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
            - brunosong-system-prod       # 이 네임스페이스 파드만 수집
            - brunosong-system-staging
    relabel_configs:
      # 포트가 없는 파드 제외
      - source_labels: [__meta_kubernetes_pod_container_port_number]
        action: keep
        regex: \d+
      # 메트릭 경로 고정
      - target_label: __metrics_path__
        replacement: /actuator/prometheus
      # 유용한 레이블 추가
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
```


#### 방법 2. 특정 포트 번호로만 수집
포트 번호 기준으로 SpringBoot 앱만 골라내기:
```
scrape_configs:
  - job_name: 'customer-spring-apps'
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
            - brunosong-system-prod
    relabel_configs:
      # 8080 포트 가진 파드만 수집
      - source_labels: [__meta_kubernetes_pod_container_port_number]
        action: keep
        regex: "8080"
      - target_label: __metrics_path__
        replacement: /actuator/prometheus
```


#### 방법 3. 특정 Lable Selector로 수집
파드의 라벨 기준으로 필터링 (Annotation과 다름)
```
scrape_configs:
  - job_name: 'customer-backend'
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
            - brunosong-system-prod
        selectors:                          # K8s label selector
          - role: pod
            label: "tier=backend"           # label이 tier=backend인 파드만
    relabel_configs:
      - target_label: __metrics_path__
        replacement: /actuator/prometheus
      - source_labels: [__meta_kubernetes_pod_container_port_number]
        action: keep
        regex: "8080"
```
파드에 라벨만 있으면 됩니다:
```
# deployment.yaml
metadata:
  labels:
    app: shop-notification
    tier: backend        # ← 이것만 있으면 됨, annotation 불필요
```


#### 방법 4. ServiceMonitor (Operator) + 네임스페이스 지정
```
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: shop-all-services
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames:
      - shop-prod          # 특정 네임스페이스 지정
  selector:
    matchLabels:
      tier: backend         # 이 라벨 가진 Service 전체 수집
  endpoints:
    - port: http
      path: /actuator/prometheus
      interval: 15s
```

#### 방법 5. Annotation
파드/서비스에 어노테이션을 달면 Prometheus가 자동으로 스크랩합니다.
```
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-notification
spec:
  template:
    metadata:
      annotations:
        prometheus.io/scrape: "true"      # 수집 여부
        prometheus.io/port: "8080"        # 메트릭 포트
        prometheus.io/path: "/actuator/prometheus"  # Spring Actuator 경로
```
그리고 Prometheus `prometheus.yml`에 K8s SD 설정:
```
scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      # annotation이 true인 파드만 수집
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: "true"
      # 포트 오버라이드
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        target_label: __address__
        regex: (.+)
        replacement: ${__meta_kubernetes_pod_ip}:${1}
      # 경로 오버라이드
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
```


#### 방법 비교

|방법|Annotation 필요|재시작 필요|유연성|
|---|---|---|---|
|namespace 필터|X|prometheus reload|중간|
|포트 번호 필터|X|prometheus reload|낮음|
|label selector|X|prometheus reload|**높음**|
|ServiceMonitor|X|X (CRD만 수정)|**최고**|


#### 실무 추천 조합
``
```
# 네임스페이스 + 라벨 + 포트 조합 → 가장 정교한 필터링
scrape_configs:
  - job_name: 'shop-prod'
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names: [shop-prod]
        selectors:
          - role: pod
            label: "tier=backend"
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_container_port_number]
        action: keep
        regex: "8080"
      - target_label: __metrics_path__
        replacement: /actuator/prometheus
      # pod가 Running 상태가 아니면 제외
      - source_labels: [__meta_kubernetes_pod_phase]
        action: keep
        regex: Running
```
`__meta_kubernetes_pod_phase: Running` 조건을 걸어두면 **Pending/Terminating 파드**가 수집 대상에서 자동 제외돼서 노이즈가 줄어듭니다.