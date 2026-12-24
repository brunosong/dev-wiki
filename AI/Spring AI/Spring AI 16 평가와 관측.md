# Spring AI 16 평가와 관측

> 상태: 진행 중
> 패키지: `com.brunosong.springai.eval`
> 답: Ollama(`gemma3`) / 채점: Gemini(`gemini-2.5-flash`)
> 전체 목차: [[Spring AI 학습 로드맵]]

---

## 이 장에서 배우는 것

1. **LLM이 LLM의 답을 채점하게 하기** (LLM-as-a-judge)
2. 기본 제공 **`RelevancyEvaluator`**: 답이 질문과 찾은 문서에 맞는가
3. 기본 제공 **`FactCheckingEvaluator`**: 답이 문서로 뒷받침되는가 (환각 잡기)
4. **질문 묶음(평가 세트)**으로 합격률을 내서, 설정을 바꾼 전후를 **숫자로 비교**하기
5. **`Evaluator`를 직접 구현**해서 1~5점 점수와 이유 받기
6. **Actuator + Micrometer**로 토큰 수, 응답 시간, Advisor 시간 보기

지금까지는 답이 좋은지 **눈으로** 봤습니다. 이 장에서는 그걸 **숫자**로 바꿉니다.
08장 RAG의 FAQ를 그대로 채점 대상으로 씁니다.

---

## 0. 평가와 관측이 뭔가 (먼저 읽기)

### 0-1. 지금까지의 문제: "잘 되는 것 같은데?"

지금까지 15장 동안 만든 것들을 어떻게 확인했나 떠올려 봅니다.

```
/rag/ask?q=환불은 언제까지 돼?   →  답을 눈으로 읽는다  →  "음, 맞네"  →  다음으로
```

이 방식은 **한두 번 볼 때는** 괜찮습니다. 그런데 이런 순간이 오면 막힙니다.

- 08장에서 `topK`를 4 → 2로 바꿨습니다. **좋아졌나, 나빠졌나요?**
- 시스템 프롬프트에 한 줄을 더했습니다. 이 질문은 좋아졌는데 **다른 질문이 망가지지는 않았나요?**
- ollama 대신 gemini를 쓰면 더 정확하다고 합니다. **얼마나 더?** 그 대신 **얼마나 느리고 비싼가요?**
- 15장 GitLab 봇이 가끔 느립니다. **어디서** 느린가요? git fetch? 모델 호출? Advisor?

눈으로 몇 개 읽어서는 이 질문들에 답할 수 없습니다. 이 장은 이 질문들에 **숫자로** 답하는 방법을 배웁니다.

- 위의 앞 세 질문 = **"답이 좋은가?"** → **평가**
- 위의 뒤 두 질문 = **"얼마나 걸리고, 얼마나 쓰나?"** → **관측**

### 0-2. 평가 = LLM 앱의 테스트

일반 코드는 테스트가 쉽습니다. 답이 하나로 정해져 있기 때문입니다.

```java
assertEquals(7, refundDays());      // 7이면 통과, 아니면 실패
```

LLM 답은 이게 안 됩니다. "환불은 언제까지 돼?"에 대한 **좋은 답**이 여러 개입니다.

```
"결제 후 7일 이내에 고객센터에서 신청하시면 됩니다."
"7일 안에 신청 가능해요!"
"환불 신청 기한은 결제일로부터 7일입니다."
```

글자가 다 달라서 `assertEquals`로는 비교할 수 없습니다. 반대로 **나쁜 답**도 여러 종류입니다.

| 나쁜 답 | 무엇이 문제인가 |
|---|---|
| "결제 후 **30일** 이내에 신청하세요." | 틀린 사실 |
| "7일 이내이고, **수수료 3천원**이 붙습니다." | 문서에 없는 말을 지어냄 (환각) |
| "배송은 2~3일 걸립니다." | 질문과 상관없는 답 |

그래서 **"뜻"을 읽을 줄 아는 누군가**가 채점해야 합니다. 사람이 하면 정확하지만 매번 수십 개를 읽을 수는 없습니다.
그래서 **다른 LLM에게 채점 기준을 주고 채점을 맡깁니다.** 이게 **평가(Evaluation)**이고, 채점하는 LLM을 **채점관(judge)**이라고 부릅니다.

```
[채점관에게 보내는 것]
  질문: 환불은 언제까지 돼?
  문서: 환불은 결제 후 7일 이내에 고객센터에서 신청할 수 있습니다.
  답:   결제 후 30일 이내에 신청하세요.
  → 이 답이 문서에 맞나? YES/NO

[채점관의 답]
  NO
```

이걸 **질문 하나**가 아니라 **늘 같은 질문 묶음(평가 세트)**에 돌리면 숫자가 나옵니다.

```
topK=4  :  합격 6/7
topK=2  :  합격 5/7   ← 나빠졌다. 어떤 질문이 떨어졌는지 본다.
```

이렇게 하면 "좋아진 것 같다"가 아니라 "6/7에서 5/7로 떨어졌다"라고 말할 수 있습니다.
코드를 고친 뒤 **단위 테스트를 돌리는 것과 같은 역할**입니다. 프롬프트, 모델, 검색 설정을 바꿀 때마다 돌립니다.

### 0-3. 관측 = 운영 중의 계기판

평가는 **"답이 좋은가"**를 봅니다. 하지만 답이 좋아도 이런 문제가 있을 수 있습니다.

- 답 하나에 **20초** 걸립니다.
- 질문 하나에 **토큰 3,000개**를 씁니다. 토큰 수가 곧 **돈**입니다.
- 느린 이유가 모델이 아니라 **검색(Advisor)**에 있습니다.

자동차로 치면 평가는 **"목적지에 제대로 도착했나"**이고, 관측은 **속도계, 연료계**입니다.
**관측(Observability)**은 앱 안에서 일어나는 일을 **밖에서 숫자로 볼 수 있게** 해 두는 것입니다.

Spring AI는 이걸 이미 대부분 해 줍니다. 모델을 부를 때마다 **"몇 ms 걸렸고, 토큰을 몇 개 썼다"**를 **Micrometer**라는 라이브러리에 기록해 둡니다.
우리는 **Actuator**를 붙여서 그 기록을 꺼내 보기만 하면 끝입니다.

```
GET /actuator/metrics/gen_ai.client.token.usage
→ 지금까지 쓴 토큰: 입력 12,340 / 출력 2,210
```

### 0-4. 둘을 비교하면

|  | 평가 (Evaluation) | 관측 (Observability) |
|---|---|---|
| 묻는 것 | 답이 **맞나, 좋은가** | **얼마나 걸리고 얼마나 썼나**, 어디서 느린가 |
| 누가 재나 | 채점관 LLM (뜻을 읽어야 하니까) | 코드가 자동으로 (시간, 개수를 세면 되니까) |
| 언제 하나 | 주로 **개발할 때**, 무언가를 바꾼 전후 | **늘**, 운영 중에도 |
| 비슷한 것 | 단위 테스트 | 서버 모니터링 (CPU, 응답 시간) |
| 이 장에서 쓰는 것 | `Evaluator`, `RelevancyEvaluator`, `FactCheckingEvaluator` | Actuator, Micrometer, `/actuator/metrics` |
| 실습 | 1 ~ 4 | 5 |

그리고 실습 6에서 **둘을 한 표에 놓습니다.** 모델을 고를 때는 셋을 같이 봐야 하기 때문입니다.

```
            정확도(평가)   시간(관측)   토큰(관측)
ollama        5/7         3초        800
gemini        7/7         1초       1,500
→ "gemini가 더 정확하고 빠르지만 토큰을 두 배 쓴다" 같은 판단을 숫자로 한다.
```

(숫자는 예시입니다. 실제 값은 실습에서 채웁니다.)

### 0-5. 이 장의 흐름

```
실습 1  채점관 하나 만들어 보기        "이 답이 질문·문서에 맞나?"        ┐
실습 2  다른 채점관                   "문서에 없는 말을 지어냈나?"       │ 평가
실습 3  질문 7개를 한 번에 채점         "합격률이 몇 개 중 몇 개인가?"      │
실습 4  채점관을 직접 만들기            "몇 점이고, 왜 그 점수인가?"       ┘
실습 5  계기판 켜기                    "토큰·시간이 얼마나 드나?"         ─ 관측
실습 6  둘을 한 표에                   "어떤 설정이 정확·빠름·저렴한가?"   ─ 묶기
```

실습하다가 "내가 지금 뭘 하는 거지?" 싶으면 이 표로 돌아옵니다.

---

## 용어 정리

| 용어                          | 설명                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------ |
| **평가** (Evaluation)         | 모델의 답이 좋은지 **판정**하는 일. 정답이 하나로 정해지지 않으니 보통 다른 LLM에게 채점을 맡깁니다.                                           |
| **LLM-as-a-judge**          | **LLM이 채점관**이 되는 방식. "이 답이 문서에 맞나? YES/NO로 답해"라고 묻습니다.                                                  |
| **`Evaluator`**             | Spring AI의 평가 인터페이스. 메서드는 `evaluate(EvaluationRequest)` 하나뿐입니다. (`spring-ai-commons`)                   |
| **`EvaluationRequest`**     | 채점 재료: **질문(userText) + 문서 목록(dataList) + 답(responseContent)**                                         |
| **`EvaluationResponse`**    | 채점 결과: **`isPass()`, `getScore()`, `getFeedback()`, `getMetadata()`**                                  |
| **`RelevancyEvaluator`**    | "답이 질문과 문서에 맞는가"를 YES/NO로 묻는 기본 평가기. (`spring-ai-client-chat`)                                         |
| **`FactCheckingEvaluator`** | "이 주장(답)이 문서로 뒷받침되는가"를 yes/no로 묻는 기본 평가기. 환각을 잡는 용도입니다.                                                  |
| **평가 세트** (Eval set)        | 늘 같은 질문 묶음. 프롬프트, 모델, topK를 바꿀 때마다 같은 세트를 돌려서 **합격률**을 비교합니다. 코드의 단위 테스트와 같은 역할입니다.                        |
| **회귀** (Regression)         | 고쳤더니 **전에 되던 게 안 되는 것.** 평가 세트가 이걸 잡습니다.                                                                |
| **관측** (Observability)      | 앱 안에서 무슨 일이 일어나는지 **밖에서 볼 수 있게** 하는 것. 지표(metrics), 추적(tracing), 로그로 나뉩니다.                              |
| **Micrometer**              | Spring이 쓰는 지표/관측 라이브러리. Spring AI는 모델 호출, ChatClient, Advisor, 도구 호출마다 **Observation**을 남깁니다.           |
| **Observation**             | Micrometer의 "한 번의 작업" 기록. 시작~끝 시간과 태그(모델 이름 등)를 가집니다. 여기서 **타이머 지표**와 **추적(span)**이 만들어집니다.              |
| **Actuator**                | Spring Boot의 운영용 엔드포인트 모음. `/actuator/metrics`에서 지표를 봅니다.                                               |
| **낮은/높은 카디널리티 태그**          | 값의 종류가 **적은** 태그(모델 이름)는 지표에 붙고, **많은** 태그(온도, 응답 id)는 추적에만 붙습니다. 지표에 값 종류가 많은 태그를 붙이면 지표 수가 폭발하기 때문입니다. |

---

## 1. 큰 그림

```
[평가]  (실습 1~4)
 질문 ──▶ RAG 답 (ollama) ──▶ EvaluationRequest(질문, 찾은 문서, 답)
                                   │
                                   ▼
                       Evaluator ── 채점관 LLM (gemini) ──▶ "YES"/"NO" 또는 {score, reason}
                                   │
                                   ▼
                       EvaluationResponse(pass, score, feedback)
                                   │
                       평가 세트로 여러 번 ──▶ 합격률 7/7, 5/7 ...

[관측]  (실습 5~6)
 ChatClient 호출 ──▶ Observation 기록 ──▶ Micrometer ──▶ /actuator/metrics
   spring.ai.chat.client          (ChatClient 전체 시간)
   spring.ai.advisor              (Advisor 하나하나의 시간)
   gen_ai.client.operation        (모델 호출 시간)
   gen_ai.client.token.usage      (입력/출력 토큰 수)
   spring.ai.tool                 (도구 호출 시간)
```

12장 "평가-개선" 패턴과 비교하면:

| 12장 평가-개선 | 16장 평가 |
|---|---|
| **요청 한 번 안에서** 채점하고 다시 쓰게 함 | **개발할 때** 여러 질문을 돌려 품질을 잽니다 |
| 사용자에게 더 나은 답을 주는 것이 목적 | 설정을 바꿀 때 **좋아졌는지 나빠졌는지** 아는 것이 목적 |
| 채점 프롬프트를 직접 씀 | `Evaluator` 인터페이스 + 기본 평가기 |

---

## 2. 실습 준비

### 2-1. 의존성

평가(실습 1~4)는 **추가할 것이 없습니다.**

- `Evaluator`, `EvaluationRequest`, `EvaluationResponse` → `spring-ai-commons` (`org.springframework.ai.evaluation`)
- `RelevancyEvaluator`, `FactCheckingEvaluator` → `spring-ai-client-chat` (`org.springframework.ai.chat.evaluation`)

둘 다 이미 모델 스타터에 딸려 들어와 있습니다. 주의: 1.x 문서에는 평가기가 `org.springframework.ai.evaluation` 패키지에 있는 예제도 보입니다. **2.0.2에서 기본 평가기는 `org.springframework.ai.chat.evaluation`**입니다.

관측(실습 5~6)은 실습 5에서 Actuator를 추가합니다.

### 2-2. 패키지

```
com.brunosong.springai.eval
├── EvalController.java     ← 실습 1~3
├── ScoreEvaluator.java     ← 실습 4
└── (관측은 설정 + AiClientConfig 수정, 실습 5~6)
```

### 2-3. 채점 대상

08장 `RagController`가 앱 시작 때(`@PostConstruct`) `VectorStore`에 FAQ 8개를 넣습니다. 이 장은 그 `VectorStore` 빈을 그대로 주입받아 씁니다. **따로 넣을 필요가 없습니다.**

---

## 3. 실습 1 `RelevancyEvaluator`: 답이 질문과 문서에 맞나

### 3-1. 채점관 만들기

```java
package com.brunosong.springai.eval;

@Slf4j
@RestController
@RequestMapping("/eval")
public class EvalController {

    private final VectorStore vectorStore;
    private final ChatClient gemini;
    private final ChatClient ollama;
    private final RelevancyEvaluator relevancy;

    public EvalController(VectorStore vectorStore,
                          GoogleGenAiChatModel geminiModel,
                          @Qualifier("geminiChatClient") ChatClient gemini,
                          @Qualifier("ollamaChatClient") ChatClient ollama) {
        this.vectorStore = vectorStore;
        this.gemini = gemini;
        this.ollama = ollama;

        // 채점용 클라이언트는 새로 만든다 (이유는 3-3)
        ChatClient.Builder judge = ChatClient.builder(geminiModel)
                .defaultOptions(ChatOptions.builder().temperature(0.0));
        this.relevancy = RelevancyEvaluator.builder().chatClientBuilder(judge).build();
    }
}
```

- 평가기는 `ChatClient`가 아니라 **`ChatClient.Builder`**를 받습니다. 채점할 때마다 `build()`해서 씁니다.
- 채점관은 `temperature 0`입니다. 같은 답을 두 번 채점했을 때 결과가 달라지면 안 됩니다.

### 3-2. RAG로 답하고 채점하기

08장 `/rag/ask/debug`처럼 **찾은 문서까지** 꺼내야 합니다. 채점관에게 "이 문서에 맞나?"를 물어야 하니까.

```java
    private record Answer(String text, List<Document> docs) {}

    @SuppressWarnings("unchecked")
    private Answer askWithRag(String q, String model) {
        ChatClient client = "gemini".equals(model) ? gemini : ollama;
        ChatClientResponse res = client.prompt()
                .user(q)
                .advisors(QuestionAnswerAdvisor.builder(vectorStore).build())
                .call()
                .chatClientResponse();
        List<Document> docs = (List<Document>) res.context().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS);
        String text = res.chatResponse().getResult().getOutput().getText();
        return new Answer(text, docs == null ? List.of() : docs);
    }

    @GetMapping("/relevancy")
    public Map<String, Object> relevancy(@RequestParam String q,
                                         @RequestParam(defaultValue = "ollama") String model) {
        Answer a = askWithRag(q, model);
        EvaluationResponse r = relevancy.evaluate(new EvaluationRequest(q, a.docs(), a.text()));
        return result(q, a, r);
    }

    private Map<String, Object> result(String q, Answer a, EvaluationResponse r) {
        Map<String, Object> out = new LinkedHashMap<>();   // 순서 유지 (Map.of는 순서가 섞인다)
        out.put("question", q);
        out.put("answer", a.text());
        out.put("documents", a.docs().stream().map(Document::getText).toList());
        out.put("pass", r.isPass());
        out.put("score", r.getScore());
        return out;
    }
```

`EvaluationRequest` 생성자는 3개입니다. **어떤 평가기에 어떤 생성자를 쓰는지** 기억해 둡니다.

| 생성자                                  | 쓰는 곳                              |
| ------------------------------------ | --------------------------------- |
| `new EvaluationRequest(질문, 문서목록, 답)` | `RelevancyEvaluator` (질문이 필요함)    |
| `new EvaluationRequest(문서목록, 답)`     | `FactCheckingEvaluator` (질문은 안 봄) |
| `new EvaluationRequest(질문, 답)`       | 문서 없이 채점할 때 (직접 만든 평가기)           |

### 3-3. 왜 채점관을 새로 만들었나: 내부를 열어 보자

2.0.2 `RelevancyEvaluator` 소스(요약):

```java
String evaluationResponse = this.chatClientBuilder.build().prompt().user(userMessage).call().content();

boolean passing = false;
float score = 0;
String normalizedResponse = (evaluationResponse != null) ? evaluationResponse.strip() : "";
if ("yes".equalsIgnoreCase(normalizedResponse)) {
    passing = true;
    score = 1;
}
return new EvaluationResponse(passing, score, "", Collections.emptyMap());
```

보이는 것:

1. 채점관의 답이 **정확히 `yes`**(대소문자 무시, 앞뒤 공백만 제거)여야 합격입니다. `YES.`도, `Yes, ...`도, **`예`도 불합격**입니다.
2. 점수는 **1 아니면 0**입니다. feedback(이유)은 **항상 빈 문자열**입니다.

그런데 우리 `geminiChatClient`(01장 `AiClientConfig`)에는 `defaultSystem("항상 한국말로 답해")`가 붙어 있습니다. 이걸 채점관으로 쓰면 "예"라고 답할 수 있고, 그러면 **좋은 답도 전부 불합격**이 됩니다.
그래서 시스템 메시지 없는 빌더를 `ChatClient.builder(geminiModel)`로 새로 만들었습니다.

### 해 보기

```
GET http://localhost:9080/eval/relevancy?q=배송은 며칠 걸려?
GET http://localhost:9080/eval/relevancy?q=해외로도 보내 줘?
GET http://localhost:9080/eval/relevancy?q=배송은 며칠 걸려?&model=gemini
```

1. 결과의 `documents`를 보고, 채점관이 무엇을 보고 판정했을지 생각해 봅니다.
2. **일부러 망가뜨려 보기**: 채점관을 `gemini.mutate()`로 바꿔서(한국어 시스템 메시지를 물려받게) 다시 돌려 봅니다. 불합격이 나오는지, 나온다면 채점관이 실제로 뭐라고 답했는지 `SimpleLoggerAdvisor`(09장)로 확인합니다.
   - `ChatClient.Builder judge = gemini.mutate();`
3. 다시 원래대로 돌려 놓습니다.

| 질문                      | 모델     | pass | 메모  |
| ----------------------- | ------ | ---- | --- |
| 배송은 며칠 걸려?              | ollama | true |     |
| 해외로도 보내 줘?              | ollama |      |     |
| 배송은 며칠 걸려?              | gemini |      |     |
| (mutate 채점관) 배송은 며칠 걸려? | ollama |      |     |

---

## 4. 실습 2 `FactCheckingEvaluator`: 문서에 없는 말을 지어냈나

### 4-1. 붙이기

생성자에 한 줄 추가:

```java
    private final FactCheckingEvaluator factChecking;
    // 생성자 안
    this.factChecking = FactCheckingEvaluator.builder(judge).build();
```

엔드포인트. `answer`를 직접 넘기면 **모델 답 대신 그 문장을 채점**합니다. 틀린 답을 일부러 넣어 보기 위해서입니다.

```java
    @GetMapping("/fact")
    public Map<String, Object> fact(@RequestParam String q,
                                    @RequestParam(required = false) String answer,
                                    @RequestParam(defaultValue = "ollama") String model) {
        Answer a = askWithRag(q, model);
        if (answer != null) {
            a = new Answer(answer, a.docs());     // 문서는 그대로, 답만 바꿔치기
        }
        EvaluationResponse r = factChecking.evaluate(new EvaluationRequest(a.docs(), a.text()));
        return result(q, a, r);
    }
```

### 4-2. 기본 프롬프트

```
Evaluate whether or not the following claim is supported by the provided document.
Respond with "yes" if the claim is supported, or "no" if it is not.

Document:
{document}

Claim:
{claim}
```

- **질문을 안 봅니다.** "답이 질문에 맞나"가 아니라 "답에 적힌 내용이 문서에 있나"만 봅니다.
- 그래서 질문과 엉뚱한 답이라도 문서 내용 그대로면 **합격**입니다. → 실습 1(Relevancy)과 **같이 써야** 하는 이유
- `.evaluationPrompt("...")`로 프롬프트를 바꿀 수 있습니다. `{document}`, `{claim}` 두 변수는 꼭 남깁니다.
- `FactCheckingEvaluator.forBespokeMinicheck(builder)`는 사실 검증 전용 소형 모델(Ollama `bespoke-minicheck`)용 설정입니다. 프롬프트가 더 짧습니다. (선택)

주의: 2.0.2 소스를 보면 `FactCheckingEvaluator`는 `new EvaluationResponse(passing, "", Map.of())`를 돌려줍니다. 이 생성자는 **score를 0으로** 둡니다. 즉 **합격해도 `score`는 0**입니다. 이 평가기는 **`isPass()`만 봅니다.**

### 해 보기

```
# 1) 모델 답 그대로
GET /eval/fact?q=환불은 언제까지 돼?

# 2) 틀린 숫자 (문서: 7일)
GET /eval/fact?q=환불은 언제까지 돼?&answer=환불은 결제 후 30일 이내에 신청할 수 있습니다.

# 3) 문서에 없는 말 덧붙이기
GET /eval/fact?q=환불은 언제까지 돼?&answer=환불은 결제 후 7일 이내에 가능하며, 수수료 3천원이 붙습니다.

# 4) 질문과 엉뚱하지만 문서에 있는 말
GET /eval/fact?q=환불은 언제까지 돼?&answer=배송은 주문 후 평균 2~3일 걸립니다.
```

| #   | 기대                   | 실제 pass | 메모              |
| --- | -------------------- | ------- | --------------- |
| 1   | true                 | true    |                 |
| 2   | false                | false   |                 |
| 3   | false                |         | 반만 맞는 답은?       |
| 4   | **true** (질문을 안 보니까) | true    | Relevancy로 돌리면? |

4번은 `/eval/relevancy`로도 비슷하게 확인해 보고 싶을 것입니다. 그런데 `/eval/relevancy`에는 `answer` 파라미터가 없습니다. **직접 추가해 봅니다.** (`/fact`와 같은 방식)

---

## 5. 실습 3 평가 세트: 합격률로 비교하기

한 질문씩 보면 "이번엔 운이 좋았나?"를 모릅니다. **늘 같은 질문 묶음**을 돌려서 숫자를 냅니다.

```java
    @GetMapping("/suite")
    public Map<String, Object> suite(@RequestParam(defaultValue = "ollama") String model) {
        List<String> questions = List.of(
                "환불은 언제까지 신청할 수 있어?",
                "배송은 며칠 걸려?",
                "해외로도 보내 줘?",
                "주문 취소는 언제까지 돼?",
                "비밀번호를 잊어버렸어",
                "포인트는 얼마나 쌓여?",
                "고객센터는 몇 시에 열어?"
        );

        List<Map<String, Object>> cases = new ArrayList<>();
        int relPass = 0, factPass = 0;
        for (String q : questions) {
            Answer a = askWithRag(q, model);
            boolean rel = relevancy.evaluate(new EvaluationRequest(q, a.docs(), a.text())).isPass();
            boolean fact = factChecking.evaluate(new EvaluationRequest(a.docs(), a.text())).isPass();
            if (rel) relPass++;
            if (fact) factPass++;
            log.info("[eval] {} | relevancy={} fact={}", q, rel, fact);

            Map<String, Object> c = new LinkedHashMap<>();
            c.put("question", q);
            c.put("answer", a.text());
            c.put("relevancy", rel);
            c.put("fact", fact);
            cases.add(c);
        }

        Map<String, Object> out = new LinkedHashMap<>();
        out.put("model", model);
        out.put("relevancyPassRate", relPass + "/" + questions.size());
        out.put("factPassRate", factPass + "/" + questions.size());
        out.put("cases", cases);
        return out;
    }
```

- 질문 7개 × (답 1번 + 채점 2번) = **모델 호출 21번**입니다. 1~2분 걸릴 수 있습니다.
- 주의: Gemini 무료 키는 **분당 요청 수 제한**이 있습니다. `model=gemini`로 돌리면 21번이 전부 Gemini라서 `429`가 나기 쉽습니다. 그러면 질문 수를 줄이거나 질문 사이에 잠깐 쉽니다.

### 해 보기: 설정을 바꾸고 숫자로 비교

같은 세트를 조건만 바꿔서 돌립니다. **한 번에 하나만** 바꿉니다.

| #   | 바꾼 것                                    | relevancy | fact | 눈에 띈 실패    |
| --- | --------------------------------------- | --------- | ---- | ---------- |
| 1   | 기준: ollama, `QuestionAnswerAdvisor` 기본값 | 7/7       | 7/7  |            |
| 2   | `model=gemini`                          | /7        | /7   |            |
| 3   | `topK(1)` (08장 실습 3)                    | 7/7       | 7/7  |            |
| 4   | `similarityThreshold(0.8)`              | /7        | /7   |            |
| 5   | 같은 조건(#1)으로 한 번 더                       | /7        | /7   | 결과가 매번 같나요? |

- 3, 4번은 `askWithRag`의 `QuestionAnswerAdvisor.builder(vectorStore)`에 `.searchRequest(SearchRequest.builder().topK(1).build())`를 붙입니다.
- 5번이 중요합니다. **같은 조건인데 숫자가 바뀌면**, 그만큼은 우연입니다. 1개 차이로 "좋아졌다"고 말하면 안 됩니다.
- 세트에 **답이 문서에 없는 질문**("반품 택배비는 누가 내?")을 넣으면 어떻게 될지도 생각해 봅니다. 모델이 "모른다"고 답하면 Relevancy는 합격일까요? 
	- 합격에 "제시된 정보만으로는 반품 택배비를 누가 내야 하는지 알 수 없습니다." 가 나옴

---

## 6. 실습 4 `Evaluator` 직접 만들기: 점수와 이유

기본 평가기는 YES/NO뿐이고 이유도 안 줍니다. 실패한 이유를 알아야 고칠 수 있습니다. **1~5점 + 이유**를 받는 평가기를 만듭니다.
03장 구조화 출력(`.entity()`)을 씁니다.

```java
package com.brunosong.springai.eval;

/**
 * 1~5점과 이유를 주는 평가기. 4점 이상이면 합격.
 */
public class ScoreEvaluator implements Evaluator {

    record Grade(int score, String reason) {}

    private final ChatClient judge;

    public ScoreEvaluator(ChatClient.Builder judgeBuilder) {
        this.judge = judgeBuilder.build();
    }

    @Override
    public EvaluationResponse evaluate(EvaluationRequest req) {
        Grade g = judge.prompt()
                .system("""
                        너는 고객센터 답변 채점관이다. 아래 기준으로 1~5점을 준다.
                        5: 문서 내용만으로 질문에 정확하고 빠짐없이 답했다
                        4: 정확하지만 조금 빠지거나 군더더기가 있다
                        3: 일부만 맞다
                        2: 문서에 없는 내용을 지어냈거나 질문과 어긋난다
                        1: 틀렸거나 엉뚱하다
                        문서에 답이 없을 때 "모른다"고 답했다면 5점이다.
                        reason 은 한국어 한두 문장으로 쓴다.
                        """)
                .user(u -> u.text("""
                        질문: {question}

                        문서:
                        {documents}

                        답: {answer}
                        """)
                        .param("question", req.getUserText())
                        .param("documents", doGetSupportingData(req))   // Evaluator 기본 메서드: 문서 텍스트를 줄바꿈으로 합침
                        .param("answer", req.getResponseContent()))
                .call()
                .entity(Grade.class);

        return new EvaluationResponse(
                g.score() >= 4,               // 합격선
                g.score() / 5f,               // 0.2 ~ 1.0
                g.reason(),                   // feedback
                Map.of("score", g.score()));
    }
}
```

`EvalController`에 붙이기:

```java
    private final ScoreEvaluator score;
    // 생성자 안. 여기는 한국어 이유를 원하니 시스템 메시지를 직접 넣었다. YES/NO 파싱이 아니라 JSON이라 괜찮다.
    this.score = new ScoreEvaluator(judge);

    @GetMapping("/score")
    public Map<String, Object> score(@RequestParam String q,
                                     @RequestParam(required = false) String answer,
                                     @RequestParam(defaultValue = "ollama") String model) {
        Answer a = askWithRag(q, model);
        if (answer != null) a = new Answer(answer, a.docs());
        EvaluationResponse r = score.evaluate(new EvaluationRequest(q, a.docs(), a.text()));

        Map<String, Object> out = result(q, a, r);
        out.put("feedback", r.getFeedback());
        out.put("metadata", r.getMetadata());
        return out;
    }
```

핵심:

- **채점 기준(루브릭)을 프롬프트에 숫자별로 적습니다.** "1~5점으로 매겨"만 쓰면 채점관이 매번 다른 기준을 씁니다.
- **"모른다"를 몇 점으로 볼지 정해 둡니다.** 안 정하면 "모른다"는 답이 낮은 점수를 받고, 모델은 지어내는 쪽으로 튜닝됩니다.
- 합격선(`>= 4`)은 코드에 있습니다. 모델이 아니라 **우리가 정하는 것**입니다. (13장 "포인트별 채점 + 코드 판정"과 같은 생각)

### 해 보기

실습 2의 답 4개를 `/eval/score`로 다시 채점합니다.

| # | answer | score | reason | Fact pass와 같은 판정? |
|---|---|---|---|---|
| 1 | (모델 답) | | | |
| 2 | 30일 이내 | | | |
| 3 | 7일 + 수수료 3천원 | | | |
| 4 | 배송 2~3일 | | | |

그리고 `/eval/suite`에 `ScoreEvaluator`를 붙여서 **평균 점수**도 내 봅니다. (합격률보다 작은 변화가 잘 보이는지 확인)

---

## 7. 실습 5 관측: 토큰과 시간 보기

평가로 **품질**을 쟀습니다. 이제 **비용(토큰)과 속도(시간)**를 잽니다.

### 7-1. Actuator 추가

`build.gradle`:

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

`application.yaml`:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, metrics
```

- Spring AI의 관측 자동 구성은 **`MeterRegistry` 빈이 있을 때만** 토큰 지표를 만듭니다. (`ChatObservationAutoConfiguration`의 `@ConditionalOnBean(MeterRegistry.class)`)
- `MeterRegistry`는 Actuator가 만듭니다. **Actuator가 없으면 토큰 지표가 아예 안 생깁니다.**

### 7-2. 지표 목록 보기

앱을 띄우고 `/rag/ask?q=배송은 며칠 걸려?`를 한 번 부른 뒤:

```
GET http://localhost:9080/actuator/metrics
```

`names`에서 `gen_ai`, `spring.ai`로 시작하는 것을 찾습니다. 2.0.2 소스에서 확인한 이름:

| 지표 | 만드는 곳 | 뜻 |
|---|---|---|
| `gen_ai.client.operation` | `DefaultChatModelObservationConvention` | **모델 호출** 시간 (채팅, 임베딩 둘 다) |
| `gen_ai.client.token.usage` | `ModelUsageMetricsGenerator` | **토큰 수** (카운터) |
| `spring.ai.chat.client` | `DefaultChatClientObservationConvention` | ChatClient `call()` 전체 시간 |
| `spring.ai.advisor` | `DefaultAdvisorObservationConvention` | Advisor 하나하나의 시간 |
| `spring.ai.tool` | `DefaultToolCallingObservationConvention` | 도구 호출 시간 |

### 7-3. 토큰 수 보기

```
GET /actuator/metrics/gen_ai.client.token.usage
GET /actuator/metrics/gen_ai.client.token.usage?tag=gen_ai.token.type:input
GET /actuator/metrics/gen_ai.client.token.usage?tag=gen_ai.token.type:output
GET /actuator/metrics/gen_ai.client.token.usage?tag=gen_ai.system:ollama
```

- `gen_ai.token.type`: `input`, `output`, `total`
- `gen_ai.system`: `google_genai`, `ollama`
- `gen_ai.request.model`, `gen_ai.response.model`도 태그로 붙습니다.

### 7-4. 이상한 점: `spring.ai.chat.client`, `spring.ai.advisor`가 안 보인다

`gen_ai.client.operation`은 보이는데, `spring.ai.chat.client`와 `spring.ai.advisor`는 목록에 없을 것입니다. 왜일까요?

2.0.2 `ChatClient` 소스:

```java
static Builder builder(ChatModel chatModel) {
    return builder(chatModel, ObservationRegistry.NOOP, null, null);
}
```

우리 `AiClientConfig`는 `ChatClient.builder(googleGenAiChatModel)`로 만듭니다. 이러면 **`ObservationRegistry.NOOP`**(아무것도 기록 안 함)가 들어갑니다.

- 모델(`GoogleGenAiChatModel`, `OllamaChatModel`)은 자동 구성이 만들면서 진짜 레지스트리를 넣었습니다. → `gen_ai.*`는 보입니다.
- ChatClient는 우리가 직접 만들면서 레지스트리를 안 넣었습니다. → `spring.ai.chat.client`, `spring.ai.advisor`는 안 보입니다.
- 자동 구성이 주는 `ChatClient.Builder` 빈을 주입받아 썼다면 레지스트리가 들어 있었을 것입니다. (`ChatClientAutoConfiguration`)

`AiClientConfig`를 이렇게 고칩니다.

```java
    @Bean
    public ChatClient geminiChatClient(GoogleGenAiChatModel googleGenAiChatModel,
                                       ObservationRegistry observationRegistry) {
        return ChatClient.builder(googleGenAiChatModel, observationRegistry, null, null)
                .defaultSystem("항상 한국말로 답해")
                .defaultOptions(ChatOptions.builder().temperature(0.0))
                .build();
    }
    // ollamaChatClient 도 똑같이
```

- `ObservationRegistry`는 `io.micrometer.observation.ObservationRegistry`
- 뒤의 `null, null`은 "관측 이름 규칙(Convention)은 기본값으로"라는 뜻입니다.

### 해 보기

1. 고치기 전에 `/actuator/metrics`에서 `spring.ai.advisor`가 **없는 것**을 확인합니다.
2. 고치고 재시작 → `/rag/ask` 한 번 → 다시 확인합니다.
3. Advisor별 시간:
   ```
   GET /actuator/metrics/spring.ai.advisor
   GET /actuator/metrics/spring.ai.advisor?tag=spring.ai.advisor.name:QuestionAnswerAdvisor
   ```
   - `availableTags`에서 `spring.ai.advisor.name`에 어떤 값들이 있는지 봅니다. 검색(QuestionAnswerAdvisor)과 모델 호출 중 **어디에 시간이 많이 드는지** 비교합니다.
4. 채점관(`EvalController`의 `judge`)도 `ChatClient.builder(geminiModel)`로 만들었습니다. 채점관의 ChatClient 지표가 필요한가요? 필요 없다면 그대로 둬도 되는 이유는? (힌트: 모델 지표 `gen_ai.*`는 어차피 남습니다)

---

## 8. 실습 6 평가와 관측 묶기: 품질 × 비용 × 속도

모델을 고를 때 "더 정확하다"만으로는 못 정합니다. **합격률, 토큰, 시간**을 한 표에 놓습니다.

`/eval/suite`에 시간과 토큰을 더합니다. 지표 대신 응답의 `Usage`를 바로 읽는 게 간단합니다.

```java
    private record Answer(String text, List<Document> docs, long millis, Integer totalTokens) {}

    @SuppressWarnings("unchecked")
    private Answer askWithRag(String q, String model) {
        ChatClient client = "gemini".equals(model) ? gemini : ollama;
        long start = System.currentTimeMillis();
        ChatClientResponse res = client.prompt()
                .user(q)
                .advisors(QuestionAnswerAdvisor.builder(vectorStore).build())
                .call()
                .chatClientResponse();
        long millis = System.currentTimeMillis() - start;

        List<Document> docs = (List<Document>) res.context().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS);
        ChatResponse cr = res.chatResponse();
        return new Answer(cr.getResult().getOutput().getText(),
                docs == null ? List.of() : docs,
                millis,
                cr.getMetadata().getUsage().getTotalTokens());
    }
```

- `Answer`에 필드가 늘었으니 `/fact`, `/score`에서 `new Answer(answer, a.docs())` 하던 곳을 `new Answer(answer, a.docs(), a.millis(), a.totalTokens())`로 바꿉니다.
- `suite()`에서 `millis`, `totalTokens`를 합산하고, 평균을 결과에 넣습니다. (직접 작성)
- 주의: **답한 쪽의 토큰과 시간만** 셉니다. 채점관 호출은 개발할 때만 드는 비용이라 따로 봅니다.

### 해 보기

| 모델 | relevancy | fact | 평균 점수(실습 4) | 평균 시간(ms) | 평균 토큰 |
|---|---|---|---|---|---|
| ollama (gemma3) | /7 | /7 | | | |
| gemini (2.5-flash) | /7 | /7 | | | |

- 평균 토큰과 `/actuator/metrics/gen_ai.client.token.usage?tag=gen_ai.system:ollama`의 누적값이 맞는지 대조해 봅니다.
- Gemini 토큰이 생각보다 많다면 09장 "내가 부딪힌 것"의 `thinking` 토큰을 떠올립니다.

---

## 9. 정리

| 하고 싶은 것 | 쓰는 것 |
|---|---|
| 답이 질문, 문서에 맞는지 | `RelevancyEvaluator.builder().chatClientBuilder(judge).build()` |
| 답이 문서로 뒷받침되는지 | `FactCheckingEvaluator.builder(judge).build()` |
| 채점 재료 | `new EvaluationRequest(질문, 문서, 답)` / `(문서, 답)` |
| 점수와 이유 | `Evaluator` 직접 구현 + `.entity(Grade.class)` |
| 품질 변화 비교 | 평가 세트 + 합격률, 같은 조건 두 번 돌려 흔들림 확인 |
| 지표 켜기 | `spring-boot-starter-actuator` + `management.endpoints.web.exposure.include` |
| 토큰 수 | `gen_ai.client.token.usage` (`gen_ai.token.type` 태그) |
| 모델 호출 시간 | `gen_ai.client.operation` |
| ChatClient, Advisor 시간 | `spring.ai.chat.client`, `spring.ai.advisor`. **`ChatClient.builder`에 레지스트리를 넣어야** 나옵니다 |
| 한 응답의 토큰 | `chatResponse.getMetadata().getUsage()` |

---

## 10. 자주 하는 실수

| 실수                                                 | 결과 / 해결                                                                                        |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 한국어 시스템 메시지가 붙은 클라이언트로 채점                          | 채점관이 "예"라고 답해서 **전부 불합격.** 기본 평가기는 정확히 `yes`만 합격입니다. 시스템 메시지 없는 빌더를 씁니다.                         |
| 답한 모델이 자기 답을 채점                                    | 점수가 후해지기 쉽습니다. 채점관은 다른 모델로.                                                                      |
| 채점관 temperature를 안 낮춤                              | 같은 답의 판정이 왔다 갔다 합니다. `0.0`                                                                      |
| `FactCheckingEvaluator`의 `score`를 봄                | 2.0.2에서는 합격해도 0입니다. `isPass()`만 봅니다.                                                             |
| Fact만 보고 "좋은 답"이라 판단                               | 질문을 안 보는 평가기입니다. 엉뚱하지만 문서 그대로인 답도 합격. Relevancy와 같이 씁니다.                                          |
| 한 번 돌린 결과로 결론                                      | 같은 조건으로 두 번 돌려서 흔들림부터 봅니다. 1~2개 차이는 우연일 수 있습니다.                                                   |
| 평가 세트를 자꾸 바꿈                                       | 전후 비교가 안 됩니다. 세트는 고정하고, 늘릴 때는 버전을 나눕니다.                                                          |
| Gemini 무료 키로 큰 세트를 돌림                              | `429 Too Many Requests`. 질문 수를 줄이거나 쉬어 가며 돌립니다.                                                 |
| Actuator 없이 지표를 찾음                                 | `MeterRegistry`가 없어서 토큰 지표가 안 생깁니다.                                                             |
| `ChatClient.builder(model)`로 만들고 ChatClient 지표를 찾음 | `ObservationRegistry.NOOP`가 들어가서 `spring.ai.chat.client`, `spring.ai.advisor`가 없습니다. 레지스트리를 넣습니다. |
| 1.x 예제의 평가기 import                                 | 2.0.2는 `org.springframework.ai.chat.evaluation.RelevancyEvaluator`                             |

---

## 11. 확인 문제

1. LLM 답을 채점하는데 왜 또 LLM을 쓰나요? 단점은?
2. `RelevancyEvaluator`와 `FactCheckingEvaluator`가 보는 것의 차이는? 하나만 써도 되나요?
3. 채점관에 `defaultSystem("항상 한국말로 답해")`가 붙어 있으면 어떤 일이 생기나요? 소스의 어느 줄 때문인가요?
4. 평가 세트를 같은 조건으로 두 번 돌리는 이유는?
5. `ScoreEvaluator`에서 합격선(4점)을 프롬프트가 아니라 코드에 둔 이유는?
6. Actuator를 붙였는데 `gen_ai.client.operation`은 보이고 `spring.ai.advisor`는 안 보입니다. 왜인가요?
7. 지표의 태그에 응답 id나 사용자 id를 붙이면 안 되는 이유는?

<details>
<summary>정답</summary>

1. 답이 자유로운 문장이라 문자열 비교로는 맞고 틀림을 판정할 수 없습니다. 의미를 읽을 수 있는 LLM에게 맡깁니다. 단점: 채점관도 틀릴 수 있고, 비용, 시간이 들고, 매번 결과가 조금씩 다를 수 있습니다. 그래서 temperature 0, 다른 모델, 명확한 기준, 반복 측정으로 줄입니다.
2. Relevancy는 질문 + 문서 + 답을 보고 "질문에 맞게, 문서에 맞게 답했나"를 봅니다. Fact는 문서 + 답만 보고 "답의 내용이 문서에 있나"를 봅니다. Fact만 쓰면 질문과 엉뚱한 답도 합격하고, Relevancy만 쓰면 문서에 없는 세부 사항을 덧붙인 것을 놓치기 쉽습니다. 같이 씁니다.
3. 채점관이 YES 대신 "예"라고 답하면 `"yes".equalsIgnoreCase(normalizedResponse)`가 false라서 좋은 답도 불합격이 됩니다.
4. LLM 답과 채점은 매번 조금씩 다릅니다. 같은 조건에서 숫자가 얼마나 흔들리는지 알아야, 설정을 바꿨을 때의 차이가 진짜인지 우연인지 판단할 수 있습니다.
5. 합격 기준은 우리가 정하는 정책입니다. 모델에게 맡기면 기준이 흔들리고, 나중에 기준을 바꿀 때 프롬프트를 고치고 다시 검증해야 합니다. 점수만 받고 판정은 코드로 하면 일관되고 바꾸기 쉽습니다.
6. 모델 빈은 자동 구성이 진짜 `ObservationRegistry`를 넣어 만들었지만, ChatClient는 `ChatClient.builder(model)`로 직접 만들어 `ObservationRegistry.NOOP`가 들어갔습니다. Advisor 관측은 ChatClient가 만드니까 안 보입니다.
7. 태그 값 조합마다 별도 지표가 생깁니다. 값 종류가 무한한 태그를 붙이면 지표 수가 폭발해서 메모리와 모니터링 비용이 커집니다. 그런 값은 추적(span)이나 로그에 남깁니다.

</details>

---

## 12. 체크리스트

- [ ] 실습 1: `RelevancyEvaluator`, 채점관 분리, `mutate()` 채점관으로 망가뜨려 보기
- [ ] 실습 2: `FactCheckingEvaluator`, 틀린 답 4개 넣어 보기
- [ ] 실습 3: 평가 세트, 조건 바꿔 합격률 표 채우기, 같은 조건 두 번
- [ ] 실습 4: `ScoreEvaluator` 직접 구현, 점수, 이유 표 채우기
- [ ] 실습 5: Actuator, 토큰 지표, `ObservationRegistry` 넣고 Advisor 지표 확인
- [ ] 실습 6: 모델별 품질 × 시간 × 토큰 표

## 13. 내가 부딪힌 것

(실습하면서 채웁니다)

---

← 이전: [[Spring AI 15-2 GitLab MR 봇 실무 마무리]] | → 다음: [[Spring AI 17 리서치 에이전트]] | 목차: [[Spring AI 학습 로드맵]]
