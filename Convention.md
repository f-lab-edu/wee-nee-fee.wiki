### Intro

커뮤니케이션 비용을 줄이기 위해 `소통하기 위한 규칙`을 정합니다.

## Backlog Convention

- **만들고자하는 기능이 사용자에게 전달되는 가치를 표현한다.**
- 이름은 서술식으로 작성한다.
- 이름 형식은 `사용자는 OOO를 위해 OOO 할 수 있다.` 작성한다.
- 기술 이슈는 자유롭게 작성한다.

> 추가적인 진행 작업은 [백로그](https://seen-saver-c0f.notion.site/1d02f3fc7a714236847bc8204b04b073?v=205a186cf7be4a3aabf48cc19686e9ea)에서 확인할 수 있습니다.

## Branch Convention

[Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) 전략을 활용한다.


이름 | 역할
-- | --
 main | 배포할 서비스
 feature | 기능 추가

## Commit Message Convention

- 전체적인 메시지 양식은 아래와 같다.

Format | 예시
-- | --
{tag} : {title} | Feat(Login) : 추가 이메일 검사 로직
{content} | ###Description###<br>- 추가(UserDetailservice) : 이메일 중복 검사 로직<br>- 추가(UserRepository) : 이메일 존재 여부

### Commit Tag Convention

- 태그는 아래 표를 기준으로 작성한다.
- 맥락을 이해할 수 있도록 태그에 컨텍스트 정보를 추가한다. (ex. Feat(Login) : title message )

태그 이름 | 설명
-- | --
Feat | 새로운 기능을 추가할 경우
Fix | 버그를 고친 경우
Design | CSS 등 사용자 UI 디자인 변경
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우
Style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
Refactor | 프로덕션 코드 리팩토링
Comment | 필요한 주석 추가 및 변경
Docs | 문서를 수정한 경우
Test | 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)
Chore | 빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
Remove | 파일을 삭제하는 작업만 수행한 경우

### Commit Title Convention

1. 제목의 처음은 동사 원형으로 시작한다.
2. 총 글자 수는 50자 이내로 작성한다.
3. 마지막 특수문자는 삽입하지 않는다.
4. 제목은 **개조식**으로 작성한다.

### Commit Content Convention

1. Commit 단위에 추가된 코드가 많은 경우 작성한다.
2. `***Description***` 으로 시작한다.
3. bulletpoint를 사용한다.


> `Commit Convention`은 [블로그 글](https://overcome-the-limits.tistory.com/entry/%ED%98%91%EC%97%85-%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-git-%EC%BB%A4%EB%B0%8B%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)을 참고했습니다.

## PR Convention

- 백로그에 적힌 `작업 이름`으로 작성한다.
- Merge 방식은 `squash`이다.
