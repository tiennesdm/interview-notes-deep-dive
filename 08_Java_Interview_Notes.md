# Java — Basic to Advanced Interview Preparation Notes

> **Target Roles:** Backend Java Engineer, Senior Java / Spring Boot Engineer, Staff Distributed Systems Architect
> **Difficulty Progression:** `Basic → Intermediate → Advanced → Staff/Architect`
> **Stack Scope:** Java 8–21 LTS, JVM Internals & GC (G1/ZGC), Collections Internals, Concurrency & Virtual Threads (Project Loom), Records / Sealed Classes / Pattern Matching, Spring Boot 3, JPA/Hibernate, Resilience4j, Kafka

---

## Table of Contents

1. [Fundamentals (Basic)](#1-fundamentals-basic)
2. [Core Mechanics & Internals (Intermediate)](#2-core-mechanics--internals-intermediate)
3. [Advanced & Production Patterns](#3-advanced--production-patterns)
4. [Architecture Diagram](#4-architecture-diagram)
5. [Top 24 Interview Questions & Deep Answers](#5-top-24-interview-questions--deep-answers)
6. [Common Pitfalls & Anti-Patterns](#6-common-pitfalls--anti-patterns)
7. [2-Minute Quick Revision Cheat Sheet](#7-2-minute-quick-revision-cheat-sheet)

---

## 1. Fundamentals (Basic)

### 1.1 OOP Pillars & SOLID Design Principles
- **Encapsulation:** Hide internal state behind validated methods (`private` fields + controlled APIs).
- **Abstraction:** Expose contracts (`interface` / `abstract class`) independent of implementation.
- **Inheritance:** `IS-A` relationship (prefer **composition over inheritance** to avoid fragile base classes).
- **Polymorphism:** Compile-time (method overloading) vs Runtime (dynamic method dispatch / overriding).

**SOLID Cheat Table:**
| Principle | One-Line Rule |
| :--- | :--- |
| **S**ingle Responsibility | One class = one reason to change |
| **O**pen / Closed | Open for extension (interfaces/strategy), closed for modification |
| **L**iskov Substitution | Subtypes must be safely substitutable for base types |
| **I**nterface Segregation | Many cohesive small interfaces > one fat interface |
| **D**ependency Inversion | Depend on abstractions, inject implementations (Spring IoC) |

### 1.2 `String`, `StringBuilder`, `StringBuffer` & String Pool
- **`String` is immutable & `final`:** Safe for HashMap keys, thread-safe, cached hash code, stored in **String Pool** (inside Heap since Java 7) for literals.
- **`StringBuilder`:** Mutable, **not thread-safe**, fastest for single-threaded concatenation.
- **`StringBuffer`:** Mutable, **synchronized** (legacy, slower).
- `==` compares **object references**; `.equals()` compares **logical value** (always override `hashCode()` whenever you override `equals()`!).

### 1.3 `equals()` and `hashCode()` Contract
1. Reflexive, symmetric, transitive, consistent.
2. If `a.equals(b)` is `true`, then **`a.hashCode() == b.hashCode()` MUST be `true`**.
3. Equal hash codes do **NOT** imply equality (hash collision).
4. **Never mutate fields used in `hashCode()`** while an object is stored inside a `HashMap` or `HashSet` (becomes permanently unreachable!).

### 1.4 Exception Hierarchy
- `Throwable` → `Error` (unrecoverable JVM issues: `OutOfMemoryError`, `StackOverflowError`) and `Exception`:
  - **Checked** (`IOException`, `SQLException`): Must be caught or declared with `throws`.
  - **Unchecked** (`RuntimeException`: `NullPointerException`, `IllegalArgumentException`): Programming bugs / domain failures.
- Always prefer **try-with-resources** (`AutoCloseable`) for streams, connections, and locks.

### 1.5 Pass-by-Value Rule (Classic Trap)
Java is **strictly pass-by-value**. For objects, the **value of the reference** (pointer copy) is passed:
- Mutating the object's fields inside a method **is visible** to the caller.
- Reassigning the parameter (`obj = new Foo()`) inside a method **is NOT visible** to the caller.

---

## 2. Core Mechanics & Internals (Intermediate)

### 2.1 JVM Architecture & Memory Areas
- **ClassLoader Subsystem:** Loading → Linking (Verify, Prepare, Resolve) → Initialization. Uses **Parent Delegation Model** (Bootstrap → Platform → Application ClassLoader) to prevent spoofing core JDK classes like `java.lang.String`.
- **Heap (Shared across threads):** Young Gen (`Eden` + `S0`/`S1` Survivor spaces) + Old/Tenured Gen. Stores object instances & arrays.
- **Metaspace (Native OS memory, Java 8+):** Replaced PermGen; stores class metadata, method bytecode, runtime constant pool. Bounded by `-XX:MaxMetaspaceSize`.
- **Thread-Private Areas:** JVM Stack (frames, local vars, operand stack), PC Register, Native Method Stack.
- **Execution Engine:** Interpreter + **JIT Compiler** (C1 client / C2 server **Tiered Compilation** compiles hot methods to native machine code) + **Garbage Collector**.

### 2.2 Garbage Collectors Comparison (Java 17/21 LTS)

| GC | Flag | Target Workload | Pause Times | Key Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Serial** | `-XX:+UseSerialGC` | Tiny CLI / single-core | High (STW) | Single-threaded mark-sweep-compact |
| **Parallel** | `-XX:+UseParallelGC` | Batch / max throughput | High (STW) | Multi-threaded STW |
| **G1 GC** *(default)* | `-XX:+UseG1GC` | Balanced web/microservices | Predictable (~10–200ms) | Region-based heap, remembers cross-region refs, collects garbage-first |
| **ZGC (Generational)** | `-XX:+UseZGC -XX:+ZGenerational` | Ultra-low-latency / huge heaps (GB–TB) | **< 1ms (sub-ms)** | Concurrent colored pointers + load barriers |

### 2.3 Collections Internals: `HashMap` vs `ConcurrentHashMap`

**`HashMap` (Java 8+):**
- Backing array of buckets (`Node<K,V>[]`), default capacity **16**, load factor **0.75** (resizes/doubles at `16 × 0.75 = 12`).
- Hash index: `(n - 1) & (h ^ (h >>> 16))` (spreads high bits to reduce collisions; requires capacity = power of 2).
- **Treeification:** When a single bucket exceeds **8 nodes** (and table capacity ≥ 64), the linked list converts to a **Red-Black Tree** (`O(n)` → `O(log n)` worst-case lookup). Untreeifies below **6 nodes**.
- Allows **1 `null` key** and multiple `null` values. **NOT thread-safe** (Java 7 could infinite-loop during resize).

**`ConcurrentHashMap` (Java 8+):**
- **No global lock** and **no segment locking** (replaced Java 7 `Segment[]`).
- Reads (`get()`) are **lock-free** (`volatile` reads).
- Writes use **CAS (Compare-And-Swap)** for empty buckets and **`synchronized` on only the first node (bucket head)** for hash collisions!
- Does **NOT allow `null` keys or `null` values** (ambiguity in concurrent `get()` vs `containsKey()`).
- Iterators are **weakly consistent** (never throw `ConcurrentModificationException`).

### 2.4 Java Memory Model (JMM) & Synchronization
- **Visibility & Ordering:** Modern CPUs cache variables in L1/L2 caches and reorder instructions. `happens-before` guarantees define when writes by one thread are guaranteed visible to another.
- **`volatile`:** Guarantees **visibility** and prevents instruction reordering (memory barrier), but **NOT atomicity** (`count++` is read-modify-write — race condition!).
- **Atomics (`AtomicInteger`, `LongAdder`):** Lock-free CAS via CPU instructions (`cmpxchg`). Use `LongAdder` under extreme write contention (striped cells).
- **`synchronized` vs `ReentrantLock`:** `ReentrantLock` adds `tryLock(timeout)`, interruptible lock acquisition (`lockInterruptibly()`), fairness policy, and multiple `Condition` queues. Always unlock in `finally`.

### 2.5 Thread Pools & `CompletableFuture`
Never use `Executors.newFixedThreadPool()` blindly in production (uses **unbounded** `LinkedBlockingQueue` → OOM under backpressure). Prefer explicit `ThreadPoolExecutor` with bounded queue and rejection policy (`CallerRunsPolicy` / `AbortPolicy`).

```java
CompletableFuture<User> userF = CompletableFuture.supplyAsync(() -> fetchUser(id), ioExecutor);
CompletableFuture<List<Order>> ordersF = CompletableFuture.supplyAsync(() -> fetchOrders(id), ioExecutor);

DashboardDto dto = userF
    .thenCombine(ordersF, DashboardDto::new)
    .orTimeout(2, TimeUnit.SECONDS)
    .exceptionally(ex -> DashboardDto.fallback(id))
    .join();
```
> **Rule:** Always pass a dedicated `Executor` to `supplyAsync`/`thenApplyAsync` so blocking I/O does **not** starve the shared `ForkJoinPool.commonPool()`.

---

## 3. Advanced & Production Patterns

### 3.1 Java 8–21 Modern Features (High-Frequency Interview Topics)
- **Java 8:** Lambdas, Functional Interfaces (`Predicate`, `Function`, `Consumer`, `Supplier`), **Streams API** (lazy intermediate ops vs terminal op — single-use!), `Optional`, `java.time` (immutable thread-safe dates).
- **Java 11:** `var` (local type inference, Java 10), `HttpClient`, `String.isBlank/strip/repeat`, `List.of/Map.of` (immutable collections).
- **Java 17 (LTS):** **`record`** (immutable data carriers with auto `equals`/`hashCode`/`toString`), **`sealed` classes/interfaces** (restricted inheritance hierarchy), Text Blocks (`"""`), `switch` expressions.
- **Java 21 (LTS):** **Virtual Threads (Project Loom)**, **Pattern Matching for `switch`**, Record Patterns (deconstruction), Sequenced Collections (`getFirst()`, `getLast()`).

```java
// Sealed interface + Records + Exhaustive Pattern Matching (Java 21)
sealed interface PaymentResult permits Approved, Declined, Pending {}
record Approved(String txId, long amountCents) implements PaymentResult {}
record Declined(String reason) implements PaymentResult {}
record Pending(String retryToken) implements PaymentResult {}

String describe(PaymentResult r) {
    return switch (r) {
        case Approved(var txId, var amt) -> "Paid " + amt + " (" + txId + ")";
        case Declined(var reason)        -> "Failed: " + reason;
        case Pending(var token)          -> "Retry with " + token;
        // Compiler enforces exhaustiveness — no default branch needed!
    };
}
```

### 3.2 Virtual Threads (Project Loom — Java 21)
- Traditional **Platform Threads** map **1:1 to OS kernel threads** (~1MB stack each → max a few thousand threads).
- **Virtual Threads** are lightweight user-mode threads managed by the JVM (**M:N scheduling** onto a small `ForkJoinPool` of carrier OS threads). Millions can coexist with ~KB heap-allocated continuation stacks.
- When a virtual thread hits blocking I/O (JDBC, `HttpClient`, `LockSupport.park`), the JVM **unmounts** it from the carrier thread so other virtual threads run immediately.
- **Use case:** High-throughput **blocking I/O** microservices (replaces complex reactive WebFlux chains for many workloads).
- **Pinning caveat (Java 21):** Entering a `synchronized` block/method and performing blocking I/O *pins* the virtual thread to its carrier OS thread (fixed in Java 24 JEP 491; on Java 21 prefer `ReentrantLock`). Do **NOT** pool virtual threads — create one per task (`Executors.newVirtualThreadPerTaskExecutor()`).

### 3.3 Spring Boot 3 Internals (IoC, DI, AOP, Transactions)
- **IoC / Dependency Injection:** Spring `ApplicationContext` creates, wires, and manages **singleton beans** (by default). Always prefer **constructor injection** (immutable `final` fields, easy unit testing, prevents circular dependencies).
- **AOP & Dynamic Proxies:** `@Transactional`, `@Async`, `@Cacheable` work by wrapping beans in a **proxy** (CGLIB subclass proxy or JDK dynamic interface proxy).
  - **Classic Self-Invocation Trap:** Calling `this.saveOrder()` from another method inside the **same bean** bypasses the Spring proxy → `@Transactional` / `@Async` **silently does nothing**!
- **`@Transactional` Rules:**
  - By default, rolls back only on **unchecked exceptions** (`RuntimeException` & `Error`), NOT checked exceptions unless `rollbackFor = Exception.class`.
  - Keep transactions **short** — NEVER make external HTTP/Kafka calls inside an open DB transaction (exhausts HikariCP connection pool!).
  - Know Propagation (`REQUIRED` default, `REQUIRES_NEW` suspends outer tx, `MANDATORY`) and Isolation (`READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`).

### 3.4 JPA / Hibernate Performance & The N+1 Query Problem
- Fetching 100 `Property` entities with lazy `@OneToMany` `images` and iterating `property.getImages()` triggers **1 query for properties + 100 separate SELECTs for images** = **101 queries**!
- **Fixes:**
  1. `JOIN FETCH` in JPQL (`SELECT DISTINCT p FROM Property p LEFT JOIN FETCH p.images`) — caution with pagination (Hibernate loads all rows into RAM if combining `JOIN FETCH` collection + `Pageable`!).
  2. `@EntityGraph(attributePaths = {"images"})` on Spring Data repository methods.
  3. **`@BatchSize(size = 50)`** / `default_batch_fetch_size` (turns 100 queries into 2 `WHERE property_id IN (...)` queries — **safe with pagination**!).
  4. DTO Projections (`SELECT new com.app.SummaryDto(...)`) for read-only endpoints (skips Hibernate dirty-checking overhead).

### 3.5 Distributed Microservices Resilience (Resilience4j & Kafka)
- **Resilience4j:** Circuit Breaker (Closed → Open → Half-Open), Retry (with exponential backoff + jitter — **only for idempotent ops!**), Bulkhead (Semaphore/ThreadPool isolation), TimeLimiter, RateLimiter.
- **Transactional Outbox Pattern (Kafka):** Never dual-write to DB and Kafka in the same method (partial failure leaves systems inconsistent). Write business row + `outbox_events` row in **one local DB transaction**, then relay to Kafka via polling publisher or **Debezium CDC**.
- **Kafka Consumer Safety:** Partition key determines ordering; manual offset commits after processing; **idempotent consumer** (dedup table by `eventId`); **Dead Letter Topic (DLT)** for poison-pill messages.

---

## 4. Architecture Diagram

```mermaid
flowchart TB
    subgraph ClassLoad["ClassLoader Subsystem"]
        CL["Parent Delegation:\nBootstrap → Platform → Application"]
    end

    subgraph Runtime["JVM Runtime Data Areas"]
        Heap["Heap (Shared)\nYoung (Eden / S0 / S1) → Old Gen\n+ String Pool"]
        Meta["Metaspace (Native Memory)\nClass Metadata & Bytecode"]
        Stack["Thread-Private\nJVM Stacks + PC Registers"]
    end

    subgraph Engine["Execution Engine"]
        JIT["Interpreter + Tiered JIT\n(C1 / C2 Compiler)"]
        GC["Garbage Collector\n(G1 / Generational ZGC)"]
        Loom["Virtual Thread Scheduler\n(M:N onto Carrier Pool)"]
    end

    CL --> Meta
    Meta --> JIT
    Stack <--> JIT
    JIT <--> Heap
    GC --> Heap
    Loom --> Stack
```

---

## 5. Top 24 Interview Questions & Deep Answers

### Basic (1–6)
1. **Why is `String` immutable in Java?**
   Enables **String Pool** memory sharing, guarantees thread safety without synchronization, allows caching `hashCode()` (making `String` fast as `HashMap` keys), and provides security (file paths, class names, DB URLs cannot be mutated after validation).
2. **What happens if you override `equals()` without overriding `hashCode()`?**
   Two logically equal objects can produce different hash codes, landing in different buckets in `HashMap`/`HashSet`. `map.get(equalKey)` returns `null` and `HashSet` stores duplicates.
3. **Difference between `final`, `finally`, and `finalize()`?**
   `final` restricts reassignment (variable), overriding (method), or subclassing (class). `finally` always runs after `try`/`catch` (prefer try-with-resources). `finalize()` is deprecated/removed for being unpredictable and hurting GC performance — use `Cleaner` or `AutoCloseable`.
4. **Difference between `abstract class` and `interface` (Java 8+)?**
   Abstract classes can hold mutable instance state, constructors, and non-public members (single inheritance). Interfaces define contracts, support `default`/`static`/`private` methods, constants (`public static final`), and multiple implementation.
5. **What is the difference between `Comparable` and `Comparator`?**
   `Comparable` defines a class's **natural ordering** (`compareTo`, single implementation inside the class). `Comparator` defines **external/custom orderings** (`compare`, multiple strategies without modifying the class).
6. **Are Java Streams reusable?**
   No. A `Stream` can only be traversed once by a terminal operation (`collect`, `count`, `forEach`). Reusing it throws `IllegalStateException`.

### Intermediate (7–12)
7. **Walk through `HashMap.put(k, v)` internals in Java 8+.**
   Compute hash `(h = key.hashCode()) ^ (h >>> 16)` → bucket index `(n - 1) & hash` → if bucket empty, insert `Node`; else traverse linked list (or Red-Black Tree if treeified) checking `hash == e.hash && (k == e.key || k.equals(e.key))` → update value if found, else append → treeify if bucket > 8 and capacity ≥ 64 → resize (double array) if `size > threshold (capacity * loadFactor)`.
8. **How does `ConcurrentHashMap` achieve high concurrency in Java 8+?**
   Lock-free `volatile` reads, **CAS** insertion into empty buckets, and fine-grained `synchronized` locking only on the **head node of the single colliding bucket** (instead of locking the entire map or segment).
9. **Explain `volatile` vs `AtomicInteger` vs `synchronized`.**
   `volatile` ensures visibility & ordering only (NOT atomic compound ops like `x++`). `AtomicInteger` adds lock-free atomicity via CAS. `synchronized` provides mutual exclusion (atomicity + visibility + ordering) for multi-step critical sections.
10. **How does the JVM prevent someone from replacing `java.lang.String` with a malicious class?**
    The **Parent Delegation Model**: ClassLoaders always delegate loading upward to Bootstrap ClassLoader first. Since `java.lang.String` is found in core JDK modules by Bootstrap, an application-level version is never loaded.
11. **When would you choose G1 GC vs Generational ZGC?**
    **G1 GC** (default) is great for general microservices needing high throughput and predictable ~50–200ms pauses. **ZGC** (`-XX:+UseZGC -XX:+ZGenerational`) is ideal for latency-sensitive services or very large heaps (16GB–TB+) requiring **sub-millisecond (<1ms)** GC pauses.
12. **What is `OutOfMemoryError: Metaspace` vs `Java heap space`?**
    `Java heap space` means object instances fill `-Xmx` (memory leak or undersized heap). `Metaspace` means loaded class metadata exceeds `MaxMetaspaceSize` — commonly caused by dynamic proxy/classloader leaks during hot redeploys or excessive bytecode generation.

### Advanced (13–18)
13. **Explain Virtual Threads (Project Loom) and the pinning problem.**
    Virtual threads decouple Java concurrency from OS threads via M:N scheduling onto carrier threads. When blocked on I/O, they unmount cleanly. In Java 21, blocking inside a `synchronized` block **pins** the virtual thread to its carrier OS thread, reducing throughput — switch to `ReentrantLock` (or upgrade to Java 24+).
14. **Why does `@Transactional` fail on private methods or self-invocation in Spring?**
    Spring AOP creates a proxy wrapping the bean. Only **public** external calls routed *through the proxy* trigger transaction interceptors. Calling `this.method()` bypasses the proxy completely. Fix: move method to a separate bean or call via injected collaborator.
15. **How do you solve the Hibernate N+1 problem *with* pagination safely?**
    Combining collection `JOIN FETCH` with `Pageable` forces Hibernate to print `HHH90003004: firstResult/maxResults specified with collection fetch` and paginate in **Java memory** (OOM risk!). Instead: fetch page of IDs/entities first, then rely on **`@BatchSize(size = 50)`** or a second query `WHERE parent.id IN (:ids)` with `JOIN FETCH`.
16. **Explain `Double-Checked Locking` for Singleton and why `volatile` is mandatory.**
    Without `volatile`, instruction reordering can assign the non-null reference to `instance` **before** the constructor finishes initializing fields, letting another thread read a half-constructed object! `volatile` creates a happens-before memory barrier preventing that reordering.
17. **What are `sealed` classes and `record`s, and why do they improve domain modeling?**
    `record` eliminates boilerplate for immutable value objects. `sealed` restricts exactly which subtypes may implement an interface, allowing the compiler to enforce **exhaustive `switch` pattern matching** (Algebraic Data Types in Java).
18. **How does the Transactional Outbox pattern guarantee DB + Kafka consistency?**
    Both the domain state change and an event row in `outbox` are committed atomically in **one local ACID transaction**. A separate relay (CDC like Debezium or polling worker) publishes outbox rows to Kafka with at-least-once delivery; downstream consumers deduplicate by `eventId`.

### Real-World Scenario / Debugging (19–24)
19. **A Spring Boot service suddenly hits 100% CPU and latency spikes to 10s. How do you diagnose?**
    Capture 3 **thread dumps** (`jstack <pid>` or `jcmd <pid> Thread.print`) spaced 5s apart to find runnable hot threads/deadlocks/spin loops; check GC logs (`-Xlog:gc*`) for GC thrashing (heap near 100%); attach **JDK Flight Recorder (JFR)** / async-profiler to get a low-overhead flamegraph of exact CPU frames.
20. **Production API works fine at 50 RPS but hangs completely at 500 RPS with `HikariPool - Connection is not available`. Why?**
    Classic **connection pool starvation**: either a `@Transactional` method is making a slow external HTTP/Kafka call while holding a DB connection, a missing index is causing full table scans, or pool size isn't tuned. Fix: move external I/O **outside** `@Transactional`, add timeouts, inspect `pg_stat_activity` / slow query logs.
21. **Your Kubernetes Java container has a 2GB memory limit but gets `OOMKilled` (exit 137) even with `-Xmx1500m`. Why?**
    JVM total memory = **Heap (`-Xmx`) + Metaspace + Direct/Off-Heap Buffers (Netty/NIO) + Thread Stacks (`threads × -Xss`) + JIT CodeCache + Native GC structures**. With 1.5GB heap + 500 threads × 1MB stack, RSS blows past 2GB. Fix: set `-XX:MaxRAMPercentage=65.0`–`75.0` (container-aware JVM), cap Metaspace/DirectMemory, reduce thread stack or use Virtual Threads.
22. **A `HashMap` key object appears to "vanish" (`map.get(key)` returns `null` even though it was inserted). How?**
    A field included in `hashCode()` was mutated **after** insertion, so `get()` computes a different bucket index than where the entry lives. Always use immutable keys (`String`, `Integer`, `UUID`, `record`).
23. **How do you prevent duplicate Kafka processing when a consumer rebalances?**
    Rebalances can redeliver messages already processed before the offset committed. Make consumers **idempotent**: store processed `eventId` in a DB unique constraint (same tx as state change) or Redis `SETNX`, and configure `max.poll.interval.ms` above worst-case batch processing time to avoid unnecessary rebalances.
24. **When would you choose `CompletableFuture` vs Virtual Threads vs WebFlux?**
    Use **Virtual Threads** (Java 21+) for straightforward, debuggable, high-concurrency blocking JDBC/HTTP services. Use `CompletableFuture` for simple in-request fan-out of 2–4 independent calls. Use **WebFlux** only if you already have an end-to-end reactive driver stack (R2DBC, reactive Kafka) and need advanced Reactive Streams backpressure operators.

---

## 6. Common Pitfalls & Anti-Patterns

### 6.1 Calling External APIs Inside `@Transactional`
```java
// BAD: Holds HikariCP DB connection open for 2-5 seconds during Stripe HTTP call!
@Transactional
public void placeOrder(OrderReq req) {
    orderRepo.save(order);
    paymentClient.charge(req); // Network latency starves DB pool!
}

// GOOD: Commit intent first, call external API outside tx, reconcile via Outbox/Saga
Order order = orderService.createPendingOrder(req);
PaymentRes res = paymentClient.charge(req); // No DB connection held!
orderService.markPaidOrFailed(order.getId(), res);
```

### 6.2 Swallowing Exceptions or Checking `Optional.get()` Blindly
```java
// BAD: NoSuchElementException with zero context
User u = userRepo.findById(id).get();

// GOOD: Explicit domain exception
User u = userRepo.findById(id)
    .orElseThrow(() -> new UserNotFoundException(id));
```

### 6.3 Using `Executors.newFixedThreadPool()` in High-Load Services
```java
// BAD: Unbounded LinkedBlockingQueue silently eats heap until OOM!
ExecutorService pool = Executors.newFixedThreadPool(10);

// GOOD: Bounded queue + explicit rejection policy + named threads
ExecutorService pool = new ThreadPoolExecutor(
    10, 20, 60L, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(500),
    new ThreadPoolExecutor.CallerRunsPolicy()
);
```

### 6.4 Field Injection (`@Autowired`) & Mutable `HashMap` Keys
- Prefer **constructor injection** (works without Spring in unit tests, enforces immutability).
- Never use `==` to compare `Integer` (caching only covers `-128` to `127`!) or `String`.
- Never compare floating-point money with `double` — always use **`BigDecimal`** (constructed from `String`, not `double`!) or `long` minor units (cents).

---

## 7. 2-Minute Quick Revision Cheat Sheet

- **JVM Memory:** Heap (`Eden/S0/S1` → `Old`) + String Pool | Metaspace (native class metadata) | Thread Stacks + PC Register.
- **GC:** **G1 GC** (default, region-based ~50–200ms) | **Generational ZGC** (sub-ms pauses, huge heaps).
- **`HashMap` (8+):** cap 16, LF 0.75, power-of-2 bitmask, treeifies at **>8** (untreeifies <6), allows 1 `null` key.
- **`ConcurrentHashMap` (8+):** Lock-free `volatile` reads, **CAS** empty bucket, **`synchronized` bucket head**, NO nulls.
- **Concurrency:** `volatile` = visibility only (not atomic) | `Atomic*`/`LongAdder` = CAS | `ReentrantLock` = timeout/fair/interruptible.
- **Java 21:** **Records**, **Sealed Classes**, **Pattern Matching `switch`**, **Virtual Threads** (unmount on blocking I/O; avoid pinning in `synchronized` on Java 21).
- **Spring Traps:** Self-invocation bypasses `@Transactional` proxy | checked exceptions don't rollback by default | never call HTTP inside `@Transactional`.
- **Hibernate N+1:** `@BatchSize` (pagination-safe) or `JOIN FETCH` / `@EntityGraph` / DTO projections.
- **Microservices:** Resilience4j (Circuit Breaker, Bulkhead, TimeLimiter), **Transactional Outbox + Debezium**, idempotent Kafka consumers + DLT.
- **Production Diagnostics:** `jstack` / `jcmd`, **JFR / async-profiler**, `-XX:MaxRAMPercentage=70`, `BigDecimal` for money.


---
---

# Textbook Deep Dive Edition (Senior / Staff Level)

> The sections below extend the quick-reference notes into an exhaustive, production-battle-tested reference covering JVM/JMM internals, collections & GC algorithms, Virtual Threads, Spring/Hibernate internals, complete production blueprints, real outage war stories, 28 senior/staff questions & concurrency puzzles, and 2 machine-round coding problems.

---

## Deep Dive Part A: Runtime, JVM & Framework Internals

### A.1 JVM Memory Areas & Object Header Layout (64-bit HotSpot)

Every Java object on the heap consists of **Object Header + Instance Data + Alignment Padding** (aligned to **8-byte boundaries** by default):

```text
┌──────────────────────────────────────────────────────────────────────┐
│                   JAVA OBJECT LAYOUT (64-bit, Compressed OOPs ON)    │
├─────────────────────────────────┬────────────────────────────────────┤
│ Mark Word (8 bytes / 64 bits)   │ Lock state, identity hashCode, GC  │
│                                 │ age (4 bits, max 15), biased flag  │
├─────────────────────────────────┼────────────────────────────────────┤
│ Klass Pointer (4 bytes!)        │ Compressed pointer to Class meta   │
│ (8 bytes if -UseCompressedOOPs) │ in Metaspace                       │
├─────────────────────────────────┼────────────────────────────────────┤
│ [Array Length (4 bytes)]        │ ONLY for arrays                    │
├─────────────────────────────────┼────────────────────────────────────┤
│ Instance Fields (reordered!)    │ HotSpot packs: long/double → int/  │
│                                 │ float → short/char → byte/boolean  │
│                                 │ → object refs (to minimize gaps!)  │
├─────────────────────────────────┼────────────────────────────────────┤
│ Padding (0–7 bytes)             │ Ensures total size % 8 == 0        │
└─────────────────────────────────┴────────────────────────────────────┘
```

#### Mark Word Bit Layouts (Lock Escalation Path)
| State | Last 2–3 Bits | Stored Data |
|---|---|---|
| **Unlocked (Normal)** | `001` | 31-bit identity `hashCode` (lazy computed), 4-bit GC age (0–15) |
| **Lightweight Locked** | `00` | Pointer to lock record on owning thread's stack (CAS spin) |
| **Heavyweight Locked (Inflated)** | `10` | Pointer to OS `ObjectMonitor` mutex (parked threads, context switch) |
| **Marked for GC** | `11` | Forwarding pointer during evacuation |

> **Compressed OOPs (`-XX:+UseCompressedOops`):** Enabled by default for heaps **< 32 GB**. Because objects are 8-byte aligned (lowest 3 bits always `000`), a 32-bit OOP shifted left by 3 bits addresses `2^32 * 8 = 32 GB`! Crossing 32 GB (e.g., `-Xmx34g`) **disables** compressed OOPs, silently inflating every object reference from 4 bytes to 8 bytes — a 34 GB heap can actually hold **fewer objects** than a 31 GB heap! (Always keep heap at `<= 30–31g` or jump significantly higher, e.g., `>= 48g`.)

#### Key Runtime Data Areas
- **Heap (Shared):** Young (`Eden`, `S0`, `S1` or G1 regions) + Old/Tenured. String Intern Pool moved from PermGen to **Heap** in Java 7.
- **Metaspace (Native Memory, Shared):** Replaced PermGen in Java 8. Stores class metadata, constant pools, method bytecode. Grows up to OS RAM unless capped with `-XX:MaxMetaspaceSize=512m` (prevents dynamic classloader leaks from OOMing the container).
- **Direct Memory (Native, Off-Heap):** `ByteBuffer.allocateDirect()` (used by Netty, Kafka, NIO). Capped via `-XX:MaxDirectMemorySize`.
- **Thread Stack (Per Thread, `-Xss1m` default):** Stack frames (local variables array, operand stack, frame data). Note: **1,000 platform threads = ~1 GB virtual/committed stack memory**, whereas Virtual Threads store continuation frames on the Heap (few hundred bytes each!).

---

### A.2 Java Memory Model (JMM), Happens-Before, Barriers & False Sharing

Modern CPUs execute instructions out-of-order and buffer writes in per-core **Store Buffers** / **L1/L2 caches**. The JMM defines **Happens-Before (`hb`)** — a partial order guaranteeing that if `A hb B`, all memory writes in `A` are **visible** to `B` and appear ordered before `B`.

#### Core Happens-Before Rules (JSR-133)
1. **Program Order Rule:** Each action in a thread happens-before every subsequent action in that same thread (as-if-serial).
2. **Monitor Lock Rule:** `unlock(M)` happens-before every subsequent `lock(M)` on the same monitor.
3. **`volatile` Variable Rule:** A write to a `volatile` field happens-before every subsequent read of that same field.
4. **Thread Start Rule:** `t.start()` happens-before any action in thread `t`.
5. **Thread Join Rule:** All actions in thread `t` happen-before `t.join()` returns.
6. **Transitivity:** If `A hb B` and `B hb C`, then `A hb C`.

#### Memory Barriers Inserted for `volatile`
- **Before a `volatile` write:** **`StoreStore` barrier** (flushes prior normal writes so they become visible before the volatile write — **Release semantics**).
- **After a `volatile` write:** **`StoreLoad` barrier** (most expensive barrier on x86 — `lock addl` or `mfence` — prevents subsequent loads from reordering above the write).
- **After a `volatile` read:** **`LoadLoad` + `LoadStore` barriers** (**Acquire semantics** — no subsequent reads/writes can move above the volatile read).

#### `VarHandle` (Java 9+) — Fine-Grained Ordering Without `Unsafe`
```java
class LockFreeFlag {
    private boolean ready = false;
    private static final VarHandle READY;
    static {
        try {
            READY = MethodHandles.lookup().findVarHandle(LockFreeFlag.class, "ready", boolean.class);
        } catch (ReflectiveOperationException e) { throw new ExceptionInInitializerError(e); }
    }
    void publish() { READY.setRelease(this, true); }   // cheaper than volatile (no StoreLoad!)
    boolean isReady() { return (boolean) READY.getAcquire(this); }
}
```
Access modes: `Plain` (no guarantee) < `Opaque` (coherence/no tearing) < `Acquire/Release` (one-way fence) < `Volatile` (full sequential consistency).

#### False Sharing & `@Contended`
CPU caches transfer memory in **64-byte cache lines**. If Thread A writes field `x` and Thread B writes an *unrelated* field `y` that happens to sit in the **same 64-byte cache line**, MESI cache-coherence invalidations bounce the entire cache line back and forth between CPU cores — destroying throughput by **5x–20x**.
- **Fix:** Pad hot independent counters (`jdk.internal.vm.annotation.Contended` with `-XX:-RestrictContended`), or use **`LongAdder`** (which internally shards counters across a `@Contended` `Cell[]` array and sums them only on `.sum()`).

---

### A.3 `HashMap` & `ConcurrentHashMap` Internals (Java 8–21)

#### `HashMap` Bit-Spreading, Resize & Treeification
```java
// Hash spreading: XOR upper 16 bits into lower 16 bits so small tables still use high-entropy bits!
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
// Bucket index (ALWAYS power-of-2 capacity n):
int index = (n - 1) & hash;
```
- **Default initial capacity:** `16`, **Load factor:** `0.75f` → first resize at `12`.
- **Treeification thresholds (mitigates HashDoS O(n) → O(log n)):**
  - `TREEIFY_THRESHOLD = 8`: A bucket linked list converts to a **Red-Black Tree** when length `>= 8` **AND** `table.length >= MIN_TREEIFY_CAPACITY (64)`. (If table length `< 64`, it **resizes** instead of treeifying!)
  - `UNTREEIFY_THRESHOLD = 6`: During resize split, a tree converts back to a linked list if size drops to `<= 6` (hysteresis gap of 2 prevents thrashing).
- **Java 8 Resize Optimization:** Because capacity doubles (`n → 2n`), each entry's new index is **either** `oldIndex` (if `(e.hash & oldCap) == 0`) **or** `oldIndex + oldCap` — **zero re-hashing** needed!

#### `ConcurrentHashMap` (Java 8+) Locking & Cooperative Resize
Java 7 used 16 `Segment` locks (`ReentrantLock`). Java 8+ replaced segments with:
1. **Lock-free Reads (`get()`):** `Node.val` and `Node.next` are `volatile` + array read uses `tabAt()` (`Unsafe`/`VarHandle` volatile load). Zero locks acquired!
2. **Empty-Bucket Insert:** `casTabAt(tab, i, null, new Node(...))` — **pure lock-free CAS**.
3. **Collision Insert/Update:** `synchronized (firstNode)` — locks **only the single bucket head** (per-bin granularity).
4. **Cooperative Resize (`ForwardingNode`):**
   - When resizing starts, a thread places a special **`ForwardingNode` (`hash = MOVED = -1`)** into every migrated bucket pointing to `nextTable`.
   - Readers hitting a `ForwardingNode` simply redirect their lookup to `nextTable` (lock-free!).
   - **Other writer threads** hitting a `ForwardingNode` **join in and help migrate remaining buckets** (`helpTransfer()`), parallelizing resize across cores!
5. **`size()` / `mappingCount()`:** Uses a lock-free striped `CounterCell[]` (same design as `LongAdder`).
6. **Why `null` keys & values are forbidden:** In concurrent maps, `map.get(k) == null` is ambiguous — does it mean "key absent" or "key mapped to null"? In a single-threaded `HashMap` you can disambiguate with `containsKey(k)`; in a concurrent map the entry could change between `get()` and `containsKey()`.

---

### A.4 Garbage Collector Deep Comparison

| Collector | Design / Regions | Key Internal Algorithm | Typical Pause | Best Workload |
|---|---|---|---|---|
| **Serial GC** | Single-threaded Young/Old | Mark-Sweep-Compact | High (STW) | Tiny containers (`<100 MB`), CLI tools |
| **Parallel GC** | Multi-threaded STW | Throughput-focused parallel compaction | 100ms–seconds | Batch jobs, offline ETL (max throughput) |
| **G1 GC** (Default) | ~2048 equal regions (1–32 MB); Humongous (`>50%` region) | **RSet (Remembered Set)** per region + Card Table; **SATB** (Snapshot-At-The-Beginning) concurrent marking; evacuates garbage-richest regions first to meet `-XX:MaxGCPauseMillis` (default 200ms) | 20–200ms | General microservices (2–32 GB heap) |
| **Generational ZGC** (Java 21/23+) | Dynamic pages (small/medium/large), Young + Old | **Colored Pointers** (metadata bits inside 64-bit address: Marked0/Marked1/Remapped) + **Load Barriers** (self-healing pointer fix-up on read!) | **< 1 ms (sub-ms!)** independent of heap size (up to 16 TB) | Low-latency trading, real-time APIs, huge heaps |
| **Shenandoah GC** | Equal-sized regions | **Brooks / Load-Reference Barriers** for concurrent compaction (no colored pointers needed) | ~1–10 ms | Low-latency on OpenJDK/RedHat builds |

#### Humongous Allocations in G1 (Classic Production Trap!)
- Any object/array `> 50%` of a G1 region size (e.g., `> 1 MB` when region size is `2 MB`) is allocated directly in **Old Space as a Humongous Region** — skipping Young GC entirely!
- Frequent large `byte[]` allocations (e.g., serializing 2 MB JSON payloads) trigger constant concurrent marking cycles and **Full GCs** due to contiguous region fragmentation.
- **Fix:** Increase `-XX:G1HeapRegionSize=8m` (up to `32m`) or stream payloads instead of buffering entire arrays.

---

### A.5 Virtual Threads (Project Loom, Java 21+) Internals

Virtual Threads are lightweight JVM-managed threads (`java.lang.VirtualThread`) multiplexed **M:N** onto a small `ForkJoinPool` of OS **carrier threads** (default size = `Runtime.getRuntime().availableProcessors()`).

```text
Virtual Thread ──► mounts onto ──► Carrier Thread (OS Platform Thread)
     │
     │  Hits blocking JDBC / Socket / LockSupport.park() / Thread.sleep()
     ▼
JVM captures stack continuation (stack chunk object) → copies to HEAP!
Virtual Thread UNMOUNTS → Carrier Thread immediately runs another Virtual Thread!
     │
     │  OS epoll/kqueue notifies I/O ready
     ▼
Virtual Thread rescheduled onto ANY available Carrier Thread (stack restored!)
```

#### Virtual Thread **Pinning** (The #1 Production Gotcha on Java 21)
A Virtual Thread **cannot unmount** from its carrier thread (it gets **pinned**) in two situations on Java 21:
1. Inside a **`synchronized` block or method** while performing blocking I/O. *(Note: Fixed in **Java 24 via JEP 491** — Synchronize Virtual Threads Without Pinning!)*
2. Inside a **native method / JNI / Foreign Function frame** on the call stack.

**How to detect & fix pinning (Java 21):**
- Enable diagnostic flag: `-Djdk.tracePinnedThreads=full` (or JFR event `jdk.VirtualThreadPinned`).
- Replace `synchronized` around I/O or slow operations with **`ReentrantLock`**.
- **Never pool Virtual Threads!** Creating a new virtual thread per task (`Executors.newVirtualThreadPerTaskExecutor()`) costs ~1 µs and ~few hundred bytes. To cap downstream concurrency (e.g., DB max 20 connections), use a **`Semaphore(20)`**, NOT a fixed thread pool!
- **Be careful with `ThreadLocal`:** If you spawn 500,000 virtual threads and each caches a 1 MB `SimpleDateFormat`/buffer in a `ThreadLocal`, you instantly OOM. Prefer **`ScopedValue`** (preview in 21–24, immutable, auto-cleaned, inherited cheaply across structured tasks).

---

### A.6 Spring Boot Auto-Configuration, Bean Lifecycle & `@Transactional` Proxies

#### How `@SpringBootApplication` Auto-Configuration Works
`@SpringBootApplication` = `@Configuration` + `@ComponentScan` + **`@EnableAutoConfiguration`**:
1. Reads **`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`** from every JAR on the classpath (replaced `spring.factories` in Spring Boot 3).
2. Filters candidates using **conditional annotations**:
   - `@ConditionalOnClass(DataSource.class)` (is driver JAR present?)
   - `@ConditionalOnMissingBean(DataSource.class)` (did user already define one? User always wins!)
   - `@ConditionalOnProperty(prefix = "spring.kafka", name = "enabled")`
3. Registers matching beans in order (`@AutoConfigureBefore` / `@AutoConfigureAfter`).

#### Complete Spring Bean Lifecycle (In Exact Execution Order)
1. **Instantiation** (constructor called via reflection).
2. **Populate Properties** (dependency injection: constructor / setter / `@Autowired` fields).
3. **`BeanNameAware` → `BeanFactoryAware` → `ApplicationContextAware`** callbacks.
4. **`BeanPostProcessor.postProcessBeforeInitialization()`** (e.g., `@PostConstruct` runs here via `CommonAnnotationBeanPostProcessor`).
5. **`InitializingBean.afterPropertiesSet()`** → custom `@Bean(initMethod = "...")`.
6. **`BeanPostProcessor.postProcessAfterInitialization()`** — **AOP Proxies (`@Transactional`, `@Async`, `@Cacheable`, `@Retryable`) are created HERE!**
7. **Bean Ready for Use.**
8. On shutdown: `@PreDestroy` → `DisposableBean.destroy()` → custom `destroyMethod`.

#### `@Transactional` Proxy Pitfalls (Guaranteed Interview Question!)
Spring implements `@Transactional` by wrapping your bean in a **CGLIB subclass proxy** (or JDK dynamic proxy for interfaces). The proxy opens a DB connection/tx, invokes the target method, and commits or rolls back.
1. **Self-invocation bypasses the proxy:** Calling `this.saveOrder()` from inside the same class invokes the raw target directly — `@Transactional` is **silently ignored**!
   - *Fix:* Extract into a separate `@Service` bean, or inject `ApplicationContext`/self-proxy (prefer extraction).
2. **Checked exceptions do NOT roll back by default:** Only `RuntimeException` and `Error` trigger rollback!
   - *Fix:* `@Transactional(rollbackFor = Exception.class)`.
3. **`private` / `final` / `static` methods cannot be proxied** by CGLIB (throws no error on `private` — silently ignored!).
4. **Transaction Propagation Levels:**
   | Propagation | Behavior if Outer TX Exists | If No Outer TX |
   |---|---|---|
   | `REQUIRED` (default) | Joins existing TX (shared rollback!) | Creates new TX |
   | `REQUIRES_NEW` | **Suspends outer TX** (holds **2 HikariCP connections!**) & starts new TX | Creates new TX |
   | `NESTED` | Creates JDBC **Savepoint** inside outer TX | Creates new TX |
   | `SUPPORTS` | Joins existing TX | Runs non-transactionally |
   | `MANDATORY` | Joins existing TX | Throws `IllegalTransactionStateException` |
   | `NOT_SUPPORTED` | Suspends outer TX | Runs non-transactionally |
   | `NEVER` | Throws exception | Runs non-transactionally |
   > **Trap:** Using `REQUIRES_NEW` inside an outer `@Transactional` method when your HikariCP pool is small can **deadlock the pool** (all connections held by suspended outer TXs waiting for a second connection!).

#### Hibernate L1 vs L2 Cache & Locking
- **L1 Cache (Persistence Context):** Mandatory, scoped to the **single Hibernate `Session` / `@Transactional` method**. Guarantees entity identity (`e1 == e2` for same ID within TX). Holds dirty-checking snapshots — **OOM trap** for batch inserts of 100k rows unless you call `em.flush(); em.clear();` every batch (e.g., every 50 rows).
- **L2 Cache (`Ehcache`/`Caffeine`/`Redis`):** Optional, shared across sessions (`SessionFactory`). Ideal for read-mostly reference tables (countries, currencies, configs).
- **Optimistic vs Pessimistic Locking:**
  - **Optimistic (`@Version private Long version;`):** No DB row lock during read. `UPDATE orders SET status=?, version=version+1 WHERE id=? AND version=?`. If 0 rows updated → throws `OptimisticLockException` (retry!). Best for low-contention web APIs.
  - **Pessimistic (`@Lock(LockModeType.PESSIMISTIC_WRITE)`):** Emits `SELECT ... FOR UPDATE`. Blocks concurrent writers until TX commits. Best for high-contention inventory/wallet balance debits (watch out for deadlocks — always lock rows in deterministic sorted ID order!).


---

## Deep Dive Part B: Complete Production Code Blueprints

### B.1 Thread-Safe Bounded Blocking Queue (`ReentrantLock` + Dual `Condition`)

Classic concurrency blueprint mirroring `ArrayBlockingQueue` — demonstrates why you use **two separate Conditions** (`notFull`, `notEmpty`) and **`while` loops** (never `if`!) to defend against spurious wakeups.

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public final class BoundedBlockingQueue<T> {
    private final Object[] ring;
    private int head = 0;
    private int tail = 0;
    private int count = 0;

    private final ReentrantLock lock = new ReentrantLock(false); // non-fair = higher throughput
    private final Condition notEmpty = lock.newCondition();
    private final Condition notFull  = lock.newCondition();

    public BoundedBlockingQueue(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("capacity must be > 0");
        this.ring = new Object[capacity];
    }

    public boolean offer(T item, long timeout, TimeUnit unit) throws InterruptedException {
        if (item == null) throw new NullPointerException("null items not allowed");
        long nanos = unit.toNanos(timeout);
        lock.lockInterruptibly();
        try {
            while (count == ring.length) {        // ALWAYS while(), never if()!
                if (nanos <= 0L) return false;
                nanos = notFull.awaitNanos(nanos);
            }
            ring[tail] = item;
            tail = (tail + 1) % ring.length;
            count++;
            notEmpty.signal();                    // wakes ONLY a waiting consumer (not producers!)
            return true;
        } finally {
            lock.unlock();
        }
    }

    @SuppressWarnings("unchecked")
    public T poll(long timeout, TimeUnit unit) throws InterruptedException {
        long nanos = unit.toNanos(timeout);
        lock.lockInterruptibly();
        try {
            while (count == 0) {
                if (nanos <= 0L) return null;
                nanos = notEmpty.awaitNanos(nanos);
            }
            T item = (T) ring[head];
            ring[head] = null;                    // prevent loitering (GC leak!)
            head = (head + 1) % ring.length;
            count--;
            notFull.signal();
            return item;
        } finally {
            lock.unlock();
        }
    }

    public int size() {
        lock.lock();
        try { return count; }
        finally { lock.unlock(); }
    }
}
```

---

### B.2 Resilient Spring Boot Kafka Consumer (Idempotency + Retry + Dead-Letter Topic)

Handles at-least-once delivery safely: deduplicates using a Postgres `UNIQUE` constraint on `event_id`, retries transient errors with exponential backoff, and routes poison-pill messages to a `.DLT` topic without stalling the partition.

```java
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.annotation.RetryableTopic;
import org.springframework.kafka.retrytopic.DltStrategy;
import org.springframework.kafka.support.Acknowledgment;
import org.springframework.retry.annotation.Backoff;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class PaymentEventConsumer {

    private final ProcessedEventRepository processedRepo;
    private final LedgerService ledgerService;

    public PaymentEventConsumer(ProcessedEventRepository processedRepo, LedgerService ledgerService) {
        this.processedRepo = processedRepo;
        this.ledgerService = ledgerService;
    }

    @RetryableTopic(
        attempts = "4", // 1 initial + 3 retries -> then DLT
        backoff = @Backoff(delay = 1000, multiplier = 3.0, maxDelay = 15_000),
        dltStrategy = DltStrategy.FAIL_ON_ERROR,
        exclude = { DeserializationException.class, IllegalArgumentException.class }
    )
    @KafkaListener(topics = "payments.completed", groupId = "ledger-service")
    @Transactional
    public void onPaymentCompleted(ConsumerRecord<String, PaymentCompletedEvent> record, Acknowledgment ack) {
        PaymentCompletedEvent event = record.value();
        try {
            // Atomic idempotency gate: UNIQUE constraint on event_id
            processedRepo.saveAndFlush(new ProcessedEvent(event.eventId(), record.topic()));
        } catch (DataIntegrityViolationException dup) {
            // Already processed by a previous redelivery — safe ACK and skip!
            ack.acknowledge();
            return;
        }

        ledgerService.postCreditEntry(event.accountId(), event.amountMinor(), event.currency());
        ack.acknowledge(); // commit offset only AFTER DB work succeeds
    }
}
```

---

### B.3 `CompletableFuture` Fan-Out / Fan-In with Per-Call Timeouts & Graceful Fallbacks

Fetches user profile, wallet balance, and loyalty points concurrently on a **bounded custom executor** (never polluting `ForkJoinPool.commonPool()` with blocking I/O!).

```java
import java.util.concurrent.*;

public class CheckoutAggregator {
    private final ExecutorService ioPool; // bounded ThreadPoolExecutor or VirtualThread executor

    public CheckoutAggregator(ExecutorService ioPool) {
        this.ioPool = ioPool;
    }

    public CheckoutView loadCheckout(String userId) {
        CompletableFuture<Profile> profileF = CompletableFuture
            .supplyAsync(() -> profileClient.get(userId), ioPool)
            .orTimeout(300, TimeUnit.MILLISECONDS); // Critical dependency: fail fast!

        CompletableFuture<Balance> walletF = CompletableFuture
            .supplyAsync(() -> walletClient.get(userId), ioPool)
            .completeOnTimeout(Balance.UNKNOWN, 250, TimeUnit.MILLISECONDS) // Graceful degradation!
            .exceptionally(ex -> Balance.UNKNOWN);

        CompletableFuture<Integer> pointsF = CompletableFuture
            .supplyAsync(() -> loyaltyClient.points(userId), ioPool)
            .completeOnTimeout(0, 200, TimeUnit.MILLISECONDS)
            .exceptionally(ex -> 0);

        // Wait for all 3 in parallel (total latency ≈ max(300, 250, 200) = ~300ms, NOT 750ms!)
        CompletableFuture.allOf(profileF, walletF, pointsF).join();

        return new CheckoutView(profileF.join(), walletF.join(), pointsF.join());
    }
}
```

---

### B.4 Production HikariCP & Resilience4j Configuration

Properly sized HikariCP pool using the PostgreSQL rule of thumb: **`poolSize ≈ (core_count * 2) + effective_spindle_count`** (usually **10–20** per pod, NOT 200!).

```java
@Configuration
public class ResilienceAndPoolConfig {

    @Bean
    public HikariDataSource dataSource(DataSourceProperties props) {
        HikariConfig cfg = new HikariConfig();
        cfg.setJdbcUrl(props.getUrl());
        cfg.setUsername(props.getUsername());
        cfg.setPassword(props.getPassword());
        cfg.setMaximumPoolSize(16);
        cfg.setMinimumIdle(4);
        cfg.setConnectionTimeout(2_000);       // fail fast instead of queuing 30s!
        cfg.setMaxLifetime(1_500_000);         // 25m (< AWS RDS/NAT 30m idle kill)
        cfg.setIdleTimeout(600_000);           // 10m
        cfg.setLeakDetectionThreshold(5_000);  // logs stack trace if tx held >5s!
        cfg.setPoolName("orders-hikari-pool");
        return new HikariDataSource(cfg);
    }

    @Bean
    public CircuitBreakerRegistry circuitBreakerRegistry() {
        CircuitBreakerConfig cbCfg = CircuitBreakerConfig.custom()
            .slidingWindowType(CircuitBreakerConfig.SlidingWindowType.COUNT_BASED)
            .slidingWindowSize(20)
            .minimumNumberOfCalls(10)
            .failureRateThreshold(50.0f)
            .waitDurationInOpenState(Duration.ofSeconds(15))
            .permittedNumberOfCallsInHalfOpenState(3)
            .slowCallDurationThreshold(Duration.ofMillis(800))
            .slowCallRateThreshold(70.0f)
            .build();
        return CircuitBreakerRegistry.of(cbCfg);
    }
}
```

---

## Deep Dive Part C: System Design & Performance War Stories (5 Real Outages)

### C.1 HikariCP Pool Exhaustion from HTTP Call Inside `@Transactional`
- **Symptom:** Entire microservice stops responding (`SQLTransientConnectionException: Connection is not available, request timed out after 30000ms`), yet PostgreSQL CPU is only 8% with zero slow queries.
- **Evidence:** `leakDetectionThreshold=5000` logs stack traces pointing to `OrderService.placeOrder()` → `RestTemplate.postForEntity("https://api.stripe.com/...")`. `jstack` shows all 20 Tomcat threads blocked on socket read while holding HikariCP connections.
- **Root Cause:** Stripe suffered a 4-second latency spike. Because `placeOrder()` was annotated `@Transactional`, every request held a scarce DB connection idle across the external HTTP round trip.
- **Exact Fix:** Split DB persistence and external HTTP into separate transactions (Pending → HTTP outside TX → Paid/Failed), add Resilience4j `TimeLimiter` (2s) + `CircuitBreaker`, and apply the **Transactional Outbox** pattern for guaranteed consistency.

### C.2 Hibernate Batch Insert `OutOfMemoryError` & Slow Commit
- **Symptom:** Nightly import job inserting 200,000 rows crashes after 12 minutes with `java.lang.OutOfMemoryError: Java heap space`.
- **Evidence:** Heap dump (`jmap -dump:format=b,file=heap.hprof`) analyzed in Eclipse MAT shows `org.hibernate.engine.internal.StatefulPersistenceContext` retaining **200,000 entity instances + 200,000 dirty-checking snapshot arrays** (`1.9 GB`).
- **Root Cause:** Hibernate's **L1 cache** caches every managed entity until the transaction ends.
- **Exact Fix:** Enable JDBC batching (`hibernate.jdbc.batch_size=50`, `order_inserts=true`), call `entityManager.flush(); entityManager.clear();` every 50 rows — or use Spring `JdbcTemplate.batchUpdate()` / PostgreSQL `COPY`.

### C.3 Virtual Thread Pinning Stall on Java 21
- **Symptom:** After migrating a Spring Boot 3.2 service to Virtual Threads, throughput *dropped* 60% under load with mysterious 2-second tail spikes.
- **Evidence:** Running with `-Djdk.tracePinnedThreads=full` printed repeated pinning stack traces inside an older JDBC driver's `synchronized` block during socket reads!
- **Root Cause:** All 8 carrier threads (`availableProcessors() = 8`) were simultaneously **pinned** by `synchronized` methods performing blocking I/O, starving 1,500 queued virtual threads.
- **Exact Fix:** Upgrade JDBC/pool driver to virtual-thread-friendly versions (replaced `synchronized` with `ReentrantLock`), or upgrade runtime to **Java 24+ (JEP 491)** where `synchronized` unmounts cleanly without pinning.

### C.4 G1 GC Full-GC Pause Storm from Humongous Allocations
- **Symptom:** Service suffers 3–6 second stop-the-world pauses every 2 minutes, causing Kafka consumer group rebalances (`max.poll.interval.ms` exceeded).
- **Evidence:** GC log (`-Xlog:gc*:file=gc.log`) shows `Pause Young (Concurrent Start) (G1 Humongous Allocation)` followed by `Pause Full (G1 Compaction Pause) 4820ms`!
- **Root Cause:** Region size was `2 MB`, so any serialized JSON `byte[]` > `1 MB` went straight into Old Space as a Humongous allocation, fragmenting regions until evacuation failed.
- **Exact Fix:** Increase `-XX:G1HeapRegionSize=8m`, stream large JSON responses directly to `OutputStream` instead of `byte[]`, and monitor `gc.pause` p99 in Prometheus.

### C.5 `Metaspace` OOM Leak from Dynamic Class Generation
- **Symptom:** Pod restarts every ~36 hours with `java.lang.OutOfMemoryError: Metaspace` even though Heap usage is only 35%.
- **Evidence:** `jcmd <pid> VM.metaspace` shows committed Metaspace climbing linearly by 25 MB/hour; heap dump shows thousands of generated `com.sun.proxy.$Proxy*` / `Jackson` / `Groovy` classes retained by a custom cache.
- **Root Cause:** A rule engine compiled dynamic scripts with `new ScriptEngine().eval()` on every request without caching compiled `CompiledScript` objects or releasing the `ClassLoader`.
- **Exact Fix:** Cache compiled scripts by content hash in a bounded `Caffeine` cache, explicitly set `-XX:MaxMetaspaceSize=512m` so leaks surface fast with alerts, and upgrade libraries causing dynamic proxy proliferation.


---

## Deep Dive Part D: 28 Additional Senior / Staff Interview Questions & Deep Answers

### Tricky Output-Prediction & Core Java Puzzles

1. **What does this print?**
   ```java
   Integer a = 127, b = 127;
   Integer c = 128, d = 128;
   System.out.println((a == b) + " " + (c == d));
   ```
   **Answer:** `true false`. `Integer.valueOf()` caches values from **`-128` to `127`** (Flyweight pattern). `a` and `b` point to the same cached object; `c` and `d` are distinct heap objects. Always use `.equals()` for boxed comparisons!

2. **What does this print?**
   ```java
   public static int test() {
       try { return 1; }
       finally { return 2; }
   }
   ```
   **Answer:** `2`! A `return` inside `finally` **silently overrides** both `try` return values AND any thrown exception (never return from `finally` in real code!).

3. **String Pool puzzle:**
   ```java
   String s1 = "java";
   String s2 = new String("java");
   String s3 = s2.intern();
   System.out.println((s1 == s2) + " " + (s1 == s3));
   ```
   **Answer:** `false true`. `s1` lives in the String Pool; `new String("java")` forces a fresh heap allocation (`s2`). `intern()` returns the canonical pooled reference (`s1`).

4. **Why is double-checked locking (DCL) broken *without* `volatile`?**
   ```java
   private static volatile Singleton instance; // volatile is MANDATORY!
   public static Singleton get() {
       if (instance == null) {
           synchronized (Singleton.class) {
               if (instance == null) instance = new Singleton();
           }
       }
       return instance;
   }
   ```
   `new Singleton()` compiles to 3 steps: (1) allocate memory, (2) invoke constructor, (3) assign reference to `instance`. Without `volatile`, the JIT/CPU can **reorder steps 2 and 3**, causing another thread to see a **non-null, half-constructed object**! `volatile` prevents reordering via release/acquire semantics.

5. **Can a `static` method be overridden in Java?**
   No — it is **method hiding**, resolved at **compile time** based on the **reference type**, NOT the runtime object type (no dynamic polymorphism).

### Concurrency, JVM & Collections Deep Dives

6. **Explain `ReentrantLock` vs `synchronized` — when do you choose which?**
   Use `synchronized` for simple, short critical sections (JVM optimizes it well and releases lock automatically). Use `ReentrantLock` when you need: `tryLock(timeout)` (deadlock avoidance), `lockInterruptibly()`, **multiple `Condition` queues**, optional fairness (`new ReentrantLock(true)`), or **Virtual Thread pinning avoidance** on Java 21.

7. **What is the difference between `CountDownLatch`, `CyclicBarrier`, and `Semaphore`?**
   - `CountDownLatch`: One-shot gate (`countDown()` cannot be reset). Main thread waits until `N` tasks finish.
   - `CyclicBarrier`: Reusable rendezvous point where `N` threads wait for each other (optional barrier action callback).
   - `Semaphore`: Controls concurrent access permits (`N` resources, e.g., limiting DB/API concurrency under Virtual Threads).

8. **Why is `ThreadPoolExecutor` preferred over `Executors.newFixedThreadPool()` & `newCachedThreadPool()`?**
   - `newFixedThreadPool`: Uses an **unbounded `LinkedBlockingQueue`** (`Integer.MAX_VALUE`) → memory explodes under bursts!
   - `newCachedThreadPool`: Has **`Integer.MAX_VALUE` max threads** → spawns 10,000 OS threads → `OutOfMemoryError: unable to create native thread`!
   Always construct `ThreadPoolExecutor` explicitly with a bounded queue + rejection policy (`CallerRunsPolicy` for natural backpressure).

9. **Explain `LongAdder` vs `AtomicLong` under heavy contention.**
   Under 32 threads incrementing a single counter, `AtomicLong` suffers massive **CAS retry loops + cache-line bouncing**. `LongAdder` stripes increments across a `@Contended` `Cell[]` array (each thread hits its own cell) and computes `.sum()` on read — **~10x higher write throughput** (at the cost of slightly relaxed read snapshot consistency).

10. **What is `ForkJoinPool` work-stealing?**
    Each worker thread has its own double-ended queue (`deque`). A thread pushes/pops its own subtasks from the **tail (LIFO, hot L1 cache)**, while idle threads steal tasks from other threads' **heads (FIFO, larger subtrees)**, minimizing contention and maximizing CPU utilization.

11. **Why must `equals()` and `hashCode()` obey their contract?**
    If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** hold. Otherwise, inserting `a` into a `HashMap`/`HashSet` and looking up `b` probes the **wrong bucket** and returns `null`. Also, **never mutate fields used in `hashCode()`** after inserting an object as a map key (creates an unfindable orphan entry = memory leak!).

12. **Explain `fail-fast` (`ArrayList`) vs `fail-safe` / weakly consistent (`CopyOnWriteArrayList`, `ConcurrentHashMap`) iterators.**
    - `ArrayList` tracks `modCount`; concurrent structural modification throws `ConcurrentModificationException` (best-effort!).
    - `CopyOnWriteArrayList` iterates over an **immutable array snapshot** (zero locking, great for tiny listener lists, terrible for frequent writes).
    - `ConcurrentHashMap` iterators are **weakly consistent** — never throw CME, reflect updates made during iteration opportunistically.

13. **Difference between `Comparable` and `Comparator`?**
    `Comparable<T>` defines natural ordering inside the class (`compareTo`). `Comparator<T>` defines external/multiple orderings (`Comparator.comparing(User::age).thenComparing(User::name)`). Note: For `TreeSet`/`TreeMap`, **consistency with `equals`** matters because `TreeMap` uses `compareTo == 0` for key equality!

14. **Explain `StampedLock` (Java 8+) and its optimistic read mode.**
    Provides 3 modes: write lock, pessimistic read lock, and **optimistic read** (`tryOptimisticRead()`, zero atomic write to cache line!). You read fields, then call `validate(stamp)`. If no writer intervened, you succeeded with **zero locking overhead**; otherwise fall back to pessimistic read lock. *(Warning: NOT reentrant!)*

15. **What is the difference between `String`, `StringBuilder`, and `StringBuffer`?**
    `String` is immutable (thread-safe, pooled). `StringBuilder` is mutable and **not thread-safe** (use for loops/local building). `StringBuffer` is mutable with `synchronized` methods (legacy, rarely needed).

16. **How does `try-with-resources` handle suppressed exceptions?**
    If the `try` block throws `Ex1` **AND** `close()` throws `Ex2`, `try-with-resources` propagates **`Ex1`** and attaches `Ex2` via `Ex1.addSuppressed(Ex2)` (unlike manual `finally`, which silently masked `Ex1`!).

17. **What are Java 21 **Records**, **Sealed Classes**, and **Exhaustive Pattern Matching `switch`**?**
    - `record Point(int x, int y) {}`: Immutable data carrier with auto-generated constructor, accessors, `equals`, `hashCode`, `toString`.
    - `sealed interface Result permits Ok, Err {}`: Restricts inheritance hierarchy so the compiler verifies **exhaustive `switch` expressions** with zero `default` branch!

18. **Why does `-Xmx34g` perform *worse* than `-Xmx31g` on HotSpot?**
    Crossing **~32 GB** disables **Compressed OOPs** (`-XX:+UseCompressedOops`), doubling every object reference from 4 bytes to 8 bytes (and Klass pointers from 4 to 8 bytes). Heap footprint bloats by ~15–25%, often fitting fewer live objects in 34 GB than 31 GB!

19. **How do you size JVM memory inside a Docker/Kubernetes container (`limits.memory: 2Gi`)?**
    Use **`-XX:MaxRAMPercentage=70.0`** (Java 11+ is container-cgroup aware!). Leaves ~30% (~600 MB) for Metaspace, thread stacks, DirectByteBuffers (Netty/Kafka), JIT Code Cache, and OS overhead. Never rely on default 25% MaxRAMPercentage (wastes 75% of paid RAM!).

20. **What is JFR (Java Flight Recorder) + `async-profiler`, and why is `async-profiler` often better than `jstack`?**
    `jstack` and JFR CPU sampling suffer from **safepoint bias** (threads only stop at JVM safepoints, hiding native/tight-loop hotspots). **`async-profiler`** uses Linux `perf_events` + `AsyncGetCallTrace` to sample **true wall-clock/CPU/alloc frames** with `<1%` overhead and zero safepoint bias.

### Spring Boot, Hibernate & Microservices Deep Dives

21. **Explain Spring's circular dependency handling (why constructor injection fails fast).**
    With field/setter injection, Spring resolves cycles using a **3-level singleton cache** (`singletonObjects`, `earlySingletonObjects`, `singletonFactories`). With **constructor injection**, Spring **cannot** instantiate either bean first → fails fast with `BeanCurrentlyInCreationException` (which is **good** — it exposes bad architecture!). Spring Boot 2.6+ disables circular references by default.

22. **What is the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?**
    All are stereotypes of `@Component` for component scanning. **`@Repository`** adds automatic **persistence exception translation** (`SQLException` / Hibernate exceptions → Spring `DataAccessException` hierarchy). `@Service` is semantic intent; `@RestController` adds `@ResponseBody`.

23. **How do Spring Boot `@Async` methods fail silently?**
    Same **AOP proxy pitfalls** as `@Transactional` (self-invocation bypasses proxy). Plus, default executor is `SimpleAsyncTaskExecutor` (creates a brand-new OS thread per call with **no pooling**!). Always define a bounded `ThreadPoolTaskExecutor` bean and an `AsyncUncaughtExceptionHandler` for `void` async methods.

24. **How does Spring Security filter chain (`SecurityFilterChain`) work in Spring Boot 3?**
    Requests pass through `DelegatingFilterProxy` → `FilterChainProxy` → ordered filters (`CorsFilter`, `CsrfFilter`, `BearerTokenAuthenticationFilter`, `AuthorizationFilter`) **before** reaching `DispatcherServlet`. Use stateless JWT (`SessionCreationPolicy.STATELESS`) for REST microservices.

25. **Explain the Hibernate N+1 query problem and compare all 3 fixes.**
    Fetching `N` parent orders and lazily accessing `order.getItems()` runs `1 + N` SQL queries.
    - `JOIN FETCH`: Single SQL query, **breaks SQL `LIMIT/OFFSET` pagination** (loads entire table into RAM to paginate in memory!).
    - **`@BatchSize(size = 50)`**: Pagination-safe! Runs `1 + ceil(N/50)` queries using `WHERE order_id IN (?, ?, ...)`.
    - **DTO Projection / `@EntityGraph`**: Best for read-only APIs — fetches only required columns, zero dirty-checking overhead.

26. **What is the **Transactional Outbox Pattern** with Debezium CDC?**
    Solves dual-write inconsistency (DB commit succeeds, Kafka publish fails): inside a **single local DB transaction**, write both the domain row (`orders`) AND an event row (`outbox_events`). **Debezium** tails Postgres WAL (Write-Ahead Log) and publishes outbox rows to Kafka with guaranteed at-least-once delivery — zero 2-phase commit!

27. **How does Kafka consumer rebalancing work, and what causes a "rebalance storm"?**
    If processing a batch takes longer than `max.poll.interval.ms` (default 5 min), the broker assumes the consumer died and triggers a group rebalance, revoking partitions and re-delivering duplicates. Fix: lower `max.poll.records`, offload slow work, enable **`CooperativeStickyAssignor`** (incremental rebalancing without stopping the whole group!), and set static membership (`group.instance.id`).

28. **Explain **Read-Through vs Write-Through vs Cache-Aside** caching & Cache Stampede prevention.**
    - **Cache-Aside (most common):** App checks Redis → miss → reads DB → writes Redis with TTL.
    - **Cache Stampede fix:** When a hot key expires under 10k req/s, use **single-flight / distributed mutex**, **probabilistic early expiration**, or serve stale while refreshing asynchronously.

---

## Deep Dive Part E: 2 Complete Machine-Round Coding Problems

### E.1 Thread-Safe Token Bucket Rate Limiter (Per-Client, Zero Background Threads)

**Problem:** Implement an in-memory, thread-safe `RateLimiter` allowing `capacity` burst requests and refilling at `refillTokensPerSec`. Must **not** spawn background timer threads (lazy refill on access).

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicReference;

/**
 * Time:  O(1) amortized lock-free CAS per allowRequest()
 * Space: O(U) where U = active unique client IDs (in prod, use Caffeine with expireAfterAccess!)
 */
public final class TokenBucketRateLimiter {
    private final long capacity;
    private final double refillPerNano;

    private record BucketState(double tokens, long lastRefillNanos) {}
    private final ConcurrentHashMap<String, AtomicReference<BucketState>> buckets = new ConcurrentHashMap<>();

    public TokenBucketRateLimiter(long capacity, double refillTokensPerSec) {
        if (capacity <= 0 || refillTokensPerSec <= 0) {
            throw new IllegalArgumentException("capacity and refill rate must be > 0");
        }
        this.capacity = capacity;
        this.refillPerNano = refillTokensPerSec / 1_000_000_000.0;
    }

    public boolean allowRequest(String clientId) {
        long now = System.nanoTime(); // monotonic clock — immune to NTP jumps!
        AtomicReference<BucketState> ref = buckets.computeIfAbsent(
            clientId, k -> new AtomicReference<>(new BucketState(capacity, now))
        );

        while (true) {
            BucketState prev = ref.get();
            long elapsedNanos = Math.max(0L, now - prev.lastRefillNanos());
            double refilled = Math.min(capacity, prev.tokens() + elapsedNanos * refillPerNano);

            if (refilled < 1.0) {
                return false; // rate-limited (no state mutation needed)
            }

            BucketState next = new BucketState(refilled - 1.0, now);
            if (ref.compareAndSet(prev, next)) {
                return true;  // atomically consumed 1 token!
            }
            // CAS lost to concurrent thread for same clientId -> retry!
        }
    }
}
```
**Edge Cases & Production Hardening:** Uses `System.nanoTime()` (monotonic, handles NTP jumps). For unbounded client IDs (IPs), replace `ConcurrentHashMap` with **Caffeine** (`maximumSize(100_000).expireAfterAccess(10, TimeUnit.MINUTES)`) to prevent OOM. For multi-pod clusters, move to Redis + Lua atomic script.

---

### E.2 Thread-Safe O(1) LRU Cache (Doubly-Linked List + `HashMap` + `ReentrantLock`)

**Problem:** Implement a generic `LruCache<K, V>` with `get(K)` and `put(K, V)` in **O(1)** time. Explain why `LinkedHashMap(cap, 0.75f, true)` works, then write the explicit sentinel-node doubly-linked list version interviewers expect.

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.locks.ReentrantLock;

/**
 * Time:  O(1) get, O(1) put
 * Space: O(capacity)
 */
public final class LruCache<K, V> {
    private static final class Node<K, V> {
        final K key;
        V value;
        Node<K, V> prev, next;
        Node(K key, V value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> map;
    private final Node<K, V> head = new Node<>(null, null); // dummy MRU sentinel
    private final Node<K, V> tail = new Node<>(null, null); // dummy LRU sentinel
    private final ReentrantLock lock = new ReentrantLock();

    public LruCache(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("capacity must be > 0");
        this.capacity = capacity;
        this.map = new HashMap<>(capacity * 2);
        head.next = tail;
        tail.prev = head;
    }

    public V get(K key) {
        lock.lock();
        try {
            Node<K, V> node = map.get(key);
            if (node == null) return null;
            remove(node);
            insertFront(node);
            return node.value;
        } finally {
            lock.unlock();
        }
    }

    public void put(K key, V value) {
        lock.lock();
        try {
            Node<K, V> existing = map.get(key);
            if (existing != null) {
                existing.value = value;
                remove(existing);
                insertFront(existing);
                return;
            }
            if (map.size() == capacity) {
                Node<K, V> lru = tail.prev;
                remove(lru);
                map.remove(lru.key);
            }
            Node<K, V> created = new Node<>(key, value);
            map.put(key, created);
            insertFront(created);
        } finally {
            lock.unlock();
        }
    }

    private void remove(Node<K, V> node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void insertFront(Node<K, V> node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```
**Follow-up Optimization (Staff):** Single `ReentrantLock` serializes `get()` calls (because `get()` mutates recency list!). For read-heavy workloads at 500k QPS, use **striped/sharded LRU segments** or **Caffeine's W-TinyLFU** algorithm (which buffers access events in a ring buffer and replays them asynchronously, giving near-lock-free reads + higher hit rates than LRU!).


---

## Deep Dive Part F: Distributed Systems Blueprint, JVM Tuning Runbook & Diagnostics

### F.1 Complete Transactional Outbox Blueprint (Spring Boot + Postgres + Debezium)

Solves the **dual-write problem** (never publish to Kafka directly inside `@Transactional` because a Kafka failure or DB rollback silently creates ghost events or lost events).

```java
// 1. Outbox JPA Entity (written in the SAME DB transaction as the domain table)
@Entity
@Table(name = "outbox_events", indexes = {
    @Index(name = "idx_outbox_created", columnList = "created_at")
})
public class OutboxEvent {
    @Id
    private UUID id;

    @Column(nullable = false)
    private String aggregateType; // e.g., "ORDER"

    @Column(nullable = false)
    private String aggregateId;   // Kafka partition key -> preserves per-order ordering!

    @Column(nullable = false)
    private String eventType;     // e.g., "ORDER_CREATED"

    @Column(columnDefinition = "jsonb", nullable = false)
    private String payload;

    @Column(nullable = false)
    private Instant createdAt;

    protected OutboxEvent() {}

    public OutboxEvent(String aggregateType, String aggregateId, String eventType, String payload) {
        this.id = UUID.randomUUID();
        this.aggregateType = aggregateType;
        this.aggregateId = aggregateId;
        this.eventType = eventType;
        this.payload = payload;
        this.createdAt = Instant.now();
    }
}

// 2. Domain Service: ONE atomic local transaction — zero 2PC, zero lost events!
@Service
public class OrderCommandService {
    private final OrderRepository orderRepo;
    private final OutboxEventRepository outboxRepo;
    private final ObjectMapper objectMapper;

    public OrderCommandService(OrderRepository orderRepo, OutboxEventRepository outboxRepo, ObjectMapper om) {
        this.orderRepo = orderRepo;
        this.outboxRepo = outboxRepo;
        this.objectMapper = om;
    }

    @Transactional
    public OrderResponse createOrder(CreateOrderRequest req) {
        Order saved = orderRepo.save(Order.create(req.customerId(), req.items(), req.totalMinor()));

        String json = serialize(new OrderCreatedEvent(saved.getId(), saved.getCustomerId(), saved.getTotalMinor()));
        outboxRepo.save(new OutboxEvent("ORDER", saved.getId().toString(), "ORDER_CREATED", json));

        return OrderResponse.from(saved);
    }

    private String serialize(Object event) {
        try {
            return objectMapper.writeValueAsString(event);
        } catch (JsonProcessingException e) {
            throw new IllegalStateException("Failed to serialize outbox event", e);
        }
    }
}
```
```json
// 3. Debezium Outbox Event Router config (PostgreSQL WAL -> Kafka topic `outbox.event.ORDER`)
{
  "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
  "table.include.list": "public.outbox_events",
  "transforms": "outbox",
  "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
  "transforms.outbox.table.field.event.key": "aggregate_id",
  "transforms.outbox.table.field.event.payload": "payload",
  "transforms.outbox.route.topic.replacement": "outbox.event.${routedByValue}"
}
```
**Cleanup Strategy:** Run a scheduled partition drop or batch `DELETE FROM outbox_events WHERE created_at < NOW() - INTERVAL '7 days'` (or partition by day so cleanup is an instant `DROP TABLE`). **Guarantee:** At-least-once delivery → downstream consumers **must** be idempotent (see Blueprint B.2).

---

### F.2 Java 21+ `StructuredTaskScope` (Structured Concurrency)

Eliminates orphaned background threads when one parallel subtask fails — treats concurrent subtasks as a single **lexical unit of work** (just like `try-with-resources`).

```java
import java.util.concurrent.StructuredTaskScope;
import java.util.function.Supplier;

public record UserDashboard(Profile profile, List<Order> recentOrders, int unreadAlerts) {}

public class DashboardService {
    public UserDashboard loadDashboard(String userId) throws InterruptedException {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            // Each fork() spawns a lightweight Virtual Thread!
            Supplier<Profile> profileTask = scope.fork(() -> profileClient.fetch(userId));
            Supplier<List<Order>> ordersTask = scope.fork(() -> orderClient.recent(userId));
            Supplier<Integer> alertsTask = scope.fork(() -> alertClient.unreadCount(userId));

            // If ANY subtask fails, ShutdownOnFailure IMMEDIATELY interrupts the other two!
            scope.join().throwIfFailed();

            return new UserDashboard(profileTask.get(), ordersTask.get(), alertsTask.get());
        }
    }
}
```
**Why this beats `CompletableFuture.allOf()`:**
1. Zero leaked threads if one downstream call fails fast (auto-cancelled on scope exit).
2. Stack traces / thread dumps (`jcmd Thread.dump_to_file -format=json`) show the **parent-child tree** of virtual threads.
3. No `CompletionException` wrapping spaghetti or forgotten `.join()` calls.

---

### F.3 Production JVM Flag Profiles (Copy-Paste Ready)

#### Profile 1: Low-Latency Spring Boot API (Java 21+, 4 GB K8s Pod, Generational ZGC)
```bash
java \
  -XX:+UseZGC -XX:+ZGenerational \
  -XX:MaxRAMPercentage=70.0 \
  -XX:MaxMetaspaceSize=512m \
  -XX:MaxDirectMemorySize=512m \
  -XX:+ExitOnOutOfMemoryError \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/tmp/dumps/heap.hprof \
  -Xlog:gc*,safepoint:file=/tmp/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=20M \
  -Djdk.tracePinnedThreads=short \
  -jar app.jar
```

#### Profile 2: Balanced Microservice (Java 17/21, 2–8 GB K8s Pod, G1 GC)
```bash
java \
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=100 \
  -XX:G1HeapRegionSize=4m \
  -XX:InitiatingHeapOccupancyPercent=35 \
  -XX:MaxRAMPercentage=70.0 \
  -XX:MaxMetaspaceSize=384m \
  -XX:+ParallelRefProcEnabled \
  -XX:+ExitOnOutOfMemoryError \
  -jar app.jar
```

> **Why `-XX:+ExitOnOutOfMemoryError` is mandatory in Kubernetes:** Without it, a pod that hits `OOM` can limp along in a half-dead zombie state returning `500`s while passing basic HTTP liveness checks. Exiting lets Kubernetes restart a clean pod immediately and preserves the heap dump on a mounted volume!

---

### F.4 Live Production Diagnostics Command Cheatsheet (`jcmd`, `jstack`, `async-profiler`)

| Symptom | Exact Command | What to Look For |
|---|---|---|
| High CPU (100%) | `top -Hp <pid>` → `printf '%x\n' <tid>` → `jstack <pid> \| grep -A30 <hex>` | Hot stack frame spinning on regex, busy loop, or GC thread (`G1 Conc#0`) |
| Deadlock / Hung API | `jcmd <pid> Thread.print -l` | `Found 1 Java-level deadlock` OR all Tomcat/Hikari threads `WAITING` / `TIMED_WAITING` |
| Virtual Thread Dump | `jcmd <pid> Thread.dump_to_file -format=json /tmp/vt.json` | Tree of mounted/parked virtual threads & carrier pinning |
| Live Memory Histogram | `jcmd <pid> GC.class_histogram \| head -n 25` | Top classes by byte count (cheaper than full heap dump!) |
| Safe Heap Dump | `jcmd <pid> GC.heap_dump /tmp/heap.hprof` | Open in **Eclipse MAT** → Dominator Tree → Leak Suspects |
| Native/Metaspace Leak | `jcmd <pid> VM.native_memory summary` | Requires `-XX:NativeMemoryTracking=summary`; shows Heap vs Metaspace vs Thread vs Direct |
| Zero-Bias Flamegraph | `./asprof -d 30 -f /tmp/cpu.html <pid>` | Wide flat plateaus = hot methods consuming CPU (no safepoint bias!) |
| Continuous Prod Profile | `jcmd <pid> JFR.start duration=60s filename=/tmp/rec.jfr` | Low-overhead (~1%) CPU, lock contention, GC, socket I/O, and pinning events |

---

### F.5 Thread State Transitions & Reading a `jstack` Dump Quickly

```text
                    start()
      NEW ─────────────────────────► RUNNABLE (Ready or Running on CPU)
                                        │   ▲
         ┌──────────────────────────────┼───┼──────────────────────────────┐
         │ synchronized contention      │   │ lock released                │
         ▼                              │   │                              │
      BLOCKED (waiting for monitor) ────┘   │                              │
                                            │ notify()/unpark()/interrupt  │
         Object.wait() / LockSupport.park() │                              │
         ▼                                  │                              │
      WAITING ──────────────────────────────┘                              │
                                                                           │
         Thread.sleep(t) / wait(t) / parkNanos(t)                          │
         ▼                                                                 │
      TIMED_WAITING ───────────────────────────────────────────────────────┘
                                        │
                                  run() exits
                                        ▼
                                    TERMINATED
```

- **Many `BLOCKED` threads on the same monitor hex ID (`waiting to lock <0x000000071a...>`):** Classic lock contention bottleneck — search for the single thread holding that lock (`locked <0x000000071a...>`).
- **Many `RUNNABLE` threads on `SocketInputStream.socketRead0`:** Not actually burning CPU — waiting on slow downstream DB/HTTP network I/O (Java reports blocking socket reads as `RUNNABLE`).
- **Many `TIMED_WAITING` threads on `HikariPool.getConnection`:** DB pool starvation (check for slow queries or external HTTP calls inside `@Transactional`).

---

### F.6 Fast SQL / Spring Data JPA Performance Checklist (Backend Interviews)

1. **Always set `spring.jpa.open-in-view=false`:** Default `true` (OSIV) keeps the JDBC connection open **during entire controller JSON serialization**! Turning it off prevents hidden lazy-loading N+1 queries and cuts DB connection hold time dramatically.
2. **Use `readOnly = true` on query services (`@Transactional(readOnly = true)`):** Tells Hibernate to skip **dirty-checking snapshot allocation** (saves heap + CPU) and allows routing to **PostgreSQL read replicas**.
3. **Never paginate `findAll(Pageable)` with `JOIN FETCH` on a collection:** Hibernate emits `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory` — instant OOM on large tables!
4. **Use Keyset (Cursor) Pagination instead of `OFFSET 100000`:** `OFFSET` scans and discards 100k rows. Prefer `WHERE (created_at, id) < (:lastTs, :lastId) ORDER BY created_at DESC, id DESC LIMIT 20` — constant **O(log n)** index seek!
5. **Prefer `BigDecimal` (via `new BigDecimal("19.99")`) or `long` minor units (cents/fils) for money:** `new BigDecimal(0.1)` stores `0.100000000000000005551115...`!
6. **Specify `fetch = FetchType.LAZY` explicitly on `@ManyToOne` / `@OneToOne`:** JPA defaults `*ToOne` associations to **`EAGER`** (causing silent extra joins/queries on every lookup!).

---

### F.7 Java Memory & Concurrency Final Sanity Checklist (Before Every Senior Interview)

| Topic | One-Line Killer Answer |
|---|---|
| `volatile` vs `synchronized` vs `Atomic*` | `volatile` = visibility + ordering only (no atomicity for `x++`); `Atomic*` = lock-free CAS; `synchronized` = mutual exclusion + visibility |
| `HashMap` → Treeify | Length `>= 8` **AND** table capacity `>= 64` (else resize); untreeifies at `<= 6` |
| `ConcurrentHashMap` Java 8+ | Lock-free `volatile` get, CAS empty bin, `synchronized` head node, `ForwardingNode` cooperative resize, NO nulls |
| Compressed OOPs | Disabled above **~32 GB** heap → references double 4B → 8B |
| G1 vs Generational ZGC | G1 = default region/RSet/SATB (~50–200ms); Gen ZGC = colored pointers + load barriers (**<1ms**) |
| Virtual Thread pinning (Java 21) | `synchronized` around blocking I/O or JNI; fix with `ReentrantLock` or Java 24 (JEP 491) |
| Spring `@Transactional` traps | Self-invocation bypasses proxy; checked exceptions don't rollback; `REQUIRES_NEW` holds 2 DB connections |
| Dual-write consistency | **Transactional Outbox + Debezium CDC** + idempotent Kafka consumer with `UNIQUE(event_id)` + DLT |
| Money representation | `long` minor units or `BigDecimal("...")` with explicit `RoundingMode.HALF_EVEN` |
| Pool sizing | HikariCP: `(cores * 2) + spindles` (~10–20/pod); ThreadPool: bounded queue + explicit rejection policy |


---

# Crack the Interview: 2025–2026 Deep Research Expansion

> **Verified for Java 21 LTS → Java 25 LTS (September 2025) & Spring Boot 3.x / 4.x readiness.** Everything below reflects final JEPs vs preview JEPs, real production gotchas, and the exact phrasing bar-raisers listen for in Mid, Senior, and Staff interviews.

---

## 1. 2025–2026 LTS Shifts & Migration Gotchas

### Java 21 LTS → Java 25 LTS (Sept 2025) Feature Matrix

| Feature | Java 21 LTS | Java 25 LTS (Sept 2025) | Status in Java 25 | Production Gotcha / Migration Note |
|---|---|---|---|---|
| **Virtual Threads** (Project Loom) | **Final** (JEP 444) | **Final** + JEP 491 unpinned `synchronized` (from Java 24) | **Final** | **Never pool virtual threads!** Limit concurrency with `Semaphore` (not `Executors.newFixedThreadPool`). Zero speedup for CPU-bound work. |
| **Sequenced Collections** | **Final** (JEP 431) | **Final** | **Final** | Adds `getFirst()`, `getLast()`, `reversed()` on `SequencedCollection`/`SequencedMap`. Check third-party classes colliding with method signatures. |
| **Scoped Values** | Preview | **Final** (JEP 506) | **Final** | Replaces mutable `ThreadLocal` for request/tenant context — immutable, bounded lifetime, zero memory leak with millions of virtual threads. |
| **Compact Object Headers** | Not present | **Final** (JEP 519) | **Final** (enable via `-XX:+UseCompactObjectHeaders`) | Shrinks object headers **12–16B → 8B**, often cutting heap usage **10–20%+** and improving CPU cache locality. |
| **Flexible Constructor Bodies** | Not present | **Final** (JEP 513) | **Final** | Allows validation/setup statements *before* `super(...)` or `this(...)` (cannot access `this` before super completes). |
| **Module Import Declarations** | Not present | **Final** (JEP 511) | **Final** | `import module java.base;` — watch for ambiguous class names across imported modules (e.g., `Date`, `List`). |
| **Compact Source Files & Instance `main`** | Preview | **Final** (JEP 512) | **Final** | Simplifies scripts/prototypes (`void main()` without boilerplate class wrapper). |
| **AOT Ergonomics & Method Profiling** (Leyden) | Not present | **Final** (JEP 514, JEP 515) | **Final** | Dramatically faster cold startup and warmup for microservices/K8s scale-to-zero workloads. |
| **Generational Shenandoah GC** | Experimental | **Final** (JEP 521) | **Final** | Low-pause generational alternative alongside Generational ZGC (which became default mode in Java 23/24+). |
| **JFR Cooperative Sampling & Method Timing** | Not present | **Final** (JEP 518, JEP 520) | **Final** | Lower-overhead continuous profiling and precise method latency tracking in prod. |
| **Structured Concurrency** | Preview | **Fifth Preview** (JEP 505) | **Preview** (`--enable-preview`) | Treats forked subtasks as one lifecycle unit with automatic cancellation & error propagation. API evolved across previews — don't lock public SDKs to it yet. |
| **Stable Values** | Not present | **Preview** (JEP 502) | **Preview** (`--enable-preview`) | At-most-once lazy immutable holder (`StableValue`) that HotSpot **constant-folds** like `final` fields — cleaner & faster than double-checked locking. |
| **Primitive Types in Patterns / `switch`** | Not present | **Preview** (Third Preview, JEP 507) | **Preview** (`--enable-preview`) | Removes boxing overhead and lets `instanceof` / `switch` safely check lossless primitive narrowing (e.g., `case int i`). |
| **Key Derivation Function (KDF) API** | Not present | **Final** (JEP 510) | **Final** | Standardizes HKDF/Argon2-style derivation in `javax.crypto.KDF`. |

### 6 Migration & Spring Boot Gotchas That Break Real Upgrades

1. **Spring Boot `AutoConfiguration.imports`:**
   - Since Spring Boot **2.7 (deprecated) → 3.0+ (removed)**, auto-configuration classes are **no longer** loaded from `META-INF/spring.factories` (`EnableAutoConfiguration` key).
   - They **must** be listed one-per-line in:
     `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`.
   - If you upgrade an internal starter library and auto-config silently stops firing with zero error, check this file first!
2. **Virtual Threads Do NOT Fix DB/HTTP Downstream Bottlenecks:**
   - Turning on `spring.threads.virtual.enabled=true` lets Tomcat handle 10,000 concurrent requests effortlessly — which can immediately **DDoS your HikariCP pool (size 10–20)** or downstream API!
   - Pair virtual threads with a `Semaphore` (or resilience bulkheads) around expensive downstream calls, and **never** use `Executors.newFixedThreadPool` with virtual threads.
3. **Java 21 `synchronized` Pinning vs Java 24/25 (JEP 491):**
   - On Java 21 LTS, blocking I/O *inside* a `synchronized` block or method **pins** the carrier platform thread (killing virtual-thread scalability). Detect with `-Djdk.tracePinnedThreads=full`; fix by replacing `synchronized` with `ReentrantLock` — or upgrading to Java 24/25 LTS where JEP 491 unpins `synchronized` monitors (JNI/foreign calls can still pin).
4. **Spring `@Transactional` Proxy Traps (The Big 3):**
   - **Self-invocation:** `this.helperMethod()` bypasses the Spring AOP proxy, so `@Transactional` (and `@Cacheable`, `@Async`, `@Retryable`) is silently ignored.
   - **Checked exceptions:** Default rollback rules roll back **only** on `RuntimeException` and `Error` — checked exceptions (`IOException`, custom `Exception`) **commit** unless you set `@Transactional(rollbackFor = Exception.class)`.
   - **Swallowed exceptions:** Catching an exception inside the transactional method without rethrowing hides it from the proxy interceptor, causing a silent partial commit.
5. **Spring Security & Jakarta EE Namespace (`javax.*` → `jakarta.*`):**
   - Spring Boot 3+ uses Jakarta EE (`jakarta.persistence.*`, `jakarta.validation.*`, `jakarta.servlet.*`). Mixing one old `javax.*` dependency breaks startup or bean scanning.
6. **`ThreadLocal` Memory Bloat Under Virtual Threads:**
   - Pooling platform threads hid `ThreadLocal` allocation costs. With millions of short-lived virtual threads, per-thread `ThreadLocal` caches (e.g., `SimpleDateFormat` or large byte buffers) waste massive heap — migrate to **Scoped Values (JEP 506)** in Java 25 LTS.

### Virtual Threads + `Semaphore` + `ScopedValue` Pattern (Java 25 LTS)

```java
// Correct: NEVER pool virtual threads; bound downstream concurrency with Semaphore
static final ScopedValue<String> TENANT_ID = ScopedValue.newInstance();
private static final Semaphore PAYMENT_API_LIMIT = new Semaphore(25);

String fetchBalance(String tenant, String accountId) throws Exception {
    return ScopedValue.where(TENANT_ID, tenant).call(() -> {
        PAYMENT_API_LIMIT.acquire();
        try {
            return callPaymentService(TENANT_ID.get(), accountId); // blocking I/O ok!
        } finally {
            PAYMENT_API_LIMIT.release();
        }
    });
}
```

---

## 2. Ten Verbatim "60-Second Answer vs 3-Minute Deep-Dive" Scripts

### Q1: "Explain Virtual Threads (Project Loom) and when NOT to use them."
- **60-Second Answer:** "Virtual threads are lightweight JVM-managed threads scheduled onto a small pool of OS carrier threads (ForkJoinPool). When a virtual thread hits blocking I/O — HTTP, JDBC, sleep — the JVM unmounts its stack frame to the heap and frees the carrier thread to run another virtual thread. They massively improve throughput for **I/O-bound** apps while keeping simple imperative code, **never** pool them, and don't expect speedups for **CPU-bound** work."
- **3-Minute Deep-Dive:** Contrast 1:1 platform threads (~1 MB native stack each, expensive OS context switch) with M:N virtual threads (heap-allocated resizable continuation chunks). Explain **pinning** (Java 21: `synchronized` + blocking I/O or native JNI frames pin the carrier; Java 24/25 JEP 491 fixes `synchronized` pinning, leaving JNI/foreign calls). Explain **why pooling is an anti-pattern**: virtual threads are cheap (~few hundred bytes idle) and meant to be 1-per-task (`Executors.newVirtualThreadPerTaskExecutor()`). If you need to cap concurrent DB or vendor calls, use a `Semaphore`. Close with observability: thread dumps with millions of virtual threads should use `jcmd <pid> Thread.dump_to_file -format=json`.

### Q2: "How do Scoped Values (Java 25 JEP 506) beat `ThreadLocal`?"
- **60-Second Answer:** "`ThreadLocal` is mutable, has an unbounded lifetime (causing leaks in pooled threads if you forget `remove()`), and scales poorly across millions of virtual threads. `ScopedValue` (final in Java 25 LTS) is immutable, strictly bounded to the dynamic scope of `ScopedValue.where(...).run/call(...)`, automatically cleaned up when the scope exits, and safely inherited by child tasks in Structured Concurrency."
- **3-Minute Deep-Dive:** Walk through the 3 classic `ThreadLocal` bugs: (1) forgetting `remove()` in a Tomcat/Executor pool leaks tenant A's security context into tenant B's request, (2) arbitrary `set()` mutations deep in the call stack make data flow impossible to reason about, (3) `InheritableThreadLocal` copies the entire map on child thread creation. Contrast with `ScopedValue`'s guarantees: constant-time read, O(1) sharing (zero copy!) across forked subtasks, and compiler/JVM-friendly immutability. Note that rebinding is allowed only in a *nested* `where()` scope — the outer binding automatically restores on exit.

### Q3: "Explain Java's `@Transactional` pitfalls in Spring Boot."
- **60-Second Answer:** "Spring implements `@Transactional` using dynamic AOP proxies (JDK or CGLIB). Three traps break it silently: (1) **self-invocation** (`this.foo()` bypasses the proxy so no transaction starts), (2) **checked exceptions** commit by default unless you set `rollbackFor = Exception.class`, and (3) **swallowing exceptions** in a `catch` block prevents the proxy from marking rollback-only."
- **3-Minute Deep-Dive:** Add three more Senior-level traps: (4) **`REQUIRES_NEW` connection pool deadlock** — holding an outer connection while requesting a second connection from HikariCP deadlocks when all pool threads are suspended at the outer transaction; (5) **non-public methods** in proxy mode (and `final` methods with CGLIB) aren't intercepted; (6) **long HTTP calls inside `@Transactional`** hold DB connections & row locks across network latency — always call external APIs *outside* the transaction and use the **Transactional Outbox** pattern for dual-write consistency (DB + Kafka). Mention `TransactionTemplate` for explicit programmatic transaction boundaries.

### Q4: "How does Spring Boot Auto-Configuration work in Spring Boot 3.x / 4.x?"
- **60-Second Answer:** "`@SpringBootApplication` includes `@EnableAutoConfiguration`, which reads candidate classes from `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (replacing the old `spring.factories` entry removed in Boot 3). It then filters those classes using `@Conditional*` annotations (`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`) to wire only what matches the classpath and user overrides."
- **3-Minute Deep-Dive:** Explain the exact startup order: user-defined `@Bean` definitions load *before* auto-configuration so `@ConditionalOnMissingBean` always lets the app override defaults cleanly. Show how to debug why a bean was or wasn't created using `--debug` (prints the Condition Evaluation Report) or Actuator `/actuator/conditions`. Mention `@AutoConfiguration(before = ..., after = ...)` for ordering independent starters, and the classic migration bug where a Boot 2 starter still lists its config in `spring.factories` and silently fails to load on Boot 3+.

### Q5: "How do `HashMap` and `ConcurrentHashMap` work internally?"
- **60-Second Answer:** "`HashMap` is an array of buckets (power-of-2 size) using chaining with linked lists that treeify into Red-Black trees when a bucket hits length ≥ 8 **and** table capacity ≥ 64 (otherwise it resizes). `ConcurrentHashMap` (Java 8+) removes segment locks: reads are lock-free via `volatile` nodes, empty-bucket inserts use CAS, collisions lock only the single bucket head node via `synchronized`, resizing is cooperative via `ForwardingNode`, and `null` keys/values are disallowed."
- **3-Minute Deep-Dive:** Explain why `ConcurrentHashMap` forbids `null` (ambiguity between "key absent" and "mapped to null" in concurrent `get()` without locking). Cover the subtle **compound-action trap**: `if (!map.containsKey(k)) map.put(k, v)` is **not** atomic — use `computeIfAbsent` or `putIfAbsent`. Also warn about **`computeIfAbsent` recursion/deadlock**: never mutate other keys in the same `ConcurrentHashMap` inside the mapping lambda because it holds the bin lock! Explain hash spreading (`h ^ (h >>> 16)`) to mix upper bits into bucket indexing.

### Q6: "Compare G1GC vs Generational ZGC vs Generational Shenandoah (Java 21 → 25)."
- **60-Second Answer:** "G1GC is the balanced default: region-based, mixed young/old collections, typically 50–200ms p99 pauses with high throughput. Generational ZGC uses colored pointers and load barriers to do concurrent compaction with **sub-millisecond (<1ms)** pauses across multi-GB heaps. Generational Shenandoah (final in Java 25, JEP 521) is another low-pause concurrent collector offering strong allocation-rate tolerance with Brooks/load-reference barriers."
- **3-Minute Deep-Dive:** Explain **when to switch from G1 to Gen ZGC**: latency-sensitive APIs where STW pauses >10ms violate SLAs (trading slightly lower peak throughput and extra CPU overhead for flat p99.9). Mention **Compressed OOPs** (active on heaps <~32 GB with G1/Parallel, doubling ref size 4B → 8B above ~32 GB — so a 33 GB heap often fits *fewer* objects than a 31 GB heap!). Cover JVM container awareness: set `-XX:MaxRAMPercentage=75.0` rather than hard-coding `-Xmx` smaller than container limits, leaving headroom for metaspace, thread stacks, and direct Netty `ByteBuf` off-heap memory.

### Q7: "What happens in the Java Memory Model (`volatile` vs `synchronized` vs `Atomic*` vs `VarHandle`)?"
- **60-Second Answer:** "`volatile` guarantees **visibility** and **happens-before ordering** across threads, **not** atomicity for compound ops like `count++`. `Atomic*` classes give lock-free single-variable atomicity via CPU CAS loops. `synchronized` / `ReentrantLock` provide both **mutual exclusion** and visibility for multi-variable invariants."
- **3-Minute Deep-Dive:** Explain the CPU store-buffer / reordering problem without `volatile` (double-checked locking broken before Java 5 without `volatile` because another thread can observe a partially constructed object reference). Contrast CAS contention under high write concurrency: `AtomicLong` retries spike, whereas **`LongAdder`** stripes counters across per-cell slots and sums on read (dramatically faster for metrics!). Briefly touch `VarHandle` (Java 9+) as the modern replacement for `sun.misc.Unsafe` providing fine-grained acquire/release/opaque memory modes.

### Q8: "How do you prevent the N+1 query problem and JPA/Hibernate performance disasters?"
- **60-Second Answer:** "N+1 happens when loading 1 parent query triggers N lazy-load queries for children inside a loop. Fix it with `JOIN FETCH`, `@EntityGraph`, or explicit DTO projection queries (`SELECT new ...`). Also explicitly set `fetch = FetchType.LAZY` on `@ManyToOne` / `@OneToOne` (JPA defaults them to `EAGER`!), disable `spring.jpa.open-in-view=false`, and use **keyset (cursor) pagination** instead of high `OFFSET`."
- **3-Minute Deep-Dive:** Highlight the hidden **in-memory pagination trap**: combining `JOIN FETCH` on a collection (`@OneToMany`) with `Pageable` forces Hibernate to log `HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory` — loading the **entire table** into heap and risking OOM! Fix via two-step ID query (paginate parent IDs first, then `JOIN FETCH ... WHERE p.id IN :ids`). Cover dirty-checking overhead on read endpoints (use `@Transactional(readOnly = true)` so Hibernate skips snapshot dirty checking and routes to read replicas if configured).

### Q9: "How does Structured Concurrency (Java 25 Fifth Preview) change fan-out error handling?"
- **60-Second Answer:** "Unstructured `CompletableFuture` or `ExecutorService` fan-outs can leak orphaned background threads if one subtask fails or the caller is cancelled. Structured Concurrency (`StructuredTaskScope`) treats forked subtasks as a single lexical unit: if one fails (e.g., `Joiner.allSuccessfulOrThrow` / `ShutdownOnFailure`), sibling subtasks are **automatically cancelled** and the parent waits for clean termination before throwing."
- **3-Minute Deep-Dive:** Note candidly that in **Java 25 LTS**, Structured Concurrency is **Fifth Preview (JEP 505)** (requires `--enable-preview`), and the API shifted toward factory methods like `StructuredTaskScope.open(Joiner...)` — so know both the concept and the preview status! Show why interviewers love it: it combines cleanly with **Virtual Threads** and **Scoped Values** (child tasks inherit the parent's `ScopedValue` bindings with zero copy), eliminates silent thread leaks, and produces hierarchical thread dumps that reflect parent→child ownership.

### Q10: "How do you solve the Dual-Write Problem between PostgreSQL and Kafka in Spring Boot?"
- **60-Second Answer:** "Never save to the DB and call `kafkaTemplate.send()` directly inside one method — if either crashes or times out between the two, your DB and event stream permanently diverge. Use the **Transactional Outbox** pattern: write both the domain row and an `outbox_events` row in the *same* local DB transaction, then publish from the outbox via **Debezium CDC** (preferred) or a polling relay with `SKIP LOCKED`. Make consumers **idempotent** using a `UNIQUE(event_id)` table or natural business key."
- **3-Minute Deep-Dive:** Trace all 4 failure modes: (1) DB commits, Kafka down → outbox keeps event until relay recovers (at-least-once delivery), (2) relay crashes after publishing before marking sent → consumer receives duplicate → idempotency key deduplicates safely, (3) poison-pill message blocks partition → route to Dead Letter Topic (DLT) after bounded backoff retries, (4) ordering requirement → partition by `aggregate_id` (e.g., `orderId`). Contrast with 2PC/XA (slow, tight coupling, Kafka doesn't participate cleanly) and Saga (for multi-service workflows with compensating transactions).

---

## 3. Six Interviewer Follow-Up Trap Chains

### Trap Chain 1: Virtual Threads & Pooling
- **Initial Q:** "We switched our Spring Boot service to virtual threads. Should we configure a `Executors.newFixedThreadPool(500, virtualFactory)` to protect our payment API?"
- **Trap Follow-Up 1:** "If we don't pool them, won't 10,000 requests overwhelm the payment API?"
- **Trap Follow-Up 2:** "What if the payment API call is inside a `synchronized` block on Java 21 vs Java 25?"
- **Winning Answer:** "**Never pool virtual threads** — they're disposable 1-per-task resources. To protect the payment API from overload, wrap the outbound call in a **`Semaphore(50)`** (or Resilience4j Bulkhead), which bounds concurrency without destroying thread semantics. On Java 21, blocking inside `synchronized` pins the carrier thread (fix with `ReentrantLock`); on Java 24/25 (JEP 491), `synchronized` unpins cleanly, though JNI/native blocking calls can still pin."

### Trap Chain 2: `@Transactional` & Checked Exceptions + `REQUIRES_NEW`
- **Initial Q:** "My `@Transactional` method saves an `Order`, charges a card, and throws `new IOException('receipt failed')`. Is the `Order` rolled back?"
- **Trap Follow-Up 1:** "Okay, I fixed it with `rollbackFor = Exception.class`, and moved audit logging to a `@Transactional(propagation = Propagation.REQUIRES_NEW)` helper method in the **same class**. Now it works?"
- **Trap Follow-Up 2:** "You extract it to another bean — great! Under peak load, the entire app hangs. Why?"
- **Winning Answer:** "Three classic traps in a row! (1) `IOException` is a checked exception, so default `@Transactional` **commits** the `Order`. (2) Calling `this.logAudit()` inside the same class is **self-invocation**, bypassing the AOP proxy so `REQUIRES_NEW` is ignored. (3) Once extracted to another bean, each thread holds connection #1 (outer tx) while waiting for connection #2 (inner `REQUIRES_NEW` tx). When concurrent threads hit `HikariCP maxPoolSize`, **every thread deadlocks waiting for a free connection**. Fix with higher-level separation or Transactional Outbox."

### Trap Chain 3: `Compact Object Headers` & Heap Sizing
- **Initial Q:** "Our Java 21 microservice uses 34 GB heap on a 48 GB VM. Should we tune it to 31 GB instead?"
- **Trap Follow-Up 1:** "Why would *shrinking* the heap give us *more* usable object capacity?"
- **Trap Follow-Up 2:** "What new Java 25 LTS flag shrinks memory even further without touching GC?"
- **Winning Answer:** "Above ~32 GB (`-XX:+UseCompressedOops` cutoff), JVM object references double from **4 bytes to 8 bytes**, inflating every reference field and array slot — so 34 GB often stores *fewer* objects than 31 GB while hurting cache locality! In Java 25 LTS, enabling **Compact Object Headers (`-XX:+UseCompactObjectHeaders`, JEP 519)** shrinks object headers from **12–16 bytes to 8 bytes**, often cutting total heap footprint by another **10–20%+**."

### Trap Chain 4: `HashMap` / `equals` & `hashCode`
- **Initial Q:** "If I use a mutable object as a `HashMap` key and mutate a field used in `hashCode()` after `put()`, what happens on `get()`?"
- **Trap Follow-Up 1:** "Wait — it returns `null` even though the object is still in the map? Is it garbage collected?"
- **Trap Follow-Up 2:** "How do we prevent this structurally in modern Java?"
- **Winning Answer:** "`get()` hashes the *new* field value, looks in the wrong bucket, and returns `null` — the entry is **permanently orphaned** (memory leak!) until a resize happens or you iterate `entrySet()`. Structurally, always use **immutable keys** — Java `record`s, `String`, `UUID`, or `final`-field value objects — so `hashCode()` never drifts after insertion."

### Trap Chain 5: `BigDecimal` & Financial Calculations
- **Initial Q:** "Why do Java interviews ban `double` for money?"
- **Trap Follow-Up 1:** "Fine, I wrote `new BigDecimal(0.1).add(new BigDecimal(0.2))`. Is it exact `0.3`?"
- **Trap Follow-Up 2:** "And what happens when I compare `new BigDecimal("1.0").equals(new BigDecimal("1.00"))`?"
- **Winning Answer:** "Binary floating-point (`double`) cannot represent `0.1` exactly, so `new BigDecimal(0.1)` **already captures** `0.100000000000000005551115...`! Always use `new BigDecimal("0.1")` or `BigDecimal.valueOf(0.1)` (or store `long` minor units like cents/fils). And `BigDecimal.equals()` compares **scale too** (`1.0` ≠ `1.00` — returns `false`!). Use `a.compareTo(b) == 0` for numeric equality, and always specify an explicit `RoundingMode` (e.g., `HALF_EVEN`) on division."

### Trap Chain 6: JPA `JOIN FETCH` + Pagination
- **Initial Q:** "To fix N+1 on `GET /orders?page=5&size=20`, I added `JOIN FETCH o.items` to my Spring Data `Pageable` repository query. Fixed?"
- **Trap Follow-Up 1:** "Why is memory spiking to 4 GB on a 20-row page?"
- **Trap Follow-Up 2:** "How do you fix both N+1 *and* pagination cleanly?"
- **Winning Answer:** "SQL joins multiply parent rows by child rows, so SQL `LIMIT 20` would chop an order's items in half. Hibernate therefore **strips `LIMIT`/`OFFSET` from the SQL**, fetches the **entire table** into JVM memory (`HHH90003004`), and paginates in RAM — classic OOM! Fix with a two-step query: (1) paginate `SELECT o.id ...` (or use keyset cursor pagination on `(created_at, id)`), (2) fetch full entities with `JOIN FETCH o.items WHERE o.id IN :ids`."

---

## 4. Leveling / Bar-Raiser Rubric (Mid vs Senior vs Staff)

| Dimension | Mid-Level (L4) | Senior (L5) — Strong Hire | Staff / Principal (L6) — Strong Hire | Reject / Red Flag |
|---|---|---|---|---|
| **Concurrency & Loom** | Knows `synchronized`, `ConcurrentHashMap`, `CompletableFuture`, and basic Virtual Threads. | Explains pinning (Java 21 vs JEP 491), `Semaphore` vs pooling, `ScopedValue` vs `ThreadLocal`, and JMM `volatile`/CAS rules. | Designs lock-free/bounded-queue backpressure, picks platform vs virtual vs reactive intentionally, and sizes pools via Little's Law. | Pools virtual threads, claims `volatile` makes `x++` atomic, or calls `synchronized` inside blocking I/O "always safe on Java 21." |
| **JVM & Performance** | Knows heap/stack/metaspace and G1GC exists. | Explains Compressed OOPs (~32 GB cliff), G1 vs Gen ZGC vs Gen Shenandoah, Compact Object Headers (JEP 519), and JFR profiling. | Diagnoses prod tail-latency regressions end-to-end across GC pauses, safepoints, OS page faults, and K8s CPU throttling. | Sets `-Xmx` blindly to 100% of pod RAM or blames "Java is slow" without reading a JFR recording or GC log. |
| **Spring & Data Integrity** | Uses `@RestController`, `@Service`, `@Transactional`, and JPA repos. | Spots self-invocation, checked-exception rollback, `REQUIRES_NEW` deadlocks, `AutoConfiguration.imports`, and `HHH90003004` RAM paging. | Standardizes Transactional Outbox + CDC + idempotent consumers, safe schema migrations (expand/contract), and `open-in-view=false`. | Does HTTP calls inside `@Transactional`, uses `OFFSET 500000`, or uses `new BigDecimal(double)` for payments. |
| **Java 25 LTS Awareness** | Uses records, switch expressions, and Sequenced Collections. | Distinguishes **final** (Scoped Values, Compact Headers, Flexible Constructors) from **preview** (Structured Concurrency, Stable Values, Primitive Patterns). | Drives org-wide JDK 17/21 → 25 migration checklists, dependency auditing (`javax`→`jakarta`), and Leyden AOT startup optimization. | Treats preview JEPs as stable public-API commitments or confuses `ThreadLocal` with `ScopedValue` semantics. |
| **Communication & Design** | Implements clean OO/functional code when requirements are clear. | Leads with the 60s trade-off answer, names exact failure modes, and writes idempotent/observable production code. | Frames ambiguity, quantifies cost/SLO impact, defines safe rollback plans, and rejects unnecessary distributed complexity. | Gives textbook definitions without production failure stories or ignores edge cases under load. |

---

## 5. Night-Before-Interview Rapid-Fire Flashcards (20 Crisp Q→A)

1. **Q:** Should you pool Virtual Threads? → **A:** **Never** — create 1 per task; bound downstream concurrency with **`Semaphore`**.
2. **Q:** Do Virtual Threads speed up CPU-bound loops? → **A:** **No** — only high-concurrency **I/O-bound** waiting.
3. **Q:** When does `synchronized` pin a carrier thread? → **A:** Java 21 LTS (around blocking I/O); **fixed in Java 24/25 (JEP 491)**, though JNI/foreign calls can still pin.
4. **Q:** Final Java 25 JEP replacing `ThreadLocal`? → **A:** **Scoped Values (JEP 506)** — immutable, bounded lifetime, zero leak.
5. **Q:** Status of Structured Concurrency in Java 25? → **A:** **Fifth Preview (JEP 505)** (needs `--enable-preview`).
6. **Q:** Status of Stable Values & Primitive Patterns in Java 25? → **A:** Both **Preview** — **JEP 502** (Stable Values) & **JEP 507** (Primitive Patterns, 3rd Preview).
7. **Q:** Compact Object Headers (JEP 519) header size change? → **A:** **12–16 bytes → 8 bytes** (`-XX:+UseCompactObjectHeaders`).
8. **Q:** New methods from Sequenced Collections (Java 21+)? → **A:** `getFirst()`, `getLast()`, `reversed()`.
9. **Q:** Where does Spring Boot 3+ list auto-configurations? → **A:** `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`.
10. **Q:** Default rollback rule for Spring `@Transactional`? → **A:** Rolls back on **`RuntimeException` & `Error` only** — checked exceptions **commit**!
11. **Q:** Why does `this.methodB()` ignore `@Transactional`? → **A:** **Self-invocation** bypasses the Spring AOP proxy.
12. **Q:** Why can `REQUIRES_NEW` deadlock HikariCP? → **A:** One thread holds **2 DB connections** simultaneously; pool exhaustion freezes all threads.
13. **Q:** Compressed OOPs cutoff heap size? → **A:** **~32 GB** (above it, object refs double from 4B → 8B).
14. **Q:** Default `HashMap` treeify thresholds? → **A:** Bucket length **≥ 8 AND** table capacity **≥ 64** (else resize). Untreeifies at ≤ 6.
15. **Q:** Why does `ConcurrentHashMap` reject `null`? → **A:** Ambiguity between "key missing" and "value is null" without extra locking.
16. **Q:** Better high-contention counter than `AtomicLong`? → **A:** **`LongAdder`** (striped cells summed on read).
17. **Q:** Money representation in Java? → **A:** `long` minor units (cents/fils) or **`new BigDecimal("19.99")`** with explicit `RoundingMode` + `compareTo()`.
18. **Q:** Default JPA fetch type for `@ManyToOne` / `@OneToOne`? → **A:** **`EAGER`** — explicitly override to `FetchType.LAZY`!
19. **Q:** Why does `JOIN FETCH` collection + `Pageable` risk OOM? → **A:** Hibernate removes SQL `LIMIT` and paginates **in memory** (`HHH90003004`).
20. **Q:** Pattern to replace DB write + `kafkaTemplate.send()`? → **A:** **Transactional Outbox + Debezium CDC** + idempotent consumer (`UNIQUE(event_id)`).


---

## 6. Production Playbooks, Copy-Paste Patterns & Debugging Checklists

### 6.1 Java 25 LTS Flag & JVM Tuning Baseline (Kubernetes Containers)

```bash
java \
  -XX:MaxRAMPercentage=75.0 \
  -XX:InitialRAMPercentage=50.0 \
  -XX:+UseCompactObjectHeaders \
  -XX:+UseZGC \
  -XX:+ExitOnOutOfMemoryError \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/tmp/heapdump.hprof \
  -XX:StartFlightRecording=dumponexit=true,filename=/tmp/app.jfr,settings=profile \
  -jar app.jar
```

| Flag | Purpose | Gotcha to Call Out in Interviews |
|---|---|---|
| `-XX:MaxRAMPercentage=75.0` | Leaves 25% container RAM for Metaspace, thread stacks, GC, Netty off-heap buffers | Setting `-Xmx` to 95–100% of pod limit triggers Linux **OOMKilled (exit 137)** before GC finishes |
| `-XX:+UseCompactObjectHeaders` | **Java 25 Final (JEP 519)**: shrinks object header 12–16B → **8B** | Saves 10–20%+ heap on object-heavy services and boosts CPU cache locality |
| `-XX:+UseZGC` | Low-pause concurrent collector (**<1 ms** pauses) | Slight CPU/throughput tradeoff vs default G1GC; generational mode is default in modern JDKs |
| `-XX:+UseShenandoahGC` + `-XX:ShenandoahGCMode=generational` | **Java 25 Final (JEP 521)**: Generational Shenandoah | Strong low-pause alternative when comparing GC choices in JVM design rounds |
| `-Djdk.tracePinnedThreads=full` | Detects virtual thread pinning on **Java 21 LTS** | Much less common on Java 24/25 after JEP 491 unpinned `synchronized`, but still catches JNI pinning |
| `--enable-preview` | Required for Java 25 Preview JEPs (`StructuredTaskScope`, `StableValue`, Primitive Patterns) | Never enable blindly in production libraries without explicit release alignment |

### 6.2 Structured Concurrency (Java 25 Fifth Preview, JEP 505) vs `CompletableFuture`

```java
// Classic CompletableFuture trap: if serviceA() fails fast, serviceB() may keep running orphaned!
// Structured Concurrency ties both subtasks to one lexical block with automatic cancellation.
record Dashboard(String profile, List<String> orders) {}

Dashboard loadDashboard(String userId) throws Exception {
    try (var scope = StructuredTaskScope.open(StructuredTaskScope.Joiner.allSuccessfulOrThrow())) {
        var profileTask = scope.fork(() -> fetchProfile(userId));
        var ordersTask  = scope.fork(() -> fetchOrders(userId));

        scope.join(); // Cancels sibling automatically if either fails; propagates exception cleanly

        return new Dashboard(profileTask.get(), ordersTask.get());
    }
}
```
> **Interviewer Credibility Note:** Explicitly mention that Structured Concurrency is **Fifth Preview (JEP 505)** in Java 25 LTS (requires `--enable-preview`), whereas **Scoped Values (JEP 506)** and **Compact Object Headers (JEP 519)** are **Final / Production-Ready**. Knowing *final vs preview* separates engineers who actually upgraded from engineers reciting blog headlines.

### 6.3 Transactional Outbox Pattern (Spring Boot + PostgreSQL + Kafka)

```java
@Service
public class OrderService {

    private final OrderRepository orderRepo;
    private final OutboxRepository outboxRepo;
    private final ObjectMapper objectMapper;

    // Constructor injection (preferred: immutable, testable, no field-injection NPEs)
    public OrderService(OrderRepository orderRepo, OutboxRepository outboxRepo, ObjectMapper objectMapper) {
        this.orderRepo = orderRepo;
        this.outboxRepo = outboxRepo;
        this.objectMapper = objectMapper;
    }

    @Transactional(rollbackFor = Exception.class)
    public Order placeOrder(CreateOrderCommand cmd) throws JsonProcessingException {
        Order order = orderRepo.save(Order.create(cmd));

        // Written inside the EXACT SAME local DB transaction as `orders`!
        // NO direct kafkaTemplate.send() here — avoids the Dual-Write Problem.
        OutboxEvent event = OutboxEvent.builder()
            .id(UUID.randomUUID())
            .aggregateType("Order")
            .aggregateId(order.getId().toString()) // Kafka partition key for ordering
            .eventType("OrderPlaced")
            .payload(objectMapper.writeValueAsString(OrderPlacedPayload.from(order)))
            .status(OutboxStatus.PENDING)
            .createdAt(Instant.now())
            .build();

        outboxRepo.save(event);
        return order;
    }
}
```

**Idempotent Consumer Checklist (At-Least-Once Delivery):**
```java
@KafkaListener(topics = "order.events", groupId = "billing-service")
@Transactional
public void handleOrderPlaced(OrderPlacedEvent event) {
    // UNIQUE constraint on processed_events(event_id) guarantees exact-once business effect
    int inserted = processedEventRepo.insertIgnore(event.eventId(), Instant.now());
    if (inserted == 0) {
        return; // Duplicate delivery — safely ack and skip
    }
    billingService.createInvoice(event.orderId(), event.amountMinorUnits(), event.currency());
}
```

### 6.4 Two-Step Pagination Query (Fixes N+1 AND `HHH90003004` RAM OOM)

```java
public interface OrderRepository extends JpaRepository<Order, UUID> {

    // Step 1: Keyset (cursor) pagination on IDs ONLY — constant O(log n) index seek
    @Query("""
        SELECT o.id FROM Order o
        WHERE o.tenantId = :tenantId
          AND (o.createdAt < :lastTs OR (o.createdAt = :lastTs AND o.id < :lastId))
        ORDER BY o.createdAt DESC, o.id DESC
    """)
    List<UUID> findPageIds(
        @Param("tenantId") String tenantId,
        @Param("lastTs") Instant lastTs,
        @Param("lastId") UUID lastId,
        Pageable limitOnly // PageRequest.of(0, pageSize)
    );

    // Step 2: Fetch full graph with JOIN FETCH strictly for the bounded page of IDs
    @Query("""
        SELECT DISTINCT o FROM Order o
        LEFT JOIN FETCH o.items
        WHERE o.id IN :ids
        ORDER BY o.createdAt DESC, o.id DESC
    """)
    List<Order> findAllWithItemsByIdIn(@Param("ids") List<UUID> ids);
}
```

### 6.5 Flexible Constructor Bodies (Java 25 Final, JEP 513) & Sequenced Collections

```java
// JEP 513 (Final in Java 25): validate BEFORE calling super(...) — no more static helper hacks!
class PositiveRange extends Range {
    PositiveRange(int start, int end) {
        if (start < 0 || end < start) {
            throw new IllegalArgumentException("Invalid positive range: " + start + ".." + end);
        }
        super(start, end); // runs only after invariants pass
    }
}

// Sequenced Collections (Java 21+, JEP 431): uniform head/tail/reverse across List/Deque/LinkedHashSet
List<String> steps = List.of("validate", "charge", "notify");
String first = steps.getFirst();          // "validate"
String last  = steps.getLast();           // "notify"
List<String> rollbackOrder = steps.reversed(); // ["notify", "charge", "validate"] (live view!)
```

### 6.6 Spring Boot 3.x / 4.x Auto-Configuration Checklist

```text
src/main/resources/
└── META-INF/
    └── spring/
        └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```
Contents (one FQCN per line, replacing legacy `META-INF/spring.factories`):
```text
com.example.starter.PaymentsAutoConfiguration
com.example.starter.ObservabilityAutoConfiguration
```
**Key Annotations to Name Drop:**
- `@AutoConfiguration(after = DataSourceAutoConfiguration.class)` — explicit ordering
- `@ConditionalOnClass(DataSource.class)` — activate only when library exists on classpath
- `@ConditionalOnMissingBean(PaymentClient.class)` — always allow app overrides
- `@ConditionalOnProperty(prefix = "payments", name = "enabled", havingValue = "true", matchIfMissing = true)`
- Debug startup decisions: `java -jar app.jar --debug` or `GET /actuator/conditions`

### 6.7 Incident Triage Decision Tree (Interview Whiteboard Reference)

| Symptom in Production | First 3 Metrics / Signals to Check | Most Likely Root Cause | Immediate Mitigation & Permanent Fix |
|---|---|---|---|
| **All requests freeze under load, CPU < 20%** | HikariCP `active` == `maxPoolSize`, thread dump, `REQUIRES_NEW` usage | `REQUIRES_NEW` connection-pool deadlock or virtual-thread pinning (Java 21 `synchronized`) | Break `REQUIRES_NEW` nested tx; replace `synchronized` with `ReentrantLock` or upgrade to Java 25; bound calls with `Semaphore` |
| **Pod OOMKilled (exit 137) without `OutOfMemoryError`** | Container memory vs `-Xmx`, off-heap Netty direct buffers, native libs | `-Xmx` too close to pod limit leaving no room for Metaspace/stacks/direct memory | Use `-XX:MaxRAMPercentage=75.0` and cap `-XX:MaxDirectMemorySize`; check `jcmd VM.native_memory` |
| **Sudden 4× memory jump moving heap 30G → 34G** | Compressed OOPs status (`jcmd VM.flags`) | Crossed **~32 GB Compressed OOPs cutoff** → references doubled 4B → 8B | Stay ≤31 GB heap OR jump well above ~48+ GB; enable `-XX:+UseCompactObjectHeaders` on Java 25 |
| **`HHH90003004` + GC thrashing on list API** | Hibernate SQL log, heap spike per request | `JOIN FETCH` on `@OneToMany` + `Pageable` forced **in-memory pagination** | Switch to 2-step ID pagination + keyset cursor (`(created_at, id)`) |
| **Data committed even though exception was thrown** | Exception type (`Exception` vs `RuntimeException`), method call site | Checked exception skipped rollback, swallowed catch, or self-invocation bypassed proxy | Add `rollbackFor = Exception.class`, rethrow or use `TransactionTemplate`, move call to separate bean |
| **Custom starter beans vanished after Boot 2 → 3** | `--debug` Condition Evaluation Report, `META-INF/` layout | Legacy `META-INF/spring.factories` entry removed in Spring Boot 3+ | Move FQCNs to `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` |

### 6.8 Common Numbers & Thresholds to Drop in Java Interviews

| Metric / Rule | Exact Value / Formula | Why Interviewers Respect It |
|---|---|---|
| Platform thread default stack | **~1 MB** native memory per thread | Explains why 10k platform threads exhaust RAM while virtual threads thrive |
| Virtual thread idle heap size | **Hundreds of bytes – few KB** | Resizable continuation frame unmounted on blocking I/O |
| Compressed OOPs threshold | **~32 GB** heap (4B → 8B refs) | Classic JVM tuning trap (31 GB often fits more objects than 34 GB) |
| Compact Object Headers (JEP 519) | **12–16 B → 8 B** per object | Final in Java 25 LTS; 10–20%+ heap savings typical |
| `HashMap` load factor & treeify | `0.75` load; treeify at `len >= 8` **AND** `cap >= 64` | Untreeifies at `<= 6`; avoids false treeification on tiny maps |
| HikariCP sweet spot formula | `(core_count * 2) + effective_spindle_count` (~10–20/pod) | Larger pools hurt DB lock/cache throughput, not help it |
| G1GC vs Generational ZGC pause | G1: ~50–200 ms vs Gen ZGC: **< 1 ms** | Pick G1 for peak throughput, Gen ZGC for strict p99.9 latency SLAs |

### 6.9 Quick Pre-Interview Self-Check (Before Any Java / Spring Round)

- [ ] Can I distinguish **Final** Java 25 JEPs (Scoped Values JEP 506, Compact Headers JEP 519, Flexible Constructors JEP 513, Gen Shenandoah JEP 521) from **Preview** JEPs (Structured Concurrency JEP 505, Stable Values JEP 502, Primitive Patterns JEP 507)?
- [ ] Can I explain why Virtual Threads must **never** be pooled, and show `Semaphore` + `ScopedValue` from memory?
- [ ] Can I name all 4 Spring `@Transactional` traps (self-invocation, checked exception, swallowed exception, `REQUIRES_NEW` deadlock)?
- [ ] Can I fix both N+1 AND `HHH90003004` pagination without loading the whole table into RAM?
- [ ] Can I draw the **Transactional Outbox + Debezium CDC + Idempotent Consumer** flow cleanly on a whiteboard?


### 6.10 Java 25 Preview JEPs & Concurrency Quick-Reference Patterns

#### Stable Values (Java 25 Preview, JEP 502) — Thread-Safe Lazy Constant Folding
```java
// Requires --enable-preview in Java 25 LTS.
// Replaces verbose double-checked locking with at-most-once lazy init that HotSpot can constant-fold.
class TaxRateCache {
    private final StableValue<BigDecimal> defaultRate = StableValue.of();

    BigDecimal getDefaultRate() {
        return defaultRate.orElseSet(() -> loadRateFromConfig());
    }

    private BigDecimal loadRateFromConfig() {
        return new BigDecimal("0.05");
    }
}
```

#### Primitive Types in Patterns & `switch` (Java 25 Third Preview, JEP 507)
```java
// Requires --enable-preview in Java 25 LTS.
// Checks lossless primitive narrowing safely — no silent truncation, no unnecessary boxing.
static String classifyStatus(Object value) {
    return switch (value) {
        case int code when code >= 200 && code < 300 -> "2xx OK (" + code + ")";
        case int code when code == 429               -> "RATE_LIMITED";
        case long l when l instanceof int i          -> "Lossless int: " + i;
        case null                                    -> "MISSING";
        default                                      -> "OTHER: " + value;
    };
}
```

#### Java 21 Pinning Fix (`ReentrantLock` vs `synchronized`) & High-Contention Counters
```java
// On Java 21 LTS, blocking I/O inside `synchronized` pins the carrier thread.
// Use ReentrantLock so virtual threads unmount cleanly (Java 24/25 JEP 491 fixes synchronized too).
private final ReentrantLock tokenRefreshLock = new ReentrantLock();

String getAccessToken() {
    tokenRefreshLock.lock();
    try {
        return isExpired() ? refreshOverHttp() : cachedToken;
    } finally {
        tokenRefreshLock.unlock();
    }
}

// High-contention metrics counter: LongAdder stripes cells instead of retrying one CAS variable.
private final LongAdder requestCounter = new LongAdder();

void recordRequest() { requestCounter.increment(); }
long totalRequests() { return requestCounter.sum(); }
```

#### One-Page Spring Boot Production Guardrails (`application.yml` Baseline)
```yaml
spring:
  threads:
    virtual:
      enabled: true          # Java 21/25 LTS: great for I/O-bound Tomcat/MVC handlers
  jpa:
    open-in-view: false      # Prevents holding DB connections during JSON serialization / view render
    hibernate:
      ddl-auto: validate     # Always manage schema with Flyway / Liquibase — NEVER `update` in prod
  datasource:
    hikari:
      maximum-pool-size: 16  # Keep small (~2*cores + spindles); pair virtual threads with Semaphore
      connection-timeout: 3000
      leak-detection-threshold: 10000
server:
  shutdown: graceful         # Drains in-flight requests on SIGTERM
```

---

## Appendix: Drills, Mistakes & Night-Before Revision

> Note: flashcards and production checklists already exist above. This appendix adds the missing timed drills plus a weak-vs-strong table, tick-box revision, and hidden-answer recall.

### Common Mistakes: Weak vs Strong

| # | Weak answer / move | Strong answer / move | Why it matters |
|---|---|---|---|
| 1 | "HashMap is O(1), end of story." | "Average O(1); worst case degrades with collisions, treeified bins help, and a bad hashCode can still hurt." | Interviewers probe worst cases and hash quality. |
| 2 | Using `==` for strings/objects "because it worked." | Use `equals` for value, `==` only for identity/enums; explain interning traps. | Classic silent bug source. |
| 3 | Catching `Exception` and logging "error occurred." | Catch specific exceptions, preserve cause, add context, decide retry vs fail fast. | Observability and correct failure semantics. |
| 4 | Synchronizing everything to be thread-safe. | Prefer immutability, concurrent collections, atomic types; lock narrowly with a stated invariant. | Contention kills throughput; reasoning impresses. |
| 5 | "Spring `@Transactional` works on private/self-called methods." | It is proxy-based: self-invocation and non-public methods bypass it; structure beans accordingly. | Top Spring trap question. |
| 6 | N+1 queries discovered in production. | Fetch joins, entity graphs, batch size, DTO projections; verify with SQL logging in tests. | Most common JPA performance failure. |
| 7 | Returning JPA entities from REST controllers. | DTOs at the boundary; entities stay inside the persistence/service layer. | Avoids lazy-loading errors, cycles, and API leakage. |
| 8 | "GC tuning will fix our memory leak." | Heap dump, retained-size analysis, find the leak (static collections, listeners, ThreadLocal) first. | Tuning cannot fix unbounded retention. |
| 9 | Thread pool with unbounded queue "for safety." | Bounded queue, named rejection policy, sized from workload type (CPU vs IO). | Unbounded queues hide overload until OOM. |
| 10 | Comparing `ArrayList` vs `LinkedList` by textbook only. | Mention cache locality: ArrayList wins most real workloads, including many insertions. | Shows production judgement over memorization. |

### Timed Practice Drills

**Drill 1 — Collection choice sprint (10 minutes).** For eight scenarios (dedup with order, priority tasks, concurrent counters, range lookup, FIFO queue, etc.) name the collection and justify. *Pass:* 7/8 correct with complexity and one failure mode each.

**Drill 2 — Concurrency bug hunt (15 minutes).** Given a described check-then-act race on a HashMap, explain the failure and rewrite with the right concurrent structure. *Pass:* you name atomicity (not just visibility), choose `computeIfAbsent`/atomic correctly, and state the invariant.

**Drill 3 — Transaction trap talk-through (10 minutes).** Explain three ways `@Transactional` silently does nothing and how you test for it. *Pass:* self-invocation, checked-exception rollback rules, and proxy visibility all covered with fixes.

**Drill 4 — JVM incident (15 minutes).** "p99 latency spikes every few minutes, CPU normal." Walk your diagnosis: GC logs, heap, allocation rate, pause analysis. *Pass:* ordered steps, tools named, and a hypothesis tested before tuning flags are touched.

**Drill 5 — Mini design + code (30 minutes).** Design and sketch a rate limiter (token bucket) with thread safety and tests. *Pass:* clean interface, atomic refill logic, edge cases (clock, burst, per-key eviction) named, complexity stated.

### Night-Before Revision Checklist

- [ ] I can explain HashMap internals, resizing, and treeification.
- [ ] I can contrast equals/hashCode contract and its failure modes.
- [ ] I can explain volatile vs synchronized vs atomic precisely.
- [ ] I know executor sizing for CPU-bound vs IO-bound work.
- [ ] I can describe JVM memory areas and one GC algorithm's trade-offs.
- [ ] I can explain Spring proxying, transactions, and self-invocation.
- [ ] I can spot and fix N+1 and lazy-loading problems.
- [ ] I know records, sealed types, pattern matching, virtual threads — and their limits.
- [ ] I have one production story: leak, deadlock, or latency, with diagnosis steps.
- [ ] I can state complexity for every collection I plan to mention.

### Active Recall Questions

1. What breaks if equals is overridden but hashCode is not?
<details><summary>Answer</summary>Equal objects may land in different buckets, so HashMap/HashSet lookups fail unpredictably.</details>

2. volatile vs synchronized?
<details><summary>Answer</summary>volatile gives visibility and ordering for one variable; synchronized gives mutual exclusion plus visibility for a block/invariant.</details>

3. Why can check-then-act on ConcurrentHashMap still race?
<details><summary>Answer</summary>Individual operations are atomic, the compound sequence is not; use compute/merge style atomic methods.</details>

4. When do virtual threads help, and when not?
<details><summary>Answer</summary>Many blocking IO tasks; they do not speed CPU-bound work and pinning in synchronized blocks can limit benefit.</details>

5. Why does self-invocation bypass @Transactional?
<details><summary>Answer</summary>The proxy intercepts external calls only; `this.method()` never passes through the proxy.</details>

6. Checked exceptions and rollback?
<details><summary>Answer</summary>By default rollback is for runtime exceptions/errors; checked exceptions need explicit rollback rules.</details>

7. How do you fix an N+1?
<details><summary>Answer</summary>Fetch join/entity graph/batch fetching/DTO projection, verified by counting queries in a test.</details>

8. ArrayList vs LinkedList in practice?
<details><summary>Answer</summary>ArrayList's cache locality wins most cases; LinkedList rarely wins outside pure queue/deque patterns, where ArrayDeque is usually better.</details>

9. What does a heap dump tell you that metrics cannot?
<details><summary>Answer</summary>Which objects retain memory and the reference paths keeping them alive.</details>

10. Bounded vs unbounded executor queue?
<details><summary>Answer</summary>Bounded surfaces overload early with a rejection policy; unbounded converts overload into latency and OOM.</details>

11. Records: what do they give and not give?
<details><summary>Answer</summary>Immutable data carriers with generated equals/hashCode/toString; not a replacement for mutable entities or JPA entities.</details>

12. StringBuilder vs string concatenation in loops?
<details><summary>Answer</summary>Builder avoids quadratic copying; single-expression concatenation is optimized by the compiler/JVM.</details>

13. How do you make a class immutable?
<details><summary>Answer</summary>Final class/fields, defensive copies in and out, no setters, careful with mutable components.</details>

14. Deadlock: four conditions and one prevention?
<details><summary>Answer</summary>Mutual exclusion, hold-and-wait, no preemption, circular wait; prevent by consistent lock ordering.</details>

15. First three checks for a Java service OOM?
<details><summary>Answer</summary>Heap vs native memory, GC logs/retained growth, recent deploys and unbounded caches/queues.</details>

### Worked Example & Self-Scoring

**Worked example — "Our API got slow after adding a new endpoint."** Weak path: guess at GC tuning, add a cache, hope. Strong path: first reproduce with metrics — which endpoint, p50 versus p99, database time versus application time. Check query counts per request; a new endpoint that loads a collection and touches a lazy association in a loop is the classic N+1. Confirm with SQL logging in a test, fix with a fetch join or DTO projection, and add a query-count assertion so it cannot regress silently. Then check connection-pool saturation and thread-pool queue depth before touching JVM flags. This order — measure, isolate the layer, fix the cause, add a guardrail — is what interviewers are listening for. Notice that no step required exotic knowledge; the signal is disciplined sequencing and refusing to tune what you have not measured. The same sequence works for a memory leak (heap dump, retained size, reference path, fix, leak test), a deadlock (thread dump, lock ordering, fix, stress test), and a latency spike (GC logs, allocation rate, pause analysis, fix, load test). Practise narrating this loop until it is automatic, because under interview pressure you will fall back on your rehearsed sequence, not your best intentions.

**Self-scoring rubric (score each drill 0–2).** Correctness: did the answer actually work, including edge cases? Reasoning aloud: could a listener follow why each choice was made? Complexity: were time, space, and contention costs stated unprompted? Failure modes: did you name what breaks first and how you would notice? Honesty: did you separate hands-on experience from studied knowledge? A total of 8–10 means interview-ready on that topic; 5–7 means drill it again tomorrow with a timer; below 5 means re-read the relevant chapter section first, then repeat the drill closed-book. Track scores in a simple table with dates — improvement you can see is motivation you can trust, and a flat score tells you exactly which chapter to revisit instead of re-reading everything. On the final evening, only re-run drills scoring below 8; protect sleep over marginal gains.
