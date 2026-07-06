# The layout problem — fifteen years of hacks, then two real answers

*Part of Layer 3 — The Web's Materials · Chapter 7: Modern Layout — Flexbox & Grid · reading time ~15–25 min · build every example in real files.*

You now know more about boxes than most working developers ever bother to learn: what's inside them (chapter 6), how they stack in normal flow, how `display` changes their behavior, how `position` pulls them out of flow entirely. So here's an uncomfortable experiment: take all of that knowledge and try to do three things that every real website does. You will fail at all three — or "succeed" in ways that should make you suspicious. That failure is the point of this leaf. You need to *feel* the hole in the toolbox before the next leaf fills it, or flexbox will look like arbitrary new syntax instead of what it actually is: relief.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. Why was layout the most hated part of CSS for roughly fifteen years, when "put boxes where I want them" sounds so basic?
2. What exactly goes wrong when you try to (a) center a box vertically and horizontally, (b) build three equal-height columns, and (c) build a logo-left/links-right navbar — using only chapter 6's tools?
3. What are **flexbox** and **grid**, when did each arrive, and what problem is each purpose-built to solve?
4. In one sentence, what's the difference between a one-dimensional and a two-dimensional layout problem?

---

## Three tasks every page needs

> **You can style any single box. But a layout is boxes *in relation to each other*. How far do chapter 6's tools actually take you?**

Make a lab directory and find out for real — don't just read this:

```
mkdir ~/web/layout-lab && cd ~/web/layout-lab
```

### Attempt (a): center a box — vertically AND horizontally

File: `01-centering.html`. One `<div class="box">` inside a full-height page, and the goal every modal, hero, and loading screen shares: dead center of the screen.

Horizontal is fine — you know this from chapter 6:

```css
.box { width: 200px; margin: 0 auto; }
```

Now do the vertical half. Go ahead — try. `margin-top: auto`? Computes to `0` in normal flow. `vertical-align: middle`? Only means something for inline-level boxes and table cells, not your block `div`. There is *no honest answer* in everything you've learned so far, and here is the hall of shame developers actually shipped for fifteen years: pretend your page is a table (`display: table-cell; vertical-align: middle` — lying about your content's nature to borrow a table's alignment); set `line-height` equal to the container's height (works for exactly one line of text and shatters the moment it wraps); or the least-bad one, `position: absolute; top: 50%; transform: translateY(-50%)` — which *works*, but rips the box out of flow, requires a positioned ancestor, and centers via a trick (offset the top edge halfway, then pull back by half the box's own height) that you'd never guess and can only memorize. Try that last one in your file so you've built the "best" pre-modern answer with your own hands. It works. It should still feel like a workaround, because it is.

### Attempt (b): three equal-height columns

File: `02-columns.html`. Three `<div class="col">` boxes side by side, equal widths, and — the killer requirement — **equal heights** even though each contains a different amount of text. Every pricing page and card row wants this.

You have two chapter 6 tools for "side by side," and you already know both of their diseases. **Floats:** `float: left; width: 33.33%` puts them side by side, the parent collapses to zero height until you clearfix it (chapter 6's scar tissue), and each column is exactly as tall as its own content — ragged bottoms, and no amount of CSS shares the tallest column's height with its siblings. **`inline-block`:** no collapse, but the whitespace between your tags in the HTML renders as visible gaps (chapter 6's other scar — 33.33% × 3 plus mystery gaps overflows and wraps), and the bottoms are still ragged. Build it both ways. Put a paragraph in one column and a sentence in another. Stare at the ragged bottoms: with these tools, *equal heights from unequal content is not expressible*. Developers faked it with background images ("faux columns") — a hack so famous it had a name.

### Attempt (c): navbar — logo left, links right

File: `03-navbar.html`. A `<header>` with a logo on the left and a `<nav>` of links pushed to the right, everything vertically centered on one line. The single most common layout on the web.

`float: left` on the logo, `float: right` on the nav: the header collapses behind them (clearfix again), and vertically centering the shorter piece against the taller one puts you right back in attempt (a)'s nightmare — inside every navbar ever built. Absolute positioning "works" until content changes size, because out-of-flow boxes don't push anything, so nothing adapts. Build the float version, clearfix and all. It sort of stands up. It's also held together with tape, and you know it.

---

## Name the era, then the fix

> **How did the entire industry lay out pages, if the tools genuinely couldn't?**

With hacks — for about fifteen years. First `<table>` layouts (chapter 3 told you that cautionary tale: page structure lied about as tabular data). Then floats — a tool designed for *wrapping text around images*, press-ganged into building every column on the web, clearfix rituals and all. Then the grab-bag you just sampled: `inline-block` grids with whitespace comments, `transform` centering, faux columns. None of these were layout systems. They were side effects, weaponized. That's *why* CSS layout got its reputation: not because layout is hard, but because CSS spent fifteen years without a tool actually designed for it.

Then, at last, CSS shipped two:

- **Flexbox** (usable everywhere ~2012+): distributes boxes and space along **one dimension** — a row *or* a column. The container becomes a negotiator: "here are my children and my leftover space; align them, space them, stretch them."
- **Grid** (all major browsers, one coordinated release, 2017): defines a **two-dimensional** structure — rows *and* columns at once — and places boxes into it. You draw the skeleton; content fills it.

And the modern truth, which should reframe everything you've heard about CSS being painful: **with these two, layout is now the *easy* part of CSS.** Every attempt above becomes one to three lines. The hard-won hacks you just built are museum pieces — but you'll recognize them instantly in old codebases and old Stack Overflow answers, and now you'll know *why* they exist and what replaced them.

One dimension versus two is the axis the whole chapter hangs on — a navbar is a *line* of things (flexbox); a page with header, sidebar, main, and footer is a *structure* of rows and columns (grid). Leaf 7 settles exactly how to choose; hold the question until then.

---

## The mental model to keep

> **Chapter 6's tools describe *a box*. They were never a system for arranging *boxes in relation to each other* — so for fifteen years the web was laid out with side effects and hacks. Flexbox (one dimension) and grid (two dimensions) are the first tools in CSS actually designed for layout, and they make it the easy part.**

Keep today's three broken files. They're your before photos.

---

## Exercises — show me

Do these in `~/web/layout-lab/` and keep the files — leaf 2 reopens every one of them.

1. **(Q2)** Show me `01-centering.html` with the `position: absolute` + `transform` centering working. Then explain, in your own words, what the `top: 50%` moves and what the `translateY(-50%)` corrects — and why this counts as a hack rather than a real answer.
2. **(Q2)** Show me `02-columns.html` built **both** ways — floats (with clearfix) and `inline-block` — with visibly different amounts of text per column. Point at the ragged bottoms and tell me why equal heights are impossible here. In the `inline-block` version, show me the whitespace gaps and say where they come from (chapter 6 callback).
3. **(Q2)** Show me `03-navbar.html` with the float version standing. Break it live: add a second line of text to the logo and watch the vertical alignment fall apart.
4. **(Q1, Q3)** In your own words, two minutes: why was layout hated for fifteen years, and what are the two systems that ended it — including which dimension each one owns?
5. **(Q4)** One sentence each: is a navbar a 1D or 2D problem? Is a full page scaffold (header/sidebar/main/footer)? Why?
