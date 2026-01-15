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

- 객체가 사용할 의존 객체를 직접 생성하지 않고, 외부에서 주입받도록 하여 객체 간 결합도를 낮추는 설계 원칙이다.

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

- 불변성: final 키워드로 객체 상태 보장
- 테스트 용이성: 생성자로 Mock 객체 주입 가능
- 명시성: 의존성이 생성자에 명확히 드러남
- 컴파일 타임 안전성: 순환 참조 조기 발견
- 코드의 재사용성 및 유연성이 높아짐
- 객체간의 결합도가 낮아져 한 클래스 수정시 다른 클래스의 영향이 적음
---

### 1.1.2 AOP(Aspect-Oriented Programming

- AOP란 여러 객체에 공통으로 적용되는 관심사(트랜잭션, 로깅, 보안 등)를 비즈니스 로직과 분리해 모듈화하는 프로그래밍 기법이다.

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

**실제 영향(외부 서비스)**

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

**네이티브 이미지 성능 비교(외부 서비스)**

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

### Java 버전별 주요 GC 전략

| Java | 주요 GC 
| --- | --- |
| **17** | G1 GC |
| **21** | G1 / Generational ZGC |
| **25** | ZGC / Gen Shenandoah |

### Java 21 Generational ZGC 성능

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
  - 자동 설정 모듈화, AOT/GraalVM 친화 구조로 컨테이너 기반 배포 및 장기 유지에 유리
  - Java 21을 전제로 한 런타임·빌드 최적화가 자연스럽게 적용됨
  - 내장 API 버저닝 지원으로 v1 → v2 확장 시 URL/헤더 기반 버전 관리가 구조적으로 가능

---

## 4. 전반적인 Spring Boot 기술 스택

| 영역 | 최종 선택 | 주요 대안                      | 이 프로젝트에 적합한 이유 |
| --- | --- |----------------------------| --- |
| 실시간 통신 | Spring WebSocket + STOMP | Polling, Long Polling, SSE | pub/sub 구조를 STOMP로 표준화된 형태로 구현 가능 |
| Web API | spring-boot-starter-web | WebFlux                    | REST + WebSocket 혼합 구조를 가장 무난하게 구성 가능 |
| 인증/인가 | Spring Security + OAuth2 Resource Server (JWT) | 세션 기반 Security, 커스텀 필터     | REST와 WebSocket을 같은 JWT로 보호하고 stateless 설계 |
| 데이터 접근 | Spring Data JPA | MyBatis, jOOQ              | 도메인 모델 중심 설계와 추상화된 리포지토리 구조에 적합 |
| 테스트 | spring-boot-starter-test | JUnit/Mockito 개별 추가        | Spring 통합 테스트에 최적화된 기본 구성 |

---

## 5. 실시간 통신: WebSocket vs (Long) Polling vs SSE

### 5.1 WebSocket / (Long) Polling / SSE 설명

#### Polling

- 클라이언트가 주기적으로 서버에 HTTP 요청을 보내 새로운 데이터가 있는지 확인하는 방식
```text
1. 클라이언트가 일정한 주기마다 서버에 요청 전송
2. 서버가 현재 데이터(처리 상태 등)를 즉시 응답
3. 클라이언트가 다시 요청을 보냄
```
- 데이터 변화 여부와 상관없이 모든 요청에 응답해야 하므로 불필요한 네트워크 트래픽이 증가

#### Long Polling

- Polling의 비효율성을 개선하기 위해 새로운 데이터가 도착할 때까지 클라이언트의 요청을 열어두는 방식
```text
1. 클라이언트가 서버에 요청을 보냄
2. 서버는 새로운 데이터가 준비될 때까지 응답을 지연
3. 데이터가 준비되면 즉시 응답
4. 클라이언트가 응답을 받은 후 다시 새로운 요청을 전송
```
- 이벤트 발생 시 즉시 응답하기 때문에 Polling에 비해 실시간성이 개선됨

#### SSE(Server-Sent Events)

- 서버에서 클라이언트로 지속적으로 데이터를 스트리밍하는 단방향 기술
```text
1. 클라이언트가 HTTP 연결을 시작
2. 서버가 데이터를 필요에 따라 계속 전송
3. 연결은 계속 열린 상태 유지
```
- 자동 재연결 기능을 포함
- 서버에서 클라이언트로의 단방향 통신에 최적화되어 있음

#### WebSocket

- 클라이언트와 서버 간 지속적인 양방향 연결을 제공하는 프로토콜
```text
1. HTTP 요청을 통한 HandShake
2. TCP 기반의 양방향 지속 연결 수립
3. 클라이언트와 서버가 동시에 데이터 전송 가능
```
- 양방향 통신을 지원하며 실시간성이 좋음



### 5.2 기술 비교 표

| 기술 | WebSocket (STOMP) | HTTP Polling | Long Polling | SSE |
| --- | --- | --- | --- | --- |
| 통신 방향 | 양방향 | 클라이언트 → 서버 | 클라이언트 → 서버 | 서버 → 클라이언트 |
| 연결 방식 | 지속 연결 | 매 요청마다 | 요청 유지 후 응답 | 지속 연결 |
| 이벤트 빈도 적합 | 높음 (초당 여러 번) | 낮음 | 중간 | 중간 |
| 프로토콜 | WS + STOMP pub/sub | HTTP | HTTP | HTTP |
| 브라우저 호환성 | 매우 좋음 (SockJS 폴백) | 100% | 100% | 좋음 |
| 구현 난이도 | 중간 | 낮음 | 중간 | 중간 |
| 네트워크 효율 | 효율적 (단일 연결) | 비효율 (매 요청마다 오버헤드) | 상대적 비효율 | 효율적 |

### 지연 시간(Latency)

| 기술 | 지연 시간 | 설명 |
| :-- | :-- | :-- |
| **WebSocket** | 최소(5-10ms) | 지속적 연결로 즉시 전송 가능 |
| **SSE** | 낮음(50ms 이상) | 단방향 스트리밍으로 낮은 지연 |
| **Long Polling** | 중간~높음(100ms 이상) | 요청 대기 시간과 재연결 오버헤드|
| **Polling** | 높음(주기에 따름) | 요청 주기만큼 지연 발생 |

### 5.3 프로젝트 요구사항별 선택

| 요구사항 | 선택                             | 이유                            |
| --- |--------------------------------|-------------------------------|
| 산책 중 실시간 위치 전송 | WebSocket + STOMP              | 양방향 고빈도 이벤트를 표준 구조로 처리 가능     |
| 블록 점유/탈취 이벤트 전파 | WebSocket + STOMP              | 주변 사용자에게 즉시 브로드캐스트, 단일 연결 활용  |
| 주변 블록 상태 업데이트 | WebSocket                      | 변화 발생 시에만 푸시, 효율적             |
| 초기 프로필/블록 조회 | REST (HTTP)                    | 단순 요청/응답 패턴, CRUD에 최적         |
| AI 분석 진행률 | Polling(v2), WebSocket/SSE(v3) | 2~3초 주기 Polling으로 구현 후 고도화 예정 |

### 5.4 댕동여지도 서비스 특성 분석

댕동여지도의 서비스 특성은 다음과 같다:

- 산책 중 사용자의 위치가 **초 단위로 갱신** (초당 1~5회)
- 블록 점유/탈취 이벤트가 **즉시 주변 사용자에게 전파**
- 서버 → 클라이언트 **푸시 기반 업데이트가 핵심**
- 단순 조회가 아니라 **상태 변화 중심 이벤트 스트림**

### 5.5 Spring WebSocket + STOMP 선택 근거

Spring WebSocket + STOMP 조합으로 다음과 같은 효과를 기대할 수 있어 사용한다.

#### 1. **지속 연결 (Persistent Connection)**

- 산책 시작부터 종료까지 **단일 WebSocket 연결 유지**
- 위치/상태 이벤트를 매번 HTTP 요청으로 보낼 필요 없음

#### 2. **양방향 통신 (Full-Duplex Communication)**

- **클라이언트 → 서버**: 위치 전송, 블록 점유 요청
- **서버 → 클라이언트**: 블록 점유 결과, 주변 상태 변경 알림
- **처리량 4배 향상**: HTTP Polling 950 req/s → WebSocket 3,900 req/s

#### 3. **이벤트 기반 구조 (Event-Driven Architecture)**

- "변화가 있을 때만 전송" 패러다임
- 불필요한 폴링 제거 → **네트워크 · 서버 부하 감소**
- **지연 시간 최소화**: 5-10ms vs Polling 수백~수천ms

---

## 6. Web 레이어: Spring MVC vs Spring WebFlux

### 6.1 비교 표

| 항목                 | Spring MVC (`starter-web`) | Spring WebFlux (`starter-webflux`) |
|--------------------| --- | --- |
| 프로그래밍 모델           | 블로킹, 스레드당 요청 1개 | 논블로킹, 이벤트 루프 |
| 코드 스타일             | 전통적 @RestController, Service | 리액티브 체인 (Mono/Flux) |
| 학습 난이도             | 낮음 (익숙함) | 높음 (리액티브 개념) |
| WebSocket 지원       | STOMP, SockJS, 핸들러 (충분) | WebFlux WebSocket/RSocket |
| 생태계                | 가장 넓음 (대부분 라이브러리 지원) | 점점 성장 중 |

### 6.2 고동시성 성능 비교

| 시나리오 | MVC + Virtual Threads | WebFlux |
| --- | --- | --- |
| 10,000 동시 HTTP 요청 | 매우 효율적 | 동등 |
| I/O 바운드 작업 | 뛰어남 | 뛰어남 |
| CPU 바운드 작업 | 뛰어남 | 보통 |
| 메모리 사용 | 낮음 (가상 스레드) | 낮음 |
| 학습곡선 | 낮음 | 높음 |

### 6.3 이 프로젝트 선택

**지금 단계**: `spring-boot-starter-web` (Spring MVC) + Virtual Threads

- 기존 Spring MVC는 **플랫폼 스레드 기반 블로킹 모델**로 동작했기 때문에, 동시 요청 수가 증가하면 스레드 수 증가 → 컨텍스트 스위칭 비용 증가 → 메모리 사용량 증가로 이어지는 구조적 한계가 있었다.
- 이로 인해 **높은 I/O 처리 요구를 가진 서비스**에서는 성능 효율이 떨어졌고, 과거에는 이러한 문제를 해결하기 위해 **논블로킹 모델의 Spring WebFlux**가 주로 선택되었다.

#### Virtual Threads 도입 이후의 변화

- Virtual Threads는 **I/O 대기 시 OS 스레드를 점유하지 않고 즉시 반환**되므로, JDBC, JPA, Redis, WebSocket 등 **기존 블로킹 API를 그대로 사용하면서도** 수만 개 수준의 동시 요청을 효율적으로 처리할 수 있다.
- 즉, **Spring MVC의 단순한 프로그래밍 모델을 유지한 채** WebFlux에 준하는 동시성 처리 성능을 확보할 수 있다.

--- 
#### 결론
- Spring WebFlux는
  - 높은 러닝 커브
  - 디버깅 복잡도
  - JPA, Spring Security 등 기존 생태계와의 결합 비용을 함께 감수해야 한다.


- **Spring MVC**는
  - 구현 복잡도를 최소화하면서
  - 실시간·고동시성 요구를 충분히 충족하고
  - 장기 운영 및 유지보수 측면에서도 가장 합리적인 선택이다.

## 7. RDBMS 비교 및 선택

이 서비스의 핵심 도메인은 다음과 같다.

- 사용자
- 산책
- 블록 점유 결과
- 통계 / 기여도

이들은 공통적으로:

- 명확한 관계를 가지며
- 산책 종료 시 하나의 트랜잭션으로 확정되어야 하고
- 이후 집계·조회·분석의 기준(원장 데이터)이 된다

즉, 이 서비스에는 **강한 정합성과 명확한 트랜잭션 경계를 제공하는 RDBMS가 필요**하다.

### 7.1 주요 RDBMS 종합 비교

| 비교 항목 | PostgreSQL | MySQL | MariaDB                |
| :-- | :-- | :-- |:-----------------------|
| **복합 집계** | Window Function, CTE 완벽 지원 | Window Function 제약 있음 | Window Function 지원     |
| **공간 데이터** | PostGIS 생태계 (수백 개 함수) | 기본 GIS만 제공 | 기본 GIS 지원              |
| **JSON 처리** | JSONB + GIN 인덱스 | JSON 타입 (인덱싱 제한) | JSON + Dynamic Columns |
| **동시성 제어** | MVCC (읽기-쓰기 무차단) | 락 기반 (일부 경합) | MVCC 지원                |
| **트랜잭션** | SERIALIZABLE 포함 강력 ACID | InnoDB만 완전 ACID | InnoDB 기반 ACID         |
| **쓰기 성능** | 높음 (고빈도 INSERT 유리) | 중간 (락 경합 가능) | 비슷                     |
| **읽기 성능** | 복잡한 쿼리 우수 | 단순 읽기 더 빠름 | 단순 읽기 우수               | 
| **수평 확장** | Citus, 파티셔닝 | 샤딩 복잡 | Galera Cluster (쉬움)    |
| **인덱스 종류** | 6가지 (GiST, GIN 등) | 2-3가지 기본 | 4가지            |
| **확장성** | Extension 생태계 풍부 | 제한적 | Plugin 지원              |

### 7.2 PostgreSQL 선택의 핵심 근거

댕동여지도 서비스는 **좌표 + 시간 + 집계 + JSON**을 하나의 도메인 모델 안에서 다룬다. 이 조합에서는 **PostgreSQL이 가장 자연스럽다**.

#### 1. **복합 집계 쿼리: Window Function \& CTE**

**댕동여지도 통계 요구사항**:

- **사용자 랭킹**: 지역별·전국 산책 거리 순위
- **블록 점유 순위**: 시간대별·요일별 가장 활발한 블록
- **누적 통계**: 사용자별 일일·주간·월간 산책 거리 추이

**PostgreSQL 강점**:

- **Window Function 완벽 지원**: `RANK()`, `DENSE_RANK()`, `LAG()`, `LEAD()`, `SUM() OVER()` 등
- **CTE (Common Table Expression)**: 복잡한 쿼리를 읽기 쉽게 구조화
- **성능**: 복잡한 분석 쿼리에서 MySQL 대비 매우 빠름

#### 2. **JSON 처리: JSONB의 효율성**

**활용 사례**:

- **산책 메타데이터**: 날씨, 동행 반려견 정보, 사용자 메모
- **AI 분석 결과**: 감정 분석, 활동 패턴, 추천 데이터 (스키마 자주 변경)
- **사용자 설정**: 알림 설정, UI 커스터마이징

**PostgreSQL JSONB 장점**:

- **GIN 인덱스**: JSON 필드 쿼리 빠름
- **연산자 풍부**: `@>` (포함), `?` (키 존재), `->>` (값 추출)
- **트랜잭션 보장**: MongoDB 대비 ACID 엄격성
- **관계형과 혼합**: 구조화된 데이터(사용자, 블록)와 비구조화된 데이터(메타) 함께 관리

#### 3. **동시성 제어: MVCC의 효율성**

**시나리오**:

- **1,000명 동시 산책**: 초당 수천 건 위치 INSERT
- **500명 지도 조회**: 블록 상태 SELECT
- **블록 점유 경쟁**: 여러 사용자가 동시에 같은 블록 점유 시도

**PostgreSQL MVCC 장점**:

- **읽기는 쓰기를 차단하지 않음**: 위치 업데이트 중에도 지도 조회 빠름
- **높은 동시성**: 수천 개 트랜잭션 병렬 처리
- **락 경합 최소화**: 성능 저하 없음


#### 4. **공간 데이터 처리: PostGIS의 압도적 우위**

**핵심 쿼리 시나리오**:

- 사용자 현재 위치 기준 **반경 1km 내 블록 검색**
- **폴리곤 내 포인트 판정** (사용자가 블록 안에 있는지)
- **경로 추적 및 거리 계산** (산책 궤적 분석)

**PostGIS 강점**:

- **수백 개의 공간 함수**: `ST_DWithin`, `ST_Contains`, `ST_Distance`, `ST_MakeEnvelope` 등
- **GiST 인덱스**: 공간 쿼리 속도 대폭 향상 (13초 → 2초 최적화 사례)
- **Geography 타입**: 실제 지구 곡률 반영한 정확한 거리 계산

### 7.3  PostgreSQL 선택 시 고려사항

#### 장점 요약

- **PostGIS**: 공간 쿼리 최적화, 수백 개 함수
- **Window Function / CTE**: 복잡한 통계·랭킹 쿼리 자연스럽고 빠름
- **JSONB**: 메타데이터·AI 결과 저장에 유연하고 빠름
- **MVCC**: 고동시성 환경 (다중 사용자 산책) 최적
- **엄격한 무결성**: 위치·블록 데이터 신뢰성 보장
- **오픈소스**: 비용 없음, 커뮤니티 활발

#### 단점 및 대응

- **메모리 사용**: 연결당 ~10MB (Process 모델)
  - **대응**: PgBouncer 연결 풀링 필수
- **단순 읽기**: MySQL보다 약간 느림
  - **대응**: Redis 캐싱으로 보완 (프로필, 블록 기본 정보)
- **학습 곡선**: MySQL보다 높음
  - **대응**: 초기 학습 투자, 장기적 ROI 우수
- **VACUUM 관리**: Dead Tuple 정리 필요
  - **대응**: Autovacuum 설정 최적화


### 7.4 최종 결론

댕동여지도는 다음 특성으로 **PostgreSQL이 유일한 최적 선택**:

1. **복합 쿼리 빈번**: 랭킹, 통계, 시계열 분석 → Window Function/CTE 필수
2. **고동시성**: 다중 사용자 동시 산책 → MVCC 효율성
3. **데이터 무결성**: 위치·블록·포인트 정확성 중요 → 엄격한 타입 검사
4. **확장 가능성**: Citus로 수평 확장 가능, 초기 단일 서버 충분
5. **PostGIS 사용으로 확장**: 반경 검색, 경로 추적, 블록 경계 판정 → 다른 RDBMS로는 구현 어려움

**좌표 + 시간 + 집계 + JSON을 하나의 도메인 모델에서 다루는 서비스에서 PostgreSQL은 자연스러운 선택이다**.

## 8. PostgreSQL 단독 구조의 한계와 문제 정의

PostgreSQL은 영속되는 데이터에는 최적이지만,
모든 데이터를 책임지게 하면 구조적 문제가 발생한다.

### 8.1 실시간 위치·세션 데이터 문제

- 초 단위 갱신 데이터도 동일하게 WAL, fsync 비용 발생
- 대부분의 좌표 데이터는 몇 초 뒤 의미 상실 혹은 일회성 조회
- 정합성 검증이 불필요한데도 ACID 비용 지출

***

### 8.2 좌표 로그 데이터 문제

- 사용자 증가 시 하루 수억 건 좌표 발생 가능
- RDB에 그대로 저장 시 인덱스·스토리지 폭증
- 조회 가치는 극히 낮음 (산책 후 요약만 사용)

***

### 8.3 사용자 증가 시 수치 기반 변화 (DAU 150 → 1,700)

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
**위치 업데이트를 Redis로 분리하지 않으면 트랜잭션에 영향**을 준다.

v2~v3 단계부터 이 문제가 가시화되므로,
**실시간 데이터를 저장소 밖으로 분리**할 수 있는 기술이 필수가 된다.

***

### 8.4 실시간 데이터 계층에서 요구되는 조건

| 요구 사항 | 설명 |
| :-- | :-- |
| **초고빈도 읽기/쓰기** | 실시간 위치·상태 업데이트 (초당 500+ 요청) |
| **낮은 지연** | UX 직접 영향 (100ms 이내) |
| **TTL 기반 수명** | 산책 종료 시 자동 폐기 |
| **단순 구조** | 복잡한 조인 불필요 (위치, 블록 ID, 사용자 ID만) |
| **RDB 보호** | Record 트랜잭션이 실시간 업데이트에 방해받지 않음 |

➡ 이 요구사항을 만족하는 저장소가 **Redis/Memcached**이다.

***

## 9. Redis 선택 이유 (상태 저장소 관점)

Redis는 이 서비스에서 **캐시뿐만 아니라 상태 저장소**다.

- 실시간 위치·점유 상태
- 산책 진행 상태 (TTL)
- 랭킹 캐시


### 9.1 Redis vs Memcached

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

### 9.2 Redis vs PostgreSQL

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

➡ 좌표/로그와 같은 실시간 데이터는 Redis,
영속적인 데이터는 PostgreSQL이라는 역할 분리가 **성능·비용·아키텍처 관점에서 자연스럽다.**

## 10. Redis 및 실시간 계층 접근 방식 상세 비교

Redis를 도입하더라도  
**모든 기능을 동일한 방식으로 처리할 필요는 없다.**  
이 서비스에서는 **저장 / 동시성 제어**의 책임이 분리된다.

### 10.1 Spring Data Redis(Lettuce) vs Redisson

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

---

### 10.2 Spring Data Redis (Lettuce)

#### 장점

- **최소 오버헤드**
  - Redis 명령을 거의 그대로 전달
  - 추가 추상화가 적어 지연 시간이 매우 낮음
- **상태 저장에 최적**
  - 단순 Key-Value, Hash, Sorted Set 등 상태성 데이터 표현에 적합
  - 세션, 위치, 랭킹처럼 “값 자체가 중요”한 데이터에 이상적
- **TTL 중심 설계와 궁합이 좋음**
  - 세션 종료, 산책 종료 시 자동 만료 처리에 자연스럽게 사용 가능
- **구현 난이도 낮음**
  - Redis를 데이터 저장소처럼 사용하는 팀에 익숙함
  - Spring Cache, Session, Ranking 캐시 등과 쉽게 결합 가능

#### 한계

- **동시성 제어 책임이 애플리케이션에 있음**
  - 여러 서버가 동시에 같은 키를 갱신하는 상황에서 원자성 보장을 직접 설계해야 함
- **락은 저수준 명령 기반**
  - SETNX, Lua 스크립트 등으로 구현 가능하지만 패턴을 직접 설계·검증해야 함
- **도메인 충돌 구간에서는 취약**
  - “한 명만 성공해야 하는 상태 변경”에 그대로 사용하면 레이스 컨디션 발생 가능


---

### 10.3 Redisson – 분산 락 관점 상세

#### 장점

- **고수준 분산 락 추상화**
  - 재진입 락, 공정 락, 세마포어 등 다양한 동시성 패턴 제공
- **안정적인 락 유지**
  - Watchdog 기반 자동 연장으로 락을 잡은 스레드가 살아 있는 동안 락 만료 방지
- **멀티 인스턴스 환경 대응**
  - 서버가 여러 대여도 “한 명만 성공”이라는 비즈니스 규칙을 보장
- **도메인 로직 가독성**
  - 락의 의도가 코드에 명확히 드러남
  - 저수준 Redis 명령을 직접 다루지 않아도 됨

#### 단점

- **성능 오버헤드 존재**
  - 락 추상화, 상태 관리 비용으로 단순 GET/SET 대비 느림
- **모든 로직에 쓰기엔 과함**
  - 상태 조회, 단순 업데이트까지 감싸면 불필요한 비용 발생
- **락 설계 실패 시 역효과**
  - 잘못된 범위의 락은 병목을 만들 수 있음

---

### 10.4 결론

이 프로젝트의 핵심 도메인은 땅따먹기(블록 점유)이다.

이 도메인은 다음 특성을 가진다.

- 여러 사용자가 **동시에 같은 블록을 점유하려 시도**
- 결과는 반드시 **단 하나만 성공**
- 실패하면 상태를 롤백하거나 무시해야 함
- 실시간 이벤트로 주변 사용자에게 즉시 전파됨

즉, 이 도메인은:

- 단순 상태 저장 문제가 아니라 **강한 동시성 제어가 필요한 비즈니스 규칙 문제**다.

이 상황에서:

- Lettuce만 사용할 경우  
  → 동시 요청 간 레이스 컨디션을 애플리케이션 레벨에서 직접 제어해야 함
- DB 락으로 해결할 경우  
  → 실시간 트래픽이 원장 트랜잭션에 영향을 줌

Redisson을 사용하면:

- **상태 저장은 Redis**
- **경합 제어는 Redis 레벨의 분산 락**
- **원장(DB)은 결과만 저장**

이라는 책임 분리가 가능해진다.

➡ 이 구조는 **실시간 성능을 유지하면서도, “한 명만 성공”이라는 도메인 규칙을 안전하게 보장**한다.

따라서 이 프로젝트에서 Redisson은 블록 점유 도메인을 안정적으로 구현하기 위한 핵심 도구로 사용할 수 있다.

---