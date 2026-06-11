# API Standards & Serialization

---

## HAPI FHIR

### Why do we use it?
FHIR (Fast Healthcare Interoperability Resources) is the HL7 standard for exchanging clinical health data. HAPI FHIR is the reference Java implementation — the most complete, widely deployed, and actively maintained FHIR library on the JVM. dhp-hc is a FHIR R4 gateway, so HAPI is not a choice but a requirement for FHIR compliance.

**vs alternatives:**
- **Custom REST API (non-FHIR)**: would not interoperate with standards-compliant EHRs, payer APIs, or CMS mandated endpoints (CMS Prior Authorization rule requires FHIR APIs).
- **Microsoft FHIR Server (Azure Health Data Services)**: managed cloud FHIR server — removes operational burden but less customizable. dhp-hc is custom because it wraps Humana's internal backends.
- **Other FHIR libraries**: few mature Java alternatives. HAPI is the de facto standard.

### How do we use it?
dhp-hc extends `RestfulServer` (HAPI's servlet):
```kotlin
@Component
class FhirServer : RestfulServer(FhirContext.forR4()) {
    override fun initialize() {
        registerProviders(patientProvider, coverageProvider, explanationOfBenefitProvider)
        serverConformanceProvider = CustomCapabilityStatementProvider(this)
    }
}
```
Each resource type has a `@ResourceProvider` class implementing `IResourceProvider`:
```kotlin
@ResourceProvider
class PatientResourceProvider : IResourceProvider {
    override fun getResourceType() = Patient::class.java

    @Read
    fun readPatient(@IdParam id: IdType): Patient { ... }

    @Search
    fun searchPatients(@RequiredParam(name = "identifier") identifier: TokenParam): List<Patient> { ... }
}
```
`FhirContext.forR4()` is expensive (~200ms) and is cached via Caffeine. R4 + DSTU2 structures support both modern and legacy clients.

---

## HL7 Toolchain

### Why do we use it?
The underlying FHIR structure definitions, validation rules, and terminology bindings — the "grammar" of the FHIR standard. HAPI FHIR depends on it for resource validation. You cannot use HAPI FHIR without the HL7 toolchain; it is a transitive dependency.

**vs using HAPI without validation:** Possible but dangerous — you could produce non-conformant FHIR resources that downstream consumers reject. The toolchain provides profile validation to ensure dhp-hc responses meet the FHIR specification.

### How do we use it?
Pulled as a transitive dependency of `hapi-fhir-server-jaxrs-ri`. Validation:
```kotlin
val validator = fhirContext.newValidator()
val result = validator.validateWithResult(patientResource)
if (!result.isSuccessful) {
    result.messages.forEach { logger.warn("Validation: ${it.message}") }
}
```
HL7 toolchain provides base R4 profiles. dhp-hc can extend these with Humana-specific `StructureDefinition` profiles to enforce additional constraints (e.g., required Humana member ID extension).

---

## SpringDoc OpenAPI

### Why do we use it?
Auto-generates an OpenAPI 3.0 spec from `@RestController` annotations and Javadoc — no separate YAML file to maintain that can drift from the actual implementation. Serves an embedded Swagger UI for interactive API exploration.

**vs alternatives:**
- **Springfox**: the previous standard; abandoned in 2020 (last release); not compatible with Spring Boot 3.x.
- **Manually authored OpenAPI YAML**: accurate at the time of writing but diverges from code over time. SpringDoc is always in sync.
- **API Blueprint / RAML**: older specification formats with less tooling than OpenAPI 3.0.

### How do we use it?
Dependency: `springdoc-openapi-starter-webmvc-ui:2.8.9`. Zero config needed for basic use — SpringDoc scans all `@RestController` beans automatically. Customization:
```java
@OpenAPIDefinition(
    info = @Info(title = "DHP Provider Service", version = "v9"),
    security = @SecurityRequirement(name = "bearerAuth")
)
@Configuration
public class SwaggerConfig {
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI().components(new Components()
            .addSecuritySchemes("bearerAuth",
                new SecurityScheme().type(SecurityScheme.Type.HTTP).scheme("bearer")));
    }
}
```
`@Operation(summary = "...")` and `@ApiResponse(responseCode = "200", ...)` enrich individual endpoints. `/v3/api-docs` returns the JSON spec; `/swagger-ui.html` serves the interactive UI. Both paths are in `permitEndpoint` so they bypass auth.

---

## Jackson

### Why do we use it?
The de-facto Java JSON library — Spring MVC and WebFlux auto-configure Jackson as their `HttpMessageConverter`. Every `@RestController` input/output goes through Jackson automatically. The ecosystem (modules, community, tooling) is unmatched.

**vs alternatives:**
- **Gson**: simpler API; no annotations needed for basic use; but lacks Spring's native integration, worse performance, and fewer features (no `@JsonView`, no polymorphic deserialization with `@JsonTypeInfo`).
- **Moshi (Square)**: clean API, Kotlin-friendly; smaller ecosystem. Less Spring integration.
- **JSON-B (Jakarta JSON Binding)**: the Java EE standard; less feature-rich than Jackson; weaker community.

### How do we use it?
Spring Boot auto-configures `ObjectMapper`. Custom configuration:
```java
@Bean
public Jackson2ObjectMapperBuilderCustomizer customizer() {
    return builder -> builder
        .serializationInclusion(JsonInclude.Include.NON_NULL)  // suppress null fields
        .modules(new JavaTimeModule())                          // LocalDate support
        .featuresToDisable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
}
```
Common annotations: `@JsonProperty("npi_number")` (rename field), `@JsonIgnore` (exclude), `@JsonSerialize(using = ...)` (custom serializer), `@JsonTypeInfo` + `@JsonSubTypes` (polymorphism). `TypeReference<List<ProviderDto>>` for generic type deserialization.

---

## Google Protobuf

### Why do we use it?
Binary serialization format — 3–5× smaller payload and 2–10× faster serialize/deserialize than JSON. Schema-enforced: `.proto` files define the contract and `protoc` generates typed Java classes. bds-provider uses it (version 4.28.2) — likely for specific inter-service communication or API contracts where bandwidth or latency matters.

**vs alternatives:**
- **JSON (Jackson)**: human-readable, universally supported, no schema compiler needed. Larger payload. bds-provider uses both — JSON for REST endpoints, Protobuf where efficiency matters.
- **Avro**: also compact binary; requires a Schema Registry for schema evolution; stronger in Kafka ecosystems. Protobuf handles schema evolution via field numbering (backward/forward compatible by design).
- **MessagePack**: compact binary but no IDL/schema enforcement; less ecosystem tooling.

### How do we use it?
Define schema in `.proto`:
```protobuf
syntax = "proto3";
message ProviderSearchRequest {
  string zip_code = 1;
  int32  radius_miles = 2;
  string specialty_code = 3;
}
```
Generate Java: `protoc --java_out=src/main/java ProviderSearchRequest.proto`. Usage:
```java
ProviderSearchRequest req = ProviderSearchRequest.newBuilder()
    .setZipCode("40203")
    .setRadiusMiles(10)
    .build();
byte[] bytes = req.toByteArray();
ProviderSearchRequest parsed = ProviderSearchRequest.parseFrom(bytes);
```
Spring's `ProtobufHttpMessageConverter` supports `Content-Type: application/x-protobuf`.

---

## JAXB / Jakarta XML WS

### Why do we use it?
bds-demo calls two legacy enterprise services — Enterprise Address Service (EAS) and Encryption Service — via SOAP. SOAP is the only interface these services expose (no REST). JAXB binds XML to Java objects; Jakarta XML WS provides the SOAP client framework.

**vs alternatives:**
- **REST API**: the upstream services don't have one — this is an integration constraint, not a preference.
- **Apache CXF**: mature SOAP framework, more features (WS-Security, WS-Addressing). Spring WS is lighter and already in the Spring ecosystem.
- **Manual XML parsing (DOM/SAX)**: writing XML marshalling by hand is error-prone and verbose.

### How do we use it?
WSDL → generate stubs: `wsimport -d src/main/java -keep service.wsdl`. Generated `@WebService` port interface and `@XmlRootElement` request/response classes. Spring WS `WebServiceTemplate` invokes the operation:
```java
EasAddressResponse response = (EasAddressResponse)
    webServiceTemplate.marshalSendAndReceive(
        easEndpointUrl,
        new EasAddressRequest(address)
    );
```
`Jaxb2Marshaller` configured with the generated package. Custom `ClientInterceptor` adds WS-Security headers or logs SOAP envelopes for debugging.

---

## Gson

### Why do we use it?
Google's lightweight JSON library — simpler API for spot uses where Jackson's full feature set isn't needed. bds-provider has Gson in its dependency tree (version 2.9.0), likely used in utility code or a specific adapter that predates the service's Jackson standardization.

**vs Jackson:** Jackson is preferred for Spring integration (auto-configured `ObjectMapper`, `@JsonProperty` etc.). Gson is used in isolated utility classes. No `ObjectMapper` injection required — `new Gson()` is sufficient for simple cases.

### How do we use it?
```java
Gson gson = new GsonBuilder()
    .setPrettyPrinting()
    .setDateFormat("yyyy-MM-dd")
    .create();

// Serialize
String json = gson.toJson(providerDto);

// Deserialize
ProviderDto dto = gson.fromJson(jsonString, ProviderDto.class);

// Generic type
List<ProviderDto> list = gson.fromJson(json,
    new TypeToken<List<ProviderDto>>() {}.getType());
```
`@SerializedName("npi_number")` controls JSON field naming (analogous to Jackson's `@JsonProperty`).

---

## Spring WS (SOAP client)

### Why do we use it?
Spring abstraction for consuming SOAP web services. Handles XML marshalling/unmarshalling via JAXB, HTTP transport, and endpoint URL resolution. Used by bds-demo to call EAS (Enterprise Address Service) and Encryption Service. Adds an `interceptor` mechanism for cross-cutting concerns (auth headers, logging) cleanly.

**vs raw JAX-WS port:** JAX-WS generated ports work but are harder to configure (timeouts, interceptors, message logging). Spring WS wraps them with Spring's DI and interceptor model.

**vs Apache CXF:** CXF supports WS-Security, WS-Addressing, and more WS-* standards — justified for complex enterprise SOAP scenarios. Spring WS is lighter and sufficient for bds-demo's EAS/Encryption calls.

### How do we use it?
```java
@Configuration
public class SoapConfig {
    @Bean
    public Jaxb2Marshaller marshaller() {
        var m = new Jaxb2Marshaller();
        m.setContextPath("com.humana.eas.generated");   // JAXB-generated package
        return m;
    }

    @Bean
    public WebServiceTemplate webServiceTemplate(Jaxb2Marshaller m) {
        var t = new WebServiceTemplate(m);
        t.setDefaultUri("https://eas.humana.com/EnterpriseAddressService");
        t.setInterceptors(new ClientInterceptor[]{ loggingInterceptor() });
        return t;
    }
}
```
`webServiceTemplate.marshalSendAndReceive(request)` serializes, calls, and deserializes in one line. `ClientInterceptor.handleRequest` / `handleResponse` hooks log or modify SOAP messages without touching business code.
