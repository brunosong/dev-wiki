# Spring AI 15-2 GitLab MR 봇 실무 마무리

> [!info] 문서 정보
> - **상태**: 진행 중 (코드는 직접 넣습니다. 확인은 같이 합니다)
> - **패키지**: `com.brunosong.springai.gitlab` (15, 15-1 코드에 덧붙입니다)
> - **목차**: [[Spring AI 학습 로드맵]] | 이전 [[Spring AI 15-1 GitLab MR 머지 막기]]

> [!abstract] 이 문서를 한 문장으로
> 15-1 봇은 HIGH를 Resolve한 뒤 **사람이 curl로 판정을 불러 줘야** 머지 버튼이 풀렸습니다. 15-2에서는 사람이 **GitLab 화면에서 Resolve만 누르면** 봇이 알아서 다시 확인하고 풀어 주게 만듭니다.

---

## 0. 먼저 기억해 둘 것: `ai-review` 상태와 색상

15-1에서 봇은 MR의 최신 커밋(head 커밋)에 **커밋 상태(commit status)** 를 하나 붙였습니다. 이름은 `ai-review`입니다. GitLab은 이 상태를 MR 화면의 파이프라인 자리에 **색상 아이콘**으로 보여 줍니다. 그리고 *Pipelines must succeed* 설정 때문에 이 색상이 초록이 아니면 **Merge 버튼이 잠깁니다.**

이 문서에서 "`ai-review` 색상"이라고 하면 **이 커밋 상태 값**을 말합니다.

| 상태 값 (`status`) | GitLab 화면 색상 | 봇이 붙이는 때                          | Merge 버튼 |
| --------------- | ------------ | --------------------------------- | -------- |
| `running`       | 파란색       | 리뷰를 **시작할 때** ("AI 리뷰 중")         | 잠김    |
| `failed`        | 빨간색       | 판정 결과 **Resolve 안 된 HIGH가 1개 이상** | 잠김    |
| `success`       | 초록색       | 판정 결과 **Resolve 안 된 HIGH가 0개**    | 풀림    |
| (없음)            | 아이콘 없음       | 아직 봇이 이 커밋을 본 적 없음                | 잠김    |

> [!tip] 한 줄로
> 파랑(리뷰 중) → (리뷰 끝) → 빨강(막힘) 또는 초록(통과). 빨강이 초록으로 바뀌려면 **HIGH 스레드가 모두 Resolve되어야** 합니다.

---

## 1. 15-1에서 불편했던 것

| 15-1에서 겪은 일                                                      | 왜 불편한가                                              |
| ---------------------------------------------------------------- | --------------------------------------------------- |
| HIGH를 Resolve해도 빨강 그대로. `curl -X POST /gitlab/judge` 를 쳐야 초록이 됐습니다 | 개발자에게 "curl 치세요"라고 하면 아무도 안 합니다                      |
| 리뷰 도중 오류가 나면 파란색에서 멈춰 계속 잠겼습니다                                  | 누군가 서버에 들어가 다시 돌려야 합니다                               |
| 앱을 재시작하면 큐에 있던 리뷰가 사라졌습니다                                          | GitLab은 이미 응답(202)을 받았으니 다시 안 보낸다 → 그 MR은 영영 리뷰가 없습니다 |

세 가지는 원인이 같습니다. **봇이 "무언가 바뀌었다"는 걸 아는 방법이 MR 웹훅 하나뿐**입니다. 그 웹훅이 아예 안 오거나(Resolve는 웹훅을 보내지 않습니다), 받았다가 잃어버리면(재시작) 끝입니다.

## 2. 15-2의 해결: 봇에게 알려 주는 길을 두 개 더 낸다

```mermaid
flowchart LR
    subgraph now["15-1: 길이 하나"]
        A1["MR 웹훅"] --> B1["봇"]
        H1["사람이 curl"] --> B1
    end
    subgraph next["15-2: 길이 셋"]
        A2["MR 웹훅<br>(push · 열기)"] --> B2["봇"]
        N2["① 댓글 웹훅<br>(답글 달면 바로)"] --> B2
        T2["② 주기 점검<br>(2분마다 스스로)"] --> B2
    end
```

| 길                          | 언제                               | 장점             | 약점                      |
| -------------------------- | -------------------------------- | -------------- | ----------------------- |
| **① 댓글 웹훅** (Note Hook)    | 사람이 MR에 댓글이나 답글을 달 때 GitLab이 알려 줍니다 | **빠릅니다** (약 5초) | 답글 없이 Resolve만 누르면 안 옵니다 |
| **② 주기 점검** (`MergeGuard`) | 2분마다 봇이 열린 MR을 직접 둘러봅니다           | **놓치지 않습니다**    | 느립니다 (최대 2분)             |

둘을 같이 씁니다. 빠른 길이 놓친 건 느린 길이 잡습니다.

## 3. 완성하면 이렇게 된다

| 사람이 한 일 | 15-1 | 15-2 |
| --- | --- | --- |
| HIGH 댓글에 답글 + **Resolve thread 체크** | 빨강 그대로 → curl 필요 | **약 5초 뒤 초록** (① 댓글 웹훅) |
| 답글 없이 **Resolve만** | 빨강 그대로 → curl 필요 | **2분 안에 초록** (② 주기 점검) |
| 리뷰 중 모델 오류로 실패 | 파랑 영영 잠김 | **2분 안에 자동 재시도** (최대 2번). 그래도 안 되면 MR 댓글로 안내 |
| 리뷰 대기 중 앱 재시작 | 그 MR은 리뷰 없음 | **앱이 뜨고 2분 안에 리뷰** |
| 사람이 MR에 `ai-review retry` 댓글 | 아무 일 없음 | **리뷰를 다시 돌림** |

앱 로그는 이렇게 나옵니다(예시).

```
[webhook] 댓글 → 5초 뒤 판정: 16!2@7c35c40… (by gitlab-jenkins)
[bot] 16!2 판정: 해결 안 된 HIGH 0개
[guard] 열린 MR 3개 점검
[guard] 16!3@ab12cd3… ai-review running 인데 리뷰 중이 아니다 → 다시 리뷰
```

> [!note] 로그의 `16!2@7c35c40…` 읽는 법
> `프로젝트ID!MR번호@커밋` 입니다. "프로젝트 16번의 MR !2, 커밋 7c35c40". 봇은 이 문자열(**key**)로 "같은 MR의 같은 커밋"인지 가릅니다.

---

## 4. 헷갈리기 쉬운 것: 댓글을 달면 코드를 다시 보나? 아니다

> [!question] 이런 의문이 듭니다
> HIGH가 찍혀 머지가 막혔습니다. 고친 커밋 없이 댓글만 달았는데 초록이 됩니다. 봇은 뭘 보고 풀어 준 걸까요?

봇이 하는 일은 **리뷰**와 **판정** 두 가지입니다. 둘은 완전히 다른 일입니다.

|          | **리뷰** `review()`                             | **판정** `judge()`                            |
| -------- | --------------------------------------------- | ------------------------------------------- |
| 하는 일     | LLM이 코드 변경(diff)을 읽고 HIGH, MEDIUM, LOW 줄 댓글을 답니다 | 봇이 단 HIGH 줄 댓글 중 **Resolve 안 된 스레드 개수**를 셉니다 |
| 코드를 보나   | 봅니다                                          | 안 봅니다. 스레드 상태만 봅니다                          |
| LLM을 부르나 | 부릅니다                                         | 안 부릅니다                                     |
| 언제 도나    | **새 커밋 push**, MR 열기 (MR 웹훅)                  | 리뷰가 끝날 때, **댓글이 달릴 때**, 2분마다                |
| 결과       | 줄 댓글 + 요약 댓글                                  | `ai-review` 색상 빨강 / 초록 → Merge 버튼 잠금 / 풀림   |

그러니까 **댓글은 "지금 다시 세 봐"라는 신호일 뿐**입니다. 댓글이 와도 봇은 코드를 다시 읽지 않습니다. HIGH 스레드만 다시 셉니다.

> [!important] 기준은 댓글 **내용**이 아니라 **Resolve 버튼**입니다
> "고쳤습니다", "해결됐어요"라고 써도 봇은 그 글을 읽지 않습니다. 봇이 보는 건 그 HIGH 스레드에 **Resolve thread** 가 눌렸는지(`resolved: true`) 하나입니다.
> (예외는 하나: `ai-review retry` 라는 명령 댓글, 실습 4)

| 사람이 한 일 | 판정 결과 |
| --- | --- |
| "해결됐습니다" 답글**만** 씀 | 다시 셌는데 여전히 Unresolved → 빨강 그대로 |
| 답글 + **Resolve thread 체크** | 다시 셌더니 0개 → 5초 뒤 초록 |
| 답글 없이 **Resolve만** | 댓글 웹훅이 안 온다 → 2분 안에 주기 점검이 세서 초록 |
| 고친 커밋 push | 새 커밋으로 **리뷰**가 다시 돌아갑니다. 옛 HIGH 스레드는 Resolve하기 전까지 계속 셉니다 |

### 왜 커밋을 필수로 안 했나

HIGH 지적에는 두 경우가 있습니다.

```mermaid
flowchart TD
    H["HIGH 줄 댓글"] --> Q{"진짜 문제인가?"}
    Q -- "예" --> F["코드 고쳐서 push<br>→ 그 스레드 Resolve"]
    Q -- "아니오 (봇이 잘못 짚음)" --> E["'의도된 코드라 문제없음' 답글<br>→ 그 스레드 Resolve<br>(커밋 없음)"]
    F --> G["머지 가능"]
    E --> G
```

작은 모델은 MEDIUM을 HIGH로 올리기도 합니다(15-1 5-1 결과). 커밋을 필수로 하면 **봇이 잘못 짚은 HIGH 때문에 머지를 영영 못 합니다.** 그래서 "처리됐다"는 판단은 **사람이 Resolve로** 내리게 했습니다.

> [!warning] 허점: 안 고치고 Resolve만 눌러도 풀립니다
> 실제로 고쳤는지는 봇이 아니라 **사람 리뷰어**가 봅니다. 작성자가 자기 HIGH를 스스로 Resolve하는 건 맨 아래 "그래도 남는 것"의 `resolved_by` 항목에서 막습니다.

---

## 5. 오늘 할 순서

> [!important] GitLab **Comments** 웹훅은 실습 2 코드를 넣은 **다음에** 켭니다
> 지금 컨트롤러는 모든 웹훅 본문을 `MergeRequestEvent`로 받습니다. 이 상태에서 Comments를 켜면 댓글이 달릴 때마다(봇 댓글 포함) 본문 변환에서 실패해 GitLab이 **400**을 받습니다. 실패가 쌓이면 GitLab이 웹훅을 자동으로 꺼 버릴 수 있고, 그러면 MR 리뷰 웹훅까지 멈춥니다.

| 순서 | 할 일 | GitLab 설정 | 확인 |
| --- | --- | --- | --- |
| 1 | **실습 1** `ReviewQueue`: 큐를 컨트롤러에서 꺼냅니다 | 그대로 | 15-1처럼 리뷰되는지 |
| 2 | **실습 2** `NoteEvent`, `GitLabApi.me()`, 컨트롤러 `noteHook` | 코드 넣고 나서 **Comments 켜기** | 확인 1, 2 |
| 3 | **실습 3** `MergeGuard` 주기 점검, `judge()` 고치기, `@EnableScheduling` | 그대로 | 확인 3, 4, 5 |
| 4 | **실습 4** 실패 재시도 한도 + `ai-review retry` (코드는 1~3에서 이미 넣었습니다) | 그대로 | 확인 6 |

---

## 용어 정리

| 용어                     | 뜻                                                                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------- |
| **`ai-review` 색상**     | 봇이 커밋에 붙이는 커밋 상태(`running`/`failed`/`success`). GitLab 화면에 파랑/빨강/초록으로 보입니다. 초록이 아니면 Merge 버튼이 잠깁니다 (0절) |
| **리뷰** (`review()`)    | LLM이 **코드(diff)를 읽고** 줄 댓글을 다는 일. 새 커밋이 올 때 돌아갑니다                                                       |
| **판정** (`judge()`)     | 코드는 안 보고 **Resolve 안 된 HIGH 스레드 개수**만 세서 빨강/초록을 붙이는 일                                                |
| **Resolve thread**     | GitLab MR 댓글 스레드의 "해결됨" 체크. 판정이 보는 유일한 기준입니다. 댓글 내용과는 상관없습니다                                            |
| **Merge Request Hook** | 15장부터 받던 웹훅. MR이 열리거나, 커밋이 push되거나, 설명이 바뀌면 옵니다                                                       |
| **Note Hook** (댓글 웹훅)  | MR, 이슈, 커밋에 **댓글(note)이 달리면** 오는 웹훅. GitLab 웹훅 설정의 **Comments** 체크박스. 헤더는 `X-Gitlab-Event: Note Hook`  |
| **key**                | `16!2@7c35c40…` 처럼 `프로젝트!MR@커밋` 으로 만든 문자열. 같은 MR의 같은 커밋인지 가릅니다                                        |
| **`inFlight`**         | 지금 큐에 있거나 리뷰 중인 key 모음. 같은 커밋을 두 번 넣지 않으려고 씁니다                                                        |
| **주기 점검** (polling)    | 알림을 기다리지 않고 정해진 간격마다 직접 상태를 확인하는 방식. 웹훅의 반대                                                          |
| **`@Scheduled`**       | Spring에서 메서드를 일정 간격으로 자동 실행하는 어노테이션. `@EnableScheduling`을 켜야 돌아갑니다                                      |
| **`fixedDelay`**       | 앞 실행이 **끝난 뒤** 정한 시간만큼 쉬고 다시 실행. 실행이 길어져도 겹치지 않습니다 (`fixedRate`는 시작 기준이라 겹칠 수 있습니다)                     |
| **멱등** (idempotent)    | 같은 일을 여러 번 해도 결과가 한 번 한 것과 같은 성질. 주기 점검은 같은 MR을 계속 다시 보므로 판정과 리뷰가 멱등이어야 합니다                            |

### GitLab 화면과 API에 나오는 영어

| 영어                           | 우리말            | 뜻                                                                                                                                                    |
| ---------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MR** (Merge Request)       | 병합 요청          | "내 브랜치를 main에 합쳐 주세요" 하는 요청. GitHub의 PR과 같습니다                                                                                                          |
| **Draft**                    | 초안 MR          | 아직 작업 중이라 **리뷰하거나 머지할 준비가 안 된** MR. 제목 앞에 `Draft:` 가 붙고, GitLab이 Merge 버튼을 막습니다. 작성자가 **Mark as ready** 를 누르면 보통 MR이 됩니다. 봇은 Draft MR을 건너뜁니다 (아직 고치는 중이니까) |
| **Merge**                    | 병합             | 브랜치를 main에 합치는 것. MR 화면의 **Merge** 버튼                                                                                                                |
| **Pipelines must succeed**   | 파이프라인이 성공해야 머지 | 프로젝트 설정. 커밋 상태가 모두 초록이어야 Merge 버튼이 눌립니다. 15-1에서 켰습니다                                                                                                     |
| **commit status**            | 커밋 상태          | 커밋 하나에 붙이는 "이 검사 결과는 이렇다" 표시. 봇은 이름이 `ai-review` 인 것 하나를 붙입니다                                                                                         |
| **head 커밋**                  | 최신 커밋          | MR 브랜치의 맨 끝(가장 최근) 커밋. 봇은 항상 이 커밋에 색상을 붙입니다. 새로 push하면 head가 바뀝니다                                                                                      |
| **push**                     | 올리기            | 내 컴퓨터의 커밋을 GitLab으로 올리는 것                                                                                                                            |
| **diff**                     | 변경분            | 이번 MR에서 바뀐 줄들 (+ 추가, − 삭제)                                                                                                                           |
| **thread / discussion**      | 댓글 스레드         | 댓글 하나와 거기 달린 답글 묶음. 줄 댓글 하나 = 스레드 하나                                                                                                                 |
| **Resolve thread**           | 스레드 해결 처리      | 스레드를 "해결됨"으로 접는 체크박스나 버튼. 판정이 보는 기준                                                                                                                   |
| **Unresolved**               | 미해결            | 아직 Resolve 안 된 스레드                                                                                                                                   |
| **Reply**                    | 답글 달기          | 스레드에 답글을 다는 버튼                                                                                                                                       |
| **note**                     | 댓글             | GitLab API에서 댓글을 부르는 이름. 그래서 댓글 웹훅 이름이 **Note** Hook입니다                                                                                               |
| **DiffNote**                 | 줄 댓글           | 코드의 특정 줄에 단 댓글 (그냥 MR에 단 댓글과 구분)                                                                                                                     |
| **webhook** (웹훅)             | 알림 호출          | GitLab에서 무슨 일이 생기면 우리 서버 주소로 **GitLab이 먼저** 요청을 보내 주는 것                                                                                              |
| **iid**                      | MR 번호          | 프로젝트 안에서의 번호. 화면의 `!2` 가 iid 2. (`id`는 GitLab 전체에서의 번호라 다릅니다)                                                                                         |
| **project id**               | 프로젝트 번호        | GitLab 전체에서 프로젝트를 가리키는 숫자. `member-api` 는 16                                                                                                         |
| **opened / merged / closed** | 열림 / 병합됨 / 닫힘  | MR의 상태. 봇은 `opened`(열린) MR만 봅니다                                                                                                                       |
| **scope=all**                | 전부 보기          | MR 목록 API의 옵션. 빼면 "내가 만든 MR"만 나옵니다                                                                                                                    |
| **pending / canceled**       | 대기 / 취소        | 다른 커밋 상태 값. 봇은 붙이지 않지만, 점검은 `pending`이면 리뷰를 다시 넣고 `canceled`는 무시합니다                                                                                   |

---

## 6. 구조가 어떻게 바뀌나

### 지금 구조 (15-1)

```mermaid
flowchart LR
    W["MR 웹훅"] --> C["GitLabWebhookController<br>queue · inFlight · 실패 댓글"]
    J["POST /judge"] --> C
    C --> B["MrReviewBot<br>review() · judge()"]
```

큐(`queue`)와 `inFlight`가 **컨트롤러 안에** 있습니다. 리뷰를 넣는 곳이 웹훅 하나일 때는 괜찮았습니다. 그런데 이제 **주기 점검(`MergeGuard`)도** 리뷰와 판정을 넣어야 합니다. 주기 점검이 컨트롤러를 부르는 건 어색합니다. 컨트롤러는 HTTP 요청을 받는 곳입니다. 그래서 큐를 따로 꺼냅니다.

### 바꾼 구조 (15-2)

```mermaid
flowchart LR
    W["MR 웹훅"] --> C["GitLabWebhookController<br>받기 · 거르기만"]
    N["Note Hook"] --> C
    T["2분마다"] --> G["MergeGuard<br>열린 MR 둘러보기"]
    C --> Q["ReviewQueue<br>queue · inFlight · 실패 횟수"]
    G --> Q
    Q --> B["MrReviewBot<br>review() · judge()"]
```

| 클래스 | 하는 일 | 이번에 할 것 |
| --- | --- | --- |
| `GitLabWebhookController` | HTTP 받기, 토큰 검사, 거르기 | 큐 코드를 빼고, Note Hook 입구를 추가 |
| **`ReviewQueue`** | 리뷰와 판정을 한 줄로 세우기, 중복 막기, 실패 횟수 세기 | **새로 만듭니다** (컨트롤러에서 옮겨 옵니다) |
| **`NoteEvent`** | Note Hook 본문 중 봇이 쓰는 칸 | **새로 만듭니다** |
| **`MergeGuard`** | 2분마다 열린 MR 점검 | **새로 만듭니다** |
| `GitLabApi` | GitLab API 호출 | 메서드 3개 추가 |
| `MrReviewBot` | 리뷰, 판정 | `judge()`가 지금과 같은 색상이면 다시 안 붙이게 |

### 주기 점검이 MR마다 보는 것: `ai-review` 색상

```mermaid
flowchart TD
    M["열린 MR 하나<br>(head 커밋 = 최신 커밋)"] --> D{"Draft?<br>(아직 작업 중인 초안 MR)"}
    D -- "예" --> SKIP["건너뜀"]
    D -- "아니오" --> F{"지금 리뷰 중?<br>(inFlight)"}
    F -- "예" --> SKIP
    F -- "아니오" --> S{"ai-review 색상"}
    S -- "failed" --> J["판정 다시<br>(그사이 Resolve 했을 수 있다)"]
    S -- "running" --> R["리뷰 다시<br>(리뷰 중이 아닌데 running = 멈춘 것)"]
    S -- "없음" --> R2["리뷰 넣기<br>(웹훅을 놓쳤다)"]
    S -- "success" --> OK["할 일 없음"]
```

> [!important] "파랑인데 리뷰 중이 아니다" = 멈춘 것
> 봇은 리뷰를 **시작할 때** `inFlight`에 넣고 파랑을 붙입니다. 리뷰가 **끝나면**(실패해도) `inFlight`에서 뺍니다. 그러니 리뷰하는 동안은 항상 `inFlight`에 있습니다.
> GitLab에는 파랑인데 `inFlight`에 없다면? 리뷰가 실패했거나, 앱이 재시작되어 잃어버린 것입니다. 다시 넣습니다.

---

## 실습 1. 큐를 컨트롤러에서 꺼내기: `ReviewQueue`

> [!example] 완성하면
> 동작은 15-1과 **똑같습니다.** 구조만 바뀝니다. MR을 열거나 push하면 전처럼 리뷰됩니다.
> GitLab 설정은 **건드리지 않습니다.** 앱을 띄워 보고 이상 없으면 실습 2로 갑니다.

### 흐름

```mermaid
sequenceDiagram
    participant C as 컨트롤러
    participant Q as ReviewQueue
    participant B as MrReviewBot
    C->>Q: review(key, 프로젝트, MR, "웹훅")
    Q->>Q: inFlight 에 key 넣기 (이미 있으면 false)
    Q-->>C: true (바로)
    Q->>B: (큐 스레드) review()
    B-->>Q: 끝 / 예외
    Q->>Q: inFlight 에서 빼기 · 실패면 횟수 +1
```

### 코드: 새 파일 `ReviewQueue.java`

```java
package com.brunosong.springai.gitlab;

import jakarta.annotation.PreDestroy;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

/**
 * 리뷰·판정 작업을 한 줄로 세운다. 웹훅(컨트롤러)과 주기 점검(MergeGuard)이 같이 쓴다.
 *   - 한 번에 하나씩 (로컬 모델 GPU 하나, 무료 API 한도, 같은 저장소 폴더)
 *   - 같은 MR@커밋은 한 번만 (inFlight)
 *   - 커밋마다 실패 횟수를 센다 (주기 점검이 끝없이 재시도하지 않게)
 */
@Slf4j
@Component
public class ReviewQueue {

    /** 같은 커밋을 자동으로 다시 리뷰하는 최대 횟수. 넘으면 사람이 "ai-review retry" 로 부른다 */
    public static final int MAX_FAILURES = 2;

    private final MrReviewBot bot;
    private final GitLabApi api;

    private final ExecutorService queue = Executors.newSingleThreadExecutor();
    private final ScheduledExecutorService timer = Executors.newSingleThreadScheduledExecutor();

    /** 큐에 있거나 리뷰 중인 MR@커밋 */
    private final Set<String> inFlight = ConcurrentHashMap.newKeySet();

    /** MR@커밋 → 리뷰 실패 횟수 */
    private final Map<String, Integer> failures = new ConcurrentHashMap<>();

    public ReviewQueue(MrReviewBot bot, GitLabApi api) {
        this.bot = bot;
        this.api = api;
    }

    /** 같은 MR 의 같은 커밋인지 가르는 열쇠. 예: "16!2@7c35c40…" (MergeRequestEvent.key() 와 같은 모양) */
    public static String key(long projectId, long iid, String head) {
        return projectId + "!" + iid + "@" + head;
    }

    public boolean busy(String key) {
        return inFlight.contains(key);
    }

    public int failures(String key) {
        return failures.getOrDefault(key, 0);
    }

    // ========== 넣기 ==========

    /** 리뷰를 큐에 넣는다. 같은 key 가 이미 있으면 넣지 않고 false */
    public boolean review(String key, long projectId, long iid, String why) {
        if (!inFlight.add(key)) return false;
        queue.submit(() -> runReview(key, projectId, iid));
        log.info("[queue] 리뷰 넣음: {} ({})", key, why);
        return true;
    }

    /** 사람이 "다시 해 줘" 했을 때. 실패 횟수를 지우고 넣는다 */
    public boolean retry(String key, long projectId, long iid, String why) {
        failures.remove(key);
        return review(key, projectId, iid, why);
    }

    /** 판정만 큐에 넣는다. delaySeconds 뒤에 넣는다 (답글과 Resolve 가 둘 다 반영될 시간) */
    public void judge(String key, long projectId, long iid, String head, int delaySeconds, String why) {
        timer.schedule(() -> queue.submit(() -> runJudge(key, projectId, iid, head)),
                delaySeconds, TimeUnit.SECONDS);
        log.info("[queue] {}초 뒤 판정: {} ({})", delaySeconds, key, why);
    }

    // ========== 큐 스레드에서 도는 것 ==========

    private void runReview(String key, long projectId, long iid) {
        try {
            MrReviewBot.Result r = bot.review(projectId, iid, false);
            failures.remove(key);
            log.info("[queue] {} → {} {}", key, r.status(), r.reason() == null ? "" : r.reason());
        } catch (Exception e) {
            int n = failures.merge(key, 1, Integer::sum);
            log.error("[queue] {} 리뷰 실패 ({}번째)", key, n, e);
            tellFailure(projectId, iid, e, n);
        } finally {
            inFlight.remove(key);   // 끝나면(실패해도) 같은 커밋을 다시 받을 수 있게
        }
    }

    private void runJudge(String key, long projectId, long iid, String head) {
        if (inFlight.contains(key)) {
            log.info("[queue] {} 리뷰가 아직 안 끝났다 → 판정은 리뷰 끝에 맡긴다", key);
            return;
        }
        try {
            bot.judge(projectId, iid, head);
        } catch (Exception e) {
            log.warn("[queue] {} 판정 실패: {}", key, e.toString());
        }
    }

    /** 실패도 MR 에 알린다. 자동 재시도가 남았는지도 같이 */
    private void tellFailure(long projectId, long iid, Exception e, int n) {
        String why = rootCause(e).getClass().getSimpleName();
        String next = n < MAX_FAILURES
                ? "몇 분 안에 자동으로 다시 시도합니다."
                : "자동 재시도를 멈췄습니다. 다시 하려면 이 MR 에 `ai-review retry` 라고 댓글을 달아 주세요.";
        try {
            api.comment(projectId, iid, "🤖 AI 리뷰를 하지 못했습니다 (`" + why + "`, " + n + "번째). " + next);
        } catch (Exception ignored) {
            // 댓글마저 실패하면 로그만 남는다
        }
    }

    private static Throwable rootCause(Throwable t) {
        while (t.getCause() != null) t = t.getCause();
        return t;
    }

    @PreDestroy
    void shutdown() {
        timer.shutdownNow();
        queue.shutdownNow();
    }
}
```

### 코드 읽기

| 부분                                 | 하는 일                                          | 15-1 컨트롤러의 어디에 있던 것  |
| ---------------------------------- | --------------------------------------------- | -------------------- |
| `queue`, `inFlight`                | 한 줄로 세우기, 중복 막기                               | 34, 37행 → **그대로 옮김** |
| `review(key, …)`                   | `inFlight.add` 후 `submit`                     | 70~81행               |
| `runReview`                        | `bot.review()` → 실패하면 MR에 댓글                  | `reviewInBackground` |
| `failures`                         | **새로 추가.** 커밋마다 실패 횟수                         | 없음 (실습 4에서 씁니다)       |
| `timer` + `judge(…, delaySeconds)` | **새로 추가.** 몇 초 뒤 판정을 큐에 넣기                    | 없음 (실습 2에서 씁니다)       |
| `runJudge` 의 `inFlight` 확인         | 그 커밋을 아직 리뷰 중이면 판정하지 않습니다. 리뷰가 끝날 때 어차피 판정이 돌아갑니다 | 없음                   |
| `retry`                            | 실패 횟수를 지우고 다시 넣기                              | 없음 (실습 4)            |

> [!tip] 판정도 같은 큐에서 돌아갑니다
> 판정을 다른 스레드에서 바로 돌리면, 리뷰가 색상을 붙이는 순간과 겹칠 수 있습니다. 같은 큐(스레드 1개)에 넣으면 리뷰 → 판정 순서가 지켜집니다. `timer`는 "몇 초 뒤에 **큐에 넣기**"만 합니다.

### 코드: `GitLabWebhookController.java` 고치기

컨트롤러에서 큐 관련 코드(`queue`, `inFlight`, `reviewInBackground`, `tellFailure`, `rootCause`, `shutdown`)를 **지우고** `ReviewQueue`를 씁니다. 바뀌는 부분은 두 곳입니다. (실습 2까지 넣은 **전체 모양**은 문서 뒤쪽 "컨트롤러 완성 모양"에 있습니다.)

**① 필드와 생성자**

```java
    private final MrReviewBot bot;
    private final GitLabApi api;
    private final ReviewQueue queue;          // ← 바뀜: ExecutorService·inFlight 대신
    private final byte[] secret;

    public GitLabWebhookController(MrReviewBot bot, GitLabApi api, ReviewQueue queue,
                                   @Value("${gitlab.webhook-secret}") String secret) {
        this.bot = bot;
        this.api = api;
        this.queue = queue;
        this.secret = secret.getBytes(StandardCharsets.UTF_8);
    }
```

**② `webhook()` 의 검사 3 이후**

```java
        // 검사 3 + 큐에 넣기. ReviewQueue 가 중복을 막는다
        String key = body.key();
        long projectId = body.project().id();
        long iid = body.attributes().iid();
        if (!queue.review(key, projectId, iid, body.attributes().action() + " by " + body.user().username())) {
            log.info("[webhook] 건너뜀: 이미 큐에 있다 ({})", key);
            return ignored("이미 큐에 있다");
        }
        log.info("[webhook] 큐에 넣음: {} ({} by {})", key, body.attributes().action(), body.user().username());
        return ResponseEntity.accepted().body(Map.of("status", "queued", "key", key));
```

### 실행

1. 앱을 재시작합니다.
2. MR 설명을 조금 고쳐 저장합니다 (update 웹훅이 옵니다).
3. 로그를 봅니다.

```
[queue] 리뷰 넣음: 16!2@7c35c40… (update by gitlab-jenkins)
[webhook] 큐에 넣음: 16!2@7c35c40… (update by gitlab-jenkins)
[bot] 16!2 판정: 해결 안 된 HIGH …개
[queue] 16!2@7c35c40… → SKIPPED 이 커밋(7c35c406)은 이미 리뷰했다
```

이미 리뷰한 커밋이라 리뷰(LLM)는 건너뛰고 판정만 다시 합니다. 15-1과 같은 동작이면 성공입니다.

> [!todo] 결과 (같이 확인)
> (실습하며 채우기)

---

## 실습 2. 댓글이 달리면 바로 다시 판정: Note Hook

> [!example] 완성하면
> HIGH 줄 댓글에 답글을 달면서 **Resolve thread** 를 체크하면, **약 5초 뒤** `ai-review` 색상이 빨강 → 초록으로 바뀝니다. curl이 필요 없습니다.

### Note Hook 본문은 이렇게 생겼다

MR 웹훅과 **모양이 다릅니다.** 그래서 `MergeRequestEvent`로 받으면 안 됩니다.

```json
{
  "object_kind": "note",
  "user":    { "username": "gitlab-jenkins" },
  "project": { "id": 16 },
  "object_attributes": {
    "noteable_type": "MergeRequest",
    "note": "고쳤습니다",
    "system": false,
    "type": "DiffNote",
    "discussion_id": "a1b2…"
  },
  "merge_request": {
    "iid": 2,
    "state": "opened",
    "last_commit": { "id": "7c35c406…" }
  }
}
```

| 칸 | 봇이 이걸로 하는 일 |
| --- | --- |
| `object_attributes.noteable_type` | `MergeRequest`일 때만 봅니다. 이슈, 커밋 댓글은 무시 |
| `object_attributes.system` | GitLab 자동 기록("커밋 추가함" 등)은 무시 |
| `user.username` | **봇 자신이 단 댓글이면 무시** (아래 경고) |
| `merge_request.iid`, `last_commit.id` | 어느 MR의 어느 커밋을 판정할지 |
| `object_attributes.note` | 댓글 본문. `ai-review retry` 명령인지만 봅니다 (실습 4). 그 밖의 내용은 판정과 상관없습니다 |

> [!warning] `MergeRequestEvent`로 받으면 400이 납니다
> Note Hook의 `object_attributes`에는 `iid`가 없습니다. `MergeRequestEvent.Attributes.iid`는 `long`(기본형)이라 null을 못 받고 Jackson 3가 실패합니다. 15-1에서 두 번 본 `Cannot map null into type …`과 같은 문제입니다. 그래서 **입구(메서드)를 나누고 본문 레코드도 따로** 만듭니다.

> [!warning] Comments를 켜면 **봇이 단 댓글에도** Note Hook이 옵니다
> 봇이 줄 댓글 5개와 요약 하나를 달면 Note Hook이 6번 옵니다. 거르지 않으면 리뷰 도중에 판정이 돌아서, HIGH 줄 댓글을 다 달기도 전에 초록을 붙일 수 있습니다. 그래서 **봇이 단 댓글은 거릅니다** (`skipReason`).

### 흐름

```mermaid
sequenceDiagram
    participant 사람
    participant G as GitLab
    participant C as 컨트롤러
    participant Q as ReviewQueue
    사람->>G: HIGH 댓글에 답글 + Resolve
    G->>C: Note Hook
    C->>C: 거르기 (MR 댓글? 자동 기록? 봇? 열린 MR?)
    C->>Q: judge(…, 5초 뒤)
    C-->>G: 202
    Note over Q: 5초 기다림<br>(Resolve 반영 시간)
    Q->>Q: 판정 → 남은 HIGH 0 → success
```

> [!question] 왜 5초 기다리나: 같이 확인할 것
> 화면에서 "답글 + Resolve thread 체크"를 하면 GitLab 안에서 **댓글 만들기**와 **Resolve** 두 가지가 일어납니다. Note Hook이 Resolve 반영 **전에** 나가면, 바로 판정할 경우 아직 Resolve 안 된 것으로 셉니다.
> 이 순서는 **아직 확인하지 않았습니다** (같이 확인하기 2). 그래서 일단 5초 늦춰 판정합니다. 그래도 놓치면 실습 3의 주기 점검이 2분 안에 잡습니다.

### 코드 1: 새 파일 `NoteEvent.java`

```java
package com.brunosong.springai.gitlab;

import com.fasterxml.jackson.annotation.JsonProperty;

/**
 * GitLab "Note Hook"(댓글 웹훅) 본문 중 봇이 쓰는 칸만 옮긴 것.
 * MR 웹훅과 모양이 달라서 MergeRequestEvent 로 받으면 안 된다 (object_attributes 에 iid 가 없다).
 * 빠질 수 있는 칸은 기본형으로 받지 않는다 (Jackson 3 은 null → 기본형이면 실패).
 */
public record NoteEvent(
        @JsonProperty("object_kind") String objectKind,
        User user,
        Project project,
        @JsonProperty("object_attributes") Attributes attributes,
        @JsonProperty("merge_request") MergeRequest mergeRequest) {   // MR 댓글이 아니면 null

    public record User(String username) {}

    public record Project(long id) {}

    public record Attributes(
            @JsonProperty("noteable_type") String noteableType,   // MergeRequest, Issue, Commit, Snippet
            String note,                                          // 댓글 본문
            Boolean system) {}                                    // GitLab 자동 기록이면 true

    public record MergeRequest(
            long iid,
            String state,
            @JsonProperty("last_commit") Commit lastCommit) {}

    public record Commit(String id) {}

    /** 사람이 리뷰를 다시 부르는 명령. "/" 로 시작하면 GitLab 퀵 액션으로 읽힐 수 있어 피한다 */
    public static final String RETRY = "ai-review retry";

    /** 판정할 댓글이 아니면 그 이유, 판정할 거면 null */
    public String skipReason(String botName) {
        if (attributes == null || project == null || mergeRequest == null
                || !"MergeRequest".equals(attributes.noteableType())) {
            return "MR 댓글이 아니다";
        }
        if (Boolean.TRUE.equals(attributes.system())) {
            return "GitLab 자동 기록이다";
        }
        if (user != null && botName.equals(user.username())) {
            return "봇이 단 댓글이다";          // 안 거르면 리뷰 도중에 판정이 돈다
        }
        if (!"opened".equals(mergeRequest.state())) {
            return "열린 MR 이 아니다 (" + mergeRequest.state() + ")";
        }
        return null;
    }

    public boolean isRetry() {
        return attributes.note() != null && attributes.note().strip().equalsIgnoreCase(RETRY);
    }

    public String head() {
        return mergeRequest.lastCommit() == null ? "?" : mergeRequest.lastCommit().id();
    }

    public String key() {
        return ReviewQueue.key(project.id(), mergeRequest.iid(), head());
    }
}
```

### 코드 2: `GitLabApi`에 "나는 누구인가" 추가

봇 자신의 댓글을 거르려면 봇 이름을 알아야 합니다. 이름(`group_27_bot_…`)을 설정 파일에 적어 두면 토큰을 바꿀 때마다 고쳐야 합니다. 그래서 **토큰에게 직접 묻습니다** (`GET /user`). 한 번 물으면 기억해 둡니다.

```java
    /** 토큰의 주인 */
    public record User(String username) {}

    private volatile String me;

    /** 이 토큰의 사용자 이름 (그룹 토큰이면 group_27_bot_…). 처음 한 번만 묻는다 */
    public String me() {
        if (me == null) {
            me = http.get().uri("/user").retrieve().body(User.class).username();
        }
        return me;
    }
```

### 코드 3: 컨트롤러에 Note Hook 입구

같은 주소(`/gitlab/webhook`)에 **헤더 조건만 다른** 메서드를 하나 더 둡니다. Spring은 조건이 더 구체적인 쪽(`X-Gitlab-Event=Note Hook`)으로 보냅니다. 나머지 이벤트는 전처럼 기존 `webhook()`으로 갑니다.

```java
    /** 댓글 웹훅. 사람이 답글을 달면 몇 초 뒤 판정을 다시 한다 (Resolve 만으로는 웹훅이 안 온다) */
    @PostMapping(value = "/webhook", headers = "X-Gitlab-Event=Note Hook")
    public ResponseEntity<Map<String, Object>> noteHook(
            @RequestHeader(value = "X-Gitlab-Token", required = false) String token,
            @RequestBody NoteEvent body) {

        if (!isFromGitLab(token)) {
            log.warn("[webhook] 토큰이 맞지 않는 요청을 거절했다");
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(Map.of("status", "rejected"));
        }

        String skip = body.skipReason(api.me());
        if (skip != null) {
            log.info("[webhook] 댓글 건너뜀: {}", skip);
            return ignored(skip);
        }

        long projectId = body.project().id();
        long iid = body.mergeRequest().iid();
        String key = body.key();

        // 실습 4: 사람이 "ai-review retry" 라고 쓰면 리뷰를 다시 넣는다
        if (body.isRetry()) {
            boolean added = queue.retry(key, projectId, iid, "retry 댓글 by " + body.user().username());
            return ResponseEntity.accepted().body(Map.of("status", added ? "queued" : "already-queued", "key", key));
        }

        if (queue.busy(key)) {
            log.info("[webhook] 댓글 건너뜀: 리뷰 중이다 → 리뷰 끝에 판정한다 ({})", key);
            return ignored("리뷰 중이다");
        }
        queue.judge(key, projectId, iid, body.head(), 5, "댓글 by " + body.user().username());
        return ResponseEntity.accepted().body(Map.of("status", "judge-queued", "key", key));
    }
```

### 코드 읽기

| 줄 | 하는 일 |
| --- | --- |
| `headers = "X-Gitlab-Event=Note Hook"` | Note Hook만 이 메서드로 옵니다. MR 웹훅은 기존 `webhook()`으로 |
| `body.skipReason(api.me())` | 이슈 댓글, 자동 기록, **봇 자신의 댓글**, 닫힌 MR을 거릅니다 |
| `body.isRetry()` | 실습 4에서 씁니다. 지금은 넣어만 둡니다 |
| `queue.busy(key)` | 그 커밋을 리뷰하는 중이면 판정하지 않습니다. 리뷰가 끝날 때 판정이 돌아갑니다 |
| `queue.judge(…, 5, …)` | 5초 뒤 판정을 큐에 넣습니다 |

`POST /gitlab/judge`는 **그대로 둡니다.** 손으로 부를 일은 거의 없어지지만 확인용으로 남겨 두면 편합니다.

### GitLab 설정: 이제 Comments 켜기

코드를 다 넣고 앱을 재시작한 **다음에** 켭니다.

`ai-review-lab/member-api` (와 `order-api`) → **Settings → Webhooks** → 기존 웹훅 **Edit**

| 칸 | 값 |
| --- | --- |
| Trigger | **Merge request events** 체크 (그대로) + **Comments** 체크 (새로 켬) |

→ **Save changes**. Secret token 칸은 비워 두면 기존 값이 유지됩니다.

### 실행

1. HIGH 줄 댓글 하나에 아무 답글이나 쓰고 **Resolve thread** 를 체크한 뒤 **Reply**
2. 로그를 봅니다.

```
[webhook] 댓글 건너뜀: …          ← 봇 댓글이면 이렇게
[queue] 5초 뒤 판정: 16!2@7c35c40… (댓글 by gitlab-jenkins)
[bot] 16!2 판정: 해결 안 된 HIGH 2개    ← 남은 게 있으면 빨강 그대로, 0개면 초록
```

> [!todo] 결과 (같이 확인)
> (실습하며 채우기)

---

## 실습 3. 봇이 스스로 둘러보기: 주기 점검 `MergeGuard`

> [!example] 완성하면
> 답글 없이 **Resolve만** 눌러도 2분 안에 초록. 리뷰가 실패해 파랑에서 멈춘 MR, 앱이 꺼져 있던 동안 push된 MR도 2분 안에 리뷰가 다시 돌아갑니다.

### 흐름

```mermaid
sequenceDiagram
    participant T as 스케줄러 (2분마다)
    participant G as MergeGuard
    participant A as GitLab API
    participant Q as ReviewQueue
    T->>G: sweep()
    G->>A: 열린 MR 목록
    loop MR 마다
        G->>A: head 커밋의 ai-review 색상
        alt failed
            G->>Q: judge (다시 세기)
        else running · 없음
            G->>Q: review (리뷰 다시)
        else success
            Note over G: 할 일 없음
        end
    end
```

### 먼저 생각할 것: 2분마다 빨강을 또 붙이면?

주기 점검은 빨강인 MR을 2분마다 다시 판정합니다. 남은 HIGH가 그대로면 또 `failed`를 붙이게 됩니다. 그런데 15-1 10절에서 봤듯 GitLab은 **이미 끝난 상태(`failed`)에 다시 보내면 잡을 새로 하나 쌓습니다.** 2분마다면 하루에 수백 개입니다.

그래서 `judge()`를 고칩니다. **지금 붙어 있는 색상, 설명과 같으면 보내지 않습니다.** 그러면 판정을 몇 번 돌려도 결과가 같고, GitLab에 흔적도 안 늘어납니다(멱등).

### 코드 1: `GitLabApi`에 읽기 두 개

```java
    /** 열린 MR 목록에서 쓰는 칸 */
    public record OpenMergeRequest(
            @JsonProperty("project_id") long projectId,
            long iid,
            String sha,              // head 커밋
            boolean draft) {}

    /** 커밋 상태 하나 */
    public record CommitStatus(String name, String status, String description) {}

    /** 토큰이 볼 수 있는 열린 MR 전부 (그룹 토큰이면 그룹 안 모든 프로젝트). 100개까지 */
    public List<OpenMergeRequest> openMergeRequests() {
        return http.get()
                .uri("/merge_requests?scope=all&state=opened&per_page=100")
                .retrieve()
                .body(new ParameterizedTypeReference<>() {});
    }

    /** 커밋의 ai-review 상태. 없으면 null. GitLab 은 이름마다 마지막 것만 돌려준다 */
    public CommitStatus aiReviewStatus(long projectId, String sha) {
        List<CommitStatus> list = http.get()
                .uri("/projects/{id}/repository/commits/{sha}/statuses?name=ai-review", projectId, sha)
                .retrieve()
                .body(new ParameterizedTypeReference<>() {});
        return list == null || list.isEmpty() ? null : list.get(0);
    }
```

| API | 돌려주는 것 (예) |
| --- | --- |
| `GET /merge_requests?scope=all&state=opened` | `[{"project_id":16,"iid":2,"sha":"7c35c406…","draft":false,…}]` |
| `GET /projects/16/repository/commits/7c35c406…/statuses?name=ai-review` | `[{"name":"ai-review","status":"failed","description":"해결 안 된 HIGH 3개",…}]` |

> [!info] `scope=all` 을 꼭 붙입니다
> 기본값(`created_by_me`)은 **토큰 주인이 만든** MR만 줍니다. 봇은 MR을 만들지 않으니 빈 목록이 나옵니다. `all`이라야 볼 수 있는 MR 전부가 나옵니다.

### 코드 2: `MrReviewBot.judge()` 고치기 (같으면 안 붙이기)

```java
    public long judge(long projectId, long iid, String head) {
        GitLabApi.MergeRequest now = api.mergeRequest(projectId, iid);
        if (!head.equals(now.diffRefs().headSha())) return -1;    // 그사이 새 커밋 → 그 커밋의 리뷰가 판정한다

        long open = api.notes(projectId, iid).stream().filter(MrReviewBot::isOpenHigh).count();
        String state = open > 0 ? "failed" : "success";
        String description = open > 0 ? "해결 안 된 HIGH " + open + "개" : "해결 안 된 HIGH 없음";

        // 주기 점검이 2분마다 부른다 → 지금과 같으면 붙이지 않는다 (끝난 상태에 또 붙이면 잡이 쌓인다)
        GitLabApi.CommitStatus current = api.aiReviewStatus(projectId, head);
        if (current != null && state.equals(current.status()) && description.equals(current.description())) {
            return open;
        }
        api.commitStatus(projectId, now, state, description);
        log.info("[bot] {}!{} 판정: 해결 안 된 HIGH {}개", projectId, iid, open);
        return open;
    }
```

| 바뀐 곳 | 왜 |
| --- | --- |
| `state`, `description`을 먼저 정합니다 | 지금 붙어 있는 상태와 비교하려고 |
| `aiReviewStatus` 와 비교 | 색상과 설명이 같으면 GitLab에 아무것도 안 보냅니다. "HIGH 3개 → 2개"처럼 설명이 바뀌면 보냅니다 |
| `log.info`는 붙일 때만 | 2분마다 같은 로그가 쌓이지 않게 |

### 코드 3: 새 파일 `MergeGuard.java`

```java
package com.brunosong.springai.gitlab;

import lombok.extern.slf4j.Slf4j;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.List;

/**
 * 주기 점검 (안전망). 웹훅이 안 오거나(Resolve), 받았다가 잃어버려도(재시작·실패) 몇 분 안에 바로잡는다.
 * 열린 MR 마다 head 커밋의 ai-review 상태(색상)를 보고:
 *   failed  (빨강) → 판정 다시 (사람이 Resolve 했을 수 있다)
 *   running (파랑) → 리뷰 중이 아닌데 running 이면 멈춘 것 → 리뷰 다시
 *   없음         → 웹훅을 놓쳤다 → 리뷰
 *   success (초록) → 할 일 없음
 * LLM 은 부르지 않는다. 리뷰를 "큐에 넣기"만 한다.
 */
@Slf4j
@Component
public class MergeGuard {

    private final GitLabApi api;
    private final ReviewQueue queue;

    public MergeGuard(GitLabApi api, ReviewQueue queue) {
        this.api = api;
        this.queue = queue;
    }

    @Scheduled(initialDelayString = "PT30S", fixedDelayString = "${gitlab.guard-interval:PT2M}")
    public void sweep() {
        List<GitLabApi.OpenMergeRequest> mrs;
        try {
            mrs = api.openMergeRequests();
        } catch (Exception e) {
            log.warn("[guard] 열린 MR 목록을 못 받았다: {}", e.toString());
            return;
        }
        log.debug("[guard] 열린 MR {}개 점검", mrs.size());

        for (GitLabApi.OpenMergeRequest mr : mrs) {
            try {
                check(mr);
            } catch (Exception e) {
                log.warn("[guard] {}!{} 점검 실패: {}", mr.projectId(), mr.iid(), e.toString());   // 하나가 실패해도 나머지는 본다
            }
        }
    }

    private void check(GitLabApi.OpenMergeRequest mr) {
        if (mr.draft()) return;
        String key = ReviewQueue.key(mr.projectId(), mr.iid(), mr.sha());
        if (queue.busy(key)) return;                                     // 리뷰 중 → 리뷰 끝에 판정한다

        GitLabApi.CommitStatus st = api.aiReviewStatus(mr.projectId(), mr.sha());
        String status = st == null ? "none" : st.status();

        switch (status) {
            case "failed" -> queue.judge(key, mr.projectId(), mr.iid(), mr.sha(), 0, "점검: 🔴 다시 세기");
            case "none", "running", "pending" -> {
                if (queue.failures(key) >= ReviewQueue.MAX_FAILURES) return;   // 실습 4: 사람에게 맡긴다
                log.info("[guard] {} ai-review {} 인데 리뷰 중이 아니다 → 리뷰", key, status);
                queue.review(key, mr.projectId(), mr.iid(), "점검: ai-review " + status);
            }
            default -> { }                                               // success, canceled
        }
    }
}
```

### 코드 4: 스케줄러 켜기

`SpringaiApplication.java`

```java
import org.springframework.scheduling.annotation.EnableScheduling;

@SpringBootApplication
@EnableScheduling            // ← 추가: @Scheduled 가 이것 없이는 돌지 않는다
public class SpringaiApplication {
```

(선택) 간격을 바꾸려면 `application-local.yaml`:

```yaml
gitlab:
  guard-interval: PT2M      # ISO-8601 기간. 실습 중에는 PT30S 로 줄여 보면 빨리 확인된다
```

### 코드 읽기

| 부분 | 하는 일 |
| --- | --- |
| `if (mr.draft()) return;` | Draft(아직 작업 중인 초안) MR은 건너뜁니다. 작성자가 Mark as ready를 누르면 그때부터 봅니다 |
| `@Scheduled(initialDelayString = "PT30S", …)` | 앱이 뜨고 30초 뒤 처음 돌아갑니다. 시작하자마자 GitLab을 두드리지 않게 |
| `fixedDelayString = "${gitlab.guard-interval:PT2M}"` | 앞 점검이 **끝난 뒤** 2분 쉬고 다시. 점검이 길어져도 겹치지 않습니다 |
| `try` (목록) / `try` (MR마다) | GitLab이 잠깐 안 되거나 MR 하나가 이상해도 스케줄러가 죽지 않게 |
| `queue.busy(key)` | 리뷰 중인 커밋은 건드리지 않습니다 |
| `case "failed"` (빨강) | 판정을 다시. `judge()`가 같으면 안 붙이니 2분마다 불러도 괜찮습니다 |
| `case "none", "running", "pending"` | 리뷰를 다시. 이미 리뷰한 커밋이면 `review()`가 LLM 없이 판정만 하고 끝나니 괜찮습니다 |
| `queue.failures(key) >= MAX_FAILURES` | 실습 4. 같은 커밋이 계속 실패하면 더 넣지 않습니다 |

> [!warning] 봇 토큰은 그룹 토큰으로 둡니다
> `scope=all`은 **토큰이 볼 수 있는** MR 전부입니다. 그룹 토큰은 그룹 안만 보이니 괜찮습니다. 개인 토큰(PAT)으로 바꾸면 그 사람이 볼 수 있는 모든 프로젝트의 MR을 리뷰하기 시작합니다.

> [!note] 15-1 전에 리뷰한 MR
> `order-api` MR !1처럼 15-1 전에 리뷰해서 `ai-review` 색상이 **없는** MR도 점검에 걸립니다. 이미 리뷰한 커밋이라 리뷰는 건너뛰고 판정만 해서 색상이 처음 붙습니다. LLM은 안 부릅니다.

### 실행

1. 앱을 재시작합니다. 30초 뒤부터 2분마다 점검합니다.
2. HIGH 줄 댓글 하나를 **답글 없이 Resolve만** 누르고 최대 2분 기다립니다.
3. 로그: `[bot] 16!2 판정: 해결 안 된 HIGH …개` (개수가 바뀐 경우에만 찍힙니다)

> [!todo] 결과 (같이 확인)
> (실습하며 채우기)

---

## 실습 4. 실패해도 끝없이 반복하지 않기 + `ai-review retry`

> [!example] 완성하면
> 리뷰가 실패하면 주기 점검이 **2번까지** 자동으로 다시 시도합니다. 그래도 안 되면 멈추고 MR에 "`ai-review retry` 라고 댓글을 달아 주세요"라고 남깁니다. 사람이 그렇게 쓰면 다시 리뷰합니다.

### 왜 한도가 필요한가

15-1 실습에서 `Cannot map null into type int`로 리뷰가 실패했습니다. 이런 실패는 **다시 해도 또 실패**합니다(코드 버그). 주기 점검은 파랑을 보면 다시 리뷰하니, 한도가 없으면 **2분마다 리뷰 → 실패 → 실패 댓글**이 끝없이 반복됩니다. LLM 비용과 댓글이 같이 쌓입니다.

```mermaid
flowchart LR
    F1["1번째 실패<br>댓글: 자동 재시도 예정"] --> G1["점검이 다시 넣음"]
    G1 --> F2["2번째 실패<br>댓글: 재시도 멈춤 ·<br>ai-review retry 안내"]
    F2 --> STOP["점검이 더 넣지 않음<br>(running으로 잠긴 채)"]
    STOP -- "사람: ai-review retry 댓글" --> R["실패 횟수 지우고 리뷰"]
```

### 코드

새로 칠 코드는 없습니다. 실습 1~3에서 이미 다 넣었습니다. 어디에 있는지만 확인합니다.

| 어디 | 무엇 |
| --- | --- |
| `ReviewQueue.runReview` 의 catch | `failures.merge(key, 1, Integer::sum)`로 실패 횟수 +1. 성공하면 지웁니다 |
| `ReviewQueue.tellFailure` | 횟수에 따라 "자동 재시도 예정" / "`ai-review retry` 안내" 댓글 |
| `MergeGuard.check` | `failures(key) >= MAX_FAILURES`면 더 넣지 않습니다 |
| 컨트롤러 `noteHook` | `isRetry()`면 `queue.retry(...)`. 횟수를 지우고 넣습니다 |

> [!info] 실패 횟수는 메모리에만 있습니다
> 앱을 재시작하면 0으로 돌아가 다시 2번 시도합니다. 일부러 그렇게 둡니다. 재시작은 보통 코드를 고친 뒤라 다시 해 볼 만합니다.

---

## 컨트롤러 완성 모양 (실습 1~4)

`GitLabWebhookController.java` 전체 (`/review`, `/judge`는 그대로)

```java
package com.brunosong.springai.gitlab;

import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.Map;

/**
 * GitLab 웹훅을 받아 ReviewQueue 에 넣는다. 큐·중복·실패 처리는 ReviewQueue 가 한다.
 *   POST /gitlab/webhook (Merge Request Hook) : 리뷰
 *   POST /gitlab/webhook (Note Hook)          : 댓글 → 몇 초 뒤 판정 / "ai-review retry" → 리뷰 다시 (15-2)
 *   GET  /gitlab/review  : 사람이 손으로 돌려 본다 (기본 dry-run)
 *   POST /gitlab/judge   : 사람이 손으로 판정 (15-1, 확인용)
 */
@Slf4j
@RestController
@RequestMapping("/gitlab")
public class GitLabWebhookController {

    private final MrReviewBot bot;
    private final GitLabApi api;
    private final ReviewQueue queue;
    private final byte[] secret;

    public GitLabWebhookController(MrReviewBot bot, GitLabApi api, ReviewQueue queue,
                                   @Value("${gitlab.webhook-secret}") String secret) {
        this.bot = bot;
        this.api = api;
        this.queue = queue;
        this.secret = secret.getBytes(StandardCharsets.UTF_8);
    }

    // ========== MR 웹훅 ==========

    @PostMapping("/webhook")
    public ResponseEntity<Map<String, Object>> webhook(
            @RequestHeader(value = "X-Gitlab-Token", required = false) String token,
            @RequestHeader(value = "X-Gitlab-Event", required = false) String event,
            @RequestBody MergeRequestEvent body) {

        if (!isFromGitLab(token)) {
            log.warn("[webhook] 토큰이 맞지 않는 요청을 거절했다");
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(Map.of("status", "rejected"));
        }

        String skip = "Merge Request Hook".equals(event) ? body.skipReason() : "MR 이벤트가 아니다 (" + event + ")";
        if (skip != null) {
            log.info("[webhook] 건너뜀: {}", skip);
            return ignored(skip);
        }

        String key = body.key();
        String who = body.attributes().action() + " by " + body.user().username();
        if (!queue.review(key, body.project().id(), body.attributes().iid(), who)) {
            log.info("[webhook] 건너뜀: 이미 큐에 있다 ({})", key);
            return ignored("이미 큐에 있다");
        }
        log.info("[webhook] 큐에 넣음: {} ({})", key, who);
        return ResponseEntity.accepted().body(Map.of("status", "queued", "key", key));
    }

    // ========== 댓글 웹훅 (15-2) ==========

    @PostMapping(value = "/webhook", headers = "X-Gitlab-Event=Note Hook")
    public ResponseEntity<Map<String, Object>> noteHook(
            @RequestHeader(value = "X-Gitlab-Token", required = false) String token,
            @RequestBody NoteEvent body) {

        if (!isFromGitLab(token)) {
            log.warn("[webhook] 토큰이 맞지 않는 요청을 거절했다");
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(Map.of("status", "rejected"));
        }

        String skip = body.skipReason(api.me());
        if (skip != null) {
            log.info("[webhook] 댓글 건너뜀: {}", skip);
            return ignored(skip);
        }

        long projectId = body.project().id();
        long iid = body.mergeRequest().iid();
        String key = body.key();

        if (body.isRetry()) {
            boolean added = queue.retry(key, projectId, iid, "retry 댓글 by " + body.user().username());
            return ResponseEntity.accepted().body(Map.of("status", added ? "queued" : "already-queued", "key", key));
        }

        if (queue.busy(key)) {
            log.info("[webhook] 댓글 건너뜀: 리뷰 중이다 → 리뷰 끝에 판정한다 ({})", key);
            return ignored("리뷰 중이다");
        }
        queue.judge(key, projectId, iid, body.head(), 5, "댓글 by " + body.user().username());
        return ResponseEntity.accepted().body(Map.of("status", "judge-queued", "key", key));
    }

    private boolean isFromGitLab(String token) {
        return token != null && MessageDigest.isEqual(secret, token.getBytes(StandardCharsets.UTF_8));
    }

    private static ResponseEntity<Map<String, Object>> ignored(String reason) {
        return ResponseEntity.ok(Map.of("status", "ignored", "reason", reason));
    }

    // ========== 손으로 돌려 보기 ==========

    @GetMapping("/review")
    public MrReviewBot.Result review(@RequestParam long project, @RequestParam long mr,
                                     @RequestParam(defaultValue = "true") boolean dryRun) {
        return bot.review(project, mr, dryRun);
    }

    @PostMapping("/judge")
    public Map<String, Object> judge(@RequestParam long project, @RequestParam long mr) {
        String head = api.mergeRequest(project, mr).diffRefs().headSha();
        return Map.of("openHigh", bot.judge(project, mr, head));
    }
}
```

---

## 같이 확인하기

노트북 부담을 줄이려고 **테스트용 GitLab은 따로 띄우지 않습니다.** 지금 쓰는 GitLab(`localhost:8090`)의 `member-api` MR !2로 합니다. 하나씩 해 보고 결과를 아래 칸에 채웁니다.

| # | 해 볼 것 | 기대 | 확인할 곳 |
| --- | --- | --- | --- |
| 1 | 봇 리뷰가 도는 동안 (봇이 줄 댓글을 답니다) | `[webhook] 댓글 건너뜀: 봇이 단 댓글이다`. 리뷰 도중 판정 없음 | 앱 로그 |
| 2 | HIGH 댓글에 답글 + Resolve thread 체크 → Reply | 5초 뒤 판정. Resolve가 반영된 개수가 나옵니다 | 앱 로그 `판정: 해결 안 된 HIGH N개` |
| 3 | 답글 없이 Resolve만 | 댓글 웹훅 없음 → 2분 안에 점검이 판정 | 앱 로그 `[bot] … 판정` |
| 4 | 빨강인 채로 2분 이상 둡니다 | `ai-review` 잡이 **늘지 않습니다** | MR → Pipelines, 잡 개수 |
| 5 | 앱을 끄고 → 새 커밋 push → 앱을 켭니다 | 2분 30초 안에 `[guard] … none … → 리뷰` | 앱 로그 |
| 6 | MR에 `ai-review retry` 댓글 | `[queue] 리뷰 넣음 … (retry 댓글 by …)` | 앱 로그 |

> [!todo] 확인 결과
> | # | 결과 | 메모 |
> | --- | --- | --- |
> | 1 | | |
> | 2 | | 답글과 Resolve 중 어느 게 먼저 반영됐나요? 5초가 필요했나요? |
> | 3 | | |
> | 4 | | |
> | 5 | | |
> | 6 | | |

---

## 정리

| 문제 (15-1) | 15-2의 해결 | 코드 |
| --- | --- | --- |
| Resolve 뒤 curl 필요 | 답글 → Note Hook → 5초 뒤 판정 | `NoteEvent`, 컨트롤러 `noteHook` |
| 답글 없이 Resolve | 2분마다 빨강 MR을 다시 셉니다 | `MergeGuard` `case "failed"` |
| 리뷰 실패로 파랑에서 멈춤 | 2분마다 "파랑인데 리뷰 중 아님" → 다시 리뷰 (2번까지) | `MergeGuard`, `ReviewQueue.failures` |
| 재시작으로 큐 유실 | 2분마다 "색상 없음" → 리뷰 | `MergeGuard` `case "none"` |
| 2분마다 같은 색상을 또 붙임 | 지금과 같으면 안 붙입니다 | `judge()` + `aiReviewStatus` |
| 리뷰 도중 봇 댓글로 판정 | 봇 자신의 댓글은 거릅니다 | `NoteEvent.skipReason(api.me())` |

> [!important] 이번 장의 생각 하나
> **알림(웹훅)은 빠르지만 놓칠 수 있고, 점검(polling)은 느리지만 놓치지 않습니다.** 실무 시스템은 둘을 같이 씁니다. 그리고 점검이 같은 일을 몇 번이고 다시 해도 괜찮도록 **판정과 리뷰를 멱등으로** 만듭니다.

## 자주 하는 실수

> [!failure] 코드보다 먼저 GitLab Comments를 켭니다
> 기존 `webhook()`이 Note Hook 본문을 `MergeRequestEvent`로 받다가 400이 납니다. 실패가 쌓이면 GitLab이 웹훅을 꺼서 MR 리뷰까지 멈출 수 있습니다. **실습 2 코드 → 재시작 → Comments 켜기** 순서로 합니다.

> [!failure] Note Hook을 `MergeRequestEvent`로 받습니다
> 모양이 달라서 `iid`(기본형)에서 Jackson 3가 실패합니다 → 400. 입구(헤더 조건)와 레코드를 나눕니다.

> [!failure] 봇이 단 댓글을 거르지 않습니다
> 리뷰 중 봇이 줄 댓글을 달 때마다 판정이 돌아, HIGH를 다 달기도 전에 초록이 될 수 있습니다.

> [!failure] `@EnableScheduling`을 빠뜨립니다
> 에러 없이 **조용히 안 돌아갑니다.** 로그에 `[guard]`가 한 번도 안 나오면 이것부터 봅니다.

> [!failure] 같은 색상을 매번 붙입니다
> 끝난 상태에 다시 보내면 GitLab이 잡을 쌓습니다. 2분마다면 하루 수백 개.

> [!failure] 실패 재시도에 한도가 없습니다
> 코드 버그로 인한 실패는 다시 해도 실패합니다. 2분마다 LLM 호출 + 실패 댓글이 쌓입니다.

> [!failure] `scope=all`을 빠뜨립니다
> 기본값은 "내가 만든 MR"이라 봇에게는 빈 목록이 옵니다. 점검이 아무것도 안 하는데 에러도 없습니다.

## 확인 문제

> [!question]- 1. Note Hook과 주기 점검을 둘 다 쓰는 이유는?
> Note Hook은 답글이 달리면 바로 오지만, 답글 없이 Resolve만 누르면 오지 않습니다(Resolve는 웹훅이 없습니다). 주기 점검은 늦지만(최대 2분) 웹훅과 상관없이 GitLab의 지금 상태를 직접 보니 놓치지 않습니다. 빠른 길과 놓치지 않는 길을 같이 둡니다.

> [!question]- 2. 주기 점검이 "파랑인데 리뷰 중이 아니다"를 멈춘 것으로 보는 근거는?
> 봇은 리뷰를 시작할 때 `inFlight`에 넣고 파랑을 붙이고, 끝날 때(실패해도) `inFlight`에서 뺍니다. 그러니 리뷰하는 동안은 항상 `inFlight`에 있습니다. 파랑인데 `inFlight`에 없으면 리뷰가 예외로 끝났거나 앱이 재시작되어 잃어버린 것입니다.

> [!question]- 3. `judge()`가 "지금과 같으면 안 붙이게" 바꾼 이유는?
> 주기 점검이 빨강 MR을 2분마다 다시 판정합니다. 끝난 상태(`failed`)에 같은 상태를 다시 보내면 GitLab이 잡을 새로 쌓아서 하루에 수백 개가 됩니다. 같으면 보내지 않으니 몇 번 불러도 결과가 같습니다(멱등).

> [!question]- 4. 큐를 컨트롤러에서 `ReviewQueue`로 꺼낸 이유는?
> 웹훅(컨트롤러)뿐 아니라 주기 점검(`MergeGuard`)도 리뷰와 판정을 넣어야 합니다. 두 곳이 **같은 큐와 같은 `inFlight`** 를 써야 중복을 막고 한 번에 하나씩 돌릴 수 있습니다. 컨트롤러는 HTTP를 받는 곳이라 다른 클래스가 부르기에 맞지 않습니다.

> [!question]- 5. 고친 커밋 없이 HIGH 댓글에 "해결됐습니다"라고 답글만 달았습니다. 머지 버튼은 풀리나요?
> 안 풀립니다. Note Hook이 와서 판정은 다시 돌지만, 판정은 댓글 **내용**을 읽지 않고 스레드의 **Resolve 여부**만 셉니다. Resolve thread를 체크해야 0개가 되어 초록이 됩니다. 반대로 커밋이 없어도 Resolve만 하면 풀립니다. 봇이 잘못 짚은 HIGH도 사람이 넘길 수 있게 일부러 이렇게 만들었습니다.

> [!question]- 6. GitLab의 Comments 웹훅을 실습 1보다 먼저 켜면 안 되는 이유는?
> 기존 `webhook()`은 본문을 `MergeRequestEvent`로 받습니다. Note Hook에는 `iid`가 없어 변환에서 실패하고 GitLab은 댓글마다 400을 받습니다. 실패가 쌓이면 웹훅이 자동으로 꺼질 수 있습니다. `noteHook` 입구를 먼저 만든 뒤 켭니다.

## 실습 체크리스트

- [ ] 실습 1: `ReviewQueue` 만들고 컨트롤러 고치기 → 앱 띄워 전처럼 리뷰되는지
- [ ] 실습 2: `NoteEvent`, `GitLabApi.me()`, 컨트롤러 `noteHook` → 앱 재시작
- [ ] 실습 2 끝: GitLab 웹훅에 **Comments** 켜기
- [ ] 실습 3: `GitLabApi` 읽기 2개, `judge()` 고치기, `MergeGuard`, `@EnableScheduling`
- [ ] 같이 확인하기 1~6

## 그래도 남는 것 (다음에)

| 할 일 | 왜 |
| --- | --- |
| 작성자 본인 Resolve는 세지 않기 | 지금은 작성자가 자기 HIGH를 Resolve해도 풀립니다. discussion의 `resolved_by`를 봅니다 |
| HIGH 기준 다잡기 | 작은 모델이 MEDIUM을 HIGH로 올립니다(15-1 5-1 결과). 프롬프트에 HIGH 정의, 또는 "HIGH + 보안"만 막기 |
| 급할 때 끄는 스위치 | 라벨 `no-ai-review`가 붙은 MR은 초록 |
| 큐를 DB로 | 지금은 재시작 뒤 점검이 다시 잡아 주지만, 순서와 이력이 남지 않습니다 |
| 열린 MR이 100개 넘을 때 | `openMergeRequests()`에 페이지 넘기기 (`notes()`처럼 `X-Next-Page`) |

## 내가 부딪힌 것

> [!todo] 실습하며 겪은 문제
> (실습하면서 채우기)

---

## 다음 단계

```mermaid
flowchart LR
    C15["15 GitLab MR 봇"] --> C151["15-1 머지 막기"]
    C151 --> C152["15-2 실무 마무리<br>지금 여기"]
    C152 --> C16["16 리서치"]
    style C152 stroke-width:3px
```

---

이전: [[Spring AI 15-1 GitLab MR 머지 막기]] | 다음: [[Spring AI 16 평가와 관측]] | 목차: [[Spring AI 학습 로드맵]]
