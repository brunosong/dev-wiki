---
tags:
  - ObjectMapper
library: "Spring-Core"
선택: "Yes"
---

# ObjectMapper `List<T>` 로 리턴받기

`ObjectMapper`를 쓰면서 리턴 타입이 `List<T>`인 메소드를 만들어 봤습니다.

문제는 `readValue`에 List.class를 넣으면 `List<Map>`이 반환된다는 점입니다. 원하는 타입을 넣으면 그 타입의 리스트가 반환되는 메서드를 만들어 여러 곳에서 쓰고 싶습니다.

```java
List list = objectMapper.readValue(asString, List.class);

//메소드를 만들어서 원하는 타입에 List를 리턴받고 싶다.
List<원하는타입> list = 메소드(제이슨, 원하는타입);

//이런건 되지 않기 때문이다.
List<원하는타입> list = objectMapper.readValue(asString, List<원하는타입>.class);
```

### TestCase Setting

[[TestCase Setting]]

### ObjectMapper 기본 사용법

[[기본사용법]]

---

## 본론

원하는 것은 메소드로 `List<PropertyLevelDto>`, `List<PropertyQstDto>`처럼 변환을 원하는 타입으로 리턴받는 것입니다. 이런 식으로 동작하는 메소드를 만들고 싶습니다.

```java
List<PropertyLevelDto> ... = changeJsonToDtoList(asString, PropertyLevelDto.class);
List<PropertyQstDto> ... = changeJsonToDtoList(asString, PropertyQstDto.class);
```

일단 생각나는 대로 제네릭 메소드를 하나 만들어 보겠습니다.

```java
private <T> List<T> changeJsonToDtoList(String asString, Class<T> type) {
    ObjectMapper objectMapper = new ObjectMapper();
    List<T> list = objectMapper.readValue(asString, ??? );
    return list;
}
```

??? 자리에 무엇이 들어가야 할까요? `List<T>.class`는 앞에서 안 된다고 했습니다.

글이 길어지니 결론만 정리하겠습니다.

### 방법 1

`changeJsonToDtoList1(asString, PropertyLevelDto.class);`

```java
private <T> List<T> changeJsonToDtoList1(String asString, Class<T> type) throws JsonProcessingException {
	  ObjectMapper objectMapper = new ObjectMapper();
	
	  CollectionType collectionType = 
				objectMapper.getTypeFactory().constructCollectionType(List.class, type);
	  List<T> list = objectMapper.readValue(asString, collectionType);
	
	  return list;
}
```

이렇게 처리하면 됩니다.

### 방법 2 (해결 X)

`changeJsonToDtoList2(asString, PropertyLevelDto[].class);`

```java
private <T> List<T> changeJsonToDtoList2(String asString, Class<T> type) throws JsonProcessingException {
	  ObjectMapper objectMapper = new ObjectMapper();
	  List<T> list = Arrays.asList(objectMapper.readValue(asString, type));
    return list;
}
```

될 것 같지만 문제가 있습니다.

```java
List<PropertyLevelDto[]> propertyLevelDtos = 
					changeJsonToDtoList2(asString, PropertyLevelDto[].class);
```

리턴 타입이 `List<PropertyLevelDto[]>`입니다.

```java
Class<PropertyLevelDto[]> type = PropertyLevelDto[].class;
List<PropertyLevelDto> list = Arrays.asList(objectMapper.readValue(asString, type));
```

위와 같이 코드를 작성하면 원하는 `List<PropertyLevelDto>`가 리턴됩니다. 하지만 메소드 안에서는 `List<T>`가 `List<PropertyLevelDto[]>`를 만들어 버립니다.

확인 필요: 방법 2를 해결하는 방법은 나중에 다시 정리하겠습니다.
