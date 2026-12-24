# Reactor와 WebFlux (Flux, Mono)

> 한 줄 정의: **Flux와 Mono는 "값이 나중에, 시간에 따라 도착하는 것"을 표현하는 타입**이다. Flux는 0~N개, Mono는 0~1개.
> 어디서 썼나: [[Spring AI 04 Streaming]] (`ChatClient.stream()`이 `Flux<String>`을 반환)
> 버전: Reactor 3.8 / Spring Framework 7 / Spring Boot 4
> 함께 보기: [[자바 스트림]]

---

## 용어 정리

| 용어 | 설명 |
|---|---|
| **동기** (Synchronous) | 작업을 시키고 **끝날 때까지 기다렸다가** 다음 줄로 넘어가는 방식 |
| **비동기** (Asynchronous) | 작업을 시켜 두고 **기다리지 않고** 다음 일을 하다가, 끝나면 결과를 받는 방식 |
| **블로킹** (Blocking) | 결과를 기다리는 동안 **스레드가 멈춰서 아무것도 못 하는** 상태 |
| **논블로킹** (Non-blocking) | 기다리는 동안 스레드가 **다른 일을 할 수 있는** 방식 |
| **리액티브 프로그래밍** | 데이터가 "도착하면 반응하는" 방식으로 코드를 짜는 것. 비동기, 논블로킹을 코드로 표현하는 방법이다. |
| **Reactive Streams** | 리액티브 라이브러리들이 따르는 **표준 인터페이스 4개** (Publisher, Subscriber, Subscription, Processor). Java 9의 `java.util.concurrent.Flow`도 같은 내용이다. |
| **Reactor** | Reactive Streams를 구현한 라이브러리. 스프링이 쓴다. `Flux`, `Mono`를 제공한다. |
| **WebFlux** | Reactor 위에서 동작하는 스프링의 **리액티브 웹 프레임워크**. Spring MVC의 리액티브 버전이다. |
| **Publisher** (발행자) | 데이터를 내보내는 쪽. `Flux`와 `Mono`가 Publisher다. |
| **Subscriber** (구독자) | 데이터를 받는 쪽 |
| **구독** (Subscribe) | Subscriber가 Publisher에 "값을 보내 줘"라고 연결하는 것. **구독해야 비로소 일이 시작된다.** |
| **시그널** (Signal) | Publisher가 Subscriber에게 보내는 신호. `onNext`(값), `onComplete`(정상 종료), `onError`(에러 종료) |
| **연산자** (Operator) | Flux/Mono에 붙여서 흐름을 가공하는 메서드 (`map`, `filter`, `flatMap` 등) |
| **콜드 퍼블리셔** (Cold Publisher) | **구독할 때마다 처음부터 새로** 실행되는 Publisher. 대부분의 Flux/Mono가 이렇다. |
| **백프레셔** (Backpressure) | 받는 쪽이 "n개만 보내 줘"라고 **속도를 조절**하는 것. 보내는 쪽이 너무 빨라 받는 쪽이 넘치는 것을 막는다. |
| **이벤트 루프** (Event Loop) | 적은 수의 스레드가 여러 요청을 번갈아 처리하는 방식. Netty, Node.js가 이렇다. |
| **스케줄러** (Scheduler) | Reactor에서 작업을 **어느 스레드에서** 실행할지 정하는 것 |

---

## 1. 왜 이런 게 필요한가

### 1-1. 기존 방식 (Spring MVC, 블로킹)

```java
String answer = chatClient.prompt().user(q).call().content();   // 5초 동안 스레드가 멈춤
```

```
요청 1 ─ [스레드 1] ███████████ 대기 중 ███████████ → 응답
요청 2 ─ [스레드 2] ███████████ 대기 중 ███████████ → 응답
요청 3 ─ [스레드 3] ███████████ 대기 중 ███████████ → 응답
...
요청 201 ─ 스레드가 없음! 대기열에서 기다림
```

- Spring MVC(톰캣)는 **요청 하나에 스레드 하나**를 배정한다. (Thread per Request, 톰캣 기본 최대 200개)
- AI 응답, 외부 API, DB를 기다리는 동안 스레드는 **아무 일도 안 하면서 자리만 차지**한다.
- 스레드는 메모리를 많이 써서 무한정 늘릴 수 없다.

### 1-2. 리액티브 방식 (논블로킹)

```
[스레드 1] 요청1 보냄 → 요청2 보냄 → 요청3 보냄 → (요청1 응답 도착) 처리 → (요청3 응답 도착) 처리 ...
```

- 기다리는 동안 스레드를 **놓아준다.** 결과가 도착하면 그때 다시 처리한다.
- 적은 스레드로 많은 요청을 처리할 수 있다.
- 대신 "결과가 **나중에** 온다"는 것을 코드로 표현할 방법이 필요하다. → 그게 **Flux와 Mono**다.

---

## 2. Flux와 Mono

### 2-1. 타입별 비교

| 타입                     | 값 개수     | 언제 값이 있나     | 비유                  |
| ---------------------- | -------- | ------------ | ------------------- |
| `T`                    | 1개       | 지금           | 손에 든 물건             |
| `Optional<T>`          | 0~1개     | 지금           | 상자 (비어 있을 수도)       |
| `List<T>`              | 0~N개     | 지금           | 이미 다 담긴 바구니         |
| `CompletableFuture<T>` | 1개       | **나중에**      | 택배 송장               |
| **`Mono<T>`**          | **0~1개** | **나중에**      | 택배 송장 (안 올 수도 있음)   |
| **`Flux<T>`**          | **0~N개** | **나중에, 하나씩** | 유튜브 라이브 방송, 컨베이어 벨트 |

**Mono는 "나중에 오는 Optional", Flux는 "나중에 하나씩 오는 List"**라고 생각하면 된다.

### 2-2. 언제 무엇을 쓰나

| 상황             | 타입                         |
| -------------- | -------------------------- |
| 회원 한 명 조회      | `Mono<Member>`             |
| 저장 후 결과 없음     | `Mono<Void>`               |
| 회원 목록 조회       | `Flux<Member>`             |
| **AI 답변 스트리밍** | `Flux<String>` (청크가 하나씩 옴) |
| AI 답변을 다 모은 결과 | `Mono<String>`             |

### 2-3. 시그널: Flux가 보내는 신호

Flux는 Subscriber에게 세 종류의 신호를 보낸다.

```
Flux<String> : ──"블랙홀"──"은"──"중력이"──"강해"──|      ← | = onComplete (정상 끝)
                  onNext    onNext  onNext    onNext

에러가 나면  : ──"블랙홀"──"은"──X                       ← X = onError (에러로 끝, 이후 값 없음)

Mono<String> : ────────────"전체 답변"──|                ← 값 최대 1개 + 끝

빈 Mono      : ──────────|                               ← 값 없이 끝 (Optional.empty()와 비슷)
```

- 규칙: `onNext`가 **0번 이상** → 마지막에 `onComplete` 또는 `onError` 중 **하나만**
- 에러나 완료가 오면 **그 뒤로는 아무 값도 오지 않는다.**

---

## 3. 가장 중요한 개념: 구독하기 전에는 아무 일도 안 일어난다

### 3-1. Flux는 "계획서"다

```java
Flux<String> flux = chatClient.prompt().user(q).stream().content();
// ↑ 이 시점에 AI 호출? 안 함. "이렇게 호출할 거야"라는 계획만 만든 것
```

`Flux`를 만드는 것은 **요리 레시피를 쓰는 것**과 같다. 레시피를 써도 요리는 안 된다.
**구독(subscribe)**하는 순간 요리가 시작된다.

### 3-2. 직접 확인한 결과

아래 코드를 프로젝트 클래스패스(Reactor 3.8)로 실제 실행해 봤다.

```java
System.out.println("1) 만들기");
Flux<String> f = Flux.defer(() -> {
            System.out.println(">> 실제 작업 실행 (AI 호출이라 생각)");
            return Flux.just("A", "B", "C");
        })
        .doOnSubscribe(s -> System.out.println("onSubscribe"))
        .doOnNext(v -> System.out.println("onNext " + v))
        .doOnComplete(() -> System.out.println("onComplete"));

System.out.println("2) 아직 아무 일도 없음. 구독 1회");
f.subscribe();

System.out.println("3) 구독 2회");
f.subscribe();
```

```
1) 만들기
2) 아직 아무 일도 없음. 구독 1회
   >> 실제 작업 실행 (AI 호출이라 생각)     ← 구독하고 나서야 실행됨
   onSubscribe
   onNext A
   onNext B
   onNext C
   onComplete
3) 구독 2회
   >> 실제 작업 실행 (AI 호출이라 생각)     ← 구독할 때마다 처음부터 다시 실행!
   onSubscribe
   onNext A
   ...
```

### 3-3. 여기서 나오는 두 가지 교훈

| 교훈                      | Spring AI에서의 의미                                      |
| ----------------------- | ---------------------------------------------------- |
| **구독 안 하면 실행 안 됨**      | 서비스에서 `Flux`를 만들고 반환하지 않거나 버리면 **AI 호출 자체가 안 일어난다.** |
| **구독할 때마다 다시 실행됨** (콜드) | 같은 `Flux`를 두 번 구독하면 **AI를 두 번 호출**한다. 토큰도 두 배로 나간다.  |

> 그럼 컨트롤러에서 `Flux`를 반환하면 누가 구독하나? → **스프링이 구독해 준다.** (5장 참고)

---

## 4. 자주 쓰는 연산자

연산자는 [[자바 스트림]]과 거의 같은 느낌이다. 차이는 **값이 지금 다 있느냐, 나중에 하나씩 오느냐**뿐이다.

### 4-1. 변환과 필터

```java
Flux.just(1, 2, 3, 4)
    .filter(i -> i % 2 == 0)     // 2, 4
    .map(i -> i * 10)            // 20, 40
```

| 연산자 | 하는 일 | 자바 스트림 대응 |
|---|---|---|
| `map` | 값을 다른 값으로 바꿈 (동기 변환) | `map` |
| `filter` | 조건에 맞는 값만 통과 | `filter` |
| `take(n)` | 앞의 n개만 받고 **나머지는 취소** | `limit` |
| `collectList()` | 전부 모아서 `Mono<List<T>>` 하나로 | `collect(toList())` |
| `reduce` | 하나로 합침 | `reduce` |
| `flatMap` | 값마다 **또 다른 Flux/Mono**를 만들어 펼침 (비동기 변환) | `flatMap` |

### 4-2. `map` vs `flatMap`: 가장 많이 헷갈리는 것

```java
// map: 값 → 값 (바로 바꿀 수 있을 때)
Mono<String> upper = Mono.just("hello").map(String::toUpperCase);

// flatMap: 값 → Mono/Flux (바꾸는 데 또 기다려야 할 때. 예: 또 다른 API 호출)
Mono<Member> member = Mono.just(1L).flatMap(id -> memberRepository.findById(id)); // findById가 Mono를 반환
```

`map`에 `Mono`를 반환하는 함수를 넣으면 `Mono<Mono<Member>>`처럼 **겹쳐 버린다.** 그걸 펼쳐 주는 게 `flatMap`이다.

### 4-3. 엿보기 (doOnXxx): 값은 안 바꾸고 로그만

| 연산자 | 언제 실행되나 |
|---|---|
| `doOnSubscribe` | 구독이 시작될 때 |
| `doOnNext` | 값이 하나 올 때마다 |
| `doOnComplete` | 정상적으로 끝났을 때 |
| `doOnError` | 에러로 끝났을 때 |
| `doOnCancel` | 구독자가 **중간에 취소**했을 때 (브라우저 탭 닫기, `take` 등) |
| `doFinally` | 완료, 에러, 취소 중 무엇이든 끝났을 때 |

### 4-4. 에러 처리

```java
Flux.just(1, 2, 0, 4)
    .map(i -> 10 / i)
    .subscribe(
        v -> System.out.println(v),            // onNext
        e -> System.out.println("error: " + e), // onError
        () -> System.out.println("complete")    // onComplete
    );
```

실제 실행 결과:
```
10
5
error: java.lang.ArithmeticException: / by zero     ← 여기서 끝. 4는 처리되지 않고 complete도 안 옴
```

| 연산자 | 하는 일 |
|---|---|
| `onErrorReturn(값)` | 에러가 나면 기본값 하나를 주고 끝낸다. |
| `onErrorResume(e -> ...)` | 에러가 나면 **다른 Flux/Mono로 대체**한다. (예: Gemini 실패 시 Ollama로) |
| `retry(n)` | 에러가 나면 **처음부터 다시 구독**한다. (콜드라서 AI를 다시 호출한다) |
| `timeout(Duration)` | 정해진 시간 안에 값이 안 오면 에러로 만든다. |

### 4-5. 취소: 직접 확인한 결과

```java
Flux.interval(Duration.ofMillis(100))   // 0.1초마다 0, 1, 2, ... 무한히
    .map(i -> "tick" + i)
    .doOnNext(v -> System.out.println(v + " [" + Thread.currentThread().getName() + "]"))
    .doOnCancel(() -> System.out.println("cancel!"))
    .take(3)                            // 3개만 받고 취소
    .blockLast();
```

```
tick0 [parallel-1]
tick1 [parallel-1]
tick2 [parallel-1]
cancel!                 ← take(3)이 3개를 받은 뒤 위쪽에 "그만 보내"라고 취소를 전달
```

- 취소는 **아래(구독자)에서 위(발행자)로** 거슬러 올라간다.
- Spring AI 스트리밍에서 사용자가 탭을 닫으면, 이 취소가 AI 호출까지 전달되어 생성을 멈출 수 있다.
- 스레드 이름이 `main`이 아니라 `parallel-1`인 것도 눈여겨보자. `interval`은 Reactor의 **스케줄러 스레드**에서 실행된다. (7장)

---

## 5. Spring MVC에서 Flux를 반환하면 무슨 일이 일어나나

우리 Spring AI 프로젝트는 **WebFlux가 아니라 Spring MVC**다. 그런데도 컨트롤러에서 `Flux`를 반환할 수 있다.

```java
@GetMapping(value = "/chat", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> chat(@RequestParam String q) {
    return ollama.prompt().user(q).stream().content();
}
```

```
① 톰캣 스레드가 컨트롤러 실행 → Flux(계획서) 반환           ← 아직 AI 호출 안 됨
② 스프링 MVC가 반환값이 Flux인 것을 보고 "비동기 응답" 모드로 전환
③ 스프링이 Flux를 구독                                      ← 이때 AI 호출 시작
④ 톰캣 스레드는 반납됨 (다른 요청 처리하러 감)
⑤ 청크가 도착할 때마다 응답에 data: 줄로 써서 내보냄
⑥ onComplete가 오면 응답 종료
```

- 스프링 MVC는 클래스패스에 Reactor가 있으면 `Flux`/`Mono` 반환을 지원한다.
- 서블릿의 **비동기 요청 처리**(Servlet Async) 기능을 이용해서, 응답이 끝날 때까지 스레드를 붙잡고 있지 않는다.

### WebFlux와 Spring MVC 비교

|                        | Spring MVC                | Spring WebFlux                    |
| ---------------------- | ------------------------- | --------------------------------- |
| 기반                     | 서블릿 (톰캣)                  | Reactor + Netty (기본)              |
| 스레드 모델                 | 요청당 스레드 1개                | 이벤트 루프 (적은 스레드)                   |
| 컨트롤러 반환                | 보통 값, `Flux`/`Mono`도 가능   | `Flux`/`Mono`가 기본                 |
| 블로킹 코드 (JPA, `call()`) | 괜찮음                       | 주의: 이벤트 루프 스레드를 막으면 **서버 전체가 느려짐** |
| 의존성                    | `spring-boot-starter-web` | `spring-boot-starter-webflux`     |

> 우리 프로젝트에는 `spring-webflux` jar도 들어 있다. Spring AI가 HTTP 호출용 `WebClient`를 쓰기 때문에 함께 딸려 온 것이다.
> **둘 다 있으면 스프링 부트는 Spring MVC로 동작한다.** 그래서 우리 앱은 톰캣 위의 MVC 앱이다.

---

## 6. `block()`: 리액티브를 동기로 바꾸기

```java
String answer = mono.block();                 // 값이 올 때까지 기다림
List<String> all = flux.collectList().block();
```

- 구독하고 **결과가 올 때까지 현재 스레드를 멈춘다.** 즉 리액티브를 포기하고 동기로 돌아간다.
- Spring MVC나 테스트 코드에서는 써도 되지만, **WebFlux의 이벤트 루프 스레드에서는 쓰면 안 된다.** (Reactor가 예외를 던진다)
- 사실 Spring AI의 `call()`도 내부적으로는 이렇게 기다리는 블로킹 방식이다.

---

## 7. 어느 스레드에서 실행되나 (스케줄러)

- 기본적으로 Flux는 **구독한 스레드**에서 실행된다. (3-2 결과의 `main`)
- `interval`, `delayElements` 같은 시간 관련 연산자는 Reactor의 `parallel` 스케줄러에서 실행된다. (4-5 결과의 `parallel-1`)
- 직접 바꾸고 싶으면 다음 연산자를 쓴다.
  - `subscribeOn(Schedulers.boundedElastic())`: **구독(시작)**을 다른 스레드에서
  - `publishOn(Schedulers.boundedElastic())`: **그 아래 연산자들**을 다른 스레드에서
  - `boundedElastic`은 블로킹 작업을 격리할 때 쓰는 스레드 풀이다.
- 학습 단계에서는 "Flux 안의 코드가 `main`이나 톰캣 스레드가 아닌 곳에서 돌 수 있다" 정도만 기억하면 된다.

---

## 8. Spring AI에서 다시 보기

```java
Flux<String> flux = ollama.prompt().user(q).stream().content();
```

| 개념 | Spring AI에서 |
|---|---|
| Publisher | `stream().content()`가 돌려준 `Flux<String>` |
| 구독 | 컨트롤러가 반환하면 스프링이 구독 → **이때 Ollama에 HTTP 요청** |
| onNext | 청크(토큰 몇 개)가 도착할 때마다 |
| onComplete | AI가 답을 다 만들었을 때 |
| onError | 연결 실패, 사용량 초과(429) 등 |
| 취소 | 사용자가 탭을 닫음 → AI 호출 중단 가능 |
| 콜드 | 같은 Flux를 두 번 구독하면 **AI 두 번 호출** |
| `collectList()` | 청크를 다 모아 `Mono<List<String>>` → 스트리밍 효과 사라짐 |

---

## 9. 자주 하는 실수

| 실수 | 결과 |
|---|---|
| Flux를 만들고 반환하지도, 구독하지도 않음 | 아무 일도 안 일어남. AI 호출도 안 됨 |
| 같은 Flux를 로그용으로 한 번, 응답용으로 한 번 구독 | 작업이 두 번 실행됨 (AI 두 번 호출) → 로그는 `doOnNext`로 |
| `map` 안에서 Mono를 반환 | `Mono<Mono<T>>`가 됨 → `flatMap` 사용 |
| `doOnNext` 안에서 값을 바꾸려 함 | 바뀌지 않음. `doOnXxx`는 엿보기 전용 → `map` 사용 |
| WebFlux 이벤트 루프에서 `block()`이나 JPA 호출 | 이벤트 루프가 막혀 서버 전체가 느려짐 (`block()`은 예외 발생) |
| `subscribe()`를 빈 손으로 호출 | 에러가 나도 처리할 곳이 없어 로그만 남고 묻힘 → 에러 콜백을 넘기거나 `doOnError` |

---

## 10. 면접에서 나올 질문

**Q. Flux와 Mono의 차이는?**
A. 둘 다 Reactor의 Publisher로 비동기 데이터 흐름을 표현한다. Mono는 0~1개, Flux는 0~N개의 값을 낸다. 단건 조회는 Mono, 목록이나 스트리밍은 Flux를 쓴다.

**Q. Flux를 만들기만 하면 실행되나?**
A. 안 된다. Reactor는 구독해야 실행이 시작된다(lazy). 그리고 대부분 콜드 퍼블리셔라 구독할 때마다 처음부터 다시 실행된다. 그래서 같은 Flux를 두 번 구독하면 외부 API도 두 번 호출된다.

**Q. map과 flatMap의 차이는?**
A. map은 값을 동기적으로 다른 값으로 바꾼다. flatMap은 값마다 새로운 Publisher(Mono/Flux)를 만들고 그 결과를 펼쳐서 이어 붙인다. 변환에 또 다른 비동기 호출이 필요하면 flatMap을 쓴다.

**Q. Spring MVC에서도 Flux를 반환할 수 있나?**
A. 가능하다. 스프링 MVC가 Flux를 구독하고 서블릿 비동기 처리로 값을 흘려보낸다. `text/event-stream`으로 지정하면 SSE로 스트리밍된다. 다만 WebFlux처럼 전 구간이 논블로킹은 아니다.

**Q. WebFlux에서 블로킹 코드를 쓰면 왜 안 되나?**
A. WebFlux는 적은 수의 이벤트 루프 스레드로 많은 요청을 처리한다. 그중 하나가 블로킹되면 그 스레드가 맡은 다른 요청들이 모두 멈춘다. 블로킹이 꼭 필요하면 `subscribeOn(Schedulers.boundedElastic())`으로 별도 스레드에 격리한다.

**Q. 백프레셔란?**
A. 구독자가 처리할 수 있는 만큼만 요청(`request(n)`)해서 발행자의 속도를 조절하는 메커니즘이다. 빠른 생산자가 느린 소비자를 넘치게 만드는 것을 막는다.

---

## 11. 공부하다 헷갈렸던 질문

### Q. Mono도 결국 논블로킹인데 한 개만 온다는 거지?

**절반만 맞다.**

**"한 개"는 맞다.** 정확히는 **최대 한 개**(0개 또는 1개)다. 값 하나를 보내면 바로 `onComplete`로 끝난다.

```
Mono : ──값──|        또는   ──|  (빈 Mono)
Flux : ──값──값──값──|
```

하지만 **"논블로킹"은 Mono가 보장해 주는 게 아니다.** Mono와 Flux는 "나중에 값이 온다"는 **약속의 모양(타입)**일 뿐이다.
진짜 논블로킹인지는 **그 안에서 무슨 일을 하느냐**에 달렸다.

```java
// 진짜 논블로킹: WebClient는 응답을 기다리는 동안 스레드를 붙잡지 않는다
Mono<String> a = webClient.get().uri("/api").retrieve().bodyToMono(String.class);

// 겉만 Mono: 구독하는 순간 JDBC가 결과를 받을 때까지 스레드를 멈춘다
Mono<Member> b = Mono.fromCallable(() -> jdbcTemplate.queryForObject(...));
```

`b`도 타입은 똑같이 `Mono`지만, 구독한 스레드는 DB 응답을 기다리며 멈춘다.
이걸 WebFlux의 이벤트 루프에서 구독하면 서버 전체가 느려진다.
그래서 블로킹 작업을 Mono로 감쌀 때는 `subscribeOn(Schedulers.boundedElastic())`으로 **별도 스레드에 격리**한다. (7장)

| 표현                       | 맞나?             |
| ------------------------ | --------------- |
| Mono는 값이 최대 1개다          | O               |
| Mono는 값이 나중에 온다는 것을 표현한다 | O               |
| Mono는 구독해야 실행된다          | O               |
| Mono를 쓰면 무조건 논블로킹이다      | X, 안에서 하는 일에 달렸다 |

> 같은 이유로 Spring AI의 `stream()`이 논블로킹인 것은 Flux를 반환해서가 아니라,
> 내부에서 **논블로킹 HTTP 클라이언트(WebClient)**로 AI를 호출하기 때문이다.

### Q. 그럼 Mono와 CompletableFuture는 뭐가 다르지?

둘 다 "나중에 오는 값 하나"인데 실행 시점이 다르다.

|       | `CompletableFuture`          | `Mono`                                       |
| ----- | ---------------------------- | -------------------------------------------- |
| 실행 시점 | **만드는 순간** 바로 실행 (eager)     | **구독할 때** 실행 (lazy)                          |
| 다시 실행 | 결과를 기억해 두고 재사용               | 구독할 때마다 다시 실행 (콜드)                           |
| 값 없음  | 표현하기 어려움 (`null`)            | 빈 Mono로 자연스럽게 표현                             |
| 취소    | 제한적                          | 구독 취소가 위쪽으로 전달됨                              |
| 연산자   | `thenApply`, `thenCompose` 등 | `map`, `flatMap`, `retry`, `timeout` 등 훨씬 많음 |
