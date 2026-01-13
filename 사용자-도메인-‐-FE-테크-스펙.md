# 사용자 도메인 - FE 테크스펙
- [notion 링크(위키 내용과 동일)](https://www.notion.so/FE-2e7db125a4f0806788d1c6ddeb14d70d)
# **배경 (Background)**

- **프로젝트 목표 (Objective):** 서비스 이용에 필요한 사용자 로그인, 약관 동의, 회원가입, 사용자 정보 등록/수정, 회원 탈퇴를 일관되고 직관적인 흐름으로 구성해 사용자 경험을 향상시키고, 서비스 접근성을 극대화
- **관련 자료:**
    - [화면 기획/디자인(Figma): 로그인, 약관동의, 사용자 정보페이지, 회원탈퇴 등](https://www.figma.com/design/foeRVwKNXNArfCXHOh6t6j/20-team-%EB%8C%95%EB%8F%99%EC%97%AC%EC%A7%80%EB%8F%84?node-id=7223-21707&p=f&t=rT5zOMpUK5NRW2gG-0)
        
        
    - [백엔드 API 명세서: Auth / User 관련 API](https://github.com/100-hours-a-week/20-team-daeng-ddang-wiki/wiki/2%EB%8B%A8%EA%B3%84-API-%EC%84%A4%EA%B3%84)
        
        
        

---

# **목표가 아닌 것 (Non-goals)**

**이번 프로젝트에서 다루지 않는 내용:**

- 소셜 로그인 종류 확장(예: 구글, 애플)
- 권한에 따른 Admin 페이지 구현

---

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

### **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React + Next.js
- **인증 방식:** 카카오 OAuth
- **상태 관리:** Zustand (userStore, authStore)
- **데이터 캐싱:** React Query (사용자 정보 조회)
- **폼 처리:** React Hook Form
- **스타일링:** Emotion
- **렌더링 전략:**
    - `/login` 로그인 페이지: CSR
    - `/terms` 약관 동의 페이지 : SSG
    - `/user/info` 사용자 정보 페이지: CSR
    - `/mypage` 마이페이지 : CSR

## 주요 페이지 / 컴포넌트 구조

- **페이지 (Pages):**
    - **`/login` : 로그인 페이지**
        - **주요 기능** : 카카오 소셜 로그인
            - 로그인 버튼 클릭 시, 백엔드의 OAuth redirect URL로 이동
            - 로그인 성공 후, 신규 회원의 경우 약관동의 필요
        - **사용 컴포넌트**
            - `kakaoLoginButton` : 카카오로 로그인 버튼
            - `header` : 뒤로가기 숨김
            - `logoImage` : 서비스 로고 화면 중앙에 노출
        - **라우팅**
            - `/login` → 사용자가 카카오로 로그인 클릭 시 → 로그인/회원가입
                
                → 신규 회원의 경우  `/signup/terms` (약관 동의 페이지)로 이동
                
                → 기존 회원의 경우 `/walk` 로 이동
                
    - **`/oauth/kakao/callback` : 카카오 로그인 콜백 처리 페이지**
        - **주요 기능**
            - UI가 거의 없는 처리페이지
            - 카카오 인증 후 전달받은 인증 코드 처리
            - 백엔드 OAuth 로그인/회원가입 API 호출
            - 로그인 시 산책페이지로 라우팅
            - 회원 가입 시 약관 동의 페이지 라우팅
        - **사용 컴포넌트**
            - 로딩 스피너 (인증 코드 처리하는 동안 표시)
        - **라우팅**
            - 카카오 인증 → `/oauth/kakao/callback?code=xxx`
                
                → 프론트에서 코드 추출
                
                → POST `/api/v3/auth/login`
                
                → 백엔드 응답 `isNewUser`에 따라 분기 
                
                신규 회원 → `/signup/terms`
                
                기존 회원 → `/walk`
                
    - **`/signup/terms` : 약관 동의 페이지**
        - **주요 기능**
            - 신규 회원만 접근
            - 동의 시, 카카오 정보를 기반으로 회원가입 처리
            - 가입 완료 후 자동 로그인
        - **사용 컴포넌트**
            - `TermsCheckList`
            - `TermsDetailModal`
            - `PrimaryButton`
        - **데이터 로딩 시점**
            - 기존 OAuth 과정에서 받은 기본 사용자 정보
                
                `socialId`, `email` 은 이미 `userStore.pendingUser`로 저장된 상태 
                
        - **라우팅**
            - `/signup/terms` → 약관 동의 체크 → `/walk`
    - **`/mypage/user-info` : 사용자 정보 페이지**
        - **주요 기능**
            - 기본 정보 조회
            - 사용자 정보 등록/수정
            - 드롭다운으로 지역 선택
            - 회원 탈퇴
            - 탈퇴 시 확인 모달 노출
            - 수정 성공 시 토스트 메시지 노출
        - **사용 컴포넌트**
            - `Header`
                - 뒤로가기 버튼 노출
                - 타이틀 : 사용자 정보
            - `SelectDropdown`
                - 지역 정보 드롭다운 선택
            - `Input`
                - 이메일 (read-only)
            - `Button`
                - 저장 버튼
                - 회원 탈퇴 버튼
            - `Modal` : 회원 탈퇴 확인용
            - `Toast` : 저장 성공/실패 알림
        - **데이터 로딩 시점**
            
            페이지 진입 시, GET `/api/v3/me/userInfo` API 호출
            
        - **라우팅**
            - `/mypage/user-info` → 뒤로가기 → `/mypage`
            - `/mypage/user-info` → 회원 탈퇴 클릭 → 탈퇴 모달
                
                탈퇴 완료시, userStore.reset() → `/login/required`
                
        
    - **`/mypage` : 마이페이지**
        - **주요 기능**
            - 사용자 기본 정보 조회 (반려견이름, 프로필이미지)
            - 현재 보유 포인트, 산책 호칭 표시
            - 산책 기록 요약 통계 (산책 횟수, 이동거리)
            - 최근 업적 3개까지 표시 및 전체 업적 페이지 이동
            - 사용자 정보 관리, 반려견 정보 관리, 리캡 페이지로 이동
            - 로그아웃 기능 제공
        - **사용 컴포넌트**
            - `Header`
            - `UserProfileSection`
                - `ProfileImage`
                - `recentAchievements` : 최근 업적
            - `ViewAllButton` : 업적 전체 보기 버튼
            - `MyPageMenuList`
                - `MenuItem`
            - `LogoutButton`
            - `Modal`
        - **데이터 로딩 시점**
            - 페이지 진입 시:
                - GET `/api/v3/users` : 마이페이지 메인 요약 정보 조회
                    - 프로필 이미지, 반려견 이름, 포인트 ,산책 칭호, 산책 횟수, 산책 거리, 최근 업적
        - **라우팅**
            - (반려견 정보 클릭) → `/mypage/pet-info`
            - (사용자 정보 클릭) → `/mypage/user-info`
            - (리캡 클릭) → `/recap`
            - (모든 업적 보기 클릭) → `/mypage/achievements`
            - 로그아웃 버튼 클릭 → 로그아웃 확인 모달 → 확인 시 쿠키/토큰 삭제 후 상태 초기화 → `/login`으로 이동
        - **상태 초기화 / 후처리**
            - 로그아웃 성공 시
                - `authStore.reset()`
                - `userStore.reset()`
                - `petStore.reset()`
                - `walkStatsStore.reset()`
                - `/login` 으로 이동
- **주요 컴포넌트**
    - **`UserInfoForm` 사용자 정보 입력/수정 폼**
        - **개요**
            - **역할**
                - 사용자 정보 페이지 (`/mypage/user-info`)에서 이메일(읽기 전용), 지역을 입력, 수정하는 폼 컴포넌트
                - 지역 선택은 드롭다운 방식 (도/시, 시/구 드롭다운 2개)
                - 저장 클릭 시 상위 페이지에 변경 내용 전달
            - **디자인 시안**
                - 인풋 필드, 드롭다운, 저장 버튼으로 구성
        - **Props & Interface**
        
        ```tsx
        interface UserInfoFormProps {
          initialValue: {
            email: string;
            province: string; // 도/특별시/광역시
            city: string;     // 시군구
          };
          provinces: string[];     // 드롭다운 도/특별시/광역시 리스트
          citiesByProvince: Record<string, string[]>; 
          // {
          //   "경기도": ["성남시", "안산시", "수원시"], ...
          // }
         
          onSubmit: (data: { province: string; city: string }) => void;
          onDeleteUser?: () => void;
        }
        ```
        
        - **내부 상태 & 이벤트**
            - `React Hook Form + Zod`로 값 관리 및 검증
            - `useForm`으로 폼 상태 초기화, `initialValue`를 기본값으로 세팅
            - province 선택 시 city 드롭다운 옵션이 변경되도록 `watch("province")` 구독
            - 저장 클릭 시, `handleSubmit`을 통해 `onSubmit` 호출
            - 탈퇴 클릭 시, onDeleteUser() 콜백 실행
            - 유효성 에러 발생시, Input/Dropdown 컴포넌트에 에러 메시지 표시
        - **Storybook**
            - 기본 상태 : 이메일 데이터만 존재
            - 기존의 지역 데이터 있는 상태
            - 에러 상태 : 필드 미입력 된 상태에서 저장버튼 클릭 시 에러 출력 확인
            - provinces, citiesByProvince 데이터 변경
            - onSubmit / onDeleteUser 액션 로깅
    - **`SelectDropdown` 옵션 선택 드롭다운**
        - **개요**
            - **역할** : 사용자의 지역을 비롯한 select 타입 옵션을 선택하기 위한 공통 드롭다운 UI
            - **사용위치** : /mypage/user-info, /mypage/pet-info
        - **Props & Interface**
            
            ```tsx
            interface SelectDropdownProps {
              options: string[];
              value: string;
              placeholder?: string;
              onChange: (newValue: string) => void;
            }
            ```
            
            - `options` : 드롭다운 항목 목록
            - `value` : 현재 선택된 값
            - `onChange` : 선택 변경 시 부모 컴포넌트에 알림
        - **내부 상태 & 이벤트**
            - `isOpen` : 드롭다운 열림 여부
            - 항목 선택 시 onChange(option) 호출 후 자동 닫힘
        - **사용 예시**
            
            ```tsx
            <SelectDropdown
              label="도 / 광역시"
              options={provinces}
              value={province}
              placeholder="지역을 선택하세요"
              onChange={(newProvince) => setProvince(newProvince)}
            />
            
            <SelectDropdown
              label="시 / 군 / 구"
              options={cityOptions}
              value={city}
              placeholder="시/군/구를 선택하세요"
              onChange={setCity}
            />
            ```
            
        - **에러 처리 / 엣지 케이스**
            - 모바일에서 전체 화면 bottom-sheet 형태 지원 고려
                
                옵션 10개 이상인 경우 팝업으로 스크롤하기 불편함
                
        
    - **`TermsCheckList` 약관 동의 체크리스트**
        - **개요**
            - **역할**
                - 회원가입 시 필수 약관 2개에 대한 체크 UI 제공
                - 전체동의 / 개별동의 / 약관 상세 보기 기능 포함
        - **Props & Interface**
            
            ```tsx
            interface AgreementChecklistProps {
              terms: {
                id: string;
                title: string;
                required: boolean;
                detailUrl?: string;
              }[];
              onChange: (agreedIds: string[]) => void;
            }
            ```
            
            - `terms` : 약관 목록
            - `onChange` : 체크된 약관 id 배열 전달
            - `detailUrl` : 약관 상세 경로
        - **내부 상태 & 이벤트**
            - 전체 동의 시 모든 항목 자동 체크
            - 개별 체크 시 전체 동의 자동 해제
            - 약관 상세 클릭 → `TermsDetailModal` 오픈
        - **사용 예시**
            
            ```tsx
            <TermsCheckList
              terms={termsData}
              onChange={setAgreedTerms}
            />
            ```
            
        - **에러처리 / 엣지 케이스**
            - 필수 약관 체크되지 않은 경우 ‘동의하고 시작하기’ 버튼 비활성화
    - **`UserProfileSection` 상단 프로필 영역**
        - **개요**
            - **역할** : 프로필 이미지, 반려견 이름, 산책 칭호, 포인트 등 핵심 요약 정보 표시
        - **Props & Interface**
            
            ```tsx
            interface UserProfileSectionProps {
              dogName: string;
              profileImageUrl?: string;
              badgeTitle: string; // 칭호 
              points: number;
              totalWalkCount: number; // 총 산책 횟수 
              totalWalkDistance: number; // 총 산책 거리 (km 단위) 
              recentAchievements: string[]; // 최근 업적 (최대 3개)
            }
            ```
            
        - **내부 상태 & 이벤트**
            
            이미지 불러오기 실패 시 기본 이미지 fallback
            
        - **사용 예시**
            
            ```tsx
            <UserProfileSection 
            	dogName={user.dogName} 
            	profileImageUrl={user.profileImageUrl} 
            	badgeTitle={user.badge} 
            	points={user.points} 
            	totalWalkCount={user.totalWalkCount} 
            	totalWalkDistance={user.totalWalkDistance} 
            	recentAchievements={user.recentAchievements} 
            />
            ```
            
        - **Storybook**
            - 프로필 이미지 없는 경우
            - 긴 닉네임
            - 포인트 높은 케이스
    - **`MyPageMenuList` 메뉴 컴포넌트**
        - **개요**
            - **역할** :
                - 마이페이지에서 사용자 정보, 반려견 정보, 리캡 페이지로 이동하기위한 메뉴 리스트
                - 각 메뉴 클릭 시 특정 페이지로 이동
            - **디자인 시안**:
                
                여백이 있는 카드형 리스트
                
                active 효과 (모바일)
                
        - **Props & Interface**
            
            ```tsx
            interface MyPageMenuListProps {
              items: {
                id: string;
                label: string;              // 메뉴 이름
                icon?: ReactNode;           // 아이콘(선택)
                onClick: () => void;        // 메뉴 클릭 시 수행할 동작
              }[];
            }
            ```
            
        - **내부 구조 및 동작**
            - `items` 배열을 받아 메뉴를 순서대로 렌더
            - 각 메뉴는 `MenuItem` 컴포넌트로 구성
            - 클릭 시 onClick() 실행하여 라우팅
        - **MenuItem 예시**
            
            ```tsx
            interface MenuItemProps {
              label: string;
              icon?: ReactNode;
              onClick: () => void;
            }
            ```
            
        - **사용 예시**
            
            ```tsx
            import { useRouter } from 'next/router';
            import MyPageMenuList from '@/components/mypage/MyPageMenuList';
            
            export default function MyPage() {
              const router = useRouter();
            
              const menuItems = [
                {
                  id: 'user-info',
                  label: '사용자 정보 관리',
                  icon: <UserIcon />,
                  onClick: () => router.push('/mypage/user-info'),
                },
                {
                  id: 'pet-info',
                  label: '반려견 정보 관리',
                  icon: <DogIcon />,
                  onClick: () => router.push('/mypage/pet-info'),
                },
                {
                  id: 'recap',
                  label: '산책 리캡 보기',
                  icon: <ChartIcon />,
                  onClick: () => router.push('/recap'),
                },
                {
                  id: 'logout',
                  label: '로그아웃',
                  icon: <LogoutIcon />,
                  onClick: () => setLogoutModalOpen(true),
                },
              ];
            
              return <MyPageMenuList items={menuItems} />;
            }
            
            ```
            
        - **에러 처리 / 엣지 케이스**
            
            items 배열 비어있는 경우, UI 렌더링 하지 않음
            

## 상태 관리 전략 **(State Management Strategy)**

- **Global State (Zustand Stores):**
    - **`authStore`**
        - 로그인 여부, 액세스/리프레시 토큰, 사용자 인증 관련 정보 관리
        - 카카오 OAuth 로그인 시 초기화 및 저장
        - 로그아웃 시 reset()
    - **`userStore`**
        - 사용자 기본 정보 (이메일, 지역)
        - 반려견 정보 (이름, 견종, 프로필 이미지 URL)
        - `/mypage` 진입시 GET `/api/v3/users` 응답으로 갱신
        - 회원 탈퇴 또는 로그아웃 시 reset()
    - **`walkStatsStore`**
        - 산책 통계(산책 횟수, 이동거리, 점유영역 등)
        - 산책 종료 시점에 서버 응답 기반으로 업데이트
        - 산책 종료 → 리캡 페이지로 이동 시 사용
- **Local State (React `useState`, `useReducer`):**
    
    단일 컴포넌트 내에서만 필요한 UI 상태 관리
    
    - `SelectDropdown`의 `IsOpen`
    - 회원탈퇴 모달 열림 여부
    - Input 내부 임시 데이터 등
- **Server Cache State (Tanstack Query):**
    
    서버에서 받아오는 조회 기반 데이터 캐싱
    
    - `GET /api/v3/users` (마이페이지 기본 정보)
    - `GET /api/v3/me/userInfo` (사용자 정보)
    - `GET /api/v3/pets` (반려견 정보) 등

## **API 연동 (API Integration)**

- **호출할 백엔드 API 목록:**
    - **Auth**
        - `POST /api/v3/auth/login` : 카카오 인증 코드 기반 로그인
        - `POST /api/v3/auth/token` : Access Token 재발급
        - `POST /api/v3/auth/logout` : 로그아웃
    - **User**
        - `GET /api/v3/users/info` : 사용자 정보 조회
        - `PATCH /api/v3/users/info` : 사용자 정보 수정
        - `DELETE /api/v3/users` : 회원 탈퇴
    - **Pet**
        - `GET /api/v3/users/dogs` : 반려견 정보 조회
        - `PATCH /api/v3/users/dogs` : 반려견 정보 수정
    - **MyPage Summary**
        - `GET /api/v3/users` : 마이페이지 프로필 조회
- **API 호출 처리:**
    - fetch 또는 axios 사용
    - Tanstack Query 활용하여 캐싱, 중복 호출 방지, 자동 재요청 처리
    - 로딩 상태 : 페이지 진입 시 Skelton UI
    - 에러 처리 : 4xx 사용자 피드백 토스트, 5xx 공통 에러 메시지
    - Tanstack Query 사용 흐름
        - 조회 API : useQuery
        - 수정 API : useMutation
        - 수정 성공 후 관련 데이터 Query Invalidate
            - ex. 사용자 정보 수정 성공 → “userInfo” 쿼리키 무효화하여 마이페이지 진입 시 최신 데이터 유지하도록 함

## **라우팅 (Routing)**

- Next.js 파일 기반 라우팅 활용
- 인증 필요한 페이지는 미들웨어 또는 서버 액션으로 보호

## **폼 처리 및 유효성 검증 (Forms & Validation)**

- **React Hook Form 기반 폼 관리**
    - 각 페이지 최상단에서 `useForm()` 선언
    - 하위 컴포넌트는 `FormProvider` + `useFormContext()` 사용
- **Zod 기반 스키마 검증**
    - `zodResolver`를 사용해 RHF와 연동
    - 사용자 정보 필드 예시:
        - province: 필수, 목록 내 값인지 체크
        - city: 필수, province에 속한 city인지 체크
- **입력 케이스 예시**
    - 지역 미선택 → “지역을 선택하세요.”

---

# **이외 고려사항들 (Other Considerations)**

- **테스트 전략:**
    - **Unit Test** (Jest)
        - 사용자 정보 수정 폼의 검증 로직
        - SelectDropdown, Input 등 재사용 컴포넌트의 기능 단위 테스트
    - **E2E Test** (Playwright)
        
        로그인 → 마이페이지 확인 → 사용자 정보 수정 → 성공 토스트 노출
        

# **함께 논의하고 싶은 내용 (Open Questions)**

# **용어 정의 (Glossary)**

- **렌더링 전략**
    - **SSR (Server-Side Rendering)**
        
        서버에서 HTML을 생성해 클라이언트에 전달하는 방식.
        
        첫 화면 로드가 빠르고 SEO에 유리하지만 서버 부하가 증가할 수 있음.
        
    - **CSR (Client-Side Rendering)**
        
        브라우저가 JS를 다운로드한 뒤 화면을 렌더링하는 방식.
        
        첫 로딩은 느리지만, 이후 페이지 이동이 빠르고 인터랙션이 많은 SPA에 적합.
        
    - **SSG (Static Site Generation)**
        
        빌드 시점에 미리 HTML을 생성해 CDN에서 배포하는 방식.
        
        빠른 응답 속도와 낮은 서버 부하가 강점이며, 변동이 거의 없는 페이지에 적합 (약관 등).
        
- **LCP (Largest Contentful Paint)**
    
    페이지에서 가장 큰 콘텐츠가 렌더링되는 시점. UX 품질을 판단하는 핵심 Web Vital 지표 중 하나.
    
- **Invalidate Query**
    
    React Query에서 특정 API 데이터를 “다시 가져오라”고 알리는 처리. 업데이트된 서버 데이터를 즉시 반영할 때 사용
    
- **Fallback Image**
    
    이미지 로딩에 실패했을 때 표시하는 기본 이미지.
    
- **Bottom Sheet**
    
    모바일 UI 패턴 중 하나로, 화면 하단에서 위로 슬라이드되는 전체/반모달 형태의 패널.