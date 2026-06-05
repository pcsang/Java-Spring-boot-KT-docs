tags:: tech-stack, core, oauth2-jwt
alias:: oauth2-jwt-lesson

# OAuth2 with JWT Bearer Tokens

## Overview
OAuth2 is an authorization framework that lets services obtain delegated access without sharing credentials. JWTs (JSON Web Tokens) encode claims as signed, self-contained tokens — the resource server validates them locally without calling the auth server on every request. This eliminates network round-trips, enables stateless scaling, and makes token introspection unnecessary for most flows. The tradeoff: revocation is hard since tokens are valid until expiry.

## Why It's Used Here
Humana DHP uses ForgeRock's `company_realm` to issue JWT Bearer tokens for service-to-service calls. Spring Security's OAuth2 resource server validates these tokens via JWK Set URI — fetching ForgeRock's public keys and verifying signatures locally. The `AccessTokenManager` pattern caches tokens client-side to avoid hammering ForgeRock's `/token` endpoint on every outbound call. In `bds-we`, a dual-realm pattern separates concerns: Azure AD validates inbound requests (from external clients), while ForgeRock tokens are used for outbound calls to Core API — two distinct trust boundaries in one service.

## Core Concepts

- **JWT Structure**: Three base64url-encoded parts — header (alg, kid), payload (claims), signature. Validated without server state.
- **JWK Set (JWKS)**: Public key set published by the auth server. Resource servers fetch this to verify token signatures.
- **Client Credentials Flow**: Service-to-service OAuth2 grant. No user involvement — exchange `client_id`/`client_secret` for an access token.
- **Resource Server**: The API that accepts and validates tokens. In Spring, `@EnableWebSecurity` + `oauth2ResourceServer()` DSL handles this.
- **Token Claims**: `iss` (issuer), `sub` (subject), `aud` (audience), `exp` (expiry), `scope`. All verified during validation.
- **Token Caching**: Client-side cache keyed on token expiry (`exp - buffer`). Avoids re-fetching until near-expiry.
- **Dual Realm Pattern**: Same service trusts tokens from two issuers for different directions of traffic (inbound vs outbound).

## Key Patterns & Code

**1. Spring Resource Server — ForgeRock JWT validation**
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Value("${spring.security.oauth2.resourceserver.jwt.jwk-set-uri}")
    private String jwkSetUri;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwkSetUri(jwkSetUri))
            );
        return http.build();
    }
}
```
`application.yml`:
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          jwk-set-uri: https://forgerock.humana.com/oauth2/company_realm/connect/jwk_uri
          issuer-uri: https://forgerock.humana.com/oauth2/company_realm
```

**2. AccessTokenManager — cached client credentials token**
```java
@Component
public class AccessTokenManager {

    private final OAuth2AuthorizedClientManager clientManager;
    private volatile OAuth2AccessToken cachedToken;

    public String getToken() {
        if (isExpired(cachedToken)) {
            cachedToken = fetchNewToken();
        }
        return cachedToken.getTokenValue();
    }

    private boolean isExpired(OAuth2AccessToken token) {
        if (token == null) return true;
        Instant expiresAt = token.getExpiresAt();
        return expiresAt == null || Instant.now().isAfter(expiresAt.minusSeconds(30));
    }

    private OAuth2AccessToken fetchNewToken() {
        OAuth2AuthorizeRequest request = OAuth2AuthorizeRequest
            .withClientRegistrationId("forgerock-company")
            .principal("service-account")
            .build();
        OAuth2AuthorizedClient client = clientManager.authorize(request);
        return Objects.requireNonNull(client).getAccessToken();
    }
}
```

**3. Dual-realm: validate Azure AD inbound, use ForgeRock outbound**
```java
// SecurityConfig — accept Azure AD JWTs for inbound
.oauth2ResourceServer(oauth2 -> oauth2
    .jwt(jwt -> jwt
        .jwkSetUri("https://login.microsoftonline.com/{tenant}/discovery/v2.0/keys")
    )
)

// RestTemplate / WebClient — attach ForgeRock token for outbound
@Bean
public WebClient coreApiClient(AccessTokenManager tokenManager) {
    return WebClient.builder()
        .baseUrl("https://core-api.humana.com")
        .defaultRequest(req -> req.header(
            HttpHeaders.AUTHORIZATION, "Bearer " + tokenManager.getToken()
        ))
        .build();
}
```

**4. Custom JWT claim validator**
```java
@Bean
public JwtDecoder jwtDecoder() {
    NimbusJwtDecoder decoder = NimbusJwtDecoder
        .withJwkSetUri(jwkSetUri).build();

    OAuth2TokenValidator<Jwt> audienceValidator = token -> {
        List<String> aud = token.getAudience();
        if (aud.contains("dhp-service")) return OAuth2TokenValidatorResult.success();
        return OAuth2TokenValidatorResult.failure(
            new OAuth2Error("invalid_token", "Wrong audience", null)
        );
    };

    decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
        JwtValidators.createDefaultWithIssuer(issuerUri),
        audienceValidator
    ));
    return decoder;
}
```

**5. Client registration config for outbound (application.yml)**
```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          forgerock-company:
            client-id: ${FORGEROCK_CLIENT_ID}
            client-secret: ${FORGEROCK_CLIENT_SECRET}
            authorization-grant-type: client_credentials
            scope: dhp:read dhp:write
        provider:
          forgerock-company:
            token-uri: https://forgerock.humana.com/oauth2/company_realm/access_token
```

## Common Pitfalls

- **Not caching outbound tokens.** Fetching a new token per request hammers the auth server and adds 100–300ms latency per call. Always cache with a 30-second early-expiry buffer like `AccessTokenManager` does.

- **Trusting `exp` without clock skew tolerance.** Distributed services have clock drift. A token expiring at T may be rejected at T+2s on another host. Spring's default validator allows 60s skew — don't tighten it to 0 unless you control all clocks.

- **Audience not validated.** If you skip `aud` claim validation, any JWT from the same issuer works against your service — including tokens minted for other services. Always validate audience explicitly.

- **JWKS cache not refreshed on key rotation.** Spring's `NimbusJwtDecoder` caches JWK sets. When ForgeRock rotates keys, the decoder returns `unknown_kid` errors until the cache clears. Set `jwk-set-cache-refresh-rate` or handle `JwtException` and trigger a manual refresh.

- **Logging token values in error messages.** Caught `JwtException` often includes the raw token string in the message. Never log `exception.getMessage()` directly — scrub or replace with a safe summary.

## Quick Reference

| Item | Value |
|---|---|
| Spring annotation | `@EnableWebSecurity` |
| DSL entry point | `http.oauth2ResourceServer(...)` |
| JWT decoder bean | `NimbusJwtDecoder.withJwkSetUri(uri).build()` |
| Default clock skew | 60 seconds |
| Grant type constant | `AuthorizationGrantType.CLIENT_CREDENTIALS` |
| Token validator chain | `DelegatingOAuth2TokenValidator<Jwt>` |
| Issuer validator | `JwtValidators.createDefaultWithIssuer(issuerUri)` |

**Key config properties:**
- `spring.security.oauth2.resourceserver.jwt.jwk-set-uri`
- `spring.security.oauth2.resourceserver.jwt.issuer-uri`
- `spring.security.oauth2.client.registration.<id>.authorization-grant-type`
- `spring.security.oauth2.client.provider.<id>.token-uri`

## Practice Questions

1. **(Conceptual — Developer)** Why does the resource server not need to call ForgeRock on every request? What does it call, and when?

2. **(Practical — Developer)** The `AccessTokenManager` uses `expiresAt.minusSeconds(30)` as the refresh threshold. What happens if you use `0` instead, and why does the 30-second buffer matter in practice?

3. **(Architect)** `bds-we` trusts Azure AD for inbound and ForgeRock for outbound. Draw the trust boundary. What attack does this dual-realm split prevent that a single-realm setup would not?

4. **(Practical — Developer)** ForgeRock rotates its signing keys. Describe exactly what happens to in-flight requests during rotation and how you would configure Spring to recover automatically.

5. **(Conceptual — Architect)** JWT validation is stateless, but opaque token introspection (used in `xiam-waa`) is stateful. Under what conditions would you choose introspection over JWTs despite the latency cost?
