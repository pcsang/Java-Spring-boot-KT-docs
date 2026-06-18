# Database

---

## Microsoft SQL Server

### Why do we use it?
Enterprise relational database with strong Java/JDBC support, HA/DR features (Always On Availability Groups), and deep integration with Azure (Azure SQL). Humana's enterprise standard — shared SQL Server infrastructure, existing DBA expertise, and compliance tooling. 7 of 9 DHP services store their primary data in SQL Server.

**vs alternatives:**
- **PostgreSQL**: open-source, excellent SQL compliance; used by xiam-waa (team/data-ownership boundary decision). Not Humana's enterprise standard for most services.
- **MySQL**: weaker enterprise features (less robust transactions, no window functions until 8.0, weaker HA).
- **Oracle**: expensive licensing; Humana has standardized on SQL Server for new cloud services.
- **NoSQL (Cosmos DB, DynamoDB)**: no ACID transactions; relational data model (provider, member, plan relationships) fits SQL naturally.

### How do we use it?
JDBC URL pattern: `jdbc:sqlserver://${SQL_DATABASE_URL};databaseName=${SQL_DATABASE_NAME}`. All services use `SQLServer2012Dialect` — this is the Hibernate dialect name, but it is forward-compatible with SQL Server 2016/2019/2022. `ddl-auto: none` means Hibernate never touches the schema; Liquibase owns all DDL. Connection managed by HikariCP. Azure SQL (cloud-hosted SQL Server) used in NPE and PRD tiers.

---

## PostgreSQL

### Why do we use it?
xiam-waa uses PostgreSQL exclusively. PostgreSQL is the most standards-compliant open-source relational database — superior CTEs, window functions, `JSONB` columns, and full-text search compared to MySQL. The `?reWriteBatchedInserts=true` JDBC connection parameter dramatically speeds up bulk INSERTs, relevant for user-lifecycle operations where many child-account rows may be inserted in one transaction.

**vs SQL Server:** PostgreSQL is open-source (no licensing cost), often preferred for greenfield services or when a team has PostgreSQL expertise. xiam-waa's choice is likely a team or data-ownership boundary decision — WAA user data is managed separately from the BDS domain.

### How do we use it?
Driver: `org.postgresql.Driver`. JDBC URL with batch insert optimization: `jdbc:postgresql://${DB_HOST}:5432/${DB_NAME}?reWriteBatchedInserts=true`. jOOQ is the query layer (no JPA entities) — all SQL is explicit and type-safe. `spring-session-jdbc` stores HTTP session state in PostgreSQL, enabling session sharing across multiple xiam-waa pods in AKS.

---

## mssql-jdbc

### Why do we use it?
Microsoft's official and only production-supported JDBC driver for SQL Server. Supports Azure AD authentication, Always Encrypted (column-level encryption), Kerberos, and modern TLS. Actively maintained with regular CVE patches.

**vs alternatives:**
- **jTDS (legacy open-source driver)**: unmaintained since 2013; does not support SQL Server 2016+ features; security vulnerabilities.
- **No driver (use Spring Data R2DBC)**: reactive SQL driver exists but most DHP services use blocking JPA/jOOQ — R2DBC would require a full reactive stack migration.

### How do we use it?
Declared as `runtimeOnly` in `build.gradle`: `runtimeOnly 'com.microsoft.sqlserver:mssql-jdbc:12.4.2.jre11'`. Spring Boot auto-registers it via `driverClassName: com.microsoft.sqlserver.jdbc.SQLServerDriver`. Key flag in bds-assessment and bds-otp: `sendStringParametersAsUnicode=false` in the JDBC URL — avoids implicit type conversion from `nvarchar` to `varchar` that would suppress index usage and cause full table scans on string-column queries.

---

## Hibernate / JPA

### Why do we use it?
JPA (Jakarta Persistence API) is the Java standard for ORM. Hibernate is its most mature and widely deployed implementation. Eliminates hand-written INSERT/SELECT/UPDATE/DELETE for most entity CRUD, manages transactions declaratively via `@Transactional`, and handles entity identity, dirty checking, and first-level caching automatically.

**vs alternatives:**
- **Raw JDBC**: write every SQL statement by hand; manage ResultSet mapping, connection handling, and transaction brackets manually — 10× more code.
- **MyBatis**: maps SQL strings (in XML or annotations) to Java interfaces. More control over SQL but more boilerplate than JPA for standard CRUD. Better when fine-grained SQL control matters.
- **jOOQ alone**: type-safe but no repository abstraction. DHP uses jOOQ **alongside** JPA — JPA for entity CRUD, jOOQ for complex joins and reports.
- **Spring Data JDBC**: newer, simpler mapping; no lazy loading or first-level cache. Less ecosystem tooling than JPA/Hibernate.

### How do we use it?
Entity example:
```java
@Entity
@Table(name = "provider")
public class Provider {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(name = "npi_number")
    private String npiNumber;
}
```
`PhysicalNamingStrategyStandardImpl` preserves exact column names (no snake_case auto-conversion). `generate_statistics: true` + `show-sql: true` log query counts and SQL in non-prod. `@Transactional` on service methods manages commit/rollback. Lazy loading default: `@OneToMany` fetches are lazy; use `JOIN FETCH` in JPQL when you need associated entities in the same transaction.

---

## jOOQ

### Why do we use it?
Type-safe SQL DSL — queries are verified at compile time. Misspelling a column name or using a wrong type is a build error, not a runtime exception. jOOQ is used alongside JPA: JPA handles entity CRUD; jOOQ handles complex SQL that JPQL struggles with (multi-table joins, window functions, CTEs, batch operations).

**vs alternatives:**
- **Hibernate JPQL/HQL**: JPQL is string-typed (column names in strings); doesn't support all SQL features (no window functions, limited CTEs). jOOQ generates SQL that SQL Server can fully optimize.
- **MyBatis**: XML SQL strings — type-unsafe, no compile-time feedback. jOOQ generates Java code from the schema.
- **QueryDSL**: similar concept to jOOQ (type-safe queries) but less actively maintained and smaller community.
- **Raw JDBC**: no type safety, entirely manual.

### How do we use it?
`jooq-codegen` generates `Tables`, `Records`, and optional `DAOs` from the live database schema or Liquibase changelogs. Query example:
```java
dsl.select(PROVIDER.NPI_NUMBER, PROVIDER.LAST_NAME)
   .from(PROVIDER)
   .join(PROVIDER_NETWORK).on(PROVIDER.ID.eq(PROVIDER_NETWORK.PROVIDER_ID))
   .where(PROVIDER.ZIP_CODE.eq(zip))
   .orderBy(PROVIDER.LAST_NAME.asc())
   .fetchInto(ProviderDto.class);
```
Spring Boot auto-configures `DSLContext` from the shared `DataSource`. jOOQ dialect set in yaml: `sql.dialect: SQLServer2012`.

---

## Liquibase

### Why do we use it?
Database schema changes must be versioned alongside code — Liquibase tracks every applied changeset in a `DATABASECHANGELOG` table so the same migration never runs twice on any environment. All DHP services use `ddl-auto: none` — Hibernate never creates or modifies tables; Liquibase owns all DDL.

**vs alternatives:**
- **Flyway**: similar concept using SQL migration files in sequential order (V1, V2, V3). Less flexible than Liquibase (no rollback support, no YAML/XML changesets). Liquibase supports both SQL and XML/YAML changesets and has an explicit rollback path.
- **Manual DDL scripts**: no tracking — impossible to know which environments have which schema version. No rollback. No CI enforcement.
- **`ddl-auto: create/update`**: dangerous in production — Hibernate may drop columns it can't see in the entity, destroying data.

### How do we use it?
Changelogs live in `src/main/resources/db/`. Master changelog includes child files:
```xml
<include file="db/changelog/001-initial-schema.xml"/>
<include file="db/changelog/002-add-index.xml"/>
```
Spring Boot runs Liquibase at startup before the application handles requests — schema is always current before the first API call. Each changeset has a unique `id` + `author`. CI pipeline runs against the target environment; if a changeset fails, the deployment fails (no partial migrations).

---

## HikariCP

### Why do we use it?
The fastest JDBC connection pool on the JVM — benchmark winner for both throughput and latency at high concurrency. Spring Boot 3.x uses HikariCP as its default connection pool (replaces Tomcat JDBC Pool from Spring Boot 2.x).

**vs alternatives:**
- **Apache DBCP2**: 2–3× slower than HikariCP under high concurrency; larger footprint.
- **C3P0**: old; complex configuration; known for connection leak issues.
- **Tomcat JDBC Pool**: previous Spring Boot default; slower than HikariCP.

### How do we use it?
Auto-configured by Spring Boot — no explicit bean declaration needed. Key tuning properties:
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      max-lifetime: 600000     # bds-otp: recycle before SQL Server's idle timeout
      connection-timeout: 30000
```
Pool metrics exposed via Actuator (`/actuator/metrics/hikaricp.*`). In bds-otp, `maxLifetime: 600s` is set explicitly to recycle connections before SQL Server closes idle connections (SQL Server default idle timeout is ~30 min, but network firewalls may kill connections earlier).

---

## H2 (test only)

### Why do we use it?
Zero-setup in-memory SQL database — no Docker, no SQL Server instance needed for unit/integration tests. Tests start in milliseconds. Spring Boot switches to H2 automatically when it's on the test classpath and no `DataSource` URL is configured.

**vs alternatives:**
- **Testcontainers (real SQL Server)**: runs actual SQL Server in Docker — accurate but adds 10–30s startup per test run; requires Docker in CI.
- **Mocking the repository layer**: hides real SQL bugs; brittle to refactoring.
- **H2 caveat**: H2's SQL dialect differs from SQL Server's T-SQL. Some SQL Server-specific syntax (e.g., `TOP`, certain date functions) needs a compatibility mode or workaround. DHP services use `SQLServer2012Dialect` in production but H2's `Mode=MSSQLServer` in tests.

### How do we use it?
In `build.gradle`: `testImplementation 'com.h2database:h2'`. Spring Boot detects H2 on the test classpath and auto-configures an in-memory datasource. Liquibase runs the same changelogs against H2 at test startup — the same schema creation path exercises the migrations. `@SpringBootTest` loads the full context; `@DataJpaTest` loads only the JPA slice (faster).
