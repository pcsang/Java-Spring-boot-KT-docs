# DHP Shared Libraries

> All 13 shared libraries are published to JFrog Artifactory (`dha-gradle-virtual`) and consumed by DHP services as standard Gradle dependencies.  
> The core principle: **shared concern → shared library**. If the same class appears in two services, it belongs in a lib.

---

## dhp-security-library

### Why do we use it?
Every DHP service needs the same ForgeRock OAuth2 resource-server configuration — tokeninfo URL, introspection URI, permit-endpoint list, security headers (CSP, HSTS), and WebSecurity filter chain. Without a shared lib, each service duplicates this Spring Security wiring and each bug fix must be applied to 9 services separately.

**vs copy-paste per service:** A CVE in the token-validation logic or a ForgeRock endpoint URL change requires one lib update + 9 service dependency bumps — vs 9 separate code changes with 9 separate PRs and test cycles.

**Version split note:** `2.2.4` (bds-otp, dhp-hc) supports the older Spring Boot 2.x `WebSecurityConfigurerAdapter` pattern. `3.3.2` (bds-assessment, bds-provider) uses Spring Boot 3.x's `SecurityFilterChain` bean pattern.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-security-library:3.3.2"
```
Service extends (or uses bean from) `DHPWebSecurityConfigurerAdapter`. YAML drives the behavior:
```yaml
security:
  oauth2:
    method: jwttoken          # or introspection URI for opaque
    permitEndpoint:
      - /healthcheck
      - /swagger-ui/**
```
The lib reads `method` and wires either a JWT decoder (tokeninfo URL path) or an introspection client (opaque path). `security.content-security-policy` sets the CSP header on all responses.

---

## dhp-healthcheck-utils

### Why do we use it?
Standardizes the `/healthcheck` endpoint across all DHP services — same response schema, same Actuator mapping, same Kubernetes liveness/readiness probe configuration. Without sharing: each service implements its own health endpoint with inconsistent formats, making platform-level monitoring harder.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-healthcheck-utils:0.1.5"
```
Works alongside Spring Actuator config:
```yaml
management:
  endpoints:
    web:
      base-path: "/"
      path-mapping:
        health: "healthcheck"
  endpoint:
    health:
      show-details: always
```
The lib provides the standard `HealthIndicator` beans and response format. Kubernetes probes point to `GET /healthcheck` — returns `{"status":"UP"}` when all indicators pass.

---

## dhp-multitenancy-utils

### Why do we use it?
DHP serves multiple business lines (Individual, Medicare, Medicaid) where data must be partitioned by tenant (line of business, plan type). Without sharing: each service implements its own tenant-resolution logic — inconsistent, duplicated, and error-prone.

**Version split significance:** `1.0.0` (bds-otp, dhp-drug) and `1.13.5` (bds-assessment, bds-pharmacy, bds-provider) differ substantially — the newer version may have a different API for tenant resolution or additional tenant types (e.g., AEP/OEP enrollment periods added later).

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-multitenancy-utils:1.13.5"
```
The lib reads tenant identifier from JWT claims or request headers, populates a `TenantContext` thread-local (servlet) or Reactor context (reactive), and clears it after the request. Services access it:
```java
String tenant = TenantContext.getCurrentTenant();
// Use tenant to scope DB queries or select the right datasource
```
Config in yaml: `dhp-multi-tenants: ${DHP_MULTI_TENANTS}` — a list of allowed tenant identifiers validated on each request.

---

## dhp-rest-utils / dhp-rest-utils-lite

### Why do we use it?
Every DHP service makes outbound HTTP calls that need: `WebClient` configuration (timeouts, connection pool, TLS), security-header propagation (forwarding `Authorization`, `tokenid`, `x-apikey` from the inbound request to outbound calls), and a base class for multi-tenant REST clients. Without sharing: 9 services duplicate WebClient setup and header propagation logic.

**`dhp-rest-utils-lite`** (bds-otp): lighter version — fewer dependencies, simpler API for services that don't need all features of the full lib.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-rest-utils:3.0.5"
```
REST client base class:
```java
public class DemographicsRestClient extends BaseMultiTenancyRestClient {
    // BaseMultiTenancyRestClient configures WebClient with timeouts,
    // SSL, and security-header propagation from dhp-rest-utils
    
    public Mono<DemographicsResponse> getMember(String memberId) {
        return get("/members/" + memberId, DemographicsResponse.class);
    }
}
```
Config in yaml drives the base class:
```yaml
demographics-config:
  readTimeoutInMilliseconds: 10000
  connectTimeoutInMilliseconds: 30000
  propagate-security-headers: true   # forward inbound headers outbound
```

---

## dhp-resilience-utils

### Why do we use it?
Resilience4j's Spring Boot auto-configuration wires circuit-breaker and retry aspects into the application context. dhp-resilience-utils provides DHP-standard defaults and Spring bean configuration so services don't re-implement the `@Aspect` setup.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-resilience-utils:1.0.0"
```
The lib auto-configures Resilience4j beans. Services add instance configs in yaml and use annotations:
```java
@Retry(name = "externalServiceForgeRockApi")
@CircuitBreaker(name = "externalServiceProviderDirectorySearch", fallbackMethod = "fallback")
public Mono<ProviderResponse> searchProviders(SearchRequest request) { ... }

public Mono<ProviderResponse> fallback(SearchRequest request, Throwable t) {
    log.error("Circuit open, returning empty result", t);
    return Mono.empty();
}
```

---

## dhp-logging-utils

### Why do we use it?
All DHP services log `sessionId` and `appName` MDC (Mapped Diagnostic Context) fields on every log line — visible in the console pattern `%X{sessionId} %X{appName}`. Without sharing: each service writes its own Logback filter to populate MDC; drift in MDC field names makes cross-service log correlation in Splunk/ELK harder.

**Version note:** `0.0.2-SNAPSHOT` (bds-otp, dhp-drug) vs `1.0.0` (bds-assessment, bds-pharmacy, bds-provider) — the stable release likely added reactive MDC propagation (Reactor context) that SNAPSHOT didn't have.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-logging-utils:1.0.0"
```
The lib registers a `OncePerRequestFilter` (servlet) or `WebFilter` (reactive) that extracts `sessionId` from JWT claims or a request header and calls `MDC.put("sessionId", ...)`. The console pattern in `application.yaml` references `%X{sessionId}` and `%X{appName}`. In reactive services, MDC is propagated via Reactor's `contextWrite()` mechanism (ThreadLocal doesn't survive reactive context switches).

---

## dhp-exception-utils

### Why do we use it?
Standardizes error response bodies across all DHP services — same JSON structure for 400, 401, 403, 404, 500 errors. Without sharing: each service writes its own `@ControllerAdvice`; client teams see inconsistent error formats and must handle them differently per service.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-exception-utils:2.3.1"
```
Services throw domain exceptions:
```java
throw new DhpNotFoundException("Provider not found: " + npiNumber);
throw new DhpValidationException("Invalid ZIP code format");
```
The lib's `@ControllerAdvice` catches `DhpException` subclasses and maps them to standard HTTP responses:
```json
{
  "errorCode": "PROVIDER_NOT_FOUND",
  "message": "Provider not found: 1234567890",
  "correlationId": "abc-123-def"
}
```
`correlationId` is auto-populated from the MDC (set by `dhp-logging-utils`).

---

## dhp-validation-utils

### Why do we use it?
Validates request DTOs consistently — DHP-specific constraints on top of standard `javax.validation` (e.g., member ID format, plan type enum, ZIP code pattern). Without sharing: each service reimplements the same constraint annotations and error message formatting.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-validation-utils:3.0.2"
```
Custom constraint annotations from the lib:
```java
public class ProviderSearchRequest {
    @ValidZipCode                   // DHP custom constraint
    private String zipCode;
    
    @ValidMemberId                  // DHP custom constraint
    private String memberId;
    
    @NotNull @Min(1) @Max(100)
    private Integer radiusMiles;
}
```
Controller:
```java
@PostMapping("/search")
public Mono<List<Provider>> search(@Valid @RequestBody ProviderSearchRequest request) { ... }
```
Validation errors are caught by `dhp-exception-utils`'s `@ControllerAdvice` and returned as a structured `DhpValidationException` response listing all violated constraints.

---

## dhp-core-api-utils

### Why do we use it?
Five DHP services (bds-assessment, bds-otp, bds-pharmacy, dhp-drug, bds-we) all call the DHP Core API for member/plan data. Without sharing: each service hand-rolls its own WebClient for Core API, duplicating request/response mapping and auth-header propagation. One Core API contract change would require 5 service updates.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-core-api-utils:1.13.2"
```
Inject the typed client:
```java
@RequiredArgsConstructor
@Service
public class AssessmentService {
    private final CoreApiClient coreApiClient;
    
    public AssessmentEligibility checkEligibility(String memberId) {
        MemberProfile member = coreApiClient.getMemberById(memberId);
        PlanDetails plan = coreApiClient.getActivePlan(memberId);
        return buildEligibility(member, plan);
    }
}
```
The lib handles: Bearer token propagation from the inbound request, request/response DTOs (`MemberProfile`, `PlanDetails`), error mapping (Core API 404 → `DhpNotFoundException`), and configurable timeouts.

---

## dhp-service-utils

### Why do we use it?
General-purpose utility methods — date conversion, string manipulation, response wrapper helpers — that appear in multiple services but aren't large enough for their own dedicated lib. Without sharing: the same utility is implemented differently (and sometimes incorrectly) in multiple services. Version split: `2.0.0` (bds-provider) vs `2.0.1` (bds-assessment, dhp-drug) suggests a minor bug fix or new utility added.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-service-utils:2.0.1"
```
Used as static utilities or Spring beans. `ServiceUtil` in bds-provider's `util/` package extends utilities from this lib. Typical contents: `DateUtils.toIsoString(LocalDate)`, `StringUtils.maskMemberId(String)`, `ResponseWrapper.of(T data)` for standard API response envelopes.

---

## dhp-filter-utils

### Why do we use it?
HTTP request filtering — validating required headers, sanitizing input to prevent injection attacks, enforcing content-type requirements. Used by bds-pharmacy and dhp-drug. Without sharing: each service implements its own filter with potentially inconsistent security logic.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-filter-utils:2.0.3"
```
The lib auto-registers `Filter` / `WebFilter` beans. `InputSanitizer` (visible in bds-provider's `util/` package as a local extension) strips dangerous patterns from string inputs before they reach business logic. Header validation filter checks that required headers (`x-apikey`, `Authorization`) are present and well-formed, returning `400 Bad Request` early if not.

---

## dhp-analytics-util

### Why do we use it?
bds-we and bds-otp both fire analytics events (user actions, OTP requests) to the DHP Analytics Service asynchronously. Without sharing: two services implement the same fire-and-forget HTTP call with their own retry logic and event schema. dhp-analytics-util provides one typed client with the async dispatch pattern built in — and guarantees the event schema matches what the Analytics Service expects.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-analytics-util:0.3.0"
```
```java
@Autowired AnalyticsClient analyticsClient;

public void handleOtpSent(String memberId, String channel) {
    analyticsClient.sendEvent(AnalyticsEvent.builder()
        .eventType("OTP_SENT")
        .memberId(memberId)
        .channel(channel)
        .build());
    // Returns immediately — event dispatched on background thread pool
    // Failures are logged and swallowed — analytics must not fail the user flow
}
```
Fire-and-forget: the client dispatches on a separate thread pool and never blocks the request thread. Failures are logged but not propagated — analytics is non-critical to the user experience.

---

## dhp-epss-pfp-utils

### Why do we use it?
EPSS (Enterprise Provider Search Service) and PFP (Preferred Provider File) have their own API contracts — strongly-typed clients prevent bds-provider from hand-rolling the request/response mapping and URL construction for both. Only bds-provider uses this lib, so it's a focused integration lib rather than a cross-cutting concern.

### How do we use it?
```groovy
implementation "com.humana.dhp:dhp-epss-pfp-utils:3.0.0"
```
Config wired from yaml:
```yaml
epss-config:
  app-key: "${spring.epssAppKey}"
  hostname: "${EPSS_CONFIG_HOSTNAME}"
  app: epss
  version: v2004
  resource: enterpriseprovidersearchservice.svc

pfp-config:
  customer-id: 107        # DHP MVP customer ID
  hostname: "${PFP_CONFIG_HOSTNAME}"
  port: 48022
```
Usage:
```java
@Autowired EpssClient epssClient;
@Autowired PfpClient pfpClient;

EpssProviderResponse providers = epssClient.searchProviders(
    EpssSearchRequest.builder().zipCode("40203").specialty("cardiologist").build()
);

PfpPreferredData preferred = pfpClient.getPreferredProviders(memberId);
```
