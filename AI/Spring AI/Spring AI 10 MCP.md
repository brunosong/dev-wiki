# Spring AI 10 MCP

> 상태: 진행 중
> 패키지: 서버 `mcp-server` 모듈(`com.brunosong.mcpserver`) / 클라이언트 `com.brunosong.springai.mcp`
> 전체 목차: [[Spring AI 학습 로드맵]]

---

## 이 장에서 배우는 것

1. MCP가 **왜 생겼는지** (06장 `@Tool`과 무엇이 다른가)
2. `@McpTool`로 **MCP 서버** 만들기 (다른 프로그램이 내 도구를 쓰게 하기)
3. **MCP 클라이언트**로 서버의 도구를 가져와 ChatClient에 붙이기
4. 도구 말고 MCP가 주는 두 가지: **Resource**(읽을거리), **Prompt**(프롬프트 템플릿)
5. 통신 방식 두 가지: **Streamable HTTP**와 **STDIO**
6. 내가 만든 서버를 **Claude Code**에 붙여 보기

---

## 용어 정리

| 용어                               | 설명                                                                                                               |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **MCP** (Model Context Protocol) | AI 앱이 외부 도구와 데이터를 쓰는 방법을 **표준으로 정한 약속(프로토콜).** Anthropic이 2024년에 공개했습니다. "AI용 USB-C"라고 자주 비유합니다.                     |
| **프로토콜** (Protocol)              | 두 프로그램이 주고받는 메시지의 **형식과 순서를 정한 규칙.** HTTP도 프로토콜입니다.                                                               |
| **MCP 서버**                       | 도구와 데이터를 **제공하는** 쪽. 예: 주문 조회 도구를 가진 서버, 파일 시스템 서버, GitHub 서버                                                     |
| **MCP 클라이언트**                    | MCP 서버에 **접속해서** 도구를 가져다 쓰는 쪽. 우리 Spring 앱, Claude Code, Claude Desktop 등                                        |
| **호스트** (Host)                   | 클라이언트를 품고 있는 AI 앱 전체. 이 장에서는 "우리 Spring 앱"이 호스트이자 클라이언트입니다.                                                        |
| **Tool** (도구)                    | 모델이 **호출하는** 함수. 06장 `@Tool`과 같은 것인데, 이번에는 **다른 프로세스**에 있습니다.                                                      |
| **Resource** (리소스)               | 서버가 주는 **읽을거리**(문서, 설정, 파일 내용). `policy://refund` 같은 **URI**로 찾습니다. 모델이 부르는 게 아니라 **앱이 읽어서** 넣습니다.                 |
| **Prompt** (프롬프트)                | 서버가 주는 **프롬프트 템플릿.** 02장 `.st` 템플릿을 서버가 들고 있는 것이라고 보면 됩니다.                                                        |
| **URI**                          | 자원을 가리키는 주소 형식. `https://...`, `file://...`, `policy://refund` 모두 URI입니다.                                          |
| **Transport** (전송 방식)            | 클라이언트와 서버가 메시지를 **어떤 길로** 주고받는지. MCP는 STDIO와 Streamable HTTP를 씁니다.                                                |
| **STDIO** (표준 입출력)               | 클라이언트가 서버를 **자식 프로세스로 실행**하고, 그 프로세스의 표준 입력/출력(`System.in`/`System.out`)으로 메시지를 주고받는 방식. 네트워크가 필요 없습니다.            |
| **Streamable HTTP**              | HTTP 엔드포인트 하나(`/mcp`)로 주고받는 방식. 필요하면 응답을 스트림(SSE)으로 보냅니다. **2.0.2의 기본값.**                                         |
| **SSE** (Server-Sent Events)     | 서버가 클라이언트에 이벤트를 계속 밀어 주는 HTTP 방식 (04장에서 써 봤습니다). MCP 예전 방식(`/sse`)은 이제 **구식**입니다.                                   |
| **JSON-RPC**                     | "이 이름의 함수를 이 인자로 불러줘"를 JSON으로 보내는 규칙. MCP 메시지는 모두 JSON-RPC 2.0 형식입니다. 예: `{"method":"tools/call","params":{...}}` |
| **초기화** (Initialize)             | 클라이언트가 서버에 처음 붙을 때 **서로 버전과 기능(capabilities)을 알려 주는** 인사 단계                                                      |
| **Capabilities**                 | "나는 tools, resources, prompts를 지원해"처럼 서버/클라이언트가 **할 수 있는 일 목록**                                                  |
| **`ToolCallbackProvider`**       | `ToolCallback` 여러 개를 묶어서 주는 부품. MCP 클라이언트는 서버의 도구들을 **이 형태로** 바꿔 줍니다. → ChatClient에 그대로 붙입니다.                      |
| **SYNC / ASYNC**                 | 동기(결과 나올 때까지 기다림) / 비동기(`Mono`/`Flux`). 이 장은 **SYNC**만 씁니다.                                                       |
| **MCP Inspector**                | MCP 서버를 브라우저에서 눌러 보며 테스트하는 공식 도구. Node.js(`npx`)로 실행합니다.                                                          |

---

## 1. 큰 그림

### 06장 `@Tool`과 무엇이 다른가

06장에서는 도구가 **우리 앱 안**에 있었습니다.

```
[우리 앱] ChatClient ──tools──▶ DateTimeTools (@Tool, 같은 JVM)
```

그런데 도구를 **여러 AI 앱이 같이 쓰고 싶다면?** 우리 Spring 앱도, Claude Code도, 동료의 파이썬 앱도 "주문 조회"를 쓰고 싶습니다. 앱마다 같은 도구를 또 만들 수는 없습니다.

MCP는 도구를 **별도 서버**로 빼고, 접속하는 방법을 표준으로 정했습니다.

```
                  ┌──────────── MCP 서버 (mcp-server, :8081) ───────────┐
                  │  @McpTool getOrderStatus / @McpResource / @McpPrompt │
                  └──────────────────────▲──────────────────────────────┘
                                         │  JSON-RPC (Streamable HTTP /mcp 또는 STDIO)
            ┌────────────────────────────┼──────────────────────────┐
     [우리 Spring 앱 :8080]        [Claude Code]              [다른 언어 앱]
      MCP 클라이언트                MCP 클라이언트              MCP 클라이언트
```

- 서버를 **한 번** 만들면 MCP를 아는 **모든 AI 앱**이 쓸 수 있습니다.
- 반대로 남이 만든 MCP 서버(GitHub, 파일 시스템, DB…)를 우리 앱이 **코드 없이 설정만으로** 가져다 쓸 수 있습니다.

### 호출 흐름 (도구 하나 부를 때)

```
1. 앱 시작 → 클라이언트가 서버에 initialize (버전/capabilities 교환)
2. 클라이언트: tools/list → 도구 목록(이름, 설명, 입력 스키마) 받음
3. Spring AI가 이 목록을 ToolCallback으로 바꿈 (SyncMcpToolCallbackProvider)
4. ChatClient.toolCallbacks(provider) → 모델에 도구 목록 전달  ← 여기부터는 06장과 같다
5. 모델: "getOrderStatus(A100) 불러줘"
6. 클라이언트: tools/call → 서버가 실제 메서드 실행 → 결과 반환
7. 결과를 모델에 다시 넣고 최종 답 생성
```

> 4~7은 06장과 **완전히 같습니다.** 달라진 것은 "도구 실행이 네트워크 너머에서 일어난다"는 것뿐입니다.

### 이 장의 프로젝트 구조

서버와 클라이언트는 **다른 앱**이어야 합니다. (같은 앱에 두면 클라이언트가 시작하면서 아직 안 뜬 자기 서버에 접속하려다 실패합니다.) 그래서 Gradle 하위 모듈을 하나 만듭니다.

```
springai/
├─ settings.gradle            ← include 'mcp-server' 추가
├─ build.gradle               ← (기존 앱) MCP 클라이언트 의존성 추가
├─ src/main/java/.../springai/mcp/McpClientController.java
└─ mcp-server/                ← 새 모듈 (MCP 서버, 포트 8081)
   ├─ build.gradle
   └─ src/main/java/com/brunosong/mcpserver/
      ├─ McpServerApplication.java
      └─ OrderMcpService.java
```

### 2.0.2에서 확인한 것 (jar 직접 확인)

인터넷 예제는 대부분 1.x 기준이라 아래가 다릅니다.

| 항목 | 1.x 예제 | **2.0.2** |
| --- | --- | --- |
| 어노테이션 패키지 | `org.springaicommunity.mcp.annotation` | **`org.springframework.ai.mcp.annotation`** |
| 서버 기본 통신 방식 | SSE (`/sse`) | **Streamable HTTP** (`spring.ai.mcp.server.protocol` 기본 `streamable`) |
| 서버 엔드포인트 | `/sse`, `/mcp/message` | **`/mcp`** (`streamable-http.mcp-endpoint` 기본값) |
| MCP Java SDK | 0.x | **`io.modelcontextprotocol.sdk:mcp` 2.1.0** (Jackson 3) |

- 스타터: 서버 `spring-ai-starter-mcp-server-webmvc`, 클라이언트 `spring-ai-starter-mcp-client` (BOM 2.0.2에 있음)
- 클라이언트가 만드는 빈: `SyncMcpToolCallbackProvider mcpToolCallbacks` (`McpToolCallbackAutoConfiguration`)

---

## 2. 실습 1: MCP 서버 만들기

### 2-1. 모듈 추가

> 모듈 뼈대는 만들어 두었습니다. (`settings.gradle`, `mcp-server/build.gradle`, `application.yaml`, `McpServerApplication.java`) 아래 내용은 무엇이 들어 있는지 설명입니다. **2-2의 `OrderMcpService`부터 직접** 만듭니다.
>
> 뼈대만 띄워서 확인한 결과 (2026-11-12): 2-3의 curl initialize 요청에 `200`, `Mcp-Session-Id` 헤더, `serverInfo: order-server 1.0.0`이 왔습니다. 도구가 없어도 `capabilities`에는 `tools`, `resources`, `prompts`, `completions`, `logging`이 모두 들어 있습니다.

**`settings.gradle`**

```groovy
rootProject.name = 'springai'
include 'mcp-server'
```

**`mcp-server/build.gradle`**

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.1.2'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.brunosong'
version = '0.0.1-SNAPSHOT'

java {
    toolchain { languageVersion = JavaLanguageVersion.of(21) }
}

repositories { mavenCentral() }

dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-mcp-server-webmvc'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
}

dependencyManagement {
    imports { mavenBom "org.springframework.ai:spring-ai-bom:2.0.2" }
}
```

> 서버에는 **모델 의존성이 없습니다.** MCP 서버는 LLM을 부르지 않습니다. 도구를 **제공만** 합니다.

**`mcp-server/src/main/resources/application.yaml`**

```yaml
server:
  port: 8081

spring:
  application:
    name: mcp-server
  ai:
    mcp:
      server:
        name: order-server       # 클라이언트에 알려 줄 서버 이름
        version: 1.0.0
        type: SYNC
        protocol: STREAMABLE     # 기본값이지만 눈에 보이게 적어 둔다
        instructions: "주문 상태 조회와 환불 정책을 제공하는 서버"

logging:
  level:
    io.modelcontextprotocol: DEBUG   # 오가는 JSON-RPC 메시지 보기
```

### 2-2. 도구 만들기: `@McpTool`

**`McpServerApplication.java`**

```java
package com.brunosong.mcpserver;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class McpServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(McpServerApplication.class, args);
    }
}
```

**`OrderMcpService.java`**

```java
package com.brunosong.mcpserver;

import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.mcp.annotation.McpTool;
import org.springframework.ai.mcp.annotation.McpToolParam;
import org.springframework.stereotype.Component;

import java.util.Map;

@Slf4j
@Component
public class OrderMcpService {

    private final Map<String, String> orders = Map.of(
            "A100", "배송 중 (내일 도착 예정)",
            "A200", "배송 완료",
            "A300", "결제 대기");

    @McpTool(name = "getOrderStatus", description = "주문 번호로 주문 상태를 조회한다")
    public String getOrderStatus(
            @McpToolParam(description = "주문 번호. 예: A100", required = true) String orderId) {
        log.info("[mcp-server] getOrderStatus({})", orderId);
        return orders.getOrDefault(orderId, "없는 주문 번호입니다: " + orderId);
    }
}
```

- 06장 `@Tool` ↔ `@McpTool`, `@ToolParam` ↔ `@McpToolParam`. 모양이 거의 같습니다.
- `@Component`만 붙이면 **어노테이션 스캐너**(`spring.ai.mcp.server.annotation-scanner.enabled`, 기본 켜짐)가 찾아서 서버에 등록합니다.

### 2-3. 실행

```bash
./gradlew :mcp-server:bootRun
```

로그에서 서버 이름, 등록된 도구 개수를 확인합니다.

### 해 보기: 서버를 직접 두드려 보기

**방법 A: MCP Inspector** (Node.js 필요)

```bash
npx @modelcontextprotocol/inspector
```

- 브라우저가 열리면 Transport `Streamable HTTP`, URL `http://localhost:8081/mcp` → Connect
- **Tools** 탭 → `getOrderStatus` → `A100` 넣고 실행
- 서버 로그에 `[mcp-server] getOrderStatus(A100)`이 찍히는지 확인

**방법 B: curl로 initialize만 보내 보기** (MCP가 그냥 JSON이라는 걸 눈으로 확인)

```bash
curl -s -X POST http://localhost:8081/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}'
```

- 응답의 `serverInfo.name`이 `order-server`인지, `capabilities`에 무엇이 있는지 봅니다.
- 응답 헤더에 `Mcp-Session-Id`가 오는지도 봅니다. (`curl -i`)

> 직접 돌려 본 결과: (실습 후 채우기)

---

## 3. 실습 2. MCP 클라이언트: 서버의 도구를 ChatClient에 붙이기

### 3-1. 의존성과 접속 설정 (기존 `springai` 앱)

**`build.gradle`** 에 추가

```groovy
implementation 'org.springframework.ai:spring-ai-starter-mcp-client'
```

**`application.yaml`** 에 추가

```yaml
spring:
  ai:
    mcp:
      client:
        name: springai-client
        type: SYNC
        request-timeout: 30s
        streamable-http:
          connections:
            order-server:                  # 연결 이름 (내가 정함)
              url: http://localhost:8081   # endpoint 기본값 /mcp
```

> 주의: 이제 `springai` 앱은 **시작할 때 서버에 접속**합니다. **서버를 먼저 띄우고** 앱을 띄웁니다.

### 3-2. 컨트롤러

**`com/brunosong/springai/mcp/McpClientController.java`**

```java
package com.brunosong.springai.mcp;

import io.modelcontextprotocol.client.McpSyncClient;
import io.modelcontextprotocol.spec.McpSchema;
import lombok.extern.slf4j.Slf4j;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.mcp.SyncMcpToolCallbackProvider;
import org.springframework.ai.tool.ToolCallback;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.Arrays;
import java.util.List;

@Slf4j
@RestController
@RequestMapping("/mcp-client")
public class McpClientController {

    private final ChatClient ollama;
    private final SyncMcpToolCallbackProvider mcpTools;   // 스타터가 만들어 준 빈
    private final List<McpSyncClient> clients;            // 연결마다 하나

    public McpClientController(@Qualifier("ollamaChatClient") ChatClient ollama,
                               SyncMcpToolCallbackProvider mcpTools,
                               List<McpSyncClient> clients) {
        this.ollama = ollama;
        this.mcpTools = mcpTools;
        this.clients = clients;
    }

    // 1) 서버에서 받아 온 도구 목록 (Spring AI가 ToolCallback으로 바꾼 모습)
    @GetMapping("/tools")
    public List<String> tools() {
        return Arrays.stream(mcpTools.getToolCallbacks())
                .map(ToolCallback::getToolDefinition)
                .map(d -> d.name() + " : " + d.description())
                .toList();
    }

    // 2) 모델이 MCP 도구를 쓰게 하기
    @GetMapping("/ask")
    public String ask(@RequestParam(defaultValue = "주문 A100 지금 어디쯤이야?") String q) {
        return ollama.prompt()
                .user(q)
                .toolCallbacks(mcpTools)   // 06장의 .tools(new DateTimeTools()) 자리
                .call()
                .content();
    }
}
```

> 모델은 06장에서 쓴 **tools 지원 모델**(`gemma4:e4b`)이어야 합니다. (`ollama show <모델>`의 Capabilities에 `tools`)
> `ollamaChatClient`에는 09장에서 넣은 `defaultAdvisors(MaskingAdvisor, TimingAdvisor)`가 붙어 있습니다. 그래서 MCP 호출도 `[timing]` 로그로 시간이 찍힙니다. 도구를 거치면 모델을 두 번 부르니까 시간이 얼마나 늘어나는지도 같이 봅니다.

### 3-3. 흐름

```
GET /mcp-client/ask?q=주문 A100 지금 어디쯤이야?
 → ChatClient: 모델에 질문 + 도구 목록(getOrderStatus…) 전달
 → 모델: getOrderStatus(orderId="A100") 호출 요청
 → SyncMcpToolCallback → McpSyncClient.callTool → HTTP POST :8081/mcp (tools/call)
 → 서버: OrderMcpService.getOrderStatus("A100") → "배송 중 (내일 도착 예정)"
 → 모델: 결과를 보고 최종 답 생성
```

### 해 보기

1. `GET /mcp-client/tools`: 도구 **이름이 서버에서 붙인 그대로인지**, 앞에 뭔가 붙는지 확인합니다. (클라이언트에 `McpToolNamePrefixGenerator` 빈이 있습니다. 여러 서버의 도구 이름이 겹칠 때를 대비한 것)
2. `GET /mcp-client/ask`: **서버 로그**에 `[mcp-server] getOrderStatus(A100)`이 찍히는지 봅니다. 도구가 **다른 프로세스**에서 실행된 증거입니다.
3. `q=주문 Z999 상태 알려줘`: 없는 주문일 때 모델이 뭐라고 답하나요?
4. 서버를 끈 상태에서 `/ask`를 부르면? 서버를 끈 상태에서 **앱을 시작**하면?
5. `.toolCallbacks(mcpTools)`를 빼고 같은 질문 → 모델이 지어내는지 봅니다. (06장 실험과 비교)

> 직접 돌려 본 결과: (실습 후 채우기)

---

## 4. 실습 3: 클라이언트로 서버 들여다보기 (`McpSyncClient`)

`ToolCallbackProvider`는 도구만 다룹니다. 서버 정보나 Resource/Prompt는 **`McpSyncClient`를 직접** 씁니다.

```java
    // 3) 연결된 서버 정보
    @GetMapping("/servers")
    public List<String> servers() {
        return clients.stream()
                .map(c -> c.getServerInfo().name() + " " + c.getServerInfo().version())
                .toList();
    }

    // 4) 도구 원본 목록 (MCP 형식 그대로: 이름, 설명, 입력 스키마)
    @GetMapping("/raw-tools")
    public List<McpSchema.Tool> rawTools() {
        return clients.getFirst().listTools().tools();
    }
```

### 해 보기

- `/raw-tools`의 `inputSchema`를 봅니다. `@McpToolParam(description=..., required=true)`가 **JSON 스키마**로 어떻게 바뀌었나요? (06장에서 모델에 가던 스키마와 같은 모양인지 비교)

> 직접 돌려 본 결과: (실습 후 채우기)

---

## 5. 실습 4: Resource와 Prompt

### 5-0. 먼저 이해하기: MCP 서버가 주는 세 가지

지금까지(실습 1~3) 서버는 **도구(Tool)** 하나만 줬습니다. 그런데 MCP 서버는 원래 **세 종류**를 줄 수 있습니다. 실습 2에서 curl로 initialize를 보냈을 때 `capabilities`에 `tools`, `resources`, `prompts`가 같이 있던 게 이것입니다.

비유: MCP 서버 = **회사의 "주문팀"**, 우리 앱 = **상담원(사람)**, 모델 = **상담원 옆의 AI 비서**

| 종류           | 주문팀이 주는 것                              | 누가 "쓰자"고 정하나                     | 우리 코드에서는                                           |
| ------------ | -------------------------------------- | -------------------------------- | -------------------------------------------------- |
| **Tool**     | "A100 조회해 줘" 하면 **대신 일을 해 주는 창구**      | **모델(AI 비서)** 이 질문을 보고 스스로       | `.tools(mcpTools)`로 모델에게 넘기기만 함                    |
| **Resource** | 공유 폴더에 올려 둔 **문서** (환불 정책.txt)         | **앱(상담원)** 이 "이 문서 필요해" 하고 직접 꺼냄 | `readResource("policy://refund")` → 프롬프트에 붙임       |
| **Prompt**   | 팀이 만들어 둔 **상담 멘트 양식** ("주문 ___ 안내해 줘") | **앱(상담원)** 이 양식을 골라 빈칸을 채움       | `getPrompt("order-guide", {orderId})` → 완성된 문장을 받음 |

핵심은 **"누가 정하나"** 다.

- **Tool**: 모델이 결정합니다. 우리는 도구 목록만 넘기고, 부를지 말지는 모델 마음입니다. (06장, 실습 2)
- **Resource / Prompt**: **우리 코드가** 결정합니다. 모델은 MCP가 뭔지도 모릅니다. 우리가 서버에서 글을 받아서 프롬프트에 넣어 줄 뿐입니다.

> 그래서 Resource와 Prompt는 **새로운 기능이 아닙니다.** 지금까지 하던 일을 **서버에 맡긴 것**입니다.
>
> | 지금까지 우리 앱 안에서 하던 것 | 실습 4에서는 |
> | --- | --- |
> | 08장: `rag/company-policy.txt`를 **우리 앱이** 읽어서 프롬프트에 넣음 | 환불 정책을 **MCP 서버가** 들고 있고, 우리는 URI로 달라고 함 (Resource) |
> | 02장: `prompts/*.st` 템플릿을 **우리 앱이** 들고 변수를 채움 | 템플릿을 **MCP 서버가** 들고 있고, 우리는 이름과 변수만 보냄 (Prompt) |

**왜 굳이 서버에 맡기나요?**

1. **한 곳에서 관리**: 환불 정책이 바뀌면 서버만 고치면 됩니다. 이 서버에 붙은 모든 앱(우리 Spring 앱, Claude Code…)이 바로 새 정책을 씁니다.
2. **도구를 만든 사람이 사용법도 같이 준다**: 주문팀이 "우리 도구는 이런 멘트로 쓰면 잘 된다"를 Prompt로 같이 배포합니다.
3. **다른 AI 앱에서 바로 보인다**: Claude Code에서는 서버의 Prompt가 **슬래시 명령**(`/mcp__order-server__order-guide`)으로, Resource는 **`@` 멘션**으로 나타납니다. (실습 6에서 확인)

### 5-1. 실제로 오가는 메시지 (JSON-RPC)

코드를 보기 전에, 선 위로 무엇이 오가는지 먼저 봅니다. 아래는 클라이언트가 서버에 보내는 요청과 받는 응답입니다. (`logging.level.io.modelcontextprotocol: DEBUG`라 서버 로그에서 비슷한 모양이 보입니다.)

**Resource**: 목록 보기 → 하나 읽기

```jsonc
// ① resources/list : "무슨 문서 있어?"
→ {"method":"resources/list"}
← {"resources":[{"uri":"policy://refund","name":"refund-policy",
                 "description":"환불 정책","mimeType":"text/plain"}]}

// ② resources/read : "policy://refund 내용 줘"
→ {"method":"resources/read","params":{"uri":"policy://refund"}}
← {"contents":[{"uri":"policy://refund","mimeType":"text/plain",
                "text":"1. 배송 완료 후 7일 이내 환불 가능\n2. ..."}]}
```

**Prompt**: 목록 보기 → 빈칸 채워서 받기

```jsonc
// ① prompts/list : "무슨 양식 있어? 빈칸은 뭐야?"
→ {"method":"prompts/list"}
← {"prompts":[{"name":"order-guide","description":"주문 상태를 고객에게 안내하는 문장을 만든다",
               "arguments":[{"name":"orderId","description":"주문 번호","required":true}]}]}

// ② prompts/get : "order-guide 양식에 orderId=A100 넣어서 줘"
→ {"method":"prompts/get","params":{"name":"order-guide","arguments":{"orderId":"A100"}}}
← {"description":"주문 안내",
   "messages":[{"role":"user",
                "content":{"type":"text","text":"주문 A100의 상태를 조회해서, 고객에게 친절하게 두 문장으로 안내해줘."}}]}
```

> 주의: `prompts/get`의 응답은 **모델의 답이 아닙니다.** 서버는 LLM이 없습니다. 빈칸을 채운 **메시지(질문 글)** 를 돌려줄 뿐입니다. 이 글을 모델에 보내는 건 우리 앱이 합니다.

비교: Tool은 `tools/list` → `tools/call`. 세 가지 모두 **"목록 → 하나 사용"** 으로 모양이 같습니다.

| | 목록 | 사용 |
| --- | --- | --- |
| Tool | `tools/list` | `tools/call` (모델이 요청할 때 Spring AI가 보냄) |
| Resource | `resources/list` | `resources/read` (우리 코드가 보냄) |
| Prompt | `prompts/list` | `prompts/get` (우리 코드가 보냄) |

### 5-2. 서버에 추가 (`mcp-server` → `OrderMcpService`)

기존 `getOrderStatus` 아래에 메서드 두 개를 추가합니다.

```java
import io.modelcontextprotocol.spec.McpSchema;
import org.springframework.ai.mcp.annotation.McpArg;
import org.springframework.ai.mcp.annotation.McpPrompt;
import org.springframework.ai.mcp.annotation.McpResource;
import java.util.List;

    // ── Resource: 읽을거리 ────────────────────────────────
    @McpResource(
            uri = "policy://refund",        // 이 문서의 주소. 클라이언트는 이걸로 달라고 한다
            name = "refund-policy",         // 목록에 보일 이름
            description = "환불 정책",        // 목록에 보일 설명
            mimeType = "text/plain")        // 내용 형식 (일반 텍스트)
    public String refundPolicy() {
        log.info("[mcp-server] resources/read policy://refund");
        return """
               1. 배송 완료 후 7일 이내 환불 가능
               2. 단순 변심은 왕복 배송비 6,000원 고객 부담
               3. 결제 대기 주문은 바로 취소 가능
               """;
    }

    // ── Prompt: 프롬프트 양식 ──────────────────────────────
    @McpPrompt(name = "order-guide", description = "주문 상태를 고객에게 안내하는 문장을 만든다")
    public McpSchema.GetPromptResult orderGuide(
            @McpArg(name = "orderId", description = "주문 번호", required = true) String orderId) {
        log.info("[mcp-server] prompts/get order-guide({})", orderId);

        // 빈칸(orderId)을 채운 질문 글
        String text = "주문 " + orderId + "의 상태를 조회해서, 고객에게 친절하게 두 문장으로 안내해줘.";

        // "user 역할의 메시지 1개"로 돌려준다 (02장 .messages()의 UserMessage와 같은 것)
        return new McpSchema.GetPromptResult("주문 안내",
                List.of(new McpSchema.PromptMessage(McpSchema.Role.USER, new McpSchema.TextContent(text))));
    }
```

코드 읽기:

| 부분                          | 뜻                                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------------- |
| `uri = "policy://refund"`   | `policy://`는 **내가 지은 이름**입니다. 실제 프로토콜이 아닙니다. 서버 안에서 겹치지만 않으면 `docs://refund`, `file:///refund.txt`도 됩니다. |
| 반환 `String`                 | Spring AI가 `contents: [{text: ...}]` 모양으로 바꿔 줍니다.                                                      |
| `@McpArg`                   | Prompt의 **빈칸.** `prompts/list` 응답의 `arguments`가 됩니다. (`@McpToolParam`과 같은 역할)                          |
| `GetPromptResult(설명, 메시지들)` | 메시지를 **여러 개**(예: system + user, Few-shot 예시) 돌려줄 수도 있습니다. 지금은 user 하나만.                                 |
| `Role.USER`                 | MCP Prompt 메시지 역할은 `USER`와 `ASSISTANT` 두 가지뿐입니다. (system 역할은 없습니다)                                       |

서버를 재시작합니다. `./gradlew :mcp-server:bootRun`

### 5-3. 클라이언트에서 쓰기 (`springai` → `McpClientController`)

실습 3에서 쓴 `clients`(=`List<McpSyncClient>`)를 그대로 씁니다. **Tool은 Spring AI가 알아서 불러 줬지만, Resource와 Prompt는 우리가 직접 부릅니다.**

```java
    // 5) 서버에 어떤 Resource / Prompt가 있는지 목록 보기  (resources/list, prompts/list)
    @GetMapping("/catalog")
    public Map<String, List<String>> catalog() {
        McpSyncClient client = clients.getFirst();
        return Map.of(
                "resources", client.listResources().resources().stream()
                        .map(r -> r.uri() + " : " + r.description())
                        .toList(),
                "prompts", client.listPrompts().prompts().stream()
                        .map(p -> p.name() + " " + p.arguments().stream().map(McpSchema.PromptArgument::name).toList()
                                + " : " + p.description())
                        .toList());
    }

    // 6) Resource 읽어서 프롬프트에 넣기  (resources/read)
    @GetMapping("/refund")
    public String refund(@RequestParam(defaultValue = "어제 받은 물건 그냥 마음이 바뀌었는데 환불돼?") String q) {
        // ① 서버에서 문서 받아 오기
        McpSchema.ReadResourceResult result = clients.getFirst()
                .readResource(new McpSchema.ReadResourceRequest("policy://refund"));

        // ② 내용 꺼내기: contents는 "텍스트 또는 바이너리"를 담는 목록이라 Text로 꺼낸다
        String policy = ((McpSchema.TextResourceContents) result.contents().getFirst()).text();
        log.info("[mcp-client] policy = {}", policy);

        // ③ 08장 RAG처럼 system에 붙여서 질문 (MCP 도구는 안 넘김)
        return ollama.prompt()
                .system("다음 환불 정책만 근거로 답해. 정책에 없는 내용은 모른다고 답해.\n" + policy)
                .user(q)
                .call()
                .content();
    }

    // 7) 서버의 Prompt 양식으로 질문 만들기 + 도구까지 같이  (prompts/get → tools/call)
    @GetMapping("/guide")
    public String guide(@RequestParam(defaultValue = "A100") String orderId) {
        // ① 양식 이름 + 빈칸 값을 보내서 완성된 메시지 받기
        McpSchema.GetPromptResult prompt = clients.getFirst()
                .getPrompt(new McpSchema.GetPromptRequest("order-guide", Map.of("orderId", orderId)));

        // ② 메시지 내용 꺼내기: content도 "텍스트/이미지/..." 중 하나라 Text로 꺼낸다
        String text = ((McpSchema.TextContent) prompt.messages().getFirst().content()).text();
        log.info("[mcp-client] prompt = {}", text);

        // ③ 그 글을 user 메시지로 보내고, 주문 조회 도구도 넘긴다
        return ollama.prompt()
                .user(text)
                .tools(mcpTools)
                .call()
                .content();
    }
```

`import java.util.Map;`을 추가합니다.

> 실습 2에서 `.toolCallbacks(mcpTools)` 대신 `.tools(mcpTools)`를 썼는데, **2.0.2에서는 둘 다 됩니다.** `.tools(Object...)`가 넘어온 객체가 `ToolCallbackProvider`면 그대로 받아 줍니다. (`DefaultChatClient` 바이트코드에서 `instanceof ToolCallbackProvider` 확인)

### 5-4. 흐름 비교

**`/refund`: Resource** (모델은 MCP를 모릅니다)

```
GET /mcp-client/refund?q=마음이 바뀌었는데 환불돼?
 ① [앱 → 서버] resources/read policy://refund          ← 우리 코드가 결정
 ② [서버 → 앱] "1. 배송 완료 후 7일 이내... 6,000원..."
 ③ [앱 → 모델] system: "다음 환불 정책만 근거로 답해.\n1. ...", user: "마음이 바뀌었는데 환불돼?"
 ④ [모델 → 앱] "네, 7일 이내면 가능하고 왕복 배송비 6,000원은 부담하셔야 해요."
```

**`/guide`: Prompt + Tool** (세 가지가 한 번에)

```
GET /mcp-client/guide?orderId=A100
 ① [앱 → 서버] prompts/get order-guide {orderId:A100}  ← 우리 코드가 결정 (Prompt)
 ② [서버 → 앱] "주문 A100의 상태를 조회해서, 고객에게 친절하게 두 문장으로 안내해줘."
 ③ [앱 → 모델] user: ②의 글 + 도구 목록(getOrderStatus)
 ④ [모델] "getOrderStatus(A100) 불러야겠다"                ← 모델이 결정 (Tool)
 ⑤ [앱 → 서버] tools/call getOrderStatus {orderId:A100}
 ⑥ [서버 → 앱] "배송 중 (내일 도착 예정)"
 ⑦ [모델 → 앱] "고객님, 주문하신 A100은 현재 배송 중입니다. 내일 도착 예정이에요."
```

서버 로그에는 순서대로 이렇게 찍혀야 합니다.

```
[mcp-server] prompts/get order-guide(A100)
[mcp-server] getOrderStatus(A100)
```

> 09장 `SimpleLoggerAdvisor`를 `.advisors(new SimpleLoggerAdvisor())`로 붙이면 ③에서 **모델이 실제로 받은 글**을 볼 수 있습니다. 모델 입장에서는 그냥 평범한 user 메시지입니다. MCP에서 왔다는 표시는 어디에도 없습니다.

### 5-5. 헷갈리기 쉬운 점

| 질문                         | 답                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| 모델이 Resource를 알아서 읽을 수 있나요? | **아닙니다.** Resource는 `.tools()`로 넘어가지 않습니다. 모델이 직접 읽게 하고 싶으면 서버에 "정책 조회" **Tool**을 따로 만들어야 합니다.                        |
| Prompt를 부르면 서버가 답을 만들어 주나요? | **아닙니다.** 서버는 LLM이 없습니다. 빈칸 채운 **질문 글**만 줍니다.                                                                          |
| 08장 RAG와 Resource 차이는?     | RAG는 질문과 **비슷한 문서를 벡터 검색으로 자동으로** 고릅니다. Resource는 **URI로 딱 집어서** 가져옵니다. (Resource 내용을 VectorStore에 넣어서 RAG에 쓸 수도 있습니다) |
| 02장 `.st` 템플릿과 Prompt 차이는? | 하는 일은 같습니다(빈칸 채우기). 템플릿이 **우리 앱**에 있느냐, **서버**에 있어서 여러 앱이 같이 쓰느냐의 차입니다.                                               |
| 그럼 언제 Tool, 언제 Resource?   | "모델이 상황 보고 **필요할 때만**" → Tool. "이 질문엔 **항상** 이 문서가 필요하다고 **내가** 안다" → Resource.                                    |

### 해 보기

1. `GET /mcp-client/catalog`: `policy://refund`와 `order-guide [orderId]`가 보이나요? (5-1의 `resources/list`, `prompts/list` 결과)
2. `GET /mcp-client/refund`: 답에 **7일**, **6,000원**이 나오나요?
   - `q=환불하면 포인트로 줘?` → 정책에 없는 내용. "모른다"고 하나, 지어내나요?
3. 서버의 정책을 `왕복 배송비 10,000원`으로 바꾸고 **서버만** 재시작 → 클라이언트 앱은 그대로 두고 다시 `/refund`. 바로 바뀌나요? (한 곳에서 관리하는 장점)
4. `GET /mcp-client/guide?orderId=A300`: 서버 로그에 `prompts/get` → `getOrderStatus` **순서**로 찍히나요?
5. `/guide`에서 `.tools(mcpTools)`를 빼면? → 모델이 상태를 모르니 지어내거나 "확인할 수 없다"고 합니다. Prompt와 Tool이 **각자 다른 일**을 한다는 걸 확인합니다.
6. (선택) Inspector의 **Resources**, **Prompts** 탭에서 같은 걸 눌러 봅니다.

> 직접 돌려 본 결과: (실습 후 채우기)


---

## 6. 실습 5. STDIO: 서버를 자식 프로세스로 띄우기

HTTP 말고, 클라이언트가 서버 **jar를 직접 실행**하고 표준 입출력으로 대화하는 방식. Claude Desktop 같은 데스크톱 앱이 주로 씁니다.

### 6-1. 서버를 STDIO 모드로 (별도 프로파일)

**`mcp-server/src/main/resources/application-stdio.yaml`**

```yaml
spring:
  main:
    web-application-type: none   # 웹 서버 안 띄움
    banner-mode: off             # 배너가 stdout에 찍히면 안 된다!
  ai:
    mcp:
      server:
        stdio: true

logging:
  pattern:
    console: ""                  # 콘솔(stdout) 로그 끄기
  file:
    name: ./mcp-server-stdio.log # 로그는 파일로
```

> 주의: STDIO에서는 **stdout이 곧 통신 선**입니다. 배너, 로그, `System.out.println` 한 줄이라도 섞이면 클라이언트가 JSON으로 못 읽어서 연결이 깨집니다.

jar 만들기:

```bash
./gradlew :mcp-server:bootJar
# → mcp-server/build/libs/mcp-server-0.0.1-SNAPSHOT.jar
```

### 6-2. 클라이언트 설정 바꾸기

```yaml
spring:
  ai:
    mcp:
      client:
        stdio:
          connections:
            order-server-stdio:
              command: java
              args:
                - "-Dspring.profiles.active=stdio"
                - "-jar"
                - "D:/STUDY/springai/mcp-server/build/libs/mcp-server-0.0.1-SNAPSHOT.jar"
```

(HTTP 서버는 끄고, `streamable-http` 설정은 주석 처리해서 STDIO만으로 동작하는지 봅니다.)

### 해 보기

1. 앱을 띄우면 작업 관리자에 **java 프로세스가 하나 더** 생기는지 봅니다. (클라이언트가 서버를 실행한 것)
2. `/mcp-client/ask`: 결과는 HTTP 때와 같은가요? 서버 로그는 어디에 찍히나요? (`mcp-server-stdio.log`)
3. 일부러 `banner-mode: off`를 지우고 다시 → 어떤 에러가 나나요?
4. 앱을 끄면 서버 프로세스도 같이 꺼지나요?

> 직접 돌려 본 결과: (실습 후 채우기)

---

## 7. 실습 6: 내 서버를 Claude Code에 붙이기

같은 서버를 **다른 AI 앱**이 쓰는 걸 직접 봅니다. MCP의 핵심 장점입니다.

```bash
# HTTP 서버(:8081)를 띄워 둔 상태에서
claude mcp add --transport http order-server http://localhost:8081/mcp
claude mcp list
```

Claude Code에서 `/mcp`로 연결 상태를 보고, "주문 A200 상태 알려줘"라고 물어봅니다.

### 해 보기

1. 서버 로그에 호출이 찍히나요? 이번에는 **Spring 앱이 아니라 Claude Code**가 부른 것입니다.
2. `@McpTool`의 `description`을 일부러 엉뚱하게 바꾸면 Claude가 도구를 덜 쓰나요? (설명이 곧 모델에게 주는 사용 설명서)
3. 끝나면 `claude mcp remove order-server`

> 직접 돌려 본 결과: (실습 후 채우기)

---

## 8. 정리

| 하고 싶은 것 | 쓰는 것 |
| --- | --- |
| 내 도구를 다른 AI 앱에 제공 | 서버 스타터 + `@McpTool` |
| 읽을거리/템플릿 제공 | `@McpResource` / `@McpPrompt` |
| 남의 MCP 서버 도구를 ChatClient에서 쓰기 | 클라이언트 스타터 + `.toolCallbacks(SyncMcpToolCallbackProvider)` |
| Resource/Prompt 읽기, 서버 정보 | `McpSyncClient` 직접 사용 |
| 원격/여러 클라이언트 공유 | Streamable HTTP (`/mcp`) |
| 로컬 데스크톱 앱, 네트워크 없이 | STDIO |

---

## 9. 자주 하는 실수

| 실수                                                    | 결과 / 해결                                                                                        |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 1.x 예제의 `org.springaicommunity.mcp.annotation` import | 2.0.2에는 없습니다. **`org.springframework.ai.mcp.annotation`**                                        |
| 클라이언트 URL을 `http://localhost:8081/sse`로 설정            | 1.x SSE 예제. 2.0.2 서버 기본은 Streamable HTTP **`/mcp`**. 클라이언트도 `streamable-http.connections`를 씁니다. |
| 서버보다 클라이언트 앱을 먼저 띄움                                   | 시작할 때 initialize가 실패해서 앱이 안 뜹니다. 서버 먼저.                                                         |
| 서버와 클라이언트를 같은 앱에 둠                                    | 자기 자신에 접속하려다 실패. 학습용은 모듈을 나눕니다.                                                                 |
| STDIO 서버에서 배너/로그가 stdout에 찍힘                          | 클라이언트가 JSON 파싱 실패. 배너 끄기 + 콘솔 로그 끄기                                                            |
| tools 미지원 모델 사용                                       | `does not support tools` (06장과 같은 문제)                                                          |
| 도구 `description`을 대충 씀                                | 모델이 언제 써야 할지 몰라서 안 부릅니다. 사람에게 설명하듯 씁니다.                                                          |
| MCP 서버 도구를 무조건 믿음                                     | 남이 만든 서버의 도구 설명/결과도 결국 **프롬프트에 들어가는 글**입니다. 모르는 서버는 붙이지 않습니다. (프롬프트 인젝션)                         |

---

## 10. 확인 문제

1. 06장 `@Tool`과 MCP 도구의 가장 큰 차이는?
2. MCP의 Tool, Resource, Prompt는 각각 **누가** 쓰기로 결정하나요?
3. 2.0.2 서버의 기본 통신 방식과 엔드포인트는?
4. STDIO 서버에서 `System.out.println`을 쓰면 안 되는 이유는?
5. MCP 서버의 도구를 ChatClient에 붙일 때 쓰는 빈 타입과 메서드는?
6. 서버에 LLM 의존성(Ollama, Gemini)이 없는 이유는?

<details>
<summary>정답</summary>

1. 도구가 **다른 프로세스(서버)**에 있고, 표준 프로토콜로 접속하므로 **여러 AI 앱이 같이** 쓸 수 있습니다. (모델 쪽에서 보는 tool calling 흐름은 같습니다)
2. Tool은 **모델**이, Resource와 Prompt는 **앱(사용자)**이 골라서 씁니다.
3. Streamable HTTP, `/mcp`
4. STDIO에서는 stdout이 클라이언트와의 통신 통로라서, JSON이 아닌 글이 섞이면 클라이언트가 메시지를 읽지 못합니다.
5. `SyncMcpToolCallbackProvider`(=`ToolCallbackProvider`)를 `.toolCallbacks(provider)` 또는 `defaultToolCallbacks(provider)`로 붙입니다.
6. MCP 서버는 도구와 데이터를 **제공만** 합니다. 모델을 부르는 건 클라이언트(호스트) 쪽입니다.

</details>

---

## 11. 체크리스트

- [ ] 실습 1: `mcp-server` 모듈, `@McpTool`, Inspector 또는 curl 확인
- [ ] 실습 2: 클라이언트 스타터, `/tools`, `/ask`, 서버 로그 확인
- [ ] 실습 3: `/servers`, `/raw-tools` 입력 스키마
- [ ] 실습 4: `@McpResource`, `@McpPrompt`, `/refund`, `/guide`
- [ ] 실습 5: STDIO 프로파일, 자식 프로세스 확인
- [ ] 실습 6: Claude Code에 붙이기

---

## 12. 내가 부딪힌 것

(실습하면서 채우기)

---

← 이전: [[Spring AI 09 Advisor]] / → 다음: [[Spring AI 11 Agent 기초]] / 목차: [[Spring AI 학습 로드맵]]
