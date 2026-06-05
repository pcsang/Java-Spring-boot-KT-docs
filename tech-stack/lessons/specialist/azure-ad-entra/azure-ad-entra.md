tags:: tech-stack, specialist, azure-ad-entra
alias:: azure-ad-entra-lesson

# Azure AD (Microsoft Entra ID)

## Overview
Azure AD (now branded Microsoft Entra ID) is Microsoft's cloud identity platform providing OAuth2/OIDC-based authentication and authorization. It issues JWTs (access tokens and ID tokens) that downstream services validate via published JWKS endpoints. For API protection, it operates as an authorization server: clients authenticate against it, receive a bearer token, and present that token to resource servers. It solves federated identity at scale — one identity plane across apps, APIs, and partner systems without managing credentials directly.

## Why It's Used Here
In bds-we, Azure AD is the **inbound authentication boundary**. Frontend clients and partner systems authenticate against Azure AD and send bearer tokens in requests to bds-we. bds-we is configured as an OAuth2 resource server that validates these tokens against Azure AD's JWKS endpoint (`https://login.microsoftonline.com/{tenantId}/discovery/v2.0/keys`).

This is a **dual auth realm** architecture: Azure AD handles inbound trust, but bds-we cannot use that Azure AD token to call the Core API (ForgeRock-protected). So bds-we performs a client credentials grant against ForgeRock to acquire an outbound token. Azure AD and ForgeRock are parallel, non-overlapping identity systems — each owns one leg of the call chain.

## Core Concepts

- **Tenant**: An isolated Azure AD directory. All tokens are scoped to a tenant; the tenant ID appears in the JWKS URL and token `iss` claim.
- **App Registration**: The identity record for an application in Azure AD. Produces a `client_id`; optionally a `client_secret` or certificate for confidential clients.
- **Access Token (JWT)**: A signed JWT Azure AD issues after successful auth. Contains claims: `aud` (audience), `iss` (issuer), `scp` or `roles`, `oid`, `exp`.
- **JWKS Endpoint**: Azure AD publishes public keys here. Resource servers fetch these to verify token signatures without calling Azure AD per request.
- **OAuth2 Resource Server**: A service that accepts and validates bearer tokens but does not issue them. Spring Security's `spring-security-oauth2-resource-server` implements this pattern.
- **Scope vs Role**: `scp` claims appear in delegated (user) tokens; `roles` claims appear in app-only (client credentials) tokens. Mixing them up causes authorization failures.
- **Token Audience (`aud`)**: Must match the App Registration's `Application ID URI` or `client_id`. Mismatched audience = rejected token, even if signature is valid.

## Key Patterns & Code

**1. Spring Boot Resource Server — minimal config**
```yaml
# application.yml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          jwk-set-uri: https://login.microsoftonline.com/${azure.tenant-id}/discovery/v2.0/keys
          issuer-uri: https://login.microsoftonline.com/${azure.tenant-id}/v2.0
```
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(Customizer.withDefaults())
            );
        return http.build();
    }
}
```

**2. Extracting roles/scopes from token claims**
```java
@Component
public class AzureJwtConverter implements Converter<Jwt, AbstractAuthenticationToken> {
    @Override
    public AbstractAuthenticationToken convert(Jwt jwt) {
        Collection<GrantedAuthority> authorities = extractAuthorities(jwt);
        return new JwtAuthenticationToken(jwt, authorities, jwt.getSubject());
    }

    private Collection<GrantedAuthority> extractAuthorities(Jwt jwt) {
        // App-only tokens use "roles"; delegated tokens use "scp"
        List<String> roles = jwt.getClaimAsStringList("roles");
        if (roles == null) {
            String scp = jwt.getClaimAsString("scp");
            roles = scp != null ? Arrays.asList(scp.split(" ")) : List.of();
        }
        return roles.stream()
            .map(r -> new SimpleGrantedAuthority("ROLE_" + r.toUpperCase()))
            .collect(Collectors.toList());
    }
}
```

**3. Validating audience claim explicitly**
```java
@Bean
public JwtDecoder jwtDecoder() {
    NimbusJwtDecoder decoder = NimbusJwtDecoder
        .withJwkSetUri(jwkSetUri)
        .build();
    // Reject tokens not issued for this app
    decoder.setJwtValidator(JwtValidators.createDefaultWithIssuer(issuerUri));
    OAuth2TokenValidator<Jwt> audienceValidator = token -> {
        if (token.getAudience().contains(expectedAudience)) {
            return OAuth2TokenValidatorResult.success();
        }
        return OAuth2TokenValidatorResult.failure(
            new OAuth2Error("invalid_token", "Wrong audience: " + token.getAudience(), null));
    };
    decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
        JwtValidators.createDefaultWithIssuer(issuerUri), audienceValidator));
    return decoder;
}
```

**4. Reading token claims in a controller**
```java
@RestController
public class ExampleController {
    @GetMapping("/api/resource")
    public ResponseEntity<?> getResource(@AuthenticationPrincipal Jwt jwt) {
        String oid = jwt.getClaimAsString("oid");       // object ID — stable user/app identifier
        String preferredName = jwt.getClaimAsString("preferred_username");
        List<String> roles = jwt.getClaimAsStringList("roles");
        // use for audit logging, tenant routing, etc.
        return ResponseEntity.ok(Map.of("caller", oid, "roles", roles));
    }
}
```

**5. Outbound client credentials grant (separate ForgeRock leg)**
```java
// bds-we acquires ForgeRock token independently — Azure AD token is NOT forwarded
@Service
public class ForgeRockTokenClient {
    private final OAuth2AuthorizedClientManager clientManager;

    public String acquireToken() {
        OAuth2AuthorizeRequest request = OAuth2AuthorizeRequest
            .withClientRegistrationId("forgerock")
            .principal("bds-we-service")
            .build();
        OAuth2AuthorizedClient client = clientManager.authorize(request);
        return client.getAccessToken().getTokenValue();
    }
}
```

## Common Pitfalls

- **Wrong audience in token validation.** Azure AD issues tokens for a specific `aud`. If you configure `issuer-uri` but skip audience validation, tokens meant for another app (same tenant) will pass. Always add an explicit audience validator. Consequence: any Azure AD app in your tenant can call your API.

- **Using `scp` claim for app-to-app flows.** Client credentials tokens carry `roles`, not `scp`. If your authorization logic checks `scp` only, machine-to-machine callers will always fail silently with a 403. Check both claim types or enforce the correct flow type at the gate.

- **JWKS cache not refreshed after key rotation.** Spring's `NimbusJwtDecoder` caches JWKS by default. Azure AD rotates keys periodically. If your cache TTL is too long (or you use a custom HttpClient without cache-control), token validation will fail after rotation with a cryptographic error that looks like a bad token. Use Spring's default JWKS caching which respects `Cache-Control` headers.

- **Forwarding the Azure AD token to ForgeRock.** The Azure AD JWT will be rejected by ForgeRock because it was not issued by ForgeRock's authorization server. bds-we must perform its own outbound grant. The two identity systems are independent — never proxy one token into the other.

- **Tenant ID mismatch in multi-tenant confusion.** If the `issuer-uri` is set to a specific tenant but a token arrives from a different tenant (or common endpoint), the issuer validation fails. For single-tenant APIs, lock the issuer. For multi-tenant APIs, you need custom issuer validation logic. Mixing these up opens cross-tenant impersonation risk.

## Quick Reference

- JWKS endpoint: `https://login.microsoftonline.com/{tenantId}/discovery/v2.0/keys`
- Issuer (v2): `https://login.microsoftonline.com/{tenantId}/v2.0`
- OpenID config: `https://login.microsoftonline.com/{tenantId}/v2.0/.well-known/openid-configuration`
- Key JWT claims: `aud`, `iss`, `oid`, `sub`, `exp`, `iat`, `roles`, `scp`, `appid`, `tid`
- Spring Boot dep: `spring-boot-starter-oauth2-resource-server`
- Spring config key: `spring.security.oauth2.resourceserver.jwt.jwk-set-uri`
- Spring config key: `spring.security.oauth2.resourceserver.jwt.issuer-uri`
- Annotation: `@AuthenticationPrincipal Jwt jwt` to access token in controller
- Token decode (CLI): `jwt decode <token>` (via `npm install -g jwt-cli`)
- Azure CLI: `az account get-access-token --resource <app-uri>` to get a test token

## Practice Questions

1. **Conceptual (Developer):** bds-we receives a request with a valid Azure AD token. The token's `aud` claim is the client_id of a different app registration in the same tenant. Should this request succeed? Why or why not, and what config prevents it?

2. **Practical (Developer):** You add a new endpoint `/api/admin` that should only be accessible to callers with the `Admin.Write` role. The API is called machine-to-machine. Write the Spring Security method security annotation and explain which JWT claim carries this role.

3. **Architectural (Architect):** Why does bds-we not forward the inbound Azure AD token to the Core API? What would break if it tried? Describe the dual-realm pattern and where each token's lifetime begins and ends.

4. **Debugging (Developer):** After a weekend, users report 401 errors with the message "Unable to validate JWT signature." No code changed. What is the most likely cause and what is the fix?

5. **Design (Architect/Designer):** A new partner system needs to call bds-we. The partner cannot authenticate against Azure AD — they have their own OAuth2 provider. What are two architectural options for integrating them, and what are the tradeoffs of each?
