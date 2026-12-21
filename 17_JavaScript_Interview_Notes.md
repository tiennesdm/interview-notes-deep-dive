# 17 — JavaScript Interview Bible (Basic → Advanced → Staff)

> **A textbook-grade reference covering ECMAScript specification semantics, V8 engine internals, async runtime mechanics, output-prediction puzzles, production polyfills, and staff-level system/performance trade-offs.**

---

## Target Roles & Difficulty Progression

| Level | Target Roles | Core Expectations |
| :--- | :--- | :--- |
| **Basic (L3–L4)** | Junior / Frontend Engineer | Primitives vs references, equality, closures, hoisting, `this` basics, array methods, basic Promises. |
| **Intermediate (L4–L5)** | Senior Frontend / Full-Stack | Prototypal inheritance, descriptors, Event Loop & microtasks, `async`/`await`, ESM vs CJS, polyfills. |
| **Advanced (L5–L6)** | Senior / Lead Engineer | `ToPrimitive` coercion, generator desugaring, `Proxy`/`Reflect`, weak collections, modern ES2020–ES2025, security. |
| **Staff / Principal (L6–L7)** | Staff / Principal / Runtime | V8 Ignition/Sparkplug/Maglev/TurboFan, Shapes/ICs, Orinoco GC, closure memory leaks, Node libuv phases, spec invariants. |

---

## Complete Table of Contents

- **Part 1: Fundamentals & Execution Model**
  - [1.1 Types, Representation & Spec-Level Coercion](#11-types-representation--spec-level-coercion)
  - [1.2 Execution Contexts, Lexical Environments & Scope Chain](#12-execution-contexts-lexical-environments--scope-chain)
  - [1.3 Hoisting & Temporal Dead Zone (TDZ)](#13-hoisting--temporal-dead-zone-tdz)
  - [1.4 Closures, `[[Environment]]` & Memory Retention](#14-closures-environment--memory-retention)
- **Part 2: Objects, Prototypes, `this` & Async Internals**
  - [2.1 `this` Binding Rules & Precedence](#21-this-binding-rules--precedence)
  - [2.2 Prototypal Inheritance, `new` & ES6 Classes](#22-prototypal-inheritance-new--es6-classes)
  - [2.3 Property Descriptors & Object Integrity](#23-property-descriptors--object-integrity)
  - [2.4 The Event Loop: Browser vs Node.js](#24-the-event-loop-browser-vs-nodejs)
  - [2.5 Promises/A+ State Machine & `async`/`await` Desugaring](#25-promisesa-state-machine--asyncawait-desugaring)
- **Part 3: Advanced ECMAScript & Engine Internals**
  - [3.1 V8 Pipeline: Ignition, Sparkplug, Maglev & TurboFan](#31-v8-pipeline-ignition-sparkplug-maglev--turbofan)
  - [3.2 Hidden Classes (Shapes/Maps) & Inline Caches](#32-hidden-classes-shapesmaps--inline-caches)
  - [3.3 Garbage Collection: Scavenger & Orinoco](#33-garbage-collection-scavenger--orinoco)
  - [3.4 Generators & Async Iterators](#34-generators--async-iterators)
  - [3.5 `Proxy` & `Reflect` Traps](#35-proxy--reflect-traps)
  - [3.6 Keyed Collections & Weak References](#36-keyed-collections--weak-references)
  - [3.7 Module Systems: CommonJS vs ESM](#37-module-systems-commonjs-vs-esm)
  - [3.8 Modern ECMAScript (ES2020–ES2025)](#38-modern-ecmascript-es2020es2025)
  - [3.9 Web Performance & Security](#39-web-performance--security)
- **Part 4: Mermaid Architecture Diagrams**
  - [4.1 Execution Context, Call Stack & Scope Chain](#41-execution-context-call-stack--scope-chain)
  - [4.2 Event Loop, Microtask Queue & Render Pipeline](#42-event-loop-microtask-queue--render-pipeline)
  - [4.3 Prototype Chain & ES6 Class Hierarchy](#43-prototype-chain--es6-class-hierarchy)
- **Part 5: 36 Deep Interview Questions & Answers**
- **Part 6: 20 Tricky Output-Prediction Puzzles**
- **Part 7: Core JS Polyfills & Utility Implementations**
- **Part 8: Common Pitfalls, Anti-Patterns & 2-Minute Cheat Sheet**

---

## Part 1: Fundamentals & Execution Model

### 1.1 Types, Representation & Spec-Level Coercion

JavaScript is **dynamically typed** and **weakly typed**. ECMAScript defines **8 language types**:

| Category | Type | `typeof x` | Notes |
| :--- | :--- | :--- | :--- |
| Primitive | `Undefined` | `'undefined'` | Uninitialized bindings, missing properties, default return. |
| Primitive | `Null` | `'object'` | Intentional absence of value. `typeof null === 'object'` is a 1995 type-tag bug (`000` tag for objects, `NULL` pointer was `0x00`). |
| Primitive | `Boolean` | `'boolean'` | `true` / `false`. |
| Primitive | `Number` | `'number'` | IEEE-754 double-precision 64-bit binary floating point. |
| Primitive | `BigInt` | `'bigint'` | Arbitrary-precision integers (`123n`). Cannot mix with `Number` in arithmetic. |
| Primitive | `String` | `'string'` | Immutable sequence of UTF-16 code units. |
| Primitive | `Symbol` | `'symbol'` | Unique, immutable identity token. Never auto-coerces to string or number. |
| Reference | `Object` | `'object'` (`'function'` for callable) | Mutable collection of properties (`Array`, `Date`, `Map`, `RegExp`, `Function`, etc.). |

#### IEEE-754 Floating-Point Precision
All JavaScript `Number` values follow IEEE-754 binary64:
- **1 sign bit**, **11 exponent bits**, **52 significand (mantissa) bits** (53 bits of effective precision with implicit leading 1).
- Exact safe integer range: `Number.MIN_SAFE_INTEGER` (`-(2^53 - 1)`) to `Number.MAX_SAFE_INTEGER` (`2^53 - 1`, i.e., `9007199254740991`).
- Beyond `2^53 - 1`, consecutive integers cannot all be represented:
  ```js
  2 ** 53 === 2 ** 53 + 1; // true!
  0.1 + 0.2 === 0.3;       // false (0.30000000000000004)
  Math.abs((0.1 + 0.2) - 0.3) < Number.EPSILON; // true
  ```
- Special values: `+0`, `-0` (`+0 === -0` is `true`, `1 / -0 === -Infinity`), `Infinity`, `-Infinity`, and `NaN` (the only value not strictly equal to itself).

#### `BigInt` Details
- Created via literal suffix `10n` or `BigInt('9007199254740993')`.
- **No implicit mixed arithmetic**: `1n + 2` throws `TypeError`. You must explicitly convert (`BigInt(2)` or `Number(1n)`).
- Division truncates toward zero: `5n / 2n === 2n`.
- Loose equality works across types: `1n == 1` is `true`, `1n === 1` is `false`.
- `JSON.stringify(1n)` throws `TypeError` unless a custom replacer or `BigInt.prototype.toJSON` is provided.

#### `Symbol` Details
- `Symbol('desc') !== Symbol('desc')` — every call produces a globally unique token.
- Global symbol registry: `Symbol.for('shared') === Symbol.for('shared')`; reverse lookup via `Symbol.keyFor(sym)`.
- Symbol-keyed properties are skipped by `for...in`, `Object.keys()`, `Object.getOwnPropertyNames()`, and `JSON.stringify()`, but returned by `Object.getOwnPropertySymbols()` and `Reflect.ownKeys()`.
- **Well-known symbols** hook into language protocols:
  - `Symbol.iterator` / `Symbol.asyncIterator`
  - `Symbol.toPrimitive`
  - `Symbol.hasInstance` (customizes `instanceof`)
  - `Symbol.toStringTag` (customizes `Object.prototype.toString.call(x)`)
  - `Symbol.species` (derived constructor for `Array.prototype.map`, etc.)

#### Abstract Operation: `ToPrimitive(input, preferredType)`
Whenever an object participates in coercion (e.g., `+`, `==`, `<`, template literal), the engine runs `ToPrimitive`:
1. If `input` is already a primitive, return it.
2. If `input[Symbol.toPrimitive]` exists and is not `null`/`undefined`, call it with `hint` (`'string'`, `'number'`, or `'default'`). If the result is not primitive, throw `TypeError`.
3. Otherwise fall back to `OrdinaryToPrimitive`:
   - If hint is `'string'`: try `toString()`, then `valueOf()`.
   - If hint is `'number'` or `'default'`: try `valueOf()`, then `toString()`.
   - Note: `Date` overrides `[Symbol.toPrimitive]` so `'default'` behaves like `'string'`.

```js
const obj = {
  [Symbol.toPrimitive](hint) {
    if (hint === 'number') return 42;
    if (hint === 'string') return 'answer';
    return 'default-answer';
  }
};
+obj;       // 42
`${obj}`;   // 'answer'
obj + '';   // 'default-answer' (binary + uses hint 'default')
```

#### `ToBoolean` — The Complete Falsy List
There are **exactly 8 falsy values** in JavaScript (everything else, including `[]`, `{}`, `'0'`, `'false'`, `new Boolean(false)`, is truthy):
1. `false`
2. `0`
3. `-0`
4. `0n`
5. `''` (empty string)
6. `null`
7. `undefined`
8. `NaN`
*(Plus the browser-only legacy exotic object `document.all`, which is treated as falsy via `[[IsHTMLDDA]]`.)*

#### Equality Comparison: `==` vs `===` vs `Object.is`

| Comparison | `==` (Abstract / Loose) | `===` (Strict) | `Object.is` (SameValue) |
| :--- | :---: | :---: | :---: |
| `1` vs `'1'` | `true` | `false` | `false` |
| `null` vs `undefined` | `true` | `false` | `false` |
| `null` vs `0` | `false` | `false` | `false` |
| `NaN` vs `NaN` | `false` | `false` | **`true`** |
| `+0` vs `-0` | `true` | `true` | **`false`** |
| `[]` vs `![]` | **`true`** | `false` | `false` |
| `0n` vs `0` | `true` | `false` | `false` |

How `x == y` (IsLooselyEqual) actually works:
1. If `typeof x === typeof y`, delegate to `===`.
2. `null == undefined` (and vice versa) is `true`. Neither equals anything else.
3. `Number` vs `String` → convert `String` via `ToNumber`.
4. `Boolean` vs anything → convert `Boolean` via `ToNumber` (`true`→`1`, `false`→`0`) and recurse.
5. `Object` vs primitive (`String`/`Number`/`BigInt`/`Symbol`) → convert `Object` via `ToPrimitive(obj, default)` and recurse.
6. `BigInt` vs `Number` → compare mathematical values (`NaN`/`±Infinity` → `false`).

Example trace of `[] == ![]`:
1. `![]` evaluates first. `[]` is truthy, so `![]` is `false`. Now: `[] == false`.
2. Boolean converted to Number: `[] == 0`.
3. Object converted via `ToPrimitive([])` → `valueOf()` returns `[]` (not primitive) → `toString()` returns `''`. Now: `'' == 0`.
4. String converted to Number: `0 == 0` → **`true`**.

---

### 1.2 Execution Contexts, Lexical Environments & Scope Chain

An **Execution Context (EC)** is the abstract spec record that tracks the runtime evaluation state of code. There are three kinds:
1. **Global Execution Context (GEC)** — created once per realm/script before any code executes.
2. **Function Execution Context (FEC)** — created on every function call and pushed onto the Call Stack.
3. **Eval Execution Context** — created inside direct `eval(...)`.

Each Execution Context contains:
- **LexicalEnvironment**: holds bindings for `let`, `const`, `class`, and block-scoped identifiers.
- **VariableEnvironment**: holds bindings for `var` declarations and function declarations (outside strict block scope).
- **ThisBinding**: the value of `this` for that context.
- **Realm**: intrinsic objects (`Object`, `Array`, `Promise`, etc.) and global environment.

#### Anatomy of an Environment Record
Every Lexical Environment has two components:
1. **Environment Record** — the actual storage map of identifier → value bindings:
   - *Declarative Environment Record* (functions, blocks, `catch` clauses)
   - *Object Environment Record* (global `var`/function bindings attached to `globalThis`, and legacy `with`)
   - *Global Environment Record* (composite: declarative record for `let`/`const`/`class` + object record for `var`/`function`)
   - *Module Environment Record* (adds immutable indirect import bindings)
2. **`[[OuterEnv]]`** — a reference to the enclosing Lexical Environment (or `null` for Global). This linked list of `[[OuterEnv]]` pointers **is the Scope Chain**.

#### Two Phases of Execution

```
┌──────────────────────────────────────────────────────────┐
│ Phase 1: Creation (Instantiation) Phase                  │
├──────────────────────────────────────────────────────────┤
│ 1. Create LexicalEnvironment & VariableEnvironment.      │
│ 2. Set `this` binding.                                   │
│ 3. Scan declarations (FunctionDeclarationInstantiation): │
│    - `function foo(){}` → allocated & initialized fully. │
│    - `var x`            → allocated & set to `undefined`.│
│    - `let y` / `const z`→ allocated as <uninitialized>   │
│                           (Temporal Dead Zone!).         │
│    - Parameters bound (defaults evaluated in own env if  │
│      default expressions exist).                         │
├──────────────────────────────────────────────────────────┤
│ Phase 2: Execution Phase                                 │
├──────────────────────────────────────────────────────────┤
│ Code runs line by line:                                  │
│ - Assignments update bindings in Environment Record.     │
│ - `let`/`const` exit TDZ when their declaration line runs│
│ - Nested calls push new FECs onto the Call Stack.        │
└──────────────────────────────────────────────────────────┘
```

#### Static (Lexical) Scoping vs Dynamic Scoping
JavaScript uses **lexical scoping**: a function's `[[OuterEnv]]` is fixed at **function creation time** (where it is written in source code), NOT at call time (where it is invoked). The only dynamic construct in JS is `this` (for non-arrow functions).

---

### 1.3 Hoisting & Temporal Dead Zone (TDZ)

"Hoisting" is the colloquial description of Phase 1 (Declaration Instantiation): all declarations are registered in their enclosing Environment Record before line-by-line execution begins.

| Construct | Scope | Creation Phase State | Access Before Declaration |
| :--- | :--- | :--- | :--- |
| `function fn() {}` | Function / Global (or Block in strict mode) | Initialized with full function body | Works (callable before line) |
| `var x = 1` | Function / Global | Initialized to `undefined` | Evaluates to `undefined` |
| `let x = 1` | Block | `<uninitialized>` (TDZ) | Throws `ReferenceError` |
| `const x = 1` | Block | `<uninitialized>` (TDZ) | Throws `ReferenceError` |
| `class C {}` | Block | `<uninitialized>` (TDZ) | Throws `ReferenceError` |
| `var fn = () => {}` | Function / Global | `fn` is `undefined` | Throws `TypeError: fn is not a function` |
| `let fn = () => {}` | Block | `fn` is `<uninitialized>` | Throws `ReferenceError` |

#### Subtle TDZ Facts
1. **TDZ is temporal, not spatial**:
   ```js
   function test() {
     const read = () => x; // written BEFORE `let x`, but called AFTER
     let x = 10;
     return read();        // 10 — works!
   }
   ```
2. **TDZ shadows outer bindings**:
   ```js
   let x = 1;
   {
     console.log(x); // ReferenceError! Inner `let x` shadows outer `x` and is in TDZ.
     let x = 2;
   }
   ```
3. **`typeof` is NOT safe inside TDZ**:
   - `typeof undeclaredVar` → `'undefined'` (no error).
   - `typeof x` where `let x` is later in the same block → **`ReferenceError`**.
4. **Default parameter TDZ** (left-to-right evaluation):
   ```js
   function f(a = b, b = 2) {}
   f(); // ReferenceError: Cannot access 'b' before initialization
   ```
5. **Re-declaration & Precedence**:
   - Function declarations override earlier `var` declarations of the same name during creation, *until* an assignment `var foo = 1` executes at runtime.
   - `var` allows re-declaration in the same scope; `let`/`const` throw `SyntaxError` at parse time.

---

### 1.4 Closures, `[[Environment]]` & Memory Retention

A **closure** is the combination of a function object and the lexical environment within which that function was declared.

#### Exact Spec Mechanism
When a function is created inside an execution context, the engine stores a hidden internal slot on the function object:
```
fn.[[Environment]] = currentLexicalEnvironment
```
When `fn` is later invoked — even after the outer function has returned and its execution context has been popped off the Call Stack — the engine creates a new FEC for `fn` and sets:
```
fnFEC.LexicalEnvironment.[[OuterEnv]] = fn.[[Environment]]
```
Because `fn.[[Environment]]` is still reachable from `fn`, the Garbage Collector **cannot reclaim** that Environment Record.

#### Classic Use Cases
1. **Private state / data encapsulation** (Module Pattern).
2. **Function factories, partial application, and currying**.
3. **Memoization caches, debounce/throttle timers, once() wrappers**.
4. **Event handlers and async callbacks retaining contextual state**.

#### The Classic Loop Trap (`var` vs `let`)
```js
// Trap with `var`: ONE function-scoped binding `i` shared by all 3 closures
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// Output: 3, 3, 3

// Fix 1: `let` creates a fresh LexicalEnvironment per loop iteration
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// Output: 0, 1, 2

// Fix 2 (pre-ES6): IIFE captures current value in a parameter binding
for (var i = 0; i < 3; i++) {
  ((j) => setTimeout(() => console.log(j), 0))(i);
}
// Output: 0, 1, 2
```

#### Staff-Level Closure Memory Leak (V8 Shared `Context` Object)
In V8, **all inner closures created inside the same outer function share a single heap-allocated `Context` object** containing every variable referenced by *any* of those closures.

```js
function leakyFactory() {
  const hugeArray = new Array(1_000_000).fill('x'); // ~8 MB

  const unusedClosure = function () {
    if (hugeArray) return true; // causes `hugeArray` to be placed in shared Context!
  };

  return function smallLongLivedClosure() {
    return 'hello'; // does NOT reference `hugeArray`, yet retains the shared Context!
  };
}

const keep = leakyFactory();
// Even though `unusedClosure` is unreachable, `smallLongLivedClosure` holds the
// shared V8 Context, keeping `hugeArray` alive for the lifetime of `keep`!
```
**Mitigation**: Null out large locals (`hugeArray = null;`) once done, or move independent closures into separate helper functions so they do not share a V8 `Context`.

---

## Part 2: Objects, Prototypes, `this` & Async Internals

### 2.1 `this` Binding Rules & Precedence

For **regular functions**, `this` is determined at **call time** (the *call-site*), not at declaration time. For **arrow functions**, `this` is captured **lexically** from the enclosing scope (`fn.[[ThisMode]] === lexical`) and has no own `this` binding.

#### The 5 Binding Rules (Highest to Lowest Precedence)

| Priority | Rule | Example | Value of `this` |
| :---: | :--- | :--- | :--- |
| **1 (Highest)** | **Arrow function (lexical)** | `const f = () => this` | Enclosing lexical `this` (cannot be overridden by `call`/`apply`/`bind`/`new` — `new` throws `TypeError`). |
| **2** | **`new` binding** | `new Foo()` | The newly constructed object (unless `Foo` explicitly returns a non-null object). |
| **3** | **Explicit binding** | `foo.call(obj)` / `apply` / `bind` | `obj` (in sloppy mode, `null`/`undefined` becomes `globalThis`; in strict mode, stays `null`/`undefined`). |
| **4** | **Implicit binding** | `obj.foo()` | `obj` (the immediate object left of the dot at the call-site). |
| **5 (Lowest)** | **Default binding** | `foo()` | `undefined` in strict mode (and ES modules/classes); `globalThis` in sloppy mode. |

#### Subtle `this` Edge Cases
1. **Hard binding (`bind`) vs `new`**: `new` **overrides** `bind`!
   ```js
   function Person(name) { this.name = name; }
   const Bound = Person.bind({ name: 'ignored' });
   const p = new Bound('Alice');
   console.log(p.name); // 'Alice'
   ```
2. **Repeated `bind` cannot rebind `this`**:
   ```js
   const f = function() { return this.x; };
   const f1 = f.bind({ x: 1 });
   const f2 = f1.bind({ x: 2 });
   f2(); // 1 (first bind wins forever!)
   ```
3. **Indirect reference (Lost `this`)**:
   ```js
   const user = { name: 'Ada', greet() { return this.name; } };
   const fn = user.greet;
   fn();               // undefined (strict) / '' (sloppy)
   (0, user.greet)();  // default binding — comma operator evaluates to raw function reference!
   ```
4. **Callbacks** (`setTimeout(user.greet, 0)`, `arr.map(user.greet)`): pass the function reference without its receiver, causing default binding. Fix with arrow wrapper `() => user.greet()` or `user.greet.bind(user)`.
5. **DOM event listeners**: regular function handler receives `event.currentTarget` as `this`; arrow handler inherits lexical `this`.
6. **Class methods**: ES6 class bodies always run in strict mode.

---

### 2.2 Prototypal Inheritance, `new` & ES6 Classes

Every JavaScript object has an internal slot **`[[Prototype]]`** pointing either to another object or to `null`. This linked list is the **prototype chain**.

#### `[[Prototype]]` vs `.prototype`
- **`obj.[[Prototype]]`** (read via `Object.getPrototypeOf(obj)`, legacy getter/setter `__proto__`): the **actual prototype object** from which `obj` inherits properties during lookup.
- **`Fn.prototype`**: a regular property that exists *only on constructor functions* (not arrow functions, not methods). It is the object that will be assigned as `instance.[[Prototype]]` when `new Fn()` is called.
- **`Fn.prototype.constructor`**: points back to `Fn` by default.

```js
function Animal(name) { this.name = name; }
const dog = new Animal('Rex');

Object.getPrototypeOf(dog) === Animal.prototype;            // true
Object.getPrototypeOf(Animal.prototype) === Object.prototype; // true
Object.getPrototypeOf(Object.prototype) === null;             // true
Object.getPrototypeOf(Animal) === Function.prototype;         // true
```

#### What `new Foo(...args)` Does (Spec: `[[Construct]]`)
1. Create a brand-new empty object `obj = {}`.
2. Link its internal prototype: `Object.setPrototypeOf(obj, Foo.prototype)` (or `Object.prototype` if `Foo.prototype` is not an object).
3. Invoke `Foo` with `this = obj` and `args` (`const result = Foo.apply(obj, args)`).
4. If `result` is an object or function (non-null), return `result`; otherwise return `obj`.

#### `Object.create(proto, propertyDescriptors)`
Creates a new object whose `[[Prototype]]` is set directly to `proto`:
- `Object.create(null)` produces a **dictionary object** with NO prototype chain (no `toString`, `hasOwnProperty`, or `__proto__` collisions — ideal for untrusted key maps).
- Classic pre-ES6 inheritance wiring:
  ```js
  function Dog(name, breed) {
    Animal.call(this, name); // 1. Copy own properties
    this.breed = breed;
  }
  Dog.prototype = Object.create(Animal.prototype); // 2. Link prototype chain
  Dog.prototype.constructor = Dog;                 // 3. Restore constructor pointer
  ```

#### How ES6 `class` Desugars (and Key Differences vs Functions)
`class` is mostly syntactic sugar over constructor functions + prototype chaining, with **critical spec differences**:
1. Classes are **NOT hoisted** to usable state (they are in the TDZ).
2. Class bodies execute in **strict mode** automatically.
3. Calling a class without `new` throws `TypeError: Class constructor cannot be invoked without 'new'`.
4. Class methods are **non-enumerable** by default (`enumerable: false`) and have no `.prototype` (so they cannot be called with `new`).
5. **Dual prototype chain for `extends`**:
   - Instance side: `Object.getPrototypeOf(Dog.prototype) === Animal.prototype`
   - Static side: `Object.getPrototypeOf(Dog) === Animal` (inherits static methods!)
6. **Derived constructor `this` rule**: in a subclass `constructor`, you **cannot** access `this` before calling `super()`, because the base constructor allocates `this`.
7. **`super` & `[[HomeObject]]`**: methods defined with concise syntax (`foo() {}`) carry a hidden `[[HomeObject]]` slot pointing to their defining prototype, enabling `super.method()` to resolve correctly even on multi-level inheritance chains. Because `[[HomeObject]]` is statically bound, copying a method using `super` onto another object does *not* retarget `super`.
8. **Private fields (`#field`)**: true hard privacy enforced by the engine via a hidden internal *PrivateElements* slot (not string keys, not `Symbol`). Attempting `obj.#x` outside the class body is a **syntax error**. Subclasses do not inherit access to a parent's `#field`. Brand check: `#field in obj` safely tests whether `obj` is an instance of the class without throwing.

---

### 2.3 Property Descriptors & Object Integrity

Every own property on an object is described by a **Property Descriptor** — either a **Data Descriptor** or an **Accessor Descriptor** (mutually exclusive for `value`/`writable` vs `get`/`set`):

| Attribute | Data | Accessor | Default via literal `{ a: 1 }` | Default via `Object.defineProperty` |
| :--- | :---: | :---: | :---: | :---: |
| `value` | ✓ | — | `1` | `undefined` |
| `writable` | ✓ | — | `true` | `false` |
| `get` / `set` | — | ✓ | — | `undefined` |
| `enumerable` | ✓ | ✓ | `true` | `false` |
| `configurable` | ✓ | ✓ | `true` | `false` |

- **`writable: false`**: assignment fails silently in sloppy mode, throws `TypeError` in strict mode.
- **`enumerable: false`**: hides property from `for...in`, `Object.keys()`, object spread `{ ...obj }`, and `JSON.stringify()`. Still visible to `Object.getOwnPropertyNames()` and `Reflect.ownKeys()`.
- **`configurable: false`**: prevents `delete obj.prop`, prevents switching between data and accessor descriptor, and prevents changing `enumerable`/`configurable`. (One exception: a writable non-configurable data property *can* still be changed from `writable: true` to `writable: false`, never the reverse.)

#### Object Integrity Levels (All Are **Shallow**!)

| Method | Add new props? | Delete props? | Reconfigure? | Modify existing values? | Check |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `Object.preventExtensions(o)` | **No** | Yes | Yes | Yes | `Object.isExtensible(o)` |
| `Object.seal(o)` | **No** | **No** | **No** | Yes | `Object.isSealed(o)` |
| `Object.freeze(o)` | **No** | **No** | **No** | **No** | `Object.isFrozen(o)` |

> **Interview Trap**: Assignment `child.x = 2` when `x` exists on `child.[[Prototype]]`:
> - If prototype's `x` is writable data → **shadows** by creating an own property on `child`.
> - If prototype's `x` is `writable: false` → **fails** (throws in strict mode), does NOT shadow!
> - If prototype's `x` is a setter → **invokes** the prototype setter with `this = child`.
> - Use `Object.defineProperty(child, 'x', { value: 2 })` if you explicitly want to bypass prototype setter/readonly checks.

---

### 2.4 The Event Loop: Browser vs Node.js

JavaScript executes on a **single main thread** with a single **Call Stack** and a **Heap**. Concurrency is provided by the host environment (Browser Web APIs or Node.js `libuv` thread pool + OS async I/O).

#### Browser Event Loop Rules (HTML Living Standard)
1. Execute one **Macrotask** (Task) from a Task Queue (e.g., initial `<script>`, `setTimeout`, `setInterval`, `MessageChannel`, DOM events, I/O callbacks).
2. **Drain the ENTIRE Microtask Queue** until it is completely empty — including any *new* microtasks enqueued while draining!
   - Microtask sources: `Promise.then/catch/finally` reactions, `queueMicrotask()`, `MutationObserver`, `await` continuations.
   - **Starvation risk**: an infinite microtask recursion (`function loop() { Promise.resolve().then(loop); }`) freezes rendering and input forever because the loop never exits step 2.
3. **Rendering opportunity** (typically every ~16.6ms at 60Hz, when the browser decides to paint):
   - Run `requestAnimationFrame` callbacks.
   - Recalculate styles → Layout (reflow) → Paint → Composite.
4. Run `requestIdleCallback` callbacks if time remains in the frame.
5. Pick the next Macrotask and repeat.

#### Note on `setTimeout(fn, 0)` Clamping
- Browsers clamp nested `setTimeout` calls (nesting depth > 5) to a minimum delay of **4ms** per the HTML spec.
- Background/inactive tabs may be throttled to **1,000ms** or more.

#### Node.js Event Loop (`libuv` Phases)
Node.js processes callbacks in 6 distinct phases per tick:

1. **`timers`**: executes `setTimeout()` and `setInterval()` callbacks whose threshold has elapsed.
2. **`pending callbacks`**: I/O callbacks deferred to the next loop iteration (e.g., some TCP errors).
3. **`idle, prepare`**: internal libuv housekeeping.
4. **`poll`**: retrieves new I/O events and executes I/O callbacks (blocking here if no timers are due and no `setImmediate` is queued).
5. **`check`**: executes **`setImmediate()`** callbacks.
6. **`close callbacks`**: executes close handlers like `socket.on('close', ...)`.

**Microtask priority in Node.js** (runs *between every phase* and immediately after each callback in Node 11+):
1. **`process.nextTick` queue** — always drained **FIRST** (highest priority, can starve I/O!).
2. **Promise microtask queue** (`Promise.then`, `queueMicrotask`) — drained **SECOND**.

> **Classic Node.js Trap**: `setTimeout(fn, 0)` vs `setImmediate(fn)`
> - At the **top level** (main module): order is **non-deterministic** (depends on process startup timing vs the 1ms timer minimum clamp).
> - Inside an **I/O callback** (e.g., `fs.readFile`): **`setImmediate` ALWAYS fires before `setTimeout(fn, 0)`**, because after the `poll` phase finishes, the loop immediately enters the `check` phase (`setImmediate`) before looping back around to `timers`!

---

### 2.5 Promises/A+ State Machine & `async`/`await` Desugaring

A `Promise` represents the eventual completion (or failure) of an asynchronous operation.

#### State Machine (Strictly One-Way, Immutable Once Settled)
- **`pending`** → initial state.
- **`fulfilled`** → settled with a `[[PromiseResult]]` value.
- **`rejected`** → settled with a `[[PromiseResult]]` reason.

Once transitioned from `pending` to `fulfilled` or `rejected`, a promise is **settled** forever; subsequent calls to `resolve()` or `reject()` are silently ignored.

#### Key Mechanics
1. **Executor runs synchronously**: `new Promise((resolve, reject) => { /* runs RIGHT NOW! */ })`.
2. **`.then(onFulfilled, onRejected)` runs asynchronously** as a microtask — *even if the promise is already resolved*.
3. **Always returns a new Promise**:
   - Returning a plain value resolves the chained promise with that value.
   - Throwing an error rejects the chained promise with that error.
   - Returning a **Promise or Thenable** (any object/function with a callable `.then` property) triggers **Promise assimilation** (unwrapping until a non-thenable value or rejection is reached).
4. **Value pass-through**: if `onFulfilled` is not a function (e.g. `.then(null)` or `.then(123)`), the value passes straight through to the next `.then()`. Similarly, missing `onRejected` forwards rejections down the chain to the next `.catch()`.
5. **`resolve(x)` ≠ `fulfill(x)`**: if you call `resolve(rejectedPromise)`, the outer promise adopts the **rejected** state of `rejectedPromise`!

#### Promise Combinators Comparison

| Combinator | Resolves when | Rejects when | Result shape |
| :--- | :--- | :--- | :--- |
| `Promise.all(iter)` | **All** fulfill (or empty input) | **First** rejects (fail-fast) | Array of values in input order |
| `Promise.allSettled(iter)` | **All** settle (never rejects) | Never | Array of `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }` |
| `Promise.race(iter)` | **First** settles (fulfill or reject) | **First** settles as rejection | Single value/reason (empty input stays pending forever) |
| `Promise.any(iter)` | **First** fulfills | **All** reject (or empty input) | Single value, or `AggregateError` with `.errors` |

#### `async`/`await` Generator Desugaring
- An `async` function **always returns a `Promise`**.
- `await expr` suspends the `async` function, wraps `expr` in `Promise.resolve(expr)` (if not already a native Promise), and registers the remainder of the function as a `.then()` **microtask continuation**.
- Crucially: code **before** the first `await` executes **synchronously**; code **after** `await` executes in a **microtask** (just like inside `.then()`).

Conceptual desugaring:
```js
async function fetchUser(id) {
  const res = await fetch(`/users/${id}`);
  return await res.json();
}

// Conceptually equivalent to:
function fetchUser(id) {
  return spawn(function* () {
    const res = yield fetch(`/users/${id}`);
    return yield res.json();
  });
}

function spawn(genFn) {
  return new Promise((resolve, reject) => {
    const gen = genFn();
    function step(nextFn, arg) {
      let result;
      try { result = nextFn.call(gen, arg); }
      catch (err) { return reject(err); }
      if (result.done) return resolve(result.value);
      Promise.resolve(result.value).then(
        val => step(gen.next, val),
        err => step(gen.throw, err)
      );
    }
    step(gen.next);
  });
}
```

#### Common `async`/`await` Subtle Traps
1. **`return promise` vs `return await promise`**:
   - Inside `try { return promise; } catch (e) {}`: the `catch` block **WILL NOT catch** a rejection because the function already returned the rejected promise!
   - Inside `try { return await promise; } catch (e) {}`: the `catch` block **WILL catch** the rejection.
   - Outside `try/catch`, `return await` adds one extra microtask tick (in modern V8 with `await` optimizations, mostly negligible, though worth knowing).
2. **Unhandled rejections**:
   - In Node.js (v15+), an unhandled promise rejection **terminates the process** with exit code 1 by default unless handled via `process.on('unhandledRejection', ...)` or a `.catch()` handler.
   - In browsers, it fires the `unhandledrejection` event on `window` (and `rejectionhandled` if a `.catch()` is attached later on a subsequent tick).

---

## Part 3: Advanced ECMAScript & Engine Internals

### 3.1 V8 Pipeline: Ignition, Sparkplug, Maglev & TurboFan

Modern V8 uses a **multi-tier execution pipeline** to balance instant startup time with peak steady-state throughput:

```
Source Code → Parser/Scanner → AST
                                ↓
                           [Ignition]  (Register-based Bytecode Interpreter — fast startup, low memory)
                                ↓  (frequently executed / warm)
                           [Sparkplug] (Non-optimizing Baseline Compiler — fast 1:1 bytecode→machine code)
                                ↓  (hot functions + IC type feedback)
                           [Maglev]    (Mid-tier SSA Optimizing JIT — 10x faster compile than TurboFan)
                                ↓  (very hot functions)
                           [TurboFan]  (Peak Optimizing JIT — speculative inlining, escape analysis, BCE)
                                ↓  (type assumption violated!)
                          Deoptimization → falls back to Ignition bytecode
```

- **Ignition** collects type feedback inside **Feedback Vectors** via Inline Caches (ICs).
- **OSR (On-Stack Replacement)**: jumps directly from interpreted bytecode inside a long-running loop into optimized machine code without waiting for the function to return.
- **Deoptimization ("deopt")**: when a speculative assumption breaks (e.g., passing a string to a function previously called only with small integers / Smi), V8 discards the optimized frame and reconstructs the exact Ignition interpreter stack frame.

---

### 3.2 Hidden Classes (Shapes/Maps) & Inline Caches

Because JS objects are dynamic dictionaries, naive hash-table lookups on every `obj.x` would be orders of magnitude slower than C/Java struct field offsets. V8 solves this with **Hidden Classes** (called **Maps** in V8, **Shapes** in SpiderMonkey, **Structures** in JSC).

- Objects created with the **same property names added in the same order** share the same Hidden Class transition chain, so `obj.x` compiles down to a **single fixed byte-offset memory load**.
- **Inline Caches (ICs)** cache the `(Hidden Class → offset)` mapping directly at the property access call-site:
  - **Monomorphic** (1 shape seen): **fastest** — single pointer check + direct offset load.
  - **Polymorphic** (2–4 shapes seen): fast small linear table check.
  - **Megamorphic** (5+ shapes seen): slow fallback hash lookup in a global stub cache.
- **Dictionary mode ("slow properties")**: triggered by `delete obj.prop`, adding hundreds of dynamic keys, or non-standard property churn. Destroys fast Hidden Class layout.
- **Performance rules for hot paths**:
  1. Always initialize all object properties in the constructor in the **exact same order**.
  2. Set optional/missing properties to `null`/`undefined` upfront rather than adding them conditionally later.
  3. Prefer `obj.prop = undefined` (or `Map`) over `delete obj.prop` in hot loops.
  4. Avoid mixing integers, floats, and objects in the same array (`PACKED_SMI_ELEMENTS` → `PACKED_DOUBLE_ELEMENTS` → `PACKED_ELEMENTS` → `HOLEY_*_ELEMENTS` transitions are **one-way** and never revert!).

---

### 3.3 Garbage Collection: Scavenger & Orinoco

V8 uses a **generational tracing garbage collector** based on the **Generational Hypothesis** (*most objects die young*):

1. **Young Generation (New Space, ~1–16 MB)**:
   - Managed by the **Scavenger** (Cheney's semi-space copying collector): divided into `From-Space` and `To-Space`.
   - Live objects are copied contiguously to `To-Space`, dead objects are simply abandoned, then the spaces swap. Extremely fast (`O(live)` not `O(allocated)`).
   - Objects surviving two scavenges are **promoted** to Old Generation.
2. **Old Generation (Old Space)** — **Orinoco**:
   - **Tri-color Marking** (`white` = unvisited, `gray` = discovered/children pending, `black` = visited + all children scanned).
   - **Incremental & Concurrent Marking**: helper threads mark in parallel with JS execution to minimize main-thread stop-the-world pauses.
   - **Write Barriers**: intercept pointer writes during concurrent marking so newly linked white objects from black objects aren't accidentally swept.
   - **Sweep & Compact**: frees dead memory and compacts fragmented pages to eliminate holes.
3. **Top 5 Real-World Memory Leaks**:
   - Accidental globals (`foo = 'bar'` without declaration in sloppy mode).
   - Forgotten `setInterval` / `setTimeout` callbacks.
   - Unremoved DOM event listeners or **detached DOM nodes** still referenced in JS arrays/caches.
   - Unbounded caches / `Map`s without eviction (LRU) or `WeakMap`.
   - Shared V8 `Context` closures retaining large unused local variables.

---

### 3.4 Generators & Async Iterators

#### Iterable & Iterator Protocols
- **Iterable**: an object implementing `[Symbol.iterator]()` returning an **Iterator**.
- **Iterator**: an object implementing `next()` returning `{ value, done }`.
- Consumers: `for...of`, spread `[...x]`, destructuring `const [a, b] = x`, `Array.from(x)`, `new Set(x)`.

#### Generators (`function*`)
A generator function returns a **Generator object** that conforms to *both* the Iterable and Iterator protocols, pausing execution at each `yield`:
```js
function* counter(start = 0) {
  let n = start;
  while (true) {
    const reset = yield n++; // receives argument passed to NEXT .next(arg)!
    if (reset) n = 0;
  }
}
const g = counter(10);
g.next();     // { value: 10, done: false }
g.next();     // { value: 11, done: false }
g.next(true); // { value: 0, done: false }
g.return(99); // { value: 99, done: true } (runs `finally` blocks!)
```
- `yield* subIterable` delegates iteration to another generator/iterable.
- `g.throw(err)` injects an exception right at the paused `yield` point.

#### Async Iterators (`Symbol.asyncIterator`)
- `next()` returns a **`Promise<{ value, done }>`**.
- Consumed via **`for await (const chunk of asyncStream)`** inside an `async` function (or top-level `await` in ESM).
- Ideal for paginated APIs, Node.js Readable streams, Web Streams, and SSE/chunked AI responses.

---

### 3.5 `Proxy` & `Reflect` Traps

A `Proxy(target, handler)` wraps an object and intercepts fundamental internal operations (`[[Get]]`, `[[Set]]`, `[[HasProperty]]`, `[[Delete]]`, `[[Construct]]`, `[[Apply]]`, `[[OwnPropertyKeys]]`, etc.).

```js
const reactive = (target, onChange) => new Proxy(target, {
  get(t, prop, receiver) {
    return Reflect.get(t, prop, receiver); // forwards `receiver` for getters!
  },
  set(t, prop, value, receiver) {
    const ok = Reflect.set(t, prop, value, receiver);
    if (ok) onChange(prop, value);
    return ok;
  }
});
```

- **Why always pair `Proxy` with `Reflect`?**
  1. `Reflect` methods have a **1:1 signature match** with every Proxy trap.
  2. Forwarding **`receiver`** preserves correct `this` binding when a getter/setter is inherited from a prototype and accessed through a Proxy.
  3. `Reflect.set()` returns a boolean success flag (required by Proxy `set` trap in strict mode) instead of throwing.
- **Proxy Invariants**: Traps cannot lie about non-configurable/non-writable properties or non-extensible targets (doing so throws `TypeError`).
- **`Proxy.revocable(target, handler)`**: returns `{ proxy, revoke }` so access can be permanently severed later (useful for sandboxed plugins/permissions).
- **Caveat**: `Proxy` does NOT transparently intercept private `#fields` because private slots check the internal brand of `this` (the proxy, not the target) unless methods are explicitly bound to `target`.

---

### 3.6 Keyed Collections & Weak References

| Collection | Key Types | Ordered? | Size / Iterable? | Weak GC Semantics? |
| :--- | :--- | :---: | :---: | :---: |
| Plain `Object` | `String`, `Symbol` | Mostly (int keys first) | `Object.keys()` | No |
| `Map` | **Any value** (incl. objects, `NaN`) | Insertion order | `.size`, iterable | No |
| `Set` | Any unique value (`SameValueZero`) | Insertion order | `.size`, iterable | No |
| `WeakMap` | **Objects & non-registered Symbols** | — | **No** | **Yes** — key GC'd automatically |
| `WeakSet` | **Objects & non-registered Symbols** | — | **No** | **Yes** — value GC'd automatically |

- **`WeakRef(obj)`**: holds a weak reference without preventing GC. `ref.deref()` returns `obj` if still alive or `undefined` if collected.
- **`FinalizationRegistry(callback)`**: runs a cleanup callback *eventually* after a registered object is GC'd (never rely on timing for critical resource release — use `try/finally` or `using`).
- **Use cases for `WeakMap`**: attaching private metadata/caches to DOM nodes or third-party objects without mutating them or leaking memory.

---

### 3.7 Module Systems: CommonJS vs ESM

| Feature | CommonJS (`require` / `module.exports`) | ES Modules (`import` / `export`) |
| :--- | :--- | :--- |
| Loading | **Synchronous**, dynamic (anywhere, inside `if`) | **Asynchronous**, static top-level (plus dynamic `import()`) |
| Exports | **Value copy** (primitives copied at require time) | **Live read-only bindings** (reflect importer updates!) |
| Analysis / Tree-shaking | Hard (runtime expressions) | Easy (static graph analyzed before execution) |
| Top-level `this` | `module.exports` (`{}`) | `undefined` |
| Top-level `await` | Not supported | **Supported** |
| Strict mode | Opt-in (`'use strict'`) | **Always strict** |
| Circular dependencies | Returns partially populated `exports` object | Live bindings work for hoisted functions; TDZ for `let`/`const` |
| File resolution | Optional `.js` / `index.js` | Explicit extensions required in Node ESM |

- **Dynamic `import('./mod.js')`**: returns a `Promise<ModuleNamespace>` — enables code splitting, lazy loading, and conditional loading in both CJS and ESM.
- **Dual-Package Hazard**: in Node.js, importing the same package via both `require()` (CJS) and `import` (ESM) can load two separate module instances with duplicated singletons (e.g., two React contexts or DB pools). Mitigate with conditional `exports` and a thin wrapper.

---

### 3.8 Modern ECMAScript (ES2020–ES2025)

- **ES2020**: Optional chaining (`a?.b?.()`), Nullish coalescing (`a ?? b` — only `null`/`undefined`, unlike `||`), `BigInt`, `Promise.allSettled`, `globalThis`, `import.meta`, dynamic `import()`.
- **ES2021**: Logical assignment (`??=`, `||=`, `&&=`), `Promise.any`, `String.prototype.replaceAll`, numeric separators (`1_000_000`), `WeakRef` / `FinalizationRegistry`.
- **ES2022**: Class private `#fields` & static blocks, top-level `await`, `.at(-1)` on Arrays/Strings/TypedArrays, `Object.hasOwn(obj, key)` (safer than `obj.hasOwnProperty`), `Error` `{ cause }` chaining.
- **ES2023**: Non-mutating array copy methods: **`toSorted()`**, **`toReversed()`**, **`toSpliced()`**, **`with(index, val)`**, `findLast()` / `findLastIndex()`.
- **ES2024**: **`Object.groupBy()`** & **`Map.groupBy()`**, **`Promise.withResolvers()`** (returns `{ promise, resolve, reject }`), `ArrayBuffer` resizable/transfer, `/v` regex flag (set notation & Unicode properties), `Atomics.waitAsync`.
- **ES2025 / Stage 3–4 highlights**:
  - **New `Set` methods**: `union()`, `intersection()`, `difference()`, `symmetricDifference()`, `isSubsetOf()`, `isSupersetOf()`, `isDisjointFrom()`.
  - **Iterator Helpers**: lazy `.map()`, `.filter()`, `.take()`, `.drop()`, `.toArray()` directly on iterators/generators.
  - **`RegExp.escape()`**: safely escapes arbitrary strings for regex construction.
  - **Explicit Resource Management (`using` / `await using`)**: deterministic cleanup via `[Symbol.dispose]()` / `[Symbol.asyncDispose]()` when a block exits (like Python `with` / C# `using`).
  - **`Temporal` API** (modern replacement for `Date`): immutable, nanosecond precision, explicit timezones (`Temporal.ZonedDateTime`, `Temporal.PlainDate`, `Temporal.Instant`), eliminating `Date`'s mutability and 0-indexed month bugs.

---

### 3.9 Web Performance & Security

- **XSS (Cross-Site Scripting)**: never pass untrusted input to `innerHTML`, `outerHTML`, `document.write`, `eval()`, `new Function()`, or string-based `setTimeout`. Use `textContent`, strict escaping, **Content Security Policy (CSP)**, and **Trusted Types**.
- **Prototype Pollution**: unsafe deep merges (`target[key] = source[key]`) with user JSON containing `"__proto__"`, `"constructor"`, or `"prototype"` can mutate `Object.prototype` across the entire app/server (leading to auth bypass or RCE in Node).
  - **Fix**: block forbidden keys (`['__proto__', 'constructor', 'prototype']`), use `Object.create(null)` or `Map`, and validate schemas (Zod/AJV).
- **ReDoS (Regular Expression Denial of Service)**: catastrophic backtracking in nested quantifiers like `(a+)+$` on non-matching input (`'a'.repeat(30) + '!'`) locks the single JS event loop thread.
  - **Fix**: avoid nested quantifiers, use linear-time regex engines (RE2) for untrusted patterns, enforce strict input length limits.
- **Main-thread performance**: batch DOM reads/writes (avoid layout thrashing), debounce/throttle high-frequency events, break long tasks (>50ms) with `scheduler.yield()` / `MessageChannel`, offload heavy CPU work to **Web Workers** / Node **`worker_threads`**.

---

## Part 4: Mermaid Architecture Diagrams

### 4.1 Execution Context, Call Stack & Scope Chain

```mermaid
flowchart TB
    subgraph CallStack["Call Stack (LIFO)"]
        FEC2["FEC: inner()<br/>LexEnv: { c: 3 }"]
        FEC1["FEC: outer()<br/>LexEnv: { b: 2 }"]
        GEC["GEC: Global<br/>LexEnv: { let a: 1 } | VarEnv: { var g: 10 }"]
    end

    subgraph ScopeChain["Scope Chain ([[OuterEnv]] links)"]
        E2["inner Env Record<br/>{ c: 3 }"] --> E1["outer Env Record<br/>{ b: 2 }"]
        E1 --> E0["Global Env Record<br/>{ a: 1, g: 10 }"]
        E0 --> NULL["null"]
    end

    FEC2 -.-> E2
    FEC1 -.-> E1
    GEC -.-> E0
```

### 4.2 Event Loop, Microtask Queue & Render Pipeline

```mermaid
flowchart LR
    CS["Call Stack<br/>(Sync JS Execution)"] --> Empty{"Stack Empty?"}
    Empty -->|Yes| Micro["Drain ALL Microtasks<br/>(Promise.then, queueMicrotask,<br/>MutationObserver, await)"]
    Micro --> MoreMicro{"New Microtask<br/>Queued?"}
    MoreMicro -->|Yes| Micro
    MoreMicro -->|No| Render{"Render Frame Due?<br/>(~16.6ms @ 60Hz)"}
    Render -->|Yes| RAF["rAF → Style → Layout<br/>→ Paint → Composite"]
    Render -->|No| Macro["Pop 1 Macrotask<br/>(setTimeout, I/O, Events,<br/>MessageChannel)"]
    RAF --> Macro
    Macro --> CS
```

### 4.3 Prototype Chain & ES6 Class Hierarchy

```mermaid
flowchart TB
    dog["dog instance<br/>{ name: 'Rex', breed: 'Lab' }"] -->|[[Prototype]]| DogP["Dog.prototype<br/>{ bark(), constructor: Dog }"]
    DogP -->|[[Prototype]]| AnimalP["Animal.prototype<br/>{ speak(), constructor: Animal }"]
    AnimalP -->|[[Prototype]]| ObjP["Object.prototype<br/>{ toString(), hasOwnProperty() }"]
    ObjP -->|[[Prototype]]| NullNode["null"]

    DogC["class Dog"] -->|[[Prototype]] (static)| AnimalC["class Animal"]
    AnimalC -->|[[Prototype]]| FnP["Function.prototype"]
    FnP -->|[[Prototype]]| ObjP

    DogC -.->|.prototype| DogP
    AnimalC -.->|.prototype| AnimalP
```

---

## Part 5: 36 Deep Interview Questions & Answers

### Basic (Q1–Q9)

**Q1. What is the difference between `null` and `undefined`?**
`undefined` means a binding exists or a property is missing and has not been assigned a value yet (default return of functions, missing args, uninitialized `var`). `null` is an intentional, explicit assignment representing "no value / empty object reference". `typeof undefined === 'undefined'`, while `typeof null === 'object'` (historical 1995 type-tag bug). `null == undefined` is `true`, `null === undefined` is `false`.

**Q2. Explain `var` vs `let` vs `const`.**
- `var`: function-scoped, hoisted and initialized to `undefined`, allows re-declaration, creates a property on `globalThis` at top level in browsers.
- `let`: block-scoped, hoisted into TDZ (`ReferenceError` before declaration), disallows re-declaration in same scope, reassignable.
- `const`: identical to `let` except the **binding** cannot be reassigned (the referenced object/array itself remains mutable unless frozen).

**Q3. What is the difference between `==`, `===`, and `Object.is()`?**
`==` performs abstract type coercion (`ToPrimitive`/`ToNumber`). `===` checks type and value without coercion, *except* `NaN === NaN` is `false` and `+0 === -0` is `true`. `Object.is()` implements `SameValue`: treats `NaN` as equal to `NaN` and distinguishes `+0` from `-0`.

**Q4. Explain pass-by-value vs pass-by-reference in JavaScript.**
JavaScript is strictly **pass-by-value** (often called *call-by-sharing* for objects). For primitives, the actual value is copied. For objects, the *reference pointer value* is copied into the parameter — mutating a property (`obj.a = 2`) affects the caller's object, but reassigning the parameter (`obj = {}`) does not affect the caller's binding.

**Q5. What is a closure and why is it useful?**
A closure is a function bundled with its lexical environment (`[[Environment]]`), allowing it to retain access to outer variables even after the outer function has returned. Used for private state, currying, memoization, event handlers, and debounce/throttle timers.

**Q6. What is the difference between function declarations and function expressions?**
Function declarations (`function f() {}`) are hoisted with their full body and callable before their line. Function expressions (`const f = function() {}` or arrow functions) follow the hoisting/TDZ rules of their variable keyword (`var` → `undefined` → `TypeError`; `let`/`const` → TDZ → `ReferenceError`).

**Q7. How do arrow functions differ from regular functions?**
1. No own `this` (lexical `this`).
2. No own `arguments` object (use rest params `...args`).
3. Cannot be called with `new` (no `[[Construct]]`, no `.prototype`).
4. Cannot be generators (`function*`).
5. No duplicate parameter names allowed.

**Q8. Explain `map`, `filter`, `reduce`, and `forEach`.**
- `forEach`: iterates for side effects, always returns `undefined` (cannot `break`/`continue` except via throw).
- `map`: returns a new array of the same length with transformed elements.
- `filter`: returns a new array containing only elements whose predicate returns truthy.
- `reduce`: folds an array into a single accumulated value of any type (`array.reduce((acc, el) => ..., init)`).

**Q9. What is Event Bubbling, Capturing, and Delegation?**
DOM events travel in 3 phases: **Capturing** (window → target), **Target**, **Bubbling** (target → window). **Event Delegation** attaches a single listener to a parent container and checks `event.target.closest(selector)` instead of attaching N listeners to N children — saving memory and automatically handling dynamically added elements.

---

### Intermediate (Q10–Q18)

**Q10. How does `call` differ from `apply` and `bind`?**
All three explicitly set `this`. `call(ctx, a, b)` invokes immediately with comma-separated args. `apply(ctx, [a, b])` invokes immediately with an array-like arg list. `bind(ctx, a)` returns a **new bound function** permanently locked to `ctx` (and optional partial args) without invoking it. `new` can still override `bind`'s `this`.

**Q11. What happens step-by-step when you execute `new Foo(arg)`?**
1. Allocate a new empty object.
2. Link its `[[Prototype]]` to `Foo.prototype` (or `Object.prototype` if non-object).
3. Invoke `Foo` with `this` bound to the new object and `arg`.
4. Return the explicit return value if it's a non-null object/function; otherwise return the new object.

**Q12. What is the difference between `[[Prototype]]` and `.prototype`?**
`[[Prototype]]` (via `Object.getPrototypeOf(obj)`) is the internal link on *every* object used for property lookup inheritance. `.prototype` is a normal property on *constructor functions* that becomes the `[[Prototype]]` of instances created via `new Fn()`.

**Q13. Why does `async`/`await` not block the main thread?**
An `async` function runs synchronously until its first `await`, then suspends its own execution frame and yields control back to the Event Loop. The expression after `await` is wrapped in `Promise.resolve()`, and the rest of the function is scheduled as a microtask continuation once the promise settles.

**Q14. What is the difference between `Promise.all`, `allSettled`, `race`, and `any`?**
- `all`: waits for all to fulfill; fails fast on the first rejection.
- `allSettled`: waits for all to settle (never rejects), returns `{ status, value|reason }[]`.
- `race`: settles with the very first promise to fulfill OR reject.
- `any`: resolves with the first fulfillment; rejects with `AggregateError` only if *all* reject.

**Q15. Explain shallow copy vs deep copy and how `structuredClone()` works.**
Shallow copy (`{ ...obj }`, `Object.assign`, `slice`) duplicates only top-level properties; nested objects still share references. Deep copy clones nested graphs. `structuredClone(val)` uses the HTML Structured Clone Algorithm — handles circular references, `Date`, `RegExp`, `Map`, `Set`, `ArrayBuffer`, `TypedArray`, `Error`, unlike `JSON.parse(JSON.stringify(x))` which drops `undefined`, functions, `Symbol`, `BigInt` (throws), turns `Date` into string, and fails on cycles. (`structuredClone` throws on functions and DOM nodes.)

**Q16. Why is `Object.freeze()` shallow, and how do you deep-freeze an object?**
`Object.freeze()` only marks top-level own properties as non-writable and non-configurable and sets `[[Extensible]]` to `false`. Nested objects remain mutable unless you recursively walk and freeze every reachable object (tracking visited objects in a `WeakSet` to prevent infinite recursion on circular references).

**Q17. What is the difference between `for...in` and `for...of`?**
`for...in` iterates over **enumerable string property keys** (including inherited keys on the prototype chain — always guard with `Object.hasOwn()`). `for...of` iterates over **values** of any **Iterable** implementing `[Symbol.iterator]()` (`Array`, `String`, `Map`, `Set`, generators, etc.).

**Q18. Explain `debounce` vs `throttle`.**
- **Debounce**: delays execution until `wait` ms have passed *since the last call* (resets timer on every event). Best for search autocomplete, window resize end.
- **Throttle**: guarantees execution *at most once* every `wait` ms during sustained firing. Best for scroll handlers, mousemove, button spam protection.

---

### Advanced (Q19–Q27)

**Q19. How does `ToPrimitive` handle `{} + []` vs `[] + {}`?**
At the start of a statement in a REPL/script, `{}` in `{} + []` can be parsed as an **empty block statement**, leaving unary `+[]` which evaluates to `0`! Inside an expression `({} + [])`, both are objects: `ToPrimitive` yields `'[object Object]' + '' === '[object Object]'`, same as `[] + {}`.

**Q20. Why do `async` functions still require `return await` inside `try/catch`?**
`return promise` immediately exits the `try` block and resolves the outer async function's promise to `promise`; if `promise` later rejects, the `try/catch` frame is already gone. `return await promise` suspends inside the `try` block until `promise` settles, so rejections are thrown synchronously into the `catch` block.

**Q21. Explain `Proxy` receiver forwarding and why `Reflect` is mandatory.**
When a Proxy wraps an object that inherits a getter `get fullName() { return this.first + ' ' + this.last; }`, doing `return target[prop]` inside the `get` trap binds `this` inside the getter to `target`, bypassing the Proxy for `this.first` and `this.last`! Using `Reflect.get(target, prop, receiver)` passes the Proxy as `this`, preserving reactivity/interception.

**Q22. How do ESM live bindings differ from CommonJS exports, especially in circular dependencies?**
CommonJS copies exported values onto `module.exports` at `require()` time; reassigning an exported variable later inside the source module does not update importers. ESM exports **live read-only references** to the exporting module's Environment Record bindings, so updates are immediately visible to all importers. In circular dependencies, hoisted ESM functions work across the cycle, while reading an uninitialized `let`/`const` throws a TDZ `ReferenceError`.

**Q23. What is the difference between `WeakMap` and `Map` for caching?**
`Map` holds strong references to all keys — if you cache metadata keyed by DOM nodes or request objects, those objects can never be garbage-collected unless manually deleted. `WeakMap` holds weak references to object/non-registered-symbol keys: once no other strong reference exists, the entry disappears automatically during GC (which is why `WeakMap` has no `.size` or iteration).

**Q24. How are ES6 `#private` fields different from `_underscore` or `Symbol()` properties?**
`_prop` is pure convention. `Symbol` keys are hidden from `Object.keys()` and `JSON.stringify()`, but still discoverable via `Object.getOwnPropertySymbols()` or `Reflect.ownKeys()`. `#private` fields are stored in an internal private-element slot enforced at syntax & runtime level — completely inaccessible outside the class body, and immune to `Proxy` leaks or `Object.getOwnPropertyNames`.

**Q25. How do Node.js `process.nextTick()` and `Promise.then()` differ?**
Both execute before the Event Loop advances to the next libuv phase, but `process.nextTick()` uses a separate, **higher-priority** queue that drains completely *before* the Promise microtask queue. Recursive `process.nextTick()` can starve both Promises and I/O forever.

**Q26. What is Prototype Pollution and how do you defend against it?**
If an application recursively merges untrusted JSON payloads into plain objects without validating keys, a payload like `{"__proto__": {"isAdmin": true}}` mutates `Object.prototype` globally, making `{}.isAdmin === true` across every object in the process. Defend by rejecting keys `__proto__`, `constructor`, and `prototype`; using `Object.create(null)` or `Map`; and validating input schemas.

**Q27. What is ReDoS and how does it take down a Node.js server?**
Regular Expression Denial of Service exploits backtracking engines (like JS `RegExp`) with nested quantifiers such as `/^(a+)+$/`. A short non-matching input like `'a'.repeat(30) + '!'` causes exponential backtracking (`O(2^n)`), pegging the single JS main thread at 100% CPU and blocking all incoming requests.

---

### Staff / Engine Internals (Q28–Q36)

**Q28. Walk through V8's execution pipeline from JS source to peak machine code.**
Source → Scanner/Parser → AST → **Ignition** (bytecode interpreter, collects IC feedback) → **Sparkplug** (fast baseline compiler) → **Maglev** (mid-tier SSA optimizing JIT for warm code) → **TurboFan** (peak speculative optimizing JIT with inlining, escape analysis, bounds-check elimination). When a speculative type assumption breaks, V8 **deoptimizes** back to Ignition bytecode.

**Q29. Explain Hidden Classes (Maps/Shapes), Inline Caches, and why `delete` hurts performance.**
V8 attaches a Hidden Class describing property names, attributes, and fixed memory offsets to every object. Objects initialized with identical keys in identical order share the same Hidden Class transition tree. Inline Caches (ICs) memorize `(HiddenClass → offset)` at each access site (`monomorphic` → `polymorphic` → `megamorphic`). Calling `delete obj.prop` (except the last-added property in some cases) breaks the transition chain and forces the object into slow **dictionary mode** hash lookups.

**Q30. How do V8 array Element Kinds work and why are holes expensive?**
V8 tracks packedness and element type: `PACKED_SMI_ELEMENTS` → `PACKED_DOUBLE_ELEMENTS` → `PACKED_ELEMENTS`, and their `HOLEY_*` counterparts (created by sparse arrays like `new Array(5)` or `delete arr[2]`). Transitions are **strictly a lattice (one-way, never upgrade back)**. Reading a hole in a `HOLEY` array forces a **prototype chain lookup** up to `Array.prototype` and `Object.prototype`!

**Q31. Explain V8's Generational Garbage Collector (Scavenger vs Orinoco).**
Based on the Generational Hypothesis (most objects die young). Young Generation (`New Space`) uses Cheney's **Scavenger** copying collector (`From-Space` → `To-Space`, `O(live)`). Survivors promoted to Old Generation (`Old Space`) are managed by **Orinoco**: tri-color incremental & concurrent marking on background threads, write barriers for mutation safety during marking, lazy sweeping, and page compaction to eliminate fragmentation.

**Q32. Describe the V8 shared `Context` closure memory leak and how to detect/fix it.**
V8 allocates a single `Context` object per outer function invocation containing every variable closed over by *any* nested function inside it. Even if a long-lived returned closure never uses a 50 MB local variable, if a *sibling* closure (even an unreachable one) referenced it, the shared `Context` keeps the 50 MB alive. Detect via Chrome DevTools Heap Snapshot retainer path (`context` edge); fix by nulling large refs or moving unrelated closures to separate outer functions.

**Q33. Why can an infinite microtask loop freeze a browser tab, whereas an infinite `setTimeout(fn, 0)` loop does not?**
The HTML Event Loop drains the **entire** microtask queue (including newly enqueued microtasks) *before* allowing a render frame or the next macrotask. Infinite `Promise.resolve().then(loop)` never yields to rendering or input events. Recursive `setTimeout(loop, 0)` schedules each iteration as a separate macrotask (and clamps nesting > 5 to 4ms), letting the browser paint and process events between tasks.

**Q34. What is the difference between `Object.freeze()` and `const` vs immutable data structures for state management?**
`const` freezes the *variable binding*, not the object. `Object.freeze()` shallowly mutates descriptors on an existing object to prevent writes (can incur runtime checks / deopt if abused). Structural sharing (persistent data structures like Immer/Immutable.js) creates new object references along the modified path while reusing unchanged subtrees — enabling `O(1)` reference-equality checks (`prev === next`) in React memoization without deep diffing.

**Q35. How would you prevent starving the main thread when processing 100,000 items in the browser?**
Chunk work into small time-sliced batches (< 16–50ms) yielding via `scheduler.yield()` (or `MessageChannel`/`setTimeout`), virtualize DOM rendering (only render visible viewport rows), or offload CPU-bound transformation/sorting/search to a **Web Worker** using **Transferable Objects** (`ArrayBuffer`) for zero-copy message passing.

**Q36. Why does `instanceof` break across realms (iframes, Node `vm`) and how do you handle it?**
`x instanceof Array` walks `x`'s prototype chain looking for the *current realm's* `Array.prototype`. An `Array` created inside an `iframe` has a different `Array.prototype` reference, so `iframeArr instanceof Array` returns `false`! Use `Array.isArray(x)` (checks internal slot), `Object.prototype.toString.call(x)`, or custom `[Symbol.hasInstance]`.

---

## Part 6: 20 Tricky Output-Prediction Puzzles

**Puzzle 1 — Hoisting + `var` shadowing**
```js
var a = 1;
function foo() {
  console.log(a);
  var a = 2;
  console.log(a);
}
foo();
```
- **Output**: `undefined`, `2`
- **Trace**: Inside `foo`, local `var a` is hoisted to `undefined`, shadowing outer `a = 1`.

**Puzzle 2 — TDZ Shadowing**
```js
let x = 10;
{
  console.log(x);
  let x = 20;
}
```
- **Output**: `ReferenceError: Cannot access 'x' before initialization`
- **Trace**: Block-scoped `let x` shadows outer `x` and is in TDZ from block start until `let x = 20`.

**Puzzle 3 — Function declaration vs `var`**
```js
console.log(typeof foo);
var foo = 'hello';
function foo() {}
console.log(typeof foo);
```
- **Output**: `'function'`, `'string'`
- **Trace**: Function declaration wins during creation phase (`foo` = fn). At runtime, `foo = 'hello'` overwrites it.

**Puzzle 4 — Loop Closure Trap (`var` vs `let`)**
```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log('v', i), 0);
}
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log('l', j), 0);
}
```
- **Output**: `v 3`, `v 3`, `v 3`, `l 0`, `l 1`, `l 2`
- **Trace**: One shared `i` ends at `3`; `let j` creates a fresh LexicalEnvironment per iteration.

**Puzzle 5 — Classic Coercion**
```js
console.log([] == ![]);
console.log([] == 0);
console.log('' == 0);
console.log(null == 0);
console.log(null >= 0);
```
- **Output**: `true`, `true`, `true`, `false`, `true`
- **Trace**: `==` treats `null` as equal only to `undefined`/`null`. Relational `>=` calls `ToNumber(null)` → `0`, so `0 >= 0` is `true`!

**Puzzle 6 — Binary `+` vs `-`**
```js
console.log(1 + '2' + 3);
console.log(1 + 2 + '3');
console.log('5' - 2 + '1');
console.log(+'10' + 5);
```
- **Output**: `'123'`, `'33'`, `'31'`, `15`
- **Trace**: `+` prefers string concatenation left-to-right if either operand is string. `-` and unary `+` always convert to Number.

**Puzzle 7 — `map(parseInt)`**
```js
console.log(['1', '2', '3'].map(parseInt));
```
- **Output**: `[1, NaN, NaN]`
- **Trace**: `map` passes `(value, index, array)` to `parseInt(str, radix)`:
  - `parseInt('1', 0)` → `1` (radix 0 defaults to base 10)
  - `parseInt('2', 1)` → `NaN` (invalid radix 1)
  - `parseInt('3', 2)` → `NaN` (`'3'` is invalid in binary)

**Puzzle 8 — `this` in Regular vs Arrow inside Object**
```js
const obj = {
  val: 42,
  reg() { return this.val; },
  arr: () => this.val,
  nested() {
    return (() => this.val)();
  }
};
console.log(obj.reg(), obj.arr(), obj.nested());
```
- **Output**: `42 undefined 42`
- **Trace**: `obj.reg()` binds `this` to `obj`. `arr` captures outer/module `this` (`undefined`). `nested`'s arrow captures `nested`'s `this` (`obj`).

**Puzzle 9 — Lost `this` via Assignment & Comma Operator**
```js
const a = {
  x: 1,
  getX() { return this.x; }
};
const f = a.getX;
console.log(f(), (0, a.getX)());
```
- **Output**: `undefined undefined` (in strict mode)
- **Trace**: Both invoke the raw function without a receiver → default binding.

**Puzzle 10 — `bind` Precedence vs `new`**
```js
function Foo(x) { this.x = x; }
const Bound = Foo.bind({ x: 99 });
const inst = new Bound(10);
console.log(inst.x);
```
- **Output**: `10`
- **Trace**: `new` overrides `bind`'s `this` binding.

**Puzzle 11 — Constructor Returning Primitive vs Object**
```js
function A() { this.x = 1; return 42; }
function B() { this.x = 1; return { x: 2 }; }
console.log(new A().x, new B().x);
```
- **Output**: `1 2`
- **Trace**: Returning a primitive is ignored by `new`; returning a non-null object overrides `this`.

**Puzzle 12 — Event Loop Order (Sync vs Microtask vs Macrotask)**
```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
queueMicrotask(() => console.log(4));
console.log(5);
```
- **Output**: `1`, `5`, `3`, `4`, `2`
- **Trace**: Sync (`1`, `5`) → drain microtasks FIFO (`3`, `4`) → next macrotask (`2`).

**Puzzle 13 — Promise Executor is Synchronous**
```js
const p = new Promise((resolve) => {
  console.log('A');
  resolve('B');
  console.log('C');
});
p.then((v) => console.log(v));
console.log('D');
```
- **Output**: `A`, `C`, `D`, `B`
- **Trace**: Executor runs immediately (`A`, `resolve` queues microtask, `C`). Sync `D` finishes, then microtask `B`.

**Puzzle 14 — `async`/`await` Interleaving**
```js
async function foo() {
  console.log(1);
  await bar();
  console.log(2);
}
async function bar() {
  console.log(3);
}
console.log(4);
foo();
console.log(5);
```
- **Output**: `4`, `1`, `3`, `5`, `2`
- **Trace**: `4` → `foo()` logs `1` → `bar()` runs synchronously logging `3` and returns resolved promise → `await` suspends `foo`, logs `5` → microtask resumes `foo`, logs `2`.

**Puzzle 15 — Nested Microtask Scheduling**
```js
Promise.resolve()
  .then(() => {
    console.log(1);
    return Promise.resolve(2);
  })
  .then((v) => console.log(v));

Promise.resolve()
  .then(() => console.log(3))
  .then(() => console.log(4))
  .then(() => console.log(5));
```
- **Output**: `1`, `3`, `4`, `5`, `2`
- **Trace**: Returning a `Promise` inside `.then()` adds **2 extra microtask ticks** for assimilation (`PromiseResolveThenableJob` + `.then()` resolution), allowing `3`, `4`, `5` to run before `2`!

**Puzzle 16 — `Promise.finally()` Value Pass-through**
```js
Promise.resolve(10)
  .finally(() => 99)
  .then((v) => console.log(v));
```
- **Output**: `10`
- **Trace**: `finally` receives no arg and ignores normal return values (it passes through the previous fulfillment/rejection, unless `finally` throws or returns a rejected promise).

**Puzzle 17 — Prototype Mutation vs Replacement**
```js
function Person(name) { this.name = name; }
const p1 = new Person('Ada');
Person.prototype = { greet() { return 'hi'; } };
const p2 = new Person('Bob');
console.log(typeof p1.greet, typeof p2.greet);
```
- **Output**: `'undefined' 'function'`
- **Trace**: `p1.[[Prototype]]` still points to the *old* prototype object; `p2` points to the new one.

**Puzzle 18 — `typeof` Edge Cases**
```js
console.log(typeof null, typeof NaN, typeof (() => {}), typeof []);
```
- **Output**: `'object' 'number' 'function' 'object'`
- **Trace**: `null` is a legacy bug; `NaN` is IEEE-754 Number; functions are callable objects; arrays are objects.

**Puzzle 19 — Object Property Order & Numeric Keys**
```js
console.log(Object.keys({ b: 1, '2': 2, a: 3, '1': 4, '0': 5 }));
```
- **Output**: `['0', '1', '2', 'b', 'a']`
- **Trace**: ECMAScript `[[OwnPropertyKeys]]` returns non-negative array-index keys in **ascending numeric order** first, then remaining string keys in insertion order.

**Puzzle 20 — `delete` on Non-Configurable Variable vs Object Property**
```js
const obj = { a: 1 };
console.log(delete obj.a, delete obj.missing, 'a' in obj);
```
- **Output**: `true true false`
- **Trace**: `delete` removes own configurable properties (returns `true` even if property doesn't exist!).

---

## Part 7: Core JS Polyfills & Utility Implementations

### 7.1 `Function.prototype.myCall`
```js
Function.prototype.myCall = function (context, ...args) {
  const ctx = context == null ? globalThis : Object(context);
  const key = Symbol('fn'); // avoids colliding with existing properties
  ctx[key] = this;
  try {
    return ctx[key](...args);
  } finally {
    delete ctx[key];
  }
};
```

### 7.2 `Function.prototype.myApply`
```js
Function.prototype.myApply = function (context, argsArray) {
  const ctx = context == null ? globalThis : Object(context);
  const key = Symbol('fn');
  ctx[key] = this;
  try {
    return argsArray == null ? ctx[key]() : ctx[key](...argsArray);
  } finally {
    delete ctx[key];
  }
};
```

### 7.3 `Function.prototype.myBind` (Handles `new` Precedence!)
```js
Function.prototype.myBind = function (context, ...presetArgs) {
  if (typeof this !== 'function') {
    throw new TypeError('Bind must be called on a function');
  }
  const targetFn = this;

  function BoundFn(...callArgs) {
    // If invoked with `new`, `this` is the newly constructed instance
    const isNew = this instanceof BoundFn;
    return targetFn.apply(isNew ? this : context, [...presetArgs, ...callArgs]);
  }

  // Preserve prototype chain for `instanceof` when used with `new`
  if (targetFn.prototype) {
    BoundFn.prototype = Object.create(targetFn.prototype);
  }
  return BoundFn;
};
```

### 7.4 `myNew` Operator
```js
function myNew(Constructor, ...args) {
  if (typeof Constructor !== 'function') {
    throw new TypeError(`${Constructor} is not a constructor`);
  }
  const proto =
    Constructor.prototype && typeof Constructor.prototype === 'object'
      ? Constructor.prototype
      : Object.prototype;
  const instance = Object.create(proto);
  const result = Constructor.apply(instance, args);
  const isObjectOrFn =
    result !== null && (typeof result === 'object' || typeof result === 'function');
  return isObjectOrFn ? result : instance;
}
```

### 7.5 `myInstanceof`
```js
function myInstanceof(obj, Constructor) {
  if (obj === null || (typeof obj !== 'object' && typeof obj !== 'function')) {
    return false;
  }
  if (typeof Constructor !== 'function') {
    throw new TypeError('Right-hand side of instanceof is not callable');
  }
  let proto = Object.getPrototypeOf(obj);
  while (proto !== null) {
    if (proto === Constructor.prototype) return true;
    proto = Object.getPrototypeOf(proto);
  }
  return false;
}
```

### 7.6 `Object.myCreate`
```js
Object.myCreate = function (proto, propertyDescriptors) {
  if (proto !== null && typeof proto !== 'object' && typeof proto !== 'function') {
    throw new TypeError('Object prototype may only be an Object or null');
  }
  function F() {}
  F.prototype = proto;
  const obj = new F();
  if (proto === null) {
    Object.setPrototypeOf(obj, null);
  }
  if (propertyDescriptors !== undefined) {
    Object.defineProperties(obj, propertyDescriptors);
  }
  return obj;
};
```

### 7.7 `Array.prototype.myMap`, `myFilter`, `myReduce`, `myFlat`
```js
Array.prototype.myMap = function (callback, thisArg) {
  const arr = Object(this);
  const len = arr.length >>> 0;
  const result = new Array(len);
  for (let i = 0; i < len; i++) {
    if (i in arr) { // preserve sparse array holes
      result[i] = callback.call(thisArg, arr[i], i, arr);
    }
  }
  return result;
};

Array.prototype.myFilter = function (callback, thisArg) {
  const arr = Object(this);
  const len = arr.length >>> 0;
  const result = [];
  for (let i = 0; i < len; i++) {
    if (i in arr && callback.call(thisArg, arr[i], i, arr)) {
      result.push(arr[i]);
    }
  }
  return result;
};

Array.prototype.myReduce = function (callback, initialValue) {
  const arr = Object(this);
  const len = arr.length >>> 0;
  let i = 0;
  let acc;

  if (arguments.length >= 2) {
    acc = initialValue;
  } else {
    while (i < len && !(i in arr)) i++;
    if (i >= len) {
      throw new TypeError('Reduce of empty array with no initial value');
    }
    acc = arr[i++];
  }

  for (; i < len; i++) {
    if (i in arr) {
      acc = callback(acc, arr[i], i, arr);
    }
  }
  return acc;
};

Array.prototype.myFlat = function (depth = 1) {
  const arr = Object(this);
  const result = [];
  const flatten = (list, d) => {
    for (let i = 0; i < list.length; i++) {
      if (!(i in list)) continue; // skip holes
      const item = list[i];
      if (Array.isArray(item) && d > 0) {
        flatten(item, d - 1);
      } else {
        result.push(item);
      }
    }
  };
  flatten(arr, Math.floor(depth));
  return result;
};
```

### 7.8 `deepClone` (Handles Circular Refs, `Date`, `RegExp`, `Map`, `Set`, `Symbol` Keys)
```js
function deepClone(value, seen = new WeakMap()) {
  // Primitives and functions
  if (value === null || typeof value !== 'object') {
    return value;
  }
  // Circular reference guard
  if (seen.has(value)) {
    return seen.get(value);
  }
  // Built-in special types
  if (value instanceof Date) return new Date(value.getTime());
  if (value instanceof RegExp) return new RegExp(value.source, value.flags);

  if (value instanceof Map) {
    const copy = new Map();
    seen.set(value, copy);
    value.forEach((v, k) => copy.set(deepClone(k, seen), deepClone(v, seen)));
    return copy;
  }
  if (value instanceof Set) {
    const copy = new Set();
    seen.set(value, copy);
    value.forEach((v) => copy.add(deepClone(v, seen)));
    return copy;
  }

  // Array or plain/custom object (preserving prototype)
  const copy = Array.isArray(value)
    ? new Array(value.length)
    : Object.create(Object.getPrototypeOf(value));
  seen.set(value, copy);

  // Copy all own string AND symbol keys
  for (const key of Reflect.ownKeys(value)) {
    copy[key] = deepClone(value[key], seen);
  }
  return copy;
}
```

### 7.9 `debounce` (with Cancel & Optional Leading Edge)
```js
function debounce(fn, wait = 250, { leading = false } = {}) {
  let timerId = null;

  function debounced(...args) {
    const callNow = leading && timerId === null;
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      timerId = null;
      if (!leading) fn.apply(this, args);
    }, wait);
    if (callNow) fn.apply(this, args);
  }

  debounced.cancel = () => {
    clearTimeout(timerId);
    timerId = null;
  };
  return debounced;
}
```

### 7.10 `throttle` (Leading + Trailing Guarantee)
```js
function throttle(fn, wait = 250) {
  let lastTime = 0;
  let timerId = null;

  return function throttled(...args) {
    const now = Date.now();
    const remaining = wait - (now - lastTime);

    if (remaining <= 0) {
      if (timerId) {
        clearTimeout(timerId);
        timerId = null;
      }
      lastTime = now;
      fn.apply(this, args);
    } else if (!timerId) {
      timerId = setTimeout(() => {
        lastTime = Date.now();
        timerId = null;
        fn.apply(this, args);
      }, remaining);
    }
  };
}
```

### 7.11 `curry`
```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function (...nextArgs) {
      return curried.apply(this, [...args, ...nextArgs]);
    };
  };
}
```

### 7.12 `memoize` (Safe Multi-Arg Keying)
```js
function memoize(fn, keyFn = (...args) => JSON.stringify(args)) {
  const cache = new Map();
  const memoized = function (...args) {
    const key = keyFn(...args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
  memoized.clear = () => cache.clear();
  return memoized;
}
```

---

## Part 8: Common Pitfalls, Anti-Patterns & 2-Minute Cheat Sheet

### 8.1 Bad vs Good Anti-Patterns

| Pitfall | Bad | Good |
| :--- | :--- | :--- |
| Loose equality | `if (x == 0)` | `if (x === 0)` (or `x == null` intentionally for null/undefined) |
| Floating-point check | `if (0.1 + 0.2 === 0.3)` | `if (Math.abs(a - b) < Number.EPSILON)` |
| Silent `NaN` check | `if (x === NaN)` | `if (Number.isNaN(x))` |
| Prototype-unsafe `hasOwnProperty` | `obj.hasOwnProperty('k')` | `Object.hasOwn(obj, 'k')` |
| `Array.sort()` lexicographic bug | `[10, 2, 1].sort()` → `[1, 10, 2]` | `[10, 2, 1].toSorted((a, b) => a - b)` |
| `for...in` on Arrays | `for (const i in arr)` | `for (const item of arr)` |
| Swallowing async errors in `try` | `try { return p; } catch {}` | `try { return await p; } catch {}` |
| Accidental `await` waterfall | `const a = await f(); const b = await g();` | `const [a, b] = await Promise.all([f(), g()]);` |
| Mutating props with `delete` in hot path | `delete obj.x` | `obj.x = undefined` or use `Map` |
| Unsafe JSON deep merge | `target[k] = src[k]` | Block `__proto__`/`constructor`/`prototype` or use `Map` |
| `JSON.parse(JSON.stringify(x))` clone | Drops `Date`, `Map`, `Set`, cycles | `structuredClone(x)` (or custom `deepClone`) |
| `Proxy` without `Reflect` | `return target[prop]` | `return Reflect.get(target, prop, receiver)` |

---

### 8.2 2-Minute Quick Revision Cheat Sheet

1. **8 Types**: `undefined`, `null`, `boolean`, `number` (IEEE-754 float64, safe int ±`2^53 - 1`), `bigint`, `string`, `symbol`, `object`.
2. **8 Falsy Values**: `false`, `0`, `-0`, `0n`, `''`, `null`, `undefined`, `NaN`. Everything else (`[]`, `{}`) is truthy.
3. **`ToPrimitive` order**: `[Symbol.toPrimitive]` → (`'string'`: `toString`→`valueOf`; `'number'`/`'default'`: `valueOf`→`toString`).
4. **Hoisting / TDZ**: `function` = fully hoisted; `var` = `undefined`; `let`/`const`/`class` = TDZ (`ReferenceError` before init).
5. **Closures**: function + `[[Environment]]`. In V8, sibling closures share one `Context` (can leak unused large vars).
6. **`this` Precedence**: Arrow (lexical) > `new` > `call`/`apply`/`bind` > `obj.method()` > default (`undefined` in strict, `globalThis` in sloppy).
7. **Prototype Chain**: `dog` → `Dog.prototype` → `Animal.prototype` → `Object.prototype` → `null`. Static side: `Dog` → `Animal` → `Function.prototype` → `Object.prototype`.
8. **Object Integrity (all shallow)**: `preventExtensions` (no add) ⊂ `seal` (no add/delete/reconfig) ⊂ `freeze` (also no write).
9. **Browser Event Loop**: 1 Macrotask → drain **ALL** Microtasks (`Promise`, `queueMicrotask`, `MutationObserver`, `await`) → Render (`rAF` → Style → Layout → Paint → Composite) → next Macrotask.
10. **Node.js `libuv` Phases**: `timers` → `pending` → `idle/prepare` → `poll` → `check` (`setImmediate`) → `close`. Microtasks between phases: **`process.nextTick` FIRST**, then Promises.
11. **Promise Combinators**: `all` (fail-fast), `allSettled` (never rejects), `race` (first settle), `any` (first fulfill / `AggregateError`).
12. **V8 Pipeline**: Ignition (bytecode) → Sparkplug (baseline) → Maglev (mid SSA JIT) → TurboFan (peak speculative JIT) → deopt on assumption miss.
13. **Shapes & ICs**: Init properties in **same order** → monomorphic IC (fastest). `delete` → dictionary mode (slow). Array element kinds only downgrade (`PACKED_SMI` → `DOUBLE` → `ELEMENTS` → `HOLEY_*`).
14. **GC**: Young Gen = Scavenger (copying, `O(live)`). Old Gen = Orinoco (concurrent tri-color mark-sweep-compact + write barriers).
15. **ESM vs CJS**: CJS = sync value copy. ESM = async static **live read-only bindings**, tree-shakeable, top-level `await`, strict by default.
16. **Security Big 3**: XSS (`innerHTML` / `eval`), Prototype Pollution (`__proto__`), ReDoS (nested quantifiers locking main thread).

---
*End of JavaScript Interview Bible.*


---

# Crack the Interview: 2025–2026 Deep Research Expansion

> **Why this section exists:** Modern JS interviews (2025–2026) no longer stop at `var`/`let`/`const`, basic closures, and `debounce`. Interviewers test whether you write **idiomatic ES2024–ES2025 code**, understand **Web Streams and cancellation**, spot **subtle Promise/Event Loop rejection traps**, and can reason about **runtime semantics across V8, browsers, and Node.js 22+**.

---

## 1. 2025–2026 Language Shifts & Migration Traps

### 1.1 Feature-by-Feature Cheatsheet & Gotchas

| Feature | Spec / Support | What It Replaces | #1 Interview / Migration Trap |
| --- | --- | --- | --- |
| `Object.groupBy(items, cb)` | ES2024 | `arr.reduce(...)` grouping | Returns a **null-prototype object** (`Object.create(null)`): `grouped.hasOwnProperty(...)` throws! Use `Object.hasOwn(grouped, k)` or `Map.groupBy` for non-string keys. |
| `Map.groupBy(items, cb)` | ES2024 | Grouping by object/symbol keys | Keys use `SameValueZero` (objects matched by reference, not value). |
| `Promise.withResolvers()` | ES2024 | `let resolve, reject; new Promise((r, j) => { ... })` | Calling `resolve`/`reject` *synchronously* inside an outer `try` won't be caught by the Promise—only errors inside a `new Promise` executor auto-reject. |
| Set Methods (`union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf`, `isDisjointFrom`) | ES2025 | Manual `[...a].filter(x => b.has(x))` | Argument can be **any Set-like** (`{ size, has, keys }`), not just a `Set`. `intersection` iterates the **smaller** collection for speed; passing a custom `keys()` that mutates state is unsafe. |
| `Array.fromAsync(iterable, mapFn?)` | ES2024 (Stage 4 / V8) | `for await (const x of iter) out.push(x)` | Unlike `Promise.all(arr)`, `Array.fromAsync` awaits elements **sequentially** (preserving order and backpressure), NOT concurrently! Use `Promise.all` when you want parallel fetches. |
| `Iterator` Helpers (`Iterator.from`, `.map`, `.filter`, `.take`, `.drop`, `.flatMap`, `.toArray`, `.reduce`, `.find`, `.some`, `.every`, `.forEach`) | ES2025 | Eager array chains `.filter().map().slice(0, 5)` | **Single-use & lazy.** Once consumed (e.g., `.toArray()`), the iterator is exhausted. Works on infinite generators (`nats().filter(even).take(5).toArray()`). Does **not** work on async iterators (separate proposal). |
| `using` / `await using` (`Symbol.dispose`, `Symbol.asyncDispose`, `DisposableStack`, `AsyncDisposableStack`) | Stage 3→4 (2025, Chrome 134+/V8/TS 5.2+) | `try { ... } finally { resource.close(); }` | Disposal runs in **LIFO (reverse)** order at block exit. If both the body AND `dispose()` throw, JS wraps both in a **`SuppressedError`** (`err.error`, `err.suppressed`) instead of swallowing the original error! |
| `Error.isError(val)` | Stage 3→4 (2025, Safari/Chrome/Node 24+) | `val instanceof Error` | `instanceof Error` **fails across realms** (iframes, Node `vm`, `node:test` contexts). `Error.isError()` checks the internal `[[ErrorData]]` slot (works cross-realm, and ignores plain objects pretending with `name`/`message`). |
| `AbortSignal.any(signals)` | Living Standard (Node 20+/Browsers) | Manual `addEventListener('abort', ...)` forwarding | First aborted signal wins and propagates its `reason`. Beware **memory leaks** if passing a long-lived parent signal without scoping—listeners stay alive while the derived signal is referenced (browsers/Node use weak refs internally in modern engines, but older polyfills leak). |
| `AbortSignal.timeout(ms)` | Living Standard (Node 17.3+/Browsers) | `setTimeout(() => ctrl.abort(), ms)` + `clearTimeout` | Aborts with a **`DOMException` named `"TimeoutError"`**, NOT `"AbortError"`! Checking only `err.name === "AbortError"` misses timeouts. |
| `Promise.try(fn, ...args)` | ES2025 | `new Promise(res => res(fn()))` or `Promise.resolve().then(fn)` | Synchronously invokes `fn` *and* catches sync throws into a rejected Promise—unlike `Promise.resolve().then(fn)` which delays execution by one microtask. |
| `RegExp.escape(str)` | ES2025 | Hand-rolled `str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')` | Escapes safely for **character classes** and **Unicode sets (`v` flag)** too, not just basic regex literals. |

### 1.2 Web Streams & Backpressure Migration Traps (Node.js & Browser)

Legacy Node.js streams (`stream.Readable`) are being unified around **WHATWG Web Streams** (`ReadableStream`, `WritableStream`, `TransformStream`) for Fetch, Edge runtimes, Deno, Bun, and Cloudflare Workers.

```js
// Idiomatic Web Stream pipeline with timeout + cancellation + backpressure
const controller = new AbortController();
const signal = AbortSignal.any([
  controller.signal,
  AbortSignal.timeout(10_000),
]);

const res = await fetch("https://api.example.com/ndjson", { signal });
if (!res.ok || !res.body) throw new Error(`HTTP ${res.status}`);

const reader = res.body
  .pipeThrough(new TextDecoderStream())
  .pipeThrough(
    new TransformStream({
      transform(chunk, ctrl) {
        for (const line of chunk.split("\n")) {
          if (line.trim()) ctrl.enqueue(JSON.parse(line));
        }
      },
    })
  )
  .getReader();

try {
  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    await processRecord(value); // Backpressure pauses upstream when buffer fills
  }
} finally {
  reader.releaseLock(); // Always release lock if breaking early (or cancel())
}
```

**Top 4 Web Stream Migration Traps:**
1. **Forgetting to consume or cancel `res.body`:** Leaves the underlying TCP connection busy (connection pool exhaustion in Node `undici` / browsers).
2. **`pipeThrough` buffer bug with chunk boundaries:** In the snippet above, a JSON line can split across two TCP chunks. Production code must keep a `remainder` string buffer and flush it in `flush(ctrl)`.
3. **`tee()` memory explosion:** `stream.tee()` creates two branches; if one branch reads slowly (or never reads), the fast branch **buffers the entire stream in memory**.
4. **Node `stream.Readable.fromWeb` / `toWeb`:** When bridging Express/Fastify/fs streams to Fetch bodies, errors on one side don't automatically destroy the other unless you use `pipeline` or explicit `AbortSignal`.

### 1.3 Explicit Resource Management (`using` & `SuppressedError`)

```js
function openConnection(name) {
  console.log("open:", name);
  return {
    query(sql) {
      throw new Error(`Query failed on ${name}`);
    },
    [Symbol.dispose]() {
      console.log("close:", name);
      throw new Error(`Close failed on ${name}`);
    },
  };
}

try {
  using db1 = openConnection("primary");
  using db2 = openConnection("replica");
  db2.query("SELECT 1");
} catch (err) {
  // LIFO order: closes replica, then primary!
  // Wait: BOTH body and db2.dispose() threw, AND db1.dispose() ran!
  console.log(err instanceof SuppressedError); // true
  // Chain wraps errors so NOTHING is silently lost:
  // SuppressedError(error = db1 close err, suppressed = SuppressedError(db2 close err, query err))
}
```

---

## 2. 10 Verbatim "60-Second Answer vs 3-Minute Deep-Dive" Scripts

### Script 1: `Object.groupBy` & `Map.groupBy`
- **60-Second Answer:**
  > "`Object.groupBy` and `Map.groupBy` are ES2024 replacements for grouping with `Array.prototype.reduce`. `Object.groupBy` returns a null-prototype object keyed by strings or symbols, which avoids prototype collisions like `'toString'` or `'constructor'`. `Map.groupBy` returns a `Map`, which preserves any key type—objects, numbers, or booleans—without string coercion."
- **3-Minute Deep-Dive:**
  > "Because `Object.groupBy` returns `Object.create(null)`, calling `groups.hasOwnProperty('admin')` throws a `TypeError`; you must use `Object.hasOwn(groups, 'admin')` or `'admin' in groups`. Also, it accepts *any* iterable—not just Arrays—so you can pass a `Set` or generator directly. Internally, both use `GroupBy` which coerces keys via `ToPropertyKey` for `Object.groupBy` (so `1` and `'1'` collide) and `SameValueZero` for `Map.groupBy` (so `NaN` equals `NaN` and object keys compare by identity). In performance-sensitive paths, engines avoid the intermediate spread-copy anti-pattern (`{ ...acc, [k]: [...(acc[k] ?? []), item] }`) that accidentally turned `reduce` into O(n²)."

### Script 2: `Promise.withResolvers()`
- **60-Second Answer:**
  > "`Promise.withResolvers()` is an ES2024 helper that returns `{ promise, resolve, reject }` directly, replacing the awkward `let resolve, reject; const promise = new Promise((r, j) => { resolve = r; reject = j; });` pattern. It's ideal for deferreds, one-shot event waiters, request/response correlation maps, and worker RPC queues."
- **3-Minute Deep-Dive:**
  > "There are two subtle wins and one trap. First, TypeScript ergonomics: you no longer need definite assignment assertions (`resolve!`) or widening to `((v: T) => void) | undefined`. Second, it works cleanly on subclasses because it uses `this` (so `MyPromise.withResolvers()` instantiates `MyPromise`). The trap is error handling: inside a `new Promise((resolve, reject) => { ... })` executor, a synchronous throw automatically calls `reject`. With `Promise.withResolvers()`, the setup code runs *outside* the executor, so a synchronous throw escapes the function unless you wrap it in `try { ... } catch (e) { reject(e); }`. Also, never create a deferred and forget to settle it—unsettled Promises can pin closure variables and GC graphs indefinitely."

### Script 3: ES2025 Set Methods
- **60-Second Answer:**
  > "ES2025 adds seven math-style methods directly on `Set.prototype`: `union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf`, and `isDisjointFrom`. All four combinators return a new `Set` without mutating the receiver, and all seven accept any Set-like object—anything with a numeric `size`, a `has()` method, and a `keys()` method."
- **3-Minute Deep-Dive:**
  > "The spec actually optimizes iteration order: `intersection(other)` compares `this.size` and `other.size` and iterates over the **smaller** one while probing the larger one with `.has()`. That drops time complexity from O(|A|) to O(min(|A|, |B|)). Similarly, `isSubsetOf` short-circuits immediately in O(1) if `this.size > other.size`. Because the Set-like protocol works with objects like `Map` (Wait: `Map` has `size`, `has`, `keys`!) or lazy DB-backed wrappers, you don't have to materialize a temporary `Set` for lookups. The subtle trap is that `keys()` and `has()` must be pure—mutating the receiver or argument mid-iteration can produce inconsistent results."

### Script 4: `Array.fromAsync` vs `Promise.all`
- **60-Second Answer:**
  > "`Array.fromAsync` collects values from an async iterable—or a sync iterable of promises—into a plain array, returning a Promise. The crucial difference from `Promise.all` is concurrency: `Array.fromAsync` awaits each element **sequentially**, whereas `Promise.all` awaits all promises **concurrently**."
- **3-Minute Deep-Dive:**
  > "That sequential behavior is deliberate. Async iterables are pull-based streams (like paginated APIs or DB cursors); you can't pull item 2 before item 1 yields, and sequential awaiting respects backpressure. If you pass an array of already-started Promises, `Array.fromAsync` still awaits them one by one in index order—which means if Promise #2 rejects before Promise #1 settles, Promise #2 can temporarily become an **unhandled rejection**! So for arrays of independent async tasks, always prefer `Promise.all` (or `Promise.allSettled`). Use `Array.fromAsync` for async generators, `ReadableStream`s, or converting paginated cursors into arrays in tests/scripts."

### Script 5: Lazy `Iterator` Helpers (ES2025)
- **60-Second Answer:**
  > "ES2025 adds lazy functional methods directly to `Iterator.prototype`—like `.map()`, `.filter()`, `.take()`, `.drop()`, `.flatMap()`, `.find()`, and `.toArray()`. Unlike Array methods, they don't allocate intermediate arrays on every step and can operate on infinite generators by stopping as soon as `.take(n)` or `.find()` is satisfied."
- **3-Minute Deep-Dive:**
  > "Every intermediate helper returns a new `IteratorHelper` object wrapping the source iterator; no work runs until a terminal consumer (`.toArray()`, `.reduce()`, `.forEach()`, `.some()`, `.every()`, `.find()`, or a `for..of` loop) pulls values. That changes performance from O(k·n) memory allocations to O(1) extra memory per element. Two big traps in interviews: (1) Iterators are **single-use**—calling `.toArray()` twice returns `[]` the second time; (2) They are for **sync** iterators only, and you wrap custom iterables with `Iterator.from(iterable)`. Also, exceptions propagate lazily during consumption, not when you construct `.map(fn)`."

### Script 6: Explicit Resource Management (`using` / `await using`)
- **60-Second Answer:**
  > "`using` and `await using` bring deterministic cleanup (like Python's `with` or C#'s `using`) to JavaScript. When a variable declared with `using` leaves its block scope, JS automatically calls `[Symbol.dispose]()` (or `[Symbol.asyncDispose]()` for `await using`) in reverse declaration order—even if an exception or `return` exits the block early."
- **3-Minute Deep-Dive:**
  > "For dynamic numbers of resources (like looping over files), you use `DisposableStack` or `AsyncDisposableStack` with `.use()`, `.adopt(resource, cleanupFn)`, or `.defer(cb)`. A great senior-level detail is error preservation: with manual `try/finally`, an error thrown in `finally` completely **replaces** the original error from `try`. With `using`, both errors are chained into a `SuppressedError` where `.error` is the newest disposal error and `.suppressed` is the original error. Also, `await using` inserts an implicit `await` at block exit, which means disposal yields a microtask tick before returning to the caller."

### Script 7: `AbortSignal.any` & `AbortSignal.timeout`
- **60-Second Answer:**
  > "`AbortSignal.timeout(ms)` creates a self-cleaning timeout signal without manual `setTimeout`/`clearTimeout` boilerplate. `AbortSignal.any([sigA, sigB])` composes multiple cancellation sources—like a user Cancel button, React unmount, and a 5-second timeout—into one signal that aborts as soon as any input aborts."
- **3-Minute Deep-Dive:**
  > "Two common production bugs: first, `AbortSignal.timeout(ms)` aborts with `DOMException('...', 'TimeoutError')`, while `controller.abort()` defaults to `'AbortError'`. Your `catch` block must inspect `err.name` (or `signal.reason`) carefully so you don't accidentally swallow timeouts as 'user cancelled'. Second, when you pass `AbortSignal.any` into a retry loop or fan-out, distinguish *parent cancellation* (stop retrying immediately) from *per-attempt timeout* (retryable with backoff). Always pass `signal` down to `fetch`, `ReadableStream`, and event listeners (`addEventListener('click', fn, { signal })`)—that's the cleanest way to eliminate leak-prone `removeEventListener` cleanup code."

### Script 8: `Error.isError` & Cross-Realm Safety
- **60-Second Answer:**
  > "`Error.isError(value)` reliably checks whether any value is a genuine Error instance—even across realms like iframes, Web Workers, or Node's `vm` module—where `value instanceof Error` returns `false`. It's the Error equivalent of `Array.isArray()`."
- **3-Minute Deep-Dive:**
  > "Each realm has its own `Error.prototype`, so `vm.runInNewContext('new Error()') instanceof Error` is `false`. Previously, libraries fell back to duck-typing (`val?.message && val?.stack`), which is spoofable and fails on custom error-like plain objects or errors without stacks. `Error.isError()` checks the internal `[[ErrorData]]` slot directly in the engine. It also returns `true` for `DOMException` in modern web platforms where `DOMException` participates, and returns `false` for `Object.create(Error.prototype)` because it lacks the internal slot."

### Script 9: Web Streams Backpressure & Cancellation
- **60-Second Answer:**
  > "Web Streams (`ReadableStream`, `TransformStream`, `WritableStream`) let you process arbitrarily large payloads incrementally with built-in backpressure. When the downstream consumer falls behind, `desiredSize` drops to `<= 0`, signaling the upstream `pull()` source to pause until space frees up—preventing OOM crashes on big downloads or uploads."
- **3-Minute Deep-Dive:**
  > "The classic contrast is `push` vs `pull` sources. In a push source (like WebSocket `onmessage`), data arrives regardless of consumer speed; you must respect `controller.desiredSize` or bound your queue explicitly. In a pull source (like reading file chunks), the runtime calls `pull(controller)` only when the queueing strategy (`CountQueuingStrategy` or `ByteLengthQueuingStrategy`) wants more data. Always watch out for stream locking: only one reader can be attached at a time, and if you exit a loop early, you must call `reader.cancel()` (to abort upstream) or `reader.releaseLock()` (if handing the stream to another consumer)."

### Script 10: Subtle Event Loop & Promise Rejection Ordering
- **60-Second Answer:**
  > "Promise rejection tracking runs per microtask turn. If a Promise rejects and has no `.catch()` handler attached **by the end of the current turn** (after all microtasks drain), the runtime fires `unhandledrejection`. Attaching `.catch()` later in a `setTimeout` still works conceptually, but it fires `rejectionHandled` *after* the process may already have crashed in Node.js."
- **3-Minute Deep-Dive:**
  > "In Node.js 15+, an unhandled rejection terminates the process by default (`--unhandled-rejections=throw`). That creates the famous 'early rejection' trap with `Promise.all`: if you start `const p1 = step1(); const p2 = step2();` and `await p1;` before calling `await p2;`, and `p2` rejects while `p1` is still pending, Node sees `p2` rejected with zero handlers attached at the end of that microtask turn and crashes! The fix is to either pass both immediately into `Promise.all([p1, p2])` / `Promise.allSettled([p1, p2])`, or eagerly attach a no-op handler `p2.catch(() => {})` only when you guarantee you'll `await p2` later."

---

## 3. 6 Interviewer Follow-Up Trap Chains

### Trap Chain 1: `Promise.all` Early Rejection Crash
- **Initial Q:** "What's wrong with starting two async requests sequentially like this and awaiting them one by one?"
  ```js
  const usersP = fetchUsers();   // rejects after 10ms
  const ordersP = fetchOrders(); // resolves after 200ms
  const orders = await ordersP;
  const users = await usersP;
  ```
- **Trap Follow-Up 1:** "Okay, they run in parallel—so why does Node.js crash with `UnhandledPromiseRejection`?"
- **Trap Follow-Up 2:** "Wait—won't `try { ... } catch` around all 4 lines catch it?"
- **Winning Answer:**
  > "No! `try/catch` only attaches a rejection handler to `usersP` **when execution reaches `await usersP`**. At `t = 10ms`, execution is still suspended at `await ordersP`. `usersP` has zero attached rejection handlers at the end of that microtask turn, so Node fires `unhandledRejection` and exits—even though `await usersP` is right on the next line. Fix: `const [orders, users] = await Promise.all([ordersP, usersP]);`, which synchronously attaches handlers to every promise in the array."

### Trap Chain 2: `async` Function Returning a Rejected Promise vs `return await`
- **Initial Q:** "Is `return fn()` identical to `return await fn()` inside an `async` function?"
- **Trap Follow-Up 1:** "What if it's inside a `try { return fn(); } catch (e) { ... }` block?"
- **Trap Follow-Up 2:** "What about outside `try/catch`—is there ANY difference in modern V8?"
- **Winning Answer:**
  > "Inside `try/catch`, `return fn()` skips the `catch` block completely because the function returns the pending Promise before it rejects. `return await fn()` suspends, unwraps the rejection *inside* `try`, and lets `catch` handle it. Outside `try/catch`, there are two differences: `return await` preserves the current function frame in async stack traces (crucial for debugging), and it incurs one extra microtask tick when returning a native Promise—though V8 optimizes Promise resolution heavily. Modern ESLint rules recommend `return await` inside `try/catch` (required for correctness) and often allow it everywhere for stack traces."

### Trap Chain 3: `Object.groupBy` Prototype Trap
- **Initial Q:** "Refactor this `reduce` grouping function to modern ES2024 JS."
- **Trap Follow-Up 1:** "Great, you used `Object.groupBy`. Now check if group `'admin'` exists using `grouped.hasOwnProperty('admin')`."
- **Trap Follow-Up 2:** "Why did that throw `TypeError: grouped.hasOwnProperty is not a function`? And what if a user's role is literally `'__proto__'`?"
- **Winning Answer:**
  > "`Object.groupBy` intentionally creates a **null-prototype object** (`Object.create(null)`) specifically so user-controlled keys like `'__proto__'`, `'constructor'`, or `'toString'` cannot trigger prototype pollution or collide with `Object.prototype` methods. Because it has no prototype, `grouped.hasOwnProperty` is `undefined`. Use `Object.hasOwn(grouped, 'admin')` or switch to `Map.groupBy` (with `grouped.has('admin')`)."

### Trap Chain 4: `Array.fromAsync` Concurrency Bug
- **Initial Q:** "You have 100 user IDs. Does `await Array.fromAsync(ids, id => fetchUser(id))` fetch them in parallel?"
- **Trap Follow-Up 1:** "If each fetch takes 100ms, roughly how long does `Array.fromAsync` take?"
- **Trap Follow-Up 2:** "How would you run them with max concurrency of 5?"
- **Winning Answer:**
  > "`Array.fromAsync` awaits **sequentially**, so 100 × 100ms ≈ **10 seconds**, NOT 100ms. For unbounded parallelism, use `Promise.all(ids.map(fetchUser))`. For bounded concurrency of 5 (to avoid rate limits/exhausting sockets), use a semaphore / worker pool pattern (e.g., 5 async workers pulling from a shared index cursor or `p-limit(5)`)."

### Trap Chain 5: `finally` Block Overriding Rejections
- **Initial Q:** "What does `foo()` resolve or reject to?"
  ```js
  async function foo() {
    try {
      throw new Error("boom");
    } finally {
      return "ok";
    }
  }
  ```
- **Trap Follow-Up 1:** "Okay, it resolves to `'ok'`. What if `finally` throws `new Error('cleanup')` instead?"
- **Trap Follow-Up 2:** "How does ES2025 `using` solve the lost-error problem compared to `try/finally`?"
- **Winning Answer:**
  > "An explicit `return` or `throw` inside `finally` **silently discards** the pending abrupt completion (`Error('boom')`) from `try`. So `return 'ok'` swallows the crash completely, and `throw Error('cleanup')` erases `'boom'` from logs. With `using` / `DisposableStack`, JS chains both errors into a `SuppressedError` (`.error = cleanupError`, `.suppressed = originalError`), preserving the root cause for observability."

### Trap Chain 6: Microtask Starvation & `queueMicrotask` vs `setTimeout(0)` vs `requestAnimationFrame`
- **Initial Q:** "If a recursive function schedules itself with `queueMicrotask(fn)`, what happens to clicks and rendering?"
- **Trap Follow-Up 1:** "Wait—doesn't Node.js `process.nextTick` behave identically to `queueMicrotask`?"
- **Trap Follow-Up 2:** "How do you yield cleanly to the browser's renderer / input queue in 2025–2026?"
- **Winning Answer:**
  > "Recursive `queueMicrotask` **starves the entire event loop**: the browser must drain the *entire* microtask queue before rendering or handling input events, so the tab freezes permanently. In Node.js, `process.nextTick` has an even higher-priority queue that drains **before** Promise microtasks. To yield cleanly in browsers, use `await scheduler.yield()` (where supported, with priority inheritance) falling back to `await new Promise(r => setTimeout(r, 0))`—never `queueMicrotask` or `Promise.resolve()`."

---

## 4. Leveling / Bar-Raiser Rubric (Mid vs Senior vs Staff)

| Dimension | Mid-Level (L4) | Senior (L5) | Staff / Principal (L6+) |
| --- | --- | --- | --- |
| **ES2024–2025 Features** | Knows syntax for `Object.groupBy`, `Promise.withResolvers`, Set methods. | Picks the right primitive automatically and calls out traps (null prototype, sequential `Array.fromAsync`, single-use `Iterator`). | Evaluates browser/Node compat matrix, polyfill bundle cost, GC implications, and establishes team idioms/lint rules (`no-restricted-syntax`, ESLint). |
| **Async / Cancellation** | Uses `async/await` and `Promise.all`; knows `AbortController` exists. | Threading `AbortSignal.any` + `timeout` across fetch/listeners/retries; distinguishes `TimeoutError` vs `AbortError`; prevents unhandled rejections. | Designs cancellation hierarchies, backpressure contracts, and idempotent retry budgets across distributed UI ↔ API ↔ Stream boundaries. |
| **Streams & Memory** | Reads full `await res.json()` / `fs.readFile`. | Uses `ReadableStream` / `TransformStream` with chunk-boundary buffering, lock release, and `cancel()`. | Diagnoses `tee()` memory spikes, tunes `highWaterMark`, bridges Web ↔ Node streams cleanly, and instruments heap/GC pause metrics in prod. |
| **Runtime & Event Loop** | Explains Call Stack → Microtask → Macrotask order. | Explains Node `libuv` phases (`nextTick` > Promise), cross-realm `Error.isError`, and V8 deopt/IC basics. | Traces real production jank/OOMs with flamegraphs/heap snapshots, schedules heavy work via `scheduler.yield()` / Web Workers, and prevents starvation systematically. |
| **Error Semantics** | Uses `try/catch` and `instanceof Error`. | Handles `finally` swallowing, `SuppressedError`, `AggregateError`, and `Error` `{ cause }` chaining. | Standardizes cross-realm error serialization, structured telemetry contracts, and graceful degradation policies across services. |

---

## 5. Night-Before-Interview Rapid-Fire Flashcards (20 Crisp Q→A Pairs)

1. **Q:** What prototype does `Object.groupBy()` return? **A:** `null` (`Object.create(null)`). Use `Object.hasOwn(obj, k)`, not `obj.hasOwnProperty(k)`.
2. **Q:** `Array.fromAsync([p1, p2])` — concurrent or sequential? **A:** **Sequential.** Use `Promise.all` for concurrent execution.
3. **Q:** Name the 7 ES2025 Set methods. **A:** `union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf`, `isDisjointFrom`.
4. **Q:** Time complexity of `a.intersection(b)`? **A:** O(min(|a|, |b|)) — it iterates the smaller set.
5. **Q:** What does `Error.isError(x)` fix over `x instanceof Error`? **A:** Cross-realm checks (iframes, Node `vm`, workers) by reading the internal `[[ErrorData]]` slot.
6. **Q:** What error `name` does `AbortSignal.timeout(500)` abort with? **A:** `DOMException` with `name === "TimeoutError"` (NOT `"AbortError"`).
7. **Q:** In `using a = ...; using b = ...;`, which disposes first? **A:** `b`, then `a` (LIFO / reverse declaration order).
8. **Q:** What error type is thrown when both a block body and `Symbol.dispose` throw? **A:** `SuppressedError` (`.error` = disposal error, `.suppressed` = original body error).
9. **Q:** Are ES2025 `Iterator` helpers reusable? **A:** No — they are **single-use** and **lazy**.
10. **Q:** What does `Promise.try(fn)` do that `Promise.resolve().then(fn)` doesn't? **A:** Runs `fn` **synchronously** while still turning sync throws into a rejected Promise.
11. **Q:** Why can `stream.tee()` cause OOM? **A:** If one branch reads slowly or stalls, the stream buffers unread chunks for it indefinitely.
12. **Q:** In Node.js, which drains first between event loop phases: `process.nextTick` or Promises? **A:** `process.nextTick` drains **first**, then Promise microtasks.
13. **Q:** What happens to `return fn()` inside `try { ... } catch` in an `async` function? **A:** `catch` is **skipped** on rejection; you need `return await fn()`.
14. **Q:** Why does `Promise.withResolvers()` need care with sync throws? **A:** Code outside `new Promise(...)` executor doesn't auto-reject; wrap in `try/catch` and call `reject(err)`.
15. **Q:** Does `Object.groupBy` work on a `Set` or generator? **A:** Yes — it accepts any **iterable**, not just Arrays.
16. **Q:** What does `Map.groupBy` use for key equality? **A:** `SameValueZero` (`NaN === NaN`, objects by reference).
17. **Q:** How do you yield to the browser renderer without getting starved? **A:** `await scheduler.yield()` (or `setTimeout(r, 0)` fallback), never `queueMicrotask`.
18. **Q:** What happens in Node 15+ if a Promise rejects with no handler attached by end of turn? **A:** Process crashes (`unhandledRejection` throws by default).
19. **Q:** What is `RegExp.escape()` (ES2025)? **A:** Built-in helper that safely escapes strings for literal matching in RegExp, including character classes and `v` flag sets.
20. **Q:** What must you call if you break early out of reading a `ReadableStream`? **A:** `reader.cancel()` (to stop upstream) or `reader.releaseLock()` (if reusing the stream).

---

## 6. Output-Prediction Puzzles & Production Patterns (2025–2026)

### 6.1 Six Modern Output-Prediction Puzzles

#### Puzzle 1: Lazy `Iterator` Helpers Interleaving Order
```js
const logs = [];
const result = [1, 2, 3, 4, 5]
  .values()
  .map((x) => {
    logs.push(`map:${x}`);
    return x * 10;
  })
  .filter((x) => {
    logs.push(`filter:${x}`);
    return x >= 20;
  })
  .take(2)
  .toArray();

console.log(result);
console.log(logs);
```
**Answer:**
- `result` → `[20, 30]`
- `logs` → `["map:1", "filter:10", "map:2", "filter:20", "map:3", "filter:30"]`
- **Why:** Unlike `[...].map().filter().slice(0, 2)` (which processes all 5 elements in `map`, then all 5 in `filter`), ES2025 `Iterator` helpers are **pull-based and lazy**. Elements `4` and `5` are **never touched** because `.take(2)` stops pulling immediately after `30` passes `filter`.

#### Puzzle 2: `Promise.try` vs `Promise.resolve().then()` Microtask Timing
```js
console.log("1");
Promise.resolve().then(() => console.log("2"));
Promise.try(() => {
  console.log("3");
  return "4";
}).then((v) => console.log(v));
console.log("5");
```
**Answer:** `1`, `3`, `5`, `2`, `4`
- **Why:** `Promise.try(fn)` invokes `fn` **synchronously** (logging `"3"` right away) and wraps its return value (or sync throw) into a settled Promise. The `.then()` callbacks still execute in FIFO microtask order (`"2"` before `"4"`).

#### Puzzle 3: `Object.groupBy` With Key Collisions & Prototype Keys
```js
const items = [
  { k: 1, v: "num" },
  { k: "1", v: "str" },
  { k: "__proto__", v: "safe" },
  { k: "toString", v: "method" },
];
const grouped = Object.groupBy(items, (i) => i.k);
console.log(Object.keys(grouped).length);
console.log(Object.getPrototypeOf(grouped));
console.log(grouped.hasOwnProperty);
console.log(Object.hasOwn(grouped, "__proto__"));
```
**Answer:**
- `3` (`1` and `"1"` both coerce via `ToPropertyKey` to `"1"`!)
- `null`
- `undefined`
- `true` (safe own property—does **not** mutate `Object.prototype`!)

#### Puzzle 4: `Set.prototype.intersection` With Non-Set Set-Like Object
```js
const calls = [];
const big = new Set([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);
const smallLike = {
  size: 2,
  has(x) {
    calls.push(`has:${x}`);
    return x === 2 || x === 9;
  },
  *keys() {
    calls.push("keys:2"); yield 2;
    calls.push("keys:9"); yield 9;
  },
};
console.log([...big.intersection(smallLike)]);
console.log(calls);
```
**Answer:** `[2, 9]` and `["keys:2", "keys:9"]`
- **Why:** `big.size` (10) > `smallLike.size` (2), so the spec iterates the **smaller** collection (`smallLike.keys()`) and probes `big.has(...)` internally—never calling `smallLike.has()`!

#### Puzzle 5: `AbortSignal.any` Reason Propagation
```js
const user = new AbortController();
const timeout = AbortSignal.timeout(10);
const combined = AbortSignal.any([user.signal, timeout]);

setTimeout(() => user.abort(new Error("user clicked cancel")), 50);
combined.addEventListener("abort", () => {
  console.log(combined.reason.name, combined.reason.message);
});
```
**Answer:** `TimeoutError` (with engine message like `"signal timed out"`).
- **Why:** First signal to abort wins (`timeout` fires at 10ms, before `user` at 50ms). Note that `timeout`'s reason is a `DOMException` with `name === "TimeoutError"`, not `"AbortError"`.

#### Puzzle 6: `Array.fromAsync` Mapping Sync vs Async
```js
const p = Promise.reject(new Error("fast fail"));
const arr = [new Promise((r) => setTimeout(() => r(1), 50)), p];
const out = await Array.fromAsync(arr).catch((e) => e.message);
console.log(out);
```
**Answer:** In strict environments (Node 15+ / browsers), `p` triggers an **`unhandledRejection`** *before* `Array.fromAsync` finishes waiting 50ms for index `0`! `Array.fromAsync` awaits sequentially, so it doesn't attach a rejection handler to index `1` until index `0` resolves. Use `Promise.all(arr)` instead.

---

### 6.2 Three Copy-Ready Production Patterns

#### Pattern A: Bounded-Concurrency Async Pool With `AbortSignal`
```js
async function mapWithConcurrency(items, limit, fn, { signal } = {}) {
  if (limit < 1) throw new RangeError("limit must be >= 1");
  const results = new Array(items.length);
  let nextIndex = 0;

  // Linked controller lets first worker failure cancel all sibling workers
  const poolCtrl = new AbortController();
  const combinedSignal = signal
    ? AbortSignal.any([signal, poolCtrl.signal])
    : poolCtrl.signal;

  async function worker() {
    while (nextIndex < items.length) {
      combinedSignal.throwIfAborted();
      const idx = nextIndex++;
      try {
        results[idx] = await fn(items[idx], idx, combinedSignal);
      } catch (err) {
        poolCtrl.abort(err);
        throw err;
      }
    }
  }

  const count = Math.min(limit, items.length);
  await Promise.all(Array.from({ length: count }, worker));
  return results;
}
```
> **Why interviewers love this:** Cleanly handles result ordering (`results[idx]`), zero-item edge case (`Math.min(limit, items.length)`), fail-fast sibling cancellation via `AbortSignal.any`, and `signal.throwIfAborted()`.

#### Pattern B: Chunk-Boundary-Safe NDJSON `TransformStream`
```js
function createNDJSONStream() {
  let remainder = "";
  return new TransformStream({
    transform(chunk, controller) {
      const combined = remainder + chunk;
      const lines = combined.split("\n");
      remainder = lines.pop() ?? ""; // Hold partial trailing line
      for (const line of lines) {
        if (line.trim()) controller.enqueue(JSON.parse(line));
      }
    },
    flush(controller) {
      if (remainder.trim()) controller.enqueue(JSON.parse(remainder));
      remainder = "";
    },
  });
}

// Usage:
// const stream = res.body.pipeThrough(new TextDecoderStream()).pipeThrough(createNDJSONStream());
```
> **Why interviewers love this:** Fixes the #1 real-world streaming bug where a multi-byte UTF-8 character or JSON line splits across TCP packets (`TextDecoderStream` handles UTF-8 boundaries; `remainder` + `flush()` handles newline boundaries).

#### Pattern C: Timeout-Safe RPC Correlation Map (`Promise.withResolvers` + `using`)
```js
class RpcClient {
  #pending = new Map();

  request(id, sendFrame, timeoutMs = 5000) {
    const { promise, resolve, reject } = Promise.withResolvers();
    const timer = setTimeout(() => {
      this.#pending.delete(id);
      reject(new DOMException(`RPC ${id} timed out`, "TimeoutError"));
    }, timeoutMs);

    this.#pending.set(id, { resolve, reject, timer });

    try {
      sendFrame({ id });
    } catch (err) {
      clearTimeout(timer);
      this.#pending.delete(id);
      reject(err); // Prevent escape of sync throws outside Promise executor!
    }
    return promise;
  }

  handleMessage({ id, payload, error }) {
    const entry = this.#pending.get(id);
    if (!entry) return; // Late response after timeout — safely ignored
    clearTimeout(entry.timer);
    this.#pending.delete(id);
    if (error) entry.reject(error);
    else entry.resolve(payload);
  }
}
```
> **Why interviewers love this:** Combines `Promise.withResolvers()`, `try/catch` around synchronous send (the #1 `withResolvers` trap), `TimeoutError` parity with `AbortSignal.timeout`, and deterministic map cleanup to prevent memory leaks on late/dropped responses.

---

### 6.3 Quick Compatibility & Runtime Matrix (2025–2026)

| Feature | Node.js | Modern Browsers (Chrome/Edge/Safari/Firefox) | Fallback / Polyfill Advice |
| --- | --- | --- | --- |
| `Object.groupBy` / `Map.groupBy` | 21+ | All major (Baseline 2024) | 5-line `for..of` helper with `Object.create(null)` |
| `Promise.withResolvers` | 22+ | All major (Baseline 2024) | 4-line helper; watch TS types (`@types/node`) |
| Set methods (`union`, `difference`, etc.) | 22+ | All major (Baseline 2025) | Small helper or `core-js` if targeting older Safari |
| `Array.fromAsync` | 22+ | All major | `for await (const x of iter) out.push(x)` |
| `Iterator` helpers | 22+ | Chrome 122+, FF 131+, Safari 18.4+ | Generator helper or `core-js` iterator helpers |
| `AbortSignal.any` / `timeout` | 20.3+ / 17.3+ | All major (Baseline 2024) | Manual `AbortController` + `setTimeout` + `{ once: true }` |
| `Error.isError` | 24+ | Safari 18.2+, FF 138+, Chrome 134+ | Guarded fallback checking `val instanceof Error` |
| `using` / `await using` | Flag / 24+ | Chrome 134+, FF 141+ (rolling) | Transpile via TS 5.2+ / Babel (`@babel/plugin-transform-explicit-resource-management`) |
| `scheduler.yield()` | N/A (Browser) | Chrome 129+ | `setTimeout(r, 0)` fallback |

---

## Appendix: Drills, Mistakes & Night-Before Revision

> Note: pitfalls, puzzles, and flashcards already exist above; timed drills and a tick-box checklist were missing. This appendix adds those plus weak-vs-strong contrasts and hidden-answer recall.

### Common Mistakes: Weak vs Strong

| # | Weak answer / move | Strong answer / move | Why it matters |
|---|---|---|---|
| 1 | "`var`, `let`, `const` are basically the same." | Scope, hoisting, TDZ, and reassignment vs mutation explained with an example. | Foundational; errors here fail screens. |
| 2 | "JavaScript is single-threaded so async is fake." | Event loop, call stack, microtask vs macrotask queues, rendering steps. | The most-asked JS internals question. |
| 3 | Using `==` casually. | `===` by default; know the coercion table well enough to predict traps. | Coercion bugs are silent and embarrassing. |
| 4 | Losing `this` in callbacks and patching randomly. | Explain call-site binding, arrow lexical `this`, bind/call/apply deliberately. | Daily production bug source. |
| 5 | Mutating state/props and wondering why UI is stale. | Immutable updates, reference equality reasoning, structured sharing. | Core to React and predictable code. |
| 6 | `async/await` without error handling or cancellation. | try/catch, AbortController, timeout races, unhandled rejection hygiene. | Real apps fail at network boundaries. |
| 7 | Sequential awaits for independent calls. | Parallelize with Promise.all/allSettled; know fail-fast vs settle semantics. | Easy latency win interviewers test for. |
| 8 | Debounce/throttle confused or hand-waved. | Implement both, state leading/trailing behaviour and use cases. | Machine-coding staple. |
| 9 | Deep clone via JSON everywhere. | Know what JSON drops (functions, undefined, Date, Map, cycles); use structuredClone where apt. | Data-loss bug in disguise. |
| 10 | Memory leaks ignored: listeners, timers, closures. | Cleanup discipline, WeakMap/WeakRef awareness, detached DOM checks. | Long-lived SPAs die by leaks. |

### Timed Practice Drills

**Drill 1 — Output prediction set (12 minutes).** Ten snippets: hoisting, TDZ, closures in loops, microtask ordering, `this` binding. *Pass:* 8/10 with rule stated aloud for each miss.

**Drill 2 — Debounce + throttle (15 minutes).** Implement both from scratch with leading/trailing options discussed. *Pass:* timer cleanup correct, `this`/args preserved, one test case each spoken.

**Drill 3 — Promise utilities (20 minutes).** Implement `Promise.all` polyfill and a concurrency limiter. *Pass:* order preserved, rejection propagates, limiter never exceeds N and handles errors.

**Drill 4 — Event loop narration (8 minutes).** Given mixed setTimeout/Promise/await code, narrate queue order step by step. *Pass:* microtasks drained before next macrotask, await-as-microtask explained.

**Drill 5 — Closure machine round (20 minutes).** Build a memoize function with cache key strategy and a once/counter module. *Pass:* cache invalidation limits named, WeakMap option discussed, edge cases tested.

### Night-Before Revision Checklist

- [ ] I can explain scope, hoisting, TDZ, and closures with examples.
- [ ] I can narrate the event loop: stack, microtasks, macrotasks, rendering.
- [ ] I know `this` binding rules and arrow-function differences.
- [ ] I can implement debounce, throttle, memoize, and a Promise.all polyfill.
- [ ] I know prototype chain and class syntax as sugar over it.
- [ ] I can contrast Map/Set/WeakMap and when each fits.
- [ ] I handle async errors, cancellation, and parallel fetching correctly.
- [ ] I know coercion traps and use strict equality by default.
- [ ] I can spot leaks: listeners, timers, retained closures.
- [ ] I have one production JS bug story with root cause and fix.

### Active Recall Questions

1. What is the temporal dead zone?
<details><summary>Answer</summary>The period where let/const bindings exist but accessing them throws, before declaration executes.</details>

2. Microtasks vs macrotasks order?
<details><summary>Answer</summary>After each task, the microtask queue drains fully before the next macrotask (e.g. setTimeout) runs.</details>

3. Why do closures in a `var` loop share the variable?
<details><summary>Answer</summary>var is function-scoped: one binding shared by all iterations; let creates a per-iteration binding.</details>

4. Arrow function `this`?
<details><summary>Answer</summary>Lexically inherited from the enclosing scope; cannot be rebound with call/apply/bind.</details>

5. Promise.all vs allSettled?
<details><summary>Answer</summary>all rejects fast on first failure; allSettled waits for every outcome with status objects.</details>

6. What does structuredClone handle that JSON does not?
<details><summary>Answer</summary>Cycles, Date, Map, Set, ArrayBuffer and more; still not functions or DOM nodes.</details>

7. Prototype chain lookup in one line?
<details><summary>Answer</summary>Missing properties are searched up the chain until null; assignment creates an own property shadowing inherited ones.</details>

8. Debounce vs throttle use cases?
<details><summary>Answer</summary>Debounce waits for quiet (search input); throttle caps rate (scroll/resize handlers).</details>

9. Why is `typeof null` "object"?
<details><summary>Answer</summary>A historical bug from the first implementation, kept for compatibility.</details>

10. Map vs plain object as dictionary?
<details><summary>Answer</summary>Map: any key type, insertion order, size, no prototype pollution; object: string/symbol keys, JSON-friendly.</details>

11. How do you cancel a fetch?
<details><summary>Answer</summary>AbortController signal passed to fetch; abort on unmount/new request; handle AbortError separately.</details>

12. Event delegation why?
<details><summary>Answer</summary>One listener on a parent handles dynamic children via bubbling; less memory, simpler cleanup.</details>

13. What makes a function pure, and why care?
<details><summary>Answer</summary>Same inputs, same output, no side effects; enables memoization, testing, and safe refactoring.</details>

14. `Object.freeze` limits?
<details><summary>Answer</summary>Shallow only: nested objects remain mutable unless frozen recursively.</details>

15. First checks for a janky page?
<details><summary>Answer</summary>Long tasks on main thread, layout thrash, oversized bundles, unthrottled scroll handlers.</details>

### Worked Example & Self-Scoring

**Worked example — "Search results sometimes show the previous query's data."** Weak path: add a longer debounce and hope the race disappears. Strong path: name the race precisely — requests resolve out of order, and the last to arrive wins instead of the last sent. Fix it in layers: debounce to reduce request volume, AbortController to cancel superseded fetches, and a monotonically increasing request id so any stale response that still arrives is ignored. Then handle the surrounding states: keep previous results visible with a subtle loading indicator instead of flashing empty, show a real error state with retry, and announce result counts to screen readers. Test it by simulating slow-then-fast responses, not just the happy path. This one bug exercises half the JavaScript interview: closures capturing the request id, async ordering, cancellation, state modelling, and accessibility. The same layered thinking fixes double-submits (disable plus idempotency), stale closures in timers (refs or functional updates), and memory leaks (cleanup of listeners and subscriptions). When you practise, narrate the failure first, then the fix — interviewers award the diagnosis as much as the code, and a candidate who can reproduce a race on demand sounds like someone who has actually shipped and debugged real interfaces.

**Self-scoring rubric (score each drill 0–2).** Correctness including edge cases; rule stated aloud for every prediction; complexity and memory considered; failure modes named (races, leaks, stale closures); cleanup and accessibility not forgotten. Totals: 8–10 interview-ready, 5–7 repeat tomorrow timed, below 5 re-read the chapter section then retry closed-book. Keep a dated score table; output-prediction accuracy climbing from 5/10 to 9/10 is the clearest proof the drills are working. Final evening: re-run only sub-8 drills, then stop and sleep.

**Final ten-minute routine.** Close the book. Say the five drill titles aloud and, for each, one sentence on what a passing attempt looks like. Then answer three recall questions chosen at random, speaking full sentences as if to an interviewer, and check the hidden answers only afterwards. Write down the single weakest topic you noticed and make it tomorrow's first drill — one named weakness, not a vague feeling. Prepare your opening self-introduction in two versions, sixty seconds and three minutes, using only facts you can defend under follow-up questions. Lay out practicalities: link, charger, water, notebook. Then stop. The last hour before sleep consolidates memory better than one more anxious re-read, and a rested candidate who reasons calmly outperforms an exhausted candidate who memorized one extra fact. Trust the score table: it shows what is ready and what is next, which is exactly the information anxiety tries to hide.
