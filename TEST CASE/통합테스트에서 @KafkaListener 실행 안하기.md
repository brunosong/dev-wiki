---
tags:
  - Kafka
---

# 통합테스트에서 @KafkaListener 실행 안하기

`@KafkaListener`는 보통 `@SpringBootTest`로 통합테스트를 합니다. 하지만 다른 통합테스트를 실행할 때 영향을 주지 않도록 하는 방법을 정리했습니다. 먼저 어떤 상황인지 봅니다.

---

## 1. 예제

1.1 Service

```java
@Service
@Slf4j
public class UserRegistrationConsumerService {

    private final UserService userService;
    private final UserDtoMapper userDtoMapper;

    @Autowired
    public UserRegistrationConsumerService(UserService userService, UserDtoMapper userDtoMapper) {
        this.userService = userService;
        this.userDtoMapper = userDtoMapper;
    }

    @KafkaListener(topics = {"blog-user-registration-events"}, groupId = "blog-user-registration_group")
    public void listen(BlogUserRegistrationDto blogUserRegistrationDto) {
        // 서비스 로직
        log.info("Blog 서비스에서 새로운 회원가입");
        UserSaveDto userSaveDto = userDtoMapper.convertToUserSaveDto(blogUserRegistrationDto);
        userService.saveUser(userSaveDto);
    }

}
```

@KafkaListener를 쓰기 때문에 애플리케이션이 런타임에 자동으로 실행됩니다.

1.2 Mapper

```java
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.IGNORE)
public interface UserDtoMapper {
    UserSaveDto convertToUserSaveDto(BlogUserRegistrationDto blogUserRegistrationDto);
    User toEntity(UserSaveDto userSaveDto);
}
```

`mapstruct` 라이브러리를 썼고, `componentModel = "spring"` 때문에 스프링 빈을 쓰게 되어 스프링 기능으로 테스트해야 합니다.

1.3 TestCase

```java
@SpringBootTest
class MapperTotalTest {

    private final UserDtoMapper userDtoMapper = Mappers.getMapper(UserDtoMapper.class);

    @Test
    void BlogUserRegistrationDto_To_UserSaveDto_변환테스트(){

        BlogUserRegistrationDto blogUserRegistrationDto = new BlogUserRegistrationDto();
        blogUserRegistrationDto.setEmail("user@example.com");
        blogUserRegistrationDto.setUserType(UserType.BLOG);
        blogUserRegistrationDto.setRegDate(LocalDateTime.now());
        blogUserRegistrationDto.setUsername("brunosong");

        UserSaveDto userSaveDto = userDtoMapper.convertToUserSaveDto(blogUserRegistrationDto);
        Assertions.assertThat(blogUserRegistrationDto.getUserType()).isEqualTo(userSaveDto.getUserType());

    }

}
```

![[통합테스트에서 @KafkaListener 실행 안하기 01.png]]

테스트를 실행하면 통합테스트라서 `@KafkaListener`가 자동으로 함께 실행됩니다.

프로파일이 test이고 통합테스트일 때 `@KafkaListener`를 실행시키지 않는 방법을 세 가지 보겠습니다.

---

## 2. TestConfig 파일 생성

1.1 test/java/KafkaTestConfig

```java
@Configuration
@Profile("test")
public class KafkaTestConfig {

    @Bean
    public KafkaListenerContainerFactory<ConcurrentMessageListenerContainer<String, String>> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, String> factory =
                new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        factory.setAutoStartup(false); // 자동 시작 비활성화
        return factory;
    }

    @Bean
    public ConsumerFactory<String, String> consumerFactory() {
        // 필요한 ConsumerFactory 설정
        return new DefaultKafkaConsumerFactory<>(consumerConfigs());
    }

    @Bean
    public Map<String, Object> consumerConfigs() {
        Map<String, Object> props = new HashMap<>();
        // 필요한 Kafka Consumer 설정
        return props;
    }
}
```

1.2. test/resource/application.yaml

```yaml
spring:
  profiles:
    active: test
```

1.3. 결과

![[통합테스트에서 @KafkaListener 실행 안하기 02.png]]

위와 같이 `@Profile("test")`를 써서 테스트 환경일 때 `@KafkaListener`가 동작하지 않게 할 수 있습니다.

`@KafkaListener`를 동작시키는 카프카 통합테스트를 작성해야 한다면, `@ActiveProfiles("kafka")`를 설정한 뒤 test/resource/application-kafka.yaml을 만들어 관련 프로퍼티를 설정하면 됩니다.

`@ActiveProfiles("kafka")`를 쓸 때 주의할 점은, YML 파일 안에 spring.profiles.active 프로퍼티가 있으면 안 된다는 것입니다.

---

## 3. @ConditionalOnProperty 사용

2.1 Service

```java
@Service
@ConditionalOnProperty(name = "spring.kafka.listener.enabled", havingValue = "true")  //통합테스트에서 사용되지 않도록 설정 (kafka 통합테스트에서만 작동되도록 설정)
public class UserRegistrationConsumerService {
		...
		@KafkaListener(topics = {"blog-user-registration-events"}, groupId = "blog-user-registration_group")
    public void listen(BlogUserRegistrationDto blogUserRegistrationDto) {
				...
    }

}
```

2.2. test/resource/application.yaml

```yaml
spring:
  profiles:
    active: test
  kafka:
    listener:
      enabled: false
```

Service에 @ConditionalOnProperty를 쓰는 방법입니다. 프로퍼티에 `spring.kafka.listener.enabled`를 설정하고 그 값에 따라 Service를 등록할지 결정합니다. 다만 `@KafkaListener`에 직접 쓰면 적용되지 않습니다.

---

## 4. Condition 사용

3.1 KafkaListenerCondition

```java
import org.springframework.context.annotation.Condition;
import org.springframework.context.annotation.ConditionContext;
import org.springframework.core.type.AnnotatedTypeMetadata;

public class KafkaListenerCondition implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        String isTest = context.getEnvironment().getProperty("spring.kafka.listener.enabled", "true");
        return Boolean.parseBoolean(isTest);
    }
}
```

3.2 Service

```java
@Service
@Conditional(KafkaListenerCondition.class)
public class UserRegistrationConsumerService {
		...
		@KafkaListener(topics = {"blog-user-registration-events"}, groupId = "blog-user-registration_group")
    public void listen(BlogUserRegistrationDto blogUserRegistrationDto) {
				...
    }

}
```

@ConditionalOnProperty와 쓰는 방법은 거의 같습니다.
