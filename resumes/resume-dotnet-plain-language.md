# Backend Engineer — .NET / ASP.NET Core
**TMA Solutions** · +84 28 3997 8000 · sales@tmasolutions.com · https://www.tmasolutions.com

---

## HIGHLIGHTS

3+ years of experience building backend microservices with .NET 8 for the Humana Digital Health Platform (DHP).

- Develops C# 12 / .NET 8 microservices using ASP.NET Core 8 on a US enterprise healthcare platform.
- Secures APIs with JWT bearer authentication, Microsoft.Identity.Web, and ForgeRock CIAM integration.
- Persists data in SQL Server and PostgreSQL using Entity Framework Core 8 and Dapper.
- Manages database schema migrations using EF Core Migrations and FluentMigrator.
- Caches tokens and application data in Redis using the StackExchange.Redis client.
- Publishes healthcare events to Apache Kafka using the Confluent.Kafka .NET client.
- Applies Polly circuit breakers and retry policies to protect downstream API calls.
- Measures code coverage with Coverlet and passes SonarQube .NET Analyzer quality gates.
- Works in an Agile/Scrum team using JIRA and Confluence.

---

## TECHNICAL SKILLS

### Programming Languages and Frameworks
- **C# 12 / .NET 8 LTS**: ASP.NET Core 8 (MVC controllers, Minimal APIs, Hosted Services)
- **Entity Framework Core 8**: code-first, repository pattern, LINQ queries, change tracking

### Security and Identity
- `Microsoft.AspNetCore.Authentication.JwtBearer`: JWT bearer token validation against JWKS URI
- `Microsoft.Identity.Web`: Azure AD / Entra OIDC integration, token validation, role/scope extraction
- `System.IdentityModel.Tokens.Jwt` / IdentityModel: JWT parsing, signing, and protocol helpers
- ForgeRock CIAM: client credentials grant and opaque token introspection via `HttpClient`
- OPA (Open Policy Agent): policy-based access control for fine-grained child-account authorization

### Database
- SQL Server (primary store for 7 of 9 DHP services), PostgreSQL
- Entity Framework Core 8: ORM for entity lifecycle, write-side operations, and connection pooling
- Dapper 2.x: lightweight micro-ORM for complex read queries and projections
- SqlKata 2.x: fluent SQL query builder for dynamic, composable WHERE clauses
- FluentMigrator 5.x: dedicated schema migration framework for richer migration control

### Caching
- StackExchange.Redis 2.x: connection multiplexing, SSL, per-key TTL management
- `Microsoft.Extensions.Caching.StackExchangeRedis`: `IDistributedCache` integration
- `Microsoft.Extensions.Caching.Memory`: in-process local cache for low-latency lookups

### Messaging
- Confluent.Kafka 2.x: producer and consumer with SASL_SSL transport configuration

### Resilience
- Polly 8.x: circuit breaker (COUNT_BASED), retry, timeout, bulkhead policies
- `Microsoft.Extensions.Http.Polly`: Polly integration in `IHttpClientFactory` pipelines

### API and Integration
- Swashbuckle.AspNetCore 6.x: OpenAPI 3 spec and embedded Swagger UI
- `IHttpClientFactory`: named and typed HTTP client lifecycle management
- CoreWCF 1.x: SOAP client for enterprise address and encryption services
- Hl7.Fhir.R4 (Firely .NET SDK 5.x): HL7 FHIR R4 health data resource model and parser

### Build and CI/CD
- dotnet CLI / MSBuild, Coverlet 6.x (branch coverage enforcement), SonarQube .NET Analyzer
- Azure Artifacts / NuGet (DHP shared library resolution), Docker, GitLab CI

### Infrastructure
- Azure Application Insights: distributed tracing and APM telemetry
- LaunchDarkly .NET SDK 8.x: runtime feature-flag management
- Google.Apis.Auth: service-account authentication for Google IAP
- Apigee Hybrid: API gateway for downstream service integration

### Collaboration Tools
- REST testing: Postman, Swagger UI
- Agile: JIRA, Confluence
- Source control: GitLab

---

## RELEVANT PROJECTS

### Humana Digital Health Platform (DHP)
**Client:** Humana (US Healthcare)
**Duration:** 01/2024 – Present
**Role:** .NET Backend Engineer

**Project Introduction:**
Humana DHP is a microservice platform that delivers digital health services to Humana members. The platform includes nine services built on .NET 8 and ASP.NET Core 8: member demographics, health assessment, OTP, pharmacy lookup, provider search, drug management, health claims, identity management, and web experience. ForgeRock CIAM serves as the identity backbone. Azure AD is the inbound authentication provider for the web experience service. The platform applies strict healthcare data security rules and enforces multi-tenant request routing.

**Duties:**
- Developed REST controllers and Minimal API endpoints using ASP.NET Core 8.
- Configured JWT bearer middleware (`JwtBearer`) against ForgeRock CIAM JWKS URI for inbound request validation.
- Set up `Microsoft.Identity.Web` for Azure AD JWT validation in the bds-we equivalent service.
- Implemented an ASP.NET Core middleware pipeline equivalent to the Java SecurityFilterChain with credential validation and member identity extraction.
- Used Entity Framework Core 8 for entity lifecycle management and write-side persistence across SQL Server and PostgreSQL.
- Used Dapper and SqlKata for complex read queries, CTEs, and multi-table joins that EF Core LINQ cannot express cleanly.
- Applied FluentMigrator changelogs to manage schema versions across SQL Server (7 services) and PostgreSQL (xiam-waa equivalent).
- Configured StackExchange.Redis multiplexer with per-service TTL aligned below ForgeRock token expiry to prevent stale-token 401 errors.
- Published SNP and non-SNP health assessment events to Kafka using Confluent.Kafka with SASL_SSL transport.
- Added Polly COUNT_BASED circuit breaker on the PDS client in bds-provider and five named retry policies across downstream clients.
- Configured eight named Polly retry policies and a COUNT_BASED circuit breaker on MyRx in dhp-drug.
- Called Apigee Hybrid gateway endpoints for downstream provider (bds-provider) and drug (dhp-drug) service integrations.
- Implemented FHIR R4 data structures using the Firely .NET SDK (`Hl7.Fhir.R4`) in the dhp-hc equivalent service.
- Integrated Google.Apis.Auth service-account credentials for Google IAP-protected HPIE calls in dhp-drug.
- Wired LaunchDarkly .NET SDK 8.x for runtime feature flag toggling in dhp-drug.
- Enforced code coverage with Coverlet and passed SonarQube .NET Analyzer quality gates on each build.
- Consumed DHP .NET shared libraries: DHP.Security.Library, DHP.MultiTenancy.Utils, DHP.Rest.Utils, DHP.Exception.Utils, DHP.Logging.Utils.
- Participated in peer code reviews, sprint planning, and sprint demo presentations.

**Technologies:**
- Language / Framework: C# 12, .NET 8, ASP.NET Core 8, Entity Framework Core 8
- Security: JWT Bearer, Microsoft.Identity.Web, ForgeRock CIAM, Azure AD/Entra, OPA PBAC
- Database: SQL Server, PostgreSQL, EF Core 8, Dapper, SqlKata, FluentMigrator
- Caching: StackExchange.Redis, IDistributedCache
- Messaging: Confluent.Kafka (SASL_SSL)
- Resilience: Polly 8.x (circuit breaker, retry)
- API: Swashbuckle/OpenAPI, IHttpClientFactory, CoreWCF, Apigee Hybrid, Hl7.Fhir.R4
- Build: dotnet CLI, Coverlet, SonarQube, Azure Artifacts / NuGet
- Infrastructure: Azure Application Insights, LaunchDarkly .NET SDK, Google.Apis.Auth, Docker, GitLab CI

---

## EDUCATION

[University Name], [City], Vietnam
Bachelor of Science in Software Engineering
