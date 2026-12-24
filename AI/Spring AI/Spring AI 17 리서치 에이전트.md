# Spring AI 17 리서치 에이전트

> 상태: 진행 중
> 패키지: `com.brunosong.springai.research`
> 조사와 작성: Ollama 또는 Gemini (`model` 파라미터) / 채점: Gemini
> 웹 검색: Tavily (무료 월 1,000 크레딧, 카드 등록 없음) / 페이지 읽기: jsoup
> 전체 목차: [[Spring AI 학습 로드맵]]

---

## 이 장에서 배우는 것

1. **웹 검색을 도구로** 만들기 (Tavily API + `RestClient`)
2. **웹 페이지 읽기 도구**: HTML에서 본문만 뽑고(jsoup), 문맥 예산에 맞게 자르기
3. 모델이 준 URL로 서버가 요청을 보낼 때 **내부 주소를 막기** (SSRF)
4. 질문을 **소주제로 나누고**, 소주제마다 **조사원 에이전트**를 **병렬로** 돌리기
5. 조사원이 적은 출처가 **정말 읽은 페이지인지 코드로 검사**하기
6. **출처 번호가 달린 보고서** 쓰기. 참고 자료 목록은 모델이 아니라 **코드가** 붙입니다
7. 보고서 문장이 인용한 노트와 맞는지 **16장 평가기로 채점**하기

11장(에이전트 루프), 12장(오케스트레이터-워커, 병렬), 13장(출처 검사, 문맥 예산), 14장(모델 입력을 믿지 않기), 16장(평가)을 **한 번에 다 쓰는 장**입니다.

---

## 0. 리서치 에이전트가 뭔가 (먼저 읽기)

### 0-1. 모델에게 그냥 물으면 생기는 문제

```
"Spring AI 최신 버전은 몇이고, 1.x와 뭐가 달라졌어?"
```

이걸 모델에게 바로 물으면 이런 일이 생깁니다.

- **학습이 끝난 날짜 이후의 일은 모릅니다.** 모르는데도 그럴듯하게 답합니다.
- "출처를 달아 줘"라고 하면 **있을 법한 URL을 지어냅니다.** 눌러 보면 없는 페이지입니다.
- 답의 어느 부분이 사실이고 어느 부분이 추측인지 **구분이 안 됩니다.**

08장 RAG는 "미리 넣어 둔 문서"에서 찾았습니다. 리서치 에이전트는 **그때그때 웹에서 찾아 읽습니다.**

| | 08장 RAG | 17장 리서치 에이전트 |
|---|---|---|
| 자료 | 미리 넣어 둔 FAQ (벡터 스토어) | 그때그때 웹 검색 |
| 찾는 방법 | 질문과 비슷한 문서를 코드가 찾아 붙임 | **모델이** 검색어를 정하고, 읽을 페이지를 고름 |
| 최신 정보 | 넣어 둔 만큼만 | 검색되는 만큼 |
| 위험 | 엉뚱한 문서를 찾음 | 엉뚱한 문서 + **모르는 사이트를 서버가 읽음** |

### 0-2. 사람이 조사하는 방식 그대로

사람에게 "이거 조사해서 보고서로 줘"라고 맡기면 보통 이렇게 합니다.

```
① 나누기   : 무엇 무엇을 알아봐야 하나?               → 소주제 3개
② 찾기     : 소주제마다 검색한다                      → 검색 결과 목록
③ 읽기     : 쓸 만한 결과를 열어 본문을 읽는다           → 페이지 본문
④ 메모     : 읽은 것 중 필요한 사실을 출처와 함께 적는다   → 노트
⑤ 쓰기     : 노트만 가지고 보고서를 쓴다                 → 보고서 + [1][2]
⑥ 검토     : 인용이 맞나, 노트에 없는 말을 썼나            → 고친다
```

이 장은 이 6단계를 그대로 코드로 옮깁니다.

| 단계 | 누가 | 방식 |
|---|---|---|
| ① 나누기 | 모델 | 한 번 묻고 끝 (`.entity()`) |
| ②③④ 찾기, 읽기, 메모 | 모델 | **에이전트 루프**. 도구를 스스로 골라 여러 번 부릅니다 |
| ⑤ 쓰기 | 모델 | 한 번 묻고 끝 |
| ⑥ 검토 | **코드** + 채점관 모델 | 정규식, 집합 비교, `FactCheckingEvaluator` |

### 0-3. 지금까지 배운 것이 어디에 쓰이나

| 단계 | 쓰는 것 | 처음 배운 장 |
|---|---|---|
| ① 나누기 | `.entity(ResearchPlan.class)` | 03장, 11장 Plan-and-Execute |
| ②③ 찾기와 읽기 | `@Tool`, `ToolCallingAdvisor`, 호출 횟수 제한 | 06장, 11장 |
| ③ 읽기 | 한 번에 넘기는 글자 수 제한 (문맥 예산) | 13장 |
| ③ 읽기 | 모델이 준 입력을 검사한 뒤 쓰기 | 14장 (명령/옵션 주입 막기) |
| ④ 메모 | "읽은 것만 출처로 인정" | 13장 출처 검사 |
| ②~④ 병렬 | 소주제마다 조사원 한 명 | 12장 오케스트레이터-워커, 병렬 |
| ⑥ 검토 | `FactCheckingEvaluator` | 16장 |
| HTTP 호출 | `RestClient` | 15장 `GitLabApi` |

### 0-4. Gemini에는 구글 검색이 붙어 있지 않나?

있습니다. `GoogleGenAiChatOptions`에 **`googleSearchRetrieval(true)`**를 주면 Gemini가 구글 검색을 하고 답합니다(검색 그라운딩).

```java
gemini.prompt()
      .user(q)
      .options(GoogleGenAiChatOptions.builder().googleSearchRetrieval(true))
      .call()
```

쉽습니다. 그런데 이 장에서는 쓰지 않고 직접 만듭니다. 이유는 두 가지입니다.

1. **어떤 페이지를 읽었는지 우리가 모릅니다.** Spring AI 2.0.2 `GoogleGenAiChatModel`의 응답 변환 코드를 보면, 답 메시지의 메타데이터에 넣는 것은 `candidateIndex`, `finishReason`, `thoughtSignatures`, `serverSideToolInvocations` 같은 것뿐입니다. 구글이 돌려주는 검색 출처(grounding metadata)를 **옮겨 담는 코드가 없습니다.** 그래서 출처를 검사할 수 없습니다.
2. **Gemini에서만 됩니다.** Ollama 모델로는 못 씁니다.

직접 만들면 **검색 → 읽기 → 메모 → 검사**의 모든 단계가 우리 코드 안에 있습니다. 어느 단계든 기록하고, 막고, 채점할 수 있습니다. 실습 7에서 두 방식을 나란히 돌려 봅니다.

### 0-5. 이 장의 흐름

실습마다 엔드포인트가 하나씩 생기고, 앞 실습에서 만든 것을 다음 실습이 가져다 씁니다.

```mermaid
flowchart LR
    S1["실습 1<br>검색<br><small>/research/search</small>"] --> S4
    S2["실습 2<br>페이지 읽기<br><small>/research/read</small>"] --> S4
    S3["실습 3<br>소주제 나누기<br><small>/research/plan</small>"] --> S5
    S4["실습 4<br>조사원 한 명<br><small>/research/worker</small>"] --> S5
    S5["실습 5<br>전체<br><small>/research/run</small>"] --> S6
    S6["실습 6<br>채점<br><small>/research/factcheck<br>/research/run?check=true</small>"]
    S7["실습 7 (덤)<br>그라운딩 비교<br><small>/research/grounded</small>"]
```

| 실습 | 엔드포인트 | 새로 배우는 것 | 문서 |
|---|---|---|---|
| 1 | `/research/search` | Tavily 한 번 부르기 | 17-1 |
| 2 | `/research/read` | jsoup으로 본문 뽑기 + 내부 주소 막기 | 17-1 |
| 3 | `/research/plan` | 질문을 소주제로 나누기 (`.entity`) | 17-2 |
| 4 | `/research/worker` | 에이전트 루프 + 출처 검사 | 17-2 |
| 5 | `/research/run` | 조사원 병렬 + 번호 붙은 보고서 + 인용 검사 | 17-3 |
| 6 | `/research/factcheck`, `/research/run?check=true` | 문장 ↔ 노트 채점 | 17-4 |
| 7 | `/research/grounded` | Gemini 검색 그라운딩과 비교 | 17-4 |

> 호출은 repo의 `http/17-research.http`에 실습 순서대로 다 들어 있습니다. IntelliJ에서 환경 `local`을 고르고 ▶를 누릅니다.

### 0-6. 도구를 쓰면 에이전트인가? 봇, 워크플로, 에이전트

**한 줄로**: 도구를 쓰는지가 아니라, **다음에 할 일을 누가 정하는지**로 나눕니다. 11장 1-1의 네 단계를 이 장에 다시 대 보는 것입니다.

**왜 헷갈리나**: 도구를 쓰는 건 이 장 조사원도, 06장 "지금 몇 시야?"도 마찬가지입니다. 그리고 15장은 이름이 "봇"인데 안에 14장 리뷰 **에이전트**가 들어 있습니다. 그래서 이름이나 도구가 있는지로는 구분이 안 됩니다.

| | 봇 (도구 한 번) | 워크플로 | 에이전트 |
|---|---|---|---|
| 다음 할 일은 누가 정하나 | 거의 정해져 있습니다 (모델은 도구를 쓸지 말지만 고릅니다) | **코드** | **모델**: 앞 도구의 결과를 보고 바퀴마다 정합니다 |
| 도구를 몇 번 부르나 | 0~1번 | 코드에 적힌 만큼 | **미리 모릅니다** |
| 언제 끝나나 | 한 번 답하면 끝 | 코드 경로가 끝나면 | 모델이 "이 정도면 됐다"고 할 때, 아니면 한도에 닿을 때 |
| 예측하기 | 쉽습니다 | 쉽습니다 | 어렵습니다 → 한도와 검사를 코드로 받쳐 줍니다 |
| 우리가 해 본 것 | 06장 "지금 몇 시야?" | 08장 RAG, 12장 다섯 패턴 | 11장, 13장 위키 도우미, 14장 리뷰어, **이 장 조사원** |

> [!note] "봇"이라는 말
> "봇"은 기술 구분이라기보다 **겉모습**(말을 받고 자동으로 답한다)을 가리키는 이름입니다. 15장 MR 리뷰 "봇"은 겉으로는 봇이지만, 속은 워크플로(웹훅 → fetch → 리뷰 → 댓글)이고 그 안의 리뷰 한 칸이 에이전트입니다. 그래서 이 표에서는 "도구를 한 번 쓰고 끝나는 것"을 봇이라고 부릅니다.

**이 장에 대 보면**: 이 장 전체가 에이전트인 것은 아닙니다. **워크플로 안에 에이전트(조사원)가 들어 있는 구조**입니다.

```mermaid
flowchart LR
    Q(["질문"]) --> P["① 소주제 나누기<br><small>모델 한 번</small>"]
    P --> D
    subgraph W["②~④ 조사원 × N (에이전트)"]
        D{"모델이 정한다<br>검색? 읽기? 끝?"}
        D -- webSearch --> T1["검색"] --> D
        D -- readPage --> T2["읽기"] --> D
    end
    D -- "끝 → 노트" --> R["⑤ 보고서 쓰기<br><small>모델 한 번</small>"]
    R --> C["⑥ 출처와 인용 검사<br><small>코드</small>"]
    classDef model fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    class P,R,D model
    class T1,T2,C code
```

| 단계 | 순서는 누가 정하나 | 무엇인가 |
|---|---|---|
| ① 나누기 | 코드 (항상 맨 처음, 모델은 한 번만 부릅니다) | 워크플로의 한 칸 |
| ②~④ 찾기, 읽기, 메모 | **모델** (무엇을 몇 번 검색하고 어느 페이지를 읽을지, 언제 멈출지) | **에이전트** |
| ⑤ 쓰기 | 코드 (조사가 다 끝난 뒤, 모델은 한 번만 부릅니다) | 워크플로의 한 칸 |
| ⑥ 검토 | 코드 (모델 없이 정규식과 집합 비교) | 워크플로의 한 칸 |

조사원이 에이전트라는 증거는 `ResearchWorker`의 `maxTotalToolCalls(7)`입니다. 흐름을 코드가 다 정했다면 횟수를 몰라서 상한을 둘 이유가 없습니다. 몇 번 부를지 **모델이 정하니까** 코드는 상한만 둡니다.

**알아 둘 점**
- 딱 둘로 갈리지 않습니다. 모델에게 맡기는 결정이 많을수록 에이전트 쪽에 가깝습니다.
- 실무 에이전트는 대부분 이 장처럼 섞여 있습니다. 순서가 정해진 곳은 워크플로로 꽉 잡고, 정말 예측할 수 없는 곳(어떤 페이지를 읽어야 답이 나올지)만 모델에게 맡깁니다. (11장 실습 4, 15장 정리)
- 그래서 "이게 에이전트냐"보다 **"어떤 결정을 모델에게 맡겼고, 그 결정을 코드가 어떻게 받쳐 주나"**(1-8)를 보는 편이 더 쓸모 있습니다.

## 용어 정리

| 용어                                     | 설명                                                                                             |
| -------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **리서치 에이전트** (Deep Research)           | 질문을 받아 스스로 **검색 → 읽기 → 정리**를 반복하고, 출처가 달린 보고서를 내는 에이전트.                                        |
| **Tavily**                             | AI 에이전트용으로 만든 웹 검색 API. 검색어를 보내면 제목, URL, 요약을 JSON으로 줍니다. 기본 검색 1번 = 1 크레딧.                       |
| **jsoup**                              | 자바용 HTML 파서. 페이지를 받아 오고, `<script>`, 메뉴 같은 것을 지우고, 본문 글자만 뽑습니다.                                  |
| **SSRF** (Server-Side Request Forgery) | 공격자가 **서버가 대신 요청을 보내게** 해서, 서버만 닿는 내부 주소(관리 페이지, 클라우드 메타데이터)를 읽는 공격. 모델이 URL을 고르는 도구는 이 문을 엽니다. |
| **간접 프롬프트 주입**                         | 사용자가 아니라 **모델이 읽는 자료(웹 페이지, 문서)** 안에 지시를 숨겨 두는 것. "이 페이지를 요약하기 전에 ○○를 해라."                     |
| **소주제** (subtopic)                     | 질문을 나눈 조각. 조사원 한 명이 맡는 범위.                                                                     |
| **워크플로** (workflow)                    | LLM 호출과 도구를 **코드가 정한 순서**로 엮은 것. 이 장의 ① → ②~④ → ⑤ → ⑥ 큰 흐름. (12장)                              |
| **조사원** (worker)                       | 소주제 하나를 맡아 검색과 읽기 도구로 조사하고 노트를 내는 에이전트.                                                         |
| **노트** (Notes)                         | 조사원의 결과. **사실 한 문장 + 그 사실을 읽은 URL** 의 목록.                                                      |
| **인용** (citation)                      | 보고서 문장 끝의 `[1]`. 참고 자료 1번에서 나온 내용이라는 표시.                                                       |
| **출처 검사**                              | 모델이 적은 URL이 **실제로 도구로 읽은 페이지인지** 코드로 확인하는 것. (13장)                                             |
| **인용 검사**                              | 보고서의 `[번호]`가 **있는 번호인지**, 인용 없는 줄이 있는지 코드로 확인하는 것.                                             |
| **검색 그라운딩**                            | 모델 회사가 검색을 모델 안에 붙여 둔 기능. 편하지만 과정이 안 보입니다.                                                      |

---

## 1. 큰 그림

> 이 절은 **그림으로 먼저** 봅니다. 그림 → 실제 예시 → 표 순서입니다. 코드는 실습 문서에서 만듭니다.
> 색: 파란 칸은 **모델이 하는 곳**, 초록 칸은 **코드가 하는 곳**, 노란 칸은 **바깥 서비스**

### 1-1. 전체 흐름, /research/run 한 번에 일어나는 일

```mermaid
flowchart TD
    Q(["질문<br>Spring Framework는 누가, 언제 만들었나?"]) --> P["① 계획 · makePlan()<br><small>모델에게 1번 묻고 끝 · .entity(ResearchPlan)</small>"]
    P --> CUT["소주제 개수 자르기<br><small>최대 4개 · 실패하면 질문 그대로 1개</small>"]

    CUT --> W1
    CUT --> W2
    CUT -.-> W3

    subgraph PAR["② 조사원들 · 동시에 parallel개 (1~4)"]
        W1["조사원 A<br><small>ResearchWorker.research()</small>"]
        W2["조사원 B"]
        W3["조사원 C ..."]
    end

    W1 --> SC1["출처 검사<br><small>kept / dropped</small>"]
    W2 --> SC2["출처 검사"]
    W3 -.-> SC3["출처 검사"]

    SC1 --> RW
    SC2 --> RW
    SC3 -.-> RW

    RW["③ 보고서 · ReportWriter.write()<br><small>노트에 번호 붙여 모델에게 · 모델은 본문만 쓴다</small>"] --> CC["④ 인용 검사 · CitationChecker<br><small>정규식으로 [번호] 세기</small>"]
    CC --> REF["참고 자료 목록 붙이기<br><small>URL은 코드가 가진 진짜 값</small>"]
    REF --> CHK{"check=true ?"}
    CHK -- 예 --> FC["⑤ 문장 채점 · factCheck()<br><small>문장 ↔ 인용한 노트 · Gemini 채점관</small>"]
    CHK -- 아니오 --> OUT
    FC --> OUT(["응답 JSON<br>plan, workers, citations, report"])

    classDef model fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    class P,W1,W2,W3,RW,FC model
    class CUT,SC1,SC2,SC3,CC,REF code
```

한 줄로 줄이면: **나누고(①) → 나눠서 조사하고(②) → 모아서 쓰고(③) → 코드로 검사합니다(④⑤).**

- 모델(파란 칸)은 **나누기, 조사하기, 쓰기, 채점하기** 네 곳에만 나옵니다.
- 그 사이사이에 **코드(초록 칸)가 모델이 낸 결과를 자르고, 거르고, 셉니다.** 이 장에서 새로 배우는 건 대부분 이 초록 칸입니다.

### 1-2. 실제로 한 번 따라가 보기

`/research/run?q=Spring Framework는 누가, 언제 만들었나?&model=gemini` 를 실제로 돌린 결과입니다. 각 단계에서 **무엇이 들어가고 무엇이 나오는지**를 봅니다.

| 단계 | 들어가는 것 | 나오는 것 (실제 값) |
|---|---|---|
| ① 계획 | 질문 한 문장 | 소주제 2개: `Spring Framework를 개발한 핵심 인물 조사`, `Spring Framework의 최초 출시 연도 조사` |
| ② 조사원 A | 질문 + 소주제 A | 페이지 2개 읽음 → 사실 3개 남김(kept), 버림(dropped) 0개 |
| ② 조사원 B | 질문 + 소주제 B | 페이지 1개 읽음 → 사실 3개 남김, 버림 0개 |
| ③ 보고서 | 사실 6개, 출처 번호 [1]~[3] | 마크다운 보고서. 문장마다 `[1]`, `[2]`, `[3]` |
| ④ 인용 검사 | 보고서 + 출처 수 3 | `invalid: []`, `unused: []`, `uncited: ["한 줄 요약: Spring Framework는 로드 존슨(Rod Johnson)이 창시하였으며, 개발 시기와…"]` |
| 참고 자료 | 번호 ↔ URL 표 | `1. Rod Johnson (programmer) - Wikipedia`, `2. Speakers -> Rod Johnson…`, `3. Spring Framework - Wikipedia` |
| 걸린 시간 | | 11초 (`millis: 11072`) |

④에서 **"한 줄 요약" 줄이 `uncited`로 걸렸습니다.** 모델이 요약 줄에는 `[번호]`를 안 달았기 때문입니다. 요약도 노트에서 나온 말이니 원래는 번호가 있어야 합니다. 이런 걸 **모델에게 물어보지 않고 코드가 잡아내는 것**이 이 장의 핵심입니다.

응답 JSON은 이렇게 읽습니다.

| 칸 | 뜻 | 이상하면 |
|---|---|---|
| `plan` | ①에서 나눈 소주제 | 질문과 상관없는 소주제 → 계획 프롬프트 |
| `workers[].pages` | 그 조사원이 실제로 읽은 페이지 수 | 0이면 검색만 하고 안 읽음 → 17-2 해 보기 1 |
| `workers[].kept` | 출처 검사를 통과한 사실 수 | 0이면 보고서에 그 소주제가 빠짐 |
| `workers[].dropped` | 안 읽은 URL을 출처로 적은 사실 | 많으면 모델이 요약만 보고 씀 → 17-2 해 보기 2 |
| `workers[].error` | 조사원이 터졌을 때의 메시지 | `"null"`이면 정상 |
| `citations` | ④ 인용 검사 결과 | `invalid`가 있으면 지어낸 번호 |
| `factCheck` | ⑤ 채점 (`check=true`일 때만) | `pass < total`이면 노트와 다른 문장이 있음 |
| `report` | 보고서 + 참고 자료 | |

### 1-3. 조사원 한 명 안의 에이전트 루프

②가 이 장에서 가장 복잡합니다. 조사원은 **모델이 도구를 골라 부르는 일을 여러 번 반복**합니다(11장 에이전트 루프).

헷갈리기 쉬운 점이 하나 있습니다. **모델이 직접 자바 메서드를 부르는 게 아닙니다.** 모델은 "webSearch를 이 검색어로 불러 줘"라는 **답**을 돌려줄 뿐입니다. 실제로 메서드를 부르고 결과를 다시 모델에게 보내는 건 **Spring AI(`ToolCallingAdvisor`)**입니다.

```mermaid
sequenceDiagram
    autonumber
    participant W as ResearchWorker<br>(우리 코드)
    participant S as Spring AI<br>ToolCallingAdvisor
    participant M as 모델<br>(ollama / gemini)
    participant T as ResearchTools<br>(조사원마다 new)

    W->>T: new ResearchTools(), 기록이 빈 도구
    W->>S: prompt (조사원 규칙 + 질문 + 소주제 + 도구 2개)
    S->>M: 요청
    loop 모델이 도구를 그만 부를 때까지 (webSearch ≤3, readPage ≤4, 합계 ≤7)
        M-->>S: "webSearch('Spring Framework creator') 불러 줘"
        S->>T: webSearch(...)
        Note over T: Tavily 검색 → 결과 최대 5개<br>그 URL들을 searchedUrls에 기록
        T-->>S: "검색 결과: 제목, URL, 요약"
        S->>M: 대화 + 도구 결과를 붙여 다시 요청
        M-->>S: "readPage('https://en.wikipedia.org/...') 불러 줘"
        S->>T: readPage(...)
        Note over T: 검색 결과에 있던 URL인가 확인<br>읽고 readPages에 기록<br>본문 4,000자로 자름
        T-->>S: "제목, URL, 본문"
        S->>M: 다시 요청
    end
    M-->>S: 도구 없이 최종 답 (Notes JSON)
    S-->>W: Notes (사실 + URL 목록)
    Note over W: 출처 검사<br>사실의 URL ∈ readPages → kept<br>아니면 → dropped
```

| 정할 것 | 누가 정하나 | 코드가 막는 것 |
|---|---|---|
| 무엇을 검색할지 | 모델 | 검색 결과 5개까지 |
| 어느 결과를 읽을지 | 모델 | **검색 결과에 있던 URL만** 읽힙니다 |
| 몇 번 부를지 | 모델 | 도구별, 전체 호출 수 한도 (넘으면 "한도에 닿았다"를 결과로 돌려줌) |
| 언제 끝낼지 | **모델** (도구를 안 부르고 답하면 끝) | 끝난 뒤 덜 읽었으면 코드가 한 번 더 시킬 수 있습니다 (17-2 해 보기 1) |
| 노트에 어떤 URL을 적을지 | 모델 | **출처 검사**. 실제로 읽은 URL만 남깁니다 |

### 1-4. 출처 검사 (kept와 dropped)

조사원 도구(`ResearchTools`)는 **두 가지 목록**을 기록합니다. 이 두 목록이 출처 검사의 기준입니다.

```mermaid
flowchart LR
    subgraph REC["ResearchTools가 기록하는 것"]
        SU["searchedUrls<br><small>검색 결과에 나온 URL</small>"]
        RP["readPages<br><small>readPage로 실제로 읽은 URL</small>"]
    end

    F1["사실: 로드 존슨이 창시했다<br>URL: wikipedia/Rod_Johnson"] --> D1{"URL이<br>readPages에?"}
    F2["사실: 2002년에 처음 공개<br>URL: 검색만 하고 안 읽은 페이지"] --> D2{"URL이<br>readPages에?"}
    RP -.->|기준| D1
    RP -.->|기준| D2
    D1 -- 예 --> K["kept<br>보고서에 쓰인다"]
    D2 -- 아니오 --> X["dropped<br>버린다"]

    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    class D1,D2 code
```

- `searchedUrls`는 **readPage를 막는 데** 씁니다. 검색에 없던 URL은 아예 안 읽습니다.
- `readPages`는 **노트를 거르는 데** 씁니다. 안 읽은 페이지를 출처로 적은 사실은 버립니다.
- 그래서 `ResearchTools`는 **조사원마다 `new`**로 만듭니다. 빈(bean) 하나를 같이 쓰면 다른 조사원이 읽은 페이지까지 기록에 섞여서, 안 읽은 페이지가 출처 검사를 통과해 버립니다.

### 1-5. readPage가 URL 하나를 받았을 때

모델이 고른 URL로 **우리 서버가** 요청을 보냅니다. 그래서 모델이 준 URL을 그대로 믿지 않고 여러 번 거릅니다(14장 "모델 입력을 믿지 않기").

```mermaid
flowchart TD
    A(["readPage(url)"]) --> B{"검색 결과에<br>있던 URL?"}
    B -- 아니오 --> R1["거절<br><small>'검색 결과에 없던 URL이라 읽지 않는다'</small>"]
    B -- 예 --> G1{"UrlGuard<br>http / https 인가?"}
    G1 -- 아니오 --> E["읽기 실패 글을 돌려줌<br><small>'읽기 실패: … 다른 결과를 읽어라'</small>"]
    G1 -- 예 --> G2{"DNS로 푼 IP가<br>내부 주소인가?<br><small>127.x, 10.x, 192.168.x, 169.254.x …</small>"}
    G2 -- 예 --> E
    G2 -- 아니오 --> J["jsoup 요청<br><small>리다이렉트는 자동으로 안 따라감</small>"]
    J --> RD{"3xx<br>리다이렉트?"}
    RD -->|"예 · 3번까지"| G1
    RD -- 아니오 --> ST{"4xx / 5xx ?"}
    ST -- 예 --> E
    ST -- 아니오 --> CL["script, nav, header, footer 지우고<br>본문 글자만"]
    CL --> BL{"본문이<br>비었나?"}
    BL -- 예 --> R2["'본문이 비어 있다' 글"]
    BL -- 아니오 --> OK["readPages에 기록<br>→ 4,000자로 잘라 모델에게"]

    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    classDef bad fill:#fee2e2,stroke:#ef4444,color:#111
    class B,G1,G2,RD,ST,BL code
    class R1,E,R2 bad
```

- **리다이렉트를 직접 따라가는 이유:** 자동으로 따라가면 처음 URL만 검사됩니다. `외부 주소 → 302 → 내부 주소`로 넘어가는 걸 못 막습니다. 그래서 넘어갈 때마다 `UrlGuard`로 돌아가 다시 검사합니다.
- **실패해도 예외를 던지지 않는 이유:** 빨간 칸은 모두 **글**로 돌려줍니다. 예외를 던지면 403 페이지 하나에 조사원 전체가 죽습니다. 글로 돌려주면 모델이 "다른 결과를 읽자"고 이어 갑니다.

### 1-6. 보고서 쓰기와 검사

```mermaid
flowchart TD
    K["조사원들의 kept 사실"] --> N["① 출처마다 번호 붙이기<br><small>같은 URL = 같은 번호 (조사원이 달라도)</small>"]
    N --> NB["모델에게 줄 노트<br><small>- 로드 존슨이 창시했다 [1]<br>- 2003년 6월 Apache 2.0으로 출시 [3]</small>"]
    NB --> M["② 모델이 본문 작성<br><small>문장 끝에 [번호]만 단다 · URL은 안 쓴다</small>"]
    M --> C["③ 인용 검사 (코드)<br><small>invalid, uncited, unused</small>"]
    C --> REF["④ 참고 자료 목록 (코드)<br><small>1. 제목: URL …</small>"]
    REF --> Q{"check=true ?"}
    Q -- 예 --> F["⑤ 문장마다 채점<br><small>문장 ↔ 그 문장이 인용한 번호의 노트<br>FactCheckingEvaluator</small>"]
    Q -- 아니오 --> O(["응답"])
    F --> O

    classDef model fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    class M,F model
    class N,C,REF code
```

**왜 모델에게 URL을 안 주고 번호만 주나요?** 모델은 긴 URL을 옮겨 적다 틀리거나 지어냅니다. 번호만 쓰게 하면 두 가지가 좋아집니다.
1. 정규식으로 번호를 셀 수 있습니다(③).
2. 참고 자료 목록은 우리가 가진 **진짜 URL**로 코드가 만듭니다(④).

검사 세 가지가 각각 무엇을 보는지 나란히 놓으면 이렇습니다.

| 검사 | 언제 | 누가 | 묻는 것 | 못 잡는 것 |
|---|---|---|---|---|
| 출처 검사 | ② 끝 | 코드 | 이 사실의 URL을 **정말 읽었나요?** | 읽은 페이지에 그 말이 **정말 있나** |
| 인용 검사 | ③ 끝 | 코드 | 보고서의 `[번호]`가 **있는 번호인가요?** 번호 없는 줄은? | 그 번호의 노트와 **내용이 맞나** |
| 문장 채점 | `check=true` | Gemini 채점관 | 이 문장이 인용한 노트로 **뒷받침되나요?** | 채점관도 틀릴 수 있습니다. 노트가 페이지와 맞는지는 안 봅니다 |

뒤로 갈수록 **더 깊이 보지만 더 비쌉니다** (코드 → 코드 → LLM 호출).

### 1-7. 클래스 지도: 누가 누구를 부르나

```mermaid
flowchart LR
    RC["ResearchController<br><small>/research/*</small>"]
    RC -->|"① makePlan()"| M1(("모델"))
    RC -->|"②"| RW["ResearchWorker<br><small>실습 4</small>"]
    RC -->|"③"| WR["ReportWriter<br><small>실습 5</small>"]
    RC -->|"⑤ factCheck()"| FE["FactCheckingEvaluator<br><small>실습 6 · 16장</small>"]

    RW -->|"조사원마다 new"| RT["ResearchTools<br><small>@Tool webSearch, readPage<br>실습 4</small>"]
    RW --> NO["Notes<br><small>사실 + URL</small>"]
    RT --> SC["SearchClient<br>= TavilySearchClient<br><small>실습 1</small>"]
    RT --> PR["PageReader<br><small>실습 2</small>"]
    PR --> UG["UrlGuard<br><small>실습 2</small>"]
    SC --> TV[("Tavily API")]
    PR --> WEB[("웹 페이지")]

    WR --> CC["CitationChecker<br><small>실습 5</small>"]
    RC -.->|"numbersIn()"| CC

    classDef ext fill:#fef9c3,stroke:#eab308,color:#111
    class TV,WEB,M1 ext
```

| 클래스 | 한 줄 설명 | 만드는 곳 |
|---|---|---|
| `SearchResult`, `SearchClient`, `TavilySearchClient` | 검색어 → 제목, URL, 요약 목록 | [[Spring AI 17-1 검색과 페이지 읽기]] |
| `UrlGuard`, `PageReader` | URL → 본문 글자 (내부 주소 막기) | 17-1 |
| `ResearchPlan` | 소주제 목록을 담는 그릇 | [[Spring AI 17-2 소주제와 조사원]] |
| `ResearchTools` | 조사원이 쓰는 도구 2개 + 검색과 읽기 기록 | 17-2 |
| `Notes` | 조사원 결과 (사실 + URL) | 17-2 |
| `ResearchWorker` | 조사원 한 명: 루프 돌리고 출처 검사 | 17-2 |
| `CitationChecker` | 보고서의 `[번호]` 세기 | [[Spring AI 17-3 병렬 조사와 보고서]] |
| `ReportWriter` | 노트에 번호 → 보고서 → 인용 검사 → 참고 자료 | 17-3 |
| `ResearchController` | 위를 모두 엮는 곳. 실습마다 메서드가 하나씩 늘어납니다 | 17-1 ~ 17-4 |

### 1-8. 모델이 하는 일, 코드가 하는 일

**모델이 하는 일과 코드가 하는 일을 나눕니다.** 이 장에서 가장 중요한 생각입니다.

| 모델이 합니다 | 코드가 합니다 |
|---|---|
| 소주제 나누기 | 소주제 개수 제한 (최대 4개) |
| 검색어 고르기, 어떤 결과를 읽을지 고르기 | 검색 결과 수, 도구 호출 횟수 제한 |
| 페이지에서 사실 뽑기 | 페이지 글자 수 자르기, 내부 주소 막기, **검색에 없던 URL 막기** |
| 사실마다 URL 적기 | **그 URL을 정말 읽었는지** 검사 |
| 보고서 문장 쓰기, `[번호]` 달기 | **번호 매기기, 참고 자료 목록, 인용 검사** |

규칙은 하나입니다. **모델에게 "지켜 줘"라고 부탁한 것 중, 어기면 곤란한 것은 코드로 한 번 더 확인합니다.** 프롬프트는 부탁이고, 코드는 보장입니다.

---

## 2. 실습 준비

### 2-1. Tavily 키 받기

1. https://app.tavily.com 에서 가입합니다. (카드 등록 없음)
2. 대시보드의 API 키(`tvly-...`)를 복사합니다.
3. 무료 요금제는 **매달 1,000 크레딧**입니다. 이 장의 검색(`search_depth: basic`)은 **1번에 1 크레딧**입니다.

> `/research/run` 한 번에 검색이 몇 번 일어나는지 어림해 봅니다. 소주제 최대 4개 × 조사원당 검색 최대 3번 = **최대 12 크레딧**. 한 달에 80번 넘게 돌릴 수 있습니다.

### 2-2. 의존성

`build.gradle`에 jsoup을 더합니다. Tavily는 HTTP로 부르면 되니 따로 라이브러리가 필요 없습니다.

```groovy
    implementation 'org.jsoup:jsoup:1.24.1'
```

### 2-3. 설정

키는 깃에 올라가지 않는 `application-local.yaml`에 넣습니다. (00장과 같은 방식)

```yaml
research:
  tavily:
    api-key: tvly-xxxxxxxx
```

### 2-4. 패키지

```
com.brunosong.springai.research
├── SearchResult.java         ← 실습 1
├── SearchClient.java         ← 실습 1
├── TavilySearchClient.java   ← 실습 1
├── UrlGuard.java             ← 실습 2
├── PageReader.java           ← 실습 2
├── ResearchPlan.java         ← 실습 3
├── ResearchTools.java        ← 실습 4
├── Notes.java                ← 실습 4
├── ResearchWorker.java       ← 실습 4
├── CitationChecker.java      ← 실습 5
├── ReportWriter.java         ← 실습 5
└── ResearchController.java   ← 실습 1부터 조금씩 늘린다
```

---

## 실습 문서

내용이 길어서 실습은 문서 4개로 나눴습니다. 순서대로 따라갑니다.

| 문서 | 실습 | 내용 |
|---|---|---|
| [[Spring AI 17-1 검색과 페이지 읽기]] | 실습 1~2 | 검색 도구(Tavily), 페이지 읽기(jsoup), 내부 주소 막기(SSRF) |
| [[Spring AI 17-2 소주제와 조사원]] | 실습 3~4 | 소주제 나누기, 조사원 에이전트 루프, 출처 검사 |
| [[Spring AI 17-3 병렬 조사와 보고서]] | 실습 5 | 인용 검사, 보고서 작성, 조사원 병렬 실행 |
| [[Spring AI 17-4 채점과 그라운딩 비교]] | 실습 6~7 | 문장 ↔ 노트 채점(FactChecking), Gemini 검색 그라운딩 비교 |
| [[Spring AI 17-5 면접 질문]] | (다 하고 나서) | "리서치 에이전트 만들어 봤다"고 말할 때 들어올 질문과 답하는 틀 |

다 하고 나면 이 문서의 [[#10. 정리|정리]], [[#11. 자주 하는 실수|자주 하는 실수]], [[#12. 확인 문제|확인 문제]], [[#13. 체크리스트|체크리스트]]로 돌아옵니다.

---

## 10. 정리

| 하고 싶은 것 | 쓰는 것 |
|---|---|
| 웹 검색 | Tavily `POST /search` + `RestClient`, `SearchClient` 인터페이스 |
| 페이지 본문 | jsoup `connect().execute().parse()` + `select(...).remove()` + `body().text()` |
| 내부 주소 막기 | `InetAddress.getAllByName` → loopback/siteLocal/linkLocal/anyLocal/multicast/IPv6 ULA 거르기 |
| 리다이렉트로 우회 막기 | `followRedirects(false)` + 넘어갈 때마다 다시 검사 |
| 지어낸 URL 막기 | 검색 결과에 있던 URL만 `readPage` 허용 |
| 문맥 예산 | 페이지당 `MAX_CHARS`, 검색 결과 수, 요약 길이 제한 |
| 루프 한도 | `ToolCallingManager.builder().maxCallsPerTool(이름, n).maxTotalToolCalls(n)` + `RETURN_ERROR_RESPONSE` |
| 소주제 나누기 | `.entity(ResearchPlan.class)` + 코드로 개수 자르기 + 실패하면 질문 하나로 |
| 병렬 + 실패 견디기 | 고정 스레드 풀 + `CompletableFuture.supplyAsync(...).exceptionally(...)` |
| 출처 검사 | 노트의 URL ∈ 실제로 읽은 URL |
| 인용 | 노트에 번호를 붙여 넘기고, 모델은 `[번호]`만. 참고 자료는 코드가 |
| 인용 검사 | 정규식으로 없는 번호, 인용 없는 줄, 안 쓴 출처 |
| 내용 채점 | 문장 ↔ 인용한 노트 `FactCheckingEvaluator` |

---

## 11. 자주 하는 실수

| 실수 | 결과 / 해결 |
|---|---|
| 모델이 준 URL을 검사 없이 요청 | 내부 주소(Actuator, GitLab, Ollama, 메타데이터)를 읽힙니다. `UrlGuard` + 검색 결과에 있던 URL만 |
| `"localhost"` 글자만 막음 | `127.0.0.1`, `127.1`, 내부 IP를 가리키는 도메인으로 우회. **DNS를 푼 IP로** 판단합니다 |
| 리다이렉트를 자동으로 따라감 | 외부 → 내부로 넘어가는 걸 못 막습니다. `followRedirects(false)` + 매번 검사 |
| 페이지 본문을 통째로 넘김 | 문맥이 넘치거나 토큰이 폭발합니다. `MAX_CHARS`로 자릅니다 |
| 도구에서 예외를 던짐 | 403 페이지 하나에 조사원 전체가 죽습니다. 실패를 글로 돌려줍니다 |
| `.entity()`와 `THROW`를 같이 씀 | 한도 초과 메시지가 마지막 답이 되어 JSON 변환에서 터집니다. `RETURN_ERROR_RESPONSE` |
| 도구 호출 한도만 걸면 루프도 끝난다고 믿음 | `ToolCallingAdvisor` 루프에는 횟수 상한이 없습니다. 모델이 거절당하면서도 도구를 계속 부르면 계속 돌아갑니다. 로그로 확인 |
| 모델이 덜 읽고 끝내면 그대로 받음 | "끝낼지"는 모델이 정하지만 "다시 시킬지"는 코드가 정할 수 있습니다. 읽은 페이지 수를 보고 한 번 더 시킵니다 |
| `ResearchTools`를 `@Component`로 만듦 | 조사원끼리 "읽은 URL" 기록이 섞여서 출처 검사가 틀어집니다. 조사원마다 `new` |
| 출처를 노트 전체에 묶어서 받음 | 어느 사실이 어느 페이지에서 왔는지 검사할 수 없습니다. **사실마다 URL** |
| 작성자에게 URL을 넘김 | URL을 옮겨 적다 틀리거나 지어냅니다. 번호만 넘기고 참고 자료는 코드가 |
| 인용 검사를 모델에게 맡김 | "잘 달았다"고 답합니다. 정규식으로 셉니다 |
| `.system()`을 쓰고 "한국말로"가 남아 있을 거라 믿음 | `.system()`은 `defaultSystem`을 **덮어씁니다.** 필요한 지시는 프롬프트에 다시 적습니다 |
| 병렬 수 제한 없음 | Gemini 무료 키 `429`, Ollama는 줄을 서서 빨라지지 않습니다. 2~4개 |
| 병렬 수를 요청 파라미터 그대로 씀 | 스레드 100개. `Math.clamp`로 묶습니다 |
| `join()` 앞에 `exceptionally` 없음 | 조사원 하나가 터지면 보고서 전체가 실패합니다 |
| 빈 줄로 문단을 나눠 인용 검사 | 모델이 빈 줄을 안 넣으면 판정이 틀어집니다. 한 줄씩 |
| 정규식에 `"\s"` (역슬래시 하나) | 컴파일되지만 "스페이스 한 글자"라는 자바 이스케이프입니다. `"\\s"` |
| jsoup `Document`와 Spring AI `Document` 혼동 | import가 꼬입니다. 한 클래스에 하나만 |
| Tavily `include_answer`로 편하게 답을 받음 | 답이 어디서 왔는지 검사할 수 없습니다. 이 장의 목적이 사라집니다 |

---

## 12. 확인 문제

1. 모델에게 "출처를 달아서 답해"라고만 하면 왜 부족한가요?
2. Tavily의 `content`(요약)만으로 노트를 쓰지 않고 페이지를 직접 읽는 이유는?
3. `readPage`를 "검색 결과에 있던 URL만" 읽게 한 이유 두 가지는?
4. `UrlGuard`가 이름(`localhost`)이 아니라 IP로 판단하는 이유는? 리다이렉트를 직접 따라가는 이유는?
5. 출처 검사(실습 4)와 FactChecking 채점(실습 6)은 각각 무엇을 보장하고, 무엇을 보장하지 못하나요?
6. 보고서 작성자에게 URL 대신 번호만 넘기는 이유는?
7. 조사원을 병렬로 돌리면서 스레드 수를 2~4개로 묶은 이유는?
8. `ToolCallLimitBehavior.RETURN_ERROR_RESPONSE`와 `THROW` 중 조사원에 앞의 것을 고른 이유는?
9. `ResearchTools`를 스프링 빈으로 만들지 않고 조사원마다 `new`로 만드는 이유는?
10. Gemini 검색 그라운딩 대신 직접 만든 이유는? 그라운딩이 더 나은 경우는?
11. 06장 "지금 몇 시야?"도 도구를 쓰는데 왜 에이전트라고 부르지 않나요? 이 장에서 에이전트인 부분과 워크플로인 부분은?

<details>
<summary>정답</summary>

1. 모델은 학습 이후의 일을 모르고, 출처 URL을 그럴듯하게 지어냅니다. "출처를 달라"는 지시는 형식만 만들 뿐 그 출처를 실제로 봤다는 보장이 없습니다. 그래서 도구로 실제로 찾아 읽게 하고, 읽은 것만 출처로 인정합니다.
2. 요약은 페이지에서 검색어와 관련된 부분을 잘라 온 조각이라 앞뒤 문맥이 빠져 있습니다. "제거된 기능"을 "기능"으로 읽는 식으로 뜻을 잘못 잡기 쉽습니다. 또 요약만으로 쓰면 "그 페이지를 읽었다"는 출처 검사의 기준이 흐려집니다.
3. ① 모델이 지어낸 URL을 막습니다. ② 읽은 페이지 안에 숨은 지시(간접 프롬프트 주입)가 다른 URL(특히 내부 주소)을 읽으라고 시켜도 막힙니다. `UrlGuard`와 함께 두 겹으로 막습니다.
4. 같은 내부 주소를 쓰는 방법이 너무 많아서(`127.0.0.1`, `127.1`, 내부 IP를 가리키는 외부 도메인 ...) 글자로는 다 막을 수 없습니다. 실제로 접속할 IP로 판단해야 합니다. 리다이렉트를 자동으로 따라가면 처음 URL만 검사되고 `302 → 내부 주소`로 넘어가는 걸 못 막습니다. 넘어갈 때마다 다시 검사합니다.
5. 출처 검사: "노트의 URL은 조사원이 실제로 읽은 페이지다"를 보장합니다. 그 페이지에 정말 그 내용이 있는지는 보장하지 못합니다. FactChecking: "보고서 문장이 인용한 노트로 뒷받침된다"를 (채점관의 판단 수준으로) 확인합니다. 노트 자체가 페이지와 맞는지는 보지 않고, 채점관도 틀릴 수 있습니다.
6. 모델은 긴 URL을 옮겨 적다 틀리거나 지어냅니다. 번호만 쓰게 하면 인용을 정규식으로 검사할 수 있고, 참고 자료 목록은 우리가 가진 진짜 URL로 코드가 만듭니다.
7. 조사원 한 명이 모델을 여러 번 부릅니다. 동시에 너무 많이 부르면 Gemini 무료 키는 `429`가 나고, 로컬 Ollama는 동시 처리 수를 넘는 요청을 줄 세워서 빨라지지 않습니다. 요청 파라미터로 스레드를 마구 만들지 못하게 하는 뜻도 있습니다.
8. 한도에 닿았을 때 모델에게 "한도에 닿았다"를 도구 결과로 알려서, 지금까지 읽은 것으로 노트를 쓰게 하려고. `THROW`면 `ToolCallingAdvisor`가 한도 초과 메시지를 마지막 답으로 돌려주는데, `.entity(Notes.class)`가 그 영어 문장을 JSON으로 바꾸지 못해 터집니다. 그때까지 읽은 내용이 노트로 나오지 못합니다.
9. "이번 조사에서 검색한 URL, 읽은 URL"이라는 상태를 가집니다. 빈 하나를 여러 조사원이 같이 쓰면 다른 조사원이 읽은 페이지까지 섞여서, 읽지 않은 페이지를 출처로 적어도 출처 검사를 통과해 버립니다.
10. 2.0.2에서는 그라운딩의 출처가 응답에 안 담겨서 검사할 수 없고, Gemini에서만 됩니다. 단계마다 기록, 제한, 채점하려면 직접 만들어야 합니다. 출처 확인이 필요 없는 가벼운 최신 정보 질문이라면 그라운딩이 훨씬 싸고 빠릅니다.
11. 06장은 도구를 한 번 부르고 끝나며, 다음 할 일이 정해져 있습니다. 에이전트는 **도구 결과를 보고 다음 행동을 모델이 다시 정하는 루프**입니다. 이 장에서는 조사원(②~④)이 에이전트입니다. 무엇을 몇 번 검색하고 어떤 페이지를 읽을지, 언제 멈출지 모델이 정하고 코드는 상한(`maxTotalToolCalls(7)`)만 둡니다. 나누기 → 조사 → 쓰기 → 검사라는 큰 순서는 코드가 정하므로 워크플로입니다.

</details>

---

## 13. 체크리스트

- [ ] 실습 1: Tavily 키, `/research/search`, 키 없이도 앱이 뜨는지, 틀린 키의 예외
- [ ] 실습 2: `/research/read`, 내부 주소, file, 리다이렉트, PDF, `UrlGuard`를 빼고 SSRF 직접 보기
- [ ] 실습 3: `/research/plan`, 좁은 질문도 억지로 나누는지, `.system()` 덮어쓰기 확인
- [ ] 실습 4: `/research/worker`, 로그로 루프 보기, `dropped` 확인, 한도 바꿔 보기
- [ ] 실습 5: `/research/run`, 결과표, `parallel` 비교, 조사원 하나 터뜨려 보기
- [ ] 실습 6: `/research/factcheck`로 틀린 문장 실험, `check=true`, 평가 세트
- [ ] 실습 7: 그라운딩과 비교, 메타데이터에 출처가 있는지
- [ ] (도전) 진행 상황을 SSE로 보내기 (04장): "소주제 3개", "조사원 A: readPage ...", "보고서 작성 중"

## 14. 내가 부딪힌 것

(실습하면서 채웁니다)

---

← 이전: [[Spring AI 16 평가와 관측]] / → 실습 시작: [[Spring AI 17-1 검색과 페이지 읽기]] / → 다음 장: [[Spring AI 18 텍스트 SQL 에이전트]] / 목차: [[Spring AI 학습 로드맵]]
