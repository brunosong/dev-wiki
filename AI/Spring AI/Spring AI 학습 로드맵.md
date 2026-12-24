# Spring AI 학습 로드맵

> Spring AI를 장(주제)별로 하나씩 실습하면서 정리하는 학습 문서입니다.
> 장마다 패키지를 하나씩 만들고(`com.brunosong.springai.<주제>`), 문서도 장마다 하나씩 만듭니다.

- Spring Boot 4.1.2 / Spring AI 2.0.2 / Java 21 / Gradle
- Gemini(`gemini-2.5-flash`, 무료 API) + Ollama(`gemma3`, 로컬)
- 코드: https://github.com/brunosong/springai (`docs/` 폴더에 같은 내용의 문서가 있습니다)
- 앱 코드는 `app/` 모듈에 있습니다 (`app/src/main/...`). 문서의 `src/main/...` 경로는 앞에 `app/`을 붙여 읽습니다. 디지털 트윈은 `com.brunosong.springai.digitaltwin` 패키지(`/twin`)
- 기초가 흔들리면: [[Spring AI 기초 로드맵]] (LLM 원리 → Spring과 Java → Spring AI 다시 → 에이전트 바닥)

---

## 목차

| 장    | 문서                                    | 배우는 것                                                                                           | 상태                     |
| ---- | ------------------------------------- | ----------------------------------------------------------------------------------------------- | ---------------------- |
| 00   | [[Spring AI 00 프로젝트 세팅]]              | 버전 선택, 의존성, 모델 2개 설정, API 키 관리                                                                  | 완료                   |
| 01   | [[Spring AI 01 Basic]]                | ChatClient, system 메시지, temperature, 토큰, `defaultXxx`                                           | 완료                   |
| 02   | [[Spring AI 02 Prompt]]               | 템플릿 변수, `.st` 파일, `.messages()`, Few-shot                                                       | 완료 (실습 4, 6 남음)      |
| 03   | [[Spring AI 03 Structured Output]]    | `.entity()`, `List<T>`, enum, `responseEntity()`                                                | 완료 (실습 4, 6 남음)      |
| 04   | [[Spring AI 04 Streaming]]            | `stream()`, `Flux`, SSE, EventSource                                                            | 완료                   |
| 05   | [[Spring AI 05 Memory]]               | ChatMemory, MessageChatMemoryAdvisor, 대화 ID, 윈도우                                                | 완료 (실습 4~6 남음)       |
| 06   | [[Spring AI 06 Tool Calling]]         | `@Tool`, `@ToolParam`, `defaultTools`, `ToolContext`, `returnDirect`                            | 완료                   |
| 07   | [[Spring AI 07 Embedding]]            | EmbeddingModel, 코사인 유사도, 의미 검색, RAG 맛보기                                                         | 완료 (실습 2~6 결과 정리 남음) |
| 08   | [[Spring AI 08 RAG]]                  | VectorStore, QuestionAnswerAdvisor, 필터, 청킹(ETL), RetrievalAugmentationAdvisor                   | 완료                   |
| 09   | [[Spring AI 09 Advisor]]              | SimpleLoggerAdvisor, CallAdvisor, BaseAdvisor, order, context, 단락                               | 완료                   |
| 10   | [[Spring AI 10 MCP]]                  | `@McpTool`, MCP 서버/클라이언트, Resource/Prompt, Streamable HTTP/STDIO                                | 진행 중                |
| 11   | [[Spring AI 11 Agent 기초]]             | 에이전트 루프, `ToolCallingAdvisor`, 호출 횟수 제한, Plan-and-Execute, 에이전트 vs 워크플로                         | 진행 중                |
| 12   | [[Spring AI 12 워크플로 패턴]]              | 체인, 라우팅, 병렬, 오케스트레이터-워커, 평가-개선, 대체 경로, `StructuredOutputValidationAdvisor`                      | 진행 중                |
| 13   | [[Spring AI 13 위키 학습 도우미]]            | 에이전틱 검색, 파일 도구와 문맥 예산, 출처 검사, 퀴즈 출제, 포인트별 채점 + 코드 판정                                             | 진행 중                |
| 14   | [[Spring AI 14 코드 리뷰 에이전트]]           | git 도구와 명령/옵션 주입 막기, diff 줄 번호, 지적 위치 검증, 관점별 병렬 리뷰 + 코드로 합치기                                    | 진행 중                |
| 15   | [[Spring AI 15 GitLab MR 리뷰 봇]]       | 웹훅(토큰, 거르기, 큐), MR 커밋 fetch, 토큰 지키기, 댓글 규칙(소음 줄이기), 중복 방지 표시                                       | 진행 중                |
| 15-1 | [[Spring AI 15-1 GitLab MR 머지 막기]]    | 커밋 상태 `ai-review`, Pipelines must succeed, 남은 HIGH로 판정, Resolve 후 다시 판정                         | 진행 중                |
| 15-2 | [[Spring AI 15-2 GitLab MR 봇 실무 마무리]] | Note Hook으로 바로 판정, `@Scheduled` 주기 점검(안전망), 큐 분리, 실패 재시도 한도, 멱등 판정                              | 진행 중                |
| 16   | [[Spring AI 16 평가와 관측]]               | `RelevancyEvaluator`, `FactCheckingEvaluator`, 평가 세트와 합격률, `Evaluator` 직접 구현, Actuator 지표(토큰과 시간) | 진행 중                |
| 17   | [[Spring AI 17 리서치 에이전트]]             | Tavily 검색과 jsoup 읽기 도구, SSRF 막기, 소주제 병렬 조사, 출처와 인용 검사, 문장 ↔ 노트 채점                                 | 진행 중                |
| 17-1 | [[Spring AI 17-1 검색과 페이지 읽기]]         | 실습 1~2: Tavily 검색 도구, jsoup 페이지 읽기, 내부 주소 막기(SSRF)                                              | 진행 중                |
| 17-2 | [[Spring AI 17-2 소주제와 조사원]]           | 실습 3~4: 소주제 나누기, 조사원 에이전트 루프, 출처 검사, 덜 읽으면 한 번 더 시키기                                            | 진행 중                |
| 17-3 | [[Spring AI 17-3 병렬 조사와 보고서]]         | 실습 5: 인용 검사, 번호 붙은 보고서, 조사원 병렬 실행                                                               | 진행 중                |
| 17-4 | [[Spring AI 17-4 채점과 그라운딩 비교]]        | 실습 6~7: 문장 ↔ 노트 FactChecking, Gemini 검색 그라운딩 비교                                                 | 진행 중                |
| 17-5 | [[Spring AI 17-5 면접 질문]]              | 면접에서 들어올 질문 20개, 답하는 틀(문제 → 선택지 → 이유 → 대가), 미리 잴 숫자                                             | 진행 중                |
| 18   | [[Spring AI 18 텍스트 SQL 에이전트]]         | 텍스트→SQL, 읽기 전용 계정, JSqlParser 검사와 한도, 한 번에 vs 에이전트, 답 검사(돌려 본 SQL, 숫자), 실행 정확도 평가                 | 진행 중                |
| 18-1 | [[Spring AI 18-1 DB와 읽기 전용 안전장치]]     | 실습 1~2: H2 쇼핑몰 DB, reader 계정, 표와 열 설명, SqlGuard(JSqlParser), 줄 수와 시간 한도                           | 진행 중                |
| 18-2 | [[Spring AI 18-2 한 번에 SQL과 SQL 에이전트]] | 실습 3~4: 스키마 넣고 한 번에, SQL 에이전트 루프(표 보기 → 쿼리 → 고치기)                                               | 진행 중                |
| 18-3 | [[Spring AI 18-3 답 검사와 평가]]           | 실습 5~6: 돌려 본 SQL인가, 숫자 검사, 한 번 더(코드가 대신 돌리기), 실행 정확도 평가 세트                                       | 진행 중                |
| 18-4 | [[Spring AI 18-4 면접 질문]]              | 면접에서 들어올 질문 19개, 답하는 틀, 미리 잴 숫자                                                                 | 진행 중                |
| 18-5 | [[Spring AI 18-5 테스트 코드]] | JUnit 5, AssertJ, `@ParameterizedTest`, SqlGuard 테스트 직접 치기, 테스트용 H2, 가짜 `ChatModel`로 에이전트 검사 시험 | 진행 중 |
| 19   | [[Spring AI 19 고객지원 에이전트]] | 고객 화면의 에이전트: 고객 번호 칸 없는 도구, 주문 MCP를 코드가 부르기, 규정 RAG, 인용 검사, 대화 기억, 환불 신청, 사람 승인, 멱등 키, 개인정보 가리기, 시나리오 평가 | 진행 중 |
| 19-1 | [[Spring AI 19-1 주문 MCP와 고객 범위]] | 실습 1~2: 주문 MCP 도구, `callTool`로 코드가 부르기, 없는 주문과 남의 주문 같은 말, 고객 번호는 생성자로, 모델에게 줄 칸 고르기, Gemini 조각 답 | 진행 중 |
| 19-2 | [[Spring AI 19-2 정책 RAG와 대화 기억]] | 실습 3~4: 규정 조항 저장과 메타데이터 필터, 인용 검사와 상담원 연결, 고객별 대화 ID, 보여 준 답만 기억 | 진행 중 |
| 19-3 | Spring AI 19-3 사람 확인과 개인정보 가리기 | 실습 5~6: 환불 신청 도구, 승인 대기열, 멱등 키, "환불됐다" 검사, 개인정보 가리기 | 예정 |
| 19-4 | Spring AI 19-4 시나리오 평가 | 실습 7: 여러 턴 시나리오, 한 일과 새지 않은 것 채점 | 예정 |

---

## 문서 골격

모든 장이 같은 순서입니다.

```
이 장에서 배우는 것
왜 필요한가 / 핵심 개념
실습 (코드 → 흐름 → 실험해 보기)
자주 하는 실수
확인 문제 (정답은 접어 둠)
다음 단계
```

## 진행 방식

- 학습 단계에서는 헥사고날을 적용하지 않습니다. 구조보다 Spring AI 자체를 익히는 게 목적입니다.
- 예제를 정리해서 올릴 때 헥사고날로 다시 만듭니다. ([[헥사고날 아키텍처]] 참고)
- 인터넷 예제는 대부분 Spring AI 1.x 기준입니다. 2.0과 다른 부분은 jar와 소스를 직접 확인하고 문서에 적습니다.
