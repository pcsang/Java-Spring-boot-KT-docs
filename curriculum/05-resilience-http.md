# Resilience & HTTP Clients

---

## Resilience4j

### Why do we use it?
Prevents cascade failures — if Provider Directory Search is slow or down, a circuit breaker stops sending requests after a threshold of failures (fail-fast), returning errors immediately instead of piling up threads waiting for timeouts that would starve the entire service. Retry handles transient network blips automatically.

**vs alternatives:**
- **Hystrix (Netflix OSS)**: was the standard until 2018; now in maintenance mode. Thread-pool isolation model uses one thread pool per downstream — adds thread context switching overhead. Resilience4j uses a semaphore model (no extra threads).
- **Manual try/catch + retry loop**: you implement state machine (closed → open → half-open), metrics, event publishing, and timeout math by hand. Error-prone and untestable.
- **Polly (.NET equivalent)**: .NET library; Resilience4j is the direct JVM counterpart in design philosophy.

### How do we use it?
Config in `application.yaml`:
```yaml
resilience4j:
  circuitbreaker:
    instances:
      externalServiceProviderDirectorySearch:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: "${DHP_PROVIDER_SVC_PDS_SLIDING_WINDOW_SIZE}"
        failureRateThreshold: "${DHP_PROVIDER_SVC_PDS_FAILURE_RATE_THRESHOLD}"
        waitDurationInOpenState: "${DHP_PROVIDER_SVC_PDS_WAIT_DURATION_IN_OPEN}"
  retry:
    instances:
      externalServiceProviderDirectorySearch:
        retry-disabled: true      # first call not counted as an attempt
        maxAttempts: "${DHP_PROVIDER_SVC_PDS_RETRY_MAX_ATTEMPTS}"
        waitDuration: "${DHP_PROVIDER_SVC_PDS_RETRY_WAIT_DURATION}"
```
Annotate service methods: `@CircuitBreaker(name = "externalServiceProviderDirectorySearch", fallbackMethod = "fallback")`. `@Retry(name = "externalServiceProviderDirectorySearch")`. State transitions: **Closed** (normal) → **Open** (fail-fast, no requests sent) → **Half-Open** (test with limited calls) → back to Closed if recovery confirmed. Recorded exceptions (what triggers the breaker): `WebClientResponseException`, `SocketTimeoutException`, `ReadTimeoutException`.

---

## Project Reactor Netty

### Why do we use it?
High-performance non-blocking HTTP client and server built on Netty's event-loop model. It is the transport layer behind Spring WebFlux's `WebClient`. Handles tens of thousands of concurrent HTTP connections using a handful of threads (event loops), making it ideal for services that fan out to many upstream REST calls simultaneously.

**vs alternatives:**
- **Apache HttpClient**: blocking I/O — one thread per in-flight request. At 1,000 concurrent upstream calls, 1,000 threads are blocked waiting for network I/O.
- **AsyncHttpClient**: also Netty-based, but uses `CompletableFuture` instead of Project Reactor's `Mono`/`Flux`. Doesn't compose into reactive pipelines as cleanly.
- **OkHttp3**: synchronous by default (async via callback); doesn't integrate with Reactor's scheduling model.

### How do we use it?
`WebClient` is the primary API:
```java
WebClient client = WebClient.builder()
    .baseUrl("https://provider-directory.humana.com")
    .defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer " + token)
    .build();

Mono<ProviderResponse> result = client.get()
    .uri("/providers/{id}", providerId)
    .retrieve()
    .onStatus(HttpStatus::is4xxClientError, r -> Mono.error(new ProviderNotFoundException()))
    .bodyToMono(ProviderResponse.class)
    .timeout(Duration.ofSeconds(10));
```
`ConnectionProvider` for connection pool tuning: `maxConnections`, `pendingAcquireTimeout`. TLS via `SslContext` from Netty's `SslContextBuilder`. bds-provider fans out 13 REST clients in parallel using `Mono.zip(...)` or `Flux.merge(...)`.

---

## AsyncHttpClient

### Why do we use it?
Async HTTP client built on Netty that predates Spring's `WebClient`. Used in bds-demo and bds-assessment where it was adopted before WebClient became the standard. The existing code works correctly — there was no compelling reason to migrate it.

**vs WebClient:** Both use Netty under the hood. `AsyncHttpClient` uses `ListenableFuture`/`CompletableFuture`; `WebClient` uses `Mono`/`Flux`. For new reactive code, `WebClient` is preferred. `AsyncHttpClient` is fine for non-reactive code paths where `CompletableFuture` fits better.

### How do we use it?
```java
AsyncHttpClient client = Dsl.asyncHttpClient(
    config().setConnectTimeout(5000).setReadTimeout(10000)
);

ListenableFuture<Response> future = client
    .prepareGet("https://demographics.internal/members/" + memberId)
    .addHeader("Authorization", "Bearer " + token)
    .execute();

Response response = future.get(); // or toCompletableFuture().thenApply(...)
```
Config options: `maxConnections`, `connectionTtl`, `requestTimeout`. The client instance is a singleton Spring bean — thread-safe and reused across requests.

---

## OkHttp3

### Why do we use it?
Square's HTTP client with a clean, intuitive API, transparent GZIP, efficient connection pooling, and a powerful `Interceptor` API for adding headers, logging, or auth to every request. bds-otp uses it for specific downstream calls where a simple, synchronous client fits the imperative code path better than WebClient's reactive chains.

**vs alternatives:**
- **WebClient**: reactive; excellent for non-blocking composition but adds complexity in otherwise imperative service methods.
- **Apache HttpClient**: older, more verbose API; OkHttp3 is cleaner and has better defaults.
- **RestTemplate (deprecated)**: synchronous Spring client; deprecated in favor of WebClient, but OkHttp3 can serve the same role without the Spring deprecation concern.

### How do we use it?
```java
OkHttpClient client = new OkHttpClient.Builder()
    .connectTimeout(30, TimeUnit.SECONDS)
    .readTimeout(10, TimeUnit.SECONDS)
    .addInterceptor(chain -> {
        Request authenticated = chain.request().newBuilder()
            .header("Authorization", "Bearer " + tokenProvider.getToken())
            .build();
        return chain.proceed(authenticated);
    })
    .build();

Request request = new Request.Builder()
    .url("https://lite-login.humana.com/auth")
    .post(RequestBody.create(payload, MediaType.parse("application/json")))
    .build();

try (Response response = client.newCall(request).execute()) {
    return objectMapper.readValue(response.body().string(), AuthResponse.class);
}
```
The `Interceptor` pattern avoids repeating auth header logic across every call site.

---

## Apache HttpComponents HttpClient

### Why do we use it?
The Java standard for synchronous HTTP since 2002. Extremely configurable — custom retry strategies, connection managers, proxy settings, and TLS configuration. bds-provider uses it for legacy integration points (EPSS, PFP) that predate the reactive migration.

**vs alternatives:**
- **WebClient**: non-blocking; excellent for reactive chains but adds complexity for simple, synchronous RPC calls.
- **OkHttp3**: cleaner API; less configurable at the connection-management level.
- **RestTemplate (Spring)**: wraps HttpClient or OkHttp; deprecated in Spring 6. The underlying HttpClient is still relevant.

### How do we use it?
```java
CloseableHttpClient client = HttpClients.custom()
    .setConnectionManager(
        PoolingHttpClientConnectionManager.create(
            RegistryBuilder.<ConnectionSocketFactory>create()
                .register("https", SSLConnectionSocketFactory.getSystemSocketFactory())
                .build()
        )
    )
    .setDefaultRequestConfig(
        RequestConfig.custom()
            .setConnectTimeout(30_000)
            .setSocketTimeout(10_000)
            .build()
    )
    .build();

HttpGet get = new HttpGet("https://epss.humana.com/v2004/search");
get.addHeader("Authorization", "Bearer " + apiKey);

try (CloseableHttpResponse response = client.execute(get)) {
    return objectMapper.readValue(response.getEntity().getContent(), EpssResponse.class);
}
```
The client is a singleton Spring bean. `PoolingHttpClientConnectionManager` controls max connections per route and total.
