# 공통 도메인 테크스펙
- [Notion 링크 (위키와 동일하게 작성된 문서)](https://www.notion.so/FE-2e6db125a4f080d4bdf9d81f136fbd24)
# **배경 (Background)**

- **프로젝트 목표(Objective):**
    
    공통 UI 영역(Header, BottomNav, Modal, Toast 등)의 기반 구조를 표준화하고, 전역 상태 및 공통 컴포넌트들의 성능/UX 품질을 개선하는 것을 목표로 한다.
    
- **문제 정의 (Problem) :**
    - **공통 UI의 일관성 부족**
        
        각 도메인별 페이지에서 Header, BottomNav, Modal, Toast 등의 구성 요소가 동일한 구조로 사용되지 않거나, 페이지별로 조건 분기가 제각각 존재함.
        
        - 뒤로가기 아이콘의 표시 조건이 페이지마다 다름
        - Bottom Navigation 노출 규칙이 불분명
        - 레이아웃 구조가 통일되지 않아 유지보수비 증가
    - **전역 상태 관리의 부재**
        
        공통 UI에 대한 상태(Store)가 분리되지 않아 다음과 같은 문제가 발생함:
        
        - 특정 UI를 전체 페이지 어디에서든 노출해야 할 때(예: Toast, Modal, 네비게이션 표시/숨김) 전역 제어가 불가해 구조가 비효율적
        - Toast/Modal/BottomNav는 여러 페이지에서 호출되고, 라우팅과 독립적으로 나타내야 함
        - 공통 UI가 여러 페이지에서 개별적으로 관리 → 중복 코드 증가
    - **UX 저하 및 논리 충돌**
        - 모달 중복 호출
        - 토스트 중복 표시
        - 특정 상황(촬영 중/미션 중 등)에서 헤더 상태 변경 조건이 혼재됨
    - **성능 저하 가능성**
        - 공통 UI가 페이지마다 렌더링될 때 불필요한 연산 발생
- **가설 (Hypothesis):**
    
    공통 UI 컴포넌트(Header, BottomNav, Modal, Toast 등)를
    
    전역 단위 Layout + Zustand Store 기반으로 표준화하고,
    
    Tanstack Query를 도입해 일관된 상태/렌더링 구조를 갖춘다면:
    
    - 페이지 간 UI 일관성이 확보되고
    - 중복 로직이 제거되며
    - UX 오류가 현저히 감소하고
    - 개발자가 새 페이지를 만들 때 필요한 비용이 크게 줄어들며
    - 전체 성능(LCP/TTI)도 개선된다.
- **관련 자료:**
    - **화면 기획/디자인:**
        
        https://www.figma.com/design/foeRVwKNXNArfCXHOh6t6j/20-team-%EB%8C%95%EB%8F%99%EC%97%AC%EC%A7%80%EB%8F%84?node-id=7223-21707&p=f&t=xJvDEeon7npSFTYH-0
        

---

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- 다크 모드
- 완전한 디자인 시스템 구축

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 아키텍처 개요 **(Architecture Overview)**

- **프레임워크/라이브러리:** React(v19) + Next.js(v16)
- **상태관리(State):** Zustand
- **스타일링:** Emotion
- **폼(Form) 관리:** React-Hook-From + Zod
- **데이터 페칭:** Tanstack Query

## 주요 페이지 / 컴포넌트 구조

- **페이지 (Pages):**
    - **`/` : 루트경로**
        - 페이지 실체 없음. 렌더링 하지 않고 즉시 산책 페이지로 리다이렉트
        - `/` → `/walk`
- **주요 컴포넌트 (Components):**
    - **`Header` : 헤더**
        - **개요 (Overview)**
            - **역할**
                - 산책하기 페이지를 제외한 모든 페이지에서 사용
                - 페이지 제목 표시, 뒤로가기 버튼 요소를 조건에 따라 렌더링
            - **디자인 시안**
                - 뒤로가기 버튼 없는 페이지
                    
                    발자국/헬스케어/랭킹/마이페이지 등 루트페이지 
                    
                - 뒤로가기 버튼 있는 페이지
                    
                    상세 페이지 (발자국 상세, 리캡, 사용자 정보, 반려견 정보, 돌발 미션, 표정분석, 헬스케어 촬영 및 결과 페이지, 업적페이지)
                    
            - **핵심 기능**
                - 페이지별 옵션 (showBackButton, showTitle)에 따라 UI 동적 구성
                - 뒤로가기 버튼 누르면 이전 페이지로 네비게이션 처리
        - **Props & Interface**
            
            ```tsx
            interface HeaderProps {
            	title: string;
            	showBackbutton: boolean;
            	onBack?: () => void;
            }
            ```
            
            - `title` : 표시할 페이지 제목
            - `showBackButton` : 뒤로가기 버튼 표시 여부
            - `onBack` (optional) :
                - 뒤로가기 버튼 클릭 시 호출되는 콜백
                - 보통 router.back() 또는 navigate(-1)
        - **내부 상태 & 이벤트 처리**
            - Header 자체는 로컬 상태 없음
            - **이벤트**
                - `handleBackClick` → `onBack()`호출
        - **사용 예시**
            1. 뒤로가기 있는 경우 
                
                ```tsx
                <Header 
                	title="산책 기록"
                	showBackButton
                	onBack={() => navigate(-1)}
                />
                ```
                
            2. 뒤로가기 없는 경우
                
                ```tsx
                <Header 
                  title="발자국"
                  showBackButton={false}
                />
                ```
                
            3. 촬영 시작 시,  뒤로가기 숨김
                
                ```tsx
                <Header
                  title="돌발 미션"
                  showBackButton={missionState !== "capturing"}
                />
                ```
                
        - **에러처리 / 엣지 케이스**
            
            뒤로가기 콜백 미지정 시, 기본적으로 router.back() 수행
            
    - **`BottomNav` : 하단 탭**
        - **개요**
            - **역할**
                - 전역 하단 탭
                - 산책/발자국/헬스케어/랭킹/마이페이지로 이동
            - **노출 조건**
                - Root 페이지에서만 노출
                - `/walk` 산책
                - `/footprints` 발자국
                - `/healthcare` 헬스케어
                - `/ranking` 랭킹
                - `/mypage` 마이페이지
        - **props & interface**
            
            ```tsx
            interface BottomNavProps {
              currentPath: string;   // 현재 선택된 탭 경로
              onNavigate: (path: string) => void;  // 탭 클릭 시 이동 처리
            }
            ```
            
            - `currentPath` : 현재 활성화된 탭 강조 표시 (ex. “/walk”)
            - `onNavigate` : 사용자가 탭 아이템 선택 시 실행, router.push 처리
        - **Navigation Items**
            
            ```tsx
            interface NavItem {
              path: string;
              label: string;
              icon: ReactNode;    // 비활성 아이콘
              activeIcon: ReactNode; // 활성 아이콘
            }
            ```
            
            **탭 구성 요소**
            
            - 발자국
                - path: `/footprints`
                - label: “발자국”
            - 헬스케어
                - path: `/healthcare`
                - label: “헬스케어”
            - 산책하기
                - path: `/walk`
                - label: "산책하기"
            - 랭킹
                - path: `/ranking`
                - label: "랭킹"
            - 마이페이지
                - path: `/mypage`
                - label: "마이페이지"
        - **내부 상태 & 이벤트**
            - 상태 없음, 활성 탭의 경우 부모가 currentPath로 관리
            - 클릭 이벤트
                
                ```tsx
                const handleClick = (path) => {
                  onNavigate(path); // router.push(path)
                };
                ```
                
            - 아이템 active 상태 : `currentPath === item.path`로 판별
        - **사용 예시**
            
            ```tsx
            import BottomNav from '@/components/common/BottomNav';
            
            function Layout() {
              const location = useLocation();
              const navigate = useNavigate();
            
              return (
                <>
                  <Outlet />
                  <BottomNav 
                    currentPath={location.pathname}
                    onNavigate={(path) => navigate(path)}
                  />
                </>
              );
            }
            ```
            
    - **`Modal` : 전역 모달**
        - **개요**
            - **역할**
                
                확인/취소, 알림, 정보 안내, 권한 필요 안내 등을 위해 사용 
                
            - **노출 조건**
                
                useModalStore 상태에 따라 App 레이아웃 최상단에서 전역적으로 렌더링
                
            - **사용 예시**
                - 산책 종료 시 확인 모달
                - 로그인 필요 안내
                - GPS 권한 필요 안내
        - **Props & Interface**
            - 전역 스토어로 제어되므로 직접 props 받지 않고, store에 등록된 옵션을 기반으로 렌더링
            
            ```tsx
            interface ModalOptions {
              title: string;
              message?: string;
              type?: "alert" | "confirm"; 
              confirmText?: string;
              cancelText?: string;
              onConfirm?: () => void;
              onCancel?: () => void;
            }
            ```
            
            **필드 설명**
            
            - **`title`** : 모달 제목
            - **`message`** (선택) : 모달 본문, 없을 경우 null
            - **`type`** (선택)
                - `“alert”`: 확인 버튼 1개
                - `“confirm”` : 확인/취소 버튼 모두 표시
                - 기본값 : `“alert”`
            - **`confirmText`** / **`cancelText`** (선택)
                - 기본값: “확인”, “취소”
            - **`onConfirm`** (선택)
                - 확인 버튼 클릭 시 실행되는 콜백
            - **`onCancel`** (선택)
                - 취소 버튼 클릭 시 실행되는 콜백
                - 없는 경우 단순 닫힘 처리
        - **useModalStore**
            
            ```tsx
            interface ModalStore {
              isOpen: boolean;
              options: ModalOptions | null;
              openModal: (options: ModalOptions) => void;
              closeModal: () => void;
            }
            ```
            
        - **내부 상태 & 이벤트 처리**
            - 상태는 전부 `useModalStore`에서 관리
            - 렌더링 시
                - isOpen이 true일 때만 렌더링
                - 옵션에 따라 UI/버튼 개수/dim 처리 변경
            - 이벤트 처리
                - confirm 클릭 : onConfirm 실행 후 closeModal()
                - cancel 클릭 : onCancel 실행 후 closeModal()
                - backdrop 클릭 시 모달 닫히지 않음
        - **사용 예시**
            1. 기본 알림 모달
                
                ```tsx
                openModal({
                  title: "네트워크 상태를 확인해주세요.",
                });
                ```
                
            2. 본문 포함 알림 모달
                
                ```tsx
                openModal({
                  title: "위치 정보를 가져올 수 없어요",
                  message: "위치 서비스(GPS)가 켜져있는지 확인해주세요.",
                  confirmText: "확인", // 기본값이므로 생략 가능 
                });
                ```
                
            3. 확인/취소 모달
                
                ```tsx
                openModal({
                  type: "confirm",
                  title: "산책을 종료하시겠어요?",
                  message: "지금까지의 기록이 저장됩니다.",
                  confirmText: "종료하기",
                  cancelText: "계속하기",
                  onConfirm: handleEnd,
                });
                
                ```
                
        - **에러처리 / 엣지케이스**
            - title 없는 경우 렌더링 하지 않음
            - onConfirm/onCancel 누락 시 closeModal()만 실행
            - 모바일 웹에서 스크롤 고정 필요 (body.modal-open 클래스 추가)
    - **`Toast` : 전역 토스트**
        - **개요**
            - **역할** : 사용자 동작의 성공/실패/안내 메시지를 화면 상단에 3초간 노출
            - **특징**
                - 페이지 이동과 관계없이 화면 최상단 레이어에 표시
                - 3초 노출 후 자동으로 사라짐
                - useToastStore로 상태 관리
            - **사용 시나리오**
                - 분석 요청 성공/실패
                - 반려견 정보 수정 성공
                - 산책 기록 저장 성공 등
        - **props & interface**
            
            ```tsx
            interface ToastOptions {
              message: string;
              type?: "success" | "error" | "info";
              duration?: number; 
            }
            ```
            
            - `message` : 토스트에 표시할 텍스트
            - `type` (선택) : 스타일 변경용 타입
                - success : 초록색
                - error : 빨간색
                - info : 검정색 (기본값)
            - `duration` (선택) : 표시 시간
                - 기본 3000ms
        - **useToastStore**
            
            ```tsx
            interface ToastStore {
              isOpen: boolean;
              options: ToastOptions | null;
              showToast: (options: ToastOptions) => void;
              hideToast: () => void;
            }
            ```
            
            - `isOpen` : 토스트 화면 표시 여부
            - `options` : 현재 토스트가 화면에 보여줄 옵션 (message, type 등)
            - `showToast`: 토스트 띄우는 함수 (토스트 요청 전역으로 전달)
            - `hideToast` : 토스트 닫는 함수
        - **사용 예시**
            1. 성공 메시지
                
                ```tsx
                showToast({ message: "저장되었습니다!", type: "success" });
                ```
                
            2. 오류 메시지
                
                ```tsx
                showToast({ message: "위치 정보를 가져올 수 없습니다.", type: "error" });
                ```
                
            3. 표시 시간 변경 (1초)
                
                ```tsx
                showToast({ message: "업데이트 완료", duration: 1000 });
                ```
                
        - **에러처리 / 엣지 케이스**
            - message 비어있을 경우 렌더링하지 않음
            - 중복 호출 시 마지막 호출 기준으로 갱신
            - 토스트 표시가 페이지 스크롤에 영향 주지 않음

## **상태 관리 전략 (State Management Strategy)**

- **Global State (Zustand Stores):**
    - **`useModalStore` - 전역 모달 상태**
        - 역할
            
            앱 어디서든 페이지 이동과 관계 없이 모달을 띄우거나 닫을 수 있는 전역 상태 관리
            
        - Interface
            
            ```tsx
            interface ModalOptions {
              title: string;
              message?: string;
              type?: "alert" | "confirm"; 
              confirmText?: string;
              cancelText?: string;
              onConfirm?: () => void;
              onCancel?: () => void;
            }
            
            interface ModalStore {
              isOpen: boolean;
              options: ModalOptions | null;
              openModal: (options: ModalOptions) => void;
              closeModal: () => void;
            }
            ```
            
        - **초기화 / 동작 규칙**
            - `openModal(options)` 호출 시 전역 모달 즉시 표시
            - 페이지 이동과 무관하게 유지
            - `closeModal()` 호출 시 상태 초기화
            - confirm 모달은 `onConfirm` 수행 후 자동 close
    - **`useToastStore` - 전역 토스트 상태**
        - 역할
            
            성공/실패/안내 메시지를 3초간 화면에 노출하는 전역 토스트
            
        - 인터페이스
            
            ```tsx
            interface ToastOptions {
              message: string;
              type?: "success" | "error" | "info";
              duration?: number; // 기본: 3000
            }
            
            interface ToastStore {
              isOpen: boolean;
              options: ToastOptions | null;
              showToast: (options: ToastOptions) => void;
              hideToast: () => void;
            }
            ```
            
        - 초기화/동작 규칙
            - showToast : 즉시 토스트 표시
            - duration 이후 자동 hide + 상태 초기화
            - 페이지 이동과 무관하게 레이아웃에서 항상 감지
        
    - **`useBottomNavStore` - 하단 탭 상태**
        - **역할**
            
            어떤 페이지에서 하단 탭 보이게할지 숨길지 결정
            
        - **인터페이스**
            
            ```tsx
            interface BottomNavState {
              isVisible: boolean;
              show: () => void;
              hide: () => void;
            }
            ```
            
        - **동작**
            - 로그인 / 리캡 상세 / 사용자 정보 등의 서브페이지에서 hide
            - 주요 5개 페이지(산책, 발자국, 헬스케어, 마이페이지, 랭킹)에서는 show

- **Local State (React `useState`, `useReducer`):**
    
    단일 컴포넌트 내 UI 상태
    
    - **사용 예**
        - 폼 입력 값
        - UI 내부 토글
        - 드롭다운 열림 상태
    - **원칙**
        - 단일 컴포넌트에서만 사용하고, 전역적 영향이 없는 경우 로컬 상태 사용
        - 페이지 간 공유가 필요한 상태는 zustand로 관리
- **Server Cache State (Tanstack Query):**
    - **역할 :** API 응답 데이터 캐싱
    - **서버 상태로 관리하는 데이터**
        - 점유 영역 상태
        - 반려견 표정 분석 결과
        - 산책 기록 리스트
        - 랭킹 리스트 데이터 등
    - **특징**
        - `refetch` : 데이터 재요청
        - `staleTime` : 데이터 신선하다고 판단되는 시간 (재요청 X)
        - `cacheTime` : 메모리 유지시간 (백그라운드 캐시)
            - 다른 페이지 갔다 오는 경우

## **라우팅 (Routing)**

- Next.js App Router 기반의 File-based Routing 사용
- 메인 기능들은 BottomNav 탭을 중심으로 이동
- 이 외에도 로그인 여부 등 상황에 따라 각 페이지로 접근 제어

- **기본 라우팅 규칙**
    1. 최초 접속(`/`) 시 자동으로 `/walk`로 리다이렉트
        
        `/walk`는 서비스의 핵심 기능인 산책하기
        
    2. 로그인이 필요한 페이지 접근 시 제한
        
        헬스케어, 마이페이지 접근 시 로그인 유도 페이지(`/login/required`)로 리다이렉트
        
- **BottomNav 기반 주요 페이지 라우팅**
    
    아래 메인 페이지들은 모두 BottomNav에 노출되며, 
    
    사용자가 탭 클릭 시 Client-side Navigation으로 이동
    
    | 탭 | 경로 | 설명 |
    | --- | --- | --- |
    | 산책하기 | `/walk` | 메인 기능 (산책기록 + 영역점유) |
    | 발자국 | `/footprint` | 헬스케어/산책 기록 목록 및 상세 |
    | 헬스케어 | `/healthcare` | 걸음 분석 및 헬스케어 챗봇 |
    | 랭킹 | `/ranking` | 개인/지역 랭킹 |
    | 마이페이지 | `/mypage` | 사용자 정보/반려견 정보/리캡으로 연결 |
    
    **주요 페이지별 컴포넌트 구조**
    
    - **`/walk` : 산책 페이지**
        
        ```bash
        WalkPage
         ├─ MapContainer
         │   ├─ PathPolylineLayer
         │   ├─ TerritoryPolygonLayer
         │   └─ NearbyCompetitorAlert
         ├─ WalkStatusPanel
         │   ├─ Timer
         │   ├─ DistanceIndicator
         │   └─ WalkControlButtons   
         ├─ MissionPopup
         ├─ Toast (global)
         └─ Modal (global)
        ```
        
        - **MapContainer** : 지도를 띄우고 현재 위치,경로,블록을 그리는 지도 영역
            - **PathPolylineLayer** : 실시간 산책 경로로, 지도 위에 렌더링
            - **TerrritoryPolygonLayer** :  점유 블록으로, 지도위에 렌더링
            - **NearbyCompetitorAlert** : 내 주변 영역을 점유 중인 다른 사용자 감지 시 알림 UI
        - **WalkStatusPanel** : 하단 산책 상태 패널. 산책시간/거리/중단/완료 버튼 제어하는 UI
            - **Timer** : 경과 시간 실시간 값 계산 및 표시
            - **DistanceIndicator** : 이동거리 실시간 값 계산 및 표시
            - **WalkControlButtons** : 산책 제어 버튼 (취소하기, 계속 산책하기, 산책 완료)
        - **MissionPopup** : 돌발미션 팝업
        - **Toast** (global) : 상태 변경 메시지(성공/실패/안내)를 상단에 표시하는 전역 UI
        - **Modal** (global) : 산책 종료, GPS 권한, 에러 알림 등 전역 모달 UI
    - **`/footprint` : 발자국 페이지**
        
        ```bash
        FootprintPage
         ├─ Calendar       # 캘린더
         ├─ FootprintDailyList  # 해당 날짜 데이터 리스트
         │   ├─ WalkSummaryCard         # 산책일지
         │   └─ HealthcareSummaryCard   # 헬스케어 
         ├─ EmptyState           # 해당 날짜 기록 없을 때
         ├─ BottomNav (global)
         ├─ Toast (global)
         └─ Modal (global)
        ```
        
        - **MonthCalendar** : 월 단위 캘린더
        - **FootprintDailyList** : 해당 날짜의 산책기록, 헬스케어 기록 결과 리스트
            - **WalkSummaryCard** : 산책일지 카드, 클릭 시 상세페이지로 이동
            - **HealthcareSummaryCard** : 헬스케어 카드, 클릭 시 상세페이지로 이동
            - **EmptyState** : 기록 없는 경우
    - **`/healthcare` : 헬스케어 페이지**
        
        ```bash
        HealthCarePage
        ├─ VideoUploadButton # 동영상 업로드
        ├─ VideoRecordButton # 직접 촬영
        ├─ VideoRecordSection # 영상 촬영 화면
        │ ├─ VideoRecordPreview 
        │ ├─ RecordButton 
        │ └─ RecordTimer # 타이머 오버레이
        ├─ VideoAnalysisResults # 분석 결과 화면
        │ ├─ LoadingSpinner
        │ ├─ AnalysisResults
        │ │ ├─ ResultDescription # 결과 내용
        │ │ └─ ResultVideoPlayer # 촬영한 영상
        │ └─ downloadResultsButton 
        ├─ ChatbotSection # 챗봇
        │ ├─ ChatHeader
        │ ├─ ChatMessageList
        │ │ ├─ ChatMessage 
        │ │ └─ ChatImageMessage 
        │ ├─ ChatTypingIndicator # (...)
        │ ├─ ChatInputArea
        │ │ ├─ TextInput
        │ │ ├─ SendButton
        │ │ └─ UploadButton # 사진 파일 업로드
        │ └─ ChatCloseButton
        ├─ Toast (global)
        └─ Modal (global)
        ```
        
    - **`/ranking` : 랭킹 페이지**
        
        ```bash
        RankingPage
         ├─ RankingTabBar
         │   └─ TabButton # (지역 / 개인)
         ├─ RankingContent 
         │   ├─ LocalRankingSection      # 지역 랭킹
         │   │    ├─ RegionSelector      # 지역 선택 (도/시, 시/구 선택)
         │   │    ├─ RankingList
         │   │    │     └─ LocalRankingItem
         │   │    └─ ScrollToTopButton
         │   └─ PersonalRankingSection    # 개인 랭킹
         │         ├─ RankingList
         │         │     └─ PersonalRankingItem
         │         └─ ScrollToTopButton
         ├─ BottomNav (global)
         ├─ Toast (global)
         └─ Modal (global)
        
        ```
        
    - **`/mypage` : 마이페이지**
        
        ```bash
        MyPage
         ├─ MyPageHeader
         ├─ UserProfileSection
         │   ├─ ProfileImage
         │   ├─ DogName
         │   ├─ UserStatsSummary # 포인트 / 호칭
         │   └─ WalkingStatsSummary        # 산책 횟수 / 총 산책 거리
         ├─ AchievementSummaryList
         │   ├─ AchievementItem # 최근 업적 (최대 3개)
         │   └─ ViewAllButton   # 모든 업적 보기
         ├─ MyPageMenuList
         │   ├─ MenuItem # 반려견 정보 관리
         │   ├─ MenuItem # 회원 정보 관리
         │   └─ MenuItem # 리캡 
         ├─ LogoutButton
         └─ Modal (global)   
        ```
        

---

# **이외 고려사항들 (Other Considerations)**

# **함께 논의하고 싶은 내용 (Open Questions)**

# **용어 정의 (Glossary)**