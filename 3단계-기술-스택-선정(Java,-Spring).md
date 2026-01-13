<h1>기술 스택 선정</h1>
<h2>1. Spring Boot 프레임워크 비교 및 선정</h2>
<h3>주요 백엔드 프레임워크 비교</h3>
<h3>프레임워크 비교 표</h3>

특징 | Spring Boot (Java) | Node.js (Express/NestJS) | Django (Python) | Flask (Python)
-- | -- | -- | -- | --
언어 | Java | JavaScript/TypeScript | Python | Python
타입 안정성 | 매우 강함 (정적 타입) | TypeScript 사용 시 강함 | 선택적 | 선택적
동시성 모델 | 멀티스레드 (가상 스레드) | 이벤트 루프 | 기본 동기 | 기본 동기
트랜잭션 관리 | 매우 강력 | 라이브러리 의존 | 기본 제공 | 수동 구성
도메인 모델링 | 매우 적합 | 보통 | 보통 | 어려움
성능 특성 | CPU + I/O 모두 안정적 | I/O 특화 | GIL 제약 | GIL 제약
확장성 | 매우 높음 | 높음 | 중간 | 낮음
실무 채택률 | 매우 높음 | 높음 | 높음 | 중간
구조 강제력 | 강함 | 약~중 | 중 | 매우 약함


<hr>
<h3>8.3 코드 스타일 비교</h3>
<h3>JPA (Spring Data JPA)</h3>
<pre><code class="language-java">@Entity
public class Block {

    @Id @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private User owner;

    private boolean occupied;
    private LocalDateTime occupiedAt;

    // 연관 메서드, 도메인 로직 등...
}
</code></pre>
<pre><code class="language-java">public interface BlockRepository extends JpaRepository&lt;Block, Long&gt; {

    // 메서드 이름만으로 쿼리 생성
    List&lt;Block&gt; findByOwnerId(Long ownerId);

    // 커스텀 JPQL
    @Query(&quot;select b from Block b where b.occupied = true and b.occupiedAt &gt; :from&quot;)
    List&lt;Block&gt; findRecentlyOccupied(@Param(&quot;from&quot;) LocalDateTime from);
}
</code></pre>
<h3>MyBatis</h3>
<pre><code class="language-java">@Mapper
public interface BlockMapper {

    List&lt;Block&gt; findByOwnerId(@Param(&quot;ownerId&quot;) Long ownerId);

    List&lt;Block&gt; findRecentlyOccupied(@Param(&quot;from&quot;) LocalDateTime from);
}
</code></pre>
<pre><code class="language-xml">&lt;!-- BlockMapper.xml --&gt;
&lt;select id=&quot;findByOwnerId&quot; resultType=&quot;Block&quot;&gt;
    SELECT id, owner_id, occupied, occupied_at
    FROM blocks
    WHERE owner_id = #{ownerId}
&lt;/select&gt;

&lt;select id=&quot;findRecentlyOccupied&quot; resultType=&quot;Block&quot;&gt;
    SELECT id, owner_id, occupied, occupied_at
    FROM blocks
    WHERE occupied = TRUE
      AND occupied_at &gt; #{from}
&lt;/select&gt;
</code></pre>
<h3>8.5 이 프로젝트에서 어떤 기술을 쓸까?</h3>
<p>이 프로젝트 특성을 다시 정리하면:</p>
<ul>
<li>유저, 산책 기록, 블록(타일), 랭킹 등 <strong>명확한 도메인 개념</strong>이 존재</li>
<li>CRUD + 조건 검색 + 랭킹/집계 정도의 <strong>일반적인 웹 서비스 패턴</strong></li>
<li>실시간은 WebSocket에서 처리하고, DB는 <strong>주로 상태 저장·조회 역할</strong></li>
</ul>
<p>이런 조건에서는:</p>
<ol>
<li><strong>기본 선택: Spring Data JPA (ORM)</strong>
<ul>
<li>도메인 모델(산책, 블록, 유저)을 <strong>엔티티로 표현</strong>하고, 연관관계/비즈니스 규칙을 코드에 녹이기 좋음</li>
<li>반복적인 CRUD/조회 코드를 빠르게 작성 가능</li>
<li>추후 DB 교체(예: PostgreSQL ↔ 다른 RDB) 시에도 영향이 적음</li>
</ul>
</li>
<li><strong>보조 선택(옵션): 특정 일부 쿼리에 JPQL, JDBC Template 추가</strong>
<ul>
<li>예:
<ul>
<li>매우 복잡한 랭킹/통계용 쿼리</li>
<li>대량 데이터를 삽입하는 경우</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h2>9. 테스트 라이브러리</h2>
<h3>spring-boot-starter-test</h3>
<p><strong>spring-boot-starter-test에 포함된 것들</strong>:</p>
<ul>
<li>JUnit 5 (Jupiter)</li>
<li>Mockito</li>
<li>AssertJ</li>
<li>Spring Test &amp; Spring Boot Test</li>
<li>기타 유용한 테스트 라이브러리</li>
</ul>
<hr>
<h2>10. 기타 핵심 Spring 라이브러리</h2>
<h3>10.1 Bean Validation</h3>
<pre><code class="language-java">public class CreateWalkRequest {
    @NotBlank(message = &quot;산책 이름은 필수입니다&quot;)
    private String walkName;

    @Min(value = 0, message = &quot;거리는 0 이상이어야 합니다&quot;)
    private double distance;

    @Future(message = &quot;시작 시간은 미래여야 합니다&quot;)
    private LocalDateTime startTime;
}
</code></pre>
<pre><code class="language-java">@PostMapping(&quot;/walks&quot;)
public ResponseEntity&lt;Walk&gt; createWalk(
    @Valid @RequestBody CreateWalkRequest request
) {
    return ResponseEntity.ok(walkService.createWalk(request));
}
</code></pre>
<p>라이브러리: <code>spring-boot-starter-validation</code></p>
<h3>10.2 로깅</h3>
<p>Spring Boot는 기본으로 SLF4J + Logback 포함:</p>
<pre><code class="language-java">private static final Logger log = LoggerFactory.getLogger(WalkService.class);

public void someMethod() {
    log.info(&quot;산책 생성됨: userId={}, distance={}&quot;, userId, distance);
    log.warn(&quot;비정상 블록 접근 감지&quot;);
    log.error(&quot;데이터베이스 연결 실패&quot;, exception);
}
</code></pre>
<hr>
<!-- notionvc: 5989694c-17eb-42fc-8491-07ea6db31df4 -->