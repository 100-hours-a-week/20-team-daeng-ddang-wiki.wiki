### - [📄 Notion에서 보기](https://www.notion.so/FE-2e8db125a4f080dbbf4dfb3cbf4c9d64)

# **배경 (Background)**

- **프로젝트 목표 (Objective) :**
    
    단순 산책 기록을 넘어, 산책 중에 실시간 상호작용(영역 점유, 주변 사용자 표시)이 가능한 산책 경험 구축
    
- **문제 정의 (Problem)**:
    - **부정확한 측정**
        
        GPS 지연, 앱 백그라운드 상태 문제로 산책 거리 계산이 신뢰도가 낮거나, 실시간 반영이 느림.
        
    - **UX 문제**
        
        산책 시작 → 산책 진행 → 미션 팝업 → 산책 완료 → 기록 저장 흐름이 이해하기 어려울 수 있음.
        
    - **데이터 동기화 문제**
        
        폴링 방식은 지연이 발생하고 네트워크 비용이 큼.
        
        산책 중 주변 영역 변화, 내 점유 영역 갱신 등은 ****수 초 단위 지연만 있어도 UX가 크게 떨어짐
        
- **가설 (Hypothesis)**
    
    웹소켓 기반의 실시간 GPS 동기화, 점유영역 반영 알고리즘, 가벼운 UI 구조, 최적화된 지도 렌더링을 통해
    
    산책 과정이 자연스럽고 끊김 없이 이어진다면 산책 유지율이 높아질 것
    
- **관련 자료 :**
    - [화면 설계서 : 산책하기 페이지](https://www.figma.com/design/foeRVwKNXNArfCXHOh6t6j/20-team-%EB%8C%95%EB%8F%99%EC%97%AC%EC%A7%80%EB%8F%84?node-id=7223-21707&p=f&t=rT5zOMpUK5NRW2gG-0)

    - [백엔드 API 명세서 : Walk 관련 API](https://github.com/100-hours-a-week/20-team-daeng-ddang-wiki/wiki/2%EB%8B%A8%EA%B3%84-API-%EC%84%A4%EA%B3%84)
        
        
        

---

# **목표가 아닌 것 (Non-goals)**

- 소셜 기능(친구 시스템, 강아지 프로필 공유 등)

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React + Next.js
- **지도 SDK:** Naver Maps
- **전역 상태 관리:** Zustand (userStore, authStore)
- **데이터 Fetching:** Tanstack Query
- **실시간 동기화 방식** : Websocket
    
    점유영역 변화, 돌발 미션 발생 등 실시간 알림을 받아야 하는 이벤트 존재 
    
- **스타일링:** Emotion
- **렌더링 전략:**
    - `/walk` 산책 페이지 : CSR
    - `/walk/complete` 산책 완료 페이지 : CSR

## 주요 페이지 / 컴포넌트 구조

- **페이지 (Pages):**
    - **`/walk` : 산책 페이지**
        - **주요 기능**
            - 전체 산책 흐름 관리 (준비 → 산책 중 → 종료)
            - WebSocket 연결/이벤트 처리
            - walkStore 업데이트
            - `WalkMap`(지도) / `StatusPanel`(산책 진행 상태 패널) / `Popup`(돌발미션) 조합
        - **데이터 로딩 시점**
            - 페이지 진입 시 GPS 권한 체크
            - 산책 시작 후 웹소켓을 통해 실시간 위치 서버에 전송
        - **사용 컴포넌트**
            
            ```tsx
            **WalkPage**
             ├─ WalkMap                # 지도 전체 관리
             │   ├─ CurrentLocationMarker # 사용자의 현재 위치 마커
             │   ├─ MyBlocksOverlay       # 사용자 점유 블록 
             │   │  ├─ BlockPolygon          # 개별 블록
             │   │
             │   ├─ OthersBlocksOverlay   # 다른 사용자의 점유 블록
             │   │  ├─ BlockPolygon      
             │   │  
             │   ├─ WalkPathPolyline      # 산책 경로
             │   
             ├─ WalkStatusPanel         # 산책 시작 / 진행 UI 패널
             │   ├─ WalkStartButton
             │   ├─ QuitButton 
             │   ├─ CompleteButton 
             │   
             ├─ MissionPopupButton # 돌발미션 버튼
             ├─ Modal (global) 
             └─ Toast (global)
            ```
            
        - **라우팅**
            
            `/walk` → 산책 완료 버튼 클릭 → 산책 종료 → `/walk/complete/[walkId]`
            
    - **`/walk/complete/[walkId]` 산책 완료 페이지**
        - **주요 기능**
            - 산책 요약 정보 표시 (시간, 거리, 점유 블록 수)
            - 산책 경로, 점유블록 스냅샷 이미지 표시
            - 돌발미션 결과 확인
                - 실패 미션 클릭 시 실패 사유 팝업 표시
            - 산책 로그 입력 및 저장
        - **사용 컴포넌트**
            
            ```tsx
            WalkResultPage
             ├─ WalkSummarySection        # 산책 요약 정보 (시간/거리/점유블록 수)
             │   ├─ SummaryTimeItem          # 산책 시간
             │   ├─ SummaryDistanceItem      # 이동 거리
             │   ├─ SummaryBlockCountItem    # 점유 블록 수
             │
             ├─ PathMapImage              # 산책 경로 + 점유 블록이 그려진 지도 이미지
             │
             ├─ MissionResultSection      # 돌발 미션 결과 영역
             │   ├─ MissionResultItem         # 개별 미션 결과 아이템
             │   ├─ FailureReasonModal        # 실패 원인 모달
             │
             ├─ WalkLogForm               # 산책 일지 작성 영역
             │   ├─ TextAreaInput            # 후기 입력
             │   ├─ SubmitButton             # 저장 버튼
             │
             ├─ Toast (global)
             └─ Modal (global)
            ```
            
        - **데이터 로딩 시점**
            - 페이지 진입 시 미션 결과 API 요청
                - `GET /api/v3/walks/{walkId}/missions/analysis` 돌발 미션 결과 조회
            - 나머지 데이터는 전역 상태 walkStore에서 읽어옴
                - 시간/거리/점유블록수
                - 산책 경로 및 점유 블록 이미지
        - **라우팅**
            
            **`/walk/complete/[walkId]`**
            
            - 산책 종료 시 자동 이동
            - 확인 버튼 클릭 → `/walk` 산책 페이지로 이동
        - **상태 초기화**
            - 확인 버튼 클릭 후 결과 저장되면 산책 전역 상태 초기화
                
                walkStore.reset()
                
        
- **주요 컴포넌트**
    - **`WalkMap` : 산책 지도**
        - **개요**
            - **역할**
                - 지도 렌더링
                - 현재 위치 마커 유지
                - 지도 중심 이동 (리센터링)
                - 줌, 드래그, 지도 이동 이벤트 처리
                - GPS 위치 변화 감지 → `onLocationUpdate`로 상위(`WalkPage`)로 전달
        - **최소 기능 사양**
            - **지도 인터랙션**
                1. 확대/축소
                    - 네이버 지도 기본 zoom 레벨 사용
                    - 허용 범위 0-18 레벨
                    - 15-18레벨에서만 오버레이 표시
                    - 산책 시작 시 기본 17레벨
                2. 지도 이동 
                    - 지도 드래그 가능
                3. 리센터링
                    - 리센터링 버튼 클릭 시, 다시 내 위치 중심 이동
            - **주변 점유 블록 로딩 범위**
                - 현재 위치 기준 반경 250m 이내 블록만 표시 (7-9블록범위)
                - WebSocket `BLOCKS_SYNC.blocks` 배열 중 현재 위치에서 250m 이하인 블록만 othersBlocks로 반영
        - **Props & Interface**
            
            ```tsx
            interface WalkMapProps {
              currentPosition: LatLng;
              path: LatLng[]; 
              myBlocks: BlockData[];     
              othersBlocks: BlockData[];        
              onLocationUpdate?: (pos: LatLng) => void;
            }
            
            interface LatLng {
              lat: number;
              lng: number;
            }
            
            interface BlockData {
              blockId: string;
              dogId: number;
              occupiedAt?: string;
            }
            ```
            
            - **`currentPosition`**
                - GPS 기반 사용자의 현재 위치
                - 변경될 때마다 사용자 마커 이동, 산책 중인 경우 Polyline 업데이트
            - **`path`**
                - 산책 경로 좌표 배열
                - 새로운 위치 들어올 때마다 push하여 누적
                - Polyline 렌더링에 사용
            - **`myBlocks`**
                - 사용자가 점유한 블록 리스트
                - `BLOCK_OCCUPIED`, `BLOCK_TAKEN` 이벤트 발생 시 갱신
                - `MyBlocksOverlay`에 전달
            - **`othersBlocks`**
                - 주변 다른 사용자들이 점유한 블록 리스트
                - 첫 로딩 API , 산책 중 BLOCKS_SYNC 이벤트로 동기화
                - `OthersBlocksOverlay`에 전달
            - **`onLocationUpdate`** (optional)
                - GPS 위치 변경 시 호출
                - 변경된 위치를 전역 상태에 업데이트
                - LOCATION_UPDATE 웹소켓 전송
        - **내부 상태 & 이벤트**
            - **지도 인스턴스 관리**
                - [naver.maps.Map](http://naver.maps.Map) 생성
                - 마운트 시 최초 한 번 생성
            - **내부 상태**
                - `mapRef` : 네이버 지도 인스턴스
                - `polylineRef` : 사용자 경로 polyline
                - `currentMarkerRef` : 현재 위치 마커
                - 이벤트 리스너 (`dragend`, `zoom_changed`)
            - **이벤트**
                - **GPS 업데이트**
                    - Polyline(산책 경로)에 새로운 점 push
                    - onLocationUpdate 호출 → LOCATION_UPDATE 웹소켓 전송
                - **zoom_changed**
                    - zoom < 15 : 모든 블록 오버레이 숨김
                    - zoom ≤ 15 : 블록 오버레이 노출
                - **dragend** (산책 전)
                    - `GET /api/v3/blocks?lat&lng&radius=` 호출하여 `othersBlocks` 갱신
        - **컴포넌트 구성**
            - `CurrentLocationMarker` : 사용자 위치
            - `WalkPathPolyline` : 산책 경로
            - `MyBlocksOverlay` : 사용자 점유 블록
            - `OtherBlocksOverlay` : 다른 사용자 점유 블록
        - **에러처리 / 엣지 케이스**
            - **currentPosition 없음**
                - 초기 로딩 상태 표시 (로딩 스피너 + 안내 문구)
            - **지도 인스턴스 생성 실패**
                - “지도를 불러오지 못했습니다” 토스트 표시
                - 재시도 버튼 제공 가능
    - **`MissionResultSection` : 돌발 미션 결과**
        - **개요**
            - **역할** :
                - 산책 중 발생한 돌발 미션들의 수행 결과를 보여주는 UI 섹션
                - 산책 결과 페이지에서 표시
                - 각 미션의 결과를 아이콘으로 한눈에 보여줌
                - 실패 아이콘 클릭 시 → 왜 실패했는지 즉시 이해할 수 있도록 원인 메시지 제공
        - **Props & Interface**
            
            ```tsx
            interface MissionResult { 
            	missionId: number;
            	missionType: MissionType; // EX: 'expression', 'action' 
            	isSuccess: boolean; // true = 성공, false = 실패 failReason?: string; // 실패 시 표시할 텍스트 
            } 
            
            interface MissionResultSectionProps { 
            	results: MissionResult[]; // 최대 6개, 응시한 항목만 전달 }
            ```
            
    - **`WalkStatusPanel` : 산책 진행 정보 패널**
        - **개요**
            - **역할**
                - 산책 페이지에서 표시되는 핵심 UI 패널
                - 산책 상태(준비/산책 중)에 따라 노출되는 구성요소가 달라지며
                - 경과시간,거리,점유 블록 수 등의 실제 데이터는 walkStore로부터 전달받아 표시
        - **Props & Interface**
            
            ```tsx
            interface WalkStatusPanelProps {
              onStartWalk: () => void;      // "산책 시작" 클릭 시 호출
              onEndWalk: () => void;        // "산책 종료" 클릭 시 호출
            }
            ```
            
            - **`onStartWalk`:** 산책 시작 버튼 클릭 시 `store.startWalk()` 호출
            - **`onEndWalk`:** 산책 종료 처리 후 반려견 표정 분석 모달 노출
                - 확인 시, 반려견 표정 분석 페이지로 이동
                - 거절 시, `/walk/complete/[walkId]` 산책 완료 페이지로 이동
        - **전역 상태**
            - **walkStore**
                - `walkMode : “idle” | “walking”`
                    - 산책 UI 표시 상태 결정
                - `elapsedTime : number`
                    - 경과 시간(초)
                - `distance : number`
                    - 이동 거리(km)
                - `myBlocks.length : number`
                    - 사용자가 점유한 블록 수
                - `startWalk() : void`
                    - 산책 시작 처리 (모드 전환, 타이머 시작, 웹소켓 CONNECTED)
                - `endWalk() : Promise<void>`
                    - 산책 종료 처리 (모드 전환, 저장 요청, 완료 페이지로 이동)
        - **상태 변화에 따른 UI 구성**
            1. **`walkMode = “idle”` (산책 시작 전)**
                - “산책 준비 완료!” 텍스트
                - 산책 시작 버튼만 표시
                - 경로, 시간, 거리 등의 산책 정보 없음
            2. **`walkMode = “walking”` (산책 중)**
                - 경과 시간
                - 이동 거리
                - 점유 블록 수
                - 산책 취소 버튼
                - 산책 완료 버튼
        - **사용 예시**
            
            ```tsx
            <WalkStatusPanel
              onStartWalk={startWalk}
              onEndWalk={endWalk}
            />
            ```
            
        - **에러처리 / 엣지 케이스**
            - **GPS 신호 없음**
                - `elapsedTime`, `distance` 업데이트 지연 발생 가능
                - 지도 렌더링 멈출 수 있으므로 8초 이상 끊긴 상태 유지될 경우, GPS 신호가 약합니다 토스트
                - 20초 이상 끊긴 상태 유지될 경우 산책 중단 (산책 데이터 초기화, `/walk`로 재진입)
            - **네트워크 끊김 처리**
                - WebSocket 연결이 끊기면 “네트워크 불안정. 재연결 시도 중…” 토스트
                - 3~5초 간격으로 일정 횟수(예: 3~5회) 자동 재연결 시도
                - 지속적으로 재연결 실패 시 산책 중단
                    
                    이때 산책 데이터(경로·거리·시간)는 모두 초기화 (저장 X) 
                    
                - `/walk` 초기 상태로 이동하고, `walkStore.reset()`으로 산책 전역 상태를 모두 초기화
            - **산책 시작 없이 다른 탭에서 /walk로 재진입**
                - `walkStore.walkMode = “idle”` 이면 (산책전)
                    
                    → 준비화면 표시
                    
                - `walkStore.walkMode = “walking”` 이면 (산책 중)
                    
                    → 진행 중 패널 재구성
                    
        - **Storybook**
            - 산책 진행 (정상적인 메인 사용 시나리오)
            - 산책 진행 중에 GPS 끊김
            - 산책 진행 중에 네트워크 끊김
        
    - **`MyBlocksOverlay` : 사용자의 점유 블록**
        - **개요**
            - **역할**:
                - 사용자가 점유한 블록목록(`myBlocks`)을 기반으로
                    
                    각 블록에 대해 `BlockPolygon` 컴포넌트에 위임하여 렌더링하는 오버레이 레이어
                    
                    (실제 폴리곤 생성은 `BlockPolygon` 담당)
                    
                - 산책 중 `BLOCK_OCCUPIED`(점유), `BLOCK_TAKEN`(탈취) 이벤트로 `myBlocks`가 갱신되면
                    
                    자동으로 각 블록에 대응하는 `BlockPolygon`이 `mount`/`unmount` 됨
                    
        - **Props & Interface**
            
            ```tsx
            interface MyBlocksOverlayProps { 
            	map: naver.maps.Map;
            	myBlocks: BlockData[]; // 내가 점유한 블록 리스트 
            	blockSize?: number; // 블록 크기 80m (기본값) 
            }
            ```
            
        - 내부 상태 & 이벤트
            - `polygonRef`
                
                지도에 이미 렌더링된 폴리곤 객체들을 blockId 기준으로 저장하는 Map
                
                diff 기반으로 추가/삭제된 블록만 처리하여 성능 최적화  
                
        - **사용 예시**
            
            ```tsx
            <MyBlocksOverlay map={map} myBlocks={myBlocks} />
            ```
            
    - **`OthersBlocksOverlay` : 주변 사용자 점유 블록 오버레이**
        - **개요**
            - **역할**:
                - 주변 사용자 점유 블록 목록(othersBlocks)를 기반으로
                    
                    각 블록에 대해 `BlockPolygon` 컴포넌트에 위임하여 렌더링하는 오버레이 레이어
                    
                    (실제 폴리곤 생성은 `BlockPolygon` 담당)
                    
                - **산책 전**
                    
                    드래그/줌 변경 시
                    
                    → `GET /api/v3/blocks?lat= &lng=&radius=`  조회
                    
                    → `othersBlocks` 갱신 
                    
                - **산책 중**
                    
                    WebSocket `BLOCKS_SYNC`(인접 블록 갱신), `BLOCK_TAKEN`(블록 탈취) 기반 `othersBlocks` 실시간 갱신
                    
        - **Props & Interface**
            
            ```tsx
            interface OthersBlocksOverlayProps {
            	map: naver.maps.Map;
              othersBlocks: BlockData[];  // 주변 사용자 점유 블록 리스트 (HTTP or WebSocket 기반)
              blockSize?: number;         // 기본 80m
            }
            ```
            
        - **내부 상태 & 이벤트**
            - 변경 사항 React 렌더링에 따라 자동 diff 처리 됨
        - **사용 예시**
            
            ```jsx
            <OthersBlocksOverlay map={map} othersBlocks={othersBlocks} />
            ```
            
    - **`BlockPolygon` : 개별 블록 컴포넌트**
        - **개요**
            - **역할**
                - `blockId` 를 기반으로 해당 블록의 4개 꼭짓점 좌표를 계산하고 Polygon 생성/제거(cleanup)
                - 각 오버레이(`MyBlocksOverlay` / `OthersBlocksOverlay`)에서 공통적으로 사용하는 UI 모듈
        - **Props & Interface**
            
            ```tsx
            interface BlockPolygonProps { 
            	map: naver.maps.Map;
            	block: BlockData; // blockId, dogId 포함한 데이터 
            	isMine?: boolean; // 기본값 false, 색상 결정 
            	blockSize?: number; // 블록 한 변의 크기 (기본 80m) 
            }
            ```
            
        - **내부 로직**
            1. `blockId` 좌표 파싱 (`lat`, `lng`)
            2. 블록의 4개 꼭짓점 좌표 계산
                - `lngOffset` : blockSize를 경도(m) → 경도도(degree)로 변환
                - `latOffset` : blockSize를 위도(m) → 위도도(degree)로 변환
                
                ```tsx
                topLeft = (lat, lng)
                topRight = (lat, lng + lngOffset)
                bottomRight = (lat - latOffset, lng + lngOffset)
                bottomLeft = (lat - latOffset, lng)
                ```
                
            
            3. new naver.maps.Polygon() 생성
            
            1. mount 시 지도에 추가
            2. unmount 시 polygon.setMap(null)로 제거
        - **사용 예시**
            
            ```jsx
            <BlockPolygon map={map} block={block} isMine />
            ```
            
        
    - **`MissionPopupButton` : 돌발미션 버튼**
        - **개요**
            - 역할 : 산책 중에 랜덤하게 버튼을 보여준다. 10초카운트를 세고, 좌우 영역이 줄어들고, 10초가 지난경우 사라진다.
        - Props & Interface
            
            ```jsx
            interface MissionPopupButtonProps { 
            	missionId: number; // 발생한 미션 ID 
            	onOpenMission: (missionId: number) => void; // 클릭 시 실행되는 핸들러 
            	isActive: boolean; // 버튼 표시 여부 (미션 발생 시 true) 
            }
            ```
            
        - **사용 예시**
            
            ```tsx
            <MissionPopupButton 
            	missionId={currentMission.id} 
            	missionType={currentMission.type} 
            	isActive={!!currentMission} 
            	onOpenMission={(id) => openMissionModal(id)} 
            />
            ```
            
        - **에러 처리 / 엣지 케이스**
            - 미션 도중 네트워크 끊김
            - 미션 수락했지만 촬영 권한 없음
            - 미션이 끝났는데 WebSocket 지연으로 버튼 남아있음
            - 미션 여러 개가 동시 발생
        - **내부 상태 & 이벤트**
            - 버튼 on/of
            - 모달 오픈 여부
        - **전역 상태(walkStore/missionStore)**
            - missionStore의 currentMission 존재 여부에 따라 isActive 결정
        - **Storybook**
            - default : 정상 미션 발생 시나리오 (버튼 노출)
    
    ## **상태 관리 전략 (State Management Strategy)**
    
    - **Global State(Zustand Store)**
        - **walkStore**
            
            ```jsx
            interface WalkState {
              walkMode: 'idle' | 'walking';
              walkId: number | null;
            
              currentPosition: LatLng | null;
              path: LatLng[];
              myBlocks: BlockData[];
              othersBlocks: BlockData[];
            
              elapsedTime: number | null;
              distance: number | null;
              snapshotImage: string | null;
              
            
              setPosition: (pos: LatLng) => void;
              addPathPoint: (pos: LatLng) => void;
              addMyBlock: (block: BlockData) => void;
              setOthersBlocks: (blocks: BlockData[]) => void;
              setSnapshotImage: (img: string) => void;
              startWalk: (walkId: number) => void;
              endWalk: () => void;
              reset: () => void;
            }
            
            ```
            
            - `walkMode` : 산책 모드 (시작 전 | 진행 중)
            - `currentPosition` : 현재 위치
            - `path` : 산책 경로
            - `myBlocks` : 점유 블록
            - `othersBlocks` : 주변 사용자 블록
            - `elapsedTime` : 산책 경과 시간
            - `distance` : 이동 거리
            - `snapshotImage` : 산책 경로 및 점유 블록이 그려진 지도 이미지
            - `startWalk()` : 산책 시작 시 산책 초기 세팅 (walkId 저장, 타이머 시작 등)
            - `endWalk()` : 산책 종료 시 (타이머 정지, snapshot 이미지 생성 등)
            - `reset()` : 산책 완료 페이지에서 확인 버튼 클릭 시
            - `setCurrentPosition()` : GPS 위치 변경 발생 시
            - `addMyBlock()` : `BLOCK_OCCUPIED` 이벤트 수신 시
            - `setOthersBlocks()` : `BLOCKS_SYNC` 이벤트 수신 시
    - **Local State (React `useState`, `useReducer`)**
        - 모달 열림/닫힘 상태
        - UI 인터랙션: 리센터링 버튼 클릭 여부
    - **Server Cache State (Tanstack Query)**
        - 산책 완료 페이지 전용 API 캐싱:
            - `GET /api/v3/walks/{walkId}/missions/analysis` (돌발 미션 분석 결과)
        - 산책 중에는 대부분 WebSocket 기반이므로 Tanstack Query 사용 빈도는 적으나,
            
            완료 페이지나 리캡 페이지에서의 “조회 데이터”는 캐싱 적합.
            
    
    ## **API 연동 (API Integration)**
    
    - **호출할 주요 백엔드 API 목록**
        - **산책 세션/기록 관련**
            - `POST /api/v3/walks` — 산책 시작 → walkId 생성
            - `POST /api/v3/walks/{walkId}/diarie`s — 산책 일지 작성
            - `POST /api/v3/walks/{walkId}` — 산책 종료
            - `GET /api/v3/walks/{walkId}/missions/analysis` — 산책 완료 후 미션 결과 조회
            - `POST /api/v3/walks/{walkId}/log` — 산책 일지 저장
        - **점유 블록**
            - `GET /api/v3/blocks?lat&lng&radius` — 산책 전 지도 드래그 시 주변 블록 조회
            - **WebSocket**
                - `CONNECT` - 산책 세션 웹소켓 연결
                - `LOCATION_UPDATE` — 실시간 사용자 위치 전송
                - `BLOCK_OCCUPIED` — 블록 점유 성공
                - `BLOCK_TAKEN` — 다른 사용자가 블록 탈취
                - `BLOCKS_SYNC` — 주변 블록 상태 전체 동기화
    - **API 호출 처리 정책**
        - **산책 전 (idle):**
            - 지도 이동/확대/축소 시 → `/blocks?lat&lng&radius` 호출
            - 로딩 중에는 Skeleton or small spinner 표시
        - **산책 중 (walking):**
            - REST API 거의 없음
            - 모든 위치/블록 정보는 WebSocket 기반
            - 오류 발생 시 → 토스트 + WebSocket 재연결 로직
        - **산책 종료:**
            - `/walks/end` 요청 후 walkId 전달 → 완료 페이지로 라우팅
    
    ## **라우팅 (Routing)**
    
    - Next.js File-based Routing 사용.
    - **`/walk`**
        - 산책 준비 → 산책 중 → 종료까지 전체 흐름 관리
    - **`/walk/complete/[walkId]`**
        - 산책 요약/경로/점유 블록/미션 결과 표시
        - “확인” → /walk 로 돌아가고 walkStore 초기화
    - 인증이 필요한 페이지 → 미들웨어 또는 클라이언트에서 authStore 체크 후 리다이렉트 처리
    - 산책 중 페이지 이탈 시 → 사용자 확인 모달 표시
    - **WebSocket 연동 흐름**
        - `CONNECTED` 이벤트로 서버 세션 연결
        - 위치 변경 시 → `LOCATION_UPDATE` 전송
        - 서버 이벤트 수신 시 walkStore 갱신
    
    ## **폼 처리 및 유효성 검증 (Forms & Validation)**
    
    - **산책 일지 작성 (`WalkLogForm`)**
        - React Hook Form의 useForm 사용
        - 필드: 내용(textarea)
        - 제출 시:
            - POST `/walks/{walkId}/diaries`
            - 성공 → 토스트 + 다음 화면 이동

---

# **이외 고려사항들 (Other Considerations)**

- **지도 렌더링 최적화**
    - zoom < 15에서는 블록 오버레이 숨김 → 성능 최적화
    - polygonRef(Map) 기반 diff 렌더링으로 불필요한 재생성 방지
- **WebSocket 재연결 정책**
    - 네트워크 끊김/일시중지 시 reconnect 전략 필요

# **함께 논의하고 싶은 내용 (Open Questions)**

# **용어 정의 (Glossary)**