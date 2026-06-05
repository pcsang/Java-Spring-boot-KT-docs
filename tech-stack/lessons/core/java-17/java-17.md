tags:: tech-stack, core, java-17
alias:: java-17-lesson

# Java 17

## Overview
Java 17 is the LTS release that delivered sealed classes, records, pattern matching, and text blocks as stable features. It solves the problem of verbose, error-prone boilerplate in domain modeling and forces immutability and exhaustiveness where they matter most. For teams building microservices with Spring Boot 3.x, Java 17 is the minimum baseline — Spring Boot 3.5.x will not run on anything older.

## Why It's Used Here
All Humana DHP services (bds-demo, bds-we, xiam-waa) and newer AviSPL repos target Spring Boot 3.5.x, which requires Java 17+. Records replace Lombok-annotated POJOs for DTOs, reducing annotation processor friction and making classes truly immutable by default. Sealed interfaces model discriminated unions for API response types — common in DHP event payloads where a response is exactly one of a known set of variants. Pattern matching in `instanceof` and switch expressions clean up the type-dispatch code that previously littered service layers.

## Core Concepts
- **Records** — Immutable data carriers; compiler generates constructor, accessors, `equals`, `hashCode`, `toString` automatically.
- **Sealed classes/interfaces** — Restricts which classes can extend a type; enables exhaustive pattern matching.
- **Pattern matching `instanceof`** — Combines type check and cast into one expression; eliminates redundant casts.
- **Switch expressions** — `switch` as an expression with arrow syntax; must be exhaustive; returns a value.
- **Text blocks** — Multi-line string literals with `"""`; strips common leading whitespace automatically.
- **`var` (local type inference)** — Available since Java 10 but widely adopted here; reduces noise in local variable declarations.
- **Strong encapsulation of JDK internals** — Reflective access to non-public JDK members is denied by default; affects older libraries.

## Key Patterns & Code

**Records as DTOs (replaces Lombok `@Value`)**
```java
public record PatientSummary(
    String patientId,
    String displayName,
    LocalDate dateOfBirth,
    List<String> activeDiagnoses
) {
    // compact canonical constructor for validation
    public PatientSummary {
        Objects.requireNonNull(patientId, "patientId required");
        activeDiagnoses = List.copyOf(activeDiagnoses); // defensive copy
    }
}
```

**Sealed interface for typed API responses**
```java
public sealed interface EnrollmentResult
    permits EnrollmentResult.Success, EnrollmentResult.Failure, EnrollmentResult.Pending {

    record Success(String enrollmentId, Instant enrolledAt) implements EnrollmentResult {}
    record Failure(String code, String message)             implements EnrollmentResult {}
    record Pending(String trackingToken, Duration eta)      implements EnrollmentResult {}
}

// Exhaustive switch — compiler enforces all variants are covered
String toStatus(EnrollmentResult result) {
    return switch (result) {
        case EnrollmentResult.Success s  -> "enrolled:" + s.enrollmentId();
        case EnrollmentResult.Failure f  -> "failed:" + f.code();
        case EnrollmentResult.Pending p  -> "pending:" + p.trackingToken();
    };
}
```

**Pattern matching `instanceof` in service dispatch**
```java
void handleEvent(Object event) {
    if (event instanceof MemberEnrolledEvent e) {
        auditService.record(e.memberId(), "ENROLLED");
    } else if (event instanceof MemberTerminatedEvent e) {
        auditService.record(e.memberId(), "TERMINATED");
    }
}
```

**Text blocks for embedded SQL / JSON in tests**
```java
String query = """
        SELECT m.member_id, m.plan_code
        FROM members m
        WHERE m.effective_date <= :asOf
          AND m.termination_date IS NULL
        ORDER BY m.member_id
        """;
// Leading whitespace stripped to the least-indented line.
```

**`var` in stream pipelines**
```java
var activePlanCodes = members.stream()
    .filter(Member::isActive)
    .map(Member::planCode)
    .collect(Collectors.toUnmodifiableSet());
```

## Common Pitfalls

- **Adding fields to a record breaks serialization compatibility.** Records use component order for the canonical constructor. If you add a field and the serialized form (JSON, Protobuf) doesn't include it, deserialization silently gets defaults or throws. Pin your DTO records to versioned API contracts.

- **Records are shallow-immutable.** A `record` with a `List<String>` field is immutable in reference only — callers can mutate the list contents unless you defensively copy in the compact constructor (`List.copyOf(...)`). DHP services that cache records are vulnerable here.

- **Sealed hierarchies must be in the same package or module.** If you move a `permits` subtype to a different package without updating the module-info or keeping them co-located, the compiler rejects the hierarchy. This trips teams splitting shared models into sub-modules.

- **Pattern matching switch requires exhaustiveness — adding a new sealed variant is a compile break.** This is the feature, not a bug, but it means adding a new `permits` type forces you to update every switch that dispatches on it. In multi-repo setups (like DHP where bds-we depends on shared-model), a new variant in the shared library breaks all consumers at compile time.

- **`--add-opens` workarounds hide real problems.** When migrating libraries that use deep reflection (older Jackson mixins, some Spring proxies), developers add `--add-opens` JVM flags to silence the error. This works but defers the underlying incompatibility. Audit these flags; any that open `java.base` internals are a signal the library needs upgrading, not patching.

## Quick Reference

```
# Compile targets
javac --release 17
java -version  # confirm runtime

# Module opens (add to JVM args only if truly needed)
--add-opens java.base/java.lang=ALL-UNNAMED

# Spring Boot 3.5.x minimum
spring-boot-starter-parent >= 3.0.0 requires Java 17

# Record syntax
record Foo(Type field1, Type field2) {}
record Foo(Type field1) { public Foo { /* compact constructor */ } }

# Sealed
sealed interface X permits X.A, X.B {}
record A() implements X {}
record B() implements X {}

# Switch expression
var r = switch (x) { case A a -> ...; case B b -> ...; };

# Text block
String s = """
    line1
    line2
    """;

# Pattern instanceof
if (obj instanceof MyType t) { t.method(); }
```

Key annotations unchanged from Java 11 — `@Override`, `@FunctionalInterface`, `@SuppressWarnings("unchecked")` all behave identically.

## Practice Questions

1. **Conceptual (Developer):** A record's compact constructor receives parameters that are already assigned to components. What does this mean for validation — when should you mutate a parameter vs. throw?

2. **Practical (Developer):** You have a `sealed interface ApiEvent` with five `permits` types spread across three packages in the same Maven module. The build fails. What is the constraint you violated and what is the fix?

3. **Architectural (Architect):** DHP bds-we uses a sealed `EnrollmentResult` type in its shared-model library. A new variant `Deferred` must be added. What is the full blast radius of this change across consuming services, and how would you version the library to minimize breakage?

4. **Practical (Developer):** You have a `List<String>` inside a record that is shared as a cached response object. Describe exactly where the mutation risk exists, write the compact constructor fix, and explain why `Collections.unmodifiableList` is not sufficient here.

5. **Conceptual (Designer/Developer):** Text blocks strip "incidental" whitespace. Describe the rule Java uses to determine how much whitespace to strip, and give one scenario where the stripping produces a surprising result.
