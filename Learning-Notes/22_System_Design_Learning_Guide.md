# System Design Learning Course Book
### From Absolute Beginner to Mastery — A Plain-English, Step-by-Step Textbook

> **Edition:** Complete Self-Study Course  
> **Track:** Beginner → Intermediate → Advanced → Mastery  
> **Style:** Plain English • Real-World Analogies • ASCII & Mermaid Diagrams • Worked Math • Guided Labs

---

## Course Overview

Welcome to your complete guide to **System Design**—the craft of taking a messy, real-world idea ("let's build a photo-sharing app for 100 million people") and turning it into a blueprint of servers, databases, caches, queues, and networks that stays fast, reliable, and affordable.

Most system design resources throw acronyms at you (`Raft`, `LSM-tree`, `consistent hashing`) without ever explaining *why* anyone invented them. This book takes the opposite approach. Every single concept is introduced in four steps:

1. **The Problem:** What breaks if you don't have this?
2. **The Analogy:** A concrete, everyday picture you already understand.
3. **How It Works:** A clean diagram and plain-English mechanics.
4. **The Trade-Off:** What you pay (complexity, cost, consistency, or latency) to get the benefit.

---

## Prerequisites

You do **not** need to be a distributed systems PhD to read this book. You only need:

- Basic familiarity with programming in any language (variables, functions, HTTP requests, JSON).
- A rough idea of what a database table (rows and columns) looks like.
- Elementary arithmetic (multiplication, division, powers of 10). We will walk through every single calculation line by line.

---

## 8-Week Study Timeline

| Week | Module | Focus | Weekly Practice Goal |
|------|--------|-------|----------------------|
| **Week 1** | Module 1 | Foundations & mental models | Draw 3 systems you use daily (client → server → DB). |
| **Week 2** | Module 2 (Part A) | DNS, protocols, Load Balancers, Caching | Trace what happens when you type `https://google.com`. |
| **Week 3** | Module 2 (Part B) | SQL vs NoSQL, Indexes, Scaling, Capacity Math | Do 3 back-of-the-envelope estimates by hand. |
| **Week 4** | Module 3 (Part A) | Consistent hashing, Sharding, Queues, Rate limiting | Explain Kafka vs SQS out loud in 60 seconds. |
| **Week 5** | Module 3 (Part B) | IDs, Blob storage, Search, Observability | Sketch an upload + thumbnail + search pipeline. |
| **Week 6** | Module 4 | CAP/PACELC, Raft, Locks, Sagas, Multi-region, LLD | Compare Active-Active vs Active-Passive for a bank. |
| **Week 7** | Module 5 | 3 Guided Design Labs (URL Shortener, Feed, Chat) | Re-draw each lab diagram from memory without peeking. |
| **Week 8** | Modules 6 & 7 | 10 Practice Exercises + Self-Assessment | Time yourself (35–40 min) on 4 exercises, then review. |

---

## Learning Objectives

By the end of this course, you will be able to:

- Turn vague product requirements into concrete scale estimates (QPS, storage, bandwidth, memory).
- Choose the right protocol (`HTTP`, `WebSocket`, `SSE`, `gRPC`), database (`SQL` vs `NoSQL`), and caching strategy for a problem.
- Diagnose single points of failure and eliminate them with load balancers, replication, sharding, and queues.
- Reason calmly about distributed-systems trade-offs (`CAP`, `PACELC`, consensus, fencing tokens, sagas, multi-region).
- Defend real-world architectures against hot keys, thundering herds, and cascading failures.
- Communicate complete, structured system designs clearly using crisp diagrams and honest trade-offs.

---

## Table of Contents

1. [Module 1: Absolute Beginner](#module-1-absolute-beginner)
   - What System Design Actually Is (The Restaurant & City Analogy)
   - Single-Server Architecture
   - The Client-Server Model
   - Latency vs Throughput
   - Availability vs Reliability (and the "Nines" Table)
   - How to Read & Draw Architecture Diagrams
2. [Module 2: Core Foundations](#module-2-core-foundations)
   - DNS: The Internet's Phonebook
   - Communication Protocols: HTTP, WebSockets, SSE, gRPC
   - Load Balancers (L4 vs L7 & Algorithms)
   - Caching (CDN, Redis, Patterns & Eviction)
   - SQL vs NoSQL Databases
   - Database Indexes (B-Tree, Hash, LSM-Tree)
   - Vertical vs Horizontal Scaling
   - Read Replicas
   - Back-of-the-Envelope Capacity Math (Step-by-Step Tutorial)
3. [Module 3: Intermediate Builder](#module-3-intermediate-builder)
   - Consistent Hashing & Virtual Nodes
   - Database Sharding
   - Async Queues & Pub/Sub (Kafka vs SQS)
   - Rate Limiting Algorithms
   - Distributed Unique IDs (Snowflake & UUIDv7)
   - Blob Storage & CDNs
   - Search Engines (Inverted Index & Elasticsearch)
   - Observability (Logs, Metrics, Traces)
4. [Module 4: Advanced Mastery](#module-4-advanced-mastery)
   - CAP & PACELC Theorems
   - Consensus & Raft
   - Distributed Locks & Fencing Tokens
   - Sagas & the Transactional Outbox Pattern
   - Multi-Region: Active-Active vs Active-Passive
   - Hot-Key & Thundering-Herd Defenses
   - Probabilistic Data Structures (Bloom Filter, HyperLogLog)
   - Low-Level Design (SOLID + Essential Design Patterns)
5. [Module 5: 3 Progressive Guided Design Labs](#module-5-3-progressive-guided-design-labs)
   - Lab 1: Pastebin / URL Shortener
   - Lab 2: Instagram Photo Feed
   - Lab 3: Real-Time Chat App
6. [Module 6: 10 Practice Exercises with Complete Worked Solutions](#module-6-10-practice-exercises-with-complete-worked-solutions)
7. [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

# Module 1: Absolute Beginner

## 1.1 What System Design Is (The Restaurant & City Analogy)

Imagine opening a small **neighborhood sandwich shop**. On day one, you have:
- One cook (your **CPU**).
- One kitchen counter (your **RAM**).
- One pantry fridge (your **Database / Disk**).
- One customer walking in at a time (your **Client**).

Everything works effortlessly. You take the order, grab bread from the fridge, build the sandwich on the counter, and hand it over.

Now imagine your sandwich shop goes viral and **50,000 people show up for lunch**. Suddenly:
- One cook cannot chop lettuce fast enough → you hire more cooks (**Horizontal Scaling**).
- Customers wait in a chaotic mob → you add a host at the door assigning people to open lines (**Load Balancer**).
- Every cook walks all the way to the back fridge for mayo → you put popular items right on the counter (**Cache**).
- Catering orders stall the lunch line → you take bulk orders onto a ticket board for a separate team to process (**Message Queue**).
- One kitchen still isn't enough for the whole city → you open branches in different neighborhoods (**Multi-Region / CDN**).

**System Design is simply planning that kitchen—and eventually the whole city—so that food stays hot, orders don't get lost, and the shop stays open even if one oven breaks.**

---

## 1.2 Single-Server Architecture

Every software system starts on **one machine**. Your web app code, database, and static images all live together on a single computer.

```text
  [ User Browser / Phone ]
             |
             |  1. Sends HTTP request (e.g., GET /profile)
             v
  +-------------------------------------+
  |           Single Server             |
  |  +-----------+    +--------------+  |
  |  |  Web App  |--->|   Database   |  |
  |  |  (Code)   |    |   (Disk)     |  |
  |  +-----------+    +--------------+  |
  +-------------------------------------+
```

**Why start here?** It is cheap, fast to build, and easy to debug.  
**What breaks?**
1. **Single Point of Failure (SPOF):** If this machine reboots or its power supply dies, 100% of your users see an error page.
2. **Resource Ceiling:** A single machine only has so much CPU, RAM, and disk speed.
3. **No Isolation:** A heavy database backup can steal CPU from the web app and freeze user logins.

The very first step in growing up is splitting the **Web/App Server** and the **Database Server** onto two separate machines so each can grow independently.

---

## 1.3 The Client-Server Model

The **client-server model** is a simple division of labor:

- **Client:** The requester. A web browser, mobile app, CLI tool, or even another backend service.
- **Server:** The provider. A program running on a machine with a known address, waiting for requests, doing work, and returning responses.

```text
   Client (asks)  ─────── Request: "Get order #42" ──────►  Server (answers)
   Client (receives) ◄── Response: { status: "shipped" } ── Server (replies)
```

Notice the key rule: **in classic client-server systems, the client initiates the conversation.** The server sits patiently until asked. (In Module 2 we'll see how WebSockets and SSE let the server push updates too.)

---

## 1.4 Latency vs Throughput

These two words are confused constantly. Use the **highway analogy**:

- **Latency:** How long **one single car** takes to drive from point A to point B (measured in **milliseconds, ms**).
- **Throughput:** How many **cars per second** pass a toll booth on that highway (measured in **requests per second, RPS**, or **queries per second, QPS**).

| Scenario | Latency | Throughput | Real-World Example |
|----------|---------|------------|--------------------|
| Sports car on a one-lane road | **Low** (fast) | **Low** | Fast response for 1 user, queues up under load |
| 10-lane highway full of slow buses | **High** (slow) | **High** | Batch data pipeline processing millions of rows/min |
| 10-lane highway of sports cars | **Low** | **High** | Well-scaled, cached web API (the goal!) |

> **Golden Rule of Latency:** Averages lie. If 99 users get a 10 ms response and 1 user waits 10 seconds, the average looks okay (110 ms), yet 1% of your users hate your app. Always think in **percentiles**:
> - **p50 (median):** Half of requests are faster than this.
> - **p95:** 95% of requests are faster than this.
> - **p99 (tail latency):** 99% of requests are faster than this.

---

## 1.5 Availability vs Reliability

- **Availability:** *"Is the system up and responding right now?"*  
  Formula: `Availability = Uptime / (Uptime + Downtime)`
- **Reliability:** *"Does the system do the right thing consistently over time without corrupting data or crashing?"*

A server that always returns `HTTP 200 OK` with empty or corrupted bank balances is **100% available** and **0% reliable**. Conversely, a rock-solid system that shuts down for planned maintenance every Sunday for 2 hours is **reliable** while running, yet has lower **availability**.

### The "Nines" of Availability

| Availability | Shorthand | Max Downtime / Year | Max Downtime / Month | Max Downtime / Day |
|--------------|-----------|---------------------|----------------------|--------------------|
| `99%` | Two nines | 3.65 days | 7.3 hours | 14.4 min |
| `99.9%` | Three nines | 8.76 hours | 43.8 min | 1.44 min |
| `99.95%` | Three-and-a-half | 4.38 hours | 21.9 min | 43 sec |
| `99.99%` | Four nines | 52.6 min | 4.38 min | 8.6 sec |
| `99.999%` | Five nines | 5.26 min | 26.3 sec | 0.86 sec |

Every extra "nine" costs roughly **5x–10x more** in engineering complexity and infrastructure. Always match your target to what the business actually needs (a personal blog does not need five nines; a cardiac monitor or payment gateway does).

---

## 1.6 How to Read & Draw Architecture Diagrams

A good diagram tells a story **from left to right** (users on the left, storage on the far right) or **top to bottom**. Never draw spaghetti. Use a consistent visual vocabulary:

- **Box / Rounded Rect:** A stateless service, server, or client.
- **Cylinder:** A database or persistent store.
- **Hexagon / Diamond / Small Box:** A cache, load balancer, or router.
- **Horizontal Pipe / Queue:** An async message queue or event stream.
- **Solid Arrow (`-->`):** Synchronous request (caller waits for reply).
- **Dashed Arrow (`-.->`):** Asynchronous event (caller drops it off and moves on).

```mermaid
flowchart LR
    U[User / Client] --> LB[Load Balancer]
    LB --> A1[App Server 1]
    LB --> A2[App Server 2]
    A1 --> C[(Redis Cache)]
    A2 --> C
    A1 --> DB[(Primary DB)]
    A2 --> DB
    A1 -.-> Q[[Message Queue]]
    Q -.-> W[Background Worker]
```

**Reading tip:** Follow a single user action (like "click Buy") through the diagram step by step. If you ever get stuck drawing a diagram, ask: *"Where does this request land first? Where does it read data? Where does it write data? What happens slowly in the background?"*

---

# Module 2: Core Foundations

## 2.1 DNS: The Internet's Phonebook

Computers find each other using numeric **IP addresses** like `142.250.190.78`, not names like `google.com`. **DNS (Domain Name System)** translates human-friendly names into IP addresses.

**Analogy:** Your phone's contacts list. You tap "Mom," and your phone dials `555-0199`.

```text
Browser ──(1) "IP for shop.com?"──► Local Cache / OS
                                       │ (miss)
                                       ▼
                                Recursive Resolver (ISP / 8.8.8.8)
                                       │ (2) Asks Root (.) → TLD (.com) → Authoritative (shop.com)
                                       ▼
Browser ◄──(3) Returns 93.184.216.34 + TTL=300s ──┘
```

- **TTL (Time To Live):** How long resolvers may cache the answer. A low TTL (e.g., 60s) lets you switch traffic fast during an outage; a high TTL (e.g., 3600s) reduces DNS lookups and latency.
- **DNS Load Balancing:** Returning different IPs for different users (e.g., closest geographic region) or round-robining across a list of IPs.

---

## 2.2 Communication Protocols: HTTP, WebSockets, SSE, gRPC

| Protocol | Direction | Best Analog | Best Use Case |
|----------|-----------|-------------|---------------|
| **HTTP/REST** | Client → Server (request/response) | Mailing a letter and waiting for a reply | Most web APIs, CRUD apps, public endpoints |
| **Long Polling** | Simulated push (client keeps HTTP open) | Asking "Are we there yet?" and getting an answer only when you arrive | Legacy fallback when WebSockets are blocked |
| **SSE (Server-Sent Events)** | One-way Server → Client over HTTP | Listening to a radio broadcast | Live scores, stock tickers, LLM token streaming |
| **WebSockets** | Full-duplex Two-way (persistent TCP) | A phone call — both sides talk anytime | Chat apps, multiplayer games, collaborative docs |
| **gRPC** | Binary HTTP/2 RPC (Protobuf) | Shorthand telegraph between trained operators | Fast internal microservice-to-microservice calls |

**Rule of thumb:** Default to **HTTP/REST (or JSON)** for external APIs. Use **SSE** if only the server needs to stream updates. Use **WebSockets** when both client and server talk continuously. Use **gRPC** for high-throughput internal service calls where strict schemas matter.

---

## 2.3 Load Balancers

A **load balancer (LB)** sits in front of a fleet of servers and spreads incoming traffic across them so no single machine gets overwhelmed—and it stops sending traffic to dead servers using periodic **health checks**.

**Analogy:** The host at a busy restaurant who seats each arriving group at the table with the least-busy waiter.

### Layer 4 vs Layer 7

| Feature | L4 (Transport Layer) | L7 (Application Layer) |
|---------|----------------------|------------------------|
| Looks at | IP address & TCP/UDP port | Full HTTP headers, URL path, cookies, JSON |
| Speed | Blazing fast (minimal parsing) | Slightly slower (terminates TLS, reads HTTP) |
| Routing flexibility | Sends packets blindly to a server | Can route `/api` → API fleet, `/images` → image fleet |
| Examples | AWS NLB, IPVS | AWS ALB, NGINX, HAProxy, Envoy |

### Common Routing Algorithms

1. **Round Robin:** Server 1, 2, 3, 1, 2, 3… Simple; assumes all servers and requests are equal.
2. **Weighted Round Robin:** Bigger servers get more turns (e.g., 3x traffic to a 3x-larger box).
3. **Least Connections:** Route to whichever server has the fewest active requests right now. Great when some requests take 5 ms and others take 5 seconds.
4. **IP Hash / Consistent Hash:** Same client IP always lands on the same server (useful for sticky caches).

> **Important:** A single load balancer would itself be a SPOF! Production setups run **Active-Passive** or **Active-Active** pairs of load balancers behind DNS or a floating virtual IP.

---

## 2.4 Caching (CDN, Redis & Patterns)

Reading from memory (**RAM**) is roughly **100x faster** than reading from an SSD and **100,000x faster** than a spinning disk. A **cache** keeps copies of frequently accessed data in fast memory so you don't hit the database every single time.

**Analogy:** Keeping your most-used spices on the kitchen counter instead of driving to the grocery store every time you need salt.

### Where Caches Live

- **Browser / Client Cache:** Saved on the user's device (`Cache-Control` headers).
- **CDN (Content Delivery Network):** Edge servers around the world caching static images, videos, CSS/JS close to the user (e.g., Cloudflare, CloudFront).
- **Distributed In-Memory Cache:** Shared cluster like **Redis** or **Memcached** sitting between your app servers and database.

### 3 Essential Caching Patterns

```text
1. Cache-Aside (Lazy Loading) — most common
   App ──► Check Redis ──(hit)──► Return data
                  │ (miss)
                  ▼
               Query DB ──► Write to Redis (with TTL) ──► Return data

2. Write-Through
   App ──► Write to Redis ──(sync)──► Write to DB ──► Done
   (Fresh cache, slower writes)

3. Write-Back (Write-Behind)
   App ──► Write to Redis ──► Return OK immediately
                  └──(async batch)──► Flush to DB later
   (Fastest writes, RISK of data loss if Redis crashes before flush)
```

### Eviction Policies (When the Cache Is Full)

- **LRU (Least Recently Used):** Throw out the item nobody touched for the longest time. (Default choice.)
- **LFU (Least Frequently Used):** Throw out the item with the fewest total hits.
- **FIFO (First In, First Out):** Throw out the oldest item regardless of popularity.
- **TTL (Time To Live):** Expire every entry after e.g. 5 minutes so stale data eventually heals itself.

---

## 2.5 SQL vs NoSQL Databases

Choosing a database is like choosing between a **filing cabinet of strict spreadsheets (SQL)** and **flexible folders / index cards / sticky notes (NoSQL)**.

| Dimension | SQL (Relational) | NoSQL (Non-Relational) |
|-----------|------------------|------------------------|
| **Data Model** | Tables, rows, fixed schema | Document (JSON), Key-Value, Wide-Column, Graph |
| **Transactions** | Strong **ACID** guarantees (joins, rollbacks) | Often eventual consistency (single-row atomic) |
| **Scaling** | Great vertically; harder horizontally (sharding) | Designed for horizontal scale out of the box |
| **Best Fit** | Banking, orders, inventory, complex queries | User sessions, catalogs, time-series logs, feeds |
| **Examples** | PostgreSQL, MySQL, SQL Server | DynamoDB, MongoDB, Cassandra, Redis, Neo4j |

### The 4 NoSQL Families

1. **Key-Value** (`Redis`, `DynamoDB`): Instant `GET(key)` / `SET(key, value)`. Like a giant dictionary.
2. **Document** (`MongoDB`, `Firestore`): Stores self-contained JSON objects. Great when each product/article has different fields.
3. **Wide-Column** (`Cassandra`, `ScyllaDB`, `Bigtable`): Built for massive write volume and time-series scans across thousands of servers.
4. **Graph** (`Neo4j`): Built for deeply connected relationships (social graphs, fraud rings, recommendations).

> **Practical advice:** Start with **PostgreSQL** unless you have a specific, proven reason not to. Modern Postgres handles JSON, full-text search, geospatial data, and thousands of QPS with ease.

---

## 2.6 Database Indexes (Why Queries Go from 5s to 2ms)

Without an index, finding `email = 'ada@example.com'` in a 10-million-row table forces the database to do a **Full Table Scan**—reading every single page from start to finish.

**Analogy:** Finding a word in a 1,000-page textbook. Reading page 1 to 1,000 is a full scan; jumping to the alphabetical **index in the back** takes 2 seconds.

- **B-Tree Index (default in SQL):** Keeps keys sorted in a balanced tree. Supports exact lookups (`=`), range scans (`>`, `<`, `BETWEEN`), and sorting (`ORDER BY`) in `O(log n)` time.
- **Hash Index:** Uses a hash map for blazing `O(1)` exact-match lookups (`=`), but cannot do range queries or sorting.
- **LSM-Tree (Log-Structured Merge-Tree):** Used by Cassandra, RocksDB, ScyllaDB. Buffers writes in memory and flushes sorted files to disk sequentially—**incredibly fast for heavy writes**.

**The Catch (Write Amplification):** Every index speeds up reads while **slowing down writes**, because every `INSERT`/`UPDATE`/`DELETE` must update both the table and every index on it. Index only the columns you actually filter, join, or sort on.

---

## 2.7 Vertical vs Horizontal Scaling

- **Vertical Scaling (Scale Up):** Buy a bigger machine (more CPU, more RAM, faster NVMe SSD).  
  *Analogy:* Replacing a delivery bicycle with a cargo truck.  
  *Pros:* Zero code changes. *Cons:* Hard hardware ceiling, expensive at the top end, still a SPOF.
- **Horizontal Scaling (Scale Out):** Add more machines running the same software behind a load balancer.  
  *Analogy:* Hiring 20 delivery vans instead of buying one giant truck.  
  *Pros:* Virtually unlimited scale + fault tolerance. *Cons:* App must be **stateless** (don't store user sessions in local server RAM—put them in Redis or JWTs!).

---

## 2.8 Read Replicas

In most web apps, **reads outnumber writes by 10:1 to 100:1**. Putting read-only copies of your database beside the primary lets you scale reads effortlessly.

```text
                Writes (INSERT/UPDATE)
[ App Server ] ────────────────────────► [ Primary DB ]
      │                                        │
      │ Reads (SELECT)                         │ Replication log (async)
      ├────────────────────────────────► [ Read Replica 1 ]
      └────────────────────────────────► [ Read Replica 2 ]
```

- **Trade-off (Replication Lag):** Because replication is usually **asynchronous**, a user might update their profile picture, refresh 50 ms later, hit Read Replica 2, and briefly see the old photo.  
- **Fix:** For "read-your-own-writes" flows (like editing a profile or posting a comment), route that user's reads to the **Primary DB** for a few seconds after their write.

---

## 2.9 Back-of-the-Envelope Capacity Math (Step-by-Step Tutorial)

You don't need exact digits—you need the right **order of magnitude** (is this 10 GB or 10 TB? 50 QPS or 50,000 QPS?).

### Cheat Sheet: Numbers Every Engineer Memorizes

**Time:**
- 1 day = `86,400 seconds` ≈ **100,000 seconds (`10^5 s`)** for quick mental math!
- 1 month ≈ `2.5 × 10^6 s`
- 1 year ≈ `3.15 × 10^7 s`

**Powers of 2 & Storage:**
- `1 KB` ≈ `10^3` bytes (a short tweet or JSON object)
- `1 MB` ≈ `10^6` bytes (a compressed photo)
- `1 GB` ≈ `10^9` bytes (a few hundred photos)
- `1 TB` ≈ `10^12` bytes (1 million 1 MB photos)
- `1 PB` ≈ `10^15` bytes (1,000 TB)

**Latency Reference (Order of Magnitude):**
- L1 CPU cache / RAM read: `~1 ns – 100 ns`
- Redis / same-datacenter network call: `~0.5 – 1 ms`
- SSD random read: `~0.1 – 1 ms`
- Cross-country network round trip: `~50 – 150 ms`

### Worked Example: A Microblog App (Twitter-Lite)

**Given:**
- `100 million` Daily Active Users (DAU)
- Each user posts `0.5` tweets/day on average, reads `20` timelines/day
- Average tweet metadata + text = `500 bytes`; 10% have a `1 MB` image

**Step 1: Write QPS**
- Total writes/day = `100M × 0.5 = 50M tweets/day`
- Average Write QPS = `50,000,000 / 100,000 s` = **500 QPS**
- Peak Write QPS (assume 3x average) ≈ **1,500 QPS**

**Step 2: Read QPS**
- Total reads/day = `100M × 20 = 2,000M = 2B timeline reads/day`
- Average Read QPS = `2,000,000,000 / 100,000 s` = **20,000 QPS**
- Peak Read QPS (3x average) ≈ **60,000 QPS**

**Step 3: Storage per Day & Over 5 Years**
- Text/metadata/day = `50M × 500 bytes` = `25 GB/day`
- Images/day = `50M × 10% × 1 MB` = `5M × 1 MB` = `5 TB/day`
- Total/day ≈ **5 TB/day**
- Over 5 years (`5 × 365 ≈ 1,825 days`) ≈ `1,825 × 5 TB` ≈ **9.1 PB** (round to **10 PB** with headroom)

**Step 4: Incoming Bandwidth**
- `5 TB/day ÷ 100,000 s` = `50 MB/s` = **400 Mbps** average (**1.2 Gbps** peak).

Notice how calm and effortless that math becomes when you round 86,400 → `10^5`!

---

# Module 3: Intermediate Builder

Once a single database and a Redis cache stop keeping up, you enter **distributed systems territory**. Module 3 gives you the core building blocks for scaling writes, decoupling slow work, and protecting your cluster.

## 3.1 Consistent Hashing & Virtual Nodes

**The Problem:** Suppose you have `N = 4` cache servers and route keys using `hash(key) % 4`. When Server 3 crashes (or you add Server 5), `N` changes—so **nearly 75%–80% of all keys suddenly map to the wrong server**. Your cache hit rate collapses to zero and your database melts.

**The Analogy:** Imagine arranging your servers in a **clock face (a ring from `0` to `2^32 - 1`)**. Both servers and keys are hashed onto points on the circle. To store or find a key, walk **clockwise** until you hit the first server.

```text
                 [ Server A @ 0° ]
                   /           \
           key_4 •               • key_1  (walks clockwise → Server B)
                /                 \
  [ Server D @ 270° ]         [ Server B @ 90° ]
                \                 /
           key_3 •               • key_2
                   \           /
                 [ Server C @ 180° ]
```

**Why it's magic:** When Server B disappears, *only* `key_1` walks farther clockwise to Server C. Keys belonging to A, C, and D don't move at all! On average, only **`K / N`** keys are remapped instead of almost all of them.

**Virtual Nodes (Vnodes):** With only 4 physical servers, random hashing can leave huge uneven arcs (one server gets 60% of the ring). Solution: place **100–200 virtual copies** of each physical server (`ServerA#1`, `ServerA#2`, …) around the ring. Traffic balances evenly, and bigger machines can simply get more virtual nodes.

---

## 3.2 Database Sharding (Horizontal Partitioning)

When a single primary database can no longer hold all your data or handle all your writes, you split the table across **multiple independent database servers called shards**.

**Analogy:** Instead of one giant phonebook with 100 million names, you split it into 26 thin volumes: A, B, C, …, Z.

### Choosing a Good Shard Key (The Most Important Decision)

| Strategy | Example Shard Key | Strength | Weakness |
|----------|-------------------|----------|----------|
| **Range-based** | `created_at` (Jan, Feb, Mar) | Great for range scans | Hot shard! Everyone writes to *today's* shard |
| **Hash-based** | `hash(user_id) % N` | Even distribution of data & writes | Hard to do cross-user range queries; resharding hurts |
| **Directory-based** | Lookup table `tenant_id → shard_id` | Flexible; can move VIP tenants to dedicated shards | Extra lookup hop (cache it!) |

### The 3 Hard Problems of Sharding
1. **Hot Shards (Celebrity Problem):** If Justin Bieber has 100M followers and lives on Shard 7, Shard 7 catches fire while Shards 1–6 sleep. (Mitigation: split hot keys with a random suffix or cache aggressively.)
2. **Cross-Shard Joins:** Joining `orders` on Shard 2 with `users` on Shard 5 is slow and painful. (Mitigation: denormalize data or join in application code.)
3. **Distributed Transactions:** Atomic updates across two shards require two-phase commit (slow) or Sagas (Module 4).

---

## 3.3 Async Queues & Pub/Sub (Kafka vs SQS)

**The Problem:** A user uploads a video. Generating thumbnails, scanning for malware, and sending emails takes 20 seconds. If the API waits, the user stares at a spinner and times out.

**The Solution:** Drop a tiny job message onto a **queue**, return `202 Accepted` in 20 ms, and let background **workers** chew through the work at their own pace.

```text
  API Server ──► [ Queue / Broker ] ──► Worker 1 (thumbnail)
                                    ──► Worker 2 (transcode)
                                    ──► Worker 3 (email)
```

### Work Queue (SQS / RabbitMQ) vs Event Log / Pub-Sub (Kafka)

| Feature | Point-to-Point Queue (e.g., AWS SQS) | Distributed Log / Pub-Sub (e.g., Kafka) |
|---------|--------------------------------------|------------------------------------------|
| **Delivery model** | One consumer processes and **deletes** each message | Multiple independent consumer groups read the **same** event stream |
| **Replayability** | Gone once acknowledged | Retained for days/weeks; new services can **replay from offset 0** |
| **Ordering** | Best-effort (FIFO queues have lower throughput) | Strict ordering **within a partition** |
| **Best use case** | Background jobs (emails, PDF generation, webhooks) | Event streaming, analytics, CDC, audit logs, high-volume pipelines |

> **Always design idempotent consumers!** Network blips mean most queues guarantee **at-least-once** delivery. Processing the same `"charge_order_42"` message twice must NOT charge the user twice (use an idempotency key / unique constraint).

---

## 3.4 Rate Limiting Algorithms

A **rate limiter** acts as a bouncer at the door, capping how many requests a user, IP, or API key can make (e.g., `100 req / minute`) to stop abuse, bots, and accidental infinite loops.

1. **Token Bucket (Most popular — AWS, Stripe):** A bucket holds `B` tokens and refills at `R` tokens/second. Each request takes 1 token; empty bucket = `HTTP 429 Too Many Requests`. *Allows short bursts while enforcing a smooth average.*
2. **Leaky Bucket:** Requests enter a queue and drain out at a fixed constant rate. Smooths spikes, good for protecting fragile downstream systems.
3. **Fixed Window Counter:** Count requests in `12:00–12:01`. Simple, but has a **boundary burst bug** (100 req at `12:00:59` + 100 req at `12:01:01` = 200 req in 2 seconds!).
4. **Sliding Window Log / Counter:** Tracks timestamps (or weights the previous + current window) to eliminate the boundary spike.

At scale, run rate-limit counters inside **Redis** using an atomic **Lua script** so concurrent app servers don't suffer race conditions.

---

## 3.5 Distributed Unique IDs (Snowflake & UUIDv7)

With a single database, `AUTO_INCREMENT` works great (`1, 2, 3...`). With 16 sharded databases, two shards would both generate `id = 42`!

| Approach | Bits | Roughly Time-Sorted? | Needs Coordination? | Trade-Off |
|----------|------|----------------------|---------------------|-----------|
| **UUIDv4** (random) | 128 | **No** | No | Causes random B-Tree index fragmentation & slower inserts |
| **UUIDv7** (timestamp + random) | 128 | **Yes** | No | Modern best default! Great index locality, zero coordination |
| **Twitter Snowflake** | 64 | **Yes** | Minimal (unique worker ID) | Tiny 8-byte integer, ideal for URLs & huge indexes |

### Anatomy of a 64-bit Snowflake ID

```text
+---+-------------------------------------------+----------+--------------+
| 0 |         41-bit Timestamp (ms)             | 10-bit   |   12-bit     |
|   |   (lasts ~69 years from custom epoch)     | WorkerID |  Sequence #  |
+---+-------------------------------------------+----------+--------------+
  1                     41                          10            12      = 64 bits
```

One worker can generate up to **`2^12 = 4,096` unique IDs per millisecond** (over 4 million/sec/node) without talking to any central database.

---

## 3.6 Blob Storage & CDNs

**Never store photos, PDFs, or videos inside your SQL database.** It bloats backups, wastes expensive RAM/IOPS, and slows down every query.

Instead:
1. Store the **binary file** in Object/Blob Storage (**Amazon S3**, **GCS**, **Cloudflare R2**) — cheap, durable (`99.999999999%` = 11 nines).
2. Store only the **URL / object key and metadata** (owner, size, content type) in your database.
3. Put a **CDN** in front so users in Tokyo download from an edge server in Tokyo instead of crossing the Pacific to Virginia.

**Pro Pattern — Presigned URLs:** Don't proxy a 200 MB video through your app servers! Let the app server hand the client a short-lived **Presigned Upload URL**, so the client uploads **directly to S3**, then notifies your API when done.

---

## 3.7 Search Engines (Inverted Index & Elasticsearch)

Running `SELECT * FROM articles WHERE body LIKE '%distributed%'` on 50 million rows forces a full table scan because a B-Tree index only works on prefixes (`'dist%'`), not substrings.

**How Search Works — The Inverted Index:** Just like the index in the back of a textbook, it flips the mapping from `doc → words` to `word → [list of doc IDs]`.

```text
Doc 1: "system design basics"
Doc 2: "basics of distributed system"

Inverted Index:
  "basics"      ──► [Doc 1, Doc 2]
  "design"      ──► [Doc 1]
  "distributed" ──► [Doc 2]
  "system"      ──► [Doc 1, Doc 2]
```

**Elasticsearch / OpenSearch** stores inverted indexes across shards, supports typos (**fuzzy matching**), word stemming (`running` → `run`), and relevance ranking (**BM25**). Keep your **primary SQL/NoSQL DB as the source of truth** and sync updates asynchronously to Elasticsearch via a queue or CDC pipeline.

---

## 3.8 Observability (Logs, Metrics, Traces)

You cannot fix what you cannot see. Observability rests on **three pillars**:

1. **Metrics (Numbers over time):** CPU %, p99 latency, error rate, QPS (e.g., Prometheus + Grafana). Great for **dashboards and alerting**.
2. **Logs (Timestamped text/JSON events):** `"payment_failed order=42 reason=insufficient_funds"` (e.g., ELK, Loki). Great for **debugging specific failures**.
3. **Traces (Follow one request across services):** Attach a single `trace_id` header so you can see that a 2-second API call spent 10 ms in Auth, 15 ms in Orders, and 1,975 ms waiting on Inventory (e.g., OpenTelemetry + Jaeger).

Use the **RED Method** for every service: **R**ate (req/s), **E**rrors (failed req/s), **D**uration (p50/p95/p99 latency).

---

# Module 4: Advanced Mastery

## 4.1 CAP & PACELC Theorems

When a network cable gets cut between two datacenters (**Partition, P**), a distributed datastore must make an impossible choice:

- **CP (Consistency over Availability):** Refuse to answer (return error) on the isolated side rather than serve stale data. *(Banks, inventory, distributed locks: etcd, ZooKeeper, Spanner.)*
- **AP (Availability over Consistency):** Keep answering on both sides even if data temporarily disagrees; reconcile later. *(Social likes, shopping carts, DNS: Cassandra, DynamoDB default.)*

> **The network IS reliable? No!** Because partitions always happen eventually, "CA" is a myth for distributed systems across multiple nodes. The real choice during a partition is **CP vs AP**.

**PACELC extends CAP to normal days too:**
- **P**artition: choose **A**vailability or **C**onsistency.
- **E**lse (normal operation, no partition): choose **L**atency (don't wait for replicas) or **C**onsistency (wait for replicas to confirm).

For example, **DynamoDB** is **PA/EL** by default (prefers availability during partitions, low latency during normal operation), while **Google Spanner** is **PC/EC** (always prefers strict consistency).

---

## 4.2 Consensus & Raft

How do 5 servers agree on *"who is the leader?"* and *"what is the exact order of writes?"* even when 2 of them crash? **Consensus algorithms** like **Raft** solve this using **quorum voting** (`majority = floor(N/2) + 1`; e.g., 3 out of 5).

Every Raft node is in one of three states: **Follower**, **Candidate**, or **Leader**.

1. **Leader Election:** All nodes start as Followers waiting for a heartbeat from the Leader. If a Follower times out, it becomes a Candidate, increments its **term number**, votes for itself, and asks peers for votes. First to reach a majority becomes the **Leader**.
2. **Log Replication:** All client writes go to the Leader. The Leader appends the entry to its log and sends it to Followers. Once a **majority** confirm they wrote it safely, the Leader **commits** the entry and replies `OK` to the client.
3. **Split-Brain Prevention:** Even if a network splits 5 nodes into `[2]` and `[3]`, only the `[3]` side has a majority (`≥ 3`). The `[2]` side can never elect a new leader or commit writes!

---

## 4.3 Distributed Locks & Fencing Tokens

Sometimes you need *at most one worker* to run a task at a time (e.g., running a midnight billing job). A Redis lock (`SET lock_key unique_id NX PX 30000`) sets a key only if it doesn't exist, with a 30-second lease so a dead worker doesn't hold the lock forever.

**The Subtle Bug:** What if Worker A acquires the lock, pauses for 40 seconds due to a **GC stop-the-world pause**, the lock expires, Worker B acquires the lock, and then Worker A wakes up and writes stale data thinking it still owns the lock?

```text
Worker A: acquires lock (token=33) ──[GC pause 40s]──────────────► writes with token=33 (REJECTED! 33 < 34)
Worker B:                              acquires lock (token=34) ──► writes with token=34 (ACCEPTED)
```

**The Fix — Fencing Tokens:** Have the lock service (e.g., ZooKeeper/etcd) hand out a **monotonically increasing number** (`33`, `34`, `35`...) with every lock acquisition. The storage layer remembers the highest token it has seen and **rejects any write with a smaller token**.

---

## 4.4 Sagas & the Transactional Outbox Pattern

### The Saga Pattern (Distributed Workflows Without 2PC)
In microservices, placing an order spans **Order → Payment → Inventory → Shipping**, each with its own database. A **Saga** breaks this into a chain of local transactions. If step 3 fails, it runs **compensating transactions** backward (refund payment, cancel order).

- **Choreography:** Services emit events (`OrderCreated` → Payment reacts → emits `PaymentCharged` → Inventory reacts). Decoupled, great for simple flows (2–4 steps).
- **Orchestration:** One central **Saga Coordinator** explicitly tells each service what to do next and handles retries/rollbacks. Much easier to debug for complex flows (5+ steps).

### The Transactional Outbox Pattern (Solving Dual Writes)
**Classic Bug:** Your service does `db.save(order)` and then `kafka.publish("OrderCreated")`. If the server crashes between line 1 and line 2, the order exists in Postgres, **but no event was ever sent!**

**Solution:** Write **both** the order row *and* an event row into an `outbox` table inside the **exact same SQL database transaction**. A separate relay process (or CDC tool like Debezium) reads unpublished rows from `outbox`, publishes them to Kafka, and marks them sent. Zero lost events!

---

## 4.5 Multi-Region: Active-Active vs Active-Passive

To survive an entire datacenter or region outage (and keep latency low for global users), you deploy to multiple geographic regions (e.g., `us-east`, `eu-west`, `ap-south`).

| Dimension | Active-Passive (Standby) | Active-Active (Multi-Primary) |
|-----------|--------------------------|-------------------------------|
| **Traffic** | 100% goes to Primary region; Secondary waits | Users routed to **nearest** live region |
| **User latency** | High for distant users | Low globally |
| **Write conflicts** | None (single writer) | **Hard!** Two regions can edit the same record at once |
| **Failover** | Minutes (promote DB + flip DNS) | Seconds (health check drops bad region) |
| **Cost & Complexity** | Moderate | High |

Know two key disaster-recovery metrics:
- **RPO (Recovery Point Objective):** Maximum acceptable **data loss** measured in time (e.g., "we can afford to lose at most 5 minutes of writes").
- **RTO (Recovery Time Objective):** Maximum acceptable **downtime** before the system is back online (e.g., "must recover within 15 minutes").

---

## 4.6 Hot-Key & Thundering-Herd Defenses

1. **Cache Stampede / Thundering Herd:** A super-popular cache key expires at `12:00:00`. Instantly, 10,000 concurrent requests miss Redis and **all slam the database at the same time**.
   - *Fix A — Request Coalescing (Singleflight):* Only **1** request queries the DB; the other 9,999 wait for its result.
   - *Fix B — Jittered TTLs:* Add random seconds (`TTL = 300s + rand(0, 60s)`) so keys don't all expire on the same second.
   - *Fix C — Early Background Refresh:* Recompute popular keys asynchronously *before* they expire.
2. **Cache Penetration:** Attackers query nonexistent IDs (`GET /user/999999999`). Every request misses Redis AND hits the DB.
   - *Fix:* Cache `"NOT_FOUND"` briefly (short TTL) OR check a **Bloom Filter** first.
3. **Hot Key:** One viral celebrity post overwhelms a single Redis shard.
   - *Fix:* Add a tiny **in-process local cache (L1)** on app servers (e.g., 5-second TTL) or replicate the hot key across shards (`post:123#0`..`post:123#9`).

---

## 4.7 Probabilistic Data Structures

When exact answers take gigabytes of RAM, **probabilistic structures** give 99% accurate answers in **kilobytes**:

- **Bloom Filter ("Definitely NO" or "Probably YES"):** A compact bit array with multiple hash functions. Zero false negatives, tiny false-positive rate. *Use cases:* Checking if a username is taken, avoiding DB lookups for nonexistent keys, blocking malicious URLs.
- **HyperLogLog (HLL):** Counts **unique items** (cardinality) like "unique visitors this month" using only **12 KB of memory** with ~0.8% error—even for *billions* of users! (`PFADD`, `PFCOUNT` in Redis.)
- **Count-Min Sketch:** Estimates the **frequency** of heavy hitters (e.g., "top 100 trending hashtags") in fixed sub-linear memory.

---

## 4.8 Low-Level Design (SOLID + Essential Design Patterns)

High-level design draws the boxes across machines; **Low-Level Design (LLD)** structures the classes and interfaces *inside* each box so the code stays clean and extensible.

### The SOLID Principles (in One Line Each)
- **S — Single Responsibility:** A class should have only **one reason to change**.
- **O — Open/Closed:** Open for **extension**, closed for **modification** (add new behavior via new classes, not giant `if/else` chains).
- **L — Liskov Substitution:** Any subclass must work wherever its parent class is expected without surprising errors.
- **I — Interface Segregation:** Prefer several small, focused interfaces over one bloated "god interface."
- **D — Dependency Inversion:** Depend on abstractions (interfaces), not concrete implementations (makes testing & swapping trivial).

### 5 Design Patterns You'll Actually Use Every Week

| Pattern | Plain-English Purpose | Classic Example |
|---------|-----------------------|-----------------|
| **Strategy** | Swap algorithms at runtime without changing caller code | Payment methods: `CreditCard`, `PayPal`, `UPI` |
| **Factory** | Centralize object creation so callers don't use `new` everywhere | `NotificationFactory.create("email" \| "sms" \| "push")` |
| **Observer** | Notify many listeners automatically when state changes | Event listeners, pub/sub hooks, UI reactivity |
| **Adapter** | Wrap an incompatible third-party API to match your interface | Wrapping Stripe/Adyen behind a unified `PaymentGateway` |
| **Decorator** | Layer extra behavior (logging, caching, retries) around an object | `RetryingHttpClient(LoggingHttpClient(BaseClient))` |

---

# Module 5: 3 Progressive Guided Design Labs

Now we put every concept together in three complete, step-by-step designs—ordered from **Beginner → Intermediate → Advanced**.

## Lab 1 (Beginner): URL Shortener / Pastebin (`tiny.url`)

### Step 1: Requirements
- **Functional:**
  1. Given a long URL (or text paste), return a short link (e.g., `https://tiny.url/aB3k9X2`).
  2. Visiting the short link redirects to the original long URL (or shows the paste).
  3. Optional custom alias and expiration date.
- **Non-Functional:** Low latency redirects (`< 20 ms`), high availability (`99.99%`), read-heavy (`100:1`).

### Step 2: Back-of-the-Envelope Math
- **Scale:** `100M` new short URLs/month ≈ `100M / 2.5M s` = **40 writes/sec** (peak ~120/s).
- **Reads:** 100:1 ratio = **4,000 reads/sec** (peak ~12,000/s).
- **Short Code Length (Base62: `a-z, A-Z, 0-9`):**
  - `62^6` ≈ 56.8 billion unique links.
  - `62^7` ≈ **3.5 trillion** unique links (easily lasts decades!).
- **Storage (5 years):** `100M × 12 × 5 = 6B` URLs × `500 bytes` ≈ **3 TB** (fits comfortably in a modest DB or sharded Postgres).

### Step 3: API & Database Schema
- `POST /api/v1/urls` → `{ longUrl, customAlias?, expiresAt? }` → returns `201 { shortUrl }`.
- `GET /{shortCode}` → `302 Found` (`Location: <longUrl>`). *(Why `302` instead of `301`? A `301` is cached permanently by browsers, so we lose click analytics! Use `301` only if you don't need analytics.)*

```sql
CREATE TABLE urls (
  short_code  VARCHAR(10) PRIMARY KEY,   -- indexed automatically!
  long_url    TEXT NOT NULL,
  user_id     BIGINT,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  expires_at  TIMESTAMPTZ
);
```

### Step 4: How to Generate Unique Short Codes
- **Option A — Hash + Truncate:** `MD5/SHA256(longUrl)` → take first 7 Base62 chars. *Issue:* Collisions require checking the DB and retrying.
- **Option B — Unique ID → Base62 Encode (Recommended):** Generate a unique 64-bit ID (via Snowflake or a pre-allocated **Key Generation Service / KGS** range per server like `1M..2M`) and convert the number to Base62. **Zero collisions, zero extra DB lookup!**

### Step 5: Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer]
    LB --> API[Shortener API]
    API --> R[(Redis Cache - hot URLs)]
    API --> DB[(Postgres / DynamoDB)]
    API --> KGS[ID Range / KGS]
    API -.-> Q[[Click Event Queue]]
    Q -.-> A[Analytics Worker]
```

**Trade-Offs:**
- Cache the top 20% of URLs (Pareto rule: 80% of redirects hit 20% of links) in Redis for sub-millisecond redirects.
- Store large Pastebin text bodies (e.g., 10 MB) in **S3**, keeping only the object key in SQL.

---

## Lab 2 (Intermediate): Instagram-Style Photo Feed

### Step 1: Requirements
- Users can upload photos with captions, follow/unfollow other users, and scroll a **chronological home feed** of posts from people they follow.
- **Non-Functional:** Fast feed load (`< 200 ms`), eventual consistency is totally fine for feeds (a 2-second delay before a friend sees your photo is invisible to users).

### Step 2: Capacity Math
- `500M` DAU, `20M` photos uploaded/day (~`200` uploads/s, peak ~600/s).
- Average photo (resized to 1080p) = `500 KB` → `20M × 500 KB` = **10 TB/day** (~`3.6 PB/year`).
- Feed reads: `500M × 10` = `5B` reads/day = **50,000 reads/sec** (peak ~150,000/s).

### Step 3: Core Schema
- `users(user_id PK, username, bio, avatar_url, created_at)`
- `posts(post_id PK [Snowflake], user_id, image_url, caption, created_at)` — indexed on `(user_id, created_at DESC)`.
- `follows(follower_id, followee_id, created_at, PRIMARY KEY (follower_id, followee_id))`

### Step 4: The Heart of the Design — Fan-Out Strategy

| Approach | How It Works | Pros | Cons |
|----------|--------------|------|------|
| **Fan-Out on Write (Push)** | When Alice posts, a worker immediately pushes `post_id` into the Redis feed inbox of every follower | Feed reads are **O(1)** instant! | Disastrous if a **celebrity** (50M followers) posts — 50M writes for 1 photo! |
| **Fan-Out on Read (Pull)** | When Bob opens the app, query recent posts from everyone Bob follows and merge them | Zero wasted work for inactive users or celebrities | Slow reads under high load |
| **Hybrid (Used by Instagram & X)** | **Push** for normal users (`< 10k` followers). **Pull** at read time for celebrities (`> 10k` followers), then merge the two lists! | Fast reads **AND** zero celebrity write storms | Slightly more complex feed-merging logic |

### Step 5: Architecture Diagram

```mermaid
flowchart LR
    U[Mobile App] -->|1. Presigned URL| S3[(Object Storage)]
    S3 --> CDN[Global CDN]
    U -->|2. Create post / Read feed| LB[Load Balancer]
    LB --> PS[Post Service]
    LB --> FS[Feed Service]
    PS --> DB[(Post & Follow DB)]
    PS -.-> Q[[PostCreated Queue]]
    Q -.-> FW[Fan-Out Worker]
    FW --> FC[(Redis Feed Cache)]
    FS --> FC
    FS --> DB
```

**Trade-Offs:**
- Pre-generate thumbnails (small/medium/large) asynchronously in a background worker via queue so mobile clients download the right resolution fast.
- Store only **post IDs** in Redis feed lists (cap at e.g. last 500 IDs per active user), then hydrate full post metadata from a separate `post_cache` in one batch `MGET`.

---

## Lab 3 (Advanced): Real-Time Chat App (WhatsApp / Slack-Lite)

### Step 1: Requirements
- 1-on-1 and small group messaging (`≤ 500` members), real-time delivery, online/last-seen presence, sent/delivered/read receipts, message history, and offline push notifications.
- **Non-Functional:** Low delivery latency (`< 200 ms`), **zero lost messages**, strict per-chat message ordering.

### Step 2: Capacity Math
- `500M` DAU, each sends `40` messages/day = `20B` messages/day ≈ **200,000 writes/sec** (peak ~600,000/s).
- Average message = `200 bytes` → `20B × 200 B` = **4 TB/day** (~`1.5 PB/year` text only).
- Concurrent online WebSocket connections at peak ≈ `100M`. If 1 gateway server holds `100k` open sockets, we need **`~1,000` stateful Chat Gateway servers**.

### Step 3: Why WebSockets & Stateful Gateways?
HTTP polling wastes massive bandwidth. Each online client holds **one persistent WebSocket** open to a **Chat Gateway**. A tiny **Session Registry (Redis)** maps `user_id → gateway_server_id`.

### Step 4: Message Flow & Storage
1. Alice sends `{ chat_id, client_msg_id, text }` over her WebSocket to Gateway A.
2. Gateway A forwards to **Chat Service**, which assigns a **time-ordered Snowflake `msg_id`** (guarantees chronological ordering inside `chat_id`!) and writes to a write-heavy NoSQL store (**Cassandra / ScyllaDB** partitioned by `chat_id`, clustered by `msg_id`).
   - *Idempotency:* Unique `(chat_id, client_msg_id)` stops duplicate messages when mobile networks retry!
3. Chat Service checks Redis for Bob's gateway:
   - If **online** (on Gateway B): route message to Gateway B → pushed over Bob's WebSocket → Bob ACKs `delivered` → Alice gets `✓✓`.
   - If **offline**: publish to **Push Notification Service** (APNs / FCM) and wait for Bob to sync `WHERE msg_id > last_synced_id` when he reconnects.

### Step 5: Architecture Diagram

```mermaid
flowchart LR
    A[Alice] <-->|WebSocket| GW1[Chat Gateway 1]
    B[Bob] <-->|WebSocket| GW2[Chat Gateway 2]
    GW1 <--> CS[Chat Service]
    GW2 <--> CS
    CS --> REG[(Redis: user → gateway)]
    CS --> MSG[(Cassandra: Messages)]
    CS -.-> PN[Push Service: APNs / FCM]
    CS <--> PR[Presence Service + Heartbeats]
```

**Trade-Offs:**
- **Group chats (`≤ 500` members):** Small fan-out works cleanly (copy `msg_id` to each member's sync inbox or route directly to online member gateways). For huge channels (100k+ members), switch to a **pull/pub-sub** model where subscribers read from the channel's ordered log.
- **Presence storm defense:** Don't broadcast "Alice is online" to 500 friends every 5 seconds! Use heartbeats (`last_seen` TTL in Redis) and **lazy-fetch** presence only for chats currently visible on screen, with a small 10-second throttle.

---

# Module 6: 10 Practice Exercises (With Complete Worked Solutions)

Try each problem on paper for 15–30 minutes before reading the solution below it!

### Exercise 1: Design a View Counter for a Video Platform
**Prompt:** Count views on videos with up to 100,000 views/sec on viral launches without melting the SQL database.  
**Worked Solution:** Never run `UPDATE videos SET views = views + 1` directly per request (row lock contention destroys throughput!). Instead, push view events into **Kafka** (or increment sharded in-memory counters in Redis: `vid:99#0..#15`). Every 10 seconds, a background aggregator sums the shards and performs **one batched SQL update** (`views = views + 4821`). *Deduplication:* use a short-TTL Redis key or HyperLogLog per `(video_id, user_id_or_ip)` to ignore rapid refreshes.

### Exercise 2: Design an Autocomplete (Typeahead) Search Box
**Prompt:** As a user types `"sys"`, return the top 5 most popular matching queries in `< 50 ms`.  
**Worked Solution:** Use a **Trie (Prefix Tree)** where each node caches its **top 5 suggestions** precomputed offline from aggregated search logs (MapReduce/Spark job every hour). Serve the read-only Trie from **in-memory servers** partitioned by first 1–2 characters (`aa–am`, etc.). Add client-side **debouncing** (150 ms) and HTTP/CDN caching for popular short prefixes like `"a"`, `"we"`, `"how"`.

### Exercise 3: Design a Distributed Rate Limiter for a Public API
**Prompt:** Enforce `100 req/min` per API key across 50 API gateway servers with minimal latency.  
**Worked Solution:** Place the rate limiter as middleware in the **API Gateway** backed by a sharded **Redis** cluster. Use **Token Bucket** or **Sliding Window Counter** implemented inside a single atomic **Redis Lua script** (avoids race conditions between read-modify-write). Return `HTTP 429` with `Retry-After` and `X-RateLimit-Remaining` headers. *Resilience:* Fail **open** (allow traffic) or fall back to a local in-memory cap if Redis is briefly unreachable, so an auxiliary store never causes a full outage.

### Exercise 4: Design a Ticket Booking System (Prevent Double-Booking)
**Prompt:** 50,000 users click "Buy Seat A12" at the exact same second for a concert. Guarantee **only one person** gets the seat.  
**Worked Solution:** Hold seats in a **strong-consistency SQL database** (Postgres) with status `AVAILABLE | HELD | SOLD` and `hold_expires_at`. When Alice clicks Seat A12, run an atomic conditional update (or `SELECT ... FOR UPDATE`):
```sql
UPDATE seats SET status = 'HELD', held_by = :uid, hold_expires_at = NOW() + INTERVAL '5 minutes'
WHERE seat_id = :id AND (status = 'AVAILABLE' OR hold_expires_at < NOW());
```
Check `rows_affected == 1`. Only the winner proceeds to payment. If she doesn't pay in 5 minutes, the seat automatically becomes bookable again. Use a **Virtual Waiting Room (queue)** in front of checkout during massive drops so the DB only serves a safe rate.

### Exercise 5: Design a Web Crawler
**Prompt:** Crawl 1 billion web pages respectfully without getting stuck in infinite loops or crashing small sites.  
**Worked Solution:** Core components: (1) **URL Frontier** (priority + politeness queues—one queue per domain so we wait e.g. 1s between hits to the same site and obey `robots.txt`), (2) **Fetcher workers** with DNS caching, (3) **Content Parser & Link Extractor**, (4) **Deduplication** using a **Bloom Filter** for visited URLs and **SimHash / content checksum** to skip duplicate mirror pages, (5) **Blob Storage** for raw HTML.

### Exercise 6: Design a Notification System (Email, SMS, Push)
**Prompt:** Send 10M notifications/day across Email, SMS, and Mobile Push reliably with retries and user preferences.  
**Worked Solution:** An API accepts notification requests, checks **user opt-in/quiet-hours preferences** and rate caps (don't spam a user with 20 pushes/min!), then publishes to **separate queues per channel** (`email_q`, `sms_q`, `push_q`). Separate worker pools call third-party providers (SendGrid, Twilio, FCM/APNs). Separating queues isolates failures—if the SMS provider slows down, emails keep flying! Failed jobs retry with **exponential backoff** and land in a **Dead Letter Queue (DLQ)** for inspection. Use an `idempotency_key` so retries never send the same OTP or receipt twice.

### Exercise 7: Design a Leaderboard (Top 100 Players + My Rank)
**Prompt:** 10M active game players; show the global Top 100 and any user's exact rank in `< 10 ms`.  
**Worked Solution:** Use **Redis Sorted Sets (`ZSET`)**, which are backed by a skip list + hash table:
- Update score: `ZADD leaderboard 1450 "player_42"` — **`O(log N)`**.
- Top 100: `ZREVRANGE leaderboard 0 99 WITHSCORES` — **`O(log N + 100)`**.
- My rank: `ZREVRANK leaderboard "player_42"` — **`O(log N)`**.
Persist authoritative match history in Postgres so the Redis ZSET can always be rebuilt if needed.

### Exercise 8: Design a Distributed Job Scheduler (Cron-as-a-Service)
**Prompt:** Let users schedule 1 million jobs ("run report at 09:00 UTC daily") with at-least-once execution and no missed jobs.  
**Worked Solution:** Store job definitions and `next_run_at` in SQL indexed on `(status, next_run_at)`. A small cluster of **Scheduler Pollers** uses `SELECT ... FOR UPDATE SKIP LOCKED` to safely grab due jobs in batches across multiple pollers without duplicates. Pollers enqueue job payloads into **Kafka / SQS**. Stateless **Workers** execute jobs idempotently, update `last_run_at`, and compute the next `next_run_at`. If a worker crashes mid-job, the queue visibility timeout automatically re-delivers it.

### Exercise 9: Design Nearby Places Search ("Coffee within 2 km")
**Prompt:** Given `(lat, lon)` and radius `2 km`, return the nearest open cafes quickly across 10M businesses worldwide.  
**Worked Solution:** A normal SQL index on `(lat, lon)` is slow for 2D radius queries. Convert 2D coordinates into a 1D spatial prefix using **Geohash** (or Uber's **H3** hexagonal grid, or **PostGIS R-Tree**). Store `geohash` indexed in Postgres/Elasticsearch. To search within 2 km, compute the user's Geohash cell **plus its 8 neighboring cells** (handles border cases!), fetch candidate places in those 9 cells, then filter by exact Haversine distance. Cache popular city-center tiles in Redis.

### Exercise 10: Design a Payment Processing Ledger
**Prompt:** Handle credit card charges safely so a network timeout NEVER double-charges a customer and every penny is auditable.  
**Worked Solution:** Three ironclad rules:
1. **Idempotency Keys:** Client sends `Idempotency-Key: uuid` on `POST /payments`. Store it with a unique DB constraint; retries return the original stored result instead of charging Stripe again.
2. **Double-Entry Ledger (Append-Only):** Never overwrite `balance = 50`. Record immutable journal entries (`DEBIT user_wallet $50`, `CREDIT merchant_wallet $50`) inside a single ACID SQL transaction. Sum entries for the true balance.
3. **Transactional Outbox + Reconciliation:** Use the Outbox pattern to publish `PaymentSucceeded` events reliably, plus a nightly reconciliation job comparing your ledger against the payment processor's settlement file to catch any discrepancies.

---

# Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

## 7.1 The 12 Most Common Beginner Mistakes (and Instant Fixes)

| # | Mistake | Why It Hurts | Instant Fix |
|---|---------|--------------|-------------|
| 1 | Jumping straight into drawing boxes | You design the wrong system | Spend the first 5 minutes clarifying requirements & scale |
| 2 | Storing images/videos inside SQL | Bloats DB, kills backups & RAM | Put blobs in S3/GCS + CDN; store URLs in DB |
| 3 | Forgetting Single Points of Failure | One crashed box takes down the app | Pair LBs, replicate DBs, run multiple stateless app nodes |
| 4 | Picking NoSQL just to sound "scalable" | Gives up ACID joins unnecessarily | Default to Postgres; pick NoSQL for a concrete access pattern |
| 5 | Caching everything blindly | Stale data, extra memory cost, bugs | Cache read-heavy hot paths with clear TTL & invalidation |
| 6 | Calling slow tasks synchronously | Timeouts & cascading thread exhaustion | Push email, video, analytics work to async queues |
| 7 | Ignoring idempotency on queues/APIs | Retries cause duplicate charges/messages | Always require idempotency keys / unique constraints |
| 8 | Using `AUTO_INCREMENT` on sharded DBs | Collisions across shards | Use Snowflake IDs or UUIDv7 |
| 9 | Doing `UPDATE count = count + 1` at 50k RPS | Row locks stall the whole database | Buffer/shard counters in Redis/Kafka, batch-flush to DB |
| 10 | Assuming averages tell the latency story | Hides miserable tail users | Track **p50, p95, p99** latency |
| 11 | Over-engineering for Day 1 | 10 microservices for 500 users = pain | Start simple; explicitly name *when* you'd split or shard |
| 12 | Never mentioning trade-offs | Makes designs sound memorized | For every choice, state 1 benefit and 1 cost |

---

## 7.2 Self-Assessment Mastery Checklist

Check off each box honestly. When you can explain every checked item in plain English **with an example and a trade-off**, you have mastered that tier.

### Level 1: Beginner Foundation
- [ ] I can trace a browser request from DNS → Load Balancer → App Server → Cache → Database.
- [ ] I can clearly explain Latency vs Throughput and Availability vs Reliability.
- [ ] I know what `99.9%` vs `99.99%` downtime actually means per year.
- [ ] I can draw a clean left-to-right diagram distinguishing sync (`-->`) vs async (`-.->`) calls.

### Level 2: Core Builder
- [ ] I know when to pick HTTP/REST vs SSE vs WebSockets vs gRPC.
- [ ] I can explain L4 vs L7 load balancers and 3 routing algorithms.
- [ ] I can explain Cache-Aside, Write-Through, Write-Back, and LRU vs LFU eviction.
- [ ] I can choose between SQL and the 4 NoSQL families with clear reasoning.
- [ ] I can calculate QPS, storage, and bandwidth from scratch using `1 day ≈ 10^5 s`.

### Level 3: Intermediate Architect
- [ ] I can explain why Consistent Hashing + Virtual Nodes beats `hash(key) % N`.
- [ ] I can choose a good shard key and mitigate hot shards.
- [ ] I can pick between SQS (work queue) and Kafka (replayable event log) and make consumers idempotent.
- [ ] I can compare Token Bucket, Leaky Bucket, Fixed Window, and Sliding Window rate limiters.
- [ ] I can explain why UUIDv7 and Snowflake beat UUIDv4 for B-Tree database indexes.
- [ ] I can explain how an inverted index powers Elasticsearch and how Logs/Metrics/Traces differ.

### Level 4: Advanced & Mastery
- [ ] I can apply both **CAP** and **PACELC** to real databases.
- [ ] I can walk through Raft leader election and quorum log replication.
- [ ] I can explain why distributed locks need **fencing tokens**.
- [ ] I can solve dual-writes with the **Transactional Outbox** pattern and coordinate rollbacks with **Sagas**.
- [ ] I can compare **Active-Active** vs **Active-Passive** using **RPO** and **RTO**.
- [ ] I can defend a cache against **Thundering Herd**, **Penetration**, and **Hot Keys**.
- [ ] I know when to reach for a **Bloom Filter** or **HyperLogLog**.
- [ ] I can design any of the 3 Labs (URL Shortener, Photo Feed, Chat App) from a blank whiteboard in 35 minutes.

---

## Where to Go Next

1. **Practice Out Loud:** Pick one exercise from Module 6 each week, set a 35-minute timer, draw the diagram from scratch, and talk through every trade-off.
2. **Study Real Postmortems & Engineering Blogs:** Read public architecture write-ups from Netflix, Stripe, Discord, Uber, and Cloudflare to see how textbook patterns bend under real production traffic.
3. **Build Mini-Projects:** Implement a working Token Bucket rate limiter, a Snowflake ID generator, and a Redis Cache-Aside wrapper in your favorite language—nothing cements intuition like running code.

*Keep it simple first. Measure before scaling. Always ask: "What breaks next, and what am I trading away?"*
