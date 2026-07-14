# 04 — The Language: JavaScript & TypeScript

Root index for Layer 4 of the [training plan](../index.md). This is where **the language** lives. Everything the apprentice built in [Layer 3](../03_html_and_css/index.md) was structure and style; this unit adds **behavior** — and pays off every "…and that's where JavaScript takes over" note left through the HTML/CSS unit (the modal, the hamburger, live validation, `fetch`).

**The sequence (the tower's line for this rung):** learn **JavaScript pure** → learn it in its **two homes** (the browser and Node) → add **TypeScript** (types on top). By the end, the apprentice can build a small, typed, framework-free full-stack app by hand — which is exactly the machinery [Layer 5](../index.md) (React, Next, Drizzle) will later hand them for free. Nothing above will be magic, because they'll have built the raw version first.

**His background helps twice:** his TUTI/Java OOP transfers onto classes, and his comfort with static types makes TypeScript feel like coming home. Named as callbacks where they land.

## The three parts

Because the language is large, chapters are grouped into three parts (each part's index is its own table of contents). Study in order.

1. [**Part 1 — The Language**](./part1_the_language/index.md) — pure, runtime-agnostic JavaScript: values, scope, functions & closures, objects, arrays, classes, async & errors, modules. *(9 chapters)*
2. [**Part 2 — JavaScript in the Browser & Node**](./part2_browser_and_node/index.md) — the language in its two homes: the DOM, events, `fetch`, Node.js, and the tooling/debugging around it. *(5 chapters)*
3. [**Part 3 — TypeScript**](./part3_typescript/index.md) — types on top of everything above, then the capstone build. *(7 chapters)*

## Pain-before-abstraction arcs (built into the ordering)

- `var`/hoisting → `const`/`let`
- callbacks → callback hell → Promises → `async`/`await`
- **manual, imperative DOM updates (verbose, bug-prone) → the whole unit sets up React** as the relief
- dynamic-typing bugs at scale → **TypeScript**
- untyped `fetch` data (`unknown`) → validate at the boundary → **Zod** (Layer 5)
- a hand-rolled Node HTTP server → **Next route handlers** (Layer 5)

## Threads through this unit

- **Terminal / npm** — run code and install packages from the shell (Layer 1 callback: npm is `apt` for code).
- **The debugger over `console.log`** — breakpoints in browser and Node (Layer 3 DevTools callback; "inspect first" thread).
- **English**, and **ask-good-questions** (MDN + the docs-reading habit from Layer 3).

## Structure convention

Root → 3 parts → chapters → section leaves, every node with 3–15 children. Each leaf follows the house format (question-first, mental model, show-me exercises); generic reader (`myUser`), English; JavaScript is taught here (no longer excluded), frameworks/ORMs/deployment are deferred to Layer 5.

## Status

Tree agreed (JS → runtimes → TS; `this`/errors folded into neighbors; TS advanced bits thinned). Chapters being written via fan-out; depth stays a live dial.
