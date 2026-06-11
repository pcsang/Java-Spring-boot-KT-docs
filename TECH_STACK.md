# DHP Platform — Consolidated Tech Stack

> Cross-project reference across all 9 analyzed services.  
> Sources: `build.gradle` + `application.yaml` screenshots per project.

---

## Core Runtime

| Service | Language | Spring Boot | HTTP Server | Reactive Client |
|---|---|---|---|---|
| **bds-demo** | Java 17 | 3.5.x | Tomcat (Servlet MVC) | AsyncHttpClient + WebFlux |
| **bds-we** | Java 17 | 3.5.12 | Servlet MVC | Spring WebFlux `WebClient` |
| **xiam-waa** | Java 17 | 3.5.14 | WebFlux (Netty) | Spring WebFlux `WebClient` |
| **bds-assessment** | Java 17 | 3.5.6 | Tomcat 11.0.21 | AsyncHttpClient 3.0.9 + Reactor Netty 1.2.8 |
| **bds-otp** | Java 17 | 3.5.6 | Tomcat | Reactor Netty 1.2.8 / OkHttp3 5.1.0 |
| **bds-pharmacy** | Java 17 | 3.5.6 | Tomcat 10.1.52 | Reactor Netty 1.2.8 |
| **bds-provider** | Java 17 | 3.5.6 | Netty (WebFlux) | Reactor Netty 1.2.8 |
| **dhp-drug** | Java 17 | _(no explicit BOM)_ | Netty (WebFlux) | Reactor Netty 1.2.8 |
| **dhp-hc** | **Kotlin 2.1.20** / JVM 17 | **3.5.12** | Tomcat | Reactor Netty 1.2.16 |

---

## Security / Auth

| Service | Inbound Auth Method | Identity Provider | Key Config |
|---|---|---|---|
| **bds-demo** | JWT (`jwttoken`) | ForgeRock CIAM `company_realm` | `DHPWebSecurityConfigurerAdapter` + `dhp-security-utils` |
| **bds-we** | JWT | **Azure AD / Entra** (inbound) + ForgeRock (outbound) | issuer `login.microsoftonline.com/${tenant-id}/v2.0` |
| **xiam-waa** | Opaque token introspection | ForgeRock CIAM | `INTROSPECTION_URI`, `CLIENT_IDS` |
| **bds-assessment** | JWT (`jwttoken`) | ForgeRock CIAM `company_realm` | `FORGE_ROCK_TOKEN_INFO_URL` → tokeninfo |
| **bds-otp** | Opaque token introspection | ForgeRock CIAM `company_realm` | `FORGE_ROCK_INTROSPECTION_URI` |
| **bds-pharmacy** | Opaque token introspection | ForgeRock CIAM `company_realm` | `FORGE_ROCK_INTROSPECTION_URI` |
| **bds-provider** | JWT (`jwttoken`) | ForgeRock CIAM `company_realm` | `token-info-url: .../tokeninfo` |
| **dhp-drug** | Opaque token introspection | ForgeRock CIAM | `FORGE_ROCK_INTROSPECTION_URI` |
| **dhp-hc** | Opaque token (proxied) | **DHP OAuth Proxy** (not ForgeRock directly) | `INTROSPECTION_PROXY_URI` |

> **Pattern split:** JWT services (bds-demo, bds-assessment, bds-provider) validate tokens locally against the ForgeRock tokeninfo URL. Opaque-token services (bds-otp, bds-pharmacy, dhp-drug, xiam-waa) call ForgeRock introspection on every request. dhp-hc uniquely routes through the DHP OAuth Proxy layer.

---

## Database

| Service | Engine | Driver | ORM | Migration | Notes |
|---|---|---|---|---|---|
| **bds-demo** | SQL Server | `mssql-jdbc` (version unspecified) | JPA + Hibernate + jOOQ | Liquibase | `SQLServer2012Dialect`; named datasource bean |
| **bds-we** | SQL Server | `mssql-jdbc` | JPA + jOOQ | Liquibase | HikariCP max-pool-size 5 |
| **xiam-waa** | **PostgreSQL** | `org.postgresql.Driver` | jOOQ only (no JPA repos) | Liquibase | `?reWriteBatchedInserts=true`; spring-session-jdbc |
| **bds-assessment** | SQL Server | `mssql-jdbc:10.2.4.jre11` | JPA + jOOQ | Liquibase 4.20.0 | `sendStringParametersAsUnicode=false` |
| **bds-otp** | SQL Server | `mssql-jdbc:11.2.3.jre17` | JPA + jOOQ 3.17.15 | Liquibase 4.19.1 | Hikari maxLifetime 600 s, pool-size 10 |
| **bds-pharmacy** | SQL Server | `mssql-jdbc:12.4.2.jre11` | JPA + jOOQ 3.17.15 | Liquibase 4.22.0 | `SQLServer2012Dialect`; jOOQ `SQLSERVER2012` |
| **bds-provider** | SQL Server | `mssql-jdbc:12.4.2.jre11` | JPA + jOOQ 3.17.2 | Liquibase 4.24.0 | `SQLServer2012Dialect` |
| **dhp-drug** | SQL Server _(inferred)_ | _(not confirmed in yaml)_ | JPA + Hibernate | _(unconfirmed)_ | No datasource block visible in yaml screenshots |
| **dhp-hc** | SQL Server | `mssql-jdbc:12.4.3.jre11` | Spring Data JPA | Liquibase 4.22.0 | — |

---

## Caching

| Service | Cache Store | Client | TTL Strategy |
|---|---|---|---|
| **bds-demo** | Redis | Jedis (SSL, pooled) | Per-cache TTL via env vars (8 named caches) |
| **bds-we** | — | — | — |
| **xiam-waa** | Redis | Jedis (SSL, pooled) | `REDIS_TTL_DEFAULT` env var |
| **bds-assessment** | Redis | Jedis | `ttlDefault: 1` (JaCoCo excludes cache classes) |
| **bds-otp** | Redis | Jedis | `OTP_REDIS_CACHE_ACCESS_TOKEN_TTL` (access-token cache) |
| **bds-pharmacy** | — | — | — |
| **bds-provider** | Redis | Jedis | `connectTimeoutInSeconds: 60` |
| **dhp-drug** | — | — | — |
| **dhp-hc** | Redis | Jedis 3.8.0 | Session/token state cache |

---

## Messaging

| Service | Technology | Protocol | Topics / Config |
|---|---|---|---|
| **bds-assessment** | Apache Kafka | SASL_SSL / PLAIN | `KAFKA_TOPIC_IS_SNP` + `KAFKA_TOPIC_NON_SNP`; retries 10000; acks all; toggleable via `KAFKA_ENABLE` |
| **bds-otp** | Kafka on classpath | — | `kafka-clients:3.9.1` on classpath; **not configured** in yaml |
| **bds-we** | Kafka on classpath | — | `kafka-clients:4.2.0` on classpath; **not configured** in yaml |
| _(all others)_ | — | — | No Kafka dependency |

---

## Resilience

| Service | Circuit Breaker | Retry | Notes |
|---|---|---|---|
| **bds-demo** | — | — | Error handling via `CustomCacheErrorHandler` |
| **bds-we** | — | Yes (Resilience4j) | 4 named instances: CoreApi, AuthApi, SecurityAdmin, healthCheck (3 attempts / 1000 ms) |
| **xiam-waa** | — | — | — |
| **bds-assessment** | Yes (Resilience4j 2.0.2) | Yes | CB + retry on Demographics Config + Core API |
| **bds-otp** | — | Yes (Resilience4j) | 2 named retry instances: `externalServiceForgeRockApi`, `healthCheck`; + reactive `webclient-retry-config` block |
| **bds-pharmacy** | — | — | — |
| **bds-provider** | **Yes** (COUNT_BASED on PDS) | Yes (5 instances) | CB on PDS; retry on PDS, GeocodingByZip, MmpPlus, GetPcp, Vericred |
| **dhp-drug** | **Yes** (COUNT_BASED on MyRx) | Yes (8+ instances) | CB on MyRx; retry on FDB, OTC, MyRx, OML, CoreApi, PSH, HPIE, HealthCheck; retry aspect order: 2 |
| **dhp-hc** | — | — | — |

---

## Special / Unique Technologies

| Service | Unique Technology | Purpose |
|---|---|---|
| **bds-demo** | Spring WS + JAXB (SOAP) | Enterprise Address Service (EAS) + Encryption Service |
| **bds-we** | Vue.js SPA hosting | `RouterController` serves SPA; Azure AD login redirect |
| **xiam-waa** | PlainID (PBAC) | Child-account / authorization policy engine |
| **bds-pharmacy** | Coveo REST Search v2 | Full-text/faceted pharmacy search |
| **bds-provider** | Apigee Hybrid (4 downstreams) | PDS, GeoByZip, MMP Plus, MIP Service route via Apigee |
| **dhp-drug** | Apigee Hybrid (3 downstreams) | OTC, OML, Allergies/Vaccinations route via Apigee |
| **dhp-drug** | Google IAP (HPIE) | `google-auth-library-oauth2` + service account JSON for HPIE |
| **dhp-drug** | LaunchDarkly 6.2.1 | Runtime feature flags |
| **dhp-hc** | HAPI FHIR 8.8.1 | R4 + DSTU2 structures; HL7 toolchain 6.9.7; Caffeine cache |
| **dhp-hc** | Kotlin 2.1.20 + Coroutines | Only Kotlin service in the portfolio |
| **dhp-hc** | Azure Application Insights | APM / telemetry |
| **dhp-hc** | DHP OAuth Proxy | Indirect token introspection (decoupled from ForgeRock) |

---

## DHP Shared Libraries

| Library | bds-demo | bds-we | xiam-waa | bds-assessment | bds-otp | bds-pharmacy | bds-provider | dhp-drug | dhp-hc |
|---|---|---|---|---|---|---|---|---|---|
| `dhp-security-library` | `dhp-security-utils` | — | `3.2.2` | `3.3.2` | `2.2.4` | `3.2.2` | `3.3.2` | `dhp-security:0.0.2` | `2.2.4` |
| `dhp-healthcheck-utils` | ✓ | ✓ | `0.1.5` | `0.1.5` | `0.1.5` | `0.1.7` | `0.0.2` | `0.1.5` | `0.1.5` |
| `dhp-multitenancy-utils` | `dhp-multitenant-utils` | — | — | `1.13.5` | `1.0.0` | `1.13.5` | `1.13.5` | `1.0.0` | _(via DHP_MULTI_TENANTS)_ |
| `dhp-rest-utils` | ✓ | — | — | `3.0.5` | `dhp-rest-utils-lite:1.0.8` | `3.0.5` | `3.0.5` | `3.0.4` | — |
| `dhp-resilience-utils` | — | ✓ | — | — | `1.0.0` | — | `1.0.0` | `1.0.0` | — |
| `dhp-logging-utils` | — | — | — | `1.0.0` | `0.0.2-SNAPSHOT` | `1.0.0` | `1.0.0` | `0.0.2-SNAPSHOT` | `0.0.3` |
| `dhp-exception-utils` | ✓ | — | — | `2.3.1` | `2.3.1` | `2.3.1` | `2.3.1` | `2.4.1` | `2.3.1` |
| `dhp-validation-utils` | — | — | — | `3.0.2` | — | `3.0.2` | `3.0.2` | `3.0.2` | — |
| `dhp-core-api-utils` | ✓ | — | — | `1.13.2` | `1.13.2` | `1.13.2` | — | `1.13.2` | — |
| `dhp-service-utils` | ✓ | ✓ | — | `2.0.1-SNAPSHOT` | `2.0.1` | — | `2.0.0` | `2.0.1` | — |
| `dhp-filter-utils` | ✓ | — | — | — | — | `2.0.3` | — | `2.0.3` | — |
| `dhp-analytics-util` | — | ✓ | — | — | `0.3.0` | — | — | — | — |
| `dhp-epss-pfp-utils` | — | — | — | — | — | — | `3.0.0` | — | — |

> `✓` = library confirmed present, version not recorded in analyzed files.

---

## Build & CI

| Service | Group ID | JaCoCo Min | SonarQube Key |
|---|---|---|---|
| **bds-demo** | `com.humana.dhpdemographicservice` | 0.85 (85%) | `Consumer.ConsumerHub.cloud30-dige-bds-dhp-demographic-service` |
| **bds-we** | `com.humana.dha.dhp` | — | — |
| **xiam-waa** | `com.humana.dha.xiam` | — | — |
| **bds-assessment** | `com.humana.dhpassessmentservice` | 0.85 (85%) | `Consumer.ConsumerHub.cloud30-dige-bds-dhp-assessment-service` |
| **bds-otp** | `com.humana.dha.dhp` | — | `Consumer.ConsumerHub.cloud30-dige-bds-dhp-otp-service` |
| **bds-pharmacy** | `com.humana.dhppharmacysvc` | 0.85 (85%) | `Consumer.ConsumerHub.cloud30-dige-bds-dhp-pharmacy-service` |
| **bds-provider** | `com.humana.dhpprovidersvc` | 0.0 (placeholder) | `Consumer.ConsumerHub.cloud30-dige-bds-dhp-provider-svc` |
| **dhp-drug** | `com.humana.dha.dhp` | — | `Consumer.ConsumerHub.cloud30-dige-bds-dhp-drug-svc` |
| **dhp-hc** | `com.humana.connect` | — | `None.Cloud.DigitalHealthPlatform` |

---

*Generated 2026-06-08 — source: per-project ANALYSIS.md files (build.gradle + application.yaml screenshots only)*

---

## Master Tech Stack Checklist

> Flat inventory of every distinct technology across the DHP platform. Use as a learning checklist, interview-prep list, or onboarding tracker.

| | Technology | Version(s) | Category | Description |
|---|---|---|---|---|
| [ ] | Java | 17 | Runtime | General-purpose OOP language that compiles to JVM bytecode |
| [ ] | Kotlin | 2.1.20 | Runtime | JVM language with null-safety, coroutines, and concise syntax; used by dhp-hc only |
| [ ] | Spring Boot | 3.5.6 – 3.5.14 | Framework | Opinionated auto-configuration wrapper over the Spring ecosystem |
| [ ] | Spring WebFlux (Netty) | Boot-managed | Framework | Non-blocking reactive web framework built on Project Reactor + Netty |
| [ ] | Spring MVC (Tomcat) | Boot-managed | Framework | Classic servlet-based synchronous web framework backed by Tomcat |
| [ ] | Spring Data JPA | Boot-managed | Framework | Repository abstraction that reduces JPA/Hibernate boilerplate |
| [ ] | Spring Security OAuth2 Resource Server | 6.5.9 | Security | Validates JWT or opaque Bearer tokens on every inbound HTTP request |
| [ ] | ForgeRock CIAM | — | Security | Humana's Customer Identity platform — issues tokens and hosts the tokeninfo/introspection endpoints |
| [ ] | Azure AD / Entra | — | Security | Microsoft cloud identity — JWT issuer for bds-we inbound authentication |
| [ ] | Nimbus Jose JWT | 10.0.2 | Security | Java library for parsing, signing, and verifying JWTs (used by Spring Security under the hood) |
| [ ] | DHP OAuth Proxy | — | Security | Internal proxy that delegates opaque-token introspection on behalf of dhp-hc |
| [ ] | PlainID PBAC | — | Security | Policy-Based Access Control engine for fine-grained child-account permissions in xiam-waa |
| [ ] | Microsoft SQL Server | — | Database | Microsoft relational database; primary store for 7 of 9 services |
| [ ] | PostgreSQL | — | Database | Open-source relational database; used by xiam-waa only |
| [ ] | mssql-jdbc | 10.2.4 – 12.4.3.jre11 | Database | Microsoft JDBC driver for SQL Server connectivity from Java |
| [ ] | Hibernate / JPA | Boot-managed | Database | ORM framework mapping Java entity classes to database tables |
| [ ] | jOOQ | 3.17.2 – 3.17.15 | Database | Type-safe SQL DSL with code-generated record/table classes; used alongside JPA |
| [ ] | Liquibase | 4.19.1 – 4.24.0 | Database | Database schema version control and migration runner |
| [ ] | HikariCP | Boot-managed | Database | High-performance JDBC connection pool (Spring Boot default) |
| [ ] | H2 (test only) | Boot-managed | Database | Lightweight in-memory SQL database used only in unit/integration tests |
| [ ] | Redis | — | Cache | In-memory key-value store for token caching and session data |
| [ ] | Jedis | Boot-managed | Cache | Synchronous Java client library for Redis |
| [ ] | Caffeine | Boot-managed | Cache | High-performance in-process local cache; used by dhp-hc for FHIR context |
| [ ] | Apache Kafka | — | Messaging | Distributed event-streaming platform; bds-assessment publishes SNP/non-SNP events |
| [ ] | kafka-clients | 3.9.1 / 4.2.0 | Messaging | Official Java producer/consumer client library for Apache Kafka |
| [ ] | Resilience4j | 2.0.2 | Resilience | Lightweight library for circuit-breaker, retry, and rate-limiter patterns |
| [ ] | Project Reactor Netty | 1.2.8 – 1.2.16 | HTTP Client | Non-blocking HTTP client/server built on Netty; underlying transport for WebClient |
| [ ] | AsyncHttpClient | 3.0.9 | HTTP Client | Async HTTP client based on Netty; used by bds-demo and bds-assessment |
| [ ] | OkHttp3 | 5.1.0 | HTTP Client | Square's HTTP client known for connection pooling; used by bds-otp |
| [ ] | Apache HttpComponents HttpClient | 4.5.13 | HTTP Client | Mature synchronous HTTP client; used by bds-provider |
| [ ] | HAPI FHIR | 8.8.1 | API / FHIR | Reference implementation of HL7 FHIR R4 and DSTU2; core of dhp-hc |
| [ ] | HL7 toolchain | 6.9.7 | API / FHIR | Core HL7/FHIR validation rules and structure definitions |
| [ ] | SpringDoc OpenAPI | 2.8.9 | API Docs | Auto-generates OpenAPI 3 spec and serves embedded Swagger UI |
| [ ] | Jackson | 2.21.1 | Serialization | De-facto Java JSON serialization/deserialization library |
| [ ] | Google Protobuf | 4.28.2 | Serialization | Binary serialization format for compact, schema-driven data transfer |
| [ ] | JAXB / Jakarta XML WS | 2.1.3 / 4.0.0 | Serialization | XML data binding and SOAP web-service contract support |
| [ ] | Gson | 2.9.0 | Serialization | Google's lightweight JSON library; simpler alternative to Jackson in specific spots |
| [ ] | Spring WS (SOAP client) | Boot-managed | Integration | Spring abstraction for consuming SOAP web services; bds-demo uses it for EAS |
| [ ] | Vue.js (SPA) | — | Frontend | Progressive JavaScript framework; bds-we serves and hosts the consumer SPA |
| [ ] | Apigee Hybrid | — | Infrastructure | Humana's API gateway layer (`*-apicgw.humana.com`) that adds auth, throttling, and routing |
| [ ] | Azure Application Insights | — | Infrastructure | Microsoft APM — distributed traces, metrics, and telemetry for dhp-hc |
| [ ] | Google Cloud IAP | — | Infrastructure | Identity-Aware Proxy using service-account credentials; secures HPIE calls from dhp-drug |
| [ ] | LaunchDarkly | 6.2.1 | Infrastructure | SaaS feature-flag platform for runtime feature toggling in dhp-drug |
| [ ] | Google Maps Geocoding API | — | External API | Converts addresses or ZIP codes to geographic coordinates |
| [ ] | Coveo REST Search v2 | — | External API | SaaS full-text and faceted search engine powering pharmacy lookup |
| [ ] | Vericred / Ideon | — | External API | Third-party SaaS for provider-network data (in-network status, plan coverage) |
| [ ] | CMS Blue Button | — | External API | CMS government API providing Medicare Part A/B/D claims data |
| [ ] | FDB First Databank | — | External API | Drug reference database for interaction checking and medication data |
| [ ] | HPIE | — | External API | Humana prescription / Rx backend, accessed from dhp-drug via Google IAP |
| [ ] | Pharmacy Finder | — | External API | Downstream pharmacy-locator service; bds-pharmacy calls it via OAuth2 client-credentials |
| [ ] | DHP Core API | — | External API | Internal DHP service providing member identity, plan enrollment, and profile data |
| [ ] | Lombok | 1.18.28 | Build | Annotation processor that generates getters, setters, builders, and constructors |
| [ ] | Gradle | — | Build | Build automation and dependency management tool used across all DHP services |
| [ ] | JaCoCo | 0.8.8 | Build | Java code-coverage measurement; enforces minimum branch/line thresholds in CI |
| [ ] | SonarQube Gradle plugin | 6.3.1.5724 | Build | Static analysis and code-quality gate integrated into the Gradle build |
| [ ] | JFrog Artifactory | — | Build | Artifact repository for publishing and resolving DHP shared library JARs |
| [ ] | dhp-security-library | 2.2.4 – 3.3.2 | DHP Shared Lib | Shared OAuth2/ForgeRock security configuration adapter for DHP services |
| [ ] | dhp-healthcheck-utils | 0.0.2 – 0.1.7 | DHP Shared Lib | Common `/healthcheck` endpoint wiring and response format |
| [ ] | dhp-multitenancy-utils | 1.0.0 – 1.13.5 | DHP Shared Lib | Multi-tenant request routing and tenant-context propagation across services |
| [ ] | dhp-rest-utils / dhp-rest-utils-lite | 1.0.8 / 3.0.4 – 3.0.5 | DHP Shared Lib | Base REST client helpers — WebClient configuration and security-header propagation |
| [ ] | dhp-resilience-utils | 1.0.0 | DHP Shared Lib | Shared Resilience4j circuit-breaker and retry configuration wrappers |
| [ ] | dhp-logging-utils | 0.0.2 – 1.0.0 | DHP Shared Lib | Structured logging setup — MDC field registration and console log patterns |
| [ ] | dhp-exception-utils | 2.3.1 – 2.4.1 | DHP Shared Lib | Common exception types and global `@ControllerAdvice` error handler |
| [ ] | dhp-validation-utils | 3.0.2 | DHP Shared Lib | Shared request validation helpers and custom constraint annotations |
| [ ] | dhp-core-api-utils | 1.13.2 | DHP Shared Lib | Typed HTTP client for calling the DHP Core API (member/plan data) |
| [ ] | dhp-service-utils | 2.0.0 – 2.0.1 | DHP Shared Lib | General-purpose service-layer utilities shared across DHP microservices |
| [ ] | dhp-filter-utils | 2.0.3 | DHP Shared Lib | HTTP request filter utilities for header validation and input sanitization |
| [ ] | dhp-analytics-util | 0.3.0 | DHP Shared Lib | Client for async fire-and-forget analytics event publishing |
| [ ] | dhp-epss-pfp-utils | 3.0.0 | DHP Shared Lib | Typed client for EPSS (Enterprise Provider Search) and PFP (Preferred Provider File) |
