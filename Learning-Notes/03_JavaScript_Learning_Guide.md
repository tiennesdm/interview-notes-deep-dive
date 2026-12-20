# JavaScript: Zero to Mastery — Complete Learning Guide

> **A Step-by-Step Practical Textbook** from your very first `console.log` to the Event Loop, Proxies, Generators, and modern ES2024–2025 features.
>
> *Every lesson uses plain-English explanations, real-world analogies, line-by-line walkthroughs, runnable code with exact outputs, diagrams, mini-projects, and exercises with full solutions.*

---

## Course Overview

JavaScript is the programming language of the web—and today, also of servers (Node.js, Deno, Bun), mobile apps (React Native), desktop apps (Electron), and CLIs. Whether you want to build interactive websites, full-stack applications, or APIs, JavaScript is the core skill that connects everything together.

Unlike reference manuals or interview cheat sheets, this book is structured as a **progressive course**. Every concept builds naturally on the one before it. If you run every code snippet and complete the mini-projects and exercises, you will develop real intuition for how JavaScript thinks and behaves.

### Prerequisites
- Basic computer literacy (creating folders, editing text files, using a web browser).
- No prior programming experience is required!
- Optional: A tiny bit of HTML/CSS helps in the DOM section, though everything you need is explained inline.

### Recommended Study Timeline

| Phase | Modules Covered | Suggested Pace | Total Time |
|-------|----------------|----------------|------------|
| **Week 1** | Module 1: Absolute Beginner | 1–1.5 hrs/day | ~8 hours |
| **Week 2** | Module 2: Core Foundations | 1–1.5 hrs/day | ~10 hours |
| **Week 3** | Module 3: Intermediate Builder Level | 1.5–2 hrs/day | ~12 hours |
| **Week 4** | Module 4: Advanced Mastery | 1.5–2 hrs/day | ~12 hours |
| **Week 5** | Module 5 (Mini-Projects) + Module 6 (Exercises) + Module 7 (Review) | 2 hrs/day | ~12 hours |

### Learning Objectives
By the end of this guide, you will be able to:
1. Write clean, modern JavaScript using `let`, `const`, functions, control flow, and ES6+ syntax.
2. Explain and use closures, lexical scope, arrays, objects, destructuring, and DOM events.
3. Build real interactive apps using `this`, prototypes, classes, Promises, `async`/`await`, `fetch`, modules, and browser storage.
4. Reason accurately about the JavaScript Event Loop (call stack, microtasks, macrotasks), memory management, and performance.
5. Leverage advanced tools like `Proxy`, `Reflect`, Generators, `WeakMap`/`WeakSet`, and ES2024–2025 additions (`Object.groupBy`, `using`, Iterator helpers).

---

## Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
  - [1.1 Setup: Where JavaScript Runs](#11-setup-where-javascript-runs)
  - [1.2 The Mental Model: How a JavaScript Program Works](#12-the-mental-model-how-a-javascript-program-works)
  - [1.3 Your First Program (Line-by-Line Walkthrough)](#13-your-first-program-line-by-line-walkthrough)
  - [1.4 Variables: `const`, `let`, and Why We Avoid `var`](#14-variables-const-let-and-why-we-avoid-var)
  - [1.5 Data Types (Primitives vs. Reference)](#15-data-types-primitives-vs-reference)
  - [1.6 Operators and Expressions](#16-operators-and-expressions)
  - [1.7 Control Flow: Decisions and Loops](#17-control-flow-decisions-and-loops)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - [2.1 Functions: Declarations, Expressions, and Arrow Functions](#21-functions-declarations-expressions-and-arrow-functions)
  - [2.2 Scope and Lexical Environments](#22-scope-and-lexical-environments)
  - [2.3 Closures: Functions with a Backpack](#23-closures-functions-with-a-backpack)
  - [2.4 Arrays and Modern Array Methods](#24-arrays-and-modern-array-methods)
  - [2.5 Objects, Destructuring, and Spread/Rest](#25-objects-destructuring-and-spreadrest)
  - [2.6 The DOM and Browser Events](#26-the-dom-and-browser-events)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
  - [3.1 Understanding `this`](#31-understanding-this)
  - [3.2 Prototypes and the Prototype Chain](#32-prototypes-and-the-prototype-chain)
  - [3.3 Classes and Object-Oriented JavaScript](#33-classes-and-object-oriented-javascript)
  - [3.4 Asynchronous JavaScript: Callbacks, Promises, `async`/`await`, and `fetch`](#34-asynchronous-javascript-callbacks-promises-asyncawait-and-fetch)
  - [3.5 ES Modules (`import` / `export`)](#35-es-modules-import--export)
  - [3.6 Error Handling (`try`, `catch`, `finally`, Custom Errors)](#36-error-handling-try-catch-finally-custom-errors)
  - [3.7 Browser Storage (`localStorage`, `sessionStorage`)](#37-browser-storage-localstorage-sessionstorage)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
  - [4.1 The Event Loop Deep Dive](#41-the-event-loop-deep-dive)
  - [4.2 `Proxy` and `Reflect` (Metaprogramming)](#42-proxy-and-reflect-metaprogramming)
  - [4.3 Generators and Custom Iterators](#43-generators-and-custom-iterators)
  - [4.4 `Map`, `Set`, `WeakMap`, and `WeakSet`](#44-map-set-weakmap-and-weakset)
  - [4.5 Memory Management, Garbage Collection, and Performance](#45-memory-management-garbage-collection-and-performance)
  - [4.6 Modern ES2024–2025 Features (`Object.groupBy`, `using`, Iterator Helpers)](#46-modern-es20242025-features-objectgroupby-using-iterator-helpers)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
  - [Project 1 (Beginner): Tip & Bill Splitter CLI](#project-1-beginner-tip--bill-splitter-cli)
  - [Project 2 (Intermediate): Task Tracker with `localStorage` & Filtering](#project-2-intermediate-task-tracker-with-localstorage--filtering)
  - [Project 3 (Advanced): Reactive Mini-Store with `Proxy` & Async Cache](#project-3-advanced-reactive-mini-store-with-proxy--async-cache)
- [Module 6: 10 Practice Exercises with Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Mastery Checklist](#module-7-common-beginner-mistakes--mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 Setup: Where JavaScript Runs

You already have a JavaScript engine installed on your computer! Every modern web browser includes one (Chrome uses **V8**, Firefox uses **SpiderMonkey**, Safari uses **JavaScriptCore**).

**Two quick ways to run JavaScript:**
1. **Browser Console (fastest start):**
   - Open Chrome/Edge/Firefox/Safari.
   - Press `F12` (or `Cmd + Option + I` on Mac) → click the **Console** tab.
   - Type `console.log("Hello!");` and press Enter.
2. **Node.js (recommended for this course):**
   - Install the LTS version from `nodejs.org`.
   - Create a file named `hello.js`.
   - Run it in your terminal with `node hello.js`.

Verify your Node.js version:
```bash
node -v
# Example output: v22.12.0
```

> **Tip:** Node 20+ or 22+ is ideal for running all examples in this book, including modern ES2024–2025 features.

---

### 1.2 The Mental Model: How a JavaScript Program Works

**Analogy: A Kitchen Recipe**
Imagine a chef following a recipe written on index cards:
- **Variables** are labeled bowls on the counter (`sugar`, `flour`, `score`). They hold ingredients (values) so you can use them later.
- **Data types** are what kind of thing is inside a bowl (a number, a piece of text, a yes/no note, a whole list of ingredients).
- **Operators** are actions you take (`+` combine, `===` compare).
- **Control flow** is decision-making ("*if* the batter is too thick, add milk; *repeat* stirring 10 times").
- **Functions** are reusable mini-recipes ("Make Sauce") you can invoke whenever you need them.

JavaScript reads and executes your instructions **from top to bottom, one line at a time**, inside a single thread (one chef working at one counter).

---

### 1.3 Your First Program (Line-by-Line Walkthrough)

Save this as `first.js` and run `node first.js`:

```javascript
// A comment: JavaScript ignores this line. It is for humans!
const userName = "Aisha";
let coffeeCount = 1;

coffeeCount = coffeeCount + 1;

console.log(`Good morning, ${userName}!`);
console.log("Coffees ordered:", coffeeCount);
```

**Output:**
```text
Good morning, Aisha!
Coffees ordered: 2
```

**Line-by-line walkthrough:**
1. `// A comment...` — Starts with `//`. Ignored by the engine; used to explain *why* code exists.
2. `const userName = "Aisha";` — Creates a **constant** labeled `userName` holding the string `"Aisha"`. You cannot reassign `userName` to a different value later.
3. `let coffeeCount = 1;` — Creates a **reassignable** variable labeled `coffeeCount` starting at `1`.
4. `coffeeCount = coffeeCount + 1;` — Reads the right side first (`1 + 1` → `2`), then stores `2` back into `coffeeCount`.
5. `console.log(\`Good morning, ${userName}!\`);` — Uses a **template literal** (backticks `` ` ``) to embed `userName` directly inside the text.
6. `console.log("Coffees ordered:", coffeeCount);` — Logs multiple comma-separated values to the console.

---

### 1.4 Variables: `const`, `let`, and Why We Avoid `var`

| Keyword | Can Reassign? | Scope | When to Use |
|---------|---------------|-------|-------------|
| `const` | No | Block `{ }` | **Default choice** (90% of variables) |
| `let` | Yes | Block `{ }` | Counters, values that change over time |
| `var` | Yes | Function | Legacy (pre-2015) — avoid in modern code |

```javascript
const TAX_RATE = 0.08;
// TAX_RATE = 0.1; // TypeError: Assignment to constant variable.

let total = 100;
total = total + total * TAX_RATE;
console.log(total); // 108

// Important nuance: const prevents REASSIGNMENT, not MUTATION of objects/arrays
const cart = ["apple"];
cart.push("banana"); // Allowed! The bowl (reference) didn't change, only its contents.
console.log(cart);   // ["apple", "banana"]
```

**Rule of thumb:** Always start with `const`. Only switch to `let` when JavaScript tells you (or you know) the binding needs to be reassigned.

---

### 1.5 Data Types (Primitives vs. Reference)

JavaScript has **7 primitive types** (stored by value—copying makes an independent clone) and **Object types** (stored by reference—copying shares the same underlying box).

**Primitives:**
1. `string` — `"hello"`, `'world'`, `` `template` ``
2. `number` — `42`, `3.14`, `-7`, `NaN`, `Infinity`
3. `boolean` — `true` or `false`
4. `undefined` — a variable declared with no value assigned yet
5. `null` — intentionally "empty" or "no value"
6. `bigint` — arbitrarily large integers: `9007199254740993n`
7. `symbol` — guaranteed-unique identifier: `Symbol("id")`

```javascript
console.log(typeof "hello");      // "string"
console.log(typeof 42);           // "number"
console.log(typeof true);         // "boolean"
console.log(typeof undefined);    // "undefined"
console.log(typeof null);         // "object" (famous 1995 bug in JS!)
console.log(typeof 10n);          // "bigint"
console.log(typeof Symbol("id")); // "symbol"
```

**Value vs. Reference (Crucial Mental Model):**
```javascript
// Primitives copy the VALUE
let a = 10;
let b = a;
b = 20;
console.log(a, b); // 10 20 (independent!)

// Objects copy the REFERENCE (address)
const user1 = { name: "Leo" };
const user2 = user1;
user2.name = "Maya";
console.log(user1.name); // "Maya" (both variables point to the same object!)
```

```text
Primitives:  a -> [ 10 ]     b -> [ 20 ]   (two separate boxes)
Objects:     user1 ──┐
                     ├──> { name: "Maya" } (one shared box)
             user2 ──┘
```

---

### 1.6 Operators and Expressions

```javascript
// Arithmetic
console.log(10 + 3, 10 - 3, 10 * 3, 10 / 4, 10 % 3, 2 ** 4);
// Output: 13 7 30 2.5 1 16

// Strict Equality (===) vs Loose Equality (==)
console.log(5 === 5);    // true  (same value AND same type)
console.log(5 === "5");  // false (different types!)
console.log(5 == "5");   // true  (avoid ==; implicit coercion surprises you)

// Logical Operators
console.log(true && false); // false (AND: both must be true)
console.log(true || false); // true  (OR: at least one must be true)
console.log(!true);         // false (NOT: flips boolean)

// Nullish Coalescing (??) — fallback ONLY for null or undefined
const count = 0;
console.log(count || 10); // 10 (BUG! 0 is falsy)
console.log(count ?? 10); // 0  (Correct! Only falls back on null/undefined)

// Optional Chaining (?.) — safely read nested properties
const profile = { address: null };
console.log(profile.address?.city); // undefined (no crash!)
```

---

### 1.7 Control Flow: Decisions and Loops

**Conditionals (`if / else if / else`, ternary, `switch`):**
```javascript
const score = 82;

if (score >= 90) {
  console.log("Grade: A");
} else if (score >= 80) {
  console.log("Grade: B");
} else {
  console.log("Grade: C or below");
}
// Output: Grade: B

// Ternary (concise inline if/else)
const status = score >= 60 ? "Pass" : "Fail";
console.log(status); // Pass

// Switch (clean equality branching)
const role = "editor";
switch (role) {
  case "admin":
    console.log("Full access");
    break;
  case "editor":
    console.log("Edit access");
    break;
  default:
    console.log("Read-only access");
}
// Output: Edit access
```

**Loops (`for`, `for...of`, `while`):**
```javascript
// Classic for loop
for (let i = 1; i <= 3; i++) {
  console.log(`Step ${i}`);
}
// Step 1, Step 2, Step 3

// for...of (best for reading items in an array or string)
const colors = ["red", "green", "blue"];
for (const color of colors) {
  console.log(color.toUpperCase());
}
// RED, GREEN, BLUE

// while loop (when you don't know iteration count in advance)
let countdown = 3;
while (countdown > 0) {
  console.log(countdown);
  countdown--;
}
// 3, 2, 1
```

---

## Module 2: Core Foundations

### 2.1 Functions: Declarations, Expressions, and Arrow Functions

A function is a reusable block of code that takes **inputs (parameters)** and produces an **output (return value)**.

```javascript
// 1. Function Declaration (hoisted: can be called before it appears in file)
function add(a, b) {
  return a + b;
}

// 2. Function Expression (stored in a variable, NOT hoisted)
const multiply = function (a, b) {
  return a * b;
};

// 3. Arrow Function (modern, concise; great for callbacks)
const subtract = (a, b) => a - b; // Implicit return!

// Default parameters
const greet = (name = "Guest") => `Welcome, ${name}!`;

console.log(add(2, 3));       // 5
console.log(multiply(4, 5));  // 20
console.log(subtract(10, 4)); // 6
console.log(greet());         // Welcome, Guest!
console.log(greet("Sam"));    // Welcome, Sam!
```

---

### 2.2 Scope and Lexical Environments

**Analogy: Tinted Glass Rooms**
People inside a room (inner block/function) can see *out* to variables in outer rooms, but people outside *cannot* see inside.

```javascript
const globalVar = "I am global";

function outer() {
  const outerVar = "I am in outer";

  if (true) {
    const blockVar = "I am in the if-block";
    console.log(globalVar, "|", outerVar, "|", blockVar);
  }

  // console.log(blockVar); // ReferenceError: blockVar is not defined
}

outer();
// Output: I am global | I am in outer | I am in the if-block
```

JavaScript uses **lexical scoping**: a function's access to outer variables is determined by *where it was written* in your source code, not where it is called.

---

### 2.3 Closures: Functions with a Backpack

A **closure** happens when an inner function remembers and keeps access to variables from its outer function, even after the outer function has finished running.

**Analogy: A Backpack**
When `createCounter` returns its inner function, JavaScript packs `count` into an invisible backpack attached to that inner function. Every call updates *that specific* backpack.

```javascript
function createCounter(start = 0) {
  let count = start; // Private! Nobody outside can directly touch this.

  return {
    increment() {
      count += 1;
      return count;
    },
    decrement() {
      count -= 1;
      return count;
    },
    value() {
      return count;
    },
  };
}

const counterA = createCounter(0);
const counterB = createCounter(10);

console.log(counterA.increment()); // 1
console.log(counterA.increment()); // 2
console.log(counterB.decrement()); // 9
console.log(counterA.value());     // 2 (completely isolated from counterB!)
```

**Why closures matter:** Data privacy, memoization, event handlers, debouncing, React hooks (`useState`), and factory functions all rely on closures.

---

### 2.4 Arrays and Modern Array Methods

Think of modern array methods as a **factory assembly line** where you transform data without mutating the original array.

```javascript
const products = [
  { id: 1, name: "Laptop", price: 1200, inStock: true },
  { id: 2, name: "Mouse", price: 25, inStock: true },
  { id: 3, name: "Keyboard", price: 75, inStock: false },
  { id: 4, name: "Monitor", price: 300, inStock: true },
];

// filter: keep items matching a condition
const available = products.filter((p) => p.inStock);

// map: transform every item into a new shape
const names = available.map((p) => p.name);
console.log(names); // ["Laptop", "Mouse", "Monitor"]

// reduce: fold an array down into a single value (sum, object, etc.)
const totalValue = available.reduce((sum, p) => sum + p.price, 0);
console.log(totalValue); // 1525

// find: return the FIRST matching item (or undefined)
const mouse = products.find((p) => p.price < 50);
console.log(mouse.name); // "Mouse"

// some / every: boolean checks
console.log(products.some((p) => !p.inStock));   // true
console.log(products.every((p) => p.price > 0)); // true

// toSorted (ES2023): non-mutating sort! (unlike .sort() which mutates in place)
const byPrice = available.toSorted((a, b) => a.price - b.price);
console.log(byPrice.map((p) => p.name)); // ["Mouse", "Monitor", "Laptop"]
```

---

### 2.5 Objects, Destructuring, and Spread/Rest

```javascript
const user = {
  id: 42,
  name: "Priya",
  role: "admin",
  settings: { theme: "dark" },
};

// Object Destructuring (with rename & default value)
const { name: fullName, country = "India", settings: { theme } } = user;
console.log(fullName, country, theme); // Priya India dark

// Array Destructuring
const [first, second, ...rest] = [10, 20, 30, 40];
console.log(first, second, rest); // 10 20 [30, 40]

// Spread (...) — shallow copy & merge without mutating the original
const updatedUser = { ...user, role: "owner" };
console.log(user.role, updatedUser.role); // admin owner

// Rest parameters (...) — collect unlimited arguments into an array
const sumAll = (...nums) => nums.reduce((total, n) => total + n, 0);
console.log(sumAll(1, 2, 3, 4)); // 10

// Computed keys & Object helpers
const key = "status";
const record = { id: 1, [key]: "active" };
console.log(Object.keys(record));    // ["id", "status"]
console.log(Object.entries(record)); // [["id", 1], ["status", "active"]]
```

---

### 2.6 The DOM and Browser Events

When a browser loads HTML, it builds a live tree of JavaScript objects called the **DOM (Document Object Model)**.

```text
document
 └── html
      └── body
           ├── h1 ("Hello")
           └── button#btn ("Click me")
```

```html
<!doctype html>
<html lang="en">
  <body>
    <h1 id="title">Clicks: 0</h1>
    <ul id="log"></ul>
    <button id="btn">Add Click</button>

    <script>
      const title = document.querySelector("#title");
      const btn = document.querySelector("#btn");
      const log = document.querySelector("#log");
      let clicks = 0;

      // 1. Direct event listener
      btn.addEventListener("click", () => {
        clicks++;
        title.textContent = `Clicks: ${clicks}`;
        const li = document.createElement("li");
        li.textContent = `Clicked #${clicks} (click item to remove)`;
        log.appendChild(li);
      });

      // 2. Event Delegation: ONE listener on parent handles all dynamic children!
      log.addEventListener("click", (event) => {
        if (event.target.matches("li")) {
          event.target.remove();
        }
      });
    </script>
  </body>
</html>
```

**Why Event Delegation matters:** Because events **bubble** up from the clicked `<li>` to the parent `<ul>`, attaching one listener on `<ul>` saves memory and automatically works for elements added in the future.

---

## Module 3: Intermediate Builder Level

### 3.1 Understanding `this`

`this` is **not** determined by where a regular function is written—it is determined by **how it is called**!

| Call Pattern | What `this` Equals |
|--------------|--------------------|
| `obj.method()` | `obj` (the object left of the dot) |
| `standalone()` (strict mode) | `undefined` |
| `new Person()` | The newly created instance |
| `fn.call(ctx)` / `fn.apply(ctx)` / `fn.bind(ctx)` | `ctx` (explicitly set) |
| Arrow function `() => {}` | Inherited lexically from surrounding scope |

```javascript
const team = {
  name: "Phoenix",
  members: ["Ava", "Noah"],
  introduce() {
    // Arrow function keeps `this` pointing to `team`!
    this.members.forEach((member) => {
      console.log(`${member} is on Team ${this.name}`);
    });
  },
};

team.introduce();
// Ava is on Team Phoenix
// Noah is on Team Phoenix

// Detached method loses `this` unless bound
function sayName() {
  return this.name;
}
const boundSayName = sayName.bind(team);
console.log(boundSayName()); // "Phoenix"
console.log(sayName.call({ name: "Atlas" })); // "Atlas"
```

---

### 3.2 Prototypes and the Prototype Chain

Every JavaScript object has a hidden internal link (`[[Prototype]]`) to another object. When you access a property, JavaScript checks the object first; if not found, it walks up the chain until it finds the property or hits `null`.

```text
dog -> { name: "Rex" }
          │ [[Prototype]]
          ▼
       animal -> { speak() { ... } }
                    │ [[Prototype]]
                    ▼
                 Object.prototype -> { toString(), hasOwnProperty(), ... }
                                        │ [[Prototype]]
                                        ▼
                                       null
```

```javascript
const animal = {
  speak() {
    return `${this.name} makes a sound.`;
  },
};

const dog = Object.create(animal);
dog.name = "Rex";

console.log(dog.speak()); // "Rex makes a sound."
console.log(Object.getPrototypeOf(dog) === animal); // true
```

---

### 3.3 Classes and Object-Oriented JavaScript

ES6 `class` syntax is a cleaner, more readable way to work with prototypes, inheritance, getters/setters, and true private fields (`#`).

```javascript
class BankAccount {
  #balance; // Private field — truly inaccessible outside this class

  constructor(owner, initialBalance = 0) {
    this.owner = owner;
    this.#balance = initialBalance;
  }

  deposit(amount) {
    if (amount <= 0) throw new RangeError("Deposit must be positive");
    this.#balance += amount;
    return this.#balance;
  }

  get balance() {
    return `$${this.#balance.toFixed(2)}`;
  }

  static compare(a, b) {
    return a.#balance - b.#balance;
  }
}

class SavingsAccount extends BankAccount {
  constructor(owner, initialBalance, interestRate) {
    super(owner, initialBalance);
    this.interestRate = interestRate;
  }

  applyInterest() {
    const current = Number(this.balance.slice(1));
    return this.deposit(current * this.interestRate);
  }
}

const savings = new SavingsAccount("Elena", 1000, 0.05);
savings.applyInterest();
console.log(savings.owner, savings.balance); // Elena $1050.00
```

---

### 3.4 Asynchronous JavaScript: Callbacks, Promises, `async`/`await`, and `fetch`

**Analogy: Ordering at a Coffee Shop**
- **Synchronous:** You stand at the counter blocking the entire line until your latte is steamed.
- **Asynchronous (Promise):** You get a **buzzer** (a Promise) representing a future drink:
  - `pending` — drink is being made
  - `fulfilled` — buzzer rings, you get your coffee
  - `rejected` — they ran out of oat milk

```javascript
// Creating a Promise
function wait(ms, label) {
  return new Promise((resolve) => {
    setTimeout(() => resolve(`Done: ${label}`), ms);
  });
}

// Consuming with async/await (reads like synchronous code!)
async function loadDashboard() {
  // Run independent tasks IN PARALLEL with Promise.all (much faster!)
  const [user, posts] = await Promise.all([
    wait(100, "user profile"),
    wait(150, "recent posts"),
  ]);
  return { user, posts };
}

loadDashboard().then(console.log);
// { user: "Done: user profile", posts: "Done: recent posts" }
```

**Real-world `fetch` pattern with error checking:**
```javascript
async function fetchUser(id) {
  const response = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`);
  // Crucial: fetch does NOT reject on 404/500! Always check response.ok.
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }
  return response.json();
}
```

**Promise Combinators Cheat Sheet:**
- `Promise.all(list)` — resolves when ALL succeed; rejects immediately if ANY fails.
- `Promise.allSettled(list)` — waits for ALL to finish and reports each status (`fulfilled`/`rejected`).
- `Promise.race(list)` — settles with whichever promise finishes FIRST (great for timeouts).
- `Promise.any(list)` — resolves with the FIRST promise that succeeds.

---

### 3.5 ES Modules (`import` / `export`)

Modules split code into small, reusable files with isolated scopes. Add `"type": "module"` to `package.json` (or use `.mjs` files) in Node.js.

```javascript
// math.js
export const PI = 3.14159;
export function square(n) {
  return n * n;
}
export default function format(num) {
  return num.toFixed(2);
}

// app.js
import format, { PI, square } from "./math.js";
console.log(format(PI * square(3))); // "28.27"
```

---

### 3.6 Error Handling (`try`, `catch`, `finally`, Custom Errors)

```javascript
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}

function parseAge(input) {
  const age = Number(input);
  if (Number.isNaN(age) || age < 0) {
    throw new ValidationError("Age must be a non-negative number", "age");
  }
  return age;
}

try {
  console.log(parseAge("abc"));
} catch (error) {
  if (error instanceof ValidationError) {
    console.error(`[${error.field}] ${error.message}`);
  } else {
    throw error; // Re-throw unexpected bugs!
  }
} finally {
  console.log("Validation attempt finished.");
}
// Output:
// [age] Age must be a non-negative number
// Validation attempt finished.
```

---

### 3.7 Browser Storage (`localStorage`, `sessionStorage`)

Both APIs store **strings only** (`key -> string`), so wrap objects with `JSON.stringify` / `JSON.parse`.

| Feature | `localStorage` | `sessionStorage` |
|---------|----------------|------------------|
| Lifetime | Persists across restarts | Cleared when tab closes |
| Scope | Shared across same-origin tabs | Current tab only |
| Typical limit | ~5 MB | ~5 MB |

```javascript
function saveJSON(key, value) {
  localStorage.setItem(key, JSON.stringify(value));
}

function loadJSON(key, fallback = null) {
  try {
    const raw = localStorage.getItem(key);
    return raw ? JSON.parse(raw) : fallback;
  } catch {
    return fallback;
  }
}

saveJSON("prefs", { theme: "dark", fontSize: 16 });
console.log(loadJSON("prefs")); // { theme: "dark", fontSize: 16 }
```



---

## Module 4: Advanced Mastery

### 4.1 The Event Loop Deep Dive

JavaScript is **single-threaded**, yet it handles thousands of concurrent network requests and timers smoothly. How? Through the **Event Loop**, which coordinates the Call Stack, Web/Node APIs, the **Microtask Queue**, and the **Macrotask Queue**.

```text
  ┌──────────────────┐        ┌──────────────────────────┐
  │    Call Stack    │───────►│  Web / Node APIs         │
  │  (runs sync JS)  │        │  (timers, fetch, I/O)    │
  └────────▲─────────┘        └────────────┬─────────────┘
           │                               │
     [Event Loop]                     schedules
           │                               │
   ┌───────┴───────────────────────────────▼─────────────┐
   │ 1. Microtask Queue (HIGH priority: Promises,        │
   │    queueMicrotask, MutationObserver) — DRAINED ALL  │
   ├─────────────────────────────────────────────────────┤
   │ 2. Macrotask Queue (LOW priority: setTimeout,       │
   │    setInterval, I/O callbacks) — ONE per tick       │
   └─────────────────────────────────────────────────────┘
```

**Trace this classic order-of-execution puzzle:**
```javascript
console.log("1: sync start");

setTimeout(() => console.log("2: macrotask (setTimeout)"), 0);

Promise.resolve()
  .then(() => console.log("3: microtask 1"))
  .then(() => console.log("4: microtask 2"));

queueMicrotask(() => console.log("5: queueMicrotask"));

console.log("6: sync end");
```

**Exact Output:**
```text
1: sync start
6: sync end
3: microtask 1
5: queueMicrotask
4: microtask 2
2: macrotask (setTimeout)
```

**Why?**
1. Synchronous code always finishes completely first (`1`, `6`).
2. Before picking any `setTimeout` callback, the Event Loop **completely drains** the microtask queue (`3`, `5`, then chained `4`).
3. Finally, it picks one macrotask (`2`).

> **Performance Rule:** Never starve the event loop with heavy synchronous loops or infinite microtask recursion—if the Call Stack stays busy, timers never fire and the UI freezes.

---

### 4.2 `Proxy` and `Reflect` (Metaprogramming)

A **`Proxy`** wraps an object and lets you intercept fundamental operations (reading properties, writing properties, deleting, checking `in`, etc.). **`Reflect`** performs the default built-in behavior safely inside traps.

**Analogy: A Security Guard at a Reception Desk**
Every time someone asks for a file (`get`) or updates a folder (`set`), the request passes through the guard first, who can validate, log, or block it.

```javascript
function createValidatedUser(initial) {
  return new Proxy(initial, {
    get(target, prop, receiver) {
      if (!(prop in target)) {
        return `(missing: ${String(prop)})`;
      }
      return Reflect.get(target, prop, receiver);
    },
    set(target, prop, value, receiver) {
      if (prop === "age" && (typeof value !== "number" || value < 0)) {
        throw new RangeError("age must be a non-negative number");
      }
      return Reflect.set(target, prop, value, receiver);
    },
  });
}

const user = createValidatedUser({ name: "Zoe", age: 28 });
console.log(user.name);  // "Zoe"
console.log(user.email); // "(missing: email)"
user.age = 29;
console.log(user.age);   // 29
// user.age = -5; // RangeError: age must be a non-negative number
```

Frameworks like **Vue 3** use `Proxy` under the hood to detect state mutations and re-render the UI automatically.

---

### 4.3 Generators and Custom Iterators

A **Generator** (`function*`) can **pause** itself with `yield` and **resume** later when `.next()` is called. It computes values lazily—one at a time, only when requested.

```javascript
function* idGenerator(prefix = "ID") {
  let num = 1;
  while (true) {
    yield `${prefix}-${num++}`;
  }
}

const ids = idGenerator("USR");
console.log(ids.next().value); // "USR-1"
console.log(ids.next().value); // "USR-2"
console.log(ids.next().value); // "USR-3"

// Custom iterable object using Symbol.iterator
const range = {
  from: 1,
  to: 3,
  *[Symbol.iterator]() {
    for (let i = this.from; i <= this.to; i++) {
      yield i;
    }
  },
};

console.log([...range]); // [1, 2, 3]
```

**Why generators shine:** Infinite sequences, lazy pagination over huge datasets, custom iterables, and clean state machines without consuming gigabytes of RAM.

---

### 4.4 `Map`, `Set`, `WeakMap`, and `WeakSet`

| Collection | Key/Value Rules | Garbage-Collected Keys? | Best For |
|------------|-----------------|-------------------------|----------|
| `Map` | Any key type (objects, numbers, strings) | No | Dynamic dictionaries, fast lookup |
| `Set` | Unique values only | No | Deduplication, membership tests (`has`) |
| `WeakMap` | Object keys only | **Yes** (weak refs) | Private metadata/caches per object |
| `WeakSet` | Object values only | **Yes** (weak refs) | Tracking visited/processed objects |

```javascript
// Deduplicate an array in one line
const unique = [...new Set([1, 2, 2, 3, 3, 3])];
console.log(unique); // [1, 2, 3]

// Map with non-string keys
const scores = new Map();
const alice = { name: "Alice" };
scores.set(alice, 98);
console.log(scores.get(alice)); // 98

// WeakMap: metadata disappears automatically when `node` is GC'd
const meta = new WeakMap();
let node = { id: 1 };
meta.set(node, { clicks: 5 });
console.log(meta.get(node)); // { clicks: 5 }
node = null; // Entry is now eligible for automatic garbage collection!
```

---

### 4.5 Memory Management, Garbage Collection, and Performance

JavaScript uses **automatic mark-and-sweep garbage collection**: starting from "roots" (global scope, active call stack), any object still reachable is kept; everything unreachable is freed.

**4 most common causes of memory leaks:**
1. **Forgotten timers** (`setInterval` never cleared with `clearInterval`).
2. **Event listeners** attached repeatedly without `removeEventListener` (or `{ signal: controller.signal }`).
3. **Unbounded global caches** (arrays/Maps that only grow forever).
4. **Accidental closures** holding onto huge DOM trees or buffers after they are removed.

**Performance patterns (Debounce vs. Throttle):**
```javascript
// Debounce: wait until the user STOPS typing for `delay` ms
function debounce(fn, delay) {
  let timerId;
  return function (...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn.apply(this, args), delay);
  };
}

// Throttle: run at most ONCE every `interval` ms
function throttle(fn, interval) {
  let lastRun = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastRun >= interval) {
      lastRun = now;
      fn.apply(this, args);
    }
  };
}
```

---

### 4.6 Modern ES2024–2025 Features (`Object.groupBy`, `using`, Iterator Helpers)

Modern JavaScript eliminates tons of boilerplate that used to require Lodash or verbose `reduce` calls!

**1. `Object.groupBy` / `Map.groupBy` (ES2024):**
```javascript
const orders = [
  { id: 1, status: "paid", amount: 50 },
  { id: 2, status: "pending", amount: 30 },
  { id: 3, status: "paid", amount: 120 },
];

const grouped = Object.groupBy(orders, (o) => o.status);
console.log(grouped.paid.length);    // 2
console.log(grouped.pending.length); // 1
```

**2. `Promise.withResolvers()` (ES2024):**
```javascript
// Create a promise and expose resolve/reject cleanly without nesting
const { promise, resolve } = Promise.withResolvers();
setTimeout(() => resolve("Ready!"), 50);
promise.then(console.log); // "Ready!"
```

**3. Iterator Helpers (ES2025 — lazy pipelines with zero intermediate arrays!):**
```javascript
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

// Works on infinite generators because each step is LAZY!
const firstThreeEvenSquares = naturals()
  .filter((n) => n % 2 === 0)
  .map((n) => n * n)
  .take(3)
  .toArray();

console.log(firstThreeEvenSquares); // [4, 16, 36]
```

**4. Explicit Resource Management (`using` & `Symbol.dispose` — ES2025):**
```javascript
// Automatically runs [Symbol.dispose]() when leaving the block (even on throw!)
function openTempFile(name) {
  console.log(`Opened ${name}`);
  return {
    write(text) {
      console.log(`Wrote "${text}" to ${name}`);
    },
    [Symbol.dispose]() {
      console.log(`Closed ${name}`);
    },
  };
}

{
  using file = openTempFile("notes.txt");
  file.write("Hello ES2025");
}
// Output:
// Opened notes.txt
// Wrote "Hello ES2025" to notes.txt
// Closed notes.txt
```

**5. New `Set` Methods (ES2025):**
```javascript
const a = new Set([1, 2, 3]);
const b = new Set([2, 3, 4]);
console.log([...a.union(b)]);        // [1, 2, 3, 4]
console.log([...a.intersection(b)]); // [2, 3]
console.log([...a.difference(b)]);   // [1]
```

---

## Module 5: 3 Progressive Mini-Projects

### Project 1 (Beginner): Tip & Bill Splitter CLI

**Concepts practiced:** Variables, functions, validation, template literals, rounding.

```javascript
// bill-splitter.js — Run with: node bill-splitter.js
function splitBill({ subtotal, tipPercent = 15, people = 1, taxPercent = 0 }) {
  if (subtotal <= 0) throw new RangeError("Subtotal must be positive.");
  if (people < 1 || !Number.isInteger(people)) {
    throw new RangeError("People must be a positive whole number.");
  }

  const tax = subtotal * (taxPercent / 100);
  const tip = subtotal * (tipPercent / 100);
  const grandTotal = subtotal + tax + tip;
  const perPerson = grandTotal / people;

  return {
    subtotal: subtotal.toFixed(2),
    tax: tax.toFixed(2),
    tip: tip.toFixed(2),
    grandTotal: grandTotal.toFixed(2),
    perPerson: perPerson.toFixed(2),
  };
}

const receipt = splitBill({ subtotal: 120, taxPercent: 8, tipPercent: 18, people: 4 });
console.log(`
=== Dinner Receipt ===
Subtotal:    $${receipt.subtotal}
Tax (8%):    $${receipt.tax}
Tip (18%):   $${receipt.tip}
Grand Total: $${receipt.grandTotal}
Per Person:  $${receipt.perPerson}
`.trim());
```

**Output:**
```text
=== Dinner Receipt ===
Subtotal:    $120.00
Tax (8%):    $9.60
Tip (18%):   $21.60
Grand Total: $151.20
Per Person:  $37.80
```

---

### Project 2 (Intermediate): Task Tracker with `localStorage` & Filtering

**Concepts practiced:** Classes, private fields, closures, array methods, JSON persistence (works in both Node with a memory fallback and the browser!).

```javascript
// task-tracker.js — Run with: node task-tracker.js
class TaskStore {
  #key;
  #storage;
  #tasks = [];

  constructor(key = "tasks", storage = globalThis.localStorage) {
    this.#key = key;
    this.#storage = storage ?? this.#createMemoryStorage();
    this.#load();
  }

  #createMemoryStorage() {
    const map = new Map();
    return {
      getItem: (k) => map.get(k) ?? null,
      setItem: (k, v) => map.set(k, v),
    };
  }

  #load() {
    try {
      const raw = this.#storage.getItem(this.#key);
      this.#tasks = raw ? JSON.parse(raw) : [];
    } catch {
      this.#tasks = [];
    }
  }

  #save() {
    this.#storage.setItem(this.#key, JSON.stringify(this.#tasks));
  }

  add(title, priority = "medium") {
    const task = {
      id: crypto.randomUUID(),
      title: title.trim(),
      priority,
      done: false,
      createdAt: new Date().toISOString(),
    };
    this.#tasks.push(task);
    this.#save();
    return task;
  }

  toggle(id) {
    const task = this.#tasks.find((t) => t.id === id);
    if (!task) return null;
    task.done = !task.done;
    this.#save();
    return task;
  }

  remove(id) {
    const before = this.#tasks.length;
    this.#tasks = this.#tasks.filter((t) => t.id !== id);
    if (this.#tasks.length !== before) this.#save();
  }

  list({ status = "all", priority = "all" } = {}) {
    return this.#tasks.filter((t) => {
      const statusOk =
        status === "all" || (status === "done" ? t.done : !t.done);
      const priorityOk = priority === "all" || t.priority === priority;
      return statusOk && priorityOk;
    });
  }

  stats() {
    const done = this.#tasks.filter((t) => t.done).length;
    return { total: this.#tasks.length, done, pending: this.#tasks.length - done };
  }
}

const store = new TaskStore("demo-tasks");
const t1 = store.add("Finish Module 3", "high");
store.add("Practice closures", "medium");
store.toggle(t1.id);

console.log("Stats:", store.stats());
console.log("Pending:", store.list({ status: "pending" }).map((t) => t.title));
```

**Output:**
```text
Stats: { total: 2, done: 1, pending: 1 }
Pending: [ 'Practice closures' ]
```

---

### Project 3 (Advanced): Reactive Mini-Store with `Proxy` & Async Cache

**Concepts practiced:** `Proxy`, `Reflect`, `Set`, `Map`, closures, TTL caching, `async`/`await`.

```javascript
// reactive-store.js — Run with: node reactive-store.js
function createReactiveStore(initialState) {
  const listeners = new Set();

  const state = new Proxy(
    { ...initialState },
    {
      set(target, prop, value, receiver) {
        const prev = Reflect.get(target, prop, receiver);
        if (Object.is(prev, value)) return true; // Skip redundant notifications
        const ok = Reflect.set(target, prop, value, receiver);
        if (ok) {
          for (const listener of listeners) {
            listener(prop, value, prev);
          }
        }
        return ok;
      },
    }
  );

  function subscribe(fn) {
    listeners.add(fn);
    return () => listeners.delete(fn); // Unsubscribe cleanup!
  }

  return { state, subscribe };
}

function createAsyncCache(fetcher, ttlMs = 5000) {
  const cache = new Map();

  return async function get(key) {
    const hit = cache.get(key);
    if (hit && Date.now() < hit.expiresAt) {
      return { value: hit.value, source: "cache" };
    }
    const value = await fetcher(key);
    cache.set(key, { value, expiresAt: Date.now() + ttlMs });
    return { value, source: "network" };
  };
}

// Demo
const { state, subscribe } = createReactiveStore({ count: 0, user: "Guest" });
const stop = subscribe((key, next, prev) => {
  console.log(`[state] ${String(key)}: ${prev} -> ${next}`);
});

state.count = 1;
state.count = 1; // Ignored (no change)
state.user = "Elena";
stop();
state.count = 2; // No log after unsubscribe

let calls = 0;
const fetchPrice = createAsyncCache(async (symbol) => {
  calls++;
  return `${symbol}: $${100 + calls}`;
}, 1000);

(async () => {
  console.log(await fetchPrice("ACME")); // { value: "ACME: $101", source: "network" }
  console.log(await fetchPrice("ACME")); // { value: "ACME: $101", source: "cache" }
})();
```


---

## Module 6: 10 Practice Exercises with Complete Solutions

Try solving each exercise yourself before expanding or reading the solution!

### Exercise 1: Temperature Converter (Beginner)
Write `toFahrenheit(celsius)` and `toCelsius(fahrenheit)` rounded to 1 decimal place.

**Solution:**
```javascript
const toFahrenheit = (c) => Number(((c * 9) / 5 + 32).toFixed(1));
const toCelsius = (f) => Number((((f - 32) * 5) / 9).toFixed(1));

console.log(toFahrenheit(0));  // 32
console.log(toFahrenheit(25)); // 77
console.log(toCelsius(98.6));  // 37
```

---

### Exercise 2: FizzBuzz with a Twist (Beginner)
Return an array for numbers `1..n` where multiples of 3 become `"Fizz"`, multiples of 5 become `"Buzz"`, multiples of both become `"FizzBuzz"`, and all others remain numbers.

**Solution:**
```javascript
function fizzBuzz(n) {
  const out = [];
  for (let i = 1; i <= n; i++) {
    let label = "";
    if (i % 3 === 0) label += "Fizz";
    if (i % 5 === 0) label += "Buzz";
    out.push(label || i);
  }
  return out;
}

console.log(fizzBuzz(15));
// [1, 2, "Fizz", 4, "Buzz", "Fizz", 7, 8, "Fizz", "Buzz", 11, "Fizz", 13, 14, "FizzBuzz"]
```

---

### Exercise 3: Word Frequency Counter (Beginner–Intermediate)
Count how many times each word appears in a sentence (case-insensitive, ignore punctuation).

**Solution:**
```javascript
function countWords(text) {
  const words = text.toLowerCase().match(/[a-z0-9]+/g) ?? [];
  const counts = {};
  for (const word of words) {
    counts[word] = (counts[word] ?? 0) + 1;
  }
  return counts;
}

console.log(countWords("JS is fun, and JS is fast!"));
// { js: 2, is: 2, fun: 1, and: 1, fast: 1 }
```

---

### Exercise 4: Closure — `once(fn)` (Intermediate)
Write a function `once(fn)` that ensures `fn` runs at most one time and caches its first return value for subsequent calls.

**Solution:**
```javascript
function once(fn) {
  let called = false;
  let result;
  return function (...args) {
    if (!called) {
      called = true;
      result = fn.apply(this, args);
    }
    return result;
  };
}

const init = once(() => {
  console.log("Initializing...");
  return 42;
});
console.log(init(), init(), init());
// Initializing...
// 42 42 42
```

---

### Exercise 5: Implement `chunk(arr, size)` (Intermediate)
Split an array into groups of length `size`.

**Solution:**
```javascript
function chunk(arr, size) {
  if (size <= 0) throw new RangeError("size must be > 0");
  const result = [];
  for (let i = 0; i < arr.length; i += size) {
    result.push(arr.slice(i, i + size));
  }
  return result;
}

console.log(chunk([1, 2, 3, 4, 5], 2)); // [[1, 2], [3, 4], [5]]
```

---

### Exercise 6: Deep Clone with Circular Reference Safety (Intermediate)
Clone nested plain objects/arrays safely without infinite loops on circular references.

**Solution:**
```javascript
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== "object") return value;
  if (seen.has(value)) return seen.get(value);

  const copy = Array.isArray(value) ? [] : {};
  seen.set(value, copy);

  for (const key of Object.keys(value)) {
    copy[key] = deepClone(value[key], seen);
  }
  return copy;
}

const obj = { a: 1, nested: { b: 2 } };
obj.self = obj;
const cloned = deepClone(obj);
console.log(cloned.nested.b, cloned.self === cloned, cloned !== obj); // 2 true true
```

---

### Exercise 7: Promise Timeout Wrapper (Intermediate–Advanced)
Write `withTimeout(promise, ms)` that rejects with a `TimeoutError` if `promise` does not settle within `ms` milliseconds (and cleans up the timer!).

**Solution:**
```javascript
function withTimeout(promise, ms) {
  let timerId;
  const timeout = new Promise((_, reject) => {
    timerId = setTimeout(() => reject(new Error(`Timed out after ${ms}ms`)), ms);
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timerId));
}

withTimeout(new Promise((r) => setTimeout(() => r("ok"), 10)), 100)
  .then(console.log); // "ok"
```

---

### Exercise 8: Concurrency-Limited Async Runner (Advanced)
Run an array of async task functions with at most `limit` running at the same time, preserving result order.

**Solution:**
```javascript
async function runWithLimit(tasks, limit) {
  const results = new Array(tasks.length);
  let nextIndex = 0;

  async function worker() {
    while (nextIndex < tasks.length) {
      const current = nextIndex++;
      results[current] = await tasks[current]();
    }
  }

  const workers = Array.from({ length: Math.min(limit, tasks.length) }, worker);
  await Promise.all(workers);
  return results;
}

const tasks = [1, 2, 3, 4].map((n) => async () => n * 10);
runWithLimit(tasks, 2).then(console.log); // [10, 20, 30, 40]
```

---

### Exercise 9: Generator-Based Pagination (Advanced)
Write a generator `paginate(items, pageSize)` that yields pages lazily one at a time.

**Solution:**
```javascript
function* paginate(items, pageSize) {
  for (let i = 0; i < items.length; i += pageSize) {
    yield items.slice(i, i + pageSize);
  }
}

console.log([...paginate(["a", "b", "c", "d", "e"], 2)]);
// [["a", "b"], ["c", "d"], ["e"]]
```

---

### Exercise 10: Negative Array Index via `Proxy` (Advanced)
Create `withNegativeIndices(arr)` so `arr[-1]` returns the last item and `arr[-2]` returns the second-to-last item.

**Solution:**
```javascript
function withNegativeIndices(arr) {
  return new Proxy(arr, {
    get(target, prop, receiver) {
      if (typeof prop === "string" && /^-?\d+$/.test(prop)) {
        const idx = Number(prop);
        if (idx < 0) {
          return Reflect.get(target, String(target.length + idx), receiver);
        }
      }
      return Reflect.get(target, prop, receiver);
    },
  });
}

const nums = withNegativeIndices([10, 20, 30, 40]);
console.log(nums[-1], nums[-2], nums[0]); // 40 30 10
```

---

## Module 7: Common Beginner Mistakes & Mastery Checklist

### Top 10 Common JavaScript Mistakes (and Fixes)

| # | Mistake | Why It Breaks | The Fix |
|---|---------|---------------|---------|
| 1 | Using `==` instead of `===` | `"0" == false` is `true` due to type coercion | Always use `===` and `!==` |
| 2 | Forgetting `const` isn't deep-immutable | Mutating `arr.push()` or `obj.x = 2` silently modifies shared data | Use spread `{ ...obj }`, `.toSorted()`, or `structuredClone()` |
| 3 | Forgetting `await` on async functions | Logs `Promise { <pending> }` instead of data | `await` inside `async` functions or chain `.then()` |
| 4 | Not checking `response.ok` with `fetch` | HTTP `404`/`500` does NOT trigger `catch` | Check `if (!res.ok) throw new Error(...)` |
| 5 | Using `\|\|` for defaults when `0`/`""`/`false` are valid | `0 \|\| 10` returns `10`! | Use nullish coalescing: `0 ?? 10` → `0` |
| 6 | Losing `this` in callbacks or detached methods | `setTimeout(obj.method, 0)` loses `obj` | Use arrow wrapper `() => obj.method()` or `.bind(obj)` |
| 7 | Mutating an array while iterating with `forEach` | Skips elements unpredictably | Use `.filter()` / `.map()` to produce a new array |
| 8 | Floating-point precision surprises | `0.1 + 0.2 === 0.30000000000000004` | Store money in integer cents (`10 + 20 === 30`) |
| 9 | Returning an object literal from arrow function without `()` | `x => { a: x }` is treated as a block, returning `undefined` | Wrap in parens: `x => ({ a: x })` |
| 10 | Ignoring `JSON.parse` errors | Corrupted storage or bad input crashes the whole app | Wrap `JSON.parse` in `try/catch` |

### Self-Assessment Mastery Checklist

**Level 1 — Beginner Ready**
- [ ] I can run JS files with `node` and debug with browser DevTools Console.
- [ ] I know when to use `const` vs. `let` and why we avoid `var`.
- [ ] I can explain the difference between primitive values and object references.
- [ ] I am comfortable with `if/else`, `switch`, ternary, `for...of`, and `while`.

**Level 2 — Core Foundations Ready**
- [ ] I can write functions (declarations, expressions, arrows) with defaults and rest params.
- [ ] I can explain lexical scope and build a closure like `createCounter`.
- [ ] I chain `.filter()`, `.map()`, `.reduce()`, `.find()`, and `.toSorted()` confidently.
- [ ] I use destructuring, spread, optional chaining (`?.`), and event delegation in the DOM.

**Level 3 — Intermediate Builder Ready**
- [ ] I can predict what `this` refers to in all 5 call patterns.
- [ ] I understand the prototype chain and ES6 classes with private `#fields`.
- [ ] I handle async code cleanly with Promises, `async`/`await`, `Promise.all`, and `fetch`.
- [ ] I structure apps with ES modules, custom error classes, and `localStorage` helpers.

**Level 4 — Advanced Mastery Ready**
- [ ] I can accurately trace sync vs. microtask vs. macrotask execution order.
- [ ] I can build practical utilities with `Proxy`/`Reflect` and lazy Generators.
- [ ] I choose `Map`, `Set`, `WeakMap`, and `WeakSet` appropriately to prevent leaks.
- [ ] I use ES2024–2025 tools like `Object.groupBy`, `Promise.withResolvers`, Iterator helpers, `Set` methods, and `using`.

---

*Congratulations on completing the JavaScript Learning Guide! Next step: open [04_TypeScript_Learning_Guide.md](04_TypeScript_Learning_Guide.md) to add compile-time superpower safety to everything you just learned.*
