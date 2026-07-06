# Grid patterns, and choosing — which tool, when

*Part of Layer 3 — The Web's Materials · Chapter 7: Modern Layout — Flexbox & Grid · reading time ~25–40 min · build every example in real files.*

You now own two complete layout systems — which creates the chapter's last problem: every layout task now has *two plausible answers*, and a developer who shrugs "either works" writes worse CSS than one who can say *why this one, here*. This leaf settles the choice. It gives you the real decision question (better than the 1D/2D slogan), shows that the deepest answer is *both at once* — grid and flexbox compose, and every professional page is a composition — then closes the chapter with the grid-side pattern set, an honest FAQ, and the whole modern-layout toolkit on one table.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. What does "flexbox is 1D, grid is 2D" actually mean in practice — and where does the slogan mislead?
2. What's the better decision question — content-drives-layout vs layout-drives-content — and how does it resolve real cases?
3. How do you tell "rows of columns" apart from a true grid?
4. How do the two systems *compose* on a real page — and what does grid-outside, flex-inside look like in code?
5. What are the five grid-side patterns that, with leaf 4's seven, complete your daily toolkit?
6. The FAQ: can flexbox do 2D layouts with wrap? Is grid overkill for a navbar?

---

## The slogan, and the better question

> **"Flexbox is one-dimensional, grid is two-dimensional." True — but you're staring at a card row wondering which dimension it is. What's the version of the rule that actually decides?**

The slogan is correct as far as it goes: flexbox arranges along a single line (that may wrap), grid coordinates rows and columns simultaneously. But it stalls on real cases, because plenty of layouts *could* be described either way. Here's the question that actually decides:

> **Does the CONTENT drive the layout, or does the LAYOUT drive the content?**

- **Content drives → flexbox.** You have some items — however many, whatever size — and you want them arranged along a line, negotiating space among themselves: sizes push outward, the layout *emerges* from what's there. A navbar doesn't have "columns"; it has *things on a line*, and adding a link just makes the line longer. Tag lists, button groups, media objects — the content is in charge.
- **Layout drives → grid.** The structure exists *before* the content, in your head or the designer's mockup: "header up top, 250px sidebar, main, footer" is true no matter what ends up inside each region. You define the skeleton; content fills the slots and the slots hold their agreement. Page scaffolds, dashboards, galleries, form label/field alignment — the structure is in charge.

The litmus test for the borderline cases: **do items in different rows need to line up with each other?** If row two's edges must agree with row one's — columns in the real sense — that agreement *is* a structure, and only grid can promise it. If each row is welcome to make its own decisions (a wrapped tag list, where lines just pack what fits), it's rows-of-content, and flexbox's wrap is exactly right. "Rows of columns" that must stay columns → grid. Rows that are merely rows → flex.

---

## The real answer: they compose

> **The interview question is "flexbox or grid?" The professional answer is usually "both — at different levels of the same page." What does that look like?**

Layout decisions are *local*. You choose per container, not per page — and the two systems nest freely, because a grid area is just a box, and any box can be a flex container. The canonical composition, which you'll now build: **grid for the page scaffold, flexbox inside each region.**

You have almost all of it in `~/web/` already. The scaffold from leaf 6:

```css
.page {
  display: grid;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}
```

And *inside* the header region — which the grid sizes and positions, but whose innards are a line of content — leaf 4's navbar, verbatim:

```css
header {
  grid-area: header;          /* grid decides where the header IS   */
  display: flex;              /* flex decides what happens INSIDE   */
  align-items: center;
  gap: 1.5rem;
}
header .logout { margin-left: auto; }
```

Wire this up in your site now — this exact pairing, `grid-area` and `display: flex` on the same element, is the sentence to internalize. Zoom the page out in your head: grid drawing the skeleton; inside the header, flex lining up the nav; inside main, an auto-fit gallery (grid again); inside each card, maybe a media object (flex again). Four layout decisions, each made locally by asking the same question — *who's driving, content or layout?* — at that level. That's not a workaround; that's the design working as intended.

---

## The grid-side pattern set

Leaf 4 gave you seven flexbox recipes. Here are the five grid-side companions — two are consolidations of builds you already own, three are new. Build all five; together the twelve are your complete daily toolkit.

**1. The page scaffold** *(leaf 6, now canonical)*: `grid-template-areas` + `auto 1fr auto` rows + `min-height: 100vh`. Layout drives — the drawing is the page. Sticky footer included.

**2. The card gallery** *(leaf 6's crown jewel, now canonical)*: `repeat(auto-fit, minmax(250px, 1fr))` + `gap`. The column count is policy, not a number; self-responsive with zero media queries.

**3. The form layout.** Chapter 4's forms, grown up: labels right-aligned in a column exactly as wide as the longest label, fields lined up and filling the rest — *every row agreeing*, which is the litmus test naming grid:

```css
form {
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 0.75rem 1rem;
  align-items: center;
}
form button { grid-column: 2; justify-self: start; }
```

`auto` sizes the label column to its content — the longest label sets the width, every other row inherits the agreement. No fixed guess, no drift as labels change. The button skips the label column and sits with the fields. (Flexbox per-row would leave each row guessing at its own label width — cross-row agreement is exactly what it can't promise.)

**4. The image + text split.** The alternating "picture beside paragraph" section of every landing page:

```css
.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  align-items: center;
}
.split.flipped img { order: 2; }   /* alternate sides; purely visual, a11y check applies */
```

Two equal tracks, contents vertically centered against each other regardless of which is taller. `2fr 1fr` reweights it the day the design says "more text than image."

**5. Footer link columns.** The classic site footer — four labeled columns of links on desktop, gracefully fewer when narrow — is just pattern 2 wearing a suit: `repeat(auto-fit, minmax(150px, 1fr))` on the footer's inner container, each column a `<nav>` or list. Build it into your scaffold's footer area: grid area outside, grid inside — composition isn't only grid-then-flex.

---

## The honest FAQ

> **Can flexbox do 2D layouts with `flex-wrap`?** Sort of — and the "sort of" is the lesson. Wrapped flex looks two-dimensional, but each line packs and distributes *independently*: nothing above agrees with anything below, so "columns" hold only while every item is identical. One longer word, one `flex: 1` stretch on a ragged last line (the infamous too-wide final card), and the illusion collapses. That's not flexbox being broken — it's flexbox faithfully doing content-driven lines when you wanted a structure. Wrap for *flow* (tags, pills), grid for *lattice*. If you're fighting wrapped flex to make things line up, you've discovered you wanted grid.

> **Equal-height cards line up the *boxes* — but inside them, one card's two-line title pushes its button out of step with its neighbors'. Can the *internals* line up across siblings?** Not with anything so far: each card lays out its own innards independently, so titles sit at different heights and buttons drift — the one thing the equal-cards recipes can't promise. The modern answer is **subgrid**: give the gallery rows for the cards' *pieces*, and let each card — itself a grid spanning those rows — share the parent's tracks instead of inventing its own: `.card { display: grid; grid-row: span 3; grid-template-rows: subgrid; }`. Now every title shares one row and every button shares another, across all siblings. It's Baseline-available in current browsers; for now, keep it at read-level — recognize the misaligned-internals symptom, know its name — and reach for it the day that pain actually bites on a real design. (Curious? It's a three-line experiment on your gallery.)

> **Is grid overkill for a navbar?** Yes. It *works* — `grid-auto-flow: column` and friends — but you'd be defining structure for what is just things-on-a-line, and simple content edits start requiring template edits. `display: flex; align-items: center; gap` says exactly what a navbar means. Overkill isn't about performance; it's about reaching for the tool whose *premise* matches the problem.

> **Is one of them "newer/better" — should grid replace flexbox?** No. They shipped for different premises and the platform intends them to coexist and compose. A grid-for-everything codebase is as much a smell as a flex-for-everything one.

---

## The mental model to keep

> **One question, asked per container: who's driving — content (flexbox: things on a line, negotiating) or layout (grid: a structure content fills)? Litmus: must rows agree with each other? Then it's structure. And the systems compose — grid scaffolds, flex fills — so "which one?" is a local decision you'll make five times on one page, correctly, in seconds.**

The complete modern-layout toolkit, one table — twelve recipes, two tools, every layout you'll build for years:

| You need | Tool | The one-liner |
|---|---|---|
| Navbar (logo, links, one pushed away) | flex | `display: flex; align-items: center; gap` + `margin-left: auto` |
| Center anything (modal, hero) | flex | `justify-content: center; align-items: center` + room |
| Equal cards in a fixed row | flex | `flex: 1` on children (heights: free, via `stretch`) |
| Media object (avatar + text) | flex | `flex: none` beside `flex: 1; min-width: 0` |
| Sticky footer, one column | flex | `body` column, `min-height: 100vh`, `main { flex: 1 }` |
| Form row (input + button) | flex | input `flex: 1`, button `flex: none` |
| Wrapping tag/pill list | flex | `flex-wrap: wrap; gap` |
| Page scaffold (holy grail) | grid | `grid-template-areas` + `auto 1fr auto` + `100vh` |
| Self-responsive gallery | grid | `repeat(auto-fit, minmax(250px, 1fr))` |
| Form label/field alignment | grid | `grid-template-columns: auto 1fr` |
| Image + text split | grid | `grid-template-columns: 1fr 1fr; align-items: center` |
| Footer link columns | grid | `repeat(auto-fit, minmax(150px, 1fr))` |

Chapter 8 takes exactly this toolkit and asks the next question: what happens on a phone?

---

## Exercises — show me

The finale: by the end of these, your `~/web/` site's entire layout is modern, and you can defend every choice.

1. **(Q4)** Build the canonical composition in your site: grid scaffold (named areas, sticky footer via `auto 1fr auto` + `100vh`) with the flex navbar *inside* the grid's header area — `grid-area` and `display: flex` on the same element. Walk me through it in DevTools: click the `grid` badge on the page, then the `flex` badge on the header, and say which tool is deciding what at each level.
2. **(Q5)** Complete the site: auto-fit card gallery in `main`, a grid form (labels `auto`, fields `1fr`) on the contact page, an image+text split section somewhere, footer link columns in the footer area. Four patterns, live, in one site.
3. **(Q3, Q6)** Demonstrate the fragile-2D trap: rebuild your card gallery with `flex-wrap: wrap` and `flex: 1` children, and break it — show me the too-wide card on a ragged last line, and columns disagreeing between rows. One sentence: what did flexbox faithfully do, and what did you actually want? Then delete it and keep the grid version.
4. **(Q1, Q2)** Rapid-fire, out loud, with the *reason* (content-drives or layout-drives, plus the litmus test where it applies): a breadcrumb trail; a pricing page with three tiers whose buttons must align at the same height; a chat message (avatar + bubble); a photo mosaic; a pagination control; a dashboard of stat panels.
5. **(Q6)** Answer both FAQ questions from memory, in your own words — including *why* wrapped flex columns collapse, and what "overkill" actually means in the navbar case.
6. **(all)** The chapter's bookend: put leaf 1's three museum pieces side by side with today's site. Two minutes, your own words: what changed between those files and these — in the tools, and in how you think about layout?
