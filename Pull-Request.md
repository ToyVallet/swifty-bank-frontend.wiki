### PR Rules
Pull Request는 작은 단위의 요청을 권장합니다.
**1000줄 이하**의 PR은 다음의 이점이 있습니다.

 - PR 관리 비용의 감소
 - conflict가 나더라도 manageable한 수준의 conflict가 발생
 - 리뷰의 부담 감소

### PR Template
Pull Request는 다음과 같은 내용을 포함해야 합니다.

```markdown
### What is this PR?
 - select 컴포넌트를 만들어 넣은 PR입니다.
---
### What has changed?
 - react-select 라이브러리를 통해 구현하였습니다. 
 - react-select에 커스텀 스타일을 적용하기 위해 customStyles.ts 파일을 함께 추가하였습니다.
---
### A notice to reviewers...
 - 다크모드 환경에서의 테스트를 위해 page.tsx의 배경색을 변경하였습니다.
 - Select 컴포넌트에서의 선택된 데이터 처리를 위해 `handleChange` 핸들러의 로직을 useState 훅과 함께 추가하여 보완할 예정입니다.
---
### Screen
 // 이미지
```