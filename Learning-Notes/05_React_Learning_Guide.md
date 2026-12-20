# The Complete React Learning Guide: From Zero to React 19 Mastery

> **A step-by-step tutorial textbook** — not interview flashcards. Every lesson builds plain-English intuition with real-world analogies, runnable code you can paste directly into a Vite project, visual mental models, progressive mini-projects, and hands-on exercises with complete worked solutions.

---

## Course Overview

React is a JavaScript library for building user interfaces out of small, reusable pieces called **components**. Instead of manually finding DOM elements and mutating them (`document.getElementById(...).innerText = ...`), you describe *what* the screen should look like for any given data, and React figures out *how* to update the browser DOM efficiently.

This course takes you from writing your very first component in a blank Vite project to shipping production-ready **React 19** applications using Actions, `useOptimistic`, `use()`, Suspense, Transitions, and the React Compiler.

### Prerequisites

- **HTML & CSS basics:** tags, attributes, semantic elements, Flexbox/Grid.
- **Modern JavaScript (ES6+):** `const`/`let`, arrow functions, destructuring, spread/rest (`...`), template literals, `.map()`/`.filter()`/`.reduce()`, Promises, and `async`/`await`.
- **Node.js 20+ (or 22 LTS)** and a code editor (VS Code recommended).
- **Zero prior React experience required.**

### Recommended Study Timeline (6 Weeks)

| Week | Focus | Hours | Milestone |
|---|---|---|---|
| **Week 1** | Module 1: Setup & Mental Model | 5–6 hrs | Build and explain your first Counter app line-by-line |
| **Week 2** | Module 2: Core Foundations | 8–10 hrs | Build Mini-Project 1 (Task Tracker) |
| **Week 3** | Module 3: Intermediate Builder | 8–10 hrs | Custom hooks, Context, Reducer, data fetching |
| **Week 4** | Module 3 (cont.) + Mini-Project 2 | 8–10 hrs | Build Mini-Project 2 (Movie Explorer with Routing) |
| **Week 5** | Module 4: React 19 Advanced Mastery | 8–10 hrs | Actions, Suspense, Transitions, testing |
| **Week 6** | Mini-Project 3 + Exercises + Review | 8–10 hrs | Build Mini-Project 3 (Optimistic Team Kanban Board) & complete all 10 exercises |

### Learning Objectives

By the end of this guide, you will be able to:

1. Explain the declarative UI model, component trees, and one-way data flow.
2. Scaffold and structure modern React apps with Vite and TypeScript/JavaScript.
3. Build interactive UIs with JSX, props, state (`useState`), events, forms, and conditional/list rendering.
4. Synchronize with external systems using `useEffect`, `useRef`, and custom hooks.
5. Architect scalable state with `useContext`, `useReducer`, and Error Boundaries.
6. Use React 19 features: Actions, `useActionState`, `useOptimistic`, `use()`, Suspense, Transitions, and React Compiler readiness.
7. Test React components with Vitest and React Testing Library.

---

## Table of Contents

- [Module 1: Absolute Beginner — Setup & Mental Model](#module-1-absolute-beginner--setup--mental-model)
  - [1.1 Setting Up Your Workspace with Vite](#11-setting-up-your-workspace-with-vite)
  - [1.2 The Declarative UI Mental Model](#12-the-declarative-ui-mental-model)
  - [1.3 Thinking in Component Trees](#13-thinking-in-component-trees)
  - [1.4 Your First React App, Line-by-Line](#14-your-first-react-app-line-by-line)
- [Module 2: Core Foundations — Building Real Interfaces](#module-2-core-foundations--building-real-interfaces)
  - [2.1 JSX: Writing UI Inside JavaScript](#21-jsx-writing-ui-inside-javascript)
  - [2.2 Props: Passing Data Down the Tree](#22-props-passing-data-down-the-tree)
  - [2.3 State with `useState`: Giving Components Memory](#23-state-with-usestate-giving-components-memory)
  - [2.4 Handling Events](#24-handling-events)
  - [2.5 Conditional Rendering](#25-conditional-rendering)
  - [2.6 Lists and the Purpose of `key`](#26-lists-and-the-purpose-of-key)
  - [2.7 Controlled Forms and Validation](#27-controlled-forms-and-validation)
- [Module 3: Intermediate Builder Level — Architecture & Side Effects](#module-3-intermediate-builder-level--architecture--side-effects)
  - [3.1 `useEffect`: Synchronizing with External Systems](#31-useeffect-synchronizing-with-external-systems)
  - [3.2 `useRef`: Escape Hatch for Values and DOM Nodes](#32-useref-escape-hatch-for-values-and-dom-nodes)
  - [3.3 `useContext`: Sharing Data Without Prop Drilling](#33-usecontext-sharing-data-without-prop-drilling)
  - [3.4 `useReducer`: Predictable State Machines](#34-usereducer-predictable-state-machines)
  - [3.5 Custom Hooks: Reusable Stateful Logic](#35-custom-hooks-reusable-stateful-logic)
  - [3.6 Data Fetching Patterns (Race Conditions & AbortController)](#36-data-fetching-patterns-race-conditions--abortcontroller)
  - [3.7 Client-Side Routing with React Router](#37-client-side-routing-with-react-router)
  - [3.8 Error Boundaries: Failing Gracefully](#38-error-boundaries-failing-gracefully)
- [Module 4: Advanced Mastery — React 19, Performance & Testing](#module-4-advanced-mastery--react-19-performance--testing)
  - [4.1 React 19 Actions & Form `action` Props](#41-react-19-actions--form-action-props)
  - [4.2 `useActionState`: Built-in Pending, Data & Error Tracking](#42-useactionstate-built-in-pending-data--error-tracking)
  - [4.3 `useOptimistic`: Instant, Feel-Fast Updates](#43-useoptimistic-instant-feel-fast-updates)
  - [4.4 The `use()` API: Reading Promises and Context Conditionally](#44-the-use-api-reading-promises-and-context-conditionally)
  - [4.5 Suspense & Streaming Boundaries](#45-suspense--streaming-boundaries)
  - [4.6 Transitions (`useTransition` & `startTransition`)](#46-transitions-usetransition--starttransition)
  - [4.7 Performance & the React Compiler](#47-performance--the-react-compiler)
  - [4.8 Testing Components with Vitest & React Testing Library](#48-testing-components-with-vitest--react-testing-library)
- [Module 5: Three Progressive Mini-Projects](#module-5-three-progressive-mini-projects)
  - [Mini-Project 1 (Beginner): Daily Habit & Task Tracker](#mini-project-1-beginner-daily-habit--task-tracker)
  - [Mini-Project 2 (Intermediate): Multi-Page Book Explorer](#mini-project-2-intermediate-multi-page-book-explorer)
  - [Mini-Project 3 (Advanced): React 19 Optimistic Team Kanban Board](#mini-project-3-advanced-react-19-optimistic-team-kanban-board)
- [Module 6: 10 Practice Exercises with Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Mastery Checklist](#module-7-common-beginner-mistakes--mastery-checklist)

---

## Module 1: Absolute Beginner — Setup & Mental Model

### 1.1 Setting Up Your Workspace with Vite

Think of **Vite** as the workshop bench for your React app. It gives you an instant dev server with Hot Module Replacement (changes show up in milliseconds without losing page state) and bundles your app cleanly for production.

Run these commands in your terminal:

```bash
npm create vite@latest my-react-course -- --template react
cd my-react-course
npm install
npm run dev
```

Open the local URL Vite prints (usually `http://localhost:5173`). Here is the folder layout that matters:

```text
my-react-course/
├── index.html          # Single HTML page with <div id="root"></div>
├── package.json        # Dependencies (react, react-dom) and scripts
├── vite.config.js      # Build tool configuration
└── src/
    ├── main.jsx        # Entry point: mounts React into #root
    ├── App.jsx         # Your top-level component
    └── index.css       # Global styles
```

> **Note on versions:** Confirm `react` and `react-dom` are `19.x` in `package.json`. If you prefer TypeScript, pass `--template react-ts` instead — every concept in this book applies identically.

---

### 1.2 The Declarative UI Mental Model

**Analogy — Restaurant Order vs. Cooking Recipe:**

- **Imperative UI (Vanilla JS)** is walking into a kitchen and shouting every micro-step: *"Walk to the fridge. Open the door. Pull out an egg. Heat the pan. Flip it at 90 seconds."* If the order changes mid-way (say, from scrambled to poached), you must write manual undo steps.
- **Declarative UI (React)** is handing the chef a ticket that says: *"2 scrambled eggs, toast."* You describe **the desired final state**. React is the chef who figures out the minimal DOM updates needed to match that description.

In formula form, React boils down to:

```text
UI = f(state)
```

Whenever `state` changes, React calls your component function again, compares the new UI description (virtual DOM tree) against the previous one (**reconciliation**), and applies only the minimal changes to the real browser DOM.

---

### 1.3 Thinking in Component Trees

Every React app is a tree of nested functions called **components**, where data flows **downward** (parent → child) via props, and events flow **upward** via callback functions.

```text
              <App />                  (owns state: tasks)
             /       \
       <Header />   <TaskList />       (receives tasks via props)
                     /        \
              <TaskItem />  <TaskItem />  (calls onToggle(id) upward)
```

**Three golden rules for splitting UI into components:**
1. **Single responsibility:** A component should do one clear job (`Navbar`, `SearchBar`, `UserCard`).
2. **Reusability:** If you see the same visual pattern twice, turn it into a component.
3. **One-way data flow:** Never guess where data changed. Data flows down; requests to change data bubble up as function calls.

---

### 1.4 Your First React App, Line-by-Line

Look at `src/main.jsx`:

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App.jsx';
import './index.css';

// Find <div id="root"></div> inside index.html and hand control to React.
createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

- `createRoot(...)` creates a React root attached to one DOM container.
- `<StrictMode>` is a development-only safety inspector. It intentionally double-runs certain functions and effects in dev mode to help you catch accidental bugs early. It has **zero** cost in production builds.

Now replace `src/App.jsx` with this simple Counter:

```jsx
import { useState } from 'react';

export default function App() {
  // 1. State: current count starts at 0. setCount schedules a re-render.
  const [count, setCount] = useState(0);

  // 2. Event handler: updates state using the previous value safely.
  function handleIncrement() {
    setCount((prev) => prev + 1);
  }

  // 3. Returned JSX describes what the UI should look like right now.
  return (
    <main style={{ fontFamily: 'system-ui', padding: '2rem' }}>
      <h1>My First React Counter</h1>
      <p>Current count: <strong>{count}</strong></p>
      <button onClick={handleIncrement}>Add +1</button>
      <button onClick={() => setCount(0)} style={{ marginLeft: '0.5rem' }}>
        Reset
      </button>
    </main>
  );
}
```

**Trace what happens when you click "Add +1":**
1. The browser fires a click event → React runs `handleIncrement()`.
2. `setCount((prev) => prev + 1)` tells React: "My state will become `1`."
3. React re-calls `App()`, this time with `count === 1`.
4. React compares the old `<strong>0</strong>` with the new `<strong>1</strong>`.
5. React updates **only** the text node inside `<strong>` in the real DOM.

---

## Module 2: Core Foundations — Building Real Interfaces

### 2.1 JSX: Writing UI Inside JavaScript

JSX looks like HTML, but it is syntactic sugar for JavaScript function calls (`react/jsx-runtime`). Under the hood, `<h1 className="title">Hi</h1>` compiles to a lightweight JS object describing that element.

**Five JSX rules you must memorize:**

1. **Return a single root element** (wrap siblings in `<div>...</div>` or a Fragment `<>...</>`).
2. **Close every tag** (`<img />`, `<input />`, `<br />`).
3. **Use camelCase for DOM attributes** (`className` instead of `class`, `htmlFor` instead of `for`, `onClick` instead of `onclick`).
4. **Embed JavaScript expressions with `{ }`** — anything that produces a value (`{user.name}`, `{a + b}`, `{items.length}`). Statements like `if` or `for` cannot go directly inside `{ }`.
5. **Inline styles are JS objects** (`style={{ backgroundColor: '#111', padding: 16 }}`).

```jsx
export function GreetingBanner({ name, unreadCount }) {
  const isBusy = unreadCount > 5;

  return (
    <>
      <h2 className={isBusy ? 'alert' : 'normal'}>Welcome back, {name}</h2>
      <p>You have {unreadCount} unread messages.</p>
    </>
  );
}
```

---

### 2.2 Props: Passing Data Down the Tree

**Analogy:** Props are like **function arguments** for components. They are **read-only (immutable)** from the child's point of view — a child should never mutate a prop it receives.

```jsx
function ProfileCard({ name, role, avatarUrl = '/default-avatar.png', children }) {
  return (
    <article className="card">
      <img src={avatarUrl} alt={`${name}'s portrait`} width={64} height={64} />
      <div>
        <h3>{name}</h3>
        <p>{role}</p>
        {/* children renders whatever JSX was placed between the tags */}
        {children}
      </div>
    </article>
  );
}

export function TeamSection() {
  return (
    <section>
      <ProfileCard name="Aarav" role="Frontend Engineer">
        <button>Send Message</button>
      </ProfileCard>
      <ProfileCard name="Maya" role="Design Lead" avatarUrl="/maya.png" />
    </section>
  );
}
```

> **Key idea — Composition via `children`:** Notice how `<ProfileCard>` didn't need a special `showButton` prop. Passing JSX inside `<ProfileCard>...</ProfileCard>` automatically populates the `children` prop, making components wonderfully flexible.

---

### 2.3 State with `useState`: Giving Components Memory

Regular local variables inside a function vanish after the function returns. `useState` asks React to remember a value *between* renders and re-render the component whenever that value changes.

**Three rules for updating state cleanly:**

1. **Never mutate state directly.** Always pass a *new* object or array so React detects the change (`Object.is` comparison).
2. **Use functional updates** (`setCount(c => c + 1)`) whenever the next value depends on the previous one.
3. **Avoid redundant state.** If a value can be computed from existing state or props (like `fullName` or `completedCount`), compute it directly during render!

```jsx
import { useState } from 'react';

export function ProfileEditor() {
  const [user, setUser] = useState({ name: 'Elena', skills: ['HTML', 'CSS'] });

  function addSkill(skill) {
    // ✅ Create a brand new object and array
    setUser((prev) => ({
      ...prev,
      skills: [...prev.skills, skill],
    }));
  }

  // Derived value — no extra useState needed!
  const skillCount = user.skills.length;

  return (
    <div>
      <h3>{user.name} ({skillCount} skills)</h3>
      <button onClick={() => addSkill('React')}>Add React</button>
      <ul>
        {user.skills.map((s) => <li key={s}>{s}</li>)}
      </ul>
    </div>
  );
}
```

**State batching:** React batches multiple `setState` calls inside the same event handler into **one** re-render for performance. Calling `setCount(count + 1)` three times in a row only adds `1`, whereas calling `setCount((c) => c + 1)` three times adds `3`.

---

### 2.4 Handling Events

React wraps native browser events in **SyntheticEvents** for consistent cross-browser behavior. Pass a **function reference**, not a function call!

```jsx
// ✅ Correct: React calls this on click
<button onClick={handleSave}>Save</button>
<button onClick={() => handleDelete(item.id)}>Delete</button>

// ❌ Wrong: Calls handleSave immediately during render!
<button onClick={handleSave()}>Save</button>
```

To prevent default browser behavior (like full-page reload on form submit), call `event.preventDefault()`. To stop an event from bubbling to a parent element, call `event.stopPropagation()`.

---

### 2.5 Conditional Rendering

Since JSX uses JavaScript expressions, you have three clean ways to render conditionally:

1. **Early return** — best for loading, error, or empty states.
2. **Ternary operator (`condition ? A : B`)** — best for either/or branches.
3. **Logical AND (`condition && A`)** — best when rendering something or nothing.

```jsx
export function OrderStatus({ isLoading, error, items }) {
  if (isLoading) return <p>Loading your order...</p>;
  if (error) return <p role="alert">Error: {error}</p>;

  return (
    <div>
      <h3>{items.length > 0 ? 'Order Summary' : 'Your cart is empty'}</h3>
      {/* Careful: use items.length > 0, NOT items.length (which renders "0"!) */}
      {items.length > 0 && <p>Total items: {items.length}</p>}
    </div>
  );
}
```

---

### 2.6 Lists and the Purpose of `key`

To render an array, transform each item into JSX with `.map()`. React requires a **`key` prop** on the outermost element returned inside `.map()` so it can track which item was added, moved, or deleted across renders.

- **Use a stable, unique ID** from your data (`item.id`).
- **Avoid array index as `key`** if the list can ever be reordered, filtered, or have items inserted/removed — it causes subtle bugs where input values or animations stick to the wrong item.
- `key` is consumed by React internally; it is **not** passed as a prop inside the child component.

```jsx
function ProductList({ products }) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          <strong>{product.title}</strong> — ${product.price.toFixed(2)}
        </li>
      ))}
    </ul>
  );
}
```

---

### 2.7 Controlled Forms and Validation

In a **controlled input**, React state is the single source of truth: the input's `value` comes from state, and `onChange` updates state.

```jsx
import { useState } from 'react';

export function SignupForm({ onRegistered }) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  function handleSubmit(e) {
    e.preventDefault();
    if (!email.includes('@')) {
      setError('Please enter a valid email address.');
      return;
    }
    if (password.length < 8) {
      setError('Password must be at least 8 characters.');
      return;
    }
    setError('');
    onRegistered({ email });
    setEmail('');
    setPassword('');
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />

      {error && <p role="alert" style={{ color: 'crimson' }}>{error}</p>}
      <button type="submit">Create Account</button>
    </form>
  );
}
```

> **Tip:** Controlled forms shine when you need live validation, formatting, or disabled buttons based on input state. In Module 4, you'll also see **React 19 Actions**, which make server/async form submissions even simpler with less boilerplate.

---

## Module 3: Intermediate Builder Level — Architecture & Side Effects

### 3.1 `useEffect`: Synchronizing with External Systems

Rendering should be **pure**: given the same props and state, a component returns the same JSX without changing anything outside itself. **Side effects** (fetching data, starting timers, subscribing to WebSockets, updating `document.title`) belong inside `useEffect` — or inside event handlers when triggered by a user action.

**Mental model:** `useEffect` means *"After React paints the screen, keep my component synchronized with this external system."*

```jsx
import { useEffect, useState } from 'react';

export function WindowWidthBadge() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }

    // 1. Setup: subscribe to browser resize events
    window.addEventListener('resize', handleResize);

    // 2. Cleanup: unsubscribe before re-running or when component unmounts
    return () => {
      window.removeEventListener('resize', handleResize);
    };
  }, []); // Empty dependency array = run once on mount, clean up on unmount

  return <span>Viewport width: {width}px</span>;
}
```

**Dependency array cheat sheet:**

| Array | When the effect runs |
|---|---|
| `useEffect(fn)` (omitted) | After **every** render (rarely what you want) |
| `useEffect(fn, [])` | Once after initial mount; cleanup on unmount |
| `useEffect(fn, [query, page])` | On mount, and whenever `query` or `page` changes |

> **Golden Rule:** Before writing `useEffect`, ask: *"Could I compute this during render, or put it in an event handler?"* If yes, you don't need an effect!

---

### 3.2 `useRef`: Escape Hatch for Values and DOM Nodes

`useRef` gives you a persistent box `{ current: initialValue }`. Unlike `useState`, changing `ref.current` does **not** trigger a re-render.

**Two primary uses:**
1. **Touching a real DOM node** (focusing an input, scrolling, measuring dimensions, controlling `<video>`).
2. **Storing mutable instance values** (interval IDs, previous values, abort controllers).

```jsx
import { useRef, useState } from 'react';

export function Stopwatch() {
  const [elapsedMs, setElapsedMs] = useState(0);
  const intervalRef = useRef(null);
  const startButtonRef = useRef(null);

  function start() {
    if (intervalRef.current !== null) return;
    intervalRef.current = setInterval(() => {
      setElapsedMs((ms) => ms + 100);
    }, 100);
  }

  function stop() {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
    startButtonRef.current?.focus(); // Move focus back for keyboard users
  }

  return (
    <div>
      <p>{(elapsedMs / 1000).toFixed(1)}s</p>
      <button ref={startButtonRef} onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

> **React 19 Bonus:** You no longer need `forwardRef`! Function components accept `ref` directly as a regular prop: `function MyInput({ ref, ...props }) { return <input ref={ref} {...props} />; }`.

---

### 3.3 `useContext`: Sharing Data Without Prop Drilling

Passing a prop through 5 layers of components that don't use it is called **prop drilling**. Context lets a parent **broadcast** data to any descendant inside its subtree.

**Ideal for:** theme (`light`/`dark`), authenticated user, locale/i18n, notification toasts.

```jsx
import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const toggleTheme = () => setTheme((t) => (t === 'light' ? 'dark' : 'light'));

  return (
    <ThemeContext value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext>
  );
}

// Convenience custom hook with helpful safety error
export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used inside <ThemeProvider>');
  return ctx;
}

export function ThemeToggleButton() {
  const { theme, toggleTheme } = useTheme();
  return <button onClick={toggleTheme}>Switch to {theme === 'light' ? 'dark' : 'light'}</button>;
}
```

> **React 19 Note:** You can render `<ThemeContext value={...}>` directly instead of `<ThemeContext.Provider value={...}>`.

---

### 3.4 `useReducer`: Predictable State Machines

When a component has many interconnected state transitions (e.g., a shopping cart, multi-step wizard, or undo/redo editor), `useReducer` centralizes all update logic in one pure function: `(state, action) => newState`.

```jsx
import { useReducer } from 'react';

const initialState = { items: [] };

function cartReducer(state, action) {
  switch (action.type) {
    case 'ADD': {
      const existing = state.items.find((i) => i.id === action.item.id);
      if (existing) {
        return {
          items: state.items.map((i) =>
            i.id === action.item.id ? { ...i, qty: i.qty + 1 } : i
          ),
        };
      }
      return { items: [...state.items, { ...action.item, qty: 1 }] };
    }
    case 'REMOVE':
      return { items: state.items.filter((i) => i.id !== action.id) };
    case 'CLEAR':
      return { items: [] };
    default:
      throw new Error(`Unknown action type: ${action.type}`);
  }
}

export function MiniCart() {
  const [state, dispatch] = useReducer(cartReducer, initialState);
  const total = state.items.reduce((sum, i) => sum + i.price * i.qty, 0);

  return (
    <div>
      <button onClick={() => dispatch({ type: 'ADD', item: { id: 1, name: 'Book', price: 20 } })}>
        Add Book ($20)
      </button>
      <button onClick={() => dispatch({ type: 'CLEAR' })}>Clear</button>
      <p>Total: ${total.toFixed(2)}</p>
    </div>
  );
}
```

**Why teams love `useReducer`:** You can unit-test `cartReducer` as plain JavaScript without rendering any UI at all.

---

### 3.5 Custom Hooks: Reusable Stateful Logic

A **custom hook** is simply a JavaScript function whose name starts with `use` and that calls other hooks inside it. It lets you extract and reuse *stateful behavior* (not JSX) across many components.

```jsx
import { useEffect, useState } from 'react';

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const saved = window.localStorage.getItem(key);
      return saved !== null ? JSON.parse(saved) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // Handle quota exceeded or private browsing gracefully
    }
  }, [key, value]);

  return [value, setValue];
}

// Usage: looks just like useState, but persists across reloads!
// const [sidebarOpen, setSidebarOpen] = useLocalStorage('sidebar', true);
```

---

### 3.6 Data Fetching Patterns (Race Conditions & AbortController)

A classic beginner bug: typing fast into a search box triggers request A (`"re"`) and request B (`"react"`). If request A resolves *after* request B, stale results overwrite the fresh results!

**The fix:** Cancel outdated requests using `AbortController` in the effect cleanup.

```jsx
import { useEffect, useState } from 'react';

export function useFetchJson(url) {
  const [state, setState] = useState({ data: null, loading: true, error: null });

  useEffect(() => {
    if (!url) return;
    const controller = new AbortController();
    setState({ data: null, loading: true, error: null });

    async function load() {
      try {
        const res = await fetch(url, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const json = await res.json();
        setState({ data: json, loading: false, error: null });
      } catch (err) {
        if (err.name === 'AbortError') return; // Ignore intentional cancellations
        setState({ data: null, loading: false, error: err.message });
      }
    }

    load();
    return () => controller.abort();
  }, [url]);

  return state;
}
```

> **Production tip:** In large apps, prefer a battle-tested server-state library like **TanStack Query (React Query)** or **SWR** for caching, deduplication, background refetching, and retries.

---

### 3.7 Client-Side Routing with React Router

In a Single Page Application (SPA), clicking a link updates the URL and swaps components *without* reloading the entire HTML page.

```bash
npm install react-router
```

```jsx
import { BrowserRouter, Routes, Route, Link, useParams, Outlet } from 'react-router';

function Layout() {
  return (
    <div>
      <nav style={{ display: 'flex', gap: '1rem', padding: '1rem' }}>
        <Link to="/">Home</Link>
        <Link to="/courses">Courses</Link>
      </nav>
      <hr />
      {/* Matched child route renders here */}
      <Outlet />
    </div>
  );
}

function CourseDetail() {
  const { slug } = useParams();
  return <h2>Course: {slug}</h2>;
}

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route element={<Layout />}>
          <Route index element={<h1>Welcome Home</h1>} />
          <Route path="courses" element={<h2>All Courses</h2>} />
          <Route path="courses/:slug" element={<CourseDetail />} />
          <Route path="*" element={<h2>404 — Page Not Found</h2>} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

---

### 3.8 Error Boundaries: Failing Gracefully

If a component throws an unexpected error during rendering, React unmounts the whole UI unless an **Error Boundary** catches it. Error Boundaries must still be written as a class component (or imported from the popular `react-error-boundary` package).

```jsx
import { Component } from 'react';

export class ErrorBoundary extends Component {
  state = { hasError: false, message: '' };

  static getDerivedStateFromError(error) {
    return { hasError: true, message: error.message };
  }

  componentDidCatch(error, info) {
    console.error('UI Crash captured:', error, info.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return (
        <section role="alert" style={{ padding: '1rem', border: '1px solid crimson' }}>
          <h3>Something went wrong in this panel.</h3>
          <p>{this.state.message}</p>
          <button onClick={() => this.setState({ hasError: false, message: '' })}>
            Try Again
          </button>
        </section>
      );
    }
    return this.props.children;
  }
}
```

---

## Module 4: Advanced Mastery — React 19, Performance & Testing

### 4.1 React 19 Actions & Form `action` Props

In React 19, any async function passed to a transition or a `<form action={fn}>` is called an **Action**. React automatically manages the pending state, error handling, optimistic UI, and resets uncontrolled form inputs after a successful submit!

```jsx
async function subscribeUser(formData) {
  const email = formData.get('email');
  await fetch('/api/newsletter', {
    method: 'POST',
    body: JSON.stringify({ email }),
  });
}

export function NewsletterForm() {
  return (
    <form action={subscribeUser}>
      <input name="email" type="email" required placeholder="you@example.com" />
      <button type="submit">Subscribe</button>
    </form>
  );
}
```

No `e.preventDefault()`, no manual `useState('')` for every field, and no manual reset!

---

### 4.2 `useActionState`: Built-in Pending, Data & Error Tracking

`useActionState` connects a form Action to component state and returns `[state, formAction, isPending]`.

```jsx
import { useActionState } from 'react';

async function updateProfileAction(previousState, formData) {
  const username = String(formData.get('username') || '').trim();
  await new Promise((r) => setTimeout(r, 700)); // Simulate network delay

  if (username.length < 3) {
    return { ok: false, message: 'Username must be at least 3 characters.' };
  }
  return { ok: true, message: `Saved! Hello, ${username}.` };
}

export function ProfileActionForm() {
  const [state, formAction, isPending] = useActionState(updateProfileAction, {
    ok: false,
    message: '',
  });

  return (
    <form action={formAction}>
      <input name="username" placeholder="New username" disabled={isPending} />
      <button type="submit" disabled={isPending}>
        {isPending ? 'Saving...' : 'Save Username'}
      </button>
      {state.message && (
        <p style={{ color: state.ok ? 'green' : 'crimson' }}>{state.message}</p>
      )}
    </form>
  );
}
```

---

### 4.3 `useOptimistic`: Instant, Feel-Fast Updates

Waiting 500ms for a server response before showing a "Like" or a new chat message makes apps feel sluggish. `useOptimistic` lets you immediately show the *expected* result while the async Action runs — and if the Action fails, React automatically rolls back to the true state!

```jsx
import { useOptimistic, useState } from 'react';

export function LikeButton({ initialLikes, saveLikeOnServer }) {
  const [likes, setLikes] = useState(initialLikes);
  const [optimisticLikes, addOptimisticLike] = useOptimistic(
    likes,
    (currentCount, delta) => currentCount + delta
  );

  async function handleLikeAction() {
    addOptimisticLike(1); // 1. Instant UI feedback
    try {
      const confirmed = await saveLikeOnServer(); // 2. Real server call
      setLikes(confirmed);
    } catch {
      // 3. On error, React automatically reverts optimisticLikes back to `likes`!
    }
  }

  return (
    <form action={handleLikeAction}>
      <button type="submit">❤️ {optimisticLikes}</button>
    </form>
  );
}
```

---

### 4.4 The `use()` API: Reading Promises and Context Conditionally

Unlike traditional Hooks (`useState`, `useEffect`), React 19's `use(resource)` **can be called inside loops and `if` blocks**. It accepts either a **Promise** (suspending until resolved) or a **Context**.

```jsx
import { Suspense, use } from 'react';

function UserBio({ userPromise }) {
  const user = use(userPromise); // Suspends until userPromise resolves
  return (
    <div>
      <h3>{user.name}</h3>
      <p>{user.bio}</p>
    </div>
  );
}

export function ProfilePage({ userPromise }) {
  return (
    <Suspense fallback={<p>Loading profile...</p>}>
      <UserBio userPromise={userPromise} />
    </Suspense>
  );
}
```

> **Crucial rule:** Create or cache the Promise *outside* the rendering component (in a parent, router loader, or Server Component) so re-renders don't recreate a brand-new Promise every time.

---

### 4.5 Suspense & Streaming Boundaries

`<Suspense fallback={...}>` declares a loading boundary. Instead of forcing an entire page to wait for the slowest widget, wrap independent sections in their own `<Suspense>` boundaries so fast parts appear immediately while slower parts stream in gracefully.

```jsx
<main>
  <Header />
  <Suspense fallback={<SkeletonStats />}>
    <RevenueChart dataPromise={revenuePromise} />
  </Suspense>
  <Suspense fallback={<SkeletonList />}>
    <RecentActivity dataPromise={activityPromise} />
  </Suspense>
</main>
```

---

### 4.6 Transitions (`useTransition` & `startTransition`)

Typing in a search input should **always** feel instant (urgent update), even if filtering 10,000 rows takes 80ms (non-urgent update). `useTransition` marks the expensive state update as interruptible so React keeps the input responsive.

```jsx
import { useState, useTransition } from 'react';

export function HugeFilterList({ items }) {
  const [query, setQuery] = useState('');
  const [filtered, setFiltered] = useState(items);
  const [isPending, startTransition] = useTransition();

  function handleChange(e) {
    const nextQuery = e.target.value;
    setQuery(nextQuery); // Urgent: update input immediately

    startTransition(() => {
      // Non-urgent: React can interrupt this if the user types another character
      setFiltered(items.filter((item) => item.toLowerCase().includes(nextQuery.toLowerCase())));
    });
  }

  return (
    <div>
      <input value={query} onChange={handleChange} placeholder="Filter items..." />
      {isPending && <span> Updating list...</span>}
      <ul>
        {filtered.slice(0, 50).map((item) => <li key={item}>{item}</li>)}
      </ul>
    </div>
  );
}
```

---

### 4.7 Performance & the React Compiler

Historically, developers sprinkled `useMemo`, `useCallback`, and `React.memo` everywhere to avoid unnecessary re-renders.

- **Manual memoization** still works and is useful when profiling proves a specific bottleneck.
- **React Compiler** (available in React 19 ecosystems via Vite/Babel/Next.js plugins) automatically analyzes your components at build time and inserts optimal memoization for you — provided you follow the **Rules of React** (pure renders, immutable state/props, no calling hooks conditionally).

**Performance debugging order of operations:**
1. Profile first with **React DevTools Profiler** — never optimize blind.
2. **Colocate state** as close as possible to where it is used so unrelated siblings don't re-render.
3. **Virtualize long lists** (1,000+ DOM nodes) using `@tanstack/react-virtual`.
4. **Code-split heavy routes** with `React.lazy(() => import('./HeavyChart'))` + `<Suspense>`.

---

### 4.8 Testing Components with Vitest & React Testing Library

**Testing philosophy:** Test your UI the way a **real user** interacts with it (by visible text, roles, and labels), *not* by internal state variable names or CSS classes.

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

```jsx
// Counter.test.jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect } from 'vitest';
import Counter from './Counter';

describe('Counter', () => {
  it('increments when the user clicks Add +1', async () => {
    const user = userEvent.setup();
    render(<Counter />);

    expect(screen.getByText(/current count: 0/i)).toBeInTheDocument();

    await user.click(screen.getByRole('button', { name: /add \+1/i }));

    expect(screen.getByText(/current count: 1/i)).toBeInTheDocument();
  });
});
```

---

## Module 5: Three Progressive Mini-Projects

### Mini-Project 1 (Beginner): Daily Habit & Task Tracker

**Skills practiced:** `useState`, immutable array updates, derived values, filtering, controlled form, keys.

```jsx
// src/App.jsx
import { useState } from 'react';

export default function HabitTracker() {
  const [tasks, setTasks] = useState([
    { id: 1, text: 'Read 20 pages', done: true },
    { id: 2, text: 'Practice React for 45 mins', done: false },
  ]);
  const [input, setInput] = useState('');
  const [filter, setFilter] = useState('all'); // 'all' | 'active' | 'done'

  function handleAdd(e) {
    e.preventDefault();
    const trimmed = input.trim();
    if (!trimmed) return;
    setTasks((prev) => [...prev, { id: crypto.randomUUID(), text: trimmed, done: false }]);
    setInput('');
  }

  function handleToggle(id) {
    setTasks((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
  }

  function handleDelete(id) {
    setTasks((prev) => prev.filter((t) => t.id !== id));
  }

  const visibleTasks = tasks.filter((t) => {
    if (filter === 'active') return !t.done;
    if (filter === 'done') return t.done;
    return true;
  });

  const remaining = tasks.filter((t) => !t.done).length;

  return (
    <main style={{ maxWidth: 520, margin: '2rem auto', fontFamily: 'system-ui' }}>
      <h1>Daily Habit Tracker</h1>
      <p>{remaining} remaining out of {tasks.length} total</p>

      <form onSubmit={handleAdd} style={{ display: 'flex', gap: 8 }}>
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="Add a new habit..."
          style={{ flex: 1, padding: 8 }}
        />
        <button type="submit">Add</button>
      </form>

      <div style={{ display: 'flex', gap: 8, margin: '1rem 0' }}>
        {['all', 'active', 'done'].map((f) => (
          <button
            key={f}
            onClick={() => setFilter(f)}
            aria-pressed={filter === f}
            style={{ fontWeight: filter === f ? 'bold' : 'normal' }}
          >
            {f.toUpperCase()}
          </button>
        ))}
      </div>

      <ul style={{ listStyle: 'none', padding: 0 }}>
        {visibleTasks.map((task) => (
          <li key={task.id} style={{ display: 'flex', alignItems: 'center', gap: 8, padding: '6px 0' }}>
            <input
              type="checkbox"
              checked={task.done}
              onChange={() => handleToggle(task.id)}
            />
            <span style={{ flex: 1, textDecoration: task.done ? 'line-through' : 'none' }}>
              {task.text}
            </span>
            <button onClick={() => handleDelete(task.id)}>Delete</button>
          </li>
        ))}
      </ul>
      {visibleTasks.length === 0 && <p>No tasks match this filter.</p>}
    </main>
  );
}
```

---

### Mini-Project 2 (Intermediate): Multi-Page Book Explorer

**Skills practiced:** React Router dynamic routes, custom `useLocalStorage` hook, `AbortController` fetching, `useContext` favorites.

```jsx
// src/App.jsx
import { createContext, useContext, useEffect, useState } from 'react';
import { BrowserRouter, Routes, Route, Link, useParams } from 'react-router';

const FavoritesContext = createContext(null);

function FavoritesProvider({ children }) {
  const [ids, setIds] = useState(() => {
    try {
      return JSON.parse(localStorage.getItem('book-favs') || '[]');
    } catch {
      return [];
    }
  });

  useEffect(() => {
    localStorage.setItem('book-favs', JSON.stringify(ids));
  }, [ids]);

  function toggleFavorite(id) {
    setIds((prev) => (prev.includes(id) ? prev.filter((x) => x !== id) : [...prev, id]));
  }

  return <FavoritesContext value={{ ids, toggleFavorite }}>{children}</FavoritesContext>;
}

const useFavorites = () => useContext(FavoritesContext);

const BOOKS = [
  { id: 'clean-code', title: 'Clean Code', author: 'Robert C. Martin', year: 2008 },
  { id: 'pragmatic-dev', title: 'The Pragmatic Programmer', author: 'Hunt & Thomas', year: 1999 },
  { id: 'ddia', title: 'Designing Data-Intensive Applications', author: 'Martin Kleppmann', year: 2017 },
];

function BookListPage() {
  const [query, setQuery] = useState('');
  const { ids, toggleFavorite } = useFavorites();

  const matches = BOOKS.filter((b) =>
    `${b.title} ${b.author}`.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <section>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search books..."
        style={{ padding: 8, width: '100%', marginBottom: 16 }}
      />
      {matches.map((book) => (
        <article key={book.id} style={{ borderBottom: '1px solid #ddd', padding: '12px 0' }}>
          <h3>
            <Link to={`/books/${book.id}`}>{book.title}</Link>
          </h3>
          <p>{book.author} ({book.year})</p>
          <button onClick={() => toggleFavorite(book.id)}>
            {ids.includes(book.id) ? '★ Saved' : '☆ Save'}
          </button>
        </article>
      ))}
    </section>
  );
}

function BookDetailPage() {
  const { id } = useParams();
  const { ids, toggleFavorite } = useFavorites();
  const book = BOOKS.find((b) => b.id === id);

  if (!book) return <p>Book not found. <Link to="/">Go back</Link></p>;

  return (
    <article>
      <h2>{book.title}</h2>
      <p><strong>Author:</strong> {book.author}</p>
      <p><strong>Published:</strong> {book.year}</p>
      <button onClick={() => toggleFavorite(book.id)}>
        {ids.includes(book.id) ? 'Remove from Favorites' : 'Add to Favorites'}
      </button>
      <p><Link to="/">← Back to all books</Link></p>
    </article>
  );
}

export default function BookExplorerApp() {
  return (
    <FavoritesProvider>
      <BrowserRouter>
        <main style={{ maxWidth: 640, margin: '2rem auto', fontFamily: 'system-ui' }}>
          <header style={{ display: 'flex', justifyContent: 'space-between' }}>
            <h1><Link to="/">Book Explorer</Link></h1>
          </header>
          <Routes>
            <Route index element={<BookListPage />} />
            <Route path="/books/:id" element={<BookDetailPage />} />
          </Routes>
        </main>
      </BrowserRouter>
    </FavoritesProvider>
  );
}
```

---

### Mini-Project 3 (Advanced): React 19 Optimistic Team Kanban Board

**Skills practiced:** `useOptimistic`, `useActionState`, Form Actions, automatic rollback on simulated server error.

```jsx
// src/App.jsx
import { useActionState, useOptimistic, useState } from 'react';

async function fakeSaveCard(title) {
  await new Promise((r) => setTimeout(r, 700));
  if (title.toLowerCase().includes('fail')) {
    throw new Error('Server rejected card (demo rollback)');
  }
  return { id: crypto.randomUUID(), title, status: 'todo' };
}

export default function OptimisticKanban() {
  const [cards, setCards] = useState([
    { id: 'c1', title: 'Audit accessibility contrast', status: 'todo' },
    { id: 'c2', title: 'Write unit tests for CartReducer', status: 'done' },
  ]);

  const [optimisticCards, addOptimisticCard] = useOptimistic(
    cards,
    (current, newCard) => [...current, newCard]
  );

  const [formState, createCardAction, isPending] = useActionState(
    async (_prev, formData) => {
      const title = String(formData.get('title') || '').trim();
      if (!title) return { error: 'Please enter a card title.' };

      const tempCard = { id: `temp-${Date.now()}`, title, status: 'todo', pending: true };
      addOptimisticCard(tempCard);

      try {
        const saved = await fakeSaveCard(title);
        setCards((prev) => [...prev, saved]);
        return { error: null };
      } catch (err) {
        return { error: err.message }; // Optimistic card automatically rolls back!
      }
    },
    { error: null }
  );

  function moveCard(id, nextStatus) {
    setCards((prev) => prev.map((c) => (c.id === id ? { ...c, status: nextStatus } : c)));
  }

  return (
    <main style={{ maxWidth: 820, margin: '2rem auto', fontFamily: 'system-ui' }}>
      <h1>Optimistic Kanban Board (React 19)</h1>
      <p>Try adding a title containing <code>fail</code> to watch automatic rollback!</p>

      <form action={createCardAction} style={{ display: 'flex', gap: 8, marginBottom: 12 }}>
        <input name="title" placeholder="New task title..." style={{ flex: 1, padding: 8 }} />
        <button type="submit" disabled={isPending}>
          {isPending ? 'Adding...' : 'Add Card'}
        </button>
      </form>
      {formState.error && <p role="alert" style={{ color: 'crimson' }}>{formState.error}</p>}

      <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: 16 }}>
        {['todo', 'done'].map((col) => (
          <section key={col} style={{ border: '1px solid #ccc', padding: 12, borderRadius: 8 }}>
            <h2 style={{ textTransform: 'uppercase' }}>{col}</h2>
            {optimisticCards
              .filter((c) => c.status === col)
              .map((card) => (
                <div
                  key={card.id}
                  style={{
                    padding: 10,
                    marginBottom: 8,
                    borderRadius: 6,
                    background: card.pending ? '#fff8db' : '#f4f4f5',
                  }}
                >
                  <p style={{ margin: '0 0 6px' }}>
                    {card.title} {card.pending && <em>(saving...)</em>}
                  </p>
                  {!card.pending && (
                    <button onClick={() => moveCard(card.id, col === 'todo' ? 'done' : 'todo')}>
                      Move to {col === 'todo' ? 'DONE' : 'TODO'}
                    </button>
                  )}
                </div>
              ))}
          </section>
        ))}
      </div>
    </main>
  );
}
```

---

## Module 6: 10 Practice Exercises with Complete Solutions

### Exercise 1: Reusable Badge Component
**Prompt:** Build `<StatusBadge status="online" | "away" | "offline" />` displaying the status text and a color dot.
**Solution:**
```jsx
const COLORS = { online: '#16a34a', away: '#ca8a04', offline: '#6b7280' };

export function StatusBadge({ status = 'offline' }) {
  return (
    <span style={{ display: 'inline-flex', alignItems: 'center', gap: 6 }}>
      <span
        aria-hidden="true"
        style={{ width: 8, height: 8, borderRadius: '50%', background: COLORS[status] }}
      />
      {status}
    </span>
  );
}
```

### Exercise 2: Character Counter Textarea
**Prompt:** Build a textarea capped at 140 characters that shows remaining characters and turns red at ≤ 20 left.
**Solution:**
```jsx
import { useState } from 'react';

export function TweetBox() {
  const [text, setText] = useState('');
  const remaining = 140 - text.length;

  return (
    <div>
      <textarea maxLength={140} value={text} onChange={(e) => setText(e.target.value)} />
      <p style={{ color: remaining <= 20 ? 'crimson' : 'inherit' }}>
        {remaining} characters remaining
      </p>
    </div>
  );
}
```

### Exercise 3: Temperature Converter (Lifting State Up)
**Prompt:** Keep Celsius and Fahrenheit inputs synchronized by lifting state to their parent.
**Solution:**
```jsx
import { useState } from 'react';

export function TempConverter() {
  const [celsius, setCelsius] = useState('20');
  const fahrenheit = celsius === '' ? '' : ((Number(celsius) * 9) / 5 + 32).toFixed(1);

  return (
    <div>
      <label>
        °C <input type="number" value={celsius} onChange={(e) => setCelsius(e.target.value)} />
      </label>
      <label>
        °F{' '}
        <input
          type="number"
          value={fahrenheit}
          onChange={(e) =>
            setCelsius(e.target.value === '' ? '' : (((Number(e.target.value) - 32) * 5) / 9).toFixed(1))
          }
        />
      </label>
    </div>
  );
}
```

### Exercise 4: Accordion (Only One Panel Open at a Time)
**Prompt:** Render 3 FAQ items where opening one automatically closes any previously open item.
**Solution:**
```jsx
import { useState } from 'react';

export function Accordion({ items }) {
  const [openId, setOpenId] = useState(null);

  return (
    <div>
      {items.map((item) => {
        const isOpen = openId === item.id;
        return (
          <div key={item.id}>
            <button onClick={() => setOpenId(isOpen ? null : item.id)}>
              {item.question} {isOpen ? '−' : '+'}
            </button>
            {isOpen && <p>{item.answer}</p>}
          </div>
        );
      })}
    </div>
  );
}
```

### Exercise 5: Debounced Value Custom Hook
**Prompt:** Write `useDebouncedValue(value, delayMs)` that waits until typing stops before updating.
**Solution:**
```jsx
import { useEffect, useState } from 'react';

export function useDebouncedValue(value, delayMs = 300) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(timer);
  }, [value, delayMs]);

  return debounced;
}
```

### Exercise 6: Click-Outside Hook for Dropdowns
**Prompt:** Close a menu when the user clicks anywhere outside its DOM ref.
**Solution:**
```jsx
import { useEffect } from 'react';

export function useClickOutside(ref, onOutsideClick) {
  useEffect(() => {
    function handlePointerDown(e) {
      if (ref.current && !ref.current.contains(e.target)) {
        onOutsideClick();
      }
    }
    document.addEventListener('pointerdown', handlePointerDown);
    return () => document.removeEventListener('pointerdown', handlePointerDown);
  }, [ref, onOutsideClick]);
}
```

### Exercise 7: Undo/Redo Counter with `useReducer`
**Prompt:** Track `past`, `present`, and `future` so users can increment, undo, and redo.
**Solution:**
```jsx
import { useReducer } from 'react';

function historyReducer(state, action) {
  switch (action.type) {
    case 'INC':
      return { past: [...state.past, state.present], present: state.present + 1, future: [] };
    case 'UNDO':
      if (!state.past.length) return state;
      return {
        past: state.past.slice(0, -1),
        present: state.past[state.past.length - 1],
        future: [state.present, ...state.future],
      };
    case 'REDO':
      if (!state.future.length) return state;
      return {
        past: [...state.past, state.present],
        present: state.future[0],
        future: state.future.slice(1),
      };
    default:
      return state;
  }
}

export function UndoCounter() {
  const [state, dispatch] = useReducer(historyReducer, { past: [], present: 0, future: [] });
  return (
    <div>
      <span>{state.present}</span>
      <button onClick={() => dispatch({ type: 'INC' })}>+1</button>
      <button disabled={!state.past.length} onClick={() => dispatch({ type: 'UNDO' })}>Undo</button>
      <button disabled={!state.future.length} onClick={() => dispatch({ type: 'REDO' })}>Redo</button>
    </div>
  );
}
```

### Exercise 8: Sync Document Title with Unread Count
**Prompt:** Update `document.title` when `unread` changes and restore `"My App"` on unmount.
**Solution:**
```jsx
import { useEffect } from 'react';

export function UnreadTitleSync({ unread }) {
  useEffect(() => {
    document.title = unread > 0 ? `(${unread}) My App` : 'My App';
    return () => { document.title = 'My App'; };
  }, [unread]);
  return null;
}
```

### Exercise 9: React 19 `useActionState` Contact Form
**Prompt:** Validate name and message using a React 19 form Action and show inline status.
**Solution:**
```jsx
import { useActionState } from 'react';

async function sendContact(_prev, formData) {
  const name = String(formData.get('name') || '').trim();
  const msg = String(formData.get('message') || '').trim();
  if (!name || msg.length < 10) {
    return { status: 'error', text: 'Provide your name and a message of at least 10 characters.' };
  }
  return { status: 'ok', text: `Thanks ${name}, we received your message!` };
}

export function ContactForm() {
  const [state, action, pending] = useActionState(sendContact, { status: 'idle', text: '' });
  return (
    <form action={action}>
      <input name="name" placeholder="Your name" />
      <textarea name="message" placeholder="Your message" />
      <button disabled={pending}>{pending ? 'Sending...' : 'Send'}</button>
      {state.text && <p>{state.text}</p>}
    </form>
  );
}
```

### Exercise 10: Write a User-Focused Component Test
**Prompt:** Test that `<ToggleButton />` switches its `aria-pressed` attribute from `"false"` to `"true"`.
**Solution:**
```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, test } from 'vitest';
import ToggleButton from './ToggleButton';

test('toggles aria-pressed when clicked', async () => {
  const user = userEvent.setup();
  render(<ToggleButton label="Mute" />);
  const btn = screen.getByRole('button', { name: 'Mute' });
  expect(btn).toHaveAttribute('aria-pressed', 'false');
  await user.click(btn);
  expect(btn).toHaveAttribute('aria-pressed', 'true');
});
```

---

## Module 7: Common Beginner Mistakes & Mastery Checklist

### Top 10 Beginner Mistakes (and How to Avoid Them)

1. **Mutating state directly (`arr.push(x); setArr(arr)`):** React sees the same array reference and skips re-rendering. Always return a new array/object (`setArr([...arr, x])`).
2. **Calling handlers during render (`onClick={doThing()}`):** Always pass a function (`onClick={doThing}` or `onClick={() => doThing(id)}`).
3. **Using array index as `key` on dynamic lists:** Causes stale UI bugs when items are sorted, filtered, or deleted.
4. **Overusing `useEffect` for derived data:** Don't store `fullName` in state and sync it with `useEffect`; compute `const fullName = `${first} ${last}`` during render.
5. **Forgetting cleanup in `useEffect`:** Event listeners, intervals, and fetches leak memory or cause race conditions if not cleaned up.
6. **Rendering `items.length && <List />`:** Displays a literal `0` on screen when empty. Use `items.length > 0 && <List />`.
7. **Stale closure inside `setInterval` or async callbacks:** Use functional state updates (`setCount((c) => c + 1)`) so you always read the latest state.
8. **Putting Hooks inside `if` blocks or loops:** Breaks React's hook call-order tracking (exception: React 19's `use()`).
9. **Creating a brand-new Promise inside render when calling `use()`:** Causes infinite Suspense loops. Pass Promises from a parent/cache.
10. **Optimizing blindly with `useMemo`/`useCallback` everywhere:** Measure first with React DevTools Profiler, keep renders pure, and let the React Compiler do the heavy lifting.

### Self-Assessment Mastery Checklist

Check off each item only when you can build it **without copying**:

- [ ] **Beginner:** Scaffold a Vite + React app and trace how `main.jsx` mounts `<App />`.
- [ ] **Beginner:** Build components using props, `children`, `useState`, events, `.map()` with keys, and controlled forms.
- [ ] **Intermediate:** Explain when *not* to use `useEffect`, and write clean effect cleanup functions with `AbortController`.
- [ ] **Intermediate:** Share global state cleanly with Context and manage complex state transitions with `useReducer`.
- [ ] **Intermediate:** Extract reusable logic into custom hooks and wrap risky subtrees with Error Boundaries.
- [ ] **Advanced:** Build async forms using React 19 Actions, `useActionState`, and `useOptimistic` with rollback.
- [ ] **Advanced:** Compose `<Suspense>`, `use()`, and `useTransition` for smooth loading and responsive filtering.
- [ ] **Mastery:** Profile re-renders, follow the Rules of React for React Compiler readiness, and write user-centric Vitest + React Testing Library tests.

---

*Next step in your journey: open `06_NextJS_Learning_Guide.md` to take these React 19 skills full-stack with Server Components, App Router, Streaming, and Server Actions.*
