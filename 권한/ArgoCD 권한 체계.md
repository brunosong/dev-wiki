ArgoCD는 GitOps 도구이면서 동시에, 멀티팀 환경에서 권한을 쪼개기 위한 메커니즘을
처음부터 갖고 있습니다. K8s RBAC와 마찬가지로, 가드레일 모델(클라우드팀이 플랫폼을
깔고, 어플리케이션팀이 그 안에서 자기 어플리케이션을 직접 관리)을 그대로 구현할 수
있도록 설계되어 있습니다.

## 핵심 격리 단위: AppProject

AppProject는 어플리케이션팀의 작업 범위를 정의합니다. K8s의 Namespace에 해당하는
ArgoCD의 격리 단위입니다.

AppProject 안에서 정의할 수 있는 것:

| 항목 | 설명 |
|---|---|
| **sourceRepos** | 어떤 Git 저장소에서 가져올 수 있는지 |
| **destinations** | 어떤 클러스터와 네임스페이스로 배포할 수 있는지 |
| **clusterResourceWhitelist** | 어떤 클러스터 단위 리소스를 만들 수 있는지 |
| **namespaceResourceWhitelist** | 어떤 네임스페이스 리소스를 만들 수 있는지 |
| **roles** | 이 프로젝트 안에서의 RBAC 역할 |

가드레일 모델로 매핑:

- **클라우드팀**: AppProject를 만들어서 어플리케이션팀에 떼어줌. 어떤 repo에서 어떤
  namespace로 어떤 리소스를 배포할 수 있는지 경계 설정
- **어플리케이션팀**: 자기 AppProject 안에서 자기 Application(배포 단위)을 자유롭게
  만들고 관리

## RBAC: Casbin 기반 정책

ArgoCD의 RBAC는 Casbin 정책으로 정의됩니다. 두 가지 형태로 적용됩니다.

| 범위 | 위치 | 용도 |
|---|---|---|
| **Global RBAC** | `argocd-rbac-cm` ConfigMap | 인스턴스 전체 권한 |
| **Project Roles** | AppProject 내부 `roles` 항목 | 프로젝트 단위 권한 |

정책 형식:

```
p, <subject>, <resource>, <action>, <object>, <effect>
```

- **subject**: 사용자나 그룹
- **resource**: applications, projects, clusters, repositories 등
- **action**: get, create, update, delete, sync, override 등
- **object**: 어떤 객체에 적용되는지 (와일드카드 가능)

가드레일 모델로 매핑:

- **클라우드팀 권한**: cluster, repository, project 자체 관리, Global RBAC 관리
- **어플리케이션팀 권한**: 자기 Project 안에서 application sync, create, delete, rollback

## SSO와 그룹 매핑

ArgoCD는 OIDC, SAML, Dex 등으로 SSO를 연결합니다. 회사의 그룹 시스템(Okta, AD 등)에서
"어플리케이션-A-팀" 그룹이 자동으로 ArgoCD의 해당 Project role로 매핑됩니다.

이게 있어서 어플리케이션팀이 새 멤버에게 ArgoCD 권한을 따로 줄 필요가 없습니다.
회사 그룹에 추가하는 것으로 끝납니다. 권한 관리를 어플리케이션팀이 자기 그룹 안에서
스스로 할 수 있게 되는 것입니다.

## Sync Windows: 운영 시간 가드레일

특정 시간대에만 sync를 허용하거나 차단할 수 있습니다. 예를 들어:

- 평일 업무 시간에는 sync 허용
- 주말, 야간 freeze 기간에는 manual sync 차단

이것도 클라우드팀이 깔아두는 가드레일입니다. 어플리케이션팀은 그 안에서 자유롭게
배포합니다.

## 정리: 가드레일 모델 매핑

| 가드레일 모델 요소 | ArgoCD에서 |
|---|---|
| 클라우드팀이 깔아주는 것 | ArgoCD 인스턴스, AppProject, Global RBAC, Cluster, Repository 등록, SSO 연동, Sync Window |
| 어플리케이션팀이 받아서 운영 | 자기 AppProject 안의 Application 직접 생성, sync, rollback, 자기 매니페스트 관리 |
| 책임 경계 | ArgoCD 자체와 플랫폼 = 클라우드팀 / Project 안 Application = 어플리케이션팀 |

ArgoCD에서 "공통 파이프라인이라서 어플리케이션팀이 손 못 댐"이 잘못된 이유는
명확합니다. ArgoCD는 처음부터 **"공통 ArgoCD 인스턴스(공통 플랫폼) + 팀별
AppProject(개별 잡)"** 구조를 가정하고 설계됐습니다. "공통" 한 단어를 두 의미로
섞고 있는 것입니다.

---

관련 문서: [[클라우드팀과 어플리케이션 팀에 역할]], [[K8s 권한 체계]]
