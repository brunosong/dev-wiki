# Spring AI 00 프로젝트 세팅

> 버전: Spring Boot 4.1.2 / Spring AI 2.0.2 / Java 21 / Gradle
> 모델: Gemini(`gemini-2.5-flash`, 무료 API) + Ollama(`gemma3`, 로컬)
> 저장소: https://github.com/brunosong/springai
> 전체 목차: [[Spring AI 학습 로드맵]]

---

## 이 장에서 하는 것

1. Spring AI 버전 고르기
2. Gemini API 키 발급, Ollama 설치
3. 의존성과 설정 파일 작성
4. 모델이 2개일 때 `ChatClient`를 직접 만드는 이유와 방법
5. API 키를 git에 올리지 않는 방법

---

## 용어 정리

| 용어 | 설명 |
|---|---|
| **LLM** (Large Language Model) | 대규모 언어 모델. 엄청난 양의 글을 학습해서 다음에 올 말을 예측하는 AI. Gemini, GPT, Claude, Gemma 등 |
| **Spring AI** | 여러 회사의 AI 모델을 스프링에서 같은 방식으로 쓰게 해 주는 프레임워크 |
| **Gemini** | 구글의 LLM. Google AI Studio에서 키를 받으면 무료 사용량 안에서 쓸 수 있습니다. |
| **Ollama** | LLM을 **내 PC에서** 실행하게 해 주는 프로그램. 인터넷 없이, 무료로 쓸 수 있습니다. |
| **Gemma** | 구글이 공개한 오픈 모델. Ollama로 내려받아 로컬에서 돌릴 수 있습니다. (`gemma3`) |
| **API 키** | 외부 서비스(Gemini)를 호출할 때 "나는 누구다"를 증명하는 비밀 문자열. 유출되면 남이 내 사용량을 쓸 수 있습니다. |
| **환경변수** | OS에 저장해 두고 프로그램이 읽어 가는 값. 비밀 값을 코드 밖에 두는 대표적인 방법입니다. (`${GEMINI_API_KEY}`) |
| **GA / RC / M** | 버전 단계. **M**(Milestone)은 개발 중간 버전, **RC**(Release Candidate)는 정식 직전 후보, **GA**(General Availability)는 정식 버전. 학습과 실무에는 GA를 씁니다. |
| **스타터** (Starter) | 기능 하나를 쓰는 데 필요한 의존성과 자동 설정을 묶어 둔 패키지. 의존성 한 줄로 기능이 켜집니다. (`spring-ai-starter-model-ollama`) |
| **BOM** (Bill of Materials) | 여러 라이브러리의 **버전 목록표**. BOM 하나만 import 하면 개별 의존성에 버전을 안 써도 서로 맞는 버전으로 맞춰 줍니다. |
| **자동 구성** (Auto-configuration) | 스프링 부트가 클래스패스와 설정을 보고 필요한 빈을 **알아서 만들어 주는** 기능. 스타터를 넣으면 `ChatModel` 빈이 생기는 이유입니다. |
| **빈** (Bean) | 스프링 컨테이너가 만들고 관리하는 객체 |
| **`@Qualifier`** | 같은 타입의 빈이 여러 개일 때 **이름으로 골라서** 주입받게 하는 어노테이션 |
| **deprecated** | "곧 없어질 예정이니 쓰지 말라"는 표시. 지금은 동작하지만 다음 버전에서 사라질 수 있습니다. |
| **프로필** (Profile) | 환경별(local, dev, prod)로 설정을 나누는 스프링 기능. `local` 프로필이 켜지면 `application-local.yaml`을 추가로 읽습니다. |
| **`.gitignore`** | git이 추적하지 않을 파일 목록. 비밀 값이 든 파일을 여기 넣어 커밋을 막습니다. |
| **Lombok** | getter, 생성자 같은 반복 코드를 어노테이션으로 자동 생성해 주는 라이브러리 (`@Slf4j`, `@RequiredArgsConstructor`) |
| **헥사고날 아키텍처** | 핵심 로직(도메인)을 가운데 두고, 외부(웹, DB, AI)와는 **포트**(인터페이스)와 **어댑터**(구현체)로만 연결하는 구조. 외부 기술을 바꿔도 핵심 로직은 안 바뀌게 하는 것이 목적입니다. |

---

## 1. 버전 고르기

| Spring Boot | Spring AI |
|---|---|
| 3.x | 1.x |
| **4.x** | **2.x** |

- Spring Boot 4를 쓰므로 Spring AI **2.x**를 씁니다.
- 2026-11 기준 Maven Central의 정식 버전 중 최신은 **2.0.2**입니다. (2.1.0은 아직 RC)
- 주의: 인터넷에 있는 예제는 대부분 1.x 기준이라 **설정 키나 API가 다른 경우가 있습니다.** (아래 3-2 참고)

---

## 2. 사전 준비

### 2-1. Gemini (무료 API)
1. Google AI Studio(aistudio.google.com)에서 API 키를 발급받습니다.
2. 사용할 모델 이름을 확인합니다. 예: `gemini-2.5-flash`
   - 주의: 2026-11-09 기준 `gemini-2.5-flash`는 새 사용자에게 404가 나고, `gemini-3.8-flash`는 응답 없이 멈춰서 **`gemini-3.5-flash`**로 바꿨습니다. ([[Spring AI 05 Memory]]의 "내가 부딪힌 것" 참고)
3. 키는 환경변수(`GEMINI_API_KEY`)나 `application-local.yaml`에 둡니다. (5장 참고)
   - Windows에서 `setx GEMINI_API_KEY "키"`로 등록했다면 **IDE를 다시 시작해야** 반영됩니다.

### 2-2. Ollama (로컬 무료)
1. ollama.com에서 설치합니다.
2. 모델을 받습니다. 한국어를 잘하는 모델을 고릅니다.
   ```
   ollama pull gemma3
   ollama list
   ```
3. 기본 주소는 `http://localhost:11434`입니다.

| | Gemini | Ollama |
|---|---|---|
| 실행 위치 | 구글 클라우드 | 내 PC |
| 비용 | 무료 사용량 제한 있음 | 완전 무료 |
| 속도 | 빠름 | PC 사양에 따라 다름 |
| 품질 | 높음 | 모델 크기에 따라 다름 |

---

## 3. 의존성과 설정

### 3-1. `build.gradle`

```groovy
ext {
    set('springAiVersion', "2.0.2")
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.ai:spring-ai-starter-model-google-genai'
    implementation 'org.springframework.ai:spring-ai-starter-model-ollama'

    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.ai:spring-ai-bom:${springAiVersion}"
    }
}
```

- **BOM**: Spring AI 모듈들의 버전을 한 번에 맞춰 줍니다. 그래서 개별 의존성에는 버전을 쓰지 않습니다.
- Gemini 스타터는 두 종류가 있으니 주의합니다.

| 스타터 | 인증 | 용도 |
|---|---|---|
| `spring-ai-starter-model-google-genai` | **API 키** (AI Studio) | 무료 버전은 이것 |
| `spring-ai-starter-model-vertex-ai-gemini` | GCP 프로젝트 + 결제 설정 | 기업용 |

### 3-2. `application.yaml`

```yaml
spring:
  application:
    name: springai
  ai:
    google:
      genai:
        api-key: ${GEMINI_API_KEY}
        chat:
          model: gemini-2.5-flash
    ollama:
      base-url: http://localhost:11434
      chat:
        model: gemma3
    chat:
      client:
        enabled: false     # 4장 참고
```

**주의: 1.x와 2.0의 설정 키 차이**

| 1.x (2.0에서 deprecated) | 2.0 |
|---|---|
| `spring.ai.google.genai.chat.options.model` | `spring.ai.google.genai.chat.model` |
| `spring.ai.ollama.chat.options.model` | `spring.ai.ollama.chat.model` |

> spring-ai 2.0.2 jar 안의 `spring-configuration-metadata.json`을 열어서 deprecated 표시와 대체 키를 직접 확인했습니다.

---

## 4. 모델이 2개일 때: `AiClientConfig`

### 4-1. 문제
보통은 Spring AI가 `ChatClient.Builder`를 자동으로 만들어 줍니다.
그런데 스타터를 2개 넣으면 `ChatModel` 빈도 2개(`GoogleGenAiChatModel`, `OllamaChatModel`)가 되어,
**어느 모델로 Builder를 만들지 정할 수 없습니다.**

### 4-2. 해결
1. `spring.ai.chat.client.enabled: false`로 자동 생성을 끕니다.
2. 모델별로 `ChatClient`를 직접 만들고 이름을 붙입니다.

```java
package com.brunosong.springai.common.config;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.google.genai.GoogleGenAiChatModel;
import org.springframework.ai.ollama.OllamaChatModel;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AiClientConfig {

    @Bean
    public ChatClient geminiChatClient(GoogleGenAiChatModel googleGenAiChatModel) {
        return ChatClient.builder(googleGenAiChatModel).build();
    }

    @Bean
    public ChatClient ollamaChatClient(OllamaChatModel ollamaChatModel) {
        return ChatClient.builder(ollamaChatModel).build();
    }
}
```

| 포인트 | 이유 |
|---|---|
| 파라미터를 **구체 클래스**로 받음 | `ChatModel` 인터페이스로 받으면 빈이 2개라 모호해집니다. |
| 빈 이름 = 메서드 이름 | 사용하는 쪽에서 `@Qualifier("geminiChatClient")`처럼 골라서 주입받습니다. |
| `com.google.genai.Client`는 쓰지 않음 | 구글 SDK의 저수준 클라이언트입니다. 스타터가 이걸로 `GoogleGenAiChatModel`을 이미 만들어 줍니다. |

### 4-3. 사용하는 쪽

```java
public BasicController(@Qualifier("geminiChatClient") ChatClient gemini,
                       @Qualifier("ollamaChatClient") ChatClient ollama) { ... }
```

> 주의: Lombok `@RequiredArgsConstructor`는 필드에 붙인 `@Qualifier`를 생성자로 복사하지 않습니다.
> 생성자를 직접 쓰거나, `lombok.config`에
> `lombok.copyableAnnotations += org.springframework.beans.factory.annotation.Qualifier`를 추가합니다.

---

## 5. API 키를 git에 올리지 않기

- 실제 키는 `src/main/resources/application-local.yaml`에 둡니다.
- `.gitignore`에 추가합니다.
  ```
  ### Local config (secrets) ###
  application-local.yaml
  ```
- 실행할 때 `local` 프로필을 켭니다.
  - IDE: 실행 설정의 Active profiles에 `local`
  - CLI: `./gradlew bootRun --args='--spring.profiles.active=local'`
- 확인: `git check-ignore -v src/main/resources/application-local.yaml`

---

## 6. 프로젝트 구조 방침

```
com.brunosong.springai
├── common/config/AiClientConfig   ← 공통 설정
├── basic/                         ← 장(주제)마다 패키지 하나
├── prompt/
├── structured/
└── ...
```

- 장마다 패키지를 하나씩 만듭니다.
- 학습 단계에서는 **헥사고날을 적용하지 않습니다.** 구조보다 Spring AI 자체를 익히는 게 목적이기 때문입니다.
  나중에 예제를 정리해서 올릴 때 헥사고날로 만듭니다.
  - 그때의 방향: `ChatClient`는 `adapter/out`에서만 쓰고, `AiChatPort` 하나에 `GeminiChatAdapter`와 `OllamaChatAdapter`를 붙입니다.

---

## 7. 완료 확인

- [x] `./gradlew bootRun`으로 앱이 에러 없이 뜹니다. (Ollama가 실행 중이어야 함)

→ 다음: [[Spring AI 01 Basic]]
