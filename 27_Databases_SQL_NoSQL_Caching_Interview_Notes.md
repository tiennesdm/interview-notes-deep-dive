# Databases, SQL, NoSQL & Caching Interview Bible — Basic → Senior → Staff/Principal

> **File**: `27_Databases_SQL_NoSQL_Caching_Interview_Notes.md`
> **Target Roles**: SWE II · Senior SWE · Tech Lead / Engineering Manager · Staff / Principal / Solution Architect
> **Goal**: One self-contained, textbook-level playbook: relational theory, practical SQL, index internals, query-plan reading, transactions and MVCC, locking, replication, partitioning, PostgreSQL vs MySQL, MongoDB, Redis, Kafka as data movement, CAP/PACELC, worked case studies, tiered Q&A, verbatim spoken scripts, trap chains, war stories (labelled generic scenarios), timed drills with solutions, flashcards and a leveling rubric.
> **Honesty note**: War stories in this book are generic labelled scenarios for learning. They are not claimed as any individual's personal production history. In an interview, only claim work you actually did; use these scenarios to explain *how you would reason*, and say so plainly.

---

## Target Role Expectations

| Dimension | Mid-Level | Senior | Staff / Principal / Architect |
|---|---|---|---|
| **Modelling** | Normalised tables, PK/FK, basic types | Access-pattern-first modelling, denormalisation with a reason, constraints as invariants | Multi-tenant, multi-region, migration and evolution strategy over years |
| **SQL** | Joins, GROUP BY, subqueries | Window functions, CTEs, lateral joins, set-based thinking, no N+1 | Query cost reasoning, planner statistics, workload-level optimisation |
| **Indexes** | "Add an index on the filtered column" | Composite order, covering indexes, leftmost prefix, write cost | Index budget per table, bloat, partial/expression indexes, index-only scan design |
| **Transactions** | ACID definition | Isolation anomalies by name, optimistic vs pessimistic choice | Write skew, serializable design, outbox, saga boundaries, exactly-once illusions |
| **Operations** | Backups exist | EXPLAIN ANALYZE, slow-query method, pooling, replication lag | PITR drills, zero-downtime migrations, failover, partitioning lifecycle, cost |
| **NoSQL/Cache** | Redis GET/SET, Mongo find | Embed vs reference, ESR rule, stampede protection, TTL design | Consistency model selection, CAP/PACELC trade-off defended with numbers |

**How to use this book**: Sections 1–9 are the knowledge core. Section 10 is case studies — practise speaking them aloud. Sections 11–14 are interview performance: Q&A, scripts, traps, drills. The night before, read only flashcards + checklist + rubric.

## Table of Contents

1. Relational Model, Normalization, Denormalization
2. SQL That Gets Asked: Joins, Window Functions, CTEs
3. Indexes Deep Dive
4. EXPLAIN ANALYZE and the Slow-Query Method
5. Transactions: ACID, Isolation, MVCC, Locking, Deadlocks, Pooling
6. Replication, Partitioning/Sharding, Backup/PITR, Zero-Downtime Migrations
7. PostgreSQL vs MySQL/InnoDB
8. MongoDB, Redis, Kafka as Data Movement
9. CAP, PACELC, Consistency Models, SQL vs NoSQL Decision
10. Worked Case Studies (Payments Ledger, 50M Orders/Month, Multi-Tenant SaaS)
11. SQL Injection Prevention
12. 36+ Tiered Q&A
13. 10 Verbatim 60-Second vs 3-Minute Scripts
14. Follow-Up Trap Chains, War Stories, Common Mistakes
15. Timed Drills with Solutions, Checklist, 20 Flashcards, Rubric

---

## 1. Relational Model, Normalization, Denormalization

### 1.1 The relational model in one page

A **relation** is a set of tuples (rows) over named attributes (columns), each attribute drawn from a domain (type). Three ideas carry the whole model:

1. **No row order.** A table is a set. Without `ORDER BY`, result order is unspecified — code that depends on insertion order without an explicit column is buggy, even if it "works today."
2. **Identity by value, not position.** A primary key identifies a row by its values. There is no hidden row number you may rely on (PostgreSQL `ctid` and MySQL row ids exist physically but are not stable logical identity).
3. **Declarative querying.** You state *what* you want; the optimizer chooses *how* (join order, index vs scan, hash vs merge). Your job is to give it good statistics, good indexes, and a query shape it can optimise.

Keys vocabulary interviewers probe: **superkey** (any set of columns uniquely identifying a row), **candidate key** (minimal superkey), **primary key** (chosen candidate key, NOT NULL), **foreign key** (reference enforcing referential integrity), **unique constraint** (candidate key that may allow NULLs — and NULL semantics differ by engine: PostgreSQL treats NULLs as distinct by default, so multiple NULLs pass a unique index; `NULLS NOT DISTINCT` changes that in PG15+).

**NULL is not a value; it is "unknown."** Three-valued logic follows: `NULL = NULL` is unknown, not true; `WHERE x <> 5` excludes rows where `x IS NULL`; `NOT IN (subquery containing NULL)` returns no rows at all — a classic trap (Section 14). Use `IS NULL`, `IS NOT DISTINCT FROM`, and prefer `NOT EXISTS` over `NOT IN`.

### 1.2 Normalization — what each form actually prevents

Normalization removes **update anomalies**: facts stored in multiple places that can disagree.

| Form | Rule (plain English) | Anomaly it prevents | Example violation |
|---|---|---|---|
| **1NF** | Atomic values, no repeating groups, rows identifiable | "phone1, phone2, phone3" columns; comma-list in a cell you must parse | `tags = 'a,b,c'` queried with LIKE |
| **2NF** | 1NF + every non-key column depends on the *whole* composite key | Partial dependency: in `(order_id, product_id)`, storing `product_name` (depends only on product_id) | Renaming a product requires updating every order line |
| **3NF** | 2NF + non-key columns depend only on the key, not on other non-key columns | Transitive dependency: `employee → dept_id → dept_name` stored on employee | Dept rename touches every employee row; dept with no employees cannot exist |
| **BCNF** | Every determinant is a candidate key | Overlapping candidate keys causing anomalies 3NF misses | Rare in interviews beyond naming it |
| **4NF/5NF** | No independent multi-valued dependencies / join dependencies | Cartesian-product facts forced into one table | Mention only; almost never the practical answer |

The mnemonic: *"The key, the whole key, and nothing but the key — so help me Codd."* (2NF = whole key, 3NF = nothing but the key.)

**Worked example.** Unnormalised order sheet: `orders(order_id, customer_name, customer_city, product_names_csv, total)`. Problems: customer city repeated per order (update anomaly), product list unqueryable (1NF), total derivable yet stored (inconsistency risk). Normalised:

```sql
CREATE TABLE customers (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name        TEXT NOT NULL,
  city        TEXT NOT NULL,
  email       CITEXT UNIQUE NOT NULL
);
CREATE TABLE products (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  sku         TEXT UNIQUE NOT NULL,
  name        TEXT NOT NULL,
  price_cents BIGINT NOT NULL CHECK (price_cents >= 0)
);
CREATE TABLE orders (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES customers(id),
  status      TEXT NOT NULL CHECK (status IN ('pending','paid','shipped','cancelled')),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE order_items (
  order_id        BIGINT NOT NULL REFERENCES orders(id),
  product_id      BIGINT NOT NULL REFERENCES products(id),
  qty             INT NOT NULL CHECK (qty > 0),
  unit_price_cents BIGINT NOT NULL,  -- snapshot: price at purchase time, a fact of the order
  PRIMARY KEY (order_id, product_id)
);
```

Note `unit_price_cents` is **not** a normalization violation: the price *charged* is a fact about the order line, different from the product's *current* price. Interviewers love this distinction — copying a value as a historical snapshot is correct modelling; copying it as a live duplicate is an anomaly waiting to happen.

**Money**: store integer minor units (cents/paise) or `NUMERIC(precision, scale)`. Never `FLOAT`/`DOUBLE` for money — binary floating point cannot represent 0.1 exactly, and rounding drift in a ledger is a correctness bug, not a display bug.

**Time**: store `TIMESTAMPTZ` (an instant) in PostgreSQL; convert to local time at display. `TIMESTAMP` without zone stores a wall-clock reading with no instant meaning — the root of DST bugs.

### 1.3 Denormalization — deliberate, measured, owned

Denormalize when you can name the query it speeds up and the mechanism that keeps copies consistent:

- **Read-heavy aggregates**: `orders.total_cents` maintained in the same transaction as item changes, or by trigger, or recomputed by a job with a reconciliation check.
- **Snapshot columns**: customer name/address on an invoice (legal document must not change when profile changes).
- **Materialised views / summary tables**: dashboard counts refreshed on schedule; staleness is explicit and acceptable.
- **Wide read models (CQRS)**: a denormalised projection built from events, rebuildable from the source of truth.

Rule to say aloud: *"Normalise for writes and truth; denormalise for reads, with an owner, a refresh mechanism, and a reconciliation query. An undocumented duplicate column is a bug; a documented projection is a design."*

### 1.4 Constraints are your cheapest correctness

Push invariants into the schema: `NOT NULL`, `CHECK`, `UNIQUE`, `FK ... ON DELETE RESTRICT/CASCADE` chosen deliberately, exclusion constraints (PostgreSQL `EXCLUDE USING gist` prevents overlapping bookings — no application race can bypass it). Application validation improves UX; database constraints guarantee truth under concurrency, retries, and the second service someone writes next year.

```sql
-- No double-booking a room: enforced even under concurrent inserts
CREATE EXTENSION IF NOT EXISTS btree_gist;
CREATE TABLE bookings (
  id      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  room_id BIGINT NOT NULL,
  during  TSTZRANGE NOT NULL,
  EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
```

---

## 2. SQL That Gets Asked: Joins, Window Functions, CTEs

### 2.1 Join taxonomy with the traps

| Join | Meaning | Trap |
|---|---|---|
| `INNER JOIN` | Only matching rows both sides | Duplicate matches multiply rows — count after join ≠ count before |
| `LEFT JOIN` | All left rows, NULLs where no match | Putting a right-table filter in `WHERE` silently converts it to INNER JOIN; filter in `ON` to preserve |
| `RIGHT/FULL JOIN` | Mirror / both sides | FULL + `WHERE a.id IS NULL OR b.id IS NULL` = symmetric difference (reconciliation queries) |
| `CROSS JOIN` | Cartesian product | Legitimate for generating combinations (dates × stores); catastrophic by accident (missing ON) |
| `SELF JOIN` | Table to itself (manager hierarchy, previous-row compare) | Always alias; watch quadratic blow-up without index |
| `LATERAL JOIN` | Subquery per left row, may reference left columns | "Top 3 per group" pattern; cost = left rows × subquery |
| `SEMI JOIN` (`EXISTS`/`IN`) | Left rows having ≥1 match, no duplication | Prefer `EXISTS` for existence; immune to NULL trap |
| `ANTI JOIN` (`NOT EXISTS`) | Left rows with no match | Prefer over `NOT IN` (NULL trap) and over `LEFT JOIN ... IS NULL` for clarity |

```sql
-- Customers who never ordered (anti-join, NULL-safe)
SELECT c.id, c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);

-- LEFT JOIN preserved: filter belongs in ON, not WHERE
SELECT c.name, COUNT(o.id) AS paid_orders
FROM customers c
LEFT JOIN orders o
  ON o.customer_id = c.id AND o.status = 'paid'
GROUP BY c.id, c.name;
```

**Join algorithms** (what EXPLAIN shows): **nested loop** (small outer × indexed inner lookups; great for few rows), **hash join** (build hash of smaller side, probe with larger; needs memory, equality only), **merge join** (both sides sorted; good for large sorted inputs / range conditions). You do not choose directly; you influence via indexes, statistics, and query shape. `work_mem` (PostgreSQL) bounds hash/sort memory per operation — too small spills to disk.

**Aggregation traps**: `COUNT(*)` counts rows, `COUNT(col)` skips NULLs, `COUNT(DISTINCT col)` is expensive. `WHERE` filters before grouping, `HAVING` after. Selecting a non-aggregated column not in `GROUP BY` is an error in standard SQL/PostgreSQL (functional dependency on PK excepted) — MySQL's historical laxity (`ONLY_FULL_GROUP_BY` off) returned arbitrary values; know this difference.

### 2.2 Window functions — the senior separator

Window functions compute across a set of rows *related to the current row* without collapsing them:

```sql
SELECT
  order_id, customer_id, total_cents, created_at,
  ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC) AS rn,
  RANK()       OVER (PARTITION BY customer_id ORDER BY total_cents DESC) AS rnk,
  LAG(total_cents)  OVER (PARTITION BY customer_id ORDER BY created_at) AS prev_total,
  SUM(total_cents)  OVER (PARTITION BY customer_id ORDER BY created_at
                          ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
  total_cents * 100.0 / SUM(total_cents) OVER (PARTITION BY customer_id) AS pct_of_customer
FROM orders;
```

- `ROW_NUMBER` — unique 1,2,3… (top-N per group: wrap in subquery, `WHERE rn <= 3`).
- `RANK` — ties share rank, gaps after (1,1,3). `DENSE_RANK` — ties share, no gaps (1,1,2). "Second highest salary" questions hinge on this choice; state your tie policy.
- `LAG/LEAD` — previous/next row: session gaps, day-over-day change, "time since last event."
- **Frames**: default frame with `ORDER BY` is `RANGE UNBOUNDED PRECEDING..CURRENT ROW` *including peers*, which surprises people with duplicate sort keys; explicit `ROWS BETWEEN` is deterministic. Moving average: `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`.
- `NTILE(4)` quartiles; `FIRST_VALUE/LAST_VALUE` (LAST_VALUE needs full frame or it returns current row — classic trap).

**Top-N per group, two ways** — window (sort all, filter) vs LATERAL (index lookup per group, wins when groups are many and N small and an index on `(group, sort DESC)` exists):

```sql
SELECT c.id, o.id AS order_id, o.total_cents
FROM customers c
CROSS JOIN LATERAL (
  SELECT id, total_cents FROM orders
  WHERE customer_id = c.id
  ORDER BY created_at DESC LIMIT 3
) o;
```

### 2.3 CTEs, recursive CTEs, and set operations

```sql
WITH RECURSIVE org AS (
  SELECT id, name, manager_id, 0 AS depth FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, e.manager_id, o.depth + 1
  FROM employees e JOIN org o ON e.manager_id = o.id
)
SELECT * FROM org ORDER BY depth, name;
```

Facts to state: in PostgreSQL ≥12, CTEs are inlined by default unless `MATERIALIZED` is specified (pre-12 they were optimisation fences — old advice "CTE = temp table" is outdated); `NOT MATERIALIZED` forces inlining. Recursive CTEs need a termination condition and cycle care (PostgreSQL 14+ has `CYCLE` clause). `UNION` deduplicates (sort/hash cost); `UNION ALL` does not — use ALL unless dedup is the point. `INTERSECT`/`EXCEPT` for set comparisons.

**Pagination**: `OFFSET` scans and discards skipped rows and drifts under concurrent inserts. **Keyset (cursor) pagination** is the senior answer:

```sql
-- Page after (created_at, id) = ($1, $2), stable and index-driven
SELECT id, created_at, total_cents FROM orders
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 50;
-- needs index on (created_at DESC, id DESC)
```

**Upsert**: `INSERT ... ON CONFLICT (email) DO UPDATE SET ... RETURNING id` (PostgreSQL) / `ON DUPLICATE KEY UPDATE` (MySQL). This is atomic; the read-then-write application version races.

**`RETURNING`** avoids a second round trip to fetch generated ids/defaults.

### 2.4 The N+1 problem (ORM edition)

One query for a list, then one query per row for a relation = 1 + N round trips. Fixes: eager loading (`JOIN`/`IN` batch — Prisma `include`, Hibernate `JOIN FETCH`/batch size, Django `select_related/prefetch_related`), DataLoader-style batching in GraphQL (Book 28), or one set-based query with aggregation. Diagnose from query logs / APM: repeated identical SQL with different parameters. Senior framing: *"N+1 is a latency bug disguised as clean code; each round trip is ~0.5–2 ms in-AZ, so 200 rows = 100–400 ms before the database does any real work."*

---

## 3. Indexes Deep Dive

### 3.1 B-tree internals — say it like an engineer

```mermaid
flowchart TD
    R["Root page<br/>keys: 100 | 500 | 900"] --> A["Internal page<br/>keys: 10 | 40 | 70"]
    R --> B["Internal page<br/>keys: 200 | 300 | 400"]
    R --> C["Internal page<br/>keys: 600 | 700 | 800"]
    A --> L1["Leaf pages<br/>key → row pointer (TID / PK)<br/>linked left ↔ right"]
    B --> L2["Leaf pages<br/>key → row pointer"]
    C --> L3["Leaf pages<br/>key → row pointer"]
```

- A B-tree (in practice B+tree: values only in leaves, leaves linked) is a **balanced, high-fanout** tree. Fanout of hundreds means depth 3–4 even for billions of rows: root → internal → leaf = ~3 page reads, usually cached. Lookup is O(log n) with a tiny constant; range scan = descend once, then walk linked leaves.
- Pages (8 KB PostgreSQL, 16 KB InnoDB default) are the unit of I/O and caching. Index entries are `(key columns…, pointer)`. Pointer = TID (physical location) in PostgreSQL heap; = primary key value in InnoDB secondary indexes (hence secondary lookup = index descent + clustered descent — "double lookup").
- **Costs**: every index is paid on every INSERT/UPDATE/DELETE (maintain each B-tree, WAL/binlog volume, vacuum/purge work), plus storage and cache pressure. An unused index is pure tax. Audit with `pg_stat_user_indexes` (idx_scan = 0 over a representative window → candidate to drop, carefully: replicas and month-end jobs may use it).

### 3.2 Index types and when each wins

| Type | Structure | Use for | Avoid / note |
|---|---|---|---|
| **B-tree** | Sorted tree | Equality, range, ORDER BY, prefix LIKE (`'abc%'`), MIN/MAX | `LIKE '%abc'` cannot use it; functions on column block it (expression index fixes) |
| **Hash** | Hash buckets | Pure equality on large keys | No range/order; PostgreSQL hash indexes are WAL-logged and crash-safe since PG10; rarely beats B-tree enough to justify |
| **GIN** | Inverted index: value → list of rows | JSONB containment (`@>`), arrays (`&&`, `@>`), full-text (`tsvector`), trigram (`pg_trgm` for `%abc%`) | Slower writes; fast-update pending list; great read for multi-value columns |
| **GiST** | Generalized search tree | Ranges, geometry/PostGIS, exclusion constraints, nearest-neighbour | More CPU per op than B-tree for simple types |
| **BRIN** | Block range min/max summary | Huge append-only time-series tables physically ordered by time | Useless if physical order ≠ value order; tiny size is the point |
| **Partial** | B-tree over `WHERE` subset | Hot subset: `WHERE status='pending'` (1% of rows) | Query predicate must imply index predicate |
| **Expression** | B-tree over computed value | `lower(email)`, `(created_at::date)` | Query must use identical expression |
| **Covering** | Key + `INCLUDE` payload columns | Index-only scans | Wider index; INCLUDE cols not usable for seeking/order |

```sql
CREATE INDEX idx_orders_customer_created
  ON orders (customer_id, created_at DESC)
  INCLUDE (status, total_cents);          -- covering for list queries

CREATE INDEX idx_orders_pending
  ON orders (created_at) WHERE status = 'pending';   -- partial

CREATE INDEX idx_users_email_lower ON users (lower(email));  -- expression
CREATE INDEX idx_events_payload_gin ON events USING gin (payload jsonb_path_ops);
CREATE INDEX idx_logs_created_brin ON logs USING brin (created_at);
CREATE UNIQUE INDEX idx_users_email_unique ON users (lower(email));
```

### 3.3 Composite indexes and the leftmost-prefix rule

Index on `(a, b, c)` is sorted by a, then b within a, then c within b — like a phone book by (last, first, middle).

- Usable prefixes: `a`, `a+b`, `a+b+c`. A predicate on `b` alone cannot seek (it can sometimes skip-scan in newer engines — PostgreSQL 18 adds skip scan; MySQL 8 has skip scan — but design as if it cannot).
- **Equality columns first, range/sort column last**: for `WHERE customer_id = ? AND created_at > ? ORDER BY created_at`, index `(customer_id, created_at)` seeks the customer slice and reads it already sorted. Reversed `(created_at, customer_id)` cannot seek both.
- One range column "consumes" the ordering: columns after a range predicate can filter within the scan but cannot narrow the seek further.
- **Selectivity order within equalities** matters less than equality-before-range; among equalities, put the column used by more queries first to maximise prefix reuse.
- `ORDER BY` matching index order avoids a sort node; mixed ASC/DESC needs matching index directions (or a backward scan when all reversed).

**Covering index / index-only scan**: if every column the query needs is in the index, the engine skips heap/table access. PostgreSQL additionally needs the visibility map bit set (recently vacuumed pages) or it still visits the heap to check tuple visibility — `Heap Fetches` in EXPLAIN ANALYZE tells you. InnoDB secondary indexes implicitly include PK columns, so `(customer_id)` already covers queries needing only `customer_id + id`.

### 3.4 Clustered vs non-clustered

- **Clustered index**: the table itself is stored in index order; leaf pages *are* the data rows. InnoDB: primary key is clustered — choose a monotonically increasing PK (auto-increment / UUIDv7) so inserts append at the right edge; random UUIDv4 PKs scatter inserts across pages → page splits, fragmentation, cache misses. SQL Server allows one clustered index per table, chosen separately from PK.
- **Non-clustered / secondary**: separate structure pointing at rows. PostgreSQL tables are **heaps** (unordered); all indexes are secondary pointing by TID; `CLUSTER` rewrites once but does not maintain order. HOT updates (below) soften heap costs.
- Interview line: *"InnoDB's clustered PK makes PK choice a physical-design decision; PostgreSQL's heap makes every index equal and updates cheaper via HOT, at the price of vacuum and visibility checks."*

### 3.5 When an index is NOT used (checklist)

Low selectivity (planner estimates seq scan cheaper — often correct for >5–10% of table); function/type mismatch on column (`WHERE created_at::date = ...`, comparing int column to string literal causing cast); leading-wildcard LIKE; `OR` across columns (may become BitmapOr if both indexed); stale statistics; tiny table (seq scan genuinely faster); index predicate not implied (partial); collation mismatch. The fix is rarely "force the index" — it is fixing statistics, query shape, or index design. (`enable_seqscan=off` is a diagnostic, not a production setting.)

---

## 4. EXPLAIN ANALYZE and the Slow-Query Method

### 4.1 Reading a plan, top-down then inside-out

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT o.id, o.total_cents
FROM orders o
WHERE o.customer_id = 42 AND o.created_at > now() - interval '30 days'
ORDER BY o.created_at DESC
LIMIT 20;
```

Illustrative output shape:

```text
Limit  (cost=0.43..8.31 rows=20 width=16) (actual time=0.052..0.081 rows=20 loops=1)
  ->  Index Scan Backward using idx_orders_customer_created on orders o
        (cost=0.43..612.10 rows=1480 width=16) (actual time=0.050..0.078 rows=20 loops=1)
        Index Cond: ((customer_id = 42) AND (created_at > (now() - '30 days'::interval)))
        Buffers: shared hit=24
Planning Time: 0.180 ms
Execution Time: 0.110 ms
```

Read it in this order:

1. **Actual time and rows vs estimated rows.** A 100× estimate miss means stale stats, correlated columns (need extended statistics), or a bad predicate shape. The planner picks join algorithms from these estimates; wrong estimates → wrong plan.
2. **Node types**: `Seq Scan` on a big table with a selective filter = missing/unusable index. `Index Scan` = descend + heap fetch per row. `Index Only Scan` = covered (check `Heap Fetches`). `Bitmap Heap Scan` = many rows: collect TIDs from index, visit heap in physical order — good for medium selectivity. `Nested Loop` with huge `loops=` = N+1 inside the database. `Hash Join`/`Merge Join` for large sets. `Sort` with `Sort Method: external merge Disk:` = spilled, raise `work_mem` or provide index order. `Gather`/`Parallel Seq Scan` = parallelism; check workers launched vs planned.
3. **Filter vs Index Cond**: rows removed by `Filter:` were fetched then discarded — work the index should have done. `Rows Removed by Filter` large = index not selective for this predicate.
4. **Buffers**: `shared hit` = cache, `shared read` = disk. A plan that is fast warm and slow cold is a cache-sizing fact, not a query bug.
5. **Loops multiply**: `actual time` is per-loop average; total node cost = time × loops.

MySQL equivalent: `EXPLAIN ANALYZE` (8.0.18+) gives actual times in tree format; classic `EXPLAIN` columns to know: `type` (const > eq_ref > ref > range > index > ALL), `key`, `rows`, `Extra` (`Using filesort`, `Using temporary`, `Using index` = covering).

⚠️ `EXPLAIN ANALYZE` **executes** the query. For writes, wrap in a transaction and roll back, or use plain `EXPLAIN`. Never first-run it on a suspected runaway query in production without a statement timeout.

### 4.2 The slow-query method (say this as a procedure)

1. **Measure first**: enable slow-query logging (`log_min_duration_statement` / MySQL `long_query_time` + performance schema), aggregate by normalised query fingerprint (`pg_stat_statements`): total time = mean × calls. Optimise by *total* time, not the single slowest anecdote.
2. **Reproduce with realistic data volume and parameters.** A plan on 10k dev rows tells you nothing about 100M prod rows. Parameter values matter (skew: one customer = 40% of orders).
3. **EXPLAIN (ANALYZE, BUFFERS)**; find the node eating time; classify: missing index, bad estimate, bad query shape (function on column, implicit cast, OR), too many rows returned, lock wait (not execution at all — check `pg_stat_activity` wait events), or I/O saturation.
4. **Fix in order of leverage**: query rewrite (sargable predicates, avoid SELECT *, keyset pagination) → index (composite/covering/partial) → statistics (`ANALYZE`, extended stats) → schema (denormalise/partition) → hardware/config last.
5. **Verify**: same plan, before/after timings, rows examined vs returned ratio, and check write-path cost of any new index. Ship with `CREATE INDEX CONCURRENTLY` (PostgreSQL) / online DDL (InnoDB `ALGORITHM=INPLACE`) so the fix does not lock the table.
6. **Guard**: statement timeouts per role, alerts on p95 query latency and `pg_stat_statements` deltas, regression check in CI for critical queries.

**Sargable** = Search ARGument ABLE: predicate can seek an index. `WHERE lower(email)=lower($1)` needs expression index; `WHERE created_at >= $1 AND created_at < $1 + interval '1 day'` beats `WHERE created_at::date = $1`. Range-on-timestamp beats date-extraction every time.

### 4.3 Connection pooling (also Section 5.6)

Each PostgreSQL connection is a backend process (~5–10 MB, context switching); 1,000 app connections do not make queries faster, they make the database thrash. Pool at the app (HikariCP, pg pool) and/or proxy (PgBouncer transaction mode). Sizing intuition: cores × ~2–4 active queries is often enough; queue in the pool, not in the database. PgBouncer transaction pooling breaks session features (prepared statements need care, `SET` session vars, advisory session locks, LISTEN/NOTIFY) — know the trade-off you are accepting.

---

## 5. Transactions: ACID, Isolation, MVCC, Locking, Deadlocks, Pooling

### 5.1 ACID, precisely

| Property | Meaning | Mechanism | What breaks without it |
|---|---|---|---|
| **Atomicity** | All statements commit or none do | Undo/rollback, WAL | Half-transferred money |
| **Consistency** | Transaction moves DB between valid states (constraints hold) | Constraints, checks, triggers; *your* invariants | Negative balance if no CHECK exists — ACID does not invent your rules |
| **Isolation** | Concurrent transactions don't see each other's intermediate state (degree = isolation level) | MVCC snapshots + locks | Anomalies in 5.2 |
| **Durability** | Committed data survives crash | WAL + fsync before ack (group commit batches this) | Acknowledged order vanishes on power loss |

Note the interview trap: "Consistency" in ACID ≠ "Consistency" in CAP (linearizability across replicas). Same word, different concept — say so explicitly and you sound senior.

### 5.2 Isolation levels and anomalies

| Level | Dirty read | Non-repeatable read | Phantom | Lost update | Write skew | Default in |
|---|---|---|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible | Possible | Possible | (PostgreSQL treats as Read Committed) |
| **Read Committed** | No | Possible | Possible | Possible* | Possible | PostgreSQL, Oracle, SQL Server |
| **Repeatable Read** | No | No | No in PG (snapshot); possible in standard/MySQL gap-lock nuances | No in PG (serialization error on write conflict) | Possible | MySQL/InnoDB |
| **Serializable** | No | No | No | No | No | — (opt-in everywhere) |

\*Lost update at Read Committed happens with read-modify-write in application code; a single atomic `UPDATE ... SET x = x + 1` does not lose updates because the row lock serialises it and PostgreSQL re-evaluates the row (EvalPlanQual).

Definitions with examples:

- **Dirty read**: read another transaction's uncommitted change; it may roll back — you acted on data that never existed.
- **Non-repeatable read**: same row read twice in one transaction, different values (concurrent UPDATE committed between).
- **Phantom**: same predicate query twice, different *set* of rows (concurrent INSERT matching the predicate).
- **Lost update**: two transactions read balance=100, both write balance=90 (each subtracting 10) — one subtraction vanishes.
- **Write skew**: two transactions read overlapping data, write *disjoint* rows, together violate an invariant. Classic: "at least one doctor on call" — both see 2 on call, both go off call, zero remain. Snapshot isolation (PG Repeatable Read) allows this; Serializable (SSI in PostgreSQL) detects the rw-antidependency cycle and aborts one. Other fixes: materialise the invariant as a row and lock it (`SELECT ... FOR UPDATE` on a guard row), or exclusion/unique constraints where expressible.

```sql
-- Write-skew-safe booking of the last seat, option A: lock the guard row
BEGIN;
SELECT seats_left FROM flights WHERE id = $1 FOR UPDATE;  -- serialises bookers
-- check seats_left > 0 in app, then:
UPDATE flights SET seats_left = seats_left - 1 WHERE id = $1;
INSERT INTO bookings (...) VALUES (...);
COMMIT;

-- Option B: atomic conditional update (no explicit lock, no race)
UPDATE flights SET seats_left = seats_left - 1
WHERE id = $1 AND seats_left > 0
RETURNING seats_left;  -- zero rows returned = sold out
```

Option B pattern — *make the check part of the write* — is the single most useful concurrency idiom in application SQL. Similarly inventory decrement, coupon redemption (`WHERE redeemed_count < max`), balance debit (`WHERE balance >= amount`).

### 5.3 MVCC and VACUUM in PostgreSQL

```mermaid
flowchart LR
    subgraph Heap["Heap page: versions of row id=7"]
        V1["xmin=100 xmax=150<br/>balance=100 (dead)"]
        V2["xmin=150 xmax=∞<br/>balance=90 (live)"]
    end
    T1["Txn snapshot 120<br/>sees balance=100"] --> V1
    T2["Txn snapshot 200<br/>sees balance=90"] --> V2
    VAC["VACUUM<br/>reclaims V1 when no<br/>snapshot can see it"] -.-> V1
```

- Every row version carries `xmin` (creating transaction) and `xmax` (deleting/updating transaction). UPDATE = insert new version + mark old. A reader's **snapshot** decides which version is visible. **Readers never block writers and writers never block readers** — the MVCC promise.
- Dead versions accumulate until **VACUUM** marks their space reusable (and updates the visibility map enabling index-only scans, and freezes old transaction ids to prevent **transaction ID wraparound** — a hard-stop failure mode if autovacuum is starved; ~2 billion transactions is the horizon, freezing is mandatory maintenance).
- **Bloat**: tables/indexes grow when updates outpace vacuum — long-running transactions hold back the vacuum horizon (one idle-in-transaction session can bloat a whole database), as do replication slots retaining WAL, and prepared transactions. Monitor `n_dead_tup`, autovacuum logs, `pg_stat_activity` for old snapshots.
- **HOT (Heap-Only Tuple) updates**: if an UPDATE touches no indexed column and the page has free space, the new version chains on the same page with no new index entries — cheaper updates, less index bloat. Fillfactor < 100 leaves room for this on update-heavy tables.
- InnoDB contrast: undo log holds old versions; purge thread cleans; clustered index means updates to PK are delete+insert. Same MVCC idea, different plumbing — do not claim PostgreSQL specifics for MySQL or vice versa.

### 5.4 Locking: optimistic vs pessimistic

| | Pessimistic (`SELECT ... FOR UPDATE`) | Optimistic (version column) |
|---|---|---|
| Idea | Lock first, then work | Work, then check nobody changed it |
| Best when | Contention high, critical section short, invariant spans rows | Contention low, think-time long (user editing a form), reads dominate |
| Failure mode | Lock waits, deadlocks, throughput ceiling on hot row | Retry storms under contention; wasted work |
| Implementation | Row locks (FOR UPDATE / FOR SHARE / FOR NO KEY UPDATE), advisory locks | `UPDATE ... SET ..., version = version+1 WHERE id=? AND version=?`; 0 rows = conflict, retry/reload |

```sql
-- Optimistic locking
UPDATE documents SET body = $2, version = version + 1
WHERE id = $1 AND version = $3;   -- check rowcount in app

-- Pessimistic, queue pattern: workers claim jobs without blocking each other
SELECT id FROM jobs WHERE status = 'ready'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 10;
```

`SKIP LOCKED` turns a table into a workable job queue. `NOWAIT` fails fast instead of queueing. Lock granularity ladder: row < page (some engines) < table (`ACCESS EXCLUSIVE` for DDL in PostgreSQL — why a migration can queue behind, and block, everything; set `lock_timeout` for DDL).

**Distributed locks** (Redis Redlock etc.): know the critique — clock drift and GC pauses can break mutual exclusion; fencing tokens (monotonic token checked by the resource) are the correct completion. Prefer database constraints/locks when the resource is the database.

### 5.5 Deadlocks

Cycle in the wait-for graph: T1 holds A wants B; T2 holds B wants A. Engine detects (PostgreSQL deadlock_timeout ~1s) and aborts one victim with an error — **your code must retry**. Prevention: consistent lock ordering (always lock accounts in id order), short transactions, lock rows in one statement where possible, avoid user think-time inside transactions, index FK columns (missing FK index → broader locks on parent deletes/updates). Retry with backoff + jitter, bounded attempts, only for idempotent/transactional units of work.

### 5.6 Pooling, timeouts, and transaction hygiene

- Keep transactions **short**; never hold one open across an HTTP call, user input, or queue publish. Long transactions block vacuum, hold locks, and pin connections.
- Set `statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout` — defaults of "forever" convert small incidents into outages.
- Pool size: start near `(cores × 2) + effective_spindles` (HikariCP guidance) and measure; more connections past saturation increase latency (queueing theory / Universal Scalability Law). PgBouncer transaction mode multiplexes thousands of app connections onto tens of server connections.
- **Outbox pattern** for "DB write + publish event" atomicity: insert event row in the same transaction; relay process publishes and marks sent. Dual-write without outbox loses or duplicates events. Consumers must still be idempotent (at-least-once delivery).

---

## 6. Replication, Partitioning/Sharding, Backup/PITR, Zero-Downtime Migrations

### 6.1 Replication

```mermaid
flowchart LR
    App["Application"] -->|writes| P["Primary<br/>WAL / binlog"]
    P -->|streaming replication| R1["Replica 1<br/>(read scaling, HA standby)"]
    P -->|streaming replication| R2["Replica 2<br/>(analytics / backup)"]
    App -.->|"reads that tolerate lag"| R1
    App -.->|"read-your-writes"| P
```

- **Physical replication** (PostgreSQL streaming, MySQL binlog row-based is logical-ish): replica replays WAL; near-identical copy; used for HA and read scaling.
- **Logical replication** (PostgreSQL logical, MySQL binlog): row changes per table; selective, cross-version, feeds CDC/analytics; DDL not replicated automatically.
- **Synchronous vs asynchronous**: async = primary commits without waiting (fast, small data-loss window on failover = RPO > 0); sync = wait for replica ack (RPO 0, latency + availability coupling — if sync replica dies, writes stall unless quorum/any-one sync config). PostgreSQL `synchronous_commit` can be tuned per transaction: critical payments sync, telemetry async.
- **Replication lag** consequences: read-your-writes violation ("I updated my profile, page shows old name") — route post-write reads to primary briefly, or track LSN/GTID and wait for replica to catch up, or accept and design UX. Lag sources: long transactions on primary, replica applying single-threaded (parallel apply helps), DDL, network.
- **Failover**: promotion + fencing (old primary must not accept writes → split brain), connection redirection (proxy/DNS/VIP), and the honest admission that failover is an operational drill, not a checkbox. Managed services (RDS Multi-AZ, Cloud SQL HA) automate much of this; know what they do not: application retry, in-flight transaction outcomes (unknown commit state → idempotency keys).

### 6.2 Partitioning vs sharding

- **Partitioning** (one database, table split): range by date (logs/orders — drop old partitions = instant retention), list by region, hash by tenant. Benefits: partition pruning, per-partition vacuum/index maintenance, cheap archival. PostgreSQL declarative partitioning; global unique constraints across partitions are limited (unique index must include partition key) — a real design constraint.
- **Sharding** (many databases, each a subset): shard key choice is destiny. Good key: high cardinality, even distribution, present in most queries (tenant_id, user_id). Bad: timestamp (hot shard), low cardinality, key absent from queries (scatter-gather everywhere). Costs: cross-shard joins/transactions (avoid by design or accept sagas), rebalancing (consistent hashing / virtual shards), operational multiplication.
- **Order of scaling levers** (say this before proposing shards): indexes/query fixes → connection pooling → cache hot reads → read replicas → vertical scale → partitioning → sharding. Sharding is the last lever because it taxes every future feature.
- **Hot partition**: one tenant/celebrity/key dominates. Mitigations: split hot key (key + bucket suffix, merge on read), cache, rate-limit, dedicated shard for whale tenants.

### 6.3 Backup and PITR

- **Logical backup** (`pg_dump`, `mysqldump`): portable, selective restore, slow for large DBs, consistent snapshot via transaction. **Physical backup** (base backup + WAL archive): fast restore of whole cluster, enables **PITR** — restore base, replay WAL to just before the bad DELETE at 14:03. Tools: pgBackRest, WAL-G, Barman; managed: RDS automated backups/PITR.
- **RPO** = how much data loss (time) is acceptable; **RTO** = how long restore may take. These two numbers choose the strategy; quote them in design answers.
- **A backup never restored is a hypothesis.** Drill restores on schedule; test PITR to a timestamp; verify checksums (`data_checksums`), monitor WAL archiving failures (archive backlog fills disk → database stops).
- Snapshots alone are not PITR; replication is not backup (the bad DELETE replicates faithfully).

### 6.4 Zero-downtime schema migrations (expand–contract)

```mermaid
flowchart LR
    E["1 EXPAND<br/>add nullable column / new table<br/>(backward compatible)"] --> B["2 BACKFILL<br/>batched, throttled,<br/>idempotent updates"]
    B --> D["3 DUAL-WRITE / TRIGGER<br/>app writes both shapes"] --> C["4 CONTRACT<br/>add NOT NULL / drop old<br/>after old code is gone"]
```

Rules: every migration backward-compatible with currently deployed code (deploy order: schema expand → code → schema contract); add columns nullable or with fast defaults (PostgreSQL 11+ constant defaults are metadata-only); create indexes `CONCURRENTLY`; add FKs `NOT VALID` then `VALIDATE CONSTRAINT` (avoids long lock); backfill in small batches with sleeps, watching replica lag; rename = add new + dual-write + drop old, never in-place rename under live traffic; set `lock_timeout` so DDL fails fast instead of queueing behind a long transaction and blocking all new queries behind it. Tools: Flyway/Liquibase/Alembic/Prisma Migrate for versioning; gh-ost / pt-online-schema-change historically for MySQL; expand-contract discipline matters more than the tool.

---

## 7. PostgreSQL vs MySQL/InnoDB

| Dimension | PostgreSQL | MySQL / InnoDB |
|---|---|---|
| Storage | Heap tables; all indexes secondary (TID pointers) | Clustered PK; secondary indexes store PK |
| MVCC cleanup | VACUUM (dead tuples in heap); wraparound freezing | Undo log + purge thread |
| Default isolation | Read Committed | Repeatable Read (with gap/next-key locks) |
| SQL richness | Window fns, CTEs, JSONB+GIN, arrays, ranges, exclusion constraints, partial/expression indexes, `RETURNING`, rich types (inet, uuid, tstzrange) | JSON (binary, generated-column indexes), window fns + CTEs since 8.0, `ON DUPLICATE KEY UPDATE` |
| DDL | Transactional DDL (most), CONCURRENTLY indexes | Atomic DDL in 8.0 for many ops; online ALTER INPLACE; DDL implicitly commits historically |
| Replication | Physical streaming + logical; sync options per txn | Binlog (row), GTID, Group Replication / InnoDB Cluster |
| Extensibility | Extensions: PostGIS, pg_trgm, pgvector, TimescaleDB | Fewer; HeatWave etc. in Oracle cloud |
| Planner | Cost-based, parallel query, extended statistics | Cost-based, histogram stats (8.0), optimizer hints |
| Known edges | Vacuum/bloat care; connection-per-process (pool!) | Gap locks surprise; clustered PK choice critical; `ONLY_FULL_GROUP_BY` history |

Neither is "better" absolutely: PostgreSQL for complex queries, rich types, constraints, geospatial/vector; MySQL for simple high-throughput OLTP with clustered-PK access patterns and its replication ecosystem. In interviews, justify from workload, not fashion. SQLite deserves a mention for embedded/edge/single-node (WAL mode, one writer) — choosing it deliberately is a senior signal.

---

## 8. MongoDB, Redis, Kafka as Data Movement

### 8.1 MongoDB document modelling: embed vs reference

Model for **access patterns**, not entity purity. The question is never "is this normalised?" but "what is read together, written together, and how does it grow?"

| Embed (subdocuments/arrays) | Reference (separate collection + id) |
|---|---|
| Read together almost always (order + line items) | Read independently (user vs their 10k orders) |
| Bounded growth (addresses of a user: few) | Unbounded growth (comments on a viral post) |
| One-to-few, data owned by parent | Many-to-many, shared data updated in one place |
| Atomic update of whole aggregate in one document | Independent lifecycle / different access control |
| Duplication acceptable & owned | Duplication would cause update anomalies |

Hard limits: **16 MB document size**; unbounded arrays are the classic MongoDB failure (document grows, moves, indexes bloat, updates rewrite). Patterns: **subset pattern** (embed recent 10 comments, reference the rest), **bucket pattern** (time-series: one doc per sensor per hour with array of readings), **computed pattern** (store aggregates), **extended reference** (duplicate the few fields needed for display — name/avatar — accept staleness or update on change), **schema versioning** field for evolving shapes.

```javascript
// Order with embedded items: read together, bounded, atomic
{
  _id: ObjectId("..."), customerId: 42, status: "paid",
  items: [ { sku: "A1", qty: 2, unitPriceCents: 49900 },
           { sku: "B7", qty: 1, unitPriceCents: 129900 } ],
  totalCents: 229700, createdAt: ISODate("2026-12-21T10:00:00Z"),
  schemaVersion: 3
}
```

Transactions: multi-document ACID transactions exist (4.0+ replica sets, 4.2+ sharded) but cost performance and should be the exception — good modelling makes most operations single-document atomic. `$lookup` is a left outer join — available, but if every query joins, the model (or the database choice) is wrong. Validation: JSON Schema validators per collection; "schemaless" means schema lives in code and discipline, not that there is none.

**ESR index rule** — Equality, Sort, Range: order compound index fields as equality predicates first, then sort fields, then range predicates, so the index can seek, return sorted order, and bound the range in one structure:

```javascript
// Query: { customerId: 42, status: "paid", createdAt: { $gte: d } } sort { createdAt: -1 }
// ESR: equality (customerId, status) → sort/range (createdAt)
db.orders.createIndex({ customerId: 1, status: 1, createdAt: -1 })
db.orders.find({ customerId: 42, status: "paid", createdAt: { $gte: d } })
         .sort({ createdAt: -1 }).explain("executionStats")
// Check: totalDocsExamined ≈ nReturned, no SORT stage, IXSCAN not COLLSCAN
```

Covered queries (all fields in index, `_id` excluded or included) avoid document fetch — same covering idea as SQL. Shard key choice mirrors Section 6.2: cardinality, distribution, query presence; hashed shard keys spread writes but kill range queries on that key.

**Aggregation pipeline** — stages compose like Unix pipes; order matters (filter early with `$match` on indexed fields):

```javascript
db.orders.aggregate([
  { $match: { status: "paid", createdAt: { $gte: ISODate("2026-12-01") } } },
  { $group: { _id: "$customerId", orders: { $sum: 1 }, revenue: { $sum: "$totalCents" } } },
  { $match: { revenue: { $gte: 100000 } } },
  { $sort: { revenue: -1 } },
  { $limit: 20 }
])
```

Know: `$unwind` (array → rows, explodes cardinality), `$lookup` + `$unwind` join pattern, `$facet` for multi-dimension counts, `$merge/$out` to materialise, and that aggregation on huge data belongs in a warehouse (or Atlas Data Federation / change-stream-fed analytics), not the OLTP primary.

### 8.2 Redis: data structures and what each is for

Redis is an in-memory data-structure server, single-threaded command execution (6.0+ I/O threads assist networking; command execution remains effectively serial — hence atomicity of single commands and Lua scripts).

| Structure | Commands | Interview use |
|---|---|---|
| String | GET/SET/INCR, SET NX EX | Cache values, counters, idempotency keys, simple locks |
| Hash | HSET/HGETALL | Object fields, partial updates |
| List | LPUSH/BRPOP | Queues (or use Streams), recent-items |
| Set | SADD/SISMEMBER | Membership, unique visitors, tags |
| Sorted Set | ZADD/ZRANGE BYSCORE | Leaderboards, rate limiting (sliding window), delayed jobs, priority queues |
| Stream | XADD/XREADGROUP | Durable-ish event log with consumer groups, pending/ack |
| HyperLogLog | PFADD/PFCOUNT | Approximate unique counts (~0.81% error, 12 KB) |
| Bitmap | SETBIT/BITCOUNT | Daily-active flags per user id |
| Geo | GEOADD/GEOSEARCH | Nearby search |

Persistence: **RDB** snapshots (compact, loss window = snapshot interval) + **AOF** append-only log (fsync everysec default = ≤1s loss; always = slow, safe). Replication async; Sentinel/Cluster for HA/sharding (16,384 hash slots, hash tags `{user:42}` co-locate keys). Eviction policies: `allkeys-lru/lfu`, `volatile-ttl`, `noeviction` (writes fail — correct for a queue, wrong for a cache). Memory is the cost: model key count × value size × overhead; big keys (a 100 MB hash) block the single thread on delete (use `UNLINK`, lazy freeing) and unbalance clusters.

### 8.3 Cache patterns and failure modes

```mermaid
sequenceDiagram
    participant App
    participant Cache as Redis
    participant DB as Database
    App->>Cache: GET product:42
    alt hit
        Cache-->>App: value
    else miss
        App->>DB: SELECT ...
        DB-->>App: row
        App->>Cache: SET product:42 value EX 300 (+ jitter)
    end
```

- **Cache-aside (lazy loading)**: app reads cache, on miss loads DB and fills. Simple, resilient (cache down → DB load, not outage), stale window = TTL. The default answer.
- **Read-through / write-through**: cache layer loads/writes DB synchronously; fresher, more coupling; write-through adds latency to writes and caches data never read.
- **Write-behind (write-back)**: write cache, flush async — fast, risks loss on cache failure; only with durability design.
- **TTL design**: TTL = staleness budget, not a magic number. Add **jitter** (±10–20%) so keys filled together don't expire together. Negative caching: cache "not found" briefly to absorb penetration.
- **Stampede / thundering herd**: hot key expires, 10k requests miss simultaneously, DB crushed. Fixes: request coalescing / single-flight (one loader, others wait), lock around rebuild (`SET NX` with short expiry), stale-while-revalidate (serve stale, refresh async), probabilistic early expiration.
- **Avalanche**: many keys expire at once (same TTL, or cache restart empties everything). Fixes: jitter, warm-up, multi-level cache, DB protection (rate limit / circuit breaker on cache-miss path), Redis persistence + replica promotion.
- **Penetration**: queries for non-existent keys bypass cache every time (attack or bug). Fixes: negative caching, Bloom filter of existing ids, input validation.
- **Consistency**: cache and DB will diverge; choose invalidation on write (delete key after DB commit — delete, don't update, to avoid race writing stale value) + TTL as backstop. The delete-after-commit race (concurrent read refills old value between commit and delete) is bounded by TTL; name it, don't pretend it away.

**Rate limiting with Redis** (fixed window INCR+EXPIRE is approximate at boundaries; sliding window with sorted set is exact but heavier; token bucket via Lua script is atomic):

```lua
-- Token bucket (atomic in one script): KEYS[1]=bucket, ARGV: now_ms, capacity, refill_per_ms, cost
-- State stored as hash {tokens, ts}; refill lazily by elapsed time.
local state = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(state[1]) or tonumber(ARGV[2])
local ts = tonumber(state[2]) or tonumber(ARGV[1])
tokens = math.min(tonumber(ARGV[2]), tokens + (tonumber(ARGV[1]) - ts) * tonumber(ARGV[3]))
if tokens >= tonumber(ARGV[4]) then
  redis.call('HMSET', KEYS[1], 'tokens', tokens - tonumber(ARGV[4]), 'ts', ARGV[1])
  redis.call('PEXPIRE', KEYS[1], 60000)
  return 1
end
redis.call('HMSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[1])
redis.call('PEXPIRE', KEYS[1], 60000)
return 0
```

### 8.4 Kafka as data movement (the database-adjacent essentials)

```mermaid
flowchart LR
    P["Producers<br/>(key = order_id)"] --> T["Topic: orders<br/>Partition 0 | 1 | 2 | 3<br/>append-only log, offsets"]
    T --> G1["Consumer group A<br/>billing (parallel by partition)"]
    T --> G2["Consumer group B<br/>analytics"]
    G1 --> DLQ["Dead-letter topic<br/>poison messages"]
```

- **Topic = partitioned append-only log.** Partition is the unit of parallelism and ordering: order guaranteed *within* a partition only, so the **key** chooses partition and defines ordering scope (key = order_id → all events for one order in order; key = user_id → per-user order). No key = round-robin/sticky batching, no ordering.
- **Offset** = position in partition log; consumers commit offsets to mark progress. Retention by time/size, not by consumption — replay is a feature (rebuild a projection, backfill a new consumer).
- **Consumer groups**: partitions divided among group members; max useful parallelism = partition count; adding consumers beyond partitions idles them. Rebalance on membership change (cooperative-sticky assignor reduces stop-the-world).
- **Delivery semantics**: at-most-once (commit before process — loss), at-least-once (process then commit — duplicates; **the practical default**), exactly-once *within Kafka* (idempotent producer + transactions across consume-transform-produce). End-to-end exactly-once into an external DB still needs idempotent writes / transactional outbox on the sink side. Say: *"Exactly-once is a property of a system design — idempotent consumers plus dedup keys — not a checkbox."*
- **Producer durability**: `acks=all` + `min.insync.replicas=2` + replication factor 3 survives one broker loss without data loss; `acks=1` trades durability for latency.
- **DLQ**: after bounded retries with backoff, poison messages go to a dead-letter topic with error context; alert on DLQ rate; tooling to inspect/replay after fix. Infinite retry on one bad message blocks its partition (head-of-line) — DLQ is how you unblock without losing data.
- **Schema**: Avro/Protobuf/JSON Schema + registry with compatibility checks (backward/forward); events are contracts. CDC (Debezium) streams DB changes into Kafka — the bridge between OLTP truth and downstream projections/search/cache invalidation.

### 8.5 CAP, PACELC, consistency models

**CAP**: during a network **P**artition, choose **C**onsistency (linearizable: reject/queue some requests) or **A**vailability (answer possibly stale). When there is no partition, you can have both — CAP is a statement about partition behaviour, not everyday behaviour. Most "CP vs AP" database labels describe default tuning, and many systems are tunable per operation (Cassandra consistency levels, Dynamo-style quorums R+W>N).

**PACELC** extends it: **E**lse (no partition), choose **L**atency or **C**onsistency. This is the everyday trade-off: synchronous cross-region replication buys consistency with latency, every minute of every day, not just during partitions.

| Model | Guarantee | Example systems / setting |
|---|---|---|
| Linearizable (strong) | Every read sees latest completed write; single-copy illusion | Single-primary SQL reads on primary, etcd, Spanner |
| Sequential | All see same order, not necessarily real-time | Some replicated stores |
| Read-your-writes | You see your own writes | Session stickiness / LSN wait on replicas |
| Monotonic reads | Never go back in time | Sticky replica per session |
| Causal | Cause precedes effect | Vector-clock / session-token systems |
| Eventual | Replicas converge if writes stop | Async replicas, DNS, CDN, AP stores |

Interview move: state the consistency each *feature* needs (balance: linearizable; like-count: eventual; profile-after-edit: read-your-writes) instead of one global setting.

### 8.6 Choosing SQL vs NoSQL — decision table

| Signal | Lean SQL (PostgreSQL/MySQL) | Lean document (MongoDB) | Lean wide-column/KV (Cassandra/DynamoDB) | Lean Redis |
|---|---|---|---|---|
| Relations/joins central | ✅ | ⚠️ modelled away | ❌ | ❌ |
| Multi-row invariants/transactions | ✅ | ⚠️ single-doc by design | ❌ (lightweight txn, costly) | ❌ |
| Schema evolves per record | ⚠️ JSONB column helps | ✅ | ✅ | — |
| Access pattern known, huge write scale, multi-region active-active | ⚠️ sharding work | ⚠️ sharding | ✅ | — |
| Ad-hoc queries/reporting | ✅ | ⚠️ aggregation | ❌ | ❌ |
| Sub-ms reads, ephemeral/derived data | ❌ | ❌ | ⚠️ | ✅ |
| Team expertise / ops maturity | Decide honestly — the DB you can operate beats the fashionable one | | | |

Default senior answer: *"Start PostgreSQL. It covers relational, JSONB document, full-text, geospatial, vector, and queue-ish workloads in one operational footprint. Add Redis for cache/rate-limit, Kafka for event movement, and a specialised store only when a measured access pattern or scale number demands it — each extra store is backup, monitoring, security, and on-call surface."*

---

## 9. Worked Case Studies

### 9.1 Case study A: Payments ledger (correctness first)

**Requirements**: record money movement; never lose or double-apply; audit forever; balances queryable; ~500 TPS peak initially, growth 10×.

**Design: double-entry ledger on PostgreSQL.**

```mermaid
flowchart LR
    API["Payment API<br/>Idempotency-Key"] --> TXN["One DB transaction"]
    TXN --> J["journal_entries<br/>(immutable header)"]
    TXN --> L["ledger_lines<br/>debit + credit, sum = 0"]
    TXN --> B["account_balances<br/>conditional update"]
    TXN --> O["outbox_events"]
    O --> K["Kafka: payment.completed"]
```

```sql
CREATE TABLE accounts (
  id BIGINT PRIMARY KEY, currency CHAR(3) NOT NULL,
  balance_cents BIGINT NOT NULL CHECK (balance_cents >= 0),  -- if overdraft disallowed
  version BIGINT NOT NULL DEFAULT 0
);
CREATE TABLE journal_entries (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  idempotency_key TEXT UNIQUE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE TABLE ledger_lines (
  entry_id BIGINT NOT NULL REFERENCES journal_entries(id),
  account_id BIGINT NOT NULL REFERENCES accounts(id),
  amount_cents BIGINT NOT NULL,  -- signed: +credit, -debit; lines of an entry sum to 0
  PRIMARY KEY (entry_id, account_id)
);
```

Transfer transaction: insert journal entry (unique idempotency key absorbs client retries — on conflict, return original result); conditional debit `UPDATE accounts SET balance_cents = balance_cents - $amt WHERE id=$from AND balance_cents >= $amt` (0 rows → insufficient funds, rollback); credit; insert two lines summing to zero; insert outbox event; commit. Lock accounts in **id order** when both rows need `FOR UPDATE` to prevent deadlocks. Ledger lines are **append-only**: corrections are reversing entries, never UPDATE/DELETE (revoke those privileges from app role). Balance table is a maintained projection; nightly reconciliation recomputes `SUM(amount_cents)` per account vs stored balance and alerts on drift. Reads of balance: primary (linearizable) for spend decisions; replica for statements. Partition ledger_lines by month when row count demands; archive cold partitions to object storage with checksums.

**Trade-offs to verbalise**: single-primary PostgreSQL comfortably handles thousands of TPS with this shape; sharding a ledger destroys cross-account atomicity, so scale by vertical + partitioning + read replicas first; if multi-region active-active is demanded, you are choosing conflict resolution over strict balance invariants — make the business say that out loud.

### 9.2 Case study B: 50M orders/month e-commerce

**Math first**: 50M/month ≈ 19 orders/sec average, ~100–200/sec peak (5–10×). Each order ~5 items → 250M item rows/month, 3B/year. Reads: order status/tracking/list dominate writes maybe 20:1 → ~4k read QPS peak. **Conclusion that wins interviews: this is not a sharding problem.** A well-indexed PostgreSQL primary (or MySQL) with replicas and Redis cache handles it; the design work is data lifecycle and hot paths, not exotic distribution.

```mermaid
flowchart TD
    CDN["CDN: product images/pages"] --> API["API services"]
    API --> R["Redis: product cache,<br/>session, rate limit"]
    API --> P["PostgreSQL primary<br/>orders partitioned by month"]
    P --> RR["Read replicas:<br/>order history, tracking"]
    P --> CDC["CDC / outbox"] --> K["Kafka: order events"]
    K --> S["Search index (OpenSearch)"]
    K --> W["Warehouse (analytics)"]
    P --> ARCH["Cold partitions →<br/>object storage (Parquet)"]
```

Key decisions: orders partitioned `RANGE (created_at)` monthly (pruning for recent queries, detach+archive old months, per-partition indexes); PK `(created_at, id)` or id with partition key included in uniques — know the constraint; UUIDv7 ids (time-ordered, index-friendly, no sequence contention across services); order list via keyset pagination on `(customer_id, created_at DESC, id DESC)` covering index; product catalogue in Redis cache-aside with jittered TTL + invalidation on price change; inventory decrement conditional update (Section 5.2) — hot SKU during flash sale: queue admissions / reserve with TTL in Redis then confirm in DB, accepting designed eventual consistency for stock display while DB remains truth for confirmed orders; search and analytics never query OLTP (CDC to OpenSearch/warehouse). Backups PITR, RPO ≤ 5 min, RTO ≤ 1 h stated; load test at 3× peak before sale events.

### 9.3 Case study C: Multi-tenant SaaS (CRM-shaped)

**Tenancy models**: (1) shared DB, shared tables, `tenant_id` on every row — cheapest, scales to many small tenants, isolation is application + Row-Level Security; (2) shared DB, schema per tenant — stronger separation, migration pain × N schemas; (3) DB per tenant — strongest isolation/compliance, highest cost/ops, fits few large tenants. Common evolution: start (1), move whale/regulated tenants to (3) — "pool + silo" hybrid.

```sql
ALTER TABLE leads ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON leads
  USING (tenant_id = current_setting('app.tenant_id')::bigint);
-- App sets per transaction: SET LOCAL app.tenant_id = $1;
-- Every index leads with tenant_id:
CREATE INDEX idx_leads_tenant_status_created
  ON leads (tenant_id, status, created_at DESC);
```

Non-negotiables: `tenant_id` in every table, every index prefix, every unique constraint (`UNIQUE (tenant_id, email)`), every cache key (`t:{tenant}:...`), every background job payload; RLS as defence-in-depth even with app filtering (one forgotten WHERE must not leak across tenants — the existential SaaS bug); noisy-neighbour controls (per-tenant rate limits, statement timeouts, connection budgets); per-tenant data export/delete (GDPR/DPDP erasure) designed from day one; shard later by tenant_id if needed — the key is already everywhere, which is exactly why you put it there.

### 9.4 SQL injection prevention

Injection = untrusted input interpreted as SQL syntax. The fix is structural, not filtering:

```python
# VULNERABLE: string concatenation
cursor.execute(f"SELECT * FROM users WHERE email = '{email}'")
# email = "' OR '1'='1"  -> returns all users

# SAFE: parameterised query — driver sends value separately from SQL text
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
```

```typescript
// Node pg: parameters $1..$n; never interpolate user input into SQL text
const { rows } = await pool.query(
  'SELECT id, name FROM users WHERE email = $1 AND tenant_id = $2',
  [email, tenantId],
);
// Prisma / ORMs parameterise by default; raw escape hatches need the same discipline:
// prisma.$queryRaw`... ${value}` parameterises; $queryRawUnsafe with concat does not.
```

Rules: parameterise **every** value (including LIMIT where driver supports, ids, search terms); identifiers (table/column/order direction) cannot be parameters — allowlist them from fixed maps, never echo raw input; LIKE patterns: escape `%_\\` in user input and use `ESCAPE`; least-privilege DB user for the app (no DDL, no superuser, no access to other tenants' schemas); errors to clients generic, details to logs; WAF is a seatbelt, parameterisation is the brakes. Second-order injection: data stored safely then concatenated later — parameterise at every sink regardless of source. NoSQL injection exists too (operator injection `{"$gt": ""}` in Mongo queries from JSON bodies) — validate types, cast ids, reject objects where scalars expected.

---

## 10. 36+ Tiered Q&A

### Tier 1 — Fundamentals (must be instant)

**Q1. Primary key vs unique key vs index?** PK = chosen candidate key, NOT NULL, one per table, clustered in InnoDB. Unique constraint = candidate key, may allow NULLs, many per table. Index = physical access structure; unique/PK constraints are *implemented* via unique indexes but are logical rules first.

**Q2. DELETE vs TRUNCATE vs DROP?** DELETE: row-by-row, logged, WHERE-able, triggers fire, space reusable after vacuum. TRUNCATE: removes all rows fast (new relfilenode in PG), minimal logging, resets identity optionally, takes stronger lock. DROP: removes table entirely.

**Q3. WHERE vs HAVING?** WHERE filters rows before grouping (can use indexes); HAVING filters groups after aggregation.

**Q4. CHAR vs VARCHAR vs TEXT?** CHAR pads to fixed length (codes). VARCHAR(n) enforces max length. TEXT unbounded; in PostgreSQL VARCHAR/TEXT performance is identical — choose VARCHAR(n) only as a real constraint, not habit. MySQL TEXT cannot have plain index/default the same way.

**Q5. What is a view vs materialised view?** View = stored query, always fresh, no storage. Materialised view = stored result, stale until REFRESH (CONCURRENTLY needs unique index), trades freshness for speed.

**Q6. Inner vs left join?** Inner keeps matches only; left keeps all left rows with NULL extension. Filter placement in ON vs WHERE changes left-join semantics.

**Q7. What does an index cost?** Write amplification on every DML, storage, cache pressure, vacuum/purge work. Benefit: seek vs scan, ordering, covering.

**Q8. ACID in one line each?** Section 5.1 — atomicity all-or-nothing, consistency constraints hold, isolation concurrency degree, durability survives crash via WAL+fsync.

**Q9. Normalization purpose?** Remove update anomalies by storing each fact once; 1NF atomic, 2NF whole key, 3NF nothing but the key.

**Q10. SQL vs NoSQL in one sentence?** SQL optimises correctness and ad-hoc relational querying; NoSQL stores optimise a known access pattern at scale — choose by access pattern and invariants, default PostgreSQL.

**Q11. What is a transaction?** A unit of work executed atomically and in isolation at a chosen level; commit makes it durable, rollback erases it.

**Q12. Redis vs Memcached?** Redis: rich structures, persistence, replication, Lua, streams. Memcached: simple multithreaded KV cache. New designs usually pick Redis unless pure-cache simplicity dominates.

### Tier 2 — Senior (mechanism + trade-off)

**Q13. Why is my index not being used?** Section 3.5 checklist: selectivity, function/cast on column, leading wildcard, stale stats, tiny table, partial-index predicate mismatch. Diagnose via EXPLAIN, fix shape/stats/index.

**Q14. Composite index column order?** Equalities first (most-reused prefix first), then sort/range column; leftmost-prefix rule; one range consumes ordering. ESR is the MongoDB name for the same idea.

**Q15. Read Committed vs Repeatable Read in PostgreSQL?** RC: new snapshot per statement — non-repeatable reads/phantoms possible. RR: one snapshot per transaction — stable reads, write conflicts abort with serialization error; write skew still possible (needs Serializable/SSI or guard-row lock).

**Q16. Optimistic vs pessimistic locking choice?** Contention and think-time decide (Section 5.4 table). Version column for low contention/long think; FOR UPDATE for hot invariants/short sections; conditional atomic UPDATE often beats both.

**Q17. How do you paginate 10M rows in an API?** Keyset cursor on (created_at, id) with matching index; OFFSET degrades linearly and drifts. Offer cursor + limit, total count only if truly needed (expensive; estimate or cache).

**Q18. Replication lag breaks read-your-writes — fixes?** Read from primary post-write (time-boxed), LSN/GTID wait, session stickiness, or UX that tolerates it. Name lag sources and monitoring.

**Q19. Embed vs reference in MongoDB?** Read-together + bounded + owned → embed; unbounded/independent/shared → reference; subset/bucket/extended-reference patterns between (Section 8.1).

**Q20. Cache stampede/avalanche/penetration?** Definitions + fixes in Section 8.3: single-flight/stale-while-revalidate; TTL jitter/warm-up; negative caching/Bloom filter.

**Q21. Kafka ordering and parallelism?** Order within partition only; key defines ordering scope; parallelism capped by partition count; consumer group divides partitions.

**Q22. Exactly-once — real?** Within Kafka: idempotent producer + transactions. End-to-end: at-least-once delivery + idempotent consumer (dedup key/unique constraint) + outbox. Anyone promising a checkbox is selling something.

**Q23. Connection pool sizing?** Small: ~cores×2 active; queue in pool/PgBouncer; thousands of DB connections reduce throughput. Timeouts everywhere.

**Q24. Zero-downtime column rename?** Expand-contract: add new, dual-write/backfill, switch reads, drop old after old code gone. Never in-place under traffic (Section 6.4).

**Q25. UUIDv4 vs v7 vs auto-increment PK?** Auto-inc: compact, append-friendly, reveals count/order, coordination across shards. UUIDv4: random, index fragmentation in clustered/B-tree inserts. UUIDv7: time-ordered UUID — distributed generation + append locality; current default recommendation for new systems needing UUIDs.

**Q26. How do you find slow queries in production?** pg_stat_statements / performance schema by total time; slow log; EXPLAIN (ANALYZE, BUFFERS); classify; fix shape→index→stats→schema; verify; guard with timeouts/alerts (Section 4.2).

### Tier 3 — Staff/Principal (judgement under ambiguity)

**Q27. When do you shard, and what do you do before?** Section 6.2 lever order; shard when single-primary write throughput/storage/tenant isolation truly exhausted after pooling/cache/replicas/vertical/partitioning; shard key = destiny; price cross-shard joins/transactions honestly.

**Q28. Multi-region active-active for orders — defend or refuse?** CAP/PACELC: partitions force stale-or-reject; active-active buys write availability/latency with conflict resolution. Orders with inventory/money invariants usually active-passive per region with regional primaries by tenant/home region; active-active for carts/views. Make business choose the invariant it will relax.

**Q29. Hot partition / celebrity key mitigation?** Split key with bucket suffix + merge reads, cache, dedicated capacity, rate-limit, async smoothing via queue. Detect via per-key metrics before users do.

**Q30. Schema evolution across 200 microservices sharing one DB?** They shouldn't share tables; database-per-service or at least schema-per-service with contracts; expand-contract; CDC/outbox for integration; shared DB = distributed monolith with extra steps. If forced: ownership map, no cross-service joins, migration windows.

**Q31. Cost optimisation of a database estate?** Right-size instance from CPU/IOPS/memory evidence, drop unused indexes, tier cold partitions to object storage, archive/delete by retention policy, replica count justified by read QPS/HA, storage type (gp3 vs io2) matched to IOPS need, reserved capacity after shape stabilises.

**Q32. Backfill 500M rows without downtime?** Batched by PK range, throttled, resumable checkpoint table, watch replica lag + autovacuum, idempotent updates, off-peak, kill switch. Never one giant UPDATE (locks, WAL spike, replica lag, vacuum debt).

**Q33. Consistency per feature in one product?** Balance linearizable, feed eventual, profile read-your-writes, counts approximate (HLL) — map each feature, implement with routing/TTL/quorum choices (Section 8.5).

**Q34. Database is at 95% CPU at 2 a.m. — your first 15 minutes?** Identify top queries by total time (pg_stat_statements), check lock waits and long transactions, check cache hit ratio and I/O waits, kill/rollback the runaway if identified, shed load (rate-limit, disable expensive feature), scale reads/replica or instance as bridge, then root-cause with plan evidence. Communicate before perfecting.

**Q35. Designing deletion/retention for privacy law?** Data map per table, soft-delete vs hard-delete policy, crypto-shredding option (per-subject key destruction), backups expire on schedule (deletion must age out of PITR window), audit log of erasure, legal-hold exception path.

**Q36. When is eventual consistency a product bug, not a trade-off?** When users act on stale data with money/safety consequences (double-spend, oversell confirmed orders, permission revocation lag). Revocation/authorization reads deserve strong consistency or short bounded staleness with explicit risk sign-off.

**Q37. PostgreSQL JSONB vs MongoDB for documents?** If documents relate to relational core and queries mix both: JSONB + GIN in PostgreSQL, one system to operate. MongoDB when document access pattern dominates, schema truly varies, and sharding/operational model fits. Benchmark the real queries.

**Q38. How do you test migrations?** Restore prod-like snapshot (anonymised), run migration timed, run app test suite against expanded schema with old and new code, verify rollback/forward-fix plan, rehearse backfill batches, check lock duration on largest tables.

---

## 11. 10 Verbatim 60-Second vs 3-Minute Scripts

*Speak these as written until the structure is automatic; then personalise examples only with work you truly did.*

### Script 1 — "Explain indexes"
**60s**: "An index is a sorted structure — usually a B-tree — mapping column values to row locations, so the database seeks in about three page reads instead of scanning the table. Composite indexes follow the leftmost-prefix rule: equalities first, then the sort or range column. A covering index also carries the columns the query selects, enabling index-only scans. Every index taxes writes and storage, so I add them from measured query patterns and drop unused ones."
**3m**: Add fanout/depth, leaf linkage for ranges, clustered vs heap, partial/expression/GIN variants, when planner correctly ignores an index, and audit via pg_stat_user_indexes.

### Script 2 — "Slow query in production"
**60s**: "I start from aggregate evidence — pg_stat_statements by total time, not anecdotes. I reproduce with production-like volume and parameters, run EXPLAIN ANALYZE with BUFFERS, and find the node eating time: estimate miss, seq scan, filter discards, sort spill, or lock wait. Fixes in leverage order: query shape, index, statistics, schema. I verify before/after and ship indexes concurrently with timeouts as guardrails."
**3m**: Add sargability examples, rows-examined vs returned, parameter skew, replica lag check, and regression alerting.

### Script 3 — "Isolation levels"
**60s**: "Isolation controls which concurrency anomalies you allow. Read Committed prevents dirty reads but allows non-repeatable reads and phantoms. Repeatable Read gives one snapshot per transaction. Serializable additionally prevents write skew. I default to Read Committed with atomic conditional updates, lock guard rows for spanning invariants, and use Serializable with retries where the invariant truly needs it."
**3m**: Walk the doctor-on-call write-skew example, lost update, EvalPlanQual, SSI aborts and retry requirement.

### Script 4 — "MVCC and VACUUM"
**60s**: "PostgreSQL keeps multiple versions of each row, tagged with creating and deleting transaction ids. Each reader sees the version visible to its snapshot, so readers never block writers. Dead versions are reclaimed by VACUUM, which also maintains the visibility map for index-only scans and freezes old ids against wraparound. Long transactions block vacuum and cause bloat, so transaction hygiene is an operational requirement."
**3m**: Add HOT updates, fillfactor, replication slots holding horizon, bloat monitoring.

### Script 5 — "SQL vs NoSQL"
**60s**: "I choose by access pattern and invariants. Relational when data is related, invariants span rows, and queries are ad hoc. Document when aggregates are read whole and schema varies. Wide-column when write scale and multi-region active-active dominate and queries are known. Redis for derived, ephemeral, sub-millisecond data. My default is PostgreSQL — it covers JSONB, search, geo and vector in one operational footprint — and I add stores only on measured need."
**3m**: Add decision table, operational cost per store, migration path, team expertise honesty.

### Script 6 — "Caching design"
**60s**: "Cache-aside with TTL plus jitter is my default: read cache, on miss load and fill; delete the key after DB commit on write; TTL bounds staleness. I design for the three failures: stampede — single-flight or stale-while-revalidate; avalanche — jitter and warm-up; penetration — negative caching or a Bloom filter. The database must survive a cold cache, so the miss path gets rate limits and circuit breakers."
**3m**: Add write-through/behind trade-offs, delete-vs-update race, memory sizing, eviction policy choice.

### Script 7 — "Sharding"
**60s**: "Sharding is my last scaling lever, after query fixes, pooling, caching, replicas, vertical scaling and partitioning — because it taxes every future join, transaction and migration. If we shard, the key must have high cardinality, even distribution, and appear in most queries, typically tenant or user id. I plan for hot shards, rebalancing with virtual shards, and cross-shard operations becoming sagas."
**3m**: Add consistent hashing, scatter-gather cost, whale-tenant silo, resharding rehearsal.

### Script 8 — "Replication and failover"
**60s**: "The primary streams its write-ahead log to replicas. Async replication is fast with a small data-loss window on failover; synchronous gives zero loss at latency and availability cost — I can tune per transaction. Lag breaks read-your-writes, so post-write reads route to primary or wait on LSN. Failover needs fencing against split brain and idempotent clients, because in-flight commits have unknown outcomes."
**3m**: Add RPO/RTO framing, logical replication/CDC uses, promotion drills.

### Script 9 — "Kafka delivery semantics"
**60s**: "Kafka is a partitioned append-only log; ordering holds within a partition, so the message key defines ordering scope, and partition count caps consumer parallelism. At-least-once is the practical default: process, then commit offset, and make consumers idempotent with dedup keys. Exactly-once inside Kafka uses idempotent producers and transactions; end-to-end it is a design property — outbox plus idempotent sink — not a setting. Poison messages go to a DLQ after bounded retries."
**3m**: Add acks/min.insync.replicas, rebalance, schema registry compatibility, replay for backfills.

### Script 10 — "Zero-downtime migration"
**60s**: "Expand, backfill, contract. First a backward-compatible schema change — nullable column, concurrent index, NOT VALID foreign key. Then batched, throttled, resumable backfill watching replica lag. Deploy code writing both shapes. Only when old code is gone, contract: add constraints, drop old columns. DDL runs with a lock timeout so it fails fast instead of blocking production queries behind it."
**3m**: Add rename choreography, validation scans, rollback vs forward-fix, rehearsal on restored snapshot.

---

## 12. Follow-Up Trap Chains

**Chain 1 — Index**: "Add index on status?" → Status has 3 values: selectivity too low alone → composite `(status, created_at)` or partial index for the rare hot status → "Why not index every column?" → write tax, planner chooses one index per table access typically, audit unused → "Index exists but seq scan chosen?" → planner may be right (>10% rows); check estimates/stats.

**Chain 2 — Count**: "COUNT(*) is slow" → MVCC must check visibility; no stored row count → approximate via `pg_class.reltuples` / stats, or maintained counter table, or cache with TTL → "Exact count for pagination?" → keyset pagination removes need; estimate + "10,000+" UX.

**Chain 3 — Transaction**: "Wrap it in a transaction" → isolation level? → anomaly still possible (write skew) → guard row / serializable / constraint → retry on serialization failure/deadlock → idempotency for client-visible retry.

**Chain 4 — Cache**: "Cache it in Redis" → invalidation? → delete-on-write + TTL → stampede on expiry? → single-flight/jitter → Redis down? → DB must survive cold cache; breaker + load shed → stale price shown? → bounded staleness stated, strong read at checkout.

**Chain 5 — MongoDB**: "Embed comments in post" → unbounded array, 16 MB limit → subset pattern (recent 10 embedded, rest referenced) → comment moderation query across posts? → reference collection with indexes; model follows access patterns, plural.

**Chain 6 — NOT IN**: "Rows not in subquery" → NULL in subquery poisons NOT IN → NOT EXISTS anti-join → performance: index on join key; hash anti-join for large sets.

---

## 13. War Stories (Generic Labelled Scenarios — Not Personal Claims)

> Use these to explain reasoning. In interviews, label them as scenarios you have studied/designed for, unless they genuinely match your own verified experience.

**Scenario A — The idle transaction that bloated checkout.** A reporting job opened a transaction, read once, then waited on an external API for 40 minutes. Vacuum horizon froze; orders table bloated 6×; index-only scans degraded; disk filled. *Lesson*: `idle_in_transaction_session_timeout`, separate reporting replica, alert on oldest snapshot age. *Fix pattern*: kill session, vacuum catches up, add guardrails — in that order, communicated.

**Scenario B — OFFSET pagination melts the orders page.** Page 5,000 of order history scanned/discarded 250k rows per request; marketing email drove traffic; p95 went 200 ms → 9 s. *Lesson*: keyset pagination + covering index; deep pages are a product decision ("jump to page N") with a real price.

**Scenario C — Cache expiry at midnight.** All product keys written by a nightly job with identical 24h TTL expired together (avalanche); DB CPU pinned; site down 11 minutes. *Lesson*: TTL jitter, staggered warm-up, stale-while-revalidate, DB load-shedding on miss path.

**Scenario D — The missing FK index deadlock.** Parent-table deletes took broad locks because child FK column was unindexed; concurrent child inserts deadlocked intermittently under load only. *Lesson*: index every FK; consistent lock ordering; retry deadlocks in code.

**Scenario E — Read-your-writes support tickets.** Profile updates read from lagging replica showed old data; users re-submitted; duplicate writes. *Lesson*: post-write primary reads / LSN wait; idempotency keys on mutations.

**Scenario F — UUIDv4 clustered PK fragmentation.** Random PK inserts scattered across InnoDB pages; buffer pool churn, write latency tripled at 200M rows. *Lesson*: time-ordered ids (UUIDv7/auto-inc) for clustered keys; physical design is design.

---

## 14. Common Mistakes

1. Money in FLOAT; timestamps without timezone; `SELECT *` in production code paths.
2. Indexing by habit (every column) or not at all; no composite-order reasoning.
3. Read-modify-write in application code where atomic conditional UPDATE belongs.
4. Holding transactions across network calls/user think-time.
5. OFFSET pagination on large tables; COUNT(*) for every list page.
6. `NOT IN` with nullable subquery; `WHERE` filter silently converting LEFT JOIN to INNER.
7. No statement/lock timeouts; DDL without lock_timeout in production.
8. Treating replicas as backups; backups never restore-tested.
9. Cache with no invalidation story, identical TTLs, no cold-cache survival plan.
10. Unbounded embedded arrays in MongoDB; shard key chosen by entity name not access pattern.
11. Claiming exactly-once delivery as a Kafka setting; consumers not idempotent.
12. String-concatenated SQL anywhere, including "internal only" admin tools.
13. One giant backfill UPDATE; migration that renames in place under traffic.
14. Pool size = "as many connections as possible."
15. Denormalised copies with no owner, refresh mechanism, or reconciliation.

---

## 15. Timed Drills with Solutions

*Drill format: set a timer, write SQL/answers without notes, then check.*

### Drill 1 (10 min) — Second-highest salary per department, ties handled
```sql
WITH ranked AS (
  SELECT department_id, employee_id, salary_cents,
         DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary_cents DESC) AS r
  FROM employees
)
SELECT department_id, employee_id, salary_cents FROM ranked WHERE r = 2;
```
*Check*: DENSE_RANK so tied top salaries don't skip rank 2; state tie policy aloud.

### Drill 2 (10 min) — Customers whose order total grew month over month
```sql
WITH monthly AS (
  SELECT customer_id, date_trunc('month', created_at) AS month,
         SUM(total_cents) AS revenue
  FROM orders WHERE status = 'paid'
  GROUP BY customer_id, month
), with_prev AS (
  SELECT *, LAG(revenue) OVER (PARTITION BY customer_id ORDER BY month) AS prev
  FROM monthly
)
SELECT * FROM with_prev WHERE prev IS NOT NULL AND revenue > prev;
```
*Check*: missing months make LAG compare non-adjacent months — mention generating a month spine if gaps matter.

### Drill 3 (15 min) — Find duplicate emails, keep oldest account
```sql
WITH dupes AS (
  SELECT id, email,
         ROW_NUMBER() OVER (PARTITION BY lower(email) ORDER BY created_at, id) AS rn
  FROM users
)
SELECT * FROM dupes WHERE rn > 1;  -- review before any delete; then add UNIQUE index on lower(email)
```

### Drill 4 (15 min) — Design indexes for: `WHERE tenant_id=? AND status=? AND created_at>? ORDER BY created_at DESC LIMIT 50` selecting id,total
*Solution*: `(tenant_id, status, created_at DESC) INCLUDE (total_cents)` — equalities, then sort/range, covering. Justify each position; note leftmost prefix also serves tenant-only queries.

### Drill 5 (20 min) — Seat booking without oversell, three ways
*Solution*: (a) conditional UPDATE with `seats_left > 0`; (b) `SELECT ... FOR UPDATE` guard row; (c) Serializable + retry. Compare contention, fairness, failure modes. Add idempotency key for client retry.

### Drill 6 (20 min) — Explain a plan
Given a plan with `Seq Scan`, `Rows Removed by Filter: 4,900,000`, estimate rows=10 vs actual 50,000: name three causes (missing index, stale stats, correlated predicates) and your next three commands (`ANALYZE`, check `pg_stats`, create index concurrently / extended statistics).

---

## 16. Pre-Interview Checklist

- [ ] Can write window-function top-N, LAG growth, recursive CTE from memory
- [ ] Can order a composite index and defend each position (ESR)
- [ ] Can read EXPLAIN ANALYZE aloud: estimates vs actuals, node types, buffers, loops
- [ ] Can name 5 anomalies with examples and the level/mechanism preventing each
- [ ] Can explain MVCC + VACUUM + bloat + wraparound in 60 seconds
- [ ] Can design cache-aside with stampede/avalanche/penetration defences
- [ ] Can state CAP/PACELC precisely and map consistency per feature
- [ ] Can walk expand–contract migration and PITR with RPO/RTO
- [ ] Can model embed vs reference and write an aggregation pipeline
- [ ] Can explain Kafka partitions/offsets/groups/DLQ and idempotent consumers
- [ ] Have 2 honest examples from your own work; scenarios labelled as scenarios

## 17. 20 Night-Before Flashcards

1. **Leftmost prefix**: index (a,b,c) seeks a, a+b, a+b+c — not b alone.
2. **ESR**: Equality → Sort → Range for compound index order.
3. **Covering index**: INCLUDE payload → index-only scan (PG needs visibility map).
4. **Sargable**: predicate shape that can seek; no function/cast on column.
5. **Write skew**: disjoint writes, shared read, broken invariant → Serializable/guard row.
6. **MVCC**: versions + snapshot; readers don't block writers; VACUUM reclaims.
7. **Bloat cause**: dead tuples + blocked vacuum horizon (long txn/slot).
8. **Conditional UPDATE**: check inside the write kills read-modify-write races.
9. **SKIP LOCKED**: table-as-queue without worker contention.
10. **Keyset pagination**: WHERE (created_at,id) < cursor; no OFFSET drift/scan.
11. **NOT IN trap**: NULL in subquery → empty result; use NOT EXISTS.
12. **Stampede**: hot key expiry herd → single-flight / stale-while-revalidate.
13. **Avalanche**: mass simultaneous expiry → TTL jitter + warm-up.
14. **Penetration**: non-existent keys bypass cache → negative cache/Bloom.
15. **CAP**: partition forces consistency vs availability choice.
16. **PACELC**: else (normal times) latency vs consistency.
17. **Kafka order**: within partition only; key = ordering scope.
18. **At-least-once + idempotent consumer** = practical exactly-once effect.
19. **Expand–contract**: compatible schema → backfill → code → contract.
20. **PITR**: base backup + WAL replay to timestamp; RPO/RTO choose strategy; test restores.

## 18. Leveling Rubric

| Signal | Mid | Senior | Staff/Principal |
|---|---|---|---|
| Modelling | Normalised schema, constraints | Access-pattern modelling, owned denormalisation | Tenancy/region/evolution strategy, deletion & retention design |
| Query skill | Joins/aggregates correct | Window fns, CTEs, keyset pagination, N+1 elimination | Planner/statistics reasoning, workload-level optimisation |
| Concurrency | ACID definitions | Anomalies named, locking choice defended, retries | Write-skew-proof invariants, outbox/saga boundaries |
| Scale | "Add index/replica" | Lever order, pooling, cache failure modes | Shard-key destiny, hot partitions, costed trade-offs |
| Operations | Backups exist | EXPLAIN method, PITR, expand–contract | Failover drills, RPO/RTO, migration rehearsals, guardrails |
| Honesty | Claims tools used | Labels scenarios vs experience | States what the design refuses to guarantee, and why |

**Final line to carry into the room**: *"Data outlives code. I model invariants in the schema, choose consistency per feature, measure before optimising, and design every store for its failure modes — because the database is the one component that remembers every mistake."*
