Jenkins는 CI/CD 도구이지만, 멀티팀 환경에서 권한을 쪼개기 위한 메커니즘을 다양한
플러그인을 통해 갖추고 있습니다. 클라우드팀이 Jenkins 인스턴스를 운영하고, 어플리케이션팀이 그 안에서
자기 잡을 직접 만들고 관리하는 가드레일 모델 구조를 그대로 구현할 수 있습니다.

## 핵심 격리 단위: Folder

Folders Plugin이 제공하는 Folder는 Jenkins의 격리 단위입니다. 계층적으로 중첩할 수
있어서, 조직 구조에 맞게 권한과 자원을 분리할 수 있습니다.

| 누가 | 무엇을 |
|---|---|
| 클라우드팀 | Top-level Folder를 만들어서 어플리케이션팀에 떼어줌 |
| 어플리케이션팀 | 자기 Folder 안에서 Job, Pipeline, Multibranch Pipeline 자유롭게 생성하고 운영 |

Folder는 단순한 디렉터리가 아니라 다음을 격리합니다:

- Credentials (Credentials Plugin과 결합)
- Job 권한
- 환경변수
- View

## RBAC: Role-based Authorization Strategy

Jenkins 기본 권한 모델은 단순하지만, **Role-based Authorization Strategy 플러그인**으로
K8s RBAC와 유사한 모델을 구성할 수 있습니다.

| 역할 종류 | 범위 | 용도 |
|---|---|---|
| **Global Roles** | Jenkins 전체 | admin, anonymous 등 글로벌 권한 |
| **Item Roles** | Folder/Job 패턴 | 특정 Folder 또는 Job 패턴에 대한 권한 |
| **Agent Roles** | Agent | 특정 Agent 사용 권한 |

가드레일 모델로 매핑:

- **클라우드팀**: Global Role 관리, Folder별 Item Role 정의, Agent 풀 관리
- **어플리케이션팀**: 자기 Folder를 대상으로 한 Item Role을 받아서, 그 안에서 자유롭게 작업

## Credentials 격리

Credentials Plugin과 Folder의 결합으로, 어플리케이션팀의 시크릿(Git 토큰, registry 자격증명
등)을 다른 팀으로부터 격리할 수 있습니다.

- **Global Credentials**: 클라우드팀이 관리하는 인스턴스 단위 시크릿
- **Folder-scoped Credentials**: 해당 Folder와 자식에서만 접근 가능

이게 있어서 어플리케이션팀은 자기 Folder에 자기 시크릿을 직접 등록하고 관리할 수 있고,
다른 팀의 시크릿에는 접근할 수 없습니다.

## Agent / Node 가드레일

- **Agent Label**: 특정 라벨이 붙은 Agent에만 잡이 실행되도록 제한
- **Authorize Project Plugin**: 잡이 특정 사용자 권한으로 실행되도록 강제
- **Job Restrictions**: 어떤 잡이 어떤 Agent에서 실행될 수 있는지 제한

이건 보안 가드레일입니다. 어플리케이션팀의 잡이 다른 팀의 Agent에 침입하거나 공유
자원을 오염시키지 못하게 합니다.

## 정리: 가드레일 모델 매핑

| 가드레일 모델 요소 | Jenkins에서 |
|---|---|
| 클라우드팀이 깔아주는 것 | Jenkins 인스턴스, Master 설정, Plugin 관리, Top-level Folder 구조, Agent 풀, Global Credentials, Security Realm/SSO |
| 어플리케이션팀이 받아서 운영 | 자기 Folder 안의 Job, Pipeline 직접 작성, Folder-scoped Credentials, Multibranch 설정 |
| 책임 경계 | Master, Agent 인프라 = 클라우드팀 / Folder 안 잡 = 어플리케이션팀 |

Jenkins는 처음부터 **"공통 Jenkins 인스턴스(공통 플랫폼) + 팀별 Folder(개별 잡)"** 구조를
가정하고 설계됐습니다.

---

관련 문서: [[클라우드팀과 어플리케이션 팀에 역할]], [[K8s 권한 체계]], [[ArgoCD 권한 체계]]
