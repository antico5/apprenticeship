# Chapter 6 — The Box Model & Flow

Part of [Layer 3 — The Web's Materials](../index.md).

After [chapter 5](../05_css_fundamentals/index.md) you can select any element and change how it *looks* — colors, fonts, the cascade bending to your will. This chapter is about how elements take up **space**: how big they are, what surrounds them, where the browser puts them, and what happens when you try to move one. It rests on a single revelation — *every element on every page is a rectangular box* — and then walks through the rules the browser has always been applying to those boxes while you weren't looking: the four layers of the box, the default layout called normal flow, the sizing and margin behaviors that produce the classic "why is it doing that?!" moments, and the `position` property for the few elements that need to break the rules.

Fair warning, and it's deliberate: some of what you build here will feel *fiddly* — gaps that come from nowhere, margins that vanish, centering that takes three tries. That friction is the point. [Chapter 7](../07_flexbox_and_grid/index.md) introduces flexbox and grid as the relief for exactly these pains, and relief only lands if you've felt the ache. Everything here stays in your `~/web/` site: it gains the box-sizing reset every project starts with, a properly centered content column, a badge-on-a-card, and a fixed header.

## Sections

1. [Everything is a box](./sections/01_everything_is_a_box.md) — the x-ray trick that reveals every element as a rectangle; content, padding, border, margin and their shorthands; the `box-sizing` disaster and the universal reset that fixes it.
2. [Display & document flow](./sections/02_display_and_document_flow.md) — how the browser lays out boxes with *no* layout CSS: block vs inline vs inline-block, hiding elements two different ways, the inline-block gap annoyance, and a short history of float.
3. [Sizing, overflow & the margin mysteries](./sections/03_sizing_overflow_margins.md) — width/height defaults, min/max constraints and the centered content column, percentages and their parent, collapsing margins, the two kinds of centering, and overflow.
4. [Position & stacking](./sections/04_position_and_stacking.md) — static, relative, absolute, fixed, sticky; the badge-on-a-card pattern; the fixed header; the `translate(-50%, -50%)` centering trick; and just enough `z-index` to stay out of trouble.
5. [Default styles & resets](./sections/05_default_styles_and_resets.md) — the user-agent stylesheet nobody wrote, where DevTools shows it, why author rules always beat it (origin), and the minimal reset you can defend line by line.
6. [Taming text](./sections/06_taming_text.md) — when a long word, URL, or username blows the layout open, or a title must truncate: `white-space`, the three-ingredient single-line ellipsis, `overflow-wrap` vs `word-break`, and the multi-line `-webkit-line-clamp` clamp.

## What's deliberately *not* here

- **Flexbox and Grid** — the entire next chapter, [Modern Layout](../07_flexbox_and_grid/index.md). This chapter is the *before* picture; go through it honestly and chapter 7 will feel like a gift.
- **Float-based layout mechanics** — you'll learn what float was for and why the industry abandoned it for layout, but we won't practice a technique whose layout use is dead.
- **Media queries and responsive strategy** — [chapter 8](../08_responsive_design/index.md), though this chapter plants the "unbreakable layout" seed.
- **JavaScript** — as everywhere in this unit.
