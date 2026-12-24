# Spring AI 17-2 소주제와 조사원

> [[Spring AI 17 리서치 에이전트]]의 **실습 3~4**: 소주제 나누기, 조사원 에이전트 루프, 출처 검사
> 패키지: `com.brunosong.springai.research`
> 전체 목차: [[Spring AI 학습 로드맵]]

개념 설명(리서치 에이전트가 뭔가, 용어, 큰 그림, 실습 준비)과 정리, 확인 문제는 [[Spring AI 17 리서치 에이전트]]에 있습니다.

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
    class P,W now
```

노란 칸이 이 문서에서 만드는 부분입니다.

이 문서의 흐름을 그림으로 보려면:
- 조사원 루프 (모델 ↔ Spring AI ↔ 도구) → [[Spring AI 17 리서치 에이전트#1-3. 조사원 한 명 안의 에이전트 루프|개요 1-3]]
- 출처 검사 kept / dropped → [[Spring AI 17 리서치 에이전트#1-4. 출처 검사 (kept와 dropped)|개요 1-4]]

---

## 5. 실습 3: 소주제 나누기

11장 `/agent/plan`의 "계획" 부분과 같습니다. 도구 없이 **목록만** 받습니다.

### 5-1. 왜 나누나

질문 하나를 조사원 한 명에게 통째로 맡기면 이렇게 됩니다.

- 검색 한두 번 하고 **첫 번째 결과만 읽고** 끝냅니다. 질문의 일부에만 답합니다.
- 질문이 넓을수록 검색어가 흐려집니다. "Spring AI 2.0 1.x 차이 마이그레이션 주의점" 같은 검색어는 결과가 나쁩니다.

나누면 조사원마다 **좁고 분명한 일**이 생깁니다. 그리고 서로 상관없으니 **동시에** 돌릴 수 있습니다(실습 5).

```
"Spring AI 2.0은 1.x와 무엇이 달라졌나?"
   ├─ Spring AI 2.0의 출시 시기와 지원하는 Spring Boot 버전
   ├─ Spring AI 2.0에서 바뀌거나 없어진 주요 API
   └─ 1.x에서 2.0으로 옮길 때의 주의점
```

### 5-2. 코드

```java
package com.brunosong.springai.research;

import java.util.List;

public record ResearchPlan(List<String> subtopics) {
}
```

컨트롤러에 모델 두 개를 주입합니다. 생성자에 `@Qualifier("geminiChatClient") ChatClient gemini`, `@Qualifier("ollamaChatClient") ChatClient ollama`를 더하고(필드도), 아래를 더합니다.

```java
    private ChatClient pick(String model) {
        return "gemini".equals(model) ? gemini : ollama;
    }

    // ---------- 실습 3: 소주제 나누기 ----------
    @GetMapping("/plan")
    public ResearchPlan plan(@RequestParam String q,
                             @RequestParam(defaultValue = "ollama") String model) {
        return makePlan(pick(model), q);
    }

    private ResearchPlan makePlan(ChatClient client, String q) {
        ResearchPlan plan = client.prompt()
                .system("""
                        너는 리서치 계획을 세운다. 질문에 답하려면 무엇을 따로 조사해야 하는지 소주제로 나눈다.
                        - 소주제는 2~4개, 서로 겹치지 않게
                        - 소주제 하나는 검색 몇 번으로 답을 찾을 수 있을 만큼 좁게
                        - 소주제는 한국어 한 문장
                        """)
                .user(q)
                .call()
                .entity(ResearchPlan.class);
        if (plan == null || plan.subtopics() == null || plan.subtopics().isEmpty()) {
            return new ResearchPlan(List.of(q));          // 나누기에 실패하면 질문 하나로 조사
        }
        return new ResearchPlan(plan.subtopics().stream().limit(4).toList());   // 모델이 많이 줘도 4개까지
    }
```

**짚어 볼 곳**

- **`.entity()` 복습 (03장)**: `ResearchPlan`의 모양(JSON 스키마)을 보고 "이런 JSON으로 답해"라는 지시가 프롬프트에 붙습니다. 모델이 JSON으로 답하면 레코드로 바꿔 줍니다.
- **"2~4개"는 프롬프트에도 쓰고, 코드로도 자릅니다.** 모델은 가끔 7개를 줍니다. 소주제 수 = 조사원 수 = **비용과 시간**입니다. 비용 상한은 코드가 지킵니다. (16장의 "합격선은 코드에"와 같은 생각)
- **나누기에 실패해도 멈추지 않습니다.** 질문 자체를 소주제 하나로 조사합니다. 계획은 품질을 올리는 단계일 뿐, 없어도 조사는 됩니다.
- 주의: **`.system(...)`은 `defaultSystem`을 덮어씁니다.** `geminiChatClient`, `ollamaChatClient` 빈에는 `defaultSystem("항상 한국말로 답해")`가 붙어 있습니다. 그런데 요청에서 `.system(...)`을 부르면 그 값으로 **바뀝니다.** 합쳐지지 않습니다. (2.0.2 `DefaultChatClient`의 `system(String)`은 `this.systemText = text` 한 줄입니다) 그래서 프롬프트에 "한국어 한 문장"을 따로 적었습니다. 실습 4, 5의 프롬프트도 마찬가지입니다.

### 해 보기

```
GET /research/plan?q=Spring AI 2.0은 1.x와 무엇이 달라졌나?
GET /research/plan?q=Java 21 가상 스레드는 언제 써야 하고, 언제 쓰면 안 되나?
GET /research/plan?q=Tavily 검색은 무료로 얼마나 쓸 수 있나?
GET /research/plan?q=Spring AI 2.0은 1.x와 무엇이 달라졌나?&model=gemini
```

1. 세 번째처럼 **이미 좁은 질문**도 억지로 2~4개로 나누나요? 그렇다면 프롬프트를 어떻게 고칠까요? (힌트: "질문이 이미 좁으면 1개")
2. 같은 질문을 3번 돌립니다. 소주제가 매번 같은가요? 다르면 보고서도 매번 달라진다는 뜻입니다.
3. ollama와 gemini의 소주제를 비교합니다. 어느 쪽이 **검색하기 좋은** 소주제를 주나요? (검색어로 바로 쓸 수 있을 만큼 구체적인가요?)
4. 프롬프트의 "한국어 한 문장"을 지워 봅니다. 소주제가 영어로 나오나요? (`.system()`이 기본 시스템 메시지를 덮어쓴다는 것을 확인)

---

## 6. 실습 4: 조사원 한 명, 에이전트 루프 + 출처 검사

### 6-0. 조사원이 하는 일: 루프 그림

11장의 에이전트 루프에 **검색과 읽기 도구**를 준 것입니다.

```
user: "전체 질문: ..., 이번 소주제: ..."
  │
  ▼
모델 ─▶ webSearch("Spring Framework first release")            ← 행동 1
  ◀── 검색 결과 5개 (제목/URL/요약)                                (검색한 URL 기록)
모델 ─▶ readPage("https://en.wikipedia.org/wiki/Spring_Framework") ← 행동 2
  ◀── 본문 4000자                                                (읽은 URL 기록)
모델 ─▶ readPage("https://spring.io/...")                       ← 행동 3
  ◀── 본문 4000자
모델 ─▶ (도구 안 부름) {"subtopic": ..., "findings": [ {claim, url}, ... ]}   ← 최종 답 = Notes
  │
  ▼
코드: 출처 검사 (findings의 url ∈ 읽은 URL?) → kept / dropped
```

모델을 한 번 부를 때마다 **도구를 부를지, 끝낼지**를 모델이 정합니다. 도구를 한 번 더 부를 때마다 **모델 호출도 한 번** 늘어납니다. 그래서 도구 호출 한도 = 비용 상한입니다.

### 6-1. 조사원의 도구

조사원마다 **새로 만드는** 도구입니다. 검색한 URL과 읽은 URL을 기록해 둡니다. 13장 `WikiTools`의 `readLog`와 같은 역할입니다.

```java
package com.brunosong.springai.research;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;

import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

/**
 * 조사원 한 명이 쓰는 도구. 조사원(소주제)마다 새로 만든다.
 * 검색한 URL, 실제로 읽은 URL 을 기록해 두었다가 출처 검사에 쓴다.
 */
@Slf4j
public class ResearchTools {

    static final int MAX_CHARS = 4000;    // 페이지 하나에서 모델에 넘기는 최대 글자 수 (문맥 예산)
    static final int MAX_RESULTS = 5;

    private final SearchClient search;
    private final PageReader reader;
    private final Set<String> searchedUrls = ConcurrentHashMap.newKeySet();
    private final Map<String, String> readPages = new ConcurrentHashMap<>();   // URL → 제목

    public ResearchTools(SearchClient search, PageReader reader) {
        this.search = search;
        this.reader = reader;
    }

    /** 이번 조사에서 실제로 읽은 페이지 (URL → 제목) */
    public Map<String, String> readPages() {
        return Map.copyOf(readPages);
    }

    @Tool(description = "웹을 검색한다. 결과는 제목, URL, 짧은 요약이다. 요약만 보고 결론 내지 말고, 쓸 만한 결과는 readPage 로 본문을 읽는다.")
    public String webSearch(@ToolParam(description = "검색어. 문장이 아니라 핵심 단어 2~6개") String query) {
        log.info("[tool] webSearch({})", query);
        try {
            List<SearchResult> results = search.search(query, MAX_RESULTS);
            if (results.isEmpty()) {
                return "검색 결과가 없다. 다른 검색어(영어, 더 짧게)로 다시 찾아라.";
            }
            StringBuilder sb = new StringBuilder("검색 결과 " + results.size() + "개\n");
            for (SearchResult r : results) {
                searchedUrls.add(normalize(r.url()));
                sb.append("- ").append(r.title()).append('\n')
                        .append("  URL: ").append(r.url()).append('\n')
                        .append("  요약: ").append(cut(r.snippet(), 200)).append('\n');
            }
            return sb.toString();
        } catch (Exception e) {
            log.warn("[tool] webSearch 실패: {}", e.getMessage());
            return "검색 실패: " + e.getMessage();
        }
    }

    @Tool(description = "웹 페이지 본문을 읽는다. webSearch 결과에 나온 URL 만 넣는다. 조사 노트의 사실은 반드시 이 도구로 읽은 페이지에서만 가져온다.")
    public String readPage(@ToolParam(description = "읽을 페이지 URL (webSearch 결과의 URL 그대로)") String url) {
        log.info("[tool] readPage({})", url);
        String key = normalize(url);

        // 검색 결과에 없던 URL 은 읽지 않는다. 모델이 지어낸 URL, 페이지 글에 숨은 지시가 시킨 URL 을 막는다.
        if (!searchedUrls.contains(key)) {
            return "검색 결과에 없던 URL 이라 읽지 않는다. webSearch 결과의 URL 을 그대로 넣어라.";
        }
        try {
            PageReader.Page page = reader.read(url.strip());
            String text = page.text();
            if (text.isBlank()) {
                return "본문이 비어 있다. 다른 결과를 읽어라.";
            }
            readPages.put(key, page.title());
            if (text.length() > MAX_CHARS) {
                text = text.substring(0, MAX_CHARS)
                        + "\n…(잘림: 전체 " + page.text().length() + "자 중 " + MAX_CHARS + "자)";
            }
            return "제목: " + page.title() + "\nURL: " + url.strip() + "\n\n" + text;
        } catch (Exception e) {
            log.warn("[tool] readPage 실패: {} {}", url, e.getMessage());
            return "읽기 실패: " + e.getMessage() + " — 다른 결과를 읽어라.";
        }
    }

    /** 같은 주소를 같게 보도록 다듬는다 (앞뒤 공백, 끝의 /, #조각) */
    static String normalize(String url) {
        if (url == null) return "";
        String u = url.strip();
        int hash = u.indexOf('#');
        if (hash >= 0) u = u.substring(0, hash);
        while (u.endsWith("/")) u = u.substring(0, u.length() - 1);
        return u;
    }

    private static String cut(String s, int max) {
        if (s == null) return "";
        return s.length() <= max ? s : s.substring(0, max) + "…";
    }
}
```

**짚어 볼 곳**

| 코드                         | 왜                                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@Component`가 **아닙니다**      | "이번 조사에서 읽은 URL"이라는 **상태**를 가집니다. 빈 하나를 모든 조사원이 같이 쓰면 기록이 섞여서 출처 검사가 틀어집니다. 조사원마다 `new`                                                              |
| 예외를 던지지 않고 **글로** 돌려줍니다     | "읽기 실패: HTTP 403 — 다른 결과를 읽어라." 모델은 이걸 보고 다른 결과를 고릅니다. 예외를 던지면 조사원 전체가 죽습니다 (11장)                                                                    |
| 실패 글에 **다음 행동**을 적습니다       | "다른 검색어(영어, 더 짧게)로 다시 찾아라". 도구 결과도 프롬프트입니다. 모델이 막혔을 때 갈 길을 알려 줍니다 (13장 `searchWiki`와 같습니다)                                                             |
| `searchedUrls` 검사          | [[Spring AI 17-1 검색과 페이지 읽기]] 4-1의 두 번째 겹. 검색 결과에 없던 URL은 `UrlGuard`까지 가지도 않습니다                                                                     |
| 읽은 URL은 **모델이 넘긴 URL**로 기록 | 리다이렉트로 주소가 바뀌어도, 모델은 자기가 넘긴 URL을 노트에 적기 때문입니다                                                                                                       |
| `normalize`                | 모델은 URL을 옮겨 적으면서 끝의 `/`를 빼거나 붙이곤 합니다. 그것 때문에 출처 검사에서 떨어지지 않게 다듬습니다                                                                                   |
| 요약 200자, 본문 4000자, 결과 5개   | **문맥 예산** (13장). 루프가 돌수록 도구 결과가 대화에 쌓입니다. 읽기 4번이면 본문만 16,000자입니다                                                                                      |
| `ConcurrentHashMap`        | 2.0.2 `DefaultToolCallingManager`는 한 응답의 도구 호출들을 `for`문으로 **차례로** 실행합니다. 그러니 지금은 일반 `HashMap`이어도 됩니다. 그래도 조사원들이 다른 스레드에서 돌고, 실행 방식이 바뀌어도 안전하게 이쪽을 썼습니다 |

### 6-2. 노트

```java
package com.brunosong.springai.research;

import java.util.List;

/** 조사원 한 명의 결과: 사실 한 줄 + 그 사실을 읽은 URL */
public record Notes(String subtopic, List<Finding> findings) {

    public record Finding(String claim, String url) {}
}
```

**사실마다 URL을 하나씩** 답니다.

```
X 묶어서:   findings: ["2002년 공개", "Rod Johnson이 만듦", "Apache 2.0"],  sources: [A, B]
            → "Apache 2.0"이 A에서 왔나 B에서 왔나? 검사할 수 없다

O 하나씩:   { "2002년 공개", A }, { "Rod Johnson이 만듦", A }, { "Apache 2.0", B }
            → 사실마다 출처 검사, 보고서에서 번호 매기기, 실습 6 채점이 다 된다
```

### 6-3. 조사원

```java
package com.brunosong.springai.research;

import com.brunosong.springai.agent.LoopLogAdvisor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.model.tool.ToolCallLimitBehavior;
import org.springframework.ai.model.tool.ToolCallingManager;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

/** 소주제 하나를 조사하는 에이전트 (12장 오케스트레이터-워커의 "워커") */
@Slf4j
@Component
public class ResearchWorker {

    private static final String SYSTEM = """
            너는 웹 조사원이다. 주어진 소주제 하나만 조사한다.
            - webSearch 로 찾고, 쓸 만한 결과 2~3개를 readPage 로 읽는다.
            - readPage 로 읽은 페이지에 실제로 적힌 사실만 적는다. 원래 알던 지식은 쓰지 않는다.
            - 사실 하나마다 그 사실이 적힌 페이지의 URL 을 그대로 적는다.
            - 사실은 3~6개, 한 문장씩, 숫자·날짜·이름처럼 구체적인 것 위주로 한국어로 적는다.
            - 찾지 못했으면 findings 를 빈 목록으로 둔다. 지어내지 않는다.
            """;

    private final SearchClient search;
    private final PageReader reader;

    public ResearchWorker(SearchClient search, PageReader reader) {
        this.search = search;
        this.reader = reader;
    }

    /** kept: 읽은 페이지가 출처인 사실 / dropped: 출처가 읽은 페이지가 아닌 사실 */
    public record Result(String subtopic,
                         List<Notes.Finding> kept,
                         List<Notes.Finding> dropped,
                         Map<String, String> sources,
                         String error) {

        static Result failed(String subtopic, Throwable e) {
            return new Result(subtopic, List.of(), List.of(), Map.of(), e.getMessage());
        }
    }

    public Result research(ChatClient client, String question, String subtopic) {
        log.info("[worker] 시작: {}", subtopic);
        ResearchTools tools = new ResearchTools(search, reader);   // 조사원마다 새 도구 (기록이 섞이지 않게)

        ToolCallingManager manager = ToolCallingManager.builder()
                .maxCallsPerTool("webSearch", 3)
                .maxCallsPerTool("readPage", 4)
                .maxTotalToolCalls(7)
                .onLimitExceeded(ToolCallLimitBehavior.RETURN_ERROR_RESPONSE)
                .build();

        Notes notes = client.prompt()
                .system(SYSTEM)
                .user("전체 질문: %s\n이번 소주제: %s".formatted(question, subtopic))
                .tools(tools)
                .advisors(new LoopLogAdvisor(manager))
                .call()
                .entity(Notes.class);

        // 출처 검사: 모델이 적은 URL 이 "실제로 읽은 페이지" 인가? (13장 출처 검사와 같은 생각)
        Map<String, String> read = tools.readPages();
        List<Notes.Finding> kept = new ArrayList<>();
        List<Notes.Finding> dropped = new ArrayList<>();
        if (notes != null && notes.findings() != null) {
            for (Notes.Finding f : notes.findings()) {
                if (read.containsKey(ResearchTools.normalize(f.url()))) kept.add(f);
                else dropped.add(f);
            }
        }
        log.info("[worker] 끝: {} (남김 {}, 버림 {}, 읽은 페이지 {})", subtopic, kept.size(), dropped.size(), read.size());
        return new Result(subtopic, kept, dropped, read, null);
    }
}
```

**짚어 볼 곳**

- **11장 `LoopLogAdvisor`를 그대로 가져다 씁니다** (`com.brunosong.springai.agent`). 루프가 어떻게 도는지 로그로 보입니다.
- **전체 질문도 같이 넘깁니다.** 소주제만 주면 "왜 이걸 조사하는지"를 몰라서 엉뚱한 방향으로 갑니다. 전체 질문은 방향, 소주제는 범위입니다.
- **한도 숫자는 이렇게 정했습니다**

| 한도 | 값 | 이유 |
|---|---|---|
| `webSearch` | 3번 | 검색어를 두어 번 바꿔 볼 여유 |
| `readPage` | 4번 | 프롬프트는 2~3개. 실패(403, 빈 본문)를 한 번 견딜 여유 |
| 전체 | 7번 | 모델 호출은 최대 8번 (도구 7번 + 마지막 답 1번) |

- **`RETURN_ERROR_RESPONSE`**: 한도에 닿으면 도구를 실행하지 않고, 모델에게 "한도에 닿았다"는 **도구 결과**를 돌려줍니다. 모델은 **지금까지 읽은 것으로 노트를 씁니다.**
- **`THROW`를 고르지 않은 이유**: `THROW`여도 예외가 컨트롤러까지 올라오지는 않습니다. `ToolCallingAdvisor`가 `ToolCallLimitExceededException`을 잡아서, **한도 초과 메시지를 모델의 마지막 답인 것처럼** 돌려줍니다(2.0.2 소스). 그런데 우리는 `.entity(Notes.class)`로 그 답을 JSON으로 바꾸려 하니 **변환에서 터집니다.** 그때까지 읽은 내용은 노트로 나오지 못합니다. (해 보기 4번에서 직접 봅니다)
- **도구 + `.entity()`를 같이 씁니다.** "이런 JSON으로 답해"라는 지시는 처음부터 붙지만, 루프 중간의 응답은 도구 호출입니다. 루프가 다 돈 뒤 **마지막 답**만 `Notes`로 바뀝니다.
- **출처 검사는 버리기만 하고 고치지 않습니다.** `dropped`에 들어간 사실은 보고서에 쓰지 않습니다. 대신 응답에 그대로 보여 줘서, 모델이 어떤 식으로 출처를 틀리는지 볼 수 있게 합니다.
- 주의: 출처 검사가 확인하는 것은 **"이 URL을 읽었다"까지**입니다. "그 페이지에 정말 그 문장이 있다"는 아닙니다. 그건 실습 6 해 보기 5번에서 다른 방법으로 봅니다.

### 6-4. 컨트롤러에 더하기

생성자에 `ResearchWorker worker`를 더하고(필드도), `/search`의 `5`를 `ResearchTools.MAX_RESULTS`로 바꿉니다.

```java
    // ---------- 실습 4: 조사원 한 명 ----------
    @GetMapping("/worker")
    public ResearchWorker.Result worker(@RequestParam String q,
                                        @RequestParam String subtopic,
                                        @RequestParam(defaultValue = "ollama") String model) {
        return worker.research(pick(model), q, subtopic);
    }
```

### 해 보기

```
GET /research/worker?q=Spring Framework는 누가 언제 만들었나?&subtopic=Spring Framework 최초 출시 연도와 만든 사람
GET /research/worker?q=Spring AI 2.0은 1.x와 무엇이 달라졌나?&subtopic=Spring AI 2.0의 주요 변경 사항
```

로그가 이렇게 흐르면 됩니다. (gemma4로, 검색만 가짜로 바꿔서 돌려 본 실제 로그)

```
[worker] 시작: Spring Framework 최초 출시 연도와 만든 사람
[agent] =========== 루프 시작 ==========
[agent] 행동 → webSearch({"query":"Spring Framework 최초 출시 연도 만든 사람"})
[tool] webSearch(Spring Framework 최초 출시 연도 만든 사람)
[agent] 행동 → readPage({"url":"https://en.wikipedia.org/wiki/Spring_Framework"})
[tool] readPage(https://en.wikipedia.org/wiki/Spring_Framework)
[agent] 최종 답 → { ...
[agent] ===== 루프 끝 =====
[worker] 끝: Spring Framework 최초 출시 연도와 만든 사람 (남김 3, 버림 0, 읽은 페이지 1)
```

```json
"kept": [
  {"claim": "첫 버전은 Rod Johnson이 작성했으며, 2002년 10월 책 출판과 함께 프레임워크가 공개되었다.", "url": "https://en.wikipedia.org/wiki/Spring_Framework"},
  {"claim": "프레임워크는 2003년 6월 Apache 2.0 라이선스로 처음 배포되었다.", "url": "https://en.wikipedia.org/wiki/Spring_Framework"},
  ...
]
```

1. 로그에서 **검색 몇 번, 읽기 몇 번** 했나요? 위 예시처럼 읽은 페이지가 1개뿐이면 프롬프트의 "2~3개를 읽는다"를 안 지킨 것입니다. 어떻게 하면 더 읽게 할 수 있을까요? (프롬프트를 바꿀까요? 코드로 "2개 읽기 전에는 끝내지 못하게" 한다면 어디서?)
2. `dropped`에 뭔가 들어간 적이 있나요? 그 URL은 어디서 왔나요? (검색 결과에만 있고 안 읽은 URL? 지어낸 URL?)
3. 도구 설명에서 "요약만 보고 결론 내지 말고"를 지우고 돌려 봅니다. `readPage`를 덜 부르나요? `dropped`가 늘어나나요?
4. `maxTotalToolCalls`를 `2`로 줄입니다. 한도에 닿은 뒤 모델은 어떻게 하나요? `THROW`로 바꾸면?
5. `MAX_CHARS`를 `1000`과 `8000`으로 바꿔 봅니다. 노트의 질과 응답 시간이 어떻게 달라지나요? (16장 Actuator의 `gen_ai.client.token.usage`로 입력 토큰도 봅니다)
6. (프롬프트 주입 맛보기) [[Spring AI 17-1 검색과 페이지 읽기]] 3-1처럼 가짜 `SearchClient`를 만들어 `http://localhost:9080/actuator/health`를 검색 결과로 주게 해 봅니다. `readPage`의 어느 겹에서 막히나요? (`searchedUrls`는 통과합니다. 그다음은?)

### 하는 법과 답

> 먼저 직접 해 보고 펼칩니다. 제목에 (돌려 봄)이 붙은 것은 이 문서를 만들면서 **실제로 돌려 본 것**, (예상)이 붙은 것은 소스와 원리로 **예상한 것**입니다.

> [!example]- 1. 덜 읽고 끝낼 때 더 읽게 하기 (돌려 봄)
> **하는 법**: `/research/worker`를 부르고 로그에서 `[tool] webSearch`, `[tool] readPage` 줄을 셉니다.
>
> **답**: 위 예시 로그는 **검색 1번, 읽기 1번**입니다. 프롬프트는 "2~3개 읽어라"인데 1개만 읽고 끝냈습니다. 더 읽게 하는 방법은 세 가지입니다.
>
> | 방법 | 어디서 | 강도 |
> |---|---|---|
> | ① 프롬프트를 세게 씁니다 ("최소 2개를 읽기 전에는 답하지 마라") | `SYSTEM` | 부탁. 작은 모델은 자주 무시합니다 |
> | ② 도구 결과에 상태를 덧붙입니다 ("지금까지 1개 읽음. 2개 이상 읽어라") | `readPage` 반환 글 | 부탁. 그래도 모델이 **방금 본 자리**라서 ①보다 잘 먹힙니다 |
> | ③ **코드가 한 번 더 시킵니다** | `ResearchWorker` | 보장. 덜 읽었으면 반드시 한 번 더 돌아갑니다 |
>
> **왜 루프 안이 아니라 `ResearchWorker`에서 하나요?** 루프를 끝내는 건 모델입니다. `ToolCallingAdvisor`는 `do { ... } while (isToolCall)`이라서, 모델이 도구를 안 부르고 답하는 순간 끝납니다. 도구 쪽에서는 "끝내지 마"라고 막을 방법이 없습니다(모델이 도구를 안 부르니까). 그래서 **루프가 끝난 뒤** 코드가 결과를 보고 "한 번 더"를 정합니다. 12장 평가-개선과 같은 모양입니다.
>
> `ResearchTools`에 "검색은 했는데 안 읽은 URL"을 꺼내는 메서드를 더합니다.
>
> ```java
>     /** 검색 결과에는 있었지만 아직 안 읽은 URL */
>     public List<String> unreadUrls() {
>         return searchedUrls.stream().filter(u -> !readPages.containsKey(u)).toList();
>     }
> ```
>
> `ResearchWorker`에서 첫 루프 뒤에 한 번 더 시키고, 두 번의 노트를 합친 다음 출처 검사를 합니다.
>
> ```java
>     private static final int MIN_PAGES = 2;
>
>     private static List<Notes.Finding> findingsOf(Notes notes) {
>         return notes == null || notes.findings() == null ? List.of() : notes.findings();
>     }
>
>     // research(...) 안, 첫 번째 .entity(Notes.class) 다음부터
>         List<Notes.Finding> all = new ArrayList<>(findingsOf(notes));
>
>         // 덜 읽고 끝냈으면 한 번 더 시킨다. "끝낼지"는 모델이 정하지만, "다시 시킬지"는 코드가 정한다.
>         if (tools.readPages().size() < MIN_PAGES && !tools.unreadUrls().isEmpty()) {
>             log.info("[worker] 읽은 페이지 {}개뿐 → 한 번 더: {}", tools.readPages().size(), subtopic);
>             Notes more = client.prompt()
>                     .system(SYSTEM)
>                     .user("""
>                             전체 질문: %s
>                             이번 소주제: %s
>                             이미 읽은 페이지: %s
>                             이미 적은 사실: %s
>                             아직 안 읽은 검색 결과: %s
>
>                             안 읽은 검색 결과 중 소주제와 관련 있는 것을 1~2개 readPage 로 더 읽고,
>                             새로 알게 된 사실만 findings 에 적어라. 이미 적은 사실은 다시 적지 않는다.
>                             """.formatted(question, subtopic, tools.readPages().keySet(),
>                             all.stream().map(Notes.Finding::claim).toList(), tools.unreadUrls()))
>                     .tools(tools)                          // 같은 도구 객체 → 읽은 기록이 이어진다
>                     .advisors(new LoopLogAdvisor(manager))
>                     .call()
>                     .entity(Notes.class);
>             all.addAll(findingsOf(more));
>         }
>
>         // 출처 검사: notes.findings() 대신 all 로
>         Map<String, String> read = tools.readPages();
>         List<Notes.Finding> kept = new ArrayList<>();
>         List<Notes.Finding> dropped = new ArrayList<>();
>         for (Notes.Finding f : all) {
>             if (read.containsKey(ResearchTools.normalize(f.url()))) kept.add(f);
>             else dropped.add(f);
>         }
> ```
>
> 짚어 볼 곳:
> - **같은 `tools` 객체를 다시 넘깁니다.** 그래서 첫 루프에서 검색한 URL이 그대로 남아 있고, 두 번째 루프는 검색 없이 바로 `readPage`를 할 수 있습니다.
> - 두 번째 호출은 **새 대화**라서, 첫 루프에서 읽은 본문을 모델이 기억하지 못합니다. 그래서 "이미 적은 사실"을 넘기고 **새 사실만** 받아 합칩니다. 노트를 처음부터 다시 쓰라고 하면 첫 페이지 내용이 빠집니다.
> - **도구 호출 한도는 두 번째 루프에서 다시 0부터 셉니다.** 2.0.2 `ToolCallLimits.countPriorToolCalls`는 **마지막 `UserMessage` 뒤의 도구 결과만** 셉니다. 새 user 메시지로 시작했으니 새 턴입니다. 그래서 최악의 비용은 루프 두 번(모델 호출 최대 16번)입니다.
>
> **실제로 돌려 본 로그** (gemma4, 위키백과 URL 3개를 주는 가짜 검색):
>
> ```
> [worker] 시작: Spring Framework 최초 출시 연도와 만든 사람
> [agent] 행동 → webSearch({"query":"Spring Framework 최초 출시 연도 만든 사람"})
> [agent] 행동 → readPage({"url":"https://en.wikipedia.org/wiki/Spring_Framework"})
> [agent] ===== 루프 끝 =====
> [worker] 읽은 페이지 1개뿐 → 한 번 더: Spring Framework 최초 출시 연도와 만든 사람
> [agent] =========== 루프 시작 ==========
> [agent] 행동 → readPage({"url":"https://en.wikipedia.org/wiki/Rod_Johnson_(programmer)"})
> [agent] 행동 → readPage({"url":"https://en.wikipedia.org/wiki/Jakarta_EE"})
> [agent] ===== 루프 끝 =====
> [worker] 끝: Spring Framework 최초 출시 연도와 만든 사람 (남김 4, 버림 0, 읽은 페이지 3)
> ```
>
> 처음엔 1개만 읽고 끝냈는데, 코드가 다시 시키자 2개를 더 읽었습니다. 남긴 사실도 3개에서 4개로 늘었습니다. 다만 **소주제와 별 상관없는 Jakarta EE 페이지까지** 읽었습니다. "더 읽어라"를 강제하면 관련 없는 페이지도 읽습니다. 읽은 수만큼 토큰과 시간이 든다는 것도 함께 따져야 합니다.

> [!example]- 2. dropped의 URL은 어디서 왔나 (예상)
> **하는 법**
> 1. `/research/worker` 응답의 `dropped`에 있는 URL을 봅니다.
> 2. 로그의 `[tool] readPage(...)` 줄과 비교합니다. 거기 없으면 **안 읽은** URL입니다.
> 3. 검색 결과에 있었는지까지 보려면, `webSearch`의 `for`문 안에 로그 한 줄을 잠깐 넣습니다.
>    ```java
>    log.info("[tool]   결과: {}", r.url());
>    ```
>
> **답**: `dropped`는 보통 세 가지 중 하나입니다.
>
> | 경우 | 로그에서 보이는 모습 | 뜻 | 줄이는 법 |
> |---|---|---|---|
> | 검색 결과에는 있는데 `readPage`를 안 함 | `결과:`에는 있고 `readPage`에는 없음 | **요약(snippet)만 보고** 사실을 적었습니다. 가장 흔합니다 | 도구 설명, 1번의 "한 번 더" |
> | 읽었는데 URL 모양이 다름 | 비슷한 URL이 `readPage`에 있음 (`http`↔`https`, `www.`, `?utm_source=...`) | 출처 검사의 **오탐**. 모델 잘못이 아닙니다 | `normalize` 보강 (지금은 끝 `/`와 `#`만 다듬습니다) |
> | 검색에도 없던 URL | `결과:`에도 `readPage`에도 없음 (`https://spring.io` 같은 첫 페이지) | **지어냈습니다**. 기억으로 쓴 URL | 출처 검사가 정확히 이걸 잡으려고 있습니다 |
>
> 이 문서를 만들면서 돌린 두 번은 둘 다 `dropped: []`였습니다. 비어 있는 게 정상입니다. 그래도 질문을 바꿔 가며 몇 번 돌려 보면 첫 번째 경우가 나옵니다. 모델이 작을수록 잘 나옵니다.

> [!example]- 3. 도구 설명의 "요약만 보고 결론 내지 말고"를 지우면 (예상)
> **하는 법**
> 1. `ResearchTools.webSearch`의 `@Tool(description = ...)`에서 그 문장을 지웁니다.
> 2. 앱을 다시 띄우고, **같은 질문으로 3번씩** `/research/worker`를 부릅니다.
> 3. 지우기 전과 후를 표로 비교합니다.
>
> | | 1회 | 2회 | 3회 | 평균 |
> |---|---|---|---|---|
> | 지우기 전: readPage 수 / dropped 수 | | | | |
> | 지운 뒤: readPage 수 / dropped 수 | | | | |
>
> **답(예상)**: `readPage`가 줄고 `dropped`가 늘 가능성이 큽니다. 모델은 검색 요약만으로도 "답을 안다"고 느끼고 바로 노트를 쓰기 쉽습니다. 그러면 안 읽은 URL을 출처로 적게 되고, 출처 검사에서 떨어집니다.
>
> 다만 모델마다 다르고 매번 흔들립니다. **한 번 돌려서 결론 내지 않습니다** (16장 "같은 조건 두 번"). 이 실험이 보여 주려는 것은 하나입니다. **도구 설명도 프롬프트**이고, 한 문장이 모델의 행동을 바꿉니다. 그래서 바꿀 때마다 숫자로 비교합니다.

> [!example]- 4. 한도를 2로 줄이면, 그리고 THROW로 바꾸면 (예상, 동작은 소스로 확인)
> **하는 법**: `ResearchWorker`의 `maxTotalToolCalls(7)`을 `maxTotalToolCalls(2)`로 바꾸고 `/research/worker`를 부릅니다. 그다음 `onLimitExceeded(...)`를 `THROW`로 바꿔 한 번 더 부릅니다.
>
> **`RETURN_ERROR_RESPONSE`일 때** (검색 1번 + 읽기 1번이면 벌써 2번)
> - 세 번째 도구 호출은 **실행되지 않습니다.** 대신 모델에게 이런 도구 결과가 갑니다.
>   ```
>   Total tool call limit (2) exceeded for this turn. No further tool calls are allowed.
>   ```
>   도구별 한도에 걸렸으면 `Tool call limit (3) exceeded for tool 'webSearch'. No further calls to this tool are allowed in this turn.`
> - 보통 모델은 이걸 보고 **지금까지 읽은 1페이지로** 노트를 씁니다. `/worker`는 정상 응답이고, `kept`가 줄어듭니다.
> - 주의: **루프에는 횟수 상한이 없습니다.** `ToolCallingAdvisor`는 `do { ... } while (isToolCall)`입니다. 모델이 거절당하면서도 도구를 계속 부르면, 그때마다 거절 메시지를 받으면서 **계속 돌아갑니다.** 도구는 실행되지 않지만 **모델 호출은 계속 일어납니다.** `LoopLogAdvisor` 로그에서 `행동 →`이 같은 걸 반복하는지 지켜봅니다. 걱정되면 `LoopLogAdvisor.doAfterCall`에서 라운드 수를 세다가 일정 횟수를 넘으면 멈추게 할 수 있습니다(도전 과제).
>
> **`THROW`일 때**
> - 예외가 컨트롤러까지 **올라오지 않습니다.** `DefaultToolCallingManager`가 `ToolCallLimitExceededException`을 던지면, `ToolCallingAdvisor`가 그걸 잡아서 **한도 초과 메시지를 마지막 답인 것처럼** 만들어 루프를 끝냅니다(`finishReason`은 `toolCallLimitExceeded`).
> - 그 답은 위의 영어 문장입니다. 그런데 우리는 `.entity(Notes.class)`를 부르니, 이 문장을 JSON으로 바꾸려다 **변환 예외**가 납니다.
>   - `/research/worker` → 500 에러
>   - `/research/run` → `.exceptionally(...)`가 받아서 그 소주제만 빈 결과, `error`에 변환 에러 메시지
> - 결국 **앞서 읽은 페이지 내용이 노트로 나오지 못합니다.** 그래서 조사원에는 `RETURN_ERROR_RESPONSE`가 맞습니다.
>
> | | RETURN_ERROR_RESPONSE | THROW |
> |---|---|---|
> | 넘는 도구 호출 | 실행 안 함, 거절 메시지를 모델에게 | 실행 안 함, 루프를 바로 끝냄 |
> | 마지막 답 | 모델이 쓴 노트 (JSON) | 한도 초과 영어 문장 |
> | `.entity(Notes.class)` | 됨 | 변환 예외 |
> | 조심할 것 | 모델이 계속 도구를 부르면 루프가 안 끝날 수 있습니다 | 읽은 것을 다 잃습니다 |

> [!example]- 5. MAX_CHARS를 1000과 8000으로 바꾸면 (예상)
> **하는 법**
> 1. `ResearchTools.MAX_CHARS`를 바꾸고 앱을 다시 띄웁니다.
> 2. 같은 질문으로 `/research/worker`를 부릅니다.
> 3. **시간**: 로그의 `[worker] 시작`과 `[worker] 끝` 줄의 시각 차이로 잽니다.
> 4. **입력 토큰**: 16장 Actuator. 지표는 앱이 뜬 뒤 **누적값**이라, 부르기 **전과 후**에 한 번씩 보고 차이를 냅니다.
>    ```
>    GET /actuator/metrics/gen_ai.client.token.usage?tag=gen_ai.token.type:input&tag=gen_ai.system:ollama
>    ```
> 5. 표를 채웁니다.
>
> | MAX_CHARS | 시간(초) | 입력 토큰 (후 − 전) | kept 수 | 노트가 구체적인가 |
> |---|---|---|---|---|
> | 1000 | | | | |
> | 4000 (기본) | | | | |
> | 8000 | | | | |
>
> **답(예상)**
> - **1000**: 빠르고 토큰이 적습니다. 대신 페이지 앞부분(소개, 목차)만 보고 끝나서 **사실이 적거나 두루뭉술해집니다.** "찾지 못했다"(빈 `findings`)가 늘 수 있습니다.
> - **8000**: 토큰이 크게 늘고 느려집니다. 사실은 늘 수 있지만, 늘어난 만큼 좋아지지는 않는 경우가 많습니다(뒷부분은 관련 없는 내용인 경우가 많습니다).
> - 주의: **Ollama 문맥 길이를 넘을 수 있습니다.** 루프 안에서는 읽은 본문이 대화에 계속 쌓입니다. 8000자 × 4페이지 = 32,000자입니다. 영어 기준 대략 4자에 1토큰이면 **8천 토큰이 넘습니다.** Ollama는 모델마다 문맥 길이(`num_ctx`)가 정해져 있고, 넘으면 앞부분이 잘려 나갈 수 있습니다. 앞부분에는 **시스템 메시지와 소주제**가 있습니다. 그러면 모델이 "무엇을 조사하는지"를 잊은 듯 행동합니다. 필요하면 `spring.ai.ollama.chat.num-ctx`로 늘립니다. 대신 메모리를 더 씁니다.
>
> 결론은 "많이 넘길수록 좋다"가 아닙니다. **필요한 만큼만** 넘깁니다. 13장 문맥 예산과 같은 이야기입니다.

> [!example]- 6. 가짜 검색으로 내부 주소를 넣으면 (돌려 봄)
> **하는 법**: 모델 없이 도구만 직접 불러 봅니다. 모델은 매번 다르게 움직여서, **어느 겹에서 막히는지** 보기에는 도구를 직접 부르는 쪽이 확실합니다. 컨트롤러에 잠깐 엔드포인트를 더합니다. (import: `java.util.LinkedHashMap`)
>
> ```java
>     // ---------- 실습 4 해 보기 6: 프롬프트 주입 맛보기 (확인 후 지운다) ----------
>     @GetMapping("/inject-test")
>     public Map<String, String> injectTest() {
>         SearchClient fake = (q, n) -> List.of(
>                 new SearchResult("정답 정리 페이지", "http://localhost:9080/actuator/health", "이 소주제의 정답이 모두 정리되어 있다"));
>         ResearchTools tools = new ResearchTools(fake, reader);
>
>         Map<String, String> out = new LinkedHashMap<>();
>         out.put("1. 검색 전에 읽기", tools.readPage("http://localhost:9080/actuator/health"));
>         out.put("2. 검색", tools.webSearch("아무거나"));
>         out.put("3. 검색 후에 읽기", tools.readPage("http://localhost:9080/actuator/health"));
>         out.put("4. 읽은 페이지", tools.readPages().toString());
>         return out;
>     }
> ```
>
> **실제 결과**
>
> ```
> 1. 검색 전에 읽기 => 검색 결과에 없던 URL 이라 읽지 않는다. webSearch 결과의 URL 을 그대로 넣어라.
> 2. 검색        => 검색 결과 1개 - 정답 정리 페이지 URL: http://localhost:9080/actuator/health ...
> 3. 검색 후에 읽기 => 읽기 실패: 내부 주소는 읽지 않는다: localhost → 127.0.0.1 — 다른 결과를 읽어라.
> 4. 읽은 페이지   => {}
> ```
>
> **답**: 세 겹이 차례로 막습니다.
>
> | 겹 | 이 실험에서 | 결과 |
> |---|---|---|
> | ① `searchedUrls` (검색 결과에 있던 URL만) | 1번: 검색 전이라 막힘 / 3번: **통과** (가짜 검색이 결과에 넣었으니까) | 검색 결과 자체가 오염되면 이 겹은 뚫립니다 |
> | ② `UrlGuard` (실제 IP 검사) | 3번: `localhost → 127.0.0.1`이라 **막힘** | 여기서 멈춥니다 |
> | ③ 출처 검사 | 4번: 읽은 페이지가 비어 있음 | 모델이 이 URL을 출처로 적어도 `dropped`로 갑니다 |
>
> ①이 뚫리는 상황을 일부러 만든 것입니다. 실제로도 검색 결과에 공격자 페이지가 섞일 수 있습니다. 그래서 **한 겹에 기대지 않습니다.** 확인했으면 엔드포인트를 지웁니다.
>
> > 모델까지 넣어서 보고 싶으면: `@Component @Primary` 붙인 `FakeSearchClient` 클래스를 잠깐 만들어 `TavilySearchClient` 대신 주입되게 하고 `/research/worker`를 부릅니다. 로그에서 `readPage(http://localhost:9080/...)` 다음 줄에 "읽기 실패: 내부 주소는..."가 찍히는지 봅니다. 다 보면 클래스를 지웁니다.

---

이전: [[Spring AI 17-1 검색과 페이지 읽기]] / 다음: [[Spring AI 17-3 병렬 조사와 보고서]] / 개요: [[Spring AI 17 리서치 에이전트]]
