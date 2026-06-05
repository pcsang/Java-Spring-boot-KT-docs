tags:: tech-stack, core, spring-security
alias:: spring-security-lesson

# Spring Security

## Overview
Spring Security is the de-facto security framework for Java/Spring applications. It handles authentication (who are you?), authorization (what can you do?), and cross-cutting concerns like CORS, CSRF, and security headers. It integrates deeply with the Spring context via servlet filters and AOP, making it possible to secure endpoints, methods, and data without polluting business logic.

## Why It's Used Here
Humana DHP services use Spring Security to enforce a multi-layer filter chain: `SecurityHeaderFilter → CredentialsFilter → MemberIdentifierFilter → DHPWebSecurityConfigurer → ResponsePayloadSizeFilter`. Two distinct OAuth2 flows exist — JWT-based resource server validation in `bds-demo` and opaque-token introspection via XIAM/WAA. CORS is configured permissively on `/**` with an HTTP method whitelist, meaning CORS misconfiguration risks are real and need discipline. Each service extends a shared `DHPWebSecurityConfigurer` base, meaning security behavior is inherited and easy to accidentally override silently.

## Core Concepts

- **SecurityFilterChain** — ordered chain of servlet filters; every request passes through all matching filters before hitting controllers.
- **AuthenticationManager** — delegates to one or more `AuthenticationProvider` instances to verify credentials and produce an `Authentication` object.
- **SecurityContext** — thread-local holder (`SecurityContextHolder`) for the current `Authentication`; downstream code reads from here.
- **OAuth2 Resource Server** — configures the service to validate incoming Bearer tokens, either by JWT signature/claims or by introspecting opaque tokens against an authorization server.
- **GrantedAuthority** — the unit of authorization; roles/scopes become `GrantedAuthority` objects and drive `@PreAuthorize` / `hasAuthority()` checks.
- **OncePerRequestFilter** — base class for custom filters that guarantees single execution per request, even across forward/include dispatch.
- **ExceptionTranslationFilter** — converts `AccessDeniedException` and `AuthenticationException` into HTTP 403/401 responses; sits late in the chain.

## Key Patterns & Code

**1. Custom SecurityFilterChain with ordered custom filters**
```java
@Configuration
@EnableWebSecurity
public class DHPWebSecurityConfigurer {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .addFilterBefore(new SecurityHeaderFilter(), UsernamePasswordAuthenticationFilter.class)
            .addFilterBefore(new CredentialsFilter(credentialsService), SecurityHeaderFilter.class)
            .addFilterAfter(new MemberIdentifierFilter(), CredentialsFilter.class)
            .addFilterAfter(new ResponsePayloadSizeFilter(), MemberIdentifierFilter.class)
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .anyRequest().authenticated()
            );
        return http.build();
    }
}
```

**2. JWT OAuth2 resource server (bds-demo)**
```java
http.oauth2ResourceServer(oauth2 -> oauth2
    .jwt(jwt -> jwt
        .decoder(NimbusJwtDecoder.withJwkSetUri(jwkSetUri).build())
        .jwtAuthenticationConverter(jwtAuthenticationConverter())
    )
);

@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {
    JwtGrantedAuthoritiesConverter conv = new JwtGrantedAuthoritiesConverter();
    conv.setAuthorityPrefix("SCOPE_");
    conv.setAuthoritiesClaimName("scope");
    JwtAuthenticationConverter jwtConv = new JwtAuthenticationConverter();
    jwtConv.setJwtGrantedAuthoritiesConverter(conv);
    return jwtConv;
}
```

**3. Opaque token introspection (xiam-waa)**
```java
http.oauth2ResourceServer(oauth2 -> oauth2
    .opaqueToken(opaque -> opaque
        .introspectionUri(introspectionUri)
        .introspectionClientCredentials(clientId, clientSecret)
    )
);
// Custom introspector to map proprietary claims to authorities
@Bean
OpaqueTokenIntrospector xiamIntrospector() {
    return token -> {
        OAuth2AuthenticatedPrincipal principal =
            new NimbusOpaqueTokenIntrospector(introspectionUri, clientId, clientSecret)
                .introspect(token);
        // map xiam-specific attributes to GrantedAuthority list
        List<GrantedAuthority> authorities = extractXiamRoles(principal.getAttributes());
        return new DefaultOAuth2AuthenticatedPrincipal(
            principal.getName(), principal.getAttributes(), authorities);
    };
}
```

**4. CORS configuration with method whitelist**
```java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOriginPatterns(List.of("*"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("*"));
    config.setAllowCredentials(true);
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    return source;
}

http.cors(cors -> cors.configurationSource(corsConfigurationSource()));
```

**5. Method-level security with @PreAuthorize**
```java
@EnableMethodSecurity
@Configuration
public class MethodSecurityConfig {}

@GetMapping("/member/{id}")
@PreAuthorize("hasAuthority('SCOPE_member:read') and #id == authentication.name")
public MemberDto getMember(@PathVariable String id) { ... }
```

## Common Pitfalls

- **Silent filter order mistakes** — `addFilterBefore`/`addFilterAfter` positions are relative to Spring Security's own filter classes. Getting the anchor wrong silently reorders your chain without errors. Always verify order by enabling `logging.level.org.springframework.security=DEBUG` and checking the printed filter chain.

- **Overriding inherited security config without calling super** — when extending `DHPWebSecurityConfigurer`, redefining `filterChain()` without delegating drops all base-class filters (security headers, credential checks). Consequence: auth bypasses in production. Prefer composition over inheritance; use `@Import` or `@Bean` delegation.

- **Opaque token introspection latency** — every request hits the introspection endpoint synchronously. No caching by default. Under load this becomes a bottleneck and a single point of failure. Add a `CachingOpaqueTokenIntrospector` or configure a short-lived local cache with TTL matching token expiry.

- **CORS `allowCredentials=true` + wildcard origin** — `setAllowedOriginPatterns("*")` with `allowCredentials(true)` is prohibited by spec when using `setAllowedOrigins("*")` but silently accepted with `setAllowedOriginPatterns`. Browsers will still block it. Lock down origins per environment rather than using wildcards in production.

- **SecurityContext not propagated to async threads** — `@Async` methods run in a new thread; `SecurityContextHolder` defaults to `MODE_THREADLOCAL`, so the context is null. Fix: set `SecurityContextHolder.setStrategyName(MODE_INHERITABLETHREADLOCAL)` or use `DelegatingSecurityContextExecutor` explicitly.

## Quick Reference

```
# Annotations
@EnableWebSecurity          — enables Spring Security on @Configuration class
@EnableMethodSecurity       — enables @PreAuthorize, @PostAuthorize, @Secured
@PreAuthorize("expr")       — SpEL expression evaluated before method execution
@PostAuthorize("expr")      — evaluated after, can inspect returnObject

# Key classes
SecurityFilterChain         — replaces WebSecurityConfigurerAdapter (deprecated)
HttpSecurity                — fluent builder for filter chain config
OncePerRequestFilter        — base for custom filters
SecurityContextHolder       — static access to current Authentication
JwtDecoder                  — interface; NimbusJwtDecoder is the standard impl
OpaqueTokenIntrospector     — interface; NimbusOpaqueTokenIntrospector is default

# Config keys (application.yml)
spring.security.oauth2.resourceserver.jwt.jwk-set-uri
spring.security.oauth2.resourceserver.opaquetoken.introspection-uri
spring.security.oauth2.resourceserver.opaquetoken.client-id
spring.security.oauth2.resourceserver.opaquetoken.client-secret

# Debug
logging.level.org.springframework.security=DEBUG   — prints filter chain + decisions
logging.level.org.springframework.security.web.FilterChainProxy=DEBUG
```

## Practice Questions

1. **Conceptual (Developer)** — The `CredentialsFilter` runs before `MemberIdentifierFilter` in the DHP chain. What breaks if their order is swapped, and how does Spring Security let you detect this without deploying?

2. **Practical (Developer)** — `bds-demo` uses JWT; `xiam-waa` uses opaque token introspection. Write the minimal `SecurityFilterChain` bean that switches strategy based on a `dhp.auth.mode` property without duplicating the rest of the HTTP security config.

3. **Conceptual (Architect)** — Opaque token introspection adds a network call per request. Describe a caching strategy that preserves security guarantees (token revocation honored within N seconds) while reducing introspection endpoint load by >80%.

4. **Practical (Developer)** — The current CORS config uses `allowedOriginPatterns("*")` with `allowCredentials(true)`. A new browser-based client from `app.humana.com` needs cookies. What exact change do you make, and what do you remove to comply with the CORS spec?

5. **Conceptual (Architect)** — An `@Async` service method reads `SecurityContextHolder.getContext().getAuthentication()` and returns null in production under load but works in tests. Identify the root cause, the correct fix, and one alternative architectural approach that avoids thread-local security context entirely.
