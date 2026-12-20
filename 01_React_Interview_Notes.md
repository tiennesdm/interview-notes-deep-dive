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
