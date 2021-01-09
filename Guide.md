## Add Issue
* [Issues](https://github.com/koreahacks/2021-UntactCheck/issues) 페이지로 이동
* New issue 버튼 클릭
  - Title, Comment 작성
  - Assignees 선택
  - Labels 등록 이슈에 맞게 선택



## Branch
* 브랜치 만들기
  - [브랜치 규칙](https://github.com/koreahacks/2021-UntactCheck/wiki/Branch)

  > git branch {브랜치 이름}
  
* 브랜치 이동
  > git checkout {브랜치 이름}



## Commit
* 변경사항 스테이징
  > git add {파일명}

* commit
  - [커밋 규칙](https://github.com/koreahacks/2021-UntactCheck/wiki/Commit)

  > git commit 


## Push
* 원격 저장소로 전송
  > git push origin {커밋한 브랜치명}


## Pull Request
* [Pull Request](https://github.com/koreahacks/2021-UntactCheck/pulls)로 이동
* Compare & pull request 버튼 클릭
  - base: 병합할 브랜치 (develop - default)
  - compare: 병합될 브랜치
  - Title, Comment 작성
  - Reviewers 검토할 사람 선택
  - Assignees 선택
  - Labels 등록 이슈에 맞게 선택

* Merge Pull request 버튼 클릭 Confirm merge 클릭
  - 충돌이 있으면 해결 후 merge
  - 없으면 바로 merge