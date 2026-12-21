# Testing, API Design & Low-Level Design (LLD) Interview Bible — Basic → Senior → Staff/Principal

> **File**: `28_Testing_API_Design_LLD_Interview_Notes.md`
> **Target Roles**: SWE II · Senior SWE · Tech Lead / Engineering Manager · Staff / Principal / Solution Architect
> **Goal**: One self-contained, textbook-level playbook: testing strategy (pyramid/trophy, unit/integration/e2e/contract), Jest/Vitest, React Testing Library, Playwright/Cypress, test doubles, flaky-test engineering, coverage truth, TDD; API design (REST maturity, versioning, pagination, idempotency, RFC 7807 errors, rate limiting, webhooks), GraphQL (schema, N+1/DataLoader, persisted queries, federation), gRPC decision table, OpenAPI, OAuth2/OIDC/JWT; LLD/OOP (SOLID with code, nine patterns that actually get asked, six worked case studies with Mermaid class diagrams, concurrency in LLD); plus tiered Q&A, verbatim scripts, trap chains, common mistakes, timed drills, checklist, flashcards, rubric.
> **Honesty note**: Scenarios are generic labelled examples. In an interview, claim only work you actually did; present the rest as designs you can defend.

---

## Target Role Expectations

| Dimension | Mid-Level | Senior | Staff / Principal / Architect |
|---|---|---|---|
| **Testing** | Writes unit tests for own code | Designs suite shape, kills flakiness, tests behaviour not implementation | Quality strategy across teams: gates, environments, test data, release confidence |
| **API design** | CRUD endpoints that work | Versioning, pagination, idempotency, error contract, auth done right | API as product: evolution, deprecation, multi-client governance, cost/abuse |
| **GraphQL/gRPC** | Can consume an API | Schema design, N+1 fix, when not to use GraphQL | Federation boundaries, persisted queries, protocol selection per boundary |
| **LLD** | Classes for the happy path | SOLID applied, patterns named with trade-offs, extensibility points | Concurrency, failure modes, evolution over years, what *not* to abstract |
| **Judgement** | Follows the brief | States trade-offs unprompted | Prices options: latency, cost, team skill, reversibility |

## Table of Contents

1. Testing Strategy: Pyramid, Trophy, and What Each Layer Proves
2. Unit Testing: Jest/Vitest, Test Doubles, Mocking vs Stubbing
3. Component Testing: React Testing Library
4. Integration, Contract, and E2E Testing: Playwright/Cypress
5. Flaky Tests, Coverage Truth, TDD
6. REST API Design Deep Dive
7. GraphQL Deep Dive
8. gRPC vs REST vs GraphQL, OpenAPI, Auth (OAuth2/OIDC/JWT)
9. LLD/OOP: SOLID with Code
10. Design Patterns That Actually Get Asked
11. Six Worked LLD Case Studies
12. Concurrency in LLD
13. 36+ Tiered Q&A
14. 10 Verbatim 60-Second vs 3-Minute Scripts
15. Trap Chains, Common Mistakes, Timed Drills, Checklist, Flashcards, Rubric

---

## 1. Testing Strategy: Pyramid, Trophy, and What Each Layer Proves

### 1.1 The pyramid and the trophy — same idea, different emphasis

```mermaid
flowchart TD
    subgraph Pyramid["Classic Test Pyramid"]
        E1["E2E — few, slow, brittle,<br/>prove user journeys"] --> I1["Integration — some<br/>prove components cooperate"]
        I1 --> U1["Unit — many, fast, isolated<br/>prove logic"]
    end
    subgraph Trophy["Testing Trophy (frontend-leaning)"]
        E2["E2E — few"] --> I2["Integration — MOST<br/>prove behaviour through<br/>realistic seams"]
        I2 --> U2["Unit — some, pure logic"]
        U2 --> S2["Static — types + lint<br/>catch whole error classes free"]
    end
```

Both say: **cheap, fast, precise tests at the bottom; expensive, slow, broad tests at the top; never invert it** (the "ice-cream cone": manual/e2e-heavy suite that is slow, flaky, and still misses logic bugs). The trophy's correction: for UI-heavy code, integration tests through rendered components catch more real bugs per test than isolated unit tests of internals, and static typing/linting is a test layer with near-zero runtime cost.

**What each layer proves — say it this way in interviews:**

| Layer | Proves | Does not prove | Speed/cost | Example |
|---|---|---|---|---|
| Static (types/lint) | Whole classes of errors absent | Behaviour | Instant | TypeScript strict, ESLint rules |
| Unit | Pure logic correct across edge cases | Wiring, real I/O behaviour | ms | Pricing rules, parsers, state machines |
| Component/integration | Units cooperate; UI behaviour via user actions | Real backend contract | 10ms–1s | RTL form test with mocked API (MSW) |
| API/contract | Provider honours consumer expectations | Full journey | 100ms–s | Pact consumer/provider verification |
| E2E | Critical journeys work in real browser + stack | Exhaustive logic (too slow) | seconds–minutes | Login → checkout → confirmation |
| Non-functional | Performance, a11y, security, resilience | Functional correctness | Varies | k6 load, axe, chaos drills |

### 1.2 Test design principles seniors state unprompted

- **Test behaviour, not implementation.** Assert observable outcomes (rendered text, returned value, emitted event, DB state), not private methods/call counts of internals — implementation tests break on every refactor and prove nothing about correctness.
- **Arrange–Act–Assert** (Given–When–Then): one behaviour per test, name states scenario + expectation: `rejects expired coupon with 422`.
- **Deterministic**: no reliance on wall clock, randomness, network, test order, or shared mutable state. Inject clocks/ids; seed randomness; each test builds its own data.
- **Fast feedback**: unit suite in seconds, PR gate in minutes; slow suites get skipped, and skipped suites are decoration.
- **Test the risk, not the code**: coverage follows business criticality and change frequency — payments/auth/money math dense; generated code and trivial getters sparse.
- **F.I.R.S.T.**: Fast, Independent, Repeatable, Self-validating, Timely (written with the code, not "later").

### 1.3 What to test where — decision examples

Pricing/discount rules with 40 edge cases → unit tests (table-driven). Checkout form validation + submit + error display → RTL integration with MSW. "Can a real user pay?" → one Playwright e2e on staging with test payment mode. "Did the orders service break the mobile app's expected fields?" → contract test. "Does it hold at 5× traffic?" → load test, not more unit tests.

---

## 2. Unit Testing: Jest/Vitest, Test Doubles, Mocking vs Stubbing

### 2.1 Jest vs Vitest (know both, choose by ecosystem)

| | Jest | Vitest |
|---|---|---|
| Runner | Own runtime, mature ecosystem | Vite-native, ESM-first, very fast watch/HMR-style reruns |
| API | describe/it/expect, jest.fn/mock/spyOn | Compatible API (vi.fn/mock/spyOn) — migration is mostly mechanical |
| Transform | Babel/ts-jest/SWC config | Vite pipeline — same config as the app |
| Fit | Existing Jest estates, React Native, Node services | Vite/React/TS projects, new frontend code |

Either is defensible; the interview signal is knowing *why* (config sharing, ESM, speed) rather than brand loyalty. For Java: JUnit 5 + Mockito + AssertJ; Python: pytest + fixtures. Concepts transfer; syntax is lookup-able.

```typescript
// money.test.ts — table-driven unit tests for pure logic
import { describe, it, expect } from 'vitest';
import { applyDiscount } from './money';

describe('applyDiscount', () => {
  it.each([
    [10_000, 10, 9_000],   // ₹100.00 at 10% -> ₹90.00 (paise/cents)
    [10_000, 0, 10_000],
    [10_000, 100, 0],
    [999, 33, 669],        // rounding: define and pin the rule
  ])('applyDiscount(%i, %i%%) = %i', (amount, pct, expected) => {
    expect(applyDiscount(amount, pct)).toBe(expected);
  });

  it('rejects negative amounts and pct over 100', () => {
    expect(() => applyDiscount(-1, 10)).toThrow(RangeError);
    expect(() => applyDiscount(100, 101)).toThrow(RangeError);
  });
});
```

Matchers that matter: `toBe` (identity/primitive), `toEqual` (deep), `toStrictEqual` (undefined props/class), `toThrow`, `resolves/rejects` for async, `toHaveBeenCalledWith` sparingly (behaviour over interaction where possible). Async tests must `await`/`return` — a floating promise assertion is a test that always passes. Fake timers (`vi.useFakeTimers()`, `advanceTimersByTime`) for debounce/retry logic; restore real timers after.

### 2.2 Test doubles taxonomy — precise vocabulary wins points

| Double | Definition | Example |
|---|---|---|
| **Dummy** | Passed, never used | Placeholder logger argument |
| **Stub** | Returns canned answers to calls | `getUser` returns fixed user |
| **Spy** | Stub that records calls for later assertion | Assert email sender called once |
| **Mock** | Pre-programmed expectations; verifies interactions | Mockito `verify(repo).save(...)`; Jest mock with call assertions |
| **Fake** | Working lightweight implementation | In-memory repository, fake clock, MSW handler |

**Mocking vs stubbing**: stubbing supplies *inputs* (state verification — "given this user, result is X"); mocking verifies *interactions* (behaviour verification — "it must call the payment gateway exactly once with this amount"). Prefer state verification; reserve interaction verification for true side-effect boundaries (sent email, published event, charged card) where the call *is* the outcome.

**Over-mocking smell**: test mocks every collaborator and asserts call sequences — it now tests the mock setup, breaks on refactor, and passes while production wiring is broken. Fixes: test at a higher seam (integration with fakes), use real objects for pure collaborators, mock only at architectural boundaries (network, clock, randomness, third-party SDKs). **"Don't mock what you don't own"** — wrap third-party SDKs behind your own interface and fake that; mocking SDK internals couples tests to vendor implementation.

```typescript
// Fake repository: real behaviour, no database
class InMemoryOrderRepo implements OrderRepo {
  private orders = new Map<string, Order>();
  async save(order: Order) { this.orders.set(order.id, structuredClone(order)); }
  async findById(id: string) { return this.orders.get(id) ?? null; }
}

// Dependency injection makes the seam explicit — no module-mock magic needed
const service = new OrderService(new InMemoryOrderRepo(), fakeClock, stubPaymentGateway);
```

Module mocking (`vi.mock('./api')`) exists and is sometimes pragmatic, but constructor/parameter injection is the design that stays testable without framework magic — say so; it connects testing to LLD (Section 9, Dependency Inversion).

---

## 3. Component Testing: React Testing Library

RTL's guiding principle: **"The more your tests resemble the way your software is used, the more confidence they can give you."** Query by what users perceive: role, label, text, placeholder — not CSS classes, component state, or test ids (last resort).

**Query priority** (memorise): `getByRole` (with accessible name) > `getByLabelText` > `getByPlaceholderText` > `getByText` > `getByDisplayValue` > `getByTestId`. Async: `findBy*` (waits). Absence: `queryBy*` + `not.toBeInTheDocument()`. `getBy*` throws if missing/multiple — that failure message is a feature.

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.post('/api/login', async ({ request }) => {
    const { email, password } = await request.json();
    if (password === 'correct') return HttpResponse.json({ token: 't' });
    return HttpResponse.json({ title: 'Invalid credentials' }, { status: 401 });
  }),
);
beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('shows error for wrong password, succeeds for correct one', async () => {
  const user = userEvent.setup();
  render(<LoginForm />);
  await user.type(screen.getByLabelText(/email/i), 'a@example.com');
  await user.type(screen.getByLabelText(/password/i), 'wrong');
  await user.click(screen.getByRole('button', { name: /sign in/i }));
  expect(await screen.findByRole('alert')).toHaveTextContent(/invalid credentials/i);

  await user.clear(screen.getByLabelText(/password/i));
  await user.type(screen.getByLabelText(/password/i), 'correct');
  await user.click(screen.getByRole('button', { name: /sign in/i }));
  expect(await screen.findByText(/welcome/i)).toBeInTheDocument();
});
```

Key points: **userEvent over fireEvent** (simulates real focus/keyboard/pointer sequences); **MSW** mocks at the network boundary so components, hooks, and fetch code all run for real — the trophy's integration sweet spot; assert on accessible roles doubles as an accessibility check (a button without an accessible name fails the test before it fails a screen-reader user). Snapshot tests: useful narrowly (stable serialised output, design-system primitives), harmful as blanket UI snapshots nobody reads — a snapshot updated without reading is a test that asserts "whatever it does now." Prefer explicit assertions; if snapshots, keep them small and review diffs.

---

## 4. Integration, Contract, and E2E Testing: Playwright/Cypress

### 4.1 Integration tests (backend)

Real database (Testcontainers spins ephemeral Postgres/MySQL/Redis in Docker), real HTTP layer (supertest / Spring MockMvc / httpx), fake only external third parties. Prove: migrations apply, queries return correct shapes, transaction boundaries hold, auth middleware rejects. Test data via factories/builders with explicit overrides, isolated per test (transaction rollback or truncate), never shared fixtures mutated across tests.

### 4.2 Contract testing

Problem: consumer (mobile app) and provider (orders API) deploy independently; provider renames a field; app breaks in production despite both suites passing. **Consumer-driven contracts (Pact)**: consumer test records expected request/response pairs (the pact); provider verification replays them against the real provider in CI. Schema-based alternative: OpenAPI spec validated in CI + consumer generated-client compile checks; GraphQL schema registry with breaking-change detection. Contract tests prove *compatibility*, not correctness of business logic — they complement, not replace, provider tests.

### 4.3 E2E: Playwright vs Cypress

| | Playwright | Cypress |
|---|---|---|
| Browsers | Chromium, Firefox, WebKit; multi-tab/origin, mobile emulation | Chromium-family + Firefox/WebKit (experimental historically); single tab model |
| Model | Out-of-process, async/await, auto-waiting locators | In-browser runner, chainable commands, time-travel debugging UI |
| Parallelism | Built-in sharding/workers | Parallel via Cypress Cloud / CI splitting |
| Network | Route interception, HAR, tracing (trace viewer) | Intercept/stub, strong DX |
| Fit | Cross-browser, complex flows, API+e2e in one tool | Teams valuing interactive debugging DX |

Both beat Selenium-era flakiness via auto-waiting. E2E discipline regardless of tool:

- **Few, critical journeys only**: login, core purchase/creation flow, payment, permission boundary. Logic permutations belong in lower layers.
- **Locators by role/label** (`getByRole`), never brittle CSS/XPath chains or nth-child.
- **No fixed sleeps** (`waitForTimeout(3000)` is flakiness with a delay); rely on auto-wait/assertion polling (`expect(locator).toBeVisible()`).
- **Seed state via API/DB**, not by clicking through setup UI; each test independent, parallel-safe, unique data (unique email per run).
- **Test in production-like environment** with test-mode third parties (payment sandbox); artefacts on failure: trace, screenshot, video, console/network logs.
- **Quarantine policy**: flaky e2e is removed from the gate immediately, ticketed, fixed or deleted within a sprint — a red suite everyone ignores protects nothing.

```typescript
import { test, expect } from '@playwright/test';

test('user can complete checkout', async ({ page, request }) => {
  const user = await seedUser(request);            // API setup, not UI clicks
  await page.goto('/login');
  await page.getByLabel('Email').fill(user.email);
  await page.getByLabel('Password').fill(user.password);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await page.getByRole('link', { name: 'Checkout' }).click();
  await page.getByRole('button', { name: 'Pay' }).click();
  await expect(page.getByRole('heading', { name: /order confirmed/i })).toBeVisible();
});
```

---

## 5. Flaky Tests, Coverage Truth, TDD

### 5.1 Flaky tests: causes and engineering fixes

A flaky test passes and fails on identical code. Causes, in rough frequency order: **timing/async** (sleep-based waits, un-awaited promises, race with rendering), **shared state/order dependence** (tests pass alone, fail together), **external services** (real network, third-party sandbox), **time/date** (midnight, timezone, DST), **randomness** (unseeded data, port collisions), **resource contention** (parallel tests, same DB rows), **animation/layout** in e2e.

Fixes: auto-waiting assertions; fake/injected clocks; unique data per test; hermetic fakes/MSW/Testcontainers; deterministic seeds; retry *only* as a diagnostic signal (Playwright retries with trace capture), never as the fix — a test needing retries is a bug report against the test or the product race it exposed. Track flake rate as a metric; quarantine fast; deletion of a flaky low-value test is a legitimate fix. Senior line: *"Flakiness is not a testing inconvenience; it trains the team to ignore red builds, which silently deletes the entire suite's value."*

### 5.2 Coverage truth

Line/branch coverage measures *execution*, not *verification*: a test can execute every line with no assertions and 100% coverage proves nothing. Coverage is a **gap-finder**, not a target: uncovered lines in critical paths are questions; 100% as a gate invites assertion-free tests and mock-heavy theatre. Better signals: branch coverage on core logic, **mutation testing** (Stryker/PIT: mutate code — flip `>` to `>=`, delete a line — and check tests kill the mutant; measures assertion strength), defect-escape rate, flake rate, suite runtime. Reasonable stance: high coverage (80–90%+) on business logic, pragmatic elsewhere, ratchet (never decrease) over absolute mandates.

### 5.3 TDD — honest version

Red → Green → Refactor: write a failing test for the next behaviour, minimal code to pass, refactor with tests as safety net. Real benefits: forces testable design (seams, injection), pins requirements as executable examples, small steps. Real costs/limits: exploratory/UI/spike work fits poorly; test-first for known-shape logic (parsers, pricing, state machines, bug fixes — regression test first) fits excellently. Interview stance: *"I use TDD where the behaviour is specifiable up front and the cost of regression is high; for exploratory work I prototype, then lock behaviour with tests before it hardens. The non-negotiable is tests with the change, not the ceremony order."* BDD (Given-When-Then, Cucumber) is TDD's communication dialect — valuable when non-engineers co-own scenarios, overhead when they don't.

### 5.4 CI quality gates (putting it together)

PR pipeline: typecheck + lint → unit/component (parallel, cached) → integration (Testcontainers) → contract verification → build → e2e smoke on preview deploy → full e2e nightly/on merge. Merge blocked on red; flaky quarantine path defined; artefacts retained; test-impact analysis (run affected tests) when suite grows. Environments: ephemeral preview per PR beats one shared staging queue.

---

## 6. REST API Design Deep Dive

### 6.1 Resources, methods, status codes

Nouns, plural, hierarchical where ownership is real: `GET /orders/{id}/items`. Methods with correct semantics: GET safe+idempotent, PUT idempotent replace, PATCH partial (JSON Merge Patch RFC 7396 / JSON Patch RFC 6902), DELETE idempotent, POST neither (creation/actions). Status codes used precisely: 200/201 (+Location)/202 (async accepted)/204; 400 validation, 401 unauthenticated, 403 authenticated-but-forbidden, 404 (also used to hide existence), 409 conflict (version/state), 410 gone, 422 semantic validation (choose 400 vs 422 once, document), 429 rate-limited (+Retry-After), 500 generic / 502/503/504 upstream distinctions. Never 200 with `{success:false}`.

**Richardson Maturity Model**: Level 0 — one endpoint, POST everything (RPC over HTTP). Level 1 — resources/URIs. Level 2 — HTTP verbs + status codes properly (where good APIs live). Level 3 — HATEOAS hypermedia controls (discoverability; rare in practice outside specific domains — know it, don't cargo-cult it).

### 6.2 Versioning and evolution

Strategies: URI (`/v1/orders` — explicit, cache-friendly, most common), header/media-type (`Accept: application/vnd.x.v2+json` — purer, harder to debug), query param (avoid). Evolution rules that delay versioning: additive changes only (new optional fields, new endpoints); never rename/remove/retype fields, never tighten validation, never change error semantics in place; consumers must ignore unknown fields (tolerant reader). Deprecation: announce, `Deprecation`/`Sunset` headers, usage metrics per client/version, migration guide, removal date honoured. Internal APIs can evolve faster with coordinated deploys; public APIs are forever — design accordingly.

### 6.3 Pagination, filtering, sorting

- **Offset/limit**: simple, jump-to-page, degrades deep + drifts under inserts. Fine for admin UIs/small sets.
- **Cursor/keyset**: opaque cursor encoding last-seen sort key `(created_at, id)`; stable, index-driven, no deep-page cost; no random page access. Default for feeds/lists at scale (Book 27 §2.3).
- Response envelope: `{ data: [...], page: { nextCursor, hasMore } }`; total count only when cheap/needed (estimate or omit).
- Filtering: explicit query params (`?status=paid&createdAfter=...`), allowlisted sort fields (`?sort=-createdAt`), never raw SQL/order strings from clients (injection + index abuse). Cap `limit` (default 50, max 200).

### 6.4 Idempotency keys

POST creates are not naturally idempotent; network retry after timeout = unknown outcome = duplicate order/charge. Client sends `Idempotency-Key: <uuid>` per logical operation; server stores key + request fingerprint + response; replay returns stored response; same key + different payload = 422/409. Store with TTL (24h+), unique constraint as the race-proof mechanism, in-progress state handling (concurrent duplicate → 409 or wait). Stripe's API is the reference implementation to cite.

```http
POST /v1/payments HTTP/1.1
Idempotency-Key: 9b2f...-uuid
Content-Type: application/json

{ "amountCents": 49900, "currency": "INR", "orderId": "ord_123" }
```

### 6.5 Error format: RFC 7807 Problem Details

```json
{
  "type": "https://api.example.com/problems/insufficient-funds",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "Account balance is below the requested amount.",
  "instance": "/v1/payments/pay_123",
  "traceId": "abc-123",
  "errors": [ { "field": "amountCents", "code": "exceeds_balance" } ]
}
```

One error shape everywhere (`application/problem+json`): machine-readable `type`/`code` for client logic, human `title/detail` for developers, field errors for forms, `traceId` for support correlation. Never leak stack traces/SQL/internal hostnames; never make clients parse English sentences to branch logic.

### 6.6 Rate limiting and abuse control

Algorithms: fixed window (simple, boundary bursts), sliding window log/counter (smoother), token bucket (burst + sustained rate — the usual right answer), leaky bucket (smooth outflow). Dimensions: per API key/user, per IP (unauthenticated), per endpoint cost class (search/export expensive). Response: 429 + `Retry-After` + `X-RateLimit-Limit/Remaining/Reset` (or IETF RateLimit headers). Implementation: Redis token bucket via Lua (Book 27 §8.3) at gateway/edge; distributed correctness vs latency trade-off stated. Also: payload size limits, timeouts, pagination caps — rate limiting is one layer of abuse defence, with auth, quotas (daily/monthly business limits), and anomaly alerts.

### 6.7 Webhooks: signatures, retries, ordering

```mermaid
sequenceDiagram
    participant S as Your service
    participant C as Consumer endpoint
    S->>C: POST /webhooks {id, type, created, data}<br/>Signature: t=...,v1=HMAC_SHA256(secret, t.body)
    alt 2xx within timeout
        C-->>S: 200 OK
    else timeout / 5xx
        S->>S: schedule retry, exponential backoff + jitter<br/>(minutes → hours → days, capped)
        S->>C: redeliver same event id
    end
```

Design rules: **sign** payloads (HMAC-SHA256 over timestamp + raw body, constant-time compare, replay window on timestamp, secret rotation with two active secrets); **at-least-once delivery** — consumers dedupe by event `id`, you retry with exponential backoff + jitter for hours/days then dead-letter + dashboard/manual replay; **ordering not guaranteed** across events — include `created` + resource version, consumers fetch current state or apply version checks; thin vs fat payloads (id-only + fetch-back is fresher and safer; fat is convenient — choose deliberately); consumer endpoint must ack fast (2xx) and process async; your sender must isolate slow consumers (per-endpoint queues/concurrency caps) so one dead endpoint doesn't block others; test events + delivery logs in a developer dashboard are part of the product.

---

## 7. GraphQL Deep Dive

### 7.1 Schema design

Schema-first, typed contract: `type`, `Query`, `Mutation`, `Subscription`, enums, input types, interfaces/unions for polymorphism. Design rules: nullable vs non-null deliberately (non-null field error nulls the parent — one bad field can blank a screen; be conservative with `!` on fields that can fail independently); connections (Relay spec: `edges { node cursor }`, `pageInfo`) for lists; mutations take single `input` object, return payload type with the mutated object + user errors as data (not only top-level errors); global object ids (`Node` interface) for cache refetch; deprecate fields (`@deprecated(reason:)`) instead of removing — schema evolves additively, no version numbers; descriptions on every public field (schema is documentation).

```graphql
type Order { id: ID!, status: OrderStatus!, totalCents: Int!, items: [OrderItem!]!, customer: Customer }
type Query { order(id: ID!): Order, orders(first: Int = 50, after: String): OrderConnection! }
input CreateOrderInput { customerId: ID!, items: [OrderItemInput!]!, idempotencyKey: String! }
type CreateOrderPayload { order: Order, userErrors: [UserError!]! }
type Mutation { createOrder(input: CreateOrderInput!): CreateOrderPayload! }
```

### 7.2 N+1 and DataLoader

Naive resolvers: list of 50 orders, each resolves `customer` with its own query = 1 + 50. **DataLoader** batches all loads requested in one tick into a single `WHERE id IN (...)`, caches per request, and must return results aligned to key order:

```typescript
import DataLoader from 'dataloader';

const customerLoader = new DataLoader<string, Customer>(async (ids) => {
  const rows = await db.query('SELECT * FROM customers WHERE id = ANY($1)', [ids]);
  const byId = new Map(rows.map(r => [r.id, r]));
  return ids.map(id => byId.get(id) ?? new Error(`customer ${id} not found`));
});
// In resolver: customer: (order) => customerLoader.load(order.customerId)
// One loader per request (per-request cache); never share across users (auth leakage).
```

Same pattern solves N+1 in REST/ORM batching. Also know: query cost/depth limiting (nested `friends { friends { ... } }` DoS), timeouts, disabling introspection in production public APIs (or allowlisting), persisted queries below.

### 7.3 Persisted queries, caching, federation

- **Persisted queries**: client sends query hash; server executes only pre-registered documents (allowlist). Benefits: smaller payloads, abuse control (no arbitrary queries), CDN-cacheable GETs. Automatic Persisted Queries (APQ) register on first miss. For public APIs this is a security control, not just performance.
- **Caching**: HTTP caching is weak for POST GraphQL; client caches (Apollo/Relay normalised cache by id) do the heavy lifting; server response caching per query+variables for public data; field-level TTLs are manual. If CDN caching is central, REST may fit better — say so.
- **Federation** (Apollo Federation / schema stitching): multiple subgraph services each own part of the schema; gateway composes; entities referenced by key (`@key(fields: "id")`), reference resolvers fetch cross-service fields. Benefits: team autonomy at scale. Costs: gateway complexity, distributed query planning latency, schema governance discipline. Alternative: modular monolith with one schema until team boundaries truly demand federation. **GraphQL is not "REST but better"**: it shines for varied client data needs (mobile/web/partners over one graph), hurts for simple CRUD, file upload, caching-heavy public APIs, and teams without schema governance.

---

## 8. gRPC vs REST vs GraphQL, OpenAPI, Auth

### 8.1 Decision table

| Dimension | REST/JSON | GraphQL | gRPC/Protobuf |
|---|---|---|---|
| Contract | OpenAPI (convention) | Schema (enforced) | .proto (enforced, codegen) |
| Payload | JSON, human-readable | JSON, client-shaped | Binary, compact, fast |
| Transport | HTTP/1.1+ | HTTP (usually POST) | HTTP/2, streaming built-in |
| Browser support | Native | Native | Needs grpc-web proxy |
| Caching | HTTP caching excellent | Weak (persisted queries help) | Poor |
| Streaming | SSE/WebSocket add-ons | Subscriptions | First-class client/server/bidi |
| Best for | Public APIs, CRUD, cacheable resources | Multi-client product graph, varied shapes | Internal service-to-service, low latency, streaming |
| Watch out | Over/under-fetching, versioning sprawl | N+1, query-cost DoS, caching | Debugging opacity, browser friction, schema evolution rules |

Typical senior architecture: REST (or GraphQL) at the edge for clients/partners, gRPC internally between services, events (Kafka) for async. Protocol per boundary, not one protocol as religion.

**Protobuf evolution rules**: never reuse field numbers; new fields optional with new numbers; reserve deleted numbers/names; enums add values carefully (unknown value handling). Deadlines/timeouts propagate in gRPC context — always set them; retries only on idempotent methods with backoff.

### 8.2 OpenAPI

Spec as contract: paths, operations, schemas, security schemes, examples. Uses: generated clients/servers, request validation middleware, contract tests, docs portal, mock servers, breaking-change diffing in CI (oasdiff). Design-first (spec reviewed before code) for public/partner APIs; code-first with generated spec kept honest by CI diff for internal. A spec that drifts from implementation is worse than none — generate or verify in pipeline.

### 8.3 Auth in APIs: OAuth2, OIDC, JWT

- **OAuth2** = authorization framework (delegated access). Grant types that matter: **Authorization Code + PKCE** (web/mobile user login — PKCE mandatory for public clients, recommended everywhere), **Client Credentials** (service-to-service, no user), **Refresh Token** (rotation + reuse detection). Implicit and password grants are deprecated — say so.
- **OIDC** = identity layer on OAuth2: ID token (JWT) proves who logged in; access token authorizes API calls. Confusing the two is a classic interview trap: never accept an ID token as API credential.
- **JWT**: header.payload.signature; claims `iss, aud, exp, iat, sub, scope/roles`. Verify signature (JWKS, key rotation via `kid`), issuer, audience, expiry — every time, with a library, algorithm allowlist (reject `alg:none`/confusion). Statelessness trade-off: cannot revoke instantly → short access-token lifetime (5–15 min) + refresh rotation; revocation lists/introspection when immediate kill matters. JWT is a format, not encryption — payload is base64, readable by anyone; no secrets/PII beyond need.
- **API keys**: identify client/app, not user; hash at rest, prefix for lookup, scoped, rotatable, rate-limited. **Sessions/cookies**: HttpOnly + Secure + SameSite cookies for browser apps still excellent; CSRF tokens where cookie auth + state-changing requests. **Authorization** after authentication: RBAC/ABAC checks per resource (ownership/tenant) on every request — IDOR (changing `/orders/123` to `/orders/124`) is the most common API vulnerability class; test for it explicitly.
- Transport: TLS everywhere, HSTS; secrets in vault/KMS, never in code/repos; mTLS for high-trust service meshes.

```mermaid
sequenceDiagram
    participant U as User/Browser
    participant App as Client App
    participant IdP as Authorization Server (OIDC)
    participant API as Resource API
    U->>App: Login
    App->>IdP: Authorization request + PKCE challenge
    IdP-->>U: Login + consent
    IdP-->>App: Authorization code
    App->>IdP: Code + PKCE verifier
    IdP-->>App: ID token + access token + refresh token
    App->>API: GET /orders (Authorization: Bearer access_token)
    API->>API: Verify JWT signature/iss/aud/exp, check scope + ownership
    API-->>App: 200 orders
```

---

## 9. LLD/OOP: SOLID with Code

LLD interview method (45 min): clarify scope + scale + extensibility axes (5) → identify entities/responsibilities (10) → class diagram + key interfaces (15) → code core flow (10) → concurrency/failure/evolution discussion (5). State assumptions; design for the *named* variation points, not infinite generality.

### S — Single Responsibility
A class has one reason to change. `OrderService` that validates, prices, persists, emails, and renders PDF changes for five reasons. Split: `PricingEngine`, `OrderRepository`, `NotificationService`. Test: describe the class without "and".

### O — Open/Closed
Open for extension, closed for modification: new behaviour via new classes implementing an interface, not editing a growing if-else chain.

```typescript
interface DiscountPolicy { apply(totalCents: number, ctx: CartContext): number; }
class PercentageDiscount implements DiscountPolicy { /* ... */ }
class BuyOneGetOne implements DiscountPolicy { /* ... */ }
// Adding a policy = new class + registration; checkout code untouched.
```

### L — Liskov Substitution
Subtypes must honour the base contract: no stronger preconditions, no weaker postconditions, no surprising exceptions. Classic violation: `Square extends Rectangle` with coupled width/height setters breaking rectangle invariants. If substitution surprises callers, prefer composition/interface segregation over inheritance.

### I — Interface Segregation
Many small client-specific interfaces over one fat interface forcing stub implementations. `Printer`, `Scanner`, `Fax` separately; a simple printer implements only `Printer`.

### D — Dependency Inversion
High-level policy depends on abstractions; details depend on abstractions; wiring (composition root / DI container) connects them. This is what made Section 2's fake repository possible.

```typescript
// Policy depends on port; adapters implement it (ports & adapters / hexagonal)
interface PaymentGateway { charge(req: ChargeRequest): Promise<ChargeResult>; }
class StripeGateway implements PaymentGateway { /* vendor SDK inside */ }
class FakeGateway implements PaymentGateway { /* tests */ }
class CheckoutService {
  constructor(private payments: PaymentGateway, private orders: OrderRepo) {}
}
```

**Composition over inheritance** as default; inheritance for true is-a with stable contracts. Encapsulation: invariants inside objects (`Money` value object that cannot be negative-amount-wrong-currency; `Order` state machine rejecting illegal transitions) — anemic models (public fields + service logic everywhere) scatter invariants. Value objects vs entities: identity vs equality (`Money`, `EmailAddress` vs `User`, `Order`).

---

## 10. Design Patterns That Actually Get Asked

| Pattern | Problem it solves | One-line shape | Trap / when not |
|---|---|---|---|
| **Factory (Method/Abstract)** | Creation logic varies / complex construction | `createNotifier(channel)` returns interface impl | Factory for one trivial constructor = ceremony |
| **Builder** | Many optional params, immutable result, validation at build | `new QueryBuilder().where(...).limit(10).build()` | Builder for 2-field objects; mutable builder reuse |
| **Singleton** | One shared instance (config, pool) | Private ctor + static access | Global state, test pollution, hidden coupling — prefer DI-managed single instance; know double-checked locking in Java |
| **Strategy** | Interchangeable algorithms | Interface + implementations injected | Strategy where a function parameter suffices (in TS/JS, a function *is* a strategy) |
| **Observer / Pub-Sub** | One-to-many change notification | Subject notifies subscribers | Memory leaks (unsubscribe!), ordering/reentrancy surprises; async event bus vs in-process observer |
| **Decorator** | Layer behaviour without subclass explosion | Wrapper implements same interface, delegates + adds | Deep decorator stacks hard to debug; order matters (auth vs logging vs retry) |
| **Adapter** | Incompatible interface integration | Translate vendor API to your port | Leaking vendor types through the adapter defeats it |
| **State** | Behaviour changes with lifecycle state | State objects replace if-else on status enum | State pattern for 2 trivial states; illegal-transition handling |
| **Command** | Encapsulate request: queue, undo, audit, retry | `execute()`/`undo()` objects | Command for simple direct calls |

```typescript
// Strategy + Factory together (notification channel)
interface Notifier { send(to: string, msg: string): Promise<void>; }
class EmailNotifier implements Notifier { async send(to: string, msg: string) { /* SMTP */ } }
class SmsNotifier implements Notifier { async send(to: string, msg: string) { /* provider */ } }
class WhatsAppNotifier implements Notifier { async send(to: string, msg: string) { /* provider */ } }

function notifierFor(channel: 'email' | 'sms' | 'whatsapp'): Notifier {
  switch (channel) {
    case 'email': return new EmailNotifier();
    case 'sms': return new SmsNotifier();
    case 'whatsapp': return new WhatsAppNotifier();
  }
}

// Decorator: retry + logging around any Notifier, interface unchanged
class RetryingNotifier implements Notifier {
  constructor(private inner: Notifier, private attempts = 3) {}
  async send(to: string, msg: string) {
    let lastErr: unknown;
    for (let i = 0; i < this.attempts; i++) {
      try { return await this.inner.send(to, msg); }
      catch (e) { lastErr = e; await sleep(2 ** i * 100); }  // backoff (+ jitter in prod)
    }
    throw lastErr;
  }
}
```

```java
// State pattern: order lifecycle without status if-else sprawl
interface OrderState {
    OrderState pay(Order order);
    OrderState ship(Order order);
    OrderState cancel(Order order);
}
class PendingState implements OrderState {
    public OrderState pay(Order o)    { return new PaidState(); }
    public OrderState ship(Order o)   { throw new IllegalStateException("pay first"); }
    public OrderState cancel(Order o) { return new CancelledState(); }
}
class PaidState implements OrderState {
    public OrderState pay(Order o)    { throw new IllegalStateException("already paid"); }
    public OrderState ship(Order o)   { return new ShippedState(); }
    public OrderState cancel(Order o) { /* refund flow */ return new CancelledState(); }
}
```

Singleton done right (Java): enum singleton or static holder idiom; in DI frameworks, a container-managed single instance with constructor injection everywhere else — testable, no static access. Observer in modern stacks often = event emitter / Kafka consumer; in-process observer must handle subscriber exceptions (one bad listener must not break others) and unsubscription. Command shines for undo (editor), job queues (serialisable commands), and audit trails. Adapter + anti-corruption layer is the enterprise-integration answer: your domain speaks your language; translation lives at the edge.

---

## 11. Six Worked LLD Case Studies

### 11.1 Parking Lot

**Clarify**: vehicle types (bike/car/truck), spot sizes, multiple floors, pricing (hourly, vehicle-based), entry/exit gates, payment methods, capacity display. **Entities**: `ParkingLot`, `Floor`, `ParkingSpot` (size, status), `Vehicle`, `Ticket` (entry time, spot), `PricingStrategy`, `PaymentService`, `SpotAllocationStrategy` (nearest, best-fit).

```mermaid
classDiagram
    class ParkingLot { +park(vehicle) Ticket +unpark(ticket) Receipt +availableCount(type) int }
    class Floor { +spots ParkingSpot[] }
    class ParkingSpot { +size SpotSize +status FREE|OCCUPIED +canFit(vehicle) bool }
    class Ticket { +id +spotId +entryTime }
    class PricingStrategy { <<interface>> +price(ticket, exitTime) Money }
    class HourlyPricing
    class AllocationStrategy { <<interface>> +findSpot(floors, vehicle) ParkingSpot }
    ParkingLot --> Floor
    Floor --> ParkingSpot
    ParkingLot --> PricingStrategy
    ParkingLot --> AllocationStrategy
    HourlyPricing ..|> PricingStrategy
```

**Core flow**: park → allocation strategy finds fitting free spot (best-fit: smallest sufficient size, preserving large spots) → mark occupied atomically → issue ticket. Unpark → pricing strategy computes fee from duration → payment → free spot. **Concurrency**: two gates allocating the same spot — synchronise allocation or CAS spot status (`FREE→OCCUPIED` atomic transition); in distributed version, DB conditional update. **Extensions**: EV charging spots (spot capability flags), reservations, monthly passes (pricing strategy variant), full-lot display via observer on occupancy change.

### 11.2 Elevator System

**Clarify**: floors, elevators count, capacity, request types (hall call with direction, cabin destination), scheduling goal (wait time vs energy), maintenance mode. **Entities**: `Elevator` (state: idle/moving/doors, current floor, direction, target queue), `Request`, `Scheduler/Dispatcher` (assigns hall calls), `Door`, `Display`.

```mermaid
classDiagram
    class ElevatorController { +requestPickup(floor, dir) +requestDrop(elevatorId, floor) }
    class Elevator { +currentFloor int +direction +state +targets SortedSet +step() }
    class Scheduler { <<interface>> +assign(request, elevators) Elevator }
    class NearestCarScheduler
    class ScanScheduler
    ElevatorController --> Elevator
    ElevatorController --> Scheduler
    NearestCarScheduler ..|> Scheduler
    ScanScheduler ..|> Scheduler
```

**Algorithms**: FCFS (simple, poor), **SCAN/LOOK** (sweep in direction serving requests, reverse at extremes — disk-scheduling heritage), nearest-car assignment with direction/capacity cost function. Elevator as **state machine**: IDLE → MOVING → DOORS_OPEN → IDLE; illegal transitions rejected. **Concurrency**: requests arrive async; controller serialises assignment decisions (single-threaded event loop / lock); each elevator processes its target queue independently. **Extensions**: destination dispatch (enter floor at hall, group passengers), priority/VIP, fire mode (all to ground, doors open), load sensor skipping full car.

### 11.3 Splitwise (Expense Sharing)

**Clarify**: groups, equal/exact/percentage/shares split, multi-currency, settle-up, simplify debts, notifications. **Entities**: `User`, `Group`, `Expense` (payer, amount, split strategy), `Split` (user, owed amount), `Balance` (pairwise or net per user), `Settlement`.

```mermaid
classDiagram
    class Expense { +payer User +amount Money +splits Split[] }
    class SplitStrategy { <<interface>> +split(amount, participants) Split[] }
    class EqualSplit
    class PercentageSplit
    class ExactSplit
    class BalanceSheet { +netBalance(user) Money +simplify() Settlement[] }
    Expense --> SplitStrategy
    EqualSplit ..|> SplitStrategy
    PercentageSplit ..|> SplitStrategy
    ExactSplit ..|> SplitStrategy
```

**Money correctness**: integer minor units; rounding remainder assigned deterministically (first participant absorbs leftover paise/cents) so splits sum exactly to total. **Balances**: maintain net balance per user per group (positive = owed to them); pairwise view derived. **Simplify debts**: greedy match max creditor with max debtor → at most n−1 settlements (not provably minimal in all cases — exact minimisation is NP-hard-ish subset matching; greedy is the product answer, say so). **Concurrency**: concurrent expenses in a group — append-only expense ledger, balances as derived projection (recomputable), optimistic version on group. **Extensions**: recurring expenses, receipt OCR, payment integration for settle-up (idempotency keys again).

### 11.4 Rate Limiter (LLD)

**Clarify**: per-user/IP/key limits, algorithm, distributed or single-node, burst allowance, response contract. **Entities**: `RateLimiter` interface `allow(key): Decision{allowed, remaining, retryAfter}`, algorithm implementations, `Clock` abstraction (testability), storage port (in-memory vs Redis).

```mermaid
classDiagram
    class RateLimiter { <<interface>> +allow(key) Decision }
    class TokenBucketLimiter { +capacity +refillRate }
    class SlidingWindowLimiter
    class FixedWindowLimiter
    class Clock { <<interface>> +now() Instant }
    TokenBucketLimiter ..|> RateLimiter
    SlidingWindowLimiter ..|> RateLimiter
    RateLimiter --> Clock
```

**Algorithms compared**: fixed window (boundary burst 2×), sliding window log (exact, memory heavy), sliding window counter (approximation, cheap), **token bucket** (burst + sustained, lazy refill by elapsed time — Section 6.6/Book 27 Lua). **Concurrency**: per-key atomicity — synchronized bucket / CAS loop in memory; Lua script in Redis for distributed. **Extensions**: tiered limits by plan, cost-weighted requests (search=5 tokens), headers + 429 contract, fail-open vs fail-closed when Redis down (availability vs abuse — product decision, stated).

### 11.5 Notification System

**Clarify**: channels (email/SMS/push/WhatsApp), templates, user preferences/opt-out, priority, scheduling, delivery tracking, scale. **Entities**: `NotificationRequest`, `Template` + renderer, `Channel` strategy per provider, `PreferenceService`, `Queue` with priority lanes, `DeliveryTracker` (status state machine: queued→sent→delivered/failed→retried→dead), `RetryPolicy`.

```mermaid
classDiagram
    class NotificationService { +notify(request) Receipt }
    class Channel { <<interface>> +send(message) Result }
    class EmailChannel
    class SmsChannel
    class PushChannel
    class TemplateEngine { +render(templateId, data, locale) Message }
    class PreferenceService { +allowedChannels(user, type) Channel[] }
    NotificationService --> Channel
    NotificationService --> TemplateEngine
    NotificationService --> PreferenceService
    EmailChannel ..|> Channel
    SmsChannel ..|> Channel
    PushChannel ..|> Channel
```

**Design points**: accept fast, deliver async via queue (API returns 202 + id); idempotency key per request (duplicate notify calls don't double-send); per-channel rate limits and provider failover (primary SMS provider down → secondary); retries with backoff + DLQ; preference/opt-out checked at send time, not only enqueue; template versioning + localisation; delivery webhooks from providers update status (signature-verified, Section 6.7); quiet hours scheduling. **Concurrency/scale**: stateless workers, partitioned by user to preserve per-user ordering where needed, backpressure when provider throttles.

### 11.6 Vending Machine

**Clarify**: products/slots, payment (coins/cashless), change-making, refunds, inventory refill, failure handling (item stuck). **Entities**: `VendingMachine` (state machine), `Inventory` (slot → product, qty), `PaymentProcessor`, `ChangeMaker`, states: `Idle`, `HasMoney`, `Dispensing`, `OutOfService`.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> HasMoney: insert money
    HasMoney --> HasMoney: insert more / select item (insufficient)
    HasMoney --> Dispensing: select item (sufficient + in stock)
    HasMoney --> Idle: cancel / refund
    Dispensing --> Idle: dispense ok + return change
    Dispensing --> OutOfService: dispense failure (refund, alert)
    OutOfService --> Idle: serviced
```

**State pattern** is the point of this classic: each state handles insert/select/cancel differently; illegal actions rejected by state, not by flag checks scattered in code. **Change-making**: greedy works for canonical coin systems; bounded inventory of coins makes it a bounded knap/DP — mention both. **Concurrency**: single machine = single-threaded physical interaction; fleet management (telemetry, refill routing) is the distributed extension. **Failure**: payment taken, dispense failed → automatic refund + out-of-service + alert; never keep money silently (the invariant interviewers probe).

---

## 12. Concurrency in LLD

- **Immutability first**: immutable value objects (Money, config snapshots) need no locks. Share freely.
- **Atomic primitives**: `AtomicInteger`/CAS loops for counters; synchronized blocks/mutexes for multi-field invariants; lock striping (per-key locks) to avoid global bottleneck; read-write locks only when reads dominate and measurement agrees.
- **Thread-safe collections**: ConcurrentHashMap (Java), concurrent queues; know that compound check-then-act on a thread-safe map is still racy — use `computeIfAbsent`/`putIfAbsent` atomic operations.
- **Producer–consumer**: bounded blocking queue = backpressure; unbounded queues convert overload into OOM. Thread pools sized by workload (CPU-bound ≈ cores; IO-bound larger, or async/virtual threads — Java 21 virtual threads change the calculus for blocking IO).
- **Deadlock in code**: consistent lock ordering, tryLock with timeout, avoid calling external code while holding locks (alien method problem — observer callbacks under lock).
- **Single-threaded event loop** (Node): no data races on JS objects, but async interleaving at every `await` recreates check-then-act races — atomicity must be designed (DB conditional update, Redis Lua, in-process mutex per key).
- **Idempotency + retries**: any retried operation (network, queue redelivery) must be idempotent or deduped; exactly-once effect = at-least-once + dedup (Book 27).
- **Visibility**: Java `volatile`/happens-before, final-field safe publication; double-checked locking needs volatile. In interviews, naming the memory-model concern beats hand-waving "synchronized everything."

---

## 13. 36+ Tiered Q&A

### Tier 1 — Fundamentals

**Q1. Unit vs integration vs e2e?** Scope/speed/proof table (Section 1.1). Unit: isolated logic, ms. Integration: cooperating components/seams. E2E: real browser + stack, critical journeys only.

**Q2. Mock vs stub vs fake?** Stub supplies canned inputs; mock verifies interactions; fake is a working lightweight implementation (in-memory repo). Prefer state over interaction verification.

**Q3. GET vs POST vs PUT vs PATCH vs DELETE?** Safety/idempotency semantics (Section 6.1); PUT full replace idempotent, PATCH partial, POST creation/actions non-idempotent without keys.

**Q4. 401 vs 403?** 401 unauthenticated (who are you), 403 authenticated but not allowed (I know you; no). 404 sometimes masks existence.

**Q5. What is SOLID in one line each?** SRP one reason to change; OCP extend without modifying; LSP subtypes honour contracts; ISP small interfaces; DIP depend on abstractions.

**Q6. Inheritance vs composition?** Composition default (has-a, flexible, testable); inheritance for stable true is-a; deep hierarchies are fragility.

**Q7. What is an idempotency key?** Client UUID per logical operation; server dedupes replays returning stored response (Section 6.4).

**Q8. REST vs GraphQL in one sentence?** REST: server-defined resources, HTTP caching; GraphQL: client-shaped queries over typed graph, N+1/caching costs managed deliberately.

**Q9. JWT structure and verification?** Header.payload.signature; verify signature via JWKS, iss/aud/exp, algorithm allowlist; payload readable, not secret.

**Q10. Singleton — when and what's wrong with it?** One shared instance; risks global state/test coupling; prefer DI-managed single instance.

**Q11. Test pyramid shape?** Many fast unit/integration, few e2e; inverted cone = slow flaky suite. Trophy: integration-heavy for UI, static layer at base.

**Q12. What makes a good unit test?** Fast, deterministic, isolated, behaviour-asserting, named by scenario, fails for one clear reason.

### Tier 2 — Senior

**Q13. How do you test a component that fetches data?** RTL + MSW at network boundary; query by role/label; userEvent; findBy for async; assert accessible outcomes including error/loading states.

**Q14. Flaky test in CI — your process?** Quarantine from gate immediately, capture artefacts, classify cause (timing/state/external/time), fix root or delete, track flake rate; retries only as diagnostics.

**Q15. Coverage target?** Gap-finder not goal; branch coverage on core logic, mutation testing for assertion strength, ratchet over mandate (Section 5.2).

**Q16. Pagination design for a feed API?** Cursor/keyset with opaque cursor, capped limit, hasMore/nextCursor envelope; offset only for small/admin sets.

**Q17. API versioning strategy?** Additive evolution first; URI version when breaking; deprecation headers + metrics + sunset process; tolerant readers.

**Q18. Webhook reliability design?** HMAC signature + timestamp, at-least-once + consumer dedupe by event id, backoff+jitter retries, DLQ/dashboard, ordering via version/created (Section 6.7).

**Q19. GraphQL N+1 fix?** DataLoader batching per request, IN query, aligned results, per-request cache only (Section 7.2).

**Q20. Rate limiting algorithm choice?** Token bucket for burst+sustained; sliding counter cheap approximation; Redis Lua for distributed atomicity; 429 + Retry-After/headers; fail-open vs closed decision.

**Q21. OAuth2 flow for mobile app?** Authorization Code + PKCE via system browser; refresh rotation; never password/implicit; tokens in secure storage.

**Q22. Strategy vs if-else vs State?** Strategy: client chooses algorithm. State: object transitions behaviour itself by lifecycle. If-else fine for 2 stable branches — pattern when variation is real.

**Q23. Contract testing — why and how?** Independent deploys break silently; consumer-driven pacts verified in provider CI; schema diffing for OpenAPI/GraphQL.

**Q24. Testing time-dependent code?** Inject clock; fake timers in unit tests; never sleep in tests; test boundary instants (expiry exactly at TTL, DST transitions).

**Q25. Error response design?** RFC 7807 problem+json, machine code + human detail + field errors + traceId, one shape everywhere, no internal leakage.

**Q26. Decorator vs inheritance for cross-cutting behaviour?** Decorator composes retry/logging/auth around interface at runtime in chosen order; inheritance explodes subclasses per combination.

### Tier 3 — Staff/Principal

**Q27. Test strategy for a 50-engineer org with slow CI?** Layer budgets, parallelisation/sharding, test-impact analysis, hermetic infra (Testcontainers/MSW), flake metrics + quarantine SLA, preview environments, quality gates by risk tier, delete low-value tests. Measure: PR cycle time, escape rate, flake rate.

**Q28. Public API evolution with 10k integrators?** Additive-only contract, versioning + sunset policy, usage telemetry per client, sandbox + docs + SDKs, breaking-change detection in CI, idempotency/rate-limit/error contracts as product surface.

**Q29. GraphQL federation — when worth it?** Multiple teams owning graph domains at scale; costs gateway/query-planning/governance; modular monolith schema until boundaries demand it; persisted queries + cost limits for public exposure.

**Q30. LLD extensibility vs over-engineering?** Design for named variation axes from requirements; interfaces at true seams (payment, notification, pricing); YAGNI elsewhere; reversibility priced. Abstraction with one implementation and no variation is cost without benefit — until the second implementation arrives, then refactor with tests.

**Q31. Concurrency design for shared in-memory state?** Immutability, atomics/CAS, lock striping, concurrent collections with atomic compound ops, bounded queues/backpressure, lock ordering, no alien calls under lock (Section 12).

**Q32. Release confidence without long QA cycles?** Trunk-based + feature flags, automated gates, canary/blue-green with automated rollback on SLO burn, contract tests, observability as test oracle in production (synthetic checks), blameless escape analysis feeding suite design.

**Q33. API abuse / scraping defence in depth?** Auth + per-key quotas + rate limits + cost-weighted endpoints + pagination caps + anomaly detection + WAF/bot controls + legal/ToS layer; fail modes chosen per endpoint criticality.

**Q34. Designing an SDK/client library?** Typed, retries with backoff+jitter only on idempotent ops, timeouts mandatory, idempotency-key generation, pagination iterators, error types mapping problem+json, versioning/semver discipline, no leaking transport internals.

**Q35. When do you delete tests?** Flaky + low value, testing implementation after refactor, duplicated coverage at higher layer, snapshot nobody reads. Suite is a product: prune to keep signal high and runtime low.

**Q36. Auth architecture across web/mobile/services?** OIDC login (code+PKCE), short access JWT + rotating refresh, client-credentials/mTLS service-to-service, API keys for partners, per-resource authorization (anti-IDOR) + tenant isolation, revocation strategy stated.

**Q37. LLD for a system that must evolve for 5 years?** Stable domain core, ports/adapters at volatile edges, value objects for invariants, state machines for lifecycles, events for integration, migration paths for stored data, documentation of decisions (ADRs).

**Q38. Estimating test effort for a feature?** Risk-based: criticality × complexity × change frequency; logic-dense → unit tables; journey-critical → e2e; integration seams → contract/integration; state assumptions and what you deliberately won't test.

---

## 14. 10 Verbatim 60-Second vs 3-Minute Scripts

### Script 1 — "Your testing strategy"
**60s**: "I shape the suite as a pyramid or trophy: static types and lint at the base, many fast unit tests for pure logic, integration tests through realistic seams — rendered components with MSW, APIs against real databases via Testcontainers — contract tests where services deploy independently, and a few e2e tests for critical journeys only. Tests assert behaviour, run deterministically, and gate merges; flaky tests are quarantined immediately because an ignored red build deletes the suite's value."
**3m**: Add layer proof table, coverage-as-gap-finder, mutation testing, CI pipeline shape, flake metrics.

### Script 2 — "Mocking philosophy"
**60s**: "I stub inputs and fake boundaries; I mock-verify interactions only where the call is the outcome — a charge, an email, an event. Over-mocking tests the mock setup and breaks on refactor while production wiring rots. Dependencies are injected behind interfaces I own, so fakes are real lightweight implementations, not framework magic."
**3m**: Doubles taxonomy, don't-mock-what-you-don't-own, MSW/Testcontainers as boundary fakes.

### Script 3 — "Design a REST API"
**60s**: "Resources as plural nouns, correct verbs and status codes, cursor pagination with capped limits, additive evolution before versioning, idempotency keys on creation, RFC 7807 errors with machine codes and trace ids, token-bucket rate limits with 429 and Retry-After, and per-resource authorization on every request. The contract lives in OpenAPI, verified in CI so spec and implementation cannot drift."
**3m**: Richardson levels, deprecation process, filtering allowlists, webhook design.

### Script 4 — "GraphQL — when and how"
**60s**: "GraphQL earns its place when many clients need varied shapes over one typed graph. I design schema-first: conservative non-null, connections for lists, mutation inputs and payloads with user errors as data, additive evolution with deprecation. N+1 is solved with per-request DataLoader batching; public exposure gets persisted queries, depth and cost limits. For simple CRUD or cache-heavy public APIs, REST is often the better tool."
**3m**: Federation trade-offs, client normalised cache, schema governance.

### Script 5 — "Auth design"
**60s**: "OIDC for identity, OAuth2 for authorization: Authorization Code with PKCE for user clients, client credentials or mTLS service-to-service, API keys for partners. Access tokens are short-lived JWTs verified for signature, issuer, audience and expiry; refresh tokens rotate with reuse detection. Authentication is only half — every request checks per-resource authorization and tenant ownership, because IDOR is the common API breach."
**3m**: Revocation trade-offs, cookie sessions/CSRF, ID token vs access token trap.

### Script 6 — "SOLID in practice"
**60s**: "Single responsibility keeps change localised; open-closed means new behaviour arrives as new classes behind interfaces; Liskov keeps substitution unsurprising; interface segregation keeps contracts small; dependency inversion puts policy on abstractions so adapters — Stripe, Postgres, fakes in tests — plug in at the edges. Together they are why the code is testable and why features don't require editing five files."
**3m**: Worked discount-policy and payment-port examples, composition over inheritance.

### Script 7 — "LLD approach"
**60s**: "I clarify scope and the axes of variation first, then entities and responsibilities, then interfaces at the true seams — pricing, allocation, notification channels — with state machines for lifecycles and value objects for invariants like Money. I code the core flow, then discuss concurrency, failure modes, and what I deliberately did not abstract. Extensibility is designed for named variation, not imagined generality."
**3m**: Walk parking-lot or notification design as the example.

### Script 8 — "Flaky tests"
**60s**: "Flakiness usually means timing races, shared state, real external services, or clock dependence. I quarantine the test from the gate immediately, capture traces, fix the root — auto-waiting assertions, injected clocks, unique data, hermetic fakes — or delete it if its value is low. Retries are diagnostics, never the fix, and flake rate is tracked as a team metric."
**3m**: Cause taxonomy, e2e discipline, suite-as-product pruning.

### Script 9 — "Webhooks"
**60s**: "Webhooks are at-least-once, unordered, and signed. I HMAC-sign timestamp plus raw body, retry with exponential backoff and jitter into a dead-letter store, and consumers dedupe by event id and tolerate reordering via resource versions. Senders isolate slow consumers; receivers ack fast and process async. Delivery logs and replay tooling are part of the product, not an afterthought."
**3m**: Thin vs fat payloads, secret rotation, endpoint health/disable policy.

### Script 10 — "gRPC vs REST vs GraphQL"
**60s**: "Protocol per boundary. REST at the public edge: cacheable, universal, OpenAPI contract. GraphQL where many clients shape varied data over one graph. gRPC internally: binary protobuf, HTTP/2 streaming, codegen contracts, deadlines propagated. Events over Kafka for async. Choosing one protocol everywhere is simpler to say and usually wrong somewhere that matters."
**3m**: Decision table, protobuf evolution rules, grpc-web browser friction.

---

## 15. Trap Chains, Common Mistakes, Timed Drills, Checklist, Flashcards, Rubric

### 15.1 Follow-up trap chains

**Chain 1 — Coverage**: "100% coverage required?" → execution ≠ verification → assertion-free tests game it → mutation testing/branch on core logic → ratchet + escape-rate metrics.
**Chain 2 — E2E**: "Test everything e2e, it's most realistic" → slow/flaky/ice-cream cone → logic permutations down-stack → few critical journeys, seeded via API → flake quarantine policy.
**Chain 3 — JWT**: "JWT means stateless, no DB checks" → revocation problem → short expiry + refresh rotation → per-resource authorization still needs data → ID token ≠ access token.
**Chain 4 — Singleton**: "Make it a singleton" → global state, test pollution, hidden coupling → DI-managed single instance → if truly singleton, enum/holder idiom + thread-safety.
**Chain 5 — GraphQL**: "GraphQL replaces REST" → caching, uploads, simple CRUD, query-cost DoS → persisted queries/cost limits → protocol per boundary.
**Chain 6 — Pattern**: "Use Strategy everywhere" → function parameter suffices in TS → pattern when variation/state/lifecycle real → YAGNI + refactor on second implementation.

### 15.2 Common mistakes

1. Tests asserting implementation/call sequences of internals; snapshot dumps nobody reads.
2. Fixed sleeps in e2e; CSS/nth-child locators; shared mutable test data; order-dependent suites.
3. Mocking everything, including code you own and pure functions.
4. 200 with `{success:false}`; error strings clients must parse; stack traces to clients.
5. Offset pagination on feeds; uncapped limit; raw sort strings from clients.
6. POST retries without idempotency keys (duplicate orders/charges).
7. Webhooks unsigned, no dedupe id, infinite immediate retries, ordering assumed.
8. GraphQL non-null everywhere (one field error blanks screen); DataLoader shared across requests/users.
9. Accepting ID tokens as API credentials; JWT verification skipped/hand-rolled; secrets in JWT payload.
10. Authorization checked at login only, not per resource (IDOR).
11. God class / anemic model; inheritance for code reuse; pattern-per-class ceremony.
12. Singleton as global variable drawer; static state leaking between tests.
13. Check-then-act races across `await` points; unbounded queues; locks held during external calls.
14. Versioning by breaking v1 quietly; removing fields without deprecation telemetry.
15. Coverage gate theatre while flaky suite trains team to ignore red.

### 15.3 Timed drills (with solution sketches)

**Drill 1 (15 min) — Test a coupon engine**: table-driven unit tests (expired, min-basket, stacking, rounding, per-user limit) + one integration test through checkout API + state what you won't e2e. *Sketch*: pure `CouponEngine` injected clock; cases as data table; integration asserts order total + error code.
**Drill 2 (20 min) — Design orders API**: endpoints, cursor pagination, idempotent create, RFC 7807 errors, auth scopes, rate limits, webhook events. *Sketch*: Section 6 applied; list contract decisions explicitly.
**Drill 3 (20 min) — LLD: library management**: books/copies/members/loans, reservation queue, fine calculation strategy, state machine for copy (available/reserved/loaned/lost). *Sketch*: entities + interfaces + concurrency on reserving last copy (atomic transition).
**Drill 4 (15 min) — Fix the flaky test**: given sleep-based Playwright test with shared user, rewrite with role locators, auto-wait assertions, API-seeded unique user. *Sketch*: Section 4.3 discipline.
**Drill 5 (20 min) — LLD: chess/tic-tac-toe core**: board, move validation, win detection, player strategy (human/AI), undo via Command/memento. *Sketch*: immutable board states or command stack; rules engine separate from UI.
**Drill 6 (15 min) — GraphQL schema for blog**: types, connections, mutation payloads, DataLoader plan, persisted-query/cost-limit stance. *Sketch*: Section 7 rules applied.

### 15.4 Pre-interview checklist

- [ ] Can draw pyramid/trophy and state what each layer proves
- [ ] Can write RTL test with MSW + userEvent from memory
- [ ] Can classify test doubles and defend mocking boundaries
- [ ] Can design REST resource with pagination/idempotency/errors/rate limits
- [ ] Can explain webhook signing/retries/dedupe/ordering
- [ ] Can design GraphQL schema + DataLoader + persisted queries
- [ ] Can walk OAuth2 code+PKCE and JWT verification checks
- [ ] Can apply SOLID with a code example each
- [ ] Can name 9 patterns: problem, shape, trap
- [ ] Can whiteboard 2 LLD cases with class diagram + concurrency
- [ ] Have honest examples from your own work; scenarios labelled

### 15.5 20 night-before flashcards

1. **Trophy**: static base, integration-heavy, few e2e.
2. **Behaviour not implementation**: assert outcomes users/callers observe.
3. **Stub vs mock vs fake**: canned input / interaction verify / working lightweight impl.
4. **RTL priority**: role > label > placeholder > text > testid.
5. **MSW**: mock at network boundary; app code runs real.
6. **Flaky fix**: quarantine → root-cause → deterministic design; retries are diagnostics.
7. **Coverage**: gap-finder; mutation testing measures assertion strength.
8. **Cursor pagination**: opaque keyset cursor; stable, no deep-scan.
9. **Idempotency-Key**: dedupe replays, stored response, fingerprint check.
10. **RFC 7807**: problem+json — type/title/status/detail/instance + traceId.
11. **Token bucket**: burst + sustained; 429 + Retry-After.
12. **Webhook**: HMAC sign, at-least-once, dedupe by id, backoff+jitter, DLQ.
13. **DataLoader**: batch per tick, IN query, aligned results, per-request only.
14. **Persisted queries**: hash allowlist; security + cacheability.
15. **PKCE**: code flow protection for public clients; implicit/password deprecated.
16. **ID token ≠ access token**: identity vs authorization.
17. **SOLID**: SRP/OCP/LSP/ISP/DIP — one line each, code example ready.
18. **State vs Strategy**: lifecycle self-transition vs client-chosen algorithm.
19. **Decorator**: wrap interface, layer behaviour, order matters.
20. **LLD method**: clarify variation axes → entities → seams → core flow → concurrency/failure.

### 15.6 Leveling rubric

| Signal | Mid | Senior | Staff/Principal |
|---|---|---|---|
| Testing | Unit tests exist | Suite shape, doubles discipline, flake engineering | Org quality strategy, gates, metrics, pruning |
| API | Working CRUD | Pagination/idempotency/errors/auth correct | API as product: evolution, abuse, governance |
| GraphQL/gRPC | Consumes APIs | Schema + N+1 + protocol choice defended | Federation boundaries, cost/security controls |
| LLD | Happy-path classes | SOLID + patterns with trade-offs, state machines | Concurrency/failure/evolution, anti-over-engineering |
| Judgement | Follows brief | States trade-offs | Prices reversibility, cost, team fit |

**Final line to carry into the room**: *"I test behaviour at the cheapest layer that can prove it, design APIs as contracts that evolve without breaking strangers, and build LLD around invariants and named variation points — simple where possible, extensible where it counts."*

---

## Appendix A: Production Blueprints

### A.1 Testing blueprint for a typical product team

A pragmatic starting allocation for a web product (adjust by risk, not by quota): static checks on every commit; unit + component suite running in under five minutes on every pull request with parallel workers and dependency caching; integration suite against Testcontainers databases on every merge to main; contract verification in both consumer and provider pipelines; e2e smoke (login, core creation flow, payment in test mode) against an ephemeral preview deployment per pull request; full e2e and load suites nightly and before major releases. Test data is created through factories with unique identifiers per test, never through shared seeded accounts that parallel runs fight over. Environments mirror production configuration shape (same database engine and major version, same auth provider in test mode) because "works in staging" failures usually trace to environment drift, not code. Quality metrics reviewed weekly: flake rate, suite duration, defect escapes by layer (which layer should have caught it), and time from red build to green. The goal is a pipeline engineers trust enough that a red build stops the line without debate.

### A.2 API security checklist (OWASP API Security Top 10, applied)

Broken object-level authorization (IDOR) — check ownership/tenant on every object access, test with a second user's token. Broken authentication — standard flows (OIDC/PKCE), credential stuffing defences (rate limit + breach-password checks), token expiry and rotation. Broken object property-level authorization — allowlist writable fields (mass assignment: `isAdmin` in a profile update payload must be ignored/rejected), and filter sensitive fields from responses per role. Unrestricted resource consumption — pagination caps, payload limits, timeouts, cost-weighted rate limits, query depth/cost limits for GraphQL. Broken function-level authorization — admin endpoints check role server-side, never rely on hidden UI. Unrestricted access to sensitive business flows — coupon redemption, password reset, and OTP endpoints get stricter limits and anomaly alerts. SSRF — server-side URL fetching (webhook targets, image import) validates destinations against allowlists and blocks private IP ranges. Security misconfiguration — CORS allowlist (never reflect arbitrary origins with credentials), security headers, verbose errors off in production. Improper inventory management — old API versions and forgotten staging endpoints are attack surface; inventory and sunset them. Unsafe consumption of third-party APIs — validate and timeout upstream responses; a compromised partner payload must not become your injection.

### A.3 Observer and Command in code (the two patterns candidates fumble)

```typescript
// Observer with safe unsubscribe and error isolation
type Listener<T> = (event: T) => void;
class EventBus<T> {
  private listeners = new Set<Listener<T>>();
  subscribe(fn: Listener<T>): () => void {
    this.listeners.add(fn);
    return () => this.listeners.delete(fn);   // caller owns unsubscription
  }
  publish(event: T): void {
    for (const fn of [...this.listeners]) {    // snapshot: listeners may unsubscribe mid-publish
      try { fn(event); } catch (e) { reportError(e); }  // one bad listener must not break others
    }
  }
}

// Command with undo: editor operations
interface Command { execute(): void; undo(): void; }
class InsertText implements Command {
  constructor(private doc: Document, private pos: number, private text: string) {}
  execute() { this.doc.insert(this.pos, this.text); }
  undo()    { this.doc.delete(this.pos, this.text.length); }
}
class CommandStack {
  private done: Command[] = []; private undone: Command[] = [];
  run(cmd: Command) { cmd.execute(); this.done.push(cmd); this.undone = []; }
  undo() { const c = this.done.pop(); if (c) { c.undo(); this.undone.push(c); } }
  redo() { const c = this.undone.pop(); if (c) { c.execute(); this.done.push(c); } }
}
```

Interview points: observer leaks come from forgotten unsubscription (frameworks solve with lifecycle binding — React effects returning cleanup, RxJS subscriptions); command objects are serialisable in job-queue form, which connects LLD to distributed systems (a queued command is a message with a handler); macro commands compose small commands into atomic user actions for undo granularity.

### A.4 Choosing test seams in legacy code

Legacy code without tests or seams is the realistic senior scenario. Approach: characterisation tests first — pin current behaviour (including bugs, marked as such) around the area you must change, at the highest practical seam (HTTP API, public module boundary). Introduce seams minimally: extract a pure function from the tangle, inject the clock/database as parameters with production defaults, wrap the third-party call behind your interface. Refactor in small steps with the characterisation suite green, then replace characterisation tests with behaviour tests as understanding improves. Strangler approach for modules: new implementation behind the same interface, shadow/compare in production where safe, cut over behind a flag. The anti-pattern is the big-bang rewrite justified by "untestable code" — it discards encoded business rules nobody documented.
