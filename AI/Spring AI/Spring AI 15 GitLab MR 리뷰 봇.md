# Spring AI 15 GitLab MR 리뷰 봇

> [!info] 문서 정보
> - **상태**: 진행 중
> - **패키지**: `com.brunosong.springai.gitlab`
> - **목차**: [[Spring AI 학습 로드맵]], 이전 장 [[Spring AI 14 코드 리뷰 에이전트]]

> [!abstract] 이 장을 한 문장으로
> 14장 리뷰어는 **사람이 커밋 범위를 넣어야** 돌았습니다. 이 장에서는 **GitLab에 MR을 올리면 봇이 알아서 리뷰하고 MR에 댓글을 답니다.** 리뷰 코드(14장)는 한 줄도 안 바꾸고, **입력(웹훅)과 출력(댓글)** 만 붙입니다.

---

## 먼저 완성품부터 보자

개발자는 평소처럼 MR을 올리기만 합니다. 봇을 부르는 사람은 없습니다.

```mermaid
sequenceDiagram
    actor Dev as 개발자
    participant GL as GitLab
    participant Bot as 봇 (이 앱)
    participant LLM as 모델
    Dev->>GL: MR 생성 / 커밋 push
    GL->>Bot: 웹훅 POST /gitlab/webhook
    Bot-->>GL: 202 (0.01초 만에 바로 답)
    Note over Bot: 큐에서 하나씩
    Bot->>GL: MR 정보, 기존 댓글 (API)
    Bot->>GL: git fetch (MR 커밋)
    Bot->>LLM: 14장 리뷰 에이전트
    Bot->>Bot: 14장 검증기 + 댓글 규칙
    Bot->>GL: 줄 댓글 + 요약 댓글 (API)
    GL-->>Dev: 알림
```

아래는 **실제로 테스트용 GitLab(18.11.1)에 MR을 올렸을 때** 봇이 단 댓글입니다. 모델은 로컬 Ollama(`gemma4:e4b`)입니다.

MR에 들어간 코드 (일부러 버그를 넣었습니다):

```java
31    public int countByUser(String userId) throws SQLException {
32        Statement st = connection.createStatement();
33        ResultSet rs = st.executeQuery("SELECT COUNT(*) FROM orders WHERE user_id = '" + userId + "'");
34        rs.next();
35        return rs.getInt(1);
36    }
```

MR 화면 `OrderService.java` **33줄**에 달린 줄 댓글:

> **[HIGH · 보안]** 사용자 입력값인 userId를 문자열 연결을 통해 SQL 쿼리에 직접 포함하여 SQL Injection 취약점이 발생합니다. 반드시 PreparedStatement와 파라미터 바인딩을 사용해야 합니다.
>
> <sub>🤖 AI 리뷰 — 틀릴 수 있습니다. 맞으면 👍, 틀리면 👎 를 눌러 주세요.</sub>

**32줄**: `[HIGH · 가독성] JDBC Statement 객체를 생성했지만 자원 해제(close) 코드가 없습니다. try-with-resources …`

MR 전체에 달린 요약 댓글:

> ### 🤖 AI 코드 리뷰 — `47cf443c`
> - 줄 댓글: **2개**
>
> <sub>모델 ollama · 본 diff·파일 1개 · 66초. AI 리뷰는 틀릴 수 있습니다.</sub>

개발자가 SQL 주입을 고쳐서 커밋을 다시 올리자, 봇은 **MR 전체를 다시 리뷰**했습니다. 이미 단 지적은 건너뛰고, 이번에는 다른 문제를 짚었습니다.

> **25줄** `[HIGH · 버그]` orderId가 맵에 존재하지 않을 경우 order가 null이 되어 후속 코드에서 NullPointerException이 발생할 수 있습니다. …
>
> ### 🤖 AI 코드 리뷰 — `85540632`
> - 줄 댓글: **1개**

GitLab의 웹훅 기록 화면에서 본 실제 전달 기록:

| 이벤트 | 봇의 답 | 걸린 시간 |
| --- | --- | --- |
| MR 열림 (`open`) | `202 {"status":"queued"}` | 0.019초 |
| 커밋 push (`update`, `oldrev` 있음) | `202 {"status":"queued"}` | 0.013초 |
| 설명만 수정 (`update`, 커밋 그대로) | 큐에 넣었다가 → `SKIPPED 이 커밋(28e627e3)은 이미 리뷰했다` (모델 0번) | |
| MR 닫힘 (`close`) | `200 {"status":"ignored","reason":"열린 MR 이 아니다 (closed)"}` | 0.147초 |
| 같은 이벤트 재전송 | 큐에 넣었다가 → `SKIPPED 이 커밋(85540632)은 이미 리뷰했다` | |
| 닫힌 동안 push → 다시 열기 (`reopen` + `update`) | 새 head `28e627e3`를 리뷰 | |

> [!tip] 무엇이 "진짜"가 됐나
> | | 14장 | 15장 |
> | --- | --- | --- |
> | 누가 시작하나 | 사람이 `from`, `to`를 넣어 호출 | **GitLab이 웹훅으로** |
> | 무엇을 리뷰하나 | 앱이 있는 폴더의 저장소 | **GitLab의 MR** (봇 서버가 받아 옵니다) |
> | 결과는 어디로 | JSON 응답 | **MR 줄 댓글 + 요약 댓글** |
> | 몇 번 리뷰하나 | 부를 때마다 | **커밋마다 한 번** (재전송, 중복 무시) |
> | 리뷰 코드 | `ReviewTools`, `CodeReviewer`, `FindingChecker` | **그대로** |

---

## 이 장에서 배우는 것

| 실습 | 만드는 것 | 핵심 질문 |
| --- | --- | --- |
| 1 | `MergeRequestEvent`, `/gitlab/webhook`: 웹훅 받기 | 진짜 GitLab이 보낸 건지, 리뷰할 이벤트인지 어떻게 가르나요? 10초 안에 어떻게 답하나요? |
| 2 | `GitLabApi`, `RepoMirror`: MR 받아 오기 | 봇 서버에 없는 코드를 어떻게 14장 도구에 넘기나요? Java에서 git을 어떻게 부르나요? fetch는 clone과 뭐가 다른가요? 토큰은 어떻게 지키나요? |
| 3 | `MrReviewBot`: 리뷰하고 댓글 달기 | 어떤 지적을 어디에 달아야 사람들이 읽나요? 같은 댓글을 두 번 달지 않으려면? |
| 4 | 실제 GitLab으로 끝까지 | MR 열기 → push → 재전송까지, 봇이 실제로 어떻게 움직이나요? |

```mermaid
flowchart LR
    S1["실습 1<br>웹훅 받기"] --> S2["실습 2<br>MR 받아 오기"] --> S3["실습 3<br>리뷰 + 댓글"] --> S4["실습 4<br>실제 GitLab"]
```

---

## 용어 정리

| 용어 | 뜻 |
| --- | --- |
| **MR** (Merge Request) | GitLab의 PR. "이 브랜치를 main에 합쳐 주세요"라는 요청. `iid`는 프로젝트 안에서의 MR 번호(`!2`) |
| **웹훅** (Webhook) | 어떤 일이 생기면 GitLab이 **우리 서버 주소로 HTTP POST를 보내는 것**. 우리가 묻지 않아도 GitLab이 알려 줍니다 |
| **웹훅 비밀 토큰** (Secret token) | 웹훅을 만들 때 정하는 값. GitLab이 `X-Gitlab-Token` 헤더에 넣어 보냅니다. 이 값이 맞아야 진짜 GitLab이 보낸 요청입니다 |
| **`diff_refs`** | MR의 세 커밋. `base_sha`(갈라진 지점), `head_sha`(MR 마지막 커밋), `start_sha`(대상 브랜치 끝). 줄 댓글을 달 때 셋 다 필요합니다 |
| **`oldrev`** | `update` 웹훅에서 **push로 새 커밋이 올라왔을 때** 들어 있는 이전 head. 하지만 Draft → Ready, 닫힌 동안 push → Reopen처럼 **새로 리뷰할 head가 있는데도 없는** 경우가 있어서, 이 장은 이 값으로 거르지 않습니다 (1-2) |
| **줄 댓글** (Diff note) | MR의 변경 화면에서 특정 줄에 다는 댓글. **diff에 나오는 줄에만** 달 수 있습니다 |
| **프로젝트 액세스 토큰** | 프로젝트 하나에만 권한이 있는 토큰. 만들면 봇 사용자(`project_1_bot_…`)가 같이 생기고, 댓글 작성자로 이 봇이 보입니다 |
| **bare 저장소** | 작업 폴더(펼쳐 놓은 파일) 없이 `.git` 내용만 있는 저장소. `.git`에 모든 커밋과 파일 내용이 압축되어 들어 있으므로 코드는 다 있습니다. 서버에서 커밋만 다룰 때 씁니다 (2-5) |
| **fetch** | 원격 저장소에서 **없는 커밋과 파일 내용을 내려받고** ref를 옮기는 git 명령. 작업 폴더는 건드리지 않습니다. `clone` = `init` + `remote add` + `fetch` + `checkout` (2-5) |
| **refspec** | fetch의 `+A:B`. "원격의 `A`를 내 저장소의 `B`라는 이름으로 받아라". `+`는 강제 push로 바뀌었어도 덮어쓰기 |
| **멱등** (Idempotent) | 같은 요청을 여러 번 받아도 결과가 한 번 받은 것과 같은 것. 웹훅은 재전송될 수 있어서 봇은 멱등해야 합니다 |
| **dry-run** | 실제로 쓰지 않고 "쓸 내용"만 보여 주는 실행. 봇을 시험할 때 MR을 더럽히지 않습니다 |

---

## 준비

### 1. 테스트용 GitLab

이미 쓰는 GitLab(사내 GitLab, 내 Docker GitLab)이 있으면 그걸 써도 됩니다. 없으면 Docker로 띄웁니다. 부팅에 **5~10분**, 메모리 4GB 정도를 씁니다.

```bash
docker run -d --name springai-gitlab-test --hostname localhost \
  -p 8929:8929 --shm-size 256m \
  -e GITLAB_OMNIBUS_CONFIG="external_url 'http://localhost:8929'; prometheus_monitoring['enable']=false; puma['worker_processes']=0; sidekiq['concurrency']=5; gitlab_rails['initial_root_password']='원하는비밀번호12!'" \
  gitlab/gitlab-ce:latest
```

- `docker ps`에서 `(healthy)`가 되면 http://localhost:8929 에 `root` / 위 비밀번호로 로그인합니다.
- `prometheus_monitoring`, `puma`, `sidekiq` 설정은 메모리를 줄이려는 것입니다. 테스트용으로만 씁니다.

> [!warning] Windows에서 `localhost`가 안 될 때
> PowerShell의 `Invoke-WebRequest http://localhost:8929`가 시간 초과로 끝나는데 `curl http://127.0.0.1:8929`는 된다면, `localhost`가 IPv6(`::1`)로 먼저 가서 그렇습니다. 브라우저나 curl은 `127.0.0.1`을 쓰면 됩니다. 봇 설정(`gitlab.url`)은 GitLab이 알려 주는 저장소 주소와 맞춰야 하므로 `http://localhost:8929` 그대로 둡니다.

### 2. 데모 프로젝트

GitLab에서 **New project → Create blank project → `demo-shop`** 을 만들고 아래 코드를 올립니다.

`main` 브랜치:

```java
// src/main/java/shop/Order.java
package shop;

public record Order(long id, String userId, int price, int quantity, String status) {}
```

```java
// src/main/java/shop/OrderService.java
package shop;

import java.util.Map;

public class OrderService {

    private final Map<Long, Order> orders;

    public OrderService(Map<Long, Order> orders) {
        this.orders = orders;
    }

    public Order find(long id) {
        return orders.get(id);
    }
}
```

`feature/discount` 브랜치에서 `OrderService.java`를 이렇게 바꿉니다. **버그 세 개**(null 확인 없음, SQL 주입, 자원 누수)가 들어 있습니다.

```java
package shop;

import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Map;

public class OrderService {

    private final Map<Long, Order> orders;
    private final Connection connection;

    public OrderService(Map<Long, Order> orders, Connection connection) {
        this.orders = orders;
        this.connection = connection;
    }

    public Order find(long id) {
        return orders.get(id);
    }

    /** 쿠폰 할인: percent 만큼 깎은 총액 */
    public int discountedTotal(long orderId, int percent) {
        Order order = orders.get(orderId);
        int total = order.price() * order.quantity();
        return total - total * percent / 100;
    }

    /** 사용자의 주문 수 */
    public int countByUser(String userId) throws SQLException {
        Statement st = connection.createStatement();
        ResultSet rs = st.executeQuery("SELECT COUNT(*) FROM orders WHERE user_id = '" + userId + "'");
        rs.next();
        return rs.getInt(1);
    }
}
```

```bash
git push http://localhost:8929/root/demo-shop.git main feature/discount
```

**MR은 아직 만들지 않습니다.** 봇을 먼저 띄워야 MR을 만드는 순간의 웹훅을 받습니다.

### 3. 봇 토큰: 프로젝트 액세스 토큰

`demo-shop` → **Settings → Access tokens → Add new token**

| 칸          | 값                                | 이유                                              |
| ---------- | -------------------------------- | ----------------------------------------------- |
| Token name | `ai-review-bot`                  | 댓글 작성자 이름이 됩니다                                   |
| Role       | **Developer**                    | 댓글 쓰기, 저장소 읽기에 충분합니다. Maintainer 이상은 주지 않습니다      |
| Scopes     | **`api`**, **`read_repository`** | `api`: MR 조회, 댓글. `read_repository`: `git fetch` |
| Expiration | 짧게                               | 새어 나가도 피해 기간이 짧습니다                                |

> [!warning] 개인 토큰(PAT)을 쓰지 않습니다
> 내 개인 토큰을 넣으면 봇이 **나로서** 모든 프로젝트에 접근합니다. 댓글 작성자도 나로 보여서 사람이 단 댓글과 구분이 안 됩니다. 프로젝트 액세스 토큰은 그 프로젝트에만 쓸 수 있고, 작성자가 봇으로 보입니다.

### 4. 웹훅

먼저 GitLab이 내 PC로 요청을 보낼 수 있게 허용합니다(테스트용 GitLab만). **Admin → Settings → Network → Outbound requests → "Allow requests to the local network from webhooks and integrations"** 체크.

`demo-shop` → **Settings → Webhooks → Add new webhook**

| 칸                | 값                                                 |
| ---------------- | ------------------------------------------------- |
| URL              | `http://host.docker.internal:8080/gitlab/webhook` |
| Secret token     | 아무 긴 값 (아래 `webhook-secret`과 같게)                  |
| Trigger          | **Merge request events** 만                        |
| SSL verification | 끔 (http라서)                                        |

- `host.docker.internal`은 Docker 컨테이너 안에서 **내 PC**를 가리키는 이름입니다. GitLab 컨테이너 입장에서 `localhost`는 자기 자신입니다.
- gitlab.com을 쓴다면 gitlab.com이 내 PC에 닿을 수 없습니다. `ngrok`, `cloudflared` 같은 터널로 공개 주소를 만들어 넣습니다.

### 5. 설정

```yaml
# application-local.yaml 에 추가 (토큰이 있으므로 커밋하지 않는 파일에)
gitlab:
  url: http://localhost:8929          # GitLab 주소 (끝에 / 없이)
  token: glpat-xxxxxxxxxxxx           # 3번의 프로젝트 액세스 토큰
  webhook-secret: 4번에-넣은-비밀값
  model: ollama                        # ollama | gemini
  workdir: build/gitlab-repos          # MR 커밋을 받아 둘 폴더 (생략 가능)
```

> [!warning] 이 설정이 없으면 앱이 안 뜹니다
> `gitlab.url`, `gitlab.token`, `gitlab.webhook-secret`은 기본값이 없습니다. 이 장 코드를 넣은 뒤에는 다른 장 실습을 할 때도 이 세 값이 있어야 앱이 뜹니다. GitLab이 없을 때는 아무 값이나 넣어 두면 됩니다(웹훅이 안 오면 쓰이지 않습니다).

> [!warning] Gemini는 무료 한도를 생각하고
> 리뷰 한 번에 모델 요청이 5~10번 나갑니다(도구 호출마다 1번 + 형식 바꾸기 1번). Gemini 무료 등급(하루 20번)이면 MR 두세 개에 끝납니다. 봇은 `ollama`로 시작합니다.

### 만들 파일

```
com.brunosong.springai.gitlab
├── MergeRequestEvent.java        ← 실습 1: 웹훅 본문 + "리뷰할 이벤트인가"
├── GitLabWebhookController.java  ← 실습 1: 웹훅 받기, 큐, 손으로 돌리기(dry-run)
├── GitLabApi.java                ← 실습 2: GitLab REST API 5개
├── RepoMirror.java               ← 실습 2: MR 커밋을 봇 서버로 받아 오기
└── MrReviewBot.java              ← 실습 3: 리뷰하고 댓글 달기
```

14장의 `ReviewTools`, `CodeReviewer`, `FindingChecker`와 11장의 `LoopLogAdvisor`를 **고치지 않고** 그대로 씁니다.

---

## 실습 1: 웹훅 받기

### 1-1. 완성하면

MR을 만들거나 커밋을 올리면 GitLab이 이런 요청을 보냅니다. 아래는 **실제로 받은 본문**에서 봇이 쓰는 칸만 남긴 것입니다.

```
POST /gitlab/webhook
X-Gitlab-Event: Merge Request Hook
X-Gitlab-Token: (웹훅에 정한 비밀 값)
X-Gitlab-Instance: http://localhost:8929
User-Agent: GitLab/18.11.1
```

```json
{
  "object_kind": "merge_request",
  "user": { "username": "root" },
  "project": { "id": 1, "path_with_namespace": "root/demo-shop" },
  "object_attributes": {
    "iid": 2,
    "title": "할인 계산과 사용자별 주문 수",
    "state": "opened",
    "action": "update",
    "draft": false,
    "oldrev": "47cf443c789ad531fad716008f33636b2b8dde25",
    "last_commit": { "id": "85540632006c700b62846ed073889455955ffc63" }
  },
  "changes": {}
}
```

봇은 세 가지 중 하나로 답합니다.

| 상황          | 답                                                     |
| ----------- | ----------------------------------------------------- |
| 비밀 토큰이 틀림   | `401 {"status":"rejected"}`                           |
| 리뷰할 이벤트가 아님 | `200 {"status":"ignored","reason":"…"}`               |
| 리뷰할 이벤트     | `202 {"status":"queued","key":"1!2@8554…"}` (리뷰는 나중에) |

### 1-2. 생각: 언제 리뷰하나

MR 웹훅은 생각보다 자주 옵니다. 제목만 고쳐도, 라벨만 붙여도, 승인만 눌러도 옵니다. 그때마다 리뷰하면 같은 댓글이 쌓이고 모델 비용이 나갑니다. **LLM을 부르기 전에 코드로 거릅니다.** 거르는 곳은 두 군데입니다.

| 어디서 | 무엇을 보고 | 거르는 것 |
| --- | --- | --- |
| ① 웹훅 컨트롤러 (`skipReason`) | 웹훅 본문만 | 닫힌 MR, 리뷰와 상관없는 동작(승인, 머지…), Draft |
| ② `MrReviewBot` 시작 부분 | **API로 다시 읽은 MR + 이미 달린 댓글** | 이 head 커밋을 이미 리뷰했나 (`ai-review-summary` 표시, 3-2) |

"새 커밋이 생겼나"는 ②에서 가립니다. 웹훅 본문만 보고는 **확실히 알 수 없기 때문입니다**(아래 경고).

```mermaid
flowchart TD
    A[웹훅 도착] --> B{토큰 맞나?}
    B -- 아니 --> R401[401]
    B -- 예 --> C{MR 이벤트?<br>state = opened?}
    C -- 아니 --> IG[200 ignored]
    C -- 예 --> D{action}
    D -- open / reopen / update --> E{Draft?}
    D -- close, merge, approved ... --> IG
    E -- 예 --> IG
    E -- 아니 --> G{같은 MR@커밋이<br>이미 큐에?}
    G -- 예 --> IG
    G -- 아니 --> Q[큐에 넣고 202]
    Q -.큐 차례.-> H{"API로 읽은 head에<br>요약 표시가 있나? (②)"}
    H -- 예 --> SK[SKIPPED<br>모델 0번]
    H -- 아니 --> RV[리뷰]
```

| 이벤트                                                    | 리뷰? | 이유                                     |
| ------------------------------------------------------ | --- | -------------------------------------- |
| MR 열기 `open`                                           | O   | 처음 보는 코드                               |
| 다시 열기 `reopen`                                         | O   | 닫혀 있는 동안 바뀌었을 수 있습니다                     |
| 커밋 push `update`                                     | O   | 새 코드                                   |
| Draft → Ready `update`                                 | O   | "이제 봐 주세요"라는 신호. 아직 리뷰한 적 없는 head |
| 제목, 설명, 라벨 `update`                                    | ②에서 X | 큐에는 들어가지만 head가 그대로라 "이미 리뷰했다"로 끝납니다 |
| Draft MR                                               | X   | 작성자가 아직 작업 중                           |
| 닫기, 머지, 승인                                               | X   | 끝났거나 리뷰와 무관                            |

> [!warning] `oldrev`로 "새 커밋"을 가리면 놓칩니다
> 처음 코드는 `update`에 `oldrev`가 없으면 "제목, 설명만 바꾼 것"으로 보고 웹훅에서 바로 버렸습니다. 실제 GitLab에서 두 번 놓쳤습니다.
> - **Draft → Ready** (4-2): 커밋은 그대로라 `oldrev`가 없습니다. 그래도 처음 리뷰해야 합니다.
> - **닫힌 동안 push → Reopen** (4-5): 닫힌 MR에는 push가 반영되지 않습니다. Reopen할 때 GitLab이 새 커밋을 반영하면서 `update`를 보내는데, push가 아니라서 `oldrev`가 **없습니다**.
>
> 그래서 "이 커밋을 리뷰했나"는 웹훅이 아니라 **GitLab에 남긴 요약 표시**로 판단합니다. 설명만 고친 `update`도 큐에는 들어가지만, API 두 번(MR, 댓글)만 부르고 모델 없이 끝납니다.

### 1-3. 코드: `MergeRequestEvent`

```java
package com.brunosong.springai.gitlab;

import com.fasterxml.jackson.annotation.JsonProperty;

import java.util.Set;

/**
 * GitLab 이 보내는 "Merge Request Hook" 웹훅 본문 중 봇이 쓰는 칸만 옮긴 것.
 * 나머지 칸은 무시한다 (Spring Boot 기본 설정이 모르는 칸을 무시한다).
 *
 * <pre>
 * {
 *   "object_kind": "merge_request",
 *   "user": { "username": "root" },
 *   "project": { "id": 1, "path_with_namespace": "root/demo-shop" },
 *   "object_attributes": {
 *     "iid": 2, "title": "할인 계산과 사용자별 주문 수",
 *     "state": "opened", "action": "update", "draft": false,
 *     "last_commit": { "id": "85540632…" }
 *   }
 * }
 * </pre>
 */
public record MergeRequestEvent(
        @JsonProperty("object_kind") String objectKind,
        User user,
        Project project,
        @JsonProperty("object_attributes") Attributes attributes) {

    // ========== 본문의 칸들 ==========

    public record User(String username) {}

    public record Project(long id, @JsonProperty("path_with_namespace") String path) {}

    public record Attributes(
            long iid,                                   // 프로젝트 안의 MR 번호 (!2 의 2)
            String title,
            String state,                               // opened, closed, merged
            String action,                              // open, reopen, update, close, merge, approved ...
            boolean draft,
            @JsonProperty("last_commit") Commit lastCommit) {}

    public record Commit(String id) {}

    // ========== 리뷰할지 거르기 ==========

    /** 리뷰를 시작하는 동작. close, merge, approved 같은 것은 리뷰하지 않는다 */
    private static final Set<String> REVIEW_ACTIONS = Set.of("open", "reopen", "update");

    /**
     * 리뷰할 이벤트인지 판단한다. 리뷰하지 않을 거면 그 이유, 리뷰할 거면 null.
     * 웹훅 본문만으로 확실히 아는 것만 여기서 거른다 (LLM 0번).
     *
     * "새 커밋이 있나"는 여기서 판단하지 않는다. update 웹훅의 oldrev 는 push 때만 들어 있고,
     * Draft → Ready 나 "닫힌 동안 push → Reopen" 처럼 새 head 를 리뷰해야 하는데 oldrev 가 없는 경우가 있다.
     * 그래서 update 는 모두 큐에 넣고, "이 커밋을 이미 리뷰했나"는 MrReviewBot 이 MR 댓글의 표시로 가린다.
     */
    public String skipReason() {
        if (!"merge_request".equals(objectKind) || attributes == null || project == null) {
            return "머지 요청 이벤트가 아니다";
        }
        if (!"opened".equals(attributes.state())) {
            return "열린 MR 이 아니다 (" + attributes.state() + ")";
        }
        if (!REVIEW_ACTIONS.contains(attributes.action())) {
            return "리뷰할 동작이 아니다 (" + attributes.action() + ")";
        }
        if (attributes.draft()) {
            return "Draft MR 이다";
        }
        return null;
    }

    // ========== 같은 이벤트 가르기 ==========

    /** 같은 MR 의 같은 커밋인지 가르는 열쇠. 예: "1!2@85540632…" */
    public String key() {
        String head = attributes.lastCommit() == null ? "?" : attributes.lastCommit().id();
        return project.id() + "!" + attributes.iid() + "@" + head;
    }
}
```

### 1-4. 코드: `GitLabWebhookController`

```java
package com.brunosong.springai.gitlab;

import jakarta.annotation.PreDestroy;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/**
 * GitLab 웹훅을 받아 리뷰를 큐에 넣는다.
 *   POST /gitlab/webhook : GitLab 이 부른다. 검사 3개를 거쳐 큐에 넣고 바로 답한다
 *   GET  /gitlab/review  : 사람이 손으로 돌려 본다 (기본 dry-run)
 */
@Slf4j
@RestController
@RequestMapping("/gitlab")
public class GitLabWebhookController {

    private final MrReviewBot bot;
    private final GitLabApi api;
    private final byte[] secret;

    /** 리뷰는 한 번에 하나씩. 로컬 모델(GPU 하나)과 무료 API 한도를 지키고, 같은 저장소 폴더를 동시에 건드리지 않는다 */
    private final ExecutorService queue = Executors.newSingleThreadExecutor();

    /** 큐에 있거나 리뷰 중인 MR@커밋. 같은 이벤트가 두 번 와도 한 번만 리뷰한다 */
    private final Set<String> inFlight = ConcurrentHashMap.newKeySet();

    public GitLabWebhookController(MrReviewBot bot, GitLabApi api,
                                   @Value("${gitlab.webhook-secret}") String secret) {
        this.bot = bot;
        this.api = api;
        this.secret = secret.getBytes(StandardCharsets.UTF_8);
    }

    // ========== 웹훅 ==========

    /** GitLab 웹훅이 부르는 주소. 10초 안에 답해야 하므로 리뷰는 큐에 넣고 바로 202 를 돌려준다 */
    @PostMapping("/webhook")
    public ResponseEntity<Map<String, Object>> webhook(
            @RequestHeader(value = "X-Gitlab-Token", required = false) String token,
            @RequestHeader(value = "X-Gitlab-Event", required = false) String event,
            @RequestBody MergeRequestEvent body) {

        // 검사 1. 진짜 GitLab 이 보낸 건지
        if (!isFromGitLab(token)) {
            log.warn("[webhook] 토큰이 맞지 않는 요청을 거절했다");
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(Map.of("status", "rejected"));
        }

        // 검사 2. 리뷰할 이벤트인지 코드로 거른다 (LLM 0번)
        String skip = "Merge Request Hook".equals(event) ? body.skipReason() : "MR 이벤트가 아니다 (" + event + ")";
        if (skip != null) {
            log.info("[webhook] 건너뜀: {}", skip);
            return ignored(skip);
        }

        // 검사 3. 같은 MR@커밋이 이미 큐에 있으면 또 넣지 않는다
        String key = body.key();
        if (!inFlight.add(key)) {
            log.info("[webhook] 건너뜀: 이미 큐에 있다 ({})", key);
            return ignored("이미 큐에 있다");
        }

        // 통과 → 큐에 넣고 바로 답한다
        long projectId = body.project().id();
        long iid = body.attributes().iid();
        queue.submit(() -> reviewInBackground(key, projectId, iid));

        log.info("[webhook] 큐에 넣음: {} ({} by {})", key, body.attributes().action(), body.user().username());
        return ResponseEntity.accepted().body(Map.of("status", "queued", "key", key));
    }

    /** 웹훅에 설정한 비밀 값과 비교. 시간 차로 값을 추측하지 못하게 MessageDigest.isEqual 을 쓴다 */
    private boolean isFromGitLab(String token) {
        return token != null && MessageDigest.isEqual(secret, token.getBytes(StandardCharsets.UTF_8));
    }

    private static ResponseEntity<Map<String, Object>> ignored(String reason) {
        return ResponseEntity.ok(Map.of("status", "ignored", "reason", reason));
    }

    // ========== 큐에서 도는 리뷰 ==========

    private void reviewInBackground(String key, long projectId, long iid) {
        try {
            MrReviewBot.Result r = bot.review(projectId, iid, false);
            log.info("[webhook] {} → {} {}", key, r.status(), r.reason() == null ? "" : r.reason());
        } catch (Exception e) {
            log.error("[webhook] {} 리뷰 실패", key, e);
            tellFailure(projectId, iid, e);
        } finally {
            inFlight.remove(key);   // 끝나면(실패해도) 같은 커밋을 다시 받을 수 있게
        }
    }

    /** 실패도 MR 에 알린다. 안 그러면 작성자는 봇이 리뷰 중인지 죽었는지 모른다 */
    private void tellFailure(long projectId, long iid, Exception e) {
        String why = rootCause(e).getClass().getSimpleName();
        try {
            api.comment(projectId, iid, "🤖 AI 리뷰를 하지 못했습니다 (`" + why + "`). 서버 로그를 확인해 주세요.");
        } catch (Exception ignored) {
            // 댓글마저 실패하면 로그만 남는다
        }
    }

    private static Throwable rootCause(Throwable t) {
        while (t.getCause() != null) t = t.getCause();
        return t;
    }

    // ========== 손으로 돌려 보기 ==========

    /** 웹훅 없이 손으로 돌려 보기. 기본은 dry-run(GitLab 에 아무것도 안 쓴다), 끝날 때까지 기다린다 */
    @GetMapping("/review")
    public MrReviewBot.Result review(@RequestParam long project, @RequestParam long mr,
                                     @RequestParam(defaultValue = "true") boolean dryRun) {
        return bot.review(project, mr, dryRun);
    }

    @PreDestroy
    void shutdown() {
        queue.shutdownNow();
    }
}
```

### 1-5. 코드 읽기

| 코드 | 하는 일 | 왜 |
| --- | --- | --- |
| `isFromGitLab()` (`MessageDigest.isEqual`) | 비밀 토큰 비교 | `equals`는 첫 글자가 다르면 바로 끝납니다. 응답 시간 차이로 한 글자씩 맞혀 볼 수 있습니다(타이밍 공격). `isEqual`은 항상 끝까지 비교합니다 |
| `skipReason()` | 리뷰할지 결정 | 규칙이 분명한 일은 코드로. 테스트하기도 쉽습니다(실습 4-6) |
| `queue.submit(reviewInBackground)` 후 바로 `202` | 리뷰는 나중에 | GitLab은 웹훅 응답을 **10초** 기다립니다. 리뷰는 1분이 넘습니다. 늦게 답하면 GitLab이 실패로 기록하고, 계속 실패하면 **웹훅을 자동으로 꺼 버립니다** |
| `newSingleThreadExecutor()` | 한 번에 하나씩 | 로컬 모델은 GPU 하나로 돌아갑니다. 동시에 셋을 돌려도 빨라지지 않습니다. Gemini 무료 한도도 지킵니다 |
| `inFlight` | 큐 중복 막기 | 리뷰 중에 같은 이벤트가 또 오면(재전송) 큐에 또 넣지 않습니다. 리뷰가 끝나면(실패해도) `finally`에서 뺍니다 |
| `tellFailure` | 실패를 MR에 알림 | 봇이 조용히 죽으면 사람들은 "리뷰가 오나?" 하고 기다립니다. 예외 메시지 전체는 내부 정보가 섞일 수 있어 **클래스 이름만** 씁니다 |
| `/gitlab/review?dryRun=true` | 손으로 돌리기 | 웹훅 없이 같은 코드를 동기로 돌립니다. GitLab에 아무것도 안 쓰므로 MR을 더럽히지 않고 시험할 수 있습니다 |

> [!note] 웹훅 본문을 얼마나 믿나
> 토큰이 맞으면 GitLab이 보낸 것입니다. 그래도 봇은 본문에서 **프로젝트 id, MR 번호, 커밋 id만** 씁니다. MR 상태와 커밋 범위(`diff_refs`)는 실습 3에서 **API로 다시 읽습니다.** 큐에서 기다리는 동안 MR이 닫혔거나 커밋이 또 올라왔을 수 있기 때문입니다.

### 1-6. 실행

봇을 띄우고(`./gradlew bootRun --args='--spring.profiles.active=local'`), 토큰을 틀리게 보내 봅니다.

```bash
curl -s -X POST localhost:8080/gitlab/webhook \
     -H "Content-Type: application/json" \
     -H "X-Gitlab-Event: Merge Request Hook" \
     -H "X-Gitlab-Token: wrong" \
     -d '{"object_kind":"merge_request"}'
```

> [!success] 실제 응답
> ```
> {"status":"rejected"}   (HTTP 401)
> ```
> 로그: `[webhook] 토큰이 맞지 않는 요청을 거절했다`

이제 GitLab에서 **Draft MR**을 만듭니다. 제목을 `Draft: 할인 계산과 사용자별 주문 수`로, source `feature/discount` → target `main`.

> [!success] 실제 로그 (GitLab이 보낸 웹훅)
> ```
> [webhook] 건너뜀: Draft MR 이다
> ```

### 해 보기

> [!example] 실험 1: 웹훅 기록 보기
> `demo-shop` → **Settings → Webhooks → Edit → Recent events**. GitLab이 보낸 본문, 헤더, 봇의 응답과 걸린 시간이 다 남아 있습니다. 봇을 고칠 때 이 화면의 **Resend request**로 같은 이벤트를 다시 보낼 수 있습니다.

> [!example] 실험 2: 10초 넘기기
> `webhook()`에서 큐에 넣지 말고 `bot.review(...)`를 바로 불러 봅니다. MR을 만들면 GitLab 웹훅 기록에 무엇이 남나요? (원래대로 돌려 놓습니다)

---

## 실습 2: MR 받아 오기

### 2-1. 생각: 14장 도구에 무엇을 넘겨야 하나

14장 `ReviewTools`는 **로컬 저장소 폴더와 커밋 두 개**를 받습니다.

```java
new ReviewTools(Path repo, String from, String to)
```

봇 서버에는 `demo-shop` 저장소가 없습니다. 방법은 둘입니다.

| | ① GitLab API로 diff, 파일 읽기 | ② 봇 서버로 커밋을 받아 오기 (`git fetch`) |
| --- | --- | --- |
| 리뷰 도구 | 4개를 API 호출로 **새로 만듭니다** | 14장 것을 **그대로** |
| 코드 검색 (`searchCode`) | 검색 API는 설정에 따라 안 되기도 합니다 | `git grep` 그대로 |
| 검증기 | 새로 만듭니다 | 14장 것을 그대로 |
| 디스크 | 안 씀 | 저장소 크기만큼 |

이 장은 ②를 고릅니다. 리뷰 로직은 14장에서 이미 검증했습니다. 바뀌는 것은 **"리뷰할 코드가 어디서 오나"** 뿐입니다.

필요한 것은 세 가지입니다.

| 필요한 것 | 어디서 |
| --- | --- |
| MR의 커밋 범위 `base_sha..head_sha` | API `GET /projects/:id/merge_requests/:iid` 의 `diff_refs` |
| 저장소 주소 | 설정한 `gitlab.url` + API `GET /projects/:id` 의 `path_with_namespace` + `.git` |
| 커밋 자체 | `git fetch`. MR 커밋은 `refs/merge-requests/:iid/head`, 대상 브랜치는 `refs/heads/main` |

> [!warning] `http_url_to_repo`를 그대로 쓰면 안 되는 이유
> API에는 `http_url_to_repo`(예: `http://gitlab.local/그룹/프로젝트.git`)도 있습니다. 하지만 이 주소는 GitLab 설정의 `external_url`로 만들어집니다. 그래서 봇 서버에서는 안 닿을 수 있습니다. 실제로 `external_url`이 `http://gitlab.local`(포트 80)이고 GitLab은 `8090`에 떠 있었습니다. 이 주소를 쓴 봇은 `IllegalStateException`으로 실패했습니다. 봇이 이미 API로 부르고 있는 `gitlab.url`로 주소를 직접 만들면 항상 닿습니다.

> [!tip] `refs/merge-requests/:iid/head`
> GitLab은 MR마다 이 ref를 만들어 둡니다. MR이 **다른 사람의 포크**에서 왔어도 대상 프로젝트에서 이 ref로 받을 수 있습니다. 소스 브랜치 이름으로 받으면 포크 MR에서는 실패합니다.

### 2-2. 코드: `GitLabApi`

```java
package com.brunosong.springai.gitlab;

import com.fasterxml.jackson.annotation.JsonProperty;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.ResponseEntity;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.RestClientResponseException;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

/**
 * 봇이 쓰는 GitLab REST API 5개만 감싼다.
 *   읽기 : project, mergeRequest, notes
 *   쓰기 : comment(요약 댓글), commentOnLine(줄 댓글)
 * 토큰은 PRIVATE-TOKEN 헤더로 보낸다 (application-local.yaml 의 gitlab.token).
 */
@Slf4j
@Component
public class GitLabApi {

    // ========== GitLab 응답 중 봇이 쓰는 칸만 ==========

    /** 프로젝트. path 는 "그룹/프로젝트". git fetch 주소를 만들 때 쓴다 */
    public record Project(long id, @JsonProperty("path_with_namespace") String path) {}

    /** MR. diffRefs 가 리뷰할 범위(base..head)다 */
    public record MergeRequest(
            long iid,
            String title,
            String state,                                       // opened, closed, merged
            @JsonProperty("target_branch") String targetBranch,
            @JsonProperty("web_url") String webUrl,
            @JsonProperty("diff_refs") DiffRefs diffRefs) {}

    /** MR 의 세 커밋. 줄 댓글을 달 때 세 개 다 필요하다 */
    public record DiffRefs(
            @JsonProperty("base_sha") String baseSha,          // MR 브랜치가 갈라진 지점
            @JsonProperty("start_sha") String startSha,        // 지금 target 브랜치 끝
            @JsonProperty("head_sha") String headSha) {}       // MR 의 마지막 커밋

    /** MR 에 달린 댓글 하나. system 은 "커밋을 추가했다" 같은 GitLab 자동 기록 */
    public record Note(long id, String body, boolean system) {}

    // ========== 준비 ==========

    private final RestClient http;

    public GitLabApi(RestClient.Builder builder,
                     @Value("${gitlab.url}") String url,
                     @Value("${gitlab.token}") String token) {
        this.http = builder.baseUrl(url + "/api/v4")
                .defaultHeader("PRIVATE-TOKEN", token)
                .build();
    }

    // ========== 읽기 ==========

    public Project project(long projectId) {
        return http.get()
                .uri("/projects/{id}", projectId)
                .retrieve()
                .body(Project.class);
    }

    public MergeRequest mergeRequest(long projectId, long iid) {
        return http.get()
                .uri("/projects/{id}/merge_requests/{iid}", projectId, iid)
                .retrieve()
                .body(MergeRequest.class);
    }

    /** MR 의 댓글 전부 (줄 댓글 포함). 한 번에 100개씩, 다음 페이지가 없을 때까지 모은다 */
    public List<Note> notes(long projectId, long iid) {
        List<Note> all = new ArrayList<>();
        int page = 1;
        while (true) {
            ResponseEntity<List<Note>> res = http.get()
                    .uri("/projects/{id}/merge_requests/{iid}/notes?per_page=100&page={page}", projectId, iid, page)
                    .retrieve()
                    .toEntity(new ParameterizedTypeReference<>() {});
            if (res.getBody() != null) all.addAll(res.getBody());

            String next = res.getHeaders().getFirst("X-Next-Page");   // 마지막 페이지면 비어 있다
            if (next == null || next.isBlank()) return all;
            page++;
        }
    }

    // ========== 쓰기 ==========

    /** MR 전체에 다는 일반 댓글 */
    public void comment(long projectId, long iid, String body) {
        http.post()
                .uri("/projects/{id}/merge_requests/{iid}/notes", projectId, iid)
                .body(Map.of("body", body))
                .retrieve()
                .toBodilessEntity();
    }

    /**
     * 바뀐 줄에 다는 줄 댓글. 성공하면 true.
     * diff 에 없는 줄을 주면 GitLab 이 400 을 돌려준다 → false (봇 전체를 멈추지 않는다)
     */
    public boolean commentOnLine(long projectId, long iid, DiffRefs refs, String file, int newLine, String body) {
        try {
            http.post()
                    .uri("/projects/{id}/merge_requests/{iid}/discussions", projectId, iid)
                    .body(Map.of("body", body, "position", position(refs, file, newLine)))
                    .retrieve()
                    .toBodilessEntity();
            return true;
        } catch (RestClientResponseException e) {
            log.warn("[gitlab] 줄 댓글 실패 {}:{} → {} {}", file, newLine, e.getStatusCode(), e.getResponseBodyAsString());
            return false;
        }
    }

    /** 줄 댓글의 자리: "이 MR(세 커밋)의 이 파일, 바뀐 뒤 몇 번째 줄" */
    private static Map<String, Object> position(DiffRefs refs, String file, int newLine) {
        return Map.of(
                "position_type", "text",
                "base_sha", refs.baseSha(),
                "start_sha", refs.startSha(),
                "head_sha", refs.headSha(),
                "old_path", file,
                "new_path", file,
                "new_line", newLine);
    }
}
```

| API | 쓰는 곳 |
| --- | --- |
| `GET /projects/:id` | 저장소 주소 (`RepoMirror`) |
| `GET /projects/:id/merge_requests/:iid` | MR 상태, `diff_refs`, 대상 브랜치 |
| `GET …/merge_requests/:iid/notes` | 이미 단 댓글 확인 (중복 막기) |
| `POST …/merge_requests/:iid/notes` | 요약 댓글 |
| `POST …/merge_requests/:iid/discussions` + `position` | 줄 댓글 |

> [!note] 줄 댓글의 `position`
> `new_line`만 주면 **새로 추가된 줄**에 달립니다. 바뀌지 않은 문맥 줄에 달려면 `old_line`도 같이 줘야 하고, diff에 아예 안 나오는 줄에는 달 수 없습니다(400). 14장 검증기가 `OK`로 판정한 지적은 **"이번에 추가된 줄"** 이므로 `new_line`만으로 달립니다. 검증기가 여기서 다시 쓸모 있습니다.

### 2-3. 코드: `RepoMirror`

```java
package com.brunosong.springai.gitlab;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Base64;
import java.util.List;
import java.util.Map;
import java.util.concurrent.TimeUnit;

/**
 * MR 의 커밋을 봇 서버의 로컬 저장소(bare)로 받아 온다.
 * 받아 온 폴더를 14장 ReviewTools 에 그대로 넘긴다 → 리뷰 도구는 한 줄도 안 바꾼다.
 */
@Component
public class RepoMirror {

    /** git 명령 하나가 이보다 오래 걸리면 끊는다 */
    private static final long GIT_TIMEOUT_MINUTES = 2;

    private final Path workdir;
    private final String gitlabUrl;
    private final String token;

    public RepoMirror(@Value("${gitlab.workdir:build/gitlab-repos}") String workdir,
                      @Value("${gitlab.url}") String gitlabUrl,
                      @Value("${gitlab.token}") String token) {
        this.workdir = Path.of(workdir).toAbsolutePath().normalize();
        this.gitlabUrl = gitlabUrl;
        this.token = token;
    }

    // ========== 큰 흐름 ==========

    /**
     * MR 의 커밋을 받아 와서 그 폴더를 돌려준다. 프로젝트마다 폴더 하나를 계속 쓴다.
     *   refs/merge-requests/{iid}/head : GitLab 이 MR 마다 만들어 두는 ref (포크에서 온 MR 도 된다)
     *   target 브랜치                   : base_sha 가 여기에 있다
     */
    public Path fetch(GitLabApi.Project project, GitLabApi.MergeRequest mr) {
        Path dir = prepareRepo(project.id());

        git(dir, "fetch", "--quiet", "--no-tags", repoUrl(project),
                "+refs/merge-requests/" + mr.iid() + "/head:refs/mr/" + mr.iid(),
                "+refs/heads/" + mr.targetBranch() + ":refs/target/" + mr.targetBranch());

        // 받아 온 것에 리뷰할 두 커밋이 실제로 있는지 확인 (없으면 git 이 실패 → 예외)
        git(dir, "cat-file", "-e", mr.diffRefs().baseSha() + "^{commit}");
        git(dir, "cat-file", "-e", mr.diffRefs().headSha() + "^{commit}");
        return dir;
    }

    /**
     * git fetch 할 주소. API 의 http_url_to_repo 를 쓰지 않고 설정한 gitlab.url 로 직접 만든다.
     *   - http_url_to_repo 는 GitLab 의 external_url 기준이라 봇 서버에서 안 닿을 수 있다 (예: http://gitlab.local)
     *   - 토큰은 항상 설정한 GitLab 으로만 간다. 다른 서버로 새 나갈 길이 없다
     */
    private String repoUrl(GitLabApi.Project project) {
        return gitlabUrl + "/" + project.path() + ".git";
    }

    /** 프로젝트 폴더. 처음이면 빈 bare 저장소를 만든다 */
    private Path prepareRepo(long projectId) {
        Path dir = workdir.resolve("project-" + projectId);
        if (Files.exists(dir.resolve("HEAD"))) return dir;
        try {
            Files.createDirectories(dir);
        } catch (IOException e) {
            throw new IllegalStateException(e);
        }
        git(dir, "init", "--bare", "--quiet");
        return dir;
    }

    // ========== git 실행 ==========

    /** git 명령을 실행한다. 실패하거나 시간이 넘으면 예외 */
    private void git(Path dir, String... args) {
        List<String> cmd = new ArrayList<>();
        cmd.add("git");
        cmd.addAll(List.of(args));

        ProcessBuilder pb = new ProcessBuilder(cmd)
                .directory(dir.toFile())
                .redirectErrorStream(true);
        pb.environment().putAll(authEnv());

        Path output = null;
        try {
            // 출력은 임시 파일로 받는다. 파이프로 읽으면 프로세스가 끝날 때까지 막혀서 아래 시간 제한이 듣지 않는다
            output = Files.createTempFile("git-", ".log");
            pb.redirectOutput(output.toFile());

            Process p = pb.start();
            if (!p.waitFor(GIT_TIMEOUT_MINUTES, TimeUnit.MINUTES)) {
                p.destroyForcibly();
                throw new IllegalStateException("git " + args[0] + " 시간 초과");
            }
            if (p.exitValue() != 0) {
                throw new IllegalStateException("git " + args[0] + " 실패: " + Files.readString(output).strip());
            }
        } catch (IOException e) {
            throw new IllegalStateException(e);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(e);
        } finally {
            if (output != null) output.toFile().delete();
        }
    }

    /**
     * 토큰을 넣는 환경 변수 (git 2.31+).
     * 명령줄(다른 사용자도 볼 수 있다)이나 .git/config(디스크에 남는다)에 넣지 않고, 이번 실행에만 http 헤더를 붙인다.
     */
    private Map<String, String> authEnv() {
        String basic = Base64.getEncoder().encodeToString(("oauth2:" + token).getBytes(StandardCharsets.UTF_8));
        return Map.of(
                "GIT_CONFIG_COUNT", "1",
                "GIT_CONFIG_KEY_0", "http.extraHeader",
                "GIT_CONFIG_VALUE_0", "Authorization: Basic " + basic,
                "GIT_TERMINAL_PROMPT", "0");   // 인증 실패 시 비밀번호를 물으며 멈추지 않게
    }
}
```

### 2-4. 코드 읽기: 토큰 지키기

봇 토큰은 **저장소를 읽고 댓글을 쓸 수 있는 열쇠**입니다. 이 클래스의 절반은 이 열쇠를 지키는 코드입니다.

| 위험 | 막는 코드 |
| --- | --- |
| 공격자가 웹훅 본문의 저장소 주소를 자기 서버로 바꿔서 **토큰을 받아 갑니다** | 주소를 웹훅 본문에서 가져오지 않습니다. **설정한 `gitlab.url`로 직접 만듭니다** (`repoUrl()`). 토큰은 언제나 설정한 GitLab으로만 갑니다 |
| `git fetch http://oauth2:토큰@…`: 명령줄에 토큰이 보입니다 | 같은 PC의 다른 사용자가 프로세스 목록(`ps`, 작업 관리자)으로 볼 수 있습니다. **환경 변수** `GIT_CONFIG_*`로 헤더를 넘깁니다 (`authEnv()`) |
| `git remote add origin http://oauth2:토큰@…`: 디스크에 남습니다 | `.git/config`에 저장됩니다. 원격을 등록하지 않고 fetch할 때마다 주소를 줍니다 |
| 토큰이 틀리면 git이 비밀번호를 물으며 **영원히 멈춥니다** | `GIT_TERMINAL_PROMPT=0` + 2분 시간 제한 (`GIT_TIMEOUT_MINUTES`) |

> [!note] `oauth2:토큰`
> GitLab은 git HTTP 인증에서 사용자 이름을 보지 않고 비밀번호 자리의 토큰만 봅니다. 관례로 `oauth2`를 씁니다. `PRIVATE-TOKEN` 헤더는 **API에서만** 되고 git에서는 안 됩니다(실제로 해 보면 `could not read Username`으로 실패합니다).

### 2-5. 생각: 봇은 코드를 어떻게 보나 (git 호출 정리)

웹훅에는 코드가 없습니다. "프로젝트 1의 MR `!2`에 새 커밋이 올라왔다"는 **알림**뿐입니다. 그럼 봇은 바뀐 파일을 어떻게 비교해서 보나요?

**답: 봇이 저장소를 봇 서버로 받아 온 뒤, Java에서 `git` 명령을 직접 실행해서 그 결과를 읽습니다.**

```mermaid
flowchart LR
    W["웹훅<br>프로젝트 1, MR !2"] --> A["① GitLab API<br>diff_refs<br>base_sha, head_sha"]
    A --> F["② RepoMirror<br>git fetch<br>→ build/gitlab-repos/project-1/"]
    F --> T["③ ReviewTools<br>git diff, show, grep"]
    T --> M["모델<br>도구 결과만 읽는다"]
```

> [!important] 모델은 저장소를 직접 보지 않습니다
> 모델이 `readDiff("OrderService.java")`를 부르면, 봇이 `git diff base..head -- OrderService.java`를 실행하고 **그 출력 글자**를 모델에게 돌려줍니다. 모델이 볼 수 있는 것은 봇이 git으로 꺼내 준 것뿐입니다.

#### Java에서 git을 부른다는 것

"git을 호출한다"는 말은 **터미널에서 `git diff …`를 치는 것과 똑같은 일을 Java 프로그램이 대신 하는 것**입니다. 라이브러리가 아니라 PC에 설치된 `git.exe`(리눅스면 `/usr/bin/git`)를 **별도 프로세스로 실행**하고, 그 프로세스가 화면에 찍는 글자를 받아 옵니다.

```java
// RepoMirror.git() 을 줄인 것
ProcessBuilder pb = new ProcessBuilder("git", "fetch", "--quiet", …)   // 실행할 명령과 인자
        .directory(dir.toFile())                                     // 어느 폴더에서 (cd 와 같다)
        .redirectErrorStream(true);                                  // 오류 출력도 같이 받는다
pb.environment().putAll(authEnv());                                  // 이 실행에만 쓸 환경 변수
Process p = pb.start();                                              // git 실행
p.waitFor(2, TimeUnit.MINUTES);                                      // 끝날 때까지 기다림
p.exitValue();                                                       // 0 이면 성공, 아니면 실패
```

| 개념 | 뜻 | 봇에서 |
| --- | --- | --- |
| **프로세스** | 실행 중인 프로그램 하나. git도 실행하면 프로세스가 하나 생깁니다 | 명령 하나마다 git 프로세스가 하나 떴다가 끝납니다 |
| **작업 폴더** (`directory`) | 명령을 어느 폴더에서 실행하나. 터미널의 `cd` | `build/gitlab-repos/project-1` |
| **출력** (stdout) | 프로그램이 화면에 찍는 글자 | `RepoMirror`는 임시 파일로, `ReviewTools`는 문자열로 받습니다 |
| **종료 코드** (exit code) | 프로그램이 끝나며 돌려주는 숫자. `0`이 성공 | `0`이 아니면 `IllegalStateException` |
| **환경 변수** | 실행할 때 프로그램에 넘기는 이름=값 | 토큰을 담은 `GIT_CONFIG_*` (2-4) |

> [!note] 왜 라이브러리(JGit)가 아니라 git 명령인가
> Java로 git을 다루는 JGit 같은 라이브러리도 있습니다. 이 장은 **터미널에서 똑같이 쳐 볼 수 있다**는 점 때문에 명령을 씁니다. 봇이 이상하면 같은 명령을 직접 쳐서 결과를 비교해 봅니다. 대신 서버에 git이 설치되어 있어야 하고(2.31 이상), 프로세스를 띄우는 비용이 듭니다.

#### 받아 오기: `RepoMirror`가 부르는 git

| 순서 | 명령 | 뜻 |
| --- | --- | --- |
| 처음 한 번 | `git init --bare` | 빈 저장소를 만듭니다. `--bare`는 **작업 폴더 없이** git 데이터만 두는 저장소 |
| 매번 | `git fetch --no-tags <주소> +A:B +C:D` | 아래 설명 |
| 매번 | `git cat-file -e <sha>^{commit}` | 그 커밋이 저장소에 **있는지** 확인합니다. 있으면 종료 코드 `0`, 없으면 `128` |

`fetch` 명령을 풀어 보면:

```
git fetch --quiet --no-tags http://localhost:8090/root/demo-shop.git \
  +refs/merge-requests/2/head:refs/mr/2 \
  +refs/heads/main:refs/target/main
```

| 부분 | 뜻 |
| --- | --- |
| `http://…/demo-shop.git` | 받아 올 저장소. 원격을 등록(`git remote add`)하지 않고 매번 주소를 줍니다. 등록하면 `config` 파일에 남기 때문입니다 |
| `--no-tags` | 태그는 받지 않습니다. 필요 없는 것을 줄입니다 |
| `A:B` (refspec) | "GitLab의 `A`를 내 저장소의 `B`라는 이름으로 받아라" |
| 앞의 `+` | 상대가 강제 push로 히스토리를 바꿨어도 덮어씁니다. MR 브랜치는 rebase, amend가 흔합니다 |
| `refs/merge-requests/2/head` | GitLab이 MR마다 만들어 두는 ref. MR의 마지막 커밋을 가리킵니다 (포크 MR도 됩니다) |
| `refs/heads/main` | 대상 브랜치. `base_sha`가 여기 있습니다 |

> [!success] 실제 결과: 받아 온 저장소
> ```
> $ ls build/gitlab-repos/project-1
> FETCH_HEAD  HEAD  config  description  hooks  info  objects  refs
>
> $ git for-each-ref --format='%(refname)'
> refs/mr/1
> refs/mr/2
> refs/target/main
>
> $ git cat-file -e 85540632…^{commit}; echo $?
> 0
> $ git cat-file -e 0000000000000000000000000000000000000000^{commit}; echo $?
> fatal: Not a valid object name 0000000000000000000000000000000000000000^{commit}
> 128
> ```
> 폴더에 `.java` 파일은 하나도 없습니다. 그래도 아래처럼 파일 내용을 꺼낼 수 있습니다.

#### "정보만 받은 거 아닌가?": fetch와 clone

**아닙니다. 파일 내용까지 다 받습니다.** 다만 우리가 보는 `.java` 모양으로 펼쳐 두지 않고, git 내부 형식(압축된 객체)으로 `objects/` 안에 넣어 둘 뿐입니다.

`git clone`은 사실 명령 네 개를 합친 것입니다.

```
git clone URL
 = git init                ① 빈 저장소 만들기
 + git remote add origin   ② 주소 등록
 + git fetch origin        ③ 커밋과 파일 내용 내려받기   ← 데이터를 받는 건 여기뿐
 + git checkout main       ④ 작업 폴더에 파일 펼치기
```

| | ① init | ② remote add | ③ fetch | ④ checkout |
| --- | --- | --- | --- | --- |
| `git clone` | O | O | O | O |
| 봇 | O (`--bare`, 처음 한 번) | **X**. 토큰이 든 주소를 디스크에 남기지 않습니다 | O (매번) | **X**. 펼치지 않고 `git show`로 꺼냅니다 |

| | 보통 clone | 봇 (bare) |
| --- | --- | --- |
| `.git/objects` (모든 커밋, 파일 내용, 압축) | 있음 | 있음 ← 폴더의 전부 |
| 작업 폴더 (`src/…/Foo.java`) | 있음 | **없음** |

> [!tip] fetch가 "정보 업데이트"처럼 느껴지는 이유
> 이미 clone한 저장소에서는 데이터가 거의 다 있어서 fetch는 **새 커밋만** 받습니다. 또 fetch는 작업 폴더를 건드리지 않습니다(바꾸는 건 `merge`, `pull`). 그래서 가볍게 느껴질 뿐, 하는 일은 "없는 객체를 내려받고 ref를 옮기는 것"입니다. 봇도 **처음 fetch는 clone만큼**(실제 업무 저장소에서 15MB) 받고, 두 번째부터는 push로 늘어난 커밋만 받습니다.

#### 읽기: `ReviewTools`가 부르는 git (14장 그대로)

모든 명령은 `git -c core.quotepath=false …`로 실행합니다. 이 옵션이 없으면 한글 파일 이름이 `"\355\225\234…"`처럼 찍힙니다.

| 모델이 부르는 도구 | 실제 git 명령 | 뜻 |
| --- | --- | --- |
| `listChangedFiles()` | `git diff --numstat base..head` | 두 커밋 사이에 바뀐 파일과 추가/삭제 줄 수 |
| `readDiff(file)` | `git diff base..head -- file` | 그 파일의 바뀐 부분. `--` 뒤는 "여기부터 파일 경로"라는 뜻 |
| `readFile(file, from, to)` | `git show head:file` | **head 커밋 시점**의 파일 전체를 꺼냅니다. 작업 폴더가 없어도 됩니다 |
| `searchCode(keyword)` | `git grep -n -I -F -e keyword head -- '*.java'` | head 커밋의 Java 파일 전체에서 글자를 찾습니다 |
| (검증기) `FindingChecker` | `git diff -U0 base..head` | 앞뒤 맥락 없이 바뀐 줄만. "지적한 줄이 정말 바뀐 줄인가"를 가립니다 |

| 표기 | 뜻 |
| --- | --- |
| `base..head` | "base에는 없고 head에는 있는 것" = 이 MR이 바꾼 것 |
| `head:file` | "head 커밋 시점의 이 파일" |
| `grep -I -F -e` | 바이너리 제외(`-I`), 정규식 아닌 글자 그대로(`-F`), 뒤의 값이 `-`로 시작해도 옵션이 아님(`-e`) |

> [!success] 실제 결과: 같은 명령을 직접 쳐 보면
> ```
> $ git diff --numstat 2034e4d2..85540632
> 25	1	src/main/java/shop/OrderService.java
>
> $ git show 85540632:src/main/java/shop/OrderService.java | head -3
> package shop;
>
> import java.sql.Connection;
>
> $ git grep -n -I -F -e executeQuery 85540632 -- '*.java'
> 85540632…:src/main/java/shop/OrderService.java:34:            try (ResultSet rs = st.executeQuery()) {
> ```
> 이 글자들이 (줄 번호 등을 붙여서) 그대로 모델에게 갑니다.

> [!note] bare 저장소에서도 14장 도구가 되는 이유
> 위 명령은 모두 **커밋만으로** 동작합니다. 14장 도구가 처음부터 "지금 폴더의 파일"이 아니라 "커밋 시점의 파일"을 읽도록 만들어져 있어서, 작업 폴더가 없어도 한 줄도 안 고치고 그대로 됩니다.

> [!question] GitLab API로 diff만 받으면 안 되나요?
> API에도 MR diff가 있습니다. 하지만 바뀐 부분만 줍니다. `readFile`(앞뒤 맥락), `searchCode`(다른 파일에서 쓰는 곳), 검증기의 "인용한 코드가 그 줄에 있나"는 **저장소가 있어야** 됩니다. 대신 봇 서버에 디스크와 git이 필요하고, 토큰을 지켜야 합니다(2-4).

### 해 보기

> [!example] 실험: 받아 온 것 보기
> 실습 3까지 한 번 돌린 뒤 `build/gitlab-repos/project-1`에서 `git log --oneline --all`, `git for-each-ref`를 봅니다. 어떤 ref가 생겼나요? 파일은 어디 있나요?

---

## 실습 3: 리뷰하고 댓글 달기

### 3-1. 생각: 그냥 다 달면 안 되나

처음에는 검증을 통과한 지적(`OK`)을 **전부** 줄 댓글로 달았습니다. 같은 MR을 Ollama로 리뷰한 **실제 결과**입니다.

| 줄 | 지적 | 문제 |
| --- | --- | --- |
| 12 | `[MEDIUM · 성능]` Connection 객체는 생명주기를 갖는 자원이므로 … 명확한 정책이 필요 | 취향 |
| 14 | `[MEDIUM · 성능]` Connection을 서비스 생성자에 직접 주입받는 것은 … DAO 계층이 더 적절 | 취향 |
| 25 | `[MEDIUM · 버그]` order가 null이면 NPE | 진짜 |
| 33 | `[HIGH · 보안]` SQL Injection | 진짜 |
| 32 | `[HIGH · 성능]` try-with-resources로 닫아야 | 진짜 |
| 33 | `[HIGH · 성능]` SQL Injection (**같은 줄, 같은 말**) | 중복 |
| 35 | `[HIGH · 성능]` try-with-resources로 닫아야 (**32줄과 같은 말**) | 중복 |

요약 댓글에는 지적이 6개 더 붙었습니다. 그중 LOW 5개는 `import java.sql.ResultSet;` 같은 줄마다 "JDBC 관련 패키지 임포트가 과도합니다" 같은 말이었고, 나머지 하나는 줄 번호가 1줄 어긋난 MEDIUM이었습니다.

줄 댓글 7개 + 요약 6개. 진짜는 3개입니다. 이런 봇이 달린 MR에서 사람들은 **봇 댓글을 아예 안 읽게 됩니다.** 진짜 SQL 주입 지적도 같이 묻힙니다.

**모델에게 "덜 말해라"고 부탁하는 것만으로는 부족합니다.** 무엇을 어디에 달지는 코드가 정합니다.

```mermaid
flowchart TD
    A["14장 검증 결과 (Checked)"] --> B{status}
    B -- "NOT_CHANGED / NOT_FOUND" --> X["버림<br>(개수만 요약에)"]
    B -- "OK / LINE_SHIFTED" --> C{severity}
    C -- LOW --> L["생략<br>(개수만 요약에)"]
    C -- "HIGH / MEDIUM" --> D["같은 줄은 하나만<br>심각한 순 정렬"]
    D --> E{LINE_SHIFTED?}
    E -- 예 --> S["요약 댓글에<br>(자리가 불확실)"]
    E -- 아니 --> F{이미 단 댓글?}
    F -- 예 --> N["건너뜀"]
    F -- 아니 --> G{"줄 댓글 5개 넘음?"}
    G -- 예 --> S
    G -- 아니 --> H["줄 댓글"]
    H -- "GitLab 400" --> S
```

| 규칙 | 이유 |
| --- | --- |
| `NOT_CHANGED`, `NOT_FOUND`는 버립니다 | 이번 MR과 상관없거나 없는 코드입니다. 개수만 알려서 "봇이 뭔가 걸렀다"는 건 보이게 합니다 |
| LOW는 개수만 | 사소한 지적은 사람이 하면 되고, 봇이 하면 잡음입니다 |
| 같은 줄은 가장 심각한 하나만 | 위 33줄처럼 같은 말을 두 번 하지 않습니다 (14장 `merge`와 같은 생각) |
| `LINE_SHIFTED`는 줄에 달지 않습니다 | 엉뚱한 줄에 달린 댓글은 안 다는 것보다 나쁩니다 |
| 줄 댓글은 **최대 5개**, 심각한 것부터 | 넘는 것은 요약으로. 다 볼 사람은 요약을 봅니다 |
| 이미 단 댓글은 다시 안 답니다 | 새 커밋이 올라와 다시 리뷰할 때, 고치지 않은 같은 문제를 또 달지 않습니다 |

그리고 지시문에도 한 줄을 덧붙입니다. 14장 `CodeReviewer.investigate(client, tools, focus)`의 `focus` 자리를 그대로 씁니다.

```
실제로 문제가 되는 버그·보안·자원 누수만 지적한다. 설계 취향, import 정리, 이름 짓기 같은 것은 쓰지 않는다.
```

### 3-2. 생각: 같은 댓글을 두 번 달지 않으려면

봇은 같은 MR을 여러 번 리뷰합니다(커밋마다). 웹훅이 재전송되기도 하고, 봇이 재시작되면 메모리(`inFlight`)도 사라집니다. **"이미 했나?"를 봇 메모리가 아니라 GitLab에 남깁니다.**

댓글 끝에 **화면에 안 보이는 HTML 주석**으로 표시를 붙입니다.

| 표시                                                      | 붙는 곳  | 뜻                                                |
| ------------------------------------------------------- | ----- | ------------------------------------------------ |
| `<!-- ai-review-summary:85540632006c… -->`              | 요약 댓글 | 이 커밋은 리뷰를 끝냈다 → 같은 커밋 웹훅이 다시 오면 **모델을 부르지 않고** 끝 |
| `<!-- ai-review:src/…/OrderService.java:74a9ef23e9 -->` | 줄 댓글  | 이 파일의 이 코드에 대한 지적은 이미 달았습니다                        |

줄 댓글 표시에는 **줄 번호를 넣지 않습니다.** 위에 코드를 몇 줄 추가하면 같은 코드가 33줄에서 40줄로 내려갑니다. 대신 **파일 + 지적한 코드**의 해시를 씁니다.

> [!tip] 봇 상태를 어디에 두나
> DB를 따로 두지 않았습니다. 봇이 한 일의 결과(댓글)가 이미 GitLab에 있으니, 거기서 읽으면 봇을 몇 번 재시작해도, 봇을 두 대 띄워도 같은 답이 나옵니다.

### 3-3. 코드: `MrReviewBot`

```java
package com.brunosong.springai.gitlab;

import com.brunosong.springai.review.CodeReviewer;
import com.brunosong.springai.review.FindingChecker;
import com.brunosong.springai.review.FindingChecker.Checked;
import com.brunosong.springai.review.FindingChecker.Finding;
import com.brunosong.springai.review.FindingChecker.Severity;
import com.brunosong.springai.review.FindingChecker.Status;
import com.brunosong.springai.review.ReviewTools;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import java.nio.charset.StandardCharsets;
import java.nio.file.Path;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HexFormat;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * MR 하나를 리뷰하고 GitLab 에 댓글로 남긴다.
 *   ① 받아 오기 : MR 정보(API) + 커밋(git fetch)
 *   ② 리뷰      : 14장 CodeReviewer / ReviewTools / FindingChecker 그대로
 *   ③ 나누기    : 지적마다 줄 댓글 / 요약 / 버림 을 정한다 (코드 규칙, LLM 0번)
 *   ④ 남기기    : 줄 댓글을 달고, 요약 댓글 하나를 단다
 */
@Slf4j
@Component
public class MrReviewBot {

    /** 한 번에 다는 줄 댓글 최대 개수. 넘는 것은 요약 댓글로 */
    static final int MAX_INLINE = 5;

    /** 14장 지시문에 덧붙이는 말. 사람들이 읽는 곳에 다는 댓글이라 취향 지적은 뺀다 */
    static final String FOCUS = "실제로 문제가 되는 버그·보안·자원 누수만 지적한다. "
            + "설계 취향, import 정리, 이름 짓기 같은 것은 쓰지 않는다.";

    // ========== 돌려주는 값 ==========

    /** 지적 하나를 어떻게 처리했나 (dry-run 에서 "왜 안 달렸나"를 보려고) */
    public record Line(String file, int line, Severity severity, String result, String message) {}

    public record Result(
            String mr,              // "프로젝트id!MR번호"
            String head,            // 리뷰한 커밋
            String status,          // REVIEWED, DRY_RUN, SKIPPED
            String reason,          // SKIPPED 일 때 이유
            long ms,
            List<String> viewed,    // 모델이 본 diff, 파일
            List<Line> lines,       // 지적마다 처리 결과
            String summary) {       // 요약 댓글 본문

        static Result skipped(String mr, String reason) {
            return new Result(mr, null, "SKIPPED", reason, 0, List.of(), List.of(), null);
        }
    }

    // ========== 준비 ==========

    private final GitLabApi api;
    private final RepoMirror mirror;
    private final ChatClient client;
    private final String modelName;
    private final CodeReviewer reviewer = new CodeReviewer(15);

    public MrReviewBot(GitLabApi api, RepoMirror mirror,
                       @Qualifier("geminiChatClient") ChatClient gemini,
                       @Qualifier("ollamaChatClient") ChatClient ollama,
                       @Value("${gitlab.model:ollama}") String model) {
        this.api = api;
        this.mirror = mirror;
        this.client = model.equals("gemini") ? gemini : ollama;
        this.modelName = model;
    }

    // ========== 큰 흐름 ==========

    /**
     * @param dryRun true 면 GitLab 에 아무것도 쓰지 않고 "쓸 내용"만 돌려준다
     */
    public Result review(long projectId, long iid, boolean dryRun) {
        long start = System.currentTimeMillis();
        String name = projectId + "!" + iid;

        // ① 받아 오기: 웹훅 본문은 "무슨 일이 있었다"는 알림으로만 쓰고, 내용은 API 로 다시 읽는다
        GitLabApi.MergeRequest mr = api.mergeRequest(projectId, iid);
        if (!"opened".equals(mr.state())) {
            return Result.skipped(name, "열린 MR 이 아니다 (" + mr.state() + ")");
        }
        GitLabApi.DiffRefs refs = mr.diffRefs();
        String head = refs.headSha();

        List<String> existing = api.notes(projectId, iid).stream().map(GitLabApi.Note::body).toList();
        if (!dryRun && containsMarker(existing, summaryMarker(head))) {
            return Result.skipped(name, "이 커밋(" + shortSha(head) + ")은 이미 리뷰했다");
        }
        Path repo = mirror.fetch(api.project(projectId), mr);

        // ② 리뷰: 14장 /review/report 와 같은 세 줄. 범위만 "MR 의 base..head" 로 바뀌었다
        ReviewTools tools = new ReviewTools(repo, refs.baseSha(), head);
        String notes = reviewer.investigate(client, tools, FOCUS);
        List<Finding> findings = reviewer.toFindings(client, notes);
        List<Checked> checked = new FindingChecker(tools).check(findings);

        // ③ 나누기: 봇이 시끄러우면 아무도 안 읽는다. 무엇을 어디에 달지는 코드가 정한다
        Triage t = triage(checked, existing);

        // ④ 남기기: 줄 댓글을 달고, GitLab 이 거절한 자리는 요약으로 돌린다
        int posted = 0;
        for (Checked c : t.inline) {
            Finding f = c.finding();
            if (dryRun) {
                posted++;
                t.note(f, "줄 댓글 (dry-run)");
            } else if (api.commentOnLine(projectId, iid, refs, f.file(), f.line(), lineComment(f))) {
                posted++;
                t.note(f, "줄 댓글");
            } else {
                t.summary.add(c);
                t.note(f, "요약에: 줄 댓글 실패");
            }
        }

        long ms = System.currentTimeMillis() - start;
        String summary = summary(head, posted, t, tools.viewed().size(), ms);
        if (!dryRun) api.comment(projectId, iid, summary);

        log.info("[bot] {} 리뷰 끝: 줄 댓글 {}, 요약 {}, LOW {}, 버림 {} ({}ms)",
                name, posted, t.summary.size(), t.low, t.dropped, ms);
        return new Result(name, head, dryRun ? "DRY_RUN" : "REVIEWED", null, ms,
                tools.viewed(), t.log, summary);
    }

    // ========== ③ 나누기: 댓글 규칙 ==========

    /** 지적을 어디에 둘지 나눈 결과 */
    static final class Triage {
        final List<Checked> inline = new ArrayList<>();    // 줄 댓글로 달 것
        final List<Checked> summary = new ArrayList<>();   // 요약 댓글에 적을 것
        int low;                                           // 개수만 알릴 LOW
        int dropped;                                       // 검증에서 버린 것
        final List<Line> log = new ArrayList<>();          // 지적마다 어떻게 처리했나

        void note(Finding f, String result) {
            log.add(new Line(f.file(), f.line(), f.severity(), result, f.message()));
        }
    }

    /**
     * 검증을 거친 지적을 줄 댓글 / 요약 / 버림 으로 나눈다. GitLab 을 부르지 않아 단위 테스트할 수 있다.
     *
     * @param existing MR 에 이미 달린 댓글 본문들 (같은 지적을 또 달지 않으려고)
     */
    static Triage triage(List<Checked> checked, List<String> existing) {
        Triage t = new Triage();

        // 규칙 1, 2: 검증에서 떨어진 지적은 버리고, LOW 는 개수만 센다
        List<Checked> worth = new ArrayList<>();
        for (Checked c : checked) {
            Finding f = c.finding();
            if (c.status() == Status.NOT_CHANGED || c.status() == Status.NOT_FOUND) {
                t.dropped++;
                t.note(f, "버림: " + c.status() + " " + c.note());
            } else if (f.severity() == Severity.LOW) {
                t.low++;
                t.note(f, "생략: LOW");
            } else {
                worth.add(c);
            }
        }

        // 규칙 3~5: 같은 줄은 하나만 남기고, 심각한 것부터 자리를 정한다
        for (Checked c : onePerLine(worth, t)) {
            Finding f = c.finding();
            if (c.status() == Status.LINE_SHIFTED) {
                t.summary.add(c);                                   // 자리가 불확실하면 줄에 달지 않는다
                t.note(f, "요약에: " + c.note());
            } else if (containsMarker(existing, lineMarker(f))) {
                t.note(f, "이미 달려 있음");                         // 새 커밋이 올라와 다시 리뷰할 때
            } else if (t.inline.size() >= MAX_INLINE) {
                t.summary.add(c);
                t.note(f, "요약에: 줄 댓글 " + MAX_INLINE + "개 초과");
            } else {
                t.inline.add(c);
            }
        }
        return t;
    }

    /** 같은 파일, 같은 줄 지적은 가장 심각한 하나만 남기고, 심각한 것부터 정렬한다 */
    static List<Checked> onePerLine(List<Checked> candidates, Triage t) {
        Map<String, Checked> byLine = new LinkedHashMap<>();
        for (Checked c : candidates) {
            String key = c.finding().file() + ":" + c.finding().line();
            Checked prev = byLine.get(key);
            if (prev == null) {
                byLine.put(key, c);
            } else if (moreSevere(c, prev)) {
                byLine.put(key, c);
                t.note(prev.finding(), "합침: 같은 줄에 더 심각한 지적");
            } else {
                t.note(c.finding(), "합침: 같은 줄에 더 심각한 지적");
            }
        }
        List<Checked> kept = new ArrayList<>(byLine.values());
        kept.sort(Comparator.comparing((Checked c) -> c.finding().severity()));   // HIGH 가 먼저 (enum 순서)
        return kept;
    }

    private static boolean moreSevere(Checked a, Checked b) {
        return a.finding().severity().compareTo(b.finding().severity()) < 0;      // HIGH < MEDIUM < LOW
    }

    // ========== ④ 댓글 문구 ==========

    static String lineComment(Finding f) {
        return """
                **[%s · %s]** %s

                <sub>🤖 AI 리뷰 — 틀릴 수 있습니다. 맞으면 👍, 틀리면 👎 를 눌러 주세요.</sub>
                %s""".formatted(f.severity(), f.category(), f.message(), lineMarker(f));
    }

    String summary(String head, int posted, Triage t, int viewed, long ms) {
        List<String> out = new ArrayList<>();
        out.add("### 🤖 AI 코드 리뷰 — `" + shortSha(head) + "`");
        out.add("");

        if (posted == 0 && t.summary.isEmpty()) {
            out.add("눈에 띄는 문제를 찾지 못했습니다.");
        } else {
            out.add("- 줄 댓글: **" + posted + "개**");
            if (!t.summary.isEmpty()) {
                out.add("- 줄에 달지 않은 지적:");
                for (Checked c : t.summary) out.add("  - " + summaryItem(c));
            }
        }
        if (t.low > 0) out.add("- 사소한 지적(LOW) " + t.low + "개는 생략했습니다.");
        if (t.dropped > 0) out.add("- 검증에서 버린 지적: " + t.dropped + "개 (바뀐 줄이 아니거나 코드에 없음)");

        out.add("");
        out.add("<sub>모델 %s · 본 diff·파일 %d개 · %d초. AI 리뷰는 틀릴 수 있습니다.</sub>"
                .formatted(modelName, viewed, ms / 1000));
        out.add(summaryMarker(head));
        return String.join("\n", out);
    }

    /** 요약 댓글의 한 줄: `파일:줄` 심각도 — 내용 (자리가 밀렸으면 그 설명) */
    private static String summaryItem(Checked c) {
        Finding f = c.finding();
        String item = "`" + f.file() + ":" + f.line() + "` " + f.severity() + " — " + f.message();
        return c.status() == Status.LINE_SHIFTED ? item + " _(" + c.note() + ")_" : item;
    }

    // ========== 같은 댓글을 두 번 달지 않기 위한 표시 (화면에는 안 보이는 HTML 주석) ==========

    static String summaryMarker(String head) {
        return "<!-- ai-review-summary:" + head + " -->";
    }

    /** 줄 번호는 커밋이 쌓이면 바뀌므로 넣지 않는다. 파일 + 지적한 코드로 같은 지적인지 가른다 */
    static String lineMarker(Finding f) {
        String code = f.code() == null ? "" : f.code().strip().replaceAll("\\s+", " ");
        return "<!-- ai-review:" + f.file() + ":" + sha1(code).substring(0, 10) + " -->";
    }

    private static boolean containsMarker(List<String> comments, String marker) {
        return comments.stream().anyMatch(body -> body.contains(marker));
    }

    private static String shortSha(String sha) {
        return sha.substring(0, 8);
    }

    private static String sha1(String s) {
        try {
            byte[] digest = MessageDigest.getInstance("SHA-1").digest(s.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(digest);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

### 3-4. 코드 읽기

| 부분 | 14장과 비교 |
| --- | --- |
| ① 받아 오기 | 14장: 사람이 `from`, `to`를 넣었습니다. 15장: **MR의 `diff_refs`** 가 `from`, `to`가 됩니다. `base_sha`는 MR 브랜치가 `main`에서 갈라진 지점이라 `base..head`가 정확히 "이 MR이 바꾼 것"입니다 |
| ② 리뷰 | **14장 실습 3 `/review/report`와 똑같은 세 줄.** `investigate` → `toFindings` → `check` |
| ③ 나누기 | 14장에 없던 부분. 댓글 규칙(3-1)을 `triage()` 한 메서드에 모았습니다. GitLab을 부르지 않아서 단위 테스트할 수 있습니다 |
| ④ 남기기 | 14장: JSON으로 돌려줬습니다. 15장: `triage()`가 고른 것만 줄 댓글로 달고, GitLab이 거절한 자리는 요약으로 돌립니다 |
| `Triage` | 나눈 결과를 담는 그릇. `inline`(줄 댓글), `summary`(요약), `low`, `dropped`(개수), `log`(처리 기록) |
| `Result.lines` (`Triage.log`) | 지적마다 **어떻게 처리했는지**(줄 댓글, 요약에, 버림, 합침, 생략) 남깁니다. dry-run에서 "왜 이 지적이 안 달렸나"를 볼 수 있습니다 |

> [!note] 14장 클래스를 고치지 않고 쓰려면
> `MrReviewBot`은 다른 패키지(`gitlab`)에 있습니다. 그래서 14장 클래스의 **`public`** 인 것만 쓸 수 있습니다. `ReviewTools` 생성자, `range()`, `viewed()`, `CodeReviewer.investigate/toFindings`, `FindingChecker.check`, 레코드들이 모두 `public`이라 그대로 됩니다. 14장 `merge()`는 패키지 전용이라 쓰지 않고, 댓글용 규칙(`onePerLine`)을 따로 만들었습니다.

### 3-5. 실행: dry-run 먼저

실습 1에서 만든 Draft MR(`!1`)을 손으로 돌려 봅니다. **GitLab에는 아무것도 쓰지 않습니다.** 프로젝트 id는 `demo-shop` 화면 제목 옆 **Project ID**에서 봅니다.

| 파라미터 | 기본값 | 넣는 값 |
| --- | --- | --- |
| `project` | (필수) | 프로젝트 id (`1`) |
| `mr` | (필수) | MR 번호 (`!1`이면 `1`) |
| `dryRun` | `true` | `false`면 실제로 댓글을 답니다 |

```bash
curl "localhost:8080/gitlab/review?project=1&mr=1"
```

> [!success] 실제 응답 (Ollama, 70초. 이때는 3-1 규칙과 `FOCUS`를 넣기 전)
> ```json
> {
>   "mr": "1!1",
>   "head": "47cf443c789ad531fad716008f33636b2b8dde25",
>   "status": "DRY_RUN",
>   "viewed": ["diff src/main/java/shop/OrderService.java"],
>   "lines": [
>     {"file": "src/main/java/shop/OrderService.java", "line": 33, "severity": "HIGH",
>      "result": "줄 댓글 (dry-run)",
>      "message": "사용자 입력값(userId)을 문자열 연결을 통해 SQL 쿼리에 직접 삽입하여 SQL Injection 취약점이 발생합니다. PreparedStatement를 사용하여 파라미터 바인딩을 해야 합니다."},
>     {"file": "src/main/java/shop/OrderService.java", "line": 32, "severity": "MEDIUM",
>      "result": "줄 댓글 (dry-run)",
>      "message": "JDBC 리소스(Statement)를 사용했으나 명시적으로 닫지 않아 리소스 누수(Resource Leak)가 발생할 수 있습니다. …"},
>     {"file": "src/main/java/shop/OrderService.java", "line": 33, "severity": "MEDIUM",
>      "result": "버림: NOT_FOUND 인용한 코드가 파일에 없다",
>      "message": "JDBC 리소스(ResultSet)를 사용했으나 명시적으로 닫지 않아 …"}
>   ],
>   "summary": "### 🤖 AI 코드 리뷰 — `47cf443c`\n\n- 줄 댓글: **2개**\n- 검증에서 버린 지적: 1개 (바뀐 줄이 아니거나 코드에 없음)\n\n<sub>모델 ollama · 본 diff·파일 1개 · 70초. …</sub>\n<!-- ai-review-summary:47cf… -->"
> }
> ```

- Draft MR이어도 손으로 돌리면 리뷰합니다. Draft 거르기는 **웹훅**에만 있습니다.
- 세 번째 지적은 모델이 코드를 잘못 옮겨 적어서 검증기가 버렸습니다. 14장 검증기가 그대로 일합니다.

### 해 보기

> [!example] 실험 1: 규칙 하나씩 빼 보기
> `triage()`에서 `onePerLine(worth, t)` 대신 `worth`를 그대로 돌리고 dry-run 해 봅니다. `lines`에 같은 줄 지적이 몇 개 나오나요?

> [!example] 실험 2: `FOCUS` 빼 보기
> `investigate(client, tools, null)`로 바꾸고 dry-run을 두세 번 돌려 봅니다. 취향 지적(설계, import)이 늘어나나요?

---

## 실습 4: 실제 GitLab으로 끝까지

### 4-1. 시나리오

| 단계 | 사람이 하는 일 | 기대하는 봇 동작 |
| --- | --- | --- |
| 1 | Draft MR을 **Ready**로 바꿉니다 | 리뷰하고 댓글 |
| 2 | 버그를 고쳐서 **push** | MR 전체를 다시 리뷰. 이미 단 댓글은 다시 안 답니다 |
| 3 | GitLab 웹훅 화면에서 **Resend** | 모델을 부르지 않고 건너뜀 |
| 4 | MR **설명**만 수정 | 모델을 부르지 않고 건너뜀 |
| 5 | MR을 **닫고**, 닫힌 동안 **push**, 다시 **Reopen** | 새 커밋을 리뷰 |

### 4-2. 1단계: Draft를 Ready로

MR 화면에서 **Mark as ready**를 누릅니다.

> [!success] 실제 로그
> ```
> [webhook] 큐에 넣음: 1!1@47cf443c… (update by root)
> [agent] 행동 → listChangedFiles({})
> [agent] 행동 → readDiff({"file":"src/main/java/shop/OrderService.java"})
> [bot] 1!1 리뷰 끝: …
> [webhook] 1!1@47cf443c… → REVIEWED
> ```

이 웹훅의 `action`은 `update`인데 `oldrev`가 없습니다. 처음 코드는 이걸 "제목만 바꾼 것"으로 보고 **건너뛰었습니다.** 그래서 `changes.draft`가 `true → false`인 경우를 따로 처리하게 고쳤습니다(`becameReady()`). 실제 본문:

```json
"changes": { "draft": { "previous": true, "current": false } }
```

> [!note] 지금 코드에는 `becameReady()`가 없습니다
> 이 땜질 뒤에 같은 종류의 구멍(닫힌 동안 push → Reopen, 4-5)이 또 나왔습니다. 그래서 결국 웹훅에서 `oldrev`로 거르는 것을 빼고, "이미 리뷰했나"를 봇이 판단하게 바꿨습니다(1-2). 지금 코드에서는 Draft → Ready가 **특별 처리 없이** 리뷰됩니다. 아직 리뷰한 적 없는 head이기 때문입니다.

> [!note] 이 단계의 결과가 3-1 표입니다
> 이 리뷰는 3-1 규칙을 넣기 **전** 코드로 돌았습니다. 줄 댓글 7개 + 요약 6개가 달렸습니다. 규칙을 넣은 뒤에는 MR을 새로 만들어(`!2`) 다시 확인했습니다.

규칙을 넣은 뒤 같은 코드로 새 MR(`!2`)을 열었을 때:

> [!success] 실제 결과 (66초)
> ```
> [webhook] 큐에 넣음: 1!2@47cf443c… (open by root)
> [bot] 1!2 리뷰 끝: 줄 댓글 2, 요약 0, LOW 0, 버림 0 (66483ms)
> ```
> 33줄 SQL 주입(HIGH), 32줄 자원 누수(HIGH), 요약 1개. (맨 위 "먼저 완성품부터 보자"의 댓글)

### 4-3. 2단계: 고쳐서 push

`countByUser`를 `PreparedStatement` + try-with-resources로 고쳐서 push합니다.

```java
    /** 사용자의 주문 수 */
    public int countByUser(String userId) throws SQLException {
        try (PreparedStatement st = connection.prepareStatement("SELECT COUNT(*) FROM orders WHERE user_id = ?")) {
            st.setString(1, userId);
            try (ResultSet rs = st.executeQuery()) {
                rs.next();
                return rs.getInt(1);
            }
        }
    }
```

> [!success] 실제 결과 (32초)
> ```
> [webhook] 큐에 넣음: 1!2@85540632… (update by root)
> [bot] 1!2 리뷰 끝: 줄 댓글 1, 요약 0, LOW 0, 버림 0 (32883ms)
> ```
> 25줄에 `[HIGH · 버그] orderId가 맵에 존재하지 않을 경우 order가 null이 되어 … NullPointerException`.

- 고친 SQL 부분에는 아무 말도 하지 않았습니다. 33줄의 예전 댓글은 코드가 바뀌어서 GitLab이 **outdated**로 표시합니다.
- 첫 리뷰 때 놓친 NPE를 이번에 잡았습니다. **같은 코드라도 리뷰할 때마다 결과가 다릅니다.** 모델 리뷰는 매번 표본 하나입니다.

#### 커밋이 여러 개면? 리뷰 범위는 항상 MR 전체

push 뒤의 리뷰도 **새 커밋만 보는 게 아닙니다.** 범위는 언제나 `diff_refs`의 `base_sha..head_sha`, 즉 **MR 전체**입니다. 그래도 같은 지적이 또 달리지 않은 것은 줄 댓글의 숨은 표시(3-2) 덕분입니다. 위 결과에서 NPE 하나만 달린 것도 MR 전체를 다시 보고, 이미 단 것은 `이미 달려 있음`으로 건너뛰었기 때문입니다.

커밋이 여러 개인 경우는 두 가지입니다.

**① MR 하나에 커밋이 여러 개.** 커밋을 하나씩 보지 않고 합쳐서 봅니다.

```mermaid
gitGraph
    commit id: "B (base)"
    branch feature
    commit id: "c1"
    commit id: "c2"
    commit id: "c3 (head)"
```

```
리뷰 범위 = base(B)..head(c3)  →  c1 + c2 + c3 를 합친 변경 한 덩어리
```

- `git diff base..head`는 두 시점의 **차이**만 봅니다. c2에서 넣었다가 c3에서 지운 코드는 diff에 나오지 않습니다.
- 사람이 MR의 **Changes** 탭에서 보는 것과 같습니다. 커밋을 몇 개로 나눴는지는 리뷰에 영향이 없습니다.
- 한 번의 push에 커밋이 여러 개 들어 있어도 웹훅은 **하나**입니다. `last_commit`은 그중 마지막 커밋입니다.

**② push가 여러 번 연달아 올 때.** 큐 열쇠에 head 커밋이 들어 있습니다.

```
push → head A  →  열쇠 1!2@A  큐에 넣음
push → head B  →  열쇠 1!2@B  큐에 넣음          (A와 다르니 막지 않음)
B 재전송       →  열쇠 1!2@B  "이미 큐에 있다"   ← 검사 3이 막는 것은 이것뿐
```

```mermaid
sequenceDiagram
    participant G as GitLab
    participant Q as 큐 (한 번에 하나)
    participant B as MrReviewBot
    G->>Q: push A (1!2@A)
    G->>Q: push B (1!2@B)
    Q->>B: 1!2@A 차례
    B->>G: API로 MR 다시 읽기 → 지금 head = B
    B->>G: B 리뷰 + 요약 댓글 (표시 ai-review-summary:B)
    Q->>B: 1!2@B 차례
    B->>G: API로 MR 다시 읽기 → head = B
    Note over B: 요약 표시 B가 이미 있음 → SKIPPED (모델 0번)
```

- 봇은 웹훅 본문의 커밋이 아니라, 리뷰를 **시작하는 순간 API로 다시 읽은 head**를 리뷰합니다(1-5 "웹훅 본문을 얼마나 믿나").
- 그래서 A가 큐에서 기다리는 사이 B가 올라오면 A 차례에 B를 리뷰하고, B 차례는 "이미 리뷰했다"로 끝납니다. **빠르게 세 번 push해도 오래된 커밋을 리뷰하느라 모델을 부르지 않습니다.**
- A를 리뷰하는 **도중에** B가 올라오면, A 리뷰는 그대로 끝나고 B를 한 번 더 리뷰합니다. A에서 단 지적 중 B에서도 그대로인 것은 표시가 같아서 다시 달리지 않습니다.

> [!tip] 새 커밋만 보면 더 빠르지 않나요?
> `oldrev..head`로 좁히면 빠릅니다. 하지만 새 커밋이 **앞 커밋에서 만든 코드를 쓰는** 경우를 놓칩니다. 이 장은 정확도를 위해 매번 MR 전체를 보고, 중복은 표시로 막습니다. 범위를 좁히는 방법은 "실제로 운영하려면"에 적었습니다.

### 4-4. 3단계: 같은 웹훅 재전송

**Settings → Webhooks → Edit → Recent events** 에서 마지막 이벤트의 **Resend request**.

> [!success] 실제 로그
> ```
> [webhook] 큐에 넣음: 1!2@85540632… (update by root)
> [webhook] 1!2@85540632… → SKIPPED 이 커밋(85540632)은 이미 리뷰했다
> ```

- 봇 메모리(`inFlight`)에는 이미 없습니다(리뷰가 끝나서 지웠습니다). 그래서 큐에는 들어갔습니다.
- 하지만 `MrReviewBot`이 GitLab 댓글에서 `<!-- ai-review-summary:85540632… -->`를 찾고 **모델을 부르기 전에** 끝냈습니다.

### 4-5. 4, 5단계: 설명만 수정, 닫았다가 다시 열기

**설명만 수정:**

> [!success] 실제 로그
> ```
> [webhook] 큐에 넣음: 1!2@28e627e3… (update by root)
> [webhook] 1!2@28e627e3… → SKIPPED 이 커밋(28e627e3)은 이미 리뷰했다
> ```

큐에는 들어갔지만 0.2초 만에 끝났습니다. API로 MR과 댓글을 읽고, 이 커밋의 요약 표시를 찾아서 **모델을 부르지 않았습니다.**

**닫힌 동안 push → Reopen:** MR `!2`를 닫고, 닫힌 상태에서 커밋을 push하고, 다시 엽니다. 리뷰를 거부했다가 고쳐서 다시 받는 흐름입니다.

> [!success] 실제 웹훅 본문 (봇 대신 받기만 하는 서버로 받은 것)
> ```
> close   state=closed  oldrev=없음  last_commit=85540632   ← 닫기
> update  state=closed  oldrev=없음  last_commit=85540632   ← 닫기
>                                                           ← 닫힌 동안 push: 웹훅 없음
> reopen  state=opened  oldrev=없음  last_commit=85540632   ← 아직 옛 커밋
> update  state=opened  oldrev=없음  last_commit=a5c921f0   ← 새 커밋 반영. 그런데 oldrev 가 없다
> ```

- **닫힌 MR에는 push가 반영되지 않습니다.** 그래서 push 때는 웹훅이 오지 않습니다.
- **Reopen 웹훅은 옛 커밋을 들고 옵니다.** GitLab은 다시 연 **뒤에** 브랜치를 다시 보고 새 커밋을 반영합니다.
- **반영할 때 오는 `update`에는 `oldrev`가 없습니다.** push가 아니기 때문입니다. `oldrev`로 거르던 처음 코드는 이걸 "설명만 바꾼 것"으로 보고 버렸습니다. 실제 업무 GitLab에서 이렇게 리뷰가 안 됐습니다.

> [!success] 실제 로그 (고친 뒤)
> ```
> [webhook] 건너뜀: 열린 MR 이 아니다 (closed)
> [webhook] 건너뜀: 열린 MR 이 아니다 (closed)
> [webhook] 큐에 넣음: 1!2@a5c921f0… (reopen by root)
> [webhook] 큐에 넣음: 1!2@28e627e3… (update by root)
> [bot] 1!2 리뷰 끝: 줄 댓글 1, 요약 0, LOW 0, 버림 0 (78942ms)
> [webhook] 1!2@a5c921f0… → REVIEWED
> [bot] 1!2 리뷰 끝: 줄 댓글 0, 요약 0, LOW 0, 버림 0 (70607ms)
> [webhook] 1!2@28e627e3… → REVIEWED
> ```
> MR 댓글에 요약이 두 개 달렸습니다: `a5c921f0`(줄 댓글 1개), `28e627e3`("눈에 띄는 문제를 찾지 못했습니다").

- 두 번째 `update`(`28e627e3`)를 큐에 넣어서 **새 커밋을 리뷰했습니다.** 고치기 전에는 여기서 버렸습니다.
- 첫 번째 `reopen`은 API로 읽은 head가 아직 `a5c921f0`였습니다. 이 커밋은 그 전 실험에서 리뷰 없이 지나간 것이라 표시가 없어서 리뷰했습니다. 보통은 닫기 전에 이미 리뷰한 커밋이라 `SKIPPED`로 끝납니다(업무 GitLab 로그가 그랬습니다).

> [!tip] Reopen 웹훅을 아예 버리면?
> 그래도 뒤따르는 `update`가 새 커밋을 리뷰합니다. 하지만 "리뷰 전에 닫았다가 커밋 없이 다시 연" MR은 `update`가 안 올 수 있습니다. 확인한 것은 "새 커밋이 있을 때 `update`가 온다"는 것뿐이라, `reopen`도 큐에 넣고 중복은 요약 표시로 막습니다.

### 4-6. 단위 테스트: 웹훅 거르기

웹훅 거르기 규칙은 LLM도 GitLab도 없이 테스트할 수 있습니다. 실제 웹훅에서 두 번 틀린 것(Draft → Ready, 닫힌 동안 push → Reopen)이 바로 이런 규칙입니다. 지금 규칙은 "`update`, `reopen`은 거르지 않는다"이므로 그것을 테스트로 박아 둡니다.

**파일:** `src/test/java/com/brunosong/springai/gitlab/MergeRequestEventTest.java`

```java
package com.brunosong.springai.gitlab;

import com.brunosong.springai.gitlab.MergeRequestEvent.*;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class MergeRequestEventTest {

    static MergeRequestEvent event(String state, String action, boolean draft) {
        return new MergeRequestEvent("merge_request", new User("dev"), new Project(1, "root/demo-shop"),
                new Attributes(2, "제목", state, action, draft, new Commit("abc")));
    }

    @Test
    void 새_MR은_리뷰한다() {
        assertNull(event("opened", "open", false).skipReason());
    }

    @Test
    void update_와_reopen_은_큐에_넣는다() {
        // 새 커밋인지는 여기서 모른다 (oldrev 가 없는 경우가 있다). 이미 리뷰했는지는 MrReviewBot 이 가린다
        assertNull(event("opened", "update", false).skipReason());
        assertNull(event("opened", "reopen", false).skipReason());
    }

    @Test
    void Draft_는_건너뛴다() {
        assertTrue(event("opened", "open", true).skipReason().contains("Draft"));
        assertTrue(event("opened", "update", true).skipReason().contains("Draft"));
    }

    @Test
    void 닫히거나_머지된_MR은_건너뛴다() {
        assertNotNull(event("closed", "close", false).skipReason());
        assertNotNull(event("merged", "merge", false).skipReason());
    }

    @Test
    void 리뷰와_상관없는_동작은_건너뛴다() {
        assertTrue(event("opened", "approved", false).skipReason().contains("리뷰할 동작이 아니다"));
    }

    @Test
    void 열쇠는_MR_과_커밋으로_만든다() {
        assertEquals("1!2@abc", event("opened", "update", false).key());
    }
}
```

> [!success] 실제 결과
> `MergeRequestEventTest` 6개 통과.

직접 더 써 볼 케이스:

| # | 대상 | 입력 | 기대 결과 |
| --- | --- | --- | --- |
| 1 | `MrReviewBot.triage` | 같은 파일, 같은 줄에 MEDIUM, HIGH | `inline`에 HIGH 하나만, `log`에 "합침" 1개 |
| 2 | `triage` 버림, LOW | `NOT_FOUND` 하나, LOW 하나 | `dropped` 1, `low` 1, `inline` 비어 있음 |
| 3 | `MrReviewBot.lineMarker` | 코드는 같고 줄 번호만 다른 지적 두 개 | 표시가 같습니다 |
| 4 | `lineMarker` 공백 | `"a  =  b"`와 `"a = b"` | 표시가 같습니다 |
| 5 | 컨트롤러 토큰 | `X-Gitlab-Token` 없음 | 401 (`@WebMvcTest` + `MockMvc`) |

> [!tip] `Checked`, `Finding` 만들기
> `triage` 테스트는 `new Checked(new Finding("A.java", 10, "x", Severity.MEDIUM, "버그", "m"), Status.OK, "")`처럼 직접 만듭니다. 14장 레코드가 `public`이라 다른 패키지 테스트에서도 만들 수 있습니다.

### 해 보기

> [!example] 실험 1: 봇이 거부하는 줄 댓글
> `commentOnLine`에 바뀌지 않은 줄 번호(예: 3)를 넣어 봅니다. GitLab이 무엇을 돌려주나요? 봇은 멈추나요?

> [!example] 실험 2: 리뷰 중에 또 push
> 리뷰가 도는 동안(1분 안에) 커밋을 하나 더 push해 봅니다. 큐에 몇 개 들어가나요? 첫 리뷰의 댓글은 어느 커밋 기준으로 달리나요?

---

> [!tip] 이어서: HIGH가 있으면 머지 막기
> 지금 봇은 지적만 하고 머지 버튼은 그대로 눌립니다. 해결 안 된 HIGH가 남아 있으면 머지를 막는 것은 [[Spring AI 15-1 GitLab MR 머지 막기]]에서 합니다.

---

## 전체 그림

```mermaid
flowchart TB
    subgraph GL["GitLab"]
        MR["MR !2"]
        API["REST API"]
        REPO["저장소"]
    end
    subgraph BOT["봇 (이 앱)"]
        WH["GitLabWebhookController<br>토큰, 거르기, 큐"]
        RB["MrReviewBot"]
        RM["RepoMirror<br>bare 저장소"]
        subgraph C14["14장 그대로"]
            RT["ReviewTools"]
            CR["CodeReviewer"]
            FC["FindingChecker"]
        end
    end
    MR -- "웹훅" --> WH
    WH -- "큐" --> RB
    RB -- "MR, 댓글 읽기" --> API
    RB --> RM
    RM -- "git fetch" --> REPO
    RB --> CR
    CR --> RT
    RT -- "git diff/show/grep" --> RM
    RB --> FC
    RB -- "줄 댓글, 요약" --> API
    API --> MR
```

---

## 정리

| 문제 | 이 장의 답 |
| --- | --- |
| 사람이 커밋을 넣어야 돌아갑니다 | GitLab **웹훅**이 시작합니다 |
| 웹훅은 10초 안에 답해야 합니다 | **큐**에 넣고 바로 `202` |
| MR 웹훅은 너무 자주 옵니다 | `skipReason()`: 새 커밋, Ready 전환일 때만. **LLM 0번** |
| 봇 서버에 코드가 없습니다 | `refs/merge-requests/:iid/head`를 **bare 저장소로 fetch** → 14장 도구 그대로 |
| 토큰이 새면 안 됩니다 | 주소는 API에서 + 설정 주소 확인, 토큰은 **환경 변수**로만 |
| 모델 지적이 너무 많고 시끄럽습니다 | 검증 탈락 버림, LOW 생략, 같은 줄 하나, 최대 5개, 불확실한 자리는 요약으로 |
| 같은 댓글이 또 달립니다 | 댓글 안에 **보이지 않는 표시**. 봇 상태를 GitLab에 둡니다 |
| 리뷰가 실패하면 아무도 모릅니다 | 실패도 MR 댓글로 |

> [!tip] 이 장의 핵심
> **LLM이 하는 일은 14장과 같습니다. 늘어난 코드는 전부 LLM 바깥입니다.** 언제 부를지(거르기), 무엇을 넘길지(fetch), 결과를 어떻게 내보낼지(댓글 규칙), 두 번 하지 않기(표시). 실제로 쓰는 에이전트는 이 바깥 코드가 대부분입니다.

---

## 자주 하는 실수

> [!failure] 웹훅 안에서 리뷰를 끝까지 합니다
> 리뷰는 1분이 넘습니다. GitLab은 10초를 기다리고 실패로 기록합니다. 실패가 쌓이면 웹훅이 **자동으로 꺼집니다.** 받으면 큐에 넣고 바로 답합니다.

> [!failure] 비밀 토큰을 확인하지 않습니다
> 웹훅 주소를 아는 누구나 가짜 MR 이벤트를 보내서 봇이 모델을 계속 부르게(비용) 하거나, 엉뚱한 MR에 댓글을 달게 할 수 있습니다.

> [!failure] `update` 이벤트마다 모델을 부릅니다
> 라벨 하나 붙여도 리뷰가 또 돌아갑니다. "이 head를 이미 리뷰했나"를 모델 전에 확인합니다(요약 표시).

> [!failure] `oldrev`로 "새 커밋"을 가립니다
> **Draft → Ready**와 **닫힌 동안 push → Reopen**을 놓칩니다. 둘 다 리뷰할 새 head가 있는데 `oldrev`가 없습니다(이 장에서 실제로 둘 다 놓쳤습니다).

> [!failure] 웹훅 본문의 저장소 주소로 토큰을 보냅니다
> 본문이 조작되면 토큰이 공격자 서버로 갑니다. 주소는 설정한 `gitlab.url`로 직접 만듭니다(2-4).

> [!failure] `git clone http://oauth2:토큰@…`
> 토큰이 프로세스 목록과 `.git/config`에 남습니다. 환경 변수(`GIT_CONFIG_*`)로 이번 실행에만 넘깁니다.

> [!failure] 개인 토큰으로 봇을 돌립니다
> 봇이 나의 모든 권한을 갖고, 댓글이 내 이름으로 달립니다. 프로젝트 액세스 토큰(Developer)을 씁니다.

> [!failure] 모델이 낸 지적을 전부 답니다
> 3-1의 실제 결과처럼 13개가 달리면 아무도 안 읽습니다. 진짜 문제도 묻힙니다.

> [!failure] "이미 리뷰했나"를 봇 메모리에만 둡니다
> 재시작하면 잊습니다. 웹훅 재전송, 봇 두 대, 재시작 모두에서 같은 댓글이 또 달립니다. GitLab 댓글에 표시를 남깁니다.

---

## 확인 문제

> [!question]- 1. 웹훅 컨트롤러가 리뷰를 직접 하지 않고 큐에 넣는 이유는?
> GitLab은 웹훅 응답을 10초까지 기다립니다. 리뷰는 30초~2분 걸립니다. 늦으면 GitLab이 실패로 기록하고 재시도하며, 실패가 계속되면 웹훅을 자동으로 끕니다. 그래서 받자마자 큐에 넣고 `202`로 답합니다. 실제 응답 시간은 0.01초대였습니다.

> [!question]- 2. 비밀 토큰을 `equals`가 아니라 `MessageDigest.isEqual`로 비교하는 이유는?
> `equals`는 처음으로 다른 글자에서 바로 끝나서, 맞힌 글자 수에 따라 응답 시간이 조금씩 다릅니다. 이 차이로 한 글자씩 맞혀 갈 수 있습니다(타이밍 공격). `isEqual`은 길이가 같으면 항상 끝까지 비교합니다.

> [!question]- 3. `update` 웹훅의 `oldrev`로 "새 커밋이 있나"를 가리면 놓치는 경우 두 가지는? 대신 어떻게 가리나요?
> ① Draft → Ready: 커밋은 그대로라 `oldrev`가 없지만 처음 리뷰해야 합니다. ② 닫힌 동안 push → Reopen: 다시 열 때 GitLab이 새 커밋을 반영하며 `update`를 보내는데, push가 아니라 `oldrev`가 없습니다. 그래서 `update`는 거르지 않고 큐에 넣습니다. 봇이 API로 지금 head를 읽고, 그 커밋의 요약 표시(`ai-review-summary:{head}`)가 이미 있으면 모델 없이 끝냅니다.

> [!question]- 4. 봇 서버에 저장소가 없는데 14장 `ReviewTools`를 고치지 않고 쓸 수 있었던 이유는?
> 봇이 MR 커밋을 bare 저장소로 fetch해서 그 폴더를 넘겼기 때문입니다. 14장 도구는 `git diff a..b`, `git show 커밋:파일`, `git grep … 커밋`처럼 **커밋만으로** 동작하는 명령을 써서 작업 폴더가 없어도 됩니다.

> [!question]- 5. 소스 브랜치(`feature/discount`)가 아니라 `refs/merge-requests/:iid/head`를 fetch하는 이유는?
> MR이 포크에서 왔으면 소스 브랜치는 대상 프로젝트에 없습니다. GitLab은 MR마다 대상 프로젝트에 이 ref를 만들어 두므로 포크 MR도 받을 수 있습니다.

> [!question]- 6. 토큰을 지키기 위해 `RepoMirror`가 하는 일 세 가지는?
> ① 저장소 주소를 웹훅 본문에서 가져오지 않고, 설정한 `gitlab.url`로 직접 만듭니다(`repoUrl()`). 토큰은 언제나 설정한 GitLab으로만 갑니다. ② 토큰을 명령줄이나 `.git/config`가 아니라 환경 변수(`GIT_CONFIG_*`)로 이번 실행에만 넘깁니다. ③ `GIT_TERMINAL_PROMPT=0`과 시간 제한으로 인증 실패 시 멈추지 않게 합니다.

> [!question]- 7. `LINE_SHIFTED` 지적을 줄 댓글로 달지 않고 요약에 넣는 이유는?
> 모델이 말한 줄 번호가 틀렸다는 뜻입니다. 엉뚱한 줄에 달린 댓글은 읽는 사람을 헷갈리게 해서 안 다는 것보다 나쁩니다. 요약에 "실제로는 N줄"과 함께 남깁니다.

> [!question]- 8. 줄 댓글의 중복 표시에 줄 번호를 넣지 않는 이유는?
> 새 커밋에서 위에 코드가 추가되면 같은 코드의 줄 번호가 바뀝니다. 줄 번호를 넣으면 같은 지적을 다른 지적으로 보고 또 답니다. 파일 + 지적한 코드의 해시로 가릅니다.

> [!question]- 9. 같은 웹훅을 재전송했을 때 `inFlight`에는 없었는데도 모델을 부르지 않은 이유는?
> `inFlight`는 리뷰가 끝나면 지웁니다. 대신 `MrReviewBot`이 리뷰 전에 MR 댓글에서 `<!-- ai-review-summary:{head} -->`를 찾고, 있으면 바로 끝냅니다. "이미 했나"를 봇 메모리가 아니라 GitLab에 두었기 때문에 재시작해도 같습니다.

> [!question]- 10. 같은 MR을 두 번 리뷰했을 때 결과가 달랐습니다. 무엇을 뜻하나요?
> 첫 리뷰는 NPE를 놓쳤고 두 번째는 잡았습니다. 모델 리뷰는 매번 다른 표본이라 "봇이 아무 말 안 했다 = 문제없다"가 아닙니다. 봇은 사람 리뷰를 **돕는** 것이지 대신하지 않습니다. 그래서 댓글에 "틀릴 수 있다"를 적고 좋아요/싫어요 반응을 받습니다.

> [!question]- 11. 봇의 `git fetch`는 `git clone`과 무엇이 같고 무엇이 다른가요? 받아 온 폴더에 `.java` 파일이 없는데 어떻게 읽나요?
> `clone` = `init` + `remote add` + `fetch` + `checkout`입니다. 데이터(커밋과 파일 내용)를 받는 것은 `fetch`이므로 봇도 코드를 **전부** 받습니다(처음엔 clone만큼). 봇은 `remote add`(토큰이 든 주소가 디스크에 남습니다)와 `checkout`(작업 폴더에 펼치기)을 건너뜁니다. 파일은 `.git/objects`에 압축되어 있고, `git show head:file`처럼 **커밋 번호로 꺼내** 읽습니다.

> [!question]- 12. "Java에서 git을 호출한다"는 것은 무슨 뜻인가요? 실패는 어떻게 알아보나요?
> `ProcessBuilder`로 PC에 설치된 `git` 프로그램을 **별도 프로세스로 실행**하는 것입니다. 터미널에서 같은 명령을 치는 것과 같습니다. 실행 폴더(`directory`)와 환경 변수를 정해 주고, 출력 글자를 받아 옵니다. 끝날 때 돌려주는 **종료 코드**가 `0`이면 성공, 아니면 실패입니다(`cat-file -e`는 커밋이 없으면 `128`).

> [!question]- 13. MR에 커밋이 3개 있으면 리뷰를 세 번 하나요? push를 빠르게 세 번 하면?
> 커밋이 몇 개든 리뷰 범위는 `base..head` 하나라서 **한 번**에 합쳐서 봅니다. push를 세 번 하면 head가 달라서 큐 열쇠(`MR@head`)가 셋 다 다르므로 모두 큐에 들어갑니다. 하지만 봇은 리뷰를 시작할 때 API로 **지금 head**를 다시 읽습니다. 앞의 차례에서 이미 최신 head를 리뷰했으면, 뒤의 차례는 요약 표시를 보고 모델 없이 끝납니다.

---

## 실습 체크리스트

- [ ] 준비
  - [ ] 테스트용 GitLab 띄우고 `demo-shop` 올리기
  - [ ] 프로젝트 액세스 토큰(Developer, `api` + `read_repository`), 웹훅(MR events, 비밀 토큰)
  - [ ] `application-local.yaml`에 `gitlab.*`
- [ ] 실습 1 웹훅 받기
  - [ ] 틀린 토큰 → 401
  - [ ] Draft MR → 건너뜀 로그
  - [ ] GitLab **Recent events** 화면에서 요청, 응답 보기
- [ ] 실습 2 MR 받아 오기
  - [ ] `build/gitlab-repos/project-1`의 ref 보기
- [ ] 실습 3 리뷰 + 댓글
  - [ ] dry-run으로 `lines`의 처리 결과 읽기
  - [ ] 규칙 하나씩 빼 보기 (실험)
- [ ] 실습 4 실제 GitLab
  - [ ] Ready → 리뷰, push → 다시 리뷰, Resend → 건너뜀, 설명 수정 → 건너뜀, 닫힌 동안 push → Reopen → 리뷰
  - [ ] `MergeRequestEventTest` + 직접 쓴 테스트 (4-6 표)

---

## 실제로 운영하려면

이 장의 봇은 혼자 쓰기에는 충분합니다. 팀에서 쓰려면 이런 것이 더 필요합니다.

| 할 일 | 왜 | 방법 |
| --- | --- | --- |
| 큐를 디스크, DB에 | 봇이 재시작되면 큐에 있던 리뷰가 사라집니다 | DB 테이블, Redis, 메시지 큐. 지금은 GitLab **Resend**로 다시 보냅니다 |
| 새 커밋만 리뷰 | 지금은 커밋이 올라올 때마다 MR **전체**를 다시 봅니다 | `oldrev..head`로 범위를 좁힙니다. 단 커밋 하나만 보면 앞 커밋과의 관계를 놓칩니다 |
| 큰 MR 거르기 | 파일 50개짜리 MR은 모델 문맥을 넘습니다 | 바뀐 파일, 줄 수가 기준을 넘으면 "너무 커서 리뷰하지 않았다"고 댓글만 |
| 첫 fetch 가볍게 | 큰 저장소는 처음 받는 데 오래 걸립니다 | `git fetch --filter=blob:none` (필요한 파일만 나중에 받습니다) |
| 좋아요/싫어요 반응 모으기 | 어떤 지적이 쓸모 있었는지 알아야 지시문을 고칩니다 | `GET …/notes/:id/award_emoji`로 주기적으로 모읍니다 |
| 끄는 스위치 | 특정 MR은 봇이 조용해야 할 때가 있습니다 | 라벨 `no-ai-review`가 있으면 `skipReason()`에서 건너뜁니다 |
| 비밀 관리 | 토큰이 파일에 있습니다 | 환경 변수, Vault 같은 비밀 저장소 |

> [!note] 다른 방법: GitLab CI에서 돌리기
> 웹훅 서버 대신 `.gitlab-ci.yml`에 `merge_request_event`로 도는 잡을 만들어 리뷰 스크립트를 실행할 수도 있습니다. 저장소가 이미 받아져 있고(fetch가 필요 없습니다), 서버를 띄울 필요가 없습니다. 대신 Runner에서 모델(API 키나 Ollama)에 닿아야 하고, 잡마다 앱을 띄우는 시간이 듭니다. 웹훅 서버는 한 번 띄워 두면 여러 프로젝트를 받을 수 있습니다.

---

## 내가 부딪힌 것

> [!bug] 문서를 만들며 겪은 문제 (2026-11-23)
> - **`localhost:8929`가 PowerShell에서 시간 초과.** `127.0.0.1`은 됐습니다. Windows에서 `localhost`가 IPv6로 먼저 간 탓입니다. (준비 1)
> - **데모 코드 push가 `could not read Username`으로 실패.** `PRIVATE-TOKEN` 헤더는 API에서만 됩니다. git은 `oauth2:토큰` Basic 인증을 씁니다. (2-4)
> - **Draft → Ready를 건너뜀.** `update`인데 `oldrev`가 없어서 "제목만 바꾼 것"으로 봤습니다. `changes.draft`를 보게 고쳤습니다. (4-2) → 나중에 이 방식 자체를 바꿨습니다(아래).
> - **첫 실제 리뷰에서 댓글 13개.** 줄 댓글 7개 중 진짜는 3개, 33줄은 같은 말이 두 번, 요약에는 import 지적 LOW 6개. 댓글 규칙과 `FOCUS`를 넣었습니다. (3-1)
> - **같은 MR, 다른 결과.** dry-run에서는 지적 3개, 바로 뒤 실제 리뷰에서는 13개, 규칙을 넣은 뒤 새 MR에서는 2개, push 뒤에는 첫 리뷰에서 놓친 NPE를 잡았습니다. (4-3)

> [!todo] 실습하며 겪은 문제
> - **닫힌 동안 push → Reopen했는데 리뷰가 안 됨.** 로그는 `reopen` → `SKIPPED 이미 리뷰했다`(옛 커밋), 이어서 `update` → `건너뜀: 새 커밋 없는 수정이다`. 새 커밋을 반영하는 `update`에 `oldrev`가 없었습니다. 웹훅에서 `oldrev`로 거르는 것을 빼고, "이미 리뷰했나"는 봇이 요약 표시로 가리게 바꿨습니다. `becameReady()`도 필요 없어졌습니다. (1-2, 4-5)
> - **`🤖 AI 리뷰를 하지 못했습니다 (IllegalStateException)`.** API가 준 `http_url_to_repo`가 `http://gitlab.local/…`이었습니다(GitLab의 `external_url`). 봇에 설정한 주소는 `http://localhost:8090`이었습니다. 주소가 달라서 토큰 보호 검사에서 막혔습니다. 검사를 빼도 `gitlab.local:80`에는 아무것도 없어서 fetch가 실패합니다. 저장소 주소를 `gitlab.url + path_with_namespace`로 만들게 고쳤습니다. (2-1, 2-4)

---

## 다음 단계

```mermaid
flowchart LR
    C14["14 코드 리뷰"] --> C15["15 GitLab MR 봇<br>지금 여기"]
    C15 --> C151["15-1 머지 막기"]
    C151 --> C16["16 리서치"]
    C16 --> C17["17 고객지원<br>종합"]
    style C15 stroke-width:3px
```

먼저 [[Spring AI 15-1 GitLab MR 머지 막기]]에서 봇의 판정으로 **머지를 막습니다.** 그다음 16장 **리서치 에이전트**는 저장소 대신 **웹**을 읽습니다. 읽을 곳이 정해져 있지 않고, 읽은 내용을 믿을 수 있는지도 모릅니다. 14~15장의 "모델 출력을 코드로 확인하기"가 출처 검증으로 이어집니다.

---

← 이전: [[Spring AI 14 코드 리뷰 에이전트]] | 목차: [[Spring AI 학습 로드맵]] | → 다음: [[Spring AI 15-1 GitLab MR 머지 막기]]
