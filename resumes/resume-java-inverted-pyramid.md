# Backend Engineer — Java / Spring Boot
**TMA Solutions**

---

## HIGHLIGHTS

**Java 17 microservice engineer on Humana DHP — nine-service US healthcare platform.**
Delivered production backend across demographics, pharmacy, provider search, drug management, OTP, health assessment, health claims, identity management, and web experience.

- Secured all services with ForgeRock CIAM JWT validation and Azure AD dual-realm authentication.
- Maintained mandatory 85% JaCoCo branch coverage on bds-demo, bds-assessment, and bds-pharmacy.
- Designed Resilience4j circuit-breaker + retry architecture: five instances for bds-provider, eight for dhp-drug.
- Delivered Kafka event pipeline for bds-assessment: SASL_SSL, `retries=10000`, `acks=all`.
- Built type-safe SQL read layer with jOOQ DSL; managed schema versions across nine databases with Liquibase.
- Configured Redis token caching via Jedis with TTL aligned below ForgeRock token expiry to prevent stale-token 401s.

---

## TECHNICAL SKILLS

**Core Production Stack:**
Java 17 · Spring Boot 3.5.x · Spring MVC · Spring WebFlux · Spring Security OAuth2 Resource Server · jOOQ 3.17.x · JPA/Hibernate · SQL Server · PostgreSQL

**Security (Healthcare-Critical):**
ForgeRock CIAM (`company_realm`) · Azure AD/Entra · JWT validation · Opaque token introspection · PlainID PBAC

**Supporting Technologies:**
Redis/Jedis · Apache Kafka (SASL_SSL) · Resilience4j · Liquibase · HikariCP · HAPI FHIR 8.8.1

**Build and Quality:**
Gradle · JaCoCo (85% branch coverage enforcement) · SonarQube · JFrog Artifactory · Docker · GitLab CI

---

## RELEVANT PROJECTS

### Humana Digital Health Platform (DHP)
**Client:** Humana (US Healthcare) | **Duration:** 01/2024 – Present | **Role:** Java Backend Engineer

Nine Spring Boot 3.5.x microservices. Multi-tenant architecture. ForgeRock CIAM identity backbone. US enterprise healthcare client.

**Highest-impact contributions:**
- Owned bds-assessment backend: Kafka publisher (SNP/non-SNP events), Resilience4j CB + retry, ForgeRock JWT auth, 85% JaCoCo coverage, SonarQube gate.
- Owned bds-provider backend: COUNT_BASED circuit breaker on PDS, five named retry instances (PDS, GeocodingByZip, MmpPlus, GetPcp, Vericred), Apigee Hybrid gateway integration.
- Delivered dhp-drug resilience layer: COUNT_BASED CB on MyRx, eight named retry instances, Google IAP service-account auth for HPIE, LaunchDarkly 6.2.1 feature-flag integration.
- Implemented ForgeRock CIAM dual-flow: JWT validation for bds-demo/bds-assessment/bds-provider; opaque introspection for bds-otp/bds-pharmacy/dhp-drug/xiam-waa.

**Standard delivery across all services:**
- Built REST endpoints (Spring MVC) and reactive handlers (Spring WebFlux + Netty).
- Configured `SecurityFilterChain` with ordered custom filters per service.
- Managed SQL Server and PostgreSQL schemas with Liquibase changelogs.
- Applied jOOQ DSL for complex reads; JPA/Hibernate for write-side entity lifecycle.
- Configured Jedis connection pooling and per-cache Redis TTL strategies.

**Supporting contributions:**
- Assisted with HAPI FHIR 8.8.1 and HL7 toolchain 6.9.7 integration in dhp-hc.
- Integrated PlainID PBAC policy engine for xiam-waa child-account authorization.
- Supported Azure AD dual-realm integration in bds-we.
- Consumed DHP shared libraries: dhp-security-library, dhp-multitenancy-utils, dhp-rest-utils, dhp-exception-utils, dhp-logging-utils.
- Participated in peer code reviews, sprint planning, and sprint demos.

**Technologies:**
Java 17 · Spring Boot 3.5.x · Spring Security OAuth2 · ForgeRock CIAM · Azure AD/Entra · jOOQ 3.17.x · JPA/Hibernate · Liquibase · SQL Server · PostgreSQL · Redis/Jedis · Kafka · Resilience4j · Apigee Hybrid · HAPI FHIR 8.8.1 · PlainID PBAC · Gradle · JaCoCo · SonarQube · Docker · GitLab CI

---

## EDUCATION

[University Name], Vietnam
Bachelor of Science in Software Engineering
