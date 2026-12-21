# 20. Frontend & JavaScript Machine Coding + Polyfills Bank

> Production-grade, interview-ready solutions covering **JavaScript Async & Concurrency**, **Core Utilities & Polyfills**, **DOM & Browser APIs**, and **React UI Machine Coding**. Every implementation is complete, runnable, and annotated with complexity, edge cases, and interview gotchas.

---

## How to Ace Machine Coding Rounds

### 1. Time Allocation Blueprint (60-Minute Round)

| Phase | Time | Focus | Output |
| :--- | :--- | :--- | :--- |
| **Clarify & Scope** | 0–5 min | Requirements, edge cases, API contract, non-goals | Written contract & MVP checklist |
| **Data & State Design** | 5–12 min | State shape, normalization, component boundaries | Minimal state schema + flow diagram |
| **Core Implementation** | 12–40 min | Working end-to-end happy path first, then features | Clean, modular, runnable code |
| **Edge Cases & Polish** | 40–52 min | Race conditions, errors, loading/empty states, a11y | Hardened UX & keyboard support |
| **Verify & Explain** | 52–60 min | Walkthrough, tests/manual check, trade-offs, scale | Confident defense of decisions |

### 2. Requirement Clarification Checklist
- **Polyfills / JS:** Exact spec compliance vs. pragmatic subset? Sync vs. microtask timing? Error types (`TypeError`, `AggregateError`)? Circular references? `null`/`undefined`/`NaN`/`-0`?
- **UI Components:** Data volume (100 vs. 100,000 rows)? Controlled vs. uncontrolled API? Async server-side vs. client-side filtering? Mobile responsiveness? Dark mode / theming? Persistence (`localStorage` vs. API)?
- **Non-Functional:** Accessibility (WCAG AA, ARIA, keyboard nav), bundle size, browser support, error boundaries.

### 3. State Modeling Rules
1. **Normalize nested data** (comments, file trees, kanban boards) into `{ byId: Record<Id, Entity>, rootIds: Id[] }` for $O(1)$ updates instead of deep recursive cloning.
2. **Derive everything computable** (filtered rows, sorted lists, selection counts, total price) via `useMemo` rather than duplicating in `useState`.
3. **Separate server state, UI state, and form state** — never mix async cache data with ephemeral modal/hover flags.
4. **Always pair async requests with cancellation or sequence IDs** to eliminate stale-response race conditions.

### 4. Accessibility (A11y) & Performance Checklist
- Semantic HTML (`<button>`, `<table>`, `<ul>`, `<nav>`) before `<div>` with `onClick`.
- Keyboard parity: `ArrowUp`/`ArrowDown`, `Enter`, `Escape`, `Home`/`End`, `Tab` focus traps for modals.
- ARIA roles & attributes: `role="combobox"`, `aria-expanded`, `aria-activedescendant`, `role="status"` / `aria-live="polite"` for toasts, `aria-sort` for sortable headers.
- Performance: `useCallback` / `React.memo` only on hot list items; windowing for >200 rows; CSS `transform` over `top`/`left` for animations; debounce input handlers.

### 5. Evaluation Rubric (What Interviewers Score)

| Dimension | Weight | Strong Signal | Red Flag |
| :--- | :--- | :--- | :--- |
| **Correctness & Completeness** | 30% | Works end-to-end on happy + edge cases | Stubs, crashes on empty input |
| **Code Structure & Readability** | 25% | Small cohesive functions, clear naming, clean types | 400-line monolithic component |
| **State & Architecture** | 20% | Normalized state, zero stale closures, clean separation | Duplicated state, prop-drilling soup |
| **Edge Cases & Async Safety** | 15% | Cancellation, error states, circular refs, `NaN` | Race conditions, swallowed errors |
| **A11y & Polish** | 10% | Keyboard nav, ARIA attributes, clean empty/loading UI | `div` buttons, no focus handling |

---

## Table of Contents

- [Part 1: JavaScript Async & Concurrency Coding Problems (8 Solutions)](#part-1-javascript-async--concurrency-coding-problems)
  - [1.1 `MyPromise` (Promises/A+ Implementation)](#11-mypromise-promisesa-implementation)
  - [1.2 `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`](#12-promiseall-promiseallsettled-promiserace-promiseany)
  - [1.3 Async Task Runner / Concurrency Limiter (`asyncPool` & `mapLimit`)](#13-async-task-runner--concurrency-limiter)
  - [1.4 Retry with Exponential Backoff, Jitter & `AbortSignal`](#14-retry-with-exponential-backoff-jitter--abortsignal)
  - [1.5 `promisify` & `composeAsync` (Koa Onion Middleware)](#15-promisify--composeasync-koa-onion-middleware)
  - [1.6 Request Deduplication & Stale-While-Revalidate Cache](#16-request-deduplication--stale-while-revalidate-cache)
  - [1.7 Rate Limiter (Token Bucket + Sliding Window Log)](#17-rate-limiter-token-bucket--sliding-window-log)
  - [1.8 Task Scheduler with Dependencies (DAG Execution)](#18-task-scheduler-with-dependencies-dag-execution)
- [Part 2: JavaScript Core Utilities & Data Structures (10 Solutions)](#part-2-javascript-core-utilities--data-structures)
  - [2.1 `debounce` & `throttle`](#21-debounce--throttle)
  - [2.2 `deepClone`](#22-deepclone)
  - [2.3 `deepEqual`](#23-deepequal)
  - [2.4 `flatten`, `flattenObject` & `unflattenObject`](#24-flatten-flattenobject--unflattenobject)
  - [2.5 `curry` (with Placeholder) & `pipe` / `compose`](#25-curry-with-placeholder--pipe--compose)
  - [2.6 `memoize` (Multi-Arg, TTL, Custom Resolver)](#26-memoize-multi-arg-ttl-custom-resolver)
  - [2.7 `EventEmitter` & Pub/Sub](#27-eventemitter--pubsub)
  - [2.8 `get` & `set` (Dot/Bracket Path Safely)](#28-get--set-dotbracket-path-safely)
  - [2.9 Custom `JSON.stringify`](#29-custom-jsonstringify)
  - [2.10 Reactive Mini-Store (`createStore` with Selectors)](#210-reactive-mini-store-createstore-with-selectors)
- [Part 3: DOM & Browser Coding Problems (5 Solutions)](#part-3-dom--browser-coding-problems)
  - [3.1 Custom `getElementsByClassName` & `querySelectorAll`](#31-custom-getelementsbyclassname--queryselectorall)
  - [3.2 Virtual DOM `createElement`, `render`, `diff` & DOM Serialization](#32-virtual-dom-createelement-render-diff--dom-serialization)
  - [3.3 `findCorrespondingNode` in Two Identical DOM Trees](#33-findcorrespondingnode-in-two-identical-dom-trees)
  - [3.4 Scroll-Spy & `IntersectionObserver` Lazy Image Loader](#34-scroll-spy--intersectionobserver-lazy-image-loader)
  - [3.5 Mini Client-Side SPA Router (`history.pushState` + Params)](#35-mini-client-side-spa-router-historypushstate--params)
- [Part 4: React / Frontend UI Machine Coding Problems (7 Blueprints)](#part-4-react--frontend-ui-machine-coding-problems)
  - [4.1 Debounced Async Autocomplete / Typeahead](#41-debounced-async-autocomplete--typeahead)
  - [4.2 Virtual List (Fixed & Variable Height Windowing)](#42-virtual-list-fixed--variable-height-windowing)
  - [4.3 Nested Comments Thread (Normalized State)](#43-nested-comments-thread-normalized-state)
  - [4.4 Multi-Select Data Table](#44-multi-select-data-table)
  - [4.5 File Explorer Tree](#45-file-explorer-tree)
  - [4.6 Toast Notification System](#46-toast-notification-system)
  - [4.7 Kanban Board (DnD + Keyboard Fallback)](#47-kanban-board-dnd--keyboard-fallback)
- [Part 5: Quick Revision Matrix & Common Rejection Mistakes](#part-5-quick-revision-matrix--common-rejection-mistakes)

---

## Part 1: JavaScript Async & Concurrency Coding Problems

### 1.1 `MyPromise` (Promises/A+ Implementation)

Implements `pending`/`fulfilled`/`rejected` state machine, microtask scheduling via `queueMicrotask`, `then` chaining, `catch`, `finally`, and the Promises/A+ resolution procedure (`[[Resolve]](promise, x)`) including thenable unwrapping and self-cycle detection.

```js
const STATE = {
  PENDING: 'pending',
  FULFILLED: 'fulfilled',
  REJECTED: 'rejected',
};

function resolvePromise(promise2, x, resolve, reject) {
  if (promise2 === x) {
    return reject(new TypeError('Chaining cycle detected for promise'));
  }

  if (x !== null && (typeof x === 'object' || typeof x === 'function')) {
    let called = false;
    try {
      const then = x.then; // Read once in case of throwing getter
      if (typeof then === 'function') {
        then.call(
          x,
          (y) => {
            if (called) return;
            called = true;
            resolvePromise(promise2, y, resolve, reject);
          },
          (r) => {
            if (called) return;
            called = true;
            reject(r);
          }
        );
      } else {
        resolve(x);
      }
    } catch (err) {
      if (called) return;
      called = true;
      reject(err);
    }
  } else {
    resolve(x);
  }
}

class MyPromise {
  constructor(executor) {
    this._state = STATE.PENDING;
    this._value = undefined;
    this._handlers = [];

    const settle = (newState, val) => {
      if (this._state !== STATE.PENDING) return;
      this._state = newState;
      this._value = val;
      this._flush();
    };

    const resolve = (value) => {
      if (value instanceof MyPromise) {
        return value.then(resolve, reject);
      }
      queueMicrotask(() => settle(STATE.FULFILLED, value));
    };

    const reject = (reason) => {
      queueMicrotask(() => settle(STATE.REJECTED, reason));
    };

    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }

  _flush() {
    while (this._handlers.length > 0) {
      const { onFulfilled, onRejected, resolve, reject, promise2 } =
        this._handlers.shift();
      queueMicrotask(() => {
        try {
          if (this._state === STATE.FULFILLED) {
            if (typeof onFulfilled === 'function') {
              const x = onFulfilled(this._value);
              resolvePromise(promise2, x, resolve, reject);
            } else {
              resolve(this._value);
            }
          } else if (typeof onRejected === 'function') {
            const x = onRejected(this._value);
            resolvePromise(promise2, x, resolve, reject);
          } else {
            reject(this._value);
          }
        } catch (err) {
          reject(err);
        }
      });
    }
  }

  then(onFulfilled, onRejected) {
    let promise2;
    promise2 = new MyPromise((resolve, reject) => {
      this._handlers.push({ onFulfilled, onRejected, resolve, reject, promise2 });
      if (this._state !== STATE.PENDING) {
        this._flush();
      }
    });
    return promise2;
  }

  catch(onRejected) {
    return this.then(undefined, onRejected);
  }

  finally(onFinally) {
    return this.then(
      (value) => MyPromise.resolve(onFinally()).then(() => value),
      (reason) =>
        MyPromise.resolve(onFinally()).then(() => {
          throw reason;
        })
    );
  }

  static resolve(value) {
    if (value instanceof MyPromise) return value;
    return new MyPromise((resolve) => resolve(value));
  }

  static reject(reason) {
    return new MyPromise((_, reject) => reject(reason));
  }
}
```

**Edge Cases:**
- Calling `resolve` or `reject` multiple times is a no-op because of the `STATE.PENDING` guard.
- Reading `x.then` exactly once prevents side-effectful getters from breaking Promises/A+ tests.
- `finally` preserves the original fulfillment value or rejection reason, unless `onFinally` itself rejects or throws.
- **Note:** Assigning `promise2` inside the `executor` works synchronously because `new MyPromise` runs `executor` before returning; `_flush` always runs inside `queueMicrotask` after `promise2` is initialized.

---

### 1.2 `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`

All four combinators handle any **iterable** (not just Arrays), non-promise values, and empty iterables cleanly.

```js
function promiseAll(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    if (items.length === 0) return resolve([]);

    const results = new Array(items.length);
    let remaining = items.length;

    items.forEach((item, idx) => {
      Promise.resolve(item).then(
        (value) => {
          results[idx] = value;
          if (--remaining === 0) resolve(results);
        },
        reject // First rejection fails fast
      );
    });
  });
}

function promiseAllSettled(iterable) {
  return new Promise((resolve) => {
    const items = Array.from(iterable);
    if (items.length === 0) return resolve([]);

    const results = new Array(items.length);
    let remaining = items.length;

    items.forEach((item, idx) => {
      Promise.resolve(item).then(
        (value) => {
          results[idx] = { status: 'fulfilled', value };
          if (--remaining === 0) resolve(results);
        },
        (reason) => {
          results[idx] = { status: 'rejected', reason };
          if (--remaining === 0) resolve(results);
        }
      );
    });
  });
}

function promiseRace(iterable) {
  return new Promise((resolve, reject) => {
    for (const item of iterable) {
      Promise.resolve(item).then(resolve, reject);
    }
    // Empty iterable intentionally stays pending forever per ES spec
  });
}

function promiseAny(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    if (items.length === 0) {
      return reject(new AggregateError([], 'All promises were rejected'));
    }

    const errors = new Array(items.length);
    let remaining = items.length;

    items.forEach((item, idx) => {
      Promise.resolve(item).then(resolve, (err) => {
        errors[idx] = err;
        if (--remaining === 0) {
          reject(new AggregateError(errors, 'All promises were rejected'));
        }
      });
    });
  });
}
```

**Complexity:** $O(n)$ setup and space for all except `promiseRace` ($O(1)$ extra space).
**Gotcha:** Never use `results.push(value)` in `all`/`allSettled` — completion order differs from input order. Always assign by index `results[idx] = value`.

---

### 1.3 Async Task Runner / Concurrency Limiter

Provides both a **worker-pool `mapLimit`** (preserves output order, stops launching on first error optional) and a **push-based `TaskQueue`** for streaming tasks.

```js
async function mapLimit(items, limit, asyncFn) {
  if (limit < 1) throw new RangeError('Concurrency limit must be >= 1');
  const results = new Array(items.length);
  let nextIndex = 0;

  async function worker() {
    while (nextIndex < items.length) {
      const current = nextIndex++;
      results[current] = await asyncFn(items[current], current);
    }
  }

  const workerCount = Math.min(limit, items.length);
  await Promise.all(Array.from({ length: workerCount }, () => worker()));
  return results;
}

class AsyncTaskRunner {
  constructor(concurrency) {
    if (concurrency < 1) throw new RangeError('Concurrency must be >= 1');
    this.concurrency = concurrency;
    this.running = 0;
    this.queue = [];
  }

  run(taskFn) {
    return new Promise((resolve, reject) => {
      this.queue.push({ taskFn, resolve, reject });
      this._drain();
    });
  }

  _drain() {
    while (this.running < this.concurrency && this.queue.length > 0) {
      const { taskFn, resolve, reject } = this.queue.shift();
      this.running++;
      Promise.resolve()
        .then(taskFn)
        .then(resolve, reject)
        .finally(() => {
          this.running--;
          this._drain();
        });
    }
  }
}
```

**Why worker pool beats `Promise.race`:** A shared `nextIndex++` cursor across `limit` workers is cleaner, avoids $O(\text{limit})$ array reallocation on every task completion, and runs strictly synchronously between `await` points so there is zero race condition on `nextIndex` in single-threaded JS.

---

### 1.4 Retry with Exponential Backoff, Jitter & `AbortSignal`

```js
function sleep(ms, signal) {
  return new Promise((resolve, reject) => {
    if (signal?.aborted) {
      return reject(signal.reason ?? new DOMException('Aborted', 'AbortError'));
    }
    const timer = setTimeout(() => {
      signal?.removeEventListener('abort', onAbort);
      resolve();
    }, ms);
    const onAbort = () => {
      clearTimeout(timer);
      reject(signal.reason ?? new DOMException('Aborted', 'AbortError'));
    };
    signal?.addEventListener('abort', onAbort, { once: true });
  });
}

async function retryWithBackoff(
  fn,
  {
    retries = 3,
    baseDelayMs = 200,
    maxDelayMs = 5000,
    factor = 2,
    jitter = true,
    signal,
    shouldRetry = () => true,
  } = {}
) {
  let lastError;
  for (let attempt = 0; attempt <= retries; attempt++) {
    if (signal?.aborted) {
      throw signal.reason ?? new DOMException('Aborted', 'AbortError');
    }
    try {
      return await fn(attempt, signal);
    } catch (err) {
      lastError = err;
      const isLast = attempt === retries;
      if (isLast || err?.name === 'AbortError' || !shouldRetry(err, attempt)) {
        throw err;
      }
      const exp = Math.min(maxDelayMs, baseDelayMs * factor ** attempt);
      // Full jitter spreads thundering-herd retries uniformly across [0, exp]
      const delay = jitter ? Math.random() * exp : exp;
      await sleep(delay, signal);
    }
  }
  throw lastError;
}
```

**Interview Tip:** Mention **Full Jitter** (`random(0, min(cap, base * 2^attempt))`) vs. Equal Jitter — AWS benchmarks show full jitter produces the fewest total retries under high contention.

---

### 1.5 `promisify` & `composeAsync` (Koa Onion Middleware)

```js
function promisify(fn) {
  return function promisified(...args) {
    return new Promise((resolve, reject) => {
      fn.call(this, ...args, (err, ...results) => {
        if (err) return reject(err);
        resolve(results.length <= 1 ? results[0] : results);
      });
    });
  };
}

function composeAsync(middlewares) {
  if (!Array.isArray(middlewares)) {
    throw new TypeError('Middleware stack must be an array');
  }
  for (const fn of middlewares) {
    if (typeof fn !== 'function') {
      throw new TypeError('Middleware must be composed of functions');
    }
  }

  return function composed(context, finalNext) {
    let lastIndex = -1;

    function dispatch(index) {
      if (index <= lastIndex) {
        return Promise.reject(new Error('next() called multiple times'));
      }
      lastIndex = index;

      const fn = index === middlewares.length ? finalNext : middlewares[index];
      if (!fn) return Promise.resolve();

      try {
        return Promise.resolve(fn(context, () => dispatch(index + 1)));
      } catch (err) {
        return Promise.reject(err);
      }
    }

    return dispatch(0);
  };
}
```

**Execution Order (Onion Model):** For `[A, B]`, order is `A before → B before → B after → A after`. Guarding `index <= lastIndex` catches double `next()` bugs that Koa itself explicitly guards against.

---

### 1.6 Request Deduplication & Stale-While-Revalidate Cache

Deduplicates simultaneous in-flight requests for the same key and serves stale cached values immediately while refreshing in the background.

```js
function createSWRCache({ ttlMs = 10_000, staleMs = 60_000 } = {}) {
  const cache = new Map(); // key -> { data, timestamp }
  const inFlight = new Map(); // key -> Promise

  async function revalidate(key, fetcher) {
    if (inFlight.has(key)) return inFlight.get(key);

    const promise = Promise.resolve()
      .then(fetcher)
      .then((data) => {
        cache.set(key, { data, timestamp: Date.now() });
        return data;
      })
      .finally(() => {
        inFlight.delete(key);
      });

    inFlight.set(key, promise);
    return promise;
  }

  async function get(key, fetcher, { onUpdate } = {}) {
    const entry = cache.get(key);
    const now = Date.now();

    if (entry) {
      const age = now - entry.timestamp;
      if (age < ttlMs) {
        return entry.data; // Fresh cache hit
      }
      if (age < staleMs) {
        // Serve stale immediately, refresh silently in background
        revalidate(key, fetcher)
          .then((fresh) => onUpdate?.(fresh))
          .catch(() => {
            /* Keep stale value on background refresh error */
          });
        return entry.data;
      }
    }

    return revalidate(key, fetcher);
  }

  function invalidate(key) {
    if (key === undefined) cache.clear();
    else cache.delete(key);
  }

  return { get, invalidate };
}
```

**Gotcha:** Always delete from `inFlight` inside `.finally()`, never only `.then()`, or a single failed request will permanently poison that cache key.

---

### 1.7 Rate Limiter (Token Bucket + Sliding Window Log)

```js
// Token Bucket: Allows short bursts up to `capacity`, refills smoothly at `refillPerSec`
class TokenBucketLimiter {
  constructor(capacity, refillPerSec) {
    this.capacity = capacity;
    this.refillPerSec = refillPerSec;
    this.tokens = capacity;
    this.lastRefill = Date.now();
  }

  _refill(now) {
    const elapsedSec = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(this.capacity, this.tokens + elapsedSec * this.refillPerSec);
    this.lastRefill = now;
  }

  allow(cost = 1) {
    const now = Date.now();
    this._refill(now);
    if (this.tokens >= cost) {
      this.tokens -= cost;
      return true;
    }
    return false;
  }

  timeUntilNextToken(cost = 1) {
    this._refill(Date.now());
    if (this.tokens >= cost) return 0;
    return Math.ceil(((cost - this.tokens) / this.refillPerSec) * 1000);
  }
}

// Sliding Window Log: Exact request cap per rolling windowMs per key
class SlidingWindowLimiter {
  constructor(maxRequests, windowMs) {
    this.maxRequests = maxRequests;
    this.windowMs = windowMs;
    this.logs = new Map(); // key -> number[] timestamps
  }

  allow(key = 'default') {
    const now = Date.now();
    const cutoff = now - this.windowMs;
    const timestamps = this.logs.get(key) ?? [];

    // Evict expired entries from the front (monotonically sorted)
    while (timestamps.length > 0 && timestamps[0] <= cutoff) {
      timestamps.shift();
    }

    if (timestamps.length >= this.maxRequests) {
      this.logs.set(key, timestamps);
      return false;
    }

    timestamps.push(now);
    this.logs.set(key, timestamps);
    return true;
  }
}
```

**Trade-off:** Token Bucket uses $O(1)$ space/time and permits bursts; Sliding Window Log is exact at window boundaries but uses $O(\text{maxRequests})$ space per key.

---

### 1.8 Task Scheduler with Dependencies (DAG Execution)

Executes async tasks respecting dependency edges using Kahn's topological algorithm, running all ready tasks in parallel with optional concurrency limit and cycle detection.

```js
async function runTaskDAG(tasks, { concurrency = Infinity } = {}) {
  // tasks: Array<{ id: string, deps?: string[], run: (results) => Promise<any> | any }>
  const taskMap = new Map();
  const inDegree = new Map();
  const dependents = new Map();

  for (const task of tasks) {
    if (taskMap.has(task.id)) throw new Error(`Duplicate task id: ${task.id}`);
    taskMap.set(task.id, task);
    inDegree.set(task.id, 0);
    dependents.set(task.id, []);
  }

  for (const task of tasks) {
    for (const dep of task.deps ?? []) {
      if (!taskMap.has(dep)) {
        throw new Error(`Task "${task.id}" depends on unknown task "${dep}"`);
      }
      dependents.get(dep).push(task.id);
      inDegree.set(task.id, inDegree.get(task.id) + 1);
    }
  }

  const ready = [];
  for (const [id, deg] of inDegree.entries()) {
    if (deg === 0) ready.push(id);
  }

  const results = {};
  let completed = 0;
  let running = 0;
  let failed = false;

  return new Promise((resolve, reject) => {
    function schedule() {
      if (failed) return;

      if (completed === tasks.length) {
        return resolve(results);
      }

      if (ready.length === 0 && running === 0) {
        return reject(new Error('Cycle detected in task dependency graph'));
      }

      while (running < concurrency && ready.length > 0 && !failed) {
        const id = ready.shift();
        running++;

        Promise.resolve()
          .then(() => taskMap.get(id).run(results))
          .then((value) => {
            if (failed) return;
            results[id] = value;
            completed++;
            running--;

            for (const nextId of dependents.get(id)) {
              const deg = inDegree.get(nextId) - 1;
              inDegree.set(nextId, deg);
              if (deg === 0) ready.push(nextId);
            }
            schedule();
          })
          .catch((err) => {
            if (failed) return;
            failed = true;
            reject(err);
          });
      }
    }

    schedule();
  });
}
```

**Complexity:** $O(V + E)$ for graph construction and topological scheduling. Handles diamond dependencies, parallel execution of independent branches, unknown dependencies, and cycles cleanly.

---

## Part 2: JavaScript Core Utilities & Data Structures

### 2.1 `debounce` & `throttle`

`debounce` supports `leading`, `trailing`, `cancel()`, and `flush()`. `throttle` supports `leading` and `trailing` with proper `this` and argument forwarding.

```js
function debounce(fn, wait, { leading = false, trailing = true } = {}) {
  let timer = null;
  let lastArgs = null;
  let lastThis = null;
  let lastResult;

  function invoke() {
    const args = lastArgs;
    const ctx = lastThis;
    lastArgs = null;
    lastThis = null;
    lastResult = fn.apply(ctx, args);
    return lastResult;
  }

  function debounced(...args) {
    lastArgs = args;
    lastThis = this;
    const callNow = leading && timer === null;

    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = null;
      if (trailing && lastArgs !== null) {
        invoke();
      }
    }, wait);

    if (callNow) {
      return invoke();
    }
    return lastResult;
  }

  debounced.cancel = () => {
    clearTimeout(timer);
    timer = null;
    lastArgs = null;
    lastThis = null;
  };

  debounced.flush = () => {
    if (timer !== null) {
      clearTimeout(timer);
      timer = null;
      if (lastArgs !== null) return invoke();
    }
    return lastResult;
  };

  return debounced;
}

function throttle(fn, wait, { leading = true, trailing = true } = {}) {
  let timer = null;
  let lastArgs = null;
  let lastThis = null;
  let lastCallTime = 0;

  function startTimer(remaining) {
    timer = setTimeout(() => {
      timer = null;
      if (trailing && lastArgs !== null) {
        lastCallTime = Date.now();
        const args = lastArgs;
        const ctx = lastThis;
        lastArgs = null;
        lastThis = null;
        fn.apply(ctx, args);
        startTimer(wait);
      }
    }, remaining);
  }

  function throttled(...args) {
    const now = Date.now();
    if (!lastCallTime && !leading) lastCallTime = now;
    const remaining = wait - (now - lastCallTime);

    lastArgs = args;
    lastThis = this;

    if (remaining <= 0 || remaining > wait) {
      if (timer) {
        clearTimeout(timer);
        timer = null;
      }
      lastCallTime = now;
      const argsToUse = lastArgs;
      const ctx = lastThis;
      lastArgs = null;
      lastThis = null;
      return fn.apply(ctx, argsToUse);
    }

    if (!timer && trailing) {
      startTimer(remaining);
    }
  }

  throttled.cancel = () => {
    clearTimeout(timer);
    timer = null;
    lastArgs = null;
    lastThis = null;
    lastCallTime = 0;
  };

  return throttled;
}
```

**Gotcha:** `leading: true, trailing: true` debounce with a single call must NOT fire twice — checking `lastArgs !== null` in the timeout ensures trailing only runs if another call happened during the window.

---

### 2.2 `deepClone`

Handles circular references via `WeakMap`, `Date`, `RegExp`, `Map`, `Set`, `ArrayBuffer`/TypedArrays, `Symbol` keys, and preserves prototype chains.

```js
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== 'object') {
    return value; // Primitives & functions
  }

  if (seen.has(value)) {
    return seen.get(value);
  }

  if (value instanceof Date) {
    return new Date(value.getTime());
  }

  if (value instanceof RegExp) {
    const clone = new RegExp(value.source, value.flags);
    clone.lastIndex = value.lastIndex;
    return clone;
  }

  if (value instanceof Map) {
    const clone = new Map();
    seen.set(value, clone);
    value.forEach((v, k) => {
      clone.set(deepClone(k, seen), deepClone(v, seen));
    });
    return clone;
  }

  if (value instanceof Set) {
    const clone = new Set();
    seen.set(value, clone);
    value.forEach((v) => {
      clone.add(deepClone(v, seen));
    });
    return clone;
  }

  if (ArrayBuffer.isView(value)) {
    return value instanceof DataView
      ? new DataView(value.buffer.slice(value.byteOffset, value.byteOffset + value.byteLength))
      : new value.constructor(value);
  }

  if (Array.isArray(value)) {
    const clone = new Array(value.length);
    seen.set(value, clone);
    for (let i = 0; i < value.length; i++) {
      if (i in value) clone[i] = deepClone(value[i], seen);
    }
    return clone;
  }

  const clone = Object.create(Object.getPrototypeOf(value));
  seen.set(value, clone);

  for (const key of Reflect.ownKeys(value)) {
    clone[key] = deepClone(value[key], seen);
  }
  return clone;
}
```

**Why `Reflect.ownKeys`:** Returns both enumerable/non-enumerable string keys AND `Symbol` keys, unlike `Object.keys` which skips Symbols.
**Bonus Note:** In modern runtimes, mention `structuredClone()` as the native option, and explain its limitation (cannot clone functions, symbols, or DOM nodes, and loses custom prototypes).

---

### 2.3 `deepEqual`

Strict structural equality supporting `NaN` (via `Object.is`), `Date`, `RegExp`, `Map`, `Set`, arrays, plain objects, and circular references.

```js
function deepEqual(a, b, seen = new WeakMap()) {
  if (Object.is(a, b)) return true; // Handles NaN === NaN and distinguishes +0 / -0

  if (a === null || b === null || typeof a !== 'object' || typeof b !== 'object') {
    return false;
  }

  // Handle circular references safely
  if (seen.has(a)) return seen.get(a) === b;
  seen.set(a, b);

  if (Object.getPrototypeOf(a) !== Object.getPrototypeOf(b)) {
    return false;
  }

  if (a instanceof Date) return a.getTime() === b.getTime();
  if (a instanceof RegExp) return a.source === b.source && a.flags === b.flags;

  if (Array.isArray(a)) {
    if (a.length !== b.length) return false;
    for (let i = 0; i < a.length; i++) {
      if (!deepEqual(a[i], b[i], seen)) return false;
    }
    return true;
  }

  if (a instanceof Map) {
    if (a.size !== b.size) return false;
    for (const [key, val] of a.entries()) {
      if (!b.has(key) || !deepEqual(val, b.get(key), seen)) return false;
    }
    return true;
  }

  if (a instanceof Set) {
    if (a.size !== b.size) return false;
    for (const val of a.values()) {
      if (!b.has(val)) return false;
    }
    return true;
  }

  const keysA = Reflect.ownKeys(a);
  const keysB = Reflect.ownKeys(b);
  if (keysA.length !== keysB.length) return false;

  for (const key of keysA) {
    if (!Object.prototype.hasOwnProperty.call(b, key)) return false;
    if (!deepEqual(a[key], b[key], seen)) return false;
  }
  return true;
}
```

**Complexity:** $O(N)$ where $N$ is total visited nodes.

---

### 2.4 `flatten`, `flattenObject` & `unflattenObject`

```js
function flattenArray(arr, depth = 1) {
  if (depth <= 0) return arr.slice();
  const result = [];
  for (const item of arr) {
    if (Array.isArray(item)) {
      result.push(...flattenArray(item, depth - 1));
    } else {
      result.push(item);
    }
  }
  return result;
}

// Iterative stack version (safe against stack overflow on deeply nested arrays)
function flattenIterative(arr) {
  const stack = [...arr];
  const result = [];
  while (stack.length > 0) {
    const next = stack.pop();
    if (Array.isArray(next)) {
      stack.push(...next);
    } else {
      result.push(next);
    }
  }
  return result.reverse();
}

function flattenObject(obj, prefix = '', result = {}) {
  for (const [key, value] of Object.entries(obj)) {
    const path = prefix ? `${prefix}.${key}` : key;
    if (value !== null && typeof value === 'object' && !Array.isArray(value) && !(value instanceof Date)) {
      if (Object.keys(value).length === 0) {
        result[path] = {};
      } else {
        flattenObject(value, path, result);
      }
    } else {
      result[path] = value;
    }
  }
  return result;
}

function unflattenObject(flat) {
  const result = {};
  for (const [path, value] of Object.entries(flat)) {
    const parts = path.split('.');
    let curr = result;
    for (let i = 0; i < parts.length; i++) {
      const part = parts[i];
      if (part === '__proto__' || part === 'constructor' || part === 'prototype') {
        throw new Error(`Unsafe property key: ${part}`);
      }
      if (i === parts.length - 1) {
        curr[part] = value;
      } else {
        const nextIsIndex = /^\d+$/.test(parts[i + 1]);
        if (!(part in curr)) {
          curr[part] = nextIsIndex ? [] : {};
        }
        curr = curr[part];
      }
    }
  }
  return result;
}
```

**Security Bonus:** Always mention guarding against `__proto__`, `constructor`, and `prototype` keys (prototype pollution prevention) in `unflattenObject` and `set`.

---

### 2.5 `curry` (with Placeholder) & `pipe` / `compose`

```js
const placeholder = Symbol('curry.placeholder');

function curry(fn) {
  return function curried(...args) {
    const resolvedArgs = args.slice(0, fn.length);
    const hasPlaceholder = resolvedArgs.includes(placeholder);

    if (resolvedArgs.length >= fn.length && !hasPlaceholder) {
      return fn.apply(this, args);
    }

    return function (...nextArgs) {
      const merged = args.map((arg) =>
        arg === placeholder && nextArgs.length > 0 ? nextArgs.shift() : arg
      );
      return curried.apply(this, [...merged, ...nextArgs]);
    };
  };
}
curry.placeholder = placeholder;

// Left-to-right composition
const pipe =
  (...fns) =>
  (initial) =>
    fns.reduce((acc, fn) => fn(acc), initial);

// Right-to-left composition
const compose =
  (...fns) =>
  (initial) =>
    fns.reduceRight((acc, fn) => fn(acc), initial);

// Example:
// const add = (a, b, c) => a + b + c;
// const curriedAdd = curry(add);
// curriedAdd(1, curry.placeholder, 3)(2) === 6
```

---

### 2.6 `memoize` (Multi-Arg, TTL, Custom Resolver)

```js
function memoize(
  fn,
  {
    ttlMs = Infinity,
    maxSize = Infinity,
    resolver = (...args) => JSON.stringify(args),
  } = {}
) {
  const cache = new Map(); // key -> { value, expiresAt }

  function memoized(...args) {
    const key = resolver(...args);
    const now = Date.now();

    if (cache.has(key)) {
      const entry = cache.get(key);
      if (now < entry.expiresAt) {
        // Refresh recency for LRU eviction
        cache.delete(key);
        cache.set(key, entry);
        return entry.value;
      }
      cache.delete(key);
    }

    const value = fn.apply(this, args);
    cache.set(key, {
      value,
      expiresAt: ttlMs === Infinity ? Infinity : now + ttlMs,
    });

    if (cache.size > maxSize) {
      const oldestKey = cache.keys().next().value;
      cache.delete(oldestKey);
    }

    return value;
  }

  memoized.cache = cache;
  memoized.clear = () => cache.clear();
  memoized.delete = (...args) => cache.delete(resolver(...args));
  return memoized;
}
```

**Gotcha:** JavaScript `Map` preserves insertion order, so deleting and re-inserting on cache hit gives you $O(1)$ LRU eviction for free.

---

### 2.7 `EventEmitter` & Pub/Sub

```js
class EventEmitter {
  constructor() {
    this._events = new Map(); // event -> Set<listener>
  }

  on(event, listener) {
    if (!this._events.has(event)) {
      this._events.set(event, new Set());
    }
    this._events.get(event).add(listener);
    // Return unsubscribe helper (modern ergonomic pattern)
    return () => this.off(event, listener);
  }

  once(event, listener) {
    const wrapper = (...args) => {
      this.off(event, wrapper);
      listener.apply(this, args);
    };
    wrapper._original = listener;
    return this.on(event, wrapper);
  }

  off(event, listener) {
    const listeners = this._events.get(event);
    if (!listeners) return this;
    for (const fn of listeners) {
      if (fn === listener || fn._original === listener) {
        listeners.delete(fn);
        break;
      }
    }
    if (listeners.size === 0) this._events.delete(event);
    return this;
  }

  emit(event, ...args) {
    const listeners = this._events.get(event);
    if (!listeners || listeners.size === 0) return false;
    // Snapshot to avoid mutation hazards if a listener calls off()/once() during emit
    for (const listener of [...listeners]) {
      listener.apply(this, args);
    }
    return true;
  }

  listenerCount(event) {
    return this._events.get(event)?.size ?? 0;
  }

  removeAllListeners(event) {
    if (event === undefined) this._events.clear();
    else this._events.delete(event);
    return this;
  }
}
```

**Key Detail:** Storing `wrapper._original = listener` allows `emitter.off('evt', originalFn)` to cancel a listener registered with `once()` before it fires.

---

### 2.8 `get` & `set` (Dot/Bracket Path Safely)

```js
function parsePath(path) {
  if (Array.isArray(path)) return path.map(String);
  if (typeof path !== 'string') return [];
  // Matches segments like a, [0], ["foo.bar"], ['baz']
  const tokens = [];
  const regex = /[^.[\]]+|\[(?:([^"'][^[\]]*)|(["'])(.*?)\2)\]/g;
  path.replace(regex, (match, bare, quote, quoted) => {
    tokens.push(quote ? quoted : bare ?? match);
    return '';
  });
  return tokens;
}

function get(obj, path, defaultValue = undefined) {
  if (obj == null) return defaultValue;
  const keys = parsePath(path);
  let curr = obj;

  for (const key of keys) {
    if (curr == null || !(key in Object(curr))) {
      return defaultValue;
    }
    curr = curr[key];
  }
  return curr === undefined ? defaultValue : curr;
}

function set(obj, path, value) {
  if (obj == null || typeof obj !== 'object') return obj;
  const keys = parsePath(path);
  let curr = obj;

  for (let i = 0; i < keys.length; i++) {
    const key = keys[i];
    if (key === '__proto__' || key === 'constructor' || key === 'prototype') {
      throw new Error(`Prototype pollution blocked for key: ${key}`);
    }
    if (i === keys.length - 1) {
      curr[key] = value;
    } else {
      const nextIsIndex = /^\d+$/.test(keys[i + 1]);
      if (curr[key] == null || typeof curr[key] !== 'object') {
        curr[key] = nextIsIndex ? [] : {};
      }
      curr = curr[key];
    }
  }
  return obj;
}
```

---

### 2.9 Custom `JSON.stringify`

Handles primitives, `NaN`/`Infinity`/`-Infinity`, `undefined`/`function`/`Symbol` omission rules (object vs. array), `toJSON()`, `Date`, escaping quotes/backslashes/newlines, and circular reference detection.

```js
function escapeString(str) {
  return str.replace(/[\\"\n\r\t]/g, (ch) => {
    const map = { '\\': '\\\\', '"': '\\"', '\n': '\\n', '\r': '\\r', '\t': '\\t' };
    return map[ch];
  });
}

function myJSONStringify(value, ancestors = new Set()) {
  if (value === null) return 'null';

  const type = typeof value;
  if (type === 'boolean') return String(value);
  if (type === 'number') return Number.isFinite(value) ? String(value) : 'null';
  if (type === 'string') return `"${escapeString(value)}"`;
  if (type === 'undefined' || type === 'function' || type === 'symbol') {
    return undefined;
  }
  if (type === 'bigint') {
    throw new TypeError('Do not know how to serialize a BigInt');
  }

  // Respect custom toJSON() (includes Date.prototype.toJSON)
  if (typeof value.toJSON === 'function') {
    return myJSONStringify(value.toJSON(), ancestors);
  }

  if (ancestors.has(value)) {
    throw new TypeError('Converting circular structure to JSON');
  }
  ancestors.add(value);

  try {
    if (Array.isArray(value)) {
      const items = value.map((item) => {
        const serialized = myJSONStringify(item, ancestors);
        return serialized === undefined ? 'null' : serialized;
      });
      return `[${items.join(',')}]`;
    }

    const pairs = [];
    for (const key of Object.keys(value)) {
      const serialized = myJSONStringify(value[key], ancestors);
      if (serialized !== undefined) {
        pairs.push(`"${escapeString(key)}":${serialized}`);
      }
    }
    return `{${pairs.join(',')}}`;
  } finally {
    // Delete on unwind so shared non-circular references serialize properly!
    ancestors.delete(value);
  }
}
```

**Classic Trap:** Deleting `value` from `ancestors` in `finally` is essential! A shared object referenced by two sibling keys (`{ a: shared, b: shared }`) is a DAG, NOT a cycle — keeping it in the set would falsely throw a circular-structure error.

---

### 2.10 Reactive Mini-Store (`createStore` with Selectors)

Zustand-inspired minimal store compatible with React 18's `useSyncExternalStore`.

```js
function createStore(initialState) {
  let state = typeof initialState === 'function' ? initialState() : initialState;
  const listeners = new Set();

  const getState = () => state;

  const setState = (partial) => {
    const nextState = typeof partial === 'function' ? partial(state) : partial;
    if (Object.is(nextState, state)) return;
    state =
      typeof nextState === 'object' && nextState !== null && !Array.isArray(nextState)
        ? { ...state, ...nextState }
        : nextState;
    for (const listener of [...listeners]) {
      listener(state);
    }
  };

  const subscribe = (listener, selector = (s) => s, equalityFn = Object.is) => {
    let prevSlice = selector(state);
    const wrapped = (nextState) => {
      const nextSlice = selector(nextState);
      if (!equalityFn(prevSlice, nextSlice)) {
        const oldSlice = prevSlice;
        prevSlice = nextSlice;
        listener(nextSlice, oldSlice);
      }
    };
    listeners.add(wrapped);
    return () => listeners.delete(wrapped);
  };

  return { getState, setState, subscribe };
}

// React integration hook (zero tearing in Concurrent React):
// function useStore(store, selector = (s) => s) {
//   return useSyncExternalStore(
//     (cb) => store.subscribe(cb, selector),
//     () => selector(store.getState()),
//     () => selector(store.getState())
//   );
// }
```

---

## Part 3: DOM & Browser Coding Problems

### 3.1 Custom `getElementsByClassName` & `querySelectorAll`

```js
function myGetElementsByClassName(root, classNames) {
  const required = classNames.trim().split(/\s+/).filter(Boolean);
  if (required.length === 0) return [];
  const matches = [];

  function traverse(node) {
    if (node.nodeType !== 1) return; // Element nodes only
    if (required.every((cls) => node.classList.contains(cls))) {
      matches.push(node);
    }
    for (const child of node.children) {
      traverse(child);
    }
  }

  for (const child of root.children) {
    traverse(child);
  }
  return matches;
}

// Simplified selector matcher supporting tag, #id, .class, compound selectors, and descendant combinator
function matchesSimpleSelector(el, selector) {
  if (el.nodeType !== 1) return false;
  const tokens = selector.match(/[#.][^#.]+|[^#.]+/g) ?? [];
  return tokens.every((token) => {
    if (token.startsWith('#')) return el.id === token.slice(1);
    if (token.startsWith('.')) return el.classList.contains(token.slice(1));
    return el.tagName.toLowerCase() === token.toLowerCase();
  });
}

function myQuerySelectorAll(root, selector) {
  const groups = selector.split(',').map((s) => s.trim()).filter(Boolean);
  const results = new Set();

  for (const group of groups) {
    const parts = group.split(/\s+/); // Descendant combinator parts
    let candidates = [root];

    for (const part of parts) {
      const nextCandidates = [];
      for (const container of candidates) {
        const stack = [...container.children].reverse();
        while (stack.length > 0) {
          const node = stack.pop();
          if (matchesSimpleSelector(node, part)) {
            nextCandidates.push(node);
          }
          for (let i = node.children.length - 1; i >= 0; i--) {
            stack.push(node.children[i]);
          }
        }
      }
      candidates = nextCandidates;
    }

    for (const node of candidates) results.add(node);
  }

  return Array.from(results);
}
```

**Complexity:** $O(N \cdot S)$ where $N$ is DOM node count and $S$ is selector parts. Notice `Set` deduplication for comma-separated selector groups (`".a, .b"`).

---

### 3.2 Virtual DOM `createElement`, `render`, `diff` & DOM Serialization

```js
// 1. Virtual DOM createElement
function createElement(type, props = {}, ...children) {
  return {
    type,
    props: props ?? {},
    children: children
      .flat(Infinity)
      .filter((c) => c !== null && c !== undefined && typeof c !== 'boolean')
      .map((child) =>
        typeof child === 'object' ? child : { type: 'TEXT_ELEMENT', props: { nodeValue: String(child) }, children: [] }
      ),
  };
}

// 2. Render VNode -> Real DOM
function renderVNode(vnode) {
  if (vnode.type === 'TEXT_ELEMENT') {
    return document.createTextNode(vnode.props.nodeValue);
  }

  const el = document.createElement(vnode.type);
  updateProps(el, {}, vnode.props);
  for (const child of vnode.children) {
    el.appendChild(renderVNode(child));
  }
  return el;
}

function updateProps(el, prevProps, nextProps) {
  // Remove stale props & event listeners
  for (const key of Object.keys(prevProps)) {
    if (!(key in nextProps)) {
      if (key.startsWith('on')) {
        el.removeEventListener(key.slice(2).toLowerCase(), prevProps[key]);
      } else if (key === 'className') {
        el.className = '';
      } else {
        el.removeAttribute(key);
      }
    }
  }
  // Set updated props & event listeners
  for (const [key, val] of Object.entries(nextProps)) {
    if (prevProps[key] === val) continue;
    if (key.startsWith('on')) {
      if (prevProps[key]) el.removeEventListener(key.slice(2).toLowerCase(), prevProps[key]);
      el.addEventListener(key.slice(2).toLowerCase(), val);
    } else if (key === 'className') {
      el.className = val;
    } else if (key === 'style' && typeof val === 'object') {
      Object.assign(el.style, val);
    } else {
      el.setAttribute(key, val);
    }
  }
}

// 3. Minimal Diff & Patch
function patch(parent, prevNode, nextNode, index = 0) {
  const existingEl = parent.childNodes[index];

  if (!prevNode && nextNode) {
    parent.appendChild(renderVNode(nextNode));
    return;
  }
  if (prevNode && !nextNode) {
    parent.removeChild(existingEl);
    return;
  }
  if (prevNode.type !== nextNode.type) {
    parent.replaceChild(renderVNode(nextNode), existingEl);
    return;
  }
  if (nextNode.type === 'TEXT_ELEMENT') {
    if (prevNode.props.nodeValue !== nextNode.props.nodeValue) {
      existingEl.nodeValue = nextNode.props.nodeValue;
    }
    return;
  }

  updateProps(existingEl, prevNode.props, nextNode.props);

  const maxLen = Math.max(prevNode.children.length, nextNode.children.length);
  for (let i = 0; i < maxLen; i++) {
    patch(existingEl, prevNode.children[i], nextNode.children[i], i);
  }
}

// 4. DOM Serialization <-> Deserialization
function serializeDOM(node) {
  if (node.nodeType === Node.TEXT_NODE) return node.nodeValue;
  const props = {};
  for (const attr of node.attributes) {
    props[attr.name] = attr.value;
  }
  return {
    type: node.tagName.toLowerCase(),
    props,
    children: Array.from(node.childNodes).map(serializeDOM),
  };
}

function deserializeDOM(json) {
  if (typeof json === 'string') return document.createTextNode(json);
  const el = document.createElement(json.type);
  for (const [key, val] of Object.entries(json.props ?? {})) {
    el.setAttribute(key, val);
  }
  for (const child of json.children ?? []) {
    el.appendChild(deserializeDOM(child));
  }
  return el;
}
```

---

### 3.3 `findCorrespondingNode` in Two Identical DOM Trees

Given `rootA`, `rootB` (structurally identical clones), and a target node inside `rootA`, find the corresponding node in `rootB`.

```js
// Iterative Path-Walking (O(depth) space, zero recursion overflow risk)
function findCorrespondingNode(rootA, rootB, target) {
  const path = [];
  let curr = target;

  while (curr !== rootA) {
    if (!curr || !curr.parentNode) {
      throw new Error('Target node is not a descendant of rootA');
    }
    const index = Array.prototype.indexOf.call(curr.parentNode.childNodes, curr);
    path.push(index);
    curr = curr.parentNode;
  }

  let match = rootB;
  while (path.length > 0) {
    match = match.childNodes[path.pop()];
  }
  return match;
}

// Alternative: Parallel TreeWalker / DFS
function findCorrespondingNodeDFS(rootA, rootB, target) {
  if (rootA === target) return rootB;
  for (let i = 0; i < rootA.children.length; i++) {
    const found = findCorrespondingNodeDFS(rootA.children[i], rootB.children[i], target);
    if (found) return found;
  }
  return null;
}
```

**Why Path-Walking wins:** Traverses only the ancestors of `target` ($O(h)$ nodes touched) instead of scanning the entire DOM tree ($O(N)$), and works for text/comment nodes too by using `childNodes`.

---

### 3.4 Scroll-Spy & `IntersectionObserver` Lazy Image Loader

```js
// Lazy Image Loader using IntersectionObserver
function createLazyImageLoader({ rootMargin = '200px 0px', threshold = 0.01 } = {}) {
  const observer = new IntersectionObserver(
    (entries, obs) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue;
        const img = entry.target;
        const src = img.dataset.src;
        const srcset = img.dataset.srcset;

        if (src) img.src = src;
        if (srcset) img.srcset = srcset;
        img.addEventListener(
          'load',
          () => img.classList.add('is-loaded'),
          { once: true }
        );
        img.removeAttribute('data-src');
        obs.unobserve(img);
      }
    },
    { rootMargin, threshold }
  );

  return {
    observe: (selector = 'img[data-src]') => {
      document.querySelectorAll(selector).forEach((img) => observer.observe(img));
    },
    disconnect: () => observer.disconnect(),
  };
}

// Scroll-Spy Navigation Highlighter
function createScrollSpy({ sections, onActiveChange, rootMargin = '-20% 0px -65% 0px' }) {
  const visibility = new Map();

  const observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        visibility.set(entry.target.id, entry.isIntersecting ? entry.intersectionRatio : 0);
      }
      // Pick the first visible section in document order
      const active = sections.find((sec) => (visibility.get(sec.id) ?? 0) > 0);
      if (active) onActiveChange(active.id);
    },
    { rootMargin, threshold: [0, 0.25, 0.5, 1] }
  );

  sections.forEach((sec) => observer.observe(sec));
  return () => observer.disconnect();
}
```

**Gotcha:** Always call `obs.unobserve(img)` after starting image load to avoid redundant callbacks, and pass `rootMargin: '200px 0px'` so images begin fetching just before entering the viewport.

---

### 3.5 Mini Client-Side SPA Router (`history.pushState` + Params)

```js
class MiniRouter {
  constructor() {
    this.routes = [];
    this.notFoundHandler = () => {};
    this._onPopState = () => this._resolve(window.location.pathname + window.location.search);
    window.addEventListener('popstate', this._onPopState);
  }

  _compilePattern(pattern) {
    const paramNames = [];
    const regexStr = pattern
      .replace(/\/+$/, '')
      .replace(/:([A-Za-z0-9_]+)/g, (_, name) => {
        paramNames.push(name);
        return '([^/]+)';
      })
      .replace(/\*/g, '(.*)');
    return {
      regex: new RegExp(`^${regexStr || '/'}/?$`),
      paramNames,
    };
  }

  route(pattern, handler) {
    const { regex, paramNames } = this._compilePattern(pattern);
    this.routes.push({ regex, paramNames, handler });
    return this;
  }

  notFound(handler) {
    this.notFoundHandler = handler;
    return this;
  }

  navigate(to, { replace = false, state = null } = {}) {
    if (replace) {
      window.history.replaceState(state, '', to);
    } else {
      window.history.pushState(state, '', to);
    }
    this._resolve(to);
  }

  _resolve(fullPath) {
    const url = new URL(fullPath, window.location.origin);
    const pathname = url.pathname;
    const query = Object.fromEntries(url.searchParams.entries());

    for (const { regex, paramNames, handler } of this.routes) {
      const match = pathname.match(regex);
      if (match) {
        const params = {};
        paramNames.forEach((name, idx) => {
          params[name] = decodeURIComponent(match[idx + 1]);
        });
        handler({ params, query, pathname, hash: url.hash });
        return;
      }
    }
    this.notFoundHandler({ pathname, query });
  }

  start() {
    this._resolve(window.location.pathname + window.location.search);
  }

  destroy() {
    window.removeEventListener('popstate', this._onPopState);
  }
}
```

**Gotcha:** `history.pushState` does **not** fire `popstate` — only browser Back/Forward does. That's why `navigate()` explicitly calls `this._resolve(to)`.

---

## Part 4: React / Frontend UI Machine Coding Problems

### 4.1 Debounced Async Autocomplete / Typeahead

Features: debounced fetch, `AbortController` + request sequence guard against out-of-order responses, in-memory query cache, full keyboard navigation (`ArrowUp`/`ArrowDown`/`Enter`/`Escape`), and ARIA combobox semantics.

```jsx
import React, { useEffect, useId, useRef, useState } from 'react';

export function Autocomplete({ fetchSuggestions, onSelect, placeholder = 'Search...' }) {
  const inputId = useId();
  const listboxId = useId();

  const [query, setQuery] = useState('');
  const [items, setItems] = useState([]);
  const [isOpen, setIsOpen] = useState(false);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);
  const [activeIndex, setActiveIndex] = useState(-1);

  const cacheRef = useRef(new Map());
  const requestIdRef = useRef(0);
  const containerRef = useRef(null);

  // Close on outside click
  useEffect(() => {
    const onDocClick = (e) => {
      if (!containerRef.current?.contains(e.target)) {
        setIsOpen(false);
      }
    };
    document.addEventListener('mousedown', onDocClick);
    return () => document.removeEventListener('mousedown', onDocClick);
  }, []);

  // Debounced async search with AbortController & cache
  useEffect(() => {
    const trimmed = query.trim();
    if (!trimmed) {
      setItems([]);
      setIsLoading(false);
      setError(null);
      setActiveIndex(-1);
      return;
    }

    if (cacheRef.current.has(trimmed)) {
      setItems(cacheRef.current.get(trimmed));
      setIsLoading(false);
      setError(null);
      setIsOpen(true);
      return;
    }

    const controller = new AbortController();
    const currentReqId = ++requestIdRef.current;

    const timer = setTimeout(async () => {
      setIsLoading(true);
      setError(null);
      try {
        const results = await fetchSuggestions(trimmed, { signal: controller.signal });
        if (currentReqId !== requestIdRef.current) return; // Ignore stale response
        cacheRef.current.set(trimmed, results);
        setItems(results);
        setActiveIndex(-1);
        setIsOpen(true);
      } catch (err) {
        if (err.name === 'AbortError' || currentReqId !== requestIdRef.current) return;
        setError('Failed to load suggestions');
        setItems([]);
      } finally {
        if (currentReqId === requestIdRef.current) setIsLoading(false);
      }
    }, 250);

    return () => {
      clearTimeout(timer);
      controller.abort();
    };
  }, [query, fetchSuggestions]);

  const handleSelect = (item) => {
    setQuery(item.label);
    setIsOpen(false);
    setActiveIndex(-1);
    onSelect?.(item);
  };

  const handleKeyDown = (e) => {
    if (!isOpen && (e.key === 'ArrowDown' || e.key === 'ArrowUp')) {
      setIsOpen(true);
      return;
    }
    if (e.key === 'ArrowDown') {
      e.preventDefault();
      setActiveIndex((prev) => (prev + 1) % Math.max(items.length, 1));
    } else if (e.key === 'ArrowUp') {
      e.preventDefault();
      setActiveIndex((prev) => (prev <= 0 ? items.length - 1 : prev - 1));
    } else if (e.key === 'Enter' && activeIndex >= 0 && items[activeIndex]) {
      e.preventDefault();
      handleSelect(items[activeIndex]);
    } else if (e.key === 'Escape') {
      setIsOpen(false);
      setActiveIndex(-1);
    }
  };

  return (
    <div ref={containerRef} style={{ position: 'relative', width: 320 }}>
      <input
        id={inputId}
        role="combobox"
        aria-expanded={isOpen}
        aria-controls={listboxId}
        aria-autocomplete="list"
        aria-activedescendant={activeIndex >= 0 ? `${listboxId}-${activeIndex}` : undefined}
        type="text"
        value={query}
        placeholder={placeholder}
        onChange={(e) => setQuery(e.target.value)}
        onFocus={() => items.length > 0 && setIsOpen(true)}
        onKeyDown={handleKeyDown}
        style={{ width: '100%', padding: '8px 12px', boxSizing: 'border-box' }}
      />

      {isOpen && (
        <ul
          id={listboxId}
          role="listbox"
          style={{
            position: 'absolute',
            top: '100%',
            left: 0,
            right: 0,
            margin: 0,
            padding: 0,
            listStyle: 'none',
            border: '1px solid #d1d5db',
            background: '#fff',
            maxHeight: 240,
            overflowY: 'auto',
            zIndex: 20,
          }}
        >
          {isLoading && <li style={{ padding: 8, color: '#6b7280' }}>Loading...</li>}
          {!isLoading && error && <li style={{ padding: 8, color: '#dc2626' }}>{error}</li>}
          {!isLoading && !error && items.length === 0 && (
            <li style={{ padding: 8, color: '#6b7280' }}>No results found</li>
          )}
          {!isLoading &&
            !error &&
            items.map((item, idx) => (
              <li
                key={item.id}
                id={`${listboxId}-${idx}`}
                role="option"
                aria-selected={idx === activeIndex}
                onMouseEnter={() => setActiveIndex(idx)}
                onMouseDown={(e) => {
                  e.preventDefault(); // Prevent input blur before selection
                  handleSelect(item);
                }}
                style={{
                  padding: '8px 12px',
                  cursor: 'pointer',
                  background: idx === activeIndex ? '#eff6ff' : 'transparent',
                }}
              >
                {item.label}
              </li>
            ))}
        </ul>
      )}
    </div>
  );
}
```

---

### 4.2 Virtual List (Fixed & Variable Height Windowing)

Supports fixed-height ($O(1)$ math) and variable-height (prefix-sum offsets + binary search) with configurable overscan and GPU-friendly `translateY` positioning.

```jsx
import React, { useMemo, useRef, useState } from 'react';

function findStartIndex(offsets, scrollTop) {
  let lo = 0;
  let hi = offsets.length - 1;
  while (lo < hi) {
    const mid = (lo + hi) >> 1;
    if (offsets[mid + 1] <= scrollTop) lo = mid + 1;
    else hi = mid;
  }
  return lo;
}

export function VirtualList({
  items,
  height = 400,
  itemHeight = 48, // number for fixed height, or (item, index) => number for variable height
  overscan = 5,
  renderItem,
}) {
  const [scrollTop, setScrollTop] = useState(0);
  const rafRef = useRef(null);

  const isVariable = typeof itemHeight === 'function';

  // Build prefix sums once per items change for O(log n) variable-height lookups
  const { offsets, totalHeight } = useMemo(() => {
    if (!isVariable) {
      return { offsets: null, totalHeight: items.length * itemHeight };
    }
    const prefix = new Array(items.length + 1);
    prefix[0] = 0;
    for (let i = 0; i < items.length; i++) {
      prefix[i + 1] = prefix[i] + itemHeight(items[i], i);
    }
    return { offsets: prefix, totalHeight: prefix[items.length] };
  }, [items, itemHeight, isVariable]);

  let startIndex = 0;
  let endIndex = items.length - 1;

  if (!isVariable) {
    startIndex = Math.max(0, Math.floor(scrollTop / itemHeight) - overscan);
    endIndex = Math.min(items.length - 1, Math.ceil((scrollTop + height) / itemHeight) + overscan);
  } else if (items.length > 0) {
    const rawStart = findStartIndex(offsets, scrollTop);
    startIndex = Math.max(0, rawStart - overscan);
    let idx = rawStart;
    while (idx < items.length && offsets[idx] < scrollTop + height) idx++;
    endIndex = Math.min(items.length - 1, idx + overscan);
  }

  const visibleItems = [];
  for (let i = startIndex; i <= endIndex; i++) {
    const top = isVariable ? offsets[i] : i * itemHeight;
    const rowHeight = isVariable ? offsets[i + 1] - offsets[i] : itemHeight;
    visibleItems.push(
      <div
        key={items[i]?.id ?? i}
        style={{
          position: 'absolute',
          top: 0,
          left: 0,
          right: 0,
          height: rowHeight,
          transform: `translateY(${top}px)`,
        }}
      >
        {renderItem(items[i], i)}
      </div>
    );
  }

  const handleScroll = (e) => {
    const nextTop = e.currentTarget.scrollTop;
    if (rafRef.current) cancelAnimationFrame(rafRef.current);
    rafRef.current = requestAnimationFrame(() => setScrollTop(nextTop));
  };

  return (
    <div
      onScroll={handleScroll}
      style={{ height, overflowY: 'auto', position: 'relative', willChange: 'transform' }}
    >
      <div style={{ height: totalHeight, position: 'relative' }}>{visibleItems}</div>
    </div>
  );
}
```

**Interview Talking Point:** Using `transform: translateY()` avoids triggering layout recalculations on every scroll tick, and `requestAnimationFrame` coalesces high-frequency scroll events to display refresh rate.

---

### 4.3 Nested Comments Thread (Normalized State)

Uses normalized `{ byId, rootIds }` state so replying, editing, deleting, and collapsing any deeply nested comment is $O(1)$ without deep recursive cloning.

```jsx
import React, { useState } from 'react';

const initialState = {
  rootIds: ['c1'],
  byId: {
    c1: {
      id: 'c1',
      author: 'Alex',
      text: 'Normalized state makes recursive trees effortless.',
      parentId: null,
      childrenIds: ['c2'],
      collapsed: false,
      deleted: false,
    },
    c2: {
      id: 'c2',
      author: 'Sam',
      text: 'Agreed! O(1) edits and replies without cloning the whole tree.',
      parentId: 'c1',
      childrenIds: [],
      collapsed: false,
      deleted: false,
    },
  },
};

function CommentNode({ id, byId, onReply, onEdit, onDelete, onToggleCollapse, depth = 0 }) {
  const comment = byId[id];
  const [replyOpen, setReplyOpen] = useState(false);
  const [replyText, setReplyText] = useState('');
  const [isEditing, setIsEditing] = useState(false);
  const [editText, setEditText] = useState(comment?.text ?? '');

  if (!comment) return null;

  return (
    <div style={{ marginLeft: depth > 0 ? 24 : 0, borderLeft: depth > 0 ? '2px solid #e5e7eb' : 'none', paddingLeft: depth > 0 ? 12 : 0, marginTop: 10 }}>
      <div style={{ fontSize: 13, fontWeight: 600 }}>
        {comment.deleted ? '[deleted]' : comment.author}
        <button type="button" onClick={() => onToggleCollapse(id)} style={{ marginLeft: 8, fontSize: 11 }}>
          {comment.collapsed ? `[+ ${comment.childrenIds.length}]` : '[-]'}
        </button>
      </div>

      {!comment.collapsed && (
        <>
          {isEditing ? (
            <div style={{ marginTop: 4 }}>
              <input value={editText} onChange={(e) => setEditText(e.target.value)} />
              <button
                type="button"
                onClick={() => {
                  onEdit(id, editText.trim());
                  setIsEditing(false);
                }}
              >
                Save
              </button>
              <button type="button" onClick={() => setIsEditing(false)}>Cancel</button>
            </div>
          ) : (
            <p style={{ margin: '4px 0', color: comment.deleted ? '#9ca3af' : '#111827' }}>
              {comment.deleted ? 'Comment deleted.' : comment.text}
            </p>
          )}

          {!comment.deleted && (
            <div style={{ display: 'flex', gap: 8, fontSize: 12 }}>
              <button type="button" onClick={() => setReplyOpen((v) => !v)}>Reply</button>
              <button type="button" onClick={() => setIsEditing(true)}>Edit</button>
              <button type="button" onClick={() => onDelete(id)}>Delete</button>
            </div>
          )}

          {replyOpen && (
            <div style={{ marginTop: 6 }}>
              <input
                value={replyText}
                placeholder="Write a reply..."
                onChange={(e) => setReplyText(e.target.value)}
              />
              <button
                type="button"
                onClick={() => {
                  if (!replyText.trim()) return;
                  onReply(id, replyText.trim());
                  setReplyText('');
                  setReplyOpen(false);
                }}
              >
                Post
              </button>
            </div>
          )}

          {comment.childrenIds.map((childId) => (
            <CommentNode
              key={childId}
              id={childId}
              byId={byId}
              depth={depth + 1}
              onReply={onReply}
              onEdit={onEdit}
              onDelete={onDelete}
              onToggleCollapse={onToggleCollapse}
            />
          ))}
        </>
      )}
    </div>
  );
}

export function CommentsThread() {
  const [state, setState] = useState(initialState);

  const onReply = (parentId, text) => {
    const newId = `c_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
    setState((prev) => ({
      ...prev,
      byId: {
        ...prev.byId,
        [newId]: { id: newId, author: 'You', text, parentId, childrenIds: [], collapsed: false, deleted: false },
        [parentId]: {
          ...prev.byId[parentId],
          collapsed: false,
          childrenIds: [...prev.byId[parentId].childrenIds, newId],
        },
      },
    }));
  };

  const onEdit = (id, text) => {
    if (!text) return;
    setState((prev) => ({
      ...prev,
      byId: { ...prev.byId, [id]: { ...prev.byId[id], text } },
    }));
  };

  // Soft-delete preserves child replies cleanly (like Reddit/HN)
  const onDelete = (id) => {
    setState((prev) => ({
      ...prev,
      byId: { ...prev.byId, [id]: { ...prev.byId[id], deleted: true, text: '' } },
    }));
  };

  const onToggleCollapse = (id) => {
    setState((prev) => ({
      ...prev,
      byId: { ...prev.byId, [id]: { ...prev.byId[id], collapsed: !prev.byId[id].collapsed } },
    }));
  };

  return (
    <div>
      {state.rootIds.map((id) => (
        <CommentNode
          key={id}
          id={id}
          byId={state.byId}
          onReply={onReply}
          onEdit={onEdit}
          onDelete={onDelete}
          onToggleCollapse={onToggleCollapse}
        />
      ))}
    </div>
  );
}
```

---

### 4.4 Multi-Select Data Table

Features: global search, column sorting (`asc`/`desc`), category filter, pagination, indeterminate select-all header checkbox, and bulk action toolbar.

```jsx
import React, { useMemo, useState } from 'react';

export function DataTable({ rows, columns, pageSize = 5, onBulkDelete }) {
  const [search, setSearch] = useState('');
  const [sort, setSort] = useState({ key: null, dir: 'asc' });
  const [page, setPage] = useState(1);
  const [selectedIds, setSelectedIds] = useState(() => new Set());

  const filtered = useMemo(() => {
    const q = search.trim().toLowerCase();
    if (!q) return rows;
    return rows.filter((row) =>
      columns.some((col) => String(row[col.key] ?? '').toLowerCase().includes(q))
    );
  }, [rows, columns, search]);

  const sorted = useMemo(() => {
    if (!sort.key) return filtered;
    const copy = [...filtered];
    copy.sort((a, b) => {
      const va = a[sort.key];
      const vb = b[sort.key];
      if (va === vb) return 0;
      const cmp = typeof va === 'number' && typeof vb === 'number' ? va - vb : String(va).localeCompare(String(vb));
      return sort.dir === 'asc' ? cmp : -cmp;
    });
    return copy;
  }, [filtered, sort]);

  const totalPages = Math.max(1, Math.ceil(sorted.length / pageSize));
  const safePage = Math.min(page, totalPages);
  const pageRows = sorted.slice((safePage - 1) * pageSize, safePage * pageSize);

  const allPageSelected = pageRows.length > 0 && pageRows.every((r) => selectedIds.has(r.id));
  const somePageSelected = pageRows.some((r) => selectedIds.has(r.id));

  const toggleSort = (key) => {
    setSort((prev) =>
      prev.key === key ? { key, dir: prev.dir === 'asc' ? 'desc' : 'asc' } : { key, dir: 'asc' }
    );
  };

  const toggleRow = (id) => {
    setSelectedIds((prev) => {
      const next = new Set(prev);
      if (next.has(id)) next.delete(id);
      else next.add(id);
      return next;
    });
  };

  const toggleAllOnPage = () => {
    setSelectedIds((prev) => {
      const next = new Set(prev);
      if (allPageSelected) pageRows.forEach((r) => next.delete(r.id));
      else pageRows.forEach((r) => next.add(r.id));
      return next;
    });
  };

  return (
    <div>
      <div style={{ display: 'flex', justifyContent: 'space-between', marginBottom: 8 }}>
        <input
          value={search}
          placeholder="Search rows..."
          onChange={(e) => {
            setSearch(e.target.value);
            setPage(1);
          }}
        />
        {selectedIds.size > 0 && (
          <button
            type="button"
            onClick={() => {
              onBulkDelete?.(Array.from(selectedIds));
              setSelectedIds(new Set());
            }}
          >
            Delete Selected ({selectedIds.size})
          </button>
        )}
      </div>

      <table style={{ width: '100%', borderCollapse: 'collapse' }}>
        <thead>
          <tr>
            <th>
              <input
                type="checkbox"
                checked={allPageSelected}
                ref={(el) => {
                  if (el) el.indeterminate = !allPageSelected && somePageSelected;
                }}
                onChange={toggleAllOnPage}
                aria-label="Select all rows on current page"
              />
            </th>
            {columns.map((col) => (
              <th
                key={col.key}
                aria-sort={sort.key === col.key ? (sort.dir === 'asc' ? 'ascending' : 'descending') : 'none'}
                style={{ cursor: col.sortable ? 'pointer' : 'default', textAlign: 'left' }}
                onClick={() => col.sortable && toggleSort(col.key)}
              >
                {col.label}
                {sort.key === col.key ? (sort.dir === 'asc' ? ' ▲' : ' ▼') : ''}
              </th>
            ))}
          </tr>
        </thead>
        <tbody>
          {pageRows.length === 0 ? (
            <tr>
              <td colSpan={columns.length + 1} style={{ textAlign: 'center', padding: 16 }}>
                No matching rows
              </td>
            </tr>
          ) : (
            pageRows.map((row) => (
              <tr key={row.id}>
                <td>
                  <input
                    type="checkbox"
                    checked={selectedIds.has(row.id)}
                    onChange={() => toggleRow(row.id)}
                    aria-label={`Select row ${row.id}`}
                  />
                </td>
                {columns.map((col) => (
                  <td key={col.key}>{row[col.key]}</td>
                ))}
              </tr>
            ))
          )}
        </tbody>
      </table>

      <div style={{ display: 'flex', gap: 8, marginTop: 8, alignItems: 'center' }}>
        <button type="button" disabled={safePage <= 1} onClick={() => setPage((p) => p - 1)}>Prev</button>
        <span>Page {safePage} / {totalPages}</span>
        <button type="button" disabled={safePage >= totalPages} onClick={() => setPage((p) => p + 1)}>Next</button>
      </div>
    </div>
  );
}
```

---

### 4.5 File Explorer Tree

Recursive folder/file tree supporting expand/collapse, inline create (file/folder), inline rename, and delete with immutable updates.

```jsx
import React, { useState } from 'react';

function updateNode(node, targetId, updater) {
  if (node.id === targetId) return updater(node);
  if (!node.children) return node;
  return { ...node, children: node.children.map((child) => updateNode(child, targetId, updater)) };
}

function deleteNode(node, targetId) {
  if (!node.children) return node;
  return {
    ...node,
    children: node.children
      .filter((child) => child.id !== targetId)
      .map((child) => deleteNode(child, targetId)),
  };
}

function TreeNode({ node, onCreate, onRename, onDelete, depth = 0 }) {
  const [expanded, setExpanded] = useState(depth === 0);
  const [creatingType, setCreatingType] = useState(null); // 'file' | 'folder' | null
  const [newName, setNewName] = useState('');
  const [isRenaming, setIsRenaming] = useState(false);
  const [renameVal, setRenameVal] = useState(node.name);

  const isFolder = node.type === 'folder';

  return (
    <div style={{ marginLeft: depth * 16 }}>
      <div style={{ display: 'flex', alignItems: 'center', gap: 6, padding: '2px 0' }}>
        {isFolder ? (
          <button type="button" onClick={() => setExpanded((v) => !v)} aria-expanded={expanded}>
            {expanded ? '▾' : '▸'}
          </button>
        ) : (
          <span style={{ width: 18 }} />
        )}

        {isRenaming ? (
          <input
            autoFocus
            value={renameVal}
            onChange={(e) => setRenameVal(e.target.value)}
            onBlur={() => {
              if (renameVal.trim()) onRename(node.id, renameVal.trim());
              setIsRenaming(false);
            }}
            onKeyDown={(e) => {
              if (e.key === 'Enter' && renameVal.trim()) {
                onRename(node.id, renameVal.trim());
                setIsRenaming(false);
              } else if (e.key === 'Escape') {
                setRenameVal(node.name);
                setIsRenaming(false);
              }
            }}
          />
        ) : (
          <span>{isFolder ? '📁' : '📄'} {node.name}</span>
        )}

        {isFolder && (
          <>
            <button type="button" onClick={() => { setExpanded(true); setCreatingType('file'); }}>+File</button>
            <button type="button" onClick={() => { setExpanded(true); setCreatingType('folder'); }}>+Dir</button>
          </>
        )}
        <button type="button" onClick={() => setIsRenaming(true)}>Rename</button>
        {depth > 0 && <button type="button" onClick={() => onDelete(node.id)}>Delete</button>}
      </div>

      {isFolder && expanded && (
        <div>
          {creatingType && (
            <div style={{ marginLeft: 24 }}>
              <input
                autoFocus
                placeholder={`New ${creatingType}...`}
                value={newName}
                onChange={(e) => setNewName(e.target.value)}
                onKeyDown={(e) => {
                  if (e.key === 'Enter' && newName.trim()) {
                    onCreate(node.id, newName.trim(), creatingType);
                    setNewName('');
                    setCreatingType(null);
                  } else if (e.key === 'Escape') {
                    setNewName('');
                    setCreatingType(null);
                  }
                }}
              />
            </div>
          )}
          {(node.children ?? []).map((child) => (
            <TreeNode
              key={child.id}
              node={child}
              depth={depth + 1}
              onCreate={onCreate}
              onRename={onRename}
              onDelete={onDelete}
            />
          ))}
        </div>
      )}
    </div>
  );
}

export function FileExplorer({ initialTree }) {
  const [tree, setTree] = useState(initialTree);

  const onCreate = (parentId, name, type) => {
    const child = {
      id: `${type}_${Date.now()}`,
      name,
      type,
      ...(type === 'folder' ? { children: [] } : {}),
    };
    setTree((prev) =>
      updateNode(prev, parentId, (folder) => ({
        ...folder,
        children: [...(folder.children ?? []), child],
      }))
    );
  };

  const onRename = (id, name) => {
    setTree((prev) => updateNode(prev, id, (node) => ({ ...node, name })));
  };

  const onDelete = (id) => {
    setTree((prev) => deleteNode(prev, id));
  };

  return <TreeNode node={tree} onCreate={onCreate} onRename={onRename} onDelete={onDelete} />;
}
```

---

### 4.6 Toast Notification System

Features: Context provider, max visible queue cap, auto-dismiss with **pause-on-hover**, React Portal rendering, and `aria-live="polite"` accessibility region.

```jsx
import React, { createContext, useCallback, useContext, useEffect, useRef, useState } from 'react';
import { createPortal } from 'react-dom';

const ToastContext = createContext(null);

function ToastItem({ toast, onDismiss }) {
  const remainingRef = useRef(toast.duration);
  const startRef = useRef(Date.now());
  const timerRef = useRef(null);

  const startTimer = useCallback(() => {
    startRef.current = Date.now();
    timerRef.current = setTimeout(() => onDismiss(toast.id), remainingRef.current);
  }, [toast.id, onDismiss]);

  const pauseTimer = () => {
    clearTimeout(timerRef.current);
    remainingRef.current = Math.max(0, remainingRef.current - (Date.now() - startRef.current));
  };

  useEffect(() => {
    if (toast.duration > 0) startTimer();
    return () => clearTimeout(timerRef.current);
  }, [toast.duration, startTimer]);

  return (
    <div
      role={toast.type === 'error' ? 'alert' : 'status'}
      onMouseEnter={pauseTimer}
      onMouseLeave={() => toast.duration > 0 && startTimer()}
      style={{
        display: 'flex',
        justifyContent: 'space-between',
        alignItems: 'center',
        gap: 12,
        padding: '10px 14px',
        borderRadius: 6,
        background: toast.type === 'error' ? '#dc2626' : '#111827',
        color: '#fff',
        boxShadow: '0 4px 12px rgba(0,0,0,0.18)',
        minWidth: 260,
      }}
    >
      <span>{toast.message}</span>
      <button type="button" onClick={() => onDismiss(toast.id)} aria-label="Dismiss notification" style={{ color: '#fff', background: 'none', border: 'none', cursor: 'pointer' }}>
        ✕
      </button>
    </div>
  );
}

export function ToastProvider({ children, maxToasts = 5 }) {
  const [toasts, setToasts] = useState([]);

  const dismiss = useCallback((id) => {
    setToasts((prev) => prev.filter((t) => t.id !== id));
  }, []);

  const push = useCallback(
    (message, { type = 'info', duration = 4000 } = {}) => {
      const id = `t_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;
      setToasts((prev) => [...prev.slice(-(maxToasts - 1)), { id, message, type, duration }]);
      return id;
    },
    [maxToasts]
  );

  return (
    <ToastContext.Provider value={{ push, dismiss }}>
      {children}
      {typeof document !== 'undefined' &&
        createPortal(
          <div
            aria-live="polite"
            style={{ position: 'fixed', top: 16, right: 16, display: 'flex', flexDirection: 'column', gap: 8, zIndex: 9999 }}
          >
            {toasts.map((toast) => (
              <ToastItem key={toast.id} toast={toast} onDismiss={dismiss} />
            ))}
          </div>,
          document.body
        )}
    </ToastContext.Provider>
  );
}

export function useToast() {
  const ctx = useContext(ToastContext);
  if (!ctx) throw new Error('useToast must be used within ToastProvider');
  return ctx;
}
```

---

### 4.7 Kanban Board (DnD + Keyboard Fallback)

Normalized board state (`columns` + `tasks` map), HTML5 drag-and-drop across columns, **plus** explicit keyboard-accessible `←` / `→` move buttons so drag-and-drop is never the only interaction path.

```jsx
import React, { useState } from 'react';

const initialBoard = {
  columnOrder: ['todo', 'inprogress', 'done'],
  columns: {
    todo: { id: 'todo', title: 'To Do', taskIds: ['t1', 't2'] },
    inprogress: { id: 'inprogress', title: 'In Progress', taskIds: ['t3'] },
    done: { id: 'done', title: 'Done', taskIds: [] },
  },
  tasks: {
    t1: { id: 't1', title: 'Design API contract' },
    t2: { id: 't2', title: 'Add keyboard navigation' },
    t3: { id: 't3', title: 'Build Kanban board' },
  },
};

export function KanbanBoard() {
  const [board, setBoard] = useState(initialBoard);
  const [dragged, setDragged] = useState(null); // { taskId, fromColId }

  const moveTask = (taskId, fromColId, toColId, targetIndex = null) => {
    setBoard((prev) => {
      const fromIds = prev.columns[fromColId].taskIds.filter((id) => id !== taskId);
      const toIds =
        fromColId === toColId ? [...fromIds] : [...prev.columns[toColId].taskIds.filter((id) => id !== taskId)];

      if (targetIndex === null || targetIndex > toIds.length) toIds.push(taskId);
      else toIds.splice(targetIndex, 0, taskId);

      return {
        ...prev,
        columns: {
          ...prev.columns,
          [fromColId]: { ...prev.columns[fromColId], taskIds: fromIds },
          [toColId]: { ...prev.columns[toColId], taskIds: toIds },
        },
      };
    });
  };

  const shiftColumn = (taskId, fromColId, delta) => {
    const colIdx = board.columnOrder.indexOf(fromColId);
    const nextColId = board.columnOrder[colIdx + delta];
    if (nextColId) moveTask(taskId, fromColId, nextColId);
  };

  return (
    <div style={{ display: 'flex', gap: 16, alignItems: 'flex-start' }}>
      {board.columnOrder.map((colId, colIdx) => {
        const col = board.columns[colId];
        return (
          <section
            key={col.id}
            aria-label={col.title}
            onDragOver={(e) => e.preventDefault()}
            onDrop={() => {
              if (dragged) {
                moveTask(dragged.taskId, dragged.fromColId, col.id);
                setDragged(null);
              }
            }}
            style={{ width: 260, background: '#f3f4f6', borderRadius: 8, padding: 12, minHeight: 200 }}
          >
            <h3 style={{ marginTop: 0 }}>{col.title} ({col.taskIds.length})</h3>
            <div style={{ display: 'flex', flexDirection: 'column', gap: 8 }}>
              {col.taskIds.map((taskId, taskIdx) => {
                const task = board.tasks[taskId];
                return (
                  <div
                    key={task.id}
                    draggable
                    onDragStart={() => setDragged({ taskId: task.id, fromColId: col.id })}
                    onDragOver={(e) => e.preventDefault()}
                    onDrop={(e) => {
                      e.stopPropagation();
                      if (dragged) {
                        moveTask(dragged.taskId, dragged.fromColId, col.id, taskIdx);
                        setDragged(null);
                      }
                    }}
                    style={{ background: '#fff', padding: 10, borderRadius: 6, boxShadow: '0 1px 2px rgba(0,0,0,0.08)', cursor: 'grab' }}
                  >
                    <div>{task.title}</div>
                    <div style={{ display: 'flex', gap: 6, marginTop: 6 }}>
                      <button
                        type="button"
                        disabled={colIdx === 0}
                        aria-label={`Move ${task.title} left`}
                        onClick={() => shiftColumn(task.id, col.id, -1)}
                      >
                        ←
                      </button>
                      <button
                        type="button"
                        disabled={colIdx === board.columnOrder.length - 1}
                        aria-label={`Move ${task.title} right`}
                        onClick={() => shiftColumn(task.id, col.id, 1)}
                      >
                        →
                      </button>
                    </div>
                  </div>
                );
              })}
            </div>
          </section>
        );
      })}
    </div>
  );
}
```

---

## Part 5: Quick Revision Matrix & Common Rejection Mistakes

### 5.1 Quick Revision Matrix

| Problem | Core Trick | Time / Space | Top Interview Gotcha |
| :--- | :--- | :--- | :--- |
| `MyPromise` | State machine + `queueMicrotask` + `resolvePromise` | $O(1)$ per `then` | Read `x.then` once; detect `promise2 === x` cycle |
| `Promise.all` / `allSettled` | Index-assigned result array + remaining counter | $O(n)$ / $O(n)$ | Never `push()` — completion order ≠ input order |
| `Promise.any` | Counter of rejections → `AggregateError` | $O(n)$ / $O(n)$ | Empty iterable must reject with `AggregateError` |
| `mapLimit` / `asyncPool` | Shared `nextIndex++` cursor across `limit` workers | $O(n)$ / $O(n)$ | Limit must be ≥ 1; avoid rebuilding race array |
| Retry + Backoff + Abort | Full jitter + `AbortSignal` listener on `sleep` | $O(\text{retries})$ / $O(1)$ | Never retry `AbortError` or non-retryable 4xx |
| `composeAsync` | Recursive `dispatch(i)` + `lastIndex` guard | $O(m)$ / $O(m)$ | Reject if a middleware calls `next()` twice |
| SWR Cache + Dedup | `cache` Map + `inFlight` Promise Map | $O(1)$ / $O(k)$ | Delete from `inFlight` inside `.finally()` |
| Token Bucket / Sliding Window | Lazy elapsed refill / timestamp eviction | $O(1)$ vs $O(w)$ | Handle `cost > capacity` cleanly |
| DAG Task Scheduler | Kahn's topological sort (`inDegree` + `ready`) | $O(V+E)$ / $O(V+E)$ | Detect cycles when `ready.length === 0 && running === 0` |
| `debounce` / `throttle` | Timer + saved `lastArgs`/`lastThis` | $O(1)$ / $O(1)$ | Single call with `leading+trailing` must not double-fire |
| `deepClone` | `WeakMap` + `Reflect.ownKeys` + built-in branches | $O(n)$ / $O(n)$ | Set clone in `WeakMap` *before* recursing into children |
| `deepEqual` | `Object.is` + `WeakMap` cycle guard + prototype check | $O(n)$ / $O(n)$ | `NaN === NaN` is true; `+0` vs `-0` via `Object.is` |
| `unflattenObject` / `set` | Split path + prototype-pollution guard | $O(p)$ / $O(p)$ | Block `__proto__`, `constructor`, `prototype` |
| `curry` (placeholder) | Collect args until `fn.length` filled without holes | $O(k)$ / $O(k)$ | Don't mutate original `args` across partial invocations |
| `memoize` | `Map` insertion order for $O(1)$ LRU + TTL | $O(1)$ / $O(c)$ | Delete + re-set key on hit to refresh recency |
| `EventEmitter` | `Map<event, Set>` + snapshot copy on `emit` | $O(l)$ emit / $O(l)$ | Attach `_original` so `off()` removes `once()` listeners |
| Custom `JSON.stringify` | Ancestor `Set` deleted in `finally` | $O(n)$ / $O(n)$ | Shared sibling object (DAG) is NOT a circular reference |
| `createStore` | Listener `Set` + selector equality check | $O(l)$ / $O(1)$ | Pair with `useSyncExternalStore` to prevent tearing |
| `findCorrespondingNode` | Walk up recording `childNodes` index, then replay | $O(h)$ / $O(h)$ | Use `childNodes` instead of `children` for text nodes |
| Mini SPA Router | Compiled param regex + `pushState` + `popstate` | $O(r)$ / $O(r)$ | `pushState` does NOT fire `popstate` |
| Autocomplete | Debounce + `AbortController` + request ID ref | $O(k)$ cache | Use `onMouseDown` (`preventDefault`) before input blur |
| Virtual List | Prefix-sum offsets + binary search + `translateY` | $O(\log n)$ / $O(n)$ | Use `requestAnimationFrame` on scroll handlers |
| Nested Comments | Normalized `{ byId, rootIds }` + soft delete | $O(1)$ edit | Don't deeply clone tree on every keystroke or reply |
| Data Table | Derived `useMemo` filter → sort → paginate | $O(n \log n)$ | Reset `page = 1` when search/filter narrows results |
| Toast System | Portal + `aria-live="polite"` + remaining timer ref | $O(1)$ push | Track elapsed time so pause/resume preserves duration |
| Kanban Board | Normalized columns/tasks + DnD + arrow buttons | $O(n)$ move | `e.stopPropagation()` on card `onDrop` vs column `onDrop` |

### 5.2 Common Rejection Mistakes

1. **Jumping straight into coding** without clarifying scope, API shape, or edge cases in the first 3–5 minutes.
2. **Race conditions in async UI** — forgetting `AbortController` or a monotonic `requestIdRef` in typeahead/search.
3. **Storing derived state in `useState`** — syncing `filteredRows` or `selectedCount` inside `useEffect` instead of computing via `useMemo`.
4. **Mutating state directly** — `push`/`splice` on React state arrays or mutating nested tree nodes instead of immutable updates.
5. **Forgetting cleanup** — leaking `setTimeout`, `IntersectionObserver`, `window` event listeners, or `popstate` handlers on unmount.
6. **Zero keyboard/ARIA support** — building comboboxes, modals, tables, and Kanban boards that only work with a mouse.
7. **Over-engineering before MVP works** — spending 25 minutes setting up Redux or custom hooks while the core UI still crashes.

---

# Crack the Interview: 2025–2026 Deep Research Expansion

> **Why this expansion exists:** Senior/Staff frontend and full-stack machine coding rounds in 2025–2026 rarely ask trivia. Interviewers want **leak-free hooks, race-condition safety, clean state boundaries, keyboard/ARIA accessibility, and production browser APIs** (`IntersectionObserver`, `sendBeacon`, `URLSearchParams`, `visibilitychange`, WebSockets). Every solution below is runnable, concise, and annotated with the exact edge cases that separate **Strong Hire** from **No Hire**.

---

## Expansion Part 1: 10 Additional High-Frequency Solved Problems

### E1. Undo / Redo History Stack (`useHistory` Hook)
- **Difficulty:** Medium | **Pattern:** Immutable Past / Present / Future State Machine
- **Intuition:** Keep `{ past, present, future }` in a single `useState` so updates are atomic (never out-of-sync across three separate states). Pushing a new value appends `present` to `past`, caps `past` to `maxHistory`, and clears `future`. Support functional updaters (`set(prev => ...)`), optional equality check to skip no-ops, and keyboard shortcuts (`Cmd/Ctrl+Z`, `Cmd/Ctrl+Shift+Z`).

```jsx
import { useCallback, useEffect, useState } from "react";

export function useHistory(initialValue, { maxHistory = 50, enableShortcuts = false } = {}) {
  const [state, setState] = useState({
    past: [],
    present: initialValue,
    future: [],
  });

  const set = useCallback(
    (nextOrFn) => {
      setState((curr) => {
        const next = typeof nextOrFn === "function" ? nextOrFn(curr.present) : nextOrFn;
        if (Object.is(next, curr.present)) return curr; // skip no-op
        const past =
          curr.past.length >= maxHistory
            ? [...curr.past.slice(curr.past.length - maxHistory + 1), curr.present]
            : [...curr.past, curr.present];
        return { past, present: next, future: [] };
      });
    },
    [maxHistory]
  );

  const undo = useCallback(() => {
    setState((curr) => {
      if (curr.past.length === 0) return curr;
      const previous = curr.past[curr.past.length - 1];
      return {
        past: curr.past.slice(0, -1),
        present: previous,
        future: [curr.present, ...curr.future],
      };
    });
  }, []);

  const redo = useCallback(() => {
    setState((curr) => {
      if (curr.future.length === 0) return curr;
      const [next, ...rest] = curr.future;
      return {
        past: [...curr.past, curr.present],
        present: next,
        future: rest,
      };
    });
  }, []);

  const reset = useCallback((value = initialValue) => {
    setState({ past: [], present: value, future: [] });
  }, [initialValue]);

  useEffect(() => {
    if (!enableShortcuts) return;
    const onKeyDown = (e) => {
      const mod = e.metaKey || e.ctrlKey;
      if (!mod || e.key.toLowerCase() !== "z") return;
      e.preventDefault();
      if (e.shiftKey) redo();
      else undo();
    };
    window.addEventListener("keydown", onKeyDown);
    return () => window.removeEventListener("keydown", onKeyDown);
  }, [enableShortcuts, undo, redo]);

  return {
    value: state.present,
    set,
    undo,
    redo,
    reset,
    canUndo: state.past.length > 0,
    canRedo: state.future.length > 0,
  };
}
```
- **Complexity:** `set` / `undo` / `redo`: $O(H)$ array copy (for small bounded $H$); Space $O(H \cdot S)$ where $S$ is snapshot size.
- **Edge Cases:** Calling `undo()` when `past` is empty; calling `set()` with same value (`Object.is` skips duplicate entry); clearing `future` after branching history; unbounded memory leak if `maxHistory` isn't enforced.
- **Follow-Up:** For huge documents (canvas/rich text), store **reversible patches/diffs (commands)** instead of full snapshots, or group rapid keystrokes inside a `300ms` transaction window.

### E2. Infinite Scroll with `IntersectionObserver` + Sentinel
- **Difficulty:** Medium | **Pattern:** Viewport Sentinel + In-Flight Guard + Error Retry
- **Intuition:** Never attach raw `scroll` math to fetch pages. Place a tiny sentinel `<div ref={sentinelRef} />` below the list and observe it with `rootMargin: "200px"` so the next page preloads just before the user hits the bottom. Guard with `inFlightRef` to prevent duplicate requests in React StrictMode or fast scrolling.

```jsx
import { useCallback, useEffect, useRef, useState } from "react";

export function InfiniteFeed({ fetchPage, pageSize = 20 }) {
  const [items, setItems] = useState([]);
  const [cursor, setCursor] = useState(null);
  const [hasMore, setHasMore] = useState(true);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const sentinelRef = useRef(null);
  const inFlightRef = useRef(false);

  const loadMore = useCallback(async () => {
    if (inFlightRef.current || !hasMore) return;
    inFlightRef.current = true;
    setLoading(true);
    setError(null);
    try {
      const res = await fetchPage({ cursor, limit: pageSize });
      setItems((prev) => [...prev, ...res.items]);
      setCursor(res.nextCursor);
      setHasMore(Boolean(res.nextCursor) && res.items.length > 0);
    } catch (err) {
      setError(err.message || "Failed to load more items.");
    } finally {
      inFlightRef.current = false;
      setLoading(false);
    }
  }, [cursor, fetchPage, hasMore, pageSize]);

  useEffect(() => {
    const el = sentinelRef.current;
    if (!el || !hasMore || error) return;

    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0]?.isIntersecting) loadMore();
      },
      { rootMargin: "200px 0px" }
    );
    observer.observe(el);
    return () => observer.disconnect();
  }, [loadMore, hasMore, error]);

  return (
    <div>
      <ul role="feed" aria-busy={loading}>
        {items.map((item) => (
          <li key={item.id}>{item.title}</li>
        ))}
      </ul>
      {loading && <p role="status">Loading more…</p>}
      {error && (
        <div role="alert">
          {error} <button onClick={loadMore}>Retry</button>
        </div>
      )}
      {!hasMore && <p>You have reached the end.</p>}
      <div ref={sentinelRef} style={{ height: 1 }} aria-hidden="true" />
    </div>
  );
}
```
- **Complexity:** $O(1)$ scroll overhead (off-main-thread intersection calculation); memory grows $O(N)$ unless paired with virtualization.
- **Edge Cases:** Error pausing auto-retry loop (notice `!error` in effect deps!); duplicate page fetch under StrictMode; short first page where sentinel is still visible after load; `hasMore` false stops observing.
- **Follow-Up:** Combine with a **Virtual List** for 10,000+ DOM nodes, and use **cursor pagination** instead of offset pagination so newly inserted items don't cause duplicate rows.

### E3. Multi-Step Wizard Form w/ Validation & `localStorage` Persistence
- **Difficulty:** Medium | **Pattern:** Config-Driven Step Machine + Schema Validation + Safe Storage
- **Intuition:** Drive steps declaratively from a config array (`id`, `title`, `validate`). Persist draft values safely (wrapping `localStorage` in `try/catch` for Safari Private Mode / quota errors). Never allow jumping ahead past an invalid step, and clear storage cleanly only after final submission succeeds.

```jsx
import { useEffect, useState } from "react";

const STORAGE_KEY = "wizard_draft_v1";

const STEPS = [
  {
    id: "account",
    title: "Account",
    fields: ["email"],
    validate: (d) => (!d.email?.includes("@") ? { email: "Valid email required" } : {}),
  },
  {
    id: "profile",
    title: "Profile",
    fields: ["fullName"],
    validate: (d) => (!d.fullName?.trim() ? { fullName: "Full name required" } : {}),
  },
  {
    id: "review",
    title: "Review",
    fields: [],
    validate: () => ({}),
  },
];

function loadDraft() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    return raw ? JSON.parse(raw) : { email: "", fullName: "" };
  } catch {
    return { email: "", fullName: "" };
  }
}

export function WizardForm({ onSubmit }) {
  const [stepIdx, setStepIdx] = useState(0);
  const [data, setData] = useState(loadDraft);
  const [errors, setErrors] = useState({});
  const [submitting, setSubmitting] = useState(false);

  const step = STEPS[stepIdx];
  const isLast = stepIdx === STEPS.length - 1;

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    } catch {
      // ignore quota / privacy errors
    }
  }, [data]);

  const update = (field, value) => {
    setData((prev) => ({ ...prev, [field]: value }));
    setErrors((prev) => ({ ...prev, [field]: undefined }));
  };

  const next = () => {
    const stepErrors = step.validate(data);
    if (Object.keys(stepErrors).length > 0) {
      setErrors(stepErrors);
      return;
    }
    setErrors({});
    setStepIdx((i) => Math.min(i + 1, STEPS.length - 1));
  };

  const submit = async () => {
    for (let i = 0; i < STEPS.length; i++) {
      const errs = STEPS[i].validate(data);
      if (Object.keys(errs).length > 0) {
        setStepIdx(i);
        setErrors(errs);
        return;
      }
    }
    setSubmitting(true);
    try {
      await onSubmit(data);
      localStorage.removeItem(STORAGE_KEY);
    } finally {
      setSubmitting(false);
    }
  };

  return (
    <form onSubmit={(e) => { e.preventDefault(); isLast ? submit() : next(); }} noValidate>
      <p>Step {stepIdx + 1} of {STEPS.length}: {step.title}</p>
      {step.id === "account" && (
        <label>
          Email
          <input value={data.email} onChange={(e) => update("email", e.target.value)} />
          {errors.email && <span role="alert">{errors.email}</span>}
        </label>
      )}
      {step.id === "profile" && (
        <label>
          Full Name
          <input value={data.fullName} onChange={(e) => update("fullName", e.target.value)} />
          {errors.fullName && <span role="alert">{errors.fullName}</span>}
        </label>
      )}
      {step.id === "review" && <pre>{JSON.stringify(data, null, 2)}</pre>}

      <div>
        <button type="button" onClick={() => setStepIdx((i) => Math.max(0, i - 1))} disabled={stepIdx === 0}>
          Back
        </button>
        <button type="submit" disabled={submitting}>
          {isLast ? (submitting ? "Submitting…" : "Submit") : "Next"}
        </button>
      </div>
    </form>
  );
}
```
- **Complexity:** $O(K)$ validation across $K$ steps on submit; $O(1)$ field updates.
- **Edge Cases:** Corrupt JSON in `localStorage`; Safari private mode throwing on `setItem`; re-validating *all* steps on final submit (in case user went back and broke step 1); never persisting passwords or card numbers to `localStorage`.
- **Follow-Up:** Debounce `localStorage.setItem` writes, add versioned draft migration (`wizard_draft_v1`), and sync `step` to URL query params so browser Back works naturally.

### E4. Polling Hook w/ Exponential Backoff & Tab Visibility Pause
- **Difficulty:** Medium | **Pattern:** Self-Scheduling `setTimeout` + `AbortController` + Visibility API
- **Intuition:** Never use `setInterval` for async polling—slow responses overlap and cause out-of-order state. Use recursive `setTimeout` scheduled *after* the previous request settles. On failure, double delay up to `maxDelay` with jitter. Pause immediately when `document.hidden` is true, and resume cleanly when the tab becomes visible.

```jsx
import { useEffect, useRef } from "react";

export function usePolling(
  asyncFn,
  { interval = 3000, maxDelay = 30000, enabled = true, onSuccess, onError } = {}
) {
  const fnRef = useRef(asyncFn);
  const okRef = useRef(onSuccess);
  const errRef = useRef(onError);
  fnRef.current = asyncFn;
  okRef.current = onSuccess;
  errRef.current = onError;

  useEffect(() => {
    if (!enabled) return;
    let timer = null;
    let controller = null;
    let cancelled = false;
    let attempts = 0;

    const schedule = (delay) => {
      if (cancelled || document.hidden) return;
      timer = setTimeout(tick, delay);
    };

    const tick = async () => {
      if (cancelled || document.hidden) return;
      controller = new AbortController();
      try {
        const res = await fnRef.current(controller.signal);
        if (cancelled) return;
        attempts = 0;
        okRef.current?.(res);
        schedule(interval);
      } catch (err) {
        if (cancelled || err.name === "AbortError") return;
        attempts += 1;
        errRef.current?.(err, attempts);
        const exp = Math.min(maxDelay, interval * 2 ** attempts);
        const jitter = Math.random() * 0.2 * exp;
        schedule(exp + jitter);
      }
    };

    const onVisibility = () => {
      clearTimeout(timer);
      if (document.hidden) {
        controller?.abort();
      } else {
        tick(); // immediate refresh on tab return
      }
    };

    document.addEventListener("visibilitychange", onVisibility);
    tick();

    return () => {
      cancelled = true;
      clearTimeout(timer);
      controller?.abort();
      document.removeEventListener("visibilitychange", onVisibility);
    };
  }, [enabled, interval, maxDelay]);
}
```
- **Complexity:** Time $O(1)$ scheduling overhead; zero leaked timers or overlapping requests.
- **Edge Cases:** Stale closure over `asyncFn` (solved with `fnRef`); unmounting mid-flight (`cancelled` + `AbortController`); hidden tab wasting battery/API quota; thundering herd on backend recovery (solved with jitter).
- **Follow-Up:** Respect HTTP `Retry-After` headers when returned with `429`/`503`, and pause polling when `navigator.onLine === false` (listen to `online`/`offline` events).

### E5. Image Carousel w/ Keyboard + Touch Swipe + ARIA
- **Difficulty:** Medium | **Pattern:** Modulo Circular Index + Pointer/Touch Threshold + Accessible Live Region
- **Intuition:** Wrap indices cleanly with `(i + n) % n`. Support unified Pointer Events (`onPointerDown` / `onPointerUp`) so mouse drag, touch swipe, and trackpad work with one handler. Use `role="region" aria-roledescription="carousel"`, keyboard Left/Right arrows, and pause auto-play on hover/focus.

```jsx
import { useCallback, useEffect, useRef, useState } from "react";

export function ImageCarousel({ slides, autoPlayMs = 0 }) {
  const [index, setIndex] = useState(0);
  const [paused, setPaused] = useState(false);
  const startXRef = useRef(null);
  const total = slides.length;

  const go = useCallback(
    (delta) => setIndex((i) => (i + delta + total) % total),
    [total]
  );

  useEffect(() => {
    if (!autoPlayMs || paused || total <= 1) return;
    const id = setInterval(() => go(1), autoPlayMs);
    return () => clearInterval(id);
  }, [autoPlayMs, paused, total, go]);

  if (total === 0) return null;

  const onKeyDown = (e) => {
    if (e.key === "ArrowRight") go(1);
    else if (e.key === "ArrowLeft") go(-1);
    else if (e.key === "Home") setIndex(0);
    else if (e.key === "End") setIndex(total - 1);
  };

  const onPointerDown = (e) => { startXRef.current = e.clientX; };
  const onPointerUp = (e) => {
    if (startXRef.current === null) return;
    const dx = e.clientX - startXRef.current;
    startXRef.current = null;
    if (Math.abs(dx) > 45) go(dx < 0 ? 1 : -1);
  };

  return (
    <div
      role="region"
      aria-roledescription="carousel"
      aria-label="Image gallery"
      tabIndex={0}
      onKeyDown={onKeyDown}
      onMouseEnter={() => setPaused(true)}
      onMouseLeave={() => setPaused(false)}
      onFocus={() => setPaused(true)}
      onBlur={() => setPaused(false)}
      onPointerDown={onPointerDown}
      onPointerUp={onPointerUp}
      style={{ position: "relative", overflow: "hidden", touchAction: "pan-y" }}
    >
      <div
        style={{
          display: "flex",
          transform: `translateX(-${index * 100}%)`,
          transition: "transform 280ms ease",
        }}
      >
        {slides.map((s, i) => (
          <img
            key={s.id}
            src={s.src}
            alt={s.alt}
            loading={Math.abs(i - index) <= 1 ? "eager" : "lazy"}
            draggable={false}
            style={{ width: "100%", flexShrink: 0, objectFit: "cover" }}
          />
        ))}
      </div>

      <button type="button" aria-label="Previous slide" onClick={() => go(-1)}>Prev</button>
      <button type="button" aria-label="Next slide" onClick={() => go(1)}>Next</button>
      <div role="tablist" aria-label="Choose slide">
        {slides.map((s, i) => (
          <button
            key={s.id}
            role="tab"
            aria-selected={i === index}
            aria-label={`Slide ${i + 1}`}
            onClick={() => setIndex(i)}
          />
        ))}
      </div>
      <span aria-live="polite" className="sr-only">
        Slide {index + 1} of {total}
      </span>
    </div>
  );
}
```
- **Complexity:** $O(1)$ slide transition via GPU-composited `transform: translateX(...)` (no layout thrashing).
- **Edge Cases:** Empty `slides` array; single slide disabling autoplay; `touch-action: pan-y` so vertical page scroll isn't hijacked on mobile; `draggable={false}` so browser native image ghost drag doesn't cancel pointer events.
- **Follow-Up:** Respect `prefers-reduced-motion` media query and clone boundary slides for seamless infinite wrap animation without jumping backward across slides.

### E6. Breadcrumb + URL-Synced Filter Bar
- **Difficulty:** Medium | **Pattern:** Single Source of Truth in `URLSearchParams`
- **Intuition:** Storing active filters in React `useState` breaks shareable links, refresh persistence, and browser Back/Forward. Treat the URL query string as the source of truth: serialize filters to `URLSearchParams`, push/replace history state, reset `page=1` whenever filters change, and listen to `popstate`.

```jsx
import { useCallback, useEffect, useState } from "react";

function readParams() {
  const sp = new URLSearchParams(window.location.search);
  return {
    q: sp.get("q") || "",
    category: sp.get("category") || "",
    tags: sp.getAll("tag"),
    page: Math.max(1, Number(sp.get("page") || 1)),
  };
}

function writeParams(next, { replace = false } = {}) {
  const sp = new URLSearchParams();
  if (next.q) sp.set("q", next.q);
  if (next.category) sp.set("category", next.category);
  next.tags.forEach((t) => sp.append("tag", t));
  if (next.page > 1) sp.set("page", String(next.page));

  const qs = sp.toString();
  const url = `${window.location.pathname}${qs ? `?${qs}` : ""}`;
  if (replace) window.history.replaceState(null, "", url);
  else window.history.pushState(null, "", url);
}

export function useUrlFilters() {
  const [filters, setFilters] = useState(readParams);

  useEffect(() => {
    const onPop = () => setFilters(readParams());
    window.addEventListener("popstate", onPop);
    return () => window.removeEventListener("popstate", onPop);
  }, []);

  const update = useCallback((patch, options) => {
    setFilters((prev) => {
      const next = { ...prev, ...patch };
      if (!("page" in patch)) next.page = 1; // reset page on filter change
      writeParams(next, options);
      return next;
    });
  }, []);

  const toggleTag = useCallback((tag) => {
    setFilters((prev) => {
      const has = prev.tags.includes(tag);
      const tags = has ? prev.tags.filter((t) => t !== tag) : [...prev.tags, tag];
      const next = { ...prev, tags, page: 1 };
      writeParams(next);
      return next;
    });
  }, []);

  const breadcrumbs = [
    { label: "Home", onClick: () => update({ q: "", category: "", tags: [], page: 1 }) },
    ...(filters.category
      ? [{ label: filters.category, onClick: () => update({ tags: [], page: 1 }) }]
      : []),
    ...(filters.q ? [{ label: `Search: "${filters.q}"`, current: true }] : []),
  ];

  return { filters, update, toggleTag, breadcrumbs };
}
```
- **Complexity:** $O(F)$ where $F$ is active filter count.
- **Edge Cases:** Using `replaceState` for rapid typing (`q`) so Back button doesn't undo character-by-character; `pushState` for clicking category/tag/breadcrumb; `popstate` sync on browser navigation; SSR safety (`typeof window !== "undefined"`).
- **Follow-Up:** Add **removable active filter chips** and debounced `q` sync while keeping local input responsive.

### E7. Feature Flag / Experimentation Client SDK
- **Difficulty:** Medium-Hard | **Pattern:** Deterministic Hashing (FNV-1a) + Override Precedence + Deduplicated Exposure
- **Intuition:** Flags must bucket users **deterministically** (same `userId + flagKey` always lands in the same bucket `0..99`) without network calls per check. Resolution precedence: **local QA override → kill switch → allowlist → percentage rollout → default**. Emit exposure analytics **once per `(flagKey, variant)`** per session.

```js
// Deterministic 32-bit FNV-1a hash -> [0, 99]
function hashToBucket(str) {
  let hash = 0x811c9dc5;
  for (let i = 0; i < str.length; i++) {
    hash ^= str.charCodeAt(i);
    hash = Math.imul(hash, 0x01000193);
  }
  return (hash >>> 0) % 100;
}

export class FeatureFlagClient {
  constructor({ flags = {}, userId = "anon", onExposure = () => {} } = {}) {
    this.flags = new Map(Object.entries(flags));
    this.overrides = new Map();
    this.exposed = new Set();
    this.userId = userId;
    this.onExposure = onExposure;
  }

  setOverride(key, value) {
    this.overrides.set(key, value);
  }

  updateConfig(flagsObj) {
    this.flags = new Map(Object.entries(flagsObj));
  }

  getVariant(key, fallback = false) {
    if (this.overrides.has(key)) return this.overrides.get(key);

    const cfg = this.flags.get(key);
    if (!cfg || cfg.enabled === false) return fallback;

    let result = fallback;
    if (cfg.allowlist?.includes(this.userId)) {
      result = cfg.variant ?? true;
    } else if (typeof cfg.rollout === "number") {
      const bucket = hashToBucket(`${this.userId}:${key}`);
      result = bucket < cfg.rollout ? (cfg.variant ?? true) : fallback;
    } else {
      result = cfg.variant ?? true;
    }

    // Deduplicate exposure events per session
    const exposureKey = `${key}:${String(result)}`;
    if (!this.exposed.has(exposureKey)) {
      this.exposed.add(exposureKey);
      this.onExposure({ key, variant: result, userId: this.userId, ts: Date.now() });
    }
    return result;
  }

  isEnabled(key) {
    return Boolean(this.getVariant(key, false));
  }
}
```
- **Complexity:** `getVariant`: $O(L)$ hash over key length; Space $O(F)$ flags + exposed set.
- **Edge Cases:** Salting hash with `${userId}:${key}` so unrelated flags aren't correlated to the same 10% of users; signed 32-bit overflow handled by `hash >>> 0`; kill switch (`enabled: false`) beating percentage rollout; SSR hydration mismatch if flag config differs between server and client.
- **Follow-Up:** Support **multi-variant weighted rollouts** (`[{ name: "A", weight: 50 }, { name: "B", weight: 50 }]`) and **subscriber listeners** for live hot-reload updates via SSE/WebSocket.

### E8. Batch Analytics Event Queue w/ `sendBeacon`
- **Difficulty:** Medium | **Pattern:** Buffered Batching + Unload-Safe Flush + Retry Queue
- **Intuition:** Firing `fetch()` per click wastes connections and drops events on tab close. Buffer events in memory and flush when (a) queue hits `maxBatchSize`, (b) `flushIntervalMs` elapses, or (c) `visibilitychange` (`hidden`) / `pagehide` fires—using `navigator.sendBeacon` for unload safety (falling back to `fetch(..., { keepalive: true })`).

```js
export class AnalyticsQueue {
  constructor({ endpoint, maxBatchSize = 20, flushIntervalMs = 5000, maxQueue = 500 } = {}) {
    this.endpoint = endpoint;
    this.maxBatchSize = maxBatchSize;
    this.flushIntervalMs = flushIntervalMs;
    this.maxQueue = maxQueue;
    this.queue = [];
    this.timer = null;

    this._onVisibility = () => {
      if (document.visibilityState === "hidden") this.flush({ useBeacon: true });
    };
    this._onPageHide = () => this.flush({ useBeacon: true });

    if (typeof document !== "undefined") {
      document.addEventListener("visibilitychange", this._onVisibility);
      window.addEventListener("pagehide", this._onPageHide);
    }
  }

  track(event, props = {}) {
    if (this.queue.length >= this.maxQueue) this.queue.shift(); // drop oldest under backpressure
    this.queue.push({ event, props, ts: Date.now() });

    if (this.queue.length >= this.maxBatchSize) {
      this.flush();
    } else if (!this.timer) {
      this.timer = setTimeout(() => this.flush(), this.flushIntervalMs);
    }
  }

  async flush({ useBeacon = false } = {}) {
    clearTimeout(this.timer);
    this.timer = null;
    if (this.queue.length === 0) return;

    const batch = this.queue.splice(0, this.maxBatchSize);
    const body = JSON.stringify({ events: batch });

    if (useBeacon && typeof navigator !== "undefined" && navigator.sendBeacon) {
      const blob = new Blob([body], { type: "application/json" });
      const ok = navigator.sendBeacon(this.endpoint, blob);
      if (ok) return;
      // if beacon rejected (e.g. >64KB payload), fall through to keepalive fetch
    }

    try {
      const res = await fetch(this.endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body,
        keepalive: useBeacon,
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
    } catch {
      // Re-queue at front up to cap for next flush
      this.queue = [...batch, ...this.queue].slice(0, this.maxQueue);
    }
  }

  destroy() {
    clearTimeout(this.timer);
    if (typeof document !== "undefined") {
      document.removeEventListener("visibilitychange", this._onVisibility);
      window.removeEventListener("pagehide", this._onPageHide);
    }
  }
}
```
- **Complexity:** `track`: $O(1)$ amortized; flush bounded by `maxBatchSize`.
- **Edge Cases:** `sendBeacon` 64KB browser payload cap (returns `false` when exceeded); prefer `pagehide`/`visibilitychange` over deprecated `unload`; bounding `maxQueue` so offline users don't OOM the tab.
- **Follow-Up:** Add **exponential backoff** on repeated network failures and persist unsent batches in `IndexedDB` for offline-first analytics.

### E9. Mini Testing Framework (`describe` / `it` / `expect`)
- **Difficulty:** Medium | **Pattern:** Tree Suite Registration + Async Sequential Runner + Deep Matchers
- **Intuition:** Separate **collection phase** (`describe` builds a tree of suites and hooks) from **execution phase** (`run` walks the tree sequentially, executing parent-to-child `beforeEach` and child-to-parent `afterEach`). Awaiting every test handles sync and async tests uniformly without race conditions.

```js
function deepEqual(a, b) {
  if (Object.is(a, b)) return true;
  if (typeof a !== "object" || !a || typeof b !== "object" || !b) return false;
  const ka = Object.keys(a);
  const kb = Object.keys(b);
  if (ka.length !== kb.length) return false;
  return ka.every((k) => Object.prototype.hasOwnProperty.call(b, k) && deepEqual(a[k], b[k]));
}

export function createTestRunner() {
  const root = { name: "root", tests: [], children: [], beforeEach: [], afterEach: [] };
  let current = root;

  const describe = (name, fn) => {
    const suite = { name, tests: [], children: [], beforeEach: [], afterEach: [] };
    current.children.push(suite);
    const prev = current;
    current = suite;
    try { fn(); } finally { current = prev; }
  };

  const it = (name, fn) => current.tests.push({ name, fn });
  const beforeEach = (fn) => current.beforeEach.push(fn);
  const afterEach = (fn) => current.afterEach.push(fn);

  const expect = (actual) => ({
    toBe(expected) {
      if (!Object.is(actual, expected)) {
        throw new Error(`Expected ${String(expected)} but got ${String(actual)}`);
      }
    },
    toEqual(expected) {
      if (!deepEqual(actual, expected)) {
        throw new Error(`Expected ${JSON.stringify(expected)} but got ${JSON.stringify(actual)}`);
      }
    },
    toThrow() {
      let threw = false;
      try { actual(); } catch { threw = true; }
      if (!threw) throw new Error("Expected function to throw");
    },
  });

  async function runSuite(suite, parentBefore, parentAfter, results, prefix) {
    const befores = [...parentBefore, ...suite.beforeEach];
    const afters = [...suite.afterEach, ...parentAfter];
    const label = prefix ? `${prefix} > ${suite.name}` : suite.name;

    for (const test of suite.tests) {
      try {
        for (const h of befores) await h();
        await test.fn();
        results.passed.push(`${label} > ${test.name}`);
      } catch (err) {
        results.failed.push({ name: `${label} > ${test.name}`, error: err.message });
      } finally {
        for (const h of afters) await h();
      }
    }
    for (const child of suite.children) {
      await runSuite(child, befores, afters, results, label);
    }
  }

  async function run() {
    const results = { passed: [], failed: [] };
    await runSuite(root, [], [], results, "");
    return results;
  }

  return { describe, it, beforeEach, afterEach, expect, run };
}
```
- **Complexity:** $O(T + H)$ where $T$ is total tests and $H$ is hook invocations.
- **Edge Cases:** `afterEach` MUST run in `finally` even if test throws; hook scoping across nested `describe` blocks; async `it` rejecting a Promise; `Object.is` catching `NaN` and `+0/-0`.
- **Follow-Up:** Add `it.only` / `it.skip` filtering, per-test timeouts (`Promise.race`), and `.not` matcher proxy negation.

### E10. Rate-Limited WebSocket Reconnect Manager
- **Difficulty:** Hard | **Pattern:** State Machine + Jittered Exponential Backoff + Token Bucket + Offline Queue
- **Intuition:** Raw WebSockets drop silently on mobile switches and can DDoS your own server on deploy restarts. Build a small state machine (`IDLE → CONNECTING → OPEN → RECONNECTING → CLOSED`) with: (1) full-jitter exponential backoff, (2) a token-bucket rate limiter on outbound sends, (3) a bounded offline buffer flushed on reconnect, and (4) explicit `close()` that suppresses auto-reconnect.

```js
export class ReconnectingSocket {
  constructor(url, {
    baseDelay = 500,
    maxDelay = 30000,
    maxQueue = 100,
    tokensPerSec = 10,
    maxBurst = 20,
    onMessage = () => {},
    onStateChange = () => {},
  } = {}) {
    this.url = url;
    this.baseDelay = baseDelay;
    this.maxDelay = maxDelay;
    this.maxQueue = maxQueue;
    this.onMessage = onMessage;
    this.onStateChange = onStateChange;

    this.ws = null;
    this.state = "IDLE";
    this.attempt = 0;
    this.manualClose = false;
    this.reconnectTimer = null;
    this.queue = [];

    // Token bucket state for outbound rate limiting
    this.tokens = maxBurst;
    this.maxBurst = maxBurst;
    this.tokensPerSec = tokensPerSec;
    this.lastRefill = Date.now();
  }

  _setState(next) {
    this.state = next;
    this.onStateChange(next);
  }

  _consumeToken() {
    const now = Date.now();
    const elapsed = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(this.maxBurst, this.tokens + elapsed * this.tokensPerSec);
    this.lastRefill = now;
    if (this.tokens < 1) return false;
    this.tokens -= 1;
    return true;
  }

  connect() {
    this.manualClose = false;
    clearTimeout(this.reconnectTimer);
    this._setState(this.attempt > 0 ? "RECONNECTING" : "CONNECTING");

    const ws = new WebSocket(this.url);
    this.ws = ws;

    ws.onopen = () => {
      this.attempt = 0;
      this._setState("OPEN");
      while (this.queue.length > 0 && ws.readyState === WebSocket.OPEN) {
        if (!this._consumeToken()) break;
        ws.send(this.queue.shift());
      }
    };

    ws.onmessage = (evt) => this.onMessage(evt.data);

    ws.onclose = () => {
      this.ws = null;
      if (this.manualClose) {
        this._setState("CLOSED");
        return;
      }
      this._scheduleReconnect();
    };

    ws.onerror = () => ws.close(); // triggers uniform onclose path
  }

  _scheduleReconnect() {
    this.attempt += 1;
    const cap = Math.min(this.maxDelay, this.baseDelay * 2 ** (this.attempt - 1));
    const jittered = Math.random() * cap; // full jitter avoids reconnect storms
    this._setState("RECONNECTING");
    this.reconnectTimer = setTimeout(() => this.connect(), jittered);
  }

  send(payload) {
    const data = typeof payload === "string" ? payload : JSON.stringify(payload);
    if (this.ws?.readyState === WebSocket.OPEN && this._consumeToken()) {
      this.ws.send(data);
      return true;
    }
    if (this.queue.length >= this.maxQueue) this.queue.shift();
    this.queue.push(data);
    return false;
  }

  close() {
    this.manualClose = true;
    clearTimeout(this.reconnectTimer);
    this.ws?.close();
    this._setState("CLOSED");
  }
}
```
- **Complexity:** `send` / `_consumeToken`: $O(1)$; reconnect storm prevented via full jitter.
- **Edge Cases:** Calling `close()` must NOT schedule reconnect; double-calling `onerror` then `onclose` handled uniformly by delegating to `onclose`; bounded queue preventing memory leak while disconnected; token refill computed via wall-clock delta (no background `setInterval`!).
- **Follow-Up:** Add **heartbeat ping/pong** timeout to detect half-open TCP connections where `onclose` never fires, and attach a **message ID** for server-side idempotency on replay.

---

## Expansion Part 2: How Interviewers Actually Grade Live Frontend / Machine Coding

| Grading Axis | Strong Hire (4/4) Behavior | No Hire (1–2/4) Behavior |
| :--- | :--- | :--- |
| **1. Architecture & State Boundaries** | Defines minimal state shape upfront (derived values via `useMemo`, not duplicated `useState`). Separates data hook from UI shell cleanly. | Dumps API fetch, timers, filtering, and JSX into one 250-line component with circular `useEffect` chains. |
| **2. Async Safety & Cleanup** | Proactively prevents race conditions (`AbortController` / request IDs), handles loading/error/empty states, cleans up every listener/timer/observer. | Fires raw `fetch` with no cancellation, leaves `setInterval` leaking, ignores error states and crashes on empty arrays. |
| **3. Edge Cases & Browser Reality** | Thinks about quota errors, `document.hidden`, offline/retry, double-clicks, StrictMode double-mount, and mobile touch vs. desktop pointer. | Only codes the happy path on fast Wi-Fi with hardcoded mock arrays. |
| **4. Accessibility & UX Polish** | Adds keyboard navigation (`Arrow`, `Escape`, `Home/End`), semantic roles, `aria-live`, focus handling, and disables buttons during pending actions. | Mouse-only `div onClick`, no labels, no focus ring, layout jumps on every render. |
| **5. Iteration & Communication** | Ships a working MVP by minute 20–25, then layers persistence, debounce, keyboard, and tests smoothly while explaining trade-offs. | Over-engineers folder structure or Redux boilerplate for 25 minutes and never renders a working screen. |

---

## Expansion Part 3: 10 Verbatim "Think-Aloud Scripts" & Rescue Moves

1. **Scoping the UI prompt (first 3 minutes):**
   > *"Let me pin down the MVP vs. nice-to-haves: for the first 20 minutes I'll build [core interaction + loading/error/empty states]. Once that works end-to-end, I'll layer in [keyboard nav / persistence / race-condition cancellation]. Any preference on API shape?"*
2. **Defining minimal React state:**
   > *"I'm keeping state minimal—just `{ items, query, page }`. Everything else like `filteredItems` and `totalPages` is derived during render so it can never drift out of sync."*
3. **Justifying `useRef` over `useState`:**
   > *"This value (`inFlightRef` / `timerRef` / `latestCallbackRef`) shouldn't trigger a re-render when it changes, so a `useRef` gives me synchronous reads and avoids stale closures."*
4. **Calling out a race condition proactively:**
   > *"If the user types quickly or switches tabs, an older response could resolve after a newer one. I'm wiring an `AbortController` in the effect cleanup so stale requests are cancelled immediately."*
5. **Stuck on CSS / layout for 2 minutes (Pivot cleanly):**
   > *"Let me keep the CSS bare flexbox for now so we preserve time for the core state machine and edge cases, and I'll come back to polish spacing once the logic passes."*
6. **Caught a stale closure bug mid-demo:**
   > *"Good catch—my `setTimeout` callback captured the initial `interval` closure. Storing the latest handler in a `ref` keeps the timer stable without tearing down the polling loop on every render."*
7. **Choosing `setTimeout` over `setInterval`:**
   > *"With async network calls, `setInterval` can pile up overlapping requests when latency exceeds the interval. Self-scheduling `setTimeout` in `finally` guarantees strictly sequential polls."*
8. **Out of time for tests with 5 minutes left:**
   > *"Since time is tight, let me walk through the 4 key scenarios I'd unit-test in Vitest/RTL: happy path, rapid double-click guard, network error + retry, and unmount cleanup."*
9. **Handling a "scale to 10,000 rows" follow-up:**
   > *"Rendering 10,000 DOM nodes will blow up layout/paint time. I'd keep cursor pagination on the API and add window virtualization (`translateY` + overscan) so only ~25 rows exist in the DOM at once."*
10. **Handling an interviewer hint about accessibility:**
    > *"Great point—right now this only works with a mouse. Replacing the clickable `div` with a native `button`, adding `aria-expanded` / `aria-live`, and wiring `ArrowLeft`/`ArrowRight` makes it fully keyboard and screen-reader accessible."*

---

## Expansion Part 4: Night-Before-Interview Rapid-Fire Pattern Flashcards

| # | Requirement / Trigger | Go-To Pattern / Browser API | Key Invariant / Gotcha |
| :- | :--- | :--- | :--- |
| 1 | Undo / Redo editor or canvas | `{ past, present, future }` atomic state | Cap `past`, clear `future` on branch, skip `Object.is` no-ops |
| 2 | Infinite scroll feed | `IntersectionObserver` sentinel + `rootMargin` | Guard with `inFlightRef`; pause observer on error |
| 3 | Async typeahead / live search | Debounce + `AbortController` + request ID ref | `onMouseDown` (`preventDefault`) before input `onBlur` |
| 4 | Async polling / live status | Recursive `setTimeout` + `visibilitychange` | Never `setInterval`; add jittered backoff on error |
| 5 | Unload-safe analytics flush | Batch queue + `navigator.sendBeacon` | Flush on `pagehide`/`visibilitychange`, not `unload` |
| 6 | Shareable filters / pagination | `URLSearchParams` + `history.pushState` | `replaceState` for typing; listen to `popstate`; reset `page=1` |
| 7 | Feature flags / A/B bucketing | Deterministic FNV-1a hash `${userId}:${flag}` | Dedupe exposure events; kill switch beats rollout |
| 8 | Reconnecting WebSocket client | State machine + full jitter + token bucket | `manualClose` suppresses reconnect; bounded offline queue |
| 9 | Multi-step form draft | Config-driven steps + `localStorage` | `try/catch` storage; re-validate all steps on submit |
| 10 | Image carousel / slider | Modulo wrap + Pointer Events + `translateX` | `touch-action: pan-y`; `draggable={false}`; pause on focus |
| 11 | Custom test runner | Collect tree → sequential async run | Always run `afterEach` inside `finally` |
| 12 | 10k+ list performance | Virtual windowing (`translateY` + overscan) | Prefix sums + binary search for variable heights |
| 13 | Deeply nested comments/tasks | Normalized `{ byId, rootIds }` map | $O(1)$ updates; never deep-clone whole tree |
| 14 | External store in React 18/19 | `useSyncExternalStore` + selector equality | Prevents tearing during concurrent renders |
| 15 | Prevent stale closures in timers | Store latest callback in `useRef` | Keep effect deps minimal so timers don't reset |
| 16 | EventEmitter `once` removal | Store `_original` wrapper reference | Copy listener list before iterating in `emit()` |
| 17 | Deep clone / `JSON.stringify` cycles | `WeakMap` / ancestor `Set` (`delete` in `finally`) | Shared sibling (DAG) is NOT a circular ref |
| 18 | LRU Cache in JS | `Map` insertion order | Delete + re-set key on hit; update must NOT evict |
| 19 | Safe dot/bracket path `set()` | Block `__proto__`, `constructor`, `prototype` | Prevents prototype pollution vulnerability |
| 20 | Toast / notification stack | Portal + `aria-live="polite"` + elapsed ref | Track remaining ms so hover pause/resume is exact |

---

## Appendix: Drills, Mistakes & Night-Before Revision

> Note: a rejection-mistakes list and flashcards already exist above, but there was no weak-vs-strong table and no Mermaid diagram in this book. This appendix adds both, plus timed drills, tick-box revision, and hidden-answer recall.

```mermaid
flowchart TD
    A[Read requirement aloud] --> B[Clarify scope and edge cases]
    B --> C[State data model and component split]
    C --> D[Build happy path first]
    D --> E[Add loading, error, empty states]
    E --> F[Keyboard and accessibility pass]
    F --> G[Test edge cases aloud]
    G --> H[Name trade-offs and v2 improvements]
```

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading: fetch starts
    Loading --> Success: data arrives
    Loading --> Error: request fails
    Error --> Loading: retry
    Success --> Loading: refetch / new query
    Loading --> Idle: abort stale request
```

### Common Mistakes: Weak vs Strong

| # | Weak move | Strong move | Why it matters |
|---|---|---|---|
| 1 | Building UI before clarifying requirements. | Two minutes clarifying scope, data shape, and edge cases first. | Prevents building the wrong thing beautifully. |
| 2 | One giant component with all logic inline. | Split: data hook, presentational components, small utilities. | Readability and testability are graded. |
| 3 | No loading/error/empty states. | Model async state explicitly as a small state machine. | Real products live in these states. |
| 4 | Race conditions in search/typeahead ignored. | AbortController plus request-id guard; ignore stale responses. | Classic machine-coding discriminator. |
| 5 | Clickable divs, no keyboard support. | Native buttons/inputs, focus management, aria labels/live regions. | Accessibility is a senior signal, not garnish. |
| 6 | Rendering 10k rows directly. | Pagination or virtualization with overscan; state the threshold. | Performance reasoning in one sentence. |
| 7 | State duplicated in several places. | Single source of truth; derive, do not sync with effects. | Duplicated state creates inconsistent UI. |
| 8 | Effects for everything, including derived data. | Compute during render; effects only for external synchronization. | Fewer bugs, fewer re-renders. |
| 9 | No cleanup: listeners, timers, subscriptions leak. | Cleanup in effect return; abort on unmount. | Leaks and set-state-on-unmounted warnings. |
| 10 | Finishing without testing edge cases aloud. | Walk empty, error, rapid-input, and keyboard-only paths. | Shows product thinking, not just coding. |

### Timed Practice Drills

**Drill 1 — Typeahead (25 minutes).** Debounced search with abort, keyboard navigation, highlight. *Pass:* stale responses ignored, arrow keys plus Enter work, empty/error states shown.

**Drill 2 — Infinite scroll (25 minutes).** IntersectionObserver feed with loading guard and error retry. *Pass:* no duplicate fetches, observer cleanup, end-of-list state handled.

**Drill 3 — Todo with undo (20 minutes).** CRUD plus undo/redo history. *Pass:* immutable updates, redo cleared on new action, history capped.

**Drill 4 — Modal + focus trap (20 minutes).** Accessible dialog: focus trap, Escape, return focus. *Pass:* keyboard-only flow works, aria attributes correct, scroll lock handled.

**Drill 5 — Data table (30 minutes).** Sort, filter, paginate client data. *Pass:* derived state not duplicated, stable sort, page reset on filter, performance note for large data.

### Night-Before Revision Checklist

- [ ] I clarify requirements before coding, out loud.
- [ ] I model async UI as idle/loading/success/error states.
- [ ] I handle races with abort plus request guards.
- [ ] I implement debounce/throttle from memory.
- [ ] I use semantic elements and keyboard support by default.
- [ ] I keep a single source of truth and derive the rest.
- [ ] I clean up listeners, timers, and subscriptions.
- [ ] I know virtualization and pagination trade-offs.
- [ ] I test empty/error/rapid-input paths before declaring done.
- [ ] I close with trade-offs and v2 ideas in the last two minutes.

### Active Recall Questions

1. Why abort plus request-id, not just one?
<details><summary>Answer</summary>Abort saves work; the id guard covers responses already in flight or non-abortable sources.</details>

2. IntersectionObserver vs scroll listener?
<details><summary>Answer</summary>Observer is async and cheap; scroll handlers need throttling and layout reads.</details>

3. Derived state rule?
<details><summary>Answer</summary>If it can be computed from props/state during render, do not store it in state or sync via effect.</details>

4. Focus trap essentials?
<details><summary>Answer</summary>Keep Tab inside dialog, Escape closes, focus returns to the opener.</details>

5. Virtualization in one line?
<details><summary>Answer</summary>Render only visible rows plus overscan inside a spacer of full height.</details>

6. Debounce search but show what meanwhile?
<details><summary>Answer</summary>Keep previous results with a subtle loading indicator; avoid flicker to empty.</details>

7. Controlled vs uncontrolled input choice?
<details><summary>Answer</summary>Controlled when UI reacts to value; uncontrolled for simple forms read on submit.</details>

8. Key prop mistakes?
<details><summary>Answer</summary>Index keys break with reorder/insert; use stable ids.</details>

9. Optimistic update rollback?
<details><summary>Answer</summary>Snapshot prior state, apply optimistically, restore and notify on failure.</details>

10. aria-live use?
<details><summary>Answer</summary>Announce async updates (toasts, results count) to screen readers politely.</details>

11. Prevent double submit?
<details><summary>Answer</summary>Disable while pending plus idempotency awareness on the server.</details>

12. Large list filter performance?
<details><summary>Answer</summary>Memoize, debounce input, consider worker/server filtering beyond thresholds.</details>

13. Effect cleanup examples?
<details><summary>Answer</summary>Remove listeners, clear timers, abort fetches, unsubscribe.</details>

14. Form validation timing?
<details><summary>Answer</summary>Validate on blur/submit, revalidate on change after first error; show inline messages.</details>

15. Closing two minutes: say what?
<details><summary>Answer</summary>Trade-offs made, known limitations, and concrete v2 improvements.</details>

### Worked Example & Self-Scoring

**Worked example — the first five minutes of a typeahead round.** Weak path: open the editor, write JSX, discover requirements as bugs. Strong path: spend two minutes clarifying — data source and latency, minimum characters, keyboard support, highlight matching text, what happens on error or empty results. Then state the architecture in one breath: input component, debounced query hook with abort and request-id guard, results list with active-index state, explicit idle/loading/success/error states. Build the happy path, then layer states, then keyboard and aria, testing each layer as you go. In the last two minutes, name trade-offs: client cache for repeated queries, virtualization if results grow, and what you would extract into a reusable hook. This sequence signals product engineering, not just coding speed. The same skeleton fits infinite scroll, data tables, modals, and form builders: clarify, model state, build happy path, add failure states, accessibility pass, test aloud, close with trade-offs. Practise the opening two minutes until they are automatic; candidates who clarify well rarely build the wrong thing, and interviewers know it. If time runs short, a smaller working slice with states and keyboard support beats a larger fragile one — say so explicitly and let the interviewer choose the next slice with you.

**Self-scoring rubric (score each drill 0–2).** Clarification before code; state model explicit; loading/error/empty handled; keyboard and accessibility present; edge cases tested and trade-offs named at the end. Totals: 8–10 interview-ready, 5–7 repeat tomorrow timed, below 5 re-read the relevant problem then retry closed-book. Keep a dated score table by component type. Final evening: rebuild one favourite component from memory, review the state-machine diagram above, then stop and sleep.

**Final ten-minute routine.** Close the book. Say the five drill titles aloud and, for each, one sentence on what a passing attempt looks like. Then answer three recall questions chosen at random, speaking full sentences as if to an interviewer, and check the hidden answers only afterwards. Write down the single weakest topic you noticed and make it tomorrow's first drill — one named weakness, not a vague feeling. Prepare your opening self-introduction in two versions, sixty seconds and three minutes, using only facts you can defend under follow-up questions. Lay out practicalities: link, charger, water, notebook. Then stop. The last hour before sleep consolidates memory better than one more anxious re-read, and a rested candidate who reasons calmly outperforms an exhausted candidate who memorized one extra fact. Trust the score table: it shows what is ready and what is next, which is exactly the information anxiety tries to hide.
