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
    - login, logout 같은 동사는 일부 허용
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

## 3. 요청/응답 공통 설계 기준

### 3.1 Request Body

- 생성 및 수정 요청에 필요한 **필수 데이터만 전달**
- 인증 정보는 Header(JWT, Bearer)로 처리

```json
{
  "startLat": 37.3941,
  "startLng": 127.1113
}
```

### 3.2 공통 성공 응답 구조

- 모든 API는 `message` + `data` 2중 구조를 유지
- 응답 데이터가 없을 경우 `data`는 `null`
- 클라이언트는 message로 사용자 안내, data로 화면 갱신에 활용

```json
{
  "message": "로그인에 성공했습니다.",
  "data": {
    "accessToken": "jwt access token",
    "isNewUser": true,
    "user": {
      "userId": 1
    }
  }
}
```

### 3.3 공통 오류 응답 구조

- HTTP Status Code는 프로토콜 레벨 의미 전달
- `errorCode`는 비즈니스/도메인 레벨 의미 전달
- 오류 응답의 `data`는 항상 `null`로 고정

```json
{
  "message": "인증 코드 형식이 올바르지 않거나 존재하지 않습니다.",
  "data": null,
  "errorCode": "AUTHORIZATION_CODE_INVALID_FORMAT"
}
```

### 3.4 ErrorCode 도입 배경

HTTP Status Code만으로는 비즈니스 오류의 세부 맥락을 표현하기 어렵다.  
예를 들어 동일한 401 Unauthorized 상태라도

- 로그인 필요
- 리프레시 토큰 만료
- 토큰 불일치

처럼 후속 처리 방식이 전혀 다를 수 있다.  
ErrorCode를 도입함으로써 도메인 단위의 오류를 명확히 구분하고, 프론트엔드 분기, 서버 로그 추적, 운영 대응을 단순화한다.

### 3.5 설계 요약

- 성공 응답은 `message` + `data` 중심
- 오류 응답은 `message` + `errorCode` + 고정값 `data: null`
- HTTP Status Code는 전송/프로토콜 레벨,
- ErrorCode는 비즈니스/도메인 레벨 의미를 담당

## 4. HTTP Status Code 설계 기준

HTTP 상태 코드를 **의미에 맞게 명확히 구분하여 사용**하는 것을 원칙으로 함

단순히 “에러/성공” 구분이 아니라, 상황에 맞는 에러를 확인할 수 있도록 설계

| Status Code | 사용 기준 |
| --- | --- |
| 200 OK | 요청 조회 성공, 로그인 성공 |
| 201 Created | 리소스 생성 성공 |
| 202 Accepted | 비동기 작업 요청 성공 |
| 204 No Content | 삭제 성공 (응답 바디 없음) |
| 400 Bad Request | 요청 값 검증 실패 |
| 401 Unauthorized | 인증 실패 (토큰 없음/만료) |
| 403 Forbidden | 인증은 되었으나 권한 없음 |
| 404 Not Found | 리소스 없음 |
| 409 Conflict | 중복 요청, 이미 처리된 상태 |
| 422 Unprocessable Entity | AI 분석 불가 (인식 불가 등 오류) |
| 500 Internal Server Error | 서버 내부 오류 |
| 502 Bad Gateway | 외부 AI 서버 오류 |
| 503 Service Unavailable | 서버 점검 또는 일시적 장애 |

---

## 5. 에러코드 설계

### Error Code 정의 표

### 5.1 공통 / 시스템 오류

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 500 | INTERNAL_SERVER_ERROR | 내부 서버 오류 |
| 503 | SERVICE_UNDER_MAINTENANCE | 서버 점검중입니다. |
| 404 | PAGE_NOT_FOUND | 존재하지 않는 페이지입니다. |
| 404 | RESOURCE_NOT_FOUND | 존재하지 않는 리소스입니다. |
| 405 | METHOD_NOT_ALLOWED | 올바른 메서드 접근이 아닙니다. |

---

### 5.2 인증 / 인가 관련 오류

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 401 | UNAUTHORIZED | 권한이 없는 사용자입니다. 로그인 후 이용해주세요. |
| 403 | ACCESS_DENIED | 접근 권한이 없습니다. |

---

### 5.3 OAuth / 토큰 관련 오류

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 400 | AUTHORIZATION_CODE_INVALID_FORMAT | 인증 코드 형식이 올바르지 않거나 존재하지 않습니다. |
| 401 | AUTHORIZATION_CODE_EXPIRED | 인증 코드가 만료됐습니다. 다시 로그인 해주세요. |
| 401 | INVALID_AUTHORIZATION_CODE | 유효하지 않은 인증 코드입니다. |
| 502 | LOGIN_SERVER_COMMUNICATION_FAILED | 로그인 서버와 통신에 실패했습니다. |
| 401 | INVALID_REFRESH_TOKEN | 유효하지 않은 리프레시 토큰입니다. |
| 401 | REFRESH_TOKEN_EXPIRED | 만료된 리프레시 토큰입니다. |
| 401 | REFRESH_TOKEN_MISMATCH | 리프레시 토큰이 일치하지 않습니다. |

---

### 5.4 요청 형식 / 검증 오류 (Validation)

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 400 | INVALID_REQUEST_FORMAT | 유효하지 않은 요청 형식입니다. |
| 400 | REQUEST_FORMAT_INVALID | 요청 형식이 올바르지 않습니다. |
| 400 | INVALID_FORMAT | 유효하지 않은 형식입니다. |
| 400 | INVALID_PERIOD_FORMAT | 유효하지 않은 기간 형식입니다. |
| 400 | INVALID_DATE_REQUEST | 유효하지 않은 날짜 요청입니다. |
| 400 | SEARCH_KEYWORD_TOO_SHORT | 검색어는 1자 이상 입력해주세요. |
| 400 | INVALID_REGION_FILTER | 유효하지 않은 지역 조회 조건입니다. |

---

### 5.5 사용자 / 강아지 도메인 검증 오류

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 400 | NAME_REQUIRED | 이름을 입력해주세요. |
| 400 | NAME_RULE_VIOLATION | 이름은 2자 이상 15자 이하이며 한글 또는 영어만 가능합니다. |
| 400 | DOG_BREED_REQUIRED | 강아지 종을 선택해주세요. |
| 400 | DOG_BREED_NOT_FOUND | 존재하지 않는 강아지 종입니다. |
| 400 | DOG_BIRTHDATE_REQUIRED | 강아지 생년월일을 입력해주세요. |
| 400 | DOG_WEIGHT_REQUIRED | 강아지 몸무게를 입력해주세요. |
| 400 | DOG_WEIGHT_DECIMAL_LIMIT | 강아지 몸무게는 소수점 첫째자리까지만 입력 가능합니다. |

---

### 5.6 지역 / 리소스 조회 오류

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 404 | REGION_NOT_FOUND | 존재하지 않는 지역입니다. |
| 404 | WALK_RECORD_NOT_FOUND | 존재하지 않는 산책 기록입니다. |
| 404 | ANALYSIS_TASK_NOT_FOUND | 존재하지 않는 분석 작업입니다. |

---

### 5.7 파일 / 미디어 업로드 오류

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 415 | FILE_TYPE_UNSUPPORTED | 지원하지 않는 파일 타입입니다. |
| 415 | UNSUPPORTED_CONTENT_TYPE | 유효하지 않은 Content-Type입니다. |
| 403 | UPLOAD_CONTEXT_FORBIDDEN | 해당 업로드 컨텍스트에 대한 권한이 없습니다. |
| 400 | INVALID_VIDEO_URL | 영상 URL이 올바르지 않습니다. |
| 415 | VIDEO_FORMAT_UNSUPPORTED | 지원하지 않는 영상 형식입니다. |
| 400 | VIDEO_LENGTH_EXCEEDED | 영상 길이가 제한을 초과했습니다. |
| 400 | INVALID_IMAGE_URL | 이미지 URL이 올바르지 않습니다. |
| 415 | IMAGE_FORMAT_UNSUPPORTED | 지원되지 않는 이미지 형식입니다. |

---

### 5.8 AI / 분석 도메인 오류

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 422 | DOG_FACE_NOT_RECOGNIZED | 영상에서 강아지 얼굴을 인식할 수 없습니다. |
| 502 | EMOTION_SERVER_COMMUNICATION_FAILED | 표정 분석 서버와의 통신에 실패했습니다. |
| 502 | AI_SERVER_CONNECTION_FAILED | AI 서버와 연결에 실패했습니다. |
| 422 | CHAT_ANALYSIS_NOT_SUPPORTED | 해당 채팅 이미지 및 텍스트를 분석할 수 없습니다. |
| 409 | EMOTION_ANALYSIS_ALREADY_RUNNING | 이미 분석이 진행 중이거나 완료된 산책입니다. |
| 409 | MISSION_ALREADY_ANALYZED | 이미 돌발 미션 분석이 완료된 영상입니다. |

---

### 5.9 산책 / 세션 상태 오류

| HTTP Status | ErrorCode | Message |
| --- | --- | --- |
| 400 | INVALID_WALK_METRICS | 산책 거리 또는 시간이 올바르지 않습니다. |
| 409 | WALK_ALREADY_ENDED | 이미 종료된 산책입니다. |
| 409 | SESSION_EXPIRED | 종료된 세션입니다. |

## 6. 비동기 처리(Job) 설계

본 프로젝트에서는 **AI 분석 계열 기능**을 중심으로 비동기 처리 구조(Job 기반)를 도입 예정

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

본 프로젝트는 **REST API와 WebSocket의 역할을 분리**하여 설계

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

WebSocket은 산책 중 **실시간** 상호작용이 필요한 기능에만 사용

- 실시간 위치 전송
- 땅따먹기 블록 점유 / 탈취 이벤트
- 주변 블록 상태 동기화
- 산책 진행 중 이벤트 브로드캐스트

---

### 7.3 REST + WebSocket 분리 설계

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

### 8.1 설계 이유

- 프론트엔드에서 type 기준으로 명확한 분기 처리 가능
- 이벤트 추가 시 기존 구조 변경 최소화
- REST API 응답 포맷과 충돌 방지

### 8.2 주요 WebSocket 이벤트 타입 정의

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

땅따먹기 기능은 산책 중 사용자 간 상호작용이 즉각적으로 발생하는 도메인이므로, **WebSocket 기반 실시간 이벤트 처리 구조**로 설계한다.

---

### 9.1 기능 개요

- 산책 중 사용자의 위치를 기반으로 블록 점유/탈취가 즉시 반영되어야 함
- 동일 산책 세션 내 여러 기기에서 접속할 수 있으므로 walkId 단위 세션 관리가 필요
- 위치 정보 외에는 서버가 모든 판정을 담당하여 치팅 가능성을 차단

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

### 9.4 이벤트 데이터 적용 방식

8장에서 정의한 `type-data` 공통 Envelope을 그대로 사용하되, 각 이벤트별 데이터 필드를 아래와 같이 고정한다.

- `LOCATION_UPDATE`: `lat`, `lng`, `accuracy`, `reportedAt`
- `BLOCK_OCCUPIED`: `blockId`, `dogId`, `occupiedAt`, `scoreDelta`
- `BLOCK_TAKEN`: `blockId`, `previousOwnerDogId`, `takenAt`
- `BLOCKS_SYNC`: `blocks[]` (블록 ID, 소유자, 점유 시각)

데이터 계약을 명확히 함으로써 실시간 이벤트가 REST 리소스(산책, 블록)와 자연스럽게 동기화된다.

---

## 10. 페이지네이션 설계

본 프로젝트에서는 모든 목록 API에 동일한 페이지네이션 방식을 적용하지 않고,

**데이터 성격과 사용자 경험(UI)에 따라 페이지네이션 전략을 분리**하여 설계하였다.

페이지네이션은 단순한 조회 방식이 아니라,

**성능, UX, 데이터 접근 패턴에 직접적인 영향을 주는 설계 요소**라고 판단하였다.

---

### 10.1 Offset Pagination 적용 영역

다음과 같은 도메인에는 **Offset Pagination**을 적용한다.

- 산책 기록 목록
- 캘린더 기반 조회 화면
- 특정 날짜 또는 위치로의 직접 접근이 필요한 목록

### Offset Pagination 선택 이유

- 사용자가 **특정 위치(페이지/날짜)로 직접 이동**하는 UX가 중요
- 전체 데이터 규모가 상대적으로 제한적
- 페이지 번호 기반 탐색이 자연스러운 화면 구성

---

### 10.2 Cursor Pagination 적용 영역 (랭킹 스크롤 전용)

랭킹 도메인은 다음과 같은 특성을 가진다.

- 전체 데이터를 **순차적으로 스크롤하며 탐색**
- 데이터 규모가 커질 가능성이 높음
- 앞 순위부터 차례로 조회되는 패턴이 일반적
- 특정 페이지로 직접 이동하는 요구가 낮음

### Cursor Pagination 적용 대상

- 개인 랭킹 전체 조회
- 지역 랭킹 전체 조회
- 지역 기여도 랭킹 전체 조회
- 무한 스크롤 기반 랭킹 UI

---

### 10.3 Cursor Pagination 설계 개념

- 클라이언트는 마지막으로 조회한 데이터의 기준값(cursor)을 서버에 전달
- 서버는 해당 cursor 이후의 데이터만 조회하여 반환
- 응답에는 다음 요청에 사용할 새로운 cursor 정보 포함
- 더 이상 조회할 데이터가 없는 경우, 다음 cursor는 `null` 처리

---

### 10.4 Cursor Pagination 선택 이유

- Offset Pagination 대비 **대용량 데이터 조회 성능이 안정적**
- 페이지 이동이 아닌 **연속 스크롤 UX에 적합**
- 중간 데이터 삽입/삭제 시에도 순서 왜곡이 적음
- 랭킹 도메인의 **순차 탐색 특성**과 자연스럽게 부합

---

### 10.5 Cursor Pagination의 제약 사항

- 특정 페이지로의 직접 이동이 어려움
- 정렬 기준 변경 시 cursor 재설계 필요
- cursor 값의 의미를 명확히 정의해야 함

---

### 10.6 Pagination 비교

| 항목 | Offset Pagination | Cursor Pagination |
| --- | --- | --- |
| 기본 방식 | `page / size` 기반 | 마지막 조회 기준값(cursor) 기반 |
| 조회 방식 | OFFSET + LIMIT | WHERE + 정렬 조건 |
| 특정 위치 이동 | 가능 (페이지 번호 이동) | 불가능 |
| 무한 스크롤 적합성 | 낮음 | 높음 |
| 대용량 데이터 성능 | 데이터가 커질수록 성능 저하 | 데이터 규모에 상대적으로 안정적 |
| 중간 데이터 변경 영향 | 삽입/삭제 시 결과 왜곡 가능 | 상대적으로 영향 적음 |
| 정렬 기준 변경 | 자유로움 | cursor 재설계 필요 |
| 구현 복잡도 | 낮음 | 상대적으로 높음 |
| UX 적합 사례 | 캘린더, 기록 목록 | 랭킹, 피드, 타임라인 |

### 설계 관점에서의 판단 기준

- **Offset Pagination**
    - 사용자가 특정 날짜나 페이지로 직접 이동해야 하는 화면에 적합
    - 데이터 규모가 제한적이거나 조회 빈도가 낮은 도메인에 적합
- **Cursor Pagination**
    - 순차 탐색이 중심이 되는 UI에 적합
    - 데이터 규모가 커질 가능성이 높은 도메인에 적합
    - 무한 스크롤 UX와 자연스럽게 결합 가능

### 10.7 설계 요약

- 페이지네이션 방식은 **기술적 일관성보다 사용자 경험과 데이터 특성**을 우선하여 선택
- 랭킹 도메인은 **Cursor Pagination 단일 전략** 적용
- 기록/캘린더 도메인은 **Offset Pagination 유지**

## 11. API 버저닝 설계

본 프로젝트는 **API 변경으로 인한 기존 클라이언트 영향 최소화**와  
**장기적인 유지보수 및 확장성 확보**를 위해 명시적인 API 버저닝 전략을 적용한다.

---

### 11.1 버저닝 도입 이유

서비스가 확장되면서 다음과 같은 변경이 발생할 수 있다.

- 응답 구조 변경
- 비즈니스 규칙 수정
- 신규 기능 추가로 인한 API 의미 변화

이러한 변경이 기존 클라이언트에 영향을 주지 않도록  
**API 버전을 분리하여 관리**하는 것이 필요하다고 판단하였다.

---

### 11.2 버저닝 방식

본 프로젝트는 **URL Path 기반 버저닝**을 사용한다.

예시
- `/api/v1/walks`
- `/api/v2/walks`
- `/api/v3/rankings`

URL 기반 버저닝은  
API 구조를 직관적으로 표현할 수 있고,  
문서화·디버깅·운영 측면에서 관리가 용이하다는 장점이 있다.

---

### 11.3 버전 관리 원칙

- **하위 호환이 깨지는 변경(Breaking Change)** 이 발생할 경우에만 버전 증가
- 성능 개선, 내부 로직 변경, 필드 추가 등은 기존 버전 유지
- 구버전 API는 일정 기간 유지 후 점진적으로 제거

---

### 11.4 설계 요약

- API는 URL Path 기반으로 버저닝
- 버전 증가는 최소화하여 관리 비용 절감
- 클라이언트 안정성을 최우선으로 고려한 설계



## 12. 참고 자료 (Reference)

- REST API 설계 모범 사례 – Microsoft Learn
  https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design
- HTTP 상태 코드 정의 – MDN Web Docs
  https://developer.mozilla.org/ko/docs/Web/HTTP/Status
- WebSocket 개요 – MDN Web Docs
  https://developer.mozilla.org/ko/docs/Web/API/WebSockets_API
