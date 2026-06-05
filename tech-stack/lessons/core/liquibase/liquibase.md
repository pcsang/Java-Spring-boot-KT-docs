tags:: tech-stack, core, liquibase
alias:: liquibase-lesson

# Liquibase

## Overview
Liquibase is a database schema change management tool that tracks, versions, and deploys SQL and schema changes across environments. It solves the "works on my machine" problem for databases — the same changelog applied to dev, staging, and prod guarantees identical schema state. Unlike manual SQL scripts, Liquibase tracks what has already been applied (via `DATABASECHANGELOG` table), supports rollbacks, and integrates directly into Spring Boot startup so schema is always in sync with code.

## Why It's Used Here
In `bds-we` and `xiam-waa`, Liquibase runs on Spring Boot startup via auto-configuration — no separate migration step. It runs before the app accepts traffic, ensuring jOOQ-generated classes always match the live schema. The `DATABASECHANGELOG` table acts as the single source of truth across Humana DHP environments (dev → staging → prod). XML changelogs are the dominant format in these services, organized by version in `db/changelog/` directories. Rollback changesets are defined explicitly because automated rollback for non-trivial DDL (e.g., `DROP COLUMN`) requires handwritten SQL.

## Core Concepts
- **Changelog**: The root file (`db.changelog-master.xml`) that includes all other changesets via `<include>` or `<includeAll>`.
- **Changeset**: The atomic unit of change, identified by `id` + `author`. Once applied, it is never re-run (unless `runOnChange` or `runAlways` is set).
- **DATABASECHANGELOG**: Table Liquibase manages automatically. Stores every applied changeset's id, author, filename, checksum, and execution timestamp.
- **Preconditions**: Guards on changesets — e.g., only run if a table exists, or fail-fast if it doesn't.
- **Contexts**: Labels on changesets (`context="dev"`) that control which changesets apply per environment.
- **Rollback**: Explicit or auto-generated SQL to undo a changeset. Required for production safety on destructive changes.
- **Checksum**: MD5 of changeset content. If you edit an already-applied changeset, Liquibase throws `ValidationFailedException` on next startup.

## Key Patterns & Code

### 1. Master Changelog with Versioned Includes
```xml
<!-- src/main/resources/db/changelog/db.changelog-master.xml -->
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
        http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-4.9.xsd">

    <include file="db/changelog/v1/001-create-user-table.xml"/>
    <include file="db/changelog/v1/002-add-email-index.xml"/>
    <include file="db/changelog/v2/003-add-tenant-id-column.xml"/>
</databaseChangeLog>
```

### 2. Changeset with Explicit Rollback
```xml
<changeSet id="003-add-tenant-id-column" author="cqbinh">
    <addColumn tableName="users">
        <column name="tenant_id" type="VARCHAR(36)">
            <constraints nullable="false" defaultValue="default-tenant"/>
        </column>
    </addColumn>
    <rollback>
        <dropColumn tableName="users" columnName="tenant_id"/>
    </rollback>
</changeSet>
```

### 3. Spring Boot Auto-Configuration
```yaml
# application.yml
spring:
  liquibase:
    change-log: classpath:db/changelog/db.changelog-master.xml
    enabled: true
    contexts: ${SPRING_PROFILES_ACTIVE:dev}
    default-schema: xiam
    # For test environments:
    # drop-first: false
```

### 4. Environment-Specific Changesets via Contexts
```xml
<changeSet id="004-seed-dev-data" author="cqbinh" context="dev">
    <insert tableName="roles">
        <column name="id" value="1"/>
        <column name="name" value="ADMIN"/>
    </insert>
    <rollback>
        <delete tableName="roles"><where>id=1</where></delete>
    </rollback>
</changeSet>
```

### 5. Precondition to Guard Idempotent Changes
```xml
<changeSet id="005-create-audit-table" author="cqbinh">
    <preConditions onFail="MARK_RAN">
        <not><tableExists tableName="audit_log"/></not>
    </preConditions>
    <createTable tableName="audit_log">
        <column name="id" type="BIGINT" autoIncrement="true">
            <constraints primaryKey="true"/>
        </column>
        <column name="event_type" type="VARCHAR(100)"/>
        <column name="created_at" type="TIMESTAMP" defaultValueComputed="CURRENT_TIMESTAMP"/>
    </createTable>
</changeSet>
```

## Common Pitfalls

1. **Editing an applied changeset.** Liquibase checksums every changeset. Changing content after it runs causes `ValidationFailedException` on startup and blocks the app. Fix: never edit applied changesets. Add a new one instead.

2. **Missing rollback on destructive DDL.** `DROP COLUMN`, `DROP TABLE`, and `RENAME` have no auto-generated rollback. If you trigger a rollback in prod (e.g., via `liquibase rollbackCount 1`), Liquibase silently skips or errors. Fix: always write explicit `<rollback>` for destructive changes.

3. **Contexts not set in all environments.** If `spring.liquibase.contexts` is blank, ALL changesets run regardless of their `context` attribute. A dev-only seed changeset will run in prod. Fix: always set `contexts` explicitly in each environment's config.

4. **Using `runOnChange` on data-mutating changesets.** `runOnChange=true` re-runs the changeset every time the file changes. Safe for stored procedures, dangerous for `INSERT` — you'll duplicate data. Fix: only use `runOnChange` for idempotent DDL like views or procedures.

5. **Schema mismatch with jOOQ-generated classes.** If a migration fails mid-run, the schema is partially applied but jOOQ classes generated from the old schema are still on the classpath. The app starts but queries fail at runtime. Fix: treat migration failure as a hard stop; never deploy jOOQ-regenerated code without a successful migration first.

## Quick Reference

**Spring Boot config keys:**
- `spring.liquibase.change-log` — path to master changelog
- `spring.liquibase.enabled` — disable for tests if needed
- `spring.liquibase.contexts` — comma-separated active contexts
- `spring.liquibase.default-schema` — schema to operate on
- `spring.liquibase.drop-first` — dangerous, test-only

**CLI commands (Liquibase Maven plugin):**
- `mvn liquibase:update` — apply pending changesets
- `mvn liquibase:rollbackCount -Dliquibase.rollbackCount=1` — undo last N changesets
- `mvn liquibase:status` — show unapplied changesets
- `mvn liquibase:validate` — check changelog syntax
- `mvn liquibase:generateChangeLog` — reverse-engineer schema to XML

**Changeset attributes:**
- `runOnChange` — re-run when file changes (views, procedures)
- `runAlways` — run every time (rarely needed)
- `failOnError` — default true; set false to continue on error
- `context` — environment filter
- `labels` — finer-grained filter than contexts

**Precondition onFail values:** `HALT` | `CONTINUE` | `MARK_RAN` | `WARN`

## Practice Questions

1. **Conceptual (Dev):** A changeset was applied to staging three days ago. A bug was found in it. Why can't you just fix the XML in place, and what's the correct procedure?

2. **Practical (Dev):** You need to rename column `user_name` to `username` in the `accounts` table. Write the changeset XML, including an explicit rollback, and explain why auto-rollback won't work here.

3. **Practical (Dev):** The app fails on startup in staging with `ValidationFailedException: Validation Failed: 1 change sets check sum`. What caused this and how do you recover without data loss?

4. **Architect:** `bds-we` and `xiam-waa` both run Liquibase on startup against the same database schema. What race condition exists if both services deploy simultaneously, and how does Liquibase handle it?

5. **Architect:** You're onboarding a third service that needs to share the `users` table managed by `bds-we`. Should the new service's changelog include changesets for `users`? What pattern should you use instead, and what are the tradeoffs?
