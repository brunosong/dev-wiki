# Spring AI 17-4 채점과 그라운딩 비교

> [[Spring AI 17 리서치 에이전트]]의 **실습 6~7**: 문장 ↔ 노트 채점(FactChecking), Gemini 검색 그라운딩 비교
> 패키지: `com.brunosong.springai.research`
> 전체 목차: [[Spring AI 학습 로드맵]]

개념 설명(리서치 에이전트가 뭔가, 용어, 큰 그림, 실습 준비)과 정리와 확인 문제는 [[Spring AI 17 리서치 에이전트]]에 있습니다.

### 지금 어디?

```mermaid
flowchart LR
    T1["검색 도구<br><small>실습 1</small>"] --> W
    T2["페이지 읽기<br><small>실습 2</small>"] --> W
    P["① 소주제 나누기<br><small>실습 3</small>"] --> W
    W["② 조사원<br><small>실습 4</small>"] --> R
    R["③ 병렬 + 보고서<br>+ 인용 검사<br><small>실습 5</small>"] --> F
    F["⑤ 문장 채점<br><small>실습 6</small>"]
    G["그라운딩 비교<br><small>실습 7</small>"]

    classDef now fill:#fde68a,stroke:#f59e0b,color:#111,stroke-width:3px
    class F,G now
```

노란 칸이 이 문서에서 만드는 부분입니다.

이 문서의 흐름을 그림으로 보려면:
- 채점이 보고서 흐름의 어디에 붙나 → [[Spring AI 17 리서치 에이전트#1-6. 보고서 쓰기와 검사|개요 1-6]]
- 출처 검사, 인용 검사, 문장 채점 비교 → 같은 절의 표

---

## 8. 실습 6. 채점: 보고서 문장이 노트와 맞나

인용 검사는 **번호가 있는지**만 봅니다. `[1]`을 달았지만 1번 노트에는 없는 말을 썼을 수도 있습니다.

```
노트 [1]: 프레임워크는 2003년 6월 Apache 2.0 라이선스로 처음 배포되었다.
보고서  : Spring은 2003년 MIT 라이선스로 공개되었다[1].       ← 번호는 맞는데 내용이 틀림
```

16장의 `FactCheckingEvaluator`로 **문장 하나 ↔ 그 문장이 인용한 노트**를 채점합니다.

**검사가 겹겹이 무엇을 보는지** 한 번 정리하면

| 검사 | 보는 것 | 방법 | 실습 |
|---|---|---|---|
| 출처 검사 | 노트의 URL을 정말 읽었나 | 집합 비교 (코드) | 4 |
| 인용 검사 | 보고서 번호가 있는 번호인가, 인용 없는 줄은 없나 | 정규식 (코드) | 5 |
| 문장 채점 | 보고서 문장이 인용한 노트로 뒷받침되나 | `FactCheckingEvaluator` (채점관 LLM) | 6 |
| (도전) 노트 채점 | 노트의 사실이 그 페이지에 정말 있나 | `FactCheckingEvaluator` | 6 (해 보기 5) |

코드로 확실히 볼 수 있는 것은 코드로, **뜻을 읽어야 하는 것만** 채점관에게 맡깁니다.

### 8-1. 채점관 붙이기

생성자에 `GoogleGenAiChatModel geminiModel`을 더하고, 16장과 똑같이 채점관을 만듭니다.
import: `org.springframework.ai.chat.evaluation.FactCheckingEvaluator`, `org.springframework.ai.chat.prompt.ChatOptions`, `org.springframework.ai.document.Document`, `org.springframework.ai.evaluation.EvaluationRequest`, `org.springframework.ai.evaluation.EvaluationResponse`, `org.springframework.ai.google.genai.GoogleGenAiChatModel`, `java.util.ArrayList`

```java
    private final FactCheckingEvaluator factChecking;

    // 생성자 안에서
        // 16장과 같은 채점관: 시스템 메시지 없이, temperature 0
        ChatClient.Builder judge = ChatClient.builder(geminiModel)
                .defaultOptions(ChatOptions.builder().temperature(0.0));
        this.factChecking = FactCheckingEvaluator.builder(judge).build();
```

> 왜 `geminiChatClient` 빈을 쓰지 않고 새로 만드나요? 그 빈에는 `"항상 한국말로 답해"`가 붙어 있어서, 채점관이 `yes` 대신 `예`라고 답하면 다 불합격이 됩니다. (16장 3-3)

### 8-2. 문장 하나 직접 채점해 보기

전체를 돌리기 전에, 문장 하나와 노트 하나로 채점관이 어떻게 판정하는지 먼저 봅니다.

```java
    // ---------- 실습 6: 문장 하나 ↔ 노트 하나 ----------
    @GetMapping("/factcheck")
    public Map<String, Object> factcheck(@RequestParam String sentence, @RequestParam String note) {
        EvaluationResponse r = factChecking.evaluate(
                new EvaluationRequest(List.of(new Document(note)), sentence));
        return Map.of("sentence", sentence, "note", note, "pass", r.isPass());
    }
```

```
GET /research/factcheck?note=프레임워크는 2003년 6월 Apache 2.0 라이선스로 처음 배포되었다.&sentence=Spring은 2003년 Apache 2.0 라이선스로 배포되었다[1].
GET /research/factcheck?note=프레임워크는 2003년 6월 Apache 2.0 라이선스로 처음 배포되었다.&sentence=Spring은 2003년 MIT 라이선스로 공개되었다[1].
GET /research/factcheck?note=프레임워크는 2003년 6월 Apache 2.0 라이선스로 처음 배포되었다.&sentence=Spring은 2003년에 배포되었고 지금은 가장 인기 있는 자바 프레임워크다[1].
```

| 문장                         | 예상                |
| -------------------------- | ----------------- |
| 노트를 줄여 옮김                  | 합격                |
| 라이선스를 바꿈                   | 불합격               |
| 노트에 없는 말을 덧붙임 ("가장 인기 있는") | 불합격이어야 합니다. 실제로는? |

### 8-3. 보고서 문장마다 채점

> [!info] 어디에 넣나
> 모두 **`ResearchController`** 안입니다.
> - 아래 `MAX_CHECKS`, `factCheck()`, `citedSentences()` → 8-2의 `/factcheck` 메서드 **아래**, `getResults()` 위
> - 그 다음 코드 → 기존 `/run` 메서드를 고칩니다 (파라미터 `check` 추가, 결과에 `factCheck` 추가)
> - `import java.util.ArrayList;` 를 더합니다 (8-1 import 목록에 있습니다)
>
> 이름이 비슷한 두 메서드를 헷갈리지 말 것: `factcheck`(8-2, `@GetMapping`, 문장 하나 손으로) ≠ `factCheck`(8-3, `private`, 보고서 문장 전부)

**`factCheck()`가 하는 일**

```mermaid
flowchart TD
    R(["report.markdown()"]) --> S["citedSentences()<br><small>참고 자료 앞까지 · 제목 줄 빼고<br>마침표·물음표 뒤에서 문장으로 자르고<br>[번호]가 달린 문장만</small>"]
    S --> L{"다음 문장이 있고<br>8개 미만 채점했나?<br><small>MAX_CHECKS</small>"}
    L -- 아니오 --> DONE(["pass · total · rows 돌려줌"])
    L -- 예 --> N["numbersIn(문장)<br><small>'…출시되었다[1, 3].' → 1, 3</small>"]
    N --> D["claimsBySource에서<br>1번·3번 출처의 노트를 모아<br>Document 목록으로"]
    D --> E{"노트가<br>있나?"}
    E -->|"아니오 · 없는 번호"| L
    E -- 예 --> F["FactCheckingEvaluator<br><small>문장 ↔ 노트 · Gemini 채점관</small>"]
    F --> C["pass면 개수 +1<br>rows에 문장과 결과 기록"]
    C --> L

    classDef model fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    class F model
    class S,N,D,C code
```

예를 들어 보고서에 `Spring은 2003년 MIT 라이선스로 공개되었다[3].`가 있으면 이렇게 됩니다.
1. `numbersIn`이 `3`을 꺼냅니다.
2. 3번 출처의 노트("2003년 6월 Apache 2.0 라이선스로 처음 출시")를 모읍니다.
3. 채점관이 문장과 노트를 비교합니다. 라이선스가 달라서 **불합격**입니다.

```java
    // ---------- 실습 6: 문장마다 "인용한 노트에 정말 그렇게 적혀 있나" ----------
    private static final int MAX_CHECKS = 8;   // 무료 키 429 를 피하려고 문장 수를 제한

    private Map<String, Object> factCheck(ReportWriter.Report report) {
        List<Map<String, Object>> rows = new ArrayList<>();
        int pass = 0;
        for (String sentence : citedSentences(report.markdown())) {
            if (rows.size() >= MAX_CHECKS) break;

            List<Document> docs = CitationChecker.numbersIn(sentence).stream()
                    .flatMap(n -> report.claimsBySource().getOrDefault(n, List.of()).stream())
                    .map(Document::new)
                    .toList();
            if (docs.isEmpty()) continue;    // 없는 번호만 인용한 문장은 인용 검사에서 이미 걸렸다

            EvaluationResponse r = factChecking.evaluate(new EvaluationRequest(docs, sentence));
            if (r.isPass()) pass++;
            rows.add(Map.of("sentence", sentence, "pass", r.isPass()));
        }
        return Map.of("pass", pass, "total", rows.size(), "rows", rows);
    }

    /** 보고서 본문(참고 자료 앞)에서 인용이 달린 문장만 */
    static List<String> citedSentences(String markdown) {
        String body = markdown.split("\\n## 참고 자료")[0];
        List<String> result = new ArrayList<>();
        for (String line : body.split("\\n")) {
            if (line.strip().startsWith("#")) continue;
            for (String s : line.split("(?<=[.!?])\\s+")) {
                // "[1]." 처럼 번호만 떨어져 나온 조각은 문장이 아니다
                String text = s.replaceAll(CitationChecker.CITE.pattern(), "").replaceAll("[\\s.!?]", "");
                if (CitationChecker.CITE.matcher(s).find() && text.length() >= 2) {
                    result.add(s.strip());
                }
            }
        }
        return result;
    }
```

`/run`에 파라미터 하나를 더하고, 결과에 넣습니다.

```java
                                   @RequestParam(defaultValue = "false") boolean check) {
    ...
        out.put("citations", report.citations());
        if (check) {
            out.put("factCheck", factCheck(report));
        }
```

**짚어 볼 곳**

- **비교 대상은 페이지 원문이 아니라 노트**입니다. 이 채점은 "작성자가 노트를 충실히 옮겼나"를 봅니다. "조사원이 페이지를 충실히 옮겼나"는 또 다른 단계입니다(아래 해 보기 5번).
- 한 문장이 `[1, 3]`처럼 여러 번호를 인용하면 **그 번호들의 노트를 다 모아서** 채점관에게 줍니다. 두 노트를 합쳐야 나오는 문장도 있기 때문입니다.
- `(?<=[.!?])\\s+`: "마침표, 느낌표, 물음표 **뒤의** 공백"에서 자릅니다. `(?<=...)`는 "앞에 이게 있는 자리"라는 뜻이라 마침표는 앞 문장에 남습니다. 그래서 `7일이다[1].`의 `[1]`이 문장과 같이 다닙니다. (작성자 프롬프트에 "번호를 마침표 **앞에**"라고 쓴 이유)
- `Document`는 여기서 **Spring AI의 `org.springframework.ai.document.Document`**입니다.
- 주의: 정규식 `"[\\s.!?]"`의 역슬래시는 **두 개**입니다. 하나만 쓴 `"[\s.!?]"`도 컴파일은 됩니다. 자바 15부터 `\s`가 **스페이스 한 글자**를 뜻하는 문자열 이스케이프이기 때문입니다. 그러면 정규식의 "모든 공백 문자"가 아니라 스페이스만 지웁니다. (이 문서를 만들다 실제로 이렇게 썼다가 찾았습니다)
- 문장 자르기가 아주 정확하지는 않습니다. 버전 번호 같은 숫자 안의 마침표 뒤에 공백이 오면 거기서 잘립니다. 채점용으로는 이 정도로 충분합니다.

### 해 보기

```
GET /research/run?q=Spring Framework는 누가, 언제 만들었나?&check=true
```

1. `factCheck.pass / total`은? 떨어진 문장은 노트와 무엇이 다른가요?
2. 8-2의 `/factcheck`로 틀린 문장을 여러 개 만들어 봅니다. 숫자 바꾸기, 이름 바꾸기, 없는 말 덧붙이기, 단정하기("항상", "유일한") 중 채점관이 **놓치는** 것은?
3. 작성자 `SYSTEM`에서 "원래 알던 지식도 쓰지 않는다"를 지웁니다. 합격률이 떨어지나요?
4. 16장 실습 3처럼 질문 3~5개짜리 **평가 세트**를 만들어 `invalid`, `uncited`, `factCheck` 합격률을 한 표로 봅니다. ollama와 gemini를 비교합니다.
5. (도전) **조사원 단계**도 채점해 봅니다. `ResearchTools`가 읽은 페이지 본문(앞 4,000자)도 기록해 두고, `Finding.claim` ↔ 그 페이지 본문으로 `FactCheckingEvaluator`를 돌립니다. 조사원이 페이지에 없는 말을 지어내는 비율은?

---

## 9. 실습 7 (덤): Gemini 검색 그라운딩과 비교

import: `org.springframework.ai.chat.model.ChatResponse`, `org.springframework.ai.google.genai.GoogleGenAiChatOptions`

```java
    // ---------- 실습 7 (덤): Gemini 검색 그라운딩과 비교 ----------
    @GetMapping("/grounded")
    public Map<String, Object> grounded(@RequestParam String q) {
        ChatResponse res = gemini.prompt()
                .user(q)
                .options(GoogleGenAiChatOptions.builder().googleSearchRetrieval(true))
                .call()
                .chatResponse();
        return Map.of(
                "answer", res.getResult().getOutput().getText(),
                "metadata", res.getResult().getOutput().getMetadata().keySet());
    }
```

- `.options(...)`는 이 요청에만 옵션을 더합니다. `GoogleGenAiChatOptions`는 Gemini 전용 옵션(검색 그라운딩 같은)까지 담는 빌더입니다.
- 메타데이터는 값이 길 수 있어서 **키 목록만** 돌려줍니다. 출처가 담긴 키가 있는지 보는 게 목적입니다.

### 해 보기

```
GET /research/grounded?q=Spring AI 최신 버전은 몇이고 언제 나왔어?
GET /research/run?q=Spring AI 최신 버전은 몇이고 언제 나왔어?&model=gemini
```

1. 두 답을 비교합니다. 어느 쪽이 더 최신 정보인가요?
2. `/grounded`의 `metadata` 키 목록에 **출처 URL이 들어 있을 만한 키가 있나요?** ([[Spring AI 17 리서치 에이전트]] 0-4에서 소스로 본 대로라면 없습니다. 직접 확인해서 "내가 부딪힌 것"에 적습니다)
3. 답에 출처가 없으면 **이 답이 맞는지 어떻게 확인**할까요? 우리 리서치 에이전트는 무엇으로 확인할 수 있었나요?
4. 무료 키로 그라운딩을 부르면 `429`가 날 수 있습니다. (이 문서를 만들 때도 429가 나서 직접 돌려 보지 못했습니다) AI Studio의 rate limit 화면에서 한도를 확인합니다.

| 비교 | Gemini 그라운딩 | 직접 만든 리서치 에이전트 |
|---|---|---|
| 코드 양 | 한 줄 | 파일 12개 |
| 출처 확인 | (2.0.2에서는) 안 됨 | 읽은 URL, 인용 번호, 채점 |
| 모델 | Gemini만 | 아무 모델 (도구 호출만 되면) |
| 비용, 시간 | 호출 1번 | 호출 10~30번 + 검색 크레딧 |
| 막기, 고치기 | 못 함 | 단계마다 가능 (URL 검사, 한도, 출처 검사) |

---

← 이전: [[Spring AI 17-3 병렬 조사와 보고서]] / → 다음: [[Spring AI 17 리서치 에이전트#10. 정리|정리와 확인 문제 (개요 문서)]] / 면접: [[Spring AI 17-5 면접 질문]] / 개요: [[Spring AI 17 리서치 에이전트]]
