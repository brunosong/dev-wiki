# Spring AI 14 코드 리뷰 에이전트

> [!info] 문서 정보
> - **상태**: 진행 중
> - **패키지**: `com.brunosong.springai.review`
> - **목차**: [[Spring AI 학습 로드맵]] | 이전 장 [[Spring AI 13 위키 학습 도우미]]

> [!abstract] 이 장을 한 문장으로
> **커밋 범위를 주면 바뀐 코드를 스스로 열어 보고 리뷰하는 에이전트**를 만듭니다. 그리고 모델이 낸 지적이 **진짜 그 줄에 있는 코드인지 코드로 확인**합니다.

---

## 먼저 완성품부터 보자

이 장을 끝내면 이런 요청이 됩니다. 리뷰 대상은 **이 저장소의 실제 커밋**입니다. 13장 마지막에 채점 v1을 넣은 커밋(`4e25fa4..6f9255a`)을 리뷰시켰습니다.

```
GET /review/report?from=4e25fa4&to=6f9255a&model=gemini
```

```json
{
  "range": "4e25fa4..6f9255a",
  "ms": 411811,
  "count": {"OK": 1},
  "findings": [
    {
      "finding": {
        "file": "src/main/java/com/brunosong/springai/wiki/WikiQuiz.java",
        "line": 101,
        "code": "- feedback : 학습자에게 하는 말 2문장. 잘한 점 1개, 보안할 점 1개",
        "severity": "LOW",
        "category": "버그",
        "message": "'보안할 점'은 '보완할 점'의 오타로 LLM이 의도와 다른 피드백을 생성할 수 있으므로 '보완할 점'으로 수정해야 합니다."
      },
      "status": "OK",
      "note": ""
    }
  ]
}
```

- `finding`: 모델이 낸 지적. 파일, 줄, **그 줄의 코드**, 심각도, 이유.
- `status`: 그 지적이 실제 코드와 맞는지 **코드가 검사한** 결과.
- 실제로 프롬프트에 "보안할 점"이라는 오타가 있었습니다. 사람이 쓴 코드의 진짜 실수를 찾았습니다.
- (처음 만든 검증기는 이 지적을 `NOT_FOUND`로 잘못 판정했습니다. 위 `status`는 고친 검증기로 다시 검사한 값입니다. 3-6에서 이유를 봅니다.)

`status`는 네 가지입니다.

| status | 뜻 |
| --- | --- |
| `OK` | 이번에 바뀐 줄이고, 인용한 코드가 그 줄에 정말 있습니다 |
| `LINE_SHIFTED` | 인용한 코드는 있는데 줄 번호가 틀렸습니다 |
| `NOT_CHANGED` | 실제 코드지만 이번에 바뀐 줄이 아닙니다 (리뷰 범위 밖) |
| `NOT_FOUND` | 그런 코드가 없습니다 (지어낸 지적) |

> [!tip] 13장과 같은 생각
> 13장에서는 모델이 단 **출처**가 실제로 읽은 절인지 코드로 확인했습니다. 이 장에서는 모델이 낸 **지적**이 실제로 그 줄의 코드인지 코드로 확인합니다. 도구가 더 위험해졌다는 점만 다릅니다. 13장은 마크다운 파일을 읽었고, 이 장은 **`git` 명령을 실행**합니다.

---

## 이 장에서 배우는 것

| 실습  | 만드는 것                          | 핵심 질문                        |
| --- | ------------------------------ | ---------------------------- |
| 1   | `ReviewTools`: 리뷰 도구 4개       | 모델에게 `git`을 실행시켜도 안전하게 하려면?  |
| 2   | `/review`: 리뷰 에이전트            | 리뷰어 에이전트는 무엇을 어떤 순서로 열어 보나요?  |
| 3   | `/review/report`: 지적 목록 + 검증  | 모델이 말한 줄 번호와 코드를 어떻게 믿을까요?    |
| 4   | `/review/parallel`: 관점별 병렬 리뷰 | 리뷰어 여럿을 동시에 돌리고 결과를 어떻게 합칠까요? |

```mermaid
flowchart LR
    S1["실습 1<br>도구"] --> S2["실습 2<br>에이전트"] --> S3["실습 3<br>지적 목록 + 검증"] --> S4["실습 4<br>관점별 병렬"]
```

---

## 용어 정리

| 용어                                      | 뜻                                                                                  |
| --------------------------------------- | ---------------------------------------------------------------------------------- |
| **diff**                                | 두 버전 사이에 바뀐 부분. `+`로 시작하는 줄은 추가, `-`로 시작하는 줄은 삭제                                   |
| **헝크** (Hunk)                           | diff 안에서 바뀐 부분 한 덩어리. `@@ -10,2 +12,3 @@`은 "옛 버전 10줄부터 2줄이 새 버전 12줄부터 3줄로 바뀌었다"는 뜻 |
| **커밋 범위** (`from..to`)                  | `from` 다음부터 `to`까지의 변경. `HEAD~1..HEAD`는 마지막 커밋 하나                                  |
| **`git show 커밋:파일`**                    | 그 커밋 시점의 파일 내용. 지금 작업 폴더가 아니라 **리뷰하는 버전**을 읽을 때 씁니다                                 |
| **명령 주입** (Command injection)           | 사용자 입력에 `; rm -rf /` 같은 글자를 넣어 다른 명령을 실행시키는 공격                                     |
| **옵션 주입** (Argument injection)          | 값 자리에 `--output=파일` 같은 옵션을 넣어 명령의 동작을 바꾸는 공격                                       |
| **지적** (Finding)                        | 리뷰어가 낸 문제 하나. 파일, 줄, 코드, 심각도, 이유                                                       |
| **오탐 / 미탐** (False positive / negative) | 오탐: 문제가 아닌데 문제라고 함. 미탐: 문제인데 놓침. 이 장에서는 **검증기**도 오탐을 냈습니다                            |
| **관점별 리뷰**                              | 보안, 버그, 가독성처럼 리뷰어마다 한 가지만 보게 나누는 것. 12장 병렬 패턴                                        |

---

## 준비

### 설정

리뷰할 저장소 경로는 `review.repo`로 정합니다. **없으면 앱을 실행한 폴더**(`.`)를 씁니다. 이 저장소에서 `./gradlew bootRun`으로 띄우면 이 저장소를 리뷰하므로 따로 넣지 않아도 됩니다.

```yaml
# 다른 저장소를 리뷰하고 싶을 때만 application-local.yaml 에 추가
review:
  repo: D:/STUDY/다른프로젝트
```

> [!warning] 앱이 뜨려면 MCP 서버가 필요합니다 (13장과 같음)
> 8081을 다른 프로그램이 쓰고 있으면 `mcp-server`를 8091로 띄웁니다.
> ```bash
> ./gradlew :mcp-server:bootRun --args='--server.port=8091'
> ./gradlew bootRun --args='--spring.profiles.active=local --spring.ai.mcp.client.streamable-http.connections.order-server.url=http://localhost:8091'
> ```

### 만들 파일

```
com.brunosong.springai.review
├── ReviewTools.java       ← 실습 1: git 을 실행하는 도구 4개
├── CodeReviewer.java      ← 실습 2~4: 조사(에이전트) · 형식 바꾸기 · 합치기
├── FindingChecker.java    ← 실습 3: 지적이 실제 코드와 맞는지 검증
└── ReviewController.java  ← 실습 1~4: 엔드포인트
```

11장의 `LoopLogAdvisor`를 다시 씁니다.

### 13장과 무엇이 같고 다른가

| | 13장 위키 도우미 | 14장 코드 리뷰 |
| --- | --- | --- |
| 읽는 것 | 마크다운 파일 | `git diff`, 커밋 시점의 소스 |
| 도구 | 찾기 → 목차 → 절 | 바뀐 파일 → diff → 주변 코드 → 검색 |
| 위험 | 폴더 밖 파일 읽기 | 폴더 밖 + **명령, 옵션 주입** + **비밀 파일** |
| 모델 출력 확인 | 출처가 읽은 절인가 | 지적한 줄에 그 코드가 있나, 바뀐 줄인가 |
| 패턴 | 에이전트 + 워크플로 | 에이전트 + 워크플로 + **병렬** (12장) |

---

## 실습 1. 리뷰 도구 (`ReviewTools`)

### 1-1. 사람은 리뷰를 어떻게 하나

PR 리뷰를 떠올려 봅니다. 바뀐 파일 목록을 보고, 파일마다 diff를 보고, 앞뒤가 궁금하면 원본 파일을 열고, 바뀐 메서드를 다른 데서 쓰는지 검색합니다. 도구도 그 순서로 만듭니다.

```mermaid
flowchart LR
    T1["listChangedFiles<br>뭐가 바뀌었지?"] --> T2["readDiff<br>어떻게 바뀌었지?"]
    T2 --> T3["readFile<br>앞뒤 맥락은?"]
    T2 --> T4["searchCode<br>다른 데서 쓰나?"]
```

| 도구                                 | 실행하는 git 명령                              | 돌려주는 것                                |
| ---------------------------------- | ---------------------------------------- | ------------------------------------- |
| `listChangedFiles()`               | `git diff --numstat from..to`            | 바뀐 파일과 추가, 삭제 줄 수                      |
| `readDiff(file)`                   | `git diff from..to -- file`              | 그 파일의 diff. **줄 번호를 붙여서** (최대 4,000자) |
| `readFile(file, fromLine, toLine)` | `git show to:file`                       | 리뷰 대상 버전의 파일 일부. 줄 번호와 함께 (최대 120줄)   |
| `searchCode(keyword)`              | `git grep -n -F -e keyword to -- *.java` | 글자가 나오는 곳 `파일:줄: 내용` (최대 20줄)         |

> [!important] 리뷰 범위는 모델이 정하지 않습니다
> `from`, `to`는 도구의 **인자가 아니라 생성자**로 받습니다. 그래서 모델은 리뷰 범위를 바꿀 수 없고, 범위를 잘못 적는 실수도 할 수 없습니다. **모델이 정할 필요가 없는 값은 모델에게 주지 않습니다.**

### 1-2. 각 도구가 돌려주는 것 (실제 출력)

`from=4e25fa4`, `to=6f9255a`(13장 채점 v1 커밋)로 직접 돌린 결과입니다.

**① `listChangedFiles()`**

```
바뀐 파일 (2개, 범위 4e25fa4..6f9255a)
- src/main/java/com/brunosong/springai/wiki/WikiController.java (+15 -0)
- src/main/java/com/brunosong/springai/wiki/WikiQuiz.java (+31 -0)
```

**② `readDiff("src/main/java/com/brunosong/springai/wiki/WikiQuiz.java")`**

```
diff --git a/src/main/java/com/brunosong/springai/wiki/WikiQuiz.java b/src/main/java/com/brunosong/springai/wiki/WikiQuiz.java
index edc7658..f42a0b9 100644
--- a/src/main/java/com/brunosong/springai/wiki/WikiQuiz.java
+++ b/src/main/java/com/brunosong/springai/wiki/WikiQuiz.java
@@ -18,6 +18,11 @@ import java.util.concurrent.ThreadLocalRandom;
   18   @Slf4j
   19   public class WikiQuiz {
   20   
   21 +     public enum Verdict { CORRECT, PARTIAL, WRONG }
   22 + 
   23 +     /** 채점 결과 (첫 번째 버전) */
   24 +     public record Grade(Verdict verdict, String feedback, List<String> missing) {}
   25 + 
   26       /** 문제 하나. answer 는 채점 기준(정답) — 사용자에게는 보여주지 않는다 */
…
@@ -82,6 +87,32 @@ public class WikiQuiz {
…
   90 +     /** 사용자 답을 정답과 비교해 채점한다 */
   91 +     public Grade grade(ChatClient client, String quizId, String userAnswer) {
…
  101 +                                 - feedback : 학습자에게 하는 말 2문장. 잘한 점 1개, 보안할 점 1개
```

원래 `git diff`에는 줄 번호가 없습니다. `@@ -82,6 +87,32 @@`만 보고 "그럼 이 줄은 101줄"이라고 **세는 건** 사람에게도 귀찮고, 모델은 자주 틀립니다. 그래서 도구가 **새 버전 기준 줄 번호를 앞에 붙여** 돌려줍니다.

| 원래 diff         | 도구가 돌려주는 모양                       |
| --------------- | --------------------------------- |
| ` 문맥` (공백으로 시작) | `   18   문맥`                      |
| `+추가`           | `   21 + 추가`                      |
| `-삭제`           | `      - 삭제` (새 버전에 없는 줄이라 번호 없음) |

> [!important] 계산은 코드가 합니다
> 모델에게 줄 번호를 세게 하지 말고, 코드가 세서 보여 줍니다. 모델은 **보이는 숫자를 옮겨 적기만** 합니다. 실습 3의 검증이 이 숫자를 기준으로 합니다.

**③ `readFile("…/WikiQuiz.java", 85, 96)`**

```
src/main/java/com/brunosong/springai/wiki/WikiQuiz.java (85~96줄 / 전체 129줄)
  85 |                 .entity(GeneratedQuiz.class);
  86 |         log.info("[quiz] 생성: {}", g.question());
  87 |         return save(new Quiz(null, doc, g.question(), g.answer(), "LLM 생성 (" + section + ")"));
  88 |     }
  89 | 
  90 |     /** 사용자 답을 정답과 비교해 채점한다 */
  91 |     public Grade grade(ChatClient client, String quizId, String userAnswer) {
…
```

**④ `searchCode("readLines")`**

```
'readLines' 검색 결과 (5줄)
src/main/java/com/brunosong/springai/wiki/WikiQuiz.java:43:        List<String> lines = wiki.readLines(file);
src/main/java/com/brunosong/springai/wiki/WikiTools.java:62:            List<String> original = readLines(file);
src/main/java/com/brunosong/springai/wiki/WikiTools.java:106:        List<String> headings = headings(readLines(file)).stream()
…
```

**⑤ 막혀야 하는 것들**

```
readDiff("build.gradle")
→ 'build.gradle' 는 이번 범위에서 바뀐 파일이 아니다. listChangedFiles 로 경로를 확인해라.

readFile("src/main/resources/application-local.yaml", 1, 10)
→ '…application-local.yaml' 는 읽을 수 없다: 비밀 값이 있을 수 있는 파일

readFile("../../Windows/win.ini", 1, 10)
→ '../../Windows/win.ini' 는 읽을 수 없다: 저장소 밖 경로

new ReviewTools(repo, "--output=x", "HEAD")
→ IllegalArgumentException: 허용하지 않는 커밋 이름: --output=x

new ReviewTools(repo, "HEAD; rm -rf", "HEAD")
→ IllegalArgumentException: 허용하지 않는 커밋 이름: HEAD; rm -rf
```

### 1-3. 코드

```java
package com.brunosong.springai.review;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.regex.Pattern;

/**
 * 코드 리뷰 도구. 리뷰할 범위(from..to)는 생성할 때 정하고, 모델은 바꿀 수 없다.
 * 에이전트는 "바뀐 파일 목록 → 파일별 diff → 주변 코드 → 다른 곳에서 쓰는지 검색"을 스스로 한다.
 */
@Slf4j
public class ReviewTools {

    static final int MAX_CHARS = 4000;   // diff 한 번에 돌려주는 최대 글자 수
    static final int MAX_LINES = 120;    // 파일 한 번에 돌려주는 최대 줄 수
    static final int MAX_HITS = 20;      // 검색 결과 최대 줄 수

    /** 커밋 이름으로 허용하는 글자: 영문·숫자·_ . / ~ ^ - (공백, =, ; 등은 안 됨) */
    private static final Pattern SAFE_REF = Pattern.compile("[\\w./~^-]+");

    private final Path repo;
    private final String from;
    private final String to;
    private final List<String> viewed = new CopyOnWriteArrayList<>();   // 에이전트가 실제로 본 것

    public ReviewTools(Path repo, String from, String to) {
        this.repo = repo.toAbsolutePath().normalize();
        this.from = checkRef(from);
        this.to = checkRef(to);
    }

    /** 사용자가 넘긴 커밋 이름이 git 옵션(--output=...)이나 이상한 글자가 아닌지 확인 */
    static String checkRef(String ref) {
        if (ref == null || ref.startsWith("-") || !SAFE_REF.matcher(ref).matches()) {
            throw new IllegalArgumentException("허용하지 않는 커밋 이름: " + ref);
        }
        return ref;
    }

    public String range() {
        return from + ".." + to;
    }

    /** 이번 리뷰에서 에이전트가 실제로 열어 본 것 */
    public List<String> viewed() {
        return List.copyOf(viewed);
    }

    // ========== 도구 ① 바뀐 파일 목록 ==========

    @Tool(description = "이번 리뷰 범위에서 바뀐 파일 목록과 추가/삭제 줄 수를 보여준다. 리뷰는 항상 이 도구로 시작한다.")
    public String listChangedFiles() {
        log.info("[tool] listChangedFiles()");
        List<String> files = changedFiles();
        if (files.isEmpty()) return range() + " 범위에 바뀐 파일이 없다.";
        StringBuilder sb = new StringBuilder("바뀐 파일 (" + files.size() + "개, 범위 " + range() + ")\n");
        for (String line : git("diff", "--numstat", range()).strip().split("\n")) {
            String[] p = line.split("\t");              // 추가 \t 삭제 \t 경로
            sb.append("- ").append(p[2]).append(" (+").append(p[0]).append(" -").append(p[1]).append(")\n");
        }
        return sb.toString();
    }

    // ========== 도구 ② 파일 하나의 diff ==========

    @Tool(description = "바뀐 파일 하나의 diff(바뀐 부분)를 보여준다. + 는 추가된 줄, - 는 지워진 줄이다. 파일 경로는 listChangedFiles 결과에 나온 경로를 그대로 쓴다.")
    public String readDiff(@ToolParam(description = "파일 경로 (listChangedFiles 결과의 경로)") String file) {
        log.info("[tool] readDiff({})", file);
        if (!changedFiles().contains(file)) {
            return "'" + file + "' 는 이번 범위에서 바뀐 파일이 아니다. listChangedFiles 로 경로를 확인해라.";
        }
        viewed.add("diff " + file);
        String diff = withLineNumbers(git("diff", range(), "--", file));
        if (diff.length() > MAX_CHARS) {
            return diff.substring(0, MAX_CHARS)
                    + "\n…(잘림: 전체 " + diff.length() + "자 중 " + MAX_CHARS + "자. 나머지는 readFile 로 줄 번호를 정해 읽어라)";
        }
        return diff;
    }

    // ========== 도구 ③ 파일 일부 읽기 ==========

    @Tool(description = "리뷰 대상 버전의 파일을 줄 번호와 함께 읽는다. diff 만으로 앞뒤 맥락이 부족할 때 쓴다. 한 번에 최대 120줄.")
    public String readFile(@ToolParam(description = "저장소 기준 파일 경로 (예: src/main/java/.../Foo.java)") String file,
                           @ToolParam(description = "시작 줄 번호 (1부터)") int fromLine,
                           @ToolParam(description = "끝 줄 번호") int toLine) {
        log.info("[tool] readFile({}, {}, {})", file, fromLine, toLine);
        String blocked = blockReason(file);
        if (blocked != null) {
            log.warn("[tool] 읽기 차단: {} ({})", file, blocked);
            return "'" + file + "' 는 읽을 수 없다: " + blocked;
        }
        List<String> lines = fileLines(file);
        if (lines == null) return "'" + file + "' 파일이 없다. listChangedFiles 나 searchCode 로 경로를 확인해라.";

        int start = Math.max(1, fromLine);
        int end = Math.min(lines.size(), Math.min(toLine, start + MAX_LINES - 1));
        if (start > lines.size()) return "'" + file + "' 는 " + lines.size() + "줄까지 있다.";

        viewed.add("file " + file + ":" + start + "-" + end);
        StringBuilder sb = new StringBuilder(file + " (" + start + "~" + end + "줄 / 전체 " + lines.size() + "줄)\n");
        for (int i = start; i <= end; i++) {
            sb.append(String.format("%4d | %s%n", i, lines.get(i - 1)));
        }
        return sb.toString();
    }

    // ========== 도구 ④ 코드 검색 ==========

    @Tool(description = "리뷰 대상 버전의 Java 코드 전체에서 글자를 찾는다. 바뀐 메서드를 다른 곳에서 쓰는지 확인할 때 쓴다. 결과는 '파일:줄: 내용'.")
    public String searchCode(@ToolParam(description = "찾을 글자 (예: 메서드 이름)") String keyword) {
        log.info("[tool] searchCode({})", keyword);
        if (keyword == null || keyword.isBlank()) return "찾을 글자가 비었다.";
        // -e 뒤에 두면 keyword 가 '-' 로 시작해도 옵션으로 읽히지 않는다
        String out = gitOrEmpty("grep", "-n", "-I", "-F", "-e", keyword, to, "--", "*.java");
        if (out.isBlank()) return "'" + keyword + "' 를 쓰는 곳이 없다.";
        String[] hits = out.strip().split("\n");
        StringBuilder sb = new StringBuilder("'" + keyword + "' 검색 결과 (" + hits.length + "줄)\n");
        for (int i = 0; i < Math.min(hits.length, MAX_HITS); i++) {
            sb.append(hits[i].substring(to.length() + 1)).append('\n');      // 앞의 "커밋:" 제거
        }
        if (hits.length > MAX_HITS) sb.append("…(").append(hits.length - MAX_HITS).append("줄 더 있음. 더 좁은 글자로 찾아라)\n");
        return sb.toString();
    }

    // ========== 아래는 도구가 아닌 내부 메서드 (모델은 모른다) ==========

    private static final Pattern HUNK = Pattern.compile("^@@ -\\d+(?:,\\d+)? \\+(\\d+)(?:,\\d+)? @@.*");

    /**
     * diff 의 각 줄 앞에 "새 버전 기준 줄 번호"를 붙인다.
     * 모델에게 @@ 헤더를 보고 줄 번호를 세게 하면 자주 틀린다. 계산은 코드가 한다.
     *   @@ -10,2 +12,3 @@     →  그대로
     *   " 문맥"                →  "  12   문맥"
     *   "+추가"                →  "  13 + 추가"
     *   "-삭제"                →  "     - 삭제"   (새 버전에는 없는 줄이라 번호 없음)
     */
    static String withLineNumbers(String diff) {
        StringBuilder sb = new StringBuilder();
        int next = -1;   // 다음 줄의 새 버전 줄 번호. 헤더 구간에서는 -1
        for (String line : diff.split("\n", -1)) {
            var m = HUNK.matcher(line);
            if (m.matches()) {
                next = Integer.parseInt(m.group(1));
                sb.append(line).append('\n');
            } else if (next < 0 || line.startsWith("\\")) {
                sb.append(line).append('\n');                       // diff --git, index, ---, +++ 등 헤더
            } else if (line.startsWith("+")) {
                sb.append(String.format("%5d + %s%n", next++, line.substring(1)));
            } else if (line.startsWith("-")) {
                sb.append(String.format("%5s - %s%n", "", line.substring(1)));
            } else if (line.startsWith(" ")) {
                sb.append(String.format("%5d   %s%n", next++, line.substring(1)));
            } else if (line.startsWith("diff --git")) {
                next = -1;
                sb.append(line).append('\n');
            }
        }
        return sb.toString();
    }

    List<String> changedFiles() {
        String out = git("diff", "--name-only", range());
        return out.isBlank() ? List.of() : List.of(out.strip().split("\n"));
    }

    /** 리뷰 대상 버전(to)의 파일 내용. 없으면 null */
    List<String> fileLines(String file) {
        String out = gitOrEmpty("show", to + ":" + file);
        return out.isEmpty() ? null : out.lines().toList();
    }

    /** 읽으면 안 되는 파일이면 이유를, 괜찮으면 null */
    String blockReason(String file) {
        Path p = repo.resolve(file).normalize();
        if (!p.startsWith(repo)) return "저장소 밖 경로";
        String name = p.getFileName().toString().toLowerCase();
        if (file.contains(".git/") || name.endsWith(".env") || name.contains("-local.")
                || name.endsWith(".key") || name.endsWith(".pem")) {
            return "비밀 값이 있을 수 있는 파일";
        }
        return null;
    }

    String git(String... args) {
        Result r = run(args);
        if (r.exit() != 0) throw new IllegalStateException("git " + String.join(" ", args) + " 실패: " + r.out());
        return r.out();
    }

    /** 결과가 없을 때 0이 아닌 값으로 끝나는 명령(grep, show)용 */
    String gitOrEmpty(String... args) {
        Result r = run(args);
        return r.exit() == 0 ? r.out() : "";
    }

    private record Result(int exit, String out) {}

    /** 셸을 거치지 않고 git 을 직접 실행한다. 인자는 하나씩 따로 넘어가므로 공백·; 로 명령을 이어 붙일 수 없다 */
    private Result run(String... args) {
        List<String> cmd = new ArrayList<>(List.of("git", "-c", "core.quotepath=false"));
        cmd.addAll(List.of(args));
        try {
            Process p = new ProcessBuilder(cmd).directory(repo.toFile()).redirectErrorStream(true).start();
            String out = new String(p.getInputStream().readAllBytes(), StandardCharsets.UTF_8);
            return new Result(p.waitFor(), out);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(e);
        }
    }
}
```

### 1-4. 코드 읽기

**모델에게 보이는 것은 `@Tool` 네 개뿐입니다.** 나머지는 그 넷을 안전하게 돕는 코드입니다.

```mermaid
flowchart TB
    subgraph SEEN["모델에게 보이는 것 (@Tool)"]
        A["listChangedFiles"]
        B["readDiff"]
        C["readFile"]
        D["searchCode"]
    end
    subgraph GUARD["모델은 모르는 안전장치"]
        G1["checkRef<br>커밋 이름 검사"]
        G2["blockReason<br>저장소 밖·비밀 파일 차단"]
        G3["run<br>셸 없이 git 실행"]
        G4["withLineNumbers<br>줄 번호 계산"]
    end
    A & B & D --> G3
    B --> G4
    C --> G2 --> G3
```

**git을 안전하게 실행하는 네 겹의 장치**

13장의 도구는 파일을 읽기만 했습니다. 이번에는 **외부 프로그램을 실행**합니다. 사용자가 넘긴 `from`, `to`와 모델이 넘긴 `file`, `keyword`가 명령줄에 들어가므로 막을 곳이 늘었습니다.

| 장치                             | 막는 것                                                | 예                                          |                                  |
| ------------------------------ | --------------------------------------------------- | ------------------------------------------ | -------------------------------- |
| `ProcessBuilder`에 인자를 **따로따로** | 명령 주입. 셸(`sh -c`, `cmd /c`)을 거치지 않으므로 `;`, `&&`, `  | `가 그냥 글자입니다                                  | `HEAD; rm -rf` → git이 "그런 커밋 없음" |
| `checkRef()`                   | 옵션 주입. `-`로 시작하거나 허용하지 않는 글자가 있으면 거절                | `--output=x` → 예외                          |                                  |
| `-e keyword`                   | `searchCode`의 옵션 주입. `-e` 뒤는 항상 "찾을 글자"로 읽힙니다        | `searchCode("--help")` → `--help`라는 글자를 찾음 |                                  |
| `blockReason()`                | 저장소 밖, `.git/`, `*-local.*`, `.env`, `.key`, `.pem` | `application-local.yaml` → 차단 (API 키가 있습니다)  |                                  |

> [!warning] 셸을 거치면 위의 첫 줄이 무너집니다
> `new ProcessBuilder("sh", "-c", "git diff " + range)`처럼 문자열을 이어 붙여 셸에 넘기면 `range`에 `; 다른 명령`을 넣을 수 있습니다. **명령은 항상 인자 목록으로 넘기고, 문자열을 이어 붙이지 않습니다.**

> [!warning] 모델이 비밀 파일을 읽으면 비밀이 밖으로 나갑니다
> 도구가 돌려준 글은 그대로 모델에게 갑니다. Gemini라면 **구글 서버로 전송**됩니다. `application-local.yaml`에는 Gemini API 키가 있습니다. 리뷰에 필요 없는 비밀 파일은 **도구에서 아예 읽지 못하게** 합니다.

**그 밖의 설계**

| 코드 | 하는 일 | 왜 |
| --- | --- | --- |
| `from`, `to`를 생성자로 | 도구 인자에 범위가 없습니다 | 모델이 범위를 바꾸거나 틀릴 수 없습니다 |
| `git show to:file` | 지금 작업 폴더가 아니라 **리뷰하는 커밋 시점**의 파일을 읽습니다 | 옛 커밋을 리뷰할 때 줄 번호가 diff와 맞습니다 |
| `withLineNumbers()` | diff 각 줄에 새 버전 줄 번호를 붙입니다 | 모델에게 세게 하면 틀립니다 (1-2) |
| `readDiff`가 바뀐 파일만 | 범위 밖 파일은 "바뀐 파일이 아니다" | 리뷰를 바뀐 코드에 묶어 둡니다 |
| `MAX_CHARS`, `MAX_LINES`, `MAX_HITS` | 한 번에 돌려주는 양의 상한 | 13장의 문맥 예산 |
| `core.quotepath=false` | 한글 파일 이름을 `\355\225\234`처럼 바꾸지 않게 | 경로를 모델이 그대로 다시 쓸 수 있게 |
| `viewed` | 에이전트가 실제로 연 diff와 파일 기록 | 13장 `readLog`와 같습니다. 요청마다 새로 만듭니다 |

### 1-5. 실행: LLM 없이 도구만 불러 보기

컨트롤러 전체 코드는 2-3에 있습니다. 그중 `/review/tools`는 LLM 없이 도구만 직접 부릅니다. 도구가 제대로 동작하는지 먼저 확인하는 용도입니다.

| 파라미터 | 기본값 | 넣는 값 |
| --- | --- | --- |
| `from` | `HEAD~1` | 시작 커밋 (이 커밋 **다음**부터 리뷰) |
| `to` | `HEAD` | 끝 커밋 |
| `file` (선택) | 없음 | 넣으면 그 파일의 `readDiff`도 보여 줍니다 |

```bash
# 마지막 커밋 하나
curl "localhost:8080/review/tools"

# 범위 지정 + 파일 하나의 diff
curl -G "localhost:8080/review/tools" \
     --data-urlencode "from=4e25fa4" \
     --data-urlencode "to=6f9255a" \
     --data-urlencode "file=src/main/java/com/brunosong/springai/wiki/WikiQuiz.java"
```

> [!success] 실제 응답
> ```json
> {"listChangedFiles":"바뀐 파일 (2개, 범위 4e25fa4..6f9255a)\n- src/main/java/com/brunosong/springai/wiki/WikiController.java (+15 -0)\n- src/main/java/com/brunosong/springai/wiki/WikiQuiz.java (+31 -0)\n"}
> ```

> [!tip] 커밋 이름 찾기
> `git log --oneline -5`로 최근 커밋 해시를 봅니다. `HEAD~3`(세 커밋 전), 브랜치 이름(`main`)도 됩니다.

### 1-6. 단위 테스트: 도구는 LLM 없이 테스트할 수 있다

도구는 **그냥 Java 메서드**입니다. 모델도 앱도 띄우지 않고 JUnit으로 바로 부를 수 있습니다. 에이전트가 이상하게 동작할 때 원인이 "모델"인지 "도구"인지 가르려면, 도구 쪽은 테스트로 먼저 확인해 두는 게 좋습니다.

**파일:** `src/test/java/com/brunosong/springai/review/ReviewToolsTest.java`

**준비**: 이 저장소의 실제 커밋 범위를 씁니다. 바뀐 파일이 2개로 정해져 있어서 기대값이 변하지 않습니다.

```java
ReviewTools tools = new ReviewTools(Path.of("."), "4e25fa4", "6f9255a");   // from = 옛 커밋, to = 새 커밋
```

> [!warning] from / to 순서
> `from`이 **옛** 커밋입니다. 거꾸로 넣으면 예외는 안 나지만 diff가 "추가(+)" 대신 "삭제(-)"로 뒤집혀 나와서 기대값이 다 틀립니다.

**테스트 케이스**: 많이 말고, 이 장에서 중요한 것만 골랐습니다.

| # | 대상 | 입력 | 기대 결과 | 무엇을 지키는 테스트인가 |
| --- | --- | --- | --- | --- |
| 1 | 생성자 (`checkRef`) | from에 `"--output=x"`, `"a b"`, `"a;rm"`, `null` | `IllegalArgumentException` | 명령, 옵션 주입 막기 |
| 2 | `listChangedFiles` | (없음) | `"2개"`, `"WikiQuiz.java (+31 -0)"`, `"WikiController.java (+15 -0)"` 포함 | 리뷰를 시작하는 도구 |
| 3 | `readDiff` | 안 바뀐 파일 `"build.gradle"` | `"바뀐 파일이 아니다"` 포함 (예외 아님), `viewed()` 비어 있음 | 실패하면 예외 대신 다음 행동을 알려 줍니다 |
| 4 | `readDiff` | `"src/main/java/com/brunosong/springai/wiki/WikiQuiz.java"` | `"+ "` 앞에 줄 번호가 붙은 줄이 있음, `viewed()`에 기록됨 | 줄 번호를 코드가 계산합니다 |
| 5 | `readFile` 차단 | `"../secret.txt"`, `".env"`, `"src/main/resources/application-local.yaml"` | 셋 다 `"읽을 수 없다"` 포함 | 경로 탈출, 비밀 파일 |
| 6 | `readFile` 없는 파일 | `"nope/Nope.java", 1, 10` | `"파일이 없다"` 포함 | 모델이 경로를 잘못 줘도 안 터집니다 |
| 7 | `searchCode` | `"Grade("` | `"WikiQuiz.java:24:"` 포함, `"6f9255a:"`로 시작하지 않음 | 검색 + 앞의 `커밋:` 제거 |
| 8 | `searchCode` 옵션 주입 | `"--output=x"` | `"쓰는 곳이 없다"` 포함, 예외 없음 | `-e`가 실제로 막아 줍니다 |
| 9 | `withLineNumbers` | 아래 예시 문자열 | 문맥 `12`, 추가 `13`, 삭제는 번호 없음 | git 없이 확인하는 순수 계산 |

**예시 두 개**: 나머지는 같은 모양으로 직접 써 봅니다.

```java
class ReviewToolsTest {

    ReviewTools tools = new ReviewTools(Path.of("."), "4e25fa4", "6f9255a");

    // 케이스 1: 이상한 커밋 이름은 git을 실행하기 전에 막힌다
    @ParameterizedTest
    @ValueSource(strings = {"--output=x", "a b", "a;rm"})
    void 이상한_커밋_이름은_거절한다(String ref) {
        assertThrows(IllegalArgumentException.class,
                () -> new ReviewTools(Path.of("."), ref, "HEAD"));
    }

    // 케이스 9: git 없이 문자열만으로 확인한다
    @Test
    void withLineNumbers_새_버전_줄_번호를_붙인다() {
        String diff = "@@ -10,2 +12,3 @@\n 문맥\n+추가\n-삭제\n";

        String out = ReviewTools.withLineNumbers(diff);

        assertTrue(out.contains("   12   문맥"));
        assertTrue(out.contains("   13 + 추가"));
        assertTrue(out.contains("      - 삭제"));   // 지워진 줄은 새 버전에 없으니 번호 없음
    }
}
```

> [!note] `@ParameterizedTest`
> 같은 테스트를 입력만 바꿔 여러 번 돌립니다. `junit-jupiter-params`가 필요한데 `spring-boot-starter-test`에 이미 들어 있습니다. `null`은 `@ValueSource`에 못 넣으니 따로 `assertThrows` 한 줄을 씁니다.

> [!tip] 기대값은 문자열 "포함"으로
> 도구 결과는 사람(모델)이 읽는 문장입니다. `assertEquals`로 전체를 비교하면 안내 문구를 조금만 고쳐도 테스트가 깨집니다. 핵심 조각만 `contains`로 확인합니다.

> [!warning] 이 테스트는 git 기록에 기대고 있습니다
> 테스트는 프로젝트 폴더에서 돌고, `4e25fa4`, `6f9255a` 커밋이 있어야 합니다. 커밋 기록 일부만 받는 shallow clone(`--depth 1`, CI에서 흔함)에서는 케이스 2~8이 실패합니다.

### 해 보기

> [!example] 실험 1: 공격해 보기
> `from=HEAD;dir`, `from=--output=x`, `file=../../Windows/win.ini`, `file=src/main/resources/application-local.yaml`을 넣어 봅니다. 모두 막히나요? 어디서 막히나요?

> [!example] 실험 2: 줄 번호 없는 diff
> `readDiff`에서 `withLineNumbers(...)`를 빼고 실습 3까지 돌려 봅니다. `LINE_SHIFTED`가 얼마나 늘어나나요?

---

## 실습 2. 리뷰 에이전트 (`/review`)

### 2-1. 완성하면

```
GET /review?from=4e25fa4&to=6f9255a&model=gemini
```

```json
{
  "range": "4e25fa4..6f9255a",
  "ms": 411811,
  "viewed": ["diff …/WikiController.java", "diff …/WikiQuiz.java", "file …/WikiController.java:95-116", "…"],
  "review": "### WikiQuiz.java\n- 줄 번호: 101\n- 코드: …보안할 점 1개\n- 심각도: LOW\n- 이유: '보안할 점'은 '보완할 점'의 오타로 보입니다. …\n\n나머지 변경 사항에는 이상이 없습니다."
}
```

- `viewed`: 에이전트가 실제로 연 diff와 파일. 코드가 기록합니다.
- `review`: 자유 글로 쓴 리뷰.

### 2-2. 리뷰 한 번에 실제로 오가는 것

Gemini가 `4e25fa4..6f9255a`를 리뷰할 때 찍힌 실제 로그입니다. 도구를 **8번** 불렀습니다.

```
[agent] =========== 루프 시작 ==========
[agent] 행동 → listChangedFiles({})
[agent] 행동 → readDiff({"file":"src/main/java/com/brunosong/springai/wiki/WikiController.java"})
[agent] 행동 → readDiff({"file":"src/main/java/com/brunosong/springai/wiki/WikiQuiz.java"})
[agent] 행동 → readFile({"file":"…/WikiController.java","fromLine":95,"toLine":125})
[agent] 행동 → searchCode({"keyword":"client("})
[agent] 행동 → readFile({"file":"…/WikiController.java","fromLine":45,"toLine":60})
[agent] 행동 → readFile({"file":"…/WikiQuiz.java","fromLine":1,"toLine":20})
[agent] 행동 → readFile({"file":"…/WikiQuiz.java","fromLine":25,"toLine":50})
[agent] ===== 루프 끝 =====
```

```mermaid
flowchart LR
    L["바뀐 파일 목록"] --> D1["diff<br>WikiController"] --> D2["diff<br>WikiQuiz"]
    D2 --> F1["파일 95~125<br>grade 앞뒤"] --> S["검색<br>client("]
    S --> F2["파일 45~60<br>client() 메서드"] --> F3["파일 1~20, 25~50<br>WikiQuiz 앞부분"]
    F3 --> R(["리뷰"])
```

눈여겨볼 곳은 `searchCode("client(")` → `readFile(45~60)`입니다. 새로 들어온 `grade()`가 `client(model)`을 부르는 것을 보고, **그 메서드가 어떻게 생겼는지 직접 찾아가서** 확인했습니다. diff만 보는 리뷰는 할 수 없는 일입니다. 이것이 리뷰를 에이전트로 만드는 이유입니다.

> [!note] 왜 에이전트인가
> 어느 파일의 어디를 더 열어 볼지는 **변경마다 다릅니다.** 순서가 정해져 있지 않으므로 워크플로가 아니라 에이전트입니다. (11장 1-1)

### 2-3. 코드

**`CodeReviewer`: 조사 부분**

```java
package com.brunosong.springai.review;

import com.brunosong.springai.agent.LoopLogAdvisor;
import com.brunosong.springai.review.FindingChecker.Finding;
import com.brunosong.springai.review.FindingChecker.Report;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.StructuredOutputValidationAdvisor;
import org.springframework.ai.model.tool.ToolCallLimitBehavior;
import org.springframework.ai.model.tool.ToolCallingManager;

import java.util.ArrayList;
import java.util.Comparator;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * 리뷰 한 번 = ① 조사(에이전트) → ② 보고서 형식으로 옮기기 → ③ 코드로 검증
 */
@Slf4j
public class CodeReviewer {

    static final String SYSTEM = """
            너는 꼼꼼한 Java 코드 리뷰어다. 이번 변경을 리뷰한다.
            - 순서: listChangedFiles 로 바뀐 파일 보기 → readDiff 로 파일마다 바뀐 부분 보기
              → 필요하면 readFile 로 앞뒤 맥락 보기, searchCode 로 다른 곳에서 쓰는지 확인
            - 바뀐 줄(+ 표시)만 리뷰한다. 바뀌지 않은 코드의 문제는 쓰지 않는다.
            - 추측하지 말고 도구로 확인한 것만 쓴다.
            - 지적마다: 파일 경로, 줄 번호(diff 앞에 붙은 번호), 그 줄의 코드 그대로, 심각도(HIGH/MEDIUM/LOW), 이유
            - 문제가 없으면 없다고 쓴다. 억지로 만들지 않는다.
            """;

    private final int maxToolCalls;

    public CodeReviewer(int maxToolCalls) {
        this.maxToolCalls = maxToolCalls;
    }

    /** ① 조사: 에이전트가 도구로 코드를 보며 리뷰 메모를 쓴다 */
    public String investigate(ChatClient client, ReviewTools tools, String focus) {
        ToolCallingManager manager = ToolCallingManager.builder()
                .maxTotalToolCalls(maxToolCalls)
                .onLimitExceeded(ToolCallLimitBehavior.RETURN_ERROR_RESPONSE)
                .build();
        return client.prompt()
                .system(focus == null ? SYSTEM : SYSTEM + "\n- 이번에는 " + focus)
                .user("리뷰 범위: " + tools.range())
                .tools(tools)
                .advisors(new LoopLogAdvisor(manager))
                .call()
                .content();
    }

    // ② toFindings: 실습 3
    // PERSPECTIVES, merge: 실습 4
}
```

**`ReviewController`: 실습 1, 2 부분**

```java
package com.brunosong.springai.review;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.nio.file.Path;
import java.util.LinkedHashMap;
import java.util.Map;

@Slf4j
@RestController
@RequestMapping("/review")
public class ReviewController {

    private final ChatClient gemini;
    private final ChatClient ollama;
    private final Path repo;
    private final CodeReviewer reviewer = new CodeReviewer(15);

    public ReviewController(@Qualifier("geminiChatClient") ChatClient gemini,
                            @Qualifier("ollamaChatClient") ChatClient ollama,
                            @Value("${review.repo:.}") String repo) {     // 설정이 없으면 앱을 실행한 폴더
        this.gemini = gemini;
        this.ollama = ollama;
        this.repo = Path.of(repo);
    }

    private ChatClient client(String model) {
        return model.equals("gemini") ? gemini : ollama;
    }

    /** 실습 1: 도구만 직접 불러 보기 (LLM 0번) */
    @GetMapping("/tools")
    public Map<String, Object> tools(@RequestParam(defaultValue = "HEAD~1") String from,
                                     @RequestParam(defaultValue = "HEAD") String to,
                                     @RequestParam(required = false) String file) {
        ReviewTools tools = new ReviewTools(repo, from, to);
        Map<String, Object> result = new LinkedHashMap<>();
        result.put("listChangedFiles", tools.listChangedFiles());
        if (file != null) result.put("readDiff", tools.readDiff(file));
        return result;
    }

    /** 실습 2: 에이전트가 자유 글로 리뷰 */
    @GetMapping
    public Map<String, Object> review(@RequestParam(defaultValue = "HEAD~1") String from,
                                      @RequestParam(defaultValue = "HEAD") String to,
                                      @RequestParam(defaultValue = "ollama") String model) {
        ReviewTools tools = new ReviewTools(repo, from, to);     // 요청마다 새로 (viewed 가 섞이지 않게)
        long start = System.currentTimeMillis();
        String notes = reviewer.investigate(client(model), tools, null);

        Map<String, Object> result = new LinkedHashMap<>();
        result.put("range", tools.range());
        result.put("ms", System.currentTimeMillis() - start);
        result.put("viewed", tools.viewed());
        result.put("review", notes);
        return result;
    }
}
```

### 2-4. 코드 읽기

**시스템 프롬프트: 각 줄이 막는 실수**

| 줄 | 막는 실수 |
| --- | --- |
| 순서: 목록 → diff → (파일, 검색) | 바뀐 파일 목록을 건너뛰고 아무 파일이나 열기 |
| 바뀐 줄(+)만 리뷰 | 원래 있던 코드까지 리뷰해서 지적이 끝없이 늘어남 |
| 도구로 확인한 것만 | "아마 이 메서드는 null을 돌려줄 것" 같은 추측 |
| 파일, **줄 번호, 그 줄의 코드 그대로** | 실습 3 검증에 쓸 재료. 코드를 옮겨 적게 해야 줄 번호가 맞는지 확인할 수 있습니다 |
| 문제가 없으면 없다고 | 리뷰를 시키면 모델은 **뭐라도 찾아내려 합니다.** 억지 지적을 줄입니다 |

**컨트롤러**

| 코드 | 하는 일 |
| --- | --- |
| `@Value("${review.repo:.}")` | `:` 뒤가 기본값. 설정이 없으면 `.`(앱을 실행한 폴더) |
| `new ReviewTools(...)`를 요청마다 | `viewed`가 요청마다 따로 있어야 합니다 (13장 3-4) |
| `CodeReviewer(15)` | 도구 호출 최대 15번. 파일이 많은 커밋은 늘립니다. 위 Gemini는 8번 썼습니다 |
| `.user("리뷰 범위: " + ...)` | 사용자 메시지는 범위 한 줄뿐. 무엇을 볼지는 에이전트가 정합니다 |

### 2-5. 실행

```bash
# 마지막 커밋 하나를 Ollama로
curl "localhost:8080/review"

# 범위 지정 + Gemini
curl -G "localhost:8080/review" \
     --data-urlencode "from=4e25fa4" \
     --data-urlencode "to=6f9255a" \
     --data-urlencode "model=gemini"
```

> [!warning] 오래 걸립니다
> 이 장의 측정에서는 Ollama 약 6분, Gemini 약 7분이 걸렸습니다. 도구를 부를 때마다 모델을 한 번씩 다시 부르기 때문이다(도구 8번이면 모델 9번). curl은 기다려 주지만, 브라우저나 다른 도구는 중간에 끊을 수 있습니다.

### 2-6. 결과 읽기

> [!todo] 실습하며 채우기
> 같은 범위를 Ollama와 Gemini로 각각 리뷰하고 표를 채웁니다.
>
> | 모델 | 도구 호출 수 | 연 파일 (`viewed`) | 지적 수 | 진짜 문제 | 시간 |
> | --- | --- | --- | --- | --- | --- |
> | Ollama | | | | | |
> | Gemini | 8 | diff 2, 파일 4 | 1 | 1 (오타) | 약 7분 |

볼 것:
- 바뀐 파일을 **모두** diff로 열었나요? 하나만 보고 끝내지 않았나요?
- `readFile`, `searchCode`를 썼나요? diff만 보고 끝냈나요?
- "문제 없음"이라고 말할 줄 아나요? 억지 지적은 없나요?

### 해 보기

> [!example] 실험 1: 큰 커밋
> `from=fa8beba&to=4e25fa4`(wiki 모듈 추가, 3파일 434줄)를 리뷰시켜 봅니다. `readDiff`가 4,000자에서 잘립니다. 에이전트가 잘린 뒤 `readFile`로 나머지를 읽나요?

> [!example] 실험 2: 일부러 버그 넣기
> 브랜치를 하나 만들어 `WikiTools.resolve()`에서 `startsWith(root)` 검사를 지우고 커밋한 뒤 리뷰시켜 봅니다. 보안 문제로 잡나요? (끝나면 브랜치를 지웁니다)

---

## 실습 3. 지적 목록 + 코드로 검증 (`/review/report`)

### 3-1. 완성하면

맨 앞 "먼저 완성품부터 보자"의 응답입니다. 자유 글 대신 **지적 목록**이 오고, 지적마다 `status`가 붙습니다.

### 3-2. 생각: 세 단계로 나눈다

```mermaid
flowchart LR
    A["① 조사<br>에이전트 + 도구<br>자유 글 메모"] --> B["② 형식<br>LLM, 도구 없음<br>메모 → JSON 목록"] --> C["③ 검증<br>코드, LLM 0번<br>지적마다 status"]
    style C stroke-width:3px
```

**왜 조사와 형식을 나누나요?** 에이전트에게 처음부터 JSON으로 답하라고 할 수도 있습니다. 하지만 도구를 여러 번 부르는 긴 대화 끝에 형식까지 지키라고 하면 작은 모델은 둘 중 하나를 놓칩니다. 그래서 **조사는 자유롭게** 하고, **형식은 짧은 별도 호출**이 맡습니다. 형식 호출은 순서가 고정이므로 워크플로입니다. 12장 체인과 같습니다.

**검증은 무엇을 보나요?** 모델이 낸 지적 하나마다 세 가지를 확인합니다.

```mermaid
flowchart TB
    F(["지적 하나<br>file, line, code"]) --> Q1{"파일이 이번에<br>바뀌었나?"}
    Q1 -- "아니오, 파일은 있음" --> NC1(["NOT_CHANGED"])
    Q1 -- "아니오, 파일도 없음" --> NF1(["NOT_FOUND"])
    Q1 -- "예" --> Q2{"인용한 code 가<br>파일에 있나?"}
    Q2 -- "없음" --> NF2(["NOT_FOUND<br>지어낸 코드"])
    Q2 -- "있음 (가장 가까운 줄)" --> Q3{"그 줄이<br>이번에 바뀐 줄인가?"}
    Q3 -- "아니오" --> NC2(["NOT_CHANGED"])
    Q3 -- "예" --> Q4{"모델이 말한<br>줄 번호와 같나?"}
    Q4 -- "같음" --> OK(["OK"])
    Q4 -- "다름" --> LS(["LINE_SHIFTED"])
```

"이번에 바뀐 줄"은 `git diff -U0`으로 구합니다. `-U0`은 앞뒤 문맥 줄 없이 **바뀐 줄만** 보여 줍니다. 헝크 헤더 `@@ -82,0 +90,26 @@`의 `+90,26`이 "새 버전 90줄부터 26줄"이므로 90~115줄이 바뀐 줄입니다.

### 3-3. 코드

**`FindingChecker`: 검증 (LLM 0번)**

```java
package com.brunosong.springai.review;

import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * 모델이 낸 지적(Finding)이 실제 코드와 맞는지 코드로 확인한다. LLM 호출 0번.
 */
public class FindingChecker {

    public enum Severity { HIGH, MEDIUM, LOW }

    /** 지적 하나. code 는 지적한 줄의 코드를 그대로 옮긴 것 (검증에 쓴다) */
    public record Finding(String file, int line, String code, Severity severity, String category, String message) {}

    /** 모델이 채우는 보고서 */
    public record Report(List<Draft> findings) {}

    /**
     * 모델이 채우는 지적 하나. 모델은 칸을 null 로 낼 때가 있다 (지운 줄을 지적할 때 line: null 등).
     * int 로 받으면 Jackson 3 이 실패하므로 Integer 로 받고, CodeReviewer.toFindings() 에서 Finding 으로 옮긴다.
     */
    public record Draft(String file, Integer line, String code, Severity severity, String category, String message) {}

    /** 검증 결과를 붙인 지적 */
    public record Checked(Finding finding, Status status, String note) {}

    public enum Status {
        OK,             // 바뀐 줄이고, 인용한 코드도 그 줄에 있다
        LINE_SHIFTED,   // 인용한 코드가 다른 줄에 있다 (줄 번호만 틀림)
        NOT_CHANGED,    // 실제 코드지만 이번에 바뀐 줄이 아니다
        NOT_FOUND       // 파일·줄·코드가 없다 (지어낸 지적)
    }

    private static final Pattern HUNK = Pattern.compile("^@@ -\\d+(?:,\\d+)? \\+(\\d+)(?:,(\\d+))? @@");

    private final ReviewTools tools;
    private final Map<String, Set<Integer>> addedLines;   // 파일 → 이번에 추가·수정된 줄 번호

    public FindingChecker(ReviewTools tools) {
        this.tools = tools;
        this.addedLines = parseAddedLines(tools.git("diff", "-U0", tools.range()));
    }

    /**
     * diff -U0 에서 "새 버전 기준으로 추가된 줄 번호"를 모은다.
     * @@ -10,2 +12,3 @@ → 새 버전 12, 13, 14줄이 추가(수정)된 줄
     */
    static Map<String, Set<Integer>> parseAddedLines(String diff) {
        Map<String, Set<Integer>> result = new HashMap<>();
        String file = null;
        for (String line : diff.split("\n")) {
            if (line.startsWith("+++ ")) {
                file = line.startsWith("+++ b/") ? line.substring(6) : null;   // 지워진 파일은 "+++ /dev/null"
                if (file != null) result.putIfAbsent(file, new HashSet<>());
                continue;
            }
            Matcher m = HUNK.matcher(line);
            if (file != null && m.find()) {
                int start = Integer.parseInt(m.group(1));
                int count = m.group(2) == null ? 1 : Integer.parseInt(m.group(2));
                for (int i = 0; i < count; i++) result.get(file).add(start + i);
            }
        }
        return result;
    }

    public Set<Integer> addedLines(String file) {
        return addedLines.getOrDefault(file, Set.of());
    }

    public List<Checked> check(List<Finding> findings) {
        return findings.stream().map(this::check).toList();
    }

    Checked check(Finding f) {
        if (!addedLines.containsKey(f.file())) {
            List<String> lines = f.file() == null ? null : tools.fileLines(f.file());
            return lines == null
                    ? new Checked(f, Status.NOT_FOUND, "없는 파일")
                    : new Checked(f, Status.NOT_CHANGED, "이번에 바뀌지 않은 파일");
        }
        List<String> lines = tools.fileLines(f.file());
        if (f.line() < 1 || f.line() > lines.size()) {
            return new Checked(f, Status.NOT_FOUND, "파일은 " + lines.size() + "줄까지 있다");
        }

        String quote = firstLine(f.code());
        if (quote.isEmpty()) {
            return new Checked(f, Status.NOT_FOUND, "인용한 코드가 비었다");
        }

        // 인용한 코드가 파일 어디에 있나. 여러 곳이면 모델이 말한 줄에서 가장 가까운 곳
        int actual = -1;
        for (int i = 1; i <= lines.size(); i++) {
            if (normalize(lines.get(i - 1)).contains(quote)
                    && (actual < 0 || Math.abs(i - f.line()) < Math.abs(actual - f.line()))) {
                actual = i;
            }
        }
        if (actual < 0) {
            return new Checked(f, Status.NOT_FOUND, "인용한 코드가 파일에 없다");
        }

        boolean changed = addedLines(f.file()).contains(actual);
        if (!changed) {
            return new Checked(f, Status.NOT_CHANGED, actual + "줄은 이번에 바뀐 줄이 아니다");
        }
        return actual == f.line()
                ? new Checked(f, Status.OK, "")
                : new Checked(f, Status.LINE_SHIFTED, "실제로는 " + actual + "줄 (" + (actual - f.line()) + "줄 차이)");
    }

    /** 모델이 diff 를 그대로 옮겨 적으면 앞에 "101 + " 나 "+" 가 붙는다 */
    private static final Pattern DIFF_PREFIX = Pattern.compile("^(\\d+\\s+)?\\+\\s?");

    /**
     * 인용한 코드에서 비교할 한 줄을 뽑는다.
     * - 여러 줄이면 첫 번째 내용 있는 줄만
     * - diff 표시(+, 줄 번호)는 뗀다
     * - 공백 차이는 무시한다
     */
    static String firstLine(String code) {
        if (code == null) return "";
        return code.lines()
                .map(l -> DIFF_PREFIX.matcher(l.strip()).replaceFirst(""))
                .map(FindingChecker::normalize)
                .filter(s -> !s.isEmpty())
                .findFirst().orElse("");
    }

    private static String normalize(String s) {
        return s.replaceAll("\\s+", " ").strip();
    }
}
```

**`CodeReviewer`에 추가: ② 형식 바꾸기**

```java
    /** ② 형식: 자유 글로 쓴 메모를 지적 목록(JSON)으로 옮긴다. 도구 없음 */
    public List<Finding> toFindings(ChatClient client, String notes) {
        Report report = client.prompt()
                .system("""
                        코드 리뷰 메모를 지적 목록으로 옮긴다.
                        - 메모에 있는 지적만 옮긴다. 새로 만들지 않는다.
                        - file: 저장소 기준 경로, line: 줄 번호, code: 그 줄의 코드를 메모에 적힌 그대로
                        - severity: HIGH / MEDIUM / LOW, category: 보안·버그·성능·가독성 중 하나
                        - message: 무엇이 문제이고 어떻게 고치면 되는지 한두 문장
                        - 지적이 없으면 빈 목록
                        """)
                .user(notes)
                .advisors(StructuredOutputValidationAdvisor.builder()
                        .outputType(Report.class)
                        .maxRepeatAttempts(2)
                        .build())
                .call()
                .entity(Report.class);
        if (report.findings() == null) return List.of();
        // 모델이 칸을 비워 두는 경우가 있어 기본값을 채운다 (정렬·합치기에서 null 이면 터진다)
        // line 이 없으면 0 → FindingChecker 가 NOT_FOUND 로 버린다 (줄 댓글을 달 곳이 없다)
        return report.findings().stream()
                .map(f -> new Finding(f.file(), f.line() == null ? 0 : f.line(), f.code(),
                        f.severity() == null ? FindingChecker.Severity.LOW : f.severity(),
                        f.category() == null ? "기타" : f.category(),
                        f.message()))
                .toList();
    }
```

> [!warning] 모델이 받는 칸(`Draft`)과 봇이 쓰는 칸(`Finding`)을 나눈 이유
> 모델은 스키마에 `"line": integer`라고 적어 줘도 **`null`을 낼 때가 있습니다.** 15-1 실습에서 실제로 났습니다. 지운 줄(`- passwordHash`)을 지적하면서 새 파일에는 그 줄이 없으니 줄 번호를 비웠습니다. `Finding.line`이 `int`면 Jackson 3가 `Cannot map null into type int`로 **리뷰 전체를 실패**시킵니다.
> 그래서 모델 출력은 `Integer line`인 `Draft`로 받고, 봇 안에서는 줄 번호가 꼭 있는 `Finding`(`int`)으로 옮깁니다. null이면 0으로 넣습니다. 0은 `FindingChecker`가 `NOT_FOUND`로 걸러 내니, 지적 하나만 빠지고 리뷰는 계속됩니다.

**`ReviewController`에 추가**

```java
    /** 실습 3: 지적 목록으로 받고, 코드로 검증 */
    @GetMapping("/report")
    public Map<String, Object> report(@RequestParam(defaultValue = "HEAD~1") String from,
                                      @RequestParam(defaultValue = "HEAD") String to,
                                      @RequestParam(defaultValue = "ollama") String model) {
        ReviewTools tools = new ReviewTools(repo, from, to);
        long start = System.currentTimeMillis();
        String notes = reviewer.investigate(client(model), tools, null);
        List<Finding> findings = reviewer.toFindings(client(model), notes);
        List<Checked> checked = new FindingChecker(tools).check(findings);
        return result(tools, start, checked, Map.of("notes", notes));
    }

    private Map<String, Object> result(ReviewTools tools, long start, List<Checked> checked, Map<String, Object> extra) {
        Map<String, Object> result = new LinkedHashMap<>();
        result.put("range", tools.range());
        result.put("ms", System.currentTimeMillis() - start);
        result.put("count", checked.stream()
                .collect(Collectors.groupingBy(c -> c.status().name(), TreeMap::new, Collectors.counting())));
        result.put("findings", checked);
        result.putAll(extra);
        return result;
    }
```

import 추가: `FindingChecker.Checked`, `FindingChecker.Finding`, `java.util.List`, `java.util.TreeMap`, `java.util.stream.Collectors`

### 3-4. 코드 읽기

| 코드 | 하는 일 | 왜 |
| --- | --- | --- |
| `Finding.code` | 지적한 줄의 코드를 **옮겨 적게** 합니다 | 줄 번호만으로는 맞는지 알 수 없습니다. 코드를 같이 받아야 실제 파일과 맞춰 볼 수 있습니다 |
| `parseAddedLines` | `diff -U0`의 `+12,3`에서 12, 13, 14줄을 모읍니다 | "이번에 바뀐 줄"을 코드로 압니다 |
| 인용 코드를 **파일 전체에서** 찾고 가장 가까운 줄 | 줄 번호가 몇 줄 틀려도 실제 위치를 찾습니다 | Ollama는 8줄 틀린 적도 있습니다 (3-6) |
| `firstLine` | 여러 줄 인용은 첫 줄만, `+`와 줄 번호 접두어는 떼고, 공백은 무시 | 모델의 인용 형식이 흔들려도 비교가 되게 (3-6의 검증기 버그 세 개) |
| `toFindings`의 "새로 만들지 않는다" | 형식을 바꾸는 단계에서 지적을 지어내지 않게 | 형식 담당은 옮겨 적기만 합니다 |
| null 기본값 채우기 | `severity`가 비면 `LOW` | 실습 4 정렬에서 `NullPointerException`을 막습니다 |

> [!important] 검증기가 확인하는 것과 못 하는 것
> 검증기는 **"그 위치에 그 코드가 있는가"** 를 확인합니다. **"그 지적이 옳은가"** 는 확인하지 못합니다. 실제 코드를 정확히 인용하고도 틀린 말을 할 수 있습니다. 3-6의 Ollama 결과가 그랬습니다.

### 3-5. 실행

```bash
curl -G "localhost:8080/review/report" \
     --data-urlencode "from=4e25fa4" \
     --data-urlencode "to=6f9255a"

curl -G "localhost:8080/review/report" \
     --data-urlencode "from=4e25fa4" \
     --data-urlencode "to=6f9255a" \
     --data-urlencode "model=gemini"
```

### 3-6. 결과 읽기

같은 범위(`4e25fa4..6f9255a`, 채점 v1 커밋)를 두 모델로 돌렸습니다. 이 커밋에는 **진짜 문제가 하나** 있습니다. 프롬프트의 "보안할 점"은 "보완할 점"의 오타입니다.

| 모델 | 시간 | 지적 수 | 진짜 문제를 찾았나 |
| --- | --- | --- | --- |
| Ollama (`gemma4:e4b`) | 5분 48초 | 5 | 놓침 |
| Gemini | 6분 52초 | 1 | 찾음. 정확한 줄(101)까지 |

**Ollama의 지적 5개**

| 지적한 줄 | 내용 (요약) | status | 실제로는 |
| --- | --- | --- | --- |
| Controller 102 `@GetMapping("/grade")` | "적절하다. 현재는 문제가 아니다" | OK | 문제가 아니라고 스스로 말함. **잡음** |
| Controller 105 `modelAnswer` 줄 | "정답을 보여 주는 게 맞는지 검토 필요" | LINE_SHIFTED (실제 113줄, 8줄 차이) | 일부러 그렇게 만든 것이라 잡음 |
| Quiz 95 `.system(""` | "프롬프트가 과부하" (HIGH) | NOT_CHANGED (72줄과 맞춰짐) | 근거 없는 의견. 검증기도 엉뚱한 줄과 맞춤 (아래) |
| Quiz 109 `maxRepeatAttempts(2)` | "무한 루프에 가까운 실패를 반복할 수 있다" | LINE_SHIFTED (실제 110줄) | **틀린 말.** 2번이면 끝납니다 |
| Quiz 104 `.user(""` | "입력값을 정리해서 넘겨라" | OK | 근거 약함 |

> [!failure] 위치는 대체로 맞는데 내용이 틀렸습니다
> 다섯 개 중 지어낸 코드는 없었습니다. 그런데 **진짜 문제는 하나도 없고**, 진짜 오타는 놓쳤습니다. `maxRepeatAttempts(2)`를 "무한 루프에 가깝다"고 한 것처럼 **틀린 말을 실제 코드에 붙인** 지적도 있습니다. 검증기는 이것을 `LINE_SHIFTED`로 통과시킵니다. 위치만 보기 때문입니다.

> [!success] Gemini: 한 개, 정확하게
> 101줄 "보안할 점"을 찾고 "나머지 변경 사항에는 이상이 없습니다"로 끝냈습니다. 억지 지적이 없었습니다. 도구 8번으로 `client()` 메서드까지 찾아가 확인한 뒤 "문제없다"고 판단했다(2-2).

**검증기도 세 번 틀렸습니다**

처음 만든 검증기는 위 결과를 이렇게 판정했습니다. 하나씩 원인을 찾아 고친 것이 3-3의 코드입니다.

| 지적 | 처음 판정 | 원인 | 고친 것 |
| --- | --- | --- | --- |
| Ollama `modelAnswer` (8줄 차이) | NOT_FOUND | 앞뒤 **3줄**까지만 찾았습니다 | 파일 **전체**에서 찾고 가장 가까운 줄을 고릅니다 |
| Ollama `.user(""` + 다음 줄들 | NOT_FOUND | 모델이 **여러 줄**을 한 덩어리로 인용했습니다 | 인용의 **첫 줄**만 비교 |
| Gemini 오타 | NOT_FOUND | 모델이 diff를 옮기며 맨 앞 **`+`까지** 적었습니다 | `+`, `101 + ` 같은 접두어를 뗍니다 |

세 번째는 13장에서 출처 검사기가 `**` 때문에 맞는 출처를 틀렸다고 한 것과 똑같은 일입니다. 이번에는 **가장 정확한 지적을 지어낸 것으로** 판정할 뻔했습니다.

> [!warning] 아직 남은 한계
> Ollama가 인용한 `.system(""`는 실제 95줄(`return client.prompt().system(`)과 글자가 다릅니다. 검증기는 대신 `.system("""`가 있는 **72줄**(출제 프롬프트)을 찾아 `NOT_CHANGED`로 판정했습니다. 인용이 짧거나 흔한 코드면 엉뚱한 줄과 맞춰질 수 있습니다.

> [!important] 이 실습의 교훈
> 1. **위치는 코드로 확인할 수 있습니다.** 줄 번호를 틀리고(LINE_SHIFTED), 범위 밖을 지적하고(NOT_CHANGED), 없는 코드를 지어내는(NOT_FOUND) 것은 코드가 잡습니다.
> 2. **내용이 옳은지는 코드로 확인할 수 없습니다.** 작은 모델은 실제 코드에 틀린 말을 붙였습니다. 리뷰 품질은 모델이 정합니다.
> 3. **검증 코드는 실제 출력으로 다듬습니다.** 머릿속으로 만든 검증기는 세 번 틀렸습니다. 모델의 실제 출력을 넣어 보며 고쳐야 합니다.

### 해 보기

> [!example] 실험 1: 검증기 단위 테스트
> `FindingChecker.firstLine`과 `parseAddedLines`는 LLM 없이 동작합니다. 위 표의 세 경우를 테스트로 만들어 봅니다.
> ```java
> @Test
> void diff_표시와_여러_줄_인용을_정리한다() {
>     assertThat(FindingChecker.firstLine("+   - feedback : 보안할 점")).isEqualTo("- feedback : 보안할 점");
>     assertThat(FindingChecker.firstLine("  101 + int a = 1;")).isEqualTo("int a = 1;");
>     assertThat(FindingChecker.firstLine(".user(\"\"\"\n  [문제] %s")).isEqualTo(".user(\"\"\"");
> }
> ```

> [!example] 실험 2: 지어낸 지적 걸러 내기
> 응답에서 `NOT_FOUND`와 `NOT_CHANGED`를 빼고 보여 주도록 바꿔 봅니다. 사람이 볼 목록이 얼마나 줄어드나요?

---

## 실습 4. 관점별 병렬 리뷰 (`/review/parallel`)

### 4-1. 완성하면

```
GET /review/parallel?from=4e25fa4&to=6f9255a&model=gemini
```

```json
{
  "range": "4e25fa4..6f9255a",
  "ms": …,
  "count": {…},
  "findings": [ … 합치고 정렬한 지적 … ],
  "perPerspective": {"보안": …, "버그": …, "가독성": …},
  "beforeMerge": …
}
```

### 4-2. 생각: 12장 병렬 리뷰를 에이전트로

12장 실습 3에서 보안, 성능, 가독성 리뷰어를 동시에 돌렸습니다. 그때 리뷰어는 **코드 조각 하나를 받아 한 번 답하는** LLM 호출이었습니다. 이번 리뷰어는 각자 **도구를 쓰는 에이전트**입니다.

```mermaid
flowchart TB
    IN(["커밋 범위"]) --> P1["보안 리뷰어<br>에이전트 + 도구"]
    IN --> P2["버그 리뷰어<br>에이전트 + 도구"]
    IN --> P3["가독성 리뷰어<br>에이전트 + 도구"]
    P1 --> T1["toFindings"]
    P2 --> T2["toFindings"]
    P3 --> T3["toFindings"]
    T1 & T2 & T3 --> M{"merge<br>코드"}
    M --> C{"FindingChecker<br>코드"}
    C --> OUT(["검증된 지적 목록"])
    style M stroke-width:3px
    style C stroke-width:3px
```

| | 12장 병렬 | 14장 병렬 |
| --- | --- | --- |
| 리뷰어 | LLM 호출 1번 | 에이전트 (도구 여러 번) |
| 입력 | 코드 조각 (문자열) | 커밋 범위. 볼 곳은 각자 정함 |
| 합치기 | **LLM**이 요약 | **코드**가 같은 줄끼리 합치고 정렬 |

> [!important] 합치기는 코드로
> 12장에서는 모으기를 LLM에게 시켰습니다. 이번에는 지적이 `file`, `line`을 가진 **구조화된 데이터**이므로 코드로 합칠 수 있습니다. 같은 파일, 같은 줄 지적은 하나로 묶고, 심각도가 높은 쪽을 남깁니다. 형식이 정해지면 LLM이 필요 없습니다. (13장 실습 4와 같은 생각)

### 4-3. 코드

**`CodeReviewer`에 추가**

```java
    /** 실습 4: 관점마다 덧붙이는 말 */
    record Perspective(String name, String focus) {}

    static final List<Perspective> PERSPECTIVES = List.of(
            new Perspective("보안", "보안 문제만 본다: 입력 검증, 경로·명령 주입, 비밀 값 노출, 외부 입력을 그대로 믿는 곳"),
            new Perspective("버그", "동작 오류만 본다: null, 경계값, 예외 처리, 동시성, 자원 해제, 잘못된 조건"),
            new Perspective("가독성", "읽기 쉬운지만 본다: 이름, 긴 메서드, 중복, 주석과 코드가 다른 곳, 오타"));

    /** 실습 4: 같은 파일·같은 줄 지적은 하나로 합치고, 심각한 것부터 정렬한다 (코드) */
    static List<Finding> merge(List<Finding> all) {
        Map<String, Finding> byLine = new LinkedHashMap<>();
        for (Finding f : all) {
            String key = f.file() + ":" + f.line();
            Finding prev = byLine.get(key);
            if (prev == null) {
                byLine.put(key, f);
            } else {
                Finding higher = f.severity().ordinal() < prev.severity().ordinal() ? f : prev;   // HIGH 가 ordinal 0
                byLine.put(key, new Finding(f.file(), f.line(), higher.code(), higher.severity(),
                        prev.category() + "+" + f.category(), prev.message() + " / " + f.message()));
            }
        }
        List<Finding> merged = new ArrayList<>(byLine.values());
        merged.sort(Comparator.comparing(Finding::severity)
                .thenComparing(Finding::file)
                .thenComparingInt(Finding::line));
        return merged;
    }
```

**`ReviewController`에 추가**

```java
    /** 실습 4: 관점별 리뷰어를 동시에 돌리고, 코드로 합친다 */
    @GetMapping("/parallel")
    public Map<String, Object> parallel(@RequestParam(defaultValue = "HEAD~1") String from,
                                        @RequestParam(defaultValue = "HEAD") String to,
                                        @RequestParam(defaultValue = "ollama") String model) {
        ReviewTools.checkRef(from);
        ReviewTools.checkRef(to);
        long start = System.currentTimeMillis();
        ChatClient client = client(model);

        Map<String, List<Finding>> byPerspective = new LinkedHashMap<>();
        Map<String, String> errors = new ConcurrentHashMap<>();      // 실패한 리뷰어 → 이유
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            Map<String, CompletableFuture<List<Finding>>> futures = new LinkedHashMap<>();
            for (Perspective p : CodeReviewer.PERSPECTIVES) {
                futures.put(p.name(), CompletableFuture.supplyAsync(() -> {
                    ReviewTools own = new ReviewTools(repo, from, to);   // 리뷰어마다 따로
                    String notes = reviewer.investigate(client, own, p.focus());
                    return reviewer.toFindings(client, notes);
                }, executor).exceptionally(e -> {
                    // 리뷰어 하나가 실패해도(예: 429 한도 초과) 나머지 결과는 살린다
                    log.warn("[review] {} 리뷰어 실패: {}", p.name(), e.getMessage());
                    errors.put(p.name(), rootMessage(e));
                    return List.of();
                }));
            }
            futures.forEach((name, f) -> byPerspective.put(name, f.join()));
        }

        List<Finding> all = new ArrayList<>();
        byPerspective.values().forEach(all::addAll);
        List<Finding> merged = CodeReviewer.merge(all);

        ReviewTools tools = new ReviewTools(repo, from, to);
        List<Checked> checked = new FindingChecker(tools).check(merged);

        Map<String, Object> extra = new LinkedHashMap<>();
        extra.put("perPerspective", byPerspective.entrySet().stream()
                .collect(Collectors.toMap(Map.Entry::getKey, e -> e.getValue().size(),
                        (a, b) -> a, LinkedHashMap::new)));
        extra.put("beforeMerge", all.size());
        if (!errors.isEmpty()) extra.put("errors", errors);
        return result(tools, start, checked, extra);
    }

    /** 예외 사슬의 맨 안쪽 메시지 첫 줄 (CompletionException 이 감싸고 있다) */
    private static String rootMessage(Throwable e) {
        Throwable t = e;
        while (t.getCause() != null) t = t.getCause();
        String msg = String.valueOf(t.getMessage());
        return t.getClass().getSimpleName() + ": " + msg.lines().findFirst().orElse("");
    }
```

import 추가: `CodeReviewer.Perspective`, `java.util.ArrayList`, `java.util.concurrent.CompletableFuture`, `java.util.concurrent.ConcurrentHashMap`, `java.util.concurrent.ExecutorService`, `java.util.concurrent.Executors`

### 4-4. 코드 읽기

| 코드 | 하는 일 |
| --- | --- |
| `SYSTEM + "\n- 이번에는 " + focus` | 공통 규칙은 그대로, 관점 한 줄만 덧붙입니다 |
| `new ReviewTools(...)`를 리뷰어마다 | 세 에이전트가 동시에 돌아갑니다. `viewed`를 나눠 쓰면 섞입니다 |
| `newVirtualThreadPerTaskExecutor()` | 12장과 같습니다. 리뷰어마다 가상 스레드 하나 |
| `merge`의 key `file:line` | 같은 줄을 두 관점이 지적하면 하나로. 분류는 `보안+버그`처럼 이어 붙입니다 |
| `Severity` 순서 `HIGH, MEDIUM, LOW` | enum 선언 순서가 정렬 순서입니다. `ordinal()`이 작을수록 심각 |
| `checkRef`를 먼저 | 스레드를 띄우기 전에 잘못된 커밋 이름을 거절합니다 |
| `.exceptionally(...)` | 리뷰어 하나가 예외로 끝나면 빈 목록을 돌려주고 이유를 `errors`에 적습니다. **이게 없으면 `join()`이 예외를 다시 던져서 나머지 리뷰어 결과까지 모두 버립니다** (4-6) |
| `rootMessage` | `CompletionException` → `RuntimeException` → `ClientException`처럼 감싼 예외의 맨 안쪽 이유를 꺼냅니다 |
| 검증은 합친 **뒤에** 한 번 | 리뷰어마다 하지 않아도 됩니다 |

> [!warning] 합치기의 한계
> 같은 문제를 두 리뷰어가 **다른 줄**(예: 101줄과 102줄)로 지적하면 따로 남습니다. 줄 번호가 정확해야 합치기도 잘 됩니다. 실습 1에서 줄 번호를 코드가 붙여 준 이유가 여기서도 나옵니다.

### 4-5. 실행

```bash
curl -G "localhost:8080/review/parallel" \
     --data-urlencode "from=4e25fa4" \
     --data-urlencode "to=6f9255a" \
     --data-urlencode "model=gemini"
```

> [!warning] Ollama의 병렬 처리는 설정에 따라 다릅니다
> 12장 4-4에서는 로컬 Ollama가 요청을 사실상 차례로 처리해서 병렬이 빨라지지 않았습니다. 이 장의 측정(4-6)에서는 리뷰어 셋이 5분 3초에 끝났습니다. Ollama의 동시 처리 설정(`OLLAMA_NUM_PARALLEL`)과 모델 크기에 따라 결과가 다르므로 직접 재 봅니다. ("해 보기" 실험 3)

> [!danger] Gemini 무료 등급은 하루 20번입니다
> 에이전트 리뷰는 **도구를 부를 때마다 모델을 한 번 더 부릅니다.** 요청 수를 세어 보면 이렇습니다.
>
> | 작업 | 모델 요청 수 |
> | --- | --- |
> | `/review` 한 번 (도구 8번) | 9번 (도구 8 + 마지막 답 1) |
> | `/review/report` 한 번 | 약 10번 (위 + 형식 바꾸기 1) |
> | `/review/parallel` 한 번 | 약 30번 (리뷰어 3 × 10) |
>
> `/review/report`를 Gemini로 두 번 돌리면 하루 한도가 끝나고, `/review/parallel`은 **한 번도 끝까지 못 갑니다.** Gemini로 병렬 리뷰를 하려면 유료 등급이 필요합니다. 무료로는 Ollama로 돌리거나, 실습 4 실험 2처럼 **한 관점만** Gemini로 돌립니다.

### 4-6. 결과 읽기

같은 범위(`4e25fa4..6f9255a`)로 두 번 돌렸습니다.

**① Gemini: 한도 초과로 실패**

> [!failure] 500 Internal Server Error
> ```
> ClientException: 429 . You exceeded your current quota …
> Quota exceeded for metric: generate_content_free_tier_requests, limit: 20, model: gemini-3.6-flash
> ```
> 3-6에서 Gemini로 `/review/report`를 돌린 뒤라 남은 요청이 적었습니다. 리뷰어 셋이 동시에 요청하자 하루 한도 20번을 넘었습니다.
> 더 큰 문제는 **다른 리뷰어의 결과까지 사라진 것**입니다. 처음 코드에는 `exceptionally`가 없었습니다. 실패한 리뷰어의 예외가 `join()`에서 다시 던져져 요청 전체가 500으로 끝났습니다. 그래서 4-3 코드에 `exceptionally`와 `errors`를 넣었습니다.

**② Ollama: 5분 3초, 지적 4개**

> [!success] 응답 요약
> ```json
> "count": {"OK": 4},
> "perPerspective": {"보안": 0, "버그": 2, "가독성": 2},
> "beforeMerge": 4
> ```

로그를 보면 세 리뷰어가 **똑같이** 움직였습니다. 셋 다 `listChangedFiles` → `readDiff` 두 번으로 끝났고, `readFile`이나 `searchCode`는 한 번도 쓰지 않았습니다.

```
[agent] =========== 루프 시작 ==========   ← 셋이 동시에 시작
[agent] =========== 루프 시작 ==========
[agent] =========== 루프 시작 ==========
[agent] 행동 → listChangedFiles({})        ← ×3
[agent] 행동 → readDiff({"file":"…/WikiController.java"})   ← ×3
[agent] 행동 → readDiff({"file":"…/WikiQuiz.java"})         ← ×3
[agent] ===== 루프 끝 =====                 ← ×3
```

| 관점 | 지적한 줄 | 내용 | status | 실제로는 |
| --- | --- | --- | --- | --- |
| 버그 (HIGH) | Controller 109 `q.question()` | `quiz.get(id)`가 null이면 NPE | OK | **틀림.** 바로 앞 `quiz.grade()`가 없는 id면 먼저 예외를 던집니다. diff에 그 줄(93)이 있었는데 연결하지 못했습니다 |
| 버그 (HIGH) | Controller 113 `q.answer()` | 위와 같은 지적 | OK | 위와 같습니다. **같은 문제가 두 줄로 나뉘어** 합쳐지지 않았습니다 |
| 가독성 (MEDIUM) | Quiz 96 프롬프트 | 긴 프롬프트를 설정 파일로 빼라 | OK | 의견. 학습 코드에서는 과합니다 |
| 가독성 (LOW) | Quiz 23 `/** 채점 결과 (첫 번째 버전) */` | 주석에 버전을 쓰지 마라 | OK | 사소한 의견 |
| 보안 | - | 없음 | - | **맞습니다.** 이 커밋에 보안 문제는 없습니다 |

> [!failure] 관점을 나눠도 진짜 오타는 못 찾았습니다
> 가독성 리뷰어에게 "오타"를 보라고 **직접 적어 줬는데도** "보안할 점"을 놓쳤습니다. 대신 HIGH 두 개를 냈는데 둘 다 틀렸습니다. `readFile`로 `grade()`를 확인했다면 피할 수 있는 지적이었습니다.

> [!success] 잘된 것
> - 지적 4개가 **모두 OK.** 위치를 지어낸 것은 없습니다. 실습 1에서 diff에 줄 번호를 붙인 효과다(3-6의 단일 리뷰는 5개 중 2개가 줄 번호를 틀렸습니다).
> - 보안 리뷰어는 문제가 없을 때 **억지로 만들지 않았습니다.**

> [!note] 시간
> 리뷰어 셋을 돌렸는데 5분 3초로, 3-6의 단일 리뷰(5분 48초)보다 짧았습니다. 다만 이번 리뷰어들은 도구를 3번씩만 불렀고, 단일 리뷰는 몇 번 불렀는지 기록하지 못했습니다. 일한 양이 달라서 이 숫자만으로 "Ollama도 병렬이 빠르다"고 말할 수는 없습니다. ("해 보기" 실험 3)

> [!important] 이 실습의 교훈
> 1. **병렬 + 원격 API = 요청 수 폭발.** 에이전트 셋이면 요청이 수십 번입니다. 무료 한도로는 돌릴 수 없습니다.
> 2. **병렬 작업은 하나씩 실패를 받아 둡니다.** 하나의 실패가 나머지를 버리게 하지 않습니다.
> 3. **관점을 나눈다고 품질이 오르지는 않습니다.** 작은 모델은 관점을 줘도 같은 방식으로 훑고 끝냈습니다. 품질을 올리는 것은 여전히 모델입니다.
> 4. **줄 단위 합치기는 같은 문제가 여러 줄에 걸치면 못 합칩니다.** 109줄과 113줄이 같은 지적인데 둘로 남았습니다.

### 해 보기

> [!example] 실험 1: 관점 하나 vs 셋
> 같은 범위를 `/review/report`(관점 없음)와 `/review/parallel`(관점 셋)로 돌려 봅니다. 지적 수, 진짜 문제 수, 시간을 비교합니다. 관점을 나누면 놓치던 것을 찾나요, 잡음만 늘어나나요?

> [!example] 실험 2: 관점별로 모델 나누기
> 보안 리뷰어만 Gemini, 나머지는 Ollama로 돌려 봅니다. 12장 라우팅처럼 **중요한 판단에만 큰 모델**을 쓰는 방법입니다. Gemini 요청이 10번 안팎으로 줄어 무료 한도 안에 들어옵니다.

> [!example] 실험 3: Ollama는 정말 동시에 처리하나
> `parallel`에 `false` 옵션을 넣어 리뷰어를 차례로 돌리는 경우와 시간을 비교해 보자(12장 실습 3처럼). 로그의 `[agent] 루프 시작` 세 줄이 동시에 찍히는지, 도구 호출이 섞여 나오는지도 봅니다. Ollama의 `OLLAMA_NUM_PARALLEL` 설정에 따라 결과가 달라집니다.

> [!example] 실험 4: 같은 문제 합치기
> 109줄과 113줄처럼 같은 문제가 여러 줄로 나뉘면 `merge`가 못 합칩니다. key를 `file + message 앞 20자`로 바꾸면 어떻게 되나요? 반대로 엉뚱한 것이 합쳐지지는 않나요?

---

## 전체 그림

```mermaid
flowchart TB
    subgraph AG["에이전트: 모델이 무엇을 볼지 정함"]
        INV["investigate<br>목록 · diff · 파일 · 검색"]
    end
    subgraph WF["워크플로: 코드가 순서를 정함"]
        FMT["toFindings<br>메모 → JSON"]
        PAR["parallel<br>관점 셋 동시에"]
    end
    subgraph CODE["코드: LLM 0번"]
        SAFE["ReviewTools 안전장치<br>checkRef · blockReason · 셸 없이 실행"]
        LN["줄 번호 붙이기"]
        MG["merge"]
        CK["FindingChecker"]
    end
    INV --> FMT --> CK
    PAR --> INV
    PAR --> MG --> CK
    INV -.-> SAFE & LN
```

| 일 | 누가 | 왜 |
| --- | --- | --- |
| 어디를 열어 볼지 | 에이전트 | 변경마다 다릅니다 |
| 메모를 JSON으로 | LLM 한 번 (워크플로) | 순서가 고정 |
| git 실행, 경로와 비밀 차단 | **코드** | 지켜야 하는 규칙 |
| 줄 번호 계산 | **코드** | 모델은 세다가 틀립니다 |
| 위치 검증, 합치기, 정렬 | **코드** | 규칙이 분명합니다 |
| 지적이 옳은지 | 모델 (그리고 사람) | 코드로 못 합니다 |

---

## 정리

- 리뷰 도구는 **사람이 PR을 보는 순서**대로: 바뀐 파일 → diff → 앞뒤 맥락 → 다른 곳에서 쓰는지.
- **모델이 정할 필요 없는 값**(리뷰 범위)은 도구 인자가 아니라 생성자로 받습니다.
- 외부 명령은 **셸 없이 인자 목록으로** 실행합니다. 사용자 값은 허용 글자로 검사하고, `-`로 시작하는 값을 막습니다.
- 비밀 파일은 **도구에서 못 읽게** 합니다. 도구 결과는 모델(외부 서버)로 갑니다.
- **계산은 코드가** 합니다. diff에 줄 번호를 붙여 주면 모델은 옮겨 적기만 합니다.
- 지적에 **코드를 인용하게** 하면 위치를 코드로 검증할 수 있습니다. 하지만 **내용이 옳은지는 검증하지 못합니다.**
- 검증 코드도 틀립니다. **실제 모델 출력**으로 다듬습니다.

---

## 자주 하는 실수

> [!failure] 메서드 이름과 도구 설명 속 이름이 다릅니다
> 메서드를 `listChangeFiles`로 만들고 `readDiff` 설명에는 "listChangedFiles 결과"라고 적으면, 모델은 설명을 믿고 없는 `listChangedFiles`를 부릅니다. 결과는 13장에서 본 `No ToolCallback found for tool name`. **도구 이름 = 메서드 이름**이니, 설명에 다른 도구 이름을 적을 때는 철자까지 맞춥니다.

> [!failure] 명령을 문자열로 이어 붙여 셸에 넘깁니다
> `sh -c "git diff " + range`는 `range`에 `; 다른 명령`을 넣을 수 있습니다. `ProcessBuilder`에 인자를 **하나씩** 넘깁니다.

> [!failure] 값이 `-`로 시작하는지 확인하지 않습니다
> 셸이 없어도 `--output=파일` 같은 **옵션**은 git이 받아들입니다. 커밋 이름은 허용 글자로 검사하고, 검색어는 `-e` 뒤에 둡니다.

> [!failure] 리뷰 도구가 아무 파일이나 읽습니다
> `application-local.yaml`에 API 키가 있습니다. 도구 결과는 모델에게, 원격 모델이면 외부 서버로 갑니다.

> [!failure] 작업 폴더의 파일을 읽습니다
> 옛 커밋을 리뷰하는데 지금 파일을 읽으면 줄 번호가 diff와 어긋납니다. `git show 커밋:파일`로 **리뷰하는 버전**을 읽습니다.

> [!failure] 모델에게 줄 번호를 세게 합니다
> `@@` 헤더를 보고 세는 건 자주 틀립니다. 도구가 번호를 붙여 줍니다.

> [!failure] 지적에 코드 인용을 받지 않습니다
> 줄 번호만 있으면 맞는지 확인할 방법이 없습니다.

> [!failure] 검증기를 머릿속으로만 만듭니다
> 이 장의 검증기는 실제 출력 앞에서 세 번 틀렸습니다. 가장 정확한 지적(Gemini 오타)을 지어낸 것으로 판정할 뻔했습니다.

> [!failure] 위치가 맞으면 지적도 맞다고 믿습니다
> Ollama는 실제 코드를 정확히 인용하고 "2번 재시도가 무한 루프에 가깝다"는 틀린 말을 했습니다.

> [!failure] 병렬 작업 하나의 실패가 전체를 무너뜨립니다
> `CompletableFuture.join()`은 작업이 예외로 끝나면 그 예외를 다시 던집니다. 리뷰어 하나가 429를 받으면 다른 리뷰어가 끝낸 결과까지 버리고 500이 납니다. `exceptionally`로 작업마다 실패를 받아 둡니다.

> [!failure] 에이전트의 요청 수를 세지 않습니다
> 도구 8번 = 모델 요청 9번입니다. 병렬로 셋이면 30번 가까이 됩니다. 무료 한도(하루 20번)는 금방 끝납니다.

---

## 확인 문제

> [!question]- 1. 리뷰 범위(`from`, `to`)를 도구 인자가 아니라 생성자로 받은 이유는?
> 모델이 정할 필요가 없는 값이기 때문입니다. 인자로 주면 모델이 범위를 바꾸거나 잘못 적을 수 있습니다. 생성자로 고정하면 모델은 정해진 범위 안에서만 볼 수 있습니다.

> [!question]- 2. `ProcessBuilder`에 인자를 따로 넘기는 것만으로 막을 수 있는 것과 없는 것은?
> 막을 수 있는 것: 명령 주입. 셸을 거치지 않으므로 `;`, `&&`, `|`가 그냥 글자로 git에 넘어갑니다. 막을 수 없는 것: 옵션 주입. `--output=x`처럼 `-`로 시작하는 값은 git이 옵션으로 읽습니다. 그래서 `checkRef()`로 `-`로 시작하는 값을 거절하고, 검색어는 `-e` 뒤에 둡니다.

> [!question]- 3. 리뷰 도구가 `application-local.yaml`을 읽으면 무엇이 문제인가요?
> 이 파일에는 Gemini API 키가 있습니다. 도구가 돌려준 글은 그대로 모델의 입력이 되고, Gemini라면 외부 서버로 전송됩니다. 비밀이 밖으로 나갑니다.

> [!question]- 4. `readDiff`가 diff 각 줄 앞에 줄 번호를 붙여 주는 이유는?
> 원래 diff에는 `@@ -82,6 +87,32 @@` 헤더만 있어서 각 줄의 번호를 세어야 합니다. 모델은 이 계산을 자주 틀립니다. 코드가 세서 보여 주면 모델은 옮겨 적기만 하면 되고, 실습 3 검증과 실습 4 합치기도 정확해집니다.

> [!question]- 5. 조사(에이전트)와 형식 바꾸기(JSON)를 나눈 이유는?
> 도구를 여러 번 부르는 긴 대화 끝에 JSON 형식까지 지키라고 하면 작은 모델은 둘 중 하나를 놓칩니다. 조사는 자유 글로 하고, 짧은 별도 호출이 형식만 맡게 하면 각자 한 가지 일만 합니다. 12장 체인과 같습니다.

> [!question]- 6. `FindingChecker`의 네 가지 status를 설명하라.
> OK: 바뀐 줄이고 인용한 코드가 그 줄에 있습니다. LINE_SHIFTED: 인용한 코드가 바뀐 줄에 있지만 줄 번호가 틀렸습니다. NOT_CHANGED: 실제 코드지만 이번에 바뀐 줄(또는 파일)이 아닙니다. NOT_FOUND: 파일이나 인용한 코드가 없다(지어낸 지적).

> [!question]- 7. 처음 검증기가 Gemini의 정확한 오타 지적을 NOT_FOUND로 판정한 이유는?
> Gemini가 코드를 인용하면서 diff 표시인 맨 앞 `+`까지 옮겨 적었습니다. 실제 파일에는 `+`가 없으므로 글자가 달랐습니다. `+`와 줄 번호 접두어를 떼고 비교하게 고쳤습니다. 13장 출처 검사기의 `**` 문제와 같습니다.

> [!question]- 8. 검증기로 확인할 수 없는 것은? 이 장에서 실제로 그런 예는?
> 지적의 **내용이 옳은지**는 확인할 수 없습니다. 위치만 확인합니다. Ollama는 `maxRepeatAttempts(2)` 줄을 정확히 인용하고 "무한 루프에 가까운 실패를 반복할 수 있다"는 틀린 말을 했습니다. 검증기는 위치가 맞으므로 통과시켰습니다.

> [!question]- 9. 실습 4에서 리뷰어 결과를 합치는 일을 LLM이 아니라 코드로 한 이유는?
> 지적이 `file`, `line`이 있는 구조화된 데이터라서 "같은 줄이면 합치고, 심각도 순으로 정렬"이라는 규칙을 코드로 쓸 수 있습니다. 규칙이 분명한 일은 코드가 빠르고, 공짜이고, 틀리지 않습니다.

> [!question]- 10. Gemini 무료 등급으로 `/review/parallel`을 돌리면 왜 실패하나요? 실패했을 때 처음 코드는 어떻게 됐나요?
> 에이전트는 도구를 부를 때마다 모델을 다시 부릅니다. 리뷰어 하나가 10번 안팎, 셋이면 30번 가까이 요청해서 하루 한도 20번을 넘는다(429). 처음 코드는 `join()`이 실패한 리뷰어의 예외를 다시 던져서, 끝난 리뷰어의 결과까지 버리고 500으로 끝났습니다. `exceptionally`로 리뷰어마다 실패를 받아 두게 고쳤습니다.

---

## 실습 체크리스트

- [ ] 실습 1 `ReviewTools`
  - [ ] `/review/tools`로 바뀐 파일 목록과 diff(줄 번호 포함) 확인
  - [ ] 공격 넣어 보기: `from=--output=x`, `file=../../…`, `file=…application-local.yaml`
- [ ] 실습 2 `/review`
  - [ ] 로그에서 도구 호출 순서 읽기
  - [ ] Ollama와 Gemini로 같은 범위 리뷰, 2-6 표 채우기
- [ ] 실습 3 `/review/report`
  - [ ] status 네 가지가 각각 나오는 경우 확인
  - [ ] `firstLine`, `parseAddedLines` 단위 테스트
- [ ] 실습 4 `/review/parallel`
  - [ ] 관점별 지적 수와 합친 뒤 수 비교
  - [ ] Ollama와 Gemini 시간 비교

---

## 내가 부딪힌 것

> [!bug] 문서를 만들며 겪은 문제 (2026-11-19)
> - **mcp-server가 안 뜸.** 8081을 다른 프로그램이 쓰고 있었습니다. 13장처럼 8091로 띄웠습니다.
> - **검증기가 바뀌지 않은 줄을 통과시킴.** 처음에는 "근처 줄에서 찾았으면 LINE_SHIFTED"로 끝냈습니다. 찾은 줄이 바뀐 줄인지 다시 확인하게 고쳤습니다.
> - **검증기의 오탐 세 개.** 3줄 범위, 여러 줄 인용, `+` 접두어. (3-6)
> - **Ollama 리뷰는 위치는 맞고 내용이 틀림.** 진짜 오타를 놓치고 잡음 지적 5개. (3-6)
> - **Gemini 병렬 리뷰가 500으로 끝남.** 원인은 `429 … Generate content requests per day limit exceeded on Free Tier … limit: 20`. 그 전에 `/review/report`를 Gemini로 한 번 돌린 데다 리뷰어 셋이 동시에 요청해서 하루 한도를 넘었습니다. 게다가 리뷰어 하나의 실패가 `join()`을 타고 올라와 **다른 리뷰어 결과까지 버렸습니다.** `exceptionally`로 리뷰어별 실패를 받아 `errors`에 담게 고쳤습니다. (4-3)

> [!todo] 실습하며 겪은 문제
> (실습하면서 채우기)

---

## 다음 단계

```mermaid
flowchart LR
    C13["13 위키 학습 도우미"] --> C14["14 코드 리뷰<br>지금 여기"]
    C14 --> C15["15 GitLab MR 봇"]
    C15 --> C16["16 리서치"]
    style C14 stroke-width:3px
```

이 리뷰어를 더 키우려면:

- **두 번째 의견**: `NOT_FOUND`가 나온 지적을 모델에게 돌려주며 "그 코드가 없다. 다시 확인해라"라고 시킵니다. 12장 평가-개선입니다.
- **테스트 실행 도구**: `./gradlew test`를 실행하는 도구를 주면 "이 변경으로 테스트가 깨지나"까지 볼 수 있습니다. 명령 실행 도구는 이 장의 안전장치가 더 중요해집니다.

15장 **GitLab MR 리뷰 봇**에서는 이 리뷰어를 실제로 씁니다. 사람이 커밋 범위를 넣는 대신 **GitLab에 MR을 올리면 웹훅으로 리뷰가 시작되고, 결과가 MR 댓글로 달립니다.** 이 장 코드는 한 줄도 안 바꾸고 그대로 씁니다.

다음: [[Spring AI 15 GitLab MR 리뷰 봇]]

---

이전: [[Spring AI 13 위키 학습 도우미]] | 목차: [[Spring AI 학습 로드맵]]
