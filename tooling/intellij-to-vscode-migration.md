# IntelliJ → VS Code Migration for Multi-Repo Java Projects

Recommended plan for moving multiple Java/Gradle Spring Boot repos from IntelliJ to VS Code, keeping per-repo env vars and Spring profile settings.

## Goal

- Open multiple repos in one VS Code window via a multi-root workspace
- Per-repo environment variables loaded from a `.env` file (gitignored)
- F5 debugging works in each repo
- IntelliJ run configurations migrate cleanly (manually or via automated tool)

## Required extensions

- **Extension Pack for Java** (`vscjava.vscode-java-pack`) — Red Hat Java + Maven + Gradle + Test Runner + Debugger
- **Spring Boot Extension Pack** (`vmware.vscode-boot-dev-pack`) — Spring Boot Dashboard, Spring Initializr, Spring Tools
- (Optional) **run.xml to launch.json** (`sio2boss.run-xml-to-launch-json`) — converts IntelliJ `.run/*.run.xml` to VS Code `launch.json`
- (Optional) **.ENV Switcher** (`EcksDy.env-switcher`) — quick toggle between profiles

## Step-by-step migration

### 1. In IntelliJ — export run configurations

For each repo:

- `Run > Edit Configurations` → for each Spring Boot config, tick "Store as project file"
- IntelliJ writes `.run/<ConfigName>.run.xml` at the repo root

Note: Ultimate's dedicated Spring Boot config produces XML with `type="SpringBootApplicationConfigurationType"`, which VS Code's converter may not handle cleanly. Convert to `Application` or `Gradle` type in IntelliJ first (those types are portable).

### 2. Install the `run.xml to launch.json` extension in VS Code

`Ctrl+P` → `ext install sio2boss.run-xml-to-launch-json`

### 3. Run the conversion per repo

Command Palette → "RX2LJ: Convert run.xml files to launch.json".

Produces `.vscode/launch.json` with entries matching the `.run/*.run.xml` files.

### 4. Move env vars from launch.json into `.env`

The generated `launch.json` has env vars inline. Move them out.

`.env` (repo root, gitignored):

```
DHP_MULTI_TENANTS={"secretMapping":[...]}
SPRING_PROFILES_ACTIVE=dev
```

`.vscode/launch.json` — replace the inline `env` block with `envFile`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Debug DHP (dev)",
      "request": "launch",
      "mainClass": "com.humana.dhp.DhpDemographicServiceApplication",
      "projectName": "dhp-demographic-service",
      "envFile": "${workspaceFolder}/.env",
      "vmArgs": "-Dspring.profiles.active=dev"
    }
  ]
}
```

`${workspaceFolder}` resolves to each repo's folder inside a multi-root workspace — the same template works across all repos.

Add `.env` to `.gitignore`.

### 5. Create the multi-root workspace at the parent folder

`<parent-folder>/projects.code-workspace`:

```json
{
  "folders": [
    { "path": "cloud30-dige-bds-dhp-demographic-service" },
    { "path": "other-service" }
  ],
  "settings": {
    "java.configuration.updateBuildConfiguration": "automatic"
  }
}
```

Open with `code projects.code-workspace`. VS Code respects each subfolder's own `.vscode/` settings.

### 6. Verify F5 debugging works

Open each repo's main class. Press F5. The Spring Boot Dashboard picks up the launch configs automatically.

## Manual conversion (if the extension fails)

For Spring Boot Ultimate configs the extension chokes on, do it by hand.

IntelliJ XML:

```xml
<envs>
  <env name="DHP_MULTI_TENANTS" value="{&quot;secretMapping&quot;:[...]}" />
  <env name="SPRING_PROFILES_ACTIVE" value="dev" />
</envs>
```

VS Code `launch.json`:

```json
"env": {
  "DHP_MULTI_TENANTS": "{\"secretMapping\":[...]}",
  "SPRING_PROFILES_ACTIVE": "dev"
}
```

XML entity decoding:

| XML | JSON |
|---|---|
| `&quot;` | `\"` |
| `&amp;` | `&` |
| `&lt;` | `<` |
| `&gt;` | `>` |

`mainClass` value comes from `<option name="SPRING_BOOT_MAIN_CLASS" value="..."/>`.

## Multiple profiles per repo

VS Code Java debug supports an array of envFiles:

```json
"envFile": [
  "${workspaceFolder}/.env",
  "${workspaceFolder}/.env.dev"
]
```

Or create multiple configurations and switch via the Run/Debug dropdown:

```json
"configurations": [
  { "name": "Debug (dev)",  "envFile": "${workspaceFolder}/.env.dev",  "...": "..." },
  { "name": "Debug (test)", "envFile": "${workspaceFolder}/.env.test", "...": "..." }
]
```

## Alternative: spring-dotenv (Spring-level)

`spring-dotenv` reads `.env` at Spring Boot startup as a Spring PropertySource.

Add to `build.gradle`:

```groovy
implementation 'me.paulschwarz:spring-dotenv:3.0.0'
```

Drop `.env` in repo root. Spring Boot reads it on startup.

| Aspect | spring-dotenv | launch.json `envFile` |
|---|---|---|
| Scope | Spring `@Value`, `Environment` | OS-level + Spring |
| `System.getenv()` works | No | Yes |
| Needs `launch.json` | No | Yes |
| Works in terminal run (`gradle bootRun`) | Yes | No |
| Secret stays out of VCS | Yes (.gitignore) | Yes (.gitignore) |

Use both together if you want both terminal and F5 debugging covered with the same `.env`.

## Migration tools reference

| Tool | Source format | Status |
|---|---|---|
| `sio2boss.run-xml-to-launch-json` (VS Code Marketplace) | `.run/*.run.xml` | Active. Command Palette: "RX2LJ: Convert run.xml files to launch.json" |
| `topscoder/jetbrains-vscode` (Python script) | `.idea/workspace.xml` | Archived January 2024; still works for basic configs. Usage: `python3 convert.py <workspace.xml> <launch.json>` |
| Manual conversion | either | ~5 minutes per config. Mechanical XML → JSON transform. |

## What to skip / avoid

- Migrating Ultimate Spring Boot run configs directly — convert to Application/Gradle type in IntelliJ first, then run the converter.
- Pasting secrets into `launch.json` — move to `.env`, reference via `envFile`.
- `direnv` on Windows as the primary mechanism — works but doesn't integrate with VS Code's debug flow.
- Spring Boot Dashboard's `spring-boot.run.env` setting alongside `launch.json` — pick one source of truth (`launch.json`).

## Verification checklist

1. `code projects.code-workspace` opens; all repos visible in Explorer.
2. F5 in each repo's main class starts the Spring Boot app.
3. Logs show the expected active profile.
4. At a breakpoint, `System.getenv("DHP_MULTI_TENANTS")` returns the value from `.env` (only if using `envFile`; spring-dotenv does **not** populate `System.getenv`).
5. `git status` per repo: `.env` untracked; `.vscode/launch.json` tracked, no secrets.

## Sources

- [run.xml to launch.json (VS Code Marketplace)](https://marketplace.visualstudio.com/items?itemName=sio2boss.run-xml-to-launch-json)
- [topscoder/jetbrains-vscode (GitHub, archived)](https://github.com/topscoder/jetbrains-vscode)
- [How do I map IntelliJ Run Configuration to VSCode? (vscode-java #2582)](https://github.com/redhat-developer/vscode-java/issues/2582)
- [Launcher to support multiple envFiles (vscode-java-debug #1505)](https://github.com/microsoft/vscode-java-debug/issues/1505)
- [Spring Boot in Visual Studio Code (official docs)](https://code.visualstudio.com/docs/java/java-spring-boot)
- [Managing Java Projects in VS Code](https://code.visualstudio.com/docs/java/java-project)
- [Adding Env variables to your spring-boot project on VS Code](https://kastroud.hashnode.dev/adding-env-variables-to-your-spring-boot-project-on-vs-code)
- [.ENV Switcher extension](https://marketplace.visualstudio.com/items?itemName=EcksDy.env-switcher)
- [Multi-root Workspaces (VS Code docs)](https://code.visualstudio.com/docs/editor/multi-root-workspaces)
