# 03 — The Web's Materials: HTML & CSS

Root index for Layer 3 of the [training plan](../index.md). This unit teaches the web's two declarative languages — **HTML (structure)** and **CSS (presentation)** — hand-written, ground-up, with no frameworks and (almost) no JavaScript. By the end, you can build a complete, semantic, responsive, accessible multi-page site from an empty directory, and you understand *what the browser actually does* with every line you write.

**Why raw HTML/CSS first (pain before abstraction):** everything you'll use later — React components, Next.js pages, Tailwind classes — compiles down to *this*. Learn the raw material now and those tools will arrive as relief, not magic. When Tailwind hands you `flex items-center gap-4`, you'll know exactly what it saved you from writing, because you'll have written it.

**How to study this unit:** in order, chapter by chapter. Every leaf ends with exercises — do them in real files, opened in a real browser, and keep everything in one directory (e.g. `~/web/`) so your work accumulates. The unit ends with a capstone build that becomes part of your portfolio.

**JavaScript is deliberately excluded here** — it gets its own layer next. Where a page would need JS, the material says so and moves on.

## The tree

Each chapter is a directory with its own `index.md` (table of contents) and a `sections/` folder of lessons.

1. [**The Web & the Browser**](./01_web_and_browser/index.md) — what actually happens between typing a URL and seeing a page; the three languages; DevTools first contact.
2. [**HTML Fundamentals**](./02_html_fundamentals/index.md) — elements, the document skeleton, text, links, images, the head, validation.
3. [**Semantic HTML**](./03_semantic_html/index.md) — writing markup that means something: landmarks, tables, and accessibility fundamentals.
4. [**Forms**](./04_forms/index.md) — the page talks back: inputs, labels, buttons, and built-in validation (plus the GET/POST seed for the backend layers).
5. [**CSS Fundamentals**](./05_css_fundamentals/index.md) — rules, selectors, the cascade/specificity/inheritance mental model, colors, units, DevTools for CSS.
6. [**The Box Model & Flow**](./06_box_model_and_flow/index.md) — everything is a box: padding/border/margin, display, document flow, sizing, overflow, positioning.
7. [**Modern Layout: Flexbox & Grid**](./07_flexbox_and_grid/index.md) — the layout problem and its two modern answers, with the patterns you'll use daily.
8. [**Responsive Design**](./08_responsive_design/index.md) — one page, every screen: mobile-first, fluid foundations, media queries, responsive images and type.
9. [**Styling & Polish**](./09_styling_and_polish/index.md) — typography, color systems, shadows, transitions, no-JS interactivity, and organizing CSS (where the road to Tailwind begins).
10. [**Build — Capstone**](./10_build_capstone/index.md) — the rung artifact: a complete personal site, built in three milestone passes, with a show-me rubric.

## Threads through this unit

- **Terminal habit** — create your files and directories from the shell; open them from the shell.
- **Filesystem callbacks** — `href` and `src` are the relative/absolute paths you learned in [Layer 1](../01_machine_and_os/index.md), now doing real work.
- **English** — all material and all code in English, as always.
- **Ask-good-questions** — DevTools is your `man` page here: inspect first, then ask.

## Structure convention (for future units)

The plan is a tree: every node is a directory with an `index.md` (its table of contents); leaves are lesson files under `sections/`. Each internal node keeps between 3 and 15 children.

## Status

Tree designed; all chapters and sections drafted. Depth stays a live dial — the mentor adjusts emphasis in the room.
