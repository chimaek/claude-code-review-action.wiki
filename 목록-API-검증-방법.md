## 목록 API 검증

1. IntelliJ에서 `src/test/kotlin/com/kdt/shop/PostApiControllerTest.kt`를 엽니다.
2. `class PostApiControllerTest` 선언 줄 왼쪽의 실행 아이콘을 눌러 **Run 'PostApiControllerTest'**를 선택합니다.
3. **Run** 창에서 테스트가 모두 통과했는지 확인합니다. `oversizedPageIsCappedAt100()`에서는 `page=2&size=10000`으로 요청했을 때 서비스에 페이지 번호 2와 페이지 크기 100이 전달되는지 확인합니다.

## 변경 기록

관련 PR 주소를 여기에 적습니다.