# TypeScript: Zero to Mastery — Complete Learning Guide

> **A Step-by-Step Practical Textbook** from your first type annotation to Generics, Discriminated Unions, Type-Level Programming, Variance, and TypeScript 5.x features.
>
> *Every lesson uses plain-English explanations, real-world analogies, line-by-line walkthroughs, runnable code with exact outputs, diagrams, mini-projects, and exercises with full solutions.*

---

## Course Overview

TypeScript is JavaScript with a **compile-time type checker**. It catches typos, missing properties, null/undefined crashes, and mismatched API shapes *while you type*, long before your code ever reaches a user. Every major framework—React, Next.js, Angular, Vue, NestJS, and Node.js tooling—now treats TypeScript as a first-class language.

The best mental model is simple: **TypeScript does not replace JavaScript; it supervises it.** When compiled, all types are erased, leaving pure JavaScript that runs anywhere.

### Prerequisites
- Basic familiarity with modern JavaScript (`let`/`const`, functions, objects, arrays, Promises, modules). If you are brand new to JS, read `03_JavaScript_Learning_Guide.md` first!
- Node.js 20+ installed on your machine.

### Recommended Study Timeline

| Phase | Modules Covered | Suggested Pace | Total Time |
|-------|----------------|----------------|------------|
| **Week 1** | Module 1: Absolute Beginner | 1–1.5 hrs/day | ~8 hours |
| **Week 2** | Module 2: Core Foundations | 1–1.5 hrs/day | ~10 hours |
| **Week 3** | Module 3: Intermediate Builder Level | 1.5–2 hrs/day | ~12 hours |
| **Week 4** | Module 4: Advanced Mastery | 1.5–2 hrs/day | ~14 hours |
| **Week 5** | Module 5 (Mini-Projects) + Module 6 (Exercises) + Module 7 (Review) | 2 hrs/day | ~12 hours |

### Learning Objectives
By the end of this guide, you will be able to:
1. Set up TypeScript cleanly with `strict: true` and write bug-free annotated code.
2. Design domain models using interfaces, type aliases, unions, intersections, and type narrowing.
3. Write reusable, type-safe abstractions with generics, utility types, discriminated unions, and runtime validation with Zod.
4. Read and author advanced type-level code: conditional types, `infer`, mapped types, template literals, recursive types, variance, and branded types.
5. Leverage modern TypeScript 5.x features (`satisfies`, `NoInfer`, `const` type parameters, `erasableSyntaxOnly`) and declaration files (`.d.ts`).

---

## Table of Contents

- [Module 1: Absolute Beginner](#module-1-absolute-beginner)
  - [1.1 Setup: Installing and Running TypeScript](#11-setup-installing-and-running-typescript)
  - [1.2 The Mental Model: Types Are Blueprints, Not Bricks](#12-the-mental-model-types-are-blueprints-not-bricks)
  - [1.3 Your First TypeScript Program (Line-by-Line Walkthrough)](#13-your-first-typescript-program-line-by-line-walkthrough)
  - [1.4 Core Types, Inference, `any`, `unknown`, and `never`](#14-core-types-inference-any-unknown-and-never)
  - [1.5 Functions, Control Flow, and Strict Null Checks](#15-functions-control-flow-and-strict-null-checks)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - [2.1 `type` vs. `interface` and Structural Typing](#21-type-vs-interface-and-structural-typing)
  - [2.2 Unions, Intersections, and Literal Types](#22-unions-intersections-and-literal-types)
  - [2.3 Type Narrowing and Type Guards](#23-type-narrowing-and-type-guards)
  - [2.4 Arrays, Tuples, `readonly`, and `as const`](#24-arrays-tuples-readonly-and-as-const)
  - [2.5 Enums vs. `as const` Objects](#25-enums-vs-as-const-objects)
  - [2.6 Classes and Access Modifiers](#26-classes-and-access-modifiers)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
  - [3.1 Generics: Type Variables That Preserve Information](#31-generics-type-variables-that-preserve-information)
  - [3.2 Built-In Utility Types](#32-built-in-utility-types)
  - [3.3 Discriminated Unions & Exhaustiveness Checking](#33-discriminated-unions--exhaustiveness-checking)
  - [3.4 Mastering `tsconfig.json`](#34-mastering-tsconfigjson)
  - [3.5 Working with APIs & Runtime Validation (Zod)](#35-working-with-apis--runtime-validation-zod)
- [Module 4: Advanced Mastery](#module-4-advanced-mastery)
  - [4.1 Conditional Types and `infer`](#41-conditional-types-and-infer)
  - [4.2 Mapped Types and Key Remapping](#42-mapped-types-and-key-remapping)
  - [4.3 Template Literal Types](#43-template-literal-types)
  - [4.4 Recursive Types](#44-recursive-types)
  - [4.5 Variance (Covariance & Contravariance)](#45-variance-covariance--contravariance)
  - [4.6 Branded (Nominal) Types](#46-branded-nominal-types)
  - [4.7 Declaration Files (`.d.ts`) and Module Augmentation](#47-declaration-files-dts-and-module-augmentation)
  - [4.8 TypeScript 5.x Features (`satisfies`, `NoInfer`, `const` Type Params, `erasableSyntaxOnly`)](#48-typescript-5x-features-satisfies-noinfer-const-type-params-erasablesyntaxonly)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
  - [Project 1 (Beginner): Typed Expense Calculator](#project-1-beginner-typed-expense-calculator)
  - [Project 2 (Intermediate): Type-Safe API Client & State Machine](#project-2-intermediate-type-safe-api-client--state-machine)
  - [Project 3 (Advanced): Type-Safe Event Bus & Dot-Path Getter](#project-3-advanced-type-safe-event-bus--dot-path-getter)
- [Module 6: 10 Practice Exercises with Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Mastery Checklist](#module-7-common-beginner-mistakes--mastery-checklist)

---

## Module 1: Absolute Beginner

### 1.1 Setup: Installing and Running TypeScript

```bash
mkdir learn-ts && cd learn-ts
npm init -y
npm install --save-dev typescript tsx @types/node
npx tsc --init
```

- `typescript` (`tsc`): The official compiler and type-checker.
- `tsx`: Runs `.ts` files directly in one command (`npx tsx hello.ts`).
- Note: Node.js 22.6+ / 23.6+ also supports stripping erasable TypeScript syntax directly with `node file.ts`!

---

### 1.2 The Mental Model: Types Are Blueprints, Not Bricks

**Analogy: An Architect's Blueprint**
- While you are **building** (writing code), TypeScript checks the blueprint to catch impossible connections—like plugging a water pipe into a power outlet.
- When you **ship** (compile to `.js`), the blueprint is thrown away. At runtime, only plain JavaScript runs.

```text
  source.ts  ──► [ tsc Type Checker ] ──► Errors? Fix in editor!
                         │ (valid)
                         ▼
                     source.js (types completely erased)
                         │
                         ▼
                 Browser / Node.js
```

> **Key Takeaway:** TypeScript types **do not** validate JSON coming from an external server at runtime! For runtime data, combine TypeScript with a validator like **Zod** (covered in Module 3).

---

### 1.3 Your First TypeScript Program (Line-by-Line Walkthrough)

Save as `first.ts` and run `npx tsx first.ts`:

```typescript
interface Order {
  item: string;
  price: number;
  quantity: number;
}

function calculateTotal(order: Order): string {
  const total = order.price * order.quantity;
  return `${order.quantity}x ${order.item}: $${total.toFixed(2)}`;
}

const myOrder: Order = {
  item: "Matcha Latte",
  price: 5.5,
  quantity: 2,
};

console.log(calculateTotal(myOrder));
```

**Output:**
```text
2x Matcha Latte: $11.00
```

**Line-by-line walkthrough:**
1. `interface Order { ... }` — Defines the exact shape an `Order` object must have.
2. `function calculateTotal(order: Order): string` — Promises the function accepts an `Order` and returns a `string`.
3. `const total = order.price * order.quantity;` — Notice **no annotation needed**! TypeScript *infers* `total` is a `number`.
4. `const myOrder: Order = { ... };` — If you misspell `quantity` as `qty`, TypeScript flags it immediately before running anything.

---

### 1.4 Core Types, Inference, `any`, `unknown`, and `never`

Let TypeScript **infer** types whenever it can. Annotate function parameters, API boundaries, and empty arrays.

```typescript
// Inferred automatically
let username = "Sam";   // string
let score = 100;        // number
let isActive = true;    // boolean

// Special TypeScript types
let danger: any = "hello";
danger = 42;
// danger.toUpperCase(); // NO compile error, but CRASHES at runtime! AVOID `any`.

let safeInput: unknown = "hello";
// safeInput.toUpperCase(); // Error! Must narrow before using:
if (typeof safeInput === "string") {
  console.log(safeInput.toUpperCase()); // "HELLO" — completely safe!
}

// `void`: function returns nothing useful
function logMessage(msg: string): void {
  console.log(msg);
}

// `never`: function NEVER finishes normally (throws or infinite loop)
function fail(message: string): never {
  throw new Error(message);
}
```

| Type | Meaning | Safety |
|------|---------|--------|
| `any` | Turns off type checking | Unsafe — avoid |
| `unknown` | "I don't know yet; check before using" | Safe alternative to `any` |
| `void` | Function returns no meaningful value | Standard |
| `never` | Impossible value / unreachable code | Power tool for exhaustiveness |

---

### 1.5 Functions, Control Flow, and Strict Null Checks

With `"strict": true` (which you should **always** enable), `null` and `undefined` are NOT silently allowed inside `string` or `number`.

```typescript
function greet(name: string, title?: string): string {
  // `title` has type `string | undefined`
  if (title) {
    return `Hello, ${title} ${name}`;
  }
  return `Hello, ${name}`;
}

console.log(greet("Patel"));        // "Hello, Patel"
console.log(greet("Patel", "Dr.")); // "Hello, Dr. Patel"

// Function type signature
type MathOp = (a: number, b: number) => number;
const add: MathOp = (a, b) => a + b;
console.log(add(3, 4)); // 7
```

---

## Module 2: Core Foundations

### 2.1 `type` vs. `interface` and Structural Typing

TypeScript uses **structural typing** ("duck typing"): if two objects have the same shape, they are compatible—even if they have different names!

```typescript
interface Point2D {
  x: number;
  y: number;
}

function distanceFromOrigin(p: Point2D): number {
  return Math.hypot(p.x, p.y);
}

const dot = { x: 3, y: 4, label: "A" };
console.log(distanceFromOrigin(dot)); // 5 — works because `dot` has x & y!
```

**When to choose `interface` vs. `type`:**
- **`interface`**: Best for object shapes, class contracts (`implements`), and library APIs (supports declaration merging and `extends`).
- **`type`**: Required for unions (`"a" | "b"`), primitives, tuples, mapped types, conditional types, and intersections.

---

### 2.2 Unions, Intersections, and Literal Types

```typescript
// Literal Types — restrict to exact values
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";

// Union Type (OR: value can be one of several types)
type ID = string | number;

function printId(id: ID): string {
  return typeof id === "string" ? id.toUpperCase() : `#${id}`;
}
console.log(printId("abc")); // "ABC"
console.log(printId(42));    // "#42"

// Intersection Type (AND: combines multiple shapes together)
type Timestamped = { createdAt: Date };
type User = { id: number; name: string };
type StoredUser = User & Timestamped;

const u: StoredUser = { id: 1, name: "Maya", createdAt: new Date() };
console.log(u.name); // "Maya"
```

---

### 2.3 Type Narrowing and Type Guards

**Narrowing** is how you prove to TypeScript that a broad type (`string | number`) is actually a specific type inside an `if` branch.

```typescript
// 1. typeof
function double(v: string | number): string | number {
  return typeof v === "number" ? v * 2 : v + v;
}

// 2. in operator
type Dog = { bark: () => string };
type Cat = { meow: () => string };
function speak(pet: Dog | Cat): string {
  if ("bark" in pet) return pet.bark();
  return pet.meow();
}

// 3. Custom Type Predicate (`value is Type`)
interface ApiError {
  code: number;
  message: string;
}
function isApiError(err: unknown): err is ApiError {
  return (
    typeof err === "object" &&
    err !== null &&
    "code" in err &&
    "message" in err
  );
}

console.log(double(5), double("hi")); // 10 "hihi"
console.log(isApiError({ code: 404, message: "Not found" })); // true
```

---

### 2.4 Arrays, Tuples, `readonly`, and `as const`

```typescript
// Arrays
const scores: number[] = [95, 88, 72];
const tags: readonly string[] = ["ts", "js"]; // tags.push() is a compile error!

// Tuple: fixed length & position-specific types
type Coordinate = [lat: number, lng: number];
const nyc: Coordinate = [40.7128, -74.006];
console.log(nyc[0], nyc[1]); // 40.7128 -74.006

// `as const`: freezes literals and makes everything readonly deeply
const ROLES = ["admin", "editor", "viewer"] as const;
type Role = (typeof ROLES)[number]; // "admin" | "editor" | "viewer"
```

---

### 2.5 Enums vs. `as const` Objects

Traditional TypeScript `enum` emits extra runtime JavaScript code and has quirky reverse-mapping behavior. Modern TypeScript codebases prefer **`as const` objects** (which also work cleanly with `erasableSyntaxOnly` in TS 5.8+!).

```typescript
const OrderStatus = {
  Pending: "PENDING",
  Paid: "PAID",
  Shipped: "SHIPPED",
} as const;

type OrderStatus = (typeof OrderStatus)[keyof typeof OrderStatus];
// Evaluates to: "PENDING" | "PAID" | "SHIPPED"

function canCancel(status: OrderStatus): boolean {
  return status === OrderStatus.Pending;
}

console.log(canCancel(OrderStatus.Pending)); // true
console.log(canCancel(OrderStatus.Shipped)); // false
```

---

### 2.6 Classes and Access Modifiers

```typescript
class Counter {
  // Parameter property shorthand declares & assigns automatically
  constructor(private count: number = 0, public readonly label: string = "default") {}

  increment(): number {
    return ++this.count;
  }

  protected getRaw(): number {
    return this.count;
  }
}

const c = new Counter(5, "visits");
console.log(c.label, c.increment()); // visits 6
// c.count; // Compile error: Property 'count' is private
```

---

## Module 3: Intermediate Builder Level

### 3.1 Generics: Type Variables That Preserve Information

**Analogy: A Labeled Shipping Box**
Instead of wrapping everything in `any` (losing what's inside) or duplicating functions for every type, a **generic `<T>`** acts as a placeholder that locks in the exact type the caller passed in.

```typescript
// Generic function
function firstItem<T>(items: readonly T[]): T | undefined {
  return items[0];
}

const num = firstItem([10, 20, 30]);   // inferred as number | undefined
const str = firstItem(["a", "b"]);     // inferred as string | undefined

// Generic constraint (`extends`)
function getLength<T extends { length: number }>(value: T): number {
  return value.length;
}
console.log(getLength("hello"), getLength([1, 2, 3])); // 5 3

// Generic interface
interface ApiResponse<TData> {
  data: TData;
  status: number;
}

const userRes: ApiResponse<{ id: number; name: string }> = {
  data: { id: 1, name: "Noah" },
  status: 200,
};
console.log(userRes.data.name, num, str); // Noah 10 a
```

---

### 3.2 Built-In Utility Types

| Utility Type | What It Does |
|--------------|--------------|
| `Partial<T>` | Makes all properties optional |
| `Required<T>` | Makes all properties required |
| `Readonly<T>` | Makes all properties readonly |
| `Pick<T, K>` | Keeps only keys `K` |
| `Omit<T, K>` | Removes keys `K` |
| `Record<K, V>` | Object mapping keys `K` to values `V` |
| `ReturnType<F>` | Extracts a function's return type |
| `Parameters<F>` | Extracts a function's parameter tuple |
| `Awaited<T>` | Unwraps a `Promise<T>` to `T` |

```typescript
interface Article {
  id: string;
  title: string;
  body: string;
  published: boolean;
}

type ArticleDraft = Omit<Article, "id" | "published">;
type ArticlePatch = Partial<Pick<Article, "title" | "body" | "published">>;
type CategoryMap = Record<"tech" | "design", number>;

const counts: CategoryMap = { tech: 12, design: 5 };
const patch: ArticlePatch = { title: "Updated Title" };
console.log(counts.tech, patch.title); // 12 Updated Title
```

---

### 3.3 Discriminated Unions & Exhaustiveness Checking

A **discriminated union** pairs multiple object types that share a common literal property (often `kind`, `type`, or `status`). TypeScript automatically narrows the entire object when you check that property!

```typescript
type AsyncState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };

function renderState(state: AsyncState<string[]>): string {
  switch (state.status) {
    case "idle":
      return "Ready to load.";
    case "loading":
      return "Loading...";
    case "success":
      return `Loaded ${state.data.length} items.`;
    case "error":
      return `Error: ${state.message}`;
    default: {
      // Exhaustiveness check: compile error if a new status is added above!
      const _exhaustive: never = state;
      return _exhaustive;
    }
  }
}

console.log(renderState({ status: "success", data: ["a", "b"] }));
// Output: Loaded 2 items.
```

---

### 3.4 Mastering `tsconfig.json`

A clean, modern baseline `tsconfig.json` for production projects:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "outDir": "./dist"
  },
  "include": ["src"]
}
```

**Why these matter:**
- `"strict": true` — Turns on `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, and more.
- `"noUncheckedIndexedAccess": true` — Reading `arr[0]` yields `T | undefined`, preventing out-of-bounds bugs.
- `"verbatimModuleSyntax": true` — Forces explicit `import type { Foo }`, keeping emitted JS clean and fast.

---

### 3.5 Working with APIs & Runtime Validation (Zod)

TypeScript disappears at runtime—so never trust `await res.json() as User` blindly. Validate external data with **Zod** and **infer** your TypeScript type straight from the schema!

```typescript
import { z } from "zod";

const UserSchema = z.object({
  id: z.number().int().positive(),
  name: z.string().min(1),
  email: z.string().email(),
});

// Single source of truth: TS type is automatically derived from the Zod schema!
type User = z.infer<typeof UserSchema>;

function parseUser(raw: unknown): User {
  return UserSchema.parse(raw); // Throws detailed ZodError if invalid
}

// Valid payload succeeds:
const user = parseUser({ id: 1, name: "Ava", email: "ava@example.com" });
console.log(user.name); // "Ava"
```



---

## Module 4: Advanced Mastery

### 4.1 Conditional Types and `infer`

Conditional types act like an `if/else` **at the type level**: `T extends U ? TrueType : FalseType`. Combined with **`infer`**, you can pattern-match and extract pieces out of complex types!

```typescript
// Is T a string?
type IsString<T> = T extends string ? true : false;
type A = IsString<"hi">; // true
type B = IsString<42>;   // false

// Extract the element type of an array (using `infer`)
type ElementOf<T> = T extends readonly (infer E)[] ? E : T;
type E1 = ElementOf<string[]>; // string
type E2 = ElementOf<number>;   // number

// Rebuild ReturnType<F> from scratch!
type MyReturnType<F> = F extends (...args: never[]) => infer R ? R : never;
type R1 = MyReturnType<() => Date>; // Date

// Distributive conditional types (automatically distribute over unions!)
type ToArray<T> = T extends unknown ? T[] : never;
type Arr = ToArray<string | number>; // string[] | number[]
```

---

### 4.2 Mapped Types and Key Remapping

Mapped types loop over every key of an object type to transform it—like `.map()` for types!

```typescript
// Make every property nullable
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

// Remove readonly and optional modifiers with `-`
type Concrete<T> = {
  -readonly [K in keyof T]-?: T[K];
};

// Key Remapping with `as` + Template Literals: generate getter methods!
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person {
  name: string;
  age: number;
}

type PersonGetters = Getters<Person>;
// Result: { getName: () => string; getAge: () => number }
```

---

### 4.3 Template Literal Types

Combine literal strings at the type level using backticks `` ` ``!

```typescript
type Theme = "light" | "dark";
type Size = "sm" | "md" | "lg";

type ButtonVariant = `${Theme}-${Size}`;
// "light-sm" | "light-md" | "light-lg" | "dark-sm" | "dark-md" | "dark-lg"

// Parse route parameters right out of a URL string!
type ExtractParams<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? Param | ExtractParams<Rest>
    : Path extends `${string}:${infer Param}`
      ? Param
      : never;

type Params = ExtractParams<"/users/:userId/posts/:postId">;
// Evaluates to: "userId" | "postId"
```

---

### 4.4 Recursive Types

Types can reference themselves—perfect for trees, JSON values, and deeply nested objects.

```typescript
type JsonValue =
  | string
  | number
  | boolean
  | null
  | JsonValue[]
  | { [key: string]: JsonValue };

const payload: JsonValue = {
  ok: true,
  items: [1, "two", { nested: null }],
};

// DeepReadonly<T>
type DeepReadonly<T> = T extends (...args: never[]) => unknown
  ? T
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

type Frozen = DeepReadonly<{ user: { name: string } }>;
// Frozen["user"]["name"] is readonly!
console.log(payload);
```

---

### 4.5 Variance (Covariance & Contravariance)

Variance explains when a generic type `Box<Sub>` can be assigned to `Box<Super>` (where `Sub` is more specific than `Super`, e.g., `Dog extends Animal`).

- **Covariant (Outputs / return values / readonly):** Preserves direction. A `() => Dog` IS a valid `() => Animal`.
- **Contravariant (Inputs / function parameters):** Reverses direction. A `(a: Animal) => void` IS a valid `(d: Dog) => void`, because anything that handles *all* animals safely handles a dog!
- **Invariant (Both read & write):** Must match exactly.

```typescript
interface Animal { name: string }
interface Dog extends Animal { bark(): void }

// Covariance: return position
const getDog: () => Dog = () => ({ name: "Rex", bark() {} });
const getAnimal: () => Animal = getDog; // OK!

// Contravariance: parameter position (with strictFunctionTypes: true)
const feedAnimal: (a: Animal) => void = (a) => console.log(a.name);
const feedDog: (d: Dog) => void = feedAnimal; // OK!

// Optional TS 4.7+ variance annotations for library clarity & speed:
type Producer<out T> = () => T;
type Consumer<in T> = (value: T) => void;
console.log(getAnimal().name, typeof feedDog); // Rex function
```

---

### 4.6 Branded (Nominal) Types

Because TypeScript is structural, `userId: string` and `orderId: string` are interchangeable—a classic source of swapped-ID bugs. **Branded types** add a zero-runtime-cost phantom tag to make them distinct!

```typescript
declare const __brand: unique symbol;
type Brand<T, Name extends string> = T & { readonly [__brand]: Name };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;

const makeUserId = (id: string): UserId => id as UserId;
const makeOrderId = (id: string): OrderId => id as OrderId;

function cancelOrder(userId: UserId, orderId: OrderId) {
  console.log(`User ${userId} canceled order ${orderId}`);
}

const uid = makeUserId("u_123");
const oid = makeOrderId("o_456");

cancelOrder(uid, oid); // OK!
// cancelOrder(oid, uid); // COMPILE ERROR: OrderId is not assignable to UserId!
```

---

### 4.7 Declaration Files (`.d.ts`) and Module Augmentation

`.d.ts` files describe the types of plain JavaScript libraries without emitting any runtime code.

```typescript
// global.d.ts — describe a global variable injected by a script tag
declare global {
  interface Window {
    __APP_VERSION__: string;
  }
}

// module augmentation — extend a third-party module's types safely
declare module "express-serve-static-core" {
  interface Request {
    requestId?: string;
  }
}

export {}; // Makes this file a module so `declare global` works!
```

---

### 4.8 TypeScript 5.x Features (`satisfies`, `NoInfer`, `const` Type Params, `erasableSyntaxOnly`)

**1. `satisfies` (TS 4.9+) — Validate a shape WITHOUT widening literal types:**
```typescript
type Palette = Record<string, string | [number, number, number]>;

const colors = {
  red: [255, 0, 0],
  green: "#00ff00",
} satisfies Palette;

// colors.red is inferred as [number, number, number], NOT string | [number, number, number]!
console.log(colors.red[0]);           // OK!
console.log(colors.green.toUpperCase()); // "#00FF00" — OK!
```

**2. `const` Type Parameters (TS 5.0+) — Preserve exact literals automatically:**
```typescript
function defineRoutes<const T extends readonly string[]>(routes: T): T {
  return routes;
}
const routes = defineRoutes(["/", "/about", "/pricing"]);
// Inferred as readonly ["/", "/about", "/pricing"] — no `as const` needed at call site!
console.log(routes[1]); // "/about"
```

**3. `NoInfer<T>` (TS 5.4+) — Prevent a parameter from polluting generic inference:**
```typescript
function pickTheme<T extends string>(themes: readonly T[], defaultTheme: NoInfer<T>): T {
  return defaultTheme;
}

// Error! "purple" is NOT in ["light", "dark"]!
// Without NoInfer, TS would widen T to "light" | "dark" | "purple".
const active = pickTheme(["light", "dark"], "dark");
console.log(active); // "dark"
```

**4. `erasableSyntaxOnly` (TS 5.8+):**
Compiler flag that disallows non-erasable TypeScript syntax (`enum`, `namespace` with runtime code, parameter properties) so your `.ts` files can run **directly in Node.js** with zero build step via type stripping!

---

## Module 5: 3 Progressive Mini-Projects

### Project 1 (Beginner): Typed Expense Calculator

**Concepts practiced:** Interfaces, literal unions, typed array methods, strict null handling.

```typescript
// expense-calc.ts — Run with: npx tsx expense-calc.ts
type Category = "food" | "travel" | "utilities" | "other";

interface Expense {
  id: string;
  label: string;
  amount: number;
  category: Category;
}

function summarizeExpenses(expenses: readonly Expense[]) {
  const byCategory: Record<Category, number> = {
    food: 0,
    travel: 0,
    utilities: 0,
    other: 0,
  };

  let total = 0;
  for (const exp of expenses) {
    total += exp.amount;
    byCategory[exp.category] += exp.amount;
  }

  return { total, byCategory };
}

const list: Expense[] = [
  { id: "1", label: "Groceries", amount: 85.5, category: "food" },
  { id: "2", label: "Train pass", amount: 42, category: "travel" },
  { id: "3", label: "Coffee", amount: 6.5, category: "food" },
];

const summary = summarizeExpenses(list);
console.log(`Total: $${summary.total.toFixed(2)}`);
console.log("By category:", summary.byCategory);
```

**Output:**
```text
Total: $134.00
By category: { food: 92, travel: 42, utilities: 0, other: 0 }
```

---

### Project 2 (Intermediate): Type-Safe API Client & State Machine

**Concepts practiced:** Generics, discriminated unions, `Result<T, E>` pattern, exhaustiveness checks.

```typescript
// api-client.ts — Run with: npx tsx api-client.ts
type Result<T, E = string> =
  | { ok: true; value: T }
  | { ok: false; error: E };

interface UserDto {
  id: number;
  name: string;
}

async function safeJson<T>(
  fetcher: () => Promise<{ ok: boolean; status: number; json(): Promise<unknown> }>,
  validate: (raw: unknown) => raw is T
): Promise<Result<T>> {
  try {
    const res = await fetcher();
    if (!res.ok) {
      return { ok: false, error: `HTTP error ${res.status}` };
    }
    const raw = await res.json();
    if (!validate(raw)) {
      return { ok: false, error: "Invalid payload shape" };
    }
    return { ok: true, value: raw };
  } catch (err) {
    return { ok: false, error: err instanceof Error ? err.message : "Unknown error" };
  }
}

function isUserDto(raw: unknown): raw is UserDto {
  return (
    typeof raw === "object" &&
    raw !== null &&
    typeof (raw as Record<string, unknown>).id === "number" &&
    typeof (raw as Record<string, unknown>).name === "string"
  );
}

(async () => {
  const result = await safeJson(
    async () => ({
      ok: true,
      status: 200,
      json: async () => ({ id: 7, name: "Lin" }),
    }),
    isUserDto
  );

  if (result.ok) {
    console.log("Loaded user:", result.value.name);
  } else {
    console.error("Failed:", result.error);
  }
})();
```

**Output:**
```text
Loaded user: Lin
```

---

### Project 3 (Advanced): Type-Safe Event Bus & Dot-Path Getter

**Concepts practiced:** Mapped keys, generic inference, template literal recursive path types.

```typescript
// event-bus.ts — Run with: npx tsx event-bus.ts
class TypedEventBus<Events extends Record<string, unknown>> {
  private listeners = new Map<keyof Events, Set<(payload: never) => void>>();

  on<K extends keyof Events>(event: K, handler: (payload: Events[K]) => void): () => void {
    const set = this.listeners.get(event) ?? new Set();
    set.add(handler as (payload: never) => void);
    this.listeners.set(event, set);
    return () => set.delete(handler as (payload: never) => void);
  }

  emit<K extends keyof Events>(event: K, payload: Events[K]): void {
    const set = this.listeners.get(event);
    if (!set) return;
    for (const handler of set) {
      (handler as (payload: Events[K]) => void)(payload);
    }
  }
}

// Recursive Dot-Path Type for autocomplete on nested objects!
type DotPath<T> = T extends object
  ? {
      [K in keyof T & string]: T[K] extends object
        ? K | `${K}.${DotPath<T[K]>}`
        : K;
    }[keyof T & string]
  : never;

function getPath<T extends object, P extends DotPath<T>>(obj: T, path: P): unknown {
  return path.split(".").reduce<unknown>(
    (acc, key) => (acc && typeof acc === "object" ? (acc as Record<string, unknown>)[key] : undefined),
    obj
  );
}

// Demo
interface AppEvents {
  login: { userId: string };
  logout: { reason: string };
}

const bus = new TypedEventBus<AppEvents>();
bus.on("login", (e) => console.log(`User logged in: ${e.userId}`));
bus.emit("login", { userId: "u_42" });

const config = { server: { host: "localhost", port: 3000 } };
console.log("Host:", getPath(config, "server.host")); // Full autocomplete!
```

**Output:**
```text
User logged in: u_42
Host: localhost
```


---

## Module 6: 10 Practice Exercises with Complete Solutions

Try solving each exercise in TypeScript with `"strict": true` before checking the solution!

### Exercise 1: Safe `pluck` Function (Beginner–Intermediate)
Write a generic `pluck(items, key)` that returns an array of values for that key with the exact value type preserved.

**Solution:**
```typescript
function pluck<T, K extends keyof T>(items: readonly T[], key: K): T[K][] {
  return items.map((item) => item[key]);
}

const users = [
  { id: 1, name: "Ava" },
  { id: 2, name: "Leo" },
];
const names = pluck(users, "name"); // inferred as string[]
console.log(names); // ["Ava", "Leo"]
```

---

### Exercise 2: Non-Empty Array Type (Beginner–Intermediate)
Define a `NonEmptyArray<T>` type and a `head` function that is guaranteed to return `T` (never `undefined`).

**Solution:**
```typescript
type NonEmptyArray<T> = [T, ...T[]];

function head<T>(arr: NonEmptyArray<T>): T {
  return arr[0];
}

console.log(head(["first", "second"])); // "first" (typed as string!)
// head([]); // Compile error!
```

---

### Exercise 3: Exhaustive Shape Area Calculator (Intermediate)
Model `circle`, `rectangle`, and `triangle` as a discriminated union and write `area(shape)`.

**Solution:**
```typescript
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rectangle"; width: number; height: number }
  | { kind: "triangle"; base: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
    case "triangle":
      return 0.5 * shape.base * shape.height;
    default: {
      const _never: never = shape;
      return _never;
    }
  }
}

console.log(area({ kind: "rectangle", width: 4, height: 5 })); // 20
```

---

### Exercise 4: Implement `MyPick<T, K>` from Scratch (Intermediate)
Rebuild TypeScript's built-in `Pick` utility type using a mapped type.

**Solution:**
```typescript
type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};

interface Book {
  id: number;
  title: string;
  pages: number;
}
type BookSummary = MyPick<Book, "title" | "pages">;
const b: BookSummary = { title: "TS Handbook", pages: 240 };
console.log(b);
```

---

### Exercise 5: Type-Safe `groupBy` (Intermediate)
Write `groupBy<T, K extends PropertyKey>(items, keyFn)` returning `Partial<Record<K, T[]>>`.

**Solution:**
```typescript
function groupBy<T, K extends PropertyKey>(
  items: readonly T[],
  keyFn: (item: T) => K
): Partial<Record<K, T[]>> {
  const groups: Partial<Record<K, T[]>> = {};
  for (const item of items) {
    const key = keyFn(item);
    (groups[key] ??= []).push(item);
  }
  return groups;
}

const grouped = groupBy(
  [
    { role: "admin", name: "A" },
    { role: "user", name: "B" },
  ],
  (u) => u.role
);
console.log(grouped.admin?.length); // 1
```

---

### Exercise 6: Extract `Promise` Inner Type Recursively (Advanced)
Write `DeepAwaited<T>` that unwraps nested Promises like `Promise<Promise<string>>` → `string`.

**Solution:**
```typescript
type DeepAwaited<T> = T extends PromiseLike<infer Inner>
  ? DeepAwaited<Inner>
  : T;

type Result = DeepAwaited<Promise<Promise<number>>>; // number
const val: Result = 42;
console.log(val);
```

---

### Exercise 7: Make Specific Keys Optional (`PartialBy<T, K>`) (Advanced)
Create a utility type that makes ONLY keys `K` optional while keeping all other keys required.

**Solution:**
```typescript
type PartialBy<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;

interface CreateUserInput {
  id: string;
  name: string;
  bio: string;
}
type DraftUser = PartialBy<CreateUserInput, "id" | "bio">;
const draft: DraftUser = { name: "Elena" }; // OK!
console.log(draft);
```

---

### Exercise 8: Assert Function (`assertDefined`) (Advanced)
Write an assertion function `assertDefined<T>(val, msg)` that throws if `val` is `null` or `undefined` and narrows `val` for all code after it.

**Solution:**
```typescript
function assertDefined<T>(
  value: T,
  message = "Expected value to be defined"
): asserts value is NonNullable<T> {
  if (value === null || value === undefined) {
    throw new Error(message);
  }
}

const maybeName: string | null = "Sam";
assertDefined(maybeName);
console.log(maybeName.toUpperCase()); // "SAM" — narrowed to string!
```

---

### Exercise 9: Branded Email Type with Runtime Guard (Advanced)
Create a branded `Email` type that can only be constructed through a validator function.

**Solution:**
```typescript
declare const emailBrand: unique symbol;
type Email = string & { readonly [emailBrand]: "Email" };

function parseEmail(raw: string): Email {
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(raw)) {
    throw new Error(`Invalid email: ${raw}`);
  }
  return raw as Email;
}

function sendWelcome(to: Email) {
  console.log(`Welcome email queued for ${to}`);
}

sendWelcome(parseEmail("dev@example.com"));
```

---

### Exercise 10: Strict `EventHandler` Map Using Template Literals (Advanced)
Transform a union of event names `"click" | "focus" | "blur"` into handler prop names `"onClick" | "onFocus" | "onBlur"`.

**Solution:**
```typescript
type EventName = "click" | "focus" | "blur";
type EventHandlerMap = {
  [E in EventName as `on${Capitalize<E>}`]?: () => void;
};

const handlers: EventHandlerMap = {
  onClick: () => console.log("clicked!"),
  onFocus: () => console.log("focused!"),
};
handlers.onClick?.(); // "clicked!"
```

---

## Module 7: Common Beginner Mistakes & Mastery Checklist

### Top 10 Common TypeScript Mistakes (and Fixes)

| # | Mistake | Why It Hurts | The Fix |
|---|---------|--------------|---------|
| 1 | Using `any` to silence compiler errors | Disables all safety; bugs slip to runtime | Use `unknown` + narrowing or a proper interface |
| 2 | Overusing `as User` type assertions | Lies to the compiler without checking runtime data | Validate with type guards or Zod |
| 3 | Leaving `"strict": false` in `tsconfig.json` | Misses `null`/`undefined` crashes and implicit `any` | Always enable `"strict": true` from day one |
| 4 | Annotating obvious literals (`const x: number = 5`) | Visual noise with zero extra safety | Let TypeScript infer; annotate boundaries & APIs |
| 5 | Using `!` (non-null assertion) everywhere | Causes runtime `Cannot read properties of undefined` | Narrow with `if (x)` or use optional chaining `?.` |
| 6 | Trusting `await res.json()` as typed data | API changes break your app silently | Parse with Zod (`Schema.parse(raw)`) |
| 7 | Using `Object` or `{}` as a type | Matches primitives like `42` and `"hi"` too! | Use `Record<string, unknown>` for plain objects |
| 8 | Confusing `enum` runtime cost | Emits extra JS & breaks `erasableSyntaxOnly` | Prefer `as const` objects + derived union types |
| 9 | Missing exhaustiveness checks in `switch` | New union members go unhandled silently | Assign default case to `const _never: never = x` |
| 10 | Copying giant types instead of using utilities | Types drift out of sync | Compose with `Pick`, `Omit`, `Partial`, and `infer` |

### Self-Assessment Mastery Checklist

**Level 1 — Beginner Ready**
- [ ] I can initialize a TS project, enable `strict: true`, and run files with `tsx` or `tsc`.
- [ ] I understand that types are erased at compile time and do not run in the browser.
- [ ] I can explain when to use `unknown` instead of `any`, and what `void`/`never` mean.

**Level 2 — Core Foundations Ready**
- [ ] I know when to use `interface` vs. `type` and understand structural typing.
- [ ] I can narrow unions safely with `typeof`, `in`, and custom `value is Type` predicates.
- [ ] I use `readonly`, tuples, and `as const` objects instead of messy runtime enums.

**Level 3 — Intermediate Builder Ready**
- [ ] I can write generic functions and interfaces with `extends` constraints.
- [ ] I use `Partial`, `Pick`, `Omit`, `Record`, `ReturnType`, and `Awaited` fluently.
- [ ] I model states with discriminated unions and exhaustiveness checks.
- [ ] I validate external API payloads at runtime with Zod and infer TS types from schemas.

**Level 4 — Advanced Mastery Ready**
- [ ] I can read and write conditional types with `infer`, mapped types with `as` remapping, and template literal types.
- [ ] I understand covariance (outputs) vs. contravariance (inputs) and recursive types.
- [ ] I prevent swapped-primitive bugs with branded types.
- [ ] I use `.d.ts` files, module augmentation, `satisfies`, `const` type parameters, `NoInfer`, and `erasableSyntaxOnly`.

---

*Congratulations on completing the TypeScript Learning Guide! Build real projects, keep `strict: true` turned on, and let the compiler be your favorite pair programmer.*
