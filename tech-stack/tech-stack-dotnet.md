# DHP Platform — .NET Tech Stack Checklist

> .NET equivalent of the DHP Java Master Tech Stack Checklist.
> Maps every Java/JVM technology to its closest .NET counterpart.
> Sources: `TECH_STACK.md` Master Tech Stack Checklist (Java baseline).
> **Revised 2026-06-18** — updated per architecture review; reflects recommended stack, not one-to-one Java mapping.

---

## Table of Contents

- [Core Runtime](#core-runtime)
- [Security / Auth](#security--auth)
- [Database](#database)
- [Caching](#caching)
- [Messaging](#messaging)
- [Resilience](#resilience)
- [HTTP Client](#http-client)
- [API / FHIR](#api--fhir)
- [Serialization](#serialization)
- [Integration / Special](#integration--special)
- [Infrastructure](#infrastructure)
- [External APIs](#external-apis)
- [Build and CI](#build-and-ci)
- [DHP .NET Shared Library Equivalents](#dhp-net-shared-library-equivalents)
- [Short Reference: Java → .NET Mapping](#short-reference-java--net-mapping)

---

## Core Runtime

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | C# | 12 | Runtime | Java 17 | Statically typed, OOP language compiling to .NET IL — primary DHP service language |
| [ ] | Kotlin (JVM) → N/A | — | Runtime | Kotlin 2.1.20 | No direct .NET equivalent; C# has built-in null-safety and async/await as substitutes |
| [ ] | .NET | 8 LTS | Runtime | JVM 17 | Cross-platform runtime (Windows, Linux, macOS); LTS release matching Java 17 support cycle |
| [ ] | ASP.NET Core | 8 | Framework | Spring Boot 3.5.x | Opinionated, high-performance web framework with auto-wired middleware and DI container |
| [ ] | ASP.NET Core MVC | 8 | Framework | Spring MVC (Tomcat) | Controller-based request routing for synchronous HTTP endpoints |
| [ ] | ASP.NET Core Minimal API | 8 | Framework | Spring MVC (lightweight routes) | Lightweight endpoint routing without controller classes — ideal for simple services |
| [ ] | ASP.NET Core Hosted Services | 8 | Framework | Spring `@Scheduled` / `ApplicationRunner` | Background processing host — runs startup tasks and recurring jobs |
| [ ] | ASP.NET Core Health Checks | 8 | Framework | Spring Actuator `/actuator/health` | Built-in health endpoint for Kubernetes liveness/readiness probes |

---

## Security / Auth

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | Microsoft.AspNetCore.Authentication.JwtBearer | 8 | Security | Spring Security OAuth2 Resource Server (JWT) | Validates JWT bearer tokens on every inbound request via JWKS URI |
| [ ] | Microsoft.Identity.Web | 3.x | Security | Spring Security Azure AD starter | Azure AD / Entra OIDC integration — handles JWKS caching, audience validation, roles/scp claims |
| [ ] | IdentityModel (introspection client) | 7.x | Security | Nimbus JOSE JWT 10.0.2 | OAuth2 token-introspection client for opaque-token services (bds-otp, bds-pharmacy, dhp-drug, xiam-waa); no Duende/IdentityServer license needed |
| [ ] | System.IdentityModel.Tokens.Jwt | 8 | Security | Nimbus JOSE JWT (low-level) | Low-level JWT parse, sign, and validate library — used by JwtBearer under the hood |
| [ ] | ForgeRock CIAM | — | Security | ForgeRock CIAM | Same platform; call token endpoint and JWKS URI via `HttpClient` from .NET |
| [ ] | Azure AD / Entra | — | Security | Azure AD / Entra | Same platform; `Microsoft.Identity.Web` is the .NET integration library |
| [ ] | PlainID PDP API (IAuthorizationHandler) | — | Security | PlainID PBAC | Call PlainID's authorization endpoint via `HttpClient` behind ASP.NET Core's `IAuthorizationHandler` / policy-based authorization pipeline — no OPA SDK needed |
| [ ] | DHP OAuth Proxy | — | Security | DHP OAuth Proxy | Same internal proxy; consume via `HttpClient` — no .NET-specific SDK needed |

---

## Database

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | Microsoft SQL Server | — | Database | Microsoft SQL Server | Same database engine as Java stack; primary store for 7 of 9 services |
| [ ] | PostgreSQL | — | Database | PostgreSQL | Same database engine; used by xiam-waa equivalent |
| [ ] | Microsoft.Data.SqlClient | 5.x | Database | mssql-jdbc (10.2.4 – 12.4.3) | Official ADO.NET driver for SQL Server; replaces legacy `System.Data.SqlClient` |
| [ ] | Npgsql | 8.x | Database | org.postgresql.Driver | ADO.NET + EF Core provider for PostgreSQL; supports batch inserts and JSONB |
| [ ] | Entity Framework Core | 8 | Database | JPA / Hibernate (Spring Data JPA) | Full-featured ORM — entity mapping, change tracking, LINQ queries, lazy loading |
| [ ] | EF Core Code-First Migrations | 8 | Database | Liquibase | Built-in schema version control; generates SQL migration scripts from model changes |
| [ ] | FluentMigrator | 5.x | Database | Liquibase (richer control) | Dedicated .NET migration framework — use only for raw-SQL edge cases EF Core Migrations cannot express; never run both tools in the same service |
| [ ] | Dapper | 2.x | Database | jOOQ (read side only) | Lightweight micro-ORM — maps raw SQL results to POCOs; covers complex read queries that EF Core LINQ handles less cleanly |
| [ ] | Built-in Npgsql / SqlClient connection pooling | 8 | Database | HikariCP | Connection pool managed by the ADO.NET provider — configure `Max Pool Size` in the connection string |

---

## Caching

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | StackExchange.Redis | 2.x | Cache | Jedis (synchronous Java Redis client) | High-performance .NET Redis client — multiplexed connections, SSL, pub/sub |
| [ ] | Microsoft.Extensions.Caching.StackExchangeRedis | 8 | Cache | Spring `RedisCacheManager` | ASP.NET Core `IDistributedCache` integration backed by StackExchange.Redis |
| [ ] | Microsoft.Extensions.Caching.Memory | 8 | Cache | Caffeine (in-process cache) | Built-in in-process local cache — sliding/absolute expiry, size limit |
| [ ] | IDistributedCache | 8 | Cache | Spring Cache abstraction | Abstraction over distributed caches (Redis, SQL Server, etc.) — swap provider without changing service code |

---

## Messaging

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | Confluent.Kafka | 2.x | Messaging | kafka-clients 3.9.1 / 4.2.0 | Official .NET Kafka client — producer, consumer, SASL_SSL config, exactly-once semantics; wrap in `DHP.Messaging.Utils` for shared config |

---

## Resilience

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | Polly | 8.x | Resilience | Resilience4j 2.0.2 | Circuit breaker, retry, timeout, bulkhead, and hedging policies for .NET |
| [ ] | Microsoft.Extensions.Http.Resilience | 8 | Resilience | Resilience4j (WebClient integration) | Standard resilience handler — pre-tuned retry + circuit-breaker + timeout + hedging in one registration, with built-in telemetry; replaces the stale `Microsoft.Extensions.Http.Polly` |

---

## HTTP Client

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | IHttpClientFactory + HttpClient | 8 | HTTP Client | Spring `WebClient` / `RestClient` factory | Managed `HttpClient` lifecycle — named and typed clients, avoids socket exhaustion; pair with `Microsoft.Extensions.Http.Resilience` for uniform resilience |
| [ ] | Refit | 7.x | HTTP Client | Spring Cloud OpenFeign | Declarative REST client via C# interface definitions — covers all downstream service calls that previously used Feign or HttpComponents |

---

## API / FHIR

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | Hl7.Fhir.R4 (Firely .NET SDK) | 5.x | API / FHIR | HAPI FHIR 8.8.1 | .NET reference implementation of HL7 FHIR R4 — resource model, parser, validator |
| [ ] | Firely.Fhir.Validation | 5.x | API / FHIR | HL7 toolchain 6.9.7 | FHIR R4 structure definition validation — equivalent to HL7 toolchain in dhp-hc |
| [ ] | Swashbuckle.AspNetCore | 6.x | API Docs | SpringDoc OpenAPI 2.8.9 | Auto-generates OpenAPI 3 spec and serves embedded Swagger UI for ASP.NET Core — sole OpenAPI tool; NSwag is redundant |

---

## Serialization

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | System.Text.Json | 8 | Serialization | Jackson 2.21.1 | Built-in high-performance JSON library — primary JSON tool; use source-generated serializer contexts on hot paths (claims, FHIR payloads) to eliminate reflection |
| [ ] | Newtonsoft.Json | 13.x | Serialization | Jackson (complex scenarios) | Feature-rich JSON library with advanced converters — use when `System.Text.Json` falls short |
| [ ] | Google.Protobuf | 3.x | Serialization | Google Protobuf 4.28.2 | Google Protocol Buffers for .NET — same binary format, different generated classes |
| [ ] | System.Xml.Serialization | 8 | Serialization | JAXB 2.1.3 | Built-in XML data binding via `XmlSerializer` and attributes |
| [ ] | System.ServiceModel.Http (WCF client) | 6.x | Serialization | Jakarta XML WS 4.0.0 | MS-supported WCF client for consuming SOAP services — generate typed proxy with `dotnet-svcutil`; use for bds-demo EAS integration |

---

## Integration / Special

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | System.ServiceModel.Http + dotnet-svcutil | 6.x | Integration | Spring WS (SOAP client) | MS-supported WCF client libraries; `dotnet-svcutil` generates a typed proxy from the EAS WSDL — correct choice for a consumer-only SOAP integration |
| [ ] | Google.Apis.Auth | 1.x | Infrastructure | google-auth-library-oauth2 | Google service-account credential library — authenticates against Google IAP for HPIE calls |
| [ ] | LaunchDarkly.ServerSdk | 8.x | Infrastructure | LaunchDarkly 6.2.1 | LaunchDarkly feature-flag .NET SDK — runtime feature toggling for dhp-drug equivalent |
| [ ] | OpenTelemetry .NET + Azure Monitor exporter | 1.x | Observability | Azure Application Insights (Java SDK) | Auto-instruments HttpClient, EF Core, ASP.NET Core, and the resilience handler; exports distributed traces and metrics to Azure App Insights — replaces the classic Application Insights SDK |

---

## Infrastructure

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | Apigee Hybrid | — | Infrastructure | Apigee Hybrid | Same API gateway layer; .NET services call identical `*-apicgw.humana.com` endpoints |
| [ ] | Docker | — | Infrastructure | Docker | Same container platform — no .NET-specific change needed |
| [ ] | GitLab CI | — | Infrastructure | GitLab CI | Same CI/CD pipeline; replace `./gradlew` tasks with `dotnet build` / `dotnet test` |
| [ ] | .NET Aspire | 9.x | Infrastructure | — | Local service orchestration AppHost + service-defaults NuGet — standardizes OpenTelemetry, health checks, and resilience across all nine DHP services; no Java analog |

---

## External APIs

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | Google Maps Geocoding API | — | External API | Google Maps Geocoding API | Same REST API; call via `HttpClient` |
| [ ] | Coveo REST Search v2 | — | External API | Coveo REST Search v2 | Same SaaS search API; call via `HttpClient` |
| [ ] | Vericred / Ideon | — | External API | Vericred / Ideon | Same provider-network SaaS; call via `HttpClient` |
| [ ] | CMS Blue Button | — | External API | CMS Blue Button | Same government API; call via `HttpClient` |
| [ ] | FDB First Databank | — | External API | FDB First Databank | Same drug reference API |
| [ ] | HPIE | — | External API | HPIE | Same Humana Rx backend; secure via `Google.Apis.Auth` service-account credential |
| [ ] | Pharmacy Finder | — | External API | Pharmacy Finder | Same downstream service; secure via OAuth2 client credentials |
| [ ] | DHP Core API | — | External API | DHP Core API | Same internal DHP API; call with a typed `IHttpClientFactory` client |

---

## Build and CI

| | Technology | Version | Category | Java Equivalent | Description |
|---|---|---|---|---|---|
| [ ] | dotnet CLI | 8 | Build | Gradle | Primary build and project management tool — `dotnet build`, `dotnet test`, `dotnet publish` |
| [ ] | MSBuild | 17 | Build | Gradle (underlying engine) | Underlying project build engine driven by `.csproj` files (XML-based, like Gradle scripts) |
| [ ] | Coverlet | 6.x | Build | JaCoCo 0.8.8 | Code-coverage measurement for .NET — integrates with `dotnet test`, enforces minimum thresholds |
| [ ] | SonarQube .NET Analyzer | — | Build | SonarQube Gradle plugin 6.3.1 | Same SonarQube platform; run via `dotnet sonarscanner` instead of Gradle plugin |
| [ ] | Azure Artifacts / NuGet | — | Build | JFrog Artifactory | Package repository for publishing and resolving DHP .NET shared library NuGet packages |
| [ ] | Nullable Reference Types | 12 (C#) | Build | — | Compile-time null-safety via C# nullable annotations — eliminates `NullReferenceException` at the source; no Java analog |
| [ ] | Microsoft.CodeAnalysis.NetAnalyzers | 8 | Build | — | Roslyn static-analysis rules built into the .NET SDK — code-quality and correctness gates in CI; no Java analog |
| [ ] | Microsoft.CodeAnalysis.BannedApiAnalyzers | — | Build | — | Build fails if banned APIs are used — enforce that member identifiers and PHI never appear in log calls; HIPAA control with no Java-mapping origin |

---

## DHP .NET Shared Library Equivalents

| | Library | Category | Java Equivalent | Description |
|---|---|---|---|---|
| [ ] | DHP.Security.Library | DHP Shared Lib | dhp-security-library (2.2.4 – 3.3.2) | Shared JWT bearer / ForgeRock middleware and `SecurityFilterChain` equivalent for ASP.NET Core |
| [ ] | DHP.HealthCheck.Utils | DHP Shared Lib | dhp-healthcheck-utils (0.0.2 – 0.1.7) | Common ASP.NET Core health check registration and response format |
| [ ] | DHP.MultiTenancy.Utils | DHP Shared Lib | dhp-multitenancy-utils (1.0.0 – 1.13.5) | Tenant-context middleware and request routing for multi-tenant ASP.NET Core services |
| [ ] | DHP.Rest.Utils | DHP Shared Lib | dhp-rest-utils / dhp-rest-utils-lite | `IHttpClientFactory` base client helpers — security header propagation and default `HttpClient` config |
| [ ] | DHP.Resilience.Utils | DHP Shared Lib | dhp-resilience-utils 1.0.0 | Shared Polly circuit-breaker and retry policy configuration wrappers |
| [ ] | DHP.Logging.Utils | DHP Shared Lib | dhp-logging-utils (0.0.2 – 1.0.0) | Structured logging setup via Serilog — MDC equivalent using `ILogger` scopes and enrichers |
| [ ] | DHP.Exception.Utils | DHP Shared Lib | dhp-exception-utils (2.3.1 – 2.4.1) | Global exception handler middleware — maps exceptions to standard error responses |
| [ ] | DHP.Validation.Utils | DHP Shared Lib | dhp-validation-utils 3.0.2 | Request validation via FluentValidation — equivalent to custom constraint annotations |
| [ ] | DHP.CoreApi.Utils | DHP Shared Lib | dhp-core-api-utils 1.13.2 | Typed `IHttpClientFactory` client for calling the DHP Core API (member/plan data) |
| [ ] | DHP.Service.Utils | DHP Shared Lib | dhp-service-utils (2.0.0 – 2.0.1) | General-purpose service-layer utilities shared across DHP .NET microservices |
| [ ] | DHP.Filter.Utils | DHP Shared Lib | dhp-filter-utils 2.0.3 | ASP.NET Core middleware for header validation and input sanitization |
| [ ] | DHP.Analytics.Util | DHP Shared Lib | dhp-analytics-util 0.3.0 | Client for async fire-and-forget analytics event publishing |
| [ ] | DHP.Epss.Pfp.Utils | DHP Shared Lib | dhp-epss-pfp-utils 3.0.0 | Typed client for EPSS (Enterprise Provider Search) and PFP (Preferred Provider File) |

---

*Generated 2026-06-17 — .NET equivalent mapping for DHP platform Java Master Tech Stack Checklist*

---

## Short Reference: Java → .NET Mapping

> One row per Java technology from the DHP Master Checklist. Shows the direct .NET equivalent for quick cross-referencing.

| Technology | Version(s) | Category | Description |
|---|---|---|---|
| C# | 12 | Runtime | General-purpose OOP language compiling to .NET IL — equivalent to Java 17 |
| .NET | 8 LTS | Runtime | Cross-platform runtime replacing the JVM; built-in null-safety and async/await replace Kotlin |
| ASP.NET Core | 8 | Framework | Opinionated auto-configuration web host — equivalent to Spring Boot |
| ASP.NET Core (async/await + Minimal APIs) | 8 | Framework | Non-blocking request handling via `async`/`await` and `IHostedService` — equivalent to Spring WebFlux (Netty) |
| ASP.NET Core MVC (Kestrel) | 8 | Framework | Controller-based synchronous HTTP framework backed by Kestrel — equivalent to Spring MVC (Tomcat) |
| Entity Framework Core | 8 | Framework | Repository abstraction and ORM that reduces persistence boilerplate — equivalent to Spring Data JPA |
| Microsoft.AspNetCore.Authentication.JwtBearer | 8 | Security | Validates JWT or opaque Bearer tokens on every inbound HTTP request — equivalent to Spring Security OAuth2 Resource Server 6.5.9 |
| Microsoft.Identity.Web | 3.x | Security | Azure AD / Entra OIDC and JWT integration — equivalent to the Azure AD Spring Security starter |
| System.IdentityModel.Tokens.Jwt | 8 | Security | .NET library for parsing, signing, and verifying JWTs (used by JwtBearer under the hood) — equivalent to Nimbus JOSE JWT 10.0.2 |
| PlainID PDP API (IAuthorizationHandler) | — | Security | Call PlainID's authorization endpoint via `HttpClient` behind ASP.NET Core's native `IAuthorizationHandler` policy pipeline — equivalent to PlainID PBAC |
| Microsoft SQL Server | — | Database | Same relational database; primary store for 7 of 9 services |
| PostgreSQL | — | Database | Same open-source relational database; used by xiam-waa equivalent |
| Dapper | 2.x | Database | Lightweight micro-ORM for complex read queries; EF Core LINQ replaces the jOOQ DSL query-builder need — equivalent to jOOQ 3.17.x |
| EF Core Migrations (FluentMigrator edge-case) | 8 / 5.x | Database | EF Core Migrations is the default schema version control tool; FluentMigrator only for raw-SQL edge cases — equivalent to Liquibase 4.19.1–4.24.0 |
| StackExchange.Redis | 2.x | Cache | In-memory key-value client for token caching and session data — equivalent to Redis/Jedis |
| Microsoft.Extensions.Caching.Memory | 8 | Cache | High-performance in-process local cache — equivalent to Caffeine (used by dhp-hc for FHIR context) |
| Confluent.Kafka | 2.x | Messaging | Distributed event-streaming client; publishes SNP/non-SNP events — equivalent to Apache Kafka kafka-clients |
| IHttpClientFactory + HttpClient | 8 | HTTP Client | Managed `HttpClient` lifecycle; pair with `Microsoft.Extensions.Http.Resilience` for uniform circuit-breaker + retry — equivalent to Project Reactor Netty 1.2.x / AsyncHttpClient 3.0.9 |
| Firely.Fhir.Validation (Firely .NET SDK) | 5.x | API / FHIR | Core HL7/FHIR R4 validation rules and structure definitions — equivalent to HL7 toolchain 6.9.7 |
| Swashbuckle.AspNetCore | 6.x | API Docs | Auto-generates OpenAPI 3 spec and serves embedded Swagger UI — sole OpenAPI tool; NSwag removed as redundant — equivalent to SpringDoc OpenAPI 2.8.9 |
| System.ServiceModel.Http + dotnet-svcutil | 6.x | Integration | MS-supported WCF client; typed proxy generated from WSDL — equivalent to Spring WS (SOAP client) |
| N/A (C# auto-properties) | — | Build | C# has built-in auto-properties, records, and primary constructors — no annotation processor needed; equivalent to Lombok 1.18.28 |
| dotnet CLI / MSBuild | 8 / 17 | Build | Build automation and dependency management — equivalent to Gradle |
| Coverlet | 6.x | Build | .NET code-coverage measurement; enforces minimum branch/line thresholds in CI — equivalent to JaCoCo 0.8.8 |
| SonarQube .NET Scanner (dotnet-sonarscanner) | — | Build | Static analysis and code-quality gate integrated into the dotnet build — equivalent to SonarQube Gradle plugin 6.3.1 |
| OpenTelemetry .NET + Azure Monitor exporter | 1.x | Observability | Auto-instruments HttpClient, EF Core, ASP.NET Core, and the resilience handler; exports to Azure App Insights — replaces classic App Insights SDK |
| .NET Aspire | 9.x | Infrastructure | Local service orchestration + service-defaults (OpenTelemetry, health checks, resilience) across all nine DHP services — no Java analog |
| Nullable refs + BannedApiAnalyzers | — | Build | Compile-time null-safety and PHI-in-logs build gate — HIPAA control with no Java-mapping origin |
