# DHP Platform — Architecture Diagram

> **Confidence levels:**  
> `──►` Confirmed from screenshots · `- -►` Inferred (not yet confirmed from code)  
> Generated 2026-06-08; updated 2026-06-12 — bds-otp fully captured (controllers + service layer); dhp-hc config/ confirmed (6 API paths).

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
        bds_pharmacy["**bds-pharmacy**\nPharmacy Search\nSB 3.5.6 · ForgeRock opaque\nSQL Server · Coveo · Pharmacy Finder"]
        bds_provider["**bds-provider**\nProvider Search & Directory\nSB 3.5.6 · ForgeRock JWT\nSQL Server · Redis · Apigee Hybrid\n13 REST clients"]
        dhp_drug["**dhp-drug**\nDrug / Medication\nJava 17 · ForgeRock opaque\nApigee Hybrid · LaunchDarkly\nFDB · HPIE (Google IAP)"]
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
        Apigee["Apigee Hybrid\nPDS · OTC · OML · PSH\nGeoByZip · MMP+ · MIP"]
        GoogleGeo["Google Geocoding\nmaps.googleapis.com"]
        PharmFinder["Pharmacy Finder\nOAuth2 client-credentials"]
        Coveo["Coveo REST\nSearch v2"]
        FDB["FDB First Databank\ndrug interactions"]
        HPIE["HPIE\nRx via Google IAP"]
        Vericred["Vericred / Ideon\nprovider network SaaS"]
        BluBtn["CMS Blue Button\nMedicare claims"]
        Medicare["Medicare\npresale API"]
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

    %% BFF → Domain  (INFERRED — bds-we controller/service files not yet captured)
    bds_we -.->|"⚠ inferred\n(BFF routing not yet confirmed)"| bds_assessment
    bds_we -.->|inferred| bds_otp
    bds_we -.->|inferred| bds_pharmacy
    bds_we -.->|inferred| bds_provider
    bds_we -.->|inferred| dhp_drug
    bds_we -.->|inferred| dhp_hc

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
    bds_provider -->|PDS · GeoByZip\nMMP+ · MIP · GetPCP| Apigee
    dhp_drug -->|drug interactions| FDB
    dhp_drug -->|prescriptions| HPIE
    dhp_drug -->|OTC · OML · Allergies\nPSH via Apigee| Apigee
    dhp_drug -->|feature flags| LD
    dhp_hc -->|APM telemetry| AzureAI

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
                 │  ⚠ INFERRED — bds-we service/controller files not yet captured
                 │

DOMAIN SERVICES
  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────────┐
  │  bds-assessment  │  │  bds-otp         │  │  bds-pharmacy          │
  │  Health Assess.  │  │  OTP Service     │  │  Pharmacy Search       │
  │  SB 3.5.6        │  │  SB 3.5.6        │  │  SB 3.5.6              │
  │  ForgeRock JWT   │  │  ForgeRock opaque│  │  ForgeRock opaque      │
  │  SQL·Redis·Kafka │  │  SQL·Redis       │  │  SQL·Coveo             │
  └──────────────────┘  └──────────────────┘  └────────────────────────┘

  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────────────┐
  │  bds-provider    │  │  dhp-drug        │  │  dhp-hc                │
  │  Provider Dir.   │  │  Drug / Meds     │  │  FHIR R4 Gateway       │
  │  SB 3.5.6        │  │  Java 17         │  │  Kotlin 2.1.20         │
  │  ForgeRock JWT   │  │  ForgeRock opaque│  │  DHP OAuth Proxy       │
  │  SQL·Redis       │  │  Apigee          │  │  HAPI FHIR 8.8.1       │
  │  Apigee (×4 APIs)│  │  FDB·HPIE·LD     │  │  SQL·Redis             │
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
    bds-provider ──► PDS · GeoByZip · MMP Plus · MIP Service
    dhp-drug     ──► OTC · OML · Allergies/PSH
  DHP Core API           ◄── bds-we · bds-assessment · bds-otp · bds-pharmacy · dhp-drug
  Google Maps Geocoding  ◄── bds-provider · bds-pharmacy
  Vericred / Ideon       ◄── bds-provider
  CMS Blue Button        ◄── bds-provider
  Medicare presale       ◄── bds-provider
  FDB First Databank     ◄── dhp-drug
  HPIE (Google IAP)      ◄── dhp-drug
  LaunchDarkly           ◄── dhp-drug
  Coveo REST Search v2   ◄── bds-pharmacy
  Pharmacy Finder        ◄── bds-pharmacy
  DHP Analytics          ◄── bds-we · bds-otp  (async fire-and-forget)
  CenterWell Patient     ◄── bds-we
  Lite-Login             ◄── bds-otp
  Apache Kafka           ◄── bds-assessment  (SNP / non-SNP events)
  Azure App Insights     ◄── dhp-hc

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

### Gap 1 — bds-we BFF routing (HIGHEST IMPACT)
**Missing:** Which backend services does bds-we actually call?  
**Why it matters:** bds-we is the frontend gateway; without this, all BFF→domain arrows are inferred.  
**Capture these files:**
```
bds-we/src/.../service/          ← ALL service classes (OnboardingService etc.)
bds-we/src/.../controller/       ← any additional controllers beyond the 5 captured
bds-we/src/.../rest/             ← any additional REST clients
bds-we/src/.../config/           ← config classes (WebClientConfig, security config)
```

### Gap 2 — bds-otp API surface — RESOLVED ✓
Controllers and full service implementation captured.
- `OtpControllerV1` `/v1`: `generateUniqueURL`, `validateSessionId`, `validateDob`, `requestOtp`, `validateOtp`
- `SeamlessEnrollmentControllerV1` `/seamless`: `getMemberInfo`, `requestOtpWithType`, `validateOtpWithType`
- ForgeRock call chains: DHP_MFA 2-step (standard) + LiteLogin 3-step (seamless)
- Analytics: 12 funnel/audit events (full table in `analysis/bds-otp/ANALYSIS.md`)
- PII masking on all responses (phone last-4, email `*******`)

### Gap 3 — dhp-hc FHIR endpoints (partially addressed)
**Confirmed (2026-06-12):** `config/` captured — 6 API path groups (`/auth/**`, `/r4/**`, `/fhir/**`, `/external-sources`, `/terms-and-conditions`, `/healthcheck/**`); PII log masking (`MaskingPatternLayoutConfig`); Dynatrace `traceparent`/`tracestate` headers wired in Swagger.  
**Still missing:** FHIR resource providers and FHR REST client — backend call targets unknown.  
**Capture these files:**
```
dhp-hc/src/.../provider/         ← FHIR resource providers (Patient, Coverage, etc.)
dhp-hc/src/.../clients/          ← FhirProxyClient.kt, OAuthClient.kt
dhp-hc/src/.../controller/       ← HCFhirProxyController, HCAuthController
```

### Gap 4 — dhp-drug database config
**Missing:** SQL Server datasource block was not visible in 6 application.yaml screenshots.  
**Why it matters:** bds-drug's data persistence layer is unconfirmed.  
**Capture these files:**
```
dhp-drug/src/main/resources/application-dev.yaml    ← profile-specific yaml
dhp-drug/src/main/java/.../config/                  ← datasource config classes
```

### Gap 5 — bds-provider REST client implementations
**Missing:** Request/response formats and actual call patterns for all 13 REST clients.  
**Capture these files:**
```
bds-provider/src/.../rest/        ← ALL 14 REST client classes
bds-provider/src/.../controller/  ← DhpProviderServiceControllerV5–V9
bds-provider/src/.../config/      ← ALL 17 config classes
```

### Gap 6 — bds-assessment Kafka topology
**Missing:** Are assessment completions published or consumed? What message format?  
**Capture these files:**
```
bds-assessment/src/.../kafka/     ← producer/consumer classes
bds-assessment/src/.../service/   ← service classes that publish events
```

### Gap 7 — dhp-drug REST clients & controllers
**Missing:** API surface (controller routes) and how each of the 8+ upstream providers is called.  
**Capture these files:**
```
dhp-drug/src/main/java/.../rest/        ← FDB, HPIE, MyRx, OTC, OML, PSH clients
dhp-drug/src/main/java/.../controller/  ← MyrxControllerV3-V5, OmlMedicationControllerV3/V5, OTCControllerV4
```

### Gap 8 — bds-pharmacy & bds-assessment controllers
**Missing:** API surface — what endpoints are exposed?  
**Capture these files:**
```
bds-pharmacy/src/.../controller/
bds-assessment/src/.../controller/
```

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
bds-assessment  ──► Apache Kafka  (SNP/non-SNP events)
```

---

*Architecture derived from build.gradle + application.yaml screenshots; enriched with controller/service captures (bds-otp complete, dhp-hc partial).  
Dashed arrows are inferred — capture bds-we service/controller screenshots to confirm BFF routing.*
