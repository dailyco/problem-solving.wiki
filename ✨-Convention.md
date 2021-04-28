## ↲↳ Branching
```
- main
- dev
- [versioning]
  L [github id]
````
- branch는 기본적으로 `Kebab case`로 작성한다.
- [github id] → [versioning] → dev → main
- PR은 Merge 전 Reviewer의 approve가 필요하다.

### versioning branch
`[#yearweek].[#problem_set].[#subproblem_set]` 형식
- version을 나타내는 브랜치
- [#yearweek] : 년도
- [#problem_set] : 문제 set 번호
- [#subproblem_set] : 서브 문제 set 번호

<br/>

## 🗂 Location
```
문제 출처플랫폼/카테고리/(알고리즘|자료구조 유형)/문제이름/[파일]
```

<br/>

## 🏷 Naming
### 1. 폴더명
- 폴더명은 기본적으로 `snake case`를 사용한다. (ex. dir_name)

### 2. 파일명
- 파일명은 기본적으로 `camel case`를 사용한다. (ex. fileName)
- `[github이름](#방법)`형식의 파일명을 따른다.
- 2가지 이상의 방법으로 풀었을 경우 두번째 방법부터 (#방법) 추가

### 3. 변수명
- 가능한 명사를 사용한다.
- 배열과 같이 여러개의 원소를 담는 경우 복수형 명사를 사용한다.
- [C++, Java] 변수명은 기본적으로 `snake case`를 사용한다. (ex. var_name)
- [Javascript] 변수명은 기본적으로 `camel case`를 사용한다. (ex. varName)

<br/>

## 💬 Comment
파일의 최상단에 아래 주석을 추가해 문제 설명을 돕는다.
```
작성자 : [github ID]
문제 난이도: 상/중/하
해결시간: [문제해결시간 HH:MM]
문제 링크 : [문제 링크]
블로그 링크 : ([블로그 링크])
```

<br/>

## 📮 Commit Message
```
[문제 풀이 상태] {문제 플랫폼}.{문제 이름} [#{issue-number}]
```
- 문제 풀이 상태는 시작전/진행중/완료 로 나타낸다.
- issue-number는 Github의 issue를 발급하고 생성된 번호를 사용한다.