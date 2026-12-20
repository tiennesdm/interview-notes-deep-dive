# Amazon Web Services (AWS) — Complete Interview Preparation Notes

**Target Roles:** Cloud Engineer, DevOps / SRE, Solutions Architect (SAA/SAP), Backend / Platform Engineer, Staff Cloud Architect
**Difficulty Progression:** `Basic → Intermediate → Advanced → Staff / Architect`

## Table of Contents

1. [Fundamentals (Basic)](#1-fundamentals-basic)
2. [Core Mechanics & Architecture (Intermediate)](#2-core-mechanics--architecture-intermediate)
3. [Advanced & Production Patterns](#3-advanced--production-patterns)
4. [Architecture Diagram](#4-architecture-diagram)
5. [Top 24 Interview Questions & Deep Answers](#5-top-24-interview-questions--deep-answers)
6. [Common Pitfalls & Anti-Patterns](#6-common-pitfalls--anti-patterns)
7. [2-Minute Quick Revision Cheat Sheet](#7-2-minute-quick-revision-cheat-sheet)

---

## 1. Fundamentals (Basic)

### 1.1 Global Infrastructure Mental Model
- **Region:** Geographically isolated area (e.g., `us-east-1`, `ap-south-1`). Contains ≥3 AZs. Data never leaves a region unless you replicate it.
- **Availability Zone (AZ):** One or more discrete data centers with independent power, cooling, and networking, connected by ultra-low-latency (<2ms) redundant fiber.
- **Edge Locations / Local Zones:** CloudFront PoPs for caching/TLS termination near users; Local Zones extend compute closer to metro areas.
- **Shared Responsibility Model:**
  - **AWS ("Security *of* the Cloud"):** Physical data centers, hardware, hypervisor, managed service patching (RDS OS, Lambda runtime).
  - **Customer ("Security *in* the Cloud"):** IAM policies, SGs/NACLs, data encryption, app code, EC2 guest OS patching.

### 1.2 IAM Essentials (Identity & Access Management)
IAM is **global** and follows **implicit deny → explicit allow → explicit deny wins**.

| Primitive | Purpose | Best Practice |
|---|---|---|
| **IAM User** | Long-lived human/legacy identity | Avoid for apps & humans; use **IAM Identity Center (SSO)** |
| **IAM Role** | Short-lived identity assumed via **STS `AssumeRole`** | Use for EC2 (Instance Profile), Lambda, ECS tasks, EKS (**IRSA / Pod Identity**), CI/CD (**OIDC**) |
| **Identity-Based Policy** | Attached to User/Group/Role (`Action`, `Resource`, `Effect`, `Condition`) | Grant least privilege; avoid `Action: "*"`, `Resource: "*"` |
| **Resource-Based Policy** | Attached directly to resource (S3 bucket, SQS, KMS key, Lambda) | Enables **cross-account access** without assuming a role |
| **Permissions Boundary** | Sets **maximum effective permissions** an IAM role/user can ever have | Essential for delegated IAM creation (developers create Lambda roles safely) |
| **SCP (Service Control Policy)** | AWS Organizations guardrail across entire accounts/OUs | Cannot grant permissions — only **caps** maximum allowed (e.g., deny leaving `us-east-1` or disabling CloudTrail) |

**Exact Policy Evaluation Order (Single Account & Cross-Account):**
1. **Explicit Deny** anywhere (SCP, Resource Policy, Boundary, Session Policy, Identity Policy) → **DENY**.
2. **Organizations SCP** must allow (for member accounts).
3. **Resource-based policy** (if present and same-account) OR **Identity-based policy** must allow.
4. **Permissions Boundary** (if set) must allow.
5. **Session Policy** (if passed to `AssumeRole`) must allow.
6. Default → **Implicit DENY**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyTenantPrefix",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::acme-prod-docs",
        "arn:aws:s3:::acme-prod-docs/${aws:PrincipalTag/tenant_id}/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "true" } }
    }
  ]
}
```

### 1.3 Compute Basics
- **EC2:** Virtual servers (instance families: `t` burstable, `m` general, `c` compute, `r` memory, `i` storage/NVMe, `g/p` GPU).
- **Lambda:** Serverless FaaS — up to 15 min timeout, 10 GB RAM (CPU scales proportionally with RAM), pay per ms + invocations. Watch out for **cold starts** (mitigate with SnapStart for Java, provisioned concurrency, lean bundles).
- **ECS (Elastic Container Service):** AWS-native container orchestrator. Launch types: **EC2** (manage nodes) or **Fargate** (serverless containers, zero node ops).
- **EKS (Elastic Kubernetes Service):** Managed Kubernetes control plane; worker nodes via Managed Node Groups, **Karpenter**, or Fargate.

---

## 2. Core Mechanics & Architecture (Intermediate)

### 2.1 VPC Networking Deep Dive
A **VPC** is a regional, logically isolated virtual network (e.g., `10.0.0.0/16` = 65,536 IPs). **Each subnet lives in exactly ONE AZ** and AWS reserves **5 IPs** per subnet (`.0` network, `.1` VPC router, `.2` DNS, `.3` reserved, `.255` broadcast).

| Component | Scope | Function |
|---|---|---|
| **Internet Gateway (IGW)** | VPC | Bidirectional internet routing for public subnets (1:1 NAT for public IPv4) |
| **NAT Gateway** | AZ (deploy 1 per AZ for HA!) | Allows **private subnet** instances to initiate outbound internet traffic without accepting inbound |
| **Security Group (SG)** | ENI / Instance | **Stateful** virtual firewall — **allow-only** rules (return traffic auto-allowed) |
| **Network ACL (NACL)** | Subnet | **Stateless** firewall — allow **and** deny rules evaluated in numeric order; must explicitly allow ephemeral return ports (`1024–65535`) |
| **VPC Peering** | VPC ↔ VPC | Non-transitive, 1:1 private connectivity (no overlapping CIDRs) |
| **Transit Gateway (TGW)** | Hub-and-Spoke | Connects hundreds/thousands of VPCs + VPN/Direct Connect transitively |
| **VPC Endpoints / PrivateLink** | Private AWS / SaaS access | **Gateway Endpoint** (free, S3 & DynamoDB only, route table entry) · **Interface Endpoint** (ENI + PrivateLink, hourly cost, most AWS services & third-party SaaS) |

> **SG vs NACL quick rule:** Use **Security Groups** for 99% of app-tier isolation (sg-to-sg references!). Use **NACLs** as a coarse subnet guardrail (e.g., blocking a malicious CIDR block).

**Subnet Tiering & CIDR Sizing Blueprint (for a `10.0.0.0/16` VPC):**

| Tier | Subnet CIDR (AZ-a / AZ-b / AZ-c) | Route Table Default (`0.0.0.0/0`) | Hosts |
|---|---|---|---|
| **Public** | `10.0.0.0/24`, `10.0.1.0/24`, `10.0.2.0/24` | `igw-xxxx` | ALB, NLB, NAT Gateways |
| **Private App** | `10.0.16.0/20`, `10.0.32.0/20`, `10.0.48.0/20` (4,091 usable IPs each!) | `nat-gw-<same-az>` | EKS Pods, ECS tasks, EC2 app tier |
| **Isolated Data** | `10.0.128.0/24`, `10.0.129.0/24`, `10.0.130.0/24` | Local VPC only (no internet route!) | RDS/Aurora, ElastiCache, Redshift |

> **CIDR sizing tip:** Always give **EKS private subnets** `/20` or `/19` blocks — AWS VPC CNI assigns **real VPC IPs directly to every Pod**, so tiny `/24` subnets exhaust IPs fast!

**Cross-Account STS `AssumeRole` Trust Policy (with Confused Deputy Protection):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::222233334444:role/AnalyticsWorker" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": { "sts:ExternalId": "acme-partner-9a7f3e21" }
      }
    }
  ]
}
```

### 2.1b Compute Selection Matrix: EC2 vs ECS/Fargate vs EKS vs Lambda

| Criterion | Lambda | ECS (Fargate) | EKS (K8s) | EC2 |
|---|---|---|---|---|
| **Ops Overhead** | Lowest (zero servers) | Very Low | Medium–High (upgrades, CNI, add-ons) | High (OS patching, AMI baking) |
| **Max Runtime** | **15 minutes** | Unlimited | Unlimited | Unlimited |
| **Burst Scaling** | Instant (thousands in seconds) | Fast (10–60s) | Fast (with Karpenter) | Slow (ASG 1–3m) |
| **Portability** | AWS-locked | Docker portable, AWS orchestrator | High (cloud-agnostic K8s API) | OS-level |
| **Ideal Workload** | Event glue, webhooks, async spikes, cron | Standard microservices & APIs (best AWS ROI!) | Multi-cloud, platform teams, complex K8s ecosystems | Legacy apps, GPU clusters, custom kernels |

### 2.2 Load Balancing: ALB vs NLB vs GLB

| Feature | ALB (Application LB) | NLB (Network LB) | GWLB (Gateway LB) |
|---|---|---|---|
| **OSI Layer** | Layer 7 (HTTP, HTTPS, gRPC, WebSockets) | Layer 4 (TCP, UDP, TLS) | Layer 3 (GENEVE) |
| **Throughput / Latency** | High (~ms overhead) | Ultra-high (millions RPS, µs latency) | High |
| **Static IP / PrivateLink** | Dynamic DNS (use Global Accelerator for static IP) | **Static Elastic IP per AZ**; exposes PrivateLink services | Inline virtual appliances |
| **Smart Routing** | Path, host, header, JWT/OIDC auth, WAF integration | IP/port forwarding only | Firewalls / IDS / IPS |

### 2.3 Storage Comparison: S3 vs EBS vs EFS

| Service | Type | Scope | Access Pattern | Use Case |
|---|---|---|---|---|
| **S3** | Object | Regional (11 nines durability) | HTTP REST API | Data lakes, backups, static assets, logs |
| **EBS** | Block (`gp3`, `io2`) | **Single AZ** | Attached to 1 EC2 (except `io2` multi-attach) | Databases, OS boot volumes, low-latency IO |
| **EFS** | Shared File (NFSv4) | **Multi-AZ Regional** | Mounted by 100s–1000s of EC2/ECS/EKS/Lambda | Shared CMS assets, ML datasets, legacy POSIX apps |

**S3 Storage Classes & Consistency:**
- **Strong read-after-write consistency** for all `PUT`, overwrite, and `DELETE` requests (no charge).
- Classes: `Standard` → `Intelligent-Tiering` (auto-moves unknown patterns) → `Standard-IA` (min 30d) → `One Zone-IA` → `Glacier Instant Retrieval` (ms) → `Glacier Flexible Retrieval` (min–hrs) → `Glacier Deep Archive` (12h, cheapest).
- Protect S3 with **Block Public Access**, **Versioning + MFA Delete**, **Lifecycle policies**, **Object Lock (WORM)**, and **SSE-KMS**.

### 2.4 Databases: RDS/Aurora vs DynamoDB vs ElastiCache

| Database | Model | Scaling | Strengths | Watch-outs |
|---|---|---|---|---|
| **RDS (Postgres/MySQL)** | Managed RDBMS | Vertical + Read Replicas (Multi-AZ = standby HA, **not** read scaling) | Standard SQL, extensions, full compatibility | Failover takes 60–120s |
| **Aurora** | Cloud-native RDBMS | Distributed storage across 3 AZs (6 copies, auto-scales to 128 TB), up to 15 read replicas | Sub-second replica lag, fast failover (<30s), **Aurora Serverless v2** | Higher baseline cost than small RDS |
| **DynamoDB** | Serverless NoSQL (KV/Doc) | Virtually infinite horizontal partitioning | Single-digit ms p99 at any scale, **On-Demand** or Provisioned + Auto-scaling, Global Tables | Requires **access-pattern-first** modeling; no joins |
| **ElastiCache (Valkey/Redis)** | In-memory cache | Cluster mode sharding | Sub-ms latency, sessions, rate limiting, leaderboards | Cache stampede, eviction policy (`allkeys-lru`), invalidation |

**DynamoDB Key Concepts:**
- **Primary Key:** Partition Key (`PK`) alone, or composite `PK` + Sort Key (`SK`). Poor `PK` cardinality causes **hot partitions** (even with adaptive capacity).
- **LSI (Local Secondary Index):** Same `PK`, different `SK`. Must be created at table creation time; shares capacity; supports strong consistency.
- **GSI (Global Secondary Index):** Different `PK` and `SK`. Can be added anytime; **eventual consistency only**; separate throughput; **throttling a GSI can back-pressure writes to the base table!**
- **Single-Table Design:** Store heterogeneous entities (e.g., `USER#123`, `ORDER#456`) in one table using overloaded `PK`/`SK` patterns (`GSI1PK`/`GSI1SK`) to fetch parent+child hierarchies in a **single Query** (avoid `Scan` in prod!).

| PK | SK | Entity | Attributes | GSI1PK | GSI1SK |
|---|---|---|---|---|---|
| `USER#u1` | `PROFILE` | User | `name, email, tier` | — | — |
| `USER#u1` | `ORDER#2026-04-01#o9` | Order | `total, status` | `STATUS#OPEN` | `2026-04-01#o9` |
| `USER#u1` | `ORDER#2026-04-02#o10` | Order | `total, status` | `STATUS#SHIPPED` | `2026-04-02#o10` |
| `ORDER#o9` | `ITEM#sku77` | LineItem | `qty, price` | — | — |

- Query 1 (*"Get user u1 profile + all orders"*): `PK = "USER#u1"` (1 single round-trip!).
- Query 2 (*"Get all open orders sorted by date"*): `GSI1PK = "STATUS#OPEN"`.
- **DynamoDB Streams + Lambda:** Capture item-level CDC (`NEW_AND_OLD_IMAGES`) for async search indexing (OpenSearch), analytics export, or CQRS read projections.

### 2.5 API Gateway & Step Functions Orchestration
- **API Gateway (HTTP API vs REST API):**
  - **HTTP API:** Up to **70% cheaper**, lower latency, supports JWT authorizers (OIDC) & VPC Link — default for most Lambda/ECS backends.
  - **REST API:** Full feature set — **WAF integration**, API keys/usage plans, request validation, caching, resource policies.
- **AWS Step Functions:** Serverless state-machine orchestrator with **built-in retries, exponential backoff, Catch/Fallback, parallel fan-out (`Map` state), and Saga compensation**:
  - **Standard Workflows:** Durable up to **1 year**, *exactly-once* execution, visual audit history (billed per state transition).
  - **Express Workflows:** Up to **5 minutes**, *at-least-once*, high throughput (100k/sec, billed by duration + count).

### 2.6 Multi-Account Architecture (AWS Organizations & Control Tower)
Never run dev, staging, and prod in one AWS account. Standard **Landing Zone OU Structure**:
- **Root** → **Security OU** (`Log Archive` immutable S3 CloudTrail + `Audit/Security Tooling` GuardDuty/SecurityHub delegated admin).
- **Infrastructure OU** (`Shared Network` Transit GW/Route53 + `Shared Services` CI/CD/ECR).
- **Workloads OU** (`Prod` vs `Non-Prod` OUs with strict SCPs).
- **Sandbox OU** (developer experiments with budget caps, no prod connectivity).

**High-Value SCP Guardrails:**
1. Deny `cloudtrail:StopLogging` / `DeleteTrail` everywhere except Break-Glass role.
2. Deny creating IAM access keys or disabling S3 Block Public Access.
3. Region restriction (`aws:RequestedRegion` not in `[us-east-1, eu-west-1]`) to contain cost & blast radius (exempt global services: `iam`, `sts`, `cloudfront`, `route53`, `waf`).

---

## 3. Advanced & Production Patterns

### 3.1 Messaging & Event-Driven Architecture

| Service | Pattern | Ordering / Retention | Replay? | Best For |
|---|---|---|---|---|
| **SQS** | Pull-based Point-to-Point Queue | Standard (best-effort, at-least-once) · **FIFO** (exact-once dedup, 300/3k–70k msg/s batch) | No (use DLQ redrive) | Decoupling workers, buffering spikes |
| **SNS** | Push-based Pub/Sub Fan-out | No retention | No | Fan-out to multiple SQS queues, Lambda, email/SMS |
| **EventBridge** | Serverless Event Bus | Schema + JSON content filtering, 200+ SaaS sources | **Yes (Archive & Replay)** | Microservice choreography, scheduled rules, AWS events |
| **Kinesis Data Streams** | Sharded Real-Time Stream | Ordered **per Partition Key**; 24h–365d retention | **Yes (multiple consumers)** | Clickstreams, telemetry, CDC, real-time analytics |

**Resilient SQS Pattern:**
`SNS Topic` → fan-out to multiple `SQS Queues` → `Lambda / ECS Workers` → configure **`visibilityTimeout >= 6 × functionTimeout`**, **idempotent consumers** (DynamoDB conditional write), and a **Dead-Letter Queue (DLQ)** with `maxReceiveCount: 3–5` + CloudWatch alarm on `ApproximateNumberOfMessagesVisible > 0`.

### 3.2 Security, Encryption & Auditing
- **KMS (Key Management Service):** Envelope encryption (KMS encrypts a **Data Encryption Key (DEK)**; the app encrypts large payloads locally with the plaintext DEK and discards it). Supports **CMK** rotation and strict key policies.
- **Secrets Manager vs SSM Parameter Store:** Secrets Manager adds **built-in automatic rotation** (RDS/Redshift via Lambda) and cross-region replication ($0.40/secret/mo). Parameter Store `SecureString` is free (standard tier, 4 KB) — great for static encrypted configs.
- **WAF + Shield:** Shield Standard (free L3/L4 DDoS), Shield Advanced (managed L3/L4/L7 response), WAF (OWASP top 10, SQLi, bot control, rate limiting on CloudFront/ALB/API Gateway).
- **CloudTrail:** Immutable audit log of **every API call** (management events vs data events). Aggregate across all accounts into a **locked central Security Account S3 bucket** with Object Lock.
- **GuardDuty / Security Hub / Config:** Threat detection (VPC Flow Logs + DNS + CloudTrail ML), centralized posture aggregation, continuous compliance rules.

### 3.3 Disaster Recovery (RTO / RPO & Multi-Region Patterns)
- **RPO (Recovery Point Objective):** Maximum acceptable **data loss** (time).
- **RTO (Recovery Time Objective):** Maximum acceptable **downtime** (time).

| DR Strategy | RPO | RTO | Cost | Architecture |
|---|---|---|---|---|
| **Backup & Restore** | Hours | Hours–Days | `$` | S3 backups, RDS snapshots, re-deploy via IaC |
| **Pilot Light** | Minutes | 10s of min | `$$` | Core DB replicated (Aurora Global / S3 CRR); compute stopped (`desired=0`) |
| **Warm Standby** | Seconds–Min | Minutes | `$$$` | Scaled-down full stack running in DR region; scale up + DNS flip |
| **Active-Active (Multi-Site)** | ~0 | ~0 | `$$$$` | Route 53 latency/health routing to full capacity in ≥2 regions + DynamoDB Global Tables / Aurora Global |

### 3.4 FinOps & Cost Optimization
- **Compute:** Right-size via Compute Optimizer; move steady workloads to **Graviton (ARM64)** (~20–40% better price/perf); buy **Compute Savings Plans** / Reserved Instances (up to 72% off); run fault-tolerant batch/stateless workers on **Spot Instances** (up to 90% off, handle 2-min interruption notice).
- **Networking (hidden cost killer!):** Traffic crossing **AZs** costs `$0.01/GB` each way (`$0.02/GB` round trip). Use **Gateway Endpoints** (free!) for S3/DynamoDB instead of pushing GBs through a **NAT Gateway** (`$0.045/GB` data processing!).
- **Storage:** S3 Lifecycle rules, delete unattached EBS volumes & old snapshots, switch EBS `gp2` → `gp3` (~20% cheaper with decoupled IOPS/throughput).
- **Tagging & Visibility:** Enforce mandatory cost-allocation tags (`env`, `team`, `service`, `cost_center`) via SCPs/AWS Config; monitor with Cost Explorer + AWS Budgets anomaly alerts.

---

## 4. Architecture Diagram

```mermaid
flowchart TB
    Users["End Users"] --> CF["CloudFront + AWS WAF<br/>(Edge TLS, Caching, Rate Limit)"]
    CF --> ALB["ALB (Public Subnets, Multi-AZ)<br/>SG: allow 443 from CloudFront"]
    ALB --> EKS["ECS Fargate / EKS Pods<br/>(Private App Subnets, AZ-A & AZ-B)<br/>IRSA / Task Role (STS)"]
    EKS --> GW["S3 Gateway Endpoint (Free)"]
    GW --> S3["S3 (KMS, Versioned, Private)"]
    EKS --> Aurora["Aurora PostgreSQL Writer + Reader<br/>(Isolated DB Subnets, SG from App)"]
    EKS --> Redis["ElastiCache Valkey / Redis"]
    EKS --> SQS["SQS + DLQ"]
    SQS --> Worker["Lambda / Worker Consumers<br/>(Idempotent)"]
    EKS --> NAT["NAT Gateway (1 per AZ)<br/>Outbound Only"]
```

---

## 5. Top 24 Interview Questions & Deep Answers

### Basic
1. **Explain the difference between a Security Group and a Network ACL.**
   A **Security Group** operates at the **ENI/instance level**, is **stateful** (return traffic automatically allowed), and supports **allow rules only**. A **NACL** operates at the **subnet level**, is **stateless** (must explicitly allow inbound and outbound ephemeral ports), and supports both **allow and deny rules** evaluated in numeric order.
2. **Why should an EC2 instance never store AWS access keys on disk?**
   Long-lived keys leak via git commits, logs, or snapshots. Instead attach an **IAM Role (Instance Profile)** — EC2 fetches short-lived, auto-rotated STS credentials from the instance metadata service (**IMDSv2**, which requires a session token header to block SSRF!).
3. **What is the difference between S3, EBS, and EFS?**
   **S3** is regional HTTP object storage (11 nines durability, unlimited size). **EBS** is single-AZ block storage attached to EC2 (databases, boot disks). **EFS** is regional multi-AZ shared NFSv4 file storage mountable by hundreds of compute instances concurrently.
4. **Why does AWS reserve 5 IP addresses in every VPC subnet?**
   `.0` = network address, `.1` = VPC router, `.2` = Route 53 Resolver DNS, `.3` = reserved by AWS for future use, `.255` (last IP) = network broadcast (unsupported in VPC). So a `/24` gives **251** usable IPs, not 256.
5. **What is the difference between RDS Multi-AZ and Read Replicas?**
   **Multi-AZ** is for **High Availability (HA)** — synchronous replication to a standby in another AZ, automatic failover, standby cannot serve reads. **Read Replicas** use **asynchronous replication** for **read scaling** (and can be cross-region for DR).
6. **What does the Shared Responsibility Model say about S3 encryption and RDS OS patching?**
   AWS patches the RDS underlying OS/engine minor versions ("of the cloud"). You configure S3 bucket policies, public access blocks, encryption settings, and IAM access ("in the cloud").

### Intermediate
7. **How does IAM cross-account access work?**
   Either: (1) Account A creates a **Role** with a trust policy allowing Account B's principal to call `sts:AssumeRole` (optionally with `ExternalId` to prevent the **confused deputy problem**), or (2) for supported services (S3, SQS, KMS), a **resource-based policy** directly allows Account B's principal.
8. **You have a huge S3 bill and a huge NAT Gateway bill because ECS tasks read terabytes from S3 daily. Fix it.**
   Add a **Gateway VPC Endpoint for S3** (free!) to the private subnet route tables. Traffic from ECS to S3 stays entirely on the AWS private backbone and completely bypasses the NAT Gateway (`$0.045/GB` saved immediately).
9. **When should you pick ALB vs NLB?**
   Pick **ALB** for HTTP/HTTPS/gRPC needing path/host routing, WAF, or OIDC auth. Pick **NLB** for raw TCP/UDP, ultra-low latency, millions of RPS, **static Elastic IPs** (allowlisting by clients), or exposing a **PrivateLink** endpoint service.
10. **Explain DynamoDB LSI vs GSI and when to use each.**
    An **LSI** shares the base table's partition key with a different sort key, supports strong consistency, and **must be created with the table**. A **GSI** can have a completely different PK/SK, can be created anytime, is **eventually consistent only**, and has its own provisioned capacity.
11. **Why do you deploy one NAT Gateway per Availability Zone?**
    A NAT Gateway is an **AZ-scoped** managed resource. Sharing one NAT Gateway across AZs creates a **single point of failure** and incurs **cross-AZ data transfer charges** for every subnet in the other AZs.
12. **How does KMS Envelope Encryption work for encrypting a 1 GB file?**
    KMS cannot encrypt payloads >4 KB directly. The client calls `kms:GenerateDataKey` → KMS returns a **plaintext DEK** and a **KMS-encrypted DEK** → app encrypts the 1 GB file locally using AES-256 with the plaintext DEK → stores encrypted file + encrypted DEK together → immediately wipes the plaintext DEK from memory.

### Advanced
13. **Explain the confused deputy problem in cross-account IAM and how to prevent it.**
    When a third-party SaaS account assumes roles in many customer accounts, an attacker could trick the SaaS into assuming a *victim's* role using the victim's role ARN. Fix: require a unique, unguessable **`sts:ExternalId`** in the role's trust policy `Condition` block.
14. **How do you fix a DynamoDB "hot partition" issue?**
    Even in On-Demand mode, a single partition handles ~3,000 RCUs / 1,000 WCUs. Causes: low-cardinality PK (e.g., `status = "PENDING"` or today's date). Fix: **write sharding** (append random suffix `#0..#9` to PK and scatter-gather reads), use **DAX / ElastiCache** for hot reads, and choose high-cardinality PKs (`tenant_id#uuid`).
15. **How does AWS Lambda behave inside a VPC, and what causes timeouts?**
    Lambda attaches a **Hyperplane ENI** into your private subnet (no public IP automatically). Common timeout trap: calling S3/DynamoDB/external APIs from a private-subnet Lambda without a **NAT Gateway** or **VPC Endpoint** — traffic silently blackholes until timeout. Also verify SG egress allows 443.
16. **Explain `visibilityTimeout` and idempotency in SQS.**
    When a consumer polls a message, SQS hides it for `visibilityTimeout`. If processing takes longer than `visibilityTimeout`, another worker receives the **same message** → duplicate processing! Set `visibilityTimeout >= 6 × max_processing_time`, extend heartbeats for long jobs, and make consumers **idempotent** (unique `event_id` conditional write in DynamoDB).
17. **What is AWS Transit Gateway vs VPC Peering at 100 VPCs?**
    Full-mesh VPC peering requires `n(n-1)/2 = 4,950` peering connections (hits AWS quotas, unmanageable routing). **Transit Gateway** uses a **hub-and-spoke** topology with only 100 attachments, supports transitive routing, route-table isolation (prod vs dev), and centralizes Direct Connect/VPN/egress inspection.
18. **Compare Secrets Manager vs SSM Parameter Store.**
    Both encrypt with KMS. **Secrets Manager** has native automatic rotation (RDS/Redshift), cross-region replication, and larger size limits (64 KB) at `$0.40/secret/mo`. **SSM Parameter Store** standard tier is free (4 KB limit) and ideal for static app configs.

### Real-World Scenario / Debugging
19. **Scenario: An EC2 web server in a public subnet cannot be reached on port 443. Walk through every layer.**
    Check in order: (1) Route table has `0.0.0.0/0 → igw-xxxx`, (2) Instance has public/Elastic IP, (3) **Security Group** allows inbound TCP 443, (4) **NACL** allows inbound TCP 443 **AND outbound ephemeral ports `1024–65535`**, (5) OS firewall (`ufw`/`firewalld`) & process actually listening (`ss -tlnp | grep 443`), (6) ALB target group health check if behind ALB.
20. **Scenario: Your RDS PostgreSQL CPU spiked to 100% and connections exhausted during a Lambda traffic burst.**
    Each concurrent Lambda container opens its own DB connection! 1,000 Lambdas → 1,000 Postgres connections → crash. Fix: place **RDS Proxy** in front of RDS/Aurora to pool and multiplex connections, set Lambda **reserved concurrency**, and add exponential backoff + jitter.
21. **Scenario: S3 Bucket Policy allows `s3:GetObject` to a role, yet the role gets `AccessDenied`. Why?**
    Check: (1) If the object is encrypted with a **KMS CMK**, the role also needs `kms:Decrypt` AND the KMS **Key Policy** must allow it, (2) **SCP** or **Permissions Boundary** denying access, (3) **Block Public Access** / VPC endpoint policy restriction, (4) Explicit `Deny` statement in any policy (`aws:SecureTransport: false`).
22. **Scenario: Users complain of intermittent 502s from an ALB fronting Node.js containers on ECS Fargate.**
    Classic keep-alive mismatch: ALB default idle timeout is **60s**, Node.js default `keepAliveTimeout` is **5s**. Node closes an idle socket just as ALB reuses it → `502`. Fix: set `server.keepAliveTimeout = 65000` and `server.headersTimeout = 66000` (higher than ALB's 60s).
23. **Scenario: An engineer accidentally ran `terraform destroy` or dropped a table in production Aurora.**
    Use **Aurora Backtrack** (in-place rewind up to 72h, if enabled) or **Point-in-Time Recovery (PITR)** to restore a new cluster to 1 second before the drop, verify data, and cut over. Prevent with `deletion_protection = true`, `prevent_destroy = true`, and strict SCPs denying destructive actions on prod.
24. **Scenario: Design a multi-region active-active API with RPO < 1s and RTO < 1 min.**
    Route 53 latency-based routing with health checks across 2+ regions → regional CloudFront/API Gateway/EKS → **DynamoDB Global Tables** (active-active multi-region writes, last-writer-wins) or **Aurora Global Database** (primary write region + sub-second replica read regions, promote on regional outage) → S3 Cross-Region Replication (CRR).

---

## 6. Common Pitfalls & Anti-Patterns

| Pitfall (Bad) | Production Standard (Good) |
|---|---|
| Using the AWS Root Account or IAM access keys for apps | Lock Root with hardware MFA; use **SSO (Identity Center)** + **IAM Roles / OIDC** |
| Single NAT Gateway shared across 3 AZs | 1 NAT Gateway **per AZ** (HA + no cross-AZ fees) + **Gateway Endpoints** for S3/DynamoDB |
| Opening `0.0.0.0/0` on port `22` (SSH) | Disable SSH entirely; use **SSM Session Manager** (audited, keyless, no open ports) |
| Calling `dynamodb:Scan` in request path | Model `PK`/`SK`/`GSI` access patterns; use `Query` or `BatchGetItem` |
| Direct Lambda → RDS connections at high concurrency | Put **RDS Proxy** between Lambda and RDS/Aurora |
| Putting static configs & DB creds in plain env vars | **Secrets Manager** (auto-rotate) or SSM `SecureString` + KMS |
| Using IMDSv1 on EC2 | Enforce **IMDSv2** (`http_tokens = "required"`) to defeat SSRF credential theft |
| Single AWS account for dev, staging, and prod | Multi-account **AWS Organizations** with SCP guardrails & separate blast radius |

---

## 7. 2-Minute Quick Revision Cheat Sheet

- **IAM Evaluation:** Explicit Deny → SCP → Resource/Identity Policy → Boundary → Session Policy → Implicit Deny.
- **VPC:** Subnet = 1 AZ (5 IPs reserved). SG = stateful/allow-only/ENI. NACL = stateless/allow+deny/subnet.
- **Endpoints:** Gateway (free, **S3 & DynamoDB only**) · Interface (PrivateLink, ENI, hourly fee).
- **Load Balancers:** ALB = L7 HTTP/gRPC/WAF · NLB = L4 TCP/UDP/static IP/PrivateLink.
- **Storage:** S3 (object, 11 nines, strong consistency) · EBS (block, 1 AZ) · EFS (NFS, multi-AZ).
- **DynamoDB:** Avoid hot PKs & Scans · LSI (same PK, creation-time, strong read) · GSI (new PK/SK, eventual read).
- **Messaging:** SQS (pull queue + DLQ) · SNS (push fan-out) · EventBridge (schema bus + archive/replay) · Kinesis (sharded stream).
- **DR Ladder:** Backup/Restore (`$`) → Pilot Light (`$$`) → Warm Standby (`$$$`) → Active-Active (`$$$$`).
- **Top Cost Wins:** Graviton ARM64 · Savings Plans · Spot for batch · S3 Gateway Endpoint · `gp2` → `gp3`.


---

# DEEP DIVE PART A: IAM, NETWORKING, STORAGE, DATABASE & COMPUTE INTERNALS

## A.1 Exact IAM Policy Evaluation Logic (All 7 Steps)

AWS IAM evaluates every API request inside a single account or across accounts using a deterministic, fail-closed policy evaluation engine. **By default, every request starts with an implicit deny.** An explicit deny anywhere in the chain immediately short-circuits and rejects the request — no allow can ever override an explicit deny.

### The 7 Evaluation Gates (Exact Execution Order)

1. **Explicit Deny Check (All Applicable Policy Types)**
   AWS evaluates *all* policies that apply to the request context: Identity-based policies, Resource-based policies, IAM Permissions Boundaries, Service Control Policies (SCPs), Resource Control Policies (RCPs), and Session policies. If **any single statement** matches the Principal/Action/Resource/Condition with `Effect: Deny`, evaluation stops → **DENY**.
2. **AWS Organizations SCPs (and RCPs)**
   For requests made by a principal in a member account (excluding the management account itself — SCPs *never* apply to the management account!), **every level** in the OU hierarchy (`Root → OU1 → OU2 → Account`) must have an SCP allowing the action. An SCP **never grants** permissions; it only sets the maximum permission ceiling for the account. (Same for Resource Control Policies on supported resources like S3, STS, KMS, SQS, Secrets Manager.)
3. **Resource-Based Policy (Direct Grant Check)**
   If the target resource has a resource-based policy (S3 bucket policy, KMS key policy, SQS queue policy, Lambda resource policy, IAM role trust policy):
   - **Same-account request:** If the resource-based policy explicitly allows the IAM principal (user or role, *not* federated session in some edge cases like KMS), that alone can grant access — *even without* an identity-based allow — **unless** blocked by an SCP, Permissions Boundary (for principals), Session Policy, or explicit deny. Note: **KMS is special** — the KMS key policy *must* delegate permission to the account root (`arn:aws:iam::<acct>:root`) before identity-based policies in that account can work.
   - **Cross-account request:** Requires an allow in **both** the caller's identity-based policy (in Account A) **and** the resource-based policy (in Account B). Exception: assuming a role via `sts:AssumeRole` uses Account B's trust policy (resource-based) + Account A's identity policy.
4. **Identity-Based Policy**
   Does the IAM user, group, or role have an attached managed/inline policy allowing the action on the resource with satisfied conditions?
5. **IAM Permissions Boundary (Ceiling for IAM Principals)**
   If a Permissions Boundary is attached to the IAM user or role, the effective permission is the **intersection** (`Identity Policy ∩ Permissions Boundary`). Permissions Boundaries **never grant** permissions; they only cap maximum allowed permissions (classic use case: letting developers create Lambda execution roles without letting them escalate to `AdministratorAccess`).
6. **Session Policies (Ceiling for Federated / Assumed-Role Sessions)**
   When calling `sts:AssumeRole`, `sts:AssumeRoleWithWebIdentity`, or `sts:GetFederationToken` with an inline `--policy` (session policy), the effective permission is the **intersection** (`Identity Policy ∩ Session Policy`).
7. **VPC Endpoint Policy (Network-Path Ceiling)**
   If traffic traverses a Gateway Endpoint (S3/DynamoDB) or Interface Endpoint (PrivateLink), the VPC Endpoint Policy acts as an additional resource-like ceiling on what actions/resources/principals are permitted *through that endpoint*. It does **not** grant permissions by itself.

### Visual Evaluation Decision Tree

```mermaid
flowchart TD
    A["Incoming AWS API Request"] --> B{"Explicit Deny in ANY policy?<br/>(SCP, RCP, Identity, Resource, Boundary, Session, VPCE)"}
    B -->|Yes| Z["DENY (Immediate Short-Circuit)"]
    B -->|No| C{"Member Account SCP/RCP allows?<br/>(All OUs + Account)"}
    C -->|No| Z
    C -->|Yes| D{"Cross-Account Request?"}
    D -->|Yes| E{"Allowed in BOTH Caller Identity<br/>AND Target Resource Policy?"}
    E -->|No| Z
    E -->|Yes| F{"Permissions Boundary<br/>(if present) allows?"}
    D -->|No| G{"Allowed in Resource Policy<br/>OR Identity Policy?"}
    G -->|No| Z
    G -->|Yes| F
    F -->|No| Z
    F -->|Yes| H{"Session Policy & VPC Endpoint<br/>Policy (if present) allow?"}
    H -->|No| Z
    H -->|Yes| Y["ALLOW"]
```

### Same-Account vs Cross-Account Evaluation Matrix

| Scenario | SCP | Identity Policy (Caller) | Resource Policy (Target) | Permissions Boundary | Result |
|---|---|---|---|---|---|
| Same account, S3 allows IAM user, Identity has no S3 perms | Allow | None | Allow | None | **ALLOW** (same-account union) |
| Same account, Identity allows S3, KMS key policy lacks account root delegation | Allow | Allow | No Root | None | **DENY** (KMS requires explicit key policy delegation) |
| Cross account, Identity allows, S3 bucket policy lacks caller | Allow | Allow | None | None | **DENY** (must have BOTH) |
| Cross account, S3 bucket policy allows, Identity lacks action | Allow | None | Allow | None | **DENY** (must have BOTH) |
| Same account, Identity allows `*`, Boundary allows `s3:Get*`, request is `s3:PutObject` | Allow | Allow | None | Deny (implicit) | **DENY** (intersection) |
| Management account root/IAM role, SCP explicitly denies `s3:*` | Deny | Allow | None | None | **ALLOW** (SCPs do NOT apply to Management Account!) |

> **Subtle Interview Trap — `NotAction` vs `Deny`:** Using `Allow` + `NotAction` grants access to *every* action not listed (including newly released AWS services!). Always pair `NotAction` with `Effect: Deny` for guardrails (e.g., deny everything *except* `us-east-1` using `Condition: StringNotEquals: aws:RequestedRegion`).

---

## A.2 VPC Deep Networking Internals

### Route Table Longest-Prefix Match (LPM)
When a packet leaves an ENI, the VPC router selects the single route whose destination CIDR is the **most specific match** (largest prefix length `/n`), regardless of target type or route insertion order:
1. `/32` host route (e.g., specific IP via NAT/Firewall/GWLB endpoint)
2. `/24` subnet route
3. `/16` local VPC route (`10.0.0.0/16 → local`) — **cannot be deleted**, *can* be overridden by more specific routes only for subnet-to-subnet inspection (`Edge Association` / `More Specific Routing`).
4. `/0` default route (`0.0.0.0/0 → igw-xxx` or `nat-xxx`)

> **Subtle Rule:** If a VPC has `10.0.0.0/16 → local` and you add a route `10.10.0.0/16 → pcx-123`, `10.10.0.0/16` matches the peering connection only because `/16` does not overlap `10.0.0.0/16`. For intra-VPC traffic inspection through a firewall appliance, you must use **VPC Ingress Routing** (route table associated with IGW/VGW) or subnet routes that are more specific than `local` (e.g., `10.0.2.0/24 → gwlb-endpoint`).

### Asymmetric Routing & Stateful Firewall Breaks
- **What happens:** Outbound packet leaves AZ-A → Firewall/NAT-A → Internet (or remote VPC). Return packet enters via Firewall/NAT-B (or IGW directly bypassing NAT-A). Because stateful appliances (Network Firewall, NAT Gateway, Palo Alto/Fortinet EC2, Security Groups on NAT instances) track TCP state (`SYN`, `SYN-ACK`, `ACK`) locally, Firewall-B drops the return packet as an unsolicited/invalid TCP state.
- **How AWS prevents it:**
  - **Transit Gateway Appliance Mode:** Enable `--appliance-mode-support enable` on the TGW attachment for your **Inspection VPC**. Without Appliance Mode, TGW preserves AZ affinity on ingress/egress independently, causing asymmetric routing when source is in AZ-A and destination is in AZ-B. With Appliance Mode, TGW hashes the 5-tuple and sends **both forward and return flows** to the *same* firewall AZ.
  - **Gateway Load Balancer (GWLB):** Uses **GENEVE encapsulation (UDP port 6081)** to transparently bump-in-the-wire traffic to a fleet of virtual firewall appliances while preserving 5-tuple flow stickiness.

### Transit Gateway (TGW) Hub-and-Spoke vs Inspection VPC with GWLB

```text
   [Spoke VPC A (Prod)] ──┐                    ┌── [Spoke VPC C (Shared Svcs)]
   [Spoke VPC B (Dev)]  ──┼──► [Transit GW] ◄──┼── [Spoke VPC D (Data)]
                                    │
                          (Appliance Mode ON)
                                    ▼
                        [Central Inspection VPC]
                        ┌──────────────────────┐
                        │  TGW Attachment Subn │
                        │          ▼           │
                        │  GWLB Endpoint (VPCE)│
                        │          ▼           │
                        │   Gateway LB (GWLB)  │ (GENEVE UDP 6081)
                        │          ▼           │
                        │  Firewall Appliances │ (AWS Network FW / 3rd Party)
                        │          ▼           │
                        │   NAT GW + IGW (Egr) │
                        └──────────────────────┘
```

- **TGW Route Table Isolation (Segmentation):** Create separate TGW route tables:
  - `Spoke-RT`: Associated with all Spoke VPCs; has only `0.0.0.0/0 → Inspection-VPC Attachment` (forces ALL East-West and North-South traffic through the Inspection VPC).
  - `Inspection-RT`: Associated with the Inspection VPC; contains propagated routes to all Spoke VPCs (`10.1.0.0/16`, `10.2.0.0/16`, etc.) and Direct Connect/VPN.
  - **Result:** Spoke A cannot talk directly to Spoke B without traversing the central firewall.

### PrivateLink vs VPC Peering (Transitive Routing Limitation)

| Dimension | VPC Peering | AWS Transit Gateway | AWS PrivateLink (Interface VPCE) |
|---|---|---|---|
| **Transitive Routing** | **NO** (`A↔B` and `B↔C` ≠ `A↔C`) | **YES** (hub-and-spoke + route tables) | **N/A** (unidirectional L4 service exposure) |
| **Overlapping CIDRs** | **NO** (strictly forbidden) | **NO** (unique CIDRs per route domain) | **YES** (consumer & provider CIDRs can completely overlap!) |
| **Exposure Scope** | Entire routed VPC CIDR | Routed VPCs/VPNs/DX | Single NLB / service endpoint only |
| **Max Scale** | 125 peerings/VPC (mesh = `N(N-1)/2`) | 5,000 attachments/TGW | Thousands of consumer VPCs |
| **Directionality** | Bidirectional | Bidirectional (controlled by RT) | Consumer → Provider initiation only |
| **Cost** | Free peering + `$0.01/GB` in-AZ, `$0.01/GB` cross-AZ each way | `$0.05/hr/attachment` + `$0.02/GB` data processing | `$0.01/hr/AZ` + `$0.01/GB` data processed |

### Route 53 Routing Policies & Health Checks

| Policy | Behavior | Typical Use Case |
|---|---|---|
| **Simple** | Single record (multiple IPs returned randomly) | Single resource, no health check |
| **Weighted** | Splits traffic by weight (`90/10`, `0/100`) | Blue/Green deploys, canary testing |
| **Latency-Based (LBR)** | Routes to AWS region with lowest measured RTT | Global active-active APIs |
| **Failover** | Active/Passive using health checks | DR cutover (Primary → Secondary) |
| **Geolocation** | Routes by user country/continent | Data residency, GDPR compliance, localization |
| **Geoproximity** | Routes by physical distance + **Bias** (`-99` to `+99`) | Shifting traffic between regions dynamically |
| **Multivalue Answer** | Returns up to 8 healthy IPs randomly | Poor man's client-side LB with health checks |
| **IP-Based** | Routes based on client source CIDR blocks | Steering specific ISP/corporate IP blocks |

> **Health Check Mechanics:** Default interval = 30s (Fast = 10s), failure threshold = 3 consecutive checks → **worst-case detection time**: `30s × 3 = 90s` (or `10s × 3 = 30s` fast) + DNS TTL! **Health checks originate from 15+ global Route 53 health checkers** (so you must allow those IP ranges if firewalling endpoints). For private endpoints with no public IP, use **Calculated Health Checks** or push custom **CloudWatch Alarm** states into a Route 53 health check.

---

## A.3 S3 Internals & Performance Engineering

### Prefix Partitioning & Request Rate Limits
- **Limits per prefix:** `3,500 PUT/COPY/POST/DELETE` req/s and `5,500 GET/HEAD` req/s **per partitioned prefix**.
- **No limit on number of prefixes:** S3 automatically partitions hot prefixes horizontally in the background (within minutes of sustained load).
- **Example scaling math:** To hit `55,000 GET req/s`, distribute keys across at least `10` distinct prefixes (`bucket/0/file`, `bucket/1/file`, ..., `bucket/9/file`).
- **Deprecated myth:** You no longer need random hex prefixes at the front of keys *solely* for normal workloads — S3 auto-splits prefixes. However, for **instantaneous massive spikes** (e.g., 100k req/s in 10 seconds), pre-warming or fanning out across known prefixes avoids transient `503 Slow Down` responses.

### Multipart Upload Internals
- **Required:** Objects `> 5 GB` (max single PUT is `5 GB`).
- **Recommended:** Objects `> 100 MB`.
- **Limits:** Max object size = `5 TB`; Part size = `5 MB` to `5 GB` (last part can be `< 5 MB`); Max parts = `10,000`.
- **Cost leak warning:** Aborted/failed multipart uploads retain **orphan parts billed at full S3 Standard rate** forever unless you configure an S3 Lifecycle rule: `AbortIncompleteMultipartUpload` after `7` days.
- **ETag trap:** For single-part unencrypted uploads, ETag = MD5 hex. For multipart uploads, ETag = `MD5(concat(binary_MD5(part1..partN)))-<num_parts>`. Never validate multipart integrity by simple MD5 comparison against ETag.

### SSE-KMS vs S3 Bucket Keys (Cost Math)
Every S3 `PUT`/`GET` on an SSE-KMS encrypted object normally calls AWS KMS (`GenerateDataKey` / `Decrypt`).
- **Cost without S3 Bucket Keys:**
  - KMS API charge: `$0.03 per 10,000 requests` (first 20k/mo free).
  - Workload: `100M GETs/month` + `10M PUTs/month` = `110M KMS calls`.
  - Monthly KMS bill = `(110,000,000 / 10,000) × $0.03 = $330/month` (and risks hitting KMS per-account soft RPS quota of `5,500–30,000 req/s`!).
- **Cost with S3 Bucket Keys enabled:**
  - S3 requests one short-lived **bucket-level key** from KMS and caches it inside S3 to mint object DEKs locally.
  - Reduces KMS API calls by **up to 99%** → `~$3.30/month` instead of `$330/month`, and eliminates KMS throttling at peak scale.
  - **Trade-off:** CloudTrail logs KMS events at the *bucket key* level rather than per individual object ARN.

### S3 Replication (CRR vs SRR)
- **Prerequisites:** Versioning must be enabled on **both** source and destination buckets + IAM replication role.
- **Asynchronous** by default (typically seconds–minutes). For strict SLA, enable **S3 Replication Time Control (RTC)**: guarantees **99.99% of objects replicated within 15 minutes** (with CloudWatch metrics).
- **What is NOT replicated by default:** Objects that existed *before* enabling replication (use **S3 Batch Replication** for backfill), delete markers (must opt-in explicitly), and objects encrypted with SSE-C.

---

## A.4 DynamoDB Internals

### Partition Hashing & Storage Nodes
DynamoDB hashes the **Partition Key (PK)** with an internal hash function to locate the storage partition (each partition holds up to **10 GB** of data and delivers max **3,000 RCUs** and **1,000 WCUs**).
- Within a partition, items are sorted by the **Sort Key (SK)** in a B-tree.
- When a partition exceeds `10 GB`, DynamoDB **automatically splits** it into two partitions — **splits are permanent** (throughput capacity of old splits is divided evenly in legacy provisioned reasoning, though Adaptive Capacity helps mitigate).

### Exact RCU / WCU Capacity Math

| Operation | Item Size Rounding | Capacity Unit Cost |
|---|---|---|
| **Eventually Consistent Read** | Rounded up to nearest `4 KB` | `0.5 RCU` per 4 KB |
| **Strongly Consistent Read** | Rounded up to nearest `4 KB` | `1.0 RCU` per 4 KB |
| **Transactional Read** | Rounded up to nearest `4 KB` | `2.0 RCU` per 4 KB |
| **Standard Write** | Rounded up to nearest `1 KB` | `1.0 WCU` per 1 KB |
| **Transactional Write** | Rounded up to nearest `1 KB` | `2.0 WCU` per 1 KB |

- **Worked Example:** A `5.2 KB` item read strongly consistently rounds up to `8 KB` = `2 RCUs`. Writing that same `5.2 KB` item rounds up to `6 KB` = `6 WCUs` (or `12 WCUs` in a `TransactWriteItems` call).
- **Query vs Scan:** Both consume RCUs based on **total bytes scanned *before* `FilterExpression` is applied!** A `FilterExpression` saves network bandwidth, **never** RCUs or latency.

### Hot Partitions & Adaptive Capacity
- **Adaptive Capacity (Automatic, real-time):** Continuously shifts unused RCUs/WCUs across partitions and **isolates hot items** inside their own partition if a single PK is driving heavy traffic.
- **Hard physical ceiling:** Even with On-Demand mode or Adaptive Capacity, **one single partition key value** cannot exceed `3,000 RCUs` or `1,000 WCUs` (the single-partition physical limit).
- **Mitigation:** **Write Sharding** — append a random suffix (`order#2026-12-20#<0..9>`) on write, and scatter-gather read across all `10` suffixes in parallel.

### GSI Throttling Back-Pressure (Classic Outage Cause)
When you write to a base table that has a Global Secondary Index (GSI), DynamoDB replicates the item asynchronously to the GSI using an internal replication queue.
- If the **GSI is under-provisioned** (insufficient WCUs) and its replication queue fills up, **DynamoDB throttles writes to the BASE TABLE** (`ProvisionedThroughputExceededException`), even if the base table has plenty of unused WCUs!
- **Fix:** Always provision GSIs with at least equal (or higher, accounting for projected attribute sizes) write capacity as the base table, or use **On-Demand** billing mode on the table (automatically scales GSIs too).

### DAX vs ElastiCache (Redis/Valkey)

| Dimension | DynamoDB Accelerator (DAX) | ElastiCache (Redis/Valkey) |
|---|---|---|
| **Latency** | Microseconds (in-memory write-through) | Sub-millisecond |
| **Caching Model** | Item cache + Query cache (transparent to SDK!) | General-purpose KV, sorted sets, pub/sub, complex objects |
| **Strong Consistency** | Bypassed (sent straight to DynamoDB) | App-managed |
| **Cache Invalidations** | Write-through automatically updates item cache; Query cache waits for TTL | App-managed (cache-aside / write-through) |
| **Best For** | Read-heavy DynamoDB workloads with drop-in SDK swap | Complex aggregations, leaderboards, sessions, multi-DB caching |

### DynamoDB Streams & Global Tables
- **Streams:** Ordered, time-sequenced item-level change log retained for **24 hours**, with `KEYS_ONLY`, `NEW_IMAGE`, `OLD_IMAGE`, or `NEW_AND_OLD_IMAGES`. Guaranteed exactly-once appearance per shard, ordered per PK.
- **Global Tables:** Multi-region, **active-active** replication built on top of DynamoDB Streams. Typical cross-region lag `< 1 second`. Conflict resolution is strictly **Last-Writer-Wins (LWW)** based on system timestamps — **no** multi-region strict serializability or cross-region transactions.

---

## A.5 RDS & Aurora Storage Internals

### Aurora Log-Structured Distributed Storage
Traditional RDS (MySQL/Postgres on EBS) writes full **16 KB / 8 KB data pages**, binary logs, doublewrite buffers, and checkpoints over the network to EBS — massive write amplification.

**Aurora completely decouples compute from storage:**
- Only **redo log records** (tiny deltas, bytes instead of 16 KB pages) are sent over the network to a shared distributed storage fleet.
- **6 copies across 3 AZs** (2 copies per AZ).
- **Quorum Math:**
  - **Write Quorum = 4/6** (tolerates loss of **1 entire AZ + 1 extra node** without losing write availability!).
  - **Read Quorum = 3/6** (tolerates loss of **1 entire AZ + 1 extra node** without losing read availability!).
- **Self-healing:** Storage nodes continuously repair corrupted 10 GB protection groups peer-to-peer from healthy copies in the background.
- **Read Replicas:** Up to **15 Aurora Replicas** share the **exact same storage volume** (zero storage duplication, replication lag typically `< 10 ms` because only cache-invalidation/log-pointer metadata is sent).

### Zero-Downtime Blue/Green Deployments & RDS Proxy
- **Blue/Green:** Creates a fully synchronized staging copy (**Green**) of your **Blue** cluster/instance using logical replication (MySQL binlog / PG logical replication) for major version upgrades, schema changes, or parameter tuning. Switchover pauses writes briefly (`< 1 min` typically, drains replication lag to 0), renames endpoints atomically, and keeps Blue intact for safe verification.
- **RDS Proxy:** Fully managed connection pooler sitting between compute (especially **Lambda** or bursty microservices) and RDS/Aurora.
  - Multiplexes thousands of transient app connections onto a small pool of warm DB connections.
  - Preserves client connections during DB failover → cuts failover recovery time by **up to 66%**.
  - Enforces **IAM Database Authentication** and fetches credentials from **Secrets Manager** transparently.

---

## A.6 EKS & Lambda Internals

### Lambda Execution Environment & Firecracker MicroVMs
- Each Lambda execution environment runs inside an isolated **Firecracker microVM** (lightweight KVM virtualization: `< 5 ms` boot overhead, `< 5 MiB` memory overhead per microVM, hardware-isolated kernel).
- **Cold Start Anatomy:** `Image/Code Download → MicroVM Init → Runtime Init → Static Init Code (outside handler) → Handler Invocation`.
- **SnapStart (Java/Python/.NET):** Takes a **Firecracker memory snapshot** of the initialized VM *at publish time*, encrypts and caches it. On cold start, Lambda resumes from snapshot in **sub-200ms** (up to 10× faster). **Trap:** Any unique randomness (`UUID`, `SecureRandom`), DB connections, or timestamps initialized in static scope get **cloned identically** across restored VMs unless regenerated inside `beforeCheckpoint` / `afterRestore` hooks!
- **VPC Networking — AWS Hyperplane:** Modern Lambda creates **shared Hyperplane ENIs** per `(subnet, security_group)` pair — not 1 ENI per concurrent execution. Eliminated the historic 10–15s VPC cold-start penalty. Still, keep SG/subnet combinations consistent across functions to maximize Hyperplane ENI reuse and avoid exhausting subnet IPs.

### EKS Networking & Data Plane Internals
- **AWS VPC CNI:** Every Pod receives a **real routable VPC IP address** attached to EC2 ENIs (zero overlay encapsulation overhead, native SG-per-Pod support).
- **IP Exhaustion Trap:** Small subnets (`/24` = 251 usable IPs) quickly run out of IPs on large EKS clusters. Solutions:
  1. Enable **Prefix Delegation** (assigns `/28` = 16 IPs per ENI slot, multiplying max pods per node ~16×).
  2. Attach a **Secondary non-routable CIDR** (`100.64.0.0/16` RFC 6598 CG-NAT range) exclusively for Pod IPs (`Custom Networking`).
- **IRSA vs EKS Pod Identity:**
  - **IRSA (IAM Roles for Service Accounts):** Uses OIDC provider + projected JWT token (`sts:AssumeRoleWithWebIdentity`). Requires editing IAM trust policy per cluster OIDC issuer URL.
  - **EKS Pod Identity (Modern Standard):** Uses a node-level agent (`eks-pod-identity-agent`) + single reusable IAM trust policy (`pods.eks.amazonaws.com`) with **no per-cluster OIDC URL** management. Scales cleanly across dozens of clusters.


---

# DEEP DIVE PART B: COMPLETE PRODUCTION BLUEPRINTS

## B.1 Least-Privilege Guardrail Blueprint: SCP + Permissions Boundary + S3 Bucket Policy (JSON)

### 1. AWS Organizations SCP: Region Lock + Anti-Tamper Guardrail
Prevents creating resources outside approved regions, disables deleting CloudTrail/Config, and blocks disabling S3 Block Public Access across all member accounts.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnapprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "route53:*",
        "cloudfront:*",
        "wafv2:*",
        "sts:*",
        "support:*",
        "budgets:*",
        "ce:*",
        "health:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "eu-west-1", "ap-south-1"]
        },
        "ArnNotLike": {
          "aws:PrincipalARN": "arn:aws:iam::*:role/OrgBreakGlassAdmin"
        }
      }
    },
    {
      "Sid": "ProtectSecurityControls",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:DeleteTrail",
        "cloudtrail:StopLogging",
        "config:DeleteConfigurationRecorder",
        "config:StopConfigurationRecorder",
        "guardduty:DeleteDetector",
        "s3:PutAccountPublicAccessBlock"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalARN": "arn:aws:iam::*:role/SecurityToolingRole"
        }
      }
    }
  ]
}
```

### 2. IAM Permissions Boundary: Safe Self-Service Role Creation
Allows application teams to create Lambda/EKS roles in their own account **without** being able to escalate privileges to `AdministratorAccess` or detach their own boundary.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowedAppServices",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:Query",
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": [
        "arn:aws:s3:::prod-app-*/*",
        "arn:aws:dynamodb:*:*:table/prod-*",
        "arn:aws:sqs:*:*:prod-*",
        "arn:aws:logs:*:*:log-group:/aws/lambda/prod-*",
        "arn:aws:kms:*:*:key/*"
      ]
    },
    {
      "Sid": "DenyBoundaryTampering",
      "Effect": "Deny",
      "Action": [
        "iam:DeleteRolePermissionsBoundary",
        "iam:PutRolePermissionsBoundary",
        "iam:DeletePolicy",
        "iam:CreatePolicyVersion"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## B.2 Terraform Blueprint: Hardened Multi-AZ VPC + Endpoints + KMS Aurora PostgreSQL

```hcl
terraform {
  required_version = ">= 1.7.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.70" }
  }
}

locals {
  name = "prod-core"
  azs  = ["us-east-1a", "us-east-1b", "us-east-1c"]
}

resource "aws_vpc" "main" {
  cidr_block           = "10.20.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = { Name = local.name }
}

resource "aws_subnet" "private_app" {
  count             = length(local.azs)
  vpc_id            = aws_vpc.main.id
  availability_zone = local.azs[count.index]
  cidr_block        = cidrsubnet(aws_vpc.main.cidr_block, 4, count.index) # /20 per AZ (4,091 IPs)
  tags              = { Name = "${local.name}-app-${local.azs[count.index]}", Tier = "private" }
}

resource "aws_subnet" "private_db" {
  count             = length(local.azs)
  vpc_id            = aws_vpc.main.id
  availability_zone = local.azs[count.index]
  cidr_block        = cidrsubnet(aws_vpc.main.cidr_block, 8, 100 + count.index) # /24 per AZ
  tags              = { Name = "${local.name}-db-${local.azs[count.index]}", Tier = "isolated" }
}

# Free Gateway Endpoints eliminate NAT Gateway data processing fees for S3 & DynamoDB
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.us-east-1.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [for rt in aws_route_table.private : rt.id]
}

resource "aws_vpc_endpoint" "dynamodb" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.us-east-1.dynamodb"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = [for rt in aws_route_table.private : rt.id]
}

# Aurora PostgreSQL with 6-copy storage across 3 AZs, KMS, Deletion Protection & IAM Auth
resource "aws_rds_cluster" "aurora" {
  cluster_identifier                  = "${local.name}-aurora-pg"
  engine                              = "aurora-postgresql"
  engine_version                      = "16.4"
  database_name                       = "orders"
  master_username                     = "pgadmin"
  manage_master_user_password         = true # Auto-managed & rotated in Secrets Manager!
  storage_encrypted                   = true
  kms_key_id                          = aws_kms_key.data.arn
  iam_database_authentication_enabled = true
  deletion_protection                 = true
  backup_retention_period             = 35
  preferred_backup_window             = "03:00-04:00"
  copy_tags_to_snapshot               = true
  db_subnet_group_name                = aws_db_subnet_group.db.name
  vpc_security_group_ids              = [aws_security_group.db.id]
  enabled_cloudwatch_logs_exports     = ["postgresql"]

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_rds_cluster_instance" "writer_and_readers" {
  count              = 2 # 1 Writer + 1 Multi-AZ Reader (promote in < 30s)
  identifier         = "${local.name}-aurora-${count.index}"
  cluster_identifier = aws_rds_cluster.aurora.id
  instance_class     = "db.r7g.xlarge" # Graviton3 ARM64: ~20% cheaper & faster than r6i!
  engine             = aws_rds_cluster.aurora.engine
  engine_version     = aws_rds_cluster.aurora.engine_version
  performance_insights_enabled          = true
  performance_insights_retention_period = 7
}
```

---

## B.3 Multi-Region DR Failover Runbook (Aurora Global DB + Route 53)

**Scenario:** Primary region `us-east-1` suffers a total outage. Promote secondary region `eu-west-1` with **RPO < 1s** and **RTO < 15 min**.

```bash
# 1. Verify secondary replication lag BEFORE failover (if primary control plane is reachable)
aws rds describe-global-clusters \
  --global-cluster-identifier prod-orders-global \
  --region eu-west-1 \
  --query "GlobalClusters[0].GlobalClusterMembers[].{ARN:DBClusterArn,IsWriter:IsWriter,WriteFwd:GlobalWriteForwardingStatus}"

# 2. Unplanned Failover: detach & promote eu-west-1 secondary cluster to standalone WRITER
aws rds remove-from-global-cluster \
  --global-cluster-identifier prod-orders-global \
  --db-cluster-identifier arn:aws:rds:eu-west-1:123456789012:cluster:prod-orders-eu \
  --region eu-west-1

# 3. Wait until cluster is available and accepts writes
aws rds wait db-cluster-available \
  --db-cluster-identifier prod-orders-eu \
  --region eu-west-1

# 4. Verify write readiness with smoke query via SSM/bastion
psql "host=prod-orders-eu.cluster-xxxx.eu-west-1.rds.amazonaws.com dbname=orders sslmode=verify-full" \
  -c "SELECT pg_is_in_recovery(), now();"

# 5. Shift 100% Route 53 traffic to eu-west-1 (if health check hasn't already flipped)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z0123456789EXAMPLE \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.company.com",
        "Type": "A",
        "SetIdentifier": "eu-west-1-primary",
        "Weight": 100,
        "AliasTarget": {
          "HostedZoneId": "Z32O12XQLNTSW2",
          "DNSName": "prod-alb-eu.eu-west-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }]
  }'

# 6. Post-incident: Scale up eu-west-1 EKS/ASG warm standby capacity to 100%
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name prod-api-eu-asg \
  --desired-capacity 40 --min-size 20 --region eu-west-1
```

---

## B.4 FinOps Cost-Optimization Playbook (Concrete Dollar & % Math)

Realistic baseline: **$100,000/month** AWS bill (EKS + EC2 + RDS + S3 + NAT + Logs).

| Optimization Lever | Concrete Action | Monthly Savings ($) | % Saved on Line Item |
|---|---|---|---|
| **1. Graviton3/4 Migration** | Move stateless EKS & Aurora from `m6i`/`r6i` → `m7g`/`r7g` ARM64 | `~$9,000/mo` | **~20%–35% better price/perf** |
| **2. Compute Savings Plans** | 1-yr No-Upfront commitment covering 70% steady-state baseline | `~$10,500/mo` | **~28%–32% off On-Demand** |
| **3. Spot Instances (Karpenter)** | Run CI/CD, batch, and 30% burst stateless API pods on Spot | `~$6,500/mo` | **~60%–80% off On-Demand** |
| **4. S3 Gateway Endpoint** | Route `50 TB/mo` S3 traffic via free Gateway Endpoint instead of NAT (`$0.045/GB`) | `~$2,250/mo` | **100% of NAT S3 data fee** |
| **5. S3 Bucket Keys + Intelligent-Tiering** | Cut KMS API calls by 99% + auto-tier cold objects (>30d) | `~$1,800/mo` | **~40%–99% on KMS & cold S3** |
| **6. EBS `gp2` → `gp3`** | Migrate 100 TB volumes (`$0.10/GB` → `$0.08/GB`, free 3k IOPS) | `~$2,000/mo` | **20% flat + faster baseline** |
| **7. CloudWatch Logs Retention & Tier** | Set 30-day retention + move verbose debug logs to **Infrequent Access** log class (`50%` cheaper ingestion) | `~$1,400/mo` | **~50% on log ingestion** |
| **8. Delete Idle Resources** | Unattached EBS, idle NAT GWs, orphaned snapshots, old Load Balancers | `~$1,100/mo` | **100% pure waste removed** |
| **Total Monthly Savings** | | **`~$34,550/mo` (`~$415k/yr`)** | **`~34.5%` total bill reduction** |

---

# DEEP DIVE PART C: REFERENCE ARCHITECTURES & SYSTEM DESIGN CASE STUDIES

## C.1 Case Study 1: Global Multi-Region Active-Active Payments & Ledger Platform

### Requirements & Scale Targets
- **Traffic:** `50,000 req/s` peak (`30,000` reads/s, `20,000` writes/s) across North America, Europe, and APAC.
- **Availability SLA:** `99.995%` (≤ `26 min/year` downtime).
- **Latency:** `p99 < 80 ms` globally for reads, `< 150 ms` for idempotent payment authorizations.
- **DR:** **RPO < 1s** (zero lost committed payments via durable regional queues), **RTO < 60s** for regional failover.

### Architecture Diagram

```mermaid
flowchart TB
    U["Global Users / Merchants"] --> R53["Route 53 (Latency-Based + Fast 10s Health Checks)"]
    R53 --> CF["CloudFront + AWS WAF (DDoS Shield Adv + Bot Control)"]

    subgraph R1["Region A: us-east-1 (Active)"]
        APIG1["ALB / API Gateway"] --> EKS1["EKS (Karpenter + Graviton + Pod Identity)"]
        EKS1 --> DDB1["DynamoDB Global Table<br/>(Idempotency & Account State)"]
        EKS1 --> SQS1["SQS FIFO + DLQ<br/>(Async Settlement)"]
        SQS1 --> AUR1["Aurora PostgreSQL Global DB<br/>(WRITER Primary — ACID Ledger)"]
        EKS1 --> K1["MSK / Kinesis → S3 Data Lake"]
    end

    subgraph R2["Region B: eu-west-1 (Active)"]
        APIG2["ALB / API Gateway"] --> EKS2["EKS (Karpenter + Graviton + Pod Identity)"]
        EKS2 --> DDB2["DynamoDB Global Table<br/>(Active-Active <1s)"]
        EKS2 --> AUR2["Aurora PG Global DB<br/>(READER + Write Forwarding)"]
        EKS2 --> K2["S3 CRR (RTC 15-min SLA)"]
    end

    CF --> APIG1
    CF --> APIG2
    DDB1 <-->|"Active-Active Replication (<1s)"| DDB2
    AUR1 -->|"Storage-level Global Replication (<1s)"| AUR2
```

### Capacity & Cost Math (Back-of-the-Envelope)
- **DynamoDB WCU/RCU:** `20,000 writes/s` (avg 1 KB item) = `20,000 WCUs` (global tables use **replicated WCUs** `rWCUs` in both regions!). `30,000` eventual reads/s (avg 2 KB) = `15,000 RCUs`.
- **Aurora Global Ledger:** Async batch writes from SQS FIFO coalesce 20k/s individual events into batched `COPY`/multi-row inserts → `~2,000 TPS` committed ACID ledger entries, comfortably handled by `db.r7g.4xlarge` writer.
- **Storage Growth:** `20,000 tx/s × 86,400 s/day × 500 bytes ≈ 864 GB/day` → archive closed ledger partitions > 90 days to S3 Parquet + Athena/Iceberg (cuts Aurora storage bill by ~80%).

### Key Trade-offs & Justifications
- **Why DynamoDB Global Tables + Aurora Global DB instead of only one?** DynamoDB absorbs massive active-active multi-region traffic for **idempotency keys & low-latency auth state**, while Aurora PostgreSQL guarantees **strict ACID double-entry accounting invariants** (`SUM(debits) == SUM(credits)`).
- **Idempotency is mandatory:** Every payment request carries an `Idempotency-Key` header written with `ConditionExpression: attribute_not_exists(pk)` in DynamoDB. Prevents double-charging on retries or DNS failover!

---

## C.2 Case Study 2: Multi-Account Enterprise Landing Zone & Zero-Trust Egress

### Requirements
- 50+ AWS accounts organized under **AWS Organizations** (`Security`, `SharedServices`, `Network`, `Prod`, `NonProd`, `Sandbox`).
- **Compliance:** PCI-DSS & SOC 2 — **zero direct internet egress** from any application VPC; 100% TLS/DNS inspection; centralized immutable audit logs.

### Architecture Summary

```text
[Management Account (Billing + SCPs Only — ZERO Workloads)]
   ├── OU: Security
   │    ├── Log Archive Account (Central S3 Object Lock Compliance Mode: CloudTrail + VPC Flow + Config)
   │    └── Security Tooling Account (Delegated Admin: GuardDuty, Security Hub, Macie, IAM Access Analyzer)
   ├── OU: Infrastructure
   │    └── Network Hub Account (Transit Gateway + Route 53 Resolver + Inspection VPC + GWLB + Network Firewall)
   ├── OU: Workloads-Prod (Strict SCPs: No IAM users, No public S3, Region-locked, IMDSv2 required)
   │    └── 15 Microservice Accounts (No IGW! All 0.0.0.0/0 → TGW → Inspection VPC)
   └── OU: Sandbox (Auto-nuke nightly + $500/mo AWS Budgets hard alert)
```

- **Centralized Interface VPC Endpoints:** Instead of paying `$0.01/hr/AZ` × 50 accounts for `ssm`, `kms`, `secretsmanager`, `ecr.api` Interface Endpoints, host them **once** inside the `Network Hub / SharedServices` VPC and share private DNS zones via **Route 53 Resolver + RAM (Resource Access Manager)** across all 50 accounts — saves **~$4,000+/month** in duplicate ENI charges!
- **Immutable Audit Trail:** S3 Log Archive bucket uses **S3 Object Lock (Compliance Mode)** + KMS CMK — even the Management Account root user cannot delete forensic logs before retention expires.


---

# DEEP DIVE PART D: PRODUCTION OUTAGE & TROUBLESHOOTING PLAYBOOKS

## D.1 Playbook 1: Sudden `503 Slow Down` & KMS Throttling on High-Traffic S3 Bucket
- **Symptom:** App latency spikes from 20 ms to 3s; CloudWatch shows `5xxErrors` on S3 and `KMS.ThrottlingException`.
- **Diagnosis:**
  ```bash
  # Check KMS request volume & throttling metric
  aws cloudwatch get-metric-statistics --namespace AWS/KMS --metric-name ThrottledRequests \
    --start-time $(date -u -v-1H +%Y-%m-%dT%H:%M:%SZ) --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
    --period 60 --statistics Sum
  # Check S3 bucket encryption & whether Bucket Key is enabled
  aws s3api get-bucket-encryption --bucket prod-media-uploads
  ```
- **Root Cause:** Every S3 `GET`/`PUT` invoked KMS `Decrypt`/`GenerateDataKey`, exceeding account KMS RPS quota (`5,500–30,000 req/s`).
- **Fix:** Enable **S3 Bucket Keys** immediately (`BucketKeyEnabled: true`), request a KMS quota increase, and distribute hot S3 key prefixes across multiple top-level prefixes with exponential backoff + jitter in the SDK.

## D.2 Playbook 2: DynamoDB Base Table Writes Throttled Despite 80% Unused Base WCUs
- **Symptom:** `ProvisionedThroughputExceededException` on `PutItem` even though base table `ConsumedWriteCapacityUnits` is far below provisioned WCUs.
- **Diagnosis:**
  ```bash
  # Inspect WriteThrottleEvents specifically on GSIs!
  aws cloudwatch get-metric-statistics --namespace AWS/DynamoDB \
    --metric-name WriteThrottleEvents \
    --dimensions Name=TableName,Value=Orders Name=GlobalSecondaryIndexName,Value=StatusIndex \
    --start-time $(date -u -v-30M +%Y-%m-%dT%H:%M:%SZ) --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
    --period 60 --statistics Sum
  ```
- **Root Cause:** **GSI back-pressure** — `StatusIndex` was under-provisioned (or has a hot partition key like `status = "PENDING"`), filling the internal replication buffer and throttling base table writes!
- **Fix:** Immediately raise GSI WCUs (or switch table to `PAY_PER_REQUEST` On-Demand). Long-term: avoid low-cardinality GSI partition keys (`PENDING`/`DONE`); use write sharding (`PENDING#0..9`) or a sparse index (only write attribute while item is pending, `REMOVE` when completed!).

## D.3 Playbook 3: Asymmetric Routing Drops Traffic After Adding Second AZ Firewall
- **Symptom:** TCP handshakes succeed intermittently (~50% packet loss) between Spoke VPC A (AZ-a) and Spoke VPC B (AZ-b) after enabling centralized Transit Gateway Inspection VPC.
- **Diagnosis:**
  ```bash
  # Check ApplianceModeSupport on the Inspection VPC TGW attachment
  aws ec2 describe-transit-gateway-vpc-attachments \
    --filters "Name=tag:Name,Values=inspection-vpc-att" \
    --query "TransitGatewayVpcAttachments[].{Id:TransitGatewayAttachmentId,ApplianceMode:Options.ApplianceModeSupport}"
  # Run VPC Reachability Analyzer between exact source & dest ENIs
  aws ec2 create-network-insights-path --source eni-aaa --destination eni-bbb --protocol tcp --destination-port 443
  ```
- **Root Cause:** `ApplianceModeSupport` was `disable` (default!). Forward flow hit Firewall AZ-a; return flow hit Firewall AZ-b (which had no TCP state entry and dropped the `SYN-ACK`).
- **Fix:**
  ```bash
  aws ec2 modify-transit-gateway-vpc-attachment \
    --transit-gateway-attachment-id tgw-attach-0123456789abcdef0 \
    --options ApplianceModeSupport=enable
  ```

## D.4 Playbook 4: Lambda Burst Crashes RDS/Aurora (`FATAL: too many connections`)
- **Symptom:** During a traffic spike, Lambda scales from 20 to 1,500 concurrent invocations; Aurora CPU spikes to 100% and APIs return HTTP 500 with `remaining connection slots are reserved for non-replication superuser connections`.
- **Diagnosis:**
  ```bash
  aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name DatabaseConnections \
    --dimensions Name=DBClusterIdentifier,Value=prod-aurora-pg \
    --start-time $(date -u -v-30M +%Y-%m-%dT%H:%M:%SZ) --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
    --period 60 --statistics Maximum
  ```
- **Root Cause:** Each Lambda microVM opens its own persistent DB connection pool (`1,500 × 5 = 7,500 connections`), exhausting `max_connections` (~1,000–5,000 depending on instance size).
- **Fix:**
  1. Emergency: Cap Lambda **Reserved Concurrency** (e.g., `150`) to immediately protect the DB.
  2. Permanent: Place **RDS Proxy** in front of Aurora, set app pool size to `1` per Lambda container, and reuse connections outside the handler.

## D.5 Playbook 5: EKS Pods Stuck in `Pending` (`Too many pods` / IP Exhaustion)
- **Symptom:** New Pods stay in `Pending`; `kubectl describe pod` shows `Insufficient vpc.amazonaws.com/pod-ips` or `Failed to assign an IP address to container`.
- **Diagnosis:**
  ```bash
  # Check subnet available IP count
  aws ec2 describe-subnets --subnet-ids subnet-0abc123 --query "Subnets[].AvailableIpAddressCount"
  # Check aws-node (VPC CNI) env configuration
  kubectl -n kube-system get ds aws-node -o jsonpath='{.spec.template.spec.containers[0].env}' | jq
  ```
- **Root Cause:** Small private subnet (`/24`) exhausted all 251 usable IPs, OR EC2 instance ENI slot limit hit without Prefix Delegation.
- **Fix:** Enable **VPC CNI Prefix Delegation** (`ENABLE_PREFIX_DELEGATION=true`, `WARM_PREFIX_TARGET=1`) on Nitro instances (multiplies pod capacity ~16× per node) and/or configure **Custom Networking** with a secondary `100.64.0.0/16` CIDR exclusively for Pods.

---

# DEEP DIVE PART E: 25+ SENIOR & ARCHITECT INTERVIEW QUESTIONS & DEEP ANSWERS

1. **Q: Why does a VPC Peering connection fail when `A ↔ B` and `B ↔ C` are peered and `A` tries to reach `C`?**
   **A:** AWS VPC Peering is strictly **non-transitive** by design at the hypervisor/control-plane level. Even if you add static routes in `A`'s route table pointing `C`'s CIDR to `pcx-A-B`, packets are dropped at `B`. Use **AWS Transit Gateway** (hub-and-spoke transitive routing) or **PrivateLink** (if only exposing a single service endpoint).

2. **Q: In IAM, why can a same-account S3 bucket policy grant access to an IAM user without an identity policy, whereas a cross-account request fails?**
   **A:** Within the **same account**, IAM evaluates the **union** of identity-based and resource-based policies (provided no explicit deny, SCP, boundary, or session policy blocks it). **Cross-account**, AWS requires **both** the caller's identity policy (in Account A) *and* the resource policy (in Account B) to explicitly allow the action — preventing accidental privilege injection or confused-deputy attacks.

3. **Q: What is the Confused Deputy problem in IAM and how do you eliminate it?**
   **A:** A third-party SaaS/service holds a trusted IAM role in your account (`sts:AssumeRole`). An attacker tricks that SaaS into using your Role ARN to access your resources on behalf of the attacker's tenant. **Fix:** Always require `Condition: { "StringEquals": { "sts:ExternalId": "<unique-random-secret>" } }` in the role's trust policy (and `aws:SourceAccount` / `aws:SourceArn` for AWS service principals like CloudTrail/S3/SNS).

4. **Q: Why do SCPs NOT restrict the AWS Organizations Management Account?**
   **A:** By AWS design, SCPs apply only to **member accounts** to guarantee you can never accidentally lock yourself out of administering the Organization itself. Therefore: **never run production workloads in the Management Account** and lock its root user with hardware MFA + strict alerting.

5. **Q: When would you choose KMS Asymmetric Keys over Symmetric Keys?**
   **A:** Use **Symmetric** (AES-256-GCM) for almost all encrypt/decrypt workflows (S3, EBS, RDS, envelope encryption). Use **Asymmetric** (RSA / ECC) when you need **digital signatures/verification** (code signing, JWT signing, webhook authenticity) or when an external party must encrypt data with your **public key** without ever having IAM decrypt access to your private key.

6. **Q: Explain Envelope Encryption in AWS KMS step by step.**
   **A:** KMS never encrypts large payloads directly (4 KB API limit!). Instead: (1) App calls `kms:GenerateDataKey`, (2) KMS returns a **Plaintext DEK** + **Encrypted DEK** (encrypted under the KMS CMK), (3) App encrypts the 10 GB file locally in memory using the Plaintext DEK, (4) App **zeroes/discards the Plaintext DEK** and stores `[Ciphertext File + Encrypted DEK]` together. To decrypt, app calls `kms:Decrypt` on only the tiny Encrypted DEK.

7. **Q: How does S3 Strong Read-After-Write Consistency work and are there any edge cases?**
   **A:** Since December 2020, S3 provides **strong read-after-write consistency** for all `PUT`, overwrite `PUT`, `DELETE`, and `LIST` operations across all regions at zero extra cost. **Edge case:** Bucket configuration changes (e.g., bucket policy, lifecycle rules, ACL updates, CORS) and **CRR replication** are still *eventual* — wait briefly before asserting policy changes in tests.

8. **Q: Why is CloudFront Origin Access Control (OAC) preferred over legacy Origin Access Identity (OAI)?**
   **A:** OAC supports **all AWS regions** (including opt-in regions), **SSE-KMS encrypted S3 objects** (OAI could *not* sign SigV4 requests for KMS!), HTTP `PUT`/`POST`/`DELETE` methods, and short-term credential rotation via SigV4.

9. **Q: How do you protect an ALB from being bypassed directly when fronted by CloudFront?**
   **A:** Three-layer defense: (1) **AWS Managed Prefix List** (`com.amazonaws.global.cloudfront.origin-facing`) on the ALB Security Group allowing port 443 *only* from CloudFront edge IPs, (2) CloudFront injects a custom secret header (`X-Origin-Verify: <secret>` rotated via Secrets Manager), and (3) ALB Listener Rule returns `403 Forbidden` if that header is missing or invalid.

10. **Q: Explain the difference between ALB and NLB TLS termination and client IP preservation.**
    **A:** ALB always terminates TLS at Layer 7 and adds `X-Forwarded-For` header with client IP. NLB operates at Layer 4: for TCP passthrough, it preserves the **real client source IP** natively (for Instance targets; for IP targets, enable **Proxy Protocol v2**). NLB can also terminate TLS for low-latency mTLS/gRPC backends.

11. **Q: Why can't you reduce the size of an existing EBS volume directly?**
    **A:** EBS block volumes are formatted with OS filesystems (ext4/XFS) whose metadata may reside anywhere across blocks. AWS only supports **growing** volumes online (zero downtime). To shrink: create a smaller new volume, format it, `rsync` data over, unmount/remount, and delete the old volume.

12. **Q: `gp2` vs `gp3` vs `io2 Block Express` — exact decision matrix?**
    **A:** **`gp3`** is the default for 95% of workloads (`$0.08/GB`, 3,000 IOPS & 125 MB/s baseline *included*, independent scaling up to 16,000 IOPS & 1,000 MB/s). **`gp2`** is legacy (`$0.10/GB`, burst credits tied to disk size). **`io2 Block Express`** is for mission-critical Oracle/SAP/OLTP needing **> 16k IOPS (up to 256k), sub-ms latency, 99.999% durability, or EBS Multi-Attach**.

13. **Q: Why does a DynamoDB `Scan` with `FilterExpression` still cost the same RCUs as a full table scan?**
    **A:** DynamoDB **reads the entire page of items from disk FIRST**, charges RCUs for every byte read, and **only THEN** evaluates `FilterExpression` to discard non-matching items before returning the JSON response.

14. **Q: How do you model a many-to-many relationship in DynamoDB (Single-Table Design)?**
    **A:** Use an **Adjacency List pattern**:
    - Entity A item: `PK = USER#123`, `SK = PROFILE`
    - Edge item: `PK = USER#123`, `SK = GROUP#456`
    - Reverse lookup via **GSI (Inverted Index)**: swap `GSI1PK = SK`, `GSI1SK = PK` → query `GSI1PK = GROUP#456` to get all users in that group in **O(1) single Query**.

15. **Q: When does DynamoDB `TransactWriteItems` fail with `TransactionCanceledException`?**
    **A:** Four common reasons: (1) A `ConditionCheck` failed, (2) Two concurrent transactions collided on the same item (`TransactionConflict`), (3) Item count exceeded `100` items or `4 MB` total payload, or (4) Insufficient WCUs (remember transactional writes cost **`2× WCUs`**!).

16. **Q: What happens during an Aurora MySQL/PostgreSQL writer instance failover?**
    **A:** Because storage is decoupled (6 copies across 3 AZs), Aurora detects unhealthy writer → promotes the highest-priority reader in the **same cluster** → updates the **Cluster Endpoint DNS** (`writer`) within **~10–30 seconds**. Zero data loss (shared storage!). With **RDS Proxy**, client TCP connections are pinned/preserved during the swap, slashing app-perceived failover time by up to 66%.

17. **Q: Compare SQS Standard vs SQS FIFO throughput and deduplication.**
    **A:** **Standard:** nearly unlimited TPS, best-effort ordering, **at-least-once** delivery. **FIFO:** exact ordering per `MessageGroupId`, exactly-once processing (5-minute deduplication window), default `300 msg/s` (or `3,000 msg/s` batched), up to **`70,000+ msg/s` with High Throughput FIFO mode** (partitioned by `MessageGroupId`).

18. **Q: SQS + SNS Fan-Out vs EventBridge — which one should you pick?**
    **A:** **SNS → SQS Fan-Out:** highest throughput, lowest cost, simple topic/attribute filtering when *you* own producer and consumers. **EventBridge:** schema registry, **content-based JSON filtering** across any field, **Archive & Replay**, **100+ SaaS/AWS event sources**, API Destinations with OAuth, cross-account event buses — ideal for enterprise decoupled event-driven architectures.

19. **Q: What is the difference between SQS `VisibilityTimeout` and `ReceiveMessageWaitTimeSeconds`?**
    **A:** **`ReceiveMessageWaitTimeSeconds`** (max 20s) enables **Long Polling** — reduces empty API calls & saves money. **`VisibilityTimeout`** (default 30s, max 12h) is the invisible lock period after a worker receives a message so no *other* worker processes it concurrently. **Rule:** Set `VisibilityTimeout ≥ 6×` your Lambda/worker timeout!

20. **Q: How do you safely deploy a breaking change to an AWS Lambda function running behind API Gateway?**
    **A:** Publish an immutable **Lambda Version** → point a **Lambda Alias** (`prod`) with **weighted traffic shifting** (`90%` v1 / `10%` v2) managed by **CodeDeploy** canary deployment + CloudWatch Alarm auto-rollback on `5xx` or `p99` spike.

21. **Q: Why does AWS SnapStart break naive Java/Python security code?**
    **A:** SnapStart takes a memory snapshot *after* init and clones it to thousands of executions. Any `UUID.randomUUID()`, `Random` seed, TLS session token, or DB connection created at module/class init time is **reused identically** across every restored container! Always regenerate random seeds/connections in `afterRestore` lifecycle hooks.

22. **Q: Karpenter vs EKS Cluster Autoscaler — why did enterprises migrate to Karpenter?**
    **A:** Cluster Autoscaler operates slowly through **EC2 Auto Scaling Groups** (fixed instance types, slow scale-up, poor bin-packing). **Karpenter** talks **directly to EC2 `CreateFleet` API** — launches right-sized instances (Spot + On-Demand + Graviton) tailored to exact pending Pod CPU/RAM requests in **~30–45 seconds**, and **consolidates/bin-packs underutilized nodes** automatically.

23. **Q: How do you prevent SSRF attacks from stealing EC2 IAM Role credentials?**
    **A:** Enforce **IMDSv2** (`http_tokens = "required"`, `http_put_response_hop_limit = 1` for non-container hosts) via **SCP** across the entire Organization. IMDSv2 requires an HTTP `PUT` request with a custom header (`X-aws-ec2-metadata-token-ttl-seconds`) to obtain a session token — simple `GET`-based SSRF exploits cannot send `PUT` or custom headers!

24. **Q: How do you migrate a 100 TB on-premises database to Aurora with near-zero downtime?**
    **A:** Use **AWS DMS (Database Migration Service)** with **Full Load + Ongoing CDC (Change Data Capture)**: (1) If heterogeneous (e.g., Oracle → Aurora PG), convert schema/procs first with **AWS SCT (Schema Conversion Tool)**, (2) Run DMS Full Load (for >10 TB, consider AWS Snowball Edge for initial bulk seed), (3) Let CDC stream live deltas until replication lag ≈ 0, (4) Pause app writes briefly during maintenance window, verify row counts/checksums, cut over DNS/endpoints.

25. **Q: Explain AWS Control Tower vs raw AWS Organizations + Terraform.**
    **A:** **Control Tower** is an opinionated automation wrapper *on top of* AWS Organizations that sets up your landing zone in ~60 minutes (Log Archive, Audit accounts, Account Factory, prebuilt Preventive SCPs & Detective Config Rules). Most enterprises use **Control Tower + AFT (Account Factory for Terraform)** to combine turnkey governance with GitOps custom account vending.

26. **Q: Why does cross-AZ data transfer quietly become 10%–20% of an AWS bill, and how do you eliminate it?**
    **A:** AWS charges **`$0.01/GB` out + `$0.01/GB` in = `$0.02/GB` round-trip** whenever traffic crosses AZ boundaries (EC2↔EC2, EKS↔RDS, NAT GW↔EC2). **Fixes:** (1) Enable **Kubernetes Topology Aware Routing** on EKS Services, (2) Put **1 NAT Gateway per AZ**, (3) Use **ALB cross-zone LB carefully** (or disable for massive internal NLB traffic), (4) Use **S3/DynamoDB Gateway Endpoints** (free), (5) Read from **local-AZ Aurora/ElastiCache replicas**.

27. **Q: What is the exact difference between AWS WAF, AWS Shield Standard, and AWS Shield Advanced?**
    **A:** **Shield Standard:** free, always-on L3/L4 SYN-flood/UDP reflection DDoS protection. **Shield Advanced** (`$3,000/mo`): 24/7 DDoS Response Team (SRT), cost protection credits against DDoS-induced auto-scaling bills, Route 53/CloudFront/ALB deep L3/L4/L7 telemetry. **AWS WAF:** L7 HTTP rules (SQLi, XSS, rate-limiting per IP, geo-blocking, managed Bot Control).


---

# DEEP DIVE PART F: SECURITY, OBSERVABILITY, STEP FUNCTIONS, MIGRATION & QUICK REFERENCE

## F.1 Event-Driven Security & Compliance Architecture

```mermaid
flowchart LR
    CT["CloudTrail Org Trail<br/>(All Regions + Data Events)"] --> S3["Central Log Archive S3<br/>(Object Lock Compliance + KMS)"]
    GD["GuardDuty<br/>(VPC Flow + DNS + K8s + S3)"] --> SH["Security Hub<br/>(CIS / PCI-DSS / NIST Score)"]
    CFG["AWS Config<br/>(Drift & Rule Eval)"] --> SH
    MAC["Macie<br/>(S3 PII Discovery)"] --> SH
    IAA["IAM Access Analyzer<br/>(External & Unused Access)"] --> SH
    SH --> EB["EventBridge Custom Bus"]
    EB --> SFN["Step Functions / Lambda<br/>(Auto-Remediation: Revoke SG 0.0.0.0/0,<br/>Quarantine EC2, Rotate Key)"]
    EB --> SIEM["SOC / PagerDuty / Slack"]
```

- **GuardDuty:** Agentless threat detection using ML + threat intel feeds on CloudTrail management/S3/EKS audit logs, DNS logs, and VPC Flow Logs (zero performance impact on workloads).
- **AWS Config:** Records point-in-time resource configuration timeline (critical for *"who changed this Security Group at 2 AM last Tuesday?"* audits).
- **IAM Access Analyzer:** Uses **automated reasoning (SMT math solver)** to *mathematically prove* whether an S3 bucket, KMS key, IAM role, or Lambda policy grants unintended public/cross-account access.
- **Auto-Remediation Rule of Thumb:** Alert-only for production IAM/DB changes; auto-remediate *only* unambiguous misconfigurations (e.g., public S3 ACL on non-public-flagged bucket, `0.0.0.0/0` SSH port 22 SG rule in dev/prod).

---

## F.2 Observability & CloudWatch Logs Insights Cookbook

### Key Production Queries (Copy-Paste Ready)

```text
# 1. Top 20 slowest Lambda invocations + cold start detection
filter @type = "REPORT"
| stats count() as calls,
        pct(@duration, 50) as p50_ms,
        pct(@duration, 95) as p95_ms,
        pct(@duration, 99) as p99_ms,
        sum(ispresent(@initDuration)) as cold_starts,
        max(@maxMemoryUsed / 1024 / 1024) as max_mem_mb
  by bin(5m)
| sort @timestamp desc

# 2. Find top 10 source IPs causing HTTP 5xx / 4xx in ALB access logs (via Athena/Logs)
filter status >= 500
| stats count(*) as err_count by client_ip, target_status_code, request_uri
| sort err_count desc
| limit 10

# 3. VPC Flow Logs: detect top REJECTed destination ports (SG/NACL debugging!)
filter action = "REJECT"
| stats count(*) as drops by srcaddr, dstaddr, dstport, protocol
| sort drops desc
| limit 20

# 4. Identify Lambda functions over-provisioned on RAM (quick FinOps win!)
filter @type = "REPORT"
| stats avg(@memorySize / 1024 / 1024) as alloc_mb,
        max(@maxMemoryUsed / 1024 / 1024) as used_mb,
        (avg(@memorySize) - max(@maxMemoryUsed)) / avg(@memorySize) * 100 as waste_pct
  by @log
| sort waste_pct desc
```

### Distributed Tracing (X-Ray / OpenTelemetry)
- Use **AWS Distro for OpenTelemetry (ADOT)** sidecar/layer (vendor-neutral, exports to X-Ray, Datadog, Grafana Tempo, or Jaeger without code changes).
- **Sampling strategy:** Sample `100%` of errors (`5xx`, exceptions) and `1%–5%` of normal `200 OK` requests (**tail-based sampling** in OpenTelemetry Collector) to keep observability costs down while never missing a failure trace.

---

## F.3 Step Functions: Standard vs Express & Saga Pattern

| Dimension | Step Functions **Standard** | Step Functions **Express** |
|---|---|---|
| **Max Duration** | **1 year** | **5 minutes** |
| **Execution Semantics** | **Exactly-once** | **At-least-once** (Async) / **At-most-once** (Sync) |
| **Max Rate** | `2,000` starts/sec | **`100,000+` starts/sec** |
| **Pricing** | Per **state transition** (`$0.025 / 1,000`) | Per **request + duration** (much cheaper at high TPS!) |
| **Best For** | Long-running orders, human approvals, ETL, **Saga compensations** | High-volume streaming enrichment, API orchestration, IoT |

### Distributed Saga Pattern (No 2PC Across Microservices)
1. `ReserveInventory` → success → `ChargePayment` → success → `CreateShipment` → **Done**.
2. If `CreateShipment` fails after retries:
   - Step Functions executes **`Catch` → compensating transactions in reverse order**:
   - `RefundPayment` (idempotent!) → `ReleaseInventory` (idempotent!) → `MarkOrderFailed` → Notify customer.
3. Every step uses an **idempotency key (`order_id + step_name`)** so safe retries never double-charge or double-refund.

---

## F.4 Compute Decision Matrix: Lambda vs Fargate vs EKS vs EC2

| Criterion | AWS Lambda | ECS on Fargate | Amazon EKS | Amazon EC2 |
|---|---|---|---|---|
| **Ops Overhead** | Minimal | Very Low | Medium–High | High |
| **Max Runtime** | **15 minutes** | Unlimited | Unlimited | Unlimited |
| **Scale-to-Zero** | **Yes (instant)** | No (min 1 task, or slow) | No (Karpenter ~35s) | No |
| **Cold Start** | 100ms–3s (SnapStart `<200ms`) | ~15–30s task pull | ~1–5s pod (warm node) | ~30–90s VM boot |
| **Max CPU / RAM** | `10 GB RAM` (~6 vCPU) | `16 vCPU / 120 GB` | Cluster-scale (GPUs, TPUs) | Bare metal (`192+ vCPU / 24 TB`) |
| **Pricing Model** | Per ms + invocations | Per vCPU-sec + GB-sec | `$0.10/hr` control plane + nodes | Per sec/hr + SP/Spot |
| **Ideal Workload** | Event handlers, glue, cron, spiky APIs | Microservices without K8s team | Multi-team platform, Helm, GitOps, GPU AI | Legacy OS, stateful licensing, HPC |

---

## F.5 AWS 7 Rs Cloud Migration Framework & Strategy

| Strategy (R) | Description | Effort | Cloud Benefit | Example |
|---|---|---|---|---|
| **1. Rehost** ("Lift & Shift") | Move VMs as-is via **AWS MGN (Application Migration Service)** | Low | Fast DC exit, moderate savings | Legacy Windows/Linux ERP |
| **2. Relocate** | Hypervisor-level move (VMware Cloud on AWS / EKS container shift) | Very Low | Zero app rewrite | VMware estate exit |
| **3. Replatform** ("Lift & Reshape") | Swap managed infra without changing core code (EC2 DB → RDS, IIS → Elastic Beanstalk) | Medium | Lower ops toil + HA | Self-managed Postgres → Aurora |
| **4. Repurchase** | Replace custom/legacy app with SaaS | Low–Med | Zero maintenance | On-prem CRM → Salesforce |
| **5. Refactor / Re-architect** | Break monolith into serverless / microservices / DynamoDB / SQS | High | Maximum elasticity & cost/perf | Monolith → EKS + Aurora + Events |
| **6. Retain** | Keep on-prem (compliance, low ROI, retiring soon) | None | Avoid wasted effort | Mainframe scheduled for sunset |
| **7. Retire** | Decommission zombie/unused servers | Low | **100% immediate cost savings** | Unused legacy test apps (~15–20% of estate!) |

---

## F.6 Well-Architected 6-Pillar Rapid Review Checklist

1. **Operational Excellence:** IaC 100% (Terraform/CDK) · CI/CD with canary & automated rollback · Runbooks tested via GameDays · Centralized structured JSON logs.
2. **Security:** Multi-account Organizations + SCPs · Zero static IAM keys (OIDC/SSO/Roles) · IMDSv2 enforced · KMS CMK + S3 Bucket Keys · CloudTrail + GuardDuty + Security Hub.
3. **Reliability:** Multi-AZ minimum (3 AZs) · Explicit `RTO`/`RPO` per tier · Automated backups + tested restores · Backoff + jitter + circuit breakers + DLQs · Quotas monitored.
4. **Performance Efficiency:** Graviton ARM64 · Right-sized storage (`gp3`/`io2`) · CDN caching (CloudFront) · Read replicas / ElastiCache / DAX · Async decoupling (SQS/Kinesis).
5. **Cost Optimization:** Compute Savings Plans + Spot · S3 Gateway Endpoints + Intelligent-Tiering · Idle resource reaper · Log retention policies · Tagging & FinOps allocation.
6. **Sustainability:** Graviton (up to **60% less energy**) · Scale-to-zero serverless · Auto-stop dev/staging off-hours · High bin-packing utilization via Karpenter.

---

## F.7 Dense AWS Service Limits & Numbers Cheat Table (Memorize for Interviews)

| Service | Critical Number / Limit |
|---|---|
| **VPC** | 5 IPs reserved per subnet · Max 5 CIDRs (soft) · 125 peerings/VPC |
| **S3** | Max object **5 TB** · Single PUT max **5 GB** · Multipart min **5 MB** · **3,500 PUT / 5,500 GET** per prefix · **99.999999999% (11 nines)** durability |
| **EBS** | `gp3`: 3,000 IOPS + 125 MB/s free baseline (max 16k IOPS / 1,000 MB/s) · Single AZ only |
| **DynamoDB** | Max item **400 KB** · Max `TransactWriteItems` **100 items / 4 MB** · Single partition max **10 GB / 3k RCU / 1k WCU** · Streams TTL **24h** |
| **RDS / Aurora** | Aurora storage: **6 copies / 3 AZs**, write quorum **4/6**, read quorum **3/6**, max **15** replicas, max **128 TB** |
| **Lambda** | Max runtime **15 min** · RAM **128 MB – 10,240 MB** · Ephemeral `/tmp` up to **10 GB** · Sync payload **6 MB** (Async **256 KB**) |
| **SQS** | Max message **256 KB** (use S3 Extended Client for up to 2 GB) · Retention **1 min – 14 days** (default 4 days) · Long poll max **20s** · Visibility max **12h** |
| **API Gateway** | Default integration timeout **29s** (can increase via support) · Payload max **10 MB** · Throttling **10,000 RPS** default |
| **KMS** | Direct Encrypt/Decrypt payload max **4 KB** (use Envelope Encryption above 4 KB!) |
| **Route 53** | Default health check **30s × 3 = 90s** (Fast **10s × 3 = 30s**) |
| **IAM** | Max managed policy size **6,144 chars** · Max inline role policy **10,240 chars** · STS temp creds max **12h** (console) / **1–36h** (API) |
| **EKS** | Control plane managed across 3 AZs · Add-on `$0.10/hr` per cluster (`~$73/mo`) |


---

# DEEP DIVE PART G: WHITEBOARD SCENARIOS, DISASTER CHECKLISTS & INTERVIEW RED FLAGS

## G.1 Rapid-Fire Whiteboard Scenarios (End-to-End 60-Second Answers)

### Scenario 1: Design a Secure Multi-Tenant SaaS File Upload Service (100M Files/Month)
- **Upload path:** Client hits API Gateway → Lambda verifies JWT & tenant quota → generates **S3 Pre-Signed URL** (`PUT`, 5-min TTL, scoped key `tenants/{tenant_id}/{uuid}`, KMS Bucket Keys ON). **Zero bytes pass through app servers!**
- **Virus/malware scanning:** S3 `ObjectCreated` → EventBridge → SQS → **Lambda/Fargate ClamAV** scanner → tags object `scan=clean` (or moves to quarantine bucket + alerts GuardDuty Malware Protection for S3).
- **Download path:** CloudFront with **OAC** + **Signed Cookies** scoped to `tenants/{tenant_id}/*` so Tenant A can never enumerate or fetch Tenant B's objects.

### Scenario 2: Zero-Downtime Blue/Green Database Schema Migration (500 GB Aurora Table)
- **Problem:** `ALTER TABLE orders ADD COLUMN ...` or changing column type locks writes for 20+ minutes on a hot table.
- **Expand-and-Contract Pattern (Zero Downtime):**
  1. **Expand:** Add new nullable column (instant metadata change in PG 11+ / MySQL 8 `ALGORITHM=INSTANT`).
  2. **Dual-Write:** Deploy app writing to **both** old & new columns.
  3. **Backfill:** Run throttled background batch worker updating historical rows in chunks of `5,000` (check Aurora replica lag `< 100 ms`).
  4. **Verify & Switch Reads:** Compare checksums, flip feature flag to read from new column.
  5. **Contract:** Stop writing old column, drop old column in a later release.
  - For major engine upgrades (e.g., PG 14 → 16), use **Aurora Blue/Green Deployments** (`< 1 min` switchover).

### Scenario 3: Handling Sudden 50× Flash Sale Spike Without Over-Provisioning 24/7
- **Edge absorption:** CloudFront caches product catalog (`Cache-Control: s-maxage=60, stale-while-revalidate=300`) + AWS WAF rate-limits bots.
- **API & Queue shock absorber:** Checkout writes immediately into **SQS FIFO** (or Kinesis) returning `202 Accepted + order_id`; background workers drain at steady safe rate into Aurora/DynamoDB — database **never melts down**.
- **Atomic inventory decrement:** Use DynamoDB conditional update:
  `UpdateExpression: SET stock = stock - :q`, `ConditionExpression: stock >= :q` (prevents overselling under massive concurrency!).
- **Compute elasticity:** Enable **Lambda Provisioned Concurrency** (pre-scheduled 15 min before sale) or **EKS Karpenter** warm node headroom.

### Scenario 4: Auditing Who Deleted a Production S3 Object 3 Days Ago
1. Query **CloudTrail Data Events** (via Athena partitioned on CloudTrail S3 logs) filtering `eventName = 'DeleteObject'` AND `requestParameters.bucketName = 'prod-data'`.
2. Inspect `userIdentity.arn`, `sourceIPAddress`, `userAgent`, and `requestParameters.key`.
3. Recover object immediately using **S3 Versioning** (delete the `DeleteMarker` or copy previous `VersionId`).
4. Prevent recurrence: Enable **MFA Delete** / **Object Lock** + tighten IAM policy denying `s3:DeleteObjectVersion` to everyone except break-glass role.

## G.2 Pre-Production Go-Live Readiness Checklist (AWS)

- [ ] **No Root/IAM Keys:** SSO + IAM Roles + OIDC everywhere; Root locked with hardware MFA.
- [ ] **Network Isolation:** Databases & internal services in isolated private subnets; IMDSv2 enforced; no `0.0.0.0/0` SSH/RDP.
- [ ] **Encryption & Secrets:** KMS CMKs + S3 Bucket Keys; Secrets Manager auto-rotation; TLS 1.2+ enforced at ALB/CloudFront.
- [ ] **Resilience:** Multi-AZ across ≥ 2–3 AZs; Aurora `deletion_protection = true`; automated backups + **tested restore**.
- [ ] **Observability:** Structured JSON logs with retention policy; P1 CloudWatch alarms (5xx, p99, CPU, DB connections, DLQ depth) wired to PagerDuty.
- [ ] **FinOps Guardrails:** AWS Budgets alerts (`50%`, `80%`, `100%` forecasted); cost-allocation tags (`env`, `team`, `service`); S3 Gateway Endpoints enabled.

## G.3 Top 10 AWS Interview Red Flags (Answers That Fail Senior Loops)

| Red Flag Answer | What Strong Seniors Say Instead |
|---|---|
| *"I'll put SSH open to my home IP"* | *"Zero SSH ports — use **SSM Session Manager** with IAM audit logging."* |
| *"I'll add an IAM Allow policy to override a Deny"* | *"Explicit Deny **always wins**; locate and fix the Deny/SCP/Boundary."* |
| *"I'll use a single NAT Gateway to save money"* | *"1 NAT GW **per AZ** avoids cross-AZ outage & `$0.02/GB` cross-AZ fees."* |
| *"I'll peer VPC A→B and B→C so A reaches C"* | *"VPC Peering is **non-transitive** — use **Transit Gateway**."* |
| *"I'll store DB passwords in Lambda env vars"* | *"Use **Secrets Manager** (auto-rotate) + **IAM DB Auth** + **RDS Proxy**."* |
| *"I'll use DynamoDB Scan with FilterExpression"* | *"FilterExpression saves bandwidth, **not RCUs** — design PK/SK/GSI for `Query`."* |
| *"I'll put a CloudFront OAI in front of SSE-KMS S3"* | *"Legacy OAI can't sign KMS — always use **Origin Access Control (OAC)**."* |
| *"I'll run Terraform apply locally with admin keys"* | *"CI/CD via **GitHub OIDC → short-lived STS role**, remote S3+lock state."* |
| *"I'll encrypt 1 GB files directly with `kms:Encrypt`"* | *"KMS API limit is **4 KB** — always use **Envelope Encryption** (`GenerateDataKey`)."* |
| *"I'll pick Multi-AZ RDS for zero-RPO cross-region DR"* | *"Multi-AZ is **same-region** HA only — use **Aurora Global DB** or **DynamoDB Global Tables** for cross-region DR."* |

---

# Crack the Interview: 2025–2026 Deep Research Expansion (AWS)

> **Purpose:** High-signal senior/principal-level preparation reflecting 2025–2026 AWS architect interviews — FinOps unit economics, zero-static-key security, Kubernetes right-sizing, serverless distributed SQL, and deterministic multi-region failover.

---

## H.1 2025–2026 Cloud Architecture Shifts & FinOps Playbook

### The 6 Biggest Shifts in AWS Architect Interviews (2025–2026)

| Shift | Legacy Pattern (2020–2022) | 2025–2026 Interview Standard | Primary Metric / Cost Lever |
|---|---|---|---|
| **CI/CD Auth** | Long-lived IAM User access keys in GitHub/GitLab secrets | **OIDC Federation → STS `AssumeRoleWithWebIdentity`** with exact `sub` claims + permission boundaries | Blast radius = 15–60 min token; 0 rotated static keys |
| **Private Egress** | All S3/ECR/Secrets traffic through NAT Gateways | **Gateway Endpoints ($0)** + **centralized Interface Endpoints (PrivateLink)** in Shared Services VPC | Eliminates `$0.045/GB` NAT processing + `$0.02/GB` cross-AZ fee |
| **EKS Compute** | Cluster Autoscaler + homogeneous x86 Managed Node Groups | **Karpenter v1** (`NodePool`/`EC2NodeClass`) + **Spot diversification** + **Graviton3/4** multi-arch | 40–65% lower compute cost per RPS; sub-60s scale-out |
| **Pod IAM** | IRSA with per-cluster OIDC provider & 4 KB trust policies | **EKS Pod Identity** (`pods.eks.amazonaws.com` + ABAC session tags); IRSA only for Fargate/edge | 1 IAM role across 50+ clusters; zero OIDC URL sprawl |
| **Data Tier** | Provisioned RDS Multi-AZ + manual DynamoDB capacity | **DynamoDB On-Demand** (max throughput caps + warm throughput) + **Aurora Serverless v2** (scale-to-zero) / **Aurora DSQL** | Pay-per-request / ACU-second; active-active multi-region SQL |
| **Multi-Region Failover** | Route 53 DNS failover with `TTL=60s` | **Global Accelerator (Anycast)** or **CloudFront Origin Groups** + **Route 53 ARC** routing controls | Failover RTO: `<30s` deterministic vs 5–30 min DNS cache tail |

### NAT Gateway vs VPC Endpoints / PrivateLink Break-Even Math

- **NAT Gateway:** `~$0.045/hr` (`~$32.85/mo` per AZ) + **`$0.045/GB`** data processed + **`$0.01/GB` each way** if traffic crosses AZs.
- **S3 & DynamoDB Gateway Endpoints:** **`$0.00/hr` + `$0.00/GB`**. Enable in every route table on Day 1 — pure free savings.
- **Interface Endpoints (PrivateLink):** `~$0.01/hr` (`~$7.30/mo` per AZ per service) + **`$0.01/GB`** (first 1 PB).
- **Break-even formula (per AZ, per service):**
  ```text
  $7.30 + ($0.01 × GB) < ($0.045 × GB)
  $7.30 < $0.035 × GB  ⟹  GB > 209 GB/month per AZ
  ```
- **Architect FinOps Rule:**
  1. Always turn on **S3/DynamoDB Gateway Endpoints** immediately.
  2. For services pushing `>209 GB/mo/AZ` (typically `ecr.dkr`, `logs`, `s3` via PrivateLink from on-prem, `kinesis`, `ssm`), attach dedicated Interface Endpoints.
  3. Across **10+ spoke VPCs**, do **NOT** duplicate 15 Interface Endpoints × 3 AZs × 10 VPCs (`450 ENIs = $3,285/mo` idle). Centralize Interface Endpoints in a **Shared Services / Egress VPC** behind Transit Gateway with `private_dns_enabled = false` at spoke level and associate a central **Route 53 Private Hosted Zone (PHZ)** to every spoke VPC.

### Karpenter + Spot + Graviton FinOps Checklist

1. **Architecture:** Build multi-arch container images (`linux/amd64,linux/arm64`) with Docker `buildx` in CI; Graviton3/4 (`m7g`, `c7g`, `r7g`, `m8g`) yields ~20% lower on-demand unit cost and up to 30–40% better price-performance.
2. **Karpenter `NodePool` Strategy:**
   - Separate stateless web/API workloads (Spot-first, `capacity-type: ["spot", "on-demand"]`, weight bias via two NodePools) from stateful/singleton controllers (On-Demand only).
   - Never pin a single instance type on Spot; allow broad `instance-category: ["c", "m", "r"]`, `instance-generation > 5`, `instance-cpu` ranges so Karpenter picks the deepest capacity pool (`price-capacity-optimized`).
   - Enable **`disruption.consolidationPolicy: WhenEmptyOrUnderutilized`** with `consolidateAfter: 1m` (careful with JVM/ML pods that have slow warmup).
   - Pair every deployment with **Pod Disruption Budgets (PDBs)** (`maxUnavailable: 1` or `minAvailable: 80%`) and `topologySpreadConstraints` across AZs so Spot interruptions (2-minute SQS/EventBridge notice) never drop an entire service.
3. **Target Unit Metric:** Track **`$/million requests`**, **`$/GB egress`**, and **`CPU utilization p50/p95 after consolidation`** — not just total monthly AWS bill.

### Quick Reference: DynamoDB On-Demand vs Aurora Serverless v2 vs Aurora DSQL

| Dimension | DynamoDB On-Demand (2025+) | Aurora Serverless v2 | Aurora DSQL (2025 GA) |
|---|---|---|---|
| **Data Model** | Key-Value / Document (single-table design) | PostgreSQL / MySQL compatible | PostgreSQL compatible (distributed SQL) |
| **Scaling Unit** | Request units (no pre-calc needed; supports `WarmThroughput` & `MaxRead/WriteRequestUnits` caps) | `0` to `256` ACUs (0.5 ACU steps; ~2 GiB RAM/ACU; scale-to-zero supported) | Serverless; auto-scales compute & storage independently |
| **Multi-Region** | Global Tables (active-active, **eventual** cross-region by default; strong read option added) | Global Database (active-passive, `<1s` async replication, ~1 min failover) | Active-active multi-region with **strong consistency** (Time Sync clocks + OCC) |
| **Key Gotcha** | Hot partition cap (`3,000 RCU / 1,000 WCU` per partition); `Scan` wastes budget | Cold wake-up (~15s) from `0 ACU`; needs RDS Proxy for connection spikes | Early GA feature gaps (limited PG DDL/FKs/triggers); OCC retry storms on hot rows |
| **Best Fit** | Unpredictable traffic, ultra-low single-digit ms KV lookups, serverless APIs | Spiky relational apps, dev/staging idle DBs, tenant-per-cluster SaaS | Global financial ledgers, high-availability active-active transactional apps |

---

## H.2 10 Verbatim "60-Second Answer vs 3-Minute Deep-Dive" Scripts

### Script 1: OIDC Federation for CI/CD (Zero Static Keys)
- **60-Second Answer:**
  > *"We eliminated long-lived IAM User keys from CI/CD by federating GitHub Actions directly with AWS IAM via OIDC. The workflow exchanges a signed GitHub JWT at `sts:AssumeRoleWithWebIdentity` for a 15-to-60-minute STS session token. We lock down the trust policy using exact `aud` (`sts.amazonaws.com`) and exact `sub` claims like `repo:org/service:environment:production` — never org-wide wildcards. We attach a least-privilege role plus an IAM Permissions Boundary and guard production applies behind GitHub Environment required reviewers and SCPs."*
- **3-Minute Deep-Dive:**
  > *"First, we register the OIDC identity provider `token.actions.githubusercontent.com` in AWS IAM; AWS now verifies GitHub's root CA via its trusted store so thumbprint drift isn't an outage risk. Second, in the IAM trust policy, we enforce `StringEquals` on `aud` and strict `sub` matching — for example, separating `pull_request` (read-only `terraform plan` role) from `ref:refs/heads/main` or `environment:prod` (`apply` role). A huge security trap is using `StringLike` with `repo:my-org/*` or forgetting the branch/environment suffix, which lets any forked or unreviewed PR branch assume prod. Third, we enforce `aws:TagSession` or external IDs where needed, cap `MaxSessionDuration` at 3600s, and use short-lived STS credentials in a **multi-account** setup where CI assumes a runner role in a tooling account that pivots into isolated target accounts via least-privilege deployment roles. Finally, we block static key creation organization-wide via AWS Config rules and SCPs denying `iam:CreateAccessKey` outside break-glass exceptions, and monitor CloudTrail for any `AssumeRoleWithWebIdentity` calls with unexpected `sub` values."*

### Script 2: Eliminating NAT Gateway Costs with VPC Endpoints & PrivateLink
- **60-Second Answer:**
  > *"Whenever I see high NAT Gateway bills, I split egress into three buckets: AWS services with free Gateway Endpoints (S3 and DynamoDB), high-volume AWS APIs that justify Interface Endpoints via PrivateLink, and true public-internet egress. Gateway Endpoints are completely free and remove S3/DynamoDB from NAT immediately. Interface Endpoints cost ~$7.30/month per AZ plus $0.01/GB instead of $0.045/GB on NAT — so the break-even is around 209 GB/month per AZ per service. Across many VPCs, we centralize Interface Endpoints behind Transit Gateway with Route 53 Private Hosted Zones so we don't pay idle ENI fees in every spoke."*
- **3-Minute Deep-Dive:**
  > *"I start with VPC Flow Logs queried in Athena, grouping `bytes` by destination IP/service (cross-referencing AWS `ip-ranges.json`) and checking whether traffic crosses AZs (`$0.02/GB` round-trip penalty on top of NAT). Step one is enabling Gateway Endpoints for S3 and DynamoDB in every private route table — zero cost, instant win, especially for EMR/Glue/EKS/container layers. Step two is auditing the top NAT talkers: typically `ecr.dkr`, `logs`, `monitoring`, `ssm`, and `secretsmanager`. For each service pushing over ~209 GB/month per AZ, PrivateLink Interface Endpoints pay for themselves while also keeping traffic off the public internet. Step three is avoiding 'endpoint sprawl': if we have 25 workload VPCs, putting 10 endpoints × 3 AZs in each costs `750 ENIs ≈ $5,475/month` before a single byte flows. Instead, we deploy one set of endpoints per AZ in a centralized Shared Services VPC, disable `private_dns_enabled` on the endpoint, create Route 53 Private Hosted Zones for each service domain, and associate those PHZs with every spoke VPC. Finally, we keep **one NAT Gateway per AZ** for residual public internet traffic to preserve AZ fault isolation and avoid cross-AZ NAT charges."*

### Script 3: Karpenter + Spot + Graviton FinOps Architecture
- **60-Second Answer:**
  > *"We moved from Cluster Autoscaler to Karpenter v1 combined with Spot diversification and Graviton3/4 ARM nodes, cutting EKS compute spend by roughly 50–60%. Unlike Cluster Autoscaler, Karpenter calls EC2 Fleet directly to launch right-sized nodes in under a minute and continuously consolidates underutilized pods. We isolate stateless services on Spot-first `NodePools` across multiple instance families (`c`, `m`, `r`), keep stateful or slow-start workloads on On-Demand, and ship multi-arch container images via `buildx` so Graviton runs seamlessly."*
- **3-Minute Deep-Dive:**
  > *"Cluster Autoscaler forces you to pre-define rigid ASGs/Managed Node Groups, which wastes memory/CPU on bin-packing mismatches and slows scale-out. Karpenter watches unschedulable pods directly, computes exact CPU/RAM/GPU/topology constraints, and provisions the cheapest matching EC2 instance via `EC2NodeClass` and `NodePool`. For FinOps, we layer three levers: (1) **Spot diversification** — constraining by `instance-category`, `instance-generation > 5`, and `capacity-type: ["spot"]` on weighted NodePools so Karpenter uses `price-capacity-optimized` pools and automatically falls back to On-Demand if Spot capacity dries up. (2) **Consolidation** — `consolidationPolicy: WhenEmptyOrUnderutilized` with `consolidateAfter: 1m`, guarded by PDBs and `do-not-disrupt` annotations on batch jobs that can't checkpoint. (3) **Graviton** — building `linux/amd64,linux/arm64` manifests in CI lets us adopt `m7g`/`c7g`/`r7g` immediately with ~20% lower unit price and better throughput-per-vCPU. On interruptions, we enable SQS + EventBridge Spot interruption handling for 2-minute graceful drains (`preStop` sleep + SIGTERM + ALB deregistration delay tuning). We measure success with OpenCost/Kubecost on `$/million requests`, not just raw EC2 spend."*

### Script 4: EKS Pod Identity vs IRSA
- **60-Second Answer:**
  > *"For new EKS clusters, I default to **EKS Pod Identity** over IRSA. IRSA ties every IAM role's trust policy to a specific cluster's OIDC provider URL, which breaks reusability across 50 clusters and hits the 4,096-byte IAM trust policy limit. EKS Pod Identity runs a lightweight DaemonSet agent that calls the EKS Auth API with a single cluster-agnostic trust principal (`pods.eks.amazonaws.com`), supports cross-cluster role reuse, and adds automatic ABAC session tags (`eks-cluster-name`, `kubernetes-namespace`, `kubernetes-service-account`). I still use IRSA for EKS Fargate or hybrid workloads that can't run the DaemonSet."*
- **3-Minute Deep-Dive:**
  > *"Under IRSA, kubelet mounts a projected OIDC JWT token and the AWS SDK calls `sts:AssumeRoleWithWebIdentity`. The operational pain shows up at multi-cluster scale: every cluster has its own OIDC issuer URL, so either you duplicate IAM roles per cluster or cram dozens of OIDC statements into one trust policy until you hit the 4 KB limit. With EKS Pod Identity, you install the `eks-pod-identity-agent` DaemonSet once, create an IAM role trusting `pods.eks.amazonaws.com` (with `sts:AssumeRole` and `sts:TagSession`), and bind `(cluster, namespace, serviceAccount) → roleArn` via the EKS API (`CreatePodIdentityAssociation`). The agent intercepts credential requests on a link-local endpoint (`169.254.170.23`), calls `eks-auth:AssumeRoleForPodIdentity`, and returns short-lived creds. That unlocks **ABAC** — one IAM role can grant S3 prefix access scoped dynamically to `aws:PrincipalTag/kubernetes-namespace`, collapsing hundreds of per-team roles into a few templates. Two caveats to call out in interviews: (1) AWS SDKs must be recent enough to support the container credentials endpoint, and (2) Fargate doesn't run DaemonSets, so Fargate pods still need IRSA."*

### Script 5: DynamoDB On-Demand Scaling & Guardrails
- **60-Second Answer:**
  > *"With DynamoDB's late-2024 50% On-Demand price drop plus configurable max throughput caps and warm throughput pre-warming, On-Demand is now my default for most new workloads — including predictable spiky apps. The two things interviewers test are **cost runaway protection** and **hot partition physics**: I always set `MaxReadRequestUnits`/`MaxWriteRequestUnits` to cap DDoS/bug spend, pre-warm known traffic launches with `WarmThroughput`, and still design composite partition/sort keys with high cardinality because a single partition caps out at ~3,000 RCU or ~1,000 WCU regardless of billing mode."*
- **3-Minute Deep-Dive:**
  > *"Historically, On-Demand was ~6–7x more expensive than Provisioned at steady utilization and doubled capacity slowly during flash-sale spikes. Today, two updates changed the calculus: (1) base On-Demand pricing dropped significantly, shrinking the break-even gap so teams no longer burn engineering hours tuning Auto Scaling policies for variable traffic; (2) **Account/Table-level Max Throughput** caps prevent a rogue retry loop or DDoS from generating a $100k weekend bill; and (3) **Warm Throughput** lets you pre-warm a table before a major launch so you don't hit initial scaling throttling. However, On-Demand never fixes bad key design. If you have a single tenant or celebrity `user_id` taking 5,000 RPS writes, that single partition throttles at ~1,000 WCU. The fix is write sharding (appending a random suffix `0..N` to PK and scatter-gather reading) or caching hot reads in DAX/ElastiCache. Finally, for Global Tables, remember multi-region replication uses replicated WCUs (rWCUs) and conflict resolution is last-writer-wins unless you enforce application-level versioning/optimistic locks."*

### Script 6: Aurora Serverless v2 (Scale-to-Zero) vs Provisioned vs RDS Proxy
- **60-Second Answer:**
  > *"I use Aurora Serverless v2 when workloads have high peak-to-average ratios (like spiky B2B SaaS, bursty batch ETL, or idle dev/staging environments) because it scales seamlessly in 0.5 ACU steps (~2 GiB RAM/ACU) and supports **scale-to-zero** for non-prod. I always pair it with **RDS Proxy** for Lambda/serverless clients to prevent connection exhaustion. For flat, 24×7 predictable production databases, Provisioned Reserved Instances still beat Serverless v2 by ~30–50% on pure compute cost."*
- **3-Minute Deep-Dive:**
  > *"Aurora Serverless v2 bills per ACU-second and scales vertically in-place without dropping connections or failing over. The 2024–2025 addition of **scale-to-zero (`min_capacity = 0`)** made it killer for ephemeral PR preview environments and staging DBs, with a ~15-second cold wake-up penalty when the first connection hits. For production, I set a safe floor (e.g., `min_capacity = 2–4 ACU`) so the InnoDB/Postgres buffer pool stays warm and p99 latency doesn't spike when traffic returns after an idle night. The classic interview trap is **connection limits**: Postgres `max_connections` scales with instance memory/ACU, so if 500 concurrent Lambdas hit a 2 ACU database, they exhaust connections before ACU even finishes scaling. **RDS Proxy** multiplexes those connections smoothly, masks brief failovers, and enables IAM DB authentication without embedding passwords. Before picking Serverless v2, always run the break-even math: if your DB averages >55% utilization 24×7, Provisioned Graviton (`db.r7g`) + 1-year/3-year RI wins easily on unit cost."*

### Script 7: Aurora DSQL — When to Use It & Trade-Offs
- **60-Second Answer:**
  > *"Aurora DSQL is AWS's serverless, active-active multi-region, PostgreSQL-compatible distributed SQL database with **strong consistency**. It decouples query processors, adjudicators (conflict resolution), journal (durable log), and storage crossbars using Amazon Time Sync hardware clocks and optimistic concurrency control (OCC). I'd pick it for global transactional systems needing zero-RPO active-active writes without managing shards or ACUs — while watching out for OCC retry storms on hot-row contention and early PostgreSQL feature compatibility limits."*
- **3-Minute Deep-Dive:**
  > *"Traditional Aurora gives you multi-AZ synchronous HA within one region, and Global Database gives you `<1s` async replication across regions (meaning RPO > 0 and single-region write leader). DSQL solves the CAP trade-off differently: every transaction gets a commit timestamp from synchronized hardware clocks (similar in spirit to Google Spanner's TrueTime). Because it uses **optimistic concurrency control (OCC)** instead of distributed 2PL locks, read-only queries run lock-free against snapshots, and writes only check for row/key conflicts at commit time in the **Adjudicator** layer. That gives seamless active-active multi-region writes with strong isolation (snapshot isolation) and zero instance/ACU sizing. Where would I *not* use it? (1) Workloads with extreme hot-row contention (e.g., a single global inventory counter updated 5,000 times/sec) — OCC aborts trigger retry storms unless you shard the counter. (2) Lift-and-shift legacy Postgres apps that depend heavily on triggers, stored procedures, foreign keys, extensions, or advisory locks that DSQL restricts. In an interview, framing it as **DSQL vs Aurora Global DB vs DynamoDB Global Tables** immediately signals Principal-level depth."*

### Script 8: Multi-Region Failover — Route 53 vs Global Accelerator vs CloudFront
- **60-Second Answer:**
  > *"Route 53 DNS failover is cheap and works well when a 5–30 minute RTO tail from rogue DNS resolver caching is acceptable. When I need **deterministic sub-30-second failover**, I put **AWS Global Accelerator** (Anycast static IPs over the AWS backbone, TCP/UDP L4) in front of regional ALBs — or **CloudFront with Origin Groups** for HTTP(S) L7 apps that also need edge caching and AWS WAF. I always combine regional failover with **Route 53 Application Recovery Controller (ARC)** routing controls so failover works even if the AWS control plane is degraded."*
- **3-Minute Deep-Dive:**
  > *"The #1 mistake candidates make is saying 'I'll set Route 53 TTL to 10 seconds and get 10-second failover.' In reality, enterprise DNS resolvers, JVMs, and mobile carriers frequently ignore low TTLs and cache records for 5–30 minutes — leaving a blackhole tail during outages. **Global Accelerator** solves that completely by handing clients two static Anycast IPs terminated at the nearest AWS edge PoP; traffic rides AWS's private backbone to healthy regional ALBs, and health-check failover happens inside AWS's data plane in seconds with zero DNS change. Global Accelerator also supports **traffic dials (0–100%)** for smooth regional drains during maintenance. The trade-off is cost (~$0.025/hr fixed + DT-Premium per-GB) and that it operates at L4 (so WAF attaches to the regional ALBs, not the edge). For web/API HTTP(S) traffic, **CloudFront + AWS WAF + Origin Groups** often beats both: you get L7 edge WAF/DDoS protection, caching, TLS termination at the edge, and automatic failover on 5xx/timeouts. For disaster recovery readiness, never rely on mutating DNS/IaC via control-plane APIs during a `us-east-1` outage — use **ARC data-plane routing controls** hosted across 5 independent regional endpoints."*

### Script 9: Designing Zero-Trust Service-to-Service Auth on AWS
- **60-Second Answer:**
  > *"I enforce defense-in-depth with three layers: identity at the workload layer (EKS Pod Identity or Lambda execution roles, never shared secrets), encryption/auth in transit (mTLS via **VPC Lattice** or Istio Ambient Mesh with private CA), and least-privilege network segmentation (security groups + Lattice auth policies + private subnets). Every database call uses IAM DB auth or auto-rotated Secrets Manager credentials, and every cross-account call uses STS temporary creds scoped with SCPs."*
- **3-Minute Deep-Dive:**
  > *"Classic perimeter security ('trusted VPC') fails once an attacker compromises a single pod. Zero-trust starts by giving every microservice a distinct cryptographic identity — via EKS Pod Identity for Kubernetes or IAM Roles Anywhere for on-prem/hybrid workloads. At the service communication layer, **Amazon VPC Lattice** has become a compelling managed alternative to operating full Istio across EKS/ECS/Lambda: it handles service discovery, L7 routing, TLS, and **SigV4 IAM-based auth policies** between services across VPCs and accounts without managing Transit Gateway CIDR overlaps or sidecar CPU overhead. For databases, I prefer IAM DB authentication (15-min tokens) for RDS/Aurora or automatic 30-day rotation in Secrets Manager for legacy apps. Finally, every outbound call is constrained to private endpoints/egress allowlists, and IMDSv2 (`HttpTokens: required`, hop limit `1` on EC2 so containers can't steal node role creds) is enforced via SCP/Launch Templates."*

### Script 10: Handling a Sudden 3× AWS Bill Spike (Principal FinOps Triage)
- **60-Second Answer:**
  > *"I triage bill spikes in three time horizons: **stop the bleeding today** (Cost Explorer/CUR anomaly + dimension breakdown by usage type, checking NAT GW bytes, CloudWatch ingestion, S3 requests, DynamoDB throttles/scans, and unattached EBS/EIPs), **architectural fixes this sprint** (Gateway Endpoints, log level/retention tuning, S3 Intelligent-Tiering/Lifecycle, Karpenter consolidation), and **governance permanently** (AWS Budgets/Cost Anomaly Detection to Slack/PagerDuty, mandatory cost-allocation tags, and unit-economics dashboards like `$/1k orders`)."*
- **3-Minute Deep-Dive:**
  > *"First, never look only at the service total ('EC2 went up'). Open **Cost and Usage Report (CUR) / Cost Explorer** grouped by **`UsageType`** and **`Operation`** over daily granularity. In 80% of real incidents, the culprit is one of five silent multipliers: (1) **Data transfer / NAT Gateway** — cross-AZ microservice chatter (`Regional-Bytes`) or un-routed S3 uploads; (2) **CloudWatch Logs ingestion** (`$0.50/GB`) from a noisy debug loop or health-check spam; (3) **S3 `PUT`/`LIST`/`GET` requests** from Spark/Athena tiny-file storms or missing lifecycle expiry on versioned buckets; (4) **DynamoDB** accidental `Scan` or missing GSI causing hot read loops; or (5) **KMS API calls** without **S3 Bucket Keys** (Bucket Keys cut KMS request costs by up to 99%). After patching the immediate leak, I check commitment coverage: Compute Savings Plans (1-yr/3-yr no/partial upfront) for baseline ECS/EKS/Lambda, reserving Spot strictly for fault-tolerant bursts. Finally, I wire **Cost Anomaly Detection** with automated alerts and embed FinOps reviews into RFCs so every new design states estimated `$/month` at 1× and 10× traffic."*

---

## H.3 6 Interviewer Follow-Up Trap Chains

### Trap Chain 1: PrivateLink & Multi-VPC Egress
- **Initial Q:** *"Our NAT Gateway bill just hit \$18,000/month across 12 VPCs. How do you eliminate it?"*
- **Trap Follow-Up 1:** *"Okay, you added Gateway Endpoints for S3/DynamoDB, and NAT dropped to \$10k. Most remaining traffic is ECR, Secrets Manager, and CloudWatch Logs. Why not just deploy those 3 Interface Endpoints in all 12 VPCs × 3 AZs?"*
- **Trap Follow-Up 2:** *"Wait — if you centralize them in one Shared Services VPC with Transit Gateway, doesn't `private_dns_enabled = true` break resolution from the spoke VPCs? How do you actually make DNS work?"*
- **Winning Answer:**
  > *"Deploying `3 endpoints × 3 AZs × 12 VPCs = 108 ENIs (~$788/mo)` just for those 3 services is still cheaper than heavy NAT traffic, **but** as soon as you scale to 12–15 services it explodes to thousands/month in idle ENI fees. Even more importantly, **TGW itself charges `$0.02/GB` data processing** — so I always run the exact math: if a spoke pushes `>500 GB/mo` to ECR, keep the endpoint local to that spoke; for low-volume spokes, centralize in the Shared Services VPC. For centralized DNS, you MUST set **`private_dns_enabled = false`** on the Interface Endpoint, create a **Route 53 Private Hosted Zone** (e.g., `secretsmanager.us-east-1.amazonaws.com`) with an Alias record pointing to the central endpoint, and **associate that PHZ with every spoke VPC** (via RAM or CLI across accounts)."*

### Trap Chain 2: EKS Spot + Karpenter Reliability
- **Initial Q:** *"How do you cut our EKS bill in half without hurting p99 latency or uptime?"*
- **Trap Follow-Up 1:** *"You moved 80% of our checkout API to Spot with Karpenter. During peak traffic, AWS reclaims 30% of our Spot nodes at once — how do you stop 502 errors?"*
- **Trap Follow-Up 2:** *"Your `preStop` hook sleeps 15 seconds, but your pod is still getting killed mid-request and ALB is sending traffic to terminating IPs. What exact timing invariant did you miss?"*
- **Winning Answer:**
  > *"First, prevent mass simultaneous reclamation by **diversifying across 10+ instance types/families/sizes** (`c/m/r`, gen 5–7) using `price-capacity-optimized`, and keep a **baseline floor on On-Demand** (e.g., 20–30% or 1 replica per AZ via weighted `NodePools`/topology constraints) so checkout never goes dark. Second, the classic Kubernetes + ALB timing bug is: `terminationGracePeriodSeconds` must be **greater than** `preStop sleep + max in-flight request drain + ALB deregistration delay margin`, and **`readinessProbe` fails immediately on `SIGTERM`** so endpoints detach cleanly while `preStop` runs (typically `preStop: sleep 15s`, `ALB deregistration_delay: 20–30s`, `terminationGracePeriodSeconds: 60s`). And never forget: Spot interruption warning is **120 seconds** — keep `terminationGracePeriodSeconds <= 90s` so the app finishes draining before forced kill."*

### Trap Chain 3: DynamoDB On-Demand Hot Partition
- **Initial Q:** *"We switched our flash-sale orders table to DynamoDB On-Demand so it 'scales infinitely.' Why did we still get `ProvisionedThroughputExceededException`?"*
- **Trap Follow-Up 1:** *"We raised `MaxWriteRequestUnits` and pre-warmed `WarmThroughput` to 50,000 WCU. It STILL throttled on a single customer's org ID. Why?"*
- **Trap Follow-Up 2:** *"If you shard the partition key `ORG#123#0..9`, how do you efficiently list the latest 20 orders for `ORG#123` without making your read latency explode?"*
- **Winning Answer:**
  > *"On-Demand and `WarmThroughput` scale **table-level** aggregate capacity by splitting partitions over time — they cannot break the **physical single-partition ceiling** (`~3,000 RCU / ~1,000 WCU` per partition). A single hot org key saturates one partition regardless of billing mode. For write sharding (`ORG#123#<shard 0..9>`), reads do a **parallel scatter-gather `Query`** across all 10 shards (`Limit=20` per shard, sorted descending by timestamp SK), then merge-sort top-20 in application memory — latency is `max(single shard latency)` ≈ 5–10 ms, not 10× slower. For massive lists, maintain a materialized summary/feed item via DynamoDB Streams or offload read-heavy feeds to OpenSearch/ElastiCache."*

### Trap Chain 4: GitHub Actions OIDC Security Leak
- **Initial Q:** *"We replaced IAM keys in GitHub Actions with OIDC federation. Are we completely safe from supply-chain compromise?"*
- **Trap Follow-Up 1:** *"Look at this trust policy: `StringLike: { "token.actions.githubusercontent.com:sub": "repo:acme-corp/*" }`. What's the exact attack path?"*
- **Trap Follow-Up 2:** *"You fixed it to `repo:acme-corp/infra:ref:refs/heads/main`. What happens when a malicious developer modifies `.github/workflows/deploy.yml` in a PR and triggers a `pull_request_target` workflow?"*
- **Winning Answer:**
  > *"With `repo:acme-corp/*`, **any repo, any branch, and any PR** (even in a sandbox repo or dev branch) can assume the production IAM role. Even after scoping to `main`, `pull_request_target` runs in the base repo's context with access to prod privileges — if it checks out untrusted PR head code and executes `npm test` or `terraform plan`, the PR executes arbitrary code with the prod role! The fix: (1) scope `sub` to a **GitHub Environment** (`repo:acme-corp/infra:environment:prod`) with mandatory human approval rules and branch protection; (2) **never** check out untrusted PR code in `pull_request_target`; (3) split read-only `plan` role from write `apply` role; and (4) enforce an **IAM Permissions Boundary + SCP** so even a compromised deploy role cannot delete CloudTrail, disable GuardDuty, or escalate itself to `AdministratorAccess`."*

### Trap Chain 5: Multi-Region Failover & Control-Plane Dependency
- **Initial Q:** *"Design an active-passive multi-region failover between `us-east-1` and `us-west-2` with RTO < 2 minutes."*
- **Trap Follow-Up 1:** *"Your failover runbook calls `aws route53 change-resource-record-sets` from a Lambda in `us-east-1`. `us-east-1` experiences a full IAM/Route 53 control-plane outage. What happens?"*
- **Trap Follow-Up 2:** *"Even when your ARC routing control flips traffic in 30 seconds, your Aurora Global DB failover finishes — now half your customers hit HTTP 500s. What did you forget about `us-west-2`?"*
- **Winning Answer:**
  > *"Never depend on the AWS control plane (or a Lambda in the failed region!) to execute failover. Use **Global Accelerator** (or Route 53 ARC **data-plane** routing controls distributed across 5 independent regional endpoints) so traffic shifts without calling `us-east-1` APIs. Once traffic hits `us-west-2`, the three classic 'cold DR' failures are: (1) **unwarmed compute** (ASG/EKS scale-out takes 5–10 min — keep pilot-light minimum warm capacity or Karpenter pre-warmed); (2) **hardcoded secrets/KMS/SSM** not replicated to `us-west-2` (use KMS multi-region keys + Secrets Manager replication); and (3) **stale connection pools** pointing at the old reader endpoint or read-only Aurora replica before `failover-global-cluster` completes promotion. Prove it works with **quarterly game days** executing real failover in production."*

### Trap Chain 6: Aurora DSQL vs Classic Aurora / Postgres
- **Initial Q:** *"Our CTO read about Aurora DSQL and wants to migrate our monolith PostgreSQL database to it this quarter for 'active-active multi-region.' How do you respond?"*
- **Trap Follow-Up 1:** *"Suppose we migrated just our payments ledger table. Under peak checkout, 30% of transactions fail with serialization/conflict errors. Why?"*
- **Trap Follow-Up 2:** *"Our team retries those failed transactions in a tight `while` loop without jitter. What happens next, and how do you architect it cleanly?"*
- **Winning Answer:**
  > *"First, push back diplomatically on a blind monolith migration: DSQL is phenomenal for greenfield/decomposed global transactional services, **not** lift-and-shift monoliths relying on unsupported PG extensions, foreign keys, triggers, or stored procedures — plus active-active multi-region adds **cross-region commit latency** on every write. Second, 30% serialization errors happen because DSQL uses **optimistic concurrency control (OCC)**: multiple concurrent writers modifying the same hot row (e.g., global merchant balance or inventory counter) abort at commit time in the Adjudicator. Third, tight retries without jitter cause a **retry storm (metastable failure)** that amplifies load and drives throughput toward zero. Fix: (1) retry with **exponential backoff + full jitter** and a strict retry cap; (2) **eliminate hot rows** by sharding counters (`merchant_balance_shard_0..15`) or batching ledger appends (append-only journal + async aggregation); and (3) if the app only needs same-region HA + `<1s` DR, **Aurora Global Database** avoids OCC rework entirely."*

---

## H.4 Leveling / Bar-Raiser Rubric (Mid vs Senior vs Principal Architect)

| Dimension | Mid-Level (L4/L5) | Senior Architect (L5/L6) | Principal Architect (L6/L7) |
|---|---|---|---|
| **Service Selection** | Lists AWS services accurately (`EKS`, `RDS`, `NAT GW`) | Compares 2 options with clear pros/cons (e.g., IRSA vs Pod Identity, AGA vs Route 53) | Frames **business constraints, team maturity, lock-in, & migration cost**; rejects shiny tools when simpler wins |
| **FinOps Awareness** | Knows Spot is cheaper than On-Demand; mentions S3 lifecycle | Calculates **break-even math** (e.g., 209 GB/mo NAT vs PrivateLink, 55% ACU vs RI) | Drives **unit economics** (`$/1M req`, `$/tenant`), org-wide governance, and multi-year Savings Plan portfolio |
| **Security & Zero Trust** | Mentions IAM least privilege, KMS, private subnets | Implements **OIDC exact `sub` claims**, ABAC session tags, IMDSv2, VPC Endpoints, Secrets rotation | Designs **multi-account guardrails** (Control Tower, SCPs, Permissions Boundaries, ARC/break-glass recovery) |
| **Failure Mode Thinking** | Covers Multi-AZ HA and basic health checks | Names **hidden limits** (4 KB IAM trust policy, 1000 WCU hot partition, DNS TTL tail, `preStop`/ALB race) | Designs for **gray failures, control-plane outages, retry storms, metastable collapse**, and game-day drills |
| **Communication** | Explains implementation steps linearly | Leads with **60s exec summary**, structures trade-offs cleanly, proactively calls out risks | Commands the whiteboard, adapts depth to interviewer, drives alignment across eng/security/finance |

### Instant "Strong Hire" vs "Reject" Signals

- **Strong Hire Signals:**
  - Volunteers exact **failure boundaries and limits** before being asked (e.g., NAT cross-AZ fee, hot partition cap, DNS TTL caching, OCC conflict retry).
  - Writes down **back-of-the-envelope FinOps math** rather than waving hands with *"it's cheaper."*
  - Explicitly states **when NOT to use** the trendy solution (e.g., when *not* to use Aurora DSQL, Karpenter consolidation, or multi-region active-active).
  - Connects architecture directly to **blast radius, RTO/RPO, and operational toil**.
- **Instant Reject Signals:**
  - Suggesting static IAM keys, `0.0.0.0/0` security groups, or wildcard `repo:org/*` OIDC trust policies.
  - Confusing **Multi-AZ RDS** (same-region HA) with **cross-region DR** or assuming **Route 53 TTL=10s** guarantees 10s failover.
  - Claiming *"DynamoDB On-Demand never throttles"* or *"Karpenter Spot never causes downtime."*
  - Defending a bad initial choice defensively when the interviewer introduces a realistic constraint (e.g., `us-east-1` control-plane outage).

---

## H.5 Night-Before-Interview Rapid-Fire Flashcards (20 Crisp Q→A Pairs)

1. **Q:** Why use GitHub Actions OIDC instead of IAM Access Keys?
   **A:** Short-lived STS tokens (15–60 min), zero static secrets to leak/rotate, scoped via exact `aud` + `sub` claims.
2. **Q:** What is the #1 OIDC trust-policy mistake in AWS?
   **A:** Using `StringLike` with `repo:org/*` or omitting `:environment:prod` / branch filter — lets any repo/PR assume prod.
3. **Q:** Which two VPC Endpoints are completely `$0/hr` and `$0/GB`?
   **A:** **S3** and **DynamoDB Gateway Endpoints**.
4. **Q:** Break-even volume per AZ where an Interface Endpoint beats a NAT Gateway?
   **A:** **`~209 GB/month per AZ`** (`$7.30 / ($0.045 - $0.01)`).
5. **Q:** How do you share centralized Interface Endpoints across 20 spoke VPCs cleanly?
   **A:** Set `private_dns_enabled = false`, create central **Route 53 Private Hosted Zones**, and associate PHZs with each spoke VPC.
6. **Q:** Why keep 1 NAT Gateway per AZ instead of 1 NAT Gateway total?
   **A:** Eliminates single-AZ blast radius **and** avoids `$0.02/GB` cross-AZ data transfer penalty.
7. **Q:** Why does Karpenter beat Cluster Autoscaler on cost & speed?
   **A:** Calls EC2 Fleet directly (sub-60s, no ASG rigidity), right-sizes per pod, and actively consolidates underutilized nodes.
8. **Q:** What's the Spot interruption warning window, and best pool allocation strategy?
   **A:** **2 minutes** (via EventBridge/SQS); use **`price-capacity-optimized`** across broad instance families (`c`/`m`/`r`).
9. **Q:** Typical cost/price-perf win from moving EKS workloads to Graviton3/4?
   **A:** ~20% lower on-demand price, up to **30–40% better price-performance** (requires multi-arch container images).
10. **Q:** Biggest reason to adopt **EKS Pod Identity** over **IRSA**?
    **A:** Cluster-agnostic trust (`pods.eks.amazonaws.com`) reuses 1 IAM role across clusters, avoids 4 KB OIDC trust limit, adds ABAC session tags.
11. **Q:** Where do you still need IRSA instead of EKS Pod Identity?
    **A:** **EKS Fargate** (cannot run `eks-pod-identity-agent` DaemonSet) or non-EKS web-identity workloads.
12. **Q:** What physical limit still throttles DynamoDB On-Demand even with `WarmThroughput`?
    **A:** Single-partition cap: **`~3,000 RCU / ~1,000 WCU`** — hot keys require write sharding or caching.
13. **Q:** Two 2024–2025 DynamoDB On-Demand guardrails every architect should enable?
    **A:** **`MaxReadRequestUnits` / `MaxWriteRequestUnits`** (spend cap) and **`WarmThroughput`** (pre-warming).
14. **Q:** Memory size of 1 Aurora Serverless v2 ACU, and scale-to-zero wake-up time?
    **A:** **`~2 GiB RAM`** (plus proportional CPU/network); scale-to-zero wakes in **`~15 seconds`**.
15. **Q:** Why pair Lambda + Aurora Serverless v2 with **RDS Proxy**?
    **A:** Prevents connection exhaustion during concurrency spikes, masks brief failovers, and supports IAM DB auth.
16. **Q:** How does **Aurora DSQL** achieve active-active multi-region strong consistency?
    **A:** Synchronized hardware clocks (Amazon Time Sync) + decoupled Adjudicator using **Optimistic Concurrency Control (OCC)** (no distributed 2PL locks).
17. **Q:** Biggest failure mode when migrating hot-row workloads to Aurora DSQL?
    **A:** **OCC conflict aborts → retry storms** if retries lack exponential backoff + full jitter or hot keys aren't sharded.
18. **Q:** Why does `Route 53 TTL = 10s` still fail to deliver 10-second failover?
    **A:** Corporate ISPs, resolvers, and JVMs ignore ultra-low TTLs and cache records for **5–30 minutes**.
19. **Q:** Route 53 vs **Global Accelerator** vs **CloudFront Origin Groups**?
    **A:** Route 53 = cheap DNS (slow tail); AGA = Anycast L4 TCP/UDP (`<30s` deterministic); CloudFront = edge L7 HTTP(S) + caching + AWS WAF.
20. **Q:** What prevents a `us-east-1` control-plane outage from breaking your multi-region failover?
    **A:** **Route 53 ARC data-plane routing controls** (5 independent regional endpoints) — never rely on `us-east-1` control-plane APIs during failover.

---

## H.6 Copy-Paste Interview-Ready Blueprints & Reference Configs (AWS)

### Blueprint 1: GitHub Actions OIDC Trust Policy (Least-Privilege Production)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:acme-corp/payments-infra:environment:production"
        }
      }
    }
  ]
}
```

### Blueprint 2: Centralized Shared-Services Interface Endpoint Pattern (Zero Endpoint Sprawl)

```text
Spoke VPC A (10.10.0.0/16) ─┐
Spoke VPC B (10.20.0.0/16) ─┼─► Transit Gateway ─► Shared Services VPC (10.0.0.0/16)
Spoke VPC C (10.30.0.0/16) ─┘        │               ├── Interface Endpoints (ECR, Logs, Secrets, SSM)
                                     │               │   private_dns_enabled = false
  Route 53 PHZ associated            │               └── NAT Gateway (1 per AZ) → residual internet
  with every spoke VPC ──────────────┘                   (Gateway Endpoints for S3/DynamoDB in EVERY spoke!)
```

### Blueprint 3: Karpenter v1 `NodePool` (Spot-First + Graviton + Consolidation)

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general-spot-graviton
spec:
  weight: 80
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default-al2023
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
        - key: kubernetes.io/arch
          operator: In
          values: ["arm64", "amd64"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
        - key: karpenter.k8s.aws/instance-generation
          operator: Gt
          values: ["5"]
        - key: karpenter.k8s.aws/instance-size
          operator: NotIn
          values: ["nano", "micro", "small", "metal"]
      expireAfter: 168h # 7-day automatic node rotation for fresh AMI/CVEs
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
    budgets:
      - nodes: "10%"
  limits:
    cpu: "400"
    memory: 800Gi
```

### Blueprint 4: EKS Pod Identity IAM Trust Policy + ABAC Namespace Isolation

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "pods.eks.amazonaws.com" },
      "Action": ["sts:AssumeRole", "sts:TagSession"]
    }
  ]
}
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NamespaceScopedS3Prefix",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::acme-app-data/${aws:PrincipalTag/kubernetes-namespace}/*",
        "arn:aws:s3:::acme-app-data"
      ],
      "Condition": {
        "StringLike": {
          "s3:prefix": ["${aws:PrincipalTag/kubernetes-namespace}/*"]
        }
      }
    }
  ]
}
```

### Blueprint 5: DynamoDB On-Demand Guardrails (Terraform)

```hcl
resource "aws_dynamodb_table" "orders" {
  name         = "prod-orders"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "PK"
  range_key    = "SK"

  attribute {
    name = "PK"
    type = "S"
  }
  attribute {
    name = "SK"
    type = "S"
  }

  on_demand_throughput {
    max_read_request_units  = 10000
    max_write_request_units = 5000
  }

  warm_throughput {
    read_units_per_second  = 4000
    write_units_per_second = 2000
  }

  point_in_time_recovery {
    enabled = true
  }

  deletion_protection_enabled = true
}
```

### Blueprint 6: Aurora Serverless v2 with Scale-to-Zero (Non-Prod) vs Warm Floor (Prod)

```hcl
resource "aws_rds_cluster" "app" {
  cluster_identifier = "app-aurora-pg"
  engine             = "aurora-postgresql"
  engine_mode        = "provisioned"
  engine_version     = "16.6"
  deletion_protection = var.env == "prod" ? true : false

  serverlessv2_scaling_configuration {
    # Non-prod: 0 ACU enables scale-to-zero (~15s wake-up)
    # Prod: keep warm floor >= 2 ACU so buffer pool stays hot
    min_capacity             = var.env == "prod" ? 2.0 : 0.0
    max_capacity             = var.env == "prod" ? 32.0 : 4.0
    seconds_until_auto_pause = var.env == "prod" ? null : 300
  }

  iam_database_authentication_enabled = true
  storage_encrypted                   = true
}
```

### Blueprint 7: Graceful Spot Drain Invariants (EKS + ALB Target Group)

```yaml
spec:
  terminationGracePeriodSeconds: 60 # Must be <= 90s (Spot notice is 120s)
  containers:
    - name: api
      lifecycle:
        preStop:
          exec:
            # Give ALB + kube-proxy time to stop sending new requests
            command: ["/bin/sh", "-c", "sleep 15"]
      readinessProbe:
        httpGet:
          path: /healthz/ready
          port: 8080
        periodSeconds: 5
        failureThreshold: 2
```

- **ALB Target Group setting:** `deregistration_delay.timeout_seconds = 25` (beats default `300s`!).
- **Invariant:** `terminationGracePeriodSeconds (60s) > preStop (15s) + deregistration_margin (25s) + in-flight request drain (15s)` and `< 120s` Spot kill deadline.

---

## H.7 High-Signal AWS Diagnostic & Verification Commands

```bash
# 1. Inspect top NAT Gateway talkers via Athena (VPC Flow Logs)
# Query SUM(bytes) grouped by dstaddr, action where action='ACCEPT'

# 2. Check existing EKS Pod Identity Associations
aws eks list-pod-identity-associations --cluster-name prod-eks

# 3. Verify IMDSv2 enforcement on an EC2 instance
aws ec2 describe-instances --instance-ids i-0123456789abcdef0 \
  --query "Reservations[].Instances[].MetadataOptions"

# 4. Inspect DynamoDB table billing mode, warm throughput, and max caps
aws dynamodb describe-table --table-name prod-orders \
  --query "Table.{Billing:BillingModeSummary,OnDemandCap:OnDemandThroughput,Warm:WarmThroughput}"

# 5. Check Route 53 ARC routing control states across data-plane endpoints
aws route53-recovery-cluster get-routing-control-state \
  --endpoint-url https://<arc-endpoint>.route53-recovery-cluster.us-west-2.amazonaws.com \
  --routing-control-arn arn:aws:route53-recovery-control::123456789012:controlpanel/.../routingcontrol/...

# 6. Check Karpenter NodePool status & Spot consolidation events
kubectl get nodepools,ec2nodeclasses
kubectl get events --field-selector reason=Disrupted,reason=Nominated --sort-by=.lastTimestamp

# 7. Audit KMS / S3 Bucket Key usage to verify KMS cost optimization
aws s3api get-bucket-encryption --bucket acme-prod-bucket
```

---

## H.8 Whiteboard Decision Tree (5-Second Interview Lookup)

```text
Need CI/CD AWS Auth?
  └─ Always OIDC Federation → STS (exact aud + sub + env approval). Never static keys.

High NAT Gateway Bill?
  ├─ S3 / DynamoDB? ─────────► Gateway Endpoint ($0/hr, $0/GB)
  ├─ >209 GB/mo/AZ AWS API? ─► Local Interface Endpoint (PrivateLink)
  └─ Many low-volume VPCs? ──► Shared Services VPC + TGW + PHZ (private_dns_enabled=false)

EKS Compute Strategy?
  ├─ Stateless / variable? ──► Karpenter v1 + Spot (c/m/r, gen>5) + Graviton + consolidation
  └─ Stateful / singleton? ──► On-Demand NodePool + PDB + topologySpreadConstraints

Database Choice?
  ├─ KV / unpredictable? ────► DynamoDB On-Demand + MaxThroughput cap + WarmThroughput
  ├─ Spiky PG / dev idle? ───► Aurora Serverless v2 + RDS Proxy (scale-to-zero non-prod)
  ├─ Steady 24×7 PG? ────────► Provisioned Aurora Graviton (r7g) + 1y/3y RI
  └─ Active-active global PG?► Aurora DSQL (avoid hot rows; retry with exp backoff + jitter)

Multi-Region Failover?
  ├─ 5–30 min RTO ok? ───────► Route 53 DNS + ARC routing controls
  ├─ TCP/UDP <30s RTO? ──────► Global Accelerator (Anycast static IPs) + regional ALBs/WAF
  └─ HTTP(S) + WAF + cache? ─► CloudFront Origin Groups + AWS WAF + Shield Advanced
```
