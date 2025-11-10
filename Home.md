<html>
<body>
<!--StartFragment--><h1 data-start="293" data-end="327">🧮 Network25 - CloudCalculator</h1>
<blockquote data-start="328" data-end="445">
<p data-start="330" data-end="445"><strong data-start="330" data-end="390">Java Socket Programming Calculator (Client–Server Model)</strong><br data-start="390" data-end="393">
Gachon University — Network Programming Assignment</p>
</blockquote>
<hr data-start="447" data-end="450">
<h2 data-start="452" data-end="474">🏁 1. 개요 (Overview)</h2>
<p data-start="476" data-end="637">이 프로젝트는 <strong data-start="484" data-end="503">Java Socket API</strong>를 이용하여 구현한 <strong data-start="514" data-end="538">클라이언트–서버 기반 네트워크 계산기</strong>입니다.<br data-start="542" data-end="545">
클라이언트는 사용자의 연산 요청(사칙연산 명령어)을 서버로 전송하고,<br data-start="583" data-end="586">
서버는 해당 요청을 처리하여 결과를 문자열(ASCII 기반 프로토콜) 형태로 응답합니다.</p>
<p data-start="639" data-end="734">이 프로그램의 목적은 <strong data-start="651" data-end="714">소켓 통신 구조, 멀티스레딩(Concurrency),<br data-start="682" data-end="685">
ASCII 텍스트 기반 프로토콜 설계 및 예외처리</strong>를 이해하고 직접 구현하는 것입니다.</p>
<hr data-start="736" data-end="739">
<h2 data-start="741" data-end="769">🧩 2. 요구조건 (Requirements)</h2>
<p data-start="771" data-end="783"><strong data-start="771" data-end="783">핵심 요구사항:</strong></p>
<ul data-start="785" data-end="1032">
<li data-start="785" data-end="816">
<p data-start="787" data-end="816">Java Socket API를 이용하여 구현할 것</p>
</li>
<li data-start="817" data-end="840">
<p data-start="819" data-end="840">사칙연산(+, −, ×, ÷) 지원</p>
</li>
<li data-start="841" data-end="886">
<p data-start="843" data-end="886">잘못된 명령어, 인자 개수 오류, 0으로 나누기 발생 시 에러 메시지 전송</p>
</li>
<li data-start="887" data-end="951">
<p data-start="889" data-end="951">서버 IP와 포트를 <code data-start="900" data-end="917">server_info.dat</code>에서 읽어올 것 (기본값: <code data-start="932" data-end="948">localhost 1234</code>)</p>
</li>
<li data-start="952" data-end="989">
<p data-start="954" data-end="989"><strong data-start="954" data-end="975">ASCII 텍스트 기반 프로토콜</strong>을 직접 정의하여 통신</p>
</li>
<li data-start="990" data-end="1032">
<p data-start="992" data-end="1032">ThreadPool과 Runnable을 이용해 다중 클라이언트 동시 처리</p>
</li>
</ul>
<hr data-start="1034" data-end="1037">
<h2 data-start="1039" data-end="1075">⚙️ 3. 프로젝트 구조 (Project Structure)</h2>
<pre class="overflow-visible!" data-start="1077" data-end="1357"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CloudCalculator/
 ├── src/
 │   ├── </span><span><span class="hljs-built_in">Server</span></span><span>.java          ← 서버 (요청 수신 및 처리)
 │   ├── </span><span><span class="hljs-built_in">Client</span></span><span>.java          ← 클라이언트 (명령어 입력 및 송신)
 │   ├── ConfigReader.java    ← 서버 접속 정보 로드
 │   └── server_info.dat      ← 서버 정보 파일 (localhost </span><span><span class="hljs-number">1234</span></span><span>)
 │
 ├── .gitignore
 └── CloudCalculator.iml
</span></span></code></div></div></pre>
<hr data-start="1359" data-end="1362">
<h2 data-start="1364" data-end="1405">📡 4. 통신 프로토콜 정의 (Protocol Definition)</h2>
<h3 data-start="1407" data-end="1440">▶ 전송 형식 (Transmission Format)</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
구분 | 내용
-- | --
전송 방식 | ASCII 텍스트 기반 (TCP 소켓)
요청(Request) | [COMMAND] [Operand1] [Operand2]
응답(Response) | RESULT [value] 또는 ERROR [code]

</div></div>
<hr data-start="3779" data-end="3782">
<h2 data-start="3784" data-end="3823">🧵 8. 멀티스레딩 구조 (Threading Structure)</h2>
<ul data-start="3825" data-end="3967">
<li data-start="3825" data-end="3886">
<p data-start="3827" data-end="3886">서버는 **ThreadPool(10 threads)**을 사용해 최대 10명의 클라이언트를 동시에 처리</p>
</li>
<li data-start="3887" data-end="3933">
<p data-start="3889" data-end="3933">각 클라이언트는 <strong data-start="3898" data-end="3919">독립적인 Runnable 스레드</strong>로 관리되어 병렬 실행</p>
</li>
<li data-start="3934" data-end="3967">
<p data-start="3936" data-end="3967">다중 접속 시에도 연산이 차단되지 않고 동시에 수행됨</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>


<!--EndFragment-->

✅ 작성자: Dabin0312
📅 최종 수정일: 2025-11-10
🔗 Repository: [Network25-CloudCalculator](https://github.com/Dabin0312/Network25-CloudCalculator)