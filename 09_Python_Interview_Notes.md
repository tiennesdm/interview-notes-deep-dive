# Python — Basic to Advanced Interview Preparation Notes

> **Target Roles:** Backend Python Engineer (FastAPI / Django), Data / ML Platform Engineer, Senior / Staff Software Engineer
> **Difficulty Progression:** `Basic → Intermediate → Advanced → Staff/Architect`
> **Stack Scope:** Python 3.11–3.13+, Data Model & Internals, GIL & Free-Threaded Python, `asyncio` vs `threading` vs `multiprocessing`, Memory & GC, Typing & Pydantic v2, FastAPI / Django, Profiling, `pytest`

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

### 1.1 Core Mental Model: Everything Is an Object
In Python, integers, functions, classes, and modules are all heap-allocated `PyObject` instances carrying a **reference count (`ob_refcnt`)** and a **type pointer (`ob_type`)**. Variables are **labels/references** bound to objects (not typed boxes).

### 1.2 Mutable vs Immutable Types & Pass-by-Assignment
| Category | Types | Hashable? |
| :--- | :--- | :--- |
| **Immutable** | `int`, `float`, `bool`, `str`, `bytes`, `tuple` (if elements hashable), `frozenset` | Yes (usable as `dict` keys / `set` elements) |
| **Mutable** | `list`, `dict`, `set`, `bytearray`, custom classes (by default `__hash__` uses `id`) | No (raises `TypeError: unhashable type`) |

- **`==` vs `is`:** `==` checks **value equality** (`__eq__`); `is` checks **object identity** (same memory address `id()`). Always use `is None` / `is not None`.
- **Copying:** `copy.copy()` (shallow — copies outer container only) vs `copy.deepcopy()` (recursively clones nested objects).

### 1.3 Core Data Structures & Time Complexity
- **`list`:** Dynamic array (`O(1)` amortized `append`/`pop()`, `O(n)` `insert(0)` / `x in list`).
- **`dict`:** Hash table preserving **insertion order** since Python 3.7 (`O(1)` average lookup/insert/delete). Uses compact key-sharing representation.
- **`set`:** Hash table of keys only (`O(1)` average membership testing — always convert lists to sets for repeated lookups!).
- **`collections.deque`:** Doubly linked list (`O(1)` `appendleft`/`popleft` — use for queues/BFS instead of `list`).
- **Comprehensions:** `[x*x for x in nums if x > 0]` (list), `{k: v for ...}` (dict), `(x*x for x in nums)` (lazy generator expression).

### 1.4 `*args`, `**kwargs`, Closures & LEGB Scope
Scope resolution order: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in (**LEGB**).
- `nonlocal x` modifies a variable in the enclosing function scope.
- `global x` modifies a module-level variable.

### 1.5 Functions, First-Class Objects & `dataclasses`
```python
from dataclasses import dataclass, field

@dataclass(slots=True, frozen=True)  # Immutable + ~40% less RAM via __slots__
class Listing:
    id: str
    price_cents: int
    tags: tuple[str, ...] = field(default_factory=tuple)
```

---

## 2. Core Mechanics & Internals (Intermediate)

### 2.1 Iterators, Generators & Lazy Evaluation
- **Iterable:** Implements `__iter__()` returning an iterator.
- **Iterator:** Implements both `__iter__()` and `__next__()` (raises `StopIteration` when exhausted).
- **Generator:** Function using `yield` (pauses frame state on heap, resumes lazily on `next()`). Uses **`O(1)` memory** to stream gigabytes of log lines or DB rows.

```python
from collections.abc import Iterator

def read_lines_lazy(path: str) -> Iterator[str]:
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip("\n")
```

### 2.2 Decorators & Context Managers
```python
import functools
import time
from contextlib import contextmanager

def timed(fn):
    @functools.wraps(fn)  # Preserves __name__, __doc__, __wrapped__
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            print(f"{fn.__name__}: {(time.perf_counter() - start)*1000:.2f}ms")
    return wrapper

@contextmanager
def db_transaction(conn):
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
```

### 2.3 Descriptors, `__slots__` & Metaclasses (Data Model Power Tools)
- **Descriptor Protocol:** Any class defining `__get__`, `__set__`, or `__delete__` controls attribute access on owner classes (powers `@property`, `@classmethod`, `@staticmethod`, Django ORM fields, SQLAlchemy columns).
- **`__slots__`:** Replaces per-instance `__dict__` hash table with a fixed C struct array of attribute pointers → **drastically lower RAM** (e.g., millions of objects) and faster attribute lookup.
- **Metaclasses:** Classes whose instances are classes (`type` is the default metaclass). Used by frameworks (Django models, Pydantic) to inspect/transform class definitions at creation time. *For simple cases, prefer **`__init_subclass__`** or class decorators — cleaner and composable.*

### 2.4 The GIL & Concurrency Models (Python 3.13+ Update)
The **Global Interpreter Lock (GIL)** is a mutex in standard CPython ensuring only one thread executes Python bytecode at a time (protecting CPython's non-thread-safe reference counting).
- **Important:** The GIL is **released** during blocking OS I/O (sockets, files, DB calls) and inside many C extensions (NumPy, Pandas, OpenCV, `hashlib`).
- **PEP 703 (Python 3.13+ Free-Threaded build, `python3.13t`):** Experimental opt-in build disabling the GIL via biased reference counting, deferred GC, and per-object locking (maturing in 3.14+).

| Model | Best For | Memory | Parallel CPU Cores? | Overhead |
| :--- | :--- | :--- | :--- | :--- |
| **`asyncio`** | High-concurrency I/O (10k+ HTTP/WS connections) | Shared (1 thread event loop) | No | **Lowest** |
| **`threading`** | Moderate blocking I/O (legacy sync libs, `requests`) | Shared (GIL-bound for CPU) | No (unless C ext / 3.13t) | Low |
| **`multiprocessing`** | CPU-bound Python work (parsing, math, encoding) | Separate processes (IPC/pickle) | **Yes** | High |
| **C/Rust ext (NumPy, PyO3)** | Heavy numeric/data transforms | Shared | **Yes (releases GIL)** | Low |

### 2.5 Memory Management & Garbage Collection
CPython uses a **two-layer** memory strategy:
1. **Reference Counting (Primary):** Immediately frees an object the moment `ob_refcnt` hits `0` (deterministic destruction). Cannot detect **reference cycles** (`a.ref = b; b.ref = a`).
2. **Cyclic Generational GC (`gc` module):** Three generations (`0`, `1`, `2`) tracking only **container objects** (lists, dicts, custom objects). Periodically scans for unreachable cycles and breaks/frees them.
- **Pymalloc:** Small-object allocator (<512 bytes) pools arenas/blocks to minimize OS `malloc`/`free` calls.
- **Small-int & String Interning:** CPython caches integers `-5` to `256` and certain identifier strings (never rely on `is` for equality!).

---

## 3. Advanced & Production Patterns

### 3.1 Modern Typing & Pydantic v2
- Python type hints are **optional at runtime** — enforce statically in CI with **`mypy --strict`** or **`pyright`** / **`ruff`**.
- **Pydantic v2** (core written in **Rust**, **5–50× faster** than v1) validates/serializes API payloads, env configs (`pydantic-settings`), and structured LLM outputs.

```python
from pydantic import BaseModel, Field, field_validator, ConfigDict

class CreateUserRequest(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True, extra="forbid")

    email: str
    age: int = Field(ge=18, le=120)

    @field_validator("email")
    @classmethod
    def must_contain_at(cls, v: str) -> str:
        if "@" not in v:
            raise ValueError("invalid email")
        return v.lower()
```

### 3.2 `asyncio` Production Patterns
```python
import asyncio
import httpx

async def fetch_all(urls: list[str], concurrency: int = 10) -> list[str]:
    sem = asyncio.Semaphore(concurrency)

    async def fetch_one(client: httpx.AsyncClient, url: str) -> str:
        async with sem:
            resp = await client.get(url, timeout=5.0)
            resp.raise_for_status()
            return resp.text

    async with httpx.AsyncClient() as client:
        # TaskGroup (Python 3.11+): structured concurrency — cancels siblings on error!
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(fetch_one(client, u)) for u in urls]
    return [t.result() for t in tasks]
```
> **Rule:** Never call blocking sync libraries (`time.sleep`, `requests.get`, sync `psycopg2`) inside `async def` — it freezes the **entire event loop**! Use `asyncio.to_thread(fn)` as a bridge for unavoidable sync code.

### 3.3 FastAPI vs Django Architecture
| Dimension | FastAPI | Django (+ DRF) |
| :--- | :--- | :--- |
| **Core Model** | ASGI (`uvicorn`), async-native, Pydantic v2 | WSGI (or ASGI), batteries-included MVT |
| **Best Use Case** | Microservices, ML inference APIs, OpenAPI-first APIs | Full-stack SaaS, admin dashboards, rapid CRUD |
| **ORM / DB** | Bring your own (SQLAlchemy 2.0 async / SQLModel) | Built-in ORM + migrations (`makemigrations`/`migrate`) |
| **DI System** | `Depends()` composable dependency graph | Middleware + signals + class-based views |
| **Django N+1 Fix** | — | **`select_related()`** (SQL JOIN for FK/1:1) & **`prefetch_related()`** (separate `IN` query for M2M/reverse FK) |

**Production Deployment:**
- **FastAPI:** Run `gunicorn -k uvicorn.workers.UvicornWorker` (or `uvicorn --workers N` in non-K8s; **1 worker/pod** in K8s) behind NGINX/ALB.
- **Django:** Guard heavy writes with `transaction.atomic()`, `select_for_update()` (row-level locking), and offload emails/reports to **Celery** / **RQ** / **Temporal**.

### 3.4 Performance Profiling & Optimization
1. **Algorithmic first:** `set` lookup vs `list` lookup; generators over intermediate lists; `str.join()` over loop `+=`.
2. **CPU Profiling:**
   - **`cProfile` + `snakeviz`:** Deterministic call-count & cumulative time profiler (local dev).
   - **`py-spy` / `scalene`:** Low-overhead **sampling profiler** safe for live production PIDs (no code changes, no restart!).
3. **Memory Profiling:** `tracemalloc` (stdlib heap diffs), `memray` (Bloomberg's C-level + Python allocator tracker).
4. **Heavy Computation Speedups:**
   - **NumPy / Polars vectorization** (10–100× faster than Python loops; SIMD + C/Rust + GIL released).
   - **Cython / PyO3 (Rust)** for tight inner loops.
   - `functools.lru_cache` / `cache` for pure function memoization (beware unbounded cache leaks!).

### 3.5 Testing Best Practices (`pytest`)
```python
import pytest
from unittest.mock import AsyncMock

@pytest.fixture
def sample_user():
    return {"id": "u1", "role": "admin"}

@pytest.mark.parametrize("raw,expected", [("  A@B.com ", "a@b.com"), ("x@y.io", "x@y.io")])
def test_normalize_email(raw, expected):
    assert raw.strip().lower() == expected

@pytest.mark.asyncio
async def test_service_uses_client(sample_user):
    mock_client = AsyncMock()
    mock_client.get_user.return_value = sample_user
    res = await mock_client.get_user("u1")
    assert res["role"] == "admin"
    mock_client.get_user.assert_awaited_once_with("u1")
```
- **Tools:** `ruff` (replaces flake8 + black + isort, 100× faster), `uv` (ultra-fast package/venv manager replacing pip/poetry), `pytest-cov`, `hypothesis` (property-based testing).

---

## 4. Architecture Diagram

```mermaid
flowchart TB
    Source["Python Source (.py)"] --> Bytecode["Bytecode Compiler (.pyc)"]
    Bytecode --> PVM["CPython Virtual Machine (Eval Loop)"]

    subgraph Concurrency["Concurrency Strategies"]
        Async["asyncio Event Loop\n(Single Thread, Non-blocking I/O)"]
        Threads["threading\n(GIL released on OS I/O & C ext)"]
        MP["multiprocessing\n(Separate Processes + True Parallel CPU)"]
    end

    subgraph Memory["Memory & Garbage Collection"]
        RefCnt["Reference Counting\n(ob_refcnt == 0 → immediate free)"]
        Cyclic["Cyclic Generational GC\n(Gen 0 / 1 / 2 for reference cycles)"]
        Arena["Pymalloc Small-Object Pools (<512B)"]
    end

    PVM --> Concurrency
    PVM --> Memory
    Threads -.->|"Acquires / Releases"| GIL["GIL Mutex\n(Optional free-threaded 3.13t)"]
```

---

## 5. Top 24 Interview Questions & Deep Answers

### Basic (1–6)
1. **Difference between `is` and `==`?**
   `==` compares values (`__eq__`). `is` compares object identity (memory address). Always use `is None` because singletons share identity; never use `is` for strings or integers (CPython only interns `-5..256`).
2. **Why can't a `list` be a `dict` key?**
   Lists are mutable and unhashable (`__hash__ = None`). If a key could mutate after insertion, its hash would change and break hash table lookup invariants.
3. **Explain shallow copy vs deep copy.**
   `copy.copy()` allocates a new outer container but keeps references to the same inner objects. `copy.deepcopy()` recursively duplicates all nested mutable objects (handling cycles via a `memo` dict).
4. **Difference between `list` and `tuple` beyond mutability?**
   Tuples are immutable, hashable (if elements are), slightly smaller in memory, slightly faster to allocate, and signal fixed heterogeneous record structure (while lists represent homogeneous dynamic sequences).
5. **What does `if __name__ == "__main__":` do?**
   When run directly as a script, Python sets `__name__` to `"__main__"`. When imported as a module, `__name__` is the module name — preventing top-level CLI/server code from executing on import.
6. **What is the difference between `@staticmethod` and `@classmethod`?**
   `@classmethod` receives the class (`cls`) as first arg (great for alternative constructors that respect subclasses). `@staticmethod` receives neither `self` nor `cls` (just a namespaced utility function).

### Intermediate (7–12)
7. **Explain the GIL. If Python has a GIL, why do `threading` apps still run faster for web scraping?**
   The GIL ensures only one thread executes Python bytecode at a time. However, CPython **releases the GIL** during blocking OS I/O (network sockets, disk reads, sleeps) and inside C extensions like NumPy/cryptography — so I/O-bound threads run concurrently!
8. **When should you pick `asyncio` vs `threading` vs `multiprocessing`?**
   `asyncio` for thousands of concurrent network I/O sockets (lowest RAM/overhead, explicit `await` cancellation). `threading` for moderate I/O with blocking legacy libraries. `multiprocessing` (or Rust/C extensions / free-threaded 3.13t) for CPU-bound Python computation.
9. **How does Python's garbage collector handle reference cycles like `a.b = b; b.a = a`?**
   Reference counting alone never drops either object to `0`. Python's cyclic generational GC (`gc` module) periodically traverses container objects in Gen 0/1/2, identifies strongly connected unreachable islands (cycles with no external references), and reclaims them.
10. **What is a generator and how does it differ from returning a list?**
    A generator uses `yield` to produce one item at a time lazily, suspending its execution frame between `next()` calls. It uses `O(1)` memory regardless of stream size (vs `O(n)` for a list).
11. **What does `functools.wraps(fn)` do inside a decorator?**
    Copies metadata (`__name__`, `__doc__`, `__annotations__`, `__module__`) and sets `__wrapped__` from the original function onto the wrapper — critical for debugging, OpenAPI schema generation (FastAPI), and `inspect.signature()`.
12. **What is `__slots__` and what trade-off does it introduce?**
    Replaces each instance's dynamic `__dict__` with a fixed tuple of C-level attribute slots, cutting memory usage by ~40–60% for millions of small objects. Trade-off: you cannot dynamically attach arbitrary new attributes at runtime (and weakrefs require adding `'__weakref__'`).

### Advanced (13–18)
13. **Explain the Descriptor Protocol (`__get__`, `__set__`) and give 2 real examples.**
    When a class attribute implements `__get__`/`__set__`, Python invokes those methods instead of plain dict lookup. `@property`, bound methods, Django model fields, and SQLAlchemy `Mapped` columns are all descriptors.
14. **Why does calling `requests.get()` inside a FastAPI `async def` endpoint destroy throughput?**
    `requests` is synchronous blocking I/O — it stalls the **single `asyncio` event loop thread**, blocking *every* other concurrent request in that worker. Fix: use `httpx.AsyncClient` (async) or declare the route as plain `def` (FastAPI automatically runs `def` routes in a threadpool!).
15. **How do you eliminate N+1 queries in Django ORM?**
    Use **`select_related('author')`** (SQL `INNER/LEFT JOIN`, single query) for forward `ForeignKey` / `OneToOneField`. Use **`prefetch_related('tags')`** (2nd SQL `WHERE id IN (...)` query joined in Python) for `ManyToManyField` and reverse `ForeignKey`.
16. **Why is Python 3.11+ `asyncio.TaskGroup` preferred over `asyncio.gather()`?**
    `TaskGroup` implements **structured concurrency**: if one child task fails, all sibling tasks are **automatically cancelled** and awaited, and exceptions are cleanly grouped into `ExceptionGroup` (`except*`). `gather()` can leave orphaned background tasks running on failure.
17. **What is Python 3.13's Free-Threaded mode (`python3.13t`) and what changed internally?**
    PEP 703 introduces an optional build without the GIL, using **biased reference counting** (owner thread avoids atomic ops), **immortal objects** (e.g., `None`, `True`), deferred refcounting for modules/functions, and fine-grained per-object locks (backed by `mimalloc`).
18. **How do Metaclasses differ from `__init_subclass__`?**
    Metaclasses (`class Meta(type)`) intercept class creation at the deepest level, which can cause metaclass conflicts when combining two libraries (`TypeError: metaclass conflict`). `__init_subclass__` (Python 3.6+) solves ~90% of subclass registration/validation hooks cleanly without conflicts.

### Real-World Scenario / Debugging (19–24)
19. **A Celery/FastAPI worker's RAM grows steadily from 200MB to 4GB over 2 days. How do you find the leak?**
    Attach **`memray`** or use stdlib **`tracemalloc`** snapshots taken before/after load intervals and compare `top_stats('lineno')`. Common culprits: unbounded `@lru_cache` on methods holding `self` (retains whole instances!), global list/dict caches, unclosed DB/HTTP sessions, or C-extension fragmentation.
20. **A data pipeline takes 45 minutes processing 10M rows in a Python `for` loop. How do you cut it under 30 seconds?**
    Profile first (`py-spy` / `cProfile`). Replace row-by-row Python loops with **vectorized Polars / NumPy / DuckDB** operations (columnar memory, SIMD, multi-threaded Rust/C without GIL), or batch bulk inserts (`COPY` in Postgres instead of row-by-row ORM `.save()`).
21. **Your FastAPI service handles 1,000 RPS fine locally but times out under load in prod with `PoolTimeout`. Why?**
    Async SQLAlchemy sessions are being held across slow external calls or never returned on exceptions (missing `async with session:`), or `pool_size` + `max_overflow` is smaller than concurrent requests × pods vs Postgres `max_connections`. Add **PgBouncer**, shorten session scope, and monitor pool checkout latency.
22. **Why does late-binding in closures cause a classic bug inside loops?**
    `funcs = [lambda: i for i in range(3)]` returns `[2, 2, 2]` because closures capture the **variable binding** `i`, not its value at creation time. Fix: bind as a default argument `lambda i=i: i` or use `functools.partial`.
23. **How do you safely handle a 10GB JSONL file on a container with 512MB RAM?**
    Never `json.load()` the entire file. Stream line-by-line via a generator (`for line in f: yield orjson.loads(line)`), process in micro-batches, and write output incrementally. Memory stays constant (<50MB).
24. **How do you design a zero-downtime Django database migration on a 50M-row table?**
    Use the **expand-and-contract** pattern: (1) add nullable column (fast metadata-only op in Postgres 11+) and deploy code writing both columns; (2) backfill in small throttled batches; (3) add `NOT NULL` constraint using `CHECK ... NOT VALID` + `VALIDATE CONSTRAINT` (no long `ACCESS EXCLUSIVE` lock); (4) create indexes with **`CREATE INDEX CONCURRENTLY`** (`atomic = False` in migration); (5) drop old column in a later release.

---

## 6. Common Pitfalls & Anti-Patterns

### 6.1 Mutable Default Arguments
```python
# BAD: Default list is created ONCE at function definition and shared across ALL calls!
def add_item(item, bucket=[]):
    bucket.append(item)
    return bucket

# GOOD: Use None sentinel
def add_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

### 6.2 Bare `except:` (Swallows `KeyboardInterrupt` & `SystemExit`!)
```python
# BAD
try:
    process()
except:
    pass

# GOOD: Catch specific exceptions and log/re-raise
try:
    process()
except (ValueError, KeyError) as exc:
    logger.warning("invalid input: %s", exc)
    raise
```

### 6.3 `@lru_cache` on Instance Methods (Memory Leak!)
```python
# BAD: lru_cache stores `self` forever in cache dict — instance is NEVER garbage collected!
class Service:
    @lru_cache(maxsize=100)
    def compute(self, x): ...

# GOOD: Use module-level pure function or bounded TTL cache / cache key without `self`
```

### 6.4 Blocking I/O Inside `async def` & Modifying a List While Iterating
```python
# BAD: Freezes entire FastAPI event loop
@app.get("/data")
async def get_data():
    return requests.get("https://api.example.com").json()

# GOOD: Use httpx.AsyncClient (or plain `def` route so FastAPI uses a threadpool)
@app.get("/data")
async def get_data():
    async with httpx.AsyncClient() as client:
        return (await client.get("https://api.example.com")).json()
```

---

## 7. 2-Minute Quick Revision Cheat Sheet

- **Mutability:** Immutable (`int`, `str`, `tuple`, `frozenset`) = hashable | Mutable (`list`, `dict`, `set`) = unhashable.
- **Equality:** `is` = identity (`is None`) | `==` = value (`__eq__`).
- **Scope:** **LEGB** (Local → Enclosing → Global → Built-in); beware late-binding loop closures (`lambda i=i: i`).
- **Memory & GC:** Ref counting (`ob_refcnt == 0` immediate free) + **cyclic generational GC** (Gen 0/1/2). Use `__slots__` to cut RAM.
- **GIL & Concurrency:** Released on OS I/O & C extensions. `asyncio` (10k+ I/O) | `threading` (legacy blocking I/O) | `multiprocessing` (CPU) | **3.13t** (experimental free-threaded PEP 703).
- **Modern Stack:** **Pydantic v2** (Rust core), **FastAPI** (`async def` + `httpx`, `TaskGroup`), **Django** (`select_related` / `prefetch_related`), **`uv`**, **`ruff`**, **`pytest`**.
- **Profiling:** `py-spy` (prod sampling), `cProfile` (dev), `memray` / `tracemalloc` (RAM leaks), **Polars/NumPy** (vectorization).
- **Classic Traps:** Mutable default arg (`bucket=[]`), bare `except:`, `@lru_cache` on `self`, blocking `requests` inside `async def`, `dict` lookup vs `list` scan (`O(1)` vs `O(n)`).


---

# Deep Dive Part A: Internals & Under-the-Hood Mechanics

> Textbook-level CPython runtime mechanics, memory allocation, bytecode specialization, object model internals, `asyncio` state machines, GIL/free-threading, and Pydantic v2 / FastAPI validation pipelines.

## A1. CPython Object Model (`PyObject`), Reference Counting & Cyclic GC

Every value in CPython—integers, functions, classes, modules, frames—is a heap-allocated C struct prefixed with `PyObject` (or `PyVarObject` for variable-sized containers like `list`, `tuple`, `bytes`, `str`).

### `PyObject` & `PyVarObject` Memory Layout (CPython 3.12+)

```c
// Fixed-size object (e.g., int, float, None)
typedef struct _object {
    Py_ssize_t ob_refcnt;   // 8 bytes (64-bit) — split/biased in 3.13t free-threaded build
    PyTypeObject *ob_type;  // 8 bytes — pointer to type object (vtable of slots)
} PyObject;                 // Total base header: 16 bytes on 64-bit Linux/macOS

// Variable-size object (e.g., list, tuple, str, bytes)
typedef struct {
    PyObject ob_base;       // 16 bytes
    Py_ssize_t ob_size;     // 8 bytes — number of items currently stored
} PyVarObject;              // Total base header: 24 bytes
```

### Reference Counting vs. Cyclic Generational GC

| Mechanism | What It Reclaims | Latency Profile | Overhead |
|---|---|---|---|
| **Reference Counting** (`Py_INCREF` / `Py_DECREF`) | Acyclic objects immediately when `ob_refcnt == 0` | Deterministic O(1) per drop (can cascade on deep trees) | Every pointer copy mutates a cache line (`ob_refcnt` hurts multi-core scaling) |
| **Cyclic Generational GC** (`gc` module) | Reference cycles (`a.self = b; b.self = a`, closures, tracebacks) | Stop-the-world pause proportional to live container count in scanned gen | Extra `PyGC_Head` (16 bytes) prepended only to **container** objects |

**How Cycle Detection Works (Tri-Color / Trial Deletion):**
1. Only objects capable of referencing other objects (containers: `list`, `dict`, `set`, `tuple` containing containers, custom instances) are tracked in GC doubly-linked lists. Pure `int`, `str`, `bytes`, and tuples of scalars are **never** tracked.
2. Each generation has an allocation threshold (default `gc.get_threshold()` = `(700, 10, 10)` in 3.12; incremental GC in 3.13+):
   - **Gen 0:** Triggers when `(allocations - deallocations) > 700`. Survivors promote to Gen 1.
   - **Gen 1:** Triggers every 10 Gen 0 collections. Survivors promote to Gen 2.
   - **Gen 2:** Full collection every 10 Gen 1 collections.
3. For every object in the scanned generation, GC copies `ob_refcnt` into `gc_refs`.
4. It traverses each container's `tp_traverse` slot and decrements `gc_refs` for every referenced object **within the same generation**.
5. Objects with `gc_refs > 0` are reachable from outside the generation (roots). GC marks them reachable and transitively rescues everything they reference.
6. Remaining unreachable cycles are finalized (`__del__` invoked via PEP 442 safe finalization—uncollectable `gc.garbage` only happens in legacy Python 2/pre-3.4 or C extensions without `tp_clear`).

**Immortal Objects (PEP 683, Python 3.12+):**
Common singletons (`None`, `True`, `False`, small ints `-5..256`, interned strings) have their `ob_refcnt` set to a sentinel bit pattern (`_Py_IMMORTAL_REFCNT`). `Py_INCREF`/`Py_DECREF` become no-ops, eliminating copy-on-write (CoW) dirty memory pages after `fork()` in pre-fork servers like Gunicorn.

> **Production Note (Instagram / `gc.freeze()`):** In pre-fork Gunicorn/uWSGI workers, call `gc.collect(); gc.freeze()` in the master process right before forking. Frozen objects move to a permanent generation so GC scans never dirty their `PyGC_Head` cache lines, saving 20–40% RAM via OS Copy-on-Write sharing.

### Small-Int Cache & String Interning

- **Small-int cache:** Integers from `-5` to `256` inclusive are pre-allocated at interpreter startup (`is` happens to be `True` for them, but **never rely on `is` for value equality**). Larger equal literals inside the same compiled code object may still be folded by the peephole optimizer/constant pool.
- **String interning (`sys.intern()`):** CPython automatically interns identifiers, attribute names, and compile-time ASCII identifier-like string literals (matching `[a-zA-Z0-9_]+`). Runtime-concatenated strings are **not** interned unless passed to `sys.intern()`. Interning converts string equality checks in dict lookups from O(n) byte-comparison to O(1) pointer comparison.

### `pymalloc` Memory Allocator Architecture

CPython does **not** call OS `malloc()`/`free()` for every small object. Requests `<= 512` bytes go through **`pymalloc`**:

```text
OS Virtual Memory (mmap / VirtualAlloc)
  └── Arena (256 KiB — 3.x / 1 MiB on some 64-bit configs)
        └── Pool (4 KiB = 1 OS memory page, serves ONE size class)
              └── Block (8, 16, 24, ..., 512 bytes — 64 size classes, 8-byte aligned)
```

- **Requests `> 512` bytes:** Delegated directly to system `malloc()` (glibc `ptmalloc2`, `jemalloc`, or `mimalloc`).
- **Why RSS doesn't shrink after `del big_list`:** A `Pool` is freed back to its `Arena` only when *every* block in it is free. An `Arena` is returned to the OS via `munmap()` only when *every* pool in it is empty. A single surviving 32-byte object can pin an entire 256 KiB arena—classic **memory fragmentation**.
- **Diagnostic check:** Compare `sys.getsizeof()` (shallow!), `tracemalloc` (Python allocations), and `memray` (tracks C extensions + native `malloc` + flamegraphs).

---

## A2. Bytecode Compilation & Adaptive Specializing Interpreter (PEP 659)

CPython executes in four stages: **Source (`.py`) → Lexer/Parser (PEG parser, PEP 617) → AST → Control-Flow Graph (CFG) & Bytecode (`PyCodeObject`, cached in `__pycache__/*.pyc`) → Evaluation Loop (`_PyEval_EvalFrameDefault`)**.

### Inspecting Bytecode with `dis`

```python
import dis

def calc(a: int, b: int) -> int:
    return a * 2 + b

dis.dis(calc)
# Python 3.12+ typical output (2-byte instructions + inline CACHE entries):
#   RESUME          0
#   LOAD_FAST       0 (a)
#   LOAD_CONST      1 (2)
#   BINARY_OP       5 (*)
#   LOAD_FAST       1 (b)
#   BINARY_OP       0 (+)
#   RETURN_VALUE
```

### PEP 659: Specializing Adaptive Interpreter (Python 3.11–3.13+)

Historically, `BINARY_OP` had to dispatch dynamically through `PyNumber_Add` checking both operand types every iteration. With **PEP 659**, CPython embeds **inline `CACHE` entries** directly in the bytecode array and rewrites hot instructions **at runtime** after a quickening warmup threshold (~8 executions):

| Generic Bytecode | Specialized Runtime Op | Trigger Condition | De-optimization |
|---|---|---|---|
| `BINARY_OP (+)` | `BINARY_OP_ADD_INT` / `ADD_FLOAT` / `ADD_UNICODE` | Both operands consistently `int` / `float` / `str` | Guard fails → falls back to generic `BINARY_OP` |
| `LOAD_ATTR` | `LOAD_ATTR_INSTANCE_VALUE` | Object stores attr directly in inline values array (no dict lookup!) | Type version tag mismatches → re-specializes |
| `LOAD_GLOBAL` | `LOAD_GLOBAL_MODULE` / `LOAD_GLOBAL_BUILTIN` | Module dict version unchanged (PEP 509 / 3.12 watchers) | Global mutated → version bump invalidates cache |
| `CALL` | `CALL_PY_EXACT_ARGS` | Exact Python function with matching arg count (skips frame alloc overhead) | Callable changes → fallback |

**Takeaway for Interviews:** In Python 3.11+, keeping object schemas monomorphic (always assigning attributes in `__init__`, avoiding mixing `int` and `float` in hot loops) allows PEP 659 inline caches to stay hit—delivering 1.25–1.6× speedups with zero code changes.

---

## A3. Descriptor Protocol, `__slots__` Layout & C3 Linearization MRO

### The Descriptor Protocol

Any object defining `__get__`, `__set__`, or `__delete__` is a descriptor. Functions are **non-data descriptors** (they only define `__get__`), which is how `obj.method` binds `self`!

```text
Attribute Lookup Precedence for `instance.attr`:
  1. Data Descriptor on `type(instance)` (defines __set__ or __delete__)
  2. `instance.__dict__['attr']` (instance dictionary)
  3. Non-Data Descriptor on `type(instance)` (only defines __get__, e.g. functions, @cached_property)
  4. Class attribute on `type(instance)` or base classes (via MRO)
  5. `instance.__getattr__('attr')` (fallback hook, called ONLY if 1–4 fail)
```

Notice why `@cached_property` works while `@property` cannot be shadowed by `instance.__dict__`:
- `@property` is a **data descriptor** (implements `__set__` raising `AttributeError` if no setter) → always wins step 1.
- `@cached_property` is a **non-data descriptor** (implements only `__get__`) → computes once, writes directly into `instance.__dict__`, and subsequent lookups hit step 2 in pure C speed without calling `__get__` again.

**`__set_name__(self, owner, name)` (PEP 487):** Called automatically during class creation so descriptors learn their attribute name without repeating strings (`age = PositiveInt()` instead of `age = PositiveInt("age")`).

### `__slots__` Memory Layout

Normal class instances carry a per-instance hash table (`__dict__`) plus a `__weakref__` slot. On 64-bit CPython 3.12:
- Regular instance (3 attrs): `PyObject` (16B) + `__dict__` pointer (8B) + `__weakref__` (8B) + empty/small hash table (~104–232B) ≈ **152–264 bytes/instance**.
- `__slots__ = ("x", "y", "z")`: `PyObject` (16B) + 3 inline `PyObject*` pointers (24B) = **40 bytes/instance** (4–6× smaller RAM + ~20% faster attr access via fixed C offset).

**Caveats of `__slots__`:**
- Cannot attach arbitrary undeclared attributes (raises `AttributeError`).
- Subclasses without `__slots__` re-introduce `__dict__` and lose the savings.
- Weakrefs break unless `"__weakref__"` is explicitly included in `__slots__`.
- Multiple inheritance of two classes with non-empty `__slots__` fails with `TypeError: multiple bases have instance lay-out conflict`.

### `super()` & C3 Linearization MRO (Worked Diamond Example)

`super()` does **NOT** call "the parent class"—it dispatches to the **next class in `type(self).__mro__`**. CPython computes MRO using **C3 Linearization**, guaranteeing:
1. Subclasses always precede parents (**local precedence order**).
2. Base class declaration order is preserved (**monotonicity**).
3. Each class appears exactly once.

```python
class A:
    def run(self): print("A")

class B(A):
    def run(self): print("B"); super().run()

class C(A):
    def run(self): print("C"); super().run()

class D(B, C):
    def run(self): print("D"); super().run()
```

**Worked C3 Merge Calculation:**
```text
L[A] = [A, object]
L[B] = [B] + merge(L[A], [A])            = [B, A, object]
L[C] = [C] + merge(L[A], [A])            = [C, A, object]
L[D] = [D] + merge(L[B], L[C], [B, C])
     = [D] + merge([B, A, object], [C, A, object], [B, C])
       Pick B (head of list 1, not in tail of any list)
     = [D, B] + merge([A, object], [C, A, object], [C])
       A is in tail of list 2 -> skip! Pick C (head of list 2 & 3, not in any tail)
     = [D, B, C] + merge([A, object], [A, object])
       Pick A
     = [D, B, C, A, object]
```
Calling `D().run()` prints **`D → B → C → A`**. Notice `B`'s `super().run()` jumps **sideways** to `C`, NOT upward to `A`!

---

## A4. `asyncio` Event Loop Internals, State Machine & Structured Concurrency

### Event Loop Architecture (`selectors` + Ready Queue)

Under the hood, CPython's `asyncio.SelectorEventLoop` is a single-threaded loop running three things per tick:
1. **Run due `ready` callbacks** (`collections.deque` of `Handle` objects).
2. **Pop expired timers** from a min-heap (`self._scheduled`, sorted by `loop.time()` monotonic clock) and move them into `self._ready`.
3. **Call `selector.select(timeout)`** — wraps OS `epoll_wait` (Linux), `kqueue` (macOS/BSD), or `IOCP` (`ProactorEventLoop` on Windows). The OS puts the thread to sleep with 0% CPU until either an fd becomes readable/writable or the next timer deadline arrives.

```text
  ┌────────────────────────────────────────────┐
  │            Single Event Loop Thread        │
  │  1. Drain _ready deque (Handle callbacks)  │
  │  2. Move expired _scheduled heap -> _ready │
  │  3. epoll_wait / kqueue (sleep until I/O)  │
  │  4. Enqueue ready socket callbacks         │
  └────────────────────────────────────────────┘
```

### Coroutine / Future / Task State Machine

- **Coroutine (`async def`):** A suspended frame object (`coro.send(None)` advances to next `await`, returns yielded `Future`, or raises `StopIteration(value)`). Calling `my_coro()` does **nothing** until awaited or wrapped in a `Task`.
- **`Future`:** A placeholder result object with states `PENDING → FINISHED` (result or exception) or `CANCELLED`. Holds a list of `_callbacks` scheduled onto the event loop when resolved.
- **`Task(Future)`:** Wraps a coroutine and drives it via `task._step()`. Each time the coroutine awaits an unresolved `Future`, `Task` registers `task._wakeup` as a done-callback on that inner `Future` and yields control back to the loop.

### `TaskGroup` Structured Concurrency & Cancellation Semantics (Python 3.11+)

```python
async with asyncio.TaskGroup() as tg:
    t1 = tg.create_task(fetch_user(1))
    t2 = tg.create_task(fetch_orders(1))
# Guaranteed: both finished (or cancelled) before exiting block!
```

| Behavior | `asyncio.gather(*aws, return_exceptions=False)` | `asyncio.TaskGroup` (3.11+) |
|---|---|---|
| One task raises | First exception propagates; **sibling tasks keep running orphaned in the background**! | **Cancels all sibling tasks**, awaits their cleanup, raises `ExceptionGroup` |
| Error aggregation | Drops subsequent exceptions silently | Preserves **every** exception in `ExceptionGroup` (handle via `except*`) |
| Task lifetime | Can leak dangling tasks across request scopes | Strictly bounded to `async with` block |

**Cancellation Gotcha:** `task.cancel()` injects `asyncio.CancelledError` (a `BaseException` since 3.8, NOT `Exception`) at the next `await`. **Never catch `BaseException` and swallow `CancelledError`**. If cleanup requires awaiting I/O inside `finally`, guard it with `asyncio.shield()` only carefully (shielded tasks still need exception retrieval) or `except asyncio.CancelledError: await cleanup(); raise`.

---

## A5. GIL Internals, Free-Threaded Python (PEP 703) & Subinterpreters (PEP 734)

### How the GIL Works (New GIL, Python 3.2+)

The GIL is a single process-wide mutex protecting CPython's memory management (`ob_refcnt`, `pymalloc`, internal dict states).
- **Drop condition:** Thread checks `eval_breaker` flag between bytecode instructions. If another thread sets `gil_drop_request` after `sys.getswitchinterval()` (default **5 ms**), the holding thread drops the GIL and signals a condition variable.
- **I/O & C extensions:** Blocking OS calls (`socket.recv`, `file.read`, `time.sleep`) and native extensions (NumPy, Polars, cryptography, Rust/PyO3) wrap work in `Py_BEGIN_ALLOW_THREADS` / `Py_END_ALLOW_THREADS`, releasing the GIL so true multi-core parallelism happens inside C/Rust.
- **Convoy Effect:** Running 2+ CPU-bound Python threads alongside an I/O thread causes severe latency spikes because the I/O thread wakes up from `epoll`, requests the GIL, and waits behind CPU threads' 5ms slices—often taking 20–100ms under contention.

### PEP 703 (Free-Threaded CPython `python3.13t` / `3.14t`)

How CPython removed the GIL without breaking single-threaded performance:
1. **Biased Reference Counting:** Each object records its owning thread ID (`ob_tid`). The owning thread increments/decrements a non-atomic `ob_ref_local` field at full speed. Non-owning threads atomically update `ob_ref_shared`, merged lazily at GC safe points.
2. **Thread-safe `mimalloc` allocator:** Replaces `pymalloc` with lock-free per-thread heaps + safe reclamation (`qsbr` / quiescent-state-based reclamation) so reads of dicts/lists don't race against freeing.
3. **Stop-The-World (STW) GC & Critical Sections:** Per-object fine-grained mutexes (`PyMutex`, 1 byte) serialize mutations to shared containers (`dict`, `list`) while allowing lock-free reads.
4. **Status & Trade-offs:** Experimental in 3.13t (`--disable-gil`), officially supported optional build in 3.14t. Single-threaded overhead ~5–10%; C extensions declaring `Py_MOD_GIL_NOT_USED` stay unlocked, otherwise CPython **automatically re-enables the GIL** at runtime when an unported extension is imported!

### PEP 734 (Multiple Interpreters in Stdlib — `interpreters`)

Runs multiple isolated CPython interpreter states inside **one OS process**, each with its own **independent GIL**, builtins, and module globals. Much lighter than `multiprocessing` (no `fork`/spawn overhead) with safer isolation than raw threads (share data via immutable bytes/queues/shared memory rather than mutating shared dicts).

---

## A6. FastAPI & Pydantic v2 Internals (Rust Core Validation)

Pydantic v1 validated models in pure Python recursive loops. **Pydantic v2** compiles schemas once at class-definition time into a serialized `CoreSchema` executed by **`pydantic-core` (written in Rust using PyO3)**:

```text
Incoming JSON bytes (HTTP body)
  └── FastAPI reads body bytes
        └── pydantic-core (Rust, jiter SIMD-accelerated JSON parser)
              ├── Parses JSON & validates types DIRECTLY in Rust
              ├── Avoids creating intermediate Python dicts for invalid payloads!
              └── Constructs validated Python BaseModel instance via __dict__ fast path
```

- **Performance:** 5×–50× faster validation/serialization than Pydantic v1; `model_validate_json(raw_bytes)` bypasses Python's `json.loads()` entirely.
- **FastAPI `async def` vs `def` dispatch rule:**
  - `async def` route → executed directly on the main `asyncio` event loop thread. Any blocking call (`requests`, `psycopg2`, `time.sleep`, heavy CPU) freezes **all** concurrent requests.
  - Plain `def` route → FastAPI/Starlette dispatches it to AnyIO's worker **threadpool** (default 40 threads). Safe for blocking I/O, bounded by threadpool saturation under slow DBs.
  - `Depends()` with sync generator (`yield`) runs setup/teardown inside the threadpool; **always** tune `anyio.to_thread.current_default_thread_limiter().total_tokens` in production when mixing sync DB drivers.


---

# Deep Dive Part B: Complete Production Code Blueprints

## B1. Resilient Async HTTP Client (Semaphore + Exponential Backoff + Circuit Breaker)

Handles rate limiting, transient 5xx/429 errors with full-jitter backoff, timeouts, and cascading-failure protection via a 3-state circuit breaker (`CLOSED → OPEN → HALF_OPEN`).

```python
from __future__ import annotations

import asyncio
import enum
import random
import time
from dataclasses import dataclass, field
from typing import Any

import httpx


class CircuitState(enum.Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class CircuitOpenError(RuntimeError):
    """Raised immediately when the circuit breaker is open."""


@dataclass
class CircuitBreaker:
    failure_threshold: int = 5
    recovery_timeout: float = 30.0
    _state: CircuitState = field(default=CircuitState.CLOSED, init=False)
    _failure_count: int = field(default=0, init=False)
    _opened_at: float = field(default=0.0, init=False)

    def before_request(self) -> None:
        if self._state is CircuitState.OPEN:
            if (time.monotonic() - self._opened_at) >= self.recovery_timeout:
                self._state = CircuitState.HALF_OPEN
            else:
                raise CircuitOpenError("Circuit breaker is OPEN; failing fast")

    def record_success(self) -> None:
        self._failure_count = 0
        self._state = CircuitState.CLOSED

    def record_failure(self) -> None:
        self._failure_count += 1
        if self._failure_count >= self.failure_threshold or self._state is CircuitState.HALF_OPEN:
            self._state = CircuitState.OPEN
            self._opened_at = time.monotonic()


class ResilientAsyncClient:
    RETRYABLE_STATUS = frozenset({429, 500, 502, 503, 504})

    def __init__(
        self,
        base_url: str,
        *,
        max_concurrency: int = 20,
        max_retries: int = 3,
        base_backoff: float = 0.25,
        timeout: float = 5.0,
    ) -> None:
        self._semaphore = asyncio.Semaphore(max_concurrency)
        self._max_retries = max_retries
        self._base_backoff = base_backoff
        self._breaker = CircuitBreaker()
        self._client = httpx.AsyncClient(
            base_url=base_url,
            timeout=httpx.Timeout(timeout, connect=2.0),
            limits=httpx.Limits(max_connections=max_concurrency, max_keepalive_connections=max_concurrency),
        )

    async def __aenter__(self) -> ResilientAsyncClient:
        return self

    async def __aexit__(self, *_: Any) -> None:
        await self._client.aclose()

    async def get_json(self, path: str) -> dict[str, Any]:
        self._breaker.before_request()
        async with self._semaphore:
            last_exc: Exception | None = None
            for attempt in range(self._max_retries + 1):
                try:
                    resp = await self._client.get(path)
                    if resp.status_code in self.RETRYABLE_STATUS:
                        raise httpx.HTTPStatusError(
                            f"Retryable HTTP {resp.status_code}",
                            request=resp.request,
                            response=resp,
                        )
                    resp.raise_for_status()
                    self._breaker.record_success()
                    return resp.json()
                except (httpx.TimeoutException, httpx.TransportError, httpx.HTTPStatusError) as exc:
                    if isinstance(exc, httpx.HTTPStatusError) and exc.response.status_code not in self.RETRYABLE_STATUS:
                        raise  # Never retry 400/401/403/404
                    last_exc = exc
                    if attempt == self._max_retries:
                        break
                    # Full jitter: uniform random in [0, base * 2^attempt]
                    cap = self._base_backoff * (2 ** attempt)
                    await asyncio.sleep(random.uniform(0, cap))

            self._breaker.record_failure()
            assert last_exc is not None
            raise last_exc


async def fetch_batch(paths: list[str]) -> list[dict[str, Any]]:
    async with ResilientAsyncClient("https://api.example.com", max_concurrency=10) as client:
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(client.get_json(p)) for p in paths]
    return [t.result() for t in tasks]
```

**Interview Talking Points:**
- Why **full jitter** (`random.uniform(0, cap)`)? Prevents synchronized **thundering herd** retry storms when an upstream recovers.
- Why check `CircuitBreaker` **outside** retry loops? Avoids waiting through 3 retries when the dependency is already known dead.
- Why `asyncio.TaskGroup`? Guarantees no orphaned HTTP requests leak if one item fails permanently.

---

## B2. Thread-Safe Context-Managed DB Connection Pool

Demonstrates bounded resource pooling, blocking acquire with timeout, health check validation, rollback-on-exception, and clean shutdown—no leaked connections.

```python
from __future__ import annotations

import queue
import threading
import time
from collections.abc import Callable, Generator
from contextlib import contextmanager
from typing import Protocol


class DBConnection(Protocol):
    def ping(self) -> bool: ...
    def rollback(self) -> None: ...
    def commit(self) -> None: ...
    def close(self) -> None: ...


class PoolExhaustedError(TimeoutError):
    pass


class ConnectionPool:
    def __init__(
        self,
        factory: Callable[[], DBConnection],
        *,
        min_size: int = 2,
        max_size: int = 10,
        acquire_timeout: float = 3.0,
        max_idle_seconds: float = 300.0,
    ) -> None:
        if not (1 <= min_size <= max_size):
            raise ValueError("Require 1 <= min_size <= max_size")
        self._factory = factory
        self._max_size = max_size
        self._acquire_timeout = acquire_timeout
        self._max_idle_seconds = max_idle_seconds
        self._idle: queue.LifoQueue[tuple[DBConnection, float]] = queue.LifoQueue(maxsize=max_size)
        self._lock = threading.Lock()
        self._created = 0
        self._closed = False

        for _ in range(min_size):
            self._idle.put((self._create(), time.monotonic()))

    def _create(self) -> DBConnection:
        with self._lock:
            if self._created >= self._max_size:
                raise PoolExhaustedError("Max pool size reached")
            self._created += 1
        try:
            return self._factory()
        except Exception:
            with self._lock:
                self._created -= 1
            raise

    def _discard(self, conn: DBConnection) -> None:
        try:
            conn.close()
        finally:
            with self._lock:
                self._created -= 1

    def _acquire(self) -> DBConnection:
        deadline = time.monotonic() + self._acquire_timeout
        while True:
            if self._closed:
                raise RuntimeError("Connection pool is closed")
            try:
                conn, last_used = self._idle.get_nowait()
                if (time.monotonic() - last_used) > self._max_idle_seconds or not conn.ping():
                    self._discard(conn)
                    continue
                return conn
            except queue.Empty:
                with self._lock:
                    can_grow = self._created < self._max_size
                if can_grow:
                    try:
                        return self._create()
                    except PoolExhaustedError:
                        pass
                remaining = deadline - time.monotonic()
                if remaining <= 0:
                    raise PoolExhaustedError(f"Timed out after {self._acquire_timeout}s")
                try:
                    conn, _ = self._idle.get(timeout=remaining)
                    if conn.ping():
                        return conn
                    self._discard(conn)
                except queue.Empty:
                    raise PoolExhaustedError(f"Timed out after {self._acquire_timeout}s")

    @contextmanager
    def connection(self) -> Generator[DBConnection, None, None]:
        conn = self._acquire()
        try:
            yield conn
            conn.commit()
        except BaseException:
            conn.rollback()
            raise
        finally:
            if self._closed:
                self._discard(conn)
            else:
                self._idle.put((conn, time.monotonic()))

    def close(self) -> None:
        self._closed = True
        while True:
            try:
                conn, _ = self._idle.get_nowait()
            except queue.Empty:
                break
            self._discard(conn)
```

---

## B3. Data Descriptor Validator + Plugin Registry (`__init_subclass__` vs Metaclass)

Modern Python prefers **`__init_subclass__`** (PEP 487) over metaclasses for registration, avoiding metaclass conflicts in multiple inheritance.

```python
from __future__ import annotations

from typing import Any


class RangeValidated:
    """Data descriptor validating numeric bounds using __set_name__ (PEP 487)."""

    def __init__(self, *, min_value: float, max_value: float) -> None:
        self.min_value = min_value
        self.max_value = max_value
        self.private_name = ""

    def __set_name__(self, owner: type, name: str) -> None:
        self.private_name = f"_validated_{name}"

    def __get__(self, obj: object | None, objtype: type | None = None) -> Any:
        if obj is None:
            return self
        return getattr(obj, self.private_name)

    def __set__(self, obj: object, value: float) -> None:
        if not isinstance(value, (int, float)) or isinstance(value, bool):
            raise TypeError(f"{self.private_name} must be numeric, got {type(value).__name__}")
        if not (self.min_value <= value <= self.max_value):
            raise ValueError(f"{self.private_name} must be in [{self.min_value}, {self.max_value}], got {value}")
        setattr(obj, self.private_name, value)


class PaymentProcessor:
    """Auto-registers every concrete subclass without a custom metaclass."""

    _registry: dict[str, type[PaymentProcessor]] = {}
    fee_pct = RangeValidated(min_value=0.0, max_value=15.0)

    def __init_subclass__(cls, provider: str | None = None, **kwargs: Any) -> None:
        super().__init_subclass__(**kwargs)
        if provider is None:
            raise TypeError(f"{cls.__name__} must pass provider='...' keyword argument")
        if provider in cls._registry:
            raise ValueError(f"Duplicate payment provider: {provider!r}")
        cls._registry[provider] = cls

    def __init__(self, fee_pct: float) -> None:
        self.fee_pct = fee_pct  # Triggers RangeValidated.__set__

    @classmethod
    def create(cls, provider: str, fee_pct: float) -> PaymentProcessor:
        return cls._registry[provider](fee_pct=fee_pct)


class StripeProcessor(PaymentProcessor, provider="stripe"):
    pass


class RazorpayProcessor(PaymentProcessor, provider="razorpay"):
    pass
```

---

## B4. `pytest` Production Suite (Fixtures, `monkeypatch`, Asyncio & Hypothesis Property Tests)

```python
from __future__ import annotations

import pytest
from hypothesis import given, strategies as st


def normalize_currency(amount_cents: int, rate: float) -> int:
    if amount_cents < 0 or rate <= 0:
        raise ValueError("Invalid amount or rate")
    return round(amount_cents * rate)


@pytest.fixture
def sample_breaker() -> CircuitBreaker:
    return CircuitBreaker(failure_threshold=2, recovery_timeout=10.0)


def test_circuit_breaker_opens_and_recovers(sample_breaker: CircuitBreaker, monkeypatch: pytest.MonkeyPatch) -> None:
    now = [100.0]
    monkeypatch.setattr("time.monotonic", lambda: now[0])

    sample_breaker.record_failure()
    sample_breaker.before_request()  # Still CLOSED after 1 failure
    sample_breaker.record_failure()  # Threshold hit -> OPEN

    with pytest.raises(CircuitOpenError):
        sample_breaker.before_request()

    now[0] = 111.0  # Advance past recovery_timeout
    sample_breaker.before_request()  # Transitions to HALF_OPEN
    sample_breaker.record_success()  # Back to CLOSED
    assert sample_breaker._state is CircuitState.CLOSED


@pytest.mark.parametrize(
    ("cents", "rate", "expected"),
    [(0, 1.5, 0), (100, 1.0, 100), (100, 0.855, 86)],
)
def test_normalize_currency_examples(cents: int, rate: float, expected: int) -> None:
    assert normalize_currency(cents, rate) == expected


# Property-based test: catches edge cases example-based tests miss (overflow, NaN, rounding)
@given(
    amount=st.integers(min_value=0, max_value=10_000_000),
    rate=st.floats(min_value=0.001, max_value=1000.0, allow_nan=False, allow_infinity=False),
)
def test_normalize_currency_invariants(amount: int, rate: float) -> None:
    result = normalize_currency(amount, rate)
    assert isinstance(result, int)
    assert result >= 0
```


---

# Deep Dive Part C: Production War Stories & Troubleshooting Runbooks

## C1. Outage #1: FastAPI Event Loop Freeze (p99 Jumped 15ms → 18s at 20% CPU)

- **Symptom:** Requests time out with HTTP 504; health check `/healthz` stops responding; CPU sits low (~18%).
- **Diagnosis Commands:**
  ```bash
  # Sample live Python stack traces with zero restart & <1% overhead
  py-spy top --pid $(pgrep -f uvicorn)
  py-spy dump --pid $(pgrep -f uvicorn) | head -n 60
  # Enable asyncio slow callback warnings in staging
  PYTHONASYNCIODEBUG=1 uvicorn app.main:app
  ```
- **Evidence:** `py-spy dump` shows the main `asyncio` thread stuck inside `ssl.read` → `urllib3` → `requests.get()` or synchronous `boto3.client("s3").put_object()` inside an `async def` route.
- **Root Cause:** Synchronous blocking I/O inside an `async def` handler hijacked the single event loop thread for 2–5s per call, starving every other socket on the worker.
- **Fix:** Replace `requests` with shared `httpx.AsyncClient` (lifespan singleton); wrap unavoidable sync SDK calls in `await asyncio.to_thread(fn, *args)` or declare the endpoint as plain `def`.
- **Prevention:** Add Ruff rule `ASYNC` (`ASYNC210`, `ASYNC220`, `ASYNC251`) in CI and monitor `event_loop_lag_seconds` histogram (alert when p99 > 100ms).

## C2. Outage #2: Gradual RSS Memory Leak in Celery/Gunicorn Workers (OOMKill Exit 137 Every 6h)

- **Symptom:** Worker memory climbs monotonically from 250 MiB to 4 GiB limit, then Kubernetes kills it with exit code `137`.
- **Diagnosis Commands:**
  ```bash
  # Attach memray live to see BOTH Python and native C allocations
  memray attach $(pgrep -f celery) --duration 60 -o leak.bin
  memray flamegraph leak.bin --leaks
  # Check live top allocation diffs inside Python process
  python -c "import tracemalloc; ..."  # Or expose debug endpoint guarded by admin auth
  ```
- **Evidence:** Flamegraph points to an unbounded `@lru_cache` on a method holding `self` references, plus a module-level `dict[str, list[bytes]]` cache with no TTL/eviction, plus cyclic traceback objects retained by `except Exception as e: errors.append(e)`.
- **Root Cause:** (1) `@lru_cache` keyed by `(self, arg)` pins every instance forever. (2) Holding exception instances retains entire call-frame locals via `__traceback__`. (3) Even after freeing small objects, `pymalloc` arenas stay pinned by surviving objects.
- **Fix:** Replace `@lru_cache` on methods with `cachetools.TTLCache` / Redis; store formatted strings instead of live exception objects; run Gunicorn `--max-requests 1000 --max-requests-jitter 100` (safety net, not root fix); use `gc.freeze()` before fork.
- **Prevention:** Run soak tests comparing RSS delta after 10k requests; alert on sustained RSS slope > 5% / hour.

## C3. Outage #3: `multiprocessing` Deadlock After `fork()` Inside Multi-Threaded App

- **Symptom:** Worker hangs permanently at 0% CPU right after spawning a `multiprocessing.Pool` in a service using logging, `boto3`, or OpenTelemetry threads.
- **Diagnosis Commands:**
  ```bash
  # Inspect kernel futex wait + Python stack on hung child PID
  cat /proc/<child_pid>/wchan        # Shows futex_wait_queue_me
  py-spy dump --pid <child_pid>      # Stuck inside logging._lock.acquire() or malloc lock
  ```
- **Evidence:** Child process acquired a mutex (logging handler lock, `urllib3` pool lock, or OpenTelemetry batch exporter lock) that was **already locked** by another thread in the parent at the instant `fork()` copied memory. That thread does not exist in the child, so the lock is never released.
- **Root Cause:** Calling `os.fork()` in a multi-threaded process (default on Linux before Python 3.14).
- **Fix:** Explicitly switch start method: `multiprocessing.set_start_method("spawn", force=True)` or `forkserver` (Python 3.14 changes Linux default away from `fork`).
- **Prevention:** Ban raw `fork` in services with background threads (OTel, Sentry, DB pools, async runtimes); prefer `ProcessPoolExecutor(mp_context=multiprocessing.get_context("spawn"))`.

## C4. Outage #4: Reference Cycle + `__del__` / Async Generator Unclosed DB Connections

- **Symptom:** PostgreSQL hits `FATAL: remaining connection slots are reserved for non-replication superuser connections` during traffic spikes despite `pool_size=20`.
- **Diagnosis Commands:**
  ```bash
  # Inspect leaked/unclosed async generators & tasks
  PYTHONWARNINGS=default python -m pytest
  # Check pg_stat_activity idle-in-transaction sessions
  psql -c "SELECT state, count(*), max(now()-state_change) FROM pg_stat_activity GROUP BY 1;"
  ```
- **Evidence:** Hundreds of connections stuck in `idle in transaction` inside FastAPI streaming responses using `async def gen(): async with session() as s: yield ...`.
- **Root Cause:** When clients disconnect mid-stream, Starlette cancels iteration; if the async generator is not explicitly closed via `await aget.aclose()`, cleanup inside `finally` waits until cyclic GC runs (seconds/minutes later).
- **Fix:** Ensure streaming generators exit via `try ... finally` and explicitly close with `contextlib.aclosing()`; pass `statement_timeout` & `idle_in_transaction_session_timeout` on Postgres role.
- **Prevention:** Use `PgBouncer` in transaction pooling mode and enforce strict `max_overflow` + pool checkout timeout alerting.

## C5. Outage #5: GIL Convoy Effect Crushing API Latency During Background Data Export

- **Symptom:** Adding an in-process CSV/JSON export thread causes API endpoint p99 latency to spike from 25ms to 450ms whenever 2+ exports run simultaneously.
- **Diagnosis Commands:**
  ```bash
  # Measure GIL contention / thread switching
  py-spy top --pid <pid> --native --gil
  python -c "import sys; print(sys.getswitchinterval())"  # Default 0.005s (5ms)
  ```
- **Evidence:** `py-spy --gil` shows the HTTP serving thread spending 80% of wall time waiting to re-acquire the GIL while 2 export threads alternate burning full 5ms slices in pure Python loops.
- **Root Cause:** **GIL convoy effect** between CPU-bound Python threads and an I/O-bound request thread in the same interpreter.
- **Fix:** Move exports out of the web process into Celery/queue workers (separate OS processes), or run in `ProcessPoolExecutor(max_workers=2)`. Never mix pure-Python CPU batching with latency-sensitive API threads.
- **Prevention:** Separate Kubernetes deployments for `web-api` and `batch-worker` pods with independent HPA rules.

---

# Deep Dive Part D: 28 Senior/Staff Python Interview Questions & Deep Answers

### Internals & Memory
1. **Why is `a = 256; b = 256; a is b` True, while `a = 257; b = 257; a is b` can be False?**
   CPython pre-allocates singletons for integers `-5..256`. Outside that range, separate runtime allocations produce distinct `PyObject` addresses—though two identical literals in the *same* compiled code object may be deduplicated by the compiler constant pool. Always use `==` for values, `is` only for `None`/sentinels.
2. **What is the actual difference between `sys.getsizeof(obj)` and real memory usage?**
   `sys.getsizeof()` returns only the **shallow** byte size of `obj` itself (e.g., `list` header + array of `PyObject*` pointers). It excludes all referenced elements. Use `tracemalloc` or `memray` for deep/retained memory.
3. **Why does Python's `dict` preserve insertion order since 3.7 AND use less RAM than 3.5?**
   Raymond Hettinger's **compact dict** splits storage into a sparse `indices` array (int8/int16/int32 offsets into entries) and a dense `entries` array (`[hash, key, value]` appended in insertion order). No wasted empty slots for full 24-byte entries—saves ~20–25% RAM and speeds up iteration.
4. **How do `dict` key lookups stay O(1) despite hash collisions, and why is hash randomization (`PYTHONHASHSEED`) enabled?**
   CPython uses **open addressing with pseudo-random probing** (`j = (5*j + 1 + perturb) % size; perturb >>= 5`). `PYTHONHASHSEED` adds a per-process SipHash secret to prevent attackers from crafting colliding keys (HashDoS turning O(n) inserts into O(n²)).
5. **What happens internally when you mutate a `dict` during iteration?**
   The dict iterator tracks `ma_version_tag` / `used` count; resizing or changing size raises `RuntimeError: dictionary changed size during iteration`. Mutating an *existing* key's value is allowed (though discouraged for clarity).
6. **Why are `tuple`s faster and smaller than `list`s for fixed records?**
   Tuples are immutable, so CPython omits over-allocation headroom, caches small empty/short tuples in a freelist, and skips container GC tracking if all elements are immutable scalars (e.g., `(int, str)`).
7. **Explain `copy.copy()` vs `copy.deepcopy()` and the `memo` dict.**
   `copy()` copies only the outer container (inner mutable elements remain aliased). `deepcopy()` recursively clones reachable objects while passing a `memo` dict (`id(old) -> new`) to preserve shared references and prevent infinite recursion on cyclic graphs.

### Object Model, Descriptors & Typing
8. **Explain the difference between `__new__` and `__init__`.**
   `__new__(cls, ...)` allocates and returns the new instance (required when subclassing immutable types like `int`, `str`, `tuple`, or implementing singletons). `__init__(self, ...)` initializes attributes on the already-created instance and must return `None`.
9. **When does `__getattr__` fire vs `__getattribute__`?**
   `__getattribute__` intercepts **every** attribute lookup unconditionally (easy to cause infinite recursion unless delegating to `super().__getattribute__`). `__getattr__` is a fallback called **only** when normal lookup (data descriptor → `__dict__` → non-data descriptor → class MRO) raises `AttributeError`.
10. **Why does `class A: x = []` leak state across instances?**
    `x` lives on `A.__dict__`, shared by every instance. Doing `self.x.append(1)` mutates the class list in place instead of shadowing it on `self.__dict__`. Always initialize mutable fields inside `__init__` (or `dataclass` `field(default_factory=list)`).
11. **What is the difference between `isinstance(x, Foo)` and structural subtyping (`typing.Protocol`)?**
    `isinstance` checks nominal inheritance (`Foo` in MRO or ABC virtual subclass). `Protocol` enables static duck typing checked by mypy/pyright with zero runtime inheritance coupling; add `@runtime_checkable` only for shallow `isinstance` checks (does not verify signatures).
12. **What is `TypeVar` covariance vs contravariance vs invariance?**
    `Sequence[Dog]` is a subtype of `Sequence[Animal]` (**covariant**, read-only). `list[Dog]` is **NOT** a subtype of `list[Animal]` (**invariant**, read/write—otherwise you could append a `Cat`!). Function parameter types are **contravariant** (`Callable[[Animal], None]` can substitute for `Callable[[Dog], None]`).
13. **Why is `from __future__ import annotations` (PEP 563) sometimes problematic with Pydantic/FastAPI?**
    It turns all annotations into raw strings at runtime, requiring `get_type_hints()` evaluation later. Local types defined inside functions or conditional `TYPE_CHECKING` blocks fail runtime resolution. Python 3.14 adopts **PEP 649** (deferred annotation evaluation) to solve this cleanly.
14. **How does `functools.singledispatch` differ from method overriding?**
    `singledispatch` implements **external** polymorphism based on the type of the first argument without modifying existing classes (great for serializers/renderers).

### Generators, Decorators & Context Managers
15. **What is the difference between an `Iterable`, an `Iterator`, and a `Generator`?**
    `Iterable` implements `__iter__()` (returns a fresh iterator). `Iterator` implements `__iter__()` (returns `self`) and `__next__()`. `Generator` is a specific iterator built by `yield` that also supports `.send()`, `.throw()`, and `.close()`.
16. **How do you write a decorator that works BOTH with `@dec` and `@dec(arg=1)`?**
    Check `def dec(func=None, *, arg=1):` — if `func is None`, return a partial/wrapper factory expecting `func`; otherwise wrap `func` immediately. Always preserve metadata with `@functools.wraps(func)`.
17. **What does returning `True` from `__exit__` in a context manager do?**
    It **suppresses** the exception raised inside the `with` block! Returning `None`/`False` lets the exception propagate normally.
18. **Why does `x = [lambda: i for i in range(3)]` return `[2, 2, 2]`?**
    **Late-binding closure:** All three lambdas close over the *cell variable* `i`, not its value at creation time. By execution time, `i == 2`. Fix: bind default argument `lambda i=i: i` or `functools.partial`.
19. **How does `yield from subgen` differ from `for x in subgen: yield x`?**
    `yield from` delegates transparently—forwarding `.send()`, `.throw()`, `.close()`, and capturing the subgenerator's `return value` (`StopIteration.value`). Also avoids extra Python frame overhead per yielded item.

### Concurrency, `asyncio` & Performance
20. **Why is `asyncio.Semaphore` unsafe if created at module import time in older Python / multi-loop tests?**
    In older Python versions it bound to whatever loop existed at creation; in pytest with per-test event loops, module-level `asyncio.Lock()`/`Semaphore()` can attach to a closed loop. Always instantiate async synchronization primitives **inside** an async lifespan/factory function.
21. **What is `asyncio.shield(coro)` and its subtle trap?**
    `shield` protects an inner task from outer cancellation, **but** if the inner task later raises an exception and nobody kept a reference to it, Python emits `Task exception was never retrieved` (and it may leak silently). Store a reference and attach a done-callback.
22. **When should you use `uvloop`?**
    On Linux/macOS services running high-RPS `asyncio` (FastAPI/aiohttp), `uvloop` replaces the pure-Python loop policy with a Cython wrapper around `libuv` (Node.js's loop), delivering ~2× higher throughput and lower tail latency for socket I/O. (Not supported on Windows.)
23. **Why does Python `threading` NOT make `sum(x*x for x in range(10**7))` faster?**
    The GIL serializes Python bytecode execution across CPU threads. Worse, adding threads makes it **slower** due to GIL acquire/release lock ping-pong and cache-line bouncing. Use `multiprocessing`, NumPy/Polars (releases GIL in C/Rust), or `python3.14t` free-threaded build.
24. **How do you cancel a task cleanly AND avoid leaking `CancelledError`?**
    Never do `except BaseException: pass`. Catch `asyncio.CancelledError`, perform quick non-blocking/bounded cleanup, then `raise`. In Python 3.11+, use `async with asyncio.timeout(5.0):` instead of manual `wait_for` gymnastics.
25. **Why can `list.insert(0, x)` destroy API latency on large collections?**
    Python `list` is a contiguous dynamic array (`PyObject**`). Inserting/popping at index 0 shifts all `n` pointers (`O(n)`). Use `collections.deque` (doubly-linked list of blocks) for `O(1)` `appendleft()` / `popleft()`.
26. **What is the difference between `queue.Queue`, `asyncio.Queue`, and `multiprocessing.Queue`?**
    `queue.Queue` uses OS threading locks (blocks event loop if used in `async def`). `asyncio.Queue` is non-thread-safe, coroutine-aware (`await q.get()`). `multiprocessing.Queue` uses OS pipes + pickle serialization across processes.
27. **How do you safely share a 2 GB NumPy array across 8 worker processes without copying 16 GB RAM?**
    Use **`multiprocessing.shared_memory.SharedMemory`** (POSIX shm) or memory-mapped files (`np.memmap(..., mode='r')`). Each worker maps the same physical OS pages with zero pickle copying.
28. **Explain how `uv` installs Python packages 10–100× faster than `pip`.**
    Written in Rust with a global content-addressed cache using **reflinks/hardlinks** (zero file copying on APFS/btrfs), parallel HTTP range requests to read wheel metadata without downloading full archives, PubGrub SAT-like dependency resolution, and lockfile reproducibility (`uv.lock`).


---

# Deep Dive Part E: ORM Internals & Production Algorithmic Templates

## E1. SQLAlchemy 2.0 Async & Django ORM N+1 Elimination

| Pattern | SQL Emitted (100 orders) | Fix |
|---|---|---|
| Naive loop: `[o.customer.email for o in orders]` | **101 queries** (N+1) | **Django:** `Order.objects.select_related("customer")` (**1 JOIN**) · **SQLAlchemy:** `select(Order).options(joinedload(Order.customer))` |
| Many-to-many / reverse FK: `[o.items.all() for o in orders]` | **101 queries** (N+1) | **Django:** `Order.objects.prefetch_related("items")` (**2 queries**) · **SQLAlchemy:** `selectinload(Order.items)` (**2 queries**) |
| Async SQLAlchemy lazy attribute access (`order.customer`) | **`MissingGreenlet` crash!** | Never rely on implicit lazy I/O in async mode; set `lazy="raise"` on relationships + explicit eager loads |
| `select(Order)` on 1M rows | Loads 1M full ORM objects into RAM | **Django:** `.iterator(chunk_size=1000)` / `.values_list()` · **SQLAlchemy:** `session.stream_scalars(stmt)` |
| Concurrent FastAPI requests sharing 1 `AsyncSession` | **Corrupted transaction state / race** | Always create **one `AsyncSession` per request** via `Depends(get_db)`; share only the `AsyncEngine`! |

### Production SQLAlchemy 2.0 Async Engine & Dependency Setup

```python
from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

engine = create_async_engine(
    "postgresql+asyncpg://app:secret@pgbouncer:6432/prod",
    pool_size=10,
    max_overflow=20,
    pool_pre_ping=True,      # Detects stale TCP sockets dropped by firewall/PgBouncer
    pool_recycle=1800,       # Recycle connections every 30 min
    connect_args={"statement_cache_size": 0},  # REQUIRED for PgBouncer transaction pooling!
)

SessionLocal = async_sessionmaker(bind=engine, expire_on_commit=False, autoflush=False)

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with SessionLocal() as session:
        try:
            yield session
            await session.commit()
        except BaseException:
            await session.rollback()
            raise
```

> **Why `expire_on_commit=False`?** Without it, accessing `user.id` after `await session.commit()` triggers an implicit lazy `SELECT` inside async code and raises `MissingGreenlet`.

---

## E2. Thread-Safe Token Bucket Rate Limiter (System Design Favorite)

```python
import threading
import time


class TokenBucketRateLimiter:
    """Allows bursts up to `capacity` while enforcing steady `refill_rate` req/sec."""

    def __init__(self, *, capacity: float, refill_rate: float) -> None:
        if capacity <= 0 or refill_rate <= 0:
            raise ValueError("capacity and refill_rate must be positive")
        self._capacity = capacity
        self._refill_rate = refill_rate
        self._tokens = capacity
        self._last_refill = time.monotonic()
        self._lock = threading.Lock()

    def allow(self, tokens: float = 1.0) -> bool:
        with self._lock:
            now = time.monotonic()
            elapsed = now - self._last_refill
            self._tokens = min(self._capacity, self._tokens + elapsed * self._refill_rate)
            self._last_refill = now
            if self._tokens >= tokens:
                self._tokens -= tokens
                return True
            return False
```

---

## E3. Bounded LRU Cache (`OrderedDict`, O(1) Get & Put)

```python
from collections import OrderedDict
from typing import Generic, TypeVar

K = TypeVar("K")
V = TypeVar("V")


class LRUCache(Generic[K, V]):
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be > 0")
        self._capacity = capacity
        self._store: OrderedDict[K, V] = OrderedDict()

    def get(self, key: K) -> V | None:
        if key not in self._store:
            return None
        self._store.move_to_end(key)  # Mark as most-recently used in O(1)
        return self._store[key]

    def put(self, key: K, value: V) -> None:
        if key in self._store:
            self._store.move_to_end(key)
        self._store[key] = value
        if len(self._store) > self._capacity:
            self._store.popitem(last=False)  # Evict least-recently used in O(1)
```

---

## E4. Bounded `asyncio.Queue` Producer–Consumer with Backpressure & Graceful Drain

```python
import asyncio
from collections.abc import Awaitable, Callable

_SENTINEL = object()


async def run_pipeline(
    items: list[str],
    handler: Callable[[str], Awaitable[None]],
    *,
    num_workers: int = 8,
    max_queue_size: int = 100,
) -> None:
    queue: asyncio.Queue[str | object] = asyncio.Queue(maxsize=max_queue_size)

    async def worker() -> None:
        while True:
            item = await queue.get()
            try:
                if item is _SENTINEL:
                    return
                assert isinstance(item, str)
                await handler(item)
            finally:
                queue.task_done()

    async with asyncio.TaskGroup() as tg:
        for _ in range(num_workers):
            tg.create_task(worker())

        for item in items:
            await queue.put(item)  # Applies backpressure when queue hits max_queue_size!

        for _ in range(num_workers):
            await queue.put(_SENTINEL)

        await queue.join()
```

---

## E5. Python Profiling & Debugging Quick Matrix

| Symptom | Tool | Exact Command |
|---|---|---|
| High CPU in live prod | `py-spy` | `py-spy record -o profile.svg --pid <PID> --duration 30` |
| Event loop blocked / GIL wait | `py-spy` | `py-spy top --pid <PID> --gil --native` |
| Slow function in dev/test | `cProfile` | `python -m cProfile -s tottime script.py \| head -n 25` |
| Memory leak (Python + C) | `memray` | `memray run -o out.bin app.py && memray flamegraph out.bin --leaks` |
| Python-only alloc diff | `tracemalloc` | `snap2.compare_to(snap1, "lineno")[:10]` |
| Import latency bottleneck | CPython flag | `python -X importtime -c "import app.main" 2>&1 \| sort -k3 -n \| tail -20` |
| Static type errors | `mypy` / `pyright` | `uv run pyright --level error` |
| Lint + format + async rules | `ruff` | `uv run ruff check --select E,F,I,B,ASYNC,UP .` |
| Dependency vulnerabilities | `pip-audit` | `uv export --frozen \| pip-audit -r /dev/stdin` |
