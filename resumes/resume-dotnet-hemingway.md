# Backend Engineer — .NET / ASP.NET Core
**TMA Solutions**

---

## HIGHLIGHTS

3+ years. Nine microservices. Humana Digital Health Platform. Built in .NET 8.

- Writes C# 12 microservices on ASP.NET Core 8.
- Secures APIs with JWT bearer auth, Microsoft.Identity.Web, and ForgeRock CIAM.
- Persists data with EF Core 8 and Dapper. SQL Server and PostgreSQL.
- Caches tokens in Redis. Uses StackExchange.Redis. Aligns TTL to token expiry.
- Publishes health events to Kafka. Uses Confluent.Kafka. SASL_SSL transport.
- Protects downstream calls with Polly circuit breakers and retry.
- Ships with Coverlet coverage. Clears SonarQube .NET Analyzer gates.

---

## TECHNICAL SKILLS

**Languages:** C# 12, .NET 8
**Frameworks:** ASP.NET Core 8 · Entity Framework Core 8 · Minimal APIs · Hosted Services
**Security:** JWT Bearer · Microsoft.Identity.Web · ForgeRock CIAM · Azure AD/Entra · OPA PBAC
**Database:** SQL Server · PostgreSQL · EF Core 8 · Dapper · SqlKata · FluentMigrator
**Cache:** StackExchange.Redis · IDistributedCache · Memory Cache
**Messaging:** Confluent.Kafka (SASL_SSL)
**Resilience:** Polly 8.x — circuit breaker, retry, timeout
**Build:** dotnet CLI · Coverlet · SonarQube · Azure Artifacts · Docker · GitLab CI

---

## RELEVANT PROJECTS

### Humana Digital Health Platform (DHP)
**Client:** Humana (US Healthcare) | **Duration:** 01/2024 – Present

Nine ASP.NET Core 8 microservices. Healthcare data for millions of US members. ForgeRock CIAM identity backbone.

**Duties:**
- Built REST controllers and Minimal API endpoints. C# 12, ASP.NET Core 8.
- Configured `JwtBearer` middleware. Validated tokens against ForgeRock CIAM JWKS URI on three services.
- Called ForgeRock introspection endpoint via `HttpClient` on four services.
- Set up `Microsoft.Identity.Web` for Azure AD JWT validation. Handled dual-realm pattern.
- Used EF Core for entity writes. Dapper and SqlKata for complex reads. Split persistence cleanly.
- Applied FluentMigrator changelogs. SQL Server on seven services. PostgreSQL on xiam-waa equivalent.
- Configured StackExchange.Redis multiplexer. Set per-cache TTL below ForgeRock token expiry. Prevented stale 401s.
- Published SNP and non-SNP events to Kafka. Confluent.Kafka. SASL_SSL transport.
- Added Polly COUNT_BASED circuit breaker on PDS client (bds-provider). Added five named retry policies.
- Added eight named Polly retry policies to dhp-drug. Applied COUNT_BASED CB on MyRx client.
- Called Apigee Hybrid endpoints for bds-provider and dhp-drug downstream integrations.
- Implemented FHIR R4 resources using Firely .NET SDK (`Hl7.Fhir.R4`) in dhp-hc equivalent.
- Authenticated against Google IAP with `Google.Apis.Auth` for HPIE calls.
- Toggled dhp-drug features with LaunchDarkly .NET SDK.
- Met Coverlet coverage targets. Cleared SonarQube .NET Analyzer gates on every build.
- Used DHP .NET libs: DHP.Security.Library · DHP.MultiTenancy.Utils · DHP.Rest.Utils.

**Technologies:**
C# 12 · .NET 8 · ASP.NET Core 8 · EF Core 8 · JWT Bearer · Microsoft.Identity.Web · ForgeRock CIAM · Azure AD/Entra · Dapper · SqlKata · FluentMigrator · SQL Server · PostgreSQL · StackExchange.Redis · Confluent.Kafka · Polly · Apigee · Hl7.Fhir.R4 · Google.Apis.Auth · LaunchDarkly · Coverlet · SonarQube · Docker · GitLab CI

---

## EDUCATION

[University Name] — Bachelor of Software Engineering
