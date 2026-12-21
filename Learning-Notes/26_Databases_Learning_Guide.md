# Databases: The Complete Zero-to-Hero Learning Course

## Course Overview

A database is where an application keeps its memory: users, orders, payments, posts — everything that must survive a restart and stay correct while many people use it at once. Analogy: think of a library. Tables are shelves organized by subject, rows are books, columns are the fields on each book's card, and an index is the catalogue that lets you find a book in seconds instead of walking every aisle. A database management system (PostgreSQL, MySQL, MongoDB, Redis) is the librarian: enforcing rules, handling many readers at once, and keeping the collection safe when the lights go out.

This guide takes you from zero — what a table is — to advanced topics engineers are interviewed on: modelling, SQL, indexing, transactions, isolation, replication, sharding, caching, and choosing between SQL and NoSQL. Examples use PostgreSQL-flavoured SQL, which transfers well to MySQL and SQLite. Run every example yourself; databases are learned by querying, not by reading.

## Learning Objectives

By the end you will be able to: design normalized schemas with keys and constraints; write confident SQL including joins, aggregation, and window functions; explain and use indexes, reading query plans; reason about transactions, ACID, and isolation levels; handle concurrency problems like lost updates; choose between relational, document, key-value, and cache stores; and describe replication, sharding, backups, and migration safety.

## 10-Week Study Timeline

| Week | Focus | Output |
|---|---|---|
| 1 | Tables, keys, basic SQL | Library schema + 20 queries |
| 2 | Joins, aggregation, subqueries | Sales report queries |
| 3 | Modelling and normalization | E-commerce schema design |
| 4 | Indexes and query plans | Before/after EXPLAIN study |
| 5 | Transactions and isolation | Concurrency experiments |
| 6 | NoSQL, caching, queues | Store-choice decision table |
| 7 | Replication, sharding, scaling | Scaling design sketch |
| 8 | Mini-projects | Three builds |
| 9 | Exercises with solutions | Scored answers |
| 10 | Checklist, interview prep | Self-assessment |

## Table of Contents

- Module 1: Absolute Beginner
- Module 2: Core Foundations
- Module 3: Intermediate Builder
- Module 4: Advanced Mastery
- Module 5: Three Mini-Projects
- Module 6: Ten Practice Exercises with Solutions
- Module 7: Common Beginner Mistakes & Mastery Checklist

# Module 1: Absolute Beginner

## 1.1 Tables, Rows, Columns

A relational database stores data in tables. Each table describes one kind of thing (users, orders). Each row is one instance (one user). Each column is one attribute (name, email, created_at) with a data type. Create your first table:

```sql
CREATE TABLE users (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email       TEXT NOT NULL UNIQUE,
  display_name TEXT NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

INSERT INTO users (email, display_name) VALUES
  ('asha@example.com', 'Asha'),
  ('rohit@example.com', 'Rohit');

SELECT id, email, display_name FROM users ORDER BY id;
```

Three ideas already: a **primary key** uniquely identifies each row; **NOT NULL** and **UNIQUE** are constraints — rules the librarian enforces so bad data cannot enter; defaults fill values automatically. Good schemas push rules into the database, because application code has bugs and multiple writers, but constraints never sleep.

## 1.2 The Four Basic Operations (CRUD)

```sql
-- Create
INSERT INTO users (email, display_name) VALUES ('meera@example.com', 'Meera');
-- Read
SELECT * FROM users WHERE email LIKE '%@example.com';
-- Update
UPDATE users SET display_name = 'Meera S.' WHERE email = 'meera@example.com';
-- Delete
DELETE FROM users WHERE email = 'meera@example.com';
```

Golden rule: always know your WHERE clause. `UPDATE users SET display_name = 'x'` without WHERE updates every row. Professionals run the SELECT version first, check the row count, then update inside a transaction.

## 1.3 Keys and Relationships

Data connects through foreign keys. An order belongs to a user:

```sql
CREATE TABLE orders (
  id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    BIGINT NOT NULL REFERENCES users(id),
  total_paise BIGINT NOT NULL CHECK (total_paise >= 0),
  status     TEXT NOT NULL DEFAULT 'placed',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

`REFERENCES users(id)` means an order cannot point at a non-existent user — referential integrity. Money is stored as integer paise/cents, never floating point, because 0.1 + 0.2 ≠ 0.3 in binary floating point and finance notices. One-to-many (user → orders), many-to-many (students ↔ courses, via a join table), and one-to-one (user → profile) cover nearly every relationship you will model.

## 1.4 Filtering, Sorting, Limiting

```sql
SELECT id, total_paise, created_at
FROM orders
WHERE status = 'placed' AND total_paise > 10000
ORDER BY created_at DESC
LIMIT 20;
```

WHERE filters rows, ORDER BY sorts, LIMIT caps output. For pagination prefer cursor style (`WHERE id > :last_seen ORDER BY id LIMIT 20`) over large OFFSET values, which force the database to scan and discard ever more rows.

# Module 2: Core Foundations

## 2.1 Joins: Combining Tables

```sql
SELECT u.display_name, o.id AS order_id, o.total_paise
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.status = 'placed';
```

INNER JOIN keeps only matches. LEFT JOIN keeps every left row, filling NULL where no match exists — essential for "users with zero orders" reports:

```sql
SELECT u.email, COUNT(o.id) AS order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.email
ORDER BY order_count DESC;
```

Note `COUNT(o.id)` counts non-NULL matches (zero for orderless users), while `COUNT(*)` would count the padded row as one. Small detail, classic interview trap.

## 2.2 Aggregation and Grouping

GROUP BY collapses rows into groups; aggregate functions (COUNT, SUM, AVG, MIN, MAX) summarize each group. HAVING filters groups after aggregation; WHERE filters rows before.

```sql
SELECT status, COUNT(*) AS orders, SUM(total_paise) AS revenue_paise
FROM orders
WHERE created_at >= now() - interval '30 days'
GROUP BY status
HAVING COUNT(*) > 10
ORDER BY revenue_paise DESC;
```

Analogy: WHERE decides which books enter the room; GROUP BY sorts them into piles; HAVING decides which piles are big enough to report.

## 2.3 Normalization in Plain Language

Normalization means each fact lives in exactly one place. If the user's email is copied into every order row, changing an email means hunting down thousands of copies — and missing one creates contradictory truth. First normal form: atomic values, no repeating groups. Second/third: every non-key column depends on the whole key and nothing else. Practical rule: if updating one fact requires updating many rows, split the table. Denormalize deliberately later for read performance, with eyes open about the update cost.

## 2.4 Indexes: The Catalogue

Without an index, finding orders for one user scans the whole table (sequential scan) — fine for 100 rows, painful for 100 million. An index (usually a B-tree) keeps keys sorted so lookups take logarithmic steps, like a dictionary's thumb tabs.

```sql
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
```

Composite index column order matters: equality columns first, then range/sort columns. Indexes speed reads but slow writes (each insert updates every index) and consume disk. Index what you query; measure with EXPLAIN ANALYZE; remove indexes nothing uses.

## 2.5 Transactions and ACID

A transaction groups statements into all-or-nothing. Transferring money:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 1;
UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;  -- or ROLLBACK to undo everything
```

ACID: **Atomicity** (all or nothing), **Consistency** (constraints hold), **Isolation** (concurrent transactions do not corrupt each other), **Durability** (committed data survives crashes, via write-ahead logging). Analogy: a bank transfer is one sealed envelope, not two loose notes that might arrive separately.

# Module 3: Intermediate Builder

## 3.1 Window Functions

Window functions compute across related rows without collapsing them — rankings, running totals, previous-row comparisons:

```sql
SELECT user_id, id, total_paise,
       ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn,
       SUM(total_paise) OVER (PARTITION BY user_id ORDER BY created_at) AS running_total
FROM orders;
```

Wrap in a subquery and filter `rn = 1` for "latest order per user" — a top interview pattern.

## 3.2 Query Plans and Performance Debugging

EXPLAIN shows the plan; EXPLAIN ANALYZE runs it with real timings. Look for: sequential scans on big tables where an index should serve, row estimates wildly wrong (stale statistics — ANALYZE), nested loops over large sets, and sorts spilling to disk. Performance method: measure, find the slowest query (pg_stat_statements), read its plan, fix one thing (index, rewrite, statistics), re-measure. Never guess-tune.

The N+1 problem: application code fetching a list, then one query per item. Fix with a join, eager loading, or a single `WHERE id IN (...)` batch. It is the most common real-world database performance bug.

## 3.3 Isolation Levels and Concurrency Bugs

Concurrent transactions can produce anomalies: dirty reads (seeing uncommitted data), non-repeatable reads (row changes between reads), phantom reads (new rows appear), lost updates (two writers overwrite each other). Isolation levels trade safety for concurrency: Read Committed (PostgreSQL default), Repeatable Read, Serializable. Practical tools: atomic updates (`SET stock = stock - 1 WHERE stock > 0`), optimistic locking with a version column, `SELECT ... FOR UPDATE` row locks, and unique constraints as the final guard against duplicates. Deadlocks happen when transactions lock rows in opposite orders; lock in consistent order and retry on deadlock errors.

## 3.4 Migrations Without Downtime

Schema changes in production follow expand-and-contract: add the new column (nullable), backfill in small batches, dual-write from the application, switch reads, then drop the old column. Create indexes concurrently where supported. Every migration must be reversible or have a stated rollback plan, tested on a production-sized copy. A migration that locks a hot table for ten minutes is an outage you scheduled yourself.

## 3.5 Connection Pooling and Application Discipline

Each database connection is expensive; applications use a pool (for example PgBouncer or framework pools) sized to the database, not to the number of app instances. Use parameterized queries always — string-built SQL is how injection happens. Set statement timeouts so one runaway query cannot starve everyone. Keep transactions short: never hold a transaction open across a network call or user think-time.

# Module 4: Advanced Mastery

## 4.1 SQL vs NoSQL: Choosing Honestly

Relational databases excel when data is structured, relationships matter, and correctness (transactions, constraints) is paramount: orders, payments, bookings. Document stores (MongoDB) fit flexible, aggregate-shaped data read as whole documents. Key-value stores (Redis, DynamoDB) fit simple access patterns at huge scale: sessions, caches, counters. Search engines fit full-text relevance. The senior answer is never a brand name; it is access patterns first: What queries? What consistency? What scale? What failure cost? Many real systems use PostgreSQL as the source of truth plus Redis for cache and a search index for discovery — each tool for its strength.

CAP in practice: during a network partition, choose consistency or availability per use case. Money and inventory lean consistent; feeds and likes lean available with eventual consistency. State the choice explicitly; pretending you can have everything is the only wrong answer.

## 4.2 Replication and High Availability

Replication copies data to standby servers. Reads can scale across replicas, but replica lag means a user may not immediately see their own write — handle read-your-writes by reading from the primary for critical paths. Failover promotes a replica when the primary dies; automate carefully and test it, because untested failover fails during the real incident. Backups are separate from replication: replication faithfully copies your accidental DELETE to every replica. Point-in-time recovery from backups plus write-ahead logs is what saves you. Test restores on a schedule; an untested backup is a hope.

## 4.3 Partitioning and Sharding

Partitioning splits one table into pieces (by date range, for example) inside one database — great for archiving and pruning. Sharding splits data across multiple databases by a shard key (user_id, tenant_id) when one machine cannot hold the write load or data volume. Shard-key choice is destiny: high cardinality, even distribution, aligned with dominant queries, avoiding cross-shard joins and hot shards (one celebrity tenant melting one node). Shard late: a well-indexed single PostgreSQL with read replicas carries most products surprisingly far, and sharding adds permanent operational complexity.

## 4.4 Caching Layers

Cache-aside pattern: read cache; on miss, read database and populate cache with a TTL. Invalidate on write. Hazards: stampede (many requests miss simultaneously — coalesce or lock), penetration (queries for non-existent keys — cache negatives briefly), avalanche (many keys expire together — jitter TTLs), and stale reads after updates (short TTLs or explicit invalidation). Redis also serves sessions, rate limiting, leaderboards, and queues. Rule: the database remains the source of truth; the cache is a performance layer that must be safe to lose.

## 4.5 Security and Data Protection

Least-privilege database users per service; no application connecting as superuser. Parameterized queries against injection. Encryption in transit (TLS) and at rest. Secrets in a manager, rotated. Audit logging for sensitive tables. Personal data: collect less, retain for a stated period, support deletion requests, and mask in logs and analytics. Backups encrypted and access-controlled — a backup leak is a database leak.

# Module 5: Three Mini-Projects

## Project 1: Library or Shop Schema (SQL only)

Design tables for books/members/loans or products/orders/items with keys, constraints, and seed data. Write 15 queries: joins, aggregation, latest-per-group with window functions, overdue report. Success: constraints reject bad data (negative prices, orphan loans) without application code.

## Project 2: URL Shortener Storage Layer

Tables for links and clicks; unique short codes with collision handling; click counting without hot-row contention (batch or counter table); index design for redirect lookups; EXPLAIN ANALYZE before and after indexing on 100k generated rows. Success: you can show the plan changing from sequential scan to index scan with timings.

## Project 3: Booking System With Concurrency Safety

Seats/slots with capacity, reservations that cannot overbook under concurrency. Implement with atomic updates or row locks, prove it with a small script firing parallel booking attempts, and add idempotency keys so retries do not double-book. Success: exactly capacity-many successes under parallel load, zero overbooking, clear error for the rest.

# Module 6: Ten Practice Exercises with Solutions

**Exercise 1.** Find users with no orders.
*Solution:* `SELECT u.* FROM users u LEFT JOIN orders o ON o.user_id = u.id WHERE o.id IS NULL;` Left join pads unmatched users with NULL; filter on that.

**Exercise 2.** Second-highest order total per user.
*Solution:* Window function: ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY total_paise DESC), filter rn = 2 in a subquery. Discuss ties: use RANK if equal totals should both count.

**Exercise 3.** Why is storing money as FLOAT wrong?
*Solution:* Binary floating point cannot represent many decimal fractions exactly; rounding errors accumulate. Use integer minor units or DECIMAL.

**Exercise 4.** A query filtering by (status, created_at) is slow. Index?
*Solution:* Composite index (status, created_at): equality column first, then range/sort column. Verify with EXPLAIN ANALYZE.

**Exercise 5.** Two users book the last seat simultaneously. Prevent overbooking.
*Solution:* Atomic conditional update (`SET seats_left = seats_left - 1 WHERE id = ? AND seats_left > 0`) and check affected rows; or SELECT FOR UPDATE inside a transaction. Unique constraints as backstop.

**Exercise 6.** Explain N+1 and two fixes.
*Solution:* One query for a list plus one per item. Fix with a join/eager loading, or batch-fetch related rows with a single IN query and map in code.

**Exercise 7.** When is OFFSET pagination harmful, and what replaces it?
*Solution:* Deep offsets scan and discard rows and shift under inserts. Cursor pagination (`WHERE id > last_seen ORDER BY id LIMIT n`) is stable and fast.

**Exercise 8.** Duplicate signups despite an application check. Root cause and fix?
*Solution:* Race between check and insert. Fix with a UNIQUE constraint on email and handle the constraint-violation error gracefully. The database is the final arbiter.

**Exercise 9.** Read replica shows stale profile after update. Why, and options?
*Solution:* Replication lag. Read from primary for read-your-writes paths, or accept eventual consistency where harmless, and say which you chose.

**Exercise 10.** Design storage for a chat app's messages.
*Solution:* Messages table with conversation_id, sender_id, body, created_at; composite index (conversation_id, created_at/id) for history; cursor pagination; consider partitioning by time at scale; presence/typing in Redis, not the relational store.

# Module 7: Common Beginner Mistakes & Mastery Checklist

## Top 12 Common Beginner Mistakes

1. UPDATE/DELETE without WHERE, discovered in production.
2. Money in floating point; dates as strings; booleans as text.
3. No constraints — trusting application code to keep data clean.
4. Indexing nothing, then indexing everything.
5. N+1 queries from ORM defaults.
6. String-built SQL inviting injection.
7. Long transactions held across network calls.
8. Check-then-insert races instead of unique constraints.
9. OFFSET pagination on huge live tables.
10. Treating replicas as backups.
11. Sharding before a single well-tuned database is exhausted.
12. Migrations that lock hot tables with no rollback plan.

## Self-Assessment Mastery Checklist

- [ ] I design schemas with keys, constraints, and correct types.
- [ ] I write joins, aggregation, and window functions confidently.
- [ ] I normalize, and denormalize only deliberately.
- [ ] I read EXPLAIN ANALYZE and fix plans with evidence.
- [ ] I explain ACID and choose isolation deliberately.
- [ ] I prevent lost updates and overbooking under concurrency.
- [ ] I run expand-and-contract migrations safely.
- [ ] I choose SQL/NoSQL/cache by access patterns.
- [ ] I explain replication lag, failover, and tested backups.
- [ ] I know when partitioning/sharding is justified.
- [ ] I cache with stampede/penetration/avalanche protection.
- [ ] I apply least privilege, parameterization, and encryption.

## What to Do Next

Build Project 1 this week in SQLite or PostgreSQL, running every query yourself. Then generate 100k rows and repeat the index experiments — plans change with scale, and seeing that change teaches more than any definition. Databases reward people who measure; become one.

## Appendix: Deep Dives, Interview Patterns & Reference

### How B-Tree Indexes Really Work

A B-tree is a balanced, sorted tree with wide nodes: each node holds many keys and pointers, so a table of a hundred million rows is only three or four levels deep. Finding a key means a few page reads, most cached in memory. Range queries walk the sorted leaf level, which is why indexes serve ORDER BY and BETWEEN so well. The costs: every insert, update of an indexed column, and delete must maintain each index, and random-order inserts (random UUID primary keys) scatter writes across the tree, hurting cache efficiency — one reason time-ordered IDs (identity columns, UUIDv7) are preferred for primary keys. Covering indexes include extra columns so a query can be answered from the index alone (index-only scan). Partial indexes index only relevant rows, such as `WHERE status = 'placed'`, staying small and fast.

### Query Optimization Workflow

First, find the right query: use slow-query logs or pg_stat_statements ranked by total time, not just slowest single run — a 20 ms query running a million times beats a 2 s query running twice. Second, reproduce with realistic data volume; plans on empty tables lie. Third, read EXPLAIN ANALYZE bottom-up, comparing estimated versus actual rows; big mismatches mean stale statistics or correlated columns. Fourth, change one thing — an index, a rewrite from OR to UNION, moving a function off the indexed column (`WHERE date(created_at) = ...` cannot use a plain index on created_at; use a range instead). Fifth, re-measure and keep the before/after numbers in your notes or pull request. This loop, narrated calmly, is exactly what senior database interviews test.

### Data Modelling Patterns Worth Knowing

**Audit columns:** created_at, updated_at, created_by on important tables; cheap now, priceless during incidents. **Soft delete:** deleted_at timestamp instead of DELETE, when recovery or audit matters — but remember every query must filter, and unique constraints need partial indexes. **Event/history table:** append-only record of state changes for orders, payments, approvals; current state is a projection. **JSONB columns:** flexible attributes inside a relational table, indexable with GIN — a pragmatic middle path, not an excuse to skip modelling core fields. **Multi-tenancy:** tenant_id on every table with composite indexes leading with tenant_id, plus row-level security where available; cross-tenant leakage is the catastrophic bug to design against from day one.

### Transactions: Practical Patterns

**Idempotency keys:** store a client-supplied key with a unique constraint alongside the result; retries return the stored result instead of re-executing — essential for payments and booking APIs. **Outbox pattern:** write the business change and an event row in one transaction; a relay publishes events afterwards, so you never commit data without its event or publish an event for rolled-back data. **Saga:** multi-service workflows as steps with compensating actions, accepting eventual consistency where a single transaction cannot span systems. **Optimistic locking:** version column checked on update; conflict means retry with fresh data — ideal for low-contention editing. **Pessimistic locking:** SELECT FOR UPDATE for high-contention short critical sections. Choosing among these by contention and failure cost is a staff-level signal.

### Scaling Ladder (Climb in Order)

1. Fix queries and indexes; remove N+1s.
2. Connection pooling and statement timeouts.
3. Cache hot reads (Redis) with safe invalidation.
4. Read replicas for read-heavy load; handle lag.
5. Partition huge tables by time or tenant.
6. Archive cold data out of hot tables.
7. Vertical scaling (bigger machine) — simple, finite.
8. Sharding — last, with full awareness of operational cost.

Most products live happily on steps 1–4 for years. Interviewers love candidates who climb in order and can say what each step costs, over candidates who jump straight to sharding.

### Interview Answer Shapes

For "design the data model for X": entities, relationships, keys, constraints, the three hottest queries, indexes for them, growth estimate, consistency needs. For "this query is slow": measure, plan, statistics, index/rewrite, re-measure. For "SQL or NoSQL": access patterns, consistency, scale, failure cost, then a choice with trade-offs. For "how do you avoid double-booking/double-charge": atomic conditional update or locks, unique constraints, idempotency keys, retries with backoff. Practise each shape aloud in under three minutes; structure is what separates memorized facts from engineering judgement.

### Glossary for Quick Revision

- **ACID:** atomicity, consistency, isolation, durability.
- **B-tree:** balanced sorted tree behind most indexes.
- **Constraint:** database-enforced rule (unique, check, foreign key).
- **Cursor pagination:** page by last-seen key instead of offset.
- **Deadlock:** transactions waiting on each other's locks; retry one.
- **EXPLAIN ANALYZE:** actual query plan with timings.
- **Idempotency:** repeating an operation has the same effect as once.
- **Isolation level:** how much concurrent transactions can see of each other.
- **N+1:** one list query plus one query per item.
- **Normalization:** each fact stored once.
- **Replica lag:** delay before a replica reflects primary writes.
- **Shard key:** column deciding which database holds a row.
- **WAL:** write-ahead log enabling durability and recovery.

Keep this glossary beside you while building the mini-projects. Every term here should become something you have personally observed — a plan you read, a deadlock you caused and fixed, a lag you measured — because observed knowledge survives interviews and incidents alike, while memorized definitions evaporate under the first follow-up question.

### Worked Example: From Slow Report to Fast Report

A dashboard query — revenue by status for the last 30 days — takes 40 seconds. Weak approach: add a cache and hope, or blame the database. Strong approach: reproduce with EXPLAIN ANALYZE. The plan shows a sequential scan over 80 million order rows, filtering on created_at, because no index supports the date range and the table statistics are stale. Step one: ANALYZE the table and re-check; estimates improve but the scan remains. Step two: create a composite index on (created_at, status) including total_paise, built concurrently to avoid locking writes. Step three: re-run; the plan flips to an index scan touching only the last 30 days, and the query drops to under a second. Step four: ask why the dashboard needs live aggregation at all — a nightly rollup table or a materialized view refreshed hourly would make it instant and remove load from the primary. Step five: add the query to a dashboard of top queries by total time so regressions are caught early. Notice the pattern: measure, read the plan, fix the access path, question the requirement, add a guardrail. That sequence, applied calmly, solves most real database performance problems and is exactly what interviewers probe when they ask how you would debug a slow system. Practise it on your mini-project data until reading a plan feels like reading a map you drew yourself.

### Choosing Types Deliberately

Types are constraints that prevent whole bug classes. Use TIMESTAMPTZ for moments in time and store UTC; DATE for calendar dates like birthdays; BIGINT for ids and money in minor units; TEXT with CHECK constraints or proper enums for status fields; BOOLEAN for true/false, never 'Y'/'N' strings; UUID only when distributed generation truly requires it, preferring time-ordered variants for index health. Avoid EAV (entity-attribute-value) designs that turn every query into self-joins; use JSONB for genuinely flexible attributes instead. Every type choice is a small promise about what data can exist — make promises the database can enforce.

### Backup, Restore & Disaster Drills

Decide your RPO (how much data loss is acceptable) and RTO (how long restore may take) before choosing tooling, because those two numbers determine backup frequency and architecture. Nightly snapshots give an RPO near a day; continuous WAL archiving gives minutes. Test restores quarterly into an isolated environment, timing the process and verifying row counts and application boot against the restored data. Document the runbook so a tired engineer at 3 a.m. can follow it without improvising. Most catastrophic data-loss stories are not exotic: a deleted table replicated everywhere, backups that silently failed for months, credentials that expired. Drills convert those stories into boring non-events, and boring is the highest compliment database operations can earn.

### Final Practice Loop

Each week, pick one query from your projects and run the full loop: explain it, predict the plan before looking, compare, and write down one sentence about what surprised you. Prediction is the key step — it converts passive reading into active judgement, the same skill interviews measure when they change a constraint mid-question. Within two months of this loop, index choices, join orders, and isolation trade-offs stop being trivia and become reflexes you can defend with evidence from your own experiments.

Pair the loop with one modelling exercise weekly: take a real product you use, sketch its tables on paper, name the three hottest queries, and design indexes for them. Then compare your sketch with what you would need for reporting, audit, and deletion requests. Modelling under those extra lenses — analytics, compliance, growth — is what separates a schema that works in a demo from one that survives years of product evolution without a rewrite.

Finally, teach one concept aloud each week — indexes, isolation, or replication — in five minutes with a concrete example and one failure story. Teaching exposes the gaps that silent reading hides, and it rehearses exactly the communication skill database interviews reward most.

Do this consistently for ten weeks and the checklist above becomes a description of your habits, not an aspiration you are chasing.

Measure, then decide, then verify.

Always.

Truly always.
