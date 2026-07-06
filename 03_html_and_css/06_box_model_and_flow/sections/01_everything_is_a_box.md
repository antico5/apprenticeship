# Everything is a box — the four layers around every element

*Part of Layer 3 — The Web's Materials · Chapter 6: The Box Model & Flow · reading time ~30–45 min · build every example in real files.*

So far you've been styling *content*: the color of text, the size of a font, the background behind a heading. But look at any real site — a card with breathing room around its text, a button that's comfortably clickable, a neat gap between one section and the next — and almost none of that is about content. It's about **space**: space inside things, edges around things, air between things. CSS has an exact, mechanical model for all of it, and the browser has been applying that model to every single element you've ever written, whether you styled it or not. This lesson makes the invisible visible — and then defuses the single most famous trap in CSS before it wastes an afternoon of your life.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What shape is every element on a page — *every* element — and how can you see it with one line of CSS?
2. What are the four layers of the box, from the inside out, and what job does each one do?
3. How do the `padding` and `margin` shorthands work — what do one, two, three, and four values mean?
4. You write `width: 300px` and the element renders 340px wide. Why — and what exactly is `width` measuring by default?
5. What is `box-sizing: border-box`, and what is the three-line reset that (nearly) every professional project starts with?
6. Where does a `background` paint — which layers does it cover, and which does it never touch?
7. Where in DevTools do you see the definitive truth about any element's box?

---

## The x-ray trick

> **A finished page looks like flowing text, images, headings — organic, irregular shapes. What is it *really* made of?**

Rectangles. Every element the browser renders — every paragraph, every link, every `<em>` in the middle of a sentence, every image, every `<li>` — is laid out as a **rectangular box**. No exceptions. Even things that look round (a circular avatar) are rectangular boxes wearing a costume.

Don't take that on faith; there's a one-line x-ray for it. Open your `~/web/` site's stylesheet and add, at the very top:

```css
* {
  outline: 1px solid red;
}
```

Reload. Your page is suddenly a blueprint: red rectangles everywhere, boxes inside boxes inside boxes. The `<body>` is a box containing your `<header>` box containing your `<nav>` box containing little boxes for each link. Text you thought of as "just a sentence" turns out to be a `<p>` box with `<a>` and `<strong>` boxes embedded in the line. Scroll around and *look* — this is the page the browser actually sees.

(Why `outline` and not `border`? A border is part of the box, so adding one makes every element slightly bigger and shifts the whole layout — your x-ray would distort the patient. An `outline` is drawn *on top* without taking any space. That distinction is the first hint that the layers of a box really matter.)

Keep this trick forever. Whenever a layout confuses you, x-ray it. You'll use it professionally more often than you'd think — it's the `ls -a` of layout: revealing what was there all along.

---

## The four layers

> **So an element is a box. But a box with text touching its edges looks cramped, and boxes jammed against each other look like a spreadsheet. What are the layers that give a box shape and breathing room?**

Every box has the same anatomy — four layers, from the inside out:

```
┌─────────────────────────────────────┐
│               margin                │   ← air OUTSIDE, pushes neighbors away
│   ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━┓    │
│   ┃          border           ┃    │   ← the visible edge
│   ┃   ┌────────────────────┐  ┃    │
│   ┃   │      padding       │  ┃    │   ← air INSIDE, between content and edge
│   ┃   │  ┌──────────────┐  │  ┃    │
│   ┃   │  │   content    │  │  ┃    │   ← the text/image itself
│   ┃   │  └──────────────┘  │  ┃    │
│   ┃   └────────────────────┘  ┃    │
│   ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━┛    │
└─────────────────────────────────────┘
```

- **Content** — the text or image itself. Its size comes from what's in it, or from `width`/`height` (with a huge caveat coming below).
- **Padding** — transparent space *inside* the border, between the content and the edge. Padding is what makes a button feel like a button instead of a word with a line around it.
- **Border** — the edge itself, the only layer you can directly see. It sits between padding and margin.
- **Margin** — transparent space *outside* the border. Margin doesn't belong to the visible element at all; it's a demand for personal space, pushing neighboring boxes away.

The padding/margin distinction is the one to burn in, because they can look identical until something makes the difference visible: **padding is inside the edge, margin is outside it.** Give an element a background and you'll see exactly where the line falls — which brings us to a fact worth stating on its own:

> **You set a `background-color`. Which layers does it paint?**

**Background paints the content and the padding — up to the outer edge of the border, and not one pixel of the margin.** Try it:

```css
.card {
  background-color: lightsteelblue;
  padding: 16px;
  border: 4px solid steelblue;
  margin: 24px;
}
```

The blue fills the text *and* the 16px of padding around it, stops at the border, and the 24px of margin stays the color of whatever is behind the element. This is the fastest way to tell padding from margin in the wild: background follows padding, never margin. When you want colored breathing room inside a card → padding. When you want the card to stand off from its neighbors → margin.

---

## The properties and their shorthands

> **Four sides per layer, three layers you control. Nobody writes twelve properties per element — what are the shortcuts?**

Each spacing layer has per-side properties — `padding-top`, `padding-right`, `padding-bottom`, `padding-left`, and the same four for `margin` — plus a shorthand that sets several at once. The shorthand's value patterns are the same for both, and you'll type them daily, so learn the orders cold:

```css
padding: 16px;                    /* 1 value:  all four sides            */
padding: 8px 16px;                /* 2 values: vertical | horizontal     */
padding: 8px 16px 24px;           /* 3 values: top | horizontal | bottom */
padding: 8px 16px 24px 4px;       /* 4 values: top right bottom left     */
```

The four-value order is **clockwise from the top**: top, right, bottom, left. (Mnemonic if you want one: TRouBLe.) The two-value form — vertical then horizontal — is the one you'll reach for most; buttons, for instance, almost always want more side padding than top/bottom: `padding: 8px 20px`.

`margin` takes exactly the same patterns, plus one value padding can't take: **`auto`**. For now, file this as a teaser: `margin: 0 auto` means "no vertical margin, and split the leftover horizontal space evenly between left and right" — which, you might guess, centers things. The [sizing lesson](./03_sizing_overflow_margins.md) builds on it properly.

Border is slightly different, because a border has three aspects: how **thick**, what **style** of line, what **color**. The shorthand takes all three, in any order (though width–style–color is the convention):

```css
border: 2px solid black;
border: 1px dashed #888;
border-bottom: 3px solid crimson;   /* per-side works too */
```

The style is the piece beginners forget: with no style, there is no border at all, whatever the width — `solid` is the workhorse, `dashed` and `dotted` exist, `none` removes it. Per-side variants (`border-top`, `border-left`, …) each accept the same three-part value, and a single-side border is a common, tasteful design move (a `border-bottom` under a nav, a `border-left` on a quote — your `<blockquote>` from chapter 2 is begging for one).

---

## The disaster: what `width` actually measures

> **You need a 300px-wide card. You write `width: 300px`. You measure it in DevTools: it's 340px. The computer is not broken and CSS is not lying. What is going on?**

Build it and see. Make a fresh file `~/web/box-lab.html` for this chapter's experiments, and in it:

```css
.card {
  width: 300px;
  padding: 16px;
  border: 4px solid steelblue;
}
```

Now measure the card on screen (hover it with the DevTools inspector — chapter 5). It occupies **340 pixels**, not 300. Here is the arithmetic the browser did:

```
   300px   content   ← this is what `width` set
 +  16px   padding-left
 +  16px   padding-right
 +   4px   border-left
 +   4px   border-right
 ─────────
   340px   actual box on screen
```

There's the answer: **by default, `width` sets the width of the *content layer only*.** Padding and border are then added *on top of* it, outside that measurement. This default is called `box-sizing: content-box`, and it is an infamous historical mistake — because it's the opposite of how humans think. When you say "a 300px card" you mean the whole visible card, edge to edge, the way a "30cm box" means the box, not the space inside its walls. Under `content-box`, every time you touch padding or border you change the element's real size, and layouts that "should" fit start mysteriously overflowing by exactly the padding you just added. Entire afternoons of the 2000s were lost to this arithmetic.

> **So how do you make `width` mean what everyone means by width?**

One property:

```css
box-sizing: border-box;
```

With `border-box`, `width` measures **from border edge to border edge** — content, padding, and border all counted *inside* the number you wrote. Set `width: 300px; padding: 16px; border: 4px solid` and the box is 300px on screen; the browser shrinks the content area to make everything fit inside your stated width. Padding and border now carve space *out of* the box instead of inflating it. Sizes mean what they say.

This is so clearly better that essentially every professional project switches the *entire page* to it, in the very first lines of the stylesheet:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

That's the **box-sizing reset** — the `*` selector you met in chapter 5 pointing at every element (the `::before`/`::after` are the pseudo-elements from chapter 5 (leaf 03); including them just makes "every" truly mean every). Add it to `~/web/` **now**, at the top of your stylesheet, and start every future project with it. From this point on, all material in this plan assumes `border-box`. (Margin, note, stays *outside* the width under either model — margin is space between boxes, never part of the box.)

It's worth pausing on what kind of fix this is. Nothing was broken, exactly — `content-box` is consistent, just consistently unhelpful. The platform kept the bad default forever because changing it would break the existing web, so instead the community converged on an *opt-out ritual* that everyone performs on line one. You'll meet this pattern again: the web never breaks old pages, so its mistakes get patched by convention.

---

## The ground truth: DevTools' box diagram

> **Four invisible layers, two sizing models, shorthand arithmetic — when a real page confuses you, where do you see the *actual* numbers, no guessing?**

You already know the room: in chapter 5 you lived in the Elements panel and its Styles tab. Scroll the Styles/Computed pane down and there it is — the **box model diagram**: your element drawn as nested rectangles, each layer labeled with its real, computed, this-very-moment values. Content size in the middle, then padding, border, margin, each side's number in its place.

Make it a reflex: select your 340px card from the experiment above and *read* the diagram — there's the 300 in the middle, the 16s, the 4s. Now add the `border-box` reset and watch the diagram redistribute: the outer size snaps to 300 and the content shrinks to 260. Hover each layer of the diagram and the browser highlights that layer on the page itself, in the same colors the inspector overlay uses (content blue, padding green, margin orange — now you know what those colors meant).

When your mental arithmetic and the page disagree, the diagram is the arbiter. It is to boxes what `ls -l` was to permissions: the system's own answer, not your assumption.

---

## The mental model to keep

> **Every element is a rectangular box with four layers: content, wrapped in padding (inside the edge, painted by background), wrapped in border (the visible edge), wrapped in margin (outside, pushing neighbors away, never painted).** By default `width` measures only the innermost layer — the historical mistake — so every project's first lines switch the world to `border-box`, where `width` means the visible box, edge to edge. When in doubt: x-ray with `outline`, and read the DevTools diagram for the truth.

You now know what a box *is*. The next lesson is about where the browser *puts* them.

---

## Exercises — show me

Do these in `~/web/` and show me the results (live, or screenshots plus the CSS). If you can narrate the numbers, this rung is yours.

1. **(Q1)** Add the `* { outline: 1px solid red }` x-ray to your site, reload, and walk me through what you see on one page: point out three boxes you expected and one you didn't (an inline element mid-sentence counts). Then remove it — it's a diagnostic, not a style.
2. **(Q5)** Add the three-line `border-box` reset to the top of your site's stylesheet, and tell me in one sentence what it changes about every `width` you'll ever write. Note anything on your site that shifted when you added it.
3. **(Q2, Q6)** In `box-lab.html`, build a `.card` with visible background, padding, border, and margin. Point at the rendered result and show me where each of the four layers is — and prove with the background color exactly where padding ends and margin begins.
4. **(Q3)** Without looking at notes: write from memory what `padding: 10px 20px`, `margin: 5px 10px 15px`, and `padding: 1px 2px 3px 4px` each set, side by side. Then verify one of them in the DevTools box diagram.
5. **(Q4, Q7)** The disaster, reproduced: temporarily set `box-sizing: content-box` on a box with `width: 300px; padding: 16px; border: 4px solid`, and show me in the DevTools diagram that it renders 340px wide — narrating the arithmetic. Switch it back to `border-box` and show me the diagram again: outer size, and what happened to the content area.
6. **(Q2, Q3)** Style your site's nav links (or any button-like link) into something that feels clickable: two-value padding, a border, and margin so neighbors don't touch. Tell me which layer you used for each decision and why.
