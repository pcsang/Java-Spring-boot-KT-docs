# Backend Engineer — Java / Spring Boot
**TMA Solutions** · +84 28 3997 8000 · sales@tmasolutions.com · https://www.tmasolutions.com

---

## HIGHLIGHTS

3+ years of experience building backend microservices for the Humana Digital Health Platform (DHP).

- Develops Java 17 microservices using Spring Boot 3.5.x on a US enterprise healthcare platform.
- Secures APIs with OAuth2 bearer tokens, JWT validation, and ForgeRock CIAM integration.
- Builds SQL Server and PostgreSQL data access layers using jOOQ DSL and JPA/Hibernate.
- Configures Redis caching with per-cache TTL strategies to speed up token lookups and data retrieval.
- Integrates Apache Kafka for asynchronous event publishing in health assessment workflows.
- Applies Resilience4j circuit breakers and retry patterns to protect downstream API calls.
- Enforces code quality with JaCoCo (85% minimum branch coverage) and SonarQube analysis.
- Works in an Agile/Scrum team using JIRA and Confluence.

---

## TECHNICAL SKILLS

### Programming Languages and Frameworks
- **Java 17**: Spring Boot 3.5.x, Spring MVC (Tomcat), Spring WebFlux (Netty), Spring Data JPA, Spring Security OAuth2
- **Kotlin 2.1.20**: coroutines and null-safety (dhp-hc service)

### Security and Identity
- Spring Security OAuth2 Resource Server: JWT bearer validation and opaque token introspection
- ForgeRock CIAM: client credentials grant and JWT validation against `company_realm`
- Azure AD / Microsoft Entra: JWT resource server configuration and dual-realm pattern
- PlainID PBAC: policy-based access control for fine-grained child-account authorization

### Database
- SQL Server (primary store for 7 of 9 DHP services), PostgreSQL (xiam-waa)
- jOOQ 3.17.x: type-safe SQL DSL for complex read queries, CTEs, and conditional filters
- JPA / Hibernate: ORM for entity lifecycle management and write-side operations
- Liquibase: schema version control and migration execution
- HikariCP: JDBC connection pool configuration

### Caching
- Redis with Jedis client: SSL connections, pooled configuration, per-cache TTL
- Spring Cache abstraction: `@Cacheable`, `@CacheEvict`, `@CachePut` annotations

### Messaging
- Apache Kafka (SASL_SSL): producer configuration, `retries=10000`, `acks=all`
- kafka-clients 3.9.1 / 4.2.0

### Resilience
- Resilience4j: COUNT_BASED circuit breaker, named retry instances, reactive webclient retry

### Build and CI/CD
- Gradle (Kotlin DSL), JaCoCo 0.8.8 (85% branch coverage enforcement), SonarQube Gradle plugin 6.3.1
- JFrog Artifactory (DHP shared library resolution), Docker, GitLab CI

### Collaboration Tools
- REST testing: Postman, Swagger / SpringDoc OpenAPI 2.8.9
- Agile: JIRA, Confluence
- Source control: GitLab

---

## RELEVANT PROJECTS

### Humana Digital Health Platform (DHP)
**Client:** Humana (US Healthcare)
**Duration:** 01/2024 – Present
**Role:** Java Backend Engineer

**Project Introduction:**
Humana DHP is a Spring Boot microservice platform that delivers digital health services to Humana members. The platform consists of nine services: member demographics (bds-demo), health assessment (bds-assessment), OTP (bds-otp), pharmacy lookup (bds-pharmacy), provider search (bds-provider), drug management (dhp-drug), health claims (dhp-hc), identity management (xiam-waa), and web experience (bds-we). The platform uses ForgeRock CIAM as its identity backbone and enforces strict healthcare data security rules across all services.

**Duties:**
- Developed REST endpoints and reactive API handlers using Java 17, Spring MVC, and Spring WebFlux.
- Implemented a multi-layer Spring Security filter chain — SecurityHeaderFilter, CredentialsFilter, MemberIdentifierFilter — for every service.
- Configured JWT validation against ForgeRock CIAM (`company_realm`) for inbound requests in bds-demo, bds-assessment, and bds-provider.
- Set up opaque token introspection via ForgeRock CIAM for bds-otp, bds-pharmacy, dhp-drug, and xiam-waa.
- Integrated Azure AD (Microsoft Entra) as the inbound authentication realm for bds-we and performed a client credentials grant against ForgeRock for outbound calls.
- Used jOOQ DSL alongside JPA/Hibernate to separate complex read queries from JPA-managed entity writes.
- Applied Liquibase changelogs to control schema migrations across SQL Server (7 services) and PostgreSQL (xiam-waa).
- Configured Jedis connection pooling and per-cache TTL strategies for Redis token and application data caching.
- Published SNP and non-SNP health assessment events to Kafka in bds-assessment (SASL_SSL, `retries=10000`, `acks=all`).
- Added Resilience4j COUNT_BASED circuit breaker on PDS in bds-provider and five named retry instances (PDS, GeocodingByZip, MmpPlus, GetPcp, Vericred).
- Configured eight named Resilience4j retry instances and a COUNT_BASED circuit breaker on MyRx in dhp-drug.
- Integrated Apigee Hybrid as the API gateway for provider (bds-provider) and drug (dhp-drug) downstream services.
- Worked with HAPI FHIR 8.8.1 and HL7 toolchain 6.9.7 for FHIR R4 health claims data in dhp-hc.
- Implemented PlainID PBAC policy engine integration in xiam-waa for fine-grained child-account authorization.
- Consumed DHP shared libraries: dhp-security-library (3.x), dhp-multitenancy-utils (1.13.x), dhp-rest-utils (3.0.x), dhp-exception-utils (2.x), dhp-logging-utils (1.x).
- Maintained 85% JaCoCo branch coverage and passed SonarQube quality gates on bds-demo, bds-assessment, and bds-pharmacy.
- Participated in peer code reviews, sprint planning, and sprint demo presentations.

**Technologies:**
- Language / Framework: Java 17, Spring Boot 3.5.x, Spring MVC, Spring WebFlux, Spring Data JPA, Spring Security OAuth2
- Security: ForgeRock CIAM, Azure AD/Entra, JWT, opaque token introspection, PlainID PBAC
- Database: SQL Server, PostgreSQL, jOOQ 3.17.x, JPA/Hibernate, Liquibase, HikariCP
- Caching: Redis, Jedis (SSL + pooled)
- Messaging: Apache Kafka (SASL_SSL), kafka-clients
- Resilience: Resilience4j (circuit breaker, retry)
- API: SpringDoc OpenAPI, Apigee Hybrid, HAPI FHIR 8.8.1
- Build: Gradle, JaCoCo, SonarQube, JFrog Artifactory
- Infrastructure: Docker, GitLab CI, Azure Application Insights (dhp-hc), LaunchDarkly 6.2.1 (dhp-drug)

---

## EDUCATION

[University Name], [City], Vietnam
Bachelor of Science in Software Engineering
