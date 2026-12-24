# Spring AI 18-3 답 검사와 평가

> [[Spring AI 18 텍스트 SQL 에이전트]]의 **실습 5~6**: 답이 정말 쿼리 결과에서 나왔는지 코드로 검사하기, 떨어지면 한 번 더 시키기, 정답 SQL과 결과를 비교하는 평가 세트
> 패키지: `com.brunosong.springai.sql`
> 전체 목차: [[Spring AI 학습 로드맵]]

### 이 문서에서 하는 일

18-2를 끝내면 SQL 에이전트가 생깁니다. 표를 보고, SQL을 쓰고, 오류가 나면 고칩니다. 그런데 18-2 마지막 해 보기에서 이상한 장면을 봤을 것입니다. 모델이 도구를 한 번도 부르지 않고 "24대 팔렸습니다"라고 답했습니다. 정답은 6대였습니다.

그러니 질문은 이것입니다. **"지금 에이전트는 없는 사실을 지어낼 수 있나?"** 답은 "그렇다"입니다. 프롬프트에 "결과에 나온 값으로만 답하라"고 써 두었지만, 그건 부탁일 뿐입니다. 모델이 어겨도 막는 코드가 없습니다.

이 문서는 그 구멍을 코드로 막습니다. 실습 5에서는 모델의 답을 사용자에게 보여 주기 전에 세 가지를 검사하고, 떨어지면 한 번 더 시키고, 그래도 떨어지면 답을 숨깁니다. 실습 6에서는 정답을 아는 질문 10개로 에이전트를 채점합니다. 검사로는 잡을 수 없는 실수가 있기 때문입니다.

### 지금 어디?

```mermaid
flowchart LR
    D["DB + 읽기 전용 계정<br><small>실습 1</small>"] --> G
    G["SQL 검사 + 한도<br><small>실습 2</small>"] --> O
    G --> A
    O["한 번에 SQL<br><small>실습 3</small>"]
    A["SQL 에이전트<br><small>실습 4</small>"] --> C
    C["답 검사 + 한 번 더<br><small>실습 5</small>"] --> E
    E["평가 세트<br><small>실습 6</small>"]

    classDef now fill:#fde68a,stroke:#f59e0b,color:#111,stroke-width:3px
    class C,E now
```

노란 칸이 이 문서에서 만드는 부분입니다.

### 클래스가 자라는 순서

| 단계 | 새로 만드는 것 | 이미 있는 것을 바꾸기 | 끝나면 되는 것 |
|---|---|---|---|
| 실습 5 (7-3) | `NumberCheck` | | |
| 실습 5 (7-4) | | `SqlAgent` → **통째로 바꾸기** | `GET /sql/ask`가 검사된 답을 줍니다 |
| 실습 6 (8-1) | `SqlEval` | | |
| 실습 6 (8-2) | | `SqlController` → `/sql/eval` 더하기 | `GET /sql/eval` |

`SqlTools`, `SqlAnswer`는 18-2에서 만든 그대로 씁니다. 손대지 않습니다.

---

## 7. 실습 5: 답 검사와 한 번 더

### 7-0. 왜 검사하나: 모델은 숫자를 지어낸다

18-2의 에이전트는 모델이 쓴 답을 그대로 사용자에게 돌려줬습니다. 이 문서를 만들면서 그렇게 돌려 보니 이런 답이 나왔습니다. 전부 실제로 나온 것입니다.

| 질문 | 모델 답 | 실제 | 무엇이 문제였나 |
|---|---|---|---|
| 모니터 몇 대? | "24대" | 6대 | 도구를 **한 번도** 안 부르고 표, 열, 숫자를 전부 지어냄 |
| 모니터 몇 대? (한 번 더) | "4대" | 6대 | **SQL은 맞게 썼는데 돌리지 않고** 숫자를 지어냄 |
| 배송 완료 몇 건? | "3건" | 8건 | 같은 모양. SQL만 써 놓고 안 돌림 |

세 답을 나란히 보면 공통점이 하나 있습니다. **숫자가 그럴듯합니다.** "24대", "4대", "3건" 모두 쇼핑몰에서 나올 법한 숫자입니다. 오류 메시지도 없습니다. 사용자는 이 답을 의심할 이유가 없습니다.

텍스트→SQL에서 가장 무서운 실패가 바로 이것입니다. SQL이 틀려서 오류가 나면 차라리 낫습니다. 누구나 틀린 걸 압니다. 하지만 **틀린 숫자를 자신 있게 말하면** 아무도 모릅니다. 그 숫자는 그대로 보고서에 붙습니다.

두 번째 줄이 특히 흥미롭습니다. 모델은 SQL을 제대로 썼습니다. 그런데 그 SQL을 `runQuery`로 돌리지 않았습니다. 돌렸다면 6이 나왔을 것입니다. 모델은 "이 SQL을 돌리면 아마 이쯤 나오겠지"라고 짐작해서 숫자를 썼습니다. 작은 모델이 특히 자주 하는 실수입니다.

그렇다면 어떻게 막을까요? 프롬프트를 더 세게 쓰는 건 답이 아닙니다. 이미 "답은 runQuery 결과에 나온 값으로만 쓴다"고 분명히 썼습니다. 그래도 어겼습니다. **부탁이 안 통하면 코드로 확인해야 합니다.**

> [!summary] 이 절에서 기억할 것
> 모델은 SQL을 돌리지도 않고 그럴듯한 숫자를 지어낼 수 있습니다. 오류가 없어서 사용자는 알아채지 못합니다. 프롬프트로는 막을 수 없으니, 코드가 답을 확인해야 합니다.

### 7-1. 검사 세 가지: 예시 하나로 따라가기

#### 무엇을 확인하면 될까

모델이 낸 최종 답은 `{answer, sql}` 두 칸입니다. "이 SQL로 구했더니 답은 이렇다"는 뜻입니다. 이 말이 사실인지 확인하려면 무엇을 보면 될까요? 사람이 동료의 보고를 확인한다고 생각해 봅니다.

먼저 **"그 SQL, 정말 돌려 봤어?"**라고 물을 것입니다. 다행히 우리는 이걸 물어볼 필요가 없습니다. 18-2에서 만든 `SqlTools`가 `runQuery`에 성공한 쿼리를 `ranOk`에 다 적어 두고 있습니다. 답에 적힌 SQL이 그 기록에 있는지만 보면 됩니다.

다음으로 **"그 결과, 나도 좀 보자"**라고 할 것입니다. 코드가 그 SQL을 직접 한 번 더 돌립니다. 이렇게 얻은 결과 표는 모델의 말이 아니라 DB가 준 진짜 값입니다. 사용자 화면에도 이 표를 같이 보여 줍니다.

마지막으로 **"답에 쓴 숫자가 그 결과에 있어?"**를 봅니다. 결과는 6인데 답에 "4대"라고 쓰여 있으면 틀린 것입니다.

| 검사           | 묻는 것                                      |
| ------------ | ----------------------------------------- |
| ① 돌려 본 SQL인가 | 답에 적은 SQL이 **루프 안에서 성공한 쿼리** 중에 있나        |
| ② 다시 돌리기     | 코드가 그 SQL을 돌린 **진짜 결과**를 얻습니다 (화면에도 보여 줍니다) |
| ③ 숫자 검사      | 답에 나온 숫자가 결과(또는 질문)에 있나                   |

①은 리서치 에이전트에서 "이 출처, 정말 읽은 페이지인가?"를 확인한 것과 같은 생각입니다. 모델이 "봤다"고 하는 것을 도구가 남긴 기록과 맞춰 봅니다.

#### 예시로 따라가 보자

질문은 **"모니터는 지금까지 몇 대 팔렸어? 취소된 주문은 빼고"**입니다. gemma4가 실제로 낸 첫 답은 이렇습니다.

```json
{ "answer": "취소되지 않은 주문 중에서 모니터는 총 4대가 팔렸습니다.",
  "sql": "SELECT SUM(oi.quantity) FROM order_items oi JOIN orders o ON oi.order_id = o.id JOIN products p ON oi.product_id = p.id WHERE p.category = '모니터' AND o.status != 'CANCELLED'" }
```

SQL만 보면 흠잡을 데가 없습니다. 그런데 루프에서 부른 도구를 보면 `listTables` → `describeTable(orders)` → `describeTable(order_items)` → `describeTable(products)`에서 **끝났습니다.** `runQuery`는 한 번도 없습니다. 표는 꼼꼼히 봤는데 정작 쿼리는 안 돌린 것입니다.

**0단계: 도구가 들고 있는 기록.** 검사를 시작할 때 `SqlTools`의 기록은 이렇습니다.

| `tools.ranOk()` (성공한 쿼리) | `tools.attempts()` |
| ------------------------ | ------------------ |
| `{}` (비어 있음)             | 0                  |

**검사 ①: 돌려 본 SQL인가요?** 답의 SQL을 다듬어서(`normalize`) 기록에서 찾습니다.

```
normalize(답의 sql) = "SELECT SUM(oi.quantity) FROM order_items oi JOIN ... != 'CANCELLED'"
ranOk 안에 있나?   → 없다 (ranOk 가 비어 있다)
→ 실패: "답에 적은 SQL 을 runQuery 로 실행한 적이 없다"  (notRun = true)
```

떨어졌습니다. 이제 "4대"는 믿을 수 없는 숫자입니다. 그럼 바로 "모르겠다"고 할까요? 아깝습니다. SQL은 멀쩡해 보이니까. 그래서 **한 번 더** 기회를 줍니다.

#### 한 번 더, 길 ①: 코드가 대신 돌린다

떨어진 이유를 생각해 봅니다. "SQL이 틀렸다"가 아니라 **"SQL을 안 돌렸다"**입니다. 그렇다면 모델에게 처음부터 다시 시킬 필요가 있을까요? 표 보기부터 다시 하면 모델을 5~10번 더 불러야 합니다.

더 간단한 방법이 있습니다. **코드가 그 SQL을 대신 돌리면 됩니다.** `runQuery`는 그냥 자바 메서드라서 모델이 아니라 코드가 불러도 됩니다. 위험하지도 않습니다. 코드가 부르든 모델이 부르든, SQL은 SqlGuard, 읽기 전용 계정, 한도를 똑같이 지납니다.

```
tools.runQuery(답의 sql)
  → SqlGuard 통과 → reader 계정으로 실행
  → "sum(oi.quantity)\n6\n(1줄)"
  → ranOk 에 기록됨
```

6이 나왔습니다. 이제 모델에게 남은 일은 이 결과를 문장으로 바꾸는 것뿐입니다. 그래서 이번에는 **도구를 주지 않고** 모델을 딱 한 번 부릅니다. 결과를 손에 쥐여 줬으니 다른 데로 샐 길이 없습니다.

```
system: 질문과, 그 질문에 답하려고 실행한 SQL 의 결과가 주어진다. 결과에 있는 값만 써서 …
user:   질문: 모니터는 지금까지 몇 대 팔렸어? 취소된 주문은 빼고
        SQL: SELECT SUM(oi.quantity) …
        결과:
        sum(oi.quantity)
        6
        (1줄)
→ "모니터는 지금까지 총 6대가 팔렸습니다."
```

**다시 검사.** 새 답으로 세 검사를 다시 합니다.

| 검사 | 값 | 결과 |
|---|---|---|
| ① 돌려 본 SQL인가 | `ranOk`에 있습니다 (코드가 방금 돌림) | 통과 |
| ② 다시 돌리기 | `runner.run(sql)` → `[[6]]` | 통과 (이 결과를 응답의 `result`로 보여 줍니다) |
| ③ 숫자 검사 | 답의 숫자 `[6]` ⊆ 결과와 질문의 숫자 `{6, 1}` | 통과 |

→ `verified: true`, `answer: "모니터는 지금까지 총 6대가 팔렸습니다."`

(이 6대 답은 최종 버전으로 평가 세트를 돌렸을 때 실제로 나온 답입니다. 다만 그때는 첫 루프에서 바로 `runQuery`를 불러서 한 번 더 없이 통과했습니다. 같은 질문도 돌릴 때마다 가는 길이 다릅니다.)

#### 한 번 더, 길 ②: 코드가 돌려도 안 될 때

모든 경우가 이렇게 쉽지는 않습니다. 모델이 없는 표 이름(`customer`)으로 SQL을 썼다면 어떨까요? 코드가 대신 돌려도 SqlGuard에 막힙니다. SQL 자체가 틀렸으니 코드가 해 줄 수 있는 게 없습니다.

이때는 모델에게 다시 시켜야 합니다. 그냥 "다시 해"가 아니라 **왜 떨어졌는지를 질문 뒤에 붙여서** 루프를 한 번 더 돌립니다.

```
(앞선 답이 검사에서 떨어졌다: 답에 적은 SQL 을 실행해 보니 — 실행하지 않았다: 허락되지 않은 표: [customer] (쓸 수 있는 표: [...])
 표와 열을 describeTable 로 확인하고, runQuery 로 실행해 본 결과로만 다시 답하라.)
```

모델은 이 글을 읽고 무엇이 틀렸는지 압니다. 표 이름을 확인하고, 이번에는 쿼리도 돌릴 것입니다. 물론 또 안 할 수도 있습니다.

#### 그래도 떨어지면: 답을 숨긴다

한 번 더 했는데도 떨어지면, 모델의 답을 사용자에게 **보여 주지 않습니다.** 대신 `"확인된 답을 만들지 못했다. 질문을 바꿔서 다시 물어봐 달라."`를 보여 줍니다. 모델이 쓴 답은 `modelAnswer` 칸에 남겨 두어 개발자는 볼 수 있습니다.

답을 숨기는 게 아깝게 느껴질 수 있습니다. 그 답이 사실은 맞았을 수도 있으니까. 그래도 숨깁니다. 숫자는 틀려도 티가 안 나고, 그대로 보고서에 붙여 넣기 쉽습니다. **틀린 숫자를 자신 있게 보여 주는 것보다 "모른다"가 낫습니다.**

#### 전체 흐름

지금까지 따라온 것을 그림 두 장으로 정리하면 이렇습니다. 먼저 `/sql/ask` 한 번에 일어나는 일 전체입니다.

> 색: 파랑 **모델이 하는 곳** / 초록 **코드가 하는 곳** / 노랑 **DB**

```mermaid
flowchart TD
    Q(["질문<br>취소된 주문을 빼고 매출이 가장 큰 고객은?"]) --> L

    subgraph LOOP["① 에이전트 루프 · 모델이 도구를 골라 부른다"]
        L{"모델이 정한다<br>표 보기? 쿼리? 끝?"}
        L -- listTables --> T1["표 목록"] --> L
        L -- describeTable --> T2["표의 열·설명"] --> L
        L -- runQuery --> G["SqlGuard 검사"] --> DB[("H2<br>reader 계정")] --> L
    end

    L -- "끝 → {answer, sql}" --> C1{"② 돌려 본 SQL인가?<br><small>runQuery 성공 기록에 있나</small>"}
    C1 -- 예 --> C2["③ 코드가 SQL을 다시 돌린다"]
    C2 --> C3{"④ 답의 숫자가<br>결과에 있나?"}
    C3 -- 예 --> OK(["답 + SQL + 결과 표"])
    C1 -- 아니오 --> RE{"이미 한 번 더<br>시켰나?"}
    C3 -- 아니오 --> RE
    RE -- 아니오 --> L
    RE -- 예 --> NO(["'확인된 답을 만들지 못했다'<br><small>모델 답은 숨긴다</small>"])

    classDef model fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    classDef db fill:#fef9c3,stroke:#eab308,color:#111
    class L model
    class T1,T2,G,C1,C2,C3,RE code
    class DB db
```

한 줄로 말하면 이렇습니다. **모델이 표를 보고 SQL을 쓰고 고친다 → 코드가 그 답을 검사한다 → 떨어지면 한 번 더, 또 떨어지면 답을 숨깁니다.** (이 그림에서는 검사 번호를 루프 다음부터 ②③④로 매겼습니다. 본문의 검사 ①②③과 같은 것입니다.)

"한 번 더"를 자세히 펼치면 길이 둘로 나뉩니다.

```mermaid
flowchart TD
    A(["루프 끝: {answer, sql}"]) --> C1{"① sql 을 돌려 봤나?"}
    C1 -- 아니오 --> R1["길 ①: 코드가 runQuery(sql)"]
    R1 --> R1Q{"돌아갔나?"}
    R1Q -- 예 --> AO["모델 1번 (도구 없이)<br>결과 보고 답 문장만"]
    R1Q -- 아니오 --> L2
    C1 -- 예 --> C2["② 코드가 sql 을 다시 돌림"]
    C2 --> C3{"③ 답의 숫자 ⊆ 결과?"}
    C3 -- 예 --> OK(["verified"])
    C3 -- 아니오 --> L2["길 ②: 이유를 붙여<br>루프 한 번 더"]
    AO --> RC["다시 검사 ①②③"]
    L2 --> RC
    RC -- 통과 --> OK
    RC -- 떨어짐 --> NO(["답 숨김<br>'확인된 답을 만들지 못했다'"])

    classDef model fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef code fill:#dcfce7,stroke:#22c55e,color:#111
    class AO,L2 model
    class C1,R1,R1Q,C2,C3,RC code
```

#### 알아 둘 점 두 가지

**한 번만 더 합니다.** 두 번, 세 번 하면 좋아질 수도 있습니다. 하지만 그만큼 모델 호출이 계속 늘어나고, 끝없이 돌 수도 있습니다. 몇 번까지 다시 할지는 모델이 아니라 코드가 정합니다.

**길 ①은 모델의 일을 코드가 가져온 것입니다.** "SQL을 돌려 보고 결과로 답하라"를 모델이 자꾸 빼먹습니다. 그렇다면 빼먹을 일이 없는 코드에 맡깁니다. 이 생각은 앞으로도 계속 쓸모가 있습니다. **모델이 자주 틀리는 단계는, 코드로 할 수 있으면 코드로 옮깁니다.**

> [!summary] 이 절에서 기억할 것
> 검사는 세 가지입니다: 돌려 본 SQL인가, 코드가 다시 돌린 결과, 답의 숫자가 결과에 있나.
> 떨어지면 한 번 더: 안 돌린 거면 코드가 대신 돌리고(길 ①), 아니면 이유를 붙여 루프를 다시 돌립니다(길 ②).
> 그래도 떨어지면 답을 숨깁니다. "모른다"가 "그럴듯한 오답"보다 낫습니다.

### 7-2. 숫자 검사: 답의 숫자가 결과에 있나

#### 어떻게 확인할까

검사 ③을 어떻게 만들지 생각해 봅니다. 모델에게 "이 답, 결과랑 맞니?"라고 물어볼 수도 있습니다. 하지만 그러면 모델을 한 번 더 부르니 비싸고, 그 채점하는 모델도 틀릴 수 있습니다.

더 단순한 방법이 있습니다. **답 문장에서 숫자를 뽑고, 그 숫자가 쿼리 결과의 칸이나 질문에 있는지 글자로 셉니다.** 싸고, 빠르고, 매번 같은 결과가 나옵니다.

왜 질문의 숫자도 허락할까요? "2026년 9월 주문 몇 건?"에 "2026년 9월에 들어온 주문은 3건입니다"라고 답하면, 2026과 9는 결과가 아니라 질문에서 온 숫자입니다. 이건 지어낸 게 아닙니다.

숫자는 여러 곳에서 모읍니다.

| 어디서 숫자를 모으나 | 예 |
|---|---|
| 결과 칸의 숫자 | `13066000` → `13066000` |
| 결과 칸의 날짜 | `2026-09-01` → `2026`, `9`, `1` |
| 결과 칸의 글자 안 숫자 | `울트라북 14` → `14` |
| 결과 줄 수 | 2줄 → `2` ("박도윤, 조은우 **2**명") |
| 질문의 숫자 | "**2026**년 **9**월 주문" → `2026`, `9` |

답 쪽에서는 모양을 맞춥니다. `13,066,000`은 쉼표를 지워 `13066000`으로, `3967000.00`은 `3967000`으로 바꾼 뒤 비교합니다.

#### 실제로 돌려 보면

jshell로 `NumberCheck.unsupported`를 직접 불러 여러 답을 넣어 봤습니다. "걸린 숫자"는 결과와 질문 어디에도 없는 숫자입니다. 비어 있으면 통과입니다.

| | 답 | 결과 | 걸린 숫자 | 판정 |
|---|---|---|---|---|
| A | "전체 매출은 **13,066,000**원입니다." | `13066000` | `[]` | 통과 (맞음) |
| B | "전체 매출은 약 **1,307**만 원입니다." | `13066000` | `[1307]` | 걸림. 단위를 바꿨을 뿐 숫자는 맞음 |
| C | "전체 매출은 **14,200,000**원입니다." | `13066000` | `[14200000]` | 걸림 (맞게 걸림, 지어낸 숫자) |
| D | "**2026**년 **9**월에 들어온 주문은 총 **3**건입니다." | `3` | `[]` | 통과. 2026, 9는 질문에서 |
| E | "박도윤, 조은우 **2**명입니다." | 2줄 | `[]` | 통과. 2는 줄 수 |
| F | "**107**번 주문은 **2026**년 **9**월 **1**일에 …" | `107`, `2026-09-01` | `[]` | 통과. 날짜를 쪼개 둠 |
| G | "강수아입니다. 매출은 **396**만 **7**천 원입니다." | `3967000` | `[396, 7]` | 걸림. **맞는 답을 틀렸다고 함** |
| H | "강수아입니다." | `김민준` | `[]` | 통과. **틀린 답을 통과시킴** (숫자가 없습니다) |

A부터 F까지는 기대한 대로 움직입니다. C처럼 지어낸 숫자를 잡고, D, E, F처럼 질문, 줄 수, 날짜에서 온 숫자는 통과시킵니다.

#### G와 H: 이 검사의 한계

G와 H를 자세히 봅니다. 이 검사가 어디까지 할 수 있는지 보여 주는 예입니다.

G는 **맞는 답을 틀렸다고 했습니다.** 모델이 3967000을 "396만 7천 원"으로 바꿔 말했습니다. 사람이 읽기에는 더 좋지만, 글자로 세는 검사에는 396과 7이 결과에 없는 숫자입니다. 결과에서 계산한 숫자("두 사람 차이는 …")도 같은 문제를 겪습니다. 이걸 줄이려고 프롬프트에 "숫자는 결과에 나온 그대로 쓴다"를 넣어 두었습니다. 그래도 걸리면 길 ①처럼 결과를 보고 다시 쓰게 합니다.

H는 **틀린 답을 통과시켰습니다.** 결과는 `김민준`인데 답은 "강수아입니다"입니다. 숫자가 하나도 없으니 숫자 검사는 할 말이 없습니다. 이걸 받쳐 주는 건 응답에 **코드가 돌린 `result`를 같이 보여 주는 것**입니다. 사용자가 답과 결과 표를 나란히 보면 스스로 알아챕니다.

그리고 셋 중 가장 큰 한계가 남았습니다. **SQL 자체가 틀린 경우**입니다. 조건 하나를 빼먹은 SQL을 돌리면 틀린 숫자가 나옵니다. 모델은 그 숫자를 그대로 답합니다. 돌려 본 SQL이고, 숫자도 결과에 있습니다. 세 검사를 모두 통과합니다. 이건 이 검사로는 절대 못 잡습니다. 실습 6의 평가 세트가 필요한 이유입니다.

> [!important] 꼭 알고 가기: 검사 세 가지가 보장하는 것과 못 하는 것
> 검사는 **"답이 이 SQL의 결과와 맞다"**까지 보장합니다. **"이 SQL이 질문에 맞는 SQL이다"**는 보장하지 못합니다.
> 실제로 gemma4는 "매출이 가장 큰 고객은 누구야?"에 `SELECT T1.customer_id, SUM(...)`을 쓰고 "고객 ID 6번이며, 총 매출은 3,967,000원입니다"라고 답했습니다. 돌려 본 SQL이고, 숫자도 결과에 있습니다. **검사를 다 통과했습니다**(`verified: true`). 그런데 질문은 이름을 물었습니다.
> 읽고 나서 답할 수 있어야 하는 것:
> 1. 위 답이 세 검사를 모두 통과한 이유는?
> 2. "SQL이 질문에 맞나"는 무엇으로 재나요? (→ 실습 6)
> 3. 사용자 화면에 답과 함께 **SQL과 결과 표**를 보여 주는 것이 왜 도움이 되나요?

> [!summary] 이 절에서 기억할 것
> 숫자 검사는 답의 숫자를 뽑아 결과나 질문에 있는지 글자로 셉니다. 모델을 부르지 않아 싸고 매번 같습니다.
> 단위를 바꾼 맞는 답은 틀렸다고 하고, 숫자 없는 틀린 답은 통과시킵니다.
> SQL 자체가 틀린 건 못 잡습니다. 그건 평가 세트의 일입니다.

### 7-3. NumberCheck 만들기

7-2에서 말로 한 것을 코드로 옮깁니다.

> 새 파일 `NumberCheck.java`. 모델도 스프링도 안 쓰는 그냥 자바 클래스입니다.

```java
package com.brunosong.springai.sql;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/** 답에 나온 숫자가 쿼리 결과(또는 질문)에 있는 숫자인지 센다 */
public final class NumberCheck {

    private static final Pattern NUMBER = Pattern.compile("\\d[\\d,]*(\\.\\d+)?");

    private NumberCheck() {}

    /** 답에는 있는데 결과·질문 어디에도 없는 숫자 */
    public static List<String> unsupported(String answer, String question, QueryResult result) {
        Set<String> known = new HashSet<>(numbersIn(question));
        known.add(String.valueOf(result.rows().size()));          // "3명" 처럼 줄 수를 말하는 경우
        for (List<Object> row : result.rows()) {
            for (Object cell : row) known.addAll(numbersOfCell(cell));
        }
        List<String> out = new ArrayList<>();
        for (String n : numbersIn(answer)) {
            if (!known.contains(n) && !out.contains(n)) out.add(n);
        }
        return out;
    }

    static List<String> numbersIn(String text) {
        List<String> out = new ArrayList<>();
        if (text == null) return out;
        Matcher m = NUMBER.matcher(text);
        while (m.find()) out.add(plain(m.group().replace(",", "")));
        return out;
    }

    private static Set<String> numbersOfCell(Object cell) {
        Set<String> out = new HashSet<>();
        if (cell == null) return out;
        if (cell instanceof Number n) {
            out.add(plain(n.toString()));
        } else if (cell instanceof java.sql.Date d) {
            out.addAll(dateParts(d.toLocalDate()));
        } else if (cell instanceof LocalDate d) {
            out.addAll(dateParts(d));
        } else {
            out.addAll(numbersIn(cell.toString()));                // 글자 안의 숫자 ("울트라북 14")
        }
        return out;
    }

    private static List<String> dateParts(LocalDate d) {
        return List.of(String.valueOf(d.getYear()), String.valueOf(d.getMonthValue()), String.valueOf(d.getDayOfMonth()));
    }

    /** 1590000.00 → 1590000, 007 → 7 */
    private static String plain(String n) {
        try {
            return new BigDecimal(n).stripTrailingZeros().toPlainString();
        } catch (NumberFormatException e) {
            return n;
        }
    }
}
```

#### 코드 읽기

흐름은 단순합니다. `unsupported`가 먼저 "알려진 숫자" 주머니(`known`)를 채웁니다. 질문의 숫자, 결과 줄 수, 결과 칸마다의 숫자를 넣습니다. 그다음 답에서 숫자를 하나씩 꺼내 주머니에 없는 것만 모아 돌려줍니다. 빈 목록이면 통과입니다.

```java
private static final Pattern NUMBER = Pattern.compile("\\d[\\d,]*(\\.\\d+)?");
```

숫자를 찾는 정규식입니다. 숫자로 시작해서 숫자나 쉼표가 이어지고, 끝에 소수점이 붙을 수 있습니다. 그래서 `13,066,000`이 한 덩어리로 잡히고, 쉼표를 지우면 `13066000`이 됩니다. 자바 문자열 안이라 `\d`를 `\\d`처럼 역슬래시 두 번으로 씁니다. 한 번만 쓰면 컴파일 오류가 납니다.

```java
return new BigDecimal(n).stripTrailingZeros().toPlainString();
```

`plain`은 숫자 모양을 하나로 맞춥니다. `3967000.00`은 `3967000`이 되고, `1E+3` 같은 지수 표기도 `1000`이 됩니다. `SUM` 결과가 DB에 따라 소수로 나올 수 있어서 이 정리가 필요합니다. 모양을 맞추지 않으면 같은 숫자를 다르다고 판단합니다.

```java
} else if (cell instanceof java.sql.Date d) {
    out.addAll(dateParts(d.toLocalDate()));
} else if (cell instanceof LocalDate d) {
```

날짜 칸은 연, 월, 일로 쪼개 넣습니다. 그래야 "9월 1일"의 9와 1이 통과합니다. `java.sql.Date`와 `LocalDate`를 둘 다 받는 이유가 있습니다. 우리 `SqlRunner`는 이미 `LocalDate`로 바꿔서 주지만, 이 클래스를 다른 곳에서 쓸 때도 문제없게 둘 다 둡니다.

마지막으로, 이 클래스는 **모델을 한 번도 부르지 않습니다.** 모델에게 채점을 맡기면 더 똑똑하게 판단할 수는 있습니다. 하지만 비싸고, 그 채점관 모델도 틀릴 수 있습니다. 검사는 쌀수록 매 질문마다 부담 없이 돌릴 수 있습니다.

> [!summary] 이 절에서 기억할 것
> `unsupported`는 "알려진 숫자" 주머니를 채우고, 답의 숫자 중 주머니에 없는 것을 돌려줍니다.
> 쉼표 지우기와 `BigDecimal` 정리로 숫자 모양을 맞춘 뒤 비교합니다.

### 7-4. SqlAgent 바꾸기

#### 무엇이 바뀌나

이제 검사를 에이전트에 붙입니다. 18-2의 `SqlAgent`를 **통째로** 아래 코드로 바꿉니다. 코드가 길어 보이지만, 바뀐 곳은 다섯 군데입니다.

`Result`의 모양이 바뀝니다. 사용자에게 보여 줄 답(`answer`)과 모델이 쓴 답(`modelAnswer`)을 나누고, 검사 통과 여부(`verified`), 떨어진 이유(`problem`), 한 번 더 했는지(`retried`), 코드가 돌린 결과(`result`)를 담습니다. 길 ①에서 쓸 프롬프트 `ANSWER_ONLY`와, 답을 숨길 때 보여 줄 문장 `NOT_VERIFIED`가 생깁니다. 루프를 두 번 돌릴 수 있으니 루프 부분을 `loop()` 메서드로 뺍니다. 그리고 검사 세 가지를 하는 `check()`가 생깁니다.

#### 코드를 보기 전에: ask()의 흐름

`ask()`가 하는 일을 의사코드로 먼저 봅니다. 이 흐름이 머리에 있으면 코드가 훨씬 쉽게 읽힙니다.

```
tools = 새 SqlTools                       // 질문마다 새 기록
a     = loop(질문)                          // 18-2와 같은 에이전트 루프
check = check(a)                           // 검사 ①②③

if (check 떨어짐) {                         // 한 번만 더
    if (안 돌린 게 이유) {
        코드가 tools.runQuery(a.sql)          // 길 ①
        if (돌아갔다) a = 모델 1번(도구 없이, 결과 보고 문장만)
    }
    if (길 ①로 못 고쳤다) a = loop(질문 + 떨어진 이유)   // 길 ②
    check = check(a)                       // 다시 검사
}

return check 통과 ? a.answer : NOT_VERIFIED
```

7-1에서 예시로 따라간 것이 그대로 코드가 된 것입니다.

#### 코드

> 18-2에서 만든 `SqlAgent.java`의 내용을 **전부 지우고** 아래로 바꿉니다.

```java
package com.brunosong.springai.sql;

import com.brunosong.springai.agent.LoopLogAdvisor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.model.tool.ToolCallLimitBehavior;
import org.springframework.ai.model.tool.ToolCallingManager;
import org.springframework.stereotype.Component;

import java.util.List;

/** 질문 → (표 보기 → 쿼리 → 고치기) 루프 → 답. 끝난 뒤 코드가 검사하고, 떨어지면 한 번 더 시킨다 */
@Slf4j
@Component
public class SqlAgent {

    private static final String SYSTEM = """
            너는 쇼핑몰 DB 에 SQL 로 답하는 분석가다. DB 는 H2 다.
            - 먼저 listTables 로 표를 보고, 쓸 표는 describeTable 로 열을 확인한다. 표·열 이름을 짐작하지 않는다.
            - runQuery 로 SELECT 를 실행해 결과를 확인한다. 오류가 나면 고쳐서 다시 실행한다.
            - 답은 runQuery 결과에 나온 값으로만 쓴다. 원래 알던 지식이나 짐작으로 숫자를 쓰지 않는다.
            - 숫자는 결과에 나온 그대로 쓴다 (단위를 바꾸거나 반올림하지 않는다).
            - answer 는 한국어 한두 문장, sql 은 답을 낸 마지막 쿼리를 그대로 적는다.
            - DB 로 답할 수 없는 질문이면 answer 에 그렇게 쓰고 sql 은 빈 문자열로 둔다.
            """;

    private static final String ANSWER_ONLY = """
            질문과, 그 질문에 답하려고 실행한 SQL 의 결과가 주어진다.
            결과에 있는 값만 써서 한국어 한두 문장으로 답한다. 숫자는 결과에 나온 그대로 쓴다.
            결과가 질문에 답하지 못하면 그렇게 말한다.
            """;

    static final String NOT_VERIFIED = "확인된 답을 만들지 못했다. 질문을 바꿔서 다시 물어봐 달라.";

    private final SchemaReader schema;
    private final SqlRunner runner;

    public SqlAgent(SchemaReader schema, SqlRunner runner) {
        this.schema = schema;
        this.runner = runner;
    }

    /**
     * answer      : 사용자에게 보여 줄 답. 검사에 떨어지면 모델의 답 대신 NOT_VERIFIED
     * modelAnswer : 모델이 쓴 답 그대로 (비교용)
     * verified    : 검사 세 가지를 모두 통과했나
     * problem     : 떨어졌다면 왜
     * result      : 코드가 sql 을 다시 돌린 결과 (화면에 보여 줄 진짜 값)
     * queries     : runQuery 를 부른 횟수 (실패 포함)
     */
    public record Result(String question, String answer, String modelAnswer, String sql,
                         boolean verified, String problem, boolean retried,
                         QueryResult result, int queries) {
    }

    /** 검사 결과. notRun: SQL 은 썼는데 돌려 보지 않았다 */
    private record Check(QueryResult result, String problem, boolean notRun) {
        Check(QueryResult result, String problem) { this(result, problem, false); }
        boolean ok() { return problem == null; }
    }

    public Result ask(ChatClient client, String question) {
        SqlTools tools = new SqlTools(schema, runner);   // 질문마다 새 도구 (기록이 섞이지 않게)

        SqlAnswer a = loop(client, tools, question);
        Check check = check(a, tools, question);
        boolean retried = false;

        // 검사에 떨어지면 한 번만 더 (12장 평가-개선). 떨어진 이유에 따라 고치는 길이 다르다
        if (!check.ok()) {
            log.info("[sql] 검사 실패 → 한 번 더: {}", check.problem());
            retried = true;
            String reason = check.problem();
            boolean fixed = false;

            if (check.notRun()) {
                // 길 ①: SQL 은 썼는데 안 돌렸다 → 코드가 대신 runQuery 를 부른다
                String table = tools.runQuery(a.sql());
                if (tools.ranOk().containsKey(SqlTools.normalize(a.sql()))) {
                    // 돌아갔다 → 결과를 주고 답 문장만 다시 쓰게 한다 (도구 없이 모델 1번)
                    String answer = client.prompt()
                            .system(ANSWER_ONLY)
                            .user("질문: %s\nSQL: %s\n결과:\n%s".formatted(question, a.sql(), table))
                            .call()
                            .content();
                    a = new SqlAnswer(answer, a.sql());
                    fixed = true;
                } else {
                    reason = "답에 적은 SQL 을 실행해 보니 — " + table;
                }
            }
            if (!fixed) {
                // 길 ②: 이유를 붙여 루프를 한 번 더 돌린다
                a = loop(client, tools, """
                        %s

                        (앞선 답이 검사에서 떨어졌다: %s
                         표와 열을 describeTable 로 확인하고, runQuery 로 실행해 본 결과로만 다시 답하라.)
                        """.formatted(question, reason));
            }
            check = check(a, tools, question);
        }

        String modelAnswer = a == null ? null : a.answer();
        String sql = a == null ? null : a.sql();
        log.info("[sql] 끝: verified={}, problem={}, 쿼리 {}번", check.ok(), check.problem(), tools.attempts());
        return new Result(question,
                check.ok() ? modelAnswer : NOT_VERIFIED,
                modelAnswer, sql, check.ok(), check.problem(), retried,
                check.result(), tools.attempts());
    }

    private SqlAnswer loop(ChatClient client, SqlTools tools, String userText) {
        ToolCallingManager manager = ToolCallingManager.builder()
                .maxCallsPerTool("runQuery", 5)
                .maxTotalToolCalls(10)
                .onLimitExceeded(ToolCallLimitBehavior.RETURN_ERROR_RESPONSE)
                .build();

        try {
            return client.prompt()
                    .system(SYSTEM)
                    .user(userText)
                    .tools(tools)
                    .advisors(new LoopLogAdvisor(manager))
                    .call()
                    .entity(SqlAnswer.class);
        } catch (RuntimeException e) {
            // 작은 모델은 JSON 뒤에 찌꺼기(<tool_call|> 같은 것)를 붙이기도 한다. 변환 실패 = 검사 실패로 본다
            log.warn("[sql] 답을 읽지 못함: {}", e.getMessage());
            return null;
        }
    }

    /** 검사 세 가지: ① 돌려 본 SQL 인가 ② 지금 다시 돌려도 되나 ③ 답의 숫자가 결과에 있나 */
    private Check check(SqlAnswer a, SqlTools tools, String question) {
        if (a == null) {
            return new Check(null, "답을 JSON 으로 읽지 못했다");
        }
        if (a.sql() == null || a.sql().isBlank()) {
            return new Check(null, "SQL 없이 답했다");
        }
        // ① 답에 적은 SQL 을 루프 안에서 정말 성공적으로 돌려 봤나 (17장 출처 검사와 같은 생각)
        if (!tools.ranOk().containsKey(SqlTools.normalize(a.sql()))) {
            return new Check(null, "답에 적은 SQL 을 runQuery 로 실행한 적이 없다", true);
        }
        // ② 코드가 그 SQL 을 다시 돌린다. 사용자에게는 모델의 말이 아니라 이 결과를 보여 준다
        QueryResult result;
        try {
            result = runner.run(a.sql());
        } catch (Exception e) {
            return new Check(null, "SQL 을 다시 실행하지 못했다: " + e.getMessage());
        }
        // ③ 답에 나온 숫자가 결과(또는 질문)에 있나
        List<String> unsupported = NumberCheck.unsupported(a.answer(), question, result);
        if (!unsupported.isEmpty()) {
            return new Check(result, "답의 숫자 " + unsupported + " 가 쿼리 결과에 없다");
        }
        return new Check(result, null);
    }
}
```

#### 코드 읽기

의사코드의 순서대로 따라가 봅니다.

**① 검사 결과를 담는 `Check`와 `notRun`.**

```java
private record Check(QueryResult result, String problem, boolean notRun) {
```

`check()`는 통과인지 실패인지만 알려 주지 않습니다. 왜 떨어졌는지(`problem`)와, 그 이유가 "SQL을 안 돌렸다"인지(`notRun`)를 따로 알려 줍니다. 떨어진 이유에 따라 고치는 길이 다르기 때문입니다. 안 돌린 거라면 코드가 대신 돌리면 되고, 그 밖의 이유라면 모델이 다시 해야 합니다. `check()` 안을 보면 검사 ①에서 떨어질 때만 `notRun`이 `true`다.

**② 길 ①: 코드가 도구를 부릅니다.**

```java
String table = tools.runQuery(a.sql());
if (tools.ranOk().containsKey(SqlTools.normalize(a.sql()))) {
```

`tools.runQuery`는 `@Tool`이 붙어 있지만, 결국 그냥 자바 메서드입니다. 모델 대신 코드가 불러도 됩니다. 이렇게 부르면 성공했을 때 `ranOk`에 기록이 남습니다. 그래서 바로 다음 줄에서 "돌아갔나?"를 `ranOk`로 확인할 수 있고, 나중에 다시 검사할 때도 검사 ①을 자연스럽게 통과합니다.

돌아갔다면 `ANSWER_ONLY` 프롬프트로 모델을 한 번 부릅니다. 여기에는 `.tools(...)`가 **없습니다.** 결과를 이미 손에 쥐여 줬으니 할 일은 문장으로 바꾸기뿐입니다. 도구를 주면 또 표를 보러 가거나 다른 쿼리를 쓰는 엉뚱한 길로 갈 수 있습니다.

돌아가지 않았다면(SqlGuard에 막혔거나 DB 오류) `reason`에 실행 결과 글을 붙여 두고 길 ②로 넘어갑니다.

**③ 길 ②: 같은 도구로 루프를 한 번 더.**

```java
a = loop(client, tools, """
        %s

        (앞선 답이 검사에서 떨어졌다: %s
```

질문 뒤에 떨어진 이유를 붙여서 루프를 다시 돌립니다. 이때 **새 `SqlTools`를 만들지 않고 같은 `tools`를 넘깁니다.** 그래서 앞 루프에서 성공한 쿼리 기록이 그대로 이어집니다. 도구 호출 한도(`runQuery` 5번, 전체 10번)는 새 루프마다 `loop()` 안에서 새 `ToolCallingManager`를 만드니 다시 셉니다.

**④ `loop()`가 예외를 잡는 이유.**

```java
} catch (RuntimeException e) {
    log.warn("[sql] 답을 읽지 못함: {}", e.getMessage());
    return null;
}
```

이 문서를 만들면서 실제로 부딪힌 일입니다. gemma4가 JSON 답 뒤에 `<tool_call|><|tool_response>` 같은 찌꺼기를 붙였습니다. 그러면 `.entity(SqlAnswer.class)`가 JSON을 읽지 못해 예외를 던지고, 사용자는 500 에러를 받았습니다. gemini는 가끔 `Failed to generate content`라는 API 오류를 냈습니다. 두 경우 모두 "답을 못 받았다"로 보고 `null`을 돌려줍니다. `check()`는 `null`을 받으면 "답을 JSON 으로 읽지 못했다"로 떨어뜨리고, 그러면 한 번 더 기회가 갑니다.

다만 `RuntimeException`을 통째로 잡으면 **API 키가 틀린 것 같은 설정 오류도** "답을 못 받았다"로 묻힙니다. 로그에 `[sql] 답을 읽지 못함: …`이 찍히니 반드시 봅니다. 운영이라면 변환 오류와 API 오류를 나눠 잡습니다.

**⑤ `answer`와 `modelAnswer`를 나눈 이유.**

```java
return new Result(question,
        check.ok() ? modelAnswer : NOT_VERIFIED,
        modelAnswer, sql, check.ok(), check.problem(), retried,
        check.result(), tools.attempts());
```

사용자는 `answer`를 봅니다. 검사를 통과했을 때만 모델의 답이 들어가고, 아니면 `NOT_VERIFIED`가 들어갑니다. `modelAnswer`에는 통과 여부와 상관없이 모델이 실제로 쓴 답이 남습니다. 개발자는 이걸 모아서 어떤 질문에서 왜 떨어지는지 보고, 프롬프트나 스키마 설명을 고칩니다.

`result`도 같이 돌려줍니다. 이건 **모델의 말이 아니라 코드가 돌린 표**입니다. 화면에 답과 함께 이 표를 보여 주면, 7-2의 H처럼 숫자 검사가 못 잡는 실수도 사용자가 스스로 잡을 수 있습니다.

> [!summary] 이 절에서 기억할 것
> `check()`는 떨어진 이유까지 알려 주고, 그 이유에 따라 길 ①(코드가 대신 돌리기)과 길 ②(이유를 붙여 루프 다시)로 나뉩니다.
> 사용자에게는 확인된 답(`answer`)과 코드가 돌린 결과(`result`)만, 개발자에게는 모델이 쓴 답(`modelAnswer`)까지 줍니다.

### 7-5. 컨트롤러

`/sql/ask`는 고칠 게 없습니다. 18-2에서 만든 그대로 `agent.ask(...)`를 부르고 `SqlAgent.Result`를 돌려줍니다. `Result`의 모양이 바뀌었으니 응답 JSON에 새 칸들(`modelAnswer`, `verified`, `problem`, `retried`, `result`)이 저절로 나옵니다.

### 실습 5 여기까지 확인

```
src/main/java/com/brunosong/springai/sql/
├── ... (18-1, 18-2에서 만든 것 그대로)
├── SqlTools.java         ← 그대로
├── SqlAnswer.java        ← 그대로
├── NumberCheck.java      ← 새 파일
├── SqlAgent.java         ← 통째로 바꿈 (검사 + 한 번 더)
└── SqlController.java    ← 그대로
```

- 앱이 뜨고, `GET /sql/ask?q=...` 응답에 `verified`, `problem`, `retried`, `modelAnswer`, `result`가 보입니다.

### 해 보기

```
# @timeout 300
GET /sql/ask?q=모니터는 지금까지 몇 대 팔렸어? 취소된 주문은 빼고
GET /sql/ask?q=취소된 주문을 빼고 전체 매출은 얼마야?
GET /sql/ask?q=취소된 주문을 빼고 전체 매출은 얼마야?&model=gemini
```

응답에서 `verified`, `problem`, `retried`, `modelAnswer`, `result`를 봅니다.

1. 같은 질문을 gemma4로 5번 돌립니다. 몇 번 `retried: true`였고, 그중 길 ①로 살아난 것과 길 ②로 간 것은 몇 번인가요? (로그의 `[sql] 검사 실패 → 한 번 더`, `[tool] runQuery` 줄로 구분합니다)
2. `verified: false`로 숨겨진 답의 `modelAnswer`를 봅니다. 숫자가 맞았던 적이 있나요? 숨긴 것이 잘한 일이었나요?
3. 시스템 프롬프트의 "숫자는 결과에 나온 그대로 쓴다"를 지우고 매출 질문을 몇 번 돌립니다. 숫자 검사에 걸리는 답(`1,307만 원` 같은 것)이 나오나요?
4. 길 ①을 지우고(항상 길 ②로) 돌려 봅니다. 같은 질문에서 무엇이 달라지나요?

### 하는 법과 답

> 먼저 직접 해 보고 펼칩니다. 제목의 (실행)은 이 문서를 만들면서 **실제로 돌려 본 것**, (예상)은 원리로 **예상한 것**입니다.

> [!example]- 1~2. 한 번 더가 얼마나 살리나, 숨긴 답은 맞았나 (실행)
> 이 문서를 만들면서 평가 세트(실습 6)를 gemma4로 돌린 로그에서 모은 것입니다.
>
> | 관찰 | 실제 |
> |---|---|
> | 첫 답에서 `runQuery`를 안 부르고 SQL만 쓴 경우 | 10문항 중 **절반 넘게**. gemma4가 가장 자주 하는 실수 |
> | 길 ①로 살아난 예 | "배송 완료된 주문은 몇 건이야?"에 모델 답은 "3건", SQL은 맞았음 → 코드가 돌려 8 → "배송 완료된 주문은 총 8건입니다." (통과) |
> | 길 ①이 막힌 예 | `SELECT count(*) FROM customer WHERE city = '서울'`는 표 이름이 틀려 SqlGuard에 막힘 → 길 ②로 |
> | 길 ②도 실패 | 두 번째 루프에서도 `runQuery` 없이 다른 SQL을 써서 또 떨어짐 → 답 숨김 |
> | 숨긴 답 중 숫자가 맞았던 것 | "서울에 사는 고객은 3명입니다." 맞는 숫자였지만 SQL은 없는 표(`customer`)를 썼습니다. **우연히 맞은 것**입니다 |
>
> **답**: 숨긴 답 중에 우연히 맞은 것도 있었습니다. 그래도 숨긴 게 맞습니다. 그 "3"은 DB에서 나온 숫자가 아니니, 다음 질문에서는 우연히 틀립니다. **확인 못 한 답은 맞았어도 쓸 수 없습니다.**
>
> 대가는 사용자가 "다시 물어봐 달라"를 받는 것입니다. 숨긴 비율이 높으면 모델을 바꾸거나(gemini는 대부분 첫 루프에서 `runQuery`를 불렀습니다), 스키마 설명이나 프롬프트를 고칩니다.

> [!example]- 3. "숫자는 그대로"를 지우면 (예상)
> **답(예상)**: 큰 숫자를 읽기 좋게 바꾸는 답이 늘어납니다. "1,306만 6천 원", "약 1,307만 원" 같은 것입니다. 사람에게는 더 읽기 좋지만 숫자 검사에 걸립니다(7-2의 B, G). 검사에 걸리면 한 번 더 하게 되니 모델 호출이 늘어납니다.
>
> 해결은 둘 중 하나입니다. 하나는 지금처럼 "그대로 써라"로 검사하기 좋은 모양을 부탁하는 것입니다. 다른 하나는 읽기 좋게 바꾸는 일을 **화면(코드)이** 하는 것입니다. 숫자 꾸미기는 모델의 일이 아닙니다.

> [!example]- 4. 길 ①을 지우면 (실행, 처음 버전으로 잰 숫자)
> 이 문서를 만들면서 실제로 처음에는 길 ② 하나만 있었습니다. 평가 세트 숫자를 버전별로 적으면 이렇습니다(각 한 번씩 돌림).
>
> | 버전 | gemma4 | gemini |
> |---|---|---|
> | 한 번 더 = 항상 루프 다시 (길 ②만) | 4/10 | 9/10 |
> | 길 ①만 (코드가 돌려도 안 되면 그대로 끝) | 4/10 | - |
> | 지금 코드 (길 ① → 안 되면 길 ②) | 5/10 | 8/10 |
>
> **답**: 숫자만 보면 조금 나아진 것 같습니다. 하지만 **10문항을 한 번 돌려서는 결론을 낼 수 없습니다.** 같은 버전인데도 통과한 문항이 매번 달랐습니다. gemini의 8/10도 한 문항은 **API 오류**(`Failed to generate content`가 두 번)로 떨어진 것입니다. 모델 실력과는 상관없습니다.
>
> 길 ①이 확실히 하는 일은 따로 있습니다. **"SQL은 맞는데 안 돌린" 경우를 모델 호출 1번(도구 없음)으로 살립니다.** 루프를 다시 돌리면 표 보기부터 다시 하니 5~10번이 듭니다. 그래서 정확도가 같아도 **비용이 줄어듭니다.**
>
> 이걸 확인하려면 Actuator 토큰 지표로 두 버전이 쓴 토큰을 비교합니다. 결론은 같은 조건으로 여러 번 돌려서 평균으로 냅니다.

---

## 8. 실습 6. 평가 세트: 실행 정확도

### 8-0. 텍스트→SQL은 어떻게 채점하나

#### 검사로 못 잡는 것을 잡으려면

7-2의 "G와 H" 절에서 본 장면을 떠올려 봅니다. gemma4가 "매출이 가장 큰 고객은 누구야?"에 이름 대신 고객 ID를 답했습니다. 돌려 본 SQL이고 숫자도 결과에 있어서 검사를 다 통과했습니다. 실습 5의 검사는 **"SQL이 질문에 맞나"**를 보지 못합니다.

이걸 재려면 **정답을 미리 알고 있는 질문**이 필요합니다. 질문마다 사람이 정답 SQL을 써 두고, 에이전트의 답과 비교합니다. 이런 질문 묶음을 **평가 세트**라고 합니다. 시험 문제와 답안지를 만들어 두고 에이전트에게 시험을 보게 하는 것입니다.

#### 무엇과 무엇을 비교할까

에이전트의 SQL과 정답 SQL을 어떻게 비교할지가 문제입니다. 방법은 셋입니다.

| 방법         | 어떻게                 | 좋은 점                       | 나쁜 점                                             |
| ---------- | ------------------- | -------------------------- | ------------------------------------------------ |
| SQL 글자 비교  | 모델 SQL == 정답 SQL?   | 쉽습니다                         | `COUNT(*)` ≠ `count(id)`. **맞는 답도 거의 다 틀렸다고** 합니다 |
| **실행 정확도** | 둘 다 **돌려서 결과가 같은가** | 모양이 달라도 결과가 같으면 맞습니다. 코드로 셉니다 | 열을 더 붙이면 틀렸다고 합니다. 데이터가 작으면 틀린 SQL이 우연히 맞습니다       |
| 모델 채점      | 채점관 모델에게 "이 답이 맞나?" | 유연합니다                       | 비싸고, 채점관도 틀립니다                                    |

SQL은 같은 뜻을 여러 모양으로 쓸 수 있습니다. 그래서 글자 비교는 쓸모가 없습니다. 그 대신 **두 SQL을 둘 다 돌려서 결과 표가 같은지** 봅니다. 이걸 **실행 정확도**(execution accuracy)라고 합니다. 텍스트→SQL 연구에서 가장 널리 쓰는 기준이고, 이 장도 이걸 씁니다.

#### 예시로 따라가 보자

"아직 한 번도 주문하지 않은 고객은 누구야?"를 세 SQL로 돌려 봤습니다.

|               | SQL                                                                                                 | 결과                                 |
| ------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------- |
| 정답            | `SELECT name FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)` | `[["한서준"]]`                        |
| gemma4        | `SELECT name FROM customers WHERE id NOT IN (SELECT DISTINCT customer_id FROM orders)`              | `[["한서준"]]`                        |
| gemini (실습 3) | `SELECT id, name, city, joined_at FROM customers WHERE id NOT IN (SELECT customer_id FROM orders)`  | `[[9, "한서준", "광주", "2026-09-03"]]` |

정답과 gemma4를 비교해 봅니다. 하나는 `NOT EXISTS`, 하나는 `NOT IN`으로 모양이 다릅니다. 하지만 결과가 같으니 **맞음**입니다. 글자 비교였다면 틀렸다고 했을 것입니다.

정답과 gemini는 어떨까요? 이름은 맞게 찾았는데 열을 4개 가져왔습니다. 결과 표가 다르니 **틀림**입니다. 사람이 보면 분명 맞는 답인데 말입니다. 실행 정확도의 약점이 바로 여기서 드러납니다.

> [!summary] 이 절에서 기억할 것
> "SQL이 질문에 맞나"는 정답을 아는 질문(평가 세트)으로만 잴 수 있습니다.
> 실행 정확도는 두 SQL을 돌려 결과가 같은지 봅니다. SQL 모양이 달라도 맞다고 하지만, 열을 더 붙이면 틀렸다고 합니다.

### 8-1. 평가 세트 만들기

> 새 파일 `SqlEval.java`. 문항 10개와 결과 비교 규칙이 들어 있습니다.

```java
package com.brunosong.springai.sql;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

/** 실행 정확도: 정답 SQL 과 모델 SQL 의 결과가 같은가 */
public final class SqlEval {

    private SqlEval() {}

    public record Case(String question, String goldSql) {}

    public static final List<Case> CASES = List.of(
            new Case("서울에 사는 고객은 몇 명이야?",
                    "SELECT COUNT(*) FROM customers WHERE city = '서울'"),
            new Case("배송 완료된 주문은 몇 건이야?",
                    "SELECT COUNT(*) FROM orders WHERE status = 'DELIVERED'"),
            new Case("가장 비싼 상품 이름이 뭐야?",
                    "SELECT name FROM products ORDER BY price DESC LIMIT 1"),
            new Case("분류별 상품 수를 알려 줘",
                    "SELECT category, COUNT(*) FROM products GROUP BY category"),
            new Case("주문을 취소한 적이 있는 고객 이름을 알려 줘",
                    "SELECT DISTINCT c.name FROM customers c JOIN orders o ON o.customer_id = c.id WHERE o.status = 'CANCELLED'"),
            new Case("2026년 9월에 들어온 주문은 몇 건이야?",
                    "SELECT COUNT(*) FROM orders WHERE ordered_at BETWEEN DATE '2026-09-01' AND DATE '2026-09-30'"),
            new Case("아직 한 번도 주문하지 않은 고객은 누구야?",
                    "SELECT name FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)"),
            new Case("취소된 주문을 빼고 전체 매출은 얼마야?",
                    "SELECT SUM(i.quantity * i.unit_price) FROM order_items i JOIN orders o ON o.id = i.order_id WHERE o.status <> 'CANCELLED'"),
            new Case("취소된 주문을 빼고 매출이 가장 큰 고객은 누구야?",
                    "SELECT c.name FROM customers c JOIN orders o ON o.customer_id = c.id JOIN order_items i ON i.order_id = o.id "
                            + "WHERE o.status <> 'CANCELLED' GROUP BY c.id, c.name ORDER BY SUM(i.quantity * i.unit_price) DESC LIMIT 1"),
            new Case("모니터는 지금까지 몇 대 팔렸어? 취소된 주문은 빼고",
                    "SELECT SUM(i.quantity) FROM order_items i JOIN orders o ON o.id = i.order_id JOIN products p ON p.id = i.product_id "
                            + "WHERE p.category = '모니터' AND o.status <> 'CANCELLED'")
    );

    /**
     * 두 결과가 같은가. 줄 순서와 열 이름은 보지 않는다.
     * 한 줄 안의 값도 순서 없이 비교한다 (SELECT name, cnt 와 SELECT cnt, name 을 같게 본다).
     */
    public static boolean sameResult(QueryResult gold, QueryResult got) {
        return canonical(gold).equals(canonical(got));
    }

    private static List<String> canonical(QueryResult r) {
        List<String> rows = new ArrayList<>();
        for (List<Object> row : r.rows()) {
            rows.add(row.stream().map(SqlEval::value).sorted().toList().toString());
        }
        rows.sort(null);
        return rows;
    }

    private static String value(Object v) {
        if (v instanceof Number n) return new BigDecimal(n.toString()).stripTrailingZeros().toPlainString();
        return String.valueOf(v);
    }
}
```

#### 문항은 어떻게 골랐나

아무 질문이나 10개를 넣은 게 아닙니다. 18-1에서 DB에 일부러 함정을 넣어 두었습니다. 문항마다 그 함정이나 SQL 능력을 하나씩 건드리게 골랐습니다.

| 문항          | 건드리는 함정 / 능력                                |
| ----------- | ------------------------------------------- |
| 1 서울 고객 수   | 가장 쉬운 것. 이게 틀리면 다른 건 볼 필요도 없습니다               |
| 2 배송 완료     | **"배송 완료" → `'DELIVERED'`** (열 설명)          |
| 3 가장 비싼 상품  | 정렬 + `LIMIT`                                |
| 4 분류별 상품 수  | `GROUP BY`, 여러 줄 결과                         |
| 5 취소한 고객    | 조인 + 코드값 + `DISTINCT` (박도윤은 취소 1번, 주문 2번)   |
| 6 9월 주문     | 날짜 범위                                       |
| 7 주문 없는 고객  | **`JOIN`으로는 안 나오는 고객** (한서준)                |
| 8 전체 매출     | **`unit_price`** (정가 `price`로 계산하면 다른 숫자)   |
| 9 매출 1등 고객  | 조인 3개 + 그룹 + 정렬                             |
| 10 모니터 판매 수 | 조인 3개 + **분류**(`category`) vs 상품 이름(`name`) |

이렇게 고르면 틀린 문항을 보고 "에이전트가 어떤 종류의 질문에 약한지"를 알 수 있습니다.

#### 코드 읽기: 무엇을 같다고 볼까

`sameResult`의 핵심은 `canonical`입니다. 결과 표를 "비교하기 좋은 모양"으로 바꾼 뒤 두 모양이 같은지 봅니다.

```java
rows.add(row.stream().map(SqlEval::value).sorted().toList().toString());
```

한 줄 안의 값들을 글자로 바꾸고 **정렬합니다.** 그래서 `SELECT name, cnt`와 `SELECT cnt, name`이 같은 줄이 됩니다. 열 이름은 아예 보지 않으니 `count(*)`든 `cnt`든 상관없습니다. 별칭은 모델 마음대로 붙이는 것이니까.

```java
rows.sort(null);
```

줄들도 정렬합니다. "분류별 상품 수"는 어떤 순서로 보여 달라고 묻지 않았습니다. 순서가 달라도 같은 답입니다.

```java
if (v instanceof Number n) return new BigDecimal(n.toString()).stripTrailingZeros().toPlainString();
```

숫자는 `NumberCheck`와 같은 방법으로 모양을 맞춥니다. `3967000`과 `3967000.00`을 같게 봅니다.

정리하면 이렇습니다.

| 차이 | 같게 보나 |
|---|---|
| 줄 순서 | 예 |
| 열 이름 (`count(*)` / `cnt`) | 예 |
| 한 줄 안의 열 순서 (`name, cnt` / `cnt, name`) | 예 |
| 숫자 모양 (`3967000` / `3967000.00`) | 예 |
| **열 개수** | **아니오**. 열을 더 붙이면 틀림. 아래 해 보기에서 봅니다 |

주의: 정렬이 **중요한** 질문이 있다면 이야기가 달라집니다. "매출 순위 1~3위"는 순서가 답의 일부입니다. 지금 세트에는 그런 문항이 없어서 순서를 안 봅니다. 문항을 더할 때는 비교 규칙도 같이 살펴야 합니다.

> [!summary] 이 절에서 기억할 것
> 문항은 DB의 함정을 하나씩 건드리게 고릅니다. 그래야 틀린 문항에서 약점이 보입니다.
> 결과 비교는 줄 순서, 열 이름, 열 순서, 숫자 모양을 무시합니다. 열 개수는 봅니다.

### 8-2. 컨트롤러에 더하기

평가 세트를 돌리는 엔드포인트를 만듭니다.

> `SqlController.java`에 더합니다. import에 `java.util.ArrayList`, `java.util.List`를 더하고, 아래 메서드를 `ask()` 아래에 넣습니다.

```java
    // ---------- 실습 6: 평가 세트 ----------
    @GetMapping("/eval")
    public Map<String, Object> eval(@RequestParam(defaultValue = "ollama") String model) {
        List<Map<String, Object>> rows = new ArrayList<>();
        int pass = 0;
        for (SqlEval.Case c : SqlEval.CASES) {
            Map<String, Object> row = new LinkedHashMap<>();
            row.put("question", c.question());
            try {
                SqlAgent.Result r = agent.ask(pick(model), c.question());
                QueryResult gold = runner.run(c.goldSql());
                boolean ok = r.result() != null && SqlEval.sameResult(gold, r.result());
                if (ok) pass++;
                row.put("pass", ok);
                row.put("answer", r.answer());
                row.put("sql", r.sql());
                row.put("expected", gold.rows());
                row.put("got", r.result() == null ? null : r.result().rows());
                row.put("verified", r.verified());
                row.put("retried", r.retried());
                row.put("queries", r.queries());
            } catch (Exception e) {
                row.put("pass", false);
                row.put("error", e.getMessage());
            }
            rows.add(row);
        }
        Map<String, Object> out = new LinkedHashMap<>();
        out.put("model", model);
        out.put("pass", pass);
        out.put("total", SqlEval.CASES.size());
        out.put("cases", rows);
        return out;
    }
```

#### 코드 읽기

문항마다 에이전트에게 묻고(`agent.ask`), 정답 SQL을 돌리고(`runner.run`), 두 결과를 비교합니다. 몇 가지 선택이 숨어 있습니다.

**정답 SQL도 `runner.run`으로 돌립니다.** 정답이라고 특별 대우하지 않습니다. SqlGuard와 읽기 전용 계정이라는 같은 문을 지납니다. 만약 정답 SQL이 검사에 걸린다면, 그건 에이전트가 아니라 평가 세트가 틀린 것입니다.

```java
boolean ok = r.result() != null && SqlEval.sameResult(gold, r.result());
```

**검사에 떨어진 답은 틀림으로 셉니다.** 실습 5에서 답을 숨겼다면 `result`가 `null`입니다. 사용자에게 답을 못 줬으니 시험에서도 틀린 것입니다.

**문항마다 `try`로 감쌉니다.** 한 문항에서 예외가 터져도 나머지 문항은 계속 셉니다. 한 문제 때문에 시험 전체가 무효가 되면 안 됩니다.

**문항을 차례로 돌아갑니다.** 병렬로 돌리면 빠르겠지만, gemini 무료 키는 짧은 시간에 요청이 몰리면 `429`(요청이 너무 많다) 오류를 내기 쉽습니다.

### 실습 6 여기까지 확인

```
src/main/java/com/brunosong/springai/sql/
├── ... (실습 5까지 그대로)
├── NumberCheck.java
├── SqlAgent.java
├── SqlEval.java          ← 새 파일
└── SqlController.java    ← /sql/eval 더함
```

- 앱이 뜨고, `GET /sql/eval`이 `pass`, `total`, `cases`를 돌려줍니다.

### 해 보기

```
# @timeout 1200
GET /sql/eval
GET /sql/eval?model=gemini
```

> gemma4로 약 4~6분, gemini로 약 2~3분 걸렸습니다.

1. 두 모델의 합격률을 적습니다. **틀린 문항마다** `expected`와 `got`, `sql`을 보고 "진짜 틀림 / 채점이 틀림 / 답을 못 줌(검사 탈락이나 오류)"으로 나눕니다.
2. 같은 모델로 한 번 더 돌립니다. 합격률과 **틀린 문항**이 같은가요?
3. 9번 문항(매출 1등 고객)에서 gemini가 맞는 답을 내고도 틀렸다고 나오면, 비교 규칙을 어떻게 고칠까요? 고치면 무엇을 잃나요?
4. (평가 세트 키우기) 문항을 하나 더합니다: "부산 고객이 산 상품을 분류별로 몇 개씩 샀어?" 정답 SQL을 직접 쓰고, 정답이 맞는지 `/sql/run`으로 먼저 확인합니다.

### 하는 법과 답

> [!example]- 1. 합격률과 틀린 문항 나누기 (실행)
> **실제 결과** (최종 코드, 각 한 번)
>
> | | 합격 | 걸린 시간 |
> |---|---|---|
> | gemma4:e4b | **5/10** | 247초 |
> | gemini-3.5-flash-lite | **8/10** | 149초 |
>
> 틀린 문항을 하나씩 열어 보면 이렇습니다.
>
> | 모델 | 문항 | `expected` → `got` | 나누기 | 무슨 일 |
> |---|---|---|---|---|
> | gemma4 | 2 배송 완료 | `[[8]]` → 없음 | 답을 못 줌 | 두 루프 다 SQL을 안 돌림 → 숨김 |
> | gemma4 | 3 가장 비싼 상품 | `[["게이밍 노트북 16"]]` → 없음 | 답을 못 줌 | 없는 열(`product_name`)로 SQL을 쓰고 돌리지 않음 |
> | gemma4 | 7 주문 없는 고객 | `[["한서준"]]` → 없음 | 답을 못 줌 | 두 번째 루프에서 **맞는 SQL**(`NOT IN`)을 썼지만 또 돌리지 않음 |
> | gemma4 | 8 전체 매출 | `[[13066000]]` → 없음 | 답을 못 줌 | 두 번째 루프의 답이 JSON이 아니라 SQL 글자였음(`Unrecognized token 'SELECT'`) |
> | gemma4 | 9 매출 1등 | `[["강수아"]]` → `[[6, 3967000]]` | **진짜 틀림** | 이름 대신 `customer_id`. "고객 ID 6번"이라고 답함. **검사 세 가지는 통과**(`verified: true`) |
> | gemini | 8 전체 매출 | `[[13066000]]` → 없음 | 답을 못 줌 (**API 오류**) | `Failed to generate content`가 두 번 → 숨김 |
> | gemini | 9 매출 1등 | `[["강수아"]]` → `[["강수아", 3967000]]` | **채점이 틀림** | 맞는 답에 매출 열을 더 붙임 |
>
> **답**: 5/10, 8/10이라는 숫자 하나만 보면 놓치는 게 많습니다.
>
> gemini의 진짜 실력은 10문항 중 **틀린 것 0개**에 가깝습니다. 하나는 API 오류였고, 하나는 채점 규칙이 엄격해서 틀렸다고 한 것입니다.
>
> gemma4는 **SQL을 못 써서가 아니라 도구를 안 불러서** 많이 떨어졌습니다. 7번은 SQL이 맞았고, 3번도 열 이름 하나만 틀렸습니다. 모델을 바꾸지 않고 고친다면 "도구를 부르게 만드는 것"(프롬프트, 길 ①)이 먼저입니다.
>
> gemma4 9번은 **검사가 못 잡은 진짜 오답**입니다. 7-2의 "G와 H" 절에서 말한 "SQL이 질문에 맞나"는 이렇게 평가 세트로만 잡힙니다.
>
> 그래서 평가 결과는 **합격률과 틀린 문항 분류를 같이** 봅니다.

> [!example]- 2. 한 번 더 돌리면 (실행)
> **실제**: 같은 질문 세트를 버전을 바꿔 가며 돌린 기록이 실습 5 해 보기 4의 표입니다. gemini는 9/10 → 8/10, gemma4는 4/10 → 4/10 → 5/10이었습니다. 합격 수가 비슷해도 **틀린 문항이 매번 달랐습니다.** gemma4는 한 번은 1번(서울 고객)을 맞히고 다른 번에는 못 맞혔습니다.
>
> **답**: 10문항을 한 번 돌리는 건 표본이 너무 작습니다. 1문항이 10%p입니다. 버전을 제대로 비교하려면 세 가지를 합니다. 문항을 30~50개로 늘립니다. 같은 조건으로 3번 이상 돌려 평균을 봅니다. API 오류처럼 **모델 실력과 상관없는 실패는 따로 셉니다.**

> [!example]- 3. 열을 더 붙인 맞는 답 (예상)
> **답**: 고치는 방법은 셋입니다. 어느 것이든 잃는 게 있습니다.
>
> | 방법 | 어떻게 | 잃는 것 |
> |---|---|---|
> | ① 정답 열이 모델 결과에 **들어 있으면** 맞음 | 정답의 열마다, 모델 결과의 어느 열과 값이 같은지 찾습니다 | `SELECT *`처럼 다 가져오면 늘 맞습니다. 열 수 상한을 같이 둡니다 |
> | ② 정답을 여러 개 둡니다 | `강수아` / `강수아, 3967000` 둘 다 정답 | 문항마다 손이 많이 갑니다 |
> | ③ 답 문장을 봅니다 | 결과가 아니라 "강수아"가 답에 있는가 | 숫자 검사처럼 글자 비교의 한계를 다시 떠안습니다 |
>
> 텍스트→SQL 벤치마크 연구들도 이 문제를 안고 있습니다. 완벽한 규칙은 없습니다. 그러니 **틀린 문항을 사람이 훑어보는 단계를 빼지 않습니다.**

> [!example]- 4. 문항 하나 더하기 (예상)
> **하는 법**: 정답 SQL을 먼저 쓰고 `/sql/run`으로 결과를 확인한 뒤 `SqlEval.CASES`에 넣습니다. 예시 정답은 이렇습니다.
>
> ```sql
> SELECT p.category, SUM(i.quantity)
> FROM customers c JOIN orders o ON o.customer_id = c.id
> JOIN order_items i ON i.order_id = o.id JOIN products p ON p.id = i.product_id
> WHERE c.city = '부산'
> GROUP BY p.category
> ```
>
> **생각할 것**: 질문에 "취소 빼고"가 없습니다. 그런데 조은우(부산)의 109번 주문은 취소입니다. 넣어야 할까, 빼야 할까요?
>
> **질문이 애매하면 정답도 애매합니다.** 평가 세트를 만들다 보면 질문을 더 분명하게 고치게 됩니다("취소된 주문은 빼고"를 붙이기). 이것도 평가 세트를 만드는 이유 중 하나입니다. 사용자가 실제로 이런 애매한 질문을 한다면, 에이전트가 "취소된 주문도 넣을까요?"라고 되묻게 만드는 것도 방법입니다.

---

← 이전: [[Spring AI 18-2 한 번에 SQL과 SQL 에이전트]] / → 다음: [[Spring AI 18-5 테스트 코드]] / 면접: [[Spring AI 18-4 면접 질문]] / 개요: [[Spring AI 18 텍스트 SQL 에이전트]]
