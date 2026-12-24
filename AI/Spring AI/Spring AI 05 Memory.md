# Spring AI 05 Memory: 이전 대화 기억하기

> 패키지: `com.brunosong.springai.memory`
> 버전: Spring Boot 4.1.2 / Spring AI 2.0.2 (메모리 기능은 이미 포함됨, 의존성 추가 불필요)
> 모델: Gemini 또는 Ollama (어느 쪽이든 상관없음)
> 아키텍처: 헥사고날 **미적용**
> 선행: [[Spring AI 04 Streaming]], 특히 [[Spring AI 02 Prompt]]의 "AI는 아무것도 기억하지 못한다"
> 상태: **진행 중** (실습 전 가이드. 실습을 마치면 결과와 겪은 문제를 채웁니다)

---

## 이 장에서 배우는 것

1. AI가 정말로 아무것도 기억하지 못한다는 것을 **직접 확인**하기
2. 대화 이력을 **직접** 저장해서 넣어 보기 (원리 이해)
3. Spring AI의 `ChatMemory` + `MessageChatMemoryAdvisor`로 **자동으로** 기억하게 하기
4. **대화 ID**로 사용자/대화방을 구분하기
5. 기억할 메시지 수 제한(**윈도우**)과 그 이유
6. 기억이 쌓일수록 **토큰 비용**이 늘어나는 것 확인하기

---

## 용어 정리

| 용어                               | 설명                                                                                              |
| -------------------------------- | ----------------------------------------------------------------------------------------------- |
| **무상태** (Stateless)              | 이전 요청을 기억하지 않는 성질. LLM API는 무상태입니다. 매 요청이 처음 보는 대화입니다.                                              |
| **대화 이력** (Chat History)         | 지금까지 주고받은 메시지 목록. 이걸 매번 다시 보내야 AI가 "기억하는" 것처럼 보입니다.                                              |
| **ChatMemory**                   | 대화 이력을 **저장하고 꺼내는** Spring AI 인터페이스. `add(대화ID, 메시지)`, `get(대화ID)`, `clear(대화ID)`               |
| **ChatMemoryRepository**         | 대화 이력을 **실제로 어디에 저장할지** 담당하는 인터페이스. 메모리, JDBC, Redis 등 구현체가 있습니다.                                 |
| **InMemoryChatMemoryRepository** | 자바 메모리(`Map`)에 저장하는 구현체. 기본값. **앱을 재시작하면 사라집니다.**                                                |
| **MessageWindowChatMemory**      | 최근 N개 메시지만 기억하는 `ChatMemory` 구현체. 기본 N = **20개**. 넘치면 오래된 것부터 버립니다.                              |
| **윈도우** (Window)                 | "최근 몇 개만 본다"는 범위. 창문으로 일부만 보이는 것에 비유한 말입니다.                                                      |
| **Advisor**                      | ChatClient의 요청/응답 **중간에 끼어들어** 내용을 가공하는 부품. 스프링 AOP의 Around 어드바이스와 비슷합니다. (→ 09 Advisor 장에서 자세히) |
| **MessageChatMemoryAdvisor**     | 요청 전에 이력을 꺼내 메시지 목록에 **끼워 넣고**, 응답 후에 새 대화를 **저장**하는 Advisor                                    |
| **대화 ID** (Conversation ID)      | 어느 대화의 이력인지 구분하는 키. 사용자 ID나 채팅방 ID를 씁니다. `ChatMemory.CONVERSATION_ID`                            |
| **컨텍스트 윈도우** (Context Window)    | 모델이 **한 번에 읽을 수 있는 최대 토큰 수**. 이력이 이걸 넘으면 요청이 실패하거나 잘립니다.                                         |
| **`mutate()`**                   | 기존 ChatClient의 설정을 복사한 Builder를 돌려줍니다. 원본은 그대로 두고 설정을 덧붙인 새 ChatClient를 만들 때 씁니다.                 |

---

## 1. 왜 필요한가?

[[Spring AI 02 Prompt]]에서 배운 것을 다시 떠올립니다.

> AI는 아무것도 기억하지 못합니다. 기억하는 것처럼 보이는 건 **매번 지금까지의 대화 전체를 다시 보내기 때문**입니다.

```
요청 1: [user] 내 이름은 철수야            → "안녕하세요 철수님!"
요청 2: [user] 내 이름이 뭐야?             → "죄송하지만 이름을 알 수 없어요"

기억하게 하려면 요청 2를 이렇게 보내야 한다:
요청 2: [user]      내 이름은 철수야       ← 이전 대화 (저장해 둔 것)
        [assistant] 안녕하세요 철수님!     ← 이전 대화 (저장해 둔 것)
        [user]      내 이름이 뭐야?        ← 이번 질문
        → "철수님이요!"
```

이 장은 이 "저장해 두고 다시 넣기"를 **직접** 해 보고, 그다음 Spring AI에게 **맡기는** 과정입니다.

---

## 2. 실습 1: AI가 기억 못 하는 것 확인하기

```java
package com.brunosong.springai.memory;

@RestController
@RequestMapping("/memory")
public class MemoryController {

    private final ChatClient gemini;

    public MemoryController(@Qualifier("geminiChatClient") ChatClient gemini) {
        this.gemini = gemini;
    }

    @GetMapping("/none")
    public String none(@RequestParam String q) {
        return gemini.prompt().user(q).call().content();
    }
}
```

```
1) /memory/none?q=내 이름은 철수야
2) /memory/none?q=내 이름이 뭐야?
```

→ 2번에서 이름을 모른다고 답하면 성공입니다. (실패를 확인하는 실습)

---

## 3. 실습 2: 직접 기억시키기 (원리 이해)

Spring AI 기능을 쓰기 전에, **손으로** 이력을 저장하고 넣어 봅니다.

```java
private final List<Message> history = new ArrayList<>();   // 주의: 학습용. 아래 주의 참고

@GetMapping("/manual")
public String manual(@RequestParam String q) {
    String answer = gemini.prompt()
            .messages(history)     // ① 지금까지의 대화를 먼저 넣고
            .user(q)               // ② 이번 질문
            .call()
            .content();

    history.add(new UserMessage(q));             // ③ 이번 질문 저장
    history.add(new AssistantMessage(answer));   // ④ AI 답 저장
    return answer;
}

@GetMapping("/manual/history")
public List<String> manualHistory() {
    return history.stream()
            .map(m -> m.getMessageType() + ": " + m.getText())
            .toList();
}
```

```
1) /memory/manual?q=내 이름은 철수야
2) /memory/manual?q=내 이름이 뭐야?          → 이번엔 기억한다!
3) /memory/manual/history                   → 저장된 이력 확인
```

### 포인트
- [[Spring AI 02 Prompt]]의 `.messages()`가 여기서 진짜 쓰입니다. 그때는 **가짜** 이력(Few-shot), 지금은 **진짜** 이력입니다.
- 원리는 이게 전부입니다. Spring AI의 메모리 기능은 이 ①~④를 자동으로 해 주는 것뿐입니다.

### 이 코드의 문제점 (일부러 남겨 둔 것)
| 문제                    | 설명                                            |
| --------------------- | --------------------------------------------- |
| **모든 사용자가 이력 하나를 공유** | 철수가 이름을 말하면, 영희가 "내 이름이 뭐야?"라고 해도 "철수"라고 답합니다. |
| **스레드 안전하지 않음**       | `ArrayList`를 여러 요청이 동시에 수정하면 깨질 수 있습니다.         |
| **무한히 쌓임**            | 대화가 길어지면 토큰 비용이 계속 늘고, 결국 컨텍스트 윈도우를 넘습니다.      |
| **재시작하면 사라짐**         | 메모리에만 있습니다.                                     |

→ 실습 3~5에서 Spring AI 기능으로 하나씩 해결합니다.

---

## 4. 실습 3: ChatMemory + Advisor로 자동 기억
### 4-1. 준비물: `ChatMemory` 빈은 이미 있다

Spring AI 2.0.2의 자동 구성(`ChatMemoryAutoConfiguration`) 소스를 보면 이렇게 되어 있습니다.

```java
@Bean @ConditionalOnMissingBean
ChatMemoryRepository chatMemoryRepository() {
    return new InMemoryChatMemoryRepository();          // 메모리에 저장
}

@Bean @ConditionalOnMissingBean
ChatMemory chatMemory(ChatMemoryRepository chatMemoryRepository) {
    return MessageWindowChatMemory.builder()            // 최근 20개만 기억
            .chatMemoryRepository(chatMemoryRepository)
            .build();
}
```

→ 아무 설정 없이 `ChatMemory`를 **주입받기만 하면** 됩니다.

### 4-2. 코드

```java
private final ChatClient gemini;
private final ChatClient memoryClient;
private final ChatMemory chatMemory;

public MemoryController(@Qualifier("geminiChatClient") ChatClient gemini,
                        ChatMemory chatMemory) {
    this.gemini = gemini;
    this.chatMemory = chatMemory;
    this.memoryClient = gemini.mutate()                                   // 기존 설정 복사
            .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
            .build();
}

@GetMapping("/chat")
public String chat(@RequestParam String id, @RequestParam String q) {
    return memoryClient.prompt()
            .user(q)
            .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, id))       // 어느 대화인지 알려 줌
            .call()
            .content();
}
```

- import
  - `org.springframework.ai.chat.memory.ChatMemory`
  - `org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor`

### 4-3. 실행

```
1) /memory/chat?id=chulsoo&q=내 이름은 철수야
2) /memory/chat?id=younghee&q=내 이름은 영희야
3) /memory/chat?id=chulsoo&q=내 이름이 뭐야?      → 철수
4) /memory/chat?id=younghee&q=내 이름이 뭐야?     → 영희
```

→ 대화 ID별로 이력이 **따로** 저장됩니다. 실습 2의 "모든 사용자가 공유" 문제가 해결됐습니다.

### 4-4. 내부 동작 (2.0.2 `MessageChatMemoryAdvisor` 소스 기준)

```
memoryClient.prompt().user("내 이름이 뭐야?").advisors(id=chulsoo).call()
        │
        ▼ before() ─ 요청 전
   ① chatMemory.get("chulsoo")로 이전 이력을 꺼냄
   ② [이전 이력] + [이번 요청 메시지]로 메시지 목록을 다시 만듦
   ③ system 메시지가 있으면 맨 앞으로 옮김
   ④ 이번 user 메시지를 chatMemory에 저장
        │
        ▼ AI 호출
        │
        ▼ after() ─ 응답 후
   ⑤ AI의 답(assistant 메시지)을 chatMemory에 저장
```

실습 2에서 손으로 한 ①~④와 같은 일입니다.

### 4-5. `mutate()`란? 그리고 왜 쓰나

#### 한 줄 정의
`mutate()`는 **기존 ChatClient를 복사해서, 거기에 설정을 덧붙인 새 ChatClient를 만드는 것**입니다. **원본은 전혀 바뀌지 않습니다.**

#### 비유
지금 쓰는 엑셀 양식을 **"다른 이름으로 저장"**한 뒤, 사본에만 칸을 하나 더 추가하는 것과 같습니다.
원본 양식을 쓰던 사람들은 아무 영향을 받지 않습니다.

#### 코드로 보면

```java
// 원본: AiClientConfig에서 만든 공용 빈
//   gemini = 모델(Gemini) + defaultSystem("항상 한국말로 답해") + defaultOptions(temperature 0.0)

ChatClient memoryClient = gemini.mutate()         // ① 원본 설정을 그대로 복사한 Builder
        .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())  // ② 사본에만 추가
        .build();                                 // ③ 새 ChatClient 완성
```

```
gemini (원본)          : 모델 + 한국말 system + temperature 0.0
memoryClient (사본)    : 모델 + 한국말 system + temperature 0.0 + 메모리 Advisor
```

#### 소스로 확인 (Spring AI 2.0.2 `DefaultChatClient.mutate()`, 일부 생략)

```java
public Builder mutate() {
    DefaultChatClientBuilder builder = (DefaultChatClientBuilder) ChatClient
        .builder(this.chatModel, ...)                 // 같은 모델로 "새" Builder를 만들고
        .defaultTemplateRenderer(this.templateRenderer)
        .defaultTools(...)                            // 원본의 Tool 복사
        .defaultToolContext(this.toolContext);

    if (!CollectionUtils.isEmpty(this.advisors)) {
        builder.defaultAdvisors(a -> a.advisors(this.advisors).params(this.advisorParams)); // Advisor 복사
    }
    if (StringUtils.hasText(this.systemText)) {
        builder.defaultSystem(s -> s.text(text).params(this.systemParams)...);              // system 복사
    }
    if (this.optionsCustomizer != null) {
        builder.defaultOptions(this.optionsCustomizer);                                    // 옵션 복사
    }
    builder.addMessages(this.messages);
    return builder;
}
```

- **새 Builder**를 만들어서 원본의 설정을 하나씩 옮겨 담습니다.
- 원본 객체를 수정하는 코드는 **없습니다.** 그래서 원본은 안전합니다.

#### 왜 이 장에서 썼나

- `gemini` 빈은 basic, prompt, structured 같은 **다른 장의 컨트롤러들도 같이 씁니다.**
- 여기에 메모리 Advisor를 직접 붙이면 그 엔드포인트들까지 모두 **대화 ID를 요구**하게 됩니다.
  → 대화 ID 없이 호출하면 `conversationId cannot be null` 에러
- 그래서 원본은 두고 **이 장 전용 사본**을 만들었습니다.

#### `ChatClient.builder()`와 비교

| | 시작점 | 결과 |
|---|---|---|
| `ChatClient.builder(model)` | **빈 상태**에서 시작 | `defaultSystem`, `defaultOptions` 등을 처음부터 다시 넣어야 함 |
| `gemini.mutate()` | 기존 **설정 그대로** 시작 | 바꿀 것만 덧붙이면 됨 |

#### 이름의 뜻
**mutate**는 영어로 "변형하다, 돌연변이를 일으키다"라는 뜻입니다. "원본을 바탕으로 조금 바꾼 새 개체를 만든다"는 의미로 붙인 이름입니다.
스프링의 `WebClient.mutate()`, `RestClient.mutate()`도 같은 뜻으로 쓰입니다.

#### 용어
| 용어 | 설명 |
|---|---|
| **mutate** | 원본 설정을 복사한 Builder를 돌려주는 메서드. 원본은 그대로 두고 변형된 사본을 만듭니다. |
| **Builder** | 객체를 단계적으로 설정하다가 `build()`로 완성하는 패턴. `ChatClient.Builder`가 그것입니다. |
| **사본 방식** | `ChatClient`에는 이미 만든 객체의 기본 설정을 바꾸는 메서드가 없습니다. 설정을 바꾸고 싶으면 원본을 고치지 않고 `mutate()`로 **새로 만듭니다.** |

---

## 5. 실습 4: 저장된 이력 보기 / 지우기

```java
@GetMapping("/history")
public List<String> history(@RequestParam String id) {
    return chatMemory.get(id).stream()
            .map(m -> m.getMessageType() + ": " + m.getText())
            .toList();
}

@DeleteMapping("/history")
public void clear(@RequestParam String id) {
    chatMemory.clear(id);
}
```

```
GET    /memory/history?id=chulsoo
DELETE /memory/history?id=chulsoo        (curl -X DELETE "http://localhost:8080/memory/history?id=chulsoo")
```

### 실험해 보기
- 저장된 이력에 **system 메시지가 있는지** 확인합니다. (`defaultSystem`의 "항상 한국말로 답해"가 저장될까요?)
  → 소스를 보면 Advisor는 **user 메시지와 assistant 메시지만** 저장합니다. system은 매 요청마다 새로 붙습니다.
- `clear` 후에 "내 이름이 뭐야?"를 물어서 정말 잊었는지 확인합니다. ("새 대화 시작" 버튼이 이것입니다)

---

## 6. 실습 5: 윈도우 크기 줄여 보기

기본은 최근 **20개** 메시지입니다. 일부러 작게 줄여서 "잊어버리는" 모습을 봅니다.

`common/config`에 `ChatMemory` 빈을 직접 만듭니다. 그러면 자동 구성(`@ConditionalOnMissingBean`)은 물러납니다.

```java
@Configuration
public class ChatMemoryConfig {

    @Bean
    public ChatMemory chatMemory(ChatMemoryRepository chatMemoryRepository) {
        return MessageWindowChatMemory.builder()
                .chatMemoryRepository(chatMemoryRepository)   // 자동 구성된 InMemory 저장소 재사용
                .maxMessages(4)                               // 최근 4개만 (user 2 + assistant 2)
                .build();
    }
}
```

```
1) /memory/chat?id=t&q=내 이름은 철수야
2) /memory/chat?id=t&q=나는 서울에 살아
3) /memory/chat?id=t&q=나는 개발자야
4) /memory/chat?id=t&q=내 이름이 뭐야?        → 잊어버렸을 것
5) /memory/history?id=t                       → 4개만 남아 있는지 확인
```

### 왜 제한하나?
| 이유           | 설명                                                    |
| ------------ | ----------------------------------------------------- |
| **비용**       | 이력 전체가 매번 **입력 토큰**으로 다시 나갑니다. 대화가 길수록 한 번 묻는 값이 비싸집니다. |
| **컨텍스트 윈도우** | 모델이 한 번에 읽을 수 있는 양에 한계가 있습니다. 넘으면 실패합니다.                 |
| **속도**       | 입력이 길수록 응답이 느려집니다.                                     |

> 소스 주석에 따르면 `MessageWindowChatMemory`는 메시지를 버릴 때 **system 메시지는 남기고** 나머지(user, assistant)부터 버립니다.

---

## 7. 실습 6: 기억이 쌓일수록 토큰이 늘어나는 것 보기

[[Spring AI 01 Basic]]의 Usage 로그를 메모리 엔드포인트에 붙입니다.

```java
@GetMapping("/chat/usage")
public String chatWithUsage(@RequestParam String id, @RequestParam String q) {
    ChatResponse res = memoryClient.prompt()
            .user(q)
            .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, id))
            .call()
            .chatResponse();

    Usage usage = res.getMetadata().getUsage();
    log.info("[{}] 입력 토큰: {}, 출력 토큰: {}", id, usage.getPromptTokens(), usage.getCompletionTokens());
    return res.getResult().getOutput().getText();
}
```

### 실험해 보기
- 같은 대화 ID로 5번 연속 질문하면서 **입력 토큰**이 어떻게 늘어나는지 기록합니다.
- 실습 5의 윈도우를 켠 상태와 끈 상태를 비교합니다. 윈도우가 있으면 어느 시점부터 입력 토큰이 더 늘지 않습니다.

| 회차 | 입력 토큰 (윈도우 없음) | 입력 토큰 (윈도우 4) |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

---

## 8. (보너스) 재시작하면?

- 앱을 재시작하고 `/memory/history?id=chulsoo`를 호출해 봅니다. → **비어 있습니다.** `InMemoryChatMemoryRepository`는 자바 메모리에 저장하기 때문입니다.
- 영구 저장이 필요하면 저장소만 바꾸면 됩니다. Spring AI 2.0.2 BOM에 들어 있는 저장소 스타터:

| 스타터                                                        | 저장 위치                     |
| ---------------------------------------------------------- | ------------------------- |
| `spring-ai-starter-model-chat-memory-repository-jdbc`      | RDB (MySQL, PostgreSQL 등) |
| `spring-ai-starter-model-chat-memory-repository-redis`     | Redis                     |
| `spring-ai-starter-model-chat-memory-repository-mongodb`   | MongoDB                   |
| `spring-ai-starter-model-chat-memory-repository-cassandra` | Cassandra                 |
| `spring-ai-starter-model-chat-memory-repository-neo`       | Neo4j                     |

- `ChatMemory`(무엇을 기억할지)와 `ChatMemoryRepository`(어디에 저장할지)가 **분리**되어 있어서, 저장소만 바꿔도 컨트롤러 코드는 그대로입니다. (헥사고날의 포트/어댑터와 같은 발상)

---

## 9. 자주 하는 실수
| 증상 | 원인 / 해결 |
|---|---|
| `conversationId cannot be null` 에러 | 2.0.2에서는 대화 ID가 **필수**입니다. `.advisors(a -> a.param(ChatMemory.CONVERSATION_ID, id))`를 빠뜨렸습니다. |
| 다른 장의 엔드포인트까지 에러가 남 | 공용 `geminiChatClient` 빈에 메모리 Advisor를 붙였습니다. → `mutate()`로 전용 ChatClient를 만듭니다. |
| 다른 사용자의 이름을 기억함 | 모든 요청에 같은 대화 ID를 썼습니다. (실습 2의 문제와 같습니다) |
| 재시작하면 기억이 사라짐 | `InMemoryChatMemoryRepository`라서 정상입니다. 영구 저장이 필요하면 JDBC/Redis 저장소 |
| 대화가 길어질수록 느리고 비쌈 | 이력이 매번 입력 토큰으로 나갑니다. → 윈도우 크기 조정 |
| `ChatMemory` 빈을 만들었는데 적용 안 됨 | Advisor를 만들 때 넘긴 `ChatMemory`가 내가 만든 빈인지 확인합니다. (생성자 주입이면 자동으로 내 빈이 들어옵니다) |

---

## 10. 확인 문제
1. AI가 이전 대화를 "기억하는" 것처럼 보이는 원리는?
2. `ChatMemory`와 `ChatMemoryRepository`의 역할 차이는?
3. 대화 ID는 왜 필요한가요?
4. `MessageChatMemoryAdvisor`가 요청 전(`before`)과 응답 후(`after`)에 각각 하는 일은?
5. 기억할 메시지 수를 제한하는 이유 세 가지는?
6. 공용 ChatClient 대신 `mutate()`로 전용 ChatClient를 만든 이유는?

<details>
<summary>정답 보기</summary>

1. 저장해 둔 이전 대화를 매 요청마다 메시지 목록에 다시 넣어 보내기 때문입니다. AI 자체는 무상태입니다.
2. `ChatMemory`는 무엇을 기억할지(정책: 최근 N개 등)를 정하고, `ChatMemoryRepository`는 어디에 저장할지(메모리, DB 등)를 담당합니다.
3. 사용자나 대화방마다 이력을 따로 저장하고 꺼내기 위해서입니다. 없으면 모든 사용자가 한 이력을 공유합니다.
4. 요청 전에는 이력을 꺼내 메시지 목록 앞에 넣고 이번 user 메시지를 저장합니다. 응답 후에는 AI의 답을 저장합니다.
5. 비용(입력 토큰 증가), 컨텍스트 윈도우 한계, 응답 속도
6. 공용 빈에 붙이면 메모리가 필요 없는 다른 엔드포인트까지 대화 ID를 요구하게 되기 때문입니다. `mutate()`는 원본 설정을 복사해서 이 장 전용 ChatClient를 만듭니다.

</details>

---

## 11. 실습 체크리스트

- [x] 실습 1: 기억 못 하는 것 확인
- [x] 실습 2: `List<Message>`로 직접 기억시키기
- [x] 실습 3: `ChatMemory` + `MessageChatMemoryAdvisor` + 대화 ID
- [ ] 실습 4: 이력 조회 / 삭제
- [ ] 실습 5: `maxMessages(4)`로 윈도우 줄이기
- [ ] 실습 6: 회차별 입력 토큰 기록
- [ ] 보너스: 재시작 후 이력 확인

## 12. 내가 부딪힌 것

### Gemini 호출이 응답 없이 계속 도는 문제 (2026-11-09)

- **증상**: `/memory/none`을 호출하면 브라우저가 계속 로딩만 하고 응답이 없습니다. 에러도 안 납니다.
- **원인 찾기**: 앱을 빼고 curl로 Gemini API를 직접 호출해서 나눠 봤습니다.

| 확인 | 결과 |
|---|---|
| 네트워크 연결 | 성공, 0.2초 |
| API 키 (모델 목록 조회) | 정상, `gemini-3.8-flash`도 목록에 있음 |
| `gemini-2.5-flash` | 실패. 404 "새 사용자는 더 이상 쓸 수 없음" |
| `gemini-3.5-flash` | 성공. 2.5초 만에 응답 |
| `gemini-3.7-flash`, `gemini-3.8-flash` | 실패. 45~90초 동안 **아무 응답 없음** (스트리밍도 첫 바이트조차 안 옴) |

- **결론**: 앱 코드 문제가 아니라, 내 무료 키에서 `gemini-3.8-flash`(3.7 포함)가 응답을 주지 않았습니다. 구글 쪽 원인이라 정확한 이유는 알 수 없습니다.
- **해결**: `application-local.yaml`의 모델을 `gemini-3.5-flash`로 바꿨습니다.
- **교훈**
  - "계속 돈다"는 증상은 에러가 없어서 원인 찾기가 어렵습니다. **앱을 빼고 API를 직접 호출**하면 앱 문제인지 외부 문제인지 바로 나뉩니다.
  - 모델 목록에 있다고 해서 **내 키로 정상 동작한다는 보장은 없습니다.**
  - 무료 모델은 자주 바뀝니다. 문서의 `gemini-2.5-flash`는 이제 새 사용자에게 막혔습니다.

#### 직접 확인할 때 쓴 명령 (키는 `$KEY`에 넣고)
```bash
# 모델 목록
curl -H "x-goog-api-key: $KEY" "https://generativelanguage.googleapis.com/v1beta/models?pageSize=100"

# 특정 모델로 한 번 호출 (-m 45: 45초 넘으면 포기)
curl -m 45 -H "x-goog-api-key: $KEY" -H "Content-Type: application/json"   "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash:generateContent"   -d '{"contents":[{"parts":[{"text":"hi"}]}]}'
```

---

← 이전: [[Spring AI 04 Streaming]] | → 다음: [[Spring AI 06 Tool Calling]] | 목차: [[Spring AI 학습 로드맵]]
