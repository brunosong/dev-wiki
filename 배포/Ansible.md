# Ansible

- 어디서 썼나: 실무 경험으로 말하지 않습니다. 예전에는 웅진씽크빅 CI/CD에서 쓴 것으로 적었지만, 운영에는 쓰지 않았고 개발 쪽 기록도 확실하지 않아 경험에서 뺐습니다(2026-10-07). 개념과 예제 정리용 문서입니다.
- 한 줄: 서버에 에이전트를 깔지 않고 SSH로 접속해 정해진 상태를 만들어 주는 자동화 도구입니다.

---

## 기본 개념

**에이전트리스**입니다. 대상 서버에 뭘 설치하지 않고 SSH로 접속해서 명령을 실행합니다. Python만 있으면 됩니다.

구성 요소는 넷입니다.

| 이름 | 무엇 |
| --- | --- |
| 인벤토리(inventory) | 대상 서버 목록. 그룹으로 묶습니다 |
| 플레이북(playbook) | 무엇을 할지 적은 YAML |
| 태스크(task) | 플레이북 안의 한 단계 |
| 모듈(module) | 태스크가 실제로 부르는 것. `copy`, `shell`, `docker_image` 같은 것들 |

**멱등성**이 핵심 개념입니다. 같은 플레이북을 여러 번 돌려도 결과가 같아야 합니다. 예를 들어 `state: present`로 패키지를 설치하면, 이미 있으면 아무것도 안 하고 없으면 설치합니다. `shell` 모듈은 멱등성이 없으니 조건을 직접 걸어야 합니다.

---

## 예제

### 인벤토리

```ini
[build]
build-server ansible_host=10.0.1.10 ansible_user=deploy

[dev]
dev-app-01 ansible_host=10.0.2.10 ansible_user=deploy

[prod]
prod-app-01 ansible_host=10.0.3.10 ansible_user=deploy
prod-app-02 ansible_host=10.0.3.11 ansible_user=deploy

[all:vars]
ansible_ssh_private_key_file=~/.ssh/deploy_key
```

### 이미지 빌드와 푸시

젠킨스가 빌드한 jar를 받아 이미지로 만들고 레지스트리에 올리는 플레이북입니다.

```yaml
- name: Build and push docker image
  hosts: build
  vars:
    app_name: "{{ app }}"
    image_tag: "{{ build_number }}"
    registry: "registry.internal:5000"

  tasks:
    - name: 빌드 산출물 전송
      copy:
        src: "{{ artifact_path }}"
        dest: "/tmp/{{ app_name }}/app.jar"

    - name: Dockerfile 전송
      template:
        src: "templates/Dockerfile.j2"
        dest: "/tmp/{{ app_name }}/Dockerfile"

    - name: 이미지 빌드
      shell: |
        docker build -t {{ registry }}/{{ app_name }}:{{ image_tag }} \
                     -t {{ registry }}/{{ app_name }}:latest \
                     /tmp/{{ app_name }}
      args:
        creates: "/tmp/{{ app_name }}/.built-{{ image_tag }}"

    - name: 레지스트리 푸시
      shell: "docker push {{ registry }}/{{ app_name }}:{{ image_tag }}"
```

`template` 모듈은 Jinja2 문법으로 변수를 채워 파일을 만듭니다. Dockerfile을 환경마다 다르게 만들 때 씁니다.

### 블루그린 배포

새 컨테이너를 띄우고 헬스체크가 통과하면 Nginx가 그쪽을 보게 바꾸는 흐름입니다.

```yaml
- name: Blue-Green deploy
  hosts: dev
  vars:
    active_color: "{{ lookup('file', '/opt/deploy/active') | trim }}"
    next_color: "{{ 'green' if active_color == 'blue' else 'blue' }}"

  tasks:
    - name: 현재 색 확인
      debug:
        msg: "active={{ active_color }} -> next={{ next_color }}"

    - name: 새 이미지 pull
      shell: "docker pull {{ registry }}/{{ app_name }}:{{ image_tag }}"

    - name: 다음 색 컨테이너 기동
      shell: |
        docker compose -f /opt/deploy/docker-compose.yml \
                       -p {{ app_name }}-{{ next_color }} up -d

    - name: 헬스체크
      uri:
        url: "http://localhost:{{ next_port }}/actuator/health"
        status_code: 200
      register: health
      retries: 12
      delay: 5
      until: health.status == 200

    - name: Nginx upstream 전환
      template:
        src: "templates/upstream.conf.j2"
        dest: "/etc/nginx/conf.d/upstream.conf"
      notify: reload nginx

    - name: 활성 색 기록
      copy:
        content: "{{ next_color }}"
        dest: "/opt/deploy/active"

    - name: 이전 색 정리
      shell: "docker compose -p {{ app_name }}-{{ active_color }} down"

  handlers:
    - name: reload nginx
      shell: "nginx -s reload"
```

`retries`와 `until`이 헬스체크를 기다리는 부분입니다. 12번을 5초 간격으로 보니 최대 1분을 기다립니다. 통과하지 못하면 플레이북이 실패하고 Nginx는 그대로 이전 색을 봅니다. 즉 실패해도 서비스는 안 끊깁니다.

`handlers`는 `notify`로 불릴 때만 실행됩니다. 템플릿이 실제로 바뀌었을 때만 Nginx를 리로드합니다.

### K8s 배포

```yaml
- name: Deploy to Kubernetes
  hosts: localhost
  connection: local

  tasks:
    - name: 매니페스트 렌더링
      template:
        src: "manifests/{{ env }}/deployment.yaml.j2"
        dest: "/tmp/deployment.yaml"

    - name: 적용
      shell: |
        kubectl --kubeconfig={{ kubeconfig }} \
                -n {{ namespace }} apply -f /tmp/deployment.yaml

    - name: 롤아웃 완료 대기
      shell: |
        kubectl --kubeconfig={{ kubeconfig }} \
                -n {{ namespace }} rollout status deployment/{{ app_name }} --timeout=180s
```

`connection: local`은 SSH 없이 Ansible이 도는 곳에서 바로 실행한다는 뜻입니다. kubectl이 그 머신에 있으면 됩니다.

### 젠킨스에서 호출

```groovy
stage('Build Image') {
    steps {
        ansiblePlaybook(
            playbook: 'playbooks/build-image.yml',
            inventory: 'inventory/hosts.ini',
            extraVars: [
                app: "${APP_NAME}",
                build_number: "${BUILD_NUMBER}",
                artifact_path: "${WORKSPACE}/build/libs/app.jar"
            ]
        )
    }
}
```

---

## 개념 질문

**Ansible의 멱등성이란 무엇입니까**

같은 플레이북을 여러 번 실행해도 결과가 같은 성질입니다. 대부분의 모듈이 현재 상태를 확인하고 필요할 때만 바꿉니다. `state: present`로 패키지를 설치하면 이미 있을 때는 아무것도 하지 않습니다.

다만 `shell`이나 `command` 모듈은 멱등성이 없어서 매번 실행됩니다. `creates`나 `when` 조건을 직접 걸어야 합니다.

**Ansible과 Terraform의 차이는 무엇입니까**

Terraform은 인프라를 만드는 쪽이고 Ansible은 만들어진 서버의 상태를 맞추는 쪽입니다. Terraform은 상태 파일로 현재 인프라를 추적하고 차이를 계산해 적용합니다. Ansible은 상태를 따로 들고 있지 않고 매번 대상에 접속해 확인합니다.

실무에서는 Terraform으로 서버를 만들고 Ansible로 그 위를 구성하는 조합을 흔히 씁니다.

---

## 더 볼 것

- [[docker-compose]] 블루그린에서 컨테이너를 띄우는 쪽
- [[CI-CD 구축 사례 (회사 횡단)]] 환경별 무중단 배포 비교
