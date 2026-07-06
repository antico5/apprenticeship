# Chapter 7 — Modern Layout: Flexbox & Grid

Part of [Layer 3 — The Web's Materials](../index.md).

Chapter 6 handed you every box tool the web had for fifteen years — the box model, `display`, flow, positioning — and let you feel exactly where they run out: floats that collapse their parents, `inline-block` gaps that come from whitespace in your markup, and vertical centering that simply *has no answer*. This chapter is the relief that pain was setting up. CSS eventually shipped two purpose-built layout systems — **flexbox** for arranging things along a line, **grid** for arranging things on a two-dimensional structure — and together they turned layout from the most hated part of CSS into the *easiest* part. Every real page you'll build professionally is some composition of the patterns in this chapter, and by the end you'll have rebuilt your `~/web/` site's whole skeleton with them: navbar, card gallery, page scaffold, sticky footer.

Keep building in `~/web/` — every leaf's exercises modify the real site, and chapter 8 (responsive design) assumes this chapter's layouts are in place.

## Sections

1. [The layout problem](./sections/01_the_layout_problem.md) — attempt three classic layouts with only chapter 6's tools, watch each one fail or rot into hacks, and meet the two systems that ended fifteen years of workarounds.
2. [Flexbox: the container](./sections/02_flexbox_the_container.md) — `display: flex` flips a box into a new layout world: the main/cross axes mental model, `justify-content`, `align-items`, `gap`, wrapping — and leaf 1's three impossible problems solved in two lines each.
3. [Flexbox: the items](./sections/03_flexbox_the_items.md) — control moves to the children: `flex-grow`/`shrink`/`basis`, the `flex` shorthand idioms decoded, the `min-width: 0` gotcha, `align-self`, `order`, and the auto-margin push trick.
4. [Flexbox patterns](./sections/04_flexbox_patterns.md) — the seven daily-driver recipes: navbar, perfect centering, equal-height cards, media object, sticky footer, form row, wrapping tag list — each built and explained.
5. [Grid fundamentals](./sections/05_grid_fundamentals.md) — when one dimension isn't enough: tracks, the `fr` unit, `repeat()`, placing items by line number and `span`, the implicit grid, and the DevTools grid inspector.
6. [Grid areas & placement](./sections/06_grid_areas_and_placement.md) — draw your layout as ASCII art with `grid-template-areas`, align inside cells, and build the self-responsive gallery with `auto-fit` + `minmax()` — the single most-used grid recipe in real work.
7. [Grid patterns, and choosing](./sections/07_grid_patterns_and_choosing.md) — the decision leaf: 1D vs 2D, content-drives-layout vs layout-drives-content, how the two systems compose on a real page, and the complete toolkit in one summary table.

## What's deliberately *not* here

- **Media queries and responsive strategy** — this chapter's `auto-fit` gallery reflows without them, but the full mobile-first discipline is [chapter 8](../08_responsive_design/index.md).
- **Making it pretty** — your layouts will be structurally perfect and visually plain; typography, color craft, and polish are [chapter 9](../09_styling_and_polish/index.md).
- **Floats as a layout tool** — chapter 6 taught you their history and their pain on purpose; nothing here ever floats again.
- **JavaScript** — as everywhere in this unit.
