# Spring AI 08 RAG

> 상태: 완료
> 패키지: `com.brunosong.springai.rag`
> 임베딩 `bge-m3`(Ollama) + 채팅 Gemini/Ollama
> 전체 목차: [[Spring AI 학습 로드맵]]

---

## 이 장에서 배우는 것

1. 07장에서 손으로 만든 검색기를 Spring AI의 **`VectorStore`**로 바꾸기
2. **`QuestionAnswerAdvisor`** 한 줄로 RAG 붙이기
3. `topK`, `similarityThreshold`로 검색 결과 조절하기
4. **메타데이터 필터**로 범위를 좁혀 검색하기
5. 긴 문서를 **잘라서(청크)** 넣기: 읽기 → 자르기 → 저장 (ETL)
6. **`RetrievalAugmentationAdvisor`**로 RAG를 부품 단위로 조립하기

---

## 용어 정리

| 용어 | 설명 |
|---|---|
| **RAG** (Retrieval-Augmented Generation) | **검색 증강 생성.** 질문과 관련된 문서를 먼저 찾아(Retrieval) 프롬프트에 붙여서(Augmented) 답을 만듭니다(Generation). LLM이 모르는 **우리 회사 자료**로 답하게 하는 대표 방법 |
| **검색** (Retrieval) | 질문과 관련된 문서를 찾는 단계. 07장의 의미 검색입니다. |
| **증강** (Augmentation) | 찾은 문서를 프롬프트에 **덧붙이는** 단계 |
| **`Document`** | Spring AI의 문서 단위. **텍스트 + 메타데이터(Map) + id**. 검색 결과에는 **점수(score)**도 붙습니다. |
| **메타데이터** (Metadata) | 문서에 붙이는 부가 정보. `category=refund`, `source=policy.txt` 같은 것. 필터 검색에 씁니다. |
| **`VectorStore`** | 문서를 임베딩해서 저장하고, 질문과 **가까운 문서를 찾아 주는** 인터페이스. `add()`, `similaritySearch()`, `delete()` |
| **`SimpleVectorStore`** | Spring AI가 제공하는 **메모리 기반** `VectorStore`. 학습용입니다. JSON 파일로 저장/불러오기가 됩니다. 실무는 PGvector, Redis, Elasticsearch 등을 씁니다. |
| **`SearchRequest`** | 검색 조건. `query`, `topK`, `similarityThreshold`, `filterExpression` |
| **`similarityThreshold`** | 유사도 **기준값**. 이 값보다 낮은 문서는 버립니다. 07장 실습 5의 threshold와 같습니다. |
| **필터 표현식** (Filter Expression) | 메타데이터로 검색 범위를 좁히는 조건식. `category == 'delivery'`, `year >= 2025 && dept in ['HR','IT']` |
| **청크** (Chunk) | 긴 문서를 자른 **조각**. 임베딩과 검색의 실제 단위입니다. |
| **청킹** (Chunking) | 문서를 청크로 자르는 일. 너무 크면 검색이 부정확하고, 너무 작으면 문맥이 끊깁니다. |
| **`TokenTextSplitter`** | 토큰 수 기준으로 문서를 자르는 Spring AI 부품. 기본 청크 크기는 800 토큰 |
| **`DocumentReader`** | 파일(txt, pdf, md, html)을 읽어 `List<Document>`로 만드는 부품. `TextReader`가 기본 제공됩니다. |
| **ETL** (Extract, Transform, Load) | **읽기 → 변환 → 적재.** RAG에서는 "파일 읽기 → 청크로 자르기 → VectorStore에 저장"을 말합니다. |
| **Advisor** | ChatClient 요청 **앞뒤에 끼어드는** 부품. 05장의 `MessageChatMemoryAdvisor`처럼, `QuestionAnswerAdvisor`는 요청 전에 검색해서 프롬프트에 붙입니다. (09장에서 직접 만듭니다) |
| **`QuestionAnswerAdvisor`** | 가장 간단한 RAG Advisor. "검색 → 프롬프트에 붙이기"를 해 줍니다. |
| **`RetrievalAugmentationAdvisor`** | RAG를 **부품(질문 변환, 검색, 문서 합치기, 증강)으로 조립**하는 Advisor. 더 유연합니다. (`spring-ai-rag`) |
| **질문 재작성** (Query Rewriting) | "그거 얼마야?" 같은 질문을 검색하기 좋은 문장으로 LLM이 **고쳐 쓰는** 것 |
| **근거** (Grounding) | 답이 제공된 문서에 **근거해야 한다**는 개념. 근거 없는 답이 환각입니다. |

---

## 1. 큰 그림

```
[미리 한 번]  ETL
 파일 ──읽기(DocumentReader)──▶ Document ──자르기(TokenTextSplitter)──▶ 청크들 ──add()──▶ VectorStore
                                                                              (내부에서 임베딩)

[질문할 때마다]  QuestionAnswerAdvisor
 질문 ──▶ VectorStore.similaritySearch(질문) ──▶ 관련 청크 K개
      ──▶ 프롬프트 = 질문 + "아래 Context로만 답해" + 청크들
      ──▶ ChatModel ──▶ 답
```

07장과 비교하면:

| 07장에서 손으로 만든 것                     | 08장 Spring AI 부품                              |
| ---------------------------------- | --------------------------------------------- |
| `FaqIndex.entries` (List<Entry>)   | `SimpleVectorStore`                           |
| `FaqIndex.add()`                   | `vectorStore.add(List<Document>)`             |
| `FaqIndex.search(q, k, threshold)` | `vectorStore.similaritySearch(SearchRequest)` |
| `ScoredText`                       | `Document` (+ `getScore()`)                   |
| `/embedding/ask`의 system 프롬프트 조립   | `QuestionAnswerAdvisor`                       |

---

## 2. 실습 준비

### 2-1. 의존성 추가 (`build.gradle`)

```groovy
implementation 'org.springframework.ai:spring-ai-vector-store'            // VectorStore, SimpleVectorStore
implementation 'org.springframework.ai:spring-ai-vector-store-advisor'    // QuestionAnswerAdvisor
implementation 'org.springframework.ai:spring-ai-rag'                     // RetrievalAugmentationAdvisor (실습 6)
```

- 버전은 BOM이 맞춰 줍니다. (2.0.2 BOM에 세 개 다 있는 것을 확인)
- 주의: 1.x 문서에는 `spring-ai-advisors-vector-store`라는 이름도 보입니다. **2.0.2에서는 `spring-ai-vector-store-advisor`**입니다.
- Gradle 새로고침 후, `QuestionAnswerAdvisor`의 패키지는 `org.springframework.ai.chat.client.advisor.vectorstore`

### 2-2. `VectorStore` 빈

`SimpleVectorStore`는 **자동 구성이 없습니다.** 직접 빈으로 만듭니다.

```java
package com.brunosong.springai.rag;

@Configuration
public class RagConfig {

    @Bean
    public VectorStore vectorStore(EmbeddingModel embeddingModel) {   // Ollama bge-m3 (07장)
        return SimpleVectorStore.builder(embeddingModel).build();
    }
}
```

### 2-3. 패키지

```
com.brunosong.springai.rag
├── RagConfig.java
├── RagController.java
└── DocumentLoader.java     ← 실습 5 (ETL)
src/main/resources/rag/
└── company-policy.txt       ← 실습 5 (아래에 내용 있음)
```

---

## 3. 실습 1, `VectorStore`에 넣고 찾기

```java
@Slf4j
@RestController
@RequestMapping("/rag")
public class RagController {

    private final VectorStore vectorStore;
    private final ChatClient gemini;
    private final ChatClient ollama;

    public RagController(VectorStore vectorStore,
                         @Qualifier("geminiChatClient") ChatClient gemini,
                         @Qualifier("ollamaChatClient") ChatClient ollama) {
        this.vectorStore = vectorStore;
        this.gemini = gemini;
        this.ollama = ollama;
    }

    @PostConstruct
    void loadFaq() {
        vectorStore.add(List.of(
                new Document("환불은 결제 후 7일 이내에 고객센터에서 신청할 수 있습니다.", Map.of("category", "refund")),
                new Document("배송은 주문 후 평균 2~3일 걸립니다.", Map.of("category", "delivery")),
                new Document("해외 배송은 현재 지원하지 않습니다.", Map.of("category", "delivery")),
                new Document("주문 취소는 배송 시작 전까지만 가능합니다.", Map.of("category", "order")),
                new Document("비밀번호를 잊으셨다면 로그인 화면의 '비밀번호 찾기'를 누르세요.", Map.of("category", "account")),
                new Document("회원 탈퇴는 마이페이지 > 설정에서 할 수 있습니다.", Map.of("category", "account")),
                new Document("포인트는 결제 금액의 1%가 적립됩니다.", Map.of("category", "point")),
                new Document("고객센터 운영 시간은 평일 오전 9시부터 오후 6시까지입니다.", Map.of("category", "cs"))
        ));
        log.info("[rag] FAQ 적재 완료");
    }

    @GetMapping("/search")
    public List<Map<String, Object>> search(@RequestParam String q) {
        return vectorStore.similaritySearch(q).stream()       // 문자열만 주면 기본 조건으로 검색
                .map(d -> Map.<String, Object>of(
                        "text", d.getText(),
                        "score", d.getScore(),
                        "metadata", d.getMetadata()))
                .toList();
    }
}
```

- `Document`: `org.springframework.ai.document.Document`
- `vectorStore.add()`를 부르면 **안에서 `EmbeddingModel`로 임베딩**해서 저장합니다. 07장처럼 직접 `embed()`하지 않아도 됩니다.

### 해 보기
- 앱 로그에 `SimpleVectorStore -- Calling EmbeddingModel for document id = ...`가 **문서마다** 찍힙니다.
- `/rag/search?q=돈 돌려받고 싶어요` → 결과가 **몇 개** 나오나요?

> **직접 돌려 본 결과** (FAQ 4개로 테스트, 2026-11-11)
> - 조건 없이 검색하면 **4개가 전부** 나왔습니다. → 기본값은 **`topK=4`, 기준값 없음**(전부 통과)
> - `getScore()`는 **유사도**(높을수록 비슷), 메타데이터의 `distance`는 **거리**(= 1 - 유사도, 낮을수록 비슷)
>
> | 문서 | score | distance |
> |---|---|---|
> | 환불은 결제 후 7일 이내에... | 0.637 | 0.363 |
> | 해외 배송은 현재 지원하지 않습니다. | 0.508 | 0.492 |
> | 포인트는 결제 금액의 1%가... | 0.494 | 0.506 |
> | 배송은 주문 후 평균 2~3일... | 0.448 | 0.552 |

---

## 4. 실습 2, `QuestionAnswerAdvisor`로 RAG 한 줄

07장 실습 6에서 직접 하던 "검색 → system에 붙이기"를 Advisor가 대신합니다.

```java
@GetMapping("/ask")
public String ask(@RequestParam String q) {
    return gemini.prompt()
            .user(q)
            .advisors(QuestionAnswerAdvisor.builder(vectorStore).build())
            .call()
            .content();
}
```

### 4-1. Advisor가 실제로 만드는 프롬프트

`QuestionAnswerAdvisor`의 기본 템플릿 (2.0.2 클래스에서 꺼내 확인):

```
{query}

Context information is below, surrounded by ---------------------

---------------------
{question_answer_context}
---------------------

Given the context and provided history information and not prior knowledge,
reply to the user comment. If the answer is not in the context, inform
the user that you can't answer the question.
```

- `{query}` = 사용자 질문, `{question_answer_context}` = 찾은 문서들
- **user 메시지**에 붙습니다. (07장에서는 system에 붙였습니다)
- "모르는 건 모른다고 해라"가 기본으로 들어 있습니다.

### 4-2. 어떤 문서를 찾았는지 보기

```java
@GetMapping("/ask/debug")
public Map<String, Object> askDebug(@RequestParam String q) {
    ChatClientResponse res = gemini.prompt()
            .user(q)
            .advisors(QuestionAnswerAdvisor.builder(vectorStore).build())
            .call()
            .chatClientResponse();

    @SuppressWarnings("unchecked")
    List<Document> docs = (List<Document>) res.context().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS);

    return Map.of(
            "answer", res.chatResponse().getResult().getOutput().getText(),
            "retrieved", docs.stream().map(d -> d.getText() + " (" + d.getScore() + ")").toList()
    );
}
```

- `.call().chatClientResponse()`: 응답 + **Advisor들이 남긴 context**를 같이 받습니다.
- `ChatClientResponse`: `org.springframework.ai.chat.client.ChatClientResponse`

### 해 보기

| q                                | 답   | 찾은 문서 |
| -------------------------------- | --- | ----- |
| 돈 돌려받으려면 며칠 안에 해야 해?             |     |       |
| 해외로도 보내주나요?                      |     |       |
| 피자 맛집 알려줘                        |     |       |
| 같은 질문을 `/basic/gemini`로 (RAG 없이) |     |       |

> 직접 돌려 본 결과: Ollama `gemma4:e4b` + `topK=2, threshold=0.5`로 "해외로도 보내주나요?" → 찾은 문서 `해외 배송은...`(0.719), `배송은 주문 후...`(0.568) → 답 **"해외 배송은 현재 지원하지 않습니다."**

---

## 5. 실습 3, `topK`와 `similarityThreshold`

```java
@GetMapping("/ask/tuned")
public Map<String, Object> askTuned(@RequestParam String q,
                                    @RequestParam(defaultValue = "2") int topK,
                                    @RequestParam(defaultValue = "0.5") double threshold) {
    var advisor = QuestionAnswerAdvisor.builder(vectorStore)
            .searchRequest(SearchRequest.builder()
                    .topK(topK)
                    .similarityThreshold(threshold)
                    .build())
            .build();

    ChatClientResponse res = gemini.prompt().user(q).advisors(advisor).call().chatClientResponse();
    List<Document> docs = (List<Document>) res.context().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS);
    return Map.of(
            "answer", res.chatResponse().getResult().getOutput().getText(),
            "retrievedCount", docs.size());
}
```

### 해 보기

| q           | topK | threshold | 찾은 수 | 답                                                                                                                                                                                        |
| ----------- | ---- | --------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 피자 맛집 알려줘   | 4    | 0.0       | 4    | 제공된 내용에 피자 맛집에 대한 정보가 포함되어 있지 않아 답변을 드릴 수 없습니다.                                                                                                                                          |
| 피자 맛집 알려줘   | 4    | 0.6       | 0?   | 제공된 정보(컨텍스트)에 피자 맛집에 대한 내용이 없기 때문에 질문에 답변할 수 없습니다.                                                                                                                                       |
| 배송 관련 다 알려줘 | 1    | 0.5       | 1    | 제공된 정보에 따르면, **배송은 주문 후 평균 2~3일이 소요됩니다.**\n\n이 외의 추가적인 배송 관련 정보는 제공된 내용에 없으므로 답변해 드릴 수 없습니다.                                                                                             |
| 배송 관련 다 알려줘 | 4    | 0.5       | 4    | 제공된 정보에 따른 배송 및 주문 관련 내용은 다음과 같습니다.\n\n1. **배송 기간:** 주문 후 평균 2~3일 소요됩니다.\n2. **주문 취소:** 배송 시작 전까지만 취소가 가능합니다.\n3. **해외 배송:** 현재 지원하지 않습니다.\n4. **환불 신청:** 결제 후 7일 이내에 고객센터에서 신청할 수 있습니다. |

- threshold가 너무 낮으면 **관계없는 문서**가 섞여 들어가 답이 흐려집니다.
- threshold가 너무 높으면 **찾아야 할 문서도 못 찾습니다.**
- topK가 크면 프롬프트가 길어져 **토큰이 늘어납니다.**

---

## 6. 실습 4, 메타데이터 필터

### 6-1. 검색에 필터 걸기

```java
@GetMapping("/search/filter")
public List<String> searchFilter(@RequestParam String q, @RequestParam String category) {
    return vectorStore.similaritySearch(SearchRequest.builder()
                    .query(q)
                    .topK(3)
                    .filterExpression("category == '" + category + "'")
                    .build())
            .stream().map(d -> d.getText() + " (" + d.getScore() + ")").toList();
}
```

> 직접 돌려 본 결과: `q=택배`, `category == 'delivery'` → 배송 문서 **2개만** 나왔습니다. (환불, 포인트는 유사도와 관계없이 제외)

- 주의: 위 코드는 문자열을 이어 붙여서 **사용자 입력이 식에 그대로 들어갑니다.** 실무에서는 `FilterExpressionBuilder`를 씁니다.
  ```java
  var b = new FilterExpressionBuilder();
  .filterExpression(b.eq("category", category).build())
  ```

### 6-2. Advisor에 요청마다 필터 넘기기

```java
@GetMapping("/ask/filter")
public String askFilter(@RequestParam String q, @RequestParam String category) {
    return gemini.prompt()
            .user(q)
            .advisors(QuestionAnswerAdvisor.builder(vectorStore).build())
            .advisors(a -> a.param(QuestionAnswerAdvisor.FILTER_EXPRESSION, "category == '" + category + "'"))
            .call()
            .content();
}
```

- 05장에서 `ChatMemory.CONVERSATION_ID`를 넘기던 것과 **같은 방법**입니다.

### 해 보기
- `/rag/ask/filter?q=취소하고 싶어요&category=account` → 회원 탈퇴 얘기를 하나, 모른다고 하나요?
- `/rag/ask/filter?q=취소하고 싶어요&category=order`
- 실무 예: 부서별 문서, 사용자별 문서, 연도별 규정 → **권한 없는 문서를 검색에서 빼는** 용도로 씁니다.

---

## 7. 실습 5, 긴 문서 넣기 (ETL)

FAQ처럼 짧은 문장이 아니라 **긴 문서**를 넣으려면 잘라야 합니다.

### 7-1. 실습용 문서

`src/main/resources/rag/company-policy.txt` (가상의 회사 규정, 그대로 복사해서 씁니다)

```
브루노컴퍼니 사내 규정

1. 근무 시간
정규 근무 시간은 오전 10시부터 오후 7시까지이며 점심시간은 오후 12시 30분부터 1시 30분까지다.
코어 타임은 오전 11시부터 오후 4시까지이며, 이 시간에는 반드시 근무해야 한다.
재택근무는 주 2회까지 가능하고, 팀장에게 전날까지 메신저로 알린다.

2. 휴가
연차는 입사 첫해 11일, 2년 차부터 15일이 주어진다. 3년마다 1일씩 늘어나 최대 25일까지 받을 수 있다.
반차는 오전 반차(10시~2시 30분)와 오후 반차(2시 30분~7시)로 나뉜다.
연차 사용은 3일 전까지 인사 시스템에 신청한다. 5일 이상 연속 사용은 2주 전에 신청한다.
경조 휴가는 본인 결혼 5일, 자녀 결혼 1일, 부모상 5일, 조부모상 3일이다.

3. 복지
점심 식대는 하루 1만 2천 원까지 법인카드로 결제할 수 있다.
도서 구입비는 월 5만 원까지 지원하며, 업무 관련 도서에 한한다.
건강검진은 매년 1회 회사가 비용을 전액 지원하며, 배우자는 50%를 지원한다.
자기계발비는 연 100만 원까지 지원하며, 온라인 강의와 컨퍼런스 참가비에 쓸 수 있다.

4. 장비
입사 시 노트북 1대와 모니터 2대를 지급한다. 노트북은 3년마다 교체할 수 있다.
개인 장비를 업무에 쓸 때는 보안팀의 승인을 받아야 한다.
장비를 분실하면 24시간 이내에 보안팀에 신고해야 한다.

5. 경비
출장비는 사전에 결재를 받은 경우에만 지급한다.
숙박비는 1박에 서울 15만 원, 그 외 지역 10만 원까지 지원한다.
경비 정산은 사용한 달의 다음 달 5일까지 영수증과 함께 제출한다.
```

### 7-2. 읽기 → 자르기 → 저장

```java
@Slf4j
@Component
public class DocumentLoader {

    private final VectorStore vectorStore;

    @Value("classpath:rag/company-policy.txt")
    private Resource policy;

    public DocumentLoader(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    @PostConstruct
    void load() {
        // E: 읽기
        TextReader reader = new TextReader(policy);
        reader.getCustomMetadata().put("source", "company-policy.txt");
        List<Document> docs = reader.get();

        // T: 자르기
        TokenTextSplitter splitter = TokenTextSplitter.builder()
                .withChunkSize(200)          // 기본 800. 실습 문서가 짧아서 작게
                .build();
        List<Document> chunks = splitter.apply(docs);

        // L: 저장
        vectorStore.add(chunks);
        log.info("[rag] 사내 규정 {}개 청크 적재", chunks.size());
        chunks.forEach(c -> log.info("[chunk] {}자: {}", c.getText().length(),
                c.getText().substring(0, Math.min(30, c.getText().length())).replace("\n", " ")));
    }
}
```

- `TextReader`: `org.springframework.ai.reader.TextReader`
- `TokenTextSplitter`: `org.springframework.ai.transformer.splitter.TokenTextSplitter`
- `Resource`: `org.springframework.core.io.Resource` (02장에서 헷갈렸던 그것)
- `TextReader`는 `source`, `charset` 메타데이터를 자동으로 붙입니다.

> 직접 돌려 본 결과: 짧은 문장을 300번 반복한 글을 **기본 설정**으로 자르니 **11개 청크**, 첫 청크 **877자**였습니다. (한글은 글자당 토큰이 많아서 800 토큰 ≈ 800~900자)

### 해 보기

| q                 | 기대 근거              |
| ----------------- | ------------------ |
| 연차 며칠이야? 나 3년 차야  | 2. 휴가              |
| 할머니 돌아가시면 며칠 쉬어?  | 조부모상 3일            |
| 부산 출장 숙박비 얼마까지 돼? | 그 외 지역 10만 원       |
| 노트북 잃어버렸어         | 24시간 이내 보안팀 신고     |
| 주차 지원 돼?          | 문서에 없음 → 모른다고 해야 함 |

- 청크 크기를 **50, 200, 800**으로 바꿔 보며 비교합니다. (청크 수, 찾은 내용, 답의 정확도)
  - 너무 작으면 "할머니"와 "조부모상 3일"이 **다른 청크로 갈라질 수** 있습니다.
  - 너무 크면 문서 전체가 한 청크가 되어 **검색이 의미 없어집니다.**
- 주의: 실습 1의 FAQ와 사내 규정이 **같은 VectorStore**에 섞여 있습니다. "환불"을 물었는데 규정이 섞여 나오면 실습 4의 필터(`source`)로 나눠 봅니다.

### 7-3. (선택) 파일로 저장하고 불러오기

`SimpleVectorStore`는 메모리라서 앱을 껐다 켜면 **다시 임베딩**합니다. 파일로 저장할 수 있습니다.

```java
// 빈을 VectorStore가 아니라 SimpleVectorStore 타입으로 받아야 save/load가 보인다
File file = new File("vectorstore.json");
if (file.exists()) {
    simpleVectorStore.load(file);       // 임베딩 없이 바로 불러옴
} else {
    simpleVectorStore.add(chunks);
    simpleVectorStore.save(file);
}
```

- `vectorstore.json`은 `.gitignore`에 추가합니다.
- 열어 보면 **텍스트 + 1024개 숫자**가 문서마다 들어 있습니다.

---

## 8. 실습 6, `RetrievalAugmentationAdvisor`: 부품으로 조립하기

`QuestionAnswerAdvisor`는 간단하지만 바꿀 수 있는 게 적습니다. `RetrievalAugmentationAdvisor`는 RAG의 각 단계를 **부품으로 끼워 넣습니다.**

```
질문 ─▶ [질문 변환] ─▶ [검색] ─▶ [문서 합치기] ─▶ [문서 후처리] ─▶ [증강] ─▶ ChatModel
        QueryTransformer  DocumentRetriever  DocumentJoiner  DocumentPostProcessor  QueryAugmenter
        (선택)            (필수)                                                   (기본 ContextualQueryAugmenter)
```

### 8-1. 기본 조립

```java
@GetMapping("/modular")
public String modular(@RequestParam String q) {
    var advisor = RetrievalAugmentationAdvisor.builder()
            .documentRetriever(VectorStoreDocumentRetriever.builder()
                    .vectorStore(vectorStore)
                    .topK(3)
                    .similarityThreshold(0.5)
                    .build())
            .queryAugmenter(ContextualQueryAugmenter.builder()
                    .allowEmptyContext(false)     // 찾은 문서가 없으면 "모른다"로
                    .build())
            .build();

    return gemini.prompt().user(q).advisors(advisor).call().content();
}
```

- 패키지: `org.springframework.ai.rag.advisor`, `org.springframework.ai.rag.retrieval.search`, `org.springframework.ai.rag.generation.augmentation`

`ContextualQueryAugmenter`의 기본 템플릿 (2.0.2에서 확인):

```
Context information is below.
---------------------
{context}
---------------------
Given the context information and no prior knowledge, answer the query.
Follow these rules:
1. If the answer is not in the context, just say that you don't know.
2. Avoid statements like "Based on the context..." or "The provided information...".
Query: {query}
Answer:
```

찾은 문서가 **없을 때** 쓰는 템플릿:
```
The user query is outside your knowledge base.
Politely inform the user that you can't answer it.
```

### 해 보기
- `/rag/modular?q=주차 지원 돼?` → 문서가 없을 때 템플릿이 쓰여 정중하게 거절하나요?
- `allowEmptyContext(true)`로 바꾸면 → 문서 없이 **모델이 아는 대로** 답합니다. 차이를 봅니다.

### 8-2. (선택) 질문 재작성 붙이기

```java
.queryTransformers(RewriteQueryTransformer.builder()
        .chatClientBuilder(ollama.mutate())     // 재작성용 LLM (05장의 mutate)
        .build())
```

- "아 근데 그 할머니 돌아가셨을 때 쉬는 거 있잖아 그거 며칠임?" 같은 **구어체 질문**을 검색하기 좋은 문장으로 바꾼 뒤 검색합니다.
- 주의: LLM 호출이 **한 번 더** 생깁니다. (느려지고 토큰이 듭니다)
- 패키지: `org.springframework.ai.rag.preretrieval.query.transformation.RewriteQueryTransformer`

---

## 9. 정리

| 하고 싶은 것 | 쓰는 것 |
|---|---|
| 문서 저장/검색 | `VectorStore` (`SimpleVectorStore`) |
| 검색 조건 | `SearchRequest.builder().query().topK().similarityThreshold().filterExpression()` |
| 가장 쉬운 RAG | `QuestionAnswerAdvisor.builder(vectorStore)` |
| 찾은 문서 보기 | `.chatClientResponse().context().get(QuestionAnswerAdvisor.RETRIEVED_DOCUMENTS)` |
| 요청마다 필터 | `.advisors(a -> a.param(QuestionAnswerAdvisor.FILTER_EXPRESSION, "..."))` |
| 긴 문서 | `TextReader` → `TokenTextSplitter` → `vectorStore.add()` |
| 부품 조립 RAG | `RetrievalAugmentationAdvisor` + `VectorStoreDocumentRetriever` + `ContextualQueryAugmenter` |

---

## 10. 자주 하는 실수

| 실수 | 결과 / 해결 |
|---|---|
| `SimpleVectorStore` 빈을 안 만듦 | 자동 구성이 없습니다. `RagConfig`에서 직접 만듭니다. |
| 1.x 의존성 이름(`spring-ai-advisors-vector-store`) | 2.0.2는 `spring-ai-vector-store-advisor` |
| `topK`/threshold 기본값을 믿음 | 기본은 topK 4, **기준값 없음**. 관계없는 문서도 프롬프트에 들어갑니다. |
| 앱 재시작마다 전부 재임베딩 | `SimpleVectorStore.save/load` 또는 실제 DB(PGvector 등) |
| 청크를 너무 크게/작게 | 크기를 바꿔 가며 직접 비교합니다. 정답은 문서마다 다릅니다. |
| 필터 문자열에 사용자 입력을 이어 붙임 | `FilterExpressionBuilder` 사용 |
| 저장할 때와 검색할 때 임베딩 모델이 다름 | 같은 모델이어야 합니다. (07장) |
| RAG면 환각이 0이라고 믿음 | 검색이 틀리면 답도 틀립니다. **찾은 문서를 꼭 확인**합니다. (`/ask/debug`) |

---

## 11. 확인 문제

1. RAG의 R, A, G는 각각 이 장의 어떤 부품이 하나요?
2. `SimpleVectorStore`에 조건 없이 검색하면 몇 개가 나오나요? 그게 왜 문제인가요?
3. `Document.getScore()`와 메타데이터의 `distance`의 관계는?
4. 긴 문서를 그대로 넣지 않고 청크로 자르는 이유는?
5. 메타데이터 필터는 실무에서 어떤 용도로 쓰나요?
6. `QuestionAnswerAdvisor`와 `RetrievalAugmentationAdvisor`의 차이는?

<details>
<summary>정답</summary>

1. R(검색): `VectorStore.similaritySearch` / `DocumentRetriever`, A(증강): Advisor가 프롬프트에 문서를 붙임 / `QueryAugmenter`, G(생성): `ChatModel`
2. 기본 topK 4개가 기준값 없이 다 나옵니다. 관계없는 문서까지 프롬프트에 들어가 답을 흐리고 토큰을 낭비합니다.
3. `distance = 1 - score`. score는 높을수록, distance는 낮을수록 비슷합니다.
4. 임베딩 하나에 너무 많은 내용이 섞이면 검색이 부정확해지고, 프롬프트에 필요 없는 내용까지 들어갑니다. 모델의 입력 길이 제한도 있습니다.
5. 부서/사용자/권한별로 볼 수 있는 문서만 검색하게 하거나, 문서 종류와 연도로 범위를 좁힙니다.
6. `QuestionAnswerAdvisor`는 검색+증강을 한 번에 하는 간단한 방식이고, `RetrievalAugmentationAdvisor`는 질문 변환, 검색, 합치기, 후처리, 증강을 부품으로 갈아 끼울 수 있습니다.

</details>

---

## 12. 체크리스트

- [x] 실습 1: `SimpleVectorStore`에 FAQ 넣고 검색, 기본값 확인
- [x] 실습 2: `QuestionAnswerAdvisor`, 찾은 문서 확인
- [x] 실습 3: `topK`, `similarityThreshold` 표 채우기
- [x] 실습 4: 메타데이터 필터
- [x] 실습 5: `TextReader` + `TokenTextSplitter`로 사내 규정 적재, 청크 크기 비교
- [x] 실습 6: `RetrievalAugmentationAdvisor`

## 13. 내가 부딪힌 것

(실습하면서 채웁니다)

---

← 이전: [[Spring AI 07 Embedding]] / → 다음: [[Spring AI 09 Advisor]] / 목차: [[Spring AI 학습 로드맵]]
