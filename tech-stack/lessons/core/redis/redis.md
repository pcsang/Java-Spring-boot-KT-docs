tags:: tech-stack, core, redis
alias:: redis-lesson

# Redis

## Overview
Redis is an in-memory data structure store used as a cache, message broker, and database. It solves the latency problem of repeated expensive operations — DB queries, HTTP calls, token fetches — by keeping results in RAM with optional TTL expiry. It matters because it's the difference between a 200ms response and a 5ms response at scale, and because centralized caching works across multiple app instances where local caches diverge.

## Why It's Used Here
Both `bds-demo` and `xiam-waa` use Redis through the Jedis client with Spring's `RedisCacheManager`. Three connection modes are configured: standalone (dev), SSL (prod), and pooled (high-throughput). The two primary use cases are OAuth2 access token caching via `AccessTokenManager` — avoiding redundant token fetches from identity providers — and application-level data caching via `@Cacheable`. `xiam-waa` goes further with a warm-up pattern: on startup it pre-seeds the cache from mock JSON files so the first real request hits cache, not the backing service.

## Core Concepts
- **Key-Value Store**: Every entry is a string key mapped to a typed value (string, hash, list, set, sorted set).
- **TTL (Time to Live)**: Keys auto-expire after a set duration. Critical for token caches — stale tokens cause auth failures.
- **Eviction Policy**: When memory is full, Redis evicts keys by policy (`allkeys-lru`, `volatile-lru`, etc.). Wrong policy causes silent data loss.
- **Serialization**: Values are bytes. Spring's `RedisCacheManager` uses JSON serialization here — type metadata is embedded so deserialization reconstructs the correct class.
- **Connection Pool (Jedis)**: `JedisPool` reuses TCP connections. Without pooling, each cache op opens a new socket — catastrophic under load.
- **Spring Cache Abstraction**: `@Cacheable`, `@CachePut`, `@CacheEvict` annotations decouple cache logic from business logic. The actual store is swappable.
- **Cache Warm-Up**: Pre-populating cache at startup (xiam-waa pattern) eliminates cold-start latency spikes after deployment.

## Key Patterns & Code

**1. Jedis connection configuration (standalone vs SSL)**
```java
@Bean
public JedisConnectionFactory jedisConnectionFactory(RedisProperties props) {
    RedisStandaloneConfiguration config = new RedisStandaloneConfiguration();
    config.setHostName(props.getHost());
    config.setPort(props.getPort());
    config.setPassword(props.getPassword());

    JedisClientConfiguration.JedisClientConfigurationBuilder builder =
        JedisClientConfiguration.builder()
            .connectTimeout(Duration.ofSeconds(2))
            .readTimeout(Duration.ofSeconds(2));

    if (props.isSslEnabled()) {
        builder.useSsl();
    }
    return new JedisConnectionFactory(config, builder.build());
}
```

**2. RedisCacheManager with JSON serialization and per-cache TTL**
```java
@Bean
public RedisCacheManager cacheManager(RedisConnectionFactory factory) {
    ObjectMapper mapper = new ObjectMapper()
        .activateDefaultTyping(
            LaissezFaireSubTypeValidator.instance,
            ObjectMapper.DefaultTyping.NON_FINAL
        );

    RedisCacheConfiguration defaults = RedisCacheConfiguration.defaultCacheConfig()
        .entryTtl(Duration.ofMinutes(30))
        .serializeValuesWith(
            RedisSerializationContext.SerializationPair.fromSerializer(
                new GenericJackson2JsonRedisSerializer(mapper)
            )
        );

    Map<String, RedisCacheConfiguration> cacheConfigs = Map.of(
        "accessTokens", defaults.entryTtl(Duration.ofMinutes(55)),
        "applicationData", defaults.entryTtl(Duration.ofHours(2))
    );

    return RedisCacheManager.builder(factory)
        .cacheDefaults(defaults)
        .withInitialCacheConfigurations(cacheConfigs)
        .build();
}
```

**3. AccessTokenManager caching pattern**
```java
@Service
public class AccessTokenManager {

    @Cacheable(value = "accessTokens", key = "#clientId", unless = "#result == null")
    public String getAccessToken(String clientId) {
        // expensive HTTP call to identity provider
        return tokenClient.fetchToken(clientId);
    }

    @CacheEvict(value = "accessTokens", key = "#clientId")
    public void invalidateToken(String clientId) {
        // called on 401 response to force refresh
    }
}
```

**4. Cache warm-up on startup (xiam-waa pattern)**
```java
@Component
public class CacheWarmUp implements ApplicationRunner {

    private final CacheManager cacheManager;
    private final ObjectMapper mapper;

    @Override
    public void run(ApplicationArguments args) throws Exception {
        Cache cache = cacheManager.getCache("applicationData");
        Resource[] files = new PathMatchingResourcePatternResolver()
            .getResources("classpath:mock-data/*.json");

        for (Resource file : files) {
            String key = file.getFilename().replace(".json", "");
            Map<String, Object> data = mapper.readValue(file.getInputStream(), Map.class);
            cache.put(key, data);
        }
    }
}
```

**5. JedisPool configuration for high-throughput**
```java
@Bean
public JedisPoolConfig jedisPoolConfig() {
    JedisPoolConfig config = new JedisPoolConfig();
    config.setMaxTotal(50);
    config.setMaxIdle(20);
    config.setMinIdle(5);
    config.setTestOnBorrow(true);         // validate connection before use
    config.setTestWhileIdle(true);        // evict broken idle connections
    config.setMaxWait(Duration.ofMillis(500));
    return config;
}
```

## Common Pitfalls

**1. Token TTL longer than actual token expiry**
If the cached TTL is 60 min but the OAuth2 token expires in 55 min, requests in the last 5 min use a stale token and get 401s. Set cache TTL slightly shorter than the token's own expiry. `accessTokens` cache uses 55 min here for this reason.

**2. Missing type metadata in JSON serialization**
Using `StringRedisSerializer` or a plain `Jackson2JsonRedisSerializer` without `DefaultTyping` loses type info. On deserialization, complex objects become `LinkedHashMap` instead of your POJO, causing `ClassCastException` at runtime — often only in production after a restart.

**3. Caching `null` results**
`@Cacheable` without `unless = "#result == null"` caches null responses. Next caller gets a null hit instead of a fresh lookup. Use `unless` to skip caching null, or explicitly handle the "negative cache" case with a sentinel value if you need to cache "not found".

**4. No connection pool timeout — thread starvation**
Without `maxWait`, threads block indefinitely waiting for a Jedis connection when the pool is exhausted. Under load this cascades into full thread starvation. Always set `maxWait` (500ms is aggressive but appropriate for caches — fail fast, fall back).

**5. Cache warm-up blocking startup in sync**
Running warm-up synchronously in `ApplicationRunner` delays the app's readiness probe. If warm-up loads thousands of keys, Kubernetes marks the pod as not ready and may restart it. Either run warm-up async or keep mock data sets small enough to complete in < 5 seconds.

## Quick Reference

**Annotations**
- `@Cacheable(value, key, unless, condition)` — read-through cache
- `@CachePut(value, key)` — always update cache (no skip on hit)
- `@CacheEvict(value, key, allEntries)` — remove from cache
- `@EnableCaching` — required on `@Configuration` class

**Config keys (application.yml)**
```yaml
spring.redis.host:
spring.redis.port:
spring.redis.password:
spring.redis.ssl:
spring.redis.timeout:
spring.redis.jedis.pool.max-active:
spring.redis.jedis.pool.max-idle:
spring.redis.jedis.pool.min-idle:
spring.redis.jedis.pool.max-wait:
```

**Jedis CLI commands for debugging**
```bash
redis-cli KEYS "accessTokens::*"       # list all token cache keys
redis-cli TTL "accessTokens::client1"  # check remaining TTL
redis-cli GET "accessTokens::client1"  # inspect raw JSON value
redis-cli FLUSHDB                       # clear current DB (dev only)
redis-cli INFO memory                   # check memory usage
redis-cli MONITOR                       # live command stream (high overhead)
```

**Spring Cache SpEL key expressions**
- `#param` — method parameter by name
- `#root.method.name` — method name
- `#result` — return value (only in `unless`/`@CachePut`)
- `T(java.util.Objects).hash(#a, #b)` — composite key

## Practice Questions

1. **[Developer]** The `accessTokens` cache is set to 55-minute TTL but tokens actually expire in 60 minutes. What exact failure mode occurs, and what would you change to handle token refresh proactively instead of reactively on 401?

2. **[Developer]** `xiam-waa` seeds the cache from mock JSON files. In a real production scenario where you can't use mock data, how would you implement warm-up from a database without blocking the readiness probe?

3. **[Architect]** Both `bds-demo` and `xiam-waa` use the same Redis instance. A cache key collision between the two apps causes `bds-demo` to deserialize data written by `xiam-waa`. How do you structurally prevent this, and where in the Spring config do you enforce it?

4. **[Developer]** You add `@Cacheable("applicationData")` to a method that returns `List<MyPojo>`. It works locally but throws `ClassCastException` in staging after a rolling deploy where the old version wrote the cache. What is the root cause and what are two ways to fix it?

5. **[Architect]** Redis goes down during peak hours. The `@Cacheable` methods throw `RedisConnectionException`, taking down the entire service. What Spring configuration and/or design changes make the cache layer fail-open (degrade gracefully) rather than fail-closed?
