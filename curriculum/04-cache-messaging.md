# Cache & Messaging

---

## Redis

### Why do we use it?
Sub-millisecond in-memory reads for data that's expensive to recompute or re-fetch on every request — token validation results, frequently accessed demographic records, session state. Redis is **distributed**: all AKS pods share the same Redis instance, keeping caches consistent across horizontal scaling. An in-process cache (like Caffeine) would give each pod its own cache island.

**vs alternatives:**
- **Memcached**: simpler but limited to string/binary values. Redis supports richer data structures (lists, sets, sorted sets, hashes), persistence, and pub/sub. Redis is the more capable successor.
- **EhCache / Caffeine**: in-process (per-pod). Each pod has its own cache — invalidation across pods is impossible without extra coordination. Redis solves this natively.
- **Database as cache**: querying SQL Server for every token would add 5–50ms per request versus <1ms from Redis.

### How do we use it?
Spring Boot dependency: `spring-boot-starter-data-redis`. Config:
```yaml
redis:
  host: ${REDIS_HOST}
  password: ${REDIS_PASSWORD}
  port: ${REDIS_PORT}
```
Named caches (bds-demo has 8 named cache regions, each with its own TTL env var). Cache annotations: `@Cacheable("providerCache")` on service methods. Key prefix per service avoids cross-service key collisions. Azure Cache for Redis is used in NPE/PRD tiers — SSL enforced (`use-ssl: true`).

---

## Jedis

### Why do we use it?
Synchronous, thread-per-connection Redis client. DHP's servlet-based services (Spring MVC / Tomcat) process each request on its own thread — one Jedis connection per thread matches that model naturally. Simple stack traces; no reactive complexity.

**vs alternatives:**
- **Lettuce (Spring Boot default)**: asynchronous, shares a single connection with multiplexing — excellent for reactive (WebFlux) services but adds complexity in servlet services where thread-local state is the norm.
- **Redisson**: adds distributed locks, queues, and collections on top of Redis. DHP services only need basic get/set — Redisson's overhead is unnecessary.

### How do we use it?
Spring Boot auto-configures `JedisConnectionFactory` when Jedis is on the classpath (instead of Lettuce). Key pool settings mirror HikariCP-style tuning:
```yaml
spring:
  redis:
    jedis:
      pool:
        max-active: 8
        max-idle: 8
        min-idle: 0
        max-wait: -1ms
```
SSL connection for Azure Redis: `spring.redis.ssl: true`. Jedis handles connection pooling and reconnects automatically on connection loss.

---

## Caffeine

### Why do we use it?
In-process local cache with **nanosecond** read latency — no network hop. Used for data that is both expensive to create and essentially static within a JVM session. dhp-hc uses Caffeine to cache `FhirContext` (HAPI FHIR's heavy initialization object, ~200ms to build) and FHIR capability statements.

**vs Redis:** Redis requires a network call (~1ms); Caffeine is in-memory within the same JVM (<1μs). The trade-off: Caffeine is per-pod (not shared). For a heavy singleton like `FhirContext` that never changes, per-pod in-process caching is ideal.

**vs Guava Cache:** Caffeine is a modernized drop-in replacement — it uses the W-TinyLFU eviction algorithm (better hit rate than LRU) and is 3–10× faster than Guava Cache at high concurrency. Spring Boot 3.x recommends Caffeine over Guava.

### How do we use it?
Spring dependency: `spring-boot-starter-cache` + `com.github.ben-manes.caffeine:caffeine`. Config:
```java
@Bean
public CacheManager cacheManager() {
    CaffeineCacheManager manager = new CaffeineCacheManager("fhirContext");
    manager.setCaffeineSpec(CaffeineSpec.parse("maximumSize=10,expireAfterWrite=1h"));
    return manager;
}
```
`@Cacheable("fhirContext")` on the method that builds `FhirContext.forR4()`. First call builds and caches; all subsequent calls return the cached instance instantly.

---

## Apache Kafka

### Why do we use it?
Durable, high-throughput event streaming — messages are persisted on disk and can be replayed by any consumer at any offset. bds-assessment publishes health-assessment completion events to Kafka so downstream consumers (analytics, notification services) can react without bds-assessment knowing who they are.

**vs alternatives:**
- **RabbitMQ**: message-queue model — messages are deleted after ACK. No replay capability. Better for task queues; weaker for event sourcing or audit trails.
- **Azure Service Bus**: Microsoft cloud queue/topic service. Works well on Azure but Kafka is already in Humana's infrastructure.
- **REST callbacks / webhooks**: bds-assessment would need to know every consumer's URL — tight coupling. Kafka decouples producers from consumers completely.
- **Database polling**: consumers poll a DB table for new rows — slow, resource-intensive, no ordering guarantees.

### How do we use it?
bds-assessment Kafka config:
```yaml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS}
    security.protocol: SASL_SSL
    properties:
      sasl.mechanism: PLAIN
      sasl.jaas.config: "... username=${KAFKA_USERNAME} password=${KAFKA_PASSWORD}"
    producer:
      retries: 10000
      acks: all
```
Two topics: `${KAFKA_TOPIC_IS_SNP}` and `${KAFKA_TOPIC_NON_SNP}` — assessment events are routed to different topics based on whether the member is in a Special Needs Plan. Toggle: `${KAFKA_ENABLE}` env var — Kafka publishing can be disabled per environment. `acks: all` guarantees the message is written to all replicas before the producer considers it sent.

---

## kafka-clients

### Why do we use it?
The official Apache Kafka Java client library — the foundational layer that all higher-level Kafka abstractions (Spring Kafka, Confluent client) build on. There is no production-grade alternative for Java-based Kafka producers/consumers.

**vs Spring Kafka:** Spring Kafka is a wrapper over `kafka-clients` that adds `@KafkaListener` annotations, `KafkaTemplate`, and `KafkaAdmin` beans. Spring Kafka **uses** `kafka-clients` internally — they are not alternatives. DHP services use Spring Kafka (the annotation-driven model) which depends on `kafka-clients`.

**vs Confluent Kafka client:** Confluent's client adds Schema Registry (Avro/Protobuf schema enforcement) on top of `kafka-clients`. DHP uses plain JSON messages without a Schema Registry — the open-source `kafka-clients` is sufficient.

### How do we use it?
Declared in `build.gradle` (usually transitively via `spring-kafka`). Key producer properties:
```properties
key.serializer=org.apache.kafka.common.serialization.StringSerializer
value.serializer=org.apache.kafka.common.serialization.StringSerializer
enable.idempotence=true   # retries=10000 + acks=all → exactly-once delivery
```
In bds-otp and bds-we: `kafka-clients` is on the classpath (versions 3.9.1 and 4.2.0 respectively) but Kafka is not yet configured in `application.yaml` — these services may be planned for Kafka integration but not yet active.
