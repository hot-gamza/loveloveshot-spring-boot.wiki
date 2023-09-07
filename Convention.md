<html>
<body>
<!--StartFragment--><h1>1. 커뮤니케이션 컨벤션</h1>
<p>&lt;aside&gt;
🦒 매일 17시! 데일리 스크럼이 있을 예정입니다! 전원 필 참!</p>
<p>&lt;/aside&gt;</p>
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
<p>&lt;aside&gt;
🐤 [ 도메인 이름 ] + [ Command / Query ] + [ Domain / Infra ] + [ Controller / Service / Repository]</p>
<p>&lt;/aside&gt;</p>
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
</html>
