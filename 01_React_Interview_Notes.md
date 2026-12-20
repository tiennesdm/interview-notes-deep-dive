# React Interview Preparation Notes (Basic → Staff/Architect)

**Target Roles:** Frontend Engineer, Senior React Engineer, Full-Stack Engineer (React/TS), Staff/Principal UI Engineer  
**Difficulty Progression:** `Basic → Intermediate → Advanced → Staff/Architect`  
**Scope:** React 18 & React 19 (Fiber, Concurrent Rendering, Hooks, Compiler, Server Components, Server Actions, `use`, `useOptimistic`, `useActionState`, Architecture & Debugging)

---

## Table of Contents

1. [Section 1: Fundamentals (Basic)](#section-1-fundamentals-basic)
2. [Section 2: Core Mechanics & Intermediate Concepts](#section-2-core-mechanics--intermediate-concepts)
3. [Section 3: Advanced & Production Patterns (React 18/19)](#section-3-advanced--production-patterns-react-1819)
4. [Section 4: Architecture Diagram](#section-4-architecture-diagram)
5. [Section 5: Top 22 Interview Questions & Deep Answers](#section-5-top-22-interview-questions--deep-answers)
6. [Section 6: Common Pitfalls & Anti-Patterns](#section-6-common-pitfalls--anti-patterns)
7. [Section 7: 2-Minute Quick Revision Cheat Sheet](#section-7-2-minute-quick-revision-cheat-sheet)

---

## Section 1: Fundamentals (Basic)

### 1.1 The Core Mental Model: `UI = f(state)`
React is a declarative UI library. Instead of imperatively mutating DOM nodes (`document.getElementById().innerText = ...`), you describe *what* the UI should look like for a given state and props. React calculates the minimal set of DOM mutations required to bring the screen in sync.

- **One-way data flow:** State flows down via `props`; events bubble up via callback functions.
- **Pure render contract:** During rendering, components should be pure functions of props and state (no mutations of external variables, no network calls, no subscriptions directly in the render body).
- **Composition over inheritance:** Build complex UIs by composing small components with `children` and specialized props.

### 1.2 JSX, React Elements, and Components
JSX is syntactic sugar compiled (via the automatic JSX runtime `react/jsx-runtime`) into `jsx()` / `jsxs()` calls that return plain immutable JS objects called **React Elements**.

```tsx
// What you write:
const element = <Button variant="primary">Save</Button>;

// Compiled output (automatic runtime):
import { jsx as _jsx } from "react/jsx-runtime";
const element = _jsx(Button, { variant: "primary", children: "Save" });

// Plain object shape (simplified):
// { $$typeof: Symbol(react.element), type: Button, key: null, props: { variant: "primary", children: "Save" } }
```

> Why `$$typeof: Symbol(react.element)`? It protects against JSON-injection XSS attacks. JSON cannot serialize a `Symbol`, so React refuses to render an object received from an API as a React element.

### 1.3 Props vs State vs Refs
| Concept | Owner | Mutable? | Triggers Re-render on Change? | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Props** | Parent component | Read-only in child | Yes (when parent passes new value) | Configuring child components, data flow |
| **State (`useState`/`useReducer`)** | Current component | Immutable update via setter | Yes (if `!Object.is(prev, next)`) | Data that affects rendered UI |
| **Ref (`useRef`)** | Current component | Mutable (`.current`) | No | DOM node handles, timer IDs, previous values |

### 1.4 Essential Hooks Primer
```tsx
import { useState, useEffect, useRef, useReducer } from "react";

function Counter({ initial = 0 }: { initial?: number }) {
  const [count, setCount] = useState(initial);
  const rendersRef = useRef(0);
  rendersRef.current += 1;

  // Functional update avoids stale closure issues when batching
  const incrementTwice = () => {
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
  };

  useEffect(() => {
    const id = setInterval(() => setCount((c) => c + 1), 1000);
    return () => clearInterval(id); // Cleanup runs before next effect and unmount
  }, []);

  return (
    <button onClick={incrementTwice}>
      Count: {count} (renders: {rendersRef.current})
    </button>
  );
}
```

### 1.5 Conditional Rendering, Lists & Keys
Keys give elements a **stable identity** across renders so React preserves component state and DOM nodes during reordering, insertion, or deletion.

```tsx
// Good: stable unique ID from data
{users.map((user) => (
  <UserRow key={user.id} user={user} />
))}
```

Never use array index as `key` when the list can be reordered, filtered, or prepended—React will associate existing state (e.g., input focus, checkbox state) with the wrong item. Also remember: `{count && <Badge />}` renders `"0"` in the DOM when `count === 0`; prefer `{count > 0 && <Badge />}`.

### 1.6 Controlled vs Uncontrolled Components
- **Controlled:** Form input value is driven by React state (`value={val} onChange={(e) => setVal(e.target.value)}`). Single source of truth, easy validation/formatting, re-renders on every keystroke.
- **Uncontrolled:** DOM owns the value; read via `ref` or `FormData` on submit (`defaultValue="..."`). Less boilerplate, great for simple forms, file inputs (`<input type="file" />` is *always* uncontrolled), and React 19 Server Actions.

---

## Section 2: Core Mechanics & Intermediate Concepts

### 2.1 Reconciliation & React Fiber
React uses a heuristic O(n) diffing algorithm (Reconciliation) based on two assumptions:
1. Two elements of **different types** produce different trees (React unmounts the old subtree and mounts a fresh one, destroying all state).
2. The developer hints at stable children across renders using the `key` prop.

**Fiber Architecture** (introduced in React 16) replaced the synchronous recursive stack reconciler with an interruptible linked-list tree of **Fiber nodes**. Each fiber represents a unit of work containing `type`, `key`, `child`, `sibling`, `return` (parent), `pendingProps`, `memoizedProps`, `memoizedState` (linked list of hooks!), and `lanes` (priority bitmask).

**Double buffering:** React maintains two trees:
- `current` tree (what is currently on screen)
- `workInProgress` tree (being built during render)
After the render phase finishes, React atomically swaps the root pointer (`root.current = workInProgress`) during the commit phase.

### 2.2 Render Phase vs Commit Phase
| Phase | Characteristics | Can Be Paused / Aborted? | What Happens |
| :--- | :--- | :--- | :--- |
| **Render (Reconciliation)** | Pure, async in Concurrent React | **Yes** | Calls component functions, diffs fibers, computes effect flags |
| **Commit** | Synchronous, uninterruptible | **No** | (1) *Before mutation* (snapshots), (2) *Mutation* (DOM inserts/updates/deletes), (3) *Layout* (`useLayoutEffect`, ref attachments), then asynchronously schedules *Passive* (`useEffect`) |

> **Key insight:** A component **re-rendering** does NOT mean the **DOM updated**. React may re-run your function, diff the output, see no changes, and skip DOM mutations entirely.

### 2.3 How Hooks Work Internally
Hooks are stored as a **singly linked list** on the fiber's `memoizedState`. React matches hooks across renders strictly by **call order**, not by name.
- That is the exact reason for the **Rules of Hooks**: never call hooks inside loops, conditions, or nested functions. A skipped hook shifts every subsequent node in the linked list and corrupts state.
- `useEffect` and `useLayoutEffect` share the same storage mechanism, differing only in when the commit phase flushes them.

### 2.4 `useEffect` vs `useLayoutEffect` vs `useInsertionEffect`
| Hook | Timing | Blocks Browser Paint? | Primary Use Case |
| :--- | :--- | :--- | :--- |
| `useInsertionEffect` | Before DOM mutations | Yes | CSS-in-JS libraries injecting `<style>` tags |
| `useLayoutEffect` | After DOM mutations, **before** paint | Yes | Measuring DOM (`getBoundingClientRect`), preventing flicker |
| `useEffect` | After browser paints (asynchronous) | No | Data fetching, subscriptions, logging, timers, DOM sync |

### 2.5 Automatic Batching & `Object.is`
In React 18+, **automatic batching** groups multiple state updates into a single re-render not just inside React event handlers, but also inside `setTimeout`, `Promise.then`, and native DOM event listeners.
- Opt out when strictly needed with `flushSync(() => setState(x))` (rare, synchronous DOM measurement before browser repaint).
- React bails out of re-rendering when `Object.is(prevState, nextState)` is `true` (note: `Object.is(NaN, NaN)` is `true`, and `Object.is(+0, -0)` is `false`).

### 2.6 Synthetic Events & Event Delegation
Since React 17, React attaches event listeners to the **root DOM container** (`createRoot(el)`), not `document`. This enables multiple React versions on one page and cleaner micro-frontend isolation. React wraps native events in a `SyntheticEvent` to normalize cross-browser behavior (e.g., `e.nativeEvent` gives the raw event). Note: React 17+ removed event pooling.

### 2.7 Memoization Tools Compared
| API | Memoizes | Use When | Watch Out For |
| :--- | :--- | :--- | :--- |
| `React.memo(Comp)` | Rendered output (shallow props compare) | Expensive child re-rendering with identical props | Useless if parent passes fresh inline `{}`/`[]`/`() => {}` every render |
| `useMemo(() => val, deps)` | Computed value / reference | Heavy calculation OR referential stability for memoized child/effect dep | Has allocation + comparison overhead; don't wrap trivial math |
| `useCallback(fn, deps)` | Function reference | Passing callback to `React.memo` child or `useEffect` deps | Does NOT prevent re-creating the closure inside JS; only stabilizes the returned reference |

### 2.8 Context API Performance Behavior
When a Context `Provider`'s `value` reference changes (`Object.is`), **every** consumer calling `useContext(Ctx)` re-renders—even if wrapped in `React.memo`, and even if it only reads an unchanged property of that object.
- **Mitigations:** Split contexts (e.g., `StateContext` vs `DispatchContext`), memoize the provider value, lift non-changing subtrees via `children`, or use an external store with selectors (`useSyncExternalStore`, Zustand, Redux Toolkit).

### 2.9 Error Boundaries & Portals
- **Error Boundaries** catch errors thrown during rendering, lifecycle methods, and constructors of child trees. They must still be class components implementing `getDerivedStateFromError` and/or `componentDidCatch` (or use `react-error-boundary`). They do **not** catch errors in event handlers, async code (`setTimeout`/promises), SSR, or inside the boundary itself.
- **Portals** (`createPortal(child, domNode)`) render a component into a different DOM node (e.g., `document.body` for modals/tooltips to escape `overflow: hidden` or `z-index` stacking contexts), while keeping the element inside the **React tree** (so Context and synthetic event bubbling still follow React's hierarchy!).

---

## Section 3: Advanced & Production Patterns (React 18/19)

### 3.1 Concurrent Features & Lanes
React's **Lanes** model assigns bitmask priorities to updates:
- **Sync / Discrete** (clicks, keypresses) — highest priority.
- **Continuous** (scroll, drag).
- **Transition** (`startTransition` / `useTransition`) — interruptible, low priority.
- **Idle / Offscreen** — lowest priority.

```tsx
const [isPending, startTransition] = useTransition();

const handleSearch = (nextQuery: string) => {
  setQuery(nextQuery); // Urgent: keeps input responsive at 60fps
  startTransition(() => {
    setFilteredList(filterHugeDataset(nextQuery)); // Non-urgent: interruptible
  });
};
```

- `useDeferredValue(value)`: Used when you don't control the state setter (e.g., a prop received from a parent) and want a lagging copy of the value to avoid blocking urgent UI updates.

### 3.2 React 19 Headline Features
1. **`use(resource)`:** Reads a Promise (integrates with `<Suspense>`) or a Context. Uniquely, `use()` **can be called conditionally** inside `if` blocks and loops!
   ```tsx
   function Comments({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
     const comments = use(commentsPromise); // Suspends until resolved; errors bubble to ErrorBoundary
     return comments.map((c) => <p key={c.id}>{c.text}</p>);
   }
   ```
2. **Actions & `useActionState`:** First-class async form handling with built-in pending state and progressive enhancement:
   ```tsx
   const [state, submitAction, isPending] = useActionState(
     async (prevState: { error?: string }, formData: FormData) => {
       const res = await updateProfile(formData);
       return res.ok ? { error: undefined } : { error: res.message };
     },
     {}
   );
   return (
     <form action={submitAction}>
       <input name="displayName" required />
       <button disabled={isPending}>{isPending ? "Saving..." : "Save"}</button>
       {state.error && <p role="alert">{state.error}</p>}
     </form>
   );
   ```
3. **`useOptimistic`:** Immediately shows predicted UI while an async mutation is in flight, automatically reverting if the action throws or finishes:
   ```tsx
   const [optimisticLikes, addOptimisticLike] = useOptimistic(
     likes,
     (current, delta: number) => current + delta
   );
   async function onLike() {
     addOptimisticLike(1);
     await toggleLikeOnServer();
   }
   ```
4. **`useFormStatus`:** Lets nested submit buttons read the parent `<form>`'s `pending` status without prop drilling.
5. **No more `forwardRef`:** In React 19, `ref` is passed as a regular prop to function components, and ref callbacks can return a **cleanup function**.
6. **React Compiler (React Forget):** Build-time Babel/SWC compiler that analyzes JS data flow and automatically inserts fine-grained memoization equivalent to `React.memo`, `useMemo`, and `useCallback`, drastically reducing manual optimization noise.

### 3.3 React Server Components (RSC) vs SSR
A common senior-level interview trap: **RSC is NOT SSR.**

| Feature | SSR (Server-Side Rendering) | RSC (React Server Components) |
| :--- | :--- | :--- |
| Output sent to client | Rendered HTML string + JS bundle | Serialized RSC Payload (JSON-like stream) + Client Component JS only |
| Ships component JS to browser? | Yes (for hydration) | **No** (0 KB client JS for Server Components) |
| Direct DB / FS / secret access? | Only in loader/page server hooks | Directly inside component body |
| Preserves client state on refetch? | No (full HTML reload unless SPA) | **Yes** (React merges new RSC tree into live client tree) |
| Supports `useState`/`useEffect`/events? | Yes | No (only in `"use client"` components) |

**Composition rule:** Server Components can import Client Components. Client Components **cannot** import Server Components directly—instead, pass Server Components as `children` or props from a parent Server Component.

### 3.4 `useSyncExternalStore` (Tearing Prevention)
In Concurrent React, if an external store (Redux, Zustand, `window.matchMedia`) mutates while React yields mid-render, two components rendered in the same pass could read different snapshots (**tearing**). `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)` forces synchronous consistent reads and handles SSR hydration safely.

### 3.5 Strict Mode Double-Invocation
In development only, `<StrictMode>` intentionally mounts → unmounts → remounts components and invokes render functions, state updaters, memos, and effects **twice** (React 18/19). It catches:
- Impure render logic.
- Missing effect cleanup functions (e.g., leaked WebSockets, duplicate event listeners).
- Unsafe ref mutations.

### 3.6 State Management Architecture Guide
- **Local UI state:** `useState` / `useReducer`.
- **Server / Async cache state:** TanStack Query / SWR / RTK Query (do NOT dump API responses into Redux/Context unless necessary—handle caching, deduping, staleness, retries, and optimistic updates with a dedicated server-state library).
- **Global Client UI state:** Zustand (minimal, selector-based), Redux Toolkit (strict auditability, middleware, huge team), or Jotai (atomic).
- **URL state:** Search params (`?tab=billing&page=2`) for shareable, bookmarkable filters/pagination.

### 3.7 Security in React
- JSX auto-escapes interpolated strings, preventing most reflected/stored XSS.
- **Dangerous escape hatches:** `dangerouslySetInnerHTML` (always sanitize with DOMPurify), `href="javascript:alert(1)"` (validate URL protocols allowlist `http:`, `https:`, `mailto:`), spreading untrusted JSON props (`<div {...userInput} />`).

### 3.8 Performance Engineering & Profiling
1. **React DevTools Profiler:** Enable "Record why each component rendered"; inspect Flamegraph and Ranked chart.
2. **State colocation & composition:** Move state down to the lowest common ancestor; push expensive subtrees into `children` so state changes don't re-render them.
3. **List virtualization:** Use `@tanstack/react-virtual` or `react-window` for lists > 100-500 complex items.
4. **Code splitting:** `React.lazy(() => import('./HeavyChart'))` wrapped in `<Suspense>` + route-level splitting.
5. **Avoid derived state in `useEffect`:** Compute during render (with `useMemo` only if genuinely expensive).

---

## Section 4: Architecture Diagram

```mermaid
flowchart TD
    A["State / Prop / Context Update"] --> B["Scheduler (Lane Priority)"]
    B -->|"Urgent (Sync/Discrete)"| C["Render Phase (Interruptible Work Loop)"]
    B -->|"Transition (Low Priority)"| C
    C --> D["Build workInProgress Fiber Tree"]
    D --> E["Diff vs current Fiber Tree (Reconciliation)"]
    E --> F{"Work Interrupted by Higher Priority?"}
    F -->|Yes| B
    F -->|No| G["Commit Phase (Synchronous & Atomic)"]
    G --> H["1. Before Mutation (getSnapshotBeforeUpdate)"]
    H --> I["2. Mutation Phase (DOM Apply)"]
    I --> J["3. Swap root.current = workInProgress"]
    J --> K["4. Layout Phase (useLayoutEffect + refs)"]
    K --> L["Browser Paint"]
    L --> M["5. Passive Phase (useEffect cleanup & setup)"]
```

---

## Section 5: Top 22 Interview Questions & Deep Answers

### Basic
**Q1. What is the Virtual DOM and does React still rely on it?**  
The Virtual DOM is an in-memory tree of lightweight JS objects (`ReactElement` / Fiber nodes) describing the UI. Instead of mutating the real DOM on every change, React builds a new tree, diffs it against the previous one, and applies minimal mutations in the commit phase. Note: React is not always "faster than vanilla DOM"; it is fast *enough* while enabling declarative, maintainable UIs and cross-platform renderers (React Native, Canvas).

**Q2. Why shouldn't you mutate state directly (e.g., `arr.push(item); setArr(arr)`)?**  
React checks reference equality with `Object.is(prev, next)`. Mutating in place keeps the same reference, so React assumes nothing changed and bails out of re-rendering. Always return a new reference (`[...arr, item]`, `{ ...obj, key: val }`).

**Q3. What is the difference between `key` and `ref`?**  
Both are special props consumed by React internals (not passed in `props` pre-React 19; in React 19 `ref` is a regular prop). `key` identifies list items across renders for reconciliation. `ref` gives an escape hatch to hold a mutable value or reference a real DOM node / imperative handle without triggering re-renders.

**Q4. Explain `useState` functional updater vs direct value.**  
`setCount(count + 1)` closes over the `count` value from the current render. Calling it twice in the same handler sets the same value twice. `setCount(prev => prev + 1)` queues an updater function that receives the latest committed/queued state, ensuring both increments apply.

**Q5. When does `useEffect` cleanup run?**  
It runs (1) right before the effect re-runs when dependencies change, and (2) when the component unmounts. It cleans up the *previous* effect's closure values, not the new ones.

### Intermediate
**Q6. Explain stale closures in Hooks and how to fix them.**  
A closure captures variables from the render in which it was created. If a `setInterval` or event listener inside `useEffect([], ...)` references `count`, it forever sees the initial `0`. Fixes: (1) include `count` in deps (or use functional updater `setCount(c => c + 1)`), (2) use a ref to hold the latest callback (`useEffectEvent` experimental/latest pattern), or (3) use `useReducer` where `dispatch` identity is guaranteed stable.

**Q7. Why can't you make a `useEffect` callback `async` directly (`useEffect(async () => {})`)?**  
An `async` function always returns a `Promise`. React expects a `useEffect` callback to return either `undefined` or a synchronous cleanup function. Returning a Promise breaks cleanup semantics. Instead, define and invoke an `async` function inside the effect body with an `AbortController` cleanup.

**Q8. How does React's `key` prop work to reset component state?**  
If you change a component's `key` (e.g., `<Profile key={userId} />`), React treats it as a completely different element instance, unmounts the old fiber (destroying all state and effects), and mounts a brand-new instance. This is often cleaner than synchronizing state resets inside `useEffect`.

**Q9. What is the difference between `useMemo` and `useEffect` for derived state?**  
`useEffect` runs *after* paint, causing an extra wasted render cycle and a brief flash of stale UI. Always derive values synchronously during render (e.g., `const fullName = first + " " + last`). Wrap in `useMemo` only if the computation is measurably expensive or downstream code requires referential stability.

**Q10. How do `React.memo`, `useMemo`, and `useCallback` work together?**  
If a parent passes an inline object or function to a `React.memo`-wrapped child, the shallow prop comparison fails every render because `{} !== {}`. Stabilize callbacks with `useCallback` and objects/arrays with `useMemo`—or use the React Compiler in React 19+.

**Q11. Why does `Context` cause performance issues and how do you architect around it?**  
Context has no built-in selector mechanism; any change to `Provider`'s `value` re-renders every consuming subtree. Solve by splitting state and dispatch contexts, isolating fast-changing state into smaller providers, composing with `children`, or switching to Zustand/Redux selectors (`useSyncExternalStore`).

**Q12. How do Portals affect event bubbling?**  
Even though the Portal's DOM node lives under `document.body`, React synthetic events bubble along the **React component tree**, not the real DOM tree. A click inside a modal Portal will trigger an `onClick` handler on its React parent wrapper.

### Advanced
**Q13. Explain Fiber architecture and why the old stack reconciler failed.**  
The pre-16 stack reconciler traversed the component tree recursively in a single synchronous call stack. For large trees, JS blocked the main thread > 16.6ms, dropping frames during typing/animation. Fiber converts recursion into an iterative linked-list loop that can pause, yield to the browser (`scheduler`), abort stale work, and resume higher-priority lanes first.

**Q14. What is "tearing" in Concurrent React and how does `useSyncExternalStore` solve it?**  
Tearing occurs when an external mutable store updates while React is paused mid-render: early components render v1 data and later components render v2 data in the same visual frame. `useSyncExternalStore` detects mutations between render and commit and forces a synchronous re-render with a consistent snapshot.

**Q15. Explain the exact execution order of `useEffect` and `useLayoutEffect` in a Parent-Child tree.**  
Effects run **bottom-up** (child before parent) because the parent may rely on the child's DOM already being initialized/measured:
1. Render Parent → Render Child
2. Commit DOM
3. Child `useLayoutEffect` → Parent `useLayoutEffect`
4. Browser Paints
5. Child `useEffect` → Parent `useEffect`

**Q16. How do React Server Components avoid sending JS to the client?**  
Server Components execute only on the server (during build or request time) and emit a compact serialized tree format (RSC Payload) containing rendered host elements and placeholder references to Client Components. Because their code is never imported into the client bundler, zero KB of their code or heavy dependencies (e.g., markdown parsers, date libs) ship to the browser.

**Q17. What happens when you define a component *inside* another component?**  
Every render of the outer component creates a brand-new function reference for the inner component. During reconciliation, React sees `prevElement.type !== nextElement.type`, unmounts the entire inner subtree (losing focus, scroll position, and state), and remounts it from scratch. Always declare components at module scope.

**Q18. How does React Compiler change React performance best practices?**  
The compiler analyzes component/hook ASTs and memoizes values and JSX subtrees automatically based on Rules of React compliance. Developers no longer need to sprinkle `useMemo`/`useCallback`/`React.memo` defensively—instead they focus on keeping components pure and following immutability rules.

### Real-World Scenario / Debugging
**Q19. Scenario: A search box lags heavily when typing into a 10,000-row table. How do you fix it?**  
1. Profile in React DevTools & Chrome Performance panel to confirm JS rendering vs DOM layout cost.
2. Wrap the table filter state update in `startTransition` or pass the query through `useDeferredValue` so typing stays immediate.
3. Virtualize the table rows (`@tanstack/react-virtual`) so only ~20-30 DOM rows exist instead of 10,000.
4. Debounce network requests and cancel stale ones with `AbortController` / TanStack Query.

**Q20. Scenario: Clicking "Submit" triggers an API request, and navigating away before it resolves causes stale UI overwrite or race conditions.**  
Two queries fired in order (Query A slow, Query B fast) can resolve out of order (B then A), showing stale data. In `useEffect`, track a boolean `let ignore = false;` and pass an `AbortController.signal` to `fetch`; in the cleanup set `ignore = true; controller.abort();` and only `setState` when `!ignore`. Better yet, use TanStack Query which deduplicates and manages request lifetimes automatically.

**Q21. Scenario: Hydration mismatch error in production (`Text content did not match`). How do you debug and fix it?**  
Causes: `Date.now()`/`Math.random()`, reading `window`/`localStorage` during render, invalid HTML nesting (`<p><div></div></p>`), or browser extensions injecting attributes. Fix: ensure deterministic initial render matching SSR, defer client-only values to `useEffect` (with a fallback placeholder), fix HTML validity, or use `suppressHydrationWarning` only on intentionally dynamic leaf timestamps.

**Q22. Scenario: A memoized child (`React.memo`) still re-renders every time its parent updates. What are the top 5 causes?**  
1. Parent passes an inline object/array/function prop (`style={{ color: 'red' }}`, `onClick={() => ...}`).
2. Parent passes JSX `children` (creating a new React element object on every parent render).
3. The child consumes a React Context whose provider value changed.
4. The child has its own state or custom hook subscription updating.
5. Parent accidentally spreads props (`{...props}`) containing a newly allocated field.

---

## Section 6: Common Pitfalls & Anti-Patterns

### 1. Derived State Synced via `useEffect`
```tsx
// Bad: extra render pass + stale flash
const [fullName, setFullName] = useState("");
useEffect(() => {
  setFullName(`${first} ${last}`);
}, [first, last]);

// Good: compute directly during render
const fullName = `${first} ${last}`;
```

### 2. Fetching Without Race-Condition Guard
```tsx
// Bad: slow previous response can overwrite fast newer response
useEffect(() => {
  fetch(`/api/users/${id}`).then((r) => r.json()).then(setUser);
}, [id]);

// Good: AbortController + ignore flag (or TanStack Query)
useEffect(() => {
  const controller = new AbortController();
  let ignore = false;
  fetch(`/api/users/${id}`, { signal: controller.signal })
    .then((r) => r.json())
    .then((data) => { if (!ignore) setUser(data); })
    .catch((err) => { if (err.name !== "AbortError") setError(err); });
  return () => { ignore = true; controller.abort(); };
}, [id]);
```

### 3. Component Defined Inside Another Component
```tsx
// Bad: remounts Input & loses focus on every keystroke
function Parent() {
  const [val, setVal] = useState("");
  const Field = () => <input value={val} onChange={(e) => setVal(e.target.value)} />;
  return <Field />;
}

// Good: module-level component
function Field({ value, onChange }: FieldProps) {
  return <input value={value} onChange={onChange} />;
}
```

### 4. Object/Array Dependency Traps & Truthy `0`
```tsx
// Bad: renders literal "0" in the DOM when items.length === 0
{items.length && <List items={items} />}

// Good: explicit boolean check
{items.length > 0 && <List items={items} />}
```

### 5. Putting Server Cache State into Global Context
```tsx
// Bad: Context re-renders entire app whenever any API list refetches
// Good: Use TanStack Query / SWR for server cache, Zustand/local state for UI state
```

---

## Section 7: 2-Minute Quick Revision Cheat Sheet

| Topic | One-Line High-Yield Takeaway |
| :--- | :--- |
| **Virtual DOM / Fiber** | Interruptible linked-list tree with double buffering (`current` vs `workInProgress`). |
| **Render vs Commit** | Render is pure & pausable; Commit (DOM + `useLayoutEffect`) is synchronous. |
| **Rules of Hooks** | Hooks map by call order in a fiber linked list—never call conditionally. |
| **`Object.is` bailout** | Mutating state in place skips re-render; always return new references. |
| **`useEffect` vs `useLayoutEffect`** | `useEffect` runs post-paint (async); `useLayoutEffect` runs pre-paint (sync, blocks paint). |
| **Automatic Batching** | React 18+ batches updates everywhere (timeouts, promises, native events). |
| **Transitions** | `startTransition` / `useDeferredValue` keep urgent input responsive during heavy renders. |
| **React 19** | `use()` (promises/context, conditional OK), `useActionState`, `useOptimistic`, `useFormStatus`, `ref` as prop, React Compiler. |
| **RSC vs SSR** | SSR = HTML + full JS hydration; RSC = zero client JS for server components + serialized payload. |
| **Keys** | Identity across renders; changing `key` intentionally resets component state. |
| **Context perf** | No selectors—split contexts, memoize values, or use `useSyncExternalStore`/Zustand. |
| **Error Boundary** | Class-only (`getDerivedStateFromError`); misses event handlers & async errors. |
| **Portals** | Different DOM mount point, same React tree (events & Context still follow React hierarchy). |
| **Hydration Mismatch** | Ensure SSR & initial client render are deterministic; push browser-only values to `useEffect`. |


---

## Deep Dive Part A: Source-Code & Engine Internals

> This section moves past conceptual summaries into how `react-reconciler`, `react-dom`, and `scheduler` actually represent trees, prioritize work, store hooks, and flush commits in memory.

### A.1 The Exact `Fiber` Node Data Structure

A `Fiber` is both a **node in the component tree** and a **reusable stack frame** for the reconciler work loop. Unlike a JS call-stack frame (which vanishes when a function returns), a Fiber persists on the heap so React can pause, abort, resume, or inspect work across frames.

```ts
// Simplified from packages/react-reconciler/src/ReactInternalTypes.js
interface Fiber {
  // ── 1. Identity & Static Structure ──
  tag: WorkTag;                 // 0=FunctionComponent, 1=ClassComponent, 3=HostRoot, 5=HostComponent, 6=HostText, 11=ForwardRef, 13=SuspenseComponent, 15=MemoComponent
  key: string | null;           // Reconciliation hint among siblings
  elementType: any;             // Original component fn/class/string (e.g. Button, "div")
  type: any;                    // Resolved function/class (differs from elementType for Lazy/Memo)
  stateNode: any;               // DOM node (HostComponent), class instance (ClassComponent), or FiberRoot (HostRoot)

  // ── 2. Singly-Linked Tree Pointers (replaces JS recursion stack) ──
  return: Fiber | null;         // Parent fiber (called "return" because work returns here when finished)
  child: Fiber | null;          // First child fiber
  sibling: Fiber | null;        // Next sibling fiber
  index: number;                // Position among siblings (used during list diffing)

  // ── 3. Data & State ──
  pendingProps: any;            // New props coming into this render
  memoizedProps: any;           // Props used to produce the last committed output
  updateQueue: any;             // Circular linked list of updates (class setState, host root, or passive effect list)
  memoizedState: any;           // FunctionComponent: head of Hooks linked list! ClassComponent: state object
  dependencies: Dependencies | null; // Contexts this fiber subscribed to via useContext / readContext

  // ── 4. Side-Effect Flags (bitmasks) ──
  flags: Flags;                 // Own effects: Placement (0b10), Update (0b100), ChildDeletion (0b10000), Passive (0b100000000000)
  subtreeFlags: Flags;          // Bitwise OR of all descendant flags (enables O(1) subtree skip during commit!)
  deletions: Fiber[] | null;    // Child fibers scheduled to be removed from the DOM

  // ── 5. Priority Scheduling (31-bit Lane bitmasks) ──
  lanes: Lanes;                 // Pending work lanes directly on this fiber
  childLanes: Lanes;            // Bitwise OR of pending work lanes in entire subtree (enables O(1) bailout!)

  // ── 6. Double Buffering ──
  alternate: Fiber | null;      // Points to the paired fiber in the other tree (current <-> workInProgress)
}
```

**Why `subtreeFlags` was a massive upgrade (React 18+):**  
In React 16/17, React built a separate linked list called `effectList` (`firstEffect` → `nextEffect` → `lastEffect`) during `completeWork`. React 18 replaced it with `subtreeFlags` (a bitmask bubbled up during `completeWork`). During commit, if `(finishedWork.subtreeFlags & MutationMask) === NoFlags`, React skips the entire subtree in a single bitwise AND check without chasing extra pointers.

---

### A.2 Double Buffering & Fiber Pooling (`current` vs `workInProgress`)

React never allocates two brand-new trees on every update. Each fiber lazily allocates at most one `alternate`. After the first render + update, React reuses both objects indefinitely—ping-ponging them like GPU frame buffers.

```
Initial Mount:
  FiberRoot.current ──▶ [HostRoot A] (tag: 3, stateNode: FiberRoot)
                            │
                            ▼ child
                        [App A] ──sibling──▶ ...

During Update #1 (building workInProgress):
  FiberRoot.current ──▶ [HostRoot A] ◀═══ alternate ═══▶ [HostRoot B] (workInProgress)
                            │                                 │
                        [App A]      ◀═══ alternate ═══▶ [App B]

At Commit Mutation End (atomic swap):
  FiberRoot.current = HostRoot B;   // Single pointer assignment!

During Update #2:
  HostRoot A is reset (flags cleared, pendingProps updated) and reused as the new workInProgress!
```

**Step-by-step trace of `createWorkInProgress(current, pendingProps)`:**
1. If `current.alternate === null`, allocate a new `Fiber` object, link `workInProgress.alternate = current` and `current.alternate = workInProgress`.
2. Otherwise, reuse `workInProgress = current.alternate`, clear `flags = NoFlags`, `subtreeFlags = NoFlags`, `deletions = null`.
3. Copy `child`, `memoizedProps`, `memoizedState`, `updateQueue`, `dependencies`, `lanes`, `childLanes` from `current`.
4. Overwrite `workInProgress.pendingProps = pendingProps`.

> **Interview gold:** Because `root.current` only flips inside commit *after* DOM mutations, React can safely discard a half-built `workInProgress` tree when an urgent click interrupts a low-priority transition—the screen (`current`) stays 100% consistent and untouched.

---

### A.3 The 31-Bit Lanes Priority Model

JavaScript bitwise operations work on signed 32-bit integers, so React uses **31 bits** to represent work priorities (**Lanes**). Lower bit value = higher priority.

```ts
// Simplified from packages/react-reconciler/src/ReactFiberLane.js
const NoLanes              = /*                        */ 0b0000000000000000000000000000000;
const SyncHydrationLane    = /*                        */ 0b0000000000000000000000000000001;
const SyncLane             = /*                        */ 0b0000000000000000000000000000010; // Click, input, keydown, flushSync
const InputContinuousLane  = /*                        */ 0b0000000000000000000000000001000; // Mousemove, scroll, drag
const DefaultLane          = /*                        */ 0b0000000000000000000000000100000; // setTimeout, fetch().then(), normal updates
const TransitionLanes      = /* 16 separate lanes!     */ 0b0000000011111111111111110000000; // startTransition / useTransition
const RetryLanes           = /*  4 separate lanes      */ 0b0000111100000000000000000000000; // Suspense promise retries
const IdleLane             = /*                        */ 0b0100000000000000000000000000000;
const OffscreenLane        = /*                        */ 0b1000000000000000000000000000000;
```

**Core bitmask operations (all O(1)):**
- **Merge two lane sets:** `merged = lanesA | lanesB`
- **Check if a lane is included in a set:** `(set & subset) !== NoLanes`
- **Extract highest-priority lane:** `highest = lanes & -lanes` (two's complement isolates the rightmost set bit!)
- **Remove a lane:** `remaining = lanes & ~laneToRemove`

**Why 16 separate `TransitionLanes`?**  
If two independent `startTransition` calls fire back-to-back (e.g., tab switch vs search filter), giving them distinct bits allows React to batch or suspend them independently without one transition's Suspense boundary blocking the other.

**Starvation prevention (`markStarvedLanesAsExpired`):**  
Every lane gets an expiration timestamp (`expirationTimes[laneIndex]`). If high-priority discrete events repeatedly interrupt a transition until `now >= expirationTime`, React adds that lane to `root.expiredLanes` and flushes it **synchronously**, preventing infinite starvation.

---

### A.4 The Work Loop: `beginWork`, `completeWork`, `commitWork`

React traverses the Fiber tree using an iterative **depth-first search (DFS)** without JS call-stack recursion:

```ts
// Concurrent work loop (simplified)
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) {
    performUnitOfWork(workInProgress);
  }
}

function performUnitOfWork(unitOfWork: Fiber) {
  const current = unitOfWork.alternate;
  // Descent phase: run component, diff children, return first child (or null)
  const next = beginWork(current, unitOfWork, renderLanes);
  unitOfWork.memoizedProps = unitOfWork.pendingProps;

  if (next === null) {
    // Leaf reached: ascend via completeWork (creates/updates DOM props in memory, bubbles subtreeFlags)
    completeUnitOfWork(unitOfWork);
  } else {
    workInProgress = next;
  }
}
```

**Exact execution trace for `<App><Header /><List><Item /></List></App>`:**
1. `beginWork(App)` → returns `Header`
2. `beginWork(Header)` → returns `null` (leaf)
3. `completeWork(Header)` → checks `Header.sibling` → moves to `List`
4. `beginWork(List)` → returns `Item`
5. `beginWork(Item)` → returns `null` (leaf)
6. `completeWork(Item)` → no sibling → moves up to `completeWork(List)` → bubbles `Item.flags` into `List.subtreeFlags`
7. `completeWork(List)` → no sibling → moves up to `completeWork(App)` → bubbles `subtreeFlags`
8. `completeWork(App)` → `return` is `HostRoot` → render phase done!

**Bailout shortcut inside `beginWork`:**  
If `current !== null`, `oldProps === newProps`, `!hasLegacyContextChanged`, and `!(current.lanes & renderLanes)`:
- React **does not call** the component function.
- If `!(current.childLanes & renderLanes)`, it skips the **entire subtree** in O(1) (`return null`).

**The 3 Synchronous Commit Sub-Phases (plus async Passive phase):**
1. **`commitBeforeMutationEffects`:** Calls `getSnapshotBeforeUpdate` on class components (reads pre-mutation DOM like scroll height) and schedules passive effects (`useEffect`) asynchronously via `Scheduler.scheduleCallback`.
2. **`commitMutationEffects`:** Walks fibers with `subtreeFlags & MutationMask`.
   - Applies DOM insertions (`appendChild`/`insertBefore`), updates (`commitUpdate`), and deletions (`removeChild`).
   - Detaches old refs (`ref.current = null`).
   - Runs `useLayoutEffect` **cleanups** from the previous render (for deleted/updated components).
3. **Tree swap:** `root.current = finishedWork;`
4. **`commitLayoutEffects`:** Walks fibers with `subtreeFlags & LayoutMask`.
   - Attaches new refs (`ref.current = instance`).
   - Runs `useLayoutEffect` **create** callbacks (and `componentDidMount`/`componentDidUpdate`).
5. **Browser Paint:** Main thread yields so the browser paints the updated pixels.
6. **Passive Effects (`flushPassiveEffects`, async):**
   - First runs **all** `useEffect` cleanup functions across the tree.
   - Then runs **all** `useEffect` create callbacks across the tree (always child → parent).

---

### A.5 Hooks Linked List & `updateQueue.pending` Internals

On mount vs update, React swaps a global pointer (`ReactCurrentDispatcher.current`) between `HooksDispatcherOnMount` and `HooksDispatcherOnUpdate`.

```ts
// Simplified Hook node on fiber.memoizedState
interface Hook {
  memoizedState: any;       // useState/useReducer: current value | useEffect: Effect object | useMemo: [value, deps] | useRef: { current }
  baseState: any;           // State before skipped lower-priority updates
  baseQueue: Update | null; // Skipped updates kept for future rebasing
  queue: UpdateQueue | null;// Holds pending circular linked list of updates + bound dispatch
  next: Hook | null;        // Next hook called in this component
}

interface Update {
  lane: Lane;
  action: any;              // Direct value OR updater function (prev => next)
  hasEagerState: boolean;   // Optimization: bail out before scheduling render if Object.is matches!
  eagerState: any;
  next: Update;             // Points back to first update (circular linked list!)
}
```

**Why is `queue.pending` a *circular* linked list?**  
`queue.pending` always points to the **last** inserted update, so `queue.pending.next` is the **first** update. Appending a new update is **O(1)** without storing a separate `head` pointer or traversing the list!

**Eager state bailout optimization:**  
When you call `setCount(5)` and the fiber currently has `NoLanes` pending (`fiber.lanes === NoLanes && alternate.lanes === NoLanes`), React computes `nextState = basicStateReducer(currentState, action)` *immediately inside the setter*. If `Object.is(currentState, nextState)` is `true`, React **doesn't even schedule a render**!

**How `useState` is literally `useReducer`:**  
```ts
function basicStateReducer<S>(state: S, action: S | ((prev: S) => S)): S {
  return typeof action === "function" ? (action as (prev: S) => S)(state) : action;
}
```
During update rebasing in Concurrent React, if an urgent `SyncLane` update (`U2`) jumps ahead of a `TransitionLane` update (`U1`), React skips `U1` during the urgent render, saves `baseState` at `U1`, and later re-applies `U1` + `U2` in original dispatch order during the transition render—guaranteeing **eventual consistency** with zero lost updates!

---

### A.6 Synthetic Event Delegation Internals (React 17–19)

When you call `createRoot(container)`, React calls `listenToAllSupportedEvents(container)` once on the **root container element** (not `document`, unlike React 16).

1. React iterates through `allNativeEvents` and attaches **two** listeners (capture & bubble) for most events on `container` (special non-bubbling events like `scroll`, `load`, `focus`/`blur` mapped to `focusin`/`focusout` are handled specially).
2. Each event listener is wrapped with a **priority dispatcher**:
   - **DiscreteEventPriority (`SyncLane`):** `click`, `keydown`, `input`, `submit`, `change`
   - **ContinuousEventPriority (`InputContinuousLane`):** `scroll`, `mousemove`, `drag`, `wheel`
   - **DefaultEventPriority (`DefaultLane`):** `load`, `error`, media events
3. When a native DOM event fires:
   - React locates the target DOM node's fiber via the internal `__reactFiber$<randomHash>` property.
   - Walks up `fiber.return` collecting all matching `onClickCapture` (for capture) or `onClick` (for bubble) listeners into a `dispatchQueue`.
   - **Notice why Portals follow the React tree:** React walks `fiber.return`, NOT `domNode.parentNode`!
   - Executes capture listeners top-down (root → target), then bubble listeners bottom-up (target → root), passing a single normalized `SyntheticEvent`.
   - If you call `e.stopPropagation()` on the `SyntheticEvent`, React stops walking `dispatchQueue`, **but does NOT stop the native event** from reaching a native `document.addEventListener` (unless you call `e.nativeEvent.stopPropagation()`).

---

### A.7 Scheduler Internals (`MessageChannel` & 5ms Time Slicing)

React does **not** use `requestIdleCallback` (poor browser support and unreliable 50ms budget) or `setTimeout(fn, 0)` (browsers clamp nested timeouts to ≥4ms). Instead, it uses a **`MessageChannel` macrotask**:

- Maintains two binary **min-heaps**:
  - `taskQueue` (ready tasks, sorted by `expirationTime`)
  - `timerQueue` (delayed tasks, sorted by `startTime`)
- When a task is scheduled, React posts a message via `port2.postMessage(null)`. The browser executes the `port1.onmessage` handler in the next macrotask **after** paint/input events have been processed.
- `shouldYieldToHost()` returns `true` once `performance.now() - startTime >= frameInterval` (default **5ms**, leaving ~11ms in a 16.6ms 60fps frame for browser layout, paint, and user input).
- If `workInProgress !== null` when `shouldYield()` flips `true`, Scheduler saves its place and posts another `MessageChannel` message to resume in the next slice.


---

## Deep Dive Part B: Complete Production Code Blueprints

### B.1 Production `ErrorBoundary` (with `resetKeys`, Telemetry & Async Error Forwarding)

```tsx
import React, { Component, type ErrorInfo, type ReactNode, useCallback, useState } from "react";

export interface ErrorBoundaryFallbackProps {
  error: Error;
  resetErrorBoundary: () => void;
}

interface ErrorBoundaryProps {
  children: ReactNode;
  fallbackRender: (props: ErrorBoundaryFallbackProps) => ReactNode;
  resetKeys?: ReadonlyArray<unknown>;
  onError?: (error: Error, info: ErrorInfo) => void;
  onReset?: () => void;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
}

function shallowKeysChanged(
  prev: ReadonlyArray<unknown> | undefined,
  next: ReadonlyArray<unknown> | undefined
): boolean {
  if (prev === next) return false;
  if (!prev || !next || prev.length !== next.length) return true;
  return prev.some((item, i) => !Object.is(item, next[i]));
}

export class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  state: ErrorBoundaryState = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: ErrorInfo): void {
    // Forward to Sentry / Datadog / OpenTelemetry without crashing the boundary itself
    try {
      this.props.onError?.(error, info);
    } catch {
      // Swallow telemetry errors so fallback UI still renders
    }
  }

  componentDidUpdate(prevProps: ErrorBoundaryProps): void {
    if (this.state.hasError && shallowKeysChanged(prevProps.resetKeys, this.props.resetKeys)) {
      this.resetErrorBoundary();
    }
  }

  resetErrorBoundary = (): void => {
    this.props.onReset?.();
    this.setState({ hasError: false, error: null });
  };

  render(): ReactNode {
    if (this.state.hasError && this.state.error) {
      return this.props.fallbackRender({
        error: this.state.error,
        resetErrorBoundary: this.resetErrorBoundary,
      });
    }
    return this.props.children;
  }
}

// Helper to surface async / event-handler errors into the nearest ErrorBoundary
export function useAsyncErrorBoundary(): (error: unknown) => void {
  const [, setState] = useState<unknown>(null);
  return useCallback((error: unknown) => {
    setState(() => {
      throw error instanceof Error ? error : new Error(String(error));
    });
  }, []);
}
```

### B.2 Race-Condition-Safe `useAsyncData` (AbortController, Request Gen ID, SWR & Retry)

```tsx
import { useCallback, useEffect, useRef, useState } from "react";

interface CacheEntry<T> {
  data: T;
  timestamp: number;
}

const memoryCache = new Map<string, CacheEntry<unknown>>();

export interface UseAsyncDataOptions<T> {
  cacheKey?: string;
  staleTimeMs?: number;
  retries?: number;
  enabled?: boolean;
  onSuccess?: (data: T) => void;
}

export interface UseAsyncDataResult<T> {
  data: T | undefined;
  error: Error | null;
  status: "idle" | "loading" | "success" | "error";
  isValidating: boolean;
  refetch: () => void;
}

export function useAsyncData<T>(
  fetcher: (signal: AbortSignal) => Promise<T>,
  deps: ReadonlyArray<unknown>,
  options: UseAsyncDataOptions<T> = {}
): UseAsyncDataResult<T> {
  const { cacheKey, staleTimeMs = 30_000, retries = 2, enabled = true, onSuccess } = options;

  const cached = cacheKey ? (memoryCache.get(cacheKey) as CacheEntry<T> | undefined) : undefined;
  const [data, setData] = useState<T | undefined>(cached?.data);
  const [error, setError] = useState<Error | null>(null);
  const [status, setStatus] = useState<UseAsyncDataResult<T>["status"]>(
    cached ? "success" : enabled ? "loading" : "idle"
  );
  const [isValidating, setIsValidating] = useState(false);

  const requestIdRef = useRef(0);
  const fetcherRef = useRef(fetcher);
  const onSuccessRef = useRef(onSuccess);
  fetcherRef.current = fetcher;
  onSuccessRef.current = onSuccess;

  const execute = useCallback(
    async (signal: AbortSignal, forceRefresh: boolean) => {
      if (!enabled) return;

      if (cacheKey && !forceRefresh) {
        const entry = memoryCache.get(cacheKey) as CacheEntry<T> | undefined;
        if (entry && Date.now() - entry.timestamp < staleTimeMs) {
          setData(entry.data);
          setStatus("success");
          setError(null);
          return;
        }
      }

      const currentReqId = ++requestIdRef.current;
      setIsValidating(true);
      setError(null);
      if (data === undefined) setStatus("loading");

      for (let attempt = 0; attempt <= retries; attempt++) {
        try {
          const result = await fetcherRef.current(signal);
          // Ignore stale or aborted responses (generation guard prevents out-of-order overwrites)
          if (signal.aborted || currentReqId !== requestIdRef.current) return;

          if (cacheKey) {
            memoryCache.set(cacheKey, { data: result, timestamp: Date.now() });
          }
          setData(result);
          setStatus("success");
          setIsValidating(false);
          onSuccessRef.current?.(result);
          return;
        } catch (err) {
          if (signal.aborted || (err instanceof DOMException && err.name === "AbortError")) return;
          if (currentReqId !== requestIdRef.current) return;

          if (attempt < retries) {
            // Exponential backoff with jitter: 200ms, 400ms, 800ms...
            const delay = Math.min(200 * 2 ** attempt + Math.random() * 100, 4000);
            await new Promise((res) => setTimeout(res, delay));
            continue;
          }
          setError(err instanceof Error ? err : new Error(String(err)));
          setStatus("error");
          setIsValidating(false);
        }
      }
    },
    // eslint-disable-next-line react-hooks/exhaustive-deps
    [cacheKey, enabled, retries, staleTimeMs]
  );

  const controllerRef = useRef<AbortController | null>(null);

  useEffect(() => {
    controllerRef.current?.abort();
    const controller = new AbortController();
    controllerRef.current = controller;
    void execute(controller.signal, false);
    return () => controller.abort();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [execute, ...deps]);

  const refetch = useCallback(() => {
    controllerRef.current?.abort();
    const controller = new AbortController();
    controllerRef.current = controller;
    void execute(controller.signal, true);
  }, [execute]);

  return { data, error, status, isValidating, refetch };
}
```

### B.3 Optimistic Mutation Queue with Automatic Rollback & ARIA Announcements

```tsx
import { useCallback, useRef, useState } from "react";

interface PendingMutation<TState> {
  id: number;
  apply: (state: TState) => TState;
  run: () => Promise<void>;
  label: string;
}

export function useOptimisticQueue<TState>(initialState: TState) {
  const [confirmedState, setConfirmedState] = useState<TState>(initialState);
  const [pending, setPending] = useState<PendingMutation<TState>[]>([]);
  const [lastError, setLastError] = useState<string | null>(null);
  const [announcement, setAnnouncement] = useState("");
  const nextIdRef = useRef(0);
  const queuePromiseRef = useRef<Promise<void>>(Promise.resolve());

  // Re-derive optimistic state from confirmed base + all still-pending mutations
  const state = pending.reduce((acc, m) => m.apply(acc), confirmedState);

  const mutate = useCallback(
    (apply: (s: TState) => TState, run: () => Promise<void>, label: string) => {
      const id = ++nextIdRef.current;
      const entry: PendingMutation<TState> = { id, apply, run, label };

      setLastError(null);
      setPending((prev) => [...prev, entry]);
      setAnnouncement(`${label} in progress`);

      // Serialize mutations so server state transitions never overtake each other
      queuePromiseRef.current = queuePromiseRef.current.then(async () => {
        try {
          await run();
          setConfirmedState((prev) => apply(prev));
          setPending((prev) => prev.filter((m) => m.id !== id));
          setAnnouncement(`${label} saved`);
        } catch (err) {
          // Automatic rollback: simply drop failed mutation from pending queue!
          setPending((prev) => prev.filter((m) => m.id !== id));
          const msg = err instanceof Error ? err.message : "Update failed";
          setLastError(msg);
          setAnnouncement(`${label} failed and reverted: ${msg}`);
        }
      });
    },
    []
  );

  return {
    state,
    pendingCount: pending.length,
    isMutating: pending.length > 0,
    lastError,
    mutate,
    liveRegionProps: {
      role: "status" as const,
      "aria-live": "polite" as const,
      "aria-atomic": true,
      children: announcement,
    },
  };
}
```

> **Why this design beats naive snapshot rollback:** If two optimistic mutations A and B run in flight and **A fails while B succeeds**, naive snapshot rollback (`setState(oldSnapshot)`) would accidentally wipe out B! Re-deriving `state = pending.reduce(apply, confirmedState)` handles partial failures cleanly.

### B.4 Accessible Portal Modal with Focus Trap, Escape & Scroll Lock

```tsx
import React, { useEffect, useId, useRef, type ReactNode } from "react";
import { createPortal } from "react-dom";

interface ModalProps {
  open: boolean;
  onClose: () => void;
  title: string;
  children: ReactNode;
}

const FOCUSABLE_SELECTOR = [
  "a[href]",
  "button:not([disabled])",
  "input:not([disabled])",
  "select:not([disabled])",
  "textarea:not([disabled])",
  '[tabindex]:not([tabindex="-1"])',
].join(",");

export function AccessibleModal({ open, onClose, title, children }: ModalProps) {
  const titleId = useId();
  const dialogRef = useRef<HTMLDivElement>(null);
  const previouslyFocusedRef = useRef<HTMLElement | null>(null);

  useEffect(() => {
    if (!open) return;

    previouslyFocusedRef.current = document.activeElement as HTMLElement | null;
    const prevOverflow = document.body.style.overflow;
    document.body.style.overflow = "hidden";

    // Move focus into the dialog on open
    const focusables = dialogRef.current?.querySelectorAll<HTMLElement>(FOCUSABLE_SELECTOR);
    (focusables?.[0] ?? dialogRef.current)?.focus();

    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key === "Escape") {
        e.stopPropagation();
        onClose();
        return;
      }
      if (e.key === "Tab" && dialogRef.current) {
        const items = Array.from(dialogRef.current.querySelectorAll<HTMLElement>(FOCUSABLE_SELECTOR));
        if (items.length === 0) {
          e.preventDefault();
          return;
        }
        const first = items[0];
        const last = items[items.length - 1];
        if (e.shiftKey && document.activeElement === first) {
          e.preventDefault();
          last.focus();
        } else if (!e.shiftKey && document.activeElement === last) {
          e.preventDefault();
          first.focus();
        }
      }
    };

    document.addEventListener("keydown", handleKeyDown);
    return () => {
      document.removeEventListener("keydown", handleKeyDown);
      document.body.style.overflow = prevOverflow;
      previouslyFocusedRef.current?.focus(); // Restore focus to trigger button!
    };
  }, [open, onClose]);

  if (!open || typeof document === "undefined") return null;

  return createPortal(
    <div
      role="presentation"
      onMouseDown={(e) => {
        if (e.target === e.currentTarget) onClose();
      }}
      style={{
        position: "fixed",
        inset: 0,
        backgroundColor: "rgba(0,0,0,0.5)",
        display: "grid",
        placeItems: "center",
        zIndex: 1000,
      }}
    >
      <div
        ref={dialogRef}
        role="dialog"
        aria-modal="true"
        aria-labelledby={titleId}
        tabIndex={-1}
        style={{ background: "#fff", borderRadius: 12, padding: 24, maxWidth: 520, width: "92%" }}
      >
        <header style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
          <h2 id={titleId}>{title}</h2>
          <button type="button" aria-label="Close modal" onClick={onClose}>
            ✕
          </button>
        </header>
        <div>{children}</div>
      </div>
    </div>,
    document.body
  );
}
```

---

## Deep Dive Part C: System Design & Architecture Case Studies

### C.1 Case Study 1: Real-Time Trading / Collaborative Analytics Dashboard (10,000 Live Rows)

**Requirements:**
- Live WebSocket feed pushing **500–2,000 updates/second** across 10,000 instruments/rows.
- Interactive filtering, sorting, sparkline charts, inline order/edit actions.
- Zero dropped frames (target **60fps**, INP < 100ms, memory < 150MB after 4 hours open).

**Architecture & Data-Flow Topology:**
```
WebSocket (Binary / JSON frames)
  ──▶ Ring Buffer in Web Worker (off main thread!)
        ──▶ Coalesce duplicate row IDs every 16ms (requestAnimationFrame tick)
              ──▶ Normalized External Store (Zustand vanilla / Map<rowId, Row>)
                    ──▶ Per-Row Fine-Grained Selector (useStore(s => s.rowsById[id]))
                          ──▶ Virtualized Table (@tanstack/react-virtual: ~30 mounted DOM rows)
```

**Key Engineering Decisions:**
1. **Never `setState` on every WebSocket message:** 1,000 messages/sec triggers 1,000 reconciliation passes/sec, freezing the main thread. Buffer ticks in a mutable `Map` and flush at most once per animation frame (or 100ms for low-priority charts).
2. **Offload sorting/filtering to a Web Worker** for 10k+ rows; send back only an array of visible `rowIds: string[]`.
3. **Fine-grained subscriptions via `useSyncExternalStore`:** Each visible `<Row id={id} />` subscribes *only* to its own row object (`rowsById[id]`). Updating row #421 does **not** re-render the other 29 visible rows or the parent table!
4. **Bundle Budget:** Initial JS ≤ 180 KB gzipped; charting library lazy-loaded via `React.lazy` inside `<Suspense>`.
5. **Memory leak protection:** Hard cap WebSocket history arrays using fixed-size ring buffers; detach listeners cleanly on unmount.

| Approach | Re-renders / sec (1k ticks/s) | Main-Thread Blocking | Complexity |
| :--- | :--- | :--- | :--- |
| React Context + `useState` | 1,000 × 10,000 rows (crash) | Severe (>2,000ms) | Low |
| `useState` + Virtualization | 1,000 × 30 rows | High (~120ms/s) | Medium |
| Worker Buffer + rAF Flush + Normalized Store + Virtualization | **~15–60 × only changed visible rows** | **< 4ms/frame (60fps)** | High |

### C.2 Case Study 2: Multi-Tenant SaaS E-Commerce Storefront (Faceted Search + Cart)

**Requirements:**
- Multi-tenant branding (theme tokens, locale, currency per domain).
- Faceted search (category, price range, attributes, sort, pagination) with shareable URLs.
- Optimistic cart synced across browser tabs + conflict resolution when stock changes.

**State Ownership Matrix:**
| State Category | Source of Truth | Library / API | Sync Mechanism |
| :--- | :--- | :--- | :--- |
| Filters, sort, page | URL Search Params | `useSearchParams` / router | Browser history + bookmarkable |
| Product catalog & facets | Server Cache | TanStack Query (`staleTime: 60s`) | Keyed by `[tenantId, filters]`, prefetch next page |
| Cart items & mutations | Server + Optimistic Overlay | TanStack Query + `useOptimistic` | `BroadcastChannel` syncs across open tabs |
| Drawer open / modals / toast | Local/Global Client UI | Zustand / local `useState` | Ephemeral, never serialized to backend |
| Tenant theme & currency | Server-injected Context | Read-only React Context | Immutable per session (zero re-renders) |

**Performance & Core Web Vitals Targets:**
- **LCP < 1.8s:** Inline critical CSS, preload hero image (`fetchPriority="high"`), SSR initial catalog HTML.
- **INP < 120ms:** Wrap filter checkbox updates in `startTransition`; keep search input local and debounced (250ms) before syncing URL.
- **CLS < 0.05:** Explicit aspect-ratio containers for product cards and skeleton placeholders matching final heights.
- **Bundle split:** Route chunks ≤ 120 KB gz; checkout/Stripe SDK loaded only on `/checkout`.


---

## Deep Dive Part D: Production Debugging & Performance War Stories

### War Story 1: Infinite Re-Render Loop Melting User Browsers After Refactor
- **Symptom:** CPU spiked to 100%, browser tab froze on the Settings page immediately after shipping a refactor. Error tracking showed `Maximum update depth exceeded`.
- **Evidence:** React DevTools Profiler showed `PermissionsPanel` committing 60+ times per second with reason *"Hook 3 changed"*.
- **Root Cause:** A custom hook returned a freshly constructed object `{ canEdit, roles }` on every render, and the consuming component passed that object into a `useEffect` dependency array that called `setState`.
- **Fix:** Returned memoized value from the hook (`useMemo`) AND removed the redundant state sync by deriving the value directly during render.
- **Prevention:** Enabled `react-hooks/exhaustive-deps` as a CI error, adopted ESLint rules disallowing `setState` derived from props/hooks inside `useEffect`, and added React Compiler trials.

### War Story 2: Severe Memory Leak in Long-Lived Operator Dashboard (2.4 GB RAM in 6 Hours)
- **Symptom:** Support agents keeping the SPA tab open all shift experienced progressive lag and eventual `Out of Memory` crashes.
- **Evidence:** Chrome DevTools Heap Snapshot comparison (T+0 vs T+2h) revealed 48,000 detached `HTMLDivElement` nodes retained by closures inside a global `EventEmitter` array.
- **Root Cause:** A toast/notification component registered `bus.on('alert', handler)` inside `useEffect` without returning a cleanup function to call `bus.off('alert', handler)`. Every route switch mounted a new listener holding a closure over the old component's Fiber tree.
- **Fix:** Returned `() => bus.off('alert', handler)` from `useEffect` and added `<StrictMode>` checks in dev + CI tests verifying listener count returns to baseline on unmount.
- **Prevention:** Automated Playwright soak test checking heap growth & DOM node count across 50 repeated route transitions.

### War Story 3: Context Re-Render Storm Causing 420ms INP on Every Keystroke
- **Symptom:** Typing in the top search bar felt sluggish (INP jumped from 55ms → 420ms) on mid-range laptops.
- **Evidence:** Chrome Performance trace showed a single 380ms JS Scripting bar inside `commitRoot` on every `keydown`. React DevTools "Highlight updates" lit up the entire sidebar, charts, and data grid simultaneously.
- **Root Cause:** A monolithic `AppContext` held `{ user, theme, searchQuery, notifications, cart }` in a single un-memoized `value={{ ... }}` object at the root. Typing one letter re-rendered all 140+ consumers.
- **Fix:** Split `searchQuery` down to the search bar component (or isolated Zustand selector store), memoized `AppContext` value for genuinely global static values (`user`, `theme`), and moved non-urgent list filtering into `startTransition`. INP dropped from **420ms → 38ms**.
- **Prevention:** Added a CI Lighthouse/Web-Vitals budget gate (`INP < 150ms`) and documented "Context is for DI/low-frequency values, not high-frequency state."

### War Story 4: Stale Price Displayed During Fast Checkout Navigation (Race Condition)
- **Symptom:** Users switching rapidly between "Standard" and "Express" shipping occasionally saw the "Standard" price overwrite the "Express" price right before clicking Pay.
- **Evidence:** Network waterfall confirmed `POST /api/quote?tier=standard` took 1,100ms while `tier=express` returned in 180ms. The earlier slow response resolved last and overwrote state.
- **Root Cause:** A raw `useEffect` fetch lacked `AbortController` or a request generation check.
- **Fix:** Migrated quote fetching to TanStack Query (automatic cancellation + keyed cache by `['quote', cartId, tier]`) and added a guard disabling Pay while `isFetching` is true.
- **Prevention:** Banned raw `fetch` inside `useEffect` via ESLint custom rule in favor of TanStack Query / Server Components.

### War Story 5: Mysterious Unmounting & Lost Input Focus Every Keystroke
- **Symptom:** After extracting a reusable `<SearchField />`, typing a single character blurred the input immediately.
- **Evidence:** React DevTools showed the `<SearchField />` fiber unmounting and remounting with a brand-new instance ID on every keystroke.
- **Root Cause:** `<SearchField />` was accidentally declared *inside* the `Header()` component body (`const SearchField = () => <input ... />`), creating a new component reference on every render so reconciliation saw `prev.type !== next.type`.
- **Fix:** Hoisted `SearchField` to module scope (and passed props explicitly).
- **Prevention:** Enabled `react/no-unstable-nested-components` ESLint rule across the monorepo.

---

## Deep Dive Part E: 26 Additional Senior/Staff Interview Questions & Deep Answers

### Tricky Output-Prediction Puzzles

**Q23. What gets logged when this component mounts?**
```tsx
function Child() {
  console.log("C render");
  useLayoutEffect(() => { console.log("C layout"); return () => console.log("C layout cleanup"); }, []);
  useEffect(() => { console.log("C effect"); return () => console.log("C effect cleanup"); }, []);
  return null;
}
function Parent() {
  console.log("P render");
  useLayoutEffect(() => { console.log("P layout"); }, []);
  useEffect(() => { console.log("P effect"); }, []);
  return <Child />;
}
```
**Answer:** `P render` → `C render` → `C layout` → `P layout` → `C effect` → `P effect`. Rendering is top-down; both `useLayoutEffect` and `useEffect` fire **bottom-up** (child before parent). (In StrictMode dev, React also runs the double mount/cleanup/remount cycle!)

**Q24. What does `count` display after clicking the button once?**
```tsx
const [count, setCount] = useState(0);
const handleClick = () => {
  setCount(count + 1);
  setCount((c) => c + 1);
  setCount(count + 5);
};
```
**Answer:** `5`. Trace the update queue starting from `baseState = 0`:
1. `count + 1` → replaces state with `1` (closed over `count = 0`).
2. `c => c + 1` → receives `1`, returns `2`.
3. `count + 5` → replaces state with `5` (still closed over `count = 0`!).
Had the last line been `c => c + 5`, the result would be `7`.

**Q25. What gets logged in React 18+ when clicking the button?**
```tsx
const [a, setA] = useState(0);
const [b, setB] = useState(0);
console.log("render", a, b);
const onClick = () => {
  setTimeout(() => {
    setA(1);
    setB(2);
  }, 0);
};
```
**Answer:** `render 1 2` (a **single** re-render!). React 18 automatic batching applies inside `setTimeout`, promises, and native event listeners. In React 17, it would have logged `render 1 0` then `render 1 2`.

**Q26. What happens with `flushSync` inside the same handler?**
```tsx
flushSync(() => setA(1));
console.log("after A");
setB(2);
console.log("after B");
```
**Answer:** React synchronously renders & commits `a = 1` **before** logging `"after A"`, then batches `b = 2` for the end of the event handler. Avoid `flushSync` unless you must read fresh DOM geometry immediately after state change.

**Q27. Why does `setState(obj)` after `obj.x = 2` NOT re-render, and when *might* it appear to?**
**Answer:** `Object.is(obj, obj)` is `true`, so React bails out. It might *appear* to work only if a parent or unrelated `setState` triggers a re-render—which then accidentally reads the mutated `obj.x` (causing insidious stale/inconsistent bugs).

### Deep Internals & Architecture

**Q28. Why can `use()` in React 19 be called conditionally while `useState`/`useEffect` cannot?**  
`useState` and `useEffect` read/write sequential nodes from the fiber's `memoizedState` linked list, relying strictly on call order. `use()` does **not** store state in the hook linked list—for a Promise it attaches a wake-up listener and throws a special suspense exception (`SuspenseException`); for Context it calls `readContext(ctx)` which reads straight from the context stack without consuming a hook slot.

**Q29. Explain `useDeferredValue` vs `debounce` (e.g. `lodash.debounce`).**  
- `debounce` waits a **fixed wall-clock delay** (e.g. 300ms) even on a super-fast device, adding artificial latency, and does **not** stop a heavy render from blocking the main thread once the timer fires.
- `useDeferredValue` triggers **immediately** after the urgent render commits, adapts automatically to device speed (instant on fast CPUs), and is **interruptible** because it runs on a Transition lane. Use `debounce` for network API rate-limiting; use `useDeferredValue` for expensive client rendering.

**Q30. What is the difference between `Suspense` fallback on initial load vs inside `startTransition`?**  
On initial load, a suspended component shows the nearest `<Suspense fallback>`. Inside `startTransition`, React **keeps displaying the old committed UI** (with `isPending === true`) instead of tearing it down to a spinner—only falling back if the component suspends *outside* the transition or has never mounted before.

**Q31. How does React handle a component throwing a Promise during Concurrent Rendering?**  
When a Suspense-enabled source throws a Promise, `unwindWork` catches it, locates the nearest ancestor `SuspenseComponent` fiber, attaches a `.then()` retry listener to the Promise (pinging a `RetryLane`), renders the fallback subtree for the boundary, and commits. When the Promise resolves, React retries rendering the boundary's real children.

**Q32. Why does `React.StrictMode` NOT cause double renders in production?**  
All double-invocation checks (`mount → unmount → remount`, double updater/memo calls) are guarded behind `if (__DEV__)` flags that bundlers dead-code-eliminate when `NODE_ENV === "production"`.

**Q33. What are the exact constraints of the React Compiler (React Forget)?**  
It requires code to obey the **Rules of React**: (1) components/hooks must be pure and idempotent during render, (2) props and state must never be mutated after being passed to JSX or hooks, (3) hooks must be called unconditionally at top level. Components that violate rules (e.g., mutating props or ref `.current` during render) are safely skipped by the compiler without breaking behavior.

**Q34. Why did React 17 remove SyntheticEvent pooling?**  
Historically, React recycled `SyntheticEvent` objects across events to reduce GC pressure in old browsers—causing `e.target` to become `null` inside async callbacks unless devs called `e.persist()`. Modern JS engines handle short-lived objects trivially via generational GC, so React 17 dropped pooling entirely.

**Q35. Explain the trade-off between `children` composition and `React.memo`.**  
Passing slow children as JSX `children` prop to a fast-updating wrapper (`<ScrollTracker><ExpensiveTree /></ScrollTracker>`) works **automatically without memoization** because the *parent* above `ScrollTracker` created `<ExpensiveTree />`'s element object reference, so when `ScrollTracker`'s own state changes, `props.children` is strictly `===` to the previous render and React bails out!

**Q36. Why is `key={Math.random()}` catastrophic for performance and UX?**  
Every render generates a new `key`, so React assumes the old element was deleted and a completely new element was inserted—unmounting/remounting the DOM node, losing focus, resetting state, re-running effects, and destroying CSS transitions on every render.

**Q37. How do you handle `useEffect` that needs fresh state/props without restarting a WebSocket or interval?**  
Store the latest callback in a `useRef` updated inside `useLayoutEffect` (or use `useEffectEvent` when stable in your React version). The subscription effect stays keyed only to `[roomId]` and invokes `onMessageRef.current(msg)`.

**Q38. Compare Zustand vs Redux Toolkit vs Jotai vs Context at Staff level.**  
- **Context:** Dependency injection & low-frequency values (theme, auth user, locale). Zero extra bytes, no selectors.
- **Zustand:** Minimal (~1KB), hook-based external store with selectors (`useSyncExternalStore`), great default for global UI state.
- **Redux Toolkit:** Strict unidirectional actions, time-travel/middleware/audit logs, RTK Query integration—best for large enterprise teams with complex cross-slice workflows.
- **Jotai:** Bottom-up atomic state (derived atoms); ideal for fine-grained reactive graphs like spreadsheet cells or form builders.

**Q39. Why does `dangerouslySetInnerHTML` NOT protect against XSS, and how do you safely render rich HTML?**  
React skips escaping entirely and injects the raw string into `innerHTML`. Always sanitize with **DOMPurify** (`DOMPurify.sanitize(html, { USE_PROFILES: { html: true } })`) on the client/server, strip `javascript:` URIs, and enforce a strict Content Security Policy (CSP).

**Q40. Explain the difference between `createRoot` and `hydrateRoot`.**  
`createRoot` mounts a fresh client-side React tree and replaces container contents. `hydrateRoot` attaches React fibers and event listeners to **already-existing server-rendered HTML** without recreating DOM nodes—expecting the initial client render output to match the SSR HTML.

**Q41. How does `ref` callback cleanup work in React 19?**  
```tsx
<div ref={(node) => {
  const observer = new ResizeObserver(cb);
  if (node) observer.observe(node);
  return () => observer.disconnect(); // Runs on unmount or ref change (just like useEffect!)
}} />
```
In React 18 and earlier, React passed `null` to the callback on unmount; React 19 supports returning an explicit cleanup function.

**Q42. What happens when a Server Component throws an error vs a Client Component?**  
If a Server Component throws during rendering, Next.js/React serializes a sanitized error digest (hiding stack traces/secrets in production) to the nearest Client `ErrorBoundary` (`error.tsx`).

**Q43. How would you build a feature-flagged component tree with zero bundle bloat for disabled users?**  
Combine server-side flag evaluation (or dynamic `import()` inside `React.lazy`) so code for disabled flags is **never downloaded** by users outside the rollout percentage.

**Q44. What is the difference between `cloneElement` and Render Props / Compound Components?**  
`cloneElement` is fragile (fails when consumers wrap children in fragments or custom components) and hides implicit prop injection. Modern React favors **Compound Components** backed by Context (`<Tabs><Tabs.List><Tabs.Trigger /></Tabs.List></Tabs>`) or explicit render props.

**Q45. Why can `useId()` NOT be used as a `key` for list items?**  
`useId()` generates a unique deterministic string *per component instance* for accessibility attributes (`htmlFor`, `aria-describedby`). Keys must derive from stable **data identity** so React can track items across reordering.

**Q46. How does React avoid infinite loops when `setState` is called inside `useLayoutEffect`?**  
It doesn't—if unconditionally called, React tracks `NESTED_UPDATE_LIMIT = 50` and throws `Maximum update depth exceeded`. Conditional updates (e.g. measuring DOM height once and only updating if `Math.abs(next - prev) > 1`) are safe.

**Q47. What is Hydration Mismatch in selective hydration with `<Suspense>`?**  
Even if a `<Suspense>` child hydrates later, its initial HTML must match its client render output. If one branch mismatches, React logs an error and falls back to client-rendering *just that Suspense boundary* (rather than blowing away the whole page!).

**Q48. How do you test React hooks and async UI properly in Vitest + React Testing Library?**  
Test **user-visible behavior**, not implementation details: query by `getByRole`/`getByLabelText`, use `userEvent.setup()`, await async transitions with `findBy*`/`waitFor`, mock network boundaries with MSW (Mock Service Worker) instead of mocking `useEffect` or internal hook state.

---

## Deep Dive Part F: Hands-On Machine Coding Challenges (with Complete Solutions)

### Challenge 1: Fixed-Height Virtualized Infinite-Scroll List (Zero Dependencies)

**Prompt:** Render 100,000 rows smoothly at 60fps with overscan buffering, keyboard navigation (`ArrowDown`/`ArrowUp`), and an infinite-scroll callback when approaching the bottom.

```tsx
import React, { useCallback, useMemo, useRef, useState } from "react";

interface VirtualListProps<T> {
  items: ReadonlyArray<T>;
  itemHeight: number;
  containerHeight: number;
  overscan?: number;
  hasMore?: boolean;
  onLoadMore?: () => void;
  renderItem: (item: T, index: number, isActive: boolean) => React.ReactNode;
}

export function VirtualList<T>({
  items,
  itemHeight,
  containerHeight,
  overscan = 5,
  hasMore = false,
  onLoadMore,
  renderItem,
}: VirtualListProps<T>) {
  const [scrollTop, setScrollTop] = useState(0);
  const [activeIndex, setActiveIndex] = useState(0);
  const containerRef = useRef<HTMLDivElement>(null);
  const loadingGuardRef = useRef(false);

  const totalHeight = items.length * itemHeight;

  const { startIndex, endIndex, visibleItems } = useMemo(() => {
    const start = Math.max(0, Math.floor(scrollTop / itemHeight) - overscan);
    const visibleCount = Math.ceil(containerHeight / itemHeight) + overscan * 2;
    const end = Math.min(items.length - 1, start + visibleCount);
    return {
      startIndex: start,
      endIndex: end,
      visibleItems: items.slice(start, end + 1),
    };
  }, [scrollTop, itemHeight, containerHeight, overscan, items]);

  const handleScroll = useCallback(
    (e: React.UIEvent<HTMLDivElement>) => {
      const top = e.currentTarget.scrollTop;
      setScrollTop(top);
      // Trigger infinite scroll when within 3 viewport heights of the bottom
      if (hasMore && onLoadMore && !loadingGuardRef.current) {
        const remaining = totalHeight - (top + containerHeight);
        if (remaining < containerHeight * 2) {
          loadingGuardRef.current = true;
          onLoadMore();
          setTimeout(() => { loadingGuardRef.current = false; }, 300);
        }
      }
    },
    [hasMore, onLoadMore, totalHeight, containerHeight]
  );

  const handleKeyDown = (e: React.KeyboardEvent<HTMLDivElement>) => {
    if (e.key !== "ArrowDown" && e.key !== "ArrowUp") return;
    e.preventDefault();
    const next = e.key === "ArrowDown"
      ? Math.min(items.length - 1, activeIndex + 1)
      : Math.max(0, activeIndex - 1);
    setActiveIndex(next);

    const el = containerRef.current;
    if (!el) return;
    const itemTop = next * itemHeight;
    if (itemTop < el.scrollTop) el.scrollTop = itemTop;
    else if (itemTop + itemHeight > el.scrollTop + containerHeight) {
      el.scrollTop = itemTop + itemHeight - containerHeight;
    }
  };

  return (
    <div
      ref={containerRef}
      role="listbox"
      tabIndex={0}
      onScroll={handleScroll}
      onKeyDown={handleKeyDown}
      style={{ height: containerHeight, overflowY: "auto", position: "relative" }}
    >
      <div style={{ height: totalHeight, position: "relative" }}>
        <div style={{ transform: `translateY(${startIndex * itemHeight}px)` }}>
          {visibleItems.map((item, offset) => {
            const index = startIndex + offset;
            return (
              <div
                key={index}
                role="option"
                aria-selected={index === activeIndex}
                aria-setsize={items.length}
                aria-posinset={index + 1}
                style={{ height: itemHeight, boxSizing: "border-box" }}
                onClick={() => setActiveIndex(index)}
              >
                {renderItem(item, index, index === activeIndex)}
              </div>
            );
          })}
        </div>
      </div>
      {hasMore && endIndex >= items.length - 1 && (
        <div style={{ padding: 12, textAlign: "center" }}>Loading more…</div>
      )}
    </div>
  );
}
```

**Complexity:** Time **O(visibleRows)** per scroll frame (constant ~25–35 DOM nodes even for 1,000,000 rows). Uses GPU-composited `transform: translateY(...)` instead of layout-thrashing `top`.

---

### Challenge 2: Debounced Async Autocomplete Combobox (Cache, Abort & Full ARIA)

**Prompt:** Build an accessible search autocomplete with debouncing, in-memory query cache, race-condition cancellation, keyboard arrow navigation, and Enter/Escape support.

```tsx
import React, { useEffect, useId, useRef, useState } from "react";

interface Option {
  id: string;
  label: string;
}

interface AutocompleteProps {
  placeholder?: string;
  fetchOptions: (query: string, signal: AbortSignal) => Promise<Option[]>;
  onSelect: (option: Option) => void;
  debounceMs?: number;
}

export function Autocomplete({
  placeholder = "Search…",
  fetchOptions,
  onSelect,
  debounceMs = 250,
}: AutocompleteProps) {
  const [query, setQuery] = useState("");
  const [options, setOptions] = useState<Option[]>([]);
  const [open, setOpen] = useState(false);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [activeIdx, setActiveIdx] = useState(-1);

  const listId = useId();
  const cacheRef = useRef(new Map<string, Option[]>());

  useEffect(() => {
    const trimmed = query.trim();
    if (!trimmed) {
      setOptions([]);
      setLoading(false);
      setError(null);
      return;
    }

    const cached = cacheRef.current.get(trimmed);
    if (cached) {
      setOptions(cached);
      setOpen(true);
      setError(null);
      return;
    }

    const controller = new AbortController();
    const timer = setTimeout(async () => {
      setLoading(true);
      setError(null);
      try {
        const res = await fetchOptions(trimmed, controller.signal);
        if (!controller.signal.aborted) {
          cacheRef.current.set(trimmed, res);
          setOptions(res);
          setOpen(true);
          setActiveIdx(res.length > 0 ? 0 : -1);
        }
      } catch (err) {
        if (!controller.signal.aborted) {
          setError(err instanceof Error ? err.message : "Failed to load");
        }
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    }, debounceMs);

    return () => {
      clearTimeout(timer);
      controller.abort();
    };
  }, [query, fetchOptions, debounceMs]);

  const selectOption = (option: Option) => {
    setQuery(option.label);
    setOpen(false);
    setActiveIdx(-1);
    onSelect(option);
  };

  const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === "ArrowDown") {
      e.preventDefault();
      setOpen(true);
      setActiveIdx((i) => Math.min(options.length - 1, i + 1));
    } else if (e.key === "ArrowUp") {
      e.preventDefault();
      setActiveIdx((i) => Math.max(0, i - 1));
    } else if (e.key === "Enter" && open && activeIdx >= 0 && options[activeIdx]) {
      e.preventDefault();
      selectOption(options[activeIdx]);
    } else if (e.key === "Escape") {
      setOpen(false);
      setActiveIdx(-1);
    }
  };

  return (
    <div style={{ position: "relative", width: 320 }}>
      <input
        type="text"
        role="combobox"
        aria-expanded={open}
        aria-controls={listId}
        aria-autocomplete="list"
        aria-activedescendant={activeIdx >= 0 ? `${listId}-opt-${activeIdx}` : undefined}
        value={query}
        placeholder={placeholder}
        onChange={(e) => setQuery(e.target.value)}
        onKeyDown={handleKeyDown}
        onBlur={() => setTimeout(() => setOpen(false), 120)}
        style={{ width: "100%", padding: "8px 12px" }}
      />
      {loading && <div role="status">Searching…</div>}
      {error && <div role="alert">{error}</div>}
      {open && options.length > 0 && (
        <ul
          id={listId}
          role="listbox"
          style={{
            position: "absolute",
            insetInline: 0,
            margin: 0,
            padding: 4,
            listStyle: "none",
            background: "#fff",
            border: "1px solid #ddd",
            maxHeight: 240,
            overflowY: "auto",
          }}
        >
          {options.map((opt, idx) => (
            <li
              key={opt.id}
              id={`${listId}-opt-${idx}`}
              role="option"
              aria-selected={idx === activeIdx}
              onMouseDown={() => selectOption(opt)}
              onMouseEnter={() => setActiveIdx(idx)}
              style={{
                padding: "6px 10px",
                cursor: "pointer",
                background: idx === activeIdx ? "#eef2ff" : "transparent",
              }}
            >
              {opt.label}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

---

# Crack the Interview: 2025–2026 Deep Research Expansion

> [!IMPORTANT]
> This appendix focuses on **React 19 + stable React Compiler** interview expectations in 2025–2026: what actually changed from React 18, how interviewers test mental models instead of memorized API lists, and verbatim scripts you can deliver under time pressure.

## 1. 2025–2026 Breaking Shifts & Modern Interview Signals

### React 18 vs React 19 (2025–2026) Comparison Table

| Area | React 18 (Legacy Interview Answer) | React 19 (2025–2026 Bar-Raiser Answer) | What Signal Interviewers Look For |
|---|---|---|---|
| **Async mutations & forms** | Manual `useState` for `isLoading`, `error`, `data` + `onSubmit` + `e.preventDefault()` | **Actions** as a first-class primitive (`startTransition(async () => ...)`, `<form action={fn}>`, `formAction`) | Understands transitions coordinate pending state, error handling, optimistic UI, and form reset automatically |
| **Action state hook** | `useFormState` from `react-dom` | `useActionState(fn, initialState, permalink?)` from `react` returning `[state, formAction, isPending]` | Knows the hook moved to core `react` and provides built-in `isPending` |
| **Form pending state** | Prop-drilling `isSubmitting` from parent form to submit button | `useFormStatus()` inside a **descendant** component of `<form>` | Avoids the #1 trap: calling `useFormStatus()` in the same component that renders `<form>` |
| **Optimistic UI** | Manual local copy + `try/catch` rollback + stale closure bugs | `useOptimistic(sourceState, updateFn)` inside a transition/action with automatic rollback when the async action settles or fails | Explains *why* optimistic state only survives for the lifetime of the transition |
| **Reading Promises & Context** | `useEffect` fetch-on-render waterfalls + unconditional `useContext` | **`use(promiseOrContext)`** — callable conditionally inside `if`/loops; integrates with Suspense & Error Boundaries | Knows `use()` is **not** subject to the Rules of Hooks for conditionals, and why creating a promise inline inside render loops Suspense |
| **Memoization** | Manual `useMemo`, `useCallback`, `React.memo` everywhere | **Stable React Compiler** auto-memoizes standard components and hooks at build time | Knows manual memoization is mostly obsolete for standard paths, *and* knows compiler bailouts / Rules of React / `"use no memo"` |
| **Ref forwarding** | `forwardRef((props, ref) => ...)` boilerplate | `ref` passed as a regular prop to function components + ref cleanup return function | Understands cleaner DX and unmount cleanup callbacks on callback refs |
| **Context Provider** | `<MyContext.Provider value={v}>` | `<MyContext value={v}>` directly (`.Provider` deprecated path) | Signals hands-on React 19 production familiarity |
| **Document metadata & assets** | `react-helmet` or framework-only workarounds | Native `<title>`, `<meta>`, `<link>` hoisting + stylesheet precedence & async script dedup | Understands React 19 manages `<head>` ordering in client and streaming SSR |

### Real Migration Gotchas Interviewers Love to Probe

1. **Creating a Promise inside Render for `use(promise)`**:
   If a client component writes `const data = use(fetch('/api/items').then(r => r.json()))` directly in render, every re-render/retry creates a brand-new Promise identity → infinite Suspense loop. Fix: create/cache the promise **outside** render (Server Component prop, module/query cache, or loader).
2. **`useFormStatus()` returns `{ pending: false }` permanently**:
   When placed in the same component that renders `<form action={action}>`, `useFormStatus()` searches *upward* for an ancestor `<form>`, misses the one it renders itself, and silently returns inactive status. Extract `<SubmitButton />` as a child component.
3. **`useOptimistic` "snaps back" immediately**:
   Calling `addOptimistic(item)` outside a Transition (`startTransition` / `<form action>`) causes React to discard the optimistic value on the very next render with no pending boundary holding it. Always update optimistic state inside an Action/Transition alongside the async mutation.
4. **React Compiler Bailouts on Impure Code**:
   The compiler assumes components obey the **Rules of React** (pure render, immutable props/state, no mutating values after passing them to JSX/hooks). Mutating an object passed to props or reading mutable refs during render breaks automatic memoization or causes subtle stale-UI bugs until you fix purity (or opt out with `"use no memo"` during incremental migration).
5. **Unintended Form Reset in React 19 `<form action={fn}>`**:
   React 19 automatically resets uncontrolled inputs inside a `<form>` after an Action succeeds. Great for create forms, surprising for filter/search forms or validation errors where you need to return previous values from `useActionState` to repopulate controlled/default values.
6. **`useEffect` Cleanup vs Ref Callback Cleanup**:
   Returning a function from a `ref` callback in React 19 acts as a cleanup function on unmount/ref change. Old code like `ref={el => (myRef.current = el)}` accidentally returns `el` (Wait: TypeScript flags non-`void`/non-function returns now!). Use braces: `ref={el => { myRef.current = el; }}`.
7. **Concurrent Error Handling for Actions**:
   Unhandled rejections thrown inside an Action bubble to the nearest Error Boundary (no more silent swallowed errors in `onClick` async handlers), whereas expected validation errors should be *returned* as state via `useActionState`.

---

## 2. 10 Verbatim "60-Second Answer vs 3-Minute Deep-Dive" Scripts

### Q1. How do React 19 Actions change the way we handle mutations and forms?
- **60-Second Answer**:
  > "In React 18, handling an async mutation meant wiring three manual states—`isLoading`, `error`, and `data`—plus preventing default form submission and fighting race conditions. React 19 promotes async functions inside Transitions to **Actions**. When you pass an async function to `startTransition` or `<form action={fn}>`, React automatically tracks pending status, batches state updates so the UI stays responsive, surfaces thrown errors to Error Boundaries, integrates with `useOptimistic`, and resets uncontrolled forms on success. Paired with `useActionState`, it turns form and mutation lifecycle boilerplate into a single declarative primitive."
- **3-Minute Deep-Dive**:
  > "Under the hood, React 19 allows `startTransition(async () => { ... })`. Before React 19, transitions only wrapped synchronous `setState` calls; any `setState` after an `await` escaped the transition unless you re-wrapped it. Now React tracks the async transition lifetime. For forms, `<form action={fn}>` gives you a `FormData` object directly, works seamlessly with Server Actions in frameworks like Next.js *and* plain client-side async functions in SPAs, and supports progressive enhancement when wired to a server endpoint. `useActionState(action, initialState)` gives you `[state, formAction, isPending]`, where `state` holds the last returned value (great for structured field validation errors without triggering Error Boundaries). Meanwhile, `useFormStatus()` lets deeply nested buttons read the ancestor form's `{ pending, data, method, action }` without prop-drilling. The key architectural win is **interruptibility and consistency**: concurrent renders don't tear, double-clicks are easy to guard via `isPending`, and error vs validation paths are cleanly separated."

### Q2. Explain `useOptimistic` and how automatic rollback works.
- **60-Second Answer**:
  > "`useOptimistic(canonicalState, updateFn)` lets you project an immediate, temporary UI state while an async Action is in flight. You call the setter inside a transition/action right before awaiting the server request. While the transition is pending, React renders the optimistic projection. The moment the async action resolves *or throws*, React automatically discards the temporary optimistic layer and renders whatever the canonical `sourceState` is—giving you zero-boilerplate rollback on failure."
- **3-Minute Deep-Dive**:
  > "Think of `useOptimistic` as a transient overlay stacked on top of a source-of-truth state (`props`, `useState`, or server-revalidated data). Its signature is `const [optimisticState, addOptimistic] = useOptimistic(state, (currentState, optimisticValue) => nextState)`. Crucially, `addOptimistic` does **not** mutate `state`. It queues an optimistic update tied to the active transition. If two optimistic actions overlap (say, toggling two likes rapidly), React replays the reducer `updateFn` sequentially on top of the latest canonical `state` as each action settles, avoiding the classic 'last response wins and clobbers the other item' bug. For rollback: if the request fails, you simply don't update `canonicalState` (and optionally show a toast or return an error via `useActionState`); once the transition finishes, React drops the overlay and the UI naturally reverts. If you call `addOptimistic` *outside* a transition, there's no active pending lifetime, so React immediately throws it away on the next commit."

### Q3. How does `use(promiseOrContext)` differ from traditional Hooks?
- **60-Second Answer**:
  > "`use()` is a React 19 API—not a traditional Hook—that reads the value of a Promise or a Context during render. Its headline difference is that it can be called **conditionally**, inside `if` branches, early returns, or loops, while still participating in React's rendering model. When passed a pending Promise, `use()` integrates with the nearest `<Suspense>` boundary to show a fallback and with `<ErrorBoundary>` if it rejects. When passed a Context, it behaves like `useContext` but unlocks conditional subscriptions."
- **3-Minute Deep-Dive**:
  > "Why couldn't `useState` or `useContext` be conditional? Because traditional hooks rely on a positional linked list on the Fiber node; skipping a hook shifts every subsequent slot. Context reads don't allocate mutable per-instance state slots the same way, and Promises suspend execution by throwing/unwinding to the nearest Suspense boundary before returning. That's why `use()` relaxes the call-order rule for conditionals and loops—*though it must still be called inside a component or custom hook, never inside `try/catch` for Promises*. The biggest footgun is **promise stability**: if a Client Component creates a new Promise on every render (`use(fetch(...))`), React re-suspends forever. In production, the promise is either created in a Server Component and streamed down as a prop, or retrieved from a caching layer (like TanStack Query or a memoized cache keyed by params). Also note: for conditional Context reading, if a component early-returns before `use(ThemeContext)`, React avoids subscribing that render path to unnecessary theme updates."

### Q4. With the stable React Compiler, should we stop writing `useMemo`, `useCallback`, and `React.memo`?
- **60-Second Answer**:
  > "For standard application code running under the React Compiler, **yes—mostly**. The compiler analyzes your component's data flow at build time and inserts fine-grained memoization automatically, eliminating most manual `useMemo`, `useCallback`, and `React.memo` boilerplate and the stale-dependency bugs that come with it. However, manual memoization still has two narrow roles: explicit **semantic guarantees** (for instance, keeping an object reference stable as a key or effect trigger for a non-React library), and files that bail out of compilation because they violate the Rules of React."
- **3-Minute Deep-Dive**:
  > "Historically, React re-rendered subtrees top-down whenever parent state changed, and developers had to hand-maintain dependency arrays to prevent expensive recomputations or broken `React.memo` references. One forgotten unstable object literal (`style={{ color: 'red' }}` or `onClick={() => ...}`) silently invalidated the entire optimization. The React Compiler turns React's mental model—'UI is a pure function of state'—into a build-time optimization pass. It memoizes *sub-expressions* and JSX outputs individually, not just whole components. When does it **bail out**? Whenever a file breaks the Rules of React: mutating props/state in place, calling hooks conditionally (excluding `use`), accessing `ref.current` during render, or dynamic code patterns the static analyzer can't prove pure. During large-scale migrations, teams enable ESLint rules for the compiler, fix pure violations incrementally, and use `"use no memo"` as a temporary surgical escape hatch. And remember: the compiler makes *re-renders cheap*; it doesn't replace good architecture (colocating state, virtualizing 10,000-row lists, fixing N+1 network calls)."

### Q5. When should state live in React vs URL vs Server Cache vs Global Store?
- **60-Second Answer**:
  > "I categorize state by **ownership and shareability**. Ephemeral UI state (modal open, hover, draft input) belongs in local `useState`/`useReducer`. Shareable navigation state (filters, sort, pagination, active tab) belongs in the **URL**. Remote async data belongs in a **server-state cache** (Server Components, TanStack Query, SWR) with invalidation—not duplicated into Redux/Zustand. Only genuinely cross-cutting, client-only global state (e.g., rich-text editor workspace, shopping cart draft, notification queue) justifies a global client store like Zustand or Context."
- **3-Minute Deep-Dive**:
  > "Most performance and consistency bugs in React apps come from misclassifying server state as client state. If you fetch `/api/users` and copy the array into Zustand, you now own stale-data invalidation, loading/error states, deduplication, retry logic, and optimistic rollbacks by hand. Instead, treat the URL as your source of truth for view parameters (so refreshing or pasting a link preserves exact state), Server Components / query caches for remote data, and `useState` colocated as close as possible to the leaf that reads it. For Context, split *frequently changing* values (cursor position, live timer) from *rarely changing* values (auth user, theme, locale), or use a selector-based store so unrelated consumers don't re-render on every tick. Under React 19 + Compiler, colocation + server cache eliminates 80% of the global store boilerplate teams used to ship."

### Q6. Walk through Reconciliation, Fiber, and how Concurrent Rendering actually pauses work.
- **60-Second Answer**:
  > "Fiber is React's incremental reconciliation engine. Each React element corresponds to a mutable Fiber node forming a linked tree (`child`, `sibling`, `return`). Because reconciliation walks a linked list instead of the JS call stack, React can pause work during the **Render phase** when a higher-priority event (like typing or clicking) arrives, yield to the browser, and later resume or discard the work-in-progress tree. Only the **Commit phase**—applying DOM mutations and running layout/effects—is synchronous and uninterruptible so the user never sees a half-updated UI."
- **3-Minute Deep-Dive**:
  > "React maintains two trees: the **current** tree (what's on screen) and the **workInProgress** tree (double-buffered off-screen via `alternate` pointers). During the Render phase, React computes diffs using `type` and `key`—that's why changing `key` forces unmount/remount while index keys corrupt state on reorder/insert. Priorities are tracked via **Lanes** (bitmasks): discrete user input (clicks, keypresses) gets sync/urgent lanes, while `startTransition` marks updates as transition lanes that can be interrupted and re-rendered if newer input arrives. Because Render can run multiple times or be thrown away, **side effects during render are forbidden**—which is the exact invariant the React Compiler relies on too. Once the workInProgress tree finishes, React executes the Commit phase in sub-phases: before mutation, DOM mutation (atomic swap of `root.current = finishedWork`), and layout (`useLayoutEffect` runs synchronously before paint, whereas `useEffect` is scheduled asynchronously after paint)."

### Q7. How do you diagnose and fix a slow React app in production (before blindly memoizing)?
- **60-Second Answer**:
  > "I measure first with React DevTools Profiler and Chrome Performance tab to distinguish **render cost** from **DOM/layout cost** from **network waterfalls**. Usually, the biggest wins aren't memoization—they're moving state down to stop root re-renders, fixing unnecessary `useEffect` cascades (derived state computed in render), virtualizing huge lists, lazy-loading heavy subtrees, and wrapping expensive filter updates in `useTransition` so input stays responsive (low INP)."
- **3-Minute Deep-Dive**:
  > "I follow a 4-step triage: **(1) Measure INP / long tasks**: In Chrome Performance, look at whether the >50ms frame is spent in React JS (`render`), style/layout thrashing, or GC. **(2) Eliminate wasted commits**: In React DevTools Profiler ('Highlight updates' + Flamegraph 'Why did this render?'), look for wide root commits caused by high-frequency state in a top-level Context or Layout wrapper. Fix by colocation or composition (`children` prop). **(3) Eliminate waterfalls & effect chains**: Replace `useState` + `useEffect` derived data with plain render calculations. **(4) Constrain DOM size & responsiveness**: Virtualize tables/lists with >200 complex rows, and use `useTransition` / `useDeferredValue` so keystrokes commit immediately while heavy filtered results render interruptibly in the background. Only *after* those structural fixes do I inspect whether an isolated expensive computation needs profiling or compiler verification."

### Q8. Explain the difference between `useEffect`, `useLayoutEffect`, and why "You Might Not Need an Effect" is a senior signal.
- **60-Second Answer**:
  > "`useEffect` runs asynchronously *after* the browser paints, so it won't block visual updates—ideal for synchronizing with external systems (subscriptions, timers, analytics). `useLayoutEffect` runs synchronously *after* DOM mutations but *before* paint—ideal only when you must measure DOM layout (`getBoundingClientRect`) and adjust position/size to prevent visual flicker. A huge senior signal is **not** using `useEffect` for derived state, event handling, or resetting state when a prop changes—those belong in render, event handlers, or `key` resets."
- **3-Minute Deep-Dive**:
  > "Every unnecessary `useEffect` triggers a **double-render tax**: React paints stale state, runs the effect, calls `setState`, and immediately re-renders and re-paints. Examples: (a) `filteredItems` computed from `items` and `query` → compute directly in render. (b) POSTing a form when `submitted` state flips to `true` → run it in the event handler or React 19 Action. (c) Clearing `comment` input when `userId` changes → pass `key={userId}` to the child component so React cleanly resets its internal state. For `useLayoutEffect`, warn about two gotchas: it delays first paint if work is heavy, and it emits warnings during SSR because the server has no layout/DOM (use CSS whenever possible, or gate measurement to client mounts). Also remember React Strict Mode double-invokes Effects in development to prove your cleanup function actually tears down subscriptions and aborts stale fetches."

### Q9. How do you handle race conditions in client-side async fetching?
- **60-Second Answer**:
  > "Classic race condition: user searches `'r'`, then `'re'`, and the slower `'r'` response arrives *after* `'re'` and overwrites the UI. Inside `useEffect`, prevent this with an **`AbortController`** (canceling the in-flight HTTP request and ignoring `AbortError`) or a boolean `let ignore = false` cleanup flag. Even better in 2025–2026: offload server fetching to Server Components, React 19 `use()` with stable cached promises, or a query library (TanStack Query / SWR) that tracks request keys and cancels/ignores stale responses automatically."
- **3-Minute Deep-Dive**:
  > "`AbortController` beats a plain `ignore` boolean when requests are expensive on the backend because it actually aborts the network transfer and frees server/browser resources; the `ignore` flag only drops the response client-side. Always guard your `catch` block with `if (err.name === 'AbortError') return;` so cancellation doesn't flash an error state. Also distinguish **race conditions** (out-of-order responses) from **redundant requests** (missing debounce/throttle) and **retry loops** (stale error states). In React 19, if you trigger mutations via `useActionState` or `startTransition`, keep in mind that Actions run sequentially for form submissions in React's action queue—avoiding the most common concurrent mutation overwrite bugs automatically."

### Q10. How do Error Boundaries and Suspense work together for resilient React UIs?
- **60-Second Answer**:
  > "Suspense declaratively catches **pending async states** (promises/lazy chunks) and shows a fallback; Error Boundaries declaratively catch **render, lifecycle, and rejected Action/Suspense errors** and show a recovery UI. Together, you wrap independent page regions in paired `<ErrorBoundary fallback={...}><Suspense fallback={...}>` boundaries so one slow or failing widget degrades gracefully instead of crashing the whole app."
- **3-Minute Deep-Dive**:
  > "Granularity matters. Putting a single Suspense + ErrorBoundary at the app root creates an all-or-nothing loading screen and blank-page crashes. Putting them around every micro-component creates popcorn-style layout jitter. The sweet spot is **meaningful user regions** (header stays instant, main content skeletonizes together, sidebar recommendation widget fails independently with a Retry button). Note the key limitation: Error Boundaries still require a class component (or a battle-tested wrapper like `react-error-boundary`) and do **not** catch errors inside regular synchronous/async `onClick` event handlers unless wrapped in a Transition/Action or explicitly re-thrown into state. With `react-error-boundary`, pass `resetKeys={[routeId]}` so navigating away automatically clears the failed boundary state."

---

## 3. 6 Interviewer Follow-Up Trap Chains

### Trap Chain 1: `useOptimistic` Rollback Illusion
- **Initial Q**: "How do you build an instant 'Like' toggle with React 19?"
- **Trap Follow-Up 1**: "You called `addOptimistic(!liked)` inside `onClick` and awaited `fetch('/api/like')`. Why does the UI flicker back to unliked immediately?"
  - *Trap*: Thinking `useOptimistic` persists state on its own until you call another setter.
- **Trap Follow-Up 2**: "Okay, you wrapped it in `startTransition`. Now the user clicks Like twice rapidly and the first request fails while the second succeeds. What does the UI show?"
  - *Trap*: Assuming naive manual rollback overwrites the second request.
- **Winning Answer**:
  > "`useOptimistic` only lives for the duration of an active **Transition/Action**—outside `startTransition`, React immediately discards the optimistic overlay on the next render. Inside `startTransition(async () => { addOptimistic(next); const saved = await api(next); setCanonical(saved); })`, React tracks overlapping optimistic updates via its transition queue and replays `updateFn` on top of the latest canonical state when each settles. If the first request throws and doesn't update canonical state, the second request's confirmed canonical state wins cleanly without stale rollback clobbering it."

### Trap Chain 2: `use()` Infinite Suspense Loop
- **Initial Q**: "Can you replace `useEffect` data fetching with React 19's `use()`?"
- **Trap Follow-Up 1**: "You wrote `const posts = use(fetch('/api/posts').then(r => r.json()))` inside your component. What happens in the browser?"
  - *Trap*: Assuming React automatically memoizes the `fetch` call like a cache.
- **Trap Follow-Up 2**: "What if you wrap `use(promise)` inside `try { ... } catch (e) { ... }` to handle HTTP 500s?"
  - *Trap*: Treating `use()` like `await` inside an `async` function.
- **Winning Answer**:
  > "First, `fetch(...)` inside render creates a **new Promise identity on every retry**, causing an infinite Suspense loop and a DDoS against your own API. You must pass a cached/stable promise (from a Server Component prop, loader, or query cache keyed by params). Second, you **cannot** wrap `use()` in `try/catch`—React forbids calling `use()` inside `try/catch` because suspension and rejection propagate to the nearest `<Suspense>` and `<ErrorBoundary>` boundaries. Use an `<ErrorBoundary>` for rejections."

### Trap Chain 3: React Compiler Doesn't Fix Bad Architecture
- **Initial Q**: "Now that React Compiler is stable, are all React performance bugs solved?"
- **Trap Follow-Up 1**: "A dashboard renders a 5,000-row table and typing into the search box lags for 300ms even with React Compiler enabled. Why?"
  - *Trap*: Blaming the compiler or blindly adding `useMemo` back.
- **Trap Follow-Up 2**: "You also notice one file still re-renders every child on every parent tick despite the compiler being on. What's the first thing you check?"
  - *Trap*: Turning off the compiler repo-wide.
- **Winning Answer**:
  > "The compiler makes *unchanged subtrees* skip re-rendering; it can't shrink the cost of 5,000 *actually changing* DOM nodes during a filter. Fix that structurally with **virtualization** (only mounting visible rows), **`useTransition` / `useDeferredValue`** (keeping the search keystroke urgent while filtering is interruptible), and pagination/server filtering. For the file that didn't memoize, check the compiler ESLint diagnostics for a **Rules of React violation** (mutating props/state in place, reading `ref.current` in render) causing a silent bailout—fix purity rather than disabling the compiler globally."

### Trap Chain 4: `useFormStatus` Silent Failure
- **Initial Q**: "How do you disable a submit button while a React 19 form Action is submitting?"
- **Trap Follow-Up 1**: "You put `const { pending } = useFormStatus()` at the top of `<SignupForm />`, right above `<form action={signupAction}>`. Users can still double-click Submit. Why?"
  - *Trap*: Thinking `useFormStatus` binds to the `<form>` returned by the same component.
- **Trap Follow-Up 2**: "Now you extract `<SubmitButton />`, and it works. Can you call `setError` from `useFormStatus()` if the server rejects the email?"
  - *Trap*: Confusing `useFormStatus` (pending metadata) with `useActionState` (returned action state).
- **Winning Answer**:
  > "`useFormStatus()` only reads the status of an **ancestor `<form>`**—if placed in the same component that renders `<form>`, it always returns `{ pending: false }`. Extract `<SubmitButton />` as a child inside `<form>`. And `useFormStatus()` only exposes `{ pending, data, method, action }`; server validation errors belong in **`useActionState`**, whose first tuple element returns the structured error object while also providing `isPending` at the form component level."

### Trap Chain 5: Keys and State Destruction / Corruption
- **Initial Q**: "Why does React require a `key` prop on lists?"
- **Trap Follow-Up 1**: "A list uses `key={index}` and items only display plain text—no inputs. Could anything still go wrong when inserting a new item at the top?"
  - *Trap*: Thinking index keys are safe whenever there are no `<input>` elements.
- **Trap Follow-Up 2**: "On the flip side, when is intentionally *changing* a `key` actually a feature?"
  - *Trap*: Treating `key` strictly as a `.map()` list-item prop.
- **Winning Answer**:
  > "Even without inputs, index keys break CSS transitions, focus positions, hover/expand toggles, and any child component with internal state (checkboxes, tooltips, fetched avatars) because React matches old index `0` to the new item at index `0` and mutates props instead of moving the node. Conversely, intentionally changing `key={userId}` on a single non-list component like `<ProfileEditor key={userId} user={user} />` is the cleanest React idiom to **reset all local state** on entity change without a fragile `useEffect` reset cascade."

### Trap Chain 6: Stale Closure Inside Effects / Event Listeners
- **Initial Q**: "A `setInterval` inside `useEffect(..., [])` increments `count` from `0` to `1` and then stays stuck at `1` forever. Why?"
- **Trap Follow-Up 1**: "If you add `count` to the dependency array, it works—why is that still a subtle bug for a timer?"
  - *Trap*: Missing that the interval is torn down and recreated every single tick, causing timer drift.
- **Trap Follow-Up 2**: "What if the callback inside the interval needs to read *multiple* changing props/state values without restarting the timer?"
  - *Trap*: Dumping everything into dependency arrays or disabling `exhaustive-deps` blindly.
- **Winning Answer**:
  > "The empty `[]` dependency array closes over the initial render's `count = 0`, so `setCount(count + 1)` always computes `0 + 1`. Adding `count` to deps destroys and restarts `setInterval` every second, drifting timing and wasting work. For self-contained state updates, use the **functional updater** `setCount(c => c + 1)`. When an effect truly needs the latest value of external props/state *without* restarting the subscription/timer, keep the latest callback in a ref (or use React's Effect Event pattern where available) rather than suppressing `exhaustive-deps`."

---

## 4. Leveling / Bar-Raiser Rubric (Mid vs Senior vs Staff)

| Dimension | Mid-Level (Strong Hire) | Senior (Strong Hire) | Staff (Bar-Raiser Strong Hire) | Reject Signal (Any Level) |
|---|---|---|---|---|
| **React 19 Mental Model** | Uses `useActionState`, `useOptimistic`, `use()` correctly with minimal hints | Explains *why* Actions/Transitions coordinate pending, error, and rollback lifetimes | Designs reusable mutation/data-fetching architecture & migration strategy across React 18→19 | Confuses `useFormStatus` placement, loops `use(fetch())`, still teaches `forwardRef`/`useFormState` as current |
| **Performance & Compiler** | Knows React Compiler auto-memoizes; avoids obvious unnecessary re-renders | Diagnoses INP/flamegraphs before optimizing; distinguishes render vs DOM vs network cost | Sets team guardrails (Rules of React linting, virtualization thresholds, `"use no memo"` exit criteria) | Reaches blindly for `useMemo`/`useCallback` everywhere without profiling or understanding referential cost |
| **State Architecture** | Colocates local state; avoids prop drilling past 2–3 levels | Cleanly separates UI state, URL state, server cache, and global client store | Prevents accidental dual-sources-of-truth across micro-frontends / multi-team apps | Duplicates API responses into Redux/Context and syncs them with `useEffect` chains |
| **Reliability & DX** | Writes clean Error Boundaries, Suspense fallbacks, and accessible forms | Handles abortable fetches, optimistic conflicts, and meaningful loading-boundary granularity | Establishes observability (ErrorBoundary reporting, Web Vitals/INP budgets, strict TS/a11y gates) | Ignores race conditions, uses `key={index}` on dynamic lists, swallows errors in `catch {}` |

---

## 5. Night-Before-Interview Rapid-Fire Flashcards (20 Q→A)

1. **Q:** What does `useActionState` return? → **A:** `[state, formAction, isPending]` (imported from `react`, replaces `react-dom`'s `useFormState`).
2. **Q:** Where must `useFormStatus()` be called? → **A:** Inside a **child component** rendered inside `<form>`, never in the component that renders `<form>`.
3. **Q:** What happens to uncontrolled inputs when a React 19 `<form action={fn}>` succeeds? → **A:** React automatically resets the form.
4. **Q:** Why must `addOptimistic` be called inside a Transition/Action? → **A:** Because `useOptimistic` overlays state only for the lifetime of the pending transition; otherwise it reverts immediately.
5. **Q:** Can `use()` be called inside an `if` statement or loop? → **A:** Yes—for both Promises and Contexts (though never inside `try/catch` for Promises).
6. **Q:** What causes an infinite loop with `use(promise)`? → **A:** Creating a new Promise directly inside render without caching or passing a stable promise reference.
7. **Q:** Does React 19 still require `forwardRef` for function components? → **A:** No—`ref` is passed as a regular prop (and callback refs can return a cleanup function).
8. **Q:** How do you render a Context provider in React 19? → **A:** `<MyContext value={val}>` directly instead of `<MyContext.Provider value={val}>`.
9. **Q:** When can you still need manual `useMemo`/`useCallback` with the React Compiler? → **A:** Semantic reference identity for non-React external libraries or components that bail out due to Rules of React violations.
10. **Q:** What directive temporarily opts a component out of the React Compiler? → **A:** `"use no memo"`.
11. **Q:** Difference between `useEffect` and `useLayoutEffect` timing? → **A:** `useEffect` runs asynchronously *after* paint; `useLayoutEffect` runs synchronously *after* DOM mutation and *before* paint.
12. **Q:** Cleanest way to reset a child component's state when `userId` changes? → **A:** Pass `key={userId}` to the child—no `useEffect` reset needed.
13. **Q:** Which phase of React Fiber is interruptible? → **A:** The **Render** phase (reconciliation); the **Commit** phase (DOM mutation) is always synchronous.
14. **Q:** What is the #1 way to fix an out-of-order fetch race condition? → **A:** `AbortController` in cleanup (and ignoring `AbortError`) or a keyed server-state cache.
15. **Q:** Do Error Boundaries catch errors inside plain `onClick` async handlers? → **A:** No—only render, lifecycle, constructor, and errors inside Actions/Transitions or explicitly re-thrown into state.
16. **Q:** Best place to store search filters, sort order, and page number? → **A:** The **URL** (`searchParams`), so state is shareable, bookmarkable, and survives refresh.
17. **Q:** Why does `StrictMode` double-invoke Effects in development? → **A:** To surface missing cleanup logic (leaked listeners, un-aborted fetches, broken subscriptions).
18. **Q:** Difference between `useTransition` and `useDeferredValue`? → **A:** `useTransition` wraps the *state update call* you control; `useDeferredValue` wraps a *value/prop* you receive.
19. **Q:** What replaces `react-helmet` for simple `<title>`/`<meta>` tags in React 19? → **A:** Native React 19 Document Metadata hoisting right inside components.
20. **Q:** When should a ref callback use `{ ... }` braces in React 19 TypeScript? → **A:** Always when assigning (`ref={el => { r.current = el; }}`), because returning a non-function value conflicts with ref cleanup returns.

---

## 6. Side-by-Side React 18 → React 19 Production Code Walkthroughs

### 6.1 Form Mutation + Pending State + Validation (`useActionState` + `useFormStatus`)

```tsx
// BEFORE (React 18 style): manual loading, error, preventDefault, prop drilling
function LegacyProfileForm({ initialName }: { initialName: string }) {
  const [name, setName] = useState(initialName);
  const [error, setError] = useState<string | null>(null);
  const [isSaving, setIsSaving] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setIsSaving(true);
    setError(null);
    try {
      const res = await saveProfile({ name });
      if (!res.ok) setError(res.message);
    } catch {
      setError("Network error");
    } finally {
      setIsSaving(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      {error && <p role="alert">{error}</p>}
      <button disabled={isSaving}>{isSaving ? "Saving..." : "Save"}</button>
    </form>
  );
}
```

```tsx
// AFTER (React 19): Actions + useActionState + child useFormStatus
import { useActionState } from "react";
import { useFormStatus } from "react-dom";

type FormState = { error: string | null; savedName: string };

function SubmitButton() {
  // MUST be a descendant of <form> to observe pending state!
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending} aria-busy={pending}>
      {pending ? "Saving..." : "Save"}
    </button>
  );
}

export function ProfileForm({ initialName }: { initialName: string }) {
  const [state, formAction, isPending] = useActionState<FormState, FormData>(
    async (prevState, formData) => {
      const name = String(formData.get("name") ?? "").trim();
      if (name.length < 2) {
        return { error: "Name must be at least 2 characters.", savedName: prevState.savedName };
      }
      const res = await saveProfile({ name });
      if (!res.ok) return { error: res.message, savedName: prevState.savedName };
      return { error: null, savedName: name };
    },
    { error: null, savedName: initialName }
  );

  return (
    <form action={formAction} aria-disabled={isPending}>
      <input name="name" defaultValue={state.savedName} />
      {state.error && <p role="alert">{state.error}</p>}
      <SubmitButton />
    </form>
  );
}
```

**Interview talking point**: Notice `defaultValue={state.savedName}`. Because React 19 resets uncontrolled inputs after an Action completes, returning the canonical value inside `useActionState` preserves the user's saved/previous input cleanly without wiring controlled `onChange` boilerplate.

### 6.2 Optimistic Toggle With Concurrent Clicks & Automatic Rollback

```tsx
import { useOptimistic, useTransition } from "react";

type Comment = { id: string; text: string; likes: number; likedByMe: boolean };

export function CommentLikeButton({
  comment,
  onConfirm,
}: {
  comment: Comment;
  onConfirm: (nextLiked: boolean) => Promise<void>;
}) {
  const [isPending, startTransition] = useTransition();
  const [optimistic, addOptimistic] = useOptimistic(
    comment,
    (current, nextLiked: boolean) => ({
      ...current,
      likedByMe: nextLiked,
      likes: current.likes + (nextLiked ? 1 : -1),
    })
  );

  function handleToggle() {
    const nextLiked = !optimistic.likedByMe;
    startTransition(async () => {
      // Lives ONLY for the lifetime of this transition.
      // If onConfirm throws/fails to update canonical `comment`, React rolls back automatically.
      addOptimistic(nextLiked);
      await onConfirm(nextLiked);
    });
  }

  return (
    <button
      type="button"
      onClick={handleToggle}
      aria-pressed={optimistic.likedByMe}
      data-pending={isPending}
    >
      {optimistic.likedByMe ? "Liked" : "Like"} ({optimistic.likes})
    </button>
  );
}
```

**What to watch for in live coding**:
- Always compute `nextLiked` before entering the async gap.
- Never call `addOptimistic` outside `startTransition` or a `<form action>`.
- On failure, surface feedback via a toast or returned state—don't silently swallow the rollback so the user understands why the heart reverted.

### 6.3 Conditional `use(promise)` & `use(Context)` Without Infinite Loops

```tsx
import { Suspense, use } from "react";
import { ErrorBoundary } from "react-error-boundary";

type UserProfile = { name: string; role: string };

// Promise is created OUTSIDE render (Server Component, loader, or keyed cache)
function ProfileCard({
  profilePromise,
  shouldShowDetails,
}: {
  profilePromise: Promise<UserProfile>;
  shouldShowDetails: boolean;
}) {
  // Valid! use() CAN be called conditionally inside an `if` branch.
  if (!shouldShowDetails) {
    return <p>Details hidden</p>;
  }

  const profile = use(profilePromise);
  return (
    <div>
      <h3>{profile.name}</h3>
      <span>{profile.role}</span>
    </div>
  );
}

export function ProfileSection({
  profilePromise,
  showDetails,
}: {
  profilePromise: Promise<UserProfile>;
  showDetails: boolean;
}) {
  return (
    <ErrorBoundary fallback={<p role="alert">Could not load profile.</p>}>
      <Suspense fallback={<div aria-busy="true">Loading profile...</div>}>
        <ProfileCard profilePromise={profilePromise} shouldShowDetails={showDetails} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### 6.4 React Compiler Purity Audit: Common Bailouts vs Clean Fixes

| Impure Pattern (Causes Bailout / Bug) | Why React Compiler Bails Out or Misbehaves | Clean React 19 Fix |
|---|---|---|
| `items.sort()` directly on a prop array inside render | Mutates an input prop in place; violates immutability | `items.toSorted(...)` or `[...items].sort(...)` |
| `obj.count += 1` after passing `obj` to JSX/hook | Post-capture mutation breaks fine-grained memoization | Derive a new object `{ ...obj, count: obj.count + 1 }` |
| Reading `latestRef.current` inside JSX render output | Refs are mutable escape hatches outside React's reactive graph | Move reactive values into state/props; use refs for DOM/timers/imperative handles |
| Calling `Date.now()` / `Math.random()` directly in render | Non-deterministic output breaks memoization assumptions | Pass timestamps from event handlers, loader, or state initialized lazily |
| Dynamic hook invocation inside `try/catch` | Violates static control-flow guarantees | Move error handling to `<ErrorBoundary>` or async Action handlers |

### 6.5 `ref` as a Regular Prop + Cleanup Callback (React 19)

```tsx
// No forwardRef wrapper needed in React 19!
type InputProps = React.ComponentPropsWithoutRef<"input"> & {
  ref?: React.Ref<HTMLInputElement>;
};

export function TextField({ ref, ...props }: InputProps) {
  return <input ref={ref} {...props} />;
}

// Callback ref with automatic cleanup (like useEffect cleanup on unmount/change)
export function ResizeObservedBox() {
  return (
    <div
      ref={(node) => {
        if (!node) return;
        const observer = new ResizeObserver(() => {
          // measure safely
        });
        observer.observe(node);
        return () => observer.disconnect();
      }}
    />
  );
}
```

---

## 7. Whiteboard & Machine-Coding Triage Checklists

### 7.1 React Performance Triage Checklist (Say This Out Loud)
1. **Reproduce & measure** with React DevTools Profiler + Chrome Performance (check **INP** and long tasks >50ms).
2. **Check the bottleneck class**: JS render time vs DOM node count/layout vs network waterfall vs bundle parse.
3. **Move state down** before reaching for Context or global stores.
4. **Apply composition (`children`)** so expensive static subtrees stay untouched when wrapper state changes.
5. **Kill redundant `useEffect` chains**: derive values inline, handle events in handlers/Actions, reset state via `key`.
6. **Protect responsiveness** with `useTransition` / `useDeferredValue` on expensive filter/search/tab transitions.
7. **Virtualize large collections** (`@tanstack/react-virtual` or windowing) when rendering hundreds+ of complex rows.
8. **Verify React Compiler status**: ensure hot components pass Rules of React ESLint checks and haven't bailed out with `"use no memo"`.

### 7.2 Accessibility & Keyboard UX Checklist (Differentiator in Frontend Rounds)
- **Semantics first**: `<button>` for actions, `<a>` for navigation—never `<div onClick>`.
- **Form errors**: Associate labels with `htmlFor`/`id`, mark invalid inputs with `aria-invalid`, point errors via `aria-describedby`, announce dynamic errors with `role="alert"`.
- **Pending/busy states**: Use `aria-busy={pending}` on loading containers/buttons instead of replacing labels abruptly for screen readers.
- **Modals & drawers**: Trap focus inside, restore focus to the trigger on close, support `Escape`, lock background scroll cleanly.
- **Keyboard parity**: Arrow keys + Enter + Escape in comboboxes/menus/tabs (`aria-activedescendant` or roving `tabIndex`).
- **Reduced motion**: Respect `prefers-reduced-motion: reduce` before firing complex animations.

### 7.3 High-Signal Closing Questions to Ask Your Interviewer (Frontend/React)
- *"How has your team adopted React 19 primitives and the React Compiler so far—did you hit specific Rules of React bailout hotspots during migration?"*
- *"Where do you draw the boundary between server-state caches, URL state, and client stores in this codebase?"*
- *"What Core Web Vitals (especially INP) and frontend observability metrics trigger alerts in production?"*

### 7.4 Common Red-Flag Phrases to Avoid Saying Out Loud
- ❌ *"I always wrap every function in `useCallback` and every value in `useMemo` just to be safe."*
  - ✅ *"With the React Compiler handling standard memoization, I keep code pure and simple, and only add manual memoization when profiling or an external library's reference check demands it."*
- ❌ *"I fetch data in `useEffect` and store it in Redux/Context so every page can read it."*
  - ✅ *"I keep remote data in a server-state cache or Server Components with proper invalidation, shareable view state in the URL, and client stores only for genuinely client-only global state."*
- ❌ *"`key={index}` is totally fine as long as TypeScript doesn't complain."*
  - ✅ *"Index keys corrupt state, focus, and animations whenever items reorder, filter, or prepend; I use stable entity IDs."*
- ❌ *"Error Boundaries catch every error in a React app."*
  - ✅ *"Error Boundaries catch render, lifecycle, and rejected Action/Suspense errors—not ordinary async `onClick` handlers or event listeners unless explicitly handled or re-thrown into state."*

### 7.5 10-Minute Pre-Interview Mental Warm-Up
1. Trace the lifecycle of a React 19 `<form action={fn}>` using `useActionState`, `useFormStatus`, and `useOptimistic`.
2. State the exact difference between Fiber's **Render phase** (interruptible) and **Commit phase** (synchronous).
3. Name two cases where manual memoization is still needed under the React Compiler.
4. Recall the exact `use()` rules: conditional allowed ✅, `try/catch` forbidden ❌, stable promise required ✅.
5. Recall the 4-layer state split: **Local UI → URL → Server Cache → Global Client Store**.
