# REST API 설계 근거 및 Best Practice 정리

본 문서는 본 프로젝트에서 설계한 REST API에 대해  
**왜 이런 방식으로 설계했는지**, 그리고 **REST 아키텍처 관점에서 어떤 원칙을 적용했는지**를 정리한 문서입니다.  
3주차 REST API 설계 과제 제출을 목적으로 작성되었습니다.

---

## 1. HTTP Method 설계 기준

본 프로젝트에서는 **리소스의 상태 변화 목적**에 따라 HTTP Method를 명확히 구분하여 사용했습니다.

### 1.1 GET
- **리소스 조회 전용**
- 서버의 상태를 변경하지 않음
- 동일 요청 반복 시 결과가 동일한 **Idempotent** 특성 유지

**사용 예시**
- 마이페이지 조회: `GET /api/me`
- 랭킹 조회: `GET /api/rankings/dogs`

---

### 1.2 POST
- **새로운 리소스 생성**
- 비동기 작업(Job) 생성
- 서버 상태 변경이 발생

**사용 예시**
- 산책 시작: `POST /api/walks`
- 산책일지 작성: `POST /api/diaries`
- 분석 Job 생성: `POST /api/healthcare/jobs`

---

### 1.3 PATCH
- **리소스의 부분 수정**
- 전체 리소스를 덮어쓰지 않고 변경이 필요한 필드만 수정

**사용 예시**
- 강아지 정보 수정: `PATCH /api/me/dogs`

---

### 1.4 DELETE
- **리소스 삭제**
- 논리 삭제(Soft Delete)를 전제로 설계

**사용 예시**
- 사용자 탈퇴: `DELETE /api/me/userInfo`
- 강아지 정보 삭제: `DELETE /api/me/dogs`

---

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
- 산책의 돌발 미션  
  `/api/walks/{walkId}/missions`
- 산책의 블록 정보  
  `/api/walks/{walkId}/blocks`

---

### 2.3 Job / 비동기 처리 명확화
- 비동기 처리는 `/jobs` 리소스를 통해 명확히 구분
- 상태 조회는 `GET /jobs/{jobId}` 패턴 사용

**예시**
- 헬스케어 분석 Job 생성  
  `POST /api/healthcare/jobs`
- Job 상태 조회  
  `GET /api/healthcare/jobs/{jobId}`

---

## 3. Request / Response 설계 기준

### 3.1 Request Body
- 생성 / 수정 요청에 필요한 **최소한의 데이터만 전달**
- 인증 정보는 Header(JWT)로 처리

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
- message: 사용자 또는 프론트엔드에서 바로 사용 가능한 메시지
- data: 실제 응답 데이터 (없을 경우 null)

## 4. HTTP Status Code 설계 기준

본 프로젝트에서는 HTTP 상태 코드를 **의미에 맞게 명확히 구분하여 사용**하는 것을 원칙으로 합니다.  
단순히 “에러/성공” 구분이 아니라, **클라이언트가 다음 행동을 판단할 수 있도록** 상태 코드를 설계했습니다.

| Status Code | 사용 기준 |
|------------|----------|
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
- 사용자 메시지와 실제 데이터 분리
- 에러 응답도 동일한 구조 유지

데이터가 없는 경우

```json
{
  "message": "요청에 실패했습니다.",
  "data": null
}
```
