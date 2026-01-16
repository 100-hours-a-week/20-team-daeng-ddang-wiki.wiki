## [📄Notion에서 보기](https://www.notion.so/FE-2e9db125a4f0807d8420eabfd22b1b12)

# **배경 (Background)**

- **프로젝트 목표 (Objective):**
    - 산책 중 사용자의 집중도와 참여도를 높이고 산책 경험을 더 게임화 하여 재방문을 산책 유지 시간 완료율을 높이는 것이 목적
    - 산책 중 랜덤하게 돌발미션을 도입하고, 미션 수행 과정까지 중단이 없이 자연스럽게 이어지는 흐름을 구축
- **관련 자료:**
    - **[화면 설계서(Figma)](https://www.figma.com/design/foeRVwKNXNArfCXHOh6t6j/20-team-%EB%8C%95%EB%8F%99%EC%97%AC%EC%A7%80%EB%8F%84?node-id=7223-21707&p=f&t=rT5zOMpUK5NRW2gG-0)**: 산책 페이지(돌발미션 버튼), 돌발미션 페이지, 산책 완료 페이지 (미션 결과 UI)
        
    - **[백엔드 API 명세서](https://github.com/100-hours-a-week/20-team-daeng-ddang-wiki/wiki/2%EB%8B%A8%EA%B3%84-API-%EC%84%A4%EA%B3%84)**
        
        
        
    - **[MediaStream API 문서](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream)**
    - **[MediaRecorder 문서](http://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder)**
        
        

# **목표가 아닌 것 (Non-goals)**

- **이번 프로젝트에서 다루지 않는 내용:**
    - 돌발 미션 분석 비동기 처리
    - 실시간 Websocket 기반 미션 트리거

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React + Next.js
- **전역 상태 관리:** Zustand (missionStore)
- **데이터 Fetching:** Tanstack Query
- **스타일링:** Emotion
- **브라우저 영상 녹화** : MediaStream API, MediaRecorder API
- **렌더링 전략:**
    - `/mission` 돌발미션 페이지 : CSR

## 주요 페이지 / 컴포넌트 구조

- **페이지 (Pages) :**
    - `/walk/mission` : 돌발미션 페이지
        - **주요 기능**
            - 서버에서 받은 돌발미션 정보 표시(미션 제목, 설명)
            - 사용자에게 행동 촬영 UI 제공 (촬영 프리뷰, 촬영 버튼, 카운트다운)
            - 촬영된 영상을 POST `/api/v3/walks/{walkId}/missions/{missionId}` 으로 전송
            - 영상 업로드 후 산책 페이지로 이동
            - 산책 종료 시, 미션 분석 요청 POST `/api/v3/walks/{walkId}/missions/analysis`
            - 미션 결과는 산책 완료 페이지에서 한 번에 확인
        - **사용 컴포넌트**
            - `MissionHeader` : 미션 제목 / 미션 설명
            - `MissionCamera` : 카메라 프리뷰 (카운트 다운 오버레이)
            - `Button` : 촬영 버튼, 완료 버튼
            - `LoadingSpinner` : 제출 로딩 스피너 오버레이
            - `Toast` (global) : 미션 참여 완료, 미션 실패
        - **데이터 로딩 시점**
            - 산책 시작 시 `GET /walks/{walkId}/mission` 호출
            → 미션 6개 전체를 `missionStore.missions` 에 저장
                
                → `completedMissionIds`를 기반으로 아직 수행하지 않은 미션만 진행
                
        - **라우팅**
            - 산책하기 `/walk` → 돌발미션 발생 → `/walk/mission` 페이지로 이동
            - 미션 실패/취소/완료 시 모두  `/walk` 산책하기 페이지로 복귀
- **주요 컴포넌트**
    - 산책/산책 완료 페이지
        - **`MissionPopupButton` : 돌발미션 버튼**
            - **개요**
                - **역할** :
                    - 산책 중에 아직 수행하지 않은 미션 중 하나를 트리거하여 버튼을 보여준다.
                    - 10초카운트를 세고, 좌우 영역이 줄어들고, 10초가 지난경우 사라진다.
            - **Props & Interface**
                
                ```jsx
                interface MissionPopupButtonProps { 
                	missionId: number; // 발생한 미션 ID 
                	onOpenMission: (missionId: number) => void; // 클릭 시 실행되는 핸들러 
                	isActive: boolean; // 버튼 표시 여부 (미션 발생 시 true) 
                }
                ```
                
                | props | 설명 | 출처 |
                | --- | --- | --- |
                | `isActive` | 미션 발생 여부 | `/walk` 페이지 (missionStore기반으로 전달) |
                | `onOpenMission()` | 버튼 클릭 시 실행, `/walk/mission` 페이지로 이동 | `/walk` 페이지 |
                | `missionId` | 미션 id | `/walk` 페이지 (missionStore 기반 전달) |
            - 내부 상태 & 이벤트
                
                
                | 상태 | 타입 | 설명 | 출처 | UI 변화 |
                | --- | --- | --- | --- | --- |
                | `countdown` | `number` | 10초 카운트다운 (UI shrinking의 기준) | Local (useState) | 숫자 감소 표시shrinking 애니메이션 진 |
            - **사용 예시**
                
                ```tsx
                <MissionPopupButton 
                	missionId={currentMission.id} 
                	isActive={!!currentMission} 
                	onOpenMission={(id) => openMissionModal(id)} 
                />
                ```
                
            - **에러 처리 / 엣지 케이스**
                - 미션 도중 네트워크 끊김
                - 미션 수락했지만 촬영 권한 없음
                - 미션 여러 개가 동시 발생
            - **Storybook**
                - default : 정상 미션 발생 시나리오 (버튼 노출)
        - **`MissionResultSection` : 돌발 미션 결과 영역**
            - **개요**
                - **역할** :
                    - 산책 중 발생한 돌발 미션들의 수행 결과를 보여주는 UI 섹션
                    - 산책 결과 페이지에서 표시
                    - 미션 별 성공 여부를 나타내는 `MissionResult` 아이템으로 구성
                        - 성공 시 ✅, 실패 시 ❌
                    - 실패 아이템 클릭 시 → 왜 실패했는지 즉시 이해할 수 있도록 원인 메시지 표시
            - **Props & Interface**
                
                ```tsx
                interface MissionResultSectionProps { 
                	results: MissionResult[]; // 최대 6개, 응시한 항목만 전달 
                }
                
                interface MissionResult { 
                	missionId: number;
                	isSuccess: boolean; // true = 성공, false = 실패 
                	failReason?: string; // 실패 시 표시할 텍스트 
                } 
                ```
                
                | props | 설명 | 출처 |
                | --- | --- | --- |
                | `results` | 산책 완료 시 서버에서 받은 미션 분석 결과 배열 | `/walk/complete` 페이지  |
            - **내부상태 & 이벤트**
                
                
                | 상태/이벤트 | 타입 | 설명 | 출처 | UI 변화 |
                | --- | --- | --- | --- | --- |
                | `openedTooltipId` | number | null | 열려있는 툴팁의 missionId | Local (useState) | 해당 아이템 아래 툴팁 표시 |
                | `handleTooltipToggle(missionId)` | `(id:number) => void` | 이미 열려있으면 닫기(null), 아니면 해당 id 로 열기 | Local | 툴팁 열림/닫힘 |
                - 실패 아이템 클릭 시 ui 흐름
                    
                    ```tsx
                    handleTooltipToggle(id)
                    → (openedTooltipId === id ? null : id)
                    → 상태 변경
                    → UI 업데이트
                    ```
                    
            - **사용 예시**
                
                ```jsx
                <MissionResultSection 
                	results={[ 
                		{ 
                			missionId: 10, 
                			isSuccess: true 
                		}, 
                		{ 
                			missionId: 11, 
                			isSuccess: false, 
                			failReason: '촬영된 얼굴이 가이드 프레임 밖에 있어 분석 불가' 
                		} 
                	]} 
                />
                ```
                
            - **에러 처리 / 엣지 케이스**
                - 결과 배열이 빈 경우 : 섹션 자체 숨김
                - 실패했는데, failReson 없는 경우 : 기본 문구 표시 (미션 수행 기준 미달로 실패)
                - 툴팁이 화면 밖으로 나가는 경우 : 방향 자동 변경 (top↔bottom, left↔right)
    - 돌발미션 페이지
        - **`MissionHeader` : 돌발 미션 헤더**
            - **개요**
                - **역할**:
                    - 돌발 미션 페이지 최상단에 표시되는 헤더 컴포넌트
                        - 미션 제목, 설명 표시
                    - 서버에서 불러온 미션 정보(missionStore)기반으로 돌발미션 페이지에서 props로 전달받아 렌더링
            - **Props & Interface**
                
                ```tsx
                interface MissionHeaderProps {
                  title: string;
                  description: string;
                }
                ```
                
                | props | 설명 | 전달 경로 | 출처 |
                | --- | --- | --- | --- |
                | `title` | 미션 제목 | `/walk/mission` → MissionHeader | missionStore.currentMission.title |
                | `description` | 미션 설명 | `/walk/mission` → MissionHeader | missionStore.currentMission.description |
            - **사용 예시**
                
                ```tsx
                <MissionHeader
                  title={currentMission.title}
                  description={currentMission.description}
                />
                ```
                
        - **`MissionCamera` : 영상 촬영 ui**
            - 개요
                - 역할:
                    - 카메라 프리뷰 + 녹화 + 타이머 오버레이
            - **Props & Interface**
                
                ```tsx
                interface MissionCameraProps {
                  missionId: number;
                  onComplete: (videoBlob: Blob) => void; 
                }
                ```
                
                | props | 설명 | 전달 경로 | 출처 |
                | --- | --- | --- | --- |
                | `missionId` | 업로드 시 사용될 미션 ID | `/walk/mission` → MissionCamera | missionStore.currentMission.id |
                | `onComplete` | 녹화 종료 시 실행되는 핸들러 (비디오 업로드) | `/walk/mission`에서 전달 | /walk/mission 페이지 구현 |
            - **내부 상태 & 이벤트**
                
                
                | 상태 | 타입 | 설명 | UI 변화 |
                | --- | --- | --- | --- |
                | stream | MediaStream | null | 실시간 비디오 스트림 객체 | stream 존재하면 프리뷰 표시 `<video srcObject={stream}>` |
                | recorder | MediaRecorder | null | 녹화 수행하는 API 객체 | 녹화 시작/정지 |
                | previewURL | string | null | 촬영된 영상(Blob) 미리보기 URL | 녹화 완료 후 미리보기 표시 |
                | isRecording | boolean | 현재 녹화중인지 여부 | 버튼 색 변경, 가이드 오버레이 활성 |
                | countdown | number | 촬영 전 카운트다운 (3 → 2 → 1) | 카운트다운 UI |
                | error | string | null | 카메라 권한 문제 등 | 에러 메시지 표시 |
            - **이벤트 및 함수**
                
                
                | 이벤트/함수 | 타입 | 설명 | 출처 | UI 영향 |
                | --- | --- | --- | --- | --- |
                | initializeCamera() | () ⇒ void | 카메라 권한 요청 + 스트림 생성 | Local | 프리뷰 시작 |
                | startCountdown() | () ⇒ void | 3초 카운트 후 녹화 시작 | Local | 카운트 숫자 표시 |
                | startRecording() | () ⇒ void | MediaRecorder.start() 호출 | Local | 버튼 UI 변화 |
                | stopRecording() | () ⇒ void | MediaRecorder.stop() | Local | 미리보기 표시 |
                | handleComplete() | (blob) ⇒ void | 부모로 비디오 전송 | props(onComplete) | 업로드 진행 |

## **상태 관리 전략 (State Management Strategy)**

- **Global State (Zustand Stores)**
    - **missionStore**
        
        ```tsx
        interface MissionState {
          missions: Mission[];               // 산책 시작 시 서버에서 받아온 6개 미션 목록
          completedMissionIds: number[];     // 사용자가 이미 수행한 미션 id 목록
          currentMission: Mission | null;    // 현재 수행 중인 1개의 미션
        
          triggerNextMission: () => void;    // 아직 수행하지 않은 미션 중 하나 선택
          clearCurrentMission: () => void;   // 미션 종료 (성공/실패/취소 모두 포함)
        
          reset: () => void;                 // 산책 종료 또는 다음 산책을 위해 초기화
        }
        ```
        
        - **missions**
            - 서버에서 *한 번* 받아오는 미션 템플릿 데이터
        - **completedMissionIds**
            - 사용자가 이미 시도한 미션 누적
            - 중복 미션 방지
        - **currentMission**
            - MissionPopupButton / MissionHeader / MissionCamera가 참조
            - null이면 미션 비활성 상태
        - **triggerNextMission()**
            - `missions.filter(m => !completedMissionIds.includes(m.id))`
            - 남아있는 미션 1개를 선택해 currentMission에 주입
        - **clearCurrentMission()**
            - 미션 페이지 종료 시 호출
            - MissionPopupButton이 사라지는 근거
        - **reset()**
            - 산책 종료 → 다음 산책 대비 초기화
            - `/walk/complete`에서 확인 눌렀을 때 실행
- **Local State (React useState, useReducer)**
    - **MissionPopupButton**
        - `countdown: number`
    - **MissionResultSection**
        - `openedTooltipId: number | null`
    - **MissionCamera**
        - `stream: MediaStream | null`
        - `recorder: MediaRecorder | null`
        - `previewURL: string | null`
        - `isRecording: boolean`
        - `countdown: number`
        - `error: string | null`

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록**
    - **미션 목록 불러오기**
        - `GET /walks/{walkId}/missions`
        - 산책 시작 시 호출
        - `missionStore`에 저장/관리 (Zustand)
    - **미션 수행 영상 업로드**
        - `POST /walks/{walkId}/missions`
        - 미션 영상 촬영 완료 시 자동 요청
    - **미션 결과 목록 조회**
        - `GET /walks/{walkId}/missions/analysis`
        - 산책 완료 페이지 이동 시 요청
- **API 호출 처리:**
    - fetch API 또는 axios 사용
    - API 요청/응답 상태에 따라 로딩 스피너 노출
    - 산책 도메인에서 서버로 요청하는 데이터는 캐싱, 재요청 등이 필요하지 않아 Tanstack Query로 관리하지 않음

## **라우팅 (Routing)**

- **`/walk` 산책 페이지**
    - 산책 중에 `MissionPopupButton` 렌더링 → 버튼 클릭 → `/walk/mission` 이동
- **`/walk/mission` 돌발미션 페이지**
    - `MissionHeader`, `MissionCamera` 렌더링
    - 성공/실패/취소 시 → clearCurrentMission() → `/walk` 로 복귀
- **`/walk/complete/{walkId}` 산책 완료 페이지**
    - 미션 분석 결과 포함
    - `MissionResultSection` 렌더링 → 확인 버튼 클릭 → missionStore.reset() → `/walk` 이동

---

# **이외 고려사항들 (Other Considerations)**

- **재입장 방지**
    - `/walk/mission` 돌발미션 페이지, `currentMission = null`인 경우 접근 불가
    - `/walk` 로 리다이렉트
- **동시 미션 발생 방지**
    - `clearCurrentMission()` 호출 전에 `triggerNextMission()` 재호출 금지

---

# **함께 논의하고 싶은 내용 (Open Questions)**

- 미션 진행 순서 고정/랜덤
- 미션 실패의 정확한 원인을 주는지 촬영 정확도를 높이기위한 가이드인지
- 분석 시간 오래걸린다면 비동기로 분석 처리 구현해야할지

---

# **용어 정의 (Glossary)**