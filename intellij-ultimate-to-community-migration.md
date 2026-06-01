# Migrate Single-Repo IntelliJ Ultimate → Multi-Repo IntelliJ Community

Plan for moving from an IntelliJ Ultimate setup (license expiring) with a single repo to an IntelliJ Community setup hosting multiple Gradle Spring Boot repos in one window, preserving environment variables and Spring profile settings.

## Two questions answered before the plan

### Q1: Why does "Store as project file" behave differently between Community and Ultimate?

The feature exists in both editions. The **run config type** that gets serialized is what matters:

| Edition | Spring Boot run config | Stored `.run.xml` `type=` | Portable across editions? |
|---|---|---|---|
| Ultimate | Dedicated Spring Boot config | `SpringBootApplicationConfigurationType` | No — Community can't read this type; the config silently disappears |
| Community | Application or Gradle config | `Application` or `GradleRunConfiguration` | Yes — loads in both editions |

So in Community "Store as project file" appears to work because you're forced onto portable config types. In Ultimate, the dedicated Spring Boot config saves to XML, but that XML is Ultimate-only.

### Q2: What's the migration approach?

EnvFile plugin, Attach Project, `.env` file, "Store as project file" — all work in Community. The only thing lost is the dedicated Spring Boot config UI (Active profiles dropdown, dev-tools toggle).

Replace it with either:

- **Application** run config (closest to Ultimate's behavior)
- **Gradle** run config running `bootRun` (recommended for Gradle projects; goes through Gradle's full lifecycle)

No automated converter exists for `SpringBootApplicationConfigurationType` → `Application` / `GradleRunConfiguration`. Conversion is mechanical (5 fields). The `.env` + EnvFile setup carries over unchanged.

## Pre-migration: capture what's in Ultimate

Do this **before** the Ultimate license expires. For each Spring Boot run config in each repo, record:

- Main class
- Active Spring profile(s)
- VM options
- Program arguments
- Working directory
- Environment variables (will move to `.env`)
- Module / classpath

Capture by:

- Screenshotting the Run/Debug Configurations dialog, or
- Ticking "Store as project file" in Ultimate, then copying fields out of `.run/<Name>.run.xml`

## Migration steps

### 1. Install IntelliJ Community Edition

Install Community alongside Ultimate during transition. Both editions can coexist on Windows.

### 2. Install plugins (one-time, IDE-wide)

- **EnvFile** (essential — loads `.env` into any run config)
- **.env files support** (optional — syntax highlighting)
- **Spring Explyt** (optional — restores Spring navigation/inspection lost from Ultimate)

### 3. Open all repos in one Community window

- `File > Open` → first repo → "This Window"
- `File > Open` → each additional repo → **"Attach"**
- Each repo keeps its own `.idea` and Gradle build.

### 4. Per repo — create `.env` and gitignore it

Repo root `.env`:

```
DHP_MULTI_TENANTS={"secretMapping":[...]}
SPRING_PROFILES_ACTIVE=dev
REDIS_HOST=localhost
```

Add to `.gitignore`:

```
.env
```

### 5. Per repo — create a Community-compatible run config

Pick one of the two options below (Gradle recommended).

**Option A: Gradle run config (recommended for Gradle projects)**

- `Run > Edit Configurations > + > Gradle`
- Gradle project: select the module's `build.gradle`
- Tasks: `bootRun`
- Arguments (optional): `--args="--spring.profiles.active=dev"`
- EnvFile tab → Enable → add `$PROJECT_DIR$/.env`
- (Optional) Tick "Store as project file"

**Option B: Application run config (closer to Ultimate behavior)**

- `Run > Edit Configurations > + > Application`
- Main class: same as captured from Ultimate
- Module: the Gradle module
- VM options: `-Dspring.profiles.active=dev` (Community has no profiles dropdown)
- Working directory: `$MODULE_WORKING_DIR$` or repo root
- EnvFile tab → Enable → add `$PROJECT_DIR$/.env`
- (Optional) Tick "Store as project file"

### 6. (Optional) Commit the run-config skeleton

Only if you want teammates to inherit the config:

- `git add .run/*.run.xml .gitignore`
- Verify no secrets in the XML (env vars live in `.env`, referenced by path)
- Commit

Skip for solo workflow — keep config in `.idea/workspace.xml`.

### 7. Repeat steps 4–6 for each additional repo

## Existing Ultimate `.run/*.run.xml` files

If any repo already has `.run/<Name>.run.xml` with `type="SpringBootApplicationConfigurationType"`:

- **Delete them** (Community ignores them anyway) and create fresh Application/Gradle configs in step 5, or
- **Manually rewrite** the XML: change `type` to `Application` or `GradleRunConfiguration`, move fields across. Field names differ slightly between types — easier to recreate in the UI.

## Critical files (per repo)

- `.env` — env vars; gitignored (required)
- `.gitignore` — must include `.env` (required)
- `.run/<ConfigName>.run.xml` — optional; commit only if sharing with team. Must use `Application` or `GradleRunConfiguration` type, **not** `SpringBootApplicationConfigurationType`.

## Verification

1. Open Community; all attached repos visible in Project view.
2. For each repo, run its Spring Boot config:
   - App starts on its expected port
   - Logs show `The following profiles are active: dev`
   - At a breakpoint, `System.getenv("DHP_MULTI_TENANTS")` returns the `.env` value
3. `git status`: `.env` untracked; `.run/*.run.xml` (if committed) has no secrets
4. (Optional) Hit `/actuator/env` to confirm env vars and active profile

## What to skip / avoid

- Loading Ultimate-saved Spring Boot `.run.xml` in Community — it silently won't appear
- Pasting env vars into the run config's "Environment variables" field — leaks into XML when shared
- Spring Initializr Assistant plugin — helps with creating projects, doesn't restore the dedicated Spring Boot run config type
- Maintaining the Ultimate-style `.run.xml` in the repo — becomes dead code in Community

## Optional polish

- **Per-profile run configs** — duplicate per profile (dev/test/local); each points to a different `.env.<profile>` via EnvFile. Swap from the Run dropdown.
- **`.env.example`** — committed template (no secrets) so new contributors know which vars to set.
- **`gradle.properties`** — for properties Gradle needs at build time (not app runtime), use `gradle.properties`, not `.env`.

## Sources

- [Spring Boot run configuration (JetBrains docs)](https://www.jetbrains.com/help/idea/run-debug-configuration-spring-boot.html)
- [Run/debug configurations (JetBrains docs)](https://www.jetbrains.com/help/idea/run-debug-configuration.html)
- [IntelliJ Community Edition and Spring Boot (JetBrains support)](https://intellij-support.jetbrains.com/hc/en-us/community/posts/360003254100-IntelliJ-Community-Edition-and-Spring-Boot-)
- [EnvFile plugin (JetBrains Marketplace)](https://plugins.jetbrains.com/plugin/7861-envfile)
- [IntelliJ Multiple Gradle Projects (gist)](https://gist.github.com/kekru/40d0f0121b6326c931e53d82a8eb0b67)
