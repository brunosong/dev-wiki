# Spring AI 15-1 GitLab MR 머지 막기

> [!info] 문서 정보
> - **상태**: 진행 중
> - **패키지**: `com.brunosong.springai.gitlab` (15장 코드에 덧붙입니다)
> - **목차**: [[Spring AI 학습 로드맵]], 이전 [[Spring AI 15 GitLab MR 리뷰 봇]]

> [!abstract] 이 문서를 한 문장으로
> 봇이 MR 파이프라인에 **신호등 하나(`ai-review`)** 를 끼워 넣습니다. 해결 안 된 HIGH 지적이 남아 있으면 빨간불을 켜고, GitLab은 빨간불이 있으면 머지 버튼을 잠급니다.

> [!warning] 먼저 15장을 끝냅니다
> 웹훅 → 리뷰 → 줄 댓글까지 동작하는 15장 코드(`GitLabApi`, `MrReviewBot`, `GitLabWebhookController`)에 메서드 몇 개를 **덧붙입니다.** 아래 코드는 저장소에 아직 없습니다. 직접 넣으면서 따라 합니다.

---

## 들어가며

15장 봇은 **말만 합니다.** "여기 SQL 주입이 있어요"라고 댓글을 달아도, 작성자가 무시하고 머지 버튼을 누르면 그대로 들어갑니다.

그럼 봇이 머지 버튼을 직접 잠글 수 있을까요? **없습니다.** GitLab에는 "봇아, 이 버튼 잠가 줘" 같은 API가 없습니다. 대신 GitLab은 머지 버튼을 열지 말지 정할 때 **파이프라인이 초록불인지**를 볼 수 있습니다. 그래서 이렇게 합니다.

> **GitLab이 이미 보고 있는 신호등(파이프라인) 안에, 봇이 자기 신호등을 하나 끼워 넣습니다.**

```mermaid
flowchart LR
    subgraph before["지금 (15장)"]
        B1["봇: 댓글만 단다"] --> B2["머지 버튼<br>항상 열림"]
    end
    subgraph after["이번 (15-1)"]
        A1["봇: 댓글 + 신호등"] --> A2{"신호등이<br>모두 초록?"}
        A2 -- "예" --> A3["열림"]
        A2 -- "아니오" --> A4["잠김"]
    end
```

## 먼저 완성품부터 보자

MR 화면의 **Pipelines** 탭에 `ai-review`라는 잡이 하나 더 보입니다. 이 잡의 색이 곧 봇의 판정입니다.

| 상황 | `ai-review` 신호등 | 머지 버튼 |
| --- | --- | --- |
| 봇이 리뷰하는 중 | 파랑 "AI 리뷰 중" | 잠김 |
| 해결 안 된 HIGH 줄 댓글이 있습니다 | 빨강 "해결 안 된 HIGH 2개" | 잠김 |
| HIGH 줄 댓글을 모두 **Resolve** 했습니다 | 초록 "해결 안 된 HIGH 없음" | 열림 |

```mermaid
flowchart LR
    P["push / MR 열기"] --> R["파랑 리뷰 중"]
    R --> J{"남은 HIGH<br>줄 댓글?"}
    J -- "1개 이상" --> F["빨강 잠김"]
    J -- "0개" --> S["초록 열림"]
    F -- "사람이 Resolve<br>→ 다시 판정" --> J
```

> [!important] "고쳤다"의 신호는 Resolve 버튼입니다
> 코드를 고치고 push만 해서는 풀리지 않습니다. 봇은 "정말 고쳐졌는지"를 확실히 알 방법이 없습니다. 그래서 **사람이 줄 댓글의 Resolve를 누르는 것**을 "해결됨" 신호로 씁니다. 오탐(봇이 틀린 지적)일 때도 Resolve를 누르면 됩니다.

## 이 문서에서 배우는 것

| 질문 | 답이 있는 곳 |
| --- | --- |
| 봇이 어떻게 머지 버튼을 잠그나요? | 1절 |
| 무엇을 세서 빨간불을 켜나요? | 2절 |
| 신호등을 어느 파이프라인에 꽂나요? | 3절 |
| 리뷰가 끝나기 전에 머지되는 틈은? | 4절 |
| Resolve 하면 어떻게 풀리나요? | 5절 |
| 막혔을 때 작성자는 뭘 하나요? 언제 Resolve 하나요? | 5-1절 |
| 코드 | 6~9절 |
| push 한 번에 코드가 어떤 순서로 도나요? 파이프라인에 잡은 어떻게 넣었나요? | 9-1절 |
| 웹훅에 바로 답하는 이유, 잡 색이 바뀌는 때, CI 없는 프로젝트는? | 9-1절 뒷부분 |

## 용어 정리

| 용어                          | 뜻                                                                                                    |
| --------------------------- | ---------------------------------------------------------------------------------------------------- |
| **파이프라인**                   | 커밋 하나에 대해 도는 검사들의 묶음. 잡(job)이 여러 개 들어 있습니다. 잡이 **하나라도 실패하면** 파이프라인 전체가 실패                              |
| **커밋 상태** (Commit status)   | 밖에서 API로 "이 커밋의 ○○ 검사는 성공/실패"를 붙이는 기능. 붙이면 파이프라인 안에 **잡 하나처럼** 보입니다. 이 문서의 "신호등"                      |
| **Pipelines must succeed**  | 프로젝트 설정. 켜면 "MR의 파이프라인이 성공해야만 머지 가능". 무료판(CE)에 있습니다                                                    |
| **head 커밋**                 | MR 소스 브랜치의 맨 마지막 커밋                                                                                  |
| **head 파이프라인**              | head 커밋에서 돈 파이프라인. 위 설정은 **이것 하나만** 봅니다                                                               |
| **Resolve**                 | 줄 댓글(토론) 아래의 "처리 끝났음" 체크 버튼(**Resolve thread**). 할 일 목록에 체크하는 것과 같습니다. **눌러도 웹훅이 오지 않습니다** |
| **outdated**                | 줄 댓글이 달린 그 줄이 뒤 커밋에서 바뀌었다는 표시. **Resolve와는 다릅니다.** outdated여도 Resolve 안 된 댓글입니다 |
| **오탐** (false positive)     | 문제가 아닌데 봇이 문제라고 지적한 것 |
| **미탐** (false negative)     | 진짜 문제인데 봇이 놓친 것 |
| **`detailed_merge_status`** | MR API가 알려 주는 머지 가능 여부. `mergeable`(가능), `ci_must_pass`(파이프라인 실패 또는 없음), `ci_still_running`(파이프라인 도는 중) |

---

## 1. 봇이 머지 버튼을 잠그는 방법

### 무료판에서 쓸 수 있는 잠금장치

GitLab의 머지 잠금장치는 **Settings → Merge requests → Merge checks**에 있습니다. "승인자 n명 필수"(Approval rules)는 유료(Premium)라 못 씁니다. 무료판에 있는 것은 두 개입니다.

| 설정 | 언제 잠그나 | HIGH만 골라 잠글 수 있나 |
| --- | --- | --- |
| **All threads must be resolved** | 해결 안 된 댓글이 **하나라도** 있으면 | 안 됩니다. LOW, MEDIUM 댓글도 전부 잠급니다 |
| **Pipelines must succeed** | 파이프라인이 초록이 아니면 | 됩니다. 빨간불을 켤지 말지 **봇이 정합니다** |

우리는 "HIGH만 막고 싶다". 그래서 두 번째를 씁니다.

### 파이프라인은 신호등 묶음이다

파이프라인을 신호등 여러 개가 달린 판이라고 생각하면 쉽습니다. 판 전체의 색은 이렇게 정해집니다.

- 모두 초록 → 판도 초록
- 하나라도 파랑(도는 중) → 판은 파랑
- 하나라도 빨강 → 판은 빨강

```mermaid
flowchart LR
    subgraph pipe["파이프라인 (head 커밋)"]
        J1["build 초록<br>(.gitlab-ci.yml)"]
        J2["ai-review 빨강<br>(봇이 붙임)"]
    end
    pipe --> RES["파이프라인 빨강"] --> M["머지 잠김"]
```

`build`는 `.gitlab-ci.yml`로 Runner가 돌린 잡입니다. `ai-review`는 Runner와 상관없이 **봇이 API로 끼워 넣은** 잡입니다. GitLab 입장에서는 둘 다 똑같은 잡이라, `ai-review`가 빨강이면 빌드가 성공해도 머지가 잠깁니다.

> [!info] 커밋 상태는 원래 외부 CI용입니다
> Jenkins 같은 외부 CI가 "빌드 결과"를 GitLab에 알릴 때 쓰는 기능입니다(`POST /projects/:id/statuses/:sha`). 우리 봇도 GitLab 입장에서는 "외부 검사 도구" 하나일 뿐입니다.

## 2. 무엇을 세서 빨간불을 켜나

### 떠오르는 방법: "이번 리뷰에서 HIGH가 나왔으면 빨강"

간단해 보이지만, 두 가지 경우에 틀린 답을 냅니다.

**경우 ① 오탐을 Resolve 했는데 안 풀립니다**

```mermaid
sequenceDiagram
    participant 사람
    participant 봇
    봇->>봇: 커밋 A 리뷰 → HIGH 1개 → 빨강
    사람->>사람: "이건 오탐이네" → Resolve
    Note over 봇: 커밋 A는 이미 리뷰했으니<br>다시 리뷰하지 않는다
    Note over 봇: 이번 리뷰 결과는 여전히 "HIGH 1개"<br>→ 계속 빨강 (풀 방법이 없다)
```

**경우 ② 안 고쳤는데 풀립니다**

LLM은 같은 코드를 봐도 매번 결과가 조금씩 다릅니다(15장 4-3). 지난번에 찾은 HIGH를 이번에는 놓칠 수 있습니다.

```mermaid
sequenceDiagram
    participant 사람
    participant 봇
    봇->>봇: 커밋 A 리뷰 → SQL 주입 HIGH → 빨강
    사람->>봇: 상관없는 파일만 고쳐서 push (커밋 B)
    봇->>봇: 커밋 B 리뷰 → 이번엔 SQL 주입을 못 찾음
    Note over 봇: 이번 리뷰 결과 "HIGH 0개" → 초록<br>SQL 주입은 그대로인데 풀렸다!
```

### 바꾼 방법: "MR에 남아 있는 댓글을 센다"

판정할 때마다 GitLab에서 MR 댓글을 다시 읽어 와서 셉니다.

> **봇이 단 HIGH 줄 댓글 중, 아직 Resolve 안 된 것이 1개라도 있으면 빨강**

| 상황                  | "이번 리뷰 결과"로 세면 | "남은 댓글"로 세면                 |
| ------------------- | -------------- | --------------------------- |
| ① 오탐을 Resolve 했습니다    | 계속 빨강 (틀림)        | 그 댓글이 빠진다 → 초록 (맞음)            |
| ② 모델이 이번엔 HIGH를 놓쳤습니다 | 초록으로 풀림 (틀림)       | 지난번 댓글이 그대로 남아 있다 → 계속 빨강 (맞음) |

```mermaid
flowchart LR
    N["MR 댓글 전부<br>(GitLab API)"] --> F1{"봇이 단<br>줄 댓글?"}
    F1 -- "예" --> F2{"HIGH?"}
    F2 -- "예" --> F3{"Resolve<br>안 됨?"}
    F3 -- "예" --> C["+1"]
```

> [!tip] 15장과 같은 생각입니다
> 15장에서 "이미 단 댓글인가"를 봇 메모리가 아니라 **GitLab 댓글 안의 표시**(`<!-- ai-review:… -->`)로 확인했습니다. 이번에도 "무엇이 남았나"를 GitLab에 맡깁니다. 봇을 재시작해도 판정이 바뀌지 않습니다.

## 3. 신호등을 어느 파이프라인에 꽂나

GitLab은 **head 커밋의 파이프라인 하나만** 봅니다. 봇의 신호등이 다른 데 꽂혀 있으면 아무 효과가 없습니다. 여기서 두 번 틀리기 쉽습니다.

### 실수 ① 파이프라인 번호 없이 붙인다 → 판이 두 개가 된다

`pipeline_id`를 안 주면 GitLab이 신호등을 꽂을 판을 **새로 만들 수 있습니다.** 그러면 이렇게 됩니다.

```mermaid
flowchart TB
    subgraph p1["파이프라인 #1 (CI)"]
        b["build 초록"]
    end
    subgraph p2["파이프라인 #2 (봇이 새로 만듦)"]
        a["ai-review 빨강"]
    end
    p1 --> H["GitLab: head 파이프라인 = #1<br>→ 초록 → 열림"]
    p2 -.->|"아무도 안 봄"| X["버려짐"]
```

그래서 **CI 파이프라인 번호(`pipeline_id`)를 주고 같은 판에 꽂습니다.**

### 실수 ② push 직후, 옛 커밋의 판에 꽂는다

새 커밋을 push한 직후 아주 잠깐, MR이 알려 주는 head 파이프라인이 **옛 커밋의 것**일 때가 있습니다(테스트에서 실제로 봤습니다). 그 번호로 꽂으면 신호등이 옛 판에 붙습니다.

```mermaid
flowchart LR
    MR["MR API:<br>head_pipeline = #1"] --> Q{"#1의 커밋 ==<br>지금 head 커밋?"}
    Q -- "예" --> OK["#1에 꽂는다"]
    Q -- "아니오 (옛 판)" --> NO["번호 없이 붙인다<br>(head 커밋에 직접)"]
```

그래서 코드에서 `headPipeline.sha == head`인지 확인하고, 같을 때만 번호를 줍니다.

## 4. 리뷰가 끝나기 전에 머지되는 틈

`build` 잡은 몇 초면 끝납니다. 봇 리뷰는 1~3분 걸립니다. 그 사이에 신호등이 `build 초록` 하나뿐이면 **잠깐 머지 버튼이 열립니다.**

```mermaid
sequenceDiagram
    participant G as GitLab
    participant B as 봇
    Note over G: push
    G->>G: build 초록 (5초)
    Note over G: 판이 초록 → 열림!<br>(이때 누르면 리뷰 없이 머지)
    B->>G: 리뷰 끝 → ai-review 빨강
    Note over G: 이제야 잠김
```

그래서 **리뷰를 시작하자마자** 파랑 `running`부터 붙입니다. 파랑이 하나라도 있으면 판이 파랑이라 머지가 잠깁니다.

```mermaid
sequenceDiagram
    participant G as GitLab
    participant B as 봇
    Note over G: push
    B->>G: 리뷰 시작 → ai-review 파랑
    G->>G: build 초록
    Note over G: 판은 파랑 → 잠김
    B->>G: 리뷰 끝 → ai-review 빨강 또는 초록
```

> [!warning] 리뷰가 실패하면 파랑으로 남습니다. 일부러 잠근 채로 둡니다
> 모델이나 git이 실패하면 `ai-review`는 파랑 그대로라 머지가 잠긴 채 남습니다(실패 댓글은 달립니다). "봇이 리뷰를 못 했는데 머지가 열리는 것"보다 안전하다고 보고 이렇게 둡니다. 다시 리뷰하면 풀립니다: `GET /gitlab/review?project=..&mr=..&dryRun=false`.
> 반대로 "봇이 죽으면 막지 말자"로 하려면 컨트롤러의 `tellFailure`에서 초록(`success`)을 붙이면 됩니다.

## 5. Resolve 하면 어떻게 풀리나

Resolve 버튼은 **웹훅을 보내지 않습니다**(9절에서 확인). 봇은 사람이 Resolve를 눌렀다는 걸 모릅니다. 그러니 "다시 세어 봐"라고 봇을 불러 줄 방법이 필요합니다.

```mermaid
flowchart LR
    R["사람: Resolve 클릭"] -.->|"웹훅 없음"| X["봇은 모른다"]
    R --> A["① POST /gitlab/judge 호출"]
    R --> B["② MR 설명을 살짝 수정<br>→ update 웹훅"]
    A --> J["봇: 다시 세기<br>→ 0개면 초록"]
    B --> J
```

①은 이번에 만드는 주소입니다. ②는 15장 1-2에서 `update` 웹훅을 거르지 않게 바꿨기 때문에 됩니다. "이미 리뷰한 커밋"이라 리뷰는 건너뛰지만 판정은 다시 합니다(7절 코드).

### 전체 흐름 한 장

```mermaid
flowchart TD
    W["웹훅 도착"] --> S{"이 head 커밋을<br>이미 리뷰했나?"}
    S -- "아니오" --> R0["파랑 running 붙이기"] --> R["리뷰 → 줄 댓글, 요약"] --> J
    S -- "예" --> J["판정 judge()<br>남은 HIGH 줄 댓글 세기"]
    M["POST /gitlab/judge<br>(Resolve 한 뒤)"] --> J
    J -- "1개 이상" --> F["빨강 failed → 잠김"]
    J -- "0개" --> OK["초록 success → 열림"]
```

## 5-1. 막혔을 때 작성자는 무엇을 하나, 언제 Resolve 하나

여기까지는 봇 쪽에서 본 이야기였습니다. 이번에는 **MR을 올린 사람** 입장에서 봅니다. 머지 버튼이 막혔습니다. 이제 뭘 해야 할까요?

### 새 MR도, 리오픈도 필요 없다

**MR은 열어 둔 채로, 같은 브랜치에 고친 커밋을 push합니다.** push하면 MR에 커밋이 자동으로 붙습니다. 그러면 `update` 웹훅이 오고 봇이 다시 리뷰합니다. 리오픈은 MR을 **닫았을 때만** 쓰는 것이라 여기서는 상관없습니다.

### 먼저 판단한다: 봇 말이 맞나?

```mermaid
flowchart TD
    R["빨강 머지 막힘<br>HIGH 줄 댓글 A"] --> Q{"A가 맞는<br>지적인가?"}
    Q -- "맞다" --> F["코드 고쳐서 push<br>(같은 MR, 같은 브랜치)"]
    F --> RS["A에 '고쳤습니다' 답글<br>+ Resolve"]
    Q -- "틀렸다 (오탐)<br>또는 심각도가 과하다" --> RS2["A에 이유 답글<br>+ Resolve"]
    RS --> J["판정"]
    RS2 --> J
    J -- "남은 HIGH 0" --> G["초록 머지"]
    J -- "새 HIGH B" --> R2["빨강 B를 보고<br>처음부터 다시"]
```

| 경우 | 코드 | 댓글 | 판정 |
| --- | --- | --- | --- |
| **A. 진짜 문제** | 고쳐서 push | "고쳤습니다 (커밋 abc123)" → Resolve | 봇 리뷰가 끝날 때 자동 |
| **B. 오탐, 심각도 과함** | 그대로 | "~ 때문에 문제가 아님 / MEDIUM으로 봄" → Resolve | `/judge`를 손으로 |

> [!tip] B에서 이유를 꼭 남깁니다
> 나중에 누가 이 MR을 보더라도 "왜 봇 지적을 넘겼는지"를 알 수 있습니다. Resolve만 누르고 끝내면 그냥 무시한 것과 구별이 안 됩니다.

### 언제 Resolve 하나: push 직후, 봇 리뷰가 끝나기 전

봇은 **리뷰가 끝나는 순간** 남은 HIGH를 셉니다(8절 (다) 자리). 그 전에 Resolve해 두면 판정에서 저절로 빠집니다.

```mermaid
sequenceDiagram
    participant 나
    participant 봇
    봇->>나: HIGH 댓글 A → 빨강
    나->>나: 코드 수정
    나->>봇: push
    Note over 봇: 다시 리뷰 중 파랑 (1~3분)
    나->>나: ★ 댓글 A Resolve
    봇->>봇: 리뷰 끝 → 판정 (A는 빠짐)
    봇->>나: 새 HIGH 없음 → 초록
```

| Resolve 누른 때 | 결과 |
| --- | --- |
| **push 직후 ~ 봇 리뷰 끝나기 전 (★)** | 리뷰 끝의 판정에 자동 반영. **따로 할 일 없음** |
| 봇 리뷰가 끝난 뒤 | 판정이 이미 끝나서 빨강 그대로. `/judge`를 손으로 불러야 풀립니다 |
| push 전 (고치기 전) | 동작은 같습니다. 다만 고치기 전에 "처리했다"고 체크하는 셈이라 순서가 어색합니다 |

> [!important] 한 줄로
> **고쳐서 push → 바로 그 댓글 Resolve → 봇 리뷰가 끝나기를 기다립니다.** 끝났는데 빨강이면 **새로 생긴 HIGH**가 있다는 뜻입니다. 그 댓글을 보고 같은 과정을 반복합니다.

### 이전 리뷰의 HIGH도 Resolve 해야 열린다

판정은 "이번 커밋에서 단 댓글"이 아니라 **MR에 남은 봇 HIGH 댓글 전부**를 셉니다(2절). push해도 예전 댓글은 **outdated**(그 줄이 바뀜) 표시만 붙고 Resolve되지 않습니다. 그래서 예전 것까지 전부 체크해야 열립니다.

- **장점:** 모델이 다음 리뷰에서 그 버그를 놓쳐도, 안 고친 버그가 슬쩍 통과하지 않습니다.
- **단점:** 리뷰할 때마다 새 HIGH가 생기면 Resolve할 것이 **쌓입니다.** 아래 실제 결과가 그랬습니다.

봇은 새로 push된 커밋만 보지 않습니다. **MR 전체(main..head)를 매번 다시 봅니다**(15장 4-3). 그래서 한 줄만 고쳐서 push해도, 예전에 짚지 않은 다른 줄을 이번에는 짚을 수 있습니다.

> [!success] 실제 결과: member-api MR !2 (`feature/member-export`, 모델 gemma4:e4b)
> | 리뷰 | push한 커밋 | 새로 나온 HIGH | 정답지 |
> | --- | --- | --- | --- |
> | 1차 | `5465557` 기능 추가 | `pageCount` 정수 나눗셈 | #4 MEDIUM |
> | 2차 | `5af5b3a` passwordHash 제외 | CSV 이스케이프 | #3 MEDIUM |
> | 3차 | `7c35c40` pageCount 올림 | `subList` 범위 | #2 MEDIUM |
> - 정답지의 진짜 HIGH(`passwordHash` 유출)는 **한 번도 못 찾았습니다(미탐).** 대신 MEDIUM 버그를 하나씩 HIGH로 올렸습니다.
> - 리뷰할 때마다 남은 버그 중 하나를 새로 골라 HIGH로 지적했습니다. 3차까지 HIGH 줄 댓글이 3개 쌓였습니다.
> - 1~3차 모두 push한 **뒤 리뷰가 끝나고 나서** Resolve하려 했습니다. 그래서 매번 빨강이었고, Resolve한 뒤 `/judge`를 불러야 했습니다.
> - 판정 장치는 설계대로 돌았습니다. 흔들린 것은 "무엇이 HIGH인가"를 정하는 작은 모델입니다. 그래서 사람이 Resolve로 최종 판단합니다.

### Resolve 버튼은 어디 있나

1. MR → **Overview** 탭을 아래로 내리거나, **Changes** 탭에서 코드 줄 아래 댓글을 봅니다.
2. 봇 줄 댓글 아래의 **Resolve thread** 버튼을 누릅니다. 댓글 오른쪽 위의 체크 아이콘도 같습니다.
   - 답글을 달면서 하려면 답글 칸에 쓰고, **Resolve thread** 체크박스를 켠 채 **Reply**를 누릅니다.
3. 댓글이 접히고 "**Resolved by …**"가 보입니다. MR 위쪽의 "**N unresolved threads**" 숫자가 줄어듭니다.
4. 잘못 눌렀으면 펼쳐서 **Unresolve thread**를 누릅니다.

> [!warning] 무료판에는 "강제 머지" 버튼이 없습니다
> 관리자라도 빨강인 MR을 그냥 머지할 수 없습니다. 급하면 **Settings → Merge requests → Pipelines must succeed**를 잠깐 끄는 방법밖에 없습니다.

---

## 6. 준비: GitLab 설정

`ai-review-lab/order-api`(그리고 `member-api`)에서:

1. **Settings → Merge requests → Merge checks**
2. **Pipelines must succeed** 체크 → **Save changes**
3. Runner(`brunosong-gitlab-runner` 컨테이너)를 켜 둡니다. 꺼져 있으면 `build`가 pending으로 남아 판이 초록이 될 수 없습니다.

> [!warning] CI가 없는 프로젝트는 이 설정만으로 잠깁니다
> 파이프라인이 하나도 없으면 "성공한 파이프라인이 없다"라서 잠깁니다(`ci_must_pass`). 봇이 `ai-review`를 붙이면 그것 하나로 된 파이프라인이 생겨서 판정대로 열리고 닫힙니다. `ai-review-lab`의 두 프로젝트는 `.gitlab-ci.yml`이 있어서 해당 없습니다.

봇 토큰은 그대로 씁니다. 그룹 봇(Developer)이면 커밋 상태를 붙일 수 있습니다(9절에서 확인).

## 7. 코드 1 (`GitLabApi`): 신호등 붙이기

### ① 레코드에 칸 추가

판정하려면 GitLab에서 세 가지를 더 받아 와야 합니다.

| 필요한 것 | 왜 | 어디에 |
| --- | --- | --- |
| 소스 브랜치 | 커밋 상태에 `ref`로 넣습니다 | `MergeRequest.sourceBranch` |
| head 파이프라인 (번호, 커밋) | 3절: 같은 판에, 맞는 판에 꽂기 | `MergeRequest.headPipeline` |
| 댓글이 Resolve 됐나 | 2절: 남은 댓글 세기 | `Note.resolvable`, `Note.resolved` |

```java
    /** MR. diffRefs 가 리뷰할 범위(base..head)다 */
    public record MergeRequest(
            long iid,
            String title,
            String state,                                       // opened, closed, merged
            @JsonProperty("source_branch") String sourceBranch, // ← 추가: 커밋 상태의 ref
            @JsonProperty("target_branch") String targetBranch,
            @JsonProperty("web_url") String webUrl,
            @JsonProperty("diff_refs") DiffRefs diffRefs,
            @JsonProperty("head_pipeline") Pipeline headPipeline) {}   // ← 추가: 없으면 null

    /** 파이프라인. sha 는 이 파이프라인이 돈 커밋 */
    public record Pipeline(long id, String sha, String status) {}     // ← 추가

    /** MR 에 달린 댓글 하나 */
    public record Note(long id, String body, boolean system,
                       boolean resolvable,          // ← 추가: 줄 댓글(토론)이면 true
                       Boolean resolved) {}         // ← 추가: 사람이 Resolve 를 눌렀나. 줄 댓글이 아니면 GitLab 이 칸을 안 보낸다 → null
```

> [!warning] `resolved`는 `boolean`이 아니라 `Boolean`
> GitLab은 Resolve할 수 없는 댓글(요약 댓글 같은 일반 댓글)에는 `resolved` 칸을 **아예 보내지 않습니다.**
> ```json
> { "id": 70, "type": "DiffNote", "resolvable": true,  "resolved": false }   ← 줄 댓글
> { "id": 72, "type": null,       "resolvable": false }                      ← 요약 댓글: resolved 없음
> ```
> `boolean`(기본형)으로 받으면 Jackson 3(Spring Boot 4)가 `Cannot map null into type boolean`으로 실패합니다. Jackson 2는 조용히 `false`를 넣어 줬지만 3부터는 기본값이 "실패"입니다. 빠질 수 있는 칸은 `Boolean`으로 받고, 쓸 때는 `Boolean.TRUE.equals(…)`로 null을 안전하게 봅니다.

GitLab이 돌려주는 JSON에서 이 이름의 칸만 골라 받습니다. 예를 들어 MR API의 응답은 이런 모양입니다.

```json
{
  "iid": 1,
  "source_branch": "feature/coupon",
  "head_pipeline": { "id": 31, "sha": "96c610b3…", "status": "success" },
  "diff_refs": { "base_sha": "b46e7cc…", "head_sha": "96c610b3…" }
}
```

### ② 메서드 추가: `commitStatus()`

이 메서드가 하는 일은 한 줄입니다. **"head 커밋에 `ai-review` 신호등을 이 색으로 켜라."** `import java.util.HashMap;`도 넣습니다.

```java
    /**
     * MR head 커밋에 커밋 상태 "ai-review" 를 단다. failed 면 파이프라인이 실패가 된다.
     * head 파이프라인(CI)이 있으면 거기에 붙인다. 따로 만들면 CI 파이프라인이 성공해서 머지가 열린다.
     */
    public void commitStatus(long projectId, MergeRequest mr, String state, String description) {
        String head = mr.diffRefs().headSha();
        Map<String, Object> body = new HashMap<>();
        body.put("name", "ai-review");
        body.put("state", state);                     // running, success, failed
        body.put("description", description);         // 잡 옆에 보이는 한 줄
        body.put("target_url", mr.webUrl());          // 잡을 누르면 갈 곳
        body.put("ref", mr.sourceBranch());
        // push 직후에는 head_pipeline 이 아직 옛 커밋의 파이프라인일 때가 있다 → head 커밋 것일 때만 붙인다
        if (mr.headPipeline() != null && head.equals(mr.headPipeline().sha())) {
            body.put("pipeline_id", mr.headPipeline().id());
        }
        try {
            http.post()
                    .uri("/projects/{id}/statuses/{sha}", projectId, head)
                    .body(body)
                    .retrieve()
                    .toBodilessEntity();
        } catch (RestClientResponseException e) {
            log.warn("[gitlab] 커밋 상태 실패 {} → {} {}", state, e.getStatusCode(), e.getResponseBodyAsString());
        }
    }
```

**코드 읽기**

| 줄 | 하는 일 |
| --- | --- |
| `/statuses/{sha}` | 어느 커밋에 붙일지. 항상 **head 커밋** |
| `name: ai-review` | 신호등 이름. 같은 이름으로 다시 보내면 **같은 신호등의 색이 바뀝니다** (마지막 것으로 판정) |
| `state` | 색. `running`=파랑, `failed`=빨강, `success`=초록 |
| `description` | 잡 옆에 보이는 한 줄. "해결 안 된 HIGH 2개" |
| `if (… head.equals(…sha()))` | 3절 실수 ②를 막는 줄. head 커밋의 판일 때만 번호를 줍니다 |
| `pipeline_id` | 3절 실수 ①을 막는 줄. CI와 같은 판에 꽂습니다 |
| `catch` | 신호등을 못 붙여도 리뷰 댓글은 이미 달렸습니다. 봇 전체를 실패로 만들지 않고 로그만 남깁니다 |

실제로 GitLab에 날아가는 요청은 이것과 같습니다.

```bash
curl -X POST -H "PRIVATE-TOKEN: <봇 토큰>" \
  "http://localhost:8090/api/v4/projects/15/statuses/96c610b3…" \
  -d name=ai-review -d state=failed -d "description=해결 안 된 HIGH 2개" \
  -d ref=feature/coupon -d pipeline_id=31
```

## 8. 코드 2 (`MrReviewBot`): 판정하기

### ① 판정 메서드 `judge()`

하는 일: **댓글을 다시 읽어서 남은 HIGH를 세고, 그 결과로 신호등 색을 정합니다.** `③ 나누기` 구역 앞에 넣습니다.

```java
    // ========== ⑤ 판정: 머지 막기 ==========

    /**
     * 봇이 단 HIGH 줄 댓글 중 아직 Resolve 안 된 것을 세서 커밋 상태를 단다. 센 개수를 돌려준다.
     * 리뷰 결과가 아니라 GitLab 에 남은 댓글로 판정한다 → 사람이 Resolve 하면 다음 판정에서 풀린다.
     */
    public long judge(long projectId, long iid, String head) {
        GitLabApi.MergeRequest now = api.mergeRequest(projectId, iid);
        if (!head.equals(now.diffRefs().headSha())) return -1;    // 그사이 새 커밋 → 그 커밋의 리뷰가 판정한다

        long open = api.notes(projectId, iid).stream().filter(MrReviewBot::isOpenHigh).count();
        if (open > 0) {
            api.commitStatus(projectId, now, "failed", "해결 안 된 HIGH " + open + "개");
        } else {
            api.commitStatus(projectId, now, "success", "해결 안 된 HIGH 없음");
        }
        log.info("[bot] {}!{} 판정: 해결 안 된 HIGH {}개", projectId, iid, open);
        return open;
    }

    /** 봇이 단(표시가 있는) HIGH 줄 댓글인데 아직 Resolve 안 된 것 */
    static boolean isOpenHigh(GitLabApi.Note n) {
        return n.resolvable() && !Boolean.TRUE.equals(n.resolved())   // resolved 는 null 일 수 있다
                && n.body().startsWith("**[HIGH")          // lineComment() 가 이렇게 시작한다
                && n.body().contains("<!-- ai-review:");   // 사람이 쓴 댓글이 아니라 봇 댓글
    }
```

**코드 읽기**

| 줄 | 하는 일 |
| --- | --- |
| `api.mergeRequest(…)` | MR을 **지금** 다시 읽습니다. 리뷰하는 1~3분 사이에 파이프라인이 바뀌었을 수 있습니다 |
| `if (!head.equals(…)) return -1` | 리뷰하는 사이 새 커밋이 push됐으면 판정하지 않습니다. 새 커밋의 리뷰가 끝날 때 판정합니다 |
| `api.notes(…)` | MR 댓글 전부를 읽습니다 (2절 그림의 맨 왼쪽) |
| `isOpenHigh` | 2절 그림의 세 갈림길. 줄 댓글이고, Resolve 안 됐고, HIGH로 시작하고, 봇 표시가 있음 |
| `open > 0` | 1개라도 남았으면 빨강, 아니면 초록 |

`isOpenHigh`가 보는 봇 줄 댓글은 이렇게 생겼습니다(15장 `lineComment()`가 만듭니다).

```
**[HIGH · 보안]** 쿠폰 코드를 문자열로 이어 붙여 SQL 주입이 가능합니다. …

<sub>🤖 AI 리뷰 — 틀릴 수 있습니다. 맞으면 👍, 틀리면 👎 를 눌러 주세요.</sub>
<!-- ai-review:src/main/java/lab/order/CouponService.java:3fa9c0d1e2 -->
```

- `**[HIGH`로 시작 → HIGH 지적입니다.
- `<!-- ai-review:` 표시가 있다 → 사람이 아니라 봇이 단 댓글입니다. 사람이 "**[HIGH**"로 시작하는 댓글을 달아도 세지 않습니다.

### ② `review()`에서 부르기: 세 군데

```mermaid
flowchart LR
    A["review() 시작"] --> B{"이미 리뷰한<br>커밋?"}
    B -- "예" --> J1["(가) judge() 후 끝"]
    B -- "아니오" --> R["(나) 파랑 running"] --> RV["리뷰, 댓글"] --> J2["(다) judge()"]
```

```java
        if (!dryRun && containsMarker(existing, summaryMarker(head))) {
            judge(projectId, iid, head);       // ← (가) 추가: 리뷰는 건너뛰어도 판정은 다시 한다
            return Result.skipped(name, "이 커밋(" + shortSha(head) + ")은 이미 리뷰했다");
        }
        if (!dryRun) api.commitStatus(projectId, mr, "running", "AI 리뷰 중");   // ← (나) 추가: 리뷰 끝날 때까지 머지 막기
        Path repo = mirror.fetch(api.project(projectId), mr);
```

```java
        if (!dryRun) api.comment(projectId, iid, summary);

        // ⑤ 판정: 해결 안 된 HIGH 줄 댓글이 있으면 머지를 막는다
        if (!dryRun) judge(projectId, iid, head);          // ← (다) 추가
```

| 자리 | 왜 |
| --- | --- |
| (가) 건너뛸 때 `judge` | 설명 수정 같은 웹훅이 올 때마다 다시 셉니다. 5절 방법 ②가 이것 덕분에 됩니다 |
| (나) 리뷰 시작 `running` | 4절의 틈을 막습니다 |
| (다) 리뷰 끝 `judge` | 방금 단 줄 댓글까지 세서 빨강/초록 |

`dryRun`(미리보기)일 때는 댓글을 안 다니 신호등도 건드리지 않습니다.

## 9. 코드 3: Resolve 한 뒤 다시 판정하는 주소

`GitLabWebhookController`에 추가합니다. 5절 그림의 방법 ①입니다.

```java
    /** 사람이 Resolve 한 뒤 다시 판정. Resolve 는 웹훅이 오지 않아서 손으로 부른다 */
    @PostMapping("/judge")
    public Map<String, Object> judge(@RequestParam long project, @RequestParam long mr) {
        String head = api.mergeRequest(project, mr).diffRefs().headSha();
        return Map.of("openHigh", bot.judge(project, mr, head));
    }
```

| 파라미터 | 값 | 예 |
| --- | --- | --- |
| `project` | 프로젝트 id | `15` (order-api) |
| `mr` | MR 번호 (`!1`의 1) | `1` |

```bash
curl -X POST "localhost:8080/gitlab/judge?project=15&mr=1"
# {"openHigh":0}  → ai-review 초록 → 머지 열림
# {"openHigh":2}  → ai-review 빨강 → 아직 Resolve 안 한 HIGH가 2개
```

## 9-1. 코드로 따라가기: push 한 번이 머지 버튼이 되기까지

6~9절은 코드를 **파일별로** 넣었습니다. 이번에는 push 한 번이 일어났을 때 코드가 **어떤 순서로** 도는지 따라갑니다. IntelliJ에서 파일을 열어 두고 줄 번호를 따라가면 됩니다. 줄 번호는 지금 저장소 코드 기준입니다.

### 큰 그림

```mermaid
flowchart TD
    subgraph GL["GitLab"]
        P["① push / MR 열기"]
        PIPE["파이프라인<br>build, ai-review"]
        BTN["머지 버튼"]
    end
    subgraph C["GitLabWebhookController"]
        W["② webhook()<br>검사 3개 → 큐"]
        JG["⑨ judge()<br>POST /gitlab/judge"]
    end
    subgraph B["MrReviewBot"]
        RV["③ review()"]
        J["⑧ judge()<br>남은 HIGH 세기"]
    end
    subgraph A["GitLabApi"]
        CS["⑤ commitStatus()<br>POST /statuses/:sha"]
    end
    P -- "웹훅" --> W --> RV
    RV -- "④ 이미 리뷰함" --> J
    RV -- "⑤ running" --> CS
    RV -- "⑥ 리뷰 ⑦ 댓글" --> J
    JG --> J
    J -- "failed / success" --> CS
    CS -- "잡 ai-review 색 바꾸기" --> PIPE --> BTN
```

모든 길이 마지막에 **`GitLabApi.commitStatus()`** 하나로 모입니다. 파이프라인에 잡을 넣고 색을 바꾸는 코드는 이 메서드 하나뿐입니다.

### 정거장별로

**① GitLab → 웹훅** (코드 없음)

push하면 MR에 커밋이 붙고, GitLab이 `POST http://host.docker.internal:9080/gitlab/webhook`을 보냅니다. 본문은 `object_kind: merge_request`, `action: update`, `last_commit.id` 등입니다. 같은 순간 GitLab은 `.gitlab-ci.yml`로 파이프라인을 만들고 Runner가 `build`를 돌립니다. **봇과는 따로** 일어나는 일입니다.

**② 받기, 거르기, 큐** (`GitLabWebhookController.java`)

| 줄   | 코드                                            | 하는 일                                                |
| --- | --------------------------------------------- | --------------------------------------------------- |
| 49  | `@PostMapping("/webhook")`                    | GitLab이 부르는 입구                                      |
| 56  | `if (!isFromGitLab(token))`                   | Secret token 검사 → 틀리면 401                           |
| 62  | `body.skipReason()`                           | 리뷰할 이벤트인가 (MR, 열림, open/reopen/update, draft 아님) |
| 70  | `inFlight.add(key)`                           | 같은 MR@커밋이 이미 큐에 있나                                  |
| 78  | `queue.submit(() -> reviewInBackground(...))` | 큐에 넣고 바로 202. GitLab은 10초 안에 답을 받아야 합니다              |
| 97  | `bot.review(projectId, iid, false)`           | 큐 스레드에서 리뷰 시작 → ③                                   |
|     |                                               |                                                     |

**③ MR 다시 읽기** (`MrReviewBot.java:93`)

```java
GitLabApi.MergeRequest mr = api.mergeRequest(projectId, iid);
```

웹훅 본문은 믿지 않고 GitLab에 지금 상태를 다시 묻습니다(`GET /projects/16/merge_requests/2`). 7절에서 레코드에 칸을 추가한 이유가 여기서 나옵니다. 응답에 **`head_pipeline`** 이 들어 있습니다. 이 값이 ⑤에서 "어느 판에 꽂을지"가 됩니다.

```json
{ "iid": 2, "source_branch": "feature/member-export",
  "diff_refs":     { "base_sha": "2cbba4f…", "head_sha": "7c35c40…" },
  "head_pipeline": { "id": 145, "sha": "7c35c40…", "status": "running" } }
```

**④ 이미 리뷰한 커밋인가** (`MrReviewBot.java:100~102`)

```java
List<String> existing = api.notes(projectId, iid).stream().map(GitLabApi.Note::body).toList();
if (!dryRun && containsMarker(existing, summaryMarker(head))) {
    judge(projectId, iid, head);       // (가)
    return Result.skipped(...);
}
```

요약 댓글에 `<!-- ai-review-summary:7c35c40… -->` 표시가 있으면 이 커밋은 이미 리뷰한 것입니다. 리뷰는 건너뛰고 **판정만 다시** 합니다 → ⑧. MR 설명을 고쳐서 다시 판정하는 방법(5절 ②)이 이 길입니다.

**⑤ 파랑 running: 파이프라인에 잡이 생기는 순간** (`MrReviewBot.java:105` → `GitLabApi.java:146`)

```java
if (!dryRun) api.commitStatus(projectId, mr, "running", "AI 리뷰 중");   // (나)
```

여기가 "코드로 파이프라인에 잡을 추가한" 곳입니다. 아래 따로 자세히 봅니다.

**⑥ 리뷰** (`MrReviewBot.java:106~115`, 14장과 15장 내용 그대로)

| 줄 | 하는 일 |
| --- | --- |
| 106 | `mirror.fetch(...)`: 봇 PC의 bare 저장소에 MR 커밋을 받아 옵니다 |
| 110 | `reviewer.investigate(...)`: 에이전트가 도구로 diff를 보고 메모를 씁니다 (LLM, 1~2분) |
| 111 | `reviewer.toFindings(...)`: 메모를 JSON 지적 목록으로 (LLM) |
| 112 | `new FindingChecker(tools).check(...)`: 그 줄이 진짜 있나 코드로 확인 |
| 115 | `triage(...)`: 줄 댓글 / 요약 / 버림으로 나누기 |

**⑦ 댓글 달기** (`MrReviewBot.java:124`, `135`)

`api.commentOnLine(...)`으로 줄 댓글을 달고, `api.comment(...)`로 요약 댓글을 답니다. 줄 댓글 본문은 `**[HIGH · 보안]** …`으로 시작하고, 끝에 `<!-- ai-review:파일:해시 -->` 표시가 붙습니다. ⑧에서 이 두 가지를 보고 셉니다.

**⑧ 판정** (`MrReviewBot.java:138` → `302~320`)

```java
if (!dryRun) judge(projectId, iid, head);          // (다)
```

| 줄 | 코드 | 하는 일 |
| --- | --- | --- |
| 303 | `api.mergeRequest(projectId, iid)` | MR을 **또** 읽습니다. 리뷰하는 1~3분 사이에 `head_pipeline`이 바뀌었을 수 있습니다 |
| 304 | `if (!head.equals(...)) return -1` | 그사이 새 커밋이 왔으면 판정하지 않습니다. 새 커밋의 리뷰가 판정합니다 |
| 306 | `api.notes(...).filter(isOpenHigh).count()` | MR 댓글 **전부**에서 봇 HIGH이면서 Resolve 안 된 것을 셉니다 |
| 317 | `isOpenHigh` | `resolvable && !resolved && "**[HIGH"로 시작 && "<!-- ai-review:" 포함` |
| 308 / 310 | `api.commitStatus(..., "failed" / "success", ...)` | ⑤와 **같은 메서드, 같은 이름**으로 색만 바꿉니다 |

**⑨ 사람이 Resolve 한 뒤** (`GitLabWebhookController.java:132~135`)

Resolve는 웹훅이 없으니 사람이 `POST /gitlab/judge?project=16&mr=2`를 부릅니다. 컨트롤러는 head 커밋을 읽어 `bot.judge(...)`를 부릅니다 → ⑧과 같은 길입니다.

**⑩ 실패하면** (`GitLabWebhookController.java:101`)

⑥에서 예외가 나면 `tellFailure`가 "AI 리뷰를 하지 못했습니다" 댓글만 달고 끝납니다. ⑧까지 가지 않으니 `ai-review`는 ⑤의 파랑 running **그대로** 남습니다. 그래서 머지가 잠긴 채로 있습니다(4절 경고).

### 코드로 파이프라인에 잡을 어떻게 넣었나

**봇은 파이프라인을 만들지 않습니다. "이 커밋의 `ai-review` 검사는 이 색이다"라는 HTTP 요청 하나를 보낼 뿐입니다.** 잡을 만들어서 파이프라인에 넣는 일은 GitLab이 합니다.

`GitLabApi.java`

```java
// 63~65: 모든 요청의 기본값. 주소 앞부분과 봇 토큰
this.http = builder.baseUrl(url + "/api/v4")
        .defaultHeader("PRIVATE-TOKEN", token)
        .build();

// 146~
public void commitStatus(long projectId, MergeRequest mr, String state, String description) {
    String head = mr.diffRefs().headSha();
    Map<String, Object> body = new HashMap<>();
    body.put("name", "ai-review");                 // 잡 이름
    body.put("state", state);                      // 색
    body.put("description", description);          // 잡 옆 한 줄
    body.put("target_url", mr.webUrl());
    body.put("ref", mr.sourceBranch());
    if (mr.headPipeline() != null && head.equals(mr.headPipeline().sha())) {
        body.put("pipeline_id", mr.headPipeline().id());   // 156: 어느 판에
    }
    http.post().uri("/projects/{id}/statuses/{sha}", projectId, head)   // 160: 어느 커밋에
            .body(body).retrieve().toBodilessEntity();
}
```

이 코드가 실제로 보내는 요청은 이것입니다.

```http
POST http://localhost:8090/api/v4/projects/16/statuses/7c35c40…
PRIVATE-TOKEN: glpat-…(그룹 봇 토큰)
Content-Type: application/json

{ "name": "ai-review", "state": "running", "description": "AI 리뷰 중",
  "ref": "feature/member-export", "pipeline_id": 145,
  "target_url": "http://gitlab.local/ai-review-lab/member-api/-/merge_requests/2" }
```

GitLab은 이 요청을 받으면 이렇게 처리합니다.

```mermaid
flowchart LR
    REQ["POST /statuses/7c35c40<br>name=ai-review<br>pipeline_id=145"] --> Q{"파이프라인 145에<br>ai-review 잡이 있나?"}
    Q -- "없다" --> NEW["external 단계에<br>잡 ai-review를 새로 만든다"]
    Q -- "있다" --> UPD["그 잡의 상태만 바꾼다<br>running → failed"]
    NEW --> RE["파이프라인 상태 다시 계산<br>build 초록 + ai-review 파랑 → 파랑"]
    UPD --> RE2["build 초록 + ai-review 빨강 → 빨강"]
    RE --> M["머지 버튼 판단"]
    RE2 --> M
```

- **처음 보낼 때 (⑤ running):** 파이프라인 145에 `ai-review`가 없으니, GitLab이 `external` 단계를 만들고 그 안에 잡을 넣습니다. GitLab에서는 이런 잡을 `GenericCommitStatus`라고 부릅니다. Runner가 도는 `build`(`Ci::Build`)와 종류만 다르고, 파이프라인 안에서는 똑같은 잡으로 칩니다.
- **두 번째 보낼 때 (⑧ failed/success):** 같은 이름이니 **새 잡을 만들지 않고 색만 바꿉니다.**
- 잡이 바뀔 때마다 GitLab이 파이프라인 전체 색을 다시 계산합니다. "Pipelines must succeed"가 그 색을 보고 머지 버튼을 정합니다.

> [!success] 실제 결과: member-api MR !2의 파이프라인 안 (GitLab DB에서 조회)
> ```
> 파이프라인  커밋     파이프라인색  잡 종류               단계      잡 이름    잡 색    설명
> 143       5465557  failed      Ci::Build            test      build      success
> 143       5465557  failed      GenericCommitStatus  external  ai-review  failed   해결 안 된 HIGH 1개
> 144       5af5b3a  failed      Ci::Build            test      build      success
> 144       5af5b3a  failed      GenericCommitStatus  external  ai-review  failed   해결 안 된 HIGH 2개
> 145       7c35c40  failed      Ci::Build            test      build      success
> 145       7c35c40  failed      GenericCommitStatus  external  ai-review  failed   해결 안 된 HIGH 3개
> ```
> - push할 때마다 파이프라인이 하나씩 생겼고(143 → 144 → 145), 각 파이프라인에 `build`(Runner)와 `ai-review`(봇) 두 잡이 들어 있습니다.
> - `build`는 모두 성공인데, `ai-review`가 실패라서 **파이프라인이 failed**입니다. 그래서 머지가 막혔습니다.
> - `ai-review`는 파이프라인마다 **한 줄**입니다. ⑤의 running이 ⑧에서 failed로 **바뀐** 것입니다. 새 잡이 생긴 게 아닙니다.
> - "HIGH 1개 → 2개 → 3개"는 Resolve하지 않은 예전 HIGH가 쌓인 것입니다(5-1절).

> [!tip] MR 화면에서 보기
> MR → **Pipelines** 탭 → 파이프라인 번호를 누르면 `test` 단계에 `build`, `external` 단계에 `ai-review`가 보입니다. `ai-review`를 누르면 `target_url`(MR 화면)로 갑니다. 잡 로그는 없습니다. Runner가 돌린 게 아니기 때문입니다.

### 웹훅은 바로 답하고, 리뷰는 큐에서 돈다

GitLab은 웹훅 응답을 **10초**까지만 기다립니다. 리뷰는 LLM 때문에 몇 분 걸립니다. 그래서 컨트롤러는 "받았다"(202)부터 답하고, 리뷰는 큐 스레드에서 따로 돌립니다.

```mermaid
sequenceDiagram
    participant G as GitLab
    participant C as 컨트롤러 (요청 스레드)
    participant Q as 큐 (스레드 1개)
    participant B as MrReviewBot
    G->>C: POST /gitlab/webhook
    C->>C: 검사 3개 (토큰, 이벤트, 중복)
    C->>Q: queue.submit(리뷰 작업)
    C-->>G: 202 Accepted (바로)
    Note over G: GitLab 쪽은 여기서 끝<br>Recent events에 202로 남는다
    Q->>B: review() (1~3분)
    B->>G: API로 커밋 상태, 댓글
```

| 큐의 성질 | 코드 | 뜻 |
| --- | --- | --- |
| 스레드 1개 | 33행 `Executors.newSingleThreadExecutor()` | 한 번에 하나씩 리뷰합니다. GPU 하나, 무료 API 한도, 같은 저장소 폴더를 지킵니다 |
| 중복 막기 | 36행 `inFlight`, 70행 `inFlight.add(key)` | 같은 `MR@커밋`이 이미 큐에 있으면 또 넣지 않습니다 |
| 메모리 큐 | 없음 | 대기 중이나 리뷰 중에 앱을 재시작하면 **사라집니다.** GitLab은 이미 202를 받아서 다시 보내지 않습니다 → `GET /gitlab/review?…&dryRun=false`로 다시 돌리거나, 웹훅 **Recent events**에서 **Resend** |

> [!note] 실제로 운영한다면
> 재시작해도 남도록 DB, Redis, 메시지 큐(RabbitMQ 등)에 작업을 넣습니다. 공부 단계에서는 메모리 큐로 충분합니다.

### `ai-review` 잡의 색은 언제 바뀌나

봇은 리뷰를 **끝내고** 신호등을 켜는 게 아니라, 리뷰를 **시작할 때** 켭니다. 그리고 리뷰가 끝나면 **같은 잡**의 색을 바꿉니다.

```mermaid
flowchart LR
    S["리뷰 시작<br>⑤ running 파랑"] --> R["리뷰, 댓글<br>1~3분"] --> E["리뷰 끝<br>⑧ judge()"]
    E -- "HIGH 남음" --> F["빨강 failed"]
    E -- "HIGH 없음" --> G["초록 success"]
    F -- "Resolve 뒤 /judge<br>또는 update 웹훅" --> E2["judge() 다시"]
    E2 --> F
    E2 --> G
```

| 시점 | 코드 | 잡 |
| --- | --- | --- |
| 리뷰 시작 | `MrReviewBot.java:105` `commitStatus(..., "running", ...)` | 파랑 잡이 생깁니다 (파이프라인이 없으면 파이프라인도 생깁니다) |
| 리뷰와 댓글이 끝난 뒤 | `MrReviewBot.java:138` `judge()` → 308/310행 | 같은 잡이 빨강 또는 초록으로 바뀝니다 |
| 사람이 Resolve 한 뒤 `POST /gitlab/judge` | 컨트롤러 132행 → `judge()` | 같은 잡의 색을 다시 고칩니다 |
| 새 커밋 없는 `update` 웹훅 (설명 수정 등) | `MrReviewBot.java:102` "이미 리뷰함" → `judge()` | 같은 잡의 색을 다시 고칩니다 |
| **새 커밋 push** | 새 파이프라인 → 그 안에 새 `ai-review` | 처음부터 다시 (파랑 → 빨강/초록) |

이름이 같기(`ai-review`) 때문에 GitLab은 잡을 새로 만들지 않고 **처음 만든 잡의 상태만 바꿉니다.** 위 실제 결과에서 파이프라인마다 `ai-review`가 한 줄뿐인 이유입니다.

### CI(`.gitlab-ci.yml`)가 없는 프로젝트라면 그 사이에 머지가 열리나?

**열리지 않습니다.** 이유는 두 가지입니다.

1. **Pipelines must succeed는 파이프라인이 없어도 막습니다.** "성공한 파이프라인이 있어야 머지"라서, 없는 것도 "성공한 게 없다"로 칩니다(10절 실제 결과의 `[시작] head_pipeline=없음 merge_status=ci_must_pass`).
2. **봇이 리뷰 시작 때 running을 붙입니다.** 그러면 GitLab이 `ai-review` 잡 하나만 든 파이프라인을 만들고, 그게 파랑이라 리뷰 중에도 막힙니다.

| 시점 (CI 없음) | 파이프라인 | 머지 |
| --- | --- | --- |
| push 직후 ~ 봇이 running 붙이기 전 | 새 커밋에 파이프라인 없음 | 잠김 `ci_must_pass` |
| 봇이 running 붙임 | `ai-review` 파랑 하나뿐 | 잠김 `ci_still_running` |
| 리뷰 끝 | 빨강 / 초록 | 잠김 / 열림 |

오히려 위험한 쪽은 **CI가 있는** 프로젝트입니다. `build`가 5초 만에 초록이 되면 봇이 running을 붙이기 전에 잠깐 열릴 수 있습니다. running을 리뷰 **시작** 때 붙이는 게 그 틈을 줄이는 장치입니다(4절).

> [!question] 아직 확인 안 한 경우
> 앞 커밋의 파이프라인이 초록(HIGH 다 Resolve)이었는데 새 커밋을 push했고, 큐가 밀려서 봇이 running을 붙이기까지 몇 분 걸리는 경우. push 직후 `head_pipeline`이 잠깐 **옛 커밋의 파이프라인**을 가리킨 적이 있습니다(10절, 그때 `merge_status=checking`). 그 사이 GitLab이 옛 파이프라인 기준으로 열어 주는지는 CI 없는 프로젝트로 **직접 확인하지 않았습니다.** 확인하려면 CI 없는 프로젝트에서 앱을 끈 채로 push하고 `detailed_merge_status`를 봅니다.

## 10. 확인: 실제 GitLab 동작 (테스트용 GitLab)

봇 대신 같은 API를 직접 불러서 확인했습니다. "CI"는 `build`라는 커밋 상태를 `success`로 붙여서 흉내 냈습니다.

> [!success] 실제 결과: 신호등 색을 바꿀 때마다 머지 버튼이 열리고 닫힙니다
> ```
> [시작]            head_pipeline=없음         merge_status=ci_must_pass    ← 설정만 켰는데 잠김
> [CI 성공]         head_pipeline=1:success    merge_status=mergeable       ← 열림
> [ai-review 실패]  head_pipeline=1:failed     merge_status=ci_must_pass    ← 잠김
>      status build: success (pipeline 1)
>      status ai-review: failed (pipeline 1) 해결 안 된 HIGH 2개
> [ai-review 성공]  head_pipeline=1:success    merge_status=mergeable       ← 열림
> [다시 실패]       head_pipeline=1:failed     merge_status=ci_must_pass    ← 잠김
> ```
> - `ai-review`는 **봇 토큰(Developer)** 으로 붙였습니다. 권한 문제 없음.
> - 같은 이름으로 몇 번이든 다시 보낼 수 있고, **마지막 색**으로 판정합니다.

> [!success] 실제 결과: 4절의 틈과 `running`
> ```
> [push 직후]              head=b4fd990e  pipeline=1:failed   merge_status=checking         ← 옛 커밋의 판! (3절 실수 ②)
> [CI 성공, 봇 리뷰 전]     head=b4fd990e  pipeline=2:success  merge_status=mergeable        ← 틈: 리뷰 없이 머지 가능
> [ai-review running]      head=b4fd990e  pipeline=2:running  merge_status=ci_still_running ← 파랑으로 막음
> [ai-review failed]       head=b4fd990e  pipeline=2:failed   merge_status=ci_must_pass
> ```

> [!success] 실제 결과: 줄 댓글의 칸, 그리고 Resolve에는 웹훅이 없습니다
> ```
> note 19 type=DiffNote resolvable=True resolved=False body='**[HIGH · 성능]** 화폐 계산 시 …'
> note 16 type=DiffNote resolvable=True resolved=False body='**[HIGH · 버그]** orderId가 …'
>
> PUT …/discussions/{id}?resolved=true  →  resolved=True
> 8초 동안 받은 웹훅: 없음            (웹훅의 Comments 이벤트를 켜 둔 상태)
>
> POST …/notes "오탐이라 Resolve 했습니다"
> 받은 웹훅: {"event": "Note Hook", "action": "create"}   ← 댓글을 달면 온다
> ```

## 11. 실행: `ai-review-lab/order-api`에서

1. 6절 설정을 켜고, 7~9절 코드를 넣고, 앱을 재시작합니다(레코드 칸이 바뀌어서 핫스왑이 안 됩니다).
2. 이미 리뷰된 MR `!1`이 있으면 설명을 아무거나 고쳐 저장합니다 → (가) 자리에서 판정만 돌아갑니다. 새로 보고 싶으면 `feature/coupon`에 커밋을 하나 더 push합니다.
3. 확인할 것:

| 언제 | 볼 곳 | 기대 |
| --- | --- | --- |
| push 직후 ~ 리뷰 끝 | MR → Pipelines | `build` 초록 + `ai-review` 파랑, 머지 버튼 비활성 |
| 리뷰 끝 | 앱 로그 | `[bot] 15!1 판정: 해결 안 된 HIGH 2개` |
| 〃 | MR → Pipelines | `ai-review` 빨강 "해결 안 된 HIGH 2개", 머지 버튼 비활성 |
| HIGH 줄 댓글을 모두 Resolve → `POST /gitlab/judge?project=15&mr=1` | 응답 | `{"openHigh":0}` |
| 〃 | MR | `ai-review` 초록, 머지 버튼 활성 |

## 해 보기

> [!example] 실험 1. 고쳐서 push 하면?
> SQL 주입을 고쳐서 push합니다. 예전 줄 댓글은 **outdated**로 표시되지만 Resolve는 안 됐으니 여전히 빨강입니다. 이게 맞는 동작일까요? "고친 줄의 예전 댓글은 세지 않게" 바꾼다면, 모델이 이번에 **못 찾은 것**과 **정말 고쳐진 것**을 어떻게 가를까요? (힌트: 다시 리뷰했을 때 같은 표시의 지적이 또 나왔나, 14장 `FindingChecker`로 그 코드가 아직 있나)

> [!example] 실험 2. Note Hook으로 자동 판정
> 웹훅에서 **Comments**를 켜고, 컨트롤러에서 `X-Gitlab-Event: Note Hook`이면 본문의 `merge_request.iid`로 `judge`를 부르게 해 봅니다. Resolve 하면서 "오탐" 댓글을 달면 바로 풀립니다.

> [!example] 실험 3. 두 설정 같이 켜기
> **All threads must be resolved**도 켜 봅니다. 이제 HIGH가 아니어도 줄 댓글이 하나라도 남아 있으면 잠깁니다. 팀에 어느 쪽이 맞을까요?

---

## 정리

| 할 일     | 방법                                                                |
| ------- | ----------------------------------------------------------------- |
| 머지 잠그기  | 설정 **Pipelines must succeed** + 봇이 신호등(커밋 상태) `ai-review`를 끼워 넣습니다 |
| 판정      | MR에 **남은** 봇 HIGH 줄 댓글 중 Resolve 안 된 것이 1개 이상이면 빨강                |
| 어디에 꽂나  | head 파이프라인(`pipeline_id`). 단 그 판이 head 커밋의 것일 때만                  |
| 리뷰 중의 틈 | 리뷰 시작하자마자 파랑 `running`                                            |
| 풀기      | 사람이 Resolve → `POST /gitlab/judge` (Resolve는 웹훅이 없습니다)              |

## 자주 하는 실수

> [!failure] `pipeline_id` 없이 상태를 붙입니다
> 판이 두 개가 될 수 있습니다. GitLab은 CI 판만 보니 CI가 성공하면 열립니다(3절 그림).

> [!failure] `head_pipeline`을 확인 없이 씁니다
> push 직후에는 옛 커밋의 판일 수 있습니다(실제로 봤습니다). 신호등이 옛 판에 꽂힙니다.

> [!failure] "이번 리뷰에서 HIGH가 나왔나"로 판정합니다
> Resolve 해도 안 풀리고, 모델이 다음에 놓치면 안 고쳤는데 풀립니다(2절).

> [!failure] Resolve 하면 봇이 알아서 풀어 줄 거라고 생각합니다
> Resolve는 웹훅을 보내지 않습니다. 다시 판정을 불러야 합니다(5절).

> [!failure] 고쳐서 push하면 예전 댓글이 풀린다고 생각합니다
> push해도 예전 댓글은 outdated 표시만 붙고 Resolve되지 않습니다. 예전 HIGH까지 전부 Resolve해야 열립니다(5-1절).

> [!failure] 봇 리뷰가 끝난 뒤에야 Resolve 합니다
> 판정은 리뷰가 끝날 때 한 번 돌아갑니다. 그 뒤에 Resolve하면 빨강 그대로라 `/judge`를 손으로 불러야 합니다. push 직후에 Resolve해 두면 자동으로 풀립니다(5-1절).

> [!failure] 막혔다고 MR을 닫고 새로 엽니다
> 필요 없습니다. 열어 둔 MR의 같은 브랜치에 push하는 것으로 충분합니다. 닫았다 열면 댓글과 판정 흐름만 꼬입니다.

## 확인 문제

> [!question]- 1. 봇은 머지 버튼을 직접 잠글 수 없습니다. 그럼 어떻게 잠그나요?
> 프로젝트 설정 **Pipelines must succeed**를 켜서 "파이프라인이 초록이어야 머지"로 만듭니다. 그리고 봇이 head 파이프라인 안에 커밋 상태 `ai-review`(신호등)를 끼워 넣고, HIGH가 남아 있으면 `failed`(빨강)로 켭니다. 잡이 하나라도 빨강이면 파이프라인이 빨강이라 머지가 잠깁니다.

> [!question]- 1-1. 머지가 막혔습니다. HIGH 지적이 맞아서 코드를 고쳤습니다. 언제 Resolve 하나요? 리뷰가 끝난 뒤에 누르면?
> 고쳐서 push한 **직후, 봇 리뷰가 끝나기 전**에 그 댓글에 답글을 달고 Resolve합니다. 판정은 리뷰가 끝날 때 돌기 때문에, 그 전에 Resolve해 두면 자동으로 빠집니다. 리뷰가 끝난 뒤에 누르면 판정이 이미 끝나 빨강 그대로라 `POST /gitlab/judge`를 손으로 불러야 합니다. 새 MR이나 리오픈은 필요 없습니다.

> [!question]- 2. 판정을 "이번 리뷰 결과"가 아니라 "남은 줄 댓글"로 하는 이유 두 가지는?
> ① 오탐을 Resolve 해도 같은 커밋은 다시 리뷰하지 않으니, 리뷰 결과로 판정하면 영영 안 풀립니다. ② LLM은 매번 결과가 달라서 다음 리뷰에서 HIGH를 놓칠 수 있습니다. 그러면 안 고쳤는데 풀립니다. 남은 댓글을 세면 Resolve한 것은 빠지고, 놓친 것은 지난번 댓글이 그대로 남아 있어서 둘 다 해결됩니다.

> [!question]- 3. `pipeline_id`를 주는 이유와, `head_pipeline.sha`를 확인하는 이유는?
> `pipeline_id`가 없으면 GitLab이 판을 새로 만들 수 있습니다. GitLab은 CI 판만 보니 CI가 성공하면 열립니다. 그리고 push 직후에는 `head_pipeline`이 잠깐 옛 커밋의 판을 가리킵니다. 확인 없이 쓰면 신호등이 옛 판에 꽂혀 새 커밋에는 아무것도 없습니다.

> [!question]- 4. 리뷰를 시작할 때 `running`을 붙이는 이유는? 리뷰가 실패하면?
> `build`는 몇 초, 봇 리뷰는 몇 분입니다. 그 사이 판이 초록이라 리뷰 없이 머지될 수 있습니다. 파랑 `running`이 있으면 판이 파랑이라 잠깁니다. 리뷰가 실패하면 파랑으로 남아 잠긴 채가 됩니다. 리뷰 못 한 MR이 열리는 것보다 안전하다고 보고 일부러 그렇게 둡니다.

## 실습 체크리스트

- [ ] 15장 봇이 동작합니다 (웹훅 → 줄 댓글)
- [ ] **Pipelines must succeed** 켜기, Runner 켜기
- [ ] 코드 1~3 넣고 앱 재시작
- [ ] 리뷰 중 `ai-review` 파랑 확인
- [ ] HIGH가 있는 MR → `ai-review` 빨강, 머지 버튼 비활성
- [ ] Resolve → `POST /gitlab/judge` → 초록, 머지 버튼 활성
- [ ] 해 보기 1~3

## 실제로 운영하려면

| 할 일 | 왜 | 방법 |
| --- | --- | --- |
| 봇이 죽었을 때 정책 | 리뷰가 실패하면 파랑으로 남아 잠깁니다 | 팀이 정합니다. 잠그는 쪽(안전)인지 여는 쪽(일이 안 멈춤)인지. 여는 쪽이면 `tellFailure`에서 `success` |
| 끄는 스위치 | 급한 MR은 봇 없이 머지해야 할 때가 있습니다 | 라벨 `no-ai-review`면 `ai-review`를 `success`로 붙이고 리뷰는 건너뜁니다 |
| 누가 Resolve 했나 | 작성자가 자기 HIGH를 스스로 Resolve 하면 잠근 의미가 없습니다 | discussion의 `resolved_by`를 보고 작성자 본인이면 세게 하기 |

## 내가 부딪힌 것

> [!bug] 문서를 만들며 겪은 문제 (2026-11-25)
> - **처음 설계는 "이번 리뷰 결과"로 판정.** 오탐을 Resolve 해도 같은 커밋은 다시 판정할 기회가 없었습니다. "남은 댓글"로 바꿨습니다. (2절)
> - **push 직후 `head_pipeline`이 옛 커밋의 실패한 파이프라인.** 확인 없이 쓰면 새 커밋에 상태가 안 붙습니다. `sha` 비교를 넣었습니다. (3절, 10절)
> - **Resolve는 웹훅이 없습니다.** Comments 이벤트를 켜도 오지 않았습니다. 다시 판정하는 주소를 만들었습니다. (5절, 10절)

> [!todo] 실습하며 겪은 문제
> - **`Cannot map null into type boolean` (2026-11-26).** 앱 재시작 뒤 첫 웹훅에서 `GitLabApi.notes()`가 실패. 요약 댓글에는 `resolved` 칸이 없는데 `boolean`으로 받았습니다. `Boolean`으로 바꿔 해결 (7절 경고).
> - **`Cannot map null into type int`, `Finding["line"]` (2026-11-26).** `passwordHash` 줄을 **지운** 커밋을 push했더니 리뷰가 실패했습니다. 모델이 지운 줄을 지적하면서 `"line": null`을 냈고(새 파일에는 그 줄이 없습니다), `Finding.line`이 `int`라 Jackson 3가 실패했습니다. 모델 출력을 받는 레코드 `Draft`(`Integer line`)를 따로 두고, null이면 0 → `FindingChecker`가 버리게 고쳤습니다([[Spring AI 14 코드 리뷰 에이전트]]의 `toFindings`).
>   - 이때 `ai-review`가 파랑 running으로 남아 머지가 잠긴 채였습니다. 4절의 "리뷰가 실패하면 잠근 채로 둔다"가 실제로 일어났습니다. 앱을 재시작하고 `GET /gitlab/review?project=16&mr=2&dryRun=false`로 다시 리뷰해서 풀었습니다.
>   - **교훈: 바깥(GitLab API, LLM)에서 받는 JSON은 빠지거나 null일 수 있는 칸을 기본형(`int`, `boolean`)으로 받지 않습니다.** 위의 `resolved` 에러와 같은 종류입니다.
> - **중복 `if`.** (가) 자리에서 원래 `if`를 남긴 채 새 `if`를 아래에 붙여서 `judge()`가 한 번도 안 돌았습니다. 컴파일은 되니 눈으로 찾아야 합니다.
> - (실습하면서 채우기)

---

## 다음 단계

```mermaid
flowchart LR
    C15["15 GitLab MR 봇"] --> C151["15-1 머지 막기<br>지금 여기"]
    C151 --> C152["15-2 실무 마무리"]
    C152 --> C16["16 리서치"]
    style C151 stroke-width:3px
```

15-1은 Resolve 뒤 사람이 `/judge`를 불러야 풀립니다. [[Spring AI 15-2 GitLab MR 봇 실무 마무리]]에서 댓글 웹훅과 주기 점검으로 **Resolve만 누르면 풀리게** 만듭니다.

---

이전: [[Spring AI 15 GitLab MR 리뷰 봇]] / 다음: [[Spring AI 15-2 GitLab MR 봇 실무 마무리]] / 목차: [[Spring AI 학습 로드맵]]
