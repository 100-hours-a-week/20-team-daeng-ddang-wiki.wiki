# ERD

[ERD Cloud](https://www.erdcloud.com/d/8PAoW5ou5TrABMmwu)

<img alt="ktb-20-daeng-ddang-erd-copy (2)" src="https://github.com/user-attachments/assets/6bda14eb-879c-4ed4-980c-64329a8e56cd" width=100%/>

# ERD 기능 설명

## **1. users**

### **테이블 설명**

서비스를 이용하는 사용자의 기본 정보를 저장하는 테이블

OAuth(카카오) 로그인 기반 서비스로, 사용자는 인증 및 반려견 소유의 기준 엔티티 역할

---

### **컬럼 설명**

**user_id**

- 설명 : 사용자 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO_INCREMENT

**kakao_user_id**

- 설명 : 카카오 OAuth 로그인 시 제공되는 사용자 고유 ID
- 타입 : BIGINT
- 제약 : NOT NULL UNIQUE

**kakao_account_email**

- 설명 : 카카오 OAuth 로그인 시 제공되는 이메일
- 타입 : VARCHAR(20)
- 제약 : NULL

**status**

- 설명 : 사용자 계정 상태
- 타입 : ENUM(‘ACTIVE’, ‘DELETED’)
- 제약 : NOT NULL
- 기본값 : ‘ACTIVE’

**last_login_at**

- 설명 : 마지막 로그인 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**created_at**

- 설명 : 사용자 계정 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**modified_at**

- 설명 : 사용자 정보 수정 시각
- 타입 : DATETIME
- 제약 : NULL

**deleted_at**

- 설명 : 사용자 탈퇴 처리 시각
- 타입 : DATETIME
- 제약 : NULL

---

### 인덱스 및 제약조건

- UNIQUE(kakao_user_id) : 동일 카카오 계정 중복 가입 방지
- Spring 내 양방향 관계를 통해 dog에 접근할 수 있게 설계

---

## **2. dogs**

### **테이블 설명**

사용자가 등록한 반려견(강아지)의 기본 정보를 저장하는 테이블

산책, 랭킹, 픽셀 점유, 헬스케어 분석 등 서비스의 핵심 기능은 반려견을 기준으로 동작

---

### **컬럼 설명**

**dog_id**

- 설명 : 반려견 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO_INCREMENT

**name**

- 설명 : 반려견 이름
- 타입 : VARCHAR(15)
- 제약 : NOT NULL

**birth_date**

- 설명 : 반려견 생년월일
- 타입 : DATE
- 제약 : NULL

**gender**

- 설명 : 반려견 성별
- 타입 : ENUM(‘MALE’, ‘FEMALE’)
- 제약 : NOT NULL

**is_neutered**

- 설명 : 중성화 여부
- 타입 : BOOLEAN
- 제약 : NOT NULL
- 기본값 : FALSE

**profile_image_url**

- 설명 : 반려견 프로필 이미지 URL
- 타입 : VARCHAR(255)
- 제약 : NULL

**status**

- 설명 : 반려견 상태
- 타입 : ENUM(‘ACTIVE’, ‘DELETED’, ‘DORMANCY’)
- 제약 : NOT NULL
- 기본값 : ‘ACTIVE’

**dog_key**

- 설명 : 반려견 고유 식별 키(UUID)
- 타입 : VARCHAR(255)
- 제약 : NOT NULL UNIQUE

**created_at**

- 설명 : 반려견 등록 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**updated_at**

- 설명 : 반려견 정보 수정 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**deleted_at**

- 설명 : 반려견 삭제 처리 시각
- 타입 : DATETIME
- 제약 : NULL

**user_id**

- 설명 : 반려견을 소유한 사용자 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : users(user_id)

**region_id**

- 설명 : 반려견이 거주하는 지역 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : regions(region_id)

**breed_id**

- 설명 : 반려견의 종 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : breeds(breed_id)

---

### **인덱스 및 제약 조건**

- UNIQUE(dog_key) : 반려견 공유 및 외부 연동 식별용
- IDX_DOGS_USER_ID
    - 컬럼 : user_id
    - 이유
        - 특정 사용자가 소유한 반려견 목록 조회 빈번
        - 사용자 → 반려견 관계 탐색 성능 개선
- IDX_DOGS_STATUS
    - 컬럼 : status
    - 이유
        - Soft Delete 구조
        - ACTIVE 상태 반려견만 조회하는 케이스 최적화
- IDX_DOGS_REGION_ID
    - 컬럼 : region_id
    - 이유
        - 지역별 랭킹 집계 시 반려견 → 산책 데이터 조인의 출발점
        - 지역 단위 통계 및 랭킹 집계 성능 개선

---

## **3. walks**

### **테이블 설명**

반려견의 실제 산책 1회에 대한 실행 단위 기록을 저장하는 테이블

---

### **컬럼 설명**

**walk_id**

- 설명 : 산책 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO_INCREMENT

**start_time**

- 설명 : 산책 시작 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**end_time**

- 설명 : 산책 종료 시각
- 타입 : DATETIME
- 제약 : NULL

**distance**

- 설명 : 산책 총 이동 거리(m)
- 타입 : DOUBLE
- 제약 : NULL

**duration**

- 설명 : 산책 총 소요 시간(초)
- 타입 : INT
- 제약 : NULL

**status**

- 설명 : 산책 상태
- 타입 : ENUM(‘IN_PROGRESS’, ‘FINISHED’)
- 제약 : NOT NULL
- 기본값 : ‘IN_PROGRESS’

**created_at**

- 설명 : 산책 레코드 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**dog_id**

- 설명 : 산책을 수행한 반려견 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : dogs(dog_id)

---

### 인덱스 및 제약 조건

- IDX_WALKS_DOG_ID_START_TIME
    - 컬럼 : (dog_id, start_time)
    - 이유
        - 월별 / 연별 산책 거리 집계
        - 랭킹 및 통계 배치 작업에서 기간 필터링 성능 확보

---

## **4. walk_points**

### **테이블 설명**

산책 중 반려견이 특정 블록(픽셀)을 통과한 이력을 기록하는 테이블

walk_points의 GPS 좌표 데이터를 기반으로 좌표 → 픽셀 변환을 통해 생성되며,

땅따먹기 점유 판단의 기준 로그 역할을 수행

---

### **컬럼 설명**

**walk_point_id**

- 설명 : 산책 좌표 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**latitude**

- 설명 : 위도 좌표
- 타입 : DOUBLE
- 제약 : NOT NULL

**longitude**

- 설명 : 경도 좌표
- 타입 : DOUBLE
- 제약 : NOT NULL

**recorded_at**

- 설명 : 좌표가 기록된 시각 (클라이언트 기준)
- 타입 : DATETIME
- 제약 : NOT NULL
- 비고 : GPS 센서 수집 시점 기준

**created_at**

- 설명 : 서버에 좌표가 수신되어 저장된 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**walk_id**

- 설명 : 해당 좌표가 속한 산책 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : walks(walk_id)

---

### 인덱스 및 제약조건

IDX_WALK_POINTS_WALK_ID

- 컬럼 : walk_id
- 이유
    - 산책 종료 시 해당 산책의 모든 좌표를 한 번에 조회하기 위함
    - 거리 계산, 경로 재구성(산책 일지), 블록 판정 처리를 최적화 하기 위함
    - WHERE walk_id = ? 형태의 조회가 가장 빈번

---

### 확장 및 개선방향

- 산책 중 일정 주기로 GPS 좌표가 수집되기 때문에 walk_points 테이블에는 짧은 시간에 다량의 INSERT가 발생할 수 있다.
- 실시간 단건 INSERT 대신, 애플리케이션 레벨에서 좌표 데이터를 임시 버퍼링한 후 Spring Batch 기반의 배치 INSERT 또는 JDBC batch insert를 통해 DB 부하를 완화하는 구조를 고려
- 위 방식을 사용해도 DB에 부하가 심할 것이라고 예상 → DB데이터 주기적 삭제 및 NoSQL 사용을 고려
    - Redis:
        - In-memory 기반으로 초당 수천 건 이상의 좌표 저장에 적합
        - 산책 세션 단위 임시 저장 및 TTL 기반 자동 삭제에 유리
    - MongoDB:
        - JSON 형태의 좌표 로그 저장에 적합
        - 대량 INSERT 성능이 안정적이며, 시간 기반 데이터 관리 용이
    - walk_points는 산책 중 발생하는 좌표 데이터로 초기 설계는 산책 종료 후 경로를 한 번 보여주기 위한
    용도 및 블록 계산, 총 거리 계산으로 데이터 저장이 필요해 RDB에 저장하는 형식으로 설계 이후 실시간 저장 부하 및 쓰기 빈도 증가를 고려해, 산책 진행 중 좌표는 Redis에 임시 저장하고 산책 종료 시에만 거리 계산 및 블록 점유 판정에 활용한 뒤 TTL 만료하는 방식으로 개선 가능 향후 산책 경로 히스토리 제공, 산책 일지 시각화 등 좌표 데이터의 장기 활용이 필요해질 경우에는 MongoDB 등 NoSQL 기반 영구 저장 구조로 확장 가능

---

## **5. block_pass_logs**

### **테이블 설명**

산책 중 반려견이 어떤 블록을 언제 통과했는지를 기록하는 이벤트 로그 테이블

walk_points의 GPS 좌표를 기반으로 좌표 → 픽셀 매핑 로직을 거쳐 생성되는 땅따먹기 규칙의 원천 로그 역할을 수행

---

### **컬럼 설명**

**block_pass_logs_id**

- 설명 : 블록 통과 로그 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

---

**passed_at**

- 설명 : 반려견이 해당 블록을 통과한 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**created_at**

- 설명 : 블록 통과 이벤트가 서버에 기록된 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**dog_id**

- 설명 : 해당 블록을 통과한 반려견 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : dogs(dog_id)

---

**walk_id**

- 설명 : 블록 통과가 발생한 산책 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : walks(walk_id)

---

**block_id**

- 설명 : 통과한 블록 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : blocks(block_id)

---

### 인덱스 및 제약조건

- IDX_BLOCK_PASS_LOGS_BLOCK_ID_PASSED_AT
    - 컬럼 : (block_id, passed_at)
    - 이유
        - 최근 통과 시간 기준 블록 점유 판단
        - 침범 / 유지 / 탈환 규칙 계산 최적화

---

### 향후 확장 방향

- DB 부하가 심할 것으로 예상 -> walk_point와 같은 방식으로 NoSql 전환 고려

---

## **6. blocks**

### **테이블 설명**

지도 상의 땅따먹기 시스템에서 사용되는 픽셀(블록) 단위 좌표 정보를 저장하는 테이블

전체 맵을 일정한 그리드 단위로 분할한 기준 테이블로, 블록 점유·통과·랭킹 계산의 기준 좌표 역할을 수행

---

### **컬럼 설명**

**block_id**

- 설명 : 블록 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

---

**x**

- 설명 : 블록의 X 좌표 값
- 타입 : INT
- 제약 : NOT NULL

---

**y**

- 설명 : 블록의 Y 좌표 값
- 타입 : INT
- 제약 : NOT NULL

---

**created_at**

- 설명 : 블록 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

### **인덱스 및 제약 조건**

- **UNIQUE(x, y)**
    
    동일 좌표 블록 중복 생성 방지
    

---

## **7. block_ownership**

### **테이블 설명**

특정 블록을 현재 어떤 반려견이 점유하고 있는지를 저장하는 테이블

block_pass_logs를 기반으로 점유 규칙에 따라 갱신

블록의 현재 소유 상태만을 표현

---

### **컬럼 설명**

**block_id**

- 설명 : 점유 중인 블록 ID
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY
- 외래키 / 식별관계 : blocks(block_id)

---

**acquired_at**

- 설명 : 블록 소유가 확정된 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**last_passed_at**

- 설명 : 해당 블록을 마지막으로 통과한 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**created_at**

- 설명 : 블록 점유 정보 최초 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**updated_at**

- 설명 : 블록 점유 정보 마지막 갱신 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**dog_id**

- 설명 : 해당 블록을 점유 중인 반려견 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : dogs(dog_id)

---

### 인덱스 및 제약조건

- IDX_BLOCK_OWNERSHIP_DOG_ID
    - 컬럼 : dog_id
    - 이유
        - 반려견이 현재 점유 중인 블록 목록 조회
        - 지도 렌더링 및 점유 영역 계산

---

### 확장 및 개선 방향

Block 점유 과정에서 동시성 문제가 발생할 수 있음(동시에 서로 같은 블록 점유)

- 비관적 락 / 낙관적 락
    - DB 레벨에서 block_ownership 갱신 시점의 동시 접근을 제어
- Redis 분산 락
    - 특정 block_id 단위로 락을 걸어 단일 처리 보장
    - DB 부하 없이 빠른 동시성 제어 가능
- 이벤트 큐 기반 처리
    - 블록 통과 이벤트를 즉시 반영하지 않고 큐에 적재

방식으로 확장할 예정

---

## **8. point_ledger**

### **테이블 설명**

사용자의 포인트 증감 이력을 기록하는 테이블

산책, 블록 점유, 미션 성공, 헬스케어 분석 등 모든 포인트 변화는 이 테이블에 기록만 되고,

합산 값은 조회 시 계산하거나 캐시 테이블로 관리

---

### **컬럼 설명**

**point_ledger_id**

- 설명 : 포인트 원장 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

---

**point_type**

- 설명 : 포인트 발생 유형
- 타입 : ENUM(‘BLOCK’, ‘MISSION’, ‘WALK’, ‘HEALTH’, ‘EXPRESSION’)
- 제약 : NOT NULL
- 비고 :
    - BLOCK : 블록 점유/침범
    - MISSION : 산책 미션
    - WALK : 산책 완료 보상
    - HEALTH : 헬스케어 분석
    - EXPRESSION : 감정 분석

---

**point_amount**

- 설명 : 포인트 증감 값
- 타입 : INT
- 제약 : NOT NULL
- 비고 :
    - 양수 : 획득
    - 음수 : 차감

---

**ref_table**

- 설명 : 포인트 발생 근거 테이블
- 타입 : VARCHAR(50)
- 제약 : NOT NULL

---

**ref_id**

- 설명 : 근거 엔티티의 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 비고 : 중복 지급 방지 및 추적용

---

**occurred_at**

- 설명 : 실제 이벤트 발생 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**created_at**

- 설명 : 포인트 원장 기록 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**user_id**

- 설명 : 포인트를 소유한 사용자 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : users(user_id)

---

### 인덱스 및 제약조건

- IDX_POINT_LEDGER_USER_ID
    - 컬럼 : user_id
    - 이유:
        - 빈번하게 일어나는 사용자 포인트 내역 조회를 user_id에 인덱스를 설정해 포인트 조회 최적화 가능

---

## **9. dog_rank**

### **테이블 설명**

반려견 단위의 개인 거리 랭킹을 저장하는 테이블

특정 기간 동안 반려견이 산책을 통해 이동한 총 거리를 기준으로 전체 반려견 중 순위를 산정한 결과를 저장

랭킹은 실시간 계산이 아닌, 주기적 집계 결과를 기록

---

### **컬럼 설명**

**dog_rank_id**

- 설명 : 개인 거리 랭킹 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**period_type**

- 설명 : 랭킹 집계 기간 타입
- 타입 : ENUM(’WEEK’, 'MONTH', 'YEAR')
- 제약 : NOT NULL

**period_value**

- 설명 : 집계 대상 기간 값
- 타입 : VARCHAR(10)
- 제약 : NOT NULL
- 비고 :
    - WEEK : 2024-w32
    - MONTH : YYYY-MM
    - YEAR : YYYY

**total_distance**

- 설명 : 해당 기간 동안 반려견의 총 이동 거리(m)
- 타입 : DOUBLE
- 제약 : NOT NULL

**ranking**

- 설명 : 해당 기간 개인 랭킹 순위
- 타입 : INT
- 제약 : NOT NULL

**created_at**

- 설명 : 랭킹 집계 결과 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**dog_id**

- 설명 : 랭킹 대상 반려견 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : dogs(dog_id)

**region_id**

- 설명 : 랭킹 대상 지역 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : regions(region_id)

---

### 인덱스 및 제약조건

- UNIQUE (period_type, period_value, region_id, dog_id):
    - 동일 기간 + 지역 + 동일 강아지 랭킹은 유일한 값이어야 함
- IDX_DOG_RANK_PERIOD_REGION
    - 컬럼: (period_type, period_value, region_id)
    - 이유:
        - 랭킹 조회의 가장 강한 필터 조건
        - “이번 달 + 송파구 강아지 랭킹” 같은 요청 최적화
- IDX_DOG_RANK_PERIOD_REGION_RANKING
    - 컬럼: (period_type, period_value, region_id, ranking)
    - 이유:
        - 지역 + 기간 내 TOP N 조회
        - ORDER BY ranking ASC LIMIT N 최적화

## **10. region_rank**

### **테이블 설명**

지역 단위 전체 거리 랭킹을 저장하는 테이블

특정 기간 동안 하나의 지역에서 발생한

전체 산책 거리의 총합을 기준으로 지역 간 순위를 기록한다.

---

### **컬럼 설명**

**region_rank_id**

- 설명 : 지역 랭킹 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**period_type**

- 설명 : 랭킹 집계 기간 타입
- 타입 : ENUM(’WEEK’, 'MONTH', 'YEAR')
- 제약 : NOT NULL

**period_value**

- 설명 : 집계 대상 기간 값
- 타입 : VARCHAR(10)
- 제약 : NOT NULL
- 비고 :
    - WEEK : 2024-w32
    - MONTH : YYYY-MM
    - YEAR : YYYY

**total_distance**

- 설명 : 해당 기간 지역 전체 이동 거리 합계(m)
- 타입 : DOUBLE
- 제약 : NOT NULL

**ranking**

- 설명 : 해당 기간 지역 랭킹 순위
- 타입 : INT
- 제약 : NOT NULL

**created_at**

- 설명 : 랭킹 집계 결과 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**region_id**

- 설명 : 랭킹 대상 지역 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : regions(region_id)

---

### 인덱스 및 제약조건

- UNIQUE (period_type, period_value, region_id):
    - 동일 기간 + 동일 지역 랭킹은 유일한 값이어야 함
- IDX_REGION_RANK_PERIOD
    - 컬럼: (period_type, period_value)
    - 이유:
        - 간별 지역 랭킹 조회
        - 월간 / 연간 / 주간 랭킹 분리 처리
- IDX_REGION_RANK_PERIOD_RANKING
    - 컬럼: (period_type, period_value, ranking)
    - 이유:
        - 해당 기간 내 지역 TOP N 조회
        - ORDER BY ranking ASC LIMIT N 최적화

## **11. region_dog_rank**

### **테이블 설명**

특정 지역 내에서 반려견(사용자)이 기여한 거리 기준 랭킹을 저장하는 테이블

지역 전체 이동 거리 대비

각 반려견의 기여도를 계산하여 지역 내 순위를 산정한다.

---

### **컬럼 설명**

**region_user_rank_id**

- 설명 : 지역 내 반려견 기여 랭킹 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY

**period_type**

- 설명 : 랭킹 집계 기간 타입
- 타입 : ENUM(’WEEK’, 'MONTH', 'YEAR')
- 제약 : NOT NULL

**period_value**

- 설명 : 집계 대상 기간 값
- 타입 : VARCHAR(10)
- 제약 : NOT NULL
- 비고 :
    - WEEK : “2024-w32”
    - MONTH : YYYY-MM
    - YEAR : YYYY

**dog_distance**

- 설명 : 해당 기간 해당 지역에서 반려견이 이동한 거리(m)
- 타입 : DOUBLE
- 제약 : NOT NULL

**contribution_rate**

- 설명 : 지역 전체 이동 거리 대비 기여율
- 타입 : DOUBLE
- 제약 : NOT NULL

**ranking**

- 설명 : 해당 지역 내 반려견 랭킹 순위
- 타입 : INT
- 제약 : NOT NULL

**created_at**

- 설명 : 랭킹 집계 결과 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**dog_id**

- 설명 : 랭킹 대상 반려견 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : dogs(dog_id)

**region_id**

- 설명 : 랭킹 대상 지역 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : regions(region_id)

---

### 인덱스 및 제약조건

- UNIQUE (period_type, period_value, region_id, dog_id):
    - 동일 기간 + 동일 지역 + 동일 강아지 랭킹은 유일한 값이어야 함
- IDX_REGION_DOG_RANK_PERIOD_REGION
    - 컬럼: (period_type, period_value, region_id)
    - 이유:
        - 기간 + 지역 기준 랭킹 조회의 기본 필터링 최적화
- IDX_REGION_DOG_RANK_PERIOD_REGION_RANKING
    - 컬럼: (period_type, period_value, region_id, ranking)
    - 이유:
        - 해당 지역 내 기여 랭킹 순위 조회 최적화
        - TOP N 기여 강아지 조회 최적화

---

### 전체 랭킹 확장 방향

랭킹 반영 시점 고려

1. 매일 자정 초기화 하는 방안
    - 방식: @Scheduled 또는 Job Scheduler를 통해 자정에 Batch Job 실행
2. Redis 캐시 기반 실시간(준실시간) 랭킹
    - 방식 :산책 중 이동 거리 증가분을 Redis에 누적 ,조회 시 Redis 기준 임시 랭킹 계산

## **12. walk_diaries**

### **테이블 설명**

산책이 종료된 이후 사용자가 작성하는 산책 일지(콘텐츠)를 저장하는 테이블

산책 기록(walks)과 1:1로 연결되며,

사용자의 감정 표현 및 산책 회고용 콘텐츠로 활용된다.

---

### **컬럼 설명**

**walk_diary_id**

- 설명 : 산책 일지 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY

**memo**

- 설명 : 산책에 대한 사용자 기록
- 타입 : TEXT
- 제약 : NULL

**created_at**

- 설명 : 산책 일지 작성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**user_id**

- 설명 : 산책 일지를 작성한 사용자 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : users(user_id)

**walk_id**

- 설명 : 해당 산책 일지가 참조하는 산책 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : walks(walk_id)

**expression_id**

- 설명 : 산책과 연관된 감정 분석 결과 ID
- 타입 : BIGINT
- 제약 : NULL
- 외래키 : expressions(expression_id)

---

### 인덱스 및 제약조건

- IDX_WALK_DIARIES_USER_CREATED_AT
    - 컬럼 : (user_id, created_at)
    - 이유
        - 사용자 기준 산책 일지 목록 조회
        - 캘린더 화면에서 날짜순 산책 일지 조회
        - 최신 일지 정렬 조회 성능 최적화

---

## **13. analysis**

### **테이블 설명**

반려견의 보행 영상을 기반으로 수행된 헬스케어 AI 분석 결과를 저장하는 테이블

슬개골, 보행 안정성, 균형 등 다양한 지표에 대한 정량 점수와 정성 설명을 함께 보관

---

### **컬럼 설명**

**analysis_id**

- 설명 : 헬스케어 분석 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**video_url**

- 설명 : 분석에 사용된 원본 영상 S3 URL
- 타입 : VARCHAR(512)
- 제약 : NOT NULL

**patella_risk_score**

- 설명 : 슬개골 위험 점수
- 타입 : INT
- 제약 : NOT NULL

**patella_risk_desc**

- 설명 : 슬개골 위험도 분석 설명
- 타입 : TEXT
- 제약 : NOT NULL

**gait_balance_score**

- 설명 : 좌우 보행 균형 점수
- 타입 : INT
- 제약 : NOT NULL

**gait_balance_desc**

- 설명 : 좌우 보행 균형 분석 설명
- 타입 : TEXT
- 제약 : NOT NULL

**knee_mobility_score**

- 설명 : 무릎 관절 가동성 점수
- 타입 : INT
- 제약 : NOT NULL

**knee_mobility_desc**

- 설명 : 무릎 관절 가동성 분석 설명
- 타입 : TEXT
- 제약 : NOT NULL

**gait_stability_score**

- 설명 : 보행 안정성 점수
- 타입 : INT
- 제약 : NOT NULL

**gait_stability_desc**

- 설명 : 보행 안정성 분석 설명
- 타입 : TEXT
- 제약 : NOT NULL

**gait_rhythm_score**

- 설명 : 보행 리듬 점수
- 타입 : INT
- 제약 : NOT NULL

**gait_rhythm_desc**

- 설명 : 보행 리듬 분석 설명
- 타입 : TEXT
- 제약 : NOT NULL

**ai_feedback**

- 설명 : AI 종합 피드백 메시지
- 타입 : TEXT
- 제약 : NOT NULL

**analysis_model**

- 설명 : 분석에 사용된 AI 모델 이름
- 타입 : VARCHAR(50)
- 제약 : NOT NULL

**created_at**

- 설명 : 분석 결과 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**dog_id**

- 설명 : 분석 대상 반려견 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : dogs(dog_id)

---

### 인덱스 및 제약조건

- **IDX_ANALYSIS_DOG_CREATED_AT**
    - 컬럼 : (dog_id, created_at)
    - 이유
        - 반려견 기준 헬스케어 분석 이력 조회
        - 반려견 상세 페이지에서 분석 결과를 최신순으로 조회
        - 기간별(월/연) 헬스케어 기록 필터링

---

## **14. expressions**

### **테이블 설명**

산책 또는 헬스케어 분석 결과를 기반으로 생성된 반려견의 감정 상태 분석 결과를 저장하는 테이블

수치 기반 감정 데이터와 요약 메시지를 함께 제공

---

### **컬럼 설명**

**expression_id**

- 설명 : 감정 분석 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**happiness**

- 설명 : 행복도 수치
- 타입 : DOUBLE
- 제약 : NOT NULL

**aggro**

- 설명 : 공격성(화남) 수치
- 타입 : DOUBLE
- 제약 : NOT NULL

**sadness**

- 설명 : 슬픔 수치
- 타입 : DOUBLE
- 제약 : NOT NULL

**boring**

- 설명 : 지루함 수치
- 타입 : DOUBLE
- 제약 : NOT NULL

**comfort**

- 설명 : 편안함 수치
- 타입 : DOUBLE
- 제약 : NOT NULL

**message**

- 설명 : 감정 분석 요약 메시지
- 타입 : TEXT
- 제약 : NOT NULL

**expressions_image_url**

- 설명 : 감정 분석 기준 이미지 URL
- 타입 : VARCHAR(255)
- 제약 : NULL

**created_at**

- 설명 : 감정 분석 결과 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**dog_id**

- 설명 : 감정 분석 대상 반려견 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : dogs(dog_id)

---

## **15. achievements**

### **테이블 설명**

서비스 내에서 획득 가능한 업적 정의 정보를 저장하는 테이블

거리, 산책 횟수, 블록 점유, 포인트 등

다양한 기준에 따른 업적 메타데이터를 관리한다.

---

### **컬럼 설명**

**achievement_id**

- 설명 : 업적 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**code**

- 설명 : 업적 내부 식별 코드
- 타입 : VARCHAR(50)
- 제약 : NOT NULL
- UNIQUE

**title**

- 설명 : 업적 이름
- 타입 : VARCHAR(100)
- 제약 : NOT NULL

**description**

- 설명 : 업적 설명 문구
- 타입 : VARCHAR(255)
- 제약 : NOT NULL

**category**

- 설명 : 업적 분류
- 타입 : VARCHAR(50)
- 제약 : NOT NULL

**icon_url**

- 설명 : 업적 아이콘 이미지 URL
- 타입 : VARCHAR(255)
- 제약 : NULL

**created_at**

- 설명 : 업적 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

## **16. missions**

### **테이블 설명**

산책 중 수행할 수 있는 미션 정의 정보를 저장하는 테이블

난이도 및 보상 포인트를 기준으로

다양한 산책 참여 요소를 제공한다.

---

### **컬럼 설명**

**mission_id**

- 설명 : 산책 미션 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**title**

- 설명 : 미션 제목
- 타입 : VARCHAR(50)
- 제약 : NOT NULL

**description**

- 설명 : 미션 설명
- 타입 : TEXT
- 제약 : NOT NULL

**mission_difficulty**

- 설명 : 미션 난이도
- 타입 : ENUM('EASY', 'MEDIUM', 'HARD')
- 제약 : NOT NULL

**reward_point**

- 설명 : 미션 성공 시 지급 포인트
- 타입 : INT
- 제약 : NOT NULL

**created_at**

- 설명 : 미션 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

## **17. mission_records**

### **테이블 설명**

산책 중 특정 미션의 수행 결과를 기록하는 테이블

미션 성공/실패 여부 및 결과 메시지를 저장한다.

---

### **컬럼 설명**

**mission_record_id**

- 설명 : 미션 수행 기록 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**status**

- 설명 : 미션 수행 결과 상태
- 타입 : ENUM('SUCCESS', 'FAIL')
- 제약 : NOT NULL

**submitted_at**

- 설명 : 미션 결과 제출 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**message**

- 설명 : 미션 성공 또는 실패 사유 메시지
- 타입 : TEXT
- 제약 : NULL

**mission_image_url**

- 설명 : 미션 수행 증빙 이미지 URL
- 타입 : VARCHAR(255)
- 제약 : NULL

**mission_id**

- 설명 : 수행한 미션 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : walk_missions(mission_id)

**walk_id**

- 설명 : 미션이 수행된 산책 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : walks(walk_id)

---

## **18. user_achievements**

### **테이블 설명**

사용자가 특정 업적을 실제로 획득한 이력을 저장하는 테이블

업적 정의 테이블(achievements)과 사용자(users)를 연결하는 매핑 테이블로,

각 업적은 사용자당 1회만 획득 가능하다.

업적 획득 시점 기록 및

업적 목록/히스토리 조회의 기준 데이터로 활용된다.

---

### **컬럼 설명**

**user_achievement_id**

- 설명 : 유저 업적 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO INCREMENT

**achieved_at**

- 설명 : 업적을 획득한 시각
- 타입 : DATETIME
- 제약 : NOT NULL

**user_id**

- 설명 : 업적을 획득한 사용자 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : users(user_id)

**achievement_id**

- 설명 : 획득한 업적 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : achievements(achievement_id)

---

### **제약 조건**

- Unique(user_id, achievement_id):
    - 하나의 사용자는 동일한 업적을 중복 획득할 수 없음
- IDX_USER_ACHIEVEMENTS_USER_ID
    - 컬럼 : user_id
    - 이유
        - 사용자 기준 업적 목록 조회가 빈번
        - 사용자 → 업적 이력 조회 성능 최적화
- IDX_USER_ACHIEVEMENTS_USER_ID_ACHIEVED_AT
    - 컬럼 : (user_id, achieved_at)
    - 이유
        - 최근 획득 업적 N건 조회 (ORDER BY achieved_at DESC LIMIT 3)
        - 사용자별 시간순 업적 조회 성능 확보

---

## **19. recaps**

### **테이블 설명**

월간 / 연간 동안 진행된 산책 기록, 헬스케어 분석, 감정 데이터 등을 종합하여 AI가 자동 생성한 리캡 콘텐츠를 저장하는 테이블

---

### **컬럼 설명**

**recap_id**

- 설명 : 리캡 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO_INCREMENT

---

**period_type**

- 설명 : 리캡 생성 기간 타입
- 타입 : ENUM(‘MONTH’, ‘YEAR’)
- 제약 : NOT NULL

---

**period_value**

- 설명 : 리캡 대상 기간 값
- 타입 : VARCHAR(7)
- 제약 : NOT NULL
- 비고 :
    - MONTH : YYYY-MM
    - YEAR : YYYY

---

**title**

- 설명 : AI가 생성한 리캡 제목
- 타입 : VARCHAR(100)
- 제약 : NOT NULL

---

**content**

- 설명 : AI가 생성한 리캡 본문 텍스트
- 타입 : TEXT
- 제약 : NOT NULL

---

**created_at**

- 설명 : 리캡 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

**user_id**

- 설명 : 리캡 대상 사용자 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : users(user_id)

---

### **인덱스 및 제약 조건**

- UNIQUE(dog_id, period_type, period_value)
    - 이유
        - 동일 반려견 + 동일 기간 리캡 중복 생성 방지
        - 리캡은 “기간당 1개”라는 도메인 규칙 보장

---

## **20. recap_images**

### **테이블 설명**

리캡에 포함되는 이미지 정보를 저장하는 테이블

AI가 선택·생성한 이미지의 presigned-key(URL) 만 저장

---

### **컬럼 설명**

**recap_image_id**

- 설명 : 리캡 이미지 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO_INCREMENT

---

**recap_id**

- 설명 : 이미지가 소속된 리캡 ID
- 타입 : BIGINT
- 제약 : NOT NULL
- 외래키 : recaps(recap_id)

---

**image_key**

- 설명 : 이미지 presigned-url 생성에 사용되는 S3 object key
- 타입 : VARCHAR(255)
- 제약 : NOT NULL
- 비고 : 실제 접근 시 presigned-url로 변환

---

**created_at**

- 설명 : 이미지 등록 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

## **21. regions**

### **테이블 설명**

서비스 전반에서 사용되는 지역 기준 정보를 관리하는 테이블

사용자의 거주/산책 지역, 지역별 랭킹, 리캡 콘텐츠, 통계 집계의 공통 기준 엔티티로 활용

---

### **컬럼 설명**

**region_id**

- 설명 : 지역 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO_INCREMENT

---

**name**

- 설명 : 지역명
- 타입 : VARCHAR(50)
- 제약 : NOT NULL
- 비고 :
    - 예: 서울시 송파구
    - 사용자 화면 표시용 기본 지역명

---

**code**

- 설명 : 지역 내부 식별 코드
- 타입 : VARCHAR(30)
- 제약 : NOT NULL UNIQUE
- 비고 :
    - 행정구역 코드 또는 서비스 내부 관리 코드
    - 지역명 변경 시에도 동일 지역을 식별하기 위한 기준 값

---

**parent_region_id**

- 설명 : 상위 지역 ID
- 타입 : BIGINT
- 제약 : NULL
- 외래키 : regions(region_id)
- 비고 :
    - 시/도 → 구/군 구조 표현
    - 자기 참조(Self-Reference) 구조

---

**depth**

- 설명 : 지역 계층 깊이
- 타입 : INT
- 제약 : NOT NULL
- 비고 :
    - 1 : 시/도
    - 2 : 구/군

---

**is_active**

- 설명 : 사용 여부
- 타입 : BOOLEAN
- 제약 : NOT NULL
- 기본값 : TRUE
- 비고 :
    - 행정구역 개편 시 비활성 처리
    - 기존 데이터 무결성 유지

---

**created_at**

- 설명 : 지역 정보 생성 시각
- 타입 : DATETIME
- 제약 : NOT NULL

---

### **인덱스 및 제약조건**

- UNIQUE(code)
    - 이유
        - 지역 식별의 기준 키
        - 지역명 변경과 무관하게 동일 지역 유지
- IDX_REGIONS_PARENT_REGION_ID
    - 컬럼 : parent_region_id
    - 이유
        - 하위 지역 목록 조회 (드롭다운)
        - 시/도 선택 → 구/군 조회 성능 개선
- IDX_REGIONS_DEPTH
    - 컬럼 : depth
    - 이유
        - 계층별 지역 조회
        - 프론트엔드 지역 선택 단계 분리 처리
- IDX_REGIONS_IS_ACTIVE
    - 컬럼 : is_active
    - 이유
        - 사용 가능한 지역만 조회
        - 비활성 지역 필터링

---

## **22. breeds**

### **테이블 설명**

반려견이 현재 가지고 있는 질병 정보를 저장하는 테이블

---

### **컬럼 설명**

**breed_id**

- 설명 : 반려견 질병 테이블의 PK
- 타입 : BIGINT
- 제약 : NOT NULL PRIMARY KEY AUTO_INCREMENT

---

**name**

- 설명 : 질병 이름
- 타입 : VARCHAR(50)
- 제약 : NOT NULL

---