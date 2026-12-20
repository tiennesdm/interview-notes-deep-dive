# HTML5 Mastery Course Book: From Zero to Modern Production Markup

> A step-by-step, textbook-style learning guide designed to take you from writing your very first tag to building accessible, SEO-ready, high-performance HTML using modern 2025–2026 web standards.

---

## Course Overview

HTML (**HyperText Markup Language**) is the structural foundation of every website, web app, email template, and documentation portal on the internet. This course book is **not** a dry reference manual or a list of Q&A flashcards. Every lesson builds on the previous one with plain-English explanations, real-world analogies, visual diagrams, runnable code examples, expected outputs, mini-projects, and hands-on exercises with full solutions.

### Prerequisites
- Zero prior coding experience required.
- A computer running macOS, Windows, or Linux.
- A modern web browser (Chrome, Edge, Firefox, or Safari).
- A free code editor (Visual Studio Code recommended).

### Estimated Study Timeline

| Phase | Focus Area | Suggested Pace |
| :--- | :--- | :--- |
| **Days 1–2** | Module 1: Absolute Beginner & First Page | 1.5–2 hours/day |
| **Days 3–5** | Module 2: Core Foundations (Text, Links, Media, Tables) | 1.5–2 hours/day |
| **Days 6–9** | Module 3: Intermediate Builder (Semantics, Forms, a11y, DevTools) | 2 hours/day |
| **Days 10–13** | Module 4: Advanced Mastery (Dialog, Popover, Shadow DOM, SEO, CSP) | 2 hours/day |
| **Days 14–16** | Module 5: 3 Progressive Mini-Projects | 2–3 hours/day |
| **Days 17–18** | Module 6–7: 10 Practice Exercises & Mastery Checklist | 1.5–2 hours/day |

### Learning Objectives
By the end of this course book, you will be able to:
1. Read and write clean, valid, semantic HTML5 documents from scratch.
2. Structure articles, navigation, data tables, and responsive images properly.
3. Build accessible, keyboard-friendly forms with built-in browser validation.
4. Use browser DevTools and validators to diagnose DOM, accessibility, and SEO issues.
5. Leverage modern native APIs like `<dialog>`, the Popover API, exclusive `<details>`, `<template>`, and Shadow DOM.
6. Apply metadata, structured data (JSON-LD), resource hints, and security policies (CSP/SRI) in production pages.

---

## Full Table of Contents

- [Module 1: Absolute Beginner (Zero to First Working Code)](#module-1-absolute-beginner-zero-to-first-working-code)
  - [1.1 Setting Up Your Workspace](#11-setting-up-your-workspace)
  - [1.2 The Core Mental Model & House Blueprint Analogy](#12-the-core-mental-model--house-blueprint-analogy)
  - [1.3 Anatomy of an HTML Element & Document Tree](#13-anatomy-of-an-html-element--document-tree)
  - [1.4 Step-by-Step Syntax Rules](#14-step-by-step-syntax-rules)
  - [1.5 Your First Complete HTML5 Page (Line-by-Line Walkthrough)](#15-your-first-complete-html5-page-line-by-line-walkthrough)
- [Module 2: Core Foundations](#module-2-core-foundations)
  - [2.1 Headings & Text Formatting](#21-headings--text-formatting)
  - [2.2 Lists: Unordered, Ordered & Description Lists](#22-lists-unordered-ordered--description-lists)
  - [2.3 Links & Navigation Patterns](#23-links--navigation-patterns)
  - [2.4 Images, Figures & Multimedia](#24-images-figures--multimedia)
  - [2.5 Data Tables Built the Right Way](#25-data-tables-built-the-right-way)
  - [2.6 Block vs Inline Elements & HTML Entities](#26-block-vs-inline-elements--html-entities)
- [Module 3: Intermediate Builder Level](#module-3-intermediate-builder-level)
  - [3.1 Semantic HTML5 Landmarks](#31-semantic-html5-landmarks)
  - [3.2 Forms & Client-Side Validation Deep Dive](#32-forms--client-side-validation-deep-dive)
  - [3.3 Accessibility (a11y) Essentials & Practical ARIA](#33-accessibility-a11y-essentials--practical-aria)
  - [3.4 Embedded Content, Iframes & Inline SVG](#34-embedded-content-iframes--inline-svg)
  - [3.5 Debugging HTML with Browser DevTools](#35-debugging-html-with-browser-devtools)
- [Module 4: Advanced Mastery (Modern 2025–2026 HTML)](#module-4-advanced-mastery-modern-20252026-html)
  - [4.1 Native `<dialog>` Modals & Non-Modal Dialogs](#41-native-dialog-modals--non-modal-dialogs)
  - [4.2 The Popover API & Top Layer](#42-the-popover-api--top-layer)
  - [4.3 Native Accordions with `<details>` & `<summary>`](#43-native-accordions-with-details--summary)
  - [4.4 `<template>`, `<slot>` & Shadow DOM Foundations](#44-template-slot--shadow-dom-foundations)
  - [4.5 Modern SEO, Open Graph & JSON-LD Structured Data](#45-modern-seo-open-graph--json-ld-structured-data)
  - [4.6 Performance Hints, Script Loading & Security (CSP / SRI)](#46-performance-hints-script-loading--security-csp--sri)
- [Module 5: 3 Progressive Mini-Projects](#module-5-3-progressive-mini-projects)
  - [Project 1 (Beginner): Personal Bio & Reading List](#project-1-beginner-personal-bio--reading-list)
  - [Project 2 (Intermediate): Accessible Conference Registration Page](#project-2-intermediate-accessible-conference-registration-page)
  - [Project 3 (Advanced): Product Quick-View Hub](#project-3-advanced-product-quick-view-hub)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner (Zero to First Working Code)

### 1.1 Setting Up Your Workspace

You do not need a server, compiler, or paid software to learn HTML. Follow these three steps:

1. **Create a practice folder** on your computer named `html-practice`.
2. **Open it in VS Code** (install the free **Live Server** extension by Ritwick Dey so pages auto-refresh whenever you save).
3. **Create a file** named `index.html`. By universal web convention, `index.html` is the default home page a server loads when someone visits a folder or domain.

> **Tip:** To test any snippet in this book, paste it into `index.html`, save (`Cmd+S` / `Ctrl+S`), and right-click → **Open with Live Server** (or simply double-click the file to open it in your browser).

---

### 1.2 The Core Mental Model & House Blueprint Analogy

Think of building a webpage like building a house:

```text
+----------------------------------------------------------+
|  HTML        = The structure & rooms (walls, doors, roof)|
|  CSS         = The interior design (paint, layout, fonts)|
|  JavaScript  = The electricity & plumbing (interactivity)|
+----------------------------------------------------------+
```

HTML is **not** a programming language with `if` statements or loops. It is a **markup language**: you wrap plain content in descriptive labels called **tags** so browsers, search engines, and screen readers understand *what* each piece of content *is* (a heading, a paragraph, a button, a navigation menu, a table).

---

### 1.3 Anatomy of an HTML Element & Document Tree

Most HTML elements consist of an opening tag, content, and a closing tag. Opening tags can also carry **attributes** (extra configuration in `name="value"` pairs).

```text
           Attribute
        ┌──────┴──────┐
  <a href="https://example.com" target="_blank">Visit Example</a>
  └┬┘                                           └──────┬──────┘└─┬┘
Opening                                             Content    Closing
  Tag                                                            Tag
  └────────────────────────── Full HTML Element ──────────────────┘
```

When you nest elements inside one another, the browser parses them into a family tree called the **DOM (Document Object Model)**:

```text
document
 └── <html>
      ├── <head>              <-- Metadata (invisible page info)
      │    ├── <meta>
      │    └── <title>
      └── <body>              <-- Visible content on screen
           ├── <header>
           │    └── <h1>
           └── <main>
                └── <p>
```

---

### 1.4 Step-by-Step Syntax Rules

1. **Always close paired tags** in the reverse order you opened them (Last In, First Out):
   - Correct: `<p>Hello <strong>world</strong></p>`
   - Wrong: `<p>Hello <strong>world</p></strong>`
2. **Void elements** hold no inner content and do not have a closing tag: `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`, `<link>`.
3. **Quote attribute values** using double quotes: `<img src="cat.jpg" alt="Sleeping tabby cat">`.
4. **Whitespace collapses** inside normal HTML text: five spaces or three blank lines in your code render as a **single space** in the browser.
5. **Comments** are notes for humans that browsers ignore: `<!-- TODO: Add footer links -->`.
6. **Case sensitivity**: HTML tags are technically case-insensitive, but the universal modern standard is **all lowercase**.

---

### 1.5 Your First Complete HTML5 Page (Line-by-Line Walkthrough)

Type or paste this into `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Webpage</title>
  </head>
  <body>
    <h1>Hello, Web!</h1>
    <p>This is my very first HTML5 document.</p>
    <!-- This comment will not appear on the page -->
  </body>
</html>
```

**Expected Browser Output:**
- Browser tab title displays: **My First Webpage**
- Page displays a large bold heading: **Hello, Web!**
- Underneath appears a normal paragraph: `This is my very first HTML5 document.`

**Line-by-Line Walkthrough:**
- Line 1: `<!DOCTYPE html>` tells the browser to use modern **standards mode** (HTML5) instead of legacy 1990s quirks mode.
- Line 2: `<html lang="en">` is the root wrapper. `lang="en"` helps screen readers pick the right pronunciation voice and tells search engines the page language.
- Line 3: `<head>` holds invisible setup metadata for browsers and search engines.
- Line 4: `<meta charset="UTF-8" />` supports virtually all human characters, accented letters, symbols, and emojis.
- Line 5: `<meta name="viewport" ...>` ensures mobile phones render the page at the device's real width instead of zooming out to a tiny desktop view.
- Line 6: `<title>` sets the browser tab label, bookmark name, and search result headline.
- Line 8: `<body>` contains everything a user actually sees and interacts with.
- Line 9: `<h1>` is the primary heading of the page.
- Line 10: `<p>` defines a paragraph of body text.
- Line 11: `<!-- ... -->` is a hidden developer comment.

---

## Module 2: Core Foundations

### 2.1 Headings & Text Formatting

Headings create a **table of contents outline** for your page (`<h1>` most important down to `<h6>` least important). Never choose a heading tag just because you want smaller or larger text—that is CSS's job.

```html
<h1>Complete Guide to Pour-Over Coffee</h1>
  <h2>1. Equipment You Need</h2>
    <h3>Grinders</h3>
    <p>A <strong>burr grinder</strong> produces uniform grounds.</p>
  <h2>2. Brewing Steps</h2>
    <p>Rinse your filter with <em>hot water</em> first.</p>
    <p>Water temperature: <mark>93°C</mark> (about 200°F).</p>
    <p>Chemical formula for water: H<sub>2</sub>O. Area: cm<sup>2</sup>.</p>
    <p>Press <kbd>Cmd</kbd> + <kbd>S</kbd> to save your recipe note.</p>
    <p>Use <abbr title="HyperText Markup Language">HTML</abbr> for structure.</p>
    <p>Updated on <time datetime="2026-12-20">December 20, 2026</time>.</p>
```

**Expected Output Notes:**
- `<strong>` conveys **strong importance** (usually rendered bold).
- `<em>` conveys **vocal stress/emphasis** (usually rendered italic).
- `<mark>` highlights text like a yellow marker.
- `<sub>` / `<sup>` render subscript (`H₂O`) and superscript (`cm²`).
- `<abbr title="...">` adds a hover tooltip explaining an abbreviation.
- `<time datetime="...">` makes dates machine-readable for search engines and calendars.

For longer quotes and code blocks:

```html
<blockquote cite="https://developer.mozilla.org/">
  <p>The best way to learn the web platform is to build real pages.</p>
</blockquote>

<pre><code>function greet(name) {
  return "Hello, " + name + "!";
}</code></pre>
```
> `<pre>` preserves exact spaces and line breaks, which is why it is commonly paired with `<code>`.

---

### 2.2 Lists: Unordered, Ordered & Description Lists

HTML gives you three list types depending on whether order matters or you are pairing terms with definitions:

```html
<!-- Unordered list (bullet points - order doesn't matter) -->
<ul>
  <li>Coffee beans</li>
  <li>Paper filters</li>
  <li>Kettle</li>
</ul>

<!-- Ordered list (numbered - steps matter) -->
<ol start="1">
  <li>Boil water</li>
  <li>Bloom grounds for 30 seconds
    <ul>
      <li>Use twice as much water as coffee weight</li>
    </ul>
  </li>
  <li>Pour slowly in circles</li>
</ol>

<!-- Description list (term + definition pairs) -->
<dl>
  <dt>Bloom</dt>
  <dd>Releasing trapped CO₂ gas by wetting fresh grounds.</dd>
  <dt>Extraction</dt>
  <dd>Dissolving flavor compounds from coffee into water.</dd>
</dl>
```

**Expected Output:**
- Bullet points for items, numbered steps (`1, 2, 3`) with a nested sub-bullet under step 2, and term/indented-definition pairs for the glossary.

---

### 2.3 Links & Navigation Patterns

The anchor tag (`<a>`) connects the entire web together.

```html
<!-- External link (always add noopener noreferrer with _blank) -->
<a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
  Read MDN Docs (opens in new tab)
</a>

<!-- Relative link to a file inside your project -->
<a href="./about.html">About Me</a>
<a href="../index.html">Back to Home</a>

<!-- Same-page jump link (targets an element's id) -->
<a href="#contact">Jump to Contact Section</a>

<!-- Action links -->
<a href="mailto:hello@example.com?subject=Course%20Question">Email Us</a>
<a href="tel:+15551234567">Call +1 (555) 123-4567</a>
<a href="./syllabus.pdf" download="html-syllabus.pdf">Download Syllabus PDF</a>

<!-- Target section later in the document -->
<section id="contact">
  <h2>Contact</h2>
  <p>Reach out anytime.</p>
</section>
```

> **Security Tip:** Always pair `target="_blank"` with `rel="noopener noreferrer"` so the newly opened site cannot manipulate your original tab or read referrer info.

---

### 2.4 Images, Figures & Multimedia

Images require two core attributes: `src` (path or URL) and `alt` (meaningful text description for blind users, screen readers, and broken image states).

```html
<!-- Always include width and height to prevent layout shifts (CLS) -->
<figure>
  <img
    src="images/coffee-pour.jpg"
    alt="Barista pouring hot water in a spiral over a ceramic dripper"
    width="640"
    height="420"
    loading="lazy"
    decoding="async"
  />
  <figcaption>Figure 1: Slow spiral pouring keeps extraction even.</figcaption>
</figure>

<!-- Art direction & modern formats (AVIF -> WebP -> JPEG fallback) -->
<picture>
  <source srcset="hero.avif" type="image/avif" />
  <source srcset="hero.webp" type="image/webp" />
  <img src="hero.jpg" alt="Sunlit coffee bar counter" width="1200" height="600" />
</picture>

<!-- Native Video with captions track -->
<video controls width="640" poster="thumb.jpg" preload="metadata">
  <source src="brew-guide.mp4" type="video/mp4" />
  <track kind="captions" src="brew-en.vtt" srclang="en" label="English" default />
  Sorry, your browser does not support embedded video.
</video>

<!-- Native Audio -->
<audio controls src="podcast-ep1.mp3">
  Your browser does not support the audio element.
</audio>
```

> **Alt-text rule:** If an image conveys meaning, describe what it shows concisely. If an image is purely decorative, use an empty string `alt=""` (not missing!) so screen readers silently skip it.

---

### 2.5 Data Tables Built the Right Way

Use tables **only for tabular data** (spreadsheets, schedules, pricing matrices)—never for page layout.

```html
<table>
  <caption>Q4 Frontend Course Enrollment</caption>
  <thead>
    <tr>
      <th scope="col">Course</th>
      <th scope="col">Level</th>
      <th scope="col">Students</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">HTML5 Foundations</th>
      <td>Beginner</td>
      <td>420</td>
    </tr>
    <tr>
      <th scope="row">CSS Grid & Layout</th>
      <td>Intermediate</td>
      <td>315</td>
    </tr>
    <tr>
      <th scope="row">Web Accessibility</th>
      <td colspan="2">All Levels (Open Seating)</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row" colspan="2">Total Enrolled (Tracked)</th>
      <td>735</td>
    </tr>
  </tfoot>
</table>
```

**Expected Output:**
```text
             Q4 Frontend Course Enrollment
+---------------------+--------------+-----------+
| Course              | Level        | Students  |
+---------------------+--------------+-----------+
| HTML5 Foundations   | Beginner     | 420       |
| CSS Grid & Layout   | Intermediate | 315       |
| Web Accessibility   | All Levels (Open Seating)|
+---------------------+--------------+-----------+
| Total Enrolled (Tracked)           | 735       |
+------------------------------------+-----------+
```

Notice `scope="col"` and `scope="row"`: they let screen readers announce *"Students, HTML5 Foundations: 420"* instead of just *"420"*.

---

### 2.6 Block vs Inline Elements & HTML Entities

Understanding default element flow explains why some tags stack vertically while others sit side by side:

| Category | Behavior | Examples |
| :--- | :--- | :--- |
| **Block-level** | Starts on a new line, stretches full available width | `<div>`, `<p>`, `<h1>`–`<h6>`, `<section>`, `<ul>`, `<table>` |
| **Inline-level** | Flows inside a line of text, only as wide as its content | `<span>`, `<a>`, `<strong>`, `<em>`, `<code>`, `<img>` |
| **Void** | Self-contained, cannot hold children | `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>` |

When you need to display reserved characters literally, use **HTML Entities**:

| Character | Entity Name | Why Needed |
| :--- | :--- | :--- |
| `<` | `&lt;` | Prevent browser from opening a tag |
| `>` | `&gt;` | Prevent browser from closing a tag |
| `&` | `&amp;` | Literal ampersand |
| `"` | `&quot;` | Literal double quote inside attributes |
| ` ` (non-breaking) | `&nbsp;` | Keep two words together on one line |
| `©` | `&copy;` | Copyright symbol |

---

## Module 3: Intermediate Builder Level

### 3.1 Semantic HTML5 Landmarks

Before HTML5, developers wrapped everything in generic `<div class="header">`, `<div class="nav">`, and `<div class="footer">`. Semantic landmarks replace "div soup" with meaningful tags that tell browsers, search engines, and assistive tech the role of every region.

```text
+-------------------------------------------------------+
| <header> (site logo, tagline, search)                 |
|   <nav> (primary site links) </nav>                   |
+-----------------------------------+-------------------+
| <main> (unique page content)      | <aside>           |
|   <article> (self-contained post) |   (sidebar,       |
|     <section> (topic chunk)       |    related links) |
|     </section>                    |                   |
|   </article>                      |                   |
+-----------------------------------+-------------------+
| <footer> (copyright, legal, secondary nav)            |
+-------------------------------------------------------+
```

**Choosing between `<article>`, `<section>`, and `<div>`:**
- Use **`<article>`** if the block still makes complete sense copied onto another website (blog post, product card, forum comment, news story).
- Use **`<section>`** to group related content under a heading inside a page or article (e.g., "Pricing Plans", "FAQ").
- Use **`<div>`** only when there is no semantic meaning—for pure styling or layout wrappers.

```html
<body>
  <a class="skip-link" href="#main-content">Skip to main content</a>

  <header>
    <p class="brand">TechLedger</p>
    <nav aria-label="Primary">
      <ul>
        <li><a href="/" aria-current="page">Home</a></li>
        <li><a href="/guides">Guides</a></li>
        <li><a href="/about">About</a></li>
      </ul>
    </nav>
  </header>

  <main id="main-content">
    <article>
      <header>
        <h1>Why Semantic HTML Matters</h1>
        <p>Published <time datetime="2026-12-20">Dec 20, 2026</time></p>
      </header>
      <section>
        <h2>Accessibility Benefits</h2>
        <p>Screen reader users jump directly between landmarks and headings.</p>
      </section>
    </article>

    <aside aria-label="Related guides">
      <h2>Keep Reading</h2>
      <ul>
        <li><a href="/guides/forms">Accessible Forms</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 TechLedger. All rights reserved.</p>
  </footer>
</body>
```

---

### 3.2 Forms & Client-Side Validation Deep Dive

Forms collect user input and send it to a server (or JavaScript handler). Always pair every input with an explicit `<label for="...">` matching the input's `id`. Clicking the label focuses the input, and screen readers announce it clearly.

```html
<form action="/register" method="POST">
  <fieldset>
    <legend>Account Details</legend>

    <label for="full-name">Full Name</label>
    <input
      id="full-name"
      name="fullName"
      type="text"
      required
      minlength="2"
      autocomplete="name"
      placeholder="Ada Lovelace"
    />

    <label for="email">Email Address</label>
    <input
      id="email"
      name="email"
      type="email"
      required
      autocomplete="email"
    />

    <label for="pw">Password (min 8 chars, 1 number)</label>
    <input
      id="pw"
      name="password"
      type="password"
      required
      minlength="8"
      pattern="(?=.*\d).{8,}"
      autocomplete="new-password"
    />
  </fieldset>

  <fieldset>
    <legend>Learning Preferences</legend>

    <label for="track">Primary Track</label>
    <select id="track" name="track" required>
      <option value="">-- Choose a track --</option>
      <optgroup label="Core Web">
        <option value="html">HTML5 Foundations</option>
        <option value="css">Modern CSS</option>
      </optgroup>
      <optgroup label="Engineering">
        <option value="a11y">Accessibility</option>
      </optgroup>
    </select>

    <label for="city">City (type or pick)</label>
    <input id="city" name="city" list="city-options" />
    <datalist id="city-options">
      <option value="London"></option>
      <option value="Toronto"></option>
      <option value="Bengaluru"></option>
      <option value="Tokyo"></option>
    </datalist>

    <p>Skill Level:</p>
    <label><input type="radio" name="level" value="beginner" checked /> Beginner</label>
    <label><input type="radio" name="level" value="intermediate" /> Intermediate</label>

    <label>
      <input type="checkbox" name="newsletter" value="yes" />
      Send me weekly practice challenges
    </label>

    <label for="bio">Short Bio</label>
    <textarea id="bio" name="bio" rows="4" maxlength="300"></textarea>
  </fieldset>

  <button type="submit">Create Account</button>
  <button type="reset">Clear Form</button>
</form>
```

**Important Form Rules:**
- Every control sent to the server **must** have a `name` attribute.
- `<button>` inside a `<form>` defaults to `type="submit"`. Always specify `type="button"` for non-submit buttons (like "Cancel" or "Show Password").
- Native validation types (`email`, `url`, `number`, `date`, `range`, `search`, `tel`, `color`) give users the right **mobile keyboard** automatically.
- Use `novalidate` on `<form>` only when you are replacing native popups with your own accessible inline JavaScript error messages.
- **Remember:** Client-side HTML validation improves UX, but servers **must** still validate every submission for security.

---

### 3.3 Accessibility (a11y) Essentials & Practical ARIA

**First Rule of ARIA:** *If a native HTML element already does the job, use the native element instead of ARIA.*
- Good: `<button>Save</button>` (free keyboard `Enter`/`Space`, focus, screen reader role).
- Bad: `<div role="button" tabindex="0">Save</div>` (requires manual keyboard JS).

When native HTML alone is not enough, use targeted ARIA attributes:

```html
<!-- Icon-only button needs an accessible name -->
<button type="button" aria-label="Close notification">
  <span aria-hidden="true">&times;</span>
</button>

<!-- Help text linked to an input -->
<label for="username">Username</label>
<input id="username" type="text" aria-describedby="user-hint" />
<small id="user-hint">Letters and numbers only, 4–16 characters.</small>

<!-- Toggle button announcing state -->
<button type="button" aria-expanded="false" aria-controls="mobile-menu">
  Menu
</button>
<ul id="mobile-menu" hidden>
  <li><a href="/">Home</a></li>
</ul>

<!-- Live region announces dynamic status updates without moving focus -->
<div role="status" aria-live="polite" aria-atomic="true">
  3 items in your cart.
</div>
```

**Keyboard Navigation Quick Check:**
- `Tab` / `Shift+Tab` moves between interactive elements (`<a>`, `<button>`, `<input>`, `<select>`, `<summary>`).
- Never use positive `tabindex` values (`tabindex="2"`). Use `tabindex="0"` to add an element to natural tab order, or `tabindex="-1"` so JavaScript can focus it programmatically (e.g., skipping to a section or modal heading).

---

### 3.4 Embedded Content, Iframes & Inline SVG

When embedding third-party widgets (maps, videos, payment frames), lock down privileges using `sandbox` and `allow`.

```html
<iframe
  src="https://example.com/embed-widget"
  title="Interactive neighborhood map"
  width="600"
  height="400"
  loading="lazy"
  sandbox="allow-scripts allow-same-origin"
  referrerpolicy="strict-origin-when-cross-origin"
></iframe>

<!-- Inline SVG for crisp, styleable vector icons -->
<svg
  width="24"
  height="24"
  viewBox="0 0 24 24"
  fill="none"
  stroke="currentColor"
  stroke-width="2"
  aria-hidden="true"
>
  <circle cx="12" cy="12" r="9"></circle>
  <path d="M12 7v5l3 3"></path>
</svg>
```
> Always give every `<iframe>` a descriptive `title` attribute so screen readers tell users what is inside before they enter it.

---

### 3.5 Debugging HTML with Browser DevTools

Open DevTools with `Cmd+Option+I` (Mac) or `Ctrl+Shift+I` (Windows/Linux):

1. **Elements Panel:** Inspect the **live DOM** (after browser auto-repair and JavaScript). Remember: *View Page Source* shows raw HTML; *Elements* shows what the browser actually built.
2. **Accessibility Tree:** In Chrome DevTools, open **Elements → Accessibility** pane to see the exact `role`, `name`, and `description` announced to screen readers.
3. **Lighthouse Tab:** Run an automated audit for **Accessibility**, **SEO**, and **Best Practices** to catch missing `alt` attributes, low contrast, missing `<title>`, or unlabelled inputs.
4. **W3C Markup Validator:** Paste your HTML into `https://validator.w3.org/` to catch unclosed tags, duplicate `id`s, and invalid nesting.

---

## Module 4: Advanced Mastery (Modern 2025–2026 HTML)

### 4.1 Native `<dialog>` Modals & Non-Modal Dialogs

Modern browsers natively support accessible dialogs with focus trapping, backdrop styling, and `Escape` key dismissal—no heavy modal library needed.

```html
<button id="open-modal" type="button">Delete Project</button>

<dialog id="confirm-dialog" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Confirm Deletion</h2>
  <p>This will permanently remove your draft project.</p>
  <form method="dialog">
    <button value="cancel" autofocus>Cancel</button>
    <button value="delete">Yes, Delete</button>
  </form>
</dialog>

<script>
  const openBtn = document.getElementById("open-modal");
  const dialog = document.getElementById("confirm-dialog");

  openBtn.addEventListener("click", () => dialog.showModal());
  dialog.addEventListener("close", () => {
    console.log("User chose:", dialog.returnValue); // "cancel", "delete", or ""
  });
</script>
```

- `showModal()` opens it in the browser **Top Layer** (always above every `z-index`), dims the background via `::backdrop`, traps focus inside, and closes on `Escape`.
- `show()` opens a non-modal dialog without blocking the rest of the page.
- `<form method="dialog">` automatically closes the dialog and sets `dialog.returnValue` to the clicked button's `value`.

---

### 4.2 The Popover API & Top Layer

The **Popover API** lets you build tooltips, dropdown menus, toast notifications, and quick info cards **entirely in HTML** with light-dismiss (clicking outside or pressing `Escape` closes it automatically).

```html
<!-- Trigger button wired directly via popovertarget -->
<button popovertarget="help-card" type="button">
  What is a CDN?
</button>

<!-- Popover lives in Top Layer, no z-index battles -->
<div id="help-card" popover="auto">
  <p><strong>CDN:</strong> A global network of servers that delivers files from the location closest to you.</p>
  <button popovertarget="help-card" popovertargetaction="hide" type="button">
    Got it
  </button>
</div>
```

- `popover="auto"` (default): clicking outside or pressing `Escape` dismisses it, and opening another `auto` popover closes the previous one.
- `popover="manual"`: stays open until explicitly closed (ideal for persistent toasts or multi-panel tools).

---

### 4.3 Native Accordions with `<details>` & `<summary>`

No JavaScript required for collapsible FAQs or exclusive accordions! Giving multiple `<details>` elements the same `name` attribute makes them mutually exclusive (opening one automatically closes the others).

```html
<section aria-label="Frequently Asked Questions">
  <details name="faq" open>
    <summary>Do I need JavaScript for accordions?</summary>
    <p>No! Native HTML handles toggle state, keyboard support, and focus.</p>
  </details>

  <details name="faq">
    <summary>What does the shared name attribute do?</summary>
    <p>It groups disclosures so only one panel stays open at a time.</p>
  </details>

  <details name="faq">
    <summary>Can I style the open state?</summary>
    <p>Yes, with the CSS selector <code>details[open]</code>.</p>
  </details>
</section>
```

---

### 4.4 `<template>`, `<slot>` & Shadow DOM Foundations

**`<template>`** holds inert HTML fragments that the browser parses once but does *not* render or run until you clone them with JavaScript. **Shadow DOM** lets you build encapsulated, reusable custom HTML tags whose internal CSS will not leak out or get broken by the host page.

```html
<template id="badge-template">
  <style>
    .pill {
      display: inline-block;
      padding: 0.25rem 0.7rem;
      border-radius: 999px;
      background: #1d4ed8;
      color: white;
      font: 600 0.8rem/1 system-ui;
    }
  </style>
  <span class="pill"><slot>Default Label</slot></span>
</template>

<status-badge>Verified</status-badge>
<status-badge>Beta</status-badge>

<script>
  class StatusBadge extends HTMLElement {
    constructor() {
      super();
      const shadow = this.attachShadow({ mode: "open" });
      const tpl = document.getElementById("badge-template");
      shadow.appendChild(tpl.content.cloneNode(true));
    }
  }
  customElements.define("status-badge", StatusBadge);
</script>
```
**Expected Output:** Two crisp blue pill badges (`Verified` and `Beta`), whose `.pill` CSS is completely isolated from the rest of the page.

---

### 4.5 Modern SEO, Open Graph & JSON-LD Structured Data

Help search engines and social apps render rich previews of your pages:

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HTML5 Mastery Course — Learn Modern Markup</title>
  <meta name="description" content="Hands-on HTML5 course book with mini-projects, accessibility, and modern 2026 standards." />
  <link rel="canonical" href="https://example.com/courses/html5" />

  <!-- Open Graph (LinkedIn, Slack, Facebook, WhatsApp) -->
  <meta property="og:title" content="HTML5 Mastery Course" />
  <meta property="og:description" content="Go from zero to accessible, production-ready HTML5." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://example.com/courses/html5" />
  <meta property="og:image" content="https://example.com/og-html5.png" />

  <!-- Structured Data (JSON-LD) for rich search results -->
  <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "Course",
      "name": "HTML5 Mastery Course",
      "description": "Step-by-step HTML5 tutorial covering semantics, forms, a11y, and modern APIs.",
      "provider": {
        "@type": "Organization",
        "name": "WebCraft Academy"
      }
    }
  </script>
</head>
```

---

### 4.6 Performance Hints, Script Loading & Security (CSP / SRI)

Optimize loading speed and protect users right inside `<head>`:

```html
<head>
  <!-- Connect early to critical third-party origins -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="dns-prefetch" href="https://cdn.example.com" />

  <!-- Preload your hero image for faster Largest Contentful Paint (LCP) -->
  <link rel="preload" as="image" href="/images/hero.webp" fetchpriority="high" />

  <!-- Subresource Integrity (SRI): verify CDN script wasn't tampered with -->
  <script
    src="https://cdn.example.com/lib.min.js"
    integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/uxy9rx7HNQlGYl1kPzQho1wx4JwY8wC"
    crossorigin="anonymous"
    defer
  ></script>

  <!-- Modern ES Module (deferred automatically!) -->
  <script type="module" src="/js/app.js"></script>

  <!-- Content Security Policy (CSP): restrict allowed script/image sources -->
  <meta
    http-equiv="Content-Security-Policy"
    content="default-src 'self'; img-src 'self' https:; script-src 'self';"
  />
</head>
```

**Script Loading Comparison:**
- `<script src="a.js">`: Blocks HTML parsing while downloading and executing (avoid in `<head>`).
- `<script src="a.js" defer>`: Downloads in parallel, executes **in order** after HTML parsing finishes (best default).
- `<script src="a.js" async>`: Downloads in parallel, executes **immediately when ready** (order not guaranteed — best for independent analytics).
- `<script type="module" src="a.js">`: Supports `import`/`export` and behaves like `defer` by default.

---

## Module 5: 3 Progressive Mini-Projects

### Project 1 (Beginner): Personal Bio & Reading List

**Goal:** Combine document boilerplate, headings, paragraphs, images, lists, links, and inline text formatting in one clean page.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Maya Patel — Profile &amp; Reading List</title>
  </head>
  <body>
    <header>
      <h1>Maya Patel</h1>
      <p>Aspiring Frontend Developer &amp; Coffee Enthusiast</p>
      <nav aria-label="Page sections">
        <a href="#about">About</a> |
        <a href="#books">Reading List</a> |
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section id="about">
        <h2>About Me</h2>
        <figure>
          <img
            src="https://via.placeholder.com/180"
            alt="Portrait of Maya Patel smiling outdoors"
            width="180"
            height="180"
          />
          <figcaption>Learning HTML5 one project at a time.</figcaption>
        </figure>
        <p>
          I am currently mastering <strong>semantic HTML</strong> and
          <em>web accessibility</em>. Outside of coding, I enjoy trail running
          and pour-over coffee.
        </p>
      </section>

      <section id="books">
        <h2>2026 Reading List</h2>
        <ol>
          <li><em>HTML &amp; CSS</em> — Jon Duckett</li>
          <li><em>Don't Make Me Think</em> — Steve Krug</li>
          <li><em>Inclusive Design Patterns</em> — Heydon Pickering</li>
        </ol>
      </section>
    </main>

    <footer id="contact">
      <h2>Contact</h2>
      <p>
        Email: <a href="mailto:maya@example.com">maya@example.com</a><br />
        GitHub:
        <a href="https://github.com" target="_blank" rel="noopener noreferrer">
          github.com/mayapatel
        </a>
      </p>
      <p><small>&copy; 2026 Maya Patel</small></p>
    </footer>
  </body>
</html>
```

---

### Project 2 (Intermediate): Accessible Conference Registration Page

**Goal:** Combine semantic landmarks, a structured schedule table, and a validated accessible registration form with fieldsets, datalists, and ARIA hints.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>WebCraft Conf 2026 — Registration</title>
  </head>
  <body>
    <a href="#registration">Skip to registration form</a>

    <header>
      <h1>WebCraft Conf 2026</h1>
      <p>
        <time datetime="2026-11-12">November 12, 2026</time> · Austin, TX &amp; Livestream
      </p>
    </header>

    <main>
      <section aria-labelledby="schedule-heading">
        <h2 id="schedule-heading">Workshop Schedule</h2>
        <table>
          <caption>Morning Sessions (CST)</caption>
          <thead>
            <tr>
              <th scope="col">Time</th>
              <th scope="col">Session</th>
              <th scope="col">Track</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><time datetime="09:00">9:00 AM</time></td>
              <th scope="row">Semantic HTML at Scale</th>
              <td>Foundations</td>
            </tr>
            <tr>
              <td><time datetime="10:30">10:30 AM</time></td>
              <th scope="row">Forms &amp; Zero-JS Validation</th>
              <td>UX</td>
            </tr>
            <tr>
              <td><time datetime="12:00">12:00 PM</time></td>
              <td colspan="2">Lunch &amp; Lightning Talks</td>
            </tr>
          </tbody>
        </table>
      </section>

      <section id="registration" aria-labelledby="reg-heading">
        <h2 id="reg-heading">Register Your Seat</h2>
        <form action="/api/register" method="POST">
          <fieldset>
            <legend>Attendee Info</legend>

            <label for="attendee-name">Full Name *</label>
            <input id="attendee-name" name="name" type="text" required autocomplete="name" />

            <label for="attendee-email">Work Email *</label>
            <input id="attendee-email" name="email" type="email" required autocomplete="email" />

            <label for="role">Role</label>
            <input id="role" name="role" list="role-list" placeholder="e.g. Frontend Engineer" />
            <datalist id="role-list">
              <option value="Frontend Engineer"></option>
              <option value="UI Designer"></option>
              <option value="Accessibility Specialist"></option>
              <option value="Student"></option>
            </datalist>
          </fieldset>

          <fieldset>
            <legend>Ticket Type</legend>
            <label><input type="radio" name="ticket" value="in-person" checked /> In-Person (\$199)</label>
            <label><input type="radio" name="ticket" value="online" /> Livestream (Free)</label>
          </fieldset>

          <p>
            <label for="diet">Dietary Notes (optional)</label><br />
            <textarea id="diet" name="diet" rows="3" aria-describedby="diet-hint"></textarea><br />
            <small id="diet-hint">Share any allergies so our catering team can prepare.</small>
          </p>

          <button type="submit">Reserve My Spot</button>
        </form>
      </section>
    </main>

    <footer>
      <p>&copy; 2026 WebCraft Conf</p>
    </footer>
  </body>
</html>
```

---

### Project 3 (Advanced): Product Quick-View Hub

**Goal:** Combine modern 2025–2026 native HTML APIs (`<dialog>`, Popover API, exclusive `<details>` FAQ, `<template>` + Shadow DOM custom element, and JSON-LD structured data).

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Studio Lamp Pro — Quick View</title>
    <meta name="description" content="Adjustable CRI-98 desk lamp with zero-flicker dimming." />
    <script type="application/ld+json">
      {
        "@context": "https://schema.org",
        "@type": "Product",
        "name": "Studio Lamp Pro",
        "offers": {
          "@type": "Offer",
          "price": "129.00",
          "priceCurrency": "USD",
          "availability": "https://schema.org/InStock"
        }
      }
    </script>
  </head>
  <body>
    <template id="spec-pill-tpl">
      <style>
        span {
          display: inline-block;
          padding: 0.2rem 0.65rem;
          border: 1px solid #cbd5e1;
          border-radius: 999px;
          font: 600 0.8rem/1.2 system-ui;
        }
      </style>
      <span><slot></slot></span>
    </template>

    <main>
      <article>
        <h1>Studio Lamp Pro</h1>
        <p>
          <spec-pill>CRI 98+</spec-pill>
          <spec-pill>USB-C Powered</spec-pill>
          <spec-pill>5-Year Warranty</spec-pill>
        </p>

        <p><strong>\$129.00</strong></p>

        <!-- Popover API tooltip -->
        <button type="button" popovertarget="shipping-info">
          Free shipping details
        </button>
        <div id="shipping-info" popover="auto">
          <p>Ships within 24 hours across North America, EU, and UK.</p>
        </div>

        <!-- Native modal dialog -->
        <button type="button" id="buy-now">Quick Order</button>

        <dialog id="order-dialog" aria-labelledby="order-title">
          <h2 id="order-title">Confirm Quick Order</h2>
          <p>1 &times; Studio Lamp Pro — <strong>\$129.00</strong></p>
          <form method="dialog">
            <label for="qty">Quantity:</label>
            <input id="qty" type="number" min="1" max="5" value="1" />
            <p>
              <button value="cancel">Cancel</button>
              <button value="confirm" autofocus>Place Order</button>
            </p>
          </form>
        </dialog>

        <div id="order-status" role="status" aria-live="polite"></div>

        <!-- Exclusive native accordion -->
        <section aria-label="Product FAQ">
          <h2>FAQ</h2>
          <details name="lamp-faq" open>
            <summary>What color temperatures are supported?</summary>
            <p>Stepless dimming from 2700K warm white to 6500K daylight.</p>
          </details>
          <details name="lamp-faq">
            <summary>Does it flicker on camera?</summary>
            <p>No, it uses DC constant-current drivers rated for 4K video recording.</p>
          </details>
        </section>
      </article>
    </main>

    <script>
      class SpecPill extends HTMLElement {
        constructor() {
          super();
          const shadow = this.attachShadow({ mode: "open" });
          const tpl = document.getElementById("spec-pill-tpl");
          shadow.appendChild(tpl.content.cloneNode(true));
        }
      }
      customElements.define("spec-pill", SpecPill);

      const buyBtn = document.getElementById("buy-now");
      const dialog = document.getElementById("order-dialog");
      const status = document.getElementById("order-status");

      buyBtn.addEventListener("click", () => dialog.showModal());
      dialog.addEventListener("close", () => {
        if (dialog.returnValue === "confirm") {
          status.textContent = "Order placed! Confirmation email sent.";
        }
      });
    </script>
  </body>
</html>
```

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

Try solving each exercise on your own first before expanding the solution!

### Exercise 1: Fix Broken Boilerplate
The snippet below lacks a doctype, language, charset, and viewport. Fix it.
```html
<html><head><title>Home</title></head><body><h1>Hi</h1></body></html>
```
**Solution:**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Home</title>
  </head>
  <body>
    <h1>Hi</h1>
  </body>
</html>
```

### Exercise 2: Glossary with Description List
Create a glossary defining `HTML`, `DOM`, and `ARIA`.
**Solution:**
```html
<dl>
  <dt>HTML</dt>
  <dd>The markup language used to structure web documents.</dd>
  <dt>DOM</dt>
  <dd>The live tree representation of a page created by the browser.</dd>
  <dt>ARIA</dt>
  <dd>Attributes that enhance accessibility when native HTML is insufficient.</dd>
</dl>
```

### Exercise 3: Safe External Link & Anchor Jump
Create one link that jumps to `#pricing` and one that safely opens MDN in a new tab.
**Solution:**
```html
<a href="#pricing">View Pricing</a>
<a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
  MDN Web Docs
</a>
```

### Exercise 4: Responsive Image with Caption
Display `banner.webp` with a JPEG fallback, explicit dimensions (`1000×400`), lazy loading, and a caption.
**Solution:**
```html
<figure>
  <picture>
    <source srcset="banner.webp" type="image/webp" />
    <img src="banner.jpg" alt="Mountain lake at sunrise" width="1000" height="400" loading="lazy" />
  </picture>
  <figcaption>Morning mist over Emerald Lake.</figcaption>
</figure>
```

### Exercise 5: Accessible Data Table
Build a 2-column table showing 2 keyboard shortcuts with a caption and `scope` attributes.
**Solution:**
```html
<table>
  <caption>Essential Editor Shortcuts</caption>
  <thead>
    <tr>
      <th scope="col">Action</th>
      <th scope="col">Shortcut</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Save File</th>
      <td><kbd>Cmd</kbd> + <kbd>S</kbd></td>
    </tr>
    <tr>
      <th scope="row">Find</th>
      <td><kbd>Cmd</kbd> + <kbd>F</kbd></td>
    </tr>
  </tbody>
</table>
```

### Exercise 6: Replace Div Soup with Semantics
Convert `<div id="top"><div id="menu"></div></div><div id="content"><div class="post"></div></div><div id="bottom"></div>`.
**Solution:**
```html
<header>
  <nav aria-label="Primary"></nav>
</header>
<main>
  <article></article>
</main>
<footer></footer>
```

### Exercise 7: Validated Email & Phone Form
Build a form with required email and an optional phone input using `autocomplete`.
**Solution:**
```html
<form action="/subscribe" method="POST">
  <label for="sub-email">Email *</label>
  <input id="sub-email" name="email" type="email" required autocomplete="email" />

  <label for="sub-phone">Phone (optional)</label>
  <input id="sub-phone" name="phone" type="tel" autocomplete="tel" />

  <button type="submit">Subscribe</button>
</form>
```

### Exercise 8: Accessible Icon-Only Button
Create a search button containing only a magnifying glass SVG so screen readers announce "Search site".
**Solution:**
```html
<button type="button" aria-label="Search site">
  <svg width="20" height="20" viewBox="0 0 24 24" aria-hidden="true">
    <circle cx="11" cy="11" r="7" fill="none" stroke="currentColor" stroke-width="2" />
    <path d="M16.5 16.5L21 21" stroke="currentColor" stroke-width="2" />
  </svg>
</button>
```

### Exercise 9: Zero-JS Exclusive Accordion
Create a 2-question FAQ where opening one automatically closes the other.
**Solution:**
```html
<details name="mini-faq" open>
  <summary>Question 1</summary>
  <p>Answer 1.</p>
</details>
<details name="mini-faq">
  <summary>Question 2</summary>
  <p>Answer 2.</p>
</details>
```

### Exercise 10: Popover Help Tip
Wire a button that opens a light-dismiss popover explaining the `<time>` tag without any JavaScript.
**Solution:**
```html
<button type="button" popovertarget="time-tip">Why use &lt;time&gt;?</button>
<div id="time-tip" popover="auto">
  <p>The <code>&lt;time&gt;</code> element makes dates readable to machines and search engines.</p>
</div>
```

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### 10 Common Beginner Mistakes to Avoid
1. **Skipping `<!DOCTYPE html>`** → Triggers legacy quirks mode and breaks CSS box sizing.
2. **Using `<div>` or `<span>` as buttons** → Breaks keyboard `Enter`/`Space` and screen reader announcements. Always use `<button>`.
3. **Omitting `alt` on images** → Screen readers announce raw filenames like `IMG_2049.JPG`. Use descriptive text or `alt=""` for decorative images.
4. **Skipping heading levels** (e.g., jumping from `<h1>` straight to `<h4>`) → Breaks document outline for assistive tools.
5. **Using placeholder text instead of `<label>`** → Placeholders vanish when typing and fail accessibility audits.
6. **Forgetting `name` on form inputs** → The field is silently excluded when the form submits.
7. **Forgetting `type="button"` inside forms** → Clicking a secondary button accidentally submits the form.
8. **Missing `width` and `height` on `<img>`** → Causes annoying layout jumps (CLS) while images load.
9. **Using `target="_blank"` without `rel="noopener noreferrer"`** → Unnecessary security/referrer exposure.
10. **Duplicate `id` attributes on the same page** → Breaks `<label for="">`, anchor links, and JavaScript selectors.

### Self-Assessment Mastery Checklist
Check off each skill once you can build it confidently **without looking at notes**:

- [ ] I can write a valid HTML5 boilerplate from memory (doctype, `lang`, UTF-8, viewport, title).
- [ ] I structure content with logical `<h1>`–`<h6>` hierarchy and meaningful text tags (`strong`, `em`, `time`, `blockquote`, `code`).
- [ ] I know when to use `<ul>`, `<ol>`, and `<dl>`.
- [ ] I write safe external, relative, fragment, and `mailto:`/`tel:` links.
- [ ] I build responsive images with `<picture>`, `alt`, `width`, `height`, and `loading="lazy"`.
- [ ] I build accessible data tables with `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, and `scope`.
- [ ] I replace "div soup" with semantic landmarks (`header`, `nav`, `main`, `article`, `section`, `aside`, `footer`).
- [ ] I build complete, validated forms with `<fieldset>`, `<legend>`, explicit `<label>`, `autocomplete`, and `aria-describedby`.
- [ ] I inspect the live DOM, Accessibility tree, and Lighthouse audits in DevTools.
- [ ] I can implement native `<dialog>`, Popover API, and exclusive `<details>` accordions.
- [ ] I can encapsulate a reusable component with `<template>`, `<slot>`, and Shadow DOM.
- [ ] I configure Open Graph tags, JSON-LD structured data, `preload`/`preconnect`, `defer`/`module`, SRI, and CSP.
