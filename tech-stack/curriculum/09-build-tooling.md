# Build & Tooling

---

## Lombok

### Why do we use it?
Eliminates Java boilerplate at the annotation processor level — `@Data` on a 20-field class generates ~120 lines of getters, setters, `toString()`, `equals()`, and `hashCode()` at compile time, with zero runtime overhead. The production bytecode is identical to hand-written code; there is no reflection involved.

**vs alternatives:**
- **Java records (Java 16+)**: immutable value objects with auto-generated constructor, equals, and toString. Records are better for pure data carriers. Lombok's `@Builder` and `@Setter` support mutability that records don't provide — both coexist in DHP services.
- **Kotlin data classes**: Kotlin's equivalent — superior but requires switching languages. Lombok gives Java services 80% of the same benefit.
- **IDE code generation**: generates the same boilerplate but into the source file — it drifts when fields change and pollutes git diffs.
- **MapStruct (code generation)**: different purpose — object mapping between DTOs and entities. Often used alongside Lombok.

### How do we use it?
In `build.gradle`:
```groovy
compileOnly 'org.projectlombok:lombok:1.18.28'
annotationProcessor 'org.projectlombok:lombok:1.18.28'
```
Common annotations:
```java
@Data                          // @Getter + @Setter + @ToString + @EqualsAndHashCode
@Builder                       // fluent builder: Provider.builder().npi("123").build()
@AllArgsConstructor
@NoArgsConstructor
@Slf4j                         // injects: private static final Logger log = LoggerFactory.getLogger(...)
@RequiredArgsConstructor       // constructor for @NonNull fields — works with Spring @Autowired by constructor
public class ProviderDto {
    @NonNull private String npiNumber;
    private String lastName;
    @Builder.Default private List<String> specialties = new ArrayList<>();
}
```
**IntelliJ setup required:** Install the Lombok plugin so the IDE can navigate to generated methods. Without it, the code compiles but IDE shows red errors.

---

## Gradle

### Why do we use it?
Build automation and dependency management tool. Resolves transitive dependencies from Artifactory and Maven Central, compiles Java/Kotlin, runs tests, generates JaCoCo reports, and packages the Spring Boot JAR — all with a single `./gradlew build`.

**vs alternatives:**
- **Maven**: XML-based (`pom.xml`); more verbose; no incremental builds; slower. The Java ecosystem largely started on Maven, but Gradle is now the modern choice for Spring Boot projects.
- **Bazel**: hermetic, highly scalable (used by Google/Twitter) — overkill for microservices. Build graph complexity is not worth it unless you have a mono-repo with 1000+ modules.
- **Ant**: low-level XML build scripts; no dependency management; requires manual everything. Obsolete for new projects.

### How do we use it?
Key commands:
```bash
./gradlew build          # compile + test + package JAR
./gradlew bootRun        # run the service locally
./gradlew test           # run tests only
./gradlew jacocoTestReport          # generate coverage report
./gradlew sonar                      # run SonarQube analysis
./gradlew dependencies   # show full dependency tree (useful for CVE analysis)
```
`settings.gradle` declares the project name and subprojects (e.g., `include 'app'`). `build.gradle` structure:
```groovy
plugins {
    id 'org.springframework.boot' version '3.5.6'
    id 'io.spring.dependency-management' version '1.1.7'
    id 'java'
}
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    runtimeOnly 'com.microsoft.sqlserver:mssql-jdbc:12.4.2.jre11'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    compileOnly 'org.projectlombok:lombok:1.18.28'
    annotationProcessor 'org.projectlombok:lombok:1.18.28'
}
```
`io.spring.dependency-management` plugin imports the Spring Boot BOM — managed versions for Spring libraries so you don't specify versions for `spring-boot-starter-*` dependencies.

---

## JaCoCo

### Why do we use it?
Measures code coverage — what percentage of lines, branches, and instructions are exercised by tests. Most DHP services enforce a minimum of 85% coverage: if a new commit drops coverage below the threshold, the CI build fails and the merge is blocked. This creates a structural incentive to write tests for new code.

**vs alternatives:**
- **Running tests without coverage gates**: coverage degrades silently over time as developers add untested code. Coverage gates make the degradation visible and block it.
- **Cobertura**: older Java coverage tool; largely replaced by JaCoCo. JaCoCo integrates better with Gradle and SonarQube.
- **Manual code review for tests**: subjective and inconsistent. Automated coverage gates are objective.

### How do we use it?
In `build.gradle`:
```groovy
plugins { id 'jacoco' }

jacocoTestReport {
    reports { xml.required = true }     // SonarQube reads the XML report
    dependsOn test
}

jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = 0.85          // 85% instruction coverage required
            }
        }
    }
}

check.dependsOn jacocoTestCoverageVerification   // 'build' fails if coverage < 85%
```
JaCoCo exclusion list (generated code, DTOs that don't need testing):
```groovy
jacocoTestReport {
    classDirectories.setFrom(files(classDirectories.files.collect {
        fileTree(dir: it, exclude: [
            '**/dto/**',
            '**/generated/**',         // jOOQ generated classes
            '**/*Config.class',        // Spring config beans
        ])
    }))
}
```
bds-provider has `minimum = 0.0` (placeholder — coverage enforcement not yet enabled).

---

## SonarQube Gradle Plugin

### Why do we use it?
Static code analysis that finds issues tests can't catch: code smells (overly complex methods, long parameter lists), security vulnerabilities (hardcoded credentials, SQL injection patterns), duplicated code blocks, and cyclomatic complexity. Also displays JaCoCo coverage in the SonarQube UI with historical trends.

**vs alternatives:**
- **SpotBugs / FindBugs**: Java bytecode analysis for bug patterns. Finds different issues than SonarQube (more focused on bugs, less on maintainability). Can run alongside SonarQube.
- **PMD**: rule-based Java source analysis; similar scope to SonarQube but no server/UI/history.
- **Checkstyle**: enforces formatting conventions. SonarQube subsumes checkstyle-style rules plus much more.

### How do we use it?
```bash
./gradlew sonar \
  -Dsonar.host.url=https://sonar.humana.com \
  -Dsonar.token=${SONAR_TOKEN}
```
Key `build.gradle` properties:
```groovy
sonar {
    properties {
        property "sonar.projectKey", "Consumer.ConsumerHub.cloud30-dige-bds-dhp-provider-svc"
        property "sonar.coverage.jacoco.xmlReportPaths", "${buildDir}/reports/jacoco/test/jacocoTestReport.xml"
    }
}
```
SonarQube Quality Gate: configured in the SonarQube UI — defines thresholds for new code (coverage, issues, duplications). A gate failure blocks the CI pipeline. Project key format `Consumer.ConsumerHub.*` places services under the Consumer Hub organizational hierarchy in SonarQube.

---

## JFrog Artifactory

### Why do we use it?
Private artifact repository for DHP shared libraries (`dhp-security-library`, `dhp-rest-utils`, etc.) and third-party JARs that aren't on Maven Central. Services resolve dependencies from Artifactory; CI pipelines publish new shared-lib versions to it.

**vs alternatives:**
- **Maven Central**: public repository — DHP shared libs are internal IP and cannot be published publicly.
- **GitHub Packages**: per-repo artifact storage; limited virtual repository features; less mature than Artifactory for enterprise use.
- **Nexus Repository**: the main Artifactory competitor; functionally similar. Artifactory is Humana's existing enterprise standard.
- **Local filesystem JARs (`libs/`)**: no versioning, no dependency graph; impossible to manage across 9+ services.

### How do we use it?
In `build.gradle` (resolution):
```groovy
repositories {
    maven {
        url = "https://artifactory.humana.com/artifactory/dha-gradle-virtual"
        credentials {
            username = System.getenv("ARTIFACTORY_USER")
            password = System.getenv("ARTIFACTORY_PASSWORD")
        }
    }
}
```
SNAPSHOT versioning: `dhp-security-library:3.3.2-20251226.111442-6` — the timestamp suffix identifies the specific snapshot build. SNAPSHOT artifacts are mutable (Artifactory can serve a newer build for the same snapshot version); release artifacts (e.g., `3.3.2`) are immutable. DHP shared libs use SNAPSHOT for `develop` branch builds and release versions for tagged releases.
