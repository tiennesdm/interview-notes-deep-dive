# Modern CSS Mastery Course Book: From Zero to 2026 Design Engineering

> A step-by-step, textbook-style learning guide designed to take you from changing your very first text color to architecting responsive, themeable, GPU-smooth interfaces with modern 2025–2026 CSS standards.

---

## Course Overview

CSS (**Cascading Style Sheets**) controls how every HTML element looks, flows, responds to screen sizes, and moves. This course book is **not** a list of Q&A flashcards. Every lesson teaches the *why* behind the rules using plain-English analogies, visual ASCII diagrams, small runnable code examples, expected visual outcomes, 3 progressive mini-projects, and 10 hands-on exercises with complete solutions.

### Prerequisites
- Basic familiarity with HTML5 (tags, classes, `id`s, nesting — covered in `01_HTML_Learning_Guide.md`).
- VS Code (with Live Server) and any modern browser (Chrome, Firefox, Edge, or Safari).

### Estimated Study Timeline

| Phase | Focus Area | Suggested Pace |
| :--- | :--- | :--- |
| **Days 1–2** | Module 1: Absolute Beginner & First Styled Page | 1.5–2 hours/day |
| **Days 3–6** | Module 2: Core Foundations (Cascade, Box Model, Units, Position) | 2 hours/day |
| **Days 7–11** | Module 3: Intermediate Builder (Flexbox, Grid, Responsive, Motion) | 2 hours/day |
| **Days 12–16** | Module 4: Advanced Mastery (Subgrid, `@layer`, `:has()`, `oklch`, View Transitions) | 2 hours/day |
| **Days 17–19** | Module 5: 3 Progressive Mini-Projects | 2–3 hours/day |
| **Days 20–21** | Modules 6–7: 10 Practice Exercises & Mastery Checklist | 1.5–2 hours/day |

### Learning Objectives
By the end of this course book, you will be able to:
1. Predict *exactly* which CSS rule wins using the Cascade, Specificity, and Inheritance.
2. Debug box dimensions, margins, stacking contexts, and Flexbox/Grid tracks using DevTools.
3. Build fluid, mobile-first layouts using Flexbox, CSS Grid, Subgrid, and `clamp()`.
4. Craft smooth, accessible animations using transitions, keyframes, and `prefers-reduced-motion`.
5. Architect scalable styles with custom properties, `@layer`, `@scope`, Container Queries, and `:has()`.
6. Use perceptual colors (`oklch()`), View Transitions, scroll-driven animations, and GPU-friendly rendering.

---

## Full Table of Contents

- [Module 1: Absolute Beginner (Zero to First Working Code)](#module-1-absolute-beginner-zero-to-first-working-code)
  - [1.1 Three Ways to Attach CSS (and Which One to Use)](#11-three-ways-to-attach-css-and-which-one-to-use)
  - [1.2 The Core Mental Model & Interior Design Analogy](#12-the-core-mental-model--interior-design-analogy)
  - [1.3 Anatomy of a CSS Rule](#13-anatomy-of-a-css-rule)
  - [1.4 Your First Styled Webpage (Line-by-Line Walkthrough)](#14-your-first-styled-webpage-line-by-line-walkthrough)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - [2.1 Selectors, Combinators & Pseudo-Classes](#21-selectors-combinators--pseudo-classes)
  - [2.2 The Cascade, Specificity & Inheritance](#22-the-cascade-specificity--inheritance)
  - [2.3 The Box Model & `box-sizing: border-box`](#23-the-box-model--box-sizing-border-box)
  - [2.4 Colors, Units & Typography](#24-colors-units--typography)
  - [2.5 Display, Positioning & Stacking Contexts (`z-index`)](#25-display-positioning--stacking-contexts-z-index)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
  - [3.1 Flexbox: Complete 1D Layout Guide](#31-flexbox-complete-1d-layout-guide)
  - [3.2 CSS Grid: Complete 2D Layout Guide](#32-css-grid-complete-2d-layout-guide)
  - [3.3 Responsive Design, Media Queries & Fluid `clamp()`](#33-responsive-design-media-queries--fluid-clamp)
  - [3.4 Custom Properties (`--var`) & Light/Dark Theming](#34-custom-properties---var--lightdark-theming)
  - [3.5 Transitions, Transforms & Keyframe Animations](#35-transitions-transforms--keyframe-animations)
  - [3.6 Debugging CSS with Browser DevTools](#36-debugging-css-with-browser-devtools)
- [Module 4: Advanced Mastery (Modern 2025–2026 CSS)](#module-4-advanced-mastery-modern-20252026-css)
  - [4.1 CSS Subgrid for Perfectly Aligned Cards](#41-css-subgrid-for-perfectly-aligned-cards)
  - [4.2 `@layer` (Cascade Layers) & `@scope`](#42-layer-cascade-layers--scope)
  - [4.3 Container Queries (`@container`)](#43-container-queries-container)
  - [4.4 The Relational Parent Selector (`:has()`) & Native Nesting](#44-the-relational-parent-selector-has--native-nesting)
  - [4.5 Modern Color: `oklch()`, `color-mix()` & `light-dark()`](#45-modern-color-oklch-color-mix--light-dark)
  - [4.6 View Transitions, Scroll-Driven Animations & GPU Performance](#46-view-transitions-scroll-driven-animations--gpu-performance)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
  - [Project 1 (Beginner): Modern Profile Card](#project-1-beginner-modern-profile-card)
  - [Project 2 (Intermediate): Responsive Analytics Dashboard](#project-2-intermediate-responsive-analytics-dashboard)
  - [Project 3 (Advanced): Container-Query Showcase with `oklch()`, `:has()` & Scroll Progress](#project-3-advanced-container-query-showcase-with-oklch-has--scroll-progress)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner (Zero to First Working Code)

### 1.1 Three Ways to Attach CSS (and Which One to Use)

1. **External stylesheet (BEST — use in real projects):**
   ```html
   <link rel="stylesheet" href="styles.css" />
   ```
   Keeps design separate from HTML and lets browsers cache one stylesheet across your entire site.
2. **Internal `<style>` block (great for single-file demos & lessons):**
   ```html
   <style>
     h1 { color: royalblue; }
   </style>
   ```
3. **Inline `style=""` attribute (avoid except for dynamic JS values):**
   ```html
   <p style="color: crimson;">One-off override</p>
   ```

---

### 1.2 The Core Mental Model & Interior Design Analogy

If HTML builds the empty rooms of a house, **CSS is the interior designer**: it decides the wall colors, furniture layout, lighting, typography, spacing, and how rooms rearrange when the house shrinks from a mansion (desktop) to a tiny apartment (mobile phone).

In CSS, **every HTML element is a rectangular box**—even circles, icons, and text links. Master how boxes size, stack, and align, and CSS clicks forever.

---

### 1.3 Anatomy of a CSS Rule

```text
  Selector     Declaration Block
 ┌────┴────┐ ┌────────────────────────┐
  .greeting  {
    color:      #1d4ed8;   <-- Property: Value; (a declaration)
    font-size:  1.25rem;
  }
```

- **Selector:** *Which* HTML elements to target (`.greeting` selects `class="greeting"`).
- **Property:** *What* visual trait to change (`color`, `padding`, `display`).
- **Value:** *How* to change it (`#1d4ed8`, `1rem`, `flex`).
- **Semicolon (`;`):** Always end every declaration with a semicolon!

---

### 1.4 Your First Styled Webpage (Line-by-Line Walkthrough)

Save this as `index.html` and open it with Live Server:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>First Styled Page</title>
    <style>
      body {
        font-family: system-ui, -apple-system, sans-serif;
        background-color: #f1f5f9;
        color: #0f172a;
        margin: 0;
        padding: 2rem;
      }

      .card {
        max-width: 480px;
        background-color: #ffffff;
        padding: 1.5rem;
        border-radius: 12px;
        border: 1px solid #e2e8f0;
      }

      .card h1 {
        margin-top: 0;
        color: #1d4ed8;
      }

      .btn {
        display: inline-block;
        background-color: #1d4ed8;
        color: #ffffff;
        padding: 0.6rem 1.1rem;
        border-radius: 8px;
        text-decoration: none;
      }
    </style>
  </head>
  <body>
    <article class="card">
      <h1>Welcome to CSS!</h1>
      <p>Every element is a box that we can space, color, and align.</p>
      <a class="btn" href="#start">Start Learning</a>
    </article>
  </body>
</html>
```

**Expected Output:**
A soft slate-gray page displaying a crisp white rounded card containing a royal-blue heading, dark readable body text, and a solid blue rounded button.

**Key Walkthrough:**
- `system-ui, -apple-system, sans-serif` uses the user's native OS font (fast, zero download).
- `margin: 0` removes the browser's default 8px gap around `<body>`.
- `max-width: 480px` keeps the card comfortable to read on wide screens while shrinking gracefully on phones.

---

## Module 2: Core Foundations

### 2.1 Selectors, Combinators & Pseudo-Classes

```css
/* Basic selectors */
p { line-height: 1.6; }                /* Type (element) selector */
.alert { border-left: 4px solid red; } /* Class selector (reusable) */
#site-nav { display: flex; }           /* ID selector (unique) */
[type="email"] { border-color: blue; } /* Attribute selector */

/* Combinators (relationships between elements) */
article p { margin-bottom: 1rem; }     /* Descendant (any depth) */
nav > ul { list-style: none; }         /* Direct child only */
h2 + p { font-size: 1.1rem; }          /* Adjacent sibling (immediately after) */
h2 ~ p { color: #334155; }             /* General sibling (any following p) */

/* Pseudo-classes (element states) & Pseudo-elements (sub-parts) */
a:hover { text-decoration: underline; }
button:focus-visible { outline: 3px solid #2563eb; outline-offset: 2px; }
li:nth-child(even) { background: #f8fafc; }
p::first-letter { font-weight: 700; }
.badge::before { content: "● "; color: #16a34a; }
```

> **Accessibility Rule:** Never remove focus outlines with `outline: none` unless you replace them with a clearly visible `:focus-visible` style.

---

### 2.2 The Cascade, Specificity & Inheritance

When two rules target the same element and conflict, CSS resolves the winner in this exact order:

1. **Origin & `!important`** (avoid `!important` in normal app code).
2. **Cascade Layer (`@layer`)** (we cover this in Module 4).
3. **Specificity score `(ID, Class, Element)`**:

| Selector | Specificity `(ID, Class, Element)` | Strength |
| :--- | :---: | :--- |
| `p` | `(0, 0, 1)` | Weakest |
| `.btn` | `(0, 1, 0)` | Stronger |
| `header .btn:hover` | `(0, 2, 1)` | Stronger still |
| `#submit` | `(1, 0, 0)` | Very strong |
| `style="..."` (inline) | `(1, 0, 0, 0)` | Overrides stylesheets |

4. **Source Order:** On a tie, **the rule written last wins**.

**Inheritance:** Some properties flow naturally from parent to child (`color`, `font-family`, `line-height`, `text-align`). Others do **not** (`border`, `padding`, `margin`, `width`, `background`).

---

### 2.3 The Box Model & `box-sizing: border-box`

Every box consists of 4 concentric layers:

```text
+--------------------------------------------+
| Margin (transparent outer breathing room)  |
|  +--------------------------------------+  |
|  | Border (visible frame around box)    |  |
|  |  +--------------------------------+  |  |
|  |  | Padding (inner cushion)        |  |  |
|  |  |  +--------------------------+  |  |  |
|  |  |  | Content (text / image)   |  |  |  |
|  |  |  +--------------------------+  |  |  |
|  |  +--------------------------------+  |  |
|  +--------------------------------------+  |
+--------------------------------------------+
```

By default, CSS uses `box-sizing: content-box`, meaning `width: 300px` plus `padding: 20px` actually renders **340px wide**—causing frustrating overflows! Always put this reset at the top of every project:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```
Now `width: 300px` **includes** padding and border, keeping math predictable.

**Vertical Margin Collapse:** Two stacked block elements with `margin-bottom: 20px` and `margin-top: 30px` share **30px** (the larger value), *not* 50px. Margins inside Flex or Grid containers never collapse.

---

### 2.4 Colors, Units & Typography

**Relative vs Absolute Units:**
- `px`: Fixed pixel (good for `1px` borders, shadows).
- `rem`: Relative to the root `<html>` font size (usually `16px`). Best for **font sizes, spacing, and radii** because it respects user zoom/accessibility settings.
- `em`: Relative to the *current element's* font size (handy for buttons whose padding scales with text size).
- `%`: Relative to the parent box.
- `vw` / `vh` / `dvh`: Viewport percentages (`100dvh` adapts properly when mobile browser address bars shrink or expand!).
- `ch`: Width of the `0` glyph — ideal for readable line length: `max-width: 65ch`.

```css
body {
  font-family: "Inter", system-ui, sans-serif;
  font-size: 1rem;         /* 16px default */
  line-height: 1.6;        /* Unitless multiplier = best practice */
  color: hsl(222 47% 11%); /* Hue Saturation Lightness */
}

article p {
  max-width: 65ch;         /* Optimal 55–75 characters per line */
}
```

---

### 2.5 Display, Positioning & Stacking Contexts (`z-index`)

| `position` | Behavior |
| :--- | :--- |
| `static` | Default normal document flow (`top`/`left` ignored). |
| `relative` | Stays in flow, nudged from itself; creates an anchor for `absolute` children. |
| `absolute` | Removed from flow; positioned relative to the nearest non-static ancestor. |
| `fixed` | Removed from flow; pinned to the browser viewport (headers, floating chat buttons). |
| `sticky` | Scrolls normally until hitting a threshold (e.g., `top: 0`), then sticks! |

```css
.navbar {
  position: sticky;
  top: 0;
  z-index: 100;
  background: white;
  border-bottom: 1px solid #e2e8f0;
}

.avatar-wrapper {
  position: relative;
  display: inline-block;
}

.status-dot {
  position: absolute;
  bottom: 2px;
  right: 2px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #22c55e;
  border: 2px solid white;
}
```

> **Stacking Context Tip:** `z-index` only works on positioned elements (or Flex/Grid items). Properties like `transform`, `opacity < 1`, or `filter` silently create a *new stacking context*, trapping children's `z-index` inside that parent. Use `isolation: isolate` when you want to create a clean stacking context intentionally!

---

## Module 3: Intermediate Builder Level

### 3.1 Flexbox: Complete 1D Layout Guide

Use **Flexbox** for **one-dimensional layouts**—aligning items in a single row *or* a single column (navbars, button groups, centering content, card footers).

```text
Main Axis (flex-direction: row) ------------------->
+--------------------------------------------------+
| [ Item 1 ]   [ Item 2 ]   [ Item 3 ]             |  Cross Axis
+--------------------------------------------------+      |
                                                          v
```

```css
/* Classic responsive navbar */
.header {
  display: flex;
  justify-content: space-between; /* Main-axis spacing */
  align-items: center;            /* Cross-axis centering */
  gap: 1rem;
  flex-wrap: wrap;                /* Wrap gracefully on narrow screens */
}

/* Shorthand flex: <grow> <shrink> <basis> */
.sidebar { flex: 0 0 240px; } /* Fixed 240px, don't grow or shrink */
.content { flex: 1 1 0%; }    /* Fill all remaining space */

/* Dead-simple centering (2 lines!) */
.center-box {
  display: flex;
  place-content: center;
  align-items: center;
  min-height: 200px;
}
```

**Expected Output:** Navbar items sit neatly on one line with logo left, links right, and wrap smoothly instead of overflowing on phones.

---

### 3.2 CSS Grid: Complete 2D Layout Guide

Use **CSS Grid** for **two-dimensional layouts**—controlling both **rows AND columns** at the same time (page shells, dashboards, photo galleries, magazine layouts).

```css
/* Auto-responsive card grid — ZERO media queries required! */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr));
  gap: 1.5rem;
}

/* Named page layout areas */
.app-shell {
  display: grid;
  min-height: 100dvh;
  grid-template-columns: 220px 1fr;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
}

.app-header  { grid-area: header; }
.app-sidebar { grid-area: sidebar; }
.app-main    { grid-area: main; }
.app-footer  { grid-area: footer; }
```

**Visual Map:**
```text
+----------------------------------+
|             header               |
+----------+-----------------------+
| sidebar  |         main          |
+----------+-----------------------+
|             footer               |
+----------------------------------+
```

> **Magic Formula:** `repeat(auto-fit, minmax(min(100%, 260px), 1fr))` creates as many 260px+ columns as fit, stretches them evenly to fill remaining space (`1fr`), and collapses safely to 1 column even on ultra-narrow screens.

---

### 3.3 Responsive Design, Media Queries & Fluid `clamp()`

Follow a **mobile-first** workflow: write base styles for small screens first, then layer `min-width` enhancements for tablets and desktops.

```css
/* Mobile base: single column */
.app-shell {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

/* Tablet & up (modern range syntax supported in all evergreens) */
@media (width >= 768px) {
  .app-shell {
    grid-template-columns: 240px 1fr;
    gap: 1.5rem;
  }
}

/* Fluid typography with clamp(min, preferred, max) */
h1 {
  font-size: clamp(1.75rem, 1.1rem + 2.5vw, 3.25rem);
  line-height: 1.15;
}
```
> With `clamp()`, headings smoothly glide from `1.75rem` (28px on phones) to `3.25rem` (52px on desktops) without sudden breakpoint jumps!

---

### 3.4 Custom Properties (`--var`) & Light/Dark Theming

CSS Custom Properties (variables) are live in the browser, cascade down the DOM, and update instantly for theming:

```css
:root {
  --bg: #f8fafc;
  --surface: #ffffff;
  --text: #0f172a;
  --accent: #2563eb;
  --radius: 0.75rem;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0f172a;
    --surface: #1e293b;
    --text: #f1f5f9;
    --accent: #60a5fa;
  }
}

body {
  background: var(--bg);
  color: var(--text);
}

.panel {
  background: var(--surface);
  border-radius: var(--radius);
}
```

---

### 3.5 Transitions, Transforms & Keyframe Animations

- **Transitions** animate smoothly between two states (e.g., default → `:hover`).
- **Keyframes** run multi-step animations automatically (spinners, entrances, pulse badges).

```css
.button {
  background: var(--accent);
  color: white;
  transition: transform 180ms ease, opacity 180ms ease;
}

.button:hover {
  transform: translateY(-2px);
  opacity: 0.92;
}

@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(14px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-card {
  animation: fade-up 500ms cubic-bezier(0.22, 1, 0.36, 1) both;
}

/* Always respect users who get motion sickness */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

### 3.6 Debugging CSS with Browser DevTools

1. **Styles Pane:** See every matching rule, crossed-out overridden declarations, and live-edit values with arrow keys (`↑`/`↓`).
2. **Computed Pane:** View the *final resolved pixel values* and click the small arrow next to any property to jump directly to the winning rule.
3. **Interactive Box Model Diagram:** Inspect exact `content`, `padding`, `border`, and `margin` sizes directly over the page.
4. **Grid / Flex Overlays:** Click the small `grid` or `flex` badge inside the Elements DOM tree to visualize track lines, gap regions, and alignment axes live on screen.

---

## Module 4: Advanced Mastery (Modern 2025–2026 CSS)

### 4.1 CSS Subgrid for Perfectly Aligned Cards

Without Subgrid, cards in a row have uneven headings, descriptions, and misaligned footer buttons. **Subgrid** lets child cards inherit the parent grid's exact row tracks!

```css
.pricing-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.pricing-card {
  display: grid;
  grid-template-rows: subgrid; /* Share rows with siblings */
  grid-row: span 3;            /* Title, body, CTA button */
  gap: 0.75rem;
  padding: 1.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 12px;
}
```
**Expected Output:** Even if Card 2 has a 4-line description and Card 1 has a 1-line description, all three titles, bodies, and CTA buttons line up on **razor-sharp horizontal lines**.

---

### 4.2 `@layer` (Cascade Layers) & `@scope`

**Cascade Layers (`@layer`)** solve specificity wars permanently by letting you declare explicit priority tiers upfront:

```css
/* Declare layer order from lowest -> highest priority */
@layer reset, base, components, utilities;

@layer reset {
  *, *::before, *::after { box-sizing: border-box; }
}

@layer base {
  body { font-family: system-ui, sans-serif; margin: 0; }
}

@layer components {
  #special .btn { background: #1d4ed8; }
}

@layer utilities {
  /* Even a single class here beats #special .btn in components! */
  .bg-danger { background: #dc2626; }
}
```

**`@scope`** keeps styles strictly inside a component boundary without leaking into nested slots ("donut scoping"):

```css
@scope (.card) to (.card-content) {
  h2 { color: #1d4ed8; } /* Styles card header, NOT headings inside slot */
}
```

---

### 4.3 Container Queries (`@container`)

Media queries respond to the **browser viewport**. **Container Queries** let a component respond to **its own parent container's width**—so the exact same `<article class="product-card">` works inside a narrow sidebar *and* a wide hero section!

```css
.card-slot {
  container-type: inline-size;
  container-name: product;
}

.product-card {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

/* Switch to horizontal layout when the CONTAINER (not viewport!) is >= 460px */
@container product (width >= 460px) {
  .product-card {
    flex-direction: row;
    align-items: center;
  }
}
```

---

### 4.4 The Relational Parent Selector (`:has()`) & Native Nesting

For 20 years, CSS could only look *down* the DOM tree. `:has()` lets you style a **parent based on its children**—paired with native CSS nesting:

```css
/* Highlight the entire card when its checkbox is checked */
.plan-card {
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  padding: 1rem;
  transition: border-color 150ms ease, background 150ms ease;

  &:has(input[type="checkbox"]:checked) {
    border-color: #2563eb;
    background: #eff6ff;
  }

  /* Add extra columns only if an image is actually present */
  &:has(> img) {
    display: grid;
    grid-template-columns: 120px 1fr;
    gap: 1rem;
  }
}
```

---

### 4.5 Modern Color: `oklch()`, `color-mix()` & `light-dark()`

`oklch(Lightness Chroma Hue)` is **perceptually uniform**: two colors with the same lightness value actually *look* equally bright to human eyes (unlike `hsl()` where yellow looks much brighter than blue).

```css
:root {
  color-scheme: light dark;

  --brand: oklch(0.58 0.21 262); /* Vivid balanced blue */
  --brand-hover: color-mix(in oklch, var(--brand), black 15%);
  --brand-soft: color-mix(in oklch, var(--brand), white 88%);

  /* Automatic light/dark value switching in a single line! */
  --surface: light-dark(oklch(0.99 0 0), oklch(0.20 0.02 260));
  --ink: light-dark(oklch(0.18 0.02 260), oklch(0.94 0.01 260));
}
```

---

### 4.6 View Transitions, Scroll-Driven Animations & GPU Performance

**Scroll-Driven Reading Progress Bar (Zero JavaScript!):**

```css
.reading-progress {
  position: fixed;
  inset: 0 0 auto 0;
  height: 4px;
  background: var(--brand);
  transform-origin: left center;
  animation: grow-bar linear;
  animation-timeline: scroll(root);
}

@keyframes grow-bar {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

**View Transitions API (Cross-fade between states/pages):**

```css
/* Smoothly morph elements sharing a view-transition-name */
.hero-photo { view-transition-name: active-photo; }

/* Multi-page opt-in (zero JS in supported browsers) */
@view-transition {
  navigation: auto;
}
```

**GPU Performance Golden Rule:**
Only animate **compositor-friendly** properties that skip layout & paint recalculation:
- **FAST (60/120fps GPU):** `transform`, `opacity`, `clip-path`, `filter`.
- **SLOW (triggers layout thrash):** `width`, `height`, `top`, `left`, `margin`, `padding`.

---

## Module 5: 3 Progressive Mini-Projects

### Project 1 (Beginner): Modern Profile Card

**Goal:** Combine `box-sizing`, box model spacing, Flexbox alignment, avatar positioning, and hover transitions.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Profile Card</title>
    <style>
      *, *::before, *::after { box-sizing: border-box; }

      body {
        margin: 0;
        min-height: 100dvh;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 1.5rem;
        font-family: system-ui, -apple-system, sans-serif;
        background: #f1f5f9;
        color: #0f172a;
      }

      .profile-card {
        width: min(100%, 340px);
        background: #ffffff;
        border: 1px solid #e2e8f0;
        border-radius: 16px;
        padding: 1.75rem;
        text-align: center;
        box-shadow: 0 12px 24px -10px rgb(15 23 42 / 0.12);
      }

      .avatar-wrap {
        position: relative;
        width: 88px;
        height: 88px;
        margin: 0 auto 1rem;
      }

      .avatar {
        width: 100%;
        height: 100%;
        border-radius: 50%;
        display: grid;
        place-items: center;
        background: #dbeafe;
        color: #1d4ed8;
        font-size: 1.75rem;
        font-weight: 700;
      }

      .online-dot {
        position: absolute;
        bottom: 4px;
        right: 4px;
        width: 16px;
        height: 16px;
        border-radius: 50%;
        background: #22c55e;
        border: 3px solid #ffffff;
      }

      .role {
        margin: 0.25rem 0 1rem;
        color: #475569;
        font-size: 0.95rem;
      }

      .actions {
        display: flex;
        gap: 0.75rem;
        justify-content: center;
      }

      .btn {
        flex: 1;
        padding: 0.6rem 1rem;
        border-radius: 10px;
        border: 1px solid #cbd5e1;
        background: #ffffff;
        color: #0f172a;
        font-weight: 600;
        cursor: pointer;
        transition: transform 150ms ease, background 150ms ease;
      }

      .btn-primary {
        background: #2563eb;
        border-color: #2563eb;
        color: #ffffff;
      }

      .btn:hover { transform: translateY(-2px); }
      .btn:focus-visible { outline: 3px solid #60a5fa; outline-offset: 2px; }
    </style>
  </head>
  <body>
    <article class="profile-card">
      <div class="avatar-wrap">
        <div class="avatar" aria-hidden="true">AR</div>
        <span class="online-dot" title="Online"></span>
      </div>
      <h1>Aarav Rao</h1>
      <p class="role">Frontend Developer · Design Systems</p>
      <div class="actions">
        <button class="btn btn-primary" type="button">Follow</button>
        <button class="btn" type="button">Message</button>
      </div>
    </article>
  </body>
</html>
```

---

### Project 2 (Intermediate): Responsive Analytics Dashboard

**Goal:** Combine CSS Grid named areas, mobile-first breakpoints, custom properties with automatic dark mode, and auto-fit KPI cards.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Responsive Dashboard</title>
    <style>
      :root {
        --bg: #f8fafc;
        --surface: #ffffff;
        --border: #e2e8f0;
        --text: #0f172a;
        --muted: #64748b;
        --accent: #2563eb;
      }

      @media (prefers-color-scheme: dark) {
        :root {
          --bg: #0f172a;
          --surface: #1e293b;
          --border: #334155;
          --text: #f8fafc;
          --muted: #94a3b8;
          --accent: #60a5fa;
        }
      }

      *, *::before, *::after { box-sizing: border-box; }

      body {
        margin: 0;
        font-family: system-ui, sans-serif;
        background: var(--bg);
        color: var(--text);
      }

      .shell {
        display: grid;
        min-height: 100dvh;
        grid-template-columns: 1fr;
        grid-template-areas:
          "header"
          "sidebar"
          "main";
      }

      @media (width >= 768px) {
        .shell {
          grid-template-columns: 220px 1fr;
          grid-template-rows: auto 1fr;
          grid-template-areas:
            "sidebar header"
            "sidebar main";
        }
      }

      header {
        grid-area: header;
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 1rem 1.5rem;
        background: var(--surface);
        border-bottom: 1px solid var(--border);
      }

      aside {
        grid-area: sidebar;
        padding: 1.25rem;
        background: var(--surface);
        border-right: 1px solid var(--border);
      }

      aside ul {
        list-style: none;
        padding: 0;
        margin: 1rem 0 0;
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
      }

      @media (width >= 768px) {
        aside ul { flex-direction: column; }
      }

      aside a {
        display: block;
        padding: 0.5rem 0.75rem;
        border-radius: 8px;
        color: var(--text);
        text-decoration: none;
      }

      aside a:hover { background: var(--bg); }

      main {
        grid-area: main;
        padding: 1.5rem;
      }

      .kpi-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr));
        gap: 1rem;
      }

      .kpi {
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: 12px;
        padding: 1.25rem;
      }

      .kpi p {
        margin: 0;
        color: var(--muted);
        font-size: 0.875rem;
      }

      .kpi strong {
        display: block;
        margin-top: 0.35rem;
        font-size: clamp(1.5rem, 1.2rem + 1vw, 2rem);
        color: var(--accent);
      }
    </style>
  </head>
  <body>
    <div class="shell">
      <header>
        <strong>Overview</strong>
        <span>Q4 2026</span>
      </header>
      <aside aria-label="Dashboard navigation">
        <strong>Acme Analytics</strong>
        <nav>
          <ul>
            <li><a href="#">Dashboard</a></li>
            <li><a href="#">Revenue</a></li>
            <li><a href="#">Users</a></li>
            <li><a href="#">Settings</a></li>
          </ul>
        </nav>
      </aside>
      <main>
        <section class="kpi-grid" aria-label="Key metrics">
          <div class="kpi"><p>Active Users</p><strong>14,820</strong></div>
          <div class="kpi"><p>Conversion</p><strong>4.6%</strong></div>
          <div class="kpi"><p>MRR</p><strong>\$48,200</strong></div>
          <div class="kpi"><p>Uptime</p><strong>99.98%</strong></div>
        </section>
      </main>
    </div>
  </body>
</html>
```

---

### Project 3 (Advanced): Container-Query Showcase with `oklch()`, `:has()` & Scroll Progress

**Goal:** Combine `@layer`, `oklch()` / `color-mix()` / `light-dark()`, `@container`, `:has()`, native nesting, and a zero-JS scroll-driven progress bar.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Modern 2026 CSS Showcase</title>
    <style>
      @layer reset, tokens, components;

      @layer reset {
        *, *::before, *::after { box-sizing: border-box; }
        body { margin: 0; font-family: system-ui, sans-serif; }
      }

      @layer tokens {
        :root {
          color-scheme: light dark;
          --brand: oklch(0.58 0.21 262);
          --brand-tint: color-mix(in oklch, var(--brand), transparent 88%);
          --bg: light-dark(oklch(0.98 0.005 260), oklch(0.15 0.02 260));
          --surface: light-dark(oklch(1 0 0), oklch(0.21 0.02 260));
          --ink: light-dark(oklch(0.18 0.02 260), oklch(0.95 0.01 260));
          --border: light-dark(oklch(0.88 0.01 260), oklch(0.32 0.02 260));
        }

        body { background: var(--bg); color: var(--ink); line-height: 1.5; }
      }

      @layer components {
        .scroll-bar {
          position: fixed;
          inset: 0 0 auto 0;
          height: 4px;
          background: var(--brand);
          transform-origin: left center;
          animation: progress linear;
          animation-timeline: scroll(root);
        }

        @keyframes progress {
          from { transform: scaleX(0); }
          to   { transform: scaleX(1); }
        }

        .wrap {
          max-width: 960px;
          margin: 0 auto;
          padding: 3rem 1.5rem 6rem;
          display: grid;
          gap: 1.5rem;
        }

        .slot {
          container-type: inline-size;
          container-name: showcase;
        }

        .card {
          display: grid;
          gap: 1rem;
          padding: 1.25rem;
          border-radius: 16px;
          background: var(--surface);
          border: 2px solid var(--border);
          transition: border-color 180ms ease, background 180ms ease;

          &:has(input:checked) {
            border-color: var(--brand);
            background: var(--brand-tint);
          }

          .thumb {
            height: 120px;
            border-radius: 10px;
            background: linear-gradient(135deg, var(--brand), oklch(0.72 0.16 200));
          }

          label {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            font-weight: 600;
            cursor: pointer;
          }
        }

        @container showcase (width >= 520px) {
          .card {
            grid-template-columns: 200px 1fr;
            align-items: center;
          }
        }

        .narrow-column {
          display: grid;
          grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
          gap: 1.25rem;
        }
      }
    </style>
  </head>
  <body>
    <div class="scroll-bar" aria-hidden="true"></div>
    <main class="wrap">
      <h1>Container Queries &amp; <code>:has()</code></h1>
      <p>Notice the exact same <code>.card</code> renders horizontally in the wide slot and vertically in the narrow slots below. Toggle a checkbox to watch <code>:has()</code> highlight its parent!</p>

      <!-- Wide container -->
      <div class="slot">
        <article class="card">
          <div class="thumb" aria-hidden="true"></div>
          <div>
            <h2>Pro Starter Kit</h2>
            <p>Adapts to its container width automatically with zero media queries.</p>
            <label><input type="checkbox" /> Bookmark this kit</label>
          </div>
        </article>
      </div>

      <!-- Narrow containers -->
      <div class="narrow-column">
        <div class="slot">
          <article class="card">
            <div class="thumb" aria-hidden="true"></div>
            <div>
              <h2>Grid Templates</h2>
              <p>Same HTML, stacked neatly because its container is narrower.</p>
              <label><input type="checkbox" checked /> Bookmark</label>
            </div>
          </article>
        </div>
        <div class="slot">
          <article class="card">
            <div class="thumb" aria-hidden="true"></div>
            <div>
              <h2>Color Tokens</h2>
              <p>Balanced <code>oklch()</code> palette that flips cleanly for dark mode.</p>
              <label><input type="checkbox" /> Bookmark</label>
            </div>
          </article>
        </div>
      </div>
    </main>
  </body>
</html>
```

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

### Exercise 1: Predict the Winner (Specificity)
Between `#nav a` and `.site-header nav ul li a`, which rule wins for `color`?
**Solution:** `#nav a` wins because its specificity is `(1, 0, 1)` vs `(0, 1, 4)`. A single ID beats any number of classes or element selectors.

### Exercise 2: Bulletproof Box Sizing
Write the universal reset so `padding` and `border` never inflate declared `width` values.
**Solution:**
```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

### Exercise 3: Perfect Centering in 3 Lines
Center a child element horizontally and vertically inside `.stage` (`min-height: 300px`).
**Solution:**
```css
.stage {
  display: grid;
  place-items: center;
  min-height: 300px;
}
```

### Exercise 4: Space-Between Navbar
Align `.logo` on the far left and `.links` on the far right on one vertically centered line.
**Solution:**
```css
.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}
```

### Exercise 5: Auto-Responsive Card Grid
Build a grid whose cards are at least `250px` wide and wrap automatically with no media queries.
**Solution:**
```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 250px), 1fr));
  gap: 1.25rem;
}
```

### Exercise 6: Fluid Heading with `clamp()`
Scale an `<h2>` smoothly from `1.5rem` on small phones to `2.75rem` on wide desktops.
**Solution:**
```css
h2 {
  font-size: clamp(1.5rem, 1rem + 2vw, 2.75rem);
}
```

### Exercise 7: Sticky Header with Safe Stacking
Keep `<header>` glued to the top during scrolling and above normal content.
**Solution:**
```css
header {
  position: sticky;
  top: 0;
  z-index: 50;
  background: white;
}
```

### Exercise 8: Respect Reduced Motion
Disable all decorative transitions and animations for users who enable reduced motion in their OS.
**Solution:**
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Exercise 9: Parent Highlight with `:has()`
Give `.field` a crimson border whenever it contains an invalid focused input.
**Solution:**
```css
.field:has(input:invalid:focus) {
  border: 2px solid crimson;
}
```

### Exercise 10: Cascade Layer Priority
Define `reset`, `base`, and `utilities` layers so a single utility class `.hidden` always wins.
**Solution:**
```css
@layer reset, base, utilities;

@layer utilities {
  .hidden { display: none; }
}
```

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### 10 Common Beginner Mistakes to Avoid
1. **Forgetting `box-sizing: border-box`** → Causes mysterious horizontal scrollbars whenever padding is added to `width: 100%`.
2. **Spamming `!important`** → Turns stylesheets into an unmaintainable arms race. Use `@layer` or lower specificity instead.
3. **Hardcoding `height` on text containers** → Breaks and clips text when users resize screens or bump browser font size. Use `min-height` or natural padding.
4. **Using `outline: none` without `:focus-visible`** → Makes websites unusable for keyboard-only users.
5. **Animating `width`, `height`, `top`, or `left`** → Drops frames on mobile. Animate `transform` and `opacity`.
6. **Using `z-index: 999999` blindly** → Fails when a parent creates an unexpected stacking context (`transform`, `opacity < 1`, `filter`).
7. **Forgetting `gap` in Flex/Grid** → Adding fragile `margin-right` hacks creates uneven edge spacing. Use `gap`.
8. **Using `100vh` on mobile hero banners** → Gets clipped by mobile browser toolbars. Use `100dvh`.
9. **Forgetting `min(100%, ...)` inside Grid `minmax()`** → Causes overflow on screens narrower than the minimum pixel value.
10. **Writing desktop-first styles without checking 360px** → Always test narrow viewports first in DevTools.

### Self-Assessment Mastery Checklist
Check off each skill once you can apply it comfortably **from memory**:

- [ ] I set `box-sizing: border-box` and use `rem`, `em`, `ch`, `%`, and `dvh` intentionally.
- [ ] I can calculate CSS specificity `(ID, Class, Element)` and explain the Cascade order.
- [ ] I build 1D layouts with Flexbox (`justify-content`, `align-items`, `flex-wrap`, `gap`, `flex`).
- [ ] I build 2D layouts with CSS Grid (`grid-template-areas`, `auto-fit`, `minmax(min(100%, ...), 1fr)`).
- [ ] I design mobile-first responsive layouts with range media queries and fluid `clamp()` typography.
- [ ] I manage themes cleanly using CSS custom properties and `prefers-color-scheme` / `light-dark()`.
- [ ] I craft smooth GPU-accelerated transitions and keyframes while honoring `prefers-reduced-motion`.
- [ ] I inspect overridden rules, box models, and Flex/Grid overlays in browser DevTools.
- [ ] I align nested card internals using CSS Subgrid.
- [ ] I organize specificity cleanly using `@layer` and `@scope`.
- [ ] I build reusable components with `@container` queries and `:has()` relational selectors.
- [ ] I use perceptual colors with `oklch()` / `color-mix()`, View Transitions, and scroll-driven animations.
