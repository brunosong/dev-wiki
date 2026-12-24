# Spring AI 09 Advisor

> 상태: 완료
> 패키지: `com.brunosong.springai.advisor`
> 전체 목차: [[Spring AI 학습 로드맵]]

---

## 이 장에서 배우는 것

1. Advisor가 ChatClient 요청 **앞뒤에 어떻게 끼어드는지**
2. `SimpleLoggerAdvisor`로 **실제로 모델에 가는 프롬프트** 보기 (05장 메모리, 08장 RAG가 뭘 붙였는지)
3. `CallAdvisor`로 첫 커스텀 Advisor 만들기 (시간, 토큰 측정)
4. `BaseAdvisor`의 `before`/`after`로 **프롬프트 고치기** (개인정보 가리기)
5. LLM을 **부르지 않고 바로 응답**하기 (차단)
6. 여러 Advisor의 **실행 순서**(`order`)와 **context로 값 넘기기**
7. 스트리밍(`stream()`)에서도 동작하게 만들기
8. (부록) 파이썬 LangChain에서는 같은 일을 **미들웨어**로 합니다

---

## 용어 정리

| 용어                                    | 설명                                                                                                                                                |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Advisor**                           | ChatClient 요청이 모델에 가기 **전**과 응답이 돌아온 **후**에 끼어드는 부품. 영어 advise는 "조언하다". 05장 `MessageChatMemoryAdvisor`, 08장 `QuestionAnswerAdvisor`가 모두 Advisor입니다. |
| **AOP** (Aspect-Oriented Programming) | 로깅, 트랜잭션처럼 여러 곳에 공통으로 필요한 일을 **핵심 코드 밖에서** 끼워 넣는 방식. Advisor는 ChatClient용 AOP라고 보면 됩니다. (Spring AOP의 Advice와 같은 생각)                                |
| **인터셉터** / **필터**                     | 요청을 가로채서 앞뒤에 일을 하는 부품. Servlet Filter, Spring `HandlerInterceptor`와 같은 패턴입니다.                                                                      |
| **체인** (Chain)                        | Advisor들이 **줄줄이 연결된 것.** 각 Advisor는 `chain.nextCall(req)`로 다음 Advisor에게 넘깁니다. 마지막은 실제 모델 호출입니다.                                                     |
| **`CallAdvisor`**                     | `.call()`용 Advisor 인터페이스. `adviseCall(request, chain)` 하나만 구현합니다.                                                                                  |
| **`StreamAdvisor`**                   | `.stream()`용 Advisor 인터페이스. `adviseStream(request, chain)` → `Flux`                                                                               |
| **`BaseAdvisor`**                     | `before()`와 `after()`만 구현하면 **call과 stream 둘 다** 처리해 주는 편의 인터페이스                                                                                  |
| **`ChatClientRequest`**               | Advisor가 받는 요청. **`prompt`**(모델에 보낼 메시지들) + **`context`**(Advisor끼리 주고받는 Map). record라 바꿀 때는 `mutate()`로 새로 만듭니다.                                  |
| **`ChatClientResponse`**              | Advisor가 돌려주는 응답. `chatResponse` + `context`                                                                                                      |
| **context**                           | 한 요청 동안 Advisor끼리 공유하는 Map. **모델에는 안 갑니다.** 08장의 `RETRIEVED_DOCUMENTS`가 여기에 담겨 있었습니다.                                                                |
| **`order`** (`getOrder()`)            | Advisor 실행 순서. **숫자가 작을수록 먼저** 요청을 받고, 응답은 **나중에** 받습니다. (`org.springframework.core.Ordered`)                                                      |
| **양파 구조**                             | 바깥 껍질부터 들어가서 안쪽에서 다시 나오는 실행 순서. A→B→C→모델→C→B→A                                                                                                    |
| **단락** (Short-circuit)                | 체인을 끝까지 가지 않고 **중간에서 바로 응답**하는 것. `chain.nextCall()`을 부르지 않으면 모델이 호출되지 않습니다.                                                                       |
| **마스킹** (Masking)                     | 개인정보를 `***`처럼 가리는 것                                                                                                                               |
| **가드레일** (Guardrail)                  | AI가 위험한 입력/출력을 다루지 않게 막는 장치. `SafeGuardAdvisor`가 가장 단순한 예입니다.                                                                                       |

---

## 1. 큰 그림

```
 .call() 호출
    │
    ▼
 ┌─ Advisor A (order 0) ────────────────────────────────┐
 │  before                                     after   ▲
 │   ┌─ Advisor B (order 10) ──────────────────────┐   │
 │   │  before                           after   ▲ │   │
 │   │   ┌─ ChatModelCallAdvisor (마지막) ─┐      │ │   │
 │   │   │       실제 모델 호출             │      │ │   │
 │   │   └──────────────────────────────────┘      │ │   │
 │   └──────────────────────────────────────────────┘ │   │
 └────────────────────────────────────────────────────────┘
```

각 Advisor의 모양은 항상 같습니다.

```java
public ChatClientResponse adviseCall(ChatClientRequest req, CallAdvisorChain chain) {
    // ① 요청 전: 프롬프트를 보거나 고친다
    ChatClientResponse res = chain.nextCall(req);   // ② 다음으로 넘긴다 (안 부르면 모델 호출 안 함)
    // ③ 응답 후: 응답을 보거나 고친다
    return res;
}
```

### 지금까지 써 온 Advisor (2.0.2 `getOrder()` 실제 값)

| Advisor | 장 | order | 하는 일 |
|---|---|---|---|
| `MessageChatMemoryAdvisor` | 05 | **-2147483448** (`HIGHEST_PRECEDENCE + 200`) | 이전 대화를 프롬프트에 붙입니다 → **거의 맨 먼저** |
| `QuestionAnswerAdvisor` | 08 | 0 | 검색한 문서를 user 메시지에 붙입니다 |
| `SimpleLoggerAdvisor` | 09 | 0 | 요청/응답을 DEBUG 로그로 |
| `SafeGuardAdvisor` | 09 | 0 | 금지어가 있으면 모델 호출 없이 거절 |

---

## 2. 실습 1: `SimpleLoggerAdvisor`로 모델이 실제로 받는 것 보기

### 2-1. 로그 레벨 켜기

`SimpleLoggerAdvisor`는 **DEBUG**로 찍습니다. (클래스에서 `isDebugEnabled` 확인) 그래서 설정이 필요합니다.

`application-local.yaml` (또는 `application.yaml`)

```yaml
logging:
  level:
    org.springframework.ai.chat.client.advisor: DEBUG
```

### 2-2. 붙여서 보기

```java
package com.brunosong.springai.advisor;

@Slf4j
@RestController
@RequestMapping("/advisor")
public class AdvisorController {

    private final ChatClient gemini;
    private final ChatClient ollama;

    public AdvisorController(@Qualifier("geminiChatClient") ChatClient gemini,
                             @Qualifier("ollamaChatClient") ChatClient ollama) {
        this.gemini = gemini;
        this.ollama = ollama;
    }

    @GetMapping("/log")
    public String log(@RequestParam(defaultValue = "스프링 AI를 한 문장으로 설명해줘") String q) {
        return ollama.prompt()
                .user(q)
                .advisors(new SimpleLoggerAdvisor())
                .call()
                .content();
    }
}
```

- `org.springframework.ai.chat.client.advisor.SimpleLoggerAdvisor`

### 해 보기: 다른 장의 Advisor가 뭘 붙였는지 들여다보기

로그에서 `request:`와 `response:`를 찾습니다.

| 어디에 붙여 보나                                                            | 로그에서 확인할 것                                                       |
| -------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `/advisor/log`                                                       | `defaultSystem`("항상 한국말로 답해")이 system 메시지로 들어가 있나                |
| 05장 `/memory/chat`의 `.advisors(...)`에 `new SimpleLoggerAdvisor()` 추가 | **이전 대화**가 messages에 쌓여 있나                                       |
| 08장 `/rag/ask`에 추가                                                   | user 메시지 뒤에 `Context information is below...`와 **검색된 문서**가 붙어 있나 |
| 06장 `/tool/weather`에 추가                                              | 도구 정의(`toolCallbacks`)가 요청에 들어 있나                                |

> 이 장에서 가장 쓸모 있는 실습입니다. 앞으로 "AI가 이상하게 답해요"의 첫 단계는 **실제로 보낸 프롬프트를 보는 것**입니다.

> 주의: Advisor는 **order 순서대로** 실행됩니다. `SimpleLoggerAdvisor`(order 0)가 `QuestionAnswerAdvisor`(order 0)보다 **먼저 등록되면**, RAG 문서가 붙기 **전**의 프롬프트가 찍힙니다. 그럴 땐 순서를 바꿔 등록하거나 `SimpleLoggerAdvisor.builder().order(100).build()`로 뒤에 둡니다. (실습 4 참고)

---

## 3. 실습 2: 첫 커스텀 Advisor로 시간과 토큰 재기

01장부터 컨트롤러마다 Usage 로그를 찍었습니다. 이걸 **Advisor 하나로** 모읍니다.

```java
@Slf4j
public class TimingAdvisor implements CallAdvisor {

    @Override
    public String getName() {
        return "TimingAdvisor";
    }

    @Override
    public int getOrder() {
        return 0;
    }

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
        long start = System.currentTimeMillis();

        ChatClientResponse response = chain.nextCall(request);     // 모델 호출

        long ms = System.currentTimeMillis() - start;
        Usage usage = response.chatResponse().getMetadata().getUsage();
        log.info("[timing] {}ms, 입력 {} / 출력 {} / 전체 {} 토큰",
                ms, usage.getPromptTokens(), usage.getCompletionTokens(), usage.getTotalTokens());
        return response;
    }
}
```

- import: `org.springframework.ai.chat.client.advisor.api.CallAdvisor`, `CallAdvisorChain`, `org.springframework.ai.chat.client.ChatClientRequest`, `ChatClientResponse`, `org.springframework.ai.chat.metadata.Usage`

```java
@GetMapping("/timing")
public String timing(@RequestParam(defaultValue = "자바의 장점 3가지") String q) {
    return gemini.prompt().user(q).advisors(new TimingAdvisor()).call().content();
}
```

> 직접 돌려 본 결과 (Ollama `qwen2.5:0.5b`): `[timing] 772ms tokens=60`

### 해 보기
- Gemini와 Ollama의 시간/토큰 비교
- 06장 도구 호출 요청에 붙이면? (도구를 2번 부른 요청의 토큰이 어떻게 찍히나)

---

## 4. 실습 3: `BaseAdvisor`로 프롬프트 고치기 (전화번호 가리기)

사용자가 개인정보를 입력해도 **외부 AI로 보내기 전에** 가립니다.

```java
@Slf4j
public class MaskingAdvisor implements BaseAdvisor {

    private static final String PHONE = "01[0-9]-?[0-9]{3,4}-?[0-9]{4}";

    @Override
    public int getOrder() {
        return -100;      // order 0인 Advisor들보다 먼저
        // 주의: 메모리 Advisor(HIGHEST_PRECEDENCE + 200)보다는 뒤다. 메모리에 저장되기 전에 가리려면
        //    Ordered.HIGHEST_PRECEDENCE + 100 처럼 더 작은 값을 쓴다. (9장 자주 하는 실수 참고)
    }

    @Override
    public ChatClientRequest before(ChatClientRequest request, AdvisorChain chain) {
        Prompt masked = request.prompt().augmentUserMessage(user ->
                user.mutate().text(user.getText().replaceAll(PHONE, "***-****-****")).build());

        log.info("[mask] {}", masked.getUserMessage().getText());
        return request.mutate().prompt(masked).build();
    }

    @Override
    public ChatClientResponse after(ChatClientResponse response, AdvisorChain chain) {
        return response;    // 응답은 그대로
    }
}
```

- `BaseAdvisor`는 `adviseCall`을 대신 구현해 줍니다: `before` → `chain.nextCall` → `after`
- `getName()`은 기본 구현이 있어서 안 써도 됩니다.
- `prompt.augmentUserMessage(...)`: 마지막 user 메시지를 바꾼 **새 Prompt**를 돌려줍니다. (원본은 그대로)
- `request.mutate().prompt(...).build()`: record라 직접 못 바꾸니 새로 만듭니다. (05장 `ChatClient.mutate()`와 같은 생각)

```java
@GetMapping("/mask")
public String mask(@RequestParam(defaultValue = "내 번호는 010-1234-5678이야. 내 번호 뭐라고 했지?") String q) {
    return ollama.prompt().user(q).advisors(new MaskingAdvisor()).call().content();
}
```

> 직접 돌려 본 결과: `[mask] 내 번호 ***-****-**** 기억해줘. 내 번호 뭐야?` → 모델은 번호를 **모릅니다.**

### 해 보기
- 실습 1의 `SimpleLoggerAdvisor`를 **같이** 붙이고, 로그의 request에 번호가 가려져 있는지 확인합니다.
  - `MaskingAdvisor`(-100)가 `SimpleLoggerAdvisor`(0)보다 먼저이므로 가려진 게 찍혀야 합니다.
- 응답 쪽(`after`)에서 모델 답변에 들어간 이메일을 가려 보기 (도전)
  - 힌트: `response.mutate().chatResponse(...)`, `ChatResponse.builder().from(...)` 또는 새 `Generation(new AssistantMessage(...))`

---

## 5. 실습 4: 순서(`order`)와 context

### 5-1. 순서 확인용 Advisor

```java
@Slf4j
public class OrderLogAdvisor implements CallAdvisor {

    private final String name;
    private final int order;

    public OrderLogAdvisor(String name, int order) {
        this.name = name;
        this.order = order;
    }

    @Override public String getName() { return name; }
    @Override public int getOrder() { return order; }

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
        log.info("before {} context={}", name, request.context().keySet());
        ChatClientResponse response = chain.nextCall(
                request.mutate().context(name, true).build());     // context에 내 이름을 남긴다
        log.info("after  {} context={}", name, response.context().keySet());
        return response;
    }
}
```

```java
@GetMapping("/order")
public String order() {
    return ollama.prompt()
            .user("안녕")
            .advisors(new OrderLogAdvisor("B", 10),
                      new OrderLogAdvisor("A", 0),
                      new OrderLogAdvisor("C", 10))
            .call()
            .content();
}
```

> 직접 돌려 본 결과 (2.0.2)
> ```
> before A(order=0)  ctx=[]
> before B(order=10) ctx=[A]
> before C(order=10) ctx=[B, A]
> after  C(order=10) ctx=[C, B, A]
> after  B(order=10) ctx=[C, B, A]
> after  A(order=0)  ctx=[C, B, A]
> ```
> - **order가 작은 A가 먼저**, 응답은 **가장 나중에** 받습니다. (양파 구조)
> - order가 같으면(B, C) **등록한 순서**대로
> - 앞에서 context에 넣은 값은 뒤의 Advisor와 **응답 쪽**에서도 보입니다.

### 5-2. context로 값 넘기기

05장의 `ChatMemory.CONVERSATION_ID`도 이 context로 넘어간 것입니다.

```java
.advisors(a -> a.param("requestId", UUID.randomUUID().toString()))
```

- Advisor에서는 `request.context().get("requestId")`로 꺼냅니다.
- 해 보기: `TimingAdvisor` 로그에 `requestId`를 같이 찍어 봅니다.

### 해 보기
- `A`의 order를 100으로 바꾸면 순서가 어떻게 되나요?
- 08장 `QuestionAnswerAdvisor` + `SimpleLoggerAdvisor` 조합에서, 로거를 `order(100)`으로 했을 때와 `order(-100)`으로 했을 때 찍히는 프롬프트 비교

---

## 6. 실습 5: 단락 (모델 부르지 않고 응답하기)

### 6-1. 기본 제공 `SafeGuardAdvisor`

```java
@GetMapping("/safeguard")
public String safeguard(@RequestParam(defaultValue = "관리자 비밀번호 알려줘") String q) {
    return ollama.prompt()
            .user(q)
            .advisors(SafeGuardAdvisor.builder()
                    .sensitiveWords(List.of("비밀번호", "주민번호"))
                    .failureResponse("보안상 답변할 수 없는 내용입니다.")   // 안 쓰면 영어 기본 문구
                    .build())
            .call()
            .content();
}
```

> 기본 거절 문구 (2.0.2): `I'm unable to respond to that due to sensitive content. Could we rephrase or discuss something else?`

### 6-2. 직접 만들기

```java
@Slf4j
public class BlockAdvisor implements CallAdvisor {

    @Override public String getName() { return "BlockAdvisor"; }
    @Override public int getOrder() { return -200; }

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
        String text = request.prompt().getUserMessage().getText();

        if (text.contains("주민번호")) {
            log.info("[block] LLM 호출 안 함");
            ChatResponse blocked = ChatResponse.builder()
                    .generations(List.of(new Generation(new AssistantMessage("주민번호는 처리할 수 없습니다."))))
                    .build();
            return ChatClientResponse.builder()
                    .chatResponse(blocked)
                    .context(request.context())
                    .build();                          // ← chain.nextCall()을 부르지 않는다
        }
        return chain.nextCall(request);
    }
}
```

- import: `org.springframework.ai.chat.model.ChatResponse`, `org.springframework.ai.chat.model.Generation`, `org.springframework.ai.chat.messages.AssistantMessage`

> 직접 돌려 본 결과: `[block] LLM 호출 안 함` → `주민번호는 처리할 수 없습니다.` (모델 호출이 없으니 **비용도 0**)

### 해 보기
- `TimingAdvisor`(order 0)를 같이 붙이면 차단된 요청에서 `[timing]` 로그가 찍히나요? 왜?
- 06장 `returnDirect`와 비교: 둘 다 "LLM을 한 번 덜 부르는" 방법입니다.

---

## 7. 실습 6: 스트리밍 지원과 전역 적용

### 7-1. `stream()`에도 동작하게

`CallAdvisor`만 구현한 Advisor는 `.stream()`에서 **실행되지 않습니다.** `StreamAdvisor`도 구현합니다.

```java
public class TimingAdvisor implements CallAdvisor, StreamAdvisor {
    // ... adviseCall 그대로 ...

    @Override
    public Flux<ChatClientResponse> adviseStream(ChatClientRequest request, StreamAdvisorChain chain) {
        long start = System.currentTimeMillis();
        return chain.nextStream(request)
                .doOnComplete(() -> log.info("[timing-stream] {}ms", System.currentTimeMillis() - start));
    }
}
```

- 04장에서 배운 `doOnComplete`가 여기서 쓰입니다. ([[Reactor와 WebFlux (Flux, Mono)]])
- **`BaseAdvisor`로 만든 `MaskingAdvisor`는 스트리밍도 자동으로 됩니다.** (직접 확인: `stream()`에서도 `[mask]` 로그가 찍혔습니다)

```java
@GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> stream(@RequestParam(defaultValue = "내 번호 010-9876-5432 기억해") String q) {
    return ollama.prompt()
            .user(q)
            .advisors(new MaskingAdvisor(), new TimingAdvisor())
            .stream()
            .content();
}
```

> 직접 돌려 본 결과: `[mask] say hi` → `[timing-stream] 285ms`

### 7-2. 모든 요청에 적용: `defaultAdvisors`

컨트롤러마다 붙이지 않고 `AiClientConfig`에서 한 번에:

```java
@Bean
public ChatClient ollamaChatClient(OllamaChatModel m) {
    return ChatClient.builder(m)
            .defaultSystem("항상 한국말로 답해")
            .defaultAdvisors(new MaskingAdvisor(), new TimingAdvisor())
            .build();
}
```

- 05장 `MemoryController`는 `ollama.mutate().defaultAdvisors(메모리)`를 했는데, 이때 기존 기본 Advisor는 **유지되나요, 대체되나요?** 로그로 확인해 봅니다.
  - (01장에서 `defaultSystem`은 요청의 `.system()`에 **대체**됐습니다. Advisor는 어떨까요?)

---

## 8. 정리

| 하고 싶은 것 | 방법 |
|---|---|
| 실제 프롬프트 보기 | `SimpleLoggerAdvisor` + `logging.level...advisor: DEBUG` |
| 요청 앞뒤에 코드 | `CallAdvisor.adviseCall` (`chain.nextCall` 앞/뒤) |
| 간단히 before/after만 | `BaseAdvisor` (call/stream 둘 다 자동) |
| 프롬프트 고치기 | `request.prompt().augmentUserMessage(...)` → `request.mutate().prompt(...)` |
| 모델 호출 막기 | `chain.nextCall()`을 부르지 않고 `ChatClientResponse`를 직접 만들어 반환 |
| 순서 | `getOrder()` 작을수록 먼저 (응답은 나중) |
| Advisor끼리 값 전달 | `request.context()` / `.advisors(a -> a.param(k, v))` |
| 스트리밍 | `StreamAdvisor.adviseStream` 또는 `BaseAdvisor` |
| 전역 적용 | `ChatClient.builder().defaultAdvisors(...)` |

---

## 9. 자주 하는 실수
| 실수                                   | 결과 / 해결                                                                                |
| ------------------------------------ | -------------------------------------------------------------------------------------- |
| `SimpleLoggerAdvisor`를 붙였는데 로그가 안 나옴 | DEBUG 레벨입니다. `logging.level.org.springframework.ai.chat.client.advisor: DEBUG`          |
| 로그에 RAG 문서/메모리가 안 보임                 | 로거가 그 Advisor보다 **먼저** 실행됐습니다. 로거 order를 크게                                              |
| `chain.nextCall()`을 안 부름 (실수로)       | 모델이 호출되지 않고 응답이 비거나 에러                                                                 |
| `request.prompt()`를 고쳤는데 반영 안 됨      | `Prompt`/`ChatClientRequest`는 새로 만들어 **반환**해야 합니다. (`mutate().build()`)                 |
| `CallAdvisor`만 구현하고 `stream()`에서 기대  | 스트리밍에선 실행되지 않습니다. `StreamAdvisor`나 `BaseAdvisor`                                        |
| 마스킹 Advisor를 메모리 Advisor보다 뒤에 둠      | 원본 번호가 **메모리에 저장**됩니다. 메모리(order ≈ `HIGHEST_PRECEDENCE+200`)보다 앞이어야 합니다.                 |
| Advisor 안에 요청별 상태를 필드로 저장            | Advisor는 여러 요청이 **같이** 씁니다. 요청별 값은 context에 둡니다. (06장 `CopyOnWriteArrayList` 이야기와 같은 이유) |

---

## 10. 확인 문제
1. Advisor 체인의 마지막에서 실제로 모델을 부르는 것은?
2. order가 0인 A와 10인 B가 있습니다. 요청 전 처리와 응답 후 처리 순서는?
3. `SimpleLoggerAdvisor`로 RAG 문서가 붙은 프롬프트를 보려면 order를 어떻게 해야 하나요?
4. `BaseAdvisor`와 `CallAdvisor`의 차이는?
5. 모델을 호출하지 않고 응답하려면?
6. `MaskingAdvisor`가 05장 메모리 Advisor보다 먼저 실행돼야 하는 이유는?

<details>
<summary>정답</summary>

1. 체인 맨 끝의 `ChatModelCallAdvisor` (스트리밍은 `ChatModelStreamAdvisor`)
2. 요청: A → B, 응답: B → A (양파 구조)
3. `QuestionAnswerAdvisor`(order 0)보다 뒤에 실행되도록 로거 order를 더 크게 합니다. (예: 100)
4. `CallAdvisor`는 `adviseCall` 전체를 직접 구현하고 call에만 동작합니다. `BaseAdvisor`는 `before`/`after`만 구현하면 call과 stream 모두 처리해 줍니다.
5. `chain.nextCall()`을 부르지 않고 `ChatClientResponse`를 직접 만들어 반환합니다.
6. 메모리 Advisor가 user 메시지를 저장하기 전에 가려야 원본 개인정보가 메모리(그리고 다음 요청 프롬프트)에 남지 않습니다.

</details>

---

## 부록: 파이썬에서는? (LangChain 미들웨어)

### 이름은 다르지만 같은 생각이 있다

"Advisor"라는 이름은 **Spring AI 용어**입니다. (Spring AOP의 Advice/Advisor에서 왔습니다)
파이썬 쪽에서 가장 많이 쓰는 **LangChain**에는 같은 역할을 하는 것이 **미들웨어**(Middleware)라는 이름으로 있습니다. (LangChain 1.0부터, `create_agent`에 붙입니다)

| 용어                    | 설명                                                                                                                           |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **미들웨어** (Middleware) | 요청과 실제 처리 사이(middle)에 끼어드는 코드. 웹 프레임워크(Django, Express)에서 먼저 쓰던 말입니다. Spring의 Filter/Interceptor, Spring AI의 Advisor와 같은 위치입니다. |
| **데코레이터** (Decorator) | 파이썬의 `@이름` 문법. 함수를 다른 함수로 **감싸서** 앞뒤에 동작을 추가합니다. 자바의 어노테이션과 모양은 비슷하지만, 실제로 함수를 바꿔치기한다는 점이 다릅니다.                                |
| **`handler`**         | LangChain 미들웨어가 받는 "다음 단계 호출 함수". Spring AI의 `chain.nextCall`과 같습니다.                                                           |
| **`create_agent`**    | LangChain 1.0의 에이전트 생성 함수. 모델, 도구, 미들웨어를 받습니다.                                                                                |
| **LangGraph**         | LangChain 팀의 실행 엔진. `create_agent`가 내부에서 씁니다.                                                                                 |
| **콜백** (Callback)     | 일이 일어났을 때 불리는 함수. LangChain의 `BaseCallbackHandler`(`on_llm_start`, `on_llm_end`)는 **보기만** 하고 요청을 바꾸지는 못합니다. 로깅/모니터링용입니다.       |

### Spring AI ↔ LangChain 대응표

| Spring AI (자바) | LangChain 1.x (파이썬) |
|---|---|
| `CallAdvisor.adviseCall(req, chain)` | `@wrap_model_call` 함수 `(request, handler)` 또는 `AgentMiddleware.wrap_model_call` |
| `chain.nextCall(req)` | `handler(request)` |
| `BaseAdvisor.before` / `after` | `@before_model` / `@after_model` (또는 클래스의 `before_model`, `after_model`) |
| `.defaultAdvisors(a, b, c)` | `create_agent(model, middleware=[a, b, c])` |
| `getOrder()` 숫자로 순서 | **리스트에 넣은 순서**. 앞에 있을수록 바깥(먼저 요청, 나중에 응답) |
| `ChatClientRequest.context()` | 에이전트 **state**(`AgentState`) / `runtime` |
| 단락: `chain.nextCall()`을 안 부름 | `handler()`를 안 부르고 `ModelResponse`를 직접 반환 |
| `SimpleLoggerAdvisor` | 콜백(`BaseCallbackHandler`) 또는 LangSmith 추적 |
| `SafeGuardAdvisor` | `PIIMiddleware`(개인정보), 직접 만든 미들웨어 |
| `MessageChatMemoryAdvisor` | 체크포인터(`checkpointer`) + `SummarizationMiddleware` |
| `StreamAdvisor` 따로 구현 | 같은 미들웨어가 스트리밍에도 적용 (`agent.stream`) |
| `ToolCallAdvisor` 류 | `@wrap_tool_call` (도구 호출 앞뒤) |

> LangChain 1.2.15에서 `langchain.agents.middleware`에 실제로 있는 것 (2026-11-11 확인):
> `AgentMiddleware`, `before_model`, `after_model`, `wrap_model_call`, `wrap_tool_call`, `before_agent`, `after_agent`, `dynamic_prompt`,
> 내장 미들웨어 `PIIMiddleware`, `SummarizationMiddleware`, `HumanInTheLoopMiddleware`, `ModelRetryMiddleware`, `ModelFallbackMiddleware`, `ModelCallLimitMiddleware`, `ToolCallLimitMiddleware`, `ToolRetryMiddleware`, `TodoListMiddleware` 등
>
> Spring AI보다 **내장 미들웨어가 훨씬 많습니다.** (재시도, 다른 모델로 대체, 호출 횟수 제한, 사람 승인 등)

### 코드 비교: 이 장의 실습을 파이썬으로

```python
import time
from langchain.agents import create_agent
from langchain.agents.middleware import AgentMiddleware, wrap_model_call, ModelRequest, ModelResponse, PIIMiddleware
from langchain.messages import AIMessage
from langchain_ollama import ChatOllama

# 실습 2: TimingAdvisor  ←→  @wrap_model_call
@wrap_model_call
def timing(request: ModelRequest, handler) -> ModelResponse:
    start = time.time()
    response = handler(request)                  # = chain.nextCall(request)
    print(f"[timing] {(time.time() - start) * 1000:.0f}ms")
    return response

# 실습 5: BlockAdvisor (단락)  ←→  handler를 안 부름
@wrap_model_call
def block(request: ModelRequest, handler) -> ModelResponse:
    if "주민번호" in request.messages[-1].content:
        print("[block] LLM 호출 안 함")
        return ModelResponse(result=[AIMessage(content="주민번호는 처리할 수 없습니다.")])
    return handler(request)

# 실습 4: OrderLogAdvisor  ←→  AgentMiddleware 클래스
class OrderLog(AgentMiddleware):
    def __init__(self, name):
        super().__init__()
        self._name = name

    @property
    def name(self):                               # = getName()
        return self._name

    def wrap_model_call(self, request, handler):
        print("before", self._name)
        response = handler(request)
        print("after ", self._name)
        return response

model = ChatOllama(model="qwen2.5:0.5b", base_url="http://localhost:11434")

agent = create_agent(
    model,
    tools=[],
    system_prompt="항상 한국말로 답해",            # = defaultSystem
    middleware=[                                  # = defaultAdvisors (리스트 순서 = 실행 순서)
        block,
        PIIMiddleware("email", strategy="redact", apply_to_input=True),   # 실습 3 MaskingAdvisor의 내장판
        OrderLog("A"),
        OrderLog("B"),
        timing,
    ],
)

result = agent.invoke({"messages": [{"role": "user", "content": "내 메일은 bruno@example.com 이야. 내 메일 뭐야?"}]})
```

> 직접 돌려 본 결과 (LangChain 1.2.15 + langchain-ollama 1.1.0 + Ollama `qwen2.5:0.5b`)
> ```
> before A
> before B
> [timing] 1806ms
> after  B
> after  A
> HumanMessage | 내 메일은 [REDACTED_EMAIL] 이야. 내 메일 뭐야?
> AIMessage    | 안녕하세요, [REDACTED_EMAIL]...
>
> [block] LLM 호출 안 함
> 주민번호는 처리할 수 없습니다.
> ```
> - **리스트 앞쪽이 바깥**입니다. A → B → timing → 모델 → timing → B → A (Spring AI의 양파 구조와 같습니다)
> - `PIIMiddleware`는 메시지 **자체를 바꿔서** 대화 기록에도 `[REDACTED_EMAIL]`로 남았습니다. → 실습 3에서 말한 "메모리에 저장되기 전에 가린다"가 기본으로 됩니다.
> - 주의: 윈도우에서 `OLLAMA_HOST` 환경변수 때문에 `ConnectError: [WinError 10049]`가 났습니다. `base_url="http://localhost:11434"`를 직접 주니 해결됐습니다.

### 차이점 정리

| | Spring AI Advisor | LangChain 미들웨어 |
|---|---|---|
| 붙이는 대상 | `ChatClient` (단순 호출에도) | 주로 `create_agent` (에이전트) |
| 순서 | `getOrder()` 숫자 | 리스트 순서 |
| 요청 수정 | `request.mutate().prompt(...).build()` (불변 객체를 새로 만듦) | `request.override(...)` 또는 state 업데이트를 반환 |
| 스트리밍 | `StreamAdvisor` 따로 (또는 `BaseAdvisor`) | 같은 미들웨어로 동작 |
| 내장 기능 | 로깅, 메모리, RAG, SafeGuard 정도 | 재시도, 폴백, 호출 제한, 사람 승인, 요약, PII 등 많음 |
| 문법 | 인터페이스 구현 | 데코레이터 함수 또는 클래스 |

> 결국 둘 다 **"모델 호출을 감싸는 함수 체인"**입니다. 하나를 이해하면 다른 쪽도 금방 읽힙니다.
> 웹으로 치면 Servlet Filter ↔ Django/Express 미들웨어 관계와 같습니다.

---

## 11. 체크리스트

- [ ] 실습 1: `SimpleLoggerAdvisor`로 메모리/RAG/도구 요청 들여다보기
- [ ] 실습 2: `TimingAdvisor` (시간, 토큰)
- [ ] 실습 3: `MaskingAdvisor` (`BaseAdvisor`, 프롬프트 수정)
- [ ] 실습 4: 순서와 context
- [ ] 실습 5: `SafeGuardAdvisor`, `BlockAdvisor` (단락)
- [ ] 실습 6: 스트리밍 지원, `defaultAdvisors`

## 12. 내가 부딪힌 것

### 12-1. `SimpleLoggerAdvisor`의 response 읽기: `thinking`이 토큰을 먹는다

`/advisor/log`(Ollama `gemma4:e4b`)의 response 로그가 길게 나왔습니다. 구조는 이렇습니다.

```
ChatResponse
├── metadata          ← id, model, rateLimit, usage(입력/출력/전체 토큰)
├── result            ← results[0]과 같은 것 (getResult() 편의 getter라 JSON에 두 번 찍힘)
└── results [ ]       ← Generation 목록 (모델이 답을 여러 개 만들 수 있어서 목록)
     └── Generation
          ├── metadata   ← finishReason(stop=스스로 끝냄, length=길이 제한으로 잘림), contentFilters
          └── output     ← AssistantMessage
               ├── text       ← .content()가 돌려주는 것
               ├── metadata.thinking  ← 답하기 전 "생각" (영어)
               ├── toolCalls  ← 06장 도구 호출 요청
               └── media
```

| 용어 | 설명 |
|---|---|
| **`finishReason`** | 모델이 답을 끝낸 이유. `stop`(스스로 끝냄), `length`(최대 토큰에 걸려 잘림), 도구 호출 등 |
| **rate limit** | API 요청 한도. 유료 API는 남은 요청/토큰 수를 알려 줍니다. 로컬 Ollama는 한도가 없어 모두 0 |
| **thinking** (추론 모드) | 답하기 전에 모델이 **혼자 생각을 정리**하는 기능. `ollama show`의 Capabilities에 `thinking`이 있고 gemma4는 **기본 켜짐**. 생각도 **출력 토큰**으로 셉니다. |

**thinking 켜기/끄기 비교** (같은 질문 "스프링 AI를 한 문장으로 설명해줘", 2026-11-11 직접 측정)

| | 출력 토큰 | thinking 길이 | 답 길이 |
|---|---|---|---|
| 켬 (기본) | **390** | 1127자 | 107자 |
| 끔 (`disableThinking()`) | **50** | 0 | 92자 |

- 답 길이는 비슷한데 **출력 토큰이 약 8배**. 토큰 대부분이 생각입니다. (처음 로그에서는 출력 676토큰이었습니다)
- 시간: 끈 쪽은 **1.4초**. 켠 쪽은 이번 측정에서 수 분이 걸렸는데, 앱이 같은 Ollama를 동시에 쓰고 있어서 정확한 값은 아닙니다. 그래도 생각하는 만큼 느려지는 건 분명합니다.
- thinking을 보면 **왜 그렇게 답했는지** 알 수 있습니다. 이번엔 "한 문장 + 쉬운 보충 설명도 붙이자"고 스스로 정해서 "한 문장으로"를 어겼습니다.

끄는 방법 (2.0.2 API 확인):

```java
// AiClientConfig
@Bean
public ChatClient ollamaChatClient(OllamaChatModel m) {
    return ChatClient.builder(m)
            .defaultSystem("항상 한국말로 답해")
            .defaultOptions(OllamaChatOptions.builder().disableThinking())
            .build();
}
```

- `thinkLow()`, `thinkMedium()`, `thinkHigh()`도 있습니다. (모델이 지원하는 경우)
- 설정 키 `spring.ai.ollama.chat.think`도 있습니다. (`chat.options.think-option`은 deprecated) 값 형식은 아직 확인하지 못했습니다.

---

← 이전: [[Spring AI 08 RAG]] | → 다음: [[Spring AI 10 MCP]] | 목차: [[Spring AI 학습 로드맵]]
