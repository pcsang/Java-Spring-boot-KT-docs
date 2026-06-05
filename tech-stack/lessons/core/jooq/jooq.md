tags:: tech-stack, core, jooq
alias:: jooq-lesson

# jOOQ (Java Object Oriented Querying)

## Overview
jOOQ generates type-safe Java classes from your database schema, then lets you write SQL as a fluent Java DSL. Unlike JPQL or Criteria API, jOOQ embraces SQL — it compiles your queries against the actual schema at code generation time, so column renames, type mismatches, and missing tables become compile errors, not runtime surprises. It targets complex SQL (CTEs, window functions, lateral joins) that ORM query builders cannot express cleanly.

## Why It's Used Here
In `bds-demo` and `xiam-waa`, jOOQ handles all application-level read queries where precise SQL control matters — complex joins across reporting tables, aggregations, and pagination with `LIMIT/OFFSET` or keyset cursors. `xiam-waa` runs a dual persistence pattern: jOOQ DSL for queries, JPA/Hibernate for write-side entity management. The separation is intentional — JPA owns schema migrations and insert/update lifecycle; jOOQ owns query correctness. Both SQL Server and PostgreSQL dialects are in use, so dialect-specific functions (e.g., `TOP` vs `LIMIT`) are abstracted through `DSLContext` rather than raw strings.

## Core Concepts

- **Code Generation** — jOOQ reads the live schema (or a snapshot) and generates `Tables`, `Records`, and `Fields` classes; these are the compile-time contract between Java and the DB.
- **DSLContext** — the entry point for all query building; holds the JDBC connection/datasource and the SQL dialect.
- **TableField** — a typed reference to a specific column (e.g., `USERS.EMAIL` is a `TableField<UsersRecord, String>`), used in conditions and projections.
- **Record** — a row-typed result object; `UsersRecord` maps directly to the `users` table, auto-populating fields by name.
- **Result / fetchInto** — `fetch()` returns a `Result<R>`; `fetchInto(Pojo.class)` maps to a plain Java class by field name convention.
- **Condition** — composable `WHERE` clause fragments built with `.eq()`, `.in()`, `.and()`, `.or()`; conditions are first-class objects you can pass around.
- **UpdatableRecord** — a `Record` subtype that knows its primary key and can call `.store()`, `.delete()` directly — useful for simple upserts outside JPA.

## Key Patterns & Code

**1. Basic select with typed conditions**
```java
// DSLContext dsl injected as Spring bean
List<UserDto> users = dsl
    .select(USERS.ID, USERS.EMAIL, USERS.CREATED_AT)
    .from(USERS)
    .where(USERS.TENANT_ID.eq(tenantId)
        .and(USERS.ACTIVE.isTrue()))
    .orderBy(USERS.CREATED_AT.desc())
    .limit(pageSize).offset(offset)
    .fetchInto(UserDto.class);
```

**2. Conditional WHERE composition (avoid string concatenation)**
```java
Condition filter = DSL.trueCondition();
if (status != null)  filter = filter.and(ORDERS.STATUS.eq(status));
if (fromDate != null) filter = filter.and(ORDERS.CREATED_AT.greaterOrEqual(fromDate));

dsl.selectFrom(ORDERS).where(filter).fetch();
```

**3. CTE with window function (PostgreSQL)**
```java
CommonTableExpression<Record3<Long, String, Integer>> ranked =
    DSL.name("ranked").fields("id", "name", "rn").as(
        dsl.select(DEVICES.ID, DEVICES.NAME,
                DSL.rowNumber().over(
                    DSL.partitionBy(DEVICES.LOCATION_ID)
                       .orderBy(DEVICES.CREATED_AT.desc())).as("rn"))
           .from(DEVICES));

dsl.with(ranked)
   .selectFrom(ranked)
   .where(DSL.field("rn").eq(1))
   .fetchInto(DeviceDto.class);
```

**4. Dual persistence — jOOQ read, JPA write**
```java
// Write: JPA manages lifecycle and schema awareness
deviceRepository.save(deviceEntity);

// Read: jOOQ for projection with joins JPA can't express cleanly
dsl.select(DEVICES.ID, LOCATIONS.NAME, DSL.count(ALERTS.ID))
   .from(DEVICES)
   .join(LOCATIONS).on(DEVICES.LOCATION_ID.eq(LOCATIONS.ID))
   .leftJoin(ALERTS).on(ALERTS.DEVICE_ID.eq(DEVICES.ID))
   .groupBy(DEVICES.ID, LOCATIONS.NAME)
   .fetchInto(DeviceSummaryDto.class);
```

**5. Batch insert (bypass JPA for bulk loads)**
```java
var batch = dsl.batch(
    dsl.insertInto(EVENTS, EVENTS.DEVICE_ID, EVENTS.TYPE, EVENTS.OCCURRED_AT)
       .values((Long) null, (String) null, (OffsetDateTime) null));

events.forEach(e -> batch.bind(e.deviceId(), e.type(), e.occurredAt()));
batch.execute();
```

## Common Pitfalls

- **Stale generated classes after schema migration** — running Flyway/Liquibase without re-running jOOQ codegen leaves generated classes out of sync. Queries compile but reference dropped or renamed columns. Fix: tie codegen to the build lifecycle (`generate` goal before `compile`).

- **fetchInto mapping silently drops fields** — `fetchInto(Dto.class)` maps by name convention; a typo in the DTO field name or a column alias mismatch produces a `null` field with no error. Fix: use `.mapping()` with explicit constructor references for critical projections, or write a unit test asserting non-null fields.

- **Dialect leakage between SQL Server and PostgreSQL** — calling `DSL.iif()` (SQL Server) on a PostgreSQL datasource compiles fine but fails at runtime. Fix: stick to ANSI-compatible DSL methods (`DSL.when(...).then(...)`) or gate dialect-specific calls behind a dialect check from `dsl.dialect()`.

- **N+1 via UpdatableRecord in loops** — calling `.store()` inside a loop issues one `INSERT/UPDATE` per iteration. Fix: use `dsl.batchInsert()` / `dsl.batchUpdate()` for collections, or accumulate and call once.

- **Transactional boundary mismatch in dual persistence** — jOOQ uses the JDBC connection; JPA uses its own session. If you write via JPA and immediately read via jOOQ within the same `@Transactional` method, jOOQ may not see the unflushed JPA changes. Fix: call `entityManager.flush()` before the jOOQ read, or restructure so writes commit before reads.

## Quick Reference

```
// DSLContext setup (Spring Boot auto-config)
@Autowired DSLContext dsl;

// Table/field references (generated)
Tables.USERS, USERS.EMAIL, USERS.ID

// Select
dsl.select(...).from(T).where(C).orderBy(F).limit(n).offset(n)
dsl.selectFrom(T)           // selects all columns as Record
dsl.select(DSL.count())     // aggregate

// Fetch
.fetch()                    // Result<R>
.fetchOne()                 // R or null
.fetchOptional()            // Optional<R>
.fetchInto(Dto.class)       // List<Dto>
.fetchMap(KEY_FIELD)        // Map<K, R>

// Conditions
.eq() .ne() .gt() .lt() .geq() .leq()
.in(collection) .notIn() .isNull() .isNotNull()
.like() .containsIgnoreCase()
DSL.trueCondition() / DSL.falseCondition()

// DML
dsl.insertInto(T).set(F, v).returning(T.ID).fetchOne()
dsl.update(T).set(F, v).where(C).execute()
dsl.deleteFrom(T).where(C).execute()
dsl.batchInsert(records).execute()

// Codegen (Maven)
mvn generate-sources   // regenerates Tables/Records from schema

// Dialect
dsl.dialect()          // returns SQLDialect.POSTGRES / SQLSERVER
```

## Practice Questions

1. **Conceptual (Developer)** — You need to add a new column `priority INT` to the `orders` table and filter by it in an existing jOOQ query. What steps are required before the new field is usable in Java, and what breaks if you skip them?

2. **Practical (Developer)** — Write a jOOQ query that returns the top 3 most recent `ALERTS` per `DEVICE_ID`, using a window function. What DSL methods do you use, and how do you wrap the result in a CTE?

3. **Architectural (Architect)** — `xiam-waa` uses JPA for writes and jOOQ for reads. What are the transactional risks of this split, and what invariant must hold for reads to see consistent data after a JPA write within the same request?

4. **Practical (Developer)** — `fetchInto(SummaryDto.class)` returns a list where `locationName` is always `null`, even though the query JOINs the `locations` table and selects `LOCATIONS.NAME`. What is the most likely cause, and how do you diagnose and fix it?

5. **Design (Developer/Architect)** — Your team wants to add a search filter that may or may not include `status`, `fromDate`, and `assigneeId` depending on what the caller provides. How do you build the `WHERE` clause in jOOQ without branching SQL strings, and why is this approach safer than alternatives?
