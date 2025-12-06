# 02-Java — Questions & Answers

## 1. == vs equals() and hashCode contract

**Answer:**
== compares references; equals() compares logical equality. If equals overridden, override hashCode to keep Map/Set semantics.

**Complexity:** O(1)

**Follow-up / Discussion:**
Show example where forgetting hashCode breaks HashSet.

---

## 2. Java Memory Model & GC generations

**Answer:**
Explain heap, stack, metaspace, Eden/Survivor/Old, minor/major GC and common collectors (G1, ZGC).

**Complexity:** Operational

**Follow-up / Discussion:**
Tuning for latency vs throughput.

---

## 3. Immutable classes design

**Answer:**
Make class final with private final fields and no mutators; perform defensive copies for mutable fields.

**Complexity:** O(1)

**Follow-up / Discussion:**
Design immutable wrapper for Date.

---

## 4. HashMap internals (Java 8+)

**Answer:**
Bucket table with Node chains and treeify to red-black trees beyond threshold to avoid O(n) collisions.

**Complexity:** Average O(1)

**Follow-up / Discussion:**
ConcurrentHashMap differences.

---

## 5. Streams and parallel streams

**Answer:**
Streams for functional ops; parallel streams use common ForkJoinPool; avoid shared mutable state.

**Complexity:** Varies

**Follow-up / Discussion:**
Controlling parallelism and thread starvation issues.

---

## 6. Generics and PECS

**Answer:**
Producer extends, Consumer super; type erasure implications and limitations.

**Complexity:** Compile-time

**Follow-up / Discussion:**
Wildcard capture use-cases.

---

## 7. Concurrency: synchronized vs Lock vs Atomic

**Answer:**
Synchronized simpler; ReentrantLock provides features; atomics for non-blocking single-var ops.

**Complexity:** Varies

**Follow-up / Discussion:**
Use cases and examples.

---

## 8. CompletableFuture and async composition

**Answer:**
Use supplyAsync/thenCompose/thenApply to chain and combine futures without blocking.

**Sample code:**
```java
CompletableFuture.supplyAsync(() -> fetch()).thenApply(x->process(x));
```

**Complexity:** Varies

**Follow-up / Discussion:**
Combining many futures with allOf.

---

## 9. Class loading and ClassLoader hierarchy

**Answer:**
Bootstrap, platform, application classloaders; delegation model and custom loaders for plugins.

**Complexity:** Operational

**Follow-up / Discussion:**
Debugging NoClassDefFoundError vs ClassNotFoundException.

---

## 10. JVM tuning basics

**Answer:**
Heap sizing, GC logging, JMX metrics, and profiling tools like async-profiler and JFR.

**Complexity:** Operational

**Follow-up / Discussion:**
Diagnosing OOM and GC churn.

---

## 11. Serialization & transient fields

**Answer:**
Use Serializable carefully; define serialVersionUID and consider JSON alternatives like Jackson for cross-platform DTOs.

**Complexity:** Operational

**Follow-up / Discussion:**
Custom writeObject/readObject.

---

## 12. Design patterns: Factory, Builder, Strategy

**Answer:**
Discuss intents and give small examples; prefer simplicity over overuse.

**Complexity:** Design

**Follow-up / Discussion:**
When to use vs simple constructors.

---

## 13. Streams collectors and custom collectors

**Answer:**
Collectors for grouping/partitioning; create custom collectors by implementing Collector interface.

**Complexity:** Varies

**Follow-up / Discussion:**
Parallel collector concerns.

---

## 14. Memory leaks in Java

**Answer:**
Caused by lingering references in static collections, caches, ThreadLocals; detect via heap dump and MAT.

**Complexity:** Operational

**Follow-up / Discussion:**
Mitigation strategies.

---

## 15. Volatile and happens-before

**Answer:**
volatile ensures visibility and ordering for that variable; use for flags, not compound actions.

**Complexity:** Varies

**Follow-up / Discussion:**
Double-checked locking example.

---

## 16. Reflection and performance/security

**Answer:**
Reflection bypasses encapsulation and is slower; used for frameworks, but risky for security.

**Complexity:** Operational

**Follow-up / Discussion:**
Alternatives: code gen, proxies.

---

## 17. Functional interfaces & lambdas internals

**Answer:**
Lambdas compiled to invokedynamic; method references vs lambda performance considerations.

**Complexity:** Compile-time

**Follow-up / Discussion:**
Serializability caveats.

---

## 18. Optional usage patterns

**Answer:**
Use Optional for return types to avoid nulls; don't use for fields or collections.

**Complexity:** Design

**Follow-up / Discussion:**
Best practices.

---

## 19. Exception handling best practices

**Answer:**
Prefer unchecked for programming errors; wrap low-level exceptions; preserve causes.

**Complexity:** Design

**Follow-up / Discussion:**
Error payloads for APIs.

---

## 20. Logging & observability

**Answer:**
Structured logs, MDC for correlation IDs, avoid PII, integrate with tracing.

**Complexity:** Operational

**Follow-up / Discussion:**
OpenTelemetry integration.

---

## 21. Unit testing practices

**Answer:**
Use JUnit5, Mockito, Testcontainers for integration tests; slice tests for speed.

**Complexity:** Operational

**Follow-up / Discussion:**
Speeding up test suites.

---

## 22. Blocking vs non-blocking IO and NIO

**Answer:**
NIO for non-blocking channels and selectors; use async only when beneficial.

**Complexity:** Operational

**Follow-up / Discussion:**
When to use Netty.

---

## 23. Performance microbenchmarks and JMH

**Answer:**
Use JMH to avoid JIT warmup and dead code elimination pitfalls.

**Complexity:** Operational

**Follow-up / Discussion:**
Example JMH benchmark.

---

## 24. Designing APIs and backward compatibility

**Answer:**
Versioning strategies, deprecation, graceful evolution and schema compatibility.

**Complexity:** Design

**Follow-up / Discussion:**
Deprecation policies.

---

## 25. Security best practices in Java

**Answer:**
Input validation, avoid deserialization vulnerabilities, use latest libraries, principle of least privilege.

**Complexity:** Security

**Follow-up / Discussion:**
Dependency scanning.

---

## 26. Reactive vs imperative (Project Reactor)

**Answer:**
Mono/Flux and backpressure; avoid blocking in reactive pipelines.

**Complexity:** Varies

**Follow-up / Discussion:**
Bridging blocking code.

---

## 27. Database access patterns and caching

**Answer:**
Use connection pooling, prepared statements, caching with TTL, avoid N+1 queries.

**Complexity:** Operational

**Follow-up / Discussion:**
Cache invalidation strategies.

---

## 28. Designing robust retry policies

**Answer:**
Exponential backoff, jitter, idempotency checks, circuit breaker integration.

**Complexity:** Operational

**Follow-up / Discussion:**
Rate limiting interplay.

---

## 29. Dependency injection principles

**Answer:**
Constructor injection preferred; avoid field injection, use @ConfigurationProperties for typed config.

**Complexity:** Design

**Follow-up / Discussion:**
Testing DI and mocking.

---

