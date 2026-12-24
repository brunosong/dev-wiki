# Spring AI 06 Tool Calling

> 상태: 완료
> 패키지: `com.brunosong.springai.tool`
> 전체 목차: [[Spring AI 학습 로드맵]]

---

## 이 장에서 배우는 것

1. LLM이 **모르는 것**(지금 시간, 우리 DB, 외부 API)을 어떻게 알게 하는가
2. `@Tool`로 내 자바 메서드를 AI에게 "도구"로 내주기
3. `@ToolParam`으로 파라미터 설명하기
4. AI가 도구를 **여러 번, 여러 개** 부르는 흐름
5. 도구에 **AI 몰래** 값 넘기기 (`ToolContext`)
6. `returnDirect`와 도구에서 예외가 났을 때

---

## 용어 정리

| 용어                          | 설명                                                                                                                            |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Tool Calling** (도구 호출)    | LLM이 답하는 도중에 "이 함수를 이 인자로 실행해 줘"라고 **요청**하고, 애플리케이션이 실행한 결과를 받아 최종 답을 만드는 방식. 예전 이름은 **Function Calling**입니다.                  |
| **도구** (Tool)               | AI에게 쓰라고 내주는 함수 하나. 이름, 설명, 파라미터 스키마로 이루어집니다.                                                                                  |
| **`@Tool`**                 | 자바 메서드를 도구로 만드는 어노테이션. `description`이 AI가 "언제 이 도구를 쓸지" 판단하는 근거가 됩니다.                                                          |
| **`@ToolParam`**            | 도구 파라미터에 설명을 붙이고, 필수 여부(`required`)를 정하는 어노테이션                                                                                |
| **도구 정의** (Tool Definition) | 모델에게 보내는 도구 명세. `name` + `description` + `inputSchema`(JSON 스키마)                                                              |
| **JSON 스키마**                | JSON 데이터의 모양(필드, 타입, 필수 여부)을 적는 규칙. 03장 Structured Output에서도 나왔습니다. 여기서는 "도구 인자의 모양"을 알려 주는 데 씁니다.                               |
| **`ToolCallback`**          | Spring AI 안에서 도구 하나를 나타내는 객체. 정의(`getToolDefinition()`)와 실행(`call(json)`)을 가집니다. `@Tool` 메서드는 내부에서 `MethodToolCallback`으로 바뀝니다. |
| **`ToolCallingManager`**    | 모델이 도구 호출을 요청하면 실제로 메서드를 실행하고 결과를 다시 모델에 보내는 반복을 담당하는 Spring AI 내부 부품                                                         |
| **`ToolContext`**           | 도구 메서드에 넘기는 추가 정보(Map). **모델에게는 보내지 않습니다.** 사용자 ID, 테넌트 같은 값을 넘길 때 씁니다.                                                         |
| **`returnDirect`**          | `true`면 도구 결과를 모델에게 다시 보내지 않고 **그대로 사용자에게 응답**합니다.                                                                             |
| **환각** (Hallucination)      | LLM이 모르는 걸 그럴듯하게 지어내는 현상. 도구는 환각을 줄이는 대표적인 방법입니다.                                                                              |
| **에이전트** (Agent)            | 도구를 스스로 골라 여러 번 호출하면서 목표를 이루는 AI 프로그램. Tool Calling이 에이전트의 기본 재료입니다.                                                            |
| **`CopyOnWriteArrayList`** | 여러 스레드가 동시에 써도 안전한 List. **쓸 때마다 배열을 통째로 복사**해서 바꾸고, 읽기는 잠금 없이 합니다. 읽기가 많고 쓰기가 적을 때 알맞습니다. `TodoTools` 빈 하나를 여러 요청(스레드)이 함께 쓰기 때문에 `ArrayList` 대신 썼습니다. (`java.util.concurrent`) |
| **`ConcurrentHashMap`** | 여러 스레드가 동시에 써도 안전한 Map. `computeIfAbsent`도 원자적으로(중간에 끼어들 수 없게) 동작합니다. |

---

## 1. 왜 필요한가

LLM은 **학습이 끝난 시점의 글**만 압니다. 그래서 이런 질문에 약합니다.

| 질문                      | LLM 혼자서는                 |
| ----------------------- | ------------------------ |
| "오늘 무슨 요일이야?"           | 모릅니다. 지어내거나 "알 수 없다"고 합니다. |
| "내 주문 123번 배송 상태는?"     | 우리 DB를 볼 수 없습니다.           |
| "서울 지금 날씨는?"            | 실시간 정보가 없습니다.              |
| "할 일 목록에 '우유 사기' 추가해 줘" | 우리 시스템을 바꿀 수 없습니다.         |

→ **"필요하면 이 메서드를 불러"**라고 도구를 내주면 해결됩니다.

> 중요한 오해: **AI가 내 메서드를 직접 실행하는 게 아닙니다.**
> AI는 "이 도구를 이 인자로 불러 줘"라는 **요청(JSON)**만 보냅니다. 실행은 **내 애플리케이션**(Spring AI)이 합니다.

---

## 2. 동작 흐름

```
 나(앱)                         Spring AI                       LLM
   │  "서울 날씨 어때?"              │                              │
   │ ─────────────────────────────▶ │  질문 + 도구 정의(이름/설명/스키마) │
   │                                │ ───────────────────────────▶ │
   │                                │   ① "getWeather(city=서울) 불러 줘" │
   │                                │ ◀─────────────────────────── │
   │                                │ ② 내 메서드 실행 → "맑음 21도"     │
   │                                │   ③ 도구 결과를 다시 보냄          │
   │                                │ ───────────────────────────▶ │
   │                                │   ④ "서울은 맑고 21도예요"         │
   │ ◀───────────────────────────── │ ◀─────────────────────────── │
```

- ①~③은 **한 번의 `.call()` 안에서 자동으로** 일어납니다. 우리 코드는 `.call().content()` 한 줄 그대로입니다.
- 모델은 ①을 **여러 번** 할 수 있습니다. (서울, 부산 날씨를 각각 조회)
- 그래서 **LLM 호출이 2번 이상** 일어나고, 토큰도 더 듭니다. (실습 6에서 확인)

### 모델이 실제로 받는 도구 정의

`@Tool` 메서드가 어떤 모양으로 바뀌는지 2.0.2에서 직접 돌려 봤습니다.

```java
@Tool(description = "도시의 현재 날씨를 조회한다")
public String weather(@ToolParam(description = "도시 이름. 예: 서울") String city,
                      @ToolParam(description = "섭씨 여부", required = false) Boolean celsius) { ... }
```

```json
name: weather
description: 도시의 현재 날씨를 조회한다
{
  "type" : "object",
  "properties" : {
    "city"    : { "type" : "string",  "description" : "도시 이름. 예: 서울" },
    "celsius" : { "type" : "boolean", "description" : "섭씨 여부" }
  },
  "required" : [ "city" ],
  "additionalProperties" : false
}
```

- 도구 이름 = **메서드 이름** (`@Tool(name = "...")`으로 바꿀 수 있습니다)
- 파라미터 이름이 그대로 스키마에 들어갑니다. (Spring Boot 프로젝트는 `-parameters` 컴파일 옵션이 기본으로 켜져 있습니다)
- `required = false`를 안 쓰면 **모든 파라미터가 필수**입니다.
- 반환값은 JSON으로 바뀌어 모델에 갑니다. `String` "맑음"은 `"맑음"`(따옴표 포함)이 됩니다.

> 모델은 **메서드 코드를 보지 못합니다.** 보는 건 이름, `description`, 스키마뿐입니다.
> 그래서 **description을 잘 쓰는 것**이 도구 성능의 거의 전부입니다.

---

## 3. 실습 준비

### 3-1. 패키지

```
com.brunosong.springai.tool
├── ToolController.java
├── DateTimeTools.java      ← 실습 1
├── WeatherTools.java       ← 실습 2, 3
└── TodoTools.java          ← 실습 4, 5
```

### 3-2. 두 모델 모두 도구를 지원하는지

- Gemini `gemini-3.5-flash`: 지원
- Ollama `gemma4:e4b`: `ollama show gemma4:e4b`의 Capabilities에 **`tools`**가 있습니다.
  - 도구를 지원하지 않는 모델에 도구를 주면 Ollama가 `does not support tools` 에러를 냅니다.

---

## 4. 실습 1: 첫 도구, 지금 몇 시야?

### 4-1. 도구 클래스

```java
package com.brunosong.springai.tool;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.tool.annotation.Tool;

import java.time.LocalDateTime;

@Slf4j
public class DateTimeTools {

    @Tool(description = "사용자 시간대 기준 현재 날짜와 시간을 알려준다")
    public String getCurrentDateTime() {
        log.info("[tool] getCurrentDateTime 호출됨");
        return LocalDateTime.now().toString();
    }
}
```

- `import org.springframework.ai.tool.annotation.Tool` (다른 `Tool` 아님)
- `@Component`가 **없어도 됩니다.** `new DateTimeTools()`로 넘겨도 됩니다. (빈으로 만들어도 됩니다)
- `log.info`는 **도구가 진짜 호출됐는지** 보려고 넣습니다. 이 장 내내 중요합니다.

### 4-2. 컨트롤러

```java
package com.brunosong.springai.tool;

@RestController
@RequestMapping("/tool")
public class ToolController {

    private final ChatClient gemini;
    private final ChatClient ollama;

    public ToolController(@Qualifier("geminiChatClient") ChatClient gemini,
                          @Qualifier("ollamaChatClient") ChatClient ollama) {
        this.gemini = gemini;
        this.ollama = ollama;
    }

    // 도구 없이
    @GetMapping("/no-tool")
    public String noTool(@RequestParam(defaultValue = "오늘 무슨 요일이고 지금 몇 시야?") String q) {
        return gemini.prompt().user(q).call().content();
    }

    // 도구 주고
    @GetMapping("/time")
    public String time(@RequestParam(defaultValue = "오늘 무슨 요일이고 지금 몇 시야?") String q) {
        return gemini.prompt()
                .user(q)
                .tools(new DateTimeTools())     // ← 이 한 줄
                .call()
                .content();
    }
}
```

### 4-3. 해 보기

| 요청 | 기대 |
|---|---|
| `GET /tool/no-tool` | 모른다고 하거나 엉뚱한 날짜 |
| `GET /tool/time` | 정확한 날짜/시간, **콘솔에 `[tool] getCurrentDateTime 호출됨`** |
| `GET /tool/time?q=안녕` | 도구가 **호출되지 않습니다.** (필요 없으니까) |
| `GET /tool/time?q=3일 뒤는 무슨 요일이야?` | 도구로 오늘을 알아낸 뒤 **계산은 모델이** 합니다 |

→ **도구를 줬다고 무조건 부르지 않습니다.** 모델이 질문을 보고 필요할 때만 부릅니다.

---

## 5. 실습 2: 파라미터가 있는 도구(날씨)

실제 날씨 API 대신 **가짜 데이터**를 씁니다. 중요한 건 "AI가 인자를 채워서 부른다"는 점입니다.

```java
@Slf4j
public class WeatherTools {

    private static final Map<String, String> DATA = Map.of(
            "서울", "맑음, 21도",
            "부산", "흐림, 18도",
            "제주", "비, 16도"
    );

    @Tool(description = "도시의 현재 날씨를 조회한다")
    public String getWeather(@ToolParam(description = "한국 도시 이름. 예: 서울, 부산") String city) {
        log.info("[tool] getWeather(city={})", city);
        return DATA.getOrDefault(city, "그 도시는 날씨 정보가 없음");
    }
}
```

```java
@GetMapping("/weather")
public String weather(@RequestParam(defaultValue = "서울 날씨 어때?") String q) {
    return gemini.prompt()
            .user(q)
            .tools(new WeatherTools())
            .call()
            .content();
}
```

### 해 보기

| 요청 | 볼 것 |
|---|---|
| `?q=서울 날씨 어때?` | 로그 `city=서울` |
| `?q=Seoul weather?` | 모델이 인자를 **"서울"로 바꿔서** 부르는지, `"Seoul"`로 부르는지 (description의 "예: 서울"이 효과가 있는지) |
| `?q=대전 날씨는?` | "정보가 없음"을 받은 모델이 어떻게 답하는지 |
| description을 `"날씨"`로 줄여 보기 | 인자가 이상하게 들어오는지 비교 |

---

## 6. 실습 3: 여러 번, 여러 도구

### 6-1. 한 도구를 여러 번

```
GET /tool/weather?q=서울이랑 부산 중에 어디가 더 따뜻해?
```

- 로그에 `getWeather`가 **2번** 찍히는지 봅니다. (`서울`, `부산`)
- 비교는 모델이 합니다.

### 6-2. 도구 여러 개

```java
@GetMapping("/multi")
public String multi(@RequestParam(defaultValue = "지금 몇 시고, 제주 날씨는 어때?") String q) {
    return gemini.prompt()
            .user(q)
            .tools(new DateTimeTools(), new WeatherTools())   // 가변 인자
            .call()
            .content();
}
```

- 두 도구가 모두 불리는지 로그로 확인합니다.

### 해 보기
- `?q=오늘 날짜 기준으로 서울, 부산, 제주 날씨 표로 정리해 줘` → 도구가 몇 번 불리나요?
- 같은 질문을 **Ollama**로도 해 보기 (`ollama.prompt()...`). 작은 모델은 도구를 덜 부르거나 인자를 틀리기도 합니다.

---

## 7. 실습 4: 상태를 바꾸는 도구(할 일 목록) + `defaultTools`

지금까지는 **조회**만 했습니다. 이번엔 AI가 **데이터를 바꾸게** 합니다.

```java
@Slf4j
@Component                       // ← 이번엔 빈으로 (목록을 유지해야 하니까)
public class TodoTools {

    private final List<String> todos = new CopyOnWriteArrayList<>();

    @Tool(description = "할 일 목록에 항목을 추가한다")
    public String addTodo(@ToolParam(description = "추가할 할 일") String item) {
        log.info("[tool] addTodo({})", item);
        todos.add(item);
        return "추가됨: " + item;
    }

    @Tool(description = "현재 할 일 목록 전체를 조회한다")
    public List<String> listTodos() {
        log.info("[tool] listTodos()");
        return todos;
    }

    @Tool(description = "할 일 목록에서 항목을 삭제한다")
    public String removeTodo(@ToolParam(description = "삭제할 할 일. 목록에 있는 문구 그대로") String item) {
        log.info("[tool] removeTodo({})", item);
        return todos.remove(item) ? "삭제됨: " + item : "없는 항목: " + item;
    }
}
```

- 반환 타입이 `List<String>`이어도 됩니다. JSON 배열로 바뀌어 모델에 갑니다.

### 7-1. `defaultTools`로 붙여 두기

요청마다 `.tools()`를 쓰는 대신, 05장에서 배운 **`mutate()`**로 "할 일 비서" 전용 ChatClient를 만듭니다.

```java
private final ChatClient todoClient;

public ToolController(@Qualifier("geminiChatClient") ChatClient gemini,
                      @Qualifier("ollamaChatClient") ChatClient ollama,
                      TodoTools todoTools) {
    this.gemini = gemini;
    this.ollama = ollama;
    this.todoClient = gemini.mutate()
            .defaultSystem("너는 할 일 관리 비서야. 할 일 관련 요청은 반드시 도구를 사용해. 한국말로 답해.")
            .defaultTools(todoTools)
            .build();
}

@GetMapping("/todo")
public String todo(@RequestParam String q) {
    return todoClient.prompt().user(q).call().content();
}
```

> 주의: `defaultSystem`을 다시 쓰면 기존 "항상 한국말로 답해"를 **대체**합니다. (01장에서 확인한 규칙) 그래서 "한국말로 답해"를 다시 넣었습니다.

### 해 보기 (순서대로)

```
/tool/todo?q=우유 사기랑 운동하기 추가해줘        → addTodo 2번
/tool/todo?q=내 할 일 뭐 있어?                   → listTodos
/tool/todo?q=운동 다 했어                        → removeTodo("운동하기")? 
/tool/todo?q=전부 지워줘                          → listTodos 후 removeTodo 여러 번?
```

- 세 번째: "운동 다 했어"만으로 모델이 **삭제 의도**를 알아채는지, 정확한 문구(`운동하기`)를 넣는지 봅니다.
- 네 번째: 모델이 스스로 **조회 → 삭제 반복**을 계획하는지 봅니다. 이게 에이전트의 기본 모양입니다.

> 상태를 바꾸는 도구는 위험합니다. 실무에서는 삭제/결제 같은 도구에 **확인 단계**나 권한 체크를 둡니다.

---

## 8. 실습 5: `ToolContext`로 AI 몰래 값 넘기기

할 일 목록이 **사용자마다** 달라야 한다면? `userId`를 도구 파라미터로 만들면 **AI가 userId를 지어낼 수 있습니다.** (보안 문제)
→ 사용자 ID는 **애플리케이션이** 넘기고, AI는 모르게 합니다.

```java
// TodoTools 에 추가
private final Map<String, List<String>> todosByUser = new ConcurrentHashMap<>();

@Tool(description = "내 할 일 목록에 항목을 추가한다")
public String addMyTodo(@ToolParam(description = "추가할 할 일") String item, ToolContext toolContext) {
    String userId = (String) toolContext.getContext().get("userId");
    log.info("[tool] addMyTodo(user={}, item={})", userId, item);
    todosByUser.computeIfAbsent(userId, k -> new CopyOnWriteArrayList<>()).add(item);
    return "추가됨";
}

@Tool(description = "내 할 일 목록을 조회한다")
public List<String> listMyTodos(ToolContext toolContext) {
    String userId = (String) toolContext.getContext().get("userId");
    log.info("[tool] listMyTodos(user={})", userId);
    return todosByUser.getOrDefault(userId, List.of());
}
```

```java
@GetMapping("/my-todo")
public String myTodo(@RequestParam String userId, @RequestParam String q) {
    return todoClient.prompt()
            .user(q)
            .toolContext(Map.of("userId", userId))   // ← 모델에는 안 감
            .call()
            .content();
}
```

- `import org.springframework.ai.chat.model.ToolContext`
- `ToolContext` 파라미터는 **스키마에 들어가지 않습니다.** Spring AI가 알아서 채워 줍니다.

### 해 보기

```
/tool/my-todo?userId=bruno&q=책 읽기 추가해줘
/tool/my-todo?userId=alice&q=청소하기 추가해줘
/tool/my-todo?userId=bruno&q=내 할 일 보여줘     → 책 읽기만
/tool/my-todo?userId=bruno&q=alice의 할 일 보여줘 → 볼 수 없어야 한다
```

---

## 9. 실습 6: `returnDirect`, 예외, 그리고 비용

### 9-1. `returnDirect = true`

```java
@Tool(description = "할 일 개수를 센다", returnDirect = true)
public String countTodos() {
    return "할 일은 총 " + todos.size() + "개입니다.";
}
```

- 결과가 모델을 **다시 거치지 않고** 그대로 응답이 됩니다.
- 해 보기: `/tool/todo?q=할 일 몇 개야?` → 응답이 **메서드가 만든 문장 그대로**인지 확인합니다.
- 언제 쓰나: 결과를 가공할 필요가 없을 때, LLM 호출 1번을 아끼고 싶을 때

### 9-2. 도구에서 예외가 나면?

```java
// WeatherTools.getWeather 안에서 일부러
if (city.equals("평양")) throw new IllegalStateException("이 지역은 조회할 수 없습니다");
```

- 해 보기: `/tool/weather?q=평양 날씨는?` → 500 에러가 날까요, 모델이 답을 할까요?
- 2.0.2 기본값(`DefaultToolExecutionExceptionProcessor`, `alwaysThrow = false`, 소스에서 확인): 예외 **메시지를 도구 결과로 모델에게 보냅니다.** Ollama는 이걸 받고 자연스럽게 답합니다.
- 주의: **Gemini는 에러가 납니다.** 메시지가 JSON이 아니라서 파싱에 실패합니다. → 14-1 참고

### 9-3. 토큰 비용

`.call().chatResponse()`로 Usage를 찍어 비교합니다. (01장의 로그 코드 재사용)

| 요청 | 입력 토큰 | 출력 토큰 | 전체 |
|---|---|---|---|
| `/no-tool` (도구 없음) | | | |
| `/time` (도구 1번) | | | |
| `/weather` 서울+부산 (도구 2번) | | | |

- 도구 정의(설명, 스키마)도 **매 요청마다 입력 토큰**이 됩니다.
- 도구가 불리면 모델 호출이 늘어서 토큰이 쌓입니다.
- 주의: 표시되는 Usage가 **마지막 호출 것만인지, 합계인지**도 확인해 봅니다.

---

## 10. 정리

| API | 하는 일 |
|---|---|
| `@Tool(description=...)` | 메서드를 도구로 |
| `@ToolParam(description=..., required=...)` | 파라미터 설명, 필수 여부 |
| `.tools(obj...)` | 이번 요청에만 도구 |
| `.defaultTools(obj...)` | 이 ChatClient의 모든 요청에 도구 |
| `.toolContext(Map)` / `ToolContext` 파라미터 | 모델 모르게 값 전달 |
| `@Tool(returnDirect = true)` | 결과를 그대로 응답 |
| `ToolCallbacks.from(obj)` | 도구 정의를 직접 꺼내 보기 (디버깅용) |

---

## 11. 자주 하는 실수

| 실수                                  | 결과 / 해결                                                  |
| ----------------------------------- | -------------------------------------------------------- |
| `description`을 대충 씀                 | 모델이 도구를 안 부르거나, 엉뚱한 인자로 부릅니다. **사람에게 설명하듯** 씁니다.           |
| 도구가 호출됐다고 믿음                        | 로그를 꼭 찍어 확인합니다. 모델이 도구 없이 **지어낸 답**일 수 있습니다.                |
| 사용자 ID를 `@ToolParam`으로 받음           | AI가 아무 ID나 넣을 수 있습니다. `ToolContext`로 넘깁니다.                  |
| `.tools(TodoTools.class)` (클래스를 넘김) | **객체**(`new` 또는 빈)를 넘겨야 합니다.                              |
| `@Tool` 메서드를 `private`으로            | 도구로 잡히지 않을 수 있습니다. `public`으로 둡니다.                          |
| 도구 없는 모델(Ollama)에 도구를 줌             | `does not support tools`. `ollama show`의 Capabilities 확인 |
| 상태 변경 도구에 아무 보호 없음                  | 실무에서는 확인, 권한, 감사 로그를 둡니다.                                 |

---

## 12. 확인 문제

1. Tool Calling에서 메서드를 **실제로 실행하는 주체**는 누구인가요?
2. 모델은 도구에 대해 무엇을 보고 언제 부를지 판단하나요?
3. `@ToolParam`에 `required`를 안 쓰면 어떻게 되나요?
4. 사용자 ID를 도구 파라미터 대신 `ToolContext`로 넘기는 이유는?
5. `returnDirect = true`를 쓰면 LLM 호출 횟수가 어떻게 달라지나요?

<details>
<summary>정답</summary>

1. 애플리케이션(Spring AI). 모델은 "이 인자로 불러 달라"는 요청만 보냅니다.
2. 도구 이름, `description`, 파라미터 JSON 스키마. 메서드 코드는 보지 못합니다.
3. 필수 파라미터가 됩니다. (스키마의 `required`에 들어갑니다)
4. 파라미터로 만들면 모델이 값을 정하므로 다른 사람 ID를 넣을 수 있습니다. `ToolContext`는 모델에게 보내지 않고 앱이 직접 채웁니다.
5. 도구 결과를 모델에게 다시 보내는 호출이 없어져 1번 줄어듭니다.

</details>

---

## 13. 체크리스트

- [x] 실습 1: `@Tool` 첫 도구, 도구 있음/없음 비교
- [x] 실습 2: `@ToolParam`, 인자 확인
- [x] 실습 3: 여러 번/여러 도구, Ollama 비교
- [x] 실습 4: 상태 변경 도구 + `defaultTools`
- [x] 실습 5: `ToolContext`
- [x] 실습 6: `returnDirect`, 예외, 토큰 표

## 14. 내가 부딪힌 것

### 14-1. Gemini + 도구 예외 → `StreamReadException: Unrecognized token '이'`

**상황**: `WeatherTools`에서 `평양`이면 `IllegalStateException("이 지역은 조회할 수 없습니다")`를 던지게 하고 `/tool/weather?q=평양에 날씨를 알려줘` 호출

```
tools.jackson.core.exc.StreamReadException: Unrecognized token '이': was expecting (JSON String, Number, Array, Object or token 'null', 'true' or 'false')
    at ... GoogleGenAiChatModel.parseJsonToMap(GoogleGenAiChatModel.java:379)
```

**원인** (2.0.2 소스로 확인)
1. 도구가 정상 반환하면 결과는 **JSON으로 직렬화**됩니다. `"맑음, 21도"` → `"\"맑음, 21도\""` (따옴표 포함, 올바른 JSON)
2. 도구가 예외를 던지면 `DefaultToolExecutionExceptionProcessor`가 **예외 메시지를 그대로** 결과로 씁니다. → `이 지역은 조회할 수 없습니다` (따옴표 없음, **JSON 아님**)
3. Gemini는 도구 결과를 `functionResponse`(Map)로 보내야 해서 `GoogleGenAiChatModel.parseJsonToMap()`이 결과를 JSON으로 파싱합니다. → 첫 글자 `이`에서 실패
- 즉 **Spring AI 기본 예외 처리 + Gemini 어댑터의 조합 문제**입니다. Ollama는 결과를 문자열 그대로 보내서 이 에러가 나지 않습니다.
- 팁: 스택트레이스에서 **어느 모델 클래스인지** 먼저 봅니다. `GoogleGenAiChatModel`이 찍혀 있으면 Ollama가 아니라 Gemini로 호출된 것입니다.

**해결 방법**

| 방법 | 코드 |
|---|---|
| ① 예외 대신 **값으로 반환** (가장 간단) | `return "조회할 수 없는 지역";` → 정상 반환이라 JSON으로 직렬화됩니다 |
| ② 예외 메시지를 JSON으로 바꾸는 `ToolExecutionExceptionProcessor` 빈 등록 | 아래 코드. 자동 구성이 `@ConditionalOnMissingBean`이라 내 빈이 대신 쓰입니다 |

```java
@Configuration
public class ToolConfig {

    private final JsonMapper jsonMapper = JsonMapper.builder().build();   // tools.jackson.databind.json.JsonMapper

    @Bean
    public ToolExecutionExceptionProcessor toolExecutionExceptionProcessor() {
        return ex -> jsonMapper.writeValueAsString(
                Map.of("error", String.valueOf(ex.getCause().getMessage())));
    }
}
```
- 결과가 `{"error":"이 지역은 조회할 수 없습니다"}`가 되어 Gemini도 파싱할 수 있고, 모델이 에러 내용을 보고 답합니다.
- 주의: 기본 구현에 있던 "`RuntimeException`이 아니면 다시 던지기" 같은 처리는 빠집니다. 학습용으로는 충분합니다.

---

이전: [[Spring AI 05 Memory]] / 다음: [[Spring AI 07 Embedding]] / 목차: [[Spring AI 학습 로드맵]]
