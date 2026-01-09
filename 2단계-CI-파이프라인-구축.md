## 1. 도입 배경

### 현재 상황

- 프론트엔드(React), 백엔드(Spring), AI 서버(vLLM 혹은 FastAPI)로 구성
    - 프론트엔드, 백엔드는 같은 AWS EC2에 존재
    - AI서버는 GCP Cloud GPU에 존재
- 프론트엔드, 백엔드, AI서버 독립적인 GitHub 레포지토리에서 관리
- 각자 작업한 코드는 Dev 브랜치 PR을 통해 Merge가되고 배포 주기마다 곧 바로 DevOps 팀원들이 Dev브랜치와 Main 브랜치
- **기존에 실행하던 서버 프로세스 종료 후 배포 스크립트를 실행하는 순서**
    - **배포 스크립트에서 빌드 및 실행이 이뤄짐**

### 수동 배포 방식의 문제점

1. 코드 통합 시 검증 단계의 부재로 인한 비효율적인 배포 구조 및 오류 발생 가능성이 높음
    - 테스트 자동화 단계가 없어, 배포 후에야 API 응답 실패, 프론트 렌더링 오류등을 파악하고 이로 인해 사후 대응 위주로 리스크를 대비함
2. 코드 품질 관리 부재
    - 여러개의 레포지토리를 독립적으로 관리하는 구조에서 코드 품질을 지키기 위한 방식과 규칙이 규정되지 않았음
    - 코드 컨벤션 및 정적 분석을 강제할 수 있는 시스템적 장치가 없음
    - 중복 코드, 잠재적으로 버그가 포함된 코드가 검증없이 병합되어 서비스가 커진다면 유지보수 비용이 커질것으로 예상됨
    - 서로 다른 코드 스타일로 작성된 코드들이 통합되면, 가독성 저하 및 생산성 저하 이슈가 발생
3. 반복적인 수동적인 작업으로 인한 휴먼 에러 및 보안 위험
    - 개발자가 직접 SSH로 인스턴스에 접속해 명령어를 입력하는 과정에서 오타나 경로 설정 오류 등 인적 실수가 발생함
    - 여러 레포지토리의 최신 코드를 수동으로 pull 하는 과정에서 브랜치 누락이나 동기화 오류가 발생함

### 수동 배포 방식의 한계

1. 빌드 Artifact 버전관리의 어려움
    - 서버 내에서 직접 빌드하고 실행하기 때문에 특정 시점에 배포된 실행 파일이 EC2에 별도로 보관됨
    - 명확한 버전 관리 기록이 없어 빌드 결과의 기록을 관리하기 어려움
2. 배포 성공/실패 추적의 어려움
    - 배포의 성공/ 실패여부를 개발자의 어떤 커밋이 반영되었고 어떤 과정에서 오류가 났는지 확인하기 어려움
    - 장애 발생 시 원인이 된 코드를 git log를 대조해야해 트러블 슈팅에 많은 시간을 소요
3. 배포시 불안정성 증가
    - 코드가 Merge 된 후 서버에 배포되기 전까지 검증이 이루어지지 않기 때문에 배포과정에서 DevOps의 심리적 압박감과 운영 불안정성이 증가함
4. 빠른 테스트 및 통합 성공 여부의 딜레이
    - 빠르게 개발하고나서도 월, 목 정기 배포 때까지 다른 코드들과 잘 통합되는지, 정상 동작 여부를 모른 채 기다려야 해서 개발 일정이 딜레이됐음.

### CI의 필요성

1. 코드 통합 및 검증 자동화
    - Main/Dev 브랜치에 코드가 Merge(push)되는 즉시 빌드와 테스트 수행하여, 코드 통합 과정에서 발생하는 충돌 버그를 실시간으로 탐지하고 확인할 수 있음
    - 빌드 가능한 상태를 상시 유지하여 배포 주기와 상관없는 코드의 안정성을 보장할 수 있음
2. 효율적인 장애 대응
    - 코드 품질 이슈나 런타임 에러등을 개발 단계에서 파악하고 피드백할 수 있어 수정 비용을 효율적으로 절감할 수 있음
    - DevOps 팀원이 수동으로 확인하던 작업을 자동화함으로써 설계의 생산성을 높이고 유지보수성이 향상됨
3. 협업 프로세스 향상
    - 독립된 레포지토리들이 하나로 통합되는 규칙을 CI를 통해서 정의하여 팀, 전체의 개발 및 배포 품질을 향상시킬 수 있음
4. 효율적 자원 사용
    - 운영중인 클라우드 자원(EC2, Compute Engine)이 아닌 독립적인 CI서버에서 빌드를 수행함으로써, 빌드 시 발생하는 리소스 점유로인해 MySQL, Redis등의 프로세스가 중단되거나 성능이 저하되는 문제를 방지할 수 있음

## 2. CI 도구 비교 및 선택

## CI Tool 비교

### GitHub Actions

- GitHub에서 제공하는 CI/CD 툴로 GitHub와 연동해서 CI/CD를 하나의 플랫폼에서 관리할 수 있어 개발 편의성이 높은 CI Tool
1. YAML파일을 통해 간결하고 직관적인 설정이 가능해  GitHub환경에서 즉시 CI/CD파이프라인 구축 할 수 있음
2. 다양한 액션을 제공하는 마켓플레이스를 이용해서 복잡한 빌드 및 배포 과정을 빠르고 쉽게 구성할 수 있으며, 재사용성이 높아 개발 효율성이 높음
3. 클라우드 네이티브 환경을 적극적으로 지원해줌
    - 컨테이너 기반 빌드환경제공해주며, Kubernetes 배포와의 연동이 가능해 클라우드 환경에서의 개발과 배포를 더 효율적으로 만들어줌
4. 적합한 사용 환경
    - Github를 사용하는 프로젝트
    - 빠르고 간편하게 CI/CD를 구축하고 싶은 경우
    - 다양한 액션을 활용해 복잡한 빌드 단계를 구성하고 싶은 경우
    - 클라우드 네이티브 환경에서 확장성을 고려하는 경우

### GitLab CI

- GItLab에 내장된 CI Toolf로 강력한 통합 기능을 제공해줌
1. GItLab 플랫폼과 완벽한 통합을 제공
    - 코드 저장소, 이슈 관리, CI/CD 기능을 단일 플랫폼 내에서 통합 관리 할 수 있어 개발 워크플로우를 간소화하고 일관된 경험을 제공해줌
2. YAML파일을 사용한 간결하고 직관적인 설정이 가능해 CI/CD 파이프라인 구축이 쉬움
    - 파이프라인 시각화 기능을 제공하고 파이프라인을 시각적으로 표현하고 관리할 수 있음
3. 컨테이너 기반 빌드를 효과적으로 지원
    - GitLab Runner를 통해 컨테이너 환경에서 빌드를 수행할 수 있음
    - Docker 이미지 빌드 및 배포와도 연동기능 제공
4. 적한합 사용 환경
    - GitLab을 사용하는 프로젝트
    - 코드 저장소부터 CI/CD까지 통합된 개발 환경을 원하는 경우
    - 컨테이너 기반 빌드 및 배포 환경을 구축하고 싶은 경우
    - 복잡한 파이프라인을 시각적으로 관리하고싶은 경우

### Jenkins

- 깊은 역사와 많은 사용자를 통한 깊은 커뮤니티를 가진 강력한 오픈 소스 CI/CD 툴
1. 높은 유연성과 확장성을 제공해 다양한 환경에서 적용될 수 있음
    - 다양한 종류의 플러그인을 통해 사용자는 CI/CD 워크플로우를 커스텀해서 구축할 수 있으며 많은 기술 스택과 플랫폼을 지원함
2. 광범위한 커뮤니티와 방대한 지식 베이스
    - 오랜시간 운영되어 풍부한 자료와 경험을 공유하는 활발한 커뮤니티가 형성되어 있어 사용하는데 필요한 정보를 쉽게 얻을 수 있음
3. 자체 서버 구축 가능
    - 자체 서버에 직접 설치하여 운영하므로, 보안 정책이 까다로운 사내 망 내부에 구축하거나 특정 하드웨어 자원을 직접 제어해야 하는 환경에 유리함

### Jenkins의 한계

1. 높은 운영 및 유지보수 비용
    - 항상 켜져 있는' 마스터 서버가 필요합니다. 클라우드의 핵심인 '필요할 때만 쓰고 끄는' 클라우드 네이티브한 방식과는 거리가 있음
2. 컨테이너 기반 빌드, Kubernetes 연동 등 클라우드 네이티브 환경에 대한 지원이 상대적으로 부족함
    - 최신 클라우드 환경에 맞춰 빌드 시에만 자원을 할당하는 방식의 설정이 SaaS형 툴에 비해 복잡하고 수동적임
- Jenkins, Cricle, Travis, Azure, Bamboo:아틀라시안, Travis, apidog (최소 5개)

### GitHub Actions 선택

1.  요구사항이 적은 초기 서비스 단계이면서 단일 인스턴스 환경에서는 복잡한 커스텀 과정이 불필요하고 코드를 신속하게 통합하고 배포하는 과정이 더 중요함 
2. CI를 위한 플랫폼 추가 및 설정 과정없이 하나의 플랫폼에서 코드 저장, 버전관리, CI까지 해결할 수 있음

 3. 클라우드 네이티브 한 환경을 적극적으로 활용할 수 있음

- CI → 필요할때만 올려서 테스트 진행, 빌드 진행 → artifacts 저장
- 근거 좀더 찾아보기
1. 별도의 서버 구축 없이 CI를 진행할 수 있음 

 

## 아티팩트 관리 정책

- 최종 프로젝트에서는 한정적인 자원을 제공하기 때문에 Public Artifact Storage를 사용하지만 Private Artifact Storage를 사용한다고 가정하여 관리 정책을 설정했음

### 아티팩트 보관의 필요성

- 배포 시마다 운영서버에서 빌드를 수행하는 것은 시간과 자원 낭비이며, 빌드환경에 따라서 결과물이 달라질 수 있음 아티팩트를 활용하면 이미 검증된 결과물을 재사용하므로 배포 속도를 높일 수 있고 안정적으로 배포를 할 수 있음
- CI서버에서 생성된 결과물만 사용하므로 빌드 결과물의 일관성을 보장해줄 수 있음
    - dev/staging/production 환경에서 각각 빌드할 때 발생할 수 있는 외부 라이브러리 버전 불일치로 인해 발생하는 문제를 방지할 수 있음
- 단일 인스턴스를 사용하는 구조에서 빌드 결과물을 인스턴스에 저장하면 저장공간을 비효율적으로 사용하고 빌드 이력관리가 어려워지는데, 아티팩트를 사용하면 중앙 집중화된 스토리지를 사용하기 때문에 특정 시점의 코드로 즉각적인 롤백 및 버전 추적이 가능해짐

### Artifact Storage 비용

| **플랜 구분** | **무료 제공 저장 공간** | **초과 시 비용 (GB당/월)** | **비고** |
| --- | --- | --- | --- |
| **Free (개인/조직)** | **500 MB** | **$0.25** | 퍼블릭 레포지토리는 **무료** |
| **Pro** | 2 GB | $0.25 |  |
| **Team** | 2 GB | $0.25 |  |
| **Enterprise** | 50 GB | $0.25 |  |
- GitHub Actions에서 생성된 아티팩트의 저장 비용은 위와같음

| **빌드 성격** | **보관 주기 (Retention)** | **이유** |
| --- | --- | --- |
| **Main 브랜치 (운영)** | **30일** | 배포 직후 발생할 수 있는 잠복 버그 발견 시, **즉각적인 롤백**을 위한 임시 저장소 |
- CI에서 수행하는 빌드 성격과 보관 주기는 위와같음

### 예상 비용 산출 (GitHub Free Plan 기준)

- **기본 전제:** FE(30MB) + BE(200MB) = 230MB (1세트)
- **무료 제공:** 500 MB (초과 시 $0.25/GB)

### 누적 용량 계산

1. **Main 브랜치 빌드 (운영용):**
    - 일 2회 머지 가정 × 보관 주기 30일 = 총 2세트 상시 점유
    - $230\text{MB} \times 2 \times 30 = 13.2\text(GB)$ (**12.7GB**)
    - $0.25 \times$ 12.7 = 약 3.175$

### 월 예상 비용

- **Artifact 점유량:** 12.7GB
- **무료 한도:** 0.5 GB (500MB) 초과
- **최종 비용:** **$3.175 (무료)**

### 프론트엔드(FE) 아티팩트 관리 정책

- 프론트엔드는 웹 서버로 사용하는 **Caddy의 고성능 정적 파일 서빙 능력**을 활용하며, 배포 시 무중단 환경을 구축하는 것이 핵심
    - **아티팩트 형태:** `dist/` 폴더를 압축한 `frontend-build-[commit_hash].zip`.
    - **저장 정책:**
        - **GitHub Artifact:** 모든 빌드에 대해 생성하되, 비용 절감을 위해 **최대 30일** 후 자동 삭제되도록 설정.
    - **배포 및 Caddy 관리 방식:**
        - **Atomic Deployment (심볼릭 링크):**
            1. `/var/www/daeng-map/releases/v1.0.1/` 처럼 버전별 폴더에 압축 해제.
            2. 현재 서비스 중인 경로는 `/var/www/daeng-map/current`라는 **심볼릭 링크**가 해당 폴더를 가리키게 함.
    - **Caddy 설정:** `Caddyfile`에서 `root * /var/www/daeng-map/current`로 설정. 배포 시 심볼릭 링크만 교체한 뒤 `caddy reload`를 실행하여 0.1~1 초에 정도로 다운타임 최소환 배포 구현.

### 백엔드(BE) 아티팩트 관리 정책

- 백엔드는 용량이 크므로(200MB) **서버 내부 저장 공간 관리**와 **빠른 롤백**에 초점을 맞춤
    - **아티팩트 형태:** 실행 가능한 단일 JAR 파일 `daeng-map-api-[version].jar`
    - **저장 정책:**
        - **GitHub Artifact:** Main 브랜치 빌드는 **30일**만 보관
- **배포 및 관리 방식:**
    - **로컬 스택 보관:** 서버 내 `/home/ubuntu/deploy/back-end/` 경로에 최근 5개 버전의 JAR를 상시 보관.
    - **Rollback 우선순위:** 장애 발생 시 새로 빌드하거나 다운로드하지 않고, 서버 내에 이미 존재하는 **이전 버전 JAR를 즉시 재실행**하는 것을 원칙으로 함. (복구 시간 1분 이내 목표)

## 3. 레포지터리별 CI 파이프라인 설계 및 명세

> 분야별 레포지터리가 분리돼 있는 멀티 레포 구조
> 

모든 레포지터리는 공통적으로 main 브랜치로 PR 생성 시 CI 파이프라인이 실행됨

- 프론트엔드와 백엔드는 각 1인, AI는 2인이지만 코드 작업이 적어서 PR 열린 채 다른 PR이 먼저 머지되어 발생하는 중첩으로 인한 문제발생이 발생할 가능성이 적고, 그라운드 롤로써 강제를 하면 충분히 방지할 수 있는 상황이라고 판단

### 프론트엔드 레포지터리: GitHub Flow

- GitHub Flow 특징
    - main 브랜치는 항상 배포가 가능한 상태
        - PR 및 CI 통과를 통해 main 안정성 확보
    - 작업 브랜치엔 feature/*, fix/*, chore/* 등 목적이 명확한 단기 브랜치
    - 작은 단위 변경으로 잦은 통합

- GitHub Flow 선택 근거
    - 개발자 1인만 작업하는 레포지터리에서의 운영 오버헤드 최소화
        - 브랜치 5개를 운영하는 Git Flow와 달리 브랜치 관리보다 개발과 배포에 집중 가능
    - UI/UX 수정, 버그 픽스, 의존성 업데이트 등 작은 변경을 빠르고 효율적으로 반영 가능

- workflows
    
    ```bash
    name: FE CI
    
    on:
      pull_request:
        branches: ["main"]
    
      workflow_dispatch: {}
    
    permissions:
      contents: write
    
    concurrency:
      group: fe-ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
      cancel-in-progress: true
    
    jobs:
      ci:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Node.js
            uses: actions/setup-node@v4
            with:
              node-version: "20"
              cache: "pnpm"
              cache-dependency-path: pnpm-lock.yaml
    
          - name: Enable Corepack (pnpm)
            run: |
              corepack enable
              pnpm -v
    
          - name: Install dependencies
            run: |
              pnpm install --frozen-lockfile
    
          - name: Lint (if present)
            run: |
              if pnpm -s run | grep -qE '^lint'; then
                pnpm lint
              else
                echo "No lint script. Skipping."
              fi
    
          - name: Typecheck (if present)
            run: |
              if pnpm -s run | grep -qE '^typecheck'; then
                pnpm typecheck
              else
                echo "No typecheck script. Skipping."
              fi
    
          - name: Test (if present)
            run: |
              if pnpm -s run | grep -qE '^test'; then
                pnpm test
              else
                echo "No test script. Skipping."
              fi
    
          - name: Build (Vite)
            run: |
              pnpm build
              ls -al
    
          - name: Upload build artifact (dist)
            uses: actions/upload-artifact@v4
            with:
              name: frontend-build-${{ github.sha }}
              path: dist/**
              if-no-files-found: error
              retention-days: 30
    ```
    ```mermaid

   graph TD
    %% 시작 및 조건
    Start([시작: PR to main / 수동 실행]) --> Sync{동시성 제어}
    Sync --> |이전 작업 취소 및 그룹화| Runner[환경: ubuntu-latest]

    subgraph "CI Pipeline Steps"
        Runner --> Step1[1. Checkout: 코드 복제]
        Step1 --> Step2[2. Setup Node 20: 환경 및 pnpm 캐시 설정]
        Step2 --> Step3[3. Corepack: pnpm 활성화]
        Step3 --> Step4[4. Install: 의존성 설치]
        
        %% 검증 단계 (조건부 실행)
        Step4 --> Step5{Lint 스크립트 유무}
        Step5 -- 존재함 --> RunLint[pnpm lint]
        Step5 -- 없음 --> Step6{Typecheck 스크립트 유무}
        RunLint --> Step6
        
        Step6 -- 존재함 --> RunType[pnpm typecheck]
        Step6 -- 없음 --> Step7{Test 스크립트 유무}
        RunType --> Step7
        
        Step7 -- 존재함 --> RunTest[pnpm test]
        Step7 -- 없음 --> Step8[8. Build: Vite 빌드 실행]
        RunTest --> Step8
        
        %% 결과물 저장
        Step8 --> Step9[9. Artifact: dist 폴더 업로드]
    end

    Step9 --> End([종료: 아티팩트 보관 30일])
    ```

### 백엔드 레포지터리: Git

- GitHub Flow 특징
    - main 브랜치는 항상 배포가 가능한 상태
        - PR 및 CI 통과를 통해 main 안정성 확보
    - 작업 브랜치엔 feature/*, fix/*, chore/* 등 목적이 명확한 단기 브랜치
    - 작은 단위 변경으로 잦은 통합

- GitHub Flow 선택 근거
    - 개발자 1인만 작업하는 레포지터리에서의 운영 오버헤드 최소화
        - 브랜치 5개를 운영하는 Git Flow와 달리 브랜치 관리보다 개발과 배포에 집중 가능
    - 고객사별 혹은 버전별로 동시에 여러 버전을 운영하게 되면 Git Flow가 유리할 수 있지만, 댕동여지도 서비스는 누구나 사용하는 웹 서비스이므로 그럴 가능성 낮음
        - 만약 그렇게 된다면 브랜치 전략을 그때 변경하면 됨

- workflow
    
    ```bash
    name: BE CI
    
    on:
      pull_request:
        branches: ["main"]
    
      workflow_dispatch: {}
    
    permissions:
      contents: write
    
    concurrency:
      group: be-ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
      cancel-in-progress: true
    
    jobs:
      ci:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Java
            uses: actions/setup-java@v4
            with:
              distribution: "temurin"
              java-version: "21"
              cache: "gradle"
    
          - name: Grant execute permission for gradlew
            run: chmod +x ./gradlew
    
          - name: Test & Check
            run: ./gradlew clean check --no-daemon
    
          - name: Build (bootJar)
            run: ./gradlew bootJar --no-daemon
    
          - name: List artifacts
            run: ls -al build/libs
    
          - name: Upload build artifact (jar)
            uses: actions/upload-artifact@v4
            with:
              name: daeng-map-api-${{ github.sha }}
              path: build/libs/*.jar
              if-no-files-found: error
              retention-days: 30
    ```

   ```mermaid
   graph TD
    %% Trigger & Logic
    Start([시작: PR to main / 수동 실행]) --> Concurrency{동시성 제어}
    Concurrency --> |동일 PR 내 이전 작업 취소| Runner[환경: ubuntu-latest]

    subgraph "1. 환경 및 준비 (Setup)"
        Runner --> Checkout[Checkout: 소스 코드 복제]
        Checkout --> Java[Java 21 & Gradle 캐시 설정: Temurin]
        Java --> Permission[chmod +x: gradlew 실행 권한 부여]
    end

    subgraph "2. 검증 및 빌드 (Test & Build)"
        Permission --> Test[./gradlew clean check: 테스트 및 정적 분석]
        Test --> Build[./gradlew bootJar: 실행 가능한 JAR 생성]
    end

    subgraph "3. 결과 확인 및 저장 (Post-Build)"
        Build --> List[빌드 결과물 확인: ls -al]
        List --> Upload[Artifact 업로드: daeng-map-api-SHA]
    end

    Upload --> End([성공: CI 완료])

    %% Error Handling
    Test -- 실패 --> Fail([실패: 워크플로우 중단])
    Build -- 실패 --> Fail
   ```
    

### AI 레포지터리: Trunk-Based Development (TBD)

- Trunk-Based Development 특징
    - 간단한 브랜치 전략
    - main 브랜치로 변경사항이 빠르게 통합
        - 작업 브랜치의 수명이 짧음

- TBD 선택 근거
    - 2명의 개발자가 작업하기 때문에 서로의 변경사항을 빠르게 확인할 수 있는 게 중요
    - AI는 비즈니스 로직 개발보단 모델 서빙, 파라미터/프롬프트/실험 코드 변경이 많음
    - 즉, 완벽히 동작하는 기능보단 빠른 실험과 검증이 중요하므로 변경사항이 배포 환경에 빠르게 전달되는 브랜치 전략 선택

- workflows
    
    ```bash
    name: AI CI
    
    on:
      pull_request:
        branches: ["main"]
    
      workflow_dispatch: {}
    
    permissions:
      contents: write
    
    concurrency:
      group: ci-${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
      cancel-in-progress: true
    
    jobs:
      ci:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Set up Python
            uses: actions/setup-python@v5
            with:
              python-version: "3.11"
              cache: pip
    
          - name: Install deps (dev)
            run: |
              python -m pip install --upgrade pip
    
              # 프로젝트 의존성
              if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
    
              # 개발/테스트 도구 의존성
              if [ -f requirements-dev.txt ]; then pip install -r requirements-dev.txt; fi
    
              pip install ruff build
    
          - name: Lint (ruff)
            run: |
              ruff check .
    
          - name: Build (wheel/sdist)
            run: |
              python -m build
              ls -al dist
    
          - name: Upload build artifact (dist)
            uses: actions/upload-artifact@v4
            with:
              name: ai-dist
              path: dist/*
              if-no-files-found: error
              retention-days: 30
    ```

   ```mermaid
   graph TD
    %% 시작 및 조건
    Start([시작: PR to main / 수동 실행]) --> Sync{동시성 제어}
    Sync --> |진행 중인 이전 작업 취소| Runner[환경: ubuntu-latest]

    subgraph "1. 환경 설정 (Setup)"
        Runner --> Checkout[Checkout: 코드 복제]
        Checkout --> Python[Python 3.11 & Pip 캐시 설정]
        Python --> Deps[의존성 설치: pip upgrade]
        Deps --> Req[requirements.txt 설치]
        Req --> ReqDev[requirements-dev.txt 설치]
        ReqDev --> Tools[ruff & build 설치]
    end

    subgraph "2. 검증 및 빌드 (Lint & Build)"
        Tools --> Lint[Ruff Check: 코드 컨벤션 검사]
        Lint --> Build[Python Build: Wheel/Sdist 생성]
    end

    subgraph "3. 결과 확인 및 저장 (Output)"
        Build --> List[dist 폴더 확인: ls -al]
        List --> Upload[Artifact 업로드: ai-dist]
    end

    Upload --> End([성공: CI 완료])

    %% Error Handling
    Lint -- 실패 --> Fail([실패: 워크플로우 중단])
    Build -- 실패 --> Fail
   ```
    

## 4. 결론 및 향후 계획

### 결론

- 수동 빅뱅 배포 환경에서는 DevOps 담당자의 실수뿐만 아니라, 빌드되지 않는 코드나 테스트를 통과하지 못한 코드가 서버에 반영될때 리스크가 너무 크다는 문제가 있다. 이를 방지 하기위해서 코드 병합전 자동 빌드 및 테스트 과정을 거치도록 설계하는 CI과정을 추가했음
    - main,dev 브랜치로 Merge 되기 전 문법 오류나 로직 결함을 조기에 발견할 수 있어 ‘배포 중단’ 상태를 사전에 방지하는 효과를 얻음
    - 일괄적으로 코드의 품질을 관리할 수 있는 효과를 얻음

### 한계

- CI도입을 통해서 배포 중단 상태를 사전에 방지하고, 수동 배포의 성공률을 높일 수 있었지만, 아래와 같은 리스크가 있었음
    - CD 미도입 : 빌드된 결과물을 서버에 배포하는 과정은 여전히 수동 배포를 해야하므로 휴먼 에러의 가능성을 배제하지 못함
    - 다운 타임 발생 : 여전히 단일 인스턴스에 새로운 artifacts(build 파일)을 교체하는 방식이므로, 배포 시마다 약 10~20분의 다운타임이 발생하고 이로 인한 사용성 저하가 예상됨
    - 롤백 전략 부족 : 배포 후 에러 발생 시, 이전 버전으로 되돌릴 수 있는 자동화된 기능이 없어 수동 복구에 상당한 시간 소요됨
    - 관리 부하 가중 : 독립적인 레포지토리 4개를 관리해야하므로, 버전 동기화 및 형상 관리에대한 DevOps 담당자의 부담이 큼

### 향후 계획

- 현재 수동 배포 체계를 벗어나 클라우드 네이티브 환경으로 나아가기 위한 방안을 계획
    1. CD 완전 자동화 : GitHub Actions를 활용하여 CI 완료 후 배포까지 자동화함으로써, 담당자의 개입을 최소화하고 안정성을 높일 예정
    2. 무중단 배포 및 가용성 확보 : 다중 EC2도입을 통해 Blue/Green 배포 전략을 사용해 다운타임 없는 서비스를 구현하고, 특정 서버 장애 시에도 서비스가 유지되는 고가용성 아키텍쳐로 전환할예정
    3. CI 프로세스 보완 및 강화:
        - 현재 실행 파일(artifacts) 배포 방식에서 컨테이너를 사용하는 Docker 이미지 기반 배포로 전환하여 로컬-운영 환경 간의 완벽한 일치성을 확보할예정
        - AWS Secret Manager, Parameter 와 같은 중앙집중형 관리 서비스를 이용해 보안성을 높이고 관리의 효율성을 높일 예정