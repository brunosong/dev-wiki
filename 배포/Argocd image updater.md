---
tags:
  - ArgoCd
---

# Argocd image updater

k8s 배포를 구성하면 CI 과정에서 이미지를 푸시하게 됩니다. 이미지가 바뀔 때 Argocd가 이를 감지해서 자동으로 배포하도록 구성하려면 Argocd image updater 플러그인이 필요합니다.

동작 방식부터 정리했습니다.

공식문서 : https://argocd-image-updater.readthedocs.io/en/stable/

---

## 설정

argocd application에 이미지 업데이트 방식을 등록해야 합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: config-service
  namespace: argocd
spec:
  source:
    repoURL: https://github.com/yourorg/yourrepo
    path: k8s/config-service
    targetRevision: main
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

argocd에 application을 등록하는 방법입니다. 이 상태에서는 `https://github.com/yourorg/yourrepo`에 변경이 일어나면 Sync가 자동으로 발생해 배포가 이뤄집니다. application은 argocd의 리소스입니다.

참고로 `https://github.com/yourorg/yourrepo`에 대한 접근은 미리 설정해 둬야 합니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: config-service
  namespace: argocd
  annotations:
    argocd-image-updater.argoproj.io/image-list: config-service=docker.io/airtrack1234/config-service
    argocd-image-updater.argoproj.io/config-service.update-strategy: newest-build
    argocd-image-updater.argoproj.io/write-back-method: git
    argocd-image-updater.argoproj.io/git-branch: main
spec:
  ...
```

여기에 argocd-image-updater 어노테이션을 추가하면 기본 설정은 끝납니다.

---

## 트러블

위와 같이 등록을 마친 상태에서 이미지를 새로 PUSH해도 변경이 일어나지 않을 수 있습니다. 원인을 확인하려고 로그를 봤습니다.

```bash
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-image-updater -f
```

```
level=warning msg="skipping app 'argocd/config-service' of 
type 'Directory' because it's not of supported source type" 
application=config-service namespace=argocd
```

타입이 Directory인 것은 지원하지 않는다고 합니다.

원인을 찾다가 https://argocd-image-updater.readthedocs.io/en/stable/configuration/applications/ 의 최소 충족 조건에서 이런 내용을 봤습니다.

'Your `Application` resource is of type `Helm` or `Kustomize`'

이게 무슨 뜻일까요? 실제 GIT의 k8s/config-service 폴더에 들어가 보면 deploy, service 등 여러 manifest 파일이 있습니다.

argocd application은 이 폴더의 다양한 manifest를 자동으로 인식해서 배포해 줍니다. 하지만 이미지 업데이터는 helm이나 kustomize만 읽고 다른 파일은 무시하겠다는 얘기입니다.

그래서 k8s/config-service 폴더에 `kustomization.yaml` 파일을 넣어 줘야 합니다.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - config-service-k8s.yaml
  - deployment.yaml
```

이러면 이미지 업데이터가 이 설정 파일을 읽어서 사용합니다.

---

## 결과

로그를 확인해 보겠습니다.

```yaml
level=debug msg="Applications listed: 2"
level=info msg="Starting image update cycle, considering 1 annotated application(s) for update"
level=debug msg="Processing application argocd/config-service"
level=debug msg="Considering this image for update" alias=config-service application=config-service image_name=airtrack1234/config-service image_tag=latest registry=docker.io
level=debug msg="Using no version constraint when looking for a new tag" alias=config-service application=config-service image_name=airtrack1234/config-service image_tag=latest registry=docker.io
level=debug msg="Cache hit for airtrack1234/config-service:1.0" alias=config-service application=config-service image_name=airtrack1234/config-service image_tag=latest registry=docker.io
level=debug msg="Cache hit for airtrack1234/config-service:1.1" alias=config-service application=config-service image_name=airtrack1234/config-service image_tag=latest registry=docker.io
level=debug msg="Cache hit for airtrack1234/config-service:latest" alias=config-service application=config-service image_name=airtrack1234/config-service image_tag=latest registry=docker.io
level=debug msg="found 3 from 3 tags eligible for consideration" image="docker.io/airtrack1234/config-service:latest"
level=debug msg="Image 'docker.io/airtrack1234/config-service:latest' already on latest allowed version" alias=config-service application=config-service image_name=airtrack1234/config-service image_tag=latest registry=docker.io
level=info msg="Processing results: applications=1 images_considered=1 images_skipped=0 images_updated=0 errors=0"
```

아까와 달리 Skip되었다는 내용이 사라진 것을 확인할 수 있습니다.

이미지를 변경하고 푸시하면 이미지 업데이터가 최신 이미지 버전 정보를 커밋합니다.

![[Argocd image updater.png]]

이미지 업데이터는 이 정보로 이미지 버전을 관리합니다. 실제 deployment 파일의 버전을 수정하지는 않습니다.

https://argocd-image-updater.readthedocs.io/en/stable/configuration/images/

update-strategy 옵션이 중요한 부분인데, 이건 나중에 따로 정리하겠습니다.

---

## Docker Hub 풀 제한 주의

2020년 11월부터 Docker Hub는 무료 플랜 계정과 인증되지 않은 요청에 대해 풀 제한을 도입했습니다.

`latest` 업데이트 전략은 가장 최근에 푸시된 태그를 확인하려고 매니페스트 풀을 수행하는데, 이것도 풀 제한에 포함됩니다. 그래서 풀 제한의 영향을 받지 않는 상황이 아니라면, Docker Hub에 호스팅된 이미지에는 `latest` 업데이트 전략을 쓰지 않는 것이 좋습니다.
