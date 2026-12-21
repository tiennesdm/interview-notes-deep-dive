# TypeScript Interview Bible — Basic to Advanced to Staff

> **Exhaustive Engineering Reference & Interview Preparation Guide**  
> **Target Roles:** Frontend Engineer · Full-Stack Engineer · Backend Node.js Engineer · Staff / Principal Engineer · Platform / DX Architect  
> **TypeScript Coverage:** TS 4.x Core through TS 5.x (including 5.0–5.8 idioms: `const` type parameters, `using`, `NoInfer`, `isolatedDeclarations`, `verbatimModuleSyntax`)  
> **Difficulty Progression:**  
> 🟢 **Basic** (Fundamentals, syntax, everyday typing) → 🟡 **Intermediate** (Narrowing, generics, variance, strictness) → 🟠 **Advanced** (Type-level programming, conditional/mapped/template types, internals) → 🔴 **Staff / Architect** (Compiler performance, monorepo architecture, API design, migration strategy)

---

## Complete Table of Contents

1. [Part 1: Type System Fundamentals](#part-1-type-system-fundamentals)
   - 1.1 Structural vs Nominal Typing (Duck Typing with Static Guarantees)
   - 1.2 Top & Bottom Types (`any`, `unknown`, `never`, `void`, `object`, `{}`)
   - 1.3 Primitives, Literal Types, Tuples & Readonly Arrays
   - 1.4 `type` vs `interface` (Merging, Extensibility, Error Ergonomics, Performance)
   - 1.5 Unions, Intersections & Discriminability
   - 1.6 `enum` vs `as const` Objects (Runtime Emit, Tree-Shaking, Safety)
   - 1.7 Strictness Flags & Compiler Hygiene
2. [Part 2: Narrowing, Functions & Generics](#part-2-narrowing-functions--generics)
   - 2.1 Control Flow Analysis (CFA) & Type Narrowing
   - 2.2 Discriminated Unions & Exhaustiveness Checking with `never`
   - 2.3 Type Predicates (`x is T`) & Assertion Functions (`asserts x is T`)
   - 2.4 Function Overloads vs Union Parameters
   - 2.5 Typing `this` Parameters
   - 2.6 Generics, Constraints (`extends`) & Default Type Parameters
   - 2.7 Variance (Covariance, Contravariance, Invariance, Bivariance, `in`/`out`)
3. [Part 3: Advanced Type-Level Programming (Type Gymnastics)](#part-3-advanced-type-level-programming-type-gymnastics)
   - 3.1 `keyof`, `typeof` & Indexed Access Types (`T[K]`)
   - 3.2 Conditional Types & Distributive Conditional Types (`[T] extends [U]`)
   - 3.3 The `infer` Keyword & Extraction Patterns
   - 3.4 Mapped Types, Modifiers (`+`/`-`) & Key Remapping (`as`)
   - 3.5 Template Literal Types (Routes, Events, Case Conversions)
   - 3.6 Recursive Conditional Types & Tail-Recursion Optimization
   - 3.7 Built-in Utility Types Implemented from Scratch
   - 3.8 Branded / Opaque Nominal Types
   - 3.9 The `satisfies` Operator & Higher-Order Type Patterns
4. [Part 4: Compiler Internals, Architecture & Production](#part-4-compiler-internals-architecture--production)
   - 4.1 The `tsc` Pipeline: Scanner → Parser → Binder → Checker → Emitter
   - 4.2 `tsconfig.json` Mastery (`module`, `moduleResolution`, Composite Builds, Hygiene)
   - 4.3 Ambient Declarations (`.d.ts`) & Module Augmentation
   - 4.4 Monorepo TypeScript Performance Diagnostics
   - 4.5 Runtime Validation Synergy (`zod`, `valibot`, `io-ts`)
   - 4.6 TypeScript 5.x Key Features
   - 4.7 Incremental Migration Strategy: JavaScript → TypeScript
5. [Part 5: Mermaid Architecture Diagrams](#part-5-mermaid-architecture-diagrams)
   - 5.1 `tsc` Compiler Pipeline
   - 5.2 Type Hierarchy Lattice (`unknown` → Types → `never`)
   - 5.3 Variance Direction Diagram
6. [Part 6: 35+ Deep Interview Questions & Answers](#part-6-35-deep-interview-questions--answers)
   - Basic (Q1–Q10)
   - Intermediate (Q11–Q20)
   - Advanced (Q21–Q28)
   - Staff / Architect (Q29–Q36)
7. [Part 7: 15 Type-Level Coding Challenges](#part-7-15-type-level-coding-challenges)
8. [Part 8: Common Pitfalls, Anti-Patterns & 2-Minute Cheat Sheet](#part-8-common-pitfalls-anti-patterns--2-minute-cheat-sheet)

---

## Part 1: Type System Fundamentals

### 1.1 Structural vs Nominal Typing

TypeScript uses a **structural type system** (often called static duck typing). Two types are compatible if their **shapes** (properties, method signatures, and types) are compatible — **not** because they share the same declaration name or explicit `implements` clause.

By contrast, Java, C#, Rust, and Go (for defined named types) are **nominal** (or mostly nominal): two classes `UserId` and `OrderId` with identical fields are incompatible unless they share an inheritance relationship.

```ts
interface Point2D {
  x: number;
  y: number;
}

class Vector2D {
  constructor(public x: number, public y: number) {}
}

function magnitude(p: Point2D): number {
  return Math.hypot(p.x, p.y);
}

// Allowed in TS: structural match, even though Vector2D never wrote `implements Point2D`
magnitude(new Vector2D(3, 4));
magnitude({ x: 3, y: 4 });
```

#### Excess Property Checking (Freshness)

A classic interview trap: if TypeScript is purely structural, why does this fail?

```ts
const p1: Point2D = { x: 1, y: 2, z: 3 }; // ❌ Error: Object literal may only specify known properties

const extra = { x: 1, y: 2, z: 3 };
const p2: Point2D = extra; // ✅ Allowed! Assignable because `extra` is NOT a fresh object literal
```

**Explanation:** TypeScript applies **excess property checking** exclusively to *fresh object literals* directly assigned to a target type (variable initializer, return value, function argument). This catches typos like `{ colour: "red" }` when `{ color: string }` is expected, while keeping subtyping structural for variables.

#### Open vs Closed Types & Private Fields

One place TypeScript behaves **nominally** is classes with `private` or `protected` members (or ECMAScript `#private` fields). Two separate classes with identical `private id: number` are **not** mutually assignable because their private brands originate from different declarations.

---

### 1.2 Top & Bottom Types (`any`, `unknown`, `never`, `void`, `object`, `{}`)

Understanding the type lattice is foundational for answering both basic and advanced interview questions.

| Type | Kind | Assignable *from* anything? | Assignable *to* anything? | Typical Use Case |
|---|---|---|---|---|
| `any` | Escape hatch (unsound top & bottom) | Yes | Yes | Gradual JS migration (avoid in app code) |
| `unknown` | **True Top Type** (safe) | Yes | Only `unknown` & `any` | Untrusted input (JSON, `catch (err)`, IPC) |
| `never` | **True Bottom Type** (empty set) | No (only `never`) | Yes | Exhaustiveness checks, throwing functions, filtering unions |
| `void` | Absence of useful return value | `undefined` (and `void` fn return) | Only `void`, `unknown`, `any` | Functions whose return value is ignored |
| `object` | Non-primitive values | Any non-primitive | `object`, `unknown`, `any` | Constraining `WeakMap` keys, generic object helpers |
| `{}` | Any non-nullish value | Everything **except** `null` & `undefined` | `{}`, `unknown`, `any` | Rarely used directly; often a bug when meant as "empty object" |

```ts
// `unknown` forces narrowing before usage:
function parseInput(raw: unknown): string {
  if (typeof raw === "string") return raw.trim();
  throw new Error("Expected string");
}

// `void` special contextual rule for callbacks:
type SideEffect = () => void;
const logger: SideEffect = () => 42; // ✅ Legal! Caller ignores the return value.
const x = logger(); // type of x is `void`, not `number`

// `{}` vs `Record<string, never>` vs `object`:
const a: {} = 123;          // ✅ primitives match `{}`!
const b: object = 123;      // ❌ number is primitive
const c: Record<string, never> = { foo: 1 }; // ❌ truly empty object
```

> **Interview Tip:** Why does `type T = {} & null` collapse to `never`? Because `{}` represents the set of all non-nullish values (`string | number | boolean | symbol | bigint | object`), and its intersection with `null` is the empty set (`never`).

---

### 1.3 Primitives, Literal Types, Tuples & Readonly Arrays

#### Primitives vs Boxed Wrappers
Always use lowercase `string`, `number`, `boolean`, `symbol`, `bigint`. Uppercase `String`, `Number`, `Boolean`, `Object` are JS wrapper object interfaces and allow weird assignments (`const s: String = new String("hi")`).

#### Literal Types & Widening
```ts
let a = "hello";   // widened to `string` (mutable binding)
const b = "hello"; // narrowed to literal `"hello"` (immutable binding)

const cfg = { env: "prod" };           // { env: string } (object props widen!)
const cfgConst = { env: "prod" } as const; // { readonly env: "prod" }
```

`as const` performs **deep readonly literal assertion**:
- Primitives stay literal types.
- Object properties become `readonly` and literal.
- Array literals become `readonly` tuples.

#### Tuples & Labeled / Variadic Tuples
```ts
type Pair = [first: string, second: number];
type OptionalEnd = [id: number, label?: string];
type Variadic = [head: string, ...middle: number[], tail: boolean];

// Readonly tuple prevents .push(), .pop(), and index mutation:
const coords: readonly [number, number] = [37.77, -122.41];
// coords.push(0); // ❌ Property 'push' does not exist
```

Notice `readonly T[]` is the **supertype** of `T[]`: you can pass a mutable `number[]` to a function expecting `readonly number[]`, but not vice versa.

---

### 1.4 `type` vs `interface`

| Capability | `interface` | `type` (Type Alias) |
|---|---|---|
| Describe object shape | Yes | Yes |
| Primitives, unions, tuples, mapped/conditional types | No | **Yes** |
| Declaration merging (same scope) | **Yes** | No (duplicate identifier error) |
| Extension syntax | `extends` | `&` (intersection) |
| Recursive self-reference | Yes | Yes |
| Error message readability | Often shows interface name | Sometimes expands inline |
| Checker performance (large graphs) | **Faster** (cached by identity, conflict checks on `extends`) | Slightly slower on huge `&` chains (flattens eagerly on checks) |

#### Critical Semantic Difference: Conflicting Properties
```ts
interface Base {
  id: string;
}
// ❌ Immediate compile error on declaration:
// interface Bad extends Base { id: number; }

type BadIntersection = Base & { id: number };
// ✅ Allowed! `id` silently becomes `string & number` => `never`.
// Errors only appear later when someone tries to construct the value.
```

#### Declaration Merging Use Case
Used heavily for library augmentation (e.g., adding `user` to Express `Request`, or custom theme tokens to `styled-components`/`@mui`):
```ts
declare global {
  interface Window {
    __APP_VERSION__: string;
  }
}
```

**Rule of Thumb (Staff-level API design):**
- Use `interface` for public object contracts, class shapes, and extensible plugin APIs.
- Use `type` for unions, intersections, tuples, utility types, and function signatures.

---

### 1.5 Unions, Intersections & Discriminability

Think in **set theory**:
- **Union (`A | B`)** = elements in A **or** B. You can only safely access properties common to *both* without narrowing.
- **Intersection (`A & B`)** = elements in A **and** B. Has properties from *both*.

For object types, `A & B` has *more* required properties (so it is a **smaller** set of valid runtime values — a subtype of both `A` and `B`).

```ts
type A = { a: string; shared: string | number };
type B = { b: number; shared: number | boolean };
type AB = A & B;
// { a: string; b: number; shared: number }
```

---

### 1.6 `enum` vs `as const` Objects

TypeScript `enum` is one of the very few features that **emits runtime JavaScript code** (violating the "type erasure" mental model).

```ts
// Traditional enum emits an IIFE with reverse mappings (for numeric enums)
enum Status {
  Pending = 0,
  Done = 1,
}
// Problem 1: In TS < 5.0, ANY number was assignable to numeric enum Status!
// Problem 2: Numeric enums have reverse mappings (Status[0] === "Pending"), hurting tree-shaking.
// Problem 3: String enums are NOMINAL — "done" is not assignable to StringStatus.Done.

// Preferred modern alternative: `as const` object + derived union type
const STATUS = {
  Pending: "pending",
  Done: "done",
} as const;

type Status = (typeof STATUS)[keyof typeof STATUS]; // "pending" | "done"
```

| Aspect | `enum` | `const enum` | `as const` Object |
|---|---|---|---|
| Runtime JS emit | Yes (IIFE) | Inlined away | Plain object (tree-shakeable) |
| Works with `isolatedModules` / SWC / esbuild | Yes | **No / fragile** | **Yes** |
| Works with `erasableSyntaxOnly` (TS 5.8+) | **No** | **No** | **Yes** |
| Nominal safety | Yes (string enums) | Yes | Structural (literal union) |
| Zero-cost autocomplete + runtime iteration | Awkward (`Object.values` includes reverse keys for numeric) | Cannot iterate | Clean `Object.values(STATUS)` |

---

### 1.7 Strictness Flags & Compiler Hygiene

Always enable `"strict": true` in production projects. It is an umbrella flag covering:
1. `strictNullChecks`: `null` and `undefined` are distinct types (prevents the billion-dollar mistake).
2. `noImplicitAny`: Forbids silent fallback to `any` when inference fails.
3. `strictFunctionTypes`: Enforces contravariant parameter checks for function types (not methods).
4. `strictBindCallApply`: Strictly type-checks `.bind`, `.call`, and `.apply`.
5. `strictPropertyInitialization`: Class properties must be initialized in declaration or constructor.
6. `noImplicitThis`: Flags `this` with implicit `any`.
7. `alwaysStrict`: Parses in strict mode and emits `"use strict"`.
8. `useUnknownInCatchVariables`: Types `catch (err)` as `unknown` instead of `any`.

#### High-Signal Extra Flags (NOT included in `"strict": true`!)
- **`noUncheckedIndexedAccess`**: Indexing `arr[0]` or `record[key]` yields `T | undefined` instead of `T`. Single best bug-preventer for real-world apps.
- **`exactOptionalPropertyTypes`**: Distinguishes `{ a?: string }` (property may be *omitted*) from `{ a?: string | undefined }` (property may be explicitly set to `undefined`). Prevents subtle bugs with `Object.keys`, `in`, and spread `{ ...defaults, ...overrides }`.
- **`noImplicitOverride`**: Requires the `override` keyword when subclassing methods.
- **`noPropertyAccessFromIndexSignature`**: Requires `obj["foo"]` instead of `obj.foo` when accessed via an index signature.

---

## Part 2: Narrowing, Functions & Generics

### 2.1 Control Flow Analysis (CFA) & Type Narrowing

TypeScript's Control Flow Analysis tracks reachability and type refinements across branches (`if`, `else`, `switch`, ternary, `return`, `throw`, loops, short-circuit `&&`/`||`, and assignments).

Built-in narrowing constructs:
1. **`typeof` guard**: `typeof x === "string" | "number" | "bigint" | "boolean" | "symbol" | "undefined" | "object" | "function"`.
   - Classic JS quirk: `typeof null === "object"`. Check `x !== null && typeof x === "object"`.
2. **Truthiness narrowing**: `if (x)` strips `null | undefined | 0 | "" | false | NaN | 0n`.
   - Watch out: `if (count)` unintentionally excludes `0`! Prefer `count !== undefined`.
3. **Equality narrowing**: `x === y`, `x == null` (conveniently checks *both* `null` and `undefined`).
4. **`in` operator narrowing**: `"swim" in animal` narrows unions to members having property `swim`.
5. **`instanceof` narrowing**: checks prototype chain (`err instanceof ApiError`). Note: fails across realms/iframes or with plain deserialized JSON.

---

### 2.2 Discriminated Unions & Exhaustiveness Checking with `never`

A **discriminated union** pairs object union members with a shared **literal discriminant property** (e.g. `kind`, `type`, `status`, `ok`).

```ts
type AsyncState<T, E = Error> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: E };

function assertNever(x: never, message?: string): never {
  throw new Error(message ?? `Unhandled variant: ${JSON.stringify(x)}`);
}

function renderState<T>(state: AsyncState<T>): string {
  switch (state.status) {
    case "idle":
      return "Ready";
    case "loading":
      return "Loading...";
    case "success":
      return `Loaded: ${String(state.data)}`;
    case "error":
      return `Failed: ${state.error.message}`;
    default:
      // If a new union variant is added later, TS flags this line at compile time!
      return assertNever(state);
  }
}
```

> **Why `AsyncState<T>` beats boolean bags (`{ loading: boolean; data?: T; error?: E }`)**: Impossible states like `{ loading: true, error: new Error(), data: item }` become **unrepresentable** at the type level.

---

### 2.3 Type Predicates (`x is T`) & Assertion Functions (`asserts x is T`)

#### User-Defined Type Guard (Type Predicate)
```ts
interface Cat {
  meow(): void;
}

function isCat(x: unknown): x is Cat {
  return (
    typeof x === "object" &&
    x !== null &&
    "meow" in x &&
    typeof (x as Cat).meow === "function"
  );
}

// Automatically narrows `.filter()` arrays (inferred automatically in TS 5.5+ for simple guards!)
const cats = animals.filter(isCat); // Cat[]
```

> **Danger:** TypeScript does **not** verify that your predicate body actually proves `x is Cat`. A lying predicate (`return true`) introduces silent unsoundness.

#### Assertion Functions
```ts
function assertNonNull<T>(
  value: T,
  message = "Expected non-null value"
): asserts value is NonNullable<T> {
  if (value === null || value === undefined) {
    throw new Error(message);
  }
}

// Important caveat: assertion functions MUST have an explicit type annotation
// (cannot be an arrow function assigned to an unannotated `const`!).
function handleUser(user: User | null) {
  assertNonNull(user);
  console.log(user.name); // narrowed to `User` for the remainder of the scope
}
```

---

### 2.4 Function Overloads vs Union Parameters

Use **union parameters** whenever possible — they are simpler, compose better, and accept union-typed callers directly.

```ts
// ❌ Unnecessary overload:
function len(s: string): number;
function len(arr: unknown[]): number;
function len(x: string | unknown[]): number {
  return x.length;
}
declare const input: string | unknown[];
len(input); // ❌ Error! Overloads don't automatically accept union of signatures!

// ✅ Better: single union parameter
function lenBetter(x: string | unknown[]): number {
  return x.length;
}
lenBetter(input); // ✅ Works cleanly
```

Use **function overloads** (or conditional return types) when the **return type depends on the input type**:
```ts
function parse(input: string): number;
function parse(input: string, radix: 16): bigint;
function parse(input: string, radix?: number): number | bigint {
  return radix === 16 ? BigInt(`0x${input}`) : Number(input);
}
```

Remember: the **implementation signature** is NOT visible to external callers; only the overload signatures are part of the public contract.

---

### 2.5 Typing `this` Parameters

In TypeScript, a fake first parameter named `this` specifies the expected `this` context of a function. It is completely erased during emit.

```ts
interface Counter {
  count: number;
  inc(this: Counter, by?: number): void;
}

const counter: Counter = {
  count: 0,
  inc(by = 1) {
    this.count += by;
  },
};

const fn = counter.inc;
// fn(); // ❌ Error: The 'this' context of type 'void' is not assignable to 'Counter'

// Standalone callback typing:
function onClick(this: HTMLElement, ev: MouseEvent) {
  console.log(this.tagName, ev.clientX);
}
```

---

### 2.6 Generics, Constraints (`extends`) & Default Type Parameters

Generics preserve **relationships** between input and output types without losing type information to `any`.

```ts
// Constraint with `extends` and `keyof`:
function pickProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// Default type parameter:
interface ApiResponse<TData = unknown, TMeta = Record<string, unknown>> {
  data: TData;
  meta: TMeta;
}
const raw: ApiResponse = { data: "ok", meta: {} };

// Golden rule of generics:
// If a type parameter appears ONLY ONCE in the function signature,
// you probably don't need a generic!
function bad<T extends string>(s: T): number { return s.length; } // unnecessary
function good(s: string): number { return s.length; }            // clean
```

---

### 2.7 Variance (Covariance, Contravariance, Invariance, Bivariance)

Variance answers: **If `Dog` is a subtype of `Animal` (`Dog <: Animal`), how does `F<Dog>` relate to `F<Animal>`?**

| Variance | Relation | Typical Position | Example |
|---|---|---|---|
| **Covariant** (`out`) | `F<Dog> <: F<Animal>` | **Output / Producer** (return types, `readonly` properties) | `() => Dog` assignable to `() => Animal` |
| **Contravariant** (`in`) | `F<Animal> <: F<Dog>` | **Input / Consumer** (function parameters) | `(a: Animal) => void` assignable to `(d: Dog) => void` |
| **Invariant** (`in out`) | Neither direction | **Both read & write** (mutable containers, getter+setter) | `(x: T) => T` |
| **Bivariant** | Both directions (unsound!) | Legacy TS method syntax | `{ feed(a: Animal): void }` vs `{ feed(d: Dog): void }` |

#### Why Function Parameters Are Contravariant
```ts
class Animal { name = ""; }
class Dog extends Animal { bark() {} }

type HandleDog = (d: Dog) => void;
const handleAnimal: (a: Animal) => void = (a) => console.log(a.name);
const handleDog: HandleDog = handleAnimal; // ✅ Safe! Any Animal handler can handle a Dog.

const barkOnly: HandleDog = (d) => d.bark();
// With `strictFunctionTypes: true`:
// const bad: (a: Animal) => void = barkOnly; // ❌ Error! Passing a Cat would crash `.bark()`
```

#### Method Bivariance Quirk (Huge Interview Question!)
Even with `strictFunctionTypes: true`, **method shorthand syntax** in interfaces/classes remains **bivariant** (intentionally, so `Array<Dog>` stays assignable to `Array<Animal>` for `.push()`).
```ts
interface Bivariant {
  handle(x: Animal): void; // method syntax → bivariant
}
interface Strict {
  handle: (x: Animal) => void; // property function syntax → contravariant
}
```

#### Explicit Variance Annotations (`in` / `out`, TS 4.7+)
```ts
interface Producer<out T> {
  get(): T;
}

interface Consumer<in T> {
  accept(value: T): void;
}

interface Store<in out T> {
  get(): T;
  set(value: T): void;
}
```
Explicit `in`/`out` annotations both **document intent** and **dramatically speed up type-checking** in deeply nested generic libraries because the compiler avoids structurally instantiating members just to infer variance.

---

## Part 3: Advanced Type-Level Programming (Type Gymnastics)

TypeScript's type system is **Turing-complete** (proven via Minsky machine encoding). At Staff/Senior interviews, you are expected to wield conditional types, `infer`, mapped types, and template literals cleanly — and know *when NOT* to over-engineer them.

### 3.1 `keyof`, `typeof` & Indexed Access Types (`T[K]`)

```ts
const config = {
  host: "localhost",
  port: 5432,
  ssl: true,
} as const;

type Config = typeof config;           // { readonly host: "localhost"; readonly port: 5432; readonly ssl: true }
type ConfigKey = keyof Config;         // "host" | "port" | "ssl"
type ConfigValue = Config[ConfigKey];  // "localhost" | 5432 | true

// Indexing an array type with `number` extracts element union:
const roles = ["admin", "editor", "viewer"] as const;
type Role = (typeof roles)[number];    // "admin" | "editor" | "viewer"

// Extracting keys from a union of objects (INTERSECTION of keys!):
type Event =
  | { type: "click"; x: number; y: number }
  | { type: "keydown"; key: string };

type CommonKeys = keyof Event; // "type" only!
```

> **Note:** `keyof (A | B)` equals `(keyof A) & (keyof B)`. Conversely, `keyof (A & B)` equals `(keyof A) | (keyof B)`.

---

### 3.2 Conditional Types & Distributive Conditional Types

Syntax: `T extends U ? TrueBranch : FalseBranch`.

#### The Distributive Rule (Critical!)
When the checked type `T` is a **naked type parameter** (not wrapped in a tuple/array/object), the conditional type **distributes over unions**:

```ts
type ToArray<T> = T extends unknown ? T[] : never;
type R1 = ToArray<string | number>; // string[] | number[] (distributed!)

// Wrapping in a single-element tuple `[T]` DISABLES distribution:
type ToArrayNonDist<T> = [T] extends [unknown] ? T[] : never;
type R2 = ToArrayNonDist<string | number>; // (string | number)[]
```

#### Classic Gotcha: `never` Is the Empty Union!
```ts
type IsNeverBad<T> = T extends never ? true : false;
type Check1 = IsNeverBad<never>; // evaluates to `never`, NOT `true`!

// Fix: wrap in tuples to prevent distribution over the empty union:
type IsNever<T> = [T] extends [never] ? true : false;
type Check2 = IsNever<never>; // true ✅
type Check3 = IsNever<string>; // false ✅
```

Because `never` is the union of zero members, distributing a conditional type over `never` runs the body zero times and produces `never`.

---

### 3.3 The `infer` Keyword & Extraction Patterns

`infer R` introduces a type variable inside the `extends` clause of a conditional type so TypeScript can pattern-match and extract a nested type.

```ts
// 1. Return type extraction
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

// 2. Parameters extraction
type MyParameters<T> = T extends (...args: infer P) => any ? P : never;

// 3. First / Rest of a tuple
type Head<T extends readonly unknown[]> = T extends readonly [infer H, ...unknown[]] ? H : never;
type Tail<T extends readonly unknown[]> = T extends readonly [unknown, ...infer R] ? R : never;
type Last<T extends readonly unknown[]> = T extends readonly [...unknown[], infer L] ? L : never;

// 4. Promise unwrapping (recursive, handles nested Promises)
type UnwrapPromise<T> = T extends PromiseLike<infer V> ? UnwrapPromise<V> : T;

// 5. String prefix/suffix extraction
type StripPrefix<S extends string, P extends string> = S extends `${P}${infer Rest}` ? Rest : S;
type EventName = StripPrefix<"onClick", "on">; // "Click"

// 6. Infer with constraint (TS 4.7+)
type FirstIfString<T extends unknown[]> =
  T extends [infer S extends string, ...unknown[]] ? S : never;

// 7. Contravariant vs Covariant `infer` positions:
// Multiple `infer` candidates in COVARIANT positions produce a UNION:
type UnionFromProps<T> = T extends { a: infer U; b: infer U } ? U : never;
type U1 = UnionFromProps<{ a: string; b: number }>; // string | number

// Multiple `infer` candidates in CONTRAVARIANT positions produce an INTERSECTION:
type IntersectFromArgs<T> = T extends {
  a: (x: infer U) => void;
  b: (x: infer U) => void;
} ? U : never;
type I1 = IntersectFromArgs<{ a: (x: { x: 1 }) => void; b: (x: { y: 2 }) => void }>;
// { x: 1 } & { y: 2 }
```

That covariant-union vs contravariant-intersection property of `infer` is the exact trick behind `UnionToIntersection<U>`!

---

### 3.4 Mapped Types, Modifiers (`+`/`-`) & Key Remapping (`as`)

```ts
// Basic homomorphic mapped type (preserves optional/readonly modifiers automatically)
type Identity<T> = {
  [K in keyof T]: T[K];
};

// Adding (+) and removing (-) modifiers:
type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};
type Concrete<T> = {
  [K in keyof T]-?: T[K];
};

// Key remapping with `as` (TS 4.1+):
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person {
  name: string;
  age: number;
}
type PersonGetters = Getters<Person>;
// { getName: () => string; getAge: () => number }

// Filtering keys by remapping unwanted keys to `never`:
type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K];
};

type StringProps = PickByValue<{ id: number; name: string; title: string }, string>;
// { name: string; title: string }

// Mapping over a discriminated union using `as`:
type EventMap<U extends { type: string }> = {
  [E in U as E["type"]]: (event: E) => void;
};
```

> **Homomorphic vs Non-Homomorphic:** A mapped type written `{ [K in keyof T]: ... }` is *homomorphic* — it automatically preserves `readonly` and `?` modifiers from `T`, and maps cleanly over tuples/arrays. Writing `{ [K in MyKeys]: ... }` (where `MyKeys` is a separate type parameter) loses that preservation.

---

### 3.5 Template Literal Types (Routes, Events, Case Conversions)

Template literal types combine string literal unions with intrinsic helpers: `Uppercase<S>`, `Lowercase<S>`, `Capitalize<S>`, `Uncapitalize<S>`.

```ts
// 1. Cartesian product of string literals
type Vertical = "top" | "bottom";
type Horizontal = "left" | "right";
type Corner = `${Vertical}-${Horizontal}`;
// "top-left" | "top-right" | "bottom-left" | "bottom-right"

// 2. Typed event emitter keys
type PropEvents<T> = `${string & keyof T}Changed`;

// 3. Parsing dynamic route params
type ExtractParams<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? Param | ExtractParams<`/${Rest}`>
    : Path extends `${string}:${infer Param}`
      ? Param
      : never;

type Params = ExtractParams<"/orgs/:orgId/repos/:repoId/issues/:issueId">;
// "orgId" | "repoId" | "issueId"

// 4. snake_case → camelCase
type SnakeToCamel<S extends string> =
  S extends `${infer Head}_${infer Tail}`
    ? `${Lowercase<Head>}${Capitalize<SnakeToCamel<Tail>>}`
    : Lowercase<S>;

type Key = SnakeToCamel<"user_profile_image_url">; // "userProfileImageUrl"

// 5. camelCase → snake_case
type CamelToSnake<S extends string> =
  S extends `${infer Head}${infer Tail}`
    ? Tail extends Uncapitalize<Tail>
      ? `${Lowercase<Head>}${CamelToSnake<Tail>}`
      : `${Lowercase<Head>}_${CamelToSnake<Tail>}`
    : S;

type Snake = CamelToSnake<"userProfileImageUrl">; // "user_profile_image_url"
```

---

### 3.6 Recursive Conditional Types & Tail-Recursion Optimization

TypeScript normally caps conditional type instantiation depth around **~50** nested calls before throwing `Type instantiation is excessively deep and possibly infinite` (TS2589).

In **TS 4.5+**, **tail-recursive conditional types** optimize self-recursion in tail position up to **~1,000** iterations!

```ts
// ❌ Non-tail-recursive (builds work on the stack; hits TS2589 at ~50 chars):
type TrimLeftBad<S extends string> =
  S extends ` ${infer R}` ? TrimLeftBad<R> : S;

type ReverseBad<T extends unknown[]> =
  T extends [infer H, ...infer R] ? [...ReverseBad<R>, H] : []; // NOT tail-recursive!

// ✅ Tail-recursive accumulator pattern (scales to ~1,000 elements):
type Reverse<T extends unknown[], Acc extends unknown[] = []> =
  T extends [infer H, ...infer R] ? Reverse<R, [H, ...Acc]> : Acc;

// ✅ Tail-recursive string replacement:
type ReplaceAll<
  S extends string,
  From extends string,
  To extends string,
  Acc extends string = ""
> = From extends ""
  ? S
  : S extends `${infer Before}${From}${infer After}`
    ? ReplaceAll<After, From, To, `${Acc}${Before}${To}`>
    : `${Acc}${S}`;
```

---

### 3.7 Built-in Utility Types Implemented from Scratch

Every Senior/Staff TypeScript interview expects you to be able to write these cold:

```ts
// 1. Partial<T>
type MyPartial<T> = { [K in keyof T]?: T[K] };

// 2. Required<T>
type MyRequired<T> = { [K in keyof T]-?: T[K] };

// 3. Readonly<T>
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };

// 4. Record<K, V>
type MyRecord<K extends keyof any, V> = { [P in K]: V };

// 5. Pick<T, K>
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };

// 6. Exclude<T, U> (distributive!)
type MyExclude<T, U> = T extends U ? never : T;

// 7. Extract<T, U> (distributive!)
type MyExtract<T, U> = T extends U ? T : never;

// 8. Omit<T, K>
type MyOmit<T, K extends keyof any> = MyPick<T, MyExclude<keyof T, K>>;

// 9. NonNullable<T>
type MyNonNullable<T> = T & {}; // modern TS 4.8+ definition (previously T extends null | undefined ? never : T)

// 10. ReturnType<T>
type MyReturnType<T extends (...args: any) => any> =
  T extends (...args: any) => infer R ? R : any;

// 11. Parameters<T>
type MyParameters<T extends (...args: any) => any> =
  T extends (...args: infer P) => any ? P : never;

// 12. ConstructorParameters<T> & InstanceType<T>
type MyConstructorParameters<T extends abstract new (...args: any) => any> =
  T extends abstract new (...args: infer P) => any ? P : never;

type MyInstanceType<T extends abstract new (...args: any) => any> =
  T extends abstract new (...args: any) => infer R ? R : any;

// 13. Awaited<T> (handles arbitrary nesting + thenables)
type MyAwaited<T> =
  T extends null | undefined
    ? T
    : T extends object & { then(onfulfilled: infer F, ...args: infer _): any }
      ? F extends (value: infer V, ...args: infer _) => any
        ? MyAwaited<V>
        : never
      : T;
```

---

### 3.8 Branded / Opaque Nominal Types

Because TypeScript is structural, `type UserId = string` and `type OrderId = string` are identical. Passing an `OrderId` to `getUser(id: UserId)` silently compiles and causes production bugs.

**Solution: Branded (Opaque) Types** using a `unique symbol`:

```ts
declare const __brand: unique symbol;

type Brand<T, B extends string> = T & { readonly [__brand]: B };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;
type Cents = Brand<number, "Cents">;

// Smart constructors (validate once at the system boundary!)
function asUserId(raw: string): UserId {
  if (!raw.startsWith("usr_")) throw new Error(`Invalid UserId: ${raw}`);
  return raw as UserId;
}

function getUser(id: UserId) {
  return { id };
}

const uid = asUserId("usr_123");
const oid = "ord_456" as OrderId;

getUser(uid); // ✅
// getUser(oid); // ❌ Error: Type '"OrderId"' is not assignable to type '"UserId"'
// getUser("usr_123"); // ❌ Error: plain string is not assignable to UserId
```

Zero runtime overhead (the `unique symbol` property never exists at runtime).

---

### 3.9 The `satisfies` Operator & Higher-Order Type Patterns

Introduced in **TS 4.9**, `satisfies` validates that an expression conforms to a type **without widening or discarding its inferred literal/narrower shape**.

```ts
type RGB = [number, number, number];
type ColorValue = RGB | string;

// ❌ Annotation loses exact member types:
const palette1: Record<string, ColorValue> = {
  red: [255, 0, 0],
  green: "#00ff00",
};
// palette1.red.map(...) // ❌ Error: Property 'map' does not exist on 'string | RGB'

// ❌ `as const` alone doesn't catch typos in values:
const palette2 = {
  red: [255, 0, 0],
  green: "#00ff00",
  bad: 123, // no error!
} as const;

// ✅ `satisfies` validates contract AND preserves exact inferred types:
const palette3 = {
  red: [255, 0, 0],
  green: "#00ff00",
} satisfies Record<string, ColorValue>;

palette3.red.map((v) => v / 255); // ✅ TS knows `red` is `RGB`!
palette3.green.toUpperCase();     // ✅ TS knows `green` is `string`!
```

#### Higher-Order Pattern: `Prettify<T>` (Developer Ergonomics)
Collapses ugly intersection displays (`A & B & Omit<C, "x">`) in IDE hover tooltips into a single flat object type:
```ts
type Prettify<T> = {
  [K in keyof T]: T[K];
} & {};
```

#### Higher-Order Pattern: Builder Pattern with Accumulating State
```ts
class QueryBuilder<Selected extends string = never> {
  private cols: string[] = [];

  select<C extends string>(col: C): QueryBuilder<Selected | C> {
    this.cols.push(col);
    return this as any;
  }

  execute(this: [Selected] extends [never] ? never : QueryBuilder<Selected>): string {
    return `SELECT ${this.cols.join(", ")}`;
  }
}

new QueryBuilder().select("id").select("email").execute(); // ✅
// new QueryBuilder().execute(); // ❌ Cannot execute with no columns selected!
```

---

## Part 4: Compiler Internals, Architecture & Production

### 4.1 The `tsc` Pipeline: Scanner → Parser → Binder → Checker → Emitter

Understanding what `tsc` actually does separates Staff/Principal engineers from everyday TS users:

1. **Scanner (Lexer)** (`scanner.ts`):
   - Reads raw source text character by character and emits a stream of **Tokens** (`SyntaxKind`), skipping trivia (whitespace/comments) unless needed.
2. **Parser** (`parser.ts`):
   - Consumes tokens and constructs an **Abstract Syntax Tree (AST)** composed of `SourceFile` and `Node` objects.
   - Fault-tolerant: recovers from syntax errors so language services (IDE autocomplete, diagnostics) remain responsive on half-typed files.
3. **Binder** (`binder.ts`):
   - Walks the AST and creates **Symbols** (connecting declarations of the same entity across scopes and declaration-merging sites).
   - Builds the **Control Flow Graph (CFG)** nodes (`FlowNode`) used later for type narrowing.
   - Runs *per file* independently.
4. **Checker** (`checker.ts`):
   - The largest, slowest, and most complex part (~50k+ LOC).
   - Combines AST + Symbols + CFG to perform **type inference, structural assignability checks, generic instantiation, overload resolution, and semantic diagnostics**.
   - **Lazy & memoized**: Types are resolved on demand and cached in `TypeChecker` links.
5. **Emitter** (`emitter.ts` + transformers):
   - Applies AST transformation pipelines (JSX lowering, decorator transforms, downleveling ES syntax, module transforms, stripping types).
   - Outputs `.js`, `.js.map`, `.d.ts`, `.d.ts.map` files.

> **Why Vite/esbuild/SWC/tsgo are fast:** esbuild/SWC skip the **Binder & Checker** entirely and only run Scanner → Parser → Transform → Emit (pure single-file syntax stripping). TypeScript 7 (`tsgo`, native Go port) keeps the full Checker but gains ~10x speed from native code + shared-memory parallelism.

---

### 4.2 `tsconfig.json` Mastery

#### `module` vs `moduleResolution`
| Scenario | `module` | `moduleResolution` | Notes |
|---|---|---|---|
| Modern frontend (Vite, Next.js, Webpack 5, esbuild) | `"ESNext"` | `"bundler"` | Allows extensionless imports & respects `package.json` `exports` |
| Modern Node.js (ESM + CJS dual packages) | `"NodeNext"` | `"NodeNext"` | Enforces explicit `.js` extensions in relative imports matching Node runtime |
| Library published to npm | `"NodeNext"` or `"ESNext"` | `"NodeNext"` or `"bundler"` | Always pair with `"declaration": true`, `"declarationMap": true` |
| Legacy CommonJS Node app | `"CommonJS"` | `"node"` (deprecated `node10`) | Avoid for greenfield projects |

#### Essential Hygiene Flags
- **`isolatedModules: true`**: Guarantees every file can be transpiled in isolation (required for Babel, SWC, esbuild, Vite). Flags `const enum` re-exports and type-only re-exports without `type`.
- **`verbatimModuleSyntax: true`** (TS 5.0+): Replaces `importsNotUsedAsValues` + `preserveValueImports`. Enforces explicit `import type { Foo }` so bundlers never guess whether an import is erased or has side effects.
- **`skipLibCheck: true`**: Skips type-checking `.d.ts` files inside `node_modules`. Huge build-time win; use selectively in library CI to verify your *own* emitted `.d.ts`.
- **`resolveJsonModule: true`**: Allows typed `import data from "./config.json"`.
- **`noEmit: true`**: Used in bundler-managed apps where `tsc` runs strictly as a type-checker.

#### Project References & Composite Builds (Monorepos)
For large monorepos (100k–1M+ LOC), split into project references (`tsconfig.json` + `tsc --build`):
```json
{
  "compilerOptions": {
    "composite": true,
    "incremental": true,
    "declaration": true,
    "declarationMap": true,
    "tsBuildInfoFile": "./dist/.tsbuildinfo"
  },
  "references": [{ "path": "../core" }, { "path": "../ui" }]
}
```
Benefits:
- **Incremental caching**: unchanged packages are skipped via `.tsbuildinfo` hashes.
- **Boundary enforcement**: enforces explicit DAG dependencies (no accidental circular imports across packages).
- **Fast IDE "Go to Definition"**: `declarationMap: true` jumps directly to `.ts` source instead of generated `.d.ts`.

---

### 4.3 Ambient Declarations (`.d.ts`) & Module Augmentation

Use `.d.ts` files to describe runtime shapes implemented in JavaScript, CSS modules, environment variables, or third-party globals.

```ts
// 1. Typing non-code asset imports (src/env.d.ts)
declare module "*.svg" {
  const src: string;
  export default src;
}

// 2. Typing process.env safely
declare global {
  namespace NodeJS {
    interface ProcessEnv {
      readonly DATABASE_URL: string;
      readonly NODE_ENV: "development" | "production" | "test";
    }
  }
}

// 3. Module augmentation (e.g. extending Express Request)
import "express";
declare module "express-serve-static-core" {
  interface Request {
    requestId: string;
    user?: { id: string; roles: readonly string[] };
  }
}

// Make sure the file is a module (has at least one import/export) when using `declare global`!
export {};
```

> **Trap:** If a `.d.ts` file contains NO `import` or `export`, TypeScript treats it as a **global script**. Adding `export {}` turns it into a module so `declare module` **augments** rather than **overwrites** the third-party module!

---

### 4.4 Monorepo TypeScript Performance Diagnostics

When `tsc` or IDE autocomplete slows down, **measure before guessing**:

```bash
# 1. Summary timing, memory, instantiation counts, file counts
tsc --noEmit --extendedDiagnostics

# 2. Discover which files & tsconfig pulled everything in
tsc --noEmit --listFilesOnly | head -n 50
tsc --noEmit --explainFiles | grep -A 5 "heavy-pkg"

# 3. Generate Chrome/Perfetto CPU trace of the Checker
tsc --noEmit --generateTrace ./ts-trace
npx @typescript/analyze-trace ./ts-trace
```

**Top 6 Real-World Causes of Slow `tsc`:**
1. **Huge union comparisons** (e.g., 500+ icon name literals cross-producted in template literals).
2. **Deeply nested intersections (`&`)** instead of `interface extends` (interfaces cache assignability checks more efficiently).
3. **Missing explicit return types on exported functions** (forces TS to serialize massive inferred types into `.d.ts` and re-infer across package boundaries).
4. **Overly generic ORM / validation types** (Prisma, tRPC, Zod chained 40 fields deep without splitting schemas).
5. **Checking `node_modules` without `skipLibCheck: true`**.
6. **Circular module imports** forcing repeated re-evaluation during inference.

---

### 4.5 Runtime Validation Synergy (`zod`, `valibot`, `io-ts`)

TypeScript types are **erased at runtime**. They provide **zero protection** against malformed HTTP payloads, database rows, `localStorage`, or third-party webhooks.

**Single Source of Truth Pattern:** Define the runtime schema once and derive the static type with `z.infer<typeof Schema>`.

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(["admin", "member"]).default("member"),
  createdAt: z.coerce.date(),
});

type User = z.infer<typeof UserSchema>;

async function fetchUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  const json: unknown = await res.json(); // NEVER trust res.json() as `User`!
  return UserSchema.parse(json);          // Parses & narrows at system boundary
}
```

| Library | Bundle Size | Strengths | Best Fit |
|---|---|---|---|
| **Zod** | ~13 kB min+gz | Dominant ecosystem, great DX, rich refinements | Full-stack apps, tRPC, Next.js Server Actions |
| **Valibot** | ~1–2 kB tree-shaken | Modular functional pipeline, tiny client bundle | Performance-sensitive frontends / edge workers |
| **io-ts** | ~10 kB | Functional (`Either<Errors, A>`), codecs (encode+decode) | FP-heavy codebases (fp-ts) |

---

### 4.6 TypeScript 5.x Key Features

1. **`const` Type Parameters (TS 5.0)**: Infer literal tuples/objects inside generic calls without forcing callers to write `as const`:
   ```ts
   function defineRoutes<const T extends readonly string[]>(routes: T): T {
     return routes;
   }
   const r = defineRoutes(["/home", "/about"]); // readonly ["/home", "/about"]
   ```
2. **Stage 3 ECMAScript Decorators (TS 5.0)**: Standards-compliant decorators replacing legacy `experimentalDecorators`.
3. **Explicit Resource Management: `using` & `await using` (TS 5.2)**: Deterministic cleanup via `[Symbol.dispose]` / `[Symbol.asyncDispose]` (like C# `using` or Python `with`).
4. **Inferred Type Predicates (TS 5.5)**: `arr.filter((x) => x !== null)` automatically narrows to `T[]` without writing a manual `(x): x is T` guard!
5. **`NoInfer<T>` (TS 5.4)**: Blocks a parameter position from contributing to generic type inference:
   ```ts
   function createFSM<C extends string>(states: C[], initial: NoInfer<C>) {}
   createFSM(["idle", "loading"], "typo"); // ❌ Caught! Without NoInfer, C widens to include "typo"!
   ```
6. **`isolatedDeclarations` (TS 5.5)**: Requires explicit type annotations on exported symbols so `.d.ts` files can be generated in parallel per file without running the full Checker! Huge monorepo CI speedup.
7. **`erasableSyntaxOnly` (TS 5.8)**: Forbids non-erasable TS syntax (`enum`, parameter properties, namespaces with runtime values) so Node.js can execute `.ts` files directly via type stripping.

---

### 4.7 Incremental Migration Strategy: JavaScript → TypeScript

For a large production JS codebase (100k+ LOC), **never do a big-bang rewrite**. Use a phased ratchet:

1. **Phase 0 — Tooling Setup**: Add `tsconfig.json` with `"allowJs": true`, `"checkJs": false`, `"noEmit": true`, and `"skipLibCheck": true`. Wire `tsc --noEmit` into CI.
2. **Phase 1 — New Files Only**: Require all *new* files to be `.ts`/`.tsx` with strict rules enforced via ESLint/pre-commit.
3. **Phase 2 — Core Leaf Modules First**: Convert shared utilities, domain models, and API clients (bottom-up along the dependency graph) to maximize downstream inference benefits.
4. **Phase 3 — Enable Strictness via Ratchet**:
   - Turn on `noImplicitAny`, then `strictNullChecks`, file-by-file using `// @ts-expect-error` (with ticket IDs) instead of `// @ts-ignore`.
   - Use tools like `tsc-strict` or `betterer` to ensure existing error counts only go **down**, never up.
5. **Phase 4 — Boundary Hardening**: Add runtime validators (`zod`) at API/DB/env boundaries, remove `any` leaks, turn on `noUncheckedIndexedAccess`.
6. **Phase 5 — Enforce & Measure**: Track `% typed coverage` (`type-coverage`), CI check duration, and `any` count as engineering health metrics.

---

## Part 5: Mermaid Architecture Diagrams

### 5.1 `tsc` Compiler Pipeline

```mermaid
flowchart LR
    SRC["Source Code (.ts / .tsx / .d.ts)"] --> SCAN["1. Scanner (Lexer)<br/>Tokens (SyntaxKind)"]
    SCAN --> PARSE["2. Parser<br/>AST (SourceFile & Nodes)"]
    PARSE --> BIND["3. Binder<br/>Symbols + Control Flow Graph"]
    BIND --> CHECK["4. Checker<br/>Type Inference, Variance,<br/>Assignability & Diagnostics"]
    CHECK --> EMIT["5. Emitter + Transformers<br/>JSX / ES Downlevel / Strip Types"]
    EMIT --> OUT1[".js / .js.map"]
    EMIT --> OUT2[".d.ts / .d.ts.map"]
```

### 5.2 Type Hierarchy Lattice (`unknown` → Types → `never`)

```mermaid
flowchart TD
    ANY["any (unsound escape hatch: top & bottom)"]
    UNKNOWN["unknown (True Top Type)"]
    EMPTY["{} (All Non-Nullish Values)"]
    NULLISH["null | undefined"]
    OBJ["object (Non-Primitives)"]
    PRIM["Primitives<br/>(string | number | boolean | symbol | bigint)"]
    VOID["void"]
    UNDEF["undefined"]
    NULL["null"]
    FUNC["Function / Callables"]
    ARR["Array / Tuple"]
    LIT["Literal Types ('ok', 42, true)"]
    NEVER["never (True Bottom Type / Empty Set)"]

    UNKNOWN --> EMPTY
    UNKNOWN --> NULLISH
    UNKNOWN --> VOID
    VOID --> UNDEF
    NULLISH --> NULL
    NULLISH --> UNDEF
    EMPTY --> OBJ
    EMPTY --> PRIM
    OBJ --> FUNC
    OBJ --> ARR
    PRIM --> LIT
    FUNC --> NEVER
    ARR --> NEVER
    LIT --> NEVER
    NULL --> NEVER
    UNDEF --> NEVER
    ANY -.->|"assignable to/from anything"| UNKNOWN
    ANY -.->|"bypasses checks"| NEVER
```

### 5.3 Variance Direction Diagram

```mermaid
flowchart LR
    subgraph SUB["Base Subtype Relation"]
        DOG["Dog"] -->|"Dog extends Animal (Dog <: Animal)"| ANIMAL["Animal"]
    end

    subgraph COV["Covariant (out) — Producer / Return"]
        FDOG["() => Dog"] -->|"assignable to"| FANIMAL["() => Animal"]
    end

    subgraph CONTRA["Contravariant (in) — Consumer / Parameter"]
        CANIMAL["(a: Animal) => void"] -->|"assignable to"| CDOG["(d: Dog) => void"]
    end

    subgraph INV["Invariant (in out) — Mutable Box"]
        BDOG["Box&lt;Dog&gt;"] x--x|"neither direction"| BANIMAL["Box&lt;Animal&gt;"]
    end
```

---

## Part 6: 35+ Deep Interview Questions & Answers

### 🟢 Basic (Q1–Q10)

**Q1. What is the difference between `any` and `unknown`?**  
`any` disables type-checking completely (it is assignable both *to* and *from* every type, except `never`). `unknown` is the **type-safe top type**: anything is assignable *to* `unknown`, but you cannot access properties or call it until you narrow it (via `typeof`, `instanceof`, `in`, or a type guard). Always prefer `unknown` for untrusted inputs and `catch (err)`.

**Q2. What is `never` and when is it used?**  
`never` is the **bottom type** representing the empty set — values that can never occur. It is used for: (1) functions that always throw or loop forever, (2) **exhaustiveness checking** in `switch` statements over discriminated unions, and (3) filtering out branches in conditional/mapped types (e.g. `Exclude<T, U>`).

**Q3. Explain structural typing in TypeScript. Give one exception.**  
Two types are compatible if their shapes (members and signatures) match, regardless of their names. One major exception is classes with `private`/`protected` members (or `#private` fields), which behave **nominally** — two separate classes with identical private members are not assignable to each other. Another related rule is **excess property checking** on fresh object literals.

**Q4. Why does TypeScript allow extra properties on a variable passed to a function, but reject them on an object literal?**  
Excess property checking only runs on *fresh object literals* (directly written in the assignment/argument/return) to catch typos like `{ colr: "red" }`. Assigning the object to a variable first removes freshness, so standard structural subtyping applies.

**Q5. What is the difference between `type` and `interface`?**  
`interface` only describes object/callable shapes, supports **declaration merging**, enforces immediate conflict checks on `extends`, and is slightly faster for the checker in large hierarchies. `type` can alias *anything* (primitives, unions, tuples, mapped/conditional types) and composes with `&`, where conflicting properties silently collapse to `never`.

**Q6. What does `as const` do?**  
It applies a deep readonly literal assertion: primitive values stay literal types (`"admin"` instead of `string`), object properties become `readonly` and literal, and array literals become `readonly` tuples.

**Q7. Why are `as const` objects generally preferred over TypeScript `enum`?**  
`enum` emits runtime IIFE code (numeric enums even emit reverse mappings, hurting tree-shaking), behaves subtly with `isolatedModules`/`const enum`, and fails `erasableSyntaxOnly` (TS 5.8+). An `as const` object plus `(typeof OBJ)[keyof typeof OBJ]` produces clean JS, works in every bundler/transpiler, and stays 100% erasable.

**Q8. What is the difference between `{}` and `object` in TypeScript?**  
`{}` matches **every non-nullish value** — including primitives like `42` and `"hello"`! `object` matches only **non-primitive** values (objects, arrays, functions). For a truly empty object, use `Record<PropertyKey, never>`.

**Q9. Does TypeScript exist at runtime?**  
No (with a few legacy exceptions like `enum`, parameter properties `constructor(public x: number)`, and namespaces with runtime values). All interfaces, type aliases, generics, and annotations are **completely erased** during compilation. Use runtime validation (`zod`/`valibot`) for external data.

**Q10. What is the difference between `// @ts-ignore` and `// @ts-expect-error`?**  
`// @ts-ignore` blindly silences errors on the next line forever — even after the bug is fixed. `// @ts-expect-error` **fails compilation** if the next line *stops* having an error, making it self-cleaning and ideal for tests and incremental migrations.

---

### 🟡 Intermediate (Q11–Q20)

**Q11. What is included in `"strict": true` — and what important flags are NOT included?**  
Included: `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `alwaysStrict`, `useUnknownInCatchVariables`.  
*Not* included (add explicitly!): `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, `noPropertyAccessFromIndexSignature`.

**Q12. What does `noUncheckedIndexedAccess` change?**  
Indexing an array (`arr[0]`) or dictionary (`map[key]`) produces `T | undefined` instead of `T`, forcing you to handle missing keys/out-of-bounds reads explicitly.

**Q13. How does `exactOptionalPropertyTypes` differ from standard optional properties?**  
With it off, `a?: string` lets you both omit `a` AND pass `{ a: undefined }`. With it on, `a?: string` means `a` may be *omitted*, not explicitly set to `undefined` (unless typed `a?: string | undefined`). This prevents bugs when using `"a" in obj` or spreading defaults.

**Q14. Why are discriminated unions better than a bag of optional booleans?**  
With `{ loading?: boolean; error?: Error; data?: T }`, invalid states (e.g. `loading: true` AND `error` set) are legal and must be guarded everywhere. A discriminated union (`{ status: "loading" } | { status: "error"; error: Error } | { status: "success"; data: T }`) makes **impossible states unrepresentable** and unlocks exhaustive `switch` checks with `never`.

**Q15. Explain the difference between a type predicate (`x is T`) and an assertion function (`asserts x is T`).**  
A type predicate returns a `boolean` and narrows `x` inside the truthy branch (e.g. `if (isUser(x))`). An assertion function returns `void` (throws on failure) and narrows `x` for the **rest of the enclosing scope** after the call. Note: neither is verified by the compiler against the runtime check logic.

**Q16. Why does `() => 42` match `() => void`?**  
Because `void` in a *callback return position* means "the caller promises to ignore whatever you return." This allows passing `items.forEach(item => result.push(item))` even though `Array.prototype.push` returns a `number`.

**Q17. When should you use function overloads vs union parameters?**  
Prefer **union parameters** whenever the return type doesn't depend on the specific input variant (overloads also fail when callers pass a union type directly!). Use **overloads** (or conditional return types) when input type `A` guarantees output type `X` while input type `B` guarantees output type `Y`.

**Q18. What is the difference between `keyof (A | B)` and `keyof (A & B)`?**  
`keyof (A | B)` = `(keyof A) & (keyof B)` (only keys guaranteed on *every* branch of the union).  
`keyof (A & B)` = `(keyof A) | (keyof B)` (all keys from *either* side of the intersection).

**Q19. Why does `strictFunctionTypes` not catch unsound method overrides in interfaces/classes?**  
Because TypeScript intentionally keeps **method syntax** (`add(x: T): void`) **bivariant** so that common patterns like passing `Array<Dog>` where `Array<Animal>` is expected continue to compile. Property function syntax (`add: (x: T) => void`) is strictly **contravariant**.

**Q20. How do `readonly T[]` and `T[]` relate in subtyping?**  
`T[]` is a subtype of `readonly T[]` (you can pass a mutable array where a readonly array is expected). The reverse is rejected so functions promising not to mutate can safely read while callers cannot pass a readonly array to code that mutates it.

---

### 🟠 Advanced (Q21–Q28)

**Q21. What is a distributive conditional type, and how do you disable distribution?**  
When `T` is a naked type parameter in `T extends U ? X : Y`, TypeScript evaluates the condition separately for each member of the union `T` and unions the results. To **disable** distribution (e.g., to check `[T] extends [never]` or `[T] extends [U]`), wrap both sides in a tuple: `[T] extends [U] ? X : Y`.

**Q22. Why does `T extends never ? true : false` return `never` when `T = never`?**  
Because `never` is the **empty union** (0 members). Distributing over 0 members produces 0 evaluations, yielding `never`. Wrap in tuples (`[T] extends [never] ? true : false`) to get `true`.

**Q23. How does `infer` behave in covariant vs contravariant positions when multiple candidates exist?**  
Multiple `infer` candidates in **covariant** positions (object properties, return types) produce a **union** (`string | number`). Multiple candidates in **contravariant** positions (function parameters) produce an **intersection** (`A & B`). This exact rule is used to implement `UnionToIntersection<U>`.

**Q24. Explain homomorphic vs non-homomorphic mapped types.**  
A homomorphic mapped type (`{ [K in keyof T]: ... }`) iterates directly over `keyof T`, preserving `readonly` and `?` modifiers and mapping arrays/tuples into arrays/tuples. A non-homomorphic mapped type (`{ [K in SomeUnion]: ... }`) drops those modifiers and always produces a plain object type.

**Q25. How do branded/opaque types work, and what problem do they solve?**  
They intersect a primitive with a phantom property keyed by a `unique symbol` (`string & { readonly [__brand]: "UserId" }`). At runtime it is still a plain string (zero overhead), while at compile time TypeScript rejects mixing `UserId` and `OrderId` or passing unvalidated raw strings.

**Q26. How does `satisfies` differ from a type annotation (`:`) and a type assertion (`as`)?**  
- `: Type` validates the value **and replaces** its inferred type with `Type` (widening away literal keys/narrow branches).
- `as Type` **forces** the type without full validation (can hide bugs / be unsound).
- `satisfies Type` validates conformance **without discarding** the exact inferred literal/narrowed shape.

**Q27. What are tail-recursive conditional types in TS 4.5+?**  
Normally recursion depth is capped at ~50 instantiations (`TS2589`). When a recursive call is directly in **tail position** (no outer wrapping/work performed on the return value, typically using an accumulator parameter), TypeScript iteratively evaluates it up to ~1,000 steps.

**Q28. What does `NoInfer<T>` (TS 5.4) solve?**  
In `function pick<T extends string>(items: T[], defaultItem: T)`, passing `pick(["a", "b"], "c")` widens `T` to `"a" | "b" | "c"` instead of erroring. Typing `defaultItem: NoInfer<T>` prevents that parameter from influencing inference so `"c"` is immediately flagged as invalid.

---

### 🔴 Staff / Architect (Q29–Q36)

**Q29. Walk through the `tsc` compiler pipeline and explain where most build time is spent.**  
`Scanner → Parser → Binder → Checker → Emitter`. Most CPU time and memory live in the **Checker** (`checker.ts`), which lazily resolves types, instantiates generics, and caches structural assignability results across the whole program graph.

**Q30. How would you diagnose and fix a `tsc` build that jumped from 15s to 2m in a monorepo?**  
1. Run `tsc --extendedDiagnostics` to inspect instantiation count, memory, and check time.
2. Run `tsc --generateTrace ./trace && npx @typescript/analyze-trace ./trace` to pinpoint exact hot files/types.
3. Common fixes: replace deep `&` chains with `interface extends`, add explicit return types to exported functions (enables `isolatedDeclarations`), split giant unions/template-literal cross-products, enable `skipLibCheck: true`, add **project references** with `composite: true` + `incremental: true`, and break circular imports.

**Q31. What is `isolatedDeclarations` (TS 5.5) and why is it a game-changer for large orgs?**  
It enforces explicit annotations on exported values/functions/classes so `.d.ts` files can be emitted **per file in parallel** by fast tools (oxc, swc, tsgo) without waiting for the single-threaded Checker to finish cross-file inference. In large monorepos this enables true parallel builds and much faster CI critical paths.

**Q32. Why should you care about `in`/`out` variance annotations when authoring a shared library?**  
Besides documenting API variance contracts, explicit `in`/`out` annotations short-circuit expensive structural comparisons in the Checker — letting TypeScript check variance in $O(1)$ instead of recursively instantiating complex generic members.

**Q33. Design a zero-downtime migration strategy from 300k LOC JavaScript to strict TypeScript.**  
Enable `allowJs: true` + `noEmit: true` in CI → enforce `.ts` for all new files → convert leaf shared utilities/domain models bottom-up → add strictness flags one by one via a **ratchet** (error counts can only decrease; use `@ts-expect-error` with owners/tickets) → pair API/DB boundaries with runtime validators (`zod`) → track typed coverage & `any` count.

**Q34. What is the difference between `moduleResolution: "bundler"` and `"nodenext"`?**  
`"bundler"` models Vite/Webpack/esbuild behavior (allows extensionless imports and respects `package.json` `exports`/`imports`). `"nodenext"` models Node.js runtime resolution strictly (requires explicit `.js` extensions in relative ESM imports and respects `"type": "module"` vs `"commonjs"`).

**Q35. How do you prevent type-level complexity from hurting team velocity?**  
Adopt a clear boundary rule: **type gymnastics are acceptable inside small, well-tested library internals**, not scattered across product code. Keep application types flat, prefer discriminated unions over clever conditional types, test tricky public types with `expectTypeOf` / `tsd`, and include explicit `Prettify<T>` where it improves IDE hover readability.

**Q36. Explain `using` / `await using` (TS 5.2) and where it fits in backend Node.js services.**  
Implements TC39 Explicit Resource Management. Any object with `[Symbol.dispose]()` or `[Symbol.asyncDispose]()` is automatically cleaned up when the enclosing block exits (even on thrown exceptions) — ideal for DB transactions, file descriptors, locks, and OpenTelemetry spans, eliminating leaked resources from forgotten `try/finally` blocks.

---

## Part 7: 15 Type-Level Coding Challenges

> Each solution below compiles cleanly under `"strict": true` in TypeScript 5.x.

### Challenge 1: `DeepPartial<T>`
Make every nested object property optional (preserving functions, dates, arrays appropriately).
```ts
type DeepPartial<T> = T extends (...args: any[]) => any
  ? T
  : T extends readonly (infer U)[]
    ? DeepPartial<U>[]
    : T extends object
      ? { [K in keyof T]?: DeepPartial<T[K]> }
      : T;
```
**Key idea:** Stop recursion on callables and primitives; handle arrays explicitly.

### Challenge 2: `DeepReadonly<T>`
Recursively mark all properties `readonly` while leaving functions intact.
```ts
type DeepReadonly<T> = T extends (...args: any[]) => any
  ? T
  : T extends readonly (infer U)[]
    ? readonly DeepReadonly<U>[]
    : T extends object
      ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
      : T;
```

### Challenge 3: `Mutable<T>`
Remove `readonly` from all top-level properties.
```ts
type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};
```

### Challenge 4: `Merge<A, B>`
Merge two object types where keys from `B` override keys from `A`.
```ts
type Merge<A extends object, B extends object> = {
  [K in keyof A | keyof B]: K extends keyof B
    ? B[K]
    : K extends keyof A
      ? A[K]
      : never;
};
```
**Why better than `A & B`?** Conflicting property types are cleanly replaced by `B[K]` instead of intersecting to `never`.

### Challenge 5: `IsEqual<X, Y>`
Exact structural type equality (handles `any`, `never`, `readonly`, optional vs required!).
```ts
type IsEqual<X, Y> =
  (<T>() => T extends X ? 1 : 2) extends
  (<T>() => T extends Y ? 1 : 2)
    ? true
    : false;
```
**Why it works:** TypeScript uses strict internal identity comparison when checking assignability between two identical generic conditional function signatures. It is the canonical helper used in `type-fest` and `type-challenges`.

### Challenge 6: `UnionToIntersection<U>`
Convert `A | B | C` into `A & B & C`.
```ts
type UnionToIntersection<U> =
  (U extends any ? (k: U) => void : never) extends
  ((k: infer I) => void)
    ? I
    : never;
```
**How it works:**
1. `U extends any ? (k: U) => void : never` **distributes** over `U`, producing `((k: A) => void) | ((k: B) => void)`.
2. Matching against `(k: infer I) => void` places `I` in a **contravariant** parameter position, so TS infers the **intersection** `A & B`.

### Challenge 7: `TupleToUnion<T>`
Convert `[string, number, boolean]` to `string | number | boolean`.
```ts
type TupleToUnion<T extends readonly unknown[]> = T[number];
```

### Challenge 8: `GetRouteParams<Path>`
Extract `{ orgId: string; repoId: string }` from `"/orgs/:orgId/repos/:repoId"`.
```ts
type ExtractParamNames<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? Param | ExtractParamNames<`/${Rest}`>
    : Path extends `${string}:${infer Param}`
      ? Param
      : never;

type GetRouteParams<Path extends string> = {
  [K in ExtractParamNames<Path>]: string;
};
```

### Challenge 9: `RequiredKeys<T>`
Extract a union of all keys in `T` that are **required** (not optional).
```ts
type RequiredKeys<T> = {
  [K in keyof T]-?: {} extends Pick<T, K> ? never : K;
}[keyof T];
```
**How it works:** If `K` is optional, `{}` is assignable to `Pick<T, K>` → maps to `never`. If `K` is required, `{}` is NOT assignable → keeps `K`.

### Challenge 10: `StrictOmit<T, K>`
Like `Omit<T, K>`, but rejects keys `K` that do not exist on `T` (catches typos!).
```ts
type StrictOmit<T, K extends keyof T> = Pick<T, Exclude<keyof T, K>>;
```

### Challenge 11: `Split<S, Sep>`
Split a string literal into a tuple of substrings.
```ts
type Split<
  S extends string,
  Sep extends string,
  Acc extends string[] = []
> = string extends S
  ? string[]
  : S extends ""
    ? Acc
    : S extends `${infer Head}${Sep}${infer Tail}`
      ? Split<Tail, Sep, [...Acc, Head]>
      : [...Acc, S];

type Parts = Split<"a/b/c", "/">; // ["a", "b", "c"]
```
Tail-recursive accumulator handles long paths cleanly.

### Challenge 12: `CamelCase<S>`
Convert `"hello_world_foo"` or `"hello-world-foo"` to `"helloWorldFoo"`.
```ts
type CamelCase<S extends string> =
  S extends `${infer Head}_${infer Tail}`
    ? `${Lowercase<Head>}${Capitalize<CamelCase<Tail>>}`
    : S extends `${infer Head}-${infer Tail}`
      ? `${Lowercase<Head>}${Capitalize<CamelCase<Tail>>}`
      : Lowercase<S>;
```

### Challenge 13: `PathKeys<T>`
Generate dot-separated key paths for nested objects (e.g. `"user" | "user.name" | "user.address.city"`).
```ts
type PathKeys<T, Prefix extends string = ""> = T extends object
  ? {
      [K in keyof T & (string | number)]:
        | `${Prefix}${K}`
        | (T[K] extends readonly unknown[] | ((...args: any[]) => any)
            ? never
            : PathKeys<T[K], `${Prefix}${K}.`>);
    }[keyof T & (string | number)]
  : never;
```

### Challenge 14: `Promisify<T>`
Wrap every method on an object/service so its return type becomes a `Promise`.
```ts
type PromisifyFn<F> = F extends (...args: infer A) => infer R
  ? (...args: A) => Promise<Awaited<R>>
  : F;

type Promisify<T> = {
  [K in keyof T]: PromisifyFn<T[K]>;
};
```
Using `Promise<Awaited<R>>` avoids accidentally creating `Promise<Promise<X>>`.

### Challenge 15: `Curry<Fn>`
Convert `(a: string, b: number, c: boolean) => void` into `(a: string) => (b: number) => (c: boolean) => void`.
```ts
type Curry<F> = F extends (...args: infer Args) => infer Return
  ? Args extends [infer First, ...infer Rest]
    ? Rest extends []
      ? (arg: First) => Return
      : (arg: First) => Curry<(...args: Rest) => Return>
    : () => Return
  : never;
```

---

## Part 8: Common Pitfalls, Anti-Patterns & 2-Minute Quick Revision Cheat Sheet

### Bad vs Good Anti-Patterns Table

| # | Anti-Pattern (Bad) | Idiomatic Fix (Good) | Why |
|---|---|---|---|
| 1 | `function parse(x: any)` | `function parse(x: unknown)` + narrowing | `any` silently infects callers |
| 2 | `catch (e: any) { console.log(e.message) }` | `catch (e) { if (e instanceof Error) ... }` | Anything can be thrown in JS |
| 3 | `const user = await res.json() as User` | `const user = UserSchema.parse(await res.json())` | `as` performs zero runtime validation |
| 4 | `{ loading: boolean; data?: T; err?: E }` | Discriminated union on `status` | Prevents impossible state combinations |
| 5 | `enum Role { Admin, User }` | `const ROLE = { Admin: "admin", User: "user" } as const` | Avoids runtime emit & reverse mappings |
| 6 | `// @ts-ignore` | `// @ts-expect-error -- ticket #123` | Fails automatically once fixed |
| 7 | `data!.user!.name` (non-null assertion chain) | Guard / optional chaining `data?.user?.name` | `!` silently causes runtime `TypeError` |
| 8 | `obj: {}` meaning "empty object" | `obj: Record<PropertyKey, never>` | `{}` accepts numbers, strings, booleans |
| 9 | `Function` / `Object` / `String` | `(...args: unknown[]) => unknown` / `object` / `string` | Boxed/untyped globals weaken checking |
| 10 | Missing explicit return types on exported APIs | Annotate exported function return types | Prevents accidental breaking changes & speeds up `tsc` / `isolatedDeclarations` |
| 11 | `Object.keys(obj) as (keyof typeof obj)[]` blindly | Check runtime keys / helper with caveat | Structural objects may have extra runtime keys |
| 12 | `if (count)` for optional numbers | `if (count !== undefined)` | Avoids treating `0` as missing |

---

### ⚡ 2-Minute Quick Revision Cheat Sheet

- **Structural typing:** Shape matches = compatible. Exceptions: `private`/`#private` (nominal), excess property checks (fresh literals only).
- **Lattice:** `unknown` (top, safe) ⊇ `{}` (non-nullish) ⊇ `object` / primitives ⊇ literals ⊇ `never` (bottom, empty). `any` bypasses the lattice.
- **`type` vs `interface`:** `interface` = declaration merging, faster checker caching, strict `extends`. `type` = unions, tuples, conditional/mapped types, `&` silently collapses conflicts to `never`.
- **Strictness:** `"strict": true` misses `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` — turn them on!
- **Narrowing:** `typeof`, `instanceof`, `in`, equality (`== null`), discriminated unions + `assertNever(x: never)`, predicates (`x is T`), assertions (`asserts x is T`).
- **Variance:** Outputs/returns are **covariant** (`out`). Parameters are **contravariant** (`in`). Mutable boxes are **invariant** (`in out`). Method syntax is **bivariant** (legacy unsoundness).
- **Distribution:** Naked `T extends U ? X : Y` distributes over unions (`never` → `never`). Wrap `[T] extends [U]` to stop distribution.
- **`infer`:** Covariant multiple matches → **union**. Contravariant multiple matches → **intersection** (`UnionToIntersection`).
- **`satisfies`:** Checks conformance *without* widening or losing exact literal types.
- **Branded types:** `string & { readonly [__brand]: "Id" }` = nominal safety at zero runtime cost.
- **TS 5.x highlights:** `const` type params (5.0), `verbatimModuleSyntax` (5.0), `using` (5.2), `NoInfer<T>` (5.4), inferred predicates & `isolatedDeclarations` (5.5), `erasableSyntaxOnly` (5.8).
- **Compiler pipeline:** `Scanner → Parser → Binder (Symbols + CFG) → Checker (slowest, lazy/cached) → Emitter`.
- **Perf triage:** `--extendedDiagnostics` → `--generateTrace` + `@typescript/analyze-trace` → `composite: true` + `incremental: true` + `skipLibCheck: true` + `isolatedDeclarations`.
- **Runtime safety:** TS is erased at runtime → validate every boundary with `zod` / `valibot` (`z.infer<typeof Schema>`).


---

# Crack the Interview: 2025–2026 Deep Research Expansion

> **Why this section exists:** TypeScript interviews in 2025–2026 have shifted hard from abstract `type` gymnastics (`DeepReadonly`, `TupleToUnion`) to **modern TS 5.5–5.9 features**, **Node.js native TS execution (`erasableSyntaxOnly`)**, **runtime validation boundaries (Zod / Standard Schema)**, **monorepo build speed (`isolatedDeclarations`, `--generateTrace`)**, and **real-world `strict: false → true` migrations**.

---

## 1. 2025–2026 Language Shifts & Migration Traps

### 1.1 TS 5.4 → 5.9 Feature Cheatsheet & Gotchas

| Version | Feature | Why It Matters in Interviews | #1 Trap / Limitation |
| --- | --- | --- | --- |
| **TS 5.4** | `NoInfer<T>` | Stops a specific parameter from polluting generic type inference (e.g., `createFSM(states: S[], initial: NoInfer<S>)`). | Does **not** prevent widening in all contexts; if `initial` is an invalid literal, it errors *cleanly* instead of silently widening `S` to include it. |
| **TS 5.5** | **Inferred Type Predicates** | `arr.filter(x => x !== undefined)` now narrows automatically from `(T \| undefined)[]` to `T[]`! | Only inferred when the function has a **single `return`** (or simple branches) with **no explicit return annotation**, does **not** mutate parameters, and acts as an "if and only if" truthiness check. |
| **TS 5.5** | **Regex Syntax Checking** | Catches unescaped parens, invalid backreferences, unknown flags, and bad Unicode property escapes at compile time. | Only checks **regex literals** (`/foo/`), **not** `new RegExp(dynamicStr)`. Also note: invalid regexes can still fail if run on older JS engines targeting lower ES versions. |
| **TS 5.5** | **`isolatedDeclarations`** | Requires explicit type annotations on exported functions/values so `.d.ts` files can be emitted **without** running the full TypeScript type checker (enables Oxc / SWC / parallel CI `.d.ts` emit). | Breaks inference on exported arrow functions and object literals (`export const fn = (x: number) => x + 1` must annotate return type). Trade-off: slightly more verbose public APIs for massive monorepo build wins. |
| **TS 5.6** | **Disallowed Nullish & Truthy Checks** | Flags bugs like `if (/regex/)`, `if (x => x)`, `if (a ?? b)` where a branch is *always* truthy/nullish. | Only catches obvious always-truthy literals/expressions; doesn't replace strict boolean lint rules (`@typescript-eslint/strict-boolean-expressions`). |
| **TS 5.7** | `--rewriteRelativeImportExtensions` | Rewrites `.ts` → `.js` on relative imports during emit, enabling source files to use `.ts` extensions for Node/Deno/Bun *and* still emit valid JS. | Only rewrites **relative** paths (`./foo.ts`), NOT path aliases or bare specifiers. Requires `allowImportingTsExtensions`. |
| **TS 5.8** | **`erasableSyntaxOnly`** | Errors on TS syntax that **requires runtime JS emit** (`enum`, `namespace` with runtime code, parameter properties `constructor(public x: number)`). Built specifically for **Node.js native type stripping** (`node app.ts`). | `const enum`, `enum`, and parameter properties **fail**! Migrate enums to `as const` objects + union types, and parameter properties to explicit class fields. |
| **TS 5.8** | `--module nodenext` `require(esm)` | Matches Node 22+'s ability to synchronously `require()` ESM graphs without top-level `await`. | If your package uses `require(esm)` internally, older Node (<20.19 / <22.12) consumers will crash at runtime with `ERR_REQUIRE_ESM`. |
| **TS 5.9** | **`tsc --init` Modern Defaults & `import defer`** | Tighter modern `tsconfig` defaults (e.g., `strict`, `verbatimModuleSyntax`, `isolatedModules`, `noUncheckedSideEffectImports`), expandable hover tooltips, and `import defer * as mod from "./heavy"` support. | `import defer` only defers module *evaluation* (not fetching/parsing), and only works with namespace imports (`* as ns`), not named imports. |
| **2025–2026 Ecosystem** | **TS Native Port (`tsgo` / Project Corsa)** | Microsoft's Go port of the TS compiler delivers ~10x faster typechecking and editor startup on huge monorepos. | **Same type system semantics** — optimizations like `isolatedDeclarations` and clean module boundaries still matter even with a faster compiler. |

### 1.2 `erasableSyntaxOnly` Migration Patterns (Node.js Native TS)

```ts
// ❌ FAILS under erasableSyntaxOnly & Node native type stripping
enum Role { Admin = "ADMIN", User = "USER" }
class Service {
  constructor(private readonly db: Db) {}
}

// ✅ PASSES: 100% erasable syntax (zero runtime transform)
const Role = { Admin: "ADMIN", User: "USER" } as const;
type Role = (typeof Role)[keyof typeof Role];

class Service {
  private readonly db: Db;
  constructor(db: Db) {
    this.db = db;
  }
}
```

### 1.3 TypeScript vs Runtime Safety (Zod / Valibot / Standard Schema v1)

TypeScript types are **100% erased at runtime**. Any external boundary (`fetch().json()`, `JSON.parse`, `process.env`, webhooks, URL params, DB rows, `localStorage`) is effectively `unknown`.

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  role: z.enum(["admin", "member"]),
});

// Single source of truth: runtime validator derives compile-time type
type User = z.infer<typeof UserSchema>;

async function fetchUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  const raw: unknown = await res.json();
  return UserSchema.parse(raw); // Throws structured ZodError on drift
}
```

**Interview talking point (2025–2026):** Mention **Standard Schema v1** (`~standard.validate`), which lets libraries like tRPC, TanStack Form, Hono, and React Hook Form accept **any** compliant validator (Zod, Valibot, ArkType) without coupling to one vendor—and lets teams pick **Valibot** for tiny client bundles or **Zod** for ergonomics.

### 1.4 Monorepo Build Performance Tuning Playbook

When a monorepo hits 30–120s typecheck times, diagnose **before** guessing:
1. **Measure:** `tsc --noEmit --extendedDiagnostics` → separate `Parse time`, `Bind time`, `Check time`, and `Instantiations`.
2. **Trace:** `tsc --noEmit --generateTrace ./trace` → run `npx @typescript/analyze-trace ./trace` to find hot `checkType` pairs and pathological union explosions.
3. **Architecture levers (biggest wins first):**
   - Enable **`composite: true` + `incremental: true`** with Project References (`tsc -b`).
   - Enable **`isolatedDeclarations: true`** so downstream packages generate `.d.ts` in parallel via SWC/Oxc/esbuild without waiting for full typechecking.
   - Kill **giant barrel files** (`packages/ui/index.ts` re-exporting 200 components) — use direct subpath exports in `package.json`.
   - Prefer **`interface extends`** over huge **`type` intersections (`&`)** — TS caches interface relationships much better than recursive intersection instantiations.
   - Set `skipLibCheck: true` in app builds (keep a dedicated nightly/CI job to validate your own published `.d.ts` files).

### 1.5 Real-World `strict: false` → `strict: true` Migration Strategy

Never flip `"strict": true` in one giant PR on a 200k-line codebase. Use a **ratcheted, phased rollout**:
1. **Phase 0 (Baseline):** Keep `strict: false` in root, enable `strict: true` in `tsconfig.strict.json` for **all new files/packages** (enforced in CI via lint/script).
2. **Phase 1 (Highest-ROI flags first):** Turn on `noImplicitThis`, `alwaysStrict`, `strictBindCallApply`, `strictFunctionTypes` (low error count, high signal).
3. **Phase 2 (The big one — `strictNullChecks`):** Roll out folder-by-folder using `typescript-strict-plugin` or a tracked allowlist. Never spam `x!` (non-null assertions) or `as any` to "make it green"—use explicit guards or `@ts-expect-error` with a ticket ID and a CI **count ratchet** that can only go down.
4. **Phase 3 (`noImplicitAny`):** Annotate public/module boundaries first; let internal inference flow from boundaries inward.
5. **Phase 4 (Beyond `strict: true`):** Turn on `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` for new/critical packages.

---

## 2. 10 Verbatim "60-Second Answer vs 3-Minute Deep-Dive" Scripts

### Script 1: Inferred Type Predicates (TS 5.5)
- **60-Second Answer:**
  > "Before TS 5.5, `arr.filter(x => x != null)` still returned `(T | null)[]` unless you wrote a manual type predicate `(x): x is T => ...`. Since TS 5.5, TypeScript infers the type predicate automatically from control-flow analysis inside simple callback functions, eliminating brittle manual predicates that could lie."
- **3-Minute Deep-Dive:**
  > "The compiler only infers a predicate when four conditions hold: (1) the function has **no explicit return type annotation** and no explicit predicate; (2) it has a **single `return`** statement (or returns that directly reflect truthiness); (3) it does **not mutate** the parameter; and (4) the returned boolean represents an 'if and only if' refinement (so `x => x !== 'admin'` on `string` won't wrongly claim `x` is narrowed unless it's a finite union). Note the subtle trap with `Boolean`: `arr.filter(Boolean)` still **doesn't** narrow in all cases because `Boolean` is typed in `lib.es5.d.ts` as `BooleanConstructor` returning plain `boolean`. Writing `arr.filter(x => Boolean(x))` works, though watch out because it also strips falsy values like `0` and `""`!"

### Script 2: `NoInfer<T>` (TS 5.4)
- **60-Second Answer:**
  > "`NoInfer<T>` is a built-in utility type that tells TypeScript: *do not use this parameter's argument as an inference candidate for `T`.* It fixes the classic bug where a typo in a default/initial value silently widens the generic union instead of throwing a compile error."
- **3-Minute Deep-Dive:**
  > "Consider `function createStreetLight<C extends string>(colors: C[], defaultColor: C)`. Calling `createStreetLight(['red', 'green'], 'blue')` infers `C` as `'red' | 'green' | 'blue'` and **succeeds**! Changing the signature to `defaultColor: NoInfer<C>` forces `C` to be inferred strictly from `colors` (`'red' | 'green'`), so `'blue'` becomes a crisp type error. Previously, library authors used a hack like `C & {}` or `[C][C extends any ? 0 : never]`, which slowed checking and produced ugly errors. `NoInfer<T>` is intrinsic to the compiler—zero recursion overhead and cleaner diagnostics."

### Script 3: `erasableSyntaxOnly` & Node.js Native TS Execution
- **60-Second Answer:**
  > "TS 5.8's `erasableSyntaxOnly` forbids TypeScript features that emit runtime JavaScript—specifically `enum`, runtime `namespace`s, and constructor parameter properties. It ensures your code runs directly under Node.js's built-in type stripping (and Vite/esbuild/SWC single-file transforms) with zero transpilation step."
- **3-Minute Deep-Dive:**
  > "Node.js strips type annotations by replacing them with whitespace—preserving exact line and column numbers without needing source maps! Because it doesn't rewrite AST structure, anything that *generates* runtime code (`enum`, `const enum`, `namespace`, `constructor(public id: string)`) fails unless you opt into transform mode. Pairing `erasableSyntaxOnly: true` with `verbatimModuleSyntax: true` and `allowImportingTsExtensions: true` guarantees a clean split: JavaScript owns runtime semantics, and TypeScript owns *strictly* erasable types."

### Script 4: `isolatedDeclarations` (TS 5.5)
- **60-Second Answer:**
  > "`isolatedDeclarations` requires explicit type annotations on your module's exported API surface so tools like Oxc, SWC, or `tsgo` can emit `.d.ts` files **per file in parallel** without running the full TypeScript type checker. It's one of the biggest build-speed unlocks for large monorepos."
- **3-Minute Deep-Dive:**
  > "In classic TS Project References (`tsc -b`), Package B can't even *start* typechecking until Package A finishes full typechecking and writes its `.d.ts` files—creating a serial waterfall across the dependency graph. With `isolatedDeclarations: true`, each package emits its `.d.ts` files syntactically in milliseconds, allowing all packages to typecheck **simultaneously** in parallel. The trade-off is verbosity: exported functions need explicit return types, and exported objects can't rely on inferred shapes from complex expressions (use `as const` or explicit annotations). It also makes public API changes intentional and easier to review in PRs."

### Script 5: TS vs Zod / Runtime Validation
- **60-Second Answer:**
  > "TypeScript only checks code at **compile time**; all types disappear at runtime. Any data crossing a network, storage, or user boundary can violate those types silently. We pair TS with runtime validators like Zod (or Valibot for smaller bundles) using `z.infer<typeof Schema>` so validation and static types share one source of truth."
- **3-Minute Deep-Dive:**
  > "Two senior-level pitfalls: (1) Writing `const data = await res.json() as User` is a **type lie**—if the backend renames a field or returns `null`, your app crashes three components deeper with `Cannot read properties of undefined`. (2) Avoid duplicating a TS `interface` AND a separate Zod schema—they drift inevitably. Instead, derive the TS type from the schema (`z.infer<typeof UserSchema>`) or use **Standard Schema v1** so framework code stays validator-agnostic. At high-throughput internal boundaries, validate at the *edge* (API ingress/egress) and trust internal branded types inside the domain core."

### Script 6: `strict: false` → `strict: true` Migration
- **60-Second Answer:**
  > "I never flip `strict: true` in one mega-PR. I keep new code 100% strict from day one, turn on cheap high-ROI flags first, then roll out `strictNullChecks` and `noImplicitAny` folder-by-folder using a CI error-count ratchet—banning lazy `as any` or `!` escape hatches."
- **3-Minute Deep-Dive:**
  > "The biggest trap in real migrations is 'strictness theater'—silencing errors with `user!.email` or `as any` just to turn the flag green, which actually makes the code *worse* because it hides real nulls from reviewers. Instead, use `@ts-expect-error` with an owner/ticket comment (it even auto-errors once the bug is fixed!) and run a CI script that enforces `errorCount <= baseline`. Do `strictNullChecks` before `noImplicitAny`, because once nullability is modeled accurately, many `any` fixes become obvious. After `strict: true`, push for `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` on core business logic."

### Script 7: Monorepo Typecheck Performance
- **60-Second Answer:**
  > "First I measure with `tsc --extendedDiagnostics` and `--generateTrace` plus `@typescript/analyze-trace` instead of guessing. Then I fix the top bottlenecks: remove giant barrel files, split into Project References with `composite` + `incremental`, adopt `isolatedDeclarations` for parallel `.d.ts` emit, and replace complex recursive type intersections with cached `interface`s."
- **3-Minute Deep-Dive:**
  > "Two hidden killers show up constantly in `--generateTrace` flamegraphs: (1) **barrel files** (`index.ts` re-exporting hundreds of modules), which force TS to load and check massive dependency subgraphs for a single import; and (2) **unbounded conditional/mapped type instantiations** in ORM/router/form generics (you'll see `Instantiations` jump into the millions). Also note the architectural split: use fast bundlers (esbuild/SWC/Vite/Turbopack) for dev HMR, and run `tsc -b` (or `tsgo`) strictly for typechecking in CI and editor tasks."

### Script 8: `satisfies` vs Type Annotation vs `as`
- **60-Second Answer:**
  > "A type annotation (`: Config`) validates **and widens** the value to `Config`, losing exact literal types. `as Config` **forces** the type unsafely (it can hide missing or wrong properties). `satisfies Config` gets the best of both: it validates conformance **without widening**, keeping exact literal and narrow types intact."
- **3-Minute Deep-Dive:**
  > "Take a color map `const palette = { red: [255, 0, 0], green: '#00ff00' } satisfies Record<string, string | number[]>`. With `: Record<...>`, calling `palette.green.toUpperCase()` errors because TS only knows it's `string | number[]`. With `satisfies`, TS validates every entry *and* remembers `palette.green` is specifically `string`, so `.toUpperCase()` compiles cleanly. Combine `as const satisfies T` for readonly literal registries that must also conform to a contract."

### Script 9: `unknown` vs `any` vs `never`
- **60-Second Answer:**
  > "`any` turns off type checking completely—it's both a top and bottom type and spreads silently. `unknown` is the **safe top type**: anything is assignable to it, but you must narrow it before use. `never` is the **bottom type**: nothing is assignable to it, making it ideal for unreachable branches and exhaustive `switch` checks."
- **3-Minute Deep-Dive:**
  > "Use `unknown` in `catch (err: unknown)` (default with `useUnknownInCatchVariables`), `JSON.parse` wrappers, and external API inputs. A great way to explain `never` in interviews is its algebra in unions and intersections: `T | never` collapses to `T`, and `T & never` collapses to `never`. That's why conditional types distribute over `never` to produce `never`—a classic gotcha when checking `T extends never ? true : false` (wrap it as `[T] extends [never]` to fix it!)."

### Script 10: Regex Syntax Checking (TS 5.5) & Subtle TS Edge Cases
- **60-Second Answer:**
  > "TS 5.5 validates regex literals at compile time—catching invalid flags, unclosed groups, bad backreferences, and unknown Unicode escapes that previously blew up at runtime as `SyntaxError`. It respects your configured `--target`, so ES2018+ features like lookbehind flag errors if you target ES2017."
- **3-Minute Deep-Dive:**
  > "Important caveat: it only validates **static regex literals** (`/abc/`), not `new RegExp(str)` calls where the pattern is a string. It also doesn't detect **ReDoS** (catastrophic backtracking like `/(a+)+$/`)—you still need ESLint/security checks for exponential regex runtime complexity. In interviews, mentioning what static checks *cannot* catch (dynamic strings, ReDoS, runtime API shapes) signals production maturity."

---

## 3. 6 Interviewer Follow-Up Trap Chains

### Trap Chain 1: `filter` Narrowing Trap (TS 5.5)
- **Initial Q:** "In TS 5.5+, does `const valid = items.filter(Boolean)` narrow `(User | null | undefined)[]` to `User[]`?"
- **Trap Follow-Up 1:** "Wait—why does `items.filter(x => Boolean(x))` work when `items.filter(Boolean)` doesn't?"
- **Trap Follow-Up 2:** "And what bug happens if you do `[0, 1, 2, null].filter(x => Boolean(x))`?"
- **Winning Answer:**
  > "`Boolean` is declared in TS's stdlib as a constructor interface returning plain `boolean` (not a predicate), so passing it directly won't infer a predicate. Wrapping it in an arrow function `x => Boolean(x)` triggers TS 5.5's inferred predicate analysis. However, `Boolean(0)` and `Boolean('')` are `false`, so you **silently drop valid falsy numbers/strings**. Prefer `items.filter(x => x != null)` for null/undefined removal."

### Trap Chain 2: `NoInfer<T>` Inference Leakage
- **Initial Q:** "Why does this call compile even though `'purple'` isn't in the array?"
  ```ts
  function pick<T extends string>(options: T[], fallback: T): T { return fallback; }
  pick(["red", "green"], "purple");
  ```
- **Trap Follow-Up 1:** "How do you fix it cleanly in TS 5.4+ without runtime changes?"
- **Trap Follow-Up 2:** "What if `options` is typed `readonly T[]` and the caller passes a non-`as const` array variable?"
- **Winning Answer:**
  > "TS collects inference candidates for `T` from **both** parameters, widening `T` to `'red' | 'green' | 'purple'`. Fix: `fallback: NoInfer<T>` (TS 5.4+). If the caller passes `const opts = ['red', 'green']`, TS already widened `opts` to `string[]`, so `T` becomes `string` and `'purple'` passes again—fix *that* by combining with a **`const` type parameter** (`<const T extends string>`) or `as const` at the call site."

### Trap Chain 3: `erasableSyntaxOnly` Breaks Legacy Enums
- **Initial Q:** "We ran `node server.ts` on Node 22+ and got `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` on our `enum Status`. Why?"
- **Trap Follow-Up 1:** "Why can't Node just strip `enum` like it strips `interface`?"
- **Trap Follow-Up 2:** "How do you migrate `enum` cleanly *and* keep both runtime iteration (`Object.values`) and type safety?"
- **Winning Answer:**
  > "Because `enum` (and parameter properties / runtime `namespace`s) generate **runtime JS objects** (and reverse mappings for numeric enums)—they can't simply be erased with whitespace. Enable `"erasableSyntaxOnly": true` in `tsconfig.json` to catch these at compile time, and migrate to `export const Status = { Open: "OPEN", Closed: "CLOSED" } as const; export type Status = (typeof Status)[keyof typeof Status];`."

### Trap Chain 4: `as` Casting vs Runtime Drift
- **Initial Q:** "Is `const cfg = JSON.parse(raw) as AppConfig;` safe in strict TypeScript?"
- **Trap Follow-Up 1:** "Why didn't `strict: true` catch it?"
- **Trap Follow-Up 2:** "What's the smallest change to make it *actually* type-safe with zero duplicate type definitions?"
- **Winning Answer:**
  > "No! `JSON.parse` returns `any`, and `as AppConfig` skips all runtime checks. `strict: true` trusts explicit type assertions. Fix: define a `Zod` (or `Valibot`) schema `AppConfigSchema`, derive `type AppConfig = z.infer<typeof AppConfigSchema>`, and replace the cast with `AppConfigSchema.parse(JSON.parse(raw))` (or `safeParse` for user-facing error recovery)."

### Trap Chain 5: `isolatedDeclarations` Build Bottleneck
- **Initial Q:** "Our 40-package monorepo takes 90 seconds to typecheck in CI because packages build sequentially. Why won't adding more CPU cores help?"
- **Trap Follow-Up 1:** "What does `isolatedDeclarations: true` change about how `.d.ts` files are produced?"
- **Trap Follow-Up 2:** "What's one downside teams hit when turning it on?"
- **Winning Answer:**
  > "Project References serialize on **`.d.ts` emit**: Package B waits for Package A's *full typecheck* to finish before B can know A's types, starving extra CPU cores. `isolatedDeclarations` requires explicit annotations on exports so `.d.ts` files can be generated **purely syntactically** (in parallel, without typechecking). Downside: slightly more verbose exported signatures and initial migration churn on existing packages."

### Trap Chain 6: `[T] extends [never]` Distribution Trap
- **Initial Q:** "What is `type IsNever<T> = T extends never ? true : false;` evaluated with `T = never`?"
- **Trap Follow-Up 1:** "Why on earth does it evaluate to `never` instead of `true`?!"
- **Trap Follow-Up 2:** "How do you fix it?"
- **Winning Answer:**
  > "Because `T` is a naked type parameter in a conditional type, it **distributes over unions**. `never` is the **empty union** (0 members), so the conditional executes 0 times and returns `never`! Fix: wrap both sides in a tuple to disable distribution: `type IsNever<T> = [T] extends [never] ? true : false;`."

---

## 4. Leveling / Bar-Raiser Rubric (Mid vs Senior vs Staff)

| Dimension | Mid-Level (L4) | Senior (L5) | Staff / Principal (L6+) |
| --- | --- | --- | --- |
| **Type System Fluency** | Uses unions, generics, `Partial`/`Pick`/`Omit`, and `strict: true`. | Uses `satisfies`, `NoInfer<T>`, inferred predicates, branded types, and `assertNever` exhaustiveness naturally. | Balances expressiveness vs compiler perf; prevents over-engineered type gymnastics that break error messages and IDE responsiveness. |
| **Runtime Boundaries** | Uses `as` casts occasionally; understands types vanish at runtime. | Validates all untrusted inputs with Zod/Valibot + `z.infer`; uses `unknown` at boundaries and `Error.isError` / `useUnknownInCatchVariables`. | Standardizes schema-first contracts (OpenAPI / tRPC / Standard Schema v1) across FE/BE teams to eliminate drift systemically. |
| **Modern TS & Node** | Knows `tsconfig.json` basics. | Configures `erasableSyntaxOnly`, `verbatimModuleSyntax`, `noUncheckedIndexedAccess`, and `rewriteRelativeImportExtensions` cleanly. | Leads zero-transpile Node/Edge TS adoption, defines company-wide `tsconfig` presets, and tracks `tsgo` / ecosystem shifts pragmatically. |
| **Migrations & Scale** | Fixes TS errors locally when asked. | Plans phased `strict: false → true` rollouts with `@ts-expect-error` budgets and CI ratchets—without `as any` spam. | Diagnoses monorepo perf with `--generateTrace` + `@typescript/analyze-trace`, rolls out `isolatedDeclarations` + Project References, cutting CI build times materially. |

---

## 5. Night-Before-Interview Rapid-Fire Flashcards (20 Crisp Q→A Pairs)

1. **Q:** What problem does `NoInfer<T>` (TS 5.4) solve? **A:** Stops a parameter from adding unwanted inference candidates that widen `T` instead of reporting a type error.
2. **Q:** What does `arr.filter(x => x != null)` return in TS 5.5+? **A:** `NonNullable<T>[]` (automatically inferred type predicate!).
3. **Q:** Why doesn't `arr.filter(Boolean)` always narrow? **A:** `Boolean` in stdlib returns plain `boolean`, not a type predicate. Use `x => x != null` (also avoids dropping `0`/`""`).
4. **Q:** What does `erasableSyntaxOnly` (TS 5.8) disallow? **A:** Non-erasable syntax that emits runtime JS: `enum`, runtime `namespace`, and constructor parameter properties.
5. **Q:** Why was `erasableSyntaxOnly` created? **A:** Compatibility with Node.js native TS execution (whitespace type stripping with no transpiler).
6. **Q:** What is the best replacement for `enum` under `erasableSyntaxOnly`? **A:** `const Foo = { A: "A", B: "B" } as const; type Foo = (typeof Foo)[keyof typeof Foo];`.
7. **Q:** What does `isolatedDeclarations` (TS 5.5) enable? **A:** Fast parallel `.d.ts` emission without running the full TypeScript type checker.
8. **Q:** What is the trade-off of `isolatedDeclarations`? **A:** Exported functions/values must carry explicit type annotations.
9. **Q:** What does TS 5.5's regex syntax checker NOT catch? **A:** Dynamic `new RegExp(str)` patterns and ReDoS (catastrophic backtracking).
10. **Q:** What two critical safety flags are NOT included in `"strict": true`? **A:** `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`.
11. **Q:** `type X = never extends never ? true : false` vs `IsNever<never>`? **A:** Direct is `true`; naked `T extends never` distributes over the empty union and evaluates to `never`. Wrap `[T] extends [never]`.
12. **Q:** `satisfies` vs type annotation (`: T`)? **A:** `satisfies` validates conformance *without* widening or losing exact literal types.
13. **Q:** `unknown` vs `any`? **A:** `unknown` is the safe top type (must narrow before use); `any` disables type checking.
14. **Q:** What does `Standard Schema v1` solve? **A:** Common validation interface (`~standard.validate`) so libraries accept Zod, Valibot, or ArkType interchangeably.
15. **Q:** What CLI flag diagnoses slow TypeScript builds? **A:** `--extendedDiagnostics` (summary) and `--generateTrace ./trace` + `@typescript/analyze-trace` (flamegraph/hotspots).
16. **Q:** Why do giant barrel files (`index.ts`) hurt TS perf? **A:** Importing one symbol forces TS to load/check a huge subgraph of re-exported modules.
17. **Q:** In `strict: false → true` migrations, why prefer `@ts-expect-error` over `@ts-ignore`? **A:** `@ts-expect-error` **fails** once the underlying error is fixed, preventing stale suppressions.
18. **Q:** What does `--rewriteRelativeImportExtensions` (TS 5.7) do? **A:** Rewrites relative `.ts` imports to `.js` during emit so source works both natively and when compiled.
19. **Q:** What is `verbatimModuleSyntax`? **A:** Requires `import type` for type-only imports so single-file transpilers/strippers never drop or keep the wrong import.
20. **Q:** Why are `interface extends` often faster than `type` `&` intersections in huge repos? **A:** TS caches named `interface` hierarchies by identity; complex intersections re-instantiate and check structurally more often.

---

## 6. Production TypeScript Patterns, Config Blueprints & Debugging Playbook

### 6.1 Modern `tsconfig.json` Blueprints (2025–2026)

#### Blueprint A: Strict App / Web Project (Bundler Mode — Vite / Next.js / Turbopack)
```jsonc
{
  "compilerOptions": {
    "target": "ES2024",
    "lib": ["ES2024", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "preserve",
    "noEmit": true,

    // Strictness core + the 2 flags missing from strict:true
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,

    // Modern single-file bundler / transform safety
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "noUncheckedSideEffectImports": true,
    "resolveJsonModule": true,
    "skipLibCheck": true
  }
}
```

#### Blueprint B: Node.js 22+ Native Type-Stripping Project (`erasableSyntaxOnly`)
```jsonc
{
  "compilerOptions": {
    "target": "ES2024",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "noEmit": true,

    // Enforces 100% Node-native erasable syntax
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,

    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true
  }
}
```

#### Blueprint C: Monorepo Shared Library (`isolatedDeclarations` + Project References)
```jsonc
{
  "compilerOptions": {
    "composite": true,
    "incremental": true,
    "declaration": true,
    "declarationMap": true,
    "isolatedDeclarations": true, // Unlocks parallel .d.ts emit via Oxc/SWC!
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": false // Library packages should verify their own types cleanly
  }
}
```

---

### 6.2 Six Practical Type-Level & Boundary Patterns

#### Pattern 1: Exhaustive Discriminated Union Handler With `assertNever`
```ts
type PaymentState =
  | { status: "idle" }
  | { status: "pending"; attempt: number }
  | { status: "paid"; receiptId: string }
  | { status: "failed"; reason: string };

function assertNever(value: never, msg = "Unhandled case"): never {
  throw new Error(`${msg}: ${JSON.stringify(value)}`);
}

function renderStatus(state: PaymentState): string {
  switch (state.status) {
    case "idle":
      return "Ready";
    case "pending":
      return `Attempt #${state.attempt}`;
    case "paid":
      return `Receipt: ${state.receiptId}`;
    case "failed":
      return `Error: ${state.reason}`;
    default:
      // Adding a new union member causes an immediate compile error here!
      return assertNever(state);
  }
}
```

#### Pattern 2: Branded IDs + Zod Boundary Parsing (Zero Runtime Overhead Inside Core)
```ts
import { z } from "zod";

declare const __brand: unique symbol;
type Brand<T, B extends string> = T & { readonly [__brand]: B };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;

const UserIdSchema = z.string().uuid().transform((id): UserId => id as UserId);
const OrderIdSchema = z.string().uuid().transform((id): OrderId => id as OrderId);

function getOrderForUser(userId: UserId, orderId: OrderId) { /* ... */ }

const uid = UserIdSchema.parse("11111111-1111-4111-8111-111111111111");
const oid = OrderIdSchema.parse("22222222-2222-4222-8222-222222222222");
// getOrderForUser(oid, uid); // ❌ Compile error! OrderId is not assignable to UserId
getOrderForUser(uid, oid);    // ✅
```

#### Pattern 3: `NoInfer<T>` + `const` Type Parameter (Perfect Enum-Free APIs)
```ts
function createMachine<const TState extends string>(config: {
  states: readonly TState[];
  initial: NoInfer<TState>;
  onTransition?: (from: NoInfer<TState>, to: NoInfer<TState>) => void;
}) {
  return config;
}

createMachine({
  states: ["idle", "loading", "ready"],
  initial: "idle", // ✅ Autocomplete & strict check against "idle" | "loading" | "ready"
  // initial: "oops", // ❌ Error: Type '"oops"' is not assignable to '"idle" | "loading" | "ready"'
});
```

#### Pattern 4: Safe `Result<T, E>` Instead of Untyped `throw`
```ts
type Result<T, E = Error> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: E };

async function safeParseJson<T>(
  raw: string,
  schema: { parse(input: unknown): T }
): Promise<Result<T, unknown>> {
  try {
    return { ok: true, value: schema.parse(JSON.parse(raw)) };
  } catch (error) {
    return { ok: false, error };
  }
}
```
> **Why interviewers love this:** TypeScript doesn't have typed `throws` clauses—`catch (err)` is always `unknown`. Returning a discriminated `Result<T, E>` makes expected failures explicit in the type signature.

#### Pattern 5: `isolatedDeclarations`-Clean Export Style
```ts
// ❌ Fails isolatedDeclarations: return type & object literal shape require checker
// export const makeUser = (name: string) => ({ name, role: "member" as const });

// ✅ Passes isolatedDeclarations: fast syntactic .d.ts emit!
export interface MemberUser {
  readonly name: string;
  readonly role: "member";
}

export const makeUser = (name: string): MemberUser => ({
  name,
  role: "member",
});
```

#### Pattern 6: Exact `noUncheckedIndexedAccess` Handling Without `!`
```ts
const scores: number[] = [10, 20, 30];
// Under noUncheckedIndexedAccess: scores[0] is `number | undefined`
const first = scores[0];
if (first !== undefined) {
  console.log(first + 1); // ✅ Safely narrowed to `number`
}

// Array.prototype.at(-1) is also `number | undefined`
const last = scores.at(-1) ?? 0; // ✅ Explicit fallback, no runtime NaN
```

---

### 6.3 `--extendedDiagnostics` Triage Table (What Each Number Means)

| Diagnostic Metric | Healthy / Warning Sign | Root Cause & First Fix |
| --- | --- | --- |
| **`Files` / `Lines`** | Unexpectedly huge (e.g., 8,000 files for a small app) | Missing `exclude` (`dist`, `.next`, `build`), giant barrel files, or importing `lodash` instead of subpath imports. |
| **`Parse time`** | High relative to `Check time` | Too many files loaded via broad `include` globs or barrel re-exports. |
| **`Check time`** | > 80% of total compile time | Complex conditional/mapped types, huge discriminated unions, or deeply nested generic libraries (tRPC/Prisma/Zod). |
| **`Instantiations`** | > 1,000,000–2,000,000 | Recursive types or giant `type` `&` intersections — replace with `interface extends`, simplify generic inference, or split types. |
| **`Memory used`** | > 1.5–2 GB in a single `tsc` run | Monolith without Project References (`composite: true`). Split into smaller referenced packages. |
| **`Emit time`** | High in CI | Use `tsc --noEmit` for checking and SWC/esbuild/Oxc for emit — or enable `isolatedDeclarations`. |

---

### 6.4 CI Ratchet Template for `strict: false` → `strict: true`

```bash
# 1. Record baseline error count under target strict flag
npx tsc --noEmit --strictNullChecks 2>&1 | grep -c "error TS" > .ts-strict-baseline

# 2. In CI: fail ONLY if new strict errors were introduced
CURRENT=$(npx tsc --noEmit --strictNullChecks 2>&1 | grep -c "error TS" || true)
BASELINE=$(cat .ts-strict-baseline)
if [ "$CURRENT" -gt "$BASELINE" ]; then
  echo "❌ strictNullChecks errors increased: $BASELINE -> $CURRENT"
  exit 1
fi
```
> **Pro tip to mention in Bar-Raiser interviews:** Combine this ratchet with an ESLint ban on new `as any` and `@ts-ignore` (requiring `@ts-expect-error -- <JIRA-123>` instead) so teams pay down debt monotonically every sprint without freezing feature delivery.

---

## Appendix: Drills, Mistakes & Night-Before Revision

> Note: pitfalls, type challenges, and flashcards already exist above; timed drills and a tick-box checklist were missing. This appendix adds those plus weak-vs-strong contrasts and hidden-answer recall.

### Common Mistakes: Weak vs Strong

| # | Weak answer / move | Strong answer / move | Why it matters |
|---|---|---|---|
| 1 | Sprinkling `any` to make errors go away. | Use `unknown` at boundaries, narrow with guards, reserve `any` with a comment and a ticket. | `any` disables the safety you adopted TS for. |
| 2 | Type assertions (`as`) instead of validation. | Validate untrusted data at runtime (schema/parser), then types follow truth. | Assertions lie; APIs change. |
| 3 | "Interfaces and types are identical, pick either." | Explain declaration merging, unions/intersections, mapped/conditional types, and team convention. | Shows depth beyond syntax. |
| 4 | Optional everything to avoid null errors. | Model states precisely: discriminated unions, required fields, exhaustive switches. | Optional soup pushes crashes to runtime. |
| 5 | Enums everywhere by habit. | Compare enums vs union of literals vs const objects; know runtime cost and tree-shaking. | Modern codebases often prefer literal unions. |
| 6 | Generics with single use / `T` meaning nothing. | Generics only where a relationship between inputs/outputs exists; name meaningfully. | Fake generics add noise, not safety. |
| 7 | Ignoring `strict` flags in legacy code forever. | Enable strict incrementally per flag, track burn-down, protect new code first. | Migration realism is a senior signal. |
| 8 | Typing API responses by hand, drifting from backend. | Generate/share contracts (OpenAPI/codegen/shared package) and validate at edges. | Drift is where production type bugs live. |
| 9 | Over-engineered type gymnastics nobody can read. | Prefer readable types; advanced types only where they prevent real bugs, with tests. | Maintainability beats cleverness. |
| 10 | "TypeScript guarantees runtime safety." | Types erase at compile time; runtime validation, tests, and error handling still required. | The single most important TS truth. |

### Timed Practice Drills

**Drill 1 — Narrowing sprint (10 minutes).** Given union types, write type guards and exhaustive switches for five cases. *Pass:* `never` check present, no assertions, unknown handled safely.

**Drill 2 — Utility types from scratch (15 minutes).** Implement Partial, Pick, Record, and a simple ReturnType using mapped/conditional types. *Pass:* correct variance intuition stated, works on a sample interface without errors.

**Drill 3 — API boundary design (15 minutes).** Type a paginated API response with runtime validation strategy. *Pass:* generics justified, error shape modelled, validation-at-edge explained.

**Drill 4 — Refactor the `any` (12 minutes).** Take a described function full of `any` and assertions; redesign its types. *Pass:* unknown plus narrowing, discriminated union where states exist, no `as` remaining without justification.

**Drill 5 — Config review talk-through (10 minutes).** Explain strict, noUncheckedIndexedAccess, exactOptionalPropertyTypes trade-offs for a real team. *Pass:* each flag tied to a bug class it prevents and a migration cost.

### Night-Before Revision Checklist

- [ ] I can explain structural typing and excess property checks.
- [ ] I know unknown vs any vs never, with examples.
- [ ] I can write discriminated unions with exhaustive handling.
- [ ] I can implement core utility types from scratch.
- [ ] I understand generics constraints and inference sites.
- [ ] I know interface vs type alias differences that matter.
- [ ] I can explain declaration files and module augmentation basics.
- [ ] I validate untrusted data at runtime; types alone are not safety.
- [ ] I can discuss strict-mode migration pragmatically.
- [ ] I have one story where types caught (or missed) a real bug.

### Active Recall Questions

1. unknown vs any?
<details><summary>Answer</summary>unknown forces narrowing before use; any disables checking entirely and infects downstream code.</details>

2. What is a discriminated union?
<details><summary>Answer</summary>Union members sharing a literal tag field, enabling narrowing and exhaustive switches.</details>

3. Why does `as` not validate?
<details><summary>Answer</summary>It is a compile-time assertion erased at runtime; the value is unchanged.</details>

4. Structural vs nominal typing?
<details><summary>Answer</summary>Compatibility by shape, not declared name; two identical shapes are interchangeable.</details>

5. What does `never` represent?
<details><summary>Answer</summary>The empty type: functions that never return, and exhaustive-check leftovers.</details>

6. Interface merging vs type alias?
<details><summary>Answer</summary>Interfaces merge declarations; aliases cannot, but aliases express unions and mapped types.</details>

7. When is a generic justified?
<details><summary>Answer</summary>When it captures a relationship between type positions that inference can use.</details>

8. `keyof` and indexed access use?
<details><summary>Answer</summary>Derive key unions and property types from existing types, keeping them in sync automatically.</details>

9. Why prefer literal unions over enums sometimes?
<details><summary>Answer</summary>No runtime object, simpler serialization, tree-shake friendly; enums help when a runtime mapping is needed.</details>

10. Exact optional properties: what changes?
<details><summary>Answer</summary>Distinguishes missing property from property explicitly set to undefined.</details>

11. How do you type a function that may fail?
<details><summary>Answer</summary>Result-style discriminated union or thrown typed errors with documented contract; pick one consistently.</details>

12. Declaration file purpose?
<details><summary>Answer</summary>Describe types for JS code/libraries without implementation.</details>

13. Covariance intuition for arrays/readonly?
<details><summary>Answer</summary>Readonly arrays are safely covariant; mutable arrays are unsoundly covariant in TS for pragmatism.</details>

14. First step migrating a JS codebase?
<details><summary>Answer</summary>allowJs, checkJs selectively, strict flags incrementally, protect new files, measure error burn-down.</details>

15. Types caught nothing in prod incident — why?
<details><summary>Answer</summary>Usually unvalidated external data, assertions, or any leaking across a boundary.</details>

### Worked Example & Self-Scoring

**Worked example — "The API changed a field and the app crashed despite TypeScript."** Weak path: blame the backend, add another assertion, move on. Strong path: trace where truth entered the system. The response was typed by hand and asserted with `as`, so the compiler believed a shape nobody verified at runtime. Fix the boundary: validate untrusted data with a runtime schema, derive the static type from that schema so they cannot drift, and model failure as a discriminated union the UI must handle exhaustively. Then audit other boundaries — local storage, URL params, postMessage, environment variables — because they are all untrusted input wearing typed costumes. Add a contract test or generated client so backend changes fail in CI instead of in production. This story carries the central TypeScript lesson interviewers probe: types are compile-time promises, and only runtime validation at boundaries makes them true. The same reasoning explains why `any` at a boundary infects everything downstream, why `unknown` plus narrowing is the safe default, and why exhaustive switches turn "we added a new status" from a silent bug into a compile error listing every place to update. Practise telling this story with your own real example if you have one; if not, present it as a design principle you apply, not as an incident you lived.

**Self-scoring rubric (score each drill 0–2).** Correctness without assertions; narrowing and exhaustiveness used; readability of the resulting types; boundary validation mentioned; honesty about where types cannot help. Totals: 8–10 interview-ready, 5–7 repeat tomorrow timed, below 5 re-read the section then retry closed-book. Keep a dated score table to see progress. Final evening: re-run only sub-8 drills, then stop and sleep.

**Final ten-minute routine.** Close the book. Say the five drill titles aloud and, for each, one sentence on what a passing attempt looks like. Then answer three recall questions chosen at random, speaking full sentences as if to an interviewer, and check the hidden answers only afterwards. Write down the single weakest topic you noticed and make it tomorrow's first drill — one named weakness, not a vague feeling. Prepare your opening self-introduction in two versions, sixty seconds and three minutes, using only facts you can defend under follow-up questions. Lay out practicalities: link, charger, water, notebook. Then stop. The last hour before sleep consolidates memory better than one more anxious re-read, and a rested candidate who reasons calmly outperforms an exhausted candidate who memorized one extra fact. Trust the score table: it shows what is ready and what is next, which is exactly the information anxiety tries to hide.
