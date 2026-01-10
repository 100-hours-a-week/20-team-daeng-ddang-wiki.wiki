## 1. 도입 배경

### 현재 상황

- 프론트엔드(React), 백엔드(Spring), AI 서버(vLLM 혹은 FastAPI)로 구성
    - 프론트엔드, 백엔드는 같은 AWS EC2에 존재
    - AI서버는 GCP Cloud GPU에 존재
- 프론트엔드, 백엔드, AI서버 독립적인 GitHub 레포지토리에서 관리
- 각자 작업한 코드는 Dev 브랜치 PR을 통해 Merge가되고 배포 주기마다 곧 바로 DevOps 팀원들이 Dev브랜치와 Main 브랜치
- CI 파이프라인 구축 완료

### CD 부재의 문제점 및 한계

- 기존 방식의 문제점 → 필요성과 연관 짓기
- 서비스 관점/ 기술 관점
- 아키텍처 변화 할지말지
    - 3 Tier Architecture

#### 루틴한 작업에 대한 지속적인 DevOps 개입

- 반복되는 무의미한 작업
    - GitHub 아티팩트 직접 빌드 파일 다운로드
    - scp로 인스턴스에 빌드 파일 전송
    - 애플리케이션 실행용 CLI 명령어 입력
- 위 작업은 배포하기 위해 필요하긴 하지만, 자동화가 가능한 루틴한 작업
- CI가 자동으로 이뤄지는데, 배포 단계에서만 DevOps 담당자가 개입하는 것이 불필요한 리소스라고 판단

### 필요성(기대효과)

- **빠른 배포 주기 확보 및 릴리즈 자동화**
- **수동 실수 방지 및 안정적인 운영 확보**
- **실패 시 자동 롤백 전략 구축 가능**
- **단일 서버 환경에서도 무중단 배포 실현 가능**

<br>
<br>
<br>

## 2. CD 도구 비교 및 선택

### 배경 및 전제

댕동여지도 프로젝트는 현재 다음과 같은 상황에 있음

- 초기 단계의 소규모 서비스
- 단일 서비스 중심 배포 구조
- Kubernetes 미도입
- CI 도구로 GitHub Actions 이미 사용 중
- 개발 서버 및 스테이징 서버 없이 곧 바로 운영 배포로 통합

각 레포지터리는 공통적으로 main 브랜치를 기준으로 PR 병합 후 배포되는 구조를 가지며,

배포 흐름이 단순하고 명확함

<br>

이러한 브랜치 전략과 현재 서비스 규모를 고려했을 때,

추가적인 배포 관리 도구 없이 `GitHub Actions`를 CD 도구로 사용해도 무리가 없다고 판단

<br>

CD 도구를 선택하는 우선순위는 다음과 같음

1. 적은 비용
2. 운영 및 설정의 간편함
3. 향후 확장 가능성

위 우선순위를 기준으로 후보군을 비교

### 후보군 조사

| CD 도구 | CI/CD 지원 | CD 성격 (Delivery / Deployment) | 실행 방식 (Self-hosted / Cloud) | 파이프라인 모델 | GitOps | UI 지원 | 과금 단위 | 유료/무료 | 비고 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **ArgoCD** | CD 전용 | **Deployment (항상 자동)** | Self-hosted (Kubernetes 내부) | 선언형 | ⭕ | ⭕ | 없음 | 무료 | Kubernetes 전용, 상태 기반 배포·Drift 자동 복구 |
| **AWS CodePipeline** | CI/CD 오케스트레이션 | Delivery / Deployment | Cloud (AWS) | 명령형 | ❌ | ⭕ | 실행 횟수 | 유료 | AWS 서비스 흐름 제어용 |
| **CircleCI** | CI 중심 (CD 가능) | Delivery / Deployment (설정에 따라) | Cloud / Self-hosted | 명령형 | ❌ | ⭕ | **초 단위** | 유료 (Free tier 제한적) | 빌드·캐시 성능 우수, CD 안정성 기능 약함 |
| **Flux** | CD 전용 | **Deployment (항상 자동)** | Self-hosted (Kubernetes 내부) | 선언형 | ⭕ | ❌ | 없음 | 무료 | Kubernetes 전용, 가볍고 CLI 중심 |
| **GitHub Actions** | CI + CD | Delivery / Deployment (설정에 따라) | Cloud / Self-hosted | 명령형 (YAML) | ❌ | ⭕ | 분 단위 | 유료 (Free tier 있음) | GitHub와 강한 통합, 러닝 커브 낮음 |
| **GitLab CI/CD** | CI + CD | Delivery / Deployment (설정에 따라) | Cloud / Self / Kubernetes runner | 명령형 (YAML) | ❌ | ⭕ | 분 단위 | 유료 (Free tier 있음) | DevSecOps 내장, Repo·Registry·보안 올인원 |
| **Jenkins** | CI + CD | Delivery / Deployment (설정에 따라) | Self-hosted | 명령형 | ❌ | ⭕ | 없음 | 무료 | 자유도 최강, 운영·보안 부담 큼 |
| **Travis CI** | CI 중심 (제한적 CD) | Delivery 위주 | Cloud | 명령형 | ❌ | ⭕ | 분 단위 | 유료 | 과거 OSS CI 표준, 대규모·엔터프라이즈 부적합 |

#### ArgoCD

- 특징
    - Kubernetes 전용 CD 도구
    - *GitOps* 기반
        > GitOps: Git 저장소를 단일 기준으로 삼아 시스템 상태를 관리하는 방식
    - *선언형 모델*
        > 선언형 모델: 어떤 상태가 되어야 하는지를 정의하는 방식
    - 클러스터 상태를 Git과 지속적으로 동기화
- 장점
    - *상태 기반 배포* 지원
        > 상태 기반 배포: 배포 이후에도 실제 상태가 원하는 상태와 일치하는지 지속적으로 확인
    - 자동 롤백 및 *Drift* 감지
        > Drift: Git에 정의된 상태와 실제 시스템 상태가 달라지는 현상
    - UI를 통해 클러스터 상태 확인 가능
- 단점
    - CI 기능 없음
    - Kubernetes 환경이 아닌 경우 사용 불가
    - 초기 개념 학습 필요

<br>

#### AWS CodePipeline

- 특징
    - AWS 네이티브 CI/CD 오케스트레이션 서비스
    - 배포 단계에서 CodeBuild, CodeDeploy와 연계
        - CodePipeline은 전체 흐름만 관리함
- 장점
    - AWS 리소스와 자연스럽게 연동됨
    - IAM 기반 접근 제어 가능
    - 완전 관리형 서비스
- 단점
    - AWS 환경에 종속됨
    - 설정과 디버깅이 복잡함
    - GitHub Actions 대비 반복 설정이 많음

<br>

#### CircleCI

- 특징
    - Cloud runner 및 self-hosted runner 지원
    - Docker-first 설계
        - 기본 실행 환경과 캐시 전략이 Docker 기준으로 설계됨
    - Orbs를 통한 설정 재사용 지원
- 장점
    - 빌드 및 캐시 성능이 우수함
    - 설정 구조가 단순함
    - Ruby on Rails, Homebrew 등 대규모 *OSS* 프로젝트에서 사용됨
        > OSS: 소스 코드가 공개된 오픈 소스 소프트웨어
- 단점
    - GitHub와의 통합성이 상대적으로 낮음
    - PR 화면에서 파이프라인 결과 확인이 제한적
    - 초 단위 과금 및 캐시/병렬 Job 많으면 비용이 폭증해 비용 예측이 어려움
    - CI 중심 도구라서 CD 안정성 기능이 부족함
        - 상태 유지, 자동 롤백 미지원

<br>

#### Flux

- 특징
    - Kubernetes 네이티브 CD 도구
    - GitOps 기반
    - CLI 중심 도구
    - *CNCF* 프로젝트
        > CNCF: Kubernetes를 관리·지원하는 클라우드 네이티브 재단
- 장점
    - 경량 구조로 운영 부담이 적음
    - Git에 정의된 상태를 자동으로 유지
    - 코드 기반 운영에 적합
- 단점
    - UI 미제공
    - 디버깅 난이도가 높음
    - Kubernetes 환경이 아닌 경우 사용 불가

<br>

#### GitHub Actions

- 특징
    - Cloud *runner* 및 self-hosted runner 지원
        > runner: CI/CD 작업을 실제로 실행하는 실행 환경
    - GitHub에 통합된 CI/CD 도구
    - YAML 기반 워크플로우
- 장점
    - PR, push, release 이벤트와 자연스럽게 연계
    - *Marketplace Action* 활용 가능
        > Marketplace Action: GitHub Actions에서 제공되는 재사용 가능한 CI/CD 작업 블록
        - 검증된 배포 패턴을 그대로 사용 가능
    - 설정과 사용이 비교적 단순함
    - 기존 CI 도구와 통합 유지 가능
- 단점
    - 복잡한 배포 *오케스트레이션*에는 한계
        > 오케스트레이션: 여러 배포 단계를 조건과 순서에 따라 조율하는 것
        - 배포 시점에만 실행되고, 배포 이후 상태를 지속적으로 관리하지 않음
    - 복잡한 환경에서는 YAML 난이도 상승
    - Private 레포지터리의 경우 Cloud runner 비용 발생

<br>

#### GitLab CI/CD

- 특징
    - GitLab에 내장된 CI/CD 도구
    - Cloud runner, Kubernetes runner, self-hosted runner 지원
    - DevSecOps 지향
        - 개발 단계부터 보안을 함께 고려하는 접근 방식
- 장점
    - 보안 스캐닝 기능 기본 제공
        - SAST: 소스 코드 분석
        - DAST: 실행 중인 애플리케이션 보안 테스트
        - Dependency Scanning: 사용 중인 라이브러리 취약점 검사
    - Repo, CI/CD, Registry, Issue 관리가 하나의 제품으로 통합됨
    - Kubernetes 연계 기능이 풍부함
- 단점
    - GitHub를 이미 사용 중인 경우 이중 관리 필요
		    - GitLab은 Repo 플랫폼 자체가 통합된 서비스므로 GitHub 코드를 GitLab으로 복제해 코드 이중 관리 필요
		    - 혹은 GitHub에 억지로 GitLab CI/CD 연결함으로써 복잡하게 운영해야 함
    - Cloud runner 및 Kubernetes runner 사용 시 비용 발생

<br>

#### Jenkins

- 특징
    - *self-hosted* 방식
        > self-hosted: 사용자가 직접 서버를 띄우고 관리해야 하는 실행 방식
    - 플러그인 기반 확장
    - *명령형 파이프라인*
        > 명령형 파이프라인: 언제, 무엇을, 어떤 순서로 실행할지를 스크립트로 직접 지시하는 방식
- 장점
    - 매우 높은 자유도
    - 내부망, 폐쇄망 환경에서도 사용 가능
    - 레거시 시스템과의 연동이 용이
- 단점
    - 서버 운영, 스케일링, 백업, 보안 패치를 직접 관리해야 함
    - 플러그인 간 충돌 가능성
        - 예: A 플러그인은 Java 17 요구, B 플러그인은 Java 21 요구
    - 플러그인 노후화로 인한 보안 취약점 발생 가능
    - *재현성*이 낮음
        > 재현성: 동일한 설정으로 언제 어디서 실행해도 같은 결과가 나오는 성질
        - Job 설정이 Jenkins 서버 내부에 저장되어 변경 이력 추적이 어려움

<br>

#### Travis CI

- 특징
    - 과거 OSS 프로젝트에서 널리 사용된 CI 도구
    - Cloud 기반 실행 방식
- 장점
    - 설정이 단순함
    - 소규모 프로젝트에서는 사용 가능
- 단점
    - 현재는 CI 도구로만 주로 인식됨
    - CD 기능이 제한적
        - 병렬 실행과 캐시 전략이 약함
    - 대규모 및 엔터프라이즈 환경에 부적합
        - 권한 관리, 보안, 감사 기능 부족


<br>
<br>

### 선택 과정

위에서 찾아본 8개의 CD 도구에서 최종 1개를 선택하기 위해 비교·분석하며 후보군을 좁혀나감

#### ArgoCD와 Flux 제외
- Kubernetes는 서비스가 폭발적으로 성장한 미래에 도입 여부 고려, 현재는 과한 아키텍처
		- 미래에 Kubernetes 도입하면 그때 CD 도구를 변경하면 됨
- 따라서 Kubernetes가 아니면 사용할 수 없는 도구들 제외

#### CricleCI, Travis CI 제외
- CI는 이미 비교·분석을 통해 GitHub Actions 사용하기로 최종 결정
- 현재는 가장 적합한 CD 도구 찾기가 목표
- 따라서 CI 중심의 도구들 제외

#### AWS CodePipeline 제외
- 인공지능 관련된 리소스는 GCP에서 관리
- AWS 리소스와 자연스럽게 연동되는 것이 오히려 AWS 환경에 종속되는 단점으로 부각됨
- 따라서 유료이면서 AWS와 GCP를 모두 사용하는 현 상황에서 AWS CodePipeline 제외

#### GitLab CI/CD 제외
- GitLab은 Repo, CI, CD, Issue 등 모든 기능이 내장돼 하나의 통합된 서비스로 존재
- GitHub에서 코드와 CI를 진행하는 현 상황에서 GitLab CD를 적용하기 위한 부수적인 리소스가 커짐
		-  코드를 GitLab으로 복제해 코드 이중 관리 필요
    - 혹은 GitHub에 억지로 GitLab CI/CD 연결하는 복잡한 운영
- 따라서 현 상황에 간편하게 통합되지 못하는 GitLab CI/CD 제외

#### Jenkins 제외
- 현재 main 브랜치로 PR 병합 후 운영 배포로 통합되는 간단한 구조
		- 즉, 복잡한 배포 오케스트레이션이나 다단계 승인/릴리즈 플로우 불필요
- AWS, GCP 멀티 클라우드 구조에서 Jenkins로 각 클라우드 인증/권한/네트워크 경로/시크릿이 집중됨
		- 관리 부담 및 보안 관리 지점이 커질 수 있음
- Jenkins용 별도 인스턴스 관리 필요해 비용 및 운영 부담 상승
- GitHub Actions과 동일한 수준으로만 Jenkins를 활용하는 현 상황에선 비용과 운영 부담이 있어 Jenkins 제외

위와 같은 소거법을 통해 최종 1인인 GitHub Actions를 사용하기로 결정

<br>
<br>
<br>

## 3. CD 파이프라인 설계 및 명세

### CD 적용 범위

- CD 적용 범위 → Continuous Deployment
- Delivery
    - 금융, 공공기관 도메인 → 철저한 정책이 필요 → 책임소재
    - 저희서비스는 배포가 중요
- CI/CD 담당 →동일 → 책임소재 문제 발생 X
- 새벽 3시배포  → DevOps 부담 → Deployment를 통해 → 서비스 유지보수에 집중할 수 있음

### CD 도입 과정에서의 변화

- 자동 롤백 전략 구축 가능
- 무중단 배포
    - 인스턴스 Scale Up?
    - t3.xlarge →149.76$
    - (메모리 실제 측정? 추정? 필요할 듯…)

### 파이프라인 개요

- FE, BE, AI
- CD 적용 범위 → Continuous Delivery/ Continuous Development?
- 시나리오를 각 애플리케이션 별로 나누기
    - FE는 정적 서빙 → 사실상 무중단 배포
    - BE는 Blue/Green 으로 배포 → 포트 번호 변경하기
    - AI → 사실상 불가능 (신경 안써도될듯?)
- 배포전략
    - 선택이유
    - Rolling, Blue/Green, Canary등
    - 프론트엔드
        - nginx reload (무중단이긴 한데 완전 무중단은 아닐 수도)
    - 백엔드
        - blue/green
        - rolling이나 canary는 무조건 다중 인스턴스가 필요하기 때문
    - AI는 다르게
        - 중단 배포 (잠시라도 2대의 GPU 인스턴스가 뜨는 경우 X)
        - 기존 애플리케이션 정지 → 새로운 버전으로 애플리케이션 실행
        - AI 기능은 10부터 4시까지 운영 종료 (6시간)
            - 9시 59분에 들어온 분석 요청은 진행하고 응답해줌

### 파이프라인 다이어그램

### 프론트엔드

1. 아티팩트 다운로드
2. OIDC 토큰으로 인스턴스 접속
    1. 인스턴스 환경 변수로 애플리케이션 포트 번호 저장돼 있음
3. 아티팩트 전송(?)
4. backup이 current의 실제 파일 가리키도록 갱신
5. current이 새 파일 가리키도록 수정
6. nginx reload
7. 10번, sleep 5초 동안 헬스 체크
    1. 실패하면
        1. current가 다시 backup을 가리키도록 갱신
        2. nginx config (포트) 수정 및 reload
    2. 성공하면 끝

### 백엔드

1. 아티팩트 다운로드
2. OIDC 토큰으로 인스턴스 접속
    1. 인스턴스 환경 변수로 애플리케이션 포트 번호 저장돼 있음
3. 환경 변수 포트 변경하는 쉘 스크립트 실행
    1. 3001 → 3000, 3000 → 3001 처럼 변경해줌
4. 애플리케이션 실행
    1. 표준 에러 발생 시 그대로 워크 플로 종료
5. nginx config (포트) 수정
    1. 포트 수정…
6. nginx reload
7. 10번, sleep 5초 동안 헬스 체크
    1. 실패하면
        1. nginx config (포트) 수정 및 reload
        2. 새 애플리케이션 삭제
    2. 성공하면
        1. 직전 애플리케이션 종료

- 롤백 시나리오
    - 배포 과정에서 에러발생 → 새 버전 애플리케이션 삭제
    - 배포 완료됐는데(헬스체크? 통과) nginx로 연결했더니 에러 발생 → nginx가 직전 애플리케이션 다시 가리키도록 포트 수정 및 reload
    - 서비스 과정에서 에러 발생 → 모니터링 통해서 확인하고 → 디스코드에서 확인 → 수동 대응
        - 즉각적인 대응을 해도 어느정도의 다운타임은 발생

### AI

1. 아티팩트 다운로드
2. ssh로 인스턴스 접속
    1. 인스턴스 환경 변수로 애플리케이션 포트 번호 저장돼 있음
3. 현재 애플리케이션 종료
4. 새로 애플리케이션 실행

#### 파이프라인 구성

- 스크립트 첨부
 - 트리거 조건
- FE CD
- BE CD
- AI CD

<br>
<br>
<br>

## 4. 모니터링 방안

- aws
    - cloudwatch logs, metrics 설정. 수집 대상. 수집하는 메트릭.
    - s3에 저장하는 위치, 자동 삭제 정책, 업로드 트리거
- gcp
    - GCP Cloud logging 설정
- **CloudWatch Alarm → SNS → Lambda → Discord(Webhook)** 구조
    - 성공/실패 둘다 전송

### 보안 처리

- ssh 접속 대신 OIDC 토큰 사용
    - 22번 포트를 보안 그룹 인바운드에서 제거함으로써 … 안전함

<br>
<br>
<br>

## 5. 향후 개선 방안

- 한계점 ? → 어떻게 개선할지 작성

### 한계점

- 단일 인스턴스라서 모든 게 퍼블릭이라 위험
- 특정 애플리케이션에 대한 스케일 아웃 불가
- 한 애플리케이션 업데이트할 때 다른 잘 동작하고 있는 애플리케이션들이 영향 받을 수도 있지 않을까…
    - 예를 들어 백엔드만 수정하는 건데, 잘못 건드려서 프론트엔드까지 오류나면… 그럴 일 없나
- 인스턴스 하나라서 SPOF
- 인스턴스에 환경 설정하기 … 귀찮음?

### 개선 방안

- 서브넷 나누기
- 다중 인스턴스
- 다중화 통해 SPOF 줄이기?
- 도커 사용
    - 개발 환경과 운영 환경의 싱크 쉽게 맞춤