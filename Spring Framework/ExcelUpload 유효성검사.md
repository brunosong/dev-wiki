---
library: "Spring-Validation"
선택: "No"
---

# ExcelUpload 유효성검사

선작업이 많은 엑셀 업로드 작업의 유효성 검사는 어떻게 처리해야 할까요? 그 부분을 정리했습니다.

컨트롤러에는 어떤 식으로든 `@RequestParam MultipartFile file`이 있어야 합니다. 컨트롤러 아규먼트로 존재하든 DTO 안에 멤버 변수로 존재하든 어쨌든 있어야 합니다.

여기에 문제가 있습니다. 이 파일 검증의 책임은 누가 지느냐입니다. 엑셀 정보를 받아 단순히 저장만 하는 서비스가 있다면, 그 서비스에 엑셀 검증 책임까지 지울 수는 없기 때문입니다.

그래서 파일을 받을 수 있는 컨트롤러 객체를 만들고 그 객체가 검증을 책임지게 하면 어떨까 싶습니다.

아니면 컨트롤러는 굳이 객체로 만들지 않아도 파라미터를 받을 수 있으니, 받아서 처리해도 됩니다.

```java
@PostMapping("/metaBulkQuestionCopy")
    public ResponseEntity<MetaBulkResponseStatus> metaBulkQuestionCopy(@RequestParam("bulkFile") MultipartFile bulkFile,
                                                                       @ModelAttribute MetaBulkQstParam param,
                                                                       @SessionAttribute(ConstantsManager.SESSION_KEY_MEMBER) MemberVo member) {
```

```java
mport lombok.Getter;
import lombok.Setter;

import java.util.ArrayList;
import java.util.List;

public class QuestionReqDto {

    @Getter
    @Setter
    public static class QuestionSaveReqDto {

        private List<SaveParams> saveParams = new ArrayList<>();

        @Getter
        @Setter
        public class SaveParams {
            private Long masterSeq;
            private Long goodsSeq;
        }
    }

}

```

이런 식으로 만들면 서비스에서도 쓸 수 있고 컨트롤러에서도 바로 쓸 수 있습니다.
