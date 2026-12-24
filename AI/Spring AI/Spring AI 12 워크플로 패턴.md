# Spring AI 12 워크플로 패턴

> [!info] 문서 정보
> - **상태**: 진행 중
> - **패키지**: `com.brunosong.springai.workflow`
> - **목차**: [[Spring AI 학습 로드맵]], 이전 장 [[Spring AI 11 Agent 기초]]

> [!abstract] 이 장을 한 문장으로
> **워크플로**는 LLM 호출 여러 개를 **코드가 정한 순서와 모양**으로 엮은 것입니다.
> 실무에서 자주 쓰는 모양은 다섯 가지로 정리됩니다: **체인, 라우팅, 병렬, 오케스트레이터-워커, 평가-개선**.

```mermaid
flowchart LR
    subgraph C["① 체인"]
        direction LR
        c1["LLM"] --> c2["LLM"] --> c3["LLM"]
    end
    subgraph R["② 라우팅"]
        direction LR
        r0{"분류"} --> r1["A"]
        r0 --> r2["B"]
    end
    subgraph P["③ 병렬"]
        direction LR
        p1["LLM"] & p2["LLM"] --> p3["모으기"]
    end
    subgraph O["④ 오케스트레이터-워커"]
        direction LR
        o0["나누기"] --> o1["워커 ?개"] --> o2["종합"]
    end
    subgraph E["⑤ 평가-개선"]
        direction LR
        e1["만들기"] --> e2{"평가"}
        e2 -. "고쳐" .-> e1
    end
```

---

## 들어가며

11장에서 에이전트를 만들었습니다. 모델이 다음 행동을 스스로 고르니 편해 보였지만, 실습하면서 이런 것도 봤습니다.

- 몇 바퀴 돌지 **미리 알 수 없다** → 시간과 비용을 예측하기 어렵습니다
- 같은 질문에도 **매번 조금씩 다르게** 움직입니다
- 작은 모델은 중간에 **목표를 잊거나 지어냅니다**

그런데 실제로 만드는 AI 기능 대부분은 **할 일의 순서가 이미 정해져 있습니다.** "커밋을 읽고 → 릴리스 노트를 쓰고 → 다듬기", "문의를 분류하고 → 담당자에게 보내기"처럼. 이런 일은 모델에게 순서까지 맡길 필요가 없습니다. **순서는 코드가 정하고, 모델은 각 칸을 채우기만** 합니다. 이것이 **워크플로**입니다.

> [!quote] Anthropic, *Building effective agents* (2024년 12월)
> 이 장의 다섯 패턴은 이 글에서 정리한 것입니다. 글의 핵심 조언은 이렇습니다.
> - **가장 단순한 방법부터** 시작합니다. LLM 한 번으로 되면 그걸로 충분합니다.
> - 순서를 미리 알 수 있는 일에는 **워크플로**가, 정말 예측할 수 없는 일에만 **에이전트**가 맞습니다.
>
> Spring 팀도 같은 다섯 패턴을 Spring AI로 옮긴 예제를 공개했습니다. (`spring-projects/spring-ai-examples` 저장소의 `agentic-patterns`)

> [!tip] 이 장에서 새로 배우는 Spring AI 기능은 거의 없습니다
> 지금까지 배운 `ChatClient`, `.entity()`(03장), 시스템 프롬프트(02장)를 **Java 코드로 어떻게 엮는지**가 이 장의 전부입니다.
> 그래서 이 장은 사실상 **"LLM을 부품으로 쓰는 설계"** 연습입니다.

---

## 이 장에서 배우는 것

| # | 패턴 | 실습에서 만드는 것 | 엔드포인트 |
| --- | --- | --- | --- |
| 1 | **체인** | 커밋 메시지 → 릴리스 노트 | `/workflow/chain` |
| 2 | **라우팅** | 고객 문의 분류 → 담당 상담원 (+ 대체 모델) | `/workflow/route` |
| 3 | **병렬** | 코드를 보안, 성능, 가독성으로 동시에 리뷰 | `/workflow/parallel` |
| 4 | **오케스트레이터-워커** | 주제 → 학습 노트 (절 개수는 모델이 정함) | `/workflow/orchestrate` |
| 5 | **평가-개선** | Java 메서드 작성 → 리뷰 → 고치기 반복 | `/workflow/evaluate` |

모든 실습은 **직접 돌려 본 결과** 를 같이 적었습니다. 결과에서 배울 것이 많았습니다.

---

## 용어 정리

**워크플로 일반**

| 용어                          | 뜻                                                                               |
| --------------------------- | ------------------------------------------------------------------------------- |
| **워크플로** (Workflow)         | LLM 호출 여러 개를 **코드가 정한 순서로** 엮은 흐름. 11장 에이전트의 반대말                                |
| **증강된 LLM** (Augmented LLM) | 검색, 도구, 기억이 붙은 LLM. 워크플로와 에이전트의 **기본 블록**. 우리가 08장(RAG), 06장(도구), 05장(메모리)에서 만든 것 |
| **단계** (Step)               | 워크플로 안의 LLM 호출 하나                                                               |
| **게이트** (Gate)              | 단계 사이에서 **코드로** 결과를 검사해, 다음 단계로 갈지 멈출지 정하는 지점                                   |

**패턴별 용어**

| 용어 | 뜻 |
| --- | --- |
| **라우터** (Router) | 입력을 **분류해서** 맞는 처리로 보내는 단계 |
| **대체 경로** (Fallback) | 원래 경로가 실패했을 때(장애, 할당량 초과) 대신 쓰는 경로 |
| **섹셔닝** (Sectioning) | 병렬의 한 종류. 일을 **서로 다른 관점**으로 나눠 동시에 처리 (보안 / 성능 / 가독성) |
| **투표** (Voting) | 병렬의 한 종류. **같은 일을 여러 번** 시켜 다수결로 정함 |
| **오케스트레이터** (Orchestrator) | 일을 보고 **몇 개로, 어떻게 나눌지 정하는** LLM. 지휘자 |
| **워커** (Worker) | 나뉜 일 하나를 맡아 처리하는 LLM 호출 |
| **신디사이저** (Synthesizer) | 워커 결과를 **하나로 합치는** 단계 |
| **생성자 / 평가자** (Generator / Evaluator) | 평가-개선 패턴에서 **만드는 쪽 / 채점하는 쪽** |

**Java와 운영 용어**

| 용어 | 뜻 |
| --- | --- |
| **가상 스레드** (Virtual Thread) | Java 21의 가벼운 스레드. 수천 개를 만들어도 부담이 적습니다. LLM처럼 **기다리는 시간이 긴 호출**을 동시에 여러 개 보낼 때 알맞습니다 |
| **`CompletableFuture`** | "나중에 결과가 올 작업"을 나타내는 Java 객체. `supplyAsync()`로 시작하고 `join()`으로 결과를 기다립니다 |
| **할당량** (Quota) / **429** | API를 쓸 수 있는 횟수 제한. 넘으면 HTTP 429 `Too Many Requests` |
| **`OLLAMA_NUM_PARALLEL`** | Ollama가 **한 모델로 동시에 처리하는 요청 수**를 정하는 환경 변수 |
| **`StructuredOutputValidationAdvisor`** | 2.0.2의 Advisor. 모델이 낸 JSON이 **형식에 맞는지 검사하고, 틀리면 다시 묻습니다** |

---

## 1. 시작하기 전에

### 1-1. 워크플로와 에이전트, 무엇이 다른가

11장의 에이전트와 이 장의 워크플로를 같은 그림으로 비교해 봅니다.

```mermaid
flowchart TB
    subgraph AG["11장 에이전트: 모델이 지휘"]
        direction LR
        a0(["목표"]) --> a1{{"모델: 다음은?"}}
        a1 -- "도구" --> a2["실행"] --> a1
        a1 -- "끝" --> a3(["답"])
    end
    subgraph WF["12장 워크플로: 코드가 지휘"]
        direction LR
        w0(["입력"]) --> w1["LLM 단계 1"] --> w2["LLM 단계 2"] --> w3["LLM 단계 3"] --> w4(["출력"])
    end
```

| | 에이전트 | 워크플로 |
| --- | --- | --- |
| 순서를 정하는 쪽 | **모델** | **코드** (`if`, `for`, 메서드 호출 순서) |
| LLM 호출 횟수 | 실행해 봐야 압니다 | **코드를 보면 압니다** |
| 디버깅 | 로그를 따라가며 추측 | 몇 번째 단계에서 틀렸는지 바로 보입니다 |
| 어울리는 일 | 무엇을 할지 미리 모르는 일 | 순서가 정해진 일 (실무의 대부분) |

> [!important] 워크플로에서 LLM은 "똑똑한 함수"입니다
> 각 단계는 **입력 → LLM → 출력**인 함수처럼 씁니다. 출력이 다음 단계의 입력이 됩니다.
> 그래서 단계마다 출력 모양을 정해 두면(03장 `.entity()`) **다음 단계에서 코드로 다루기** 쉬워집니다.

> [!question] "에이전트를 워크플로로 만들었다"고 말해도 될까요?
> 엄밀히는 **아닙니다.** 이 장에서 만드는 것은 에이전트가 아니라 **LLM 워크플로**입니다.
> Anthropic의 글은 둘을 묶어 **에이전틱 시스템(agentic system)** 이라 부르고, 그 안을 이렇게 나눕니다.
> - **워크플로**: LLM과 도구를 **미리 정한 코드 경로**로 엮은 것
> - **에이전트**: LLM이 **자기 진행과 도구 사용을 스스로 정하는** 것
>
> 구분하는 질문은 하나입니다. **"다음에 무엇을 할지 누가 정하는가?"** 코드가 정하면 워크플로, 모델이 정하면 에이전트입니다.
> 그래서 정확하게 말하면 "에이전틱 시스템을 **워크플로 방식으로** 만들었다"가 됩니다.

```mermaid
flowchart TB
    AS["에이전틱 시스템<br><small>LLM이 들어간 시스템 전체</small>"]
    AS --> WF["워크플로<br><small>코드가 다음 단계를 정함</small>"]
    AS --> AG["에이전트<br><small>모델이 다음 단계를 정함</small>"]
    WF --> P1["체인, 병렬<br><small>순서 완전 고정</small>"]
    WF --> P2["라우팅<br><small>모델이 분류, 갈 길은 코드가 정함</small>"]
    WF --> P3["평가-개선<br><small>반복은 있지만 멈춤은 코드가 정함</small>"]
    WF --> P4["오케스트레이터-워커<br><small>나눌 개수는 모델, 큰 틀은 코드</small>"]
    AG --> A1["11장 /assistant<br><small>도구 호출 루프</small>"]
    P4 -. "가장 가까움" .-> AG
```

> [!tip] 실무에서는 섞습니다. 어느 쪽이 바깥인지 말하자
> - **워크플로 안에 에이전트**: 라우팅으로 "기술 문의"가 오면 그 단계만 도구를 쓰는 에이전트에 맡깁니다. (7-2의 그림)
> - **에이전트 안에 워크플로**: 워크플로 전체를 `@Tool` 메서드 하나로 감싸서 에이전트가 필요할 때 부르게 합니다.
>
> 섞었다면 "에이전트를 포함한 워크플로"처럼 **바깥 구조가 무엇인지**를 말해야 정확합니다.

### 1-2. 다섯 패턴 비교

| 패턴           | 이럴 때                        | LLM 호출 수              | 일을 나누는 쪽        |
| ------------ | --------------------------- | --------------------- | --------------- |
| ① 체인         | 일을 **순서 있는 단계**로 나눌 수 있을 때  | 단계 수만큼 (고정)           | 코드              |
| ② 라우팅        | 입력 **종류에 따라** 처리가 달라야 할 때   | 분류 1 + 처리 1           | 코드 (분류는 LLM)    |
| ③ 병렬         | **서로 관계없는** 일을 동시에 할 수 있을 때 | 나눈 수 + 모으기 1          | 코드              |
| ④ 오케스트레이터-워커 | 일을 몇 개로 나눌지 **입력을 봐야 알 때**  | 1 + **N(모델이 정함)** + 1 | **LLM**         |
| ⑤ 평가-개선      | **채점 기준이 분명하고**, 고치면 나아질 때  | 2 × 반복 횟수             | 코드 (멈춤은 LLM 채점) |

### 1-3. 어떤 모델을 쓸까 (Gemini 무료는 하루 20번)

> [!warning] 직접 겪은 일 (2026-11-13)
> 이 장 실습을 Gemini로 시작했더니 첫 요청부터 이런 에러가 났습니다.
> ```
> 429 You exceeded your current quota …
> Quota exceeded for metric: generate_content_free_tier_requests, limit: 20
> description: Generate content requests per day limit exceeded on Free Tier.
> Please retry in 5h25m15s
> ```
> Gemini 무료 등급은 **하루 20번**이 한도였습니다. 11장 실습과 문서 검증으로 이미 다 쓴 상태였습니다.

워크플로는 질문 하나에 LLM을 **여러 번** 부릅니다. 체인 하나가 3번, 오케스트레이터는 6번, 평가-개선은 최대 6번입니다. 하루 20번으로는 실습 몇 번이면 끝납니다.

그래서 이 장은 **Ollama(`gemma4:e4b`)를 기본**으로 씁니다. 라우팅 실습에서만 Gemini를 "큰 모델" 역할로 쓰고, 실패하면 Ollama로 넘어가게 만듭니다. (이것도 실무에서 꼭 필요한 기술입니다)

### 1-4. 이번 장에서 만들 파일

```mermaid
flowchart LR
    C["WorkflowController<br><small>/workflow/*</small>"]
    C --> W1["ChainWorkflow"]
    C --> W2["RoutingWorkflow"]
    C --> W3["ParallelWorkflow"]
    C --> W4["OrchestratorWorkflow"]
    C --> W5["EvaluatorOptimizerWorkflow"]
```

| 파일 | 하는 일 |
| --- | --- |
| `workflow/WorkflowController.java` | 다섯 엔드포인트. 실습마다 하나씩 추가합니다 |
| `workflow/ChainWorkflow.java` 외 4개 | **패턴 하나 = 클래스 하나** (`@Service`) |

> [!note] 왜 패턴마다 클래스를 나누나요?
> 11장은 컨트롤러 하나에 다 넣었습니다. 이번에는 패턴마다 **record와 프롬프트가 여러 개** 생겨서, 한 파일에 두면 읽기 힘듭니다. Spring 공식 예제도 패턴마다 클래스를 나눕니다.

> [!warning] 시작 전에
> 앱이 시작될 때 `mcp-server`(8081)에 접속하므로 **`./gradlew :mcp-server:bootRun`을 먼저** 띄웁니다. Ollama도 켜져 있어야 합니다.

---

## 2. 실습 1: 체인 (Prompt Chaining)

### 2-0. 개념

**한 단계의 출력이 다음 단계의 입력**이 되는, 가장 기본적인 모양입니다. 공장의 조립 라인과 같습니다.

왜 한 번에 시키지 않고 나눌까요? "커밋 메시지를 읽고 분류해서 사용자용 릴리스 노트로 예쁘게 써 줘"를 한 번에 시켜도 됩니다. 하지만 나누면:

| 나누면 좋은 점                | 설명                                          |
| ----------------------- | ------------------------------------------- |
| **단계마다 쉬워집니다**           | 모델이 한 번에 한 가지 일만 하니 실수가 줍니다. 작은 모델일수록 효과가 큽니다 |
| **중간 결과를 코드로 검사할 수 있습니다** | 단계 사이에 **게이트**를 둡니다. 이게 핵심입니다                 |
| **어디서 틀렸는지 보입니다**        | 단계별로 로그를 찍으면 범인이 바로 나옵니다                     |

대신 **LLM 호출이 늘어** 느려지고 비용이 커집니다.

### 2-1. 이번 실습의 흐름

```mermaid
flowchart LR
    IN(["커밋 메시지<br>7줄"]) --> S1["① 분류<br><small>LLM, .entity(Changes)</small>"]
    S1 --> G{"② 게이트<br><small>코드</small><br>FEATURE나 FIX가<br>있나?"}
    G -- "없음" --> STOP(["멈춤<br>알릴 게 없음"])
    G -- "있음" --> S3["③ 작성<br><small>LLM, 초안</small>"]
    S3 --> S4["④ 다듬기<br><small>LLM, 말투 통일</small>"]
    S4 --> OUT(["릴리스 노트"])

    classDef code fill:#fff4d6,stroke:#c99a2e,color:#111
    class G code
```

노란 칸은 **LLM이 아니라 Java 코드**입니다. LLM 세 번 사이에 코드 검사가 한 번 끼어 있습니다.

### 2-2. 코드

`workflow/ChainWorkflow.java`

```java
package com.brunosong.springai.workflow;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;

@Slf4j
@Service
public class ChainWorkflow {

    public enum Type { FEATURE, FIX, REFACTOR, DOCS, CHORE }

    public record Change(Type type, String summary) {}

    public record Changes(List<Change> changes) {}

    private final ChatClient chatClient;

    public ChainWorkflow(@Qualifier("ollamaChatClient") ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public Map<String, Object> run(String commits) {

        // ① 분류: 커밋 메시지 → 구조화된 변경 목록
        Changes changes = chatClient.prompt()
                .system("""
                        커밋 메시지 목록을 읽고 변경 사항을 하나씩 분류한다.
                        - type: FEATURE(새 기능), FIX(버그 수정), REFACTOR(구조 개선), DOCS(문서), CHORE(빌드/설정)
                        - summary: 서비스 사용자가 이해할 수 있는 한국어 한 문장
                        """)
                .user(commits)
                .call()
                .entity(Changes.class);
        log.info("[chain ① 분류] {}", changes.changes());

        // ② 게이트: 코드로 검사한다. 사용자에게 알릴 변경만 남긴다
        List<Change> visible = changes.changes().stream()
                .filter(c -> c.type() == Type.FEATURE || c.type() == Type.FIX)
                .toList();
        log.info("[chain ② 게이트] {}개 중 {}개 통과", changes.changes().size(), visible.size());
        if (visible.isEmpty()) {
            return Map.of("stoppedAt", "② 게이트", "reason", "사용자에게 알릴 변경이 없음",
                    "changes", changes.changes());
        }

        // ③ 작성: 변경 목록 → 릴리스 노트 초안
        String draft = chatClient.prompt()
                .system("""
                        릴리스 노트를 마크다운으로 쓴다.
                        - '## 새 기능', '## 버그 수정' 두 절로 나눈다
                        - 항목은 불릿으로 쓴다
                        """)
                .user(visible.toString())
                .call()
                .content();
        log.info("[chain ③ 작성]\n{}", draft);

        // ④ 다듬기: 초안 → 최종본
        String polished = chatClient.prompt()
                .system("""
                        릴리스 노트를 다듬는다.
                        - 모든 항목을 '~했습니다' 체로 통일한다
                        - 각 항목은 한 줄
                        - 내용을 더하거나 빼지 않는다
                        - 다듬은 문서만 출력한다
                        """)
                .user(draft)
                .call()
                .content();
        log.info("[chain ④ 다듬기]\n{}", polished);

        return Map.of("changes", changes.changes(), "draft", draft, "final", polished);
    }
}
```

`workflow/WorkflowController.java` (실습마다 엔드포인트를 하나씩 추가합니다)

```java
package com.brunosong.springai.workflow;

import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
@RequestMapping("/workflow")
@RequiredArgsConstructor
public class WorkflowController {

    private static final String SAMPLE_COMMITS = """
            feat: 주문 상태 조회 API 추가
            fix: 로그인 후 30분이 지나도 세션이 만료되지 않던 문제 수정
            refactor: OrderService 메서드 분리
            docs: README 설치 방법 보완
            chore: Gradle 버전 업그레이드
            fix: 장바구니 수량이 음수로 저장되던 문제 수정
            feat: 주문 내역 엑셀 다운로드
            """;

    private final ChainWorkflow chain;

    @GetMapping("/chain")
    public Map<String, Object> chain(@RequestParam(required = false) String commits) {
        return chain.run(commits != null ? commits : SAMPLE_COMMITS);
    }
}
```

### 2-3. 코드 읽기

**① 분류: 왜 글이 아니라 `Changes` 객체로 받나요?**

다음 단계인 **게이트가 코드**이기 때문입니다. 글로 받으면 "FEATURE가 있나?"를 문자열 검색으로 해야 하고, 모델이 "기능 추가"라고 쓰는 순간 깨집니다. `enum Type`으로 받으면 `c.type() == Type.FEATURE`처럼 **틀릴 수 없는 비교**가 됩니다.

> [!tip] 체인의 연결 부위는 구조화하라
> 단계와 단계 사이 중 **코드가 읽어야 하는 곳**은 `.entity()`로 받습니다. 사람이 읽는 마지막 출력만 글(`.content()`)로 받습니다.

**② 게이트: 왜 LLM에게 "알릴 게 없으면 멈춰"라고 하지 않나요?**

| 방식                         | 결과                                                          |
| -------------------------- | ----------------------------------------------------------- |
| 프롬프트로 "DOCS나 CHORE만 있으면 멈춰" | 모델이 **따를 수도, 안 따를 수도** 있습니다. 멈춰도 "릴리스 노트: 변경 없음" 같은 글을 쓸 수 있습니다 |
| **코드로 `filter` + `if`**    | **반드시** 멈춥니다. 뒤의 LLM 호출 2번을 아예 안 합니다 → 빠르고 저렴합니다                 |

> [!important] 코드로 판단할 수 있는 것은 코드로
> 게이트는 체인에서 가장 중요한 부분입니다. **LLM이 만든 결과를 LLM이 아닌 코드로 검사**하는 지점입니다.

**③ 작성 / ④ 다듬기: 왜 두 번으로 나누나요?**

③은 **무엇을 쓸지**(구조, 절 나누기), ④는 **어떻게 쓸지**(말투, 길이)를 맡습니다. 한 번에 "구조도 맞추고 말투도 통일하고 한 줄로"를 시키면 작은 모델은 하나씩 빠뜨립니다.

### 2-4. 실행과 결과 읽기

```
GET http://localhost:8080/workflow/chain
```

> [!success] 직접 확인한 결과 (2026-11-13, Ollama `gemma4:e4b`, 46초)
> ```
> [chain ① 분류] [Change[type=FEATURE, summary=주문 상태를 조회할 수 있는 API가 추가되었습니다.],
>                 Change[type=FIX, …], Change[type=REFACTOR, …], Change[type=DOCS, …],
>                 Change[type=CHORE, …], Change[type=FIX, …], Change[type=FEATURE, …]]
> [chain ② 게이트] 7개 중 4개 통과
> [chain ③ 작성] …
> [chain ④ 다듬기] …
> ```
> 최종본(`final`):
> ```markdown
> # 🚀 릴리스 노트
> ## ✨ 새 기능 (Features)
> *   주문 상태 조회 API가 추가되어, 실시간 주문 현황 파악이 더욱 용이해졌습니다.
> *   전체 주문 내역을 엑셀 파일(.xlsx)로 다운로드하는 기능을 추가하여 데이터 분석 및 보관이 편리해졌습니다.
> ## 🐞 버그 수정 (Bug Fixes)
> *   세션 만료 정책을 수정하여, 30분 경과 시 세션이 만료되지 않던 문제를 해결하고 보안 및 시스템 안정성을 강화했습니다.
> *   장바구니 수량에 음수 값이 저장되던 문제를 수정하여 데이터 무결성을 확보했습니다.
> ```

> [!success] 게이트에서 멈추는 경우 (2초)
> `commits=docs: README 오타 수정\nchore: 의존성 버전 올림`
> ```json
> {"stoppedAt":"② 게이트", "reason":"사용자에게 알릴 변경이 없음",
>  "changes":[{"type":"DOCS",…},{"type":"CHORE",…}]}
> ```
> ```
> [chain ② 게이트] 2개 중 0개 통과
> ```
> LLM은 ① 분류 **한 번만** 불렸습니다. 46초 → 2초.

**이 결과에서 읽어야 할 것**

| #   | 관찰                                   | 의미                                          |
| --- | ------------------------------------ | ------------------------------------------- |
| 1   | 7개를 **정확히** 분류했습니다                     | 작은 모델도 "분류 하나"만 시키면 잘합니다. 체인의 장점             |
| 2   | 게이트가 7개 중 4개만 넘겼습니다                    | REFACTOR, DOCS, CHORE는 코드가 걸렀습니다. LLM은 관여하지 않았습니다 |
| 3   | 게이트에서 멈추면 **2초**                     | 뒤의 LLM 호출을 아예 안 하니 빠르고 저렴합니다                   |
| 4   | **"실시간"**, **"보안 및 시스템 안정성을 강화"** | 커밋에 **없는 말**입니다. ③ 작성 단계에서 모델이 그럴듯하게 덧붙였습니다    |

> [!warning] 4번이 중요합니다. 체인은 오류도 전달합니다
> ③에서 덧붙인 말이 ④로 그대로 넘어갔습니다. ④에 "내용을 더하거나 빼지 않는다"고 했지만, ④ 입장에서는 **초안에 있던 내용**이니 지킨 것입니다.
> 체인에서는 **앞 단계의 실수가 뒤로 흘러갑니다.** 그래서:
> - 중요한 체인은 ③과 ④ 사이에도 게이트를 둡니다 (해 보기의 실험 3)
> - 작성 단계 프롬프트에 "주어진 내용만 쓴다"를 명시합니다

### 해 보기

> [!example] 실험 1: 단계 합치기
> ①~④를 프롬프트 하나로 합쳐서 한 번에 시켜 봅니다. 분류가 틀리거나, DOCS가 릴리스 노트에 들어가거나, 말투가 섞이지 않나요?

> [!example] 실험 2: 덧붙임 막기
> ③ 작성 프롬프트에 `"- 주어진 summary에 없는 내용은 절대 쓰지 않는다"`를 추가 → "실시간", "보안 강화"가 사라지나요?

> [!example] 실험 3 (도전): 두 번째 게이트
> ③과 ④ 사이에 **LLM 검사 단계**를 넣습니다. `record Check(boolean ok, List<String> addedClaims)`로 "초안에 원래 목록에 없는 주장이 있나?"를 받아, `ok == false`면 ③을 다시 하게 합니다. (실습 5의 평가-개선과 닮았습니다)

> [!example] 실험 4: 내 저장소로
> `git log --oneline -10`의 결과를 `commits`로 넣어 봅니다. 이 저장소의 커밋은 `feat:` 같은 접두어가 없습니다. 분류가 잘 되나요?

> [!todo] 직접 돌려 본 결과
> (실습 후 채우기)

---

## 3. 실습 2: 라우팅 (Routing)

### 3-0. 개념

**먼저 입력을 분류하고, 종류에 맞는 처리로 보냅니다.** 회사 대표번호에 전화하면 "배송은 1번, 환불은 2번"으로 나뉘는 것과 같습니다.

왜 필요할까요? 프롬프트 하나에 "배송이면 이렇게, 환불이면 저렇게, 기술 문제면 또 이렇게…"를 다 넣으면:

- 프롬프트가 길어져 모델이 **헷갈립니다** (환불 문의에 배송 안내를 섞습니다)
- 하나를 고치면 **다른 종류의 답이 바뀝니다**

라우팅은 **종류마다 짧고 전문적인 프롬프트**를 따로 둡니다. 그리고 하나 더, **종류마다 다른 모델**을 쓸 수 있습니다. 쉬운 문의는 작고 싼 모델, 어려운 문의는 크고 비싼 모델로.

### 3-1. 이번 실습의 흐름

```mermaid
flowchart LR
    Q(["고객 문의"]) --> R{"① 분류<br><small>Ollama, .entity(Route)</small>"}
    R -- "DELIVERY" --> D["배송 상담원<br><small>Ollama</small>"]
    R -- "REFUND" --> F["환불 상담원<br><small>Ollama</small>"]
    R -- "OTHER" --> O["일반 상담원<br><small>Ollama</small>"]
    R -- "TECH" --> T["기술 지원<br><small>Gemini</small>"]
    T -. "실패하면" .-> TF["기술 지원<br><small>Ollama로 대체</small>"]
    D & F & O & T & TF --> A(["답변"])
```

### 3-2. 코드

`workflow/RoutingWorkflow.java`

```java
package com.brunosong.springai.workflow;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

import java.util.Map;

@Slf4j
@Service
public class RoutingWorkflow {

    public enum Category { DELIVERY, REFUND, TECH, OTHER }

    public record Route(Category category, String reason) {}

    // 경로마다 다른 전문가 프롬프트
    private static final Map<Category, String> PROMPTS = Map.of(
            Category.DELIVERY, """
                    너는 배송 담당 상담원이다.
                    - 주문번호를 알려 달라고 요청한다
                    - 일반 배송은 결제 후 2~3일 걸린다고 안내한다""",
            Category.REFUND, """
                    너는 환불 담당 상담원이다.
                    - 환불 정책: 상품 수령 후 7일 이내, 미개봉이면 전액 환불
                    - 정책에 맞지 않으면 정중하게 거절하고 이유를 설명한다""",
            Category.TECH, """
                    너는 기술 지원 엔지니어다.
                    - 원인 후보를 2~3개 든다
                    - 사용자가 확인할 순서를 번호로 안내한다""",
            Category.OTHER, """
                    너는 고객센터 상담원이다.
                    - 짧고 친절하게 답한다""");

    private final ChatClient gemini;
    private final ChatClient ollama;

    public RoutingWorkflow(@Qualifier("geminiChatClient") ChatClient gemini,
                           @Qualifier("ollamaChatClient") ChatClient ollama) {
        this.gemini = gemini;
        this.ollama = ollama;
    }

    public Map<String, Object> run(String question) {

        // ① 분류: 싼 모델로 충분하다
        Route route = ollama.prompt()
                .system("""
                        고객 문의를 한 가지로 분류한다.
                        - DELIVERY: 배송, 도착, 송장
                        - REFUND: 환불, 반품, 취소
                        - TECH: 앱 오류, 로그인, 결제 실패 같은 기술 문제
                        - OTHER: 그 밖의 것
                        """)
                .user(question)
                .call()
                .entity(Route.class);
        log.info("[route ①] {} ({})", route.category(), route.reason());

        String system = PROMPTS.get(route.category());

        // ② 경로 선택: 어려운 기술 문의만 큰 모델로 보낸다
        if (route.category() == Category.TECH) {
            try {
                String answer = answer(gemini, system, question);
                log.info("[route ③] gemini 로 처리 완료");
                return Map.of("route", route, "model", "gemini", "answer", answer);
            } catch (Exception e) {
                // 큰 모델이 실패하면(할당량 초과, 장애) 작은 모델로 대신 처리
                log.warn("[route ③] gemini 실패 → ollama 로 대체: {}", e.getMessage());
            }
        }

        // ③ 처리
        String answer = answer(ollama, system, question);
        log.info("[route ③] ollama 로 처리 완료");
        return Map.of("route", route, "model", "ollama", "answer", answer);
    }

    private String answer(ChatClient client, String system, String question) {
        return client.prompt()
                .system(system)
                .user(question)
                .call()
                .content();
    }
}
```

`WorkflowController`에 추가

```java
    private final RoutingWorkflow routing;

    @GetMapping("/route")
    public Map<String, Object> route(@RequestParam(defaultValue = "어제 주문한 신발 언제 와요?") String question) {
        return routing.run(question);
    }
```

### 3-3. 코드 읽기

**`record Route(Category category, String reason)`: 왜 `reason`까지 받나요?**

분류 결과만 있으면 **왜 그렇게 분류했는지** 알 수 없습니다. 잘못 분류됐을 때 `reason`을 보면 프롬프트의 어느 설명이 모호했는지 바로 보입니다. 로그 한 줄짜리 디버깅 도구입니다.

**분류 프롬프트의 예시 단어 (`배송, 도착, 송장`)**

경계가 애매한 문의가 꼭 있습니다. "결제했는데 주문이 취소됐어요"는 REFUND일까 TECH일까요? 분류 기준에 **예시 단어**를 넣어 주면 모델이 덜 헤맵니다. 그래도 애매하면 OTHER로 보내는 것이 안전합니다.

**`Map<Category, String> PROMPTS`**

경로마다 프롬프트를 **데이터로** 둡니다. 새 경로(예: `COUPON`)가 생기면 enum과 Map에 한 줄씩만 추가합니다. `if-else`가 늘어나지 않습니다.

**`try { gemini } catch { ollama }`: 대체 경로(fallback)**

```mermaid
sequenceDiagram
    participant W as RoutingWorkflow
    participant O as Ollama
    participant G as Gemini

    W->>O: ① 이 문의 분류해 줘
    O-->>W: TECH
    W->>G: ② 기술 지원 프롬프트로 답해 줘
    G--xW: 429 할당량 초과
    Note over W: catch → 경고 로그
    W->>O: ③ 같은 프롬프트로 대신 답해 줘
    O-->>W: 답변
```

외부 API는 **언젠가 반드시 실패합니다** (할당량, 장애, 네트워크). 그때 사용자에게 500 에러를 보여 주는 대신, 품질이 조금 낮더라도 답을 주는 것이 낫습니다.

> [!warning] `catch (Exception e)`를 넓게 잡은 이유와 주의
> 학습용이라 모든 예외를 잡았습니다. 실무에서는 **잡을 예외를 좁히고**(할당량, 타임아웃), 대체가 일어난 횟수를 **모니터링**해야 합니다. 대체가 매일 일어나는데 아무도 모르면, 비싼 모델 비용은 내면서 품질은 싼 모델 수준인 상태가 됩니다.

### 3-4. 실행과 결과 읽기

> [!success] 직접 확인한 결과 (2026-11-13)
> | 문의 | 분류 (`reason`) | 처리 모델 | 시간 |
> | --- | --- | --- | --- |
> | 어제 주문한 신발 언제 와요? | DELIVERY (배송 문의) | ollama | 16초 |
> | 받은 지 10일 된 옷인데 환불되나요? | REFUND (환불) | ollama | 20초 |
> | 앱에서 결제 버튼을 누르면 화면이 하얗게 멈춰요 | TECH (앱 결제 버튼 작동 오류) | gemini 실패 → **ollama** | 67초 |
> | 매장 영업시간이 어떻게 되나요? | OTHER (매장 영업시간 문의) | ollama | 8초 |

**경로마다 다른 프롬프트가 제대로 작동했습니다**

- **배송**: "주문번호를 알려주시겠어요?" + "결제 완료일로부터 2~3일" → 배송 프롬프트의 두 지시를 모두 따랐습니다
- **환불**: "수령하신 날로부터 7일이 경과하여 환불 규정에 맞지 않아 처리가 어렵습니다" → 10일 > 7일을 **정책대로 거절**했습니다
- **기술**: "💡 유력한 원인 후보: 1. 네트워크 불안정 2. 앱 캐시 충돌 3. 버전 비호환" → 원인 2~3개 + 번호 안내
- **기타**: "어떤 매장인지 알려주시겠어요?" → 짧게

> [!note] TECH가 67초나 걸린 이유
> 로그를 보면 이렇습니다.
> ```
> [route ①] TECH (앱에서 결제 버튼을 누르면 화면이 하얗게 멈춤)
> [route ③] gemini 실패 → ollama 로 대체: Failed to generate content
> [route ③] ollama 로 처리 완료
> ```
> Gemini가 429로 실패할 때까지 기다린 시간 + Ollama가 긴 답을 쓴 시간입니다. 대체 경로가 없었다면 이 문의는 **500 에러**로 끝났습니다. (실제로 대체 코드를 넣기 전에 그랬습니다)

### 해 보기

> [!example] 실험 1: 애매한 문의
> `결제는 됐는데 주문 내역에 안 보여요` / `환불 신청 버튼이 안 눌려요` → 어디로 가나요? `reason`은?

> [!example] 실험 2: 경로 하나 추가
> `COUPON`(쿠폰, 할인 코드) 경로를 추가합니다. 고칠 곳은 enum, `PROMPTS`, 분류 프롬프트 세 군데뿐인지 확인합니다.

> [!example] 실험 3: 라우팅 없이 비교
> 네 경로의 프롬프트를 하나로 합친 "만능 상담원"으로 같은 질문 4개를 돌립니다. 환불 질문에 배송 안내가 섞이지 않나요?

> [!example] 실험 4: Gemini가 될 때
> Gemini 할당량이 돌아오면(다음 날) TECH 문의를 다시 보냅니다. `model`이 `gemini`로 나오고, 답의 품질이 Ollama와 어떻게 다른지 비교합니다.

> [!todo] 직접 돌려 본 결과
> (실습 후 채우기)

---

## 4. 실습 3: 병렬 (Parallelization)

### 4-0. 개념

**서로 관계없는 일 여러 개를 동시에 시키고, 결과를 모읍니다.** 두 종류가 있습니다.

```mermaid
flowchart TB
    subgraph S["섹셔닝: 다른 일을 동시에"]
        direction LR
        s0(["코드"]) --> s1["보안 리뷰"] & s2["성능 리뷰"] & s3["가독성 리뷰"]
        s1 & s2 & s3 --> s4["모으기"]
    end
    subgraph V["투표: 같은 일을 여러 번"]
        direction LR
        v0(["코드"]) --> v1["취약점 있나?"] & v2["취약점 있나?"] & v3["취약점 있나?"]
        v1 & v2 & v3 --> v4{"다수결"}
    end
```

| | 섹셔닝 | 투표 |
| --- | --- | --- |
| 목적 | **빠르게** + 관점마다 **집중** | **믿을 만하게** (한 번의 실수를 걸러냄) |
| 각 호출의 프롬프트 | 다릅니다 | 같습니다 |
| 모으는 방법 | 합치기 / 요약 | 다수결, 하나라도 "위험"이면 위험 |
| 예 | 코드 리뷰, 문서를 장별로 번역 | 스팸 판정, 위험한 내용 검사 |

이번 실습은 **섹셔닝**입니다. 리뷰어 한 명에게 "보안도, 성능도, 가독성도 봐 줘"라고 하면 하나에 치우치거나 빠뜨립니다. 관점마다 **한 가지만 보는** 리뷰어를 따로 두면 각자 깊게 봅니다.

### 4-1. Java로 "동시에" 보내기: 가상 스레드

LLM 호출은 대부분의 시간을 **응답을 기다리는 데** 씁니다. CPU는 놀고 있습니다. 이런 일에는 Java 21의 **가상 스레드**가 알맞습니다.

```java
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    CompletableFuture<String> a = CompletableFuture.supplyAsync(() -> 호출A(), executor);   // 바로 출발
    CompletableFuture<String> b = CompletableFuture.supplyAsync(() -> 호출B(), executor);   // 바로 출발
    String ra = a.join();   // A가 끝날 때까지 기다림
    String rb = b.join();   // B가 끝날 때까지 기다림
}   // try가 끝나면 executor가 닫힌다
```

| 코드 | 뜻 |
| --- | --- |
| `newVirtualThreadPerTaskExecutor()` | 작업 하나마다 **가상 스레드 하나**를 만드는 실행기 |
| `supplyAsync(() -> …, executor)` | 작업을 **다른 스레드에서 시작**하고 바로 다음 줄로 넘어갑니다 |
| `join()` | 그 작업의 **결과가 나올 때까지 기다립니다** |
| `try (…)` | 끝나면 실행기를 닫습니다 (모든 작업이 끝날 때까지 기다린 뒤) |

### 4-2. 코드

`workflow/ParallelWorkflow.java`

```java
package com.brunosong.springai.workflow;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

@Slf4j
@Service
public class ParallelWorkflow {

    record Reviewer(String name, String prompt) {}

    private static final List<Reviewer> REVIEWERS = List.of(
            new Reviewer("보안", """
                    너는 보안 리뷰어다. 보안 문제만 본다.
                    (SQL 인젝션, 하드코딩된 비밀번호, 입력 검증)
                    문제를 최대 3개, 한 줄씩 쓴다."""),
            new Reviewer("성능", """
                    너는 성능 리뷰어다. 성능 문제만 본다.
                    (반복문 안의 쿼리, 자원 미해제, 불필요한 작업)
                    문제를 최대 3개, 한 줄씩 쓴다."""),
            new Reviewer("가독성", """
                    너는 가독성 리뷰어다. 읽기 쉬운지만 본다.
                    (이름, 메서드 길이, 중복)
                    문제를 최대 3개, 한 줄씩 쓴다."""));

    private final ChatClient chatClient;

    public ParallelWorkflow(@Qualifier("ollamaChatClient") ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public Map<String, Object> run(String code, boolean parallel) {
        long start = System.currentTimeMillis();
        Map<String, String> reviews = new LinkedHashMap<>();

        if (parallel) {
            // ① 나누기: 리뷰어마다 가상 스레드 하나씩 동시에 출발
            try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
                Map<String, CompletableFuture<String>> futures = new LinkedHashMap<>();
                for (Reviewer r : REVIEWERS) {
                    futures.put(r.name(), CompletableFuture.supplyAsync(() -> review(r, code), executor));
                }
                // ② 기다리기: 모두 끝날 때까지
                futures.forEach((name, f) -> reviews.put(name, f.join()));
            }
        } else {
            // 비교용: 하나씩 차례로
            for (Reviewer r : REVIEWERS) {
                reviews.put(r.name(), review(r, code));
            }
        }
        long reviewMs = System.currentTimeMillis() - start;
        log.info("[parallel] 리뷰 {}개, {} 방식, {}ms", reviews.size(), parallel ? "병렬" : "순차", reviewMs);

        // ③ 모으기
        String summary = chatClient.prompt()
                .system("""
                        여러 리뷰어의 결과를 하나로 정리한다.
                        - 심각한 것부터 순서대로 최대 5개
                        - 각 줄 앞에 [보안] [성능] [가독성] 표시
                        """)
                .user(reviews.toString())
                .call()
                .content();

        return Map.of("mode", parallel ? "병렬" : "순차", "reviewMs", reviewMs,
                "reviews", reviews, "summary", summary);
    }

    private String review(Reviewer r, String code) {
        log.info("[parallel] {} 리뷰 시작 ({})", r.name(), Thread.currentThread());
        String result = chatClient.prompt()
                .system(r.prompt())
                .user(code)
                .call()
                .content();
        log.info("[parallel] {} 리뷰 끝", r.name());
        return result;
    }
}
```

`WorkflowController`에 추가합니다. 리뷰할 샘플 코드에는 **일부러 문제를 심어** 두었습니다.

```java
    private static final String SAMPLE_CODE = """
            public List<String> find(String n) throws Exception {
                Connection c = DriverManager.getConnection(URL, "admin", "admin1234");
                Statement s = c.createStatement();
                ResultSet r = s.executeQuery("SELECT * FROM users WHERE name = '" + n + "'");
                List<String> l = new ArrayList<>();
                while (r.next()) {
                    String id = r.getString("id");
                    ResultSet o = c.createStatement()
                            .executeQuery("SELECT count(*) FROM orders WHERE user_id = " + id);
                    o.next();
                    l.add(r.getString("name") + ":" + o.getInt(1));
                }
                return l;
            }
            """;

    private final ParallelWorkflow parallel;

    @GetMapping("/parallel")
    public Map<String, Object> parallel(@RequestParam(required = false) String code,
                                        @RequestParam(defaultValue = "true") boolean parallel) {
        return this.parallel.run(code != null ? code : SAMPLE_CODE, parallel);
    }
```

| 심어 둔 문제                                             | 담당 리뷰어 |
| --------------------------------------------------- | ------ |
| `"admin1234"` 비밀번호 하드코딩, `'" + n + "'` SQL 인젝션      | 보안     |
| `while` 안에서 쿼리 (N+1), `Connection`, `ResultSet` 안 닫음 | 성능     |
| `c`, `s`, `r`, `o`, `l`, `n` 같은 이름                  | 가독성    |

### 4-3. 코드 읽기

| 부분 | 왜 |
| --- | --- |
| `record Reviewer(name, prompt)` + `List.of(…)` | 리뷰어를 **데이터로** 둡니다. 관점을 추가할 때는 한 줄만 넣습니다 |
| `LinkedHashMap` | 결과를 **넣은 순서대로** 유지합니다. `HashMap`이면 보안, 성능, 가독성 순서가 뒤섞입니다 |
| `parallel` 파라미터 | 같은 코드로 **병렬과 순차를 비교**하려고 넣었습니다 |
| `Thread.currentThread()` 로그 | 정말 다른 스레드에서 도는지 **눈으로 확인**하려고 |
| ③ 모으기 프롬프트의 `[보안]` 표시 | 모은 뒤에도 **어느 관점에서 나온 지적인지** 보이게 합니다 |

> [!question]- `ChatClient` 하나를 여러 스레드가 같이 써도 되나요?
> 됩니다. `ChatClient`는 **설정만 들고 있는 불변 객체**이고, `prompt()`를 부를 때마다 새 요청 객체가 만들어집니다. 그래서 여러 스레드가 동시에 `prompt()`를 불러도 서로 섞이지 않습니다. (단, 09장에서 말한 것처럼 Advisor에 요청별 상태를 필드로 두면 안 됩니다)

### 4-4. 실행과 결과 읽기: 병렬인데 빨라지지 않았다

```
GET http://localhost:8080/workflow/parallel
GET http://localhost:8080/workflow/parallel?parallel=false
```

> [!success] 직접 확인한 결과 (2026-11-13, Ollama `gemma4:e4b`)
> | 방식 | 리뷰 3개에 걸린 시간 | 모으기 포함 전체 |
> | --- | --- | --- |
> | 병렬 | **71.9초** | 107초 |
> | 순차 | **68.7초** | 98초 |
>
> 병렬 로그:
> ```
> 11:39:12.557 [parallel] 성능 리뷰 시작 (VirtualThread[#127]…)   ┐
> 11:39:12.557 [parallel] 가독성 리뷰 시작 (VirtualThread[#128]…)  ├ 셋 다 같은 순간에 출발
> 11:39:12.557 [parallel] 보안 리뷰 시작 (VirtualThread[#125]…)   ┘
> 11:39:39.887 [parallel] 가독성 리뷰 끝      ← +27초
> 11:40:02.474 [parallel] 성능 리뷰 끝        ← +50초
> 11:40:24.485 [parallel] 보안 리뷰 끝        ← +72초
> ```

**코드는 분명히 병렬로 보냈습니다.** 세 리뷰가 서로 다른 가상 스레드에서 **같은 밀리초에** 출발했습니다. 그런데 끝난 시각이 **약 22초 간격**으로 하나씩입니다. 그림으로 그리면 이렇습니다.

```mermaid
gantt
    title 병렬로 보냈지만 Ollama는 하나씩 처리했다
    dateFormat X
    axisFormat %M:%S
    section 가독성
    처리          :done, 0, 27s
    section 성능
    줄 서서 대기   :crit, 0, 27s
    처리          :done, 27, 23s
    section 보안
    줄 서서 대기   :crit, 0, 50s
    처리          :done, 50, 22s
```

> [!important] 병렬 패턴은 "받는 쪽"도 동시에 처리해야 빨라집니다
> 우리 앱은 요청 3개를 동시에 보냈지만, **Ollama가 한 번에 하나씩 처리**했습니다. 나머지는 Ollama 안에서 줄을 서서 기다렸습니다.
> 이 PC는 `OLLAMA_NUM_PARALLEL`을 따로 설정하지 않았고, 이 설정에서는 요청이 하나씩 처리됐습니다.
>
> | 모델 서버 | 병렬 효과 |
> | --- | --- |
> | 클라우드 API (Gemini, OpenAI, Claude) | 있습니다. 서버가 동시에 처리 → 가장 느린 하나만큼 걸립니다 (분당 요청 제한은 주의) |
> | 로컬 Ollama (기본 설정) | 없습니다. 줄 서서 하나씩 → 순차와 비슷 |
> | 로컬 Ollama (`OLLAMA_NUM_PARALLEL` 설정) | 일부만. 동시에 처리하지만 GPU를 나눠 쓰니 각각은 느려집니다 |

**리뷰 내용은 어땠나**

> [!success] 리뷰어별 결과 (요약)
> - **보안**: 하드코딩된 비밀번호(admin1234), SQL 인젝션, PreparedStatement 사용 권장
> - **성능**: 루프 안 쿼리(N번 왕복), 자원 미해제(try-with-resources), *SQL 인젝션*
> - **가독성**: *루프 안 쿼리*, `c`, `s`, `r`, `o` 같은 이름, 메서드 책임이 너무 많음
>
> 모으기 결과:
> ```
> 1. [보안] 비밀번호 하드코딩 문제 …
> 2. [보안] SQL 인젝션 취약점 …
> 3. [성능] 루프 내부 데이터베이스 쿼리 실행 …
> 4. [성능] 자원 누수(Resource Leak) 위험 …
> 5. [가독성] 과도한 책임 …
> ```

| # | 관찰 | 의미 |
| --- | --- | --- |
| 1 | 심어 둔 문제를 **모두** 찾았습니다 | 관점마다 한 가지만 보게 하니 빠뜨리지 않았습니다 |
| 2 | 성능 리뷰어가 SQL 인젝션을, 가독성 리뷰어가 루프 안 쿼리를 지적 | "~만 본다"고 해도 **눈에 띄는 문제는 참지 못하고** 말합니다 |
| 3 | 모으기 단계가 **중복을 지웠습니다** | SQL 인젝션은 [보안]에만, 루프 쿼리는 [성능]에만 남았습니다. 모으기 단계가 필요한 이유 |

### 해 보기

> [!example] 실험 1: Ollama 동시 처리 켜기
> 환경 변수 `OLLAMA_NUM_PARALLEL=3`을 설정하고 **Ollama를 재시작**한 뒤 다시 비교합니다. 세 리뷰가 거의 같이 끝나나요? 각각은 느려지나요?
> (끝나면 원래대로 돌려도 됩니다)

> [!example] 실험 2: 클라우드 모델로
> Gemini 할당량이 돌아오면 `ParallelWorkflow`의 `@Qualifier`를 `geminiChatClient`로 바꿔 비교합니다. 병렬이 순차의 약 1/3이 되나요? (호출이 4번이니 하루 20번 한도를 기억하자)

> [!example] 실험 3: 투표 만들기
> 같은 프롬프트 `"이 코드에 SQL 인젝션이 있으면 YES, 없으면 NO만 답한다"`를 3번 병렬로 보내고 다수결을 냅니다. `PreparedStatement`로 고친 코드도 넣어 봅니다. 3번이 늘 같은 답을 내나요?

> [!example] 실험 4: 한 명이 다 보면
> 리뷰어 하나에게 "보안, 성능, 가독성을 모두 봐라"로 한 번만 시킵니다. 병렬 결과와 비교해 빠뜨린 게 있나요?

> [!todo] 직접 돌려 본 결과
> (실습 후 채우기)

---

## 5. 실습 4: 오케스트레이터-워커 (Orchestrator-Workers)

### 5-0. 개념: 병렬과 무엇이 다른가

겉모양은 병렬과 비슷합니다. 여러 워커가 동시에 일하고 결과를 모읍니다. 결정적인 차이는 **누가 일을 나누는가**입니다.

```mermaid
flowchart TB
    subgraph P["③ 병렬: 코드가 나눈다"]
        direction LR
        p0(["입력"]) --> p1["보안"] & p2["성능"] & p3["가독성"]
        p1 & p2 & p3 --> p4["모으기"]
        pn["항상 3개<br>코드에 적혀 있음"]
    end
    subgraph O["④ 오케스트레이터-워커: LLM이 나눈다"]
        direction LR
        o0(["입력"]) --> oo{{"오케스트레이터<br>몇 개로? 무엇으로?"}}
        oo --> o1["워커 1"] & o2["워커 2"] & o3["워커 …N"]
        o1 & o2 & o3 --> o4["종합"]
        on["입력마다 달라짐<br>실행해 봐야 앎"]
    end
```

"학습 노트를 써 줘"라는 일을 생각해 봅니다. "Java 가상 스레드"는 개념, 원리, 사용법, 비교로 나눌 수 있고, "Spring AI로 챗봇 만들기"는 준비, 구현, 배포로 나누는 게 자연스럽습니다. **주제를 봐야 나누는 방법이 정해집니다.** 이걸 코드로 미리 정할 수 없으니, 나누는 일을 LLM에게 맡깁니다.

> [!tip] 에이전트와 워크플로 사이
> 오케스트레이터-워커는 다섯 패턴 중 **가장 에이전트에 가깝습니다.** 일을 나누는 판단은 LLM이 합니다. 하지만 "나누기 → 동시에 쓰기 → 합치기"라는 **큰 순서는 코드가 정합니다.** 11장 Plan-and-Execute와 같은 생각입니다.

### 5-1. 코드

`workflow/OrchestratorWorkflow.java`

```java
package com.brunosong.springai.workflow;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

@Slf4j
@Service
public class OrchestratorWorkflow {

    public record Section(String title, String instruction) {}

    public record Outline(String analysis, List<Section> sections) {}

    private final ChatClient chatClient;

    public OrchestratorWorkflow(@Qualifier("ollamaChatClient") ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    public Map<String, Object> run(String topic) {

        // ① 오케스트레이터: 일을 몇 개로, 어떻게 나눌지 모델이 정한다
        Outline outline = chatClient.prompt()
                .system("""
                        너는 학습 노트 편집장이다. 주제를 보고 노트를 몇 개의 절로 나눌지 정한다.
                        - 절은 2~4개. 주제가 단순하면 적게, 넓으면 많게
                        - title: 절 제목
                        - instruction: 그 절을 쓸 작성자에게 줄 구체적인 지시
                        - analysis: 왜 이렇게 나눴는지 한두 문장
                        """)
                .user(topic)
                .call()
                .entity(Outline.class);
        log.info("[orchestrator] {}개로 나눔: {}", outline.sections().size(), outline.analysis());

        // ② 워커: 절마다 한 명씩 동시에 쓴다
        List<String> parts;
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            List<CompletableFuture<String>> futures = outline.sections().stream()
                    .map(s -> CompletableFuture.supplyAsync(() -> write(topic, s), executor))
                    .toList();
            parts = futures.stream().map(CompletableFuture::join).toList();
        }

        // ③ 종합: 조각을 한 문서로
        String note = chatClient.prompt()
                .system("""
                        여러 작성자가 쓴 절을 하나의 학습 노트로 합친다.
                        - 맨 앞에 세 줄 요약
                        - 절 순서는 유지하고, 겹치는 설명은 한 번만
                        - 합친 문서만 출력한다
                        """)
                .user(String.join("\n\n", parts))
                .call()
                .content();

        return Map.of("analysis", outline.analysis(), "sections", outline.sections(), "note", note);
    }

    private String write(String topic, Section section) {
        log.info("[worker] '{}' 작성 시작", section.title());
        return chatClient.prompt()
                .system("""
                        너는 학습 노트 작성자다. 맡은 절 하나만 쓴다.
                        - '## 절 제목'으로 시작하는 마크다운
                        - 400자 이내
                        """)
                .user("전체 주제: %s\n절 제목: %s\n지시: %s"
                        .formatted(topic, section.title(), section.instruction()))
                .call()
                .content();
    }
}
```

`WorkflowController`에 추가

```java
    private final OrchestratorWorkflow orchestrator;

    @GetMapping("/orchestrate")
    public Map<String, Object> orchestrate(@RequestParam(defaultValue = "Java 가상 스레드") String topic) {
        return orchestrator.run(topic);
    }
```

### 5-2. 코드 읽기

**`record Section(String title, String instruction)`: 오케스트레이터가 워커에게 쓰는 "업무 지시서"**

오케스트레이터는 제목만 정하지 않습니다. **워커가 무엇을 어떻게 쓸지** `instruction`에 구체적으로 적습니다. 워커는 다른 워커가 무엇을 쓰는지 모르기 때문에, 지시서가 구체적이어야 내용이 겹치지 않습니다.

**`analysis`: 왜 나눈 이유를 받나요?**

결과가 이상할 때 **오케스트레이터의 판단**을 볼 수 있습니다. 라우팅의 `reason`과 같은 역할입니다.

**워커에게 넘기는 것: 전체 주제 + 절 제목 + 지시**

워커는 새 대화로 시작하니 **필요한 맥락을 다 넘겨야** 합니다. 전체 주제가 없으면 "작동 원리"라는 절 제목만 보고 무엇의 작동 원리인지 모릅니다. (11장 Plan-and-Execute의 "지금까지 결과"와 같은 이유)

**`List<CompletableFuture>` → `join()`**

실습 3은 리뷰어가 3명으로 정해져 있었지만, 여기는 **몇 명일지 모릅니다.** 그래서 `stream().map()`으로 절 개수만큼 만듭니다. `join()`을 순서대로 부르니 결과 순서는 **절 순서 그대로** 유지됩니다.

### 5-3. 실행과 결과 읽기

> [!success] 직접 확인한 결과 (2026-11-13, Ollama)
> **주제 A: "Java 가상 스레드"** (166초)
> ```
> [orchestrator] 4개로 나눔: 가상 스레드는 개념적 이해부터 실제 구현 방법, 그리고 성능 비교까지
>                다뤄야 할 복합적인 주제입니다. 따라서 '문제 정의' → '작동 원리' → '실제 사용법' → '성능' …
> [worker] 'Java 동시성 모델의 한계와 가상 스레드의 필요성' 작성 시작
> [worker] '가상 스레드의 작동 원리와 기술적 메커니즘' 작성 시작
> [worker] '가상 스레드 사용 방법 및 API 실습' 작성 시작
> [worker] '기존 동시성 패턴과의 성능 비교 및 최적 활용 시점' 작성 시작
> ```
> **주제 B: "Spring AI로 사내 문서 검색 챗봇 만들기"** (101초)
> ```
> [orchestrator] 3개로 나눔: … 준비, 핵심 기능 구현, 그리고 배포/고도화의 3단계로 나누는 것이 적절합니다.
> [worker] '1. 프로젝트 준비 및 환경 설정' 작성 시작
> [worker] '2. 핵심 기능 구현: 검색 및 질의 응답(RAG 파이프라인)' 작성 시작
> [worker] '3. 배포 및 운영 고도화 전략' 작성 시작
> ```

| # | 관찰 | 의미 |
| --- | --- | --- |
| 1 | 주제에 따라 **4개 / 3개**로 다르게 나눴습니다 | 코드 어디에도 4나 3이 없습니다. **나누는 판단은 LLM이 했습니다** |
| 2 | 나누는 **기준**도 달랐습니다 | A는 "개념 → 원리 → 사용 → 비교"(이해 순서), B는 "준비 → 구현 → 배포"(작업 순서) |
| 3 | 워커들이 같은 밀리초에 출발 | 실습 3과 같은 가상 스레드 병렬. Ollama에서는 역시 줄을 섰습니다 |
| 4 | 결과 노트 맨 앞에 세 줄 요약 | 종합 단계의 지시를 따랐습니다 |

> [!warning] 내용이 맞는지는 별개입니다
> 생성된 가상 스레드 노트에는 "스레드 바인딩" 같은 **정확하지 않은 용어**가 섞여 있었습니다. 오케스트레이터-워커는 **구조**를 잘 잡아 주지만 **사실 정확성**은 보장하지 않습니다. 사실이 중요하면 워커에 08장 RAG(근거 문서)를 붙이거나, 다음 실습의 평가 단계를 더합니다.

### 해 보기

> [!example] 실험 1: 아주 좁은 주제 / 아주 넓은 주제
> `topic=Java의 var 키워드` / `topic=스프링 프레임워크 전체` → 몇 개로 나누나요? "2~4개" 제한을 지키나요?

> [!example] 실험 2: 지시서 빼 보기
> 워커에게 `instruction` 없이 **제목만** 넘깁니다. 절끼리 내용이 겹치나요?

> [!example] 실험 3: 내 위키로
> 이 위키의 다음 장 주제(예: `MCP 서버 만들기`)를 넣어 보고, 내가 쓴 10장 문서의 목차와 비교합니다. 13장에서 만들 "위키 학습 도우미"의 예고편입니다.

> [!todo] 직접 돌려 본 결과
> (실습 후 채우기)

---

## 6. 실습 5: 평가-개선 (Evaluator-Optimizer)

### 6-0. 개념

**만들고 → 채점하고 → 피드백으로 고치기를 기준을 넘을 때까지 반복합니다.** 글을 쓰고 선배에게 리뷰받고 고치는 것과 같습니다.

```mermaid
flowchart LR
    T(["요구사항"]) --> G["생성자<br><small>코드 작성</small>"]
    G --> E{"평가자<br><small>기준 통과?</small>"}
    E -- "NEEDS_IMPROVEMENT<br>+ 피드백" --> G
    E -- "PASS" --> OK(["완성"])
    E -. "3번 넘으면" .-> STOP(["멈춤<br>마지막 결과 반환"])
```

**이 패턴이 잘 맞는 조건** (Anthropic 글 기준)

1. **채점 기준이 분명합니다**: "좋은 글"보다 "null을 처리하는가", "요구사항을 다 했나"처럼 확인할 수 있는 기준
2. **피드백을 주면 실제로 나아집니다**: 사람이 피드백을 줬을 때 나아지는 일이면 LLM 피드백도 효과가 있습니다

> [!important] 반드시 멈추는 조건을 코드로
> 평가자가 끝까지 PASS를 안 주면 영원히 돌아갑니다. 11장 횟수 제한과 같은 이유로 **최대 횟수(`MAX_ROUNDS`)** 를 코드로 둡니다.

### 6-1. 코드

`workflow/EvaluatorOptimizerWorkflow.java`

```java
package com.brunosong.springai.workflow;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.StructuredOutputValidationAdvisor;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

@Slf4j
@Service
public class EvaluatorOptimizerWorkflow {

    public enum Verdict { PASS, NEEDS_IMPROVEMENT }

    public record Evaluation(Verdict verdict, String feedback) {}

    public record Round(int round, Verdict verdict, String feedback) {}

    private static final int MAX_ROUNDS = 3;

    private final ChatClient gemini;
    private final ChatClient ollama;

    public EvaluatorOptimizerWorkflow(@Qualifier("geminiChatClient") ChatClient gemini,
                                      @Qualifier("ollamaChatClient") ChatClient ollama) {
        this.gemini = gemini;
        this.ollama = ollama;
    }

    public Map<String, Object> run(String task, String generatorModel, String evaluatorModel) {
        ChatClient generator = generatorModel.equals("gemini") ? gemini : ollama;   // 만드는 쪽
        ChatClient evaluator = evaluatorModel.equals("gemini") ? gemini : ollama;   // 평가하는 쪽

        List<Round> history = new ArrayList<>();
        String code = null;
        String feedback = null;

        for (int round = 1; round <= MAX_ROUNDS; round++) {

            // ① 만들기 (두 번째부터는 이전 코드 + 피드백을 같이 준다)
            String request = (feedback == null)
                    ? "요구사항: " + task
                    : "요구사항: %s\n\n이전 코드:\n%s\n\n리뷰어 피드백:\n%s".formatted(task, code, feedback);
            code = generator.prompt()
                    .system("""
                            너는 Java 개발자다. 요구사항에 맞는 Java 메서드 하나를 쓴다.
                            - 코드 블록 하나만 출력한다
                            - 피드백이 있으면 모두 반영해서 전체 코드를 다시 쓴다
                            """)
                    .user(request)
                    .call()
                    .content();

            // ② 평가
            Evaluation eval = evaluator.prompt()
                    .system("""
                            너는 엄격한 Java 코드 리뷰어다. 아래 기준을 모두 만족할 때만 PASS 한다.
                            1. 요구사항을 빠짐없이 정확하게 구현했다
                            2. null, 빈 문자열 같은 경계 입력을 처리한다
                            3. 변수와 메서드 이름이 의미를 드러낸다
                            하나라도 어긋나면 NEEDS_IMPROVEMENT, feedback에 고칠 점을 구체적으로 쓴다.
                            """)
                    .user("요구사항: %s\n\n코드:\n%s".formatted(task, code))
                    .advisors(StructuredOutputValidationAdvisor.builder()   // JSON이 틀리면 다시 묻기
                            .outputType(Evaluation.class)
                            .maxRepeatAttempts(2)
                            .build())
                    .call()
                    .entity(Evaluation.class);
            log.info("[evaluate] {}회차 → {} : {}", round, eval.verdict(), eval.feedback());
            history.add(new Round(round, eval.verdict(), eval.feedback()));

            // ③ 멈출지 결정
            if (eval.verdict() == Verdict.PASS) {
                break;
            }
            feedback = eval.feedback();
        }

        boolean passed = history.getLast().verdict() == Verdict.PASS;
        return Map.of("passed", passed, "rounds", history.size(), "history", history, "code", code);
    }
}
```

`WorkflowController`에 추가

```java
    private final EvaluatorOptimizerWorkflow evaluatorOptimizer;

    @GetMapping("/evaluate")
    public Map<String, Object> evaluate(
            @RequestParam(defaultValue = "문장에서 가장 많이 나온 단어 상위 n개를 빈도순으로 돌려주는 메서드. 대소문자는 구분하지 않고, 구두점은 무시하고, 빈도가 같으면 사전순") String task,
            @RequestParam(defaultValue = "ollama") String generator,
            @RequestParam(defaultValue = "ollama") String evaluator) {
        return evaluatorOptimizer.run(task, generator, evaluator);
    }
```

### 6-2. 코드 읽기

**생성자와 평가자를 따로 고를 수 있게 한 이유**

흔한 조합은 **"싼 모델이 만들고, 비싼 모델이 채점"** 입니다. 채점은 짧은 JSON 하나라 토큰이 적고, 만들기는 긴 코드라 토큰이 많습니다. 비싼 모델을 짧은 쪽에 쓰면 비용 대비 품질이 좋습니다. (Gemini 할당량이 있을 때 `&evaluator=gemini`로 해 봅니다)

**두 번째부터 "이전 코드 + 피드백"을 같이 주는 이유**

생성자는 기억이 없습니다(05장). 피드백만 주면 "무엇을 고치라는 건지" 모릅니다. 이전 코드를 같이 줘야 **그 코드를 고칩니다.**

**`Evaluation`을 `.entity()`로 받는 이유**

`if (eval.verdict() == Verdict.PASS)`로 **코드가 멈출지 결정**해야 하기 때문입니다. 체인의 게이트와 같은 원리입니다. 글로 받으면 "대체로 통과지만…" 같은 답을 코드가 판단할 수 없습니다.

**`StructuredOutputValidationAdvisor`: 2.0.2의 새 Advisor**

이 줄은 처음에 없었습니다. 넣게 된 이유는 아래 6-3의 "처음 겪은 문제"에 있습니다. 하는 일은 이렇습니다.

```mermaid
sequenceDiagram
    participant C as evaluator.prompt()
    participant V as StructuredOutputValidationAdvisor
    participant M as Ollama

    C->>V: 평가 요청
    V->>M: 요청 (Evaluation의 JSON 스키마 포함)
    M-->>V: 깨진 JSON
    Note over V: 스키마 검사 실패<br>남은 시도 2 → 1
    V->>M: 같은 요청 + 무엇이 틀렸는지 덧붙여 다시
    M-->>V: 올바른 JSON
    Note over V: 스키마 검사 통과
    V-->>C: 응답 → .entity(Evaluation.class) 성공
```

| 설정                              | 뜻                        |
| ------------------------------- | ------------------------ |
| `.outputType(Evaluation.class)` | 이 타입의 **JSON 스키마**로 검사합니다 |
| `.maxRepeatAttempts(2)`         | 틀리면 **최대 2번 더** 묻습니다      |

> [!note] jar로 확인한 것
> 2.0.2의 `StructuredOutputValidationAdvisor`는 `com.networknt:json-schema-validator`로 검사합니다. 이 라이브러리는 우리 프로젝트에 이미 들어와 있었습니다(Spring AI가 같이 가져옵니다). 그래서 의존성을 따로 추가하지 않았습니다.

### 6-3. 실행과 결과 읽기

> [!failure] 처음 겪은 문제: 작은 모델이 JSON을 깨뜨렸습니다
> `StructuredOutputValidationAdvisor` 없이 돌렸을 때 이 에러로 500이 났습니다.
> ```
> StreamReadException: Unrecognized token 'verdict': was expecting (JSON String, Number, Array, Object …)
>   at BeanOutputConverter.convert(BeanOutputConverter.java:194)
> ```
> Ollama가 `{"verdict": …}`가 아니라 `verdict: …`처럼 **따옴표 없는** 모양을 냈습니다. 작은 모델은 긴 피드백을 쓰다가 JSON 형식을 놓치곤 합니다.
> → Advisor를 넣은 뒤 같은 요청에서 로그가 이렇게 찍혔습니다.
> ```
> Validating JSON output against schema. Attempts left: 2
> JSON validation failed: … Unexpected character ('[' (code 91)): was expecting comma to separate Object entries
> Validating JSON output against schema. Attempts left: 1
> JSON validation succeeded
> ```
> 한 번 틀렸고, **다시 물어서** 성공했습니다.

> [!success] 실험 A: 기본 요구사항 (2026-11-13, 생성과 평가 모두 Ollama, 85초)
> ```
> [evaluate] 1회차 → PASS : 전반적으로 구현이 매우 우수하며, 요구사항을 거의 완벽하게 충족합니다. …
>                          그러나 몇 가지 경계 처리와 코드의 안정성을 높일 수 있는 부분이 있습니다. 1. …
> ```
> 생성된 코드의 핵심 줄:
> ```java
> String cleanedText = text.toLowerCase().replaceAll("[^a-z0-9\\s]", "");
> ```
> 이 코드를 **직접 실행**해 봤습니다.
> ```
> getTopNWords("자바 Java 자바, java!", 2)  →  [java]
> ```
> **"자바"가 사라졌습니다.** `[^a-z0-9\s]`는 영어 소문자, 숫자, 공백이 아닌 것을 모두 지우므로 **한글도 지웁니다.**

> [!success] 실험 B: 요구사항에 기준과 예시를 추가 (108초)
> `task`에 이 문장을 더했습니다: `한글과 영어가 섞인 문장도 처리해야 한다 (예: "자바 Java 자바, java!" → [java, 자바])`
> ```
> [evaluate] 1회차 → PASS : 요구사항에 명시된 모든 기준을 완벽하게 충족하는 매우 잘 작성된 코드입니다. …
> ```
> 생성된 코드의 핵심 줄:
> ```java
> text.replaceAll("[\\p{Punct}]+", " ")      // 구두점만 지운다
> ```
> 직접 실행:
> ```
> getTopNWords("자바 Java 자바, java!", 2)  →  [java, 자바]
> ```

**이 결과에서 배울 것 (이 장에서 가장 중요한 교훈)**

| # | 관찰 | 의미 |
| --- | --- | --- |
| 1 | A에서 **버그가 있는데 PASS** | 평가자는 "한국어 문장"이라는 상황을 떠올리지 못했습니다. **평가자도 LLM이라 놓칩니다** |
| 2 | A에서 PASS인데 **피드백은 길었습니다** | "거의 완벽 … 그러나 고칠 부분이 있다" → 엄격하라고 했지만 **관대하게** 채점했습니다 |
| 3 | B에서 예시 하나를 넣자 **처음부터 맞는 코드** | 생성자도 평가자도 **구체적인 기준**이 있으면 잘합니다 |
| 4 | 두 실험 모두 **1회차에 끝났습니다** | 반복이 일어나지 않았습니다. 반복을 보려면 기준을 더 엄격하게 해야 합니다 (해 보기의 실험 1) |

> [!important] 평가-개선은 평가 기준만큼만 좋습니다
> 평가자에게 "엄격하게"라고 쓰는 것으로는 부족합니다. **확인할 수 있는 기준과 예시**를 줘야 합니다.
> 가장 확실한 방법은 평가를 LLM에게만 맡기지 않는 것입니다. 예를 들어 **코드를 실제로 컴파일하고 테스트를 돌려서** 그 결과를 평가에 쓰면, 이번처럼 `[java]`가 나오는 버그를 놓칠 수 없습니다. (14장 코드 리뷰 에이전트에서 다룹니다)

### 해 보기

> [!example] 실험 1: 반복이 일어나게 하기
> 평가 기준에 `4. 메서드에 Javadoc 주석이 있다`, `5. 입력 예시와 기대 출력을 담은 main 메서드가 있다`를 추가합니다. 1회차에 NEEDS_IMPROVEMENT가 나오고 2회차에 고쳐지나요? `history`로 피드백이 어떻게 바뀌는지 봅니다.

> [!example] 실험 2: 평가자만 큰 모델로
> Gemini 할당량이 있을 때 `&evaluator=gemini`로 실험 A를 다시 합니다. 한글 문제를 잡아내나요?

> [!example] 실험 3: `StructuredOutputValidationAdvisor` 빼 보기
> `.advisors(...)`를 지우고 여러 번 돌립니다. 몇 번에 한 번꼴로 JSON 에러가 나나요?

> [!example] 실험 4 (도전): 진짜 테스트로 평가
> 생성된 코드를 파일로 저장하고 `javac`로 컴파일한 뒤, 정해 둔 입력으로 실행한 결과를 평가자에게 같이 넘깁니다. "컴파일 에러: …" 또는 "`자바 Java 자바` → [java]"를 본 평가자는 어떻게 채점하나요?

> [!todo] 직접 돌려 본 결과
> (실습 후 채우기)

---

## 7. 패턴 고르기와 섞기

### 7-1. 어떤 패턴을 쓸까

```mermaid
flowchart TD
    S(["할 일"]) --> Q0{"LLM 한 번으로<br>되나?"}
    Q0 -- "예" --> A0(["그냥 한 번 호출"])
    Q0 -- "아니오" --> Q1{"입력 종류마다<br>처리가 다른가?"}
    Q1 -- "예" --> A1(["② 라우팅"])
    Q1 -- "아니오" --> Q2{"일을 몇 개로 나눌지<br>미리 아는가?"}
    Q2 -- "모른다" --> A2(["④ 오케스트레이터-워커"])
    Q2 -- "안다" --> Q3{"나눈 일들이<br>서로 독립인가?"}
    Q3 -- "예" --> A3(["③ 병렬"])
    Q3 -- "아니오, 순서가 있다" --> A4(["① 체인"])
    A1 & A2 & A3 & A4 --> Q4{"결과 품질을 높여야 하고<br>채점 기준이 분명한가?"}
    Q4 -- "예" --> A5(["+ ⑤ 평가-개선을 덧붙인다"])
```

### 7-2. 실제로는 섞어서 쓴다

다섯 패턴은 **레고 블록**입니다. 하나의 흐름 안에 여러 개가 들어갑니다. 예를 들어 16장에서 만들 고객지원 에이전트는 이런 모양이 될 것입니다.

```mermaid
flowchart LR
    Q(["고객 문의"]) --> R{"② 라우팅"}
    R -- "환불" --> C1["① 체인<br><small>주문 조회 → 정책 검색 → 답변</small>"]
    R -- "기술" --> C2["11장 에이전트<br><small>원인을 찾아 도구를 골라 씀</small>"]
    C1 & C2 --> E{"⑤ 평가<br><small>정책 위반? 개인정보?</small>"}
    E -- "통과" --> A(["답변"])
    E -- "실패" --> H(["사람에게 넘김"])
```

| 장 | 만들 것 | 쓰는 패턴 |
| --- | --- | --- |
| 13 | 위키 학습 도우미 | 라우팅(질문/퀴즈 요청 구분) + 체인(검색 → 답) + 평가(채점) |
| 14 | 코드 리뷰 에이전트 | 병렬(관점별 리뷰) + 에이전트(파일을 스스로 열어 봄) + 평가(테스트 실행) |
| 15 | 리서치 에이전트 | 오케스트레이터-워커(소주제 조사) + 평가(출처 확인) |
| 16 | 고객지원 에이전트 | 위 그림 + Human-in-the-loop |

---

## 8. 정리

```mermaid
flowchart TB
    A["워크플로 = 코드가 순서를 정하고<br>LLM은 각 칸을 채운다"]
    A --> B["단계 사이 연결은 .entity()로<br>코드가 읽을 수 있게"]
    A --> C["코드로 판단할 수 있는 건 코드로<br>게이트, 라우팅 분기, 멈춤 조건"]
    A --> D["외부 모델은 실패한다<br>대체 경로, JSON 재요청"]
    A --> E["평가는 기준만큼만 좋다<br>구체적 기준, 예시, 실제 테스트"]
```

| 패턴 | 핵심 코드 | 기억할 것 |
| --- | --- | --- |
| ① 체인 | 메서드 호출 순서 + `if` 게이트 | 앞 단계의 실수가 뒤로 흘러갑니다 |
| ② 라우팅 | `.entity(Route)` + `Map<Category, String>` | 분류에 `reason`을 받습니다. 대체 경로를 둡니다 |
| ③ 병렬 | 가상 스레드 + `CompletableFuture` | 모델 서버도 동시에 처리해야 빨라집니다 |
| ④ 오케스트레이터-워커 | `.entity(Outline)` → `stream().map(supplyAsync)` | 나누는 판단은 LLM, 큰 순서는 코드 |
| ⑤ 평가-개선 | `for` + `.entity(Evaluation)` + `MAX_ROUNDS` | 평가 기준을 구체적으로. `StructuredOutputValidationAdvisor` |

---

## 9. 자주 하는 실수
> [!failure] 단계 사이를 글로 넘기고 문자열로 검사
> `if (result.contains("FEATURE"))` → 모델이 "기능"이라고 쓰면 깨집니다. 코드가 읽을 출력은 `.entity()`로.

> [!failure] 게이트를 프롬프트로만
> "알릴 게 없으면 멈춰"는 모델이 안 지킬 수 있습니다. **코드 `if`** 로 멈춥니다.

> [!failure] 체인의 중간 결과를 검증 없이 믿음
> 작성 단계에서 없는 내용을 덧붙이면 끝까지 갑니다. 중요한 체인은 단계 사이에 검사를 둡니다.

> [!failure] 큰 모델이 실패하면 그대로 500
> 할당량 초과와 장애는 반드시 옵니다. 대체 경로를 두고, 대체가 일어난 횟수를 지켜봅니다.

> [!failure] 병렬로 바꿨으니 빨라질 거라 기대
> 로컬 Ollama 기본 설정은 요청을 하나씩 처리합니다. **로그의 시작 시각과 끝 시각**으로 확인합니다.

> [!failure] 병렬 결과를 `HashMap`에 담음
> 순서가 뒤섞입니다. `LinkedHashMap`이나 `List`를 씁니다.

> [!failure] 평가-개선에 최대 횟수가 없음
> 평가자가 PASS를 안 주면 무한 반복. `MAX_ROUNDS`를 코드로 둡니다.

> [!failure] 평가자의 PASS를 믿음
> 실험 A처럼 버그가 있어도 PASS를 줍니다. 기준을 구체적으로 하고, 가능하면 **실제로 실행해서** 확인합니다.

> [!failure] 작은 모델로 `.entity()`를 쓰고 에러 처리 없음
> JSON이 가끔 깨집니다. `StructuredOutputValidationAdvisor`로 다시 묻게 합니다.

> [!failure] Gemini 무료로 워크플로 실습
> 하루 20번이면 실습 몇 번에 끝납니다. 실습은 Ollama로, 큰 모델은 꼭 필요한 단계에만.

---

## 10. 확인 문제
> 제목을 눌러 펼치면 정답이 나옵니다.

> [!question]- 1. 워크플로와 에이전트의 가장 큰 차이는?
> **누가 다음 할 일을 정하는가.** 워크플로는 코드가 순서를 정하고 LLM은 각 칸을 채웁니다. 에이전트는 LLM이 매번 다음 행동을 정합니다.

> [!question]- 2. 체인에서 "게이트"란? 왜 프롬프트가 아닌 코드로 만드나요?
> 단계 사이에서 결과를 검사해 다음 단계로 갈지 멈출지 정하는 지점. 프롬프트로 시키면 모델이 안 지킬 수 있지만, 코드 `if`는 **반드시** 지켜집니다. 멈추면 뒤의 LLM 호출을 아예 안 하니 빠르고 저렴합니다. (실습: 46초 → 2초)

> [!question]- 3. 체인 실습에서 최종 릴리스 노트에 커밋에 없던 말("실시간", "보안 강화")이 들어간 이유는?
> ③ 작성 단계에서 모델이 덧붙였고, ④ 다듬기는 초안에 있던 내용이라 그대로 뒀습니다. **체인은 앞 단계의 실수를 뒤로 전달합니다.**

> [!question]- 4. 라우팅의 장점 두 가지는?
> ① 경로마다 **짧고 전문적인 프롬프트**를 둘 수 있습니다 (하나를 고쳐도 다른 경로에 영향 없음) ② 경로마다 **다른 모델**을 쓸 수 있습니다 (쉬운 건 싸게, 어려운 건 비싸게)

> [!question]- 5. 섹셔닝과 투표의 차이는?
> 섹셔닝은 **다른 일**을 동시에(보안/성능/가독성), 투표는 **같은 일**을 여러 번 시켜 다수결. 섹셔닝은 속도와 집중, 투표는 신뢰도가 목적입니다.

> [!question]- 6. 병렬 실습에서 병렬(72초)이 순차(69초)보다 빠르지 않았던 이유는?
> 앱은 동시에 보냈지만 **Ollama가 한 번에 하나씩 처리**했습니다(`OLLAMA_NUM_PARALLEL` 미설정). 로그에서 시작은 같은 밀리초, 끝은 약 22초 간격이었습니다. 병렬은 **받는 쪽도 동시에 처리할 수 있어야** 빨라집니다.

> [!question]- 7. 병렬과 오케스트레이터-워커의 차이는?
> 병렬은 **코드가** 일을 몇 개로 어떻게 나눌지 정합니다(항상 3개). 오케스트레이터-워커는 **LLM이** 입력을 보고 정합니다(실습에서 주제에 따라 4개/3개).

> [!question]- 8. 평가-개선 패턴이 잘 맞는 두 조건은? 반드시 코드로 둬야 하는 것은?
> 조건: ① 채점 기준이 분명하다 ② 피드백을 주면 실제로 나아집니다.
> 코드로: **최대 반복 횟수** (`MAX_ROUNDS`). 없으면 평가자가 PASS를 안 줄 때 무한 반복합니다.

> [!question]- 9. 평가-개선 실험 A에서 버그 있는 코드가 PASS를 받은 이유와 해결책은?
> 요구사항과 평가 기준에 **한글 처리에 대한 구체적인 기준이 없어서** 평가자가 그 상황을 떠올리지 못했습니다. 해결: 기준에 **구체적인 예시**를 넣습니다(실험 B에서 바로 해결됨). 더 확실하게는 코드를 **실제로 실행**한 결과로 평가합니다.

> [!question]- 10. `StructuredOutputValidationAdvisor`는 무엇을 하나요? 왜 필요했나요?
> 모델 출력이 지정한 타입의 **JSON 스키마에 맞는지 검사**하고, 틀리면 무엇이 틀렸는지 알려 주며 **다시 묻습니다**(`maxRepeatAttempts`). 작은 모델(Ollama)이 평가 결과 JSON을 깨뜨려 `.entity()`가 500 에러를 냈기 때문에 넣었습니다.

> [!question]- 11. 이 장의 코드를 "에이전트를 워크플로로 만들었다"고 말할 수 있나요?
> 엄밀히는 아닙니다. 만든 것은 **LLM 워크플로**이고, 워크플로와 에이전트를 묶는 말은 **에이전틱 시스템**입니다. 정확히는 "에이전틱 시스템을 워크플로 방식으로 만들었다"입니다. 다음 할 일을 **코드가** 정하면 워크플로, **모델이** 정하면 에이전트입니다. 둘을 섞었다면 바깥 구조가 무엇인지 밝힙니다. (1-1 참고)

---

## 11. 체크리스트

- [ ] 실습 1 체인: `ChainWorkflow`, `/workflow/chain`
  - [ ] 게이트에서 멈추는 경우 확인
  - [ ] 덧붙임 막기 실험
- [ ] 실습 2 라우팅: `RoutingWorkflow`, `/workflow/route`
  - [ ] 네 가지 문의 + 애매한 문의
  - [ ] 대체 경로(Gemini 실패 → Ollama) 로그 확인
- [ ] 실습 3 병렬: `ParallelWorkflow`, `/workflow/parallel`
  - [ ] 병렬 vs 순차 시간 비교, 로그의 시작 시각과 끝 시각 보기
  - [ ] `OLLAMA_NUM_PARALLEL` 실험
- [ ] 실습 4 오케스트레이터-워커: `OrchestratorWorkflow`, `/workflow/orchestrate`
  - [ ] 주제에 따라 절 개수가 달라지는지
- [ ] 실습 5 평가-개선: `EvaluatorOptimizerWorkflow`, `/workflow/evaluate`
  - [ ] 생성된 코드를 직접 실행해 보기
  - [ ] 반복이 일어나게 기준 바꾸기

---

## 12. 내가 부딪힌 것

> [!bug] 문서를 만들며 겪은 문제
> - **Gemini 429: 하루 20번 한도.** 워크플로 실습은 Ollama로 바꿨습니다. (1-3)
> - **Gemini 실패로 라우팅 500.** 대체 경로를 넣었습니다. (3-3)
> - **Ollama 병렬이 빨라지지 않음.** 모델 서버가 하나씩 처리. (4-4)
> - **Ollama가 평가 JSON을 깨뜨림.** `StructuredOutputValidationAdvisor`로 해결. (6-3)
> - **평가자가 한글 버그를 놓침.** 기준에 예시를 넣어 해결. (6-3)

> [!todo] 실습하며 겪은 문제
> (실습하면서 채우기)

---

## 다음 단계

```mermaid
flowchart LR
    C11["11 Agent 기초"] --> C12["12 워크플로 패턴<br><small>지금 여기</small>"]
    C12 --> C13["13 위키 학습 도우미"]
    C12 --> C14["14 코드 리뷰"]
    C12 --> C15["15 리서치"]
    C13 & C14 & C15 --> C16["16 고객지원<br><small>종합</small>"]
    style C12 stroke-width:3px
```

13장부터는 지금까지 배운 **부품(01~10장) + 에이전트(11장) + 워크플로(12장)** 를 조합해서 실제로 쓸 만한 것을 만듭니다. 첫 번째는 **이 위키를 읽고 질문에 답하고, 확인 문제를 내고 채점하는 학습 도우미**입니다.

---

← 이전: [[Spring AI 11 Agent 기초]] | 목차: [[Spring AI 학습 로드맵]] | → 다음: [[Spring AI 13 위키 학습 도우미]]
