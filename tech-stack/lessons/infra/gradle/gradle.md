tags:: tech-stack, infra, gradle
alias:: gradle-lesson

# Gradle Build Tool

## Overview
Gradle is a JVM build automation tool using a Groovy or Kotlin DSL instead of XML. It models builds as a DAG of tasks, runs only what changed (incremental builds), and caches outputs locally and remotely. For large multi-module repos, it cuts build times dramatically compared to Maven because it skips up-to-date tasks rather than re-running every plugin lifecycle phase.

## Why It's Used Here
Humana DHP services use Gradle 8.x with Kotlin DSL across Spring Boot 3.5.x microservices. The build scripts wire together: Spring Boot's dependency BOM for version alignment, JaCoCo enforced at 85% branch/line coverage as a gate before SonarQube upload, and custom jOOQ code generation tasks that run only when the DB schema file changes. Incremental builds matter when a monorepo has 20+ services — Gradle's build cache means changing one service doesn't rebuild unrelated ones.

## Core Concepts

- **Task**: The atomic unit of work. Every action (compile, test, jar, generateJooq) is a task with inputs, outputs, and dependencies.
- **DAG (Directed Acyclic Graph)**: Gradle resolves all task dependencies into an execution order before running anything.
- **Incremental Build**: Tasks are skipped when inputs and outputs haven't changed — tracked by file hashes, not timestamps.
- **Build Cache**: Task outputs are stored (locally or remotely) by input fingerprint. A cache hit skips execution entirely, even on a fresh checkout.
- **Configuration Phase vs Execution Phase**: Configuration runs eagerly for all projects; task actions run lazily. Doing heavy work at configuration time (DB calls, file I/O) slows every build.
- **Convention Plugin**: A reusable `*.gradle.kts` or precompiled script plugin that encodes org-wide defaults (Java version, JaCoCo threshold, Sonar properties) applied once across all services.
- **BOM Import**: `platform("org.springframework.boot:spring-boot-dependencies:3.5.x")` aligns all Spring transitive versions without repeating version strings.

## Key Patterns & Code

**1. Kotlin DSL build file with Spring Boot BOM**
```kotlin
// build.gradle.kts
plugins {
    id("org.springframework.boot") version "3.5.1"
    id("io.spring.dependency-management") version "1.1.5"
    kotlin("jvm") version "1.9.24"
}

dependencies {
    implementation(platform("org.springframework.boot:spring-boot-dependencies:3.5.1"))
    implementation("org.springframework.boot:spring-boot-starter-web") // no version needed
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    runtimeOnly("org.postgresql:postgresql")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}
```

**2. JaCoCo coverage enforcement**
```kotlin
// build.gradle.kts
jacoco {
    toolVersion = "0.8.11"
}

tasks.jacocoTestReport {
    dependsOn(tasks.test)
    reports {
        xml.required = true  // SonarQube reads XML
        html.required = true
    }
}

tasks.jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                counter = "BRANCH"
                value = "COVEREDRATIO"
                minimum = "0.85".toBigDecimal()
            }
            limit {
                counter = "LINE"
                value = "COVEREDRATIO"
                minimum = "0.85".toBigDecimal()
            }
        }
    }
}

tasks.check {
    dependsOn(tasks.jacocoTestCoverageVerification)
}
```

**3. Custom jOOQ code generation task**
```kotlin
// build.gradle.kts
val generateJooq = tasks.register<JavaExec>("generateJooq") {
    inputs.file("src/main/resources/db/migration") // incremental: only reruns if schema changes
    outputs.dir("build/generated/jooq")
    mainClass = "org.jooq.codegen.GenerationTool"
    classpath = configurations["jooqGenerator"]
    args = listOf("src/main/resources/jooq-config.xml")
}

tasks.compileJava {
    dependsOn(generateJooq)
}

sourceSets["main"].java.srcDir("build/generated/jooq")
```

**4. Convention plugin for shared config (applied across all services)**
```kotlin
// buildSrc/src/main/kotlin/dhp.java-conventions.gradle.kts
plugins {
    java
    jacoco
    id("org.sonarqube")
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

sonarqube {
    properties {
        property("sonar.projectKey", project.name)
        property("sonar.coverage.jacoco.xmlReportPaths", "build/reports/jacoco/test/jacocoTestReport.xml")
    }
}
```

Apply in any service: `plugins { id("dhp.java-conventions") }`

**5. Filtering test execution and parallel runs**
```kotlin
tasks.test {
    useJUnitPlatform()
    maxParallelForks = (Runtime.getRuntime().availableProcessors() / 2).coerceAtLeast(1)
    filter {
        excludeTestsMatching("*IntegrationTest") // keep unit tests fast
    }
}

tasks.register<Test>("integrationTest") {
    useJUnitPlatform()
    filter { includeTestsMatching("*IntegrationTest") }
    shouldRunAfter(tasks.test)
}
```

## Common Pitfalls

- **Doing I/O in configuration phase**: Calling `file.readText()` or making HTTP requests outside a task action block runs on every `./gradlew` invocation, even `./gradlew help`. Move it inside `doFirst {}` or a task action. Consequence: all builds slow down.

- **Forgetting `dependsOn` vs `mustRunAfter`**: `dependsOn` schedules a task; `mustRunAfter` only orders it when both happen to run. Using `mustRunAfter` when you need the output of another task means the dependent task gets stale or missing files when run in isolation.

- **Mutable task inputs breaking incremental builds**: If a task input is a timestamp, random value, or unbounded environment variable, Gradle sees changed inputs every run and never caches it. Use only stable, deterministic inputs. Consequence: zero cache hits, full rebuilds every time.

- **`implementation` vs `api` in library modules**: `api` leaks transitive dependencies to consumers (wider compilation classpath, slower). Use `implementation` unless consumers genuinely need the type on their classpath. Wrong choice here compounds across every module that depends on yours.

- **Version conflicts when mixing BOM with explicit versions**: Declaring `implementation("com.fasterxml.jackson.core:jackson-databind:2.15.0")` alongside the Spring BOM silently overrides the BOM's managed version. The explicit version wins. This breaks when Spring internally expects a specific Jackson version. Let the BOM manage versions; remove explicit version strings.

## Quick Reference

```
# Run full build with tests and coverage
./gradlew build

# Run only unit tests
./gradlew test

# Generate JaCoCo HTML report
./gradlew jacocoTestReport

# Enforce coverage gate
./gradlew jacocoTestCoverageVerification

# SonarQube analysis
./gradlew sonarqube

# Run jOOQ codegen
./gradlew generateJooq

# Skip tests (CI artifact build)
./gradlew build -x test

# Show task dependency tree
./gradlew <task> --dry-run

# Profile build performance
./gradlew build --profile

# Enable build cache
./gradlew build --build-cache

# Force re-run skipped tasks
./gradlew build --rerun-tasks

# List all tasks
./gradlew tasks --all
```

Key DSL APIs:
- `tasks.named<T>("name") {}` — configure existing task lazily
- `tasks.register<T>("name") {}` — create new task lazily
- `configurations.create("name")` — custom dependency bucket
- `sourceSets["main"].java.srcDir(...)` — add generated sources
- `inputs.files(...)` / `outputs.dir(...)` — declare incremental contract

## Practice Questions

1. **Conceptual (Developer)**: A teammate reports that `./gradlew generateJooq` always runs even when nothing changed. What are the two things you check first to diagnose why incremental build isn't working?

2. **Practical (Developer)**: The 85% branch coverage gate is failing because generated jOOQ classes are counted. How do you exclude `build/generated/**` from JaCoCo's coverage report and verification?

3. **Conceptual (Architect)**: Your org has 15 Spring Boot services. You want to enforce Java 21, JaCoCo 85%, and SonarQube config uniformly without copy-pasting. What Gradle feature do you use, and where does it live in the repo?

4. **Practical (Developer)**: You add a new service module and its `compileJava` task fails because jOOQ-generated classes don't exist yet. The `generateJooq` task exists but isn't running first. Write the two lines in `build.gradle.kts` that fix the ordering and add the generated directory to the source set.

5. **Practical (Architect)**: CI build times jumped from 4 minutes to 12 minutes after adding three new services. You suspect the remote build cache isn't being used. Name two Gradle flags you'd add to the CI command to diagnose cache misses, and one likely root cause if all tasks show "Task :x UP-TO-DATE" locally but "Task :x" (executed) in CI.
