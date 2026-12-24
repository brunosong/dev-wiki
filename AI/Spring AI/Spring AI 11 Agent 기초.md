# Spring AI 11 Agent 기초

> [!info] 문서 정보
> - **상태**: 진행 중
> - **패키지**: `com.brunosong.springai.agent`
> - **목차**: [[Spring AI 학습 로드맵]], 이전 장 [[Spring AI 10 MCP]]

> [!abstract] 이 장을 한 문장으로
> 에이전트는 **모델이 다음 행동을 고르고 → 결과를 보고 → 다시 고르기를, 일이 끝날 때까지 반복하는 구조**입니다.
> Spring AI 2.0.2에서는 이 반복을 **`ToolCallingAdvisor`** 가 돌립니다.

```mermaid
flowchart LR
    Q(["목표"]) --> M{{"모델<br>다음에 뭘 하지?"}}
    M -- "도구가 필요해" --> T["앱이 도구 실행"]
    T -- "결과를 대화에 붙여서" --> M
    M -- "다 했어" --> A(["최종 답"])
```

---

## 들어가며

지금까지는 LLM에게 **한 번 묻고 한 번 답을 받았습니다.** 프롬프트(02장), 구조화 출력(03장), 기억(05장), 도구(06장), RAG(08장) 모두 "질문 하나에 답 하나"를 **더 잘** 만드는 기술이었습니다.

그런데 사람에게 이런 부탁을 한다고 해 봅니다.

> "부산이랑 제주 날씨 보고, 비 오는 곳 있으면 우산 챙기라고 메모 좀 남겨 줘."

부탁받은 사람의 머릿속은 이렇게 움직입니다.

```mermaid
flowchart LR
    A["부산 날씨 보기"] --> C{"비 오는 곳이<br>있나?"}
    B["제주 날씨 보기"] --> C
    C -- "있다" --> D["그 도시 우산 메모"]
    C -- "없다" --> E(["다 했다고 말하기"])
    D --> E
```

여기서 눈여겨볼 점은 **가운데 판단(`비 오는 곳이 있나?`)이 처음부터 정해져 있지 않다**는 것입니다. 날씨를 **봐야** 메모를 쓸지 말지가 정해집니다. 어디에도 비가 안 오면 메모는 아예 없습니다.

이렇게 **결과를 보고 다음 행동을 정하는 일을 목표가 끝날 때까지 반복하는 것**, 이것이 이 장의 주제인 **에이전트**입니다.

> [!tip] 반가운 소식
> 에이전트를 만드는 부품은 이미 다 가지고 있습니다.
> **06장 도구 + 09장 Advisor + 03장 구조화 출력**을 조립한 것입니다.
> 이 장은 새 기술을 배우기보다 **이미 아는 부품이 어떻게 맞물려 에이전트가 되는지** 속을 들여다보는 장입니다.

---

## 이 장에서 배우는 것

| # | 내용 | 키워드 |
| --- | --- | --- |
| 1 | 에이전트란 무엇인가 | 자율성, 에이전트 루프 |
| 2 | 모델과 앱 사이에 **실제로 오가는 메시지** | 도구 호출 요청, 도구 응답 |
| 3 | 루프를 돌리는 부품의 구조 | `ToolCallingAdvisor`, 훅 |
| 4 | **실습 1** 루프를 눈으로 보는 첫 에이전트 | `LoopLogAdvisor`, 병렬 도구 호출 |
| 5 | **실습 2** 멈추지 않는 에이전트 막기 | 호출 횟수 제한 |
| 6 | **실습 3** 먼저 계획하고 실행하기 | Plan-and-Execute |
| 7 | **실습 4** 에이전트냐 워크플로냐 | 판단 기준 |

> [!note]
> 이 장은 에이전트의 **기초 샘플**입니다. 12장부터 실제로 쓸 만한 에이전트를 하나씩 만듭니다. (맨 아래 [[#다음 단계 (쓸 만한 에이전트 만들기)|다음 단계]])

---

## 용어 정리

**에이전트의 기본**

| 용어 | 뜻 |
| --- | --- |
| **에이전트** (Agent) | 목표를 받으면 **스스로 다음 행동을 정하고**, 도구를 쓰고, 결과를 보고, 다시 정하기를 **끝날 때까지 반복**하는 프로그램. 영어 agent는 "대리인". 한 줄로 **LLM + 도구 + 반복** |
| **자율성** (Autonomy) | 프로그램이 **스스로 결정하는 정도.** 코드가 순서를 정하면 낮고, 모델이 정하면 높습니다 |
| **에이전트 루프** (Agent Loop) | 생각 → 행동(도구) → 관찰(결과) → 다시 생각…의 반복. 모델이 **도구 없이 답하면** 끝납니다 |
| **턴 / 스텝 / 바퀴** | 루프 한 바퀴 = **모델 호출 1번** + (요청이 있으면) **도구 실행** |
| **ReAct** | **Re**asoning(추론) + **Act**ing(행동). 2022년 논문(Yao 외)에서 붙은 이름. "생각 → 행동 → 관찰"을 번갈아 하는 방식. 요즘 도구 쓰는 에이전트 대부분이 이 방식입니다 |

**메시지와 도구**

| 용어 | 뜻 |
| --- | --- |
| **도구 호출 요청** (Tool Call) | 모델이 돌려주는 "이 도구를 이 인자로 실행해 줘"라는 응답. 모델은 **요청만** 하고 실행은 앱이 합니다 |
| **도구 응답** (Tool Response) | 앱이 도구를 실행한 **결과.** 대화에 붙여 모델에게 다시 보냅니다. 이것이 "관찰" |
| **병렬 도구 호출** | 모델이 **한 번의 응답에 도구 요청을 여러 개** 담는 것 |
| **종료 조건** | 루프가 끝나는 조건. ① 모델이 도구 없이 답함 ② 횟수 제한 ③ `returnDirect` 도구(06장) |
| **컨텍스트 윈도우** | 모델이 한 번에 읽을 수 있는 글의 최대 길이(토큰). 에이전트는 바퀴마다 대화가 길어져 여기에 금방 다가갑니다 |

**Spring AI 부품**

| 용어 | 뜻 |
| --- | --- |
| **`ToolCallingAdvisor`** | 2.0.2에서 **에이전트 루프를 돌리는 Advisor.** ChatClient가 요청마다 **자동으로** 붙입니다 |
| **`ToolCallAdvisor`** | `ToolCallingAdvisor`의 자식. `ToolCallAdvisor.builder()`로 설정을 바꿔 직접 붙일 때 씁니다 |
| **`ToolCallingManager`** | 모델이 요청한 도구를 **찾아서 실제로 실행**하는 부품. 횟수 제한도 여기 겁니다 |
| **`ToolCallLimitBehavior`** | 횟수 제한을 넘었을 때 할 일. `THROW` / `RETURN_ERROR_RESPONSE` |

**설계 방식**

| 용어 | 뜻 |
| --- | --- |
| **워크플로** (Workflow) | 사람이 **순서를 미리 코드로 정해 둔** LLM 호출 흐름. 에이전트와 반대로 **코드가** 다음 할 일을 정합니다 |
| **Plan-and-Execute** | 먼저 **계획(단계 목록)** 을 세우고, 단계를 하나씩 실행하는 방식 |
| **재계획** (Re-planning) | 실행 도중 결과를 보고 **남은 계획을 다시 세우는 것** |
| **Human-in-the-loop** | 결제, 삭제, 메일 발송 같은 중요한 행동 전에 **사람에게 확인받는** 구조 (16장) |

---

## 1. 에이전트란 무엇인가

### 1-1. LLM 앱의 네 단계, 누가 다음 할 일을 정하나

LLM 프로그램은 **"다음에 무엇을 할지 누가 정하는가"** 로 나누면 이해가 쉽습니다.

```mermaid
flowchart LR
    L1["① 단순 호출<br><small>정하는 쪽: 없음</small>"] --> L2["② 도구 한 번<br><small>모델: 쓸까 말까만</small>"]
    L2 --> L3["③ 워크플로<br><small>코드가 순서를 정함</small>"]
    L3 --> L4["④ 에이전트<br><small>모델이 매 바퀴 정함</small>"]
    style L4 stroke-width:3px
```

| 단계 | 우리가 해 본 것 |
| --- | --- |
| ① 단순 호출 | 01장 `/basic`, 한 번 묻고 끝 |
| ② 도구 한 번 | 06장 "지금 몇 시야?" |
| ③ 워크플로 | 08장 RAG. 검색 → 프롬프트 → 답, **순서 고정** |
| ④ **에이전트** | 이번 장. 무엇을, 몇 바퀴 할지 **모델이** 정함 |

> [!warning] 오른쪽으로 갈수록
> **자율성** ↑, 처음 보는 일도 알아서 해냅니다
> 하지만 **예측 가능성** ↓, **비용** ↑, **엉뚱한 길로 갈 위험** ↑
> 그래서 "무조건 에이전트"가 정답은 아닙니다. → [[#5. 실습 4, 에이전트를 쓸까 워크플로를 쓸까|실습 4]]

### 1-2. 사실 06장에서 이미 에이전트를 만들었다

06장의 이 한 줄을 다시 봅니다.

```java
.tools(new DateTimeTools(), new WeatherTools())
```

"지금 몇 시고 서울 날씨는 어때?"라고 물었을 때 모델은 도구 두 개를 부르고, 결과를 보고, 답했습니다. 그 안에서는 이미 **루프**가 돌고 있었습니다. 그때는 "도구 만드는 법"에 집중했기 때문에 넘어갔을 뿐입니다.

|  | 06장 | 11장 (이번) |
| --- | --- | --- |
| 질문 | "서울 날씨 어때?" | "부산과 제주 날씨 보고, 비 오는 곳이면 우산 메모" |
| 도구 | 한 번이면 끝 | **여러 번**, **앞 결과를 보고** 골라야 함 |
| 바퀴 | 1~2바퀴 | 3바퀴 이상 |
| 관심사 | 도구를 **만드는** 법 | **루프 그 자체**. 몇 바퀴? 어떻게 멈추나요? 어디서 망가지나요? |

> [!important] 에이전트라는 특별한 클래스는 없습니다
> "모델이 다음 행동을 고르게 두고, 끝날 때까지 반복하는 **구조**"를 에이전트라고 부를 뿐입니다.
> 그래서 에이전트를 잘 만든다는 건 **루프를 잘 다룬다는 뜻입니다.**

### 1-3. 에이전트를 이루는 네 가지

어떤 에이전트든 뜯어 보면 네 부품으로 되어 있습니다. 사람에 비유하면 쉽습니다.

```mermaid
flowchart TB
    subgraph AG["에이전트"]
        S["지시 = 업무 지침<br><small>시스템 프롬프트</small>"]
        M["모델 = 머리<br><small>ChatClient (Gemini, Ollama)</small>"]
        L["루프 = 끝날 때까지 계속<br><small>ToolCallingAdvisor</small>"]
        T["도구 = 손<br><small>@Tool 메서드, MCP 도구</small>"]
    end
    S -. "어떻게 일할지" .-> M
    M -- "도구 요청" --> L
    L -- "실행" --> T
    T -- "결과" --> L
    L -- "결과 붙여서 다시" --> M
    MEM["기억 (05장)"] -.-> M
    RAG["지식 (08장)"] -.-> M
```

| 부품 | 이번 장 실습에서 |
| --- | --- |
| 모델 | `geminiChatClient` (비교용 `ollamaChatClient`) |
| 도구 | 날씨 조회, 메모 쓰기/보기 |
| 지시 | "도구 결과를 보고 다음 행동을 정한다…" |
| 루프 | `LoopLogAdvisor` (직접 만듭니다) |

점선으로 그린 **기억**과 **지식**은 필요할 때 더합니다. 13장 이후의 "진짜 에이전트"는 이 네 부품 위에 기억과 지식을 얹은 것입니다.

### 1-4. 모델은 도구를 실행하지 못한다 (실제로 오가는 메시지)

> [!important] 에이전트를 이해하는 두 가지 핵심 사실
> 1. **모델은 도구를 직접 실행하지 못합니다.** 모델은 글만 만듭니다. 다만 "이 도구를 이 인자로 불러 줘"라는 **특별한 형식의 글**을 만들 수 있습니다. 실행은 우리 앱(Spring AI)이 합니다.
> 2. **모델은 기억이 없습니다.** (05장) 그래서 바퀴마다 **지금까지의 대화 전체**를 다시 보냅니다.

실습 1의 질문으로 실제 흐름을 따라가 봅니다.

```mermaid
sequenceDiagram
    autonumber
    actor U as 사용자
    participant A as 우리 앱<br>(Spring AI)
    participant M as 모델<br>(Gemini)
    participant T as 도구<br>(Java 메서드)

    U->>A: 부산과 제주 날씨 보고 비 오면 메모 남겨줘

    rect rgba(80, 140, 255, 0.12)
    Note over A,T: 1바퀴
    A->>M: System + User + 도구 목록
    M-->>A: 도구 요청 두 개 getWeather(부산), getWeather(제주)
    A->>T: getWeather(부산), getWeather(제주)
    T-->>A: 흐림 18도 / 비 16도
    end

    rect rgba(255, 170, 60, 0.12)
    Note over A,T: 2바퀴
    A->>M: 앞의 대화 전체 + 도구 결과 두 개
    M-->>A: 도구 요청 addNote(제주 갈 때 우산 챙기기)
    A->>T: addNote(...)
    T-->>A: 메모 저장됨 (총 1개)
    end

    rect rgba(60, 200, 120, 0.12)
    Note over A,T: 3바퀴
    A->>M: 앞의 대화 전체 + addNote 결과
    M-->>A: 글 답 (도구 요청 없음) → 루프 끝
    end

    A-->>U: 부산과 제주 날씨 확인하고 메모를 남겼습니다
```

**바퀴마다 모델에게 가는 대화 목록**은 이렇게 자랍니다.

| 메시지 | 1바퀴 | 2바퀴 | 3바퀴 |
| --- | :---: | :---: | :---: |
| `[System]` 너는 개인 비서 에이전트다… | O | O | O |
| `[User]` 부산이랑 제주 날씨 확인하고… | O | O | O |
| `[Assistant]` 도구 요청 getWeather(부산), getWeather(제주) |  | O | O |
| `[Tool]` 흐림, 18도 |  | O | O |
| `[Tool]` 비, 16도 |  | O | O |
| `[Assistant]` 도구 요청 addNote(제주 갈 때 우산 챙기기) |  |  | O |
| `[Tool]` 메모 저장됨 (총 1개) |  |  | O |
| **보내는 메시지 수** | **2** | **5** | **7** |

> [!example]- 실제 메시지 모양 펼쳐 보기 (2바퀴)
> ```
> [System]    너는 사용자의 개인 비서 에이전트다. …
> [User]      부산이랑 제주 날씨 확인하고, …
> [Assistant] toolCalls = [ getWeather({"city":"부산"}), getWeather({"city":"제주"}) ]   ← 모델 자신이 했던 요청
> [Tool]      getWeather → "흐림, 18도"                                                  ← 관찰
> [Tool]      getWeather → "비, 16도"
> ```
> 모델은 이 목록 전체를 읽고 "제주가 비니까 제주 메모를 쓰자"고 판단합니다.

이 그림에서 나오는 **세 가지 결론**이 이 장 전체를 꿰뚫습니다.

> [!summary] 세 가지 결론
> 1. **바퀴가 늘수록 보내는 글이 길어집니다.** 3바퀴면 모델을 3번 부르고, 뒤로 갈수록 입력이 많습니다. → 에이전트가 비싼 이유
> 2. **모델은 대화에 쌓인 도구 결과를 보고 다음 행동을 정합니다.** 도구가 엉뚱한 결과를 주면 에이전트도 엉뚱하게 갑니다.
> 3. **도구 설명(`description`)이 모델이 도구에 대해 아는 전부입니다.** 모델은 Java 코드를 못 봅니다. 06장에서 "설명이 곧 사용 설명서"라고 한 이유

> [!question]- 더 알아보기: 모델은 왜 "도구 호출"을 할 줄 아나요?
> 요즘 모델은 학습할 때 "도구 목록이 주어지면, 필요할 때 정해진 JSON 형식으로 호출을 요청하는" 연습을 따로 합니다.
> 그래서 Ollama 모델도 `tools` 기능이 있는 것과 없는 것이 있습니다. (06장: `ollama show <모델>`의 Capabilities)

### 1-5. Spring AI 2.0.2에서 루프가 사는 곳, `ToolCallingAdvisor`

이 루프는 Spring AI의 어디에서 돌까요? jar를 열어서 직접 확인했습니다.

#### ① 1.x에서는 모델 안, 2.0.2에서는 Advisor

```mermaid
flowchart LR
    subgraph V1["1.x"]
        direction TB
        C1["ChatClient"] --> M1["ChatModel<br>루프가 여기 안에"]
    end
    subgraph V2["2.0.2"]
        direction TB
        C2["ChatClient"] --> AD["ToolCallingAdvisor<br>루프가 여기로 나옴"] --> M2["ChatModel<br>한 번 호출만"]
    end
```

- **1.x**: `OllamaChatModel.call()` 안에서 도구를 실행하고 자신을 다시 불렀습니다. 루프를 바꾸려면 `internalToolExecutionEnabled(false)`로 끄고 직접 짜야 했습니다.
- **2.0.2**: 루프가 **Advisor로 나왔습니다.** `ToolCallingChatOptions`에 `internalToolExecutionEnabled`가 **아예 없습니다.**

#### ② 자동으로, 딱 하나만 붙는다

| 사실 | 근거 (jar 확인) | 결과 |
| --- | --- | --- |
| 자동으로 붙습니다 | `DefaultChatClient`가 `autoRegisterToolCallingAdvisor()` 호출 | 06장에서 아무것도 안 했는데 도구가 불렸습니다 |
| 하나만 됩니다 | `validateSingleToolAdvisor()` | 우리가 하나 붙이면 **자동 것 대신 그걸 씁니다** (실습 1) |

#### ③ 거의 맨 바깥에 선다 → 안쪽 Advisor는 바퀴마다 다시 돈다

```
ToolCallingAdvisor.DEFAULT_ORDER = -2147483348   (= Integer.MIN_VALUE + 300)
```

09장 양파 구조에서 **order가 작을수록 바깥**이었습니다. 루프가 거의 맨 바깥에 있으므로, **그보다 안쪽의 Advisor들은 바퀴마다 다시 실행됩니다.**

```mermaid
flowchart LR
    REQ(["요청"]) --> LOOP
    subgraph LOOP["ToolCallingAdvisor (가장 바깥)"]
        direction TB
        R1["1바퀴: Masking → Timing → 모델"]
        R2["2바퀴: Masking → Timing → 모델"]
        R3["3바퀴: Masking → Timing → 모델"]
        R1 --> R2 --> R3
    end
    LOOP --> RES(["최종 답"])
```

> [!note] 우리 프로젝트에서는
> 09장에서 `ollamaChatClient`에 `MaskingAdvisor`, `TimingAdvisor`를 기본으로 붙였었습니다. 그대로 두고 Ollama로 에이전트를 돌리면 `[timing]` 로그가 **바퀴 수만큼** 찍힐 것입니다. (실습 1에서 확인)
> 지금 `AiClientConfig`에서는 이 줄을 주석 처리해 두었으니, 확인하려면 잠깐 되살립니다.

#### ④ 루프를 들여다보는 구멍, 훅(hook)

`ToolCallingAdvisor`는 상속해서 고칠 수 있게 `protected` 메서드를 열어 두었습니다. 루프 안에서 각 훅이 **언제** 불리는지 그림으로 봅니다. 파란 칸이 실습 1에서 오버라이드할 훅입니다.

```mermaid
flowchart TD
    S(["요청 도착"]) --> I["doInitializeLoop<br><small>루프 시작 전 1번</small>"]
    I --> B["doBeforeCall<br><small>매 바퀴 모델 호출 전</small>"]
    B --> C["chain.nextCall<br><small>안쪽 Advisor → 모델</small>"]
    C --> AF["doAfterCall<br><small>매 바퀴 모델 응답 후</small>"]
    AF --> Q{"도구 요청이<br>있나?"}
    Q -- "없음 ①" --> F["doFinalizeLoop<br><small>루프 끝 1번</small>"]
    Q -- "있음" --> X["ToolCallingManager<br><small>도구 실행 + 횟수 검사</small>"]
    X -- "제한 초과 ②" --> F
    X --> RD{"returnDirect<br>도구였나?"}
    RD -- "예 ③" --> F
    RD -- "아니오" --> N["doGetNextInstructionsForToolCall<br><small>대화 + 도구 결과로 다음 요청</small>"]
    N --> B
    F --> E(["최종 응답"])

    classDef hook fill:#dbe8ff,stroke:#3b6fd8,color:#111
    class I,AF,F hook
```

> 그림의 ①②③이 [[#용어 정리|종료 조건]] 세 가지입니다. 실제 소스를 그대로 옮긴 것이 아니라 **이해를 위해 단순화한** 흐름입니다.

| 훅 | 언제 | 쓸모 |
| --- | --- | --- |
| `doInitializeLoop` | 루프 시작 전 1번 | 시작 로그, 준비 |
| `doBeforeCall` | 매 바퀴 모델 호출 **전** | 바퀴마다 요청 고치기 |
| `doAfterCall` | 매 바퀴 모델 응답 **후** | **모델이 어떤 도구를 요청했는지** 보기 |
| `doGetNextInstructionsForToolCall` | 도구 실행 후 | 다음 바퀴에 보낼 대화 고치기 |
| `doFinalizeLoop` | 루프 끝 1번 | 끝 로그, 최종 응답 고치기 |

> [!tip] 09장과 연결하기
> **Spring AI 2.0.2의 에이전트 루프 = Advisor 하나.**
> 09장의 `chain.nextCall()`을 **한 번이 아니라 여러 번** 부르는 Advisor라고 보면 맞습니다.
> 바이트코드로 보니 부모의 `doAfterCall`은 받은 응답을 **그대로 돌려줄 뿐**입니다(`aload_1; areturn`). 그래서 오버라이드해서 로그만 찍고 `super`를 부르면 동작은 하나도 안 바뀝니다.

### 1-6. 모델 고르기와 비용

에이전트는 판단을 **여러 번 이어 가야** 합니다. 앞 바퀴에서 무엇을 했는지 기억하고, 목표를 잊지 않고, 도구 결과를 제대로 읽어야 합니다. 작은 모델은 이 중 하나에서 잘 무너집니다.

- 이 장의 기본 모델: **Gemini `gemini-3.5-flash`**
- 같은 요청을 **Ollama `gemma4:e4b`** 로 돌려 **어디서 무너지는지** 비교합니다. 이 장에서 가장 많이 배우는 실험입니다.

**비용 감 잡기.** 질문 300토큰, 바퀴마다 도구 결과와 요청이 약 80토큰씩 붙는다고 하면:

```mermaid
flowchart LR
    T1["1바퀴<br>입력 300"] --> T2["2바퀴<br>입력 약 380"] --> T3["3바퀴<br>입력 약 460"] --> SUM(["합계 약 1,140<br>한 번 묻는 것의 약 4배"])
```

바퀴가 10번이면 훨씬 커집니다. 그래서 실습 2의 **횟수 제한**이 중요합니다.

> [!warning] Gemini 무료 API
> **분당 요청 수 제한**이 있습니다. 에이전트는 질문 하나에 모델을 여러 번 부르니 금방 닿습니다.
> 문서를 만들며 `503 This model is currently experiencing high demand`(서버 과부하)도 한 번 만났습니다. 잠시 뒤에 다시 돌리면 지나갑니다.

---

## 2. 실습 1, 루프를 눈으로 보는 첫 에이전트

### 2-0. 이번 실습에서 만들 것

```mermaid
flowchart LR
    C["AgentController<br><small>/agent/assistant</small>"]
    C -- ".advisors(...)" --> L["LoopLogAdvisor<br><small>extends ToolCallingAdvisor</small>"]
    L -- "생성자로 받음" --> MGR["ToolCallingManager"]
    C -- ".tools(...)" --> T1["DateTimeTools<br><small>06장</small>"]
    C -- ".tools(...)" --> T2["WeatherTools<br><small>06장</small>"]
    C -- ".tools(...)" --> T3["NoteTools<br><small>새로</small>"]
```

| 파일 | 하는 일 |
| --- | --- |
| `agent/LoopLogAdvisor.java` | 루프를 돌면서 **바퀴마다 로그**를 찍습니다 |
| `agent/NoteTools.java` | 에이전트가 쓸 **메모 도구** |
| `agent/AgentController.java` | `/agent/assistant`, 비서 에이전트 |

> [!warning] 시작 전에
> 10장에서 MCP 클라이언트를 넣었기 때문에 앱이 시작될 때 `mcp-server`(8081)에 접속합니다.
> **`./gradlew :mcp-server:bootRun`을 먼저** 띄웁니다.

### 2-1. 루프 로그 Advisor

`agent/LoopLogAdvisor.java`

```java
package com.brunosong.springai.agent;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClientRequest;
import org.springframework.ai.chat.client.ChatClientResponse;
import org.springframework.ai.chat.client.advisor.ToolCallingAdvisor;
import org.springframework.ai.chat.client.advisor.api.CallAdvisorChain;
import org.springframework.ai.chat.messages.AssistantMessage;
import org.springframework.ai.model.tool.ToolCallingManager;

@Slf4j
public class LoopLogAdvisor extends ToolCallingAdvisor {

    public LoopLogAdvisor(ToolCallingManager toolCallingManager) {
        // (실행 매니저, 도구 호출인지 판별기, 순서, 대화 기록 유지)
        super(toolCallingManager, DEFAULT_TOOL_EXECUTION_ELIGIBILITY_CHECKER, DEFAULT_ORDER, true);
    }

    @Override
    protected ChatClientRequest doInitializeLoop(ChatClientRequest request, CallAdvisorChain chain) {
        log.info("[agent] ===== 루프 시작 =====");
        return super.doInitializeLoop(request, chain);
    }

    @Override
    protected ChatClientResponse doAfterCall(ChatClientResponse response, CallAdvisorChain chain) {
        AssistantMessage out = response.chatResponse().getResult().getOutput();
        if (out.hasToolCalls()) {
            out.getToolCalls().forEach(tc ->
                    log.info("[agent] 행동 → {}({})", tc.name(), tc.arguments()));
        } else {
            log.info("[agent] 최종 답 → {}", out.getText());
        }
        return super.doAfterCall(response, chain);
    }

    @Override
    protected ChatClientResponse doFinalizeLoop(ChatClientResponse response, CallAdvisorChain chain) {
        log.info("[agent] ===== 루프 끝 =====");
        return super.doFinalizeLoop(response, chain);
    }
}
```

#### 코드 읽기

**① `extends ToolCallingAdvisor`**
루프를 **새로 짜지 않습니다.** Spring AI의 루프를 그대로 쓰면서 훅만 끼웁니다. 09장에서 `CallAdvisor`를 처음부터 구현했던 것과 다른 점입니다.

**② 생성자 `super(…)`의 네 인자**

| # | 인자 | 뜻 |
| --- | --- | --- |
| 1 | `toolCallingManager` | 도구를 실제로 실행할 부품. 실습 2에서 여기에 **횟수 제한**을 겁니다 |
| 2 | `DEFAULT_TOOL_EXECUTION_ELIGIBILITY_CHECKER` | "이 응답이 도구 호출 요청인가?"를 판별하는 기본 판별기 |
| 3 | `DEFAULT_ORDER` | 자동으로 붙는 것과 같은 순서 (거의 맨 바깥) |
| 4 | `true` | 루프 안에서 **대화 기록 유지.** 1-4처럼 바퀴마다 앞 대화를 다 보내려면 `true` |

**③ `doAfterCall` 안**

| 코드 | 뜻 |
| --- | --- |
| `response.chatResponse().getResult().getOutput()` | 이번 바퀴 모델 응답 = 1-4의 `[Assistant]` 줄 |
| `out.hasToolCalls()` | 모델이 글 대신 **도구를 요청했나요?** 그렇다면 한 바퀴 더 돌아갑니다 |
| `tc.name()`, `tc.arguments()` | 요청한 도구 이름과 인자. 인자는 **JSON 문자열** (`{"city":"부산"}`) |
| `return super.doAfterCall(…)` | 부모 동작(그대로 돌려줌) 유지. 로그만 끼우고 루프는 안 건드립니다 |

> [!question]- 왜 `@Component`로 만들지 않았나요?
> 실습 2에서 요청마다 **다른 `ToolCallingManager`(다른 횟수 제한)** 를 넣어야 합니다. 그래서 빈 하나로 만들지 않고 요청 때 `new`로 만듭니다.
> Advisor 안에 요청별 상태(필드)를 두지 않았으니 공유해도 문제는 없습니다. (09장 "자주 하는 실수" 참고)

### 2-2. 메모 도구

`agent/NoteTools.java`

```java
package com.brunosong.springai.agent;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;

import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;

@Slf4j
public class NoteTools {

    private final List<String> notes = new CopyOnWriteArrayList<>();

    @Tool(description = "메모를 하나 남긴다")
    public String addNote(@ToolParam(description = "남길 메모 내용") String text) {
        log.info("[tool] addNote({})", text);
        notes.add(text);
        return "메모 저장됨 (총 " + notes.size() + "개)";
    }

    @Tool(description = "지금까지 남긴 메모를 모두 본다")
    public List<String> listNotes() {
        log.info("[tool] listNotes()");
        return notes;
    }
}
```

#### 코드 읽기

> [!tip] 읽기 도구와 쓰기 도구를 짝으로
> `listNotes`(읽기)와 `addNote`(쓰기)를 같이 줍니다. 에이전트는 보통 **보고 → 판단하고 → 바꾸고 → 확인**하기 때문입니다.

> [!tip] 도구 결과는 넉넉하게
> `addNote`가 `"저장됨"`이 아니라 **`"총 n개"`까지** 돌려줍니다. 도구 결과는 모델이 보는 **관찰**입니다. 정보가 많을수록 다음 판단을 잘합니다. (예: 메모를 두 번 쓰는 실수를 스스로 알아챕니다)

- `CopyOnWriteArrayList`: 이 객체는 컨트롤러 필드라 **여러 요청이 같이** 씁니다. 06장 `TodoTools`처럼 스레드 안전한 리스트를 씁니다.
- 메모는 **앱을 재시작하기 전까지 쌓입니다.** 일부러 그렇게 했습니다. 다음 요청에서 "메모 전부 보여줘" 하면 앞 요청의 메모도 보입니다.

### 2-3. 비서 에이전트 컨트롤러

`agent/AgentController.java`

```java
package com.brunosong.springai.agent;

import com.brunosong.springai.tool.DateTimeTools;
import com.brunosong.springai.tool.WeatherTools;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.model.tool.ToolCallingManager;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@Slf4j
@RestController
@RequestMapping("/agent")
public class AgentController {

    private static final String SYSTEM = """
            너는 사용자의 개인 비서 에이전트다.
            - 목표를 이루기 위해 필요한 도구를 스스로 골라 순서대로 사용한다.
            - 도구 결과를 확인한 뒤 다음 행동을 정한다.
            - 모르는 정보는 지어내지 말고 도구로 확인한다.
            - 목표를 다 이루면 무엇을 했는지 짧게 보고하고 끝낸다.
            """;

    private final ChatClient gemini;
    private final ChatClient ollama;
    private final NoteTools noteTools = new NoteTools();

    public AgentController(@Qualifier("geminiChatClient") ChatClient gemini,
                           @Qualifier("ollamaChatClient") ChatClient ollama) {
        this.gemini = gemini;
        this.ollama = ollama;
    }

    @GetMapping("/assistant")
    public String assistant(
            @RequestParam(defaultValue = "부산이랑 제주 날씨 확인하고, 비 오는 곳이 있으면 '<도시> 갈 때 우산 챙기기' 메모 남겨줘") String goal,
            @RequestParam(defaultValue = "gemini") String model) {

        ChatClient client = model.equals("ollama") ? ollama : gemini;

        return client.prompt()
                .system(SYSTEM)
                .user(goal)
                .tools(new DateTimeTools(), new WeatherTools(), noteTools)
                .advisors(new LoopLogAdvisor(ToolCallingManager.builder().build()))
                .call()
                .content();
    }
}
```

#### 코드 읽기 (시스템 프롬프트 한 줄씩)

에이전트의 시스템 프롬프트는 일반 챗봇과 달리 **"어떻게 일할지"** 를 적습니다.

```mermaid
flowchart LR
    P1["역할<br><small>개인 비서 에이전트</small>"] --> P2["행동 허락<br><small>스스로 골라 순서대로</small>"]
    P2 --> P3["ReAct<br><small>결과 보고 다음 행동</small>"]
    P3 --> P4["환각 방지<br><small>지어내지 말고 확인</small>"]
    P4 --> P5["종료 조건<br><small>다 하면 보고하고 끝</small>"]
```

| 줄 | 왜 넣었나 | 빼면 생기는 일 |
| --- | --- | --- |
| "개인 비서 에이전트다" | **역할** | 대답만 하고 행동하지 않으려 합니다 |
| "스스로 골라 순서대로" | **행동해도 된다는 허락** | "날씨를 확인해 볼까요?" 하고 되묻습니다 |
| "결과를 확인한 뒤 다음 행동" | **ReAct** 방식 명시 | 결과를 안 보고 한 번에 다 하려다 틀립니다 |
| "지어내지 말고 도구로 확인" | **환각 방지** | 날씨를 그럴듯하게 지어냅니다 (작은 모델에서 특히) |
| "다 이루면 보고하고 끝낸다" | **종료 조건** | 확인한다며 `listNotes`를 계속 부릅니다 |

#### 코드 읽기 (호출 부분)

| 코드 | 뜻 |
| --- | --- |
| `.tools(new DateTimeTools(), new WeatherTools(), noteTools)` | 에이전트의 **손.** 시간 도구는 이번 질문에 필요 없지만 일부러 넣었습니다. 모델이 **필요한 도구만 고르는지** 보려고 |
| `.advisors(new LoopLogAdvisor(…))` | 자동 `ToolCallingAdvisor` **대신** 우리 루프를 씁니다 |
| `ToolCallingManager.builder().build()` | 제한 없는 기본 실행 부품. 실습 2에서 제한을 겁니다 |

### 2-4. 실행과 결과 읽기

```
GET http://localhost:8080/agent/assistant
```

> [!success] 직접 확인한 결과 (2026-11-13, Gemini `gemini-3.5-flash`, 기본 질문)
> ```
> [agent] ===== 루프 시작 =====
> [agent] 행동 → getWeather({"city":"부산"})     ┐ 1바퀴: 두 도시를 한 번에 (병렬 도구 호출)
> [agent] 행동 → getWeather({"city":"제주"})     ┘
> [tool] getWeather(city=부산)
> [tool] getWeather(city=제주)
> [agent] 행동 → addNote({"text":"제주 갈 때 우산 챙기기"})   ← 2바퀴: 결과를 보고 판단
> [tool] addNote(제주 갈 때 우산 챙기기)
> [agent] 최종 답 → 부산과 제주의 날씨를 확인하고 …          ← 3바퀴
> [agent] ===== 루프 끝 =====
> ```
> 응답:
> ```
> 부산과 제주의 날씨를 확인하고 필요한 메모를 등록했습니다.
> - 부산 날씨: 흐림 (18℃)
> - 제주 날씨: 비 (16℃)
> 제주에 비 소식이 있어 "제주 갈 때 우산 챙기기" 메모를 남겼습니다.
> ```

**이 로그에서 읽어야 할 다섯 가지**

| # | 관찰 | 의미 |
| --- | --- | --- |
| 1 | **3바퀴, 모델 호출 3번** | 1-4의 시퀀스 그림 그대로입니다 |
| 2 | 1바퀴에 `getWeather`가 **두 개** | **병렬 도구 호출.** 서로 상관없는 조회라 한 번에 요청 → 바퀴가 줄어 빠르고 저렴합니다 |
| 3 | `addNote`를 **제주만** 불렀습니다 | 코드 어디에도 `if (날씨.contains("비"))`가 없습니다. **판단은 모델이 했습니다.** 이게 워크플로와 에이전트의 차이 |
| 4 | `getCurrentDateTime`, `listNotes`는 **안 불렸습니다** | 필요한 도구만 골랐습니다 |
| 5 | `[agent]` 로그가 찍혔습니다 | 자동 루프 대신 **우리 `LoopLogAdvisor`가 돌았다**는 증거 |

### 해 보기

> [!example] 실험 1: 조건 판단 + 세 가지 도구
> `goal=서울 날씨 보고 맑으면 '빨래하기' 메모, 아니면 '실내 운동' 메모 남기고, 지금까지 메모 전부 보여줘`
> - 몇 바퀴 도나요?
> - `listNotes`는 **메모를 쓴 다음에** 불렸나요? (순서가 중요한 일은 병렬로 부르면 안 됩니다. 모델이 그걸 알까요?)

> [!example] 실험 2: 작은 모델과 비교 (`&model=ollama`)
> - 바퀴 수가 같은가요?
> - 도구를 안 부르고 날씨를 **지어내지** 않았나요?
> - 메모를 **안 남기고** "남겼습니다"라고 하지 않았나요? → 로그에 `[tool] addNote`가 진짜로 있는지 확인
> - `[timing]` 로그가 **바퀴마다** 찍히나요? (1-5 ③ 확인, `AiClientConfig` 주석을 잠깐 풉니다)

> [!example] 실험 3: 자동 루프 확인
> `.advisors(new LoopLogAdvisor(...))` 줄을 지우고 실행
> → `[agent]` 로그는 사라지지만 도구는 여전히 불립니다. **자동으로 붙는 `ToolCallingAdvisor`가 있다**는 증거

> [!example] 실험 4: 대화가 쌓이는 것 보기
> `.advisors(new LoopLogAdvisor(...), new SimpleLoggerAdvisor())`
> → 로그의 request가 바퀴마다 **점점 길어지는지** 봅니다. 1-4의 "대화 목록 표"가 실제로 보입니다.
> (`SimpleLoggerAdvisor`는 order가 루프보다 커서 **안쪽**에 있으니 바퀴마다 찍힙니다)

> [!example] 실험 5: 시스템 프롬프트 빼 보기
> `.system(SYSTEM)`을 지우고 실험 1 질문 → 무엇이 달라지나요? 2-3의 표와 비교합니다.

> [!todo] 직접 돌려 본 결과
> (실습 후 채우기)

---

## 3. 실습 2, 멈추지 않는 에이전트 막기 (호출 횟수 제한)

### 3-0. 왜 필요한가

실습 1의 에이전트는 3바퀴 만에 스스로 멈췄습니다. 하지만 **항상** 스스로 멈춘다는 보장은 없습니다.

```mermaid
flowchart LR
    A["도구가 계속 실패<br><small>일시적 오류, 다시 시도하세요</small>"] --> X(["끝없이 재시도"])
    B["도구 결과가 애매<br><small>확인한다며 또 호출</small>"] --> X
    C["사용자가 될 때까지 해<br><small>모델은 성실하게 따름</small>"] --> X
    X --> D["바퀴마다 비용이<br>커지면서 나감"]
```

채팅이면 사람이 끊으면 되지만, 서버의 에이전트는 아무도 안 보고 있습니다. 그래서 에이전트에는 반드시 **브레이크**가 있어야 합니다. 브레이크는 두 겹으로 겁니다.

| | 방법 | 성격 |
| --- | --- | --- |
| **부드러운 제한** | 시스템 프롬프트: "2번 실패하면 포기하고 알려라" | 모델이 **따르면** 멈춥니다. 어길 수도 있습니다 |
| **딱딱한 제한** | 코드: "도구는 최대 3번" | 모델이 어떻게 하든 **반드시** 멈춥니다 |

이번 실습은 딱딱한 제한을 다룹니다.

### 3-1. 계속 실패하는 도구 만들기

일부러 **항상 실패하는** 도구를 `NoteTools`에 추가합니다.

```java
    @Tool(description = "외부 캘린더에서 일정을 조회한다")
    public String getCalendar(@ToolParam(description = "날짜. 예: 2026-11-14") String date) {
        log.info("[tool] getCalendar({})", date);
        return "일시적 오류. 잠시 후 다시 시도하세요.";   // 항상 실패
    }
```

> [!note]
> "잠시 후 다시 시도하세요"는 모델에게 **다시 부르라는 신호**처럼 읽힙니다. 실제 외부 API도 이런 메시지를 자주 돌려줍니다.

### 3-2. 횟수 제한 걸기

`AgentController`에 추가 (`import org.springframework.ai.model.tool.ToolCallLimitBehavior;`)

```java
    @GetMapping("/limited")
    public String limited(
            @RequestParam(defaultValue = "내일 일정 꼭 확인해서 알려줘. 될 때까지 다시 시도해.") String goal,
            @RequestParam(defaultValue = "ollama") String model,
            @RequestParam(defaultValue = "RETURN_ERROR_RESPONSE") ToolCallLimitBehavior behavior) {

        ToolCallingManager manager = ToolCallingManager.builder()
                .maxCallsPerTool(3)                       // 도구 하나당 최대 3번
                .maxTotalToolCalls(6)                     // 전체 최대 6번
                .onLimitExceeded(behavior)                // THROW 또는 RETURN_ERROR_RESPONSE
                .build();

        ChatClient client = model.equals("gemini") ? gemini : ollama;
        return client.prompt()
                .system(SYSTEM)
                .user(goal)
                .tools(new DateTimeTools(), noteTools)
                .advisors(new LoopLogAdvisor(manager))
                .call()
                .content();
    }
```

#### 코드 읽기

```mermaid
flowchart LR
    B["ToolCallingManager.builder()"] --> R["제한 설정<br><small>maxCallsPerTool(3)<br>maxTotalToolCalls(6)<br>onLimitExceeded(...)</small>"]
    R --> M["manager"]
    M -- "생성자로 꽂기" --> L["LoopLogAdvisor"]
    L -- ".advisors(...)" --> C["ChatClient 요청"]
```

| 코드 | 뜻 |
| --- | --- |
| `ToolCallingManager.builder()` | 도구 실행 부품을 직접 만듭니다. 실제 타입은 `DefaultToolCallingManager.Builder` |
| `maxCallsPerTool(3)` | **같은 도구**는 한 요청에서 최대 3번 |
| `maxTotalToolCalls(6)` | 모든 도구 **합쳐서** 최대 6번 |
| `onLimitExceeded(behavior)` | 넘었을 때 할 일. URL로 받아 바꿔 가며 실험 (Spring이 `"THROW"`를 enum으로 바꿔 줍니다) |
| `new LoopLogAdvisor(manager)` | 제한 건 manager를 **루프에 꽂습니다.** 실습 1에서 생성자로 manager를 받게 만든 이유 |
| 기본 모델이 `ollama` | 3-3에서 보듯 Gemini + `RETURN_ERROR_RESPONSE`는 2.0.2에서 에러가 납니다 |

> [!info]- `DefaultToolCallingManager.Builder` 제한 설정 전체 (jar 확인)
> | 메서드 | 뜻 |
> | --- | --- |
> | `maxCallsPerTool(n)` | 모든 도구에 대해 하나당 최대 n번 |
> | `maxCallsPerTool("getCalendar", n)` | 특정 도구만 따로 제한 |
> | `maxTotalToolCalls(n)` | 모든 도구 합쳐서 최대 n번 |
> | `excludeToolFromLimit("listNotes")` | 이 도구는 제한에서 뺍니다 (싸고 안전한 읽기 도구 등) |
> | `unlimitedCallsPerTool()` / `unlimitedTotalToolCalls()` | 제한 없음 |
> | `onLimitExceeded(THROW)` | 넘으면 **루프를 바로 끝내고** 제한 메시지를 답으로 |
> | `onLimitExceeded(RETURN_ERROR_RESPONSE)` | 제한 메시지를 **도구 결과처럼 모델에게** 주고 마무리를 맡깁니다 |

### 3-3. 두 방식은 어떻게 다른가

같은 질문 `내일 일정 꼭 확인해서 알려줘. 될 때까지 다시 시도해.`로 돌린 흐름입니다.

```mermaid
flowchart TD
    S(["내일 일정 알려줘<br>될 때까지 다시 시도해"]) --> G1["getCalendar 일시적 오류"]
    G1 --> G2["getCalendar 일시적 오류"]
    G2 --> G3["getCalendar 일시적 오류"]
    G3 --> G4{"4번째 요청<br>제한 3번 초과"}

    G4 -- "THROW" --> T1["루프 즉시 종료"]
    T1 --> T2(["영어 제한 메시지가<br>그대로 최종 답"])

    G4 -- "RETURN_ERROR_RESPONSE" --> R1["제한 메시지를<br>도구 결과처럼 대화에 넣음"]
    R1 --> R2["모델이 한 번 더 생각"]
    R2 --> R3(["여러 번 시도했으나…<br>자연스러운 한국어 답"])
    R1 -. "Gemini라면" .-> E(["500 에러<br>Failed to parse JSON"])

    classDef bad fill:#ffe0e0,stroke:#d33,color:#111
    classDef good fill:#ddf5e3,stroke:#2a8a4a,color:#111
    class E bad
    class R3 good
```

> [!success] 직접 확인한 결과 (2026-11-13)
> | 방식 | 사용자가 받는 글 |
> | --- | --- |
> | **`THROW`** (Ollama, Gemini 같음) | `Tool call limit (3) exceeded for tool 'getCalendar'. No further calls to this tool are allowed in this turn.` |
> | **`RETURN_ERROR_RESPONSE`** (Ollama) | "내일(11월 14일) 일정을 확인하기 위해 여러 번 시도했으나, 시스템에서 '일시적 오류'가 발생하여 일정을 조회하지 못했습니다. … 잠시 후에 다시 요청해주시면 감사하겠습니다." |
> | **`RETURN_ERROR_RESPONSE`** (Gemini) | 500 `Failed to parse JSON: Tool call limit (3) exceeded…` |

#### 여기서 알게 된 것 세 가지

> [!note] ① `THROW`라는 이름과 달리 컨트롤러까지 예외가 오지 않습니다
> `ToolCallingAdvisor`가 `ToolCallLimitExceededException`을 **안에서 잡아서** `buildGeneration()`으로 응답을 만듭니다. (바이트코드 catch 블록 확인)
> 그래서 컨트롤러에 `try/catch`를 넣어도 안 걸립니다. 대신 사용자에게 **영어 제한 메시지가 그대로** 갑니다.

> [!tip] ② 사용자 경험은 `RETURN_ERROR_RESPONSE`가 더 좋습니다
> 모델이 "몇 번 시도했지만 안 됐다"를 사람 말로 설명해 줍니다. 대신 모델을 **한 번 더** 부릅니다.

> [!warning] ③ Gemini + `RETURN_ERROR_RESPONSE`는 2.0.2에서 깨집니다
> `GoogleGenAiChatModel`은 도구 결과를 Gemini에 보낼 때 **JSON으로 파싱**합니다.
>
> | 도구 결과 | Gemini로 보낼 때 |
> | --- | --- |
> | 보통 도구의 `String` → `"\"흐림, 18도\""` (JSON 문자열로 변환됨) | 파싱 성공 |
> | 제한 메시지 → `Tool call limit (3) exceeded…` (그냥 글) | 파싱 실패 → 500 |
>
> 그래서 **Gemini에서는 `THROW`** 를 씁니다.

> [!important] 같은 코드인데 모델에 따라 결과가 다릅니다
> 에이전트를 만들면 자주 겪는 일입니다. **"모델을 바꾸면 다시 테스트한다"** 를 원칙으로 삼습니다.

### 해 보기

> [!example] 실험 1: 제한이 없으면?
> `ToolCallingManager.builder().build()`로 같은 질문 → `getCalendar`를 몇 번 부르고 멈추나요? 스스로 멈추나요?
> (기본값이 제한 없음인지 확인. 너무 오래 돌면 앱을 끕니다)

> [!example] 실험 2: 기본값으로 실행
> `/agent/limited` (Ollama + `RETURN_ERROR_RESPONSE`) → 3-3 표처럼 되나요?

> [!example] 실험 3: `THROW`를 한국어로
> `?behavior=THROW` → 영어 메시지가 그대로 나옵니다. **한국어 안내로 바꾸려면?**
> 힌트: `LoopLogAdvisor`의 `doFinalizeLoop`에서 응답 글이 `Tool call limit`으로 시작하면 바꾼 응답을 돌려줍니다. (09장 `BlockAdvisor` 참고)

> [!example] 실험 4: Gemini 에러 직접 보기
> `?model=gemini` → 500 에러 확인 → `&behavior=THROW`로 바꾸면 되는지 확인

> [!example] 실험 5: 부드러운 제한
> 시스템 프롬프트에 `"도구가 2번 실패하면 더 시도하지 말고 사용자에게 알려라"` 추가
> → 코드 제한(3번)에 걸리기 **전에** 스스로 멈추나요? Gemini와 Ollama가 다르게 행동하나요?

> [!todo] 직접 돌려 본 결과
> (실습 후 채우기)

---

## 4. 실습 3, 먼저 계획하고 실행하기 (Plan-and-Execute)

### 4-0. 한 걸음씩 가는 방식의 약점

실습 1의 에이전트(ReAct)는 매 바퀴 "지금 할 일 하나"를 정했습니다. 짧은 일에는 이게 가장 좋습니다. 하지만 일이 길어지면 약점이 드러납니다.

| 약점 | 왜 생기나 |
| --- | --- |
| **목표를 잊습니다** | 대화가 길어지면 맨 처음 질문이 앞으로 밀려나 덜 중요하게 다뤄집니다 |
| **같은 일을 반복합니다** | 앞에서 한 일을 잊고 또 합니다 |
| **진행 상황이 안 보입니다** | 루프 안에서만 판단하니 "계획"이 사람 눈에 안 보입니다 |

사람도 큰 일을 할 때는 **할 일 목록**부터 씁니다. 에이전트도 그렇게 할 수 있습니다.

```mermaid
flowchart LR
    G(["목표"]) --> P
    subgraph P["① 계획: 생각만"]
        P1["모델 1번<br><small>도구 없음<br>.entity(Plan.class)</small>"]
    end
    P --> E
    subgraph E["② 실행: 단계마다 작은 에이전트"]
        direction TB
        E1["단계 1: 서울 날씨"] --> E2["단계 2: 부산 날씨"] --> E3["단계 3: 제주 날씨"] --> E4["단계 4: 날씨별 메모"] --> E5["단계 5: 메모 목록"]
    end
    E --> R
    subgraph R["③ 정리: 글쓰기만"]
        R1["모델 1번<br><small>3줄 보고</small>"]
    end
    R --> A(["응답 JSON"])
```

> [!tip] 핵심은 역할 나누기
> ①은 **생각만**, ②는 **작은 일 하나만**, ③은 **글쓰기만** 합니다. 각자 할 일이 작으니 덜 헤맵니다.

### 4-1. 계획 형식

`agent/Plan.java`

```java
package com.brunosong.springai.agent;

import java.util.List;

public record Plan(List<String> steps) {}
```

03장에서 배운 대로 record를 만들어 두면 `.entity(Plan.class)`가 모델의 답을 이 형식으로 받아 줍니다.

> [!important] 계획을 글이 아니라 데이터로
> 계획을 `List<String>`으로 받아야 코드에서 **`for`로 돌릴 수 있습니다.** 글로 받으면 다시 잘라야 합니다.

### 4-2. 컨트롤러에 추가

`AgentController`에 추가 (`import java.util.*;`)

```java
    @GetMapping("/plan")
    public Map<String, Object> plan(
            @RequestParam(defaultValue = "서울, 부산, 제주 날씨를 확인해서 비 오는 곳은 우산 메모, 맑은 곳은 산책 메모를 남기고 마지막에 메모 목록을 보여줘") String goal) {

        // ① 계획: 도구 없이, 단계 목록만 받는다 (03장 Structured Output)
        Plan plan = gemini.prompt()
                .system("""
                        목표를 이루기 위한 단계 목록을 만든다.
                        - 단계는 3~6개, 한 단계는 한 가지 일만
                        - 사용할 수 있는 도구: 현재 시간 조회, 도시 날씨 조회, 메모 남기기, 메모 목록 보기
                        """)
                .user(goal)
                .call()
                .entity(Plan.class);
        log.info("[plan] {}", plan.steps());

        // ② 실행: 단계마다 에이전트 한 번. 이전 결과를 같이 넘긴다
        List<String> results = new ArrayList<>();
        for (String step : plan.steps()) {
            String result = gemini.prompt()
                    .system(SYSTEM + "\n지금은 전체 목표 중 한 단계만 처리한다.")
                    .user("""
                          전체 목표: %s
                          지금까지 결과: %s
                          이번 단계: %s
                          """.formatted(goal, results, step))
                    .tools(new DateTimeTools(), new WeatherTools(), noteTools)
                    .advisors(new LoopLogAdvisor(ToolCallingManager.builder().maxTotalToolCalls(5).build()))
                    .call()
                    .content();
            log.info("[step] {} → {}", step, result);
            results.add(step + " → " + result);
        }

        // ③ 정리
        String report = gemini.prompt()
                .user("목표: " + goal + "\n단계별 결과:\n" + String.join("\n", results) + "\n\n사용자에게 3줄로 보고해줘.")
                .call()
                .content();

        return Map.of("plan", plan.steps(), "results", results, "report", report);
    }
```

#### 코드 읽기 (① 계획)

| 코드 | 왜 |
| --- | --- |
| 도구를 **안 넘깁니다** | 계획 단계는 **생각만.** 도구를 주면 계획하다 말고 실행해 버립니다 |
| "사용할 수 있는 도구: …" | 도구는 안 주지만 **무엇을 할 수 있는지는 알려 줍니다.** 모르면 할 수 없는 단계("캘린더 확인")를 넣습니다 |
| "단계는 3~6개, 한 가지 일만" | 단계가 너무 잘거나 크면 실행이 꼬입니다. **숫자로** 정해 주는 게 효과가 좋습니다 |
| `.entity(Plan.class)` | 03장. 답을 `Plan` 객체로 받습니다 |

#### 코드 읽기 (② 실행)

단계마다 **새 대화**를 시작합니다. 그러면 앞 단계의 일을 모르니, 필요한 것을 **요약해서** 넘깁니다. 4번째 단계에서 모델이 받는 user 메시지는 이렇게 생겼습니다.

```
전체 목표: 서울, 부산, 제주 날씨를 확인해서 비 오는 곳은 우산 메모, …
지금까지 결과: [서울 날씨 확인 → 맑음 21도, 부산 날씨 확인 → 흐림 18도, 제주 날씨 확인 → 비 16도]
이번 단계: 날씨별로 메모 남기기
```

```mermaid
flowchart LR
    S1["단계 1 실행"] -- "결과 추가" --> RES[("results 리스트")]
    S2["단계 2 실행"] -- "결과 추가" --> RES
    RES -- "지금까지 결과로 전달" --> S3["단계 3 실행"]
    RES -- "지금까지 결과로 전달" --> S4["단계 4 실행"]
```

| 코드 | 왜 |
| --- | --- |
| `for (String step : plan.steps())` | **순서는 코드가 정합니다.** 이 부분은 워크플로입니다 |
| 단계마다 새 `prompt()` | 대화가 짧으니 **목표를 잊지 않고, 비용도 덜 커집니다** |
| "지금까지 결과" | 없으면 4단계(메모 남기기)에서 **날씨를 모릅니다** |
| "한 단계만 처리한다" | 없으면 첫 단계에서 의욕적으로 **전체 목표를 다 해 버립니다** |
| `maxTotalToolCalls(5)` | 단계 하나에 도구 5번이면 충분. **단계별로 브레이크** |

#### 코드 읽기 (③ 정리)

단계 결과는 "서울 날씨 확인 → 서울은 맑음, 21도입니다"처럼 길고 반복적입니다. 사용자에게는 **요약**을 줍니다. 도구 없이 글쓰기만 시킵니다.

### 4-3. 두 방식 비교

```mermaid
flowchart TB
    subgraph RE["실습 1: ReAct (한 걸음씩)"]
        direction LR
        a1["모델: 다음은?"] --> a2["도구"] --> a3["모델: 다음은?"] --> a4["도구"] --> a5["모델: 끝"]
    end
    subgraph PE["실습 3: Plan-and-Execute"]
        direction LR
        b1["모델: 계획 전부"] --> b2["코드: 단계 1"] --> b3["코드: 단계 2"] --> b4["코드: …"] --> b5["모델: 정리"]
    end
```

| | ReAct | Plan-and-Execute |
| --- | --- | --- |
| 다음 할 일을 정하는 쪽 | 모델이 **매 바퀴** | 모델이 **처음에 한 번**, 그다음은 코드 |
| 장점 | 결과를 보고 유연하게 바꿈. 호출이 적음 | 긴 일에서 목표를 덜 잊음. **계획을 사람이 미리 볼 수 있음** |
| 단점 | 길어지면 헤맴 | 계획이 틀려도 끝까지 그대로 감. 호출이 많음 |
| 모델 호출 수 (이번 예) | 3~5번 | 계획 1 + 단계 5 × (1~3) + 정리 1 ≈ **8~17번** |
| 어울리는 일 | 짧고 상황마다 달라지는 일 | 길고 단계가 분명한 일 |

> [!tip] "계획을 미리 볼 수 있다"는 생각보다 큰 장점
> 계획을 먼저 보여 주고 **"이대로 할까요?"** 라고 물을 수 있습니다. 16장 Human-in-the-loop의 출발점이 여기입니다.

### 해 보기

> [!example] 실험 1: 계획 평가
> 응답의 `plan`을 먼저 보고 **계획이 그럴듯한지** 판단합니다. 필요 없는 단계("현재 시간 확인")가 들어갔나요?

> [!example] 실험 2: ReAct와 비교
> 같은 목표를 `/agent/assistant?goal=…`에 넣고 비교합니다.
> - 결과가 같은가요?
> - 모델 호출 수 (`[agent] ===== 루프 시작` 개수 + 계획/정리 2번)
> - 걸린 시간

> [!example] 실험 3: 단계 수 줄이기
> "단계는 3~6개"를 "단계는 최대 2개"로 → 한 단계가 너무 커지면 실행 에이전트는 어떻게 하나요?

> [!example] 실험 4: 맥락 빼기
> ②의 `"지금까지 결과"`를 빼고 돌린다 → 어느 단계에서 망가지나요?

> [!example] 실험 5 (도전): 재계획
> 단계 하나를 실행한 뒤 "남은 계획을 고칠 필요가 있나?"를 모델에 묻고, 필요하면 남은 단계를 새로 받습니다.
> 예: 서울이 맑음이면 "우산 메모" 단계는 필요 없습니다.

> [!todo] 직접 돌려 본 결과
> (실습 후 채우기)

---

## 5. 실습 4, 에이전트를 쓸까 워크플로를 쓸까

### 5-0. 에이전트가 항상 답은 아니다

에이전트를 배우면 모든 걸 에이전트로 만들고 싶어집니다. 하지만 1-1을 떠올려 봅니다. 자율성이 높을수록 **예측하기 어렵고, 비싸고, 느립니다.** 순서가 **이미 정해진 일**이라면 그 순서를 코드로 짜는 게(워크플로) 거의 항상 낫습니다.

> [!quote] Anthropic, *Building effective agents* (2024년 12월)
> - **워크플로**: LLM과 도구를 **미리 정한 코드 경로**로 엮은 것
> - **에이전트**: LLM이 **스스로 과정과 도구 사용을 정하는** 것
> - 조언: **가장 단순한 방법부터 시작하고, 필요할 때만 복잡하게.** 한 번의 LLM 호출로 되면 그걸로 충분합니다.

### 5-1. 판단 순서도

```mermaid
flowchart TD
    Q1{"LLM 한 번 호출로<br>충분한가?"} -- "예" --> A1(["단순 호출"])
    Q1 -- "아니오" --> Q2{"단계와 순서가<br>매번 같은가?"}
    Q2 -- "예" --> A2(["워크플로"])
    Q2 -- "아니오" --> Q3{"틀리면 위험한 행동이<br>있는가? (결제, 삭제)"}
    Q3 -- "예" --> A3(["에이전트 + 사람 확인<br>또는 위험한 부분만 워크플로"])
    Q3 -- "아니오" --> Q4{"빠르고 싸야 하나?<br>(대량, 실시간)"}
    Q4 -- "예" --> A2
    Q4 -- "아니오" --> A4(["에이전트"])

    classDef wf fill:#dbe8ff,stroke:#3b6fd8,color:#111
    classDef ag fill:#ddf5e3,stroke:#2a8a4a,color:#111
    class A2 wf
    class A4,A3 ag
```

| 질문 | "예" → 워크플로 쪽 | "아니오" → 에이전트 쪽 |
| --- | --- | --- |
| 단계가 **매번 같은가요?** | "요약 → 번역 → 검사" | "버그 원인 찾기" (어느 파일을 볼지 모름) |
| 단계 **수를 미리 아는가요?** | 항상 3단계 | 1번에 끝날 수도, 10번 걸릴 수도 |
| 틀리면 **위험한가요?** | 결제, 삭제 → 순서와 조건을 코드로 고정 | 조회, 초안 쓰기 → 맡겨도 됨 |
| **빠르고 싸야** 하나요? | 대량 처리, 실시간 응답 | 몇 분 기다려도 되는 일 |

### 5-2. 자주 쓰는 워크플로 다섯 가지 (12장에서 실습)

**① 체인 (Prompt Chaining)**: A의 출력이 B의 입력. 예: 초안 → 다듬기 → 맞춤법 검사

```mermaid
flowchart LR
    I(["입력"]) --> A["LLM: 초안"] --> B["LLM: 다듬기"] --> C["LLM: 맞춤법"] --> O(["출력"])
```

**② 라우팅 (Routing)**: 먼저 분류하고 맞는 처리로 보냄. 예: 문의 → 환불 / 배송 담당

```mermaid
flowchart LR
    I(["문의"]) --> R{"LLM: 분류"}
    R -- "환불" --> A["환불 처리"]
    R -- "배송" --> B["배송 처리"]
    R -- "기타" --> C["일반 답변"]
```

**③ 병렬 (Parallelization)**: 같은 입력을 여러 처리에 동시에. 예: 코드를 보안, 성능, 가독성으로 동시 리뷰

```mermaid
flowchart LR
    I(["코드"]) --> A["LLM: 보안"] & B["LLM: 성능"] & C["LLM: 가독성"]
    A & B & C --> M["모으기"] --> O(["리뷰"])
```

**④ 오케스트레이터-워커**: 큰 모델이 일을 나눠 맡기고 모음. 예: 리서치 주제를 소주제로 나눠 조사

```mermaid
flowchart LR
    I(["주제"]) --> O["LLM 오케스트레이터<br><small>몇 개로 나눌지 스스로 정함</small>"]
    O --> W1["워커 1"] & W2["워커 2"] & W3["워커 N"]
    W1 & W2 & W3 --> S["LLM: 종합"] --> R(["보고서"])
```

**⑤ 평가-개선 (Evaluator-Optimizer)**: 만들기 → 평가 → 고치기 반복. 예: 글을 채점해서 기준 넘을 때까지 고치기

```mermaid
flowchart LR
    I(["요청"]) --> G["LLM: 만들기"] --> E{"LLM: 평가<br>통과?"}
    E -- "아니오 + 피드백" --> G
    E -- "예" --> O(["결과"])
```

> [!tip] 실제로는 섞어서 만듭니다
> 실습 3의 Plan-and-Execute는 **계획은 에이전트, 실행 순서는 워크플로**로 섞은 것입니다. 13~16장의 에이전트도 모두 섞은 형태입니다.

### 해 보기 (내가 판단해 보기)

5-1의 순서도를 따라가 봅니다. 정답은 확인 문제 10번에 있습니다.

1. 매일 아침 어제 커밋 목록을 요약해서 위키에 올리기
2. "이 에러 로그 보고 원인 찾아줘"
3. 고객 문의를 받아 환불/배송/기타로 나누고 답변 초안 쓰기
4. 내 위키에서 질문과 관련된 문서를 찾아 답하기 (힌트: 08장)

---

## 6. 정리

```mermaid
flowchart TB
    A["에이전트 = 모델이 다음 행동을 고르고<br>끝날 때까지 반복"] --> B["모델은 도구를 요청만<br>앱이 실행해서 결과를 붙여 다시 보냄"]
    B --> C["2.0.2에서 반복은 ToolCallingAdvisor<br>ChatClient가 자동으로 붙임"]
    C --> D["브레이크 필수<br>ToolCallingManager 횟수 제한"]
    C --> E["긴 일은 계획부터<br>Plan-and-Execute"]
    C --> F["순서가 정해졌으면<br>워크플로가 낫다"]
```

| 하고 싶은 것 | 쓰는 것 |
| --- | --- |
| 도구를 여러 번 쓰는 에이전트 | 그냥 `.tools(...)` (루프는 자동) |
| 루프 들여다보기 | `ToolCallingAdvisor` 상속 → `doAfterCall` 등 오버라이드 |
| 무한 루프 막기 | `ToolCallingManager.builder().maxCallsPerTool(n).maxTotalToolCalls(n)` → 루프 Advisor에 꽂기 |
| 제한에 걸렸을 때 자연스럽게 | `RETURN_ERROR_RESPONSE` (Gemini는 2.0.2에서 `THROW`) |
| 긴 목표 | Plan-and-Execute (`.entity(Plan.class)` → 단계별 실행 → 정리) |
| 순서가 정해진 일 | 에이전트 말고 워크플로 (12장) |

---

## 7. 자주 하는 실수

**Spring AI 2.0.2 API**

> [!failure] `internalToolExecutionEnabled(false)`로 직접 루프 돌리기 (1.x 예제)
> 2.0.2 `ToolCallingChatOptions`에는 이 옵션이 없습니다. 루프는 `ToolCallingAdvisor`가 돌아갑니다. 고치고 싶으면 **상속**합니다.

> [!failure] `ToolCallingAdvisor`(또는 상속 클래스)를 두 개 붙임
> ToolAdvisor는 하나만 됩니다. (`validateSingleToolAdvisor`)

> [!failure] Gemini에 `RETURN_ERROR_RESPONSE`
> 2.0.2에서 `Failed to parse JSON` 500 에러. Gemini는 `THROW`.

> [!failure] `THROW`면 예외를 잡아야 한다고 생각함
> Advisor가 이미 잡아서 제한 메시지를 답으로 돌려줍니다. 컨트롤러 try/catch에 안 걸립니다.

> [!failure] MCP 서버를 안 띄우고 앱 시작
> 10장 MCP 클라이언트 때문에 **앱 시작 시 `mcp-server`(8081)에 접속합니다.** 서버를 먼저 띄웁니다.

**에이전트 설계**

> [!failure] 횟수 제한 없이 배포
> 실패하는 도구 하나로 토큰이 계속 나갑니다. 코드 제한을 꼭 둡니다.

> [!failure] 시스템 프롬프트에 "언제 끝내는지"가 없음
> 목표를 이뤘는데도 확인한다며 도구를 또 부릅니다. 끝나는 조건을 적습니다.

> [!failure] 도구 결과를 너무 짧게 (`"OK"`)
> 모델이 다음 판단에 쓸 정보가 없습니다. 상태를 담습니다. (`"메모 저장됨 (총 3개)"`)

> [!failure] 도구 설명이 애매함
> 엉뚱한 도구를 고릅니다. 모델이 도구에 대해 아는 건 설명뿐입니다.

> [!failure] 작은 로컬 모델로 긴 에이전트
> 목표를 잊거나, 지어내거나, 안 한 일을 했다고 합니다. 큰 모델을 쓰거나 단계를 잘게 나눕니다.

> [!failure] 모델의 "했습니다"를 믿음
> 실제로 도구가 불렸는지 **로그로 확인**합니다.

> [!failure] 삭제/결제 도구를 그냥 줌
> 잘못 판단하면 되돌릴 수 없습니다. 사람 확인(Human-in-the-loop)이나 코드 검사를 거칩니다.

---

## 8. 확인 문제

> 제목을 눌러 펼치면 정답이 나옵니다.

> [!question]- 1. 에이전트를 한 줄로 설명하면?
> LLM이 다음 행동(도구)을 스스로 고르고, 결과를 보고 다시 고르기를 목표를 이룰 때까지 반복하는 프로그램. **LLM + 도구 + 반복**

> [!question]- 2. 모델이 `getWeather`를 "호출"할 때 실제로 도구를 실행하는 것은 누구인가요? 모델은 무엇을 하나요?
> 우리 앱(Spring AI의 `ToolCallingManager`)이 실행합니다. 모델은 "이 도구를 이 인자로 불러 줘"라는 **도구 호출 요청**을 만들 뿐입니다.

> [!question]- 3. 3바퀴짜리 에이전트에서 3바퀴째 모델에게 가는 메시지에는 무엇이 들어 있나요?
> 시스템 메시지, 사용자 질문, 1바퀴 도구 요청과 결과, 2바퀴 도구 요청과 결과, 즉 **지금까지의 대화 전체.** 모델은 기억이 없으므로 바퀴마다 다 보냅니다. (1-4의 표에서 7개)

> [!question]- 4. 에이전트 루프가 끝나는 조건 세 가지는?
> ① 모델이 도구 없이 답함 ② 횟수 제한에 걸림 ③ `returnDirect = true`인 도구가 불림

> [!question]- 5. 2.0.2에서 루프를 돌리는 부품은? 06장에서 따로 안 붙였는데 도구가 불린 이유는?
> `ToolCallingAdvisor`. `DefaultChatClient`가 요청 때 `autoRegisterToolCallingAdvisor()`로 자동으로 붙이기 때문입니다.

> [!question]- 6. `ToolCallingAdvisor`보다 order가 큰 Advisor(예: `TimingAdvisor`)는 몇 번 실행되나요?
> 루프 **안쪽**에 있으므로 **바퀴 수만큼** 실행됩니다.

> [!question]- 7. 무한 루프를 막는 두 겹의 브레이크는?
> 부드러운 제한: 시스템 프롬프트에 끝내는/포기하는 조건 적기
> 딱딱한 제한: `ToolCallingManager`의 `maxCallsPerTool`, `maxTotalToolCalls`

> [!question]- 8. `THROW`와 `RETURN_ERROR_RESPONSE`의 차이는? Gemini에서는 어느 것을 쓰나요?
> `THROW`는 루프를 즉시 끝내고 제한 메시지를 그대로 답으로 줍니다. (컨트롤러까지 예외가 오지는 않습니다)
> `RETURN_ERROR_RESPONSE`는 제한 메시지를 도구 결과로 모델에게 주어 모델이 마무리 답을 쓰게 합니다.
> Gemini는 2.0.2에서 `RETURN_ERROR_RESPONSE`가 JSON 파싱 에러를 내므로 **`THROW`**.

> [!question]- 9. ReAct와 Plan-and-Execute의 차이와 각각 어울리는 일은?
> - **ReAct**: 매 바퀴 다음 행동을 정한다 → 짧고 상황에 따라 달라지는 일
> - **Plan-and-Execute**: 처음에 계획을 세우고 단계별로 실행한다 → 길고 단계가 분명한 일, 계획을 사람이 확인해야 하는 일

> [!question]- 10. 실습 4의 네 가지 일은 각각 에이전트인가 워크플로인가요?
> 1. **워크플로**: 매일 같은 순서
> 2. **에이전트**: 어디를 볼지 모름
> 3. **라우팅 워크플로**: 분류 후 정해진 처리
> 4. **워크플로**: 08장 RAG (검색 → 답, 순서 고정). 단, 한 번 찾아서 부족하면 다시 찾는 식이면 에이전트가 됩니다. (13장)

---

## 9. 체크리스트

- [ ] 실습 1: `LoopLogAdvisor`, `NoteTools`, `/agent/assistant`
  - [ ] 로그로 바퀴 수 세기, 병렬 도구 호출 확인
  - [ ] Gemini vs Ollama 비교
  - [ ] `SimpleLoggerAdvisor`로 대화가 쌓이는 것 보기
- [ ] 실습 2: `getCalendar` 실패 도구, `/agent/limited`
  - [ ] `THROW` vs `RETURN_ERROR_RESPONSE`
  - [ ] 부드러운 제한(프롬프트) 실험
- [ ] 실습 3: `Plan`, `/agent/plan`, ReAct와 비교
- [ ] 실습 4: 에이전트/워크플로 판단

---

## 10. 내가 부딪힌 것

> [!bug] 실습하며 겪은 문제
> - `maxTotalToolCalls(20ㅓ.)` 오타로 컴파일 에러 → `20`으로 수정 (한/영 전환 실수)
> - (실습하면서 더 채우기)

---

## 다음 단계 (쓸 만한 에이전트 만들기)

```mermaid
flowchart LR
    C11["11 Agent 기초<br><small>지금 여기</small>"] --> C12["12 워크플로 패턴"]
    C12 --> C13["13 위키 학습 도우미"]
    C12 --> C14["14 코드 리뷰"]
    C12 --> C15["15 리서치"]
    C13 & C14 & C15 --> C16["16 고객지원<br><small>종합</small>"]
    style C11 stroke-width:3px
```

| 장 | 에이전트 | 하는 일 | 쓰는 것 (앞 장) |
| --- | --- | --- | --- |
| 12 | 워크플로 패턴 | 체인, 라우팅, 병렬, 오케스트레이터-워커, 평가-개선을 직접 짜 보기 | 02, 03, 11 |
| 13 | **위키 학습 도우미** | 내 Obsidian 위키(이 문서들!)를 읽고 질문에 답하고, 확인 문제를 내고 채점 | 05 메모리, 07~08 RAG |
| 14 | **코드 리뷰 에이전트** | `git diff`와 파일을 스스로 열어 보며 리뷰 보고서 작성 | 03 구조화 출력, 06 도구 |
| 15 | **리서치 에이전트** | 주제를 소주제로 나눠 웹에서 조사하고 출처 달린 보고서 작성 | 10 MCP, 12 오케스트레이터-워커 |
| 16 | **고객지원 에이전트** (종합) | 주문 조회(10장 MCP 서버) + 환불 정책 RAG + 대화 기억 + 개인정보 가리기 + 위험한 일은 사람 확인 | 05, 08, 09, 10 전부 |

---

← 이전: [[Spring AI 10 MCP]] / 목차: [[Spring AI 학습 로드맵]] / → 다음: [[Spring AI 12 워크플로 패턴]]
