# Website Development & Web Architecture Interview Notes (Basic → Staff/Architect)

**Target Roles:** Frontend Engineer, Full-Stack Engineer, Web Performance Engineer, Staff/Solutions Architect  
**Difficulty Progression:** `Basic → Intermediate → Advanced → Staff/Architect`  
**Scope:** DNS/TCP/TLS, HTTP/1.1 → HTTP/2 → HTTP/3 (QUIC), Critical Rendering Path, Core Web Vitals (LCP/INP/CLS), Caching & CDNs, Web Security (CORS/CSRF/XSS/CSP/Clickjacking/Cookies), Storage, REST vs GraphQL vs tRPC, PWA/Service Workers, Testing & CI/CD

---

## Table of Contents

1. [Section 1: Fundamentals (Basic)](#section-1-fundamentals-basic)
2. [Section 2: Core Mechanics & Intermediate Concepts](#section-2-core-mechanics--intermediate-concepts)
3. [Section 3: Advanced & Production Patterns](#section-3-advanced--production-patterns)
4. [Section 4: Architecture Diagram](#section-4-architecture-diagram)
5. [Section 5: Top 24 Interview Questions & Deep Answers](#section-5-top-24-interview-questions--deep-answers)
6. [Section 6: Common Pitfalls & Anti-Patterns](#section-6-common-pitfalls--anti-patterns)
7. [Section 7: 2-Minute Quick Revision Cheat Sheet](#section-7-2-minute-quick-revision-cheat-sheet)

---

## Section 1: Fundamentals (Basic)

### 1.1 "What Happens When You Type a URL Into the Browser?"
1. **URL parsing & HSTS check:** Browser checks HSTS preload/cache to upgrade `http://` → `https://` automatically.
2. **DNS resolution:** Browser cache → OS cache → Router → ISP Recursive Resolver → Root (`.`) → TLD (`.com`) → Authoritative Nameserver → returns IP address.
3. **TCP handshake (HTTP/1.1 & 2):** 3-way handshake (`SYN` → `SYN-ACK` → `ACK`). *(HTTP/3 uses QUIC over UDP, combining transport + TLS in 1-RTT or 0-RTT!)*
4. **TLS 1.3 handshake:** ClientHello + key share → ServerHello + certificate + finished → verifies CA chain & establishes symmetric session key (1-RTT).
5. **HTTP request:** Browser sends `GET /path HTTP/2` with headers, cookies, `Accept-Encoding: br, gzip`.
6. **Server processing & response:** CDN/edge or origin processes request, returns status code (e.g., `200 OK`), response headers (`Cache-Control`, `Content-Type`, `CSP`), and body bytes.
7. **Browser rendering (Critical Rendering Path):** Parse HTML → DOM, parse CSS → CSSOM, execute JS → Render Tree → Layout → Paint → Composite → pixels on screen.

### 1.2 Essential HTTP Methods, Status Codes & Idempotency
| Method | Safe? | Idempotent? | Typical Use |
| :--- | :--- | :--- | :--- |
| `GET` | Yes | Yes | Read resource |
| `HEAD` | Yes | Yes | Read headers only |
| `POST` | No | **No** | Create resource / trigger action |
| `PUT` | No | Yes | Replace entire resource |
| `PATCH` | No | Often (not guaranteed) | Partial update |
| `DELETE` | No | Yes | Delete resource |
| `OPTIONS` | Yes | Yes | CORS preflight / allowed methods |

**High-Yield Status Codes:**
- **2xx:** `200 OK`, `201 Created`, `204 No Content`
- **3xx:** `301 Moved Permanently` (cached aggressively, SEO passes), `302 Found` (temp), `304 Not Modified` (conditional cache hit), `307`/`308` (preserve HTTP method!)
- **4xx:** `400 Bad Request`, `401 Unauthorized` *(actually unauthenticated!)*, `403 Forbidden` *(authenticated, lacking permission)*, `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity`, `429 Too Many Requests`
- **5xx:** `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`

### 1.3 Browser Storage Compared
| Mechanism | Capacity | Sent on Every HTTP Request? | Lifetime | Accessible by JS? | Primary Use |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cookies** | ~4 KB | **Yes** (matching domain/path) | Session or `Max-Age`/`Expires` | No if `HttpOnly` | Auth sessions, CSRF tokens, server prefs |
| **`localStorage`** | ~5–10 MB | No | Persistent until cleared | Yes (sync, XSS-exposed!) | Theme, non-sensitive UI prefs |
| **`sessionStorage`** | ~5–10 MB | No | Per-tab session | Yes (sync) | Multi-step wizard draft state |
| **IndexedDB** | Hundreds of MB+ | No | Persistent | Yes (async, works in Workers) | Offline-first PWAs, large cached datasets |
| **Cache API** | Large (quota-based) | No | Controlled by Service Worker | Yes (async) | Request/Response objects for offline/PWA |

> **Security rule:** Never store JWT access/refresh tokens in `localStorage` where any XSS script can read them. Use `HttpOnly; Secure; SameSite=Lax` cookies.

### 1.4 The Critical Rendering Path (CRP)
Browsers convert bytes into pixels through 6 stages:
`Bytes → Characters → Tokens → Nodes → DOM / CSSOM → Render Tree → Layout → Paint → Composite`
- **CSS is render-blocking** (browser waits for CSSOM before painting to avoid FOUC).
- **Classic `<script>` is parser-blocking** (stops DOM construction until JS executes; CSSOM also blocks JS execution because JS might query computed styles!).
- Fix: inline critical CSS, split bundles, use `defer`/`async`, keep above-the-fold HTML lean.

---

## Section 2: Core Mechanics & Intermediate Concepts

### 2.1 HTTP/1.1 vs HTTP/2 vs HTTP/3
| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 (QUIC) |
| :--- | :--- | :--- | :--- |
| Transport | TCP | TCP | **UDP (QUIC)** |
| Multiplexing | No (6 parallel TCP conns/origin) | Yes (single TCP conn, streams) | Yes (independent streams) |
| Head-of-Line (HoL) Blocking | HTTP + TCP HoL | HTTP fixed, **TCP HoL remains** | **Eliminated** (lost packet stalls only 1 stream) |
| Header Compression | None | HPACK | QPACK |
| Connection Setup | TCP + TLS (2–3 RTT) | TCP + TLS (2–3 RTT) | **0–1 RTT** (survives Wi-Fi→5G migration!) |

> HTTP/1.1 hacks like **domain sharding** and **image spriting** are *anti-patterns* in HTTP/2 and HTTP/3 because they break single-connection multiplexing and header compression.

### 2.2 HTTP Caching Headers & CDNs
```http
# Immutable hashed static asset (JS/CSS/image with content hash)
Cache-Control: public, max-age=31536000, immutable

# HTML document (always revalidate so users get new hashed bundles immediately!)
Cache-Control: public, max-age=0, must-revalidate
ETag: "abc123"

# CDN caches for 60s, serves stale up to 1 day while refreshing in background
Cache-Control: public, s-maxage=60, stale-while-revalidate=86400

# Personalized / sensitive response (never cache on shared CDN)
Cache-Control: private, no-store
```
- **Conditional requests:** `If-None-Match` (matches `ETag`) / `If-Modified-Since` (matches `Last-Modified`) return `304 Not Modified` with empty body.
- **`s-maxage`** overrides `max-age` specifically for shared caches (CDNs/proxies).

### 2.3 Core Web Vitals (Google Ranking & UX Metrics)
| Metric | Measures | Good | Poor | Primary Fixes |
| :--- | :--- | :--- | :--- | :--- |
| **LCP** (Largest Contentful Paint) | Loading speed of largest visible image/text | ≤ **2.5s** | > 4.0s | Fast TTFB (CDN/SSR), `fetchpriority="high"` on hero, remove render-blocking CSS/JS, AVIF/WebP |
| **INP** (Interaction to Next Paint) | Responsiveness (replaced FID in 2024) | ≤ **200ms** | > 500ms | Break up long JS tasks (>50ms), `startTransition`, defer non-critical work, reduce DOM size |
| **CLS** (Cumulative Layout Shift) | Visual stability (unexpected shifts) | ≤ **0.1** | > 0.25 | Explicit `width`/`height` on media, reserve ad/skeleton heights, font metrics matching, `transform` animations |

Supporting metrics: **TTFB** (Time to First Byte ≤ 800ms), **FCP** (First Contentful Paint ≤ 1.8s), **TBT** (Total Blocking Time, lab proxy for INP).

### 2.4 Same-Origin Policy (SOP) & CORS
**Origin** = `scheme` + `hostname` + `port` (e.g., `https://app.example.com:443`).
- SOP blocks JS on Origin A from *reading* responses from Origin B (note: browsers still allow embedding images/scripts and sending simple forms!).
- **CORS** relaxes SOP using HTTP headers sent by the **server**:
  - `Access-Control-Allow-Origin: https://app.example.com` (never `*` when `Access-Control-Allow-Credentials: true`!)
  - **Preflight (`OPTIONS`):** Triggered automatically for non-simple requests (e.g., `PUT`/`DELETE`, `Content-Type: application/json`, custom headers like `Authorization`). Server replies with `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, and `Access-Control-Max-Age` (caches preflight!).

### 2.5 REST vs GraphQL vs tRPC vs WebSockets vs SSE
| Protocol / API | Direction | Strength | Weakness | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **REST** | Request/Response | Native HTTP caching, universal, simple | Over/under-fetching across nested data | Public APIs, CRUD, CDN-cached resources |
| **GraphQL** | Request/Response | Client picks exact fields, unified graph | Complex caching, N+1 DB risk, DoS query depth | Diverse clients (mobile/web) with rich graphs |
| **tRPC** | Request/Response | End-to-end TS safety, zero schema codegen | Coupled TS monorepo only | Full-stack TypeScript apps (Next.js/Node) |
| **SSE (`EventSource`)** | Server → Client | Auto-reconnect, simple HTTP/2 streaming | Text/one-way only | AI token streaming, live feeds, notifications |
| **WebSockets** | Full-duplex 2-way | Low-latency bidirectional binary/text | Stateful scaling (Redis pub/sub), LB stickiness | Chat, collaborative editors, multiplayer |

---

## Section 3: Advanced & Production Patterns

### 3.1 Web Security Checklist (OWASP Top Web Vectors)
| Threat | How It Works | Primary Defense |
| :--- | :--- | :--- |
| **XSS** (Cross-Site Scripting) | Attacker injects executable JS into victim's DOM | Output encoding (React/JSX), sanitize HTML (DOMPurify), strict **CSP** (`script-src 'nonce-...'`), `HttpOnly` cookies |
| **CSRF** (Cross-Site Request Forgery) | Victim's browser auto-sends auth cookies on attacker's forged cross-site POST | `SameSite=Lax` (or `Strict`) cookies, anti-CSRF synchronizer token, `Origin`/`Referer` check |
| **Clickjacking** | Hidden `<iframe>` tricks user into clicking buttons on your site | `Content-Security-Policy: frame-ancestors 'none'` (replaces legacy `X-Frame-Options: DENY`) |
| **MITM / Downgrade** | Intercepting unencrypted HTTP | HTTPS everywhere + `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` |
| **MIME Sniffing** | Browser executes uploaded `.txt` as JS | `X-Content-Type-Options: nosniff` |
| **SSRF** (Server-Side Request Forgery) | Server fetches attacker-supplied URL (e.g., AWS metadata `169.254.169.254`) | Strict URL allowlist, block private IP ranges, disable redirects |
| **Supply-Chain** | Compromised npm package or CDN script | Lockfiles, `npm audit`/Dependabot, **SRI** (`integrity="sha384-..."`) on external scripts |

### 3.2 Authentication Patterns: Session Cookies vs JWT
- **Stateful Server Session (Cookie + Redis):** Immediate revocation (delete key in Redis), tiny cookie overhead, naturally protected by `HttpOnly; Secure; SameSite=Lax`. Ideal for standard web apps.
- **Stateless JWT (Short-lived Access + Rotating Refresh):** Scales across microservices without session DB lookup on every call. *Tradeoff:* Cannot easily revoke an access token before expiry (keep TTL short: 5–15 min, store refresh token hashed in DB with rotation + reuse detection!).

### 3.3 Compression & Asset Optimization
- **Brotli (`br`)** offers ~15–20% smaller text bundles than Gzip for static HTML/CSS/JS (pre-compress at build time).
- **Bundle optimization:** Route-level code splitting, tree shaking (ESM), `sideEffects: false`, dynamic `import()` for heavy modals/charts/maps, source-map monitoring (keep source maps private in error trackers like Sentry, never public in production!).
- **Compression formats for images:** AVIF (smallest, slightly slower encode) → WebP → JPEG/PNG fallback. Inline tiny icons as SVG sprites or components.

### 3.4 Progressive Web Apps (PWAs) & Service Workers
A Service Worker is a background proxy thread separate from the main JS thread (requires HTTPS, no direct DOM access):
- **Caching strategies:**
  - *Cache First* (static hashed assets, fonts, icons).
  - *Network First* (HTML, live API data with offline fallback).
  - *Stale-While-Revalidate* (serve cached immediately, update cache in background for next load).
- **Lifecycle trap:** A new Service Worker stays in `waiting` state until all tabs close unless you handle `skipWaiting()` + prompt user to refresh (otherwise old JS can clash with new lazy chunks!).

### 3.5 Web Workers & Main Thread Health
For heavy CPU work (CSV parsing, image resizing, client-side search indexing, PDF generation), offload to a **Web Worker** (`new Worker(...)`) communicating via `postMessage` (structured clone or zero-copy Transferable `ArrayBuffer`s) so the UI stays at 60fps.

### 3.6 Testing Pyramid & CI/CD Quality Gates
- **Unit tests (Vitest/Jest):** Fast, isolated pure functions, hooks, reducers, utilities.
- **Integration / Component tests (React Testing Library):** Test behavior from the **user's perspective** (`getByRole`, `userEvent`), mocking network boundaries with MSW (Mock Service Worker).
- **E2E tests (Playwright/Cypress):** Critical revenue flows (auth, checkout, search, form submit) on real browsers.
- **Synthetic + RUM Monitoring:** Lighthouse CI in PRs (budget regressions) + **Real User Monitoring (RUM)** via `web-vitals` library sending LCP/INP/CLS to analytics (lab ≠ field!).
- **Zero-downtime deployment:** Immutable assets deployed *before* new HTML (avoid 404 chunk mismatch errors!), feature flags, canary/blue-green rollouts, automated rollback.

### 3.7 Observability & Reliability
- Track **Golden Signals:** Latency (p50/p95/p99), Traffic (RPS), Errors (4xx/5xx rate), Saturation (CPU/mem/DB pool).
- Structured JSON logging with correlation `traceId` across browser → API → DB.
- Rate limiting (Token Bucket / Sliding Window in Redis) + Circuit Breakers + exponential backoff with jitter on retries.

---

## Section 4: Architecture Diagram

```mermaid
flowchart LR
    User["User Browser (DOM/CSSOM/Cache/SW)"] --> DNS["DNS Resolver"]
    DNS --> Edge["CDN / WAF / DDoS Shield (HTTP/3 QUIC + TLS 1.3)"]
    Edge -->|"Cache Hit (Static/ISR)"| User
    Edge -->|"Cache Miss"| LB["Load Balancer / Reverse Proxy"]
    LB --> App["App Servers (Node / Next.js / API)"]
    App --> Cache["Redis (Sessions / Rate Limit / Cache)"]
    App --> DB[("Primary DB + Read Replicas")]
    App --> Queue["Async Job Queue (Email / Webhooks / Media)"]
    User -.->|"RUM (web-vitals) + Sentry"| Obs["Observability (Logs / Traces / Metrics)"]
    App -.->|"OpenTelemetry"| Obs
```

---

## Section 5: Top 24 Interview Questions & Deep Answers

### Basic
**Q1. Walk through what happens when you type `https://example.com` and press Enter.**  
HSTS check → DNS resolution (browser/OS/ISP/root/TLD/authoritative) → TCP + TLS 1.3 handshake (or QUIC 1-RTT) → HTTP request sent → Server/CDN responds with HTML + headers → Browser runs Critical Rendering Path (DOM + CSSOM → JS → Render Tree → Layout → Paint → Composite).

**Q2. What is the difference between `401 Unauthorized` and `403 Forbidden`?**  
`401` means **unauthenticated** (missing, expired, or invalid credentials — retrying with valid auth may succeed). `403` means **authenticated, but unauthorized** (valid user lacks permission/role for the resource).

**Q3. Compare `localStorage`, `sessionStorage`, and `Cookies`.**  
Cookies (~4KB) are automatically sent with HTTP requests and support `HttpOnly`/`Secure`/`SameSite`, making them ideal for auth sessions. `localStorage` (~5MB) persists forever per origin, and `sessionStorage` (~5MB) clears when the tab closes; neither is sent with requests and both are readable by any JS (XSS-vulnerable).

**Q4. What is the difference between `PUT` and `PATCH`?**  
`PUT` is an **idempotent full replacement** of a resource at a target URI. `PATCH` applies a **partial modification** to specified fields.

**Q5. What is the difference between `301` and `302` redirects?**  
`301` is permanent (browsers cache it indefinitely; search engines transfer ranking/SEO equity to the new URL). `302` is temporary (not cached permanently; keeps original URL indexed). Use `308`/`307` when HTTP method (e.g., `POST`) must not change to `GET`.

### Intermediate
**Q6. What is CORS and why doesn't `curl` or Postman hit CORS errors?**  
CORS (Cross-Origin Resource Sharing) is a **browser-enforced** security relaxation of the Same-Origin Policy. Non-browser clients like `curl` or server-to-server HTTP requests do not enforce SOP/CORS. That also means CORS is *not* an authentication mechanism protecting your API from attackers!

**Q7. What triggers a CORS preflight (`OPTIONS`) request?**  
Any cross-origin request that isn't a "simple request": methods other than `GET`/`HEAD`/`POST`, custom headers (e.g., `Authorization`, `X-Api-Key`), or `Content-Type` other than form-encoded/`text/plain` (such as `application/json`).

**Q8. Explain HTTP/2 Head-of-Line (HoL) blocking and how HTTP/3 solves it.**  
HTTP/2 multiplexes many requests over one **TCP** connection, eliminating HTTP-level HoL blocking. However, TCP guarantees ordered byte delivery—one dropped packet stalls *every* multiplexed stream until retransmitted. HTTP/3 runs on **QUIC (over UDP)** with independent stream framing, so packet loss affects only that single stream.

**Q9. Explain `Cache-Control: public, max-age=31536000, immutable` vs `no-cache` vs `no-store`.**  
- `max-age=31536000, immutable`: cache for 1 year without even sending revalidation requests (use only with content-hashed filenames like `app.8f2a.js`).
- `no-cache`: **does cache**, but must revalidate with the origin (`ETag` → `304`) before reusing.
- `no-store`: **never store** anywhere (browser disk, proxy, CDN) — use for bank/medical/private responses.

**Q10. How do XSS and CSRF differ, and how do you stop each?**  
XSS injects attacker **JS into your trusted origin** (steals data/DOM actions). Defend with escaping, DOMPurify, strict CSP, and `HttpOnly` cookies. CSRF tricks a logged-in victim's browser into sending an **authenticated request from an evil origin**. Defend with `SameSite=Lax/Strict` cookies and anti-CSRF tokens.

**Q11. Why do Core Web Vitals measure INP instead of FID?**  
FID only measured the input delay of the *first* interaction during page load. **INP** measures latency across *all* clicks, taps, and keystrokes during the page's lifetime (delay + JS processing + presentation frame), giving a far truer picture of real-world responsiveness.

**Q12. When should you use Server-Sent Events (SSE) instead of WebSockets?**  
When communication is strictly **server-to-client** (AI streaming, live dashboards, notifications). SSE runs over standard HTTP/2, traverses corporate firewalls effortlessly, includes built-in auto-reconnection (`Last-Event-ID`), and avoids stateful WebSocket scaling complexity.

### Advanced
**Q13. What is `stale-while-revalidate` and why is it powerful at CDN level?**  
`Cache-Control: s-maxage=60, stale-while-revalidate=3600` serves fresh cache for 60s. Between 60s and 3660s, the CDN immediately returns the slightly stale response (zero latency spike!) while asynchronously fetching a fresh copy from the origin in the background for subsequent users.

**Q14. How does TLS 1.3 cut connection latency compared to TLS 1.2?**  
TLS 1.2 required **2 round-trips** after TCP to negotiate cipher suites and exchange keys. TLS 1.3 removes legacy weak ciphers and sends the client's Diffie-Hellman key share right inside `ClientHello`, completing full encryption in **1-RTT** (and **0-RTT** for returning sessions, though 0-RTT is vulnerable to replay attacks on non-idempotent requests!).

**Q15. Explain the trade-offs of `HttpOnly` cookies vs `Authorization: Bearer <JWT>` in `localStorage`.**  
`localStorage` is trivially exfiltrated by any XSS vulnerability (including compromised npm analytics scripts). `HttpOnly; Secure; SameSite=Lax` cookies cannot be read by JS, protecting tokens from XSS theft, while `SameSite=Lax` + CSRF tokens mitigate CSRF.

**Q16. Why should you NEVER set `Cache-Control: max-age=31536000` on `index.html`?**  
If `index.html` is cached for a year, returning users never fetch the new HTML referencing updated hashed JS/CSS bundles—effectively locking them on an old broken app version forever. Always serve HTML with `max-age=0, must-revalidate` (or short `s-maxage` + purge on deploy) and immutable long caching *only* on content-hashed assets.

**Q17. How do you avoid "chunk load failed" errors during rolling deployments?**  
Users with an open tab still reference old hashed lazy chunk names (`checkout.123.js`). If a deploy deletes old chunks immediately, navigating throws `ChunkLoadError`. Fix: keep previous build assets on CDN/S3 for 24–72h (immutable asset retention), detect `ChunkLoadError`, and offer a soft reload.

**Q18. Explain `SameSite=Strict` vs `SameSite=Lax` vs `SameSite=None; Secure`.**  
- `Strict`: cookie never sent on *any* cross-site request (even clicking a link from Gmail looks logged out!).
- `Lax` (modern default): sent on top-level cross-site `GET` navigations, blocked on cross-site `POST`/XHR/iframes. Best balance for sessions.
- `None; Secure`: sent everywhere cross-site (required for embedded widgets/SSO across domains; requires HTTPS).

### Real-World Scenario / Debugging
**Q19. Scenario: Lighthouse gives 98 Performance locally, but real users report terrible INP (450ms) and LCP (4.2s). Why?**  
Lab tests run on fast synthetic hardware with warm CDN edges or empty datasets, no real user extensions, and no multi-tap interactions. Set up **RUM** (`web-vitals` reporting p75 by route/device/country + LoAF — Long Animation Frames API) to capture slow mid-range Android devices, slow 4G TTFB, third-party tag blocking, and hydration bottlenecks.

**Q20. Scenario: A single API endpoint suddenly spikes to 5s p99 latency under traffic. How do you diagnose systematically?**  
Check observability top-down: (1) Network/TLS/CDN overhead vs origin duration? (2) DB slow query log (missing index, N+1 queries, lock contention, exhausted connection pool)? (3) Node event loop lag (synchronous JSON/regex/CPU blocking)? (4) Downstream third-party timeout lacking circuit breaker?

**Q21. Scenario: After enabling a strict CSP, half the analytics scripts and inline styles break in production.**  
Always deploy CSP in **`Content-Security-Policy-Report-Only`** mode first! Collect violation reports via `report-to` endpoint, categorize legitimate sources vs inline scripts, migrate inline scripts to cryptographic **per-request nonces** (`'nonce-...'` + `'strict-dynamic'`), then enforce.

**Q22. Scenario: Users report seeing stale JS/UI even after hard refreshing your PWA.**  
A rogue Service Worker is caching `index.html` with a *Cache First* strategy or never activating new versions. Fix: use *Network First* for navigation HTML, version cache names cleanly (deleting old caches in `activate`), and implement an update-available banner calling `skipWaiting()` + `window.location.reload()`.

**Q23. Scenario: Your site gets hammered by a sudden spike of bots scraping listing APIs.**  
Layer defenses: CDN edge WAF + bot scoring, Redis sliding-window rate limiting returning `429 Too Many Requests` + `Retry-After`, pagination caps/cursor pagination (no unbounded `?limit=100000`), and caching public GET endpoints at the CDN edge (`s-maxage`).

**Q24. Scenario: `fetch("https://api.other.com/data", { credentials: "include" })` fails with CORS error even though server returns `Access-Control-Allow-Origin: *`.**  
Browsers **forbid wildcard `*`** when `credentials: "include"` is set. The server must echo the exact allowlisted origin (`Access-Control-Allow-Origin: https://app.example.com`) alongside `Access-Control-Allow-Credentials: true` and `Vary: Origin` (so CDNs don't cache one origin's header for another!).

---

## Section 6: Common Pitfalls & Anti-Patterns

### 1. Storing JWTs in `localStorage`
```js
// Bad: any XSS payload steals user session permanently
localStorage.setItem("accessToken", token);

// Good: backend sets HttpOnly; Secure; SameSite=Lax cookie
// Set-Cookie: session=...; HttpOnly; Secure; SameSite=Lax; Path=/
```

### 2. Missing `Vary: Origin` with Dynamic CORS
```http
# Bad: CDN caches Origin A's CORS header and serves it to Origin B (breaks Origin B!)
Access-Control-Allow-Origin: https://a.example.com

# Good: instruct CDNs to key cache by request Origin
Access-Control-Allow-Origin: https://a.example.com
Vary: Origin
```

### 3. Caching HTML Immutably
```http
# Bad: traps users on old release for a year
Cache-Control: public, max-age=31536000

# Good: always revalidate HTML; cache hashed JS/CSS/images immutably
# HTML:   Cache-Control: public, max-age=0, must-revalidate
# Assets: Cache-Control: public, max-age=31536000, immutable
```

### 4. Unbounded Offset Pagination & N+1 Queries
```sql
-- Bad: slow deep pagination scanning 1M rows
SELECT * FROM listings ORDER BY created_at DESC LIMIT 20 OFFSET 100000;

-- Good: keyset / cursor pagination (O(log N) via index)
SELECT * FROM listings WHERE created_at < :cursor ORDER BY created_at DESC LIMIT 20;
```

### 5. Treating CORS as Backend Security
```
CORS only prevents *browsers* from reading cross-origin responses.
Anyone can call your API with curl/Python. Always enforce AuthN + AuthZ on the server.
```

---

## Section 7: 2-Minute Quick Revision Cheat Sheet

| Topic | One-Line Takeaway |
| :--- | :--- |
| **URL → Pixels** | HSTS → DNS → TCP/QUIC + TLS 1.3 → HTTP → DOM/CSSOM → JS → Render Tree → Layout/Paint/Composite. |
| **HTTP/2 vs HTTP/3** | H2 fixes HTTP HoL on TCP; H3 uses QUIC/UDP to eliminate TCP HoL + 0/1-RTT setup. |
| **401 vs 403** | `401` = unauthenticated; `403` = authenticated but forbidden. |
| **Core Web Vitals** | **LCP** ≤ 2.5s (load), **INP** ≤ 200ms (responsiveness), **CLS** ≤ 0.1 (stability). |
| **Caching Rule** | HTML = `max-age=0, must-revalidate`. Hashed assets = `max-age=31536000, immutable`. |
| **CDN Header** | `s-maxage=60, stale-while-revalidate=86400` gives fast stale hit + async refresh. |
| **Storage Security** | Auth tokens belong in `HttpOnly; Secure; SameSite=Lax` cookies, never `localStorage`. |
| **CORS** | Browser-only relaxation; never `*` with credentials; always send `Vary: Origin`. |
| **XSS vs CSRF** | XSS = evil JS in trusted origin (CSP/escaping). CSRF = forged request with victim's cookies (`SameSite`/token). |
| **API Choice** | REST (cacheable CRUD), GraphQL (flexible graphs), tRPC (TS monorepo), SSE (1-way stream), WS (2-way). |
| **PWA SW** | Network-first for HTML, cache-first for hashed assets, handle `skipWaiting()` carefully. |
| **Rolling Deploys** | Keep old hashed assets on CDN 24–72h to prevent `ChunkLoadError`. |
| **Monitoring** | Combine Lighthouse CI (lab) + `web-vitals` RUM (real p75 field data) + OpenTelemetry. |


---

## Deep Dive Part A: Protocol & Engine Internals

### A.1 Transport & Application Protocols: TCP, TLS 1.3, HTTP/2 & HTTP/3 (QUIC)

#### TCP 3-Way Handshake, Slow Start & Congestion Control
Before a single HTTP byte can travel over TCP, the client and server negotiate sequence numbers and window sizes across **1 RTT**:
```text
Client                                        Server
  |---- SYN (seq=x, MSS=1460, WS=7, SACK) ---->|   (t = 0)
  |<--- SYN-ACK (seq=y, ack=x+1, MSS=1460) ----|   (t = 0.5 RTT)
  |---- ACK (ack=y+1) + [first HTTP/TLS data]->|   (t = 1.0 RTT)
```
- **Initial Congestion Window (`cwnd`):** Modern Linux/RFC 6928 starts at `IW10` = **10 × MSS (~14.6 KB)**. Even on a 1 Gbps pipe, a cold TCP connection cannot saturate bandwidth until `cwnd` ramps up.
- **Slow Start:** Every ACK received doubles `cwnd` per RTT (`10 → 20 → 40 → 80` segments) until hitting `ssthresh` (slow-start threshold) or experiencing packet loss. This is why keeping critical above-the-fold HTML + inline CSS inside **~14 KB compressed** finishes in the very first round-trip!
- **Congestion Avoidance:** Above `ssthresh`, traditional **CUBIC** grows `cwnd` using a cubic function of time since last loss, treating packet drop as congestion. **BBR** (Bottleneck Bandwidth and Round-trip propagation time) instead models the actual bottleneck delivery rate and min RTT, avoiding bufferbloat and maintaining high throughput on lossy mobile links.
- **Head-of-Line (HoL) Blocking at TCP Layer:** TCP guarantees strictly in-order byte-stream delivery. If **segment #3** drops while segments #4–#10 arrive, the OS kernel holds #4–#10 in the receive buffer until #3 is retransmitted and arrives.

#### TLS 1.3 Handshake (1-RTT Full, 0-RTT Resumption)
TLS 1.3 stripped legacy RSA key transport, weak ciphers, CBC mode, and renegotiation, cutting handshake latency in half compared to TLS 1.2 (2-RTT):
```text
Client                                        Server
  |---- ClientHello + key_share (X25519) ----->|   (speculatively sends DH share)
  |     + supported_versions + SNI + ALPN (h2) |
  |<--- ServerHello + key_share (X25519) ------|   (shared secret derived HERE)
  |     + {EncryptedExtensions}                |   {...} = already encrypted!
  |     + {Certificate} + {CertificateVerify}  |
  |     + {Finished}                           |
  |---- {Finished} + [HTTP/2 SETTINGS/REQ] --->|   (1-RTT complete!)
```
- **Perfect Forward Secrecy (PFS):** Mandatory ephemeral ECDHE (`X25519` or `P-256`). Compromise of the server's long-term private key later cannot decrypt previously recorded traffic.
- **0-RTT Early Data (PSK):** Returning clients send encrypted HTTP data in the *very first flight* using a Pre-Shared Key ticket. **Danger:** 0-RTT is vulnerable to **replay attacks**! Only allow idempotent `GET`/`HEAD` requests in 0-RTT; reject `POST`/`PUT`/`DELETE` with `425 Too Early`.
- **OCSP Stapling:** Server caches the CA-signed revocation status and attaches it inside the TLS handshake, preventing the browser from making a slow, privacy-leaking side query to the CA.

#### HTTP/2 Internals vs HTTP/3 (QUIC)
| Dimension | HTTP/1.1 | HTTP/2 (RFC 9113) | HTTP/3 / QUIC (RFC 9000 / 9114) |
| :--- | :--- | :--- | :--- |
| **Transport** | TCP | TCP (single connection) | **UDP** (QUIC implements reliability, TLS 1.3, multiplexing) |
| **Framing** | Plaintext lines | Binary frames (`HEADERS`, `DATA`, `RST_STREAM`, `SETTINGS`, `GOAWAY`, `WINDOW_UPDATE`) | QUIC packets carrying independent stream frames |
| **Multiplexing** | 1 req/conn (6–8 conns/origin) | Many concurrent streams over 1 TCP conn | Many **truly independent** streams over 1 QUIC conn |
| **Header Compression** | None (repeated cookies/UA) | **HPACK** (static + dynamic table + Huffman; vulnerable to order dependency) | **QPACK** (decoupled tables so headers don't block out-of-order streams) |
| **HoL Blocking** | HTTP + TCP | TCP HoL only (1 lost packet stalls ALL streams!) | **Eliminated** across streams (lost packet stalls only its stream) |
| **Setup Latency** | 1 RTT TCP + 1–2 RTT TLS | 1 RTT TCP + 1 RTT TLS (2 RTT) | **1 RTT cold**, **0 RTT warm** (transport + TLS 1.3 merged) |
| **Connection Migration** | Breaks on Wi-Fi → 5G IP change | Breaks on IP change (new TCP+TLS) | **Seamless** via 64-bit **Connection ID (CID)** surviving IP/NAT rebinding |
| **Prioritization** | Client heuristics | Deprecated priority tree (`Extensible Priorities` RFC 9218) | `Priority` header (`u=0..7, i` incremental flag) |

- **When HTTP/3 can hurt:** UDP throttling/blocking on corporate firewalls (browser falls back to H2 via `Alt-Svc: h3=":443"; ma=86400`), slightly higher CPU per byte in user-space QUIC stacks (mitigated by GSO/GRO + kernel bypass).

---

### A.2 Browser Multi-Process Architecture & Site Isolation

Modern Chromium-based browsers run a **multi-process, sandboxed OS architecture** so a crash or exploit in one tab cannot read memory from another tab or execute syscalls:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    Browser Process (Privileged)                         │
│  UI chrome, address bar, tab lifecycle, navigation, permissions, IPC    │
└───────┬──────────────────┬──────────────────┬───────────────────┬───────┘
        │ Mojo IPC         │ Mojo IPC         │ Mojo IPC          │ Mojo IPC
┌───────▼────────┐ ┌───────▼────────┐ ┌───────▼─────────┐ ┌───────▼───────┐
│ Renderer Proc  │ │ Renderer Proc  │ │ Network Service │ │  GPU Process  │
│ (Site A, e.g.  │ │ (Site B, e.g.  │ │ DNS, TLS, HTTP  │ │ Compositor,   │
│  bank.com)     │ │  evil.com)     │ │ cache, cookies, │ │ WebGL/WebGPU, │
│ Blink + V8     │ │ Blink + V8     │ │ CORS/CORB       │ │ rasterization │
│ OS Sandboxed!  │ │ OS Sandboxed!  │ │                 │ │               │
└────────────────┘ └────────────────┘ └─────────────────┘ └───────────────┘
```
- **Site Isolation:** Every distinct **eTLD+1 site** (including cross-site `<iframe>`s!) gets its own OS-level sandboxed Renderer process. Defends against **Spectre/Meltdown** speculative-execution memory leaks.
- **Cross-Origin Read Blocking (CORB / ORB):** Network process prevents cross-origin HTML/JSON/XML payloads from ever entering a Renderer's memory if requested via `<img>`/`<script>`.
- **Main Thread vs Compositor Thread:**
  - **Main Thread** (in Renderer): Runs JS (V8), HTML/CSS parsing, Style, Layout, Paint recording (display list), event handlers.
  - **Compositor Thread** (in Renderer): Splits paint layers into tiles, handles scroll/pinch-zoom and `transform`/`opacity` animations **even when Main Thread is blocked!** Sends compositor frames (`cc::CompositorFrame`) to the **GPU Process** (`Viz`).
- **Why `transform` and `opacity` are cheap:** They skip **Layout** and **Paint** completely and run directly on the **Compositor/GPU**. Animating `top`, `left`, `width`, `height`, or `margin` forces Layout → Paint → Composite every frame.

---

### A.3 Complete Caching & CDN Matrix (`Cache-Control`, `ETag`, `Vary`, `Surrogate-Control`)

| Header / Directive | Scope | Behavior & Interview Gotcha |
| :--- | :--- | :--- |
| `public` | Browser + CDN | Explicitly allows shared caches to store (even when `Authorization` would otherwise block). |
| `private` | Browser ONLY | Shared CDN MUST NOT store. Mandatory for personalized HTML/API responses. |
| `no-store` | Nowhere | Never written to disk/memory cache. Use for banking/PII/auth tokens. |
| `no-cache` | Stored, always revalidate | **Misnamed!** Does *store* the copy, but MUST send `If-None-Match` / `If-Modified-Since` before serving. |
| `max-age=N` | Browser + CDN (fallback) | Fresh for `N` seconds. |
| `s-maxage=N` | CDN / Shared cache ONLY | Overrides `max-age` for CDNs. E.g. `max-age=0, s-maxage=300` keeps browser fresh while CDN absorbs traffic. |
| `immutable` | Browser | Suppresses conditional revalidation on **manual reload (F5)**. ONLY pair with content-hashed URLs (`app.a81f2.js`). |
| `stale-while-revalidate=N` | Browser / CDN | Serve stale copy instantly while asynchronously refreshing in the background for up to `N` seconds. |
| `stale-if-error=N` | CDN / Browser | Serve stale copy up to `N` seconds if origin returns `500/502/503/504` (circuit breaker!). |
| `must-revalidate` | Browser + CDN | Once stale, cache MUST NOT serve stale even if origin is unreachable. |
| `CDN-Cache-Control` / `Surrogate-Control` | Edge CDN only | Stripped by CDN before forwarding to browser so browser gets separate `Cache-Control`. |
| `ETag` (Strong vs Weak `W/"..."`) | Revalidation | Strong = byte-for-byte identical (supports Range requests). Weak = semantically equivalent (safe across gzip/brotli). |
| `Vary: Accept-Encoding, Origin` | Cache key | Splits cache entry by header values. **NEVER** `Vary: User-Agent` or `Vary: Cookie` on a CDN — destroys hit ratio to ~0%! |

**Canonical Production Header Recipes:**
```http
# 1. Versioned hashed static bundle (JS/CSS/WOFF2/optimized image)
Cache-Control: public, max-age=31536000, immutable

# 2. SSR / ISR HTML document (instant CDN hit, instant deploy invalidation)
Cache-Control: public, max-age=0, must-revalidate
CDN-Cache-Control: public, s-maxage=60, stale-while-revalidate=600, stale-if-error=86400

# 3. User-specific / authenticated API response
Cache-Control: private, no-store
Vary: Cookie, Authorization

# 4. Public read-heavy catalog API
Cache-Control: public, max-age=30, s-maxage=300, stale-while-revalidate=60
ETag: "v42-9f8e7d"
Vary: Accept-Encoding, Accept-Language
```
- **Cache Stampede (Thundering Herd) Mitigation:** Use **request coalescing** (single-flight at CDN edge so 10,000 concurrent misses send **1** origin request) + **jittered TTLs** + `stale-while-revalidate`.

---

### A.4 OAuth 2.0 + PKCE, OIDC, CSRF & Hardened Cookie Architecture

#### Authorization Code Flow with PKCE (RFC 7636) — Current Gold Standard
```text
Browser / SPA               Auth Server (/authorize, /token)        API / BFF
  | 1. code_verifier = rand(32 bytes)                                   |
  |    code_challenge = BASE64URL(SHA256(code_verifier))                |
  |--- GET /authorize?response_type=code&client_id=X                    |
  |      &redirect_uri=...&state=CSRF_NONCE                             |
  |      &code_challenge=...&code_challenge_method=S256 --------------->|
  |<-- 302 redirect_uri?code=AUTH_CODE&state=CSRF_NONCE ----------------|
  | 2. Verify returned state === stored CSRF_NONCE                      |
  |--- POST /token { code, code_verifier, redirect_uri } -------------->| (server checks SHA256(verifier) == challenge)
  |<-- 200 { id_token (JWT), access_token, refresh_token } -------------|
```
- **Why PKCE is mandatory even for confidential clients:** Stops **authorization code interception** (malicious browser extension, mobile deep-link hijack, proxy logs). Without `code_verifier`, the stolen `code` is worthless.
- **BFF (Backend-for-Frontend) Pattern:** Best security for web apps — the confidential Node/Go BFF exchanges the code, stores `access_token` + `refresh_token` server-side (Redis), and gives the browser ONLY an opaque **session ID** cookie. Zero JWTs ever exposed to JS (`localStorage` XSS exfiltration eliminated).
- **Cookie Security Attributes (Maximum Hardening):**
  ```http
  Set-Cookie: __Host-session=s_9f83a2...; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=604800
  ```
  - `__Host-` prefix forces the browser to enforce: (1) `Secure` is set, (2) `Path=/`, (3) **no `Domain` attribute** (immune to subdomain cookie tossing/fixation!).
  - `HttpOnly`: Inaccessible to `document.cookie` (mitigates XSS token theft — though XSS can still *act as* the user via `fetch`).
  - `SameSite=Lax`: Sent on top-level `GET` navigations (email links stay logged in), **blocked** on cross-site `POST`/XHR/`<iframe>` (kills classic CSRF). Use `SameSite=Strict` for high-risk banking actions.
  - `SameSite=None; Secure`: Required for legitimate cross-site embeds/SSO iframes (must be paired with `Partitioned` / CHIPS to avoid third-party cookie deprecation).
- **Defense-in-Depth CSRF:** Even with `SameSite=Lax`, enforce **Origin/Referer header validation** on every state-changing endpoint (`POST`/`PUT`/`PATCH`/`DELETE`) + **Synchronizer Token Pattern** for legacy browsers or subdomain threats.

---

### A.5 Service Worker Lifecycle & Caching Strategies

A Service Worker (SW) runs in a separate worker thread, intercepts every same-origin/CORS `fetch` in its scope, requires **HTTPS** (except `localhost`), and has **no DOM access**.

**Lifecycle:**
1. **`install`**: Triggered when byte-diff of `sw.js` changes. Pre-cache app shell. Stays pending until `event.waitUntil()` resolves.
2. **`waiting` (installed)**: New SW **does not replace** an active SW while old tabs remain open — prevents mixed v1 JS + v2 API schema crashes!
3. **`activate`**: Fires after old tabs close (or `self.skipWaiting()`). Delete stale caches here; call `clients.claim()` to take control immediately.
4. **`fetch` / `sync` / `push`**: Event-driven; browser may **terminate SW anytime** when idle (never rely on in-memory JS variables!).

```javascript
// sw.js — Production-grade multi-strategy Service Worker
const CACHE_VERSION = 'app-v42';
const STATIC_CACHE = `static-${CACHE_VERSION}`;
const RUNTIME_CACHE = `runtime-${CACHE_VERSION}`;
const PRECACHE_URLS = ['/', '/offline.html', '/manifest.webmanifest'];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(STATIC_CACHE).then((cache) => cache.addAll(PRECACHE_URLS))
  );
  // Do NOT unconditionally skipWaiting() unless the UI shows a "New version — Reload" prompt
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(
        keys
          .filter((k) => k !== STATIC_CACHE && k !== RUNTIME_CACHE)
          .map((k) => caches.delete(k))
      )
    ).then(() => self.clients.claim())
  );
});

self.addEventListener('message', (event) => {
  if (event.data?.type === 'SKIP_WAITING') self.skipWaiting();
});

self.addEventListener('fetch', (event) => {
  const { request } = event;
  if (request.method !== 'GET') return; // never cache mutations
  const url = new URL(request.url);
  if (url.origin !== self.location.origin) return;

  // 1. HTML Navigations: Network-First with offline fallback
  if (request.mode === 'navigate') {
    event.respondWith(
      fetch(request)
        .then((res) => {
          const clone = res.clone();
          caches.open(RUNTIME_CACHE).then((c) => c.put(request, clone));
          return res;
        })
        .catch(() => caches.match(request).then((m) => m || caches.match('/offline.html')))
    );
    return;
  }

  // 2. Hashed static assets (/_next/static/, /assets/*.hash.*): Cache-First
  if (url.pathname.startsWith('/_next/static/') || /\.[a-f0-9]{8,}\.(js|css|woff2|png|webp)$/.test(url.pathname)) {
    event.respondWith(
      caches.match(request).then(
        (cached) =>
          cached ||
          fetch(request).then((res) => {
            if (res.ok) {
              const clone = res.clone();
              caches.open(STATIC_CACHE).then((c) => c.put(request, clone));
            }
            return res;
          })
      )
    );
    return;
  }

  // 3. Read-only API JSON: Stale-While-Revalidate (never cache /api/auth or private endpoints!)
  if (url.pathname.startsWith('/api/public/')) {
    event.respondWith(
      caches.open(RUNTIME_CACHE).then(async (cache) => {
        const cached = await cache.match(request);
        const networkPromise = fetch(request)
          .then((res) => {
            if (res.ok) cache.put(request, res.clone());
            return res;
          })
          .catch(() => cached);
        return cached || networkPromise;
      })
    );
  }
});
```

---

### A.6 Web Workers, `SharedArrayBuffer` & WebAssembly (WASM)

- **Dedicated Web Worker:** Separate OS thread + V8 isolate. Zero DOM access. Communication via `postMessage` uses the **Structured Clone Algorithm** (copies memory) or **Transferable Objects** (`ArrayBuffer`, `MessagePort`, `ImageBitmap`) for **zero-copy O(1)** ownership transfer.
- **`SharedArrayBuffer` + `Atomics`:** True shared linear memory between main thread and workers without copying. Requires **cross-origin isolation** to mitigate Spectre timing attacks:
  ```http
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp
  ```
  *(Gotcha: breaks third-party embeds/images lacking `Cross-Origin-Resource-Policy: cross-origin` or CORS! Use `credentialless` COEP where supported.)*
- **WebAssembly (WASM):** Near-native binary instruction format compiled from Rust/C++/Go/Zig. Ideal for compute-heavy client tasks (Figma's 2D vector engine, SQLite-WASM via OPFS, video transcoding `ffmpeg.wasm`, PDF rendering, image compression). **Not** faster for DOM manipulation (JS↔WASM boundary crossing overhead). Always stream-compile via `WebAssembly.instantiateStreaming(fetch('/mod.wasm'))` inside a Worker.

---

## Deep Dive Part B: Complete Production Code Blueprints

### B.1 Resilient `fetch` Client (Timeout, Jittered Exponential Backoff, Single-Flight Refresh, Idempotency)
```typescript
export class ApiError extends Error {
  constructor(
    public status: number,
    public code: string,
    message: string,
    public retryable: boolean
  ) {
    super(message);
  }
}

let refreshInFlight: Promise<boolean> | null = null;

async function refreshSession(): Promise<boolean> {
  if (!refreshInFlight) {
    refreshInFlight = fetch('/api/auth/refresh', {
      method: 'POST',
      credentials: 'include',
    })
      .then((r) => r.ok)
      .catch(() => false)
      .finally(() => {
        refreshInFlight = null;
      });
  }
  return refreshInFlight; // 10 simultaneous 401s trigger ONLY 1 refresh call
}

const RETRYABLE_STATUS = new Set([408, 425, 429, 500, 502, 503, 504]);

export async function apiFetch<T>(
  url: string,
  options: RequestInit & { timeoutMs?: number; maxRetries?: number; idempotencyKey?: string } = {}
): Promise<T> {
  const { timeoutMs = 8000, maxRetries = 2, idempotencyKey, ...init } = options;
  const method = (init.method ?? 'GET').toUpperCase();
  const isSafeOrIdempotent = method === 'GET' || method === 'HEAD' || Boolean(idempotencyKey);

  let attempt = 0;
  let didRefresh = false;

  while (true) {
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), timeoutMs);
    const headers = new Headers(init.headers);
    if (idempotencyKey) headers.set('Idempotency-Key', idempotencyKey);
    if (init.body && !headers.has('Content-Type')) headers.set('Content-Type', 'application/json');

    try {
      const res = await fetch(url, {
        ...init,
        headers,
        credentials: 'include',
        signal: init.signal ? AbortSignal.any([init.signal, controller.signal]) : controller.signal,
      });

      if (res.status === 401 && !didRefresh) {
        didRefresh = true;
        const ok = await refreshSession();
        if (ok) continue;
        throw new ApiError(401, 'SESSION_EXPIRED', 'Please sign in again', false);
      }

      if (!res.ok) {
        const retryable = RETRYABLE_STATUS.has(res.status) && isSafeOrIdempotent;
        if (retryable && attempt < maxRetries) {
          attempt++;
          const retryAfter = Number(res.headers.get('Retry-After'));
          const baseDelay = Number.isFinite(retryAfter) && retryAfter > 0
            ? retryAfter * 1000
            : Math.min(4000, 250 * 2 ** attempt);
          const jittered = baseDelay * (0.5 + Math.random() * 0.5);
          await new Promise((r) => setTimeout(r, jittered));
          continue;
        }
        const body = await res.json().catch(() => ({}));
        throw new ApiError(res.status, body.code ?? 'HTTP_ERROR', body.message ?? res.statusText, retryable);
      }

      if (res.status === 204) return undefined as T;
      return (await res.json()) as T;
    } catch (err) {
      if (err instanceof ApiError) throw err;
      if (init.signal?.aborted) throw err; // caller cancelled — never retry
      if (isSafeOrIdempotent && attempt < maxRetries) {
        attempt++;
        await new Promise((r) => setTimeout(r, 250 * 2 ** attempt * (0.5 + Math.random() * 0.5)));
        continue;
      }
      throw new ApiError(0, 'NETWORK_ERROR', (err as Error).message, true);
    } finally {
      clearTimeout(timer);
    }
  }
}
```

### B.2 Production Next.js Security Headers & Nonce-Based CSP Middleware
```typescript
// middleware.ts (strict per-request nonce CSP — eliminates 'unsafe-inline')
import { NextRequest, NextResponse } from 'next/server';

export function middleware(req: NextRequest) {
  const nonce = Buffer.from(crypto.randomUUID()).toString('base64');
  const csp = [
    `default-src 'self'`,
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic' https:`,
    `style-src 'self' 'nonce-${nonce}'`,
    `img-src 'self' blob: data: https://cdn.example.com`,
    `font-src 'self'`,
    `connect-src 'self' https://api.example.com wss://realtime.example.com`,
    `object-src 'none'`,
    `base-uri 'self'`,
    `form-action 'self'`,
    `frame-ancestors 'none'`,
    `upgrade-insecure-requests`,
    `report-to csp-endpoint`,
  ].join('; ');

  const requestHeaders = new Headers(req.headers);
  requestHeaders.set('x-nonce', nonce);

  const res = NextResponse.next({ request: { headers: requestHeaders } });
  res.headers.set('Content-Security-Policy', csp);
  res.headers.set('Strict-Transport-Security', 'max-age=63072000; includeSubDomains; preload');
  res.headers.set('X-Content-Type-Options', 'nosniff');
  res.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  res.headers.set('Permissions-Policy', 'camera=(), microphone=(), geolocation=(self)');
  return res;
}
```

### B.3 Web Vitals RUM Reporter (`sendBeacon` + Attribution + Sampling)
```typescript
import { onLCP, onINP, onCLS, onTTFB, onFCP, type Metric } from 'web-vitals/attribution';

const SAMPLE_RATE = 0.2; // 20% sessions sampled to control ingest cost
const isSampled = Math.random() < SAMPLE_RATE;

function sendToTelemetry(metric: Metric & { attribution?: Record<string, unknown> }) {
  if (!isSampled) return;
  const payload = JSON.stringify({
    name: metric.name,
    value: Math.round(metric.name === 'CLS' ? metric.value * 1000 : metric.value),
    rating: metric.rating, // 'good' | 'needs-improvement' | 'poor'
    id: metric.id,
    navigationType: metric.navigationType,
    route: window.location.pathname,
    connection: (navigator as Navigator & { connection?: { effectiveType?: string } }).connection?.effectiveType,
    deviceMemory: (navigator as Navigator & { deviceMemory?: number }).deviceMemory,
    release: process.env.NEXT_PUBLIC_RELEASE_SHA,
    // Actionable root-cause target (e.g., exact LCP element selector or slow INP script)
    target: metric.attribution?.element ?? metric.attribution?.interactionTarget ?? metric.attribution?.largestShiftTarget,
  });

  // sendBeacon survives tab close / pagehide without blocking navigation
  if (navigator.sendBeacon) {
    navigator.sendBeacon('/api/rum', new Blob([payload], { type: 'application/json' }));
  } else {
    fetch('/api/rum', { method: 'POST', body: payload, keepalive: true, headers: { 'Content-Type': 'application/json' } });
  }
}

export function initWebVitals() {
  onLCP(sendToTelemetry);
  onINP(sendToTelemetry);
  onCLS(sendToTelemetry);
  onTTFB(sendToTelemetry);
  onFCP(sendToTelemetry);
}
```

### B.4 Virtualized Windowed Scroll Container (O(1) DOM Nodes for 100k Rows)
```typescript
import { useMemo, useRef, useState, useCallback, type ReactNode } from 'react';

interface VirtualListProps<T> {
  items: T[];
  rowHeight: number;
  containerHeight: number;
  overscan?: number;
  renderRow: (item: T, index: number) => ReactNode;
}

export function VirtualList<T>({ items, rowHeight, containerHeight, overscan = 6, renderRow }: VirtualListProps<T>) {
  const [scrollTop, setScrollTop] = useState(0);
  const rafRef = useRef<number | null>(null);

  const onScroll = useCallback((e: React.UIEvent<HTMLDivElement>) => {
    const top = e.currentTarget.scrollTop;
    if (rafRef.current !== null) return;
    rafRef.current = requestAnimationFrame(() => {
      setScrollTop(top);
      rafRef.current = null;
    });
  }, []);

  const { start, end, offsetY } = useMemo(() => {
    const visibleCount = Math.ceil(containerHeight / rowHeight);
    const startIdx = Math.max(0, Math.floor(scrollTop / rowHeight) - overscan);
    const endIdx = Math.min(items.length, startIdx + visibleCount + overscan * 2);
    return { start: startIdx, end: endIdx, offsetY: startIdx * rowHeight };
  }, [scrollTop, containerHeight, rowHeight, overscan, items.length]);

  return (
    <div onScroll={onScroll} style={{ height: containerHeight, overflowY: 'auto', position: 'relative', willChange: 'transform' }}>
      <div style={{ height: items.length * rowHeight, position: 'relative' }}>
        <div style={{ transform: `translate3d(0, ${offsetY}px, 0)` }}>
          {items.slice(start, end).map((item, i) => (
            <div key={start + i} style={{ height: rowHeight, contain: 'layout paint size' }}>
              {renderRow(item, start + i)}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```
- Key wins: `translate3d` keeps updates on GPU compositor; `contain: layout paint size` isolates row invalidation so scrolling 100,000 items holds steady 60–120fps.


---

## Deep Dive Part C: System Design & Architecture Case Studies

### C.1 Case Study 1: Global Low-Latency E-Commerce Platform (10M DAU, Flash-Sale Spikes)

**Non-Functional Requirements & SLAs:**
- TTFB p75 < 150ms globally, LCP p75 < 1.8s on 4G mid-tier mobile, INP p75 < 120ms, CLS < 0.05.
- Zero overselling during 50,000 req/sec flash drops; 99.99% availability on checkout.
- Multi-currency, multi-locale (`en`, `ar` RTL, `fr`), full SEO crawlability.

**Architecture Diagram:**
```text
Users (Global)
   │ Anycast DNS + HTTP/3 (QUIC)
   ▼
Edge CDN + WAF + Rate Limiter (Cloudflare / CloudFront)
   ├── Static hashed JS/CSS/AVIF  → Edge Cache (immutable, 1yr)
   ├── Product PDP/PLP HTML       → Edge ISR (s-maxage=60, SWR=600, geo-currency key)
   └── /api/cart, /api/checkout   → Dynamic bypass (TLS 1.3 mTLS to Origin)
                                         │
                  ┌──────────────────────┴───────────────────────┐
                  ▼                                              ▼
      SSR App Shell (Edge/Regional)                  API Gateway / BFF
      (Streaming RSC + Suspense)                     (Idempotency + Auth)
       ├─ Static product shell (instant TTFB)            │
       ├─ Streamed personalized recs           ┌─────────┼─────────┐
       └─ Live inventory/price badge (client)  ▼         ▼         ▼
                                            Catalog   Inventory  Checkout
                                            (OpenSearch (Redis   (Postgres
                                             + Postgres  Lua +    + Outbox
                                             read rep)   DB lock) + Stripe)
```

**Critical Rendering & Caching Decisions:**
1. **Split Cacheable Shell vs Dynamic Island:** Never put user cart count or CSRF token inside the CDN-cached PDP HTML. Render the shell (`product title`, `images`, `description`, `SEO JSON-LD`) via ISR with **tag-based on-demand revalidation** (`revalidateTag('sku-123')` on price/stock update). Hydrate only price/stock/cart badge client-side or via **Streaming Suspense** hole.
2. **Flash-Sale Concurrency:**
   - Edge **virtual waiting room** (signed JWT queue token) sheds spike traffic before origin saturates.
   - Inventory reservation runs an **atomic Redis Lua script** (`if stock >= qty then decrby; expire reservation 600s`) paired with Postgres `SELECT ... FOR UPDATE` or optimistic version column (`WHERE version = $v`) as source of truth.
   - **Idempotency-Key** generated on checkout button click prevents double-charge on flaky 3G retries.
3. **Media Optimization Pipeline:** On upload, generate **AVIF** (smallest), **WebP**, and JPEG fallback across `320w/640w/960w/1440w`. Hero LCP image gets `fetchpriority="high"`, `loading="eager"`, explicit `width`/`height`, and `<link rel="preload" as="image" imagesrcset="..." />`. Below-the-fold gallery uses `loading="lazy" decoding="async"`.
4. **RTL & i18n:** Use **CSS Logical Properties** (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`) instead of `margin-left`/`right` so switching `dir="rtl"` flips layout automatically with zero duplicate stylesheets.

---

### C.2 Case Study 2: Real-Time Collaborative Web App (Multiplayer Docs / Whiteboard)

**Requirements:**
- Sub-100ms perceived latency for local keystrokes/strokes, conflict-free concurrent edits by 50+ simultaneous collaborators, offline editing with clean reconnect merge, presence cursors, undo/redo.

**Architecture:**
- **Sync Engine:** WebSocket (with exponential backoff + jitter + HTTP long-poll fallback for restrictive corporate proxies) terminated at stateful **room-sharded Sync Servers** (consistent hashing by `documentId` so all editors in a room hit the same node / Redis PubSub cluster).
- **Conflict Resolution — OT vs CRDT:**
  | Dimension | Operational Transformation (OT) | CRDT (e.g., Yjs / Automerge) |
  | :--- | :--- | :--- |
  | **Topology** | Requires central authoritative server to order ops | **Peer-to-peer / server-agnostic**; commutative, associative, idempotent |
  | **Offline merge** | Complex rebase after long offline periods | **Trivial** — apply state vector diff on reconnect |
  | **Memory overhead** | Lower (ops discarded after commit) | Higher (tombstones + metadata; mitigated by Yjs run-length encoding & GC) |
  | **Best fit** | Google Docs-style centralized editor | Local-first apps, Figma-like whiteboards, offline mobile+web |
- **Two-Channel Protocol:**
  - **Durable State Channel** (reliable, persisted): Yjs updates appended to append-only log + periodic compacted snapshots in Postgres/S3 every N ops.
  - **Ephemeral Presence Channel** (unreliable, coalesced): Cursor coordinates, active selection, typing indicators throttled to **30–60 Hz** (`requestAnimationFrame`), never written to disk!
- **Local-First Persistence:** Mirror active document Yjs state into **IndexedDB** so reload or subway tunnel never loses a single keystroke. On reconnect, exchange **state vectors** (`sync step 1 → sync step 2`) to transfer only missing deltas.
- **Undo/Redo Correctness:** Maintain **per-user UndoManager** stack — pressing `Cmd+Z` reverts only *your* operations, never another collaborator's simultaneous edits.

---

## Deep Dive Part D: Production Debugging & Performance War Stories

### War Story 1: Severe INP Spike (180ms → 920ms) After Launching Analytics Tag
- **Symptom:** Checkout page p75 INP degraded from 180ms to 920ms specifically on mid-tier Android Chrome right after a marketing release; desktop Lighthouse stayed green (98).
- **Tooling / Evidence:** `web-vitals/attribution` RUM surfaced `interactionTarget: button#apply-coupon` with `inputDelay: 40ms`, `processingDuration: 760ms`, `presentationDelay: 120ms`. Chrome DevTools Performance trace (4× CPU throttle) showed a third-party session-replay SDK running synchronous DOM mutation serialization inside the click event microtask.
- **Root Cause:** Synchronous `MutationObserver` + heavy JSON cloning blocking the main thread immediately after user click, delaying the next paint frame.
- **Exact Fix:** (1) Deferred non-essential analytics to `requestIdleCallback` / `setTimeout(..., 0)` after `yieldToMain()`, (2) moved replay compression to a **Web Worker**, (3) masked dynamic checkout inputs to shrink DOM diff tree by 85%.
- **Prevention:** Added Lighthouse CI **total blocking time (TBT)** budget (<200ms) + RUM alert firing when p75 INP exceeds 200ms for 15 minutes on any release SHA.

### War Story 2: `ChunkLoadError: Loading chunk 412 failed` After Every Deployment
- **Symptom:** Spike of Sentry errors and blank white screens for ~20 minutes after every production deploy; users fixed it by hard-refreshing.
- **Tooling / Evidence:** Network logs showed browser requesting `/_next/static/chunks/412-a91f8c.js` returning **404** (HTML fallback served with `Content-Type: text/html` triggering MIME error!).
- **Root Cause:** Deploy pipeline replaced the S3/CDN bucket contents atomically, deleting old hashed chunks while users still had pre-deploy HTML tabs open. Clicking a client-side `<Link>` tried to lazy-load the old chunk hash.
- **Exact Fix:** (1) Switched deploy to **additive upload** (never delete old hashed chunks immediately; S3 lifecycle rule expires them after **14 days**), (2) configured CDN to return real `404` (never `index.html`) for missing `.js`/`.css` assets, (3) wrapped dynamic imports in a one-shot retry + hard-reload fallback storing a `sessionStorage` flag to prevent reload loops.
- **Prevention:** Synthetic Playwright test opens tab on build `N-1`, deploys build `N`, clicks route transition, and asserts zero chunk errors.

### War Story 3: CDN Cache Poisoning / Cross-User Data Leak on Personalized Header
- **Symptom:** Support ticket: "I refreshed the homepage and briefly saw another customer's first name in the navbar!" (P0 Security Incident).
- **Tooling / Evidence:** Response headers on `/` showed `CF-Cache-Status: HIT` alongside `Set-Cookie` stripped and `Cache-Control: public, s-maxage=300` — server returned HTML containing user A's name without `private` or `no-store`.
- **Root Cause:** A developer added SSR reading of the session cookie inside the global `<Header />` component on a route whose CDN Page Rule forced `Cache-Control: public, s-maxage=300`.
- **Exact Fix:** Immediate CDN purge + switched personalized route to `Cache-Control: private, no-store` while refactoring `<Header />` to render a static anonymous shell and fetch `/api/me` (`private, no-store`) on the client.
- **Prevention:** CI integration test asserts that any response containing a `Set-Cookie` header or authenticated context NEVER emits `public` / `s-maxage`; WAF rule bypasses edge cache whenever `Cookie: __Host-session=` is present on legacy SSR routes.

### War Story 4: CLS Jump (0.31) Caused by Web Font Swap + Dynamic Promo Banner
- **Symptom:** Search Console flagged "Poor CLS" on mobile PLP pages, hurting SEO rankings.
- **Tooling / Evidence:** DevTools Layout Shift Regions highlighted the entire product grid shifting down twice: +38px when custom font loaded, +56px when an API-driven promo banner mounted above the grid.
- **Root Cause:** (1) Missing `size-adjust`/`ascent-override`/`descent-override` metric overrides on fallback font, (2) promo banner rendered asynchronously with `height: 0` initial space.
- **Exact Fix:** (1) Used `next/font` / CSS `@font-face` metric overrides so fallback font occupies identical glyph box (`font-display: swap` with zero reflow), (2) reserved exact skeleton slot (`min-height: 56px`) or moved promo banner to non-shifting overlay/fixed area below header. CLS dropped **0.31 → 0.02**.
- **Prevention:** Automated Playwright assertion fails PRs if `layout-shift` PerformanceObserver sum > 0.08 during page load.

### War Story 5: Memory Leak in SPA Dashboard Crashing Tabs After 2 Hours
- **Symptom:** Internal ops agents reported Chrome tab RAM growing from 140 MB to 3.2 GB over a shift, eventually showing "Aw, Snap! Out of Memory".
- **Tooling / Evidence:** Chrome DevTools **Allocation Timeline & Heap Snapshot diff** (Snapshot 2 minus Snapshot 1 after opening/closing modal 10 times) showed 10× retained **Detached HTMLDivElement** subtrees pinned by a global `window.addEventListener('resize', ...)` callback and an un-cleared WebSocket listener array.
- **Root Cause:** Missing cleanup returns in `useEffect` and storing full DOM refs inside a module-level cache `Map`.
- **Exact Fix:** Added cleanup (`removeEventListener`, `ws.off`, `AbortController.abort()`), replaced module-level object cache with `WeakMap` so GC reclaims unmounted nodes automatically.
- **Prevention:** Automated Playwright leak test navigates between 5 routes × 20 iterations and asserts JS heap delta stays under +10 MB after forced GC (`cdpSession.send('HeapProfiler.collectGarbage')`).

---

## Deep Dive Part E: 25+ Additional Senior / Staff Interview Questions & Deep Answers

1. **Q: Explain `event.target` vs `event.currentTarget` and the 3 DOM event phases.**
   - **A:** Phase 1 **Capture** (`window` → target), Phase 2 **Target**, Phase 3 **Bubble** (target → `window`). `event.target` is the deepest element actually clicked; `event.currentTarget` is the element whose listener is executing. **Event delegation** attaches one listener to a parent list and reads `event.target.closest('[data-id]')` — O(1) listeners instead of O(N).

2. **Q: Why does `<script defer>` beat `<script async>` for application bundles?**
   - **A:** Both download in parallel without blocking HTML parsing. `async` executes **immediately when downloaded** (can interrupt parser and execute out of order!). `defer` executes **in document order after HTML parsing completes**, right before `DOMContentLoaded`. Use `async` only for independent analytics snippets.

3. **Q: What is the difference between `preload`, `prefetch`, `preconnect`, and `dns-prefetch`?**
   - **A:** `dns-prefetch` resolves DNS only. `preconnect` opens DNS + TCP + TLS early for critical third-party origins (fonts/API). `preload` fetches a **high-priority resource needed on the current page** (LCP image, hero font — remember `as=` and `crossorigin` for fonts or it downloads twice!). `prefetch` fetches low-priority assets for **likely next navigation** during browser idle time.

4. **Q: How does Hydration work in React SSR, and what is Selective / Partial Hydration?**
   - **A:** Server sends HTML string; browser paints immediately (fast FCP), downloads JS, runs React to reconstruct the virtual fiber tree, and **attaches event listeners** to existing DOM nodes without re-creating them. **Selective Hydration** (React 18+ Suspense) hydrates priority boundaries first and prioritizes whichever Suspense boundary the user clicks — fixing long-task blocking on large pages.

5. **Q: What causes React Hydration Mismatch errors and how do you fix them?**
   - **A:** Server HTML differs from initial client render — classic causes: `new Date()`, `Math.random()`, `window.innerWidth`, browser extensions mutating DOM, or invalid HTML nesting (`<p><div></div></p>`). Fix: make initial render deterministic, defer browser-only values to `useEffect` (mounted flag), or use `useId()` for deterministic IDs.

6. **Q: Explain `bfcache` (Back/Forward Cache) and what silently disables it.**
   - **A:** Browsers snapshot the full JS heap + DOM in memory when navigating away so Back/Forward restores **instantly (0ms)**. Killers: `unload` listeners (use `pagehide` instead!), `Cache-Control: no-store` on HTML, open WebSockets/IndexedDB locks during `pagehide`. Verify in DevTools → Application → Back/forward cache.

7. **Q: What is `yieldToMain()` and how does it improve INP?**
   - **A:** Breaking a 250ms synchronous JS task into <50ms chunks (using `await scheduler.yield()` with `setTimeout(0)` fallback) lets the browser interleave high-priority user input and paint frames between chunks, turning a 250ms INP block into <50ms responsiveness.

8. **Q: Difference between `AbortSignal.timeout(ms)` and manual `AbortController`?**
   - **A:** `AbortSignal.timeout(ms)` cleanly auto-aborts with `TimeoutError` without risking leaked `setTimeout` handles; combine with user cancellation via `AbortSignal.any([userSignal, AbortSignal.timeout(8000)])`.

9. **Q: Why is `JSON.parse()` sometimes slow on the main thread, and when should you avoid it?**
   - **A:** Multi-MB JSON parsing blocks the main thread (50–300ms on mobile) and creates massive GC pressure. Paginate responses, stream NDJSON/SSE chunks, or offload parsing of huge payloads to a **Web Worker** (returning transferable typed arrays or filtered subsets).

10. **Q: How do you safely render user-generated HTML/Markdown without XSS?**
    - **A:** Never pass untrusted strings to `dangerouslySetInnerHTML`. Parse/sanitize through **DOMPurify** with an explicit allowlist, strip `javascript:`/`data:` URLs in `href`/`src`, enforce a strict nonce-based **CSP**, and where possible render untrusted user previews inside a sandboxed `<iframe sandbox="" srcdoc="...">` on a **separate cookieless origin**.

11. **Q: What is Clickjacking and how do you stop it?**
    - **A:** Attacker overlays your site inside a transparent `<iframe>` to trick users into clicking "Delete Account" / "Transfer Funds". Stop it with HTTP header `Content-Security-Policy: frame-ancestors 'none'` (modern, supersedes `X-Frame-Options: DENY`).

12. **Q: Explain `Subresource Integrity (SRI)` and when to use it.**
    - **A:** `<script src="https://cdn.lib.com/v1.js" integrity="sha384-..." crossorigin="anonymous"></script>`. Browser verifies the downloaded file's cryptographic hash matches before executing. Protects against compromised third-party CDNs (supply-chain attacks).

13. **Q: What is the difference between `localStorage`, `sessionStorage`, `IndexedDB`, and `OPFS`?**
    - **A:** `localStorage` (~5MB, sync, blocks main thread, shared across tabs). `sessionStorage` (~5MB, sync, per-tab). `IndexedDB` (async, hundreds of MB/GB, transactional, indexes, works in SW). **OPFS (Origin Private File System)** gives near-native random-access file reads/writes inside Workers (powers SQLite-WASM and Figma/Photoshop web).

14. **Q: How does CORS preflight (`OPTIONS`) caching work and how do you avoid excessive preflights?**
    - **A:** Requests with custom headers (`Authorization`, `X-Trace-Id`), non-simple methods (`PUT`/`PATCH`/`DELETE`), or `Content-Type: application/json` trigger a preflight `OPTIONS` check. Return `Access-Control-Max-Age: 86400` (capped at 2h in Chrome, 24h in Firefox) so the browser caches the preflight decision. Even better: serve API via **same-origin reverse proxy (`/api/*`)** to eliminate CORS entirely!

15. **Q: What is `SameSite=Lax` vs `SameSite=Strict` vs `SameSite=None` when opening a link from Slack/email?**
    - **A:** With `Strict`, clicking a link from Slack to `app.com/dashboard` sends **no cookie** → user appears logged out until refreshing! With `Lax`, top-level `GET` navigation *does* send the cookie → seamless login while blocking cross-site `POST` CSRF.

16. **Q: Explain CSS Specificity and `@layer` cascade layers.**
    - **A:** Inline style > ID (`#a`) > Class/attr/pseudo-class (`.a`) > Element (`div`). `@layer base, components, utilities;` gives explicit architectural priority so utility classes reliably override component styles **regardless of selector specificity or import order** (used heavily in Tailwind v4).

17. **Q: How do you implement Accessible Keyboard Navigation in a custom Modal/Dialog?**
    - **A:** Prefer native `<dialog>` + `.showModal()` (built-in top-layer, backdrop, Escape close, focus trap). For custom modals: `role="dialog" aria-modal="true" aria-labelledby="title-id"`, move focus inside on open, **trap `Tab`/`Shift+Tab`**, close on `Escape`, set `inert` on background app root, and **restore focus** to the trigger button on close.

18. **Q: What is `inert` HTML attribute?**
    - **A:** Native attribute that removes an entire subtree from tab order, pointer clicks, text selection, and accessibility tree — cleaner and faster than manually toggling `tabindex="-1"` on dozens of elements behind a drawer/modal.

19. **Q: How do you prevent Flash of Wrong Theme (Dark/Light Mode) in SSR?**
    - **A:** Inject a tiny (<1KB) synchronous inline blocking `<script>` in `<head>` (with CSP nonce!) that reads `localStorage.getItem('theme')` or `prefers-color-scheme` and sets `document.documentElement.dataset.theme` **before first paint**.

20. **Q: Explain `ResizeObserver` vs `IntersectionObserver` vs `MutationObserver`.**
    - **A:** `IntersectionObserver` asynchronously tracks viewport/container visibility (lazy loading, infinite scroll, ad viewability). `ResizeObserver` tracks element box dimension changes (responsive charts/container-driven layouts). `MutationObserver` watches DOM tree additions/attribute changes (analytics/extensions — use sparingly to avoid main-thread storms).

21. **Q: How do you handle `429 Too Many Requests` and Retry Storms at scale?**
    - **A:** Honor `Retry-After` header; apply **exponential backoff with full jitter** (`rand(0, min(cap, base * 2^attempt))`); cap max retries (2–3); add a client-side **circuit breaker** (open after consecutive failures to stop hammering a degraded backend).

22. **Q: Why does a website pass Lighthouse with 100/100 yet feel slow to real users?**
    - **A:** Lighthouse runs **synthetic lab data** on a single clean navigation, cached-empty state, zero logged-in personalization, no long-session memory growth, and **does not measure real INP** (uses TBT proxy). Always pair lab CI budgets with **field RUM (`web-vitals` p75/p95)** segmented by device class, country, and network!

23. **Q: What is `Speculation Rules API` for near-instant MPA navigations?**
    - **A:** `<script type="speculationrules">` instructs Chromium to **prerender** likely next pages in a hidden renderer tab when a user hovers a link (`eagerness: "moderate"`), achieving ~0ms LCP on click! Guard against side-effectful `GET`s and wasted analytics pageviews (check `document.prerendering`).

24. **Q: How do you debug intermittent "only happens in Safari iOS" bugs?**
    - **A:** Use Safari Web Inspector connected to a physical iPhone (or WebKit Playwright in CI). Common culprits: `100vh` keyboard/address-bar resize (use `100dvh`!), `position: fixed` inside transformed ancestors, `overflow: hidden` not clipping `border-radius` on videos without `transform: translateZ(0)`, ITP **7-day JS cookie cap** (use server-set `HttpOnly` cookie on same eTLD+1!).

25. **Q: What is your release checklist & rollback strategy for a high-traffic web deploy?**
    - **A:** (1) Typecheck + unit + Playwright E2E + Lighthouse CI budgets green, (2) DB migrations strictly **expand-and-contract** (backward compatible with N-1 code), (3) additive hashed asset upload, (4) canary rollout (1% → 10% → 50% → 100%) watching error rate, p95 latency, Core Web Vitals, and conversion funnel, (5) feature-flag kill switches for risky features, (6) **<2 minute rollback** by flipping traffic/immutable deployment pointer back — never rely on re-building under incident pressure.

26. **Q: Explain `requestAnimationFrame` vs `requestIdleCallback` vs Microtasks (`Promise.then`) in the Event Loop.**
    - **A:** Execution order per turn: synchronous call stack → **drain ALL microtasks** (`Promise`, `queueMicrotask`, `MutationObserver`) → if frame due, run `requestAnimationFrame` → Style/Layout/Paint/Composite → if frame has spare time, run `requestIdleCallback` → next macrotask (`setTimeout`, I/O). Starving the browser with recursive microtasks freezes rendering completely!


---

## Deep Dive Part F: Rendering Strategy Matrix, Observability, Accessibility & Checklists

### F.1 Web Rendering Architecture Decision Matrix

| Strategy | Where HTML Renders | TTFB | SEO | Personalization | Staleness | Ideal Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CSR (SPA)** | Browser (empty `<div id="root">`) | Very fast (CDN) | Weak (requires JS crawl) | Trivial | Real-time | Authenticated internal dashboards, CAD/design tools |
| **SSG** | Build time (CI) | **Fastest** (CDN edge) | Excellent | None (client-only) | Until next deploy | Docs, marketing pages, blogs, legal pages |
| **ISR (Time / Tag)** | Build + background edge/server regen | **Fastest** (CDN edge) | Excellent | Low (split shells) | Bounded TTL / instant `revalidateTag` | E-commerce PDPs, real-estate listings, news articles |
| **SSR (Classic)** | Origin/Edge per request | Medium–Slow (waits on DB) | Excellent | Full | Real-time | Search results, personalized feeds, paywalled pages |
| **Streaming SSR + RSC** | Server streams chunks via `<Suspense>` | **Fast** (shell flushes immediately) | Excellent | Full | Real-time per boundary | Complex data-rich pages mixing static shell + slow widgets |
| **PPR (Partial Prerender)** | Static shell cached + dynamic holes streamed | **Fastest** | Excellent | Full inside holes | Hybrid | Next-gen e-commerce PDP (static specs + live cart/stock) |

---

### F.2 Core Web Vitals Optimization Playbook (Symptom → Exact Fix)

#### LCP (Largest Contentful Paint) — Target `≤ 2.5s` (p75)
Break down the 4 sub-parts in DevTools/RUM:
1. **TTFB (Time to First Byte > 800ms):** Add CDN caching (`s-maxage`), move DB queries closer to region, kill redirect chains (`http://` → `https://` → `www.` → `/en/`), enable TLS 1.3 + HTTP/3 + Early Hints (`103 Early Hints`).
2. **Resource Load Delay (LCP image starts late):** *Never* hide the LCP image behind JS fetch or CSS `background-image`. Render `<img fetchpriority="high" loading="eager">` directly in SSR HTML (or add `<link rel="preload" as="image" imagesrcset="..." fetchpriority="high">`).
3. **Resource Load Duration (image downloads slowly):** Serve **AVIF/WebP** via CDN, exact `srcset` + `sizes` so mobile never pulls 2400px desktop hero, compress to target <120 KB for hero image.
4. **Element Render Delay (downloaded but waits to paint):** Eliminate render-blocking `<link rel="stylesheet">` bloat, defer third-party scripts, avoid client-only hydration gates (`if (!mounted) return null`) on hero text/image!

#### INP (Interaction to Next Paint) — Target `≤ 200ms` (p75)
Break down the 3 sub-parts:
1. **Input Delay:** Long tasks (>50ms) already occupying the main thread when user clicks. Split with `yieldToMain()`, defer analytics, prune unused bundle JS.
2. **Processing Duration:** Slow event handlers (`onClick`, `onInput`). Debounce live search/filters, wrap non-urgent state updates in React **`startTransition()`**, show immediate optimistic UI/spinner feedback *before* heavy work.
3. **Presentation Delay:** Huge DOM tree (>1,500 nodes) or forced synchronous layout (**layout thrashing**: alternating `el.offsetHeight` reads with `el.style.height = ...` writes inside loops!). Batch reads then writes; use `content-visibility: auto` for below-the-fold sections.

#### CLS (Cumulative Layout Shift) — Target `≤ 0.1` (p75)
- Always set explicit `width`/`height` or CSS `aspect-ratio` on `<img>`, `<video>`, `<iframe>`, and ad slots.
- Never insert banners/cookies/alerts *above* already-painted content (reserve space with skeleton or float as overlay/bottom toast).
- Animate position/size strictly with GPU **`transform: translate() scale()`**, never `top`/`left`/`height`/`margin`.
- Pair custom web fonts with `size-adjust`/`ascent-override`/`descent-override` metric overrides (`next/font` does this automatically).

---

### F.3 OpenTelemetry Distributed Trace Propagation (Frontend → Backend)

```typescript
// Inject W3C traceparent header so a slow browser click links directly to the exact SQL query!
export function generateTraceparent(): string {
  const bytes = crypto.getRandomValues(new Uint8Array(24));
  const hex = Array.from(bytes, (b) => b.toString(16).padStart(2, '0')).join('');
  const traceId = hex.slice(0, 32); // 16 bytes
  const spanId = hex.slice(32, 48); // 8 bytes
  return `00-${traceId}-${spanId}-01`; // version-traceId-spanId-flags(sampled)
}

export async function tracedFetch(input: RequestInfo | URL, init: RequestInit = {}) {
  const headers = new Headers(init.headers);
  const traceparent = generateTraceparent();
  headers.set('traceparent', traceparent);
  // Server MUST echo Access-Control-Expose-Headers: x-trace-id if cross-origin
  // Server MUST include traceparent in Access-Control-Allow-Headers
  const start = performance.now();
  const res = await fetch(input, { ...init, headers });
  const durationMs = Math.round(performance.now() - start);
  if (durationMs > 1000 || !res.ok) {
    console.warn('[api-slow-or-error]', { url: String(input), status: res.status, durationMs, traceparent });
  }
  return res;
}
```
- **Interview gold:** Mentioning `traceparent` (W3C Trace Context) linking frontend RUM/Sentry errors straight to backend Jaeger/Tempo/Datadog distributed traces shows true Staff-level systems thinking.

---

### F.4 Playwright Performance, Accessibility & Regression Gate Blueprint

```typescript
// tests/perf-a11y.spec.ts — CI quality gate on every PR
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('PDP meets CLS, console cleanliness, and WCAG 2.2 AA standards', async ({ page }) => {
  const consoleErrors: string[] = [];
  const pageErrors: string[] = [];
  page.on('console', (msg) => {
    if (msg.type() === 'error') consoleErrors.push(msg.text());
  });
  page.on('pageerror', (err) => pageErrors.push(err.message));

  await page.addInitScript(() => {
    (window as any).__cls = 0;
    new PerformanceObserver((list) => {
      for (const entry of list.getEntries() as any[]) {
        if (!entry.hadRecentInput) (window as any).__cls += entry.value;
      }
    }).observe({ type: 'layout-shift', buffered: true });
  });

  await page.goto('/listings/luxury-villa-kuwait', { waitUntil: 'networkidle' });

  // 1. Zero runtime / hydration errors
  expect(pageErrors, `Uncaught errors: ${pageErrors.join('\n')}`).toHaveLength(0);
  expect(consoleErrors.filter((e) => !e.includes('favicon'))).toHaveLength(0);

  // 2. Layout stability budget
  const cls = await page.evaluate(() => (window as any).__cls as number);
  expect(cls).toBeLessThan(0.08);

  // 3. Automated Accessibility (WCAG 2.2 AA) — zero critical/serious violations
  const a11y = await new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa', 'wcag22aa']).analyze();
  const severe = a11y.violations.filter((v) => v.impact === 'critical' || v.impact === 'serious');
  expect(severe, JSON.stringify(severe.map((v) => ({ id: v.id, nodes: v.nodes.length })), null, 2)).toEqual([]);
});
```

---

### F.5 Senior/Staff Website Pre-Launch Audit Checklist

- **Security:** Strict CSP (nonce/hash, no `'unsafe-inline'`), HSTS preload, `__Host-` `HttpOnly; Secure; SameSite=Lax` cookies, CSRF Origin check, no secrets in `NEXT_PUBLIC_*`/`VITE_*`, dependency audit (`npm audit --audit-level=high`), rate limiting on auth/OTP/checkout, parameterized SQL/ORM queries.
- **Performance & Media:** JS initial route < 170 KB gzipped, LCP hero `fetchpriority="high"` + AVIF/WebP + `srcset`, fonts self-hosted WOFF2 with `font-display: swap` + metric overrides, `content-visibility: auto` on heavy lists, HTTP/3 + Brotli enabled.
- **SEO & Metadata:** Unique `<title>` + `<meta name="description">`, canonical URL (`rel="canonical"`), `hreflang` for multilingual/RTL routes, Open Graph/Twitter cards, valid JSON-LD structured data, `robots.txt` + dynamic `sitemap.xml`, real HTTP `404`/`410` (never soft-200 error pages!).
- **Reliability & Ops:** Additive CDN chunk uploads (14-day retention), graceful `ErrorBoundary` + `global-error.tsx`, `/api/health` readiness/liveness probes, OpenTelemetry `traceparent`, RUM Web Vitals alerts, <2 min rollback runbook tested.


---

## Deep Dive Part G: API Protocols, Modern CSS Internals & Build Tooling

### G.1 API & Transport Protocol Decision Matrix

| Protocol | Direction / Pattern | Caching (HTTP/CDN) | Typing & Contract | Best For | Key Pitfall |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **REST (JSON)** | Request / Response | **Native** (`GET` + `ETag`/CDN) | OpenAPI / Zod | Public APIs, CRUD, CDN-cached catalogs | Over-/under-fetching across nested resources |
| **GraphQL** | Request / Response (single endpoint) | Hard (`POST` bypasses HTTP cache; needs APQ/persisted queries) | Schema-first SDL + Codegen | Multi-client aggregation (Web + Mobile BFF) | N+1 DB queries (fix with DataLoader!), query depth DoS |
| **tRPC** | RPC over HTTP | Same as REST (GET queries) | **End-to-end zero-codegen TS** | Full-stack TypeScript monorepos | Coupled to TS clients (no public 3rd-party SDK) |
| **gRPC (HTTP/2)** | Unary & bi-dir streaming | None (binary Protobuf) | `.proto` strict contract | Internal microservice-to-microservice | Browsers need **gRPC-Web** proxy (Envoy) |
| **SSE (`EventSource`)** | **Server → Client** (1-way HTTP stream) | Streamed, auto-reconnect w/ `Last-Event-ID` | Plain text / JSON frames | AI token streaming, live dashboards, notifications | HTTP/1.1 6-conn/origin limit (solved by HTTP/2!) |
| **WebSockets** | **Full-duplex** 2-way persistent TCP | None | Custom JSON/binary framing | Multiplayer docs, chat, live order books | Stateful scaling (needs Redis Pub/Sub / sticky LB) |

**GraphQL Production Hardening Checklist:**
1. **Persisted Queries (APQ):** Allow only build-time allowlisted query hashes in production (prevents arbitrary expensive query attacks + enables `GET` CDN caching!).
2. **Depth & Complexity Limits:** Reject queries exceeding max depth (e.g., `6`) or calculated cost budget (`1000`).
3. **DataLoader Batching:** Per-request cache + batch loader collapses `1 + N` SQL queries into `1 + 1` `WHERE id IN (...)` query.

---

### G.2 Tricky CSS Internals Every Senior Frontend Engineer Must Know

#### Stacking Context Creation Triggers (Why `z-index: 9999` Fails!)
A child element can **never** escape the stacking context of its parent — even with `z-index: 999999`. New stacking contexts are silently created by:
- `position: relative/absolute/fixed/sticky` with `z-index` ≠ `auto`
- `opacity < 1`
- `transform` ≠ `none` (e.g. `translate3d(0,0,0)`!)
- `filter`, `backdrop-filter`, `clip-path`, `perspective` ≠ `none`
- `isolation: isolate` (the cleanest explicit way to create one!)
- Flex/Grid children with `z-index` ≠ `auto`
- **Fix for clipped modals/dropdowns:** Render via **React Portal (`createPortal`)** into `document.body` or native HTML **`<dialog>.showModal()` / Popover API** (uses the browser **Top Layer**, which sits *above all* stacking contexts!).

#### Modern CSS Capabilities Replacing JavaScript
- **Container Queries (`@container`):** Style reusable components based on **parent container width**, not global viewport width — essential for sidebar vs main-grid cards.
- **CSS `:has()` (Parent Selector):** Style a card or form row based on child state (`form:has(:invalid) button { opacity: .5 }`, `.card:has(img) { grid-template-columns: 200px 1fr }`) — eliminates JS toggle classes.
- **Viewport Units:** Use `100dvh` (dynamic viewport height) instead of `100vh` on mobile so iOS Safari's collapsing address bar never clips bottom CTAs!
- **`content-visibility: auto; contain-intrinsic-size: 0 400px;`:** Instructs Chromium/Firefox to skip Layout & Paint for offscreen sections until scrolled near — instant rendering speedups on massive marketing/docs pages.

---

### G.3 Modern Web Bundler & Build Pipeline Internals (ESM, Tree-Shaking, Code Splitting)

```text
Source TS/JSX/CSS
   │ 1. Transform (SWC / esbuild / Babel — strips types, JSX → _jsx runtime)
   │ 2. Dependency Graph Resolution (node_modules, aliases, exports map)
   ▼
Tree-Shaking (Dead Code Elimination)
   ├── Requires static ESM `import`/`export` (CommonJS `require()` defeats it!)
   └── Respects `"sideEffects": false` in package.json (safe to drop unused modules)
   ▼
Code Splitting & Chunk Graph
   ├── Route-based dynamic `import()` (Next.js App Router does this automatically)
   ├── Vendor chunking (long-lived cache stability across app code changes)
   └── Minify + Content-Hash filename (`app.8f92c1ab.js`) + Source Map generation
```

- **Why a tiny app change sometimes invalidates the entire vendor cache:** If module IDs aren't deterministic (`chunkIds: 'deterministic'`) or the bundler runtime manifest gets inlined into the vendor chunk instead of a tiny separate `runtime.js` chunk.
- **Bundle Audit Rule:** Track **First Load JS (gzip/brotli)** per route in CI; fail PRs when a single route grows by > +15 KB without justification. Classic culprits: importing `moment` (use `date-fns`/`dayjs`/native `Intl.DateTimeFormat`), full `lodash` (use `lodash-es` named imports), shipping server-only SDKs (`aws-sdk`, `pg`) into Client Components.
- **Brotli vs Gzip:** Serve **pre-compressed Brotli (level 11)** for static hashed assets at build time (~15–22% smaller than gzip!) and **Brotli level 4–5** dynamically for SSR HTML responses (fast CPU, best throughput).

---

### G.4 Critical HTTP Status Codes (Precision Cheat Sheet)

| Code | Name | Exact Usage & Gotcha |
| :--- | :--- | :--- |
| `201` | Created | `POST` created a resource; include `Location: /api/items/123` header. |
| `202` | Accepted | Async background job enqueued (return `jobId` + poll/SSE status URL). |
| `204` | No Content | Success with empty body (`DELETE`, `PATCH` with no body returned). |
| `301` vs `308` | Permanent Redirect | `301` may rewrite `POST` → `GET`; `308` **preserves HTTP method & body**. |
| `302` vs `307` | Temporary Redirect | `302` may rewrite `POST` → `GET`; `307` **preserves HTTP method & body**. |
| `304` | Not Modified | Cache revalidation hit (`If-None-Match` matched `ETag`) — empty body, saves bandwidth. |
| `401` vs `403` | AuthN vs AuthZ | `401` = missing/invalid credentials; `403` = authenticated but insufficient permissions. |
| `409` | Conflict | Optimistic lock version mismatch, duplicate unique key, or invalid state transition. |
| `422` | Unprocessable Entity | Valid JSON syntax, but **semantic validation failed** (e.g., negative price). |
| `425` | Too Early | Rejected unsafe non-idempotent request sent in TLS 1.3 **0-RTT early data**. |
| `429` | Too Many Requests | Rate-limited — **always include `Retry-After`** header! |
| `502` vs `503` vs `504` | Gateway/Upstream | `502` = bad/crashed upstream response; `503` = overloaded/maintenance; `504` = upstream timed out. |


---

### G.5 Web Security Threat & Defense Quick Matrix (OWASP Top 10 Essentials)

| Threat | Mechanism | Primary Defense | Secondary Defense |
| :--- | :--- | :--- | :--- |
| **XSS (Stored / Reflected / DOM)** | Untrusted JS executes in victim origin | Context-aware escaping + avoid `dangerouslySetInnerHTML` (use DOMPurify) | Strict nonce **CSP** (`script-src 'nonce-...' 'strict-dynamic'`) + `HttpOnly` cookies |
| **CSRF** | Victim's browser auto-sends cookies on attacker's cross-site form | `SameSite=Lax` / `Strict` cookies | Server-side `Origin`/`Referer` check + CSRF synchronizer token |
| **SSRF** | Server fetches attacker-supplied internal URL (`http://169.254.169.254/...`) | Strict domain/IP allowlist + block private CIDRs/link-local metadata IPs | IMDSv2 (hop limit=1) + egress firewall |
| **Clickjacking** | Site loaded in hidden attacker `<iframe>` | `Content-Security-Policy: frame-ancestors 'none'` | `X-Frame-Options: DENY` (legacy) |
| **IDOR / BOLA** | Changing `/api/orders/101` → `/api/orders/102` accesses another user's record | Server-side ownership/tenant **AuthZ check on every query** (`WHERE id = $1 AND org_id = $2`) | UUIDs (non-enumerable, *never* a substitute for AuthZ!) |
| **SQL Injection** | String-concatenated SQL alters query AST | Parameterized queries / prepared statements (ORM safe methods) | Least-privilege DB role |
| **Supply Chain (npm/CDN)** | Compromised dependency or third-party script tag | Lockfile + `npm ci` + `npm audit` + Dependabot + **SRI** hash for CDN scripts | Strict CSP `connect-src` limiting exfiltration |
| **Timing Attacks** | Variable-time string compare leaks HMAC/API key bytes | `crypto.timingSafeEqual()` on equal-length buffers | Rate limiting + per-IP lockout |

### G.6 Full-Stack Web Developer's Essential Backend/DB Tuning Checklist
- **Eliminate N+1 Queries:** Fetch relations via SQL `JOIN` / `WHERE id IN (...)` / DataLoader — never run a DB query inside a `for`/`map` loop.
- **Composite Index Rule (Leftmost Prefix):** An index on `(tenant_id, status, created_at DESC)` accelerates `WHERE tenant_id = ?`, `WHERE tenant_id = ? AND status = ?`, and sorting by `created_at DESC` — but **does NOT** help `WHERE status = ?` alone!
- **Keyset Pagination over `OFFSET`:** `WHERE (created_at, id) < ($c_at, $c_id) ORDER BY created_at DESC, id DESC LIMIT 20` stays `O(log N)` at page 10,000 (whereas `OFFSET 200000` scans & discards 200k rows!).
- **Expand-and-Contract Migrations:** Never rename/drop a live column in one deploy. Step 1: add new column + dual-write. Step 2: backfill. Step 3: switch reads. Step 4: drop old column in a later deploy.
- **Connection Pooling:** Serverless functions (Vercel/Lambda) open 1 connection per invocation → exhausts Postgres `max_connections` fast! Always sit behind **PgBouncer** / **RDS Proxy** / Neon HTTP pooler.


---

## PART H: Crack the Interview: 2025–2026 Deep Research Expansion

> [!IMPORTANT]
> **How to use this section:** Don't memorize buzzwords — memorize **trade-offs, failure modes, and concrete numbers**. In 2025–2026 loops, interviewers assume you can write a React component; they separate **Mid → Senior → Staff** on browser internals (INP, Speculation Rules, HTTP/3), identity/privacy shifts (Passkeys, FedCM, partitioned cookies), and architectural boundaries (Edge vs Origin, BFF vs Direct API).

---

### H.1 2025–2026 Modern Shifts & Production Trade-Offs

| Modern Shift (2025–2026) | What Changed | Production Upside | Real Trade-Off / Failure Mode |
| :--- | :--- | :--- | :--- |
| **INP replacing FID** (Core Web Vitals) | FID measured *only* the input delay of the *first* interaction. **INP (Interaction to Next Paint)** measures the **worst (p98-like) latency across the entire page visit** across all three phases: `input delay + processing duration + presentation delay`. Good ≤ **200 ms**, Needs Improvement 200–500 ms, Poor > 500 ms. | Catches sluggish clicks, dropdowns, modals, and heavy post-hydration main-thread blocking that FID completely missed. | Optimizing only hydration/FCP won't save you. Heavy third-party scripts, synchronous `localStorage`/analytics work in click handlers, or giant React re-renders during typing spike INP immediately. |
| **Speculation Rules API** (`<script type="speculationrules">`) | Declarative JSON instructing Chromium browsers to **prefetch** (HTML/subresources) or **prerender** (execute JS & render hidden tab in memory) upcoming navigations. Replaces brittle `<link rel="prefetch">`. Supports `eagerness`: `immediate`, `eager`, `moderate` (hover/pointerdown), `conservative` (pointerdown). | Near-0 ms perceived MPA/MPA-like navigations (huge LCP win on next page). | **Server load & side-effect hazards!** Prerendering triggers analytics pageviews, burns API quotas, consumes user RAM/battery, and can fire accidental mutations if GET endpoints have side effects. Guard analytics with `document.prerendering` + `prerenderingchange` event; exclude `/logout`, `/checkout`, and dynamic stateful routes via `where: { not: { href_matches: ... } }`. |
| **HTTP/3 (QUIC over UDP)** | Replaces TCP + TLS 1.2/1.3 with QUIC over UDP port 443. Built-in TLS 1.3 (1-RTT handshake, 0-RTT resumption), **independent per-stream loss recovery** (eliminates TCP head-of-line blocking), and **Connection ID migration** (seamless Wi-Fi → 5G handoff). | Major win on lossy/mobile networks and roaming connections; faster initial connection setup. | Corporate firewalls/proxies occasionally block UDP/443 (must fall back gracefully to HTTP/2 via `Alt-Svc` header). Slightly higher CPU cost per byte on origin/LB vs mature kernel TCP offload. **0-RTT early data is replayable** — reject non-idempotent requests (`POST`/`DELETE`) with `425 Too Early`. |
| **Passkeys / WebAuthn** (FIDO2) | Public-key cryptography replacing shared-secret passwords. Device/platform authenticator stores private key (Secure Enclave / StrongBox) synced via iCloud Keychain / Google Password Manager / 1Password; server stores only **public key + credential ID + sign count**. Origin-bound (`rpId`) prevents phishing by design. | Zero password stuffing, zero SMS SIM-swap risk, dramatically higher login conversion and lower support cost. | **Account recovery & cross-ecosystem UX** are the real engineering problems. You still need step-up/backup recovery flows, device-loss handling, conditional UI (`autocomplete="webauthn"`), and strict server checks for `origin`, `rpIdHash`, `userVerified`, and `challenge` replay prevention. |
| **FedCM & 3rd-Party Cookie Evolution** | Chrome shifted from a blanket hard deprecation to **user-choice tracking protection**, while Safari (ITP) and Firefox (ETP) already block third-party cookies by default. **FedCM (Federated Credential Management)** provides a browser-native UI/API for federated SSO without relying on 3rd-party cookies. For embedded cross-site state, teams adopt **CHIPS (`Partitioned`)** and the **Storage Access API**. | Future-proofs SSO, embeds, and auth against cross-site cookie blocking without hacky popup/bounce flows. | FedCM changes the UX control (browser owns the account chooser dialog, not your custom CSS button). Partitioned cookies break legitimate shared state across two distinct top-level sites (requiring explicit user grant via Storage Access API or top-level redirect/OAuth flow). |
| **Edge Computing Patterns** (Workers / Middleware) | Running lightweight JS/V8 isolates or WASM at 200+ PoPs *close to the user* (Cloudflare Workers, Vercel Edge Middleware, Fastly Compute). Great for auth token verification, A/B bucketing, geo-routing, bot defense, and personalized HTML shell rewriting. | Sub-20 ms global TTFB for edge-cacheable/routing logic; shields origin from bots and unauthenticated traffic. | **Data gravity kills naive edge SSR.** If an Edge worker makes 3 sequential queries to a single-region Postgres DB in `us-east-1`, a user in Tokyo pays `3 × 180 ms = 540 ms` — *slower* than regional SSR! Only push logic to the edge when data is local (KV/D1/regional replica/JWT stateless verify). Also watch Node API gaps and strict CPU time limits (e.g., 10–50 ms CPU budget). |
| **BFF vs Direct API** (Backend-for-Frontend) | Dedicated server layer tailored to a single UI client (Web BFF, Mobile BFF) vs browser calling microservices/public REST/GraphQL APIs directly. | Terminates OAuth tokens in **`HttpOnly; Secure; SameSite` cookies** (eliminating XSS token theft), aggregates/shapes responses to kill over-fetching and chatty waterfalls, hides internal service topology, and decouples frontend releases from microservice contracts. | Extra deployable hop (adds ~2–10 ms + operational/on-call surface). Teams often turn BFFs into **"fat monoliths"** by leaking core business rules/domain invariants into them. Keep BFF strictly as orchestration/auth-session/view-model shaping — never the system of record. |

```
[Browser]
  │  (1) Speculation Rules prefetch/prerender  ──► Edge Cache / CDN (HTTP/3 QUIC, Alt-Svc)
  │  (2) Auth: Passkey (WebAuthn) / FedCM SSO  ──► HttpOnly; Secure; SameSite=Lax Cookie
  ▼
[Edge Layer (V8 Isolate / Middleware)]
  ├─ Good here: JWT verify, geo-routing, A/B flag, rate-limit, HTML header rewrite
  └─ NOT here:  Multi-roundtrip SQL to single-region primary DB ("data gravity trap")
  ▼
[BFF (Web-specific Orchestrator)]  ── parallel Promise.allSettled() ──► [Orders / Catalog / Auth Services]
```

**Production Optimization Checklist for INP (The Exact 2025–2026 Playbook):**
1. **Measure the real field bottleneck first:** Use `web-vitals` (`onINP`) with **LoAF (Long Animation Frames API)** attribution — not just Lighthouse lab TBT (TBT is only a *proxy* during load, whereas INP spans the entire session!).
2. **Input Delay:** Defer non-critical hydration/analytics; break up long tasks (`> 50 ms`) with `scheduler.yield()` (fallback: `setTimeout(0)`).
3. **Processing Duration:** Avoid synchronous layout thrashing (`offsetHeight` right after style writes); wrap non-urgent state updates in React `startTransition` so the urgent UI response (e.g., active tab highlight, typed keystroke) paints first.
4. **Presentation Delay:** Keep DOM size small (< ~1,500 nodes where feasible), virtualize long lists, use `content-visibility: auto` for below-the-fold sections, and animate only compositor properties (`transform`, `opacity`).

---

### H.2 10 Verbatim "60-Second Answer vs 3-Minute Deep-Dive" Scripts

#### Q1: "Explain INP and how you diagnose and fix a poor INP score in production."
- **60-Second Answer:**
  "INP — Interaction to Next Paint — replaced FID as a Core Web Vital because FID only measured the input delay of the *first* user interaction. INP measures the responsiveness of **every** tap, click, and keypress during the entire visit and reports roughly the worst interaction latency (p98 for heavy sessions). Good is ≤ 200 ms. I break every slow interaction into three phases: **input delay** (main thread was already busy), **processing duration** (our event handlers ran too long), and **presentation delay** (style, layout, and paint took too long). In production I collect `web-vitals` `onINP` paired with Chrome's **Long Animation Frames (LoAF)** API so I see the exact culprit script and function name, then I yield long tasks with `scheduler.yield()`, move non-urgent React updates into `startTransition`, and strip DOM/layout thrashing."
- **3-Minute Deep-Dive Extension:**
  "Two subtleties interviewers miss: first, **INP counts discrete interactions**, so a scroll/hover doesn't count, *but* a `pointerdown` during a heavy hydration chunk does. Second, **layout thrashing** hides inside presentation delay — if your click handler toggles a class and immediately reads `getBoundingClientRect()` to position a popover, you force a synchronous reflow inside processing duration. On React apps, a classic fix for a sluggish filter dropdown is splitting urgent feedback (`setSelected(item)`) from expensive table re-filtering (`startTransition(() => setFilter(item))`) — that lets the browser paint the visual selection inside one frame (< 16 ms) instead of blocking until the entire 400-row table reconciles. Finally, I validate fixes in **CrUX/RUM field data** over 28 days segmented by device class (low-end Android throttled 4x–6x CPU), because lab Lighthouse TBT often looks green while real mid-tier phones sit at 380 ms INP."

#### Q2: "How does the Speculation Rules API work, and what can go wrong if you turn it on blindly?"
- **60-Second Answer:**
  "Speculation Rules is a declarative JSON `<script type="speculationrules">` block (or `Speculation-Rules` HTTP header) telling Chromium to **prefetch** or **prerender** likely next navigations. Unlike `<link rel="prefetch">`, prerendering actually executes JS and builds the rendered page in a hidden background tab so clicking the link feels instant. I usually start with `eagerness: "moderate"` (triggers on hover ~200 ms or pointerdown) rather than `immediate` or `eager`, because it balances hit-rate against wasted bandwidth and server load. The biggest hazards are **side effects on GET requests**, **inflated analytics**, and **stale state**."
- **3-Minute Deep-Dive Extension:**
  "Specifically, three guardrails are mandatory before shipping to production:
  1. **Analytics gating:** Inside a prerendered page, `document.prerendering === true`. Don't fire `page_view` or ad impressions until the `prerenderingchange` event fires (activation), otherwise your bounce rate and conversion denominator get completely corrupted.
  2. **Route & mutation safety:** Use `where` rules with `not: { href_matches: ["/logout", "/checkout/*", "/api/*"] }` and `not: { selector_matches: "[rel~=nofollow]" }`. Never prerender URLs with side effects.
  3. **Memory/server budget:** Chrome caps concurrent prerenders, *but* your origin still sees speculative spikes — especially on `eager` rules for high-traffic list pages. I roll it out behind a feature flag, watch origin RPS, CDN hit ratio, and `navigation_type === 'prerender'` LCP deltas, and expose `Vary`/cache headers properly so personalized user data never gets cached wrongly."

#### Q3: "Why does HTTP/3 use QUIC over UDP instead of TCP, and what production pitfalls exist?"
- **60-Second Answer:**
  "HTTP/2 solved *application-layer* head-of-line blocking with multiplexing, but all streams still ride on **one TCP connection**. If a single packet drops on a spotty mobile link, the OS kernel stalls *every* stream waiting to reassemble TCP in order. HTTP/3 runs **QUIC over UDP** with independent stream sequencing, so losing a packet on an image stream doesn't freeze your API JSON stream. It also merges the TCP + TLS handshakes into **1-RTT** (0-RTT for repeat sessions) and uses a **Connection ID** instead of the 4-tuple (IP+port), so switching from Wi-Fi to 5G doesn't drop in-flight requests."
- **3-Minute Deep-Dive Extension:**
  "The trade-offs are real in production:
  - **UDP blocking:** Roughly 3–7% of strict corporate/hotel networks throttle or block UDP/443. Clients must race or fall back to HTTP/2 over TCP seamlessly via the `Alt-Svc: h3=":443"` header.
  - **0-RTT replay attacks:** Because QUIC 0-RTT early data can be replayed by a network attacker, you must **only** allow idempotent `GET`/`HEAD` in 0-RTT and reject `POST`/`PUT`/`DELETE` with HTTP `425 Too Early` (or retry them after the 1-RTT handshake completes).
  - **CPU overhead & observability:** User-space QUIC stacks can burn more CPU than kernel-offloaded TCP unless using tuned libraries (`quiche`/`msquic`/GSO/GRO). I terminate HTTP/3 at the CDN/edge (Cloudflare/CloudFront/Envoy) and keep origin connections pooled over HTTP/2 or keep-alive TCP internally."

#### Q4: "How do Passkeys (WebAuthn) work end-to-end, and how do you handle account recovery?"
- **60-Second Answer:**
  "Passkeys use **FIDO2/WebAuthn asymmetric cryptography** instead of shared-secret passwords. During registration, the server sends a random single-use `challenge` and `rpId` (domain). The user's device creates a key pair inside hardware/OS storage (Secure Enclave, StrongBox, or synced password manager), keeps the **private key** on device, and sends back the **public key**. During login, the server sends a fresh challenge; the user unlocks with FaceID/TouchID/PIN, signs the challenge, and the server verifies the signature against the stored public key. Because the browser enforces `origin` and `rpIdHash`, passkeys are **phishing-resistant by design** — a lookalike domain never receives a valid signature."
- **3-Minute Deep-Dive Extension:**
  "Three server-side verification checks people forget: (1) store and immediately expire the `challenge` in Redis/DB to prevent replay; (2) verify `origin` exactly matches your allowlist and `rpIdHash === SHA256(rpId)`; (3) check the `UP` (User Present) and `UV` (User Verified) flags when doing high-value actions like wire transfers or MFA changes. On the UX side, **account recovery** is where teams actually fail: synced passkeys (iCloud/Google) handle 90% of device upgrades, *but* users still lose access to their OS account or switch Android ↔ iOS. So I design multi-factor recovery (verified email + secondary passkey/hardware key OR identity-proofing flow + cooling-off period) and ship **Conditional UI** (`autocomplete="username webauthn"`) so passkeys show naturally inside the existing login input without jarring modals."

#### Q5: "With third-party cookie restrictions and FedCM, how do you architect cross-site SSO and embedded widgets?"
- **60-Second Answer:**
  "Even though Chrome pivoted to user-choice controls, Safari and Firefox have blocked third-party cookies for years — so **never build core flows assuming unpartitioned 3rd-party cookies exist**. For federated login ('Sign in with Google/Enterprise IdP'), I use **FedCM** or standard **top-level OAuth 2.0 + PKCE redirects** returning to our first-party domain, which sets an `HttpOnly; Secure; SameSite=Lax` session cookie. For embedded widgets (like a support chat or payment iframe) that legitimately need state *within* one host site, I mark the cookie **`Partitioned` (CHIPS)** so it's keyed by `(top-level site, iframe site)`. If it truly must share state across multiple top-level sites, I gate it behind the **Storage Access API** after an explicit user click."
- **3-Minute Deep-Dive Extension:**
  "Let's compare the trade-offs of FedCM vs classic OAuth popup/redirect: with FedCM, the browser owns the account-chooser prompt, queries the IdP's well-known JSON config, and sends a credentialed request **without leaking the user's browsing history** to the IdP until the user explicitly consents. The caveat is reduced visual customization and handling `auto-reauthn` vs `mediation: 'required'` cleanly on logout so users don't get trapped in an auto-login loop. Also remember: **token storage** — never put refresh tokens in `localStorage`; if you're building a multi-tenant SaaS where customers embed your app on *their* custom domain, prefer a CNAME first-party domain or BFF proxy over fragile cross-origin cookie hacks."

#### Q6: "When should you run logic at the Edge vs Regional Origin? Explain 'data gravity'."
- **60-Second Answer:**
  "I put logic at the Edge when it is **stateless, CPU-light, and latency-sensitive** — JWT verification, bot/WAF filtering, geo-based redirects, A/B experiment bucketing, and modifying cache/security headers. I keep logic at the **Regional Origin** whenever it needs **transactional consistency or multiple database round-trips**. That's **data gravity**: if your Edge worker executes in Singapore and hits a single Postgres primary in `us-east-1` three times sequentially, the user pays three trans-Pacific RTTs (~500–600 ms), which is *slower* than running the server right next to the DB in `us-east-1`."
- **3-Minute Deep-Dive Extension:**
  "When interviewers ask 'can we just put read replicas everywhere?', I push back with **read-after-write consistency** and **cost**: global replicas work great for read-heavy catalogs/blogs/feature flags (with stale-while-revalidate caching), *not* for inventory decrement, checkout, or wallet balances where replication lag causes double-spends. Also call out runtime limits: Edge V8 isolates often lack full Node.js native addons (`sharp`, `pg` TCP sockets without Hyperdrive/HTTP proxy) and enforce tight CPU time budgets (e.g., 10–50 ms). My rule of thumb: **Compute travels cheap; state travels expensive. Move compute to data unless data is cacheable or read-replicated.**"

#### Q7: "BFF (Backend-for-Frontend) vs Direct API calls from the browser — how do you choose?"
- **60-Second Answer:**
  "I choose a **BFF** when (1) security demands keeping OAuth access/refresh tokens **completely out of browser JavaScript** via `HttpOnly` session cookies, (2) a single screen needs to aggregate 4–6 microservices (avoiding mobile/web chatty waterfalls over high-latency links), or (3) web and native clients need genuinely different payloads/auth flows. I choose **Direct API** (via API Gateway) when building a simple single-service CRUD app, a public developer API, or a small team where maintaining an extra runtime/deploy hop slows delivery more than it helps."
- **3-Minute Deep-Dive Extension:**
  "The #1 failure mode of a BFF is turning it into a **distributed monolith** by dumping pricing rules, permissions, or domain state transitions into the BFF layer. Suddenly mobile and web diverge on business logic. So my contract is strict: **domain invariants live in core backend services; the BFF only handles session termination, parallel fan-out (`Promise.allSettled` with partial degradation), timeout budgets, and UI-specific DTO shaping.** On latency: place the BFF in the **same VPC/region** as your microservices so BFF-to-service hops are < 1–2 ms internal calls, turning 5 browser RTTs (5 × 120 ms = 600 ms) into 1 browser RTT + 1 parallel internal fan-out (~125 ms)."

#### Q8: "How do you prevent XSS, CSRF, and SSRF in a modern Next.js / Full-Stack web app?"
- **60-Second Answer:**
  "Defense in depth across three layers:
  - **XSS:** Never render unsanitized HTML (`dangerouslySetInnerHTML` → DOMPurify only if rich HTML is unavoidable), enforce a **nonce-based CSP** (`script-src 'nonce-...' 'strict-dynamic'`), and keep auth tokens in `HttpOnly` cookies so even an XSS payload can't read `localStorage` tokens.
  - **CSRF:** Set session cookies to `SameSite=Lax` (or `Strict` for admin), validate `Origin`/`Sec-Fetch-Site` headers on all state-changing `POST`/`PUT`/`DELETE` routes, and never perform mutations on `GET`.
  - **SSRF:** Never let Server Actions/API routes `fetch(userUrl)` without strict domain allowlisting, resolving DNS first and blocking RFC1918 private IPs + cloud metadata `169.254.169.254` (and requiring IMDSv2)."
- **3-Minute Deep-Dive Extension:**
  "A subtle 2025–2026 pitfall in React Server Components / Next.js: **data serialization leakage & unprotected Server Actions**. Just because a button isn't rendered in the UI doesn't mean its Server Action endpoint isn't publicly callable via HTTP POST! Every Server Action **must** perform AuthN + AuthZ (`WHERE id = $1 AND tenant_id = $2`) and schema validation (`zod`) independently — treat every Server Action like an unauthenticated public REST endpoint. Similarly, never pass a raw ORM `user` object from a Server Component down to a Client Component — it serializes `passwordHash`, `stripeCustomerId`, or internal flags right into the HTML Flight payload! Always map to an explicit public DTO."

#### Q9: "Compare SSR, Streaming SSR (React Suspense), SSG/ISR, and CSR for a high-traffic marketplace."
- **60-Second Answer:**
  "I match the rendering strategy **per route and per widget**, not globally. Marketing/SEO landing pages get **SSG/ISR** with tag-based on-demand revalidation (fastest TTFB, cheapest CDN serve). Dynamic listing detail pages use **Streaming SSR with Suspense** — immediately stream the cached shell + SEO `<head>` + hero image (fast LCP), while personalized price/availability/recommendations stream in behind skeletons without blocking the whole page. Authenticated dashboards and heavy interactive map/filter tools stay **CSR** or hybrid client-islands because they aren't SEO-indexed and benefit from aggressive client caching (TanStack Query)."
- **3-Minute Deep-Dive Extension:**
  "The hidden trap with **Streaming SSR** is **caching**: once you mark a route dynamic because you read `cookies()` or `headers()` for personalization, you accidentally kill full-page CDN caching for the entire route. That's why Partial Prerendering (PPR) / hybrid static-shell + dynamic-holes is the dominant 2025–2026 pattern: the static frame serves from edge cache at ~15 ms TTFB, while personalized slots stream over the same HTTP response. Also watch **error status codes**: once you start streaming HTTP `200 OK` headers, a later database throw inside a Suspense boundary *cannot* retroactively change the status code to `500` or `404`! Validate critical existence checks (`notFound()`) *before* flushing the stream."

#### Q10: "How do you architect frontend performance & observability so regressions never reach production?"
- **60-Second Answer:**
  "I build a **three-gate performance system**: (1) **PR Gate** — bundle-size budgets (`bundlesize`/Next build analyzer diff) + synthetic Lighthouse CI assertions on key routes to catch accidental 300 KB imports or unoptimized hero images before merge. (2) **RUM Gate** — real-user `web-vitals` (LCP, INP, CLS, TTFB) + LoAF attribution tagged by release SHA, route, and device tier, alerting on p75 regressions. (3) **Staged Rollout** — canary 5% → 25% → 100% with automatic rollback if error rate, LCP, or INP spikes."
- **3-Minute Deep-Dive Extension:**
  "Average metrics lie — **always track p75 (Core Web Vitals standard) and p95/p99** segmented by *navigation type* (`navigate` vs `reload` vs `back_forward` vs `prerender`), *connection type*, and *cold vs warm cache*. One common staff-level insight: **third-party tags** (chat widgets, GTM, A/B scripts, session replay) cause 50%+ of real-world INP regressions that *never* show up in unit tests or clean CI profiles. Enforce a third-party script governance policy: load non-critical scripts lazily (`afterInteractive`/`lazyOnload` or via Web Worker/Partytown where compatible), give every tag an owner + quarterly byte/CPU budget review, and kill unused pixels ruthlessly."

---

### H.3 6 Interviewer Follow-Up Trap Chains

1. **INP & `useMemo` Trap**
   - *Initial Q:* "Our search filter feels laggy when typing (INP = 420 ms). How do you fix it?"
   - *Trap Follow-Up 1:* "Okay, you wrapped the list in `useMemo` and `React.memo`, and INP is *still* 380 ms. Why?"
   - *Trap Follow-Up 2:* "Then you added `debounce(300ms)` — is INP fixed now?"
   - *Winning Answer:* "`useMemo` only skips recomputation when inputs don't change — *during typing*, the search query **is** changing on every keystroke! And `debounce` only delays the jank by 300 ms — the moment the timer fires, the synchronous re-render still blocks the main thread if a user clicks or types again. The real fix is: (1) check LoAF/DevTools flamegraph to see whether it's JS processing or DOM presentation delay, (2) keep the input controlled and urgent while wrapping the filtered-list update in `startTransition` or `useDeferredValue`, and (3) virtualize the result list so the browser doesn't lay out 2,000 DOM nodes per frame."

2. **Speculation Rules Side-Effect Trap**
   - *Initial Q:* "We added Speculation Rules `prerender` with `eager` eagerness across all links. Our conversion rate suddenly dropped 18%!"
   - *Trap Follow-Up 1:* "Did your site actually break?"
   - *Trap Follow-Up 2:* "We added a check for `document.prerendering`, but our server DB CPU is still 2.5x higher. What now?"
   - *Winning Answer:* "Conversion rate didn't really drop — your **denominator exploded** because hidden prerendered pages fired `page_view` analytics even when the user never clicked! Fix analytics by deferring beacons until `prerenderingchange`. For the 2.5x DB CPU, `eager` prerenders every hovered/visible link too aggressively. Dial back to `moderate` (hover/pointerdown) or split rules: `prerender` only top-intent links (e.g., primary CTA / pagination next), `prefetch` secondary links, exclude heavy authenticated endpoints, and cache prerender-eligible HTML aggressively at the CDN."

3. **Edge Computing Data Gravity Trap**
   - *Initial Q:* "To make our global app faster, let's move our entire Node.js API to Edge Workers."
   - *Trap Follow-Up 1:* "Your Tokyo p95 latency actually got *worse* by 220 ms. Why?"
   - *Trap Follow-Up 2:* "Fine, we'll deploy Postgres read replicas in 5 regions. Problem solved?"
   - *Winning Answer:* "Classic **data gravity**: the Edge Worker ran in Tokyo, but made 3 sequential SQL queries to the single primary in `us-east-1` (`3 × 170 ms` RTT), far slower than running the API co-located inside `us-east-1` (`3 × 1 ms` + `1 × 170 ms` from Tokyo!). Adding 5 read replicas helps *public/read-heavy* routes, **not** writes or read-after-write flows (like checkout or editing a profile — a user immediately sees stale data due to replication lag unless you implement session-sticky primary routing / LSN pinning). Only push stateless routing, auth verification, and cacheable reads to the edge."

4. **HTTP/3 0-RTT Security Trap**
   - *Initial Q:* "How do we make repeat API calls as fast as possible with HTTP/3?"
   - *Trap Follow-Up 1:* "Great, you enabled 0-RTT resumption. A security auditor flags a critical vulnerability on your payment endpoint. What is it?"
   - *Trap Follow-Up 2:* "Can't you just disable HTTP/3 completely?"
   - *Winning Answer:* "0-RTT early data is **not replay-protected** — a man-in-the-middle can capture and replay a 0-RTT `POST /api/transfer` packet. Disabling HTTP/3 throws away independent stream loss recovery and Wi-Fi→5G migration benefits unnecessarily. The right fix is keeping HTTP/3 enabled while **only permitting safe, idempotent methods (`GET`/`HEAD`) in 0-RTT**, rejecting any unsafe method arriving in early data with HTTP `425 Too Early` (plus mandatory `Idempotency-Key` headers on payment/mutation endpoints)."

5. **Passkeys Account Recovery & Phishing Trap**
   - *Initial Q:* "Let's replace passwords completely with Passkeys tomorrow."
   - *Trap Follow-Up 1:* "Users love FaceID, so we kept 'Reset via SMS OTP' as the fallback button right next to it. Are we still phishing-resistant?"
   - *Trap Follow-Up 2:* "How do you prevent credential stuffing without destroying legitimate recovery?"
   - *Winning Answer:* "**No — security is only as strong as the weakest fallback!** A phishing kit just tells the victim 'Passkey failed, click SMS fallback' and steals the OTP, completely bypassing WebAuthn's origin-binding. To preserve phishing resistance while allowing recovery: support **multiple synced/roaming passkeys** (e.g., phone + laptop / YubiKey), step up recovery to stronger verification (risk scoring + device trust + time-delayed cooling-off alert to old devices before removing an old passkey), and only retire the fallback silently for accounts explicitly enrolled in 'Passkey-only / Advanced Protection' mode."

6. **Next.js Server Actions AuthZ Trap**
   - *Initial Q:* "We only render the 'Delete Invoice' Server Action button inside `<AdminPanel />`. Is it secure?"
   - *Trap Follow-Up 1:* "Why could a non-admin still invoke it?"
   - *Trap Follow-Up 2:* "Okay, we checked `if (!session)` at the top of the action. Safe now?"
   - *Winning Answer:* "Never! Server Actions compile to public HTTP POST endpoints — hiding a button in JSX is just UI obfuscation, not security. Any authenticated user can replay the action ID with someone else's `invoiceId`. Checking `if (!session)` only verifies **AuthN (who you are)**, not **AuthZ (what you can touch)** — classic IDOR/BOLA! Always validate input with `zod`, verify **both** role (`session.role === 'ADMIN'`) **and** tenant/ownership directly in the SQL `WHERE id = $1 AND org_id = $2` clause, and return generic errors."

---

### H.4 Leveling / Bar-Raiser Rubric (Mid vs Senior vs Staff)

| Dimension | Mid-Level (L4) — Solid | Senior (L5) — Strong Hire | Staff (L6+) — Bar-Raiser | Reject Signal (Any Level) |
| :--- | :--- | :--- | :--- | :--- |
| **Performance (CWV / INP)** | Knows LCP/INP/CLS definitions and good thresholds (200 ms INP). | Uses LoAF/flamegraphs to isolate input vs processing vs presentation delay; applies `startTransition` / `scheduler.yield()` / virtualization. | Designs org-wide perf budgets (PR gate + RUM p75 alerts + 3rd-party tag governance) and quantifies revenue/conversion impact. | Confuses FID with INP; blames "React is slow" or blindly sprays `useMemo`/`debounce` everywhere. |
| **Network & Protocols** | Knows HTTP/2 multiplexing vs HTTP/1.1. | Explains HTTP/3 QUIC over UDP, HoL blocking elimination, `Alt-Svc` fallback, and 0-RTT `425 Too Early`. | Architects global delivery (CDN edge vs origin, caching keys, connection coalescing, data gravity, cost vs TTFB). | Thinks "Edge = always faster" or has no idea why `POST` in 0-RTT is dangerous. |
| **Auth & Privacy** | Knows `HttpOnly`, `SameSite`, OAuth flow conceptually. | Designs Passkeys/WebAuthn verification checks (`challenge`, `origin`, `rpIdHash`), FedCM, CHIPS `Partitioned`, and BFF cookie sessions. | Balances security invariants (phishing resistance, recovery cooling-off, zero-trust Server Actions) with conversion UX. | Stores refresh tokens in `localStorage`; treats SMS fallback as phishing-resistant; relies on hidden UI buttons for AuthZ. |
| **Architecture & Ambiguity** | Builds clean features within an existing pattern. | Explicitly states trade-offs (BFF vs Direct, SSR vs Streaming vs ISR), handles partial failures & rollbacks. | Spots cross-team failure modes before coding (distributed monolith BFF, Speculation Rules analytics skew, schema expand-and-contract). | Gives one-size-fits-all dogma ("always SSR", "always microservices") with zero failure-mode thinking. |

---

### H.5 Night-Before-Interview Rapid-Fire Flashcards (20 Crisp Q→A)

1. **Q:** What is the "Good" threshold for INP? → **A:** **≤ 200 ms** (Needs improvement: 200–500 ms; Poor: > 500 ms).
2. **Q:** Name the 3 phases of INP. → **A:** **Input delay + Processing duration + Presentation delay.**
3. **Q:** Which browser API attributes slow INP frames to exact JS scripts in production? → **A:** **Long Animation Frames API (LoAF)**.
4. **Q:** `scheduler.yield()` vs `setTimeout(fn, 0)`? → **A:** `scheduler.yield()` yields to painting/input *and* prioritizes resuming the continuation ahead of unrelated background tasks.
5. **Q:** Best default `eagerness` for Speculation Rules? → **A:** **`moderate`** (triggers on hover ~200 ms or pointerdown) — best hit-rate vs wasted load.
6. **Q:** How do you stop Speculation Rules prerender from skewing analytics? → **A:** Check `document.prerendering` and defer beacons until the **`prerenderingchange`** event.
7. **Q:** What does HTTP/3 eliminate that HTTP/2 still suffers from? → **A:** **Transport-layer (TCP) head-of-line blocking** (plus adds Connection ID migration across Wi-Fi ↔ 5G).
8. **Q:** HTTP status code for rejecting unsafe non-idempotent requests in TLS/QUIC 0-RTT? → **A:** **`425 Too Early`**.
9. **Q:** How does a browser gracefully discover HTTP/3 support? → **A:** Via the **`Alt-Svc: h3=":443"`** response header (with automatic fallback to HTTP/2 over TCP if UDP/443 is blocked).
10. **Q:** Why are Passkeys (WebAuthn) phishing-resistant? → **A:** Assertions are cryptographically bound to **`origin` and `rpIdHash`** by the browser/authenticator.
11. **Q:** Three mandatory server-side WebAuthn verification checks? → **A:** Single-use **`challenge`**, exact **`origin`**, **`rpIdHash`**, plus `UP`/`UV` flags (and credential ownership).
12. **Q:** What API handles federated sign-in without third-party cookies? → **A:** **FedCM** (Federated Credential Management).
13. **Q:** What does the **`Partitioned`** cookie attribute (CHIPS) do? → **A:** Keys a 3rd-party cookie by `(top-level site, embedded site)` so it works inside one host site without cross-site tracking.
14. **Q:** Define "data gravity" in one sentence. → **A:** Moving compute to the Edge hurts latency if it makes multiple round-trips to a distant single-region DB.
15. **Q:** What is the #1 anti-pattern when building a BFF? → **A:** Putting **core business/domain rules** inside the BFF instead of keeping it strictly as auth-session + orchestration + DTO shaping.
16. **Q:** Primary defense against XSS vs CSRF vs SSRF? → **A:** XSS: escaping + nonce CSP + `HttpOnly`; CSRF: `SameSite` + `Origin` check; SSRF: strict host allowlist + block private/metadata CIDRs.
17. **Q:** Why can't a React Suspense Streaming SSR response return `404` after streaming begins? → **A:** HTTP `200 OK` headers are already flushed — run critical `notFound()` checks *before* streaming.
18. **Q:** Biggest hidden risk of React Server Actions? → **A:** They are **public HTTP POST endpoints** — every action must validate input (`zod`), AuthN, *and* AuthZ (`org_id`/ownership) itself.
19. **Q:** Why is `OFFSET 200000` slow in Postgres pagination? → **A:** Postgres still scans & discards 200,000 rows; use **keyset/cursor pagination** `(created_at, id) < ($1, $2)` for `O(log N)`.
20. **Q:** Why track p75/p95 instead of mean/average latency? → **A:** Averages hide tail pain (e.g., 90% fast desktop + 10% awful 1.2s mid-tier Android looks "fine" in mean but bleeds mobile conversions).

---

### H.6 Production Code & Config Patterns (2025–2026 Interview Whiteboard Reference)

#### 1. Measuring INP + LoAF Attribution in Production (`web-vitals` v4+)
```ts
import { onINP } from 'web-vitals/attribution';

onINP((metric) => {
  const { interactionTarget, inputDelay, processingDuration, presentationDelay, longestScript } =
    metric.attribution;

  // Send only meaningful telemetry (avoid flooding with fast < 100ms clicks)
  if (metric.value > 200) {
    navigator.sendBeacon(
      '/api/rum/inp',
      JSON.stringify({
        value: Math.round(metric.value),
        rating: metric.rating, // 'needs-improvement' | 'poor'
        target: interactionTarget,
        phases: { inputDelay, processingDuration, presentationDelay },
        culpritScript: longestScript?.sourceURL,
        culpritFn: longestScript?.sourceFunctionName,
        route: location.pathname,
        deviceMemory: (navigator as any).deviceMemory ?? null,
      })
    );
  }
});
```

#### 2. Yielding Long Main-Thread Tasks Safely (`scheduler.yield()` + Fallback)
```ts
export async function yieldToMain(): Promise<void> {
  if ('scheduler' in globalThis && typeof (globalThis as any).scheduler?.yield === 'function') {
    // Resumes continuation ahead of unrelated background macrotasks
    await (globalThis as any).scheduler.yield();
    return;
  }
  await new Promise<void>((resolve) => setTimeout(resolve, 0));
}

export async function processLargeListInChunks<T>(items: T[], work: (item: T) => void) {
  let deadline = performance.now() + 16; // stay inside ~1 frame budget
  for (const item of items) {
    work(item);
    if (performance.now() >= deadline) {
      await yieldToMain();
      deadline = performance.now() + 16;
    }
  }
}
```

#### 3. Safe Speculation Rules Config + Analytics Guard
```html
<script type="speculationrules">
{
  "prerender": [
    {
      "where": {
        "and": [
          { "href_matches": "/*" },
          { "not": { "href_matches": ["/logout", "/checkout/*", "/cart/*", "/api/*"] } },
          { "not": { "selector_matches": "[rel~=nofollow], [data-no-prerender]" } }
        ]
      },
      "eagerness": "moderate"
    }
  ],
  "prefetch": [
    {
      "where": { "href_matches": "/listings/*" },
      "eagerness": "conservative"
    }
  ]
}
</script>

<script>
  function trackPageView() {
    window.analytics?.track('page_view', {
      path: location.pathname,
      prerendered: document.wasDiscarded === false && performance.getEntriesByType('navigation')[0]?.activationStart > 0
    });
  }
  // Never fire impressions while hidden inside a prerender buffer!
  if (document.prerendering) {
    document.addEventListener('prerenderingchange', trackPageView, { once: true });
  } else {
    trackPageView();
  }
</script>
```

#### 4. HTTP/3 Early Data (`425 Too Early`) Guard at the Origin / Middleware
```ts
// Reject non-idempotent requests sent in TLS 1.3 / QUIC 0-RTT early data
export function guardEarlyData(req: Request): Response | null {
  const isEarlyData = req.headers.get('early-data') === '1';
  const safeMethod = req.method === 'GET' || req.method === 'HEAD' || req.method === 'OPTIONS';

  if (isEarlyData && !safeMethod) {
    return new Response(JSON.stringify({ error: 'Retry unsafe request after handshake completes' }), {
      status: 425, // Too Early — browsers/clients automatically retry over 1-RTT
      headers: { 'content-type': 'application/json' },
    });
  }
  return null;
}
```

#### 5. Passkeys (WebAuthn) Authentication Verification Checklist (Server Pseudocode)
```ts
// Minimal security invariants during WebAuthn assertion verification
async function verifyPasskeyLogin(assertion: AuthenticationResponseJSON, expectedUserId: string) {
  const storedChallenge = await redis.getdel(`webauthn:chal:${expectedUserId}`);
  if (!storedChallenge) throw new Error('Challenge missing or expired (replay attempt)');

  const credential = await db.passkeys.findUnique({ where: { credentialId: assertion.id } });
  if (!credential) throw new Error('Unknown credential');

  const verification = await verifyAuthenticationResponse({
    response: assertion,
    expectedChallenge: storedChallenge,
    expectedOrigin: ['https://app.example.com'], // exact allowlist
    expectedRPID: 'example.com',                 // prevents cross-domain phishing
    requireUserVerification: true,               // enforce biometric/PIN for sensitive ops
    credential: {
      id: credential.credentialId,
      publicKey: credential.publicKeyBytes,
      counter: credential.counter,
    },
  });

  if (!verification.verified) throw new Error('Signature verification failed');

  // Persist updated counter (note: synced passkeys may stay at 0; handle accordingly)
  if (verification.authenticationInfo.newCounter > credential.counter) {
    await db.passkeys.update({
      where: { id: credential.id },
      data: { counter: verification.authenticationInfo.newCounter },
    });
  }
  return issueHttpOnlySessionCookie(credential.userId);
}
```

#### 6. CHIPS Partitioned Cookie & Hardened Session Cookie Headers
```http
# First-party BFF session cookie (XSS-safe + CSRF-resistant)
Set-Cookie: sid=<opaque-256bit-random>; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=604800

# Embedded third-party widget state scoped to the top-level site (CHIPS)
Set-Cookie: widget_pref=compact; Path=/; HttpOnly; Secure; SameSite=None; Partitioned; Max-Age=2592000

# Strict Nonce-based CSP (mitigates XSS)
Content-Security-Policy: default-src 'self'; script-src 'nonce-<random>' 'strict-dynamic'; object-src 'none'; base-uri 'none'; frame-ancestors 'none';

# Advertise HTTP/3 QUIC with automatic TCP/HTTP/2 fallback
Alt-Svc: h3=":443"; ma=86400
```

#### 7. Next.js Server Action Zero-Trust Template
```ts
'use server';
import { z } from 'zod';

const DeleteInvoiceSchema = z.object({
  invoiceId: z.string().uuid(),
});

export async function deleteInvoice(rawInput: unknown) {
  // 1. Validate input (never trust TypeScript types at runtime!)
  const parsed = DeleteInvoiceSchema.safeParse(rawInput);
  if (!parsed.success) return { ok: false, error: 'Invalid input' };

  // 2. Authenticate (AuthN)
  const session = await getVerifiedSession();
  if (!session) return { ok: false, error: 'Unauthorized' };

  // 3. Authorize role + tenant ownership (AuthZ — prevents IDOR/BOLA)
  if (session.role !== 'ADMIN') return { ok: false, error: 'Forbidden' };

  const result = await db.invoice.deleteMany({
    where: {
      id: parsed.data.invoiceId,
      orgId: session.orgId, // NEVER query by id alone!
    },
  });

  if (result.count === 0) return { ok: false, error: 'Not found' };
  return { ok: true };
}
```

#### 8. BFF Parallel Fan-Out with Partial Degradation & Timeout Budget
```ts
export async function getListingPageDTO(listingId: string, userId: string | null) {
  const signal = AbortSignal.timeout(1200); // hard SLA budget for the whole screen

  // Fire independent upstream calls in parallel (never await sequentially!)
  const [listingRes, reviewsRes, recRes] = await Promise.allSettled([
    fetch(`${INTERNAL_CATALOG}/listings/${listingId}`, { signal }),
    fetch(`${INTERNAL_REVIEWS}/listings/${listingId}/summary`, { signal }),
    userId
      ? fetch(`${INTERNAL_RECS}/users/${userId}/similar?listing=${listingId}`, { signal })
      : Promise.resolve(null),
  ]);

  // Critical dependency — fail cleanly if unavailable
  if (listingRes.status !== 'fulfilled' || !listingRes.value.ok) {
    throw new Error('Core listing service unavailable');
  }

  // Non-critical dependencies — degrade gracefully instead of 500-ing the entire page
  const reviews =
    reviewsRes.status === 'fulfilled' && reviewsRes.value.ok
      ? await reviewsRes.value.json()
      : { average: null, count: 0, degraded: true };

  const recommendations =
    recRes.status === 'fulfilled' && recRes.value && recRes.value.ok
      ? await recRes.value.json()
      : [];

  const listing = await listingRes.value.json();
  return {
    id: listing.id,
    title: listing.title,
    price: listing.price,
    reviews,
    recommendations,
  };
}
```

---

### H.7 Decision Matrix: Picking the Right Architecture Under Interview Time Pressure

| Prompt Scenario | Primary Recommendation | Key Metric / Invariant | Biggest Trap to Call Out |
| :--- | :--- | :--- | :--- |
| "News / blog / marketing site with frequent edits" | **SSG + ISR** (`revalidateTag`) + CDN | TTFB < 50 ms, LCP < 1.8 s | Stale CDN cache keys if ignoring `Vary` / preview mode |
| "Public e-commerce product page with live inventory" | **Streaming SSR / PPR** (cached shell + dynamic price/stock hole) | LCP on shell + fresh stock | Flushing `200 OK` before checking `notFound()` |
| "Internal B2B SaaS dashboard behind login" | **CSR + TanStack Query** (or BFF + CSR) | INP ≤ 200 ms, cache hit rate | Over-engineering SEO/SSR for auth-gated screens |
| "Multi-microservice web app with strict security" | **Web BFF** + `HttpOnly` session cookies | Zero JS-readable tokens | Leaking business logic into the BFF |
| "Global user base hitting single Postgres primary" | Regional SSR near DB + **Edge** only for auth/routing/cache | Single-RTT write path | Data gravity from naive multi-query Edge SSR |
| "Passwordless consumer login with high conversion" | **Passkeys (WebAuthn)** + Conditional UI | Phishing resistance | Weak SMS OTP fallback undermining WebAuthn |
| "Fast MPA transitions across catalog → detail" | **Speculation Rules** (`moderate` eagerness) | Activation LCP | Un-gated `document.prerendering` analytics inflation |

---

### H.8 Final 10-Minute Pre-Interview Debugging Playbook (Speak This Out Loud)

When given an open-ended *"The website is slow / broken in production — walk me through debugging it"* prompt, follow this **exact 5-step structure**:

1. **Clarify & Scope the Blast Radius (30 sec):**
   - *Who* is affected (all users vs mobile/Android vs Safari vs one region)?
   - *What* metric moved (LCP, INP, CLS, TTFB, 5xx rate, conversion)?
   - *When* did it start (correlate immediately with latest deploy SHA, CDN config change, or 3rd-party tag update)?
2. **Isolate the Layer (60 sec):**
   - **Network/Edge:** Check HTTP status, `cf-cache-status` / `x-vercel-cache`, TTFB, TLS/HTTP/3 fallback.
   - **Server/DB:** Check trace spans (APM/OpenTelemetry) for N+1 queries, slow index scans, pool exhaustion, or upstream 504s.
   - **Client/Main Thread:** Check RUM `onINP` + LoAF / Chrome DevTools Performance flamegraph (Input delay vs Processing vs Presentation).
3. **Mitigate Before Root-Causing (30 sec):**
   - Roll back the offending release / disable the feature flag / pause the rogue 3rd-party tag immediately to stop user bleed.
4. **Fix the Root Cause Permanently (60 sec):**
   - Write a targeted fix + minimal regression test (unit, Playwright trace, or SQL `EXPLAIN ANALYZE`).
5. **Prevent Recurrence (30 sec):**
   - Add the right **guardrail** (bundle budget, PR Lighthouse check, RUM p75 alert, DB query timeout, or runbook).

```
[Alert: p75 INP jumped 160ms → 410ms]
   │
   ├─► Step 1: Slice by release SHA + route + device tier
   ├─► Step 2: Check LoAF attribution (new 3rd-party script? giant React render? layout thrash?)
   ├─► Step 3: Mitigate (flag off / revert deploy / defer tag)
   ├─► Step 4: Fix root cause (startTransition / yield / virtualize / remove blocking sync work)
   └─► Step 5: Verify in CrUX/RUM + add PR bundle/INP budget gate
```

---

### H.9 Common Production Misconceptions (Instant Credibility Boosters)

- **Misconception 1:** *"Lighthouse 100 means our Core Web Vitals are fine."*
  → **Reality:** Lighthouse is a **synthetic lab load test** with zero real clicks — it reports **TBT**, *not* **INP**. Real users on mid-tier Android devices tapping filters, menus, and checkout buttons frequently suffer 350+ ms INP even with a 95+ Lighthouse score.
- **Misconception 2:** *"JWTs are always better than server-side sessions."*
  → **Reality:** Stateless JWTs **cannot be revoked instantly** without a denylist (which puts you right back on Redis/DB!). For browser web apps with a BFF, **opaque random session IDs in `HttpOnly; Secure; SameSite=Lax` cookies** backed by Redis are simpler, smaller on the wire, and trivially revocable on logout/compromise.
- **Misconception 3:** *"Adding `async`/`defer` to a third-party script eliminates its INP cost."*
  → **Reality:** `async`/`defer` only prevents blocking **initial HTML parsing** (helps FCP/LCP). Once that script executes and attaches click listeners or fires heavy main-thread polling, it **still wrecks INP** for the entire session.
- **Misconception 4:** *"UUID primary keys are a security defense against IDOR."*
  → **Reality:** UUIDs only stop trivial sequential scraping — the moment a link leaks in logs, referrer headers, or shared URLs, an unauthenticated/unauthorized user accesses it if you skipped `WHERE id = $1 AND org_id = $2`.
- **Misconception 5:** *"Edge Workers make every dynamic API globally fast."*
  → **Reality:** Only when data is local, replicated, or cacheable. Compute-to-data beats edge-to-distant-primary every time.
