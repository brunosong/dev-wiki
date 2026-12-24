# Spring AI 17-3 병렬 조사와 보고서

> [[Spring AI 17 리서치 에이전트]]의 **실습 5**: 인용 검사, 보고서 작성, 조사원 병렬 실행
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
    class R now
```

노란 칸이 이 문서에서 만드는 부분입니다.

이 문서의 흐름을 그림으로 보려면:
- `/research/run` 전체 → [[Spring AI 17 리서치 에이전트#1-1. 전체 흐름, /research/run 한 번에 일어나는 일|개요 1-1]]
- 보고서 쓰기와 인용 검사 → [[Spring AI 17 리서치 에이전트#1-6. 보고서 쓰기와 검사|개요 1-6]]
- 실제 실행 결과 읽는 법 → [[Spring AI 17 리서치 에이전트#1-2. 실제로 한 번 따라가 보기|개요 1-2]]

---

## 7. 실습 5 전체: 병렬 조사 + 보고서 + 인용 검사

### 7-0. 인용이 뭔가: 예시 데이터 하나로 처음부터 끝까지

#### 한 줄 정의

**인용(citation)** = 보고서의 문장 끝에 "이 말은 몇 번 자료에서 가져왔다"는 **번호표**를 붙이는 것입니다.

```
1.0은 2004년 3월에 나왔다[2].
                         └── 인용. "참고 자료 2번에 이 내용이 있다"는 뜻
```

**인용한다** = 문장을 쓸 때 그 근거가 된 자료의 번호를 문장 뒤에 다는 일입니다. 이미 많이 본 모양입니다.

| 어디서 봤나 | 생김새 | 번호를 누르면 |
|---|---|---|
| 위키백과 | `...출시되었다.[3]` | 맨 아래 "각주 3"으로 갑니다 |
| 논문 | `...보고되었다 [12].` | 끝의 참고문헌 12번 |
| Perplexity 같은 AI 검색 | `...7일이다 [1]` | 그 답을 만든 웹 페이지 |
| **이 장의 보고서** | `...나왔다[2].` | 보고서 끝 `## 참고 자료` 2번 URL |

#### 왜 필요한가: 인용 없는 답과 비교

같은 질문에 모델이 이렇게 답했다고 해 봅니다.

| 인용 없는 답                    | 인용 있는 답                         |
| -------------------------- | ------------------------------- |
| Spring 1.0은 2004년 3월에 나왔다. | Spring 1.0은 2004년 3월에 나왔다[2].   |
| 믿을지 말지 **모델을 믿는 수밖에** 없습니다   | 참고 자료 2번을 열어 **직접 확인**할 수 있습니다    |
| 모델이 원래 알던 것인지, 지어낸 것인지 모릅니다 | 번호가 없거나 이상하면 **수상하다는 게 드러납니다**   |
| 코드로 검사할 방법이 없습니다             | `[2]`는 글자 패턴이라 **정규식으로 셀 수 있습니다** |

리서치 에이전트는 "웹에서 찾아 와서 정리해 주는" 프로그램입니다. 찾아 온 곳을 밝히지 않으면, 웹에서 찾아 온 내용과 모델이 기억으로 대충 쓴 내용을 구별할 수 없습니다. **인용은 "찾아 왔다"는 증거**입니다.

#### 용어 네 개 구분하기

헷갈리기 쉬운 말 네 개입니다. 아래 예시에서 계속 나옵니다.

| 말 | 무엇 | 예시 |
|---|---|---|
| **출처** (source) | 조사원이 실제로 읽은 웹 페이지 하나 | `https://en.wikipedia.org/wiki/Spring_Framework` |
| **노트** (finding) | 조사원이 그 페이지에서 뽑은 사실 한 줄 + URL | `{claim: "첫 버전은 Rod Johnson이 썼다", url: 위키백과}` |
| **인용** (citation) | 보고서 문장 끝의 `[번호]` | `...썼다[1].` |
| **참고 자료** (references) | 번호 ↔ 출처를 이어 주는 보고서 끝 목록 | `1. [Spring Framework - Wikipedia](https://...)` |

`[1]`이라는 번호 하나로 **보고서 문장 → 참고 자료 1번 → 출처 페이지**가 이어집니다.

#### 그림으로 보기

```mermaid
flowchart TD
    K["조사원들의 노트<br><small>사실 + URL</small>"] --> N["① 번호 붙이기<br><small>같은 URL = 같은 번호</small>"]
    N --> NT["번호 붙은 노트<br><small>- 첫 버전은 Rod Johnson이 썼다 [1]</small>"]
    NT --> M["② 보고서 쓰기<br><small>모델은 번호만 보고 [번호]를 단다</small>"]
    M --> B["보고서 본문<br><small>...썼다[1]. ...나왔다[2].</small>"]
    B --> C["③ 인용 검사<br><small>CitationChecker</small>"]
    B --> R["④ 참고 자료 붙이기<br><small>1. 위키백과 URL / 2. spring.io URL</small>"]
    C --> OUT(["응답: citations + report"])
    R --> OUT

    classDef model fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    class M model
    class N,C,R code
```

모델이 하는 일은 ② 하나뿐입니다. 번호 매기기, 검사, 참고 자료 목록은 모두 코드가 합니다.

#### 예시 데이터로 따라가기

질문은 `Spring Framework는 누가, 언제 만들었나?`이고, 조사원 두 명이 아래 노트를 가져왔다고 해 봅니다. (설명용으로 만든 데이터입니다)

**0단계: 조사원들이 가져온 노트** (`ResearchWorker.Result.kept()`)

| 조사원 | 소주제 | 사실 (claim) | URL |
|---|---|---|---|
| A | Spring 창시자 | 첫 버전은 Rod Johnson이 썼다 | `en.wikipedia.org/wiki/Spring_Framework` |
| A | Spring 창시자 | 2002년 10월 책 출판과 함께 코드가 처음 공개되었다 | `en.wikipedia.org/wiki/Spring_Framework` |
| B | 출시 연혁 | 2003년 6월 Apache 2.0 라이선스로 처음 배포되었다 | `en.wikipedia.org/wiki/Spring_Framework` |
| B | 출시 연혁 | 1.0은 2004년 3월에 나왔다 | `spring.io/projects/spring-framework` |
| B | 출시 연혁 | Spring 6.0은 Java 17 이상이 필요하다 | `docs.spring.io/spring-framework/reference` |

**1단계: 코드가 출처에 번호를 붙입니다** (`ReportWriter.write()` ①)

처음 나온 URL 순서대로 번호를 줍니다. 조사원 B가 읽은 위키백과도 A가 이미 읽었으니 **같은 1번**입니다.

| 번호 | 출처 URL | 이 번호를 단 노트 (`claimsBySource`) |
|---|---|---|
| 1 | `en.wikipedia.org/wiki/Spring_Framework` | Rod Johnson이 썼다 / 2002년 10월 공개 / 2003년 6월 배포 |
| 2 | `spring.io/projects/spring-framework` | 1.0은 2004년 3월 |
| 3 | `docs.spring.io/spring-framework/reference` | 6.0은 Java 17 이상 |

**2단계: 모델에게 가는 노트** (URL은 빠지고 번호만 갑니다)

```
질문: Spring Framework는 누가, 언제 만들었나?

조사 노트:
### Spring 창시자
- 첫 버전은 Rod Johnson이 썼다 [1]
- 2002년 10월 책 출판과 함께 코드가 처음 공개되었다 [1]
### 출시 연혁
- 2003년 6월 Apache 2.0 라이선스로 처음 배포되었다 [1]
- 1.0은 2004년 3월에 나왔다 [2]
- Spring 6.0은 Java 17 이상이 필요하다 [3]
```

시스템 프롬프트가 "문장마다 근거가 된 노트의 번호를 붙여라, 새 번호를 만들지 마라"라고 시킵니다. **모델이 하는 "인용"이란, 쓴 문장의 근거가 된 노트 줄 끝의 번호를 그대로 옮겨 다는 일**입니다.

**3단계: 모델이 쓴 보고서** (잘 쓴 경우)

```markdown
# Spring Framework는 누가, 언제 만들었나
한 줄 요약: Rod Johnson이 만들었고, 2002년에 처음 공개되어 2004년에 1.0이 나왔다[1][2].
## 누가 만들었나
Spring Framework의 첫 버전은 Rod Johnson이 썼다[1].
## 언제 나왔나
2002년 10월 책 출판과 함께 코드가 처음 공개되었다[1]. 2003년 6월 Apache 2.0 라이선스로 배포되었고[1], 1.0은 2004년 3월에 나왔다[2].
## 한계
노트에는 Rod Johnson 말고 초기에 함께 만든 사람이 누구인지 나와 있지 않다.
```

한 줄 요약은 노트 두 개(1번, 2번)를 합친 문장이라 `[1][2]`로 둘 다 달았습니다.

**4단계: `CitationChecker.check(보고서, 3)`이 한 줄씩 봅니다**

| 줄 | ① 검사하나요? | ② 꺼낸 번호 | ③ 판정 |
|---|---|---|---|
| `# Spring Framework는...` | 제목 줄이라 뺌 | | |
| `한 줄 요약: ...나왔다[1][2].` | 봅니다 | 1, 2 | 둘 다 1~3 안 → `used` |
| `## 누가 만들었나` | 제목 줄이라 뺌 | | |
| `...Rod Johnson이 썼다[1].` | 봅니다 | 1 | `used` |
| `## 언제 나왔나` | 제목 줄이라 뺌 | | |
| `2002년 10월...[1]. 2003년...[1], 1.0은...[2].` | 봅니다 | 1, 1, 2 | `used` |
| `## 한계` | 제목 줄. 여기부터 한계 절 | | |
| `노트에는 ...나와 있지 않다.` | 한계 절이라 뺌 | | |
| (끝) | | | ④ 1~3 중 안 나온 번호: **3** → `unused` |

실습 코드에 넣어 실제로 돌린 결과입니다.

```
Result[invalid=[], uncited=[], unused=[3]]   ok() = true
```

`unused=[3]`은 "Java 17" 노트가 질문(누가, 언제)과 상관없어서 안 쓴 것입니다. 정보일 뿐이라 `ok()`는 `true`입니다.

**5단계: 코드가 참고 자료를 붙입니다** (`ReportWriter.write()` ③)

```markdown
...보고서 본문...

## 참고 자료
1. [Spring Framework - Wikipedia](https://en.wikipedia.org/wiki/Spring_Framework)
2. [Spring Framework](https://spring.io/projects/spring-framework)
3. [Spring Framework Documentation](https://docs.spring.io/spring-framework/reference)
```

읽는 사람은 `...나왔다[2].`를 보고 참고 자료 2번 링크를 열어 확인합니다. **인용이 하는 일은 이게 전부입니다.**

#### 잘못 쓴 보고서는 어떻게 걸리나

모델이 이렇게 썼다고 해 봅니다. 노트도 출처 3개도 위와 같습니다.

```markdown
# Spring Framework는 누가, 언제 만들었나
Spring Framework는 Rod Johnson이 만들었다[1].
Rod Johnson은 SpringSource라는 회사를 세웠다[4].
지금은 자바 백엔드에서 가장 많이 쓰는 프레임워크다.
1.0은 2004년 3월에 나왔다[2]. 이후 VMware에 인수되었다.
## 한계
노트에는 초기에 함께 만든 사람이 나와 있지 않다.
```

| 줄 | 꺼낸 번호 | 판정 | 무슨 일이 일어났나 |
|---|---|---|---|
| `...만들었다[1].` | 1 | `used` | 정상 |
| `...SpringSource라는 회사를 세웠다[4].` | 4 | **`invalid`** | 출처는 3개뿐인데 4번을 댔습니다. 노트에 없는 말을 쓰고 **번호까지 지어냈습니다** |
| `지금은 ...가장 많이 쓰는 프레임워크다.` | 없음 | **`uncited`** | 모델이 원래 알던 지식(또는 짐작)을 덧붙였을 수 있습니다 |
| `1.0은...[2]. 이후 VMware에 인수되었다.` | 2 | `used` | 주의: 뒤 문장은 노트에 없는데 **통과합니다** (아래 "꼭 알고 가기" 참고) |
| (끝) | | `unused` = 3 | |

돌린 결과:

```
Result[invalid=[4], uncited=[지금은 자바 백엔드에서 가장 많이 쓰는 프레임워크다.], unused=[3]]   ok() = false
```

SpringSource 이야기는 실제로 맞는 말일 수도 있습니다. 하지만 **조사 노트에는 없습니다.** 이 에이전트는 "찾아 온 것만 쓴다"고 약속합니다. 그러니 맞는 말이어도 근거 없이 쓴 문장은 걸러야 합니다.

> [!important] 꼭 알고 가기: 인용 검사는 "번호"만 봅니다
> `ok() = true`가 "보고서가 맞다"는 뜻이 **아닙니다.** 인용 검사는 글자 모양만 봅니다. 번호가 있는지, 그 번호가 1 ~ 출처 수 안에 있는지만 확인합니다. 그래서 다음은 못 잡습니다.
> - `Rod Johnson이 썼다[2].`처럼 **번호는 있지만 틀린 출처**를 댄 것 (2번은 1.0 출시 노트입니다)
> - 위 예의 `...나왔다[2]. 이후 VMware에 인수되었다.`처럼 **한 줄에 번호가 하나라도 있으면** 같은 줄의 다른 문장도 통과하는 것
>
> 문장 내용이 그 번호의 노트와 맞는지는 실습 6의 채점관(`FactCheckingEvaluator`)이 봅니다. → [[Spring AI 17-4 채점과 그라운딩 비교]]
>
> 읽고 나서 답할 수 있어야 하는 질문:
> 1. `invalid`, `uncited`, `unused`는 각각 어떤 상황에서 생기나요? 위 예시로 하나씩 말해 봅니다.
> 2. 인용 검사가 `ok()`인데도 보고서가 틀릴 수 있는 경우 두 가지는?
> 3. 모델에게 URL 대신 번호만 쓰게 하는 이유는?

#### 왜 모델에게 URL을 직접 쓰게 하지 않나

| | URL을 직접 쓰게 하면 | **번호만 쓰게 하면 (이 장의 방식)** |
|---|---|---|
| 모델이 하는 일 | 긴 URL을 옮겨 적습니다 | `[1]` 같은 짧은 번호만 답니다 |
| 틀릴 수 있는 것 | 글자 하나 틀림, 그럴듯한 가짜 URL 지어내기 | 없는 번호 → 정규식으로 바로 잡힙니다 |
| 검사 방법 | URL마다 진짜 읽은 페이지인지 비교해야 합니다 | `1 ≤ 번호 ≤ 출처 수`만 보면 충분합니다 |
| 참고 자료 목록 | 모델이 쓴 걸 믿어야 합니다 | 코드가 가진 진짜 URL로 만듭니다 |

#### 알아 둘 점

- **한 줄 단위로 봅니다.** 문장 단위가 아니다. `2.0은`, `e.g.`처럼 마침표가 문장 끝이 아닌 경우가 있어서 문장을 정확히 나누기 어렵습니다. 그래서 줄 단위로 타협했고, 그 대가가 위의 "VMware" 같은 빈틈입니다.
- **`## 한계` 절은 빼고 봅니다.** "노트로 답 못 한 것"을 쓰는 곳이라 인용이 없는 게 맞습니다. 제목에 `한계`라는 글자가 있는지로 알아냅니다. 모델이 `## Limitations`처럼 영어로 쓰면 그 절도 검사해 버립니다.
- **한 줄 요약도 검사 대상입니다.** 실제로 돌렸을 때 `한 줄 요약: ...` 줄에 인용이 없어서 `uncited`로 걸린 적이 있습니다. ([[Spring AI 17 리서치 에이전트#1-2. 실제로 한 번 따라가 보기|개요 1-2]])
- **검사만 하고 고치지는 않습니다.** 결과는 응답의 `citations`에 담길 뿐입니다. 걸린 줄을 어떻게 할지는 "해 보기" 6번에서 생각해 봅니다.

### 7-1. 인용 검사

이제 위에서 따라간 4단계를 코드로 옮깁니다. 모델에게 "인용 잘 달았니?"라고 묻지 않습니다. **정규식으로 셉니다.**

**큰 흐름**: `check()`는 세 단계만 보이게 하고, 자잘한 일은 이름 붙은 메서드로 뺐습니다.

| 단계          | 메서드              | 하는 일                                               |
| ----------- | ---------------- | -------------------------------------------------- |
| ① 검사할 줄 고르기 | `linesToCheck()` | 빈 줄, 제목 줄(`#`), `## 한계` 절을 뺀 나머지 줄                 |
| ② 번호 꺼내기    | `numbersIn()`    | 그 줄의 `[1]`, `[1, 3]`, `[1][3]`에서 숫자만 꺼냅니다           |
| ③ 나누어 담기    | `check()` 안      | 번호가 없으면 `uncited`, 있는 번호면 `used`, 없는 번호면 `invalid` |
| ④ 안 쓴 출처    | `check()` 끝      | 1 ~ 출처 수 중 `used`에 없는 번호 → `unused`                |

```java
package com.brunosong.springai.research;

import java.util.ArrayList;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/** 보고서의 [번호] 인용을 코드로 검사한다. 모델에게 "잘 달았니?" 묻지 않는다. */
public final class CitationChecker {

    // [3]  [1, 2]  [1][2] 모두 잡는다. 번호는 4자리까지만 (말도 안 되는 큰 수에서 숫자 변환이 터지지 않게)
    static final Pattern CITE = Pattern.compile("\\[(\\d{1,4}(?:\\s*,\\s*\\d{1,4})*)]");

    private CitationChecker() {}

    /**
     * @param invalid  없는 번호를 인용함 (지어낸 출처)
     * @param uncited  인용이 하나도 없는 줄 (앞 60자)
     * @param unused   한 번도 인용되지 않은 출처 번호
     */
    public record Result(Set<Integer> invalid, List<String> uncited, Set<Integer> unused) {
        public boolean ok() {
            return invalid.isEmpty() && uncited.isEmpty();
        }
    }

    public static Result check(String report, int sourceCount) {
        Set<Integer> used = new TreeSet<>();
        Set<Integer> invalid = new TreeSet<>();
        List<String> uncited = new ArrayList<>();

        for (String line : linesToCheck(report)) {        // ① 검사할 줄만
            List<Integer> numbers = numbersIn(line);      // ② 그 줄의 [번호]들
            if (numbers.isEmpty()) {                      // ③ 나누어 담기
                uncited.add(shorten(line));
                continue;
            }
            for (int no : numbers) {
                if (1 <= no && no <= sourceCount) used.add(no);
                else invalid.add(no);
            }
        }

        Set<Integer> unused = new TreeSet<>();            // ④ 안 쓴 출처
        for (int no = 1; no <= sourceCount; no++) {
            if (!used.contains(no)) unused.add(no);
        }
        return new Result(invalid, uncited, unused);
    }

    /** 문장 하나에 달린 인용 번호들. [1][3] 이나 [1, 3] 이면 1, 3 */
    public static List<Integer> numbersIn(String sentence) {
        List<Integer> result = new ArrayList<>();
        Matcher m = CITE.matcher(sentence);
        while (m.find()) {                                // [..] 하나 찾을 때마다
            for (String n : m.group(1).split(",")) {      // "1, 3" → "1", " 3"
                result.add(Integer.parseInt(n.strip()));
            }
        }
        return result;
    }

    /**
     * 인용을 확인할 줄만 고른다. 빈 줄, 제목 줄, "## 한계" 절은 뺀다.
     * 한 줄씩 보는 이유: 모델은 문단 사이에 빈 줄을 넣기도 하고 안 넣기도 해서, 빈 줄로 문단을 나누면 흔들린다.
     */
    private static List<String> linesToCheck(String report) {
        List<String> result = new ArrayList<>();
        boolean inLimits = false;                  // "## 한계" 절은 "노트로 답 못 한 것"이라 인용이 없는 게 맞다
        for (String raw : report.split("\\n")) {
            String line = raw.strip();
            if (line.startsWith("#")) {            // 제목 줄: 건너뛰되 "한계" 절에 들어섰는지 기억
                inLimits = line.contains("한계");
                continue;
            }
            if (line.isEmpty() || inLimits) continue;
            result.add(line);
        }
        return result;
    }

    /** 결과에 줄 전체를 넣으면 길어서 앞 60자만 */
    private static String shorten(String line) {
        return line.length() <= 60 ? line : line.substring(0, 60) + "…";
    }
}
```

**예시로 따라가기** (출처 2개)

```
# 보고서                         → ① 제목 줄이라 뺌
Spring은 2003년에 나왔다[1].      → ② [1]     → ③ used = {1}
Rod Johnson이 만들었다[3].        → ② [3]     → ③ 3 > 2 이므로 invalid = {3}
지금은 가장 인기 있다.             → ② 없음    → ③ uncited 에 추가
## 한계                           → ① 제목 줄. 여기부터 inLimits = true
노트로는 알 수 없다.               → ① 한계 절이라 뺌
                                  → ④ 2 는 한 번도 안 나옴 → unused = {2}

결과: invalid=[3], uncited=[지금은 가장 인기 있다.], unused=[2]   → ok() = false
```

**정규식 읽기**

```
\[  (  \d{1,4}  (?: \s*,\s* \d{1,4} )*  )  ]
 │  │    │       └─ ", 숫자" 가 0번 이상 반복 ─┘  │  │
 │  │    └─ 숫자 1~4자리                           │  └─ 닫는 대괄호 (] 는 혼자 있으면 이스케이프 안 해도 된다)
 │  └────────── group(1): "1, 2" 같은 안쪽 ─────────┘
 └─ 여는 대괄호 (이스케이프 필요)
```

| 보고서 글 | 잡히는 것 |
|---|---|
| `7일이다[2].` | `2` |
| `7일이다[1, 3].` | `1`, `3` |
| `7일이다[1][3].` | `1`, `3` (두 번 잡힘) |
| `[링크](http://...)` | 안 잡힘 (안에 숫자만 있는 게 아니라서) |

**세 가지 검사**

| 검사        | 무엇을 잡나                        | 심각도     |
| --------- | ----------------------------- | ------- |
| `invalid` | 노트에 없는 번호 `[9]` → **지어낸 출처**  | 높음      |
| `uncited` | 인용 없는 줄 → 노트에 없는 말을 덧붙였을 수 있습니다 | 중간      |
| `unused`  | 한 번도 안 쓴 출처 → 조사한 것을 버렸습니다      | 낮음 (정보) |

> 처음에는 빈 줄로 문단을 나눠서 검사했습니다. 그런데 모델이 `## 소제목` 바로 다음 줄에 빈 줄 없이 본문을 쓰면, 제목과 본문이 한 문단으로 묶여 판정이 틀어졌습니다. **모델의 출력 형식은 흔들립니다.** 그래서 형식에 덜 기대는 "한 줄씩" 검사로 바꿨습니다.

### 7-2. 보고서 작성

```java
package com.brunosong.springai.research;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/** 조사원들의 노트를 모아 출처 번호를 붙이고, 보고서를 쓰게 한다 */
@Component
public class ReportWriter {

    private static final String SYSTEM = """
            너는 리서치 보고서 작성자다. 아래 "조사 노트"만 가지고 질문에 답하는 보고서를 쓴다.
            - 노트에 없는 내용은 쓰지 않는다. 원래 알던 지식도 쓰지 않는다.
            - 문장마다 근거가 된 노트의 번호를 마침표 앞에 붙인다. 예: 환불은 7일 안에 된다[2].
            - 번호는 노트에 있는 번호만 쓴다. 새 번호를 만들지 않는다.
            - URL 과 참고 자료 목록은 쓰지 않는다. (프로그램이 붙인다)
            - 노트끼리 내용이 다르면 둘 다 적고 다르다고 밝힌다.
            - 마크다운으로: 제목 한 줄, 한 줄 요약, 소제목별 문단, 마지막에 "## 한계" (노트로 답하지 못한 부분)
            """;

    public record Source(int no, String url, String title) {}

    public record Report(String markdown,
                         List<Source> sources,
                         Map<Integer, List<String>> claimsBySource,
                         CitationChecker.Result citations) {}

    public Report write(ChatClient client, String question, List<ResearchWorker.Result> results) {
        // ① 출처에 번호 붙이기: 같은 URL 은 같은 번호 (조사원이 달라도)
        Map<String, Source> sources = new LinkedHashMap<>();
        Map<Integer, List<String>> claimsBySource = new LinkedHashMap<>();
        StringBuilder notes = new StringBuilder();

        for (ResearchWorker.Result r : results) {
            if (r.kept().isEmpty()) continue;
            notes.append("### ").append(r.subtopic()).append('\n');
            for (Notes.Finding f : r.kept()) {
                String key = ResearchTools.normalize(f.url());
                Source s = sources.computeIfAbsent(key,
                        k -> new Source(sources.size() + 1, k, r.sources().getOrDefault(k, k)));
                claimsBySource.computeIfAbsent(s.no(), n -> new ArrayList<>()).add(f.claim());
                notes.append("- ").append(f.claim()).append(" [").append(s.no()).append("]\n");
            }
        }
        if (sources.isEmpty()) {
            return new Report("조사 노트가 비어서 보고서를 쓸 수 없다.", List.of(), Map.of(),
                    CitationChecker.check("", 0));
        }

        // ② 보고서 쓰기: 모델은 [번호] 만 쓴다
        String body = client.prompt()
                .system(SYSTEM)
                .user("질문: " + question + "\n\n조사 노트:\n" + notes)
                .call()
                .content();
        if (body == null) body = "";

        // ③ 인용 검사 + 참고 자료는 코드가 붙인다 (모델이 URL 을 옮겨 적다 틀리는 일이 없다)
        List<Source> list = List.copyOf(sources.values());
        CitationChecker.Result check = CitationChecker.check(body, list.size());

        StringBuilder md = new StringBuilder(body.strip()).append("\n\n## 참고 자료\n");
        for (Source s : list) {
            md.append(s.no()).append(". [").append(s.title()).append("](").append(s.url()).append(")\n");
        }
        return new Report(md.toString(), list, claimsBySource, check);
    }
}
```

**번호가 흘러가는 길**

```
조사원 A kept: {사실1, urlX}, {사실2, urlX}       조사원 B kept: {사실3, urlY}, {사실4, urlX}
                       │                                         │
                       ▼   sources (LinkedHashMap, 처음 나온 순서대로 번호)
                 urlX → [1]        urlY → [2]
                       │
작성자에게 가는 노트:                                 claimsBySource (실습 6 채점용)
  ### 소주제 A                                         1 → [사실1, 사실2, 사실4]
  - 사실1 [1]                                          2 → [사실3]
  - 사실2 [1]
  ### 소주제 B
  - 사실3 [2]
  - 사실4 [1]      ← 다른 조사원이 읽었어도 같은 URL이면 같은 번호
                       │
                       ▼
작성자 출력: "...7일이다[1]. ...14일이다[2]."  →  코드가 "## 참고 자료  1. [제목](urlX)  2. [제목](urlY)" 붙임
```

- **작성자는 URL을 한 번도 보지 않습니다.** 번호만 봅니다. 그래서 URL을 지어낼 수도, 옮겨 적다 틀릴 수도 없습니다.
- `LinkedHashMap`을 쓴 이유: 넣은 순서가 유지돼야 번호(1, 2, 3 ...)와 참고 자료 순서가 맞습니다. `HashMap`이면 참고 자료 순서가 뒤죽박죽이 됩니다.
- `r.sources().getOrDefault(k, k)`: 제목은 조사원이 읽은 페이지의 `<title>`입니다. 혹시 없으면 URL을 제목 자리에 씁니다.
- "노트끼리 다르면 둘 다 적는다": 한 사이트는 2002년, 다른 사이트는 2003년이라고 할 수 있습니다. 하나를 골라 단정하면 틀릴 수 있습니다. 다르다는 사실 자체가 보고서에 필요한 정보입니다.

### 7-3. 병렬 실행 복습: `ExecutorService`, `CompletableFuture`

12장 병렬 워크플로에서 썼던 것을 정리합니다.

| 코드                                             | 하는 일                                                                            |
| ---------------------------------------------- | ------------------------------------------------------------------------------- |
| `Executors.newFixedThreadPool(2)`              | 일꾼 스레드 2개짜리 풀. 일이 4개 들어오면 2개씩 처리하고 나머지는 기다립니다                                    |
| `try (ExecutorService pool = ...) { }`         | Java 21부터 `ExecutorService`는 `AutoCloseable`입니다. 블록이 끝날 때 **남은 일이 끝나길 기다리고** 닫습니다 |
| `CompletableFuture.supplyAsync(() -> 일, pool)` | 일을 풀에 맡기고 **바로** "나중에 결과가 들어올 상자"를 돌려줍니다                                         |
| `.exceptionally(e -> 대신할 값)`                   | 그 일이 예외로 끝나면 예외 대신 이 값을 결과로 씁니다                                                  |
| `.join()`                                      | 결과가 나올 때까지 기다렸다가 꺼냅니다                                                            |

```
시간 →
스레드1: [조사원 A ██████████]  [조사원 C ███████]
스레드2: [조사원 B ██████████████]
main  : supplyAsync ×3 ──(바로 돌아옴)── join A ── join B ── join C ── 보고서 작성
```

`ChatClient`는 여러 스레드에서 같이 써도 됩니다. 요청마다 `prompt()`로 새 요청 객체를 만들기 때문입니다.

### 7-4. 병렬로 전체 돌리기

생성자에 `ReportWriter writer`를 더하고(필드도), 아래를 더합니다.
import: `java.util.LinkedHashMap`, `java.util.concurrent.CompletableFuture`, `java.util.concurrent.ExecutorService`, `java.util.concurrent.Executors`

```java
    // ---------- 실습 5, 6: 전체 ----------
    @GetMapping("/run")
    public Map<String, Object> run(@RequestParam String q,
                                   @RequestParam(defaultValue = "ollama") String model,
                                   @RequestParam(defaultValue = "2") int parallel) {
        long start = System.currentTimeMillis();
        ChatClient client = pick(model);

        // ① 계획
        ResearchPlan plan = makePlan(client, q);
        log.info("[research] 소주제 {}", plan.subtopics());

        // ② 조사원들을 병렬로. 한 명이 실패해도 나머지는 살린다
        List<ResearchWorker.Result> results;
        try (ExecutorService pool = Executors.newFixedThreadPool(Math.clamp(parallel, 1, 4))) {
            List<CompletableFuture<ResearchWorker.Result>> futures = plan.subtopics().stream()
                    .map(s -> CompletableFuture
                            .supplyAsync(() -> worker.research(client, q, s), pool)
                            .exceptionally(e -> {
                                log.warn("[research] 조사 실패: {} {}", s, e.getMessage());
                                return ResearchWorker.Result.failed(s, e);
                            }))
                    .toList();
            results = futures.stream().map(CompletableFuture::join).toList();
        }

        // ③ 보고서
        ReportWriter.Report report = writer.write(client, q, results);

        Map<String, Object> out = new LinkedHashMap<>();
        out.put("plan", plan.subtopics());
        out.put("workers", results.stream().map(r -> Map.of(
                "subtopic", r.subtopic(),
                "kept", r.kept().size(),
                "dropped", r.dropped(),
                "pages", r.sources().size(),
                "error", String.valueOf(r.error()))).toList());
        out.put("citations", report.citations());
        out.put("millis", System.currentTimeMillis() - start);
        out.put("report", report.markdown());
        return out;
    }
```

**짚어 볼 곳**

- **스레드 수 = 동시에 모델을 부르는 수**입니다. 12장 병렬에서는 제한 없이 돌렸지만, 여기서는 조사원 한 명이 모델을 최대 8번 부릅니다.
  - Gemini 무료 키는 분당 요청 수 한도가 있어서 금방 `429`가 납니다.
  - Ollama는 모델 하나가 동시에 처리하는 요청 수가 정해져 있습니다(`OLLAMA_NUM_PARALLEL`). 넘치면 줄을 섭니다. 한 PC의 GPU를 나눠 쓰니 동시에 많이 보내도 빨라지지 않습니다.
  - 그래서 **기본 2개, 최대 4개**로 묶었습니다.
- `Math.clamp(parallel, 1, 4)` (Java 21): 요청 파라미터로 스레드를 100개 만들지 못하게 합니다. 사용자 입력이 자원 크기를 정하면 안 됩니다.
- **`.exceptionally(...)`**: 조사원 하나가 터져도(모델 에러, 429, JSON 파싱 실패) **그 소주제만 빈 결과**가 되고 보고서는 나옵니다. `exceptionally`가 없으면 `join()`이 예외를 던져서 **다른 조사원들이 해 둔 일까지 다 버립니다.**
  - 이때 받는 `e`는 원래 예외를 감싼 `CompletionException`입니다. 그래서 `error`에는 `java.lang.IllegalStateException: ...`처럼 **원래 예외 이름이 앞에 붙은** 메시지가 남습니다.
- **오래 걸립니다.** 소주제 3개 × 모델 호출 몇 번 + 페이지 읽기 → Ollama로 **몇 분**이 걸릴 수 있습니다. 브라우저는 기다리니 로그를 보면서 기다립니다. (04장 스트리밍처럼 진행 상황을 SSE로 보내는 것은 체크리스트의 도전 과제로 남겨 둡니다)

**한 번 돌리는 비용 어림** (소주제 3개일 때)

| 단계 | 모델 호출 | 검색 크레딧 |
|---|---|---|
| 계획 | 1 | 0 |
| 조사원 × 3 | 최대 8 × 3 = 24 | 최대 3 × 3 = 9 |
| 작성 | 1 | 0 |
| (실습 6) 채점 | 최대 8 (Gemini) | 0 |
| **합** | **최대 26 (+8)** | **최대 9** |

### 해 보기

```
GET /research/run?q=Spring Framework는 누가, 언제 만들었나?
GET /research/run?q=Spring AI 2.0은 1.x와 무엇이 달라졌나?
GET /research/run?q=Java 21 가상 스레드는 언제 써야 하고, 언제 쓰면 안 되나?&model=gemini
```

검색만 가짜로 바꿔서 gemma4로 돌려 본 보고서는 이랬습니다.

```markdown
# Spring Framework 개발 연혁
Rod Johnson이 작성했으며, 2002년 책 출판과 함께 최초 공개되었다[1].
## 개발 배경 및 주요 출시 일정
Spring Framework의 첫 버전은 Rod Johnson이 작성했다[1]. 이 프레임워크는 2002년 10월 책 출판과 함께 공개되었다[1].
프레임워크는 2003년 6월 Apache 2.0 라이선스로 처음 배포되었다[1]. 이후 최초의 상업용 배포 버전인 1.0이 2004년 3월에 출시되었다[1].
## 한계
...
## 참고 자료
1. [Spring Framework - Wikipedia](https://en.wikipedia.org/wiki/Spring_Framework)
```
`citations: {invalid: [], uncited: [], unused: []}`

1. 결과표를 채웁니다.

| 질문 | 모델 | 소주제 수 | 읽은 페이지 합 | kept / dropped | invalid | uncited | 시간(초) |
|---|---|---|---|---|---|---|---|
| Spring Framework | ollama | | | | | | |
| Spring AI 2.0 | ollama | | | | | | |
| Spring AI 2.0 | gemini | | | | | | |

2. `parallel=1`과 `parallel=3`의 시간을 비교합니다. 3배 빨라지나요? 아니라면 어디서 줄을 서나요? (모델 호출? 페이지 읽기?)
3. 조사원 하나를 일부러 터뜨려 봅니다. (예: `ResearchWorker.research` 맨 앞에 `if (subtopic.contains("2")) throw new IllegalStateException("테스트");`) 보고서는 나오나요? `error`에 무엇이 남나요? `.exceptionally(...)`를 지우면?
4. `ReportWriter`의 `SYSTEM`에서 "새 번호를 만들지 않는다"를 지웁니다. `invalid`가 생기나요?
5. **같은 URL이 두 조사원에게서 나오면** 번호가 하나로 합쳐지는지 `참고 자료`에서 확인합니다.
6. (생각해 보기) `uncited`가 생겼을 때 어떻게 할까요? ① 그 줄을 지웁니다 ② 작성자에게 "이 줄에 인용을 달거나 지워라"라고 한 번 더 시킵니다 (12장 평가-개선) ③ 표시만 하고 둡니다. 각각의 장단점은?

---

이전: [[Spring AI 17-2 소주제와 조사원]] | 다음: [[Spring AI 17-4 채점과 그라운딩 비교]] | 개요: [[Spring AI 17 리서치 에이전트]]
