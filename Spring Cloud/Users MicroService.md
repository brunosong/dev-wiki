# Users MicroService

## APIs

| 기능 | URI Gateway 사용시 | URI Gateway 미사용시 | HTTP method |
| --- | --- | --- | --- |
| 사용자 정보 등록 | /user-service/users | /users | POST |
| 전체 사용자 조회 | /user-service/users | /users | GET |
| 사용자 정보, 주문내역확인 | /user-service/users/{user_id} | /users/{user_id} | GET |
| 작동 상태 확인 | /user-service/users/health_check | /users/health_check | GET |
| 환영 메시지 | /user-service/users/welcome | /users/welcome | GET |

---

## Project 생성

Framework : Spring Boot 2.7

DB : h2

ORM : jpa

pom.xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

Eureka Client 등록

```java
@SpringBootApplication
@EnableDiscoveryClient
public class UserServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }

}
```

application.yml

```yaml
server:
  port: 0

spring:
  application:
    name: user-service

# Eureka 설정
eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka
  instance:
    instance-id: ${spring.application.name}:${spring.application.instance_id:${random.value}}

greeting:
  message: Welcome to the Simple E-commerce
```

`controller/UserController.java`

```java
@RestController
@RequestMapping("/")    //Prefix
public class UserController {

    // Environment 사용과 @Value 사용 두가지가 존재
    // 한가지가 더 있다. 아예 객체에 첨부터 박아주는 방법
    private Environment env;

    private Greeting greeting;

    @Autowired
    public UserController(Environment env, Greeting greeting) {
        this.env = env;
        this.greeting = greeting;
    }

    @GetMapping("/health_check")
    public String status() {
        return "It's Working in User Service";
    }

    @GetMapping("/welcome")
    public String welcome() {
        //return env.getProperty("greeting.message");
        return greeting.getMessage();
    }
}
```

`vo/Greeting.java`

```java
@Component
@Data
//@NoArgsConstructor  // 디폴트 생성자를 만들어 주겠다.
public class Greeting {

    @Value("${greeting.message}")
    private String message;

}
```

---

## h2 연동

```yaml
h2:
  console:
    enabled: true
    settings:
      web-allow-others: true
    path: /h2-console
```

`http://localhost:59882/h2-console` 로 접속할 수 있습니다. 포트는 0으로 둬서 랜덤으로 잡힙니다.

![[Users MicroService 01.png]]

접속이 안 됩니다. h2 1.4 이후로는 안 된다고 합니다. 1.3 버전으로 내리면 자동 생성 기능이 켜져서 바로 접근할 수 있다고 합니다.

```yaml
spring:
  application:
    name: user-service
  h2:
    console:
      enabled: true
      settings:
        web-allow-others: true
      path: /h2-console
  datasource:
    url: jdbc:h2:mem:test
```

```yaml
  datasource:
    url: jdbc:h2:mem:test
```

이 부분을 추가하니 정상 작동합니다. 정확한 이유는 모르겠습니다. 추측하자면 datasource 를 찾아야 자바 쪽에서 자동으로 메모리 디비를 만드는 것 같습니다. datasource 도 없는데 왜 메모리 디비를 만드냐는 판단 때문에 생긴 문제로 보입니다. 확인 필요.

![[Users MicroService 02.png]]

> [!info]
> [In-memory Database란?](https://devbksheen.tistory.com/entry/H2-Database%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%B4-%EC%9D%B8-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0#In-memory%--Database%EB%-E%--%-F)
>
> 데이터를 디스크에 저장하는 Mysql이나 Oracle과 같은 DBMS와는 다르게 데이터 스토리지의 메인 메모리에 설치되어 운영되는 방식의 데이터베이스 관리 시스템입니다.
>
> 디스크 접근이 메모리 접근보다 느리기 때문에 인메모리 데이터베이스가 DBMS보다 빠릅니다.
>
> 다만 인메모리 데이터는 휘발성이라는 점을 주의해야 합니다. 데이터가 날아가기 때문에 계속 보관해야 할 데이터는 저장할 수 없습니다.
>
> 이러한 휘발성 때문에 테스트 DB로 많이 사용됩니다.

---

## 회원 가입

> [!note]
> RequestUser 가 클라이언트의 데이터를 직접 받습니다. 그래서 여기에 validation을 걸고, 컨트롤러에서 BindingResult 와 함께 처리합니다.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

```java
import javax.validation.constraints.Email;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;

@Data
public class RequestUser {

    @NotNull(message = "Email cannot be null")
    @Size(min = 2, message = "이메일은 2글자 이상입니다.")
    @Email(message = "이메일 형식이 아닙니다.")
    private String email;

    @NotNull(message = "Name cannot be null")
    @Size(min = 2, message = "이름은 2글자 이상입니다.")
    private String name;

    @NotNull(message = "Password cannot be null")
    @Size(min = 8, message = "암호는 8글자 이상입니다.")
    private String pwd;

}
```

> [!note]
> 실제로 DB에 테이블과 연동되는 객체를 만들어 줍니다.

```java
@Data
@Entity
@Table(name = "users")
public class UserEntity {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 50)
    private String name;

    @Column(nullable = false, length = 50, unique = true)
    private String email;

    @Column(nullable = false, unique = true)
    private String userId;

    @Column(nullable = false, unique = true)
    private String encryptedPwd;

```

> [!info]
> RequestUser → UserDto → UserEntity 순으로 변환되어 들어갑니다. JPA에서는 Entity가 직접 파라미터를 받거나 응답으로 나가지 않기 때문에 변환해 줍니다.

```java
public interface UserService {
    UserDto createUser(UserDto userDto);
}
```

```java
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService{

    private final UserRepository userRepository;

    @Override
    public UserDto createUser(UserDto userDto) {

        userDto.setUserId(UUID.randomUUID().toString()); //랜덤으로 사용자의 ID를 생성한다.

        /* userDto 를 userEntity 로 변환해준다. */
        ModelMapper mapper = new ModelMapper();
        //강력하게 이름이 맞을때만 변환을 해준다.
        mapper.getConfiguration().setMatchingStrategy(MatchingStrategies.STRICT);

        UserEntity userEntity = mapper.map(userDto,UserEntity.class);
        userEntity.setEncryptedPwd("아직구현되지 않음");

        userRepository.save(userEntity);

        UserDto returnUserDto = mapper.map(userEntity, UserDto.class);
        return returnUserDto;
    }

}
```

> [!info]
> Jpa Repository 를 생성해줍니다.

```java
public interface UserRepository extends CrudRepository<UserEntity,Long> {

}
```

---

## UserController 에 리퀘스트맵핑(사용자 저장) 추가

```java
/* 사용자로부터 받은 자료를 디비에 저장한다. */
@PostMapping("/users")
public String createUser(@RequestBody RequestUser user) {

    // RequestUser -> UserDto 로 변경해준다.
    ModelMapper mapper = new ModelMapper();
    mapper.getConfiguration().setMatchingStrategy(MatchingStrategies.STRICT);

    UserDto userDto = mapper.map(user, UserDto.class);
    userService.createUser(userDto);

    return "Create User";
}
```

---

## 결과

![[Users MicroService 03.png]]

![[Users MicroService 04.png]]

테이블이 자동으로 만들어져 있고 입력한 데이터도 저장돼 있습니다. JPA는 따로 설정하지 않으면 기본으로 테이블을 생성하는 것 같습니다.

---

## ResponseEntity 로 변경

정확한 상태 코드를 내려주기 위해서입니다.

```java
@PostMapping("/users")
public ResponseEntity createUser(@RequestBody RequestUser user) {
    ...
    return new ResponseEntity(HttpStatus.CREATED);
}
```

![[Users MicroService 05.png]]

---

## 컨트롤러 변경

사용자에게 어떤 정보가 어떻게 처리됐는지 보여주기 위해서입니다.

```java
@Data
public class ResponseUser {

    /* 클라이언트에서 어떠한 데이터가 저장되었는지 확인하라는 용도로 생성 */
    private String email;
    private String name;
    private String userId;

}
```

```java
@PostMapping("/users")
public ResponseEntity createUser(@RequestBody RequestUser user) {

    //DTO 변경 프로세스
    //RequestUser -> UserDto -> UserEntity -> 저장 -> UserDto -> ResponseUser

    ModelMapper mapper = new ModelMapper();
    mapper.getConfiguration().setMatchingStrategy(MatchingStrategies.STRICT);

    UserDto userDto = mapper.map(user, UserDto.class);
    userService.createUser(userDto);

    ResponseUser responseUser = mapper.map(userDto, ResponseUser.class);
    return ResponseEntity.status(HttpStatus.CREATED).body(responseUser);

}
```

![[Users MicroService 06.png]]

원하는 대로 결과가 나왔습니다.

---

## Api Gateway 등록

`health_check` 변경

```java
@GetMapping("/health_check")
public String status() {
    return String.format("It's Working in User Service On Port %s", env.getProperty("local.server.port"));
}
```

`api gateway`  등록

```yaml
routes:
  - id: user-service
    uri: lb://USER-SERVICE
    predicates:
      - Path=/user-service/**
```

등록 여부 확인

![[Users MicroService 07.png]]

> [!note]
> 흐름
>
> client : [http://localhost:8000/user-service/health-check](http://localhost:8000/user-service/health-check)
>
> --------------------->    Api Gateway   ---------------------->
>
> endpoint : localhost:랜덤포트[/user-service/health-check](http://localhost:8000/user-service/health-check)

컨트롤러에 `@RequestMapping("/user-service")` 를 달아 줍니다.

```java
@RequestMapping("/user-service")
public class UserController {
```

---

## 하위 페이지
