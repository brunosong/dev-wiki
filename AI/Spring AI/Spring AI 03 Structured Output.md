# Spring AI 03 Structured Output: AI의 답을 Java 객체로 받기

> 패키지: `com.brunosong.springai.structured`
> 버전: Spring Boot 4.1.2 / Spring AI 2.0.2
> 아키텍처: 헥사고날 **미적용**
> 선행: [[Spring AI 02 Prompt]]
> 상태: 실습 1, 2, 3, 5 완료 / 실습 4, 6 남음

---

## 이 장에서 배우는 것

1. AI의 답을 `String`이 아니라 **record**로 받기 (`.entity()`)
2. `List<T>` 같은 **제네릭 타입**으로 받기
3. **enum**으로 분류 결과 받기
4. Spring AI가 내부에서 AI에게 붙이는 **형식 지시문** 확인하기
5. 객체와 메타데이터(토큰)를 **함께** 받기 (`.responseEntity()`)
6. 변환 실패를 줄이는 옵션 (`validateSchema`, `useProviderStructuredOutput`)

---

## 용어 정리

| 용어                                | 설명                                                                                               |
| --------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Structured Output**             | AI의 답을 자유로운 문장이 아니라 **정해진 구조(JSON 등)로 받는 것**                                                     |
| **JSON**                          | `{"title": "인터스텔라", "year": 2014}`처럼 키와 값으로 데이터를 표현하는 텍스트 형식                                     |
| **JSON 스키마** (JSON Schema)        | JSON이 **어떤 모양이어야 하는지**(필드 이름, 타입, 필수 여부)를 정의한 명세                                                 |
| **직렬화 / 역직렬화**                    | 객체 → 텍스트(JSON)로 바꾸는 것 / 텍스트(JSON) → 객체로 바꾸는 것                                                    |
| **Jackson**                       | 자바에서 가장 많이 쓰는 JSON 직렬화/역직렬화 라이브러리                                                                |
| **record**                        | 데이터를 담는 용도의 간단한 자바 클래스 (Java 16+). 필드, 생성자, getter, `equals`가 자동으로 생깁니다.                          |
| **enum**                          | 정해진 값 몇 개 중 하나만 가질 수 있는 타입 (`POSITIVE`, `NEGATIVE`, `NEUTRAL`)                                   |
| **제네릭** (Generic)                 | `List<Movie>`처럼 타입을 파라미터로 받는 문법                                                                  |
| **타입 소거** (Type Erasure)          | 자바 제네릭의 타입 정보가 **컴파일 후 사라지는 것**. 런타임에는 `List<Movie>`나 `List<String>`이나 그냥 `List`입니다.               |
| **ParameterizedTypeReference**    | 익명 클래스를 이용해 제네릭 타입 정보를 런타임까지 보존하는 스프링 클래스                                                        |
| **익명 클래스**                        | 이름 없이 그 자리에서 정의하고 바로 만드는 클래스. `new ParameterizedTypeReference<>() {}` 끝의 `{}`가 그것입니다.             |
| **Converter** (`OutputConverter`) | AI의 텍스트 답을 원하는 타입으로 바꿔 주는 Spring AI 클래스 (`BeanOutputConverter` 등)                                |
| **분류** (Classification)           | 입력을 정해진 카테고리 중 하나로 나누는 작업 (감정 분석, 문의 유형 분류 등)                                                    |
| **Advisor**                       | ChatClient 요청/응답 중간에 끼어들어 내용을 가공하는 Spring AI의 확장 지점. 형식 지시를 붙이는 것도 Advisor가 합니다. (→ 09 Advisor 장) |
| **네이티브 Structured Output**        | 형식 지시를 프롬프트 글로 쓰는 대신, **AI API 파라미터로** JSON 스키마를 넘겨 형식을 강제하는 기능                                  |
| **Reasoning 모델**                  | 답하기 전에 "생각하는 과정"을 먼저 출력하는 모델 (qwen3 등). 이 생각 텍스트 때문에 JSON 변환이 깨질 수 있습니다.                           |
| **스키마 검증** (Schema Validation)    | 받은 JSON이 스키마에 맞는지 확인하는 것                                                                         |

---

## 1. 왜 필요한가?

```
String: "인터스텔라는 2014년 영화로, 우주를 좋아하면 추천..."   ← 사람이 읽기 좋음
Movie(title="인터스텔라", year=2014, reason="...")               ← 프로그램이 쓰기 좋음
```

AI의 답을 DB에 저장하거나, 다른 로직의 입력으로 쓰거나, 화면에 필드별로 뿌리려면 **객체**가 필요합니다.

---

## 2. 동작 원리

AI는 결국 **텍스트만** 돌려줍니다. Spring AI가 중간에서 두 가지 일을 합니다.

```
① 요청할 때  : record를 보고 JSON 스키마를 만들어서
               "이 JSON 형식으로만 답해"라는 지시를 user 메시지 끝에 붙인다.
② 응답받을 때: AI가 준 JSON 텍스트를 record로 변환한다. (Jackson)
```

- 2.0.2 소스(`ChatModelCallAdvisor`)를 보면 실제로 `userMessage.getText() + 줄바꿈 + outputFormat` 방식으로 지시를 붙입니다.
- 이 일을 담당하는 클래스가 **`BeanOutputConverter`**입니다.
- 모델이 JSON을 ` ```json ... ``` ` 코드 블록으로 감싸서 주는 경우가 많은데, `MarkdownCodeBlockCleaner`가 자동으로 벗겨 줍니다.

### 제공되는 Converter (`org.springframework.ai.converter`)

| Converter | 결과 타입 |
|---|---|
| `BeanOutputConverter<T>` | record / 클래스 / `List<T>` 등 |
| `ListOutputConverter` | `List<String>` (쉼표로 구분된 목록) |
| `MapOutputConverter` | `Map<String, Object>` |

> `.entity(Movie.class)`를 쓰면 내부에서 `BeanOutputConverter`가 자동으로 쓰입니다. 직접 만들 일은 거의 없습니다.

---

## 3. 실습 1: 객체 하나로 받기

```java
public record Movie(String title, int year, String reason) {}
```

```java
@GetMapping("/movie")
public Movie movie(@RequestParam String genre) {
    return gemini.prompt()
            .user(u -> u.text("{genre} 장르 영화 하나 추천해줘").param("genre", genre))
            .call()
            .entity(Movie.class);     // ← .content() 대신
}
```

```
GET /structured/movie?genre=SF
```

- 브라우저에 **JSON**으로 보입니다. 컨트롤러가 record를 반환하니 스프링이 다시 JSON으로 바꿔 준 것입니다.

---

## 4. 실습 2: 목록(List)으로 받기

```java
.entity(new ParameterizedTypeReference<List<Movie>>() {})
```

- `.entity(List.class)`는 안 됩니다. 자바 제네릭은 런타임에 타입 정보가 사라져서(type erasure) 무엇의 List인지 알 수 없습니다.
- `ParameterizedTypeReference`는 익명 클래스를 이용해 `List<Movie>`라는 타입 정보를 런타임까지 보존합니다.
  (`RestTemplate`, `WebClient`에서 쓰던 것과 같은 클래스입니다: `org.springframework.core.ParameterizedTypeReference`)

---

## 5. 실습 3: enum과 중첩 record로 리뷰 분류하기

### 5-1. 무엇을 만드나

쇼핑몰 리뷰 한 줄을 받아서 **분석 결과를 객체로** 돌려주는 API를 만듭니다.

```
입력: "배송은 느렸지만 제품은 정말 좋아요"

출력:
{
  "sentiment": "POSITIVE",                       ← 전체 감정 (enum)
  "score": 0.7,                                   ← 감정 강도 (숫자)
  "keywords": ["배송", "제품"],                   ← 키워드 목록 (List<String>)
  "aspects": [                                    ← 항목별 감정 (List<중첩 record>)
    { "name": "배송", "sentiment": "NEGATIVE" },
    { "name": "제품", "sentiment": "POSITIVE" }
  ]
}
```

실습 1~2와 다른 점은 다음 세 가지입니다.
1. **enum**: AI가 정해진 값 중 하나만 고르게 합니다.
2. **중첩 record**: record 안에 record 목록이 들어갑니다.
3. **필드 설명**: `@JsonPropertyDescription`으로 각 필드의 의미를 AI에게 알려 줍니다.

### 5-2. 왜 enum인가?

결과를 `String sentiment`로 받으면 AI가 무엇을 줄지 알 수 없습니다.

```
"긍정", "positive", "Positive", "좋음", "대체로 긍정적", "MIXED" ...
```

그러면 코드에서 `if (s.equals("긍정") || s.equals("positive") || ...)` 같은 처리를 끝없이 해야 합니다.
**enum으로 받으면** 다음과 같이 됩니다.
- 스키마에 **허용 값 목록**이 들어가서 AI가 그중 하나를 고르게 됩니다.
- 목록에 없는 값이 오면 변환 단계에서 **바로 에러**가 나서 잘못된 값이 로직까지 들어오지 않습니다.
- 코드에서 `switch`로 **빠짐없이** 처리할 수 있습니다.

### 5-3. 코드: 타입 정의

```java
package com.brunosong.springai.structured;

public enum Sentiment {
    POSITIVE, NEGATIVE, NEUTRAL
}
```

```java
package com.brunosong.springai.structured;

import com.fasterxml.jackson.annotation.JsonPropertyDescription;

public record Aspect(
        @JsonPropertyDescription("평가 대상 항목. 예: 배송, 가격, 품질, 포장")
        String name,

        @JsonPropertyDescription("이 항목에 대한 감정")
        Sentiment sentiment
) {}
```

```java
package com.brunosong.springai.structured;

import com.fasterxml.jackson.annotation.JsonPropertyDescription;
import java.util.List;

public record ReviewAnalysis(
        @JsonPropertyDescription("리뷰 전체의 감정")
        Sentiment sentiment,

        @JsonPropertyDescription("감정 강도. 0.0(매우 부정) ~ 1.0(매우 긍정)")
        double score,

        @JsonPropertyDescription("리뷰의 핵심 키워드. 3개 이내")
        List<String> keywords,

        @JsonPropertyDescription("항목별 감정. 리뷰에 언급된 항목만")
        List<Aspect> aspects
) {}
```

### 5-4. 코드: 컨트롤러

```java
@GetMapping("/review")
public ReviewAnalysis review(@RequestParam String text) {
    return gemini.prompt()
            .system("너는 쇼핑몰 리뷰 분석가야. 리뷰를 읽고 감정을 분석해.")
            .user(u -> u.text("리뷰: {text}").param("text", text))
            .options(ChatOptions.builder().temperature(0.0))   // 분류는 일관성이 중요
            .call()
            .entity(ReviewAnalysis.class);
}
```

```
GET /structured/review?text=배송은 느렸지만 제품은 정말 좋아요
GET /structured/review?text=포장이 다 뜯겨서 왔어요. 다신 안 삽니다
GET /structured/review?text=그냥 평범해요
```

### 5-5. 코드: 분석 결과를 로직에 쓰기

분류 결과를 받는 이유는 **그 결과로 무언가를 하기 위해서**입니다. enum이라서 `switch`로 깔끔하게 분기할 수 있습니다.

```java
@GetMapping("/review/action")
public String reviewAction(@RequestParam String text) {
    ReviewAnalysis result = gemini.prompt()
            .system("너는 쇼핑몰 리뷰 분석가야. 리뷰를 읽고 감정을 분석해.")
            .user(u -> u.text("리뷰: {text}").param("text", text))
            .options(ChatOptions.builder().temperature(0.0))
            .call()
            .entity(ReviewAnalysis.class);

    return switch (result.sentiment()) {
        case POSITIVE -> "감사 쿠폰 발송";
        case NEGATIVE -> "CS 담당자 배정 (불만 항목: " + negativeAspects(result) + ")";
        case NEUTRAL  -> "처리 없음";
    };
}

private String negativeAspects(ReviewAnalysis result) {
    return result.aspects().stream()
            .filter(a -> a.sentiment() == Sentiment.NEGATIVE)
            .map(Aspect::name)
            .collect(Collectors.joining(", "));
}
```

- `switch`가 `Sentiment`의 모든 값을 다루지 않으면 **컴파일 에러**가 납니다. 나중에 enum에 값을 추가해도 처리를 빠뜨리지 않습니다.
- AI는 **판단**만 하고, 그 판단으로 무엇을 할지는 **내 코드가 정합니다.** 실무에서 AI를 쓰는 가장 흔한 패턴입니다.

### 5-6. 내부 동작: AI에게 실제로 가는 지시문

2.0.2의 `BeanOutputConverter`로 위 record의 형식 지시문을 직접 출력해 보면 이렇게 나옵니다. (실제 실행 결과에서 일부만 발췌)

```
Your response should be in JSON format.
Do not include any explanations, only provide a RFC8259 compliant JSON response ...
Here is the JSON Schema instance your output must adhere to:
{
  "$defs" : {
    "Sentiment" : {
      "type" : "string",
      "enum" : [ "POSITIVE", "NEGATIVE", "NEUTRAL" ]        ← enum 값 목록
    }
  },
  "type" : "object",
  "properties" : {
    "aspects" : {
      "type" : "array",
      "items" : {                                           ← 중첩 record(Aspect)
        "type" : "object",
        "properties" : {
          "name" : { "type" : "string", "description" : "평가 대상 항목. ..." },
          "sentiment" : { "$ref" : "#/$defs/Sentiment" }    ← 같은 enum 재사용
        },
        "required" : [ "name", "sentiment" ]
      }
    },
    "score" : {
      "type" : "number",
      "description" : "감정 강도. 0.0(매우 부정) ~ 1.0(매우 긍정)"   ← @JsonPropertyDescription
    },
    ...
  },
  "required" : [ "aspects", "keywords", "score", "sentiment" ],
  "additionalProperties" : false
}
```

| 스키마 항목 | 어디서 왔나 | 의미 |
|---|---|---|
| `"enum": [...]` | `Sentiment` enum | 이 값들 중에서만 고르라는 뜻 |
| `$defs` / `$ref` | enum을 두 군데서 씀 | 한 번 정의하고 참조해서 재사용 |
| `"type": "array", "items"` | `List<Aspect>` | 객체 배열 |
| `"description"` | `@JsonPropertyDescription` | 필드의 의미를 AI에게 설명 |
| `"required"` | record의 모든 필드 | 빠뜨리면 안 되는 필드 |
| `"additionalProperties": false` | record 구조 | 정의되지 않은 필드를 추가하지 말라는 뜻 |

> `@JsonPropertyDescription`이 없으면 AI는 필드 **이름**만 보고 의미를 짐작합니다.
> 그러면 `score`를 0~1이 아니라 1~5나 0~100으로 줄 수도 있습니다. 범위나 단위가 있는 필드에는 꼭 설명을 붙입니다.

### 5-7. 변환이 실패하는 경우 (직접 확인함)

같은 Converter에 일부러 잘못된 JSON을 넣어 봤습니다.

| AI가 준 값 | 결과 |
|---|---|
| ` ```json {...} ``` ` (코드 블록으로 감쌈) | 성공. 코드 블록을 자동으로 벗겨 줍니다. |
| `"sentiment": "positive"` (소문자) | 실패, `InvalidFormatException` |
| `"sentiment": "MIXED"` (목록에 없는 값) | 실패, `InvalidFormatException` |

- enum은 **대소문자까지 정확히** 맞아야 합니다.
- 실패하면 컨트롤러에서 예외가 터집니다. 작은 모델(Ollama)일수록 자주 일어납니다.
  → 실습 6의 `validateSchema()`를 쓰면 에러 내용을 AI에게 다시 알려 주고 재시도합니다.

### 5-8. 실험해 보기

1. **세 종류의 리뷰 비교**: 긍정, 부정, 섞인 리뷰를 각각 보내고 `sentiment`와 `aspects`가 그럴듯한지 확인합니다.
2. **Gemini와 Ollama 비교**: 같은 리뷰를 `ollama`로도 보내 봅니다. 변환 에러가 나는지, `aspects`를 얼마나 잘 나누는지 비교합니다.
3. **설명 빼 보기**: `score`의 `@JsonPropertyDescription`을 지우고 여러 번 호출해서 값의 범위가 어떻게 바뀌는지 봅니다.
4. **enum 값 늘려 보기**: `Sentiment`에 `MIXED`를 추가하고 섞인 리뷰를 보냅니다. `switch`에서 컴파일 에러가 나는 것도 확인합니다.

### 5-9. 이 실습의 용어

| 용어 | 설명 |
|---|---|
| **감정 분석** (Sentiment Analysis) | 글에 담긴 감정(긍정, 부정, 중립)을 판별하는 작업 |
| **속성 기반 감정 분석** (Aspect-based) | 글 전체가 아니라 **항목별로**(배송, 가격, 품질) 감정을 나눠 판별하는 것. `aspects` 필드가 이것입니다. |
| **중첩 record** | record의 필드 타입이 또 다른 record인 구조 (`ReviewAnalysis` 안의 `List<Aspect>`) |
| **`@JsonPropertyDescription`** | Jackson 어노테이션. 필드 설명을 JSON 스키마의 `description`으로 넣어 줍니다. |
| **`$defs` / `$ref`** | JSON 스키마에서 타입을 한 번 정의(`$defs`)해 두고 다른 곳에서 참조(`$ref`)하는 문법 |
| **`required`** | JSON 스키마에서 반드시 있어야 하는 필드 목록 |
| **`additionalProperties: false`** | 스키마에 정의되지 않은 필드를 허용하지 않는다는 뜻 |
| **switch 식** (Switch Expression) | `case X -> 값` 형태로 값을 돌려주는 switch (Java 14+). enum의 모든 값을 다루지 않으면 컴파일 에러가 납니다. |
| **InvalidFormatException** | Jackson이 JSON 값을 자바 타입으로 바꾸지 못할 때 던지는 예외 (enum에 없는 문자열 등) |

---

## 6. 실습 4: AI에게 실제로 붙는 지시문 보기

```java
BeanOutputConverter<Movie> converter = new BeanOutputConverter<>(Movie.class);
log.info("format = {}", converter.getFormat());
```

- "JSON으로만 답해, 스키마는 이거야…" 하는 긴 지시문이 찍힙니다.
- 이 지시문도 입력 토큰입니다. basic 장에서 만든 Usage 로그로 `.content()`와 `.entity()`의 입력 토큰을 비교해 봅니다.

---

## 7. 실습 5: 객체와 메타데이터를 함께 받기

```java
ResponseEntity<ChatResponse, Movie> res = gemini.prompt()
        .user(...)
        .call()
        .responseEntity(Movie.class);

Movie movie = res.entity();                                   // 객체
Usage usage = res.response().getMetadata().getUsage();        // 토큰
```

> 주의: 여기서 `ResponseEntity`는 Spring MVC의 것이 아니라
> **`org.springframework.ai.chat.client.ResponseEntity`**입니다. import에 주의합니다.

---

## 8. 실습 6: 변환 실패 줄이기

기본 방식은 "JSON으로 답해"라는 **프롬프트 지시**에만 의존합니다. 모델이 말을 안 들으면 변환이 실패합니다.

```java
// 스키마 검증 + 실패 시 에러 내용을 알려 주고 재시도 (기본 3번)
.entity(Movie.class, spec -> spec.validateSchema())

// 프롬프트가 아니라 AI API 차원에서 JSON 형식을 강제
.entity(Movie.class, spec -> spec.useProviderStructuredOutput())

// 둘 다 사용
.entity(Movie.class, spec -> spec.useProviderStructuredOutput().validateSchema())
```

| 옵션 | 방식 | 제약 (2.0.2 Javadoc) |
|---|---|---|
| 기본 | 프롬프트에 형식 지시를 붙임 | 모델이 무시하면 실패 |
| `validateSchema()` | 응답을 스키마로 검증하고 실패하면 재시도 | 스트리밍 미지원 |
| `useProviderStructuredOutput()` | JSON 스키마를 API 파라미터로 전달 (네이티브) | 기본은 꺼져 있음. 모델이 지원해야 동작. Ollama의 reasoning 모델(qwen3 등)은 JSON 대신 텍스트를 줄 수 있음. OpenAI는 최상위 배열(`List<T>`) 스키마를 받지 않음 |

---

## 9. 미리 알아 둘 함정

| 증상                                       | 원인 / 해결                                                                                             |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `List.class`로 받았더니 `LinkedHashMap` 목록이 옴 | 제네릭 타입 정보가 사라졌습니다. → `ParameterizedTypeReference` 사용                                                  |
| Ollama에서 변환 에러가 가끔 남                     | 작은 모델이 JSON 앞에 설명 문장을 붙이거나 필드를 빠뜨립니다. → `validateSchema()`, 더 큰 모델, temperature 낮추기                  |
| `ResponseEntity`에 `.entity()` 메서드가 없음    | Spring MVC의 `ResponseEntity`를 import 했습니다.                                                            |
| 프롬프트에 JSON 예시를 넣었더니 템플릿 에러               | `{ }`를 템플릿 변수로 인식합니다. ([[Spring AI 02 Prompt]] 참고) 형식 지시는 `.entity()`가 붙여 주므로 직접 JSON 예시를 넣을 필요가 없습니다. |

---

## 10. 확인 문제

1. `.entity()`를 쓰면 Spring AI가 요청과 응답에서 각각 무슨 일을 하나요?
2. `.entity(List.class)` 대신 `ParameterizedTypeReference`를 써야 하는 이유는?
3. 분류 작업에서 결과 타입을 `String` 대신 enum으로 두면 좋은 점은?
4. `.entity()`와 `.responseEntity()`의 차이는?
5. `validateSchema()`와 `useProviderStructuredOutput()`의 차이는?

<details>
<summary>정답 보기</summary>

1. 요청할 때는 record로 JSON 스키마를 만들어 형식 지시를 user 메시지 끝에 붙이고, 응답받을 때는 JSON 텍스트를 record로 변환합니다.
2. 자바 제네릭은 런타임에 타입 정보가 사라지기 때문입니다. `ParameterizedTypeReference`는 `List<Movie>`라는 정보를 보존합니다.
3. AI가 정해진 값 중 하나만 고르게 되고, 코드에서 오타나 예상 밖의 값을 처리할 필요가 없습니다.
4. `.entity()`는 객체만 주고, `.responseEntity()`는 객체와 `ChatResponse`(메타데이터, 토큰)를 함께 줍니다.
5. `validateSchema()`는 응답을 받은 뒤 검증하고 실패하면 재시도하는 방식입니다. `useProviderStructuredOutput()`은 요청할 때 API 차원에서 형식을 강제하는 방식입니다.

</details>

---

## 11. 실습 체크리스트

- [x] 실습 1: record 하나로 받기
- [x] 실습 2: `List<Movie>`로 받기
  - 겪은 실수: 메서드 반환 타입을 `Movie`로 둔 채 `ParameterizedTypeReference<List<Movie>>`를 써서 타입 추론 컴파일 에러
- [x] 실습 3: enum으로 감정 분류 (Ollama로 `/structured/ollama/review`에 구현)
- [ ] 실습 4: `getFormat()` 로그 확인
- [x] 실습 5: `responseEntity()`로 토큰까지 받기
- [ ] 실습 6: `validateSchema` / `useProviderStructuredOutput` 비교 (Gemini vs Ollama)

## 12. 내가 부딪힌 것

> 실습하면서 채웁니다.

---

이전: [[Spring AI 02 Prompt]] / 다음: [[Spring AI 04 Streaming]] / 목차: [[Spring AI 학습 로드맵]]
