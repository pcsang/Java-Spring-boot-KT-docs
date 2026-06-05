tags:: tech-stack, core, sql-server
alias:: sql-server-lesson

# Microsoft SQL Server

## Overview
SQL Server is Microsoft's relational database engine. It provides ACID-compliant storage, T-SQL query processing, row-level locking, and enterprise features like Always On availability groups. In Java stacks it pairs with JDBC drivers and Hibernate dialects to bridge object-relational impedance. The core problem it solves: durable, queryable, transactional storage at scale with strong tooling for schema evolution and monitoring.

## Why It's Used Here
Both bds-demo and bds-we use `SQLServerDialect` with the `mssql-jdbc` driver. bds-we caps HikariCP at `max-pool-size: 5`, meaning connection exhaustion is a real operational risk under load. bds-demo implements multi-tenant routing: the `x-apikey` subscription key determines which SQL Server schema or database the request lands on — Hibernate's `CurrentTenantIdentifierResolver` + `MultiTenantConnectionProvider` handle the routing. Liquibase manages all DDL migrations, so schema state is version-controlled and repeatable across environments.

## Core Concepts

- **T-SQL**: SQL Server's procedural extension of SQL — supports variables, control flow, cursors, and stored procedures.
- **SQLServerDialect**: Hibernate dialect that maps HQL/JPQL to SQL Server-compatible syntax (e.g., `TOP` instead of `LIMIT`, `NVARCHAR` types).
- **mssql-jdbc**: Microsoft's official JDBC driver (`com.microsoft.sqlserver.jdbc.SQLServerDriver`); handles TLS, Kerberos, and Azure AD auth.
- **HikariCP connection pool**: Maintains a warm pool of JDBC connections; `max-pool-size` is the ceiling on concurrent DB connections.
- **Multi-tenant routing**: Per-request database/schema selection based on a tenant identifier extracted from the HTTP context.
- **Liquibase changeset**: A versioned, author-tagged DDL/DML change unit applied once and tracked in `DATABASECHANGELOG`.
- **Row-level locking**: SQL Server uses shared/exclusive locks at the row level by default; `READ_COMMITTED_SNAPSHOT` isolation avoids readers blocking writers.

## Key Patterns & Code

**1. Hibernate dialect + datasource config (bds-we style)**
```yaml
spring:
  datasource:
    url: jdbc:sqlserver://db-host:1433;databaseName=bds_we;encrypt=true;trustServerCertificate=false
    driver-class-name: com.microsoft.sqlserver.jdbc.SQLServerDriver
    hikari:
      maximum-pool-size: 5
      connection-timeout: 30000
      idle-timeout: 600000
  jpa:
    database-platform: org.hibernate.dialect.SQLServer2012Dialect
    hibernate:
      ddl-auto: validate
```

**2. Multi-tenant connection provider (bds-demo pattern)**
```java
@Component
public class TenantConnectionProvider implements MultiTenantConnectionProvider {

    private final Map<String, DataSource> tenantDataSources;

    @Override
    public Connection getConnection(String tenantId) throws SQLException {
        DataSource ds = tenantDataSources.get(tenantId);
        if (ds == null) throw new TenantNotFoundException(tenantId);
        return ds.getConnection();
    }
}

@Component
public class ApiKeyTenantResolver implements CurrentTenantIdentifierResolver {
    @Override
    public String resolveCurrentTenantIdentifier() {
        return TenantContext.getCurrentTenant(); // set from x-apikey filter
    }
}
```

**3. Liquibase changeset for SQL Server**
```xml
<changeSet id="2024-06-01-add-device-table" author="cqbinh">
    <createTable tableName="device">
        <column name="id" type="BIGINT" autoIncrement="true">
            <constraints primaryKey="true" nullable="false"/>
        </column>
        <column name="name" type="NVARCHAR(255)">
            <constraints nullable="false"/>
        </column>
        <column name="tenant_id" type="VARCHAR(64)">
            <constraints nullable="false"/>
        </column>
    </createTable>
    <rollback>
        <dropTable tableName="device"/>
    </rollback>
</changeSet>
```

**4. jOOQ query with SQL Server pagination**
```java
// SQL Server 2012+ uses OFFSET/FETCH, not LIMIT
List<DeviceRecord> records = dsl
    .selectFrom(DEVICE)
    .where(DEVICE.TENANT_ID.eq(tenantId))
    .orderBy(DEVICE.NAME.asc())
    .offset(page * size)
    .limit(size)
    .fetch();
```

**5. Explicit transaction isolation to avoid lock contention**
```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public List<Device> listDevices(String tenantId) {
    // With READ_COMMITTED_SNAPSHOT enabled on the DB,
    // readers use row versioning — no shared locks held
    return deviceRepository.findByTenantId(tenantId);
}
```

## Common Pitfalls

- **Pool exhaustion with max-pool-size: 5**: Five is very low. A single slow query holding a connection + a burst of 5 concurrent requests = full pool stall. Consequence: HikariCP throws `SQLTransientConnectionException` after `connection-timeout`. Avoid: keep transactions short, never hold connections across external HTTP calls, monitor `hikari.connections.active`.

- **Using `VARCHAR` instead of `NVARCHAR` for Unicode data**: SQL Server stores Unicode in `NVARCHAR`. Mapping a `String` JPA field to `VARCHAR(255)` silently truncates or corrupts non-ASCII characters. Consequence: data corruption. Avoid: explicitly annotate `@Column(columnDefinition = "NVARCHAR(255)")` or configure Hibernate to default to `NVARCHAR`.

- **Liquibase running on every node in a cluster**: Without `liquibase.enabled=false` on non-primary nodes or a distributed lock, multiple pods attempt migrations simultaneously. Consequence: changeset conflicts, `LockException`. Avoid: Liquibase uses `DATABASECHANGELOGLOCK` table — ensure only one process runs migrations (init container pattern or `spring.liquibase.enabled` per environment).

- **Missing `encrypt=true` in JDBC URL**: SQL Server 2019+ requires encrypted connections by default. Without `encrypt=true`, the driver may negotiate unencrypted or fail entirely depending on server config. Consequence: connection refused or silent cleartext transmission. Avoid: always set `encrypt=true;trustServerCertificate=false` in prod; use `trustServerCertificate=true` only in local dev.

- **N+1 queries through JPA in multi-tenant context**: With tenant routing active, each lazy-loaded association fires a new query through the tenant's connection. In a list endpoint returning 100 entities, that's 100 extra queries. Consequence: latency spikes and pool starvation. Avoid: use `@EntityGraph` or jOOQ joins for read-heavy list operations.

## Quick Reference

```
# JDBC URL flags
encrypt=true;trustServerCertificate=false;loginTimeout=30

# HikariCP keys
hikari.maximum-pool-size
hikari.connection-timeout       # ms before throwing
hikari.idle-timeout             # ms before idle connection closed
hikari.max-lifetime             # ms before connection recycled

# Hibernate dialect
org.hibernate.dialect.SQLServer2012Dialect   # SQL Server 2012+
org.hibernate.dialect.SQLServerDialect       # legacy

# Liquibase CLI
liquibase update
liquibase rollback-count 1
liquibase status --verbose

# T-SQL pagination
SELECT * FROM device ORDER BY name OFFSET 0 ROWS FETCH NEXT 20 ROWS ONLY

# Enable RCSI on a database (run once, requires sysadmin)
ALTER DATABASE bds_we SET READ_COMMITTED_SNAPSHOT ON;

# Check active connections
SELECT * FROM sys.dm_exec_sessions WHERE database_id = DB_ID('bds_we');

# JPA annotations
@Column(columnDefinition = "NVARCHAR(255)")
@Lob  -- maps to NVARCHAR(MAX) with SQLServerDialect
```

## Practice Questions

1. **Conceptual (Developer)**: bds-we has `max-pool-size: 5`. A new endpoint does three sequential JPA calls inside one `@Transactional` method. How many connections does it consume? What happens if six requests hit this endpoint simultaneously?

2. **Practical (Developer)**: You need to add a `description` column that stores Japanese text to an existing table via Liquibase. Write the changeset XML and the JPA entity annotation. What goes wrong if you use `VARCHAR` instead of `NVARCHAR`?

3. **Architectural (Architect)**: bds-demo routes tenants via `x-apikey`. What are the tradeoffs between schema-per-tenant vs. database-per-tenant vs. row-level tenant isolation? Which approach scales better for 500 tenants? What changes in the `MultiTenantConnectionProvider` for each strategy?

4. **Practical (Developer)**: A Liquibase migration fails halfway through in production leaving the `DATABASECHANGELOGLOCK` locked. The app fails to start. Walk through the recovery steps without data loss.

5. **Operational (Architect/DevOps)**: You observe HikariCP `connection-timeout` errors under moderate load despite only 5 active users. Name three diagnostic queries or metrics you would check first, and what each one tells you about the root cause.
