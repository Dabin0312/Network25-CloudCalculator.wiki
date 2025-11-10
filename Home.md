<html>
<body>
<!--StartFragment--><h1 data-start="236" data-end="270">🧮 Network25 - CloudCalculator</h1>
<blockquote data-start="271" data-end="404">
<p data-start="273" data-end="404"><strong data-start="273" data-end="333">Java Socket Programming Calculator (Client–Server Model)</strong><br data-start="333" data-end="336">
Gachon University — Network Programming Assignment (202334424 김다빈)</p>
</blockquote>
<hr data-start="406" data-end="409">
<h2 data-start="411" data-end="430">🏁 개요 (Overview)</h2>
<p data-start="431" data-end="622">본 과제는 <strong data-start="437" data-end="456">Java Socket API</strong>를 이용하여 <strong data-start="463" data-end="493">Client–Server 구조의 네트워크 계산기</strong>를 구현하는 것이다.<br data-start="504" data-end="507">
클라이언트와 서버 간의 <strong data-start="520" data-end="533">TCP 소켓 통신</strong>을 통해 명령어를 주고받으며,<br data-start="549" data-end="552">
ASCII 기반의 텍스트 프로토콜을 직접 정의하여 <strong data-start="580" data-end="605">응용 계층 통신 원리와 멀티스레딩 구조</strong>를 학습하는 것을 목표로 한다.</p>
<hr data-start="624" data-end="627">
<h2 data-start="629" data-end="654">🧩 요구조건 (Requirements)</h2>
<ul data-start="655" data-end="932">
<li data-start="655" data-end="686">
<p data-start="657" data-end="686">Java Socket API를 이용하여 구현한다.</p>
</li>
<li data-start="687" data-end="751">
<p data-start="689" data-end="751"><code data-start="689" data-end="706">server_info.dat</code>에서 서버 IP와 포트를 읽어온다. (기본값: <code data-start="732" data-end="748">localhost 1234</code>)</p>
</li>
<li data-start="752" data-end="786">
<p data-start="754" data-end="786">ASCII 코드 기반 텍스트 프로토콜을 직접 정의한다.</p>
</li>
<li data-start="787" data-end="830">
<p data-start="789" data-end="830">사칙연산(<code data-start="794" data-end="799">ADD</code>, <code data-start="801" data-end="806">SUB</code>, <code data-start="808" data-end="813">MUL</code>, <code data-start="815" data-end="820">DIV</code>)을 지원한다.</p>
</li>
<li data-start="831" data-end="880">
<p data-start="833" data-end="880">0으로 나누기, 인자 개수 오류, 잘못된 명령어 입력 시 에러 메시지를 반환한다.</p>
</li>
<li data-start="881" data-end="932">
<p data-start="883" data-end="932">ThreadPool과 Runnable을 사용하여 다수의 클라이언트를 동시에 처리한다.</p>
</li>
</ul>
<hr data-start="934" data-end="937">
<h2 data-start="939" data-end="972">⚙️ 프로젝트 구조 (Project Structure)</h2>
<pre class="overflow-visible!" data-start="973" data-end="1243"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CloudCalculator/
 ├── src/
 │   ├── </span><span><span class="hljs-built_in">Server</span></span><span>.java          ← 서버: 요청 수신 및 연산 처리
 │   ├── </span><span><span class="hljs-built_in">Client</span></span><span>.java          ← 클라이언트: 명령어 입력 및 서버 통신
 │   ├── ConfigReader.java    ← 서버 정보 파일 읽기
 │   └── server_info.dat      ← 서버 기본 설정 파일
 │
 ├── .gitignore
 └── CloudCalculator.iml
</span></span></code></div></div></pre>
<hr data-start="1245" data-end="1248">
<h2 data-start="1250" data-end="1285">📡 프로토콜 정의 (Protocol Definition)</h2>
<p data-start="1286" data-end="1347">프로그램은 <strong data-start="1292" data-end="1313">ASCII 기반 텍스트 프로토콜</strong>을 사용하여<br data-start="1319" data-end="1322">
클라이언트와 서버가 명령어와 결과를 교환한다.</p>
<hr data-start="1349" data-end="1352">
<h3 data-start="1354" data-end="1374">▶ 요청(Request) 형식</h3>
<pre class="overflow-visible!" data-start="1375" data-end="1414"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-attr">[COMMAND]</span></span><span> </span><span><span class="hljs-selector-attr">[Operand1]</span></span><span> </span><span><span class="hljs-selector-attr">[Operand2]</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1416" data-end="1419">
<h3 data-start="1421" data-end="1442">▶ 응답(Response) 형식</h3>
<pre class="overflow-visible!" data-start="1443" data-end="1484"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>RESULT </span><span><span class="hljs-selector-attr">[value]</span></span><span>
ERROR </span><span><span class="hljs-selector-attr">[error_type]</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1486" data-end="1489">
<h3 data-start="1491" data-end="1503">▶ 명령어 정의</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
명령어 | 설명 | 입력 예시 | 서버 응답
-- | -- | -- | --
ADD | 덧셈 | ADD 10 20 | RESULT 30.0
SUB | 뺄셈 | SUB 15 5 | RESULT 10.0
MUL | 곱셈 | MUL 3 7 | RESULT 21.0
DIV | 나눗셈 | DIV 20 4 | RESULT 5.0

</div></div>
<hr data-start="2299" data-end="2302">
<h2 data-start="2304" data-end="2331">🧠 코드 분석 (Code Analysis)</h2>
<h3 data-start="2333" data-end="2351">🔹 Server.java</h3>
<ul data-start="2352" data-end="2531">
<li data-start="2352" data-end="2397">
<p data-start="2354" data-end="2397"><code data-start="2354" data-end="2368">ServerSocket</code>을 이용해 서버를 지정 포트(1234)에서 실행.</p>
</li>
<li data-start="2398" data-end="2448">
<p data-start="2400" data-end="2448">클라이언트 접속 시마다 <code data-start="2413" data-end="2430">ExecutorService</code>를 통해 새로운 스레드 할당.</p>
</li>
<li data-start="2449" data-end="2489">
<p data-start="2451" data-end="2489"><code data-start="2451" data-end="2469">processRequest()</code>에서 명령어 파싱 및 연산 수행.</p>
</li>
<li data-start="2490" data-end="2531">
<p data-start="2492" data-end="2531">유효한 명령어는 <code data-start="2501" data-end="2509">RESULT</code>, 오류 발생 시 <code data-start="2519" data-end="2526">ERROR</code>로 응답.</p>
</li>
</ul>
<hr data-start="2533" data-end="2536">
<h3 data-start="2538" data-end="2570">🔹 ClientHandler (서버 내부 클래스)</h3>
<ul data-start="2571" data-end="2675">
<li data-start="2571" data-end="2615">
<p data-start="2573" data-end="2615"><code data-start="2573" data-end="2583">Runnable</code>을 구현하여 각 클라이언트 연결을 독립 스레드로 처리.</p>
</li>
<li data-start="2616" data-end="2651">
<p data-start="2618" data-end="2651">클라이언트 입력을 수신 → 명령어 처리 → 결과를 전송.</p>
</li>
<li data-start="2652" data-end="2675">
<p data-start="2654" data-end="2675">예외 발생 시 연결 종료 메시지 출력.</p>
</li>
</ul>
<hr data-start="2677" data-end="2680">
<h3 data-start="2682" data-end="2700">🔹 Client.java</h3>
<ul data-start="2701" data-end="2797">
<li data-start="2701" data-end="2739">
<p data-start="2703" data-end="2739"><code data-start="2703" data-end="2717">ConfigReader</code>를 통해 서버 IP와 포트를 읽어옴.</p>
</li>
<li data-start="2740" data-end="2774">
<p data-start="2742" data-end="2774">사용자 입력을 받아 서버에 명령어 전송 및 결과 출력.</p>
</li>
<li data-start="2775" data-end="2797">
<p data-start="2777" data-end="2797"><code data-start="2777" data-end="2785">"EXIT"</code> 입력 시 연결 종료.</p>
</li>
</ul>
<hr data-start="2799" data-end="2802">
<h3 data-start="2804" data-end="2828">🔹 ConfigReader.java</h3>
<ul data-start="2829" data-end="2912">
<li data-start="2829" data-end="2866">
<p data-start="2831" data-end="2866"><code data-start="2831" data-end="2848">server_info.dat</code> 파일에서 서버 정보를 읽음.</p>
</li>
<li data-start="2867" data-end="2912">
<p data-start="2869" data-end="2912">파일이 없거나 오류가 발생하면 기본값(<code data-start="2890" data-end="2906">localhost 1234</code>)을 사용.</p>
</li>
</ul>
<hr data-start="2914" data-end="2917">
<h2 data-start="2919" data-end="2950">🧪 실행 예시 (Execution Example)</h2>
<h3 data-start="2952" data-end="2966">▶ 서버 실행 화면</h3>
<pre class="overflow-visible!" data-start="2967" data-end="3155"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Calculator </span><span><span class="hljs-built_in">Server</span></span><span> running on port </span><span><span class="hljs-number">1234</span></span><span>
! </span><span><span class="hljs-built_in">Client</span></span><span> connected: /</span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>
[</span><span><span class="hljs-built_in">Client</span></span><span> /</span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>] Request: ADD </span><span><span class="hljs-number">10</span></span><span> </span><span><span class="hljs-number">20</span></span><span>
[</span><span><span class="hljs-built_in">Client</span></span><span> /</span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>] Request: DIV </span><span><span class="hljs-number">10</span></span><span> </span><span><span class="hljs-number">0</span></span><span>
! </span><span><span class="hljs-built_in">Client</span></span><span> disconnected: /</span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3157" data-end="3160">
<h3 data-start="3162" data-end="3179">▶ 클라이언트 실행 화면</h3>
<pre class="overflow-visible!" data-start="3180" data-end="3368"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Connected </span><span><span class="hljs-keyword">to</span></span><span> </span><span><span class="hljs-keyword">server</span></span><span> (localhost:</span><span><span class="hljs-number">1234</span></span><span>). </span><span><span class="hljs-keyword">Type</span></span><span> </span><span><span class="hljs-string">'EXIT'</span></span><span> </span><span><span class="hljs-keyword">to</span></span><span> quit.
Enter command: </span><span><span class="hljs-keyword">ADD</span></span><span> </span><span><span class="hljs-number">10</span></span><span> </span><span><span class="hljs-number">20</span></span><span>
</span><span><span class="hljs-keyword">Server</span></span><span> says: RESULT </span><span><span class="hljs-number">30.0</span></span><span>
Enter command: DIV </span><span><span class="hljs-number">10</span></span><span> </span><span><span class="hljs-number">0</span></span><span>
</span><span><span class="hljs-keyword">Server</span></span><span> says: ERROR DIV_ZERO
Enter command: </span><span><span class="hljs-keyword">EXIT</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3370" data-end="3373">
<h2 data-start="3375" data-end="3417">🧵 멀티스레딩 구조 (Multi-threading Structure)</h2>
<ul data-start="3418" data-end="3571">
<li data-start="3418" data-end="3490">
<p data-start="3420" data-end="3490">서버는 <code data-start="3424" data-end="3441">ExecutorService</code> 기반 <strong data-start="3445" data-end="3463">ThreadPool(10)</strong> 을 이용하여 여러 클라이언트를 동시에 처리.</p>
</li>
<li data-start="3491" data-end="3529">
<p data-start="3493" data-end="3529">각 클라이언트는 독립적인 <code data-start="3507" data-end="3517">Runnable</code> 스레드에서 동작.</p>
</li>
<li data-start="3530" data-end="3571">
<p data-start="3532" data-end="3571">동시 접속 시에도 요청이 병렬적으로 수행되어 효율적 자원 분배가 가능.</p>
</li>
</ul>
<hr data-start="3573" data-end="3576">
<h2 data-start="3578" data-end="3612">✍️ 작성자 및 정보 (Author &amp; Metadata)</h2>
<ul data-start="3613" data-end="3860">
<li data-start="3613" data-end="3641">
<p data-start="3615" data-end="3641"><strong data-start="3615" data-end="3623">작성자:</strong> 김다빈 (202334424)</p>
</li>
<li data-start="3642" data-end="3689">
<p data-start="3644" data-end="3689"><strong data-start="3644" data-end="3651">소속:</strong> Gachon University, Department of AI</p>
</li>
<li data-start="3690" data-end="3721">
<p data-start="3692" data-end="3721"><strong data-start="3692" data-end="3699">과목:</strong> Network Programming</p>
</li>
<li data-start="3722" data-end="3748">
<p data-start="3724" data-end="3748"><strong data-start="3724" data-end="3735">최종 수정일:</strong> 2025-11-10</p>
</li>
<li data-start="3749" data-end="3860">
<p data-start="3751" data-end="3860"><strong data-start="3751" data-end="3773">GitHub Repository:</strong> <a data-start="3774" data-end="3860" class="decorated-link" rel="noopener" target="_new" href="https://github.com/Dabin0312/Network25-CloudCalculator">🔗 Network25-CloudCalculator<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>