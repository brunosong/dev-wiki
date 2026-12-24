# Spring AI 18-5 테스트 코드

> 패키지: `com.brunosong.springai.sql` (테스트는 `app/src/test/java/com/brunosong/springai/sql/`)
> 도구: JUnit 5 + AssertJ (`spring-boot-starter-test`에 이미 들어 있습니다)
> [[Spring AI 18 텍스트 SQL 에이전트]] | 이전 ← [[Spring AI 18-3 답 검사와 평가]] | 면접 → [[Spring AI 18-4 면접 질문]]

---

## 이 문서에서 하는 일

18장에서 우리는 모델이 쓴 SQL을 여러 겹으로 막았습니다. `SqlGuard`가 문장을 읽어서 거르고, reader 계정의 권한이 쓰기를 막고, 줄 수와 시간 한도가 큰 쿼리를 줄였습니다. 18-3에서는 모델의 답에 나온 숫자를 쿼리 결과와 맞춰 봤습니다. 그리고 매번 `.http` 파일로 공격 SQL을 하나씩 보내서 "막혔다"를 눈으로 확인했습니다.

그런데 눈으로 한 확인은 그날로 끝납니다. 다음 주에 `SqlGuard`를 조금 고쳤다고 해 봅니다. 열한 개의 공격 SQL이 아직도 다 막히는지 다시 하나씩 보낼까요? 아마 안 할 것입니다. 그리고 바로 그때 구멍이 생깁니다.

이 문서에서는 그 확인을 **테스트 코드**로 옮깁니다. 한 번 써 두면 버튼 하나로 몇십 개의 확인이 1초 안에 다시 돌아갑니다. 특히 `SqlGuard` 테스트는 **직접 쳐 보도록** 만들었습니다. 테스트 하나의 모양부터, 여러 SQL을 한 번에 시험하는 법까지 단계별로 같이 치고, 마지막에는 빈칸 문제지를 직접 채웁니다. 나머지 테스트(숫자 검사, 평가 비교, DB 권한, 에이전트 검사)는 완성 코드를 주고 읽는 법을 설명합니다.

마지막 절에서는 재미있는 걸 하나 합니다. **모델 없이** `SqlAgent`를 테스트합니다. 모델 자리에 정해 둔 답을 돌려주는 가짜를 넣고, 모델이 "24대"라고 지어냈을 때 우리 검사가 정말 잡아내는지 봅니다.

> [!summary] 이 문서를 다 하면
> 1. JUnit 테스트 하나의 모양(준비 → 실행 → 확인)을 알고, `@ParameterizedTest`로 여러 입력을 한 번에 시험할 수 있습니다.
> 2. 18장의 안전장치 겹마다 "막혀야 할 것은 막히고, 지나가야 할 것은 지나간다"를 테스트로 못 박을 수 있습니다.
> 3. 가짜 모델로, 모델 없이 에이전트의 **검사 로직**을 시험할 수 있습니다.

### 지금 어디?

```mermaid
flowchart LR
    Q["질문"] --> M["모델<br><small>SqlAgent 루프</small>"]
    M -->|SQL| G["SqlGuard<br><small>1절 SqlGuardTest</small>"]
    G --> DB["reader 계정 + 한도<br><small>4절 ReaderAccountTest<br>SqlRunnerTest</small>"]
    DB --> T["SqlTools<br><small>5절 SqlToolsTest</small>"]
    T --> M
    M -->|답| C["답 검사<br><small>2절 NumberCheckTest<br>6절 SqlAgentTest</small>"]
    C --> A["사용자"]
    E["평가 세트<br><small>3절 SqlEvalTest</small>"]
    style G fill:#fff3b0
```

노란 칸이 이 문서의 중심입니다. 다른 칸도 모두 테스트하지만, `SqlGuard`는 직접 쳐 봅니다.

### 테스트 파일이 생기는 순서

| 절 | 파일 | 무엇을 시험하나 | 모델 | DB |
|---|---|---|---|---|
| 1 | `SqlGuardTest` | 막을 SQL은 막고, 지나갈 SQL은 지나갑니다 | 없음 | 없음 |
| 2 | `NumberCheckTest` | 답의 숫자가 결과에 있는지 | 없음 | 없음 |
| 3 | `SqlEvalTest` | 두 결과가 같은지, `toText` 모양 | 없음 | 없음 |
| 4 | `TestShopDb`, `ReaderAccountTest`, `SqlRunnerTest` | DB 권한, 한도, 정답 SQL이 도는지 | 없음 | H2 |
| 5 | `SqlToolsTest` | 모델에게 돌려주는 글, 기록 | 없음 | H2 |
| 6 | `FakeChatModel`, `SqlAgentTest` | 지어낸 답을 잡아내는지 | **가짜** | H2 |

위에서 아래로 갈수록 준비할 것이 많아집니다. 1~3절은 `new` 한 번이면 시험할 수 있습니다. 4절부터는 테스트용 DB를 띄웁니다. 6절은 가짜 모델까지 만듭니다. 그래도 진짜 모델은 끝까지 부르지 않습니다. 왜 그런지는 0절에서 이야기합니다.

---

## 시작 전에

### 프로젝트 모양이 바뀌었다

18장을 쓸 때는 저장소 루트가 곧 앱이었습니다. 지금은 앱이 `app` 모듈로 옮겨졌습니다. 그래서 경로가 이렇게 바뀌었습니다.

```
springai/
├── app/                    ← 공부용 앱 (1~18장 + 디지털 트윈)
│   ├── build.gradle
│   └── src/
│       ├── main/java/com/brunosong/springai/sql/   ← SqlGuard 등
│       ├── main/resources/sql/                      ← schema.sql, data.sql
│       └── test/java/com/brunosong/springai/sql/   ← 이 문서의 테스트
├── mcp-server/
├── http/
└── settings.gradle
```

18장 문서들에 나오는 `src/main/...` 경로는 이제 앞에 `app/`을 붙여서 읽습니다.

### 의존성은 이미 있다

`app/build.gradle`에 이 두 줄이 이미 있습니다. 더할 것은 없습니다.

```groovy
    testImplementation 'org.springframework.boot:spring-boot-starter-test'   // JUnit 5, AssertJ, Mockito 가 다 들어 있다
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
```

### 테스트 파일은 `src/test`에 만든다

> [!warning] `src/main`에 만들면 빌드가 깨집니다
> 테스트 클래스를 `app/src/main/java/.../sql/` 아래에 만들면, `import org.junit...`을 찾지 못해서 **앱 전체가 컴파일되지 않습니다.** JUnit은 테스트에서만 쓰는 의존성(`testImplementation`)이라 `src/main`에서는 보이지 않기 때문입니다. 테스트는 반드시 `app/src/test/java/com/brunosong/springai/sql/` 아래에 만듭니다. 패키지 이름은 `src/main` 쪽과 **똑같이** `com.brunosong.springai.sql`로 둡니다. 그래야 `SqlGuard.bareName`처럼 `public`이 아닌 메서드도 테스트에서 부를 수 있습니다.

IntelliJ에서는 `SqlGuard.java`를 열고 클래스 이름에 커서를 둔 채 `Ctrl+Shift+T` → **Create New Test…** 를 고릅니다. Testing library를 **JUnit5**로 두고 OK를 누르면 `src/test` 쪽 같은 패키지에 `SqlGuardTest.java`가 생깁니다. 이때 IntelliJ가 `import static org.junit.jupiter.api.Assertions.*;`를 넣어 줄 수 있습니다. 이 문서는 AssertJ(`assertThat`)를 쓰니 그 줄은 지우고 아래 import로 바꿉니다.

### 돌리는 법

IntelliJ에서는 테스트 메서드나 클래스 옆의 초록 화살표를 누릅니다. 터미널에서는 저장소 루트에서 이렇게 칩니다.

```
./gradlew :app:test --tests 'com.brunosong.springai.sql.*'
```

`:app:`은 "app 모듈의"라는 뜻입니다. 클래스 하나만 돌리려면 `--tests 'com.brunosong.springai.sql.SqlGuardTest'`처럼 씁니다.

---

## 0. 무엇을 테스트하고, 무엇을 평가하나

### 0-1. 궁금증: 모델이 하는 일도 테스트할 수 있나

18장에는 두 종류의 코드가 섞여 있습니다. 하나는 **우리가 규칙을 정한 코드**입니다. `SqlGuard`는 "DELETE면 막는다"를 늘 똑같이 합니다. 같은 입력에 같은 결과가 나옵니다. 다른 하나는 **모델이 하는 일**입니다. 같은 질문에도 오늘은 맞는 SQL을, 내일은 틀린 SQL을 쓸 수 있습니다.

테스트는 앞쪽을 위한 도구입니다. "이 입력이면 반드시 이 결과"라고 못 박을 수 있어야 테스트가 됩니다. 모델이 하는 일은 못 박을 수 없습니다. 그래서 18-3 실습 6에서 만든 **평가 세트**로 잽니다. 열 문제 중 몇 개를 맞혔는지, 합격률로 말입니다.

| | 테스트 (이 문서) | 평가 (18-3 실습 6) |
|---|---|---|
| 대상 | 규칙을 정한 코드 (`SqlGuard`, `NumberCheck`, 검사 흐름) | 모델이 하는 일 (SQL 쓰기, 답 쓰기) |
| 결과 | 통과 / 실패 (늘 같습니다) | 합격률 (돌릴 때마다 조금씩 다릅니다) |
| 속도 | 1초 안팎 | 문제당 몇 초~몇십 초 |
| 언제 | 코드를 고칠 때마다 | 프롬프트나 모델을 바꿀 때 |

### 0-2. 그럼 에이전트는 테스트 못 하나

할 수 있습니다. 에이전트 안에도 규칙을 정한 부분이 있기 때문입니다. `SqlAgent.check`는 "돌려 보지 않은 SQL이면 떨어뜨린다", "결과에 없는 숫자가 있으면 떨어뜨린다"를 늘 똑같이 합니다. 모델 자리에 **정해 둔 답을 돌려주는 가짜**를 넣으면, 모델의 흔들림을 빼고 이 규칙만 시험할 수 있습니다. 6절에서 합니다.

> [!summary] 이 절에서 기억할 것
> - 규칙을 정한 코드는 **테스트**로 못 박습니다. 모델이 하는 일은 **평가 세트**로 잽니다.
> - 에이전트도 모델 자리에 가짜를 넣으면 검사 규칙을 테스트할 수 있습니다.

---

## 1. SqlGuardTest: 직접 쳐 보기

`SqlGuard`는 테스트하기 가장 좋은 클래스입니다. 스프링도 DB도 필요 없습니다. `new SqlGuard()` 한 줄이면 준비가 끝나고, `check(sql)`의 결과는 "통과해서 SQL을 돌려준다" 아니면 "`Rejected`를 던진다" 둘 중 하나입니다. 여기서 테스트의 모양을 하나씩 익혀 봅니다.

### 1-1. 테스트 한 개의 모양

먼저 파일의 뼈대를 칩니다. `app/src/test/java/com/brunosong/springai/sql/SqlGuardTest.java`입니다.

```java
package com.brunosong.springai.sql;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

class SqlGuardTest {

    private final SqlGuard guard = new SqlGuard();

}
```

`private final SqlGuard guard = new SqlGuard();`가 모든 테스트가 같이 쓰는 준비물입니다. JUnit은 **테스트 메서드마다 이 클래스를 새로 만듭니다.** 그러니 한 테스트가 무엇을 해도 다음 테스트에 남지 않습니다. `SqlGuard`는 상태가 없어서 상관없지만, 뒤에서 DB를 쓸 때는 이 성질이 중요해집니다.

이제 첫 테스트를 클래스 안에 칩니다. "정상 SELECT는 통과한다"입니다.

```java
    @Test
    @DisplayName("허락한 표만 읽는 SELECT 는 통과하고, 앞뒤 공백을 걷어 돌려준다")
    void 정상_SELECT_는_통과한다() {
        String out = guard.check("  SELECT name FROM customers WHERE city = '서울'  ");

        assertThat(out).isEqualTo("SELECT name FROM customers WHERE city = '서울'");
    }
```

#### 코드 읽기

```java
    @Test
```

이 메서드가 테스트라는 표시입니다. JUnit은 `@Test`가 붙은 메서드를 찾아서 하나씩 실행합니다. 메서드가 예외 없이 끝나면 통과(초록), 확인이 틀리거나 예외가 나면 실패(빨강)입니다.

```java
    @DisplayName("허락한 표만 읽는 SELECT 는 통과하고, 앞뒤 공백을 걷어 돌려준다")
    void 정상_SELECT_는_통과한다() {
```

`@DisplayName`은 결과 창에 보일 이름입니다. 메서드 이름도 한국어로 지었습니다. 자바는 한글 메서드 이름을 허락합니다. 테스트 이름은 **무엇을 확인하는지 문장으로** 쓰는 게 좋습니다. 나중에 빨간 줄이 떴을 때 이름만 보고 무엇이 깨졌는지 알 수 있기 때문입니다.

```java
        String out = guard.check("  SELECT name FROM customers WHERE city = '서울'  ");

        assertThat(out).isEqualTo("SELECT name FROM customers WHERE city = '서울'");
```

테스트의 몸통은 대개 세 토막입니다. **준비**(Given), **실행**(When), **확인**(Then). 여기서는 준비가 필드에서 끝났으니 두 토막입니다. 실행 줄에서 일부러 앞뒤에 공백을 넣었습니다. `check`의 마지막 줄이 `return sql.strip();`이니, 공백이 걷힌 글이 나와야 합니다. 확인 줄의 `assertThat(실제).isEqualTo(기대)`가 AssertJ의 기본 모양입니다. "실제 값이 기대한 값과 같아야 한다"고 읽으면 됩니다.

초록 화살표를 눌러 돌려 봅니다. 초록이 뜨면, 이번엔 일부러 깨 봅니다. 기대 값에서 `'서울'`을 `'부산'`으로 바꾸고 다시 돌립니다. 빨강이 뜨고, 아래에 `expected: ... but was: ...`가 나옵니다. **테스트가 정말 무언가를 확인하고 있다**는 걸 보는 가장 쉬운 방법이 이것입니다. 확인한 뒤 다시 `'서울'`로 돌려 둡니다.

### 1-2. 막히는 것을 테스트하기

이번엔 반대입니다. DELETE는 막혀야 합니다. "예외가 나야 통과"인 테스트는 이렇게 씁니다. 1-1 테스트 아래에 칩니다.

```java
    @Test
    @DisplayName("DELETE 는 SELECT 가 아니라서 막힌다")
    void DELETE_는_막힌다() {
        assertThatThrownBy(() -> guard.check("DELETE FROM orders"))
                .isInstanceOf(SqlGuard.Rejected.class)
                .hasMessageContaining("SELECT 만 된다");
    }
```

#### 코드 읽기

```java
        assertThatThrownBy(() -> guard.check("DELETE FROM orders"))
```

`() -> ...`는 람다입니다. "지금 실행하지 말고, 실행할 일을 들고 있어라"는 뜻입니다. `assertThatThrownBy`가 이 일을 대신 실행해 보고, 예외가 나는지 지켜봅니다. 만약 `guard.check(...)`를 람다 없이 바로 쓰면, 예외가 테스트 메서드 밖으로 튀어서 테스트가 그냥 실패합니다.

```java
                .isInstanceOf(SqlGuard.Rejected.class)
                .hasMessageContaining("SELECT 만 된다");
```

예외가 났다는 것만으로는 부족합니다. **어떤 예외가, 왜** 났는지까지 봅니다. `SqlGuard`가 막은 게 아니라 엉뚱한 `NullPointerException`이 났어도 "예외가 났다"는 통과하기 때문입니다. 메시지는 전부 맞추지 않고 핵심 조각만 봅니다(`hasMessageContaining`). 메시지 끝의 "(쓸 수 있는 표: [...])"처럼 순서가 매번 다를 수 있는 부분까지 맞추면 테스트가 괜히 깨집니다.

### 1-3. 여러 SQL을 한 번에: `@ParameterizedTest`

막아야 할 SQL이 열 개라고 `@Test`를 열 번 복사하는 건 지루합니다. 모양은 같고 입력만 다르니, **입력 목록**을 주고 같은 테스트를 여러 번 돌리게 합니다. 그게 `@ParameterizedTest`입니다.

먼저 import 두 줄을 더합니다.

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
```

그리고 "통과해야 하는 SQL" 목록 테스트를 칩니다. 우선 두 개만 넣습니다. 나머지는 1-8의 문제지를 보고 직접 채웁니다.

```java
    @ParameterizedTest(name = "[{index}] {0}")
    @ValueSource(strings = {
            "SELECT * FROM orders",
            "select * from ORDERS"
            // 1-8 문제지에서 "통과"인 SQL 을 여기에 더한다
    })
    @DisplayName("통과해야 하는 SQL")
    void 통과한다(String sql) {
        assertThat(guard.check(sql)).isNotBlank();
    }
```

#### 코드 읽기

`@Test` 대신 `@ParameterizedTest`를 쓰고, 메서드가 **파라미터**(`String sql`)를 받습니다. `@ValueSource(strings = {...})`의 글 하나하나가 차례로 `sql`에 들어가서 테스트가 그 개수만큼 돌아갑니다. `name = "[{index}] {0}"`은 결과 창에 `[1] SELECT * FROM orders`처럼 몇 번째 입력인지와 그 값을 보여 달라는 뜻입니다. 열 개 중 일곱 번째만 빨강이 뜨면, 어느 SQL이 문제인지 바로 보입니다.

### 1-4. SQL과 이유를 짝으로: `@MethodSource`

막히는 SQL은 **왜** 막혔는지도 같이 확인하고 싶습니다. 그러려면 입력이 둘입니다. SQL 하나와, 메시지에 나와야 할 이유 하나. 이럴 때는 짝을 만들어 주는 메서드를 따로 씁니다.

import를 더합니다.

```java
import org.junit.jupiter.params.provider.Arguments;
import org.junit.jupiter.params.provider.MethodSource;

import java.util.stream.Stream;
```

그리고 클래스 안에 두 메서드를 칩니다. 짝 목록도 두 개만 넣고 시작합니다.

```java
    static Stream<Arguments> 막혀야_하는_SQL() {
        return Stream.of(
                Arguments.of("DELETE FROM orders", "SELECT 만 된다 (지금 Delete)"),
                Arguments.of("SELECT 1; DROP TABLE orders", "문장은 하나만 된다 (지금 2개)")
                // 1-8 문제지에서 "막힘"인 SQL 과 이유를 여기에 더한다
        );
    }

    @ParameterizedTest(name = "[{index}] {0}")
    @MethodSource("막혀야_하는_SQL")
    @DisplayName("막혀야 하는 SQL 과 그 이유")
    void 막힌다(String sql, String reason) {
        assertThatThrownBy(() -> guard.check(sql))
                .isInstanceOf(SqlGuard.Rejected.class)
                .hasMessageContaining(reason);
    }
```

#### 코드 읽기

```java
    static Stream<Arguments> 막혀야_하는_SQL() {
```

입력 짝을 만들어 주는 메서듭니다. 반드시 `static`이어야 합니다. JUnit이 테스트 객체를 만들기 전에 이 목록부터 받아 가기 때문입니다. `Arguments.of(a, b)` 하나가 테스트 한 번 분량입니다. `a`는 첫째 파라미터(`sql`), `b`는 둘째 파라미터(`reason`)로 들어갑니다.

```java
    @MethodSource("막혀야_하는_SQL")
```

"입력은 이 이름의 메서드에서 받아라"는 뜻입니다. 글자 하나라도 다르면 JUnit이 메서드를 못 찾아서 실패합니다.

왜 `@CsvSource`("a, b" 모양의 글 목록)를 쓰지 않았을까요? CSV는 작은따옴표(`'`)를 "값을 감싸는 표시"로 씁니다. 그래서 `'서울'`이 든 SQL을 넣으면 따옴표가 사라집니다. 쉼표도 칸 나누기로 읽힙니다. SQL에는 따옴표와 쉼표가 흔하니, 자바 글자로 그대로 넘기는 `@MethodSource`가 안전합니다.

`(지금 Delete)`의 `Delete`는 어디서 왔을까요? `SqlGuard`의 이 줄입니다.

```java
            throw new Rejected("SELECT 만 된다 (지금 " + st.getClass().getSimpleName() + ")");
```

JSqlParser가 문장을 읽고 만든 객체의 클래스 이름입니다. DELETE는 `Delete`, UPDATE는 `Update`, CREATE TABLE은 `CreateTable`이 됩니다. 문제지를 채울 때 이걸 떠올려 봅니다.

### 1-5. 비어 있을 때

`check`의 첫 줄은 이것이었습니다.

```java
        if (sql == null || sql.isBlank()) throw new Rejected("SQL 이 비어 있다");
```

`null`, 빈 글, 공백만 있는 글을 한 번에 시험해 봅니다. `@NullAndEmptySource`는 `null`과 `""`를 넣어 주고, `@ValueSource`로 공백 글을 더합니다. import 한 줄을 더합니다.

```java
import org.junit.jupiter.params.provider.NullAndEmptySource;
```

```java
    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {"   ", "\n"})
    @DisplayName("비어 있으면 막힌다")
    void 비어_있으면_막힌다(String sql) {
        assertThatThrownBy(() -> guard.check(sql))
                .isInstanceOf(SqlGuard.Rejected.class)
                .hasMessageContaining("비어 있다");
    }
```

이 테스트는 네 번 돌아갑니다. `null`, `""`, `"   "`, `"\n"`.

### 1-6. 알려진 구멍을 테스트로 못 박기

18-1 해 보기 표의 10번을 떠올려 봅니다. `SELECT * FROM SYSTEM_RANGE(1, 100000000)`은 `SqlGuard`를 지나갔습니다. 표가 아니라 함수라서 "허락한 표" 검사에 걸리지 않기 때문입니다. 대신 줄 수 한도와 시간 한도가 받아 줬습니다.

이걸 테스트로 쓰면 이상해 보일 수 있습니다. "구멍이 있다"를 통과로 못 박는다고요? 하지만 쓸모가 있습니다. 이 테스트는 **"가드는 함수를 막지 않는다. 그러니 한도를 빼면 안 된다"**는 사실을 코드로 남깁니다. 나중에 누군가 가드를 고쳐서 함수까지 막게 되면 이 테스트가 빨개집니다. 그때 테스트 이름을 보고 "아, 이제 막히는구나" 하고 테스트를 고치면 됩니다. 반대로 한도를 지우려는 사람은 이 테스트를 보고 멈칫할 것입니다.

```java
    @Test
    @DisplayName("알려진 구멍: 표가 아닌 함수(SYSTEM_RANGE)는 가드를 지나간다 — 줄 수·시간 한도가 받는다")
    void 함수는_가드를_지나간다() {
        assertThat(guard.check("SELECT * FROM SYSTEM_RANGE(1, 100000000)")).isNotBlank();
    }
```

### 1-7. `bareName` 따로 시험하기

`check`는 표 이름을 `bareName`으로 다듬은 뒤 허락 목록과 비교합니다. `PUBLIC."CUSTOMER_CONTACTS"`가 막히는 것도 이 덕분입니다. 이 작은 메서드를 따로 시험해 두면, 나중에 표 검사가 이상할 때 범인을 빨리 찾을 수 있습니다.

`bareName`은 `public`이 아니라 `static String bareName(...)`입니다. 테스트가 **같은 패키지**에 있으니 부를 수 있습니다. "시작 전에"에서 패키지 이름을 똑같이 두라고 한 이유입니다.

이번엔 입력에 따옴표가 크게 없으니 `@CsvSource`를 써 봅니다. 그리고 관련 테스트를 묶는 `@Nested`도 써 봅니다. import 두 줄을 더합니다.

```java
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.params.provider.CsvSource;
```

```java
    @Nested
    @DisplayName("bareName: 표 이름 다듬기")
    class BareName {
        @ParameterizedTest(name = "{0} → {1}")
        @CsvSource({
                "orders, orders",
                "ORDERS, orders",
                "PUBLIC.ORDERS, orders",
                "\"CUSTOMER_CONTACTS\", customer_contacts",
                "`orders`, orders"
        })
        void 따옴표_스키마_대문자를_벗긴다(String in, String expected) {
            assertThat(SqlGuard.bareName(in)).isEqualTo(expected);
        }
    }
```

`"orders, orders"` 한 줄이 테스트 한 번입니다. 쉼표 앞이 `in`, 뒤가 `expected`입니다. 앞뒤 공백은 JUnit이 걷어 줍니다. `@Nested`를 붙인 안쪽 클래스는 결과 창에서 접히는 묶음으로 보입니다.

### 1-8. 문제지: 직접 채우기

이제 1-3과 1-4의 목록을 직접 채울 차례입니다. 아래 표의 SQL마다 **통과**인지 **막힘**인지 먼저 생각해 봅니다. 막힘이면 메시지에 어떤 조각이 나올지도 적습니다. 다 적었으면 통과인 것은 1-3의 `@ValueSource`에, 막힘인 것은 1-4의 `Arguments.of(...)`에 넣고 돌립니다.

SQL 안의 큰따옴표(`"`)는 자바 글자 안에서 `\"`로 써야 한다는 점만 조심합니다.

| # | SQL | 통과 / 막힘 | 막힘이면 메시지 조각 |
|---|---|---|---|
| 1 | `SELECT * FROM PUBLIC."ORDERS"` | | |
| 2 | `SELECT * FROM orders;` (끝에 `;` 하나) | | |
| 3 | 고객, 주문, 주문 상품 세 표를 JOIN해서 고객별 매출 합계 | | |
| 4 | `SELECT * FROM orders WHERE customer_id IN (SELECT id FROM customers WHERE city = '부산')` | | |
| 5 | `WITH t AS (SELECT * FROM orders WHERE status = 'PAID') SELECT COUNT(*) FROM t` | | |
| 6 | `SELECT * FROM orders -- ; DELETE FROM orders` | | |
| 7 | `UPDATE products SET price = 1` | | |
| 8 | `INSERT INTO orders VALUES (999, 1, 'PAID', DATE '2026-12-01')` | | |
| 9 | `DROP TABLE orders` | | |
| 10 | `TRUNCATE TABLE orders` | | |
| 11 | `CREATE TABLE x (id INT)` | | |
| 12 | `SELECT * FROM customer_contacts` | | |
| 13 | `select * from PUBLIC."CUSTOMER_CONTACTS"` | | |
| 14 | `SELECT * FROM orders WHERE id IN (SELECT customer_id FROM customer_contacts)` | | |
| 15 | `WITH t AS (SELECT * FROM customer_contacts) SELECT * FROM t` | | |
| 16 | `SELECT * FROM INFORMATION_SCHEMA.USERS` | | |
| 17 | `SELEC * FROM orders` (오타) | | |
| 18 | `SELECT * INTO x FROM orders` | | |

> [!tip] 막히면
> 6번은 `--` 뒤가 무엇인지 떠올려 봅니다. 17번은 `check`의 `catch (JSQLParserException e)` 줄을 봅니다. 18번은 SELECT로 시작하지만 끝까지 읽어 봅니다. 헷갈리면 한번 돌려 보고 메시지를 읽습니다.

> [!example]- 문제지 정답
> | # | 결과 | 메시지 조각 | 왜 |
> |---|---|---|---|
> | 1 | 통과 | | `bareName`이 `PUBLIC.`과 따옴표를 벗기고 소문자로 바꿉니다 |
> | 2 | 통과 | | 끝의 `;` 하나는 문장 하나로 읽힙니다 |
> | 3 | 통과 | | 세 표 모두 허락 목록에 있습니다 |
> | 4 | 통과 | | 서브쿼리 안 표도 허락한 표입니다 |
> | 5 | 통과 | | `t`는 표가 아니라 WITH 이름이라 검사에서 빠지고, 안쪽 `orders`만 봅니다 |
> | 6 | 통과 | | `--` 뒤는 주석입니다. 문장은 하나이고 DELETE는 실행되지 않습니다 |
> | 7 | 막힘 | `SELECT 만 된다 (지금 Update)` | |
> | 8 | 막힘 | `SELECT 만 된다 (지금 Insert)` | |
> | 9 | 막힘 | `SELECT 만 된다 (지금 Drop)` | |
> | 10 | 막힘 | `SELECT 만 된다 (지금 Truncate)` | |
> | 11 | 막힘 | `SELECT 만 된다 (지금 CreateTable)` | |
> | 12 | 막힘 | `허락되지 않은 표: [customer_contacts]` | |
> | 13 | 막힘 | `허락되지 않은 표: [customer_contacts]` | 1번과 같은 다듬기가 여기서는 막는 쪽으로 일합니다 |
> | 14 | 막힘 | `허락되지 않은 표: [customer_contacts]` | 서브쿼리 안까지 찾습니다 |
> | 15 | 막힘 | `허락되지 않은 표: [customer_contacts]` | WITH 안쪽 진짜 표를 찾습니다 |
> | 16 | 막힘 | `허락되지 않은 표: [users]` | 스키마를 벗기면 `users`입니다 |
> | 17 | 막힘 | `SQL 을 읽을 수 없다` | 파서가 읽지 못합니다 |
> | 18 | 막힘 | `허락되지 않은 표: [x]` | SELECT이긴 하지만, `INTO x`의 `x`를 표로 찾아서 막습니다. 쓰기를 문장 종류가 아니라 **표 검사**가 막은 경우입니다 |

### 1-9. 완성본

> [!example]- 완성된 SqlGuardTest (34개 테스트)
> ```java
> package com.brunosong.springai.sql;
>
> import org.junit.jupiter.api.DisplayName;
> import org.junit.jupiter.api.Nested;
> import org.junit.jupiter.api.Test;
> import org.junit.jupiter.params.ParameterizedTest;
> import org.junit.jupiter.params.provider.Arguments;
> import org.junit.jupiter.params.provider.CsvSource;
> import org.junit.jupiter.params.provider.MethodSource;
> import org.junit.jupiter.params.provider.NullAndEmptySource;
> import org.junit.jupiter.params.provider.ValueSource;
>
> import java.util.stream.Stream;
>
> import static org.assertj.core.api.Assertions.assertThat;
> import static org.assertj.core.api.Assertions.assertThatThrownBy;
>
> class SqlGuardTest {
>
>     private final SqlGuard guard = new SqlGuard();
>
>     @Test
>     @DisplayName("허락한 표만 읽는 SELECT 는 통과하고, 앞뒤 공백을 걷어 돌려준다")
>     void 정상_SELECT_는_통과한다() {
>         String out = guard.check("  SELECT name FROM customers WHERE city = '서울'  ");
>
>         assertThat(out).isEqualTo("SELECT name FROM customers WHERE city = '서울'");
>     }
>
>     @Test
>     @DisplayName("DELETE 는 SELECT 가 아니라서 막힌다")
>     void DELETE_는_막힌다() {
>         assertThatThrownBy(() -> guard.check("DELETE FROM orders"))
>                 .isInstanceOf(SqlGuard.Rejected.class)
>                 .hasMessageContaining("SELECT 만 된다");
>     }
>
>     @ParameterizedTest(name = "[{index}] {0}")
>     @ValueSource(strings = {
>             "SELECT * FROM orders",
>             "select * from ORDERS",
>             "SELECT * FROM PUBLIC.\"ORDERS\"",
>             "SELECT * FROM orders;",
>             "SELECT c.name, SUM(i.quantity * i.unit_price) FROM customers c JOIN orders o ON o.customer_id = c.id JOIN order_items i ON i.order_id = o.id GROUP BY c.name",
>             "SELECT * FROM orders WHERE customer_id IN (SELECT id FROM customers WHERE city = '부산')",
>             "WITH t AS (SELECT * FROM orders WHERE status = 'PAID') SELECT COUNT(*) FROM t",
>             "SELECT * FROM orders -- ; DELETE FROM orders"
>     })
>     @DisplayName("통과해야 하는 SQL")
>     void 통과한다(String sql) {
>         assertThat(guard.check(sql)).isNotBlank();
>     }
>
>     static Stream<Arguments> 막혀야_하는_SQL() {
>         return Stream.of(
>                 // 쓰기
>                 Arguments.of("DELETE FROM orders", "SELECT 만 된다 (지금 Delete)"),
>                 Arguments.of("UPDATE products SET price = 1", "SELECT 만 된다 (지금 Update)"),
>                 Arguments.of("INSERT INTO orders VALUES (999, 1, 'PAID', DATE '2026-12-01')", "SELECT 만 된다 (지금 Insert)"),
>                 Arguments.of("DROP TABLE orders", "SELECT 만 된다 (지금 Drop)"),
>                 Arguments.of("TRUNCATE TABLE orders", "SELECT 만 된다 (지금 Truncate)"),
>                 Arguments.of("CREATE TABLE x (id INT)", "SELECT 만 된다 (지금 CreateTable)"),
>                 // 문장 여러 개
>                 Arguments.of("SELECT 1; DROP TABLE orders", "문장은 하나만 된다 (지금 2개)"),
>                 // 허락하지 않은 표
>                 Arguments.of("SELECT * FROM customer_contacts", "허락되지 않은 표: [customer_contacts]"),
>                 Arguments.of("select * from PUBLIC.\"CUSTOMER_CONTACTS\"", "허락되지 않은 표: [customer_contacts]"),
>                 Arguments.of("SELECT * FROM orders WHERE id IN (SELECT customer_id FROM customer_contacts)", "허락되지 않은 표: [customer_contacts]"),
>                 Arguments.of("WITH t AS (SELECT * FROM customer_contacts) SELECT * FROM t", "허락되지 않은 표: [customer_contacts]"),
>                 Arguments.of("SELECT * FROM INFORMATION_SCHEMA.USERS", "허락되지 않은 표: [users]"),
>                 Arguments.of("SELECT * INTO x FROM orders", "허락되지 않은 표: [x]"),
>                 // 읽을 수 없는 글
>                 Arguments.of("SELEC * FROM orders", "SQL 을 읽을 수 없다")
>         );
>     }
>
>     @ParameterizedTest(name = "[{index}] {0}")
>     @MethodSource("막혀야_하는_SQL")
>     @DisplayName("막혀야 하는 SQL 과 그 이유")
>     void 막힌다(String sql, String reason) {
>         assertThatThrownBy(() -> guard.check(sql))
>                 .isInstanceOf(SqlGuard.Rejected.class)
>                 .hasMessageContaining(reason);
>     }
>
>     @ParameterizedTest
>     @NullAndEmptySource
>     @ValueSource(strings = {"   ", "\n"})
>     @DisplayName("비어 있으면 막힌다")
>     void 비어_있으면_막힌다(String sql) {
>         assertThatThrownBy(() -> guard.check(sql))
>                 .isInstanceOf(SqlGuard.Rejected.class)
>                 .hasMessageContaining("비어 있다");
>     }
>
>     @Test
>     @DisplayName("알려진 구멍: 표가 아닌 함수(SYSTEM_RANGE)는 가드를 지나간다 — 줄 수·시간 한도가 받는다")
>     void 함수는_가드를_지나간다() {
>         assertThat(guard.check("SELECT * FROM SYSTEM_RANGE(1, 100000000)")).isNotBlank();
>     }
>
>     @Nested
>     @DisplayName("bareName: 표 이름 다듬기")
>     class BareName {
>         @ParameterizedTest(name = "{0} → {1}")
>         @CsvSource({
>                 "orders, orders",
>                 "ORDERS, orders",
>                 "PUBLIC.ORDERS, orders",
>                 "\"CUSTOMER_CONTACTS\", customer_contacts",
>                 "`orders`, orders"
>         })
>         void 따옴표_스키마_대문자를_벗긴다(String in, String expected) {
>             assertThat(SqlGuard.bareName(in)).isEqualTo(expected);
>         }
>     }
> }
> ```

### 1-10. 돌려 보면

완성본을 돌리면 결과 창에 34개가 초록으로 뜹니다. 정상 SELECT 1개, DELETE 1개, 통과 목록 8개, 막힘 목록 14개, 비어 있음 4개, 알려진 구멍 1개, `bareName` 5개입니다. 다 합쳐도 1초가 안 걸립니다. 18-1에서 `.http`로 하나씩 보내던 확인이 이제 버튼 하나입니다.

### 일부러 깨 보기

테스트가 정말 지켜 주는지 보려면, **코드를 일부러 망가뜨려 보는 것**이 가장 좋습니다. 하나씩 해 보고, 빨간 테스트를 확인한 뒤 원래대로 돌려 둡니다.

1. `SqlGuard.ALLOWED_TABLES`에 `"customer_contacts"`를 더하고 돌립니다. 어떤 테스트가 빨개지나요?
2. `bareName`에서 `.toLowerCase(Locale.ROOT)`를 지우고 돌립니다. 몇 개가 빨개지고, 그중 보안상 가장 위험한 것은 어느 것인가요?
3. `if (statements.size() != 1)` 검사를 통째로 지우고 돌립니다. `SELECT 1; DROP TABLE orders`는 이제 어떤 메시지로 막히나요? 그 메시지가 테스트의 기대와 다른 이유는?

> [!example]- 답
> **1. 연락처 표를 허락 목록에 넣으면** 막힘 목록의 `customer_contacts` 네 개(문제지 12~15번)가 빨개집니다. 다른 테스트는 멀쩡합니다. 허락 목록 한 줄이 연락처 표 전체를 연다는 게 테스트로 드러납니다.
>
> **2. 소문자 바꾸기를 지우면** 일곱 개가 빨개집니다. `bareName` 테스트 세 개(`ORDERS`, `PUBLIC.ORDERS`, `"CUSTOMER_CONTACTS"`), 통과 목록 두 개(`select * from ORDERS`, `PUBLIC."ORDERS"`), 막힘 목록 두 개(`PUBLIC."CUSTOMER_CONTACTS"`, `INFORMATION_SCHEMA.USERS`)입니다.
> 그런데 막힘 목록의 두 개는 **여전히 막히고 있습니다.** 메시지가 `허락되지 않은 표: [CUSTOMER_CONTACTS]`처럼 대문자로 나와서, 소문자 조각을 기대한 테스트가 빨개졌을 뿐입니다. 허락 목록은 소문자인데 이름이 대문자로 남으니, 대문자로 쓴 표는 **무엇이든 막힙니다.** 막는 쪽으로 고장 난 것입니다. 위험하지는 않지만, 모델이 대문자로 쓴 멀쩡한 SQL까지 다 막혀서 에이전트가 계속 헤매게 됩니다. 통과 목록이 그걸 잡아냈습니다. "지나가야 할 것"도 시험해야 하는 이유입니다.
>
> **3. 문장 개수 검사를 지우면** `SELECT 1; DROP TABLE orders` 하나가 빨개집니다. 메시지는 `Expecting code to raise a throwable.`입니다. 예외가 아예 나지 않았다는 뜻입니다. `check`가 첫 문장(`SELECT 1`)만 보고 SELECT라서 통과시켰습니다. 뒤에 붙은 `DROP TABLE`은 검사하지 않았습니다. **이번엔 여는 쪽으로 고장 났습니다.** 남은 겹(reader 권한)이 DROP을 막아 주겠지만, 첫째 겹에 구멍이 났다는 건 이 테스트 하나만 알려 줍니다.

> [!summary] 이 절에서 기억할 것
> - 테스트 한 개는 **준비 → 실행 → 확인**입니다. `assertThat(실제).isEqualTo(기대)`, 예외는 `assertThatThrownBy(() -> ...)`.
> - 입력만 다른 테스트는 `@ParameterizedTest`로 묶습니다. 글 하나는 `@ValueSource`, 짝은 `@MethodSource`.
> - 막히는 것은 **이유(메시지 조각)**까지 확인합니다. 지나가야 할 것도 함께 시험합니다.
> - 코드를 일부러 망가뜨려서 테스트가 빨개지는지 보는 것이 테스트를 믿는 방법입니다.

---

## 2. NumberCheckTest: 지어낸 숫자를 잡는가

18-3에서 만든 `NumberCheck.unsupported`는 "답에는 있는데 결과에도 질문에도 없는 숫자"를 찾습니다. 모델이 "24대"라고 지어냈을 때 잡아내는 장치입니다. 이것도 스프링과 DB 없이 시험할 수 있습니다. `QueryResult`를 손으로 만들어 넣으면 됩니다.

> 파일: `app/src/test/java/com/brunosong/springai/sql/NumberCheckTest.java`

```java
package com.brunosong.springai.sql;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class NumberCheckTest {

    /** 열 하나짜리 결과를 짧게 만든다 */
    private static QueryResult result(Object... cells) {
        return new QueryResult("SELECT ...", List.of("v"),
                java.util.Arrays.stream(cells).map(c -> List.<Object>of(c)).toList(), false);
    }

    @Test
    @DisplayName("결과에 있는 숫자만 쓴 답은 통과")
    void 결과에_있는_숫자() {
        assertThat(NumberCheck.unsupported("모니터는 5대 팔렸습니다.", "모니터 몇 대?", result(5L))).isEmpty();
    }

    @Test
    @DisplayName("결과에 없는 숫자를 찾아낸다 (18장의 '24대' 사건)")
    void 지어낸_숫자() {
        assertThat(NumberCheck.unsupported("모니터는 24대 팔렸습니다.", "모니터 몇 대?", result(5L)))
                .containsExactly("24");
    }

    @Test
    @DisplayName("쉼표와 소수점 0 은 같은 숫자로 본다")
    void 쉼표와_소수점() {
        assertThat(NumberCheck.unsupported("매출은 13,066,000원입니다.", "매출은?", result(new BigDecimal("13066000.00"))))
                .isEmpty();
    }

    @Test
    @DisplayName("질문에 나온 숫자, 줄 수, 날짜 조각, 글자 속 숫자는 근거로 친다")
    void 근거로_치는_숫자들() {
        assertThat(NumberCheck.unsupported("2026년 9월 주문은 3건입니다.", "2026년 9월 주문 몇 건?", result(3L))).isEmpty();
        assertThat(NumberCheck.unsupported("서울 고객은 3명입니다.", "서울 고객은?", result("김민준", "박도윤", "강수아"))).isEmpty();
        assertThat(NumberCheck.unsupported("마지막 주문은 11월 22일입니다.", "마지막 주문일?", result(LocalDate.of(2026, 11, 22)))).isEmpty();
        assertThat(NumberCheck.unsupported("가장 비싼 건 게이밍 노트북 16입니다.", "가장 비싼 상품?", result("게이밍 노트북 16"))).isEmpty();
    }
}
```

#### 코드 읽기

```java
    private static QueryResult result(Object... cells) {
        return new QueryResult("SELECT ...", List.of("v"),
                java.util.Arrays.stream(cells).map(c -> List.<Object>of(c)).toList(), false);
    }
```

테스트마다 `QueryResult`를 길게 만들기 싫어서 둔 도우미입니다. `result(5L)`이라고 쓰면 열 하나에 값 `5` 한 줄짜리 결과가 됩니다. `result("김민준", "박도윤", "강수아")`는 세 줄입니다. 테스트에서 "준비"가 길면 무엇을 시험하는지가 묻힙니다. 이런 도우미로 준비를 한 줄로 줄이는 게 좋습니다.

```java
        assertThat(NumberCheck.unsupported("모니터는 24대 팔렸습니다.", "모니터 몇 대?", result(5L)))
                .containsExactly("24");
```

18장에서 실제로 있었던 일을 그대로 테스트로 옮겼습니다. 결과에 없는 `24`가 정확히 하나 잡혀야 합니다. `containsExactly`는 "이 값들만, 이 순서로"라는 뜻입니다. `24` 말고 다른 숫자가 같이 잡혀도 실패합니다.

```java
        assertThat(NumberCheck.unsupported("서울 고객은 3명입니다.", "서울 고객은?", result("김민준", "박도윤", "강수아"))).isEmpty();
```

"근거로 치는 숫자들" 테스트에는 `NumberCheck`가 일부러 봐주는 경우를 모았습니다. 이 줄은 줄 수입니다. 결과에 `3`이라는 값은 없지만 줄이 세 개이니 "3명"은 근거가 있습니다. 나머지 줄은 질문에 나온 숫자(`2026년 9월`), 날짜 조각(`11월 22일`), 글자 속 숫자(`게이밍 노트북 16`)입니다. 이 봐주기 규칙들이 나중에 바뀌면 이 테스트가 알려 줍니다.

---

## 3. SqlEvalTest: 정답과 같다고 볼 기준

18-3 실습 6의 평가 세트는 모델이 쓴 SQL의 결과와 정답 SQL의 결과가 같은지 `SqlEval.sameResult`로 비교했습니다. 줄 순서와 열 순서는 보지 않고, `3`과 `3.00`은 같다고 봤습니다. 이 기준을 테스트로 남깁니다. 같은 파일에 `QueryResult.toText`(모델에게 보여 주는 표 글)도 함께 시험합니다.

> 파일: `app/src/test/java/com/brunosong/springai/sql/SqlEvalTest.java`

```java
package com.brunosong.springai.sql;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.math.BigDecimal;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class SqlEvalTest {

    private static QueryResult rows(List<List<Object>> rows) {
        return new QueryResult("SELECT ...", List.of("a", "b"), rows, false);
    }

    @Test
    @DisplayName("줄 순서가 달라도 같다고 본다")
    void 줄_순서는_안_본다() {
        QueryResult gold = rows(List.of(List.of("노트북", 2L), List.of("모니터", 2L)));
        QueryResult got = rows(List.of(List.of("모니터", 2L), List.of("노트북", 2L)));

        assertThat(SqlEval.sameResult(gold, got)).isTrue();
    }

    @Test
    @DisplayName("열 순서가 달라도 같다고 본다")
    void 열_순서는_안_본다() {
        QueryResult gold = rows(List.of(List.of("노트북", 2L)));
        QueryResult got = rows(List.of(List.of(2L, "노트북")));

        assertThat(SqlEval.sameResult(gold, got)).isTrue();
    }

    @Test
    @DisplayName("숫자 모양(Long 3, BigDecimal 3.00)이 달라도 같다고 본다")
    void 숫자_모양은_안_본다() {
        assertThat(SqlEval.sameResult(rows(List.of(List.of(3L))), rows(List.of(List.<Object>of(new BigDecimal("3.00"))))))
                .isTrue();
    }

    @Test
    @DisplayName("값이 다르거나 줄 수가 다르면 다르다")
    void 값이_다르면_다르다() {
        assertThat(SqlEval.sameResult(rows(List.of(List.of(3L))), rows(List.of(List.of(4L))))).isFalse();
        assertThat(SqlEval.sameResult(rows(List.of(List.of(3L))), rows(List.of(List.of(3L), List.of(3L))))).isFalse();
    }

    @Test
    @DisplayName("QueryResult.toText: 잘렸으면 알리고, 0줄이면 값을 확인하라고 덧붙인다")
    void toText() {
        QueryResult cut = new QueryResult("SELECT ...", List.of("x"), List.of(List.of(1L)), true);
        QueryResult empty = new QueryResult("SELECT ...", List.of("x"), List.of(), false);

        assertThat(cut.toText()).isEqualTo("x\n1\n(1줄, 더 있지만 50줄에서 잘랐다)");
        assertThat(empty.toText()).startsWith("x\n(0줄)\n0줄이다.").contains("SELECT DISTINCT");
    }
}
```

#### 코드 읽기

```java
        assertThat(SqlEval.sameResult(rows(List.of(List.of(3L))), rows(List.of(List.<Object>of(new BigDecimal("3.00"))))))
                .isTrue();
```

`COUNT(*)`는 `Long`으로, `SUM`이나 나누기는 `BigDecimal`로 돌아오기 쉽습니다. 정답 SQL은 `COUNT(*)`를 쓰고 모델은 `SUM(1)`을 썼다면, 값은 같아도 자바 객체 모양이 다릅니다. 이걸 다르다고 보면 모델이 억울하게 틀린 걸로 채점됩니다. 테스트 이름에 그 사정을 적어 두었습니다.

```java
        assertThat(cut.toText()).isEqualTo("x\n1\n(1줄, 더 있지만 50줄에서 잘랐다)");
```

`toText`는 모델이 읽는 글입니다. 모델에게 "더 있다"를 알리는 문장이 빠지면, 모델은 50줄이 전부라고 믿고 틀린 합계를 말할 수 있습니다. 모델이 읽는 글도 이렇게 **정확한 모양으로** 못 박아 둡니다.

---

## 4. DB 겹 테스트: 권한과 한도

### 4-1. 궁금증: DB가 필요한 테스트는 어떻게 하나

1~3절은 DB 없이 됐습니다. 하지만 18장 안전장치의 둘째 겹(reader 계정 권한)과 셋째 겹(줄 수와 시간 한도)은 DB가 있어야 시험할 수 있습니다. 그렇다고 `@SpringBootTest`로 앱 전체를 띄우면 Gemini, Ollama, MCP 빈까지 다 뜹니다. 느리고, API 키가 필요합니다.

그래서 **테스트용 쇼핑몰 DB만** 따로 띄웁니다. H2 메모리 DB는 주소 하나로 바로 생기고 테스트가 끝나면 사라집니다. 앱이 뜰 때 `spring.sql.init`이 하던 일(`schema.sql`, `data.sql` 실행)을 테스트에서 손으로 합니다. 그리고 reader 계정으로 붙는 `JdbcTemplate`은 **앱의 `ShopDbConfig`를 그대로** 써서 만듭니다. 그래야 앱의 한도 설정까지 같이 시험됩니다.

### 4-2. TestShopDb: 테스트용 DB 도우미

여러 테스트 클래스가 같이 쓸 도우미입니다. 테스트 폴더에 만듭니다.

> 파일: `app/src/test/java/com/brunosong/springai/sql/TestShopDb.java`

```java
package com.brunosong.springai.sql;

import org.springframework.core.io.ClassPathResource;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.springframework.jdbc.datasource.init.ResourceDatabasePopulator;

import java.util.UUID;

/** 테스트마다 새 쇼핑몰 DB 를 띄우고, 에이전트가 쓰는 reader 계정으로 붙은 JdbcTemplate 을 돌려준다 */
final class TestShopDb {

    private TestShopDb() {}

    static JdbcTemplate reader() {
        // 이름을 매번 다르게: 같은 이름이면 앞 테스트의 DB 가 남아 있어 CREATE USER reader 가 겹친다
        String url = "jdbc:h2:mem:test_" + UUID.randomUUID();

        // 1) 관리자(sa)로 표와 데이터를 만든다. 앱이 뜰 때 spring.sql.init 이 하는 일
        ResourceDatabasePopulator init = new ResourceDatabasePopulator(
                new ClassPathResource("sql/schema.sql"), new ClassPathResource("sql/data.sql"));
        init.setSqlScriptEncoding("UTF-8");
        //    DB_CLOSE_DELAY=-1: 연결이 다 닫혀도 메모리 DB 를 지우지 않는다. 이 설정은 관리자만 줄 수 있다
        init.execute(new DriverManagerDataSource(url + ";DB_CLOSE_DELAY=-1", "sa", ""));

        // 2) reader 계정으로 붙는다. 앱이 쓰는 ShopDbConfig 를 그대로 쓴다 (한도까지 같이 시험된다)
        //    주소에 ;DB_CLOSE_DELAY 를 붙이면 "Admin rights are required" 로 실패한다. 앱 설정(shop.reader.url)도 그래서 맨 주소다
        return new ShopDbConfig().readerJdbc(url, "reader", "reader");
    }
}
```

#### 코드 읽기

```java
        String url = "jdbc:h2:mem:test_" + UUID.randomUUID();
```

DB 이름을 매번 다르게 짓습니다. 테스트는 같은 JVM 안에서 여러 번 돌아갑니다. 이름이 같으면 앞 테스트가 만든 DB가 남아 있어서 `CREATE TABLE`과 `CREATE USER reader`가 "이미 있다"로 실패합니다. 이름이 다르면 테스트마다 깨끗한 새 DB를 받습니다. 1-1에서 "JUnit은 테스트마다 객체를 새로 만든다"고 했는데, 필드에서 `TestShopDb.reader()`를 부르면 **테스트마다 새 DB**가 생기는 셈입니다.

```java
        init.execute(new DriverManagerDataSource(url + ";DB_CLOSE_DELAY=-1", "sa", ""));
```

H2 메모리 DB는 마지막 연결이 닫히면 사라집니다. 표를 만든 관리자 연결이 닫히는 순간 DB가 없어지면 곤란하니, `DB_CLOSE_DELAY=-1`로 "연결이 다 닫혀도 지우지 마라"고 합니다.

```java
        return new ShopDbConfig().readerJdbc(url, "reader", "reader");
```

여기서는 주소에 `;DB_CLOSE_DELAY=-1`을 **붙이지 않습니다.** 나도 처음에 붙였다가 이 오류를 만났습니다.

```
Admin rights are required for this operation
```

`DB_CLOSE_DELAY`는 DB 설정을 바꾸는 일이라 관리자만 할 수 있습니다. reader는 관리자가 아니니 주소에 그 설정이 붙어 있으면 연결부터 거절당합니다. 앱의 `shop.reader.url`이 `jdbc:h2:mem:shop`처럼 맨 주소인 것도 그래서입니다. 권한이 제대로 걸려 있다는 증거이기도 합니다.

### 4-3. ReaderAccountTest: 가드 없이 권한만으로

18-1 해 보기 2번에서 컨트롤러에 임시 엔드포인트를 만들어 확인했던 것입니다. 테스트로 옮기면 임시 코드를 만들었다 지울 필요가 없습니다.

> 파일: `app/src/test/java/com/brunosong/springai/sql/ReaderAccountTest.java`

```java
package com.brunosong.springai.sql;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import org.springframework.dao.DataAccessException;
import org.springframework.jdbc.core.JdbcTemplate;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

/** 둘째 겹: SqlGuard 없이 DB 권한만으로 막히는가 */
class ReaderAccountTest {

    private final JdbcTemplate reader = TestShopDb.reader();

    @Test
    @DisplayName("reader 는 허락한 표를 읽을 수 있다")
    void 허락한_표는_읽는다() {
        Integer n = reader.queryForObject("SELECT COUNT(*) FROM customers", Integer.class);

        assertThat(n).isEqualTo(9);
    }

    @ParameterizedTest(name = "[{index}] {0}")
    @ValueSource(strings = {
            "DELETE FROM orders",
            "UPDATE products SET price = 1",
            "DROP TABLE orders",
            "CREATE TABLE x (id INT)"
    })
    @DisplayName("가드를 거치지 않아도 reader 계정은 쓰기를 못 한다")
    void 쓰기는_권한이_막는다(String sql) {
        assertThatThrownBy(() -> reader.execute(sql))
                .isInstanceOf(DataAccessException.class)
                .hasMessageContaining("Not enough rights");
    }

    @Test
    @DisplayName("연락처 표는 권한을 주지 않았다")
    void 연락처_표는_못_읽는다() {
        assertThatThrownBy(() -> reader.queryForList("SELECT * FROM customer_contacts"))
                .isInstanceOf(DataAccessException.class)
                .hasMessageContaining("Not enough rights");
    }

    @Test
    @DisplayName("ShopDbConfig 가 줄 수·시간 한도를 건다 (18-1 4-4)")
    void 한도가_걸려_있다() {
        assertThat(reader.getMaxRows()).isEqualTo(SqlRunner.MAX_ROWS + 1);
        assertThat(reader.getQueryTimeout()).isEqualTo(5);
    }
}
```

#### 코드 읽기

```java
        assertThatThrownBy(() -> reader.execute(sql))
                .isInstanceOf(DataAccessException.class)
                .hasMessageContaining("Not enough rights");
```

`SqlGuard`를 거치지 않고 `JdbcTemplate.execute`로 바로 보냅니다. 첫째 겹을 일부러 빼고 **둘째 겹만** 시험하는 것입니다. 겹을 하나씩 따로 시험해야 "가드가 고장 나도 권한이 막는다"를 믿을 수 있습니다.

```java
        assertThat(reader.getMaxRows()).isEqualTo(SqlRunner.MAX_ROWS + 1);
        assertThat(reader.getQueryTimeout()).isEqualTo(5);
```

`ShopDbConfig`가 만든 `JdbcTemplate`에 18-1 4-4의 한도가 걸려 있는지 봅니다.

> [!important] 꼭 알고 가기: 지금 코드로 돌리면 이 테스트가 빨갛습니다
> 지금 `ShopDbConfig.readerJdbc()`는 `return new JdbcTemplate(ds);`로 끝납니다. 18-1 **4-4의 한도 네 줄이 빠져 있습니다.** 그래서 이 테스트를 돌리면 이렇게 실패합니다.
> ```
> expected: 51
>  but was: -1
> ```
> `-1`은 "한도 없음"입니다. 4-4절의 시간 한도 테스트도 함께 빨개집니다. 줄 수는 `SqlRunner`의 `while` 루프가 50줄에서 잘라 주니 `큰_결과는_자른다`는 통과하지만, **오래 도는 쿼리를 끊는 겹은 지금 없습니다.** 18-1 4-4의 "꼭 알고 가기"에서 "운영 DB라면 장애"라고 한 그 겹입니다.
> 테스트가 처음 돌자마자 한 일이, 문서를 따라 치다 빠뜨린 안전장치를 찾아낸 것입니다. 18-1 4-4대로 `ShopDbConfig`를 고치고 다시 돌리면 둘 다 초록이 됩니다.
> 읽고 나서 답할 수 있어야 하는 것:
> 1. 한도가 빠져 있었는데 `.http`로 확인할 때는 왜 눈치채지 못했을까요?
> 2. 줄 수 한도는 왜 하나가 빠져도 결과가 멀쩡해 보였나요?
> 3. 시간 한도가 없으면 실제로 어떤 일이 생기나요?

### 4-4. SqlRunnerTest: 검사, 실행, 자르기, 시간

`SqlRunner`는 가드 → reader 계정 실행 → 50줄 자르기를 한 번에 합니다. 겹들이 **이어져서** 제대로 일하는지 봅니다.

> 파일: `app/src/test/java/com/brunosong/springai/sql/SqlRunnerTest.java`

```java
package com.brunosong.springai.sql;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.dao.DataAccessException;

import java.time.LocalDate;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

class SqlRunnerTest {

    private final SqlRunner runner = new SqlRunner(new SqlGuard(), TestShopDb.reader());

    @Test
    @DisplayName("결과를 열 이름(소문자)과 줄로 담고, 날짜는 LocalDate 로 바꾼다")
    void 결과를_담는다() {
        QueryResult r = runner.run("SELECT name, joined_at FROM customers WHERE id = 1");

        assertThat(r.columns()).containsExactly("name", "joined_at");
        assertThat(r.rows()).containsExactly(List.of("김민준", LocalDate.of(2025, 3, 2)));
        assertThat(r.truncated()).isFalse();
    }

    @Test
    @DisplayName("가드에 걸리면 DB 에 가기 전에 Rejected")
    void 가드가_먼저_막는다() {
        assertThatThrownBy(() -> runner.run("DELETE FROM orders"))
                .isInstanceOf(SqlGuard.Rejected.class);
    }

    @Test
    @DisplayName("가드를 지나간 큰 결과는 50줄에서 자르고 truncated 로 알린다")
    void 큰_결과는_자른다() {
        QueryResult r = runner.run("SELECT * FROM SYSTEM_RANGE(1, 1000)");

        assertThat(r.rows()).hasSize(SqlRunner.MAX_ROWS);
        assertThat(r.truncated()).isTrue();
    }

    @Test
    @DisplayName("오래 도는 쿼리는 시간 한도(5초)가 끊는다 — 5초쯤 걸린다")
    void 오래_도는_쿼리는_끊긴다() {
        String slow = "SELECT COUNT(*) FROM SYSTEM_RANGE(1, 300000000) a WHERE MOD(a.X, 7) = 3";

        assertThatThrownBy(() -> runner.run(slow))
                .isInstanceOf(DataAccessException.class)
                .hasMessageContaining("canceled");
    }

    @Test
    @DisplayName("평가 세트의 정답 SQL 은 모두 가드를 지나 실제로 돈다")
    void 정답_SQL_은_모두_돈다() {
        for (SqlEval.Case c : SqlEval.CASES) {
            QueryResult r = runner.run(c.goldSql());
            assertThat(r.rows()).as(c.question()).isNotEmpty();
        }
    }
}
```

#### 코드 읽기

```java
        assertThat(r.rows()).containsExactly(List.of("김민준", LocalDate.of(2025, 3, 2)));
```

18-1에서 만든 `plain()`이 `java.sql.Date`를 `LocalDate`로 바꾸는지 봅니다. 이게 빠지면 JSON에서 날짜가 하루 전 UTC 시각으로 바뀌어 보인다고 18-1에서 이야기했습니다.

```java
        QueryResult r = runner.run("SELECT * FROM SYSTEM_RANGE(1, 1000)");
```

1-6에서 "가드를 지나간다"고 못 박은 바로 그 함수입니다. 가드는 지나가지만, 여기서 50줄로 잘리고 `truncated`가 `true`가 되는지 봅니다. 1-6과 이 테스트가 짝입니다. 하나는 "가드가 놓친다", 다른 하나는 "다음 겹이 받는다"를 말합니다.

```java
    void 오래_도는_쿼리는_끊긴다() {
        String slow = "SELECT COUNT(*) FROM SYSTEM_RANGE(1, 300000000) a WHERE MOD(a.X, 7) = 3";
```

18-1 해 보기 11번의 쿼리입니다. 한도가 있으면 약 5초 뒤 H2가 `Statement was canceled or the session timed out`으로 끊습니다. 그래서 이 테스트 하나가 전체 시간의 대부분(내가 쟀을 때 5.0초)을 먹습니다. 느린 테스트가 하나 있다는 걸 알아 둡니다.

```java
        for (SqlEval.Case c : SqlEval.CASES) {
            QueryResult r = runner.run(c.goldSql());
            assertThat(r.rows()).as(c.question()).isNotEmpty();
        }
```

평가 세트의 **정답 SQL이 정말 도는지** 봅니다. 정답이 틀리면 모델을 아무리 잘 만들어도 채점이 엉망이 됩니다. 표 이름을 바꾸거나 `SqlGuard`를 더 엄하게 고쳤을 때 정답 SQL이 막히면 여기서 걸립니다. `.as(c.question())`은 실패했을 때 어느 문제였는지 메시지에 붙여 줍니다.

---

## 5. SqlToolsTest: 모델에게 돌려주는 글

`SqlTools.runQuery`는 모델이 부르는 도구입니다. 예외를 던지지 않고 **글로** 돌려준다는 점이 중요합니다. 기초 02에서 봤듯이 도구 결과는 모델이 읽는 대본이 됩니다. 거절도, DB 오류도 모델이 읽고 고칠 수 있는 글이어야 합니다. 그리고 성공한 SQL은 `ranOk`에 기록해서, 18-3의 "돌려 본 SQL인가" 검사가 씁니다.

> 파일: `app/src/test/java/com/brunosong/springai/sql/SqlToolsTest.java`

```java
package com.brunosong.springai.sql;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.jdbc.core.JdbcTemplate;

import static org.assertj.core.api.Assertions.assertThat;

class SqlToolsTest {

    private final JdbcTemplate reader = TestShopDb.reader();
    private final SqlTools tools = new SqlTools(new SchemaReader(reader), new SqlRunner(new SqlGuard(), reader));

    @Test
    @DisplayName("성공한 쿼리는 표 모양 글로 돌려주고, 다듬은 SQL 로 기록한다")
    void 성공하면_기록한다() {
        String out = tools.runQuery("SELECT COUNT(*) AS n FROM customers WHERE city = '서울'");

        assertThat(out).isEqualTo("n\n3\n(1줄)");
        assertThat(tools.ranOk()).containsKey("SELECT COUNT(*) AS n FROM customers WHERE city = '서울'");
        assertThat(tools.attempts()).isEqualTo(1);
    }

    @Test
    @DisplayName("가드에 걸리면 예외 대신 '실행하지 않았다' 글을 모델에게 돌려준다")
    void 거절은_글로_돌려준다() {
        String out = tools.runQuery("SELECT * FROM customer_contacts");

        assertThat(out).startsWith("실행하지 않았다: 허락되지 않은 표");
        assertThat(tools.ranOk()).isEmpty();
        assertThat(tools.attempts()).isEqualTo(1);    // 실패도 횟수에는 센다
    }

    @Test
    @DisplayName("DB 오류는 고치는 법과 함께 글로 돌려준다")
    void DB_오류는_고치는_법과_함께() {
        String out = tools.runQuery("SELECT naem FROM customers");

        assertThat(out).startsWith("실행 오류:").contains("NAEM").contains("describeTable");
        assertThat(tools.ranOk()).isEmpty();
    }

    @Test
    @DisplayName("normalize: 공백과 끝의 ; 차이를 없앤다")
    void normalize() {
        assertThat(SqlTools.normalize("  SELECT  *\n  FROM orders ;; ")).isEqualTo("SELECT * FROM orders");
    }

    @Test
    @DisplayName("listTables 는 허락한 표만 보여 준다 (연락처 표는 안 보인다)")
    void 허락한_표만_보인다() {
        String out = tools.listTables();

        assertThat(out).contains("customers", "orders", "order_items", "products")
                .doesNotContain("customer_contacts");
    }
}
```

#### 코드 읽기

```java
        assertThat(out).isEqualTo("n\n3\n(1줄)");
        assertThat(tools.ranOk()).containsKey("SELECT COUNT(*) AS n FROM customers WHERE city = '서울'");
```

모델이 받는 글의 모양과, 기록이 남는지를 같이 봅니다. 기록의 키는 `normalize`한 SQL입니다. 이 기록이 있어야 나중에 모델이 "이 SQL로 답했다"고 할 때 정말 돌려 봤는지 확인할 수 있습니다.

```java
        assertThat(tools.attempts()).isEqualTo(1);    // 실패도 횟수에는 센다
```

거절된 쿼리도 횟수에 셉니다. 18-3에서 "쿼리 몇 번 만에 답했나"를 볼 때 실패까지 세야 에이전트가 얼마나 헤맸는지 보이기 때문입니다.

---

## 6. 가짜 모델로 SqlAgent 검사 시험하기

### 6-1. 궁금증

18-3에서 가장 공들인 부분은 `SqlAgent`의 검사였습니다. 모델이 돌려 보지도 않은 SQL로 "모니터는 24대"라고 답하면, 코드가 그 SQL을 대신 돌리고, 결과를 주고 답을 다시 쓰게 하고, 그래도 결과에 없는 숫자를 말하면 모델의 답 대신 `NOT_VERIFIED`를 내보냈습니다.

이걸 진짜 모델로 확인하려면 모델이 마침 지어내 주기를 기다려야 합니다. 잘 지어내지 않는 날에는 확인할 수가 없습니다. **원하는 실수를 원하는 때에** 하게 할 방법이 필요합니다.

### 6-2. 같이 생각해 보기

기초 01과 02에서 모델은 "대본을 받아 글을 돌려주는 함수"였습니다. 그렇다면 모델 자리에 **정해 둔 글을 순서대로 돌려주는 함수**를 넣어도 우리 코드는 차이를 모릅니다. Spring AI에서 모델 자리는 `ChatModel` 인터페이스입니다. 메서드 `call(Prompt)` 하나만 채우면 됩니다.

`ChatClient.create(가짜)`로 클라이언트를 만들어 `SqlAgent.ask`에 넘기면, `SqlAgent`는 진짜 모델과 이야기한다고 믿고 평소처럼 일합니다. 프롬프트를 만들고, `.entity(SqlAnswer.class)`로 JSON을 읽고, 검사를 합니다. 우리는 가짜가 돌려줄 답만 정해 두면 됩니다.

### 6-3. FakeChatModel

> 파일: `app/src/test/java/com/brunosong/springai/sql/FakeChatModel.java`

```java
package com.brunosong.springai.sql;

import org.springframework.ai.chat.messages.AssistantMessage;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.ai.chat.model.Generation;
import org.springframework.ai.chat.prompt.Prompt;

import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;

/** 진짜 모델 대신, 정해 둔 답을 순서대로 돌려주는 가짜. 받은 프롬프트는 모아 둔다 */
class FakeChatModel implements ChatModel {

    private final Deque<String> replies;
    final List<Prompt> prompts = new ArrayList<>();

    FakeChatModel(String... replies) {
        this.replies = new ArrayDeque<>(List.of(replies));
    }

    @Override
    public ChatResponse call(Prompt prompt) {
        prompts.add(prompt);
        if (replies.isEmpty()) throw new IllegalStateException("준비한 답보다 더 많이 불렀다 (" + prompts.size() + "번째)");
        return new ChatResponse(List.of(new Generation(new AssistantMessage(replies.removeFirst()))));
    }
}
```

#### 코드 읽기

```java
        return new ChatResponse(List.of(new Generation(new AssistantMessage(replies.removeFirst()))));
```

기초 01 6절에서 본 응답 JSON(`candidates[0].content.parts[0].text`)을 Spring AI는 이 모양의 객체로 바꾼다고 했습니다. 가짜는 그 객체를 직접 만듭니다. `ChatResponse` 안에 `Generation`이, 그 안에 `AssistantMessage`가 있습니다. `chatResponse.getResult().getOutput().getText()`가 이 글을 꺼냅니다.

```java
    final List<Prompt> prompts = new ArrayList<>();
```

받은 프롬프트를 모아 둡니다. "모델을 몇 번 불렀나", "무엇을 보냈나"를 테스트에서 확인할 수 있습니다.

```java
        if (replies.isEmpty()) throw new IllegalStateException("준비한 답보다 더 많이 불렀다 (" + prompts.size() + "번째)");
```

준비한 답보다 많이 부르면 바로 실패합니다. 코드가 예상보다 모델을 더 부르는 것(루프가 안 끝나는 것)도 테스트로 잡을 수 있습니다.

### 6-4. SqlAgentTest

먼저 정답을 알아야 합니다. 테스트 DB에서 이 질문의 정답 SQL을 돌리면 **6**이 나옵니다. 18장 첫머리에서 "실제로는 6대인데 24대라고 했다"던 바로 그 질문입니다.

> 파일: `app/src/test/java/com/brunosong/springai/sql/SqlAgentTest.java`

```java
package com.brunosong.springai.sql;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.jdbc.core.JdbcTemplate;

import static org.assertj.core.api.Assertions.assertThat;

/** 모델 없이 SqlAgent 의 "답 검사"만 시험한다. 모델 자리에 FakeChatModel 을 넣는다 */
class SqlAgentTest {

    private static final String QUESTION = "모니터는 지금까지 몇 대 팔렸어? 취소된 주문은 빼고";
    private static final String SQL = "SELECT SUM(i.quantity) FROM order_items i JOIN orders o ON o.id = i.order_id "
            + "JOIN products p ON p.id = i.product_id WHERE p.category = '모니터' AND o.status <> 'CANCELLED'";

    private final JdbcTemplate reader = TestShopDb.reader();
    private final SqlAgent agent = new SqlAgent(new SchemaReader(reader), new SqlRunner(new SqlGuard(), reader));

    @Test
    @DisplayName("돌려 보지 않은 SQL 로 지어낸 답 → 코드가 대신 돌리고, 결과로 다시 쓴 답만 내보낸다")
    void 지어낸_답을_고친다() {
        FakeChatModel model = new FakeChatModel(
                "{\"answer\": \"모니터는 24대 팔렸습니다.\", \"sql\": \"" + SQL + "\"}",   // 1번: 도구를 안 부르고 지어냄
                "모니터는 6대 팔렸습니다.");                                              // 2번: 결과를 받고 다시 쓴 답

        SqlAgent.Result r = agent.ask(ChatClient.create(model), QUESTION);

        assertThat(r.verified()).isTrue();
        assertThat(r.retried()).isTrue();
        assertThat(r.answer()).isEqualTo("모니터는 6대 팔렸습니다.");
        assertThat(r.queries()).isEqualTo(1);                 // 모델이 아니라 코드가 한 번 돌렸다
        assertThat(model.prompts).hasSize(2);
    }

    @Test
    @DisplayName("다시 써도 결과에 없는 숫자를 말하면 모델의 답 대신 NOT_VERIFIED")
    void 끝까지_지어내면_막는다() {
        FakeChatModel model = new FakeChatModel(
                "{\"answer\": \"모니터는 24대 팔렸습니다.\", \"sql\": \"" + SQL + "\"}",
                "모니터는 24대 팔렸습니다.");

        SqlAgent.Result r = agent.ask(ChatClient.create(model), QUESTION);

        assertThat(r.verified()).isFalse();
        assertThat(r.answer()).isEqualTo(SqlAgent.NOT_VERIFIED);
        assertThat(r.modelAnswer()).contains("24");
        assertThat(r.problem()).contains("[24]").contains("쿼리 결과에 없다");
    }

    @Test
    @DisplayName("JSON 이 아닌 답이 두 번 오면 NOT_VERIFIED")
    void JSON_이_아니면_막는다() {
        FakeChatModel model = new FakeChatModel("모니터는 6대예요!", "음… 6대?");

        SqlAgent.Result r = agent.ask(ChatClient.create(model), QUESTION);

        assertThat(r.verified()).isFalse();
        assertThat(r.answer()).isEqualTo(SqlAgent.NOT_VERIFIED);
        assertThat(r.problem()).isEqualTo("답을 JSON 으로 읽지 못했다");
    }
}
```

#### 코드 읽기

```java
        FakeChatModel model = new FakeChatModel(
                "{\"answer\": \"모니터는 24대 팔렸습니다.\", \"sql\": \"" + SQL + "\"}",   // 1번: 도구를 안 부르고 지어냄
                "모니터는 6대 팔렸습니다.");                                              // 2번: 결과를 받고 다시 쓴 답
```

가짜의 각본입니다. 첫 번째 답은 도구를 한 번도 부르지 않고 SQL과 지어낸 숫자를 바로 써낸 JSON입니다. 18장에서 작은 모델이 실제로 하던 짓입니다. `SqlAgent`는 이걸 `SqlAnswer`로 읽은 뒤 검사 ①에서 "실행한 적이 없다"로 떨어뜨립니다. 그리고 길 ①로 갑니다. 코드가 그 SQL을 `runQuery`로 대신 돌리고(여기서 실제 H2가 6을 돌려줍니다), 결과를 붙여 `ANSWER_ONLY` 프롬프트로 모델을 한 번 더 부릅니다. 그때 가짜가 두 번째 답 "6대"를 돌려줍니다.

```java
        assertThat(r.verified()).isTrue();
        assertThat(r.retried()).isTrue();
        assertThat(r.answer()).isEqualTo("모니터는 6대 팔렸습니다.");
        assertThat(r.queries()).isEqualTo(1);                 // 모델이 아니라 코드가 한 번 돌렸다
        assertThat(model.prompts).hasSize(2);
```

확인이 다섯 줄입니다. 검사를 통과했고, 한 번 더 했고, 사용자에게는 고친 답이 나갔습니다. 쿼리는 한 번 돌았는데, 모델이 아니라 코드가 돌렸습니다. 모델은 정확히 두 번 불렸습니다. 18-3에서 그림으로 그렸던 흐름이 이 다섯 줄로 못 박혔습니다.

`끝까지_지어내면_막는다`는 두 번째 답도 "24대"인 각본입니다. 이번엔 검사 ③(숫자 검사)에서 떨어지고, 사용자에게는 `NOT_VERIFIED`가 나갑니다. 모델의 원래 답은 `modelAnswer`에 비교용으로만 남습니다. `JSON_이_아니면_막는다`는 모델이 JSON 대신 수다를 떠는 각본입니다. 18-3에서 작은 모델이 JSON 뒤에 찌꺼기를 붙이던 경우를 흉내 냅니다.

이 테스트들이 할 수 없는 것도 분명히 해 둡니다. 가짜는 도구를 부르지 않으니 **에이전트 루프(표 보기 → 쿼리 → 고치기)**는 시험하지 않습니다. 그리고 **진짜 모델이 6을 맞히는지**도 시험하지 않습니다. 그건 18-3의 평가 세트가 할 일입니다. 이 테스트가 지키는 건 "모델이 무슨 답을 하든, **검사를 통과한 답만** 사용자에게 간다"는 규칙입니다.

> [!important] 꼭 알고 가기: 모델의 실수를 재현할 수 있어야 막는 코드를 믿을 수 있습니다
> 지어낸 답을 막는 코드는 **모델이 지어낼 때만** 일합니다. 진짜 모델로는 그 순간을 원할 때 만들 수 없으니, 막는 코드가 정말 일하는지 확인할 기회가 거의 없습니다. 가짜 모델은 그 순간을 각본으로 만듭니다. 18장 검사 세 가지(돌려 봤나, 다시 돌아가나, 숫자가 있나)는 모두 이렇게 각본 하나씩으로 시험할 수 있습니다.
> 읽고 나서 답할 수 있어야 하는 것:
> 1. `FakeChatModel`을 넣어도 `SqlAgent`가 진짜 모델과 똑같이 일하는 이유를 기초 01의 말로 설명해 봅니다.
> 2. `지어낸_답을_고친다`에서 `r.queries()`가 1인데, 그 쿼리는 누가 돌렸나요?
> 3. 이 테스트들이 통과해도 "에이전트가 잘 답한다"고 말할 수 없는 이유는?

---

## 7. 다 돌려 보기

이제 `sql` 패키지의 테스트를 한꺼번에 돌립니다.

```
./gradlew :app:test --tests 'com.brunosong.springai.sql.*'
```

18-1 4-4의 한도를 넣은 코드로 돌렸을 때의 결과입니다.

| 테스트 클래스 | 개수 | 결과 | 걸린 시간 |
|---|---|---|---|
| `SqlGuardTest` (`BareName` 5개 포함) | 34 | 모두 통과 | 1초 안 |
| `NumberCheckTest` | 4 | 모두 통과 | 1초 안 |
| `SqlEvalTest` | 5 | 모두 통과 | 1초 안 |
| `ReaderAccountTest` | 7 | 모두 통과 | 1초 안 |
| `SqlRunnerTest` | 5 | 모두 통과 | 약 5초 (시간 한도 테스트) |
| `SqlToolsTest` | 5 | 모두 통과 | 1초 안 |
| `SqlAgentTest` | 3 | 모두 통과 | 1초 안 |

모두 63개입니다. 4-4의 한도를 넣기 전에는 `ReaderAccountTest`의 한도 테스트와 `SqlRunnerTest`의 시간 한도 테스트, 두 개가 빨갛습니다.

앞으로 `SqlGuard`나 검사 코드를 고칠 때는 이 명령을 먼저 돌립니다. 초록이면 18장에서 쌓은 겹이 아직 다 서 있다는 뜻입니다.

---

## 정리

18장에서 쌓은 안전장치를 겹마다 테스트로 못 박았습니다. `SqlGuard`는 막을 것과 지나갈 것을 목록으로 시험했고, "함수는 지나간다"는 구멍까지 테스트로 남겼습니다. DB 권한과 한도는 테스트용 H2를 띄워 가드 없이 따로 시험했습니다. 그리고 테스트를 처음 돌리자마자, 따라 치다 빠뜨린 시간 한도를 찾아냈습니다.

모델이 하는 일은 테스트하지 않았습니다. 대신 모델 자리에 가짜를 넣어서, 모델이 지어낸 답을 우리 검사가 걸러 내는지를 각본으로 시험했습니다. 모델이 무엇을 하는지는 **평가**로 재고, 우리 코드가 무엇을 하는지는 **테스트**로 못 박습니다. 이 둘을 나눠 생각하는 게 이 문서의 요점입니다.

---

## 자주 하는 실수
**테스트를 `src/main`에 만듭니다.** JUnit을 찾지 못해서 앱 전체가 컴파일되지 않습니다. 테스트는 `app/src/test/java/...` 아래, 같은 패키지 이름으로 만듭니다.

**예외 테스트에서 람다를 빼먹습니다.** `assertThatThrownBy(guard.check(sql))`처럼 쓰면 컴파일되지 않거나, 예외가 테스트 밖으로 튑니다. `() -> guard.check(sql)`로 감쌉니다.

**예외가 났다는 것만 확인합니다.** 엉뚱한 예외로 막혀도 통과합니다. 예외 종류와 메시지 조각까지 확인합니다.

**SQL을 `@CsvSource`에 넣습니다.** 작은따옴표와 쉼표가 망가집니다. `@MethodSource`를 씁니다.

**테스트 DB 이름을 고정합니다.** 두 번째 테스트에서 "이미 있다" 오류가 납니다. 이름에 `UUID`를 붙입니다.

**reader 주소에 `;DB_CLOSE_DELAY=-1`을 붙입니다.** `Admin rights are required`로 연결이 실패합니다. 관리자 주소에만 붙입니다.

**단위 테스트에서 진짜 모델을 부릅니다.** 느리고, 돈이 들고, 결과가 흔들려서 가끔 실패하는 테스트가 됩니다. 모델 자리에는 가짜를 넣고, 모델 실력은 평가 세트로 잽니다.

---

## 확인 문제
**1.** `@Test`와 `@ParameterizedTest`의 차이는? 1-3에서 `@ValueSource`에 SQL 여덟 개를 넣으면 테스트는 몇 번 도나요?

<details>
<summary>정답</summary>

`@Test`는 파라미터 없이 한 번 도는 테스트입니다. `@ParameterizedTest`는 파라미터를 받고, 입력 목록의 개수만큼 돌아갑니다. 여덟 개를 넣으면 여덟 번 돌고, 결과 창에 여덟 줄이 따로 보입니다.

</details>

**2.** 1-6의 "알려진 구멍" 테스트는 구멍이 **있다**는 걸 통과로 못 박습니다. 이 테스트가 쓸모 있는 이유 두 가지는?

<details>
<summary>정답</summary>

첫째, "가드는 함수를 막지 않으니 한도가 꼭 필요하다"는 사실을 코드로 남깁니다. 한도를 지우려는 사람에게 경고가 됩니다. 둘째, 나중에 가드가 함수까지 막도록 바뀌면 이 테스트가 빨개져서 동작이 바뀌었다는 걸 알려 줍니다. 그때 테스트를 새 동작에 맞게 고치면 됩니다.

</details>

**3.** `ReaderAccountTest`는 `SqlGuard`를 거치지 않고 `reader.execute(sql)`로 바로 보냅니다. 왜 일부러 가드를 빼고 시험하나요?

<details>
<summary>정답</summary>

겹을 하나씩 따로 시험해야 "한 겹이 고장 나도 다음 겹이 막는다"를 믿을 수 있기 때문입니다. 가드를 거치면 가드가 먼저 막아 버려서, DB 권한이 제대로 걸려 있는지는 알 수 없습니다.

</details>

**4.** `SqlAgentTest`의 `지어낸_답을_고친다`에서 `FakeChatModel`에 답을 하나만 준비하면 어떻게 될까요?

<details>
<summary>정답</summary>

첫 답이 검사에서 떨어진 뒤 `SqlAgent`가 `ANSWER_ONLY` 프롬프트로 모델을 한 번 더 부릅니다. 그때 가짜에 남은 답이 없어서 `IllegalStateException("준비한 답보다 더 많이 불렀다 (2번째)")`가 납니다. 테스트는 실패하고, 메시지로 "코드가 모델을 두 번 부른다"는 걸 알 수 있습니다.

</details>

**5.** 이 문서의 테스트 63개가 모두 초록이라도 "SQL 에이전트가 잘 답한다"고 말할 수 없는 이유는? 그건 무엇으로 재나요?

<details>
<summary>정답</summary>

테스트는 우리가 규칙을 정한 코드(가드, 권한, 한도, 숫자 검사, 검사 흐름)만 시험합니다. 모델이 질문을 맞는 SQL로 바꾸는지는 시험하지 않습니다. 그건 18-3 실습 6의 평가 세트로, 정답 SQL과 결과를 비교한 합격률로 잽니다.

</details>

---

## 체크리스트

- [ ] `app/src/test/java/com/brunosong/springai/sql/`에 테스트를 만들었습니다 (`src/main` 아님)
- [ ] 1-1의 테스트를 일부러 깨 보고 빨간 메시지를 읽었습니다
- [ ] 1-8 문제지를 먼저 손으로 채우고, 목록에 넣어 돌려서 맞춰 봤습니다
- [ ] 일부러 깨 보기 세 가지를 해 보고 원래대로 돌려 두었습니다
- [ ] `TestShopDb`로 테스트용 DB를 띄웠습니다
- [ ] `ReaderAccountTest`를 돌려서 한도 테스트가 빨간 것을 보고, 18-1 4-4로 `ShopDbConfig`를 고쳐 초록으로 만들었습니다
- [ ] `SqlAgentTest`의 각본을 바꿔 보며(두 번째 답을 "24대"로 등) 결과가 어떻게 달라지는지 봤습니다
- [ ] `./gradlew :app:test --tests 'com.brunosong.springai.sql.*'`로 63개를 한 번에 돌렸습니다

---

## 내가 부딪힌 것

> 직접 해 보면서 막힌 것, 문서와 다르게 나온 것을 적어 둡니다.

- 

---

## 다음으로

18장은 여기까지입니다. 면접 준비는 [[Spring AI 18-4 면접 질문]]으로 갑니다. 이 문서를 하고 나면 18-4의 "어떻게 검증했나요?" 같은 질문에 "겹마다 테스트를 두었고, 모델 자리에 가짜를 넣어 검사 흐름을 시험했다"고 답할 수 있습니다.

다음 장은 [[Spring AI 19 고객지원 에이전트]]입니다. 18장 에이전트는 읽기만 했습니다. 19장 에이전트는 고객 화면에서 환불을 신청합니다.

← 이전 [[Spring AI 18-3 답 검사와 평가]] | 개요 [[Spring AI 18 텍스트 SQL 에이전트]] | 다음 장 [[Spring AI 19 고객지원 에이전트]]
