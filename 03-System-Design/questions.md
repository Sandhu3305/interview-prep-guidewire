# 03-System-Design — Questions & Answers

## 1. Design URL Shortener

**Answer:**
Discuss mapping, id generation, collisions, caching, analytics

**Complexity:** O(1) read

**Follow-up / Discussion:**
Support custom aliases, abuse prevention

---

## 2. Design Rate Limiter

**Answer:**
Token bucket/leaky bucket, Redis/LUA atomicity, distributed considerations

**Complexity:** Depends

**Follow-up / Discussion:**
Sliding window approximation

---

## 3. Design Notification System

**Answer:**
Ingest->queue->workers->provider adapters, retries, DLQ

**Complexity:** Operational

**Follow-up / Discussion:**
Ordering guarantees per user

---

## 4. Design Real-time Chat

**Answer:**
WebSocket gateway, sharding, persistence, offline delivery

**Complexity:** Low latency

**Follow-up / Discussion:**
Typing indicators and presence

---

## 5. Design E-commerce Checkout

**Answer:**
Inventory reservation, sagas, idempotent payment processing

**Complexity:** Operational

**Follow-up / Discussion:**
Prevent oversell

---

## 6. Design Search Autocomplete

**Answer:**
Prefix indexes, caching, fuzzy matching, ranking

**Complexity:** Low latency

**Follow-up / Discussion:**
Personalization signals

---

## 7. Design File Upload Service

**Answer:**
Presigned URLs, chunked uploads, virus scanning, metadata

**Complexity:** Scalable

**Follow-up / Discussion:**
Resumable uploads

---

## 8. Design Analytics Pipeline

**Answer:**
Kafka ingest, stream processing, OLAP store, schema registry

**Complexity:** Throughput

**Follow-up / Discussion:**
Exactly-once vs at-least-once

---

## 9. Design CDN-backed redirect service

**Answer:**
Cache keying, cache invalidation, origin scaling

**Complexity:** Low latency

**Follow-up / Discussion:**
Atomic alias creation

---

## 10. Design Metrics & Monitoring

**Answer:**
Metrics ingestion, tracing, alerting, cardinality handling

**Complexity:** Operational

**Follow-up / Discussion:**
Reduce cardinality

---

## 11. Design Bulk Email System

**Answer:**
Batching, provider abstraction, throttling, bounces

**Complexity:** Operational

**Follow-up / Discussion:**
Deliverability

---

## 12. Design Leaderboard

**Answer:**
Redis sorted sets, persistence, sharding

**Complexity:** Realtime

**Follow-up / Discussion:**
Scale to millions

---

## 13. Design Feature Flag Service

**Answer:**
Flag store, SDK caching, streaming updates

**Complexity:** Operational

**Follow-up / Discussion:**
Rollouts and kill switches

---

## 14. Design Distributed Lock

**Answer:**
etcd/zk vs Redis, leases, renewals

**Complexity:** Safety

**Follow-up / Discussion:**
Clock skew issues

---

## 15. Design Video VOD Platform

**Answer:**
Transcoding, storage, CDN, ABR

**Complexity:** High throughput

**Follow-up / Discussion:**
Live vs VOD differences

---

## 16. Design Distributed Cache Invalidation

**Answer:**
TTL, invalidation messages, cache-aside

**Complexity:** Operational

**Follow-up / Discussion:**
Cache stampede

---

## 17. Design Data Sharding Strategy

**Answer:**
Hash vs range vs directory-based, rebalancing

**Complexity:** Operational

**Follow-up / Discussion:**
Online resharding

---

## 18. Design Job Queue & Worker Pool

**Answer:**
Visibility timeout, DLQ, retries, idempotency

**Complexity:** Operational

**Follow-up / Discussion:**
Prioritization

---

## 19. Design A/B Testing Platform

**Answer:**
Bucketing, metric collection, significance tests

**Complexity:** Experimental

**Follow-up / Discussion:**
Avoid leakage

---

## 20. Design Search Service

**Answer:**
Indexing pipeline, ranking, sharding

**Complexity:** Low latency

**Follow-up / Discussion:**
Realtime vs batch indexing

---

## 21. Design Image Processing Pipeline

**Answer:**
Task queue, workers, storage, thumbnails

**Complexity:** Operational

**Follow-up / Discussion:**
Scaling for bursty loads

---

## 22. Design Collaborative Doc Editing

**Answer:**
Operational transform/CRDTs, persistence, real-time sync

**Complexity:** Low latency

**Follow-up / Discussion:**
Conflict resolution

---

## 23. Design Authentication Service

**Answer:**
Token issuance, refresh tokens, revocation, scaling

**Complexity:** Security

**Follow-up / Discussion:**
Token revocation strategies

---

## 24. Design Payment Gateway Integration

**Answer:**
Idempotency, retries, reconciliation

**Complexity:** Operational

**Follow-up / Discussion:**
PCI compliance considerations

---

## 25. Design Inventory Service

**Answer:**
Partitioning, consistency vs availability, reservation patterns

**Complexity:** Operational

**Follow-up / Discussion:**
Cross-warehouse orders

---

## 26. Design Metrics Aggregation System

**Answer:**
Rollup windows, storage efficiency, retention

**Complexity:** Operational

**Follow-up / Discussion:**
High cardinality

---

## 27. Design Multi-region DB Replication

**Answer:**
Leader-follower, conflict resolution, latency tradeoffs

**Complexity:** Operational

**Follow-up / Discussion:**
Consistency models

---

## 28. Design Realtime Notification Presence

**Answer:**
Presence store, heartbeats, scaling

**Complexity:** Low latency

**Follow-up / Discussion:**
Staleness handling

---

## 29. Design Search Autocomplete (advanced)

**Answer:**
Sharding by prefix, hot-spot mitigation, personalization

**Complexity:** Low latency

**Follow-up / Discussion:**
Fuzzy ranking

---

## 30. Design Offline-first Mobile Sync

**Answer:**
Conflict resolution, sync protocol, batching

**Complexity:** Operational

**Follow-up / Discussion:**
Bandwidth constraints

---

