# API 설계서
[API 설계서](https://docs.google.com/spreadsheets/d/1bLjLezC4-XIqviSz4H0t9BAwv7pYo1nnQeeSBlXi0kA/edit?gid=1352995101#gid=1352995101)

# REST API 및 설계 근거 정리
[REST API 및 설계 근거 정리](https://github.com/100-hours-a-week/20-team-daeng-ddang-wiki/wiki/2%EB%8B%A8%EA%B3%84-REST-API-%EB%B0%8F-%EC%84%A4%EA%B3%84-%EA%B7%BC%EA%B1%B0-%EC%A0%95%EB%A6%AC)

# 전체 API 엔드포인트 목록

본 문서는 프로젝트에서 사용되는 **전체 API 엔드포인트를 도메인별로 정리**한 문서입니다.  

---

## 1. 인증 / 사용자 (Auth)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Auth | GET | `/api/auth` | 카카오 OAuth 로그인 요청 (Redirect) |
| Auth | POST | `/api/auth/login` | 카카오 로그인 (인가 코드 기반) |
| Auth | POST | `/api/auth` | Access Token 재발급 (Refresh Token) |
| Auth | POST | `/api/auth/logout` | 로그아웃 |

---

## 2. 강아지 (Dog)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Dog | POST | `/api/dogs` | 강아지 정보 등록 |
| Dog | GET | `/api/me/dogs` | 내 강아지 정보 조회 |
| Dog | PATCH | `/api/me/dogs` | 내 강아지 정보 수정 |
| Dog | DELETE | `/api/me/dogs` | 내 강아지 정보 삭제 |

---

## 3. 메타 정보 (Breed / Region)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Breed | GET | `/api/breeds` | 강아지 종 목록 조회 |
| Region | GET | `/api/regions` | 지역 목록 조회 |

---

## 4. 마이페이지 (MyPage)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| MyPage | GET | `/api/me` | 마이페이지 메인 정보 조회 |
| MyPage | GET | `/api/me/userInfo` | 사용자 정보 조회 |
| MyPage | DELETE | `/api/me/userInfo` | 사용자 탈퇴 |
| MyPage | GET | `/api/me/achievements` | 사용자 업적 목록 조회 |
| MyPage | GET | `/api/me/recaps` | 리캡 목록 조회 |
| MyPage | GET | `/api/me/recaps/{recapId}` | 리캡 상세 조회 |

---

## 5. 랭킹 (Ranking)

### 5-1. 개인 랭킹

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Ranking | GET | `/api/rankings/dogs/summary` | 개인 랭킹 요약 조회 |
| Ranking | GET | `/api/rankings/dogs` | 개인 랭킹 전체 조회 (페이징) |

### 5-2. 지역 랭킹

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Ranking | GET | `/api/rankings/regions/summary` | 지역 랭킹 요약 조회 |
| Ranking | GET | `/api/rank/regions` | 지역 랭킹 전체 조회 |

### 5-3. 지역 기여도 랭킹

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Ranking | GET | `/api/rankings/regions/contributions/summary` | 지역 기여도 랭킹 요약 |
| Ranking | GET | `/api/rankings/regions/contributions` | 지역 기여도 랭킹 전체 조회 |

---

## 6. 파일 업로드 (Upload)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Upload | POST | `/api/uploads/presigned-url` | S3 Presigned URL 발급 |

---

## 7. 산책 (Walk)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Walk | POST | `/api/walks` | 산책 시작 |
| Walk | POST | `/api/walks/{walkId}/end` | 산책 종료 |
| Walk | GET | `/api/walks/{walkId}/blocks` | 현재 점유 블록 조회 |

---

## 8. 산책일지 (Walk Diary)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Diary | POST | `/api/diaries` | 산책일지 작성 |
| Diary | GET | `/api/diaries/{walkDiaryId}` | 산책일지 조회 |
| Diary | GET | `/api/diaries/{walkDiaryId}/expression` | 표정 분석 결과 조회 |
| Diary | GET | `/api/diaries/{walkDiaryId}/images` | 산책 이미지 조회 |
| Diary | GET | `/api/diaries` | 캘린더 기반 기록 조회 |
| Diary | GET | `/api/diaries/{date}` | 날짜별 기록 조회 |

---

## 9. 표정 분석 (Expression)

### 9-1. 동기 처리

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Expression | POST | `/api/expressions/{walkId}` | 표정 분석 요청 (동기) |

### 9-2. 비동기 처리

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Expression | POST | `/api/expressions/jobs/{walkId}` | 표정 분석 Job 생성 |
| Expression | GET | `/api/expressions/jobs/{jobId}` | 표정 분석 Job 상태 조회 |

---

## 10. 헬스케어 (HealthCare)

### 10-1. 동기 처리

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| HealthCare | POST | `/api/healthcare` | 헬스케어 분석 요청 (동기) |

### 10-2. 비동기 처리

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| HealthCare | POST | `/api/healthcare/jobs` | 헬스케어 분석 Job 생성 |
| HealthCare | GET | `/api/healthcare/jobs/{jobId}` | 헬스케어 Job 상태 조회 |
| HealthCare | GET | `/api/healthcare/{healthcareId}` | 헬스케어 결과 조회 |

---

## 11. 수의사 상담 챗봇 (Vet Chat)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| VetChat | POST | `/api/healthcare/chat/sessions` | 상담 세션 생성 |
| VetChat | POST | `/api/healthcare/chat` | 상담 메시지 전송 |

---

## 12. 돌발 미션 (Mission)

| Domain | Method | Endpoint | Description |
|------|--------|----------|-------------|
| Mission | POST | `/api/walks/{walkId}/missions` | 돌발 미션 기록 생성 |
| Mission | POST | `/api/walks/{walkId}/missions/analysis` | 돌발 미션 분석 (동기) |
| Mission | POST | `/api/walks/{walkId}/missions/analysis/jobs` | 돌발 미션 분석 Job 생성 |
| Mission | GET | `/api/walks/{walkId}/missions/analysis/jobs/{jobId}` | 돌발 미션 Job 상태 조회 |
| Mission | GET | `/api/walks/{walkId}/missions/analysis` | 돌발 미션 분석 결과 조회 |

---

## 13. WebSocket – 산책 실시간 처리

| Domain | Type | Endpoint / Event | Description |
|------|------|-----------------|-------------|
| Walk WS | CONNECT | `/ws/walks?walkId=` | 산책 WebSocket 연결 |
| Walk WS | EVENT | `LOCATION_UPDATE` | 위치 정보 전송 |
| Walk WS | EVENT | `BLOCK_OCCUPIED` | 블록 점유 성공 |
| Walk WS | EVENT | `BLOCK_OCCUPY_FAILED` | 블록 점유 실패 |
| Walk WS | EVENT | `BLOCK_TAKEN` | 블록 탈취 |
| Walk WS | EVENT | `BLOCKS_SYNC` | 주변 블록 상태 동기화 |
| Walk WS | EVENT | `WALK_ENDED` | 산책 종료 이벤트 |

---