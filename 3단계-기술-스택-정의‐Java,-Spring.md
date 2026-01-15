# 기술 스택 정의

## 1. Spring Boot 프레임워크 비교 및 선정

### 주요 백엔드 프레임워크 비교

### 프레임워크 비교 표

| 특징 | Spring Boot (Java) | Node.js (Express/NestJS) | Django (Python) | Flask (Python) |
| --- | --- | --- | --- | --- |
| **언어** | Java | JavaScript/TypeScript | Python | Python |
| **타입 안정성** | 매우 강함 (정적 타입) | TypeScript 사용 시 강함 | 선택적 | 선택적 |
| **동시성 모델** | 멀티스레드 (가상 스레드) | 이벤트 루프 | 기본 동기 | 기본 동기 |
| **트랜잭션 관리** | 매우 강력 | 라이브러리 의존 | 기본 제공 | 수동 구성 |
| **도메인 모델링** | 매우 적합 | 보통 | 보통 | 어려움 |
| **성능 특성** | CPU + I/O 모두 안정적 | I/O 특화 | GIL 제약 | GIL 제약 |
| **확장성** | 매우 높음 | 높음 | 중간 | 낮음 |
| **구조 강제력** | 강함 | 약~중 | 중 | 매우 약함 |

## 1.1 Spring DI(Dependency Injection)와 AOP(Aspect-Oriented Programming)

---

### 1.1.1 의존성 주입(Dependency Injection)

### Spring Boot (Java)

**생성자 주입 (권장)**

```java
@Service
public class WalkService {
    private final UserRepository userRepository;

    public WalkService(
        UserRepository userRepository
    ) {
        this.userRepository = userRepository;
    }

    public User findUser(Long userId) {
        
        return userRepository.findById(userId)
                .orElseThrow(() -> new UserNotFoundException(userId));
    }
}
```
**테스트 예시**

```java
@Test
void createWalk_성공() {
    // given
    User user = User.builder().id(1L).name("홍길동").build();
    WalkRepository mockWalkRepo = mock(WalkRepository.class);
    UserRepository mockUserRepo = mock(UserRepository.class);
    NotificationService mockNotification = mock(NotificationService.class);

    when(mockUserRepo.findById(1L)).thenReturn(Optional.of(user));
    when(mockWalkRepo.save(any(Walk.class))).thenAnswer(i -> i.getArgument(0));

    // when
    WalkService service = new WalkService(
        mockWalkRepo,
        mockUserRepo,
        mockNotification
    );
    Walk result = service.createWalk(1L, new WalkRequest());

    // then
    assertNotNull(result);
    verify(mockNotification, times(1)).sendWalkStartNotification(any(), any());
}
```

---

### DI 비교 표

| 항목 | Spring Boot | NestJS | Django | Flask |
| --- | --- | --- | --- | --- |
| **DI 컨테이너** | 강력한 IoC | 있음 | 없음 | 없음 |
| **생명주기 관리** | 자동 | 자동 | 수동 | 수동 |
| **타입 안전성** | 컴파일 타임 | TypeScript | 힌트만 | 없음 |
| **테스트 용이성** | 매우 높음 | 높음 | 보통 | 보통 |
| **순환 참조 감지** | 컴파일 타임 | 런타임 | 없음 | 없음 |

**장점**

- **불변성**: final 키워드로 객체 상태 보장
- **테스트 용이성**: 생성자로 Mock 객체 주입 가능
- **명시성**: 의존성이 생성자에 명확히 드러남
- **컴파일 타임 안전성**: 순환 참조 조기 발견
---

### 1.1.2 AOP(Aspect-Oriented Programming) 비교

### Spring Boot (Java)

**선언적 트랜잭션**

```java
@Service
@Transactional
public class WalkService {

    // 메서드 실행 전후로 자동으로 트랜잭션 시작/커밋/롤백
    public Walk createWalk(Long userId, WalkRequest request) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(userId));

        Walk walk = Walk.create(user, request);
        Walk savedWalk = walkRepository.save(walk);

        // 예외 발생 시 자동 롤백
        notificationService.sendWalkStartNotification(user, savedWalk);
        return savedWalk;
    }
}
```

**커스텀 AOP - 로깅**

```java
@Aspect
@Component
public class LoggingAspect {

    @Around("@annotation(org.springframework.web.bind.annotation.GetMapping)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();

        Object result = joinPoint.proceed();

        long executionTime = System.currentTimeMillis() - start;
        log.info("{} executed in {} ms",
            joinPoint.getSignature().getName(), executionTime);

        return result;
    }
}
```
---

### AOP 비교 요약

| 항목 | Spring Boot | NestJS | Django | Flask |
| --- | --- | --- | --- | --- |
| **AOP 지원** | 완전 지원 | 인터셉터/가드 | 데코레이터 | 없음 |
| **선언적 트랜잭션** | @Transactional | 수동 | @transaction.atomic | 수동 |
| **포인트컷** | 강력 | 제한적 | 없음 | 없음 |
| **위빙 시점** | 다양 (컴파일/로드/런타임) | 런타임만 | 런타임만 | 없음 |
| **코드 간결성** | 매우 높음 | 보통 | 보통 | 낮음 |

**AOP 장점**

- 비즈니스 로직과 횡단 관심사 완전 분리
- 선언적 방식으로 간결
- 컴파일 타임/로드 타임 위빙 가능

---

### DI와 AOP가 프로젝트에 미치는 영향

### 유지보수성

**Spring Boot**

- 비즈니스 로직과 인프라 로직 완전 분리
- 로깅, 트랜잭션, 권한 체크 등을 어노테이션으로 관리
- 코드 중복 최소화

**다른 프레임워크**

- 횡단 관심사가 비즈니스 로직에 섞임
- 변경 시 여러 곳 수정 필요

### 테스트 용이성

**Spring Boot**

```java
@Test
void createWalk_트랜잭션_롤백_테스트() {
    // Mock 객체 주입으로 단위 테스트 쉬움
    WalkService service = new WalkService(
        mockWalkRepo,
        mockUserRepo,
        mockNotification
    );

    // @Transactional 덕분에 자동 롤백
    assertThrows(RuntimeException.class, () -> {
        service.createWalk(999L, new WalkRequest());
    });
}
```

**다른 프레임워크**

- 수동 트랜잭션 관리 → 테스트마다 setup/teardown 필요
- 전역 상태 의존 → 테스트 간 격리 어려움

### 확장성

**Spring Boot**

- 새로운 횡단 관심사 추가 시 Aspect 하나만 작성
- 기존 코드 수정 불필요

**다른 프레임워크**

- 모든 메서드에 데코레이터 또는 수동 코드 추가 필요

---

## Spring Boot 선택 이유

### 결론: Spring Boot가 본 프로젝트에 적합한 이유

**사용자 · 산책 · 기록 · 영역** 등 다수의 도메인 엔티티가 긴밀하게 연결된 구조를 가진 서비스
이에 따라 데이터 정합성과 트랜잭션 관리가 중요하며, V2, V3 단계의 기능 확장과 장기적인 유지보수를 고려한 구조적 안정성이 요구된다. 
이러한 요구사항을 충족하기 위해 **Spring Boot**를 메인 백엔드 프레임워크로 선택

---

### 1) 강한 구조화와 명확한 계층 분리

Spring Boot는 애플리케이션을  
**Controller / Service / Repository** 계층으로 명확히 분리하는 구조를 기본 전제로 한다.

- 요청 처리 로직과 비즈니스 로직의 분리
- 도메인 규칙이 Controller 계층으로 침투하는 것을 방지
- 데이터 접근 방식 변경 시 상위 계층에 영향 최소화

이를 통해 도메인 로직이 복잡해지더라도  
**전체 구조의 가독성과 일관성을 유지할 수 있다.**

---

### 2) 트랜잭션 및 데이터 관리에 강점

본 서비스에서는 산책 종료 시 다음 작업들이 하나의 논리적 단위로 처리되어야 한다.

- 산책 기록 저장
- 블록 점유 결과 확정
- 랭킹 및 기여도 반영

Spring Boot는 다음과 같은 강점을 제공한다.

- 선언적 트랜잭션 관리(`@Transactional`)
- JPA 기반의 일관된 데이터 접근 방식
- 트랜잭션 경계를 코드 수준에서 명확히 표현 가능

이를 통해 부분 성공이나 중간 실패로 인한 **데이터 불일치를 구조적으로 방지할 수 있다.**

---

### 3) AOP + DI를 통한 복잡한 도메인 관리

#### 3-1) 복잡한 도메인 로직 대응

- 사용자, 산책, 기록, 영역 간 관계가 복잡
- 여러 서비스가 동일한 도메인과 리포지토리를 공유

Spring의 **DI(Dependency Injection)** 를 통해 의존성을 명시적으로 관리하고,  
**AOP(Aspect-Oriented Programming)** 를 활용해 트랜잭션과 같은 횡단 관심사를 비즈니스 로직에서 분리할 수 있다.

이를 통해:
- 핵심 도메인 로직은 “무엇을 할 것인가”에만 집중
- 인프라 관련 로직은 프레임워크가 담당

---

#### 3-2) 장기 유지보수와 확장성

V2, V3 확장 과정에서는 다음과 같은 요소들이 추가될 수 있다.

- 실시간 처리 로직
- 집계 및 랭킹 계산
- 외부 시스템 및 AI 분석 연동

Spring의 AOP 기반 구조는:
- 로깅, 트랜잭션, 보안 등 횡단 관심사를 한 곳에서 관리 가능
- 기능 확장 시 기존 비즈니스 로직의 수정 범위를 최소화

즉, **기능이 늘어나더라도 구조적 복잡도가 급격히 증가하지 않는 설계**를 가능하게 한다.

---

### 4. 테스트 용이성과 안정성

Spring Boot는 테스트 환경에서도 강점을 가진다.

- 생성자 주입 기반 DI로 Mock 객체 주입이 용이
- `@Transactional`을 활용한 테스트 데이터 자동 롤백
- 비즈니스 로직 단위 테스트와 통합 테스트의 명확한 분리

이를 통해:
- 기능 추가 및 리팩토링 시 안정성 확보
- 장기 프로젝트에서 회귀 버그 발생 위험 감소

---

## 2. Spring Boot 3.5.x vs 4.0.x 비교

### 2.1 버전 성격 차이

| 항목 | Spring Boot 3.5.x | Spring Boot 4.0.x |
| --- | --- | --- |
| **성격** | 안정화된 최신 3.x | 차세대 기준선 |
| **Java 기준** | Java 17+ | Java 17+ (21/25 사용 전제) |
| **구조** | 기존 자동 설정 | 자동 설정 모듈화 |
| **레거시** | 일부 유지 | 대규모 정리 |
| **목적** | 기존 서비스 유지 | 신규 프로젝트 장기 운용 |

### 2.2 Spring Boot 4.0 주요 변경사항

### 1) 자동 설정 완전 모듈화

**변경 전 (Spring Boot 3.x)**

```
spring-boot-autoconfigure (단일 거대 JAR)
├── 모든 자동 설정 클래스 포함
├── 사용하지 않는 설정도 클래스패스에 존재
└── 시작 시 전체 스캔 필요
```

**변경 후 (Spring Boot 4.0.X)**

```
spring-boot-autoconfigure-web (모듈화)
spring-boot-autoconfigure-data-jpa
spring-boot-autoconfigure-security
spring-boot-autoconfigure-actuator
...
└── 필요한 모듈만 의존성 추가
```

**성능 개선 지표**

| 항목 | Spring Boot 3.5 | Spring Boot 4.0 | 개선율 |
| --- | --- | --- | --- |
| **시작 시간** | 2.5초 | 1.8초 | 28% 향상 |
| **클래스패스 스캔 시간** | 800ms | 450ms | 44% 단축 |
| **메모리 사용량 (유휴)** | 320MB | 250MB | 22% 절감 |
| **JAR 크기** | 45MB | 32MB | 29% 축소 |
| **컨테이너 이미지** | 380MB | 280MB | 26% 축소 |

**실제 영향**

- **마이크로서비스**: 10개 서비스 → 메모리 700MB 절감
- **컨테이너 배포**: 빌드 시간 15-20% 단축
- **개발 환경**: IDE 인덱싱 속도 개선

---

### 2) GraalVM 네이티브 이미지 강화

**AS-IS (Spring Boot 3.x)**

```java
// 리플렉션 힌트를 수동으로 등록해야 함
@Configuration
@ImportRuntimeHints(MyHints.class)
public class MyConfig {
    // ...
}

class MyHints implements RuntimeHintsRegistrar {
    @Override
    public void registerHints(RuntimeHints hints, ClassLoader classLoader) {
        hints.reflection().registerType(MyClass.class,
                MemberCategory.INVOKE_DECLARED_CONSTRUCTORS);
    }
}
```

**TO-BE (Spring Boot 4.0)**

```java
// 자동으로 AOT 메타데이터 생성
@Configuration
public class MyConfig {
    @Bean
    public MyService myService() {
        return new MyService(); // 자동으로 네이티브 힌트 생성
    }
}
```

**네이티브 이미지 성능 비교**

| 항목 | JVM 모드 | Native 3.x | Native 4.0 | 개선율 |
| --- | --- | --- | --- | --- |
| **시작 시간** | 4.2초 | 0.8초 | 0.5초 | 37% 향상 |
| **메모리 사용** | 450MB | 120MB | 85MB | 29% 절감 |
| **이미지 크기** | N/A | 95MB | 68MB | 28% 축소 |
| **빌드 시간** | N/A | 180초 | 135초 | 25% 단축 |
| **처리량 (req/s)** | 12,500 | 11,200 | 11,800 | 5% 향상 |

**실제 사용 사례**

- **서버리스**: 콜드 스타트 500ms → Lambda 비용 40% 절감
- **컨테이너**: Pod 시작 시간 단축으로 Auto-scaling 반응 속도 3배 향상

---

### 3) Null 안전성 (JSpecify)

**AS-IS (Spring Boot 3.x)**

```java
public class UserService {
    // null 가능 여부가 불명확
    public User findUser(String id) {
        return userRepository.findById(id).orElse(null);
    }

    public void updateUser(User user) {
        // user가 null인지 런타임에만 확인 가능
        if (user == null) {
            throw new IllegalArgumentException();
        }
        userRepository.save(user);
    }
}
```

**TO-BE (Spring Boot 4.0)**

```java
import org.jspecify.annotations.Nullable;
import org.jspecify.annotations.NonNull;

public class UserService {
    // 컴파일 시점에 null 가능성 명시
    public @Nullable User findUser(@NonNull String id) {
        return userRepository.findById(id).orElse(null);
    }

    public void updateUser(@NonNull User user) {
        // IDE와 컴파일러가 null 체크 강제
        userRepository.save(user);
    }
}
```

**효과**

- **컴파일 시점**: NullPointerException 사전 방지
- **IDE 지원**: 경고 표시로 실수 예방
- **문서화**: API 계약이 명확해짐

---

### 4) API 버전 관리

**AS-IS (수동 구현)**

```java
@RestController
public class UserController {
    @GetMapping("/api/v1/users/{id}")
    public UserV1 getUserV1(@PathVariable String id) {
        return userService.findUserV1(id);
    }

    @GetMapping("/api/v2/users/{id}")
    public UserV2 getUserV2(@PathVariable String id) {
        return userService.findUserV2(id);
    }
}
```

**TO-BE (Spring Boot 4.0 내장 지원)**

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/{id}")
    @ApiVersion("1")
    public UserV1 getUserV1(@PathVariable String id) {
        return userService.findUserV1(id);
    }

    @GetMapping("/{id}")
    @ApiVersion("2")
    public UserV2 getUserV2(@PathVariable String id) {
        return userService.findUserV2(id);
    }
}

// 호출 방법
// 경로: /api/v1/users/123
// 쿼리: /api/users/123?version=1
// 헤더: X-API-Version: 1
```

---

### 5) HTTP 서비스 클라이언트 자동 구성

**AS-IS (RestTemplate / WebClient)**

```java
@Service
public class UserClient {
    private final RestTemplate restTemplate;

    public UserClient(RestTemplateBuilder builder) {
        this.restTemplate = builder.build();
    }

    public User getUser(String id) {
        return restTemplate.getForObject(
                "<https://api.example.com/users/>" + id,
                User.class
        );
    }

    public void createUser(User user) {
        restTemplate.postForObject(
                "<https://api.example.com/users>",
                user,
                Void.class
        );
    }
}
```

**TO-BE (Spring Boot 4.0 @HttpExchange)**

```java
// 인터페이스만 정의
@HttpExchange("<https://api.example.com>")
public interface UserClient {

    @GetExchange("/users/{id}")
    User getUser(@PathVariable String id);

    @PostExchange("/users")
    void createUser(@RequestBody User user);

    @DeleteExchange("/users/{id}")
    void deleteUser(@PathVariable String id);
}

// 자동 구성으로 빈 등록
@Configuration
public class ClientConfig {
    @Bean
    public UserClient userClient(HttpServiceProxyFactory factory) {
        return factory.createClient(UserClient.class);
    }
}
```

**장점**

- 보일러플레이트 코드 80% 감소
- 타입 안전성 보장
- OpenAPI 스펙과 일관성 유지

### 2.3 Spring 4.0.1 선택 이유
- 자동 설정 모듈화: WebSocket·Redis·JPA만 사용 → 불필요한 클래스 로딩 제거로 메모리 사용량 감소
- 연결 수 증가에 유리: 지속 연결(WebSocket) 중심 서비스에서 유휴 메모리·초기화 비용 최소화
- API 확장 안정성: v1(DAU 100) → v2(DAU 1700) 확장 시 API 버전 충돌·계약 오류 방지
- 런타임 안정성: Null 안전성(JSpecify)으로 실시간·비동기 코드에서 NPE 사전 차단
- 컨테이너 친화적: 이미지 크기·시작 시간 감소 → 오토스케일링, 재시작 비용 감소

---

## 3. Java 버전 선택: 17 vs 21 vs 25

### 3.1 Java LTS 버전 비교

| 항목 | Java 17 | Java 21 | Java 25 |
| --- | --- | --- | --- |
| **출시** | 2021 | 2023 | 2025 |
| **LTS** | O | O | O |
| **동시성** | 플랫폼 스레드 | 가상 스레드 | 가상 스레드 |
| **GC** | G1, ZGC | Generational ZGC | ZGC + Gen Shenandoah |
| **성숙도** | 매우 높음 | 높음 | 중간 |
| **Spring Boot 4.0** | 가능 | 권장 | 최적 |

### Java 버전별 주요 GC 전략

| Java | 주요 GC | 특징 | 권장 사용 사례 |
| --- | --- | --- | --- |
| **17** | G1 GC | 균형잡힌 성능 | 일반적인 웹 애플리케이션 |
| **21** | G1 / Generational ZGC | Ultra-low latency | 고동시성, 지연 민감 |
| **25** | ZGC / Gen Shenandoah | 최고 성능 | 차세대 고성능 요구 |

### 3.2 Java 21을 기본 선택으로 둔 이유

### Virtual Threads (Project Loom)
**Virtual Threads(Project Loom)** 는 Java 21부터 정식 도입된 경량 스레드 모델로,  
기존의 OS 스레드(Platform Thread)와 달리 **JVM이 관리하는 사용자 수준 스레드**다.  
Virtual Thread는 생성·전환 비용이 매우 낮아 수만~수십만 개의 동시 작업을 효율적으로 처리할 수 있으며,  
특히 **I/O 대기 시간이 많은 서버 애플리케이션**에서 스레드 부족 문제를 구조적으로 해결한다.

### Virtual Threads 성능 벤치마크

### 동시 요청 처리 성능

| 동시 요청 수 | Platform Threads | Virtual Threads | 개선율 |
| --- | --- | --- | --- |
| **1,000** | 25초, 600MB | 3초, 200MB | 8.3배 빠름, 3배 메모리 절감 |
| **10,000** | OOM 실패 | 5초, 350MB | 처리 가능 vs 불가능 |
| **100,000** | N/A | 12초, 800MB | 대규모 동시성 가능 |

### I/O 바운드 워크로드 (실제 Spring Boot 애플리케이션)

| 지표 | Platform Threads | Virtual Threads | 개선율 |
| --- | --- | --- | --- |
| **처리량 (req/s)** | 5,410 | 8,898 | 64% 향상 |
| **평균 지연 시간** | 448ms | 319ms | 29% 단축 |
| **메모리 사용량** | 2.2GB | 1.4GB | 36% 절감 |
| **CPU 사용률** | 70% | 60% | 14% 효율 개선 |
| **최대 동시 연결** | 2,000 | 100,000+ | 50배 증가 |

### CPU 바운드 워크로드

| 지표 | Platform Threads | Virtual Threads | 차이 |
| --- | --- | --- | --- |
| **처리량 (req/s)** | 8,204 | 8,153 | 거의 동일 (-0.6%) |
| **평균 지연 시간** | 121ms | 118ms | 미미한 개선 (2.5%) |
| **CPU 사용률** | 94% | 93% | 거의 동일 |

**결론**: 
- Virtual Threads는 **I/O 바운드 작업에서 극적인 성능 향상**, CPU 바운드에서는 유사한 성능 유지

### 주의사항

- Cpu bound 작업에는 비효율적임
- 생성비용이 작기 때문에 스래드 풀을 만드는 행위 자체가 낭비가 될 수 있음
  - 필요할 때마다 생성 후 GC에 의해 소멸되도록 하는게 좋음

---

### 3.3 GC(Garbage Collector)

### Java 21 Generational ZGC 성능

**Generational ZGC vs Non-Generational ZGC**

| 지표 | Non-Gen ZGC | Generational ZGC | 개선율 |
| --- | --- | --- | --- |
| **메모리 사용량** | 4.0GB | 1.0GB | 75% 감소 |
| **처리량 (ops/s)** | 2,500 | 10,000 | 4배 증가 |
| **GC 정지 시간** | <1ms | <1ms | 동일 (ultra-low) |
| **GC 빈도** | 높음 | 낮음 | 3배 감소 |
| **CPU 오버헤드** | 15% | 8% | 47% 감소 |

**G1 GC vs ZGC (Generational) - Java 21**

| 지표 | G1 GC | ZGC (Gen) | 비교 |
| --- | --- | --- | --- |
| **평균 응답 시간** | 15ms | 8ms | ZGC 47% 빠름 |
| **P99 지연 시간** | 120ms | 12ms | ZGC 90% 개선 |
| **처리량** | 10,200 req/s | 10,000 req/s | G1이 약간 우세 (2%) |
| **GC 정지 시간** | 수십 ms | <1ms | ZGC 압도적 우위 |
| **메모리 사용량** | 1.8GB | 2.0GB | G1이 10% 적음 |
| **GC 시간** | 8% | 3% | ZGC 62% 감소 |

**선택 기준**

- **일반적인 웹 애플리케이션**: G1 GC (안정성, 균형)
- **지연 시간 민감 (금융, 게임)**: ZGC (ultra-low latency)
- **고동시성 (수만 동시 연결)**: ZGC + Virtual Threads

---
**ZGC?**
- ZGC : 
  - 초저지연을 목표로 설계된 완전한 동시 GC
  - 애플리케이션이 실행되는 동안 새로운 객체를 할당, 도달할 수 없는 객체를 스캔하고 힙을 압축하는 등의 작업을 수행
  - 애플리케이션이 사용할 수 있는 CPU 리소스를 ZGC가 사용해 애플리에이션 처리량이 줄어듬
  - 모든 객체를 구분하지 않고 함께 저장해 각 GC 주기에 모든 객체를 수집한다는 단점


- Generational ZGC
  - Heap을 Young / Old 두 세대로 나눔
    - 객체가 처음 할당 -> Young Generation에 배치 -> 높은 빈도의 GC
    - 객체가 오래 지속 -> Old Generation으로 승격 -> 낮은 빈도의 GC
  - 이로 인해 불필요한 전체 힙 스캔을 제거하고 GC 빈도 및 CPU 사용량이 대폭 감소

---

### 3.4 Java + Spring 버전 선택

**Java 21 + Spring Boot 4.0.1**

- **실시간·고동시성 서비스에 적합한 런타임 기준선**
    - 산책 중 위치 업데이트, 블록 점유 이벤트 등으로 **동시에 많은 연결을 장시간 유지**하는 서비스 특성상 스레드 모델과 GC는 서비스 품질에 직접적인 영향을 미침


- **Virtual Threads를 통한 I/O 바운드 처리 효율 극대화**
    - 댕동여지도는 WebSocket 기반으로
        - 위치 전송
        - 상태 변경 이벤트
        - 블록 점유 요청
          등 **네트워크 I/O 중심 작업이 지속적으로 발생**
    - Virtual Threads는
        - 스레드 생성/전환 비용을 최소화하고
        - 동시 연결 수 증가 시에도 서버 자원 소모를 선형적으로 억제
    - “동시 사용자 증가 → 스레드 고갈” 문제를 구조적으로 완화


- **Generational ZGC를 통한 지연 시간 안정성 확보**
    - 실시간 서비스 특성상 GC로 인한 짧은 지연도 UX에 직접적인 영향
    - Generational ZGC는 초저지연(<1ms) 특성을 유지하면서 WebSocket 메시지, 세션 객체 등 **단명 객체가 많은 워크로드**에 최적화
    - 산책 중 위치/상태 이벤트 처리 시 **지연 시간 변동 폭을 최소화**


- **Spring Boot 4.0.1 선택 이유**
    - 신규 프로젝트 기준선으로 설계된 버전
    - 자동 설정 모듈화, AOT/GraalVM 친화 구조로 **컨테이너 기반 배포 및 장기 유지에 유리**
    - Java 21을 전제로 한 런타임·빌드 최적화가 자연스럽게 적용됨

---

## 4. 전반적인 Spring Boot 기술 스택

| 영역 | 최종 선택 | 주요 대안 | 이 프로젝트에 적합한 이유 |
| --- | --- | --- | --- |
| Web API | spring-boot-starter-web | WebFlux-only, RSocket-only | REST + WebSocket 혼합 구조를 가장 무난하게 구성 가능 |
| 실시간 통신 | Spring WebSocket + STOMP | RSocket, 단순 WebSocket 핸들러 | pub/sub 구조를 STOMP로 표준화된 형태로 구현 가능 |
| 인증/인가 | Spring Security + OAuth2 Resource Server (JWT) | 세션 기반 Security, 커스텀 필터 | REST와 WebSocket을 같은 JWT로 보호하고 stateless 설계 |
| 데이터 접근 | Spring Data JPA | MyBatis, jOOQ | 도메인 모델 중심 설계와 추상화된 리포지토리 구조에 적합 |
| 테스트 | spring-boot-starter-test | JUnit/Mockito 개별 추가 | Spring 통합 테스트에 최적화된 기본 구성 |

---

## 5. 실시간 통신: WebSocket vs Polling vs SSE vs RSocket

### 5.1 기술 비교 표

| 기술 | WebSocket (STOMP) | HTTP Polling | Long Polling | SSE |
| --- | --- | --- | --- | --- |
| 통신 방향 | 양방향 | 클라이언트 → 서버 | 클라이언트 → 서버 | 서버 → 클라이언트 |
| 연결 방식 | 지속 연결 | 매 요청마다 | 요청 유지 후 응답 | 지속 연결 |
| 이벤트 빈도 적합 | 높음 (초당 여러 번) | 낮음 | 중간 | 중간 |
| 프로토콜 | WS + STOMP pub/sub | HTTP | HTTP | HTTP |
| Spring 지원 | `spring-websocket` + `spring-messaging` | `spring-web` | `spring-web` | `SseEmitter` |
| 브라우저 호환성 | 매우 좋음 (SockJS 폴백) | 100% | 100% | 좋음 |
| 구현 난이도 | 중간 | 낮음 | 중간 | 중간 |
| 네트워크 효율 | 효율적 (단일 연결) | 비효율 (매 요청마다 오버헤드) | 상대적 비효율 | 효율적 |

### 5.2 프로젝트 요구사항별 선택

| 요구사항 | 선택                             | 이유                            |
| --- |--------------------------------|-------------------------------|
| 산책 중 실시간 위치 전송 | WebSocket + STOMP              | 양방향 고빈도 이벤트를 표준 구조로 처리 가능     |
| 블록 점유/탈취 이벤트 전파 | WebSocket + STOMP              | 주변 사용자에게 즉시 브로드캐스트, 단일 연결 활용  |
| 주변 블록 상태 업데이트 | WebSocket                      | 변화 발생 시에만 푸시, 효율적             |
| 초기 프로필/블록 조회 | REST (HTTP)                    | 단순 요청/응답 패턴, CRUD에 최적         |
| AI 분석 진행률 | Polling(v2), WebSocket/SSE(v3) | 2~3초 주기 Polling으로 구현 후 고도화 예정 |

**결론**:

댕동여지도의 서비스 특성은 다음과 같다
- 산책 중 사용자의 위치가 **초 단위로 갱신**
- 블록 점유/탈취 이벤트가 **즉시 주변 사용자에게 전파**
- 서버 → 클라이언트 **푸시 기반 업데이트가 핵심**
- 단순 조회가 아니라 **상태 변화 중심 이벤트 스트림**

Spring WebSocket + STOMP 조합으로 다음과 같은 효과를 기대할 수 있어 사용한다.

- **지속 연결**
   - 산책 시작부터 종료까지 하나의 연결 유지
   - 위치/상태 이벤트를 매번 HTTP 요청으로 보낼 필요 없음
- **양방향 통신**
   - 클라이언트 → 서버: 위치 전송, 점유 요청
   - 서버 → 클라이언트: 블록 점유 결과, 주변 상태 변경 알림
- **이벤트 기반 구조**
   - “변화가 있을 때만 전송”
   - 불필요한 폴링 제거 → 네트워크·서버 부하 감소

---

## 6. 인증/인가: OAuth2 + JWT vs 세션 기반

### 6.1 비교 표

| 항목 | OAuth2 + JWT (Resource Server) | 전통 세션 기반 (JSESSIONID) |
| --- | --- | --- |
| 상태 관리 | 서버 stateless (토큰만 검증) | 서버가 세션 저장소 유지 필요 |
| 확장성 | 높음 (인스턴스 수평 확장 쉬움) | 세션 공유/스티키 세션 필요 |
| 클라이언트 종류 | 모바일/웹/Native 앱 모두 동일 패턴 | 주로 브라우저 쿠키에 최적화 |
| WebSocket 핸드셰이크 | JWT를 헤더/쿼리로 보내 검증 | 세션 쿠키/헤더를 별도 매핑 필요 |
| Spring 설정 | `spring-boot-starter-oauth2-resource-server` | Security 세션 전략 설정 |
| 외부 OAuth2/소셜 로그인 | 표준 플로우와 자연스러운 연동 | 추가 커스텀 작업 많음 |
| 토큰 만료/로그아웃 | 토큰 블랙리스트 또는 만료 시간으로 관리 | 서버 세션 삭제 |

**OAuth2 + JWT 선택 이유**:

- REST와 WebSocket을 **같은 JWT 토큰으로 보호** 가능
- 모바일 앱/웹 클라이언트 모두 동일한 인증 흐름
- 서버는 **stateless**이므로 인스턴스 수평 확장에 유리

---

## 7. Web 레이어: Spring MVC vs Spring WebFlux vs RSocket

### 7.1 비교 표

| 항목 | Spring MVC (`starter-web`) | Spring WebFlux (`starter-webflux`) |
| --- | --- | --- |
| 프로그래밍 모델 | 블로킹, 스레드당 요청 1개 | 논블로킹, 이벤트 루프 |
| 코드 스타일 | 전통적 @RestController, Service | 리액티브 체인 (Mono/Flux) |
| 학습 난도 | 낮음 (익숙함) | 높음 (리액티브 개념) |
| Virtual Threads 궁합 | 매우 좋음 (블로킹을 싸게 만듦) | 장점이 일부 중복됨 |
| WebSocket 지원 | STOMP, SockJS, 핸들러 (충분) | WebFlux WebSocket/RSocket |
| 생태계 | 가장 넓음 (대부분 라이브러리 지원) | 점점 성장 중 |

### 7.2 고동시성 성능 비교

| 시나리오 | MVC + Virtual Threads | WebFlux |
| --- | --- | --- |
| 10,000 동시 HTTP 요청 | 매우 효율적 | 동등 |
| I/O 바운드 작업 | 뛰어남 | 뛰어남 |
| CPU 바운드 작업 | 뛰어남 | 보통 |
| 메모리 사용 | 낮음 (가상 스레드) | 낮음 |
| 학습곡선 | 낮음 | 높음 |

### 7.3 이 프로젝트 선택

**지금 단계**: `spring-boot-starter-web` (Spring MVC) + Virtual Threads

이유:

1. Java 21 Virtual Threads를 사용할 때, "블로킹 MVC + 가상 스레드" 조합이 이미 고동시성 문제를 해결(Netflix 경우도 WebFlux -> MVC + Virtual Thread로 전환)
2. WebFlux의 복잡도를 감수할 이유가 없음
3. 기존 Spring 생태계 (JPA, Security 등)와 좋은 호환성

---

## 8. 데이터 접근: ORM vs SQL Mapper (JPA vs MyBatis)

### 8.1 개념 정리

| 구분 | ORM (JPA/Hibernate) | SQL Mapper (MyBatis) |
| --- | --- | --- |
| 핵심 아이디어 | 객체(Entity)를 기준으로 테이블과 매핑 | **SQL**을 기준으로 자바 메서드와 매핑 |
| 작성 단위 | 엔티티 클래스 + 리포지토리 인터페이스 | SQL(Mapper XML/어노테이션) + Mapper 인터페이스 |
| SQL 제어 | 프레임워크가 SQL 자동 생성 (필요 시 native) | 개발자가 SQL 100% 직접 작성 |
| 설계 관점 | 객체지향/도메인 모델 중심 설계 | 데이터베이스/쿼리 중심 설계 |
| 추상화 수준 | 높음 (DB 독립성/캐시/지연로딩 제공) | 낮음 (DB 특화 SQL 적극 활용 가능) |

---

### 8.2 JPA vs MyBatis 비교

| 관점 | JPA (Spring Data JPA) | MyBatis |
| --- | --- | --- |
| 개발 생산성 | CRUD 자동화, 메서드 이름만으로 쿼리 생성, 코드 양 적음 | SQL을 직접 작성해야 해서 코드/SQL 양 많음 |
| 쿼리 복잡도 | 단순/중간 난이도 쿼리에 강함, 복잡 리포트성 쿼리는 다소 불편 | 복잡한 조인/통계/리포트 쿼리에 강함 |
| 성능 튜닝 | 자동 생성 SQL이 대부분 충분, 필요 시 native 사용 | 처음부터 직접 튜닝된 SQL 작성 가능 |
| 러닝 커브 | ORM 개념/영속성 컨텍스트/지연로딩 등 이해 필요 | SQL에 익숙하면 진입장벽 낮음 |
| 유지보수 | 도메인 모델 중심, 객체 그래프/연관관계 표현에 유리 | 테이블/쿼리 위주, 도메인 모델과 괴리 생기기 쉬움 |
| DB 의존성 | 비교적 낮음 (다른 DB로 전환 쉬움) | 사용하는 SQL에 따라 DB 의존성 높음 |
| 이 프로젝트 도메인 적합성 | 유저, 산책, 블록, 랭킹 등 **도메인 개념 중심** 설계에 적합 | 특정 화면/리포트용 **고난도 SQL**이 많을 때 보조로 적합 |

---

### 8.3 코드 스타일 비교

### JPA (Spring Data JPA)

```java
@Entity
public class Block {

    @Id @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private User owner;

    private boolean occupied;
    private LocalDateTime occupiedAt;

    // 연관 메서드, 도메인 로직 등...
}
```

```java
public interface BlockRepository extends JpaRepository<Block, Long> {

    // 메서드 이름만으로 쿼리 생성
    List<Block> findByOwnerId(Long ownerId);

    // 커스텀 JPQL
    @Query("select b from Block b where b.occupied = true and b.occupiedAt > :from")
    List<Block> findRecentlyOccupied(@Param("from") LocalDateTime from);
}
```

### MyBatis

```java
@Mapper
public interface BlockMapper {

    List<Block> findByOwnerId(@Param("ownerId") Long ownerId);

    List<Block> findRecentlyOccupied(@Param("from") LocalDateTime from);
}
```

```xml
<!-- BlockMapper.xml -->
<select id="findByOwnerId" resultType="Block">
    SELECT id, owner_id, occupied, occupied_at
    FROM blocks
    WHERE owner_id = #{ownerId}
</select>

<select id="findRecentlyOccupied" resultType="Block">
    SELECT id, owner_id, occupied, occupied_at
    FROM blocks
    WHERE occupied = TRUE
      AND occupied_at > #{from}
</select>
```

### 8.5 결론

프로젝트 특성 정리

- 유저, 산책 기록, 블록(타일), 랭킹 등 **명확한 도메인 개념**이 존재
- CRUD + 조건 검색 + 랭킹/집계 정도의 **일반적인 웹 서비스 패턴**
- 실시간은 WebSocket에서 처리하고, DB는 **주로 상태 저장·조회 역할**

이런 조건에서는:

1. **기본 선택: Spring Data JPA (ORM)**
    - 도메인 모델(산책, 블록, 유저)을 **엔티티로 표현**하고, 연관관계/비즈니스 규칙을 코드에 녹이기 좋음
    - 반복적인 CRUD/조회 코드를 빠르게 작성 가능
    - 추후 DB 교체(예: PostgreSQL ↔ 다른 RDB) 시에도 영향이 적음
   


2. **보조 선택(옵션): 특정 일부 쿼리에 JPQL, JDBC Template 추가**
   - 매우 복잡한 랭킹/통계용 쿼리
   - 대량 데이터를 삽입하는 경우

---

## 9. 기타 핵심 Spring 라이브러리

### 9.1 Bean Validation

```java
public class CreateWalkRequest {
    @NotBlank(message = "산책 이름은 필수입니다")
    private String walkName;

    @Min(value = 0, message = "거리는 0 이상이어야 합니다")
    private double distance;

    @Future(message = "시작 시간은 미래여야 합니다")
    private LocalDateTime startTime;
}
```

```java
@PostMapping("/walks")
public ResponseEntity<Walk> createWalk(
    @Valid @RequestBody CreateWalkRequest request
) {
    return ResponseEntity.ok(walkService.createWalk(request));
}
```

라이브러리: `spring-boot-starter-validation`

Bean Validation을 사용하면:
- 입력 검증 규칙이 DTO에 선언적으로 명시되어 문서 역할을 겸함
- 서비스 로직에서 반복적인 null/범위 체크 제거
- 모든 요청에 대해 일관된 검증 정책 적용 가능


### 9.2 로깅

Spring Boot는 기본으로 SLF4J + Logback 포함:

```java
private static final Logger log = LoggerFactory.getLogger(WalkService.class);

public void someMethod() {
    log.info("산책 생성됨: userId={}, distance={}", userId, distance);
    log.warn("비정상 블록 접근 감지");
    log.error("데이터베이스 연결 실패", exception);
}
```

SLF4J + Logback 사용시:
- 구현체와 API를 분리해 향후 로깅 전략 변경이 용이
- 로그 레벨 기반으로 운영/개발 환경 분리 가능

### 9.3 spring-boot-starter-test

**spring-boot-starter-test에 포함된 것들**:

- JUnit 5 (Jupiter)
- Mockito
- AssertJ
- Spring Test & Spring Boot Test
- 기타 유용한 테스트 라이브러리

spring-boot-starter-test를 사용하면:
- 컨트롤러, 서비스, 리포지토리 계층을 명확히 분리해 테스트 가능
- Mockito를 통한 의존성 격리로 도메인 로직 단위 테스트 용이
- 트랜잭션 롤백 기반 테스트로 데이터 정합성 검증 가능

---
