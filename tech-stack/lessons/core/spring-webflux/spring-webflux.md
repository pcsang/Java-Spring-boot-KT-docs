tags:: tech-stack, core, spring-webflux
alias:: spring-webflux-lesson

# Spring WebFlux

## Overview
Spring WebFlux is Spring's reactive web framework built on Project Reactor. It replaces the thread-per-request model of Spring MVC with an event-loop model using non-blocking I/O. Instead of blocking a thread while waiting for a database or HTTP response, WebFlux suspends the work and resumes it when data arrives. This allows a small thread pool to handle thousands of concurrent connections — critical when your service is mostly waiting on downstream APIs.

## Why It's Used Here
bds-we and xiam-waa use WebFlux with WebClient to call ForgeRock (token validation), Core API, CenterWell, and PlainID. These calls are I/O-bound and often happen in parallel. With Spring MVC + RestTemplate, each downstream call blocks a thread for 100–500ms. With WebFlux + WebClient, the same thread handles other requests during that wait. bds-demo mixes Spring MVC and WebFlux — a known footgun (blocking code inside reactive chains will deadlock). The primary reactive types are `Mono<T>` (0 or 1 item) and `Flux<T>` (0 to N items).

## Core Concepts

- **Mono<T>** — A reactive stream that emits at most one item, then completes or errors. Used for single-result operations like HTTP calls or DB lookups.
- **Flux<T>** — A reactive stream that emits zero or more items. Used for collections, paginated results, or streaming data.
- **Operator** — A method on Mono/Flux that transforms, filters, or composes streams (e.g., `map`, `flatMap`, `filter`, `zipWith`).
- **Scheduler** — Controls which thread executes a reactive pipeline. `Schedulers.boundedElastic()` is the escape hatch for blocking code.
- **Backpressure** — A signal from the consumer to the producer to slow down. Flux respects backpressure; most HTTP use cases don't need to think about it explicitly.
- **Cold vs Hot publisher** — Cold: each subscriber gets its own stream (most Mono/Flux). Hot: all subscribers share the same stream (e.g., a shared WebSocket feed).
- **Subscription** — Nothing executes until something subscribes. Controllers subscribe automatically; in services, always return the Mono/Flux rather than subscribing manually.

## Key Patterns & Code

**1. WebClient — parallel downstream calls with zipWith**
```java
Mono<TokenInfo> token = forgeRockClient.validateToken(bearerToken);
Mono<UserProfile> profile = coreApiClient.getProfile(userId);

return token.zipWith(profile)
    .map(tuple -> buildResponse(tuple.getT1(), tuple.getT2()));
```

**2. Fallback on error with onErrorResume**
```java
return plainIdClient.checkPermission(userId, resource)
    .onErrorResume(WebClientResponseException.class, ex -> {
        log.warn("PlainID unavailable, defaulting to deny: {}", ex.getStatusCode());
        return Mono.just(PermissionResult.DENY);
    });
```

**3. Conditional branching with switchIfEmpty**
```java
return coreApiClient.findUser(email)
    .switchIfEmpty(Mono.error(new UserNotFoundException(email)))
    .flatMap(user -> enrichWithCenterWellData(user));
```

**4. Chaining sequential calls with flatMap**
```java
return forgeRockClient.getToken(clientCredentials)
    .flatMap(token -> centerWellClient.fetchClaims(token.getAccessToken()))
    .map(claims -> ClaimsResponse.from(claims));
```

**5. WebClient setup with default headers and timeout**
```java
WebClient client = WebClient.builder()
    .baseUrl(properties.getForgeRockBaseUrl())
    .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
    .filter(ExchangeFilterFunctions.basicAuthentication(clientId, clientSecret))
    .clientConnector(new ReactorClientHttpConnector(HttpClient.create()
        .responseTimeout(Duration.ofSeconds(5))))
    .build();
```

## Common Pitfalls

**1. Blocking inside a reactive chain.**
Calling `restTemplate.getForObject()`, `Thread.sleep()`, or any `.block()` inside a `flatMap` or `map` ties up an event-loop thread and can cause a full deadlock under load. Move blocking code to `Schedulers.boundedElastic()` via `subscribeOn`, or replace with WebClient.

**2. Mixing Spring MVC and WebFlux incorrectly (bds-demo pattern).**
A Spring MVC controller that calls a WebFlux service method and does `.block()` will deadlock if the downstream code also uses a non-blocking driver. The safe boundary: MVC controllers must not call `.block()` on reactive chains that use non-blocking I/O. Either convert the controller to WebFlux or keep the entire call chain blocking.

**3. Not subscribing — silently dropped work.**
In a service method, writing `mono.doOnNext(repo::save)` without returning the Mono means nothing executes. If you return `void` from a service, call `.subscribe()` explicitly and handle errors — but prefer returning `Mono<Void>` to the caller.

**4. Using map instead of flatMap for async operations.**
`map` is for synchronous transformations. Returning a `Mono<T>` inside `map` gives you `Mono<Mono<T>>`. Always use `flatMap` when the transformation itself returns a reactive type.

**5. Ignoring context propagation for MDC/tracing.**
Reactive pipelines switch threads. `MDC.put(...)` in one operator may not be visible downstream. Use `contextWrite` and `Hooks.onEachOperator` with a tracing library (Micrometer, Sleuth) to propagate trace IDs across thread boundaries.

## Quick Reference

```
// Types
Mono<T>                      — 0..1 async result
Flux<T>                      — 0..N async stream

// Transformation
.map(fn)                     — sync transform
.flatMap(fn)                 — async transform (fn returns Mono/Flux)
.flatMapMany(fn)             — Mono → Flux

// Control flow
.switchIfEmpty(fallback)     — if empty, use fallback Mono
.defaultIfEmpty(value)       — if empty, emit value
.filter(predicate)           — drop items not matching

// Error handling
.onErrorResume(ex, fn)       — recover with fallback Mono
.onErrorReturn(value)        — recover with static value
.doOnError(fn)               — side-effect on error, rethrows

// Combining
.zipWith(other)              — combine two Monos into Tuple2
Mono.zip(m1, m2, m3)        — combine 3+ Monos
.mergeWith(flux)             — merge two Flux streams

// Side effects (don't mutate pipeline state here)
.doOnNext(fn)
.doOnSuccess(fn)
.doFinally(fn)

// Blocking (avoid in reactive chains)
.block()
.blockOptional()

// Threading
.subscribeOn(Schedulers.boundedElastic())   — move subscription to another pool
.publishOn(Schedulers.parallel())           — switch downstream execution thread

// WebClient
WebClient.builder().baseUrl(...).build()
.get().uri(...).retrieve().bodyToMono(T.class)
.post().uri(...).bodyValue(body).retrieve().bodyToMono(T.class)

// Annotations
@RestController              — works with both MVC and WebFlux
RouterFunction<ServerResponse>  — functional endpoint alternative
```

## Practice Questions

1. **Developer — Debugging:** A WebFlux service call to ForgeRock works in isolation but hangs under load. What two things do you check first, and why?

2. **Developer — Implementation:** You need to call PlainID and Core API in parallel and combine their results. Write the Mono chain. What happens if PlainID returns a 503?

3. **Architect — Design:** bds-demo mixes Spring MVC and WebFlux. Under what specific conditions does this cause a deadlock? What is the safest migration strategy if a full rewrite is not possible?

4. **Developer — Debugging:** You add `MDC.put("traceId", id)` at the start of a WebFlux request handler but it's missing in logs from a downstream flatMap. Why, and how do you fix it?

5. **Developer — Conceptual:** Explain the difference between `switchIfEmpty` and `defaultIfEmpty`. Give one realistic use case from the ForgeRock/Core API integration where each is the right choice.
