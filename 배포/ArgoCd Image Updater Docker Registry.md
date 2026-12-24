---
tags:
  - ArgoCd
---

# ArgoCd Image Updater Docker Registry

ArgoCd 이미지 업데이터가 도커 레지스트리에 접근하도록 설정하는 방법을 정리했습니다.

공식 문서 : https://argocd-image-updater.readthedocs.io/en/stable/configuration/registries/

---

## 이미지 업데이터 Secret 생성

이미지 업데이터가 도커 레지스트리에 접근하려면 `credentials`이 필요하고, 이걸 `secret`에 등록해야 합니다.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: dockerhub-secret
  namespace: argocd
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: <Base64-encoded Docker config JSON>
```

```bash
echo -n '{"auths":{"https://index.docker.io/v1/":{"username":"your-username","password":"your-pat"}}}' | base64
```

정해진 규격에 맞춰 base64로 인코딩한 뒤 넣어 줍니다.

또는 이렇게 만들 수도 있습니다.

```bash
kubectl create -n argocd secret docker-registry dockerhub-secret \
--docker-username <userName> \
--docker-password <userPassword> \
--docker-server "https://registry-1.docker.io"
```

`secret`이 `dockerconfig` 타입을 지원하기 때문에 위 두 가지 방법으로 시크릿을 만들 수 있습니다.

---

## 이미지 업데이터 ConfigMap 생성

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-image-updater-config
  namespace: argocd
data:
  registries.conf: |
    registries:
      - name: Docker Hub
        prefix: docker.io
        api_url: https://registry-1.docker.io
        credentials: pullsecret:argocd/dockerhub-secret
```

argocd-image-updater-config라는 이름으로 ConfigMap을 만들면 argocd-image-updater pod가 자동으로 Import합니다.

Deployment를 보면 아래와 같은 내용이 있습니다.

```yaml
spec:
  volumes:
    - name: image-updater-conf
      configMap:
        name: argocd-image-updater-config
        items:
          - key: registries.conf
            path: registries.conf
          - key: git.commit-message-template
            path: commit.template
        defaultMode: 420
        optional: true
```

`registries.conf` 설정 파일을 사용하는 설정이 들어가 있습니다. 그래서 이 설정 파일을 읽어 들이게 됩니다.

```yaml
- name: IMAGE_UPDATER_LOGLEVEL
  valueFrom:
    configMapKeyRef:
      name: argocd-image-updater-config
      key: log.level
      optional: true
- name: GIT_COMMIT_USER
  valueFrom:
    configMapKeyRef:
      name: argocd-image-updater-config
      key: git.user
      optional: true
```

이 외에도 다른 설정들이 있습니다.
