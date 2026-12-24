---
tags:
  - Kafka
---

# @KafkaListener

## @KafkaListener TestCase

`@KafkaListener`는 SpringBoot에서 많이 쓰는 어노테이션입니다. 테스트는 어떻게 하는 게 좋을까요? 주요 테스트 케이스를 정리했습니다.

1. 정상 메시지 처리
    - 정상적인 메시지가 들어왔을 때 리스너가 올바르게 메시지를 처리하는지 확인을 합니다.
2. 비정상 메시지 처리
    - 메시지 형식이 잘못되었거나, 예상하지 못한 데이터가 들어왔을 때 어떻게 처리하는지 테스트합니다.
3. 중복 메시지 처리
    - 같은 메시지가 여러 번 들어왔을 때 중복 처리되지 않는지 확인합니다.
4. 오프셋 관리
    - 메시지를 소비한 후 커밋이 제대로 되는지, 재시작 시 중복 메시지를 소비하지 않는지 확인 합니다.
5. 에러 처리
    - 메시지 처리 중 예외가 발생했을 때 적절하게 에러를 로그하고, 재처리 로직이 동작하는지 테스트 합니다.

등이 있을 것입니다.

### 1. Test Target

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

- `@KafkaListener`는 blog-user-registration-events Topic에서 메시지를 받아 BlogUserRegistrationDto를 UserSaveDto로 변환한 뒤, UserService의 saveUser() 메소드에 전달하는 역할까지만 합니다.
- UserServices는 UserSaveDto를 전달받아 DB에 저장하는 로직을 처리합니다.

### 2. 테스트 케이스 작성

2.1 정상 메시지 작성

```java
@Slf4j
@ExtendWith(MockitoExtension.class)
class UserRegistrationConsumerServiceTest {

    @Mock
    private UserService userService;

    @Mock
    private UserDtoMapper userDtoMapper;

    @InjectMocks
    private UserRegistrationConsumerService userRegistrationConsumerService;

    @Test
    void Blog_회원가입_카프카리스너_서비스_테스트() {
        BlogUserRegistrationDto blogUserRegistrationDto = new BlogUserRegistrationDto();
        UserSaveDto userSaveDto = new UserSaveDto();

        when(userDtoMapper.convertToUserSaveDto(blogUserRegistrationDto)).thenReturn(userSaveDto);

        userRegistrationConsumerService.listen(blogUserRegistrationDto);

        verify(userDtoMapper, times(1)).convertToUserSaveDto(blogUserRegistrationDto);
        verify(userService, times(1)).saveUser(userSaveDto);

    }
}
```

- 메시지가 `@KafkaListener`에 정상적으로 전달됐다고 가정하고, userRegistrationConsumerService의 로직이 정상 실행되었는지 확인하는 테스트 케이스를 작성했습니다.
- verify()와 times(1)을 사용하여 메소드가 1번 사용이 되었는지를 체크합니다.
