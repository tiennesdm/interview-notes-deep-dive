# Node.js — Basic to Advanced Interview Preparation Notes

> **Target Roles:** Backend Engineer (Node.js), Senior Full-Stack Engineer, Staff Platform / Distributed Systems Engineer
> **Difficulty Progression:** `Basic → Intermediate → Advanced → Staff/Architect`
> **Stack Scope:** Node.js 20/22 LTS, V8 Engine, libuv, Event Loop, Streams & Backpressure, Worker Threads / Cluster, Express / Fastify, Memory & GC Debugging, Security, Observability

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

### 1.1 Core Mental Model
Node.js is an **asynchronous, event-driven JavaScript runtime** built on Chrome's **V8** engine and **libuv** (C library providing the event loop, async I/O, and thread pool).
- **Single-threaded JS execution** (one call stack per isolate), NOT single-threaded overall — OS kernel handles network I/O asynchronously (epoll/kqueue/IOCP), and libuv's thread pool handles blocking ops (fs, dns.lookup, crypto, zlib).
- Excels at **high-concurrency I/O-bound** workloads (APIs, BFFs, WebSockets, streaming proxies).
- Poor fit for **heavy synchronous CPU work** on the main thread (image encoding, PDF generation, ML inference) unless offloaded to `worker_threads` or external services.

### 1.2 Module Systems: CommonJS (CJS) vs ES Modules (ESM)

| Dimension | CommonJS (`require` / `module.exports`) | ES Modules (`import` / `export`) |
| :--- | :--- | :--- |
| **Loading** | Synchronous, dynamic (inside `if` blocks) | Asynchronous, statically analyzable |
| **Bindings** | Value copy of exports at require time | **Live read-only bindings** |
| **Top-level `await`** | Not supported | Supported |
| **Tree-shaking** | Hard (dynamic) | Easy (static graph) |
| **File extensions** | `.cjs` or default `.js` | `.mjs` or `"type": "module"` in `package.json` |
| **Globals** | `__dirname`, `__filename`, `require` | `import.meta.dirname` (Node 20.11+), `import.meta.url` |

### 1.3 Asynchronous Patterns Evolution
```js
import { readFile } from 'node:fs/promises';

// 1. Error-first callback (legacy): (err, data) => {}
// 2. Promises + async/await (modern standard)
async function loadConfig(path) {
  const raw = await readFile(path, 'utf8');
  return JSON.parse(raw);
}

// Parallel execution (independent I/O) — NEVER await sequentially inside a loop!
const [users, orders] = await Promise.all([fetchUsers(), fetchOrders()]);

// Fault-tolerant parallel execution (partial failures allowed)
const results = await Promise.allSettled([sendEmail(), sendSMS(), sendPush()]);
const failed = results.filter((r) => r.status === 'rejected');
```

### 1.4 Buffers & TypedArrays
`Buffer` is a fixed-length chunk of **off-heap memory** allocated outside V8's JS heap (to manipulate raw binary TCP/file data efficiently).
```js
// Always prefer Buffer.from / Buffer.alloc (zero-filled, safe)
const safe = Buffer.alloc(16);
const encoded = Buffer.from('hello world', 'utf8').toString('base64');

// AVOID Buffer.allocUnsafe() unless you immediately overwrite every byte
// (it can leak old process memory containing secrets!)
```

### 1.5 EventEmitter Basics
Core foundation for HTTP servers, streams, sockets, and child processes.
- Listeners execute **synchronously** in registration order.
- An unhandled `'error'` event **crashes the entire Node process**.
- Default limit is 10 listeners per event (prevents accidental memory leaks; emits `MaxListenersExceededWarning`).

---

## 2. Core Mechanics & Internals (Intermediate)

### 2.1 The Node.js Event Loop Phases (libuv)
Each loop iteration (tick) processes 6 phases in exact order:

| Phase | Purpose | Examples |
| :--- | :--- | :--- |
| **1. Timers** | Executes expired callbacks from timers | `setTimeout()`, `setInterval()` |
| **2. Pending Callbacks** | Deferred I/O callbacks (e.g., TCP `ECONNREFUSED`) | System-level errors |
| **3. Idle, Prepare** | Internal libuv housekeeping | Internal only |
| **4. Poll** | Retrieves new I/O events; executes I/O callbacks; **blocks** if idle | Socket reads, DB responses, `fs.readFile` |
| **5. Check** | Executes callbacks scheduled immediately after Poll | `setImmediate()` |
| **6. Close Callbacks** | Resource cleanup callbacks | `socket.on('close', ...)` |

### 2.2 Microtask Queues: `process.nextTick` vs `Promise` Microtasks
Microtasks are **NOT** a libuv phase — they are drained **between every callback / phase transition** before the loop advances:
1. **`process.nextTick` queue** (highest priority — drained **completely** first!)
2. **Promise microtask queue** (`Promise.then/catch/finally`, `queueMicrotask`)

```js
setTimeout(() => console.log('1. timeout'), 0);
setImmediate(() => console.log('2. immediate'));

Promise.resolve().then(() => console.log('3. promise'));
process.nextTick(() => console.log('4. nextTick'));

console.log('5. sync');
// Guaranteed order: 5. sync → 4. nextTick → 3. promise → (1 vs 2 nondeterministic at top level!)
// Inside an I/O callback (Poll phase), setImmediate ALWAYS fires before setTimeout(fn, 0).
```
> **Warning:** Recursive `process.nextTick()` starves the entire Event Loop (I/O callbacks never run). Prefer `setImmediate()` to break up heavy loops.

### 2.3 The libuv Thread Pool (`UV_THREADPOOL_SIZE`)
- Default size: **4 threads** (configurable via env var `UV_THREADPOOL_SIZE`, max 1024).
- **Uses thread pool:** `fs.*` (async file I/O), `dns.lookup()` (OS `getaddrinfo` — *NOT* `dns.resolve*` which uses c-ares network I/O!), `crypto.pbkdf2`/`scrypt`/`randomBytes`, `zlib`.
- **Does NOT use thread pool:** TCP/UDP/HTTP sockets (handled natively by OS kernel async multiplexer: `epoll` on Linux, `kqueue` on macOS, `IOCP` on Windows).

### 2.4 Streams & Backpressure
Loading a 2GB CSV with `fs.readFile()` throws OOM. Streams process data chunk-by-chunk (default `highWaterMark`: 64KB for files, 16KB for generic streams).

**Backpressure** happens when a fast `Readable` overwhelms a slow `Writable`. When `writable.write(chunk)` returns `false`, the producer **must pause** until the `'drain'` event fires.

```js
import { pipeline } from 'node:stream/promises';
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';

// ALWAYS use pipeline() — handles backpressure, error propagation, and FD cleanup automatically!
await pipeline(
  createReadStream('/data/large-export.csv'),
  createGzip(),
  createWriteStream('/data/large-export.csv.gz')
);
```

### 2.5 Concurrency Models: `worker_threads` vs `cluster` vs `child_process`

| Mechanism | Memory Space | Best Use Case | Communication | Overhead |
| :--- | :--- | :--- | :--- | :--- |
| **`worker_threads`** | **Shared process** (separate V8 isolate per thread) | CPU-bound JS (parsing, crypto, image/math) | `postMessage`, `SharedArrayBuffer`, `Atomics` | Low |
| **`cluster`** | Separate OS processes (shared server port) | Scaling single-core HTTP server across all CPU cores (or use PM2/K8s replicas) | IPC channel | Medium |
| **`child_process`** | Separate OS process & binary | Running external CLI tools (`ffmpeg`, `python`, `wkhtmltopdf`) | stdio pipes / IPC | High |

> **Container/K8s rule:** Inside Kubernetes, run **1 Node process per container** and scale horizontally with pod replicas rather than `cluster` mode (simpler memory limits, OOM isolation, and CPU throttling predictability).

### 2.6 V8 Memory Structure & Garbage Collection
- **Young Generation (New Space, ~1–64MB):** Short-lived objects. Collected fast via **Scavenge** (Cheney's copying algorithm: Semi-space From → To).
- **Old Generation (Old Space):** Objects surviving 2 scavenges are promoted here. Collected via **Major GC (Mark-Sweep-Compact)** — Orinoco performs **concurrent/incremental marking** to minimize Stop-The-World (STW) pauses.
- **Large Object Space:** Objects exceeding size threshold (not moved during GC).
- **Default heap limit:** ~1.5–4GB depending on system RAM. Override with `--max-old-space-size=4096` (set to **~75%** of container cgroup memory limit to leave room for native buffers/libuv/V8 stack).

---

## 3. Advanced & Production Patterns

### 3.1 Memory Leak Debugging Workflow
Common root causes:
1. Unbounded in-memory caches (`new Map()` / plain object growing forever — use `lru-cache` with TTL & `max`).
2. Global variables or accidental closures retaining large request/response objects.
3. Unremoved `EventEmitter` listeners or timers holding references.
4. Unconsumed streams or hanging HTTP sockets.

**Debugging steps:**
1. Reproduce with load test while monitoring `process.memoryUsage().heapUsed` & `rss`.
2. Connect Chrome DevTools (`node --inspect`) or capture snapshots programmatically (`v8.writeHeapSnapshot()`).
3. Take **3 heap snapshots** (baseline → after load → after GC & more load).
4. Compare Snapshot 3 vs Snapshot 1 using **Retainers tree** (sort by `Delta` / `Size Delta`) to find objects staying alive unexpectedly.
5. Check **Event Loop Lag** using `perf_hooks.monitorEventLoopDelay({ resolution: 20 })`.

### 3.2 Express vs Fastify Architecture & Error Handling
- **Express:** Minimalist, massive ecosystem; uses regex-based linear route matching and `app.use((err, req, res, next) => ...)` 4-arg error middleware. Older Express v4 does **not** catch rejected promises in `async` handlers automatically (Express v5 fixes this).
- **Fastify:** Schema-driven (AJV JSON Schema validation + `fast-json-stringify` **2–5× faster JSON serialization**), radix-tree router (`find-my-way`), native `async/await` support, built-in Pino structured logger, and encapsulated plugin system.

```js
// Centralized async error handling + safe operational errors (Express v4/v5)
export class AppError extends Error {
  constructor(message, statusCode = 500, code = 'INTERNAL_ERROR') {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;
  }
}

// Global error middleware (MUST have 4 parameters!)
export function errorHandler(err, req, res, _next) {
  const status = err.isOperational ? err.statusCode : 500;
  req.log?.error({ err, reqId: req.id }, 'request failed');
  res.status(status).json({
    error: {
      code: err.isOperational ? err.code : 'INTERNAL_ERROR',
      message: err.isOperational ? err.message : 'Internal Server Error',
      requestId: req.id,
    },
  });
}
```

### 3.3 Graceful Shutdown (Zero Dropped Requests on K8s Deploy)
```js
let isShuttingDown = false;

app.get('/health/live', (_req, res) => res.status(200).send('ok'));
app.get('/health/ready', (_req, res) =>
  isShuttingDown ? res.status(503).send('draining') : res.status(200).send('ready')
);

async function shutdown(signal) {
  if (isShuttingDown) return;
  isShuttingDown = true;
  logger.info({ signal }, 'starting graceful shutdown');

  // Force exit safeguard (below K8s terminationGracePeriodSeconds, e.g. 30s)
  const timer = setTimeout(() => {
    logger.error('forced shutdown after timeout');
    process.exit(1);
  }, 15_000).unref();

  // 1. Stop accepting new connections; finish in-flight HTTP requests
  server.close(async (err) => {
    if (err) logger.error({ err }, 'server close error');
    try {
      // 2. Drain DB pools, Redis, Kafka producers
      await Promise.allSettled([db.end(), redis.quit(), producer.disconnect()]);
      clearTimeout(timer);
      process.exit(0);
    } catch (e) {
      logger.error({ err: e }, 'cleanup failed');
      process.exit(1);
    }
  });
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```
> **Note:** On `uncaughtException`, log the error and exit (`process.exit(1)`) — process state is corrupt and unsafe to continue serving.

### 3.4 Authentication, Authorization & Rate Limiting
- **JWT Best Practices:** Short-lived access tokens (5–15 min) + opaque/rotating refresh tokens stored hashed in DB/Redis (enabling instant revocation & reuse detection). Verify **algorithm allowlist** (`algorithms: ['RS256']` or `'EdDSA'`) — never accept `none` or blindly trust token header `alg`.
- **Cookies vs `localStorage`:** Store refresh tokens in `HttpOnly; Secure; SameSite=Lax/Strict` cookies to mitigate XSS theft.
- **Rate Limiting:** Implement distributed **Token Bucket** or **Sliding Window Log** in **Redis (Lua script for atomicity)** so limits work across multiple replicas (in-memory rate limiters fail when horizontally scaled).
- **Security Headers & Hardening:** `helmet()`, strict CORS allowlist, payload size limits (`express.json({ limit: '1mb' })`), ReDoS-safe regexes, parameterized SQL queries, `crypto.timingSafeEqual()` for HMAC/webhook signature checks.

### 3.5 Observability: Logging, Metrics, Tracing
- **Structured JSON Logging (Pino):** High-throughput, low-overhead, async worker transport. Attach correlation ID (`AsyncLocalStorage`) automatically to every log line and outgoing HTTP header.
- **Metrics (Prometheus / OpenTelemetry):** Track **RED** (Rate, Errors, Duration p50/p95/p99), Event Loop lag, active handles, GC pause time, DB pool wait queue.
- **Distributed Tracing (OpenTelemetry):** Auto-instrument HTTP/gRPC/Postgres/Redis spans propagated via W3C `traceparent` header.

```js
import { AsyncLocalStorage } from 'node:async_hooks';
export const requestContext = new AsyncLocalStorage();

// Middleware binds reqId without threading params through every function!
app.use((req, res, next) => {
  const reqId = req.headers['x-request-id'] || crypto.randomUUID();
  res.setHeader('x-request-id', reqId);
  requestContext.run({ reqId }, next);
});
```

### 3.6 High-Throughput Tuning Tips
1. **HTTP Keep-Alive Tuning:** Set `server.keepAliveTimeout = 65_000` and `server.headersTimeout = 66_000` (above ALB/NGINX 60s idle timeout) to prevent intermittent `502 Bad Gateway` errors.
2. **Connection Pooling:** Reuse DB/Redis/HTTP connections (`undici` Agent with `keepAliveTimeout` / `connections`).
3. **Avoid sync APIs** on request path (`fs.readFileSync`, `JSON.parse` of multi-MB payloads, `bcrypt.hashSync`).
4. **Node 20/22 native features:** Built-in `fetch` (undici), `node:test` runner, `--env-file=.env`, `--watch`, `crypto.randomUUID()`, native Web Streams.

---

## 4. Architecture Diagram

```mermaid
flowchart TB
    JS["JavaScript Application (V8 Isolate)\nCall Stack + Heap (New/Old Space)"]
    Micro["Microtask Queues\n1. process.nextTick  2. Promise.then"]
    Bindings["Node.js C++ Bindings"]

    subgraph Libuv["libuv Runtime"]
        Loop["Event Loop Phases:\nTimers → Pending → Poll → Check → Close"]
        Pool["Thread Pool (default 4)\nfs, dns.lookup, crypto, zlib"]
        OS["OS Kernel Async I/O\nepoll / kqueue / IOCP\n(TCP, UDP, HTTP Sockets)"]
    end

    JS --> Micro
    JS --> Bindings
    Bindings --> Loop
    Loop --> OS
    Loop --> Pool
    OS -.->|"Completed Network Events"| Loop
    Pool -.->|"Completed Blocking Work"| Loop
    Loop -->|"Enqueue Callbacks"| JS
```

---

## 5. Top 24 Interview Questions & Deep Answers

### Basic (1–6)
1. **Is Node.js single-threaded?**
   JavaScript code executes on a single main thread per isolate. However, Node.js as a platform uses OS async kernel multiplexing for network I/O and libuv's multi-threaded pool (`UV_THREADPOOL_SIZE`, default 4) for blocking filesystem, DNS, crypto, and compression operations.
2. **Difference between CommonJS and ES Modules?**
   CJS (`require`) is synchronous, dynamic, and returns value copies. ESM (`import`) is async, statically analyzable (enabling tree-shaking), uses live read-only bindings, and supports top-level `await`.
3. **What is `Buffer` and where is it allocated?**
   `Buffer` represents raw binary data stored in **off-heap memory** (outside V8's garbage-collected JS heap) so Node can handle TCP packets and file streams efficiently without GC pressure.
4. **Why does an unhandled `'error'` event on an `EventEmitter` crash the process?**
   Node treats `'error'` as a special event name: if zero listeners are attached, Node throws the error synchronously, which becomes an `uncaughtException` and terminates the process unless explicitly caught.
5. **Difference between `Promise.all` and `Promise.allSettled`?**
   `Promise.all` fails fast — if any promise rejects, the whole call rejects immediately. `Promise.allSettled` always waits for all promises to finish and returns `{ status: 'fulfilled' | 'rejected', value | reason }` for each.
6. **What is `package-lock.json` and why use `npm ci` in CI?**
   `package-lock.json` pins the exact resolved dependency tree and integrity hashes. `npm ci` installs strictly from the lockfile, deletes `node_modules` first, fails if `package.json` and lockfile disagree, and ensures reproducible builds.

### Intermediate (7–12)
7. **Explain the execution order of `process.nextTick`, `Promise.then`, `setTimeout(0)`, and `setImmediate`.**
   Synchronous code runs first. Then `process.nextTick` drains completely, followed by the Promise microtask queue. After that, the Event Loop proceeds through phases: Timers (`setTimeout`), Poll (I/O), Check (`setImmediate`). Inside an I/O callback, `setImmediate` always runs before `setTimeout(0)`. At the top level, `setTimeout(0)` vs `setImmediate` order is non-deterministic.
8. **Why does `dns.lookup()` behave differently under load than `dns.resolve4()`?**
   `dns.lookup()` calls the synchronous OS `getaddrinfo()` function inside **libuv's thread pool**, so slow DNS can exhaust all 4 threads and starve `fs`/`crypto` ops! `dns.resolve4()` sends async UDP/TCP DNS queries directly over the network without touching the thread pool.
9. **What is backpressure in Node.js streams and how do you handle it?**
   When a `Readable` produces data faster than a `Writable` can consume, chunks buffer in RAM and can cause OOM. Calling `writable.write()` returns `false` when its internal buffer hits `highWaterMark`; you must pause reading until `'drain'` fires. Using `stream.promises.pipeline()` handles this automatically.
10. **Compare `worker_threads`, `cluster`, and `child_process`.**
    `worker_threads` share memory/process for CPU-bound JS tasks. `cluster` forks separate Node processes sharing a listening port for multi-core HTTP scaling. `child_process` spawns external executables (Python, FFmpeg) with isolated OS processes.
11. **How does `AsyncLocalStorage` work and why is it essential in microservices?**
    It propagates context (request ID, trace ID, authenticated user, tenant ID) across asynchronous boundaries (promises, timers, callbacks) without passing a `ctx` object through every function signature.
12. **What causes `502 Bad Gateway` intermittently behind AWS ALB / NGINX with Node.js?**
    Node's default `server.keepAliveTimeout` is **5 seconds**, whereas ALB/NGINX default idle timeout is **60 seconds**. If Node closes an idle socket at the exact millisecond the load balancer sends a new request on it, the LB gets a reset → `502`. Fix: set `keepAliveTimeout = 65_000` and `headersTimeout = 66_000`.

### Advanced (13–18)
13. **Explain V8's generational GC (Scavenge vs Mark-Sweep-Compact).**
    The **weak generational hypothesis** states most objects die young. New Space uses fast copying **Scavenge** GC (live objects copied between From/To semi-spaces). Survivors after two scavenges are promoted to Old Space, collected less frequently by **Mark-Sweep-Compact** using concurrent/incremental marking (Orinoco) to minimize STW pauses.
14. **How do you prevent Event Loop starvation while running a heavy loop over 1M items?**
    Either offload the computation to a `worker_threads` pool (like `piscina`), or yield control periodically via `setImmediate()` (never `process.nextTick()`, which starves I/O!).
15. **What is the difference between `rss`, `heapTotal`, `heapUsed`, and `external` in `process.memoryUsage()`?**
    `rss` (Resident Set Size) is total RAM allocated to the OS process (code, stack, heap, native buffers). `heapTotal`/`heapUsed` are V8 JS heap allocations. `external` covers C++ objects bound to JS (e.g., `Buffer` off-heap allocations, `ArrayBuffer`). High `rss` with flat `heapUsed` points to native/Buffer leaks.
16. **How do you detect and prevent `prototype pollution` and `ReDoS` in Node APIs?**
    Prototype pollution: reject `__proto__`, `constructor`, `prototype` keys during deep merge; validate payloads strictly with Zod/AJV (`additionalProperties: false`); use `Map` or `Object.create(null)`. ReDoS: avoid nested quantifiers (`(a+)+$`), enforce max input lengths, or use linear-time regex engine (`re2`).
17. **Explain graceful shutdown sequence on Kubernetes `SIGTERM`.**
    Flip readiness probe (`/health/ready`) to `503` so kube-proxy stops routing new traffic → call `server.close()` to stop accepting new sockets and wait for in-flight requests → drain DB/Redis/Kafka connections → `process.exit(0)` before `terminationGracePeriodSeconds` (with a safety force-exit timer).
18. **Why should you use `crypto.timingSafeEqual` for webhook HMAC verification?**
    Standard string comparison (`===`) short-circuits on the first mismatched byte, leaking timing side-channel information allowing attackers to brute-force valid signatures byte-by-byte. `timingSafeEqual` compares fixed-length buffers in constant time.

### Real-World Scenario / Debugging (19–24)
19. **Production Node pod restarts every 6 hours with `OOMKilled` (exit code 137). How do you diagnose?**
    Exit 137 means the Linux kernel OOM killer terminated the container when RSS exceeded the cgroup limit. Check whether `--max-old-space-size` is tuned to ~75% of container limit. Then differentiate V8 heap leak (`heapUsed` climbing) vs native/Buffer leak (`rss` climbing while `heapUsed` is flat). Capture heap snapshots before crash (`v8.writeHeapSnapshot()` or `--heapsnapshot-signal=SIGUSR2`) and inspect Retainers.
20. **API p99 latency spikes from 40ms to 3,000ms under load even though CPU is only 25%. Likely causes?**
    1. **libuv thread pool exhaustion** (heavy `fs`, `bcrypt`, `crypto`, or `dns.lookup` blocking 4 threads).
    2. **DB connection pool saturation** (requests queueing for a connection).
    3. **Short Event Loop blocks** (e.g., synchronous `JSON.parse` of 10MB responses or large regex).
    Verify with `monitorEventLoopDelay` and DB pool wait-queue metrics.
21. **Your Express service runs behind 10 K8s pods and users bypass rate limits. Why?**
    Using an in-memory rate limiter tracks counters per pod instead of globally (giving attackers 10× the limit). Switch to a **Redis-backed atomic Lua script** (sliding window or token bucket) shared across all pods.
22. **You need to generate and serve a 500MB CSV report from PostgreSQL without crashing Node.**
    Stream rows from Postgres using a server-side cursor (`pg-query-stream`) → transform rows via a `Transform` stream → pipe through `zlib.createGzip()` → stream straight to the HTTP response using `stream.promises.pipeline()`. Memory stays flat (~tens of MB) regardless of report size.
23. **A team notices `bcrypt` hashing slows down unrelated `GET /health` or file-read requests. Why?**
    Node's `bcrypt` runs in the **libuv thread pool** (default 4 threads). Concurrent logins saturate all 4 threads, stalling other thread-pool tasks. Fix: tune `UV_THREADPOOL_SIZE` (e.g., 16), offload hashing to a bounded queue/worker pool, or migrate to rate-limited Argon2id with calibrated cost.
24. **How do you prevent double-charging when a client retries a timed-out `POST /payments` request?**
    Require an **`Idempotency-Key` header** per payment attempt. Atomically lock/store the key in Redis/Postgres (`UNIQUE` constraint) with status `PROCESSING`. Concurrent duplicate returns `409 Conflict` or waits; completed duplicate returns the exact cached response without calling Stripe/PSP again.

---

## 6. Common Pitfalls & Anti-Patterns

### 6.1 Sequential `await` Inside Loops
```js
// BAD: N round trips sequentially (N * 50ms)
for (const id of ids) {
  results.push(await fetchItem(id));
}

// GOOD: Bounded concurrency (avoid overwhelming downstream DB with 10k simultaneous calls)
import pLimit from 'p-limit';
const limit = pLimit(10);
const results = await Promise.all(ids.map((id) => limit(() => fetchItem(id))));
```

### 6.2 Swallowing Errors or Continuing After `uncaughtException`
```js
// BAD: Process is left in an inconsistent, corrupted memory state!
process.on('uncaughtException', (err) => {
  console.log('ignored:', err);
});

// GOOD: Log structured error, trigger graceful exit, let K8s restart fresh pod
process.on('uncaughtException', (err) => {
  logger.fatal({ err }, 'uncaughtException — exiting');
  process.exit(1);
});
```

### 6.3 Using `fs.readFile` / Manual `.pipe()` Without Error Handling
```js
// BAD: Crashes on ENOENT or leaks file descriptors if res closes early
fs.createReadStream(file).pipe(res);

// GOOD: pipeline() cleans up every stream and propagates errors cleanly
await pipeline(fs.createReadStream(file), res);
```

### 6.4 Blocking the Main Thread with Sync Crypto / `JSON.parse` / `Buffer.allocUnsafe`
- Never use `readFileSync`, `pbkdf2Sync`, or `bcrypt.hashSync` inside HTTP handlers.
- Never use `Buffer.allocUnsafe()` for user-facing responses (memory disclosure vulnerability).

### 6.5 Unbounded In-Memory Caches
```js
// BAD: Guaranteed OOM leak over time
const cache = new Map();
cache.set(req.url, payload);

// GOOD: Bounded LRU cache with max entries + TTL (or Redis for multi-pod)
import { LRUCache } from 'lru-cache';
const cache = new LRUCache({ max: 5000, ttl: 1000 * 60 * 5 });
```

---

## 7. 2-Minute Quick Revision Cheat Sheet

- **Event Loop Phases:** Timers (`setTimeout`/`setInterval`) → Pending → Idle/Prepare → **Poll (I/O)** → Check (`setImmediate`) → Close.
- **Microtasks (between phases):** **`process.nextTick()` FIRST**, then **Promise microtasks** (`then`/`queueMicrotask`). Inside I/O, `setImmediate` beats `setTimeout(0)`.
- **libuv Thread Pool (`UV_THREADPOOL_SIZE=4`):** `fs`, **`dns.lookup`**, `crypto`, `zlib`. (Sockets use OS `epoll`/`kqueue`/`IOCP`).
- **Streams:** Always use `stream.promises.pipeline()` for automatic **backpressure** + cleanup.
- **Scaling:** `worker_threads` (CPU JS) | `cluster` (multi-core HTTP) | `child_process` (external CLI). K8s prefers 1 process/pod.
- **V8 GC:** New Space (Scavenge copying) → Old Space (Mark-Sweep-Compact). Tune `--max-old-space-size` to ~75% of container RAM.
- **Production Must-Haves:** Graceful `SIGTERM` shutdown, readiness `503` drain, `keepAliveTimeout = 65000` (fix 502s), `AsyncLocalStorage` trace/req IDs, Pino JSON logs, Redis distributed rate limiting, `timingSafeEqual` for HMACs, `lru-cache` bounds.


---
---

# Textbook Deep Dive Edition (Senior / Staff Level)

> The sections below extend the quick-reference notes into an exhaustive, production-battle-tested reference covering Node.js/libuv/V8 internals, complete production blueprints, real outage war stories, 28 senior/staff questions & concurrency puzzles, and 2 machine-round coding problems.

---

## Deep Dive Part A: Runtime & VM Internals

### A.1 Exact libuv Event Loop Execution & Microtask Draining Rules

Node.js runs a single JavaScript main thread backed by **libuv** (`uv_run()` in C). Every iteration ("tick") of the event loop executes a strict sequence of phases. Crucially, **`process.nextTick()` and V8 Promise microtasks are NOT libuv phases** — they live inside Node.js/V8 C++ bindings and drain **between every single phase transition** and (since Node 11+) **after every individual timer/immediate callback**.

```text
   ┌──────────────────────────────────────────────────────────────┐
   │                    uv_run() ONE ITERATION                    │
   └──────────────────────────────────────────────────────────────┘
                              │
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 1. TIMERS PHASE                                              │
   │    Min-heap of expired setTimeout / setInterval callbacks    │
   │    → after each callback: drain nextTickQueue → microtasks   │
   └──────────────────────────────────────────────────────────────┘
                              │  [drain nextTick → microtask]
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 2. PENDING CALLBACKS (I/O callbacks deferred from prev tick)│
   │    e.g. TCP ECONNREFUSED, system errors                      │
   └──────────────────────────────────────────────────────────────┘
                              │  [drain nextTick → microtask]
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 3. IDLE, PREPARE (internal libuv bookkeeping only)           │
   └──────────────────────────────────────────────────────────────┘
                              │
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 4. POLL PHASE (epoll_wait / kevent / GetQueuedCompletion...) │
   │    - Calculates max block timeout (until next timer or 0 if  │
   │      setImmediate / pending / close handles exist)           │
   │    - Dispatches ready socket/pipe/threadpool completion CBs  │
   │    - After EACH I/O CB: drain nextTickQueue → microtasks     │
   └──────────────────────────────────────────────────────────────┘
                              │  [drain nextTick → microtask]
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 5. CHECK PHASE                                               │
   │    setImmediate() callbacks (always runs after Poll!)        │
   │    → after each callback: drain nextTickQueue → microtasks   │
   └──────────────────────────────────────────────────────────────┘
                              │  [drain nextTick → microtask]
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 6. CLOSE CALLBACKS                                           │
   │    socket.on('close'), handle.destroy() cleanup              │
   └──────────────────────────────────────────────────────────────┘
                              │  [drain nextTick → microtask]
                              ▼
                    uv_loop_alive()? ──► YES: repeat   NO: exit
```

#### Critical Subtleties Senior Engineers Must Know
1. **`process.nextTick()` Queue vs V8 Microtask Queue (`Promise.then`, `queueMicrotask`, `async/await`):**
   - `process.nextTick` callbacks are stored in Node's `nextTickQueue` and **always run to complete exhaustion** *before* V8 drains `microtaskQueue`.
   - If a `nextTick` callback recursively schedules another `process.nextTick`, the event loop **starves completely** (I/O, timers, and even `Promise.then` never execute).
   - **Rule of thumb:** Prefer `queueMicrotask()` (standard Web/Node API) or `setImmediate()` for recursive deferral. Only use `process.nextTick()` when you must guarantee an event emitter listener attached synchronously after function return still receives the event (`const s = new MyStream(); s.on('data', ...)`).
2. **Node 11+ Timer/Immediate Parity Fix:**
   - Pre-Node 11, all expired `setTimeout` callbacks drained before `nextTick`/Promise microtasks ran.
   - Node 11+ drains `nextTickQueue` and `microtaskQueue` **immediately after each individual callback** in Timers and Check phases, matching browser macrotask/microtask semantics.
3. **Why `setTimeout(fn, 0)` vs `setImmediate(fn)` is non-deterministic at top level:**
   - In libuv, `setTimeout(fn, 0)` is clamped to **`1ms`** (`timeout < 1 || timeout > 2147483647 → 1`).
   - If the process enters the Timers phase in `< 1ms`, the timer has not expired yet, so it falls through to Poll → Check (`setImmediate` wins). If startup took `>= 1ms`, Timers fires first (`setTimeout` wins).
   - **Inside an I/O callback** (which runs in the Poll phase), the next phase is unconditionally **Check**, so `setImmediate()` **always** beats `setTimeout(fn, 0)`.
4. **How `uv_poll` decides whether to block:**
   - If the Poll queue is empty and `setImmediate()` callbacks exist, libuv sets `epoll_wait` timeout to `0` and proceeds immediately to Check.
   - Otherwise, it blocks up to the earliest timer expiration timestamp.
   - **Reference counting (`ref()` / `unref()`):** Every active handle/timer holds a ref count. Calling `timer.unref()` lets Node exit cleanly if that timer is the only remaining handle (critical for background metrics flushers).
5. **What uses the libuv Thread Pool (`UV_THREADPOOL_SIZE`, default 4, max 1024) vs OS Async I/O:**
   | Operation | Execution Mechanism | Notes |
   |---|---|---|
   | TCP/UDP/Unix sockets, HTTP | OS kernel (`epoll`/`kqueue`/`IOCP`) | True non-blocking async, scales to 100k+ FDs |
   | `dns.resolve*()` | OS network via `c-ares` | Does **NOT** touch thread pool |
   | `dns.lookup()` | **libuv thread pool** (`getaddrinfo`) | Default used by `http.get`/`fetch`! Can stall pool under DNS slowness |
   | `fs.*` (except `fs.watch`) | **libuv thread pool** | POSIX file I/O has no portable non-blocking poll |
   | `crypto.pbkdf2`, `scrypt`, `randomBytes`, `generateKeyPair` | **libuv thread pool** | CPU-bound C++ work offloaded to worker pool |
   | `zlib.*` (gzip/brotli/deflate) | **libuv thread pool** | Compression bursts compete with `fs` and `dns.lookup` |
   | `fs.watch` | OS (`inotify`/`FSEvents`/`ReadDirectoryChangesW`) | Not thread pool, OS kernel event |

   > **Env tuning pitfall:** `UV_THREADPOOL_SIZE` is read **once** on the first thread-pool submission. Setting `process.env.UV_THREADPOOL_SIZE = '16'` inside JS *after* an `fs`/`crypto` call has **zero effect**. Always pass it in the container env or at the very top of the entrypoint.

---

### A.2 V8 Compilation Pipeline: Ignition, TurboFan, Hidden Classes & Inline Caches

V8 executes JavaScript through a multi-tier pipeline designed to balance fast startup with peak C++-like throughput:

```text
JS Source ─► Parser ─► AST ─► Ignition (Bytecode Interpreter)
                                  │
                     Collects Type Feedback (FeedbackVector)
                                  │
                     Hot function / loop? ──► Sparkplug (Baseline JIT, fast, unoptimized)
                                  │
                     Very hot? ──────────────► Maglev (Mid-tier SSA JIT)
                                  │
                     Extremely hot? ─────────► TurboFan (Optimizing JIT)
                                                 │
                                    Speculative optimizations:
                                    • Type specialization (Smi / HeapNumber)
                                    • Inlining + Escape Analysis (scalar replacement)
                                    • Bounds-check elimination
                                                 │
                                    Assumption violated? ──► DEOPTIMIZATION ("bailout")
                                                             back to Ignition bytecode!
```

#### Hidden Classes (Maps / Shapes)
JavaScript objects are dynamic, so naive dictionary lookups (`obj["x"]`) would be ~20–50x slower than C struct field offsets. V8 solves this by assigning every object an internal **Hidden Class (Map)** describing its exact property layout (field names → byte offsets):
```js
function Point(x, y) {
  this.x = x; // Map0 → transition on 'x' → Map1 { x: offset 0 }
  this.y = y; // Map1 → transition on 'y' → Map2 { x: offset 0, y: offset 8 }
}
const p1 = new Point(1, 2); // Map2
const p2 = new Point(3, 4); // Shares Map2!

// ANTI-PATTERN: Different property insertion order creates DIFFERENT transition trees!
const p3 = { y: 4, x: 3 };  // Map3 { y: offset 0, x: offset 8 } ≠ Map2
```
- **Rule 1:** Initialize **all** object properties in the **same order** inside constructors/factories (set optional fields to `undefined`/`null` instead of conditionally adding them later).
- **Rule 2:** Never use `delete obj.prop` on hot objects — it forces V8 to transition the object into **Dictionary Mode** (slow hash-table backing store). Set `obj.prop = undefined` instead.

#### Inline Caches (ICs): Monomorphic → Polymorphic → Megamorphic
Every property load (`obj.x`) or method call has a call-site **Inline Cache** storing the expected Hidden Class and byte offset:
| IC State | # of Seen Maps | Lookup Mechanism | Relative Speed |
|---|---|---|---|
| **Uninitialized** | 0 | Full runtime lookup | Baseline |
| **Monomorphic** | 1 | Single pointer compare (`obj.map === cachedMap`) + direct offset load | **~1x (fastest, TurboFan inlines directly)** |
| **Polymorphic** | 2–4 | Small linear check over cached maps | ~2–4x slower |
| **Megamorphic** | >4 | Global hash-table stub lookup (cannot be inlined) | **~10–30x slower** |

```js
// Hot-loop example: keep argument shapes monomorphic!
function getArea(shape) { return shape.w * shape.h; } // Fast if all shapes share 1 Map
// Passing 6 different DTO shapes with extra/reordered keys turns this IC megamorphic!
```

#### Smi vs HeapNumber & Elements Kinds
- **Smi (Small Integer):** 31-bit signed integer stored **inline inside the tagged pointer** (LSB = `0`) — zero heap allocation!
- **HeapNumber:** Heap-allocated 64-bit IEEE-754 double box (used for floats or integers outside Smi range).
- **Arrays (`Elements Kinds`)** follow a one-way lattice: `PACKED_SMI_ELEMENTS` → `PACKED_DOUBLE_ELEMENTS` → `PACKED_ELEMENTS` → `HOLEY_SMI_ELEMENTS` → `HOLEY_DOUBLE_ELEMENTS` → `HOLEY_ELEMENTS`.
  - Creating a sparse array (`const a = new Array(1000)`) starts it as `HOLEY_ELEMENTS`, preventing fast contiguous iteration forever.
  - Prefer `[]` + `.push()` or TypedArrays (`Float64Array`/`Uint8Array`) for dense numeric buffers.

---

### A.3 V8 Heap Generations, Orinoco GC & Buffer Off-Heap Slab Allocator

V8 uses the **Weak Generational Hypothesis** (*most objects die young*):

```text
┌──────────────────────────────────────────────────────────────────────┐
│                         V8 MANAGED HEAP                              │
│  ┌────────────────────────────────────┐  ┌────────────────────────┐  │
│  │ NEW SPACE (Young Gen, ~1–32 MB)    │  │ OLD SPACE (Long-lived) │  │
│  │  ┌──────────────┐ ┌──────────────┐ │  │ • Old Pointer Space    │  │
│  │  │ From-Space   │ │ To-Space     │ │  │ • Old Data Space       │  │
│  │  │ (semi-space) │ │ (copy dest)  │ │  │ • Large Object Space   │  │
│  │  └──────────────┘ └──────────────┘ │  │   (>512 KB, never      │  │
│  │  GC: Minor GC / Scavenger (Cheney) │  │    copied/compacted)   │  │
│  └────────────────────────────────────┘  │ • Code Space (JIT)     │  │
│                                          │ • Map Space (Shapes)   │  │
│  OUTSIDE V8 HEAP (Native RSS Memory):    │ GC: Major GC           │  │
│  • Buffer / ArrayBuffer backing stores   │ (Mark-Sweep-Compact)   │  │
│  • C++ Addons (sharp, bcrypt, sqlite)    └────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

#### Minor GC (Scavenger — Cheney's Copying Algorithm)
- Fast stop-the-world pause (typically **< 2ms**), runs frequently.
- Allocates sequentially via a bump-pointer in **From-Space**.
- On exhaustion, live objects reachable from roots **and Old→New Remembered Set** (maintained by a **write barrier** tracking Old objects pointing to New objects) are copied to **To-Space**.
- Objects surviving **2 Scavenge cycles** are **promoted** to Old Space.
- From-Space and To-Space swap roles. Dead objects cost **zero** work to collect!

#### Major GC (Orinoco — Parallel, Incremental, Concurrent)
Runs on Old Space when allocation pressure reaches the dynamic limit:
1. **Concurrent Marking:** Background helper threads trace the object graph **while JS executes**, using **tri-color marking** (White = unvisited, Grey = queued, Black = visited & children queued) plus a **write barrier** so mutations cannot lose reachable white objects.
2. **Incremental Marking:** Short main-thread slices if allocation outpaces concurrent markers.
3. **Sweeping (Concurrent & Lazy):** Dead White object ranges are added back to free-lists for reuse without pausing JS.
4. **Compaction (Parallel):** When memory fragmentation exceeds threshold, live objects from fragmented pages are evacuated to contiguous pages, updating pointers via slots buffer.

#### Important V8 Memory Flags
- `--max-old-space-size=<MB>`: Caps Old Space (default ~2–4 GB on 64-bit). In K8s, **always set to ~70–75% of container memory limit** (leaving 25–30% for native Buffers, V8 Code Space, libuv stacks, and OS overhead).
- `--trace-gc` / `--trace-gc-verbose`: Prints every Scavenge/Mark-Compact pause and heap delta.
- `--expose-gc`: Enables `global.gc()` (profiling/tests only, **never** in production request paths).
- `--heapsnapshot-signal=SIGUSR2`: Capture a heap snapshot from a live stuck pod without restarting it.

#### Node.js `Buffer` Off-Heap Slab Allocator
`Buffer` instances allocate their raw bytes **outside the V8 Old Space** (in C++ `ArrayBuffer` backing memory), so they do not count toward `--max-old-space-size` — they show up in `process.memoryUsage().external` and `arrayBuffers` (and container RSS!).
- For allocations `< Buffer.poolSize >>> 1` (`< 4 KB`, since `Buffer.poolSize = 8192`):
  - `Buffer.from(str)` and `Buffer.allocUnsafe(size)` slice from a **shared 8 KB slab** via a bump pointer (avoiding costly per-call `malloc()` syscalls).
  - **Security & Retention Warning:**
    1. `Buffer.allocUnsafe(n)` does **not** zero memory — uninitialized bytes can leak previous secrets (JWTs, TLS fragments, passwords). Always use `Buffer.alloc(n)` unless you immediately overwrite every byte.
    2. **Slab Retention Bug:** Holding onto a tiny 10-byte slice returned by `Buffer.allocUnsafe(10)` (or `buf.subarray(0, 10)`) retains a reference to the **entire backing 8 KB slab** (or entire 100 MB parsed payload!). Fix: `Buffer.from(smallSlice)` to copy it into its own clean allocation if long-lived.

---

### A.4 Streams, `highWaterMark`, Backpressure & `pipeline()` Internals

Streams prevent OOM when moving data faster than the downstream consumer can accept it (e.g., reading a 50 GB file from disk and writing to a slow 3G HTTP client).

```text
[Readable] ──► readableState.buffer (highWaterMark: 16KB bytes / 16 objects)
     │
     │  writable.write(chunk) returns FALSE when internal buffer >= highWaterMark!
     ▼
[Writable] ──► writableState.buffer (highWaterMark: 16KB bytes / 16 objects)
     │
     └──► Once kernel socket/disk flushes buffer to 0:
          emits 'drain' event → Readable resumes!
```

#### Exact `highWaterMark` Defaults
- Byte streams (buffers/strings): **`16 KB` (`16384` bytes)** (`fs.createReadStream` defaults to **`64 KB`**).
- Object-mode streams (`objectMode: true`): **`16` objects**.
- Node 22+ increased default `highWaterMark` from 16 KB to **64 KB** for better throughput on modern NVMe/10GbE.

#### Why Manual `.pipe()` Is Dangerous vs `stream.promises.pipeline()`
```js
// BAD: If `gzip` or `res` throws or client disconnects mid-stream:
// 1. Upstream `fs.ReadStream` is NOT destroyed → FD leak until process hits EMFILE!
// 2. Unhandled 'error' event crashes the entire Node.js process.
fs.createReadStream(path).pipe(zlib.createGzip()).pipe(res);

// GOOD: pipeline() guarantees:
// - Automatic backpressure via pause/resume/drain
// - Destroys EVERY stream in the chain on ANY error or premature close
// - Propagates errors as a single rejected Promise (or callback)
// - Supports AbortSignal for request timeouts!
import { pipeline } from 'node:stream/promises';
await pipeline(
  fs.createReadStream(path),
  zlib.createGzip(),
  res,
  { signal: AbortSignal.timeout(30_000) }
);
```

#### Writing a Proper Backpressure-Aware Producer (Async Generator)
Async generators integrate seamlessly with `pipeline()` and automatically pause when downstream buffer fills:
```js
import { Readable } from 'node:stream';
async function* rowGenerator(dbCursor) {
  for await (const row of dbCursor) {
    yield JSON.stringify(row) + '\n';
  }
}
await pipeline(Readable.from(rowGenerator(cursor)), transform, writable);
```

---

### A.5 `AsyncLocalStorage` (ALS) — Request Context Propagation

Built on V8's `async_hooks` promise-context propagation (optimized in Node 16.4+/20+ via `AsyncContextFrame` in Node 22/24 to near-zero overhead). It provides Go `context.Context` / Java `ThreadLocal`-equivalent storage across async boundaries (`await`, `setTimeout`, Promises, event emitters).

- **Use cases:** Distributed trace/request IDs, authenticated `tenantId`/`userId`, per-request DB transaction handles, structured Pino log mixins.
- **Hidden Context-Loss Pitfall:** User-space **connection pools / custom work queues** (e.g., an old callback-based pool or batching DataLoader) can lose the caller's async context if a callback executes inside a pre-created resource. Fix: capture `AsyncResource.bind(cb)` when enqueuing work!
- **Performance Tip:** Keep the stored object tiny and immutable (just `{ requestId, traceId, tenantId, userId }`). Prefer `als.run(store, fn)` over `als.enterWith(store)` because `enterWith` mutates the current execution context and can accidentally leak into sibling handlers in frameworks that share a tick.

---

### A.6 `worker_threads`: `MessagePort` vs `SharedArrayBuffer` + `Atomics`

Each Worker Thread spawns an **isolated V8 Isolate + Event Loop + Heap** inside the same OS process (sharing PID and memory space).

| Communication Mechanism | Copy Semantics | Throughput | Safety / Complexity |
|---|---|---|---|
| `parentPort.postMessage(obj)` | **Structured Clone** (deep copy, supports `Date`, `Map`, `Set`, `TypedArray`, cycles; strips functions) | Slow for >10 MB payloads | Completely safe (no races) |
| **Transferables** (`postMessage(buf, [buf.buffer])`) | **Zero-copy ownership transfer** (sender's `ArrayBuffer` becomes detached, `byteLength === 0`) | Very fast (O(1) pointer handoff) | Safe (exclusive ownership) |
| **`SharedArrayBuffer` + `Atomics`** | **True shared raw bytes** across workers | Fastest (lock-free ring buffers, counters) | High complexity (data races, deadlocks, memory ordering) |

```js
// Lock-free atomic increment across Worker Threads
const sab = new SharedArrayBuffer(4); // 4 bytes = 1 Int32
const view = new Int32Array(sab);
Atomics.add(view, 0, 1);              // Sequential consistency memory barrier!
const current = Atomics.load(view, 0);

// Blocking wait/notify (ONLY allowed in Worker Threads, throws in main thread!):
// Worker: Atomics.wait(view, 0, expectedVal); // sleeps until notified
// Producer: Atomics.store(view, 0, newVal); Atomics.notify(view, 0, 1);
```
> **Note:** On the **main thread**, `Atomics.wait()` throws a `TypeError` to prevent deadlocking the event loop. Use `Atomics.waitAsync()` if the main thread needs non-blocking notification.


---

## Deep Dive Part B: Complete Production Code Blueprints

### B.1 Graceful Shutdown & HTTP Connection Draining (Zero-Downtime K8s Deploys)

Fixes the #1 cause of HTTP `502 Bad Gateway` errors during rolling deployments (Node default `keepAliveTimeout` is `5s`, shorter than AWS ALB/Nginx `60s`!).

```js
import http from 'node:http';
import { setTimeout as delay } from 'node:timers/promises';

export function attachGracefulShutdown({ app, logger, dbPool, redis, kafkaConsumer }) {
  const server = http.createServer(app);

  // CRITICAL: Must be HIGHER than load balancer idle timeout (ALB/Nginx = 60s)
  server.keepAliveTimeout = 65_000;
  server.headersTimeout = 66_000; // Must be > keepAliveTimeout

  let isShuttingDown = false;
  const activeSockets = new Set();

  server.on('connection', (socket) => {
    activeSockets.add(socket);
    socket.once('close', () => activeSockets.delete(socket));
  });

  // Expose readiness probe: K8s stops routing traffic as soon as this returns 503
  app.get('/readyz', (_req, res) => {
    if (isShuttingDown) return res.status(503).json({ status: 'draining' });
    res.status(200).json({ status: 'ready' });
  });

  async function shutdown(signal) {
    if (isShuttingDown) return;
    isShuttingDown = true;
    logger.info({ signal }, 'Shutdown initiated: marking readiness 503');

    // Hard deadline strictly below K8s terminationGracePeriodSeconds (e.g. 30s)
    const hardExit = setTimeout(() => {
      logger.error('Graceful shutdown timed out; forcing exit');
      process.exit(1);
    }, 25_000);
    hardExit.unref();

    try {
      // 1. Wait briefly for kube-proxy / ALB EndpointSlice propagation
      await delay(3_000);

      // 2. Stop accepting new TCP connections; wait for in-flight requests
      await new Promise((resolve, reject) => {
        server.close((err) => (err ? reject(err) : resolve()));
        // Close idle keep-alive sockets immediately (Node 18.2+)
        server.closeIdleConnections?.();
      });

      // 3. Drain consumers & flush DB/Redis pools
      await Promise.allSettled([
        kafkaConsumer?.disconnect(),
        dbPool?.end(),
        redis?.quit(),
      ]);

      logger.info('Graceful shutdown complete');
      process.exit(0);
    } catch (err) {
      logger.error({ err }, 'Error during graceful shutdown');
      process.exit(1);
    }
  }

  for (const sig of ['SIGTERM', 'SIGINT']) {
    process.on(sig, () => void shutdown(sig));
  }
  process.on('unhandledRejection', (reason) => {
    logger.fatal({ err: reason }, 'Unhandled Promise rejection');
    void shutdown('unhandledRejection');
  });
  process.on('uncaughtException', (err) => {
    logger.fatal({ err }, 'Uncaught exception — exiting immediately');
    process.exit(1);
  });

  return server;
}
```

---

### B.2 Distributed Atomic Token-Bucket Rate Limiter (Redis + Lua)

Why Lua? Reading tokens, refilling, decrementing, and updating TTL **inside one Redis Lua script** executes atomically on Redis's single thread — zero race conditions (`GET` then `SET` bugs) across 50 Kubernetes pods.

```js
// rateLimiter.js
const TOKEN_BUCKET_LUA = `
  local key       = KEYS[1]
  local capacity  = tonumber(ARGV[1])
  local refillPerMs = tonumber(ARGV[2])
  local nowMs     = tonumber(ARGV[3])
  local requested = tonumber(ARGV[4])

  local data = redis.call('HMGET', key, 'tokens', 'ts')
  local tokens = tonumber(data[1])
  local lastTs = tonumber(data[2])

  if tokens == nil then
    tokens = capacity
    lastTs = nowMs
  else
    local elapsed = math.max(0, nowMs - lastTs)
    tokens = math.min(capacity, tokens + elapsed * refillPerMs)
    lastTs = nowMs
  end

  local allowed = 0
  local retryAfterMs = 0
  if tokens >= requested then
    tokens = tokens - requested
    allowed = 1
  else
    retryAfterMs = math.ceil((requested - tokens) / refillPerMs)
  end

  redis.call('HMSET', key, 'tokens', tokens, 'ts', lastTs)
  local ttlMs = math.ceil((capacity / refillPerMs) * 2)
  redis.call('PEXPIRE', key, ttlMs)

  return { allowed, math.floor(tokens), retryAfterMs }
`;

export function createRateLimiter(redis, { capacity = 100, refillPerSec = 20 } = {}) {
  const refillPerMs = refillPerSec / 1000;
  // Preload script once so subsequent calls use EVALSHA (tiny bandwidth)
  redis.defineCommand('tokenBucket', { numberOfKeys: 1, lua: TOKEN_BUCKET_LUA });

  return async function rateLimitMiddleware(req, res, next) {
    const id = req.user?.id ?? req.ip;
    const key = `rl:tb:${id}`;
    try {
      const [allowed, remaining, retryAfterMs] = await redis.tokenBucket(
        key, capacity, refillPerMs, Date.now(), 1
      );
      res.setHeader('X-RateLimit-Limit', String(capacity));
      res.setHeader('X-RateLimit-Remaining', String(remaining));

      if (!allowed) {
        res.setHeader('Retry-After', String(Math.ceil(retryAfterMs / 1000)));
        return res.status(429).json({ error: 'Too Many Requests', retryAfterMs });
      }
      return next();
    } catch (err) {
      // Fail-open strategy: don't take down API if Redis blips (log & alert!)
      req.log?.warn({ err }, 'Rate limiter Redis failure — failing open');
      return next();
    }
  };
}
```

---

### B.3 Resilient Streaming ETL Pipeline with Backpressure & Batch Flushing

Streams a multi-GB compressed NDJSON file from disk → decompresses → parses JSON lines → transforms → flushes in batches of 500 to Postgres **with constant ~40 MB RAM usage** regardless of file size.

```js
import fs from 'node:fs';
import readline from 'node:readline';
import zlib from 'node:zlib';
import { Transform } from 'node:stream';
import { pipeline } from 'node:stream/promises';

export async function runStreamingEtl({ inputPath, pgPool, logger, signal }) {
  const stats = { processed: 0, skipped: 0, inserted: 0 };

  const source = fs.createReadStream(inputPath, { highWaterMark: 128 * 1024 });
  const gunzip = zlib.createGunzip();
  const lines = readline.createInterface({ input: source.pipe(gunzip), crlfDelay: Infinity });

  // Cleanly close underlying streams if AbortSignal fires
  source.on('error', (e) => gunzip.destroy(e));

  async function* parsedRecords() {
    for await (const line of lines) {
      if (!line.trim()) continue;
      try {
        const record = JSON.parse(line);
        if (!record.id || typeof record.amount !== 'number') {
          stats.skipped++;
          continue;
        }
        stats.processed++;
        yield record;
      } catch {
        stats.skipped++;
      }
    }
  }

  // Object-mode Transform that batches N rows before flushing to DB
  let batch = [];
  const BATCH_SIZE = 500;

  async function flushBatch() {
    if (batch.length === 0) return;
    const current = batch;
    batch = [];

    const values = [];
    const placeholders = current.map((r, i) => {
      const base = i * 3;
      values.push(r.id, r.amount, r.updatedAt ?? new Date().toISOString());
      return `($${base + 1}, $${base + 2}, $${base + 3})`;
    });

    await pgPool.query(
      `INSERT INTO ledger_events (id, amount, updated_at)
       VALUES ${placeholders.join(',')}
       ON CONFLICT (id) DO NOTHING`,
      values
    );
    stats.inserted += current.length;
  }

  const batchWriter = new Transform({
    objectMode: true,
    highWaterMark: 16,
    async transform(record, _enc, cb) {
      try {
        batch.push(record);
        if (batch.length >= BATCH_SIZE) await flushBatch();
        cb(); // Backpressure: next record won't arrive until DB flush completes!
      } catch (err) {
        cb(err);
      }
    },
    async flush(cb) {
      try {
        await flushBatch();
        cb();
      } catch (err) {
        cb(err);
      }
    },
  });

  await pipeline(parsedRecords(), batchWriter, { signal });
  logger.info(stats, 'Streaming ETL completed');
  return stats;
}
```

---

### B.4 `AsyncLocalStorage` + Pino Structured Request Logger

Automatically attaches `requestId`, `traceId`, `tenantId`, and `userId` to **every single log line** — even deep inside domain services and repositories — without passing `req` through 12 function arguments.

```js
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';
import pino from 'pino';

export const requestContext = new AsyncLocalStorage();

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: {
    paths: ['req.headers.authorization', 'req.headers.cookie', '*.password', '*.token'],
    censor: '[REDACTED]',
  },
  // Pino mixin runs on EVERY log call and injects ALS fields automatically!
  mixin() {
    const store = requestContext.getStore();
    if (!store) return {};
    return {
      requestId: store.requestId,
      traceId: store.traceId,
      tenantId: store.tenantId,
      userId: store.userId,
    };
  },
});

export function requestContextMiddleware(req, res, next) {
  const requestId = req.headers['x-request-id'] || randomUUID();
  const traceId = req.headers['x-trace-id'] || randomUUID();
  res.setHeader('x-request-id', requestId);

  const store = {
    requestId,
    traceId,
    tenantId: req.headers['x-tenant-id'] ?? null,
    userId: null, // populated after auth middleware verifies JWT
    startNs: process.hrtime.bigint(),
  };

  requestContext.run(store, () => {
    res.on('finish', () => {
      const durationMs = Number(process.hrtime.bigint() - store.startNs) / 1e6;
      logger.info({ method: req.method, path: req.originalUrl, status: res.statusCode, durationMs }, 'http_request');
    });
    next();
  });
}

// Anywhere deep in a service/repository — zero parameter drilling!
export function setAuthContext(userId, tenantId) {
  const store = requestContext.getStore();
  if (store) {
    store.userId = userId;
    if (tenantId) store.tenantId = tenantId;
  }
}
```

---

## Deep Dive Part C: System Design & Performance War Stories (5 Real Outages)

### C.1 Event Loop Starvation from Innocent Regex (ReDoS)
- **Symptom:** API p99 latency jumps from `40ms` to `12,000ms` randomly for ALL users; K8s liveness probe kills healthy-looking pods with zero DB spike and 100% CPU on exactly 1 core.
- **Evidence:** Clinic.js Flame / `0x` / `--prof` CPU profile shows **96% of samples** inside `Irregexp` compiling/matching `/^([a-zA-Z0-9]+)*@/`.
- **Root Cause:** Nested quantifier `(a+)*` exhibits **exponential backtracking** ($O(2^n)$) on malformed email inputs (e.g., `"aaaaaaaaaaaaaaaaaa!"`), blocking the single JS thread for 10+ seconds.
- **Exact Fix:** Replace catastrophic regex with linear-time `validator.isEmail()`, run `safe-regex2` in CI, enforce max input string length (254 chars for emails), and monitor event loop lag with `perf_hooks.monitorEventLoopDelay({ resolution: 20 })`.

### C.2 Silent Memory Leak via EventEmitter Listeners & Closures
- **Symptom:** Container RSS grows steadily at ~80 MB/hour until K8s `OOMKilled` every 14 hours.
- **Evidence:** Two V8 Heap Snapshots taken 20 minutes apart (Diff view in Chrome DevTools) show `+140,000` retained `InternalClosure` objects held by a singleton `configBus.events` array.
- **Root Cause:** A per-request handler registered `configBus.on('reload', () => res.write(...))` without removing the listener on `res.on('close')`. Each closure also retained the entire `req`/`res` socket buffers!
- **Exact Fix:** Always unregister with `configBus.off('reload', handler)` inside `res.once('close', ...)` (or use `once` with `AbortSignal`: `events.on(emitter, 'reload', { signal })`). Treat `MaxListenersExceededWarning` as a P1 bug, never silence it with `setMaxListeners(0)`.

### C.3 `dns.lookup()` Saturating the libuv Thread Pool During Traffic Spike
- **Symptom:** `fs.readFile` and `bcrypt` suddenly stall for 5+ seconds; outbound `fetch()` calls time out with `ETIMEDOUT` even though CPU is at 18% and remote hosts are healthy.
- **Evidence:** `async_hooks` / OpenTelemetry spans show DNS resolution taking `4,200ms` while waiting queued behind 4 active `getaddrinfo` calls inside libuv's default 4-thread pool.
- **Root Cause:** Node's `http.Agent` defaults to `dns.lookup()` (blocking libc call on libuv thread pool). A brief DNS hiccup occupied all 4 worker threads, starving `fs`, `zlib`, and `crypto`.
- **Exact Fix:** Set `UV_THREADPOOL_SIZE=16` in pod env, enable HTTP Keep-Alive (`new http.Agent({ keepAlive: true, maxSockets: 200 })`) so connections reuse sockets without re-resolving DNS, or use `cacheable-lookup` / `undici` Agent with connection pooling.

### C.4 Intermittent `502 Bad Gateway` Behind AWS ALB / Nginx
- **Symptom:** Low-rate (`0.1%`–`0.5%`) random `502 Bad Gateway` errors during normal traffic with **zero errors logged in Node.js**.
- **Evidence:** ALB access logs show `target_status_code: -`, `error: TargetClosedConnectionPrematurely`. Packet capture (`tcpdump`) shows Node sending TCP `FIN` 5.0 seconds after response while ALB immediately wrote a new HTTP request on the same socket.
- **Root Cause:** Race condition between load balancer idle timeout (`60s`) and Node.js default `server.keepAliveTimeout` (`5s`).
- **Exact Fix:** Set `server.keepAliveTimeout = 65_000` and `server.headersTimeout = 66_000` (always strictly greater than the upstream LB idle timeout).

### C.5 Off-Heap `RSS` Spike & OOMKill While V8 Heap Looks Flat
- **Symptom:** Prometheus reports `heapUsed` steady at `180 MB`, yet container `RSS` climbs past `2 GB` and Kubernetes kills the pod with exit code `137` (`OOMKilled`).
- **Evidence:** `process.memoryUsage()` shows `{ heapUsed: 180MB, external: 1.65GB, arrayBuffers: 1.62GB }`.
- **Root Cause:** Image-resize service buffered incoming `sharp`/multipart uploads as raw `Buffer`s in an in-memory retry queue with no concurrency cap. Off-heap C++ allocations bypass `--max-old-space-size` completely.
- **Exact Fix:** Stream uploads directly to S3/temp disk, bound `sharp` concurrency with `p-limit(2)`, set `sharp.cache(false)` to bound libvips cache, and alert on `rss / container_limit > 0.8`.


---

## Deep Dive Part D: 28 Additional Senior / Staff Interview Questions & Deep Answers

### Tricky Output-Prediction & Event Loop Puzzles

1. **Predict the exact output:**
   ```js
   console.log('1');
   setTimeout(() => console.log('2'), 0);
   setImmediate(() => console.log('3'));
   Promise.resolve().then(() => {
     console.log('4');
     process.nextTick(() => console.log('5'));
   });
   process.nextTick(() => console.log('6'));
   console.log('7');
   ```
   **Answer:** `1`, `7`, `6`, `4`, `5`, then `2`/`3` (non-deterministic at top level due to 1ms timer clamp). Why? Synchronous runs first (`1`, `7`). Next, `nextTickQueue` drains **completely** (`6`) before `microtaskQueue` (`4`). Inside the Promise microtask, `5` is queued on `nextTickQueue`, which drains **before** moving to the next libuv phase (`Timers`/`Check`)!

2. **Predict the exact output inside an I/O callback:**
   ```js
   import fs from 'node:fs';
   fs.readFile(import.meta.filename, () => {
     setTimeout(() => console.log('timeout'), 0);
     setImmediate(() => console.log('immediate'));
     Promise.resolve().then(() => console.log('promise'));
     process.nextTick(() => console.log('nextTick'));
   });
   ```
   **Answer (100% deterministic):** `nextTick` → `promise` → `immediate` → `timeout`. After the Poll callback finishes, `nextTickQueue` drains, then `microtaskQueue` drains, then the loop enters the **Check** phase (`setImmediate`) before looping back to **Timers** (`setTimeout`).

3. **What happens if you run `function loop() { process.nextTick(loop); } loop();`?**
   The process hangs forever at 100% CPU: `nextTickQueue` never empties, so Promise microtasks, timers, HTTP I/O, and even `setImmediate` **starve indefinitely**. In contrast, `setImmediate(loop)` yields after every tick and lets I/O run!

4. **What does `async function foo() { return 1; }` return compared to `async function bar() { return Promise.resolve(1); }`?**
   Both return a `Promise<number>` resolving to `1`, **but** `bar()` triggers **two extra microtask ticks** due to the ES spec's `PromiseResolveThenableJob` unwrapping! In ultra-hot paths, returning a plain value (or returning the promise directly *without* redundant `return await`) avoids extra ticks — *except* inside `try { return await fn(); } catch {}`, where `return await` is **mandatory** to catch rejections!

5. **Why does `console.log(await new Promise(r => setTimeout(() => r('ok'), 0)))` wait, while `Promise.all([p1, p2])` rejects immediately on first error?**
   `Promise.all()` is fail-fast: the first rejection rejects the aggregate promise immediately **without cancelling** the remaining promises (they keep running in the background!). Use `Promise.allSettled()` when you need every result or want to cleanly log/handle partial failures.

### Runtime, Memory & Architecture Deep Dives

6. **How does `Node.js` handle `100,000` concurrent idle WebSocket connections on a single thread?**
   Sockets are registered with OS kernel `epoll` (Linux) / `kqueue` (macOS). Idle sockets consume **zero JS CPU** — only ~2–4 KB kernel TCP buffer + ~1–3 KB JS object/TLS state (~300–500 MB total RAM). Bottleneck is typically `ulimit -n` (file descriptors) and TLS memory, not CPU.

7. **Explain the difference between `cluster` module and Kubernetes horizontal pod autoscaling (`replicas: N`).**
   `cluster` forks multiple workers sharing one port inside a single container (`round-robin` distribution by master on Linux). In Kubernetes, **1 Node process per pod** is preferred for clean cgroup memory accounting, independent readiness probes, zero master single-point-of-failure, and granular autoscaling. Use `cluster` only on bare-metal VMs or large single pods (`4+ vCPU`) when pod overhead is excessive.

8. **When would you use `child_process.spawn` vs `execFile` vs `exec` vs `fork`?**
   - `spawn`: Streams stdout/stderr (no buffer limit — safe for huge output or long-running processes).
   - `execFile`: Buffers output (default `1 MB`), **no shell spawned** (safe from command injection!).
   - `exec`: Spawns `/bin/sh -c` (**command injection risk** if user input is interpolated!).
   - `fork`: Spawns another Node.js process with a built-in IPC JSON channel.

9. **What is the difference between `AbortController` cancellation in `fetch()` vs cancelling a DB query?**
   `AbortController` stops waiting for the HTTP response and closes the socket cleanly. For Postgres (`pg`), aborting JS doesn't automatically kill the server query unless you send a separate `pg_cancel_backend(pid)` or set `SET LOCAL statement_timeout = '5s';`.

10. **How do you safely validate webhook HMAC signatures against timing attacks?**
    Always compute HMAC on the **raw request body bytes** (before `JSON.parse()`), convert both expected and received digests to `Buffer` of equal length, check `a.length === b.length`, and compare using **`crypto.timingSafeEqual(a, b)`** (never `===`, which short-circuits on the first differing byte and leaks bytes via microsecond timing side channels).

11. **Why does `JSON.parse()` of a 50 MB payload freeze Node.js, and how do you fix it?**
    `JSON.parse()` is **synchronous C++ work** on the main thread (~150–400ms for 50 MB, blocking every other user's requests). Fixes: enforce body-size limits (e.g., `1 MB` on API routes), stream with `stream-json` for large imports, or offload parsing to `worker_threads`.

12. **What is the difference between `Buffer.from(str)` and `Buffer.allocUnsafe(size)` vs `Buffer.alloc(size)`?**
    `alloc(n)` zero-fills memory (safe, slightly slower). `allocUnsafe(n)` slices uninitialized memory from the 8 KB slab (**fast but risks leaking old secrets** if not overwritten). `from(str)` allocates exact encoded bytes (uses slab pool if `< 4 KB`).

13. **Why is `global.Date.now()` unreliable for measuring request duration?**
    System wall-clock time can jump backward or forward due to **NTP sync adjustments**. Always use **`process.hrtime.bigint()`** or **`performance.now()`** (monotonic clock) for latency measurement.

14. **How do you debug a sudden CPU spike in production Node.js without restarting?**
    Attach `--inspect` only locally (security risk in prod). In prod, send `SIGUSR1` to enable inspector on localhost port-forward, or run `node --cpu-prof` / **`0x`** / **`clinic flame`** / Datadog/Pyroscope continuous profiler (which samples V8 stack traces via `perf` or V8 CPU Profiler API with `<2%` overhead).

15. **Explain `require()` (CommonJS) vs `import` (ESM) caching, circular dependencies, and top-level `await`.**
    - **CJS:** Synchronous, caches `module.exports` object in `require.cache`; circular imports see a partially populated object; **no top-level `await`**.
    - **ESM:** Static async graph resolution before execution; **live read-only bindings** (updates propagate across modules); supports **top-level `await`**.

16. **How do you design a zero-allocation / low-GC hot path in Node.js?**
    Keep object shapes monomorphic (no `delete`, fixed key order), reuse pre-allocated `Buffer` / `TypedArray` pools, avoid creating closures inside tight loops, prefer `for (let i = 0; i < len; i++)` over `.map().filter().reduce()` chaining (which allocates 3 intermediate arrays).

17. **What causes `ERR_STREAM_PREMATURE_CLOSE` and how do you handle it cleanly?**
    Occurs when a client cancels a download or closes the browser tab mid-response. With `pipeline()`, it safely destroys the upstream `fs.ReadStream`/DB cursor and throws `ERR_STREAM_PREMATURE_CLOSE` — treat it as an expected client disconnect (`debug` log), not a `500` alert.

18. **How does Node's `http.Agent` connection pooling behave, and what changed in Node 19+?**
    Before Node 19, `http.globalAgent` had `keepAlive: false` by default (opening a fresh TCP + TLS handshake per request!). **Node 19+ enabled `keepAlive: true` by default** with `timeout: 5000ms`. For high-throughput outbound APIs, configure `undici` `Agent` with explicit `connections`, `keepAliveTimeout`, and `pipelining`.

19. **Explain `weakMap` / `WeakRef` / `FinalizationRegistry` use cases in Node.js.**
    `WeakMap` keys are weakly held objects — perfect for attaching private metadata to DOM/request/socket objects without causing memory leaks when the object is garbage-collected. `WeakRef` and `FinalizationRegistry` are rarely needed; **never** rely on `FinalizationRegistry` for deterministic resource cleanup (DB connections/file descriptors) because GC timing is non-deterministic.

20. **How do you prevent **prototype pollution** in Node.js APIs?**
    Never recursively merge untrusted JSON directly into plain objects (`lodash.merge` old versions). Block `__proto__`, `constructor`, and `prototype` keys; validate payloads strictly with **Zod / Ajv** (`additionalProperties: false`); use `Object.create(null)` or **`Map`** for dynamic user-keyed dictionaries.

21. **How does `structuredClone()` differ from `JSON.parse(JSON.stringify(x))`?**
    `structuredClone()` handles circular references, `Date`, `RegExp`, `Map`, `Set`, `BigInt`, `ArrayBuffer`, `TypedArray`, and `Error` objects natively (whereas JSON turns `Date` into string, drops `undefined`/`NaN`/`Infinity`, and throws on cycles/`BigInt`). Neither clones functions.

22. **What is the difference between `readable` event (paused mode) vs `data` event (flowing mode) vs `for await (const chunk of stream)`?**
    `data` pushes chunks as fast as they arrive (must manually call `pause()`/`resume()`). `readable` lets you pull exact byte counts with `stream.read(n)`. **`for await...of`** (async iteration) is the cleanest modern API — automatically applies backpressure and destroys the stream on `break`/`throw`.

23. **How do you implement distributed graceful leader election for a Node.js cron job running on 5 K8s pods?**
    Use a Redis lock (`SET job:lock <podId> NX PX 60000`) with Lua safe release, **or** better yet: use a Kubernetes **`CronJob`** (`concurrencyPolicy: Forbid`) or Postgres advisory lock (`pg_try_advisory_lock(12345)`) so only 1 pod ever executes the tick.

24. **Why might `Promise.race([fetch(url), timeout(5000)])` leak memory or sockets?**
    When `timeout` wins the race, the losing `fetch()` **keeps running** and holding an open TCP socket (and `setTimeout` timer leaks if `fetch()` wins!). Always pass an **`AbortController.signal`** (`AbortSignal.timeout(5000)`) and call `clearTimeout` in a `finally` block.

25. **Explain `UV_THREADPOOL_SIZE` interaction with container CPU limits (`limits.cpu: 1`).**
    Setting `UV_THREADPOOL_SIZE=64` on a 1-vCPU pod won't speed up CPU-bound `crypto`/`zlib` — it just causes OS thread context-switching overhead! Tune CPU-bound work close to `availableParallelism()`, while I/O-bound `fs`/`dns.lookup` can benefit from `8–16`.

26. **How do you test concurrency bugs / race conditions in Node.js (e.g. double spend)?**
    Run `Promise.all(Array.from({ length: 20 }, () => request(app).post('/debit').send({ amount: 100 })))` against a **real Postgres Testcontainer** (never mock the DB when testing transactions/unique constraints!) and assert exactly 1 succeeds and balance never goes negative.

27. **What is **backpressure collapse** in a Node.js HTTP proxy / SSE server?**
    If a slow mobile client consumes Server-Sent Events at 10 KB/s while your server emits 1 MB/s, ignoring `res.write()` returning `false` buffers gigabytes in V8 memory until OOM. Fix: check `if (!res.write(chunk)) await once(res, 'drain');` — or drop/disconnect slow clients with a max buffer cap.

28. **How do you run CPU-heavy tasks safely in production without stalling the event loop?**
    Use a bounded Worker Thread pool (`piscina`) sized to `os.availableParallelism() - 1` with a bounded `maxQueue` (reject fast with `503` when overloaded rather than growing queue memory infinitely!).

---

## Deep Dive Part E: 2 Complete Machine-Round Coding Problems

### E.1 Concurrency-Limited Async Task Scheduler (with Retries & Cancellation)

**Problem:** Implement `runWithConcurrency(tasks, limit, opts)` where `tasks` is an array of `() => Promise<T>`. Execute at most `limit` tasks concurrently, preserve result order, support per-task retry with exponential backoff, and abort cleanly via `AbortSignal`.

```js
/**
 * Time:  O(N) scheduling overhead
 * Space: O(N) for results array + O(limit) active promises
 */
export async function runWithConcurrency(
  tasks,
  limit = 4,
  { retries = 0, baseDelayMs = 100, signal } = {}
) {
  if (limit <= 0) throw new RangeError('limit must be >= 1');
  if (tasks.length === 0) return [];

  const results = new Array(tasks.length);
  let nextIndex = 0;
  let abortedError = null;

  async function runWithRetry(fn, taskIdx) {
    let attempt = 0;
    while (true) {
      if (signal?.aborted) throw signal.reason ?? new Error('Aborted');
      try {
        return await fn();
      } catch (err) {
        if (attempt >= retries || signal?.aborted) {
          throw Object.assign(new Error(`Task ${taskIdx} failed: ${err.message}`), { cause: err });
        }
        const delayMs = baseDelayMs * 2 ** attempt + Math.random() * 25; // full jitter
        attempt++;
        await new Promise((resolve, reject) => {
          const timer = setTimeout(resolve, delayMs);
          signal?.addEventListener('abort', () => {
            clearTimeout(timer);
            reject(signal.reason ?? new Error('Aborted'));
          }, { once: true });
        });
      }
    }
  }

  async function worker() {
    while (true) {
      if (abortedError) return;
      const idx = nextIndex++;            // atomic on single JS thread!
      if (idx >= tasks.length) return;
      try {
        results[idx] = await runWithRetry(tasks[idx], idx);
      } catch (err) {
        abortedError = err;               // fail-fast stops other workers picking new tasks
        throw err;
      }
    }
  }

  const workerCount = Math.min(limit, tasks.length);
  await Promise.all(Array.from({ length: workerCount }, () => worker()));
  return results;
}
```
**Edge Cases Covered:** `tasks.length === 0`, `limit > tasks.length`, `limit <= 0`, out-of-order completion still preserves `results[idx]` order, jittered exponential backoff avoids thundering herd, `AbortSignal` clears pending retry timers (no leak).

---

### E.2 O(1) LRU Cache with Per-Entry TTL (No External Libraries)

**Problem:** Design an in-memory `TTLLRUCache(capacity, defaultTtlMs)` supporting `get(key)`, `set(key, value, ttlMs?)`, and `size` in **O(1) time**.

*Key Insight:* JavaScript's built-in **`Map`** preserves **insertion order** in O(1)! Moving a key to most-recently-used is simply `map.delete(key); map.set(key, entry);`, and evicting the least-recently-used entry is `map.keys().next().value`!

```js
/**
 * Time:  O(1) get, O(1) set (amortized)
 * Space: O(capacity)
 */
export class TTLLRUCache {
  #map = new Map();
  #capacity;
  #defaultTtlMs;

  constructor(capacity, defaultTtlMs = 60_000) {
    if (capacity <= 0) throw new RangeError('capacity must be > 0');
    this.#capacity = capacity;
    this.#defaultTtlMs = defaultTtlMs;
  }

  get(key) {
    const entry = this.#map.get(key);
    if (!entry) return undefined;

    if (Date.now() > entry.expiresAt) {
      this.#map.delete(key);              // lazy expiration
      return undefined;
    }

    // Refresh recency: delete & re-insert at tail (MRU)
    this.#map.delete(key);
    this.#map.set(key, entry);
    return entry.value;
  }

  set(key, value, ttlMs = this.#defaultTtlMs) {
    const entry = { value, expiresAt: Date.now() + ttlMs };

    if (this.#map.has(key)) {
      this.#map.delete(key);
    } else if (this.#map.size >= this.#capacity) {
      // Evict LRU entry (first key in insertion order)
      const oldestKey = this.#map.keys().next().value;
      this.#map.delete(oldestKey);
    }

    this.#map.set(key, entry);
    return this;
  }

  get size() {
    return this.#map.size;
  }
}
```
**Follow-up Optimization (Senior):** To avoid expired entries occupying capacity before reads, perform a bounded active purge (or check expired head entries) during `set()`, or maintain a separate timer wheel for proactive eviction with `.unref()`.


---

# Crack the Interview: 2025–2026 Deep Research Expansion

> **Verified for Node.js 22 LTS ("Jod") & Node.js 24 LTS ("Krypton") (2025–2026).** Everything below reflects unflagged defaults, real production migration gotchas, and the exact phrasing bar-raisers listen for in Mid, Senior, and Staff interviews.

---

## 1. 2025–2026 LTS Shifts & Migration Gotchas

### Feature Timeline & Flag Matrix (Node 20 → 22 LTS → 24 LTS)

| Capability | Node 20 LTS | Node 22 LTS ("Jod") | Node 24 LTS ("Krypton") | Production Gotcha / Migration Trap |
|---|---|---|---|---|
| **Web `fetch` / `Request` / `Response` / `FormData`** | Stable (Undici) | Stable (Undici v6) | Stable (Undici v7) | Default `fetch()` has **no per-request timeout** — always pass `AbortSignal.timeout(ms)`. Unconsumed response bodies leak sockets. |
| **Native `WebSocket` client** | Experimental | Enabled by default | Stable global | Client-only (not a server). Must attach `error` + `close` listeners; no built-in auto-reconnect or ping/pong heartbeat options like `ws`. |
| **`node:test` & `node:assert` + mocking** | Stable | Stable + coverage/watch | Mature (snapshot, mock timers) | Replaces Jest/Mocha for backend services with zero transpilation; pair with `node --test --experimental-test-coverage`. |
| **`--env-file` & `--watch`** | Added (`20.6` / `18.11`) | Stable (`--env-file-if-exists`) | Stable | **Does NOT override** existing `process.env` vars (unlike `dotenv({ override: true })`), and lacks variable expansion (`$HOST:$PORT`). |
| **Native `require(esm)`** | Unsupported (`ERR_REQUIRE_ESM`) | Unflagged in `22.12+` | Stable default | Fails with `ERR_REQUIRE_ASYNC_MODULE` if the ESM graph contains **top-level `await`**! |
| **TypeScript Type Stripping** | Unsupported | Flag in `22.6` → default in `22.18+` | Enabled by default | **Erasable syntax only** (no `enum`, `namespace`, parameter properties). Ignores `tsconfig.json`. Does **zero** type-checking (`tsc --noEmit` still required). |
| **Permission Model** | Experimental (`--experimental-permission`) | Experimental | Stable (`--permission`) | Deny-by-default once `--permission` is passed; requires explicit `--allow-fs-read`, `--allow-fs-write`, `--allow-child-process`, etc. **Not** a kernel sandbox — pair with containers/seccomp. |
| **`AsyncContextFrame`** | Old `async_hooks` promise hooks | Behind `--experimental-async-context-frame` | **Default** for `AsyncLocalStorage` | Big throughput win & fewer leaked contexts, **but** third-party APM agents hooking old internal `async_hooks` APIs must be upgraded before migrating to Node 24. |
| **Global `URLPattern` & V8 13.6** | Not global | Not global | Global `URLPattern`, `using`, `Error.isError`, `RegExp.escape`, `Float16Array` | Watch polyfills overriding globals; `using` / `Symbol.dispose` enables deterministic cleanup of DB connections, file handles, and locks. |

### 6 Migration Gotchas That Break Real Node 22 → 24 Upgrades

1. **`require(esm)` + Top-Level `await`:** Synchronous `require()` cannot suspend the JS stack. If a dependency adds a top-level `await`, every CJS caller breaks with `ERR_REQUIRE_ASYNC_MODULE`. Fix: migrate callers to dynamic `await import()` or remove top-level `await` from library entrypoints.
2. **Type Stripping ≠ `ts-node` / `tsx`:**
   - Must use explicit `.ts` extensions on relative imports (`import { x } from './x.ts'`).
   - Type-only imports **must** use `import type { Foo } from './types.ts'` or Node tries to resolve a missing runtime export.
   - Use `as const` objects instead of `enum` so code stays 100% erasable (and works cleanly with TypeScript 5.8+'s `--erasableSyntaxOnly`).
   - Opt-out flag if a legacy loader conflicts: `--no-experimental-strip-types`.
3. **Permission Model Is Defense-in-Depth, Not a Hard Sandbox:** `--permission` restricts Node's own APIs (`fs`, `child_process`, `worker_threads`, addons unless `--allow-addons`), which stops accidental or supply-chain exfiltration, **not** native C++ addon memory corruption or kernel exploits. Also check `--allow-fs-read=/app/*` vs trailing slashes.
4. **Native `fetch` Pool & Timeout Defaults:** Undici's global dispatcher reuses keep-alive sockets. If a downstream API silently drops idle connections or stalls, requests hang unless you set `signal: AbortSignal.timeout(5000)` and configure `Agent` limits (`connections`, `keepAliveTimeout`, `headersTimeout`, `bodyTimeout`).
5. **`AsyncContextFrame` vs Legacy `AsyncLocalStorage` Edge Cases:** Under the old implementation, nested callback wrappers (old Redis/MySQL/queue clients) sometimes accidentally captured or dropped context across pooled callbacks. With `AsyncContextFrame`, context is lexically bound to the async continuation frame — still verify custom connection pools using `AsyncResource.bind()` so user/tenant IDs don't leak between requests!
6. **`--env-file` Precedence & Secrets:** In Kubernetes/Docker, env vars injected by the orchestrator win over `--env-file`. Never commit `.env.prod`; use `--env-file-if-exists=.env` for local dev only.

### Native TypeScript + `node:test` Zero-Build Snippet (Node 24 LTS)

```ts
// math.ts — erasable syntax only (runs directly via `node math.test.ts`)
import type { CurrencyCode } from './types.ts';

export const Status = {
  Pending: 'PENDING',
  Settled: 'SETTLED',
} as const;

export function formatMinorUnits(amount: bigint, currency: CurrencyCode): string {
  const major = amount / 100n;
  const minor = String(amount % 100n).padStart(2, '0');
  return `${currency} ${major}.${minor}`;
}

// math.test.ts — built-in runner, zero Jest/ts-node dependency
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';
import { formatMinorUnits } from './math.ts';

describe('formatMinorUnits', () => {
  it('formats exact minor units without float precision loss', () => {
    assert.equal(formatMinorUnits(1999n, 'USD'), 'USD 19.99');
  });
});
```

---

## 2. Ten Verbatim "60-Second Answer vs 3-Minute Deep-Dive" Scripts

### Q1: "Explain the Node.js Event Loop and how it handles concurrency."
- **60-Second Answer:** "Node runs JavaScript on a single main thread inside libuv's event loop, delegating non-blocking OS I/O (epoll/kqueue/IOCP) to the kernel and blocking ops (file I/O, DNS `lookup`, zlib, crypto) to libuv's thread pool (default 4 threads). Each loop iteration cycles through timers, pending callbacks, poll, check (`setImmediate`), and close callbacks. Between every phase — and after every callback in modern Node — V8 drains `process.nextTick` first, then the Promise microtask queue. So concurrency comes from overlapping I/O waits, not running JS in parallel."
- **3-Minute Deep-Dive:** Walk through the exact 6 libuv phases, emphasizing that **poll** is where Node actually sleeps waiting for OS readiness (bounded by the nearest timer deadline). Explain the microtask starvation bug: recursive `process.nextTick` or unresolved chains of `Promise.resolve().then(...)` starve timers and I/O poll indefinitely. Contrast `setTimeout(fn, 0)` vs `setImmediate(fn)` (non-deterministic at top level due to OS timer clamping to 1ms, deterministic inside an I/O callback where `setImmediate` always fires first). Mention `UV_THREADPOOL_SIZE` (default 4, max 1024) and the classic production outage where slow `dns.lookup` or heavy `crypto.scrypt` exhausts the 4-thread pool and freezes unrelated `fs.readFile` calls. Close with Worker Threads / clustering for CPU-bound work.

### Q2: "When would you use `Worker Threads` vs `child_process` vs `Cluster`?"
- **60-Second Answer:** "`Cluster` scales the same HTTP server across CPU cores by forking processes sharing a TCP port. `child_process` (`spawn`/`execFile`) isolates untrusted code, runs non-Node binaries, or protects against native crashes. `Worker Threads` run parallel JS inside one process with lower memory overhead and support zero-copy `ArrayBuffer` transfer or `SharedArrayBuffer` + `Atomics` for CPU-bound tasks like image processing, parsing, or crypto."
- **3-Minute Deep-Dive:** Detail the failure-domain tradeoff: an uncaught exception or OOM in a Worker Thread can still compromise the parent process if unmanaged, whereas a crashed child process is cleanly isolated at the OS level. For `Worker Threads`, explain why you **must** use a bounded worker pool (e.g., `piscina`, sized to `os.availableParallelism()`) rather than spawning a thread per request — V8 isolate startup costs tens of ms and MBs of RAM. Distinguish structured cloning (copies data) vs transferable objects (`postMessage(buf, [buf.buffer])`, O(1) ownership handoff) vs `SharedArrayBuffer` (true shared memory needing `Atomics.wait`/`notify` or lock-free discipline). Note Kubernetes realities: in containers, single-process pods scaled horizontally by HPA often beat `Cluster` because readiness probes, memory limits, and graceful restarts are cleaner per container.

### Q3: "How does `AsyncLocalStorage` work in Node 24 LTS, and what are its pitfalls?"
- **60-Second Answer:** "`AsyncLocalStorage` propagates request-scoped context — like trace IDs, tenant IDs, or DB transaction handles — across async boundaries without threading parameters through every function. In Node 24 LTS, it runs on `AsyncContextFrame` by default, which is faster and safer than the older `async_hooks`-based propagation."
- **3-Minute Deep-Dive:** Explain how `storage.run(store, fn)` creates an immutable frame bound to the async call tree (promises, timers, event emitters invoked synchronously inside `fn`). Highlight the #1 production bug: **context loss across pre-existing EventEmitters or manual queues** (e.g., an in-memory batcher or custom connection pool created at module startup). When a queued callback runs outside the originating request's frame, `getStore()` returns `undefined` — or worse, the *wrong* tenant's store! Fix by wrapping callbacks with `AsyncResource.bind(cb)`. Note the second pitfall: mutating shared store objects across concurrent child promises causes race bugs — treat stores as immutable snapshots or copy-on-write.

### Q4: "How do Streams and Backpressure prevent OOM crashes in Node.js?"
- **60-Second Answer:** "Streams process data chunk-by-chunk instead of buffering whole payloads in memory. Backpressure happens when the consumer is slower than the producer: `writable.write(chunk)` returns `false` once its buffer crosses `highWaterMark`, telling the producer to pause until the `'drain'` event fires. Always use `stream.pipeline()` rather than `.pipe()` so errors and teardown propagate cleanly without leaking file descriptors or sockets."
- **3-Minute Deep-Dive:** Contrast `highWaterMark` defaults (64 KiB for `fs.createReadStream`, 16 KiB for generic streams, 16 objects for `objectMode`). Explain why `.pipe()` is a trap in production: if a transform or destination errors, `.pipe()` does **not** destroy upstream streams, leaking sockets and hanging HTTP responses. Show how `pipeline(src, transform, dst)` (from `node:stream/promises`) handles abort signals, error cleanup, and proper backpressure end-to-end. Mention `for await (const chunk of readable)` async iteration for readable code with automatic backpressure, and note Web Streams (`ReadableStream`) interop via `Readable.fromWeb` / `Readable.toWeb` when bridging `fetch()` responses to Node disk/socket streams.

### Q5: "How do you diagnose and fix a memory leak or event loop lag in production?"
- **60-Second Answer:** "For event loop lag, I measure `monitorEventLoopDelay()` (`node:perf_hooks`) for p95/p99 lag and capture CPU profiles (`.cpuprofile` via Inspector or `clinic`/pyroscope) to find synchronous hotspots like giant `JSON.parse`, catastrophic regexes, or tight loops. For memory leaks, I track `rss`, `heapUsed`, `external`, and `arrayBuffers`, then take two or three V8 heap snapshots under load and diff the retainers — filtering for objects that monotonically grow after forced GC."
- **3-Minute Deep-Dive:** Distinguish the 4 memory buckets: V8 heap (`heapUsed`), native C++ buffers (`external` / `arrayBuffers` — common with unfreed `Buffer`s or image libs), stack, and RSS fragmentation. Walk through the top 5 real Node leak patterns: (1) unbounded in-memory `Map`/LRU caches without TTL or eviction, (2) forgotten `EventEmitter` listeners (triggering `MaxListenersExceededWarning`), (3) closures retaining large request objects inside timers/callbacks, (4) unconsumed `fetch()` response bodies holding Undici sockets, (5) `setInterval` created per request without `clearInterval`. Emphasize doing heap snapshots safely on a drained/canary pod (snapshot serialization pauses the event loop and temporarily spikes RSS!).

### Q6: "Explain `require(esm)` and native TypeScript type stripping in Node 22/24."
- **60-Second Answer:** "Node 22.12+ and Node 24 LTS allow CommonJS files to synchronously `require()` ESM modules — as long as the ESM graph has no top-level `await`. Node 22.18+ and 24 LTS also strip TypeScript types by default so you can run `.ts` files directly without `ts-node` or `tsx`, provided you only use erasable syntax (no `enum`, `namespace`, or parameter properties)."
- **3-Minute Deep-Dive:** Explain why Node kept type stripping strictly *erasable*: replacing type tokens with whitespace preserves line/column numbers without source maps and adds minimal startup overhead. Clarify what still belongs in CI: `tsc --noEmit` for actual type checking, and bundlers/compilers (`tsc`, `esbuild`, `swc`) when targeting older runtimes or emitting declarations (`.d.ts`). For dual-package CJS/ESM libraries, explain `package.json` `"exports"` conditional ordering (`"types"`, `"import"`, `"require"`, `"default"`), the **dual-package hazard** (loading both CJS and ESM copies breaks `instanceof` and module-level singletons), and how `require(esm)` reduces the need to ship duplicate CJS builds at all.

### Q7: "How do you build a graceful shutdown handler for Node.js in Kubernetes?"
- **60-Second Answer:** "On `SIGTERM`, immediately mark the readiness probe as failing (`isShuttingDown = true`) so K8s stops routing new traffic, stop accepting new connections via `server.close()`, let in-flight requests drain within a bounded grace period (shorter than `terminationGracePeriodSeconds`), close DB/Redis/Kafka clients in reverse dependency order, and force-exit with a non-zero code if the hard timeout fires."
- **3-Minute Deep-Dive:** Highlight the classic K8s race condition: `SIGTERM` arrives at the pod *concurrently* with kube-proxy updating iptables endpoints, so new requests can still arrive for 1–5 seconds after `SIGTERM`. Solution: add a brief `preStop` sleep (or delay `server.close()` for 2–5s after flipping `/ready` to 503) so draining is truly zero-downtime. Also note Node HTTP keep-alive: `server.close()` waits for idle keep-alive sockets unless you call `server.closeIdleConnections()` (available in Node 18.2+/22/24) and `server.closeAllConnections()` on hard timeout. Always `.unref()` the hard-shutdown timer so it doesn't keep the event loop alive during a clean drain.

### Q8: "How do you secure a Node.js API against common production vulnerabilities?"
- **60-Second Answer:** "I defend in layers: strict schema validation (Zod/TypeBox/AJV) at every boundary, parameterized queries to block SQL/NoSQL injection, constant-time comparisons (`crypto.timingSafeEqual`) for tokens/HMACs, safe regexes or linear-time engines (`re2`) to prevent ReDoS, rate limiting and body-size limits, `helmet`/strict CORS, dependency pinning with lockfiles/audits, and in Node 24 LTS, the stable Permission Model (`--permission`) to restrict filesystem and child-process access."
- **3-Minute Deep-Dive:** Drill into **prototype pollution** (`__proto__`, `constructor.prototype` via unsafe recursive merges — mitigate with `Object.create(null)`, `Map`, or schema allowlists), **SSRF** (blocking internal RFC1918/metadata IPs like `169.254.169.254` after DNS resolution, not just string matching URLs), **JWT traps** (pinning allowed `algorithms` so `alg: none` or RS256→HS256 confusion fails), and **event-loop DoS** (`JSON.parse` size caps, bcrypt/scrypt async off-thread sizing, `keepAliveTimeout` > LB idle timeout to prevent 502s). Explain why `--permission` in Node 24 is a great supply-chain seatbelt for scripts/workers while still needing container isolation.

### Q9: "How do `keepAliveTimeout` and `headersTimeout` cause intermittent 502 Bad Gateway errors behind an ALB/Nginx?"
- **60-Second Answer:** "Node's default HTTP `keepAliveTimeout` is 5 seconds, while ALBs and Nginx often default to 60 seconds. If Node closes an idle socket at second 5 at the exact instant the load balancer forwards a new request down it, the LB gets a connection reset and returns HTTP 502 to the client. Set `server.keepAliveTimeout` slightly *higher* than the LB idle timeout (e.g., 65s) and `server.headersTimeout` slightly higher than `keepAliveTimeout` (e.g., 66s)."
- **3-Minute Deep-Dive:** Trace the exact TCP FIN/RST race: LB reuses the pooled connection just as Node sends FIN; LB's write hits a closing socket and triggers RST; non-idempotent `POST` requests aren't retried by the LB, producing mysterious 502s with zero logs on the Node app! Explain the inverse relationship with `server.headersTimeout` (if lower than `keepAliveTimeout`, Node drops headers prematurely or throws timeout errors). Mention `requestTimeout` (default 300s) for slow-loris protection and tuning `maxRequestsPerSocket` if you need periodic LB rebalancing after pod scale-up.

### Q10: "How do you prevent `Promise.all` pitfalls and implement resilient outbound HTTP calls?"
- **60-Second Answer:** "`Promise.all` fails fast on the first rejection and **does not cancel** the remaining in-flight promises, which can waste resources or leave unhandled rejections if you aren't careful. For independent fan-outs, use `Promise.allSettled` or bounded concurrency (`p-limit`). Every outbound `fetch()` call should have an `AbortSignal.timeout()`, retry with exponential backoff + jitter *only* for idempotent transient errors (429/502/503/504/network), and a circuit breaker when a dependency degrades."
- **3-Minute Deep-Dive:** Show how to wire a combined abort signal (`AbortSignal.any([reqSignal, AbortSignal.timeout(3000)])`) so client disconnects *immediately* cancel downstream calls and free Undici sockets. Warn about **retry storms**: retrying non-idempotent `POST /payments` duplicates charges unless protected by an `Idempotency-Key` header; retrying without jitter synchronizes thundering herds. Explain bulkheading (separate Undici `Agent` pools per upstream service) so one slow vendor can't consume all sockets and take down unrelated endpoints.

---

## 3. Six Interviewer Follow-Up Trap Chains

### Trap Chain 1: Event Loop & Microtasks
- **Initial Q:** "Does `setTimeout(fn, 0)` run before or after a resolved `Promise.then()`?"
- **Trap Follow-Up 1:** "Okay, `Promise.then()` runs first. What about `process.nextTick()` vs `Promise.then()` vs `queueMicrotask()`?"
- **Trap Follow-Up 2:** "If a hot API handler recursively calls `process.nextTick` to break up work, why does `/health` start timing out even though CPU isn't 100%?"
- **Winning Answer:** "`process.nextTick` drains in its own queue **before** the Promise microtask queue (`Promise.then` and `queueMicrotask` share the microtask queue in FIFO order), and both drain completely before libuv advances to the next phase. Recursive `nextTick` therefore *never* returns to the poll phase to accept `/health` or timer callbacks — you broke the event loop into an infinite microtask stall. To yield cooperatively so I/O and health checks run, use `setImmediate()`."

### Trap Chain 2: Cluster vs Libuv Thread Pool vs Worker Threads
- **Initial Q:** "Our Node API handles 500 req/s fine, except file compression + bcrypt logins slow down *every* endpoint, even simple JSON health checks. Why?"
- **Trap Follow-Up 1:** "Wait — bcrypt and zlib run async in libuv, not on the main thread! Why would they slow down an unrelated `fs.readFile`?"
- **Trap Follow-Up 2:** "So we just bump `UV_THREADPOOL_SIZE` to 128 and problem solved, right?"
- **Winning Answer:** "All three share libuv's default 4-thread pool (`UV_THREADPOOL_SIZE=4`). Four slow bcrypt/zlib jobs saturate the pool, queuing every `fs.readFile` and `dns.lookup`. Bumping it to 128 on a 4-vCPU pod just causes massive OS context-switching, CPU contention, and tail-latency spikes because libuv threads aren't free parallelism. Match pool size roughly to available cores (or slightly higher if mostly blocking disk), isolate CPU-heavy crypto/compression into a bounded `Worker` pool or separate service, and check container CPU quota throttling."

### Trap Chain 3: `AsyncLocalStorage` & Context Leaks
- **Initial Q:** "In Node 24, `AsyncLocalStorage` uses `AsyncContextFrame` so it can never leak user IDs across requests, right?"
- **Trap Follow-Up 1:** "Wait — what if two requests push callbacks into a singleton in-memory queue or custom DB pool?"
- **Trap Follow-Up 2:** "And what if a handler mutates `store.userId = ...` inside a forked `Promise.all`?"
- **Winning Answer:** "`AsyncContextFrame` fixes internal propagation overhead and edge cases, **not** user-space sharing bugs. If you push a bare callback into a singleton queue processed by an emitter created at startup, the callback loses its originating frame unless captured with `AsyncResource.bind()`. And because `store` is passed by JS object reference, mutating it inside concurrent branches corrupts sibling branches. Keep the store immutable and pass a new object into nested `als.run()` calls."

### Trap Chain 4: `fetch()` Memory Leaks & Timeouts
- **Initial Q:** "We replaced `axios` with native `fetch()` in Node 22/24 and suddenly our pods leak sockets and hang under upstream slowness."
- **Trap Follow-Up 1:** "We wrapped `fetch` in `Promise.race([fetch(url), timeoutPromise])`. Doesn't that fix hanging?"
- **Trap Follow-Up 2:** "What if the status is `404` or `500` and we throw without reading `res.text()` or `res.json()`?"
- **Winning Answer:** "`Promise.race` only rejects the caller's promise — it **does not cancel** the underlying HTTP request, so the socket stays busy. Always pass `signal: AbortSignal.timeout(ms)`. Second, if you check `if (!res.ok) throw ...` without draining or cancelling `res.body`, Undici holds the connection waiting for the unread body to finish. Always call `await res.body?.cancel()` (or consume it) on non-OK paths."

### Trap Chain 5: Node.js Streams Error Handling
- **Initial Q:** "We pipe a huge S3 download through gzip directly to the HTTP response with `src.pipe(gzip).pipe(res)`. Is this memory-safe?"
- **Trap Follow-Up 1:** "It's memory-safe on the happy path — what happens when the user closes their browser tab mid-download?"
- **Trap Follow-Up 2:** "What if S3 throws a socket error halfway through?"
- **Winning Answer:** "Classic `.pipe()` trap: neither client abort nor mid-stream S3 error tears down the other streams in the chain. `gzip` and `src` leak memory and file descriptors/sockets until the container hits `EMFILE` or OOM. Use `pipeline(src, gzip, res)` from `node:stream/promises` with an `AbortController` tied to `req`/`res` close so every stream in the chain is destroyed deterministically on error or abort."

### Trap Chain 6: Native TypeScript Type Stripping
- **Initial Q:** "Can we delete `tsc` and `tsx` in Node 24 LTS and just run `node src/server.ts` in production?"
- **Trap Follow-Up 1:** "What happens the first time someone writes `enum Role { Admin, User }` or `constructor(public id: string)`?"
- **Trap Follow-Up 2:** "And how do you catch a type bug where a function receives `string` instead of `number`?"
- **Winning Answer:** "Node 24 only performs **erasable type stripping** — it removes annotations without transforming code. `enum`, `namespace`, and parameter properties crash at runtime unless you pass `--experimental-transform-types` or ban them via `erasableSyntaxOnly: true`. Also, Node ignores `tsconfig.json` and runs **zero** type-checking — so you still keep `tsc --noEmit` in CI and use explicit `.ts` import extensions and `import type`. For apps with simple erasable TS, running `node src/server.ts` is fine; for libraries publishing `.d.ts` or legacy TS features, keep a build step."

---

## 4. Leveling / Bar-Raiser Rubric (Mid vs Senior vs Staff)

| Dimension | Mid-Level (L4) | Senior (L5) — Strong Hire | Staff / Principal (L6) — Strong Hire | Reject / Red Flag |
|---|---|---|---|---|
| **Event Loop & Runtime** | Explains async I/O vs blocking code; knows `async/await` is non-blocking. | Maps libuv phases, microtask vs macrotask starvation, `UV_THREADPOOL_SIZE`, and Worker Thread tradeoffs. | Predicts tail-latency interactions between GC pauses, event-loop lag, thread pool saturation, and container CPU quotas (CFS throttling). | Thinks "Node spawns a thread per HTTP request" or "`Promise.all` runs JS in parallel across CPU cores." |
| **Memory & Reliability** | Uses `try/catch`, basic timeouts, and `process.on('uncaughtException')`. | Diagnoses leaks via heap snapshot diffs; uses `pipeline()`, `AbortSignal.timeout`, graceful K8s shutdown, and `keepAliveTimeout` tuning. | Designs systemic backpressure, load shedding (fail fast when event loop lag > threshold), bulkheaded connection pools, and SLO-driven alerting. | Swallows `uncaughtException` and keeps serving traffic from corrupted state; uses unbounded in-memory caches. |
| **Modern Node (22/24 LTS)** | Uses `fetch`, `node:test`, and ESM imports comfortably. | Explains `require(esm)` limits, type stripping vs `tsc`, `AsyncContextFrame`, and Permission Model scope/limits. | Drives org-wide zero-downtime Node LTS upgrade plans, dual-package hazard elimination, and supply-chain hardening baselines. | Claims Node 24's type stripping replaces `tsc` type-checking or `--permission` makes untrusted arbitrary code 100% kernel-safe. |
| **Security & Correctness** | Validates inputs and uses parameterized SQL. | Defends against ReDoS, SSRF, prototype pollution, JWT `alg` confusion, and `timingSafeEqual` pitfalls. | Builds reusable secure-by-default service templates, threat-models trust boundaries, and automates dependency/runtime guardrails. | Concatenates SQL strings, trusts raw `JSON.parse` size/depth, or retries non-idempotent `POST` payments automatically. |
| **Communication & Tradeoffs** | Answers accurately when guided. | Gives crisp 60s summary first, then offers concrete metrics, failure modes, and alternatives unprompted. | Quantifies blast radius, migration cost, operational burden, and "what I would NOT build" in ambiguous distributed problems. | Hand-waves with buzzwords ("just use Kafka/microservices") without naming failure modes or tradeoffs. |

---

## 5. Night-Before-Interview Rapid-Fire Flashcards (20 Crisp Q→A)

1. **Q:** Node.js 24 LTS codename? → **A:** **"Krypton"** (Node 22 LTS is "Jod").
2. **Q:** Default `UV_THREADPOOL_SIZE` and what shares it? → **A:** **4**; shared by `fs` (non-sync), `dns.lookup`, `zlib`, `crypto` (`pbkdf2`/`scrypt`/`randomBytes` async).
3. **Q:** `process.nextTick` vs `Promise.then` vs `setImmediate`? → **A:** `nextTick` → Promise microtasks (`then`/`queueMicrotask`) → next libuv phase (`setImmediate` in Check phase).
4. **Q:** Why can `setTimeout(fn, 0)` fire after `setImmediate(fn)`? → **A:** Inside an I/O callback (Poll phase), the next phase is always **Check** (`setImmediate`) before Timers.
5. **Q:** What happens when `require(esm)` hits top-level `await`? → **A:** Throws **`ERR_REQUIRE_ASYNC_MODULE`** (CJS `require` is synchronous).
6. **Q:** Does Node 24 type stripping run `enum`s or type-check? → **A:** **No** to both — erasable syntax only, ignores `tsconfig.json`, still run `tsc --noEmit`.
7. **Q:** What backs `AsyncLocalStorage` by default in Node 24? → **A:** **`AsyncContextFrame`** (faster and cleaner context isolation).
8. **Q:** How do you cancel a timed-out `fetch()` cleanly? → **A:** `fetch(url, { signal: AbortSignal.timeout(ms) })` — never `Promise.race` alone.
9. **Q:** Why drain or cancel `res.body` on a `404`/`500` `fetch()`? → **A:** Unconsumed bodies keep Undici sockets occupied and leak connections.
10. **Q:** Why use `stream.pipeline()` instead of `.pipe()`? → **A:** `.pipe()` does not propagate errors or destroy upstream streams, leaking FDs/sockets.
11. **Q:** Fix for intermittent 502s behind ALB/Nginx? → **A:** Set `server.keepAliveTimeout` **>** LB idle timeout (e.g., 65s) and `server.headersTimeout` **>** `keepAliveTimeout` (e.g., 66s).
12. **Q:** What does `--env-file` NOT do? → **A:** It does **not** override existing `process.env` vars and does not do `$VAR` expansion.
13. **Q:** Is Node 24's `--permission` flag a kernel sandbox? → **A:** **No** — it is process-level defense-in-depth; pair with containers/seccomp.
14. **Q:** Best way to measure event loop lag in Node? → **A:** `monitorEventLoopDelay()` from `node:perf_hooks` (track p95/p99/max).
15. **Q:** What does `unref()` do on a `setTimeout` / `setInterval`? → **A:** Prevents the timer from keeping the event loop alive when no other work remains.
16. **Q:** Why avoid `server.close()` alone during K8s `SIGTERM`? → **A:** Idle keep-alive sockets keep the server open; call `closeIdleConnections()` and enforce a bounded shutdown timeout.
17. **Q:** `Promise.all` vs `Promise.allSettled`? → **A:** `all` rejects fast (without cancelling siblings); `allSettled` waits for every outcome (`fulfilled`/`rejected`).
18. **Q:** Fastest zero-copy handoff to a `Worker` thread? → **A:** Transferable `ArrayBuffer` (`postMessage(buf, [buf.buffer])`) or `SharedArrayBuffer` + `Atomics`.
19. **Q:** Safe comparison for HMACs / API tokens? → **A:** **`crypto.timingSafeEqual(a, b)`** (after checking equal byte length) to stop timing side-channels.
20. **Q:** Built-in zero-dependency test runner command in Node 22/24? → **A:** `node --test` (with `node:test` and `node:assert/strict`).


---

## 6. Production Playbooks, Copy-Paste Patterns & Debugging Checklists

### 6.1 Graceful Shutdown & ALB Keep-Alive Alignment (Node.js 22/24 LTS)

```ts
import http from 'node:http';
import { setTimeout as delay } from 'node:timers/promises';

let isShuttingDown = false;

const server = http.createServer((req, res) => {
  if (req.url === '/ready') {
    res.writeHead(isShuttingDown ? 503 : 200, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ ready: !isShuttingDown }));
    return;
  }
  if (req.url === '/health') {
    res.writeHead(200, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ status: 'ok' }));
    return;
  }
  res.writeHead(200, { 'content-type': 'text/plain' });
  res.end('ok');
});

// Prevent intermittent 502 Bad Gateway behind AWS ALB / Nginx (default LB idle = 60s)
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000; // MUST exceed keepAliveTimeout
server.requestTimeout = 30_000; // Slow-loris defense

async function shutdown(signal: string): Promise<void> {
  if (isShuttingDown) return;
  isShuttingDown = true;
  console.log(`[shutdown] received ${signal}, failing /ready`);

  // Hard cap shorter than Kubernetes terminationGracePeriodSeconds (e.g. 30s)
  const hardExit = setTimeout(() => {
    console.error('[shutdown] timeout reached, forcing exit');
    server.closeAllConnections();
    process.exit(1);
  }, 20_000);
  hardExit.unref();

  // Wait briefly for kube-proxy / LB endpoint deregistration
  await delay(3_000);

  await new Promise<void>((resolve) => {
    server.close(() => resolve());
    server.closeIdleConnections();
  });

  // Close DB / Redis / Kafka pools in reverse dependency order here:
  // await Promise.allSettled([kafkaProducer.disconnect(), redis.quit(), pool.end()]);
  console.log('[shutdown] clean exit');
  process.exit(0);
}

process.on('SIGTERM', () => void shutdown('SIGTERM'));
process.on('SIGINT', () => void shutdown('SIGINT'));

server.listen(Number(process.env.PORT ?? 3000));
```

### 6.2 Safe Outbound `fetch()` Wrapper (Timeout + Body Drain + Bounded Retry)

```ts
import { setTimeout as delay } from 'node:timers/promises';

const RETRYABLE_STATUSES = new Set([429, 502, 503, 504]);

interface FetchOptions {
  timeoutMs?: number;
  maxRetries?: number;
  idempotent?: boolean;
  callerSignal?: AbortSignal;
  headers?: Record<string, string>;
}

export async function safeFetch(url: string, init: RequestInit = {}, opts: FetchOptions = {}): Promise<Response> {
  const {
    timeoutMs = 3_000,
    maxRetries = 2,
    idempotent = (init.method ?? 'GET').toUpperCase() === 'GET',
    callerSignal,
  } = opts;

  const attempts = idempotent ? maxRetries + 1 : 1;

  for (let attempt = 1; attempt <= attempts; attempt++) {
    const signals = [AbortSignal.timeout(timeoutMs)];
    if (callerSignal) signals.push(callerSignal);
    const signal = AbortSignal.any(signals);

    try {
      const res = await fetch(url, { ...init, signal });

      if (res.ok) return res;

      if (!RETRYABLE_STATUSES.has(res.status) || attempt === attempts) {
        return res; // caller MUST read or cancel res.body
      }

      // CRITICAL: release socket before retrying
      await res.body?.cancel();
    } catch (err) {
      if (attempt === attempts || callerSignal?.aborted) {
        throw err;
      }
    }

    // Exponential backoff with full jitter to avoid thundering herds
    const baseMs = Math.min(200 * 2 ** (attempt - 1), 2_000);
    await delay(Math.floor(Math.random() * baseMs));
  }

  throw new Error('unreachable');
}
```

### 6.3 `AsyncLocalStorage` + `AsyncContextFrame` Safe Request Context (Node 24 LTS)

```ts
import { AsyncLocalStorage, AsyncResource } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';

export interface RequestContext {
  readonly requestId: string;
  readonly tenantId: string;
  readonly userId?: string;
}

const requestAls = new AsyncLocalStorage<RequestContext>();

export function runWithContext<T>(
  ctx: Pick<RequestContext, 'tenantId' | 'userId'>,
  fn: () => T,
): T {
  const frozen: RequestContext = Object.freeze({
    requestId: randomUUID(),
    tenantId: ctx.tenantId,
    userId: ctx.userId,
  });
  return requestAls.run(frozen, fn);
}

export function getContext(): RequestContext | undefined {
  return requestAls.getStore();
}

/**
 * Use when passing a callback to a pre-existing singleton queue / EventEmitter / pool
 * so the originating request's AsyncContextFrame is preserved across the handoff.
 */
export function bindCallback<Args extends unknown[], R>(fn: (...args: Args) => R): (...args: Args) => R {
  return AsyncResource.bind(fn);
}
```

### 6.4 Backpressure-Safe Streaming Pipeline with Abort Handling

```ts
import { createReadStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';
import { createGzip } from 'node:zlib';
import type { IncomingMessage, ServerResponse } from 'node:http';

export async function streamGzippedFile(
  filePath: string,
  req: IncomingMessage,
  res: ServerResponse,
): Promise<void> {
  const ac = new AbortController();
  const onClose = () => {
    if (!res.writableEnded) ac.abort();
  };
  res.once('close', onClose);

  res.writeHead(200, {
    'content-type': 'application/octet-stream',
    'content-encoding': 'gzip',
  });

  try {
    await pipeline(
      createReadStream(filePath, { highWaterMark: 64 * 1024 }),
      createGzip({ level: 6 }),
      res,
      { signal: ac.signal },
    );
  } catch (err: unknown) {
    // Client closed tab mid-download — expected abort, not a 500 crash
    if ((err as NodeJS.ErrnoException)?.name !== 'AbortError') {
      throw err;
    }
  } finally {
    res.off('close', onClose);
  }
}
```

### 6.5 Event Loop Lag Monitor & Production Load Shedding

```ts
import { monitorEventLoopDelay } from 'node:perf_hooks';

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

export function getEventLoopStats() {
  return {
    meanMs: +(histogram.mean / 1e6).toFixed(2),
    p50Ms: +(histogram.percentile(50) / 1e6).toFixed(2),
    p95Ms: +(histogram.percentile(95) / 1e6).toFixed(2),
    p99Ms: +(histogram.percentile(99) / 1e6).toFixed(2),
    maxMs: +(histogram.max / 1e6).toFixed(2),
  };
}

export function shouldShedLoad(maxP99Ms = 200): boolean {
  return histogram.percentile(99) / 1e6 > maxP99Ms;
}
```

### 6.6 Node 24 LTS Permission Model & Container Hardening Commands

```bash
# Run a worker script with least-privilege filesystem & zero shell/env access:
node --permission \
  --allow-fs-read=/app/config \
  --allow-fs-read=/app/dist \
  --allow-fs-write=/tmp/job-output \
  dist/worker.js

# Run native TypeScript directly with zero build step (erasable syntax only):
node --env-file-if-exists=.env --watch src/server.ts

# Built-in test runner with coverage & JUnit/spec output:
node --test --experimental-test-coverage --test-reporter=spec src/**/*.test.ts

# Inspect ESM/CJS dual-package hazards or module resolution issues:
node --trace-warnings --throw-deprecation src/server.ts

# Generate heap snapshot or CPU profile safely during diagnosis:
node --heapsnapshot-signal=SIGUSR2 --cpu-prof-dir=/tmp/profiles src/server.ts
```

### 6.7 Incident Triage Decision Tree (Interview Whiteboard Reference)

| Symptom in Production | First 3 Metrics / Signals to Check | Most Likely Root Cause | Immediate Mitigation & Permanent Fix |
|---|---|---|---|
| **p99 latency spikes, CPU < 40%** | `monitorEventLoopDelay()`, `UV_THREADPOOL_SIZE` queue, outbound `fetch` timeouts | `dns.lookup` / `fs` / `crypto` exhausting 4-thread libuv pool, or synchronous `JSON.parse`/ReDoS | Check slow deps; move CPU work to bounded `Worker` pool; replace catastrophic regexes with `re2` |
| **Intermittent 502s behind ALB/Nginx** | Zero app error logs, LB target reset count, `server.keepAliveTimeout` | Node's default 5s `keepAliveTimeout` < LB's 60s idle timeout | Set `keepAliveTimeout = 65_000`, `headersTimeout = 66_000` |
| **Slow RSS climb → OOMKilled** | `heapUsed` vs `external` vs `arrayBuffers`; 3-snapshot heap diff | Unbounded `Map`/cache, unclosed `EventEmitter` listeners, unconsumed `fetch` bodies | Add bounded LRU + TTL; `pipeline()` for streams; `res.body?.cancel()` on non-OK `fetch` |
| **Sudden crash after Node 22→24 upgrade** | Error code `ERR_REQUIRE_ASYNC_MODULE` or TS syntax error | Dependency added top-level `await` inside CJS `require(esm)`, or non-erasable TS `enum` | Switch caller to `await import()`; replace `enum` with `as const` |
| **Wrong tenant data under load** | `AsyncLocalStorage.getStore()` across pooled/emitter callbacks | Shared mutable store object or callback pushed into singleton emitter without `AsyncResource.bind` | Freeze context objects; wrap queued callbacks with `AsyncResource.bind()` |
| **All endpoints hang on deploy** | K8s `terminationGracePeriodSeconds`, active socket count | `server.close()` waits on idle keep-alive sockets or kube-proxy hasn't drained yet | Flip `/ready` to 503, sleep 3s, call `server.closeIdleConnections()`, enforce hard exit timer |

### 6.8 Common System Design Numbers to Drop in Node.js Interviews

| Resource / Operation | Ballpark Latency / Footprint | Why It Matters in Interviews |
|---|---|---|
| V8 single-process max heap (default) | ~2–4 GB (tunable via `--max-old-space-size`) | Plan horizontal pod scaling instead of giant single-process heaps |
| Libuv default thread pool | `4` threads (`UV_THREADPOOL_SIZE`, max 1024) | Shared bottleneck across `fs`, `dns.lookup`, `zlib`, async `crypto` |
| Idle Node HTTP `keepAliveTimeout` | `5,000 ms` (Node default) | Shorter than AWS ALB / Nginx 60s default → intermittent 502s |
| Stream `highWaterMark` default | `64 KiB` (`fs`), `16 KiB` (generic), `16` (objectMode) | Controls memory budget per active concurrent stream |
| Worker Thread spawn overhead | ~15–50 ms + tens of MB RSS (new V8 isolate) | Always pool workers (`piscina`); never spawn per HTTP request |
| `node:crypto` `timingSafeEqual` | O(n) constant-time in byte length | Required for HMAC/webhook/token comparisons to prevent timing leaks |
| Typical K8s container shutdown budget | `30 s` default grace period | Hard-exit Node at ~20–25 s after flushing pools cleanly |

### 6.9 Quick Pre-Interview Self-Check (Before Any Node.js Round)

- [ ] Can I draw the 6 libuv phases and place `process.nextTick`, Promise microtasks, `setTimeout(0)`, and `setImmediate` accurately?
- [ ] Can I explain why Node 24 LTS defaults `AsyncLocalStorage` to `AsyncContextFrame` AND still point out user-space context leaks?
- [ ] Do I know the exact limits of `require(esm)` (no top-level `await`) and native TypeScript type stripping (erasable syntax only, no type-checking)?
- [ ] Can I write a leak-free `fetch()` with `AbortSignal.timeout` + `res.body?.cancel()` and a `stream.pipeline()` handler from memory?
- [ ] Can I explain the ALB 502 `keepAliveTimeout` race and Kubernetes graceful `SIGTERM` drain sequence in under 60 seconds?
