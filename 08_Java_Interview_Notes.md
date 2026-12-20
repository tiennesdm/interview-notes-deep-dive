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
