### Tools
 - 기본적으로 Android Studio에서 제공하는 Git/Github 연동 기능을 활용한다.

### Commit

**Message Convention**

```bash
..
[prefix]: [작업 설명]

#[이슈 번호]
..
# 작업 설명은 `한글`로
``
ex)
feat: 기능 구현

#123
```

**Message header**
| name | description |
| -- | -- |
| init | • 파일 생성/프로젝트 생성 |
| feat | • 기능 구현 |
| fix | • 결과의 수정이 있을 때 <br> • 버그를 해결했을 때 |
| refactor | • 리팩토링 (==결과 변경 없이 코드 수정) |
| test | • 테스트 코드 관련
| style | • 코드 포맷팅(오타 수정, 개행 등 코드 형태 변경) <br> • 주석 처리 추가 |  
| build | • 의존성 및 라이브러리 추가
| chore | • 그 외 간단한 추가
| docs | • 프로젝트 문서 관련
| design | • 레이아웃 UI 구현 관련(xml)
| merge | • merge시 사용

<br>

**Subject Convention(작업 설명)**
   - 작업 내용을 최대한 간결하고 명사형으로 끝낸다.
```kotlin
     feat: 약속 추가 기능 구현
     refactor: 메인 화면 구조 변경
```

### Branch Strategy

<p><img src="https://user-images.githubusercontent.com/78994323/200380413-2921eb6a-53bb-493b-b1ba-7ba02efab6ec.png" width="50%"></p>

**Branch Usage**

<li><code>main</code> - <code>develop</code> - <code>feature</code> 브랜치를 사용</li>
</ul>
</li>
<li><strong>Branch Convention</strong>
<ul>
<li><code>feature/add_promise</code></li>
<li><code>feature/edit_product</code></li>
</ul>
</li>
</ul>

<h3>Issue</h3>

```
#### Label
[ 해당 Issue와 관련된 라벨만 지정 ]

#### 제목
[ 작업 내용을 표현할 수 있도록 명시 ]
ex) 약속 리스트 출력 기능 추가

#### Description
[ 추가적인 설명을 체크리스트로 작성 ]
ex) - [ ] ListAdapter를 사용하여 리사이클러뷰 추가
```

<h3>Pull Request</h3>

```
#### 제목
[ issue 와 동일하게 작성 ]

#### Issue
[ PR과 관련된 Issue ]
- 해결한 issue -> Resolved: #2 
- 해결중인 issue -> Resolving: #13

#### Changes
[ PR 변경사항 설명 ]

#### Screenshot (Optional)
[ 변경된 내용과 관련된 스크린샷 ]

<!-- 추가적인 작성 사항은 자율적으로 -->
```
```
ex)
제목:
xxxx 기능 추가

내용:
Resolved: #2

## Changes
xxxx 기능을 추가했다.

## Screenshot
[사진]

```