# Spring AI 07 Embedding

> 상태: 진행 중
> 패키지: `com.brunosong.springai.embedding`
> 임베딩 모델: Ollama `bge-m3` (로컬, 다국어, 1024차원)
> 전체 목차: [[Spring AI 학습 로드맵]]

---

## 이 장에서 배우는 것

1. 임베딩이 무엇이고 **왜 RAG의 기초**인가
2. `EmbeddingModel`로 문장을 숫자 배열(벡터)로 바꾸기
3. **코사인 유사도**를 직접 구현해서 "의미가 얼마나 비슷한지" 재기
4. 키워드 검색과 **의미 검색**의 차이
5. 여러 문장을 한 번에 임베딩하기, 응답 메타데이터 보기
6. 메모리에서 돌아가는 **미니 의미 검색기** 만들기 (08장 RAG의 예고편)

---

## 용어 정리

| 용어                                       | 설명                                                                                            |
| ---------------------------------------- | --------------------------------------------------------------------------------------------- |
| **임베딩** (Embedding)                      | 글(또는 이미지)을 **의미를 담은 숫자 배열**로 바꾼 것, 또는 바꾸는 일. 의미가 비슷한 글은 비슷한 숫자 배열이 됩니다.                        |
| **벡터** (Vector)                          | 숫자를 순서대로 늘어놓은 것. `[0.12, -0.05, 0.33, ...]`. 임베딩 결과가 벡터입니다. 자바에서는 `float[]`                     |
| **차원** (Dimension)                       | 벡터에 든 숫자의 개수. `bge-m3`는 **1024차원**입니다. 차원이 크면 표현력이 높지만 저장 공간과 계산이 늘어납니다.                        |
| **임베딩 모델**                               | 임베딩만 만드는 AI 모델. 대화형 모델(Gemini, gemma)과 **별개**입니다. 답을 생성하지 않고 벡터만 돌려줍니다.                          |
| **`EmbeddingModel`**                     | Spring AI의 임베딩 모델 인터페이스. `embed(String)` → `float[]`. 01장의 `ChatModel`과 같은 위치입니다.               |
| **유사도** (Similarity)                     | 두 벡터가 얼마나 비슷한지 나타내는 숫자                                                                        |
| **코사인 유사도** (Cosine Similarity)          | 두 벡터가 이루는 **각도**로 비슷함을 재는 방법. 같은 방향이면 1, 직각이면 0, 반대면 -1. 임베딩에서 가장 많이 씁니다.                      |
| **내적** (Dot Product)                     | 두 벡터의 같은 자리 숫자끼리 곱해서 모두 더한 값. 코사인 유사도 계산의 핵심 재료                                               |
| **노름** (Norm)                            | 벡터의 길이. √(각 숫자의 제곱의 합)                                                                        |
| **정규화** (Normalize)                      | 벡터의 길이를 1로 맞추는 것. 정규화된 벡터끼리는 **내적 = 코사인 유사도**가 됩니다. (`bge-m3` 결과는 이미 길이가 1이었습니다)                 |
| **의미 검색** (Semantic Search)              | 단어가 일치하는지가 아니라 **뜻이 비슷한지**로 찾는 검색. 임베딩 + 유사도로 만듭니다.                                            |
| **키워드 검색**                               | 글자(단어)가 들어 있는지로 찾는 검색. SQL의 `LIKE '%환불%'`                                                     |
| **Top-K**                                | 유사도가 높은 순서로 **상위 K개**를 고르는 것                                                                  |
| **벡터 저장소** (Vector Store)                | 벡터를 저장하고 "이 벡터와 가까운 것 K개"를 빠르게 찾아 주는 저장소. 08장에서 씁니다.                                           |
| **RAG** (Retrieval-Augmented Generation) | 질문과 관련된 문서를 **먼저 찾아서**(Retrieval) 프롬프트에 붙여 답을 **생성**(Generation)하는 방식. "찾는" 부분이 이 장의 의미 검색입니다. |
| **`bge-m3`**                             | BAAI가 만든 오픈 임베딩 모델. **한국어 포함 다국어**를 잘 다룹니다. 1024차원                                             |

---

## 1. 왜 필요한가

### 1-1. 키워드 검색의 한계

FAQ에 "**환불**은 결제 후 7일 이내에 가능합니다"가 있다고 해 봅니다.

| 사용자 질문 | `LIKE '%환불%'` | 원하는 결과 |
|---|---|---|
| "환불 언제까지 돼요?" | 찾음 | 찾아야 함 |
| "**돈 돌려받으려면** 어떻게 해요?" | 못 찾음 | 찾아야 함 |
| "**refund** policy?" | 못 찾음 | 찾아야 함 |

→ 사람은 셋 다 같은 질문인 걸 압니다. **뜻으로 찾는 방법**이 필요합니다.

### 1-2. 임베딩의 아이디어

글을 "의미 공간"의 **좌표**로 바꿉니다.

```
           ▲
           │   • "강아지가 공원에서 뛰어논다"
           │   • "개가 잔디밭에서 놀고 있다"     ← 뜻이 가까우면 좌표도 가깝다
           │   • "The dog is playing in the park"
           │
           │                         • "주식 시장이 폭락했다"   ← 뜻이 멀면 좌표도 멀다
           └──────────────────────────────▶
```

- 실제로는 2차원이 아니라 **1024차원**입니다. 그림은 이해를 돕기 위한 것입니다.
- 숫자 하나하나에 "이건 동물 정도" 같은 **사람이 읽을 수 있는 뜻은 없습니다.** 전체 패턴이 의미를 나타냅니다.

### 1-3. 이 장이 RAG의 기초인 이유

```
[08장 RAG]
 문서들 ──임베딩──▶ 벡터 저장소
 질문 ───임베딩──▶ 가장 가까운 문서 K개 찾기 ──▶ 프롬프트에 붙여서 ChatModel에게 질문
                  └────────── 이 장에서 직접 만들어 본다 ──────────┘
```

---

## 2. 실제로 재 본 값 (`bge-m3`)

Ollama API로 직접 임베딩해서 코사인 유사도를 계산했습니다. (2026-11-10)

- 차원: **1024**
- 앞 5개 값: `[-0.0435, 0.053, -0.059, -0.0068, -0.0308]`
- 벡터 길이(노름): **1.0** (이미 정규화돼 있습니다)

기준 문장: **"강아지가 공원에서 뛰어논다"**

| 비교 문장                          | 코사인 유사도   | 해석                 |
| ------------------------------ | --------- | ------------------ |
| The dog is playing in the park | **0.789** | 영어여도 뜻이 같으니 가장 가깝습니다 |
| 개가 잔디밭에서 놀고 있다                 | **0.663** | 단어는 거의 안 겹치는데 가깝습니다  |
| 나는 커피를 좋아한다                    | 0.419     | 관계없음               |
| 주식 시장이 폭락했다                    | 0.353     | 관계없음               |

> 관계없는 문장도 **0이 아니다.** (0.35~0.42) 유사도의 **절대값보다 순위**를 봅니다.
> "0.6 이상이면 관련 있음" 같은 기준은 **모델마다 다릅니다.** 내 모델로 직접 재 보고 정합니다.

---

## 3. 실습 준비

### 3-1. 지금 상태 확인 (직접 확인함)

- `spring-ai-starter-model-ollama`에는 **채팅과 임베딩이 둘 다** 들어 있습니다.
  - 앱을 `--debug`로 띄워 보면 `OllamaEmbeddingAutoConfiguration matched`가 찍힙니다. → `OllamaEmbeddingModel` 빈이 **이미 있습니다.**
- `spring-ai-starter-model-google-genai`에는 **임베딩이 없습니다.**
  - Gemini 임베딩은 `spring-ai-starter-model-google-genai-embedding` 스타터가 따로 있습니다. (보너스 실습)
- 그래서 지금 `EmbeddingModel` 빈은 **Ollama 하나뿐**이라 `@Qualifier` 없이 주입받을 수 있습니다.

### 3-2. 임베딩 모델 지정

설정을 안 하면 Spring AI는 기본값 **`mxbai-embed-large`**를 씁니다. (`OllamaEmbeddingModel` 소스에서 확인) 그런데 내 PC에는 이 모델이 없습니다.
내 PC에 이미 받아 둔 **`bge-m3`**를 씁니다. (`ollama list`로 확인)

`application-local.yaml`의 `ollama:` 아래에 추가합니다.

```yaml
spring:
  ai:
    ollama:
      base-url: http://localhost:11434
      chat:
        model: gemma4:e4b
      embedding:
        model: bge-m3        # ← 추가 (2.0 키. embedding.options.model은 deprecated)
```

| 임베딩 모델 | 크기 | 차원 | 한국어 |
|---|---|---|---|
| `bge-m3` (사용) | 1.2GB | 1024 | 좋음 |
| `mxbai-embed-large` (기본값) | 670MB | 1024 | 영어 위주 |
| `nomic-embed-text` | 274MB | 768 | 영어 위주 |

> 주의: **채팅 모델(`gemma4`)로는 임베딩을 하지 않습니다.** 임베딩 전용 모델을 씁니다.

### 3-3. 패키지

```
com.brunosong.springai.embedding
├── EmbeddingController.java
└── VectorMath.java          ← 실습 2 (코사인 유사도)
```

---

## 4. 실습 1. 첫 임베딩: 문장이 숫자가 된다

```java
package com.brunosong.springai.embedding;

import org.springframework.ai.embedding.EmbeddingModel;
...

@Slf4j
@RestController
@RequestMapping("/embedding")
public class EmbeddingController {

    private final EmbeddingModel embeddingModel;

    public EmbeddingController(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }

    @GetMapping("/embed")
    public Map<String, Object> embed(@RequestParam(defaultValue = "안녕하세요") String text) {
        float[] vector = embeddingModel.embed(text);
        return Map.of(
                "text", text,
                "dimensions", vector.length,
                "first5", Arrays.copyOf(vector, 5)
        );
    }
}
```

- `ChatClient`가 아니라 **`EmbeddingModel`을 직접** 씁니다. (임베딩용 fluent API는 따로 없습니다)
- `float[]` 전체를 반환하면 숫자 1024개가 쏟아지니 앞 5개만 봅니다.

### 해 보기

| 요청                                          | 볼 것                                    |
| ------------------------------------------- | -------------------------------------- |
| `/embedding/embed`                          | `dimensions`가 **1024**인가               |
| `?text=안녕` 과 `?text=안녕하세요 반갑습니다 오늘 날씨가 좋네요` | 글 길이가 달라도 **차원은 같습니다**                   |
| 같은 문장을 두 번                                  | 숫자가 **똑같은가요**? (채팅과 달리 temperature가 없습니다) |
| `embeddingModel.dimensions()` 출력해 보기        | 1024                                   |

---

## 5. 실습 2: 코사인 유사도 직접 만들기

### 5-1. 공식

```
              A · B                (같은 자리끼리 곱해서 더한 것)
cos(A, B) = ─────────── = ─────────────────────────────────
             |A| × |B|           (A의 길이) × (B의 길이)
```

- 1에 가까울수록 비슷합니다.
- 벡터 방향만 보고 **길이는 무시합니다.** 그래서 짧은 글과 긴 글도 공정하게 비교됩니다.

### 5-2. 코드

```java
package com.brunosong.springai.embedding;

public final class VectorMath {

    private VectorMath() {}

    public static double cosineSimilarity(float[] a, float[] b) {
        if (a.length != b.length) {
            throw new IllegalArgumentException("차원이 다릅니다: " + a.length + " vs " + b.length);
        }
        double dot = 0, normA = 0, normB = 0;
        for (int i = 0; i < a.length; i++) {
            dot   += a[i] * b[i];
            normA += a[i] * a[i];
            normB += b[i] * b[i];
        }
        return dot / (Math.sqrt(normA) * Math.sqrt(normB));
    }
}
```

```java
// EmbeddingController
@GetMapping("/similarity")
public Map<String, Object> similarity(@RequestParam String a, @RequestParam String b) {
    double score = VectorMath.cosineSimilarity(embeddingModel.embed(a), embeddingModel.embed(b));
    return Map.of("a", a, "b", b, "similarity", Math.round(score * 1000) / 1000.0);
}
```

### 해 보기: 결과를 표에 채운다

기준 `a=강아지가 공원에서 뛰어논다`

| b                              | 예상                   | 내 결과  |
| ------------------------------ | -------------------- | ----- |
| 개가 잔디밭에서 놀고 있다                 | 높음 (0.66 근처)         | 0.663 |
| The dog is playing in the park | 높음 (0.79 근처)         | 0.789 |
| 고양이가 공원에서 뛰어논다                 | ? (단어는 거의 같고 동물만 다름) | 0.9   |
| 강아지가 공원에서 뛰어놀지 않는다             | ? (부정문)              | 0.792 |
| 주식 시장이 폭락했다                    | 낮음                   | 0.353 |

- **부정문**이 생각보다 높게 나오는지 봅니다. 임베딩은 "무엇에 관한 글인가"에 강하고, "맞다/아니다"에는 약합니다.

---

## 6. 실습 3: 키워드 검색 vs 의미 검색

### 6-1. FAQ 데이터

```java
private static final List<String> FAQ = List.of(
        "환불은 결제 후 7일 이내에 고객센터에서 신청할 수 있습니다.",
        "배송은 주문 후 평균 2~3일 걸립니다.",
        "비밀번호를 잊으셨다면 로그인 화면의 '비밀번호 찾기'를 누르세요.",
        "회원 탈퇴는 마이페이지 > 설정에서 할 수 있습니다.",
        "해외 배송은 현재 지원하지 않습니다.",
        "포인트는 결제 금액의 1%가 적립됩니다.",
        "주문 취소는 배송 시작 전까지만 가능합니다.",
        "고객센터 운영 시간은 평일 오전 9시부터 오후 6시까지입니다."
);
```

### 6-2. 키워드 검색

```java
@GetMapping("/search/keyword")
public List<String> keywordSearch(@RequestParam String q) {
    return FAQ.stream().filter(f -> f.contains(q)).toList();
}
```

### 6-3. 의미 검색 (Top-K)

```java
record ScoredText(String text, double score) {}

@GetMapping("/search/semantic")
public List<ScoredText> semanticSearch(@RequestParam String q,
                                       @RequestParam(defaultValue = "3") int k) {
    float[] queryVector = embeddingModel.embed(q);
    return FAQ.stream()
            .map(f -> new ScoredText(f, VectorMath.cosineSimilarity(queryVector, embeddingModel.embed(f))))
            .sorted(Comparator.comparingDouble(ScoredText::score).reversed())
            .limit(k)
            .toList();
}
```

> 주의: 이 코드는 **검색할 때마다 FAQ 8개를 매번 다시 임베딩합니다.** (요청 1번에 임베딩 9번) 실습 5에서 고칩니다.

### 해 보기

| q                         | 키워드 결과                               | 의미 검색 1등                           |
| ------------------------- | ------------------------------------ | ---------------------------------- |
| `환불`                      | "환불은 결제 후 7일 이내에 고객센터에서 신청할 수 있습니다." | 환불은 결제 후 7일 이내에 고객센터에서 신청할 수 있습니다. |
| `돈 돌려받고 싶어요`              | 안나옴                                  | 환불은 결제 후 7일 이내에 고객센터에서 신청할 수 있습니다. |
| `refund`                  | 안나옴                                  | 환불은 결제 후 7일 이내에 고객센터에서 신청할 수 있습니다. |
| `택배 언제 와요?`               | 안나옴                                  | 배송은 주문 후 평균 2~3일 걸립니다.             |
| `계정 없애고 싶어`               | 안나옴                                  | 회원 탈퇴는 마이페이지 > 설정에서 할 수 있습니다.      |
| `피자 맛집 추천해줘` (FAQ에 없는 질문) | 안나옴                                  | 포인트는 결제 금액의 1%가 적립됩니다.             |

- 마지막 질문: 관련 없는 질문에도 의미 검색은 **무언가를 1등으로 돌려줍니다.** 점수가 얼마인지 봅니다.
  → 그래서 RAG에서는 **유사도 기준값**(threshold)을 둡니다. (08장)

---

## 7. 실습 4: 한 번에 여러 개, 그리고 응답 메타데이터

### 7-1. 배치 임베딩

```java
@GetMapping("/batch")
public Map<String, Object> batch() {
    long t1 = System.currentTimeMillis();
    for (String f : FAQ) embeddingModel.embed(f);          // 하나씩 8번
    long oneByOne = System.currentTimeMillis() - t1;

    long t2 = System.currentTimeMillis();
    List<float[]> all = embeddingModel.embed(FAQ);          // 한 번에
    long batch = System.currentTimeMillis() - t2;

    return Map.of("count", all.size(), "oneByOneMs", oneByOne, "batchMs", batch);
}
```

- `embed(List<String>)`은 **요청 1번**으로 여러 문장을 보냅니다. 네트워크 왕복이 줄어듭니다.
- 몇 번 호출해서 시간을 비교합니다. (첫 호출은 모델 로딩 때문에 느립니다)

### 7-2. `EmbeddingResponse` 들여다보기

```java
@GetMapping("/response")
public Map<String, Object> response(@RequestParam(defaultValue = "안녕하세요") String text) {
    EmbeddingResponse res = embeddingModel.embedForResponse(List.of(text));
    log.info("[embedding] model={}, usage={}", res.getMetadata().getModel(), res.getMetadata().getUsage());
    return Map.of(
            "model", res.getMetadata().getModel(),
            "dimensions", res.getResult().getOutput().length
    );
}
```

- `ChatResponse`와 비슷하게 **결과 + 메타데이터** 구조입니다.
- Usage에 토큰이 찍히는지 봅니다. (임베딩도 입력 토큰을 씁니다. 유료 API라면 비용입니다)

---

## 8. 실습 5. 미니 의미 검색기: 미리 임베딩해 두기

실습 3의 문제(매번 FAQ 전체를 다시 임베딩)를 고칩니다.
**문서는 한 번만 임베딩해서 저장**하고, 검색할 때는 **질문만** 임베딩합니다. 이게 벡터 저장소가 하는 일입니다.

```java
@Slf4j
@Component
public class FaqIndex {

    record Entry(String text, float[] vector) {}

    private final EmbeddingModel embeddingModel;
    private final List<Entry> entries = new CopyOnWriteArrayList<>();

    public FaqIndex(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }

    @PostConstruct      // 빈이 만들어진 직후 한 번 실행
    void init() {
        List<float[]> vectors = embeddingModel.embed(EmbeddingController.FAQ);
        for (int i = 0; i < EmbeddingController.FAQ.size(); i++) {
            entries.add(new Entry(EmbeddingController.FAQ.get(i), vectors.get(i)));
        }
        log.info("[index] FAQ {}개 임베딩 완료", entries.size());
    }

    public void add(String text) {
        entries.add(new Entry(text, embeddingModel.embed(text)));
    }

    public List<ScoredText> search(String q, int k, double threshold) {
        float[] qv = embeddingModel.embed(q);                       // 질문만 임베딩
        return entries.stream()
                .map(e -> new ScoredText(e.text(), VectorMath.cosineSimilarity(qv, e.vector())))
                .filter(s -> s.score() >= threshold)                // 기준값 미만은 버림
                .sorted(Comparator.comparingDouble(ScoredText::score).reversed())
                .limit(k)
                .toList();
    }
}
```

- `FAQ`는 `EmbeddingController`에서 `static final`로 두었으니 `public`으로 바꾸거나 `FaqIndex`로 옮깁니다.
- `ScoredText`도 두 클래스에서 같이 쓰니 별도 파일(`ScoredText.java`)로 빼는 게 깔끔합니다.
- `@PostConstruct`: `jakarta.annotation.PostConstruct`
- 주의: `@PostConstruct`에서 Ollama를 부르므로 **Ollama가 꺼져 있으면 앱이 안 뜹니다.**

```java
// EmbeddingController
@GetMapping("/index/search")
public List<ScoredText> indexSearch(@RequestParam String q,
                                    @RequestParam(defaultValue = "3") int k,
                                    @RequestParam(defaultValue = "0.5") double threshold) {
    return faqIndex.search(q, k, threshold);
}

@PostMapping("/index")
public String indexAdd(@RequestParam String text) {
    faqIndex.add(text);
    return "추가됨";
}
```

### 해 보기
1. 앱 시작 로그에 `[index] FAQ 8개 임베딩 완료`
2. `/embedding/index/search?q=돈 돌려받고 싶어요` → 실습 3과 같은 결과인데 **더 빠른가**
3. `?q=피자 맛집 추천해줘&threshold=0.5` → **빈 리스트**가 나오도록 threshold를 조정해 봅니다. 몇이 적당한가요?
4. `POST /embedding/index?text=쿠폰은 결제 화면에서 적용할 수 있습니다.` 추가 후 `?q=할인 코드 어디에 넣어요?`

> 이 `FaqIndex`가 08장의 **`VectorStore`**(`SimpleVectorStore`)가 하는 일을 손으로 만든 것입니다.
> 08장에서는 이걸 Spring AI가 제공하는 것으로 바꾸고, 찾은 문서를 **ChatClient 프롬프트에 붙입니다.**

---

## 9. 실습 6: 의미 검색 + 채팅 = RAG 맛보기

찾은 FAQ를 Gemini에게 **근거로 주고** 답하게 합니다. 02장의 템플릿 변수를 씁니다.

```java
@GetMapping("/ask")
public String ask(@RequestParam String q) {
    List<ScoredText> hits = faqIndex.search(q, 2, 0.5);
    String context = hits.stream().map(ScoredText::text).collect(Collectors.joining("\n- ", "- ", ""));

    return gemini.prompt()
            .system(s -> s.text("""
                            너는 쇼핑몰 고객센터 상담원이야. 한국말로 답해.
                            아래 [FAQ]에 있는 내용으로만 답해. FAQ에 없으면 "해당 내용은 고객센터에 문의해 주세요"라고 답해.
                            [FAQ]
                            {context}
                            """)
                    .param("context", hits.isEmpty() ? "(없음)" : context))
            .user(q)
            .call()
            .content();
}
```

- 생성자에서 `@Qualifier("geminiChatClient") ChatClient gemini`도 주입받습니다.
- `.system(s -> s.text(...).param(...))`: 02장의 `.user(u -> u.text().param())`와 같은 모양입니다.
- 요청에 `.system()`을 쓰면 `defaultSystem`("항상 한국말로 답해")이 **대체**됩니다. 그래서 "한국말로 답해"를 다시 넣었습니다.

### 해 보기

| q                               | 기대              |
| ------------------------------- | --------------- |
| 돈 돌려받으려면 며칠 안에 해야 해?            | "7일 이내"를 근거로 답  |
| 해외로 보낼 수 있어?                    | "지원하지 않는다"      |
| 피자 맛집 알려줘                       | "고객센터에 문의해 주세요" |
| 같은 질문을 `/basic/gemini`(FAQ 없이)로 | 지어낸 정책을 말하는지 비교 |

→ 이게 **RAG의 전체 흐름**입니다. 08장은 이걸 Spring AI 부품(`VectorStore`, `QuestionAnswerAdvisor`)으로 다시 만듭니다.

---

## 10. 보너스: Gemini 임베딩 (선택)

- 의존성: `implementation 'org.springframework.ai:spring-ai-starter-model-google-genai-embedding'` (BOM 2.0.2에 있음을 확인)
- 설정 키: `spring.ai.google.genai.embedding.api-key`, `spring.ai.google.genai.embedding.text.model`
  - 주의: 채팅 키(`spring.ai.google.genai.api-key`)와 **따로** 넣어야 합니다. (임베딩 연결 설정이 별도 클래스입니다)
  - 모델 이름은 00장의 curl 모델 목록 명령으로 `embedContent`를 지원하는 것을 찾습니다.
- 추가하면 `EmbeddingModel` 빈이 **2개**가 된다 → 00장처럼 `OllamaEmbeddingModel`, `GoogleGenAiTextEmbeddingModel` **구체 클래스로** 주입받습니다.
- 주의: **다른 모델로 만든 벡터끼리는 비교하면 안 됩니다.** 차원도 다르고 좌표계도 다릅니다.

---

## 11. 정리

| API | 하는 일 |
|---|---|
| `embeddingModel.embed(String)` | 문장 1개 → `float[]` |
| `embeddingModel.embed(List<String>)` | 여러 문장 → `List<float[]>` (요청 1번) |
| `embeddingModel.embedForResponse(List)` | 결과 + 메타데이터(모델, Usage) |
| `embeddingModel.dimensions()` | 차원 수 |
| `spring.ai.ollama.embedding.model` | Ollama 임베딩 모델 지정 (2.0 키) |

---

## 12. 자주 하는 실수

| 실수 | 결과 / 해결 |
|---|---|
| 임베딩 모델을 설정 안 함 | 기본값 `mxbai-embed-large`가 없어서 Ollama 에러. `ollama pull`하거나 `bge-m3` 지정 |
| 채팅 모델로 임베딩 | 임베딩 전용 모델을 씁니다. |
| 다른 모델의 벡터끼리 비교 | 의미 없는 숫자가 나옵니다. 저장할 때와 검색할 때 **같은 모델**을 씁니다. |
| 임베딩 모델을 바꾸고 기존 벡터를 그대로 둠 | 전부 **다시 임베딩**해야 합니다. |
| 검색할 때마다 문서 전체를 임베딩 | 느리고 비쌉니다. 문서는 미리 임베딩해서 저장합니다. (실습 5) |
| 유사도 0.4면 관련 있다고 판단 | 모델마다 기준이 다릅니다. 직접 재 보고 threshold를 정합니다. |
| 임베딩이 부정/숫자를 잘 구분할 거라 기대 | "7일"과 "30일", "된다"와 "안 된다"는 벡터가 비슷하게 나올 수 있습니다. |

---

## 13. 확인 문제

1. 임베딩 모델과 채팅 모델의 차이는?
2. 코사인 유사도가 1, 0에 가까우면 각각 무슨 뜻인가요?
3. 문장 길이가 달라도 벡터 차원이 같은 이유는?
4. 실습 3의 의미 검색이 느린 이유와 해결 방법은?
5. FAQ와 관계없는 질문에도 의미 검색이 결과를 돌려주는 이유와, 막는 방법은?
6. 임베딩 모델을 `bge-m3`에서 다른 모델로 바꾸면 저장된 벡터는 어떻게 해야 하나요?

<details>
<summary>정답</summary>

1. 채팅 모델은 글을 생성하고, 임베딩 모델은 글을 고정 길이의 숫자 배열(벡터)로 바꾸기만 합니다.
2. 1에 가까우면 의미가 매우 비슷하고, 0에 가까우면 관계가 없습니다.
3. 임베딩 모델은 입력 길이와 관계없이 항상 정해진 차원(`bge-m3`는 1024)의 벡터를 만듭니다.
4. 검색할 때마다 FAQ 전체를 다시 임베딩하기 때문입니다. 문서는 미리 한 번 임베딩해서 저장해 두고, 검색 시에는 질문만 임베딩합니다.
5. 유사도는 항상 계산되므로 가장 덜 먼 것이 1등이 됩니다. 유사도 기준값(threshold)을 두어 낮은 점수는 버립니다.
6. 모두 새 모델로 다시 임베딩해야 합니다. 모델이 다르면 좌표계(와 차원)가 달라 비교할 수 없습니다.

</details>

---

## 14. 체크리스트

- [x] 실습 1: 첫 임베딩, 차원 확인
- [ ] 실습 2: 코사인 유사도, 유사도 표 채우기
- [ ] 실습 3: 키워드 vs 의미 검색 표 채우기
- [ ] 실습 4: 배치 임베딩 시간 비교, `EmbeddingResponse`
- [ ] 실습 5: 미리 임베딩한 `FaqIndex`, threshold
- [ ] 실습 6: 의미 검색 + Gemini (RAG 맛보기)

## 15. 내가 부딪힌 것

(실습하면서 채웁니다)

---

← 이전: [[Spring AI 06 Tool Calling]] / → 다음: [[Spring AI 08 RAG]] / 목차: [[Spring AI 학습 로드맵]]
