tags:: tech-stack, core, postgresql
alias:: postgresql-lesson

# PostgreSQL

## Overview
PostgreSQL is an open-source relational database that extends standard SQL with features like JSONB, CTEs, window functions, and custom types. It solves the tension between relational integrity and semi-structured data — you get ACID transactions and foreign keys alongside flexible JSON columns. It matters because it handles both structured schema evolution (via Liquibase migrations) and audit/event data (via JSONB) without splitting into two database systems.

## Why It's Used Here
xiam-waa uses `PostgreSQLDialect` with jOOQ to generate type-safe SQL against a PostgreSQL backend. The `user_audit` table stores audit trail entries as JSONB, allowing schema-free event payloads without losing queryability. Spring Session JDBC persists session state in PostgreSQL tables, keeping auth sessions durable across restarts. HikariCP pools connections to avoid handshake overhead on every request. Liquibase manages all DDL — no hand-run scripts, no schema drift between environments.

## Core Concepts
- **JSONB**: Binary JSON storage. Indexed, queryable, faster than JSON for reads. Stores arbitrary audit payloads without schema migrations.
- **WAL (Write-Ahead Log)**: All changes written to log before data pages. Enables crash recovery, replication, and logical decoding.
- **MVCC**: Readers never block writers. Each transaction sees a consistent snapshot. Drives PostgreSQL's high concurrency.
- **Tablespace / Schema**: Logical namespaces inside a database. Separate app tables from session tables without separate databases.
- **TOAST**: Transparent oversized-attribute storage. Large JSONB values automatically compressed and stored off-page.
- **Index types**: B-tree (default), GIN (for JSONB/array containment), GiST (geometric/full-text). Wrong index type = table scan.
- **Connection pooling**: PostgreSQL spawns a process per connection. HikariCP reuses connections to cap that cost.

## Key Patterns & Code

**1. JSONB audit column — store and query**
```sql
-- Migration (Liquibase)
ALTER TABLE user_audit ADD COLUMN payload JSONB NOT NULL DEFAULT '{}';
CREATE INDEX idx_user_audit_payload ON user_audit USING GIN (payload);

-- Query: find all audit events where action = 'LOGIN'
SELECT id, created_at, payload
FROM user_audit
WHERE payload @> '{"action": "LOGIN"}'
ORDER BY created_at DESC;
```

**2. jOOQ query with PostgreSQL dialect**
```java
// DSLContext configured with PostgreSQLDialect
List<UserAuditRecord> records = dsl
    .selectFrom(USER_AUDIT)
    .where(USER_AUDIT.USER_ID.eq(userId))
    .and(USER_AUDIT.CREATED_AT.greaterThan(since))
    .orderBy(USER_AUDIT.CREATED_AT.desc())
    .limit(100)
    .fetch();
```

**3. HikariCP config (application.yml)**
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/xiam_waa
    driver-class-name: org.postgresql.Driver
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
```

**4. Liquibase migration — safe column add**
```xml
<changeSet id="20240601-add-payload-to-audit" author="dev">
    <addColumn tableName="user_audit">
        <column name="payload" type="JSONB">
            <constraints nullable="false"/>
        </column>
    </addColumn>
    <sql>UPDATE user_audit SET payload = '{}'::jsonb WHERE payload IS NULL;</sql>
</changeSet>
```

**5. Spring Session JDBC — session table setup**
```sql
-- Spring auto-creates these if spring.session.jdbc.initialize-schema=always
-- In prod, use Liquibase to manage explicitly:
CREATE TABLE spring_session (
    primary_id         CHAR(36) PRIMARY KEY,
    session_id         CHAR(36) NOT NULL UNIQUE,
    creation_time      BIGINT NOT NULL,
    last_access_time   BIGINT NOT NULL,
    max_inactive_interval INT NOT NULL,
    expiry_time        BIGINT NOT NULL,
    principal_name     VARCHAR(100)
);
CREATE INDEX spring_session_expiry ON spring_session (expiry_time);
```

## Common Pitfalls

**1. Using JSON instead of JSONB for queryable data**
JSON stores raw text, no indexing. Every `@>` query becomes a full scan. Use JSONB whenever you query into the document. Consequence: table scans on audit tables hit hard at scale.

**2. Missing GIN index on JSONB columns**
B-tree indexes don't work for containment (`@>`) or key-existence (`?`) operators. Without a GIN index, queries against `payload` ignore indexes entirely. Always add `USING GIN` when the column is queried.

**3. HikariCP pool size larger than PostgreSQL `max_connections`**
Default PostgreSQL `max_connections` is 100. If multiple app instances each configure `maximum-pool-size=50`, you exceed the limit and get `FATAL: sorry, too many clients`. Calculate: `pool_size * instances < max_connections - superuser_reserved`.

**4. Liquibase changeset modified after deployment**
Liquibase checksums each changeset. Editing a deployed changeset causes `DATABASECHANGELOG` checksum mismatch and blocks startup. Never modify deployed changesets — always add new ones.

**5. N+1 queries through jOOQ without explicit joins**
Fetching a list of users then querying audit records per user in a loop. Each call hits the pool. Use a single jOOQ query with a JOIN or `IN` clause. HikariCP softens but doesn't eliminate the latency; the real cost is round-trips.

## Quick Reference

**psql CLI**
- `\dt` — list tables
- `\d user_audit` — describe table
- `EXPLAIN ANALYZE <query>` — execution plan with actual times
- `\x` — toggle expanded output

**JSONB operators**
- `@>` — contains: `payload @> '{"action":"LOGIN"}'`
- `?` — key exists: `payload ? 'userId'`
- `->>` — extract as text: `payload->>'action'`
- `#>>` — nested path: `payload #>> '{context,ip}'`

**PostgreSQL config keys**
- `max_connections` — total allowed connections
- `shared_buffers` — memory for caching data pages (set to 25% RAM)
- `work_mem` — per-sort/hash memory
- `log_min_duration_statement` — log slow queries (ms)

**Spring / jOOQ config**
- `spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect`
- `spring.session.jdbc.initialize-schema=never` (use Liquibase instead)
- `org.jooq.codegen.maven.plugin` — generates table classes from schema

**Liquibase CLI**
- `mvn liquibase:update` — apply pending changesets
- `mvn liquibase:rollback -Dliquibase.rollbackCount=1` — revert last changeset
- `mvn liquibase:status` — show unapplied changesets

## Practice Questions

1. **Conceptual (Developer):** The `user_audit.payload` column stores login events with a `context` key containing IP and device info. Write the SQL to find all logins from IP `192.168.1.100` in the last 7 days. Which index type makes this fast?

2. **Practical (Developer):** HikariCP is throwing `Connection is not available, request timed out after 30000ms`. The pool size is 20 and the app is single-instance. What are the three most likely causes and how do you confirm each?

3. **Architectural (Architect):** Spring Session JDBC stores session data in PostgreSQL. What are the consistency guarantees this gives you compared to Redis, and what does it cost in terms of write latency per request?

4. **Practical (Developer):** You need to add a `severity` field to all existing `user_audit` JSONB payloads and make it queryable. Write the Liquibase changeset that backfills existing rows safely without locking the table.

5. **Conceptual (Architect):** A jOOQ query uses `PostgreSQLDialect`. What breaks if you switch to a generic `SQLDialect` or run the same query against H2 in tests? Name two PostgreSQL-specific features that jOOQ would need to translate or drop.
