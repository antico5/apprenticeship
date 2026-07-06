# Position & stacking — breaking out of the flow, on purpose

*Part of Layer 3 — The Web's Materials · Chapter 6: The Box Model & Flow · reading time ~35–50 min · build every example in real files.*

Everything so far has lived inside normal flow: boxes take their turn, stack and wrap, push each other around politely. But look at real interfaces and you'll spot elements that clearly *aren't* taking turns: the notification badge sitting on the corner of an icon, the header that stays glued to the top while the page scrolls beneath it, the dialog floating above everything. Those elements have left the flow — deliberately, surgically, one at a time — using the `position` property. This lesson gives you the five values of `position`, the two patterns you'll build over and over (the badge and the pinned bar), and just enough `z-index` to know who ends up on top. It also draws the professional line: position is a scalpel for *exceptions*, not a system for layouts — a distinction that separates clean CSS from the haunted kind.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does `position: static` mean, and why do `top`/`left`/`right`/`bottom` do nothing until you change it?
2. What does `position: relative` do to an element — and what is its quiet second job that has nothing to do with moving anything?
3. What does `position: absolute` remove an element from, and — the crucial question — positioned *against what*? How does the badge-on-a-card pattern work?
4. How does `position: fixed` differ from absolute, and what does the classic fixed header cost you (and how do you pay it)?
5. What does `position: sticky` do that neither relative nor fixed can, and what's the one gotcha that silently kills it?
6. When two boxes overlap, who wins by default — and what does `z-index` need before it will work at all?
7. Why can a `z-index: 9999` still lose to a `z-index: 10`? (Stacking contexts, the trap.)
8. When is `position` the right tool, and when is it the wrong one wearing a convincing disguise?
9. Why does `top: 50%; left: 50%` land an absolute element off-center, and how does `transform: translate(-50%, -50%)` fix it — measuring against *what*, exactly?

---

## `static` — the name of the default

> **You've never written `position` in your life, yet every element has a value for it. What have they all been this whole time?**

`position: static` — which simply means *"positioned by normal flow."* The stack-and-wrap world of the last three lessons *is* static positioning. Nothing new to learn except the name, but the name matters for one practical reason: the offset properties — `top`, `right`, `bottom`, `left` — **do nothing on a static element**. You can write `top: 50px` on a plain paragraph all day; the browser ignores it without a word (check the Styles pane — chapter 5 taught you it shows ineffective declarations). Those four properties only wake up when `position` is something other than static. Elements that have any other value are called **positioned** elements — remember that word, the whole lesson pivots on it.

---

## `relative` — the nudge, and the superpower

> **So what's the gentlest way out of static — and why do professionals reach for `relative` constantly while almost never nudging anything?**

`position: relative` does something delightfully modest: the element is laid out by normal flow exactly as always — same slot, same size, neighbors unmoved — and *then* rendered shifted by whatever offsets you give, **while its original slot stays reserved**:

```css
.nudged {
  position: relative;
  top: 10px;      /* push 10px DOWN from where it would have been */
  left: 20px;     /* push 20px RIGHT from where it would have been */
}
```

Read the offsets carefully — they name the edge you push *from*: `top: 10px` pushes away from the top, i.e. downward. Try it in `~/web/box-lab.html` on a box in a stack: the box slides down-right, overlapping whatever's there… and the gap where it *used to be* remains, a reserved parking spot the neighbors refuse to fill. The flow still thinks the element is home; only the paint moved. That's the whole nudge story, and honestly, nudging is rare — a pixel adjustment on an icon, the odd optical correction.

The real reason `relative` appears in every stylesheet on earth is its second job, and it's invisible: **a relatively positioned element becomes a *positioned* element** — with zero visual change if you set no offsets. Why would anyone want a positioned element that hasn't moved? Because positioned elements can serve as the **anchor** that absolutely positioned children measure from. `position: relative` with no offsets is CSS for *"I declare this box a reference point."* Hold that thought for exactly one section.

---

## `absolute` — out of the flow, and the anchor question

> **The notification badge on a bell icon. The "NEW" ribbon on a product card. These sit ON another element, at exact coordinates, taking no space of their own. What positioning does that?**

`position: absolute` — the full departure. An absolutely positioned element is **removed from normal flow entirely**: it takes up no space, reserves no slot, and its former neighbors close ranks as if it never existed (flow-wise, it's like `display: none` — except the element still renders, floating free). Then the offsets place it at exact coordinates.

Coordinates measured from *where*? This is the question that makes or breaks absolute positioning, and here is the rule, worth memorizing verbatim:

> **An absolute element is positioned against its nearest *positioned* ancestor. If no ancestor is positioned, it falls all the way back to the page itself.**

There's the payoff of the last section. That's why `position: relative` (no offsets) is everywhere: it's how you *choose* the anchor. And that's why the badge pattern is always a two-element dance. Build it, step by step — this one goes on your real site, on whatever card-like thing your `~/web/` pages have grown:

**Step 1 — the pieces, in flow.** A card, with a badge inside it as an ordinary child:

```html
<article class="card">
  <span class="badge">NEW</span>
  <h3>Some product</h3>
  <p>Description text…</p>
</article>
```

Right now the badge sits in the flow like any inline box. Fine, but not a badge.

**Step 2 — release the badge.** Take it out of the flow and give it coordinates:

```css
.badge {
  position: absolute;
  top: -10px;
  right: -10px;
  background: crimson;
  color: white;
  padding: 4px 8px;
}
```

Reload — and it's *wrong* in the most instructive way possible: the badge has flown to the top-right of the entire **page**. Of course it has: it went looking for a positioned ancestor, found none (everything is static), and anchored to the page. Scroll and resize and watch it cling to the wrong thing. This is the mistake everyone makes once; make yours on purpose.

**Step 3 — declare the anchor.** One line on the card:

```css
.card {
  position: relative;   /* no offsets — just "measure from ME" */
}
```

Reload: the badge snaps to the card's top-right corner, hanging slightly off the edge (the negative offsets push it *outward* — a classic badge look). Resize the window, move the card anywhere in the layout: the badge rides along, because its coordinates are relative to the card. Notice also that the card's text neither knows nor cares the badge exists — no slot, no gap, no reflow. Out of flow means out of flow.

That pair — **`relative` parent, `absolute` child** — is the single most-used positioning pattern in CSS: badges, close buttons in a dialog's corner, captions over images, icons inside search inputs, dropdown menus hanging from nav items. Learn the dance once; ship it forever. (One more trick for the toolkit: give an absolute child `top: 0; right: 0; bottom: 0; left: 0` and it *stretches* to cover its anchor edge-to-edge — the standard overlay-over-an-image move. Offsets can size, not just place.)

---

## `transform: translate` — the exact-centering companion

> **You want a label dead-center over that overlay. So you reach for `top: 50%; left: 50%` on the absolute child — and it lands *wrong*, hanging down and to the right of center. Why, and what finishes the job?**

Because `top: 50%; left: 50%` positions the element's **top-left corner** at the anchor's center — not the element's own center. The box hangs off that point by half its own width and height, so anything bigger than a dot looks visibly off. You'd need to pull it back up and left by exactly half its *own* size — but you don't always know that size (the text length, the font). The clean fix is a static `transform`:

```css
.centered {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);   /* pull back by half of MY OWN size */
}
```

`translate` shifts an element from where it would otherwise sit — here, `-50%` left and `-50%` up. The crucial subtlety, and the reason this trick works at all: **percentages in `translate` are measured against the element *itself*, not its parent** — unlike the `top`/`left` percentages a line above, which measure against the containing block, and unlike `width`/`padding` percentages, which measure against the parent. So `translate(-50%, -50%)` means "shift me left by half of *my* width and up by half of *my* height," and it does that whatever my size turns out to be. Corner goes to the center, then the element yanks itself back by half of itself — and now it's genuinely centered, at any size, with two lines you'll use for the rest of your career.

Upgrade the overlay you just built to see it: take that absolute child stretched edge-to-edge over the card image, drop a `<span>SOLD OUT</span>` inside it, and center *that span* with the `top/left/transform` trio. Resize the card, change the label's text from `SOLD OUT` to `TEMPORARILY UNAVAILABLE` — it stays dead-center through all of it, because it's always pulling back by half of whatever it currently is. That's the move behind centered captions, modal dialogs, and "drop files here" prompts everywhere.

One horizon line, because `translate` is only transform's doorway: the same `transform` property also does `scale()` (grow/shrink) and `rotate()` (spin), and these don't disturb the flow — neighbors don't move, exactly like a nudge. That property is the foundation the whole animation story is built on: [chapter 9](../../09_styling_and_polish/index.md) takes `transform` and puts it in motion.

---

## `fixed` — pinned to the glass

> **A header that stays visible while the user scrolls a long page — nailed to the screen itself, not to any part of the document. What anchors to the *screen*?**

`position: fixed` — absolute's sibling with one profound difference: it ignores ancestors entirely and anchors to the **viewport**, the browser window's glass. Scrolling moves the document under it; the fixed element doesn't budge. Like absolute, it's fully removed from the flow.

The canonical use is the classic fixed header, and it's your next build — on your real site:

```css
.site-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background: white;
  border-bottom: 1px solid #ddd;
}
```

Reload and scroll: the header floats above the page, permanently in reach. Beautiful — and *look closely at the top of your content.* Your first heading is missing, hiding **underneath** the header. This is not a bug in your CSS; it's the direct consequence of what you just did: out of the flow means the header reserves no space, so the document starts at the very top of the window, right under your floating bar. Every fixed header ever shipped has this cost, and the standard payment is to hand the space back yourself:

```css
body {
  padding-top: 64px;   /* ≈ the header's height */
}
```

Now the content starts below the glass bar and everything reads. (Yes, it's slightly grubby — a magic number that must roughly track the header's height, one more small tax that modern tooling will later help with. For now, know the deal: **fixed element + compensating padding** travel together, always.)

---

## `sticky` — flows, then pins

> **A section heading that scrolls normally with the page — until it reaches the top, where it stops and stays while its section scrolls past. Relative can't pin; fixed can't flow. What does both?**

`position: sticky` — the hybrid, and genuinely clever. A sticky element behaves as if static, keeping its normal place in the flow… until scrolling would carry it past the threshold you set, at which point it **pins** there:

```css
.section-title {
  position: sticky;
  top: 0;
  background: white;   /* so scrolling text doesn't show through */
}
```

`top: 0` reads as: *"once my top edge hits the top of the view, stick."* Try it on the `<h2>`s of a long page in your lab file (make the page genuinely long): each heading scrolls up normally, docks at the top, holds while its own section scrolls beneath it, and then — the elegant part — gets *pushed off* by the next section's heading arriving. Sticky elements never leave their parent: they pin only while their containing section is on screen. It's the effect behind stuck table headers, alphabet dividers in contact lists, and date separators in chat apps — pre-sticky, this took JavaScript and tears.

One gotcha, one line, because it will bite you someday and the symptom is bafflingly quiet: **if any ancestor has `overflow: hidden` (or `auto`/`scroll`), sticky can silently stop working** — the element just scrolls like nothing was set. When sticky "does nothing," go ancestor-hunting for overflow before doubting your syntax.

---

## `z-index` — who's on top

> **Position lets boxes overlap — badges over cards, headers over content. The moment things overlap, someone's on top. Who decides?**

By default, **source order**: when boxes overlap, the one later in the HTML paints on top, and positioned elements beat non-positioned ones. Scroll your fixed-header page and you may have already caught it looking wrong — images or cards sliding *over* your header, because they come later in the document.

`z-index` is the override: higher number paints on top.

```css
.site-header {
  position: fixed;
  top: 0;
  z-index: 10;
}
```

Two rules cover ninety percent of professional z-index use:

1. **`z-index` only works on positioned elements.** On a static element it's ignored, silently — the eternal "z-index does nothing!" bug. (Sound familiar? Same trap as `top`/`left`. Position first, then stack.)
2. **Use small, spaced numbers** — 1, 10, 100 — not the `z-index: 999999` arms race you'll see in panicked Stack Overflow answers. If you need six digits to win, you haven't understood who you're fighting. Which brings us to the trap.

> **The trap: your dropdown has `z-index: 9999`. A plain sidebar with `z-index: 10` still covers it. How is 9999 losing to 10?**

Because z-index isn't one global competition. Under conditions you'll refine later — the everyday one being *a positioned element that has any z-index* — an element becomes a **stacking context**: a sealed group, like a layer folder in a design tool. Everything inside it stacks together as a unit, and **no child, whatever its number, can escape above or below where the group itself sits.** The parent's z-index caps its children.

One worked example so you recognize the crime scene:

```html
<div class="card-a">  <!-- position: relative; z-index: 1  -->
  <div class="menu">  <!-- position: absolute; z-index: 9999 -->
</div>
<div class="card-b">  <!-- position: relative; z-index: 2  -->
```

The menu's 9999 is enormous — *inside card A's folder*. But the page is comparing folders: card A (1) versus card B (2), and B wins. The menu, trapped in a folder pinned beneath B, renders under it; its 9999 never entered the fight. The fix is never a bigger number on the menu — it's raising *card A's* z-index, or not giving A a stacking context in the first place. Build this one in the lab file and stare at it; ten minutes now buys back hours later, because this bug in the wild looks exactly like the browser ignoring you. (Stacking contexts have more triggers and depth — file the concept, not the spec. What you keep: **when a huge z-index loses, stop raising it and go find whose folder you're sealed inside.** DevTools' Elements panel and your x-ray habits will get you there.)

---

## The right tool — and the convincing impostor

> **`position: absolute` places anything at exact coordinates. So… why not build the whole page with it? Header at top: 0, sidebar at left: 0, content at left: 240px — pixel-perfect control, no?**

It's been tried — a whole generation of tools generated exactly that — and it produces the most brittle pages ever shipped. Everything this chapter taught you about flow is *load-bearing*: flow is what makes content that grows push the page along with it. Absolutely positioned elements don't push anything — nothing reflows around them — so a page built on coordinates shatters the moment anything real happens: longer text, a different screen, a user's larger font. You'd be rebuilding, by hand, everything flow does for free — badly.

So here's the professional line. **Position is for exceptions** — the handful of elements whose job is to defy the document: badges and ribbons (relative+absolute), overlays and dialogs, pinned bars (fixed, sticky), tooltips and dropdowns. Notice the shape of every one: a small thing, floating over or pinned beside *a page that still works without it*. **Layout — the arrangement of the page itself** — belongs to layout systems: flow, which you now genuinely understand… and the tools built to fix its gaps, which are one chapter away. Columns, navbars-with-space-between, card grids, vertical centering at last: that's [chapter 7](../../07_flexbox_and_grid/index.md), and you've now earned — the hard, honest way — every pain it exists to relieve.

---

## The mental model to keep

> **Every element starts `static` — placed by flow, offsets ignored. `relative` nudges the paint while the slot stays reserved — and, offsets or not, declares the element an *anchor*. `absolute` leaves the flow and positions against the nearest positioned ancestor (hence the relative-parent/absolute-child dance behind every badge and overlay). `fixed` anchors to the viewport glass and makes you pay the reclaimed space back in body padding. `sticky` flows until it hits its threshold, then pins — unless an overflowing ancestor silently forbids it.** Overlap is settled by source order until `z-index` (positioned elements only) overrides it — but a stacking context seals its children, so a losing 9999 means *find the folder*, not raise the number. Position is the scalpel for exceptions; the page itself belongs to layout.

---

## Exercises — show me

Do these in `~/web/` — the badge and the fixed header go on your **real site** and stay there. Narrate the anchoring as you go; that's the skill being tested.

1. **(Q1, Q2)** In the lab file: put `top: 40px` on a static box and show me that nothing happens (and where DevTools admits it). Switch it to `relative` and show me the nudge — *and* the reserved gap where the element used to be. Then tell me the second reason to write `position: relative`, the one that moves nothing.
2. **(Q3)** Build the badge-on-a-card on your site — including the instructive mistake: show me the badge anchored to the page first, explain in one sentence *why* it flew there, then fix it with one line on the card. Resize the window to prove the badge rides with its card.
3. **(Q3)** The stretch trick: put an absolute child with all four offsets at `0` inside a relative parent and show me it covering the parent edge-to-edge. Name one real UI thing you'd build with this.
4. **(Q4)** Give your site the classic fixed header: pin it, then show me the content hiding underneath it and explain why the flow left no room. Pay the debt with body padding and show the fix. This one's a keeper.
5. **(Q5)** In a long lab page, make section headings sticky and demo the full life cycle: scrolling free, docking, holding, being pushed off by the next one. Then, in one sentence, what ancestor property would silently kill this — and what's your first move when sticky "does nothing"?
6. **(Q6)** Scroll content under your fixed header *before* giving it a z-index and show me anything that slides over it (arrange one if needed). Fix it, then tell me the two rules: what z-index requires, and why 10 beats 9999 as a house style.
7. **(Q7)** Build the trap: two sibling cards with z-indexes 1 and 2, a `z-index: 9999` dropdown inside the first, losing under the second. Show me the "impossible" render, explain it with the folder analogy, and fix it *without* touching the dropdown's number.
8. **(Q8)** No code — the judgment question: for each of these, position or layout, and if position, which value? A cookie-consent bar pinned to the bottom; a three-column pricing section; a close button in a dialog's corner; a photo gallery grid; date separators that pin while their day's messages scroll by.
9. **(Q9)** Center a text label over the edge-to-edge overlay from exercise 3 using `top: 50%; left: 50%` alone, and show me it hanging off-center. Add `transform: translate(-50%, -50%)`, then change the label's text to something much longer and prove it stays centered. Tell me in one sentence what the `-50%` is measured against, and why that's different from the `top`/`left` percentages right above it.
