tags:: tech-stack, specialist, jpa-hibernate
alias:: jpa-hibernate-lesson

# JPA / Hibernate

## Overview
JPA (Jakarta Persistence API) is a specification for ORM in Java; Hibernate is its dominant implementation. It maps Java objects to relational tables, manages object lifecycle (persistent, detached, transient), and handles SQL generation. The core value: write domain logic against objects, not SQL strings. The cost: you trade explicit query control for abstraction that requires deep understanding to avoid N+1 queries, lazy-load traps, and cache surprises.

## Why It's Used Here
Humana DHP services use Spring Data JPA repositories as the default persistence layer. `bds-demo` and `bds-we` target SQL Server (`SQLServerDialect`), while `xiam-waa` uses PostgreSQL (`PostgreSQLDialect`) — meaning dialect-specific SQL generation differences matter at runtime. `xiam-waa` runs a dual persistence pattern: JPA for ORM-managed entities, jOOQ for complex queries where JPA's JPQL becomes unwieldy. HikariCP is the connection pool with `max-pool-size: 5` in `bds-we` — a tight pool that makes connection leak bugs immediately visible. Entity auditing writes to `user_audit` via Spring Data's `@EntityListeners`. H2 powers unit tests, which means your JPQL must stay portable (no raw SQL dialects in queries).

## Core Concepts

- **Persistence Context**: First-level cache scoped to a transaction; Hibernate tracks all loaded entities and flushes changes automatically at commit.
- **Entity Lifecycle**: Transient (new, unmanaged) → Persistent (managed by context) → Detached (context closed) → Removed (pending delete).
- **Lazy vs Eager Loading**: `LAZY` defers SQL until field access; `EAGER` joins immediately. Default: `@OneToMany` is LAZY, `@ManyToOne` is EAGER.
- **N+1 Problem**: Loading a collection of N parents then accessing each child triggers N additional queries. Fixed with `JOIN FETCH` or `@EntityGraph`.
- **Dirty Checking**: Hibernate snapshots entity state on load; at flush it diffs and emits UPDATEs automatically — no explicit save needed for managed entities.
- **JPQL vs Native SQL**: JPQL operates on entity/field names, is portable across dialects, and maps to objects. Native SQL bypasses the ORM but ties you to a dialect.
- **Cascade & Orphan Removal**: `CascadeType.ALL` propagates persist/merge/remove to children; `orphanRemoval = true` deletes children removed from the parent collection.

## Key Patterns & Code

**1. Spring Data Repository with JPQL join fetch (avoids N+1)**
```java
@Repository
public interface ClaimRepository extends JpaRepository<Claim, Long> {

    @Query("SELECT c FROM Claim c JOIN FETCH c.lineItems WHERE c.memberId = :memberId")
    List<Claim> findByMemberIdWithLineItems(@Param("memberId") String memberId);
}
```

**2. Entity with audit support (matches user_audit pattern)**
```java
@Entity
@Table(name = "claim")
@EntityListeners(AuditingEntityListener.class)
public class Claim {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "member_id", nullable = false)
    private String memberId;

    @CreatedBy
    @Column(name = "created_by", updatable = false)
    private String createdBy;

    @LastModifiedDate
    @Column(name = "updated_at")
    private Instant updatedAt;

    @OneToMany(mappedBy = "claim", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private List<LineItem> lineItems = new ArrayList<>();
}
```

**3. EntityGraph for selective eager loading without JPQL rewrite**
```java
@EntityGraph(attributePaths = {"lineItems", "lineItems.adjustments"})
Optional<Claim> findWithDetailById(Long id);
```

**4. Projection to avoid loading full entities for read-only queries**
```java
public interface ClaimSummary {
    Long getId();
    String getMemberId();
    @Value("#{target.lineItems.size()}")
    int getLineItemCount();
}

List<ClaimSummary> findAllProjectedBy();
```

**5. Dual persistence: JPA save + jOOQ for complex read (xiam-waa pattern)**
```java
@Service
@Transactional
public class AccessService {

    private final AccessRepository jpaRepo;       // writes
    private final DSLContext dsl;                  // complex reads

    public void grant(AccessRequest req) {
        jpaRepo.save(new AccessEntity(req));       // JPA handles insert + audit
    }

    public List<AccessView> findEffective(String userId) {
        return dsl.select(ACCESS.ID, ACCESS.RESOURCE, ROLE.NAME)
                  .from(ACCESS)
                  .join(ROLE).on(ACCESS.ROLE_ID.eq(ROLE.ID))
                  .where(ACCESS.USER_ID.eq(userId)
                      .and(ACCESS.EXPIRES_AT.gt(LocalDateTime.now())))
                  .fetchInto(AccessView.class);
    }
}
```

## Common Pitfalls

**1. LazyInitializationException outside a transaction**
Accessing a lazy collection after the session closes throws. Happens when returning a detached entity from a `@Transactional` service to a controller and then touching `entity.getChildren()` in the view layer. Fix: use DTOs/projections at the service boundary, or use `JOIN FETCH` in the query.

**2. N+1 in `@OneToMany` with default LAZY**
`findAll()` returns 100 parents. Your loop calls `parent.getChildren()` on each. Hibernate fires 101 queries. Hibernate's `show_sql=true` will expose it immediately — enable it during dev. Fix: `JOIN FETCH` or `@EntityGraph`.

**3. HikariCP pool exhaustion with `max-pool-size: 5`**
A long-running `@Transactional` method holding a connection while doing external HTTP calls will starve other threads. Five connections means five concurrent transactions max. Fix: keep transactions short; do I/O outside `@Transactional`; use `@Transactional(propagation = REQUIRES_NEW)` sparingly.

**4. H2 compatibility breaks on dialect-specific JPQL**
Using `FUNCTION('DATEDIFF', ...)` or SQL Server window functions in a `@Query` will fail on H2 in tests. Fix: use JPQL standard functions or abstract dialect-specific queries into separate native query profiles tested against the real DB.

**5. Cascade delete surprises**
`CascadeType.REMOVE` on a `@ManyToOne` side deletes the parent when you remove a child. Conversely, forgetting `orphanRemoval = true` on a collection means children persist in the DB after being removed from the Java list. Always model cascade direction explicitly and verify with a test.

## Quick Reference

```
@Entity, @Table(name=)           — map class to table
@Id, @GeneratedValue             — primary key + strategy (IDENTITY for SQL Server/PG)
@Column(nullable=, length=)      — column constraints
@OneToMany(mappedBy=, cascade=, fetch=)
@ManyToOne(fetch = LAZY)         — always override default EAGER
@EntityGraph(attributePaths=)    — selective eager fetch per query
@Query("JPQL here")              — custom JPQL on repository method
@Modifying + @Query              — bulk UPDATE/DELETE (bypasses dirty checking)
@Transactional(readOnly = true)  — read queries: disables dirty check, hints pool
@EntityListeners(AuditingEntityListener.class)
@CreatedBy, @LastModifiedDate    — audit fields

spring.jpa.show-sql=true         — log generated SQL (dev only)
spring.jpa.hibernate.ddl-auto=validate — safe for prod; fails fast on schema mismatch
spring.datasource.hikari.maximum-pool-size=5
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.SQLServerDialect
```

## Practice Questions

1. **Conceptual (Developer):** You load a `Claim` entity, remove one `LineItem` from its collection, and the row persists in the DB after commit. What's missing on the mapping, and why does it happen?

2. **Practical (Developer):** Write a repository method that fetches `Policy` entities with their nested `Coverages` and `Coverages.Benefits` in a single query. What's the risk when fetching two independent collections with `JOIN FETCH`, and how do you handle it?

3. **Architecture (Architect):** `xiam-waa` uses both JPA and jOOQ. Under what conditions would you route a query to jOOQ instead of a Spring Data repository method? What's the decision boundary?

4. **Operational (Developer):** `bds-we` has `max-pool-size: 5` and starts showing timeouts under moderate load. You suspect a connection leak. What Hibernate/HikariCP config flags and logging would you enable to diagnose it? What code pattern is the most likely cause?

5. **Testing (Developer):** Your service uses a native `@Query` with a SQL Server `NOLOCK` hint. Your H2-backed unit test fails. Describe two strategies — one that fixes the test without changing prod behavior, and one that changes the query design to avoid the divergence entirely.
