# 05-Concurrency — Questions & Answers

## 1. Thread lifecycle and basics

**Answer:**
NEW->RUNNABLE->BLOCKED->WAITING->TERMINATED, daemon vs user threads

**Complexity:** Conceptual

**Follow-up / Discussion:**
Thread priorities and scheduling

---

## 2. Runnable vs Callable vs Future

**Answer:**
Callable returns value/throws checked exception; Future for getting result; CompletableFuture for composition

**Complexity:** Practical

**Follow-up / Discussion:**
Combining futures

---

## 3. ThreadPoolExecutor tuning

**Answer:**
core/max/queue/rejection policy; choose based on CPU vs IO-bound

**Complexity:** Operational

**Follow-up / Discussion:**
Queue selection impact

---

## 4. synchronized vs ReentrantLock

**Answer:**
ReentrantLock supports tryLock, fairness, Condition

**Complexity:** Operational

**Follow-up / Discussion:**
Deadlock mitigation

---

## 5. Volatile and memory visibility

**Answer:**
volatile ensures visibility and ordering for variable writes

**Complexity:** Conceptual

**Follow-up / Discussion:**
Use in double-checked locking

---

## 6. Atomic classes and CAS

**Answer:**
AtomicInteger/Long, compareAndSet semantics, ABA problem

**Complexity:** Advanced

**Follow-up / Discussion:**
AtomicStampedReference

---

## 7. ConcurrentHashMap internals

**Answer:**
Segmentless design in Java8, CAS updates and treeify

**Complexity:** Operational

**Follow-up / Discussion:**
Weakly consistent iterators

---

## 8. ForkJoin and work stealing

**Answer:**
Divide-and-conquer with RecursiveTask/Action and ForkJoinPool

**Complexity:** Advanced

**Follow-up / Discussion:**
Blocking within ForkJoin pitfalls

---

## 9. Deadlock, livelock, starvation

**Answer:**
Definitions and mitigation: ordering, timeouts, fairness

**Complexity:** Operational

**Follow-up / Discussion:**
Detecting deadlocks in prod

---

## 10. ThreadLocal usage and pitfalls

**Answer:**
Per-thread storage; must cleanup in thread pools to avoid leaks

**Complexity:** Operational

**Follow-up / Discussion:**
Use try-finally to remove

---

## 11. Semaphore and CountDownLatch

**Answer:**
Semaphore for permits; CountDownLatch for one-time waits

**Complexity:** Practical

**Follow-up / Discussion:**
CyclicBarrier vs CountDownLatch

---

## 12. wait/notify vs Condition

**Answer:**
Condition supports multiple wait-sets and more features

**Complexity:** Practical

**Follow-up / Discussion:**
Spurious wakeups handling

---

## 13. Testing concurrent code

**Answer:**
Use jcstress, stress tests, deterministic frameworks

**Complexity:** Operational

**Follow-up / Discussion:**
Reproducing production bugs

---

## 14. Non-blocking algorithms and backoff

**Answer:**
CAS-based structures and exponential backoff to reduce contention

**Complexity:** Advanced

**Follow-up / Discussion:**
Design low-latency queues

---

## 15. Reactive streams and backpressure

**Answer:**
Publisher-Subscriber model with demand signalling

**Complexity:** Design

**Follow-up / Discussion:**
Bridging blocking code

---

## 16. Graceful shutdown of thread pools

**Answer:**
Stop accepting tasks, await termination, cancel long tasks

**Complexity:** Operational

**Follow-up / Discussion:**
Handling interrupts

---

## 17. Interrupts and cancellation

**Answer:**
Cooperative cancellation via interrupt flag and InterruptedException

**Complexity:** Practical

**Follow-up / Discussion:**
Cleanup patterns

---

## 18. Memory consistency and happens-before

**Answer:**
Edges created by synchronized/volatile/start/join

**Complexity:** Conceptual

**Follow-up / Discussion:**
Example reorder bugs

---

## 19. Lock-free data structures overview

**Answer:**
Examples and tradeoffs (disruptor, ring buffers)

**Complexity:** Advanced

**Follow-up / Discussion:**
Use-cases

---

## 20. Performance profiling multithreaded apps

**Answer:**
Use async-profiler, JFR, thread dump analysis

**Complexity:** Operational

**Follow-up / Discussion:**
Identify contention hotspots

---

## 21. Designing async pipelines

**Answer:**
Message brokers, partitioning, idempotent workers

**Complexity:** Operational

**Follow-up / Discussion:**
DLQ handling and retries

---

## 22. Concurrent collections overview

**Answer:**
BlockingQueue, ConcurrentLinkedQueue, CopyOnWriteArrayList use-cases

**Complexity:** Practical

**Follow-up / Discussion:**
Choosing right collection

---

## 23. CAS ABA problem and solutions

**Answer:**
ABA and using stamps/counters to mitigate

**Complexity:** Advanced

**Follow-up / Discussion:**
AtomicMarkableReference example

---

## 24. ReadWriteLock and read-optimized patterns

**Answer:**
ReentrantReadWriteLock for many-read-few-write workloads

**Complexity:** Practical

**Follow-up / Discussion:**
Write-starvation concerns

---

## 25. Thread safety design principles

**Answer:**
Immutability, confinement, using concurrent libraries over custom locks

**Complexity:** Design

**Follow-up / Discussion:**
Refactor a non-thread-safe class

---

