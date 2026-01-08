# 수의사 AI 챗봇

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
  <summary>모델 추론 성능 최적화</summary>

abcd

</details>

---

# 서비스 아키텍쳐 모듈화

<details>
  <summary>서비스 아키텍처 모듈화</summary>

abcd

</details>