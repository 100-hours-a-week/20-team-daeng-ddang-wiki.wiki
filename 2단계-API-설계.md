# API 설계서
[API 설계서](https://docs.google.com/spreadsheets/d/1bLjLezC4-XIqviSz4H0t9BAwv7pYo1nnQeeSBlXi0kA/edit?gid=1352995101#gid=1352995101)

# REST API 및 설계 근거 정리
[REST API 및 설계 근거 정리](https://github.com/100-hours-a-week/20-team-daeng-ddang-wiki/wiki/2%EB%8B%A8%EA%B3%84-REST-API-%EB%B0%8F-%EC%84%A4%EA%B3%84-%EA%B7%BC%EA%B1%B0-%EC%A0%95%EB%A6%AC)

# 전체 API 엔드포인트 목록

본 문서는 프로젝트에서 사용되는 **전체 API 엔드포인트를 도메인별로 정리**한 문서입니다.  

---
# API 엔드포인트 도메인별 정리 (v3, 구현 반영)

본 문서는 제공된 **전체 API 엔드포인트 목록(v3)**을 기준으로,
**현재 구현된 경로 변경 사항과 신규 경로만 반영**한 버전입니다.
미구현 항목은 기존 목록을 그대로 유지했습니다.

---
# API 엔드포인트 도메인별 정리 (v3)

---

## 1. Auth (인증 / 인가)

| Method | Endpoint | 설명                                    |
|------|---------|---------------------------------------|
| GET | `/api/v3/auth` | 카카오 OAuth 인가 페이지로 303 Redirect        |
| POST | `/api/v3/auth/login` | 카카오 authorization code 기반 로그인         |
| POST | `/api/v3/auth/token` | Refresh Token 기반 Access Token 재발급     |
| POST | `/api/v3/auth/logout` | 로그아웃 (토큰 무효화)                         |
| GET | `/api/v3/auth/authorize-url` | 카카오 로그인 URL 반환 (신규 / 테스트용)            |
| GET | `/api/v3/auth/callback` | 카카오 authorization code 수신 (신규) / 테스트용 |

---

## 2. Dogs (반려견 / 사전 데이터)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/users/dogs` | 반려견 기본 정보 등록 (기존 `/api/v3/dogs`에서 변경) |
| GET | `/api/v3/dogs/breeds` | 강아지 품종 목록 조회 / 키워드 검색 |
| GET | `/api/v3/users/regions` | 지역 목록 조회 (parentId 기반 계층 구조, 기존 `/api/v3/dogs/regions`에서 변경) |

---

## 3. users (내 정보 / 사용자 자원)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/users` | 사용자 기본 정보 등록 (신규) |
| GET | `/api/v3/users` | 마이페이지 메인 요약 정보 |
| GET | `/api/v3/users/me` | 사용자 프로필 조회 (기존 `/api/v3/users/info`에서 변경) |
| PATCH | `/api/v3/users` | 사용자 프로필 수정 (신규) |
| DELETE | `/api/v3/users` | 회원 탈퇴 |
| GET | `/api/v3/users/dogs` | 사용자 반려견 정보 조회 |
| PATCH | `/api/v3/users/dogs` | 사용자 반려견 정보 수정 |
| DELETE | `/api/v3/users/dogs` | 사용자 반려견 삭제 |
| GET | `/api/v3/users/achievements` | 사용자 업적 목록 조회 |
| GET | `/api/v3/users/recaps` | 사용자 리캡 목록 조회 |
| GET | `/api/v3/users/recaps/{recapId}` | 사용자 리캡 상세 조회 |

---

## 4. Rankings (랭킹 / 집계 도메인)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/rankings/dogs/summary` | 개인 랭킹 요약 |
| GET | `/api/v3/rankings/dogs` | 개인 랭킹 전체 목록 (커서 기반) |
| GET | `/api/v3/rankings/regions/summary` | 지역 랭킹 요약 |
| GET | `/api/v3/rankings/regions` | 지역 랭킹 전체 목록 |
| GET | `/api/v3/rankings/regions/contributions` | 지역 기여도 랭킹 |

---

## 5. Presigned URL (파일 업로드)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/presigned-url` | 업로드 컨텍스트 기반 Presigned URL 발급 |

---

## 6. Walks (산책 세션)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/walks` | 산책 시작 |
| POST | `/api/v3/walks/{walkId}` | 산책 종료 |
| GET | `/api/v3/walks/{walkId}` | 산책 단건 조회 |
| GET | `/api/v3/walks/{walkId}/blocks` | 현재 점유 중 블록 조회 |

---

### 6-1. Walks - 표정 분석 / 미션

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/walks/{walkId}/expressions/analysis` | 표정 분석 동기 처리 (기존 `/api/v3/walks/{walkId}/expressions`에서 변경) |
| POST | `/api/v3/walks/{walkId}/expressions/jobs` | 표정 분석 비동기 Job 생성 |
| GET | `/api/v3/walks/{walkId}/expressions/jobs/{jobId}` | 표정 분석 Job 상태 조회 |
| POST | `/api/v3/walks/{walkId}/diaries` | 산책 일지 작성 |
| POST | `/api/v3/walks/{walkId}/missions` | 돌발 미션 기록 생성 |
| POST | `/api/v3/walks/{walkId}/missions/analysis` | 돌발 미션 분석(동기) |
| POST | `/api/v3/walks/{walkId}/missions/analysis/jobs` | 미션 분석 비동기 Job 생성 |
| GET | `/api/v3/walks/{walkId}/missions/analysis/jobs/{jobId}` | 미션 분석 Job 상태 조회 |
| GET | `/api/v3/walks/{walkId}/missions/analysis` | 미션 분석 결과 조회 |

---

## 7. Footprints (발자국 / 조회 전용)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/footprints` | 연/월 기준 산책·헬스케어 캘린더 |
| GET | `/api/v3/footprints/dates/{date}` | 특정 날짜 기록 조회 |
| GET | `/api/v3/footprints/diaries/{walkDiaryId}` | 산책일지 상세 |
| GET | `/api/v3/footprints/diaries/{walkDiaryId}/expressions` | 표정 분석 결과 |
| GET | `/api/v3/footprints/diaries/{walkDiaryId}/images` | 산책일지 산책 이미지 목록 조회 |
| GET | `/api/v3/footprints/healthcares/{healthcareId}` | 헬스케어 결과 상세 조회|

---

## 8. Healthcares (헬스케어 분석)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/healthcares` | 헬스케어 즉시 분석 |
| POST | `/api/v3/healthcares/jobs` | 헬스케어 비동기 Job 생성 |
| GET | `/api/v3/healthcares/jobs/{jobId}` | 헬스케어 Job 상태 조회 |
| GET | `/api/v3/healthcares/{healthcareId}` | 헬스케어 결과 상세 |
| POST | `/api/v3/healthcares/chat/sessions` | 수의사 챗봇 세션 생성 |
| POST | `/api/v3/healthcares/chat` | 챗봇 메시지 전송 |

---

## 9. WebSocket (실시간 산책 / 땅따먹기)

| 방향 | Endpoint / Event | 설명 |
|----|------------------|-----|
| CONNECT | `/ws/walks` | 산책 세션 WebSocket 연결 (기존 `/ws/walks?walkId=`에서 변경) |
| Client → Server | `/app/walks/{walkId}/location` | LOCATION_UPDATE 전송 (신규) |
| Server → Client | `/topic/walks/{walkId}` | 실시간 이벤트 브로드캐스트 (신규) |
| Server → Client | `CONNECTED` | 연결 완료 이벤트 (신규) |
| Server → Client | `BLOCK_OCCUPIED` | 블록 점유 성공 |
| Server → Client | `BLOCK_OCCUPY_FAILED` | 블록 점유 실패 |
| Server → Client | `BLOCK_TAKEN` | 블록 탈취 |
| Server → Client | `BLOCKS_SYNC` | 인접 블록 동기화 |
| Server → Client | `WALK_ENDED` | 산책 종료 브로드캐스트 |
| Server → Client | `ERROR` | 에러 이벤트 |

---

## 10. Blocks (블록 조회)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/blocks` | 주변 블록 조회 |

---

## 11. Regions (지역)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/regions` | 지역 단건 조회 (query: regionId) |

---

## 12. Missions (미션 카탈로그)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/missions` | 미션 목록 조회 |

---

