# Backend Engineer — .NET / ASP.NET Core
**TMA Solutions**

---

## HIGHLIGHTS

**.NET 8 microservice engineer on Humana DHP — nine-service US healthcare platform.**
Delivered production ASP.NET Core 8 backends across demographics, pharmacy, provider search, drug management, OTP, health assessment, health claims, identity management, and web experience.

- Secured all services with JWT bearer middleware (`JwtBearer`) and Azure AD dual-realm via `Microsoft.Identity.Web`.
- Enforced code quality with Coverlet coverage thresholds and SonarQube .NET Analyzer on every build.
- Designed Polly circuit-breaker + retry architecture: five named policies for bds-provider, eight for dhp-drug.
- Delivered Confluent.Kafka event pipeline (SASL_SSL) for health assessment SNP/non-SNP event publishing.
- Built EF Core + Dapper dual persistence layer: EF Core for write-side entity management, Dapper for complex reads.
- Configured StackExchange.Redis with per-cache TTL aligned below ForgeRock token expiry to prevent stale-token 401 errors.

---

## TECHNICAL SKILLS

**Core Production Stack:**
C# 12 · .NET 8 · ASP.NET Core 8 · Entity Framework Core 8 · Dapper · SqlKata · SQL Server · PostgreSQL

**Security (Healthcare-Critical):**
`Microsoft.AspNetCore.Authentication.JwtBearer` · `Microsoft.Identity.Web` · ForgeRock CIAM · Azure AD/Entra · OPA PBAC

**Supporting Technologies:**
StackExchange.Redis · Confluent.Kafka (SASL_SSL) · Polly 8.x · FluentMigrator · Hl7.Fhir.R4 (Firely SDK)

**Build and Quality:**
dotnet CLI / MSBuild · Coverlet (branch coverage enforcement) · SonarQube .NET Analyzer · Azure Artifacts / NuGet · Docker · GitLab CI

---

## RELEVANT PROJECTS

### Humana Digital Health Platform (DHP)
**Client:** Humana (US Healthcare) | **Duration:** 01/2024 – Present | **Role:** .NET Backend Engineer

Nine ASP.NET Core 8 microservices. Multi-tenant architecture. ForgeRock CIAM identity backbone. US enterprise healthcare client.

**Highest-impact contributions:**
- Owned bds-assessment .NET service: Confluent.Kafka publisher (SNP/non-SNP), Polly CB + retry on Core API and Demographics Config, JWT validation, Coverlet coverage gate.
- Owned bds-provider .NET service: COUNT_BASED Polly circuit breaker on PDS client, five named retry policies (PDS, GeocodingByZip, MmpPlus, GetPcp, Vericred), Apigee Hybrid gateway integration.
- Delivered dhp-drug resilience layer: COUNT_BASED CB on MyRx, eight named Polly retry policies, Google.Apis.Auth service-account auth for HPIE, LaunchDarkly .NET SDK feature-flag integration.
- Implemented ForgeRock CIAM dual-flow in .NET: `JwtBearer` middleware on three services; introspection via `HttpClient` on four services; `Microsoft.Identity.Web` Azure AD for bds-we.

**Standard delivery across all services:**
- Built REST controllers and Minimal API endpoints using ASP.NET Core 8.
- Configured ASP.NET Core middleware pipeline as equivalent to the Java `SecurityFilterChain`.
- Applied FluentMigrator changelogs for SQL Server and PostgreSQL schema version control.
- Used Dapper + SqlKata for complex read queries; EF Core 8 for write-side entity operations.
- Configured StackExchange.Redis multiplexer with per-service TTL policies.

**Supporting contributions:**
- Implemented Hl7.Fhir.R4 (Firely .NET SDK) resource model and parser in dhp-hc equivalent.
- Integrated OPA-based policy engine for xiam-waa equivalent child-account authorization.
- Used DHP .NET shared libraries: DHP.Security.Library, DHP.MultiTenancy.Utils, DHP.Rest.Utils, DHP.Exception.Utils, DHP.Logging.Utils.
- Participated in peer code reviews, sprint planning, and sprint demos.

**Technologies:**
C# 12 · .NET 8 · ASP.NET Core 8 · EF Core 8 · JWT Bearer · Microsoft.Identity.Web · ForgeRock CIAM · Azure AD/Entra · Dapper · SqlKata · FluentMigrator · SQL Server · PostgreSQL · StackExchange.Redis · Confluent.Kafka · Polly 8.x · Apigee Hybrid · Hl7.Fhir.R4 · OPA PBAC · Google.Apis.Auth · LaunchDarkly .NET SDK · dotnet CLI · Coverlet · SonarQube · Docker · GitLab CI

---

## EDUCATION

[University Name], Vietnam
Bachelor of Science in Software Engineering
