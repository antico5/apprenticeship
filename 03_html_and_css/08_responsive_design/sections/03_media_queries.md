# Media queries — CSS that asks about the screen first

*Part of Layer 3 — The Web's Materials · Chapter 8: Responsive Design · reading time ~30–45 min · build every example in real files.*

Your page is fluid now — columns flex, images obey, card grids renegotiate themselves. But run last section's final exercise honestly and you found the leftovers: the sidebar that *shrinks* politely on a phone when what it should really do is *move below the content*. The nav row whose five links wrap into an awkward pile at 400px. The three-column footer whose columns get comically narrow before they get sensibly stacked. Fluidity changes *sizes*; these problems need a change of *structure* — at some width, the layout should become a genuinely different arrangement. No amount of `max-width` expresses "below this point, be a different layout."

That's the one job CSS has a dedicated tool for: the **media query** — a way to say *"apply these rules only when the screen matches this condition."* It's the workhorse conditional syntax of responsive layout, it's small, and because you arrive with a fluid foundation, you'll need far fewer of them than the tutorials that lead with breakpoints would have you believe.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is a media query, what does the syntax mean, and what happens to rules inside one when the condition isn't met?
2. How do media queries interact with the cascade — and why does putting a query *above* your base rules silently break it?
3. What does mobile-first look like *in code* — base styles plus `min-width` layers — and when is a `max-width` query still the right call?
4. How do you choose breakpoints: what does "by content, not by device" mean in practice?
5. What's a sensible standard breakpoint scale for your project?
6. Besides width, what else can media queries ask about — orientation, color scheme, motion preference?
7. What is `@supports`, how is it a cousin of `@media`, and what's the "safe baseline first, enhancement inside" discipline it lets you write?

---

## The syntax, and what "conditional" really means

> **You want a rule that applies only when the viewport is at least 768px wide. How do you write that?**

```css
.sidebar {
  /* base styles — always apply */
}

@media (min-width: 768px) {
  .layout {
    display: grid;
    grid-template-columns: 1fr 18rem;
    gap: 2rem;
  }
}
```

Read `@media (min-width: 768px)` as a plain sentence: *"if the viewport is 768px or wider, the rules inside this block exist; otherwise, they don't."* That's the whole semantics. Below 768px, the browser treats everything inside the braces as if you'd never written it — `.layout` is just a normal block element, sections stacking in document flow ([chapter 6](../../06_box_model_and_flow/index.md)'s default, which is exactly the right phone layout). At 768px and above, the grid rules switch on and the sidebar snaps beside the content.

And it's *live*: open a page with this rule in device mode and drag the width handle across 768. The layout restructures the instant you cross the line, both directions, no reload. The browser continuously re-evaluates every query as the viewport changes. (`min-width: 768px` means "768 or more" — the boundary value itself is inside.)

You can combine conditions with `and` — `@media (min-width: 768px) and (max-width: 1023px)` targets only the range between — but hold that thought: the mobile-first structure below makes ranges mostly unnecessary, and needing many of them is a smell.

---

## The cascade gotcha that bites everyone once

> **Media queries and the cascade from chapter 5 — do rules inside a query "beat" rules outside it?**

No — and this misconception produces one of CSS's classic head-scratchers, so let's get bitten in a controlled environment. **A media query adds zero specificity.** When its condition matches, the rules inside compete in the cascade *exactly* as if the `@media` wrapper weren't there. Same specificity rules, same tiebreaker: **last one wins.**

Watch the bitten version. Someone writes their desktop rule in a query at the top of the file, then adds base styles below:

```css
/* ✗ the bitten version */
@media (min-width: 768px) {
  .nav { flex-direction: row; }     /* intended: row on wide screens */
}

.nav {
  display: flex;
  flex-direction: column;           /* intended: stacked base */
}
```

Load this at 1200px wide and the nav is… a column. The query matched! DevTools even shows the rule! But both selectors are plain `.nav` — equal specificity — so the tiebreaker is source order, and `flex-direction: column` comes *later in the file*. It wins at every width; the query's rule is matched, then overridden, every time. In DevTools you'll see it in the styles panel with a strikethrough — matched-but-defeated, exactly like the cascade battles you learned to read in chapter 5. Nothing new is happening; that's the point. The query gates *whether rules exist*, not *how strongly they apply*.

The discipline that makes this bug impossible: **queries come after the base rules they refine.** In practice, structure every stylesheet the same way — base (mobile) styles first, then the `min-width` blocks in ascending order at the end of the file or of each component's chunk. Order tells the story: read top to bottom, the page starts narrow and grows.

---

## Mobile-first, now in code

> **Section 1 sold mobile-first as a mindset. What does it look like as actual stylesheet structure?**

Base styles *are* the phone layout; each `min-width` query *adds* structure as space appears:

```css
/* base = phone: one column, document flow does the work */
.layout { display: block; }
.gallery { display: grid; grid-template-columns: 1fr; gap: 1rem; }

/* tablet and up: gallery gains columns */
@media (min-width: 768px) {
  .gallery { grid-template-columns: repeat(2, 1fr); }
}

/* desktop and up: sidebar joins, gallery widens */
@media (min-width: 1024px) {
  .layout { display: grid; grid-template-columns: 1fr 18rem; gap: 2rem; }
  .gallery { grid-template-columns: repeat(3, 1fr); }
}
```

Notice what the base layer costs: almost nothing. A phone layout is mostly *document flow* — block elements stacking — which the browser gives you for free and which cannot "break." Each query then layers *up*: at 768 the gallery gains a column, at 1024 the sidebar arrives. Layers accumulate — at 1200px wide, base + 768 block + 1024 block all apply, later ones refining earlier ones, which is the cascade working *for* you now that the ordering discipline is in place.

Contrast the desktop-first shape — base styles describe the widest layout, then `max-width` queries subtract: un-grid this, re-stack that, shrink the other. Every query is written in *negations of the base*, so the base can never change safely again; this is the override rot section 1 predicted, now visible at the code level. Same page, two structures — one accumulates, one cancels.

Is `max-width` therefore banned? No — it keeps one honest niche: the **one-off exception**, where the natural phrasing is "only when small." *Hide this decorative flourish below 640px* is one `max-width` rule; expressing it mobile-first would mean hiding in the base and un-hiding in a query — two rules to say one thing. Rule of thumb: **structure flows `min-width`, exceptions may use `max-width`.** If `max-width` queries start carrying your layout, you've drifted desktop-first.

One line of foreshadowing, redeemable in Layer 5: Tailwind's responsive prefixes — `md:flex-row` and friends — are *exactly* these mobile-first `min-width` queries, generated for you; when you meet them, you'll already know precisely what they compile to.

---

## Choosing breakpoints: content, not devices

> **768? 1024? Where do these numbers come from — and should you be looking up this year's iPhone widths?**

Emphatically not, and here's the reasoning. There is no longer any such thing as "the phone width" or "the tablet width" — devices form a continuum from ~320px folding phones to ultrawide monitors, with new sizes shipping monthly. A breakpoint list built from device names is obsolete on arrival and misses every in-between size anyway.

The professional method inverts the question: **let your content choose.** In device-mode Responsive, drag slowly from narrow to wide and watch *your* page like a hawk. Somewhere, something goes wrong — the nav's links crowd, the sidebar-less text column starts feeling like a prairie, the two-column gallery's cards get gawky-wide. *The width where your design stops working is your breakpoint.* Maybe that's 700px; maybe 812. It's a property of your design, not of Apple's product line. This is why the numbers in every codebase differ slightly — and why that's fine.

That said, designs built from readable text columns and card grids tend to strain at similar zones, so the industry has conventional ballparks: **~640** (a bit bigger than phones), **~768** (portrait-tablet territory), **~1024** (landscape-tablet/laptop). Treat them as *defaults you're allowed to overrule by dragging*, never as laws. Two related sanities: breakpoints in a codebase should be **few** (each one multiplies your testing surface — two or three cover almost any page when the foundation is fluid), and **shared** (every component breaking at its own bespoke width makes the page twitch through a staircase of micro-reflows as you drag; agree on a scale and reuse it).

For your `~/web/` project, adopt this and write it as a comment at the top of your stylesheet:

```css
/* Breakpoint scale — mobile-first:
   base           = phones           (~320–767px)
   min-width 768  = tablets and up
   min-width 1024 = desktops and up
*/
```

Three regimes, two queries. If dragging reveals *your* content breaking at 700 rather than 768, change the number — the scale serves the content.

---

## The other questions a query can ask

> **Width is the headline act. What else can CSS interrogate about the visitor's context?**

Three are worth knowing now, one paragraph each — the first is a convenience, the last two are how CSS respects *people's stated preferences*, which by now you'll recognize as a running theme.

**`@media (orientation: landscape)`** matches when the viewport is wider than tall. Occasionally right (a fullscreen gallery, a game-like layout), but width queries usually express the real intent better — a landscape phone and a portrait monitor are both "landscape" yet nothing alike. Know it exists; reach for it rarely.

**`@media (prefers-color-scheme: dark)`** matches when the visitor's OS is set to dark mode — the rules inside restyle your page to match, no JavaScript, no toggle button, just CSS listening to a system setting. Doing dark mode *well* means swapping a whole palette in one move, and the tool for that is custom properties — [chapter 9](../../09_styling_and_polish/index.md)'s territory, where this query gets its full treatment. For now: try a crude version (invert your background and text colors inside the query, flip your OS theme, watch the page follow) and file the real technique under "next chapter."

**`@media (prefers-reduced-motion: reduce)`** matches when the visitor has asked the OS to minimize animation — a real accessibility setting used by people for whom motion causes vertigo, nausea, or distraction. The professional contract: when chapter 9 teaches transitions and animations, they ship wrapped in respect for this query (heavy motion off or toned down when it matches). You don't have animations yet; you now have the obligation waiting for them.

And one line for completeness: `@media print` styles the page for paper — hide the nav, black text on white — and is all most sites ever need for printability.

---

## Asking the browser what it knows: `@supports`

> **`@media` asks about the screen. Is there an at-rule that asks whether the browser understands a CSS feature at all?**

There is, and it's `@media`'s close cousin: **`@supports`**, an at-rule whose condition tests a *property/value pair* instead of a viewport dimension. `@supports (display: grid) { … }` reads *"if this browser understands `display: grid`, the rules inside exist."* Exactly the conditional-existence semantics you just learned — the braces' contents apply only when the test passes — pointed at feature support rather than screen width. There's a negated form too, `@supports not (…) { … }`, for *"only when the browser does **not** understand this,"* which is how you write the fallback for the have-nots.

This is the tool for **graceful degradation** when you adopt a feature that isn't safe everywhere yet. It's the runtime companion to the [Reading the docs](../../01_web_and_browser/sections/06_reading_the_docs.md) habit from chapter 1: caniuse and the Baseline badge tell you *before* you write the code whether a feature is safe; `@supports` lets the *page itself* run the same check *at load time* and adapt. When your sixty-second check comes back "newly available, not yet widely" and you still want the feature, `@supports` is how you ship it without abandoning the browsers that lack it.

The philosophy is the exact inverse of the cascade gotcha above, and worth stating plainly: **write the safe baseline first, then layer the enhancement inside `@supports`.** The base rules hand every browser a correct-if-plainer layout; the `@supports` block upgrades only the ones that can do better. Named in one line, that's **progressive enhancement** — start from a floor everyone can stand on, add height only where the ground bears it — the same accumulate-don't-cancel discipline as mobile-first `min-width`, aimed at capability instead of width.

Honest scope, so you don't over-reach for it: because you're building on **Baseline widely-available** features — grid, flexbox, custom properties, all long since safe — you will *rarely need to write* `@supports` yourself. Its real value to you now is **recognition**: you *will* meet it in existing codebases wrapping some enhancement in a support test, and you must read it correctly at a glance — a gate on *capability*, not on screen size. The day you reach for a genuinely bleeding-edge property, you'll already know the shape the fallback takes.

---

## The build: your site restructures

> **Enough demos. What does your actual site do with all this?**

Take the breakage list from last section's final exercise and spend it. Restructure `~/web/` mobile-first at your two breakpoints — the shape will be some version of: base = everything stacked in flow, nav wraps or stacks, gallery single-column; **768** = gallery to two columns, nav to a proper row, spacing opens up; **1024** = full desktop structure (sidebar beside content if you have one — or any layer-up you design), gallery to three columns, larger type on the hero if it wants it. Queries after base rules, ascending order, scale comment at the top. Then the proof, which is the next section's whole subject in miniature: one slow drag from 360 to 1280 with nothing broken *at any point in between* — the fluid foundation carrying every width, the two queries firing their structural changes cleanly at the lines you drew.

---

## The mental model to keep

> **Media queries are conditional existence, not extra strength.** A query is a gate: when the condition matches, the rules inside join the cascade as ordinary rules — same specificity, same last-wins — and when it doesn't, they vanish. So you write the page mobile-first: base styles are the narrow layout (nearly free, courtesy of document flow), and a small set of shared, content-chosen `min-width` breakpoints layer structure upward as space appears. Fluidity handles the sizes; queries handle the *structure*; a handful of preference queries let the page respect the visitor's world beyond the viewport; and `@supports` lets you adopt a newer feature safely — write the baseline first, layer the enhancement on top.

---

## Exercises — show me

Each maps to a question from the top. Everything happens in `~/web/`; demonstrate in device-mode Responsive with the width readout visible.

1. **(Q1)** Show me one media query in your stylesheet and read it aloud as a sentence. Then drag across its boundary both ways and show the restructure happening live. What is true of the rules inside it at 500px wide?
2. **(Q2)** Reproduce the bitten version deliberately: copy one of your queries *above* its base rules in a scratch file, show me the symptom in the browser, then show me the defeated rule's strikethrough in the DevTools styles panel. Explain the fix in one sentence — and the file-ordering discipline that prevents the whole bug class.
3. **(Q3)** Walk me through your stylesheet's structure top to bottom: base = phone, then each `min-width` block and what it *adds*. Point out one place where a `max-width` one-off would be the honest choice (or where you used one), and say why it doesn't make the file desktop-first.
4. **(Q4, Q5)** Show me the breakpoint scale comment in your stylesheet. Then justify one of the two numbers *by content*: drag to the width where the base design actually strains and show me what strains. If your number differs from 768/1024, even better — tell me why.
5. **(Q6)** Pick one preference query and demo it: the crude dark-mode swap driven by your OS theme toggle, or explain in two sentences what `prefers-reduced-motion` promises and who it serves. One line: what's a print stylesheet?
6. **(Q1–Q5, the build)** The full pass: your site, one slow drag from ~360 to ~1280. I want to see the two structural shifts fire cleanly at your breakpoints, and *nothing broken at any width in between*. Narrate as you drag: what's fluid, what's a query, and which chapter gave you each tool.
7. **(Q7)** Find or write one `@supports` block and read its condition aloud as a sentence. Tell me how it differs from a `@media` query, and what "safe baseline first, enhancement inside" buys you — name the philosophy. One line: given you're building on Baseline-stable features, why does *recognizing* `@supports` matter more for you right now than writing it?
