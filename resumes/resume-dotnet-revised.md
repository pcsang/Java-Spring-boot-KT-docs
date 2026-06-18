# Backend Engineer — .NET / ASP.NET Core
**TMA Solutions**

---

## HIGHLIGHTS

4+ years building healthcare microservices on Digital Health Platform.

- C# 12, .NET 8, ASP.NET Core 8, Entity Framework Core 8.
- SQL Server, PostgreSQL, Dapper, EF Core Migrations.
- StackExchange.Redis, Confluent.Kafka (SASL_SSL).
- OpenTelemetry → Azure App Insights, Coverlet branch coverage, SonarQube .NET Analyzer, dotnet CLI, Docker.

---

## TECHNICAL SKILLS

- **Languages:** C# 12, .NET 8
- **Frameworks:** ASP.NET Core 8, Entity Framework Core 8, Minimal APIs, Hosted Services
- **Security:** JWT Bearer, Microsoft.Identity.Web, ForgeRock CIAM, Azure AD/Entra, PlainID PBAC (IAuthorizationHandler)
- **Database:** SQL Server, PostgreSQL, EF Core 8, Dapper, EF Core Migrations
- **Cache:** StackExchange.Redis, IDistributedCache
- **Messaging:** Confluent.Kafka (SASL_SSL)
- **Observability:** OpenTelemetry .NET, Azure Application Insights
- **Build:** dotnet CLI, Coverlet, SonarQube, Nullable refs, BannedApiAnalyzers, .NET Aspire, Azure Artifacts, Docker

---

## RELEVANT PROJECTS

### Digital Health Platform (DHP)
**Duration:** 01/2022 – Present

Nine ASP.NET Core 8 microservices. Healthcare data for millions of US members. ForgeRock CIAM identity backbone.

**Duties:**
- Built REST controllers and Minimal API endpoints. C# 12, ASP.NET Core 8.
- Secured APIs with JWT bearer auth. Validated tokens against ForgeRock CIAM on three services. Called introspection endpoint on four.
- Integrated Microsoft.Identity.Web for Azure AD JWT validation. Handled dual-realm pattern.
- Enforced fine-grained authorization via PlainID PDP API behind ASP.NET Core IAuthorizationHandler policy pipeline.
- Persisted data using EF Core 8 for entity writes and Dapper for complex reads. Managed schemas with EF Core Migrations.
- Cached tokens in StackExchange.Redis with per-cache TTL. Published health events to Kafka with Confluent.Kafka (SASL_SSL).
- Applied Polly circuit-breaker and retry policies via Microsoft.Extensions.Http.Resilience across Apigee and ForgeRock downstream clients.
- Instrumented distributed traces with OpenTelemetry .NET exported to Azure Application Insights.
- Enforced coverage with Coverlet and BannedApiAnalyzers CI gates. Cleared SonarQube .NET Analyzer gates on every build.

**Technologies:**
- Language/Framework: C# 12, .NET 8, ASP.NET Core 8, Entity Framework Core 8
- Security: JWT Bearer, Microsoft.Identity.Web, ForgeRock CIAM, Azure AD/Entra, PlainID PBAC (IAuthorizationHandler)
- Database: SQL Server, PostgreSQL, EF Core 8, Dapper, EF Core Migrations
- Cache: StackExchange.Redis, IDistributedCache
- Messaging: Confluent.Kafka (SASL_SSL)
- Resilience: Polly 8.x, Microsoft.Extensions.Http.Resilience
- Observability: OpenTelemetry .NET, Azure Application Insights
- Build: dotnet CLI, Coverlet, SonarQube, Nullable refs, BannedApiAnalyzers, .NET Aspire, Docker

---

## EDUCATION

[University Name] — Bachelor of Software Engineering
