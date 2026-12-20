# Website Development Learning Guide: From Zero to Production Mastery

> **A complete, hands-on course book.** This guide teaches you how websites actually work from the ground up — from your very first HTML file and DNS lookup all the way to full-stack apps, authentication, Core Web Vitals, edge caching, WebSockets, OWASP security, automated testing, and CI/CD.

---

## Course Overview

Building a website today can feel overwhelming because tutorials often jump straight into complex frameworks before explaining what a browser, a server, or an HTTP request actually *is*.

This course takes the opposite approach: **understand the timeless fundamentals first, then layer on modern tools cleanly.** Every module starts with a plain-English explanation and a real-world analogy, walks through working code line by line, and builds toward production-grade engineering.

### Who This Book Is For
- **Complete beginners** who have never built or deployed a web page before.
- **Self-taught coders** who copy-paste snippets and want the full end-to-end mental model (frontend + backend + database + deployment + security).
- **Mobile or backend engineers** who want to become genuinely fluent in modern full-stack web engineering.

### Prerequisites
- No prior web experience required!
- A code editor (**VS Code** recommended), a modern browser (**Chrome** or **Firefox**), **Git**, and **Node.js 20+ LTS**.
- Curiosity and willingness to type the examples yourself rather than only reading them.

### Recommended Study Timeline

| Phase | Modules | Duration | Daily Pace | Goal |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Modules 1–2 | 5–7 days | 60–90 min | First site live on the internet; master HTTP, DNS, APIs, JSON, Git & CLI. |
| **Week 2** | Module 3 | 7 days | 60–90 min | Backend + DB, Auth (Sessions/JWT/OAuth), CORS, Responsive UX, SEO & CWV. |
| **Week 3** | Module 4 | 7 days | 60–90 min | HTTP/2-3, CDN/Edge, PWAs, WebSockets, OWASP hardening, Testing & CI/CD. |
| **Week 4** | Modules 5–7 | 7 days | 90 min | Build all 3 mini-projects, complete all 10 exercises, pass the mastery checklist. |

### Learning Objectives
By the end of this course, you will be able to:
1. Build semantic, accessible, responsive web pages using HTML, CSS, and modern JavaScript.
2. Trace what happens from typing a URL to seeing pixels rendered (DNS → TCP/TLS → HTTP → DOM/CSSOM).
3. Use Git, the command line, and static hosting (Vercel/Netlify/Cloudflare Pages) to deploy real websites.
4. Connect a frontend to a backend API and relational database safely using parameterized queries.
5. Design secure authentication (Sessions, JWT, OAuth 2.0) and configure CORS properly.
6. Optimize websites for SEO, accessibility, caching, and Core Web Vitals (`LCP`, `INP`, `CLS`).
7. Apply production engineering: HTTP/2-3, Edge CDNs, PWAs, WebSockets, OWASP Top 10 defense, Vitest/Playwright testing, CI/CD, and observability.

---

## Table of Contents

- [Module 1: Absolute Beginner — Setup, Mental Model & First Website](#module-1-absolute-beginner--setup-mental-model--first-website)
  - 1.1 The Analogy: A Website Is a Restaurant
  - 1.2 Setting Up Your Web Workshop
  - 1.3 HTML, CSS & JavaScript: Structure, Style, Behavior
  - 1.4 Your First Working Website — Line by Line
- [Module 2: Core Foundations — How the Web Works, APIs, Git & Deploying](#module-2-core-foundations--how-the-web-works-apis-git--deploying)
  - 2.1 What Happens When You Type a URL (DNS → TCP/TLS → HTTP → Pixels)
  - 2.2 HTTP Requests, Responses, Methods & Status Codes
  - 2.3 Client vs. Server (And Where Your Code Runs)
  - 2.4 REST APIs & JSON — The Language of the Web
  - 2.5 Git & Command Line Essentials
  - 2.6 Deploying Your First Site to the Live Internet
- [Module 3: Intermediate Builder Level — Backend, DB, Auth, UX, SEO & Speed](#module-3-intermediate-builder-level--backend-db-auth-ux-seo--speed)
  - 3.1 Connecting a Backend & Database (Node/Express + SQLite/PostgreSQL)
  - 3.2 Authentication: Sessions vs. JWT vs. OAuth 2.0
  - 3.3 CORS & Everyday Web Security Basics
  - 3.4 Responsive UX, Accessibility (a11y) & Semantic Design
  - 3.5 SEO Fundamentals & Structured Data
  - 3.6 Core Web Vitals (`LCP`, `INP`, `CLS`) & HTTP Caching
- [Module 4: Advanced Mastery — Protocols, Edge, PWAs, Real-Time, Security & Ops](#module-4-advanced-mastery--protocols-edge-pwas-real-time-security--ops)
  - 4.1 HTTP/1.1 vs. HTTP/2 vs. HTTP/3 (QUIC)
  - 4.2 CDNs & Edge Computing
  - 4.3 PWAs & Service Workers (Offline Web Apps)
  - 4.4 Real-Time Web with WebSockets (and SSE)
  - 4.5 OWASP Top 10 Security Hardening
  - 4.6 Automated Testing: Vitest (Unit) & Playwright (E2E)
  - 4.7 CI/CD Pipelines & Observability
- [Module 5: 3 Progressive Mini-Projects (Complete Runnable Code)](#module-5-3-progressive-mini-projects-complete-runnable-code)
  - Project 1: Personal Portfolio with Dark Mode & Contact Validation
  - Project 2: Full-Stack Bookmark Manager (Express API + Frontend)
  - Project 3: Real-Time Live Polling App (WebSockets + PWA Ready)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner — Setup, Mental Model & First Website

### 1.1 The Analogy: A Website Is a Restaurant

Imagine walking into a restaurant:
- **You (the customer)** are the **Browser (Client)** — Chrome, Safari, or Firefox.
- **The Menu & Dining Room** are the **Frontend** — HTML (the structure/furniture), CSS (the paint, lighting, and layout), and JavaScript (the interactive bells, sliding doors, and order tablets).
- **The Waiter** is **HTTP / APIs** — carries your order (`REQUEST`) to the kitchen and brings your food (`RESPONSE`) back to your table.
- **The Kitchen** is the **Backend Server** — validates your order, applies business rules, and prepares the result.
- **The Pantry / Fridge** is the **Database** — stores ingredients (users, posts, orders) safely so nothing is forgotten when the restaurant closes at night.

```text
  [ Browser (Client) ]  ◄─── HTTP Request / JSON Response ───►  [ Backend Server ]
   HTML + CSS + JS               (The Waiter / API)                 Node / Python / Go
                                                                          │
                                                                          ▼
                                                                    [ Database ]
                                                                 PostgreSQL / SQLite
```

### 1.2 Setting Up Your Web Workshop

1. Install **Visual Studio Code** (with the **Live Server** extension so pages auto-reload on save).
2. Create a folder for your projects:
   ```bash
   mkdir -p ~/web-learning/first-site
   cd ~/web-learning/first-site
   code .
   ```
3. Verify Node.js and Git are installed (we will use them in Modules 2–5):
   ```bash
   node -v
   git --version
   ```

### 1.3 HTML, CSS & JavaScript: Structure, Style, Behavior

Every website on Earth — from a simple blog to YouTube or Google Docs — is built from the same three browser languages:

| Language | Role | Human Body Analogy | Example |
| :--- | :--- | :--- | :--- |
| **HTML** | Content & meaning | Skeleton | `<button>Subscribe</button>` |
| **CSS** | Colors, spacing, layout | Skin & clothing | `button { background: #2563EB; border-radius: 8px; }` |
| **JavaScript** | Interactivity & logic | Brain & muscles | `button.addEventListener('click', ...)` |

### 1.4 Your First Working Website — Line by Line

Create three files inside `first-site/`: `index.html`, `styles.css`, and `app.js`.

**`index.html`** (Semantic structure):
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <!-- Crucial: makes layouts scale correctly on phones -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Website</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <header class="site-header">
      <h1>Hello, Web!</h1>
      <p>My first live, interactive webpage.</p>
    </header>

    <main class="card">
      <h2>Visitor Counter</h2>
      <p>You clicked the button <strong id="count">0</strong> times.</p>
      <button id="increment-btn" type="button">Click Me</button>
    </main>

    <!-- Load JS at the end so HTML renders first without blocking -->
    <script src="app.js" defer></script>
  </body>
</html>
```

**`styles.css`** (Visual design):
```css
:root {
  --bg: #f8fafc;
  --surface: #ffffff;
  --text: #0f172a;
  --muted: #475569;
  --accent: #2563eb;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: grid;
  place-content: center;
  gap: 1.5rem;
  font-family: system-ui, -apple-system, sans-serif;
  background: var(--bg);
  color: var(--text);
  padding: 1rem;
}

.site-header {
  text-align: center;
}

.card {
  background: var(--surface);
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
  text-align: center;
  min-width: 280px;
}

button {
  background: var(--accent);
  color: #ffffff;
  border: none;
  padding: 0.75rem 1.5rem;
  font-size: 1rem;
  font-weight: 600;
  border-radius: 10px;
  cursor: pointer;
}

button:hover {
  opacity: 0.9;
}
```

**`app.js`** (Interactivity):
```javascript
// 1. Grab references to HTML elements by their id
const countEl = document.getElementById('count');
const buttonEl = document.getElementById('increment-btn');

// 2. Keep state in JavaScript
let clicks = 0;

// 3. React whenever the user clicks the button
buttonEl.addEventListener('click', () => {
  clicks += 1;
  countEl.textContent = String(clicks);
});
```

Open `index.html` with Live Server (or double-click it). Congratulations — you built a working, responsive, styled, interactive website!

---

## Module 2: Core Foundations — How the Web Works, APIs, Git & Deploying

### 2.1 What Happens When You Type a URL (DNS → TCP/TLS → HTTP → Pixels)

When you type `https://example.com` and hit Enter, an extraordinary chain finishes in roughly **100–300 milliseconds**:

```text
1. DNS Lookup     "What IP address is example.com?"        → 93.184.216.34
2. TCP Handshake  Open a reliable connection (SYN/SYN-ACK/ACK)
3. TLS Handshake  Verify SSL certificate & agree on encryption keys (HTTPS padlock)
4. HTTP Request   Browser sends:  GET / HTTP/2  Host: example.com
5. HTTP Response  Server replies: 200 OK  +  HTML bytes
6. Critical Render Path:
     HTML bytes ──► DOM Tree   ┐
     CSS bytes  ──► CSSOM Tree ├──► Render Tree ──► Layout ──► Paint ──► Pixels!
     JS executes (can modify DOM/CSSOM)
```

- **DNS (Domain Name System):** The phonebook of the internet. Humans remember `example.com`; computers route to `93.184.216.34`.
- **TLS/HTTPS:** Encrypts traffic between browser and server so Wi-Fi snoopers cannot read passwords, cookies, or credit cards.

### 2.2 HTTP Requests, Responses, Methods & Status Codes

Every HTTP message has a **start line**, **headers** (metadata), and an optional **body**.

| Method | Purpose | Safe to retry? | Example |
| :--- | :--- | :--- | :--- |
| `GET` | Read data | Yes (safe & idempotent) | `GET /api/posts/10` |
| `POST` | Create a resource | Usually no | `POST /api/posts` |
| `PUT` | Replace a resource completely | Yes (idempotent) | `PUT /api/posts/10` |
| `PATCH` | Update specific fields | Usually yes | `PATCH /api/posts/10` |
| `DELETE` | Remove a resource | Yes (idempotent) | `DELETE /api/posts/10` |

**Status Codes Cheat Sheet:**
- **`2xx` Success:** `200 OK`, `201 Created`, `204 No Content`.
- **`3xx` Redirection:** `301 Moved Permanently`, `304 Not Modified` (cached copy is still fresh!).
- **`4xx` Client Error:** `400 Bad Request`, `401 Unauthorized` (not logged in), `403 Forbidden` (logged in, no permission), `404 Not Found`, `429 Too Many Requests`.
- **`5xx` Server Error:** `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`.

### 2.3 Client vs. Server (And Where Your Code Runs)

- **Client-side code (Browser):** Anyone can inspect it using DevTools (`F12`). **Never put secret API keys, database passwords, or payment secrets here.**
- **Server-side code (Cloud/Node/Python):** Runs on a machine you control. Holds secrets safely in environment variables (`process.env.DATABASE_URL`), enforces permissions, and talks directly to the database.

### 2.4 REST APIs & JSON — The Language of the Web

**JSON** (JavaScript Object Notation) is the lightweight text format clients and servers exchange:

```javascript
// Fetching data from a public REST API using modern async/await
async function loadUsers() {
  const response = await fetch('https://jsonplaceholder.typicode.com/users');
  if (!response.ok) {
    throw new Error(`Request failed with status ${response.status}`);
  }
  const users = await response.json(); // Parses JSON text → JS array/objects
  console.log(users.map((u) => u.name));
}

loadUsers();
```

### 2.5 Git & Command Line Essentials

You only need 6 CLI commands and 6 Git commands to be productive every day:

```bash
# CLI basics
pwd                    # Where am I?
ls -la                 # List files (including hidden ones like .env)
cd my-project          # Move into a folder
mkdir src              # Create a folder
touch index.html       # Create an empty file
rm old-file.txt        # Delete a file (careful: no trash bin!)

# Git basics
git init               # Start tracking this folder
git status             # See what changed
git add .              # Stage changes for a snapshot
git commit -m "Build hero section and counter"
git branch -M main
git push -u origin main
```

### 2.6 Deploying Your First Site to the Live Internet

For static HTML/CSS/JS (or Vite/Next.js/React builds), modern platforms deploy directly from GitHub on every `git push` with **free HTTPS certificates** and global CDNs:

1. Push your `first-site` repository to **GitHub**.
2. Sign in to **Vercel**, **Netlify**, or **Cloudflare Pages**.
3. Click **Add New Project → Import Git Repository → Deploy**.
4. Within 30 seconds, you get a real public `https://your-site.vercel.app` URL you can share with anyone on Earth!

---
## Module 3: Intermediate Builder Level — Backend, DB, Auth, UX, SEO & Speed

### 3.1 Connecting a Backend & Database (Node/Express + SQLite/PostgreSQL)

Static sites are great for brochures and portfolios, but real web apps remember users, posts, and orders. Here is a minimal, secure REST backend using **Node.js + Express** with **parameterized queries** (preventing SQL injection!):

```javascript
// server.js (run: npm init -y && npm install express)
import express from 'express';

const app = express();
app.use(express.json()); // Parse incoming JSON bodies

// In Module 3 projects you replace this array with SQLite/PostgreSQL rows:
// const rows = await db.query('SELECT id, title, url FROM bookmarks WHERE user_id = $1', [userId]);
const notes = [{ id: 1, text: 'Learn HTTP status codes' }];

app.get('/api/notes', (_req, res) => {
  res.json(notes);
});

app.post('/api/notes', (req, res) => {
  const text = String(req.body?.text ?? '').trim();
  if (!text || text.length > 200) {
    return res.status(400).json({ error: 'Note text must be 1–200 characters.' });
  }
  const newNote = { id: Date.now(), text };
  notes.unshift(newNote);
  res.status(201).json(newNote);
});

app.listen(3000, () => console.log('API running on http://localhost:3000'));
```

> **Golden Database Rule:** Always use parameterized queries (`$1`, `?`), **never** string concatenation (`"SELECT * FROM users WHERE email = '" + email + "'"`), which opens the door to catastrophic **SQL Injection**.

### 3.2 Authentication: Sessions vs. JWT vs. OAuth 2.0

Authentication answers **"Who are you?"** Authorization answers **"What are you allowed to do?"**

| Approach | How It Works | Best For | Key Strength |
| :--- | :--- | :--- | :--- |
| **Server Sessions** | Server stores session in DB/Redis; browser keeps an `HttpOnly`, `Secure`, `SameSite=Lax` cookie. | Traditional web apps & SaaS dashboards | Instant logout / revocation! |
| **JWT (JSON Web Token)** | Server signs a short-lived token (`header.payload.signature`). Client sends it in cookie or header. | Stateless microservices & mobile APIs | No session DB lookup per request |
| **OAuth 2.0 + PKCE** | Delegate login to Google, GitHub, Apple, etc. Your server never sees the user's password. | "Sign in with Google" / third-party APIs | Zero password storage liability |

**Password storage rule:** Never store plain-text passwords (or MD5/SHA-256). Always hash with **Argon2id** or **bcrypt** with a per-user salt.

### 3.3 CORS & Everyday Web Security Basics

**CORS (Cross-Origin Resource Sharing)** is a *browser* safety rule that stops `https://evil-site.com` from silently reading responses from `https://your-bank.com/api/balance` using your logged-in cookies.

- An **origin** is `scheme + hostname + port` (e.g., `http://localhost:5173` ≠ `http://localhost:3000`).
- Fix CORS on the **backend**, never with a browser extension:
  ```javascript
  // Allow ONLY your trusted frontend origin — avoid wildcard '*' when credentials are sent!
  res.setHeader('Access-Control-Allow-Origin', 'https://your-frontend.com');
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, PATCH, DELETE');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  ```

### 3.4 Responsive UX, Accessibility (a11y) & Semantic Design

Design **mobile-first**: start with a clean single-column layout for 375px phones, then expand with CSS Grid or Flexbox at larger breakpoints:

```css
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
}
```

**5 Non-Negotiable Accessibility Wins:**
1. Use semantic tags (`<header>`, `<nav>`, `<main>`, `<button>`, `<article>`) instead of clickable `<div>`s.
2. Give every meaningful `<img>` descriptive `alt` text (`alt=""` for decorative images).
3. Ensure color contrast ratio is at least **4.5:1** for body text.
4. Keep every interactive element usable with the **Keyboard (`Tab` + `Enter` + `Space`)** with a visible `:focus-visible` outline.
5. Associate every `<input>` with a `<label for="...">`.

### 3.5 SEO Fundamentals & Structured Data

Search engines (Google, Bing) reward fast, clear, well-structured websites:
- Unique `<title>` (~50–60 chars) and `<meta name="description">` (~140–160 chars) per page.
- One clear `<h1>` per page with logical `<h2>` → `<h3>` hierarchy.
- Clean human-readable URLs (`/guides/react-native` instead of `/page?id=991`).
- Open Graph tags (`og:title`, `og:description`, `og:image`) so links look crisp when shared on Slack, WhatsApp, or LinkedIn.
- `robots.txt` and `sitemap.xml` at the site root.

### 3.6 Core Web Vitals (`LCP`, `INP`, `CLS`) & HTTP Caching

Google measures real user experience with three Core Web Vitals:

| Metric | Measures | Good Target | Top Fix |
| :--- | :--- | :--- | :--- |
| **LCP** (Largest Contentful Paint) | Loading speed of main hero content | ≤ **2.5s** | Preload hero image, use WebP/AVIF, fast CDN/TTFB |
| **INP** (Interaction to Next Paint) | Responsiveness to clicks/taps/typing | ≤ **200ms** | Break up heavy JS tasks, defer non-critical scripts |
| **CLS** (Cumulative Layout Shift) | Visual stability (no jumping buttons!) | ≤ **0.1** | Always set `width`/`height` or `aspect-ratio` on images/ads |

**HTTP Caching header patterns:**
- Hashed static bundles (`app.a8f31d.js`): `Cache-Control: public, max-age=31536000, immutable` (cache for 1 year!).
- HTML pages that change frequently: `Cache-Control: public, max-age=0, must-revalidate`.
- API private user data: `Cache-Control: private, no-store`.

---

## Module 4: Advanced Mastery — Protocols, Edge, PWAs, Real-Time, Security & Ops

### 4.1 HTTP/1.1 vs. HTTP/2 vs. HTTP/3 (QUIC)

```text
HTTP/1.1 (TCP):  1 request per connection slot  → Head-of-Line blocking
HTTP/2   (TCP):  Multiplexed streams on 1 TCP connection + HPACK header compression
HTTP/3   (QUIC): Runs over UDP + built-in TLS 1.3 + ZERO TCP head-of-line blocking
                 + instant connection migration when switching Wi-Fi → 5G!
```

You rarely implement HTTP/3 in app code — enabling it on your CDN/reverse proxy (Cloudflare, Vercel, AWS CloudFront, Nginx) gives your mobile visitors faster page loads over flaky networks automatically.

### 4.2 CDNs & Edge Computing

A **CDN (Content Delivery Network)** copies your static assets (images, CSS, JS, cached HTML) to **300+ global edge servers** close to your users so data doesn't cross oceans on every click.

**Edge Functions / Workers** let you run lightweight code right at those edge nodes for:
- Instant A/B testing and feature flags.
- Geo-based redirects or currency detection.
- Auth token verification and bot rate-limiting *before* a request ever hits your origin server.

### 4.3 PWAs & Service Workers (Offline Web Apps)

A **Progressive Web App (PWA)** is a website that can be installed onto a phone or desktop home screen and keep working **offline**.

Two core files power a PWA:
1. **`manifest.webmanifest`:** App name, icons, theme color, `display: "standalone"`.
2. **`sw.js` (Service Worker):** A background script that intercepts network requests and serves cached responses when offline:

```javascript
// Minimal sw.js: cache-first for static shell
const CACHE = 'my-app-v1';
const ASSETS = ['/', '/index.html', '/styles.css', '/app.js'];

self.addEventListener('install', (event) => {
  event.waitUntil(caches.open(CACHE).then((cache) => cache.addAll(ASSETS)));
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((cached) => cached || fetch(event.request))
  );
});
```

### 4.4 Real-Time Web with WebSockets (and SSE)

Normal HTTP is request-response (the client must ask first). For live chat, stock tickers, multiplayer games, or live polls:
- **SSE (Server-Sent Events):** One-way push from server → browser over normal HTTP. Great for AI token streaming, notifications, and live scores!
- **WebSockets (`wss://`):** Full-duplex, two-way persistent connection between browser and server. Great for chat rooms, collaborative editors, and games.

```javascript
// Browser WebSocket client
const socket = new WebSocket('wss://your-api.example.com/ws');
socket.addEventListener('open', () => socket.send(JSON.stringify({ type: 'join', room: 'general' })));
socket.addEventListener('message', (event) => {
  const msg = JSON.parse(event.data);
  console.log('Live update:', msg);
});
```

### 4.5 OWASP Top 10 Security Hardening

Protect every production website against the highest-risk web vulnerabilities:
1. **Injection (SQLi / Command Injection):** Use parameterized queries / ORMs; never interpolate raw input into SQL or shell commands.
2. **XSS (Cross-Site Scripting):** Use `textContent` instead of `innerHTML` for untrusted data, escape output, and ship a strict **`Content-Security-Policy` (CSP)** header.
3. **Broken Access Control (IDOR):** Always check on the server that `record.ownerId === currentUser.id` — never trust client-sent `userId` or `isAdmin`.
4. **CSRF (Cross-Site Request Forgery):** Use `SameSite=Lax` or `Strict` cookies and anti-CSRF tokens on state-changing routes.
5. **Security Headers:** Set `Strict-Transport-Security` (HSTS), `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Content-Security-Policy`.
6. **Secrets & Dependencies:** Never commit `.env` files to Git; run `npm audit` and enable automated dependency alerts (Dependabot/Renovate).

### 4.6 Automated Testing: Vitest (Unit) & Playwright (E2E)

Think of the **Testing Pyramid**:
- **Unit & Integration Tests (`Vitest`):** Fast (milliseconds) checks for pure logic, validation, formatters, and API handlers.
- **End-to-End Tests (`Playwright`):** Drives a real headless Chromium/WebKit/Firefox browser to verify critical user journeys (login, checkout, search).

```javascript
// example.test.js (Vitest)
import { describe, expect, it } from 'vitest';

function formatPrice(cents) {
  return `$${(cents / 100).toFixed(2)}`;
}

describe('formatPrice', () => {
  it('formats cents into USD string', () => {
    expect(formatPrice(1999)).toBe('$19.99');
  });
});
```

```javascript
// checkout.spec.js (Playwright)
import { test, expect } from '@playwright/test';

test('visitor counter increments on click', async ({ page }) => {
  await page.goto('http://localhost:5173');
  await page.getByRole('button', { name: 'Click Me' }).click();
  await expect(page.locator('#count')).toHaveText('1');
});
```

### 4.7 CI/CD Pipelines & Observability

**CI/CD (Continuous Integration / Continuous Delivery)** automates quality gates on every Pull Request using GitHub Actions:

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

**Observability (The 3 Pillars)** tells you *when* and *why* production breaks before users email you:
- **Logs:** Structured JSON logs (`{ level: 'error', path: '/api/pay', status: 502, requestId }`).
- **Metrics:** Response latency (`p95`, `p99`), error rate, CPU/memory, Core Web Vitals (RUM).
- **Traces:** Distributed request timeline showing time spent in API → Auth → DB query (OpenTelemetry).

---
## Module 5: 3 Progressive Mini-Projects (Complete Runnable Code)

### Project 1: Personal Portfolio with Dark Mode & Contact Validation (Beginner)
**Goal:** Build a single-file responsive site using semantic HTML, CSS custom properties, `localStorage` theme persistence, and accessible form validation.

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Developer portfolio featuring projects and contact form." />
  <title>Alex Rivera — Web Developer</title>
  <style>
    :root { --bg: #f8fafc; --card: #ffffff; --text: #0f172a; --muted: #475569; --accent: #2563eb; }
    [data-theme="dark"] { --bg: #0f172a; --card: #1e293b; --text: #f8fafc; --muted: #94a3b8; --accent: #60a5fa; }
    * { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, sans-serif; background: var(--bg); color: var(--text); line-height: 1.6; }
    .wrap { max-width: 820px; margin: 0 auto; padding: 1.5rem; }
    nav { display: flex; justify-content: space-between; align-items: center; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 1rem; margin: 1.5rem 0; }
    .card { background: var(--card); padding: 1.25rem; border-radius: 14px; box-shadow: 0 4px 16px rgba(0,0,0,0.06); }
    input, textarea { width: 100%; padding: 0.7rem; border-radius: 8px; border: 1px solid #94a3b8; margin-top: 0.25rem; background: var(--bg); color: var(--text); }
    button { background: var(--accent); color: #fff; border: none; padding: 0.7rem 1.2rem; border-radius: 8px; cursor: pointer; font-weight: 600; }
    .err { color: #dc2626; font-size: 0.9rem; }
    .ok { color: #16a34a; font-size: 0.9rem; }
  </style>
</head>
<body>
  <div class="wrap">
    <nav>
      <strong>Alex Rivera</strong>
      <button id="theme-toggle" type="button">Toggle Theme</button>
    </nav>
    <header>
      <h1>Building fast, accessible websites.</h1>
      <p style="color: var(--muted)">Full-stack developer focused on clean UX and web performance.</p>
    </header>
    <section class="grid">
      <article class="card"><h2>Bookmark API</h2><p>Node + Express CRUD app with validation.</p></article>
      <article class="card"><h2>Live Polls</h2><p>Real-time voting powered by WebSockets.</p></article>
      <article class="card"><h2>Habit App</h2><p>Offline-first mobile tracker in Expo.</p></article>
    </section>
    <section class="card">
      <h2>Contact Me</h2>
      <form id="contact-form" novalidate>
        <label>Email <input id="email" type="email" required placeholder="you@example.com" /></label><br /><br />
        <label>Message <textarea id="msg" rows="3" required placeholder="Say hello..."></textarea></label><br /><br />
        <button type="submit">Send Message</button>
        <p id="status" role="status"></p>
      </form>
    </section>
  </div>
  <script>
    const root = document.documentElement;
    const saved = localStorage.getItem('theme');
    if (saved) root.dataset.theme = saved;
    document.getElementById('theme-toggle').addEventListener('click', () => {
      const next = root.dataset.theme === 'dark' ? 'light' : 'dark';
      root.dataset.theme = next;
      localStorage.setItem('theme', next);
    });
    document.getElementById('contact-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('msg').value.trim();
      const status = document.getElementById('status');
      if (!email.includes('@') || msg.length < 10) {
        status.className = 'err';
        status.textContent = 'Enter a valid email and at least 10 characters.';
        return;
      }
      status.className = 'ok';
      status.textContent = 'Thanks! Your message has been validated and queued.';
      e.target.reset();
    });
  </script>
</body>
</html>
```

### Project 2: Full-Stack Bookmark Manager (Express API + Frontend) (Intermediate)
**Goal:** Build a CRUD backend with URL validation, static serving, and safe DOM rendering (`textContent`, never `innerHTML` with user data!).

```javascript
// server.js (run: npm init -y && npm install express && node server.js)
import express from 'express';
const app = express();
app.use(express.json());

let bookmarks = [
  { id: 1, title: 'MDN Web Docs', url: 'https://developer.mozilla.org' },
];

function isValidHttpUrl(value) {
  try {
    const parsed = new URL(value);
    return parsed.protocol === 'http:' || parsed.protocol === 'https:';
  } catch {
    return false;
  }
}

app.get('/api/bookmarks', (_req, res) => res.json(bookmarks));

app.post('/api/bookmarks', (req, res) => {
  const title = String(req.body?.title ?? '').trim();
  const url = String(req.body?.url ?? '').trim();
  if (!title || !isValidHttpUrl(url)) {
    return res.status(400).json({ error: 'Provide a title and a valid http(s) URL.' });
  }
  const item = { id: Date.now(), title, url };
  bookmarks.unshift(item);
  res.status(201).json(item);
});

app.delete('/api/bookmarks/:id', (req, res) => {
  const id = Number(req.params.id);
  const before = bookmarks.length;
  bookmarks = bookmarks.filter((b) => b.id !== id);
  if (bookmarks.length === before) return res.status(404).json({ error: 'Not found' });
  res.status(204).end();
});

app.get('/', (_req, res) => {
  res.type('html').send(`<!doctype html>
  <html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Bookmarks</title></head>
  <body style="font-family:system-ui;max-width:600px;margin:2rem auto;padding:0 1rem">
    <h1>Saved Bookmarks</h1>
    <form id="f" style="display:flex;gap:8px;margin-bottom:1rem">
      <input id="t" placeholder="Title" required style="flex:1;padding:8px">
      <input id="u" placeholder="https://..." required style="flex:2;padding:8px">
      <button type="submit">Save</button>
    </form>
    <ul id="list" style="padding:0;list-style:none"></ul>
    <script>
      async function refresh() {
        const rows = await (await fetch('/api/bookmarks')).json();
        const list = document.getElementById('list');
        list.innerHTML = '';
        for (const r of rows) {
          const li = document.createElement('li');
          li.style.cssText = 'display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid #e2e8f0';
          const a = document.createElement('a');
          a.href = r.url; a.target = '_blank'; a.rel = 'noopener noreferrer';
          a.textContent = r.title; // Safe against XSS!
          const btn = document.createElement('button');
          btn.textContent = 'Delete';
          btn.onclick = async () => { await fetch('/api/bookmarks/' + r.id, { method: 'DELETE' }); refresh(); };
          li.append(a, btn); list.append(li);
        }
      }
      document.getElementById('f').onsubmit = async (e) => {
        e.preventDefault();
        const res = await fetch('/api/bookmarks', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ title: t.value, url: u.value })
        });
        if (res.ok) { e.target.reset(); refresh(); }
        else alert((await res.json()).error);
      };
      refresh();
    </script>
  </body></html>`);
});

app.listen(3000, () => console.log('Bookmark app: http://localhost:3000'));
```

### Project 3: Real-Time Live Polling App (WebSockets + PWA Ready) (Advanced)
**Goal:** Broadcast instant poll results to every open browser tab simultaneously using `ws` (Node WebSocket server).

```javascript
// poll-server.js (run: npm install express ws && node poll-server.js)
import http from 'node:http';
import express from 'express';
import { WebSocketServer } from 'ws';

const app = express();
const server = http.createServer(app);
const wss = new WebSocketServer({ server });

const votes = { TypeScript: 0, Python: 0, Go: 0 };

function broadcast() {
  const payload = JSON.stringify({ type: 'votes', votes });
  for (const client of wss.clients) {
    if (client.readyState === 1) client.send(payload);
  }
}

wss.on('connection', (ws) => {
  ws.send(JSON.stringify({ type: 'votes', votes }));
  ws.on('message', (raw) => {
    try {
      const msg = JSON.parse(String(raw));
      if (msg.type === 'vote' && Object.hasOwn(votes, msg.option)) {
        votes[msg.option] += 1;
        broadcast();
      }
    } catch {
      // Ignore malformed messages safely
    }
  });
});

app.get('/', (_req, res) => {
  res.type('html').send(`<!doctype html>
  <html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Live Poll</title></head>
  <body style="font-family:system-ui;max-width:480px;margin:3rem auto;padding:0 1rem">
    <h1>Favorite Backend Language?</h1>
    <div id="poll"></div>
    <script>
      const proto = location.protocol === 'https:' ? 'wss' : 'ws';
      const ws = new WebSocket(proto + '://' + location.host);
      ws.onmessage = (e) => {
        const { votes } = JSON.parse(e.data);
        const total = Object.values(votes).reduce((a, b) => a + b, 0) || 1;
        const container = document.getElementById('poll');
        container.innerHTML = '';
        for (const [opt, count] of Object.entries(votes)) {
          const pct = Math.round((count / total) * 100);
          const btn = document.createElement('button');
          btn.style.cssText = 'display:block;width:100%;margin:10px 0;padding:12px;text-align:left;cursor:pointer';
          btn.textContent = opt + ' — ' + count + ' votes (' + pct + '%)';
          btn.onclick = () => ws.send(JSON.stringify({ type: 'vote', option: opt }));
          container.append(btn);
        }
      };
    </script>
  </body></html>`);
});

server.listen(3001, () => console.log('Live poll: http://localhost:3001'));
```

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

### Exercise 1: Semantic Refactor
**Task:** Replace `<div class="nav"><div class="btn">Menu</div></div>` with accessible HTML.
**Solution:**
```html
<nav aria-label="Primary">
  <button type="button">Menu</button>
</nav>
```

### Exercise 2: Prevent Image Layout Shift (CLS)
**Task:** Write an `<img>` tag that reserves space before downloading.
**Solution:**
```html
<img src="/hero.avif" alt="Modern studio desk" width="1200" height="675" loading="eager" />
```

### Exercise 3: Safe DOM Text Rendering (XSS Defense)
**Task:** Fix `el.innerHTML = userInput;`.
**Solution:**
```javascript
el.textContent = userInput; // Always escapes HTML tags automatically
```

### Exercise 4: HTTP Status Code Matching
**Task:** Return the right status for (a) created user, (b) invalid JSON field, (c) not logged in, (d) logged in but not admin.
**Solution:** (a) `201 Created`, (b) `400 Bad Request`, (c) `401 Unauthorized`, (d) `403 Forbidden`.

### Exercise 5: Responsive Auto-Fit Grid
**Task:** Create a CSS Grid that stacks into 1 column on mobile and fits as many 240px+ cards per row as space allows on desktop — without media queries.
**Solution:**
```css
.cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1rem; }
```

### Exercise 6: Fetch with Error Handling
**Task:** Fix `const data = await fetch('/api/items').then(r => r.json());` so HTTP 500 throws clearly.
**Solution:**
```javascript
async function getItems() {
  const res = await fetch('/api/items');
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}
```

### Exercise 7: Cache-Control Header for Hashed Assets
**Task:** What header should `main.9c2f1a.js` send?
**Solution:** `Cache-Control: public, max-age=31536000, immutable`.

### Exercise 8: Secure Cookie Flags
**Task:** Write cookie flags for a production session cookie.
**Solution:** `Set-Cookie: sid=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400`.

### Exercise 9: Parameterized SQL Query
**Task:** Rewrite `` `SELECT * FROM users WHERE email = '${email}'` `` safely.
**Solution:** `await db.query('SELECT id, name, email FROM users WHERE email = $1', [email]);`

### Exercise 10: Git Undo Last Commit (Keep Files!)
**Task:** Undo your most recent local commit message without losing your edited files.
**Solution:** `git reset --soft HEAD~1`

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### Top 8 Beginner Mistakes (and How to Avoid Them)
1. **Using `<div onclick>` instead of `<button>`** → Breaks keyboard navigation and screen readers.
2. **Hardcoding secrets in frontend JS** → Anything shipped to the browser is public; keep secrets on the server inside `.env`.
3. **Committing `.env` or `node_modules/` to Git** → Always add both to `.gitignore` on day 1.
4. **Trusting client-side validation alone** → Always re-validate inputs and permissions on the backend!
5. **Rendering untrusted input with `innerHTML`** → Invites XSS attacks; use `textContent` or framework auto-escaping.
6. **Forgetting `<meta name="viewport">`** → Causes mobile browsers to shrink your site to tiny desktop text.
7. **Skipping `alt` text and `width`/`height` on images** → Hurts both accessibility and Core Web Vitals (`CLS`).
8. **Ignoring `res.ok` in `fetch()`** → `fetch()` only rejects on *network* failure, **not** on `404` or `500` responses!

### Self-Assessment Mastery Checklist
Check off each item only when you can explain or build it **from scratch**:
- [ ] Write semantic HTML5, responsive mobile-first CSS (Flexbox + Grid), and clean DOM JavaScript.
- [ ] Trace DNS → TCP/TLS → HTTP → DOM/CSSOM/Layout/Paint step by step.
- [ ] Use Git (`init`, `add`, `commit`, `branch`, `push`, PR) and deploy a live HTTPS site.
- [ ] Build a REST API in Node/Express with validation, proper status codes, and parameterized DB queries.
- [ ] Compare Sessions, JWT, and OAuth 2.0 + PKCE and explain secure cookie flags.
- [ ] Configure CORS safely and apply OWASP defenses (XSS, SQLi, IDOR, CSRF, CSP headers).
- [ ] Improve SEO and diagnose `LCP`, `INP`, and `CLS` in Chrome DevTools / Lighthouse.
- [ ] Explain HTTP/2 vs HTTP/3, CDNs/Edge computing, and Service Worker caching.
- [ ] Build a real-time feature using WebSockets or Server-Sent Events.
- [ ] Write automated tests with Vitest + Playwright and wire a GitHub Actions CI pipeline.

---
*End of Website Development Learning Guide. Next recommended step: deploy Project 2 or Project 3 to a live URL with CI checks, Lighthouse 95+ scores, and a PostgreSQL database!*

---

## Appendix: Quick Reference Cheat Sheet

### Essential Security & Performance HTTP Headers

| Header | Recommended Value | Purpose |
| :--- | :--- | :--- |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Forces HTTPS on all future visits |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME-type confusion attacks |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Limits leaked URL info across origins |
| `Content-Security-Policy` | `default-src 'self'` (tighten per app) | Mitigates XSS & unauthorized scripts |
| `Cache-Control` (assets) | `public, max-age=31536000, immutable` | Long-term browser & CDN caching |
| `Cache-Control` (API) | `private, no-store` | Prevents caching sensitive user data |

### Browser DevTools Debugging Checklist
- **Elements / Styles:** Inspect computed box model, Flexbox/Grid overlays, and responsive breakpoints.
- **Console:** Check uncaught JS exceptions, hydration warnings, and CSP violations.
- **Network:** Filter by `Fetch/XHR`, inspect status codes, request/response headers, payloads, and `TTFB`.
- **Application:** Inspect cookies (`HttpOnly`/`Secure`/`SameSite`), `localStorage`, and Service Worker status.
- **Lighthouse / Performance:** Measure `LCP`, `INP`, `CLS`, accessibility contrast, and SEO metadata.

### Deployment & Pre-Launch Sanity Check
- [ ] Custom domain connected with valid HTTPS/TLS certificate and HTTP→HTTPS redirect.
- [ ] Environment secrets stored in host settings (zero secrets in client bundle or Git history).
- [ ] 404/error page styled with a working link back to `/`.
- [ ] `robots.txt`, `sitemap.xml`, favicon, and Open Graph preview tags tested.
- [ ] Basic uptime monitoring and error tracking enabled before announcing launch.
