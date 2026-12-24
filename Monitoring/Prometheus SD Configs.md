# Prometheus SD Configs란?

> Prometheus가 메트릭을 수집할 대상(타켓)을 어떻게 찾을지 정의하는 설정

문제 상황부터 이해하기
Prometheus는 기본적으로 Pull방식입니다. 수집 대상이 메트릭을 올려주는 게 아니라, Prometheus가 직접 찾아가서 긁어 옵니다.
```
[Prometheus] ──── HTTP GET /metrics ────▶ [앱 서버]
```
그러면 Prometheus 입장에서 "어디로 찾아가야 하지?" 라는 문제가 생깁니다.

가장 단순한 방법 -> 직접 명시
```
scrape_configs:
  - job_name: 'my-app'
    static_configs:
      - targets:
          - '192.168.1.100:8080'  # 주소를 직접 씀
```
이렇게 하면 됩니다. 근데 문제가 있습니다.
```
서버가 10대면?       → 10개 직접 입력
서버가 100대면?      → 100개 직접 입력
파드가 자꾸 생기면?   → 새 IP 생길 때마다 수동으로 추가
스케일 아웃 되면?    → Prometheus 재시작해야 반영
```


#### 해결책 -> SD Configs (Service Discovery)
"타겟을 직접 쓰지 말고, 타겟을 자동으로 찾는 방법을 정의하자"
```
scrape_configs:
  - job_name: 'my-app'
    kubernetes_sd_configs:   # ← 이게 SD Config
      - role: pod            # K8s에 물어봐서 파드 목록을 자동으로 가져옴
```
```
[Prometheus]
    │
    ├─1. K8s API에 "파드 목록 줘" 요청
    │         │
    │         └─▶ [K8s API Server] → 파드 IP 목록 반환
    │
    └─2. 반환된 IP들로 자동으로 스크래핑
```


#### 핵심 개념 정리
```
SD Configs = Service Discovery Configs
           = "타겟을 어디서, 어떻게 자동으로 발견할지" 설정
```

|         | static config     | SD Config |
| ------- | ----------------- | --------- |
| 타겟관리    | 수동으로 직접 입력        | 자동으로 탐지   |
| 서버 추가 시 | Prometheus 재시작 필요 | 자동반영      |
| 동적 환경   | 불편                | 적합        |
| 설정 복잡도  | 단순                | 중간        |

#### SD Config가 하는 일 흐름
```
1. 탐지
   └─ 설정한 소스(K8s, Docker, Consul 등)에서
      타겟 목록을 주기적으로 가져옴

2. 메타데이터 부여
   └─ 타겟마다 메타 레이블 자동 생성
      예) __meta_kubernetes_pod_name: notification-xxx

3. relabel_configs로 가공
   └─ 메타 레이블을 보고 필터링/변환
      예) 특정 네임스페이스만 남기기

4. 최종 타겟 확정
   └─ 살아남은 타겟들로 실제 스크래핑 시작
```

#### 쉬운 비유
```
Static Config  = 내비게이션에 목적지 주소 직접 입력
SD Config      = "근처 카페 검색" → 자동으로 목록 가져옴
                 + 새 카페 생기면 자동으로 목록에 추가됨
```



## Prometheus SD Configs 전체 종류
>`kubernetes_sd_configs` 외에도 Prometheus는 다양한 환경의 자동 탐지를 지원합니다.
---

#### 클라우드 / 인프라

| SD Config                 | 설명                       |
| ------------------------- | ------------------------ |
| `ec2_sd_configs`          | AWS EC2 인스턴스 자동 탐지       |
| `lightsail_sd_configs`    | AWS Lightsail 인스턴스       |
| `azure_sd_configs`        | Azure VM 자동 탐지           |
| `gce_sd_configs`          | GCP Compute Engine VM    |
| `hetzner_sd_configs`      | Hetzner Cloud / Robot 서버 |
| `digitalocean_sd_configs` | DigitalOcean Droplet     |
| `linode_sd_configs`       | Linode 인스턴스              |
| `vultr_sd_configs`        | Vultr 인스턴스               |
| `ionos_sd_configs`        | IONOS Cloud              |
| `ovhcloud_sd_configs`     | OVHcloud VPS/서버          |


### 컨테이너 / 오케스트레이션

|SD Config|설명|
|---|---|
|`kubernetes_sd_configs`|K8s 파드/서비스/노드 등 탐지|
|`docker_sd_configs`|로컬 Docker 컨테이너 탐지|
|`dockerswarm_sd_configs`|Docker Swarm 서비스/태스크/노드|
|`nomad_sd_configs`|HashiCorp Nomad 서비스|

#### 서비스 디스커버리 시스템

|SD Config|설명|
|---|---|
|`consul_sd_configs`|Consul 서비스 레지스트리|
|`eureka_sd_configs`|Netflix Eureka (Spring Cloud)|
|`zookeeper_sd_configs`|ZooKeeper (Nerve / Serverset)|
|`nacos_sd_configs`|Alibaba Nacos|
|`marathon_sd_configs`|Apache Mesos Marathon|


#### 네트워크 / DNS

|SD Config|설명|
|---|---|
|`dns_sd_configs`|DNS SRV/A/AAAA 레코드로 탐지|
|`nerve_sd_configs`|ZooKeeper Nerve|


#### 파일 / 정적

|SD Config|설명|
|---|---|
|`static_configs`|직접 IP/호스트 명시|
|`file_sd_configs`|JSON/YAML 파일 기반 동적 탐지|

#### HTTP / 커스텀

|SD Config|설명|
|---|---|
|`http_sd_configs`|HTTP 엔드포인트가 타겟 목록 반환|


#### 온프레미스 / 기타

|SD Config|설명|
|---|---|
|`openstack_sd_configs`|OpenStack Nova 인스턴스|
|`scaleway_sd_configs`|Scaleway 인스턴스|
|`uyuni_sd_configs`|Uyuni/SUSE Manager|
|`puppetdb_sd_configs`|PuppetDB 노드|

### 실무에서 자주 쓰는 조합
```
개인 프로젝트 (NAS/Docker)
├── static_configs       ← IP 고정 서버
├── file_sd_configs      ← 타겟 동적 관리
└── docker_sd_configs    ← Docker 컨테이너

MSA / 클라우드
├── kubernetes_sd_configs  ← K8s 환경
├── consul_sd_configs      ← 서비스 메시
└── eureka_sd_configs      ← Spring Cloud

AWS 인프라
├── ec2_sd_configs        ← EC2 VM
└── kubernetes_sd_configs ← EKS
```