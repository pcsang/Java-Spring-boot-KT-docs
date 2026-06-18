# Backend Engineer — Java / Spring Boot
**TMA Solutions**

---

## HIGHLIGHTS

3+ years. Nine microservices. Humana Digital Health Platform.

- Writes Java 17 microservices on Spring Boot 3.5.x.
- Secures APIs with OAuth2, JWT, and ForgeRock CIAM.
- Queries SQL Server and PostgreSQL. Uses jOOQ DSL and JPA.
- Caches tokens in Redis. Uses Jedis. Controls TTL per cache.
- Publishes health events to Kafka. SASL_SSL transport.
- Protects downstream calls with Resilience4j circuit breakers.
- Ships at 85% JaCoCo branch coverage. Clears SonarQube gates.

---

## TECHNICAL SKILLS

- **Languages:** Java 17, Kotlin 2.1.20
- **Frameworks:** Spring Boot 3.5.x · Spring MVC · Spring WebFlux · Spring Data JPA · Spring Security OAuth2
- **Security:** ForgeRock CIAM · Azure AD/Entra · JWT · opaque token introspection · PlainID PBAC
- **Database:** SQL Server · PostgreSQL · jOOQ 3.17.x · JPA/Hibernate · Liquibase · HikariCP
- **Cache:** Redis · Jedis (SSL, pooled)
- **Messaging:** Apache Kafka (SASL_SSL) · kafka-clients 3.9.1 / 4.2.0
- **Resilience:** Resilience4j — circuit breaker, retry
- **Build:** Gradle · JaCoCo · SonarQube · JFrog Artifactory · Docker · GitLab CI

---

## RELEVANT PROJECTS

### Humana Digital Health Platform (DHP)
**Client:** Humana (US Healthcare) | **Duration:** 01/2024 – Present

Nine Spring Boot 3.5.x microservices. Healthcare data for millions of US members. ForgeRock CIAM as identity backbone.

**Duties:**
- Built REST endpoints and reactive handlers. Java 17, Spring MVC and Spring WebFlux.
- Configured Spring Security filter chains. SecurityHeaderFilter → CredentialsFilter → MemberIdentifierFilter.
- Validated JWT tokens against ForgeRock CIAM (`company_realm`) in three services.
- Ran opaque token introspection via ForgeRock in four services.
- Integrated Azure AD as inbound auth for bds-we. Acquired ForgeRock token outbound separately.
- Wrote complex SQL with jOOQ DSL. Used JPA only for entity write lifecycle.
- Applied Liquibase changelogs. SQL Server on seven services. PostgreSQL on xiam-waa.
- Pooled Redis connections with Jedis. Set per-cache TTLs. Prevented stale token 401s.
- Published SNP and non-SNP events to Kafka. SASL_SSL. `retries=10000`. `acks=all`.
- Added COUNT_BASED circuit breaker on PDS in bds-provider. Added five named retry instances.
- Added eight named retry instances to dhp-drug. COUNT_BASED CB on MyRx.
- Integrated Apigee Hybrid gateway for bds-provider and dhp-drug downstream calls.
- Worked with HAPI FHIR 8.8.1 for HL7 R4 health claims in dhp-hc.
- Implemented PlainID PBAC in xiam-waa for child-account authorization.
- Hit 85% branch coverage. JaCoCo. Passed SonarQube on every build.
- Used DHP shared libs: dhp-security-library · dhp-multitenancy-utils · dhp-rest-utils.

**Technologies:**
Java 17 · Spring Boot 3.5.x · Spring Security OAuth2 · ForgeRock CIAM · Azure AD/Entra · jOOQ 3.17.x · JPA/Hibernate · Liquibase · SQL Server · PostgreSQL · Redis/Jedis · Kafka · Resilience4j · Apigee · HAPI FHIR 8.8.1 · PlainID PBAC · Gradle · JaCoCo · Docker · GitLab CI

---

## EDUCATION

[University Name] — Bachelor of Software Engineering
