# DHP Platform — Architecture Diagram

> **Confidence levels:**  
> `──►` Confirmed from screenshots · `- -►` Inferred (not yet confirmed from code)  
> Generated 2026-06-08; updated 2026-06-15 (Gap 5: bds-provider); updated 2026-06-16 (Gaps 4+7: dhp-drug — 7 downstreams fully mapped; Gap 8: bds-pharmacy controllers — /pharmacy/v6 API surface + care team CRUD confirmed; Gap 3: dhp-hc controllers fully mapped — /auth OAuth2 callback, /r4 + /fhir FHIR proxy, /external-sources, /healthcheck).

---

## Service Map

```mermaid
flowchart TB
    Browser(["🌐 Browser\nplans.humana.com\nqa-validate.humana.com"])

    %% ── BFF / Experience Layer ──────────────────────────────────────
    subgraph BFF["BFF / Experience Layer"]
        direction LR
        bds_we["**bds-we**\nVue.js SPA + BFF\nSpring Boot 3.5.12 · Java 17\nAzure AD inbound · ForgeRock outbound\nSQL Server · jOOQ · Liquibase"]
        xiam_waa["**xiam-waa**\nWAA User Management\nSpring Boot 3.5.14 · Java 17\nForgeRock opaque-token\nPostgreSQL · jOOQ · Redis · PlainID"]
    end

    %% ── Domain Services ─────────────────────────────────────────────
    subgraph Domain["Domain Services (BDS)"]
        direction TB
        bds_assessment["**bds-assessment**\nHealth Assessments\nSB 3.5.6 · ForgeRock JWT\nSQL Server · Redis · Kafka"]
        bds_otp["**bds-otp**\nOTP Service\nSB 3.5.6 · ForgeRock opaque\nSQL Server · Redis"]
        bds_pharmacy["**bds-pharmacy**\nPharmacy Search + Care Team\nSB 3.5.6 · ForgeRock opaque\nSQL Server · Coveo · Pharmacy Finder\n/pharmacy/v6 · care team CRUD"]
        bds_provider["**bds-provider**\nProvider Search & Directory\nSB 3.5.6 · ForgeRock JWT\nSQL Server · Redis · Apigee Hybrid\n13 REST clients"]
        dhp_drug["**dhp-drug**\nDrug / Medication\nJava 17 · ForgeRock opaque\nApigee (OML·OTC·PSH) · LaunchDarkly\nFDB · HPIE (IAP v7 / Apigee v8)\nMyRx · 7 REST clients"]
        dhp_hc["**dhp-hc**\nFHIR R4 Gateway\nKotlin 2.1.20 · SB 3.5.12\nDHP OAuth Proxy · HAPI FHIR 8.8.1\nSQL Server · Redis · Azure AI"]
    end

    %% ── Shared Data Service ─────────────────────────────────────────
    bds_demo["**bds-demo**\nDemographics Service\nSpring Boot 3.5.x · Java 17\nForgeRock JWT\nSQL Server · Redis · SOAP (EAS)"]

    %% ── Identity & Auth ─────────────────────────────────────────────
    subgraph Identity["Identity & Auth"]
        FR["ForgeRock CIAM\nqa-ciam.fr-ig.humana.com\ncompany_realm"]
        AAD["Azure AD / Entra\n(bds-we inbound)"]
        OAuthProxy["DHP OAuth Proxy\n(dhp-hc only)"]
        PlainID["PlainID PBAC\n(xiam-waa only)"]
        FRAdmin["ForgeRock\nSecurity Admin API"]
    end

    %% ── External APIs ───────────────────────────────────────────────
    subgraph External["External APIs"]
        CoreAPI["DHP Core API\nmember identity"]
        Apigee["Apigee Hybrid\nPDS · OTC · OML · PSH\nGeoByZip · MMP+ · GetPCP"]
        MLP["MLP Service\nML provider scoring\nPOST /provider/score"]
        EPSS["EPSS + PFP\nEnterprise Provider Search\nPreferred Provider File"]
        GoogleGeo["Google Geocoding\nmaps.googleapis.com"]
        PharmFinder["Pharmacy Finder\nOAuth2 client-credentials"]
        Coveo["Coveo REST\nSearch v2"]
        FDB["FDB First Databank\ndrug interactions\nx-humana-api-key"]
        HPIE["HPIE\nRx prescriptions + refills\nV7: Google IAP · V8: Apigee"]
        MyRx["MyRx\nRx pricing · savings · formulary\nhttps://{envBase}.humana.com"]
        Vericred["Vericred / Ideon\nprovider network SaaS"]
        BluBtn["CMS Blue Button\nMedicare claims"]
        Medicare["Medicare\npresale API"]
        ExtPayers["External Payer FHIR\nUnited · Aetna · Anthem\nCarePlus (+ test sources)"]
        LiteLogin["Lite-Login\nidentity service"]
        CenterWell["CenterWell\nPatient Search"]
        Analytics["DHP Analytics\nService"]
        Kafka["Apache Kafka\nSNP + non-SNP topics"]
        LD["LaunchDarkly\nfeature flags"]
        AzureAI["Azure App Insights\nAPM / telemetry"]
    end

    %% ── Infrastructure ──────────────────────────────────────────────
    subgraph Infra["Infrastructure"]
        SQLSvr["SQL Server\nbds-demo · bds-we · bds-assessment\nbds-otp · bds-pharmacy\nbds-provider · dhp-hc"]
        PgSQL["PostgreSQL\nxiam-waa only"]
        Redis["Redis / Jedis\nbds-demo · xiam-waa · bds-assessment\nbds-otp · bds-provider · dhp-hc"]
    end

    %% ════════════════ EDGES ════════════════════════════════════════

    %% Client → BFF
    Browser -->|HTTPS| bds_we
    Browser -->|HTTPS| xiam_waa

    %% BFF ↔ Identity
    bds_we -->|inbound JWT| AAD
    bds_we -->|outbound token\ncompany_realm| FR
    bds_we -->|user read| FRAdmin
    xiam_waa -->|opaque-token\nintrospection| FR
    xiam_waa -->|user lifecycle\ncreate·update·revoke| FRAdmin
    xiam_waa -->|child-account\nPBAC policy| PlainID

    %% BFF → External
    bds_we -->|Core API v1 + v3\nmember search| CoreAPI
    bds_we -->|patient search| CenterWell
    bds_we -->|async fire-and-forget| Analytics

    %% BFF → Domain  (CONFIRMED: bds-we does NOT call domain services directly)
    %% bds-we aggregates from Core API, CenterWell, ForgeRock Security Admin only

    %% Domain → Auth
    bds_assessment -->|JWT validation| FR
    bds_otp -->|opaque-token\nintrospection| FR
    bds_pharmacy -->|opaque-token\nintrospection| FR
    bds_provider -->|JWT validation| FR
    dhp_drug -->|opaque-token\nintrospection| FR
    dhp_hc -->|token introspection\nproxied| OAuthProxy

    %% Domain → Demographics (confirmed intra-DHP calls)
    bds_assessment -->|Demographics Config| bds_demo
    bds_pharmacy -->|Demographics| bds_demo
    bds_provider -->|Demographics| bds_demo
    dhp_drug -->|Demographics| bds_demo
    bds_demo -->|JWT validation| FR

    %% Domain → Core API
    bds_assessment --> CoreAPI
    bds_otp --> CoreAPI
    bds_pharmacy --> CoreAPI
    bds_provider --> CoreAPI
    dhp_drug --> CoreAPI

    %% Domain → External services
    bds_assessment -->|SNP + non-SNP events| Kafka
    bds_otp -->|Lite-Login auth| LiteLogin
    bds_otp -->|async analytics| Analytics
    bds_pharmacy -->|OAuth2-CC| PharmFinder
    bds_pharmacy -->|geocoding| GoogleGeo
    bds_pharmacy -->|search| Coveo
    bds_provider -->|geocoding| GoogleGeo
    bds_provider -->|provider network| Vericred
    bds_provider -->|Medicare claims| BluBtn
    bds_provider -->|Medicare presale| Medicare
    bds_provider -->|PDS · GeoByZip\nMMP+ · GetPCP| Apigee
    bds_provider -->|ML scoring| MLP
    bds_provider -->|EPSS + PFP| EPSS
    dhp_drug -->|drug info (NDC)\nx-humana-api-key| FDB
    dhp_drug -->|Rx prescriptions+refills\nV7 IAP · V8 propagated token| HPIE
    dhp_drug -->|OTC · OML · Allergies\nPSH via Apigee Hybrid| Apigee
    dhp_drug -->|pricing · savings\nformulary; CB+retry| MyRx
    dhp_drug -->|feature flags| LD
    dhp_hc -->|APM telemetry| AzureAI
    dhp_hc -->|FHIR proxy\nBlue Button| BluBtn
    dhp_hc -->|FHIR proxy\nper payer| ExtPayers

    %% Infrastructure
    bds_demo --> SQLSvr
    bds_we --> SQLSvr
    Domain --> SQLSvr
    xiam_waa --> PgSQL
    bds_demo --> Redis
    xiam_waa --> Redis
    Domain --> Redis
```

---

## Architecture Overview (Plain Text)

> Same topology as the Mermaid diagram above — no renderer needed. Open in any text editor.  
> `──►` Confirmed · `⚠` Inferred (bds-we BFF routing not yet confirmed from code)

```
DHP PLATFORM — SERVICE TOPOLOGY
════════════════════════════════════════════════════════════════════

CLIENTS
  Browser  ──  plans.humana.com / qa-validate.humana.com
                     │ HTTPS                        │ HTTPS
                     ▼                              ▼

BFF / EXPERIENCE LAYER
  ┌─────────────────────────────────┐  ┌──────────────────────────────┐
  │  bds-we  [BFF]                  │  │  xiam-waa  [WAA Mgmt]        │
  │  Vue.js SPA + BFF               │  │  User Lifecycle / PBAC       │
  │  Spring Boot 3.5.12 · Java 17   │  │  Spring Boot 3.5.14 · Java 17│
  │  Inbound : Azure AD JWT         │  │  Inbound : ForgeRock opaque  │
  │  Outbound: ForgeRock company_realm│ │  PostgreSQL · Redis           │
  │  SQL Server · jOOQ · Liquibase  │  │  PlainID PBAC                │
  └──────────────┬──────────────────┘  └──────────────────────────────┘
                 │
                 │  ✓ CONFIRMED — bds-we does NOT proxy to domain services.
                 │    Aggregates directly: Core API v1/v3, CenterWell, ForgeRock Security Admin.

DOMAIN SERVICES
  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────────┐
  │  bds-assessment  │  │  bds-otp         │  │  bds-pharmacy          │
  │  Health Assess.  │  │  OTP Service     │  │  Pharmacy Search+Team  │
  │  SB 3.5.6        │  │  SB 3.5.6        │  │  SB 3.5.6              │
  │  ForgeRock JWT   │  │  ForgeRock opaque│  │  ForgeRock opaque      │
  │  SQL·Redis·Kafka │  │  SQL·Redis       │  │  SQL·Coveo · /pharm/v6 │
  └──────────────────┘  └──────────────────┘  └────────────────────────┘

  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────────┐
  │  bds-provider    │  │  dhp-drug        │  │  dhp-hc                │
  │  Provider Dir.   │  │  Drug / Meds     │  │  FHIR R4 Gateway       │
  │  SB 3.5.6        │  │  Java 17         │  │  Kotlin 2.1.20         │
  │  ForgeRock JWT   │  │  ForgeRock opaque│  │  DHP OAuth Proxy       │
  │  SQL·Redis       │  │  FDB·HPIE·MyRx   │  │  HAPI FHIR 8.8.1       │
  │  Apigee (×4 APIs)│  │  OML·OTC·PSH·LD  │  │  SQL·Redis             │
  └──────────────────┘  └──────────────────┘  └────────────────────────┘

  bds-assessment · bds-pharmacy · bds-provider · dhp-drug ──► bds-demo

SHARED DATA SERVICE
  ┌───────────────────────────────────────────────────────────────┐
  │  bds-demo  (Demographics Service)                             │
  │  Spring Boot 3.5.x · Java 17 · ForgeRock JWT                  │
  │  SQL Server · Redis · SOAP (EAS Enterprise Address Service)   │
  └───────────────────────────────────────────────────────────────┘

IDENTITY & AUTH
  ForgeRock CIAM  (qa-ciam.fr-ig.humana.com · company_realm)
    JWT tokeninfo    ◄── bds-demo · bds-assessment · bds-provider
    Opaque token     ◄── bds-otp · bds-pharmacy · dhp-drug · xiam-waa
    Security Admin   ◄── bds-we (user read) · xiam-waa (create/update/revoke)
  Azure AD / Entra
    JWT inbound      ◄── bds-we
  DHP OAuth Proxy
    Proxied token    ◄── dhp-hc
  PlainID PBAC       ◄── xiam-waa (child-account policy)

EXTERNAL APIs
  Apigee Hybrid  (*-apicgw.humana.com)
    bds-provider ──► PDS · GeoByZip · MMP Plus · GetPCP
    dhp-drug     ──► OTC · OML · Allergies/PSH
  DHP Core API           ◄── bds-we · bds-assessment · bds-otp · bds-pharmacy · dhp-drug
  Google Maps Geocoding  ◄── bds-provider · bds-pharmacy
  Vericred / Ideon       ◄── bds-provider  (API key `Vericred-Api-Key`; Accept-Version: v7; search + NPI lookup + Medicare plan lookup)
  CMS Blue Button        ◄── bds-provider  (care team info; GET by specialty + date range; propagates caller token)
  Medicare presale       ◄── bds-provider  (IBM API Connect; x-ibm-client-id/secret; getPlanDetails, getPlanIdsPerYear, getApprovedPlans)
  MLP Service            ◄── bds-provider  (Machine Learning Platform; POST /provider/score; bulk provider IDs → MlpScoreDTO list)
  EPSS + PFP             ◄── bds-provider  (Enterprise Provider Search + Preferred Provider File; DHP internal; via dhp-epss-pfp-utils)
  FDB First Databank     ◄── dhp-drug  (GET /v1/fdb/drugs/{ndc}/image-imprint; auth: x-humana-api-key + x-apisecret; health probe NPI 43386014028)
  HPIE (prescriptions)   ◄── dhp-drug  (V7: Google IAP Bearer token via HpieAccessTokenUtil; V8: propagated caller Bearer + Apigee end-client creds; endpoints: /prescriptions + /prescriptions/fills)
  MyRx (Rx pricing)      ◄── dhp-drug  (@CircuitBreaker+@Retry; base URL https://{envBase}.humana.com/myrx/api/; pricing/savings/formulary; dev: qa env, port 40022; toggle IS_APIGEE_HYBRID_MYRX_ENABLED)
  LaunchDarkly           ◄── dhp-drug  (runtime feature flags; SDK key LAUNCH_DARKLY_DHP_BDS_PROJECT_SDK_KEY)
  Coveo REST Search v2   ◄── bds-pharmacy
  Pharmacy Finder        ◄── bds-pharmacy
  DHP Analytics          ◄── bds-we · bds-otp  (async fire-and-forget)
  CenterWell Patient     ◄── bds-we
  Lite-Login             ◄── bds-otp
  Apache Kafka           ◄── bds-assessment  (SNP / non-SNP events)
  Azure App Insights     ◄── dhp-hc
  External Payer FHIR    ◄── dhp-hc  (Blue Button, United, Aetna, Anthem, CarePlus; PKCE auth_code + refresh)

INFRASTRUCTURE
  SQL Server  ◄── bds-demo · bds-we · bds-assessment · bds-otp
                   bds-pharmacy · bds-provider · dhp-hc
  PostgreSQL  ◄── xiam-waa
  Redis       ◄── bds-demo · xiam-waa · bds-assessment · bds-otp
                   bds-provider · dhp-hc
```

---

## Auth Pattern Summary

| Pattern | Services |
|---|---|
| **ForgeRock JWT** (`method: jwttoken`) | bds-demo, bds-assessment, bds-provider |
| **ForgeRock opaque token** (introspection) | bds-otp, bds-pharmacy, dhp-drug |
| **Azure AD JWT** (inbound) + ForgeRock (outbound) | bds-we |
| **ForgeRock opaque token** (introspection) | xiam-waa |
| **DHP OAuth Proxy** (opaque, proxied) | dhp-hc |

> All ForgeRock services target `company_realm` at `qa-ciam.fr-ig.humana.com`.

---

## Shared Backend Relationships

| Service A | Service B | Relationship |
|---|---|---|
| bds-we | xiam-waa | Both call **ForgeRock Security Admin API** — bds-we reads users; xiam-waa manages full lifecycle. Peers over a shared backend, no evidence either calls the other. |
| bds-provider, bds-pharmacy, dhp-drug, bds-assessment | **bds-demo** | All 4 call bds-demo (Demographics Service) as a downstream dependency. |
| bds-provider, dhp-drug | **Apigee Hybrid** | Both route specific downstream calls through the same Apigee Hybrid gateway (`*-apicgw.humana.com`) using per-service Apigee credentials. |
| bds-otp, bds-we | DHP Analytics | Both send async fire-and-forget analytics events to the same Analytics Service. |

---

## Gap Analysis — What to Capture Next

The following gaps limit diagram accuracy. Screenshots are ordered by impact.

### Gap 1 — bds-we BFF routing — RESOLVED ✓
Service layer fully captured (2026-06-12). **Key finding:** bds-we makes zero calls to peer domain services.
- Calls confirmed: Core API v1 (own OAuth2 + encrypted body), Core API v3 (ForgeRock token), CenterWell Patient Search (Azure AD), ForgeRock Security Admin (user lookup), DHP Analytics (async)
- Per-application Core API credentials stored in SQL DB (fetched via `OnboardingRepository`)
- All 6 inferred BFF→domain arrows (bds-otp, bds-assessment, bds-pharmacy, bds-provider, dhp-drug, dhp-hc) have been **removed** from the diagram — not confirmed, and no evidence they exist

### Gap 2 — bds-otp API surface — RESOLVED ✓
Controllers and full service implementation captured.
- `OtpControllerV1` `/v1`: `generateUniqueURL`, `validateSessionId`, `validateDob`, `requestOtp`, `validateOtp`
- `SeamlessEnrollmentControllerV1` `/seamless`: `getMemberInfo`, `requestOtpWithType`, `validateOtpWithType`
- ForgeRock call chains: DHP_MFA 2-step (standard) + LiteLogin 3-step (seamless)
- Analytics: 12 funnel/audit events (full table in `analysis/bds-otp/ANALYSIS.md`)
- PII masking on all responses (phone last-4, email `*******`)

### Gap 3 — dhp-hc FHIR endpoints — FULLY RESOLVED ✓
Clients and providers captured (2026-06-12); all 5 controllers captured (2026-06-16).

**Clients (2026-06-12):**
- **`FhirProxyClient.kt`**: GET + POST to any FHIR URL; Content-Type `application/fhir+json`; Bearer token from `OAuthClient`
- **`OAuthClient.kt`**: 3 grant types — APIM token (DHP platform), authorization_code (with PKCE), refresh_token; 3 auth modes (client_secret_basic / client_secret_post / default)
- **External payer sources**: `FhirExternalSourceInformationProvider.getSources()` — prod: Blue Button, United, Aetna, Anthem, CarePlus; full test set adds Humana, Cigna, 1Up, Centene, Onyx, CNSI, UPMC, RMHP, Sierra, HealthX/Peoples

**Controllers (2026-06-16) — full API surface confirmed:**
- **`HCAuthController`** (`/auth`): POST `/auth/token` (APIM token, unauthenticated); GET `/auth/{externalSource}` (start OAuth2 flow → AES-encrypt state → return redirect URL); POST `/auth/{externalSource}/refresh` (refresh token → new humanaConnectToken); GET `/auth/{externalSource}/callback` (URL-decode + AES-decrypt state → exchange code for token → cache 45 min → redirect with `authorized=true`). All inputs through `StringSanitizer.sanitizeString()`. Analytics via `TelemetryProvider` on every auth step (4 events).
- **`HCFhirProxyController`** (no base path): GET `/external-sources` (cache `connect-external-sources-{env}` 24 h); GET `/r4/{primary}`, `/r4/{primary}/{secondary}`, `/r4/{primary}/{secondary}/{tertiary}` → `FhirProxyManager.getFhirData()` (unvalidated, returns Gson JSON)
- **`HCFhirValidatedProxyController`** (`/fhir`): GET `/fhir/r4/{primary}`, `/fhir/r4/{resource}/{secondaryRoute}`, `/fhir/r4/{resource}/{id}/{tertiaryRoute}` → `FhirProxyManager.getValidatedFhirData()` (HAPI FHIR validation pipeline)
- **`HCStaticController`**: GET `/terms-and-conditions` → classpath PDF via `ResourceProvider` (unauthenticated)
- **`HealthCheckController`** (`/healthcheck`): GET `/healthcheck` + GET `/healthcheck/zoneinfo` via `dhp-healthcheck-utils` shared lib

**Redis cache key scheme confirmed:**
- `connect-client-state-{humanaConnectToken}` — 15 min (URL-encoded clientState param for callback round-trip)
- `connect-client-info-{token}` — 15 min (refresh flow) / 45 min (callback flow) — JSON: externalSource, access/refresh tokens, patient, APIM auth token
- `connect-external-sources-{environment}` — 24 h (external source list; bypass with `refreshCache=true`)
- `connect-client-code-verifier-{state}` — PKCE verifier; deleted immediately after callback use

**`ConnectClientManager`** confirmed as OAuth session orchestrator: generates humanaConnectToken, builds redirect URLs, retrieves refresh tokens, logs consent events, resolves appId for analytics. Session anonymised via `HashHelper.hash(humanaConnectToken)` before telemetry.

### Gap 4 — dhp-drug database config — RESOLVED ✓
`application-dev.yaml` + all 19 `configs/` files captured (2026-06-16).
- **`DrugServiceConfig`**: aggregate `@ConfigurationProperties(prefix="drug-service")` root with 10 typed sub-configs
- **No SQL datasource found** — dhp-drug is stateless; all persistence is in downstream services (OML, Demographics)
- **`WebClientConfig`**: 7 named `WebClient` beans (FDB, OML, MyRx, HPIE, Demographics, OTC, PSH)
- **`SpringAsyncConfig`**: FDB-ASYNC- thread pool; `ContextCopyingDecorator` propagates MDC + RequestAttributes
- **Dev profile**: MyRx env `qa`/port `40022`; HPIE env `dev-3`; demographics 120 s timeouts; PSH 10 s timeouts

### Gap 5 — bds-provider REST client implementations — RESOLVED ✓
Config (18 files), controllers (V5/V7/V8/V9 + HealthCheck), and REST clients (14) captured (2026-06-15).
- **API surface**: 4 versioned controllers — `/provider/v5` (nearby search + care team CRUD + networks), `/provider/v7` (PCP list + update), `/provider/v8` (PCP with EPSS feature flag toggle + network/future), `/provider/v9` (PCP)
- **MipService renamed → MlpService**: now calls `MLP_SERVICE_URL` directly (not Apigee); POST `/provider/score` → `List<MlpScoreDTO>` for ML-based provider scoring
- **Vericred**: primary search backend; `Vericred-Api-Key` header; health-checked (NPI 00001 probe); `/providers/search`, `/providers/{npi}`, `/plans/medadv/{id}`, `/zip_counties`
- **Medicare**: IBM API Connect gateway (`x-ibm-client-id` + `x-ibm-client-secret`); getPlanDetails, getPlanIdsPerYear, getApprovedPlans
- **Blue Button**: care team info by specialty + date range; propagates caller's security headers
- **EPSS + PFP** (via `dhp-epss-pfp-utils`): V8 has live `useEpss` feature flag to switch between EPSS and legacy PCP path; PFP used for `/pcp/network/future`
- **`ProviderDirectorySearchRestClient` screenshots unreadable** — role inferred from exception types in V8 controller

### Gap 6 — bds-assessment Kafka topology — RESOLVED ✓
Controllers, config, Kafka service, and message DTOs captured (2026-06-12).
- **Producer only** (no consumers found): `KafkaService` publishes to SNP or non-SNP topic based on member SNP flag
- **`AssessmentMessage` payload**: `id`, `memberGenKey`, `masterPersonId`, `isSNP` (boolean), `consumer`, `templateId`, `templateName`, `assessmentDate` (LocalDateTime), `List<Survey>`
- **KafkaConfig**: `@ConfigurationProperties(prefix = "kafka.properties")` — retries, batchSize, lingerMs, bufferMemory, acks, saslMechanism, securityProtocol
- **KafkaService enrichment**: calls `DemographicsRestClient` (bds-demo) before publishing — demographic data embedded in message

### Gap 7 — dhp-drug REST clients & controllers — RESOLVED ✓
All 9 REST clients and 3 controller samples captured (2026-06-16).
- **API surface**: `/fdb` (v3/v5 NDC lookup), `/hpie` (v7 IAP / v8 Apigee), `/myrx` (v5–v8 pricing/savings/formulary), `/omi-medication` (v5 full CRUD), `/otc/v5` (allowance + balance), `/psh` (v7 plan details), `/healthcheck`
- **FDB**: `x-humana-api-key` + `x-apisecret`; endpoint `/v1/fdb/drugs/{ndc}/image-imprint`; health probe NPI `43386014028`
- **HPIE**: 4 methods — V7 uses `HpieAccessTokenUtil.buildIapAccessToken`; V8 propagates caller Bearer + end-client creds; health checks both `/prescriptions` + `/prescriptions/fills`
- **OML**: full CRUD on `/medications`; DELETE with URL-encoded params (token, removalReasonCodeId, reasonForRemoval, endDate); health probe genKey `"123"` (too short triggers expected error)
- **OTC**: dual client-key (`clientKey` vs `clientKeyBalanceService`) routed by `"balance"` in endClientName; base URL `/otcallowance/`; V3/V4 subclasses differ only in exception status
- **PSH**: POST `misearch/medicareindividual/presale/v1/search/getplandetails`; Apigee key/secret; health probe planId `"A"` expects `"[]"`
- **MyRx**: `@CircuitBreaker(name="externalServiceMyRx") + @Retry`; base URL `https://{envBase}.humana.com/myrx/api/`; 5 methods (pricing V1/V6/V8, savings, formulary); `handleCallNotPermittedException` fallback

### Gap 8 — bds-pharmacy & bds-assessment controllers — RESOLVED ✓
Both services' controllers captured (bds-pharmacy 2026-06-16; bds-assessment 2026-06-12).

**bds-pharmacy — `PharmacyServiceControllerV6`** (`/pharmacy/v6`):
- **General Pharmacy**: POST `/pharmacies` (search within radius), POST `/pharmaciesAndFacets` (search + facets), POST `/pharmaciesById` (NCPDP→1/NPI→2/PharmacyId→3 qualifier), POST `/pharmacyInfo`
- **Care Team CRUD**: GET `/careteam/pharmacies` (optional networkLookupId+planDate pair — both or neither), POST `/careteam/pharmacy` (add, CREATED), PUT `/careteam/pharmacy` (mark/unmark favorite), DELETE `/careteam/pharmacy` (by NPI or NCPDP builder)
- **Auth**: inbound `x-apikey` header (subscription key) + `memberGenKey` hidden header for care team routes; all inputs through `InputSanitizer.sanitizeObject`
- **Note**: `/pharmacy/v6` is the internal Spring path; `/core-api/v1/pharmacy` is the API-gateway-facing path

**bds-assessment — `AssessmentApiController` / `AssessmentApiControllerV2`**: captured 2026-06-12; exact route paths unclear from screenshots — re-capture needed for v1/v2 path confirmation.

---

## Known Inter-Service Call Map (Confirmed Only)

```
bds-assessment  ──► bds-demo (Demographics Config)
bds-pharmacy    ──► bds-demo (Demographics)
bds-provider    ──► bds-demo (Demographics)
dhp-drug        ──► bds-demo (Demographics)

bds-we          ──► ForgeRock Security Admin API  (user read)
xiam-waa        ──► ForgeRock Security Admin API  (user lifecycle)

All 6 domain services ──► ForgeRock CIAM  (auth)
bds-we          ──► Azure AD  (inbound auth)
dhp-hc          ──► DHP OAuth Proxy  (auth)
bds-otp         ──► ForgeRock DHP_MFA tree  (standard: 2-step getAuthId → requestOtp)
bds-otp         ──► ForgeRock LiteLogin tree  (seamless: 3-step getAuthId → requestOtp(type) → requestNotToResendOtp)
bds-otp         ──► LiteLogin  (SMS path: fetchSessionCookiesFromLiteLogin post-validate)

bds-otp, bds-we ──► DHP Analytics Service  (async; bds-otp fires 12 funnel/audit events)
bds-assessment  ──► Apache Kafka  (SNP/non-SNP events; AssessmentMessage payload — memberGenKey, masterPersonId, isSNP, consumer, templateId, assessmentDate, List<Survey>; KafkaService calls bds-demo first to enrich message)
dhp-hc          ──► DHP OAuth Proxy  (opaque token introspection; proxied from Spring Security Resource Server)
dhp-hc          ──► Azure App Insights  (TelemetryProvider; 4 analytics events: "User selected external data source", "Client refreshed humana connect token", "User consent received", "External access token retrieved")
dhp-hc          ──► Blue Button (CMS)  (FHIR proxy via HCFhirProxyController r4/{primary}; OAuth2 authorization_code + PKCE via HCAuthController; token exchange + 45 min Redis cache)
dhp-hc          ──► United · Aetna · Anthem · CarePlus  (same FHIR proxy + OAuth2 flow; payer selected by {externalSource} path var; env-gated: prod only for CarePlus; non-prod adds Cigna, 1Up, Centene, Onyx, CNSI, UPMC)
dhp-hc          ──► DHP APIM Auth  (POST /auth/token → OAuthClient.getApimToken(); Ocp-Apim-Subscription-Key; unauthenticated debug endpoint)

bds-provider    ──► Vericred  (primary provider search; API key Vericred-Api-Key; Accept-Version: v7; search + NPI + Medicare plan network)
bds-provider    ──► CMS Blue Button  (care team info; GET specialty+date; propagates caller token)
bds-provider    ──► Medicare (IBM API Connect)  (x-ibm-client-id/secret; plan details, plan IDs per year, approved plans)
bds-provider    ──► Google Maps Geocoding  (maps.googleapis.com; DHP_PROVIDER_SVC_GOOGLE_API_KEY)
bds-provider    ──► Apigee Hybrid  (PDS / GeoByZip / MMP Plus / GetPCP — each with per-service Apigee xapi key/subdomain)
bds-provider    ──► MLP Service  (Machine Learning Platform; POST /provider/score; bulk scoring → MlpScoreDTO)
bds-provider    ──► EPSS (Enterprise Provider Search Service)  (v2004; DHP internal; EPSS_CONFIG_HOSTNAME; V8 feature-flag gated)
bds-provider    ──► PFP (Preferred Provider File) Shared Service  (DHP internal; PFP_CONFIG_HOSTNAME; port 48022; customerId 107)
bds-provider    ──► bds-demo  (DemographicsRestClient — member demographics enrichment)

dhp-drug        ──► FDB First Databank  (GET /v1/fdb/drugs/{ndc}/image-imprint; x-humana-api-key + x-apisecret; @Retry externalServiceFDB; health probe NPI 43386014028)
dhp-drug        ──► HPIE  (V7: GET prescriptions + refills via Google IAP — HpieAccessTokenUtil.buildIapAccessToken(serviceAccountJson, iapClientId); V8: same endpoints via Apigee + propagated caller Bearer; @Retry externalServiceHPIE)
dhp-drug        ──► OML (Order Medication List)  (full CRUD on https://{apigeeHostname}/medications; GET all/active/inactive, POST create, PUT update, DELETE with URL-encoded token+removalReasonCodeId+reasonForRemoval+endDate; auth: x-oml-client-id + x-oml-client-secret + Apigee xapikey/secret; @Retry externalServiceOML)
dhp-drug        ──► OTC  (POST /otcallowance/{GET_ALLOWANCE_SERVICE_RESOURCE} and /{GET_BALANCE_SERVICE_RESOURCE}; dual client-key: clientKey for allowance, clientKeyBalanceService for balance, routed by "balance" substring in endClientName; @Retry externalServiceOTC)
dhp-drug        ──► PSH  (POST https://{PSH_CONFIG_HOSTNAME}/misearch/medicareindividual/presale/v1/search/getplandetails; Apigee key/secret from psh-config; propagateSecurityHeaders:false; @Retry externalServicePSH)
dhp-drug        ──► MyRx  (@CircuitBreaker(name="externalServiceMyRx") + @Retry on all 5 methods; base URL https://{envBase}.humana.com/myrx/api/; pricing V1/V6/V8, savings, formulary; handleCallNotPermittedException fallback)
dhp-drug        ──► bds-demo  (ICareplusIdTranslatorImpl calls DemographicsRestClient.getMemberSearchInfo(careplusId) to resolve CareplusId → memberGenKey + platform for multi-tenant routing)
```

---

*Architecture enriched with controller/service captures: bds-otp complete, bds-we complete, dhp-hc fully complete (clients+providers+all 5 controllers — Gap 3 fully resolved 2026-06-16), bds-assessment controllers+Kafka complete, bds-provider config+controllers+REST clients complete (Gap 5), dhp-drug configs+REST clients+controllers complete (Gaps 4+7), bds-pharmacy controllers complete (Gap 8 — /pharmacy/v6 API surface + care team CRUD confirmed).  
bds-we confirmed NOT to proxy to domain services — inferred arrows removed. dhp-hc: full API surface confirmed (/auth OAuth2 4 endpoints, /r4 + /fhir FHIR proxy 6+3 routes, /external-sources, /healthcheck); ConnectClientManager confirmed as OAuth session orchestrator; Redis cache key scheme confirmed (4 patterns); 4 Azure App Insights analytics events confirmed. MipService renamed to MlpService (Machine Learning Platform). dhp-drug confirmed stateless (no SQL); 7 downstreams fully mapped. Remaining open: Goal 2 (build/run locally).*
