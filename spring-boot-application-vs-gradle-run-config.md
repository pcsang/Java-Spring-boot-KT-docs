# Spring Boot — Application vs Gradle bootRun Run Configs

When running a Spring Boot app from an IDE, you can either launch the main class directly (Application run config) or have Gradle launch it (Gradle run config running the `bootRun` task). Both produce a running Spring Boot app, but the path differs.

## Side-by-side comparison

| Dimension | Application | Gradle bootRun |
|---|---|---|
| Run-config type | Application | GradleRunConfiguration |
| Launch path | IDE → JVM directly | IDE → Gradle daemon → JVM |
| Build before run | IDE incremental compiler | Full Gradle task graph (compileJava → processResources → bootRun) |
| Startup speed | Fast | +1–5s daemon overhead |
| CI parity | Approximate | High (CI usually runs `gradle bootRun` / `bootJar`) |
| Classpath source | IDE module model (synced from Gradle) | Gradle's runtime classpath |
| Annotation processors | Run via IDE settings | Run via build.gradle config |
| Generated sources / code-gen plugins | Run only on Gradle re-sync | Always re-evaluated |
| Custom Gradle tasks (OpenAPI gen, protobuf, jOOQ) | Skipped | Executed as task dependencies |
| `build-info.properties` freshness | Stale | Fresh on every run |
| Resource filtering (`processResources`) | IDE copies; no token replacement | Gradle full pass |
| Spring profile flag | VM args: `-Dspring.profiles.active=dev` | `--args="--spring.profiles.active=dev"` |
| Spring DevTools hot reload | Standard | Standard (slight classloader differences) |
| Continuous watch mode | Not available | `--continuous` / `-t` flag |
| Debugger attach | Native IDE behavior | Gradle injects debug args automatically |
| Main class selection | Explicit | Auto-detected by Spring Boot Gradle plugin |
| Working directory default | `$MODULE_WORKING_DIR$` | Gradle project root |
| Multiple instances side-by-side | Easy (Allow parallel run) | Gradle daemon serializes |
| Stop button behavior | Instant | Waits for build lock release |
| Env vars | EnvFile plugin / env field | EnvFile plugin / env field |

## When to pick Application

- Day-to-day debugging where startup speed matters
- Simple Gradle build with no code generation
- Heavy iteration with DevTools restarts
- Solo dev workflow (re-sync Gradle manually after build.gradle edits)

## When to pick Gradle bootRun

- Build includes code generation (protobuf, OpenAPI Generator, jOOQ)
- Need CI parity (avoid "works in IDE, fails in CI")
- `processResources` does token replacement the app depends on
- `/actuator/info` must show fresh `build-info.properties`
- Spring profile activation flows through Gradle build args
- Custom Gradle plugins set up the classpath

## Example XML

Application config (`.run/AppConfig.run.xml`):
```xml
<configuration type="Application" name="DhpDemographic (App)">
  <option name="MAIN_CLASS_NAME" value="com.humana.dhp.DhpDemographicServiceApplication" />
  <module name="dhp-demographic-service.main" />
  <option name="VM_PARAMETERS" value="-Dspring.profiles.active=dev" />
</configuration>
```

Gradle config (`.run/GradleConfig.run.xml`):
```xml
<configuration type="GradleRunConfiguration" name="DhpDemographic (Gradle)">
  <ExternalSystemSettings>
    <option name="taskNames"><list><option value="bootRun" /></list></option>
    <option name="scriptParameters" value="--args=&quot;--spring.profiles.active=dev&quot;" />
    <option name="externalProjectPath" value="$PROJECT_DIR$" />
  </ExternalSystemSettings>
</configuration>
```

## Recommendation

Keep both configs side-by-side. Use Gradle bootRun as the default (correctness, CI parity). Use Application for fast iteration when you don't need a full Gradle pass.

## Sources

- [Spring Boot run configuration (JetBrains docs)](https://www.jetbrains.com/help/idea/run-debug-configuration-spring-boot.html)
- [Spring Boot Gradle plugin reference](https://docs.spring.io/spring-boot/gradle-plugin/reference/)
- [Run/debug configurations (JetBrains docs)](https://www.jetbrains.com/help/idea/run-debug-configuration.html)
