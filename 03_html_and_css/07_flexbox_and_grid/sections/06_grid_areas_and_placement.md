# Grid areas & placement — draw the layout in your CSS

*Part of Layer 3 — The Web's Materials · Chapter 7: Modern Layout — Flexbox & Grid · reading time ~30–45 min · build every example in real files.*

Line numbers are precise, but read back your 12-column canvas: `grid-column: 4 / -1` tells you *where* the content sits, not *what the page looks like*. For whole-page layouts, grid has a second placement language that is one of the most delightful things in all of CSS: you draw the layout, as a picture, inside your stylesheet. This leaf covers that, the alignment story (spoiler: you already know the property names), and then the recipe that may be the single most-used line of grid in professional work — a gallery that responds to any screen width with **zero media queries**.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. How do you describe a page layout as ASCII art in your CSS (`grid-template-areas`), and how do items get into the named regions?
2. How do you leave a cell deliberately empty (`.`)?
3. For items you *don't* place: what order does auto-placement follow, and what do `grid-auto-flow` and `dense` change?
4. How do you align items *inside their cells* (`justify-items` / `align-items`) versus aligning *the whole grid in its container* (`justify-content` / `align-content`) — and why do these names feel familiar?
5. What do `auto-fit` and `minmax()` do, and how does `repeat(auto-fit, minmax(250px, 1fr))` compute a gallery that reflows itself at every width?

---

## Draw the layout: `grid-template-areas`

> **The design in your head is a picture — header on top, sidebar beside content, footer below. Why are you translating it into line arithmetic? Can't you just… draw it?**

You can. This is the holy-grail page layout — the one that took the float era a decade of hacks — built by drawing it:

```css
.page {
  display: grid;
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
  gap: 1rem;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
}
header { grid-area: header; }
aside  { grid-area: sidebar; }
main   { grid-area: main; }
footer { grid-area: footer; }
```

Read the `grid-template-areas` block: each quoted string is a **row**; each word is a **cell**, naming which area owns it. Repeat a name across cells and the area spans them — `header header` means the header covers both columns. The picture in the CSS *is* the layout on screen; then each child just declares which region it is with `grid-area`. Build it right now with placeholder content and honestly assess your reaction — for most people this is the "this is almost cheating" moment of the whole chapter. Rearranging the entire page — sidebar to the right, footer above… anything — means **editing the drawing**, touching zero HTML and zero line numbers. (Chapter 8 uses exactly this trick to restack the page on phones.)

Notes that make it robust: the drawing must be a rectangle-tiling — every named area must itself form a rectangle, every row the same number of cells (the browser rejects the whole template otherwise — check DevTools when a template mysteriously "does nothing"). Track *sizes* still come from `grid-template-columns`/`rows` as before — the drawing only assigns *ownership*. Here, `auto 1fr auto` rows plus `min-height: 100vh` is leaf 4's sticky footer, expressed grid-style: header and footer take their natural height, `main`'s `1fr` row absorbs the rest.

And when a cell should contain *nothing*: a dot.

```css
grid-template-areas:
  "logo   .     login"
  "nav    nav   nav";
```

The `.` is an unnamed, empty cell — deliberate whitespace, drawn as literally as everything else.

---

## The items you don't place: auto-flow

> **Some grids are all structure (the page). Others are a stream of items tiling into structure (the mosaic). For the stream — what order do items land in?**

By default, auto-placement fills **row by row**, left to right, top to bottom — reading order — conjuring implicit rows as needed (leaf 5). `grid-auto-flow: column` rotates the policy: fill column by column, conjuring implicit *columns* instead. And one flag worth a single line: when spanning items leave holes in the tiling (your mosaic's 2×2 feature often strands a gap beside it), `grid-auto-flow: dense` lets later items backfill earlier holes — a tighter wall, with the same caution as flexbox's `order`, since visual order now diverges from DOM/tab order (chapter 3).

---

## Alignment — the names you already know

> **Tracks position boxes, but what about the slack WITHIN a cell when the item is smaller than it? And the slack around the whole grid when the tracks don't fill the container?**

Two levels, and — the payoff of CSS's consistency — **the same property names as flexbox**, same meanings, applied per level:

- **Items inside their cells:** `justify-items` (inline/horizontal) and `align-items` (block/vertical), on the container. Default `stretch` — items fill their cells, which is why you've never noticed this level. Set `justify-items: center; align-items: center` and every item floats centered in its cell. Per-item override: `justify-self` / `align-self` — the `*-items` sets the rule, `*-self` overrides for one, exactly as in flexbox.
- **The grid inside its container:** when all tracks are fixed-size and don't fill the container (e.g. three `200px` columns in a wide box), `justify-content` / `align-content` distribute the leftover — `center`, `space-between`, the whole familiar value set.

The compass that keeps them straight, in grid and flexbox alike: **`justify` = inline axis (row direction), `align` = block axis (column direction); `-items` for children within their slots, `-content` for the whole arrangement within the container, `-self` for one rebel.** One mental model, both layout systems. Don't memorize a table — memorize the compass.

---

## The headline recipe: `auto-fit` + `minmax()`

> **Every grid so far had a hardcoded column count. But a card gallery should show 4 columns on a desktop, 2 on a tablet, 1 on a phone — must you really wait for chapter 8's media queries to say something that obvious?**

No. This is grid's crown jewel, and quite possibly the single most-used grid line in professional work:

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}
```

Read it as a policy: **"as many columns as fit, each at least `250px`, sharing all leftover space equally."** The parts: `minmax(250px, 1fr)` is a track allowed to breathe between a floor and a ceiling — never narrower than 250px, otherwise an equal-share `1fr` (both met last leaf). And `auto-fit` replaces the fixed repeat *count* with "you figure it out."

How the browser computes it — walk one example so it's arithmetic, not magic. Container 800px, gap 1rem (16px):

- Try 3 columns: 2 gaps = 32px, leaving 768px → 256px each. ≥ 250px floor → **fits**.
- Try 4: 3 gaps = 48px, leaving 752px → 188px each. Below the floor → doesn't fit.
- Answer: 3 columns; the `1fr` ceilings stretch each to 256px — no ragged leftover strip.

Now resize: at 1200px the same arithmetic yields 4 columns; at 500px, 1; every width in between, the max that respects the floor — and the `1fr` always divides the remainder so the row is exactly full. Drag your window edge slowly and watch the gallery breathe: columns appear and vanish, cards flex between them, **and you never wrote a breakpoint.** The layout isn't responding to a list of screen sizes you enumerated; it's responding to *available space*, continuously, from one line of policy.

(The sibling keyword, one parenthetical: `auto-fill` keeps empty track slots open when there are more slots than items — so 2 cards in a wide container sit in 2 of, say, 5 phantom columns; `auto-fit` collapses the empty tracks so the real cards stretch across everything. With enough items they're identical; `auto-fit` is what you want ~95% of the time. Swap them in DevTools with 2 items and a wide window to see it once.)

Flag this recipe: it comes back as a named pattern next leaf, and it's so useful that chapter 8 leans on it as a *responsive-design* pattern — when you see it there, it's this exact mechanism, no new ideas. Media queries stay for the layout changes that *aren't* expressible as a space policy.

---

## The mental model to keep

> **Grid placement has a picture language: draw the page in `grid-template-areas` (words own cells, repetition spans, `.` leaves blanks) and let children claim regions by name. Alignment reuses flexbox's vocabulary at two levels — items in cells, grid in container — under one compass: justify = inline, align = block; items/self/content. And `repeat(auto-fit, minmax(floor, 1fr))` turns the column count itself into a policy: as many as fit, never below the floor, always sharing the slack — self-responsive, zero media queries.**

---

## Exercises — show me

The first two go straight into `~/web/` — this is your site's permanent skeleton arriving.

1. **(Q1)** Rebuild your site's main page as the holy-grail scaffold with named areas: header, sidebar (put your nav or an aside there), main, footer — `min-height: 100vh` with `auto 1fr auto` rows so the footer stays glued on short pages. Show me the `grid-template-areas` block and read the drawing aloud, row by row.
2. **(Q1)** Live rearrangement: by editing *only the drawing*, move the sidebar to the right side, then make the footer span only the main column. Show me `git diff` (or the diff in your editor) proving the HTML didn't change.
3. **(Q2)** Add a top row to the scaffold: logo left, login link right, deliberate emptiness between — using a `.` cell. Show me the empty cell in the DevTools overlay.
4. **(Q3)** In your leaf 5 mosaic: show me a hole stranded by a spanning tile, then fix it with `grid-auto-flow: dense`. One sentence on why `dense` deserves the same caution as flexbox's `order`.
5. **(Q4)** A 3×3 grid of small items in a large container: use `justify-items`/`align-items` to center items in their cells, then `justify-content`/`align-content` to center the whole track group in the container. Then recite the compass from memory: what does `justify` always mean? `align`? `-items` vs `-content` vs `-self`?
6. **(Q5)** The gallery, in your site: your card gallery rebuilt as `repeat(auto-fit, minmax(250px, 1fr))`. Drag the window from very wide to very narrow and narrate the column count changing. Then, on paper or out loud: run the 800px computation yourself — how many columns, how wide each, and why not one more?
7. **(Q5)** With only 2 cards and a wide window, swap `auto-fit` ↔ `auto-fill` in DevTools and show me the difference. Which one do you want by default, and what does the other keep alive?
