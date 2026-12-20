# Enterprise Software Engineering: From Single App to Global Systems
### A Complete Step-by-Step Learning Course Book (Beginner → Intermediate → Advanced → Mastery)

---

## Course Overview

Welcome to **Enterprise Software Engineering: From Single App to Global Systems**. This is a **true step-by-step textbook and hands-on course** — not an interview Q&A dump. You will learn how small CRUD apps grow into resilient, secure, compliant, multi-tenant platforms serving thousands of companies and millions of users.

Every concept starts with **plain English and a real-world analogy**, followed by **architecture diagrams, runnable TypeScript/SQL/YAML examples, 3 progressive mini-projects, and 10 hands-on exercises with complete solutions**.

### Prerequisites
- Basic programming experience in any modern language (TypeScript/JavaScript examples are used because they are widely readable)
- Basic SQL (`SELECT`, `INSERT`, `JOIN`, primary/foreign keys)
- Familiarity with HTTP requests (`GET`, `POST`, status codes) and Git basics

### Recommended Study Timeline (8 Weeks, ~6–8 hrs/week)

| Week | Focus | Modules | Deliverable |
|------|-------|---------|-------------|
| **Week 1** | App → Enterprise mental models & first layered API | Module 1 | Working layered Express/TS service with health & error handling |
| **Week 2** | Requirements, NFRs, REST design, SQL modeling & CI | Module 2 | Normalized order schema + OpenAPI-style REST spec + CI pipeline |
| **Week 3** | Modular monolith vs microservices & DDD basics | Module 3.1–3.2 | Bounded-context map + clean Aggregate entity in TypeScript |
| **Week 4** | Auth (OAuth2/OIDC/SSO/RBAC), queues, cache & ERP/CRM | Module 3.3–3.6 | JWT/RBAC middleware + Redis cache-aside + webhook consumer |
| **Week 5** | Event Sourcing, CQRS, Saga, Outbox & Idempotency | Module 4.1–4.2 | Transactional Outbox SQL + idempotent payment handler |
| **Week 6** | Multi-tenancy (RLS/BYOK), MDM & Strangler Fig | Module 4.3–4.5 | Postgres RLS isolation policy + Strangler Fig migration plan |
| **Week 7** | HA/DR/BCP, SLOs & Compliance (SOC2/GDPR/ISO) | Module 4.6 | DR runbook (RTO/RPO) + audit-log schema |
| **Week 8** | Mini-projects, 10 solved exercises & mastery check | Modules 5–7 | 3 complete blueprints + self-assessment sign-off |

### Learning Objectives
By the end of this course, you will be able to:
1. Contrast a **startup/side-project app** with a **mission-critical enterprise system** across scale, security, governance, and reliability.
2. Translate business needs into **Non-Functional Requirements (NFRs)**, clean **layered architecture**, idempotent **REST APIs**, and normalized **relational schemas**.
3. Decide wisely between a **Modular Monolith** and **Microservices**, and apply **Domain-Driven Design (DDD)** (`Bounded Contexts`, `Aggregates`, `Entities`, `Value Objects`).
4. Design enterprise identity (**OAuth2, OIDC, SSO/SAML, RBAC**), **async queues**, **caching strategies**, and **ERP/CRM integrations**.
5. Implement distributed-systems guarantees using **Event Sourcing, CQRS, Saga, Transactional Outbox, and Idempotency Keys**.
6. Architect **multi-tenant SaaS** with **PostgreSQL Row-Level Security (RLS)** and **BYOK encryption**, plus **Data Governance / MDM**.
7. Plan zero-downtime **Strangler Fig legacy modernization**, **HA/DR/BCP** (`RTO`/`RPO`), and **SOC 2 / GDPR / ISO 27001** readiness.

### Full Table of Contents
- **Module 1: Absolute Beginner — From App to Enterprise System**
  - 1.1 The Analogy: Food Truck vs. International Hotel Chain
  - 1.2 What Actually Changes at Enterprise Scale?
  - 1.3 Core Vocabulary Decoder (Plain English)
  - 1.4 Environment Setup & Project Skeleton
  - 1.5 Your First Enterprise-Style Layered Endpoint (Step-by-Step)
- **Module 2: Core Foundations — Requirements, REST, SQL, Modularity & CI**
  - 2.1 Functional Requirements vs. Non-Functional Requirements (NFRs)
  - 2.2 Layered Architecture (Presentation → Application → Domain → Data)
  - 2.3 REST API Design Best Practices (Resources, Pagination, Idempotency, Errors)
  - 2.4 Relational Data Modeling (Normalization, Constraints, Indexes, Migrations)
  - 2.5 Modularity, SOLID Basics & Dependency Injection
  - 2.6 Git Workflows & Automated CI Pipelines
- **Module 3: Intermediate Builder — Architecture, DDD, Auth, Queues, Cache & Integrations**
  - 3.1 Modular Monolith vs. Microservices (When to Split!)
  - 3.2 Domain-Driven Design (DDD) Basics: Bounded Contexts & Aggregates
  - 3.3 Enterprise Identity: OAuth2, OIDC, SSO & RBAC
  - 3.4 Asynchronous Messaging, Queues & Dead-Letter Queues (DLQs)
  - 3.5 Caching Patterns (Cache-Aside, TTL, Invalidation, Stampede Protection)
  - 3.6 Integrating with ERP & CRM Systems (SAP, Salesforce, Webhooks, Anti-Corruption Layer)
- **Module 4: Advanced Mastery — Distributed Patterns, Multi-Tenancy, Governance, Modernization & DR**
  - 4.1 Event Sourcing & CQRS (Read/Write Separation)
  - 4.2 Distributed Transactions: Saga, Transactional Outbox & Idempotency
  - 4.3 Multi-Tenancy: Silo vs. Bridge vs. Pool, Postgres RLS & BYOK
  - 4.4 Data Governance & Master Data Management (MDM)
  - 4.5 Legacy Modernization with the Strangler Fig Pattern
  - 4.6 High Availability, DR/BCP (RTO/RPO) & Compliance (SOC 2, GDPR, ISO 27001)
- **Module 5: 3 Progressive Mini-Projects (Complete Code & Blueprints)**
  - Project 1 (Beginner): Layered Invoice REST API with Validation & Pagination
  - Project 2 (Intermediate): Event-Driven Order-to-Notification Service with Outbox
  - Project 3 (Advanced): Multi-Tenant SaaS Starter Blueprint with Postgres RLS & RBAC
- **Module 6: 10 Practice Exercises WITH Complete Solutions**
- **Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist**

---

## Module 1: Absolute Beginner — From App to Enterprise System

### 1.1 The Analogy: Food Truck vs. International Hotel Chain

- A **Side-Project / Startup App** is like a **food truck**: one chef takes orders, cooks, handles cash, and fixes the generator. It is *fast, cheap, and agile*. If the grill breaks for 2 hours, you apologize on Instagram and reopen tomorrow.
- An **Enterprise Software System** is like an **international hotel chain**: thousands of rooms across countries, strict fire codes, audit logs for every dollar, keycard permissions per role (guest vs. housekeeping vs. manager), backup generators, payroll/ERP integrations, and zero tolerance for mixing up Guest A's bill with Guest B's room.

Neither is "better" — **a hotel chain's architecture would bankrupt a food truck, and a food truck's architecture would collapse a hotel chain.** Great engineers match complexity to actual business risk.

### 1.2 What Actually Changes at Enterprise Scale?

```text
SMALL APP                               ENTERPRISE SYSTEM
---------------------------------       ----------------------------------------
1 developer deploys manually            50+ devs in autonomous domain squads
1 shared database table                 Multi-tenant isolated data (RLS / BYOK)
Simple email/password login             SSO (OIDC/SAML) + MFA + fine-grained RBAC
"Oops, server crashed — restart!"       99.99% HA, multi-AZ, DR runbooks (RTO/RPO)
Direct API call to everything           Async queues, retries, DLQs, Outbox, ACL
No audit trail                          Immutable "who changed what & when" logs
```

### 1.3 Core Vocabulary Decoder (Plain English)
- **Tenant:** One customer organization (e.g., *Acme Corp* vs. *Globex Inc*) sharing your SaaS platform without ever seeing each other's data.
- **NFR (Non-Functional Requirement):** *How well* the system works (speed, uptime, security, compliance), not *what* feature it provides.
- **Idempotency:** Doing the same request twice produces the same result as doing it once (crucial when networks retry a payment!).
- **SLA / SLO / SLI:**
  - **SLI** = actual measurement (e.g., *"99.95% of requests succeeded in < 300ms"*).
  - **SLO** = internal target (e.g., *"keep availability ≥ 99.9%"*).
  - **SLA** = legal contract with customers (with financial penalties if missed).

### 1.4 Environment Setup & Project Skeleton

```bash
mkdir enterprise-lab && cd enterprise-lab
npm init -y
npm install express zod uuid
npm install -D typescript @types/node @types/express ts-node vitest
npx tsc --init
```

Standard **feature-first layered folder layout** (works for both small apps and modular monoliths):

```text
src/
 ├── modules/
 │    └── invoices/
 │         ├── invoice.controller.ts   # HTTP parsing & response codes only
 │         ├── invoice.service.ts      # Use-cases & business rules
 │         ├── invoice.repository.ts   # SQL / persistence only
 │         └── invoice.schema.ts       # Input/output validation schemas
 ├── shared/
 │    ├── errors.ts                    # Typed domain errors
 │    └── middleware/                  # Auth, tenant context, correlation ID
 └── server.ts
```

### 1.5 Your First Enterprise-Style Layered Endpoint (Step-by-Step)

Compare a messy "everything inside `app.post()`" route with a clean enterprise-ready handler that adds **(1) request correlation ID, (2) strict schema validation, (3) structured errors, and (4) clear separation of layers**:

```typescript
// src/shared/errors.ts
export class AppError extends Error {
  constructor(
    public readonly code: string,
    public readonly statusCode: number,
    message: string
  ) {
    super(message);
  }
}

// src/modules/invoices/invoice.schema.ts
import { z } from "zod";

export const CreateInvoiceSchema = z.object({
  customerId: z.string().uuid(),
  amountCents: z.number().int().positive().max(100_000_000), // always store money as integer cents!
  currency: z.enum(["USD", "EUR", "GBP", "KWD"]),
});
export type CreateInvoiceInput = z.infer<typeof CreateInvoiceSchema>;

// src/modules/invoices/invoice.service.ts
import { randomUUID } from "crypto";
import { CreateInvoiceInput } from "./invoice.schema";

export interface InvoiceRecord extends CreateInvoiceInput {
  id: string;
  tenantId: string;
  status: "DRAFT" | "ISSUED" | "PAID";
  createdAt: string;
}

export interface InvoiceRepository {
  save(invoice: InvoiceRecord): Promise<InvoiceRecord>;
}

export class InvoiceService {
  constructor(private readonly repo: InvoiceRepository) {}

  async createInvoice(tenantId: string, input: CreateInvoiceInput): Promise<InvoiceRecord> {
    const record: InvoiceRecord = {
      id: randomUUID(),
      tenantId,
      ...input,
      status: "DRAFT",
      createdAt: new Date().toISOString(),
    };
    return this.repo.save(record);
  }
}
```

Notice **three golden habits** baked in on Day 1:
1. **Money is stored as integer minor units (`amountCents`)** — never floating-point (`0.1 + 0.2 = 0.30000000000000004`!).
2. **`tenantId` comes from the verified auth context**, never from the request body.
3. **The service depends on an interface (`InvoiceRepository`)**, making unit testing trivial without spinning up a database.

---

## Module 2: Core Foundations — Requirements, REST, SQL, Modularity & CI

### 2.1 Functional Requirements vs. Non-Functional Requirements (NFRs)

Always ask **"How fast, how safe, how available, and how big?"** before drawing a single box:

| Category | Weak (Vague) | Strong (Measurable Enterprise NFR) |
|----------|--------------|------------------------------------|
| **Performance** | "Must be fast" | `p95 latency < 250ms` at 500 RPS |
| **Availability** | "Always up" | `99.95%` uptime (≤ 4.38 hrs downtime/year) |
| **Scalability** | "Handles growth" | Support 10,000 tenants & 100M ledger rows without schema rewrite |
| **Security** | "Secure" | TLS 1.3 in transit, AES-256 at rest, RBAC, MFA, annual pentest |
| **Compliance** | "Follows laws" | GDPR data-export/delete within 30 days; 7-year immutable audit logs |

### 2.2 Layered Architecture

```mermaid
flowchart TB
    P["Presentation Layer (Controllers, REST/GraphQL, Input Validation)"]
    A["Application Layer (Use Cases, Orchestration, Transactions)"]
    D["Domain Layer (Entities, Aggregates, Pure Business Rules)"]
    I["Infrastructure Layer (SQL Repositories, Redis, Kafka, Stripe, SAP)"]
    P --> A --> D
    A --> I
    I -.->|implements interface| D
```

**The Dependency Rule:** Business rules in the **Domain Layer** must *never* import Express, Prisma, or AWS SDK. Frameworks change every 3–5 years; core accounting and billing rules last 20 years.

### 2.3 REST API Design Best Practices

1. **Use plural nouns for resources:** `GET /v1/invoices`, `POST /v1/invoices`, `GET /v1/invoices/{id}` (avoid verbs like `/createInvoice`).
2. **Version breaking changes explicitly:** `/v1/...` and `/v2/...`.
3. **Use cursor pagination for large tables** (offset `OFFSET 100000` slows to a crawl in SQL!):
   ```json
   {
     "data": [{ "id": "inv_101", "amountCents": 4900 }],
     "nextCursor": "eyJjcmVhdGVkQXQiOiIyMDI2LTEyLTIwVDEwOjAwOjAwWiIsImlkIjoiaW52XzEwMSJ9"
   }
   ```
4. **Support `Idempotency-Key` headers** on all `POST` endpoints that charge money or create orders.
5. **Return consistent problem-details errors (RFC 9457):**
   ```json
   {
     "type": "https://api.acme.com/errors/insufficient-balance",
     "title": "Insufficient Credit Balance",
     "status": 422,
     "detail": "Tenant credit limit is $500.00; invoice total is $750.00.",
     "traceId": "req-9f2a8c1b"
   }
   ```

### 2.4 Relational Data Modeling (Normalization, Constraints, Indexes, Migrations)

Never rely on application code alone to protect data integrity — **let the database enforce invariants!**

```sql
CREATE TABLE invoices (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    invoice_number  TEXT NOT NULL,
    customer_id     UUID NOT NULL,
    status          TEXT NOT NULL CHECK (status IN ('DRAFT', 'ISSUED', 'PAID', 'VOID')),
    currency        CHAR(3) NOT NULL,
    amount_cents    BIGINT NOT NULL CHECK (amount_cents > 0),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    -- Business invariant: invoice numbers are unique PER tenant, not globally!
    CONSTRAINT uq_tenant_invoice_number UNIQUE (tenant_id, invoice_number)
);

-- Always lead composite indexes with tenant_id in multi-tenant tables!
CREATE INDEX idx_invoices_tenant_status_created
    ON invoices (tenant_id, status, created_at DESC);
```

**Zero-Downtime Schema Migrations (Expand-and-Contract):**
Never rename or drop a column in a single deploy while old app containers are still running!
1. **Expand:** Add new nullable column `full_name`. Deploy app writing to *both* old and new.
2. **Backfill:** Populate `full_name` in safe batches.
3. **Switch:** Deploy app reading from `full_name`.
4. **Contract:** Drop old column in a later release.

### 2.5 Modularity, SOLID Basics & Dependency Injection

- **S — Single Responsibility:** A controller parses HTTP; a service runs a workflow; a repo speaks SQL.
- **O — Open/Closed:** Add a new payment gateway (`AdyenGateway`) by implementing `PaymentGateway` instead of modifying huge `if/else` chains.
- **D — Dependency Inversion:** High-level services accept interfaces (`repo`, `mailer`, `clock`) via constructor injection — making tests fast and deterministic.

### 2.6 Git Workflows & Automated CI Pipelines

Use short-lived feature branches (`feat/invoice-pdf`), Pull Requests with mandatory code review, and **automated CI gates** before merge:

```yaml
# .github/workflows/ci.yml
name: CI
on: [pull_request, push]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "22", cache: "npm" }
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npm run lint
      - run: npm test
```

---

## Module 3: Intermediate Builder — Architecture, DDD, Auth, Queues, Cache & Integrations

### 3.1 Modular Monolith vs. Microservices (When to Split!)

Think of microservices like **moving out of one well-organized house into 12 separate apartments across town**. You gain privacy and independent renovation, but now every conversation requires a phone call (network latency), locks (auth), and delivery trucks (queues).

**Default Enterprise Wisdom: Start with a Modular Monolith!**
- Enforce **strict module boundaries** inside one deployable repo (no module may import another module's internal database repository — only its public service interface or domain events).
- Split out a **microservice** *only* when you have a proven reason:
  1. Wildly different scaling needs (e.g., PDF rendering or ML inference vs. CRUD).
  2. Independent team deployment cadence across 30+ engineers.
  3. Strict security/compliance isolation (e.g., PCI-DSS card vault).
  4. Different runtime/language requirement (e.g., Python data pipeline alongside Node/Java core).

### 3.2 Domain-Driven Design (DDD) Basics: Bounded Contexts & Aggregates

In a real company, the word **"Customer"** means completely different things to different departments:
- **Sales CRM:** Lead score, pipeline stage, account executive.
- **Billing:** Tax ID, billing address, payment method, credit limit.
- **Shipping:** Delivery dock address, phone number, package weight.

Instead of building one giant 90-column `customers` God table, **DDD separates them into Bounded Contexts**, each with its own clean model and Ubiquitous Language.

Inside a Bounded Context, protect consistency with an **Aggregate**:
- **Aggregate Root:** The single entry point (e.g., `Order`). External code *never* mutates `OrderLineItem` rows directly — it calls `order.addLineItem(...)`, which enforces invariants like *"cannot add items after order is `PAID`"* and *"recalculate `totalCents` atomically."*

```typescript
// Pure DDD Aggregate Root (zero framework dependencies!)
export class OrderAggregate {
  private items: Array<{ sku: string; qty: number; unitPriceCents: number }> = [];
  private status: "DRAFT" | "SUBMITTED" | "PAID" = "DRAFT";

  constructor(public readonly id: string, public readonly tenantId: string) {}

  addItem(sku: string, qty: number, unitPriceCents: number): void {
    if (this.status !== "DRAFT") {
      throw new Error(`Cannot modify order in status ${this.status}`);
    }
    if (qty <= 0 || unitPriceCents <= 0) {
      throw new Error("Quantity and price must be positive");
    }
    this.items.push({ sku, qty, unitPriceCents });
  }

  get totalCents(): number {
    return this.items.reduce((sum, i) => sum + i.qty * i.unitPriceCents, 0);
  }

  submit(): void {
    if (this.items.length === 0) throw new Error("Cannot submit an empty order");
    this.status = "SUBMITTED";
  }
}
```

### 3.3 Enterprise Identity: OAuth2, OIDC, SSO & RBAC

Keep the three acronyms crystal clear with a nightclub analogy:
- **OAuth 2.0 (Authorization — "What can you access?"):** The **valet key** that lets a parking attendant start your car without opening your glovebox. Uses `access_token`s and scopes (`invoices:read`).
- **OIDC / OpenID Connect (Authentication — "Who are you?"):** Built *on top of* OAuth 2.0, adding a signed **ID Token (JWT)** — your **government passport** proving your identity (`sub`, `email`, `tenant_id`).
- **SSO (Single Sign-On via OIDC or SAML 2.0):** One corporate login (Okta, Entra ID / Azure AD, Google Workspace) signs employees into 50 enterprise apps automatically — and revoking them in HR locks them out everywhere in seconds.

**RBAC (Role-Based Access Control) Middleware Example:**
```typescript
type Permission = "invoices:read" | "invoices:write" | "invoices:approve" | "users:manage";

const ROLE_PERMISSIONS: Record<string, Permission[]> = {
  VIEWER: ["invoices:read"],
  ACCOUNTANT: ["invoices:read", "invoices:write"],
  FINANCE_ADMIN: ["invoices:read", "invoices:write", "invoices:approve"],
  SUPER_ADMIN: ["invoices:read", "invoices:write", "invoices:approve", "users:manage"],
};

export function hasPermission(role: string, required: Permission): boolean {
  return (ROLE_PERMISSIONS[role] ?? []).includes(required);
}
```

> **Enterprise Golden Rule:** Use **short-lived JWT access tokens (5–15 min)** + **rotating refresh tokens** stored securely (`HttpOnly`, `Secure`, `SameSite=Lax`). Never put secrets or PII inside JWT payloads (they are Base64-encoded, *not* encrypted!).

### 3.4 Asynchronous Messaging, Queues & Dead-Letter Queues (DLQs)

When a user clicks **"Place Order"**, don't make them wait synchronously for PDF generation, email sending, inventory sync, and Slack alerts!

```text
[Order API] ---> Commit DB + Publish "OrderPlaced" event ---> Return HTTP 202 Accepted (45ms)
                                   |
                        [Message Queue / Kafka]
                       /           |            \
            [Email Worker]   [PDF Worker]   [ERP Sync Worker]
                   |
         (fails 5x w/ backoff) ---> [Dead-Letter Queue (DLQ)] ---> Alert On-Call + Replay
```

Key guarantees to know:
- **At-least-once delivery** is the norm in SQS, RabbitMQ, and Kafka — meaning **your consumers MUST be idempotent**!
- **Dead-Letter Queue (DLQ):** Captures poison messages after `N` retries so they never block healthy traffic and can be inspected and replayed later.
- **Queues vs. Event Streams:** Queues (SQS/RabbitMQ) delete a message once processed. Event streams (Kafka/Redpanda) keep an ordered, replayable log for days so multiple independent consumers can read at their own pace.

### 3.5 Caching Patterns (Cache-Aside, TTL, Invalidation, Stampede Protection)

```text
CACHE-ASIDE (Most Common):
  1. Check Redis for key `tenant:{tid}:plan`
  2. HIT  -> Return immediately (~1ms)
  3. MISS -> Query Postgres (~25ms) -> Store in Redis with TTL (e.g., 300s) -> Return
  4. On UPDATE -> Update DB first, then DELETE the cache key (never leave stale forever!)
```

- **Always set a TTL** so bugs can't leave stale data permanently.
- **Cache Stampede Protection:** When a hot key expires under heavy traffic, 1,000 requests might hit Postgres at once. Prevent it with **jittered TTLs** (`baseTtl + random(0..30s)`) or **single-flight locking**.
- **Tenant-prefix every cache key** (`t:${tenantId}:invoice:${id}`) to eliminate cross-tenant data leaks!

### 3.6 Integrating with ERP & CRM Systems (SAP, Salesforce, Webhooks, Anti-Corruption Layer)

Enterprise software rarely lives alone — it talks to **SAP, Oracle NetSuite, Workday, Salesforce, HubSpot, and Stripe**. Those systems have weird field names (`KUNNR`, `BUKRS`, `ZTERM`), rate limits, and scheduled maintenance windows.

**The Anti-Corruption Layer (ACL) Pattern:**
Wrap every external ERP/CRM inside a dedicated adapter that translates their ugly external DTOs into *your* clean domain types. If you ever switch from Salesforce to HubSpot, you rewrite *one adapter*, not 40 services.

```typescript
// Anti-Corruption Layer translating a messy SAP payload into our clean domain type
interface SapCustomerDto { KUNNR: string; NAME1: string; LAND1: string; ZTERM: string; }
interface DomainCustomer { externalId: string; displayName: string; countryCode: string; paymentTermsDays: number; }

export function mapSapCustomer(dto: SapCustomerDto): DomainCustomer {
  const termsMap: Record<string, number> = { NT30: 30, NT60: 60, Z000: 0 };
  return {
    externalId: dto.KUNNR,
    displayName: dto.NAME1.trim(),
    countryCode: dto.LAND1,
    paymentTermsDays: termsMap[dto.ZTERM] ?? 30,
  };
}
```

---

## Module 4: Advanced Mastery — Distributed Patterns, Multi-Tenancy, Governance, Modernization & DR

### 4.1 Event Sourcing & CQRS (Read/Write Separation)

- **Traditional CRUD:** Stores only the *current state* (`balance = $150`). You lose *how* it got there.
- **Event Sourcing:** Stores an **immutable, append-only log of facts** (`AccountOpened($0)`, `Deposited($200)`, `Withdrew($50)`). Current state is simply the replay/projection of those events — ideal for **banking ledgers, audit trails, inventory, and bookings**.
- **CQRS (Command Query Responsibility Segregation):** Uses one optimized model for **writes (Commands)** and separate denormalized read views (**Queries** — e.g., Elasticsearch or Postgres materialized views) for ultra-fast dashboards and reports.

> **Warning:** Don't use Event Sourcing everywhere! It adds schema-evolution and eventual-consistency complexity. Reserve it for domains where **audit history and temporal queries ("what was the balance last Tuesday?")** are core business requirements.

### 4.2 Distributed Transactions: Saga, Transactional Outbox & Idempotency

In microservices, you cannot run one SQL `BEGIN ... COMMIT` across two different databases (Order DB + Payment DB). Three patterns solve this reliably:

**1. The Transactional Outbox Pattern (No Lost Events!)**
Never do `await db.save(order); await kafka.publish(event);` — if the pod crashes between line 1 and line 2, the event is lost forever! Instead, write **both** the business row and an `outbox_events` row in **one atomic SQL transaction**:

```sql
CREATE TABLE outbox_events (
    id              UUID PRIMARY KEY,
    aggregate_type  TEXT NOT NULL,
    aggregate_id    UUID NOT NULL,
    event_type      TEXT NOT NULL,
    payload         JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at    TIMESTAMPTZ NULL
);
```
A background relay (or Debezium CDC) reads `WHERE published_at IS NULL`, publishes to Kafka/SQS, and marks `published_at = NOW()`.

**2. The Saga Pattern (Compensating Transactions)**
Break a multi-service workflow into local steps where every step has an **undo (compensation)** action if a later step fails:
```text
Order Service: Reserve Order
   -> Inventory Service: Reserve Stock  (Compensation: Release Stock)
   -> Payment Service: Charge Card      (Failure!)
   <- Inventory Service: Release Stock!
   <- Order Service: Mark Order CANCELLED
```

**3. Idempotency Keys (Duplicate-Safe Writes)**
Store every client `Idempotency-Key` in a unique table (`UNIQUE (tenant_id, idempotency_key)`). If a retried request arrives with the same key, immediately return the stored response instead of double-charging!

### 4.3 Multi-Tenancy: Silo vs. Bridge vs. Pool, Postgres RLS & BYOK

| Model | Isolation | Cost | Best For |
|-------|-----------|------|----------|
| **Silo** (DB/cluster per tenant) | Highest | Highest | Regulated banks, government, huge enterprises |
| **Bridge** (Schema per tenant) | Medium | Medium | Mid-market B2B (< ~500 tenants per DB) |
| **Pool** (Shared tables + `tenant_id`) | Logical (RLS) | Lowest | High-growth SaaS (1,000–100,000+ tenants) |

**PostgreSQL Row-Level Security (RLS) — Safety Net Against Bugs:**
Even if a developer forgets `WHERE tenant_id = $1`, **Postgres itself refuses to return another tenant's rows!**

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON invoices
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- On every request transaction (via connection pool wrapper):
-- SELECT set_config('app.current_tenant_id', '<verified-jwt-tenant-uuid>', true);
```

**BYOK (Bring Your Own Key):** Top enterprise tiers require **envelope encryption** where each tenant has a Data Encryption Key (DEK) wrapped by their own AWS KMS / GCP Cloud KMS Customer-Managed Key (CMK). If a tenant revokes their key, their data becomes mathematically unreadable (**crypto-shredding**).

### 4.4 Data Governance & Master Data Management (MDM)
- **Data Catalog & Lineage:** Know *what* PII columns exist, *who owns* them, and *where* data flows.
- **MDM (Golden Record):** When Customer #104 exists in Salesforce, SAP, and Zendesk with slightly different names/addresses, MDM matches, deduplicates, and publishes one authoritative **Golden Record** across the enterprise.
- **Retention & Classification:** Tag every field (`Public`, `Internal`, `Confidential`, `Restricted/PII`) and enforce automated TTL deletion policies.

### 4.5 Legacy Modernization with the Strangler Fig Pattern

Never attempt a **"Big Bang Rewrite"** of a 10-year-old monolith — most fail catastrophically. Instead, use the **Strangler Fig Pattern**:

```text
Phase 1: [API Gateway / Proxy] ---> 100% Legacy Monolith
Phase 2: [API Gateway / Proxy] --(billing/*)--> New Billing Service (shadow -> canary -> 100%)
                               --(rest)------> Legacy Monolith
Phase 3: [API Gateway / Proxy] ---> 100% Modern Services (retire legacy safely!)
```
Add **shadow traffic comparison** (compare new vs. legacy outputs silently) and **feature flags** so every cutover is reversible in seconds.

### 4.6 High Availability, DR/BCP (RTO/RPO) & Compliance (SOC 2, GDPR, ISO 27001)

Two numbers define every Disaster Recovery (DR) plan:
- **RTO (Recovery Time Objective):** *Maximum acceptable downtime* (e.g., *"back online within 15 minutes"*).
- **RPO (Recovery Point Objective):** *Maximum acceptable data loss* (e.g., *"lose at most 1 minute of transactions"*).

| Strategy | RTO | RPO | Relative Cost |
|----------|-----|-----|---------------|
| Backup & Restore | Hours–Days | Hours | `$` |
| Pilot Light (DB replicated, app scaled down) | Tens of min | Minutes | `$$` |
| Warm Standby (small live copy) | Minutes | Seconds | `$$$` |
| Multi-Region Active-Active | Seconds | ~0 | `$$$$` |

**Compliance Essentials (Design In, Don't Bolt On):**
- **SOC 2 Type II:** Continuous evidence of Security, Availability, Processing Integrity, Confidentiality, Privacy (PR reviews, MFA, access revocation, backups tested!).
- **ISO 27001:** Formal Information Security Management System (ISMS) risk register & annual audits.
- **GDPR:** Lawful basis, data minimization, **Right to Access/Export**, **Right to Erasure ("right to be forgotten")**, and 72-hour breach notification.

---

## Module 5: 3 Progressive Mini-Projects (Complete Code & Blueprints)

### Project 1 (Beginner): Layered Invoice REST API with Validation & Pagination
**Goal:** A clean, testable TypeScript Express API implementing strict Zod validation, cursor pagination, integer-cent money math, and RFC 9457 error formatting.

```typescript
// project1_invoice_api.ts
import express, { Request, Response, NextFunction } from "express";
import { randomUUID } from "crypto";
import { z } from "zod";

const app = express();
app.use(express.json());

interface Invoice {
  id: string;
  tenantId: string;
  customerEmail: string;
  amountCents: number;
  currency: "USD" | "EUR" | "KWD";
  createdAt: string;
}

const store: Invoice[] = [];

const CreateInvoiceSchema = z.object({
  customerEmail: z.string().email(),
  amountCents: z.number().int().positive(),
  currency: z.enum(["USD", "EUR", "KWD"]),
});

// Simulated auth middleware (in prod, verify signed OIDC JWT!)
app.use((req: Request, _res: Response, next: NextFunction) => {
  (req as any).tenantId = req.header("x-tenant-id") || "00000000-0000-0000-0000-000000000001";
  (req as any).traceId = req.header("x-trace-id") || randomUUID();
  next();
});

app.post("/v1/invoices", (req: Request, res: Response) => {
  const parsed = CreateInvoiceSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({
      type: "https://api.example.com/errors/validation-error",
      title: "Invalid Request Payload",
      status: 400,
      issues: parsed.error.issues,
      traceId: (req as any).traceId,
    });
  }
  const inv: Invoice = {
    id: randomUUID(),
    tenantId: (req as any).tenantId,
    ...parsed.data,
    createdAt: new Date().toISOString(),
  };
  store.push(inv);
  return res.status(201).json(inv);
});

app.get("/v1/invoices", (req: Request, res: Response) => {
  const tenantId = (req as any).tenantId;
  const limit = Math.min(Number(req.query.limit) || 10, 100);
  const cursor = req.query.cursor as string | undefined;

  const tenantRows = store.filter((i) => i.tenantId === tenantId);
  const startIdx = cursor ? Math.max(0, tenantRows.findIndex((i) => i.id === cursor) + 1) : 0;
  const page = tenantRows.slice(startIdx, startIdx + limit);
  const nextCursor = startIdx + limit < tenantRows.length ? page[page.length - 1]?.id : null;

  return res.json({ data: page, nextCursor });
});

// Health probe for Kubernetes / load balancers
app.get("/healthz", (_req, res) => res.json({ status: "ok" }));

// app.listen(3000, () => console.log("Listening on :3000"));
```

---

### Project 2 (Intermediate): Event-Driven Order-to-Notification Service with Outbox
**Goal:** Guarantee zero lost `OrderPlaced` events and duplicate-safe email delivery using the **Transactional Outbox** and **Idempotent Consumer** patterns.

```typescript
// project2_outbox_pattern.ts
import { randomUUID } from "crypto";

interface OrderRow { id: string; tenantId: string; totalCents: number; status: "PLACED"; }
interface OutboxRow { id: string; eventType: string; payload: object; publishedAt: string | null; }

// Simulated relational DB + message broker
const ordersTable: OrderRow[] = [];
const outboxTable: OutboxRow[] = [];
const processedEventIds = new Set<string>(); // idempotency ledger in consumer DB

// 1. Atomic "transaction": write Order + Outbox event together
export function placeOrderAtomic(tenantId: string, totalCents: number): OrderRow {
  const order: OrderRow = { id: randomUUID(), tenantId, totalCents, status: "PLACED" };
  const event: OutboxRow = {
    id: randomUUID(),
    eventType: "OrderPlaced.v1",
    payload: { orderId: order.id, tenantId, totalCents },
    publishedAt: null,
  };
  ordersTable.push(order);
  outboxTable.push(event);
  return order;
}

// 2. Background Outbox Relay publishes unpublished rows
export function runOutboxRelay(publishFn: (evt: OutboxRow) => void): number {
  let count = 0;
  for (const row of outboxTable) {
    if (row.publishedAt === null) {
      publishFn(row);
      row.publishedAt = new Date().toISOString();
      count++;
    }
  }
  return count;
}

// 3. Idempotent Consumer: safe even if broker delivers the same event 5 times!
export function handleOrderPlacedNotification(evt: OutboxRow): "SENT" | "SKIPPED_DUPLICATE" {
  if (processedEventIds.has(evt.id)) return "SKIPPED_DUPLICATE";
  console.log(`[EMAIL] Sent confirmation for event ${evt.id}:`, evt.payload);
  processedEventIds.add(evt.id);
  return "SENT";
}

// Demo run
const order = placeOrderAtomic("tenant-acme", 14900);
runOutboxRelay((evt) => {
  console.log("Attempt 1:", handleOrderPlacedNotification(evt)); // SENT
  console.log("Attempt 2:", handleOrderPlacedNotification(evt)); // SKIPPED_DUPLICATE
});
```

---

### Project 3 (Advanced): Multi-Tenant SaaS Starter Blueprint (RLS + RBAC + Audit Log)
**Goal:** Production-ready PostgreSQL schema blueprint combining **Row-Level Security**, **immutable audit logging**, and **idempotency keys**.

```sql
-- project3_multitenant_blueprint.sql
CREATE TABLE tenants (
    id          UUID PRIMARY KEY,
    slug        TEXT UNIQUE NOT NULL,
    name        TEXT NOT NULL,
    kms_key_arn TEXT,                       -- Optional BYOK CMK for Enterprise tier
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE idempotency_keys (
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    idem_key        TEXT NOT NULL,
    request_hash    TEXT NOT NULL,
    response_status INT NOT NULL,
    response_body   JSONB NOT NULL,
    expires_at      TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, idem_key)
);

-- Immutable, append-only audit trail (SOC 2 / ISO 27001 / GDPR accountability)
CREATE TABLE audit_logs (
    id          UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL REFERENCES tenants(id),
    actor_id    UUID NOT NULL,
    actor_role  TEXT NOT NULL,
    action      TEXT NOT NULL,              -- e.g. 'invoice.approved'
    entity_type TEXT NOT NULL,
    entity_id   UUID NOT NULL,
    diff_json   JSONB NOT NULL,
    trace_id    TEXT NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

ALTER TABLE audit_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_logs FORCE ROW LEVEL SECURITY;

CREATE POLICY audit_tenant_isolation ON audit_logs
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Enforce append-only semantics: block accidental UPDATE/DELETE at the DB level!
CREATE OR REPLACE FUNCTION forbid_audit_mutation() RETURNS trigger AS $$
BEGIN
    RAISE EXCEPTION 'audit_logs is append-only; % is not allowed', TG_OP;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_no_update_delete
    BEFORE UPDATE OR DELETE ON audit_logs
    FOR EACH ROW EXECUTE FUNCTION forbid_audit_mutation();
```

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

### Exercise 1: Convert Uptime Percentage to Yearly Downtime Budget
**Task:** Write a function calculating allowed downtime minutes per year for a given SLA (`99.9%`, `99.95%`, `99.99%`).

**Solution:**
```typescript
function allowedDowntimeMinutesPerYear(slaPercent: number): number {
  const totalMinutes = 365 * 24 * 60; // 525,600
  return Number(((totalMinutes * (100 - slaPercent)) / 100).toFixed(2));
}
console.log(allowedDowntimeMinutesPerYear(99.9));  // 525.60 min (~8.76 hrs)
console.log(allowedDowntimeMinutesPerYear(99.99)); // 52.56 min
```

### Exercise 2: Prevent Floating-Point Money Bugs
**Task:** Write `splitTotalCents(totalCents, ways)` that distributes remainder cents fairly so parts always sum back to `totalCents`.

**Solution:**
```typescript
function splitTotalCents(totalCents: number, ways: number): number[] {
  const base = Math.floor(totalCents / ways);
  const remainder = totalCents % ways;
  return Array.from({ length: ways }, (_, i) => (i < remainder ? base + 1 : base));
}
console.log(splitTotalCents(1000, 3)); // [334, 333, 333] -> sums to 1000!
```

### Exercise 3: Design a Tenant-Safe Cache Key Helper
**Task:** Ensure every Redis key includes `tenantId` and version so schema changes never corrupt cached reads.

**Solution:**
```typescript
function cacheKey(tenantId: string, resource: string, id: string, version = "v1"): string {
  if (!tenantId.trim()) throw new Error("tenantId is required for cache keys");
  return `${version}:t:${tenantId}:${resource}:${id}`;
}
```

### Exercise 4: Add Jittered TTL to Prevent Cache Stampedes
**Task:** Return a TTL between `baseSeconds` and `baseSeconds + maxJitterSeconds`.

**Solution:**
```typescript
function jitteredTtl(baseSeconds: number, maxJitterSeconds = 30): number {
  return baseSeconds + Math.floor(Math.random() * (maxJitterSeconds + 1));
}
```

### Exercise 5: Enforce RBAC Permission Checks
**Task:** Write `requirePermission(role, permission)` that throws a `403` error if unauthorized.

**Solution:**
```typescript
const GRANTS: Record<string, Set<string>> = {
  VIEWER: new Set(["read"]),
  EDITOR: new Set(["read", "write"]),
  ADMIN: new Set(["read", "write", "delete"]),
};

function requirePermission(role: string, perm: string): void {
  if (!GRANTS[role]?.has(perm)) {
    const err: any = new Error(`Role '${role}' lacks permission '${perm}'`);
    err.statusCode = 403;
    throw err;
  }
}
```

### Exercise 6: Implement an Exponential Backoff Schedule
**Task:** Generate retry delays (ms) capped at `maxDelayMs` for `attempt = 0..n`.

**Solution:**
```typescript
function backoffMs(attempt: number, baseMs = 200, maxDelayMs = 10_000): number {
  return Math.min(maxDelayMs, baseMs * 2 ** attempt);
}
// 200, 400, 800, 1600, 3200, 6400, 10000
```

### Exercise 7: Write an Idempotency Check Wrapper
**Task:** Return the cached response if `(tenantId, key)` was already processed.

**Solution:**
```typescript
const seen = new Map<string, any>();

async function withIdempotency<T>(tenantId: string, key: string, work: () => Promise<T>): Promise<T> {
  const composite = `${tenantId}:${key}`;
  if (seen.has(composite)) return seen.get(composite);
  const result = await work();
  seen.set(composite, result);
  return result;
}
```

### Exercise 8: SQL Query to Find Unpublished Outbox Events Safely
**Task:** Write a Postgres query that lets multiple worker pods poll `outbox_events` concurrently *without* processing the same row twice.

**Solution:**
```sql
SELECT id, aggregate_type, event_type, payload
FROM outbox_events
WHERE published_at IS NULL
ORDER BY created_at ASC
LIMIT 100
FOR UPDATE SKIP LOCKED;
```
`FOR UPDATE SKIP LOCKED` prevents double-publishing and lock contention across parallel relay workers!

### Exercise 9: Cursor-Based Pagination Token Encode/Decode
**Task:** Encode and decode `{ createdAt, id }` into an opaque Base64URL cursor.

**Solution:**
```typescript
interface CursorPayload { createdAt: string; id: string; }

const encodeCursor = (c: CursorPayload): string =>
  Buffer.from(JSON.stringify(c), "utf8").toString("base64url");

const decodeCursor = (token: string): CursorPayload =>
  JSON.parse(Buffer.from(token, "base64url").toString("utf8"));
```

### Exercise 10: Anti-Corruption Layer for Legacy Webhook Status Codes
**Task:** Map messy legacy ERP statuses (`"01"`, `"02"`, `"99"`) to clean domain statuses (`"PENDING"`, `"APPROVED"`, `"REJECTED"`), failing fast on unknown values.

**Solution:**
```typescript
type DomainStatus = "PENDING" | "APPROVED" | "REJECTED";

function mapLegacyStatus(code: string): DomainStatus {
  const map: Record<string, DomainStatus> = {
    "01": "PENDING",
    "02": "APPROVED",
    "99": "REJECTED",
  };
  const mapped = map[code];
  if (!mapped) throw new Error(`Unknown legacy status code: ${code}`);
  return mapped;
}
```

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### Top 10 Common Beginner Mistakes (and How to Fix Them)

| # | Beginner Mistake | Fix |
|---|------------------|-----|
| 1 | Jumping to 15 microservices on Day 1 | Start with a **Modular Monolith**; split only when scale/teams/compliance force it |
| 2 | Storing money as `FLOAT` / `DOUBLE` | Always use **integer minor units** (`BIGINT amount_cents`) + explicit `currency` |
| 3 | Forgetting `tenant_id` in cache keys, indexes, or queries | Prefix cache keys, lead composite indexes with `tenant_id`, and enable **Postgres RLS** |
| 4 | Calling `db.save()` then `kafka.publish()` separately | Use the **Transactional Outbox** pattern inside one atomic SQL transaction |
| 5 | Using `OFFSET 50000` pagination on large tables | Switch to **keyset / cursor pagination** |
| 6 | Dropping/renaming DB columns in one deploy | Use **Expand-and-Contract** zero-downtime migrations |
| 7 | Assuming queues guarantee "exactly once" delivery | Assume **at-least-once**; make every consumer **idempotent** + configure a **DLQ** |
| 8 | Letting external ERP/CRM schemas leak across the whole app | Wrap every vendor API in an **Anti-Corruption Layer (ACL)** |
| 9 | Doing a "Big Bang Rewrite" of a legacy monolith | Migrate incrementally with the **Strangler Fig** pattern + shadow traffic |
| 10 | Claiming "we have backups" without ever testing restores | Define **RTO/RPO** and run regular automated DR restore drills |

### Self-Assessment Mastery Checklist

Check off each skill as you can **design and implement it from memory**:

**Beginner (Module 1)**
- [ ] Explain why enterprise software differs from a startup app using the Food Truck vs. Hotel analogy.
- [ ] Define `tenant`, `NFR`, `idempotency`, `SLI`, `SLO`, and `SLA`.
- [ ] Build a clean Controller → Service → Repository endpoint with integer-cent money math.

**Core Foundations (Module 2)**
- [ ] Write measurable NFRs for latency, availability, security, and compliance.
- [ ] Design versioned REST APIs with cursor pagination, `Idempotency-Key`, and RFC 9457 errors.
- [ ] Write normalized SQL with constraints, tenant-first composite indexes, and Expand-and-Contract migrations.

**Intermediate Builder (Module 3)**
- [ ] Justify Modular Monolith vs. Microservices using concrete trade-offs.
- [ ] Model a Bounded Context and protect business invariants inside a pure Aggregate Root.
- [ ] Explain OAuth 2.0 vs. OIDC vs. SSO/SAML and implement RBAC middleware.
- [ ] Design async queue workflows with retries, DLQs, cache-aside with TTL/jitter, and an ERP ACL.

**Advanced Mastery (Module 4)**
- [ ] Explain when to use Event Sourcing & CQRS (and when *not* to).
- [ ] Implement Transactional Outbox, Saga compensations, and idempotency keys.
- [ ] Choose Silo/Bridge/Pool multi-tenancy and enforce **PostgreSQL RLS** + BYOK envelope encryption.
- [ ] Plan MDM Golden Records, Strangler Fig legacy modernization, HA/DR (`RTO`/`RPO`), and SOC 2 / GDPR / ISO 27001 readiness.

---
*Congratulations on completing **Enterprise Software Engineering: From Single App to Global Systems**! Great enterprise architecture is never about showing off clever diagrams — it is about earning trust through simplicity, isolation, auditability, and resilience.*
