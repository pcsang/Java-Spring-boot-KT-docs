# Security & Authentication

---

## Spring Security OAuth2 Resource Server

### Why do we use it?
Standard Spring way to protect REST APIs — validates Bearer tokens on every inbound request before any business code runs. Handles token parsing, signature verification, clock skew, and audience checks automatically. The service never implements its own token validation logic.

**vs alternatives:**
- **Custom servlet filter**: you write all token validation code manually — error-prone, unreviewed, and not maintained.
- **Direct ForgeRock SDK**: tightly couples the service to ForgeRock; Spring Security is IdP-agnostic (swap ForgeRock for Azure AD with a config change).
- **API Gateway only (Apigee)**: gateways can validate tokens, but defense-in-depth still requires the service to validate on its own.

### How do we use it?
Dependency: `spring-boot-starter-oauth2-resource-server`. Config in `application.yaml`:
```yaml
security:
  oauth2:
    method: jwttoken                          # JWT path
    resource-server:
      jwt:
        token-info-url: "https://...tokeninfo"
      audiences: "${FORGE_ROCK_CLIENT_ID}"
    permitEndpoint:
      - /actuator/**
      - /healthcheck
      - /swagger-ui/**
```
Services extend `DHPWebSecurityConfigurerAdapter` (from `dhp-security-library`) which reads `method` and wires either a JWT decoder or an introspection client. The permit-endpoint list bypasses auth for health/docs paths so Kubernetes probes and Swagger browsing work without a token.

---

## ForgeRock CIAM

### Why do we use it?
Humana's enterprise Customer Identity & Access Management platform — the single token issuer for all consumer-facing DHP services. Supports both JWT (self-contained, validated locally) and opaque tokens (validated by calling the introspection endpoint). Handles MFA, session management, and the `company_realm` for consumer accounts.

**vs alternatives:**
- **Okta**: competing enterprise CIAM; Humana already runs ForgeRock as its standard.
- **Azure AD for all services**: Azure AD manages corporate/internal identities; ForgeRock manages consumer identities. Both co-exist.
- **Keycloak (open-source)**: self-hosted; operational overhead; ForgeRock is already procured and managed.

### How do we use it?
Two access patterns in DHP:

| Pattern | Services | Mechanism |
|---|---|---|
| JWT tokeninfo | bds-demo, bds-assessment, bds-provider | Service calls `tokeninfo` URL; ForgeRock returns claims; token validated locally by Nimbus JWT |
| Opaque introspection | bds-otp, bds-pharmacy, dhp-drug, xiam-waa | Service calls `introspection_uri` with client credentials; ForgeRock returns active/inactive + claims |

Base URL: `qa-ciam.fr-ig.humana.com/auth/oauth2/realms/root/realms/company_realm/`. The `tokeninfo` endpoint returns JWT claims; the `introspection` endpoint returns RFC 7662 JSON. Environment-specific URLs differ by prefix (`qa-`, `uat-`, `prod-`).

---

## Azure AD / Entra

### Why do we use it?
bds-we is the consumer portal BFF — members log in with Humana's Azure AD tenant (Microsoft identity platform). Azure AD issues the JWT that bds-we validates on the inbound request. bds-we then calls ForgeRock-protected backend services using a separate outbound token.

**vs ForgeRock for inbound:** bds-we serves the member portal where Microsoft SSO is the login experience. Azure AD is the source of truth for the corporate user identity that maps to the consumer session.

### How do we use it?
Spring Security OIDC configuration:
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: "https://login.microsoftonline.com/${azure.tenant-id}/v2.0"
```
Spring Security fetches the JWKS from Azure AD's discovery endpoint and validates JWT signatures. `@AuthenticationPrincipal Jwt jwt` in controllers extracts claims (e.g., `email`, `oid`). bds-we uses the Azure AD identity to look up or create the member's ForgeRock session for downstream calls.

---

## Nimbus Jose JWT

### Why do we use it?
The most spec-complete JWT/JWK library on the JVM — handles signed (JWS), encrypted (JWE), JWK Sets, and token introspection. Spring Security OAuth2 Resource Server uses it internally for all JWT operations.

**vs alternatives:**
- **JJWT (io.jsonwebtoken)**: simpler API but less complete JWK Set support; fewer supported algorithms.
- **auth0/java-jwt**: clean API for simple JWT sign/verify but weaker on JWKS caching and JWE.
- **Manually implement JWT**: never do this — cryptographic implementations must be reviewed libraries.

### How do we use it?
Not called directly from application code — Spring Security auto-wires `NimbusJwtDecoder`. It fetches the JWKS from ForgeRock's `tokeninfo` URL, caches the public keys, and validates JWT signatures on every request. When keys rotate, `NimbusJwtDecoder` refetches automatically. Version pinned in `build.gradle` (`nimbus-jose-jwt:10.0.2`) to avoid CVEs in older versions.

---

## DHP OAuth Proxy

### Why do we use it?
dhp-hc (FHIR gateway) does not call ForgeRock directly — it routes token introspection through the DHP OAuth Proxy. This decouples the FHIR service from the identity provider so the IdP can change without a dhp-hc code change. The proxy also centralizes introspection for services that can't embed ForgeRock credentials directly (e.g., compliance reasons).

**vs direct introspection:** The proxy adds an indirection layer — slightly more latency on every request, but the architecture benefit (IdP independence, centralized audit) outweighs it.

### How do we use it?
dhp-hc configures `INTROSPECTION_PROXY_URI` pointing to the DHP OAuth Proxy internal URL. `dhp-security-library:2.2.4` (dhp-hc's version) understands the proxy's request/response format (it differs slightly from standard RFC 7662 introspection). The proxy forwards requests to ForgeRock, normalizes the response, and returns it to dhp-hc.

---

## PlainID PBAC

### Why do we use it?
Standard role-based access control (RBAC) is too coarse for child-account scenarios — a parent member should only access their own children's data, not all child accounts in the system. PlainID evaluates rich, attribute-based policies: "Can user A perform action B on resource C?" at runtime, using identity attributes (memberId, plan, relationship type).

**vs alternatives:**
- **Spring Security method security (`@PreAuthorize`)**: rules are hardcoded in Java — requires code deployment to change policy. PlainID externalizes policy to a UI.
- **OPA (Open Policy Agent)**: open-source PBAC, self-hosted, requires rego policy language. PlainID is a managed SaaS already procured by Humana.
- **Custom authorization service**: reimplements what PlainID already provides.

### How do we use it?
xiam-waa makes a REST call to PlainID's decision API:
```
POST /authorization/decision
{ "subject": { "id": "memberId" },
  "action": "READ",
  "resource": { "type": "ChildAccount", "id": "childId" } }
```
PlainID returns `{ "decision": "PERMIT" }` or `DENY`. xiam-waa checks the response before returning data. Policy rules (which parent can access which child, under what conditions) are managed in the PlainID admin console — no code changes needed when business rules evolve.
