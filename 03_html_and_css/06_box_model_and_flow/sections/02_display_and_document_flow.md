# Display & document flow — where boxes go when you say nothing

*Part of Layer 3 — The Web's Materials · Chapter 6: The Box Model & Flow · reading time ~30–40 min · build every example in real files.*

Here's something strange you've been taking for granted since chapter 2: you have never told the browser *where to put anything*. No coordinates, no "headings go here, paragraphs go there" — and yet every page you've built came out orderly: headings on their own lines, links sitting politely inside sentences, everything readable top to bottom. Someone made ten thousand placement decisions on your behalf. This lesson is about that someone — the browser's default layout algorithm, called **normal flow** — and the one property, `display`, that decides how each box participates in it. Understand the default and you'll understand *why* pages look the way they do before you've written a line of layout CSS — and you'll meet the first real frictions that made the industry invent better tools.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. With zero layout CSS, how does the browser decide where every box goes? What is *normal flow*?
2. What does a **block** box do, and what does an **inline** box do — and why do `width`, `height`, and vertical margins seem to do *nothing* on a link or a `<span>`?
3. What is `inline-block`, and when is the hybrid what you want?
4. Which elements default to block and which to inline — and how permanent is that default?
5. What's the difference between `display: none` and `visibility: hidden` — and what do both mean for screen readers?
6. You lay out boxes with `inline-block` and mysterious ~4px gaps appear between them. Where do they come from?
7. What was `float` invented for, what is it still good for, and why don't we build page layouts with it anymore?

---

## Normal flow — the layout you get for free

> **You've never positioned anything, yet nothing has ever overlapped or landed in a random spot. What algorithm has been running this whole time?**

**Normal flow.** The browser walks your HTML top to bottom and places each box using two simple rules, chosen by what *kind* of box it is:

- **Block boxes** stack **vertically**, like paragraphs on a page — each on its own row, top to bottom, in source order.
- **Inline boxes** flow **horizontally**, like words in a sentence — left to right, wrapping to the next line when they run out of room, exactly the way text wraps.

That's the whole default: a vertical stack of blocks, with sentences of inline content flowing inside them. It's modeled on the thing the web was invented for — *documents* — and for documents it's genuinely excellent, which is why your pages have looked fine so far. Every layout technique you'll ever learn is a way of *departing* from normal flow deliberately; you can't depart well from a place you don't know.

Which kind is a given box? That's the `display` property, and every element ships with a default value.

---

## Block boxes

> **Why does a `<p>` take the whole row even when its text is three words long?**

Because block boxes are greedy by design. An element with `display: block`:

- starts on a **new line**, and forces whatever follows onto a new line too;
- stretches to the **full width of its container** by default, regardless of how little content it holds (that's `width: auto` — next lesson dissects it);
- respects **everything** from the box model lesson: `width`, `height`, and padding/border/margin on all four sides.

`<p>`, `<h1>`–`<h6>`, `<div>`, `<ul>`, `<li>`, and all the chapter 3 landmarks — `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` — are blocks. Verify with the x-ray trick from the last lesson: block boxes are the red rectangles spanning the whole row.

Blocks are the bricks. Layout — real layout, the kind chapters 7 onward are about — is mostly the art of arranging block boxes.

---

## Inline boxes — and the classic confusion

> **You give a link `width: 200px` and a top margin to push it off the text above. Nothing happens. Absolutely nothing. Is your CSS broken?**

No — you've just met the most misunderstood default on the web. Try it right now in your `~/web/box-lab.html`; this one must be *felt*:

```html
<p>Some text with <a href="#" class="fancy">a styled link</a> inside it.</p>
```

```css
.fancy {
  width: 200px;        /* ignored          */
  height: 80px;        /* ignored          */
  margin-top: 40px;    /* ignored          */
  margin-left: 40px;   /* this one WORKS   */
  padding: 20px;       /* paints… oddly    */
  background: gold;
}
```

Reload. The link is not 200px wide, not 80px tall, and hasn't moved down a pixel — yet the *left* margin worked fine. What kind of half-obedient element is this?

An **inline** box. `<a>`, `<span>`, `<strong>`, `<em>`, `<code>` — the elements that live *inside sentences* — default to `display: inline`, and inline boxes obey the geometry of *text*, not the geometry of bricks:

- they are exactly as big as their content — **`width` and `height` are ignored**, because a word's size is the word;
- **vertical margins are ignored** — a word demanding vertical clearance would wreck the even line spacing of the paragraph around it, so flow refuses;
- *horizontal* margin and padding work, because pushing sideways along the line is something text can absorb;
- vertical padding paints (you'll see the gold sticking out above and below) but doesn't push the lines apart — decoration without displacement, which looks exactly as odd as it sounds;
- and they **wrap across lines** like any phrase — one inline box can end up split across two lines, which no block could ever do.

So the rule that saves you the recurring half hour: **when `width`, `height`, or a vertical margin "isn't working," check `display` first.** Nine times out of ten you're talking brick-language to a word.

---

## `inline-block` — the hybrid

> **But sometimes you genuinely want both: sit in a row *like a word*, but accept a width, height, and vertical spacing *like a brick*. Is there a middle ground?**

That's `display: inline-block` — flows horizontally with its neighbors like inline, but is a full box-model citizen like block: width, height, padding, and margins all respected, and it never gets split across lines. The classic use is a row of button-like links:

```css
nav a {
  display: inline-block;
  padding: 8px 16px;
  background: steelblue;
  color: white;
}
```

Now each link is a proper clickable slab — real padding, real dimensions — and they still sit side by side. For "a handful of things in a row, each shaped like a box," inline-block was *the* respectable tool for years, and it still appears in real codebases.

And notice what just happened, because it answers a bigger question:

> **Wait — you just made an `<a>` behave like a block. Weren't links "inline elements"?**

Only by *default*. Block-ness and inline-ness are not identities carved into the element — they're just the initial value of `display`, and CSS changes it like any other property. An `<a>` is semantically a link no matter what; `display` only changes its layout behavior. Making nav links `display: block` so the entire menu row is clickable — not just the text — is one of the oldest professional habits in CSS. The HTML says *what it is* (chapter 3); CSS says *how it lays out*. The two are independent, and that independence is the point of the whole HTML/CSS split.

---

## Two ways to hide

> **You need an element gone from view. Two properties promise that — `display: none` and `visibility: hidden`. What's the difference?**

- `display: none` — the element is removed from layout entirely. It generates **no box**; the flow closes up as if the element weren't in the HTML at all.
- `visibility: hidden` — the element is invisible, but its box **still occupies its space**. You get a hole in the page exactly the element's size.

Try both on a middle paragraph and watch what the neighbors do: with `none` they close ranks; with `hidden` they keep their distance from a ghost. `none` is by far the more common (menus, dialogs, tabs — anything toggled open and closed, which becomes practical once JavaScript arrives next layer); `hidden` is for the rare case where the layout must not shift.

One accessibility note to file with your chapter 3 instincts: **both** hide the element from screen readers, not just from eyes. That's usually what you want — hidden should mean hidden for everyone, and an invisible menu that a screen reader still announces would be worse. But it means neither is a way to "visually hide but keep accessible"; that's a different technique for a later day. For now: `display: none` means *gone for everyone*.

---

## The gap that comes from nowhere

> **You build three `inline-block` cards, each exactly 200px, inside a 600px container. They should fit. They don't — the third wraps, and there's a mysterious ~4px gap between each card that appears in no stylesheet. Whose pixels are those?**

Build it — this is a rite of passage:

```html
<div class="row">
  <div class="cell">one</div>
  <div class="cell">two</div>
  <div class="cell">three</div>
</div>
```

```css
.cell {
  display: inline-block;
  width: 200px;
  background: lightsteelblue;
}
```

Gaps. Inspect them: no margin, no padding, nothing in the box diagram — yet there they are. Here's the culprit: **the line breaks in your HTML.** Inline content obeys text rules, and in text, whitespace between words renders as a space. Your three `<div>`s are separated by newlines in the source; the moment they became inline-level, those newlines became *literal spaces between words*, about 4px each at default font size. Your layout has spaces in it because your code is nicely formatted.

The historical workarounds are all disgusting in their own way: mash the tags together on one line (goodbye readable HTML), HTML comments between the tags to swallow the whitespace, `font-size: 0` on the parent. People shipped all of these, for years. You should do exactly one thing with this knowledge: recognize the gap when you see it — and hold the irritation. A layout system where *source-code formatting changes pixel output* is a broken foundation for layout, and this exact annoyance is one of the things [chapter 7](../../07_flexbox_and_grid/index.md) deletes outright: flexbox simply doesn't care about whitespace between items. Relief is one chapter away; feel the pain properly first.

---

## A short history of `float` — read, don't imitate

> **Sooner or later you'll open an older codebase or a 2010s tutorial and find layouts built out of `float`. What is it, and why does nobody build that way anymore?**

`float` was designed for one elegant, *still perfectly valid* purpose: magazine-style text wrap. `float: left` on an image takes it out of the normal stack, parks it against the left edge, and lets the paragraph text flow around it — exactly like a photo in a newspaper column. For that, it remains the right tool; try it once on an image in your lab file and enjoy it.

Then came the abuse. Pre-2015-ish, CSS had *no real layout system* — normal flow, and nothing else. Desperate for columns and grids, developers noticed that floated boxes slide next to each other horizontally… and built the entire industry's page layouts out of a text-wrapping feature: float everything, then fight the consequences — chief among them that a parent containing only floats collapses to zero height, spawning a generation of ritual "clearfix" hacks (a famous copy-pasted incantation for making containers notice their own floated children). Whole sites balanced on this: fragile, verbose, and wrong-by-design, because *nothing about float was ever meant to do layout*. It was the era's `content-box` — a wrong default nobody could remove, worked around by convention.

The industry knew it, browser makers knew it, and the response was to finally build CSS the layout systems it never had: **flexbox** and **grid**. That's the bridge you're standing on. You now know normal flow's genuine gaps — inline-block's phantom whitespace, no honest way to put blocks side by side, floats duct-taped far past their purpose. There had to be a better way, and it's the next chapter. We won't be practicing float layouts; you just need to recognize the ruins when a legacy codebase shows you some.

---

## The mental model to keep

> **With no layout CSS, the browser runs normal flow: block boxes stack top-to-bottom like paragraphs; inline boxes flow left-to-right like words, wrapping like text — and inline boxes follow *text* rules, which is why they ignore width, height, and vertical margins.** `inline-block` blends the two; every element's block/inline nature is just a default that `display` can change; `display: none` removes the box while `visibility: hidden` leaves an invisible one (both silent to screen readers). Normal flow is superb for documents and clumsy for layout — its genuine gaps are exactly what flexbox and grid were invented to fill.

---

## Exercises — show me

Do these in `~/web/box-lab.html` (and your real site where noted) and show me the results. If you can narrate *why* each behavior happens, this rung is yours.

1. **(Q1)** With the x-ray outline on, walk me through one of your site's pages purely in flow terms: point out the vertical stack of blocks, and the inline boxes flowing like words inside them. Then tell me, in one sentence, the two rules of normal flow.
2. **(Q2)** Reproduce the classic confusion: give an `<a>` inside a paragraph a `width`, `height`, and `margin-top`, and show me that all three do nothing while `margin-left` works. Explain *why* in terms of text, then name the property you'd check first whenever sizing "isn't working."
3. **(Q3, Q4)** Style your site's nav links as `inline-block` slabs with real padding, so the whole slab is clickable and the links still sit in a row. Then tell me: what did `display` change about the `<a>`, and what did it *not* change?
4. **(Q5)** Take three stacked paragraphs; give the middle one `display: none`, show me the result, then `visibility: hidden`, and show me the difference. Add one sentence on what both do for screen-reader users.
5. **(Q6)** Build the three-200px-cards-in-a-600px-row experiment and show me the phantom gaps. Prove where they come from by removing the line breaks between the divs in your HTML and reloading. Then put the line breaks back and tell me why this makes inline-block a poor foundation for layout.
6. **(Q7)** Float an image left inside a paragraph of real text and show me the wrap — the thing float is *for*. Then, in your own words (no code): what did the industry use float for instead, what's a clearfix, and what replaced the whole mess?
