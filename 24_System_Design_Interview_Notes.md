# System Design Interview Bible (HLD + LLD) — Basic → Senior → Staff/Principal

> **File**: `Interview-Notes/24_System_Design_Interview_Notes.md`  
> **Target Roles**: SWE II (Mid-Level) · Senior SWE (L5/E5) · Staff / Principal Engineer (L6+/E6+)  
> **Goal**: One self-contained, textbook-level playbook covering fundamentals, back-of-envelope math, building blocks, 10 end-to-end HLD case studies, 3 LLD/OOD blueprints, verbatim answer scripts, follow-up trap chains, bar-raiser rubric, and rapid-fire flashcards.

---

## Target Role Expectations

| Dimension | SWE II (Mid-Level) | Senior SWE (L5/E5) | Staff / Principal (L6+/E6+) |
|---|---|---|---|
| **Scoping** | Asks basic clarifying questions | Drives functional + non-functional requirements & SLAs | Frames business trade-offs, cost vs latency, and phased rollout (v1 → v2) |
| **Architecture** | Draws a working happy-path diagram | Identifies bottlenecks, SPOFs, and scaling levers proactively | Compares 2+ viable architectures with explicit trade-off matrices |
| **Math & Data** | Estimates rough QPS/storage | Uses estimates to justify sharding, caching, and DB choice | Ties math directly to partition sizing, tail latency (p99), and cloud bill |
| **Deep Dives** | Explains 1 core component | Goes deep on 2–3 hard areas (locking, fanout, consistency) | Predicts emergent failure modes (retry storms, thundering herd, split-brain) |
| **Operations** | Rarely mentioned | Mentions monitoring, retries, DLQs, and basic DR | Designs observability (SLIs/SLOs), backpressure, multi-region failover, migrations |

---

## The 45-Minute System Design Interview Framework

```mermaid
flowchart LR
    A["0–5 min<br/>Requirements & Scope"] --> B["5–10 min<br/>Capacity Math"]
    B --> C["10–15 min<br/>APIs & Data Model"]
    C --> D["15–25 min<br/>High-Level Architecture"]
    D --> E["25–40 min<br/>Deep Dives & Bottlenecks"]
    E --> F["40–45 min<br/>Trade-offs, Failures & Wrap-up"]
```

1. **Minutes 0–5 — Clarify Requirements & Scope**
   - **Functional**: Core 3–5 user journeys only. Explicitly park out-of-scope items.
   - **Non-Functional**: DAU/MAU, read:write ratio, latency target (p50/p95/p99), availability (`99.9%` vs `99.99%`), consistency model (strong vs eventual), durability, security/compliance.
2. **Minutes 5–10 — Back-of-Envelope Estimates**
   - Convert DAU → average QPS → peak QPS (`2–5x` avg, `10x` for flash events).
   - Estimate storage over 3–5 years (including replication factor `3x`).
   - Estimate ingress/egress bandwidth and hot-set cache RAM (`20%` of daily active data — Pareto 80/20 rule).
3. **Minutes 10–15 — Core APIs & Data Model**
   - Define 3–5 clean REST/gRPC endpoints with pagination cursors and `Idempotency-Key` headers for mutating calls.
   - Pick database type(s) *justified by access patterns* (not habit). Sketch tables, PKs, shard keys, and secondary indexes.
4. **Minutes 15–25 — High-Level Architecture**
   - Draw the end-to-end flow: Client → DNS/CDN → LB/API Gateway → Stateless Services → Cache → DB / Object Store / Queue.
   - Trace the **write path** and the **read path** verbally.
5. **Minutes 25–40 — Deep Dives (Where Senior/Staff Offers Are Won)**
   - Ask the interviewer which 2 areas they want to drill into, or proactively pick the hardest bottlenecks (e.g., hot keys, celebrity fanout, seat locking, geo-indexing, sync conflicts).
   - Discuss concrete algorithms, concurrency control, data structures, and failure recovery.
6. **Minutes 40–45 — Reliability, Operability & Trade-offs**
   - Call out single points of failure (SPOFs), retry storms (exponential backoff + jitter), circuit breakers, rate limiting, DLQs, observability (RED/USE metrics, distributed tracing), and one-line summary of what you'd evolve next.

---

## Back-of-Envelope Numbers Cheat Sheet

### Powers of 2 & Data Sizes

| Power | Exact Value | Approx | Typical Artifact |
|---|---|---|---|
| $2^{10}$ | 1,024 | 1 KB | Short JSON payload / URL record |
| $2^{20}$ | 1,048,576 | 1 MB | Medium image / API batch |
| $2^{30}$ | 1,073,741,824 | 1 GB | Container image / small DB index |
| $2^{40}$ | ~1.1e12 | 1 TB | Single-node SSD shard |
| $2^{50}$ | ~1.1e15 | 1 PB | Global analytics / video archive |

### Jeff Dean / Modern Latency Numbers Every Engineer Should Know

| Operation | Latency | Relative Scale |
|---|---|---|
| L1 cache reference | ~1 ns | 1 sec |
| Main memory (RAM) reference | ~100 ns | ~1.5 min |
| Compress 1 KB with Snappy/LZ4 | ~3–10 µs | ~1 hour |
| Read 4 KB from NVMe SSD | ~50–150 µs | ~1 day |
| Round trip within same datacenter (AZ) | ~0.5 ms | ~5 days |
| Read 1 MB sequentially from NVMe SSD | ~1 ms | ~10 days |
| Cross-AZ round trip (same region) | ~1–2 ms | ~20 days |
| HDD seek | ~10 ms | ~4 months |
| Cross-region RTT (US-East ↔ US-West) | ~60–80 ms | ~2 years |
| Cross-continent RTT (US ↔ Europe/Asia) | ~100–250 ms | ~3–8 years |

### Quick Time & QPS Constants
- `1 day = 86,400 s` (use **`10^5 s`** for fast mental math).
- `1 month ≈ 2.6M s` (use `2.5 × 10^6 s`).
- `1 year ≈ 3.15 × 10^7 s` (use `3 × 10^7 s`).
- **Rule of thumb**: `1M req/day ≈ 12 QPS avg`, `~25–60 QPS peak`. `1B req/day ≈ 11,500 QPS avg`, `~30,000–50,000 QPS peak`.
- **Throughput ballpark (single commodity node)**:
  - Stateless REST/gRPC API: ~5k–20k RPS (CPU/JSON bound).
  - Redis / Memcached (in-memory): ~100k ops/sec, ~100–200 GB RAM.
  - PostgreSQL / MySQL primary: ~5k–15k simple writes/sec, ~20k–50k indexed reads/sec.
  - Kafka broker: ~100k–500k msgs/sec (sequential disk + zero-copy `sendfile`).

### Availability ("The Nines")

| SLA | Downtime / Year | Downtime / Month | Downtime / Day |
|---|---|---|---|
| **99%** (two nines) | 3.65 days | 7.3 hours | 14.4 min |
| **99.9%** (three nines) | 8.77 hours | 43.8 min | 1.44 min |
| **99.95%** | 4.38 hours | 21.9 min | 43.2 sec |
| **99.99%** (four nines) | 52.6 min | 4.38 min | 8.64 sec |
| **99.999%** (five nines) | 5.26 min | 26.3 sec | 0.86 sec |

---

## Table of Contents

1. [Core Building Blocks Deep Dive](#1-core-building-blocks-deep-dive)
   - [1.1 Edge & Traffic Routing (DNS, CDN, L4/L7 LB, Reverse Proxy, API Gateway)](#11-edge--traffic-routing)
   - [1.2 Consistent Hashing](#12-consistent-hashing)
   - [1.3 Caching Strategies, Eviction & Failure Modes](#13-caching-strategies-eviction--failure-modes)
   - [1.4 Database Taxonomy & Selection Matrix](#14-database-taxonomy--selection-matrix)
   - [1.5 Replication & Quorum Math](#15-replication--quorum-math)
   - [1.6 Sharding & Partitioning](#16-sharding--partitioning)
   - [1.7 CAP & PACELC Theorems](#17-cap--pacelc-theorems)
   - [1.8 Consensus Intuition (Raft & Paxos)](#18-consensus-intuition-raft--paxos)
   - [1.9 Distributed Locks, Leases & Fencing Tokens](#19-distributed-locks-leases--fencing-tokens)
   - [1.10 Unique ID Generation (Snowflake, UUIDv7)](#110-unique-id-generation)
   - [1.11 Probabilistic Data Structures (Bloom Filter, HLL, CMS)](#111-probabilistic-data-structures)
   - [1.12 Rate Limiting Algorithms](#112-rate-limiting-algorithms)
   - [1.13 Message Queues & Event Streaming (Kafka)](#113-message-queues--event-streaming-kafka)
2. [10 Complete Worked High-Level Design (HLD) Case Studies](#2-10-complete-worked-hld-case-studies)
   - [2.1 URL Shortener (`bit.ly`)](#21-url-shortener-bitly)
   - [2.2 Distributed Rate Limiter](#22-distributed-rate-limiter)
   - [2.3 Social Feed / News Feed (Twitter/X)](#23-social-feed--news-feed-twitterx)
   - [2.4 Real-Time Chat System (WhatsApp / Slack)](#24-real-time-chat-system-whatsapp--slack)
   - [2.5 Ride-Sharing Dispatch (Uber)](#25-ride-sharing-dispatch-uber)
   - [2.6 Ticket Booking System (Ticketmaster)](#26-ticket-booking-system-ticketmaster)
   - [2.7 Typeahead / Search Autocomplete](#27-typeahead--search-autocomplete)
   - [2.8 Distributed Web Crawler](#28-distributed-web-crawler)
   - [2.9 Cloud File Storage & Sync (Dropbox / Google Drive)](#29-cloud-file-storage--sync-dropbox--google-drive)
   - [2.10 Collaborative Document Editor (Google Docs)](#210-collaborative-document-editor-google-docs)
3. [Low-Level Design (LLD / OOD) Quick Blueprints](#3-low-level-design-lld--ood-quick-blueprints)
   - [3.1 Parking Lot](#31-parking-lot)
   - [3.2 Elevator System](#32-elevator-system)
   - [3.3 Splitwise (Expense Sharing)](#33-splitwise-expense-sharing)
4. [10 Verbatim "60-Second vs 3-Minute" Scripts](#4-10-verbatim-60-second-vs-3-minute-scripts)
5. [6 Follow-Up Trap Chains](#5-6-follow-up-trap-chains)
6. [Bar-Raiser Rubric (Mid / Senior / Staff)](#6-bar-raiser-rubric-mid--senior--staff)
7. [20 Night-Before Flashcards](#7-20-night-before-flashcards)

---

## 1. Core Building Blocks Deep Dive

### 1.1 Edge & Traffic Routing

| Component | Layer | Primary Responsibility | Interview Key Point |
|---|---|---|---|
| **DNS** | App (UDP/53) | Maps domain → IP via GeoDNS / latency-based routing | Short TTL (30–60s) enables fast failover, increases DNS lookup load; long TTL slows failover. |
| **CDN** | Edge (L7) | Caches static & cacheable dynamic content at PoPs near users | **Pull CDN** (on first miss, best for long-tail) vs **Push CDN** (pre-warmed, best for large releases). Use versioned asset hashes for instant invalidation. |
| **L4 Load Balancer** | Transport (TCP/UDP) | Routes packets by IP + Port without inspecting HTTP | Ultra-fast (DSR/NAT, e.g., AWS NLB, IPVS/Maglev). Good for WebSockets/gRPC streams. |
| **L7 Load Balancer** | Application (HTTP/gRPC) | Routes by URL path, headers, cookies, TLS termination | Smarter routing, canary splits, WAF, but higher CPU (e.g., AWS ALB, Envoy, Nginx). |
| **Reverse Proxy** | Application | Sits in front of origins; hides topology, caches, compresses | Often collapsed with L7 LB; terminates SSL/TLS, handles gzip/brotli, connection pooling. |
| **API Gateway** | Application | Cross-cutting edge: authn/z (JWT), rate limiting, schema validation, BFF aggregation | Avoid putting business logic here; watch out for it becoming a noisy bottleneck or deployment coupling point. |

**DNS + Anycast + L4 + L7 combo**: Global Anycast routes a client to the nearest PoP → L4 LB absorbs DDoS & terminates TCP/TLS cheaply across fleet → L7 Envoy fleet routes to microservices.

---

### 1.2 Consistent Hashing

Standard `hash(key) % N` fails catastrophically when a node joins or leaves: nearly **all** keys (`~ (N-1)/N`) remap, triggering massive cache misses or data migration.

**Consistent Hashing** maps both nodes and keys onto a circular ring $[0, 2^{32}-1]$. A key is assigned to the first node encountered walking clockwise.
- **When a node is added/removed**, only **`K / N`** keys remap on average (only the slice adjacent to the changed node).
- **Virtual Nodes (vnodes)**: With only 3 physical nodes, the ring can be wildly skewed. Each physical node is mapped to `V` virtual positions (e.g., `100–200` vnodes).
  - Benefits: Much tighter load balance (variance $\propto 1/\sqrt{V}$), heterogeneous capacity (bigger machine gets more vnodes), smoother rebalancing on failure.
- **Bounded-load / Hotspot mitigation**: If one key is viral (celebrity profile), consistent hashing alone still hits one node. Fix with **local in-process L1 cache**, **key salting** (`key#0..key#9`), or **read replicas**.

---

### 1.3 Caching Strategies, Eviction & Failure Modes

| Strategy | Read Flow | Write Flow | Pros | Cons |
|---|---|---|---|---|
| **Cache-Aside (Lazy)** | Check cache → miss → read DB → populate cache | Write DB → **delete** (invalidate) cache key | Only caches requested data; resilient to cache crash | First read slow; brief race condition on concurrent read+write |
| **Read-Through** | App asks cache; cache fetches DB on miss | Separate write path | Clean app code | Cache library/proxy owns DB schema awareness |
| **Write-Through** | Cache-aside or read-through | Write cache → synchronously write DB | Cache always warm & consistent with DB | Higher write latency; caches cold writes |
| **Write-Back (Behind)** | Read from cache | Write cache (dirty) → async batch flush to DB | Huge write throughput, coalesces updates | **Data loss risk** if cache node dies before flush |
| **Write-Around** | Read from DB, populate cache on miss | Write straight to DB, bypass cache | Prevents cache pollution from write-once logs | Read immediately after write misses |

**Why invalidate (delete) instead of update cache on write?**  
Deleting is safer against out-of-order concurrent writes: Thread A writes `v1`, Thread B writes `v2`, DB has `v2`, but Thread A's delayed cache `SET v1` overwrites `v2`! Even deletion has a tiny race (stale read fetches `v1` while write updates `v2` and deletes); mitigate with **TTL**, **delayed double delete**, or **CDC (Debezium → Kafka → cache invalidator)**.

**Eviction Policies**:
- **LRU** (Least Recently Used): Doubly-linked list + HashMap (`O(1)` get/put). Weak against one-time sequential scans.
- **LFU** (Least Frequently Used): Frequency buckets. Great for stable power-law access; poor when old popular items become stale (needs decay).
- **FIFO**: Queue; simplest, ignores recency/frequency.
- **TinyLFU / W-TinyLFU** (Caffeine) & **ARC**: Adaptive balance of recency + frequency; resists scan pollution.

**The 3 Classic Cache Failure Modes**:
1. **Cache Stampede (Thundering Herd)**: Hot key expires → 10,000 concurrent requests miss and hammer the DB.
   - *Fixes*: **Mutex/singleflight** (1 leader refills, others wait), **request coalescing**, **probabilistic early expiration** (XFetch), **staggered jittered TTL**.
2. **Cache Penetration**: Attackers query non-existent IDs (`id=-1`), bypassing cache every time.
   - *Fixes*: Cache **null/negative sentinel** with short TTL (30–60s), put a **Bloom Filter** in front of DB.
3. **Cache Avalanche**: Entire cache cluster dies or thousands of keys expire at the exact same second.
   - *Fixes*: Add random **jitter** to TTL (`base + rand(0, 15%)`), Redis Cluster + replicas, circuit breaker + load shedding in front of DB.

---

### 1.4 Database Taxonomy & Selection Matrix

| Category | Examples | Data Model | Strengths | Weaknesses | Best Fit |
|---|---|---|---|---|---|
| **Relational (OLTP)** | PostgreSQL, MySQL | Tables, rows, B+Tree | ACID, joins, secondary indexes, mature ecosystem | Harder to shard horizontally | Payments, orders, bookings, user profiles |
| **NewSQL** | Spanner, CockroachDB, TiDB | Distributed SQL | Global ACID, auto-sharding, Raft/Paxos | Higher write latency (consensus RTT) | Global ledgers, multi-region inventory |
| **Key-Value** | Redis, DynamoDB, RocksDB | `key → blob` | Sub-ms latency, trivial horizontal scaling | No joins, limited querying | Sessions, carts, rate limiters, hot metadata |
| **Wide-Column (LSM)** | Cassandra, ScyllaDB, Bigtable | Partition + sort key | Massive write throughput, tunable consistency | Must model tables per query; poor ad-hoc | IoT, chat messages, time-ordered feeds |
| **Document** | MongoDB, Firestore | JSON/BSON docs | Flexible schema, embedded sub-docs | Weak cross-doc joins, doc size limits | Product catalogs, CMS, user prefs |
| **Graph** | Neo4j, Amazon Neptune | Nodes + edges | Fast multi-hop traversals | Hard to shard across machines | Fraud rings, social graphs, recommendations |
| **Time-Series** | ClickHouse, InfluxDB, Timescale | `(metric, ts, tags)` | Huge compression, fast rollups & range scans | Not for random row updates | Metrics, observability, stock ticks |
| **Search / Inverted** | Elasticsearch, OpenSearch | Token → posting list | Full-text, fuzzy, geo, faceted aggregations | Eventual consistency, heavy RAM/merge cost | Product search, log search, autocomplete |
| **Vector DB** | pgvector, Pinecone, Milvus | High-dim embeddings | Approximate Nearest Neighbor (HNSW/IVF) | Recall vs latency/memory trade-off | RAG, semantic search, image similarity |

**Storage Engines — B+Tree vs LSM-Tree**:
- **B+Tree** (Postgres/MySQL InnoDB): Update-in-place on fixed pages (4–16 KB). Fast predictable **reads** (`O(log N)`), slower random writes (write amplification + WAL).
- **LSM-Tree** (Cassandra/RocksDB): Append-only to RAM **MemTable** + WAL → flush sorted immutable **SSTables** → background compaction. Blazing **writes** (sequential I/O), reads check MemTable + Bloom Filters + multiple SSTables (read amplification).

---

### 1.5 Replication & Quorum Math

| Topology | How Writes Work | Pros | Cons |
|---|---|---|---|
| **Single-Leader** | All writes → leader; replicates to followers | Simple, no write conflicts | Leader is write bottleneck & failover risk |
| **Multi-Leader** | Multiple regions accept writes; async sync between them | Low local write latency, tolerates DC outage | **Write conflicts** (need LWW, CRDTs, or app merge) |
| **Leaderless (Dynamo)** | Client writes to $W$ of $N$ nodes, reads from $R$ of $N$ | High availability, no single failover step | Complex read repair, anti-entropy Merkle trees, sloppy quorum |

- **Sync vs Async**:
  - *Synchronous*: Zero data loss, higher write latency, blocks if follower hangs (typically **semi-sync**: 1 sync + rest async).
  - *Asynchronous*: Fast writes, **replication lag** risk (stale reads, data loss on leader crash).
  - *Mitigating lag*: **Read-your-own-writes** (route author to leader for X seconds), **monotonic reads** (sticky user → replica), **consistent prefix reads** (causal ordering).
- **Quorum Formula**: With $N$ replicas, write quorum $W$, read quorum $R$:
  $$W + R > N$$
  Guarantees at least **1 overlapping node** between every write set and read set. Common setup: $N=3, W=2, R=2$ (tolerates 1 dead node with strong-ish overlap).
  - **Subtle caveat**: $W + R > N$ alone does *not* guarantee linearizability if concurrent writes happen, nodes lose state, or **sloppy quorums / hinted handoff** are enabled (requires vector clocks/LWW timestamps + read repair).

---

### 1.6 Sharding & Partitioning

1. **Range-Based** (e.g., `user_id` 1–10M → Shard 1): Great for range queries; vulnerable to **write hotspots** on monotonically increasing keys (timestamps, sequential IDs).
2. **Hash-Based** (`hash(key) % N`): Uniform write distribution; kills range scans and hurts resharding unless paired with consistent hashing.
3. **Directory-Based** (lookup table `tenant_id → shard_id`): Maximum flexibility (can isolate VIP tenants); directory becomes a SPOF/bottleneck unless cached heavily.

**Key Sharding Pain Points**:
- **Cross-shard joins**: Avoid by denormalizing, co-locating related entities with the same shard key (e.g., `user_id`), or doing scatter-gather in the app layer.
- **Hot shards / celebrity keys**: Compound key (`celebrity_id + rand(0..k)`), split reads across replicas, cache hot keys.
- **Resharding**: Double-write + backfill + dual-read verification + atomic switchover (or use consistent hashing / virtual shards: start with `1024` logical shards on `8` physical DBs and migrate whole logical shards).

---

### 1.7 CAP & PACELC Theorems

- **CAP**: In the presence of a network **P**artition, a distributed store must choose between **C**onsistency (linearizability — return error/block minority side) and **A**vailability (every non-failing node responds, possibly stale).
  - *Myth buster*: Networks *always* partition eventually, so "CA" does not exist in distributed systems. The choice is **CP** vs **AP** during partitions.
- **PACELC** (more useful in Senior/Staff interviews):
  - **If P** (partition): choose **A** or **C**.
  - **E**lse (normal operation): choose **L**atency or **C**onsistency.

| System | Classification | Rationale |
|---|---|---|
| **Google Spanner / CockroachDB** | **PC/EC** | Refuses stale reads; pays consensus RTT even without partitions |
| **etcd / ZooKeeper** | **PC/EC** | Strong metadata consistency via Raft/Zab |
| **DynamoDB (default) / Cassandra** | **PA/EL** | Low-latency eventual reads, available during partitions (tunable to PC/EC per request) |
| **MongoDB (default majority write)** | **PC/EC** or **PA/EC** | Strongly consistent on primary; tunable read concern |

---

### 1.8 Consensus Intuition (Raft & Paxos)

Consensus lets $N$ nodes (usually odd: `3` or `5`, tolerating `f = (N-1)/2` failures) agree on a single ordered log of commands.

- **Raft** (understandable Paxos equivalent — used by etcd, CockroachDB, TiKV, KRaft):
  1. **Leader Election**: Nodes start as *Followers*. If election timeout (`150–300 ms` randomized) fires without a heartbeat, node becomes *Candidate*, increments **term**, votes for self, asks peers. Majority wins → *Leader*.
  2. **Log Replication**: Client sends command → Leader appends to local log → sends `AppendEntries` RPC to followers → once **majority** acks, entry is **committed** and applied to state machine → responds to client.
  3. **Safety**: Election restriction ensures only a candidate with an *at-least-as-up-to-date* log can win; split votes resolve via randomized timeouts.
- **Paxos** (Multi-Paxos): Two phases — **Prepare/Promise** (proposer claims a ballot number `n`, learns highest accepted value) and **Accept/Accepted** (majority accepts value). Multi-Paxos optimizes steady state by keeping a stable leader so phase 1 is skipped per command.
- **Split-brain prevention**: Because a quorum requires `⌊N/2⌋ + 1` nodes, at most **one** network partition can ever hold a majority.

---

### 1.9 Distributed Locks, Leases & Fencing Tokens

Never assume a distributed lock is safe without handling **GC pauses / network stalls**!

```
Client 1 acquires lock (token=33) → long GC pause → lease expires
Client 2 acquires lock (token=34) → writes data with token=34
Client 1 wakes up → tries to write stale data with token=33
Storage rejects token=33 because 33 < 34 (last seen fencing token)
```

- **Redis `SET key val NX PX 30000`**: Simple and fast, but *unsafe for strict correctness* (async replication can lose the lock on failover). Use **Redlock** with caution (Martin Kleppmann critique: still lacks monotonic fencing tokens without storage cooperation). Fine for **efficiency** (prevent duplicate cron work).
- **ZooKeeper / etcd**: Uses **consensus + leases + ephemeral sequential nodes** + monotonically increasing `zxid`/`revision` as a **fencing token**. Best for **correctness** (leader election, split-brain guards).
- **Database Optimistic Locking**: `UPDATE seats SET owner=?, version=version+1 WHERE id=? AND version=?` — zero lock manager needed when contention is low-to-medium.

---

### 1.10 Unique ID Generation

| Method | Size | Sortable by Time? | Coordination Needed? | Caveat |
|---|---|---|---|---|
| **DB `AUTO_INCREMENT`** | 64-bit | Yes | Single DB / offset step | SPOF, reveals business volume, hard to migrate |
| **Ticket Server (Flickr)** | 64-bit | Yes | 2+ DBs with odd/even step | Operational overhead |
| **UUIDv4** | 128-bit | **No** (random) | None | Causes severe **B+Tree page fragmentation** on PK inserts |
| **UUIDv7** (RFC 9562) | 128-bit | **Yes** (48-bit ms ts + random) | None | Double size of 64-bit int, great modern default |
| **Snowflake** (Twitter) | 64-bit | **Yes** (k-sorted) | Worker ID assignment | **Clock skew** (NTP backward jump → wait or reject) |

**Twitter Snowflake 64-bit Layout**:
```text
| 1 bit |     41 bits      | 10 bits  |   12 bits   |
|  0    | ms since epoch   | workerID |  sequence   |
```
- `41 bits` ≈ **69 years** of timestamps.
- `10 bits` = `1,024` machines (or `5` datacenter + `5` worker).
- `12 bits` = `4,096` IDs **per millisecond per machine** (`~4M IDs/sec/node`).

---

### 1.11 Probabilistic Data Structures

| Structure | Question Answered | Error Profile | Space | Use Case |
|---|---|---|---|---|
| **Bloom Filter** | "Is `x` possibly in set?" | **No false negatives**; tunable false positives | ~10 bits/item for 1% FP | Web crawler dedup, RocksDB SSTable skip, cache penetration guard |
| **Counting Bloom** | Same + **deletions** | Same | ~4x Bloom | Dynamic blacklist / session filters |
| **HyperLogLog (HLL)** | "How many **unique** items?" | ~0.81% std error | **~12 KB** for billions of items | Unique daily visitors, ad reach |
| **Count-Min Sketch (CMS)** | "Approx frequency of `x`?" | Never underestimates; small overcount | Sub-linear (`d × w` counters) | Heavy hitters / trending hashtags / DDoS detection |

**Bloom Filter tip**: Cannot delete elements from a standard Bloom filter (clearing a bit breaks overlapping items). Use **Counting Bloom** or **Cuckoo Filter** if deletes are required.

---

### 1.12 Rate Limiting Algorithms

| Algorithm | How It Works | Burst Handling | Memory | Pros / Cons |
|---|---|---|---|---|
| **Token Bucket** | Bucket holds `B` tokens, refills at `r/s`; request consumes 1 | Allows controlled bursts up to `B` | `O(1)` / user | Industry standard (AWS, Stripe) |
| **Leaky Bucket** | Queue drains at constant rate `r/s`; overflow dropped | Smooths bursts completely | `O(queue)` | Great for downstream protection; stale requests wait |
| **Fixed Window Counter** | Counter per `[t, t+W)` window | **2x spike** at window boundary | `O(1)` / user | Simple, inaccurate at edges |
| **Sliding Window Log** | Stores sorted timestamps of recent requests | Exact | `O(requests)` | Exact but memory-heavy at high RPS |
| **Sliding Window Counter** | Weighted sum of prev + current fixed window | Very smooth (~99.9% accurate) | `O(1)` / user | Best accuracy-to-memory trade-off |

Formula for **Sliding Window Counter** (e.g., `60s` window, `20s` into current window → `66.7%` overlap with previous):
$$\text{est} = \text{prevCount} \times \left(1 - \frac{\text{elapsed}}{W}\right) + \text{currCount}$$

---

### 1.13 Message Queues & Event Streaming (Kafka)

- **Traditional Queue (SQS / RabbitMQ)**: Smart broker, dumb consumer. Message deleted once ACKed. Point-to-point work queues; supports per-message delay/visibility timeouts.
- **Event Log (Kafka / Pulsar / Kinesis)**: Append-only, immutable distributed commit log. Messages **persist** for retention period (7d+). Multiple independent **consumer groups** replay from any offset.

```mermaid
flowchart LR
    P["Producers<br/>(hash by key)"] --> T["Topic: orders"]
    subgraph T["Topic: orders (3 Partitions)"]
        P0["Partition 0: offset 0..N"]
        P1["Partition 1: offset 0..M"]
        P2["Partition 2: offset 0..K"]
    end
    P0 --> C1["Consumer A (Group 1)"]
    P1 --> C2["Consumer B (Group 1)"]
    P2 --> C2
    P0 --> A1["Analytics Consumer (Group 2)"]
    P1 --> A1
    P2 --> A1
```

- **Ordering guarantee**: Strictly ordered **within a single partition**, NOT across partitions. Always partition by entity key (e.g., `user_id`, `order_id`).
- **Consumer Group parallelism**: Max active consumers in a group = **number of partitions**. Adding extra consumers leaves them idle!
- **Delivery Semantics**:
  - *At-most-once*: Commit offset before processing (fast, can lose messages).
  - *At-least-once* (default): Process then commit offset (requires **idempotent consumers** using `event_id` dedup table).
  - *Exactly-once*: Transactional producer + idempotent writes (or outbox + idempotent sink).
- **Transactional Outbox Pattern**: Avoid dual-write bug (DB commit succeeds, Kafka publish fails). Write domain row + `outbox` row inside **one ACID DB transaction**; relay worker (or Debezium CDC) publishes to Kafka and marks sent.
- **Poison Pills / DLQ**: After `N` retries with exponential backoff, route bad message to a **Dead Letter Queue (DLQ)** so it doesn't block partition progress, and alert on DLQ depth.

---
## 2. 10 Complete Worked High-Level Design (HLD) Case Studies

### 2.1 URL Shortener (`bit.ly`)

**Requirements**
- *Functional*: Shorten long URL → 7-char alias (optional custom alias & expiration TTL); redirect alias → original URL; basic click analytics.
- *Non-Functional*: Read-heavy (`100:1`), redirect latency `< 50 ms p99`, high availability (`99.99%`), short URLs unguessable & durable for 5+ years.

**Back-of-Envelope Math**
- Writes: `100M` new URLs/month ≈ **`~40 writes/sec`** avg (`~200/s` peak).
- Reads: `100:1` → `10B` redirects/month ≈ **`~4,000 reads/sec`** avg (`~20,000/s` peak).
- Storage (5 yrs): `100M × 12 × 5 = 6B` URLs × `~500 bytes` ≈ **`3 TB`** (easily fits in one sharded cluster).
- Cache (80/20 rule): 20% of daily redirects (`~66M` hot URLs) × `500 B` ≈ **`33 GB` RAM** (fits comfortably in Redis!).
- Short code space: Base62 (`[0-9a-zA-Z]`) with length `7` → $62^7 \approx \mathbf{3.52 \text{ trillion}}$ unique codes (97+ years at 100M/mo).

```mermaid
flowchart LR
    C["Client"] --> CDN["CDN / Edge Cache"]
    CDN --> LB["L7 Load Balancer"]
    LB --> API["URL Service (Stateless)"]
    API --> KGS["Key / ID Generator<br/>(Counter Ranges / KGS)"]
    API --> R["Redis Cache<br/>(short_code -> long_url)"]
    API --> DB["DB (Postgres / DynamoDB)<br/>sharded by short_code"]
    API -.->|async| K["Kafka: click_events"]
    K --> AN["Analytics Worker<br/>(ClickHouse)"]
```

**Core APIs**
- `POST /v1/urls` `{ long_url, custom_alias?, expires_at? }` → `201 { short_url, code, expires_at }`
- `GET /{short_code}` → **`301` vs `302` redirect**:
  - `301 Moved Permanently`: Browser caches permanently → lowest server load, **breaks click analytics**!
  - `302 Found` (or `307`): Browser hits server every time → **accurate analytics** & instant takedowns/destination edits. *(Use `302` if analytics are required.)*

**Database Schema**
```sql
CREATE TABLE urls (
  short_code   VARCHAR(10) PRIMARY KEY,  -- Shard key
  long_url     TEXT NOT NULL,
  user_id      BIGINT,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at   TIMESTAMPTZ
);
-- Note: Avoid indexing long_url unless deduplicating per user (hash index on SHA256(long_url)).
```

**Deep Dive — Collision-Free Short Code Generation**
- *Approach A (Hash + Base62 truncate)*: `MD5/SHA256(long_url)` → take first 43 bits → Base62. Risk: collisions require retry loop with salt.
- *Approach B (Pre-allocated ID Range + Base62)* ✅: Each API pod leases a range of `100,000` integers from ZooKeeper/etcd/DB counter (e.g., Pod 1 gets `1..100k`, Pod 2 gets `100k..200k`), increments locally in RAM, encodes to Base62. **Zero collision, zero network hop per write.**
- *Security tip*: Apply a **Feistel cipher / bit-permutation** before Base62 encoding so sequential IDs look random and prevent competitors from scraping volume.

**Bottlenecks & Failure Modes**
- **Hot viral link**: Multi-tier caching (CDN edge + local in-process LRU + Redis Cluster) prevents DB read spikes.
- **Malicious / phishing URLs**: Async safety scan (Google Safe Browsing API) + rate limit `POST /v1/urls`.
- **Cache penetration (404 bots)**: Bloom filter or negative cache (`code -> NOT_FOUND`, TTL 60s).
- **Expired URLs**: Check `expires_at` on read; lazy delete + background TTL sweeper.

---

### 2.2 Distributed Rate Limiter

**Requirements**
- *Functional*: Enforce per-user, per-IP, per-API-key, and per-route limits (e.g., `100 req/min`); return `429 Too Many Requests` with `Retry-After`, `X-RateLimit-Limit`, `X-RateLimit-Remaining`.
- *Non-Functional*: Overhead **`< 2–5 ms p99`**, high availability (fail-open vs fail-closed configurable), scales to `1M+ RPS` globally.

```mermaid
flowchart LR
    C["Client"] --> GW["API Gateway / Envoy<br/>(Local L1 Cache + Token Bucket)"]
    GW <-->|Lua atomic eval| R["Redis Cluster<br/>(Sharded by rate key)"]
    RS["Rules Service<br/>(DB + Pub/Sub)"] -.->|push config updates| GW
    GW --> S["Backend Microservices"]
    GW -.->|429 metrics| OBS["Observability / Alerts"]
```

**Scale Math**
- `1M RPS` across `200` gateway nodes → `5k RPS/node`.
- Key size `~64 B` (`rl:user_123:/orders:1m`), `10M` active keys → **`~640 MB` RAM** (tiny!). Throughput is the bottleneck, not memory.

**Algorithm & Atomicity (Redis Lua Script)**
- Avoid race condition of separate `GET` → compute → `SET`. Run **Sliding Window Counter** or **Token Bucket** inside a single atomic **Redis Lua script**:
  ```lua
  -- KEYS[1] = bucket_key, ARGV[1] = capacity, ARGV[2] = refill_per_sec, ARGV[3] = now_ms
  local data = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
  local tokens = tonumber(data[1]) or tonumber(ARGV[1])
  local ts = tonumber(data[2]) or tonumber(ARGV[3])
  local elapsed = math.max(0, tonumber(ARGV[3]) - ts) / 1000.0
  tokens = math.min(tonumber(ARGV[1]), tokens + elapsed * tonumber(ARGV[2]))
  if tokens < 1 then
    redis.call('HMSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[3])
    redis.call('PEXPIRE', KEYS[1], 60000)
    return 0
  end
  redis.call('HMSET', KEYS[1], 'tokens', tokens - 1, 'ts', ARGV[3])
  redis.call('PEXPIRE', KEYS[1], 60000)
  return 1
  ```

**Deep Dive — Hard Trade-Offs**
- **Fail-Open vs Fail-Closed**: If Redis goes down, *API login/auth* might **fail-closed** (security critical); *normal read endpoints* **fail-open** (availability critical) with a conservative local fallback limit.
- **Hot key / Cross-DC sync**: Calling Redis on *every* request at 1M RPS hurts latency. Use **batch token leasing** (gateway fetches a batch of `50` tokens at once) or **local L1 counters** flushed asynchronously to Redis every `100–500 ms` (trades strict accuracy for `< 0.1 ms` overhead).
- **Multi-region**: Prefer **sticky routing** (user always hits nearest region) with regional quotas; avoid synchronous global Redis locks across continents.

**Response Headers**
- `HTTP/1.1 429 Too Many Requests`
- `X-RateLimit-Limit: 100`, `X-RateLimit-Remaining: 0`, `X-RateLimit-Reset: 1735000060`, `Retry-After: 12`.

---

### 2.3 Social Feed / News Feed (Twitter/X)

**Requirements**
- *Functional*: Create post (text/media), follow/unfollow, view **Home Timeline** (reverse chronological / ranked), like/reply.
- *Non-Functional*: `300M DAU`, read-heavy (`~100:1`), timeline load **`< 200 ms p99`**, eventual consistency OK (post visible in `< 2–5 s`).

**Back-of-Envelope Math**
- Tweets written: `300M × 0.5/day = 150M/day` ≈ **`1,700 writes/sec`** avg (`~10k/s` peak).
- Timeline reads: `300M × 20/day = 6B/day` ≈ **`60k reads/sec`** avg (`~300k/s` peak).
- Fanout write amplification (avg 200 followers): `1,700 × 200 = 340k` timeline inserts/sec! (And for a celebrity with `50M` followers: **50M inserts from 1 tweet**!)
- Timeline cache RAM: Keep last `800` tweet IDs (`8 B` each = `6.4 KB`) per active user → `300M × 6.4 KB` ≈ **`~1.9 TB` Redis RAM** across ~20–30 Redis shards.

```mermaid
flowchart TB
    U["Client"] --> LB["L7 LB / API Gateway"]
    LB --> PS["Post Service"]
    LB --> TS["Timeline Service"]
    PS --> TDB["Tweets DB<br/>(Cassandra / DynamoDB)"]
    PS --> K["Kafka: post_created"]
    K --> FW["Fanout Workers"]
    FW --> SG["Social Graph Cache"]
    FW -->|normal users: push| TC["Timeline Cache (Redis Lists)<br/>user_id -> [tweet_ids]"]
    TS --> TC
    TS -->|celebrities: pull & merge| CT["Celebrity Tweet Cache"]
    TS --> HC["Tweet/User Hydration Cache"]
```

**Core APIs**
- `POST /v1/posts` `{ content, media_ids[] }` (with `Idempotency-Key`)
- `GET /v1/timeline/home?cursor={tweet_id}&limit=20` → cursor-based pagination (never `OFFSET`, which breaks on new inserts!)
- `POST /v1/users/{id}/follow`

**Deep Dive — Hybrid Fanout (The Celebrity Problem)**

| Approach | Mechanism | Pros | Cons |
|---|---|---|---|
| **Fanout-on-Write (Push)** | On post, append `tweet_id` to every follower's Redis timeline list | Super fast reads (`O(1)` lookup) | Catastrophic write amplification for celebrities (`50M` followers) & wastes RAM on inactive users |
| **Fanout-on-Read (Pull)** | On timeline read, fetch followees & k-way merge latest tweets | Zero write amplification | Slow reads (`O(followees)` DB hits per request) |
| **Hybrid (Twitter/Meta)** ✅ | **Push** for normal users (`< 100k` followers); **Pull** for celebrities (`>= 100k` followers), merged at read time | Best of both worlds: fast reads + bounded writes | Slightly more complex merge & dedup logic in Timeline Service |

- **Optimization**: Only push to **active** followers (logged in within last 7–14 days). Inactive users fall back to DB pull when they return.
- **Unfollow / Mute / Delete**: Store **deleted tweet IDs** or filter during **hydration** step (don't scan 50M Redis lists on delete).

**Failure Modes**
- **Fanout worker lag**: Partition Kafka by `author_id`; autoscale consumers; degrade gracefully to DB pull on cache miss.
- **Hot celebrity tweet read**: Replicate celebrity tweet object across multiple Redis shards + L1 in-memory cache on API pods.
- **Thundering herd on breaking news**: Singleflight coalescing + CDN/short-TTL edge cache for public trending tweets.

---

### 2.4 Real-Time Chat System (WhatsApp / Slack)

**Requirements**
- *Functional*: 1:1 & group chat (up to 500 members), persistent history, **online/last-seen presence**, **sent / delivered / read receipts**, multi-device & offline sync.
- *Non-Functional*: `500M DAU`, message delivery **`< 200 ms p99`**, strict **per-conversation ordering**, at-least-once delivery with client dedup.

**Back-of-Envelope Math**
- Messages/day: `500M × 40 = 20B msgs/day` ≈ **`230k writes/sec`** avg (`~1M/s` peak).
- Concurrent WebSocket connections: `50M` online simultaneously. At `~100k–250k` idle WS conns per tuned Linux server → **`~200–500` stateful Chat Gateway servers**.
- Storage (5 yrs): `20B × 100 B = 2 TB/day` → **`3.6 PB`** (excluding media, which lives in S3 + CDN).

```mermaid
flowchart LR
    A["User A (Mobile/Web)"] <-->|WebSocket| GW1["Chat Gateway 1<br/>(Stateful)"]
    B["User B"] <-->|WebSocket| GW2["Chat Gateway 2<br/>(Stateful)"]
    GW1 <--> CS["Chat Service"]
    CS --> SD["Session Directory<br/>(Redis: user_id -> gw_id)"]
    CS --> MSG["Message Store<br/>(Cassandra/ScyllaDB)"]
    CS --> SYNC["Sync / Inbox Queue"]
    CS -.->|offline user| PUSH["Push Service (APNs/FCM)"]
    GW1 -.->|heartbeat 30s| PR["Presence Service (Redis TTL)"]
```

**Data Model (Cassandra / ScyllaDB — LSM Write-Heavy)**
```sql
CREATE TABLE messages (
  conversation_id  UUID,
  message_id       BIGINT,   -- Time-sortable Snowflake ID (clustering key DESC)
  sender_id        BIGINT,
  client_msg_id    UUID,     -- Idempotency / dedup key
  body             TEXT,
  media_url        TEXT,
  PRIMARY KEY ((conversation_id), message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);
```

**Deep Dive — 4 Classic Chat Problems**
1. **Stateful WebSocket Routing**: A **Session Directory** (Redis) maps `user_id:device_id → gateway_host`. When A sends to B, Chat Service persists the message, looks up B's gateway, and forwards via internal gRPC stream. If B is offline → trigger APNs/FCM push.
2. **Ordering & Idempotency**: Never trust client clocks. Server assigns a **Snowflake ID** (or per-conversation sequence counter for strict gap-free ordering). Client attaches `client_msg_id` (UUID) so retries never create duplicate bubbles.
3. **Receipts (Sent / Delivered / Read)**:
   - *1 tick (Sent)*: Server persisted to DB and ACKed User A.
   - *2 grey ticks (Delivered)*: User B's device received & ACKed gateway.
   - *2 blue ticks (Read)*: Client sends a **watermark** `last_read_msg_id` (don't send 100 individual ACKs for 100 messages!).
4. **Presence Heartbeat Fanout**: Clients send heartbeat every `30 s` → Redis key `presence:{user_id}` with `TTL = 45 s`. Avoid broadcasting status changes to all 500 friends on every flap; **only push to currently open chat peers** and lazily pull for contact lists (debounce disconnects by 10–15s).
5. **Group Chat Fanout**: Small groups (`< 500`): fanout to each member's active device / inbox table (WhatsApp style). Huge Slack/Discord channels (`100k+`): pull from shared `channel_id` log + push only to online subscribers on that gateway.

**Failure Modes**
- **Gateway crash** (`200k` dropped sockets): Clients reconnect with **exponential backoff + jitter** to avoid a **reconnection storm**, and immediately call `GET /sync?after_msg_id=X` to catch up on missed messages.

---

### 2.5 Ride-Sharing Dispatch (Uber)

**Requirements**
- *Functional*: Drivers stream live GPS every `3–5 s`; riders request rides; match nearest available driver; compute ETA & surge pricing.
- *Non-Functional*: `1M` active drivers, low matching latency (`< 5 s`), **no double-assignment** of a single driver, high availability.

**Back-of-Envelope Math**
- Location updates: `1M drivers / 4 s =` **`250,000 writes/sec`**! *(Too high for naive RDBMS disk writes with spatial R-Tree updates!)*
- Memory footprint: `1M drivers × 100 B` ≈ **`100 MB` RAM** — entire active global driver fleet fits in RAM on a single machine (sharded for HA & CPU!).

```mermaid
flowchart LR
    D["Driver App<br/>(GPS every 4s)"] --> GW["WS / Ingestion LB"]
    GW --> LOC["Location Service<br/>(Geo Index: H3/S2/Geohash in RAM)"]
    R["Rider App"] --> API["Ride / Trip Service"]
    API --> MATCH["Dispatch / Matching Service"]
    MATCH --> LOC
    MATCH --> ETA["ETA / Routing Engine<br/>(GraphHopper/OSRM + Traffic)"]
    MATCH --> LOCK["Redis Lease / DB State<br/>(driver status: FREE -> OFFERED)"]
    API --> TDB["Trips DB (Postgres/Spanner)"]
```

**Deep Dive — Spatial Indexing Comparison**

| Index | How It Works | Pros | Best Fit |
|---|---|---|---|
| **Geohash** | Interleaves lat/lon bits → Base32 string prefix (`9q8yy`) | Trivial prefix query (`Redis GEO` / sorted set) | Quick lookups; watch edge-boundary bugs (always query **cell + 8 neighbors**) |
| **QuadTree** | Recursively splits map into 4 quadrants when dense (`> K` drivers) | Adapts automatically to Manhattan vs desert | Read-heavy static POIs; frequent driver moves require tree rebalancing |
| **Google S2 / Uber H3** ✅ | S2: Hilbert curve on sphere; **H3**: uniform **hexagons** | No pole distortion, H3 neighbors are equidistant | **Production Uber choice** (surge pricing + k-ring neighbor search) |

**Matching & Concurrency Flow (Preventing Double Dispatch)**
1. Rider requests pickup at `(lat, lon)` → Dispatch queries H3 `k-ring` (`k=1..3`) around cell for drivers with `status = FREE`.
2. Rank top 5 candidates by **road-network ETA** (not straight-line Haversine distance! A river or highway divider ruins straight-line distance).
3. Atomically lock candidate driver (`UPDATE driver_state SET status='OFFERED', trip_id=? WHERE driver_id=? AND status='FREE'`, or Redis lease with `15 s` TTL).
4. Push offer to Driver → if Driver declines or `15 s` expires, release lock back to `FREE` and try next candidate (or expand radius).
5. **City-based sharding**: Shard spatial index by `city_id` / region cell so cross-shard matching almost never happens.

**Failure Modes**
- **Location DB lag**: Keep ephemeral live GPS in **in-memory Redis/geo-grid** (no durable fsync per ping); only flush breadcrumb trails asynchronously to Kafka → S3/ClickHouse for trip replay & billing.
- **City hot-spot (New Year's Eve / concert)**: Dynamic H3 resolution zoom-in, surge multiplier calculation per hex cell, read-only degradation for map pins if matching CPU spikes.

---
### 2.6 Ticket Booking System (Ticketmaster)

**Requirements**
- *Functional*: Browse events & real-time seat map; **temporarily reserve** seats for `10 min` while paying; complete payment atomically; **zero double-booking**.
- *Non-Functional*: Survive massive **flash sales** (e.g., `500k` users rushing `20k` seats in 1 second), strong consistency on seat state, idempotent payments.

**Scale Math**
- Normal browsing: `10k RPS`. Flash-sale spike: `100k–500k RPS` on **one event row / venue**.
- Total seat rows per stadium event: `20,000–100,000` rows (tiny data, **extreme contention**!).

```mermaid
flowchart TB
    U["Users (500k flash crowd)"] --> CDN["CDN (Static venue map)"]
    U --> VQ["Virtual Waiting Room<br/>(Queue / Admission Control)"]
    VQ -->|rate-limited tokens| LB["L7 LB / API Gateway"]
    LB --> BS["Booking Service"]
    LB --> ES["Event / Search Service (ES)"]
    BS --> R["Redis Seat Hold Cache<br/>(SET NX PX 600s)"]
    BS --> DB["Relational DB (Postgres / Spanner)<br/>ACID Seat State + Optimistic Lock"]
    BS --> PAY["Payment Service (Stripe)<br/>Idempotency-Key"]
    BS -.->|eventual seat map push| WS["SSE / WebSocket Broadcast"]
```

**Data Model (Postgres / Spanner)**
```sql
CREATE TABLE event_seats (
  event_id    BIGINT NOT NULL,
  seat_id     VARCHAR(16) NOT NULL,
  status      ENUM('AVAILABLE', 'HELD', 'BOOKED') NOT NULL DEFAULT 'AVAILABLE',
  hold_owner  BIGINT,
  hold_until  TIMESTAMPTZ,
  version     INT NOT NULL DEFAULT 0,
  PRIMARY KEY (event_id, seat_id)
);

CREATE TABLE bookings (
  booking_id       BIGINT PRIMARY KEY,
  idempotency_key  UUID UNIQUE NOT NULL,
  user_id          BIGINT NOT NULL,
  event_id         BIGINT NOT NULL,
  status           ENUM('PENDING', 'CONFIRMED', 'EXPIRED', 'FAILED'),
  total_cents      INT NOT NULL
);
```

**Deep Dive — Surviving Flash-Sale Concurrency**
1. **Virtual Waiting Room (Admission Control)**: Instead of letting 500k users slam Postgres simultaneously, route flash-sale traffic into a FIFO queue (Redis sorted set / Kafka token dispenser) that admits e.g. `2,000 users/sec` with a signed short-lived admission JWT.
2. **Double-Layer Seat Locking (No Double-Booking Guarantee)**:
   - *Fast gate*: Redis `SET hold:{event}:{seat} {user} NX PX 600000` (rejects losers immediately in `< 1 ms` without touching DB).
   - *Source of truth*: Single ACID DB transaction with conditional update:
     ```sql
     UPDATE event_seats
     SET status='HELD', hold_owner=:user, hold_until=NOW()+INTERVAL '10 min', version=version+1
     WHERE event_id=:ev AND seat_id IN (:seats)
       AND (status='AVAILABLE' OR (status='HELD' AND hold_until < NOW()));
     -- Assert affected_rows == len(seats), else ROLLBACK!
     ```
   - *Deadlock prevention*: Always sort `seat_id`s lexicographically before locking!
3. **Hold Expiration & Late Payment Race**:
   - **Never rely solely on a cron sweeper** to free expired seats — the `WHERE` clause treats `hold_until < NOW()` as available immediately!
   - **Late payment edge case**: User clicks Pay at `9:59`, Stripe succeeds at `10:02` after another user grabbed the seat → check row inside DB tx; if seat was reassigned, immediately trigger **automated Stripe refund** + apologize (avoid overselling at all costs).
4. **Real-Time Seat Map Updates**: Don't let 50k users poll `GET /seats` every second! Cache the seat map snapshot in Redis (updated every `1–2 s`) or push delta diffs over **SSE/WebSocket**.

**Failure Modes**
- **Payment gateway timeout**: Never hold a DB lock open during the external Stripe HTTP call! Move seat to `HELD` in tx 1 → call Stripe with `Idempotency-Key` → transition to `BOOKED` in tx 2.
- **Bot scalping**: CAPTCHA/device attestation + per-account/card limits + rate limiting on hold endpoint.

---

### 2.7 Typeahead / Search Autocomplete

**Requirements**
- *Functional*: Given prefix (up to 50 chars), return top-`K` (`K = 5–10`) most popular query suggestions as user types.
- *Non-Functional*: **End-to-end latency `< 100 ms`** (server budget `< 30–40 ms`), `100k+ QPS`, near-real-time updates for breaking trends (minutes/hours OK).

**Back-of-Envelope Math**
- `5B` searches/day × avg `4` keystrokes per query = `20B` typeahead req/day ≈ **`230k QPS` avg (`~1M QPS` peak)**.
- Unique prefixes stored (`100M` queries × avg `15 B` prefix overhead) ≈ **tens of GB** — fits comfortably **in memory** across a small Trie cluster!

```mermaid
flowchart LR
    C["Client<br/>(debounce 150ms + local cache)"] --> CDN["CDN / Edge Cache"]
    CDN --> LB["L7 LB"]
    LB --> QS["Query Service (Stateless)"]
    QS --> TRIE["Trie Cluster<br/>(In-Memory, Sharded by prefix)"]
    U["Raw Search Logs"] --> K["Kafka"]
    K --> AGG["Stream Aggregator<br/>(Flink / Spark 15m windows)"]
    AGG --> TB["Trie Builder<br/>(Offline + Delta Snapshot)"]
    TB -->|blue/green swap| TRIE
```

**Deep Dive — Trie Data Structure & Optimizations**
- **Naive Trie** walks every subtree node to find top-`K` at query time → too slow (`O(subtree)`).
- **Optimized Trie** ✅: Precompute and cache the **`top-K` list (e.g., `K=10`) at EVERY node** during offline/periodic build!
  - Lookup becomes **`O(len(prefix))`** (instant pointer hops, zero sorting at read time).
  - Cap prefix length indexed in Trie to `20–50` chars.
- **Sharding the Trie** (if it exceeds 1 machine's RAM):
  - *Range/Prefix sharding*: Shard 1 handles `a–e`, Shard 2 `f–l`... Risk: hot letter (`s`, `c`, `a`) skew!
  - *Adaptive prefix-range partitioning*: Use a **Shard Router** map (`"a".."am" -> Shard 1`, `"an".."az" -> Shard 2`) computed from query traffic histogram so every shard gets equal QPS & RAM.
- **Write/Update Path (Never mutate live read Trie under lock!)**:
  - Log search queries to Kafka → aggregate counts over sliding window (e.g., exponential decay so recent trends outrank 2019 hits) → build immutable **new Trie snapshot** → push to object store → Trie servers swap pointer **atomically** (blue/green reload).
  - *Fast lane for breaking news*: Small separate hot-trend override map merged at query time.
- **Client-side savings**: **Debounce** typing by `100–200 ms`, cache prefix results in browser memory, send `Cache-Control: max-age=3600` headers so CDN absorbs top prefixes (`"w"`, `"we"`, `"wea"`).
- **Safety**: Filter profanity/PII/unsafe queries offline *before* building the Trie snapshot.

---

### 2.8 Distributed Web Crawler

**Requirements**
- *Functional*: Starting from seed URLs, fetch HTML pages, extract links, store content for downstream indexing.
- *Non-Functional*: **Scalability** (billions of pages), **Politeness** (respect `robots.txt` + per-domain rate limit), **Robustness** (spider traps, dead sites), **Deduplication** (URL + content).

**Back-of-Envelope Math**
- Target: `1B` pages/month ≈ **`400 pages/sec`** avg (`~2,000 pages/sec` peak).
- Avg HTML page size (compressed): `~50 KB` → `1B × 50 KB =` **`50 TB/month`** (`600 TB/year`) in object storage (S3).

```mermaid
flowchart TB
    SEED["Seed URLs"] --> UF["URL Frontier<br/>(Priority + Politeness Queues)"]
    UF --> FW["Fetcher Workers<br/>(DNS Cache + robots.txt)"]
    FW --> WEB["The Web"]
    FW --> CS["Content Store (S3)"]
    FW --> PARSE["HTML Parser & Extractor"]
    PARSE --> CDEDUP["Content Dedup<br/>(SimHash / SHA256)"]
    CDEDUP --> NORM["URL Normalizer & Filter"]
    NORM --> UDEDUP["URL Dedup<br/>(Bloom Filter + Seen DB)"]
    UDEDUP --> UF
```

**Deep Dive — Core Crawler Subsystems**
1. **URL Frontier (The Heart of the Crawler)** — two-layer queue:
   - *Front queues (Priority)*: Prioritized by PageRank / freshness / traffic (`P1..P5`).
   - *Back queues (Politeness)*: **One FIFO queue per domain/host** (`cnn.com`, `wikipedia.org`). A **min-heap** tracks `next_allowed_fetch_time` per host so a worker NEVER hits the same domain twice concurrently or faster than its crawl delay.
2. **Politeness & DNS**:
   - Parse and cache `robots.txt` per domain (TTL 24h).
   - **Custom local DNS resolver cache** — standard OS DNS calls block fetcher threads (`10–100 ms` per page) and hammer upstream DNS servers.
3. **Two-Level Deduplication**:
   - *URL Seen*: Fast **Bloom Filter** in RAM (~1.2 GB for 1B URLs at 1% FP) backed by RocksDB/key-value store for false-positive verification. Normalize URLs first (lowercase host, strip `#fragments`, sort query params, drop `utm_*`).
   - *Content Seen*: Many URLs serve identical pages (mirrors, pagination). Use **SHA-256** for exact dupes and **SimHash / MinHash** (Hamming distance $\le 3$) for near-duplicates.
4. **Spider Traps & Safety**:
   - Infinite calendar/session URLs (`?date=2099-01-01`). Defend with **max URL length**, **max path depth**, **max pages per domain**, and **content-similarity detection**.
   - Use **consistent hashing by domain** across crawler workers so politeness state and DNS cache stay local to one shard.
   - Support **checkpointing** of URL frontier so worker crashes lose minimal progress.

---

### 2.9 Cloud File Storage & Sync (Dropbox / Google Drive)

**Requirements**
- *Functional*: Upload/download files (up to tens of GB), **multi-device real-time sync**, **delta/incremental sync** (edit 1 KB of a 1 GB file → upload only changed chunk), version history, offline editing + conflict resolution.
- *Non-Functional*: Strong durability (`99.999999999%` via S3), fast sync notification (`< 2 s`), bandwidth-efficient.

```mermaid
flowchart LR
    C["Desktop/Mobile Client<br/>(Watcher + Chunker + SQLite)"] <-->|metadata API| LB["L7 LB"]
    C <-->|direct presigned PUT/GET| S3["Object Storage (S3)<br/>Content-Addressed Chunks"]
    LB --> MS["Metadata Service"]
    MS --> MDB["Metadata DB (Postgres)<br/>files, versions, chunk_list"]
    MS --> K["Kafka: file_changes"]
    K --> NOTIF["Notification Service<br/>(Long-Poll / WebSocket)"]
    NOTIF -.->|"pull delta cursor"| C2["Other Devices"]
```

**Deep Dive — Chunking, Deduplication & Delta Sync**
1. **Block/Chunk Splitting (Client-Side)**:
   - *Fixed-size chunks (e.g., 4 MB)*: Simple, but inserting 1 byte at start shifts every subsequent chunk hash!
   - **Content-Defined Chunking (CDC — Rabin fingerprint / FastCDC)** ✅: Splits file at boundaries determined by a rolling hash. Inserting bytes only changes **1–2 chunks**!
   - Each chunk is compressed, encrypted, and hashed (`SHA-256`) → stored **content-addressed** in S3 (`chunks/{sha256}`).
   - **Instant global deduplication**: Before uploading a chunk, client sends chunk hashes to Metadata Service. If hash already exists in DB (and user has access/ownership proof to avoid cross-tenant oracle leaks), **skip upload entirely!**
2. **Direct-to-S3 Uploads**: Never proxy gigabyte file bytes through API servers. Metadata Service returns **presigned S3 URLs**; client uploads chunks in parallel with resumable retry.
3. **Sync Protocol**:
   - Metadata DB stores `file_id`, `parent_folder_id`, `version`, `revision_cursor`, and ordered `chunk_hashes[]`.
   - When Device A commits a new version (`CAS: WHERE version = prev_version`), Metadata Service increments a per-user/namespace **`revision_cursor`** and pushes a lightweight wake-up signal over **Long-Poll / WebSocket** to Device B.
   - Device B calls `GET /sync/delta?cursor={last_cursor}` → learns which files changed → downloads **only the missing chunk hashes**.
4. **Offline Conflict Handling**:
   - If Device A and B both edit `doc.docx` offline from `v3`: first writer commits `v4`; second writer's `CAS` fails → server saves **conflict copy** (`doc (B's conflicted copy).docx`) so **zero user data is ever silently lost**.

**Failure Modes**
- **Orphaned chunks** (upload succeeded, metadata commit failed): Async garbage-collection sweeper marks unreferenced chunks older than 24h for deletion (reference counting / mark-and-sweep).
- **Large team folder fanout**: Throttle notification bursts; batch delta events within `200 ms` window.

---

### 2.10 Collaborative Document Editor (Google Docs)

**Requirements**
- *Functional*: Multiple users edit the same rich-text doc **concurrently in real time**, see remote cursors/selections, offline editing + reconnect merge, version history.
- *Non-Functional*: Keystroke broadcast **`< 100 ms`**, **eventual convergence** (all replicas end with the exact same document state), preserves user intent.

```mermaid
flowchart LR
    U1["User A (Browser)<br/>Local Doc + Pending Ops"] <-->|WebSocket| LB["L7 LB<br/>(Sticky by doc_id)"]
    U2["User B (Browser)"] <-->|WebSocket| LB
    LB --> CS["Collab Session Server<br/>(Stateful per doc_id in RAM)"]
    CS --> REDIS["Redis / Etcd<br/>(doc_id -> owner_server)"]
    CS -.->|append op log| OPLOG["Op Log (Kafka / DB)"]
    OPLOG --> SNAP["Snapshot Worker<br/>(compact every 500 ops -> S3)"]
```

**Deep Dive — OT vs CRDT (The Core Interview Question)**

| Dimension | Operational Transformation (OT) | CRDT (e.g., Yjs, Automerge, RGA) |
|---|---|---|
| **How it works** | Transforms concurrent op indices against server-ordered history | Every char gets a **globally unique, immutable fractional/causal ID** (`(Lamport, client_id)`); merges are commutative, associative, idempotent |
| **Central server needed?** | **Yes** — requires a single authoritative sequencer to break ties | **No** — mathematically converges P2P or multi-region without central transform order |
| **Memory / metadata** | Tiny (ops discarded after compaction) | Higher (tombstones for deleted chars + causal IDs), mitigated by run-length encoding (Yjs) |
| **Complexity** | Hard to prove correct for rich text/trees; mature in **Google Docs** | Elegant math, easier offline/P2P; great in **Figma, Linear, Notion-style** |

**Concrete OT Conflict Example**
Initial doc: `"ABC"`
- User A (at version 0) types **`X`** at index `0` → `ins(0, 'X')` → sees `"XABC"`
- User B (at version 0) deletes index `1` (`'B'`) → `del(1)` → sees `"AC"`
- Server accepts **User A first** → doc becomes `"XABC"` (version 1).
- Server receives User B's `del(1)` (based on old version 0) → **transforms** `del(1)` against `ins(0, 'X')` → index shifts right to **`del(2)`** → deletes `'B'` → doc becomes **`"XAC"`** (version 2)! Both A and B converge to `"XAC"`.

**Architecture & Persistence**
1. **Sticky Session Routing**: Route all editors of `doc_id = D` to the **same Collab Server** (via consistent hash / Redis lease + fencing token) so ordering happens in RAM at sub-ms latency.
2. **Append-only Op Log + Periodic Snapshots**: Every accepted op is persisted to an append-only log (Postgres/Dynamo/Kafka). Every `~500` ops (or `5 min`), write a compacted **Document Snapshot** to S3 so loading a doc never replays 1M ops from day 1.
3. **Ephemeral Presence/Cursors**: Broadcast cursor positions & selections over the same WebSocket **without persisting** them to the op log (throttle to `5–10 Hz`).
4. **Limits & Permissions**: Cap max simultaneous *active editors* per doc (e.g., `100`; switch excess to read-only viewers served via edge/fanout). Check ACLs on WebSocket handshake and invalidate session on revoke.

**Failure Modes**
- **Collab server crash**: Lease expires → new server loads latest Snapshot + replays tail Op Log since snapshot → clients reconnect with backoff and resend any un-ACKed local ops using `(client_id, local_seq)` idempotency.

---
## 3. Low-Level Design (LLD / OOD) Quick Blueprints

### 3.1 Parking Lot

**Core Requirements**: Multiple floors, vehicle types (`MOTORCYCLE`, `CAR`, `TRUCK`), spot types (`COMPACT`, `LARGE`, `EV`), multiple entry/exit gates, dynamic pricing strategy, thread-safe spot allocation.

**Design Patterns & SOLID**: **Strategy** (pricing & spot-finding), **Factory** (vehicle/ticket creation), **Singleton** (ParkingLot coordinator), **DIP** (gates depend on `ParkingStrategy` interface, not concrete loops).

```mermaid
classDiagram
    class ParkingLot {
        -List~Floor~ floors
        -SpotAllocationStrategy allocator
        -PricingStrategy pricing
        +parkVehicle(v: Vehicle) Ticket
        +exit(ticket: Ticket) Receipt
    }
    class Floor {
        -int floorNo
        -Map~SpotType, List~Spot~~ spots
        +findAvailable(t: SpotType) Spot
    }
    class Spot {
        -String id
        -SpotType type
        -boolean occupied
        +assign(v: Vehicle)
        +release()
    }
    class Ticket {
        -String id
        -Vehicle vehicle
        -Spot spot
        -Instant entryTime
    }
    class PricingStrategy {
        <<interface>>
        +calculate(t: Ticket, exit: Instant) Money
    }
    class SpotAllocationStrategy {
        <<interface>>
        +allocate(floors: List~Floor~, v: Vehicle) Spot
    }
    ParkingLot "1" *-- "*" Floor
    Floor "1" *-- "*" Spot
    ParkingLot --> PricingStrategy
    ParkingLot --> SpotAllocationStrategy
    Ticket --> Spot
```

```typescript
interface PricingStrategy {
  calculate(ticket: Ticket, exitTime: number): number;
}

class HourlyPricing implements PricingStrategy {
  private readonly rates: Record<SpotType, number> = {
    COMPACT: 20,
    LARGE: 40,
    EV: 50,
  };
  calculate(ticket: Ticket, exitTime: number): number {
    const hours = Math.max(1, Math.ceil((exitTime - ticket.entryTime) / 3_600_000));
    return hours * this.rates[ticket.spot.type];
  }
}

class ParkingLot {
  private readonly mutex = new AsyncMutex(); // Prevents 2 entry gates grabbing same spot
  constructor(
    private readonly floors: Floor[],
    private readonly allocator: SpotAllocationStrategy,
    private readonly pricing: PricingStrategy
  ) {}

  async parkVehicle(vehicle: Vehicle): Promise<Ticket> {
    return this.mutex.runExclusive(() => {
      const spot = this.allocator.allocate(this.floors, vehicle);
      if (!spot) throw new Error(`No available spot for ${vehicle.type}`);
      spot.assign(vehicle);
      return new Ticket(crypto.randomUUID(), vehicle, spot, Date.now());
    });
  }

  async unparkVehicle(ticket: Ticket): Promise<{ amount: number; ticketId: string }> {
    const amount = this.pricing.calculate(ticket, Date.now());
    // Charge payment before releasing spot in real system (idempotent)
    await this.mutex.runExclusive(() => ticket.spot.release());
    return { amount, ticketId: ticket.id };
  }
}
```
> **Staff LLD tip**: For multi-gate concurrency, instead of one global lot mutex, lock **per-floor** or use a **per-spot compare-and-swap** (`if (!spot.occupied)`) backed by a DB unique constraint / optimistic version.

---

### 3.2 Elevator System

**Core Requirements**: `N` elevators serving `F` floors, hall call buttons (`UP`/`DOWN`), cabin destination buttons, overload/emergency state, optimal dispatching.

**Design Patterns**: **State** (`IDLE`, `MOVING_UP`, `MOVING_DOWN`, `MAINTENANCE`), **Strategy** (`LOOK`/`SCAN` scheduling), **Observer** (floor displays subscribe to elevator position updates).

```mermaid
classDiagram
    class ElevatorController {
        -List~Elevator~ elevators
        -DispatchStrategy dispatcher
        +requestHallCall(floor: int, dir: Direction)
        +step()
    }
    class Elevator {
        -int id
        -int currentFloor
        -Direction direction
        -ElevatorState state
        -TreeSet~int~ upStops
        -TreeSet~int~ downStops
        +addStop(floor: int)
        +move()
    }
    class DispatchStrategy {
        <<interface>>
        +selectElevator(elevators: List~Elevator~, floor: int, dir: Direction) Elevator
    }
    class LookDispatchStrategy {
        +selectElevator(...)
    }
    ElevatorController "1" *-- "*" Elevator
    ElevatorController --> DispatchStrategy
    DispatchStrategy <|.. LookDispatchStrategy
```

```typescript
// LOOK Algorithm: Service all stops in current direction until none remain, then reverse.
// Uses two ordered sets: upStops (ascending) and downStops (descending).
class Elevator {
  currentFloor = 0;
  direction: 'UP' | 'DOWN' | 'IDLE' = 'IDLE';
  private upStops = new Set<number>();
  private downStops = new Set<number>();

  addStop(floor: number): void {
    if (floor === this.currentFloor) return;
    if (floor > this.currentFloor) this.upStops.add(floor);
    else this.downStops.add(floor);
    if (this.direction === 'IDLE') {
      this.direction = floor > this.currentFloor ? 'UP' : 'DOWN';
    }
  }

  step(): void {
    if (this.direction === 'UP') {
      const next = Math.min(...[...this.upStops].filter(f => f >= this.currentFloor), Infinity);
      if (next === Infinity) {
        this.direction = this.downStops.size > 0 ? 'DOWN' : 'IDLE';
        return;
      }
      this.currentFloor < next ? this.currentFloor++ : this.upStops.delete(this.currentFloor);
    } else if (this.direction === 'DOWN') {
      const next = Math.max(...[...this.downStops].filter(f => f <= this.currentFloor), -Infinity);
      if (next === -Infinity) {
        this.direction = this.upStops.size > 0 ? 'UP' : 'IDLE';
        return;
      }
      this.currentFloor > next ? this.currentFloor-- : this.downStops.delete(this.currentFloor);
    }
  }
}
```
> **Scoring Heuristic (`LookDispatchStrategy`)**: Prefer (1) an elevator moving **toward** the requested floor in the **same direction**, (2) an **IDLE** elevator with minimum distance, (3) lowest load/fewest pending stops (avoids starvation).

---

### 3.3 Splitwise (Expense Sharing)

**Core Requirements**: Add users/groups, record expense with 3 split types (`EQUAL`, `EXACT`, `PERCENT`), maintain net balances, **simplify group debts** (minimum number of transactions).

**Design Patterns**: **Strategy** (split calculators implementing `SplitValidator`), **Factory** (expense builder), **Observer** (email/push notifications on new expense).

```mermaid
classDiagram
    class ExpenseService {
        -Map~String, Map~String, number~~ ledger
        +addExpense(e: Expense)
        +getBalance(u1: String, u2: String) number
        +simplifyGroupDebts(groupId: String) List~Settlement~
    }
    class Expense {
        -String id
        -String paidBy
        -int amountCents
        -SplitType type
        -List~Split~ splits
    }
    class SplitValidator {
        <<interface>>
        +validate(amountCents: int, splits: List~Split~) boolean
    }
    ExpenseService --> Expense
    Expense --> SplitValidator
```

```typescript
// Always store money in integer cents (NEVER floats!) to avoid 0.1 + 0.2 = 0.30000000000000004
// Equal split remainder: distribute leftover cents to first `r` participants.
type Settlement = { from: string; to: string; amountCents: number };

function simplifyDebts(netBalances: Map<string, number>): Settlement[] {
  // Positive = owed money (creditor); Negative = owes money (debtor)
  const debtors: Array<{ id: string; amt: number }> = [];
  const creditors: Array<{ id: string; amt: number }> = [];

  for (const [id, bal] of netBalances.entries()) {
    if (bal < 0) debtors.push({ id, amt: -bal });
    else if (bal > 0) creditors.push({ id, amt: bal });
  }

  // Greedy max-match (use two Max-Heaps in production for O(N log N))
  const txns: Settlement[] = [];
  debtors.sort((a, b) => b.amt - a.amt);
  creditors.sort((a, b) => b.amt - a.amt);

  let i = 0, j = 0;
  while (i < debtors.length && j < creditors.length) {
    const settle = Math.min(debtors[i].amt, creditors[j].amt);
    txns.push({ from: debtors[i].id, to: creditors[j].id, amountCents: settle });
    debtors[i].amt -= settle;
    creditors[j].amt -= settle;
    if (debtors[i].amt === 0) i++;
    if (creditors[j].amt === 0) j++;
  }
  return txns;
}
```
> **Exactness nuance**: Greedy max-heap produces at most **`N - 1`** settlements and is `O(N log N)`. Finding the *globally absolute minimum* transaction count is **NP-hard** (reduces to Subset Sum — solvable via backtracking only for small groups `N <= 15`).

---

## 4. 10 Verbatim "60-Second vs 3-Minute" Scripts

Use the **60-second script** for rapid-fire screening rounds, and expand to the **3-minute script** when driving a deep dive.

### 1. Caching & Invalidation
- **60s**: "For read-heavy paths I default to cache-aside in Redis: read checks cache, misses read DB and populate with a jittered TTL; writes commit to DB first and then delete the cache key to avoid out-of-order stale overwrites. I protect the DB from stampedes with singleflight coalescing and from penetration with short-TTL negative caching or a Bloom filter."
- **3m**: Add the concurrent read/write race trace (Thread A reads `v1`, Thread B writes `v2` & deletes, Thread A sets `v1` → mitigated by short TTL / delayed double delete / CDC Debezium stream → Kafka invalidator), plus L1 in-process + L2 Redis tiering and W-TinyLFU eviction.

### 2. SQL vs NoSQL Choice
- **60s**: "I choose the database from access patterns, not habit. If I need ACID transactions, joins, or strict invariants like payments or seat booking, I pick Postgres or NewSQL like Spanner. If I need massive write throughput with fixed key-based access like chat messages or IoT logs, I pick an LSM wide-column store like Cassandra or ScyllaDB."
- **3m**: Contrast B+Tree update-in-place (predictable `O(log N)` reads, higher random write amp) vs LSM-Tree (append MemTable + WAL → SSTable compaction, blazing writes, Bloom filter reads), and explain when to pair Postgres source-of-truth with Redis/Elasticsearch read projections via CDC.

### 3. Consistent Hashing
- **60s**: "Simple modulo hashing remaps nearly all keys when a node joins or dies. Consistent hashing places nodes and keys on a ring so adding or removing a node only moves `K/N` keys. We add 100–200 virtual nodes per physical server to smooth skew and support heterogeneous hardware."
- **3m**: Walk through clockwise lookup, why small node counts skew heavily without vnodes, how vnodes lower variance by $1/\sqrt{V}$, and why consistent hashing still can't solve a single viral hot key (requiring salting, L1 cache, or read replicas).

### 4. CAP & PACELC
- **60s**: "Because networks always partition eventually, CAP is really a CP vs AP choice during a split. In normal operation, PACELC matters more: Spanner and etcd are PC/EC — paying latency for strict consistency — while DynamoDB and Cassandra default to PA/EL for speed and availability."
- **3m**: Tie it to concrete business invariants: a *bank ledger* chooses CP (refuse writes rather than double-spend); a *social like count or shopping cart* chooses AP (keep accepting writes, merge later with CRDTs or vector clocks).

### 5. Replication Lag & Read-Your-Own-Writes
- **60s**: "With async replication, a user can post a comment, refresh, and hit a lagging replica where it's missing. I fix that with read-your-own-writes: route the author's reads to the primary (or a replica at least at their write LSN) for a short window, while everyone else reads followers."
- **3m**: Cover monotonic reads (sticky session to same replica so time doesn't jump backwards), consistent prefix reads (causal ordering for Q&A threads), and semi-sync replication (1 sync replica for durability without full-cluster stalls).

### 6. Kafka Ordering & Exactly-Once
- **60s**: "Kafka guarantees ordering only within a single partition, so I partition by entity key like `order_id`. Max active consumers in a group equals the partition count. Since delivery is typically at-least-once, I make consumers idempotent using an `event_id` dedup table, and route poison pills to a DLQ."
- **3m**: Explain the **Transactional Outbox** pattern to eliminate dual-write bugs between Postgres and Kafka, consumer rebalance storms (static membership + cooperative sticky assignor), and why true end-to-end "exactly-once" usually means at-least-once transport + idempotent sink.

### 7. Distributed Locks & Fencing Tokens
- **60s**: "Redis `SET NX PX` is fine as a best-effort efficiency lock, but unsafe for strict correctness because GC pauses or async failover can let two clients hold the lock simultaneously. For correctness I use etcd/ZooKeeper leases that emit monotonically increasing fencing tokens checked by the storage layer."
- **3m**: Draw the Client 1 GC-pause timeline (token 33 expires → Client 2 gets token 34 and writes → Client 1 wakes up with 33 → storage rejects `33 < 34`). Mention when DB optimistic locking (`WHERE version=?`) is simpler and safer than introducing a lock cluster at all.

### 8. Fanout-on-Write vs Fanout-on-Read
- **60s**: "Push (fanout-on-write) makes timeline reads `O(1)` but blows up when a celebrity with 50M followers posts. Pull (fanout-on-read) keeps writes cheap but makes reads slow. In practice I use a hybrid: push for normal users, pull and merge at read time for celebrities."
- **3m**: Explain active-follower pruning (skip dormant accounts), cursor-based pagination, soft-delete filtering at hydration time, and Redis memory math (`800 × 8 B = 6.4 KB` per active timeline).

### 9. Rate Limiting in Distributed Systems
- **60s**: "I enforce limits at the API gateway using Token Bucket or Sliding Window Counter in Redis via an atomic Lua script to prevent race conditions. I return `429` with `Retry-After` and decide fail-open vs fail-closed per route sensitivity."
- **3m**: Discuss batch token leasing or L1 local counters synced asynchronously to avoid Redis becoming a bottleneck at 1M+ RPS, handling hot keys, and multi-region quota stickiness.

### 10. OT vs CRDT (Collaborative Editing)
- **60s**: "OT transforms concurrent index-based operations against a central authoritative server order — mature and compact, like Google Docs. CRDTs attach unique causal IDs to every character so concurrent edits mathematically commute and converge without a central sequencer — great for offline-first and Figma-like apps."
- **3m**: Walk through the `"ABC"` `ins(0, 'X')` vs `del(1)` transform example, tombstone memory overhead and run-length encoding in Yjs, and pairing sticky WebSocket servers with append-only op logs + periodic S3 snapshots.

---

## 5. 6 Follow-Up Trap Chains

Interviewers love pulling on one thread until it snaps. Here are the 6 most common traps and how to answer them cleanly:

### Trap 1: "Your Redis cache just crashed during peak traffic. What happens?"
- **Bad answer**: "We fail over to the replica."
- **Staff answer**: "If the cold replica or DB suddenly takes 100% traffic, a **cache avalanche** cascades into total outage. We defend in layers: (1) local L1 in-process cache absorbs hottest 1% keys, (2) **singleflight** coalesces duplicate misses, (3) **circuit breaker + load shedding** returns degraded/cached-stale responses (or `503` for non-critical widgets) instead of killing Postgres, and (4) pre-warm Redis before switching full traffic back."

### Trap 2: "You picked `W + R > N` — so your reads are strictly linearizable, right?"
- **Bad answer**: "Yes, `R+W>N` guarantees strong consistency."
- **Staff answer**: "Not always! It guarantees quorum overlap, *not* linearizability. Concurrent writes can leave replicas temporarily divergent; a reader seeing `v2` on one quorum could still see `v1` on a later overlapping read before repair finishes. Plus **sloppy quorums / hinted handoff** break overlap entirely. True linearizability needs Raft/Paxos or strict versioned read-repair + leader leases."

### Trap 3: "One customer / celebrity accounts for 40% of your QPS. Consistent hashing fixes it?"
- **Bad answer**: "Yes, virtual nodes spread the load evenly."
- **Staff answer**: "Virtual nodes only balance *number of keys*, not traffic on a *single hot key*. That one key still lands on 1 shard. I split it using **key salting/bucketing** (`key#0..key#9` for write counters, scatter-gather read), **read-replica fanout**, or **CDN/L1 local caching** at every gateway node."

### Trap 4: "You wrapped DB write + Kafka publish in a try/catch. Isn't that atomic?"
- **Bad answer**: "Yes, we only publish if the DB commit succeeds."
- **Staff answer**: "That's the classic **dual-write bug**. If the pod crashes *between* DB commit and Kafka ACK, the event is lost silently; if Kafka succeeds and DB rolls back, downstream processes ghost data. Fix: **Transactional Outbox** — write the domain row and event row in one ACID DB tx, then publish via a polling relay or Debezium CDC, with **idempotent consumers**."

### Trap 5: "Your payment API timed out after 5 seconds. Just retry it!"
- **Bad answer**: "Retry 3 times with backoff."
- **Staff answer**: "Blind retries on a non-idempotent POST can **double-charge the customer**. The timeout might have happened *after* Stripe charged the card! Every mutating request must carry a client-generated **`Idempotency-Key`**, stored atomically with the payment result so retries return the original response. Add **exponential backoff + full jitter** to avoid synchronized retry storms."

### Trap 6: "We need 100% strict zero-downtime migration from monolith table to sharded DB."
- **Bad answer**: "Schedule a maintenance window and copy the table."
- **Staff answer**: "Use the **Expand-and-Contract (4-phase)** migration: (1) **Dual-write** new + old store (old is source of truth), (2) **Backfill** historical rows asynchronously in throttled batches, (3) **Dual-read + shadow compare** in production to catch discrepancies, (4) **Flip read traffic** gradually (1% → 10% → 100%) and keep reverse dual-write briefly for instant rollback before deprecating old store."

---

## 6. Bar-Raiser Rubric (Mid / Senior / Staff)

| Criterion | Weak (No Hire) | Mid (SWE II) | Senior (L5 / E5) | Staff / Principal (L6+ / E6+) |
|---|---|---|---|---|
| **Problem Scoping** | Jumps straight into drawing boxes | Asks basic QPS & feature questions | Defines crisp SLAs, consistency, & out-of-scope boundaries | Surfaces hidden business trade-offs, cost drivers, and phased v1/v2 plan |
| **Back-of-Envelope Math** | Skips or makes 1000x errors | Estimates rough QPS/storage | Uses numbers to justify caching, sharding, & DB choice | Ties math to p99 tail latency, partition counts, hot-key limits, & cloud spend |
| **Architecture & Data** | Buzzword soup; mismatched DB | Clean working happy-path diagram | Right DB per access pattern, clean schema, API idempotency | Explores 2+ alternatives explicitly with crisp trade-off matrix |
| **Concurrency & Scale** | Ignores races, locks, hot keys | Mentions Redis + LB conceptually | Solves locking, fanout, backpressure, pagination, & replication lag | Catches subtle distributed bugs (fencing tokens, dual-writes, retry storms) |
| **Reliability & Ops** | Never mentions failures | Mentions backups or retries | Covers SPOFs, DLQs, circuit breakers, timeouts, monitoring | Designs SLOs, graceful degradation, chaos drills, & zero-downtime migrations |
| **Communication** | Rambling or defensive | Follows hints well | Drives conversation cleanly with clear time checkpoints | Teaches the interviewer; concise, structured, calm under curveballs |

---

## 7. 20 Night-Before Flashcards

1. **`1M req/day` ≈ ? QPS**: `~12 QPS` avg, `~30–60 QPS` peak (`1 day ≈ 10^5 s`).
2. **`99.99%` uptime = ? downtime/year**: `~52.6 minutes/year` (`~4.38 min/month`).
3. **Why `302` over `301` in a URL shortener?** `301` caches permanently in browsers → kills click analytics & instant link edits.
4. **Why delete cache key instead of updating on write?** Prevents delayed concurrent writes from overwriting newer values with stale ones.
5. **3 cache failure modes?** Stampede (singleflight), Penetration (Bloom / negative cache), Avalanche (jittered TTL + circuit breaker).
6. **Consistent hashing remap fraction?** `K / N` keys; vnodes (`100–200`/node) reduce load skew by $1/\sqrt{V}$.
7. **B+Tree vs LSM-Tree?** B+Tree = fast predictable reads, update-in-place. LSM = blazing sequential writes, compaction + Bloom-filter reads.
8. **Quorum overlap formula?** $W + R > N$ (guarantees overlap, NOT linearizability by itself).
9. **Twitter Snowflake 64-bit layout?** `1 sign + 41 ms ts (69 yrs) + 10 workerID (1024) + 12 seq (4096/ms/node)`.
10. **UUIDv4 vs UUIDv7 as DB primary key?** Always prefer **UUIDv7** — time-ordered, avoids random B+Tree page splits.
11. **Bloom Filter guarantee?** Zero false negatives, tunable false positives, **no deletes** (use Counting/Cuckoo if deletes needed).
12. **HyperLogLog space for billions of uniques?** `~12 KB` (~0.81% std error).
13. **Best rate-limiting algo for smooth accuracy + `O(1)` memory?** **Sliding Window Counter** (or **Token Bucket** for controlled bursts).
14. **Max active Kafka consumers per group?** Equal to the **number of partitions** in that topic.
15. **Transactional Outbox solves what bug?** **Dual-write** inconsistency between DB commit and message broker publish.
16. **Fencing token solves what?** Stale distributed lock holder waking from GC pause / network stall and overwriting newer state.
17. **Hybrid social feed rule?** Push (fanout-on-write) for normal users; pull-and-merge at read time for celebrities.
18. **Why H3/S2 over raw Geohash?** Eliminates pole distortion & awkward square corner distance jumps (H3 hexagons have equidistant neighbors).
19. **How to prevent double-booking in Ticketmaster?** Virtual waiting room + Redis fast gate + **ACID conditional DB update** on sorted `seat_id`s + `Idempotency-Key` payment flow.
20. **OT vs CRDT one-liner?** **OT** transforms index ops via a central server (Google Docs); **CRDT** assigns unique causal IDs so edits commute P2P/offline (Figma/Yjs).

---

## Appendix A: Distributed Transactions & Saga Pattern

When a single business operation spans multiple microservices or shards (e.g., *Create Order → Reserve Inventory → Charge Card → Send Email*), a single local ACID transaction is no longer available.

### A.1 Two-Phase Commit (2PC) vs Saga Pattern

| Dimension | Two-Phase Commit (2PC) | Saga Pattern |
|---|---|---|
| **Consistency** | Strong (atomic commit across participants) | Eventual (with compensating actions on failure) |
| **Lock Duration** | Holds DB locks across network RPCs (bad tail latency!) | Short local transactions only (high throughput) |
| **Coordinator Failure** | **Blocking**: if coordinator dies after Phase 1 `PREPARE`, participants stay locked | Non-blocking; orchestrator persists state & resumes on restart |
| **Best Fit** | Intra-cluster DB shards (Spanner, CockroachDB) | Cross-service business workflows (e-commerce, travel booking) |

### A.2 Saga Orchestration vs Choreography

```mermaid
sequenceDiagram
    autonumber
    participant O as Order Orchestrator
    participant I as Inventory Service
    participant P as Payment Service
    participant S as Shipping Service

    O->>I: 1. ReserveStock(orderId, items)
    I-->>O: StockReserved (OK)
    O->>P: 2. ChargeCard(orderId, amount, idempKey)
    P-->>O: PaymentFailed (DECLINED)
    Note over O,I: Failure triggers reverse compensating tx!
    O->>I: 3. ReleaseStock(orderId, items)
    I-->>O: StockReleased (OK)
    O->>O: MarkOrder(CANCELLED)
```

- **Choreography** (event-driven): Each service emits domain events (`OrderCreated` → `StockReserved` → `PaymentCharged`) and listens for failures. Great for **2–3 simple steps**; turns into spaghetti with cyclic dependencies at 5+ steps.
- **Orchestration** (state machine): A central **Saga Orchestrator** (e.g., Temporal, AWS Step Functions, DB-backed state machine) commands each step and runs compensating transactions in reverse order on failure. Easy to debug, retry, and observe.
- **Critical Saga rule**: Compensating actions are **semantic rollbacks**, NOT DB rollbacks (e.g., `refund_payment` instead of deleting the charge row). Both forward steps and compensations **must be idempotent** and safe to retry!

### A.3 Production Idempotency Table Schema

```sql
CREATE TABLE idempotency_keys (
  idempotency_key   VARCHAR(128) PRIMARY KEY,  -- Client UUID scoped by user_id
  user_id           BIGINT NOT NULL,
  request_hash      CHAR(64) NOT NULL,         -- SHA-256 of payload (reject mismatch with 422)
  status            ENUM('IN_PROGRESS', 'COMPLETED') NOT NULL,
  response_code     INT,
  response_body     JSONB,
  created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at        TIMESTAMPTZ NOT NULL       -- Typically 24h–72h retention
);
```
1. Start local DB tx → `INSERT INTO idempotency_keys (...) VALUES (..., 'IN_PROGRESS') ON CONFLICT DO NOTHING`.
2. If duplicate key exists:
   - If `status == 'IN_PROGRESS'`: return `409 Conflict` (concurrent retry while first call is running).
   - If `request_hash` differs: return `422 Unprocessable Entity` (client reused key with different body).
   - Else: replay stored `response_code` + `response_body` immediately!
3. If inserted: execute business logic + save final response + set `status = 'COMPLETED'`.

---

## Appendix B: Observability, Reliability & Multi-Region Architecture

### B.1 Golden Signals, RED & USE Metrics

| Framework | Metrics | Where Used |
|---|---|---|
| **Google 4 Golden Signals** | **Latency**, **Traffic**, **Errors**, **Saturation** | Service-level SLO dashboards |
| **RED** (Request-driven) | **R**ate (RPS), **E**rrors (5xx %), **D**uration (p50/p95/p99 histograms) | APIs, microservices, gateways |
| **USE** (Resource-driven) | **U**tilization (%), **S**aturation (queue depth), **E**rrors | CPUs, memory, disks, connection pools |

- **Always track tail latency (`p99` / `p99.9`)**, never averages! If a page fans out to 10 parallel backend calls each with 1% chance of a slow `500 ms` call, the probability the user hits a slow page is $1 - 0.99^{10} \approx \mathbf{9.6\%}$!
- **SLI → SLO → SLA**:
  - *SLI* (Indicator): Measured ratio, e.g., `% of GET /feed returning < 200 ms & non-5xx`.
  - *SLO* (Objective): Internal target, e.g., `99.95%` over rolling 30 days → **Error Budget** = `0.05%` (`~21.6 min/month`).
  - *SLA* (Agreement): External contractual promise (usually looser than SLO, e.g., `99.9%`, with refund credits).

### B.2 Circuit Breaker, Bulkheads & Retry Jitter

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN : Error rate > 50% over window
    OPEN --> HALF_OPEN : Cooldown timer expires (30s)
    HALF_OPEN --> CLOSED : Probe requests succeed
    HALF_OPEN --> OPEN : Any probe fails
```

- **Circuit Breaker**: Fails fast during a downstream outage instead of letting caller threads pile up waiting for 30s timeouts.
- **Bulkhead Pattern**: Isolate thread/connection pools per downstream dependency (e.g., slow recommendations service cannot exhaust the pool used by checkout!).
- **Timeouts + Retry Budgets**:
  - Always set **connect + read timeouts** shorter than caller deadline (propagate `grpc-timeout` / deadline context).
  - Use **Exponential Backoff with Full Jitter**:
    ```typescript
    function backoffWithFullJitter(attempt: number, baseMs = 100, capMs = 5000): number {
      const exp = Math.min(capMs, baseMs * 2 ** attempt);
      return Math.random() * exp;
    }
    ```
  - Enforce a **retry budget** (e.g., retries ≤ 10% of total traffic) so retries don't amplify an outage into a **metastable retry storm**.

### B.3 Multi-Region Topologies & Disaster Recovery

| Topology | RPO (Data Loss) | RTO (Downtime) | Latency | Cost & Complexity |
|---|---|---|---|---|
| **Backup & Restore** | Hours | Hours–Days | Single region | Lowest |
| **Pilot Light** | Minutes | 15–60 min | Single region | Low (DB replica warm, app cold) |
| **Warm Standby** | Seconds–Min | Minutes | Single region | Medium (scaled-down replica fleet) |
| **Active-Passive (Multi-Region)** | Seconds (async) | 1–5 min (DNS/GLB) | Local for primary | Medium-High |
| **Active-Active (Multi-Region)** | ~0 (sync/CRDT) | Seconds | **Lowest globally** | Highest (conflict resolution / Spanner) |

---

## Appendix C: API Design, Protocols & Edge Security Cheat Sheet

### C.1 Communication Protocol Selection Matrix

| Protocol | Direction | Transport | Pros | Best Fit |
|---|---|---|---|---|
| **REST (JSON/HTTP)** | Request/Response | HTTP/1.1 or HTTP/2 | Universal, cacheable by CDN, easy debug | Public APIs, CRUD, B2C web/mobile |
| **gRPC (Protobuf)** | Req/Resp + Bi-dir stream | HTTP/2 | Binary, ~5–10x smaller/faster, strict contracts | Internal microservice-to-microservice |
| **GraphQL** | Flexible query | HTTP | Solves over/under-fetching across nested graphs | BFF layer for multi-client mobile/web |
| **Long Polling** | Server → Client (simulated) | HTTP | Works through strict corporate firewalls | Simple fallback notifications |
| **SSE (Server-Sent Events)** | **Unidirectional** Server → Client | HTTP | Auto-reconnect, trivial over L7 LB/HTTP/2 | Live feeds, stock tickers, LLM streaming |
| **WebSockets** | **Full-duplex** bi-directional | TCP upgrade | Lowest per-message overhead after handshake | Chat, multiplayer games, collab editors |

### C.2 Cursor vs Offset Pagination

| Style | SQL Example | Pros | Cons |
|---|---|---|---|
| **Offset** | `LIMIT 20 OFFSET 10000` | Can jump to page 50 | DB scans & discards `10,000` rows (`O(N)` slow); **skips/duplicates rows** when new items insert |
| **Cursor (Keyset)** ✅ | `WHERE (ts, id) < (:lastTs, :lastId) ORDER BY ts DESC, id DESC LIMIT 20` | Always `O(log N)` using composite B+Tree index; stable under live inserts | Cannot jump directly to arbitrary page #42 |

### C.3 Edge Security & Compliance Checklist (Senior/Staff Bonus Signal)
- **AuthN / AuthZ**: Short-lived JWT access tokens (`15 min`) + rotating opaque refresh tokens (`HttpOnly`, `Secure`, `SameSite`); check **object-level authorization (BOLA/IDOR)** inside the service, never rely only on gateway auth.
- **Transport**: TLS 1.3 at edge; **mTLS** (Envoy/Istio) between internal services (Zero-Trust).
- **Secrets & Data**: Encrypt at rest (AES-256 + KMS envelope encryption), redact PII in structured logs, store passwords with **Argon2id** (never MD5/SHA256).
- **Protection**: WAF + bot/DDoS shield (Cloudflare/AWS Shield), strict CORS, parameterized SQL queries, rate limits keyed by both IP and authenticated `user_id`.

---

## Appendix D: Extra LLD Machine-Coding Reference Implementations

### D.1 Thread-Safe `O(1)` LRU Cache (HashMap + Doubly Linked List)

```typescript
class LRUNode<K, V> {
  prev: LRUNode<K, V> | null = null;
  next: LRUNode<K, V> | null = null;
  constructor(public key: K, public value: V) {}
}

class LRUCache<K, V> {
  private readonly map = new Map<K, LRUNode<K, V>>();
  private readonly head = new LRUNode<K, V>(null as K, null as V); // Sentinel MRU
  private readonly tail = new LRUNode<K, V>(null as K, null as V); // Sentinel LRU

  constructor(private readonly capacity: number) {
    if (capacity <= 0) throw new Error('Capacity must be > 0');
    this.head.next = this.tail;
    this.tail.prev = this.head;
  }

  get(key: K): V | undefined {
    const node = this.map.get(key);
    if (!node) return undefined;
    this.moveToHead(node);
    return node.value;
  }

  put(key: K, value: V): void {
    const existing = this.map.get(key);
    if (existing) {
      existing.value = value;
      this.moveToHead(existing);
      return;
    }
    const node = new LRUNode(key, value);
    this.map.set(key, node);
    this.addAfterHead(node);

    if (this.map.size > this.capacity) {
      const lru = this.tail.prev!;
      this.removeNode(lru);
      this.map.delete(lru.key);
    }
  }

  private addAfterHead(node: LRUNode<K, V>): void {
    node.prev = this.head;
    node.next = this.head.next;
    this.head.next!.prev = node;
    this.head.next = node;
  }

  private removeNode(node: LRUNode<K, V>): void {
    node.prev!.next = node.next;
    node.next!.prev = node.prev;
  }

  private moveToHead(node: LRUNode<K, V>): void {
    this.removeNode(node);
    this.addAfterHead(node);
  }
}
```
> **Complexity**: `O(1)` time for `get` and `put`, `O(capacity)` space. Sentinel head/tail eliminate all null-pointer edge cases!

### D.2 In-Memory Token Bucket Rate Limiter

```typescript
class TokenBucket {
  private tokens: number;
  private lastRefillMs: number;

  constructor(
    private readonly capacity: number,
    private readonly refillTokensPerSec: number,
    nowMs = Date.now()
  ) {
    this.tokens = capacity;
    this.lastRefillMs = nowMs;
  }

  allow(cost = 1, nowMs = Date.now()): boolean {
    const elapsedSec = Math.max(0, nowMs - this.lastRefillMs) / 1000;
    if (elapsedSec > 0) {
      this.tokens = Math.min(this.capacity, this.tokens + elapsedSec * this.refillTokensPerSec);
      this.lastRefillMs = nowMs;
    }
    if (this.tokens >= cost) {
      this.tokens -= cost;
      return true;
    }
    return false;
  }
}
```

### D.3 GoF Design Patterns Quick Map for Backend LLD

| Pattern | Category | Classic Backend / LLD Example |
|---|---|---|
| **Strategy** | Behavioral | Parking lot pricing, payment gateways, elevator scheduling |
| **State** | Behavioral | Order lifecycle (`PENDING → PAID → SHIPPED`), circuit breaker, elevator |
| **Observer / Pub-Sub** | Behavioral | Notification dispatch, floor displays, event listeners |
| **Factory / Abstract Factory** | Creational | Vehicle creation, notification channel builders (Email/SMS/Push) |
| **Singleton** | Creational | Config manager, connection pool (prefer DI in testable code) |
| **Builder** | Creational | Complex query/HTTP request/report builders with optional fields |
| **Decorator** | Structural | Adding logging, caching, retry, or metrics wrappers around HTTP clients |
| **Adapter** | Structural | Wrapping Stripe/Razorpay behind a unified `PaymentProcessor` interface |
| **Chain of Responsibility** | Behavioral | Express/middleware pipeline (Auth → RateLimit → Logging → Handler) |
| **Facade** | Structural | `CheckoutFacade` coordinating Cart, Inventory, Payment, and Shipping |

---

## Appendix E: Zero-Downtime Migration & Interview Worksheet

### E.1 5-Step Expand-and-Contract Migration Checklist
1. **Expand**: Add new column/table/store alongside old (nullable or dual-schema). Zero breaking changes to old code.
2. **Dual-Write**: Deploy code writing to both old (source of truth) and new stores. Wrap new-store writes defensively with metrics.
3. **Backfill**: Run throttled, resumable background job copying historical rows (use cursor pagination + sleep between batches to protect replica lag).
4. **Shadow Read & Verify**: Read from both stores, return **old**, log any diffs → drive diff rate to **`0.00%`**.
5. **Cutover & Contract**: Ramp live reads `1% → 10% → 50% → 100%` via feature flag. Keep reverse dual-write for instant rollback, then delete old column/store in a separate PR.

### E.2 Blank Mental Interview Worksheet (Keep Ready!)

```text
1. Scope & SLAs (5 min)
   - Core features (3–4 max): ________________________
   - Out of scope: ___________________________________
   - Scale: DAU = ____, R:W = ____, p99 = ____, SLA = ____
   - Consistency: Strong (CP) vs Eventual (AP)? _______

2. Capacity Math (5 min)
   - Avg Write QPS = (DAU × W/day) / 10^5 = ___________
   - Peak Write QPS = Avg × 3–5 = ____________________
   - Avg/Peak Read QPS = _____________________________
   - 5-yr Storage = daily × 365 × 5 × RF(3) = ________
   - Hot Cache RAM = 20% daily reads × size = ________

3. APIs & Data Model (5 min)
   - 3–5 endpoints (+ Idempotency-Key + cursor pagination)
   - DB choice justified by access pattern + shard key

4. Architecture (10 min)
   - Draw Client → CDN → LB/GW → Services → Cache/DB/Queue
   - Trace Write Path, then Read Path

5. Deep Dives (15 min)
   - Pick 2 hardest problems: hot keys / locks / fanout / sync / geo

6. Reliability & Wrap-Up (5 min)
   - SPOFs, backoff+jitter, DLQ, circuit breaker, SLOs, v2 evolution
```

---

## Appendix F: Mini-HLD Patterns, DB Indexing & Staff Trade-Off Matrix

### F.1 Notification System (Email / SMS / Push)

Commonly bolted onto HLD interviews ("also notify the user!").

```mermaid
flowchart LR
    S["Upstream Services<br/>(Orders, Chat, Auth)"] --> API["Notification API<br/>(Validate + Idempotency)"]
    API --> PREF["User Prefs / DND / Rate-Cap"]
    PREF --> P1["Kafka: notif_high (OTP/2FA)"]
    PREF --> P2["Kafka: notif_normal (Orders)"]
    PREF --> P3["Kafka: notif_bulk (Marketing)"]
    P1 --> W["Channel Workers<br/>(Retry + Backoff + DLQ)"]
    P2 --> W
    P3 --> W
    W --> APNS["APNs / FCM (Push)"]
    W --> SES["SES / SendGrid (Email)"]
    W --> TW["Twilio / Fallback (SMS)"]
```

- **Priority lane isolation**: Never let a `5M`-email marketing blast delay a `2FA OTP`! Separate topics/queues by priority (`critical`, `transactional`, `bulk`).
- **Multi-provider failover**: Abstract SMS/Email behind an adapter with health checks (e.g., Twilio → Vonage failover if 5xx > 10%).
- **Fatigue / Rate-capping**: Store per-user daily counters in Redis so users don't get spammed with 50 identical alerts.
- **Deduplication**: Accept `event_id` idempotency key from callers so worker retries never double-send an SMS.
- **Delivery tracking**: Webhook callback from SES/Twilio updates `notification_logs` (`SENT`, `DELIVERED`, `BOUNCED`, `UNSUBSCRIBED`) and auto-suppresses hard bounces.

---

### F.2 Metrics & Monitoring Pipeline (Prometheus / Datadog Pattern)

| Design Decision | Option A | Option B | Recommended Rule |
|---|---|---|---|
| **Ingestion** | **Pull (Scrape)** (Prometheus) | **Push** (StatsD/OTel agent) | Pull for stable long-lived services (auto dead-node detection); Push for short-lived lambdas/batch jobs |
| **Storage** | Raw time-series only | **Hot raw + Warm rollups** (`1m → 5m → 1h`) | Downsample aggressively (keep 1s/10s for 7d, 1m for 30d, 1h for 1y) to cut storage by 90%+ |
| **Cardinality** | High-cardinality tags (`user_id`, `req_id`) | Low-cardinality tags (`service`, `env`, `status`) | **Never** put `user_id` or raw URL paths as metric labels — causes TSDB index explosion (use logs/traces for high cardinality!) |
| **Alerting** | Per-host noisy alerts | **Grouped SLO burn-rate alerts** | Alert on user-facing symptoms (error budget burn), deduplicate via Alertmanager grouping |

---

### F.3 Database Indexing & Query Tuning Cheat Sheet

Most real-world "my DB is slow" bottlenecks in interviews boil down to one of these 7 fixes:

1. **Composite Index Leftmost-Prefix Rule**: An index on `(tenant_id, status, created_at)` speeds up queries filtering on:
   - `(tenant_id)` ✅
   - `(tenant_id, status)` ✅
   - `(tenant_id, status, created_at)` ✅
   - `(status, created_at)` ❌ (misses leading `tenant_id`!)
   - *Rule*: Put **equality** columns first, **range / sort** columns (`created_at DESC`) last!
2. **Covering Index (`INCLUDE`)**: `CREATE INDEX idx ON orders (user_id) INCLUDE (status, total_cents)` — satisfies query via **Index-Only Scan** with zero heap table lookup.
3. **Partial Index**: `CREATE INDEX idx_pending ON jobs (run_at) WHERE status = 'PENDING'` — 100x smaller and faster than indexing 50M completed rows.
4. **Avoid Function Wrapping**: `WHERE DATE(created_at) = '2026-01-01'` kills the index! Rewrite as a range: `WHERE created_at >= '2026-01-01' AND created_at < '2026-01-02'`.
5. **Kill N+1 Queries**: Fetching 50 orders then looping `SELECT * FROM items WHERE order_id = ?` triggers 51 round trips. Use `JOIN` or `WHERE order_id = ANY(:ids)` / DataLoader batching.
6. **Connection Pooling (PgBouncer / RDS Proxy)**: Postgres spawns 1 OS process per connection (`~5–10 MB RAM`). `500` app pods × `20` connections = `10,000` connections → DB thrashes! Put PgBouncer in **transaction pooling** mode to multiplex 10k clients over ~100 DB connections.
7. **VACUUM & Bloat (Postgres MVCC)**: High-update tables accumulate dead tuples; monitor autovacuum lag, avoid long-running idle-in-transaction connections, and consider **hot-row separation** (split `views_count` into a separate batched counter table).

---

### F.4 Storage & Cloud Cost Quick Reference (Staff Signal)

| Resource | Rough Monthly Cost Ballpark | Biggest Hidden Cost Trap |
|---|---|---|
| **S3 Standard Object Store** | `~$23 / TB / mo` | Small-object `PUT/GET` request fees & cross-region egress |
| **Internet Egress (AWS)** | `~$50–90 / TB` | Serving raw video/images from origin instead of CDN |
| **NVMe SSD (EBS gp3)** | `~$80–100 / TB / mo` | Over-provisioned IOPS + cross-AZ replication charges |
| **Managed Redis / RAM** | `~$3,000–6,000 / TB / mo` | Storing bloated JSON blobs instead of compact IDs/Protobuf |
| **Cross-AZ Data Transfer** | `~$10–20 / TB` (each way) | Chatty microservice fanout across AZs without AZ-aware routing |

> **Golden cost insight**: **RAM is ~150x more expensive than S3 object storage.** Always justify what earns a spot in Redis (hot metadata, ID lists, locks, rate counters) vs what belongs in SSD DB vs S3 (media, snapshots, cold archives).

---

### F.5 12 Staff-Level Trade-Off Decisions ("When to Pick X vs Y")

| Decision | Pick X When... | Pick Y When... |
|---|---|---|
| **Sync RPC vs Async Queue** | Caller needs immediate result to proceed (Auth, balance check) | Work is slow, bursty, or retriable (emails, thumbnails, fanout) |
| **SQL vs NoSQL** | ACID transactions, complex joins, strict invariants | Ultra-high writes, known access patterns, linear horizontal scale |
| **Push vs Pull Fanout** | Small/medium fanout, read-latency critical | Huge fanout (celebrities), sparse readers, write-heavy bursts |
| **Long-Poll vs SSE vs WS** | Rare fallback / legacy proxies (**Long-Poll**) | Server→client live stream (**SSE**); low-latency bi-dir (**WS**) |
| **Redis Lock vs etcd/DB Lock** | Best-effort efficiency (skip duplicate cron job) | Strict correctness (leader election, prevent double-spend) |
| **OT vs CRDT** | Single authoritative server acceptable, tiny memory (**OT**) | Offline-first, P2P, multi-region without sequencer (**CRDT**) |
| **UUIDv7 vs Snowflake** | Zero worker-ID coordination, 128-bit ID acceptable | Compact 64-bit integer index needed, can manage worker IDs |
| **B+Tree vs LSM** | Read-heavy, predictable point/range latency | Write-heavy append/time-series ingestion |
| **Offset vs Cursor Pagination** | Small static admin table (`< 5k` rows) | Infinite scroll, live inserts, deep pagination |
| **301 vs 302 Redirect** | Permanent move, minimize server load | Need analytics, A/B routing, or instant revocation |
| **Monolith vs Microservices** | Small team, evolving domain boundaries, fast iteration | Large orgs needing independent deploys, scaling, & fault isolation |
| **Eventual vs Strong Consistency** | High availability & low latency beat stale reads (feeds, likes) | Correctness violation costs money/trust (bookings, ledgers, auth) |

---

### F.6 Final Pre-Interview 10-Point Sanity Checklist

- [ ] Did I clarify **functional + non-functional** requirements before drawing a single box?
- [ ] Did I state **DAU → QPS → Peak QPS → Storage → Cache RAM** out loud?
- [ ] Did I explicitly define **idempotency** on mutating APIs and **cursor pagination** on list APIs?
- [ ] Is every database choice tied to a concrete **read/write access pattern**?
- [ ] Did I trace **both the write path and the read path** cleanly?
- [ ] Did I proactively name the **#1 bottleneck / hot key** before the interviewer asked?
- [ ] Did I address **cache stampede, penetration, and avalanche** if I used Redis?
- [ ] Did I explain **retries with jitter, timeouts, circuit breakers, and DLQs**?
- [ ] Did I call out at least **one trade-off** (what I *sacrificed* to get what I wanted)?
- [ ] Did I keep **3–5 minutes** at the end for failure modes, observability, and v2 evolution?

---

*End of System Design Interview Bible (HLD + LLD).*

---

## Appendix: Drills, Mistakes & Night-Before Revision

> Note: flashcards and a final sanity checklist already exist above; a weak-vs-strong common-mistakes table was missing. This appendix adds that plus timed drills, tick-box revision, and hidden-answer recall.

### Common Mistakes: Weak vs Strong

| # | Weak move | Strong move | Why it matters |
|---|---|---|---|
| 1 | Drawing architecture before clarifying requirements. | Clarify functional scope, scale, latency, consistency needs first. | Wrong requirements, perfect design, failed interview. |
| 2 | No capacity estimation. | DAU → QPS → peak → storage → bandwidth, stated aloud with round numbers. | Sizing drives every later choice. |
| 3 | "Use NoSQL, it scales." | Choose storage by access patterns, consistency, and query shape. | Technology name-dropping without reasoning scores zero. |
| 4 | Cache added with no invalidation story. | TTL, write strategy, stampede/penetration/avalanche handling. | Cache bugs are production incidents. |
| 5 | Retries without idempotency or jitter. | Idempotency keys, exponential backoff with jitter, circuit breakers, DLQs. | Naive retries cause retry storms and double charges. |
| 6 | Single database, no failure discussion. | Replication, failover, backups, hot-partition and bottleneck analysis. | Reliability is half the grade. |
| 7 | Offset pagination on huge feeds. | Cursor pagination for large/live datasets; offset only for small static tables. | Deep offset scans collapse at scale. |
| 8 | Strong consistency everywhere "to be safe." | Consistency per use case: money/auth strong, feeds/likes eventual. | Over-consistency costs availability and latency. |
| 9 | Ignoring hot keys / celebrity problem. | Name the hot partition, mitigation: caching, splitting, fanout-on-read hybrid. | Interviewers always probe the bottleneck. |
| 10 | Ending without trade-offs or evolution. | Reserve minutes for bottlenecks, monitoring, v2 scaling path. | Shows staff-level thinking. |

### Timed Practice Drills

**Drill 1 — Estimation sprint (10 minutes).** For a photo app: DAU, uploads/day, storage/year, read QPS, cache RAM. *Pass:* arithmetic aloud, round numbers, peak factor applied, sanity check at end.

**Drill 2 — URL shortener (25 minutes).** Full design: API, ID generation, storage, redirect path, analytics. *Pass:* collision strategy, cache on hot links, abuse/rate limiting named.

**Drill 3 — News feed (30 minutes).** Fanout push vs pull, celebrity handling, ranking hook, pagination. *Pass:* hybrid fanout justified, cursor pagination, consistency choice stated.

**Drill 4 — Rate limiter (20 minutes).** Token bucket, distributed counters, race conditions. *Pass:* algorithm choice compared, Redis/Lua atomicity or equivalent, failure mode (fail open vs closed) decided.

**Drill 5 — Break your design (15 minutes).** Take Drill 2 or 3; interviewer kills the cache, then a region. *Pass:* degraded behaviour, stampede protection, RPO/RTO, monitoring signals named calmly.

### Night-Before Revision Checklist

- [ ] I clarify requirements and scale before drawing.
- [ ] I estimate QPS, storage, bandwidth, cache size aloud.
- [ ] I choose databases by access pattern, not fashion.
- [ ] I cover caching: strategy, invalidation, stampede protection.
- [ ] I design idempotent APIs with safe retries.
- [ ] I name the bottleneck/hot key before being asked.
- [ ] I discuss replication, failover, and backups.
- [ ] I pick consistency per use case and defend it.
- [ ] I use cursor pagination for large/live lists.
- [ ] I reserve closing minutes for trade-offs and v2.

### Active Recall Questions

1. Cache stampede fix?
<details><summary>Answer</summary>Request coalescing/locking, TTL jitter, stale-while-revalidate, pre-warming hot keys.</details>

2. Idempotency key flow?
<details><summary>Answer</summary>Client sends unique key; server stores result by key and replays it on retry instead of re-executing.</details>

3. Push vs pull fanout?
<details><summary>Answer</summary>Push precomputes feeds (fast reads, expensive celebrity writes); pull computes on read; hybrid is common.</details>

4. Consistent hashing purpose?
<details><summary>Answer</summary>Minimal key movement when nodes join/leave, smoothing rebalancing.</details>

5. CAP in practical terms?
<details><summary>Answer</summary>During a partition choose consistency or availability per use case; latency trade-offs exist even without partitions.</details>

6. Cursor vs offset pagination?
<details><summary>Answer</summary>Cursor is stable and O(page) on live data; offset degrades and shifts under inserts.</details>

7. Read replica lag problem?
<details><summary>Answer</summary>Read-your-writes violations; mitigate with primary reads for critical paths or session stickiness.</details>

8. Queue vs stream choice?
<details><summary>Answer</summary>Queue for task distribution with ack/retry; stream/log for replay, ordering, multiple consumers.</details>

9. Hot partition mitigations?
<details><summary>Answer</summary>Key splitting/salting, caching, write coalescing, moving hot entities to dedicated capacity.</details>

10. Circuit breaker states?
<details><summary>Answer</summary>Closed (normal), open (fail fast), half-open (probe recovery).</details>

11. CDN cache what, not what?
<details><summary>Answer</summary>Static and cacheable public content; private/dynamic responses need care with headers and keys.</details>

12. Database sharding key criteria?
<details><summary>Answer</summary>High cardinality, even distribution, matches dominant query pattern, avoids cross-shard joins.</details>

13. Exactly-once delivery reality?
<details><summary>Answer</summary>At-least-once plus idempotent consumers is the practical equivalent.</details>

14. Load balancer health checks why?
<details><summary>Answer</summary>Route only to healthy instances; shallow vs deep checks trade speed against false positives.</details>

15. First bottleneck question to ask yourself?
<details><summary>Answer</summary>Which single component saturates first at 10x traffic, and what is the mitigation?</details>

### Worked Example & Self-Scoring

**Worked example — the first ten minutes of a feed design.** Weak path: draw load balancer, servers, database, cache — the same diagram for every problem. Strong path: clarify first. Who posts, who reads, read-to-write ratio, follower distribution, freshness expectation, media handling, ranking scope. Estimate: daily actives to read QPS, posts per day to write QPS, storage per year, peak factor. Only then choose: hybrid fanout because celebrity writes would explode push, cursor pagination because the feed is live, eventual consistency because a like appearing seconds late is acceptable while a lost post is not. Name the bottleneck before the interviewer does — hot celebrity keys, feed cache memory, ranking compute — with one mitigation each. Reserve the closing minutes for failure modes, monitoring, and how the design evolves at ten times the traffic. This order — requirements, numbers, choices tied to numbers, bottleneck, trade-offs — is what separates a memorized diagram from engineering judgement. Practise estimation arithmetic until it is boring; candidates lose more points to freezing on numbers than to any missing technology. And when you do not know a component deeply, say what property you need from it — "a store with atomic counters and TTL" — and reason from properties; that honesty reads as seniority, while bluffed product details collapse under one follow-up.

**Self-scoring rubric (score each drill 0–2).** Requirements clarified before drawing; estimation aloud with peak factor; storage and consistency choices tied to access patterns; bottleneck and failure modes unprompted; trade-offs and v2 in closing minutes. Totals: 8–10 interview-ready, 5–7 repeat tomorrow timed, below 5 re-read the relevant case study then retry closed-book. Keep a dated score table by system type. Final evening: one estimation sprint, review the checklist, then stop and sleep.

**Final ten-minute routine.** Close the book. Say the five drill titles aloud and, for each, one sentence on what a passing attempt looks like. Then answer three recall questions chosen at random, speaking full sentences as if to an interviewer, and check the hidden answers only afterwards. Write down the single weakest topic you noticed and make it tomorrow's first drill — one named weakness, not a vague feeling. Prepare your opening self-introduction in two versions, sixty seconds and three minutes, using only facts you can defend under follow-up questions. Lay out practicalities: link, charger, water, notebook. Then stop. The last hour before sleep consolidates memory better than one more anxious re-read, and a rested candidate who reasons calmly outperforms an exhausted candidate who memorized one extra fact. Trust the score table: it shows what is ready and what is next, which is exactly the information anxiety tries to hide.
