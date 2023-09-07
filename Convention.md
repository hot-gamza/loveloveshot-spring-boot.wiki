<html>
<body>

</ul>

<h1>1. 커뮤니케이션 컨벤션</h1>
<p>
🦒 매일 17시! 데일리 스크럼이 있을 예정입니다! 전원 필 참!</p>

<ul>
<li>하루에 한 번, <strong>개발 타임라인</strong>에 당일 처리한 일(한 일)과 다음 일정을 업데이트 해주세요.</li>
<li>모여서 회의가 불가능할 경우 <strong>Discord</strong>를 통해 회의합니다.</li>
<li>회의록, 논의 사항은 <strong>GIt DIscussion</strong> 과 <strong>Notion에</strong> 정리합니다.</li>
<li>협업 툴 : <strong>Github</strong>, <strong>Notion</strong>, <strong>Discord</strong></li>
</ul>
<h1>2. 코드 컨벤션</h1>
<h3>🎉 코드 컨벤션의 중요성</h3>
<hr>
<p>코드 컨벤션을 사전에 명확히 정의함으로써, 우리는 서로의 코드를 더욱 쉽게 이해할 수 있으며, 오해가 줄어들 것이라 생각합니다.</p>
<p>물론, 각자의 고유한 코드 스타일에서의 장점이 있을 수 있지만, 그것이 다른 팀원들이 이해를 하지 못한다면 그 코드는 장점으로 보이지 않을 것입니다.</p>
<p>우리가 공통된 코드 컨벤션을 정의함으로써, 개별 스타일의 장점을 유지하면서도 모두가 쉽게 이해할 수 있는 코드를 작성할 수 있을 것입니다. 이러한 노력은 결국 프로젝트의 효율성과 품질을 높여주며, 우수한 결과물을 창출할 것으로 기대합니다!</p>
<h3>🎉 클래스 명칭</h3>
<hr>
<p>
🐤 [ 도메인 이름 ] + [ Command / Query ] + [ Domain / Infra ] + [ Controller / Service / Repository]</p>

<h3>🎉 메소드 명칭</h3>
<hr>
<p>C : create + [ 명사 ]</p>
<p>R : find + [ 명사 ]</p>
<p>U : update + [ 명사 ]</p>
<p>D : delete + [ 명사 ]</p>
<p>메소드 명은 🐫(Camel Case)로 표기할 것!</p>
<h3>🎉 API 응답</h3>
<hr>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a7a9764b-203e-4711-9b2c-306edf98af84/Untitled.png" alt="출처 : https://wildeveloperetrain.tistory.com/m/240"></p>
<p>출처 : <a href="https://wildeveloperetrain.tistory.com/m/240">https://wildeveloperetrain.tistory.com/m/240</a></p>
<p>응답의 형태는 Common 패키지에서 공용으로 사용되며 공통 양식을 유지할 것!</p>
<h3>🎉 예외 처리</h3>
<hr>
<p>Common 패키지에서 Exception Response Handler 클래스를 생성하여 전체 도메인에서 발생하는 예외를 공용으로 관리할 것!</p>
<p><strong>Create</strong></p>
<ul>
<li>Not Found</li>
<li>illegal Argument</li>
</ul>
<p><strong>Read</strong></p>
<ul>
<li>Not Found</li>
<li>Not Match Writer : 작성자가 본인이 아닐 때</li>
<li>Unauthorized Access : 본인이거나 관리자가 아닐 때, 즉 권한이 없을 때</li>
</ul>
<p><strong>Update</strong></p>
<ul>
<li>Not Found</li>
<li>illegal Argument</li>
<li>Not Match Writer : 작성자가 본인이 아닐 때</li>
<li>Unauthorized Access : 본인이거나 관리자가 아닐 때, 즉 권한이 없을 때</li>
</ul>
<p><strong>Delete</strong></p>
<ul>
<li>Not Found</li>
<li>illegal Argument</li>
<li>Not Match Writer : 작성자가 본인이 아닐 때</li>
<li>UnauthorizedAccess : 본인이거나 관리자가 아닐 때, 즉 권한이 없을 때</li>
</ul>
<h3>🎉 DTO</h3>
<hr>
<p>DTO(Data Transfer Object)를 request와 response로 나누어 제작할 것!</p>
<h3>🎉 Entity</h3>
<hr>
<p><strong>1. 생성자 Builder</strong></p>
<p>setter 사용 금지! → 필요하다면 생성자에 builder를 붙여서 사용하기
클래스에는 builder 사용 절대 금지!</p>
<p><strong>2. All Argument 사용하지않기</strong></p>
<p>생성자 builder를 사용하려면 All Argument를 사용하면 안됨.</p>
<h3>🎉 Test Code</h3>
<hr>
<p>DisplayName 명칭 통일</p>
<p>&lt;aside&gt;
🐏 [ 도메인 이름 ] + [ 생성 / 조회 / 수정 / 삭제 ] + 테스트 : {테스트 내용}(성공 확인 시 ‘success’ 기입)
ex) <code>키워드 생성 테스트 : success</code></p>
<p>&lt;/aside&gt;</p>
<h1>3. GitHub : PR &amp; Commit  컨벤션</h1>
<h2>✅ <strong>Git Convention</strong></h2>


Convention | 내용
-- | --
Feat | 새로운 기능 추가
BugFix | 버그 수정
Fix | 피드백 내용 반영하여 수정
Test | 테스트 코드 / 리팩토링 테스트 코드 추가 + 실제 사용하는 코드엔 변경 X
Refactor | 프로덕션 코드 리팩토링
Comment | 필요한 주석 추가 및 변경
Rename | 파일 폴더명을 수정하거나 옮기는 작업만인 경
Design | CSS 등 사용자 UI 디자인 변경


<h2>✅ <strong>PR 제목</strong></h2>
<p><strong>Back End</strong></p>
<p>&lt;aside&gt;
🐘 [Label 이름(첫 글자 대문자)] - {작업 컨텍스트(대문자)} pr 내용
ex) [Feature] - {USER} 엔티티 설계</p>
<p>&lt;/aside&gt;</p>
<p><strong>Front End</strong></p>
<p>&lt;aside&gt;
🦒 [Label 이름(첫 글자 대문자)] - {작업한 페이지} pr 내용
ex) [Feature] - {ADMIN} 컴포넌트 제작</p>
<p>&lt;/aside&gt;</p>
<h2>✅ <strong>PR &amp; Commit 규칙</strong></h2>
<ul>
<li>main branch에 바로 push 금지! develop branch로 Pull requests 하기.</li>
<li>git convention을 지키기.</li>
<li>PR 전에 이슈 발행 필수, PR 할 때 이슈 번호 입력 필수!</li>
<li>이슈 하나는 본인이 하루 내에 해결할 수 있는 양으로 선정하기.</li>
<li>PR에 적극적으로 코드 리뷰 남기기 (LGTM 금지🙅).</li>
<li>두 명 이상의 PR 승인이 이루어져야 Merge 가능.</li>
<li>Action이 통과해야만 Merge 가능.</li>
<li>Action 실패 시 원인 파악 및 테스트 성공 시까지 수정.</li>
</ul>
<!--EndFragment-->
</body>
</html># 컨벤션

- 목차

★코드 컨벤션★
README.md를 상세히 작성한다
미션 저장소의 README.md는 소스코드에 앞서 해당 프로젝트가 어떠한 프로젝트인지 마크다운으로 작성하여 소개하는 문서이다. 해당 프로젝트가 어떠한 프로젝트이며, 어떤 기능을 담고 있는지 기술하기 위해서 마크다운문법을 검색해서 학습해보고 적용해 본다.

구현해야 할 기능 목록을 정리하는 데 집중한다. 정상적인 경우도 중요하지만, 예외적인 상황도 기능 목록에 정리한다. 특히 예외 상황은 시작 단계에서 모두 찾기 힘들기 때문에 기능을 구현하면서 계속해서 추가해 나간다.

문자열, 숫자 등의 값을 하드 코딩하지 마라. 상수(static final)를 만들고 이름을 부여해 이 변수의 역할이 무엇인지 의도를 드러내라.
클래스는 상수, 멤버 변수, 생성자, 메서드 순으로 작성한다.

만약 여러 함수에서 중복되어 사용되는 코드가 있다면 함수 분리를 고민해 본다. 또한, 함수의 길이를 15라인을 넘어가지 않도록 구현하며 함수를 분리하는 의식적인 연습을 할 수 있다.

else 예약어를 쓰지 않는다.

if 조건절에서 값을 return하는 방식으로 구현하면 else를 사용하지 않아도 된다.

else를 쓰지 말라고 하니 switch/case로 구현하는 경우가 있는데 switch/case도 허용하지 않는다.

Java Enum을 적용한다.

도메인 로직에 단위 테스트를 구현해야 한다. 단, UI(System.out, [[System.in](http://system.in/)](http://system.in/), Scanner) 로직은 제외한다.
핵심 로직을 구현하는 코드와 UI를 담당하는 로직을 분리해 구현한다.

# 1. 커뮤니케이션 컨벤션

<aside>
🦒 매일 17시! 데일리 스크럼이 있을 예정입니다! 전원 필 참!

</aside>

- 하루에 한 번, **개발 타임라인**에 당일 처리한 일(한 일)과 다음 일정을 업데이트 해주세요.
- 모여서 회의가 불가능할 경우 **Discord**를 통해 회의합니다.
- 회의록, 논의 사항은 **GIt DIscussion** 과 **Notion에** 정리합니다.
- 협업 툴 : **Github**, **Notion**, **Discord**

# 2. 코드 컨벤션

### 🎉 코드 컨벤션의 중요성

---

코드 컨벤션을 사전에 명확히 정의함으로써, 우리는 서로의 코드를 더욱 쉽게 이해할 수 있으며, 오해가 줄어들 것이라 생각합니다. 

물론, 각자의 고유한 코드 스타일에서의 장점이 있을 수 있지만, 그것이 다른 팀원들이 이해를 하지 못한다면 그 코드는 장점으로 보이지 않을 것입니다. 

우리가 공통된 코드 컨벤션을 정의함으로써, 개별 스타일의 장점을 유지하면서도 모두가 쉽게 이해할 수 있는 코드를 작성할 수 있을 것입니다. 이러한 노력은 결국 프로젝트의 효율성과 품질을 높여주며, 우수한 결과물을 창출할 것으로 기대합니다!

### 🎉 클래스 명칭

---

<aside>
🐤 [ 도메인 이름 ] + [ Command / Query ] + [ Domain / Infra ] + [ Controller / Service / Repository]

</aside>

### 🎉 메소드 명칭

---

C : create + [ 명사 ]

R : find + [ 명사 ]

U : update + [ 명사 ]

D : delete + [ 명사 ]

메소드 명은 🐫(Camel Case)로 표기할 것!

### 🎉 API 응답

---

https://www.notion.so/hammang/a1056f80bf674d428752c070e696159e?pvs=4#be413edc5a7c44fa8d7605dd12de7f56

응답의 형태는 Common 패키지에서 공용으로 사용되며 공통 양식을 유지할 것!

### 🎉 예외 처리

---

Common 패키지에서 Exception Response Handler 클래스를 생성하여 전체 도메인에서 발생하는 예외를 공용으로 관리할 것!

**Create**

- Not Found
- illegal Argument

**Read**

- Not Found
- Not Match Writer : 작성자가 본인이 아닐 때
- Unauthorized Access : 본인이거나 관리자가 아닐 때, 즉 권한이 없을 때

**Update**

- Not Found
- illegal Argument
- Not Match Writer : 작성자가 본인이 아닐 때
- Unauthorized Access : 본인이거나 관리자가 아닐 때, 즉 권한이 없을 때

**Delete**

- Not Found
- illegal Argument
- Not Match Writer : 작성자가 본인이 아닐 때
- UnauthorizedAccess : 본인이거나 관리자가 아닐 때, 즉 권한이 없을 때

### 🎉 DTO

---

DTO(Data Transfer Object)를 request와 response로 나누어 제작할 것!

### 🎉 Entity

---

**1. 생성자 Builder**

setter 사용 금지! → 필요하다면 생성자에 builder를 붙여서 사용하기
클래스에는 builder 사용 절대 금지!

**2. All Argument 사용하지않기**

생성자 builder를 사용하려면 All Argument를 사용하면 안됨.

### 🎉 Test Code

---

DisplayName 명칭 통일

<aside>
🐏 [ 도메인 이름 ] + [ 생성 / 조회 / 수정 / 삭제 ] + 테스트 : {테스트 내용}(성공 확인 시 ‘success’ 기입)
ex) `키워드 생성 테스트 : success`

</aside>

# 3. GitHub : PR & Commit  컨벤션

## ✅ **Git Convention**

| Convention | 내용 |
| --- | --- |
| Feat | 새로운 기능 추가 |
| BugFix | 버그 수정 |
| Fix | 피드백 내용 반영하여 수정 |
| Test | 테스트 코드 / 리팩토링 테스트 코드 추가 + 실제 사용하는 코드엔 변경 X |
| Refactor | 프로덕션 코드 리팩토링 |
| Comment | 필요한 주석 추가 및 변경 |
| Rename | 파일 폴더명을 수정하거나 옮기는 작업만인 경 |
| Design | CSS 등 사용자 UI 디자인 변경 |

## ✅ **PR 제목**

**Back End**

<aside>
🐘 [Label 이름(첫 글자 대문자)] - {작업 컨텍스트(대문자)} pr 내용
ex) [Feature] - {USER} 엔티티 설계

</aside>

**Front End**

<aside>
🦒 [Label 이름(첫 글자 대문자)] - {작업한 페이지} pr 내용
ex) [Feature] - {ADMIN} 컴포넌트 제작

</aside>

## ✅ **PR & Commit 규칙**

- main branch에 바로 push 금지! develop branch로 Pull requests 하기.
- git convention을 지키기.
- PR 전에 이슈 발행 필수, PR 할 때 이슈 번호 입력 필수!
- 이슈 하나는 본인이 하루 내에 해결할 수 있는 양으로 선정하기.
- PR에 적극적으로 코드 리뷰 남기기 (LGTM 금지🙅).
- 두 명 이상의 PR 승인이 이루어져야 Merge 가능.
- Action이 통과해야만 Merge 가능.
- Action 실패 시 원인 파악 및 테스트 성공 시까지 수정.