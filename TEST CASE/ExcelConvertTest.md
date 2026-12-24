---
tags:
  - Util
---

# ExcelConvertTest

엑셀 업로드 TestCase를 정리했습니다. 엑셀을 맵 객체로 바꿔 주는 기능은 이미 만들어져 있습니다.

ExcelMetaConverter : Map 객체를 Vo 객체로 바꿔주는 클래스

```java

public class ExcelMetaConverter {

    public static List<MetaBulkVo> excelMapToMetaBulkList(List<LinkedHashMap<String, Object>> excelMapList) {

        List<MetaBulkVo> metaBulkVoList = new ArrayList<>();

        for (LinkedHashMap<String, Object> row : excelMapList) {

            String grade = (String) row.get("학년");

            if(grade.equals("")){
                throw new ExcelMetaConvertException("Grade is Empty");
            }

            MetaBulkVo bulkVo = new MetaBulkVo();
            bulkVo.setGrade((String) row.get("학년"));
            bulkVo.setTerm((String) row.get("학기"));
            bulkVo.setWeek((String) row.get("주차"));
            bulkVo.setCourse_code((String) row.get("과목"));
            bulkVo.setSubject_day(((String) row.get("과목차시")));
            bulkVo.setCourse_detail((String) row.get("대표단원(한글/국어)"));
            bulkVo.setArea((String) row.get("영역"));

            metaBulkVoList.add(bulkVo);
        }

        return metaBulkVoList;
    }
}

```

Dummy 객체 : 테스트용 ExcelMapList 생성 클래스

```java
public class MetaExcelMapListDummy {

    protected List<LinkedHashMap<String, Object>> newExcelMapList(String[] emptyStrs) {

        List<LinkedHashMap<String, Object>> list = new ArrayList<>();

        LinkedHashMap<String, Object> map = new LinkedHashMap<>();
        map.put("학년","Level 1");
        map.put("학기","정규");
        map.put("주차","");
        map.put("과목","영어");
        map.put("과목차시","1-1");
        map.put("대표단원(한글/국어)","영어");
        map.put("영역","Story");
       
        /* 빈값을 만들어 준다. */
        if(emptyStrs != null) {
            for (String str : emptyStrs) {
                map.put(str,"");
            }
        }

        list.add(map);

        return list;
    }
}
```

ExcelMetaConverterTest

```java
class ExcelMetaConverterTest extends MetaExcelMapListDummy {

    @Test
    void 커리큘럼메타_정상변경() {
        //given
        List<LinkedHashMap<String, Object>> excelMapList = newExcelMapList(null);

        //when
        List<MetaBulkVo> metaBulkVoList = ExcelMetaConverter.excelMapToMetaBulkList(excelMapList);

        //then
        Assertions.assertThat(metaBulkVoList.size()).isEqualTo(1);

    }

    @Test
    void 커리큘럼메타_학년컬럼이_비어있으면_에러() {
        Assertions.assertThatThrownBy( () ->
                        ExcelMetaConverter.excelMapToMetaBulkList(newExcelMapList(new String[]{"학년"}))
                ).isInstanceOf(ExcelMetaConvertException.class);
    }
}
```
