# 04-Spring-Boot — Questions & Answers

## 1. Auto-configuration internals

**Answer:**
ConditionalOn... annotations, spring.factories/AutoConfiguration imports

**Complexity:** Operational

**Follow-up / Discussion:**
Debugging auto-config decisions

---

## 2. Externalized config & profiles

**Answer:**
application-{profile}.yml, @ConfigurationProperties, Spring Cloud Config

**Complexity:** Operational

**Follow-up / Discussion:**
Secure secrets integration

---

## 3. Actuator & health checks

**Answer:**
Expose health endpoints, custom HealthIndicator, metrics via Micrometer

**Complexity:** Operational

**Follow-up / Discussion:**
k8s probe integration

---

## 4. Exception handling with @ControllerAdvice

**Answer:**
Centralize exceptions and map to HTTP codes; validation handling

**Complexity:** Design

**Follow-up / Discussion:**
RFC-compliant error payloads

---

## 5. Transactions & propagation

**Answer:**
Propagation levels, rollback rules, @Transactional boundaries

**Complexity:** Operational

**Follow-up / Discussion:**
Distributed transactions vs sagas

---

## 6. Spring Data JPA pitfalls

**Answer:**
N+1 selects, fetch strategies, projections, pagination

**Complexity:** Operational

**Follow-up / Discussion:**
Batching and native queries

---

## 7. Spring Security basics

**Answer:**
Filter chain, authentication manager, JWT flows

**Complexity:** Security

**Follow-up / Discussion:**
Method-level security

---

## 8. Resilience patterns (Resilience4j)

**Answer:**
Circuit breakers, rate limiters, retries, bulkheads

**Complexity:** Operational

**Follow-up / Discussion:**
Fallback strategies

---

## 9. Testing Spring Boot apps

**Answer:**
@SpringBootTest, @WebMvcTest, Testcontainers

**Complexity:** Operational

**Follow-up / Discussion:**
Speeding up tests

---

## 10. Logging & MDC correlation

**Answer:**
Use MDC for correlation IDs across threads, integrate with logging backend

**Complexity:** Operational

**Follow-up / Discussion:**
MDC in async contexts

---

## 11. Reactive Spring (WebFlux)

**Answer:**
Mono/Flux, non-blocking, backpressure

**Complexity:** Design

**Follow-up / Discussion:**
Mixing blocking code pitfalls

---

## 12. REST API best practices

**Answer:**
Versioning, pagination, HATEOAS considerations

**Complexity:** Design

**Follow-up / Discussion:**
Backward compatibility

---

## 13. Starters & custom starters

**Answer:**
Create reusable conventions via auto-config

**Complexity:** Design

**Follow-up / Discussion:**
Version compatibility

---

## 14. Caching with Spring Cache

**Answer:**
@Cacheable, providers, cache-aside pattern

**Complexity:** Operational

**Follow-up / Discussion:**
Multi-level caching

---

## 15. File upload & streaming

**Answer:**
Multipart handling, streaming large files, presigned URLs

**Complexity:** Operational

**Follow-up / Discussion:**
Cloud storage integration

---

## 16. Internationalization

**Answer:**
MessageSource, locale resolvers

**Complexity:** Design

**Follow-up / Discussion:**
Runtime updates

---

## 17. Config validation

**Answer:**
@ConfigurationProperties with @Validated

**Complexity:** Operational

**Follow-up / Discussion:**
Dynamic refresh

---

## 18. Actuator security

**Answer:**
Protect endpoints and separate monitoring accounts

**Complexity:** Operational

**Follow-up / Discussion:**
Prometheus scraping auth

---

## 19. Dockerizing Spring Boot

**Answer:**
Multi-stage builds, distroless images, jlink/java runtime reduction

**Complexity:** Operational

**Follow-up / Discussion:**
Image size and security

---

## 20. JVM tuning in containers

**Answer:**
Cgroup awareness, -XX:+UseContainerSupport, resource limits

**Complexity:** Operational

**Follow-up / Discussion:**
Heap sizing strategies

---

## 21. Tracing & observability

**Answer:**
OpenTelemetry, tracing context propagation

**Complexity:** Operational

**Follow-up / Discussion:**
Sampling strategies

---

## 22. Spring Boot starters for microservices

**Answer:**
Opinionated dependencies, conventions

**Complexity:** Design

**Follow-up / Discussion:**
Backward compatibility

---

## 23. Configuration refresh patterns

**Answer:**
Spring Cloud RefreshScope, config server

**Complexity:** Operational

**Follow-up / Discussion:**
Impact on singleton beans

---

## 24. Security headers & CORS

**Answer:**
CSP, HSTS, Access-Control, configuring in Spring Security

**Complexity:** Security

**Follow-up / Discussion:**
Avoiding open CORS

---

## 25. Database migrations

**Answer:**
Flyway/Liquibase and migration strategies

**Complexity:** Operational

**Follow-up / Discussion:**
Handling schema changes across versions

---

