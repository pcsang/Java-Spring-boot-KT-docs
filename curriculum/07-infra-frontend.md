# Infrastructure & Frontend

---

## Vue.js (SPA)

### Why do we use it?
Progressive JavaScript framework for building the consumer member portal (plans.humana.com). Vue's single-file components (`.vue` files combining template, script, and style) keep related code co-located. A gentle learning curve compared to React or Angular makes onboarding faster. bds-we serves the compiled Vue SPA as static files while acting as a BFF (Backend-For-Frontend).

**vs alternatives:**
- **React**: more flexible but less opinionated — teams need to make more architecture decisions (routing, state management). Vue's `Vue Router` + `Pinia` provide these out of the box.
- **Angular**: large framework with mandatory TypeScript and strict structure — powerful for large enterprise apps but heavier to start with.
- **Server-side rendering (Thymeleaf, JSP)**: each page requires a full server round-trip; no client-side routing. SPAs give native-app feel with instant transitions.
- **Next.js / Nuxt.js**: SSR frameworks — add complexity unless SEO or initial render performance are constraints.

### How do we use it?
Vue SPA is built separately (Vite or webpack) and output lands in Spring Boot's `src/main/resources/static/`. bds-we's `RouterController` maps all non-API paths to `index.html` (SPA fallback — all routing is client-side):
```java
@Controller
public class RouterController {
    @GetMapping(value = "/{path:[^\\.]*}")
    public String redirect() { return "forward:/index.html"; }
}
```
Azure AD login: Vue redirects to Microsoft login page → user authenticates → Azure AD redirects back with auth code → bds-we exchanges it for a session. Vue then calls bds-we BFF APIs (e.g., `/api/v1/members/me`) which proxy to backend DHP services.

---

## Apigee Hybrid

### Why do we use it?
Enterprise API gateway deployed in Humana's own infrastructure (not Google's cloud) that manages API traffic between DHP services and internal/external backends. Adds auth (API key validation), rate limiting, traffic routing, and monitoring — without the backends needing to implement these themselves. Provides a stable hostname (`{env}-apicgw.humana.com`) that abstracts backend physical locations.

**vs alternatives:**
- **Calling backends directly**: no traffic management, no centralized API key lifecycle, no rate limiting. If a backend moves, every service using it must update its URL.
- **AWS API Gateway**: works well on AWS; Humana uses Apigee as its enterprise standard (pre-AWS commitment).
- **Kong**: open-source API gateway; Apigee Hybrid is already procured and managed by Humana's platform team.
- **Nginx/HAProxy**: lower-level proxies; no API-specific features (API key management, developer portal, analytics).

### How do we use it?
Service config pattern:
```yaml
provider-directory-search-config:
  env: override-me              # set to dev/qa/uat/prod per environment
  pdsBaseUrl: "https://${provider-directory-search-config.env}-apicgw.humana.com"
  apigeeSubdomainId: "${DHP_PROVIDER_SVC_PDS_GEO_APIGEE_SUBDOMAIN_ID}"
  pdsClientId: "${PDS_CLIENT_ID}"
  pdsClientSecret: "${PDS_CLIENT_SECRET}"
```
The `env` value changes per deployment (dev/qa/uat/prod) making the same config work across all AKS tiers. Apigee validates the `X-Api-Key` header (or OAuth2 client credentials) before forwarding to the backend. DHP services never hold credentials for the actual backend — only for Apigee.

**Services using Apigee:** bds-provider (4 APIs: PDS, GeoByZip, MMP Plus, MIP Service) and dhp-drug (3 APIs: OTC, OML, PSH/Allergies).

---

## Azure Application Insights

### Why do we use it?
Microsoft's cloud-native APM (Application Performance Monitoring) — distributed traces, exception tracking, custom metrics, and dashboards. dhp-hc runs on AKS on Azure; Azure App Insights integrates natively with zero-config tracing. Automatically captures every HTTP request, outbound dependency call, and exception.

**vs alternatives:**
- **Datadog**: popular APM; requires an agent; additional cost. App Insights is included in Azure subscription and has native AKS integration.
- **Elastic APM**: open-source; requires running your own Elasticsearch stack.
- **Zipkin / Jaeger (open-source distributed tracing)**: trace only; App Insights adds traces + metrics + exceptions + log correlation in one product.

### How do we use it?
Dependency: `applicationinsights-spring-boot-starter`. Connection string from env:
```yaml
applicationinsights:
  connection-string: "${APPLICATIONINSIGHTS_CONNECTION_STRING}"
```
Auto-instrumentation captures: HTTP requests (latency, status codes), outbound HTTP calls (to HAPI FHIR backends), SQL queries, Redis calls, and unhandled exceptions — all correlated by a single `operation_Id` trace. Custom telemetry:
```kotlin
@Autowired lateinit var telemetryClient: TelemetryClient

fun trackAssessmentComplete(memberId: String) {
    telemetryClient.trackEvent("FhirResourceRequested",
        mapOf("memberId" to memberId, "resourceType" to "Patient"), null)
}
```
Azure Portal dashboards show P50/P95/P99 latencies, error rates, and dependency maps.

---

## Google Cloud IAP (Identity-Aware Proxy)

### Why do we use it?
HPIE (Humana Prescription Interoperability Engine) runs on Google Cloud Platform (GCP) and is secured by Google IAP — access is granted only to callers presenting a valid Google service-account credential. dhp-drug runs on AKS (Azure) and needs to cross cloud boundaries to reach HPIE. IAP provides identity-based (not network-based) access control — safer than VPN or IP allowlisting.

**vs alternatives:**
- **VPN / Private Link**: network-level trust; once on the network, any service can call HPIE. IAP adds identity verification on top of the network.
- **mTLS (mutual TLS)**: certificate-based auth; more operational overhead than managed service accounts.
- **OAuth2 client credentials (standard)**: IAP uses Google service accounts specifically — it is not a standard OAuth2 client credentials flow; the token format is a Google-signed ID token.

### How do we use it?
dhp-drug loads a GCP service account JSON key from a Kubernetes Secret:
```java
GoogleCredentials credentials = GoogleCredentials
    .fromStream(new FileInputStream("/var/secrets/google/key.json"))
    .createScoped("https://www.googleapis.com/auth/cloud-platform");

credentials.refreshIfExpired();
String iapToken = ((IdTokenCredentials)
    IdTokenCredentials.newBuilder()
        .setIdTokenProvider((IdTokenProvider) credentials)
        .setTargetAudience(HPIE_CLIENT_ID)
        .build()
).getIdToken().getTokenValue();

// Attach token to HPIE request
webClient.get().uri(hpieUrl)
    .header("Authorization", "Bearer " + iapToken)
    .retrieve()...
```
The service account is granted the `roles/iap.httpsResourceAccessor` IAM role on the HPIE backend. Token is cached and refreshed before expiry.

---

## LaunchDarkly

### Why do we use it?
SaaS feature-flag platform — enables or disables features in production **without a code deployment or pod restart**. dhp-drug uses it to gate new drug features (new API versions, experimental interaction checks) by environment, user segment (plan type, member group), or percentage rollout.

**vs alternatives:**
- **Environment variables**: require pod restart to change; no targeting (same flag value for all users).
- **Spring `@Profile`**: compile/deployment-time toggle; no runtime change.
- **Database-backed feature flags**: custom table + caching; operational overhead; no UI.
- **AWS AppConfig / Azure App Configuration**: cloud-native config stores; less feature-flag-specific UI and targeting than LaunchDarkly.

### How do we use it?
SDK: `com.launchdarkly:launchdarkly-java-server-sdk:6.2.1`. Initialization:
```java
@Bean
public LDClient ldClient(@Value("${launchdarkly.sdk-key}") String sdkKey) {
    return new LDClient(sdkKey, new LDConfig.Builder().build());
}
```
Flag evaluation:
```java
LDContext context = LDContext.builder(memberId)
    .set("planType", "MEDICARE")
    .build();

boolean useNewInteractionApi = ldClient.boolVariation("new-drug-interaction-v2", context, false);
if (useNewInteractionApi) {
    return newInteractionService.check(request);
} else {
    return legacyInteractionService.check(request);
}
```
SDK streams flag changes from LaunchDarkly in real time — no polling, instant propagation across all pods. Flags managed in the LaunchDarkly dashboard by product/release teams without engineering involvement.
