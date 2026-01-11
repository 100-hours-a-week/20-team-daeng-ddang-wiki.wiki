# REST API 설계 근거 및 Best Practice 정리

본 문서는 본 프로젝트에서 설계한 REST API에 대해  
**왜 이런 방식으로 설계했는지**, 그리고 **REST 아키텍처 관점에서 어떤 원칙을 적용했는지**를 정리한 문서입니다.  

## 1. HTTP Method 설계 기준

본 프로젝트에서는 **리소스의 상태 변화 목적**과  
**멱등성(Idempotency) 여부**를 기준으로 HTTP Method를 명확히 구분하여 사용했습니다.

---

### 1.1 GET
- **리소스 조회 전용**
- 서버의 상태를 변경하지 않음
- 동일 요청을 여러 번 수행해도 결과가 동일한 **멱등(Idempotent)** 특성 유지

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
- **멱등(Idempotent) 특성 유지**
  - 동일 요청을 여러 번 수행해도 최종 상태는 동일

> 본 프로젝트에서는  
> "전체 리소스를 덮어쓰는 수정" 시나리오가 제한적이어서 PUT 사용 빈도는 낮지만,  
> REST 원칙에 따라 명확히 구분하여 사용 가능하도록 설계 기준을 정의한다.

**사용 예시**
- (확장 가능 시나리오)
  - 산책 설정 전체 변경: `PUT /api/walks/{walkId}/settings`
  - 강아지 프로필 전체 수정: `PUT /api/me/dogs/{dogId}`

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
## 6. 비동기 처리(Job) 설계

본 프로젝트에서는 **AI 분석 계열 기능**을 중심으로 비동기 처리 구조(Job 기반)를 도입했습니다.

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

```text
Client → Job 생성 요청
Client ← jobId 반환
Client → Job 상태 조회
Client → 결과 조회 API
```

### 6.2 Job 상태 정의
상태 | 설명
-- | --
QUEUED | 작업 대기
PROCESSING | 분석 진행 중
SUCCEEDED | 분석 완료
FAILED | 분석 실패

## 7. REST API와 WebSocket 역할 분리

본 프로젝트는 **REST API와 WebSocket의 책임을 명확히 분리**하여 설계하였다.

### 7.1 REST API의 역할

REST API는 **상태를 저장하고 조회하는 용도**로 사용한다.

- 산책 시작 / 종료
- 산책 결과 저장
- 산책일지 작성 및 조회
- AI 분석 결과 조회
- 사용자, 강아지, 랭킹, 업적 등 도메인 리소스 관리

REST API는 **항상 현재 상태를 표현하는 리소스 조회**에 집중하며,  
실시간성이 요구되지 않는 모든 기능을 담당한다.

---

### 7.2 WebSocket의 역할

WebSocket은 **산책 중 실시간 상호작용이 필요한 기능**에만 사용한다.

- 실시간 위치 전송
- 땅따먹기 블록 점유 / 탈취 이벤트
- 주변 블록 상태 동기화
- 산책 진행 중 이벤트 브로드캐스트

WebSocket을 통해 **빈번한 위치 업데이트를 HTTP 요청으로 처리하지 않음으로써**
네트워크 비용과 서버 부하를 줄였다.

---

### 7.3 REST + WebSocket 분리 설계 이유

| 구분 | REST API | WebSocket |
|----|----|----|
| 목적 | 상태 저장 및 조회 | 실시간 이벤트 처리 |
| 통신 방식 | 요청-응답 | 지속 연결 |
| 사용 시점 | 산책 전/후 | 산책 중 |
| 확장성 | 높음 | 실시간 처리에 특화 |

이 분리를 통해 **각 통신 방식의 장점을 최대한 활용**하도록 설계했다.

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
|----|----|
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
이 구조를 통해 프론트엔드는 type 기준으로 명확하게 UI 상태를 갱신할 수 있다.

## 9. 땅따먹기(WebSocket) 설계

땅따먹기 기능은 산책 중 사용자 간 상호작용이 즉각적으로 발생하는 도메인이므로,
REST API가 아닌 **WebSocket 기반 실시간 이벤트 처리 구조**로 설계하였다.

---

### 9.1 WebSocket을 선택한 이유

- 산책 중 위치 정보가 **짧은 주기로 지속적으로 전송됨**
- 블록 점유 / 탈취 결과를 **즉시 다른 사용자에게 전파**해야 함
- HTTP Polling 방식은 네트워크 비용 및 지연이 큼

따라서 본 기능은 REST API가 아닌 **상태 기반 실시간 통신(WebSocket)** 이 적합하다고 판단하였다.

---

### 9.2 기본 설계 개념

- WebSocket 연결은 **산책 단위(walkId)** 로 관리
- 클라이언트는 위치만 전송
- 블록 점유 / 탈취 여부는 **서버가 판단**
- 결과는 이벤트로 브로드캐스트

> 클라이언트는 “요청자”가 아니라 “상태 전달자” 역할만 수행한다.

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

## 10. 산책 종료 API 설계

산책 종료는 하나의 명확한 상태 전환 이벤트이므로  
**REST API 기반의 명시적 종료 요청**으로 설계하였다.

### 10.1 산책 종료 API

POST /api/walks/{walkId}/end

#### 설계 이유
- 산책 종료는 산책 리소스의 상태를 변경하는 행위이므로 POST 사용
- 종료 시점에 여러 후처리 작업이 연쇄적으로 발생하지만,
  클라이언트가 이를 직접 제어할 필요는 없다고 판단
- 단일 API 호출로 산책 종료를 표현하고,
  이후 작업은 서버 내부 책임으로 분리

---

### 10.2 산책 종료 후 자동 처리 작업

산책 종료 시 다음 작업들이 **자동으로 트리거**된다.

- 돌발 미션 분석 요청
- 땅따먹기 점수 확정 및 반영
- 업적 달성 여부 계산
- 산책 결과 저장

#### 설계 이유
- 클라이언트가 개별 API를 순차 호출할 경우
  실패 처리 및 상태 불일치 위험이 큼
- 산책 종료라는 도메인 이벤트에 종속된 작업으로 판단하여
  서버 내부 트랜잭션 흐름으로 처리

> 위 작업들은 **별도의 공개 API로 제공하지 않는다.**

---

## 11. 돌발 미션 API 설계 근거

돌발 미션은 산책 중 기록되고,  
**산책 종료 시점에 일괄 분석되는 도메인**으로 설계하였다.

---

### 11.1 돌발 미션 기록 생성

POST /api/walks/{walkId}/missions

#### 설계 이유
- 산책(walk)의 하위 리소스로서 mission_record를 생성
- 산책 중 촬영된 영상 정보를 저장하는 목적
- 분석은 즉시 수행하지 않음 (산책 종료 시 처리)

---

### 11.2 돌발 미션 분석 요청

POST /api/walks/{walkId}/missions/analysis

#### 설계 이유
- 분석 행위는 기존 리소스에 대한 **연산 요청**
- 분석 결과는 기존 mission_record를 업데이트하지만,
  분석 행위 자체는 새로운 작업이므로 POST 사용
- 내부적으로는 동기/비동기 방식 모두 확장 가능하도록 설계

---

### 11.3 돌발 미션 결과 조회

GET /api/walks/{walkId}/missions/analysis

#### 설계 이유
- 분석 결과는 조회 전용 리소스
- 산책 단위 결과를 한 번에 조회하도록 단순화
- 클라이언트는 분석 상태를 직접 관리하지 않아도 됨

---

## 12. 비동기 분석 확장 설계

AI 분석 계열 기능은 처리 시간이 길고 외부 의존성이 크기 때문에  
**Job 기반 비동기 처리로 확장 가능하도록 설계**하였다.

---

### 12.1 비동기 Job API 패턴

- Job 생성: `POST /api/{domain}/jobs`
- Job 상태 조회: `GET /api/{domain}/jobs/{jobId}`

#### 설계 이유
- 동기 처리 시 HTTP 타임아웃 위험
- 외부 AI API 장애 시 서비스 영향 최소화
- 작업 상태 추적 및 재시도 구조 확보

---

### 12.2 Job 테이블을 즉시 도입하지 않은 이유

- 현재 단계에서는 API 설계 과제 목적이므로
  **논리적 Job 개념만 정의**
- 실제 구현 단계에서 Redis / DB 기반 Job 테이블 도입 가능
- 설계 시점에서는 API 형태와 책임 분리만 명확히 하는 것을 우선

---

## 13. 에러 응답 설계 원칙

모든 에러 응답은 공통 Response 구조를 따른다.

```json
{
  "message": "에러에 대한 사용자 친화적 메시지",
  "data": null
}
```
설계 이유
- 프론트엔드에서 성공/실패 응답을 동일한 방식으로 처리 가능
- HTTP Status Code는 기계적 판단
- message는 사용자 또는 UI 노출 목적

## 14. REST API 설계 정리

본 프로젝트의 REST API 설계는 다음과 같은 핵심 원칙을 기준으로 설계되었다.

### 14.1 HTTP Method 의미 준수
- 리소스 조회는 GET
- 리소스 생성 및 상태 전이는 POST
- 리소스의 부분 수정은 PATCH
- 리소스 삭제는 DELETE
- HTTP Method의 의미를 흐리지 않도록 동작을 URL에 포함하지 않음

### 14.2 명사 기반 URL 설계
- URL에는 동사를 사용하지 않고 리소스 명사만 사용
- 행위의 의미는 HTTP Method로 표현
- 상위-하위 리소스 관계는 URL 계층 구조로 표현

예시:
- `/api/walks/{walkId}/missions`
- `/api/walks/{walkId}/blocks`

### 14.3 상태 변경의 서버 책임 원칙
- 클라이언트는 요청 의도만 전달
- 실제 상태 판단 및 변경 로직은 서버에서 수행
- 산책 종료 후 후속 처리(돌발 미션 분석, 점수 반영, 업적 계산 등)는
  별도 API 호출 없이 서버 내부 로직으로 처리

### 14.4 비동기 처리의 명확한 분리
- AI 분석과 같이 처리 시간이 긴 작업은 Job 개념으로 분리
- Job 생성과 상태 조회 API를 분리 설계
- 동기/비동기 전환이 가능하도록 확장성 고려

### 14.5 REST API와 WebSocket 역할 분리
- REST API: 상태 저장 및 조회 중심
- WebSocket: 산책 중 실시간 이벤트 처리
- 실시간성이 요구되지 않는 기능은 REST API로 처리

이를 통해 본 프로젝트는  
**REST 아키텍처의 일관성, 확장성, 책임 분리 원칙을 유지하면서**  
서비스 특성에 맞는 통신 방식을 선택하였다.

## 15. 참고 자료 (Reference)

- REST API 설계 모범 사례 – Microsoft Learn
  https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design

- HTTP 상태 코드 정의 – MDN Web Docs 
  https://developer.mozilla.org/ko/docs/Web/HTTP/Status

- WebSocket 개요 – MDN Web Docs
  https://developer.mozilla.org/ko/docs/Web/API/WebSockets_API