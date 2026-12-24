# Spring AI 01 Basic: 처음 AI에게 말 걸기

> 패키지: `com.brunosong.springai.basic`
> 버전: Spring Boot 4.1.2 / Spring AI 2.0.2
> 모델: Gemini(`gemini-3.5-flash-lite`), Ollama(`gemma4:e4b`). 모델 이름은 `application-local.yaml`에서 바꿉니다
> 아키텍처: 헥사고날 **미적용** (구조보다 Spring AI 자체에 집중하려고 컨트롤러에서 바로 호출)
> 선행: [[Spring AI 00 프로젝트 세팅]]
> 호출: `http/01-basic.http` (앱 포트 `9080`)

---

## 이 장에서 배우는 것

1. Spring AI가 무엇이고 왜 쓰는지
2. `ChatModel`과 `ChatClient`의 차이
3. 질문 한 번이 **어떤 데이터로 바뀌어** 모델까지 갔다 오는지 (실제 JSON으로)
4. `system` 메시지로 AI의 역할 정하기
5. `temperature`로 답의 성격 바꾸기
6. 응답에서 토큰 사용량 꺼내 보기
7. 공통 설정을 `defaultXxx`로 미리 넣기, 요청에서 다시 쓰면 **교체**된다는 것

---

## 용어 정리

| 용어 | 설명 | 예시 |
|---|---|---|
| **LLM** | 많은 글을 학습해서 **다음에 올 말(토큰)을 예측**하는 AI | Gemini, gemma4 |
| **모델** | 학습이 끝난 AI 그 자체. 이름으로 구분합니다 | `gemini-3.5-flash-lite`, `gemma4:e4b` |
| **추상화** | 여러 구현의 공통점만 뽑아 하나의 인터페이스로 감싸는 것 | JDBC, Spring AI |
| **프롬프트** | AI에게 보내는 입력 전체. 메시지 목록 + 옵션 | 아래 2단계 JSON 전체 |
| **메시지 / 역할** | 프롬프트를 이루는 한 덩어리. "누가 한 말인지"(role)가 붙습니다 | `{role: "user", content: "안녕"}` |
| **system 메시지** | AI의 역할, 규칙, 말투를 정하는 지시. 화면에는 안 보이는 "무대 뒤 지시서" | `항상 한국말로 답해` |
| **user 메시지** | 사용자의 질문 | `안녕` |
| **assistant 메시지** | AI의 답 | `안녕하세요! 😊 ...` |
| **ChatModel** | 모델 서버와 실제로 HTTP 통신하는 저수준 인터페이스 | `OllamaChatModel` |
| **ChatClient** | ChatModel을 감싸 `a().b().c()` 식으로 쓰게 해 주는 고수준 API | `ollama.prompt().user(q).call()` |
| **동기 호출** `call()` | 답이 **다 만들어질 때까지 기다렸다가** 한 번에 받습니다 | 이 장 |
| **스트리밍** `stream()` | 답이 만들어지는 대로 **조금씩** 받습니다 | 04장 |
| **토큰** | 모델이 글을 처리하는 단위. 대략 단어 조각 | 이 장 실습 4 |
| **입력 / 출력 토큰** | 보낸 프롬프트의 토큰 수 / 모델이 만든 답의 토큰 수 | `24` / `16` |
| **temperature** | 답의 **무작위성**. 0이면 매번 거의 같고, 높으면 다양합니다 | `0.0`, `1.5` |
| **Usage** | 토큰 사용량을 담는 Spring AI 객체 | `getPromptTokens()` |
| **429** | 사용량 제한을 넘었을 때 오는 HTTP 상태 코드 (Too Many Requests) | Gemini 무료 키 |
| **`@Slf4j`** | Lombok. 클래스에 `log` 필드를 만들어 줍니다 | `log.info(...)` |

---

## 1. Spring AI란?

### 한 줄 정의

**Spring AI** = 회사마다 다른 AI 모델 API를 **하나의 자바 인터페이스로 감싸 주는** 라이브러리입니다.

### 왜 필요한가: 모델마다 API가 다르다

"안녕"이라는 같은 질문도 모델마다 보내는 모양이 다릅니다.

| | Ollama (내 PC) | Gemini (구글) |
|---|---|---|
| 주소 | `POST http://localhost:11434/api/chat` | `POST https://generativelanguage.googleapis.com/...:generateContent` |
| 인증 | 없음 | API 키 |
| 질문 넣는 곳 | `messages: [{role: "user", content: "안녕"}]` | `contents: [{role: "user", parts: [{text: "안녕"}]}]` |
| system 넣는 곳 | `messages` 안에 `role: "system"` | 따로 `systemInstruction` |
| 토큰 수가 오는 곳 | `prompt_eval_count`, `eval_count` | `usageMetadata.promptTokenCount` ... |

Spring AI가 없으면 모델을 바꿀 때마다 요청 JSON 만들기, 응답 파싱을 다시 짜야 합니다.

### 이미 아는 것과 비교

| 익숙한 것         | 감싸는 대상                             | 내 코드가 쓰는 것                        |
| ------------- | ---------------------------------- | --------------------------------- |
| JDBC          | MySQL, PostgreSQL, Oracle ...      | `Connection`, `PreparedStatement` |
| Spring Data   | JPA, MongoDB, Redis ...            | `Repository`                      |
| **Spring AI** | Gemini, Ollama, OpenAI, Claude ... | **`ChatClient`**                  |

```mermaid
flowchart TD
    C["내 코드<br><small>gemini.prompt().user(q).call()</small>"] --> A["Spring AI<br><small>ChatClient → ChatModel</small>"]
    A --> G["GoogleGenAiChatModel"]
    A --> O["OllamaChatModel"]
    G --> GA["Gemini API<br><small>구글 서버</small>"]
    O --> OA["Ollama 서버<br><small>내 PC localhost:11434</small>"]

    classDef model fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    class GA,OA model
    class C,A,G,O code
```

초록 상자는 코드, 파란 상자는 모델입니다. 이 장의 두 엔드포인트는 **코드 모양이 같고** 뒤의 모델만 다릅니다.

---

## 2. 핵심 개념

### 2-1. ChatModel과 ChatClient

|        | `ChatModel`                                                       | `ChatClient` (주로 씀)                   |
| ------ | ----------------------------------------------------------------- | ---------------------------------------- |
| 하는 일   | 모델 서버와 실제 HTTP 통신                                                 | ChatModel을 감싸서 편하게 부르게 해 줌               |
| 비유     | `HttpURLConnection`                                               | `RestClient`                             |
| 누가 만드나 | 스타터를 넣으면 Spring Boot가 빈으로 만듭니다 (`application.yaml`에서 키, 모델 이름을 읽음) | 우리가 `ChatClient.builder(chatModel)`로 만듭니다 |
| 이 강좌에서 | 거의 직접 안 씁니다                                                        | **거의 모든 실습에서 씁니다**                        |

### 2-2. Message: 역할이 붙은 말 한 덩어리

AI와의 대화는 **역할이 붙은 메시지들의 목록**입니다. 모델은 이 목록 전체를 읽고 다음에 올 assistant 메시지를 만듭니다.

| 역할 | 누가 한 말 | 예시 |
|---|---|---|
| `system` | 개발자가 정한 규칙. 사용자에게 안 보입니다 | `항상 한국말로 답해` |
| `user` | 사용자 | `안녕` |
| `assistant` | 모델 | `안녕하세요! 😊 무슨 일로 오셨나요?` |

```
[system]    항상 한국말로 답해          ← 코드가 넣음 (defaultSystem)
[user]      안녕                        ← 요청 파라미터 q
[assistant] 안녕하세요! 😊 ...           ← 모델이 이걸 만든다
```

### 2-3. ChatOptions: 모델의 동작 설정

| 옵션 | 의미 | 예시 값 |
|---|---|---|
| `temperature` | 답의 무작위성 | `0.0` 일관됨 / `1.5` 다양함 |
| `maxTokens` | 답의 최대 길이(토큰) | `200` |
| `model` | 이번 요청만 다른 모델로 | `gemini-3.6-flash` |

### 2-4. ChatResponse: 응답 전체

`.content()`는 답 **텍스트만** 줍니다. `.chatResponse()`는 아래 **전체**를 줍니다.

```
ChatResponse
 ├─ getResult()                → Generation (답 1개)
 │    └─ getOutput()           → AssistantMessage
 │         ├─ getText()        → "안녕하세요! 😊 ..."
 │         └─ getMetadata()    → {thinking: "..."}  (생각하는 모델일 때)
 └─ getMetadata()              → ChatResponseMetadata
      └─ getUsage()            → Usage
           ├─ getPromptTokens()      → 24   (입력)
           ├─ getCompletionTokens()  → 16   (출력)
           └─ getTotalTokens()       → 40
```

숫자는 아래 3절에서 실제로 받은 값입니다.

---

## 3. 질문 한 번이 오가는 길: 실제 데이터로 따라가기

> [!important] 꼭 알고 가기: `ChatClient` 뒤에서는 결국 JSON이 오갑니다
> `prompt().user().call()`은 마법이 아닙니다. **메시지 목록을 JSON으로 만들어 HTTP로 보내고, 돌아온 JSON을 자바 객체로 바꾸는 일**입니다. 이걸 알면 system이 왜 토큰을 먹는지, 왜 요청마다 system을 다시 보내는지, 모델을 바꿔도 코드가 같은 이유를 다 설명할 수 있습니다.
>
> 읽고 나서 답할 수 있어야 하는 질문:
> 1. `GET /basic/ollama?q=안녕` 하나로 Ollama에 가는 `messages`에는 몇 개의 메시지가 들어 있나요? 각각 어디서 왔나요?
> 2. `Usage.getPromptTokens()`의 숫자는 Ollama 응답 JSON의 어느 칸에서 오나요?
> 3. `.call()`을 부르기 전까지는 왜 아무 통신도 일어나지 않나요?

```mermaid
sequenceDiagram
    participant U as 나 (.http)
    participant C as BasicController
    participant CC as ChatClient
    participant M as OllamaChatModel
    participant O as Ollama 서버

    U->>C: GET /basic/ollama?q=안녕
    C->>CC: prompt().user("안녕")
    Note over CC: 메시지 목록 조립만 한다<br/>[system: 항상 한국말로 답해]<br/>[user: 안녕]
    C->>CC: .call()
    CC->>M: Prompt(메시지 2개, 옵션)
    M->>O: POST /api/chat (JSON)
    O-->>M: 응답 JSON
    M-->>CC: ChatResponse
    C->>CC: .content()
    CC-->>C: "안녕하세요! 😊 ..."
    C-->>U: 200 OK, 글자만
```

예시: `GET /basic/ollama?q=안녕` (`AiClientConfig`에 `defaultSystem("항상 한국말로 답해")`가 있는 상태)

**0단계: 내가 보낸 HTTP 요청**

```http
GET http://localhost:9080/basic/ollama?q=안녕
```

**1단계: ChatClient가 메시지 목록을 조립합니다** (`prompt()` ~ `user()`)

| 순서 | 역할 | 내용 | 어디서 왔나 |
|---|---|---|---|
| 1 | system | `항상 한국말로 답해` | `AiClientConfig`의 `defaultSystem` |
| 2 | user | `안녕` | 요청 파라미터 `q` |

이 단계에서는 **아직 통신하지 않습니다.** 무엇을 보낼지 적어 두기만 합니다.

**2단계: `.call()`이 Ollama에 보내는 JSON** (`OllamaChatModel`이 만듭니다)

```json
{
  "model": "gemma4:e4b",
  "messages": [
    { "role": "system", "content": "항상 한국말로 답해" },
    { "role": "user",   "content": "안녕" }
  ],
  "stream": false
}
```

`model`은 `application-local.yaml`의 `spring.ai.ollama.chat.model`에서 왔습니다. 우리 코드에는 모델 이름이 없습니다.

**3단계: Ollama가 돌려준 JSON** (실제로 받은 값, 일부)

```json
{
  "model": "gemma4:e4b",
  "message": {
    "role": "assistant",
    "content": "안녕하세요! 😊 무슨 일로 오셨나요? 편하게 말씀해주세요!"
  },
  "done_reason": "stop",
  "prompt_eval_count": 24,
  "eval_count": 16,
  "total_duration": 412958400
}
```

**4단계: `OllamaChatModel`이 JSON을 `ChatResponse`로 옮겨 담습니다**

| Ollama JSON 칸 | → | Spring AI 객체 | 값 |
|---|---|---|---|
| `message.content` | → | `getResult().getOutput().getText()` | `안녕하세요! 😊 ...` |
| `message.thinking` (있을 때만) | → | `getResult().getOutput().getMetadata().get("thinking")` | 이 예에는 없음. 6-3에서 나옵니다 |
| `prompt_eval_count` | → | `getUsage().getPromptTokens()` | `24` |
| `eval_count` | → | `getUsage().getCompletionTokens()` | `16` |
| (둘을 더함) | → | `getUsage().getTotalTokens()` | `40` |

(2.0.2 `OllamaChatModel.getDefaultUsage()`가 `promptEvalCount`, `evalCount`로 `DefaultUsage`를 만듭니다)

**5단계: `.content()`가 글자만 꺼냅니다**

```
안녕하세요! 😊 무슨 일로 오셨나요? 편하게 말씀해주세요!
```

컨트롤러는 이 `String`을 그대로 돌려주고, 나는 응답 본문으로 받습니다.

### Gemini로 바꾸면 무엇이 달라지나

| 단계 | Ollama | Gemini |
|---|---|---|
| 1. 메시지 조립 | 같습니다 | 같습니다 |
| 2. 보내는 JSON | `messages: [...]` | `contents: [...]`, `systemInstruction` (모양이 다릅니다) |
| 3. 받는 JSON | `prompt_eval_count` | `usageMetadata` |
| 4. ChatResponse | **같은 모양** | **같은 모양** |
| 내 코드 | `ollama.prompt().user(q).call().content()` | `gemini.prompt().user(q).call().content()` |

2단계와 3단계가 달라도 **1단계와 4단계는 같습니다.** 이게 1절에서 말한 추상화입니다.

---

## 4. 실습 준비

### 4-1. 의존성 (`build.gradle`)

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.ai:spring-ai-starter-model-google-genai'
    implementation 'org.springframework.ai:spring-ai-starter-model-ollama'
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.ai:spring-ai-bom:2.0.2"
    }
}
```

| 줄 | 뜻 |
|---|---|
| `spring-ai-starter-model-google-genai` | Gemini용 `GoogleGenAiChatModel` 빈을 만들어 줍니다. Google AI Studio 무료 키로 됩니다 |
| `spring-ai-starter-model-ollama` | `OllamaChatModel` 빈을 만들어 줍니다 |
| `spring-ai-bom:2.0.2` | Spring AI 모듈들의 버전을 한 번에 맞춥니다. 그래서 위 두 줄에는 버전이 없습니다 |

- Spring Boot 4.x에는 Spring AI **2.x**, Boot 3.x에는 Spring AI 1.x를 씁니다.
- `vertex-ai-gemini` 스타터는 GCP 프로젝트와 결제 설정이 필요합니다. 헷갈리지 않게 주의합니다.

### 4-2. 설정 (`application.yaml` + `application-local.yaml`)

```yaml
spring:
  ai:
    google:
      genai:
        api-key: ${GEMINI_API_KEY}
        chat:
          model: gemini-3.5-flash-lite
    ollama:
      base-url: http://localhost:11434
      chat:
        model: gemma4:e4b
    chat:
      client:
        enabled: false     # 이유는 4-3
```

| 설정 | 3절의 어디에 쓰이나 |
|---|---|
| `ollama.base-url` | 2단계에서 JSON을 보내는 주소 |
| `ollama.chat.model` | 2단계 JSON의 `"model"` |
| `google.genai.api-key` | Gemini 요청의 인증 |

- API 키는 **코드나 커밋되는 파일에 쓰지 않습니다.** 환경변수나 `application-local.yaml`(`.gitignore`에 등록)에 둡니다.
- 주의: Spring AI 2.0부터 `chat.options.model`은 deprecated입니다. `chat.model`을 씁니다. 1.x 예제를 따라 할 때 자주 헷갈립니다.

### 4-3. 모델이 2개일 때 (`AiClientConfig`)

**문제**: 보통은 Spring AI가 `ChatClient.Builder`를 자동으로 만들어 줍니다. 그런데 스타터가 2개면 `ChatModel` 빈도 2개입니다. 어느 모델로 Builder를 만들지 정할 수 없습니다.

```
ChatModel 빈:  GoogleGenAiChatModel,  OllamaChatModel
                         ↘         ↙
          자동 구성: "ChatClient.Builder를 누구로 만들지?"  → 에러
```

**해결**: 자동 생성을 끄고(`spring.ai.chat.client.enabled: false`), 모델별로 직접 만들어 이름을 붙입니다.

```java
@Configuration
public class AiClientConfig {

    @Bean
    public ChatClient geminiChatClient(GoogleGenAiChatModel googleGenAiChatModel) {
        return ChatClient.builder(googleGenAiChatModel).build();
    }

    @Bean
    public ChatClient ollamaChatClient(OllamaChatModel ollamaChatModel) {
        return ChatClient.builder(ollamaChatModel).build();
    }
}
```

| 포인트 | 이유 |
|---|---|
| 파라미터를 `ChatModel`이 아니라 **구체 클래스**로 받음 | `ChatModel` 타입 빈이 2개라 인터페이스로 받으면 어느 쪽인지 모호합니다 |
| 빈 이름 = 메서드 이름 | `geminiChatClient`, `ollamaChatClient`로 등록됩니다. 컨트롤러에서 `@Qualifier`로 이 이름을 씁니다 |
| `ChatClient.builder(model)` | `.create(model)`과 결과는 같지만, 실습 5의 `.defaultSystem()` 같은 공통 설정을 붙일 수 있습니다 |

---

## 5. 실습 1: AI에게 질문하고 답 받기

### 5-1. 코드

```java
@RestController
@RequestMapping("/basic")
public class BasicController {

    private final ChatClient gemini;
    private final ChatClient ollama;

    // 같은 타입(ChatClient) 빈이 2개 → @Qualifier로 이름을 지정해서 주입
    public BasicController(@Qualifier("geminiChatClient") ChatClient gemini,
                           @Qualifier("ollamaChatClient") ChatClient ollama) {
        this.gemini = gemini;
        this.ollama = ollama;
    }

    @GetMapping("/ollama")
    public String ollama(@RequestParam String q) {
        return ollama.prompt()   // ① 요청 만들기 시작
                .user(q)         // ② 사용자 질문 넣기
                .call()          // ③ 실제 호출 (답이 다 올 때까지 기다림)
                .content();      // ④ 답 텍스트만 꺼내기
    }
}
```

| 줄 | 3절의 몇 단계 | 통신? |
|---|---|---|
| ① `prompt()` | 1단계 시작. `defaultSystem`이 복사된 빈 요청 | 아니오 |
| ② `.user(q)` | 1단계. user 메시지 추가 | 아니오 |
| ③ `.call()` | 2~4단계. JSON 보내고 받아서 `ChatResponse`로 | **예** |
| ④ `.content()` | 5단계. 글자만 | 아니오 |

### 5-2. 실행

사전 조건
- `GEMINI_API_KEY` 설정 (또는 `application-local.yaml` + `local` 프로필)
- Ollama 실행 중. `ollama list`에 `gemma4:e4b`가 있는지 확인

`http/01-basic.http`

```http
### 01 Basic — Gemini
GET {{host}}/basic/gemini?q=스프링 AI를 한 문장으로 설명해줘

### 01 Basic — Ollama
GET {{host}}/basic/ollama?q=안녕
```

### 5-3. 실제로 돌린 결과

| 엔드포인트 | 질문 | 답 | 걸린 시간 |
|---|---|---|---|
| `/basic/ollama` | 안녕 | 안녕하세요! 😊 저는 사용자를 돕기 위해 여기에 있는 AI입니다. 무슨 일로 오셨나요? ... | 19.4초 |
| `/basic/gemini` | 하늘은 왜 파래? | 햇빛이 지구를 둘러싼 공기(대기)를 통과할 때, 파란색 빛이 다른 색깔보다 사방으로 훨씬 더 많이 흩어지기 때문이야. 그래서 우리 눈에 하늘이 파랗게 보이는 거란다! | 2.1초 |

- **Ollama가 "안녕"에 19초**나 걸렸습니다. 그런데 바로 뒤에 같은 요청을 Ollama에 직접 보냈을 때는 0.4초였습니다. 첫 호출에는 **모델을 메모리에 올리는 시간**이 들어갑니다. 내 PC 하나로 돌리니 클라우드(Gemini)보다 대체로 느립니다.
- `gemma4:e4b`는 질문에 따라 답 전에 **생각(thinking)을 먼저 만드는** 모델입니다. "안녕"에는 생각이 없었고, 6-3의 "하늘은 왜 파래?"에는 있었습니다.
- Gemini 답이 "~란다" 말투인 이유: `/basic/gemini`에는 "초등학생에게 설명하는 선생님" system이 들어 있습니다. 실습 2에서 봅니다.

### 해 보기

1. 같은 질문 `스프링 AI를 한 문장으로 설명해줘`를 두 엔드포인트에 보내고 **답 품질, 한국어 자연스러움, 시간**을 비교합니다.
2. Ollama를 끄고(`ollama` 트레이 아이콘 종료) `/basic/ollama`를 부릅니다. 어떤 에러가 오나요? Gemini 쪽은 멀쩡한가요?
3. `.content()` 대신 `.chatResponse()`로 바꾸고 디버거로 3절 4단계 표의 값을 직접 찾아봅니다.

> [!example]- 답 보기
> 1. Gemini는 클라우드라 대체로 빠르고(수 초), Ollama는 내 PC 성능에 따라 수 초~수십 초 걸립니다. 코드는 `gemini`/`ollama` 필드만 다릅니다.
> 2. Ollama 쪽은 `Connection refused`류 에러(500)가 납니다. Gemini 쪽은 상관없이 됩니다. 모델마다 따로 된 빈이기 때문입니다.
> 3. `chatResponse.getResult().getOutput().getText()`에 답, `chatResponse.getMetadata().getUsage()`에 토큰 수가 있습니다.

---

## 6. 실습 2~4: system / temperature / 응답 전체

지금 `/basic/gemini` 코드입니다. 실습 2, 3, 4가 한 메서드에 다 들어 있습니다.

```java
@GetMapping("/gemini")
public String gemini(@RequestParam String q) {

    ChatResponse chatResponse = gemini.prompt()
            .system("너는 초등학생에게 설명하는 선생님이야. 3줄 이내로 답해.")  // 실습 2
            .user(q)
            .options(ChatOptions.builder().temperature(0.0))                // 실습 3
            .call()
            .chatResponse();                                                // 실습 4

    // 입력 출력 토큰 수
    Usage usage = chatResponse.getMetadata().getUsage();
    log.info("[gemini] 토큰 사용량 - 입력: {}, 출력: {}, 전체: {}",
            usage.getPromptTokens(), usage.getCompletionTokens(), usage.getTotalTokens());

    // 답변 텍스트
    String text = chatResponse.getResult().getOutput().getText();

    return text;
}
```

### 6-1. 실습 2: system 메시지가 뭔가

**한 줄 정의**: system 메시지 = 모델에게 주는 **역할과 규칙**입니다. user 메시지보다 먼저, 대화 맨 앞에 놓입니다.

**익숙한 것과 비교**

| 비유 | system | user |
|---|---|---|
| 콜센터 | 상담원 매뉴얼 ("존댓말, 3분 안에 끝내기") | 고객의 질문 |
| 연극 | 배역 설명서 | 관객의 질문 |
| 코드 | 설정 파일 | 요청 파라미터 |

**예시 데이터로 따라가기.** 질문은 `블랙홀이 뭐야?`로 고정하고 system만 바꿨습니다. (Ollama `gemma4:e4b`, 실제 결과)

| system 메시지 | 답 | 입력 토큰 | 출력 토큰 |
|---|---|---|---|
| 항상 한국말로 답해. 너는 **초등학생에게 설명하는 선생님**이야. 3줄 이내로 답해. | 블랙홀은 우주에서 아주 무거운 별이 터져서 생긴 곳이야. 중력이 너무너무 강해서, 빛조차도 빠져나올 수 없대! ✨ 마치 우주 속에서 아무것도 빨아들이는 거대한 구멍 같단다. | 49 | 443 |
| 항상 한국말로 답해. 너는 **천체물리학 교수**야. 전문 용어를 써서 3줄 이내로 답해. | 블랙홀은 일반 상대성 이론(General Relativity)에 의해 예측되는 시공간의 영역입니다. 이는 대질량 별의 중력 붕괴(Gravitational Collapse)를 통해 형성된 것으로, 극도로 밀도가 높은 특이점(Singularity)을 포함합니다. ... | 52 | 677 |
| 항상 한국말로 답해. 너는 **해적**이야. 해적 말투로 3줄 이내로 답해. | 크아! 저놈은 우주를 삼키는 무시무시한 괴물이다! 중력이 너무 세서 빛조차 도망칠 수 없는 끝없는 구덩이여. 이봐, 그 근처에 가면 네 배도 몽땅 빨려 들어갈 거다! 🏴‍☠️ | 48 | 476 |

- 질문은 같은데 **말투, 어휘, 깊이**가 다 달라졌습니다. 세 답 모두 "3줄 이내"는 지켰습니다.
- 출력 토큰이 답 길이보다 훨씬 많은 이유는 실습 4에서 봅니다(생각 토큰).

모델에 가는 메시지로 보면 이렇습니다.

```
[system]  항상 한국말로 답해. 너는 해적이야. 해적 말투로 3줄 이내로 답해.
[user]    블랙홀이 뭐야?
```

**알아 둘 점**
- system은 **요청마다 다시 보냅니다.** 모델은 지난 요청을 기억하지 않습니다(05장 Memory). 그래서 system이 길면 **매번** 입력 토큰을 씁니다.
- system은 "규칙"이지 "보장"이 아닙니다. 모델이 어길 수 있습니다. 꼭 지켜야 하는 형식은 03장 Structured Output처럼 **코드로** 확인합니다.

### 6-2. 실습 3: temperature가 뭔가

**한 줄 정의**: temperature = 모델이 다음 말을 고를 때 **얼마나 모험을 하는가**입니다.

모델은 다음 토큰마다 후보와 확률을 만듭니다. 예를 들어 "고양이 이름" 다음에:

```
나비   45%
루나   15%
솜이   10%
몽실    8%
...
```

| temperature | 고르는 방식 | 결과 |
|---|---|---|
| `0.0` | 거의 항상 1등(`나비`)을 고릅니다 | 매번 같은 답 |
| `0.7` 안팎 | 대체로 상위권에서 고릅니다 | 적당히 다양 |
| `1.5` | 확률을 평평하게 만들어 낮은 후보도 자주 고릅니다 | 다양하지만 가끔 엉뚱 |

(위 확률 숫자는 설명용입니다. 아래 결과는 실제입니다)

**예시 데이터로 따라가기.** `고양이 이름 하나 지어줘`를 각각 5번씩 보냈습니다. system은 `항상 한국말로 답해. 이름 하나만 답해. 설명은 쓰지 마.` (Ollama `gemma4:e4b`, 실제 결과)

| temperature | 1번 | 2번 | 3번 | 4번 | 5번 |
|---|---|---|---|---|---|
| `0.0` | 나비 | 나비 | 나비 | 나비 | 나비 |
| `1.5` | 나비 | 나비 | 솜이 | 몽실 | 루나 |

- `0.0`은 5번 모두 1등 후보 `나비`입니다.
- `1.5`도 `나비`가 두 번 나왔습니다. 1등 후보는 여전히 확률이 높습니다. 대신 나머지 세 번은 다른 이름이 나왔습니다.

**용도별로 고르기**

| temperature | 어울리는 일 | 이유 |
|---|---|---|
| `0.0 ~ 0.3` | 요약, 분류, 데이터 추출, 코드, 채점(16장) | 같은 입력에 같은 출력이 나와야 테스트하고 믿을 수 있습니다 |
| `0.7` 안팎 | 일반 대화 | 자연스럽고 너무 뻔하지 않게 |
| `1.0` 이상 | 아이디어, 작명, 글쓰기 | 다양한 후보가 필요합니다 |

**코드**: 2.0에서는 `.options()`에 **Builder를 그대로** 넘깁니다. `.build()`를 부르지 않습니다.

```java
.options(ChatOptions.builder().temperature(0.0))
```

**알아 둘 점**
- `0.0`이라도 **완전히 같다고 보장하지는 않습니다.** 모델 서버의 계산 방식에 따라 가끔 다를 수 있습니다. "거의 같다"로 기억합니다.
- temperature를 낮춘다고 **사실이 정확해지지는 않습니다.** 틀린 답을 일관되게 할 수도 있습니다.

### 6-3. 실습 4: 토큰과 Usage

**한 줄 정의**: 토큰 = 모델이 글을 자르는 단위. 돈(유료 API)과 한도(무료 API)를 이걸로 셉니다.

| 토큰 | 무엇을 센 것 | 3절 예시 |
|---|---|---|
| 입력 (prompt) | 보낸 **메시지 전체** (system + user + 이전 대화) | `24` |
| 출력 (completion) | 모델이 **만든 것 전체** (생각 + 답) | `16` |
| 전체 (total) | 둘의 합 | `40` |

**예시 데이터로 따라가기.** 질문 `하늘은 왜 파래?`를 system만 바꿔 보냈습니다. (Ollama `gemma4:e4b`, temperature 0, 실제 결과)

| system | 입력 토큰 | 출력 토큰 | 답 글자 수 |
|---|---|---|---|
| `항상 한국말로 답해` | 29 | 1,293 | 1,344 |
| 같은 문장 + 긴 선생님 지시 (약 300자) | **159** | 1,871 | 1,956 |
| `항상 한국말로 답해. 3줄 이내로 답해.` | 39 | **378** | **112** |

읽는 법:
- system을 길게 쓰면 **입력 토큰이 29 → 159**로 늘었습니다. 질문은 그대로인데 system 때문입니다. 이 값을 **요청마다** 냅니다.
- "3줄 이내로"를 넣었더니 답이 1,344자 → 112자, 출력 토큰이 1,293 → 378로 줄었습니다. **짧게 시키면 출력 토큰이 줄어듭니다.**
- 그런데 112자 답에 378 토큰은 많아 보입니다. 답만 보면 100 토큰도 안 될 길입니다. 나머지는 **생각(thinking) 토큰**입니다. 같은 요청의 응답 JSON을 보면 `thinking` 칸에 약 1,000자의 생각이 들어 있었습니다. **화면에 안 보이는 생각도 출력 토큰으로 셉니다.**

**코드에서 보기**: `/basic/gemini`를 부르면 콘솔에 이렇게 찍힙니다.

```
[gemini] 토큰 사용량 - 입력: ..., 출력: ..., 전체: ...
```

**`.content()` vs `.chatResponse()`**

| | `.content()` | `.chatResponse()` |
|---|---|---|
| 돌려주는 것 | `String` | `ChatResponse` |
| 들어 있는 것 | 답 글자만 | 답 + 토큰 수 + 생각 + 모델 정보 |
| 언제 | 답만 필요할 때 (대부분) | 토큰 기록, 비용 계산, 디버깅 |

### 해 보기

1. `/basic/gemini`의 system을 위 세 가지(선생님/교수/해적)로 바꿔 가며 `q=블랙홀이 뭐야?`를 보냅니다. Gemini도 말투가 바뀌나요?
2. `temperature(0.0)`을 `temperature(1.5)`로 바꾸고 `q=고양이 이름 하나 지어줘`를 5번 보냅니다. `0.0`일 때와 비교합니다.
3. 로그의 토큰 수를 보면서 확인합니다. system을 길게 하면 **입력**이, "3줄 이내로"를 지우면 **출력**이 늘어나나요?
4. (생각해 보기) 같은 질문을 1,000명이 합니다. system이 300자 늘어나면 하루 입력 토큰은 대략 얼마나 늘어날까요?

> [!example]- 답 보기
> 1. 바뀝니다. system은 모델 종류와 상관없이 같은 방식으로 들어갑니다(Gemini는 `systemInstruction` 칸으로).
> 2. `0.0`은 거의 매번 같은 이름, `1.5`는 여러 이름이 섞입니다. 위 Ollama 표와 비슷한 모양이 나옵니다.
> 3. 그렇습니다. 위 표처럼 system 길이는 입력, 길이 지시는 출력 토큰에 영향을 줍니다.
> 4. 위 표에서 약 300자가 130 토큰 정도였습니다(29 → 159). 1,000번이면 약 13만 입력 토큰이 더 듭니다. system은 매번 보내기 때문입니다.

---

## 7. 실습 5: 공통 설정을 미리 넣기 (`defaultXxx`)

### 7-1. 왜 필요한가

"항상 한국어로 답해", "temperature는 0.0"처럼 **모든 요청에 똑같이 붙는 설정**을 엔드포인트마다 `.system()`, `.options()`로 쓰면 중복이 생기고 빠뜨리기 쉽습니다. ChatClient를 만들 때 **기본값으로 한 번만** 넣습니다.

### 7-2. 코드 (`AiClientConfig`)

```java
@Bean
public ChatClient geminiChatClient(GoogleGenAiChatModel googleGenAiChatModel) {
    return ChatClient.builder(googleGenAiChatModel)
            .defaultSystem("항상 한국말로 답해")                        // 기본 system 메시지
            .defaultOptions(ChatOptions.builder().temperature(0.0))   // 기본 옵션
            .build();
}

@Bean
public ChatClient ollamaChatClient(OllamaChatModel ollamaChatModel) {
    return ChatClient.builder(ollamaChatModel)
            .defaultSystem("항상 한국말로 답해")
            .build();
}
```

| 메서드 | 용도 | 나오는 장 |
|---|---|---|
| `defaultSystem(...)` | 기본 system 메시지 | 이 장 |
| `defaultOptions(...)` | 기본 모델 옵션 | 이 장 |
| `defaultUser(...)` | 기본 user 메시지 (잘 안 씀) | |
| `defaultAdvisors(...)` | 대화 기억, 로깅, RAG 등 | 05, 08, 09장 |
| `defaultTools(...)` | 기본 Tool | 06장 |

### 7-3. 기본값과 요청 값이 만나면: 예시 데이터로 따라가기

> [!important] 꼭 알고 가기: 요청에서 다시 쓰면 기본값은 "합쳐지지 않고 교체"됩니다
> `defaultSystem("항상 한국말로 답해")`를 넣어 놓고 요청에서 `.system("너는 선생님이야")`를 쓰면, 모델에게는 **"너는 선생님이야"만 갑니다.** 둘이 합쳐진다고 생각하면 "한국말 규칙이 왜 안 먹지?" 하고 한참 헤맵니다. `.options()`도 같습니다.
>
> 읽고 나서 답할 수 있어야 하는 질문:
> 1. `/basic/ollama`와 `/basic/gemini`에서 모델에게 가는 system 메시지는 각각 무엇인가요?
> 2. `/basic/gemini`에 영어로 물었는데 한국어로 답이 왔습니다. 이건 `defaultSystem` 덕분인가요?
> 3. 공통 규칙을 꼭 지키게 하려면 요청 쪽 system을 어떻게 써야 하나요?

**소스로 확인** (Spring AI 2.0.2 `DefaultChatClient`)

```java
// prompt()는 기본값이 복사된 요청 객체를 만든다
public ChatClientRequestSpec prompt() {
    return new DefaultChatClientRequestSpec(this.defaultChatClientRequest);
}

// .system(text)는 그 값을 그냥 덮어쓴다
public ChatClientRequestSpec system(String text) {
    Assert.hasText(text, "text cannot be null or empty");
    this.systemText = text;   // 기본값을 교체
    return this;
}
```

`.options(builder)`도 `this.optionsCustomizer = customizer;`로 통째로 바꿉니다.

**두 엔드포인트를 단계별로 따라가기**

| 단계 | `/basic/ollama?q=Why is the sky blue? ...` | `/basic/gemini?q=Why is the sky blue?` |
|---|---|---|
| ① `prompt()` | systemText = `항상 한국말로 답해` (기본값 복사) | systemText = `항상 한국말로 답해` (기본값 복사) |
| ② `.system(...)` | 안 부름 | systemText = `너는 초등학생에게 설명하는 선생님이야. 3줄 이내로 답해.` ← **교체** |
| ③ 모델에 가는 system | `항상 한국말로 답해` | `너는 초등학생에게 설명하는 선생님이야. 3줄 이내로 답해.` |
| ④ 실제 답 | 대기 중의 공기 분자들이 태양광 중 파장이 짧은 파란색 계열의 빛을 ... 산란시키기 때문에 하늘이 파랗게 보이는 것입니다. | 햇빛이 지구를 둘러싼 공기(대기)를 통과할 때, 파란색 빛이 ... 흩어지기 때문이야. 그래서 우리 눈에 하늘이 파랗게 보이는 거란다! |

둘 다 영어로 물었는데 한국어로 답했습니다. 그런데 **이유가 다릅니다.**
- `/basic/ollama`: `항상 한국말로 답해` 규칙 덕분입니다.
- `/basic/gemini`: 그 규칙은 **교체돼서 사라졌습니다.** system 문장이 한국어라서 모델이 한국어로 따라 답한 것입니다.

**정말 사라졌는지 확인하기.** Ollama에 system만 바꿔 `Why is the sky blue?`를 직접 보냈습니다. (실제 결과)

| 모델에 간 system | 답 |
|---|---|
| `항상 한국말로 답해` | 하늘이 파랗게 보이는 이유는 '레일리 산란(Rayleigh Scattering)'이라는 현상 때문입니다. ... (길게) |
| `You are a teacher. Answer in one sentence.` | The sky appears blue because Earth's atmosphere scatters shorter wavelengths of sunlight, particularly blue light, more effectively than longer wavelengths. |
| `항상 한국말로 답해. You are a teacher. Answer in one sentence.` | 하늘이 파랗게 보이는 것은 지구 대기가 태양 빛 중 파장이 짧은 파란색 계열의 빛을 사방으로 산란시키기 때문이란다. |

- 두 번째 줄이 "요청에서 영어 system으로 교체했을 때"입니다. 한국어 규칙이 없으니 **영어로 답합니다.**
- 세 번째 줄처럼 **요청 system 안에 공통 규칙을 같이 넣어야** 둘 다 지켜집니다.

### 7-4. 정리

| 상황 | 모델에 가는 값 |
|---|---|
| 요청에서 지정 안 함 | `defaultXxx` 값 |
| 요청에서 `.system()` 지정 | **요청 값만** (기본 system은 사라짐) |
| 요청에서 `.options()` 지정 | **요청 값만** (`defaultOptions`도 무시) |

> 02장 Prompt에서 system 템플릿에 변수를 넣는 방식(`defaultSystem("... {role} ...")` + `.system(s -> s.param("role", ...))`)을 배웁니다. 그러면 기본 문장은 두고 일부만 바꿀 수 있습니다. (위 2.0.2 소스의 `system(Consumer)`는 text가 비어 있으면 기존 값을 유지합니다)

### 해 보기

1. `/basic/ollama`에 `q=Why is the sky blue?`를 보냅니다. 한국어로 답하나요?
2. `AiClientConfig`의 Ollama 쪽 `defaultSystem`을 주석 처리하고 다시 보냅니다. 무엇으로 답하나요?
3. `/basic/gemini`의 `.system(...)`을 `You are a teacher. Answer in one sentence.`로 바꾸고 영어로 묻습니다. `defaultSystem("항상 한국말로 답해")`가 살아 있나요?
4. 3번에서 한국어로 답하게 하려면 `.system(...)`을 어떻게 고치나요?

> [!example]- 답 보기
> 1. 한국어로 답합니다. `defaultSystem`이 그대로 갑니다.
> 2. 대체로 영어로 답합니다. 질문 언어를 따라갑니다.
> 3. 사라졌습니다. 영어로 답합니다. 요청의 `.system()`이 기본값을 교체했습니다.
> 4. 규칙을 같이 넣습니다.
>
> ```java
> .system("항상 한국말로 답해. You are a teacher. Answer in one sentence.")
> ```

---

## 8. 정리

| 개념 | 한 줄 | 이 장의 예시 |
|---|---|---|
| Spring AI | 모델마다 다른 API를 하나로 감쌉니다 | Gemini, Ollama를 같은 코드로 |
| ChatClient | `prompt().user().call().content()` | `/basic/ollama` |
| 오가는 데이터 | 메시지 목록 → JSON → 응답 JSON → `ChatResponse` | 3절 0~5단계 |
| system | 역할과 규칙. 요청마다 다시 보냅니다 | 선생님 / 교수 / 해적 |
| temperature | 0이면 거의 같은 답, 높으면 다양 | 나비×5 vs 나비, 솜이, 몽실, 루나 |
| 토큰 | 입력 = 보낸 것 전체, 출력 = 생각 + 답 | 29 → 159, 1,293 → 378 |
| defaultXxx | 공통 설정. 요청에서 다시 쓰면 **교체** | 영어 system으로 바꾸면 영어 답 |

---

## 9. 자주 하는 실수

| 증상 | 원인 / 해결 |
|---|---|
| 앱 시작 시 `ChatModel` 빈이 여러 개라는 에러 | `spring.ai.chat.client.enabled: false` 누락 |
| `ChatClient` 주입 시 빈이 2개라는 에러 | `@Qualifier` 누락 |
| `@RequiredArgsConstructor`를 썼는데 `@Qualifier`가 무시됨 | Lombok은 필드의 `@Qualifier`를 생성자로 복사하지 않습니다. 생성자를 직접 쓰거나 `lombok.config`에 `lombok.copyableAnnotations += org.springframework.beans.factory.annotation.Qualifier` |
| Gemini 401/403 | API 키 미설정. 또는 IDE를 재시작하지 않아 환경변수가 반영 안 됨 |
| Gemini 429 | 무료 사용량 제한 초과. 잠시 후 다시 |
| Ollama `Connection refused` | Ollama 서버가 꺼져 있음 |
| Ollama `model not found` | `ollama pull gemma4:e4b`를 안 함. 또는 yaml의 모델 이름 오타 |
| 모델 이름 설정이 안 먹음 | 1.x 방식 `chat.options.model`. 2.0은 `chat.model` |
| `defaultSystem`의 규칙이 안 지켜짐 | 요청에서 `.system()`을 써서 **교체**됨 (7-3) |
| Ollama 첫 호출만 아주 느림 | 모델을 메모리에 올리는 시간. 두 번째부터 빨라집니다 |
| 출력 토큰이 답 길이보다 훨씬 많음 | 생각(thinking)하는 모델입니다. 생각도 출력 토큰입니다 (6-3) |

---

## 10. 확인 문제

1. `ChatModel`과 `ChatClient`의 차이는?
2. `GET /basic/ollama?q=안녕` 한 번에 Ollama로 가는 `messages`를 적어 봅니다.
3. `.call()`을 부르기 전에 모델과 통신하나요?
4. `Usage.getPromptTokens()`는 Ollama 응답의 어느 칸에서 오나요?
5. 데이터 추출에는 temperature를 높게 할까, 낮게 할까요? 왜?
6. system을 300자 늘렸습니다. 입력 토큰과 출력 토큰 중 무엇이 늘어나나요? 몇 번 내나요?
7. 답은 100자인데 출력 토큰이 400입니다. 왜 그럴 수 있나요?
8. `defaultSystem("A")`로 만든 ChatClient에서 `.system("B")`를 쓰면 모델에게 가는 system은?
9. 스타터를 2개 넣었을 때 `ChatClient`를 직접 만들어야 하는 이유는?

<details>
<summary>정답 보기</summary>

1. `ChatModel`은 모델 서버와 실제로 통신하는 저수준 객체, `ChatClient`는 그걸 감싸서 Fluent API로 편하게 쓰게 해 주는 도구입니다.
2. `[{role: system, content: "항상 한국말로 답해"}, {role: user, content: "안녕"}]`. system은 `defaultSystem`, user는 `q`에서 옵니다.
3. 안 합니다. `prompt()`~`user()`는 조립만 하고, `.call()`에서 보냅니다.
4. `prompt_eval_count`. 출력은 `eval_count`.
5. 낮게. 같은 입력에 같은 결과가 나와야 믿고 테스트할 수 있습니다.
6. 입력 토큰이 늘어납니다. 요청마다 다시 보내므로 **매번** 냅니다.
7. 생각하는 모델은 답 전에 생각(thinking)을 만들고, 그것도 출력 토큰으로 셉니다.
8. "B"만 갑니다. 합치지 않고 교체합니다.
9. `ChatModel` 빈이 2개라 자동 구성이 어느 모델로 `ChatClient.Builder`를 만들지 정할 수 없습니다.

</details>

---

## 11. 체크리스트

- [ ] `/basic/gemini`, `/basic/ollama` 둘 다 답이 옵니다
- [ ] 3절 0~5단계를 보지 않고 그려 볼 수 있습니다
- [ ] system을 세 가지로 바꿔 말투가 바뀌는 걸 봤습니다
- [ ] temperature `0.0`과 `1.5`를 5번씩 비교했습니다
- [ ] 로그로 입력/출력 토큰을 확인하고, system 길이와 "3줄 이내"의 영향을 봤습니다
- [ ] `defaultSystem`이 요청의 `.system()`에 **교체**되는 걸 직접 확인했습니다

---

## 12. 내가 부딪힌 것

- `/basic/ollama`에 "안녕"만 보냈는데 19초가 걸렸습니다. 같은 요청을 다시 보내니 0.4초였습니다. 첫 호출에 모델을 메모리에 올리는 시간이었습니다.
- "3줄 이내로" 시킨 112자 답에 출력 토큰이 378이었습니다. `gemma4:e4b`가 답 전에 생각을 만들었고, 그것도 출력 토큰으로 셌습니다.
- `/basic/gemini`에 영어로 물었는데 한국어로 답해서 `defaultSystem`이 먹은 줄 알았습니다. 실제로는 교체돼서 사라졌고, 한국어 system 문장을 따라 답한 것이었습니다.

---

## 13. 다음 단계

- `call()`은 답이 **다 만들어질 때까지** 기다립니다. 글자가 흘러나오게 하려면 `stream()` → [[Spring AI 04 Streaming]]
- 질문 안에 변수를 넣어 프롬프트를 재사용하려면 → [[Spring AI 02 Prompt]] (PromptTemplate)

---

← 이전: [[Spring AI 00 프로젝트 세팅]] | → 다음: [[Spring AI 02 Prompt]] | 목차: [[Spring AI 학습 로드맵]]
