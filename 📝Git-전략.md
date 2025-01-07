## 브랜치 전략

- 브랜치는 `3개의 종류`를 활용한다.
    - main(배포용 브랜치)
    - dev(태스크 통합용 브랜치)
    - 태스크 구현 브랜치
        - `task-#5-login-api`
        - `task-#11#12-image-pull-page`
        - `bugfix-#6-login-error`
        - `refactor-#7-login-logic`

```mermaid
gitGraph
    commit
    branch dev
    commit
    branch "task-#5-login-button"
    checkout "task-#5-login-button"
    commit
    commit
    checkout dev
    merge "task-#5-login-button"
    branch "task-#6-logout-button"
    checkout "task-#6-logout-button"
    commit
    commit
    checkout dev
    merge "task-#6-logout-button"
    checkout main
    merge dev
```

<details>
<summary>cf>deprecated branch(더이상 사용하지 않습니다)</summary>
<div markdown="1">

- 태스크 통합용 브랜치
    - `story-login`

</div>
</details>

<br>

## 커밋 컨벤션

```
<commit type> : <description>

<body> :
```

💡ex) `feat: add user model, fix: null exception handling, chore: build 17 ...`

- **Commit type**
    - `feat` : 새로운 기능 추가
    - `fix` : 버그 수정
    - `docs` : 문서 수정, 주석 추가
    - `style` : 코드 포맷팅, 코드 변경이 없는 경우
    - `refactor` : 코드 리펙토링
    - `chore` : 빌드 업무 수정, 패키지 매니저 수정
    - `test` : 테스트 코드, 리펙토링 테스트 코드 추가
    - `design` : 사용자 UI 디자인 변경
    - `rename` : 파일 혹은 폴더명을 수정하는 경우
    - `remove` : 사용하지 않는 파일 혹은 폴더를 삭제하는 경우
    - `config` :  환경 파일 추가, 업데이트
    - `construction` : 작업 중
- **description**
    - 커밋에 대한 설명을 작성한다.
    - 한글로 작성
- **body**
    - 강제는 아니지만, 필요한 경우 작성하자
    - 작성을 권고함
    - 한글로 작성

## 기능 개발 시 통합 순서

- 기능 별 feature브랜치 생성 및 개발
- 개발 후 통합은 dev브랜치에 한다.
- 통합된 dev브랜치에서 배포 시 main브랜치에 통합한다.
- feature브랜치의 clone은 dev브랜치에서 한다.

# PR 전략

- `feature` , `bugfix`, `refactor`

### feature

```markdown
## 기능 개요

> 추가하려는 기능에 대해 간결하게 설명해주세요
> issue 번호를 걸어주세요

## 작업 상세 내용

- [ ] TODO
- [ ] TODO
- [ ] TODO

## 참고자료(선택)

## 문제점 혹은 고민(선택)
```

### bugfix

```markdown
## 버그 개요
- Issue 링크 걸기
- 추가 설명이 필요한 경우 버그에 대한 설명 추가(Optional)

## 해결 과정

## 참고자료(선택)

## 문제점 혹은 고민(선택)
```

### refactor

```markdown
## 리팩토링 개요

## 리팩토링 세부 내역

- 왜 했는지
- 전, 후 비교

## 참고자료(선택)

## 문제점 혹은 고민(선택)
```

# 이슈

## 라벨

`BE`, `FE`, `feature`, `bugfix`, `refactor`

## 템플릿

### feature

```markdown
## 관련 태스크 목록
```

### bugfix

```markdown
## 예상된 동작

## 실제 동작

## 생각되는 해결법

## 버그 재현하는 법

1.
2.
3.

## 실행 환경

## 상세 내용
```

### refactor

```markdown
## 리팩토링 해야되는 내용
```