# 헥사고날에서 @Transactional을 어디에 둘 것인가

스프링 프로젝트로 헥사고날 아키텍처를 구성할 때는 일반적으로 멀티 모듈을 사용합니다. `application`, `infrastructure`, `domain`, `web` 등 각 레이어를 독립적인 모듈로 분리하여 관리하기 위함입니다.
`domain` 모듈은 순수한 POJO를 지향하기 때문에 어떠한 외부 종속성도 추가하지 않고, 순수한 자바 코드로만 구성합니다.

오늘 이야기할 주제는 application 영역입니다. 헥사고날에서 UseCase와 Port를 담당하는 레이어로, 두 가지 방식을 비교해 보겠습니다. 첫 번째는 application을 순수 POJO로 가져가는 방식이고, 두 번째는 Spring을 직접 사용하는 방식입니다.

---

## POJO

헥사고날의 원래 의도는 “애플리케이션 코어가 외부 기술에 의존하지 않아야 한다”는 것입니다.

```java
public interface AuthenticateWithSocialUseCase {
    AuthenticationResult authenticate(SocialAuthCommand command);
}

@RequiredArgsConstructor
public class AuthenticateWithSocialService implements AuthenticateWithSocialUseCase {
		@Override
		public AuthenticationResult authenticate(SocialAuthCommand command) {...}
}
```

정말 순수하게 자바로만 구성되어 있습니다. 하지만 두 가지 문제가 있습니다.

첫째, `@Transactional`을 사용할 수 없습니다.

둘째, Spring 환경에서는 `AuthenticateWithSocialService`를 Bean으로 등록해야 합니다. 순수 POJO 방식에서는 `infrastructure` 레이어나 별도의 `container` 모듈에서 이를 담당합니다.

그리고 스프링을 사용한다면 어딘가에서 `AuthenticateWithSocialUseCase` 를 Bean으로 등록을 해줘야 합니다. 그래서 순수 POJO application을 사용하게 되면 infrastructure 레이어에서 빈을 등록하거나 아니면 container 모듈에서 빈을 등록하여 사용합니다.

```java
@Configuration
public class AuthBeanConfig {
		... 
    @Bean
    public AuthenticateWithSocialUseCase authenticateWithSocialUseCase() {
        return new AuthenticateWithSocialService();
    }
}
```

UseCase 구현체마다 이런 Bean 등록이 필요하다는 점은 관리 부담이 됩니다.

### @Transactional 처리 방법

`@Transactional` 처리 문제는 아래 세 가지 방식으로 해결할 수 있습니다.

#### Transaction Port 정의

```java
// application/port/out
public interface TransactionPort {
    <T> T executeInTransaction(Supplier<T> work);
}

// application/service
public class RegisterJobService implements RegisterJobUseCase {
    private final TransactionPort tx;

    public void register(RegisterJobCommand cmd) {
        tx.executeInTransaction(() -> {
            // 비즈니스 로직
        });
    }
}

// infrastructure/adapter
@Component
public class SpringTransactionAdapter implements TransactionPort {
    @Transactional
    public <T> T executeInTransaction(Supplier<T> work) {
        return work.get();
    }
}
```

트랜잭션을 처리하는 OutPort 구현체를 infrastructure에 두고, application 레이어에서는 `tx.executeInTransaction()` 안에 비즈니스 로직을 작성하는 방식입니다. application 코어의 순수성을 유지할 수 있고, 트랜잭션 기술이 변경되더라도 application 레이어에는 영향이 없습니다.

#### Decorator 패턴 (인프라 레이어에서 감싸기)

```java
// application/service - 순수 POJO
public class RegisterJobService implements RegisterJobUseCase {
    public void register(RegisterJobCommand cmd) {
        // @Transactional 없음
    }
}

// infrastructure/adapter/in - 트랜잭션 래퍼
@Service
@Primary
public class TransactionalRegisterJobService implements RegisterJobUseCase {
    private final RegisterJobService delegate;

    @Transactional
    public void register(RegisterJobCommand cmd) {
        delegate.register(cmd);
    }
}
```

원칙적으로는 가장 깔끔한 분리입니다. 다만 UseCase마다 래퍼 클래스를 별도로 작성해야 하므로 클래스 수가 폭발적으로 늘어나고, 유지보수 부담이 상당합니다.

#### AOP 기반 트랜잭션 설정

```java
@Configuration
@EnableTransactionManagement
public class TransactionConfig {

    @Bean
    public TransactionInterceptor txAdvice(PlatformTransactionManager tm) {
        NameMatchTransactionAttributeSource source = new NameMatchTransactionAttributeSource();
        
        RuleBasedTransactionAttribute readOnly = new RuleBasedTransactionAttribute();
        readOnly.setReadOnly(true);
        readOnly.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);

        RuleBasedTransactionAttribute required = new RuleBasedTransactionAttribute();
        required.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);

        Map<String, TransactionAttribute> map = new HashMap<>();
        map.put("register*", required);
        map.put("update*", required);
        map.put("delete*", required);
        map.put("get*", readOnly);
        map.put("find*", readOnly);
        map.put("query*", readOnly);

        source.setNameMap(map);
        return new TransactionInterceptor(tm, source);
    }

    @Bean
    public Advisor txAdvisor(PlatformTransactionManager tm) {
        AspectJExpressionPointcut pointcut = new AspectJExpressionPointcut();
        // UseCase 구현체 전체에 적용
        pointcut.setExpression(
            "execution(* com.example..application.service.*Service.*(..))"
        );
        return new DefaultPointcutAdvisor(pointcut, txAdvice(tm));
    }
}
```

application 레이어에 Spring 코드가 전혀 없는, 가장 순수한 POJO 방식입니다. 예전에 XML 기반 설정에서 많이 사용하던 방식이기도 합니다.

장점은 이렇습니다.

- `application/service` 패키지에 Spring 코드가 전혀 없어 진짜 POJO 유지 가능
- 메서드 네이밍 컨벤션(`get*`, `register*`)으로 트랜잭션을 일괄 적용
- 트랜잭션 정책이 한 곳에 집중되어 있어 변경이 용이

단점은 이렇습니다.

- 메서드명 기반이라 오타나 컨벤션 이탈 시 트랜잭션이 조용히 빠짐
- 특정 메서드에만 다른 propagation을 적용하고 싶을 때 설정이 복잡해짐
- 이 설정 파일의 존재를 모르는 팀원에게는 트랜잭션 동작이 불투명하게 느껴질 수 있음

---

## Spring 방식

application 레이어에 Spring 의존성을 허용하는 방식입니다. 현실적으로 가장 많이 사용되는 구성이기도 합니다.

```java
@Service
@RequiredArgsConstructor
@Transactional
public class AuthenticateWithSocialService implements AuthenticateWithSocialUseCase {

    private final SocialAuthPort socialAuthPort;
    private final MemberRepository memberRepository;

    @Override
    public AuthenticationResult authenticate(SocialAuthCommand command) { ... }

    @Transactional(readOnly = true)
    public MemberInfo findMember(Long memberId) { ... }
}
```

`@Service`로 Bean 등록과 컴포넌트 스캔이 자동으로 처리되고, `@Transactional`을 메서드 단위로 세밀하게 제어할 수 있습니다. 별도의 Bean 등록 설정 파일도 필요 없습니다.

장점은 이렇습니다.

- `@Transactional`을 메서드 단위로 직관적으로 제어 가능 (`readOnly`, `propagation`, `rollbackFor` 등)
- `@Service`로 Bean 등록이 자동화되어 별도 설정 파일 불필요
- 팀원 누구나 코드만 보고 트랜잭션 범위를 즉시 파악 가능
- 실무에서 가장 익숙한 패턴이라 온보딩 비용이 낮음

단점은 이렇습니다.

- application 레이어가 `spring-context`, `spring-tx`에 의존하게 됨
- 순수 단위 테스트 시 Spring 컨텍스트 없이는 `@Transactional`이 동작하지 않아 `@SpringBootTest` 또는 별도 설정 필요
- 헥사고날의 핵심 원칙인 "프레임워크 독립성"을 application 레이어에서 포기하는 셈

---

## POJO vs Spring, 무엇을 선택할까

두 방식의 차이를 정리하면 다음과 같습니다.

| 항목 | POJO 방식 | Spring 방식 |
| --- | --- | --- |
| 프레임워크 독립성 | 완전 독립 | Spring 의존 |
| 트랜잭션 제어 | 간접적 (Port, AOP 등) | 직관적 |
| Bean 등록 | 수동 (`@Configuration`) | 자동 (`@Service`) |
| 단위 테스트 | 순수 Java로 가능 | Spring 컨텍스트 필요 |
| 유지보수 | 설정 파일 분산 | 코드에 명시적 |
| 팀 친화성 | 러닝커브 있음 | 익숙한 패턴 |

결국 선택의 기준은 프레임워크 교체 가능성을 얼마나 진지하게 보느냐입니다.

Spring을 교체할 가능성이 현실적으로 없는 대부분의 프로젝트에서 POJO 방식의 순수성은 상당한 구현 비용을 지불하면서 얻는 이론적 이점에 가깝습니다. 반면 application 레이어의 비즈니스 로직을 순수 Java로 테스트할 수 있다는 점은 실질적인 이점입니다. 테스트 속도와 격리 수준이 확연히 달라지기 때문입니다.

팀 규모가 작고 빠른 개발이 우선이라면 Spring 방식이 현실적인 선택입니다. 반면 아키텍처 원칙을 엄격히 적용하거나 도메인 로직의 테스트 용이성을 중요하게 본다면 AOP 기반 POJO 방식이 가장 합리적인 타협점이 될 수 있습니다.
