# Flexbox: the container — one property flips the world

*Part of Layer 3 — The Web's Materials · Chapter 7: Modern Layout — Flexbox & Grid · reading time ~30–45 min · build every example in real files.*

Leaf 1 left you with three broken files and a promise: everything you fought is one to three lines away. This leaf keeps the promise. It starts with a single declaration — `display: flex` — that switches a container out of normal flow's rules and into a new layout world with its own physics. Learn that world's two axes and four or five container properties, and by the end of this leaf you will reopen all three museum pieces and fix each one in about two lines.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. What actually changes the moment you write `display: flex` on a container — for the container, and for its children?
2. What are the **main axis** and **cross axis**, why does `flex-direction` define them, and why does every other flex property depend on knowing which is which?
3. How do you distribute items and space **along the main axis** (`justify-content`), and what do its six values do?
4. How do you align items **on the cross axis** (`align-items`) — and why is the default, `stretch`, the free gift that solves equal-height columns?
5. What is `gap`, and which two old hacks from chapter 6 does it kill?
6. What happens when items don't fit on one line (`flex-wrap`), and who aligns the *lines* themselves (`align-content`)?
7. How do you re-solve leaf 1's three problems in about two lines each?
8. How does DevTools show you a flex container and its invisible geometry?

---

## One property, a new world

> **You have a box with children. How do you tell the browser: "stop stacking these in normal flow — *arrange* them"?**

```css
.container {
  display: flex;
}
```

That's the switch. Try it immediately — three `<div>`s in a parent, no other CSS — and watch what happens:

- The children line up **in a row**, left to right, even though they're block-level `div`s. `display: flex` on the parent overrides the children's own outside-display behavior: they are now **flex items**, and the container decides their arrangement.
- Each item is only as wide as its content — no more full-width block stretching.
- Write your HTML tags on separate lines, indented however you like: **no whitespace gaps appear**. The `inline-block` bug from chapter 6 cannot happen here, because flex items are laid out by the container's algorithm, not by inline text flow.

One declaration on the *parent*, and the *children* obey new physics. That's the flexbox shape in general: you'll set a few properties on the container (this leaf) and a few on the items (next leaf), and the container's always win the argument about arrangement.

---

## The axes — the one diagram to internalize

> **Flexbox arranges things along a line. Which line? And when a property says "align," align relative to *what*?**

Every flex container has two perpendicular axes, and *every* flex property is defined in terms of them — not in terms of left/right/up/down:

- The **main axis** is the direction items flow. Set by `flex-direction`.
- The **cross axis** is perpendicular to it.

```
flex-direction: row  (default)          flex-direction: column

  main axis ──────────────►                 main │  ──► cross axis
  ┌────┐ ┌────┐ ┌────┐    │                 axis │  ┌──────────┐
  │ 1  │ │ 2  │ │ 3  │    │ cross                │  │    1     │
  └────┘ └────┘ └────┘    ▼ axis                 │  ├──────────┤
                                                 │  │    2     │
                                                 ▼  └──────────┘
```

`flex-direction` takes `row` (default), `row-reverse`, `column`, `column-reverse`. Here's why this matters more than it looks: when you switch a container from `row` to `column`, the main axis rotates 90° — and **every other flex property rotates with it**. A property that spread items horizontally now spreads them vertically. Nothing else about your CSS changes. This is why flexbox properties are named `justify-*` and `align-*` instead of `left`/`top`: they follow the axes, not the screen. Nail this now and the rest of the leaf is just vocabulary:

> **`justify-content` works along the MAIN axis. `align-items` works along the CROSS axis.** That single sentence is 80% of flexbox.

---

## Distributing along the main axis: `justify-content`

> **Your items sit at the start of the row, with leftover space trailing after them. Where should that space go?**

That's the real question `justify-content` answers — it distributes the *leftover space* along the main axis:

```
flex-start (default)   │■ ■ ■        │     space at the end
flex-end               │        ■ ■ ■│     space at the start
center                 │    ■ ■ ■    │     space split around the group
space-between          │■     ■     ■│     first/last pinned, space between
space-around           │  ■   ■   ■  │     half-gaps at the edges
space-evenly           │  ■  ■  ■  │       every gap identical
```

Build a playground file — one container, three small boxes with a visible background — and cycle through all six values, live, in DevTools (chapter 5's workflow: edit in the browser, commit what worked). Two of these will become reflexes: `center` (put the group in the middle) and `space-between` (push the extremes apart — the navbar shape).

Note what's happening conceptually: you're not positioning items at coordinates. You're telling the container a *policy* for space. The container applies it no matter how many items there are or how big they become. That's the difference between a layout system and chapter 6's hacks.

---

## Aligning on the cross axis: `align-items`

> **Items in a row have different heights. How do they line up vertically — and who decides?**

`align-items` on the container sets the cross-axis policy:

- **`stretch` — the default, and a quiet miracle.** Items with no fixed cross-size stretch to fill the container's cross axis. Read that again with leaf 1 in mind: in a row, every flex item stretches to the height of the tallest one. **Equal-height columns — the thing that was literally inexpressible with floats — is flexbox's *default behavior*.** You get for free what the old web faked with background images.
- `center` — center each item on the cross axis. In a row: vertical centering. Yes — *the* vertical centering, the one with the hall of shame. One value.
- `flex-start` / `flex-end` — top / bottom edge (in a row).
- `baseline` — align the *text baselines* of the items, like words on a ruled line. Reach for it when differently-sized text (a big logo next to small links) must sit on one line and `center` looks subtly off.

Give your three playground boxes different heights and cycle the values. Watch `stretch` need the heights *removed* to do its thing — an explicit `height` opts an item out of stretching.

---

## Space between items: `gap`

> **You want breathing room between items — but not outside the group. Chapter 6's answer was a margin on every item, plus a hack to remove the last one. Is there a real answer now?**

```css
.container {
  display: flex;
  gap: 1rem;
}
```

`gap` puts space **between** items only — no space leaks outside the first or last item, no `margin-right` on everything, no `:last-child { margin-right: 0; }` cleanup, no negative-margin tricks on the container. It kills the whole margin dance in one property. And since flex already killed the `inline-block` whitespace bug, both of chapter 6's spacing scars are now closed: **the space between items is a declared, named property of the container — never a side effect of markup or a per-item margin chore.** (`gap: 1rem 2rem` sets row-gap and column-gap separately; you'll rarely need to.)

---

## When one line isn't enough: `flex-wrap` and `align-content`

> **Ten items, a narrow container. By default flexbox crams them onto one line, shrinking each. What if you want them to wrap instead?**

```css
.container {
  display: flex;
  flex-wrap: wrap;   /* default is nowrap */
  gap: 0.5rem;
}
```

With `wrap`, items that don't fit move to a new line — and `gap` spaces the lines too. Add twelve boxes to a container, set a width on the boxes, wrap it, and drag the window edge: items reflow like words in a paragraph. (This is the skeleton of the tag/pill list pattern in leaf 4, and — one leaf later — of "responsive without media queries.")

Once there are *multiple lines*, a new question exists: how are the **lines themselves** distributed along the cross axis? That's `align-content` (takes the same kind of values as `justify-content`: `flex-start`, `center`, `space-between`…). Keep the division straight: `align-items` aligns items *within* their line; `align-content` distributes the *lines* in the container — and it only does anything when wrapping produces more than one line and there's spare cross-axis room. File it as "the multi-line one" and move on; it comes up rarely.

---

## The payoff — leaf 1, revisited

> **Three files, three museum pieces. What do they look like now?**

Reopen them. Delete the hacks. Then:

**(a) Perfect centering** — the hall of shame collapses into:

```css
.parent {
  display: flex;
  justify-content: center;   /* main axis  → horizontal */
  align-items: center;       /* cross axis → vertical   */
  min-height: 100vh;
}
```

Nothing leaves the flow. No transforms, no 50% offsets, no lying about tables. It centers *anything* — any size, changing content, multiple lines of text.

**(b) Three equal-height columns:**

```css
.row {
  display: flex;
  gap: 1rem;
}
```

Side by side (flex row), no collapse (no floats), no whitespace gaps (no inline layout), equal heights (`align-items: stretch` is the default). The unequal text that exposed the old tools now just stretches every column to match the tallest. Two lines. *(Equal widths — not just heights — need one property on the children; that's `flex: 1`, first thing next leaf.)*

**(c) Navbar:**

```css
header {
  display: flex;
  justify-content: space-between;  /* logo ← space → links */
  align-items: center;             /* one shared centerline */
}
```

No floats, no clearfix, no collapse — and the vertical alignment that broke when you enlarged the logo is now policy: `align-items: center` holds no matter what changes size. Repeat leaf 1's sabotage — add a second line to the logo — and watch it *not* break.

Feel the shape of what happened: hours of hacks became a handful of declarations that read like a description of intent. This is what "purpose-built" means.

---

## Seeing it: the DevTools flex inspector

> **Axes, leftover space, stretch — all invisible in the page. How do you *see* what the container is doing?**

Inspect any flex container in the Elements panel: it gets a **`flex` badge** next to the tag. Click the badge and DevTools draws the invisible geometry as an overlay — item outlines, the gaps, hatching over the distributed space. The Styles panel adds a small icon next to `display: flex` that opens a **visual editor**: click through `justify-content` and `align-items` values with icons and watch the page update live.

Make this a habit *now*: whenever a flex layout confuses you, click the badge first. Ninety percent of "why is this item there?" questions answer themselves the moment the axes and the space become visible. Inspect-first, then ask — the same DevTools discipline as always.

---

## The mental model to keep

> **`display: flex` turns a container into a negotiator with two axes. `flex-direction` picks the main axis; `justify-content` distributes space along it; `align-items` aligns across it; `gap` declares the space between; `wrap` allows more lines. You set *policies* on the container — never coordinates on the items — and the policies hold as content changes.**

Next leaf, the children get a voice in the negotiation: how leftover space is *shared*, who shrinks, and who stands rigid.

---

## Exercises — show me

Work in `~/web/layout-lab/`, then carry the results into `~/web/` where noted.

1. **(Q1)** Playground file: a parent with three `div`s, tags on separate indented lines. Show it before and after adding `display: flex`, and tell me two things that changed — including what did *not* appear between the items (chapter 6 callback).
2. **(Q2)** With DevTools open, flip the playground between `row`, `row-reverse`, `column`, `column-reverse`. For `column`, tell me which direction `justify-content: center` now centers in, and why the property "rotated."
3. **(Q3, Q4)** Live in DevTools: cycle all six `justify-content` values, then all `align-items` values on boxes of different heights. Show me `baseline` doing something visibly different from `center` (hint: put text of very different sizes in the items).
4. **(Q4)** Prove the free gift: three columns with wildly different amounts of text, equal heights, and show me the *one place in your CSS* responsible (trick question — say what the default is).
5. **(Q5)** Take any chapter 6 exercise where you spaced items with per-item margins. Replace the whole scheme with `gap` and show me the diff — including the last-item cleanup you got to delete.
6. **(Q6)** Twelve boxes, `flex-wrap: wrap`, `gap`. Drag the window edge and show me the reflow. Then set `height: 400px` on the container and show `align-content: space-between` vs `center` moving the *lines*.
7. **(Q7)** The payoff, live: reopen all three leaf 1 files, replace the hacks with the two-line flex solutions, and run leaf 1's sabotage on the navbar (two-line logo) to show it holds. Keep the before versions — this diff is the whole chapter's thesis.
8. **(Q7)** Make it real: give your `~/web/` site this flex navbar in its `<header>` — logo left, nav links right, centered on one line, `gap` between the links.
9. **(Q8)** Click the `flex` badge on your navbar in DevTools and walk me through what the overlay shows: where the leftover space is, and which declaration put it there.
