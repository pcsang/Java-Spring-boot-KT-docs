# DHP Platform — Senior Architecture Review

*Scope: ARCHITECTURE.md + 7 service ANALYSIS.md files (dhp-hc, bds-otp, bds-provider, bds-we, bds-demo, bds-assessment, xiam-waa). bds-pharmacy and dhp-drug are covered only at the topology level in ARCHITECTURE.md.*

*Generated: 2026-06-16 by Claude Opus SME review.*

---

## 1. Architecture Review — Missing Corner Cases & Edge Cases

### 1.1 Security edge cases

**dhp-hc — AES OAuth state encryption with no integrity/anti-replay binding.**
`HCAuthController` AES-encrypts the OAuth `state` parameter (`secret.state-key` / `state-iv`) and round-trips it through the payer and back at `/auth/{externalSource}/callback`. Two concerns:
- The doc describes a fixed `state-iv` property. A **static IV with a block cipher is a real cryptographic defect** — identical plaintext states encrypt identically, leaking structure and enabling cut-and-paste. The IV must be random per encryption and prepended to the ciphertext.
- There is no mention of the state being **bound to the authenticated session or to the `humanaConnectToken`** via a MAC. AES-CBC without an HMAC is malleable; an attacker who can influence `state` could attempt a login-CSRF / authorization-code-injection against the callback. This is the canonical OAuth `state` threat and the mitigation (per-session nonce + integrity) is not visible.

**dhp-hc — PKCE is Medicare-only by design.**
`ConnectClientManager.buildConnectClientUrl()` adds `code_challenge` only for the `"medicare"` source; United/Aetna/Anthem/CarePlus use plain `authorization_code`. For confidential clients with a server-side secret this is defensible, but it means the platform's strongest defense against code interception is applied to exactly one payer. If any non-Medicare payer's redirect handling is weak, there's no PKCE backstop. At minimum this should be a per-source capability flag, not a hardcoded `when("medicare")` branch.

**dhp-hc — APIM-token equality check as the FHIR authorization gate.**
`FhirProxyManager.getFhirData()` asserts `apimToken == cachedClient["apimAuthorizationToken"]` (string equality) to ensure "only the originating client can fetch data." This is a **bearer-secret comparison that should be constant-time**; a naive `==`/`.equals()` is timing-attackable in principle. More importantly, it's an *identity* check, not an *authorization* check — it confirms "same token as session creation" but does not re-validate the token's expiry/scope at fetch time. A token revoked mid-session still matches the cached string.

**dhp-hc — `appId` trusted from a non-standard Azure AD claim.**
`getAppId()` splits the JWT, base64-decodes the payload, and reads the `appid` claim *without signature verification visible in the manager*. The resource-server filter presumably validates the token upstream, but parsing claims a second time by hand (no `exp`/`nbf` recheck, no signature) is fragile and a classic JWT-confusion footgun. Analytics/consent attribution keys off this value — if it's spoofable, consent records attach to the wrong client.

**bds-otp — OTP lockout is modular, which leaves a permanent retry window.**
`validateOtpRequestCount()` locks when `otpRequestCount % MAXIMUM_OTP_REQUEST == 0` and **resets the count to 0**. Because it's modular rather than monotonic, the session unlocks itself every N requests — an attacker gets N attempts, a lock, then N more. A true brute-force control needs a monotonic counter with backoff or a hard cap. Same shape on `DOB_RETRY`. For an MFA service guarding Medicare enrollment, this is the single highest-severity finding in the OTP service.

**bds-otp — pre-request re-auth on retry can mask ForgeRock-side throttling.**
`getAuthIdForValidateOtp()` fetches a fresh `authId` whenever `getOtpRetryCount() > 0`. This prevents stale-authId failures but also **resets ForgeRock's own attempt state on every retry**, potentially defeating the IdP's native lockout. The app-side lock (above) is then the *only* brute-force control, and it's the weak modular one.

**xiam-waa — opaque-token introspection on every call, no introspection-cache strategy described.**
Introspection is a network round-trip to ForgeRock per request. The analysis shows Redis is used for child-account caching but does not show introspection-result caching. Under load this is both a latency tax and an **availability coupling**: ForgeRock introspection-endpoint slowness stalls all user-management traffic.

**Platform-wide — token-expiry races.**
Three services cache tokens with TTLs that are independent of the token's actual `exp`:
- `bds-we` `ForgeRockService` caches with a **hardcoded 600s TTL** (`TOKEN_TTL_SECONDS`), not the token's real lifetime.
- `bds-otp` caches access tokens in Redis under `OTP_REDIS_CACHE_ACCESS_TOKEN_TTL`.
- `dhp-hc` caches `connect-client-info` for 15/45 min.

None of the analyses show **proactive refresh-before-expiry or 401-driven cache invalidation**. The standard failure is the "expiry cliff": token expires server-side before the cache TTL, every consumer fails until the cache entry ages out.

### 1.2 Data consistency gaps

**bds-demo — `@Cacheable` + manual `RedisTemplate` with no documented invalidation on writes.**
bds-demo runs Spring Cache (`@Cacheable` on member search, demographics, billing, eligibility) *and* a direct `RedisTemplate`, with per-cache TTLs. There is **no `@CacheEvict` visible** and writes (e.g., `COPService` attribute CRUD) go through JPA. If demographic data changes upstream (Core API) or via COP attributes, cached member/demographic entries remain stale until TTL. For a service that *every* domain service depends on, stale demographics propagate everywhere — including into the **Kafka `AssessmentMessage`** (bds-assessment enriches from bds-demo before publishing) and into PCP/pharmacy network resolution.

**bds-assessment — Kafka producer with `acks=all` but no transactional/outbox guarantee.**
`KafkaService` writes to SNP/non-SNP topics with `acks=all`, `retries=10000`. The DB write (`AnswerRepository`) and the Kafka publish are **two separate operations with no outbox or transaction bridge**. Failure modes:
- DB commit succeeds, Kafka publish fails after retries → assessment persisted, no downstream event (silent data divergence for SNP care management).
- Kafka publish succeeds, the enriching bds-demo call returned stale data → event carries wrong demographics.
At-least-once delivery with `retries=10000` also means **duplicate events on producer retry**; unless consumers are idempotent, SNP workflows can double-fire.

**xiam-waa — audit row and ForgeRock mutation are not atomic.**
`UserRepository.insertAuditUser()` writes JSONB old/new values on create/update/revoke, but the **system of record is ForgeRock Security Admin**, while the audit row is in PostgreSQL. If the ForgeRock call succeeds and the audit insert fails (or vice-versa), the compliance trail diverges from reality. For a user-lifecycle service this is a HIPAA audit-integrity concern.

**bds-we — per-application Core API credentials read from SQL on the hot path.**
`DhpWebemulationExpService` fetches `CoreApiClientCredential` from SQL via `OnboardingRepository` per call, then acquires a `client_credentials` token **per call with no cache**. That's a DB read + token mint on every v1 member search — a latency and load hazard.

### 1.3 Operational blind spots

**Inconsistent resilience posture across services.**
- **dhp-drug** and **bds-provider** have real circuit breakers (COUNT_BASED CB with fallbacks).
- **dhp-hc** — the FHIR proxy to external payers shows **no circuit breaker and no retry policy**. `FhirProxyManager.getFhirData()` does a **synchronous paginated loop** (`_count=50`, looping `2..quotient`) against an external payer. A slow payer means a long-held thread per page with no breaker to shed load. Under concurrent users this leads to **thread-pool exhaustion / retry storm** against a degraded payer.
- Several services have retries *without* a paired circuit breaker (bds-otp's `externalServiceForgeRockApi`), which is the retry-storm recipe when ForgeRock is down.

**Health-check depth is shallow and sometimes misleading.**
- bds-demo's `SecAdminApiRestClient.checkHealth()` treats **200, 404, *and* 401 as healthy**. A misconfigured credential / expired service account **reports green** while every real call 401s.
- bds-otp **disables the Redis health indicator** (`health.redis.enabled: false`) "to avoid startup failures." Redis is load-bearing for token caching; a green health check while Redis is down means the orchestrator won't restart/repair.
- dhp-hc's health check calls `getFhirSources()` which fans out to **every external payer's `/metadata`**. One flaky payer can turn the service's own health red and trigger needless restarts.

**Multi-region failover is described only for xiam-waa.**
xiam-waa documents dual-region AKS (eastus2 + centralus per env). No other service's analysis mentions region topology. If Redis is single-region and a service fails over to the other region, OAuth session state (dhp-hc `connect-client-*` keys, otp `access-token`) is lost — users mid-OAuth-flow or mid-OTP get dropped.

### 1.4 FHIR-specific edge cases (dhp-hc)

**Pagination loop assumes a stable, correct `total`.**
`FhirProxyManager` computes `quotient = total / 50` and loops. FHIR `Bundle.total` is **optional and frequently inaccurate or absent** on real payer servers. If `total` is null/zero/wrong, the loop either under-fetches (silent data loss) or mis-iterates. The robust pattern is to **follow `Bundle.link[rel=next]` until absent**, not to compute page count from `total`. This is a correctness bug waiting for a non-conforming payer.

**Link rewriting via `LinkSanitizer` is brittle against URL variation.**
Rewriting external payer `next`/`self` links to internal `BASE_URL` by string substitution breaks if a payer returns absolute vs relative URLs, different host casing, or opaque continuation tokens embedded in the path. A malformed rewrite produces pagination links the client can't follow → truncated results.

**No `OperationOutcome` / partial-failure semantics described.**
When `getValidatedFhirData()` drops invalid entries and fires a `"Validation Errors"` analytics event, the **caller is not told resources were dropped** (no FHIR `OperationOutcome` in the response). A clinician/consumer app silently sees fewer resources with no indication of why. *Silent* filtering of health records is worse than a visible error.

**External-source registry is environment-gated by string compare.**
`FhirExternalSourceInformationProvider` decides payer availability via `CONNECT_ENVIRONMENT` (`"non-prod"` = not prod and not preprod). A misset env var silently exposes test payers in a prod-like environment or hides CarePlus in prod.

### 1.5 Compliance / HIPAA gaps

**PII/PHI log masking is per-service and inconsistent.**
- dhp-hc has `MaskingPatternLayoutConfig` (regex, opt-in via `addMaskPattern()`). Masking only applies to patterns callers explicitly register — a developer who logs a FHIR bundle without registering a pattern leaks PHI.
- `dhp-hc` runs **root package logging at DEBUG** and `server.error.include-message: always`. DEBUG on a FHIR proxy is a **PHI-in-logs risk**; `include-message: always` can echo sensitive inputs in error bodies.
- For a HIPAA platform, masking should be a shared, default-on log filter, not per-service regex.

**Audit-trail completeness is uneven.**
- xiam-waa has a real `user_audit` table (JSONB old/new, actor id/name). But the audit write is **non-atomic** with the ForgeRock mutation — gaps possible exactly when something fails.
- **dhp-hc consent logging** (`logConnectConsent`/`logConsents`) notes "logs error if consent ID null" — a **consent record can silently fail to persist** while the OAuth flow still completes and data flows.
- No service describes an **access audit** for PHI reads. Analytics events exist (dhp-hc "External FHIR data retrieved") but are fire-and-forget to App Insights — **analytics ≠ audit**.

**Session-token storage in Redis without documented value-level encryption.**
dhp-hc stores access/refresh tokens for external payers in `connect-client-info-{token}` as JSON in Redis (TLS in transit). Refresh tokens for other payers' patient data sit in a cache with only TTL protection — if Redis is compromised, long-lived payer refresh tokens leak. bds-provider/bds-demo AES-encrypt demographic fields; dhp-hc should do the same for payer tokens.

**`allowCredentials = true` with broad CORS.**
dhp-hc `AppConfig.corsFilter()` reads origins from `CORS_DOMAINS` but uses **wildcard headers and methods with `allowCredentials=true`**. If `CORS_DOMAINS` is ever set permissively, this is a credentialed-CORS hole.

---

## 2. Most Valuable Capabilities in the Healthcare Domain

Ranked by industry value.

### 1. FHIR R4 federation across external payers (CMS interoperability) — dhp-hc

*Problem:* CMS Interoperability & Patient Access requires payers to let members pull their clinical/claims data from *other* payers. This is the regulatory centerpiece of modern payer IT.

*Real difficulty:* Every payer's FHIR server is subtly non-conforming — inconsistent `Bundle.total`, different pagination link semantics, divergent OAuth quirks (basic vs post vs PKCE), capability-statement variance, and unpredictable latency/outages. The hard part is **defensive normalization and resilience against N heterogeneous, untrusted, flaky upstreams** while preserving clinical fidelity.

*How well done:* The structure is strong — env-aware source registry, HAPI 8.8.1 validation pipeline, 3-mode OAuth, concurrent metadata fetch via coroutines, link rewriting. But the **resilience and pagination correctness gaps** mean it's well-architected for the happy path and under-hardened for real-world payer chaos. This is the platform's crown jewel and its biggest risk surface simultaneously.

### 2. Consent-gated, PKCE-secured OAuth for Medicare data sharing — dhp-hc

*Problem:* Members must explicitly consent before their Medicare (Blue Button 2.0) data is shared with a third party, and that consent must be recorded.

*Real difficulty:* Correctly binding a consent decision to an OAuth authorization-code exchange, persisting it durably, and anonymizing telemetry — all while resisting CSRF/code-injection on the callback.

*How well done:* PKCE for Medicare, AES state, `HashHelper.hash()` anonymization of the session before telemetry, and explicit consent logging show genuine domain maturity. Undercut by the **static-IV/no-MAC state** and **non-durable consent persistence**. Good instincts, incomplete execution.

### 3. Multi-factor authentication orchestration over ForgeRock auth trees — bds-otp

*Problem:* Step-up MFA for member enrollment/login (SMS/email OTP), including a "seamless" lite-login path.

*Real difficulty:* ForgeRock authentication trees are **stateful, multi-callback, and easy to desynchronize** — you're driving a remote state machine (`getAuthId` → `requestOtp` → callback parsing → success-indicator detection) across retries while keeping your own session state, lockout counters, and cookie issuance consistent.

*How well done:* The 2-step (DHP_MFA) and 3-step (LiteLogin) chains, `TextOutputCallback` success detection, and IPlanet cookie issuance (`Secure/HttpOnly/SameSite=None/.humana.com`) are solid and clearly battle-tested. The **modular lockout** and **retry-driven authId reset** are real brute-force weaknesses.

### 4. Provider network search with EPSS feature-flagged rollout — bds-provider

*Problem:* "Find a doctor in my network" — accurate, fast, network-aware provider directory search, with ML-assisted ranking.

*Real difficulty:* Provider data is fragmented across sources (Vericred/Ideon, PDS, Blue Button, Medicare, MMP+, EPSS/PFP, MLP scoring). The difficulty is **fanning out to 14 heterogeneous backends, ranking results, and surviving partial failures** — plus migrating the PCP path from legacy to EPSS in production without redeploy.

*How well done:* This is the **best-engineered service for resilience** — COUNT_BASED circuit breaker on PDS, 5 named retries, per-backend timeouts, reactive WebFlux fan-out, and a live `useEpss` flag in V8 for zero-downtime cutover.

### 5. Tenant-aware, route-gated shared demographics service — bds-demo

*Problem:* One member-data service serving many internal consumers (assessment, pharmacy, provider, drug), each a "tenant" with different downstream credential sets and different permitted data routes.

*Real difficulty:* **Per-tenant authorization at the field/route level** (`routes` ACL), credential resolution per downstream, and PHI field encryption — all threaded through filters without business code touching it.

*How well done:* Very well. The `MultiTenancyUtil` + `CredentialsFilter` + `BaseRestClient.preMakeRequest()` chain, the `routes`-gated `CoreService.callToEndpointAccessible()`, SSN/DOB AES encryption, and header-leak prevention are genuinely strong. The weak spot is **cache invalidation** — the authorization model is excellent but the freshness model is TTL-only.

### 6. Event-driven SNP care-management triggering — bds-assessment

*Problem:* When a member completes a health assessment, downstream care-management (especially for SNP members) must be triggered.

*Real difficulty:* Reliably emitting a business event that *cannot be lost* — a missed SNP assessment event = a missed care intervention = clinical + regulatory consequence.

*How well done:* Functionally present (SNP-routed topics, `acks=all`, demographic enrichment), but the **no-outbox dual-write** undermines the "cannot be lost" requirement. This is the capability with the largest gap between business criticality and delivery guarantee.

### 7. BFF aggregation with payload encryption and role-driven UI routing — bds-we

*Problem:* A web experience layer that aggregates member/patient data and serves a Vue SPA with role-gated navigation.

*Real difficulty:* Spanning **two identity realms (Azure AD inbound, ForgeRock outbound)** in one request, encrypting Core API request bodies, and serving role-filtered routes from the DB without leaking one realm's tokens into the other's calls.

*How well done:* Clean. Dual-realm handling, `EncryptDecrypt` on Core API v1 bodies, role-gated `OnboardingService.getRoutes()`, MDC-propagating async analytics, and confirmed "BFF does not call domain services" boundary. Weak spots: hardcoded token TTL and per-call uncached token mint.

---

## 3. Generic Solution Blueprint — Reusable DHP for any mid/large health insurer

### Core modules

| # | Module | Pattern | Key design decisions |
|---|---|---|---|
| 1 | **Identity Broker** | Identity Broker / Token Mediator | Abstract the IdP behind one interface so JWT-validation, opaque-token-introspection, and proxied-introspection are *deployment config*, not code. One inbound contract, adapters behind it. Introspection results cached with revocation-aware short TTL + proactive refresh. |
| 2 | **API Gateway / Edge** | API Gateway + per-tenant subscription keys | Centralize auth, rate-limiting, request sanitization, and **default-on PHI log redaction** (lift bds-demo's `SecurityHeaderFilter` + InputSanitizer to the edge). Gateway owns CORS allow-lists — no service sets `allowCredentials=true` with wildcards. |
| 3 | **FHIR Federation Proxy** | FHIR Facade + Anti-Corruption Layer | Proxy + normalize N external payer FHIR servers. **Link-following pagination (never `total`-computed)**; circuit breaker + bulkhead **per payer**; `OperationOutcome` on partial/validation failure; capability-statement caching; payer registry as data with a config guardrail (no test payers in prod). |
| 4 | **Consent & Authorization Ledger** | Append-only audit ledger | Durable, **tamper-evident** consent + PHI-access log, written **transactionally with the action it authorizes**. Analytics is a separate stream and never the system of record. |
| 5 | **MFA / Step-Up Orchestrator** | Saga over IdP auth-trees | **Monotonic lockout with backoff** (not modular); align app-side and IdP-side throttling; OTP delivery channel (SMS/email) pluggable. |
| 6 | **Shared Member-Data Service** | Tenant-aware data hub + route-level PBAC | Keep the `routes` per-tenant ACL and field-level encryption. **Add explicit cache invalidation** (event-driven evict on upstream change, not TTL-only); publish a "member-changed" event others subscribe to. |
| 7 | **Provider & Pharmacy Directory** | Resilient fan-out aggregator | bds-provider is the template (CB + retries + per-backend timeouts + feature-flagged backend migration). **Feature-flag every backend cutover** (`useEpss` pattern) as a platform standard. |
| 8 | **Domain Event Backbone** | Transactional Outbox → Kafka | **Outbox table drained to Kafka** for at-least-once without dual-write loss; idempotency keys on every event; SNP-style routing as a header, not a topic-selection branch in app code; consumer idempotency mandated. |
| 9 | **Experience BFF(s)** | Backend-for-Frontend per channel | BFFs aggregate edge services and **never call peer domain services directly** (DHP already enforces this — keep it). Per-app credentials from a secret store, not SQL on the hot path. |
| 10 | **Config & Secrets Plane** | Externalized config + vault | All secrets in vault, all behavioral switches as flags, and **typed config guardrails** so a wrong env var can't silently expose test payers or flip security modes. |

### Key architectural decisions (with trade-offs)

**1. FHIR-facade over FHIR-native.**
DHP chose facade (proxy + validate + normalize external sources) rather than persisting a native FHIR store. *Trade-off:* facade avoids a massive clinical-data store and stays a thin interop layer (right for a payer aggregating others' data), but pushes all correctness/resilience burden onto the proxy. **Keep facade** for interop; add a read-model only if internal analytics demand it.

**2. Per-service cache vs. shared Redis.**
DHP shares Redis across 6 services with **independent, uncoordinated key schemes and TTL-only invalidation**. *Trade-off:* shared infra is cheaper but creates cross-service coherence and failover blind spots. Generic recommendation: **per-domain logical cache + event-driven invalidation**, and treat session caches (OAuth/OTP state) as replicated/region-aware.

**3. Event-driven vs. synchronous for clinical events.**
DHP went event-driven for assessments (good) but **without delivery guarantees** (bad). *Trade-off:* synchronous is simpler and consistent but couples availability; event-driven decouples but risks loss without an outbox. Generic recommendation: **event-driven with transactional outbox + idempotent consumers**.

**4. One inbound auth contract vs. three.**
DHP's three auth styles (JWT / opaque-introspect / proxy-introspect) are a maintenance and reasoning tax. *Trade-off:* heterogeneity may reflect org history; consolidating costs migration. Generic recommendation: **one edge contract, adapters behind it** — the Identity Broker absorbs the variance.

**5. Resilience as a platform default, not a per-service choice.**
Today dhp-drug/bds-provider have breakers; dhp-hc (the riskiest) does not. *Trade-off:* mandating CB/bulkhead everywhere adds config overhead. Generic recommendation: **CB + retry + bulkhead are non-optional for every external call**, provided by a shared `dhp-resilience-utils` that's wired by default, not opt-in.

### What this codebase does well (keep it)

- **bds-demo's tenant model**: subscription-key tenancy, route-level ACL, post-chain header-leak prevention, field-level SSN/DOB encryption. Make it the platform standard.
- **bds-provider's resilience**: COUNT_BASED CB + named retries with `retry-disabled` first-attempt semantics + per-backend timeouts. The reference implementation.
- **The `useEpss` live feature flag** for backend migration (zero-downtime cutover). Adopt platform-wide.
- **Pervasive input sanitization**: every service round-trips inputs through OWASP encoder / `Jsoup Safelist.none()` / `StringSanitizer` before business logic. xiam-waa's recursive `Sanitizer<T>` and `@AllowedFields`/`@AllowedValues` allow-list validation are exemplary.
- **bds-demo's `SecurityHeaderFilter`** (strict CSP, HSTS 2y, frame-deny, cleared `Server`/`X-Powered-By`). Promote to the edge.
- **dhp-hc's session anonymization** (`HashHelper.hash(token)` before telemetry) and **W3C trace-context propagation with MDC copying** across async boundaries (bds-we's `ContextCopyingDecorator`).
- **The BFF boundary discipline**: bds-we provably does not call peer domain services.
- **Deliberate CVE-pinning** (dhp-hc pins Jackson/Netty/commons-lang3 with documented rationale).

### What to change for a generic platform (Humana-specific assumptions to replace)

- **ForgeRock `company_realm` hardcoded** in token-info URLs across nearly every service → replace with **Identity-Broker-injected issuer/realm**.
- **`.humana.com` cookie domain** hardcoded in bds-otp's IPlanet cookie → tenant/brand-configurable cookie domain.
- **Humana-specific external systems** baked into clients (Core API, CenterWell, Lite-Login, MyRx, HPIE, FDB, EPSS/PFP, Coveo, Vericred/Ideon, DHP OAuth Proxy) → abstract behind **capability interfaces** (`MemberDirectory`, `PrescriptionService`, `DrugInfoService`, `ProviderNetworkService`).
- **Azure-specific assumptions**: Azure AD `appid` claim parsing, App Insights telemetry, AKS hostnames → abstract identity-claim extraction and telemetry behind interfaces.
- **Apigee Hybrid + IBM API Connect + DHP APIM** as concrete gateways with bespoke header schemes (`x-ibm-client-id`, `Ocp-Apim-Subscription-Key`, `xapikey/xapisecret`) → one **gateway-credential abstraction**.
- **SNP vs non-SNP topic selection in app code** → generalize to plan-attribute-driven routing metadata.
- **The DHP OAuth Proxy** (dhp-hc's bespoke introspection indirection) → fold into the generic Identity Broker.

---

## 4. Recommended Next Investigative Steps

**1. dhp-hc — `FhirProxyClient` + any Resilience4j config around payer calls.**
*(Highest — security + data-flow + correctness.)* Determines three findings: `total`-based pagination correctness bug, absence of a circuit breaker on synchronous payer fan-out, and whether silent FHIR-record truncation can occur. Also capture the AES `state` crypto helper (static-IV question).

**2. xiam-waa & dhp-hc — transaction boundaries between system-of-record mutation and audit/consent write.**
*(Compliance-critical.)* Read `UserUpdateService`/`UserService` around `insertAuditUser` and dhp-hc's `ConsentService`/`ClientConsentService`. Determines whether the HIPAA audit/consent trail can diverge from reality on partial failure.

**3. bds-otp — lockout/counter logic in `OtpServiceImpl` precisely.**
*(Security-critical.)* Confirm whether the modular lockout and retry-driven authId reset are as exploitable as they read. This is the brute-force surface on Medicare enrollment MFA.

**4. bds-demo — any `@CacheEvict` / cache-invalidation on writes, and whether a "member-changed" signal exists.**
*(Data-consistency, platform-wide blast radius.)* bds-demo feeds every domain service and the assessment Kafka payload; confirming whether stale demographics can propagate is high-leverage because the impact is multi-service.

**5. bds-assessment — `KafkaService` + `AnswerService`/`AssessmentService` DB-write vs Kafka-publish ordering.**
*(Data-consistency for a clinically significant event.)* Determines whether SNP care-management events can be silently lost or duplicated.

**Highest-leverage target overall:** The **4 shared DHP libraries** (`dhp-security-library`, `dhp-resilience-utils`, `dhp-rest-utils`, `dhp-healthcheck-utils`) are referenced everywhere but never read — they likely contain the real answers to "is introspection cached?", "is there a default circuit breaker?", and "what does the filter chain actually enforce?" A pass over those four libs would resolve the majority of evidence gaps across all seven services at once.

---

## Summary Risk Table

| Risk | Service | Severity |
|---|---|---|
| Modular OTP lockout resets every N attempts — brute-force MFA | bds-otp | Critical |
| Static IV in AES-encrypted OAuth `state` + no MAC → malleable state | dhp-hc | High |
| FHIR pagination keyed on `Bundle.total` (unreliable per spec) — silent data truncation | dhp-hc | High |
| No circuit breaker on external payer calls in the FHIR proxy | dhp-hc | High |
| Kafka assessment events have no transactional outbox — SNP events can be silently lost | bds-assessment | High |
| Consent/audit write non-atomic with the action it authorizes | dhp-hc, xiam-waa | HIPAA |
| Debug logging + `include-message: always` on a FHIR proxy | dhp-hc | HIPAA |
| bds-demo cache staleness propagates to all consumers via fan-in | bds-demo | Medium-High |
| Per-call Core API token mint (uncached) in bds-we hot path | bds-we | Medium |
| Redis session-token storage without value-level encryption | dhp-hc | Medium |
| Single-region Redis session state → cross-region failover loses OAuth/OTP sessions | platform | Medium |
| bds-demo health check treats 401 as healthy | bds-demo | Medium |
| bds-otp disables Redis health indicator | bds-otp | Medium |
