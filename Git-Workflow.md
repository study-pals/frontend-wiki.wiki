<h2>브랜치 전략</h2>
<p><code>main ← dev ← 기타 브랜치</code> 구조를 기본으로 한다.</p>
<h3>1. main 브랜치</h3>
<ul>
<li>항상 <strong>배포 가능한 상태</strong>로 유지된다.</li>
<li>배포 시 태그를 사용해 릴리즈 버전 관리 (예: <code>v1.0.0</code>)</li>
</ul>
<h3>2. dev 브랜치</h3>
<ul>
<li>통합 개발 브랜치 역할.</li>
<li>직접 커밋 및 직접 푸시 금지 → <strong>반드시 PR + 동료의 코드 리뷰 및 approval 후 머지</strong></li>
<li>기능 개발 / 버그 수정 등 모든 작업은 dev에서 분기해서 dev로 다시 머지한다.</li>
<li>안정화된 시점에 release 브랜치를 통해 main과 동기화한다.</li>
</ul>
<h3>3. 기타 브랜치</h3>
<p>작업 목적에 따라 prefix를 구분하며, <strong>모든 작업 브랜치는 dev에서 분기</strong>한다.</p>

prefix | 용도
-- | --
feature/ | 새로운 기능 개발
fix/ | 버그 수정
hotfix/ | 프로덕션 긴급 수정 (main에서 분기하여 main+dev 둘 다에 반영)
chore/ | 빌드, 설정, 패키지 업데이트 등 기타 작업
refactor/ | 코드 리팩토링
docs/ | 문서 작업


<hr>
<h2>브랜치 네이밍 포맷</h2>
<p>git hook의 pre-push에서 브랜치 네이밍을 검사한다. 아래에서 해당 규칙들을 자세히 설명한다.</p>
<h3>기본 포맷</h3>
<pre><code>&lt;prefix&gt;/&lt;work-description&gt;
</code></pre>
<ul>
<li><strong>work-description</strong>은 영어 소문자, 단어는 -로 연결</li>
</ul>
<hr>
<h2>커밋 메시지 포맷</h2>
<p><strong>Conventional Commits</strong> 스타일을 기반으로 한다.</p>
<h3>기본 형식</h3>
<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;subject&gt;

&lt;body&gt;   # optional
&lt;footer&gt; # optional
</code></pre>
<ul>
<li><strong>subject</strong>: 변경의 요약 (현재형/명령형으로 작성)</li>
<li><strong>scope</strong>: 변경이 적용되는 플랫폼을 명시 (Android, iOS, Windows, Macos) - 생략 가능</li>
</ul>
<h3>주요 type 목록</h3>
<ul>
<li><code>feat</code>: 새로운 기능 추가</li>
<li><code>fix</code>: 버그 수정</li>
<li><code>docs</code>: 문서 수정</li>
<li><code>style</code>: 스타일링 수정 (비즈니스 로직을 제외한 단순 UI 변경)</li>
<li><code>refactor</code>: 리팩토링</li>
<li><code>test</code>: 테스트 추가/수정</li>
<li><code>chore</code>: 기타 작업</li>
</ul>
<h3>예시</h3>
<pre><code>feat(Android): Toast 기능 추가
</code></pre>
<pre><code>fix: handle null response on login
</code></pre>
<pre><code>refactor: Avatar 컴포넌트를 AvatarGroup의 AvatarItem과 분리하여 별개 파일로 작성
</code></pre>
<pre><code>chore: 린트 적용 및 번역 텍스트 추가
</code></pre>
<hr>
<h2>PR, MR 규칙</h2>
<h3>1. MR 생성 규칙</h3>
<ul>
<li>모든 작업 브랜치는 <strong>반드시 MR을 통해 dev 또는 main에 머지</strong>한다.</li>
<li>dev, main은 protected branch로 관리 → 직접 푸시 금지.</li>
</ul>
<h3>2. MR 대상 브랜치</h3>
<ul>
<li>일반 작업: <code>feature/*</code>, <code>fix/*</code>, <code>refactor/*</code>, <code>chore/*</code> → <strong>dev</strong>로 MR</li>
<li>릴리즈: <code>release/x.y.z</code> → 검증 후 <strong>main</strong>으로 MR</li>
<li>핫픽스: <code>hotfix/*</code> → <strong>main</strong>에 MR + 동기화를 위해 dev에도 반영</li>
</ul>
<h3>3. PR 제목/설명 포맷</h3>
<p>Github Actions의 “PR Title lint” workflow를 통해 PR 제목 형식을 자동으로 검증한다. PR 작성 시 해당 workflow를 통과하였는지 확인 요망.</p>
<p><strong>제목 예시</strong></p>
<pre><code>[Feature] 카카오 소셜 로그인 기능 구현
[Fix] 안드로이드 로그인 크래시 수정
</code></pre>
<h3>4. 코드 리뷰 &amp; 머지 규칙</h3>
<ul>
<li>동료의 <strong>approval</strong> 후 dev에 머지 가능</li>
<li>PR 본인이 제출한 PR은 승인 없이 self-merge 금지</li>
</ul>
<h3>5. 머지 방식</h3>
<ul>
<li>
<p><strong>dev</strong>: <strong>Squash &amp; Merge</strong>를 기본으로 함.</p>
</li>
<li>
<p><strong>main</strong>: Merge Commit 또는 Fast-forward</p>
<p>(릴리즈 이력을 명확하게 보존하기 위한 목적)</p>
</li>
</ul>
<!-- notionvc: be182cf4-2ce9-40fe-852d-c5d411d21cbc -->