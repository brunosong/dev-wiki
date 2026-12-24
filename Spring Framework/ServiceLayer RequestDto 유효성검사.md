---
tags:
  - DTO
  - JPA
  - Validation
library: "Spring-Validation"
선택: "Yes"
---

# ServiceLayer RequestDto 유효성검사

## 생각해볼점

요즘 JPA를 쓰면서 RequestDto에 메시지를 바인딩하고, ServiceLayer가 RequestDto를 직접 받아 서비스 로직에서 엔티티로 변환하는 형태를 많이 씁니다. UserService에서 PostsService를 직접 호출해야 한다면 유효성 검사를 어떻게 해야 할지 정리했습니다.

---

## 1. 예제

1.1 Dto

```java
@Getter
@NoArgsConstructor
public class PostsSaveRequestDto {
 
    @NotEmpty
    private String title;
	  
	  @Size(min = 1, max = 100)
    private String content;
    
	  @Pattern(regexp = "^[a-zA-Z0-9]{2,20}$" , message = "영문/숫자 2~20자 이내로 작성해주세요" )
    private String author;
 
    @Builder
    public PostsSaveRequestDto(String title, String content, String author) {
        this.title = title;
        this.content = content;
        this.author = author;
    }
 
    public Posts toEntity() {
        return Posts.builder()
                .title(title)
                .content(content)
                .author(author)
                .build();
    }
    
    public PostsSaveRequestDto toDto(Posts posts) {
        return PostsSaveRequestDto.builder()
                .title(posts.getTitle())
                .content(posts.getContent)
                .author(posts.getAuthor)
                .build();
    }
}
```

1.2 Controller

```java
@RequiredArgsConstructor
@RestController
public class PostsApiController {
		
		private final PostsService postsService;

		@PostMapping("/api/v1/posts")
	  public Posts save(@Validated @RequestBody PostsSaveRequestDto requestDto) {
	        return postsService.save(requestDto);
	  }
	    
		@PutMapping("/api/v1/posts/{id}")
	  public Posts update(@PathVariable Long id, @RequestBody PostsUpdateRequestDto requestDto) {
	        return postsService.update(id, requestDto);
	  }
		...
}
```

1.3 Service

```java
@Service
@RequiredArgsConstructor
public class PostsService {
 
    private final PostsRepository postsRepository;
 
    @Transactional
    public Posts save(PostsSaveRequestDto requestDto) {
        return postsRepository.save(requestDto.toEntity());
    }
 
    @Transactional
    public Posts update(Long id, PostsUpdateRequestDto requestDto) {
        Posts posts = postsRepository.findById(id)
                .orElseThrow(() -> new IllegalArgumentException("해당 게시글이 없습니다. id = " + id));
        posts.update(requestDto.getTitle(), requestDto.getContent());
        return posts;
    }
    ...
}
```

---

## 2. 본론

클라이언트로부터 전달되는 데이터는 컨트롤러에서 `@Validated`를 사용하여 `PostsSaveRequestDto`의 유효성을 검사합니다. 이후, `PostsService`에서 해당 DTO를 JPA 엔티티 객체로 변환하여 `PostsRepository`로 전달합니다.

다른 서비스에서 `PostsService`를 사용하려면, `PostsSaveRequestDto`를 만들어 데이터를 정확하게 채워서 전달하면 됩니다. 이렇게 하면 다른 서비스에서도 문제 없이 사용할 수 있습니다.

만약 `PostsSaveRequestDto`에 데이터를 정확하게 채우지 않고 전달했는데도 불구하고 데이터가 DB에 저장된다면, 책임은 데이터 유효성 검증을 수행하지 않은 클라이언트 서비스에 있습니다. 이를 방지하기 위해 `PostsService` 로직에서 다시 한 번 유효성 검증을 수행해야 할까요? 하지만 이렇게 하면 `PostsService`가 너무 많은 일을 하게 됩니다.

예를 들어, 입금 서비스 로직을 포함한 `BankService`가 있습니다. 이 서비스는 입금 금액이 0원인지, 계좌가 존재하는지 등을 체크합니다. 비슷한 방식으로, PostsSaveRequestDto에 담긴 값이 영어인지 한글인지 여부를 확인하는 것은 `PostsService`를 호출하는 클라이언트의 책임이라고 생각합니다.

> 그럼 아래와 같은 상황에서는 어떻게 처리해야 할까요?

```java
@Service
@RequiredArgsConstructor
public class UserService {
 
    private final UserService userService;
    
    private final PostsService postsService;
 
    @Transactional
    public User findById(UserSaveRequestDto requestDto) {
		    
		    PostsSaveRequestDto postDto = new PostsSaveRequestDto();
		    postDto.set...
		    postsService.save(postDto);
		    
        return userService.save(requestDto.toEntity());
    }
    
    ...
}
```

1. 추가적인 Validation 처리

    앞에서 `PostsService`를 호출하는 클라이언트 쪽에 Validation 책임이 있다고 했습니다. 이 상황에서는 userService.findById()가 클라이언트입니다.

    ```java
    @Transactional
    public User findById(UserSaveRequestDto requestDto) {
    		PostsSaveRequestDto postDto = new PostsSaveRequestDto();
    	  postDto.set...
    	  // 유효성 검증
    		validatePostDto(postDto);
    		postsService.save(postDto);
    	  return userService.save(requestDto.toEntity());
    }
    
    private void validatePostDto(PostsSaveRequestDto postDto) {
        Set<ConstraintViolation<PostsSaveRequestDto>> violations = validator.validate(postDto);
        if (!violations.isEmpty()) {
            throw new ConstraintViolationException(violations);
        }
    }
    
    // 자동 수행
    private void validatePostDto(@Valid PostsSaveRequestDto postDto) {}
    ```

    컨트롤러 바인딩에서 쓰는 방식과 마찬가지로 Service에서도 유효성 검사를 하면 됩니다.

2. UserSaveRequestDto에서 Validation 처리

    UserSaveRequestDto에서 PostsSaveRequestDto로 변환하는 방법도 있습니다. 이러면 PostsSaveRequestDto를 직접 생성하지 않고, 변환 과정에서 값의 유효성을 검증할 수 있습니다.

    - 다만 직접 생성을 원천적으로 막을 수는 없습니다.

    ```java
    @Getter
    @NoArgsConstructor
    public class UserSaveRequestDto {
    	  ...
    	  public PostsSaveRequestDto toPostsSaveRequestDto(Param param) {
    		    if() .. 검증로직
    		    
    	      return PostsSaveRequestDto.builder()
    	              .title(param.X)
    	              .content(param.Y)
    	              .author(param.Z)
    	              .build();
    	  }
    }
    
    ....
    
    @Transactional
    public User findById(UserSaveRequestDto requestDto) {
    		PostsSaveRequestDto postDto= requestDto.toPostsSaveRequestDto();
    		postsService.save(postDto);
    	  return userService.save(requestDto.toEntity());
    }
    ...
    ```

    이런 식으로도 가능합니다.
