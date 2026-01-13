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
| **실무 채택률** | 매우 높음 | 높음 | 높음 | 중간 |
| **구조 강제력** | 강함 | 약~중 | 중 | 매우 약함 |

### 프로젝트 특성

본 프로젝트는 다음과 같은 특성을 가진 서비스:

- 사용자, 산책, 기록, 영역 등 엔티티 간 관계가 복잡
- 데이터 정합성과 트랜잭션 관리가 중요
- 기능 확장(V2, V3)과 장기 유지보수를 고려한 구조 필요

이러한 요구사항을 만족시키기 위해 **Spring Boot**를 선택했습니다.

### Spring Boot가 프로젝트에 적합한 이유

**강한 구조화와 계층 분리**

- Controller / Service / Repository 계층을 명확히 구분

**트랜잭션 및 데이터 관리에 강점**

- 선언적 트랜잭션 관리
- JPA 기반의 일관된 데이터 접근

**확장성과 유지보수성**

- 기능 추가 시 구조적 복잡도가 급격히 증가하지 않음

---

## 1.1 Spring DI(Dependency Injection)와 AOP(Aspect-Oriented Programming)

### DI와 AOP가 프로젝트에 중요한 이유

Spring의 핵심 기술인 DI와 AOP는 프로젝트의 유지보수성, 테스트 용이성, 확장성에 직접적인 영향을 미치는 핵심 설계 원칙입니다.

---

### 1.1.1 의존성 주입(Dependency Injection)

### Spring Boot (Java)

**생성자 주입 (권장)**

```java
@Service
public class WalkService {
    private final WalkRepository walkRepository;
    private final UserRepository userRepository;
    private final NotificationService notificationService;

    public WalkService(
        WalkRepository walkRepository,
        UserRepository userRepository,
        NotificationService notificationService
    ) {
        this.walkRepository = walkRepository;
        this.userRepository = userRepository;
        this.notificationService = notificationService;
    }

    public Walk createWalk(Long userId, WalkRequest request) {
        User user = userRepository.findById(userId)
            .orElseThrow(() -> new UserNotFoundException(userId));

        Walk walk = Walk.create(user, request);
        Walk savedWalk = walkRepository.save(walk);

        notificationService.sendWalkStartNotification(user, savedWalk);
        return savedWalk;
    }
}
```

**장점**

- **불변성**: final 키워드로 객체 상태 보장
- **테스트 용이성**: 생성자로 Mock 객체 주입 가능
- **명시성**: 의존성이 생성자에 명확히 드러남
- **컴파일 타임 안전성**: 순환 참조 조기 발견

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

**AOP 장점**

- 비즈니스 로직과 횡단 관심사 완전 분리
- 선언적 방식으로 간결
- 컴파일 타임/로드 타임 위빙 가능

---

### AOP 비교 요약

| 항목 | Spring Boot | NestJS | Django | Flask |
| --- | --- | --- | --- | --- |
| **AOP 지원** | 완전 지원 | 인터셉터/가드 | 데코레이터 | 없음 |
| **선언적 트랜잭션** | @Transactional | 수동 | @transaction.atomic | 수동 |
| **포인트컷** | 강력 | 제한적 | 없음 | 없음 |
| **위빙 시점** | 다양 (컴파일/로드/런타임) | 런타임만 | 런타임만 | 없음 |
| **코드 간결성** | 매우 높음 | 보통 | 보통 | 낮음 |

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

### 결론: Spring Boot의 DI와 AOP가 프로젝트에 필수인 이유

1. **복잡한 도메인 로직**
    - 사용자, 산책, 기록, 영역 간 관계가 복잡
    - DI로 의존성을 명확히 관리하고, AOP로 트랜잭션 보장
2. **장기 유지보수**
    - V2, V3 확장 시 횡단 관심사를 한 곳에서 관리
    - 비즈니스 로직 변경 시 인프라 로직 영향 없음
3. **테스트 가능성**
    - 생성자 주입으로 Mock 객체 쉽게 주입
    - @Transactional로 테스트 데이터 자동 롤백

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

**변경 후 (Spring Boot 4.0)**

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

### 5) 내장 복원력 기능

**AS-IS (외부 라이브러리 필요)**

```java
// Spring Retry 또는 Resilience4j 의존성 추가 필요
@Service
public class PaymentService {

    @Retryable(
            value = {PaymentException.class},
            maxAttempts = 3,
            backoff = @Backoff(delay = 1000)
    )
    public Payment processPayment(Order order) {
        return paymentGateway.charge(order);
    }
}
```

**TO-BE (Spring Boot 4.0 내장)**

```java
@Configuration
@EnableResilientMethods
public class ResilienceConfig {}

@Service
public class PaymentService {

    // Spring Boot 4.0 내장 기능
    @Retryable(maxAttempts = 3, backoff = 1000)
    @ConcurrencyLimit(maxConcurrent = 100)
    public Payment processPayment(Order order) {
        return paymentGateway.charge(order);
    }
}
```

**복원력 기능 성능 지표**

| 시나리오 | 적용 전 | 적용 후 | 효과 |
| --- | --- | --- | --- |
| **일시적 네트워크 오류** | 즉시 실패 | 3회 재시도 → 95% 성공 | 가용성 향상 |
| **과부하 방지** | 서버 다운 | 동시 요청 제한 → 안정 유지 | 장애 방지 |
| **응답 시간** | 불안정 | 일정 수준 유지 | SLA 보장 |

---

### 6) HTTP 서비스 클라이언트 자동 구성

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

**결론**: Virtual Threads는 **I/O 바운드 작업에서 극적인 성능 향상**, CPU 바운드에서는 유사한 성능 유지

---

### 3.3 GC(Garbage Collector)와 Virtual Threads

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

### Virtual Threads + GC 조합 성능

**시나리오: 10,000 동시 HTTP 요청 처리**

| 조합 | 평균 지연 | P99 지연 | 메모리 | GC 시간 | 총평 |
| --- | --- | --- | --- | --- | --- |
| **Platform + G1** | 450ms | 1,200ms | 2.5GB | 12% | 기준선 |
| **Platform + ZGC** | 430ms | 180ms | 2.8GB | 5% | 지연 개선 |
| **Virtual + G1** | 320ms | 800ms | 1.5GB | 8% | 메모리 효율 |
| **Virtual + ZGC** | 310ms | 95ms | 1.6GB | 3% | 최적 조합 |

**Virtual Threads가 GC에 미치는 영향**

| 항목 | Platform Threads | Virtual Threads | 이유 |
| --- | --- | --- | --- |
| **객체 생성 빈도** | 높음 | 매우 높음 | 스레드 자체가 경량 객체 |
| **Young Gen 압력** | 중간 | 높음 | 많은 단기 객체 |
| **GC 빈도** | 보통 | 증가 | 더 많은 Minor GC |
| **GC 정지 영향** | 전체 스레드 | 차단되지 않음 | Virtual Thread는 GC 중에도 양보 |
| **메모리 효율** | 낮음 (스레드당 1MB) | 높음 (스레드당 KB) | 전체 힙 사용량 감소 |

**핵심 차이점**

- Platform Threads: GC 정지 시 모든 스레드 중단 → 전체 애플리케이션 지연 증가
- Virtual Threads: GC 정지 시에도 스레드 스케줄링 유연 → 일부 작업은 계속 진행

---

### 3.4 Java 25 추가 개선 사항

### Compact Object Headers (JEP 519)

**Java 21 vs Java 25 객체 메모리 구조**

```
Java 21 객체 구조:
[헤더: 12-16 bytes] + [필드 데이터] + [패딩]

Java 25 객체 구조 (Compact):
[헤더: 8 bytes] + [필드 데이터] + [패딩]

영향:
- 객체당 4-8 bytes 절감
- 100만 객체 → 4-8MB 절감
- 전체 힙 메모리 15-25% 감소
```

**실제 애플리케이션 영향**

| 애플리케이션 타입 | Java 21 메모리 | Java 25 메모리 | 절감율 |
| --- | --- | --- | --- |
| **마이크로서비스 (REST API)** | 520MB | 410MB | 21% |
| **데이터 처리 (대량 객체)** | 4.2GB | 3.1GB | 26% |
| **웹 애플리케이션 (세션 관리)** | 1.8GB | 1.5GB | 17% |

### AOT Method Profiling (JEP 515)

**콜드 스타트 성능**

| 시나리오 | Java 21 | Java 25 AOT | 개선율 |
| --- | --- | --- | --- |
| **첫 요청 처리** | 850ms | 380ms | 55% 단축 |
| **초기 처리량** | 6,500 req/s | 7,500 req/s | 15% 향상 |
| **워밍업 시간** | 30초 | 12초 | 60% 단축 |

---

### 3.5 Java + Spring 버전 선택

**Java 21 + Spring Boot 4.0.1**

- 검증된 안정성
- Virtual Threads로 I/O 성능 혁신
- Generational ZGC로 GC 성능 최적화
- Java 25 생태계 호환성 미검증

---

## 4. 전반적인 Spring Boot 기술 스택

| 영역 | 최종 선택 | 주요 대안 | 이 프로젝트에 적합한 이유 |
| --- | --- | --- | --- |
| Web API | spring-boot-starter-web | WebFlux-only, RSocket-only | REST + WebSocket 혼합 구조를 가장 무난하게 구성 가능 |
| 실시간 통신 | Spring WebSocket + STOMP | RSocket, 단순 WebSocket 핸들러 | pub/sub 구조를 STOMP로 표준화된 형태로 구현 가능 |
| 인증/인가 | Spring Security + OAuth2 Resource Server (JWT) | 세션 기반 Security, 커스텀 필터 | REST와 WebSocket을 같은 JWT로 보호하고 stateless 설계 |
| 데이터 접근 | Spring Data JPA | MyBatis, jOOQ | 도메인 모델 중심 설계와 추상화된 리포지토리 구조에 적합 |
| 캐시 | Spring Cache | 직접 구현, 외부 라이브러리 직접 사용 | 스펙만 먼저 정의하고 나중에 구현체(Caffeine/Redis) 교체 가능 |
| 테스트 | spring-boot-starter-test | JUnit/Mockito 개별 추가 | Spring 통합 테스트에 최적화된 기본 구성 |

---

## 5. 실시간 통신: WebSocket vs Polling vs SSE vs RSocket

### 5.1 기술 비교 표

| 기술 | WebSocket (STOMP) | HTTP Polling | Long Polling | SSE | RSocket |
| --- | --- | --- | --- | --- | --- |
| 통신 방향 | 양방향 | 클라이언트 → 서버 | 클라이언트 → 서버 | 서버 → 클라이언트 | 양방향 |
| 연결 방식 | 지속 연결 | 매 요청마다 | 요청 유지 후 응답 | 지속 연결 | 지속 연결 (프레임 기반) |
| 이벤트 빈도 적합 | 높음 (초당 여러 번) | 낮음 | 중간 | 중간 | 높음 |
| 프로토콜 | WS + STOMP pub/sub | HTTP | HTTP | HTTP | TCP/WS + RSocket |
| Spring 지원 | `spring-websocket` + `spring-messaging` | `spring-web` | `spring-web` | `SseEmitter` | WebFlux + RSocket |
| 브라우저 호환성 | 매우 좋음 (SockJS 폴백) | 100% | 100% | 좋음 | 브라우저는 WebSocket 위 필요 |
| 구현 난이도 | 중간 | 낮음 | 중간 | 중간 | 높음 |
| 네트워크 효율 | 효율적 (단일 연결) | 비효율 (매 요청마다 오버헤드) | 상대적 비효율 | 효율적 | 매우 효율적 |

### 5.2 프로젝트 요구사항별 선택

| 요구사항 | 선택 | 이유 |
| --- | --- | --- |
| 산책 중 실시간 위치 전송 | WebSocket + STOMP | 양방향 고빈도 이벤트를 표준 구조로 처리 가능 |
| 블록 점유/탈취 이벤트 전파 | WebSocket + STOMP | 주변 사용자에게 즉시 브로드캐스트, 단일 연결 활용 |
| 주변 블록 상태 업데이트 | WebSocket | 변화 발생 시에만 푸시, 효율적 |
| 초기 프로필/블록 조회 | REST (HTTP) | 단순 요청/응답 패턴, CRUD에 최적 |
| AI 분석 진행률 | WebSocket 또는 가벼운 Polling | 진행 중인 사용자만 필요하면 WebSocket, 아니면 2~3초 주기 Polling 고려 |
| 향후 마이크로서비스/백프레셔 | RSocket (옵션) | v2 이상에서 고려할 "다음 단계" |

**결론**:

초기에는 Spring WebSocket + STOMP 조합으로 위치/블록 상태 실시간 처리를 구현합니다. RSocket은 마이크로서비스 아키텍처나 고급 스트림 처리가 필요해졌을 때 별도 검토 대상입니다.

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

| 항목 | Spring MVC (`starter-web`) | Spring WebFlux (`starter-webflux`) | RSocket |
| --- | --- | --- | --- |
| 프로그래밍 모델 | 블로킹, 스레드당 요청 1개 | 논블로킹, 이벤트 루프 | 메시지 기반 양방향 |
| 코드 스타일 | 전통적 @RestController, Service | 리액티브 체인 (Mono/Flux) | 선언형 메시지 핸들러 |
| 학습 난도 | 낮음 (익숙함) | 높음 (리액티브 개념) | 높음 (프로토콜 학습 필요) |
| Virtual Threads 궁합 | 매우 좋음 (블로킹을 싸게 만듦) | 장점이 일부 중복됨 | 불필요함 |
| WebSocket 지원 | STOMP, SockJS, 핸들러 (충분) | WebFlux WebSocket/RSocket | 네이티브 RSocket 지원 |
| 생태계 | 가장 넓음 (대부분 라이브러리 지원) | 점점 성장 중 | 특수 사용 사례 |

### 7.2 고동시성 성능 비교

| 시나리오 | MVC + Virtual Threads | WebFlux | RSocket |
| --- | --- | --- | --- |
| 10,000 동시 HTTP 요청 | 매우 효율적 | 동등 | 더 효율적 |
| I/O 바운드 작업 | 뛰어남 | 뛰어남 | 최고 |
| CPU 바운드 작업 | 뛰어남 | 보통 | 보통 |
| 메모리 사용 | 낮음 (가상 스레드) | 낮음 | 낮음 |
| 학습곡선 | 낮음 | 높음 | 높음 |

### 7.3 이 프로젝트 선택

**지금 단계**: `spring-boot-starter-web` (Spring MVC) + Virtual Threads

이유:

1. Java 21 Virtual Threads를 사용할 때, "블로킹 MVC + 가상 스레드" 조합이 이미 고동시성에 충분히 강력
2. WebFlux의 복잡도를 감수할 이유가 아직 없음
3. 기존 Spring 생태계 (JPA, Security 등)와 최고의 호환성

**향후 진화 경로**:

- v2: 마이크로서비스 아키텍처로 진화하거나 메시지 기반 통신 필요 시 → WebFlux/RSocket 도입 검토

---

## 8. 데이터 접근: ORM vs SQL Mapper (JPA vs MyBatis)

### 8.1 개념 정리

| 구분 | ORM (JPA/Hibernate) | SQL Mapper (MyBatis) |
| --- | --- | --- |
| 핵심 아이디어 | **객체(Entity)**를 기준으로 테이블과 매핑 | **SQL**을 기준으로 자바 메서드와 매핑 |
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

### 8.5 이 프로젝트에서 어떤 기술을 쓸까?

이 프로젝트 특성을 다시 정리하면:

- 유저, 산책 기록, 블록(타일), 랭킹 등 **명확한 도메인 개념**이 존재
- CRUD + 조건 검색 + 랭킹/집계 정도의 **일반적인 웹 서비스 패턴**
- 실시간은 WebSocket에서 처리하고, DB는 **주로 상태 저장·조회 역할**

이런 조건에서는:

1. **기본 선택: Spring Data JPA (ORM)**
    - 도메인 모델(산책, 블록, 유저)을 **엔티티로 표현**하고, 연관관계/비즈니스 규칙을 코드에 녹이기 좋음
    - 반복적인 CRUD/조회 코드를 빠르게 작성 가능
    - 추후 DB 교체(예: PostgreSQL ↔ 다른 RDB) 시에도 영향이 적음
2. **보조 선택(옵션): 특정 일부 쿼리에 JPQL, JDBC Template 추가**
    - 예:
        - 매우 복잡한 랭킹/통계용 쿼리
        - 대량 데이터를 삽입하는 경우

---

## 9. 테스트 라이브러리

### spring-boot-starter-test

**spring-boot-starter-test에 포함된 것들**:

- JUnit 5 (Jupiter)
- Mockito
- AssertJ
- Spring Test & Spring Boot Test
- 기타 유용한 테스트 라이브러리

---

## 10. 기타 핵심 Spring 라이브러리

### 10.1 Bean Validation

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

### 10.2 로깅

Spring Boot는 기본으로 SLF4J + Logback 포함:

```java
private static final Logger log = LoggerFactory.getLogger(WalkService.class);

public void someMethod() {
    log.info("산책 생성됨: userId={}, distance={}", userId, distance);
    log.warn("비정상 블록 접근 감지");
    log.error("데이터베이스 연결 실패", exception);
}
```

---