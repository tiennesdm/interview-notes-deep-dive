# The Complete Node.js Learning Guide: Beginner → Mastery

> **Format:** Step-by-Step Textbook & Hands-On Course (not a Q&A interview dump)  
> **Target Runtime:** Node.js **22 LTS** / **24 LTS** (ES Modules, modern built-ins)  
> **Goal:** Take you from writing your very first line of server-side JavaScript to building, securing, testing, profiling, and Dockerizing production-grade backend services.

---

## Course Overview

**Node.js** lets you run JavaScript outside the browser — on servers, developer machines, CLIs, and cloud containers. Built on Google's **V8 JavaScript engine** and the **libuv** asynchronous I/O library, Node.js excels at fast, I/O-heavy applications: REST APIs, real-time chat servers, webhooks, streaming pipelines, BFFs (Backends for Frontends), and developer tooling.

### Prerequisites
- Basic familiarity with JavaScript syntax (`let`/`const`, functions, objects, arrays, loops).
- Comfort opening a terminal/command prompt and running basic commands (`cd`, `ls`/`dir`).
- A code editor such as **VS Code**.
- Zero backend or database experience required — we build every mental model from scratch.

### Recommended 8-Week Study Timeline

| Week | Module | Daily Focus (45–60 min/day) | Deliverable |
|------|--------|-----------------------------|-------------|
| Week 1 | Module 1: Absolute Beginner | Install Node, ESM vs CommonJS, `npm`, globals | Run CLI scripts with `--watch` |
| Week 2 | Module 2: Core Foundations | `fs`, `path`, `events`, async/await, raw `http` | Build a zero-dependency HTTP server |
| Week 3 | Module 2 (cont.) | Express 5 & Fastify REST APIs | Working CRUD API with JSON |
| Week 4 | Module 3: Intermediate Builder | Middleware, Zod validation, Postgres/Prisma | Persistent validated API |
| Week 5 | Module 3 (cont.) | Auth (JWT/sessions), Streams, testing, logging | Tested, authenticated service |
| Week 6 | Module 4: Advanced Mastery | Event Loop, Worker Threads, backpressure, V8 perf | Profiled CPU/stream workload |
| Week 7 | Module 4 (cont.) | Graceful shutdown, security, Docker, observability | Production-ready container |
| Week 8 | Modules 5–7 | 3 Mini-Projects + 10 Exercises + Checklist | Portfolio-ready Node.js repo |

### Learning Objectives
By the end of this guide, you will be able to:
1. Install, manage, and configure modern Node.js (22/24 LTS) projects with ES Modules and `npm`.
2. Read/write files, handle events, manage asynchronous flows, and build raw HTTP and Express/Fastify APIs.
3. Architect maintainable backend APIs with middleware, Zod validation, PostgreSQL/Prisma, authentication, streams, structured logging, and automated tests.
4. Explain and debug the Node.js Event Loop, Worker Threads, backpressure, memory leaks, graceful shutdown, security hardening, and Docker deployment.
5. Complete 3 progressive real-world mini-projects and 10 hands-on coding exercises independently.

---

## Full Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
  - [1.1 What Is Node.js? (The Restaurant Kitchen Analogy)](#11-what-is-nodejs-the-restaurant-kitchen-analogy)
  - [1.2 Installing Node.js 22/24 LTS](#12-installing-nodejs-2224-lts)
  - [1.3 Your First Program — Line by Line](#13-your-first-program--line-by-line)
  - [1.4 Modules: CommonJS vs ES Modules (ESM)](#14-modules-commonjs-vs-es-modules-esm)
  - [1.5 `npm`, `package.json`, Scripts & Semantic Versioning](#15-npm-packagejson-scripts--semantic-versioning)
  - [1.6 Essential Built-In Globals](#16-essential-built-in-globals)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - [2.1 Working with Files (`node:fs`)](#21-working-with-files-nodefs)
  - [2.2 Cross-Platform File Paths (`node:path`)](#22-cross-platform-file-paths-nodepath)
  - [2.3 Event-Driven Architecture (`node:events`)](#23-event-driven-architecture-nodeevents)
  - [2.4 Asynchronous JavaScript: Callbacks → Promises → `async/await`](#24-asynchronous-javascript-callbacks--promises--asyncawait)
  - [2.5 Your First Raw HTTP Server (`node:http`)](#25-your-first-raw-http-server-nodehttp)
  - [2.6 REST APIs with Express 5 (and Fastify Comparison)](#26-rest-apis-with-express-5-and-fastify-comparison)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
  - [3.1 Middleware Pipelines](#31-middleware-pipelines)
  - [3.2 Runtime Input Validation with Zod](#32-runtime-input-validation-with-zod)
  - [3.3 Database Access: PostgreSQL (`pg`) & Prisma ORM](#33-database-access-postgresql-pg--prisma-orm)
  - [3.4 Authentication & Authorization (Passwords, JWT, Sessions)](#34-authentication--authorization-passwords-jwt-sessions)
  - [3.5 Streams & Buffers](#35-streams--buffers)
  - [3.6 Automated Testing (`node:test` & Vitest)](#36-automated-testing-nodetest--vitest)
  - [3.7 Centralized Error Handling](#37-centralized-error-handling)
  - [3.8 Structured Logging (`pino`)](#38-structured-logging-pino)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
  - [4.1 The Event Loop & libuv Deep Dive](#41-the-event-loop--libuv-deep-dive)
  - [4.2 Worker Threads, Cluster & Child Processes](#42-worker-threads-cluster--child-processes)
  - [4.3 Backpressure & Stream Reliability](#43-backpressure--stream-reliability)
  - [4.4 V8 Performance & Memory Leak Hunting](#44-v8-performance--memory-leak-hunting)
  - [4.5 Graceful Shutdown](#45-graceful-shutdown)
  - [4.6 Security & Rate Limiting](#46-security--rate-limiting)
  - [4.7 Dockerizing Node.js & Observability](#47-dockerizing-nodejs--observability)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 What Is Node.js? (The Restaurant Kitchen Analogy)

In a traditional multi-threaded server, **each customer gets their own waiter**. If a customer asks for a steak that takes 15 minutes to cook, that waiter stands around doing nothing until the steak is ready. If 1,000 customers arrive, you need 1,000 waiters — expensive in memory and coordination.

**Node.js uses one super-fast waiter** (the single JavaScript main thread):
1. Take Order #1 (HTTP request) → hand ticket to the kitchen (**libuv / OS I/O**).
2. Don't stand around! Immediately take Order #2 → hand ticket to the kitchen.
3. When the kitchen rings the bell (**callback / Promise resolves**), deliver Order #1 to Table 1.

```text
  Incoming Requests          Single Main Thread (V8)           OS / libuv Pool
  ─────────────────          ───────────────────────           ───────────────
  GET /users    ──────►  [ Event Loop & JS Call Stack ] ───►  Database Query
  GET /orders   ──────►  [   Never blocks on I/O!     ] ───►  File System Read
  POST /login   ──────►  [   Picks up ready results   ] ───►  Network / Crypto
```

**Key Mental Model:**
- **Great for:** I/O-bound workloads (APIs, DB queries, file/network streaming, WebSockets).
- **Be careful with:** Heavy CPU-bound math (image resizing, massive JSON loops, ML) directly on the main thread — that blocks the waiter! Later in Module 4 we solve this with Worker Threads.

---

### 1.2 Installing Node.js 22/24 LTS

Never install Node blindly from a random installer if you might work on multiple projects. Use a **version manager** (`nvm` on macOS/Linux, `nvm-windows` or `fnm` cross-platform).

```bash
# Option A: macOS / Linux using nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
nvm install 22          # Installs latest Node 22 LTS (or use 24 for Node 24 LTS)
nvm use 22
nvm alias default 22

# Option B: Fast cross-platform alternative (fnm)
# macOS: brew install fnm | Windows: winget install Schniz.fnm
fnm install --lts
fnm use lts-latest

# Verify installation
node -v
npm -v
```

**Expected Output:**
```text
v22.14.0
10.9.2
```

> **Tip:** Node 22+ includes built-in `--watch` (no `nodemon` needed), native `fetch()`, native `node:test` test runner, and built-in `--env-file=.env` support!

---

### 1.3 Your First Program — Line by Line

Create a folder and a file named `hello.js`:

```bash
mkdir learn-node && cd learn-node
```

```javascript
// hello.js
// 1. Define a constant string variable
const learner = "Maya";

// 2. Define a small pure function that formats a greeting
function greet(name) {
  const hour = new Date().getHours();
  const timeOfDay = hour < 12 ? "morning" : hour < 18 ? "afternoon" : "evening";
  return `Good ${timeOfDay}, ${name}! Welcome to Node.js ${process.version}.`;
}

// 3. Read an optional command-line argument (process.argv[0] = node, [1] = script)
const targetName = process.argv[2] ?? learner;

// 4. Print the message to standard output (stdout)
console.log(greet(targetName));
```

Run it from your terminal:

```bash
node hello.js
node hello.js Arjun
```

**Expected Output:**
```text
Good afternoon, Maya! Welcome to Node.js v22.14.0.
Good afternoon, Arjun! Welcome to Node.js v22.14.0.
```

**What just happened line-by-line?**
- `process.version` is a built-in global object giving metadata about the running Node process.
- `process.argv` is an array of CLI arguments: `[nodeBinaryPath, scriptPath, ...yourArgs]`.
- `??` (nullish coalescing) falls back to `learner` only when `process.argv[2]` is `undefined` or `null`.
- Run `node --watch hello.js` while editing to auto-restart on save.

---

### 1.4 Modules: CommonJS vs ES Modules (ESM)

Node.js supports two module systems:
- **CommonJS (CJS):** The historic Node format (`require()` / `module.exports`). Still seen in older repos.
- **ES Modules (ESM):** The modern JavaScript standard (`import` / `export`). **Use this for all new projects.**

Enable ESM by adding `"type": "module"` to `package.json`:

```json
{
  "name": "learn-node",
  "version": "1.0.0",
  "type": "module"
}
```

```javascript
// math.js — Named and default exports (ESM)
export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export default function multiply(a, b) {
  return a * b;
}
```

```javascript
// app.js — Importing local and built-in modules
import multiply, { add, PI } from "./math.js"; // Extension (.js) is REQUIRED in ESM!
import { readFile } from "node:fs/promises";   // Always use the "node:" prefix

console.log(add(2, 3));       // 5
console.log(multiply(4, 5));  // 20
console.log(PI.toFixed(2));   // 3.14
```

**Expected Output:**
```text
5
20
3.14
```

| Feature | CommonJS (`CJS`) | ES Modules (`ESM`) |
|---------|------------------|--------------------|
| Import syntax | `const fs = require("node:fs")` | `import fs from "node:fs"` |
| Export syntax | `module.exports = { add }` | `export { add }` |
| File extension required? | Optional | **Yes** (`./math.js`) |
| Top-level `await` | Not supported | **Supported** |
| Standard JS (Browser + Node) | No (Node-only) | Yes |

> **Beginner Gotcha:** Forgetting `.js` on relative imports in ESM causes `ERR_MODULE_NOT_FOUND`. Always write `import { x } from "./utils.js"`, never `"./utils"`.

---

### 1.5 `npm`, `package.json`, Scripts & Semantic Versioning

`npm` (Node Package Manager) installs reusable libraries from the npm registry and manages project commands.

```bash
npm init -y                 # Creates a default package.json
npm install express         # Adds runtime dependency (saved in "dependencies")
npm install -D vitest       # Adds dev-only dependency (saved in "devDependencies")
```

A clean `package.json` looks like this:

```json
{
  "name": "task-api",
  "version": "1.0.0",
  "type": "module",
  "engines": {
    "node": ">=22.0.0"
  },
  "scripts": {
    "dev": "node --watch --env-file=.env src/server.js",
    "start": "node src/server.js",
    "test": "node --test"
  },
  "dependencies": {
    "express": "^5.1.0",
    "zod": "^3.24.0"
  },
  "devDependencies": {
    "vitest": "^3.0.0"
  }
}
```

**Semantic Versioning (`MAJOR.MINOR.PATCH`):**
- `5.1.0`: `5` = breaking changes, `1` = new backwards-compatible features, `0` = bug fixes.
- `^5.1.0` (caret): allows updates up to `<6.0.0` (default).
- `~5.1.0` (tilde): allows patch updates only (`<5.2.0`).
- **Always commit `package-lock.json`**, and **never commit `node_modules/`** (add it to `.gitignore`).
- In CI/CD, use `npm ci` instead of `npm install` for reproducible installs straight from the lockfile.

---

### 1.6 Essential Built-In Globals

In Node.js there is no `window` or `document` (there is no browser DOM). Instead you get:

```javascript
// globals-demo.js
console.log("Current PID:", process.pid);
console.log("Working directory:", process.cwd());
console.log("Script folder (Node 20.11+):", import.meta.dirname);
console.log("Script file (Node 20.11+):", import.meta.filename);
console.log("NODE_ENV:", process.env.NODE_ENV ?? "development");

// globalThis works in both Node.js and browsers
globalThis.appStartedAt = new Date().toISOString();
console.log("Started at:", globalThis.appStartedAt);
```

---

## Module 2: Core Foundations

### 2.1 Working with Files (`node:fs`)

Always prefer `node:fs/promises` (`async/await`) for server code. Avoid `*Sync` methods inside request handlers because they freeze the entire Event Loop until the disk finishes!

```javascript
// fs-demo.js
import { mkdir, writeFile, readFile, readdir, stat } from "node:fs/promises";
import path from "node:path";

const dir = path.join(import.meta.dirname, "data");
const filePath = path.join(dir, "notes.txt");

async function main() {
  // 1. Create folder safely (no error if it already exists)
  await mkdir(dir, { recursive: true });

  // 2. Write UTF-8 text to disk
  await writeFile(filePath, "Line 1: Learn Node.js\nLine 2: Build APIs\n", "utf8");

  // 3. Read file contents back as a string
  const content = await readFile(filePath, "utf8");
  console.log("--- File Content ---\n" + content);

  // 4. Inspect file metadata
  const info = await stat(filePath);
  console.log(`Size: ${info.size} bytes | Is file: ${info.isFile()}`);

  // 5. List files inside directory
  const entries = await readdir(dir);
  console.log("Directory entries:", entries);
}

main().catch((err) => {
  console.error("File operation failed:", err.message);
  process.exit(1);
});
```

**Expected Output:**
```text
--- File Content ---
Line 1: Learn Node.js
Line 2: Build APIs

Size: 41 bytes | Is file: true
Directory entries: [ 'notes.txt' ]
```

---

### 2.2 Cross-Platform File Paths (`node:path`)

Never glue paths together with string concatenation like `dir + "/" + file` — Windows uses `\`, macOS/Linux use `/`. Use `node:path`:

```javascript
import path from "node:path";

const full = path.join("uploads", "2026", "report.pdf");
const abs = path.resolve("uploads", "2026", "report.pdf");

console.log("Joined:", full);                    // uploads/2026/report.pdf (or \ on Windows)
console.log("Resolved:", abs);                   // /abs/path/to/uploads/2026/report.pdf
console.log("Base name:", path.basename(full));  // report.pdf
console.log("Extension:", path.extname(full));   // .pdf
console.log("Directory:", path.dirname(full));   // uploads/2026
console.log("Parsed:", path.parse(full));
// { root: '', dir: 'uploads/2026', base: 'report.pdf', ext: '.pdf', name: 'report' }
```

---

### 2.3 Event-Driven Architecture (`node:events`)

Much of Node.js (HTTP servers, streams, sockets) is built on the **Observer / Publish-Subscribe pattern** via `EventEmitter`. Analogy: a YouTube channel (`emit`) notifies all subscribers (`on`) whenever a new video drops.

```javascript
// events-demo.js
import { EventEmitter } from "node:events";

class OrderService extends EventEmitter {
  placeOrder(orderId, amount) {
    console.log(`Order ${orderId} saved ($${amount}).`);
    this.emit("order:placed", { orderId, amount, at: Date.now() });
  }
}

const orders = new OrderService();

// Multiple independent listeners react without coupling to OrderService
orders.on("order:placed", (evt) => {
  console.log(`[Email] Sending receipt for ${evt.orderId}`);
});

orders.once("order:placed", (evt) => {
  console.log(`[Analytics] First order milestone hit: ${evt.orderId}`);
});

// Always handle 'error' events, or Node crashes on uncaught errors!
orders.on("error", (err) => {
  console.error("[Order Error]", err.message);
});

orders.placeOrder("ORD-101", 49);
orders.placeOrder("ORD-102", 89);
```

**Expected Output:**
```text
Order ORD-101 saved ($49).
[Email] Sending receipt for ORD-101
[Analytics] First order milestone hit: ORD-101
Order ORD-102 saved ($89).
[Email] Sending receipt for ORD-102
```

Notice `once` fired only for `ORD-101`.

---

### 2.4 Asynchronous JavaScript: Callbacks → Promises → `async/await`

Understanding the evolution helps you read *both* legacy and modern Node codebases:

```javascript
// 1. Classic Error-First Callback (legacy style — avoid nesting these!)
import fs from "node:fs";
fs.readFile("package.json", "utf8", (err, data) => {
  if (err) return console.error(err);
  console.log("Callback bytes:", data.length);
});

// 2. Promises (chainable, avoids "callback hell")
import { readFile } from "node:fs/promises";
readFile("package.json", "utf8")
  .then((data) => console.log("Promise bytes:", data.length))
  .catch((err) => console.error(err));

// 3. Modern async/await (reads like synchronous code, still non-blocking!)
async function loadConfig() {
  try {
    const raw = await readFile("package.json", "utf8");
    return JSON.parse(raw);
  } catch (err) {
    console.error("Failed to read config:", err.message);
    return null;
  }
}

// 4. Run independent async tasks IN PARALLEL (do NOT await sequentially!)
async function fetchDashboard() {
  const [pkg, envInfo] = await Promise.all([
    readFile("package.json", "utf8"),
    Promise.resolve({ node: process.version }),
  ]);
  return { pkgBytes: pkg.length, envInfo };
}

console.log(await fetchDashboard());
```

> **Performance Rule:** If two `await` calls don't depend on each other, wrap them in `Promise.all([...])`. Use `Promise.allSettled([...])` when you want partial results even if one task fails.

---

### 2.5 Your First Raw HTTP Server (`node:http`)

Before reaching for a framework, see how Node actually handles HTTP underneath:

```javascript
// raw-server.js
import http from "node:http";

const PORT = Number(process.env.PORT ?? 3000);

const server = http.createServer((req, res) => {
  const url = new URL(req.url, `http://${req.headers.host}`);

  if (req.method === "GET" && url.pathname === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    return res.end(JSON.stringify({ status: "ok", uptime: process.uptime() }));
  }

  if (req.method === "GET" && url.pathname === "/greet") {
    const name = url.searchParams.get("name") ?? "world";
    res.writeHead(200, { "Content-Type": "text/plain; charset=utf-8" });
    return res.end(`Hello, ${name}!\n`);
  }

  res.writeHead(404, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ error: "Not Found" }));
});

server.listen(PORT, () => {
  console.log(`Raw HTTP server listening on http://localhost:${PORT}`);
});
```

Test it in a second terminal:
```bash
curl http://localhost:3000/health
curl "http://localhost:3000/greet?name=Maya"
```

---

### 2.6 REST APIs with Express 5 (and Fastify Comparison)

Raw `node:http` gets repetitive fast when you need route parameters (`/books/:id`), JSON body parsing, validation, and middleware. **Express 5** is the classic choice (note: Express 5 natively forwards rejected Promises from `async` handlers to error middleware!).

```javascript
// express-api.js  (npm install express)
import express from "express";

const app = express();
app.use(express.json()); // Built-in middleware: parses JSON request bodies

let nextId = 3;
const books = [
  { id: 1, title: "Clean Code", author: "Robert C. Martin" },
  { id: 2, title: "Designing Data-Intensive Applications", author: "Martin Kleppmann" },
];

// GET /api/books — list all
app.get("/api/books", (req, res) => {
  res.json(books);
});

// GET /api/books/:id — fetch one
app.get("/api/books/:id", (req, res) => {
  const book = books.find((b) => b.id === Number(req.params.id));
  if (!book) return res.status(404).json({ error: "Book not found" });
  res.json(book);
});

// POST /api/books — create
app.post("/api/books", (req, res) => {
  const { title, author } = req.body ?? {};
  if (!title || !author) {
    return res.status(400).json({ error: "title and author are required" });
  }
  const book = { id: nextId++, title, author };
  books.push(book);
  res.status(201).json(book);
});

// DELETE /api/books/:id — remove
app.delete("/api/books/:id", (req, res) => {
  const idx = books.findIndex((b) => b.id === Number(req.params.id));
  if (idx === -1) return res.status(404).json({ error: "Book not found" });
  books.splice(idx, 1);
  res.status(204).send();
});

app.listen(3000, () => console.log("Express API on http://localhost:3000"));
```

**Fastify Alternative (higher throughput, schema-first):**
```javascript
// fastify-api.js  (npm install fastify)
import Fastify from "fastify";
const fastify = Fastify({ logger: true });

fastify.get("/health", async () => ({ status: "ok" }));
await fastify.listen({ port: 3000 });
```

---

## Module 3: Intermediate Builder Level

### 3.1 Middleware Pipelines

Think of **middleware** like airport security checkpoints: every HTTP request passes through a chain of functions (`(req, res, next)`) before reaching your route handler — and responses flow back out through the same layers.

```text
  Request ──► [ Request ID ] ──► [ Logger ] ──► [ Auth ] ──► [ Route Handler ]
  Response ◄─ [  Headers   ] ◄── [ Timer  ] ◄── [ JSON ] ◄── [   res.json()  ]
```

```javascript
// middleware.js
import crypto from "node:crypto";

export function requestLogger(req, res, next) {
  const id = crypto.randomUUID().slice(0, 8);
  const start = performance.now();
  req.id = id;
  res.setHeader("X-Request-Id", id);

  res.on("finish", () => {
    const ms = (performance.now() - start).toFixed(1);
    console.log(`[${id}] ${req.method} ${req.originalUrl} -> ${res.statusCode} (${ms}ms)`);
  });

  next(); // Hand control to the next middleware or route handler
}
```

> **Rule:** Every middleware must either call `next()` **or** send a response (`res.json(...)`). Doing neither hangs the client forever!

---

### 3.2 Runtime Input Validation with Zod

Never trust `req.body`, `req.query`, or `req.params` — users (and attackers) can send wrong types, missing fields, or huge payloads. **Zod** validates data at runtime with clean error messages.

```javascript
// validate.js  (npm install zod)
import { z } from "zod";

export const createUserSchema = z.object({
  name: z.string().trim().min(2).max(80),
  email: z.string().email().toLowerCase(),
  role: z.enum(["member", "admin"]).default("member"),
});

export function validateBody(schema) {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);
    if (!result.success) {
      return res.status(400).json({
        error: "Validation failed",
        details: result.error.flatten().fieldErrors,
      });
    }
    req.body = result.data; // Replace with parsed, trimmed, typed data!
    next();
  };
}
```

Usage:
```javascript
app.post("/api/users", validateBody(createUserSchema), (req, res) => {
  res.status(201).json({ created: req.body });
});
```

---

### 3.3 Database Access: PostgreSQL (`pg`) & Prisma ORM

**Option A: Parameterized SQL with `pg` (full SQL control, zero SQL injection):**

```javascript
// db.js  (npm install pg)
import pg from "pg";

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,                // Reuse up to 10 connections
  idleTimeoutMillis: 30_000,
});

export async function findUserByEmail(email) {
  // ALWAYS use $1 placeholders — NEVER interpolate strings into SQL!
  const { rows } = await pool.query(
    "SELECT id, name, email, role FROM users WHERE email = $1",
    [email]
  );
  return rows[0] ?? null;
}
```

**Option B: Prisma ORM (typed schema + migrations + clean CRUD):**

```prisma
// prisma/schema.prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  createdAt DateTime @default(now())
}
```

```javascript
// Using Prisma Client
import { PrismaClient } from "@prisma/client";
const prisma = new PrismaClient();

const user = await prisma.user.create({
  data: { name: "Maya", email: "maya@example.com" },
});
const all = await prisma.user.findMany({ orderBy: { createdAt: "desc" } });
console.log(user.id, all.length);
```

---

### 3.4 Authentication & Authorization (Passwords, JWT, Sessions)

- **Authentication:** *Who are you?* (Verify email/password, issue session or token.)
- **Authorization:** *What are you allowed to do?* (Check role/ownership before acting.)

**1. Never store plaintext passwords — hash with built-in `crypto.scrypt`:**
```javascript
// password.js
import crypto from "node:crypto";
import { promisify } from "node:util";

const scrypt = promisify(crypto.scrypt);

export async function hashPassword(password) {
  const salt = crypto.randomBytes(16).toString("hex");
  const key = await scrypt(password, salt, 64);
  return `${salt}:${key.toString("hex")}`;
}

export async function verifyPassword(password, stored) {
  const [salt, expectedHex] = stored.split(":");
  const key = await scrypt(password, salt, 64);
  const expected = Buffer.from(expectedHex, "hex");
  // timingSafeEqual prevents timing side-channel attacks
  return crypto.timingSafeEqual(key, expected);
}
```

**2. Stateless JWT Verification Middleware (`npm install jsonwebtoken`):**
```javascript
// auth-middleware.js
import jwt from "jsonwebtoken";

const JWT_SECRET = process.env.JWT_SECRET;

export function signAccessToken(user) {
  return jwt.sign({ sub: user.id, role: user.role }, JWT_SECRET, {
    expiresIn: "15m", // Keep access tokens short-lived!
  });
}

export function requireAuth(req, res, next) {
  const header = req.headers.authorization;
  if (!header?.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Missing bearer token" });
  }
  try {
    req.user = jwt.verify(header.slice(7), JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: "Invalid or expired token" });
  }
}

export function requireRole(role) {
  return (req, res, next) => {
    if (req.user?.role !== role) {
      return res.status(403).json({ error: "Forbidden" });
    }
    next();
  };
}
```

| Strategy | Best For | Key Tradeoff |
|----------|----------|--------------|
| **Sessions (Cookie + Redis/DB)** | Traditional web apps, instant logout/revocation | Requires shared session store |
| **JWT (Short-lived + Refresh)** | Stateless APIs, mobile clients, microservices | Harder to revoke before expiry |

---

### 3.5 Streams & Buffers

Loading a 2 GB file with `fs.readFile()` crashes your process with *Out Of Memory*. **Streams** process data chunk-by-chunk (constant low memory, e.g., ~64 KB at a time).

```javascript
// stream-gzip.js
import { createReadStream, createWriteStream } from "node:fs";
import { createGzip } from "node:zlib";
import { pipeline } from "node:stream/promises";

// Safely compresses a huge file without loading it all into RAM
await pipeline(
  createReadStream("large.log"),
  createGzip(),
  createWriteStream("large.log.gz")
);
console.log("Compression complete!");
```

**Working with `Buffer` (raw binary bytes):**
```javascript
const buf = Buffer.from("Node.js", "utf8");
console.log(buf.length);            // 7 bytes
console.log(buf.toString("base64")); // Tm9kZS5qcw==
```

---

### 3.6 Automated Testing (`node:test` & Vitest)

Node 22+ ships with a fast, zero-dependency test runner (`node:test` + `node:assert/strict`).

```javascript
// math.test.js
import { describe, it } from "node:test";
import assert from "node:assert/strict";
import { add } from "./math.js";

describe("add()", () => {
  it("adds positive numbers", () => {
    assert.equal(add(2, 3), 5);
  });

  it("handles negative numbers", () => {
    assert.equal(add(-4, 1), -3);
  });
});
```

Run it:
```bash
node --test
```

**Expected Output:**
```text
▶ add()
  ✔ adds positive numbers (0.4ms)
  ✔ handles negative numbers (0.1ms)
✔ add() (1.2ms)
ℹ tests 2 | pass 2 | fail 0
```

> **Vitest** uses a nearly identical API (`describe`, `it`, `expect`) and adds watch UI, mocking helpers, and great TypeScript support (`npx vitest`).

---

### 3.7 Centralized Error Handling

Define a small `AppError` class for **operational errors** (expected errors like 404, 400, 409) and handle everything in **one** Express error middleware (must have 4 arguments: `err, req, res, next`).

```javascript
// errors.js
export class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
  }
}

export function errorHandler(err, req, res, _next) {
  const status = err.isOperational ? err.statusCode : 500;
  if (status >= 500) {
    console.error(`[${req.id ?? "n/a"}] Unexpected error:`, err);
  }
  res.status(status).json({
    error: status >= 500 ? "Internal Server Error" : err.message,
    requestId: req.id,
  });
}
```

---

### 3.8 Structured Logging (`pino`)

`console.log` is fine for learning, but production services emit **structured JSON logs** so tools like Datadog, CloudWatch, or Grafana Loki can search and alert on fields.

```javascript
// logger.js  (npm install pino)
import pino from "pino";

export const logger = pino({
  level: process.env.LOG_LEVEL ?? "info",
  redact: ["req.headers.authorization", "password", "token"], // Never log secrets!
});

logger.info({ port: 3000, env: "production" }, "Server started");
// Output: {"level":30,"time":1730000000000,"port":3000,"env":"production","msg":"Server started"}
```

---

## Module 4: Advanced Mastery

### 4.1 The Event Loop & libuv Deep Dive

Node.js runs your JavaScript on one thread, orchestrated by **libuv's Event Loop** phases:

```text
   ┌──────────────────────────────────────────────────────────┐
   │ 1. timers          (setTimeout / setInterval callbacks)  │
   │ 2. pending         (deferred OS/system callbacks)        │
   │ 3. poll            (I/O callbacks: DB, fs, HTTP sockets) │
   │ 4. check           (setImmediate callbacks)              │
   │ 5. close callbacks (socket.on('close'), cleanup)         │
   └──────────────────────────────────────────────────────────┘
          ▲                                         │
          └── Between EVERY phase: microtasks run ◄─┘
              1st: process.nextTick()
              2nd: Promise.then / queueMicrotask()
```

Trace this classic execution order:
```javascript
console.log("1: sync start");
setTimeout(() => console.log("5: setTimeout"), 0);
setImmediate(() => console.log("6: setImmediate"));
Promise.resolve().then(() => console.log("4: Promise microtask"));
process.nextTick(() => console.log("3: nextTick microtask"));
console.log("2: sync end");
```

**Output:**
```text
1: sync start
2: sync end
3: nextTick microtask
4: Promise microtask
5: setTimeout
6: setImmediate
```

---

### 4.2 Worker Threads, Cluster & Child Processes

| Tool | Use Case | Memory Model |
|------|----------|--------------|
| **Async I/O (default)** | HTTP calls, DB queries, file reads | Same thread (libuv handles I/O) |
| **`node:worker_threads`** | Heavy CPU math (crypto, image/CSV parsing) | Separate JS thread, shared process |
| **`node:cluster`** | Scale HTTP server across all CPU cores | Multiple forked Node processes |
| **`node:child_process`** | Run external CLI binaries (`ffmpeg`, Python) | Separate OS process |

```javascript
// worker-demo.js
import { Worker, isMainThread, parentPort, workerData } from "node:worker_threads";

if (isMainThread) {
  const worker = new Worker(new URL(import.meta.url), {
    workerData: { limit: 50_000_000 },
  });
  worker.on("message", (sum) => console.log("Heavy sum from worker:", sum));
  worker.on("error", (err) => console.error("Worker error:", err));
  console.log("Main thread stays completely responsive!");
} else {
  let sum = 0;
  for (let i = 0; i < workerData.limit; i++) sum += i;
  parentPort.postMessage(sum);
}
```

---

### 4.3 Backpressure & Stream Reliability

**Backpressure** happens when a fast producer (e.g., reading a local SSD) pushes data faster than a slow consumer (e.g., a mobile client over 3G) can write it. Without backpressure, unread chunks pile up in RAM until Node crashes!

- Low-level fix: respect the boolean returned by `writable.write(chunk)` — if `false`, pause reading until the `'drain'` event fires.
- High-level best practice: **always use `pipeline()` from `node:stream/promises`** — it automatically propagates backpressure AND destroys streams on errors so you never leak file descriptors.

---

### 4.4 V8 Performance & Memory Leak Hunting

Common causes of Node.js memory leaks:
1. Unbounded global caches / arrays (`const logs = []` that only grows).
2. Forgotten `setInterval` timers holding closures over large objects.
3. Adding `EventEmitter` listeners repeatedly without removing them.

Quick debugging commands:
```bash
# 1. Track live memory usage inside your app
node -e "console.log(process.memoryUsage())"

# 2. Attach Chrome DevTools Inspector for Heap Snapshots & CPU Flamegraphs
node --inspect src/server.js
# Then open chrome://inspect in Chrome and record a Heap Snapshot
```

---

### 4.5 Graceful Shutdown

When Kubernetes or Docker stops a container, it sends `SIGTERM`. If you exit immediately, in-flight requests fail and DB connections drop mid-transaction.

```javascript
// shutdown.js
export function setupGracefulShutdown(server, pool) {
  let shuttingDown = false;

  async function shutdown(signal) {
    if (shuttingDown) return;
    shuttingDown = true;
    console.log(`${signal} received — draining connections...`);

    // Force-exit safety net after 10 seconds
    const forceTimer = setTimeout(() => process.exit(1), 10_000);
    forceTimer.unref();

    server.close(async () => {
      await pool?.end?.();
      console.log("Clean shutdown complete.");
      process.exit(0);
    });
  }

  process.on("SIGTERM", () => shutdown("SIGTERM"));
  process.on("SIGINT", () => shutdown("SIGINT"));
}
```

---

### 4.6 Security & Rate Limiting

Essential production checklist:
- Set security headers with `helmet()`.
- Restrict CORS to explicit trusted origins (never `*` with credentials).
- Cap JSON payload size: `app.use(express.json({ limit: "100kb" }))`.
- Never build SQL queries via string interpolation (use `$1` params).
- Apply rate limiting (`express-rate-limit` or Redis-backed limiter on multi-instance deployments).
- Run `npm audit` in CI and keep secrets in env vars / secret managers (never in Git).

---

### 4.7 Dockerizing Node.js & Observability

**Production Multi-Stage `Dockerfile`:**
```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

FROM node:22-alpine AS runner
ENV NODE_ENV=production
WORKDIR /app
USER node
COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package.json ./
COPY --chown=node:node src ./src

EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s \
  CMD node -e "fetch('http://localhost:3000/healthz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["node", "src/server.js"]
```

**Observability Triad:**
1. **Health Endpoints:** `/healthz` (liveness: process alive) vs `/readyz` (readiness: DB reachable).
2. **Structured Logs:** JSON logs with `requestId` (`pino`).
3. **Metrics & Traces:** OpenTelemetry SDK exporting latency, error rate, and event loop lag.

---

## Module 5: 3 Progressive Mini-Projects

### Mini-Project 1 (Beginner): CLI Expense Tracker

**Goal:** Build a zero-dependency command-line expense tracker backed by a local JSON file (`expenses.json`).  
**Skills Used:** `node:fs/promises`, `node:path`, `process.argv`, JSON serialization, error handling.

```javascript
// expense-cli.js
// Usage:
//   node expense-cli.js add "Coffee" 4.50
//   node expense-cli.js list
//   node expense-cli.js total
import { readFile, writeFile } from "node:fs/promises";
import path from "node:path";

const DATA_FILE = path.join(import.meta.dirname, "expenses.json");

async function loadExpenses() {
  try {
    const raw = await readFile(DATA_FILE, "utf8");
    return JSON.parse(raw);
  } catch (err) {
    if (err.code === "ENOENT") return []; // First run — file doesn't exist yet
    throw err;
  }
}

async function saveExpenses(expenses) {
  await writeFile(DATA_FILE, JSON.stringify(expenses, null, 2), "utf8");
}

const [, , command, arg1, arg2] = process.argv;
const expenses = await loadExpenses();

if (command === "add") {
  const amount = Number(arg2);
  if (!arg1 || Number.isNaN(amount) || amount <= 0) {
    console.error('Usage: node expense-cli.js add "<description>" <positive-amount>');
    process.exit(1);
  }
  const entry = { id: Date.now(), description: arg1, amount, date: new Date().toISOString().slice(0, 10) };
  expenses.push(entry);
  await saveExpenses(expenses);
  console.log(`Added: ${entry.description} ($${entry.amount.toFixed(2)})`);
} else if (command === "list") {
  if (expenses.length === 0) {
    console.log("No expenses recorded yet.");
  } else {
    for (const e of expenses) {
      console.log(`${e.date} | $${e.amount.toFixed(2).padStart(7)} | ${e.description}`);
    }
  }
} else if (command === "total") {
  const total = expenses.reduce((sum, e) => sum + e.amount, 0);
  console.log(`Total spent (${expenses.length} items): $${total.toFixed(2)}`);
} else {
  console.log('Commands: add "<desc>" <amount> | list | total');
}
```

---

### Mini-Project 2 (Intermediate): Bookmark & Tag REST API

**Goal:** A structured, validated Express 5 API with centralized error handling and a clean repository layer you can later swap for PostgreSQL/Prisma.  
**Setup:** `npm install express zod`

```javascript
// bookmark-api.js
import express from "express";
import crypto from "node:crypto";
import { z } from "zod";

class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
    this.isOperational = true;
  }
}

const bookmarkSchema = z.object({
  title: z.string().trim().min(2).max(100),
  url: z.string().url(),
  tags: z.array(z.string().trim().toLowerCase().min(1)).default([]),
});

const store = new Map();
const app = express();
app.use(express.json({ limit: "64kb" }));

// Health endpoint
app.get("/healthz", (_req, res) => res.json({ status: "ok", count: store.size }));

// List bookmarks (optional ?tag=nodejs filter)
app.get("/api/bookmarks", (req, res) => {
  let items = [...store.values()];
  if (typeof req.query.tag === "string") {
    const tag = req.query.tag.toLowerCase();
    items = items.filter((b) => b.tags.includes(tag));
  }
  res.json({ count: items.length, items });
});

// Create bookmark
app.post("/api/bookmarks", (req, res) => {
  const parsed = bookmarkSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({ error: "Invalid input", details: parsed.error.flatten().fieldErrors });
  }
  const bookmark = { id: crypto.randomUUID(), ...parsed.data, createdAt: new Date().toISOString() };
  store.set(bookmark.id, bookmark);
  res.status(201).json(bookmark);
});

// Delete bookmark
app.delete("/api/bookmarks/:id", (req, res) => {
  if (!store.delete(req.params.id)) {
    throw new AppError("Bookmark not found", 404);
  }
  res.status(204).send();
});

// Centralized error middleware
app.use((err, _req, res, _next) => {
  const status = err.isOperational ? err.statusCode : 500;
  res.status(status).json({ error: status >= 500 ? "Internal Server Error" : err.message });
});

const server = app.listen(3000, () => console.log("Bookmark API running on http://localhost:3000"));
process.on("SIGTERM", () => server.close(() => process.exit(0)));
```

---

### Mini-Project 3 (Advanced): Streaming Log Analyzer with Backpressure

**Goal:** Count `INFO`, `WARN`, and `ERROR` lines in a huge log file using Node.js `Transform` streams and `pipeline()` — constant low memory even on multi-gigabyte files.

```javascript
// log-analyzer.js
import { createReadStream, writeFileSync } from "node:fs";
import { Transform } from "node:stream";
import { pipeline } from "node:stream/promises";
import path from "node:path";

const logFile = path.join(import.meta.dirname, "sample.log");

// Create a quick sample file if you don't have one
writeFileSync(
  logFile,
  [
    "2026-01-01 INFO Server started on :3000",
    "2026-01-01 WARN Slow query detected (420ms)",
    "2026-01-01 ERROR Database timeout",
    "2026-01-01 INFO Request completed",
    "2026-01-01 ERROR Failed webhook delivery",
  ].join("\n") + "\n"
);

const counts = { INFO: 0, WARN: 0, ERROR: 0, totalLines: 0 };
let remainder = "";

const lineCounter = new Transform({
  transform(chunk, _encoding, callback) {
    const text = remainder + chunk.toString("utf8");
    const lines = text.split("\n");
    remainder = lines.pop() ?? ""; // Keep incomplete trailing line for next chunk

    for (const line of lines) {
      if (!line.trim()) continue;
      counts.totalLines++;
      if (line.includes("ERROR")) counts.ERROR++;
      else if (line.includes("WARN")) counts.WARN++;
      else if (line.includes("INFO")) counts.INFO++;
    }
    callback();
  },
  flush(callback) {
    if (remainder.trim()) {
      counts.totalLines++;
      if (remainder.includes("ERROR")) counts.ERROR++;
      else if (remainder.includes("WARN")) counts.WARN++;
      else if (remainder.includes("INFO")) counts.INFO++;
    }
    callback();
  },
});

await pipeline(createReadStream(logFile), lineCounter);
console.log("Log Summary:", counts);
```

**Expected Output:**
```text
Log Summary: { INFO: 2, WARN: 1, ERROR: 2, totalLines: 5 }
```

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

Try solving each exercise yourself first before revealing the solution!

### Exercise 1: Safe JSON File Reader
Write an async function `readJsonOrDefault(filePath, fallback)` that returns parsed JSON or `fallback` if the file does not exist (`ENOENT`).

<details><summary><b>Solution 1</b></summary>

```javascript
import { readFile } from "node:fs/promises";

export async function readJsonOrDefault(filePath, fallback = null) {
  try {
    return JSON.parse(await readFile(filePath, "utf8"));
  } catch (err) {
    if (err.code === "ENOENT") return fallback;
    throw err;
  }
}
```
</details>

### Exercise 2: Count Files by Extension
Given a directory path, return an object mapping each file extension (e.g., `.js`, `.md`) to how many files have it.

<details><summary><b>Solution 2</b></summary>

```javascript
import { readdir } from "node:fs/promises";
import path from "node:path";

export async function countByExtension(dir) {
  const entries = await readdir(dir, { withFileTypes: true });
  const counts = {};
  for (const entry of entries) {
    if (!entry.isFile()) continue;
    const ext = path.extname(entry.name) || "(none)";
    counts[ext] = (counts[ext] ?? 0) + 1;
  }
  return counts;
}
```
</details>

### Exercise 3: Async `delay(ms)` Helper
Write a promise-based `delay(ms)` function that resolves after `ms` milliseconds.

<details><summary><b>Solution 3</b></summary>

```javascript
export const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Example:
// console.log("wait...");
// await delay(500);
// console.log("done!");
```
</details>

### Exercise 4: Retry Wrapper with Exponential Backoff
Write `retry(fn, attempts = 3, baseMs = 100)` that retries an async function on failure with doubling delays.

<details><summary><b>Solution 4</b></summary>

```javascript
export async function retry(fn, attempts = 3, baseMs = 100) {
  let lastError;
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      lastError = err;
      if (i < attempts - 1) {
        await new Promise((r) => setTimeout(r, baseMs * 2 ** i));
      }
    }
  }
  throw lastError;
}
```
</details>

### Exercise 5: Simple EventEmitter Rate Notifier
Build an emitter that tracks API call counts and emits `"limit:reached"` once calls reach `maxCalls`.

<details><summary><b>Solution 5</b></summary>

```javascript
import { EventEmitter } from "node:events";

export class CallTracker extends EventEmitter {
  constructor(maxCalls) {
    super();
    this.maxCalls = maxCalls;
    this.count = 0;
  }
  hit() {
    this.count++;
    if (this.count >= this.maxCalls) this.emit("limit:reached", this.count);
  }
}
```
</details>

### Exercise 6: Parse Raw HTTP JSON Body
Write a helper `readJsonBody(req)` using `node:http` streams (no Express) that rejects if the body exceeds `maxBytes`.

<details><summary><b>Solution 6</b></summary>

```javascript
export async function readJsonBody(req, maxBytes = 64 * 1024) {
  const chunks = [];
  let size = 0;
  for await (const chunk of req) {
    size += chunk.length;
    if (size > maxBytes) throw new Error("Payload too large");
    chunks.push(chunk);
  }
  return JSON.parse(Buffer.concat(chunks).toString("utf8"));
}
```
</details>

### Exercise 7: Express Pagination Helper
Write a function `getPagination(query)` returning `{ page, limit, offset }` safely clamped (`limit` max 100, `page` min 1).

<details><summary><b>Solution 7</b></summary>

```javascript
export function getPagination(query) {
  const page = Math.max(1, Number.parseInt(query.page, 10) || 1);
  const limit = Math.min(100, Math.max(1, Number.parseInt(query.limit, 10) || 20));
  return { page, limit, offset: (page - 1) * limit };
}
```
</details>

### Exercise 8: In-Memory Sliding Window Rate Limiter Middleware
Allow at most `max` requests per `windowMs` per IP address.

<details><summary><b>Solution 8</b></summary>

```javascript
export function createRateLimiter({ max = 60, windowMs = 60_000 } = {}) {
  const hits = new Map();
  return (req, res, next) => {
    const now = Date.now();
    const key = req.ip ?? "unknown";
    const recent = (hits.get(key) ?? []).filter((t) => now - t < windowMs);
    if (recent.length >= max) {
      return res.status(429).json({ error: "Too many requests" });
    }
    recent.push(now);
    hits.set(key, recent);
    next();
  };
}
```
</details>

### Exercise 9: Uppercase Transform Stream
Write a `Transform` stream that converts any text stream to uppercase.

<details><summary><b>Solution 9</b></summary>

```javascript
import { Transform } from "node:stream";

export function uppercaseStream() {
  return new Transform({
    transform(chunk, _enc, cb) {
      cb(null, chunk.toString("utf8").toUpperCase());
    },
  });
}
```
</details>

### Exercise 10: Unit Test a Password Hasher
Using `node:test`, write a test verifying `hashPassword` + `verifyPassword` accept the right password and reject a wrong one.

<details><summary><b>Solution 10</b></summary>

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";
import { hashPassword, verifyPassword } from "./password.js";

test("hashes and verifies passwords safely", async () => {
  const stored = await hashPassword("correct horse battery");
  assert.equal(await verifyPassword("correct horse battery", stored), true);
  assert.equal(await verifyPassword("wrong password", stored), false);
});
```
</details>

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### Top 10 Common Beginner Mistakes

| # | Mistake | Why It Hurts | Fix |
|---|---------|-------------|-----|
| 1 | Calling `fs.readFileSync()` in API routes | Freezes the Event Loop for ALL users | Use `node:fs/promises` + `await` |
| 2 | Forgetting `.js` on ESM local imports | `ERR_MODULE_NOT_FOUND` crash | Write `import { x } from "./x.js"` |
| 3 | Not calling `next()` or `res.send()` in middleware | Client request hangs forever | Always terminate or call `next()` |
| 4 | Interpolating user input into SQL strings | Critical SQL injection vulnerability | Always use `$1` parameterized queries |
| 5 | Using sequential `await` for independent calls | Doubles/triples API latency | Use `Promise.all([...])` |
| 6 | Loading huge files with `readFile()` | Out-of-memory (OOM) crash | Use Streams + `pipeline()` |
| 7 | Committing `.env` or `node_modules/` | Leaks secrets & bloats Git | Add both to `.gitignore` |
| 8 | Swallowing errors in empty `catch {}` blocks | Silent failures impossible to debug | Log with context & rethrow or return proper HTTP status |
| 9 | Running heavy CPU loops on main thread | Blocks every concurrent request | Offload to `worker_threads` or queue |
| 10 | Ignoring `SIGTERM` on container stop | Drops active user requests on deploy | Implement graceful shutdown |

### Self-Assessment Mastery Checklist

- **Level 1 — Beginner**
  - [ ] I can install Node 22/24 LTS with `nvm`/`fnm` and run scripts with `--watch`.
  - [ ] I understand ESM (`import`/`export`) vs CommonJS and `package.json` scripts.
  - [ ] I can read/write files with `node:fs/promises` and build paths with `node:path`.
- **Level 2 — Core Foundations**
  - [ ] I can convert callback code to `async/await` and run parallel tasks with `Promise.all`.
  - [ ] I can build a raw `node:http` server and a CRUD REST API in Express 5.
  - [ ] I understand how `EventEmitter` powers event-driven Node code.
- **Level 3 — Intermediate Builder**
  - [ ] I can write Express middleware, validate bodies with Zod, and centralize errors.
  - [ ] I can query PostgreSQL safely using parameterized queries or Prisma ORM.
  - [ ] I can hash passwords with `scrypt`, protect routes with JWT, log with `pino`, and write `node:test` suites.
- **Level 4 — Advanced Mastery**
  - [ ] I can trace the Event Loop phases and explain `nextTick` vs `Promise` microtasks.
  - [ ] I can process huge files with Streams, backpressure, and `pipeline()`.
  - [ ] I know when to use Worker Threads vs Cluster, how to debug memory leaks with `--inspect`, and how to ship a secure, non-root Dockerized Node service with graceful shutdown.
