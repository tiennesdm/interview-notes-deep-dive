# Python Learning Guide: Zero to Mastery

> **A step-by-step tutorial textbook** — written in plain English with analogies, progressive runnable code, expected outputs, ASCII diagrams, mini-projects, and hands-on exercises with complete solutions. This is *not* an interview Q&A sheet; read it sequentially, type the code, run it, and break it on purpose to learn deeply.

---

## Course Overview

Python is the world's most versatile language for **backend APIs, automation, data engineering, scripting, and AI**. Its superpower is readability: well-written Python reads like structured English while giving you access to an industrial-strength ecosystem.

- **Audience:** Complete beginners through working developers wanting true fluency and production mastery.
- **Python Version:** Written for **Python 3.13+** (with notes on **free-threaded Python 3.14t** in Module 4).
- **Estimated Total Time:** 6–8 weeks at 60–90 minutes/day (or 2 focused weekends for an accelerated pass).
- **Companion Volume:** Pair with `09_Python_Interview_Notes.md` once you finish this textbook to practice rapid-fire Q&A.

### Prerequisites

- Basic computer literacy (creating folders, using a text editor, installing apps).
- Zero prior programming experience required for Module 1.
- A macOS, Linux, or Windows (WSL2 recommended) machine with internet access.

### Recommended 8-Week Study Timeline

| Week | Focus | Outcome |
| :--- | :--- | :--- |
| **Week 1** | Module 1 (Setup, first scripts, mental models) | Comfortable running Python with `uv` and writing simple scripts |
| **Week 2** | Module 2 (Types, control flow, functions) | Able to express logic cleanly without copy-pasting |
| **Week 3** | Module 2 (Collections, comprehensions, I/O, errors, modules) | Able to process real files, CSVs, and JSON safely |
| **Week 4** | Module 3 (OOP, decorators, generators, context managers) | Writes idiomatic, Pythonic abstractions |
| **Week 5** | Module 3 (Typing, Pydantic, FastAPI, `pytest`, DBs, `httpx`) | Can build, test, and document a real REST API |
| **Week 6** | Module 4 (`asyncio`, threads, processes, GIL/3.14t, GC, profiling) | Picks the right concurrency model and tunes performance |
| **Week 7** | Module 5 (Build all 3 Mini-Projects) | Portfolio-ready CLI, REST API, and async service |
| **Week 8** | Module 6 & 7 (10 Exercises + Mistakes Audit + Checklist) | Verified mastery across every layer |

### Learning Objectives

By the end of this book, you will be able to:

1. Set up reproducible Python environments using `uv` and `venv` without polluting your system Python.
2. Explain how Python executes code, stores references in memory, and manages mutability.
3. Choose the right built-in data structure (`list`, `tuple`, `dict`, `set`) based on behavior and performance.
4. Design clean modules using OOP, dataclasses, decorators, generators, and context managers.
5. Build, validate, and test production-style REST APIs with **FastAPI**, **Pydantic v2**, **SQLite/SQLAlchemy**, **`httpx`**, and **`pytest`**.
6. Choose accurately between `asyncio`, `threading`, `multiprocessing`, and free-threaded **3.14t**.
7. Profile slow or memory-hungry Python code, package it with `pyproject.toml`, and ship it inside a lean Docker container.

---

## Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
- [Module 2: Core Foundations](#module-2-core-foundations)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
- [Module 6: 10 Practice Exercises with Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 What Python Actually Is (and How It Runs)

Think of Python as a **bilingual interpreter** sitting next to you: you write instructions in clean, English-like syntax, and Python translates them into actions your computer's CPU can perform.

Behind the scenes, standard CPython runs your file in three quiet steps:

```text
+-------------+     compile     +----------------+     execute     +-----------------------+
|  hello.py   | --------------> |  Bytecode      | --------------> | Python Virtual        |
| (your code) |                 | (.pyc / memory)|                 | Machine (PVM) -> CPU  |
+-------------+                 +----------------+                 +-----------------------+
```

- **You don't manually compile** Python before running it — CPython compiles `.py` source to bytecode automatically and executes it immediately.
- **Why this matters:** You get super-fast iteration ("save and run"), plus cross-platform portability. The trade-off is that pure Python loops are slower than C or Rust — which is why heavy libraries like NumPy, Polars, and Pydantic v2 do their inner loops in C/Rust while giving you a friendly Python interface.

### 1.2 Core Mental Model: Sticky Notes, Not Boxes

Many beginners imagine a variable as a *box* holding a value. In Python, that metaphor breaks down quickly. A much better analogy is **sticky notes (labels) attached to objects in memory**:

```python
a = [1, 2, 3]
b = a          # 'b' is a second sticky note on the SAME list object!
b.append(4)
print(a)       # [1, 2, 3, 4]  <-- Both labels point to the same list!
```

When you write `x = 10`, Python creates an integer object `10` somewhere in memory and sticks the label `x` on it. Reassigning `x = 20` moves the sticky note — it does *not* overwrite the `10` object.

> **Analogy:** Changing `x = 20` moves your name tag to a new house. Calling `b.append(4)` paints a new room inside the shared house that both `a` and `b` point to.

### 1.3 Modern Setup: Python 3.13+, `uv`, and `venv`

Never install random packages into your operating system's default Python. Always isolate each project in its own **virtual environment** — think of it as a separate kitchen for each recipe so spices never collide.

Today, the gold-standard tool is **`uv`** (written in Rust — 10–100× faster than `pip`, and manages Python versions, virtual environments, and lockfiles in one place).

```bash
# 1. Install uv (macOS / Linux)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Verify uv
uv --version

# 2. Install Python 3.13 (uv downloads it cleanly without touching system Python)
uv python install 3.13

# 3. Create a brand-new project folder
uv init my-first-app
cd my-first-app

# 4. Run Python inside the project's managed environment
uv run python --version
```

**Expected Output:**

```text
uv 0.5.x
Python 3.13.x
```

**Traditional `venv` Fallback** (built into Python if you don't have `uv`):

```bash
python3 -m venv .venv
source .venv/bin/activate      # On Windows PowerShell: .venv\Scripts\Activate.ps1
python --version
pip install requests
deactivate                     # Exit the virtual environment
```

### 1.4 Your First Program & Using the REPL

The **REPL** (Read-Eval-Print Loop) is Python's instant scratchpad. Type `uv run python` (or `python3`) and experiment:

```python
>>> 2 + 2
4
>>> "hi! " * 3
'hi! hi! hi! '
>>> exit()
```

Now create a real file called `hello.py`:

```python
"""My very first Python script."""

# Ask the user for their name (input always returns a string!)
name = input("What is your name? ").strip()
years = int(input("How many years have you coded? "))

# An f-string cleanly embeds variables inside text
print(f"Welcome, {name}! In 1 year you'll have {years + 1} year(s) of Python grit.")
```

Run it from your terminal:

```bash
uv run python hello.py
```

**Expected Output:**

```text
What is your name? Maya
How many years have you coded? 0
Welcome, Maya! In 1 year you'll have 1 year(s) of Python grit.
```

> **Quick Check:** Notice `int(...)` around `input(...)`. Because `input()` always returns text (`"0"`), forgetting `int()` makes Python try `"0" + 1`, which raises a `TypeError`!

---

## Module 2: Core Foundations

### 2.1 Data Types, Mutability & Truthiness

Python is **dynamically typed** (variables don't need declared types) yet **strongly typed** (it won't silently add `"5" + 5`).

| Type | Example | Mutable? | Use Case |
| :--- | :--- | :--- | :--- |
| `int` | `42`, `-7`, `1_000_000` | No | Whole numbers (arbitrary precision!) |
| `float` | `3.14`, `1e-5` | No | Measurements (avoid for exact money — use `Decimal`) |
| `str` | `"hello"`, `'world'` | No | Unicode text |
| `bool` | `True`, `False` | No | Logical flags (subclass of `int`) |
| `None` | `None` | No | Intentional absence of a value |
| `list` | `[1, 2, 3]` | **Yes** | Ordered, changeable sequence |
| `tuple` | `(1, 2, 3)` | No | Fixed record / coordinate / dict key |
| `dict` | `{"a": 1}` | **Yes** | Key → value lookup table |
| `set` | `{1, 2, 3}` | **Yes** | Unique unordered items, fast membership |

**Truthiness:** In `if` checks, Python treats empty or zero values as *falsy* (`0`, `0.0`, `""`, `[]`, `{}`, `set()`, `None`, `False`) and everything else as *truthy*.

```python
items = []
if not items:               # Idiomatic! Don't write len(items) == 0
    print("Cart is empty")

# Clean f-string formatting
price = 49.5
print(f"Total: ${price:,.2f}")   # Total: $49.50
```

### 2.2 Control Flow (`if`, `match`, `for`, `while`)

Python uses **indentation** (4 spaces — never mix tabs and spaces!) to define code blocks.

```python
score = 84

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"Score {score} -> Grade {grade}")
```

**Structural Pattern Matching (`match/case`):**

```python
command = ("move", 10, -5)

match command:
    case ("quit",):
        print("Exiting...")
    case ("move", x, y):
        print(f"Moving to ({x}, {y})")
    case _:
        print("Unknown command")
```

**Loops:**

```python
fruits = ["apple", "banana", "cherry"]

# Use enumerate() when you need both index and value
for idx, fruit in enumerate(fruits, start=1):
    print(f"{idx}. {fruit}")

# while loop with safety break
attempts = 0
while attempts < 3:
    attempts += 1
    if attempts == 2:
        continue            # Skip rest of this iteration
    print(f"Attempt {attempts}")
```

**Expected Output:**

```text
Score 84 -> Grade B
Moving to (10, -5)
1. apple
2. banana
3. cherry
Attempt 1
Attempt 3
```

### 2.3 Functions, Scope (LEGB) & the Mutable Default Trap

Functions bundle reusable logic. Give each function one clear job and a descriptive verb name.

```python
def calculate_total(prices: list[float], tax_rate: float = 0.08) -> float:
    """Return subtotal plus tax, rounded to 2 decimal places."""
    subtotal = sum(prices)
    return round(subtotal * (1 + tax_rate), 2)

print(calculate_total([10.0, 25.0]))               # 37.8
print(calculate_total([10.0, 25.0], tax_rate=0.0)) # 35.0
```

**`*args` and `**kwargs`** capture variable numbers of positional and keyword arguments:

```python
def log_event(event: str, *tags: str, **metadata) -> None:
    print(f"[{event}] tags={tags} meta={metadata}")

log_event("signup", "web", "promo", user_id=42, plan="pro")
# [signup] tags=('web', 'promo') meta={'user_id': 42, 'plan': 'pro'}
```

**LEGB Scope Rule:** When Python looks up a variable name, it searches in this exact order:
1. **L**ocal (inside the current function)
2. **E**nclosing (any outer function, for closures)
3. **G**lobal (top level of the module)
4. **B**uilt-in (`len`, `print`, `sum`, etc.)

> **Classic Trap — Mutable Default Arguments:** Default values are evaluated *once* when `def` runs, NOT on each call!
> ```python
> # WRONG: shares one list across all calls!
> def add_item_bad(item, target=[]):
>     target.append(item)
>     return target
>
> # RIGHT: use None as sentinel
> def add_item(item, target=None):
>     if target is None:
>         target = []
>     target.append(item)
>     return target
> ```

### 2.4 Core Collections: Choosing the Right Tool

| Question | Choose | Why |
| :--- | :--- | :--- |
| Need ordered, changeable items? | `list` | Fast append `O(1)`, indexed `O(1)` |
| Need fixed record or dict key? | `tuple` | Immutable, hashable, lighter than list |
| Need fast lookup by key? | `dict` | Hash table, `O(1)` average lookup, preserves insertion order |
| Need uniqueness or fast `x in s`? | `set` | Hash table, `O(1)` membership, math ops (`\|`, `&`, `-`) |

```python
# Dictionary patterns you will use every day
user = {"name": "Asha", "role": "engineer"}
city = user.get("city", "Remote")        # Safe lookup (never raises KeyError)

for key, value in user.items():
    print(f"{key} = {value}")

# Set operations
backend_skills = {"python", "sql", "docker"}
devops_skills = {"docker", "k8s", "terraform"}
print(backend_skills & devops_skills)    # Intersection: {'docker'}
print(backend_skills | devops_skills)    # Union: all 5 skills
print(backend_skills - devops_skills)    # Difference: {'python', 'sql'}
```

### 2.5 Comprehensions (Concise, Fast Transformations)

Comprehensions let you build new collections in one readable line:

```python
numbers = [1, 2, 3, 4, 5, 6]

# List comprehension: squares of even numbers
even_squares = [n * n for n in numbers if n % 2 == 0]    # [4, 16, 36]

# Dict comprehension: map word -> length
words = ["api", "python", "cloud"]
lengths = {w: len(w) for w in words}                     # {'api': 3, 'python': 6, 'cloud': 5}

# Set comprehension: unique lowercased tags
raw_tags = ["Py", "py", "API", "api"]
unique_tags = {t.lower() for t in raw_tags}              # {'py', 'api'}

# Generator expression: lazy! Computes one item at a time (tiny memory!)
total = sum(n * n for n in range(1_000_000))
```

> **Readability Rule:** If a comprehension needs more than two lines or nested `if`s, switch back to a normal `for` loop. Clever code is not clean code.

### 2.6 File I/O with `pathlib` & JSON

Always use `pathlib.Path` (modern object-oriented paths) and `with open(...)` (guarantees the file closes even if an error happens).

```python
import json
from pathlib import Path

data_file = Path("notes") / "config.json"
data_file.parent.mkdir(parents=True, exist_ok=True)

payload = {"theme": "dark", "retries": 3, "services": ["api", "worker"]}

# Write JSON cleanly
data_file.write_text(json.dumps(payload, indent=2), encoding="utf-8")

# Read JSON back
loaded = json.loads(data_file.read_text(encoding="utf-8"))
print(loaded["services"])  # ['api', 'worker']
```

For large files, stream line by line so you never load gigabytes into RAM:

```python
with Path("access.log").open("r", encoding="utf-8") as f:
    for line in f:
        if "ERROR" in line:
            print(line.strip())
```

### 2.7 Exceptions & EAFP vs LBYL

Exceptions separate normal logic from error recovery.

```python
class InsufficientFundsError(Exception):
    """Raised when a withdrawal exceeds the available balance."""

def withdraw(balance: float, amount: float) -> float:
    if amount <= 0:
        raise ValueError("Withdrawal amount must be positive")
    if amount > balance:
        raise InsufficientFundsError(f"Need {amount}, have {balance}")
    return balance - amount

try:
    new_balance = withdraw(100.0, 150.0)
except InsufficientFundsError as err:
    print(f"Transaction declined: {err}")
else:
    print(f"Success! New balance: {new_balance}")
finally:
    print("Audit log entry recorded.")
```

- **Never write bare `except:`** — it swallows `KeyboardInterrupt` and hides bugs. Catch the most specific exception possible.
- **EAFP ("Easier to Ask Forgiveness than Permission"):** Pythonic style prefers `try: val = d[k] except KeyError:` over checking `if k in d:` twice (especially in concurrent code).

### 2.8 Modules, Packages & `if __name__ == "__main__":`

Any `.py` file is a **module**. A folder containing Python files (and usually `__init__.py`) is a **package**.

```text
my_app/
├── pyproject.toml
└── src/
    └── my_app/
        ├── __init__.py
        ├── math_utils.py
        └── main.py
```

```python
# src/my_app/math_utils.py
def add(a: int, b: int) -> int:
    return a + b

# Only runs when executed directly, NOT when imported by another file!
if __name__ == "__main__":
    assert add(2, 3) == 5
    print("Self-check passed!")
```

---

## Module 3: Intermediate Builder Level

### 3.1 Object-Oriented Programming & `@dataclass`

Classes group **state (data)** and **behavior (methods)** together. Use **`@dataclass`** whenever a class mainly holds structured data — it auto-generates `__init__`, `__repr__`, and `__eq__`.

```python
from dataclasses import dataclass, field

@dataclass
class Task:
    title: str
    priority: int = 1
    done: bool = False
    tags: list[str] = field(default_factory=list)   # Safe mutable default!

    def complete(self) -> None:
        self.done = True

t = Task(title="Ship API", priority=2, tags=["backend"])
t.complete()
print(t)
# Task(title='Ship API', priority=2, done=True, tags=['backend'])
```

**Inheritance vs Composition:** Prefer **composition** ("has-a") over deep inheritance trees ("is-a"). A `NotificationService` that *holds* an `email_sender` is much easier to test and swap than a 5-level subclass hierarchy.

**Properties (`@property`)** expose computed or validated attributes cleanly:

```python
class BankAccount:
    def __init__(self, balance: float) -> None:
        self._balance = balance

    @property
    def balance(self) -> float:
        return self._balance

    def __repr__(self) -> str:
        return f"BankAccount(balance={self._balance:.2f})"
```

### 3.2 Decorators (Wrapping Behavior Cleanly)

A decorator is a function that takes a function and returns an enhanced function — think of it as **gift-wrapping** a function with extra behavior (logging, timing, caching, auth) without editing the function's body.

```python
import functools
import time

def timer(fn):
    @functools.wraps(fn)   # Preserves original __name__ and __doc__!
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            elapsed_ms = (time.perf_counter() - start) * 1000
            print(f"{fn.__name__} took {elapsed_ms:.2f} ms")
    return wrapper

@timer
def slow_sum(n: int) -> int:
    return sum(range(n))

print(slow_sum(1_000_000))
# slow_sum took 14.32 ms
# 499999500000
```

Built-in decorators you'll see constantly: `@staticmethod`, `@classmethod`, `@property`, `@functools.lru_cache(maxsize=128)`, and `@functools.cache`.

### 3.3 Iterators & Generators (`yield`)

An **iterator** produces items one at a time. A **generator** is the easiest way to write an iterator: replace `return` with `yield`. Python pauses the function's state between items, so you can process **infinite streams or 100 GB log files** with almost zero RAM.

```python
from pathlib import Path
from typing import Iterator

def read_errors(log_path: Path) -> Iterator[str]:
    """Yield only ERROR lines lazily, one at a time."""
    with log_path.open("r", encoding="utf-8") as handle:
        for line in handle:
            if "ERROR" in line:
                yield line.strip()

# Chain lazy pipelines together!
# errors = read_errors(Path("server.log"))
# first_five = [next(errors) for _ in range(5)]
```

> **Analogy:** A `list` cooks and serves the entire buffet at once (huge table needed). A `generator` is a chef who makes each taco *only* when the customer asks for the next one.

### 3.4 Context Managers (`with` Statement)

Context managers guarantee setup and cleanup — even when exceptions explode mid-block. Write one quickly using `@contextmanager`:

```python
from contextlib import contextmanager
import time

@contextmanager
def measure(label: str):
    start = time.perf_counter()
    try:
        yield                           # Code inside `with` runs here
    finally:
        ms = (time.perf_counter() - start) * 1000
        print(f"[{label}] {ms:.2f} ms")

with measure("build list"):
    data = [x * 2 for x in range(500_000)]
```

### 3.5 Type Hints & Pydantic v2 Validation

Type hints document intent and let static checkers (`mypy`, `pyright`) catch bugs *before* your code runs. **Pydantic v2** takes type hints one step further and validates data at runtime (powered by a blazing-fast Rust core).

```python
from typing import Protocol
from pydantic import BaseModel, Field, EmailStr, field_validator

# Structural typing (duck typing with type safety!)
class Notifier(Protocol):
    def send(self, msg: str) -> None: ...

# Pydantic v2 model for API payloads
class UserCreate(BaseModel):
    name: str = Field(min_length=2, max_length=60)
    age: int = Field(ge=13, le=120)
    email: str

    @field_validator("email")
    @classmethod
    def must_contain_at(cls, v: str) -> str:
        if "@" not in v:
            raise ValueError("must be a valid email address")
        return v.lower().strip()

u = UserCreate(name="Ravi", age=28, email="  RAVI@Example.com ")
print(u.model_dump())
# {'name': 'Ravi', 'age': 28, 'email': 'ravi@example.com'}
```

### 3.6 FastAPI REST APIs

FastAPI combines Python type hints, Pydantic v2, and async performance — and automatically generates interactive Swagger docs at `/docs`.

```bash
uv add fastapi uvicorn[standard]
```

```python
# app.py
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field

app = FastAPI(title="Items API", version="1.0.0")

class ItemIn(BaseModel):
    name: str = Field(min_length=1)
    price: float = Field(gt=0)

class ItemOut(ItemIn):
    id: int

_db: dict[int, ItemOut] = {}
_next_id = 1

@app.get("/health")
def health() -> dict[str, str]:
    return {"status": "ok"}

@app.post("/items", response_model=ItemOut, status_code=status.HTTP_201_CREATED)
def create_item(item: ItemIn) -> ItemOut:
    global _next_id
    record = ItemOut(id=_next_id, **item.model_dump())
    _db[_next_id] = record
    _next_id += 1
    return record

@app.get("/items/{item_id}", response_model=ItemOut)
def get_item(item_id: int) -> ItemOut:
    if item_id not in _db:
        raise HTTPException(status_code=404, detail="Item not found")
    return _db[item_id]
```

Run it:

```bash
uv run uvicorn app:app --reload
```

Visit `http://127.0.0.1:8000/docs` to test every endpoint interactively.

### 3.7 Testing with `pytest`

`pytest` lets you write clear, low-boilerplate tests using plain `assert`.

```bash
uv add --dev pytest httpx
```

```python
# test_app.py
import pytest
from fastapi.testclient import TestClient
from app import app

@pytest.fixture
def client():
    return TestClient(app)

def test_health(client):
    res = client.get("/health")
    assert res.status_code == 200
    assert res.json() == {"status": "ok"}

@pytest.mark.parametrize("bad_price", [0, -5.0])
def test_create_item_rejects_invalid_price(client, bad_price):
    res = client.post("/items", json={"name": "Book", "price": bad_price})
    assert res.status_code == 422

def test_create_and_fetch_item(client):
    created = client.post("/items", json={"name": "Keyboard", "price": 79.99})
    assert created.status_code == 201
    item_id = created.json()["id"]

    fetched = client.get(f"/items/{item_id}")
    assert fetched.status_code == 200
    assert fetched.json()["name"] == "Keyboard"
```

Run: `uv run pytest -v`

### 3.8 Databases (`sqlite3`) & HTTP Clients (`httpx`)

**Rule #1 for Databases:** Always use **parameterized queries** (`?` placeholders) — never f-strings — to prevent SQL injection.

```python
import sqlite3

with sqlite3.connect("app.db") as conn:
    conn.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)")
    conn.execute("INSERT INTO users (name) VALUES (?)", ("Lin",))   # SAFE!
    rows = conn.execute("SELECT id, name FROM users").fetchall()
    print(rows)  # [(1, 'Lin')]
```

For production relational apps, layer **SQLAlchemy 2.0** (typed ORM/Core) + **Alembic** (schema migrations) on top of PostgreSQL.

**HTTP with `httpx`** (modern replacement for `requests`, supports both sync & async, HTTP/2, and strict timeouts):

```python
import httpx

with httpx.Client(timeout=5.0) as client:
    resp = client.get("https://httpbin.org/json")
    resp.raise_for_status()                 # Raises on 4xx/5xx!
    data = resp.json()
    print(data["slideshow"]["title"])
```

---

## Module 4: Advanced Mastery

### 4.1 Concurrency Decision Tree: Pick the Right Model

Before reaching for threads or `asyncio`, ask one question: **Is your program waiting on external things (I/O) or crunching numbers (CPU)?**

```text
What is making your code slow?
│
├── Waiting on network, disk, DB, APIs (I/O-bound)
│   ├── Hundreds/thousands of concurrent requests ──► asyncio + httpx / asyncpg
│   └── A few blocking library calls               ──► ThreadPoolExecutor
│
└── Heavy math, parsing, compression (CPU-bound)
    ├── Using NumPy / Polars / Rust C-ext          ──► Already releases GIL!
    ├── Standard CPython (3.13 / default)          ──► ProcessPoolExecutor
    └── Free-threaded Python 3.14t (no-GIL build)  ──► True multi-core threads
```

> **Restaurant Analogy:**
> - **Sync:** One waiter takes an order, stands at the kitchen window doing nothing until the food is ready, serves it, *then* greets the next table.
> - **`asyncio`:** One very sharp waiter takes orders from 50 tables while the kitchen cooks — never idling, switching cleanly whenever something is waiting.
> - **`threading`:** Multiple waiters sharing one dining room (fast to communicate, must coordinate so two don't edit the same bill — locks!).
> - **`multiprocessing`:** Multiple separate kitchens, each with its own memory and CPU core (zero lock contention, higher startup/copy cost).

### 4.2 `asyncio` (Modern Structured Concurrency)

In Python 3.11+, **`asyncio.TaskGroup`** is the safest way to run concurrent tasks: if one fails, sibling tasks are cancelled cleanly instead of leaking silently.

```python
import asyncio
import httpx

async def fetch_status(client: httpx.AsyncClient, url: str) -> tuple[str, int]:
    resp = await client.get(url)
    return url, resp.status_code

async def main() -> None:
    urls = [
        "https://httpbin.org/status/200",
        "https://httpbin.org/delay/1",
        "https://httpbin.org/status/204",
    ]
    results = []
    async with httpx.AsyncClient(timeout=5.0) as client:
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(fetch_status(client, u)) for u in urls]
        results = [t.result() for t in tasks]

    for url, code in results:
        print(f"{code}  {url}")

# asyncio.run(main())
```

**Bound concurrency with `asyncio.Semaphore`:** Never fire 10,000 simultaneous requests at someone's API.

```python
sem = asyncio.Semaphore(10)   # At most 10 in-flight requests

async def bounded_fetch(client: httpx.AsyncClient, url: str) -> int:
    async with sem:
        resp = await client.get(url)
        return resp.status_code
```

> **Golden Rule of `asyncio`:** Never call blocking code (`time.sleep`, `requests.get`, heavy CPU loops) directly inside an `async def` — it freezes the **entire event loop** for every user. Use `await asyncio.sleep(...)`, `httpx.AsyncClient`, or offload with `await asyncio.to_thread(blocking_fn)`.

### 4.3 `threading`, `multiprocessing`, the GIL & Free-Threaded Python 3.14t

**What is the GIL (Global Interpreter Lock)?**
In classic CPython, the GIL is a mutex allowing **only one thread to execute Python bytecode at a time**. It keeps CPython's reference-counting memory management simple and fast for single-threaded code, and it *is* released during I/O waits and inside C extensions like NumPy. However, CPU-bound Python threads won't scale across CPU cores under the GIL.

**Use `ThreadPoolExecutor` for blocking I/O (with a `Lock` for shared mutable state):**

```python
from concurrent.futures import ThreadPoolExecutor
import threading

counter = 0
lock = threading.Lock()

def add_one(_: int) -> None:
    global counter
    with lock:                      # Prevents race conditions!
        counter += 1

with ThreadPoolExecutor(max_workers=4) as pool:
    list(pool.map(add_one, range(10_000)))

print(counter)  # Always 10000
```

**Use `ProcessPoolExecutor` for CPU-bound work (bypasses the GIL with separate processes):**

```python
from concurrent.futures import ProcessPoolExecutor

def sum_squares(n: int) -> int:
    return sum(i * i for i in range(n))

if __name__ == "__main__":
    with ProcessPoolExecutor() as pool:
        results = list(pool.map(sum_squares, [2_000_000, 2_000_000, 2_000_000]))
    print(len(results), results[0])
```

**Free-Threaded Python (`3.13t` experimental → `3.14t` officially supported, PEP 703 / PEP 779):**
Python 3.14 ships official support for a **no-GIL build** (`python3.14t`). Threads in `3.14t` genuinely run Python bytecode in parallel across multiple CPU cores!
- Single-threaded overhead is modest (~5–10%), making it great for multi-core servers and pure-Python parallel workloads.
- **Caveat:** Check that every C extension your project depends on declares free-threaded compatibility (`Py_MOD_GIL_NOT_USED`); importing an incompatible C extension silently re-enables the GIL at runtime.

### 4.4 Memory Management, Garbage Collection & `__slots__`

CPython frees memory using two mechanisms working together:
1. **Reference Counting (immediate):** Every object tracks how many references point to it. When the count hits `0`, memory is freed instantly.
2. **Cyclic Garbage Collector (`gc` module):** Finds and breaks *reference cycles* (e.g., object `A` points to `B` and `B` points to `A`), which reference counting alone can never drop to zero.

When you create **millions** of tiny objects, `__slots__` removes the per-instance `__dict__` and slashes memory usage by 40–60%:

```python
class PointSlotted:
    __slots__ = ("x", "y")

    def __init__(self, x: float, y: float) -> None:
        self.x = x
        self.y = y
```

### 4.5 Profiling & Optimization ("Measure, Never Guess")

1. **Benchmark small snippets** with `timeit`: `python -m timeit "sum(range(1000))"`
2. **Find slow functions** with `cProfile`:

```python
import cProfile
import pstats

def work():
    return sum(i * i for i in range(200_000))

profiler = cProfile.Profile()
profiler.enable()
work()
profiler.disable()
pstats.Stats(profiler).sort_stats("cumtime").print_stats(5)
```

3. **Find memory leaks / top allocators** with `tracemalloc`:

```python
import tracemalloc

tracemalloc.start()
big = [str(i) for i in range(100_000)]
current, peak = tracemalloc.get_traced_memory()
print(f"Current: {current / 1e6:.2f} MB | Peak: {peak / 1e6:.2f} MB")
tracemalloc.stop()
```

> **80/20 Optimization Rule:** Fix the **algorithm** before micro-tuning syntax. Replacing `x in big_list` (`O(n)`) with `x in big_set` (`O(1)`) beats any clever loop trick by 1,000×.

### 4.6 Packaging (`pyproject.toml`) & Production Deployment

Every modern Python project uses a single **`pyproject.toml`** file (replacing legacy `setup.py` + `requirements.txt`):

```toml
[project]
name = "bookmark-api"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = ["fastapi>=0.115", "uvicorn[standard]>=0.32"]

[dependency-groups]
dev = ["pytest>=8.3", "ruff>=0.8", "mypy>=1.13", "httpx>=0.28"]

[tool.ruff]
line-length = 100
```

**Production quality commands:**

```bash
uv run ruff check .          # Ultra-fast linter
uv run ruff format --check . # Formatting check
uv run mypy src/             # Static type check
uv run pytest -q             # Test suite
uv build                     # Produces .whl and .tar.gz in dist/
```

**Minimal Production `Dockerfile` (multi-stage, non-root):**

```dockerfile
FROM python:3.13-slim AS runtime
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv

WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

COPY src ./src
RUN useradd --create-home appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000
CMD ["uv", "run", "--no-sync", "uvicorn", "src.app:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

---

## Module 5: 3 Progressive Mini-Projects

### Mini-Project 1 (Beginner): Expense Tracker CLI

**Goal:** Build a persistent CLI tool using `pathlib`, `json`, `argparse`, and clean functions.

```python
# expense_tracker.py
import argparse
import json
from datetime import date
from pathlib import Path

DB_PATH = Path("expenses.json")

def load_expenses() -> list[dict]:
    if not DB_PATH.exists():
        return []
    return json.loads(DB_PATH.read_text(encoding="utf-8"))

def save_expenses(items: list[dict]) -> None:
    DB_PATH.write_text(json.dumps(items, indent=2), encoding="utf-8")

def cmd_add(category: str, amount: float, note: str) -> None:
    if amount <= 0:
        raise ValueError("Amount must be positive.")
    items = load_expenses()
    items.append({
        "date": str(date.today()),
        "category": category.lower(),
        "amount": round(amount, 2),
        "note": note,
    })
    save_expenses(items)
    print(f"Added ${amount:.2f} under '{category}'.")

def cmd_summary() -> None:
    items = load_expenses()
    if not items:
        print("No expenses recorded yet.")
        return
    totals: dict[str, float] = {}
    for item in items:
        cat = item["category"]
        totals[cat] = totals.get(cat, 0.0) + item["amount"]
    print("\n--- Expense Summary ---")
    for cat, total in sorted(totals.items(), key=lambda kv: kv[1], reverse=True):
        print(f"  {cat:<15} ${total:,.2f}")
    print(f"  {'TOTAL':<15} ${sum(totals.values()):,.2f}")

def main() -> None:
    parser = argparse.ArgumentParser(description="Simple Expense Tracker CLI")
    sub = parser.add_subparsers(dest="command", required=True)

    add_p = sub.add_parser("add", help="Record a new expense")
    add_p.add_argument("category")
    add_p.add_argument("amount", type=float)
    add_p.add_argument("--note", default="")

    sub.add_parser("summary", help="Show totals by category")
    args = parser.parse_args()

    if args.command == "add":
        cmd_add(args.category, args.amount, args.note)
    elif args.command == "summary":
        cmd_summary()

if __name__ == "__main__":
    main()
```

**Run It:**

```bash
uv run python expense_tracker.py add food 14.50 --note "Lunch bowl"
uv run python expense_tracker.py add transit 2.75 --note "Subway"
uv run python expense_tracker.py add food 22.00 --note "Dinner"
uv run python expense_tracker.py summary
```

**Expected Output:**

```text
Added $14.50 under 'food'.
Added $2.75 under 'transit'.
Added $22.00 under 'food'.

--- Expense Summary ---
  food            $36.50
  transit         $2.75
  TOTAL           $39.25
```

---

### Mini-Project 2 (Intermediate): Bookmark Manager REST API (FastAPI + SQLite + Pydantic)

**Goal:** Build a real, database-backed CRUD API with validation and parameterized SQL.

```python
# bookmarks_api.py
import sqlite3
from contextlib import contextmanager
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field, field_validator

DB_FILE = "bookmarks.db"
app = FastAPI(title="Bookmark Manager API")

@contextmanager
def get_conn():
    conn = sqlite3.connect(DB_FILE)
    conn.row_factory = sqlite3.Row
    try:
        yield conn
        conn.commit()
    finally:
        conn.close()

def init_db() -> None:
    with get_conn() as conn:
        conn.execute(
            """
            CREATE TABLE IF NOT EXISTS bookmarks (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title TEXT NOT NULL,
                url TEXT NOT NULL,
                tag TEXT NOT NULL DEFAULT 'general'
            )
            """
        )

init_db()

class BookmarkIn(BaseModel):
    title: str = Field(min_length=1, max_length=120)
    url: str
    tag: str = Field(default="general", max_length=40)

    @field_validator("url")
    @classmethod
    def check_scheme(cls, v: str) -> str:
        if not v.startswith(("http://", "https://")):
            raise ValueError("URL must start with http:// or https://")
        return v

class BookmarkOut(BookmarkIn):
    id: int

@app.post("/bookmarks", response_model=BookmarkOut, status_code=status.HTTP_201_CREATED)
def create_bookmark(payload: BookmarkIn) -> BookmarkOut:
    with get_conn() as conn:
        cur = conn.execute(
            "INSERT INTO bookmarks (title, url, tag) VALUES (?, ?, ?)",
            (payload.title, payload.url, payload.tag.lower()),
        )
        return BookmarkOut(id=int(cur.lastrowid), **payload.model_dump())

@app.get("/bookmarks", response_model=list[BookmarkOut])
def list_bookmarks(tag: str | None = None) -> list[BookmarkOut]:
    with get_conn() as conn:
        if tag:
            rows = conn.execute(
                "SELECT id, title, url, tag FROM bookmarks WHERE tag = ? ORDER BY id DESC",
                (tag.lower(),),
            ).fetchall()
        else:
            rows = conn.execute("SELECT id, title, url, tag FROM bookmarks ORDER BY id DESC").fetchall()
    return [BookmarkOut(**dict(r)) for r in rows]

@app.delete("/bookmarks/{bookmark_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_bookmark(bookmark_id: int) -> None:
    with get_conn() as conn:
        cur = conn.execute("DELETE FROM bookmarks WHERE id = ?", (bookmark_id,))
        if cur.rowcount == 0:
            raise HTTPException(status_code=404, detail="Bookmark not found")
```

**Run It:** `uv run uvicorn bookmarks_api:app --reload` then open `http://127.0.0.1:8000/docs`.

---

### Mini-Project 3 (Advanced): Async Concurrent Health-Check Monitor

**Goal:** Check many HTTP endpoints concurrently with `asyncio`, `Semaphore`, latency timing, and graceful failure handling (never crashing the whole batch when one site is down).

```python
# health_monitor.py
import asyncio
import json
import time
from dataclasses import asdict, dataclass
import httpx

@dataclass
class CheckResult:
    url: str
    ok: bool
    status_code: int | None
    latency_ms: float
    error: str | None = None

async def check_one(
    client: httpx.AsyncClient,
    sem: asyncio.Semaphore,
    url: str,
) -> CheckResult:
    async with sem:
        start = time.perf_counter()
        try:
            resp = await client.get(url)
            ms = round((time.perf_counter() - start) * 1000, 1)
            return CheckResult(url=url, ok=resp.is_success, status_code=resp.status_code, latency_ms=ms)
        except httpx.HTTPError as exc:
            ms = round((time.perf_counter() - start) * 1000, 1)
            return CheckResult(url=url, ok=False, status_code=None, latency_ms=ms, error=str(exc))

async def run_checks(urls: list[str], max_concurrency: int = 5) -> list[CheckResult]:
    sem = asyncio.Semaphore(max_concurrency)
    async with httpx.AsyncClient(timeout=5.0, follow_redirects=True) as client:
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(check_one(client, sem, u)) for u in urls]
    return [t.result() for t in tasks]

if __name__ == "__main__":
    targets = [
        "https://httpbin.org/status/200",
        "https://httpbin.org/status/503",
        "https://nonexistent.invalid.example",
    ]
    report = asyncio.run(run_checks(targets))
    print(json.dumps([asdict(r) for r in report], indent=2))
```

---

## Module 6: 10 Practice Exercises with Complete Solutions

Try solving each exercise **before** peeking at the solution!

### Exercise 1 (Beginner): FizzBuzz with a Twist
Print numbers `1..20`, replacing multiples of 3 with `"Fizz"`, multiples of 5 with `"Buzz"`, and multiples of both with `"FizzBuzz"`.
<details><summary><strong>Solution</strong></summary>

```python
for n in range(1, 21):
    out = ("Fizz" if n % 3 == 0 else "") + ("Buzz" if n % 5 == 0 else "")
    print(out or n)
```
</details>

### Exercise 2 (Beginner): Word Frequency Counter
Write `word_counts(text: str) -> dict[str, int]` ignoring case and punctuation.
<details><summary><strong>Solution</strong></summary>

```python
from collections import Counter
import re

def word_counts(text: str) -> dict[str, int]:
    words = re.findall(r"[a-zA-Z0-9']+", text.lower())
    return dict(Counter(words))

print(word_counts("Hello, hello world! Python world."))
# {'hello': 2, 'world': 2, 'python': 1}
```
</details>

### Exercise 3 (Beginner): Flatten a Nested List (1 Level)
Convert `[[1, 2], [3], [4, 5]]` into `[1, 2, 3, 4, 5]` using a comprehension.
<details><summary><strong>Solution</strong></summary>

```python
nested = [[1, 2], [3], [4, 5]]
flat = [item for sublist in nested for item in sublist]
print(flat)  # [1, 2, 3, 4, 5]
```
</details>

### Exercise 4 (Beginner): Safe Integer Division
Write `safe_div(a: float, b: float) -> float | None` returning `None` on division by zero.
<details><summary><strong>Solution</strong></summary>

```python
def safe_div(a: float, b: float) -> float | None:
    try:
        return a / b
    except ZeroDivisionError:
        return None
```
</details>

### Exercise 5 (Intermediate): Memoization Decorator
Write a decorator `@memoize` that caches function results in a dict based on positional args.
<details><summary><strong>Solution</strong></summary>

```python
import functools

def memoize(fn):
    cache: dict[tuple, object] = {}
    @functools.wraps(fn)
    def wrapper(*args):
        if args not in cache:
            cache[args] = fn(*args)
        return cache[args]
    return wrapper

@memoize
def fib(n: int) -> int:
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(35))  # 9227465 (instant!)
```
</details>

### Exercise 6 (Intermediate): Chunking Generator
Write a generator `chunked(seq, size)` that yields lists of length `size` (last chunk may be shorter).
<details><summary><strong>Solution</strong></summary>

```python
from typing import Iterator, Sequence, TypeVar

T = TypeVar("T")

def chunked(seq: Sequence[T], size: int) -> Iterator[Sequence[T]]:
    if size <= 0:
        raise ValueError("size must be positive")
    for i in range(0, len(seq), size):
        yield seq[i : i + size]

print(list(chunked([1, 2, 3, 4, 5], 2)))  # [[1, 2], [3, 4], [5]]
```
</details>

### Exercise 7 (Intermediate): Custom Timer Context Manager
Write a class-based context manager `StopWatch` exposing `elapsed` after the `with` block exits.
<details><summary><strong>Solution</strong></summary>

```python
import time

class StopWatch:
    def __enter__(self) -> "StopWatch":
        self._start = time.perf_counter()
        self.elapsed = 0.0
        return self

    def __exit__(self, exc_type, exc, tb) -> bool:
        self.elapsed = time.perf_counter() - self._start
        return False   # Never suppress exceptions

with StopWatch() as sw:
    sum(range(500_000))
print(f"Elapsed: {sw.elapsed:.4f}s")
```
</details>

### Exercise 8 (Intermediate): Pydantic Config Validator
Validate an `AppConfig` model where `port` is between `1024` and `65535` and `env` is `"dev"`, `"staging"`, or `"prod"`.
<details><summary><strong>Solution</strong></summary>

```python
from typing import Literal
from pydantic import BaseModel, Field

class AppConfig(BaseModel):
    env: Literal["dev", "staging", "prod"]
    port: int = Field(ge=1024, le=65535)
    debug: bool = False

cfg = AppConfig(env="dev", port=8000)
print(cfg)
```
</details>

### Exercise 9 (Advanced): Retry Decorator with Exponential Backoff
Write `@retry(attempts=3, base_delay=0.1)` that retries only on specified exceptions.
<details><summary><strong>Solution</strong></summary>

```python
import functools
import time

def retry(attempts: int = 3, base_delay: float = 0.1, exceptions=(Exception,)):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            last_err = None
            for attempt in range(1, attempts + 1):
                try:
                    return fn(*args, **kwargs)
                except exceptions as err:
                    last_err = err
                    if attempt == attempts:
                        raise
                    time.sleep(base_delay * (2 ** (attempt - 1)))
            raise last_err
        return wrapper
    return decorator
```
</details>

### Exercise 10 (Advanced): Async Timeout Guard
Run an async coroutine with a 1-second timeout and return `"timed_out"` instead of crashing.
<details><summary><strong>Solution</strong></summary>

```python
import asyncio

async def slow_task() -> str:
    await asyncio.sleep(3)
    return "done"

async def run_with_timeout() -> str:
    try:
        async with asyncio.timeout(1.0):
            return await slow_task()
    except TimeoutError:
        return "timed_out"

print(asyncio.run(run_with_timeout()))  # timed_out
```
</details>

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### 7.1 Top 10 Common Beginner Mistakes (Wrong vs Right)

| # | Wrong | Right | Why |
| :--- | :--- | :--- | :--- |
| 1 | `def f(x, items=[]):` | `def f(x, items=None):` | Mutable default is shared across calls |
| 2 | `if x == None:` | `if x is None:` | Identity check is exact and faster |
| 3 | `except:` | `except ValueError as e:` | Never swallow `KeyboardInterrupt` or typos |
| 4 | `b = a` expecting a copy | `b = a.copy()` / `copy.deepcopy(a)` | Assignment only copies the label |
| 5 | `if x in huge_list:` in a loop | Convert to `set` first | Turns `O(n²)` into `O(n)` |
| 6 | Using `float` for money | `from decimal import Decimal` | Binary floats lose cents (`0.1 + 0.2 != 0.3`) |
| 7 | `f"SELECT * FROM u WHERE id={id}"` | `execute("... WHERE id=?", (id,))` | Prevents SQL injection |
| 8 | `requests.get(url)` with no timeout | `httpx.get(url, timeout=5.0)` | Prevents hanging forever |
| 9 | Blocking `time.sleep()` in `async def` | `await asyncio.sleep()` | Blocking freezes the entire event loop |
| 10 | Installing packages globally | Use `uv` / `.venv` per project | Prevents dependency conflicts |

### 7.2 Self-Assessment Mastery Checklist

**Beginner**
- [ ] I can create an isolated Python 3.13+ environment using `uv` or `venv`.
- [ ] I can explain mutability and why variables act like sticky notes on objects.
- [ ] I can write functions with defaults, type hints, and clear docstrings.
- [ ] I can read and write JSON files safely using `pathlib.Path` and `with`.

**Intermediate**
- [ ] I pick between `list`, `tuple`, `dict`, and `set` intentionally.
- [ ] I can build classes with `@dataclass`, `@property`, and composition.
- [ ] I can write a decorator (with `@functools.wraps`), a generator, and a context manager.
- [ ] I can build a validated FastAPI REST API backed by SQLite/PostgreSQL and test it with `pytest`.

**Advanced & Mastery**
- [ ] I can choose accurately between `asyncio`, `threading`, `multiprocessing`, and `3.14t`.
- [ ] I bound async concurrency with `Semaphore` and use `TaskGroup` for structured concurrency.
- [ ] I can profile slow code with `cProfile` and inspect memory with `tracemalloc`.
- [ ] I can lint (`ruff`), type-check (`mypy`), build (`pyproject.toml`), and containerize a Python app.
