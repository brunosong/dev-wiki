Vault는 시크릿 관리 도구입니다. 멀티팀 환경에서 시크릿을 안전하게 분리하기 위한
메커니즘을 처음부터 갖고 있어, 가드레일 모델(클라우드팀이 Vault 클러스터를 운영하고
어플리케이션팀이 자기 시크릿을 직접 관리하는 구조)을 그대로 구현할 수 있습니다.

## 핵심 격리 단위: Path (그리고 Namespace)

Vault에서는 시크릿이 **path**로 조직됩니다. 모든 권한은 path 패턴에 대해 정의됩니다.

| 항목 | 설명 |
|---|---|
| **Path** | 시크릿이 저장되는 경로 (예: `secret/team-a/db-password`) |
| **Mount** | Secrets Engine이 마운트된 경로 (예: `kv/`, `database/`) |
| **Namespace** (Enterprise) | 완전 격리된 멀티테넌트 환경 |

가드레일 모델로 매핑:

- **클라우드팀**: Vault 클러스터, 시크릿 엔진 마운트, Namespace 또는 path 계층 구조 설계
- **어플리케이션팀**: 자기 path(예: `secret/team-a/*`) 안에서 자유롭게 시크릿 생성, 갱신, 읽기

## Policy: 권한 정의

Vault의 권한은 **HCL 기반 Policy**로 정의됩니다.

```hcl
path "secret/team-a/*" {
  capabilities = ["read", "create", "update", "delete", "list"]
}

path "secret/team-b/*" {
  capabilities = ["deny"]
}
```

Capabilities:

- `create`, `read`, `update`, `delete`, `list`
- `sudo` (root 권한)
- `deny` (명시적 거부, 다른 정책보다 우선)

가드레일 모델로 매핑:

- **클라우드팀**: root policy, admin policy, 팀별 baseline policy 정의
- **어플리케이션팀**: 자기 path에 대한 policy를 받아서, 그 안에서 자기가 시크릿 관리

## Auth Method: 누가 Vault에 접근하는가

Vault는 다양한 인증 방법을 지원합니다.

| Auth Method | 용도 |
|---|---|
| **Kubernetes** | Pod의 ServiceAccount로 인증 |
| **AppRole** | 어플리케이션이 RoleID/SecretID로 인증 |
| **OIDC / OAuth** | 사람 사용자 SSO |
| **AWS / Azure / GCP** | 클라우드 instance metadata로 인증 |

가드레일 모델로 매핑:

- **클라우드팀**: Auth Method 활성화와 설정, 인증 메커니즘 관리
- **어플리케이션팀**: 자기 어플리케이션을 위한 Role을 만들거나 받음 (예: Kubernetes Auth의 ServiceAccount 매핑)

## Entity & Group: 신원 관리

Vault는 Entity(개별 신원)와 Group(그룹)을 관리합니다. Group에 Policy를 붙여서 조직 단위
권한 관리를 할 수 있습니다.

가드레일 모델로 매핑:

- **클라우드팀**: 회사 그룹(예: "team-a") → Vault Group 매핑 자동화
- **어플리케이션팀**: 자기 Group에 새 멤버를 회사 시스템에서 추가하면 Vault 권한 자동 부여

## 정리: 가드레일 모델 매핑

| 가드레일 모델 요소 | Vault에서 |
|---|---|
| 클라우드팀이 깔아주는 것 | Vault 클러스터, Auth Method 설정, Secrets Engine 마운트, 팀별 baseline Policy, audit device, KMS/Unseal 관리 |
| 어플리케이션팀이 받아서 운영 | 자기 path 안의 시크릿, 자기 어플리케이션을 위한 Role 설정, 시크릿 회전 |
| 책임 경계 | Vault 자체와 인프라 = 클라우드팀 / 자기 path 안 시크릿 = 어플리케이션팀 |

Vault는 처음부터 **"공통 Vault 클러스터(공통 플랫폼) + 팀별 path/policy(개별 운영)"** 구조를
가정하고 만들어졌습니다.

---

관련 문서: [[클라우드팀과 어플리케이션 팀에 역할]], [[K8s 권한 체계]], [[ArgoCD 권한 체계]]
