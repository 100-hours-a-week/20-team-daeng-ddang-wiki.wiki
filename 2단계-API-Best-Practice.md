<h1>REST API 설계 근거 및 Best Practice 정리</h1>
<h2>1. HTTP Method 설계 기준</h2>
<hr>
<h3>1.1 GET</h3>
<ul>
<li><strong>리소스 조회 전용</strong></li>
<li>서버의 상태를 변경하지 않음</li>
<li><strong>멱등성 보장</strong>
<ul>
<li>동일 요청을 여러 번 수행해도 최종 상태는 동일</li>
</ul>
</li>
</ul>
<p><strong>사용 예시</strong></p>
<ul>
<li>마이페이지 조회: <code>GET /api/me</code></li>
<li>랭킹 조회: <code>GET /api/rankings/dogs</code></li>
</ul>
<hr>
<h3>1.2 POST</h3>
<ul>
<li><strong>새로운 리소스 생성</strong></li>
<li>비동기 작업(Job) 생성</li>
<li>서버 상태 변경 발생</li>
<li><strong>멱등성을 보장하지 않음</strong>
<ul>
<li>동일 요청을 여러 번 호출할 경우, 서로 다른 리소스가 생성될 수 있음</li>
</ul>
</li>
</ul>
<p><strong>사용 예시</strong></p>
<ul>
<li>산책 시작: <code>POST /api/walks</code></li>
<li>산책일지 작성: <code>POST /api/diaries</code></li>
<li>분석 Job 생성: <code>POST /api/healthcare/jobs</code></li>
</ul>
<hr>
<h3>1.3 PUT</h3>
<ul>
<li><strong>리소스 전체 수정(완전 치환)</strong></li>
<li>요청 바디에 포함된 값으로 기존 리소스를 덮어씀</li>
<li><strong>멱등성 보장</strong>
<ul>
<li>동일 요청을 여러 번 수행해도 최종 상태는 동일</li>
</ul>
</li>
</ul>
<blockquote>
<p>이번 프로젝트에서는 &quot;전체 리소스를 덮어쓰는 수정&quot;하는 경우가 없어 설계에서 사용되지는 않았습니다.</p>
</blockquote>
<hr>
<h3>1.4 PATCH</h3>
<ul>
<li><strong>리소스의 부분 수정</strong></li>
<li>변경이 필요한 필드만 수정</li>
<li>멱등성은 <strong>요청 내용에 따라 보장되거나 보장되지 않을 수 있음</strong>
<ul>
<li>동일 PATCH 요청을 반복했을 때 결과가 동일하다면 멱등</li>
<li>누적 변경이 발생한다면 비멱등</li>
</ul>
</li>
</ul>
<p><strong>사용 예시</strong></p>
<ul>
<li>강아지 정보 일부 수정: <code>PATCH /api/me/dogs</code></li>
<li>산책 상태 변경: <code>PATCH /api/walks/{walkId}</code></li>
</ul>
<hr>
<h3>1.5 DELETE</h3>
<ul>
<li><strong>리소스 삭제</strong></li>
<li>논리 삭제(Soft Delete)를 전제로 설계</li>
<li><strong>멱등(Idempotent) 특성 유지</strong>
<ul>
<li>이미 삭제된 리소스에 대해 동일 요청을 반복해도 결과는 동일</li>
</ul>
</li>
</ul>
<p><strong>사용 예시</strong></p>
<ul>
<li>사용자 탈퇴: <code>DELETE /api/me/userInfo</code></li>
<li>강아지 정보 삭제: <code>DELETE /api/me/dogs</code></li>
</ul>
<h2>2. URL 설계 원칙</h2>
<h3>2.1 명사 기반 리소스 설계</h3>
<ul>
<li>URL에는 <strong>동사가 아닌 리소스 명사만 사용</strong></li>
<li>동작의 의미는 HTTP Method로 표현</li>
</ul>
<p>❌ <code>/api/startWalk</code></p>
<p>✅ <code>/api/walks</code> (POST)</p>
<hr>
<h3>2.2 계층 구조 표현</h3>
<ul>
<li>상위 리소스와 하위 리소스의 관계를 URL로 표현</li>
</ul>
<p><strong>예시</strong></p>
<ul>
<li>산책의 돌발 미션<code>/api/walks/{walkId}/missions</code></li>
<li>산책의 블록 정보<code>/api/walks/{walkId}/blocks</code></li>
</ul>
<hr>
<h2>3. Request / Response 설계 기준</h2>
<h3>3.1 Request Body</h3>
<ul>
<li>생성 및 수정 요청에 필요한 <strong>데이터만 전달</strong></li>
<li>인증 정보는 Header(JWT, Bearer)로 처리</li>
</ul>
<pre><code class="language-json">{
  &quot;startLat&quot;: 37.3941,
  &quot;startLng&quot;: 127.1113
}

</code></pre>
<h3>3.2 Response 공통 구조</h3>
<p>모든 API는 일관된 응답 구조를 사용합니다.</p>
<pre><code class="language-json">{
  &quot;message&quot;: &quot;요청 처리 결과에 대한 설명 메시지&quot;,
  &quot;data&quot;: { }
}

</code></pre>
<ul>
<li>message: 요청 처리 결과에 대한 설명 메시지</li>
<li>data: 실제 응답 데이터 (없을 경우 null)</li>
</ul>
<h2>4. HTTP Status Code 설계 기준</h2>
<p>HTTP 상태 코드를 <strong>의미에 맞게 명확히 구분하여 사용</strong>하는 것을 원칙으로 함</p>
<p>단순히 “에러/성공” 구분이 아니라, 상황에 맞는 에러를 확인할 수 있도록 설계</p>

Status Code | 사용 기준
-- | --
200 OK | 조회 성공, 동기 처리 성공
201 Created | 리소스 생성 성공
202 Accepted | 비동기 작업 요청 성공
204 No Content | 삭제 성공 (응답 바디 없음)
400 Bad Request | 요청 값 검증 실패
401 Unauthorized | 인증 실패 (토큰 없음/만료)
403 Forbidden | 인증은 되었으나 권한 없음
404 Not Found | 리소스 없음
409 Conflict | 중복 요청, 이미 처리된 상태
422 Unprocessable Entity | AI 분석 불가 (의미적 오류)
500 Internal Server Error | 서버 내부 오류
502 Bad Gateway | 외부 AI 서버 오류
503 Service Unavailable | 서버 점검 또는 일시적 장애


<hr>
<h3>이벤트 메시지 예시</h3>
<pre><code class="language-json">{
  &quot;type&quot;: &quot;BLOCK_OCCUPIED&quot;,
  &quot;data&quot;: {
    &quot;blockId&quot;: &quot;P_37.394_127.111&quot;,
    &quot;dogId&quot;: 3,
    &quot;occupiedAt&quot;: &quot;2026-01-10T15:03:11+09:00&quot;
  }
}

</code></pre>
<h2>9. 땅따먹기(WebSocket) 설계</h2>
<p>땅따먹기 기능은 산책 중 사용자 간 상호작용이 즉각적으로 발생하는 도메인이므로, <strong>WebSocket 기반 실시간 이벤트 처리 구조</strong>로 설계</p>
<hr>
<h3>9.2 기본 설계 개념</h3>
<ul>
<li>WebSocket 연결은 <strong>산책 단위(walkId)</strong> 로 관리</li>
<li>클라이언트는 위치만 전송</li>
<li>블록 점유 / 탈취 여부는 <strong>서버가 판단</strong></li>
<li>결과는 이벤트로 브로드캐스트</li>
</ul>
<hr>
<h3>9.3 WebSocket 연결 흐름</h3>
<ol>
<li>사용자가 산책 시작</li>
<li>클라이언트가 <code>/ws/walks?walkId={walkId}</code> 로 WebSocket 연결</li>
<li>서버가 연결 성공 이벤트 전송</li>
<li>위치 업데이트 이벤트 송수신 시작</li>
<li>산책 종료 시 연결 종료</li>
</ol>
<hr>
<h3>9.4 WebSocket 메시지 공통 구조</h3>
<pre><code class="language-json">{
  &quot;type&quot;: &quot;EVENT_TYPE&quot;,
  &quot;data&quot;: { }
}
</code></pre>
<ul>
<li>type: 이벤트 종류 구분</li>
<li>data: 이벤트별 실제 데이터</li>
</ul>
<hr>
<h2>10. REST API 설계 정리</h2>
<p>본 프로젝트의 REST API 설계는 다음과 같은 핵심 원칙을 기준으로 설계되었다.</p>
<h3>10.1 HTTP Method 의미 준수</h3>
<ul>
<li>리소스 조회는 GET</li>
<li>리소스 생성 및 상태 전이는 POST</li>
<li>리소스의 부분 수정은 PATCH</li>
<li>리소스 삭제는 DELETE</li>
<li>HTTP Method의 의미를 흐리지 않도록 동작을 URL에 포함하지 않음</li>
</ul>
<h3>10.2 명사 기반 URL 설계</h3>
<ul>
<li>URL에는 동사를 사용하지 않고 리소스 명사만 사용</li>
<li>행위의 의미는 HTTP Method로 표현</li>
<li>상위-하위 리소스 관계는 URL 계층 구조로 표현</li>
</ul>
<p>예시:</p>
<ul>
<li><code>/api/walks/{walkId}/missions</code></li>
<li><code>/api/walks/{walkId}/blocks</code></li>
</ul>
<h3>10.3 상태 변경의 서버 책임 원칙</h3>
<ul>
<li>클라이언트는 요청 의도만 전달</li>
<li>실제 상태 판단 및 변경 로직은 서버에서 수행</li>
<li>산책 종료 후 후속 처리(돌발 미션 분석, 점수 반영, 업적 계산 등)는
별도 API 호출 없이 서버 내부 로직으로 처리</li>
</ul>
<h3>10.4 REST API와 WebSocket 역할 분리</h3>
<ul>
<li>REST API: 상태 저장 및 조회 중심</li>
<li>WebSocket: 산책 중 실시간 이벤트 처리</li>
</ul>
<h2>12. 참고 자료 (Reference)</h2>
<ul>
<li>REST API 설계 모범 사례 – Microsoft Learn
<a href="https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design">https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design</a></li>
<li>HTTP 상태 코드 정의 – MDN Web Docs
<a href="https://developer.mozilla.org/ko/docs/Web/HTTP/Status">https://developer.mozilla.org/ko/docs/Web/HTTP/Status</a></li>
<li>WebSocket 개요 – MDN Web Docs
<a href="https://developer.mozilla.org/ko/docs/Web/API/WebSockets_API">https://developer.mozilla.org/ko/docs/Web/API/WebSockets_API</a></li>
</ul>
<!-- notionvc: 4e4fef20-0499-4c05-91f0-52019ec9792f -->