---
tags:
  - AOP
library: "Spring-Aop"
선택: "No"
---

# AOP에서 REQUEST 멀티파트 꺼내기

SpringBoot 2.7을 쓰는 프로젝트에서 Aop를 적용하던 중 `@ModelAttribute`로 요청값을 매핑했습니다. 이때 AOP에서 멀티파트를 꺼내려다 겪은 일을 정리했습니다. 모든 예제는 가상으로 구성했습니다.

---

## 소스 구성

### Controller

```java
@PostMapping("/bulkFileUpload")
public ResponseEntity<...> multipartUploadExam( @ModelAttribute ParamDto paramDto ) {}

```

### ParamDto

```java
public class ParamDto {
      MultipartFile bulkFile;
}
```

### JSP

```html
<form name="form" id="form" method="post" enctype="multipart/form-data" >
	<input type="file" id="uploadFile" name="bulkFile" />
</form>
```

### JS

```jsx
$('#form').ajaxSubmit({
			async: true,
			data: {},
			dataType: "json",
			beforeSubmit: function (data, frm, opt) {
				return true;
			},
			success: function (data) {
	    }	
});
```

### TestCase

```java
@Test
void excelUploadTest() throws Exception {

    Path resourceDirectory = Paths.get("src", "test", "resources");
    String absolutePath = resourceDirectory.toFile().getAbsolutePath();

    MockMultipartFile
            file = new MockMultipartFile("bulkFile",
            "exceltestfile.xlsx",
            "",
            new FileInputStream(absolutePath + "/property/test.xlsx"));

    //stub
    when(...(any())).thenReturn(new ResponseDto(1,true));

    mockMvc.perform(
                    multipart("/cms/admin/bulkFileUpload")
	                    .file(file)
            ).andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andDo(print());

}
```

---

## AOP 구성

### 특정 Service를 호출하기전 AOP 구성

```java
@Around("backupMetaProperty()")
public Object saveLog(ProceedingJoinPoint joinPoint) throws Throwable {

    Object[] args = joinPoint.getArgs();
    
    ..

		Object proceed = joinPoint.proceed();
    
  ...
}
```

---

## Controller에서 멀티 파트 꺼내기

컨트롤러에서 HttpServletRequest를 꺼내 보겠습니다.

```java
..( @ModelAttribute ParamDto paramDto, HttpServletRequest request ) #추가
```

디버거로 보면 이렇습니다.

```
param = {ParamDto@16130}
  bulkFile = {CommonsMultipartFile@16155} "MultipartFile[field="bulkFile", filename=sample.xlsx, ...]"
    fileItem = {DiskFileItem@16157} "name=sample.xlsx, StoreLocation=C:\Users\...\upload_xxx.tmp, ..."
    size = 8779
    preserveFilename = false
request = {DefaultMultipartHttpServletRequest@16131}
  multipartParameters = {HashMap@16142}  size = 1
  multipartParameterContentTypes = {HashMap@16143}  size = 1
  multipartFiles = {LinkedMultiValueMap@16144}  size = 1
  request = {RequestFacade@16145}
```

별 문제 없이 `ParamDto`에 `MultipartFile`로 매핑되었습니다.

- HttpServletRequest는 DefaultMultipartHttpServletRequest가 쓰였습니다.
- MultipartFile은 CommonsMultipartFile이 쓰였습니다.

```java
DefaultMultipartHttpServletRequest multipartRequest = (DefaultMultipartHttpServletRequest) request;
multipartRequest.getFile("bulkFile");
```

DefaultMultipartHttpServletRequest로 캐스팅하면 테스트 케이스에서 에러가 납니다.

![[AOP에서 REQUEST 멀티파트 꺼내기 02.png]]

MockMultipartHttpServletRequest로 받아집니다.

```java
MultipartHttpServletRequest multipartRequest = (MultipartHttpServletRequest) request;
multipartRequest.getFile("bulkFile");
```

`MultipartHttpServletRequest` 인터페이스로 형변환합니다.

![[AOP에서 REQUEST 멀티파트 꺼내기 03.png]]

테스트 케이스와 프론트에서 오는 것 둘 다 정상적으로 컨버팅되었습니다.

---

## AOP에서 멀티 파트 꺼내기

AOP에서 HttpServletRequest를 받으려면 어떻게 해야 할까요?

1. 컨트롤러에서 서비스로 HttpServletRequest를 파라미터로 넘겨 줍니다.
2. `RequestContextHolder`에서 HttpServletRequest를 꺼내 옵니다.

> RequestContextHolder
>
> Spring에서 전역으로 Request 정보를 가져올 때 쓰는 유틸성 클래스입니다.

사용법은 이렇습니다.

`((ServletRequestAttributes) RequestContextHolder.currentRequestAttributes()).getRequest();`

현재 리퀘스트를 홀드해 두고 어디서든 가져다 쓸 수 있게 해둔 것으로 보입니다.

그럼 Controller에서 써 보겠습니다. Mock을 씁니다.

`HttpServletRequest holderRequest = ((ServletRequestAttributes) RequestContextHolder.*currentRequestAttributes*()).getRequest();`

![[AOP에서 REQUEST 멀티파트 꺼내기 04.png]]

같은 MockMultipartHttpServletRequest로 잘 받아집니다. 그럼 AOP에서도 문제가 없을까요?

```java
@Around("backupMetaProperty()")
public Object saveLog(ProceedingJoinPoint joinPoint) throws Throwable {

		Object[] args = joinPoint.getArgs();

    HttpServletRequest request = ((ServletRequestAttributes) 
				RequestContextHolder.currentRequestAttributes()).getRequest();
		
		Object proceed = joinPoint.proceed();
    ...    
}
```

컨트롤러

![[AOP에서 REQUEST 멀티파트 꺼내기 05.png]]

AOP

```
((ServletRequestAttributes) RequestContextHolder.currentRequestAttributes()).getRequest()

result = {RequestFacade@16130}
  request = {Request@16215}
    coyoteRequest = {Request@16216} "R( /cms/admin/bulkFileUpload )"
    cookies = null
    formats = {SimpleDateFormat[3]@16217}
    attributes = {ConcurrentHashMap@16218}  size = 22
    sslAttributesParsed = false
    locales = {ArrayList@16219}  size = 4
    notes = {HashMap@16220}  size = 0
    authType = null
```

### 같은 리퀘스트를 가져오지 않는다

둘이 다릅니다. 이 글을 쓰게 된 이유가 이 부분입니다. 왜 다를까요?

Spring Aop는 프록시 방식을 쓰기 때문에 메소드로 한정되어 있습니다. 여기서 조인포인트는 서비스 메소드입니다. 스프링에서 조인포인트는 항상 메소드 실행 시점으로 제한됩니다.

스프링으로 들어오는 모든 리퀘스트의 바디값을 저장할 때 인터셉터나 필터로 처리했는데, AOP로 처리하는 게 더 나은 방법 같습니다. 이건 나중에 정리하겠습니다.

[[RequestContextHolder]]
