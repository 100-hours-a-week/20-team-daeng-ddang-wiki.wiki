# REST API 및 설계 근거 정리

## 1. HTTP Method 설계 기준

---

### 1.1 GET

- **리소스 조회 전용**
- 서버의 상태를 변경하지 않음
- **멱등성 보장**
    - 동일 요청을 여러 번 수행해도 최종 상태는 동일

**사용 예시**

- 마이페이지 조회: `GET /api/me`
- 랭킹 조회: `GET /api/rankings/dogs`

---

### 1.2 POST

- **새로운 리소스 생성**
- 비동기 작업(Job) 생성
- 서버 상태 변경 발생
- **멱등성을 보장하지 않음**
    - 동일 요청을 여러 번 호출할 경우, 서로 다른 리소스가 생성될 수 있음

**사용 예시**

- 산책 시작: `POST /api/walks`
- 산책일지 작성: `POST /api/diaries`
- 분석 Job 생성: `POST /api/healthcare/jobs`

---

### 1.3 PUT

- **리소스 전체 수정(완전 치환)**
- 요청 바디에 포함된 값으로 기존 리소스를 덮어씀
- **멱등성 보장**
    - 동일 요청을 여러 번 수행해도 최종 상태는 동일

> 이번 프로젝트에서는 "전체 리소스를 덮어쓰는 수정"하는 경우가 없어 설계에서 사용되지는 않았습니다.
> 

---

### 1.4 PATCH

- **리소스의 부분 수정**
- 변경이 필요한 필드만 수정
- 멱등성은 **요청 내용에 따라 보장되거나 보장되지 않을 수 있음**
    - 동일 PATCH 요청을 반복했을 때 결과가 동일하다면 멱등
    - 누적 변경이 발생한다면 비멱등

**사용 예시**

- 강아지 정보 일부 수정: `PATCH /api/me/dogs`
- 산책 상태 변경: `PATCH /api/walks/{walkId}`

---

### 1.5 DELETE

- **리소스 삭제**
- 논리 삭제(Soft Delete)를 전제로 설계
- **멱등(Idempotent) 특성 유지**
    - 이미 삭제된 리소스에 대해 동일 요청을 반복해도 결과는 동일

**사용 예시**

- 사용자 탈퇴: `DELETE /api/me/userInfo`
- 강아지 정보 삭제: `DELETE /api/me/dogs`

## 2. URL 설계 원칙

### 2.1 명사 기반 리소스 설계

- URL에는 **동사가 아닌 리소스 명사만 사용**
- 동작의 의미는 HTTP Method로 표현

❌ `/api/startWalk`

✅ `/api/walks` (POST)

---

### 2.2 계층 구조 표현

- 상위 리소스와 하위 리소스의 관계를 URL로 표현

**예시**

- 산책의 돌발 미션`/api/walks/{walkId}/missions`
- 산책의 블록 정보`/api/walks/{walkId}/blocks`

---

## 3. Request / Response 설계 기준

### 3.1 Request Body

- 생성 및 수정 요청에 필요한 **데이터만 전달**
- 인증 정보는 Header(JWT, Bearer)로 처리

```json
{
  "startLat": 37.3941,
  "startLng": 127.1113
}

```

### 3.2 Response 공통 구조

모든 API는 일관된 응답 구조를 사용합니다.

```json
{
  "message": "요청 처리 결과에 대한 설명 메시지",
  "data": { }
}

```

- message: 요청 처리 결과에 대한 설명 메시지
- data: 실제 응답 데이터 (없을 경우 null)

## 4. HTTP Status Code 설계 기준

HTTP 상태 코드를 **의미에 맞게 명확히 구분하여 사용**하는 것을 원칙으로 함

단순히 “에러/성공” 구분이 아니라, 상황에 맞는 에러를 확인할 수 있도록 설계

| Status Code | 사용 기준 |
| --- | --- |
| 200 OK | 조회 성공, 동기 처리 성공 |
| 201 Created | 리소스 생성 성공 |
| 202 Accepted | 비동기 작업 요청 성공 |
| 204 No Content | 삭제 성공 (응답 바디 없음) |
| 400 Bad Request | 요청 값 검증 실패 |
| 401 Unauthorized | 인증 실패 (토큰 없음/만료) |
| 403 Forbidden | 인증은 되었으나 권한 없음 |
| 404 Not Found | 리소스 없음 |
| 409 Conflict | 중복 요청, 이미 처리된 상태 |
| 422 Unprocessable Entity | AI 분석 불가 (의미적 오류) |
| 500 Internal Server Error | 서버 내부 오류 |
| 502 Bad Gateway | 외부 AI 서버 오류 |
| 503 Service Unavailable | 서버 점검 또는 일시적 장애 |

---

## 5. 공통 Response 구조 설계

모든 REST API는 **일관된 응답 구조**를 사용합니다.

```json
{
  "message": "요청 처리 결과에 대한 설명 메시지",
  "data": {}
}

```

설계 이유

- 프론트엔드에서 일관된 응답 파싱 가능
- 에러 응답도 동일한 구조 유지

데이터가 없는 경우

```json
{
  "message": "요청에 실패했습니다.",
  "data": null
}

```

## 6. 비동기 처리(Job) 설계

본 프로젝트에서는 **AI 분석 계열 기능**을 중심으로 비동기 처리 구조(Job 기반)를 도입ㅌ

### 비동기 처리 대상

- 강아지 표정 분석
- 헬스케어 분석
- 돌발 미션 분석

### 비동기 처리를 선택한 이유

- AI 분석 특성상 처리 시간이 길고 예측 불가
- HTTP 요청 타임아웃 방지
- 사용자 경험 저하 방지 (대기 최소화)
- 분석 실패 시 재시도 및 상태 추적 가능
- 외부 AI 서버 장애 시 서비스 영향 최소화

---

### 6.1 비동기 처리 공통 흐름

1. 클라이언트가 분석 요청 API 호출
2. 서버는 Job 리소스 생성
3. Job ID 반환 (202 Accepted)
4. 클라이언트는 Job 상태 Polling
5. Job 완료 후 결과 조회 API 호출

```
Client → Job 생성 요청
Client ← jobId 반환
Client → Job 상태 조회
Client → 결과 조회 API

```

### 6.2 Job 상태 정의

| 상태 | 설명 |
| --- | --- |
| QUEUED | 작업 대기 |
| PROCESSING | 분석 진행 중 |
| SUCCEEDED | 분석 완료 |
| FAILED | 분석 실패 |

## 7. REST API와 WebSocket 역할 분리

본 프로젝트는 **REST API와 WebSocket의 책임을 명확히 분리**하여 설계

### 7.1 REST API의 역할

REST API는 **상태를 저장하고 조회하는 용도**로 사용

- 산책 시작 / 종료
- 산책 결과 저장
- 산책일지 작성 및 조회
- AI 분석 결과 조회
- 사용자, 강아지, 랭킹, 업적 등 도메인 리소스 관리

REST API는 **항상 현재 상태를 표현하는 리소스 조회**에 집중

---

### 7.2 WebSocket의 역할

WebSocket은 **산책 중 실시간 상호작용이 필요한 기능**에만 사용

- 실시간 위치 전송
- 땅따먹기 블록 점유 / 탈취 이벤트
- 주변 블록 상태 동기화
- 산책 진행 중 이벤트 브로드캐스트

---

### 7.3 REST + WebSocket 분리 설계 이유

| 구분 | REST API | WebSocket |
| --- | --- | --- |
| 목적 | 상태 저장 및 조회 | 실시간 이벤트 처리 |
| 통신 방식 | 요청-응답 | 지속 연결 |
| 사용 시점 | 산책 전/후 | 산책 중 |
| 확장성 | 높음 | 실시간 처리에 특화 |

---

## 8. WebSocket 메시지 설계 원칙

WebSocket 메시지는 **이벤트 타입 기반 구조**로 통일하였다.

```json
{
  "type": "BLOCK_OCCUPIED",
  "data": {
    "blockId": "P_37.394_127.111",
    "dogId": 3,
    "occupiedAt": "2026-01-10T15:03:11+09:00"
  }
}

```

8.1 설계 이유

- 프론트엔드에서 type 기준으로 명확한 분기 처리 가능
- 이벤트 추가 시 기존 구조 변경 최소화
- REST API 응답 포맷과 충돌 방지

## 8.2 주요 WebSocket 이벤트 타입 정의

본 프로젝트의 WebSocket 통신은 **이벤트 타입 기반 메시지 구조**를 사용한다.

모든 메시지는 `type` 필드를 기준으로 분기 처리되며, 실제 데이터는 `data` 영역에 포함된다.

### WebSocket 이벤트 타입 목록

| type | 설명 |
| --- | --- |
| CONNECTED | 산책 WebSocket 연결 성공 |
| LOCATION_UPDATE | 클라이언트 → 서버 위치 정보 전송 |
| BLOCK_OCCUPIED | 블록 점유 성공 이벤트 |
| BLOCK_OCCUPY_FAILED | 블록 점유 실패 이벤트 |
| BLOCK_TAKEN | 다른 사용자에 의해 블록이 탈취됨 |
| BLOCKS_SYNC | 인접 블록 상태 동기화 |
| WALK_ENDED | 산책 종료 이벤트 |

---

### 이벤트 메시지 예시

```json
{
  "type": "BLOCK_OCCUPIED",
  "data": {
    "blockId": "P_37.394_127.111",
    "dogId": 3,
    "occupiedAt": "2026-01-10T15:03:11+09:00"
  }
}

```

## 9. 땅따먹기(WebSocket) 설계

땅따먹기 기능은 산책 중 사용자 간 상호작용이 즉각적으로 발생하는 도메인이므로, **WebSocket 기반 실시간 이벤트 처리 구조**로 설계

---

### 9.2 기본 설계 개념

- WebSocket 연결은 **산책 단위(walkId)** 로 관리
- 클라이언트는 위치만 전송
- 블록 점유 / 탈취 여부는 **서버가 판단**
- 결과는 이벤트로 브로드캐스트

---

### 9.3 WebSocket 연결 흐름

1. 사용자가 산책 시작
2. 클라이언트가 `/ws/walks?walkId={walkId}` 로 WebSocket 연결
3. 서버가 연결 성공 이벤트 전송
4. 위치 업데이트 이벤트 송수신 시작
5. 산책 종료 시 연결 종료

---

### 9.4 WebSocket 메시지 공통 구조

```json
{
  "type": "EVENT_TYPE",
  "data": { }
}
```

- type: 이벤트 종류 구분
- data: 이벤트별 실제 데이터

---

## 10. REST API 설계 정리

본 프로젝트의 REST API 설계는 다음과 같은 핵심 원칙을 기준으로 설계되었다.

### 10.1 HTTP Method 의미 준수

- 리소스 조회는 GET
- 리소스 생성 및 상태 전이는 POST
- 리소스의 부분 수정은 PATCH
- 리소스 삭제는 DELETE
- HTTP Method의 의미를 흐리지 않도록 동작을 URL에 포함하지 않음

### 10.2 명사 기반 URL 설계

- URL에는 동사를 사용하지 않고 리소스 명사만 사용
- 행위의 의미는 HTTP Method로 표현
- 상위-하위 리소스 관계는 URL 계층 구조로 표현

예시:

- `/api/walks/{walkId}/missions`
- `/api/walks/{walkId}/blocks`

### 10.3 상태 변경의 서버 책임 원칙

- 클라이언트는 요청 의도만 전달
- 실제 상태 판단 및 변경 로직은 서버에서 수행
- 산책 종료 후 후속 처리(돌발 미션 분석, 점수 반영, 업적 계산 등)는
별도 API 호출 없이 서버 내부 로직으로 처리

### 10.4 REST API와 WebSocket 역할 분리

- REST API: 상태 저장 및 조회 중심
- WebSocket: 산책 중 실시간 이벤트 처리

## 11. 페이지네이션 설계

본 프로젝트에서는 모든 목록 API에 동일한 페이지네이션 방식을 적용하지 않고,  
**데이터 성격과 사용자 경험(UI)에 따라 페이지네이션 전략을 분리**하여 설계하였다.

페이지네이션은 단순한 조회 방식이 아니라,  
**성능, UX, 데이터 접근 패턴에 직접적인 영향을 주는 설계 요소**라고 판단하였다.

---

### 11.1 Offset Pagination 적용 영역

다음과 같은 도메인에는 **Offset Pagination**을 적용한다.

- 산책 기록 목록
- 캘린더 기반 조회 화면
- 특정 날짜 또는 위치로의 직접 접근이 필요한 목록

#### Offset Pagination 선택 이유

- 사용자가 **특정 위치(페이지/날짜)로 직접 이동**하는 UX가 중요
- 전체 데이터 규모가 상대적으로 제한적
- 페이지 번호 기반 탐색이 자연스러운 화면 구성

이러한 도메인에서는  
`page / size` 기반 Offset Pagination이 사용자 경험 측면에서 적합하다고 판단하였다.

---

### 11.2 Cursor Pagination 적용 영역 (랭킹 스크롤 전용)

랭킹 도메인은 다음과 같은 특성을 가진다.

- 전체 데이터를 **순차적으로 스크롤하며 탐색**
- 데이터 규모가 커질 가능성이 높음
- 앞 순위부터 차례로 조회되는 패턴이 일반적
- 특정 페이지로 직접 이동하는 요구가 낮음

이러한 특성을 고려하여,  
랭킹 목록에는 **Cursor Pagination**을 적용한다.

#### Cursor Pagination 적용 대상

- 개인 랭킹 전체 조회
- 지역 랭킹 전체 조회
- 지역 기여도 랭킹 전체 조회
- 무한 스크롤 기반 랭킹 UI

---

### 11.3 Cursor Pagination 설계 개념

- 클라이언트는 마지막으로 조회한 데이터의 기준값(cursor)을 서버에 전달
- 서버는 해당 cursor 이후의 데이터만 조회하여 반환
- 응답에는 다음 요청에 사용할 새로운 cursor 정보 포함
- 더 이상 조회할 데이터가 없는 경우, 다음 cursor는 `null` 처리

---

### 11.4 Cursor Pagination 선택 이유

- Offset Pagination 대비 **대용량 데이터 조회 성능이 안정적**
- 페이지 이동이 아닌 **연속 스크롤 UX에 적합**
- 중간 데이터 삽입/삭제 시에도 순서 왜곡이 적음
- 랭킹 도메인의 **순차 탐색 특성**과 자연스럽게 부합

---

### 11.5 Cursor Pagination의 제약 사항

- 특정 페이지로의 직접 이동이 어려움
- 정렬 기준 변경 시 cursor 재설계 필요
- cursor 값의 의미를 명확히 정의해야 함

본 프로젝트에서는 이러한 제약이  
랭킹 UI의 사용자 경험에 큰 영향을 주지 않는다고 판단하였다.

---

### 11.6 페이지네이션 전략 요약

| 영역 | 페이지네이션 방식 | 선택 이유 |
| --- | --- | --- |
| 랭킹(스크롤) | Cursor Pagination | 성능, UX, 순차 탐색 |
| 캘린더/기록 목록 | Offset Pagination | 특정 위치 접근 필요 |
| 실시간 영역 | 미사용 | WebSocket 이벤트 기반 |

---

### 11.7 설계 요약

- 페이지네이션 방식은 **기술적 일관성보다 사용자 경험과 데이터 특성**을 우선하여 선택
- 랭킹 도메인은 **Cursor Pagination 단일 전략** 적용
- 기록/캘린더 도메인은 **Offset Pagination 유지**
- 실시간 영역은 페이지네이션 대신 **WebSocket 이벤트 기반 처리**

## 12. 참고 자료 (Reference)

- REST API 설계 모범 사례 – Microsoft Learn
https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design
- HTTP 상태 코드 정의 – MDN Web Docs
https://developer.mozilla.org/ko/docs/Web/HTTP/Status
- WebSocket 개요 – MDN Web Docs
https://developer.mozilla.org/ko/docs/Web/API/WebSockets_API