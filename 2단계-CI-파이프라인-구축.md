<h2>들어가야 할 내용</h2>
<ul>
<li>
<p>평가내용 : 코드 통합 과정에서 발생하는 문제(예: 빌드 실패, 의존성 충돌, 기능 병합 오류 등)를 자동화된 CI로 해결</p>
</li>
<li>
<p>팀은 왜 이 시점에 CI 도구 도입이 필요하며, 자동화된 빌드 및 테스트를 통해 어떤 효과를 기대하는지 명확히 설명해</p>
<ul>
<li>EX) 배포 빈도가 증가하거나 통합 단계에서 발생하는 버그가 늦게 발견되는 문제 해결위한 필요성 강조</li>
</ul>
</li>
<li>
<p>설계 과제</p>
<ul>
<li><strong>CI 도구 선택 및 필요성</strong>
<ul>
<li>적절한 <strong>CI 도구/플랫폼</strong>(예: Jenkins, GitLab CI 등)을 선택하고, 선택 이유 및 CI 도입의 필요성을 서술</li>
<li>도입 배경(필요성)</li>
</ul>
</li>
<li><strong>CI 파이프라인 설계</strong>
<ul>
<li>CI 파이프라인의 단계 구체화
<ul>
<li>EX) <strong>빌드 단계</strong> – 코드 컴파일 및 패키징, <strong>테스트 단계</strong> – 단위/통합 테스트 실행, <strong>정적 분석 단계</strong> – Lint, Code Quality 검사, <strong>산출물 저장</strong> – 빌드 결과물을 아티팩트 저장소에 보관</li>
</ul>
</li>
</ul>
</li>
<li>파이프라인 구성 명세
<ul>
<li>설계한 CI 파이프라인의 구현 세부사항을 명세
<ul>
<li>EX) CI 설정 파일(예: Jenkinsfile, .gitlab-ci.yml 등)의 주요 구조와 각 단계별 사용 도구/스크립트, 테스트 커버리지 목표, 빌드 성공 조건 등을 기술</li>
<li>CI 결과 활용 방안(예: 빌드 배지 표시, 실패 시 알림 방법)도 포함</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>제출 항목</p>
<ul>
<li>CI 파이프라인 다이어그램 : CI 도구가 빌드, 테스트, 산출물 저장까지의 흐름을 순서도로 표현</li>
<li>CI 설계 문서 : 선택한 CI 도구와 파이프라인의 세부 단계를 서술
<ul>
<li>도구 선택이유, CI 도입 효과, 단계 별 작업 내용, 사용 기술 및 입/출력 정보등</li>
</ul>
</li>
<li>설정 및 스크립트 명세: CI 파이프라인 설정 파일 또는 스크립트의 주요 부분을 발췌하여, 각 구성 요소의 역할과 핵심 설정
<ul>
<li>EX) 테스트 성공/실패 기준, 산출물 보관 경로</li>
</ul>
</li>
<li>추가자료(선택)</li>
</ul>
<hr>
</li>
</ul>
<h2>1. 도입 배경</h2>
<ul>
<li>현재 상황 → 문제 상황 서술 → 한계 서술 → CI의 필요성 언급</li>
</ul>
<h3>현재 상황</h3>
<ul>
<li>프론트엔드(React), 백엔드(Spring), AI 서버(FastAPI)로 구성
<ul>
<li>프론트엔드, 백엔드는 같은 AWS EC2에 존재</li>
<li>AI서버는 GCP Cloud GPU에 존재</li>
</ul>
</li>
<li>프론트엔드, 백엔드, AI서버 독립적인 레포로 관리</li>
<li>각자 작업한 코드는 Dev 브랜치 PR을 통해 Merge가되고 배포 주기마다 곧 바로 DevOps 팀원들이 Dev브랜치와 Main 브랜치</li>
<li><strong>기존에 실행하던 서버 프로세스 종료 후 배포 스크립트를 실행하는 순서</strong>
<ul>
<li><strong>배포 스크립트에서 빌드 및 실행이 이뤄짐</strong></li>
</ul>
</li>
</ul>
<h3>수동 배포 방식의 문제점</h3>
<ol>
<li>코드 통합 시 검증 단계의 부재로 인한 비효율적인 배포 구조
<ul>
<li>각자의 개발 환경에선 잘 동작하지만, 서버 환경과의 불일치로 런타임 에러가 자주 발생함</li>
<li>테스트 자동화 단계가 없어, 배포 후에야 API 응답 실패, 프론트 렌더링 오류등을 파악하고 이로 인해 사후 대응 위주로 리스크를 대비함</li>
</ul>
</li>
<li>코드 품질 관리 부재
<ul>
<li>독립 레포를 사용하는 구조에서 코드 품질을 지키기 위한 방식과 규칙이 규정되지 않았음</li>
<li>코드 컨벤션 및 정적 분석을 강제할 수 있는 시스템정 장치가 없음</li>
<li>중복 코드, 잠재적으로 버그가 포함된 코드가 검증없이 병합되어 서비스가 커진다면 유지보수 비용이 커질것으로 예상됨</li>
<li>서로 다른 코드 스타일로 작성된 코드들이 통합되면, 가독성 저하 및 생산성 저하 이슈가 발생</li>
</ul>
</li>
<li>반복적인 수동적인 작업으로 인한 휴먼 에러 및 보안 위험
<ul>
<li>개발자가 직접 SSH로 인스턴스에 접속해 명령어를 입력하는 과정에서 오타나 경로 설정 오류 등 인적 실수가 발생함</li>
<li>여러 레포지토리의 최신 코드를 수동으로 pull 하는 과정에서 브랜치 누락이나 동기화 오류가 발생함</li>
<li>모든 개발자가 배포를 위해 운영 서버의 접근 권한을 공유해야하기 때문에 보안관리 포인트가 늘어남</li>
</ul>
</li>
</ol>
<h3>수동 배포 방식의 한계</h3>
<ol>
<li>빌드 Artifact 버전관리의 어려움
<ul>
<li>서버 내에서 직접 빌드하고 실행하기 때문에 특정 시점에 배포된 실행 파일이 EC2에 별도로 보관됨</li>
<li>명확한 버전 관리 기록이 없어 빌드 결과의 기록을 관리하기 어려움</li>
</ul>
</li>
<li>배포 성공/실패 추적의 어려움
<ul>
<li>배포의 성공/ 실패여부를 개발자의 어떤 커밋이 반영되었고 어떤 과정에서 오류가 났는지 확인하기 어려움</li>
<li>장애 발생 시 원인이 된 코드를 git log를 대조해야해 트러블 슈팅에 많은 시간을 소요해야함</li>
</ul>
</li>
<li>배포시 불안정성 증가
<ul>
<li>코드가 Merge 된 후 서버에 배포되기 전까지 검증이 이루어지지 않기 때문에 배포과정에서 DevOps의 심리적 압박감과 운영 불안정성이 증가함</li>
</ul>
</li>
</ol>
<h3>CI의 필요성</h3>
<ol>
<li>코드 통합 및 검증 자동화
<ul>
<li>Main/Dev 브랜치에 코드가 Merge(push)되는 즉시 빌드와 테스트 수행해여, 코드 통합 과정에서 발생하는 충돌 버그를 실시간으로 탐지하고 확인할 수 있음</li>
<li>빌드 가능한 상태를 상시 유지하여 배포 주기와 상관없는 코드의 안정성을 보장할 수 있음</li>
</ul>
</li>
<li>신뢰할 수 있는 배포 단위 생성
<ul>
<li>CI 서버의 격리된 환경을 통해서 표준화된 빌드 산출물을 생성하고 이를 관리함으로써, 운영환경에 미치는 부작용을 최소화할 수 있음</li>
<li>빌드 결과물을 중앙에서 관리함으로써, 운영 환경에 미치는 부작용을 줄이고 문제 발생 시 즉각적인 대응이 가능함</li>
</ul>
</li>
<li>효율적인 장애 대응
<ul>
<li>코드 품질 이슈나 런타임 에러등을 개발 단계에서 파악하고 피드백할 수 있어 수정 비용을 효율적으로 절감할 수 있음</li>
<li>DevOps 팀원이 수동으로 확인하던 작업을 자동화함으로써 설계의 생산성을 높이고 유지보수성이 향상됨</li>
</ul>
</li>
<li>협업 프로세스 상향
<ul>
<li>독립된 레포지트로들이 하나로 통합되는 규칙을 CI를 통해서 정의하여 팀, 전체의 개발 및 배포 품질을 향상시킬 수 있음</li>
</ul>
</li>
<li>효율적 자원 사용
<ul>
<li>운영중인 클라우드 자원(EC2, Compute Engine)이 아닌 CI서버에서 빌드를 수행함으로써, 빌드 시 발생하는 리소스 점유로인해 MySQL, Redis등의 프로세스가 중단되거나 성능이 저하되는 문제를 원천 차단할 수 있음</li>
</ul>
</li>
</ol>
<h2>2. CI 도구 비교 및 선택</h2>
<ul>
<li>
<p>GItHub Actions, GitLab CI, Jenkins 비교</p>
</li>
<li>
<p>적합한 선택  및 이유 서술</p>
<ul>
<li>상황 - 운영 편의성 측면</li>
<li>CI의 목적 - 지속 가능한 품질 관리와 협업 자동화의 정착 언급</li>
<li>선택 및 이유 근거</li>
</ul>

항목 | 설명
-- | --
즉시 활용 가능 | GitHub 저장소에 .github/workflows/ 디렉토리만 추가하면 별도 설정 없이 바로 CI 파이프라인 구성 가능
외부 의존성 없음 | Jenkins, GitLab CI처럼 별도 서버나 러너 설치가 필요 없어 초기 진입 비용이 낮음
표준 이벤트 지원 | push, pull_request, release 등 GitHub 중심의 워크플로와 유기적으로 동작
보안성 확보 (Secrets 관리) | GitHub Secrets를 통해 SSH 키, AWS 인증 정보 등을 안전하게 암호화하여 관리 가능
확장성 | Docker 빌드, AWS S3/ECS 배포, Slack/Discord 알림 등 다양한 액션으로 확장 가능
유지보수 용이성 | 워크플로 설정이 코드(YAML)로 관리되므로 Git 기반 협업, 리뷰, 버전 추적이 쉬움


</li>
</ul>
<h2>CI Tool 비교</h2>
<h3>GitHub Actions</h3>
<ul>
<li>GitHub에서 제공하는 CI/CD 툴로 GitHub와 연동해서 CI/CD를 하나의 플랫폼에서 관리할 수 있어 개발 편의성이 높은 CI Tool</li>
</ul>
<ol>
<li>YAML파일을 통해 간결하고 직관적인 설정이 가능해  GitHub환경에서 즉시 CI/CD파이프라인 구축 할 수 있음</li>
<li>다양한 액션을 제공하는 마켓플레이스를 이용해서 복잡한 빌드 및 배포 과정을 빠르고 쉽게 구성할 수 있으며, 재사용성이 높아 개발 효율성이 높음</li>
<li>클라우드 네이티브 환경을 적극적으로 지원해줌
<ul>
<li>컨테이너 기반 빌드환경제공해주며, Kubernetes 배포와의 연동이 가능해 클라우드 환경에서의 개발과 배포를 더 효율적으로 만들어줌</li>
</ul>
</li>
<li>적합한 사용 환경
<ul>
<li>Github를 사용하는 프로젝트</li>
<li>빠르고 간편하게 CI/CD를 구축하고 싶은 경우</li>
<li>다양한 액션을 활용해 복잡한 빌드 단계를 구성하고 싶은 경우</li>
<li>클라우드 네이티브 환경에서 확장성을 고려하는 경우</li>
</ul>
</li>
</ol>
<h3>GitLab CI</h3>
<ul>
<li>GItLab에 내장된 CI Toolf로 강력한 통합 기능을 제공해줌</li>
</ul>
<ol>
<li>GItLab 플랫폼과 완벽한 통합을 제공
<ul>
<li>코드 저장소, 이슈 관리, CI/CD 기능을 단일 플랫폼 내에서 통합 관리 할 수 있어 개발 워크플로우를 간소화하고 일관된 경험을 제공해줌</li>
</ul>
</li>
<li>YAML파일을 사용한 간결하고 직관적인 설정이 가능해 CI/CD 파이프라인 구축이 쉬움
<ul>
<li>파이프라인 시각화 기능을 제공하고 파이프라인을 시각적으로 표현하고 관리할 수 있음</li>
</ul>
</li>
<li>컨테이너 기반 빌드를 효과적으로 지원
<ul>
<li>GitLab Runner를 통해 컨테이너 환경에서 빌드를 수행할 수 있음</li>
<li>Docker 이미지 빌드 및 배포와도 연동기능 제공</li>
</ul>
</li>
<li>적한합 사용 환경
<ul>
<li>GitLab을 사용하는 프로젝트</li>
<li>코드 저장소부터 CI/CD까지 통합된 개발 환경을 원하는 경우</li>
<li>컨테이너 기반 빌드 및 배포 환경을 구축하고 싶은 경우</li>
<li>복잡한 파이프라인을 시각적으로 관리하고싶은 경우</li>
</ul>
</li>
</ol>
<h3>Jenkins</h3>
<ul>
<li>깊은 역사와 많은 사용자를 통한 깊은 커뮤니티를 가진 강력한 오픈 소스 CI/CD 툴</li>
</ul>
<ol>
<li>높은 유연성과 확장성을 제공해 다양한 환경에서 적용될 수 있음
<ul>
<li>다양한 종류의 플러그인을 통해 사용자는 CI/CD 워크플로우를 커스텀해서 구축할 수 있으며 많은 기술 스택과 플랫폼을 지원함</li>
</ul>
</li>
<li>광범위한 커뮤니티와 방대한 지식 베이스
<ul>
<li>오랜시간 운영되어 풍부한 자료와 경험을 공유하는 활발한 커뮤니티가 형성되어 있어 사용하는데 필요한 정보를 쉽게 얻을 수 있음</li>
</ul>
</li>
<li>자체 서버 구축 가능
<ul>
<li>자체 서버에 직접 설치하여 운영하므로, 보안 정책이 까다로운 사내 망 내부에 구축하거나 특정 하드웨어 자원을 직접 제어해야 하는 환경에 유리함</li>
</ul>
</li>
</ol>
<h3>Jenkins의 한계</h3>
<ol>
<li>높은 운영 및 유지보수 비용
<ul>
<li>항상 켜져 있는' 마스터 서버가 필요합니다. 클라우드의 핵심인 '필요할 때만 쓰고 끄는' 클라우드 네이티브한 방식과는 거리가 있음</li>
</ul>
</li>
<li>컨테이너 기반 빌드, Kubernetes 연동 등 클라우드 네이티브 환경에 대한 지원이 상대적으로 부족함
<ul>
<li>최신 클라우드 환경에 맞춰 빌드 시에만 자원을 할당하는 방식의 설정이 SaaS형 툴에 비해 복잡하고 수동적임</li>
</ul>
</li>
</ol>
<h2>적합한 CI Tool 선정</h2>
<p>이에 Jenkins는 제외했다. GitLab CI와 GitHub Actions는 비슷하지만, 댕동여지도 프로젝트는 GitHub 레포로 코드를 관리하기 때문에 최종적으로 GitHub Actions를 선택했다.</p>
<h3>선정한 CI Tool</h3>
<ul>
<li>최소한의 운영 공수로 최대의 품질 관리효과를 얻기 위해서 GitHub Actions를 사용하기로함</li>
<li>작성중</li>
</ul>
<h2>3. 레포지터리별 CI 파이프라인 설계 및 명세</h2>
<p>빌드 결과물을 무료로 저장할 수 있는 아티팩트 사용</p>
<p>최대 90일까지 GitHub에 아티팩트를 저장할 수 있다는 기간 제한이 있지만, 대부분의 경우 CI 이후에 곧 바로 배포가 이뤄지므로 문제 X</p>
<p>main, dev 브랜치로 새로운 PR이 생성되면 CI 자동 실행 및 Discord 알림</p>
<p>만약 CI에 실패하면 해당 PR은 merge가 막히도록 설정 → 문제가 있는 코드가 main 브랜치로 통합될 가능성 완전 배제</p>
<p>로컬에서 코드 수정 후, 새로 PR을 생성해야만 함</p>
<h3>브랜치 전략</h3>
<ul>
<li>main 브랜치
<ul>
<li>곧 바로 push 불가, 반드시 PR merge로만 가능</li>
<li>main 브랜치로의 PR은 오로지 dev 브랜치로부터만 가능</li>
<li>CI 통과 필수</li>
<li>PR은 2명 이상에게 approve 받으면 merge 가능</li>
</ul>
</li>
<li>dev 브랜치
<ul>
<li>곧 바로 push 불가, 반드시 PR merge로만 가능</li>
<li>CI 통과 필수</li>
</ul>
</li>
<li>그 외 프론트엔드, 백엔드 담당자의 주관에 따름</li>
</ul>
<h3>프론트엔드 레포지터리</h3>
<ol>
<li>트리거 발생
<ol>
<li>main, dev 브랜치로 PR 생성</li>
</ol>
</li>
<li>소스 체크아웃
<ol>
<li>소스 최신화</li>
</ol>
</li>
<li>실행 환경 세팅</li>
<li>의존성 설치</li>
<li>정적 분석 및 스타일 체크</li>
<li>테스트</li>
<li>빌드</li>
<li>아티팩트 업로드</li>
</ol>
<ul>
<li>
<p>스크립트</p>
<pre><code class="language-bash">name: CI

on:
  pull_request:
    branches: [&quot;main&quot;, &quot;dev&quot;]

permissions:
  contents: rea
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: &quot;20&quot;
          cache: npm

      - name: Install
        run: npm ci

      # ✅ Lint
      - name: Lint
        run: npm run lint

      # ✅ Test
      - name: Test
        run: npm test

      # ✅ Build
      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build
          path: |
            dist
            build
          if-no-files-found: warn
          retention-days: 90
</code></pre>
</li>
</ul>
<h3>백엔드 레포지터리</h3>
<ol>
<li>트리거 발생
<ol>
<li>main, dev 브랜치로 PR 생성</li>
</ol>
</li>
<li>소스 체크아웃
<ol>
<li>소스 최신화</li>
</ol>
</li>
<li>실행 환경 세팅</li>
<li>의존성 설치</li>
<li>정적 분석 및 스타일 체크</li>
<li>테스트</li>
<li>빌드</li>
<li>아티팩트 업로드</li>
</ol>
<ul>
<li>
<p>스크립트</p>
<pre><code class="language-bash">name: CI

on:
  pull_request:
    branches: [&quot;main&quot;, &quot;develop&quot;]

permissions:
  contents: read

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: &quot;21&quot;
          cache: gradle

      - name: Grant gradlew
        run: chmod +x gradlew

      # ✅ Lint/Static checks
      - name: Lint (gradle check)
        run: ./gradlew check --no-daemon

      # ✅ Test
      - name: Test
        run: ./gradlew test --no-daemon

      # ✅ Build
      - name: Build bootJar
        run: ./gradlew clean bootJar --no-daemon

      - name: Upload artifact (jar)
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar
          path: build/libs/*.jar
          if-no-files-found: error
          retention-days: 90
</code></pre>
</li>
</ul>
<h3>AI 레포지터리</h3>
<ol>
<li>트리거 발생
<ol>
<li>main, dev 브랜치로 PR 생성</li>
</ol>
</li>
<li>소스 체크아웃
<ol>
<li>소스 최신화</li>
</ol>
</li>
<li>실행 환경 세팅</li>
<li>의존성 설치</li>
<li>정적 분석 및 스타일 체크</li>
<li>빌드</li>
<li>아티팩트 업로드</li>
</ol>
<ul>
<li>스크립트</li>
</ul>
<pre><code class="language-bash">name: CI

on:
  pull_request:
    branches: [&quot;main&quot;, &quot;develop&quot;]
  push:
    branches: [&quot;main&quot;, &quot;develop&quot;]
  workflow_dispatch: {}

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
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
          python-version: &quot;3.11&quot;
          cache: pip

      - name: Install deps (dev)
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          if [ -f requirements-dev.txt ]; then pip install -r requirements-dev.txt; fi

          pip install ruff build

      # ✅ Lint
      - name: Lint (ruff)
        run: |
          ruff check .

      # ✅ Build (배포 산출물 생성)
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
          retention-days: 90
</code></pre>
<h2>4. 결론 및 향후 계획</h2>
<h3>결론</h3>
<ul>
<li>수동 빅뱅 배포 환경에서는 DevOps 담당자의 실수뿐만 아니라, 빌드되지 않는 코드나 테스트를 통과하지 못한 코드가 서버에 반영될때 리스크가 너무 크다는 문제가 있다. 이를 방지 하기위해서 코드 병합전 자동 빌드 및 테스트 과정을 거치도록 설계하는 CI과정을 추가했음
<ul>
<li>main,dev 브랜치로 Merge 되기 전 문법 오류나 로직 결함을 조기에 발견할 수 있어 ‘배포 중단’ 상태를 사전에 방지하는 효과를 얻음</li>
<li>일괄적으로 코드의 품질을 관리할 수 있는 효과를 얻음</li>
</ul>
</li>
</ul>
<h3>한계</h3>
<ul>
<li>CI도입을 통해서 배포 중산 상태를 사전에 방지하고, 수동 배포의 성공률을 높일 수 있었지만, 아래와 같은 리스크가 있었음
<ul>
<li>CD 미도입 : 빌드된 결과물을 서버에 배포하는 과정은 여전히 수동 배포를 해야하므로 휴먼 에러의 가능성을 배제하지 못함</li>
<li>다운 타임 발생 : 여전히 단일 인스턴스에 새로운 artifacts(build 파일)을 교체하는 방식이므로, 배포 시마다 약 10~20분의 다운타임이 발생하고 이로 인한 사용성 저하가 예상됨</li>
<li>롤백 전략 부족 : 배포 후 에러 발생 시, 이전 버전으로 되돌릴 수 있는 자동화된 기능이 없어 수동 복구에 상당한 시간 소요됨</li>
<li>관리 부하 가중 : 독립적인 레포지토리 4개를 관리해야하므로, 버전 동기화 및 형상 관리에대한 DevOps 담당자의 부담이 큼</li>
</ul>
</li>
</ul>
<h3>향후 계획</h3>
<ul>
<li>
<p>현재 수동 배포 체계를 벗어나 클라우드 네이티브 환경으로 나아가기 위한 방안을 동비할 예정</p>
<ol>
<li>CD 완전 자동화 : GitHub Actions를 활용하여 CI 완료 후 배포까지 자동화함으로써, 담당자의 개입을 최소화하고 안정성을 높일 예정</li>
<li>무중단 배포 및 가용성 확보 : 다중 EC2도입을 통해 Blue/Green 배포 전략을 사용해 다운타임 없는 서비스를 구현하고, 특정 서버 장애 시에도 서비스가 유지되는 고가용성 아키텍쳐로 전환할예정</li>
<li>CI 프로세스 보완 및 강화:
<ul>
<li>현재 실행 파일(artifacts) 배포 방식에서 컨테이너를 사용하는 Docker 이미지 기반 배포로 전환하여 로컬-운영 환경 간의 완벽한 일치성을 확보할예정</li>
<li>AWS Secret Manager, Parameter 와 같은 중앙집중형 관리 서비스를 이용해 보안성을 높이고 관리의 효율성을 높일 예정</li>
</ul>
</li>
</ol>
</li>
<li>
<p>결론</p>
<ul>
<li>CI를 왜 사용했고 사용해서 어떤 효과를 얻었다를 서술</li>
<li>한계점 서술
<ul>
<li>CD 미도입, 다운타입 존재, 롤백전략, 개별 레포 관리 부담 등</li>
</ul>
</li>
</ul>
</li>
<li>
<p>향후 계획(향후 개선 방향)</p>
<ul>
<li>다음으로 어떤 단계로 나아갈지 서술하기 (CD)</li>
<li>CI를 어떻게 보완할지 서술</li>
</ul>
</li>
</ul>
<!-- notionvc: 4962370e-faf3-4d6f-a8d2-5f588f320239 -->