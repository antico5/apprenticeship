# Container queries — components that ask about their own box

*Part of Layer 3 — The Web's Materials · Chapter 8: Responsive Design · reading time ~25–40 min · build every example in real files.*

This whole chapter has run on one question: *how wide is the screen?* Fluid foundations answer it continuously, media queries answer it at chosen lines — and for the **page's** layout, it's exactly the right question. But somewhere in your `~/web/` site you now have a card: image, heading, a couple of lines of text. Put that card in the wide main column and it looks great with the image beside the text. Put the *same* card in the narrow sidebar you built in section 3 — and watch it squash, because the media query that makes it horizontal is still matching. The viewport *is* wide. The query isn't wrong; it's answering the wrong question. The card doesn't need to know how wide the screen is. It needs to know how wide **its own box** is.

That question has its own tool — the **container query** — and it's the last piece of this chapter for a reason: it's the newest, it's the one built for the *component* world you're headed toward, and it only makes sense once you've felt the media query's blind spot for yourself. (It's also long past experimental — Baseline widely available in every current browser. Don't take my word for it: run the [chapter 1 "Reading the docs"](../../01_web_and_browser/sections/06_reading_the_docs.md) drill and check.)

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why can't a media query correctly style a component that lives in both a wide column *and* a narrow sidebar — what question is it structurally unable to ask?
2. What does `container-type: inline-size` declare, and why does the browser need you to declare it at all?
3. How do you write an `@container` rule, and which box does it respond to?
4. When do containers need names, and how do you give and target them?
5. What are container query units (`cqw`/`cqi`), at recognition level?
6. Given a responsive problem, how do you decide: media query or container query?

---

## The wrong question, made to hurt

> **One viewport width. Two copies of the same component. How can one media query serve both?**

It can't — and the fastest way to believe that is to build the failure. In `~/web/`, take a card styled the way section 5's cookbook taught, with a media query flipping it horizontal on wide screens:

```css
.card { display: flex; flex-direction: column; gap: 1rem; }

@media (min-width: 768px) {
  .card { flex-direction: row; align-items: center; }
}
```

Now place one card in your main column and an identical one in the sidebar, and load the page at 1200px wide. The main-column card has roughly 700px to work with: image beside text, comfortable, correct. The sidebar card has maybe 250px — and it's *also* horizontal, because `min-width: 768px` asks about the **viewport**, and the viewport is 1200px for both cards. A thumbnail-wide image crushed against a one-word-per-line text column. The query matched; the layout is wrong.

Sit with why no breakpoint fixes this. Any number you pick describes the *screen*, and at a single screen width the two cards need *different* layouts. The information the card actually needs — "how much room do I have, right here, in this box?" — is simply not something `@media` can express. You could fork the component (`.card--sidebar` with its own overrides), and that's exactly what people did for years: every new home for the card means another variant to write and keep in sync. The card stops being one component and becomes a family of guesses about where it might live.

The honest phrasing of the need: *let the card ask about its own container.* That's the feature, and it's named literally.

---

## Declaring a container

> **You want an element's children to query its width. What do you have to tell the browser first — and why does it need telling?**

One declaration, on the element whose width should be queryable — the card's *home*, not the card itself:

```css
.main-column, .sidebar {
  container-type: inline-size;
}
```

`inline-size` means the container exposes its **inline dimension** — its width, in a horizontal writing mode ([chapter 6](../../06_box_model_and_flow/index.md)'s flow vocabulary paying off again) — for its descendants to query.

Why does this need declaring at all? Media queries never asked for an opt-in. One honest paragraph, because the reason is a good piece of how-CSS-thinks: normally, an element's width can depend on its **contents** — that's [chapter 6](../../06_box_model_and_flow/index.md)'s content-out sizing, and half of what makes flow layout work. Now imagine the contents' styles could *also* depend on the container's width: the container measures its contents to get a width, the width changes the contents' styles, the new styles change the contents' size, which changes the container's width… a loop, with no right answer. `container-type: inline-size` is you breaking that loop by promise: *this element's width comes from its context — the layout around it — never from its contents.* The browser can then measure the container first and style the descendants second, in one clean pass. That's the whole reason it's opt-in, and it costs you almost nothing: layout boxes like columns and sidebars get their widths from the grid or the viewport anyway.

---

## `@container`: the rule that asks the box

> **The container is declared. How does the card respond to it?**

Like this — and if section 3's syntax is in your fingers, this will read as family:

```css
.card { display: flex; flex-direction: column; gap: 1rem; }

@container (min-width: 24rem) {
  .card { flex-direction: row; align-items: center; }
}
```

Same shape as `@media`, same conditional-existence semantics — when the condition doesn't match, the rules inside don't exist, and they add zero specificity when it does. The one difference is *what gets measured*: each element styled inside an `@container` block looks up its ancestor tree to the **nearest declared container** and evaluates the condition against *that box's* width. The main-column card asks the main column; the sidebar card asks the sidebar. Same stylesheet, same viewport, two different answers — which is exactly the outcome no media query could produce.

Reload the broken demo with these three changes (declare the two homes, swap `@media` for `@container`) and drag: at 1200px the main card is horizontal and the sidebar card is stacked. Keep dragging narrower — when the main *column* passes under 24rem, its card stacks too, on its own schedule. Zero media queries in the component. Note the breakpoint is chosen the section-3 way, too: 24rem is where *this card's content* stops working horizontally — a property of the card, not of any device.

---

## Naming containers

> **A card sits inside a panel inside a column — several ancestors could be containers. How do you say which one you mean?**

By default, `@container` uses the *nearest* ancestor container, which is usually what you want. When it isn't — nested containers, or a component that should always measure a specific home — give the container a name and query it by name:

```css
.main-column {
  container-name: column;
  container-type: inline-size;
  /* or the shorthand:  container: column / inline-size; */
}

@container column (min-width: 24rem) {
  .card { flex-direction: row; }
}
```

That's the whole feature: `container-name` (or the `container: <name> / <type>` shorthand) labels the box, and a name after `@container` skips past nearer anonymous containers to the named one. Use names as soon as a file has more than one container — for the same reason section 3 wanted shared, commented breakpoints: the next reader shouldn't have to reconstruct which box a query measures.

---

## Container units, at a glance

One paragraph, recognition level. Just as `vw` is 1% of the viewport's width, **`cqw`** is 1% of the queried container's width, and **`cqi`** is 1% of its inline size (the writing-mode-aware sibling — same value in the horizontal pages you build, and the one you'll see recommended). Their signature use is the section-4 fluid-type trick scoped to a component: `font-size: clamp(1rem, 4cqi, 1.4rem)` makes a card's heading scale with *the card's home*, so the same card wears smaller type in the sidebar than in the main column — automatically, everywhere it lands. You don't need to reach for these yet; you need to not blink when a codebase does.

---

## Which query when

> **You now own two conditional tools that look almost identical. How do you pick?**

By asking whose question it is. A media query interrogates the **visitor's context** — screen, orientation, preferences. A container query interrogates a **box in your layout**. So:

| The question | The tool | Examples |
|---|---|---|
| "Is the *page* wide enough for this structure?" | **Media query** | Sidebar moves below content; nav restructures; the page-level grid gains a column |
| "Is *my box* wide enough for this arrangement?" | **Container query** | The card goes horizontal; a widget reflows; a form row stacks its label |
| "What does the *visitor* prefer or have?" | **Media query** (only it can ask) | `prefers-color-scheme`, `prefers-reduced-motion`, print |

The working rule: **page layout is a viewport question; component layout is a container question.** If the thing you're styling exists once, at the page level, `@media` is honest and simpler. The moment a component is designed to live in more than one home — and in real projects, that's most components — the container query is the only version that stays *one* component instead of a family of variants.

One line to redeem in Layer 5: in the frameworks layer you'll build components once and drop them anywhere — this is the CSS that makes "anywhere" safe.

---

## The build: one card, two homes

> **Enough demos. What does your site do with this?**

Take a real card from your `~/web/` site — a project card, a gallery card, anything with an image and text. Give it a stacked base layout and one `@container (min-width: 24rem)` rule (tune the number to *your* card's content) that flips it to image-beside-text. Declare `container-type: inline-size` on its two homes: the main content column and the sidebar (or any second, meaningfully narrower home — a footer column works). Then the proof, in device-mode Responsive with the width readout visible: at desktop width, the same component renders horizontal in the main column and stacked in the sidebar *simultaneously*; one slow drag from 1280 to 360 shows each copy restructuring on its own container's schedule, with the component's stylesheet containing **zero media queries**. Your section-3 media queries still run the page's structure — sidebar beside or below content — and that's the division of labor exactly as the table above draws it.

---

## The mental model to keep

> **Media queries ask about the screen; container queries ask about the box.** The page's layout answers to the viewport, so it's built from `@media`. A component answers to whatever box it's dropped into, so it declares nothing about screens: its home gets `container-type: inline-size` — an opt-in that exists to break the "contents size the box, box styles the contents" loop — and its `@container` rules restyle it against the nearest (or named) container's width, with the same cascade behavior and content-chosen breakpoints as every query you've written. Build components this way and they stay *one* component in every home — which is precisely the shape the frameworks layer will ask of you.

---

## Exercises — show me

Each maps to a question from the top. Everything happens in `~/web/`; demonstrate in device-mode Responsive with the width readout visible.

1. **(Q1)** Build the wrong-question demo: one media-query-driven horizontal card in the main column *and* the sidebar, viewport at ~1200px. Show me the squashed sidebar copy, and explain in one sentence why no breakpoint value can ever fix it.
2. **(Q2)** Show me the `container-type: inline-size` declarations and tell me, in your own words, why the browser makes you declare containers instead of letting any element be queried — what loop does the declaration break?
3. **(Q3, the build)** Your project card in its two homes, adapting via `@container`, zero media queries in the component. One slow drag from 1280 to 360; narrate which copy restructures when, and which box each one is asking.
4. **(Q4)** Name your main-column container (show me the shorthand form) and target it by name from the query. One sentence: when does the name start mattering?
5. **(Q5)** Read-level check: tell me what `font-size: 4cqi` means in one sentence, and what a `4vw` version of the same line would do differently to your sidebar card.
6. **(Q6)** Decision drill, out loud: sidebar collapses below the content — which tool? Card reflows to stacked — which? Dark mode — which? Gallery gains columns as the *page* widens — which, and could `auto-fit` do it with neither? Defend each call with the table's logic.
