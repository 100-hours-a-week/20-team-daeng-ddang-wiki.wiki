# API 설계서
[API 설계서](https://docs.google.com/spreadsheets/d/1bLjLezC4-XIqviSz4H0t9BAwv7pYo1nnQeeSBlXi0kA/edit?gid=1352995101#gid=1352995101)

# REST API 및 설계 근거 정리
[REST API 및 설계 근거 정리](https://github.com/100-hours-a-week/20-team-daeng-ddang-wiki/wiki/2%EB%8B%A8%EA%B3%84-REST-API-%EB%B0%8F-%EC%84%A4%EA%B3%84-%EA%B7%BC%EA%B1%B0-%EC%A0%95%EB%A6%AC)

# 전체 API 엔드포인트 목록

본 문서는 프로젝트에서 사용되는 **전체 API 엔드포인트를 도메인별로 정리**한 문서입니다.  

---
# API 엔드포인트 도메인별 정리 (v3)

---

## 1. Auth (인증 / 인가)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/auth` | 카카오 OAuth 인가 페이지로 303 Redirect, 로그인 플로우 시작 |
| POST | `/api/v3/auth/login` | 카카오 authorization code로 로그인 처리 (access token, 신규 여부 반환) |
| POST | `/api/v3/auth` | Refresh Token 기반 Access Token 재발급 |
| POST | `/api/v3/auth/logout` | Access Token 만료 처리 및 로그아웃 |

---

## 2. Dogs (반려견 도메인)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/dogs` | 반려견 기본 정보 등록 |
| GET | `/api/v3/dogs/breeds` | 강아지 종 전체 조회 또는 키워드 검색 |
| GET | `/api/v3/dogs/regions` | 지역 목록 조회 (시/도 또는 하위 지역) |

---

## 3. Me (마이페이지 / 사용자 자원)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/me` | 마이페이지 메인 요약 정보 |
| GET | `/api/v3/me/userInfo` | 사용자 프로필 조회 |
| DELETE | `/api/v3/me/userInfo` | 회원 탈퇴 |
| GET | `/api/v3/me/dogs` | 내 반려견 목록 조회 |
| PATCH | `/api/v3/me/dogs` | 반려견 정보 수정 |
| DELETE | `/api/v3/me/dogs` | 반려견 삭제 |
| GET | `/api/v3/me/achievements` | 업적 목록 조회 |
| GET | `/api/v3/me/recaps` | 리캡 목록 조회 |
| GET | `/api/v3/me/recaps/{recapId}` | 리캡 상세 조회 |

---

## 4. Rankings (랭킹 / 집계 도메인)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/rankings/dogs/summary` | 개인 랭킹 요약 (내 순위 + 상위 + 인근) |
| GET | `/api/v3/rankings/dogs` | 개인 랭킹 전체 목록 (커서 기반) |
| GET | `/api/v3/rankings/regions/summary` | 지역 랭킹 요약 |
| GET | `/api/v3/rankings/regions` | 지역 랭킹 전체 목록 |
| GET | `/api/v3/rankings/regions/contributions` | 지역 기여도 랭킹 (요약 / 전체) |

---

## 5. Presigned URL (파일 업로드)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/presigned-url` | 업로드 컨텍스트 기반 S3 Presigned URL 발급 |

---

## 6. Walks (산책 세션 / 실시간 도메인)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/walks` | 산책 시작 |
| POST | `/api/v3/walks/{walkId}/end` | 산책 종료 및 결과 보고 |
| GET | `/api/v3/walks/{walkId}/blocks` | 현재 점유 중 블록 조회 |

### 6-1. 산책 중 분석 / 미션

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/walks/{walkId}/expressions` | 표정 분석 동기 처리 |
| POST | `/api/v3/walks/{walkId}/expressions/jobs` | 표정 분석 비동기 Job 생성 |
| GET | `/api/v3/walks/{walkId}/expressions` | 비동기 표정 분석 상태 조회 |
| POST | `/api/v3/walks/{walkId}/diaries` | 산책 종료 후 일지 작성 |
| POST | `/api/v3/walks/{walkId}/missions` | 돌발 미션 기록 생성 |
| POST | `/api/v3/walks/{walkId}/missions/analysis` | 돌발 미션 즉시 분석 |
| POST | `/api/v3/walks/{walkId}/missions/analysis/jobs` | 돌발 미션 분석 비동기 Job |
| GET | `/api/v3/walks/{walkId}/missions/analysis/jobs/{jobId}` | 미션 분석 Job 상태 조회 |
| GET | `/api/v3/walks/{walkId}/missions/analysis` | 돌발 미션 분석 결과 조회 |

---

## 7. Footprints (발자국 페이지 전용 Read API)

| Method | Endpoint | 설명 |
|------|---------|-----|
| GET | `/api/v3/footprints/diaries/{walkDiaryId}` | 산책일지 상세 (산책 정보) |
| GET | `/api/v3/footprints/diaries/{walkDiaryId}/expressions` | 산책일지의 표정 분석 결과 |
| GET | `/api/v3/footprints/diaries/{walkDiaryId}/images` | 산책 이미지 목록 |
| GET | `/api/v3/footprints` | 연/월 기준 산책·헬스케어 캘린더 |
| GET | `/api/v3/footprints/dates/{date}` | 특정 날짜의 산책·헬스케어 목록 |
| GET | `/api/v3/footprints/healthcares/{healthcareId}` | 헬스케어 결과 상세 |

---

## 8. Healthcares (헬스케어 분석 도메인)

| Method | Endpoint | 설명 |
|------|---------|-----|
| POST | `/api/v3/healthcares` | 헬스케어 즉시 분석 (동기) |
| POST | `/api/v3/healthcares/jobs` | 헬스케어 비동기 Job 생성 |
| GET | `/api/v3/healthcares/jobs/{jobId}` | 헬스케어 분석 Job 상태 조회 |
| GET | `/api/v3/healthcares/{healthcareId}` | 헬스케어 결과 상세 |
| POST | `/api/v3/healthcares/chat/sessions` | 수의사 챗봇 세션 생성 |
| POST | `/api/v3/healthcares/chat` | 챗봇 메시지 전송 |

---

## 9. WebSocket (실시간 산책 / 땅따먹기)

| 방향 | 이벤트 / Endpoint | 설명 |
|----|------------------|-----|
| CONNECT | `/ws/walks?walkId=` | 산책 세션 WebSocket 연결 |
| Client → Server | `LOCATION_UPDATE` | 실시간 위치 전송 |
| Server → Client | `BLOCK_OCCUPIED` | 블록 점유 성공 |
| Server → Client | `BLOCK_OCCUPY_FAILED` | 점유 실패 |
| Server → Client | `BLOCK_TAKEN` | 블록 탈취 |
| Server → Client | `BLOCKS_SYNC` | 인접 블록 동기화 |
| Server → Client | `WALK_ENDED` | 산책 종료 브로드캐스트 |

---