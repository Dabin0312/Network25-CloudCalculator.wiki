<html>
<body>
<!--StartFragment--><h1 data-start="258" data-end="292">🧮 Network25 - CloudCalculator</h1>
<blockquote data-start="293" data-end="426">
<p data-start="295" data-end="426"><strong data-start="295" data-end="355">Java Socket Programming Calculator (Client–Server Model)</strong><br data-start="355" data-end="358">
Gachon University — Network Programming Assignment (202334424 김다빈)</p>
</blockquote>
<hr data-start="428" data-end="431">
<h2 data-start="433" data-end="452">🏁 개요 (Overview)</h2>
<p data-start="454" data-end="669">본 과제는 <strong data-start="460" data-end="479">Java Socket API</strong>를 이용하여 <strong data-start="486" data-end="516">Client–Server 구조의 네트워크 계산기</strong>를 구현하는 것이다.<br data-start="527" data-end="530">
클라이언트와 서버 간의 <strong data-start="543" data-end="556">TCP 소켓 통신</strong>을 직접 설계하고, <strong data-start="567" data-end="589">ASCII 텍스트 기반의 프로토콜</strong>을 정의하여<br data-start="595" data-end="598">
명령어와 결과 메시지를 교환하는 과정을 통해 <strong data-start="623" data-end="652">애플리케이션 계층 통신 원리와 병렬 처리 구조</strong>를 학습하는 것을 목표로 한다.</p>
<hr data-start="671" data-end="674">
<h2 data-start="676" data-end="701">🧩 요구조건 (Requirements)</h2>
<ul data-start="703" data-end="995">
<li data-start="703" data-end="734">
<p data-start="705" data-end="734">Java Socket API를 이용하여 구현한다.</p>
</li>
<li data-start="735" data-end="799">
<p data-start="737" data-end="799"><code data-start="737" data-end="754">server_info.dat</code>에서 서버 IP와 포트를 읽어온다. (기본값: <code data-start="780" data-end="796">localhost 1234</code>)</p>
</li>
<li data-start="800" data-end="838">
<p data-start="802" data-end="838"><strong data-start="802" data-end="826">ASCII 코드 기반 텍스트 프로토콜</strong>을 직접 정의한다.</p>
</li>
<li data-start="839" data-end="882">
<p data-start="841" data-end="882">사칙연산(<code data-start="846" data-end="851">ADD</code>, <code data-start="853" data-end="858">SUB</code>, <code data-start="860" data-end="865">MUL</code>, <code data-start="867" data-end="872">DIV</code>)을 지원한다.</p>
</li>
<li data-start="883" data-end="943">
<p data-start="885" data-end="943">0으로 나누기, 인자 개수 오류, 잘못된 명령어 입력 시 에러 메시지(<code data-start="924" data-end="933">ERROR …</code>)를 반환한다.</p>
</li>
<li data-start="944" data-end="995">
<p data-start="946" data-end="995">ThreadPool과 Runnable을 이용하여 다수의 클라이언트를 동시에 처리한다.</p>
</li>
</ul>
<hr data-start="997" data-end="1000">
<h2 data-start="1002" data-end="1035">⚙️ 프로젝트 구조 (Project Structure)</h2>
<pre class="overflow-visible!" data-start="1037" data-end="1307"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CloudCalculator/
 ├── src/
 │   ├── </span><span><span class="hljs-built_in">Server</span></span><span>.java          ← 서버: 요청 수신 및 연산 처리
 │   ├── </span><span><span class="hljs-built_in">Client</span></span><span>.java          ← 클라이언트: 명령어 입력 및 서버 통신
 │   ├── ConfigReader.java    ← 서버 정보 파일 읽기
 │   └── server_info.dat      ← 서버 기본 설정 파일
 │
 ├── .gitignore
 └── CloudCalculator.iml
</span></span></code></div></div></pre>
<hr data-start="1309" data-end="1312">
<h2 data-start="1314" data-end="1349">📡 프로토콜 정의 (Protocol Definition)</h2>
<p data-start="1351" data-end="1400">프로그램은 <strong data-start="1357" data-end="1379">ASCII 기반의 텍스트 프로토콜</strong>을 사용하여 명령어와 응답을 교환한다.</p>
<h3 data-start="1402" data-end="1424">▶ 요청(Request) 형식</h3>
<pre class="overflow-visible!" data-start="1425" data-end="1464"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-attr">[COMMAND]</span></span><span> </span><span><span class="hljs-selector-attr">[Operand1]</span></span><span> </span><span><span class="hljs-selector-attr">[Operand2]</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1466" data-end="1489">▶ 응답(Response) 형식</h3>
<pre class="overflow-visible!" data-start="1490" data-end="1531"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>RESULT </span><span><span class="hljs-selector-attr">[value]</span></span><span>
ERROR </span><span><span class="hljs-selector-attr">[error_type]</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="1533" data-end="1545">▶ 명령어 정의</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
명령어 | 설명 | 입력 예시 | 서버 응답
-- | -- | -- | --
ADD | 덧셈 | ADD 10 20 | RESULT 30.0
SUB | 뺄셈 | SUB 15 5 | RESULT 10.0
MUL | 곱셈 | MUL 3 7 | RESULT 21.0
DIV | 나눗셈 | DIV 20 4 | RESULT 5.0

</div></div>
<hr data-start="2008" data-end="2011">
<h2 data-start="2013" data-end="2040">🧠 코드 분석 (Code Analysis)</h2>
<h3 data-start="2042" data-end="2060">🔹 Server.java</h3>
<ul data-start="2061" data-end="2248">
<li data-start="2061" data-end="2101">
<p data-start="2063" data-end="2101"><code data-start="2063" data-end="2077">ServerSocket</code>으로 서버를 열고 클라이언트 연결을 대기</p>
</li>
<li data-start="2102" data-end="2163">
<p data-start="2104" data-end="2163">클라이언트 접속 시, <code data-start="2116" data-end="2133">ExecutorService</code>(ThreadPool)를 이용해 새로운 스레드 할당</p>
</li>
<li data-start="2164" data-end="2206">
<p data-start="2166" data-end="2206"><code data-start="2166" data-end="2184">processRequest()</code> 메소드에서 요청 파싱 및 연산 수행</p>
</li>
<li data-start="2207" data-end="2248">
<p data-start="2209" data-end="2248">정상 처리 시 <code data-start="2217" data-end="2225">RESULT</code>, 오류 시 <code data-start="2232" data-end="2239">ERROR</code> 형태로 응답</p>
</li>
</ul>
<h3 data-start="2250" data-end="2282">🔹 ClientHandler (서버 내부 클래스)</h3>
<ul data-start="2283" data-end="2339">
<li data-start="2283" data-end="2308">
<p data-start="2285" data-end="2308">클라이언트별 스레드 단위로 요청을 처리</p>
</li>
<li data-start="2309" data-end="2339">
<p data-start="2311" data-end="2339">명령어 파싱 → 연산 수행 → 결과 문자열 전송</p>
</li>
</ul>
<h3 data-start="2341" data-end="2359">🔹 Client.java</h3>
<ul data-start="2360" data-end="2451">
<li data-start="2360" data-end="2399">
<p data-start="2362" data-end="2399"><code data-start="2362" data-end="2376">ConfigReader</code>를 통해 서버 IP/포트를 불러와 연결</p>
</li>
<li data-start="2400" data-end="2427">
<p data-start="2402" data-end="2427">사용자 입력을 서버로 전송하고 결과를 출력</p>
</li>
<li data-start="2428" data-end="2451">
<p data-start="2430" data-end="2451"><code data-start="2430" data-end="2438">"EXIT"</code> 입력 시 연결 종료</p>
</li>
</ul>
<h3 data-start="2453" data-end="2477">🔹 ConfigReader.java</h3>
<ul data-start="2478" data-end="2555">
<li data-start="2478" data-end="2510">
<p data-start="2480" data-end="2510"><code data-start="2480" data-end="2497">server_info.dat</code>에서 서버 정보 읽기</p>
</li>
<li data-start="2511" data-end="2555">
<p data-start="2513" data-end="2555">파일이 없거나 오류 발생 시 기본값(<code data-start="2533" data-end="2549">localhost 1234</code>) 사용</p>
</li>
</ul>
<hr data-start="2557" data-end="2560">
<h2 data-start="2562" data-end="2593">🧪 실행 예시 (Execution Example)</h2>
<h3 data-start="2595" data-end="2609">▶ 서버 실행 화면</h3>
<pre class="overflow-visible!" data-start="2610" data-end="2764"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Calculator </span><span><span class="hljs-built_in">Server</span></span><span> running on port </span><span><span class="hljs-number">1234</span></span><span>
! </span><span><span class="hljs-built_in">Client</span></span><span> connected: /</span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>
[</span><span><span class="hljs-built_in">Client</span></span><span> /</span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>] Request: ADD </span><span><span class="hljs-number">10</span></span><span> </span><span><span class="hljs-number">20</span></span><span>
[</span><span><span class="hljs-built_in">Client</span></span><span> /</span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>] Request: DIV </span><span><span class="hljs-number">10</span></span><span> </span><span><span class="hljs-number">0</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2766" data-end="2783">▶ 클라이언트 실행 화면</h3>
<pre class="overflow-visible!" data-start="2784" data-end="2972"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Connected </span><span><span class="hljs-keyword">to</span></span><span> </span><span><span class="hljs-keyword">server</span></span><span> (localhost:</span><span><span class="hljs-number">1234</span></span><span>). </span><span><span class="hljs-keyword">Type</span></span><span> </span><span><span class="hljs-string">'EXIT'</span></span><span> </span><span><span class="hljs-keyword">to</span></span><span> quit.
Enter command: </span><span><span class="hljs-keyword">ADD</span></span><span> </span><span><span class="hljs-number">10</span></span><span> </span><span><span class="hljs-number">20</span></span><span>
</span><span><span class="hljs-keyword">Server</span></span><span> says: RESULT </span><span><span class="hljs-number">30.0</span></span><span>
Enter command: DIV </span><span><span class="hljs-number">10</span></span><span> </span><span><span class="hljs-number">0</span></span><span>
</span><span><span class="hljs-keyword">Server</span></span><span> says: ERROR DIV_ZERO
Enter command: </span><span><span class="hljs-keyword">EXIT</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2974" data-end="2977">
<h2 data-start="2979" data-end="3015">🧵 멀티스레딩 구조 (Threading Structure)</h2>
<ul data-start="3017" data-end="3155">
<li data-start="3017" data-end="3072">
<p data-start="3019" data-end="3072">서버는 <strong data-start="3023" data-end="3041">ThreadPool(10)</strong> 을 이용해 동시에 여러 클라이언트 요청을 처리한다.</p>
</li>
<li data-start="3073" data-end="3112">
<p data-start="3075" data-end="3112">각 클라이언트는 독립적인 <code data-start="3089" data-end="3099">Runnable</code> 스레드로 관리된다.</p>
</li>
<li data-start="3113" data-end="3155">
<p data-start="3115" data-end="3155">다수의 클라이언트가 동시에 요청을 보내도 병렬적으로 연산이 수행된다.</p>
</li>
</ul>
<hr data-start="3157" data-end="3160">
<p data-start="3162" data-end="3321">✅ <strong data-start="3164" data-end="3172">작성자:</strong> 김다빈 (202334424)<br data-start="3188" data-end="3191">
📅 <strong data-start="3194" data-end="3205">최종 수정일:</strong> 2025-11-10<br data-start="3216" data-end="3219">
🔗 <strong data-start="3222" data-end="3237">Repository:</strong> <a data-start="3238" data-end="3321" class="decorated-link" rel="noopener" target="_new" href="https://github.com/Dabin0312/Network25-CloudCalculator">Network25-CloudCalculator</a></p><!--EndFragment-->
</body>
</html>🧮 Network25 - CloudCalculator

Java Socket Programming Calculator (Client–Server Model)
Gachon University — Network Programming Assignment (202334424 김다빈)

🏁 개요 (Overview)

본 과제는 Java Socket API를 이용하여 Client–Server 구조의 네트워크 계산기를 구현하는 것이다.
클라이언트와 서버 간의 TCP 소켓 통신을 직접 설계하고, ASCII 텍스트 기반의 프로토콜을 정의하여
명령어와 결과 메시지를 교환하는 과정을 통해 애플리케이션 계층 통신 원리와 병렬 처리 구조를 학습하는 것을 목표로 한다.

🧩 요구조건 (Requirements)

Java Socket API를 이용하여 구현한다.

server_info.dat에서 서버 IP와 포트를 읽어온다. (기본값: localhost 1234)

ASCII 코드 기반 텍스트 프로토콜을 직접 정의한다.

사칙연산(ADD, SUB, MUL, DIV)을 지원한다.

0으로 나누기, 인자 개수 오류, 잘못된 명령어 입력 시 에러 메시지(ERROR …)를 반환한다.

ThreadPool과 Runnable을 이용하여 다수의 클라이언트를 동시에 처리한다.

⚙️ 프로젝트 구조 (Project Structure)
CloudCalculator/
 ├── src/
 │   ├── Server.java          ← 서버: 요청 수신 및 연산 처리
 │   ├── Client.java          ← 클라이언트: 명령어 입력 및 서버 통신
 │   ├── ConfigReader.java    ← 서버 정보 파일 읽기
 │   └── server_info.dat      ← 서버 기본 설정 파일
 │
 ├── .gitignore
 └── CloudCalculator.iml

📡 프로토콜 정의 (Protocol Definition)

프로그램은 ASCII 기반의 텍스트 프로토콜을 사용하여 명령어와 응답을 교환한다.

▶ 요청(Request) 형식
[COMMAND] [Operand1] [Operand2]

▶ 응답(Response) 형식
RESULT [value]
ERROR [error_type]

▶ 명령어 정의
명령어	설명	입력 예시	서버 응답
ADD	덧셈	ADD 10 20	RESULT 30.0
SUB	뺄셈	SUB 15 5	RESULT 10.0
MUL	곱셈	MUL 3 7	RESULT 21.0
DIV	나눗셈	DIV 20 4	RESULT 5.0
▶ 에러 코드 정의
코드	설명	예시
ERROR DIV_ZERO	0으로 나누는 경우	DIV 10 0
ERROR ARGUMENT_ERROR	인자 개수 부족 또는 형식 오류	ADD 10
ERROR CMD_UNKNOWN	정의되지 않은 명령어	POW 2 3
🧠 코드 분석 (Code Analysis)
🔹 Server.java

ServerSocket으로 서버를 열고 클라이언트 연결을 대기

클라이언트 접속 시, ExecutorService(ThreadPool)를 이용해 새로운 스레드 할당

processRequest() 메소드에서 요청 파싱 및 연산 수행

정상 처리 시 RESULT, 오류 시 ERROR 형태로 응답

🔹 ClientHandler (서버 내부 클래스)

클라이언트별 스레드 단위로 요청을 처리

명령어 파싱 → 연산 수행 → 결과 문자열 전송

🔹 Client.java

ConfigReader를 통해 서버 IP/포트를 불러와 연결

사용자 입력을 서버로 전송하고 결과를 출력

"EXIT" 입력 시 연결 종료

🔹 ConfigReader.java

server_info.dat에서 서버 정보 읽기

파일이 없거나 오류 발생 시 기본값(localhost 1234) 사용

🧪 실행 예시 (Execution Example)
▶ 서버 실행 화면
Calculator Server running on port 1234
! Client connected: /127.0.0.1
[Client /127.0.0.1] Request: ADD 10 20
[Client /127.0.0.1] Request: DIV 10 0

▶ 클라이언트 실행 화면
Connected to server (localhost:1234). Type 'EXIT' to quit.
Enter command: ADD 10 20
Server says: RESULT 30.0
Enter command: DIV 10 0
Server says: ERROR DIV_ZERO
Enter command: EXIT

🧵 멀티스레딩 구조 (Threading Structure)

서버는 ThreadPool(10) 을 이용해 동시에 여러 클라이언트 요청을 처리한다.

각 클라이언트는 독립적인 Runnable 스레드로 관리된다.

다수의 클라이언트가 동시에 요청을 보내도 병렬적으로 연산이 수행된다.

✅ 작성자: 김다빈 (202334424)
📅 최종 수정일: 2025-11-10
🔗 Repository: [Network25-CloudCalculator](https://github.com/Dabin0312/Network25-CloudCalculator)