Istio는 서비스 메시입니다. 어플리케이션 간의 트래픽 제어와 보안을 담당하면서,
멀티팀 환경에서 메시 자체와 워크로드별 정책을 분리할 수 있도록 설계되어 있습니다.
가드레일 모델, 즉 클라우드팀이 메시를 운영하고 어플리케이션팀이 자기 워크로드의 정책을
직접 정의하는 구조를 그대로 구현할 수 있습니다.

## 핵심 격리 단위: Namespace + Workload

Istio는 K8s Namespace를 그대로 격리 단위로 사용합니다. 정책은 namespace-scoped 또는
mesh-scoped로 정의할 수 있습니다.

| 누가 | 무엇을 |
|---|---|
| 클라우드팀 | Mesh 설치, root CA 관리, mesh-scoped 정책 |
| 어플리케이션팀 | 자기 namespace의 정책과 라우팅 직접 관리 |

## 보안 정책: PeerAuthentication, AuthorizationPolicy

| 객체 | 범위 | 용도 |
|---|---|---|
| **PeerAuthentication** | Namespace 또는 Mesh | 서비스 간 mTLS 강제 |
| **AuthorizationPolicy** | Namespace 또는 Mesh | L7 접근 제어 (어떤 서비스가 어떤 서비스를 호출할 수 있는지) |
| **RequestAuthentication** | Namespace | JWT 토큰 검증 |

가드레일 모델로 매핑:

- **클라우드팀**: mesh-scoped PeerAuthentication으로 "메시 전체에서 STRICT mTLS 강제" 같은 큰 그림
- **어플리케이션팀**: 자기 namespace에서 "내 서비스는 frontend에서만 호출 허용" 같은 세부 AuthorizationPolicy

## 트래픽 정책: VirtualService, DestinationRule

| 객체 | 용도 |
|---|---|
| **VirtualService** | 트래픽 라우팅 규칙 (헤더 기반 라우팅, weight, retry, timeout) |
| **DestinationRule** | 트래픽 대상의 정책 (circuit breaker, connection pool, subset) |
| **Gateway** | 외부 트래픽 진입점 |

가드레일 모델로 매핑:

- **클라우드팀**: Gateway 운영, 외부 노출 정책의 큰 그림
- **어플리케이션팀**: 자기 서비스의 VirtualService(canary, A/B 등) 직접 정의

## Mesh 설정: MeshConfig

mesh 전체 동작은 MeshConfig로 정의됩니다. 이건 명백히 클라우드팀 영역입니다.

- TLS 모드
- 외부 인증 서버 연결
- ext-authz, ext-proc 같은 확장
- 디폴트 정책

## 정리: 가드레일 모델 매핑

| 가드레일 모델 요소 | Istio에서 |
|---|---|
| 클라우드팀이 깔아주는 것 | Mesh 설치, root CA, MeshConfig, mesh-scoped PeerAuthentication, Gateway, telemetry/observability stack |
| 어플리케이션팀이 받아서 운영 | 자기 namespace의 AuthorizationPolicy, VirtualService, DestinationRule, sidecar 설정 |
| 책임 경계 | mesh 인프라 = 클라우드팀 / 자기 namespace 안 트래픽, 인증 정책 = 어플리케이션팀 |

Istio는 처음부터 **"공통 메시(공통 플랫폼) + 팀별 policy(개별 운영)"** 구조를 가정합니다.

---

관련 문서: [[클라우드팀과 어플리케이션 팀에 역할]], [[K8s 권한 체계]], [[ArgoCD 권한 체계]]
