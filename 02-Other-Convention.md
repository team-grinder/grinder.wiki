# 🛠Other Convention
> Branch와 Issue/Pull Request, Commit Convention에 대해 설명한다.

## 🌈Branch

> 브랜치는 기본적으로 main branch, develop branch, feature branch 를 사용 한다.
> 

### 🧷작업 규칙
- 작업을 시작하기 전, Issue를 발행한다.
- 하나의 이슈는 가능한 하나의 커밋으로 한다.
- 자신의 Pull Request는 스스로 merge 한다.

### 🧷branch 규칙
```
feature/tag name/jira티켓넘버_시작날짜_소분류 기능
```
- 추가 기능 작업 시 develop 브랜치에서 항상 분기하여 feature 브랜치를 생성한다.
- 생성된 feature 브랜치의 수명은 되도록 짧게 가져간다.(자주 push하고 생성)
- 항상 develop은 Pull Request를 통해 merge한다.
- QA중 버그가 발생할 시, 기존의 규칙대로 feature를 생성하거나, hotfix 브랜치를 생성한다.(특별히 구분하진 않는다.)

## 🚨Jira/Pull Request Convention
### Jira
- 우측 담당자(Assignees) 탭을 활용하여 명시한다.
- Task list 기능을 적극 활용한다.
- 기능에 관련된 Issue라면 Github Project와 PR과 연동하여 진행상황을 공유한다.
### Pull Request
- commit 시 Issue와 연동한 후 PR을 진행한다.

## 🌞Commit Convention

> 커밋 컨벤션은 아래의 내용을 참고하여 작성한다.
>

- Commit 시 작성된 Issue와 연결해야 할 시 컨벤션 footer에 이슈를 작성한다.

[Udacity Nanodegree Style Guide](https://udacity.github.io/git-styleguide/)

| Tag Name         | Description                             |
|------------------|-----------------------------------------|
| Feat             | 새로운 기능 추가                               |
| Fix              | 버그 수정                                   |
| Design           | CSS 등 사용자 UI 디자인 변경                     |
| !BREAKING CHANGE | 커다란 API 변경의 경우                          |
| !HOTFIX          | 급하게 치명적인 버그를 고쳐야하는 경우                   |
| Style            | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우        |
| Refactor         | 프로덕션 코드 리팩토링                            |
| Comment          | 필요한 주석 추가 및 변경                          |
| Docs             | 문서 수정                                   |
| Test             | 테스트 코드, 리펙토링 테스트 코드 추가                  |
| Chore            | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트 |
| Rename           | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우            |
| Remove           | 파일을 삭제하는 작업만 수행한 경우                     |

> [!NOTE]  
> 본문의 내용은 Subject, Body, Footer 로 구분하여 작성한다.
 
```
Subject
feat : 제목은 50자 이내, 영문 작성 시 대문자로 시작하며 마침표를 사용하지 않는다

Body
해당 영역은 선택 사항으로, 설명과 컨텍스트가 필요할 경우 사용한다.
커밋의 내용과 코드의 작성 이유를 설명하려면 해당 영역을 사용한다.
Body와 Subject는 빈 줄을 반드시 추가하다.

Footer
선택사항이며, 이슈 ID를 작성한다.

Resolves: KAN-13
```