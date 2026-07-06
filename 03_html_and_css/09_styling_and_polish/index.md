# Chapter 9 — Styling & Polish

Part of [Layer 3 — The Web's Materials](../index.md).

By the end of chapter 8 your `~/web/` site is structurally *done*: semantic, accessible, laid out with flexbox and grid, responsive from a phone to a desktop. And yet, put it next to any site you actually admire and something is off. The difference isn't structure — it's a hundred small decisions about type, color, depth, and motion that professionals make *systematically* and beginners make one at a time, at random. This chapter is where your site stops looking like a correct exercise and starts looking like it was *designed*: deliberate typography, a real color system built on named tokens (with dark mode almost for free), surfaces with depth, motion with restraint, and every drop of interactivity CSS can give you before JavaScript enters the picture.

It ends with the maturity leaf: your stylesheet is hundreds of lines now, and it hurts. Naming, ordering, and organizing that CSS is a professional skill in its own right — and it's where the road to the tools you'll meet later quietly begins.

Keep building in `~/web/` — every leaf polishes the real site, and the [capstone](../10_build_capstone/index.md) grades the result.

## Sections

1. [Typography](./sections/01_typography.md) — the web is mostly text, so typography *is* most of the design: font stacks, web fonts (and their cost), a deliberate type scale, line-height, and the settings that make text feel professional.
2. [Color systems](./sections/02_color_systems.md) — from "picking colors" to a *system*: HSL scales, a real palette, contrast as law, and CSS custom properties turning colors into named design tokens — with dark mode as the ten-line payoff.
3. [Backgrounds, borders & shadows](./sections/03_backgrounds_borders_shadows.md) — the surface toolkit: background images and gradients, the hero-with-overlay pattern, border-radius, box-shadow as *elevation*, `object-fit`, and `aspect-ratio`.
4. [Transitions & animations](./sections/04_transitions_and_animations.md) — motion with restraint: `transition` done right, what's cheap to animate (transform + opacity) and what isn't, `@keyframes`, the spinner and the hover-lift, and `prefers-reduced-motion` as a non-negotiable.
5. [Interactivity without JavaScript](./sections/05_interactivity_without_js.md) — how far pure HTML+CSS goes: the state pseudo-classes, live form feedback, the native `<details>` accordion — and the honest, precise line where JavaScript's territory begins.
6. [Organizing CSS](./sections/06_organizing_css.md) — the maturity leaf: your stylesheet is big enough to hurt. Naming (BEM), file architecture, tokens as the spine, your own utility classes — and the first honest look down the road toward Tailwind.

## What's deliberately *not* here

- **JavaScript** — leaf 5 draws the exact boundary of what CSS can do alone; everything past that line is [Layer 4](../../index.md)'s job.
- **Tailwind or any framework** — leaf 6 shows you the *pain* those tools answer and names where you'll meet them, but you keep hand-writing CSS through the capstone. That's the point.
- **Design theory as a discipline** — you'll learn working systems (type scales, palettes, elevation), not art school. Enough craft to make things you're not ashamed of, and to collaborate with real designers later.
- **Advanced animation** (scroll-driven effects, complex choreography) — the restraint principles here matter more than the party tricks.
