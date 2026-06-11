# Runtime & Framework

---

## Java 17

### Why do we use it?
Java 17 is the LTS (Long-Term Support) release with a support horizon extending to September 2026 — the safe choice for enterprise services. Spring Boot 3.x requires Java 17 as its minimum. Java 17 brought records, sealed classes, text blocks, and pattern matching that reduce boilerplate in domain models and switch-based dispatch.

**vs alternatives:**
- **Kotlin**: more concise and null-safe but adds a learning curve; Kotlin is used only in dhp-hc where the team chose it specifically.
- **Python/Node.js**: not JVM-native; lose the Spring ecosystem, JVM memory tuning, and type safety.
- **Java 11 (prior LTS)**: missing records, switch expressions, and text blocks; Spring Boot 3.x dropped Java 11 support.

### How do we use it?
Every Java service declares `sourceCompatibility = JavaVersion.VERSION_17` in `build.gradle`. Java records appear in lightweight DTO classes (immutable, auto-generates constructor/equals/hashCode). `var` is used for local type inference to reduce verbosity. The JVM runs inside Docker containers on AKS pods; heap and GC settings tuned via `JAVA_OPTS`.

---

## Kotlin 2.1.20

### Why do we use it?
Kotlin eliminates null-pointer exceptions at the compiler level (nullable types are explicit: `String?` vs `String`). Coroutines allow writing asynchronous code in a sequential, easy-to-read style. Data classes replace Java records with less ceremony. Only dhp-hc uses Kotlin — the team chose it for the FHIR gateway because FHIR operations are naturally async and coroutines model them cleanly.

**vs alternatives:**
- **Java**: more verbose; no coroutines (only CompletableFuture chains or reactive Mono/Flux).
- **Scala**: also JVM but steeper learning curve and slower compilation.
- **Groovy**: dynamic typing loses compile-time safety.

### How do we use it?
Kotlin compiles to JVM bytecode — interoperable with all Java libraries. `kotlin-spring` Gradle plugin adds `open` to Spring-proxied classes (Kotlin classes are `final` by default, which breaks Spring AOP). `kotlinx-coroutines-reactor` bridges Kotlin coroutines with Project Reactor so `suspend fun` methods work in Spring WebFlux controllers. `@Transactional suspend fun` transactions work via Spring's coroutine adapter.

---

## Spring Boot 3.5.x

### Why do we use it?
Spring Boot eliminates 80% of Spring configuration through classpath-based auto-configuration — add `spring-boot-starter-data-jpa` and you get a configured EntityManagerFactory, HikariCP pool, and transaction manager with zero XML. Built-in Actuator provides health, info, and metrics endpoints out of the box.

**vs alternatives:**
- **Plain Spring Framework**: requires manually wiring every bean; Spring Boot is Spring + conventions.
- **Quarkus**: faster startup and lower memory, but smaller ecosystem and fewer team members know it.
- **Micronaut**: compile-time DI is faster but breaks standard Spring annotations; migration cost is high.
- **Spring Boot 2.x**: used `javax.*` namespace (now `jakarta.*`); Java 11 only; older security and observability APIs.

### How do we use it?
Each service has a `@SpringBootApplication` main class (e.g., `DhpProviderServiceApplication`). Spring Boot auto-detects components via classpath scanning under the main class's package. Profiles (`local`, `dev`, `qa`, `uat`, `prod`) load profile-specific `application-{profile}.yaml` files on top of the base `application.yaml`. `spring.profiles.active` is set by the environment, not hardcoded (except `local` default for local dev).

---

## Spring WebFlux (Netty)

### Why do we use it?
Non-blocking I/O: Netty uses a small number of event-loop threads (typically CPU cores × 2) to handle thousands of concurrent connections, whereas a Tomcat thread pool needs one thread per request. Services like bds-provider fan out to 13 upstream REST calls simultaneously — a reactive pipeline chains them without ever blocking a thread.

**vs alternatives:**
- **Spring MVC (Tomcat)**: one thread per request; at 200 concurrent requests, 200 threads are busy waiting for network I/O. Simpler to debug.
- **Vert.x**: also event-loop based but outside the Spring ecosystem; no Spring Security integration out of the box.
- **Quarkus Reactive**: comparable performance but requires a full platform switch.

### How do we use it?
Controllers return `Mono<T>` (single async value) or `Flux<T>` (stream of values). Outbound HTTP calls use `WebClient` (non-blocking) instead of `RestTemplate`. Reactive chains: `webClient.get().uri(...).retrieve().bodyToMono(ResponseDto.class).map(...).flatMap(...)`. Error handling: `.onErrorResume(...)` or `.onErrorMap(...)`. No thread-blocking calls inside reactive chains (no `Thread.sleep`, no blocking JDBC — use R2DBC or offload to a scheduler).

---

## Spring MVC (Tomcat)

### Why do we use it?
The classic servlet model — synchronous request/response, one thread per request. Easier to reason about and debug than reactive chains. Used in services where concurrency is manageable (bds-demo, bds-assessment, bds-otp, bds-pharmacy, dhp-hc) and where blocking database/SOAP calls are unavoidable anyway.

**vs Spring WebFlux:**
- **WebFlux**: better throughput under high concurrency; harder to debug; can't mix blocking and non-blocking.
- **Spring MVC**: familiar to every Java developer; integrates trivially with JPA, JDBC, and SOAP; stack traces are linear.

### How do we use it?
Controllers return `ResponseEntity<T>` or just `T` (Spring wraps it). `@RestController` + `@GetMapping`/`@PostMapping` define endpoints. `@RequestBody` for JSON input, `@PathVariable`/`@RequestParam` for URL params. Tomcat embedded server; thread pool configured via `server.tomcat.threads.max` (default 200). `RestTemplate` (synchronous) or `WebClient` (usable in servlet mode) for outbound calls.

---

## Spring Data JPA

### Why do we use it?
Eliminates DAO boilerplate — extending `JpaRepository<Entity, ID>` gives you `findById`, `findAll`, `save`, `delete`, and pagination/sorting for free. Method-name query derivation (`findByMemberIdAndPlanType(...)`) auto-generates JPQL without writing SQL.

**vs alternatives:**
- **Raw JDBC**: write every INSERT/SELECT/UPDATE/DELETE by hand — 10× more code for basic CRUD.
- **MyBatis**: maps XML SQL strings to Java interfaces; more control but more boilerplate than JPA for simple cases.
- **jOOQ alone**: type-safe SQL DSL but no repository abstraction; used alongside JPA in DHP for complex queries.
- **R2DBC**: reactive JDBC replacement; not used because most services are on Spring MVC with blocking JDBC.

### How do we use it?
Entities in `model/` or `domain/` packages: `@Entity @Table(name = "provider") class Provider { @Id @GeneratedValue Long id; ... }`. Repositories: `interface ProviderRepository extends JpaRepository<Provider, Long> { List<Provider> findByZipCode(String zip); }`. `@Transactional` on service methods manages transaction boundaries. `ddl-auto: none` — Spring Data JPA **never** creates or drops tables; Liquibase owns all DDL.
