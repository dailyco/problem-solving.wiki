## 1. [github id] → problem-set

###  PR 양식
<img src="https://github.com/dailyco/problem-solving/blob/dev/assets/img/PR_example(1).png" alt="PR_example(1)" width="1000"><br/>

<br/>

### 제목
```mkdown
[문제 풀이 상태] {문제 플랫폼}.{문제 이름}

__comment__
issue number : closes [#{issue-number}]
```
- 문제 풀이 상태는 시작전/진행중/완료 로 나타낸다.
- issue-number는 Github의 issue를 발급하고 생성된 번호를 사용한다.

<br/>

### 라벨
- 문제 출처플랫폼
- 문제 난이도
- 문제 해결언어
- 문제 해결시간
- 문제 해결 여부

<br/>

### Reviewers
자기자신 (github id) 외에 모든 사람으로 할당

<br/>

### Assignees
자기자신(github id)으로 할당

<br/>

### Linked issues
발급한 issue를 연결시킨다.

<br/>
<br/>

## 2. problem-set → dev
###  PR 양식
<img src="https://github.com/dailyco/problem-solving/blob/dev/assets/img/PR_example(2).png" alt="PR_example(2)" width="1000"><br/>

<br/>

### 제목
```mkdown
{문제 플랫폼}.{문제_set_이름}

__comment__
문제 개수 : {#problems}
```
- 문제_set_이름은 문제 플랫폼의 category
- problems는 문제_set_이름의 문제 갯수 

<br/>

### 라벨
- 문제 출처플랫폼
- 문제 카테고리

<br/>

### Assignees
한 문제 set을 모두 푼 자기자신 (github id)에게 할당