### - [📄Notioin으로 보기](https://www.notion.so/2ebdb125a4f0805f8488c999481c35a8?source=copy_link)

# 프론트엔드 개발 표준 및 구조 설계

생성 일시: 2026년 1월 18일 오전 2:30
선택: 설계

# 1. 전체 아키텍처 개요

| 구분 | 기술 |
| --- | --- |
| **언어** | Typescript |
| **라이브러리** | React |
| **프레임워크** | Next.js 14 (App Router) |
| **상태 관리** | Zustand |
| **서버 상태 관리** | TanStack Query |
| **스타일링** | Emotion |
| **지도 라이브러리** | Naver Maps SDK |
| **폴더 구조** | FSD (Feature Sliced Design) |
| **폼 관리** | React Hook Form + Zod |
| **패키지 관리** | pnpm  |

---

# 2. 프로젝트 폴더 구조

```tsx
src/
├─ app/                         # 라우팅 레이어
│   ├─ login/
│   ├─ terms/
│   ├─ walk/
│   │   ├─ page.tsx
│   │   ├─ complete/
│   │   │   └─ [walkId]/
│   │   │       └─ page.tsx
│   │   ├─ missions/
│   │   │   └─ [missionId]/
│   │   │       └─ page.tsx
│   │   └─ emotion/
│   │       └─ [walkId]/
│   │          └─ page.tsx
│   ├─ healthcare/
│   │   └─ page.tsx
│   ├─ ranking/
│   │   └─ page.tsx
│   ├─ mypage/
│   │   ├─ page.tsx
│   │   ├─ me/
│   │   │   └─ page.tsx
│   │   └─ dog/
│   │       └─ page.tsx
│   ├─ recap/
│   │   └─ page.tsx
│   └─ layout.tsx
│
├─ features/                    # "도메인별" 기능(컴포넌트 + 훅 + 비즈니스 로직)
│   ├─ auth/
│   │   ├─ ui/
│   │   ├─ api/
│   │   ├─ hooks/
│   │   └─ model/
│   ├─ walk/
│   │   ├─ ui/                 # WalkMap, WalkPanel, Polyline...
│   │   ├─ api/
│   │   ├─ hooks/
│   │   └─ model/              # store, types
│   ├─ missions/
│   │   ├─ ui/
│   │   ├─ api/
│   │   ├─ hooks/
│   │   └─ model/
│   ├─ healthcare/
│   │   ├─ ui/
│   │   ├─ api/
│   │   ├─ hooks/
│   │   └─ model/
│   ├─ user/
│   │   ├─ ui/
│   │   ├─ api/
│   │   ├─ hooks/
│   │   └─ model/
│   └─ calendar/
│       ├─ ui/
│       ├─ api/
│       ├─ hooks/
│       └─ model/
│
├─ entities/                    # 재사용 가능한 "순수 데이터 단위"
│   ├─ walk/
│   ├─ block/
│   ├─ mission/
│   ├─ dog/
│   └─ user/
│
├─ shared/
│   ├─ api/                    # axios instance, fetcher, query helpers
│   ├─ components/             # 순수 공용 UI
│   ├─ hooks/                  # 공용 훅 (useBoolean, useInterval 등)
│   ├─ styles/                 # global style, theme
│   ├─ utils/                  # 공용 유틸
│   ├─ stores/                 # 전역 store (uiStore 등)
│   └─ types/
│
└─ widgets/                    # 여러 feature에서 공용으로 묶어 쓰는 UI
    ├─ Navbar/
    ├─ Header/
    ├─ Layout/
    ├─ Modal/
    └─ Toast/

```

---

# 3. 디자인 시스템

### 컬러 팔레트

| 색상 | 용도 | 코드 |
| --- | --- | --- |
| **Primary** | 핵심 브랜드 컬러 | `#5B8DF6` |
| **Primary Dark** | 버튼/내비 액티브 | `#466FCC` |
| **Secondary** | 보조 강조 | `#FFB74D` |
| **Success** | 미션 성공/산책 완료 | `#4CAF50` |
| **Danger** | 실패, 오류 | `#E57373` |
| **Gray 900** | 텍스트 헤드라인 | `#212121` |
| **Gray 500** | 서브 텍스트 | `#9E9E9E` |
| **Gray 100** | 배경 | `#F5F5F5` |

### 타이포 그래피

| 타입 | 폰트 | 용도 |
| --- | --- | --- |
| Heading 1 | 24px / Bold | 페이지 타이틀 |
| Heading 2 | 20px / SemiBold | 섹션 타이틀 |
| Body 1 | 16px / Regular | 일반 텍스트 |
| Body 2 | 14px / Regular | 리스트, 서브 텍스트 |
| Caption | 12px | 보조 설명 텍스트 |

### 컴포넌트

| 컴포넌트 | 규칙 |
| --- | --- |
| Button | Primary / Secondary / Ghost 3종 |
| Input | Error/Focus/Disabled 상태 명확히 분리 |
| Modal | 가운데 정렬 / Backdrop 60% |
| BottomSheet | 모바일 우선, 스크롤 지원 |
| Card | 그림자 깊이 1, radius 12px |

---

# 4. 반응형 디자인 전략

- 모바일 기준 (390px)
- 지도영역 : 100vw x 100vh

---

# 5. 코드 컨벤션

### 네이밍 규칙

| 구분 | 규칙 | 예시 |
| --- | --- | --- |
| **디렉토리명** | `kebab-case` | `walk-map`, `user-info`, `mission-modal` |
| **JS/TS 파일명** | `camelCase` | `getBlocks.ts`, `useWalkStore.ts` |
| **React 컴포넌트(.tsx)** | `PascalCase` | `WalkMap.tsx`, `MissionButton.tsx` |
| **기타 파일 (json, md 등)** | `kebab-case` | `site-config.json`, `global-style.css` |
| **상수** | `SNAKE_CASE` | `API_BASE_URL`, `MAX_MISSION_COUNT` |
| **변수명** | `camelCase` | `currentPosition`, `missionList` |
| **배열 변수** | `camelCase + List` | `dogList`, `missionList`, `blockList` |
| **boolean 변수** | `is/has/can` prefix | `isWalking`, `hasMission`, `canEdit` |
| **함수명** | `camelCase` | `startWalk()`, `fetchBlocks()` |
| **클래스명** | `PascalCase` | `LocationService`, `MissionManager` |
| **타입명(Type, Interface)** | `PascalCase` | `WalkState`, `MissionData`, `BlockInfo` |
| **기타 공통 함수 파일** | `camelCase` | `formatDate.ts`, `calculateDistance.ts` |

### Lint & Formatting

| 항목 | 값 / 플러그인 | 역할 / 설명 |
| --- | --- | --- |
| **기본 설정** | `eslint:recommended` | ESLint 공식 기본 규칙 |
| **TypeScript 지원** | `@typescript-eslint/eslint-plugin` + `@typescript-eslint/parser` | TS 문법 파싱 + TS 전용 룰 제공. `any` 남용, 타입 미사용, 잘못된 타입 사용 등 체크 |
| **React 규칙** | `eslint-plugin-react` | JSX 문법, 컴포넌트 네이밍, props 사용 방식 등 체크 |
| **React Hooks 규칙** | `eslint-plugin-react-hooks` | `useEffect` 의존성 배열, hooks 호출 순서 등 체크 |
| **Import 관리** | `eslint-plugin-import` | import 순서, 중복 import, 잘못된 경로 등 체크 |
| **접근성 (a11y)** | `eslint-plugin-jsx-a11y` | 버튼에 `onClick`만 있고 `role`이 없다거나, 이미지에 `alt`가 없는 경우 등 체크 |

| 옵션 | 값 | 의미 |
| --- | --- | --- |
| `printWidth` | `100` | 한 줄 최대 길이 |
| `tabWidth` | `2` | 탭 당 공백 수 |
| `semi` | `false` | 세미콜론 사용 여부 |
| `singleQuote` | `true` | 문자열 따옴표 스타일 |

---

# 6. 지원 브라우저 및 Polyfill 전략

### 지원 브라우저

| 구분 | 범위 |
| --- | --- |
| 모바일 | iOS Safari 15+, Android Chrome 최신 |
| 데스크탑 | Chrome, Safari 최신 |
| WebView | iOS/안드로이드 2022년 이후 버전 기준 |

### Polyfill

| 항목 | 적용 여부 | 설명 |
| --- | --- | --- |
| **Next.js 자동 Polyfill** | ✔ 활성 | next.config.js의 `browserslist` 기반 자동 제공 |
| **core-js(polyfill)** | ✔ 제한적 사용 | Safari 14~15 대응 위해 필요한 기능만 import |
| **MediaRecorder / getUserMedia** | ✔ 필요 시 feature detection 후 fallback | 표정 분석 기능용 |
| **IntersectionObserver** | ✔ Safari 14 지원 위해 polyfill 필요 | 발자국/리스트 lazy-loading |
| **ResizeObserver** | ✔ 일부 Android 브라우저 대응 | 지도/오버레이 반응형 UI |
| **fetch** | ❌ Next.js 기본 제공 | 별도 polyfill 불필요 |
| **WebSocket** | ❌ 모든 대상 브라우저 기본 지원 | 별도 polyfill 불필요 |

---

# 7. SEO / 메타데이터 정책

| 페이지 | SEO | 이유 |
| --- | --- | --- |
| `/walk` | ❌ | 로그인/위치 기반, 사용자 개인화 |
| `/mypage` | ❌ | 개인정보 |
| `/recap` | ✔ | 월간/연간 리캡 공유 목적 |
| `/healthcare` | ❌ | 인증 필요 |
| `/terms` | ✔ | 정적 페이지 |
| `/ranking` | ✔ | 인증 불필요 |

### **메타태그**

- og:title
- og:image
- og:description
- mobile-web-app-capable

### **시멘틱 태그**

- **div**
    - header
    - nav
    - main
    - article
    - aside
    - section
    - footer
- **text**
    - h1~h6
    - a
    - p
    - ol
    - ul

---

# 8. 테스트 정책

| 테스트 종류 | 대상 | 도구 |
| --- | --- | --- |
| 단위 테스트 | utils, hooks | Vitest |
| 시각 테스트 | 컴포넌트 UI | Storybook |
| 통합 테스트 | 로그인/산책 | Playwright |
| 실제 단말 테스트 | 지도/카메라 | iOS/Android |

---

# 9. Git 운영 규칙

### 깃 브랜치 전략

| 브랜치명 | 용도 | 설명 |
| --- | --- | --- |
| **main** | 배포용 | 실제 서비스 배포되는 안정적인 코드만 존재 |
| **dev** | 개발 통합 | 여러 feature가 모두 합쳐지는 개발용 브랜치 |
| **feature/** | 기능 개발 | 기능 단위로 브랜치 생성하여 작업 |
| **hotfix/** | 긴급 수정 | 배포 후 발견된 오류를 즉시 수정해야 할 때 |
| **refactor/** | 대규모 리팩토링 | 기능 수정 없이 코드 구조 정리할 때 |
| **chore/** | 설정, 문서, 빌드 파일 수정 | ESLint, Prettier, CI 등 |

### 브랜치 네이밍 규칙

```tsx
feature/{도메인}-{기능명}

// 예시
feature/walk-map-ui
feature/auth-kakao-login
feature/mission-popup
feature/healthcare-analysis
```

**hotfix 예시**

```tsx
hotfix/login-redirect-bug
```

### 커밋 규칙

```tsx
<type>: <short description>

// 예시
feat: walking 경로 polyline 렌더링 기능 추가
- 현재 위치 감지 시 path 업데이트
- polyline 스타일 적용
```

| Type | 설명 | 예시 |
| --- | --- | --- |
| **feat** | 새로운 기능 추가 | `feat: 산책 시작 버튼 UI 추가` |
| **fix** | 버그 수정 | `fix: 위치 정보 갱신 오류 수정` |
| **refactor** | 코드 리팩토링 (동작 변경 없음) | `refactor: WalkStore 구조 개선` |
| **style** | 코드 스타일 수정 (logic X) | `style: map 폴리곤 spacing 정리` |
| **docs** | 문서 수정 | `docs: FE 테크스펙 구조 업데이트` |
| **test** | 테스트 코드 추가/수정 | `test: map utils 테스트 추가` |
| **chore** | 빌드/환경설정/패키지 | `chore: eslint 설정 추가` |
| **perf** | 성능 개선 | `perf: 오버레이 렌더링 최적화` |
| **ci** | CI/CD 설정 | `ci: vercel 배포 스크립트 수정` |

### PR 컨벤션

- 제목 규칙
    
    ```tsx
    [feat] 산책 지도 UI 구현
    [fix] OAuth 로그인 리디렉션 문제 해결
    [refactor] 전역 상태 구조 정리
    
    ```
    
- PR 내용 템플릿
    
    ```tsx
    ## 📌 작업 내용
    - 어떤 기능을 구현하거나 문제를 해결했는지?
    
    ## 🧪 테스트 항목
    - 직접 테스트한 경우 작성 (ex: iOS 폰에서 산책 경로 정상 출력 확인)
    
    ## 🔍 리뷰 체크리스트
    - [ ] 빌드 오류 없음
    - [ ] 불필요한 콘솔 제거
    - [ ] Recoil/Store/Query 상태 과도한 중복 관리 없음
    - [ ] UI는 Figma와 일치
    
    ## 🔗 관련 이슈
    - issue 링크 또는 기능 설명
    ```