# HTML5 & Web Accessibility Interview Preparation Notes (Basic → Staff/Architect)

**Target Roles:** Frontend Engineer, UI Engineer, Accessibility Specialist, Full-Stack Engineer  
**Difficulty Progression:** `Basic → Intermediate → Advanced → Staff/Architect`  
**Scope:** HTML5 Semantics, Document Parsing, Forms & Validation, Accessibility (WCAG 2.2 / ARIA), SEO & Structured Data, Media/Performance (`srcset`, `preload`, `fetchpriority`), Security (CSP, `sandbox`, `noopener`) & Native APIs (`<dialog>`, Popover, Web Components)

---

## Table of Contents

1. [Section 1: Fundamentals (Basic)](#section-1-fundamentals-basic)
2. [Section 2: Core Mechanics & Intermediate Concepts](#section-2-core-mechanics--intermediate-concepts)
3. [Section 3: Advanced & Production Patterns](#section-3-advanced--production-patterns)
4. [Section 4: Architecture Diagram](#section-4-architecture-diagram)
5. [Section 5: Top 22 Interview Questions & Deep Answers](#section-5-top-22-interview-questions--deep-answers)
6. [Section 6: Common Pitfalls & Anti-Patterns](#section-6-common-pitfalls--anti-patterns)
7. [Section 7: 2-Minute Quick Revision Cheat Sheet](#section-7-2-minute-quick-revision-cheat-sheet)

---

## Section 1: Fundamentals (Basic)

### 1.1 Document Structure & `<!DOCTYPE html>`
`<!DOCTYPE html>` triggers **standards mode** in browsers. Omitting it falls back to **quirks mode** (legacy IE5 box model & layout bugs). Always set `lang` on `<html>` (drives screen reader pronunciation, spellcheck, and hyphenation) and `<meta name="viewport" content="width=device-width, initial-scale=1">` for responsive scaling.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Page Title | Brand</title>
    <meta name="description" content="Concise 150-char summary for search results." />
  </head>
  <body>
    <a href="#main-content" class="skip-link">Skip to main content</a>
    <header><nav aria-label="Primary">...</nav></header>
    <main id="main-content">
      <article><h1>Main Heading</h1><p>Content...</p></article>
    </main>
    <footer>...</footer>
  </body>
</html>
```

### 1.2 Semantic HTML5 Landmark Elements
Semantic tags convey **meaning and structure** to browsers, search engines, and assistive technologies (screen readers allow jumping directly between landmarks):
- `<header>`, `<nav>`, `<main>` (only **one visible `<main>`** per document), `<article>` (self-contained, syndicatable), `<section>` (thematic group, usually with a heading), `<aside>` (complementary/sidebar), `<footer>`.
- **Content semantics:** `<time datetime="2026-12-20">`, `<figure>` + `<figcaption>`, `<address>`, `<mark>`, `<details>` + `<summary>` (native zero-JS accordion!).

### 1.3 Block vs Inline vs Inline-Block (Legacy Mental Model)
Modern CSS controls layout via `display` (and flow vs flex/grid), but HTML's **content categories** still govern *valid nesting*:
- You cannot nest block/flow elements (`<div>`, `<p>`, `<section>`) inside `<p>` (the parser auto-closes the `<p>`!).
- You cannot nest interactive elements inside interactive elements (`<button><a href="#">...</a></button>` is invalid HTML and breaks accessibility).
- `<span>`, `<a>`, `<strong>`, `<em>` are phrasing content; `<div>`, `<p>`, `<ul>`, `<table>`, `<header>` are flow/sectioning content.

### 1.4 Native Forms & Constraint Validation
Always wrap interactive inputs in `<form>` with proper `<label for="id">`:

```html
<form action="/api/register" method="POST">
  <fieldset>
    <legend>Account Details</legend>

    <label for="email">Work Email</label>
    <input
      id="email"
      name="email"
      type="email"
      autocomplete="email"
      required
    />

    <label for="code">Invite Code</label>
    <input
      id="code"
      name="code"
      type="text"
      pattern="[A-Z0-9]{6}"
      minlength="6"
      maxlength="6"
      inputmode="text"
      aria-describedby="code-hint"
    />
    <small id="code-hint">6 uppercase letters or digits.</small>

    <button type="submit">Create Account</button>
  </fieldset>
</form>
```

> Always specify `type="button"` on non-submit buttons inside a `<form>`, because `<button>` defaults to `type="submit"`.

### 1.5 Data Attributes (`data-*`)
Custom attributes store non-visual metadata directly on DOM elements, accessible in JS via `el.dataset.userId` (automatically camelCased from `data-user-id`) and in CSS via `[data-state="open"]` or `attr(data-tooltip)`.

---

## Section 2: Core Mechanics & Intermediate Concepts

### 2.1 Script Loading: Normal vs `async` vs `defer` vs `type="module"`
| Attribute | Downloads | Executes | Blocks HTML Parser? | Execution Order Guaranteed? |
| :--- | :--- | :--- | :--- | :--- |
| `<script>` (none) | Immediately | Immediately | **Yes** (both download & exec) | Yes |
| `<script async>` | Parallel | Immediately when downloaded | Only during execution | **No** (first finished runs first) |
| `<script defer>` | Parallel | After HTML parsing, before `DOMContentLoaded` | **No** | **Yes** (document order) |
| `<script type="module">` | Parallel | Deferred by default | **No** | **Yes** (unless `async` added) |

- Use `defer` for app scripts that need the DOM or depend on each other.
- Use `async` only for independent third-party scripts (analytics, ads).

### 2.2 Resource Hints (Performance Control)
| Hint | Effect | Best Use Case |
| :--- | :--- | :--- |
| `<link rel="dns-prefetch" href="//api.example.com">` | Resolves DNS early | Minor third-party origins |
| `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | DNS + TCP + TLS handshake early | Critical external origins (CDN, API, fonts) |
| `<link rel="preload" href="/hero.avif" as="image" fetchpriority="high">` | High-priority download for *current* page | LCP hero image, critical WOFF2 font |
| `<link rel="prefetch" href="/next.js">` | Low-priority idle download for *next* page | Likely next-route assets |
| `<link rel="modulepreload" href="/app.js">` | Preloads & parses ES module graph | SPA entry chunks |

> **Trap:** Preloading too many assets starves the actual LCP image. Always set `as="..."` accurately and add `crossorigin` when preloading fonts (otherwise browsers download the font *twice*!).

### 2.3 Responsive Images (`srcset`, `sizes`, `<picture>`)
Two distinct use cases:
1. **Resolution switching** (same image, different sizes) → `<img srcset sizes>`:
```html
<img
  src="/house-800.jpg"
  srcset="/house-400.avif 400w, /house-800.avif 800w, /house-1600.avif 1600w"
  sizes="(max-width: 600px) 100vw, (max-width: 1200px) 50vw, 800px"
  width="800"
  height="533"
  alt="Modern three-bedroom villa with garden"
  loading="eager"
  fetchpriority="high"
  decoding="async"
/>
```
2. **Art direction / format fallback** (different crops or MIME types) → `<picture>`:
```html
<picture>
  <source srcset="/hero-mobile.avif" media="(max-width: 600px)" type="image/avif" />
  <source srcset="/hero-desktop.avif" type="image/avif" />
  <img src="/hero-desktop.jpg" alt="City skyline at dusk" width="1440" height="600" />
</picture>
```
- **Always set `width` and `height` attributes** so browsers reserve the intrinsic aspect ratio before download, preventing **Cumulative Layout Shift (CLS)**.
- Use `loading="lazy"` on below-the-fold images; **never** lazy-load the above-the-fold LCP image!

### 2.4 `<a>` vs `<button>` vs `<div>`
| Element | Keyboard Support | Semantics | Use For |
| :--- | :--- | :--- | :--- |
| `<a href="...">` | `Enter` activates; Ctrl/Cmd-click opens new tab | Link | Navigating to a URL or hash fragment |
| `<button>` | `Enter` **and** `Space` activate | Button | Triggering an action (open modal, submit, toggle) |
| `<div onclick>` | None by default | Generic container | **Never** for interactive controls |

### 2.5 Accessible Tables & Forms
- Tables are for **tabular data only**, never layout. Use `<caption>`, `<thead>`, `<tbody>`, `<th scope="col">` / `<th scope="row">`.
- `placeholder` is **not** a substitute for `<label>` (disappears on typing, poor contrast, inconsistent AT support).
- Associate error messages programmatically with `aria-invalid="true"` + `aria-describedby="email-err"`.

### 2.6 Iframes & Storage Basics
- Always add `sandbox` (least-privilege tokens like `allow-scripts`, avoiding combining `allow-scripts allow-same-origin` for untrusted embeds!), `title="..."` (accessibility), and `loading="lazy"` to `<iframe>`.
- When using `target="_blank"`, modern browsers implicitly treat it as `rel="noopener"`, though adding `rel="noopener noreferrer"` protects against legacy reverse-tabnabbing and strips the `Referer` header.

---

## Section 3: Advanced & Production Patterns

### 3.1 Accessibility (A11y) & WAI-ARIA Deep Dive
**First Rule of ARIA:** *No ARIA is better than bad ARIA.* Prefer native HTML elements because they include keyboard handlers, focusability, and Accessibility Tree roles for free.

**Key ARIA Concepts:**
- **Roles:** Define *what* an element is (`dialog`, `tablist`, `tab`, `tabpanel`, `menu`, `alert`).
- **States & Properties:** `aria-expanded`, `aria-selected`, `aria-pressed`, `aria-checked`, `aria-controls`, `aria-haspopup`.
- **Accessible Name Computation (priority order):**
  1. `aria-labelledby` (references ID of visible text — preferred when text already exists).
  2. `aria-label` (string label — use for icon-only buttons like `aria-label="Close modal"`).
  3. Native label (`<label for>`, `alt` attribute, `<figcaption>`).
  4. Visible text content inside element.
  5. `title` attribute (last resort).
- **Live Regions (`aria-live`):** Announce dynamic updates (toasts, form errors, live chat) without moving focus:
  - `aria-live="polite"` (wait until screen reader finishes current sentence — default for status/toasts).
  - `aria-live="assertive"` / `role="alert"` (interrupt immediately — use sparingly for critical errors).
- **Focus Management & `tabindex`:**
  - `tabindex="0"`: Adds non-interactive element into natural tab order.
  - `tabindex="-1"`: Not tabbable by keyboard, *but* focusable programmatically via `.focus()` (great for modal headings/skip-link targets).
  - `tabindex=">0"`: **Anti-pattern** — breaks natural reading/tab order.
- **`inert` attribute:** Native HTML way to make background content completely non-interactive and hidden from the Accessibility Tree while a custom modal is open.

**WCAG 2.2 AA Quick Standards:**
- Contrast: **4.5:1** for normal text, **3:1** for large text (≥18pt/24px or 14pt bold) & UI component borders/icons.
- Minimum pointer target size: **24×24px** (WCAG 2.2 AA; 44×44px recommended on mobile).
- Keyboard focus indicator must remain clearly visible (`:focus-visible`, never `outline: none` without a replacement).

### 3.2 Native `<dialog>` & Popover API
Modern HTML replaces heavy JS modal/tooltip libraries:

```html
<!-- Native Modal Dialog (Top Layer, built-in Escape close, focus trap, ::backdrop) -->
<dialog id="confirm-dialog" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Delete listing?</h2>
  <form method="dialog">
    <button value="cancel">Cancel</button>
    <button value="confirm">Delete</button>
  </form>
</dialog>
<script>
  const dlg = document.getElementById("confirm-dialog");
  // dlg.showModal(); -> opens in Top Layer with backdrop & inert background
  // dlg.show();      -> non-modal
</script>

<!-- Native Popover API (zero-JS light-dismiss dropdown/tooltip in Top Layer) -->
<button popovertarget="menu-pop">Options</button>
<div id="menu-pop" popover>
  <button>Edit</button>
  <button>Share</button>
</div>
```

### 3.3 SEO & Structured Data (JSON-LD)
- Clean, single `<h1>` per page with logical heading hierarchy (`h1 → h2 → h3`, never skip levels for visual styling).
- `<link rel="canonical" href="https://example.com/listings/villa-1" />` prevents duplicate content penalties from query parameters (`?sort=price&utm_source=...`).
- Open Graph (`og:title`, `og:description`, `og:image`, `og:type`) & Twitter Cards control social link previews.
- **JSON-LD Schema.org** enables rich search snippets (ratings, prices, breadcrumbs, FAQs):
```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "RealEstateListing",
  "name": "Sunset Villa",
  "url": "https://example.com/listings/sunset-villa",
  "offers": { "@type": "Offer", "price": "450000", "priceCurrency": "USD" }
}
</script>
```
- `meta name="robots" content="noindex, nofollow"` excludes private/staging pages from search indexes.

### 3.4 Web Components & Shadow DOM
- **Custom Elements:** `customElements.define("my-card", MyCard)` with lifecycle callbacks (`connectedCallback`, `disconnectedCallback`, `attributeChangedCallback`).
- **Shadow DOM:** Encapsulates internal markup and CSS (`mode: "open"` vs `"closed"`). Styles inside Shadow DOM don't leak out, and global styles don't accidentally break it (except inherited CSS custom properties and `::part()`).
- **`<template>` & `<slot>`:** Inert markup cloned on demand and projection points for light DOM children.

### 3.5 HTML-Level Security
- **Content Security Policy (CSP):** Restricts allowed script/style/image/connect origins (`script-src 'self' 'nonce-xyz'`), drastically mitigating XSS impact.
- **Subresource Integrity (SRI):** `integrity="sha384-..." crossorigin="anonymous"` verifies third-party CDN scripts haven't been tampered with.
- **Autocomplete hygiene:** Use `autocomplete="off"` or `"new-password"` appropriately; `autocomplete="one-time-code"` improves OTP UX.
- **Safe user uploads & downloads:** `download` attribute only works for same-origin URLs (or blob URLs) for security.

---

## Section 4: Architecture Diagram

```mermaid
flowchart TD
    HTML["HTML Bytes Stream"] --> Tok["Tokenizer & HTML Parser"]
    Tok -->|"Normal <script>"| Block["Pause Parsing → Fetch & Exec JS"]
    Tok -->|"async <script>"| Async["Parallel Fetch → Pause on Exec"]
    Tok -->|"defer / module <script>"| Defer["Parallel Fetch → Exec After Parse"]
    Tok --> DOM["DOM Tree"]
    DOM --> A11y["Accessibility Tree (Roles, Names, States)"]
    DOM --> Render["Render Tree (DOM + CSSOM)"]
    A11y --> SR["Screen Readers / Assistive Tech"]
    Render --> Paint["Layout → Paint → Composite → Pixels"]
```

---

## Section 5: Top 22 Interview Questions & Deep Answers

### Basic
**Q1. What happens if you omit `<!DOCTYPE html>`?**  
The browser enters **quirks mode** to stay compatible with 1990s sites, breaking standard box-sizing, margin collapsing, font sizing, and layout consistency across browsers.

**Q2. What is the difference between `<strong>`/`<em>` and `<b>`/`<i>`?**  
`<strong>` and `<em>` carry **semantic emphasis** (screen readers adjust tone/stress; meaningful for SEO). `<b>` and `<i>` are purely stylistic (e.g., `<i>` for technical terms, foreign phrases, or icon wrappers).

**Q3. Why is the `<label>` element important beyond visual text?**  
It programmatically links the label to the input (via `for="id"` or wrapping). Screen readers announce it on focus, and clicking the label automatically focuses the input or toggles the checkbox/radio (increasing clickable target area).

**Q4. Difference between `async` and `defer` on `<script>` tags?**  
Both download in parallel with HTML parsing. `async` executes immediately once downloaded (pausing parsing, unordered). `defer` waits until HTML parsing finishes and executes in document order just before `DOMContentLoaded`.

**Q5. What is `DOMContentLoaded` vs `load` event?**  
`DOMContentLoaded` fires as soon as the HTML is parsed and the DOM tree is built (including `defer` scripts), *without* waiting for images/stylesheets/iframes. `load` fires only after all subresources (images, fonts, CSS, frames) finish loading.

### Intermediate
**Q6. Explain `srcset` + `sizes` vs `<picture>`.**  
Use `srcset` + `sizes` for **resolution switching** (let the browser pick the optimal byte size for viewport width + DPR). Use `<picture>` for **art direction** (serving differently cropped images at breakpoints) or format fallbacks (AVIF → WebP → JPEG).

**Q7. Why must you include `width` and `height` on `<img>` tags in responsive layouts?**  
Modern browsers compute the intrinsic `aspect-ratio` directly from those attributes and reserve exact layout space before the image downloads, preventing CLS. CSS (`width: 100%; height: auto;`) still scales the image cleanly.

**Q8. Why is `<div onClick={...}>` an anti-pattern?**  
It lacks keyboard focusability (`Tab`), doesn't trigger on `Enter`/`Space`, exposes no role to screen readers, misses disabled semantics, and breaks right-click/middle-click for links. Use `<button>` or `<a href>`.

**Q9. What is the difference between `aria-label` and `aria-labelledby`?**  
`aria-label` supplies a plain string directly (used when no visible text exists, e.g., an icon button). `aria-labelledby` references the `id` of one or more existing visible DOM elements—preferred because it stays synchronized, translates automatically, and avoids duplicating text.

**Q10. How do `hidden`, `display: none`, `visibility: hidden`, and `sr-only` differ for screen readers?**  
- `hidden` / `display: none`: removed visually AND from Accessibility Tree (not announced).
- `visibility: hidden`: occupies layout space, hidden visually AND from Accessibility Tree.
- `sr-only` (visually-hidden clip CSS): hidden visually, **still announced** by screen readers.
- `aria-hidden="true"`: visible on screen, **hidden** from Accessibility Tree (use for decorative icons/SVGs).

**Q11. How do `autocomplete`, `inputmode`, and `type` improve mobile form UX?**  
`type="email"`/`"tel"` validates and provides semantic meaning; `inputmode="numeric"` triggers the numeric keypad without turning a zip/OTP code into a number spinner; `autocomplete="one-time-code"` enables SMS autofill; `autocomplete="shipping postal-code"` enables one-tap autofill.

**Q12. What is the Accessibility Tree?**  
A parallel tree derived by the browser from the DOM + CSSOM, containing only semantically meaningful nodes with their `role`, accessible `name`, `state`, and `value`. Assistive technologies (VoiceOver, NVDA, JAWS) read this tree—not raw HTML pixels.

### Advanced
**Q13. Explain the difference between `preload`, `prefetch`, and `preconnect`.**  
- `preconnect`: performs DNS + TCP + TLS early for a critical cross-origin server.
- `preload`: high-priority fetch for an asset definitely needed on the **current** page (e.g., LCP image or critical font).
- `prefetch`: low-priority idle fetch for an asset likely needed on a **future** navigation.

**Q14. Why can `<link rel="preload" as="font">` download a font twice?**  
Fonts are always fetched in CORS mode. If the preload tag omits the `crossorigin` attribute (even for same-origin fonts!), the browser opens a non-CORS cache entry that doesn't match the CSS `@font-face` CORS fetch, resulting in a duplicate download. Always add `crossorigin`.

**Q15. Explain the HTML Top Layer used by `<dialog>.showModal()` and Popover API.**  
The Top Layer is a special browser-managed rendering layer *above* every normal stacking context regardless of `z-index` (even `z-index: 999999`) and unaffected by ancestor `overflow: hidden` or `transform`. It also provides native `::backdrop` styling, Escape dismissal, and inertness of background DOM.

**Q16. How do you make a custom modal fully accessible (if not using `<dialog>`)?**  
1. `role="dialog"` + `aria-modal="true"` + `aria-labelledby` pointing to heading.
2. Save triggering element and restore focus to it on close.
3. Move initial focus into the dialog and **trap focus** inside (Tab/Shift+Tab cycle) or set `inert` on the app root outside the modal.
4. Close on `Escape` key and lock body scroll safely.

**Q17. Explain why combining `sandbox="allow-scripts allow-same-origin"` on an untrusted `<iframe>` is dangerous.**  
If the iframe shares the parent origin, its script can access `window.parent.document` and remove its own `sandbox` attribute, completely defeating the security boundary! Never combine both tokens unless you fully trust the embedded content or host it on a separate origin domain.

**Q18. How does Shadow DOM encapsulation interact with CSS and Accessibility?**  
Author CSS selectors do not cross the shadow boundary in either direction, isolating component internals. Inherited properties (`color`, `font-family`) and CSS custom properties (`--brand-color`) *do* pierce through. Accessibility tools traverse the flattened composed tree seamlessly, though `aria-labelledby`/`for` ID references **cannot cross** shadow root boundaries!

### Real-World Scenario / Debugging
**Q19. Scenario: A page's LCP is 4.8s because the hero image loads late. What HTML changes fix it?**  
1. Remove `loading="lazy"` from the hero `<img>`.
2. Add `fetchpriority="high"` (and ensure it's in the initial HTML, not injected via client JS).
3. If the hero is a CSS `background-image`, switch to `<img>` or add `<link rel="preload" as="image" href="..." fetchpriority="high">`.
4. Add responsive `srcset`/`sizes` + AVIF/WebP formats to shrink payload size.

**Q20. Scenario: Screen reader users cannot tell when a toast notification ("Saved!") appears. How do you fix it?**  
Render an always-mounted empty container `<div role="status" aria-live="polite" aria-atomic="true"></div>` in the DOM, then inject the toast text into it dynamically. Creating a brand-new `aria-live` node at the exact moment text appears is unreliable across screen readers.

**Q21. Scenario: Search engines are indexing duplicate versions of product pages (`?color=red`, `?sort=asc`, `?utm_source=fb`). How do you fix it?**  
Add `<link rel="canonical" href="https://example.com/products/shoe" />` pointing to the authoritative URL, avoid crawlable infinite filter links (`rel="nofollow"` or client-side state where appropriate), and configure proper XML sitemaps and `robots.txt`.

**Q22. Scenario: A button inside a `<form>` unintentionally reloads the entire page when clicked (e.g., "Add Tag"). Why?**  
`<button>` without an explicit `type` attribute defaults to `type="submit"` inside a `<form>`. Change it to `<button type="button">`.

---

## Section 6: Common Pitfalls & Anti-Patterns

### 1. Invalid Nesting & Non-Semantic Clickable Divs
```html
<!-- Bad: div has no keyboard/role, invalid button-inside-a -->
<div class="card" onclick="openItem()">
  <a href="/x"><button>Buy</button></a>
</div>

<!-- Good: clean semantic markup -->
<article class="card">
  <h2><a href="/x">Modern Chair</a></h2>
  <button type="button">Add to Cart</button>
</article>
```

### 2. Placeholder Instead of Label
```html
<!-- Bad: placeholder disappears & inaccessible -->
<input type="text" placeholder="Email address" />

<!-- Good: persistent accessible label -->
<label for="email">Email address</label>
<input id="email" type="email" autocomplete="email" placeholder="you@example.com" />
```

### 3. Skipping Heading Levels for Visual Size
```html
<!-- Bad: styling-driven hierarchy breaks screen reader outline -->
<h1>Dashboard</h1>
<h4>Recent Activity</h4>

<!-- Good: logical outline styled via CSS classes -->
<h1>Dashboard</h1>
<h2 class="text-sm font-semibold">Recent Activity</h2>
```

### 4. Lazy-Loading the Hero / LCP Image
```html
<!-- Bad: browser waits until layout/scroll calc to start downloading hero -->
<img src="/hero.jpg" loading="lazy" alt="Banner" />

<!-- Good: high priority + explicit dimensions + responsive srcset -->
<img src="/hero.jpg" fetchpriority="high" width="1200" height="600" alt="Banner" />
```

### 5. Positive `tabindex` & Removing Focus Outlines
```css
/* Bad: destroys keyboard navigation */
*:focus { outline: none; }

/* Good: hide for mouse, keep clear ring for keyboard */
:focus-visible { outline: 2px solid #2563eb; outline-offset: 2px; }
```

---

## Section 7: 2-Minute Quick Revision Cheat Sheet

| Topic | One-Line Takeaway |
| :--- | :--- |
| **`<!DOCTYPE html>`** | Enables standards mode; prevents legacy quirks mode. |
| **Landmarks** | `<header>`, `<nav>`, single `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`. |
| **Script tags** | `defer` = parallel fetch, ordered exec post-parse. `async` = unordered, interrupts parser. |
| **Resource hints** | `preconnect` (TLS), `preload` (current page, add `crossorigin` for fonts!), `prefetch` (next page). |
| **Images** | `width`+`height` kill CLS; `srcset`/`sizes` for sizing; `<picture>` for art direction; never lazy-load LCP. |
| **Link vs Button** | Navigation → `<a href>`. Action → `<button type="button|submit">`. Never `<div onclick>`. |
| **ARIA Rule #1** | Prefer native HTML over ARIA. Always prefer `aria-labelledby` over `aria-label` when text exists. |
| **Live regions** | Keep `<div role="status" aria-live="polite">` mounted; inject dynamic messages into it. |
| **Top Layer** | `<dialog>.showModal()` and `popover` escape `z-index` and `overflow: hidden` natively. |
| **WCAG 2.2 AA** | 4.5:1 text contrast, 3:1 large/UI contrast, 24×24px min target, visible `:focus-visible`. |
| **SEO Essentials** | Single `<h1>`, logical outline, `<link rel="canonical">`, Open Graph, JSON-LD schema. |
| **Security** | CSP + SRI (`integrity`), avoid `sandbox="allow-scripts allow-same-origin"` on untrusted iframes. |


---

## Deep Dive Part A: Browser Engine & Spec Internals

### A.1 WHATWG HTML5 Parsing State Machine & Error Recovery

Unlike XML, HTML5 specifies an exact, deterministic **parsing algorithm** so every browser builds the exact same DOM tree even from malformed markup.

```text
Byte Stream (network)
  │  Encoding Sniffing (BOM → HTTP Content-Type → <meta charset> prescan → default UTF-8)
  ▼
Preprocessing (normalize \r\n and \r → \n, handle surrogates)
  │
  ▼
Tokenizer (80+ explicit states: Data, Tag open, Tag name, Before attr name,
           Attribute value (double-quoted/single/unquoted), Comment, Script data, RAWTEXT, RCDATA)
  │  Emits tokens: DOCTYPE, StartTag, EndTag, Comment, Character, EOF
  ▼
Tree Construction (23 insertion modes: initial, before html, in head, in body,
                   in table, in row, in cell, in select, in template, ...)
  │  Maintains: Stack of Open Elements + List of Active Formatting Elements
  ▼
DOM Tree  ──(executes parser-blocking <script> via document.write() feedback loop!)──┘
```

#### Two Famous Tree-Construction Recovery Algorithms

1. **Foster Parenting (inside `<table>`)**
   - When invalid content (e.g., plain text or `<div>hello</div>`) appears directly inside `<table>`, `<tbody>`, `<thead>`, `<tfoot>`, or `<tr>`, the parser **does not** append it inside the table.
   - Instead, it **foster-parents** the node immediately *before* the nearest `<table>` element on the stack of open elements.
   - Classic interview gotcha:
     ```html
     <!-- Input -->
     <table><div>Oops</div><tr><td>A</td></tr></table>
     <!-- Parsed DOM -->
     <div>Oops</div>
     <table><tbody><tr><td>A</td></tr></tbody></table>
     ```
   - Notice two mutations: `<div>Oops</div>` was moved *outside* before `<table>`, and `<tbody>` was implicitly synthesized! This is also why React hydration errors happen when you omit `<tbody>` in JSX or put stray whitespace/elements inside `<table>`.

2. **Adoption Agency Algorithm (misnested formatting elements)**
   - Triggered when formatting tags (`<b>`, `<i>`, `<em>`, `<strong>`, `<a>`, `<code>`, `<span>`...) overlap instead of nest cleanly:
     ```html
     <!-- Input -->
     <b>Hello <i>world</b>!</i>
     <!-- Parsed DOM after Adoption Agency Algorithm -->
     <b>Hello <i>world</i></b><i>!</i>
     ```
   - The browser maintains a **List of Active Formatting Elements** (with Noah's Ark limit: max 3 identical formatting elements per marker scope) and literally re-parents nodes and clones formatting elements so styling matches author intent.

3. **Tokenizer Content Models (critical for XSS & mXSS!)**
   | Element Class | Elements | Tokenizer Behavior |
   | :--- | :--- | :--- |
   | **Normal** | `<div>`, `<p>`, `<span>` | Parses tags, entities, and text normally. |
   | **Void** | `<br>`, `<img>`, `<input>`, `<meta>`, `<link>`, `<hr>`, `<area>`, `<base>`, `<col>`, `<embed>`, `<source>`, `<track>`, `<wbr>` | Cannot have children; closing tag is ignored (`<div/>` is NOT self-closing in HTML!). |
   | **RCDATA** | `<title>`, `<textarea>` | Decodes character references (`&lt;`), does NOT parse child elements. |
   | **RAWTEXT** | `<style>`, `<xmp>`, `<iframe>`, `<noembed>`, `<noframes>`, `<noscript>` (when scripting on) | Does NOT decode entities OR parse child elements until matching end tag. |
   | **Script data** | `<script>` | Special escaped states (`<!-- <script>`) so legacy JS comments don't prematurely close the tag. |
   | **Foreign** | Inside `<svg>`, `<math>` | Switches to XML-like rules (`<rect />` *is* self-closing here; case-sensitive tag/attr names). |

> **Spec Trap — `<script>` & `document.write()`:**
> Because `<script>` can call `document.write("<div>")`, the parser feeds written characters straight back into the tokenizer at the current insertion point. Classic parser-blocking scripts therefore *freeze* both tokenization and tree construction until downloaded and executed. Note that `document.write()` inside an `async` or `defer` script is ignored, and calling it after `DOMContentLoaded`/load implicitly calls `document.open()` and wipes the entire document.

> **Speculative Preload Scanner:**
> When the main parser blocks on a synchronous `<script>`, a lightweight **preload scanner** runs ahead on a separate thread/pass to discover `<img src>`, `<link rel="stylesheet">`, `<script src>`, and `<link rel="preload">` URLs and start fetching them immediately. This is why moving critical resources into JS-injected tags defeats the preload scanner and hurts LCP unless you add `<link rel="preload">`.

---

### A.2 DOM Tree vs CSSOM vs Render Tree vs Flat Tree vs Accessibility Tree

| Tree | Constructed From | Includes `display: none`? | Includes `::before`/`::after`? | Includes Shadow DOM? | Primary Consumer |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **DOM Tree** | HTML parser / JS mutations | Yes | No | Light DOM only (ShadowRoot is a separate attached subtree) | JS, MutationObserver |
| **Flat Tree** (Composed Tree) | Light DOM + Shadow DOM + slot distribution | Yes | No (pseudo-elements generated during layout box construction) | Yes (flattened across shadow boundaries) | CSS Inheritance, Style Resolution, Event Path (`composedPath()`), Layout |
| **CSSOM** | Stylesheets, `<style>`, inline `style` | Yes (rules stored regardless) | Yes (selectors) | Scoped per tree scope | Style matching |
| **Render / Box Tree** | Flat Tree + Computed Styles | **No** | Yes | Yes | Layout, Paint, Composite |
| **Accessibility Tree (AXTree)** | Flat Tree + Computed Styles + ARIA | **No** (unless referenced by `aria-labelledby`/`aria-describedby`!) | Generated text content (`content: "★"`) is included in Accessible Name unless `alt` syntax `content: "★" / ""` is used! | Yes (flattens slots; shadow boundary can break `id` refs!) | OS Accessibility APIs (UIA, NSAccessibility, ATK/AT-SPI) → Screen Readers |

#### Subtle AXTree Rules Senior Engineers Know
- **`display: none` vs `visibility: hidden` vs `aria-hidden="true"` vs `inert` vs `sr-only`:**
  - `display: none` / `hidden`: Removed from Render Tree AND AXTree; not focusable.
  - `visibility: hidden`: Still occupies layout space, removed from AXTree, not focusable (child with `visibility: visible` *re-enters* AXTree!).
  - `aria-hidden="true"`: Visually visible, **removed from AXTree**, BUT **still keyboard-focusable** if it has a button/link inside → severe WCAG violation (`aria-hidden-focus`).
  - `inert` (HTML attribute): Visually visible, **removed from AXTree**, **unfocusable**, ignores pointer events, and unselectable by Find-in-Page. Ideal for background content behind custom modals!
  - `sr-only` (visually hidden 1×1px clip): In AXTree, NOT visually visible; if focusable (e.g., skip link), must become visible on `:focus`.
- **Exception for `aria-labelledby` / `aria-describedby`:** Even if a target element has `display: none` or `hidden`, the browser *still* computes its text for the referencing element's accessible name/description.

---

### A.3 Shadow DOM Encapsulation, Slot Assignment & Cross-Boundary Pitfalls

```text
<my-card>                          ← Host element (lives in Light DOM)
  #shadow-root (mode: "open")      ← Encapsulated DOM subtree
    ├── <style> :host { ... } </style>
    ├── <header><slot name="title">Default Title</slot></header>
    └── <main><slot></slot></main>
  <h2 slot="title">Profile</h2>    ← Light DOM child, distributed into named slot
  <p>Bio text here.</p>            ← Light DOM child, distributed into default slot
</my-card>
```

- **`mode: "open"` vs `mode: "closed"`:**
  - `open`: `el.shadowRoot` returns the `ShadowRoot`. Standard for Web Components, testing, and tooling.
  - `closed`: `el.shadowRoot` returns `null` (only the class holding the reference can access it). **Not a security boundary** — `Element.prototype.attachShadow` can be monkey-patched before the component defines itself.
- **Declarative Shadow DOM (SSR-friendly):**
  ```html
  <my-card>
    <template shadowrootmode="open">
      <style>:host { display: block; border: 1px solid #ddd; }</style>
      <slot></slot>
    </template>
    <p>Hydration-free slotted content</p>
  </my-card>
  ```
  Parsed *directly* during HTML streaming into a shadow root—no JS needed for first paint!
- **Event Retargeting & `composed`:**
  - Events dispatched inside a shadow root have `event.target` **retargeted** to the shadow host once they cross out to the Light DOM.
  - Only events with `composed: true` cross the shadow boundary (e.g., `click`, `input`, `keydown`, `focus` do; `change`, `slotchange`, `select` do NOT unless manually re-dispatched with `composed: true`).
  - Use `event.composedPath()` to inspect the true full flat-tree propagation path.
- **Accessibility Cross-Boundary Bug:** `id` references (`for="x"`, `aria-labelledby="x"`, `aria-describedby="x"`, `aria-controls="x"`) **cannot cross shadow boundaries**! A `<label>` in Light DOM cannot label an `<input>` inside Shadow DOM using `for`/`id`. Workaround: forward attributes/props into the shadow root, use `ElementInternals` (`attachInternals()`) for form-associated custom elements, or use the newer `ariaLabelledByElements` / Reference Target proposal where supported.

---

### A.4 Custom Elements Lifecycle Callbacks & Upgrade Timing

```js
class UserBadge extends HTMLElement {
  // 1. Observed attributes trigger attributeChangedCallback
  static observedAttributes = ["role-name", "active"];
  // 2. Opt into native <form> participation (Form-Associated Custom Elements)
  static formAssociated = true;

  constructor() {
    super(); // MUST be first! Do NOT touch attributes/children or throw in constructor.
    this._internals = this.attachInternals();
    this.attachShadow({ mode: "open" });
  }

  connectedCallback() {
    // Runs every time element is inserted into a connected document (may fire multiple times!).
    // Safe place to add listeners, render shadow DOM, fetch data.
  }

  disconnectedCallback() {
    // Runs when removed from DOM. Clean up listeners, timers, AbortControllers, observers.
  }

  connectedMoveCallback() {
    // Modern atomic move lifecycle (moveBefore()): avoids teardown/re-init when reparenting.
  }

  attributeChangedCallback(name, oldValue, newValue) {
    // Fires synchronously on setAttribute/removeAttribute for observedAttributes only.
    if (oldValue === newValue) return;
    this.render();
  }

  adoptedCallback(oldDoc, newDoc) {
    // Fires when moved via document.adoptNode() (e.g., into an iframe).
  }

  // Form-Associated callbacks (when static formAssociated = true)
  formAssociatedCallback(form) {}
  formDisabledCallback(disabled) {}
  formResetCallback() {}
  formStateRestoreCallback(state, mode) {}
}

customElements.define("user-badge", UserBadge);
```

- **Element Upgrade Order:** If `<user-badge role-name="admin">` is already in the DOM *before* `customElements.define()` runs, the browser parses it as an `HTMLUnknownElement` (actually `HTMLElement` for valid dashed names, styled via `:not(:defined)` to avoid FOUC). When `define()` runs, the parser **upgrades** existing instances in tree order: `constructor()` → `attributeChangedCallback()` (for each observed attr present) → `connectedCallback()`.
- **Naming rule:** Custom element names **must** contain a hyphen (`-`), start with an ASCII lowercase letter, and cannot be reserved names like `font-face` or `annotation-xml`.

---

### A.5 `Content-Security-Policy` (CSP) Directives Deep Matrix

CSP is delivered via HTTP response header (preferred; supports `frame-ancestors`, `report-uri`, `sandbox`) or `<meta http-equiv="Content-Security-Policy">`.

| Directive | Governs | Recommended Production Value | Notes / Pitfalls |
| :--- | :--- | :--- | :--- |
| `default-src` | Fallback for most fetch directives | `'none'` | Strict deny-by-default baseline; explicitly allow what you need. |
| `script-src` | `<script>`, inline handlers, `eval()` | `'nonce-{rand}' 'strict-dynamic' https:` | Avoid `'unsafe-inline'` & `'unsafe-eval'`. Nonce **must** be cryptographically random per response! |
| `style-src` | `<link rel="stylesheet">`, `<style>`, `style=""` | `'self' 'nonce-{rand}'` | Use `style-src-elem` / `style-src-attr` for finer control. |
| `img-src` | `<img>`, CSS `url()`, favicon | `'self' data: https://cdn.example.com` | `data:` needed for small inline SVGs/base64; avoid broad `https:` if sensitive. |
| `connect-src` | `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon` | `'self' https://api.example.com wss://ws.example.com` | Doesn't stop `<form>` or `<img>` exfiltration! |
| `font-src` | `@font-face` | `'self' https://fonts.gstatic.com` | Separate from `style-src`. |
| `object-src` | `<object>`, `<embed>`, `<applet>` | `'none'` | Blocks legacy plugin gadgets. |
| `base-uri` | `<base href="...">` | `'self'` (or `'none'`) | Stops base-tag hijacking of relative `<script>` URLs! |
| `form-action` | `<form action="...">` | `'self'` | Prevents credential-phishing form target hijacking. |
| `frame-ancestors` | Who can embed this page in `<iframe>`/`<object>` | `'none'` (or `'self'`) | Modern replacement for `X-Frame-Options` (HTTP header ONLY, ignored in `<meta>`). |
| `require-trusted-types-for` | DOM XSS sinks (`innerHTML`, `eval`, `document.write`) | `'script'` | Forces Trusted Types policies before writing HTML strings to DOM sinks. |
| `upgrade-insecure-requests` | Rewrites `http://` subresources to `https://` | *(no value)* | Helps migrate legacy content without mixed-content breakage. |

- **`'strict-dynamic'` interaction:** When `'strict-dynamic'` is present alongside a nonce or hash, browsers *ignore* host allowlists (`https://cdn.example.com`) and `'unsafe-inline'` (they remain only as fallback for ancient browsers). Any script loaded *by* a trusted nonced script is automatically trusted—perfect for dynamic imports and tag managers.
- **Deployment strategy:** Always roll out with `Content-Security-Policy-Report-Only` first, monitor violation JSON payloads (`report-to`), fix false positives, then switch to enforcing mode.

---

### A.6 HTML Sanitization & Mutation XSS (mXSS)

Even if you pass user HTML through a naive regex or parser-based sanitizer, **mutation XSS (mXSS)** exploits subtle differences between how the sanitizer parses HTML and how the browser *re-parses* it when assigned to `innerHTML`!

#### Classic mXSS Attack Vector (Namespace Confusion: HTML ↔ SVG/MathML)
```html
<!-- Looks harmless to a naive parser because <img onerror> is inside <style> (RAWTEXT in HTML) -->
<svg><style><img src=x onerror=alert(1)></style></svg>
```
1. Inside `<svg>` (foreign content namespace), `<style>` is NOT always treated identically to HTML `<style>` by older parsers — entities or closing tags inside `<math><mtext><table><mglyph><style><!--</style><img title="--&gt;&lt;img src=1 onerror=alert(1)&gt;">` break out!
2. When serialized and re-inserted into `element.innerHTML`, the browser shifts namespaces (`foreign` → `HTML`), closes the `<style>`/`<noscript>` differently, and turns previously inert attribute text into an **executable `<img onerror>` element**.

#### Defense-in-Depth Rules
1. **Prefer text APIs:** Always use `textContent` / `createElement` + `setAttribute` when HTML formatting isn't needed.
2. **Use battle-tested sanitizers:** Use **DOMPurify** (actively patched against mXSS across browsers) with strict allowlists (`ALLOWED_TAGS`, `ALLOWED_ATTR`, `RETURN_DOM_FRAGMENT: true` to avoid serialize→reparse double-parsing!).
3. **Never write regex HTML sanitizers.** HTML is context-free/state-machine-based, not regular.
4. **Add Trusted Types (`require-trusted-types-for 'script'`)** so raw strings assigned to `innerHTML` throw a `TypeError` unless wrapped by your audited DOMPurify policy.
5. **Avoid dangerous attributes:** `srcdoc`, `formaction`, `xlink:href`, `href="javascript:..."`, `style` (CSS data exfiltration via attribute selectors), and *all* `on*` event handlers.

---

### A.7 Internationalization (i18n), Bidirectional Text (`bidi`) & Unicode Isolation

| Feature | Usage | Why It Matters |
| :--- | :--- | :--- |
| `<html lang="ar" dir="rtl">` | Document language & base direction | Drives screen reader voice/pronunciation, CSS logical properties (`margin-inline-start`), native scrollbar/table direction, and Unicode Bidirectional Algorithm (UBA) base order. |
| `lang="fr"` on inline phrase | `<p>We loved <span lang="fr">c'est la vie</span>.</p>` | Screen readers switch TTS pronunciation mid-sentence; browsers apply locale-specific hyphenation & quote glyphs (`<q>`). |
| `<bdi>` (Bidirectional Isolate) | `<p>User: <bdi>{{username}}</bdi> — 5 points</p>` | Prevents an RTL username like Arabic/Hebrew from pulling adjacent numbers/punctuation (`— 5`) into the wrong visual order! Always wrap untrusted user strings when rendering mixed-direction UI. |
| `<bdo dir="rtl">` (Override) | `<bdo dir="rtl">12345</bdo>` → displays `54321` | Forces strict directional override ignoring Unicode character bidi properties. Rarely needed; `<bdi>` is what you usually want. |
| `dir="auto"` | `<input type="text" dir="auto">` / `<p dir="auto">` | Browser infers `ltr` or `rtl` from the **first strong directional character** in the content (vital for user-generated comments & chat apps). |
| `translate="no"` | `<code translate="no">npm install</code>` | Tells Google Translate / browser auto-translation engines NOT to translate brand names, code identifiers, or currency codes. |

---

### A.8 Structured Data: JSON-LD vs Microdata vs RDFa

| Format | Location | Readability / Maintenance | Google Recommendation |
| :--- | :--- | :--- | :--- |
| **JSON-LD** | `<script type="application/ld+json">` | Clean, decoupled from DOM structure; safe to refactor CSS/HTML freely | **Strongly preferred** |
| **Microdata** | `itemscope`, `itemtype`, `itemprop` attrs on HTML elements | Couples SEO schema tightly to markup | Supported (legacy) |
| **RDFa** | `vocab`, `typeof`, `property` attrs (common in Open Graph / XHTML) | Verbose; mixes with semantic HTML | Supported |

```html
<!-- Production JSON-LD: never interpolate unescaped user strings (escape '<' as '\u003c' to prevent </script> breakout!) -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Deep Dive into HTML5 Parsing",
  "author": { "@type": "Person", "name": "Engineering Team" },
  "datePublished": "2026-01-15T09:00:00Z",
  "mainEntityOfPage": { "@type": "WebPage", "@id": "https://example.com/html5-parsing" }
}
</script>
```
> **Security Alert:** If you dynamically generate JSON-LD via SSR (`JSON.stringify(data)`), a user string containing `</script><script>alert(1)</script>` **breaks out of the script tag** because the HTML tokenizer scans for `</script>` inside script data! Always escape `<` → `\u003c` (and `>` → `\u003e`, `&` → `\u0026`) when embedding JSON inside `<script>`.

---

### A.9 Constraint Validation API & Native Form UX Edge Cases

Every `<input>`, `<select>`, `<textarea>`, and form-associated custom element exposes `el.validity` (`ValidityState`):

| Property | Triggered By |
| :--- | :--- |
| `valueMissing` | `required` with empty value |
| `typeMismatch` | `type="email"` or `type="url"` syntax failure |
| `patternMismatch` | `pattern="^[A-Z]{3}$"` (auto-wrapped in `^(?:...)$` by spec; uses `v` flag rules in modern browsers!) |
| `tooShort` / `tooLong` | `minlength` / `maxlength` (note: browser only validates after user edits!) |
| `rangeUnderflow` / `rangeOverflow` | `min` / `max` on numeric/date types |
| `stepMismatch` | `step` mismatch (e.g., `step="0.01"` with `1.234`) |
| `badInput` | Unparseable user input (e.g., `"abc"` inside `<input type="number">`, so `el.value === ""` yet invalid!) |
| `customError` | Non-empty string set via `el.setCustomValidity("Message")` |
| `valid` | `true` iff ALL flags above are `false` |

#### Critical Form Edge Cases
- **Silent Submit Trap:** Native constraint validation bubbles fail silently on `hidden` or collapsed `<details>` fields (`An invalid form control with name='...' is not focusable`). Use `novalidate` on `<form>` when implementing custom accessible error summaries, then call `form.checkValidity()` / inspect `el.validity` manually!
- **`setCustomValidity("")` reset trap:** Once you call `el.setCustomValidity("Error")`, the control stays invalid *forever* until you explicitly clear it with `el.setCustomValidity("")` on `input`!
- **`form.requestSubmit(btn)` vs `form.submit()`:**
  - `form.submit()` **bypasses** validation AND does **not** fire the `submit` event or include the submit button's `name`/`value`.
  - `form.requestSubmit(btn)` runs validation, fires `submit`, and behaves exactly like clicking the button.
- **`enctype` & `FormData`:**
  - Default: `application/x-www-form-urlencoded` (ignores `<input type="file">`).
  - File uploads: **must** set `enctype="multipart/form-data"` (or pass `new FormData(form)` to `fetch` *without* manually setting `Content-Type` header so the browser attaches the boundary!).
  - Unchecked checkboxes & `disabled` inputs are **omitted** from `FormData`; `readonly` inputs **are** included!


---

## Deep Dive Part B: Complete Production Code Blueprints

### B.1 Accessible WAI-ARIA Combobox (Autocomplete Search)

Follows the official **WAI-ARIA 1.2 APG Combobox Pattern** with `aria-activedescendant` so real DOM focus stays inside `<input>` while screen readers announce highlighted options.

```html
<div class="combobox-field">
  <label id="city-label" for="city-input">Search City</label>
  <input
    id="city-input"
    type="text"
    role="combobox"
    autocomplete="off"
    aria-autocomplete="list"
    aria-expanded="false"
    aria-controls="city-listbox"
    aria-activedescendant=""
    aria-describedby="city-hint"
  />
  <span id="city-hint" class="sr-only">Use Up and Down arrows to navigate results, Enter to select.</span>
  <ul id="city-listbox" role="listbox" aria-labelledby="city-label" hidden></ul>
  <!-- Persistent live region announces result counts -->
  <div id="city-status" role="status" aria-live="polite" class="sr-only"></div>
</div>

<script>
const CITIES = ["Bengaluru", "Berlin", "Boston", "Dubai", "Kuwait City", "London", "Mumbai", "Tokyo"];
const input = document.getElementById("city-input");
const listbox = document.getElementById("city-listbox");
const status = document.getElementById("city-status");
let activeIndex = -1;
let filtered = [];

function renderOptions(query) {
  filtered = CITIES.filter(c => c.toLowerCase().includes(query.trim().toLowerCase()));
  activeIndex = -1;
  listbox.innerHTML = "";
  if (!filtered.length) {
    listbox.hidden = true;
    input.setAttribute("aria-expanded", "false");
    input.setAttribute("aria-activedescendant", "");
    status.textContent = "No matching cities found.";
    return;
  }
  filtered.forEach((city, idx) => {
    const li = document.createElement("li");
    li.id = `city-opt-${idx}`;
    li.role = "option";
    li.setAttribute("aria-selected", "false");
    li.textContent = city;
    li.addEventListener("mousedown", (e) => {
      e.preventDefault(); // Prevent blur before click selection
      selectOption(idx);
    });
    listbox.appendChild(li);
  });
  listbox.hidden = false;
  input.setAttribute("aria-expanded", "true");
  status.textContent = `${filtered.length} ${filtered.length === 1 ? "result" : "results"} available.`;
}

function setActive(index) {
  const options = [...listbox.children];
  options.forEach((el, i) => el.setAttribute("aria-selected", String(i === index)));
  activeIndex = index;
  if (index >= 0 && options[index]) {
    input.setAttribute("aria-activedescendant", options[index].id);
    options[index].scrollIntoView({ block: "nearest" });
  } else {
    input.setAttribute("aria-activedescendant", "");
  }
}

function selectOption(index) {
  if (index < 0 || index >= filtered.length) return;
  input.value = filtered[index];
  closeList();
  status.textContent = `${filtered[index]} selected.`;
}

function closeList() {
  listbox.hidden = true;
  input.setAttribute("aria-expanded", "false");
  input.setAttribute("aria-activedescendant", "");
  activeIndex = -1;
}

input.addEventListener("input", () => renderOptions(input.value));
input.addEventListener("blur", () => closeList());
input.addEventListener("keydown", (e) => {
  if (e.key === "ArrowDown") {
    e.preventDefault();
    if (listbox.hidden) renderOptions(input.value);
    else setActive((activeIndex + 1) % filtered.length);
  } else if (e.key === "ArrowUp") {
    e.preventDefault();
    if (!listbox.hidden) setActive((activeIndex - 1 + filtered.length) % filtered.length);
  } else if (e.key === "Enter" && activeIndex >= 0) {
    e.preventDefault();
    selectOption(activeIndex);
  } else if (e.key === "Escape") {
    closeList();
  }
});
</script>
```

---

### B.2 Production Native `<dialog>` Modal with Focus Restoration & Scroll Lock

```html
<button id="open-modal-btn" type="button" aria-haspopup="dialog">Delete Project</button>

<dialog id="confirm-dialog" aria-labelledby="dialog-title" aria-describedby="dialog-desc" closedby="any">
  <form method="dialog">
    <h2 id="dialog-title">Confirm Project Deletion</h2>
    <p id="dialog-desc">This action permanently removes all environments and logs. It cannot be undone.</p>
    <div class="dialog-actions">
      <button type="submit" value="cancel" autofocus>Cancel</button>
      <button type="submit" value="confirm" class="btn-danger">Delete Permanently</button>
    </div>
  </form>
</dialog>

<script>
const openBtn = document.getElementById("open-modal-btn");
const dialog = document.getElementById("confirm-dialog");

openBtn.addEventListener("click", () => {
  dialog.showModal(); // Native Top Layer + ::backdrop + inert background + Escape handling!
});

// Fallback backdrop click close for browsers without `closedby="any"`
dialog.addEventListener("click", (e) => {
  if (e.target === dialog) dialog.close("cancel");
});

dialog.addEventListener("close", () => {
  // dialog.returnValue is "confirm", "cancel", or "" (if closed via Escape)
  if (dialog.returnValue === "confirm") {
    console.log("Proceeding with destructive delete");
  }
  openBtn.focus(); // Always guarantee focus returns to opener!
});
</script>
```
> **Why `autofocus` on "Cancel" for destructive modals?** Pressing `Enter` accidentally shouldn't destroy user data; default focus on the safe action is a core UX/a11y principle.

---

### B.3 Sortable, Responsive, Accessible Data Table

```html
<div class="table-region" role="region" aria-labelledby="orders-caption" tabindex="0">
  <table>
    <caption id="orders-caption">Recent Orders (scroll horizontally on small screens)</caption>
    <thead>
      <tr>
        <th scope="col" aria-sort="none">
          <button type="button" data-sort="orderId">Order ID <span aria-hidden="true">↕</span></button>
        </th>
        <th scope="col">Customer</th>
        <th scope="col" aria-sort="descending">
          <button type="button" data-sort="total">Total (USD) <span aria-hidden="true">↓</span></button>
        </th>
        <th scope="col">Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">#ORD-1042</th>
        <td>Aisha Patel</td>
        <td class="num"><data value="1240.50">$1,240.50</data></td>
        <td><span class="badge badge-paid">Paid</span></td>
      </tr>
      <tr>
        <th scope="row">#ORD-1041</th>
        <td><bdi>خالد العتيبي</bdi></td>
        <td class="num"><data value="489.00">$489.00</data></td>
        <td><span class="badge badge-pending">Pending</span></td>
      </tr>
    </tbody>
    <tfoot>
      <tr>
        <th scope="row" colspan="2">Total Visible</th>
        <td class="num"><data value="1729.50">$1,729.50</data></td>
        <td>2 orders</td>
      </tr>
    </tfoot>
  </table>
</div>
```
- `tabindex="0"` + `role="region"` on the horizontal scroll wrapper lets **keyboard-only users** scroll wide tables left/right with arrow keys.
- `aria-sort` belongs on the `<th>` (not the `<button>` inside it!), and only ONE column should be `ascending` or `descending` at a time.
- `<data value="...">` provides machine-readable numbers for sorting/scripts while rendering locale-formatted currency.
- `<bdi>` isolates RTL customer names cleanly inside an LTR table.

---

### B.4 Multi-Step Accessible Form with Progress Landmark & Error Summary

```html
<form id="checkout-form" novalidate aria-labelledby="checkout-heading">
  <h1 id="checkout-heading">Account Setup</h1>

  <!-- Error summary receives focus on invalid submit (GOV.UK / WCAG best practice) -->
  <div id="error-summary" role="alert" tabindex="-1" hidden>
    <h2>Please fix the following errors:</h2>
    <ul id="error-list"></ul>
  </div>

  <nav aria-label="Setup steps">
    <ol class="steps">
      <li aria-current="step">1. Profile</li>
      <li>2. Billing</li>
      <li>3. Confirm</li>
    </ol>
  </nav>

  <fieldset data-step="1">
    <legend>Step 1: Profile Details</legend>
    <div class="field">
      <label for="full-name">Full name <span aria-hidden="true">*</span></label>
      <input
        id="full-name"
        name="fullName"
        type="text"
        required
        autocomplete="name"
        aria-describedby="full-name-error"
      />
      <p id="full-name-error" class="error-msg" hidden></p>
    </div>
    <div class="field">
      <label for="work-email">Work email <span aria-hidden="true">*</span></label>
      <input
        id="work-email"
        name="email"
        type="email"
        required
        autocomplete="email"
        inputmode="email"
        aria-describedby="work-email-hint work-email-error"
      />
      <p id="work-email-hint" class="hint">We will send your verification link here.</p>
      <p id="work-email-error" class="error-msg" hidden></p>
    </div>
  </fieldset>

  <button type="submit">Continue to Billing</button>
</form>
```

---

## Deep Dive Part C: Debugging & Audit Playbooks

### Playbook 1: Screen Reader Announces Icon Button as "Button" with No Name
- **Symptom:** Lighthouse/axe flags `button-name`; VoiceOver/NVDA reads simply `"button"` without purpose.
- **DevTools Check:** Elements panel → **Accessibility** tab → **Computed Properties → Name**. Shows `""` (empty). Inspect icon SVG (`aria-hidden="true"` or missing `<title>`).
- **Root Cause:** `<button><svg>...</svg></button>` has no text node, `aria-label`, or `aria-labelledby`.
- **Exact Fix:** Add `aria-label="Close modal"` (or `<span class="sr-only">Close modal</span>`) on `<button>` AND `aria-hidden="true" focusable="false"` on the decorative `<svg>`.

### Playbook 2: Layout Shift (CLS > 0.1) on Hero Banner or Dynamic Ads
- **Symptom:** Page content visibly jumps down 200ms after paint; Core Web Vitals fails CLS.
- **DevTools Check:** Performance panel → enable **Web Vitals** / **Layout Shift Regions** → hover red shift bars to see *which element shifted* and its **Moved from / Moved to** coordinates.
- **Root Cause:** `<img>`/`<iframe>` missing intrinsic `width`+`height` (or CSS `aspect-ratio`), webfont swap resizing text (`font-display: swap` with unmatched metrics), or JS inserting a banner above existing content.
- **Exact Fix:** Set `width` and `height` on all images/iframes; reserve exact space (`min-height` or `aspect-ratio`) for ad/skeleton slots; match fallback font metrics (`size-adjust`, `ascent-override`); never inject content above the viewport fold without user interaction.

### Playbook 3: Mysterious Extra `<div>` Outside `<table>` / React Hydration Mismatch
- **Symptom:** Console error `Hydration failed because the initial UI does not match what was rendered on the server`; DOM shows elements *above* `<table>`.
- **DevTools Check:** Elements panel vs View Page Source (`Ctrl+U` / `Cmd+Option+U`). Raw HTML has `<table><tr>` or `<table><div>`, while Live DOM has `<div>` hoisted outside and an unexpected `<tbody>`.
- **Root Cause:** HTML5 **foster parenting** (invalid child inside `<table>`) or missing `<tbody>`, or nesting `<p>` inside `<p>` / `<button>` inside `<a>` (auto-closed by parser!).
- **Exact Fix:** Validate raw markup against WHATWG content model rules; always emit explicit `<tbody>` around table rows; never nest interactive elements (`<button>` inside `<a>`) or block elements inside `<p>`.

### Playbook 4: `autocomplete` Password / Autofill Ignored or Wrong Input Keyboard on Mobile
- **Symptom:** Password managers refuse to fill login form; iOS shows full QWERTY instead of numeric keypad for OTP.
- **DevTools Check:** Inspect `<form>` attributes, `name`, `id`, and `autocomplete` tokens in Elements panel. Check Console for DevTools Issues (`Invalid autocomplete attribute` or `No label associated with form field`).
- **Root Cause:** Missing `autocomplete="current-password"` / `"new-password"` / `"one-time-code"`, or using `type="number"` for OTP/credit cards (strips leading zeros & adds spinner arrows!).
- **Exact Fix:** Use `type="text" inputmode="numeric" pattern="[0-9]*" autocomplete="one-time-code"` for OTPs; use standard `autocomplete` tokens on every identity/payment/address field.

### Playbook 5: Slow LCP Due to Hidden Preload-Scanner Bottleneck
- **Symptom:** Hero image takes >3.5s to paint even though file size is only 90KB.
- **DevTools Check:** Performance panel → **Network** track → compare HTML document finish time vs hero image **Queueing/Start** time. Look for a large gap (waterfall delay). Check **LCP breakdown** (`TTFB`, `Resource Load Delay`, `Resource Load Duration`, `Element Render Delay`).
- **Root Cause:** Hero image was either marked `loading="lazy"`, rendered as CSS `background-image` inside a late-loading stylesheet, or injected by client-side JS bundle—all invisible to the speculative **preload scanner**.
- **Exact Fix:** Render hero as a real `<img>` in initial SSR HTML with `fetchpriority="high"`, remove `loading="lazy"`, and if a CSS background is unavoidable, add `<link rel="preload" as="image" href="/hero.avif" fetchpriority="high">` in `<head>`.


---

## Deep Dive Part D: 25 Senior/Staff HTML Interview Questions & Deep Answers

1. **Q: What happens if you write `<div />` in HTML5 vs SVG?**
   - **A:** In HTML5, `<div>` is *not* a void element; the `/` is silently ignored as a parse error, so `<div />` is parsed as an **opening** `<div>` tag that wraps everything after it! Inside foreign content (`<svg>`, `<math>`), XML-like self-closing *does* work (`<circle />`).

2. **Q: Why does `<p><div>Hello</div></p>` produce an empty `<p></p>` followed by `<div>Hello</div>`?**
   - **A:** HTML5 content model forbids block-level elements inside `<p>`. On seeing `<div>`, the tree builder implicitly closes the open `<p>`, inserts `<div>Hello</div>`, and treats the trailing `</p>` as a *second* empty `<p></p>`!

3. **Q: What is the exact difference between `<script async>`, `<script defer>`, and `<script type="module">`?**
   - **A:** `async` fetches in parallel and executes **as soon as downloaded** (interrupting HTML parser, unordered). `defer` fetches in parallel and executes **in document order after parsing completes, just before `DOMContentLoaded`**. `type="module"` is **deferred by default**, runs in strict mode, has its own scope, supports `import`/`export`, and fetches with CORS mode! Adding `async` to `type="module"` switches it to execute as soon as its dependency graph finishes.

4. **Q: Why must `<link rel="preload" as="font" href="..." crossorigin>` include `crossorigin` even for same-origin fonts?**
   - **A:** Per the Fetch/CSS Fonts spec, `@font-face` fetches fonts in **anonymous CORS mode**. If `<link rel="preload">` omits `crossorigin`, its cache key won't match the `@font-face` request—so the browser downloads the font **twice**!

5. **Q: How does `<iframe sandbox="allow-scripts allow-same-origin">` completely break sandboxing?**
   - **A:** If the embedded document is same-origin with the parent (or shares origin), JavaScript inside the iframe can reach `window.parent.document` and **remove its own `sandbox` attribute** and reload! Never combine both flags for untrusted content; serve untrusted iframes from a separate sandbox domain.

6. **Q: What is the difference between `rel="noopener"` and `rel="noreferrer"`?**
   - **A:** `noopener` prevents the opened page from accessing `window.opener` (stopping reverse tabnabbing). Modern browsers imply `noopener` on `target="_blank"` automatically. `noreferrer` implies `noopener` AND also strips the HTTP `Referer` header.

7. **Q: Explain `aria-label` vs `aria-labelledby` vs `aria-describedby` precedence.**
   - **A:** Accessible **Name** computation priority: `aria-labelledby` > `aria-label` > native label (`<label for>`, `alt`, inner text) > `title`. `aria-describedby` provides a supplemental **Description** (announced after a pause, not replacing the name).

8. **Q: Why should you avoid `role="presentation"` or `role="none"` on a focusable element?**
   - **A:** Per ARIA spec **conflict resolution**, browsers *ignore* `role="presentation"`/`none` if an element is focusable or has a global `aria-*` attribute, because removing semantics from something a user can tab to breaks assistive tech.

9. **Q: What is the difference between `<template>` and `<div hidden>`?**
   - **A:** Content inside `<template>` is **inert**: scripts don't run, images don't fetch, stylesheets don't apply, and it lives in a separate `DocumentFragment` (`template.content`) outside the main DOM tree. `<div hidden>` is in the live DOM—images still download and scripts still execute!

10. **Q: How does `<input type="file" accept=".pdf,image/*">` behave security-wise?**
    - **A:** `accept` is strictly a **UI hint** for the OS file picker; users can switch to "All Files" or upload arbitrary bytes via curl. Always validate file extension, MIME type, AND magic bytes server-side.

11. **Q: Why does a `<button>` inside a `<form>` unexpectedly submit the form when clicked?**
    - **A:** The default `type` of `<button>` inside a `<form>` (or linked via `form="id"`) is `submit`, NOT `button`. Always write `type="button"` for non-submitting controls!

12. **Q: What is the difference between `DOMContentLoaded` and `load`?**
    - **A:** `DOMContentLoaded` fires when HTML is parsed and all `defer`/`module` scripts have executed (does *not* wait for images, stylesheets unless blocking scripts, or iframes). `load` fires after *all* subresources (images, CSS, fonts, iframes) finish loading.

13. **Q: How does `fetchpriority="high"` differ from `<link rel="preload">`?**
    - **A:** `preload` *discovers* a hidden resource early so fetching starts sooner. `fetchpriority` adjusts the **network scheduling priority** (relative to other queued requests like scripts/other images). They complement each other on hero/LCP assets.

14. **Q: What is `decoding="async"` on `<img>`?**
    - **A:** Hints that the browser can decode the image bitmap off the main thread so scrolling/rendering isn't blocked. Safe for below-the-fold images; for the LCP hero image, `decoding="sync"` (or omitting) prevents a blank frame flash.

15. **Q: What happens with `<a href="#">` vs `<a href="">` vs `<a href="javascript:void(0)">`?**
    - **A:** `href="#"` scrolls to top and pushes `#` to URL history. `href=""` reloads the current page! `javascript:void(0)` is blocked by strict CSP and fails gracefully if JS is off. For actions (opening menus/modals), use `<button type="button">` instead.

16. **Q: Explain `srcset` `w` descriptors vs `x` descriptors and why `sizes` is required with `w`.**
    - **A:** `x` (`1x`, `2x`) targets fixed-size images (icons/avatars) by DPR only. `w` (`400w`, `800w`, `1600w`) declares natural pixel widths so the browser computes `selected_width = viewport_rendered_size_from_sizes × DPR`. Without `sizes`, the browser assumes `100vw` during preload scanning and often downloads an oversized image!

17. **Q: Why does a `<svg>` icon sometimes lose crispness or clip when resized via CSS?**
    - **A:** Missing `viewBox="0 0 24 24"`. Without `viewBox`, CSS `width`/`height` only resize the viewport box, not the internal coordinate space, causing clipping.

18. **Q: What is **Roving Tabindex** and when do you use it?**
    - **A:** Inside composite widgets (toolbars, tablists, radio groups, grids), only **one** item has `tabindex="0"` and all siblings have `tabindex="-1"`. Arrow keys move focus & swap `tabindex="0"`. This prevents forcing keyboard users to `Tab` through 50 toolbar buttons to pass the widget!

19. **Q: What is the difference between `aria-live="polite"`, `aria-live="assertive"`, and `role="alert"`?**
    - **A:** `polite` waits until the screen reader finishes its current sentence (toasts, search counts). `assertive` interrupts immediately (rare; urgent warnings). `role="alert"` implicitly sets `aria-live="assertive" aria-atomic="true"`. Always keep the live region mounted *before* updating its text.

20. **Q: How does `<base href="https://cdn.example.com/">` create security & routing bugs?**
    - **A:** It rewrites the resolution base for *every* relative URL (`<a href>`, `<img src>`, `<script src>`, `<form action>`, even SVG `#clip-id` fragment refs!). Injected `<base>` tags enable script hijacking—lock it down with CSP `base-uri 'self'`.

21. **Q: What does `hidden="until-found"` do?**
    - **A:** Hides an element visually like `hidden`, **except** browser **Find-in-Page (`Ctrl+F`)** and URL text fragments can still match inside it! When matched, the browser fires a `beforematch` event and auto-reveals the element (ideal for accordions!).

22. **Q: Why are duplicate `id` values in the DOM more dangerous than just invalid HTML?**
    - **A:** `document.getElementById()` returns only the first match, `<label for="x">` attaches unpredictably, `aria-labelledby`/`aria-describedby` may bind to the wrong element, and fragment links break.

23. **Q: Explain `popover="auto"` vs `popover="manual"` vs `<dialog>.showModal()`.**
    - **A:** `popover="auto"` lives in the Top Layer, **light-dismisses** on outside click or `Escape`, does NOT trap focus, and auto-closes sibling auto popovers. `popover="manual"` stays open until explicitly closed (toasts/persistent banners). `<dialog>.showModal()` is **modal**: renders `::backdrop`, makes background `inert`, and traps focus.

24. **Q: What is the **HTML5 Named Access on `window`** quirk?**
    - **A:** Any element with `id="foo"` (or `name="foo"` on some tags) creates an implicit global `window.foo` reference! This is a notorious source of bugs and **DOM Clobbering** security attacks (e.g., an attacker injects `<a id="config" href="https://evil.com">` to hijack `window.config`).

25. **Q: What is `<input form="my-form">` and when is it useful?**
    - **A:** Associates an input or submit button with a `<form id="my-form">` even when located **outside** the `<form>` DOM subtree (e.g., a sticky header "Save" button outside the main scrollable form panel, or table row controls since `<form>` cannot wrap a single `<tr>`).

---

## Deep Dive Part E: Hands-On Coding Challenges (with Complete Solutions)

### Challenge 1: Accessible Disclosure / Accordion Group with `hidden="until-found"`

**Requirement:** Build an FAQ accordion where (a) each trigger is a proper button inside a heading with `aria-expanded` and `aria-controls`, (b) panels stay searchable via browser Find-in-Page (`Ctrl+F`), and (c) zero ARIA anti-patterns exist.

```html
<section aria-labelledby="faq-heading">
  <h2 id="faq-heading">Frequently Asked Questions</h2>

  <div class="accordion-item">
    <h3>
      <button type="button" class="acc-trigger" aria-expanded="false" aria-controls="faq-panel-1">
        How does billing work?
      </button>
    </h3>
    <div id="faq-panel-1" class="acc-panel" hidden="until-found">
      <p>Plans are billed monthly with prorated upgrades at any time.</p>
    </div>
  </div>

  <div class="accordion-item">
    <h3>
      <button type="button" class="acc-trigger" aria-expanded="false" aria-controls="faq-panel-2">
        Can I cancel anytime?
      </button>
    </h3>
    <div id="faq-panel-2" class="acc-panel" hidden="until-found">
      <p>Yes. Cancellation stops future renewals while preserving access through your current cycle.</p>
    </div>
  </div>
</section>

<script>
document.querySelectorAll(".acc-trigger").forEach((btn) => {
  const panel = document.getElementById(btn.getAttribute("aria-controls"));

  const setOpen = (isOpen) => {
    btn.setAttribute("aria-expanded", String(isOpen));
    if (isOpen) panel.removeAttribute("hidden");
    else panel.setAttribute("hidden", "until-found");
  };

  btn.addEventListener("click", () => {
    setOpen(btn.getAttribute("aria-expanded") !== "true");
  });

  // Sync aria-expanded when browser Find-in-Page auto-reveals a panel!
  panel.addEventListener("beforematch", () => setOpen(true));
});
</script>
```

---

### Challenge 2: Roving-Tabindex Accessible Toolbar Component

**Requirement:** Build a keyboard-navigable formatting toolbar where `Tab` enters/exits the toolbar in **one** tab stop, `ArrowLeft`/`ArrowRight`/`Home`/`End` move focus cleanly, and toggle buttons expose `aria-pressed`.

```html
<div id="editor-toolbar" role="toolbar" aria-label="Text formatting">
  <button type="button" aria-pressed="false" tabindex="0">Bold</button>
  <button type="button" aria-pressed="false" tabindex="-1">Italic</button>
  <button type="button" aria-pressed="false" tabindex="-1">Underline</button>
  <button type="button" aria-pressed="false" tabindex="-1">Code</button>
</div>

<script>
const toolbar = document.getElementById("editor-toolbar");
const buttons = [...toolbar.querySelectorAll("button")];

function moveFocus(nextIndex) {
  buttons.forEach((btn, i) => btn.setAttribute("tabindex", i === nextIndex ? "0" : "-1"));
  buttons[nextIndex].focus();
}

toolbar.addEventListener("click", (e) => {
  const btn = e.target.closest("button");
  if (!btn) return;
  const pressed = btn.getAttribute("aria-pressed") === "true";
  btn.setAttribute("aria-pressed", String(!pressed));
  moveFocus(buttons.indexOf(btn));
});

toolbar.addEventListener("keydown", (e) => {
  const current = buttons.indexOf(document.activeElement);
  if (current === -1) return;

  if (e.key === "ArrowRight") {
    e.preventDefault();
    moveFocus((current + 1) % buttons.length);
  } else if (e.key === "ArrowLeft") {
    e.preventDefault();
    moveFocus((current - 1 + buttons.length) % buttons.length);
  } else if (e.key === "Home") {
    e.preventDefault();
    moveFocus(0);
  } else if (e.key === "End") {
    e.preventDefault();
    moveFocus(buttons.length - 1);
  }
});
</script>
```


---

## Deep Dive Part F: Spec Quick-Reference Matrices & Edge-Case Compendium

### F.1 Complete `<input>` Type Matrix (Mobile Keyboards, Validation & Quirks)

| `type` | Mobile Virtual Keyboard | Built-in Validation | Common Production Gotcha |
| :--- | :--- | :--- | :--- |
| `text` | Standard | `required`, `minlength`, `pattern` | Use with `inputmode="numeric"` for OTPs/PINs instead of `type="number"`. |
| `email` | Email (`@`, `.`) | RFC-like email syntax | Accepts `user@localhost` (no TLD required by spec!); validate server-side too. |
| `url` | URL (`/`, `.com`) | Requires scheme (`https://`) | Users typing `example.com` fail silently unless you prepend `https://` or hint clearly. |
| `tel` | Dialpad (`0-9`, `*`, `#`) | None (phone formats vary globally) | Pair with `autocomplete="tel"` and `pattern` if region-specific. |
| `number` | Numeric + symbols | `min`, `max`, `step`, `badInput` | Strips leading zeros (`007` → `7`), allows `e`, `+`, `-`, scrolls value on wheel! |
| `password` | Standard (masked) | `minlength`, `pattern` | Always set `autocomplete="current-password"` or `"new-password"` + show/hide toggle. |
| `search` | Search ("Search" key) | None | Native clear (`×`) button in WebKit; style carefully or hide consistently. |
| `date` / `datetime-local` | OS native date picker | `min`, `max`, `step` | Value is always ISO (`YYYY-MM-DD`) regardless of display locale! |
| `range` | Slider | `min`, `max`, `step` | Always expose current value visually and via `aria-valuetext` if units matter. |
| `file` | OS file picker | `accept` (hint only!) | `multiple` returns a `FileList`; clear via `input.value = ""` to re-upload same file. |
| `hidden` | None | Ignored by validation | Never trust hidden price/role fields server-side—users can edit DOM trivially. |
| `checkbox` / `radio` | N/A | `required` | Radio group shares `name`; always wrap groups in `<fieldset><legend>`. |

### F.2 Complete Landmark & Implicit ARIA Role Cheat Sheet

| HTML Element | Implicit ARIA Role | When It Does NOT Have That Role |
| :--- | :--- | :--- |
| `<header>` | `banner` | Inside `<article>`, `<aside>`, `<main>`, `<nav>`, or `<section>`. |
| `<footer>` | `contentinfo` | Inside `<article>`, `<aside>`, `<main>`, `<nav>`, or `<section>`. |
| `<main>` | `main` | Only **one** visible `<main>` per document! |
| `<nav>` | `navigation` | Label multiple navs with `aria-label="Primary"` / `"Breadcrumb"`. |
| `<aside>` | `complementary` | Should remain meaningful standalone. |
| `<section>` | `region` | **Only** has `region` role when given an accessible name (`aria-label`/`aria-labelledby`)! |
| `<article>` | `article` | Self-contained distributable content (blog post, comment, product card). |
| `<form>` | `form` | **Only** exposed as landmark when given an accessible name! |
| `<search>` | `search` | Modern HTML5 wrapper for search/filter forms (replaces `<div role="search">`). |
| `<dialog>` | `dialog` | Modal (`showModal()`) implicitly sets `aria-modal="true"`. |
| `<a>` (with `href`) | `link` | Without `href`, role is `generic` (not focusable, not a link!). |
| `<button>` | `button` | Always prefer over `<div role="button">` (native Enter/Space + focus + disabled). |
| `<img>` (with `alt="x"`) | `img` | With `alt=""`, role becomes `presentation` (decorative; ignored by screen readers). |
| `<table>` | `table` | Never use for page layout (`role="presentation"` if stuck with legacy email tables). |
| `<h1>`–`<h6>` | `heading` (`aria-level`) | Always maintain sequential outline (`h1 → h2 → h3`). |
| `<ul>` / `<ol>` | `list` | In Safari/VoiceOver, `list-style: none` removes list semantics unless `role="list"` is added! |

### F.3 Complete HTML5 Global Security & Referrer Policy Headers

| Attribute / Header | Purpose | Recommended Default |
| :--- | :--- | :--- |
| `Referrer-Policy` | Controls `Referer` header sent on cross-origin navigation/fetches | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Disables powerful browser APIs (camera, mic, geolocation, USB) | `camera=(), microphone=(), geolocation=()` |
| `Cross-Origin-Opener-Policy` (COOP) | Isolates browsing context group (mitigates Spectre; unlocks `SharedArrayBuffer`) | `same-origin` |
| `Cross-Origin-Embedder-Policy` (COEP) | Ensures all subresources opt into cross-origin loading | `require-corp` (when cross-origin isolation needed) |
| `X-Content-Type-Options` | Stops MIME-type sniffing (`text/plain` executed as JS) | `nosniff` |
| `Strict-Transport-Security` (HSTS) | Forces HTTPS for future visits | `max-age=63072000; includeSubDomains; preload` |
| `integrity="sha384-..."` (SRI) | Verifies CDN script/stylesheet bytes haven't been tampered with | Always pair with `crossorigin="anonymous"` |

### F.4 Pre-Interview HTML & A11y Final Verification Checklist

- [ ] `<!DOCTYPE html>` at byte 0; `<html lang="en" dir="ltr">` set accurately.
- [ ] `<meta charset="UTF-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1">` inside first 1024 bytes of `<head>`.
- [ ] Single `<main>`, unique `<h1>`, logical heading outline, descriptive `<title>`.
- [ ] Skip-to-content link (`<a href="#main-content" class="skip-link">Skip to main content</a>`) as first focusable element.
- [ ] Every `<img>` has `width`, `height`, and accurate `alt` (empty `alt=""` for purely decorative).
- [ ] Hero/LCP image uses `fetchpriority="high"` and NEVER `loading="lazy"`.
- [ ] All interactive controls are native `<a href>` or `<button type="button|submit">`.
- [ ] Every form control has an explicit `<label for="...">`, `autocomplete` token, and error association (`aria-describedby` + `aria-invalid`).
- [ ] Keyboard-only pass: full Tab order matches visual order, zero focus traps outside open `<dialog>`, Escape closes overlays, focus returns to trigger.
- [ ] CSP header audited with `Report-Only` → enforced with nonces + `'strict-dynamic'` + `object-src 'none'` + `base-uri 'self'`.
- [ ] Zero raw user HTML passed to `innerHTML` without DOMPurify (+ Trusted Types where possible).
- [ ] Mixed-direction user strings wrapped in `<bdi>` or `dir="auto"`.

### F.5 Common HTML5 Spec Myths Debunked

| Myth | Reality (per WHATWG HTML Spec) |
| :--- | :--- |
| **"`<b>` and `<i>` are deprecated."** | False! HTML5 redefined them semantically: `<b>` = stylistically offset keywords without extra importance; `<i>` = idiomatic/technical terms or foreign phrases. Use `<strong>`/`<em>` for actual importance/stress. |
| **"HTML5 `<section>` resets heading levels (`<h1>` inside each section)."** | **False!** The mythical "HTML5 Document Outline Algorithm" was **never implemented by any browser or screen reader** and was officially removed from the spec. Always use sequential `h1 → h2 → h3`. |
| **"`role="button"` makes a `<div>` behave like a `<button>`."** | False! ARIA only changes the *Accessibility Tree* announcement. You must manually wire `tabindex="0"`, `Enter` + `Space` keydown handlers, disabled state, and focus ring. |
| **"`async` scripts execute faster than `defer` scripts."** | Not necessarily — `async` runs *earlier* if small, which can **hurt** TBT/INP by blocking the parser mid-document. Use `defer` (or `type="module"`) for almost all app code. |
| **"`<meta name="keywords">` helps Google SEO."** | False — Google has ignored `meta keywords` since 2009. Focus on semantic headings, `<title>`, `<meta name="description">`, structured JSON-LD, and Core Web Vitals. |
| **"`title` attribute is a good accessible tooltip."** | False — `title` is inaccessible to keyboard-only users, touch/mobile users, and inconsistently announced by screen readers. Use visible labels or proper popover tooltips. |
| **"Putting `novalidate` on `<form>` disables JS validation APIs."** | False — `novalidate` only suppresses the browser's *native UI popup bubbles*. `el.validity`, `el.checkValidity()`, and `form.checkValidity()` still work identically! |
| **"`<br>` should be used for vertical spacing between paragraphs."** | False — screen readers often announce repeated `<br>` breaks awkwardly. Use `<p>` + CSS `margin-block` / `gap`. |
| **"Hidden `aria-label` overrides visible button text nicely for extra keywords."** | Anti-pattern! Violates **WCAG 2.5.3 (Label in Name)** — voice-control users (Dragon/Voice Control) who say the visible text can't activate the button if `aria-label` doesn't contain that exact visible phrase! |
