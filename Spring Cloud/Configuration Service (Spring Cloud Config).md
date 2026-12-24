---
하위:
  - "[[Project Setting]]"
---

# Configuration Service (Spring Cloud Config)

분산 시스템에서 서버와 클라이언트의 구성 정보를 외부 시스템에 따로 두고 관리하는 방법이라고 보면 됩니다.

- 중앙화된 저장소 한곳에서 구성 요소를 관리할 수 있습니다
- 각 서비스를 다시 빌드하지 않고 바로 적용할 수 있습니다
    - 원래대로라면 설정을 고칠 때마다 재기동해야 합니다
- 배포 파이프라인을 따라 DEV, UAT, PROD 환경에 맞는 구성 정보를 씁니다
    - 환경마다 다른 값을 가질 수 있다는 뜻입니다
    - 필요한 곳에 맞는 값이 들어가도록 구성해야 합니다

![[Configuration Service (Spring Cloud Config).png]]

환경설정 정보는 GIT으로 관리하는 게 일반적입니다. 로컬 파일만으로도 쓸 수 있습니다.

암호화된 데이터를 사용할 수 있습니다. (Secure Vault)

암호화된 데이터스토리지를 사용할 수 있습니다.

스프링부트의 yml, properties 를 외부에서 관리하겠다는 것이 Spring Cloud Config 입니다.

> [!note]
> application.yml 우선순위

뒤로 갈수록 우선순위가 높습니다.

1. `application.yml`
2. `{application-name}.yml`
3. `{application-name}-{profile}.yml`

예) `user-service.yml` < `user-service-dev.yml`

> [!info]
> 결론

Spring cloud Config 를 사용함으로써 자유롭고 동적인 애플리케이션을 구성할 수 있습니다.

---

## 하위 페이지

[[Changed configuration Values]]

[[Multiple environments]]

[[프로퍼티 암호화]]
