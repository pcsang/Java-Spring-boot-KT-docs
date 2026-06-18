# DHP Docs

Reference documents for the Humana Digital Health Platform.

## Table of Contents

- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Tooling](#tooling)
- [Resumes](#resumes)

---

## Architecture

[`architecture/`](architecture/)

| File | Description |
|---|---|
| [ARCHITECTURE.md](architecture/ARCHITECTURE.md) | Full service map — nine DHP microservices, inter-service call graph, known gaps |
| [ARCHITECTURE_REVIEW_DOC.md](architecture/ARCHITECTURE_REVIEW_DOC.md) | SME architecture review — findings, healthcare capability rankings, recommended next steps |

---

## Tech Stack

[`tech-stack/`](tech-stack/)

| File | Description |
|---|---|
| [tech-stack.md](tech-stack/tech-stack.md) | Java DHP master tech stack checklist (56 entries, 14 categories) |
| [tech-stack-dotnet.md](tech-stack/tech-stack-dotnet.md) | .NET equivalent tech stack with architect-revised recommendations |

### Curriculum

[`tech-stack/curriculum/`](tech-stack/curriculum/) — sequenced learning path through the DHP stack.

| Module | Topic |
|---|---|
| 01 | Runtime & Framework |
| 02 | Security & Auth |
| 03 | Database |
| 04 | Cache & Messaging |
| 05 | Resilience & HTTP |
| 06 | API & Serialization |
| 07 | Infra & Frontend |
| 08 | External APIs |
| 09 | Build & Tooling |
| 10 | DHP Shared Libraries |

### Lessons

[`tech-stack/lessons/`](tech-stack/lessons/) — per-technology deep-dive reference notes.

**Core:** `java-17` · `spring-boot` · `spring-security` · `spring-webflux` · `jooq` · `jpa-hibernate` · `liquibase` · `oauth2-jwt` · `postgresql` · `sql-server` · `redis` · `resilience4j`

**Infra:** `gradle`

**Specialist:** `forgerock-ciam` · `azure-ad-entra` · `plainid-pbac` · `jpa-hibernate`

---

## Tooling

[`tooling/`](tooling/) — IDE setup and run-config guides.

| File | Description |
|---|---|
| [intellij-multi-repo-workflow.md](tooling/intellij-multi-repo-workflow.md) | IntelliJ setup for multiple Gradle Spring Boot repos in one window |
| [intellij-ultimate-to-community-migration.md](tooling/intellij-ultimate-to-community-migration.md) | Migration plan from Ultimate to Community edition |
| [intellij-to-vscode-migration.md](tooling/intellij-to-vscode-migration.md) | Moving multiple Java repos from IntelliJ to VS Code |
| [intellij-version-comparison.md](tooling/intellij-version-comparison.md) | 2023.x Community vs Ultimate — Windsurf/Codeium plugin compatibility |
| [spring-boot-application-vs-gradle-run-config.md](tooling/spring-boot-application-vs-gradle-run-config.md) | Application run config vs Gradle bootRun — side-by-side comparison |

---

## Resumes

[`resumes/`](resumes/) — Java and .NET resume variants for DHP backend engineers.

| File | Stack | Style |
|---|---|---|
| [resume-java.md](resumes/resume-java.md) | Java | Concise (core tech only) |
| [resume-java-hemingway.md](resumes/resume-java-hemingway.md) | Java | Hemingway |
| [resume-java-plain-language.md](resumes/resume-java-plain-language.md) | Java | Plain Language |
| [resume-java-inverted-pyramid.md](resumes/resume-java-inverted-pyramid.md) | Java | Inverted Pyramid |
| [resume-dotnet.md](resumes/resume-dotnet.md) | .NET | Concise (core tech only) |
| [resume-dotnet-revised.md](resumes/resume-dotnet-revised.md) | .NET | Concise — architect-revised stack |
| [resume-dotnet-hemingway.md](resumes/resume-dotnet-hemingway.md) | .NET | Hemingway |
| [resume-dotnet-plain-language.md](resumes/resume-dotnet-plain-language.md) | .NET | Plain Language |
| [resume-dotnet-inverted-pyramid.md](resumes/resume-dotnet-inverted-pyramid.md) | .NET | Inverted Pyramid |
