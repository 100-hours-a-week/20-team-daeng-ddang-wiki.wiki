# **1. 도입 배경 및 필요성**

## **1.1. 프로젝트 현황**

- 서비스 지표

| 종류 | 값 | 비고 |
| --- | --- | --- |
| MAU | 2,000만 |  |
| DAU | 400만 | Stickiness 20% |
| 피크 동시 접속(CCU) | 4만 | DAU의 1%를 보수적 피크로 가정 |
| 피크 RPS | 2,000 | CCU 4만 x 0.05 RPS (평균 20초에 1회 요청) |
- 댕동여지도는 GPS 기반으로 지도위에서 산책경로를 따라 실시간으로 사용자들과 함께 땅따먹기를 주요기능으로 제공함
    - 실시간 점령/경쟁 구조라 일시적인 지연도 공정성·몰입감 훼손으로 이어짐
    - 높은 안정성과 확장성이 사용자 경험에 중요함
- 바이럴 이후 사용자군 확장
    - 바이럴 트리거
        - 전 세계적으로 인기 있는 K-pop 가수가 인스타그램에 댕동여지도를 사용하는 영상 공유
        - 포켓몬고처럼 확산
        - 댕동여지도로 산책하는 과정을 올리는 릴스/쇼츠/틱톡 유행
    - 반려견 유무와 관계없이 “산책 기록/경로/영역 점유” 목적 사용자 유입
        - 상시 트래픽과 피크 트래픽 동시 증가
        
        > 반려견 산책에 대한 동기를 제공하는 서비스 목적에 어긋나지만, 이런 사용자들을 차단하는 대신 이들에게 광고를 노출하며 얻는 이익으로 유기견, 투견 차단 등의 강아지 행복을 위한 기부를 하는 것이 궁극적인 서비스의 비전이라고 판단해 반려견 없는 사용자를 허용함
        > 
- 인프라 확장 결과
    - 기존(초기)

| 종류 | 기본 (Desired) | ASG 최대 | 인스턴스당 컨테이너 |
| --- | --- | --- | --- |
| 웹 서버 | 1대 | 1대 | 2개 |
| WAS | 1대 | 2대 | 1개 |
- 현재 (성장 후)

| 종류 | 기본 (Desired) | ASG 최대 | 인스턴스당 컨테이너 |
| --- | --- | --- | --- |
| 웹 서버 | 6대 | 12대 | 1개 |
| WAS | 8대 | 16대 | 1개 |
- 컨테이너 개수 급증

<br>

## **1.2. 기존 Docker 배포 방식의 한계**

- Self-Healing 기능의 부족
    - 인스턴스 단위의 확장 방식
        - 인스턴스 내부 컨테이너 장애를 감지하기 어려움
        - 장애가 발생한 컨테이너로 계속 트래픽을 전달함
    - 컨테이너가 종료되거나 먹통이 돼도 즉시 감지 및 자동 복구가 일관되지 않음
    - 장애 발견이 로그, 사용자 제보, 수동 점검에 의존
    - 실시간 서비스인 댕동여지도의 땅따먹기 기능 특성상, 특정 노드에 접속한 사용자의 데이터 동기화가 끊기면 사용자 서비스 이탈로 이어질 수 있음
- 불규칙 트래픽 즉각 대응의 어려움
    - 새 인스턴스를 생성해 트래픽을 수용하기 까지 최소 3~5분이 걸리고 이에 따라대기 시간이 증가함
    - 유명인 홍보, 오늘의 서비스 등록과 과 같은 예기치 못한 현상 발생 시, 확장속도가 트래픽 증가 속도를 못 따라가 서비스 지연 및 서비스 장애 발생이 반복될 위험이 큼
- 인프라 자원 최적화의 어려움
    - 인스턴스 규격에 맞춰 컨테이너를 배치하고 있으나, 각 컨테이너의 실제 리소스 사용량에 따라 유연한 배치가 불가능함
    - 특정 인스턴스는 자원이 남고 특정 인스턴스는 과부하가 걸리는 자원 불균형 상태가 빈번하게 나타남
    - 트래픽을 버티기 위해서 불필요하게 많은 인스턴스를 유지하면 인프라 운영 비용이 비효율적으로 증가할 수 있음
- 서비스 디스커버리 및 내부 통신 관리의 복잡함
    - 인스턴스가 수시로 늘고 줄어들면서 IP가 계속 바뀜
        - 서비스 간 호출 대상을 정적으로 고정하기 어려우며 지속적인 갱신이 필요함
    - 컨테이너가 어느 인스턴스에 배치될지 매번 달라져, 로드밸런서 규칙/포트 매핑/보안그룹·방화벽 정책을 함께 관리해야함
        - 노드가 늘수록 관리 포인트가 급증함
    - 인스턴스 교체 시점에 엔드포인트 반영이 지연되면 일부 트래픽이 유효하지 않은 대상으로 전달되거나 특정 노드로 쏠림 현상이 발생할 수 있음
    - 통신 정책(타임아웃/재시도)과 헬스체크 기준을 일관되게 적용하기 어려워 장애 시 원인 파악이 늦어지고, 장애 전파 범위가 커질 위험이 있음

<br>

## **1.3. 서비스 특성에 따른 요구사항**

- 댕동여지도는 실시간성 + 트래픽 변동성 + 위치 기반 특성을 가짐
- 서비스의 규모가 커짐에 따라 아래와 같은 요구사항도 필요해짐
- 유연한 트래픽 대응(유연한 확장성)
    - 출퇴근·점심·저녁 시간대처럼 특정 시간에 산책 데이터/이벤트가 집중됨
    - 예기치 못한 유입(오늘의 서비스/SNS 확산)에도 초 단위로 처리량을 확장할 수 있어야 함
- 연결 안정성(무중단 실시간 운영)
    - WebSocket 기반 실시간 서비스는 연결 끊김이 곧 UX 훼손으로 직결됨
    - 배포/확장/장애 상황에서도 세션 유지 또는 유실 최소화, 무중단 운영이 보장되어야 함
- Self-Healing(자동 복구) 및 장애 격리
    - 일부 노드/컨테이너 장애가 전체 서비스 장애로 번지지 않게 해야 함
    - 장애 감지 → 재기동/재배치가 자동으로 수행되고, 문제 구간을 빠르게 격리할 수 있어야 함
- 배포 안정성(롤링 업데이트/빠른 롤백)
    - 실시간 서비스는 배포 실패 시 영향이 즉각적으로 확산됨
    - 배포 시 트래픽을 단계적으로 전환하고, 이상 징후 시 즉시 롤백할 수 있어야 함
    - 배포 중에도 “정상 사용자”가 영향을 최소로 받는 구조가 필요함
- 낮은 지연시간과 일관된 사용자 경험(실시간 동기화 품질)
    - 땅따먹기 특성상 이벤트 반영이 늦으면 공정성/몰입감이 무너짐
    - “지연, 타임아웃, 이벤트 누락”이 최소화되도록 지연시간 SLO(목표 수준)를 만족해야 함
- 자원 효율 및 비용 최적화(컨테이너 단위 운영 최적화)
    - 인스턴스 단위 확장만으로는 과잉 자원 유지가 발생하기 쉬움
    - 트래픽/기능별로 필요한 만큼만 컨테이너 단위로 밀집 배치 및 자원 제한이 가능해야 함
- 운영 자동화와 표준 운영 체계
    - 노드 수 증가에 따라 운영 리소스가 선형으로 늘어나지 않도록
    - 설정/배포/복구/확장을 표준화해 휴먼 에러를 줄이고 반복 가능해야 함
- 관측 가능성(모니터링/로그/알림) 강화
    - 실시간 서비스는 장애 원인 파악이 늦을수록 이탈이 커짐
    - 지연시간, 에러율, 연결 수, 이벤트 처리량 등 핵심 지표를 기반으로 빠른 탐지·분석·대응이 가능해야 함

<br>

## **1.4. Kubeadm 기반 Kubernetes 클러스터 구축 시 기대효과**

### 운영 효율성 향상

- 수동 점검 및 재기동을 줄이고, 원하는 상태(Desired State)를 기준으로 자동 운영
    - 파드 비정상(OOM, CrashLoop, Readiness Fail) 자동 재시작 및 교체
    - 배포/확장/복구 절차를 스크립트가 아니라 “선언형 리소스(Deployment/Service/Ingress)”로 표준화

### 비즈니스 연속성 확보

- 서버나 컨테이너 일부의 장애가 전체 장애로 번지지 않도록 분산 배치와 자동 복구 제공
- 특정 노드 장애 시 다른 노드로 자동 배치
- Readiness 실패 파드 자동 트래픽 제외로 “먹통인데 계속 받는 상황” 제거
    - Readiness를 통과한 Pod만 트래픽을 받게함
- Kubernets는 Rolling 배포를 기본 지원, 실패 시 즉시 Rollback이 가능함

### 서비스 디스커버리 및 내부 통신 표준화

- Service(DNS 이름)로 IP가 바뀌어도 호출은 service-name으로 고정
- Pod가 늘고 줄어도 로드밸런싱 목록에 자동으로 적용됨

### 탄력 확장 정교화

- HPA로 초~분 단위 Pod확장이 가능해 ASG보다 훨씬 빠르게 트래픽에 대응 가능
- 스케줄 스케일링으로 비용 최적화

### 자원 효율 및 공수, 비용 최적화

- Pod별로 requests/limits 설정과 bin packing으로 자원 밀집 운영이 가능함
- 자동으로 관리가 되기 때문에 사람의 공수가 줄어듬

### 관측성 강화

- kubernetes의 리소스에는 기본적으로 다양한 메타데이터가 따라옴
- 서비스 단위로 관측이 가능해짐
    - 서버 중심의 관측이 아닌 서비스 중심의 관측이 가능
- 로그/메트릭 수집을 표준화할 수 있음
    - 노드마다 로그 수집기/ 메트릭 에이전트 설치 작업을 DaemonSet으로 한 번 정의할 수 있음
- 클러스터 자체 상태를 관측할 수 있으며, 아래와 같은 지표들을 기본 지표로 확인할 수 있음
    - Pod 재시작 횟수, CrashLoopBackOff
    - Pending(스케줄링 실패), OOMKilled
    - 노드 압박(MemoryPressure/DiskPressure)
    - HPA 스케일링 이벤트
    - readiness 실패, liveness 실패
- 문제 발생 시 노드/자원 배포 문제를 빠르게 확인할 수 있음

<br>
<br>
<br>

# **2. 클러스터 아키텍처 설계**

```mermaid
flowchart TB
  %% ====== Clients & DNS ======
  U[User Mobile/Web] --> DNS[Route 53]

  %% ====== AWS VPC ======
  subgraph AWS [AWS VPC]
    direction TB

    subgraph PUB [Public Subnet]
      LB[Public Load Balancer]
    end

    subgraph PRIV_APP [Private Subnet - App]
      INGRESS[Ingress Controller]
      
      subgraph K8S [Kubernetes Cluster]
        direction TB
        WS_SVC[Service: WS - Next.js]
        WAS_SVC[Service: WAS - Spring Boot]
        OBS[Monitoring/Logging]
      end
    end

    subgraph PRIV_DATA [Private Subnet - Data]
      RDS[(Amazon RDS PostgreSQL)]
      REDIS[(ElastiCache Redis)]
    end

    NAT[NAT Gateway]:::net
  end

  %% ====== GCP AI ======
  subgraph GCP [GCP]
    AI[GPU VM / AI Service - FastAPI]
  end

  %% ====== Storage ======
  S3[(Amazon S3)]:::data

  %% ====== Flow Connections ======
  DNS --> LB
  LB --> INGRESS
  INGRESS --> WS_SVC
  INGRESS --> WAS_SVC
  
  WAS_SVC -->|SQL| RDS
  WAS_SVC -->|Cache/Token| REDIS
  WAS_SVC -->|HTTPS / mTLS| AI
  
  WAS_SVC -->|Presigned URL| S3
  AI -->|GET| S3

  %% ====== Styling ======
  classDef net fill:#eef,stroke:#66f,stroke-width:1px;
  classDef data fill:#efe,stroke:#3a3,stroke-width:1px;
```

<br>

## **2.1. 클러스터 노드 구성**

- kubeadm을 도입하면서 기존 인프라는 아래와 같은 변화를 갖게됨

| **노드** | **수량** | **역할** | **근거** |
| --- | --- | --- | --- |
| **Master Node** (Control Plane) | **1** | 클러스터 상태 관리, API 서버, 스케줄러, etcd 실행 | 클러스터 관리를 위한 중앙 제어판 역할을 수행하며, 초기 구축 비용을 절감하고 구조를 단순화하여 관리 효율성을 높임. |
| **Worker Node** (Data Plane) | **3** | 애플리케이션(Pod) 실행, 실제 서비스 트래픽 수용 | 최소 3대의 노드를 확보함으로써 특정 노드 장애 시에도 워크로드를 다른 노드로 재배치(Scheduling)하여 서비스 가용성을 유지함. |
- 워커 노드 가용성 확보
    - 워커 노드를 3대로 구성하면 쿠버네티스의 스케줄링 알고리즘이 Pod를 여러 노드에 분산 배치함
    - 특정 노드가 다운되었을 때 다른 2대의 노드가 즉시 부하를 나누어 가질 수 있는 최소한의 가용성(High Availability)을 보장하는 구조
- 서비스 디스커버리 및 부하 분산
    - 1대의 마스터가 제어하는 환경에서도 3대의 워커 노드는 서로 통신하며 `Service(ClusterIP)`를 통해 내부 로드 밸런싱을 수행함
    - 내부서비스 간의 통신 안정성은 확보
- 리소스 할당 전략
    - 마스터 노드는 애플리케이션 트래픽을 직접 처리하지 않으므로 안정적인 제어를 위한 CPU/RAM 할당에 집중
    - 실제 실시간 데이터 처리가 발생하는 워커 노드에는 고성능 자원을 할당하는 방식
- 마스터 노드 장애 발생 시 피해 최소화하기
    - etcd 데이터 정기 백업 및 원격 저장
        - 모든 상태 정보(포드 위치, 서비스 설정, HPA 상태 등)는 `etcd`에 저장됨
        - 마스터가 죽더라도 이 데이터만 있으면 즉시 복구 가능
    - 마스터 노드의 `kube-apiserver`와 `etcd` 프로세스 상태를 외부 모니터링 도구(Grafana)로 감시하고 즉각적인 장애 대응 환경 구축

<br>

## **2.2. 네트워크 설계 (CNI)**



<br>

## 2.3 모니터링


<br>
<br>
<br>

# **3. 운영 전략**

## **3.1. 배포 단위 표준**

- 웹 서버(Next.js), WAS(Spring): Deployment
    - 선언적(Desired State) 관리로 장애 시 자동 복구/재기동
    - RollingUpdate 기반 버전 교체
- 트래픽 진입: Ingress
    - 외부 요청의 단일 진입점
    - 라우팅/인증/레이트리밋 등 정책 적용 지점
- 내부 통신: Service(ClusterIP)
    - 파드 IP 변경에 영향을 받지 않도록 안정적인 서비스 디스커버리 제공
- 관측/모니터링(ng-obs)
    - 운영 필수 워크로드로 배포하되
    - 오토스케일링(HPA) 대상에서는 제외 (예측 불가 증감으로 관측 공백 방지)

<br>

## **3.2. 헬스체크 표준**

### 3.2.1. Ingress 레벨 헬스체크 경로

| 웹 서버 | /healthz |
| --- | --- |
| WAS | /actuator/health |

<br>

### 3.2.2. Pod 레벨 Probe 적용 원칙

- readinessProbe와 livenessProbe 모두 적용
    - readinessProbe 실패 시 Service endpoints에서 제외 → 트래픽 차단
    - livenessProbe 실패 시 kubelet이 컨테이너 재시작 → 장애 자동 복구
- WAS에 startupProbe 적용
    - Spring Boot 초기 부팅(클래스 로딩, JIT, DB 커넥션 등) 중 liveness로 인한 불필요한 재시작 방지

<br>
<br>

## **3.3. 무중단 배포**

댕동여지도와같이 실시간성이 중요한 서비스에서 무중단 배포는 단순히 서버를 안끄는 것을 넘어 기존 연결을 어떻게 안전하게 처리하고, 신규 버전을 어떻게 검증해서 교체할 것인지가 중요함

<br>

### 3.3.1. 배포 목표

- 배포 중에도 서비스는 지속 제공되며, 사용자는 기능 이용(산책/땅따먹기)이 중단되지 않아야 함
- 배포 중 발생 하는 트래픽 전환 시 GPS 좌표 유실 및 DB 정합성 문제가 발생하지 않아야 함
- 배포 중 오류율(5xx)과 p95 및 응답 지연 시간(Latency)의 급증 여부를 실시간 모니터링하여 성공/실패를 엄격히 판단함

<br>

### 3.3.2. RollingUpdate 표준

| 설정 항목 | 설정값 | 의미 |
| --- | --- | --- |
| `maxUnavailable` | 0 | 배포 중 가용 파드 수 감소 방지 → 실시간 트래픽에서 성능 저하/오류 확률 낮춤 |
| `maxSurge` | 25% (또는 1~2개) | 여유 리소스 범위 내에서 새 Pod를 먼저 생성하여 안정적인 트래픽 전환을 유도함 |
| `minReadySeconds` | 30s ~ 60s | Pod가 Ready 상태가 된 후 일정 시간 안정성을 검증한 뒤 다음 Pod 교체 진행 |
| `progressDeadlineSeconds` | 300s~600s | 일정 시간 내 배포가 진행되지 않으면 실패로 판단하여 롤백/중단 기준 제공 |
| `terminationGracePeriodSeconds` | 60s 이상 | WebSocket 연결이 안전하게 종료되고 데이터 저장이 완료될 때까지 대기 |
- 새 버전의 Pod를 먼저 기동한 뒤 readinessProbe를 통과한 Pod만 Service 엔드포인트에 등록하여 트래픽을 점진적으로 전환함
- 기존 Pod는 즉시 종료하지 않고, 트래픽에서 제외된 후 `terminationGracePeriodSeconds` 동안 정상 종료(graceful shutdown) 절차를 거쳐 연결/요청을 안전하게 마무리함

> maxUnavailable: 0으로 설정하면 배포 중에도 가용 Pod 수가 줄지 않도록 설정해 최소 가용성 보장할 수 있음
maxSurge: 1~2 : 새 Pod를 기존 수보다 추가로 띄워 안전하게 전환(여유 자원 범위 내)
minReadySeconds : Ready 판정 후 일정 시간 안정화된 Pod만 정상으로 간주해 급격한 전환을 방지
progressDeadlineSeconds : 일정 시간 내 배포가 정상 진행되지 않으면 실패로 판단해 롤백 기준을 제공
> 

<br>

### 3.3.3. WebSocket 특화 운영 (연결 유실 최소화)

- 실시간 GPS 동기화 유지를 위해 Pod 종료 시 연결 드레이닝(Draining) 과정을 최적화함
- Pod 종료 신호 수신 시 즉시 프로세스를 죽이지 않고, PreStop Hook을 활용해 새로운 WebSocket 연결을 먼저 차단한 뒤 기존 사용자에게는 재접속을 유도하거나 세션을 안전하게 정리함.
- 인그레스/로드밸런서 설정(keep-alive, idle timeout)을 로드밸런서의 Idle Timeout 설정을 서비스의 드레인 시간보다 길게 유지하여 배포 중 커넥션 유실을 방지함

<br>
<br>

## **3.4. 오토스케일링**

### **3.4.1. HPA (Pod Autoscaling)**

| 대상 서비스 | 주요 메트릭 | 목표 임계치 | 스케일링 목적 |
| --- | --- | --- | --- |
| 위치 처리 API | CPU 사용률 | 60% | GPS 좌표 계산 및 DB 쓰기 부하 대응 |
| WebSocket 서버 | Memory | 70% | 실시간 세션 유지 및 메모리 고갈(OOM) 방지 |
| WebSocket 서버 | Pod당 연결 수 | N | 연결 수 기반 선제 확장(커스텀 메트릭) |
| Backend API | RPS/요청수 | Custom Metric | 특정 이벤트/홍보로 인한 급격한 API 호출 대응 |
- 목적
    - 피크 시간대 부하 대응
    - 심야 시간대 비용/자원 최적화
    - 특정 파드/노드에 부하 쏠림 완화 (스케줄링 분산)
- 전체 조건
    - 모든 컨테이너에 CPU/Memory requests 명확히 설정
    - Metrics Server로 리소스 메트릭 수집

<br>

### 3.4.2. 커스텀 메트릭 기반 확장(실시간 서비스 최적화)

- WebSocket은 CPU보다 연결 수/메모리가 병목이 되기 쉬움
- 필요 시 Prometheus + Adapter로 다음 지표를 HPA에 연동
    - Pod당 WebSocket 연결 수
    - RPS/요청 수
    - 큐 적재량(비동기 처리 시)

<br>

### 3.4.3. 안정성 확보 정책(Cool-down / Stabilization)

- Scale-up은 빠르게, Scale-down은 느리게
    - `stabilizationWindowSeconds`로 급격한 증감(플랩핑) 방지
- 피크 시간대에 “터지고 나서 늘리는 늦은 대응”을 피하기 위해
    - CPU 100%가 아닌 60%, 50% 수준에서 선제 확장하도록 목표치 설정

<br>

### 3.4.4. (확장 옵션) Node Autoscaling: Cluster Autoscaler + ASG

- 현재는 Worker 5대 고정이지만, 향후 트래픽 폭증/이벤트 대응이 필요할 경우
    - Worker를 ASG로 구성 + Cluster Autoscaler 연동 가능
    - Scale-up: Pending Pod 발생 시 노드 확장
    - Scale-down: 여유 리소스 장시간 유지 시 축소(예: 10분)

<br>
<br>

## **3.5. 장애 전략**

- Pod 장애
    - liveness 실패 → kubelet이 컨테이너 재시작
    - readiness 실패 → Ingress/Service가 트래픽 제외
- Node 장애
    - Node NotReady → 해당 노드의 Pod가 다른 노드로 재스케줄
- 배포 장애
    - 신규 버전 readiness 통과 실패 지속 시
        - 배포 실패로 판단
        - 롤백(Helm rollback) 절차 수행
    - 배포 직후 핵심 지표 (5xx, p95 latency, WebSocket disconnect rate) 이상 급증 시
        - 즉시 이전 revision으로 복구하여 장애 전파 최소화

<br>
<br>

## **3.6. 배포 자동화**

### 3.6.1. GitHub Actions

- 역할
    - 이미지 빌드/푸시
    - Git에 이미지 태그 업데이트 → GitOps 트리거

```yaml
name: build-and-update-manifest

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Docker build & push
      - name: Login to Registry
        run: echo "${{ secrets.REGISTRY_PASSWORD }}" | docker login ${{ secrets.REGISTRY_HOST }} -u ${{ secrets.REGISTRY_USER }} --password-stdin

      - name: Build & Push
        run: |
          IMAGE_TAG=${GITHUB_SHA}
          docker build -t ${{ secrets.REGISTRY_HOST }}/daeng/was:${IMAGE_TAG} ./was
          docker push ${{ secrets.REGISTRY_HOST }}/daeng/was:${IMAGE_TAG}
          echo "IMAGE_TAG=${IMAGE_TAG}" >> $GITHUB_ENV

      # GitOps repo(또는 같은 repo)의 values.yaml에 image tag 반영
      - name: Update Helm values
        run: |
          sed -i "s/tag: .*/tag: ${IMAGE_TAG}/" k8s/was/values.yaml
          git config user.name "github-actions"
          git config user.email "actions@github.com"
          git add k8s/was/values.yaml
          git commit -m "chore: deploy was ${IMAGE_TAG}"
          git push
```

<br>

### 3.6.2. ArgoCD

- 역할
    - Git의 Helm Chart/values 변경 감지 → 클러스터에 자동 동기화
    - 배포 진행 상태 모니터링 및 drift 감지
- 운영 포인트
    - 자동 동기화 정책 + 배포 상태 확인(rollout status)
    - 실패 기준(progress deadline, readiness 실패) 발생 시 알림/롤백 절차 수행

<br>
<br>
<br>

# **4. 기술 명세 및 구축 방안**

## **4.1. kubeadm 클러스터 구축 절차**

### **4.1.1. 공통 (모든 노드)**

> root 상태로 진행함
> 
1. 모든 노드 공통
    - apt 패키지 업데이트 및 업그레이드
        
        ```bash
        sudo su
        apt update -y && apt upgrade -y
        ```
        
    - 메모리 Swap 비활성화 및 커널 파라미터 설정
        
        ```bash
        # 스왑 비활성화
        swapoff -a
        sed -i '/ swap / s/^/#/' /etc/fstab
        
        # 커널 파라미터 설정
        modprobe br_netfilter
        
        cat <<EOF | tee /etc/sysctl.d/k8s.conf
        net.bridge.bridge-nf-call-iptables = 1
        net.ipv4.ip_forward = 1
        net.bridge.bridge-nf-call-ip6tables = 1
        EOF
        
        sysctl --system
        ```
        
    - containderd 설치 및 설정
        
        ```bash
        apt update -y
        apt install -y containerd
        
        mkdir -p /etc/containerd
        containerd config default | tee /etc/containerd/config.toml
        
        # cgroup 드라이버 설정 변경
        sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
        
        systemctl restart containerd
        systemctl enable containerd
        ```
        
    - kubeadm/kubelet/kubectl 설치 및 버전 고정
        
        ```bash
        apt update -y
        apt install -y apt-transport-https ca-certificates curl
        
        # GPG 키 등록
        mkdir -p /etc/apt/keyrings
        
        curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key \
          | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
          
        chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
        
        # APT 소스 등록
        echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
        https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /" \
          | tee /etc/apt/sources.list.d/kubernetes.list
          
        chmod 644 /etc/apt/sources.list.d/kubernetes.list
        
        # Kubernetes 핵심 패키지 설치apt update -y
        apt install -y kubelet kubeadm kubectl
        apt-mark hold kubelet kubeadm kubectl
        ```
        

<br>

### 4.1.2. Control Plane #1

- Pod CIDR(고정): 10.244.0.0/16
- Control Plane Endpoint: 내부 NLB DNS (예: k8s-api.internal:6443)
    
    ```bash
    sudo kubeadm init \
      --control-plane-endpoint "k8s-api.internal:6443" \
      --pod-network-cidr "10.244.0.0/16" \
      --upload-certs
    ```
    
- kubectl 사용 설정
    
    ```bash
    mkdir -p $HOME/.kube
    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
    sudo chown $(id -u):$(id -g) $HOME/.kube/config
    ```
    
- CNI 설치 (Calico)
    
    ```bash
    kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml
    ```
    

<br>

### 4.1.3. Control Plane #2, #3 조인

- kubeadm init 결과로 출력되는 `kubeadm join … --control-plane` 명령 실행

<br>

### 4.1.4. Worker Node 조인

- `kubeadm token create --print-join-command` 로 join 커맨드 생성 후 실행

<br>

### 4.1.5. 필수 애드온

- ingress-nginx (NodePort 30080/30443)
    
    ```bash
    helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
    helm repo update
    
    kubectl create namespace ingress-nginx
    
    helm install ingress-nginx ingress-nginx/ingress-nginx \
      -n ingress-nginx \
      --set controller.service.type=NodePort \
      --set controller.service.nodePorts.http=30080 \
      --set controller.service.nodePorts.https=30443
    ```
    
- metrics-server (HPA 필수)
    
    ```bash
    kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
    ```
    
- kube-prometheus-stack (Prometheus, Grafana, Alertmanager)
    
    ```bash
    # Metrics: kube-prometheus-stack
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    helm repo update
    
    kubectl create namespace monitoring
    
    helm install monitoring prometheus-community/kube-prometheus-stack \
      -n monitoring
    ```
    
- Loki + Promtail (로그)
    
    ```bash
    # Logs: Loki + Promtail
    helm repo add grafana https://grafana.github.io/helm-charts
    helm repo update
    
    helm install loki grafana/loki-stack \
      -n monitoring \
      --set promtail.enabled=true
    ```
    

<br>
<br>

## **4.2. 서비스별 자원 할당 정책**

- 모든 Pod는 requests/limits 필수로 지정
    - OOM 및 노드 과밀(overcommit) 방지
    - HPA가 실제 부하를 정확히 판단할 수 있는 기준점 제공
- 고정된 Worker Node 환경에서 여러 워크로드가 공존하므로
    - 각 서비스의 최소 보장 자원(requests)을 명확히 정의
    - 리소스 경합 시 핵심 서비스 우선 보호를 위해 PriorityClass 적용
- PriorityClass 정책
    - 핵심 실시간 서비스 > 보조/비동기 서비스
        - 예: 인증 / 산책 세션 / 미션 처리(WAS, WS)＞ 관측 스택(모니터링) ＞ 배치·리포트·운영 보조 작업
    - 노드 리소스 압박 상황에서도 사용자 체감 기능이 먼저 보호되도록 설계

<br>

### **4.2.1 트래픽 산정**

- 피크 RPS = 2,000
- WAS 1 Pod 목표 처리량 = 200 RPS (여유 포함)
- 필요 Pod = 10, 운영 여뷰 포함 minReplicas=12로 고정

<br>

### **4.2.2 WAS (Spring Boot)**

> 실시간 위치 처리, WebSocket 연동, 트랜잭션 처리 등 CPU, 메모리 모두 안정적인 할당이 필요한 핵심 워크로드
> 
- requests: cpu 1000m, memory 2Gi
- limits: cpu 2000m, memory 4Gi
- JVM 옵션(컨테이너 환경 고정)
    
    > 노드 내 다른 Pod와 공존하더라도 JVM이 메모리를 과도하게 선점하지 않도록 제어함
    > 
    - XX:MaxRAMPercentage=70.0
    - XX:InitialRAMPercentage=50.0

<br>

### **4.2.3 WS (Next.js)**

> SSR 및 Node 서버 특성상 순간적인 CPU 스파이크가 있을 수 있으나 WAS 대비 메모리 압박은 상대적으로 낮음
> 
- requests: cpu 500m, memory 512Mi
- limits: cpu 1000m, memory 1024Mi

<br>

### **4.2.4 Observability (모니터링)**

- Prometheus:
    - requests: cpu 500m, memory 2Gi
    - limits: cpu 1000m, memory 4Gi
    - PV: gp3 100GB (Retention 15d)
- Grafana:
    - requests: cpu 200m, memory 512Mi
    - limits: cpu 500m, memory 1Gi
- Loki:
    - requests: cpu 500m, memory 2Gi
    - limits: cpu 1000m, memory 4Gi
    - PV: gp3 200GB

<br>
<br>

## 4.3. TLS 인증서

- ALB Listener
    - 포트: 443
    - ACM 기반 TLS 종료
- TargetGroup
    - Instance target
    - 포트: 30080 (HTTP)
        
        > ingress-nginx는 NodePort HTTP만 열어도 됨 (ALB에서 HTTPS 종료하기 때문)
        > 

> kubeadm에서 cert-manager/Let’sEncrypt도 가능하지만, 운영 단순화를 위해 기존 AWS 운영 패턴 유지함
> 

<br>
<br>

## **4.4. 데이터 영속성 관리**

- 애플리케이션 핵심 데이터는 RDS와 ElastiCache를 사용하므로 데이터 영속성(PV)은 핵심이 아님
- 하지만 kubeadm 클러스터 운영상 아래 2개는 반드시 필요
    - etcd 백업
        - 정기 스냅샷
        - S3에 안전하게 보관
        - Control Plane 장애 시 클러스터 복구의 핵심 자산
    - 관측 스택 PV (Persistent Volume)
        - 관측 스택 PV는 관측용 워크로드에서만 사용
        - 필요 시 Node Affinity / StorageClass 정책으로 사용 범위 제한

<br>
<br>
<br>

# **5. 결론**

## 5.1. 한계

- 클러스터 자체가 운영 대상이 됨
    - kubeadm은 **클러스터 설치 도구**일 뿐, 이후의 모든 운영 책임은 팀에 귀속됨
    - 애플리케이션 외에도 다음 요소들이 모두 운영 범위에 포함됨
        - CNI (Calico / Flannel / Cilium 등)
        - CoreDNS 및 서비스 디스커버리
        - kube-proxy, 인증서(Kubernetes 내부 CA)
        - Kubernetes 버전 업그레이드 및 컴포넌트 간 호환성
    
    > 즉, “애플리케이션 장애”와 “클러스터 장애”를 동시에 감당해야 하는 구조가 됨
    > 
- Control Plane 운영 부담
    - 단일 Master 구성은 SPOF
    - HA 구성 시에도 다음을 직접 설계·운영해야 함
        - API Server 접근용 Load Balancer 구성
        - etcd 클러스터 구성, 정기 백업 및 복구 전략
        - Control Plane 장애 발생 시 대응 절차 수립
    - API Server 부하 증가 시
        - 자동 확장 불가
        - 수동 Scale-up 또는 노드 증설 필요
- 클라우드 서비스 연동 복잡성
    - 관리형(EKS)과 달리, 클라우드 자원 연동을 위한 구성요소를 직접 설치·유지해야 함
    - 주요 연동 포인트
        - CPI (Cloud Provider Interface)
            - Service: LoadBalancer 생성 시 실제 클라우드 LB를 붙이기 위한 컴포넌트
        - CSI (Container Storage Interface)
            - PV/PVC 사용 시 EBS/EFS 자동 프로비저닝을 위한 플러그인
    - 결과적으로
        - ALB / TargetGroup / NodePort / Ingress 간 연계를 운영자가 직접 유지
- 업그레이드 및 패치 리스크
    - Kubernetes 버전 업 시
        - kubeadm upgrade + 노드별 점검 필요
        - CNI / CoreDNS / Ingress / CSI 등 애드온 호환성 검증 필수
    - 관리형 서비스는 가이드와 자동화가 제공되지만
        - kubeadm은 모든 판단과 책임이 팀에 귀속
- 장애 원인 범위 확대
    - 장애 원인이 애플리케이션에 국한되지 않음
        - CNI 통신 오류
        - DNS/CoreDNS 장애
        - etcd 불안정
        - 노드 리소스 압박, kubelet 문제
    - 원인 분석 범위가 넓어져 MTTR 증가

<br>

<br>

## 5.2. 개선 방안

- Managed Kubernetes(EKS)로의 단계적 전환
    - kubeadm은 초기 아키텍처 이해와 제어권 확보에는 유리하지만
    - 서비스 규모 확장 시
        - Control Plane 운영 부담이 병목으로 작용
    - EKS 전환 시 기대 효과
        - API Server / etcd 고가용성 관리 위임
        - 업그레이드 및 호환성 리스크 감소
        - ALB, EBS, IAM 등 AWS 서비스와 네이티브 연동
        - 운영 공수 감소 → 애플리케이션 안정성에 집중 가능
- GitOps 기반 운영 범위 확장
    - 현재 ArgoCD로 애플리케이션 배포 자동화 구축
    - 향후 개선 방향
        - 노드 구성, 스케일 정책, 네트워크 설정까지 GitOps로 확장
        - Terraform + Atlantis 도입
            - 모든 인프라 변경을 PR 기반으로 관리
            - 리뷰/승인 후 반영되는 체계 확립
    - 결과
        - 인프라 변경 이력 추적 가능
        - 운영 실수 및 수동 변경 리스크 감소
- 관측 가능성(Observability) 고도화
    - 현재
        - Prometheus + Grafana 기반 메트릭 모니터링
    - 향후 고도화
        - 분산 트레이싱(Jaeger / Tempo) 도입
            - 서비스 간 호출 지연 및 병목 구간 파악
        - 로그 중앙화(Loki / ELK)
            - 장애 원인 분석 시간(MTTR) 단축
        - SLI/SLO 기반 알림 체계
            - 단순 임계치 알림 → 목표 기반 운영