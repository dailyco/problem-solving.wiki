## ↲↳ Branching
- branch는 `Kebab case`로 작성한다.
- feature -> develop -> release -> master
- Pull Request는 Merge 전 Reviewer의 approve가 필요하다.

```
- master
- release
- develop
  - [feature, fix, error(bug)]/{desc...}
````


## 🗂 Location
```
문제 출처플랫폼/카테고리/(알고리즘|자료구조 유형)/[파일]
```

<br/>

## 🏷 Naming
### 1. 파일명
- 파일명은 기본적으로 `camel case`를 사용한다. (ex. fileName)
- `[github이름]_[문제 이름]`형식의 파일명을 따른다.

### 2. 변수명
- 가능한 명사를 사용한다.
- 배열과 같이 여러개의 원소를 담는 경우 복수형 명사를 사용한다.
- [C++, Java] 변수명은 기본적으로 `snake case`를 사용한다. (ex. var_name)
- [Javascript] 변수명은 기본적으로 `camel case`를 사용한다. (ex. varName)

<br/>

## 💬 Comment
파일의 최상단에 아래 주석을 추가해 문제 설명을 돕는다.
```
문제 링크 : [문제 링크]
작성자 : [github ID]
문제 난이도: 상/중/하
해결시간: [문제해결시간 HH:MM]
```

