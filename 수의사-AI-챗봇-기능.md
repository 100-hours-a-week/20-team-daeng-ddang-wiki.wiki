## 목차
> - [1. 모델 API 설계](#모델-API-설계)
>    - API 설계 개요
>      - 동기 처리
>      - 고도화 계획
>    - API Endpoint 목록 및 기능 설명
>      - 동기
>      - 고도화 (선택)
>    - Input/Output 형식 명세
>      - Request (JSON)
>      - Response (JSON)
>    - Error Response 명세
>      - 공통 Error Schema
>      - 대표 Error Schema
>    - 역할 및 연동 관계
>      - 역할
>      - 연동 관계
>      - 동작 흐름
>      - 아키텍쳐에서의 위치
>      - 분리 이유 (설계 근거)
>    - API 호출 예시 및 예시 응답
>      - 호출 예시 (동기)
>      - 응답 예시

> - [2. 모델 추론 성능 최적화](#모델-추론-성능-최적화)
>    - 기존 모델 추론 성능 지표
>    - 성능 병목 요소 및 원인
>    - 적용할 최적화 기법의 구체적 계획
>    - 최적화 후 기대 성능 지표
>    - (메모) 측정/검증 방법
>    - (추가메모) 모델 라우팅 규칙: Text-only vs VLM

> - [3. 서비스 아키텍쳐 모듈화](#서비스-아키텍쳐-모듈화)
>    - ㄱ
>    - ㄴ
>    - ㄷ
>    - ㄹ
>    - ㅁ

<br />

# 모델 API 설계

본 수의사 AI 챗봇 모델 API는 사용자의 반려견 관련 질문(텍스트)과 필요 시 반려견 이미지(예: 피부/눈 등)를 입력으로 받아, 수의사 상담 말뭉치/지식 기반의 일반적 안내를 제공한다.

- 본 기능은 진단/진료/처방을 수행하지 않으며, 참고용 정보 제공 및 “병원 내원 권장/응급 판단 가이드(일반적 기준)” 수준의 답변을 목표로 한다.
- 결과는 사용자 Q&A 화면과 헬스케어 페이지 내 상담 버튼 섹션에 활용된다.

<details>
  <summary><strong>API 설계 개요</strong></summary>

-
  <details>
    <summary>동기 처리</summary>

    사용자는 질문을 입력하고 즉시 답변을 받는다(동기).
    
    프론트/백엔드 연동을 단순화하기 위해 1단계에서는 동기 요청-응답 형태를 기본으로 한다.

  </details>

-
  <details>
    <summary>고도화 계획</summary>

    응답 지연이 길어질 경우 **스트리밍(SSE/WebSocket)** 또는 **Job 기반 비동기**로 확장 가능하도록 설계한다.
    
    멀티모달(VLM) 사용 시, 이미지 업로드는 백엔드/스토리지에서 처리하고 Model API에는 `image_url`을 전달한다.

  </details>

</details>

***

<details>
  <summary><strong>API Endpoint 목록 및 기능 설명</strong></summary>

-
  <details>
    <summary>동기</summary>

    | Method | Endpoint | Desciption |
    | --- | --- | --- |
    | POST | `/api/vet/chat` | 사용자 질문(text)과 선택 image URL 을 받아 상담 답변 생성 |
    | GET | `/api/vet/health` | Health check |
    - 사용자 질문 텍스트 수신
    - (선택) 이미지 URL 수신(피부/상처/눈 등)
    - 안전/정책 필터링(의학적 진단·처방 방지, 응급 신호 시 권고 강화)
    - 대화 히스토리(최근 N턴) 기반 맥락 구성
    - VLM(또는 LLM) 추론 수행
    - 답변 + 주의 문구(디스클레이머) + 필요 시 “추가 질문(clarifying)” 반환
  
  </details>

-
  <details>
    <summary>고도화(선택)</summary>

    | Method | Endpoint | Description |
    | --- | --- | --- |
    | POST | `/api/vet/chat/stream` | 답변을 streaming 으로 전송 (SSE, etc..) |
    | POST | `/api/vet/jobs` | 장문 분석/리포트 생성용 Job 생성 |
    | GET | `/api/vet/jobs/{job_id}` | Job 상태 조회 |
    | GET | `/api/vet/jobs/{job_id}/result` | Job 결과 조회 |

  </details>

</details>

---

<details>
  <summary><strong>Input/Output 형식 명세</strong></summary>

-
  <details>
    <summary>Request (JSON)</summary>

    ```jsx
    {
      "conversation_id": "enum",
      "message": {
        "role": "enum",
        "content": "string"
      },
      "image_url": "string",
      "history": [
        { "role": "enum", "content": "enum" },
        { "role": "enum", "content": "string" }
      ],
      "user_context": {
        "dog_age_years": int,
        "dog_weight_kg": int,
        "breed": "string"
      }
    }
    ```

    | Field | Type | Required | Description |
    | --- | --- | --- | --- |
    | conversation_id | string | Yes | 대화 세션 식별자(서버 생성 or 클라 생성) |
    | message | object | Yes | 이번 턴 사용자 메시지 |
    | message.role | enum | Yes | `"user"` 고정 |
    | message.content | string | Yes | 사용자 질문 텍스트 |
    | image_url | string | No | 반려견 관련 이미지(프리사인드 URL) |
    | history | array | No | 이전 대화 기록(최근 N턴) |
    | user_context | object | No | (선택) 반려견 기본 정보/상황(나이, 체중 등) |

  </details>

-
  <details>
    <summary>Response (JSON)</summary>

    ```jsx
    {
      "conversation_id": "string",
      "answered_at": "string(ISO",
      "answer": {
        "content": "string"
      },
      "safety": {
        "disclaimer": "string",
        "urgent_signals": [
          "string",
          "string",
          "string"
        ],
        "urgent_recommendation": "string"
      },
      "followups": [
        "string",
        "string",
        "string"
      ],
      "processing": {
        "latency_ms": int,
        "model_used": "string"
      }
    }
    ```

    - `conversation_id`: 대화 세션 식별자
    - `answered_at`: 응답 생성 시각(서버 생성)
    - `answer.content`: 사용자에게 보여줄 답변 본문
    - (페이지에 문구를 통일해서 박아놔도 된다.)`safety.disclaimer`: 진단/처방이 아님을 명시(필수 권장)
    - (필수아님)`urgent_signals`: 응급 판단에 도움 되는 일반적 경고 신호 목록
    - `followups`: 추가 질문(대화 품질 개선 및 안전성 강화)
    - `processing.latency_ms`: 처리 시간(성능 측정용)
    - `processing.model_used`: 모델 버전/이름

  </details>

</details>

---

<details>
  <summary><strong>Error Response 명세</strong></summary>

-
  <details>
    <summary>공통 Error schema</summary

    ```jsx
    {
      "error": {
        "code": "STRING_CODE",
        "message": "사용자에게 표시될 메시지",
        "details": {}
      }
    }
    ```
  </details>

-
  <details>
    <summary>대표 Error schema</summary

    ```jsx
    {
      "error": {
        "code": "INVALID_INPUT",
        "message": "질문 내용이 비어 있습니다.",
        "details": { "field": "message.content" }
      }
    }

    ```

    (400) INVALID_INPUT

    ```jsx
    {
      "error": {
        "code": "IMAGE_FETCH_FAILED",
        "message": "이미지를 불러오지 못했습니다. 다시 업로드해 주세요.",
        "details": {}
      }
    }

    ```

    (400) IMAGE_FETCH_FAILED

    ```jsx
    {
      "error": {
        "code": "LLM_TIMEOUT",
        "message": "답변 생성 시간이 초과되었습니다. 잠시 후 다시 시도해 주세요.",
        "details": { "timeout_ms": 15000 }
      }
    }

    ```

    (504) LLM_TIMEOUT

    ```jsx
    {
      "error": {
        "code": "RATE_LIMITED",
        "message": "요청이 많아 잠시 후 다시 시도해 주세요.",
        "details": {}
      }
    }

    ```

    (429) RATE_LIMITED
  
  </details>

</details>

--- 
<details>
  <summary><strong>역할 및 연동 관계</strong></summary>

-
  <details>
    <summary>역할</summary>

    수의사 AI 챗봇 Model API는 **상담 응답 생성 전용 컴포넌트**로서, 메인 서비스(백엔드/프론트)에 LLM/VLM 호출 로직이 섞이지 않도록 분리한다.

    - 본 API는 질문(텍스트)과 선택 이미지 입력을 받아,
    - 상담 말뭉치 기반의 일반적 안내를 생성하고,
    - 안전 디스클레이머 및 응급 신호 가이드를 함께 반환한다.

  </details>

-
  <details>
    <summary>연동 관계</summary>

    - **호출 주체**: 메인 Backend API 서버
    (클라이언트가 직접 모델 서버 호출하지 않음)
    - **호출 시점**: 사용자가 헬스케어 페이지에서 “수의사 상담 챗봇”을 열고 질문을 전송할 때

  </details>

-
  <details>
    <summary>동작 흐름</summary>

    - Client(App)에서 질문 입력(선택 이미지 첨부)
    - Backend는 이미지가 있으면 스토리지 저장 후 `image_url` 발급
    - Backend가 Model API(`/api/vet/chat`) 호출
    - Model API가 답변/안전문구/추가질문 반환
    - Backend가 대화 로그를 저장하고 Client에 응답
    - Client는 챗 UI에 답변 표시

  </details>

-
  <details>
    <summary>아키텍쳐에서의 위치</summary>

    ```jsx
    [Client(App)]
      │  (질문 전송 / 이미지 첨부)
      ▼
    [Backend API Server]
      │  (인증/권한, 이미지 업로드 처리, 대화 로그 저장)
      ▼
    [Vet Chatbot Model API]
      │  (VLM/LLM 추론 + 안전 가이드 생성)
      ▼
    [DB] + [Object Storage]
    (chat logs) + (uploaded images)
    ```

  </details>

-
  <details>
    <summary>분리 이유 (설계 근거)</summary>

    - Model Reqeust/Prompt/안전 정책을 챗봇 API로 캡슐화해 서비스 코드 단순화
    - 모델 업데이트(vLLM 적용, 모델 교체, 프롬프트 개선)가 서비스 로직과 분리되어 배포/유지보수 용이

  </details>

</details>

---

<details>
  <summary><strong>API 호출 예시 및 예시 응답</strong></summary>

-
  <details>
    <summary>호출 예시 (동기)</summary>

    ```jsx
    {
      "conversation_id": "conv_01HXYZ...",
      "message": {
        "role": "user",
        "content": "강아지가 귀를 계속 긁는데 진드기일까요?"
      },
      "image_url": "https://storage/.../dog_ear.jpg",
      "history": []
    }
    ```

  </details>

-
  <details>
    <summary>응답 예시</summary>

    ```jsx
    {
      "conversation_id": "conv_01HXYZ...",
      "answered_at": "2026-01-08T15:40:00+09:00",
      "answer": {
        "content": "귀를 지속적으로 긁는 경우 알레르기, 외이도염, 이물질, 진드기 등 다양한 원인이 있을 수 있습니다. 악취/분비물/붉어짐이 동반되면 병원 상담을 권장합니다. 집에서는 면봉 깊숙이 사용하지 말고, 겉부분만 부드럽게 확인해 주세요.",
        "tone": "informative"
      },
      "safety": {
        "disclaimer": "이 답변은 진단이 아닌 참고용 안내입니다. 증상이 심하거나 악화되면 수의사 진료를 받아 주세요.",
        "urgent_signals": ["심한 통증 반응", "피/고름 분비물", "고개를 한쪽으로 계속 기울임"],
        "urgent_recommendation": "위 신호가 있으면 빠른 시일 내 병원 내원을 권장합니다."
      },
      "followups": [
        "귀에서 냄새나 분비물이 보이나요?",
        "언제부터 증상이 시작됐나요?",
        "산책 후 풀숲에 자주 들어갔나요?"
      ],
      "processing": { "latency_ms": 2100, "model_used": "vet_vlm_v1" }
    }
    ```

  </details>

</details>


***

# 모델 추론 성능 최적화

<details>
  <summary><strong>기존 모델 추론 성능 지표</strong></summary>

  측정 대상: `POST /api/vet/chat` (동기), 1회 요청 기준

  (텍스트만 / 텍스트+이미지 두 케이스로 나눠 측정)

  - 텍스트-only 응답시간(p50 / p95): (예) 1.8s / 4.5s
  - 텍스트+이미지(VLM) 응답시간(p50 / p95): (예) 4.5s / 9.0s
  - 토큰 출력 속도(tokens/sec): (예) 20 tok/s
  - GPU 메모리 사용량: (예) 10–14GB(모델 크기/컨텍스트에 따라)
  - 실패율: (예) 429(레이트리밋), 504(타임아웃) 간헐

  > 이번 단계는 “측정 항목/목표/최적화 방향”을 확정하고, 다음주 상세 과제에서 실제 수치를 로그로 확정한다.

</details>

***

<details>
  <summary><strong>성능 병목 요소 및 원인</strong></summary>

  - 컨텍스트 길이(히스토리/프롬프트) 증가
      - 원인: 히스토리/규칙/안전문구가 길수록 프리필(prefill) 비용 증가
      - 증상: p95 급증, 특히 긴 대화에서 지연 증가
  - VLM 이미지 인코딩 비용
      - 원인: 이미지 전처리/인코딩(비전 인코더) + 텍스트 생성 결합
      - 증상: 텍스트-only 대비 지연이 크게 증가
  - 모델 자체 크기 및 서빙 방식
      - 원인: 미최적화 서빙(일반 torch), KV 캐시 비효율, 배치 처리 미흡
      - 증상: GPU 메모리 압박, 동시 요청에서 처리량 저하
  - 외부 API 사용 시 네트워크 지연/레이트 리밋
      - 원인: 외부 LLM/VLM 호출은 네트워크 + rate limit에 민감
      - 증상: 429/타임아웃 발생, 사용자 체감 불안정

</details>

***

<details>
  <summary><strong>적용할 최적화 기법의 구체적 계획</strong></summary>

  ### A. 프롬프트/히스토리 축소(가장 효과 대비 난이도 낮음)

  - 히스토리 **최근 N턴만 유지**(예: 최근 6턴)
  - 시스템 규칙/디스클레이머는 짧은 템플릿으로 고정
  - 입력 길이 제한(너무 긴 질문은 요약 유도)

  기대효과: prefill 시간 감소 → p95 개선

  ### B. 응답 길이 제어 + 템플릿화

  - 답변 최대 토큰 상한 설정(예: 300~500 tokens)
  - “응급 신호/주의 문구/추가 질문”을 구조화된 템플릿으로 생성 유도
        
      (불필요한 장문 방지)
        
  기대효과: 생성 시간 감소 + 비용 안정화

  ### C. 캐싱(반복 질문/정형 답변)

  - FAQ류(예: 구토/설사/귀긁음 등 흔한 질문)는
      - 의미 기반 캐시(간단 버전은 키워드/정규화 캐시로 시작)
  - 같은 이미지 URL에 대한 비전 인코딩 결과를 단기 캐시(가능 시)

  기대효과: 반복 요청에서 지연/비용 감소

  ### D. 서빙 최적화(vLLM 등) / 양자화(가능 시)

  - 자체 호스팅 시:
      - vLLM 적용(PagedAttention/KV 캐시 효율)으로 처리량 개선
      - FP16 기본 + 가능 시 INT8/4bit(정확도 영향 확인 후)
  - 외부 API 사용 시:
      - 모델 선택을 “빠른 모델(일반 상담)” vs “정확 모델(복잡/이미지)”로 분리

  기대효과: 동시 요청 처리량 증가, GPU 메모리/지연 개선

  ### E. 이미지 경로 최적화(VLM 케이스)

  - 이미지 리사이즈/압축 정책(예: 1024px 제한)
  - 이미지가 불필요한 질문은 텍스트-only 경로로 강제(라우팅)
      - 예: “예방접종 일정”은 이미지 불필요 → LLM 라우팅

  기대효과: VLM 호출 비율 감소 → 평균 지연/비용 감소

</details>

***

<details>
  <summary><strong>최적화 후 기대 성능 지표</strong></summary>

  - 텍스트-only p50 / p95
      - Before: (예) 1.8s / 4.5s
      - After 목표: 1.2s / 3.0s
  - 텍스트+이미지(VLM) p50 / p95
      - Before: (예) 4.5s / 9.0s
      - After 목표: 3.0s / 6.5s
  - 429/504 비율
      - After 목표: 1% 미만
  - 처리량
      - vLLM 적용 시 동시 요청에서 throughput 개선(정량 수치는 다음주 측정으로 확정)

</details>

***

<details>
  <summary><strong>(메모) 측정/검증 방법</strong></summary>

  - 케이스를 분리해 전/후 비교
      - 텍스트-only 30개 질문 세트
      - 이미지 포함 30개 질문 세트(동일 해상도/용량)
  - 로그 수집
      - prefill_time / generate_time / total_latency
      - tokens_in/out, 이미지 전처리 시간
  - p50/p95, 실패율(429/504) 비교

</details>

---

<details>
  <summary><strong>(추가메모) 모델 라우팅 규칙: Text-only vs VLM</strong></summary>

  노션에는 일단 추가 해놓음
  [해당 파트 노션 링크](https://www.notion.so/AI-v2-2e2089541f70800f9058ce74db5af5b6?source=copy_link#2e2089541f708026ab98ea4983edbfd5)

</details>

---

# 서비스 아키텍쳐 모듈화

<details>
  <summary>서비스 아키텍처 모듈화</summary>

abcd

</details>


![아키텍처 다이어그램](https://github.com/user-attachments/assets/53262246-c16d-4c6d-97eb-f14223c8b921)

# 챗봇 기능 설계 4주차 과제

# 3단계

## 3-1. 아키텍쳐 설계 원칙

호출 경계

- Client(App/Web)는 Backend(Spring) 만 호출한다.
- Client가 AI 도메인(Orchestrator/vLLM/RAG)을 직접 호출하지 않는다.

저장소 접근 정책 (권한/정합성)

- MySQL/Redis write owner = Backend
- AI 도메인(Orchestrator, Worker, vLLM)은 DB/Redis 직접 write 금지
- AI 도메인은 결과를 Backend로 반환하고, Backend가 저장 및 응답을 통합한다.

대용량 전송 금지

- 이미지/파일 자체를 모듈 간에 직접 전달하지 않고, 참조(image_url) 만 전달한다.
- Backend가 Object Storage에 저장하고 presigned URL을 발급한다.

확장성

- 기본은 동기 요청-응답
- 응답 지연이 길어지면 SSE(WebSocket) 스트리밍 또는 Job 기반 비동기로 확장 가능하도록 계약(스키마)과 모듈 경계를 유지한다.

## 3-2. 모듈화 적용 후 전체 아키텍쳐 개요

### **목표 구조(요약)**

- Backend는 서비스 도메인(인증/권한/로그/저장/클라이언트 응답)에 집중한다.
- AI 도메인은 “답변 생성”에 필요한 **추론 수행**과 (선택) **RAG 검색/컨텍스트 구성**을 담당한다.
- 모델 변경(vLLM 적용, 모델 교체, 프롬프트 변경, RAG 적용/비적용)이 발생해도 Backend 코드는 최소 수정으로 유지한다.

### **구성 요소 목록**

**Service Domain (예: AWS)**

- **Client (App/Web)**
- **Backend API Server (Spring)**
    - 인증/권한
    - 이미지 업로드 처리
    - 대화 로그 저장
    - 최종 응답 포맷 통합
- **MySQL (Service DB)**: 대화 로그/상담 기록 영속 저장 (Backend only)
- **Redis (Cache)**: 세션/레이트리밋/스트리밍 상태 등 캐시 (Backend only)
- **Object Storage (S3)**: 업로드 이미지 저장, DB에는 URL만 저장

**AI Domain (예: GCP 또는 별도)**

- **AI Orchestrator API (FastAPI)**: AI 요청 수신, 프롬프트/정책 처리, (선택)RAG 호출, vLLM 호출, 결과 반환
- **vLLM Inference Server (GPU)**: LLM/VLM 서빙 (챗봇 핵심 추론 엔진)
- **(선택) RAG Retriever/Vector DB**: 문서 검색 및 컨텍스트 구성

**(선택) Lightweight Worker (CPU)**: 문서 전처리/인덱싱, 로그 집계 등 운영 작업

## 3-2. 모듈별 책임과 분리 이유

### Client

- 역할
    - 질문 입력/응답 표시
    - (선택) 이미지 첨부
    - (선택) 스트리밍 UI(SSE/WS)로 토큰 단위 출력 표시
- 분리 이유
    - UX 변경이 AI 추론/인프라에 영향을 주지 않도록 경계 고정

### Backend API Server (Spring)

- 역할
    - 인증/권한(사용자/반려견 소유 관계, 접근 제어)
    - 이미지 업로드 → S3 저장 → image_url 발급
    - AI Orchestrator에 내부 호출로 질문 전달
    - 응답을 받아 대화 로그를 MySQL에 저장
    - 결과를 Client로 반환 (응답 포맷 통합)
    - (선택) 레이트리밋/세션 캐시/스트리밍 세션 관리(Redis)
- 분리 이유
    - 서비스 데이터 정합성과 보안을 위해 DB/Redis write를 Backend로 고정
    - 프론트가 직접 AI에 붙지 않도록 하여 보안/관측/과금 관리 단순화

### AI Orchestrator API (FastAPI)

- **역할**
    - Backend로부터 AI 요청 수신(내부 API)
    - 프롬프트 구성(대화 히스토리, 사용자 컨텍스트 반영)
    - 안전 정책 적용(진단/처방 금지, 응급 권고 강화 등)
    - (선택) RAG 검색 호출하여 근거 컨텍스트 구성
    - vLLM 서버 호출하여 답변 생성
    - 최종 결과를 Backend로 반환(동기) 또는 스트리밍 중계(선택)
- **분리 이유**
    - 모델/프롬프트/정책은 변경이 잦아 **독립 배포 단위**로 분리하는 것이 효율적
    - Backend가 모델 런타임(vLLM, 토크나이저, GPU) 세부를 몰라도 되도록 캡슐화

### vLLM Inference Server (GPU)

- 역할
    - LLM/VLM 추론을 GPU에서 효율적으로 서빙
    - (선택) 스트리밍 출력 지원
- 분리 이유
    - GPU 리소스 운영은 서비스 도메인과 완전히 다른 성격
    - 모델 스케일링/배치/스루풋 튜닝은 vLLM 레이어에서 집중 관리

### (고도화 단계) RAG Retriever / Vecter DB

- 역할
    - 사용자 질문 기반 top-k 문서 검색
    - (선택) rerank 후 컨텍스트 후보 압축
    - Orchestrator가 LLM에 넣을 “근거 컨텍스트” 생성
- 분리 이유
    - 지식 베이스 업데이트/인덱싱은 추론과 별도의 운영 축
    - “근거 기반 답변”을 위해 검색 계층을 분리하면 품질 개선 반복이 쉬움

## 3-3. 모듈 간 인터페이스 계약 (설계)

### Client ↔ Backend (Public REST)

### **A) 동기 상담**

`POST /api/vet/chat`

- Request (예시)

```json
{
  "conversation_id": "string",
  "message": { "role": "user", "content": "string" },
  "image_url": "string|null",
  "history": [{ "role": "user|assistant", "content": "string" }],
  "user_context": { "dog_age_years": 0, "dog_weight_kg": 0, "breed": "string" }
}
```

- Response (예시)

```json
{
  "conversation_id": "string",
  "answered_at": "string(ISO8601)",
  "answer": { "content": "string" },
  "safety": {
    "disclaimer": "string",
    "urgent_signals": ["string"],
    "urgent_recommendation": "string"
  },
  "followups": ["string"],
  "citations": [
    {
      "doc_id": "string",
      "title": "string",
      "chunk_id": "string",
      "score": 0.0,
      "snippet": "string"
    }
  ],
  "processing": { "latency_ms": 0, "model_used": "string" }
}

```

`citations`는 RAG 사용 시 채워지고, 미사용 시 빈 배열 또는 null 처리 가능.

### **B) 스트리밍(선택)**

`POST /api/vet/chat/stream` (SSE/WS 중 택1)

Response: 토큰 단위 chunk 스트림 + 마지막에 final JSON 메타 전송
(구현 방식은 Backend가 “스트림 프록시”를 하거나, Backend가 세션만 잡고 Orchestrator 스트림을 중계하는 형태 중 택1)

### Backend ↔ AI Orchestrator (Internal REST)

### **A) 동기 상담 내부 호출**

`POST /internal/ai/vet/chat`

- Request (예시)

```json
{
  "conversation_id": "string",
  "message": { "role": "user", "content": "string" },
  "image_url": "string|null",
  "history": [{ "role": "user|assistant", "content": "string" }],
  "user_context": { "dog_age_years": 0, "dog_weight_kg": 0, "breed": "string" },
  "options": {
    "use_rag": true,
    "max_tokens": 512,
    "temperature": 0.4
  }
}
```

- Response (예시)

```json
{
  "answer": { "content": "string" },
  "safety": {
    "disclaimer": "string",
    "urgent_signals": ["string"],
    "urgent_recommendation": "string"
  },
  "followups": ["string"],
  "citations": [
    { "doc_id": "string", "chunk_id": "string", "score": 0.0, "snippet": "string" }
  ],
  "processing": { "latency_ms": 0, "model_used": "string" }
}
```

### **B) 스트리밍 내부 호출(선택)**

`POST /internal/ai/vet/chat/stream`

- Orchestrator가 vLLM 스트림을 받아 Backend로 스트림 전달
- Backend는 Client로 다시 SSE/WS 중계

## 3-4. 데이터 흐름

  동기(기본) 흐름

1. Client → Backend: POST /api/vet/chat
2. (이미지 있으면) Backend → S3 업로드 후 image_url 확보
3. Backend → Orchestrator: POST /internal/ai/vet/chat
4. (선택) Orchestrator → Retriever/Vector DB: 검색 후 컨텍스트 구성
5. Orchestrator → vLLM(GPU): 답변 생성
6. Orchestrator → Backend: 답변/안전문구/추가질문/근거 반환
7. Backend → MySQL 저장 후 Client에 응답

### 스트리밍(선택) 흐름

- 3~6 단계가 스트리밍으로 동작
- Backend는 “중계(Proxy)” 역할만 수행하고, 최종 메시지만 저장

### Job 비동기(선택) 흐름

- 장문 리포트/요약 생성 등에서만 Job 형태 고려
- 헬스케어처럼 무조건 Job이 필수인 구조는 아니며, 기본은 동기/스트림이 자연스럽다.

## 3-5. 독립 개발/배포/스케일링 고려사항

### 독립 배포 단위

- Backend(Spring): 인증/저장/응답 통합
- Orchestrator(FastAPI): 프롬프트/정책/RAG/라우팅
- vLLM(GPU): 모델 서빙 및 추론 효율 최적화
- (선택) RAG(Vector DB/Indexer): 지식베이스 운영

### 스케일링 전략(초안)

- vLLM(GPU): QPS/토큰 처리량/VRAM 기반 수평 확장(필요 시 멀티 GPU)
- Orchestrator: CPU 기반 다중 인스턴스 수평 확장
- Backend: API 트래픽 및 DB 커넥션 풀 기준 확장
- RAG:
    - Vector DB는 매니지드 우선(운영 단순)
    - 검색/재랭킹은 CPU로 시작, 필요 시 GPU reranker로 확장

### 버전/호환성

- 응답에는 model_used(모델 버전) 포함

RAG 사용 시 citations 구조는 “추가”만 허용하고, 의미 변경/삭제는 버전업(v2)으로 분리

## 3-6. 모듈화로 기대되는 효과와 장점

- 개발 병렬화: Backend/AI 팀이 API 계약만 맞추면 독립 구현 가능
- 유지보수 용이: 프롬프트/모델 교체(vLLM 포함)가 Backend 변경 없이 가능
- 운영 안정성: GPU 장애/추론 지연을 서비스 도메인과 격리
- 확장성: 스트리밍/Job/RAG 등 기능 확장을 AI 도메인 내부에서 점진 적용 가능

보안/정합성: DB/Redis write owner를 Backend로 고정해 권한/감사/정합성 관리 단순화

## 3-7. 서비스 시나리오 부합 근거

- **사례 1) 모델 교체/업데이트**
    - vLLM 모델을 바꾸거나 프롬프트를 개선해도 Orchestrator/vLLM만 교체 배포 → Backend 영향 최소
- **사례 2) 응답 지연 증가**
    - 동기에서 체감 지연이 크면 /chat/stream로 전환해 UX 개선
    - API 계약은 유지하면서 전송 방식만 바꿀 수 있음
- **사례 3) 근거 기반 안내 필요(RAG 적용)**
    - RAG를 도입해도 Backend는 citations를 그대로 전달/저장만 하면 됨



![아키텍처 다이어그램](https://github.com/user-attachments/assets/e98a9f08-f959-4f29-ad4d-cf1823cd9c90)


# 4단계 - **멀티스텝 AI/파이프라인 구현 검토 (모델 유형별)**

## 멀티스텝 파이프라인 (stage) 정의

기본은 동기 /api/vet/chat이지만, 내부적으로는 아래 단계로 처리한다.
(스트리밍은 동일 단계에서 “출력 전달 방식”만 달라짐)

**Validating**

- 필수 필드 검증(message.content 등), 길이 제한, conversation_id 유효성
- rate limit / abuse 입력 차단(최소 수준)

**Safety_screening (Pre)**

- “진단/처방 요청”, “약 용량 지시”, “응급 상황” 등 규칙 기반/경량 분류
- 응급 신호로 판단되면 답변 톤/권고를 강화하는 플래그 설정

**Context_building**

- history 최근 N턴 컷(예: 6턴)
- user_context(나이/체중/견종) 정규화
- 시스템 규칙(진단 금지/면책) 템플릿 주입

**Image_preprocess (Optional)**

- image_url이 있으면 URL 접근 가능 여부 확인(백엔드가 presigned 발급했어도 Orchestrator에서 한 번 더 확인 가능)
- 리사이즈/압축 정책 적용(예: 1024px 제한) 또는 VLM 입력 규격 변환

**Routing**

- 텍스트-only vs VLM 경로 결정
예: 예방접종 일정/일반 질문은 텍스트-only로 강제
피부/눈/상처 상태 확인은 VLM 후보
- (고도화) 라우팅 모델: 규칙 기반 → 경량 분류기 → LLM 라우터 순으로 발전 가능

**Retrieval (Optional, 고도화)**

- RAG 사용 시: query 생성 → top-k 검색 → (선택) rerank → 컨텍스트 압축
- MVP에서는 use_rag=false로 고정해도 되고, 인프라만 인터페이스 형태로 준비

**LLM/VLM Inference**

- vLLM 또는 외부 API 호출
- 스트리밍이면 이 단계에서 토큰 스트림을 생성

**Post_safety & Structuring**

- 답변에서 진단/처방/단정 표현이 포함되었는지 후검사(규칙 기반)
- 답변을 “일반적 안내”로 완화, 불확실성 표현 강화
- urgent_signals/urgent_recommendation 구성
- followups(추가 질문) 생성(템플릿/모델)
- (RAG 사용 시) citations 정리

**Finalizing**

- latency_ms, model_used 기록
- 최종 JSON 스키마로 조립 후 Backend에 반환
- Backend는 MySQL에 대화 로그 저장

## 멀티스텝이 필요한 이유

수의사 상담 챗봇은 “한 번 LLM 호출”로 끝낼 수도 있지만, 실제 서비스 품질/안전/성능을 생각하면 **입력 검증 → 안전정책 → 컨텍스트 구성 → (선택)RAG → 모델 호출 → 후처리**처럼 단계가 자연스럽게 분리된다.

- **안전/정책이 핵심 기능 요구사항**: 진단/처방 금지, 응급 신호 시 권고 강화는 모델 호출 전/후에 명시적으로 제어가 필요
- **입력 형태가 다양**: 텍스트-only vs 이미지 포함(VLM) → 라우팅/전처리가 필요
- **p95/timeout 관리**: 히스토리 길이, RAG, VLM 인코딩이 지연을 키우므로 stage별로 병목을 분리해야 추적/개선이 가능

**고도화 확장성**: 스트리밍(/chat/stream)이나 Job(/jobs)로 확장하려면 단계가 이미 정의돼 있어야 한다

## 진행률/관측 설계

헬스케어처럼 퍼센트 진행률을 사용자에게 보여줄 필요는 낮지만(동기 응답), 내부 관측을 위해 stage 타이밍을 반드시 남긴다.

권장 로그 필드(Orchestrator 기준)

- t_validating_ms
- t_safety_pre_ms
- t_context_ms
- t_image_pre_ms(optional)
- t_retrieval_ms(optional)
- t_infer_ms
- t_post_safety_ms
- tokens_in / tokens_out
- route = text_only | vlm
- rag_used = true/false
- error_code(timeout/429 등)

## stage 설계 상세 표

| Stage | 역할 | 입력 | 출력 | 병목/리스크 | 실패 시 에러 |
| --- | --- | --- | --- | --- | --- |
| Validating | 필수값/길이/형식 검증 | request JSON | normalized_req | 거의 없음 | `INVALID_INPUT(400)` |
| Safety_screening(Pre) | 응급/금지 요청 감지, 톤 플래그 | message+history | safety_flags | 규칙 누락 가능 | (보통 fail 없이 플래그 처리) |
| Context_building | 히스토리 컷, 템플릿 주입 | history, user_context | prompt_pack | 컨텍스트 과대 | (보통 fail 없이 축소) |
| Image_preprocess | 이미지 접근/규격화 | image_url | image_tensor/meta | URL 만료, 파일 손상 | `IMAGE_FETCH_FAILED(400)` |
| Routing | text-only/VLM/RAG 결정 | prompt_pack + image_meta | route_plan | 잘못 라우팅 시 비용↑ | (fail 대신 기본값으로 fallback) |
| Retrieval(Optional) | top-k 검색/압축 | query | citations + ctx | 인덱스 품질/지연 | (fail 시 rag_off fallback) |
| LLM/VLM Inference | 답변 생성/스트림 | prompt_pack | raw_answer | 가장 큰 병목 | `LLM_TIMEOUT(504)`, `RATE_LIMITED(429)` |
| Post_safety & Structuring | 후검사/완화/필드 구성 | raw_answer + flags | final_answer | 규칙 미흡 | (fail 대신 안전 템플릿으로 교체) |
| Finalizing | 응답 조립/메타 | final_answer | response JSON | 거의 없음 | `INTERNAL_ERROR(500)` |

## 파이프라인 의사코드

```python
def vet_chat_pipeline(req):
    t0 = now_ms()

    # 1) VALIDATING
    v = validate(req)  # raise INVALID_INPUT

    # 2) SAFETY (PRE)
    safety_flags = pre_safety_screen(v.message, v.history, v.user_context)

    # 3) CONTEXT BUILDING
    prompt_pack = build_context(
        message=v.message,
        history=cut_history(v.history, max_turns=6),
        user_context=normalize_user_context(v.user_context),
        safety_rules=SAFETY_TEMPLATE
    )

    # 4) IMAGE PREPROCESS (optional)
    image_blob = None
    if v.image_url:
        image_blob = fetch_and_resize(v.image_url, max_px=1024)  # raise IMAGE_FETCH_FAILED

    # 5) ROUTING
    route = choose_route(prompt_pack, image_blob, safety_flags)  # text_only / vlm
    use_rag = v.options.use_rag if hasattr(v, "options") else False

    # 6) RETRIEVAL (optional, 고도화)
    citations = []
    if use_rag:
        try:
            citations, rag_context = retrieve_and_compact(prompt_pack)
            prompt_pack = attach_rag_context(prompt_pack, rag_context)
        except Exception:
            # RAG 실패 시: RAG 없이 계속 진행 (품질만 약간 하락)
            use_rag = False

    # 7) INFERENCE
    try:
        raw_answer = call_model(prompt_pack, image_blob, route=route, max_tokens=512)
    except RateLimited:
        raise Error("RATE_LIMITED", 429)
    except Timeout:
        raise Error("LLM_TIMEOUT", 504)

    # 8) POST SAFETY + STRUCTURING
    safe_answer = post_safety_rewrite(raw_answer, safety_flags)
    followups = build_followups(v.message, safe_answer, safety_flags)

    resp = {
        "conversation_id": v.conversation_id,
        "answered_at": iso_now(),
        "answer": {"content": safe_answer},
        "safety": build_safety_payload(safety_flags),
        "followups": followups,
        "citations": citations if use_rag else [],
        "processing": {
            "latency_ms": now_ms() - t0,
            "model_used": current_model_version(route)
        }
    }
    return resp

```

## 멀티스탭 도입으로 기대되는 이점

- 안전성 강화: Pre/Post 안전 필터로 진단/처방 금지를 구조적으로 보장
- 성능/비용 안정화: Routing으로 불필요한 VLM 호출을 줄이고 p95 관리
- 고도화 용이성: RAG/스트리밍/Job 확장을 단계 추가/옵션 on/off 로 흡수

운영/디버깅 용이: stage별 latency로 병목을 정확히 집계(프롬프트 vs 인퍼런스 vs 이미지 전처리)

# 5단계 - **데이터/컨텍스트 보강 설계 (RAG, RA-IS, VRAG 등)**

본 단계의 목표는 수의사 AI 챗봇의 응답 품질, 개인화 수준, 근거 일관성을 고도화하는 것이다.
이를 위해 단순한 “질문 → 답변 생성”을 넘어, 외부 데이터·과거 맥락·사용자/반려견 정보를 활용할 수 있는 확장 구조를 설계한다.

MVP 단계에서는 RAG를 사용하지 않는다.

- AI-Hub 수의사 상담 말뭉치를 기반으로 학습된 LLM/VLM + 안전 정책 + 템플릿 응답으로 충분한 품질을 확보한다.
- 고도화 단계에서만 LLM 기반 컨텍스트 보강을 단계적으로 도입한다.\
- 학습(모델 파라미터)과 검색(Retrieval 기반 컨텍스트 주입)의 역할을 명확히 분리한다.
- 검색은 “항상”이 아니라 필요할 때만 조건부로 수행한다.
- Backend는 데이터 소유자이며, AI 도메인은 검색·추론만 수행한다.

## 5-1. 학습 기반 접근 (Baseline)

### AI-Hub 수의사 상담 말뭉치 학습

챗봇의 기본 추론 엔진은 AI-Hub에서 제공하는 수의사 상담 말뭉치 데이터를 활용하여 학습된다.

학습 목적

- 수의사 상담 특유의 말투 및 응답 구조 습득
- 진단/처방을 피하는 안전한 표현 패턴 학습
- 응급 신호 강조, 병원 내원 권고 방식의 일관성 확보
- 추가 질문(follow-up) 생성 능력 확보

학습 기반 접근의 장점

- 검색 없이도 안정적인 응답 품질 확보
- 지연 시간과 비용 예측이 용이
- 시스템 구조 단순화(MVP 적합)

한계

- 최신 정보 반영 한계
- 개인화(특정 반려견의 과거 기록/상태 반영) 제한
- “왜 이런 답변을 했는지”에 대한 근거 설명 부족

→ 이러한 한계를 보완하기 위해 고도화 단계에서 Retrieval 기반 컨텍스트 보강을 도입한다.

## 5-2. 고도화 단계: Retrieval 기반 컨텍스트 보강 구조

고도화 단계에서는 RAG를 단일 개념으로 사용하지 않고, 검색 대상과 목적에 따라 3가지 유형으로 분리하여 설계한다.

### Knowledge RAG (상담 지식/가이드 검색)

### 목적

- 일반적인 증상, 예방 관리, 응급 판단 기준에 대한 근거 일관성 강화
- 학습 데이터에 없는 표현 또는 모호한 질문에 대한 보완

### 검색 대상

- 수의사 상담 가이드 문서
- 일반적 증상/질환 설명 문서
- 응급 신호 체크리스트
- (선택) AI-Hub 상담 말뭉치 요약/정제본

AI-Hub 원본 상담 대화는 “사례 기반 표현”이 포함되어 있으므로, 직접 처방/진단을 강화하지 않도록 검색 결과 필터링 정책을 적용한다.

### 활용 방식

- Orchestrator가 사용자 질문 유형을 분류
- “일반 기준 설명”이 필요한 경우에만 top-k 문서 검색
- 검색 결과를 요약/압축하여 LLM 프롬프트에 컨텍스트로 주입
- 필요 시 citations 필드로 근거 구조화 (UI 노출은 선택)

### **Conversation Memory RAG (이전 대화 맥락 검색)**

### 목적

- 동일 사용자/반려견의 과거 대화 맥락 유지
- 반복 질문 또는 경과 질문에 대한 일관된 응답 제공
- 불필요한 재질문 감소

### 검색 대상

- 해당 conversation_id 또는 동일 반려견의 과거 대화 로그
- 대화 요약(summary) 및 핵심 사실(key facts)

### 권장 설계

- 최근 N턴은 프롬프트에 직접 포함
- 오래된 대화는 “요약/키팩트” 형태로 저장 후 검색
- 모델 답변보다는 사용자 발화 중심으로 memory 구성

### 주의점

- 과거 응답을 그대로 재사용하지 않도록 설계
- 이전 오판/오해가 누적되지 않도록 memory 우선순위 제한

### **User/Dog Context Retrieval (반려견·서비스 데이터 조회)**

### 목적

- 개인화된 상담 응답 제공
- 사용자의 실제 상황(반려견 상태/생활 패턴)을 반영한 설명 생성

### 검색 대상

- 반려견 프로필(나이, 체중, 견종 등)
- 산책 기록 요약(최근 빈도/시간/변화)
- 헬스케어 분석 결과 요약(최근 리스크 수준, 특이사항)

### 구현 방식

- Backend가 DB에서 조회 후 Orchestrator로 전달
- 또는 Orchestrator가 내부 API를 통해 Backend에 조회 요청

이 단계는 전통적인 Vector RAG가 아니라 DB 기반 컨텍스트 주입으로 설계한다.

## 5-3. Orchestrator 중심 라우팅 정책

고도화 단계에서  AI Orchestrator 는 다음과 같은 조건부 라우팅을 수행한다.

| 상황 | 적용 컨텍스트 |
| --- | --- |
| 일반 상담 질문 | 학습 모델만 사용 |
| 예방/응급 기준 설명 | Knowledge RAG |
| “아까 말했잖아”, 경과 질문 | Conversation Memory |
| “우리 반려견 기준으로” | Dog Context Retrieval |
| 복합 질문 | 필요 컨텍스트 조합 |

이를 통해 불필요한 검색/비용/지연을 최소화하면서 품질을 개선한다.

## 5-4. 호출 위치 및 아키텍쳐 연계

- LLM(VLM)/RAG 호출은 AI Orchestrator(FastAPI) 에서 수행
- Backend는 데이터 소유자이자 결과 통합자
- 외부 LLM API 사용 시에도 Orchestrator가 단일 호출 지점
- 실패 시 fallback 정책:
    - 핵심 답변은 반환
    - 설명/근거 영역에 오류 또는 제한 안내 문구 포함

## 5-5. 기대 효과

- MVP에서는 구조 단순 + 안정적 UX 확보
- 고도화 단계에서:
    - 응답 품질 및 개인화 수준 향상
    - 동일 질문에 대한 일관성 확보
    - 헬스케어/산책 기능과의 자연스러운 연계
- RAG 인프라는 이후 챗봇 외 기능에도 재사용 가능(인덱스/정책 분리)


# 6단계 - 표준화된 도구 통합 및 외부 API 활용 설계 (MCP 등) - 모든 AI 기능 통합으로 작성

댕동여지도 서비스는 반려견 산책을 중심으로 한 게이미피케이션 서비스로,

돌발 미션, 표정 분석, 헬스케어 분석, 수의사 상담 챗봇 등 다양한 AI 기능을 포함한다.

이러한 AI 기능들은 영상·이미지·텍스트 분석 등 비교적 높은 연산 자원을 요구하며,

서비스 고도화 과정에서 외부 도구 또는 상용 API를 활용해야 할 가능성이 존재한다.

본 단계의 목적은 다음과 같다.

- AI 모델과 외부 도구·서비스(API)를 **어떤 기준으로, 어떤 방식으로 연결할 것인지**를 정의
- MCP(Model Context Protocol)와 같은 **표준화된 도구 통합 방식의 도입 여부를 합리적으로 판단**
- 초기 버전(v1~v2)과 고도화 버전(v3~v4)에서의 **현실적인 적용 전략을 구분**

본 서비스는 **초기 단계에서의 안정성과 단순성을 우선**하며,

표준 프로토콜(MCP)은 필수 요소가 아닌 **고도화 단계에서 선택적으로 도입 가능한 옵션**으로 설계한다.

## 6-1. 외부 도구·API 연동이 필요한 시나리오 분석

댕동여지도에서 외부 시스템 또는 상용 API 활용 가능성이 있는 시나리오는 다음과 같다.

1. **GPU 자원 부족 또는 부하 분산 상황**
    - 영상/이미지 분석 요청이 급증하여 내부 GPU 리소스가 병목이 되는 경우
    - 특정 분석 작업을 상용 비전 API로 임시 대체하거나 보조 처리
2. **챗봇 고도화 단계**
    - 챗봇이 단순 질의응답을 넘어
        - 반려견 정보
        - 산책 기록
        - 헬스케어 분석 결과
        - 최근 활동 요약
            
            등을 참고하여 응답해야 하는 경우
            
3. **향후 기능 확장 가능성**
    - 이미지 생성, 음성 합성, 요약 생성 등 신규 AI 기능 추가
    - 외부 데이터 소스 또는 분석 도구 연동 필요성 증가

단, v1~v2 범위의 기능(돌발 미션, 표정 분석, 헬스케어, stateless 챗봇)은

모두 자체 모델 및 내부 파이프라인으로 충분히 처리 가능하므로,

외부 API 사용은 필수 요건이 아니다.

## 6-2. MCP 도입 여부에 대한 판단

MCP(Model Context Protocol)는 AI 모델과 외부 도구·데이터 소스를

표준화된 인터페이스로 연결하기 위한 프로토콜이다.

그러나 본 서비스의 초기 단계(v1~v2)에서는 다음과 같은 이유로 MCP를 도입하지 않는다.

- 연동해야 할 도구의 수가 제한적이며 구조가 단순함
- 이미 Backend API 중심의 명확한 모듈 분리 구조를 보유
- MCP 서버/클라이언트 운영으로 인한 복잡도 증가 대비 실질적 이점이 제한적
- 과제 및 MVP 범위 내에서 **과도한 아키텍처 확장이 불필요**

따라서 **v1~v2에서는 MCP를 사용하지 않고**,

기존 REST 기반 인터페이스와 내부 모듈 분리 방식으로 외부 호출을 관리한다.

## 6-3. MCP 미도입 시 외부 API 및 도구 통합 방식

MCP를 도입하지 않는 초기 단계에서는 다음과 같은 방식으로 외부 API 및 도구를 관리한다.

- **Backend 중심 통합 구조**
    - 모든 외부 API 호출은 Backend 전담 모듈에서 수행
    - AI 모델은 외부 API를 직접 호출하지 않음
- **공통 호출 정책**
    - Timeout, Retry, Rate Limit 정책 적용
    - 실패 시 graceful degradation (기본 메시지, 이전 결과 활용 등)
    - 외부 API 응답 결과 캐싱 가능
- **모듈화 원칙**
    - 외부 API 호출 로직은 독립 모듈로 분리
    - 내부 모델 교체/외부 API 전환 시 영향 최소화

이 구조는 초기 서비스에서 **안정성, 디버깅 용이성, 운영 단순성**을 확보하는 데 중점을 둔다.

## 6-4. MCP 도입을 고려하는 고도화 단계(v3~v4)

서비스가 고도화되어 다음 조건을 만족할 경우 MCP 도입을 검토한다.

- 챗봇이 내부 데이터를 **도구 형태로 조회·조합·요약**해야 하는 경우
    - 헬스케어 결과 조회 도구
    - 산책 기록 요약 도구
    - 반려견 프로필 조회 도구
- 내부 API 수 증가로 인해:
    - 권한 관리
    - 도구 접근 제어
    - 유지보수 복잡도가 증가하는 경우

이때 MCP는 다음 범위로 **제한적 도입**한다.

- 적용 대상: **챗봇 및 대화형 AI**
- 비적용 대상: 헬스케어/돌발미션/표정 분석과 같은 핵심 비전 파이프라인
- 목적: 내부 데이터 접근을 표준화하고, 추후 도구 확장에 대비

MCP 도입 여부는 성능, 응답 지연, 비용, 운영 부담을 비교 평가한 후 결정한다.

## 6-5. 확장성·유지보수성·비용 관점 평가

본 설계는 다음과 같은 장점을 가진다.

- 초기 단계에서는 단순한 구조로 빠른 개발과 안정적인 운영 가능
- MCP 도입을 강제하지 않음으로써 불필요한 복잡도 제거
- 고도화 단계에서 MCP 또는 유사한 표준 프로토콜을 **유연하게 추가 가능**
- 외부 API 활용 시 비용·지연·보안 문제를 단계적으로 검증 가능

이를 통해 댕동여지도 서비스는

**현재 요구사항을 충족하면서도 장기 확장에 대비한 AI 통합 구조**를 확보한다.
