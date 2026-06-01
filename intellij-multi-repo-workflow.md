# IntelliJ — Multi-Repo Spring Boot Workflow

Generic IntelliJ setup for hosting multiple Gradle Spring Boot repos in one window with per-repo environment variables.

## Goal

- One IntelliJ window holding multiple Gradle repos
- Per-repo Spring Boot run configurations
- Per-repo environment variables loaded from a `.env` file (gitignored — secrets never enter VCS)
- (Optional) Run-config skeleton committable to git so teammates inherit the structure

## Why this setup

- **Attach Project** lets a single IntelliJ window host unrelated repos without forcing them into a parent multi-module Gradle build.
- **EnvFile plugin** (JetBrains Marketplace, ~3M downloads) loads `.env` files into any IntelliJ run config — Spring Boot, Gradle, JUnit, etc. Avoids pasting secrets into the run-config XML.
- **"Store as project file"** is optional. Only check it if you want teammates to inherit the run config on clone. With EnvFile, the XML references the `.env` file by path only, so it's safe to commit. For a solo workflow you can skip this and leave configs in `workspace.xml`.

## Steps

### 1. Open all repos in one window

- `File > Open` → first repo → "This Window"
- `File > Open` → each additional repo → **"Attach"**
- Project view lists each repo as a top-level node; each keeps its own `.idea` folder and Gradle setup.

### 2. Install the EnvFile plugin

`Settings > Plugins > Marketplace` → search "EnvFile" → Install → restart IntelliJ.

(Optional) Install ".env files support" for syntax highlighting of `.env` files.

### 3. Per repo — create `.env` and gitignore it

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

### 4. Per repo — configure the run config

- `Run > Edit Configurations` → pick or create a Spring Boot / Application / Gradle config
- Set the active profile via the appropriate field:
  - Ultimate Spring Boot config: Active profiles dropdown
  - Application config: `-Dspring.profiles.active=...` in VM args
  - Gradle config: `--args="--spring.profiles.active=..."` in arguments
- **EnvFile tab** (added by the plugin):
  - Check "Enable EnvFile"
  - Click `+` → "Add `.env file`" → select `$PROJECT_DIR$/.env`
- (Optional) Tick "Store as project file" to write the config to `.run/<ConfigName>.run.xml` (sharable). Leave unchecked to keep it personal in `.idea/workspace.xml`.
- Save.

### 5. (Optional) Share the run-config skeleton with teammates

Only if step 4 used "Store as project file":

- `git add .run/*.run.xml .gitignore` (XML references `.env` by path; no secrets inside)
- Commit.
- Teammates who clone the repo see the same config in their IDE; they only need to drop their own `.env` next to it.

Skip for solo workflow.

### 6. Repeat steps 3–4 (and optionally 5) for each remaining repo

## Critical files (per repo)

- `.env` — env vars; gitignored (required)
- `.gitignore` — must include `.env` (required)
- `.run/<ConfigName>.run.xml` — optional; commit only if sharing the run config with teammates. References `.env` by path; no secrets inside.

## Verification

1. Restart IntelliJ; confirm Project view shows all attached repos under one window.
2. For each repo, run its Spring Boot config:
   - App starts on its expected port
   - Logs show the active profile (e.g. `The following profiles are active: dev`)
   - At a breakpoint, evaluate `System.getenv("DHP_MULTI_TENANTS")` — must return the value from `.env`
3. `git status`:
   - `.env` untracked / ignored
   - `.run/*.run.xml` tracked / clean (if you chose to commit it)
4. (Optional) Hit `/actuator/env` and confirm `DHP_MULTI_TENANTS` and `spring.profiles.active` show expected values.

## What to skip / avoid

- Pasting env vars into the IntelliJ run config's built-in "Environment variables" field — they end up serialized inside `.run/*.run.xml`, leaking secrets if the XML is committed.
- `spring-dotenv` Gradle dependency — unnecessary when EnvFile already injects vars at process start (and EnvFile reaches `System.getenv` too, which `spring-dotenv` doesn't).
- Creating a synthetic parent Gradle multi-module project just to "see all repos together" — Attach Project achieves the same without altering build files.
- Storing `.run/*.run.xml` under `.idea/` (old location). `.run/` at repo root is the modern, portable location.

## Optional polish

- **dotenv syntax highlighting**: install the ".env files support" plugin.
- **Per-profile `.env` variants** (`.env.dev`, `.env.test`): EnvFile supports multiple files — add several entries; later entries override earlier ones. Create one run config per profile and swap from the Run dropdown.
- **Shared template**: keep a `.env.example` (committed, no secrets) in each repo so new contributors know which vars are required.

## Sources

- [EnvFile plugin (JetBrains Marketplace)](https://plugins.jetbrains.com/plugin/7861-envfile)
- [Run/debug configurations (JetBrains docs)](https://www.jetbrains.com/help/idea/run-debug-configuration.html)
- [Open multiple projects (JetBrains docs)](https://www.jetbrains.com/help/idea/opening-multiple-projects.html)
- [IntelliJ with Multiple Gradle + Multiple Repository Project (JetBrains support)](https://intellij-support.jetbrains.com/hc/en-us/community/posts/16615888933522-IntelliJ-with-Multiple-Gradle-Multiple-Repository-Project)
- [IntelliJ Multiple Gradle Projects (gist)](https://gist.github.com/kekru/40d0f0121b6326c931e53d82a8eb0b67)
