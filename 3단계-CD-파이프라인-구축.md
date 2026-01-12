## 1. 도입 배경

### 현재 상황

- 프론트엔드(React), 백엔드(Spring), AI 서버(vLLM)로 구성
    - 프론트엔드, 백엔드는 같은 AWS EC2에 존재
    - AI서버는 GCP Cloud GPU에 존재
- 프론트엔드, 백엔드, AI서버 독립적인 GitHub 레포지토리에서 관리
- CI 파이프라인 구축 완료

### CD 부재의 문제점 및 한계 

1. 서비스 가용성 및 사용자 경험 저하

- 단일 인스턴스 환경에서 직접 애플리케이션을 배포하는 방식은 10~20분의 다운타임이 발생하고 이는 사용자 경험을 저하시키고 서비스 이탈을 초래하며 전반적인 신뢰도를 저하시킴

- 운영 장애 시 자동화된 롤백 수단이 없어, 담당자가 수동으로 이전 버전을 찾아 재배포해야함 이 과정에서 발생하는 대응 지연은 서비스 가용성에 부정적인 영향을 미침

2. 운영 효율성 저하 및 인적 리스크 상존

- SCP 파일 전송, CLI 명령어 입력 등 매 배포 시 반복되는 수동 조작은 오타나 경로 설정 실수 등은 휴먼 에러를 유발할 가능성이 높음

- 현재 CI(빌드)는 자동화되어 있으나 배포 단계에서만 담당자가 개입해야 하는 현 구조는 인력 낭비라고 할 수 있음, 아티팩트 다운로드, 전송, 실행과 같은 루틴한 작업은 자동화의 대상이지 전문가가 직접 수행할 업무가 아니라고 판단됨

3. 형상 관리 및 버전 동기화의 복잡성

- 4개의 독립적인 레포지토리를 수동으로 동기화하여 배포하는 방식은 버전 불일치 리스크가 발생하며 이는 형상 관리의 파편화를 초래하며 DevOps 담당자의 관리 부하를 가중시킴


### 필요성(기대효과)

1. 빠른 배포 주기 확보 및 릴리즈 자동화
- CI 단계에서 생성된 아티팩트가 검증 즉시 운영 환경으로 전달되므로, 코드 머지부터 실제 서비스 반영까지의 시간을 최소화할 수 있음

2. 휴먼 에러 방지 및 안정적인 운영 확보
 - SCP 전송이나 CLI 명령어 입력 등 사람이 직접 개입하던 단계를 스크립트 기반 자동화로 대체함으로서 오타, 경로 설정 오류, 권한 누락 등 배포 과정에서 발생하는 인적 오류를 방지할 수 있음


3. 실패 시 즉각적인 자동 롤백(Rollback) 전략 구축
- 배포 직후 헬스 체크를 통해 서비스 이상이 감지될 경우, 시스템이 즉시 이전 버전의 아티팩트로 교체하는 자동 롤백을 수행할 수 있음

- 수동 롤백 시 발생하는 패닉을 방지할 수 있고 시간 소요를 최소화할 수 있음

4. 단일 서버 환경에서도 무중단 배포 실현
- 기존의 '서버 중단 후 교체' 방식에서 벗어나, Caddy의 Hot-Reload와 심볼릭 링크를 활용 Canary, Rolling, Blue/Green 배포 방식중 하나를 도입해 무중답 배포를 수행할 수 있음

-  단일 인스턴스 내에서 새로운 버전의 애플리케이션 준비를 완료한 후, 트래픽 경로를 전환함으로써 10~20분에 달하던 다운타임을 0초에 가깝게 줄일 수 있음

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

### CD 범위 설계 
- CD에는 Continuous Delivery와 Continuous Deployment 두가지가 있음

#### Continuous Delivery

- 코드 변경 사항이 자동으로 빌드된 후 테스트를 거쳐 실제로 배포 가능한 상태까지 준비하는 방식으로 실제 배포는 사람의 수동 승인을 통해서 이루어짐
##### 적합한 상황
- "배포 준비는 끝났지만, **최종 결정은 사람이 내리는** 환경"에 적합
- 금융, 결제, 의료처럼 릴리즈 리스크가 큰 도메인
- 대규모 엔터프라이즈 소프트웨어처럼 한번의 배포가 수많은 연관 시스템에 영향을 끼치는 복잡한 환경
- QA와 공지, 정책 반영 비즈니스 오퍼레이션이 필수적인 서비스

#### Continuous Deployment

- 코드 변경 사항이 자동으로 빌드된 후 테스트를 거쳐 실제로 배포까지 수행하는 방식으로 사람의 개입을 최소화 할 수 있음

##### 적합한 환경
- 검증만 되면 즉시 고객에게 가치를 전달하는 서비스에 적합
- 스타트업이나 초기 프로젝트처럼 빠른 시장 검증을 확인하고, 배포주기를 단축하여 경쟁 우위를 점해야 하는 환경에 적합
- MSA와 같이 여러개의 서비스로 쪼개진 환경에서 서비스를 수동으로 배포하는 상황

#### CD 범위 선택

- 댕동여지도는 현재 서비스 초기 상황으로 빠르게 서비스를 개발하고 배포해야함, 이를 통해서 빠르게 시장에서의 수요성을 검증하고 배포주기를 단축해서 사용자들에게 다양한 경험을 제공하는 것이 중요하다고 판단되므로 Continuous Deployent를 사용하기로 결정함
- 기존 수동 배포 방식에서는 주2번 새벽시간에 배포를 해야하므로 DevOps 개발자의 부담이 컸고 휴먼 에러 발생 가능성이 있었지만, Continuous Deployment를 도입하면 이러한 부담을 줄이고 배포 주기를 짧게 가져갈 수 있을것으로 판단됨

### 파이프라인 개요

- FE, BE, AI
- CD 적용 범위 → Continuous Delivery/ Continuous Development?
- 시나리오를 각 애플리케이션 별로 나누기
    - FE는 정적 서빙 → 사실상 무중단 배포
    - BE는 Blue/Green 으로 배포 → 포트 번호 변경하기
    - AI → 사실상 불가능 (신경 안써도될듯?)
- [x] 배포전략
    - [x] 선택이유
    - [x] Rolling, Blue/Green, Canary등
    - 프론트엔드
        - caddy reload (무중단이긴 한데 완전 무중단은 아닐 수도)
    - 백엔드
        - blue/green
        - rolling이나 canary는 무조건 다중 인스턴스가 필요하기 때문
    - AI는 다르게
        - 중단 배포 (잠시라도 2대의 GPU 인스턴스가 뜨는 경우 X)
        - 기존 애플리케이션 정지 → 새로운 버전으로 애플리케이션 실행
        - AI 기능은 10부터 4시까지 운영 종료 (6시간)
            - 9시 59분에 들어온 분석 요청은 진행하고 응답해줌

### 배포 전략 

#### 현재 배포 방식의 문제점
- 댕동여지도는 사용자가 제일 적을것으로 예상되는 시간인 새벽 3시에 배포를 진행하며 다운타임은 10~20분정도 될것으로 예상됨
- 이러한 다운타임의 발생하는 동안은 사용자는 서비스를 사용할 수 없다는게 가장 큰 문제
- 배포 실패 시 이전 버전으로 롤백을 해야되기 때문에 다운타임이 연장될 수 있다는 잠재적 위험이 존재하며 이는 개발자들에게 부담으로 이어질 수 있음
- 매번 서비스를 중단하고 배포해야하므로 배포 주기가 길어지고 코드반영을 모았다가 한번에 하게됨
- 긴급한 보안 패치나 기능 수정이 필요할 때도 서비스 중단 일정을 조율해야 하므로 대응 속도가 느려짐

#### 무중단 배포의 필요성
- 무중단 배포는 다운타임이 발생하지 않아 사용자는 시간과 장소애 구애받지 않고 서비스를 이용할 수 있음
- 자동화된 무중단 배포 파이프라인(CI/CD)을 통해 배포 과정에서의 인적 오류를 줄이고, 개발자와 운영진의 심리적·업무적 부담을 완화할 수 있음
- 서비스 점검 공지, 일정 조율, CS 대응 등에 소모되던 운영 리소스를 서비스 핵심 기능 개발과 품질 향상에 집중시킬 수 있음
- 변경 사항을 한꺼번에 모아 배포하는 '빅뱅 배포'의 위험을 방지하고, 작은 단위의 업데이트를 수시로 반영하여 서비스 개선 속도를 높일 수 있음
- 치명적인 버그나 보안 취약점 발견 시, 서비스 중단 없이 즉각적인 패치를 적용함으로써 비즈니스 연속성을 유지하고 리스크를 최소화할 수 있음

#### 배포 방식 선정
- 무중단 배포 방식으로는 Rolling, Canary, Blue/Green등이 있고, 댕동여지도 는 단일 인스턴스 상황에서 **Blue/Green**이 적합하다고 판단했음 그 근거는 아래와 같음
	- Blue/Green 방식은 새로운 버전을 띄운 후, 사용자 트래픽을 보내기 전에 미리 접속해 볼 수 있으며, 만약 새로운 버전에서 문제가 발생한다면 포트만 바꿔서 트래픽을 다시 이전버전으로 보내 피해를 최소화할 수 있어 적합하다고 판단함
	-  Rolling 배포 방식 보통 여러 대의 서버가 있을 때 하나씩 교체하는 방식으로 인스턴스가 1개인 경우, 기존 앱을 끄고 새 앱을 켜야 하므로 무조건적으로 다운타임이 발생함
	- Canary 배포 방식은 트래픽의 일부만 새 버전으로 보내는 방식으로 이를 위해선 매우 정교한 라우팅 설정이 필요하며, 단일 인스턴스 에서 운영하는 서비스에서는 불필요한 인력 소비로 이어질 수 있음

### 파이프라인 다이어그램

### 프론트엔드



#### 프론트엔드 CD 플로우차트

```mermaid
flowchart TD
    %% 스타일 정의
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef success fill:#d1e7dd,stroke:#0f5132,color:#0f5132,stroke-width:2px;
    classDef fail fill:#f8d7da,stroke:#842029,color:#842029,stroke-width:2px;
    classDef aws fill:#FF9900,stroke:#232F3E,color:white,font-weight:bold;
    classDef runner fill:#24292f,stroke:#24292f,color:white;

    Start([🚀 Push to main / Dispatch]) --> BuildJob

    %% 1. CI 빌드 단계
    subgraph GitHub_Runner [GitHub Actions Runner]
        direction TB
        BuildJob[📦 Build Job<br/>pnpm install & build]:::runner
        UploadArt[Artifact 업로드<br/>dist 폴더]:::runner
        
        DeployStart[Deploy Job 시작]:::runner
        AWSAuth[🔑 AWS 인증<br/>OIDC & Role Assume]:::aws
        DownloadArt[Artifact 다운로드]:::runner
        SCP[📡 SCP 파일 전송<br/>Runner -> EC2 /tmp]:::runner

        BuildJob --> UploadArt
        UploadArt --> DeployStart
        DeployStart --> AWSAuth --> DownloadArt --> SCP
    end

    SCP --> ScriptStart

    %% 2. CD 배포 단계 (EC2 내부)
    subgraph EC2_Server [AWS EC2 Server]
        direction TB
        ScriptStart(📜 배포 스크립트 실행):::aws
        
        subgraph File_Ops [파일 처리]
            MoveFiles[📂 파일 이동<br/>/tmp -> /releases/SHA]
            BackupLink[🔗 Backup 링크 갱신<br/>Current -> Backup]
            CurrentLink[✨ Current 링크 교체<br/>New Version -> Current]
        end

        ScriptStart --> MoveFiles --> BackupLink --> CurrentLink

        %% 검증 단계 1: Caddy 설정
        ValidateCaddy{🔍 Caddy 설정 검증?}
        CurrentLink --> ValidateCaddy

        %% 검증 1 실패 (롤백)
        RevertLink1[🔙 링크 즉시 원복<br/>Backup -> Current]:::fail
        ExitFail1([❌ 배포 실패<br/>Caddy Config Error]):::fail
        ValidateCaddy -- Fail --> RevertLink1 --> ExitFail1

        %% 검증 1 성공
        ReloadCaddy[🔄 Caddy Reload]:::aws
        ValidateCaddy -- Pass --> ReloadCaddy

        %% 검증 단계 2: 헬스 체크
        HealthCheck{🏥 Health Check<br/>Curl localhost?}
        ReloadCaddy --> HealthCheck

        %% 검증 2 실패 (롤백)
        RevertLink2[🔙 링크 원복<br/>Backup -> Current]:::fail
        RollbackReload[🔄 Caddy 롤백 Reload]:::fail
        ExitFail2([❌ 배포 실패<br/>접속 불가]):::fail
        HealthCheck -- Fail --> RevertLink2 --> RollbackReload --> ExitFail2

        %% 최종 성공
        Cleanup[🧹 구버전 정리<br/>최신 5개 유지]:::success
        DeploySuccess([🎉 배포 성공]):::success
        
        HealthCheck -- OK --> Cleanup --> DeploySuccess
    end

    %% 연결선 스타일 (문제가 발생한 줄 수정)
    linkStyle default stroke-width:2px,fill:none,stroke:#555
```
```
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
```

#### 프론트엔드 CD 스크립트

```yaml
name: FE CD (Deploy to EC2)

on:
  push:
    branches: ["main"]
  workflow_dispatch: {}

permissions:
  contents: read
  id-token: write # AWS OIDC 인증을 위해 필요

concurrency:
  group: fe-cd-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # ====================================================
  # 1. 빌드 Job (변동 없음)
  # ====================================================
  build:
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
        run: pnpm install --frozen-lockfile

      - name: Build (Vite)
        run: pnpm build

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: dist-files
          path: dist
          retention-days: 30

  # ====================================================
  # 2. 배포 Job (수정됨)
  # ====================================================
  deploy:
    needs: build
    runs-on: ubuntu-latest
    
    steps:
      # AWS 인증
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-northeast-2

      # 아티팩트 다운로드
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: dist-files
          path: dist

      # 1. 파일 전송 (SCP) -> 스크립트 실행 전 필수 단계
      - name: Copy files to EC2
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.AWS_HOST }}
          username: ${{ secrets.AWS_USERNAME }}
          key: ${{ secrets.AWS_SSH_KEY }}
          source: "dist/*"
          target: "/tmp/fe-deploy-${{ github.sha }}"
          strip_components: 1

      # 2. 배포 스크립트 실행 (최적화된 로직 적용)
      - name: Deploy Script on EC2
        uses: appleboy/ssh-action@v1.0.3
        env:
          GITHUB_SHA: ${{ github.sha }}
        with:
          host: ${{ secrets.AWS_HOST }}
          username: ${{ secrets.AWS_USERNAME }}
          key: ${{ secrets.AWS_SSH_KEY }}
          envs: GITHUB_SHA
          script: |
            #!/usr/bin/env bash
            
            # 에러 발생 시 즉시 실패 + 미정의 변수 사용 금지 + 파이프 실패 감지
            set -euo pipefail

            # === 경로 설정 ===
            DEPLOY_DIR="/opt/daeng-map/frontend"            # FE 배포 루트
            RELEASES_DIR="${DEPLOY_DIR}/releases"           # 릴리즈 보관함
            TEMP_DIR="/tmp/fe-deploy-${GITHUB_SHA}"         # 업로드된 임시 폴더

            NEW_VERSION_DIR="${RELEASES_DIR}/${GITHUB_SHA}" # 이번 배포될 폴더
            CURRENT_LINK="${DEPLOY_DIR}/current"            # 현재 서비스 중인 심볼릭 링크
            BACKUP_LINK="${DEPLOY_DIR}/backup"              # 롤백용 백업 링크

            echo "🚀 배포 시작: ${GITHUB_SHA}"

            # 폴더 생성
            mkdir -p ${RELEASES_DIR}

            # 1. 파일 이동 (Temp -> Releases)
            echo "📦 파일 이동 중..."

            if [ -d "${TEMP_DIR}" ]; then
                mv ${TEMP_DIR} ${NEW_VERSION_DIR}
            else
                echo "❌ 전송된 파일이 없습니다."
                exit 1
            fi

            # 2. 백업 링크 갱신 (직전 버전을 백업으로 저장)
            if [ -L "${CURRENT_LINK}" ]; then
              TARGET=$(readlink "${CURRENT_LINK}")
              ln -sfn "${TARGET}" "${BACKUP_LINK}"
              echo "cw 백업 링크 갱신: ${BACKUP_LINK} -> ${TARGET}"
            fi

            # 3. Current 링크 교체 (새 버전 적용)
            ln -sfn "${NEW_VERSION_DIR}" "${CURRENT_LINK}"
            echo "✨ Current 링크 교체: ${CURRENT_LINK} -> ${NEW_VERSION_DIR}"

            # 4. Caddy 설정 사전 검증 (안전장치)
            echo "🔍 Caddy 설정 문법 검사..."
            if ! sudo caddy validate --config /etc/caddy/Caddyfile; then
              echo "❌ Caddy 설정 검증 실패! 롤백합니다."
              
              # 즉시 롤백 (리로드 전이므로 링크만 돌려놓으면 됨)
              if [ -L "${BACKUP_LINK}" ]; then
                 ln -sfn "$(readlink "${BACKUP_LINK}")" "${CURRENT_LINK}"
                 echo "🔙 링크 원복 완료"
              fi
              exit 1
            fi

            # 5. Caddy Reload (실제 반영)
            echo "🔄 Caddy 리로드..."
            sudo caddy reload --config /etc/caddy/Caddyfile

            # 6. 배포 결과 확인 (단순 접속 확인)
            echo "🏥 배포 상태 확인..."

            # -f: 404/500 에러 시 실패로 간주, --max-time 3: 3초 타임아웃
            if curl -f -s -o /dev/null --max-time 3 "http://localhost"; then
              echo "🎉 배포 성공! (HTTP 200 OK)"
              
              # 성공했으므로 오래된 버전 정리 (최신 5개 유지)
              echo "🧹 오래된 버전 정리 중..."
              cd ${RELEASES_DIR} && ls -t | tail -n +6 | xargs -I {} rm -rf {}
            else
              echo "🚨 접속 실패! (Caddy는 떴으나 파일을 못 찾거나 권한 문제)"
              echo "🔙 롤백 진행..."
              
              # 롤백 로직 (링크 복구 + 리로드)
              if [ -L "${BACKUP_LINK}" ]; then
                PREV_TARGET=$(readlink "${BACKUP_LINK}")
                ln -sfn "${PREV_TARGET}" "${CURRENT_LINK}"
                echo "🔙 Current 링크 복구: ${PREV_TARGET}"
                
                sudo caddy reload --config /etc/caddy/Caddyfile
                echo "🔄 Caddy 롤백 리로드 완료"
              else
                echo "❌ 롤백할 백업본이 없습니다."
              fi
              
              # 스크립트 비정상 종료 처리 (GitHub Actions 실패 표시)
              exit 1
            fi
```

- 프론트엔드는 정적 배포를 수행하기 때문에 문제가 발생한다면 롤백 스크립트를 실행해서 심볼릭 링크만 실행해서 current버전을 가리키던 심볼릭 링크를 backup으로만 바꿔주됨, 따라서 웹서버 Caddy를 Reload만 해주면 되므로 0~1초의 순간적인 다운타임이 발생할 것으로 예상됨


### 백엔드

#### 백엔드 CD 플로우차트

```mermaid
flowchart TD
    %% 스타일 정의
    classDef runner fill:#24292f,stroke:#24292f,color:white;
    classDef aws fill:#FF9900,stroke:#232F3E,color:white,font-weight:bold;
    classDef success fill:#d1e7dd,stroke:#0f5132,color:#0f5132,stroke-width:2px;
    classDef fail fill:#f8d7da,stroke:#842029,color:#842029,stroke-width:2px;
    classDef process fill:#e1f5fe,stroke:#0288d1,color:#01579b;

    %% 1. CI 단계
    subgraph GitHub_Runner [CI: Build & Transfer]
        Build[📦 Gradle Build<br/>bootJar]:::runner
        SCP[📡 SCP 전송<br/>Runner -> EC2 /tmp]:::runner
        Build --> SCP
    end

    %% 2. CD 단계
    subgraph EC2_Server [CD: Blue/Green Deploy]
        direction TB
        SCP --> PortCheck{🔍 현재 Active 포트 확인}

        %% 포트 결정 (텍스트를 따옴표로 감싸 에러 방지)
        PortCheck -- "8080 응답 (Blue)" --> SetGreen1["Target: 8081<br/>(Current: 8080)"]:::process
        PortCheck -- "응답 없음 (Green)" --> SetGreen2["Target: 8080<br/>(Current: 8081)"]:::process

        %% 새 버전 실행
        SetGreen1 --> KillZombie
        SetGreen2 --> KillZombie
        
        KillZombie[🧹 Target 포트 청소]
        KillZombie --> StartApp[🚀 새 애플리케이션 실행]:::aws

        %% 검증 단계
        StartApp --> HealthCheck{🏥 Health Check<br/>Loop 10회}

        %% ❌ 헬스 체크 실패 시
        HealthCheck -- Fail --> KillNew1[💀 새 프로세스 Kill]:::fail
        KillNew1 --> ShowLog[📄 로그 출력 & 종료]:::fail

        %% ✅ 헬스 체크 성공 시
        HealthCheck -- Pass --> UpdateCaddy["📝 Caddy Config 변경<br/>reverse_proxy -> TargetPort"]:::process
        UpdateCaddy --> ReloadCaddy{🔄 Caddy Reload}

        %% ❌ Caddy 리로드 실패
        ReloadCaddy -- Fail --> RevertConfig[🔙 Config 원복]:::fail
        RevertConfig --> RevertReload[🔄 롤백 Reload]:::fail
        RevertReload --> KillNew2[💀 새 프로세스 Kill]:::fail

        %% 🎉 최종 성공
        ReloadCaddy -- Success --> KillOld[🛑 구버전 종료]:::success
        KillOld --> Cleanup[🧹 릴리즈 정리]:::success
        Cleanup --> Finish([🎉 배포 완료]):::success
    end
```

```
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
```

- 롤백 시나리오
    - 배포 과정에서 에러발생 → 새 버전 애플리케이션 삭제
    - 배포 완료됐는데(헬스체크? 통과) nginx로 연결했더니 에러 발생 → nginx가 직전 애플리케이션 다시 가리키도록 포트 수정 및 reload
    - 서비스 과정에서 에러 발생 → 모니터링 통해서 확인하고 → 디스코드에서 확인 → 수동 대응
        - 즉각적인 대응을 해도 어느정도의 다운타임은 발생

#### 백엔드 CD 스크립트

```yaml
name: BE CD (Blue/Green Deploy)

on:
  push:
    branches: ["main"]
  workflow_dispatch: {}

permissions:
  contents: read
  id-token: write # AWS OIDC 인증용

concurrency:
  group: be-cd-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # ====================================================
  # 1. 빌드 Job
  # ====================================================
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Build with Gradle
        run: ./gradlew clean bootJar -x test

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-jar
          path: build/libs/*.jar
          retention-days: 1

  # ====================================================
  # 2. 배포 Job (Blue/Green)
  # ====================================================
  deploy:
    needs: build
    runs-on: ubuntu-latest
    
    steps:
      # AWS 인증
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-northeast-2

      # 아티팩트 다운로드
      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: app-jar
          path: build/libs

      # 1. 파일 전송 (SCP) -> 임시 폴더로 전송
      - name: Copy JAR to EC2
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.AWS_HOST }}
          username: ${{ secrets.AWS_USERNAME }}
          key: ${{ secrets.AWS_SSH_KEY }}
          source: "build/libs/*.jar"
          target: "/tmp/be-deploy-${{ github.sha }}"
          strip_components: 2 # build/libs/ 경로 제거하고 jar만 전송

      # 2. 배포 스크립트 실행 (Blue/Green Logic)
      - name: Deploy with Port Switching
        uses: appleboy/ssh-action@v1.0.3
        env:
          GITHUB_SHA: ${{ github.sha }}
        with:
          host: ${{ secrets.AWS_HOST }}
          username: ${{ secrets.AWS_USERNAME }}
          key: ${{ secrets.AWS_SSH_KEY }}
          envs: GITHUB_SHA
          script: |
            #!/usr/bin/env bash
            set -euo pipefail # 에러 발생 시 즉시 종료

            # === 설정 변수 ===
            BASE_DIR="/opt/daeng-map/backend"
            RELEASES_DIR="${BASE_DIR}/releases"
            NEW_RELEASE_DIR="${RELEASES_DIR}/${GITHUB_SHA}"
            TEMP_JAR_DIR="/tmp/be-deploy-${GITHUB_SHA}"
            UPSTREAM_CONF="/etc/caddy/conf.d/upstream.caddy"

            echo "🚀 배포 시작: ${GITHUB_SHA}"
            
            # 폴더 생성
            mkdir -p ${RELEASES_DIR}

            # 1. 포트 확인 및 결정 (Blue/Green)
            # 현재 8080이 살아있는지 확인 (타임아웃 2초)
            IS_8080_ALIVE=$(curl -s -o /dev/null -w "%{http_code}" --max-time 2 http://localhost:8080/api/health || echo "fail")

            if [ "$IS_8080_ALIVE" == "200" ]; then
              TARGET_PORT=8081
              CURRENT_PORT=8080
            else
              TARGET_PORT=8080
              CURRENT_PORT=8081
            fi

            echo "🔵 현재 활성 포트: $CURRENT_PORT"
            echo "🟢 배포 타겟 포트: $TARGET_PORT"

            # 2. 파일 준비 (임시 폴더 -> 릴리즈 폴더)
            mkdir -p ${NEW_RELEASE_DIR}
            if [ -d "${TEMP_JAR_DIR}" ]; then
                mv ${TEMP_JAR_DIR}/*.jar ${NEW_RELEASE_DIR}/app.jar
            else
                echo "❌ 전송된 JAR 파일이 없습니다."
                exit 1
            fi

            # 기존에 타겟 포트에서 돌고 있는 좀비 프로세스가 있다면 정리
            PID_TO_KILL=$(lsof -ti :${TARGET_PORT} || true)
            if [ -n "$PID_TO_KILL" ]; then
              echo "🧹 타겟 포트($TARGET_PORT)의 기존 프로세스 정리 (PID: $PID_TO_KILL)..."
              kill -9 $PID_TO_KILL || true
            fi

            # 3. 새 애플리케이션 실행
            echo "🚀 애플리케이션 시작 (Port: $TARGET_PORT)..."

            nohup java -jar -Dserver.port=${TARGET_PORT} \
              -Dspring.profiles.active=prod \
              ${NEW_RELEASE_DIR}/app.jar > ${NEW_RELEASE_DIR}/app.log 2>&1 &

            NEW_PID=$!
            echo "📝 새 프로세스 PID: $NEW_PID"

            # 4. 헬스 체크
            echo "🏥 헬스 체크 시작..."
            HEALTH_CHECK_URL="http://localhost:${TARGET_PORT}/api/health"
            IS_HEALTHY=0

            for i in {1..10}; do
              sleep 5
              # curl 실패 시 스크립트가 죽지 않도록 || echo "fail" 처리
              HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" ${HEALTH_CHECK_URL} || echo "fail")

              if [ "$HTTP_CODE" == "200" ]; then
                echo "✅ 헬스 체크 성공! (Port: $TARGET_PORT)"
                IS_HEALTHY=1
                break
              else
                echo "⏳ 시작 대기 중... ($i/10) (Code: $HTTP_CODE)"
              fi
            done

            # 5. 결과 처리 및 트래픽 전환
            if [ "$IS_HEALTHY" -eq 1 ]; then
                echo "🔄 Caddy 연결 변경 중 (Port: $TARGET_PORT)..."
                
                # [수정] sudo 권한으로 파일 쓰기
                echo "reverse_proxy localhost:${TARGET_PORT}" | sudo tee ${UPSTREAM_CONF} > /dev/null

                if sudo caddy reload --config /etc/caddy/Caddyfile; then
                    echo "🎉 배포 성공 및 트래픽 전환 완료."
                    
                    # 6. 구버전 종료 (Graceful Shutdown)
                    OLD_PID=$(lsof -ti :${CURRENT_PORT} || true)
                    if [ -n "$OLD_PID" ]; then
                        echo "🛑 구버전 프로세스 종료 (Port: $CURRENT_PORT, PID: $OLD_PID)..."
                        kill -15 $OLD_PID
                        sleep 5
                        # 안 죽으면 강제 종료
                        kill -9 $OLD_PID 2>/dev/null || true
                    fi
                else
                    echo "🚨 Caddy Reload 실패! 롤백합니다."
                    
                    # 롤백: 설정 원복
                    echo "reverse_proxy localhost:${CURRENT_PORT}" | sudo tee ${UPSTREAM_CONF} > /dev/null
                    sudo caddy reload --config /etc/caddy/Caddyfile
                    
                    # 실패한 새 프로세스 종료
                    kill -9 $NEW_PID
                    exit 1
                fi
            else
                echo "❌ 헬스 체크 실패. 배포를 중단하고 새 프로세스를 종료합니다."
                
                # 실패한 프로세스 정리 및 로그 출력
                kill -9 $NEW_PID
                echo "=== Application Log (Last 20 lines) ==="
                tail -n 20 ${NEW_RELEASE_DIR}/app.log
                exit 1
            fi

            # 오래된 릴리즈 폴더 정리 (최근 5개 유지)
            echo "🧹 오래된 릴리즈 정리 중..."
            cd ${RELEASES_DIR} && ls -t | tail -n +6 | xargs -I {} rm -rf {}
```

- 백엔드는 Spring Boot 애플리케이션으로, 배포 중 서비스 중단을 최소화하기 위해 Blue/Green(포트 스위칭 기반) 배포를 적용

- 단일 인스턴스 환경이라 인스턴스를 추가로 띄우는 방식의 Blue/Green은 제한적이므로 8080/8081 두 포트에 교대로 신규 버전을 기동한 뒤 프록시(Caddy) 업스트림을 스위칭하는 방식으로 트래픽을 전환


### AI

#### AI CD 플로우차트

```mermaid
flowchart TD
    %% 스타일 정의
    classDef runner fill:#24292f,stroke:#24292f,color:white;
    classDef aws fill:#FF9900,stroke:#232F3E,color:white,font-weight:bold;
    classDef process fill:#e1f5fe,stroke:#0288d1,color:#01579b;
    classDef stop fill:#fff3cd,stroke:#856404,color:#856404;
    classDef success fill:#d1e7dd,stroke:#0f5132,color:#0f5132,stroke-width:2px;
    classDef fail fill:#f8d7da,stroke:#842029,color:#842029,stroke-width:2px;

    %% 1. CI 단계
    subgraph GitHub_Runner [CI: Package & Transfer]
        Zip["📦 Source Zip 압축<br/>(.git, venv 제외)"]:::runner
        SCP["📡 SCP 파일 전송<br/>Runner -> EC2 /tmp"]:::runner
        Zip --> SCP
    end

    %% 2. CD 단계
    subgraph EC2_Server [CD: Stop & Start Deploy]
        direction TB
        SCP --> Unzip["📂 압축 해제 & 폴더 준비"]:::aws

        %% 환경 설정
        Unzip --> VenvCheck{"🐍 가상환경(venv)<br/>존재 확인"}
        VenvCheck -- No --> CreateVenv["가상환경 생성"]:::process
        VenvCheck -- Yes --> ActivateVenv
        CreateVenv --> ActivateVenv["가상환경 활성화"]:::process
        ActivateVenv --> InstallDep["📦 Pip Install<br/>requirements.txt"]:::process

        %% 중단 (Stop)
        InstallDep --> CheckOld{"🔍 구버전 프로세스<br/>(Lsof Port Check)"}
        CheckOld -- "Found (Running)" --> KillGrace["🛑 Graceful Kill (-15)"]:::stop
        KillGrace --> CheckKill{종료 확인}
        CheckKill -- "Still Alive" --> KillForce["💀 Force Kill (-9)"]:::stop
        CheckKill -- "Dead" --> StartNew
        KillForce --> StartNew
        CheckOld -- "Not Found" --> StartNew

        %% 시작 (Start)
        StartNew["🔥 새 프로세스 실행<br/>nohup uvicorn"]:::aws
        StartNew --> Wait["⏳ 5초 대기 (Booting)"]
        Wait --> Verify{"🏥 PID 확인"}

        %% 검증
        Verify -- "PID 존재" --> Success([🎉 배포 성공]):::success
        Verify -- "PID 없음" --> LogCheck["📄 로그 출력<br/>tail app.log"]:::fail
        LogCheck --> Fail([❌ 배포 실패]):::fail
    end
```
```
1. 아티팩트 다운로드
2. ssh로 인스턴스 접속
    1. 인스턴스 환경 변수로 애플리케이션 포트 번호 저장돼 있음
3. 현재 애플리케이션 종료
4. 새로 애플리케이션 실행
```


#### AI CD 스크립트

```yaml
name: AI CD (Stop & Start Deploy)

on:
  push:
    branches: ["main"]
  workflow_dispatch: {}

permissions:
  contents: read
  id-token: write # AWS OIDC 인증용

concurrency:
  group: ai-cd-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # ====================================================
  # 1. 아티팩트 생성 Job (Source -> Zip)
  # ====================================================
  package:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      # 불필요한 파일 제외하고 소스코드 압축
      - name: Create source archive
        run: |
          mkdir -p dist
          # .git 폴더, 기존 venv, 캐시 등을 제외하고 zip 생성
          zip -r dist/ai-source.zip . -x "*.git*" "venv/*" "__pycache__/*" "*.idea/*" "*.vscode/*"

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: ai-source
          path: dist/ai-source.zip
          retention-days: 1

  # ====================================================
  # 2. 배포 Job (EC2)
  # ====================================================
  deploy:
    needs: package
    runs-on: ubuntu-latest
    
    steps:
      # AWS 인증
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-northeast-2

      # 아티팩트 다운로드
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: ai-source
          path: dist

      # 1. 파일 전송 (SCP)
      - name: Copy source to EC2
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.AWS_HOST }}
          username: ${{ secrets.AWS_USERNAME }}
          key: ${{ secrets.AWS_SSH_KEY }}
          source: "dist/ai-source.zip"
          target: "/tmp/ai-deploy-${{ github.sha }}"
          # dist 폴더 껍데기를 포함해서 보냄 (나중에 경로 맞춰서 풀기 위함)

      # 2. 배포 스크립트 실행
      - name: Deploy Script on EC2
        uses: appleboy/ssh-action@v1.0.3
        env:
          GITHUB_SHA: ${{ github.sha }}
          APP_PORT: ${{ secrets.AI_APP_PORT }} # 예: 8000
        with:
          host: ${{ secrets.AWS_HOST }}
          username: ${{ secrets.AWS_USERNAME }}
          key: ${{ secrets.AWS_SSH_KEY }}
          envs: GITHUB_SHA, APP_PORT
          script: |
            #!/usr/bin/env bash
            set -e  # 에러 발생 시 즉시 종료

            # === 설정 ===
            DEPLOY_ROOT="/opt/daeng-map/ai"                        # 배포 디렉토리
            TEMP_ZIP="/tmp/ai-deploy-${GITHUB_SHA}/dist/ai-source.zip" # 업로드된 zip 경로
            VENV_PATH="${DEPLOY_ROOT}/venv"                        # 가상환경 경로

            echo "🚀 AI 서버 배포 시작... (Port: ${APP_PORT})"

            # 1. 폴더 준비 및 압축 해제
            mkdir -p ${DEPLOY_ROOT}
            
            # (선택) unzip이 없으면 설치: sudo apt install unzip -y
            if ! command -v unzip &> /dev/null; then
                echo "📦 unzip 설치 중..."
                sudo apt update && sudo apt install unzip -y
            fi

            echo "📦 소스코드 압축 해제..."
            unzip -o ${TEMP_ZIP} -d ${DEPLOY_ROOT} > /dev/null # 로그 너무 길면 > /dev/null
            rm -rf "/tmp/ai-deploy-${GITHUB_SHA}"

            # 2. 의존성 설치
            echo "📦 Python 가상환경 및 의존성 설정..."
            if [ ! -d "${VENV_PATH}" ]; then
              echo " - 가상환경 생성 중..."
              python3 -m venv ${VENV_PATH}
            fi

            source ${VENV_PATH}/bin/activate
            pip install --upgrade pip > /dev/null

            if [ -f "${DEPLOY_ROOT}/requirements.txt" ]; then
                echo " - requirements.txt 설치 중..."
                pip install -r ${DEPLOY_ROOT}/requirements.txt > /dev/null
            fi

            # 3. 기존 애플리케이션 종료
            echo "🛑 기존 프로세스 종료 (Port: ${APP_PORT})..."
            
            # lsof가 없으면 설치: sudo apt install lsof -y
            if ! command -v lsof &> /dev/null; then
                 sudo apt update && sudo apt install lsof -y
            fi

            PID=$(lsof -t -i:${APP_PORT} || true)

            if [ -n "$PID" ]; then
              echo " - Found PID: $PID. Killing..."
              kill -15 $PID
              sleep 5
              
              if kill -0 $PID 2>/dev/null; then
                echo " - Force killing PID: $PID"
                kill -9 $PID
              fi
            else
              echo " - 실행 중인 프로세스가 없습니다."
            fi

            # 4. 새 애플리케이션 실행
            echo "🔥 새 애플리케이션 실행 중..."
            cd ${DEPLOY_ROOT}

            # uvicorn 실행 (로그는 app.log에 기록)
            # --reload 옵션은 운영 환경에서는 보통 뺍니다.
            nohup uvicorn main:app --host 0.0.0.0 --port ${APP_PORT} > app.log 2>&1 &

            # 5. 기동 확인
            echo "🏥 기동 상태 확인 (5초 대기)..."
            sleep 5
            
            NEW_PID=$(lsof -t -i:${APP_PORT})

            if [ -n "$NEW_PID" ]; then
              echo "✅ 배포 성공! (PID: $NEW_PID, Port: ${APP_PORT})"
            else
              echo "❌ 배포 실패: 프로세스가 실행되지 않았습니다. 로그를 확인하세요."
              echo "=== app.log (Last 20 lines) ==="
              tail -n 20 app.log
              exit 1
            fi
```
- AI서버는 한대만 실행하는 것도 큰 비용이들기 때문에 Blue/Green 배포를 수행하도록 스케일 아웃 또는 스케일 업하기는 현실적으로 어려워 중단 배포 방식을 선택했음

#### AI CD 플로우차트


#### 파이프라인 구성

- 스크립트 첨부
 - 트리거 조건
- FE CD
- BE CD
- AI CD

<br>
<br>
<br>

## 4. 모니터링
CI/CD 파이프라인은 코드 변경부터 운영 배포까지의 소프트웨어 제공 흐름을 자동화함

이를 안정적이고 빠르게 운영하기 위해서는 단순 배포 성공/실패 이상의 상태 지표를 체계적으로 모니터링해 관찰‧분석 및 알림이 필요함

<br>
<br>

### 목적

#### 신뢰성 확보
- 성공/실패 비율 및 각 단계별 오류율을 실시간으로 감지해 빠르게 조치 가능

#### 성능 가시화
- 빌드/테스트 실행/배포 시간의 추세를 파악해 병목 포인트 개선

#### 운영 알림 체계화
- 파이프라인 오류 및 리소스 문제 발생 시 담당자에게 즉시 알림 전송

<br>
<br>

### 메트릭 종류

본 프로젝트에서는 관측 대상을 다음과 같이 구분함

#### CI/CD 메트릭

> 개발 및 배포 프로세스의 안정성 판단용 지표

- 빌드 성공/실패 여부
- 테스트 성공/실패 여부
- 빌드/테스트/배포 소요 시간
- 배포 이벤트 (언제, 무엇이, 어디에 배포됐는가)

#### 애플리케이션 런타임 메트릭

> 실제 서비스 품질과 사용자 경험 판단용 지표

- CPU, Memory, Disk I/O, Network
- HTTP 요청 수, 응답 지연(p95, p99), 에러율
- DB 커넥션 수, 쿼리 성능, 캐시 hit/miss
- 인스턴스 헬스 상태

<br>
<br>

### 모니터링 도구

#### AWS CloudWatch / GCP Cloud Logging
> 백엔드, 프론트 관련 로그는 CloudWatch, AI 관련 로그는 Cloud Logging
- CI/CD 로그 및 배포 성공/실패 배포 이벤트 기록
- 애플리케이션 로그 수집 및 검색

#### Prometheus & Grafana
> 백엔드, 프론트만 사용
- 애플리케이션 런타임 메트릭을 시계열로 수집
- 리소스 병목, 성능 저하, 장애 징후 조기 탐지

<br>

- CI/CD 메트릭을 Prometheus로 수집하지 않는 이유
  - 배포는 이벤트성 작업으로 시계열 분석 가치가 높지 않기 때문
<br>

- AI는 Prometheus 연동하지 않는 이유
  - AI는 트래픽 패턴 불규칙하고 장애 원인이 모델/외부 API/자원에 집중됨
  - Prometheus, Grafana 기반의 정밀한 런타임 메트릭 수집 대비 로그 기반 관측이 더 높은 ROI
  - AWS에 Prometheus, Grafana 구축 시 GCP의 AI 메트릭 수집하기 위해 네트워크 연계, 보안 설정, 수집 경로 관리 등의 복잡성/비용 증가
  - GCP에 AI용 별도 모니터링 인프라 구축하고 유지하는 비용이 Cloud Logging으로 얻는 인사이트보다 높음

<br>

- CI/CD 메트릭을 CloudWatch/Cloud Logging에 저장하는 이유
  - GitHub Actions에서 CI/CD 성공/실패 여부 및 로그/에러 메시지 확인 가능하지만,
  - 분리된 배포 로그를 한 곳에 모아 간편하게 로그를 검색할 수 있기 때문

<br>
<br>

### 전략

모니터링 전략은 서비스 배포 목적에 따라 v1, v2를 구분해 적용함

| 단계 | 내용 |
|------|------|
| v1 | - Prometheus / Grafana 구축보다 빠른 배포를 우선시함<br>- CI/CD 성공·실패 여부 및 빌드/테스트/배포 소요 시간은 CloudWatch/Cloud Logging 로그로만 기록함<br>- 애플리케이션은 단일 또는 소수 인스턴스 구조로 운영함 |
| v2 | - Prometheus / Grafana를 도입해 애플리케이션 런타임 메트릭을 수집·가시화함<br>- CI/CD 성공·실패 여부 및 소요 시간은 GitHub Actions 로그 및 CloudWatch/Cloud Logging으로 관리함<br>- 애플리케이션을 역할별로 분리된 인스턴스에서 운영함 |

CI/CD 메트릭스와 애플리케이션/데이터베이스 로그는 v1과 v2 모두 동일하게 CloudWatch/Cloud Logging에 기록함

#### v1

- 서비스의 가치를 검증하는 v1 단계에서는 실사용자 트래픽이 많지 않아 런타임 메트릭의 활용 가치가 낮음
- Prometheus와 Grafana, exporter 구축 비용 대비 얻을 수 있는 인사이트가 제한적
- 초기 단계에선 문제가 발생했다는 것보단 빠르게 기능을 개발하고 배포하여 사용자에게 서비스를 보여주는 것이 중요

따라서 모니터링 스택 구축 리소스를 CI/CD 안정성에 투자하기로 결정

#### v2

서비스의 가치가 인정받아 지속하기로 결정한다면 그 시점부터 각 애플리케이션별 리소스 모니터링을 통해 성능에 집중할 필요가 있음

따라서 Prometheus와 Grafana를 구축해 애플리케이션 런타임 메트릭스를 수집‧가시화할 수 있도록 함 (CloudWatch/Cloud Logging은 가시화가 Grafana에 비해 제한적임)

<br>
<br>

### 알림 체계

- CI/CD 파이프라인 상태 변화
- 런타임 로그 기반 오류
- 리소스 사용량

위 3개를 신속하게 인지하기 위해 Discord 알림 채널 활용

<br>

#### CI/CD 알림 (GitHub Actions → Discord)

CI/CD 파이프라인의 성공/실패 여부 및 실패 원인을 즉시 공유하기 위해 GitHub Actions 실행 결과를 Discord로 전송함

- 알림 대상
  - 빌드 성공
  - 빌드 실패
  - 테스트 실패
  - 배포 실패
- 알림 내용
  - Repository / Workflow / Job 이름
  - 성공 또는 실패 여부
  - 실패 시 에러 메시지 요약
  - GitHub Actions 실행 링크
- 도입 목적
  - 파이프라인 실패를 빠르게 인지해 즉각 대응
  - 멀티 레포지터리 환경에서 배포 상태를 한 채널에서 통합 확인
  - 로그 페이지 직접 탐색 없이 실패 원인 파악 가능

<br>

#### 런타임 로그 알림 (CloudWatch/Cloud Logging → Discord)

운영 중 애플리케이션 및 데이터베이스 로그에서 에러 또는 경고 수준의 로그가 발생할 경우 Discord로 알림을 전송함

- 알림 대상
	- 애플리케이션 ERROR / WARN 로그
	- 데이터베이스 오류 로그
	- 예상치 못한 예외 및 장애 징후
- 알림 흐름
	- 애플리케이션 및 DB 로그를
    - AWS 기반 서비스는 CloudWatch Logs로
    - GCP 기반 AI 서비스는 Cloud Logging으로 수집
	- 로그 저장소별로 에러/경고 패턴을 감지
    - CloudWatch Logs Metric Filter 또는 Alarm
    - Cloud Logging Log-based Metric 또는 Alert Policy
	- 알림 트리거 발생 시
    - AWS: CloudWatch Alarm → SNS 또는 Lambda
    - GCP: Alert Policy → Pub/Sub 또는 Cloud Function
	- 각 클라우드의 알림 처리 컴포넌트가 Discord Webhook을 호출
	- Discord 채널로 실시간 알림 전송
- 알림 내용
	- 발생 시각
	- 로그 레벨 (ERROR / WARN)
	- 서비스 또는 애플리케이션 이름
	- 로그 메시지 요약
- 도입 목적
  - 장애를 사용자 제보 이전에 선제적으로 인지
  - 서버에 직접 접속하지 않고도 이상 징후 확인
  - 소규모 인원에서도 운영 안정성 확보

<br>
<br>
<br>

## 5. 향후 개선 방안

### 한계점

1. 퍼블릭 서브넷에 위치한 단일 인스턴스라 보안 취약성이 높음 
-  DB나 내부 API 포트가 외부 인터넷에 노출될 위험이 크며
-  서버 한 곳이 뚫리면 데이터베이스를 포함한 모든 시스템이 탈취될 수 있음
2. 스케일 아웃 불가
- 특정 애플리케이션의 부하가 늘어나면 전체 서버 사양을 높여야 하는 스케일 업만 가능
3. 리소스 경합 및 장애 전파
- 도커를 사용한 환경이 격리되지 않은 자원을 직접적으로 공유하는 환경이기 리소스 경합 및 장애 전파 문제가 발생함
4. SPOF(단일 장애 지점) 문제
- 단일 인스턴스에서 돌아가는 환경이기 때문에 하나의 애플리케이션에서 문제가 발생하면 전체 서비스가 먹통이 되는 SPOF문제가 발생함  
5. 환경 세팅/운영 표준화가 어렵고, 서버 관리 비용이 커짐
- 인스턴스에 직접 패키지 설치/버전 관리/설정 변경을 해야하므로 관리 비용이 커지고
- 신규 인스턴스 증설이나 장애 복구 시 동일 환경 구성에 시간이 걸림

### 개선 방안

1. 서브넷 나누기
- 공개가 필요한 건 웹서버 정도로 최소화하고, FE/BE/AI는 프라이빗 서브넷,DB는 DB서브넷을 두면 외부 노출을 최소화하고 보안을 높일 수 있음
2. 다중 인스턴스
- FE/BE를 2개 이상 인스턴스로 나누면 한 서비스 배포/장애가 다른 서비스로 전파될 가능성이 줄어듬
- 다중 인스턴스를 사용하면 리소스 경합이 줄고, 서비스별 최적 스펙으로 비용/성능 조절도 가능함
- 다중 인스턴스를 통해서 SPOF도 방지할 수 있음
3. 도커 도입
- “개발과 운영의 실행 환경"을 컨테이너 이미지로 고정하면 버전 불일치/서버별 편차를 줄이고 환경 일관성을 높일 수 있음
- 배포도 이미지 교체로 단순화되고, 의존성 설치 시간을 줄일 수 있음 
- 더 간편하게 배포할 수 있고 환경의 일관성을 유지할 수 있어 DevOps 개발자의 부담을 줄일 수 있음