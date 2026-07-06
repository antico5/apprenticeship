# Chapter 8 — Responsive Design

Part of [Layer 3 — The Web's Materials](../index.md).

You've built a site that looks good — on *your* screen. But your screen is one of thousands: a client will open your work on a phone in a taxi, on a tablet in bed, on a 27-inch monitor at their desk, and every one of those views is *the* site to them. This chapter is about the discipline that makes **one page** serve **every screen**: not a mobile version and a desktop version, but a single HTML document whose CSS adapts. It starts by making the problem hurt (your current site at phone width — bring your squint), explains the one meta tag that's been sitting unexplained in your `<head>` since [chapter 2](../02_html_fundamentals/index.md), and then builds the solution in layers: fluid foundations that adapt for free, media queries for the structural changes fluidity can't make, and the specialized fronts of responsive images and typography. It ends with a cookbook of the patterns you'll reach for on every real project — many of them powered by the flexbox and grid tools from [chapter 7](../07_flexbox_and_grid/index.md), which turn out to have been responsive all along.

The ordering inside this chapter is itself the lesson: **media queries come third, not first.** Beginners reach for breakpoints to fix everything; professionals get most of the adaptation for free from fluid sizing and intrinsically flexible layout, and spend media queries only on genuine structural change. By the end, your `~/web/` site works honestly at phone, tablet, and desktop widths — and you'll have a checklist for what "responsive-done" means on anything you ship.

## Sections

1. [The multi-device problem](./sections/01_the_multi_device_problem.md) — your site at phone width (ouch), the desktop-only → m.site → responsive history, the viewport meta tag finally explained, mobile-first as a mindset, and DevTools device mode properly.
2. [Fluid foundations](./sections/02_fluid_foundations.md) — the adaptation you get *before* any media query: percentage and `max-width` sizing, the unbreakable image, rem-based scaling, viewport units, and chapter 7's flex-wrap and `auto-fit`/`minmax` revealed as zero-query responsiveness.
3. [Media queries](./sections/03_media_queries.md) — conditional CSS for structural change: syntax, the cascade-ordering gotcha, mobile-first `min-width` layering, choosing breakpoints by content, and the other queries worth knowing (orientation, color scheme, reduced motion).
4. [Responsive images & typography](./sections/04_responsive_images_and_typography.md) — the two specialized fronts: `srcset`/`sizes` and `<picture>` so phones stop downloading desktop-sized photos, plus readable line lengths, fluid type with `clamp()`, and the 16px floor.
5. [Testing & responsive patterns](./sections/05_testing_and_patterns.md) — the consolidation leaf: a six-pattern cookbook (stack-on-mobile, card gallery, sidebar collapse, nav, tables, show/hide), the testing discipline, and the definition of responsive-done.
6. [Container queries](./sections/06_container_queries.md) — when the viewport is the wrong question: styling a component by the width of *its own container* so the same card adapts in a wide main column or a narrow sidebar, with zero media queries.

## What's deliberately *not* here

- **The hamburger menu's open/close behavior** — the honest answer is that it needs JavaScript; section 5 says exactly where the boundary is and what you *can* do without it.
- **Tailwind** — as everywhere in this unit; [chapter 9](../09_styling_and_polish/index.md) starts the road toward it.
- **JavaScript** — as everywhere in this unit.
