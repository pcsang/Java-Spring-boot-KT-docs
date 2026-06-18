tags:: tech-stack, specialist, forgerock-ciam
alias:: forgerock-ciam-lesson

# ForgeRock CIAM (Customer Identity and Access Management)

## Overview
ForgeRock CIAM is an enterprise identity platform providing authentication, authorization, and user lifecycle management at scale. It solves the problem of centralizing identity across heterogeneous services — one place to issue tokens, validate credentials, and manage user accounts. It matters because every service-to-service call and every inbound request depends on it: if ForgeRock is misconfigured or down, the entire auth chain breaks.

## Why It's Used Here
Humana DHP uses ForgeRock as the identity backbone for all CIAM operations. The `company_realm` hosts service accounts used by internal services. Two distinct auth flows exist: inbound requests (e.g., bds-demo v1–v5) use JWT Bearer token validation — the service receives a token and ForgeRock validates it against the realm. Outbound service-to-service calls use `client_credentials` grant — the service calls `fr-ig.humana.com` to obtain an access token before calling downstream APIs. The Security Admin API handles full user lifecycle: create, update, revoke, reset, and info lookups. `xiam-waa` owns this lifecycle management layer end-to-end.

## Core Concepts

- **Realm**: An isolated identity domain. `company_realm` is the service account realm; misconfiguring the realm in a token request returns 401 with no helpful error.
- **OAuth2 Client Credentials Grant**: Machine-to-machine flow — no user involved. Client ID + secret exchanged for an access token at the token endpoint.
- **JWT Bearer Validation**: Inbound tokens are validated by ForgeRock against the issuer, audience, and signature. The service trusts ForgeRock's decision.
- **Access Token**: Short-lived opaque or JWT token scoped to specific operations. Passed as `Authorization: Bearer <token>`.
- **Security Admin API**: ForgeRock's REST API for user lifecycle — not OAuth, but an administrative HTTP API requiring admin credentials or a privileged token.
- **Authentication Tree / Journey**: ForgeRock's flow-based auth configuration. Determines what happens when a credential is presented. Changes here affect all services silently.
- **Token Endpoint**: `https://fr-ig.humana.com/oauth2/company_realm/access_token` — the single entry point for all token acquisition.

## Key Patterns & Code

### 1. Client Credentials Token Acquisition (outbound)
```java
// Build form body for client_credentials grant
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://fr-ig.humana.com/oauth2/company_realm/access_token"))
    .header("Content-Type", "application/x-www-form-urlencoded")
    .POST(HttpRequest.BodyPublishers.ofString(
        "grant_type=client_credentials" +
        "&client_id=" + clientId +
        "&client_secret=" + clientSecret +
        "&scope=openid profile"
    ))
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
String accessToken = parseAccessToken(response.body()); // extract from JSON
```

### 2. JWT Bearer Validation (inbound — Spring Security)
```java
@Configuration
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.oauth2ResourceServer(oauth2 -> oauth2
            .jwt(jwt -> jwt
                .jwkSetUri("https://fr-ig.humana.com/oauth2/company_realm/connect/jwk_uri")
            )
        );
        return http.build();
    }
}
// ForgeRock publishes JWKS; Spring fetches and caches signing keys automatically.
// Validate 'iss' and 'aud' claims explicitly — ForgeRock won't reject wrong audience by default.
```

### 3. User Create via Security Admin API
```typescript
async function createForgeRockUser(adminToken: string, user: UserPayload) {
  const res = await fetch(
    `https://fr-ig.humana.com/openidm/managed/company_realm_user`,
    {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${adminToken}`,
        'Content-Type': 'application/json',
        'X-OpenIDM-Username': 'anonymous', // required header even with bearer
      },
      body: JSON.stringify({
        userName: user.email,
        givenName: user.firstName,
        sn: user.lastName,
        mail: user.email,
        password: user.tempPassword,
      }),
    }
  );
  if (!res.ok) throw new Error(`ForgeRock user create failed: ${res.status}`);
  return res.json();
}
```

### 4. Token Caching Pattern (avoid hammering the token endpoint)
```java
@Component
public class ForgeRockTokenCache {
    private String cachedToken;
    private Instant expiry;

    public synchronized String getToken() {
        if (cachedToken == null || Instant.now().isAfter(expiry.minusSeconds(30))) {
            TokenResponse resp = fetchNewToken(); // calls client_credentials endpoint
            cachedToken = resp.accessToken();
            expiry = Instant.now().plusSeconds(resp.expiresIn());
        }
        return cachedToken;
    }
}
// Always subtract 30s buffer from expiry — clock skew and network latency will cause
// intermittent 401s if you cache to the exact expiry second.
```

### 5. User Revoke / Disable
```typescript
async function revokeUser(adminToken: string, userId: string) {
  // Patch sets accountStatus to inactive — not a delete
  await fetch(
    `https://fr-ig.humana.com/openidm/managed/company_realm_user/${userId}`,
    {
      method: 'PATCH',
      headers: { 'Authorization': `Bearer ${adminToken}`, 'Content-Type': 'application/json' },
      body: JSON.stringify([{ operation: 'replace', field: 'accountStatus', value: 'inactive' }]),
    }
  );
}
```

## Common Pitfalls

1. **Wrong realm in token request.** Hitting `/oauth2/root/access_token` instead of `/oauth2/company_realm/access_token` returns 401. No error message tells you the realm is wrong. Always parameterize the realm and verify in non-prod first.

2. **Not caching tokens.** Calling the token endpoint on every outbound request will get your client rate-limited or blocked. ForgeRock throttles aggressively. Cache with a 30s buffer before expiry.

3. **Trusting token validation without checking `aud` claim.** ForgeRock issues tokens; it does not automatically enforce audience on resource servers. If you skip `aud` validation in your JWT filter, any valid ForgeRock token for any service can call your API. Set `spring.security.oauth2.resourceserver.jwt.audiences` explicitly.

4. **Using delete instead of revoke for user lifecycle.** Deleting a ForgeRock user destroys audit history and can orphan records in downstream systems. The correct pattern is to set `accountStatus: inactive` via PATCH. `xiam-waa` uses this pattern — match it.

5. **Ignoring `X-OpenIDM-Username` header on Admin API calls.** The Security Admin API requires this header even when authenticating via Bearer token. Omitting it returns 403 with a misleading "Unauthorized" message, not a missing-header message.

## Quick Reference

**Token endpoint:**
`POST https://fr-ig.humana.com/oauth2/company_realm/access_token`

**JWKS URI:**
`GET https://fr-ig.humana.com/oauth2/company_realm/connect/jwk_uri`

**User lifecycle base URL:**
`https://fr-ig.humana.com/openidm/managed/company_realm_user`

**Key Admin API operations:**
- Create user: `POST /openidm/managed/company_realm_user`
- Get user info: `GET /openidm/managed/company_realm_user/{id}`
- Update user: `PATCH /openidm/managed/company_realm_user/{id}`
- Revoke user: `PATCH` with `accountStatus: inactive`
- Reset password: `POST /openidm/managed/company_realm_user/{id}?_action=resetPassword`

**Required headers for Admin API:**
- `Authorization: Bearer <adminToken>`
- `Content-Type: application/json`
- `X-OpenIDM-Username: anonymous`

**Grant types in use:**
- Inbound validation: `jwt-bearer` (ForgeRock validates)
- Outbound service calls: `client_credentials`

**Spring config keys:**
- `spring.security.oauth2.resourceserver.jwt.jwk-set-uri`
- `spring.security.oauth2.resourceserver.jwt.audiences`
- `spring.security.oauth2.resourceserver.jwt.issuer-uri`

## Practice Questions

1. **Conceptual (Developer):** A new microservice needs to call a downstream Humana DHP API. Which OAuth2 grant type should it use, and what credentials does it need? Trace the full token acquisition call.

2. **Practical (Developer):** Your service is intermittently getting 401s on outbound calls even though credentials are correct. What is the most likely cause, and how do you fix it without changing the ForgeRock config?

3. **Conceptual (Architect):** Why does Humana DHP use two different auth flows (JWT Bearer for inbound, client_credentials for outbound) rather than one unified flow? What would break if you used client_credentials for inbound validation too?

4. **Practical (Developer):** You need to deactivate a compromised service account in `company_realm`. Write the PATCH call. Why should you not use DELETE?

5. **Architect perspective:** `xiam-waa` owns the ForgeRock user lifecycle. A new service wants to create users directly. What are the risks of bypassing `xiam-waa` and calling the Security Admin API directly? What governance mechanism would you add to prevent it?
