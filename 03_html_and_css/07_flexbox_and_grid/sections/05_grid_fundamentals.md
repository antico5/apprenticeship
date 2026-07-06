# Grid fundamentals — when one dimension isn't enough

*Part of Layer 3 — The Web's Materials · Chapter 7: Modern Layout — Flexbox & Grid · reading time ~30–45 min · build every example in real files.*

Flexbox arranges things along a line, and you've now seen how much of the web *is* lines: navbars, card rows, form rows, page columns. But try to build a photo mosaic where one image spans two rows while others tile around it, or a page where the sidebar's edge lines up with something three sections away — and flexbox has nothing for you. Rows in flexbox don't know about each other; there is no *structure*, only a sequence that flows and wraps. When the design in your head is a **lattice** — rows *and* columns that must agree — you need the second system. Grid starts from the opposite end: you define the skeleton first, then place content into it.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. What can grid express that flexbox fundamentally can't — what does "two-dimensional" buy you?
2. How do you define a grid's columns and rows (`grid-template-columns` / `rows`), and what is the `fr` unit?
3. What does `repeat()` save you from writing, and how does `gap` work here?
4. What are grid *lines*, and how do you place an item from line to line, make it `span`, or stretch it "to the end" with `-1`?
5. Where do items go that you *didn't* place — and what are the implicit grid and `grid-auto-rows`?
6. How does the DevTools grid inspector make all of this visible?

---

## The switch, and the skeleton

> **Flexbox asked "how should these children flow along a line?" Grid asks a different question: "what STRUCTURE should exist — and then, what goes where in it?"**

Same activation move as flexbox — one property on the container — plus the new idea, the **track definition**:

```css
.mosaic {
  display: grid;
  grid-template-columns: 200px 1fr 1fr;
  gap: 1rem;
}
```

Put six or seven `div`s inside and look: they've tiled themselves into a lattice — three **columns** of the widths you declared, new **rows** appearing as needed, every column edge perfectly agreed on across every row. That cross-row agreement is the thing flexbox cannot say. Each `grid-template-columns` value defines one column **track**; rows get the same treatment via `grid-template-rows` when you want to dictate them (often you don't — see the implicit grid below).

Read that column definition like a native: *"first column exactly `200px`; then two columns splitting what's left, equally."* Which brings us to the star of grid sizing:

> **What is `fr`?**

`fr` — *fraction* — is grid's native unit: **a share of the leftover space** after fixed tracks and gaps are paid for. It's `flex-grow`'s idea, promoted to a first-class unit you write directly in the template. `1fr 1fr 1fr` — three equal columns. `2fr 1fr` — two-thirds and one-third. `200px 1fr 1fr` — fixed rail plus two equal flexible columns, and when the container resizes, *only the `fr` tracks breathe*. Prefer `fr` over `%` for this: percentages are blind to gaps and fixed tracks (three `33.33%` columns plus two gaps = overflow — chapter 6's old arithmetic trap), while `fr` divides what's *actually left*. The math errors simply vanish.

Writing `1fr` twelve times would be silly, so grid gives you **`repeat()`**:

```css
grid-template-columns: repeat(12, 1fr);   /* the classic 12-column canvas */
grid-template-columns: repeat(3, 200px);  /* three fixed 200px tracks */
```

And notice `gap`: **the same property you learned in flexbox**, same meaning, same values — space between tracks, never outside. One spacing concept for both layout systems; CSS occasionally gets an API right, and this consistency is deliberate (they even share the alignment property names, as the next leaf shows).

---

## Turn on the X-ray first: the DevTools grid inspector

Before placing anything, get your instruments out — placement is about to be described in terms of numbered *lines*, and those lines are invisible in the page but one click away in DevTools. Inspect your grid container: like flex, it gets a **`grid` badge** in the Elements panel. Click it — and *turn on "show line numbers"* in the Layout tab (Firefox and Chrome both have it). The overlay draws every track, every gap, and — crucially — **numbers every line**. Do this *immediately and always*: with line numbers on screen, everything in the next section is something you can see and count rather than imagine. Working grid without the overlay is like debugging CSS without the inspector — possible, and silly.

---

## Placing items: lines, spans, and `-1`

> **The auto-tiling is nice, but the point of a skeleton is deciding what goes where. How do you say "THIS item, from HERE to THERE"?**

First, sharpen one distinction the overlay just showed you: grid positions are addressed by **lines**, not tracks. Three columns have **four** vertical lines — numbered 1 through 4, *edges included*. (Fence posts, not fence panels.) Placement properties speak in line numbers:

```css
.hero {
  grid-column: 1 / 3;   /* from line 1 to line 3 — spanning tracks 1 and 2 */
  grid-row: 1 / 2;      /* first row (line 1 to line 2) */
}
```

Idioms you'll use constantly:

- `grid-column: 1 / 3` — explicit start and end lines.
- `grid-column: 1 / span 2` — start at line 1, **span** two tracks; or just `grid-column: span 2` — "two tracks wide, wherever I land." Span is usually what you mean when the exact position doesn't matter but the size does.
- `grid-column: 1 / -1` — negative numbers count lines **from the end**: `-1` is the last line, so this means **"full width, however many columns exist."** Change the grid from 3 columns to 12 and this item still stretches wall-to-wall. Burn this one in; it's how headers and footers span any grid without hardcoding.

A placed item *claims* its cells; unplaced siblings tile around it automatically. Which raises the question…

---

## The rows you never declared: the implicit grid

> **You declared columns, never rows — yet rows keep appearing to hold your items. Who's making them, and who decides their height?**

The tracks you write in `grid-template-*` are the **explicit grid**. Anything that lands outside it — typically every new row, since you rarely know how many rows content needs — is placed into the **implicit grid**: tracks the browser conjures on demand. By default they're `auto`-sized (as tall as their content, so text never clips), which is why "declare columns, let rows happen" *is* the normal way to use grid — content keeps arriving, rows keep appearing. When implicit rows should have a size policy, set it once:

```css
grid-auto-rows: 150px;                /* every conjured row: 150px          */
grid-auto-rows: minmax(150px, auto);  /* at least 150px, grows for content  */
```

(That `minmax(min, max)` function — a track that's "at least this, at most that" — becomes the co-star of next leaf's headline recipe. You've now met it.)

---

## First builds

**The 12-column canvas.** The classic layout skeleton — magazine layouts, dashboards, and every "design system" grid you'll ever meet are drawn on some version of it:

```css
.canvas {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 1rem;
}
.header  { grid-column: 1 / -1; }   /* all 12 */
.sidebar { grid-column: 1 / 4; }    /* 3 columns */
.content { grid-column: 4 / -1; }   /* remaining 9 */
```

Build it with placeholder `div`s (give them backgrounds) and the overlay on. Read each placement against the numbered lines and check it: sidebar 1→4, content 4→13… which is `-1`. Boxes of different widths, *sharing edges across rows* — say it once more: that's the sentence flexbox couldn't speak.

**The photo mosaic.** Where spans get visual and rows join in:

```css
.mosaic {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 120px;
  gap: 0.5rem;
}
.feature { grid-column: span 2; grid-row: span 2; }
.wide    { grid-column: span 2; }
```

Ten or twelve items (solid background colors are fine — this is layout, not art), a couple of them promoted to `.feature` or `.wide`, and you get the gallery-wall look that was flatly impossible this morning: big tiles spanning two rows *and* columns, small tiles flowing around them, every edge on the lattice agreeing. Two dimensions, negotiated at once.

---

## The mental model to keep

> **Grid inverts flexbox's premise: define the structure first — tracks sized in `fr` (shares of leftover), `repeat()` for bulk, `gap` between — then place content onto it by *line numbers*: `start / end`, `span n`, `-1` for "to the end." Rows you didn't declare are conjured by the implicit grid under `grid-auto-rows`' policy. And the DevTools overlay with line numbers is not optional — it's how you see the skeleton you're building on.**

Placing by line number is precise but bureaucratic for whole page layouts — next leaf you'll *name* regions and draw the layout as ASCII art instead.

---

## Exercises — show me

In `~/web/layout-lab/` unless noted. Overlay on for all of them — I'll ask to see it.

1. **(Q1)** In your own words with both files open: why can't flexbox build the photo mosaic? Point at an edge in the mosaic that two different rows agree on, and explain why wrapped flex rows couldn't guarantee it.
2. **(Q2)** Build a grid with `grid-template-columns: 200px 1fr 2fr`. Resize the window and narrate which tracks move and which doesn't. Then replace the `fr`s with percentages, add a `gap`, and show me the overflow that `fr` was silently protecting you from.
3. **(Q3)** Rewrite `1fr 1fr 1fr 1fr 1fr 1fr` with `repeat()`. Then show me `gap` on your grid and name the flexbox property it's identical to.
4. **(Q4)** The 12-column canvas: header spanning all columns via `-1`, a 3-column sidebar, 9-column content. With the overlay's line numbers showing, read each placement aloud: "from line X to line Y." Then change `repeat(12, …)` to `repeat(6, …)` and show me which placements survive unchanged, and why `-1` is the reason.
5. **(Q4, Q5)** The photo mosaic: 4 columns, `grid-auto-rows: 120px`, 12 tiles, at least one `span 2 / span 2` feature. Show it with the overlay, and point out which row tracks are explicit (none!) versus implicit.
6. **(Q5)** Delete `grid-auto-rows` from the mosaic and describe what the rows do now, and why — using the words *implicit grid*.
7. **(Q6)** With the overlay off, mis-place an item on purpose (wrong line number). Turn the overlay on and show me how the numbered lines reveal the mistake in seconds. Say the habit out loud.
