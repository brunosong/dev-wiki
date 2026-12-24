# TestCase Setting

ObjectMapperTest

```java
@Slf4j
public class ObjectMapperTest {
	
	@Test
	void convertTest() { ... }

	@Data
	@AllArgsConstructor
	@NoArgsConstructor
	public static class PropertyLevelDto {
	    Long levelSeq;
	    String levelName;
	}
	
	@Data
	@AllArgsConstructor
	@NoArgsConstructor
	public static class PropertyQstDto {
	    Long qstSeq;
	    String qstName;
	}
}
```

> [!tip]
> `@NoArgsConstructor` 기본 생성자를 만들지 않으면 Json에서 Object로 변환할 때 오류가 납니다.

Given Setting

```java
List<PropertyLevelDto> propertyLevelDtoList;
List<PropertyQstDto> propertyQstDtoList;

@BeforeEach
void setup() throws Exception {
    PropertyLevelDto propertyLevelDto1 = new PropertyLevelDto(1L,"1번");
    PropertyLevelDto propertyLevelDto2 = new PropertyLevelDto(2L,"2번");
    PropertyLevelDto propertyLevelDto3 = new PropertyLevelDto(3L,"3번");
    List<PropertyLevelDto> propertyLevelDtoList = new ArrayList<>();
    propertyLevelDtoList.add(propertyLevelDto1);
    propertyLevelDtoList.add(propertyLevelDto2);
    propertyLevelDtoList.add(propertyLevelDto3);
	  ...
}
```
