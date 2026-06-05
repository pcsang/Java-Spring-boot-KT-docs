tags:: tech-stack, core, spring-boot
alias:: spring-boot-lesson

# Spring Boot 3.5.x

## Overview
Spring Boot eliminates boilerplate Spring configuration by providing opinionated auto-configuration, embedded servers, and starter dependency bundles. You declare what you need; Boot wires it. It solves the "XML hell" and manual bean wiring problem that made plain Spring painful at scale. In production microservices, it means a runnable JAR with health checks, metrics, and externalized config in minutes, not days.

## Why It's Used Here
Every Humana DHP microservice is a Spring Boot 3.5.x application. The platform relies on `application.yml` with profile overlays (`application-dev.yml`, `application-prod.yml`) for environment-specific config. `@ConfigurationProperties` binds typed config trees to POJOs across all services. `@ConditionalOnProperty` gates feature flags and optional integrations — a common pattern when a service may or may not have a downstream dependency configured. Spring Actuator exposes `/actuator/health` and `/actuator/info` endpoints consumed by Kubernetes liveness/readiness probes.

## Core Concepts

- **Auto-configuration** — Boot scans the classpath and registers beans automatically; `@EnableAutoConfiguration` (bundled in `@SpringBootApplication`) drives this via `AutoConfiguration.imports`.
- **Starter dependencies** — Curated Maven/Gradle BOMs (e.g., `spring-boot-starter-web`) pull in a coherent, tested dependency set.
- **Externalized configuration** — Property sources are layered: defaults < `application.yml` < profile-specific YML < env vars < command-line args.
- **`@ConfigurationProperties`** — Binds a prefix-scoped block of YAML to a typed Java record or class with validation support.
- **Actuator** — Production-ready endpoints for health, metrics, env, beans, and custom indicators without writing any HTTP code.
- **Embedded server** — Tomcat/Netty runs inside the JAR; no WAR deployment, no external server lifecycle to manage.
- **`@ConditionalOn*`** — Conditionally register beans based on properties, class presence, or bean existence; essential for optional feature wiring.

## Key Patterns & Code

**1. Typed configuration binding with validation**
```java
@ConfigurationProperties(prefix = "dhp.claims")
@Validated
public record ClaimsServiceProperties(
    @NotBlank String baseUrl,
    @Min(1) @Max(30) int timeoutSeconds,
    boolean retryEnabled
) {}

// application.yml
// dhp:
//   claims:
//     base-url: https://claims-api.internal
//     timeout-seconds: 10
//     retry-enabled: true
```
Register with `@EnableConfigurationProperties(ClaimsServiceProperties.class)` or annotate the record with `@Component`.

**2. Profile-scoped beans with `@ConditionalOnProperty`**
```java
@Configuration
public class MessagingConfig {

    @Bean
    @ConditionalOnProperty(name = "dhp.messaging.provider", havingValue = "kafka")
    public MessagePublisher kafkaPublisher(KafkaTemplate<String, Object> template) {
        return new KafkaMessagePublisher(template);
    }

    @Bean
    @ConditionalOnProperty(name = "dhp.messaging.provider", havingValue = "stub", matchIfMissing = true)
    public MessagePublisher stubPublisher() {
        return new NoOpMessagePublisher();
    }
}
```

**3. Custom Actuator health indicator**
```java
@Component
public class DownstreamApiHealthIndicator implements HealthIndicator {

    private final ClaimsClient client;

    @Override
    public Health health() {
        try {
            client.ping();
            return Health.up().withDetail("claims-api", "reachable").build();
        } catch (Exception ex) {
            return Health.down().withDetail("claims-api", ex.getMessage()).build();
        }
    }
}
```

**4. Multi-profile YAML with shared defaults**
```yaml
# application.yml
spring:
  application:
    name: member-service
dhp:
  claims:
    timeout-seconds: 10
    retry-enabled: false

---
spring:
  config:
    activate:
      on-profile: prod
dhp:
  claims:
    base-url: https://claims.prod.internal
    retry-enabled: true

---
spring:
  config:
    activate:
      on-profile: dev
dhp:
  claims:
    base-url: http://localhost:8090
```

**5. Programmatic `ApplicationContext` event after startup**
```java
@Component
public class CacheWarmup implements ApplicationListener<ApplicationReadyEvent> {

    private final ReferenceDataService refData;

    @Override
    public void onApplicationEvent(ApplicationReadyEvent event) {
        refData.preloadAll(); // runs after all beans initialized, server accepting traffic
    }
}
```

## Common Pitfalls

**1. `@Value` on a `@ConfigurationProperties` class** — Mixing `@Value` injection into a `@ConfigurationProperties` POJO silently ignores relaxed binding rules and skips JSR-303 validation. Use only `@ConfigurationProperties` for structured config; use `@Value` only for single, simple properties.

**2. Lazy `@ConditionalOnProperty` evaluation order** — If bean A depends on bean B that is conditionally absent, Boot fails at startup with `NoSuchBeanDefinitionException`, not a clear conditional message. Always provide a fallback bean or use `@Autowired(required = false)` deliberately.

**3. Actuator exposure in production** — Boot 3.x exposes only `health` and `info` over HTTP by default. Manually exposing `env` or `beans` in prod leaks internal config including secrets. Audit `management.endpoints.web.exposure.include` before deploying.

**4. Profile activation via `spring.profiles.active` in YAML** — Setting `spring.profiles.active` inside `application.yml` overrides all external activation (env vars, command-line). This breaks Kubernetes profile injection. Use `spring.config.activate.on-profile` inside document blocks instead.

**5. Fat JAR layering ignored** — Building with `./mvnw package` without the Spring Boot Maven plugin produces a non-executable JAR. Also, not using layered JARs (`<layers><enabled>true</enabled></layers>`) bloats Docker image rebuild times because all deps re-copy on every code change.

## Quick Reference

- `@SpringBootApplication` — combines `@Configuration`, `@EnableAutoConfiguration`, `@ComponentScan`
- `@ConfigurationProperties(prefix = "...")` — bind YAML subtree to typed class
- `@EnableConfigurationProperties(Foo.class)` — explicit registration when not using `@Component`
- `@ConditionalOnProperty(name, havingValue, matchIfMissing)` — conditional bean registration
- `@ConditionalOnMissingBean` — register only if no other bean of that type exists
- `@Profile("prod")` — activate bean only under named profile
- `management.endpoints.web.exposure.include=health,info,metrics` — actuator endpoint exposure
- `management.endpoint.health.show-details=always` — expose full health detail
- `spring.config.activate.on-profile` — document-level profile guard in multi-doc YAML
- `./mvnw spring-boot:run -Dspring-boot.run.profiles=dev` — run with profile
- `./mvnw spring-boot:build-image` — build OCI image via Cloud Native Buildpacks
- `SpringApplication.setAdditionalProfiles(...)` — programmatic profile activation in tests
- `@SpringBootTest(webEnvironment = RANDOM_PORT)` — integration test with full context

## Practice Questions

1. **Conceptual (Developer)** — A colleague adds `@Value("${dhp.claims.timeout-seconds}")` inside a `@ConfigurationProperties` class. What breaks and why?

2. **Practical (Developer)** — You need a `RestClient` bean wired only when `dhp.upstream.enabled=true`, with a no-op fallback otherwise. Write the configuration class.

3. **Conceptual (Architect)** — A DHP service must run in three environments (dev, staging, prod) with different external URLs but shared timeouts. What YAML structure and Spring mechanisms enforce this without duplicating the timeout value?

4. **Practical (Developer)** — The Kubernetes readiness probe hits `/actuator/health` and gets `UP`, but the downstream claims API is down. What change makes the probe reflect the real dependency state?

5. **Architect perspective** — Auto-configuration can silently wire beans you didn't intend (e.g., an embedded H2 datasource when a `DataSource` bean is expected from RDS). How would you detect and prevent accidental auto-configuration in a production service?
