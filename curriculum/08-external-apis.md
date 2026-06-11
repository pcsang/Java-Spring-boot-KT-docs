# External APIs & Downstream Services

---

## Google Maps Geocoding API

### Why do we use it?
Converts a street address or ZIP code to latitude/longitude coordinates for provider and pharmacy proximity searches ("find providers within 10 miles"). Google Maps has the highest geocoding accuracy and coverage of any commercial provider.

**vs alternatives:**
- **HERE Maps Geocoding**: comparable quality; requires a HERE contract. Google is the Humana standard.
- **US Census Geocoder**: free but limited to US addresses; slower response times; no batch API.
- **Bing Maps**: Microsoft option; comparable but smaller developer ecosystem.
- **Building in-house**: geocoding a ZIP code ZIP centroid table is feasible but gives city-center accuracy only, not address-level.

### How do we use it?
Config (bds-provider):
```yaml
google-geocoding-config:
  hostname: maps.googleapis.com
  resource: maps/api/geocode/json
  api-key: "${DHP_PROVIDER_SVC_GOOGLE_API_KEY}"
  readTimeoutInMilliseconds: 10000
  connectTimeoutInMilliseconds: 30000
```
HTTP GET: `https://maps.googleapis.com/maps/api/geocode/json?address={zip}&key={API_KEY}`. Response:
```json
{ "results": [{ "geometry": { "location": { "lat": 38.25, "lng": -85.75 } } }] }
```
`GoogleGeocodingRestClient` parses lat/lng and passes coordinates to the provider/pharmacy distance calculation. Used by both bds-provider and bds-pharmacy.

---

## Coveo REST Search v2

### Why do we use it?
Enterprise search-as-a-service powering pharmacy lookup in bds-pharmacy. Coveo indexes pharmacy data (name, address, network status, hours) and provides full-text search with relevance ranking and faceted filtering — things SQL `LIKE` queries cannot do well.

**vs alternatives:**
- **Elasticsearch / OpenSearch**: self-hosted or managed; requires index management, mapping configuration, and operational overhead. Coveo is fully managed.
- **SQL LIKE queries**: no relevance ranking, slow on large datasets, no facets.
- **Algolia**: strong search-as-a-service competitor; Coveo is Humana's procured vendor for enterprise search.

### How do we use it?
`CoveoRestClient` sends a POST to the Coveo Search API v2:
```http
POST https://platform.cloud.coveo.com/rest/search/v2
Authorization: Bearer {COVEO_API_KEY}
Content-Type: application/json

{
  "q": "Walgreens Louisville",
  "searchHub": "pharmacy-finder",
  "facets": [{ "field": "@innetwork", "currentValues": [{ "value": "true" }] }],
  "numberOfResults": 20
}
```
Response: `{ "results": [...], "totalCount": N }`. bds-pharmacy maps Coveo result fields to its `PharmacyDto`. Coveo handles spelling correction, synonym expansion, and relevance scoring automatically.

---

## Vericred / Ideon

### Why do we use it?
Third-party SaaS provider of health insurance provider-network data — which physicians and facilities are in-network for which plans, doctor credentials, specialties, and directory data. Maintaining this data in-house is not feasible: it changes daily across thousands of health plans and requires direct data feeds from insurers.

**vs alternatives:**
- **CMS National Directory of Healthcare Providers (NPI)**: basic directory; no plan-specific in-network data.
- **Building in-house**: requires acquiring data-feed agreements with hundreds of insurers; a multi-year data engineering effort.
- **Ribbon Health (competitor)**: another provider-network SaaS; Vericred/Ideon is Humana's contracted vendor.

### How do we use it?
`VericredRestClient` config:
```yaml
vericred-config:
  apicode: "${DHP_PROVIDER_SVC_VERICRED_API_KEY}"
  urlBase: "${VERICRED_CONFIG_URLBASE}"
  propagate-security-headers: json    # headers passed in JSON body, not HTTP headers
  bufferSizeInBytes: 5000000          # 5MB — provider network responses are large
```
`propagate-security-headers: json` is a Vericred-specific behavior — security context is embedded in the JSON request body instead of HTTP headers (Vericred's API design). Resilience4j retry: `externalServiceVericred` with env-driven max attempts for transient failures.

---

## CMS Blue Button

### Why do we use it?
CMS (Centers for Medicare & Medicaid Services) government API providing Medicare Part A/B/D claims data for enrolled members. bds-provider uses Medicare claims context to show which providers have treated a member and accept their Medicare plan. As a government data source, it is the authoritative record for Medicare.

**vs alternatives:**
- **Commercial claims databases**: incomplete; only cover claims processed by a specific insurer.
- **Member self-reporting**: inaccurate; not structured.
- **CMS Blue Button 2.0**: the same API — "Blue Button" is the consumer-facing brand for the CMS FHIR-based claims API. bds-provider uses OAuth2 to authenticate on behalf of the member.

### How do we use it?
`BlueBtnRestClient` config:
```yaml
blubtn-config:
  readTimeoutInMilliseconds: 10000
  connectTimeoutInMilliseconds: 30000
```
Auth: OAuth2 authorization-code flow — the member authorizes bds-provider to access their CMS claims. CMS issues an access token. bds-provider calls the Blue Button FHIR API (ExplanationOfBenefit resources) with that token. Response is FHIR R4 JSON; bds-provider maps it to its provider-care-team domain model.

---

## FDB First Databank

### Why do we use it?
Industry-leading drug reference database for drug interaction checking, NDC code lookup, contraindication warnings, and medication metadata. dhp-drug integrates FDB to provide clinical decision support when members review prescriptions or check drug interactions.

**vs alternatives:**
- **FDA NDC Database**: free, public; covers NDC codes but lacks the clinical decision-support logic (drug interaction severity scoring, contraindication reasoning) that FDB provides.
- **Micromedex (IBM)**: competing clinical decision support database; FDB is Humana's contracted vendor.
- **Building in-house**: clinical drug interaction databases require pharmaceutical expertise and continuous curation — not feasible.

### How do we use it?
`FdbRestClient` wraps the FDB REST API. Resilience4j retry (`externalServiceFdb`) handles transient FDB connectivity issues. Example flow:
```
Member views Rx → dhp-drug calls FDB with NDC codes
→ FDB returns { "interactions": [{ "severity": "MAJOR", "description": "..." }] }
→ dhp-drug returns interaction warnings to the member portal
```
API key from env var; response parsed to `DrugInteraction` domain objects.

---

## HPIE (Humana Prescription Interoperability Engine)

### Why do we use it?
Humana's internal Rx platform on GCP that aggregates prescription history, refill eligibility, and formulary data from all pharmacies. dhp-drug is the DHP API gateway to HPIE — members access their prescription information through dhp-drug, which fetches it from HPIE.

**vs alternatives:**
- **Calling pharmacies directly**: would require integrations with every pharmacy chain (Walgreens, CVS, etc.) — maintenance nightmare.
- **Surescripts**: third-party prescription network; HPIE may use Surescripts internally, but dhp-drug only knows HPIE's API.

### How do we use it?
Cross-cloud call: dhp-drug (AKS on Azure) → Google Cloud IAP → HPIE (GCP). Auth via Google service-account credentials (see `07-infra-frontend.md` — Google Cloud IAP). `HpieRestClient`:
```java
String iapToken = iapTokenProvider.getToken(hpieClientId);
webClient.get()
    .uri(hpieBaseUrl + "/prescriptions/{memberId}", memberId)
    .header("Authorization", "Bearer " + iapToken)
    .retrieve()
    .bodyToMono(HpiePrescriptionResponse.class);
```
Resilience4j retry wraps HPIE calls. Response mapped to dhp-drug's `Prescription` domain objects (NDC, dispenseDate, quantity, days supply).

---

## Pharmacy Finder

### Why do we use it?
Downstream pharmacy-locator service providing structured pharmacy data (address, hours, network participation) for bds-pharmacy. Used alongside Coveo — Coveo for full-text search, Pharmacy Finder for plan-specific or structured lookups that require network participation data not indexed in Coveo.

**vs Coveo:** Coveo excels at text search and relevance. Pharmacy Finder provides authoritative, structured data about pharmacy network status for a specific plan — a question Coveo's index can't always answer with full accuracy.

### How do we use it?
OAuth2 client-credentials auth flow:
```java
// Step 1: get access token
Mono<String> token = webClient.post()
    .uri(pharmacyFinderTokenUrl)
    .bodyValue(new ClientCredentialsRequest(clientId, clientSecret))
    .retrieve()
    .bodyToMono(TokenResponse.class)
    .map(TokenResponse::getAccessToken);

// Step 2: call API
token.flatMap(t -> webClient.get()
    .uri(pharmacyFinderBaseUrl + "/pharmacies?zipCode={zip}&radius={r}", zip, radius)
    .header("Authorization", "Bearer " + t)
    .retrieve()
    .bodyToMono(PharmacyFinderResponse.class));
```
bds-pharmacy merges Pharmacy Finder results with Coveo results, deduplicates by pharmacy ID, and returns a unified list.

---

## DHP Core API

### Why do we use it?
Central internal DHP service providing member identity, plan enrollment, coverage details, and demographic profile — the single source of truth for "who is this member and what plan are they on?" Multiple DHP services (bds-we, bds-assessment, bds-otp, bds-pharmacy, dhp-drug) all call it. Without a shared Core API, each service would need its own member-data logic and would diverge.

**vs alternatives:**
- **Each service querying the member DB directly**: data ownership violation; tight coupling to the member schema; no caching or rate-limiting layer.
- **Event-driven member data (Kafka)**: eventual consistency — services would have stale member data during propagation lag. Core API gives consistent reads.
- **GraphQL federation**: an alternative architecture where each service owns its schema fragment; adds significant infrastructure complexity.

### How do we use it?
`dhp-core-api-utils:1.13.2` provides a typed client — no hand-rolled WebClient code:
```java
@Autowired CoreApiClient coreApiClient;

MemberProfile member = coreApiClient.getMemberById(memberId);
PlanDetails plan = coreApiClient.getActivePlan(memberId);
```
The shared lib handles auth-header propagation (the inbound Bearer token is forwarded to Core API), retry, and error mapping. Resilience4j retry is configured per service that uses Core API.
