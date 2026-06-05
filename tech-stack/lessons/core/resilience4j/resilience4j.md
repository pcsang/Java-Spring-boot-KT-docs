tags:: tech-stack, core, resilience4j
alias:: resilience4j-lesson

# Resilience4j

## Overview
Resilience4j is a fault-tolerance library for Java inspired by Netflix Hystrix. It provides decorators for functional interfaces — retry, circuit breaker, rate limiter, bulkhead, time limiter — that wrap calls to unreliable external services. Unlike Hystrix, it is lightweight (no external dependencies), composable (decorators stack), and integrates directly with Spring Boot via annotations and auto-configuration. The core problem it solves: downstream services fail transiently, and without retry/circuit-breaking logic, a single flaky API causes cascading failures across your microservices.

## Why It's Used Here
In `bds-we`, Resilience4j wraps all outbound calls to CenterWell, Core API (v1/v2/v3), and ForgeRock Auth. Config is standardized via `dhp-resilience-utils` — 3 max attempts, 1000ms fixed wait between retries. The `@Retry` annotation is the primary pattern; `@CircuitBreaker` guards endpoints that degrade under load. ForgeRock token calls use `@RateLimiter` to avoid hitting OAuth throttle limits. Without this, a 5-second Core API timeout would propagate up and time out the caller's caller, crashing the entire request chain.

## Core Concepts

- **Retry**: Re-executes a failed call up to N times with configurable wait strategy (fixed, exponential, random).
- **Circuit Breaker**: Tracks failure rate over a sliding window; opens the circuit (fast-fail) when threshold is exceeded, preventing calls to a known-broken downstream.
- **Rate Limiter**: Limits call throughput to N calls per period; excess calls wait or throw `RequestNotPermitted`.
- **Bulkhead**: Limits concurrent calls (semaphore) or thread pool size to prevent resource exhaustion.
- **Time Limiter**: Wraps async calls with a timeout; cancels the future if it exceeds the limit.
- **Decorator composition**: Each resilience primitive returns a decorated function; they stack — apply CircuitBreaker first, then Retry wraps it, so retries do not count as new circuit-breaker calls.
- **Registry**: Central store for named instances (`RetryRegistry`, `CircuitBreakerRegistry`); config is looked up by name matching the `@Retry(name = "...")` value.

## Key Patterns & Code

**1. Annotation-based retry (Spring Boot)**
```java
@Retry(name = "centerwell-api", fallbackMethod = "centerwellFallback")
@CircuitBreaker(name = "centerwell-api")
public CenterWellResponse fetchMemberData(String memberId) {
    return centerwellClient.getMember(memberId);
}

private CenterWellResponse centerwellFallback(String memberId, Exception ex) {
    log.warn("CenterWell unavailable for member {}: {}", memberId, ex.getMessage());
    return CenterWellResponse.empty();
}
```

**2. application.yml config matching dhp-resilience-utils defaults**
```yaml
resilience4j:
  retry:
    instances:
      centerwell-api:
        max-attempts: 3
        wait-duration: 1000ms
        retry-exceptions:
          - org.springframework.web.client.HttpServerErrorException
          - java.net.SocketTimeoutException
        ignore-exceptions:
          - org.springframework.web.client.HttpClientErrorException
  circuit-breaker:
    instances:
      centerwell-api:
        sliding-window-size: 10
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 3
```

**3. Programmatic decoration for non-Spring code**
```java
RetryConfig config = RetryConfig.custom()
    .maxAttempts(3)
    .waitDuration(Duration.ofMillis(1000))
    .retryOnException(e -> e instanceof SocketTimeoutException)
    .build();

Retry retry = Retry.of("forgerock-auth", config);

CheckedFunction0<TokenResponse> decorated = Retry.decorateCheckedSupplier(
    retry, () -> forgeRockClient.getToken(clientId, clientSecret)
);

TokenResponse token = Try.of(decorated)
    .getOrElseThrow(ex -> new AuthException("ForgeRock unavailable", ex));
```

**4. Rate limiter for OAuth token endpoints**
```java
@RateLimiter(name = "forgerock-token", fallbackMethod = "tokenRateLimitFallback")
public TokenResponse refreshToken(String refreshToken) {
    return forgeRockClient.refreshToken(refreshToken);
}
```
```yaml
resilience4j:
  rate-limiter:
    instances:
      forgerock-token:
        limit-for-period: 10
        limit-refresh-period: 1s
        timeout-duration: 500ms
```

**5. Stacking decorators programmatically (correct order)**
```java
// Correct: CircuitBreaker outermost, Retry wraps it
// A retry does NOT count as a new CB call
Supplier<Response> supplier = CircuitBreaker.decorateSupplier(cb,
    () -> coreApiClient.getPolicy(policyId));
supplier = Retry.decorateSupplier(retry, supplier);
Response response = supplier.get();
```

## Common Pitfalls

- **Retrying on 4xx errors**: Retrying `HttpClientErrorException` (400, 401, 404) wastes time and hits rate limits. Always add 4xx to `ignore-exceptions`. The retry will never fix a bad request.

- **Wrong decorator order**: If you wrap CircuitBreaker inside Retry, each retry attempt registers as a separate call in the CB window — three failed retries trips the breaker after one logical failure. Always let CircuitBreaker be the outermost decorator.

- **Missing fallback method signature**: The fallback method must accept all original parameters plus the exception as the last argument, with the same return type. A mismatch silently fails to wire and throws `NoSuchMethodException` at runtime.

- **Not distinguishing transient vs permanent failures**: Using a broad `Exception` in `retry-exceptions` causes retries on `NullPointerException`, `IllegalArgumentException`, etc. — retrying bugs. Be explicit: retry only on I/O and server errors.

- **Circuit breaker window too small in low-traffic services**: A `sliding-window-size: 5` on an endpoint called twice per minute means one failure is a 50% failure rate and trips the breaker. Size the window to match realistic call volume — use a time-based window (`sliding-window-type: TIME_BASED`) in low-traffic cases.

## Quick Reference

```
# Annotations
@Retry(name = "...", fallbackMethod = "...")
@CircuitBreaker(name = "...", fallbackMethod = "...")
@RateLimiter(name = "...", fallbackMethod = "...")
@Bulkhead(name = "...", type = Bulkhead.Type.SEMAPHORE)
@TimeLimiter(name = "...")

# Config keys (under resilience4j.retry.instances.<name>)
max-attempts
wait-duration
retry-exceptions
ignore-exceptions
exponential-backoff-multiplier

# Config keys (under resilience4j.circuit-breaker.instances.<name>)
sliding-window-size
sliding-window-type        # COUNT_BASED | TIME_BASED
failure-rate-threshold     # percentage
wait-duration-in-open-state
permitted-number-of-calls-in-half-open-state

# Config keys (under resilience4j.rate-limiter.instances.<name>)
limit-for-period
limit-refresh-period
timeout-duration

# Registries (Spring beans, inject directly)
RetryRegistry, CircuitBreakerRegistry, RateLimiterRegistry

# Events (for metrics/logging)
retry.getEventPublisher().onRetry(e -> log.warn(...))
circuitBreaker.getEventPublisher().onStateTransition(e -> log.error(...))

# Actuator endpoints (if enabled)
GET /actuator/retries
GET /actuator/circuitbreakers
GET /actuator/circuitbreakerevents/{name}
```

## Practice Questions

1. **Conceptual (Developer)**: The `centerwell-api` retry is configured with 3 attempts and 1000ms wait. A Core API call fails with a 503 at attempt 1 and 2, then succeeds at attempt 3. How many times does `RetryEvent` fire, and which types (RETRY vs SUCCESS)?

2. **Practical (Developer)**: You add `@Retry` and `@CircuitBreaker` to the same method using annotation stacking. After 6 consecutive failures, the circuit opens. On the 7th call (before the open-state timeout expires), does Resilience4j attempt a retry? Why or why not?

3. **Practical (Developer)**: A fallback method for a `@CircuitBreaker` on a method returning `Mono<Response>` (reactive) keeps silently failing to wire. What is the most likely cause, and what is the exact signature requirement?

4. **Architectural (Architect)**: `dhp-resilience-utils` centralizes retry configuration. What is the risk of sharing one named instance (e.g., `"core-api"`) across three different callers (v1, v2, v3) versus giving each caller its own named instance? What metric behavior diverges?

5. **Operational (Designer/Architect)**: The circuit breaker for ForgeRock Auth opens during a token outage. Downstream services start returning fallback empty responses instead of 401s. What UX impact do callers experience, and how would you design the fallback to make the degradation visible (not silent)?
