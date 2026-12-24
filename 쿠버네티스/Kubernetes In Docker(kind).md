# Kubernetes In Docker(kind)

쿠버네티스 로컬 환경을 재현할 때 쓰는 kind를 정리했습니다. 클러스터 구성, 로컬 레지스트리, 그리고 레지스트리를 붙일 때 겪은 문제를 다룹니다.

> 설치는 [https://kind.sigs.k8s.io/](https://kind.sigs.k8s.io/) 참고

---

## Kind

구조부터 보겠습니다.

![[Kubernetes In Docker(kind).png]]

먼저 Cluster를 설치해야 합니다.

```markdown
> kind create cluster --name db-migration # 클러스터 생성

> kind get clusters    # 클러스터 확인
db-migration

> docker ps
CONTAINER ID   IMAGE                            COMMAND                   PORTS                                                   NAMES
cd29381355bb   kindest/node:v1.35.0             "/usr/local/bin/entr…"    0.0.0.0:30306->30306/tcp, 127.0.0.1:61053->6443/tcp     db-migration-control-plane
```

도커 컨테이너를 살펴보면 위 그림처럼 한 컨테이너 안에 쿠버네티스의 모든 구성이 들어 있는 것을 확인할 수 있습니다. 도커에서 쓰던 MiniKube는 도커로 각 요소를 따로 만들었던 것으로 기억하는데, 한 컨테이너 안에 쿠버를 넣었다는 게 신기합니다.

---

## Kind-Registry

Kind는 로컬용 레지스트리를 제공합니다. DockerHub를 쓰면 Private가 하나밖에 주어지지 않아 테스트할 때 어려움이 많았는데, 쿠버네티스 테스트를 위해 나온 Kind인 만큼 레지스트리도 같이 줍니다.

```bash
docker run -d \
    --restart=always \
    --name kind-registry \
    -p 127.0.0.1:5001:5000 \
    registry:2
  
IMAGE           COMMAND                  PORTS                        NAMES  
registry:2      "/entrypoint.sh /etc…"   127.0.0.1:5001->5000/tcp     kind-registry
```

---

## 이슈

이제 쿠버네티스에서 이 레지스트리를 찾아가도록 설정해야 합니다. 단순하게 생각하면 kind 네트워크에 kind-registry를 합쳐 주면 될 것 같습니다.

이름 해석(DNS)까지는 문제없이 됩니다. kind-registry가 kind 네트워크에 있으면 이렇게 동작합니다.

- Kind 노드의 containerd가 kind-registry 이름을 DNS로 찾아냅니다.
- 그래서 kind-registry:5000을 manifest에 써도 이름은 해석됩니다.

### 진짜 문제: HTTP vs HTTPS 프로토콜

우리 레지스트리는 registry:2 기본 설정이라 HTTP만 지원합니다. 그런데 containerd의 기본 동작은 HTTPS 시도입니다.

즉 hosts.toml 같은 별도 설정이 없으면 containerd는 [https://kind-registry:5000](https://kind-registry:5000/)으로 붙으려 하고, TLS가 아니라서 실패합니다.

그래서 hosts.toml은 어느 쪽을 쓰든 필요합니다. 이름 해석용이 아니라 HTTP라는 것을 알려주기 위해서입니다.

### 해결 방법

두 가지 접근이 가능합니다.

kind-registry:5000 직접 사용

```
manifest:       image: kind-registry:5000/foo:bar
host push:      docker push localhost:5001/foo:bar  ← 이름 다름!
containerd:     [http://kind-registry:5000](http://kind-registry:5000/) 로 직접 pull  (kind 네트워크 DNS)
```

localhost:5001 통일 + 리다이렉트

```
manifest:       image: localhost:5001/foo:bar
host push:      docker push localhost:5001/foo:bar  (포트매핑)
containerd:     localhost:5001 → redirect → [http://kind-registry:5000](http://kind-registry:5000/)
hosts.toml이 두 가지를 동시에 처리: 이름 리다이렉트 + HTTP 지정.
```

```
hosts.toml은 이렇게:
# /etc/containerd/certs.d/kind-registry:5000/hosts.toml
[host."http://kind-registry:5000"]
이때 hosts.toml은 HTTP임을 알려주는 용도만. 리다이렉트는 없음.
```

다만 host에서 push할 때는 여전히 localhost:5001을 써야 합니다. 호스트 Docker가 kind-registry를 해석하지 못하기 때문입니다. 즉 push 이름과 pull 이름이 달라집니다.

실제로 동작은 합니다. 같은 레지스트리 컨테이너이기 때문에 localhost:5001/foo:bar로 push한 blob을 kind-registry:5000/foo:bar로 pull하면 같은 데이터가 나옵니다. OCI 레지스트리는 repo와 tag로 저장하기 때문입니다.

---

## 왜 공식 가이드는 localhost:5001 통일을 쓸까?

| 비교 | localhost:5001 통일 | kind-registry:5000 직접 |
| --- | --- | --- |
| hosts.toml 필요 | 필요 | 필요 |
| Push와 Pull 이름 일치 | 일치 (둘 다 localhost:5001) | 불일치 (host는 localhost, cluster는 kind-registry) |
| 나중에 실제 레지스트리로 이행 | manifest의 localhost:5001만 치환 | push와 manifest 둘 다 변경 |
| 멘탈 모델 | "localhost:5001이 내 레지스트리" 하나 | 두 이름이 같은 것을 가리킴 |

기능적으로는 kind-registry:5000도 됩니다. 다만 Kind 공식이 이 방식을 택한 이유는 한 이름으로 통일해서 멘탈 모델을 단순하게 만들고, production 이행을 쉽게 하려는 것입니다.
