# Coding convention

# Git commit convention
## commit 메세지 구조
```
type: Subject (제목)
# 한줄 띄우기
body (본문)
# 한줄 띄우기
footer (꼬리말)
```
## Commit Type Rule
타입은 태그와 제목으로 구성되고 태그는 영어로 쓰되 첫 문자는 대문자로 합니다.
- `Feat` : 새로운 기능 추가
- `Fix` : 버그 수정
- `Docs` : 문서 수정
- `Style` : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- `Refactor` : 코드 리팩토링
- `Test` : 테스트 (테스트 코드 추가, 수정, 삭제, 로직에 변경이 없는 경우)
- `Chore` : 위에 걸리지 않는 기타 변경사항 (빌드 스크립트 수정, assets image, 패키지 매니저 등)
- `Design` : CSS 등 사용자 UI 디자인 변경
- `Comment` : 필요한 주석 추가 및 변경
- `Init` : 프로젝트 초기 생성
- `Rename` : 파일 혹은 폴더명 수정하거나 옮기는 경우
- `Remove` : 파일을 삭제하는 작업만 수행하는 경우
### Subject Rule
- 제목은 크게 최대 50글자가 넘지 않도록 하고 마침표 및 특수 기호는 사용하지 않습니다.
- 영문사용시 `동사원형`을 사용하고 첫 글자는 대문자로 표기합니다. (과거시제를 사용하지 않습니다.)
- 제목은 `개조식 구문`으로 작성합니다. (완전한 서술형 문장이 아닌 간결하고 요점적인 서술을 의미)
### Body Rule
- 본문은 한 줄 당 72자 이내로 작성합니다.
- 본문 내용은 양에 구애받지 않고 최대한 상세히 작성합니다.
- 본문 내용은 어떻게 변경했는지 보다 `무엇을`, `왜` 변경했는지를 설명합니다.
### Footer Rule
- 꼬릿말은 아래의 규칙을 지킵니다.
1. `유형: #이슈 번호`의 형식으로 작성
2. 이슈 트래커 ID를 작성
3. 여러개의 이슈 번호는 `쉼표(,)`로 구분
4. 이슈 트래커 유형은 아래와 같습니다.
    - `Fixes` : 이슈 수정중 (아직 해결되지 않은 경우)
    - `Resolves` : 이슈를 해결했을 때 사용
    - `Ref` : 참고할 이슈가 있을 때 사용
    - `Related to` : 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)
    - 예시) Footer에 `Fixes #1` 이라고 작성하고 commit을 할 경우, 자동으로 `issue #1`과 매칭됩니다. 또한, `Resolves: #1`으로 이슈를 해결했다고 명시하면 
그 이슈는 사라집니다.

### 커밋 예시
```
Feat: Add signin, signup
회원가입 기능, 로그인 기능 추가
Resolves: #1
```

# Git branch strategy
- `main` : 제품으로 출시될 수 있는 브랜치
- `develop` : 다음 출시 버전을 개발하는 브랜치
- `feature` : 기능을 개발하는 브랜치
- `feature` : 기능을 개발하는 브랜치
- `hotfix` : 출시 버전에서 발생한 버그를 수정 하는 브랜치

![gitflow](https://github.com/dnd-side-project/dnd-9th-3-backend/assets/31242766/72151923-1405-409f-b658-9777895bbb14)

처음에는 main과 develop 브랜치가 존재합니다. develop 브랜치는 main에서부터 시작된 브랜치입니다. develop 브랜치에서는 상시로 버그를 수정한 커밋들이 추가됩니다. 새로운 기능 추가 작업이 있는 경우 develop 브랜치에서 feature 브랜치를 생성합니다. feature 브랜치는 언제나 develop 브랜치에서부터 시작하게 됩니다. 기능 추가 작업이 완료되었다면 feature 브랜치는 develop 브랜치로 merge 됩니다. develop에 이번 버전에 포함되는 모든 기능이 merge 되었다면 QA를 하기 위해 develop 브랜치에서부터 release 브랜치를 생성합니다. QA를 진행하면서 발생한 버그들은 release 브랜치에 수정됩니다. QA를 무사히 통과했다면 release 브랜치를 main과 develop 브랜치로 merge 합니다. 마지막으로 출시된 main 브랜치에서 버전 태그를 추가합니다.

# 참고
https://chlolisher.tistory.com/173   
https://techblog.woowahan.com/2553/   