# Spring AI 04 Streaming: 답변을 실시간으로 흘려받기

> 패키지: `com.brunosong.springai.streaming`
> 버전: Spring Boot 4.1.2 / Spring AI 2.0.2 / Reactor 3.8 (Spring AI가 함께 가져옴, 의존성 추가 불필요)
> 모델: Ollama 추천 (로컬이라 느려서 스트리밍 효과가 잘 보입니다)
> 아키텍처: 헥사고날 **미적용**
> 선행: [[Spring AI 03 Structured Output]]
> Flux/Mono가 낯설다면 먼저: [[Reactor와 WebFlux (Flux, Mono)]]
> 상태: **진행 중** (실습 전 가이드. 실습을 마치면 결과와 겪은 문제를 채웁니다)

---

## 이 장에서 배우는 것

1. `call()`과 `stream()`의 차이
2. `Flux`로 스트리밍 응답 받기
3. SSE로 브라우저에 실시간 전달하기
4. 청크가 어떻게 쪼개져서 오는지 관찰하기
5. 스트리밍에서 토큰 사용량 받기
6. 조각을 모아서 전체 답변 만들기, 중간 취소 처리하기

---

## 용어 정리

| 용어                                             | 설명                                                                            |
| ---------------------------------------------- | ----------------------------------------------------------------------------- |
| **스트리밍** (Streaming)                           | 결과를 한 번에 주지 않고 **만들어지는 대로 조금씩** 흘려보내는 방식                                      |
| **청크** (Chunk)                                 | 스트리밍으로 한 번에 도착하는 조각. 보통 토큰 몇 개 정도입니다.                                           |
| **TTFT** (Time To First Token)                 | 요청 후 **첫 글자가 도착하기까지** 걸린 시간. 사용자가 느끼는 속도를 좌우합니다.                               |
| **블로킹** (Blocking)                             | 결과가 올 때까지 스레드가 **멈춰서 기다리는** 방식. `call()`이 이렇습니다.                                |
| **논블로킹** (Non-blocking)                        | 기다리지 않고, 결과가 도착하면 그때 처리하는 방식                                                  |
| **리액티브 프로그래밍**                                 | 데이터가 "도착하면 반응하는" 방식의 프로그래밍. 논블로킹을 코드로 표현하는 방법입니다.                              |
| **Reactor**                                    | 스프링이 쓰는 리액티브 라이브러리. `Flux`와 `Mono`를 제공합니다. (`reactor.core.publisher`)          |
| **Flux\<T>**                                   | 0개 **이상**의 값이 **시간에 따라** 하나씩 도착하는 흐름. 스트리밍 결과 타입입니다.                           |
| **Mono\<T>**                                   | 0개 또는 **1개**의 값이 나중에 도착하는 흐름                                                  |
| **구독** (Subscribe)                             | Flux에 "값이 오면 나에게 줘"라고 등록하는 것. **구독하기 전에는 아무 일도 일어나지 않습니다.** (AI 호출도 안 됨)       |
| **연산자** (Operator)                             | Flux에 붙여서 흐름을 가공하는 메서드. `doOnNext`, `map`, `collectList` 등                    |
| **`doOnNext` / `doOnComplete` / `doOnCancel`** | 값이 올 때 / 흐름이 끝났을 때 / 구독이 취소됐을 때 실행할 동작을 붙이는 연산자. 값은 바꾸지 않고 **엿보기만** 합니다. (로그용) |
| **`collectList`**                              | Flux의 모든 값을 모아서 `Mono<List<T>>` 하나로 만드는 연산자. 끝날 때까지 기다립니다.                     |
| **SSE** (Server-Sent Events)                   | 서버가 HTTP 연결 하나를 열어 둔 채 클라이언트에게 데이터를 계속 밀어 보내는 표준 방식. 서버 → 클라이언트 **단방향**입니다.    |
| **`text/event-stream`**                        | SSE의 응답 형식(MIME 타입). 각 메시지는 `data: 내용` 줄과 빈 줄로 구분됩니다.                          |
| **EventSource**                                | 브라우저에 내장된 SSE 수신용 JavaScript API. 연결이 끊기면 **자동으로 재연결**합니다.                     |
| **`curl -N`**                                  | curl의 출력 버퍼링을 끄는 옵션. 이게 없으면 스트리밍이어도 끝날 때 한 번에 보입니다.                            |

---

## 1. 왜 필요한가?

```
call()   : [........ 5초 대기 ........] "블랙홀은 중력이 매우 강해서 빛조차..."  (한 번에)
stream() : "블랙홀" → "은 중력" → "이 매우" → "강해서" → ...                    (생기는 대로)
```

- LLM은 답을 **토큰 하나씩 순서대로** 만듭니다. 그래서 전부 만들 때까지 기다릴 필요 없이, 만들어진 토큰부터 보낼 수 있습니다.
- **전체 시간은 거의 같습니다.** 달라지는 것은 **첫 글자가 보이는 시간(TTFT)**입니다.
- 사용자는 5초 동안 빈 화면을 보는 것보다, 0.5초 만에 글자가 흐르기 시작하는 쪽을 훨씬 빠르다고 느낍니다.

### `call()` vs `stream()`

|             | `call()`                     | `stream()`                           |
| ----------- | ---------------------------- | ------------------------------------ |
| 반환          | `String`, `ChatResponse`, 객체 | `Flux<String>`, `Flux<ChatResponse>` |
| 방식          | 블로킹 (다 올 때까지 대기)             | 논블로킹 (오는 대로 처리)                      |
| `.entity()` | 가능                           | 없음 (JSON이 중간에 완성되지 않음)             |
| 어울리는 곳      | 결과를 로직에 쓸 때 (분류, 추출)         | 사람이 읽는 긴 답변 (채팅 UI)                  |

---

## 2. 실습 1: 스트리밍으로 받기

```java
package com.brunosong.springai.streaming;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.*;
import reactor.core.publisher.Flux;

@RestController
@RequestMapping("/streaming")
public class StreamingController {

    private final ChatClient ollama;

    public StreamingController(@Qualifier("ollamaChatClient") ChatClient ollama) {
        this.ollama = ollama;
    }

    @GetMapping(value = "/chat", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> chat(@RequestParam String q) {
        return ollama.prompt()
                .user(q)
                .stream()      // ← call() 대신
                .content();    // ← Flux<String>
    }
}
```

### 실행

```
브라우저: http://localhost:8080/streaming/chat?q=블랙홀에 대해 자세히 설명해줘
터미널  : curl -N "http://localhost:8080/streaming/chat?q=블랙홀에 대해 자세히 설명해줘"
```

### 흐름

```
GET /streaming/chat
      │
      ▼
컨트롤러가 Flux<String>을 반환  ← 아직 AI 호출 안 됨 (만들기만 함)
      │
      ▼
스프링 MVC가 Flux를 구독        ← 이때 AI 호출 시작
      │
      ▼  청크가 올 때마다
data:블랙홀
data:은 중력
data:이 매우
...                             ← HTTP 연결을 열어 둔 채 계속 전송
      │
      ▼
Flux 완료 → 연결 종료
```

### 포인트
- `produces = MediaType.TEXT_EVENT_STREAM_VALUE`는 **SSE로 보내라**는 표시입니다.
- 우리 프로젝트는 Spring MVC(서블릿)인데도 `Flux`를 반환할 수 있습니다. 클래스패스에 Reactor가 있으면 스프링 MVC가 Flux를 구독해서 응답으로 흘려보내 줍니다.

### 실험해 보기
1. basic의 `/basic/ollama`(`call()`)와 같은 질문을 보내서 **첫 글자가 보이기까지의 시간**을 비교합니다.
2. `produces = ...`를 지우고 호출해 봅니다. 응답 형식이 어떻게 달라지는지, 여전히 흘러나오는지 확인합니다.

---

## 3. 실습 2: 청크가 쪼개지는 모양 보기

```java
@GetMapping(value = "/chat/log", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> chatWithLog(@RequestParam String q) {
    return ollama.prompt()
            .user(q)
            .stream()
            .content()
            .doOnNext(chunk -> log.info("chunk = [{}]", chunk))
            .doOnComplete(() -> log.info("완료"));
}
```

- `doOnNext`는 값을 바꾸지 않고 **엿보기만** 합니다. 로그를 찍어도 클라이언트로 가는 내용은 그대로입니다.
- 청크를 `[ ]`로 감싸서 찍으면 앞뒤 공백까지 보입니다.

### 실험해 보기
- 단어 단위로 오는지, 글자 단위로 오는지 확인합니다.
- 한국어 질문과 영어 질문을 각각 보내서, **한국어가 더 잘게 쪼개지는지** 비교합니다. (토큰이 어떻게 나뉘는지 감이 옵니다)
- 같은 질문을 Gemini로도 보내서 청크 크기를 비교합니다.

---

## 4. 실습 3: 브라우저 화면에서 ChatGPT처럼 보기

`src/main/resources/static/stream.html`

```html
<!DOCTYPE html>
<html lang="ko">
<head><meta charset="UTF-8"><title>Streaming</title></head>
<body>
<input id="q" value="블랙홀에 대해 설명해줘" size="40">
<button onclick="ask()">질문</button>
<pre id="out" style="white-space: pre-wrap"></pre>

<script>
function ask() {
  const out = document.getElementById('out');
  out.textContent = '';
  const q = encodeURIComponent(document.getElementById('q').value);
  const es = new EventSource('/streaming/chat?q=' + q);

  es.onmessage = e => out.textContent += e.data;  // 청크가 올 때마다 이어 붙이기
  es.onerror   = () => es.close();               // 스트림이 끝나면 연결 닫기
}
</script>
</body>
</html>
```

```
http://localhost:8080/stream.html
```

### 포인트
- `src/main/resources/static` 아래 파일은 스프링 부트가 **자동으로 서빙**합니다. 컨트롤러가 필요 없습니다.
- `EventSource`는 GET 요청만 보낼 수 있습니다. 그래서 질문을 쿼리 파라미터로 넘깁니다.
- `encodeURIComponent`로 한글과 공백을 URL에 안전하게 넣습니다.
- 서버가 스트림을 끝내면 브라우저 입장에서는 "연결이 끊긴 것"이라 `onerror`가 호출됩니다. 이때 `close()`로 닫습니다.

### 실험해 보기
- `es.onerror = () => es.close();`를 지워 봅니다.
  → EventSource는 연결이 끊기면 **자동으로 재연결**하므로, 같은 질문이 **반복해서** 다시 전송됩니다. 서버 로그로 확인해 봅니다. (토큰 낭비의 대표적인 실수)

---

## 5. 실습 4: 스트리밍에서 토큰 사용량 받기

```java
@GetMapping(value = "/chat/usage", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> chatWithUsage(@RequestParam String q) {
    return ollama.prompt()
            .user(q)
            .stream()
            .chatResponse()                                      // Flux<ChatResponse>
            .doOnNext(r -> log.info("usage = {}", r.getMetadata().getUsage()))
            .map(r -> r.getResult() == null ? ""                 // 텍스트만 꺼내서 전달
                    : r.getResult().getOutput().getText());
}
```

- `.content()`는 텍스트만 줍니다. 메타데이터가 필요하면 `.chatResponse()`로 받습니다.
- **청크마다** `ChatResponse`가 하나씩 옵니다.
- `map`으로 `ChatResponse` → `String`으로 바꿔서 클라이언트에는 텍스트만 보냅니다.
- 마지막 청크에는 텍스트 없이 메타데이터만 올 수 있어서 `getResult()`가 비어 있는 경우를 대비했습니다.

### 실험해 보기
- 토큰 수가 **어느 청크에** 들어 있는지(처음? 매번? 마지막만?) 로그로 확인합니다.
- Gemini와 Ollama가 다르게 줄 수 있으니 둘 다 비교합니다.

---

## 6. 실습 5: 끝까지 모아서 하나로 만들기

```java
@GetMapping("/chat/collect")
public Mono<String> chatCollect(@RequestParam String q) {
    return ollama.prompt()
            .user(q)
            .stream()
            .content()
            .collectList()                            // Mono<List<String>>
            .map(chunks -> String.join("", chunks));  // Mono<String>
}
```

- 서버에서 **전체 답변**이 필요할 때(DB 저장, 후처리) 씁니다.
- 반환 타입이 `Flux<String>`에서 `Mono<String>`으로 바뀝니다. **값이 하나**가 됐기 때문입니다.

### 생각해 보기
실습 1과 무엇이 다를까요? 모으는 동안 사용자는 무엇을 보고 있을까요?

<details>
<summary>답 보기</summary>

다 모일 때까지 아무것도 보내지 않으므로, 사용자 입장에서는 `call()`과 똑같습니다. **스트리밍의 장점이 사라집니다.**
사용자에게는 흘려보내면서 서버에서 전체도 저장하고 싶다면, 흘려보내는 Flux에 `doOnNext`로 조각을 `StringBuilder`에 모으고 `doOnComplete`에서 저장하는 식으로 처리합니다.

</details>

---

## 7. 실습 6: 중간에 끊으면?

```java
.content()
.doOnCancel(() -> log.info("클라이언트가 연결을 끊음"))
```

- 긴 답을 요청하고 **도중에 브라우저 탭을 닫아** 봅니다.
- 로그가 찍히면 구독 취소가 전달된 것입니다.
- 사용자가 떠났는데도 AI가 계속 답을 만들면 토큰이 낭비됩니다. 리액티브 방식은 **취소가 AI 호출까지 거슬러 올라가** 전달될 수 있다는 점이 장점입니다.

---

## 8. 자주 하는 실수

| 증상 | 원인 / 해결 |
|---|---|
| `.stream()` 뒤에 `.entity()`가 없음 | 스트리밍은 조각으로 와서 JSON이 중간에 완성되지 않습니다. → 객체가 필요하면 `call()`을 쓰거나 다 모은 뒤 변환 |
| 서비스에서 Flux를 만들었는데 AI가 호출되지 않음 | **구독하지 않았습니다.** 컨트롤러에서 반환하면 스프링이 구독해 주지만, 만들고 버리면 아무 일도 안 일어납니다. |
| curl로 호출하면 끝날 때 한 번에 나옴 | `-N` 옵션이 없습니다. |
| 브라우저 주소창에 `data:...`가 그대로 보임 | SSE 원본 형식이라 정상입니다. 화면용은 `EventSource`(실습 3)를 씁니다. |
| 같은 질문이 계속 반복 호출됨 | `EventSource`의 자동 재연결. → 스트림이 끝나면 `es.close()` |
| 스트리밍인데 한 번에 모아서 옴 | `collectList()` 같은 모으는 연산자를 썼거나, `produces`를 지정하지 않았습니다. |

---

## 9. 확인 문제

1. `call()`과 `stream()`의 전체 응답 시간은 크게 다를까요? 그럼 스트리밍은 무엇을 개선하나요?
2. `Flux`와 `Mono`의 차이는?
3. 컨트롤러에서 `Flux`를 반환하기 전, 만들기만 한 시점에 AI 호출이 일어날까요?
4. `produces = MediaType.TEXT_EVENT_STREAM_VALUE`는 무슨 뜻인가요?
5. `collectList()`를 붙이면 사용자 체감은 어떻게 되나요?
6. EventSource에서 `es.close()`를 빼먹으면 어떤 문제가 생기나요?

<details>
<summary>정답 보기</summary>

1. 거의 같습니다. 스트리밍은 **첫 글자가 보이는 시간(TTFT)**을 줄여서 체감 속도를 개선합니다.
2. `Flux`는 0개 이상의 값이 시간에 따라 오는 흐름이고, `Mono`는 0개 또는 1개의 값입니다.
3. 일어나지 않습니다. 구독해야 시작합니다. 컨트롤러가 반환한 뒤 스프링이 구독할 때 호출됩니다.
4. 응답을 SSE(`text/event-stream`) 형식으로 보내라는 뜻입니다. 청크마다 `data:` 줄로 흘려보냅니다.
5. 다 모일 때까지 아무것도 안 보내므로 `call()`과 같아집니다. 스트리밍의 장점이 사라집니다.
6. 서버가 스트림을 끝내도 EventSource가 자동으로 재연결해서 같은 요청을 반복 전송합니다. 토큰이 낭비됩니다.

</details>

---

## 10. 실습 체크리스트

- [x] 실습 1: `stream().content()` + SSE
- [ ] 실습 2: `doOnNext`로 청크 관찰
- [ ] 실습 3: `stream.html` + EventSource
- [ ] 실습 4: `stream().chatResponse()`로 토큰 사용량
- [ ] 실습 5: `collectList()`로 모으기
- [ ] 실습 6: `doOnCancel`로 중간 취소 확인

## 11. 내가 부딪힌 것

> 실습하면서 채웁니다.

---

← 이전: [[Spring AI 03 Structured Output]] / → 다음: [[Spring AI 05 Memory]] / 목차: [[Spring AI 학습 로드맵]]
