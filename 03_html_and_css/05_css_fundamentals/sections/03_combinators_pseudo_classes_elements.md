# Combinators, pseudo-classes, pseudo-elements — selecting by relationship, state, and position

*Part of Layer 3 — The Web's Materials · Chapter 5: CSS Fundamentals · reading time ~30–40 min · build every example in real files.*

You can now point at elements by what they *are* (`p`), what they're *marked as* (`.card`), and what attributes they carry (`[type="email"]`). But look at what you still can't say: *"links, but only the ones in the nav"* — same element, same classes, different **place in the tree**. Or: *"this button, but while the cursor is over it"* — same element, different **moment**. Or: *"every other row of this table"* — same elements, distinguished only by **position among siblings**. You could solve the first and third by sprinkling extra classes over your HTML (`class="nav-link"`, `class="odd-row"` on every other row — imagine maintaining that when a row is inserted). You can't solve the hover one with markup at all: no attribute means "being pointed at right now."

CSS has selector machinery for all three. It reads the tree, it tracks state, and it can even style things that were never in your markup.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What do the four combinators — space, `>`, `+`, `~` — say about the tree, and what's the difference between "descendant" and "child"?
2. How do you style an element differently while it's hovered, focused, or being clicked — and why does `:focus` matter more than it looks?
3. How do you stripe a table zebra-style with zero extra markup, and what else can `:nth-child()` say?
4. What does `:not()` do?
5. What are `::before` and `::after`, and why does styling *generated* content beat adding decoration elements to your HTML?
6. What's the difference between a class, a pseudo-class, and a pseudo-element — one line each?
7. How do you style a *parent* based on what it contains, and what are `:is()`/`:where()` for?

---

## Combinators: reading the tree

> **Your nav links and your body-text links are all `<a>` elements. How do you style just the nav ones — without classing every single link?**

Remember what the browser built from your HTML back in chapter 1: a **tree** — the DOM, elements nested inside elements, parents and children and siblings. Every selector you've written so far ignores that tree; it tests each element in isolation. **Combinators** are selector glue that describes *relationships between elements in the tree*.

**Descendant — a space.** `nav a` means "any `a` anywhere *inside* a `nav`" — child, grandchild, however deep:

```css
nav a { color: white; text-decoration: none; }
```

That's the nav-links problem solved in one line, no classes added. Your semantic landmarks from chapter 3 just paid a dividend: because your nav *is* a `<nav>`, "links in the nav" is already expressible. Semantics make selectors possible.

**Child — `>`.** `ul > li` means "an `li` whose *direct parent* is a `ul`" — one level, no deeper. When does the difference bite? Nested lists:

```css
.menu li  { border-bottom: 1px solid gray; }   /* every li, all depths */
.menu > li { border-bottom: 1px solid gray; }  /* only the top-level items */
```

With a submenu inside an item, the first rule underlines *every* row including the sub-items; the second only the top level. Use `>` when you mean *exactly one level down*, and the space when you genuinely mean *anywhere inside*. A subtle default to adopt: prefer the tighter `>` when both would currently work — the descendant space keeps matching things you *haven't written yet*, arbitrarily deep, and that's how styles leak into future markup.

**Adjacent sibling — `+`.** `h2 + p` means "a `p` that comes *immediately after* an `h2`, at the same level." The classic real use: the first paragraph after a heading, styled as a lead-in:

```css
h2 + p { font-size: 1.1em; color: dimgray; }
```

Only that first paragraph matches; the second paragraph after the heading follows a `p`, not an `h2`, so it doesn't.

**General sibling — `~`.** `h2 ~ p` means "any `p` after an `h2`, same level" — not just the immediate one. Rarer; useful for "everything in this section following the heading" effects. Know it exists, reach for it seldom.

And combinators *compose* with everything from last section: `nav .active > a`, `form [required]`, `.card + .card` (every card that follows another card — a beautiful way to put space *between* cards but not before the first one; hold that thought for the box-model chapter).

---

## Pseudo-classes: state the markup can't express

> **A button should visibly react when the cursor is over it. There's no `hover="true"` attribute — the condition doesn't exist in your HTML. How does CSS see it?**

A **pseudo-class** is a condition the *browser* tracks and lets you select on, written with a single colon. The element temporarily "gains" the pseudo-class while the condition holds, and your rule applies only then.

**Interaction state** — the big four:

```css
a:hover   { text-decoration: underline; }  /* cursor is over it */
a:visited { color: purple; }                /* user has been there (links) */
button:active { background: darkred; }      /* being pressed, right now */
input:focus  { outline: 2px solid steelblue; } /* has keyboard focus */
```

Hover feedback is what makes a page feel *alive* under the cursor — try adding `:hover` rules to your buttons and feel the difference immediately. But `:focus` is the one to take seriously as a professional: it's the visual answer to chapter 3's keyboard-only test. A keyboard user's Tab key *is* their cursor; if you style away the focus outline (a depressingly common "cleanup"), they're navigating blind. The rule of craft: **never remove a focus style without replacing it with something at least as visible.** (There's a sharper tool coming — `:focus-visible`, which shows the focus ring to keyboard users without flashing it on every mouse click; it's taught properly in [chapter 9](../../09_styling_and_polish/index.md), but until then keep it blunt and honor chapter 3's rule: never strip an `outline` without giving something back.)

Forms bring their own state pseudo-classes, and they connect straight to chapter 4's built-in validation: `:disabled`, `:checked`, `:valid`, `:invalid`:

```css
input:invalid { border-color: crimson; }
```

The browser is already validating (`required`, `type="email"` — chapter 4); this makes the verdict *visible*, zero JavaScript.

**Structural position** — the tree again, but now *counting siblings*:

> **You want a bordered table with alternating row colors — the classic zebra stripe that makes wide rows readable. Without a class on every second `<tr>`, how?**

```css
tbody tr:nth-child(odd)  { background: whitesmoke; }
tbody tr:nth-child(even) { background: white; }
```

`:nth-child()` selects by position among siblings. `odd` and `even` cover the zebra; the general form is a formula `an+b` — `:nth-child(3n)` is every third, `:nth-child(3n+1)` every third starting from the first, `:nth-child(-n+3)` the first three. You'll use `odd`/`even` weekly and the formulas occasionally; don't memorize, recognize.

Its simpler cousins:

```css
li:first-child { margin-top: 0; }
li:last-child  { border-bottom: none; }
```

That `:last-child` line is a pattern you'll write forever: separators *between* items, none after the last. Again: position expressed in CSS, so inserting a row or an item in the HTML never breaks the styling. The markup stays clean; the pattern lives where patterns belong.

**Negation** — `:not()` wraps another selector and inverts it:

```css
.btn:not(.btn-danger) { background: steelblue; }
a:not(nav a):hover { text-decoration: underline; }
```

"All buttons except dangerous ones." Handy for exceptions; a warning sign if you're nesting it three deep — at that point, a class states your intent better.

**The parent question — `:has()`.** Every selector so far reaches *down* the tree or *sideways* along it; none of them can reach *up*.

> **You want to red-flag the whole field wrapper when the input inside it is invalid — not the input, the `<div>` around it. Or give a card a special frame only when it actually contains an image. Both mean styling a PARENT based on what's inside it. For most of CSS's life that was flatly impossible: selectors only ever pointed down and across, never at an ancestor.**

`:has()` finally answers the parent question. `.card:has(img)` reads straight across as *"a card that HAS an img"* — it selects the *card*, but only when the thing in the parentheses matches something inside it:

```css
.field:has(input:invalid) { border-left: 3px solid crimson; }
.card:has(img)            { padding-top: 0; }
```

The first styles the *wrapper* when its input is invalid — the "parent of X" move, live at last, still zero JavaScript — and it reaches into state too: `.field:has(:focus)` lights up a whole row while any control inside it holds focus.

One caution: `:has()` is genuinely powerful — you can write "a `section` that has a `figure` but no `h2`" — and that power makes it easy to author selectors nobody can decode six months later. Keep them shallow and obvious; the moment the condition needs a paragraph to explain, reach for a class instead.

And a related pair you'll meet in longer stylesheets: **`:is()` and `:where()`** group a list of selectors so you stop repeating yourself. `:is(h1, h2, h3) code` means "a `code` inside any of those three headings," instead of writing the descendant out three times. They differ in one sharp way — **`:where()` contributes zero specificity**, so rules written through it are trivially easy to override later, which is exactly what you want for baseline defaults. Both are really tools for keeping *specificity* manageable — which happens to be the subject of the very next leaf.

---

## Pseudo-elements: styling things that aren't there

> **You want a decorative `»` before every list item in your nav, or a required-field marker `*` after certain labels. Do you really type that character into your HTML — content that means nothing — dozens of times?**

You don't, because it isn't content — it's decoration, and decoration is CSS's job. **Pseudo-elements**, written with a *double* colon, let you style *parts* of elements that have no tag of their own — and even *generate* new ones:

```css
.required-label::after {
  content: " *";
  color: crimson;
}
```

`::before` and `::after` conjure a stylable box at the start or end of an element's content. They only render if you give them a `content` property — even `content: ""` for a purely visual box. The payoff is the separation you've been building all unit: the `*` marker appears on every required label, is styled in one place, and *doesn't exist in the markup* — because it isn't information, it's presentation. A screen reader's behavior with generated content is inconsistent by design intent: anything that *must* be announced belongs in the HTML. That's your test for which side a thing goes on.

The other pseudo-elements you'll actually meet:

- `::first-letter` / `::first-line` — the magazine drop-cap, or a bolded opening line, without wrapping anything in a span. "First line" isn't even *expressible* in markup — it changes when the window resizes. Only a pseudo-element can name it.
- `::placeholder` — style the hint text in your form inputs (chapter 4's `placeholder` attribute): usually to fix its contrast.
- `::selection` — the highlight color when the user selects text. A two-line brand touch: `::selection { background: darkblue; color: white; }`.

One table to lock in the taxonomy, because the single vs double colon trips everyone at first:

| | What it selects | Written | Example |
|---|---|---|---|
| **Class** | Elements *you* marked in the HTML | `.name` | `.card` |
| **Pseudo-class** | Elements in a *state or position* the browser tracks | `:name` | `:hover`, `:nth-child(2)` |
| **Pseudo-element** | A *part* of an element, or generated content — not a real element | `::name` | `::after`, `::first-line` |

Mnemonic: a pseudo-**class** acts like a class the browser adds and removes for you; a pseudo-**element** acts like an element that was never in your file. One colon for the fake class, two for the fake element.

One loose thread before you go. Your selectors now have wildly different shapes — `a`, `nav a`, `.btn:hover`, `.btn:not(.btn-danger)` — and sooner or later two of them will disagree about the same element's color. Something in the browser decides who wins, and until you know its exact algorithm, CSS will occasionally feel haunted. That algorithm is the next section, and it's the most important one in this chapter.

---

## The mental model to keep

> **Selectors can see three things your markup doesn't spell out: the tree, the moment, and the parts.** Combinators (space, `>`, `+`, `~`) select by relationships between elements; pseudo-classes (single colon) select by state and position the browser tracks — hover, focus, validity, nth-child; pseudo-elements (double colon) style fragments and generated decoration that have no tags at all. Every one of them is a class you *didn't* have to add to your HTML — the pattern lives in the stylesheet, so the markup stays semantic and the styling survives edits.

---

## Exercises — show me

Keep growing `~/web/css/styles.css`. Everything below is stylesheet-only — if you catch yourself adding a class or an element to the HTML, stop and find the selector instead.

1. **(Q1)** Style your nav links (`nav a`): no underline, your site's colors, and a `:hover` state — without touching the HTML. Then explain, with your own site's tree as the example, what would match differently between `nav a` and `nav > a`.
2. **(Q1)** Use `h2 + p` (or the equivalent for your headings) to give the first paragraph after each section heading a distinct lead-in style. Show me a section where the *second* paragraph correctly doesn't get it.
3. **(Q2)** Give your form from chapter 4 living state: a visible `:focus` style on every input, and `:invalid` turning a field's border red. Tab through the whole form with the keyboard only and show me you can always see where you are. Then tell me why deleting focus styles is an accessibility bug, not a cleanup.
4. **(Q3)** Zebra-stripe your chapter-3 table with `:nth-child`, and use `:last-child` to remove the border after the final row. Insert a new row in the *middle* of the HTML, reload, and show me the stripes still alternate correctly — then explain why the class-per-row approach would have broken.
5. **(Q4)** Use `:not()` once, meaningfully, on your buttons or links. One sentence: what does the rule say, in English?
6. **(Q5)** Add `::after` markers (`content: " *"`) to required-field labels, style `::placeholder` in your form, and set a site-wide `::selection` color. Then answer: why is the `*` better generated than typed into the HTML — and name one thing that must NOT be moved into `content` for accessibility reasons.
7. **(Q6)** Close your notes and reproduce the class / pseudo-class / pseudo-element table from memory — three rows, what each selects, one colon or two.
8. **(Q7)** Wrap one of your chapter-4 form fields in a `.field` div, then use `:has(input:invalid)` (or `:has(:focus)`) to highlight the *whole wrapper* — not just the input — the parent reacting to its child. Show me it light up as you type an invalid value, and tell me in one line why this was impossible before `:has()`.
