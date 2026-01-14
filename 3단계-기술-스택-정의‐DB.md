## 1. 서비스 데이터 특성

이 서비스는 **모든 데이터를 동일하게 취급할 수 없는 구조**를 가진다.
데이터마다 **수명, 정합성 요구 수준, 접근 패턴**이 명확히 다르기 때문이다.

### 1.1 데이터 분류 기준

| 데이터 유형 | 설명 | 수명 | 정합성 요구도 |
| :-- | :-- | :-- | :-- |
| **State** | 실시간 위치, 점유 상태 등 현재 상태 | 수초~수분 | 낮음 (일시적 불일치 허용) |
| **Session** | 산책 진행 중 임시 데이터 | 산책 종료까지 | 중간 (복구 가능 수준) |
| **Record** | 산책 종료 후 확정되는 결과(원장 데이터) | 영구 | 높음 (ACID 필수) |
| **Derived** | 랭킹, 통계, 기여도 등 파생 데이터 | 다음 집계까지 | 중간 (최종 일관성) |
| **Trace** | 산책 좌표 로그 등 과정 기록 데이터 (확장 영역) | 분석 목적 선택적 | 낮음 (대량 저장, 압축 대상) |
| **Message** | 챗봇 메시지, AI 응답 로그 | 영구 | 중간 (조회 및 분석) |

**핵심 원칙**

- 모든 데이터를 영구 저장하지 않는다
- 정합성이 필요한 데이터만 강한 저장소에 둔다
- 실시간성과 정합성을 같은 계층에서 동시에 강제하지 않는다

***

## 2. 주 저장소(RDBMS)가 필요한 이유

이 서비스의 핵심 도메인은 다음과 같다.

- 사용자
- 산책
- 블록 점유 결과
- 통계 / 기여도

이들은 공통적으로:

- 명확한 관계를 가지며
- 산책 종료 시 하나의 트랜잭션으로 확정되어야 하고
- 이후 집계·조회·분석의 기준(원장 데이터)이 된다

즉, 이 서비스에는
**강한 정합성과 명확한 트랜잭션 경계를 제공하는 관계형 데이터베이스가 반드시 필요**하다.

***

## 3. RDBMS 비교 및 선택: 왜 PostgreSQL인가

### 3.1 PostgreSQL vs MySQL

| 비교 항목 | PostgreSQL | MySQL | 서비스 관점 평가 |
| :-- | :-- | :-- | :-- |
| **복합 집계** | Window Function, CTE 기본 지원 | 구현 가능하나 복잡 | 랭킹·통계에서 PostgreSQL이 474% 빠름 |
| **공간 데이터** | PostGIS, GiST 인덱스, 풍부한 함수 | 기본 GIS 기능 제한 | 위치 기반 범위 검색에서 PostgreSQL이 10배 이상 빠름 |
| **JSON 처리** | JSONB + GIN 인덱스 + 연산자 | JSON 타입은 있으나 인덱싱 제한 | 메시지·메타데이터 처리에서 JSONB가 18-30% 빠름 |
| **동시성** | MVCC, 고부하에서 안정적 | 특정 패턴에서 락 경합 | 다중 사용자 산책 처리에 PostgreSQL이 우수 |
| **트랜잭션** | SERIALIZABLE 포함 강력 ACID | 일부 격리 수준 제약 | 산책 종료 원장 처리에 PostgreSQL이 적합 |

이 서비스는
**좌표 + 시간 + 집계 + JSON**을 하나의 도메인 모델 안에서 다룬다.
이 조합에서는 PostgreSQL이 가장 자연스럽다.

***

### 3.2 PostgreSQL vs MongoDB (JSON 저장 관점)

MongoDB는 스키마 유연성이 강점이지만,
이 서비스에서 JSON은 **보조 데이터(Message)**에 가깝다.


| 항목 | PostgreSQL(JSONB) | MongoDB |
| :-- | :-- | :-- |
| **트랜잭션** | 다중 테이블 ACID 완벽 지원 | 멀티 문서 트랜잭션 성능 50-80% 저하 |
| **JSON 조회** | SQL 문맥 내 통합 처리 | 별도 Aggregation Pipeline |
| **정합성** | 강한 정합성 유지 | eventual consistency 지향 |
| **운영 복잡도** | 단일 DB 클러스터 | 여러 저장소 간 일관성 관리 필요 |

➡ **원장 데이터가 존재하는 서비스에서는 MongoDB를 주 저장소로 두는 것이 부적합**하다.
정합성 비용을 MongoDB 위에서 애플리케이션 레벨로 구현해야 하기 때문이다.

***

## 4. PostgreSQL 단독 구조의 한계와 문제 정의

PostgreSQL은 **Record**에는 최적이지만,
모든 데이터를 책임지게 하면 구조적 문제가 발생한다.

### 4.1 실시간 위치·세션 데이터 문제

- 초 단위 갱신 데이터도 동일하게 WAL, fsync 비용 발생
- 대부분의 데이터는 몇 초 뒤 의미 상실
- 정합성 검증이 불필요한데도 ACID 비용 지출

➡ **정합성 비용을 들여 저장할 가치가 없음**

***

### 4.2 좌표 로그(Trace) 문제

- 사용자 증가 시 하루 수억 건 좌표 발생 가능
- RDB에 그대로 저장 시 인덱스·스토리지 폭증
- 조회 가치는 극히 낮음 (산책 후 요약만 사용)

➡ Trace는 원장이 아닌 **분석용 데이터**로 별도 저장 필요

***

### 4.3 사용자 증가 시 수치 기반 변화 (DAU 150 → 1,700)

**가정**

- 위치 업데이트: 1초 1회
- 평균 산책 시간: 30분
- 동시 산책 사용자: DAU의 30%

| 단계 | DAU | 동시 산책 | 위치 업데이트/sec | PostgreSQL 부하 | Record TPS 여유 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **v1** | 150 | 45명 | 45 req/sec | ~5% | 14,950 TPS |
| **v2~v3** | 1,700 | 510명 | 510 req/sec | ~50% | 7,500 TPS |
| **v4** | 10,000 | 3,000명 | 3,000 req/sec | 300% ⚠️ | -0 TPS |

➡ **PostgreSQL WAL 한계(약 15,000 TPS)**를 고려하면,
**위치 업데이트를 Redis로 분리하지 않으면 Record 트랜잭션에 영향**을 준다.

v2~v3 단계부터 이 문제가 가시화되므로,
**실시간 데이터(State/Session)를 저장소 밖으로 분리**할 수 있는 기술이 필수가 된다.

***

### 4.4 이 단계에서 필요한 것 (정리)

| 요구 사항 | 설명 |
| :-- | :-- |
| **초고빈도 읽기/쓰기** | 실시간 위치·상태 업데이트 (초당 500+ 요청) |
| **낮은 지연** | UX 직접 영향 (100ms 이내) |
| **TTL 기반 수명** | 산책 종료 시 자동 폐기 |
| **단순 구조** | 복잡한 조인 불필요 (위치, 블록 ID, 사용자 ID만) |
| **RDB 보호** | Record 트랜잭션이 실시간 업데이트에 방해받지 않음 |

➡ 이 요구사항을 만족하는 저장소가 **Redis/Memcached**이다.

***

## 5. Redis 선택 이유 (상태 저장소 관점)

Redis는 이 서비스에서 **캐시가 아니라 상태 저장소**다.

- **State**: 실시간 위치·점유 상태
- **Session**: 산책 진행 상태 (TTL)
- **Derived**: 랭킹 캐시


### 5.1 Redis vs Memcached

| 비교 항목 | Redis | Memcached |
| :-- | :-- | :-- |
| **기본 성능** | Sub-ms, RPS 수십만~백만 | 비슷한 수준 |
| **데이터 구조** | Strings, Lists, Sets, Hashes, Sorted Sets 등 | Strings only |
| **TTL 관리** | 키별 정밀 TTL, 다양한 만료 정책 | 기능 제한적 |
| **영속성** | RDB/AOF 옵션 | 없음 (순수 캐시) |
| **Pub/Sub** | 내장 지원 | 미지원 |
| **분산 락** | Redisson 등으로 안정된 패턴 가능 | 직접 구현 어렵고 일반적이지 않음 |

Memcached는 **단순 캐시** 용도로는 여전히 유효하지만,
이 서비스는 다음이 필요하다:

- 복잡한 구조의 세션/상태 (예: 사용자별 현재 산책, 점유 중인 블록 집합 등)
- Sorted Set 기반 자동 정렬 랭킹
- 분산 환경에서의 락 제어
- 경우에 따라 RDB/AOF 기반 최소한의 복구 가능성

➡ 성능은 거의 비슷하지만, **기능·데이터 모델 측면에서 Redis가 압도적으로 유리**하므로,
**세션/상태/랭킹/락까지 한 번에 다루는 캐시/상태 저장소로 Redis를 선택**하는 것이 합리적이다.

### 5.2 Redis vs PostgreSQL (왜 State를 RDB가 아닌 Redis에 두는가)

외부 벤치마크 기준:

- **단순 읽기 속도**:
   - Redis: p50 ≈ 0.1ms
   - PostgreSQL: p50 ≈ 0.6~1ms
     → Redis가 약 **6~10배 빠름**
- **처리량**:
   - Redis: 수십만~백만 RPS
   - PostgreSQL: 수만 TPS 수준

PostgreSQL은 **ACID를 위해 WAL, fsync, 인덱스 유지 비용**이 들어간다.
이 **무거운 비용을 "몇 초 뒤면 버릴" 위치/세션 데이터에 쓰는 것은 낭비**이다.

➡ 실시간 State/Session은 Redis,
영속 Record는 PostgreSQL이라는 역할 분리가 **성능·비용·아키텍처 관점에서 자연스럽다.**

### 5.3 Redis 영속성 전략

Redis를 상태 저장소로 사용할 때 **데이터 손실 시나리오**를 대비해야 한다:

**RDB (스냅샷) 방식**

- 주기적 스냅샷 (예: 5분 간격)
- 장점: 빠른 재시작, 디스크 사용 효율적
- 단점: 스냅샷 사이 데이터 손실 가능 (5분 미만)

**AOF (Append-Only File) 방식**

- 모든 명령어를 로그로 기록 (fsync everysec)
- 장점: 최대 1초 손실, 복구 정밀
- 단점: 파일 크기 증가, 재시작 느림

**권장: AOF (everysec) + RDB (1시간) 혼용**

```yaml
Redis 설정:
  appendonly: yes
  appendfsync: everysec  # 초당 1회 동기화 (1초 손실 허용)
  save: "3600 1000"      # 1시간에 1000개 변경 시 스냅샷
```

이유: 세션/상태 데이터는 **일부 손실을 감수**하되,
**복구 시간을 줄이기 위해 RDB도 함께 사용**한다. 완전히 날리더라도 산책은 재시작 가능하기 때문이다.

***

## 6. Redis 및 실시간 계층 접근 방식 상세 비교

Redis를 도입하더라도
**모든 기능을 동일한 방식으로 처리할 필요는 없다.**
이 서비스에서는 **저장 / 동시성 제어**의 책임이 분리된다.

### 6.1 Spring Data Redis vs Redisson vs STOMP WebSocket 비교

| 구분 | Spring Data Redis (Lettuce) | Redisson |
| :-- | :-- | :-- |
| **핵심 역할** | 상태·세션·랭킹 저장 | 분산 락·경합 제어 | 
| **책임 범위** | **데이터 저장** | **원자성·동시성 보장** 
| **사용 대상** | State / Session / Derived | 블록 점유, 경합 구간 |
| **성능 특성** | 매우 빠름 (Sub-ms) | 상대적으로 느림 (락 추상화 비용) |
| **Redis 의존성** | 필수 | 필수 |
| **TTL 관리** | 직접 제어 | 가능 |
| **저장 여부** | Redis에 저장 | Redis에 저장 |
| **구현 복잡도** | 낮음 | 중간 |


***

### 6.2 Spring Data Redis (Lettuce) - 상태 저장소 역할

**Lettuce**는 Netty 기반 비동기 클라이언트로,
Spring Data Redis가 추상화를 제공하여 **고성능 + 코드 간결성**을 동시에 가져간다.

**주요 사용 사례:**

- **실시간 위치**: GeoOperations으로 좌표 저장 및 반경 검색

```java
redisTemplate.opsForGeo().add("locations", Point, member);
redisTemplate.opsForGeo().radius("locations", center, Distance);
```

- **산책 세션 상태**: 키 TTL을 이용한 자동 만료

```java
redisTemplate.opsForValue().set("session:" + walkId, sessionData, 
                                 Duration.ofMinutes(90));
```

- **랭킹 캐시**: Sorted Set으로 자동 정렬

```java
redisTemplate.opsForZSet().incrementScore("ranking", userId, points);
redisTemplate.opsForZSet().reverseRangeWithScores("ranking", 0, 99);
```


➡ **Lettuce는 기본 상태 저장소 역할을 하며, 반드시 필요한 기술이다.**

***

### 6.3 Redisson (분산 락 전용)

블록 점유/탈취처럼 **"동시에 여러 서버에서 같은 리소스를 경쟁적으로 변경하는 상황"**에는 분산 락이 필요하다.

```java
// 블록 점유 구간에만 사용
RLock lock = redisson.getLock("block:" + blockId);
try {
    if (lock.tryLock(100, 5000, TimeUnit.MILLISECONDS)) {
        // 한 사용자만 실행됨
        blockRepository.occupyBlock(blockId, userId);
    }
} finally {
    if (lock.isHeldByCurrentThread()) {
        lock.unlock();
    }
}
```

Redisson은:

- 재진입 가능 락, 공정 락, RedLock 패턴 등 **고수준 분산 락 API** 제공
- Watchdog을 통한 **자동 락 연장**으로, 긴 작업 시에도 안정성 확보
- Java 객체 맵, 캐시, 세마포어 등 다양한 동시성 구조 제공

**주의**: 모든 Redis 작업을 Redisson으로 감쌀 필요는 없다.
정말 **"한 명만 성공해야 하는 구간"에만 제한적으로 사용**하는 것이 성능·복잡도 측면에서 최적이다.

***

## 7. 기술 선택 기준 정리

- **Spring Data Redis (Lettuce)**
   - Redis를 상태 저장소로 사용하는 핵심 기술
   - 실시간 위치, 세션, 랭킹의 기본 접근 방식
   - **반드시 필요**
- **Redisson**
   - 여러 서버가 동시에 같은 리소스를 변경해야 할 때만 사용
   - 블록 점유·탈취 등 "한 명만 성공해야 하는 구간"에 한정
   - **문제가 명확해질 때 추가**

➡ 기본은 Lettuce, Redisson은 **실제 필요에 따라 점진적 추가**

***

## 8. 메시지(Message) 데이터 저장 전략

메시지는:

- 구조 변화 빈번
- 시간순 조회 다수
- 분석 가능성 존재

➡ PostgreSQL **JSONB**로 충분

### 8.1 JSONB가 적합한 이유

- **인덱싱 가능**: GIN 인덱스로 복잡한 JSON 쿼리 최적화
- **SQL 문맥 통합**: 정형 데이터와 혼합 쿼리 가능
- **트랜잭션 경계 유지**: 메시지와 특정 이벤트를 하나의 트랜잭션으로 처리

```sql
-- 챗봇 메시지 저장
CREATE TABLE chatbot_messages (
    id BIGSERIAL PRIMARY KEY,
    conversation_id UUID NOT NULL,
    user_id UUID NOT NULL,
    data JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- 인덱스: 사용자별 + 시간별
CREATE INDEX idx_messages_user_time 
    ON chatbot_messages (user_id, created_at DESC);

-- 인덱스: JSONB role 필터링
CREATE INDEX idx_messages_role 
    ON chatbot_messages USING GIN (data);

-- 신뢰도 기반 필터링
CREATE INDEX idx_messages_confidence 
    ON chatbot_messages USING GIN (data->'metadata');

-- 쿼리 예시
SELECT *
FROM chatbot_messages
WHERE user_id = :userId
  AND (data->>'role') = 'assistant'
  AND (data->'metadata'->>'confidence')::float > 0.8
ORDER BY created_at DESC
LIMIT 100;
```


### 8.2 왜 MongoDB를 쓰지 않았는가

| 대안 | 평가 | 선택하지 않은 이유 |
| :-- | :-- | :-- |
| **Redis** | 고속이지만 휘발성 | 메시지는 영구 보관 필수 |
| **MongoDB** | 유연한 스키마 | 정합성 + 트랜잭션 분리 비용 증가 |
| **Elasticsearch** | 강력한 검색 | v1~v3 규모에서 과도한 인프라 |
| **PostgreSQL JSONB** | 정합성 + 유연성 | ✅ 균형잡힌 선택 |

MongoDB를 별도로 두면:

- 별도 클러스터 운영 비용
- 트랜잭션 경계가 PostgreSQL / MongoDB 사이로 나뉘어 운영 복잡도 증가
- 작은 메시지 양을 위해 이 비용을 감수해야 함

➡ **v1~v3 규모에서는 PostgreSQL JSONB 하나로 처리하는 것이 가장 실용적**이다.

***

## 9. Trace 데이터(산책 좌표 로그) 확장 전략

Trace 데이터는:

- 산책 중 수집되는 **고빈도 좌표 로그**
- v1~v3에서는 **저장하지 않음** (요약만 사용)
- v4에서만:
   - 좌표를 **압축/샘플링**하여 파일 단위로 저장
   - DB에는 **메타데이터만 저장** (파일 위치, 해시, 통계 등)
   - 저장소는 **Object Storage(S3 등)**를 사용


### 9.1 Trace 미저장의 정당성

DAU 1만, 1초 간격 위치 수집 시:

- 하루 좌표 발생: 10,000 × 30분 × 60초 ≈ **1.8억 건**
- 연간 데이터: **6.57억 건**
- RDB 저장 시: 인덱스 포함 약 **2TB/year**

조회 가치:

- 대부분은 **산책 후 몇 시간만 의미 있음** (경로 회상, 스크린샷)
- 분석용으로는 **요약 통계만 필요** (총 거리, 평균 속도)
- 원본 좌표는 **거의 재조회되지 않음**

➡ **비용 대비 가치가 극히 낮으므로, v1~v3에서는 저장 금지**

### 9.2 v4: 선택적 Trace 저장

v4에서 기능 확장 시:

```
사용자 요청 → 산책 → Object Storage (압축된 파일)
                        ↓
                   메타데이터 (PostgreSQL)
                   - 파일 경로
                   - 파일 크기
                   - SHA256 해시
                   - 시작/종료 시각
```

**메타데이터 테이블:**

```sql
CREATE TABLE walk_traces (
    id BIGSERIAL PRIMARY KEY,
    walk_id BIGINT NOT NULL REFERENCES walks(id),
    s3_path VARCHAR NOT NULL,
    file_size BIGINT NOT NULL,
    file_hash VARCHAR NOT NULL,
    compressed_format VARCHAR,  -- 'zstd', 'gzip' 등
    created_at TIMESTAMP DEFAULT NOW()
);
```

이를 통해 **필요한 고객에게만 Trace 기능 제공**할 수 있다 (예: 프리미�m 기능).

***

## 11. 최종 정리

### 11.1 기술 계층 요약

| 계층 | 기술 | 역할 | 신뢰성 | 성능 |
| :-- | :-- | :-- | :-- | :-- |
| **원장** | PostgreSQL | Record / 집계 / 메시지 | 매우 높음 (ACID) | 중간 (15K TPS) |
| **상태** | Redis + Lettuce | State / Session / 랭킹 | 중간 (TTL) | 매우 높음 (900K RPS) |
| **동시성** | Redisson | 분산 락 | 높음 (Watchdog) | 중간 (락 오버헤드) |
| **전파** | STOMP WebSocket | 실시간 알림 | 높음 (브로커) | 매우 높음 (2.7M EPS) |
| **분석** | Object Storage | Trace 로그 | 높음 (내구성) | 낮음 (배치 처리) |


### 11.3 한 문장 정리

이 서비스는
**PostgreSQL로 원장의 정합성을, Redis로 실시간 상태의 속도를, STOMP로 전파의 시점성을
각각 책임지도록 설계**하여,
데이터 특성에 가장 자연스럽게 맞는 기술 스택을 구성했다.

***

## 12. 참고: 성능 기준 (외부 벤치마크)

| 항목 | 수치 |
| :-- | :-- |
| PostgreSQL Window Function (vs MySQL) | 4.7배 빠름 |
| PostgreSQL 공간 데이터 (vs MySQL) | 10배 이상 빠름 |
| PostgreSQL JSONB (vs MongoDB) | 18-30% 빠름 |
| Redis vs PostgreSQL 읽기 속도 | 6-10배 빠름 |
| Redis 처리량 | 893,000 RPS |
| Redis Memcached 멀티스레드 이점 | 30% 빠름 |
| WebSocket vs SSE | 비슷한 수준 (2.4M vs 2.7M EPS) |
| MongoDB 멀티문서 트랜잭션 성능 저하 | 50-80% 저하 |

