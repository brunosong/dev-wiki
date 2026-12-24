쿠버네티스 권한 체계는 가드레일 모델을 그대로 구현할 수 있도록 설계되어 있습니다.
"클러스터, 인프라는 클라우드팀, 그 위의 어플리케이션은 어플리케이션팀"이라는 분리를
실제로 가능하게 하는 메커니즘이 이미 K8s 안에 들어 있습니다.

## 핵심 격리 단위: Namespace

네임스페이스는 K8s에서 가장 기본적인 격리 단위입니다. 하나의 네임스페이스 안에서
일어나는 일은 다른 네임스페이스에 영향을 주지 않습니다.

| 누가 | 무엇을 |
|---|---|
| 클라우드팀 | 네임스페이스를 만들어서 어플리케이션팀에 떼어줌 |
| 어플리케이션팀 | 자기 네임스페이스 안에서 Pod, Service, ConfigMap 등 자유롭게 생성, 운영 |

## RBAC: 누가 무엇을 할 수 있는가

K8s RBAC는 네 가지 객체로 구성됩니다.

| 객체 | 범위 | 용도 |
|---|---|---|
| **Role** | Namespace | 네임스페이스 안 리소스에 대한 권한 정의 |
| **ClusterRole** | Cluster | 클러스터 전체 리소스 권한 정의 |
| **RoleBinding** | Namespace | Role을 사용자/ServiceAccount에 바인딩 |
| **ClusterRoleBinding** | Cluster | ClusterRole을 사용자/ServiceAccount에 바인딩 |

가드레일 모델로 매핑하면:

- **클라우드팀**: ClusterRole, ClusterRoleBinding으로 클러스터 단위 권한 관리
- **어플리케이션팀**: 자기 네임스페이스에 묶인 Role을 받아서, 그 안에서 자기가 RoleBinding 관리

즉 어플리케이션팀은 "자기 네임스페이스 안에서는 admin"이지만, 다른 네임스페이스나
클러스터 단위 리소스는 손댈 수 없습니다.

## ServiceAccount: 어플리케이션의 신원

Pod가 K8s API를 호출할 때 사용하는 신원입니다. 어플리케이션팀이 자기 네임스페이스의
ServiceAccount를 만들고, 그 SA에 필요한 Role을 바인딩해서 사용합니다.

## 자원 가드레일: ResourceQuota, LimitRange

어플리케이션팀이 네임스페이스 안에서 자유롭게 움직이되, 다른 네임스페이스에 영향을
주지 못하도록 클라우드팀이 깔아두는 가드레일입니다.

| 객체 | 역할 |
|---|---|
| **ResourceQuota** | 네임스페이스 단위 자원 총량 제한 (CPU, 메모리, PVC 수 등) |
| **LimitRange** | 개별 Pod, Container의 자원 상하한 강제 |

이게 있어서 어플리케이션팀이 실수로 메모리를 100GB 잡아도 클러스터 전체가
영향받지 않습니다. 가드레일이 작동하는 것입니다.

## 네트워크 가드레일: NetworkPolicy

네임스페이스 간 트래픽을 제어합니다. 기본적으로는 모든 통신이 열려 있지만,
NetworkPolicy로 "이 네임스페이스에서는 저 네임스페이스로만 호출 가능" 같은 규칙을
강제할 수 있습니다.

| 누가      | 무엇을                                              |
| ------- | ------------------------------------------------ |
| 클라우드팀   | 네임스페이스 간 통신 정책의 큰 그림 (예: 기본 deny 후 필요한 것만 allow) |
| 어플리케이션팀 | 자기 네임스페이스 안 Pod 간 통신 규칙                          |

## 보안 가드레일: Pod Security Standards / Admission Controllers

- **Pod Security Standards**: privileged / baseline / restricted 세 단계로 Pod 보안 수준 강제
- **Admission Controllers** (OPA/Gatekeeper, Kyverno 등): 정책 위반 리소스가 클러스터에
  들어오지 못하도록 차단

이것이 가드레일 중에서도 가장 핵심적인 부분입니다. 어플리케이션팀이 자기 네임스페이스에서
자유롭게 움직여도, 클러스터에 위협이 될 수 있는 행위(privileged container, hostPath mount 등)는
원천적으로 차단됩니다.

## 정리: 가드레일 모델 매핑

| 가드레일 모델 요소      | K8s에서                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------- |
| 클라우드팀이 깔아주는 것   | Namespace, ClusterRole, ResourceQuota, LimitRange, NetworkPolicy 큰 그림, PodSecurityStandards, Admission Policy |
| 어플리케이션팀이 받아서 운영 | Namespace 안의 모든 워크로드, ServiceAccount, 자기 Role/RoleBinding, 자기 NetworkPolicy 세부                                |
| 책임 경계           | 클러스터, 노드 = 클라우드팀 / 네임스페이스 안 = 어플리케이션팀                                                                          |

K8s는 처음부터 이 분리를 가정하고 설계됐습니다. "어플리케이션팀이 네임스페이스만 떼어
받고 그 안에서 자율적으로 움직인다"는 그림은 K8s를 **정확하게 쓰는** 방식이지,
새로운 발명이 아닙니다.

---

관련 문서: [[클라우드팀과 어플리케이션 팀에 역할]], [[ArgoCD 권한 체계]]
