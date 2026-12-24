# Spring AI 13 위키 학습 도우미

> [!info] 문서 정보
> - **상태**: 진행 중 (실습 5 채점 v1까지 코드 반영)
> - **패키지**: `com.brunosong.springai.wiki`
> - **목차**: [[Spring AI 학습 로드맵]], 이전 장 [[Spring AI 12 워크플로 패턴]]

> [!abstract] 이 장을 한 문장으로
> 지금 보고 있는 **이 위키를 읽는 AI 도우미**를 만듭니다. 질문하면 위키에서 찾아 답하고, 위키로 문제를 내고, 내 답을 채점합니다.

---

## 먼저 완성품부터 보자

이 장을 끝내면 엔드포인트 세 개가 생깁니다. 코드를 보기 전에 **무엇을 넣으면 무엇이 나오는지**부터 봅니다.

```mermaid
flowchart LR
    U(["나"]) -- "질문" --> ASK["① 묻기<br>/wiki/ask"]
    U -- "문제 줘" --> QZ["② 출제<br>/wiki/quiz"]
    U -- "내 답" --> GR["③ 채점<br>/wiki/grade"]
    ASK & QZ & GR --> W[("개발위키<br>마크다운 파일들")]
```

### ① 묻기: 위키에서 찾아 답한다

```
GET /wiki/ask?q=Advisor order 값이 작으면 요청 때 먼저 실행돼?
```

```json
{
  "answer": "Advisor의 order 값이 작을수록 먼저 요청을 받고, 응답은 가장 나중에 받습니다. …\n출처: [[Spring AI 09 Advisor]] > 5. 실습 4 — 순서(order)와 context",
  "read": ["Spring AI 09 Advisor > 5. 실습 4 — 순서(`order`)와 context"],
  "citation": "✅ 실제로 읽은 절"
}
```

- `answer`: 모델의 답. 끝에 **출처**가 붙습니다.
- `read`: 모델이 이번 질문에서 **실제로 읽은 절** 목록. 코드가 기록합니다.
- `citation`: 출처가 `read`에 있는지 **코드가 검사한** 결과.

### ② 출제: 위키로 문제를 낸다

```
GET /wiki/quiz?doc=Spring AI 12 워크플로 패턴
```

```json
{"id": "df555a95", "doc": "Spring AI 12 워크플로 패턴",
 "source": "문서의 확인 문제", "question": "1. 워크플로와 에이전트의 가장 큰 차이는?"}
```

정답은 보여 주지 않습니다. `id`를 기억해 뒀다가 채점할 때 씁니다.

### ③ 채점: 내 답을 채점한다

```
GET /wiki/grade?id=df555a95&answer=워크플로는 코드가 순서를 정하고 에이전트는 모델이 정한다
```

```json
{"question": "1. 워크플로와 에이전트의 가장 큰 차이는?",
 "verdict": "CORRECT",
 "feedback": "…",
 "modelAnswer": "…"}
```

채점이 끝나면 정답(`modelAnswer`)을 보여 줍니다.

> [!tip] 이 장의 진짜 주제
> 만들어 보면 모델은 자주 틀립니다. 읽지 않은 절을 출처로 대고, 틀린 답에 부분 점수를 줍니다.
> 그래서 이 장에서 가장 많이 쓰는 기술은 "모델에게 더 잘 시키기"보다 **"모델이 한 일을 코드로 확인하기"**입니다. 위 응답의 `read`, `citation`, `verdict`가 모두 그 결과입니다.

---

## 이 장에서 배우는 것

| 실습  | 만드는 것                     | 핵심 질문                         |
| --- | ------------------------- | ----------------------------- |
| 1   | `WikiTools`: 위키 읽기 도구 3개 | 모델에게 파일을 어떻게 읽힐까요?             |
| 2   | `/wiki/ask`: 묻기 에이전트     | 모델이 도구를 어떤 순서로 쓰나요? 왜 엉뚱하게 찾나요? |
| 3   | 출처 검사                     | 모델이 단 출처가 진짜인지 어떻게 알까요?        |
| 4   | `/wiki/quiz`: 출제         | LLM 없이 할 수 있는 일은 무엇인가요?        |
| 5   | `/wiki/grade`: 채점        | LLM 채점자는 왜 모두 "부분 점수"를 줄까요?    |

```mermaid
flowchart LR
    S1["실습 1<br>도구"] --> S2["실습 2<br>묻기"] --> S3["실습 3<br>출처 검사"]
    S1 --> S4["실습 4<br>출제"] --> S5["실습 5<br>채점"]
```

실습 2와 3은 **에이전트**(모델이 순서를 정함), 실습 4와 5는 **워크플로**(코드가 순서를 정함)입니다. 둘 다 실습 1의 도구를 씁니다.

---

## 용어 정리

| 용어 | 뜻 |
| --- | --- |
| **에이전틱 검색** (Agentic search) | 모델이 검색 도구를 **스스로 골라 여러 번** 부르며 답을 찾는 방식. 08장 RAG는 코드가 한 번 검색해서 붙여 줬습니다 |
| **컨텍스트 창** (Context window) | 모델이 한 번의 호출에서 볼 수 있는 텍스트(시스템 + 대화 + 도구 결과)의 최대 크기. 토큰 단위로 셉니다 |
| **문맥 예산** (Context budget) | 컨텍스트 창은 한정돼 있으므로, 그 안에 무엇을 넣을지 아껴 쓰는 것 |
| **도구** (Tool) | 모델이 "불러 달라"고 요청할 수 있는 Java 메서드. `@Tool`을 붙입니다 (06장) |
| **근거 제시** (Citation) | 답이 어디서 왔는지 출처를 다는 것 |
| **환각** (Hallucination) | 모델이 사실이 아닌 것을 사실처럼 말하는 것. 이 장에서는 **없는 문서 이름**, **읽지 않은 절**로 나타났습니다 |
| **경로 탈출** (Path traversal) | `../../`처럼 위로 올라가는 경로로 허용된 폴더 **밖의 파일**을 여는 공격 |
| **모범 답안** (Answer key) | 채점 기준이 되는 정답. 채점이 끝난 뒤에만 보여 줍니다 |
| **LLM 채점자** (LLM-as-a-judge) | LLM에게 답이 맞는지 판정시키는 것. 12장 평가-개선의 평가자와 같습니다 |

---

## 준비

### 설정: 위키 폴더 위치

위키 경로는 사람마다 다르므로 설정으로 뺍니다. 개인 경로이므로 git에 올라가지 않는 `application-local.yaml`에 넣습니다.

```yaml
# src/main/resources/application-local.yaml 맨 아래
wiki:
  root: D:/WIKI/브루노송/개발위키
```

> [!tip] Windows 경로
> Windows라도 `/`를 쓰면 됩니다. `\`를 쓰면 YAML에서 `\\`로 두 번 써야 합니다.

> [!warning] 앱이 뜨려면 MCP 서버가 필요합니다
> 10장 이후로 이 앱은 시작할 때 `mcp-server`(8081)에 연결합니다. 8081을 다른 프로그램이 쓰고 있으면 포트를 바꿔 띄웁니다.
> ```bash
> ./gradlew :mcp-server:bootRun --args='--server.port=8091'
> ./gradlew bootRun --args='--spring.profiles.active=local --spring.ai.mcp.client.streamable-http.connections.order-server.url=http://localhost:8091'
> ```

### 만들 파일

```
com.brunosong.springai.wiki
├── WikiTools.java       ← 실습 1: 위키 읽기 도구
├── WikiController.java  ← 실습 2~5: 엔드포인트
└── WikiQuiz.java        ← 실습 4·5: 출제와 채점
```

11장의 `LoopLogAdvisor`(`agent` 패키지)도 가져다 씁니다. 에이전트가 도구를 어떤 순서로 부르는지 로그로 보여 줍니다.

---

## 실습 1: 위키 읽기 도구 (`WikiTools`)

### 1-1. 왜 도구가 세 개인가

가장 쉬운 방법은 `readDoc(문서)` 하나로 문서를 통째로 주는 것입니다. 그런데 이 위키의 12장 문서 하나가 **1,601줄, 54,459자**입니다. 통째로 넣으면 이렇게 됩니다.

```mermaid
flowchart LR
    D["문서 통째로<br>5만 자"] --> P1["컨텍스트 창 초과<br>앞부분이 잘림"]
    D --> P2["느려짐"]
    D --> P3["중요한 한 줄이 묻힘"]
    S["필요한 절만<br>3천 자 이하"] --> OK["빠르고 정확"]
    style OK stroke-width:3px
```

그래서 **사람이 두꺼운 책에서 답을 찾는 순서**대로 도구를 나눕니다. 색인에서 찾고, 목차를 보고, 그 절만 폅니다.

```mermaid
flowchart LR
    T1["searchWiki<br>어느 문서에 있지?"] --> T2["listSections<br>그 문서 어느 절이지?"] --> T3["readSection<br>그 절만 읽기"]
```

### 1-2. 각 도구가 돌려주는 것 (실제 출력)

코드를 보기 전에, 모델이 각 도구를 불렀을 때 **실제로 받는 글**을 봅니다. 아래는 이 위키에 직접 돌려 본 결과입니다.

**① `searchWiki("Advisor order")`**: 어느 문서에 있나

```
검색 결과 (검색어 [advisor, order], 상위 8개 / 전체 51개)
- Spring AI 09 Advisor (검색어 2/2, 155줄) : [6. 여러 Advisor의 **실행 순서**(`order`)와 …, | **`order`** … **숫자가 작을수록 먼저** 요청을 받고,…]
- Spring AI 11 Agent 기초 (검색어 2/2, 64줄) : [ToolCallingAdvisor.DEFAULT_ORDER = …, 09장 양파 구조에서 **order가 작을수록 바깥**이었다. …]
- Spring AI 10 MCP (검색어 2/2, 53줄) : […]
…
```

- 검색어를 **단어별로** 나눠 찾습니다 (`advisor`, `order`).
- 검색어가 많이 들어간 문서, 그다음 맞은 줄이 많은 문서가 위로 옵니다.
- 맞은 줄을 두 개씩 보여 줍니다. 모델은 이것을 보고 어느 문서를 열지 고릅니다.

**② `listSections("Spring AI 09 Advisor")`**: 목차

```
Spring AI 09 Advisor 목차 (35개)
# Spring AI 09 Advisor
## 이 장에서 배우는 것
## 📖 용어 정리
## 1. 큰 그림
### 지금까지 써 온 Advisor (2.0.2 `getOrder()` 실제 값)
## 2. 실습 1 — `SimpleLoggerAdvisor`: 모델이 실제로 받는 것 보기
…
```

본문 없이 제목 줄만 돌려줍니다. 짧습니다.

**③ `readSection("Spring AI 09 Advisor", "5-1")`**: 절 하나

```
### 5-1. 순서 확인용 Advisor

(java 코드 블록 시작)
@Slf4j
public class OrderLogAdvisor implements CallAdvisor {
…
```

제목 줄부터 **다음 같은 수준 제목 직전까지** 돌려줍니다(1,502자). 절이 3,000자보다 길면 잘라서 끝에 이렇게 붙입니다.

```
…(잘림: 전체 3233자 중 3000자. 더 필요하면 하위 절을 따로 읽어라)
```

**④ 실패할 때**: 예외 대신 **다음에 할 일**을 돌려줍니다

```
'Spring AI 09 Advisor' 에 '실습 9' 절이 없다. listSections 로 정확한 제목을 확인해라.
'../../Windows/win' 문서가 없다. searchWiki 로 정확한 문서 이름을 먼저 찾아라.
```

> [!important] 도구의 결과는 모델이 읽는 글입니다
> 도구가 돌려준 문자열은 그대로 모델의 입력이 됩니다. 그래서 실패 메시지에 **"다음에 무엇을 하라"** 를 적으면 모델이 그 말을 읽고 스스로 고칩니다. 예외를 던지면 모델은 아무것도 배우지 못하고 요청이 끝납니다.

### 1-3. 코드

```java
package com.brunosong.springai.wiki;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Locale;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.stream.Stream;

/**
 * 위키(마크다운 폴더)를 읽기만 하는 도구 모음.
 * 에이전트는 이 도구로 "찾기 → 목차 보기 → 필요한 절만 읽기"를 스스로 한다.
 */
@Slf4j
public class WikiTools {

    static final int MAX_CHARS = 3000;      // 한 번에 돌려주는 최대 글자 수 (문맥 예산)
    private static final int MAX_RESULTS = 8;

    private final Path root;
    private final List<String> readLog = new CopyOnWriteArrayList<>(); // 실제로 읽은 "문서 > 절" (실습 3)

    public WikiTools(Path root) {
        this.root = root.toAbsolutePath().normalize();
    }

    /** 이번 요청에서 에이전트가 실제로 읽은 절 목록 (실습 3 출처 검사용) */
    public List<String> readLog() {
        return List.copyOf(readLog);
    }

    // ========== 도구 ① 찾기 ==========

    @Tool(description = "위키 전체에서 키워드가 들어간 문서를 찾는다. 결과는 문서 이름, 맞은 줄 수 , 맞을 줄 일부다. 처음에는 항상 이 도구로 찾는다.")
    public String searchWiki(@ToolParam(description = "찾을 단어 하나. 문장이 아니라 핵심 단어") String keyword) {
        log.info("[tool] searchWiki({})", keyword);

        // "Advisor order" 처럼 여러 단어가 와도 단어별로 나눠서 찾는다
        List<String> terms = Stream.of(keyword.toLowerCase(Locale.ROOT).split("\\s+"))
                .filter(t -> !t.isBlank())
                .distinct()
                .toList();
        if (terms.isEmpty()) {
            return "검색어가 비었다. 핵심 단어 하나를 넣어라.";
        }

        // termCount: 문서에 나온 서로 다른 검색어 수, count: 맞은 줄 수
        record Hit(String doc, int termCount, long count, List<String> lines) {
        }

        List<Hit> hits = new ArrayList<>();
        for (Path file : allDocs()) {
            List<String> original = readLines(file);
            List<String> lower = original.stream().map(l -> l.toLowerCase(Locale.ROOT)).toList();

            int termCount = (int) terms.stream()
                    .filter(t -> lower.stream().anyMatch(l -> l.contains(t)))
                    .count();
            if (termCount == 0) continue;

            List<String> matched = new ArrayList<>();
            for (int i = 0; i < lower.size(); i++) {
                String l = lower.get(i);
                if (terms.stream().anyMatch(l::contains)) matched.add(original.get(i));
            }
            // 미리보기는 검색어가 많이 들어간 줄부터
            List<String> preview = matched.stream()
                    .sorted(Comparator.comparingLong((String l) -> terms.stream()
                            .filter(l.toLowerCase(Locale.ROOT)::contains).count()).reversed())
                    .limit(2)
                    .map(l -> cut(l.strip(), 80))
                    .toList();
            hits.add(new Hit(docName(file), termCount, matched.size(), preview));
        }

        if (hits.isEmpty()) {
            return "'" + keyword + "' 가 들어간 문서가 없다. 다른 단어(영어/한글, 더 짧은 단어)로 다시 찾아라.";
        }

        hits.sort(Comparator.comparingInt(Hit::termCount).reversed()
                .thenComparing(Comparator.comparingLong(Hit::count).reversed()));

        StringBuilder sb = new StringBuilder("검색 결과 (검색어 " + terms + ", 상위 "
                + Math.min(MAX_RESULTS, hits.size()) + "개 / 전체 " + hits.size() + "개)\n");
        hits.stream().limit(MAX_RESULTS).forEach(h ->
                sb.append("- ").append(h.doc())
                        .append(" (검색어 ").append(h.termCount()).append('/').append(terms.size())
                        .append(", ").append(h.count()).append("줄) : ").append(h.lines()).append('\n'));
        return sb.toString();
    }

    // ========== 도구 ② 목차 ==========

    @Tool(description = "문서의 목차(제목 줄 목록)를 보여준다. 문서를 통째로 읽지 말고 먼저 목차를 본다.")
    public String listSections(@ToolParam(description = "문서 이름 (searchWiki 결과에 나온 이름)") String doc) {
        log.info("[tool] listSections({})", doc);
        Path file = resolve(doc);
        if (file == null) return notFound(doc);
        List<String> headings = headings(readLines(file)).stream()
                .map(h -> h.text())
                .toList();
        return docName(file) + " 목차 (" + headings.size() + "개)\n" + String.join("\n", headings);
    }

    // ========== 도구 ③ 절 읽기 ==========

    @Tool(description = "문서에서 절 하나만 읽는다. 절 제목은 listSections 결과에 나온 제목을 그대로 쓴다. 하위 절까지 함께 돌려준다.")
    public String readSection(@ToolParam(description = "문서 이름 (searchWiki 결과에 나온 이름)") String doc,
                              @ToolParam(description = "읽을 절 제목 (listSections 결과의 한 줄, # 은 있어도 없어도 된다)") String section) {
        log.info("[tool] readSection({}, {})", doc, section);
        Path file = resolve(doc);
        if (file == null) return notFound(doc);

        List<String> lines = readLines(file);
        List<Heading> headings = headings(lines);
        String want = stripHashes(section).toLowerCase(Locale.ROOT);

        // 정확히 같은 제목 우선, 없으면 부분 일치
        Heading target = headings.stream()
                .filter(h -> stripHashes(h.text()).toLowerCase(Locale.ROOT).equals(want))
                .findFirst()
                .or(() -> headings.stream()
                        .filter(h -> stripHashes(h.text()).toLowerCase(Locale.ROOT).contains(want))
                        .findFirst())
                .orElse(null);
        if (target == null) {
            return "'" + docName(file) + "' 에 '" + section + "' 절이 없다. listSections 로 정확한 제목을 확인해라.";
        }

        // 다음 "같거나 더 높은 수준"의 제목 직전까지가 이 절의 범위
        int end = headings.stream()
                .filter(h -> h.line() > target.line() && h.level() <= target.level())
                .mapToInt(Heading::line)
                .findFirst()
                .orElse(lines.size());

        String body = String.join("\n", lines.subList(target.line(), end));
        readLog.add(docName(file) + " > " + stripHashes(target.text()));      // 실습 3

        if (body.length() > MAX_CHARS) {
            return body.substring(0, MAX_CHARS)
                    + "\n…(잘림: 전체 " + body.length() + "자 중 " + MAX_CHARS + "자. 더 필요하면 하위 절을 따로 읽어라)";
        }
        return body;
    }

    // ========== 아래는 도구가 아닌 내부 메서드 (모델은 모른다) ==========

    private static String stripHashes(String s) {
        return s.strip().replaceFirst("^#+\\s*", "").strip();
    }

    record Heading(int line, int level, String text) {}

    /** 코드 블록(```) 안의 # 은 제목이 아니므로 건너뛴다 */
    static List<Heading> headings(List<String> lines) {
        List<Heading> result = new ArrayList<>();
        boolean inCode = false;
        for (int i = 0; i < lines.size(); i++) {
            String line = lines.get(i);
            if (line.startsWith("```")) inCode = !inCode;
            if (inCode || !line.startsWith("#")) continue;
            int level = 0;
            while (level < line.length() && line.charAt(level) == '#') level++;
            if (level < line.length() && line.charAt(level) == ' ') {
                result.add(new Heading(i, level, line));
            }
        }
        return result;
    }

    /** 문서 이름 → 실제 파일. 위키 폴더 밖은 절대 열지 않는다 */
    Path resolve(String doc) {
        String name = doc.strip().replace("[[", "").replace("]]", "");
        if (!name.endsWith(".md")) name = name + ".md";
        Path direct = root.resolve(name).normalize();
        if (!direct.startsWith(root)) {
            log.warn("[tool] 위키 밖 경로 차단: {}", doc);
            return null;
        }
        if (Files.isRegularFile(direct)) return direct;
        String fileName = Path.of(name).getFileName().toString();
        return allDocs().stream()
                .filter(p -> p.getFileName().toString().equalsIgnoreCase(fileName))
                .findFirst().orElse(null);
    }

    List<Path> allDocs() {
        try (Stream<Path> s = Files.walk(root)) {
            return s.filter(p -> p.toString().endsWith(".md")).sorted().toList();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    List<String> readLines(Path file) {
        try {
            return Files.readAllLines(file, StandardCharsets.UTF_8);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    String docName(Path file) {
        String n = file.getFileName().toString();
        return n.substring(0, n.length() - 3);
    }

    private String notFound(String doc) {
        return "'" + doc + "' 문서가 없다. searchWiki 로 정확한 문서 이름을 먼저 찾아라.";
    }

    private static String cut(String s, int max) {
        return s.length() <= max ? s : s.substring(0, max) + "…";
    }
}
```

> [!note] 처음 만들 때는 `readLog`를 빼도 됩니다
> `readLog` 관련 세 곳(필드, `readLog()` 메서드, `readLog.add(...)`)은 실습 3에서 씁니다. 왜 필요한지 보고 넣는 편이 이해가 쉽습니다.

### 1-4. 코드 읽기

코드가 길지만 **모델에게 보이는 것은 `@Tool`이 붙은 메서드 세 개뿐**입니다. 나머지는 그 셋을 돕는 평범한 메서드입니다.

```mermaid
flowchart TB
    subgraph SEEN["모델에게 보이는 것 (@Tool)"]
        S["searchWiki"]
        L["listSections"]
        R["readSection"]
    end
    subgraph HIDDEN["모델은 모르는 것"]
        RES["resolve<br>이름 → 파일, 폴더 밖 차단"]
        HD["headings<br>제목 줄 찾기"]
        AD["allDocs / readLines"]
    end
    S --> AD
    L --> RES & HD
    R --> RES & HD
```

| 코드 | 하는 일 | 왜 |
| --- | --- | --- |
| `@Tool(description = ...)` | 모델이 읽는 도구 설명서 | 모델은 **이 설명만 보고** 언제 쓸지 정합니다. 그래서 "처음에는 항상 이 도구로", "먼저 목차를 본다"처럼 **순서**까지 적습니다 |
| `split("\\s+")` | 검색어를 단어별로 나눔 | 모델이 "Advisor order"처럼 두 단어를 넘겨도 찾게 합니다 (12. 내가 부딪힌 것) |
| 실패 시 문자열 반환 | "다른 단어로 다시 찾아라" | 모델이 읽고 스스로 고칩니다 |
| `MAX_CHARS = 3000` | 긴 절은 자르고 안내를 붙임 | 문맥 예산을 **코드로** 지킵니다 |
| `headings()`의 `inCode` | 코드 블록 안의 `#`은 건너뜀 | 코드 속 `# 주석`을 제목으로 착각하지 않게 |
| `readSection`의 제목 비교 | 정확히 같은 것 먼저, 없으면 부분 일치 | 모델이 제목을 조금만 다르게 써도 찾게 |
| `resolve()`의 `startsWith(root)` | `normalize()`로 `../`를 풀고 위키 밖이면 거절 | 경로 탈출 차단 |

> [!warning] 읽기 전용이어도 경계는 코드로
> 모델이 도구에 넘기는 값은 **사용자 입력과 같다**고 봐야 합니다. 질문에 "`../../` 파일을 읽어 줘"라고 쓰면 모델은 그대로 넘길 수 있습니다. 프롬프트에 "위키 밖은 읽지 마"라고 쓰는 것으로는 부족합니다. **도구 코드에서 막습니다.**

> [!success] 확인: 경로 탈출
> `/wiki/quiz?doc=../../../Windows/win`을 호출하자 파일을 열지 않고 로그에 이렇게 남았습니다.
> ```
> WARN  WikiTools : [tool] 위키 밖 경로 차단: ../../../Windows/win
> ```

---

## 실습 2: 묻기 에이전트 (`/wiki/ask`)

### 2-1. 완성하면

```
GET /wiki/ask?q=Advisor order 값이 작으면 요청 때 먼저 실행돼?
```

```
Advisor의 order 값이 작을수록 먼저 요청을 받고, 응답은 가장 나중에 받습니다. …
출처: [[Spring AI 09 Advisor]] > 5. 실습 4 — 순서(order)와 context
```

(이번 실습은 답 문자열만 돌려줍니다. `read`, `citation`은 실습 3에서 붙입니다.)

### 2-2. 질문 하나에 실제로 오가는 것

코드는 모델에게 **도구 세 개와 규칙**만 줍니다. 어떤 도구를 몇 번 부를지는 **모델이 정합니다.** 11장의 에이전트 루프입니다.

```mermaid
sequenceDiagram
    participant U as 나
    participant C as WikiController
    participant M as 모델
    participant T as WikiTools
    U->>C: GET /wiki/ask?q=...
    C->>M: 시스템 프롬프트 + 질문 + 도구 목록 3개
    M-->>C: searchWiki("order") 불러 줘
    C->>T: searchWiki("order")
    T-->>C: 검색 결과
    C->>M: 검색 결과
    M-->>C: listSections("Spring AI 09 Advisor") 불러 줘
    C->>T: listSections(...)
    T-->>C: 목차
    C->>M: 목차
    M-->>C: readSection(..., "5. 실습 4") 불러 줘
    C->>T: readSection(...)
    T-->>C: 절 본문
    C->>M: 절 본문
    M-->>C: 최종 답 + 출처
    C-->>U: 답
```

> [!note] 모델은 메서드를 직접 실행하지 못합니다
> 모델은 "이 이름의 도구를 이 인자로 불러 달라"는 **글(JSON)** 을 낼 뿐입니다. 이름으로 메서드를 찾아 실행하는 것은 Spring AI입니다. 그래서 모델이 **없는 도구 이름**을 내면 `No ToolCallback found for tool name: ...` 예외가 납니다. (12. 내가 부딪힌 것)

로그에서는 이렇게 보입니다. `LoopLogAdvisor`가 찍는 `[agent]` 줄과 도구가 찍는 `[tool]` 줄을 함께 보면 됩니다.

```
[agent] =========== 루프 시작 ==========
[agent] 행동 → searchWiki({"keyword":"order"})
[tool] searchWiki(order)
[agent] 행동 → listSections({"doc":"Spring AI 09 Advisor"})
[tool] listSections(Spring AI 09 Advisor)
[agent] 행동 → readSection({"doc":"Spring AI 09 Advisor","section":"5. 실습 4"})
[tool] readSection(Spring AI 09 Advisor, 5. 실습 4)
[agent] 최종 답 → Advisor의 order 값이 작을수록 …
[agent] ===== 루프 끝 =====
```

### 2-3. 코드

```java
package com.brunosong.springai.wiki;

import com.brunosong.springai.agent.LoopLogAdvisor;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.model.tool.ToolCallLimitBehavior;
import org.springframework.ai.model.tool.ToolCallingManager;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.nio.file.Path;

@RestController
@RequestMapping("/wiki")
public class WikiController {

    private static final String SYSTEM = """
            너는 사용자의 개발 위키를 읽고 답하는 학습 도우미다.
            - 답은 반드시 위키 내용으로만 한다. 네가 원래 아는 지식으로 채우지 않는다.
            - 순서: searchWiki 로 문서 찾기 → listSections 로 목차 보기 → readSection 으로 필요한 절만 읽기
            - 문서를 통째로 읽으려 하지 말고, 필요한 절만 골라 읽는다.
            - 검색어는 질문에 나온 단어를 그대로 먼저 쓴다. 한글 질문이면 한글로 찾는다 (번역하지 않는다).
            - 결과가 없거나 질문과 관계없어 보이면, 다른 표현(한글↔영어, 더 짧은 단어)으로 다시 찾는다.
            - 문서 이름은 searchWiki 결과에 나온 이름만 쓴다. 이름을 지어내지 않는다.
            - 위키에서 찾지 못하면 "위키에 없다"고 말한다. 지어내지 않는다.
            - 답 끝에 근거를 '출처: [[문서 이름]] > 절 제목' 형식으로 단다.
            """;

    private final ChatClient gemini;
    private final ChatClient ollama;
    private final Path root;

    public WikiController(@Qualifier("geminiChatClient") ChatClient gemini,
                          @Qualifier("ollamaChatClient") ChatClient ollama,
                          @Value("${wiki.root}") String wikiRoot) {
        this.gemini = gemini;
        this.ollama = ollama;
        this.root = Path.of(wikiRoot);
    }

    private ChatClient client(String model) {
        return model.equals("gemini") ? gemini : ollama;
    }

    @GetMapping("/ask")
    public String ask(@RequestParam String q,
                      @RequestParam(defaultValue = "ollama") String model) {
        ToolCallingManager manager = ToolCallingManager.builder()
                .maxTotalToolCalls(8)                                   // 위키를 8번까지만 뒤진다
                .onLimitExceeded(ToolCallLimitBehavior.RETURN_ERROR_RESPONSE)
                .build();
        return client(model).prompt()
                .system(SYSTEM)
                .user(q)
                .tools(new WikiTools(root))
                .advisors(new LoopLogAdvisor(manager))
                .call()
                .content();
    }
}
```

### 2-4. 코드 읽기

**컨트롤러 코드**

| 코드 | 하는 일 |
| --- | --- |
| `@Value("${wiki.root}")` | 준비에서 넣은 위키 경로를 받습니다 |
| `.tools(new WikiTools(root))` | `@Tool` 메서드 세 개를 이번 요청의 도구로 줍니다 |
| `maxTotalToolCalls(8)` | 11장의 안전장치. 못 찾고 계속 뒤지는 것을 막습니다 |
| `RETURN_ERROR_RESPONSE` | 한도를 넘으면 예외 대신 "그만 불러"를 모델에게 줍니다. 모델은 지금까지 읽은 것으로 답합니다 |
| `LoopLogAdvisor` | 위의 `[agent]` 로그를 찍습니다 |

**시스템 프롬프트: 각 줄이 막는 실수**

프롬프트의 줄은 하나하나 이유가 있습니다. 아래 표에서 (추가)라고 붙인 줄은 처음에 없었는데, 실행해 보니 모델이 실수해서 **나중에 넣은** 것입니다. (2-6)

| 줄 | 막는 실수 |
| --- | --- |
| 위키 내용으로만 답합니다 | 모델이 원래 알던 지식으로 답을 채움 |
| 순서: search → list → read | 목차를 건너뛰고 아무 절이나 읽음 |
| (추가) 질문의 단어를 그대로, 한글이면 한글로 | "게이트"를 "gate"로 번역해서 엉뚱한 문서를 찾음 |
| (추가) 결과가 없으면 다른 표현으로 다시 | 한 번 못 찾고 포기함 |
| (추가) 문서 이름은 검색 결과에 나온 것만 | 없는 문서 이름("개발위키")을 지어냄 |
| 위키에 없으면 "위키에 없다" | 없는 내용을 지어냄 |
| 출처를 `[[문서]] > 절` 형식으로 | 근거 없는 답. Obsidian 링크 형식이라 위키에 붙여 넣으면 바로 링크가 됩니다 |

### 2-5. 실행

```bash
curl -G "localhost:8080/wiki/ask" \
     --data-urlencode "q=Advisor order 값이 작으면 요청 때 먼저 실행돼, 나중에 실행돼?"

# Gemini로
curl -G "localhost:8080/wiki/ask" \
     --data-urlencode "q=Advisor order 값이 작으면 요청 때 먼저 실행돼, 나중에 실행돼?" \
     --data-urlencode "model=gemini"
```

> [!tip] 한글과 띄어쓰기
> `-G --data-urlencode`를 쓰면 curl이 인코딩해서 `?q=...`로 붙여 줍니다. 브라우저 주소창에는 `http://localhost:8080/wiki/ask?q=Advisor order 값이…`처럼 그대로 넣어도 됩니다.

### 2-6. 결과 읽기: 잘된 것, 안된 것

세 가지 질문을 Ollama(`gemma4:e4b`)로 보냈습니다. (추가) 줄을 넣기 **전의** 프롬프트, 검색어를 단어별로 나누기 **전의** `searchWiki`로 돌린 결과입니다.

| 질문 | 시간 | 결과 |
| --- | --- | --- |
| ① Advisor order 값이 작으면 먼저 실행돼? | 50초 | 성공: 정답 + 출처 |
| ② Spring AI로 이미지 생성은 어떻게 해? | 15초 | 성공: "위키에 없다" (실제로 없음) |
| ③ 체인 워크플로에서 게이트는 왜 코드로 만들어? | 47초 | 실패: "위키에 없다" (12장에 있음) |

**① 잘된 경우: 실패 메시지를 읽고 스스로 고쳤습니다**

```mermaid
flowchart LR
    a1["searchWiki<br>'Advisor order'"] -- "결과 없음<br>다른 단어로 찾아라" --> a2["searchWiki<br>'order'"]
    a2 --> a3["listSections<br>09 Advisor"] --> a4["readSection<br>5. 실습 4"] --> a5(["정답 + 출처"])
    style a5 stroke-width:3px
```

그때의 `searchWiki`는 "Advisor order"를 **한 덩어리**로 찾아서 결과가 없었습니다. 도구가 돌려준 "다른 단어로 다시 찾아라"를 읽고 모델이 **스스로 "order"로 다시 찾았습니다.** 실패 메시지가 에이전트를 이끈 것입니다.

**③ 실패한 경우: 번역하고, 지어냈습니다**

```mermaid
flowchart LR
    b1["searchWiki<br>'gate'<br>영어로 번역함"] --> b2["listSections<br>'개발위키'<br>없는 문서 이름"] --> b3["readSection<br>개발위키, Spring Cloud"] --> b4(["실패: 위키에 없다"])
    style b4 stroke-dasharray:5
```

> [!failure] 왜 실패했나
> 1. **한글 질문을 영어로 검색했습니다.** 위키에는 "게이트"로 적혀 있습니다. "gate"는 API Gateway 문서들에 걸렸습니다.
> 2. **문서 이름을 지어냈습니다.** 검색 결과에 없는 "개발위키"(폴더 이름)를 문서로 열려고 했습니다.

그래서 프롬프트에 (추가) 세 줄을 넣고 같은 질문을 다시 보냈습니다.

| 모델 | 도구 호출 | 시간 | 결과 |
| --- | --- | --- | --- |
| Ollama | 검색 "체인 워크플로 게이트" → 검색 "게이트" → 목차(12장) → **(읽지 않음)** | 45초 | 답은 맞는 편. 하지만 **출처가 가짜** |
| Gemini | 검색 "게이트" → 목차(12장) → 읽기 ×2 | **10초** | 정확하고 자세함, 출처 정확 |

> [!success] Gemini의 답 (요약)
> 1. **확실한 제어**: 프롬프트로 지시하면 모델이 안 따를 수 있습니다. 코드(`filter`, `if`)는 **반드시** 멈춥니다.
> 2. **비용과 속도**: 일찍 멈추면 뒤의 LLM 호출을 아예 하지 않습니다.
>
> 출처: [[Spring AI 12 워크플로 패턴]] > 2-3. 코드 읽기

> [!warning] Ollama는 절을 읽지 않고 출처를 달았습니다
> 목차만 보고 "2-3. 코드 읽기"라는 제목을 출처로 적었습니다. 형식은 완벽하지만 **읽지 않은 절**입니다. 답을 보는 것만으로는 이걸 알 수 없습니다. → 실습 3

### 해 보기

> [!example] 실험 1: 시험 질문 세트
> 아래 질문은 정답 위치를 확인해 둔 것입니다. 각각 ollama와 gemini로 보내고 **도구 호출 순서 / 시간 / 답이 맞나 / 출처가 맞나**를 표로 남겨 봅니다.
>
> | 확인할 것 | 질문 | 정답 위치 |
> | --- | --- | --- |
> | 용어가 그대로 있음 | `MessageChatMemoryAdvisor`의 order 값은 얼마야? | 09 > 지금까지 써 온 Advisor 표 (`-2147483448`) |
> | 표현이 다름 | 도구가 계속 실패할 때 에이전트가 끝없이 도는 걸 어떻게 막아? | 11 > 3. 호출 횟수 제한 |
> | 틀린 전제 | `returnDirect=true`로 하면 모델이 도구 결과를 요약해 주지? | 06 > 9-1 (요약 **안 함**) |
> | 긴 절 (잘림) | 2.0.2에서 에이전트 루프는 어디서 돌아? | 11 > 1-5 (3,233자 → 잘림) |
> | 조금만 있음 | 채팅 메모리를 Redis에 저장하려면? | 05 > 8 (의존성 이름 한 줄뿐) |
> | 전혀 없음 | Spring AI로 음성을 텍스트로 바꾸려면? | 없음 |
> | 숫자 | bge-m3로 잰 "강아지가 공원에서 뛰어논다"와 영어 문장의 유사도는? | 07 > 2 (`0.789`) |
> | 내 경험 | Gemini 호출이 응답 없이 계속 돌던 원인은? | 05 > 12 (2.5-flash 404) |

> [!example] 실험 2: 한도에 걸리게 하기
> `maxTotalToolCalls(8)`을 `2`로 줄이고 같은 질문을 해 봅니다. 목차까지만 보고 끝나면 어떤 답을 하나요?

> [!example] 실험 3: 검색을 벡터 검색으로 (도전)
> `searchWiki` 안을 08장의 `VectorStore.similaritySearch()`로 바꾸면 "관문"으로 물어도 "게이트"를 찾을 수 있습니다. 지금은 `searchWiki("관문")`이 인증 문서들만 찾습니다.

---

## 실습 3: 출처를 코드로 확인하기

### 3-1. 완성하면

`/wiki/ask`가 답과 함께 **읽은 절**과 **검사 결과**를 돌려줍니다.

```json
{
  "answer": "… 출처: [[Spring AI 12 워크플로 패턴]] > 2-0. 개념",
  "read": ["Spring AI 12 워크플로 패턴 > 2-0. 개념"],
  "citation": "✅ 실제로 읽은 절"
}
```

실습 2의 Ollama처럼 읽지 않은 절을 대면 이렇게 나옵니다.

```json
"citation": "⚠️ 읽지 않은 절을 출처로 댐: Spring AI 12 워크플로 패턴 > 2-3. 코드 읽기"
```

### 3-2. 생각: 도구는 우리 코드다

모델이 무엇을 읽었는지는 모델에게 물을 필요가 없습니다. `readSection`은 **우리가 만든 메서드**이므로, 불릴 때마다 적어 두면 됩니다. 답이 나온 뒤 출처와 맞춰 봅니다.

```mermaid
flowchart LR
    R["readSection 이 불릴 때마다<br>readLog 에 '문서 > 절' 기록"] --> CMP{"출처가<br>readLog 에 있나?"}
    M["모델의 답<br>출처: [[A]] > B"] -- "정규식으로 A, B 꺼냄" --> CMP
    CMP -- "있다" --> OK["실제로 읽은 절"]
    CMP -- "없다" --> NG["경고: 읽지 않은 절"]
```

> [!important] 코드로 확인할 수 있는 것은 코드로 확인합니다
> 12장 게이트와 같은 원리입니다. "출처를 정확히 달아라"는 프롬프트는 지켜질 수도 안 지켜질 수도 있습니다. 기록과 비교는 **항상** 맞습니다.

### 3-3. 코드

`WikiTools`에 `readLog` 세 곳이 들어가 있는지 확인합니다(1-3). 그리고 `ask()`를 바꿉니다.

```java
    @GetMapping("/ask")
    public Map<String, Object> ask(@RequestParam String q,
                                   @RequestParam(defaultValue = "ollama") String model) {
        ToolCallingManager manager = ToolCallingManager.builder()
                .maxTotalToolCalls(8)
                .onLimitExceeded(ToolCallLimitBehavior.RETURN_ERROR_RESPONSE)
                .build();
        WikiTools tools = new WikiTools(root);      // 요청마다 새로 → 읽은 기록이 섞이지 않는다
        String answer = client(model).prompt()
                .system(SYSTEM)
                .user(q)
                .tools(tools)
                .advisors(new LoopLogAdvisor(manager))
                .call()
                .content();

        Map<String, Object> result = new LinkedHashMap<>();
        result.put("answer", answer);
        result.put("read", tools.readLog());
        result.put("citation", checkCitation(answer, tools.readLog()));
        return result;
    }

    /** 답에 단 출처가 실제로 읽은 절인지 코드로 확인 */
    private static final Pattern CITATION = Pattern.compile("\\[\\[(.+?)]]\\s*>\\s*(.+)");

    private String checkCitation(String answer, List<String> read) {
        Matcher m = CITATION.matcher(answer);
        if (!m.find()) {
            return answer.contains("위키에 없") ? "출처 없음 (위키에 없다고 답함)" : "⚠️ 출처를 달지 않음";
        }
        String doc = m.group(1).strip();
        String section = m.group(2).replaceAll("[*`]", "").strip();    // 굵게(**)·코드(`) 표시 제거
        boolean ok = read.stream().anyMatch(r ->
                r.startsWith(doc + " > ") && r.replaceAll("[*`]", "").contains(section));
        return ok ? "✅ 실제로 읽은 절" : "⚠️ 읽지 않은 절을 출처로 댐: " + doc + " > " + section;
    }
```

import 추가: `java.util.LinkedHashMap`, `java.util.List`, `java.util.Map`, `java.util.regex.Matcher`, `java.util.regex.Pattern`

### 3-4. 코드 읽기

| 코드 | 하는 일 |
| --- | --- |
| 반환 타입 `String` → `Map` | 답, 읽은 절, 검사 결과를 함께 JSON으로 돌려줍니다 |
| `new WikiTools(root)`를 **요청마다** | `readLog`가 요청마다 따로 있어야 합니다. 하나를 공유하면 **다른 사람의 질문에서 읽은 절**이 섞여 검사가 틀립니다 |
| `CITATION` 정규식 | `[[A]] > B`에서 A(문서)와 B(절)를 꺼냅니다 |
| `replaceAll("[*`]", "")` | 모델이 출처를 `**굵게**` 쓰거나 제목에 `` `order` ``가 있으면 글자 비교가 어긋납니다. 꾸밈 표시를 지우고 비교합니다 (3-5) |
| `CopyOnWriteArrayList` (`WikiTools`) | 도구가 다른 스레드에서 불릴 수 있어 안전한 리스트를 씁니다 |

> [!warning] 상태를 가진 도구는 공유하지 않습니다
> 09장에서 "Advisor에 요청별 상태를 필드로 두면 안 된다"고 했습니다. 도구도 같습니다. `readLog`처럼 요청마다 달라지는 값을 가진 도구는 **요청마다 `new`** 로 만듭니다.

### 3-5. 결과 읽기

같은 질문("체인 워크플로에서 게이트는 왜 코드로 만들어?")을 Ollama 2번, Gemini 1번 보냈습니다.

| 회차 | `read` | `citation` | 맞나 |
| --- | --- | --- | --- |
| Ollama 1 (37초) | `12 > 2-0. 개념` | 통과: 실제로 읽은 절 | 맞음 |
| Gemini (15초) | `12 > 2-0. 개념`, `12 > 2-3. 코드 읽기` | 통과: 실제로 읽은 절 | 맞음 |
| Ollama 2 | `12 > 📖 용어 정리` | 경고 (읽지 않은 절: `… > 📖 용어 정리**`) | **검사기가 틀림** |

> [!failure] Ollama 2회차: 검사기가 틀렸습니다
> 모델은 "용어 정리"를 **실제로 읽었고** 출처도 맞게 달았습니다. 그런데 출처 줄 전체를 `**출처: … > 📖 용어 정리**`처럼 굵게 써서 끝에 `**`가 붙었습니다. 처음 만든 검사기는 이걸 다른 글자로 보고 경고했습니다. 그래서 `replaceAll("[*`]", "")`를 넣었습니다.

> [!important] 검증 코드도 틀릴 수 있습니다
> 모델 출력은 형식이 조금씩 흔들립니다. 경고가 나오면 처음에는 **진짜 문제인지, 검사기 문제인지** 직접 확인합니다.

### 해 보기

> [!example] 실험: 출처 여러 개
> "08장 RAG와 13장 에이전틱 검색의 차이는?"처럼 두 문서에 걸친 질문을 해 봅니다. 지금 검사기는 첫 번째 출처만 봅니다(`m.find()` 한 번). `while (m.find())`로 모두 검사하게 바꿔 봅니다.

---

## 실습 4: 문제 내기 (`/wiki/quiz`)

### 4-1. 완성하면

출제 방법이 두 가지입니다.

**방법 1: 문서에 이미 있는 확인 문제 꺼내기** (LLM 0번)

```
GET /wiki/quiz?doc=Spring AI 12 워크플로 패턴
```

```json
{"id": "df555a95", "doc": "Spring AI 12 워크플로 패턴", "source": "문서의 확인 문제",
 "question": "1. 워크플로와 에이전트의 가장 큰 차이는?"}
```

**방법 2: 절 하나를 읽고 LLM이 문제 만들기**

```
GET /wiki/quiz/generate?doc=Spring AI 09 Advisor&section=5. 실습 4
```

```json
{"id": "…", "doc": "Spring AI 09 Advisor", "source": "LLM 생성 (5. 실습 4)",
 "question": "OrderLogAdvisor를 사용하는 예시에서, Advisor의 order(순서)가 작으면 호출되는 시점과 응답을 받는 시점에서 각각 어떤 특징을 가지는지 설명하시오."}
```

### 4-2. 두 방법은 어떻게 다른가

```mermaid
flowchart TB
    subgraph A["방법 1: 꺼내기"]
        direction LR
        a1["문서 읽기"] --> a2["'> [!question]-' 줄 찾기<br>코드"] --> a3(["문제 + 내가 쓴 정답"])
    end
    subgraph B["방법 2: 만들기"]
        direction LR
        b1["readSection<br>절 하나"] --> b2["LLM 출제자"] --> b3(["문제 + 모델이 쓴 정답"])
    end
```

| | 방법 1: 꺼내기 | 방법 2: 만들기 |
| --- | --- | --- |
| LLM 호출 | **0번** | 1번 |
| 정답 품질 | 내가 쓴 정답이라 **확실** | 모델이 만든 것이라 확인 필요 |
| 문제 수 | 문서에 있는 만큼 | 절마다 무한히 |
| 조건 | 문서가 정해진 형식이어야 함 | 아무 절이나 됨 |

이 위키의 확인 문제는 이런 형식입니다. 접힌 콜아웃의 첫 줄이 문제, 이어지는 `>` 줄들이 정답입니다.

```markdown
> [!question]- 1. 워크플로와 에이전트의 가장 큰 차이는?
> 워크플로는 코드가 다음 단계를 정하고, 에이전트는 모델이 정한다. …
```

> [!important] LLM이 필요 없는 곳에는 쓰지 않습니다
> 형식이 정해져 있으면 **코드로 꺼내는 것이 빠르고, 공짜이고, 틀리지 않습니다.** 방법 2는 형식이 없는 문서에만 씁니다.

두 방법 모두 순서가 고정돼 있으므로 **워크플로**입니다. 모델이 다음 할 일을 정하지 않습니다.

### 4-3. 코드: `WikiQuiz` 출제 부분

```java
package com.brunosong.springai.wiki;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.StructuredOutputValidationAdvisor;

import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ThreadLocalRandom;

/**
 * 퀴즈 출제와 채점. 에이전트가 아니라 워크플로다 (순서를 코드가 정한다).
 */
@Slf4j
public class WikiQuiz {

    /** 문제 하나. answer 는 채점 기준(정답). 사용자에게는 보여주지 않는다 */
    public record Quiz(String id, String doc, String question, String answer, String source) {}

    /** LLM 이 만든 문제 */
    public record GeneratedQuiz(String question, String answer) {}

    private final WikiTools wiki;
    private final Map<String, Quiz> issued = new ConcurrentHashMap<>();   // 낸 문제 보관 (id → 문제)

    public WikiQuiz(WikiTools wiki) {
        this.wiki = wiki;
    }

    /** ① 문서에 이미 있는 확인 문제(> [!question]-)를 코드로 꺼낸다. LLM 호출 0번 */
    public List<Quiz> parseQuestions(String doc) {
        Path file = wiki.resolve(doc);
        if (file == null) throw new IllegalArgumentException("문서 없음: " + doc);
        List<String> lines = wiki.readLines(file);
        List<Quiz> result = new ArrayList<>();
        for (int i = 0; i < lines.size(); i++) {
            String line = lines.get(i);
            if (!line.startsWith("> [!question]-")) continue;
            String question = line.substring("> [!question]-".length()).strip();
            StringBuilder answer = new StringBuilder();
            int j = i + 1;
            while (j < lines.size() && lines.get(j).startsWith(">")) {
                answer.append(lines.get(j).substring(1).strip()).append('\n');
                j++;
            }
            result.add(new Quiz(null, wiki.docName(file), question, answer.toString().strip(), "문서의 확인 문제"));
        }
        return result;
    }

    /** 문서의 확인 문제 중 하나를 골라 낸다 */
    public Quiz pick(String doc) {
        List<Quiz> all = parseQuestions(doc);
        if (all.isEmpty()) throw new IllegalArgumentException(doc + " 에 확인 문제가 없다");
        Quiz q = all.get(ThreadLocalRandom.current().nextInt(all.size()));
        return save(q);
    }

    /** ② 문서의 한 절을 읽고 LLM 이 문제와 정답을 만든다 */
    public Quiz generate(ChatClient client, String doc, String section) {
        String text = wiki.readSection(doc, section);
        GeneratedQuiz g = client.prompt()
                .system("""
                        너는 개발 공부를 돕는 출제자다.
                        주어진 본문만 보고 서술형 확인 문제 1개와 모범 답안을 만든다.
                        - 본문에 답이 있는 문제만 낸다. 본문에 없는 내용은 묻지 않는다.
                        - 외우기보다 이해를 묻는다 ("왜", "무엇이 다른가").
                        - 모범 답안은 문제가 묻는 것에만 답한다. 2~3문장, 채점에 쓸 핵심 키워드를 포함한다.
                        """)
                .user("본문:\n" + text)
                .advisors(StructuredOutputValidationAdvisor.builder()   // 12장: JSON이 틀리면 다시 묻기
                        .outputType(GeneratedQuiz.class)
                        .maxRepeatAttempts(2)
                        .build())
                .call()
                .entity(GeneratedQuiz.class);
        log.info("[quiz] 생성: {}", g.question());
        return save(new Quiz(null, doc, g.question(), g.answer(), "LLM 생성 (" + section + ")"));
    }

    public Quiz get(String quizId) {
        return issued.get(quizId);
    }

    private Quiz save(Quiz q) {
        String id = UUID.randomUUID().toString().substring(0, 8);
        Quiz saved = new Quiz(id, q.doc(), q.question(), q.answer(), q.source());
        issued.put(id, saved);
        return saved;
    }

    // 채점(grade)은 실습 5에서 추가한다
}
```

컨트롤러에 추가합니다.

```java
    private final WikiQuiz quiz;

    // 생성자 안에 추가
        this.quiz = new WikiQuiz(new WikiTools(root));

    /** 문서의 확인 문제를 코드로 꺼내 출제 (LLM 0번) */
    @GetMapping("/quiz")
    public Map<String, Object> quiz(@RequestParam String doc) {
        return show(quiz.pick(doc));
    }

    /** 절을 읽고 LLM 이 문제 생성 */
    @GetMapping("/quiz/generate")
    public Map<String, Object> generate(@RequestParam String doc,
                                        @RequestParam String section,
                                        @RequestParam(defaultValue = "ollama") String model) {
        return show(quiz.generate(client(model), doc, section));
    }

    /** 문제를 보여줄 때 정답은 숨긴다 */
    private Map<String, Object> show(WikiQuiz.Quiz q) {
        Map<String, Object> result = new LinkedHashMap<>();
        result.put("id", q.id());
        result.put("doc", q.doc());
        result.put("source", q.source());
        result.put("question", q.question());
        return result;
    }
```

### 4-4. 코드 읽기

| 코드 | 하는 일 |
| --- | --- |
| `Quiz.answer` | 채점 기준. `show()`는 이 값을 **빼고** 돌려줍니다 |
| `issued` 맵 | 낸 문제를 id로 보관합니다. 채점할 때 id로 정답을 찾습니다. 메모리에만 있어서 **앱을 다시 켜면 사라집니다** |
| `parseQuestions` | `> [!question]-` 줄이 문제, 이어지는 `>` 줄들이 정답 |
| `wiki.readSection(...)`을 코드가 직접 호출 | `@Tool` 메서드도 **평범한 Java 메서드**입니다. 에이전트 없이 코드에서 바로 불러도 됩니다 |
| `StructuredOutputValidationAdvisor` | 12장에서 본 것. Ollama가 JSON을 깨뜨리면 다시 묻습니다 |
| 출제와 채점이 `WikiTools` 하나를 공유 | `readLog`를 쓰지 않으므로 괜찮습니다. `readLog`가 필요한 `/wiki/ask`만 요청마다 새로 만듭니다 |

### 4-5. 실행: 무엇을 넘기나

| 엔드포인트 | 파라미터 | 넣는 값 | 어디서 알아내나 |
| --- | --- | --- | --- |
| `/wiki/quiz` | `doc` (필수) | 문서 이름 | 위키 파일 이름에서 `.md`를 뺀 것 |
| `/wiki/quiz/generate` | `doc` (필수) | 문서 이름 | 위와 같습니다 |
| | `section` (필수) | 절 제목 | 문서 안의 `##`, `###` 제목 줄 |
| | `model` (선택) | `ollama`(기본) 또는 `gemini` | 출제할 모델 |

```mermaid
flowchart LR
    f["위키 파일<br>Spring AI 09 Advisor.md"] -- "'.md' 빼기" --> d["doc =<br>Spring AI 09 Advisor"]
    h["문서 안 제목 줄<br>## 5. 실습 4 — 순서(order)와 context"] -- "앞부분만 써도 됨" --> s["section =<br>5. 실습 4"]
    d --> g["/wiki/quiz/generate"]
    s --> g
```

**`doc`: 문서 이름**

- 파일 `Spring AI 12 워크플로 패턴.md` → `doc=Spring AI 12 워크플로 패턴`
- `.md`나 `[[ ]]`는 붙여도 됩니다. 폴더 경로는 안 써도 됩니다. 위키 전체에서 **같은 파일 이름**을 찾습니다.

**`section`: 절 제목**

- 제목 줄에서 `#`을 뺀 글자입니다. 전부 쓸 필요는 없습니다. **정확히 같은 제목을 먼저** 찾고, 없으면 **그 글자가 들어간 첫 제목**을 고릅니다. `section=5. 실습 4`면 충분합니다.
- 너무 짧게 쓰면 엉뚱한 절이 걸립니다. `section=5`는 "5"가 들어간 **첫 제목**입니다. 번호와 이름을 같이 씁니다.
- 하위 절까지 함께 읽습니다. 3,000자가 넘으면 잘리므로 큰 절이 길면 하위 절(`5-1. 순서 확인용 Advisor`)을 넘깁니다.

> [!tip] 절 제목을 보려면
> Obsidian 오른쪽 **개요(Outline)** 창에 제목이 그대로 나옵니다. 또는 `/wiki/ask?q=09 Advisor 문서의 목차를 보여 줘`로 에이전트에게 `listSections`를 시킬 수 있습니다.

**실제 요청**

```bash
# 방법 1: 확인 문제 꺼내기 (LLM 0번)
curl -G "localhost:8080/wiki/quiz" \
     --data-urlencode "doc=Spring AI 12 워크플로 패턴"

# 방법 1: 확인 문제 형식이 다른 문서 (실패 확인용)
curl -G "localhost:8080/wiki/quiz" \
     --data-urlencode "doc=Spring AI 09 Advisor"

# 방법 2: 절 하나로 문제 만들기
curl -G "localhost:8080/wiki/quiz/generate" \
     --data-urlencode "doc=Spring AI 09 Advisor" \
     --data-urlencode "section=5. 실습 4"

# 방법 2: Gemini로
curl -G "localhost:8080/wiki/quiz/generate" \
     --data-urlencode "doc=Spring AI 09 Advisor" \
     --data-urlencode "section=5. 실습 4" \
     --data-urlencode "model=gemini"
```

브라우저 주소창에는 그대로 넣어도 됩니다.

```
http://localhost:8080/wiki/quiz?doc=Spring AI 12 워크플로 패턴
http://localhost:8080/wiki/quiz/generate?doc=Spring AI 09 Advisor&section=5. 실습 4
```

**잘못 넘기면**

| 넘긴 값 | 결과 |
| --- | --- |
| `doc=09 Advisor` (이름 일부) | `IllegalArgumentException: 문서 없음`. 파일 이름이 **전부** 같아야 합니다 |
| `doc=Spring AI 09 Advisor`로 `/wiki/quiz` | `확인 문제가 없다` (형식이 달라서, 4-6) |
| `section=실습 9` (없는 절) | **에러가 안 납니다.** 아래 경고 참고 |

> [!warning] 없는 절을 넘겨도 에러가 안 납니다
> `readSection`은 원래 **에이전트용 도구**라서 실패해도 예외 대신 "'…' 절이 없다. listSections로 확인해라"라는 문장을 돌려줍니다. 에이전트에게는 좋은 설계지만, 코드가 직접 부르는 `generate()`에서는 **그 문장이 그대로 출제 본문**이 됩니다. 이상한 문제가 나오면 `section` 값부터 의심합니다. (실험 3)

### 4-6. 결과 읽기

> [!success] 방법 1: 12장에서 꺼내기 (LLM 0번, 즉시)
> 요청: `/wiki/quiz?doc=Spring AI 12 워크플로 패턴`
> ```json
> {"id":"df555a95","doc":"Spring AI 12 워크플로 패턴","source":"문서의 확인 문제",
>  "question":"1. 워크플로와 에이전트의 가장 큰 차이는?"}
> ```
> 부를 때마다 10번, 11번, 3번 문제처럼 다른 문제가 나왔습니다. 12장에는 `> [!question]-`가 12개 있습니다(확인 문제 11개 + 본문 중간의 질문 1개).

> [!failure] 방법 1: 09장에서는 실패
> 요청: `/wiki/quiz?doc=Spring AI 09 Advisor`
> ```
> IllegalArgumentException: Spring AI 09 Advisor 에 확인 문제가 없다
> ```
> 09장에도 확인 문제가 있지만 `1. 문제` 번호 목록 형식입니다. **코드 파싱은 형식이 맞을 때만 동작합니다.** 형식이 다른 문서에는 방법 2를 쓰거나, 예전 문서를 새 형식으로 고칩니다.

> [!success] 방법 2: 09장 "5. 실습 4"로 만들기 (Ollama, 4.3초)
> 요청: `/wiki/quiz/generate?doc=Spring AI 09 Advisor&section=5. 실습 4`
> 이 절은 하위 절까지 약 2,300자라 잘리지 않고 통째로 출제 본문이 됐습니다.
> ```json
> {"question":"OrderLogAdvisor를 사용하는 예시에서, Advisor의 order(순서)가 작으면 호출되는 시점과 응답을 받는 시점에서 각각 어떤 특징을 가지는지 설명하시오."}
> ```
> 그럴듯한 문제입니다. 그런데 채점해 보면 문제가 드러납니다. (실습 5)

> [!warning] 정답을 흘리는 문제
> 같은 절로 한 번 더 만들었더니 이런 문제가 나왔습니다.
> "…'after' 응답을 받을 때는 순서가 **역전되는 현상**이 관찰됩니다. 이러한 응답 처리 순서가 역전되는(**양파 구조**) 원리를 무엇으로 설명할 수 있습니까?"
> 묻고 싶은 내용(순서가 거꾸로 된다, 양파 구조)이 **문제 안에 이미 들어 있습니다.** LLM 출제자는 이런 실수를 합니다.

### 해 보기

> [!example] 실험 1: 정답을 흘리지 않게
> 출제 프롬프트에 "- 문제 문장에 정답의 핵심 단어를 쓰지 않는다"를 넣고 같은 절로 3번 만들어 봅니다. 나아지나요?

> [!example] 실험 2: 예전 문서를 새 형식으로
> 09장의 확인 문제 두세 개를 `> [!question]-` 형식으로 바꾸고 `/wiki/quiz?doc=Spring AI 09 Advisor`를 다시 불러 봅니다. 문서 형식을 맞추면 코드가 할 수 있는 일이 늘어납니다.

> [!example] 실험 3: 없는 절로 출제시키기
> `section=실습 9`를 넘겨 봅니다. 에러 없이 어떤 문제가 나오나요? `generate()`에서 `text`가 `"절이 없다"`를 담고 있으면 예외를 던지도록 고쳐 봅니다. **에이전트용 도구를 코드에서 쓸 때는 실패를 알리는 방법이 다릅니다.**

> [!example] 실험 4: 절 크기 바꿔 보기
> 큰 절(`section=5. 실습 4`)과 하위 절(`section=5-1. 순서 확인용 Advisor`)로 각각 3번씩 만들어 봅니다. 본문이 좁을수록 문제가 구체적이 되나요?

---

## 실습 5: 채점하기 (`/wiki/grade`)

### 5-1. 완성하면

실습 4에서 받은 `id`와 내 답을 넘깁니다.

```
GET /wiki/grade?id=df555a95&answer=요청은 가장 먼저 받고 응답은 가장 나중에 받는다
```

```json
{
  "question": "…",
  "verdict": "CORRECT",
  "points": [
    {"point": "Advisor의 호출 순서(before)는 order 값에 따라 낮은 순서대로 실행된다.", "status": "COVERED"},
    {"point": "최종 응답을 처리하는 순서(after)는 역순으로 진행된다.", "status": "COVERED"}
  ],
  "feedback": "…",
  "modelAnswer": "…"
}
```

이 실습은 **두 번 만듭니다.** 먼저 단순하게 만들고(v1), 실패하는 것을 본 뒤 고칩니다(v2).

```mermaid
flowchart LR
    V1["v1<br>LLM이 한 번에 판정"] -- "모든 답이 PARTIAL" --> WHY["원인 찾기"] --> V2["v2<br>LLM은 포인트별 판정<br>최종 판정은 코드"]
```

### 5-2. v1: 한 번에 판정시키기

가장 단순한 방법은 문제, 모범 답안, 내 답을 주고 "CORRECT / PARTIAL / WRONG 중 하나로 판정해"라고 시키는 것입니다.

```mermaid
flowchart LR
    Q["문제"] & K["모범 답안"] & A["내 답"] --> J["LLM 채점자"] --> V(["판정 + 피드백 + 빠뜨린 것"])
```

`WikiQuiz`에 추가합니다.

```java
    public enum Verdict { CORRECT, PARTIAL, WRONG }

    /** 채점 결과 (v1) */
    public record Grade(Verdict verdict, String feedback, List<String> missing) {}

    /** 사용자 답을 정답과 비교해 채점한다 */
    public Grade grade(ChatClient client, String quizId, String userAnswer) {
        Quiz q = issued.get(quizId);
        if (q == null) throw new IllegalArgumentException("없는 문제 id: " + quizId);
        return client.prompt()
                .system("""
                        너는 공정한 채점자다. 모범 답안을 기준으로 학습자의 답을 채점한다.
                        - CORRECT: 모범 답안의 핵심을 모두 말했다 (표현이 달라도 뜻이 같으면 맞다)
                        - PARTIAL: 핵심 일부만 말했다
                        - WRONG: 핵심을 틀렸거나 말하지 않았다
                        - feedback: 학습자에게 하는 말 2문장. 잘한 점 1개, 보완할 점 1개
                        - missing: 학습자가 빠뜨린 핵심 (없으면 빈 목록)
                        """)
                .user("""
                        [문제] %s
                        [모범 답안] %s
                        [학습자의 답] %s
                        """.formatted(q.question(), q.answer(), userAnswer))
                .advisors(StructuredOutputValidationAdvisor.builder()
                        .outputType(Grade.class)
                        .maxRepeatAttempts(2)
                        .build())
                .call()
                .entity(Grade.class);
    }
```

컨트롤러에 추가합니다.

```java
    @GetMapping("/grade")
    public Map<String, Object> grade(@RequestParam String id,
                                     @RequestParam String answer,
                                     @RequestParam(defaultValue = "ollama") String model) {
        WikiQuiz.Grade g = quiz.grade(client(model), id, answer);
        WikiQuiz.Quiz q = quiz.get(id);
        Map<String, Object> result = new LinkedHashMap<>();
        result.put("question", q.question());
        result.put("verdict", g.verdict());
        result.put("feedback", g.feedback());
        result.put("missing", g.missing());
        result.put("modelAnswer", q.answer());       // 채점이 끝났으니 정답 공개
        return result;
    }
```

**실행**: 출제로 받은 `id`를 넣습니다. 앱을 다시 켜면 `id`가 사라지므로, 출제와 채점은 앱을 켠 채로 이어서 합니다.

```bash
# 1) 문제 받기 → 응답의 id 를 복사
curl -G "localhost:8080/wiki/quiz/generate" \
     --data-urlencode "doc=Spring AI 09 Advisor" \
     --data-urlencode "section=5. 실습 4"

# 2) 채점
curl -G "localhost:8080/wiki/grade" \
     --data-urlencode "id=복사한id" \
     --data-urlencode "answer=요청은 가장 먼저 받고, 응답은 가장 나중에 받는다. 양파처럼 감싸는 구조라서"
```

### 5-3. v1 결과: 네 답이 모두 PARTIAL

실습 4에서 만든 문제("order가 작으면 호출 시점과 응답 시점에서 각각 어떤 특징?")에 답 네 개를 넣어 Ollama로 채점했습니다.

| 내 답 | 실제로는 | v1 채점 |
| --- | --- | --- |
| "요청은 가장 먼저 받고, 응답은 가장 나중에 받는다. 양파처럼 감싸는 구조라서" | **맞음** | PARTIAL |
| "order가 작으면 먼저 실행된다." | 반쪽 | PARTIAL |
| "order가 작으면 요청도 응답도 나중에 받는다." | **틀림** | PARTIAL |
| "제일 바깥 껍질이라 들어갈 때 첫 번째, 나올 때 맨 마지막" | 맞음 (비유) | PARTIAL |

**맞은 답과 틀린 답을 구별하지 못합니다.** 원인이 두 가지였습니다.

> [!failure] 원인 1: 모범 답안이 문제보다 넓었습니다
> LLM이 만든 모범 답안에 "…Advisor가 **context에 값을 넣으면** …"이라는 문장이 있었습니다. 문제는 순서만 물었는데 정답에 context가 끼어 있습니다. 그래서 완벽한 답도 "context를 빠뜨렸다"며 PARTIAL을 받았습니다.
> **출제 단계의 실수가 채점 단계로 넘어왔습니다.** (12장 체인: 앞 단계의 실수는 뒤로 전달됩니다)

> [!failure] 원인 2: 판단 하나에 너무 많은 일을 시켰습니다
> "핵심을 뽑고, 하나씩 비교하고, 종합해서 하나로 판정해"를 한 번에 시켰습니다. 작은 모델은 이럴 때 **가운데(PARTIAL)로 몰립니다.** 반대로 말한 답조차 "일부는 말했다"로 처리했습니다.

### 5-4. v2: 포인트별로 판정하고, 최종 판정은 코드가

12장 평가-개선에서 배운 것을 씁니다. 큰 판단 하나를 **작은 판단 여러 개**로 쪼개고, **규칙은 코드로** 둡니다.

```mermaid
flowchart LR
    IN["문제 + 모범 답안 + 내 답"] --> L["LLM<br>① 핵심 포인트 1~4개 뽑기<br>② 포인트마다 판정"]
    L --> P1["포인트 1: COVERED"]
    L --> P2["포인트 2: MISSING"]
    L --> P3["포인트 3: CONTRADICTED"]
    P1 & P2 & P3 --> C{"코드 규칙"}
    C --> V(["CORRECT / PARTIAL / WRONG"])
    style C stroke-width:3px
```

LLM은 포인트마다 세 가지 중 하나만 고릅니다.

| 포인트 판정 | 뜻 |
| --- | --- |
| `COVERED` | 같은 뜻을 말했습니다 (표현이 달라도 됩니다) |
| `MISSING` | 말하지 않았습니다 |
| `CONTRADICTED` | **반대되거나 틀린 내용**을 말했습니다 (v1에는 없던 구별) |

최종 판정은 코드가 이 규칙으로 정합니다.

```mermaid
flowchart TB
    S(["포인트 판정들"]) --> Q1{"CONTRADICTED가<br>하나라도 있나?"}
    Q1 -- "예" --> W1(["WRONG"])
    Q1 -- "아니오" --> Q2{"모두 COVERED?"}
    Q2 -- "예" --> C(["CORRECT"])
    Q2 -- "아니오" --> Q3{"COVERED가<br>하나도 없나?"}
    Q3 -- "예" --> W2(["WRONG"])
    Q3 -- "아니오" --> P(["PARTIAL"])
```

`WikiQuiz`의 채점 부분을 바꿉니다. (v1의 `Grade`, `grade()`를 지우고 아래로 바꿉니다)

```java
    public enum Verdict { CORRECT, PARTIAL, WRONG }

    /** 핵심 포인트 하나에 대한 판정 */
    public enum Status { COVERED, MISSING, CONTRADICTED }

    public record PointCheck(String point, Status status) {}

    /** LLM 이 채우는 것: 포인트별 판정 + 피드백 (최종 판정 칸이 없다) */
    public record Review(List<PointCheck> points, String feedback) {}

    /** 채점 결과: verdict 는 코드가 정한다 */
    public record Grade(Verdict verdict, List<PointCheck> points, String feedback) {}

    /** ③ 채점: LLM 은 포인트별로만 판정하고, 최종 판정은 코드가 한다 */
    public Grade grade(ChatClient client, String quizId, String userAnswer) {
        Quiz q = issued.get(quizId);
        if (q == null) throw new IllegalArgumentException("없는 문제 id: " + quizId);
        Review r = client.prompt()
                .system("""
                        너는 공정한 채점자다.
                        1. 모범 답안에서 '문제가 묻는 것'에 해당하는 핵심 포인트를 1~4개 뽑는다.
                           문제가 묻지 않은 내용은 포인트로 뽑지 않는다.
                        2. 포인트마다 학습자의 답을 판정한다.
                           - COVERED: 같은 뜻을 말했다 (표현이 달라도 된다)
                           - MISSING: 말하지 않았다
                           - CONTRADICTED: 반대되거나 틀린 내용을 말했다
                        3. feedback: 학습자에게 하는 말 2문장. 잘한 점 1개, 보완할 점 1개
                        """)
                .user("""
                        [문제] %s
                        [모범 답안] %s
                        [학습자의 답] %s
                        """.formatted(q.question(), q.answer(), userAnswer))
                .advisors(StructuredOutputValidationAdvisor.builder()
                        .outputType(Review.class)
                        .maxRepeatAttempts(2)
                        .build())
                .call()
                .entity(Review.class);
        return new Grade(verdict(r.points()), r.points(), r.feedback());
    }

    /** 규칙은 코드로: 하나라도 틀리면 WRONG, 모두 맞으면 CORRECT, 하나도 못 맞히면 WRONG, 나머지는 PARTIAL */
    static Verdict verdict(List<PointCheck> points) {
        if (points.stream().anyMatch(p -> p.status() == Status.CONTRADICTED)) return Verdict.WRONG;
        if (points.stream().allMatch(p -> p.status() == Status.COVERED)) return Verdict.CORRECT;
        if (points.stream().noneMatch(p -> p.status() == Status.COVERED)) return Verdict.WRONG;
        return Verdict.PARTIAL;
    }
```

컨트롤러의 `missing` 줄을 `points`로 바꿉니다.

```java
        result.put("verdict", g.verdict());
        result.put("points", g.points());      // missing 대신
        result.put("feedback", g.feedback());
```

| v1 → v2 | 바뀐 것 | 막는 원인 |
| --- | --- | --- |
| `Grade` → `Review` | LLM이 채우는 모양에 **최종 판정 칸이 없습니다** | 원인 2 |
| "문제가 묻지 않은 내용은 포인트로 뽑지 않는다" | 모범 답안이 넓어도 채점자가 걸러냅니다 | 원인 1 |
| `CONTRADICTED` 추가 | "빠뜨림"과 "틀림"을 구별합니다 | 원인 2 |
| `verdict()` | `static`이고 LLM을 부르지 않습니다. **단위 테스트를 쓸 수 있습니다** | - |

원인 1은 출제 쪽에서도 막습니다. 4-3 출제 프롬프트의 "모범 답안은 문제가 묻는 것에만 답한다" 줄이 그것입니다.

### 5-5. v2 결과

같은 절로 문제를 다시 만들어(앱을 다시 켜서 이전 문제가 사라졌습니다) 같은 답 네 개를 넣었습니다. 새 모범 답안에서는 context 문장이 빠졌습니다.

| 내 답 | 실제로는 | v1 Ollama | **v2 Ollama** | **v2 Gemini** |
| --- | --- | --- | --- | --- |
| 요청 먼저, 응답 나중, 양파 | 맞음 | PARTIAL | O **CORRECT** | - |
| 먼저 실행된다 | 반쪽 | PARTIAL | O **PARTIAL** | - |
| 요청도 응답도 나중 | **틀림** | PARTIAL | X PARTIAL | O **WRONG** |
| 바깥 껍질 비유 | 맞음 | PARTIAL | X PARTIAL | O **CORRECT** |

(`-`는 Gemini 할당량을 아끼려고 돌리지 않은 칸)

> [!success] v2 Ollama: 맞은 답 (7초)
> ```json
> "verdict": "CORRECT",
> "points": [
>   {"point": "Advisor의 호출 순서(before)는 order 값에 따라 낮은 순서대로 실행된다.", "status": "COVERED"},
>   {"point": "최종 응답을 처리하는 순서(after)는 역순으로 진행되어 ...", "status": "COVERED"},
>   {"point": "호출 흐름과 결과 처리가 반대로 이루어지는 원리를 설명한다.", "status": "COVERED"}]
> ```

> [!failure] v2 Ollama: 틀린 답과 비유를 못 잡음
> - "요청도 응답도 나중에"에 대해 "after는 역순"을 **COVERED**로 판정했습니다. 반대로 말한 것을 같은 뜻으로 봤습니다.
> - 비유 답에서는 "바깥 껍질 = order가 작다"를 연결하지 못하고 **MISSING**으로 봤습니다.

> [!success] v2 Gemini (각 14초)
> - 틀린 답: 두 포인트 모두 **CONTRADICTED** → 코드가 **WRONG**
> - 비유 답: **COVERED** → 코드가 **CORRECT**. 피드백: "양파 껍질 비유를 활용하여 … 순서 역전 원리를 직관적으로 잘 설명하셨습니다."

```mermaid
flowchart LR
    V1["v1 한 번에 판정"] -- "쪼개기 + 코드 규칙" --> V2["v2 포인트별 판정"]
    V2 -- "작은 모델" --> R1["맞음·반쪽은 구별<br>틀림·비유는 못 함"]
    V2 -- "큰 모델" --> R2["네 가지 모두 구별"]
```

> [!important] 이 실습의 교훈
> 1. **구조가 먼저입니다.** v2로 바꾸자 같은 Ollama도 맞은 답과 반쪽 답을 구별했습니다.
> 2. **그래도 판단의 질은 모델이 정합니다.** "반대로 말했다"를 알아채거나 비유를 이해하는 것은 작은 모델이 못 했습니다. 판단이 중요한 단계에만 큰 모델을 쓰는 것이 12장 라우팅의 생각입니다.
> 3. **LLM 채점은 참고용입니다.** 내 공부용으로는 충분하지만, 결과가 중요하면 사람이 확인합니다.

### 해 보기

> [!example] 실험 1: 채점만 Gemini로
> 출제는 Ollama, 채점은 `&model=gemini`로 나눠 봅니다. 할당량을 아끼면서 품질을 챙길 수 있습니다.

> [!example] 실험 2: 같은 문제로 공정하게 비교
> `/wiki/quiz`로 꺼낸 문제는 정답이 내가 쓴 것이라 고정돼 있습니다. v1 메서드를 `gradeV1`로 남겨 두고, 같은 id로 v1과 v2를 차례로 돌려 봅니다.

> [!example] 실험 3: `verdict()` 단위 테스트
> `verdict()`는 LLM 없이 동작하므로 보통의 테스트를 쓸 수 있습니다.
> ```java
> @Test
> void 하나라도_틀리면_WRONG() {
>     var points = List.of(
>             new WikiQuiz.PointCheck("a", WikiQuiz.Status.COVERED),
>             new WikiQuiz.PointCheck("b", WikiQuiz.Status.CONTRADICTED));
>     assertThat(WikiQuiz.verdict(points)).isEqualTo(WikiQuiz.Verdict.WRONG);
> }
> ```
> LLM이 들어간 기능도 **LLM이 아닌 부분은 보통의 코드처럼 테스트합니다.**

> [!example] 실험 4: 답을 모르면?
> 답에 "모르겠다"라고 써 봅니다. 모든 포인트가 MISSING이면 규칙상 WRONG입니다. 피드백은 어떻게 나오나요?

---

## 전체 그림: 에이전트와 워크플로를 섞었다

```mermaid
flowchart TB
    subgraph APP["위키 학습 도우미"]
        direction TB
        subgraph AG["에이전트: 모델이 순서를 정함"]
            ASK["/wiki/ask<br>찾기·목차·읽기를 스스로"]
        end
        subgraph WF["워크플로: 코드가 순서를 정함"]
            QZ["/wiki/quiz<br>꺼내기 또는 만들기"]
            GR["/wiki/grade<br>포인트 판정 → 코드 판정"]
        end
        CK["출처 검사<br>코드"]
        ASK --> CK
    end
    T[("WikiTools<br>에이전트는 도구로,<br>워크플로는 메서드로 씀")]
    ASK --> T
    QZ --> T
```

| 기능 | 종류 | 왜 |
| --- | --- | --- |
| 묻기 | 에이전트 | 어느 문서의 어느 절을 몇 번 읽을지 **질문마다 다릅니다** |
| 출제 | 워크플로 | 항상 "절 읽기 → 문제 만들기" |
| 채점 | 워크플로 | 항상 "포인트 판정 → 규칙 적용" |
| 출처 검사, 최종 판정, 경로 차단 | **코드** | 규칙이 분명합니다 |

> [!tip] RAG와 비교하면
> 이 장의 묻기도 넓게 보면 **RAG**(찾아서 → 붙이고 → 답한다)입니다. 다만 찾는 일을 **모델이 도구로 직접** 합니다.
>
> | | 08장 RAG | 13장 에이전틱 검색 |
> | --- | --- | --- |
> | 누가 찾나 | 코드가 모델 호출 **전에** 한 번 | 모델이 도구로 **여러 번** |
> | 어떻게 찾나 | 임베딩 유사도 (뜻) | 글자 포함 (키워드) |
> | 미리 할 일 | 자르기, 임베딩, 저장 | **없음** |
> | 비슷한 말 | 잘 찾음 ("게이트" ≈ "관문") | **못 찾음** |
> | 문서 구조 | 조각으로 잘려 잃음 | 목차를 보고 **필요한 절만** |
> | 속도, 비용 | 모델 호출 1번 | 여러 번 |

---

## 정리

- **도구는 책 읽는 순서대로** 나눕니다: 찾기 → 목차 → 절 하나. 한 번에 돌려주는 양에 상한을 둡니다.
- 도구의 결과는 모델이 읽는 글입니다. 실패하면 **예외 대신 다음에 할 일**을 돌려줍니다.
- 모델은 도구를 직접 실행하지 못합니다. 도구 **이름**을 낼 뿐이고, 실행은 Spring AI가 합니다.
- 에이전트가 단 **출처는 지어낼 수 있습니다.** 도구가 무엇을 읽었는지 기록해 두고 **코드로 맞춰 봅니다.** 검사 코드도 틀릴 수 있습니다.
- 형식이 정해진 일(확인 문제 꺼내기)은 **LLM 없이 코드로** 합니다.
- 채점은 **포인트별 판정은 LLM, 최종 판정은 코드**. 그래도 판단의 질은 모델 크기를 따릅니다.

---

## 자주 하는 실수

> [!failure] 프롬프트에 적은 도구 이름과 메서드 이름이 다릅니다
> 프롬프트에 "readSection으로 읽어라"라고 쓰고 메서드를 안 만들면, 모델이 그 이름으로 부르는 순간 `No ToolCallback found for tool name: readSection`이 납니다. 프롬프트는 문자열이라 컴파일러가 잡아 주지 않습니다.

> [!failure] 도구가 문서를 통째로 돌려줍니다
> 5만 자 문서가 그대로 모델에 들어갑니다. **목차와 절 단위 읽기**로 나누고 상한을 둡니다.

> [!failure] 검색어를 한 덩어리로 비교합니다
> 모델은 "Advisor order"처럼 여러 단어를 넘깁니다. 통째로 비교하면 그 문장이 그대로 적힌 문서만 걸립니다. 단어별로 나눠 찾습니다.

> [!failure] 경로 검사를 프롬프트에 맡깁니다
> `normalize()` 후 `startsWith(root)`로 **코드에서** 막습니다.

> [!failure] 상태를 가진 도구를 하나로 공유합니다
> `readLog`가 다른 요청과 섞입니다. 요청마다 `new`로 만듭니다.

> [!failure] 출처가 달렸으니 믿습니다
> 형식을 지켰다고 **진짜**인 것은 아닙니다. 실습 2의 Ollama는 읽지 않은 절을 출처로 댔습니다.

> [!failure] 채점자에게 최종 판정까지 맡깁니다
> 작은 모델은 가운데(PARTIAL)로 몰립니다. 판단을 쪼개고 규칙은 코드로 둡니다.

> [!failure] LLM이 만든 모범 답안을 그대로 씁니다
> 문제보다 넓은 답안, 정답을 흘리는 문제가 나옵니다. 가능하면 **내가 쓴 확인 문제**를 씁니다.

---

## 확인 문제

> [!question]- 1. 08장 RAG와 이 장의 에이전틱 검색은 무엇이 다른가요? 각각 잘하는 것은?
> RAG는 **코드가 한 번** 벡터 검색해 비슷한 조각을 붙여 줍니다. 에이전틱 검색은 **모델이 여러 번** 검색, 목차, 읽기 도구를 골라 부릅니다. RAG는 비슷한 말(뜻)로 잘 찾고 호출이 한 번이라 빠릅니다. 에이전틱 검색은 미리 할 일(임베딩)이 없고 문서 구조(목차)를 활용해 필요한 절만 읽습니다.

> [!question]- 2. 문서를 통째로 읽는 도구 하나 대신 도구를 세 개로 나눈 이유는?
> **문맥 예산** 때문입니다. 12장 문서 하나가 5만 자가 넘습니다. 통째로 넣으면 컨텍스트 창을 넘기거나 느려지고, 중요한 내용이 묻힙니다. 찾기 → 목차 → 절 하나로 나누면 필요한 부분만 읽습니다.

> [!question]- 3. 도구가 실패했을 때 예외를 던지지 않고 문자열을 돌려준 이유는?
> 도구의 결과는 모델이 읽습니다. "결과가 없다. 다른 단어로 다시 찾아라"처럼 **다음에 할 일**을 알려 주면 모델이 스스로 고칩니다. 실습 2에서 "Advisor order"로 못 찾자 "order"로 다시 찾았습니다.

> [!question]- 4. `readSection` 메서드가 없는데 모델이 `readSection`을 부를 수 있었던 이유는?
> 모델은 메서드를 실행하지 않고 "이 이름의 도구를 불러 달라"는 글을 낼 뿐입니다. 프롬프트에 그 이름이 있으니 모델이 그대로 냈습니다. Spring AI가 그 이름의 `ToolCallback`을 찾지 못해 예외가 났습니다.

> [!question]- 5. "게이트" 질문이 처음에 실패한 두 가지 이유와 고친 방법은?
> ① 한글 질문을 영어("gate")로 바꿔 검색해서 엉뚱한 문서(API Gateway)가 걸렸습니다. ② 검색 결과에 없는 문서 이름("개발위키")을 지어냈습니다. 시스템 프롬프트에 "질문의 단어를 그대로 먼저 쓴다", "문서 이름은 검색 결과에 나온 것만 쓴다"를 넣었습니다.

> [!question]- 6. 출처 검사는 어떻게 동작하나요? 왜 `WikiTools`를 요청마다 새로 만들어야 하나요?
> `readSection`이 불릴 때마다 "문서 > 절"을 `readLog`에 적고, 답의 `[[문서]] > 절`과 맞춰 봅니다. `readLog`는 요청마다 달라지는 상태라서, 하나를 공유하면 다른 요청에서 읽은 절이 섞여 검사가 틀립니다.

> [!question]- 7. 출처 검사기가 맞는 출처를 "읽지 않았다"고 잘못 경고한 이유는?
> 모델이 출처를 `**굵게**` 써서 절 이름 끝에 `**`가 붙었습니다. 글자 그대로 비교하니 달랐습니다. 꾸밈 표시를 지우고 비교하게 고쳤습니다. **검증 코드도 틀릴 수 있습니다.**

> [!question]- 8. 확인 문제를 LLM 없이 코드로 꺼내는 방법의 장점과 한계는?
> 장점: LLM 호출 0번이라 빠르고 공짜이며, 정답이 내가 쓴 것이라 확실합니다. 한계: 문서가 정해진 형식(`> [!question]-`)일 때만 동작합니다. 09장은 형식이 달라 실패했습니다.

> [!question]- 9. v1 채점자가 네 답 모두에 PARTIAL을 준 두 가지 원인은?
> ① LLM이 만든 모범 답안에 문제가 묻지 않은 내용(context)이 있어 맞는 답도 "빠뜨렸다"가 됐습니다. ② 핵심 뽑기, 비교, 종합을 한 번에 시켜서 작은 모델이 가운데로 몰렸습니다.

> [!question]- 10. v2 채점자에서 LLM과 코드는 각각 무엇을 하나요? 남은 한계는?
> LLM은 핵심 포인트를 뽑고 포인트마다 COVERED / MISSING / CONTRADICTED만 판정합니다. 코드는 규칙으로 최종 판정을 합니다. 한계: Ollama는 여전히 반대로 말한 답과 비유를 제대로 판정하지 못했습니다. 판단의 질은 모델이 정합니다.

---

## 실습 체크리스트

- [ ] `application-local.yaml`에 `wiki.root` 추가
- [ ] 실습 1 `WikiTools`: 도구 3개
  - [ ] `../../` 경로가 차단되는지 확인
- [ ] 실습 2 `/wiki/ask`
  - [ ] 로그에서 `searchWiki → listSections → readSection` 순서 확인
  - [ ] 잘되는 질문, 위키에 없는 질문, 한글 단어 질문 각각 해 보기
- [ ] 실습 3 출처 검사: `readLog`, `checkCitation`
  - [ ] 경고가 나오면 진짜 문제인지 검사기 문제인지 확인
- [ ] 실습 4 `/wiki/quiz`, `/wiki/quiz/generate`
  - [ ] 12장(새 형식)과 09장(예전 형식)에서 꺼내기 비교
- [ ] 실습 5 `/wiki/grade`
  - [ ] v1로 맞은 답과 틀린 답 채점해 보기
  - [ ] v2로 바꾸고 다시 채점
  - [ ] 채점만 Gemini로 해 보기

---

## 내가 부딪힌 것

> [!bug] 문서를 만들며 겪은 문제
> - **앱이 뜨지 않음.** 8081을 다른 프로그램이 쓰고 있어 `mcp-server`를 8091로 띄웠습니다. (준비)
> - **영어로 검색하고 문서 이름을 지어냄.** 프롬프트에 검색 요령(추가한 세 줄)을 넣었습니다. (2-6)
> - **읽지 않은 절을 출처로 댐.** 출처 검사를 넣었습니다. (실습 3)
> - **출처 검사기의 오탐.** `**` 때문. 꾸밈 표시를 지우고 비교. (3-5)
> - **09장 확인 문제를 못 꺼냄.** 문서 형식이 달랐습니다. (4-6)
> - **채점이 모두 PARTIAL.** 포인트별 판정 + 코드 판정으로 바꿨습니다. 틀린 답 구별은 Gemini만 했습니다. (5-3, 5-5)

> [!bug] 실습하며 겪은 문제 (2026-11-17)
> - **`No ToolCallback found for tool name: readSection`.** 프롬프트에는 `readSection`을 쓰라고 해 놓고 `WikiTools`에 메서드를 만들지 않았습니다. 모델은 프롬프트대로 그 이름을 냈고, Spring AI가 실행할 메서드를 찾지 못했습니다. → `readSection` 추가.
> - **"Advisor order"로 물었는데 13장만 찾고 09장을 못 찾음.** `searchWiki`가 검색어를 한 덩어리로 비교했습니다. 13장에는 그 질문 문장이 예시로 그대로 있고, 09장에는 "Advisor (order 0)"처럼 단어가 떨어져 있었습니다. 결과가 하나라도 나오니 모델이 다시 찾지도 않았습니다. → 단어별로 나눠 찾고, 검색어가 많이 나온 문서를 위로 올리게 고쳤습니다. 지금은 09장이 1위로 나옵니다(1-2).
> - **이 문서(13장) 자체가 검색을 방해합니다.** 예시 질문이 잔뜩 들어 있어서 질문과 글자가 똑같이 겹칩니다. 계속 방해되면 검색 대상에서 빼는 것도 방법입니다.

---

## 다음 단계

```mermaid
flowchart LR
    C12["12 워크플로 패턴"] --> C13["13 위키 학습 도우미<br>지금 여기"]
    C13 --> C14["14 코드 리뷰"]
    C14 --> C15["15 리서치"]
    C15 --> C16["16 고객지원<br>종합"]
    style C13 stroke-width:3px
```

이 도우미를 더 키우려면:

- **이어서 묻기**: 05장의 `MessageChatMemoryAdvisor`를 붙여 "그럼 그거 예시는?"처럼 이어서 묻게 합니다.
- **틀린 문제 다시 내기**: WRONG을 받은 문제를 모아 두었다가 다시 냅니다.
- **검색을 벡터로**: 실습 2 실험 3.

14장 **코드 리뷰 에이전트**는 이 장과 모양이 비슷합니다. 위키 대신 **소스 코드와 `git diff`** 를 읽습니다. 파일 도구, 경로 차단, 문맥 예산, 결과를 코드로 확인하기를 그대로 씁니다.

---

← 이전: [[Spring AI 12 워크플로 패턴]] / 목차: [[Spring AI 학습 로드맵]]
