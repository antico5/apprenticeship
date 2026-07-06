# Flexbox patterns — the seven layouts you'll build every week

*Part of Layer 3 — The Web's Materials · Chapter 7: Modern Layout — Flexbox & Grid · reading time ~30–45 min · build every example in real files.*

You now hold all the flexbox parts: axes, distribution, alignment, gap, grow/shrink/basis, auto margins. This leaf is different from the previous two — nothing new to learn, everything to *assemble*. Professional frontend work is not inventing layouts from first principles every morning; it's recognizing that today's design is "a navbar," "a media object," "a form row" — and typing the recipe from muscle memory. Here are the seven that cover the overwhelming majority of daily flexbox work. Build every single one; several go straight into your `~/web/` site and stay there.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

Each question *is* a pattern. For each: the problem, the 3–6 line solution, and — the part that makes you a professional rather than a snippet-paster — *why* it works, in axes-and-negotiation terms.

1. How do you build a **navbar** — logo left, links grouped, one item pushed to the far edge?
2. How do you **perfectly center** anything — a modal, a hero message, a "page not found"?
3. How do you build a **row of cards with equal heights**, regardless of content?
4. How do you build the **media object** — avatar beside text, text taking the rest?
5. How do you build a **sticky-footer page** — footer at the bottom of short pages, pushed down naturally by long ones?
6. How do you build a **form row** where the input grows and the button doesn't?
7. How do you build a **tag/pill list** that wraps cleanly onto multiple lines?

---

## 1. The navbar

**Problem:** a header with a logo, a group of links beside it, and "logout" alone at the far right — everything on one vertical centerline. (Leaf 1's attempt (c), now with the grouping twist that `space-between` alone can't express.)

```css
.navbar {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}
.navbar .logout { margin-left: auto; }
```

**Why it works:** the container centers everyone on the cross axis (`align-items`) and declares the spacing between neighbors (`gap`). Everything naturally groups at `flex-start` — until the auto margin on `.logout` soaks up *all* the leftover main-axis space to its left, pushing just that item to the far edge. No wrappers, no `space-between` flattening your grouping. Sabotage-proof: taller logo, more links, longer names — the policies hold.

## 2. Perfect centering

**Problem:** one thing, dead center of its container — the modal, the hero, the empty state, the 404. The pattern that had a hall of shame.

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;   /* or the parent's height — something to center WITHIN */
}
```

**Why it works:** both axes get a `center` policy — `justify-content` splits main-axis leftover around the group, `align-items` centers on the cross axis. The one thing beginners forget is the third line: centering needs *room*. If the container is only as tall as its content, "vertically centered" is true but invisible. `min-height: 100vh` (viewport height, chapter 5's units) gives a full-screen stage. Works for any content, any size, changing at runtime.

## 3. Card row with equal heights

**Problem:** three pricing cards / feature boxes, side by side, equal widths and equal heights — with different amounts of text in each. (Leaf 1's attempt (b), the "inexpressible" one.)

```css
.card-row {
  display: flex;
  gap: 1.5rem;
}
.card { flex: 1; }
```

**Why it works:** equal *heights* are `align-items: stretch` — the default; you write nothing and flexbox stretches every card to the tallest. Equal *widths* are `flex: 1` on the cards: basis `0` erases the content-size differences, and equal grow shares divide the whole row evenly. This is the two halves of "equal cards" mapping exactly onto the two axes: cross axis solved by the container's default, main axis solved by the items' negotiation. The old web faked this with background images; you get it in three declarations.

*(One honest limit: a fixed row of `flex: 1` cards doesn't adapt its column count to the screen. The self-adjusting gallery is a grid recipe — leaf 6.)*

## 4. The media object

**Problem:** a fixed-size image or avatar on the left, a flexible block of text beside it filling the rest. Comments, chat messages, notification rows, search results — this shape is *everywhere* (it's the oldest named pattern in CSS lore).

```css
.media {
  display: flex;
  gap: 1rem;
  align-items: flex-start;   /* avatar rides the top of long text */
}
.media img  { flex: none; }
.media .body { flex: 1; min-width: 0; }
```

**Why it works:** the negotiation from leaf 3, verbatim — `flex: none` (`0 0 auto`) makes the avatar a rigid fixture that never gets crushed; `flex: 1` hands the text every remaining pixel. `align-items: flex-start` keeps the avatar pinned to the top instead of stretching into a weird tall strip beside long text. And `min-width: 0` is leaf 3's gotcha, pre-medicated: the moment a username or URL in that body refuses to shrink, you'd hit the classic — so the recipe ships with the fix.

## 5. The sticky-footer page

**Problem:** on a short page, the footer floats awkwardly mid-screen with white void below it. Wanted: footer glued to the viewport bottom on short pages, pushed down normally on long ones. Every multi-page site has this problem; most amateur sites visibly haven't solved it.

```css
body {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
main { flex: 1; }
```

**Why it works:** this is the leaf's one *column* pattern — the whole page becomes a flex column at least one viewport tall, so there is now vertical leftover space to negotiate. `flex: 1` on `<main>` makes it the only greedy child: it absorbs all that leftover, shoving the footer to the bottom edge. On a long page there *is* no leftover — `min-height` (not `height`) lets the column grow, and everything flows normally. Note what did the trick: same properties as pattern 3's cards, main axis rotated 90°. That's the axes model paying rent.

## 6. The form row

**Problem:** a search box or email-signup: text input and a button on one line — input stretches to fill, button stays button-sized. (You built these inputs in chapter 4; now they get a grown-up layout.)

```css
.form-row {
  display: flex;
  gap: 0.5rem;
}
.form-row input  { flex: 1; }
.form-row button { flex: none; }
```

**Why it works:** the purest illustration of `flex: 1` vs `flex: none` — one greedy child, one rigid one, straight from leaf 3's decoder table. The input takes every pixel the button doesn't need, at any container width. (One wrinkle worth knowing: `<input>` has a browser-default `width`, so `flex: 1`'s zero basis is exactly what overrides it cleanly.)

## 7. The tag/pill list

**Problem:** a variable-length set of small labels — tags, filters, skills — flowing left to right, wrapping to new lines as needed, evenly spaced in both directions.

```css
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
```

**Why it works:** `wrap` lets the line break like text; `gap` spaces items *and* lines with no trailing-margin cleanup at row ends — precisely the case where the old margin dance was at its ugliest (margins on the right *and* bottom of every pill, hacks to trim both edges). Three lines, any number of tags, forever correct. This is also your first taste of layout that *adapts to available space by itself* — leaf 6 turns that idea up to eleven.

---

## Recipes, not spells

Two habits to take from this leaf. First: **recognize before you write.** When a design lands on your desk, the professional move is naming its parts — "navbar, hero-center, card row, media objects, sticky footer" — and *then* typing. The recipes compose: a media object *inside* a card, inside an equal-height row, inside a sticky-footer page is a normal Tuesday, and each layer is just one of these seven. Second: **always be able to say why.** Every recipe above earns its lines from the same small vocabulary — axes, policies, negotiation. If you can rebuild a recipe from the *why*, you own it; if you can only paste it, you'll be helpless the first time a design deviates by one requirement. (And one look ahead you've earned: these seven recipes map almost word-for-word onto Tailwind's utility classes — when you meet `flex items-center gap-4` in layer 5, you'll recognize pattern 1 mid-sentence.)

---

## The mental model to keep

> **Daily layout work is pattern recognition over a vocabulary of seven: navbar (auto-margin push), centering (both axes `center` + room), equal cards (`stretch` free + `flex: 1`), media object (`none` beside `1`), sticky footer (the column version), form row (`1` vs `none`), tag list (`wrap` + `gap`). Each is 3–6 lines, and each is explainable in axes-and-negotiation terms — that explainability is what makes it yours.**

---

## Exercises — show me

These go into your real `~/web/` site, not the lab — this is the leaf where the site's layout starts becoming permanent.

1. **(Q1)** Upgrade your site's navbar to the full pattern: logo, grouped links, one link auto-margin-pushed to the far edge. Then sabotage it — double the logo size, add two links — and show me nothing breaks. Say which declaration absorbed each change.
2. **(Q2)** Build a full-viewport hero or "coming soon" section on one page, content dead-centered. Remove the `min-height` live in DevTools and explain what you see (and why centering "stopped").
3. **(Q3)** A three-card row on your site (projects, hobbies, anything) with visibly unequal text: equal widths, equal heights. Point to the line responsible for each of the two equalities — one of which isn't written anywhere.
4. **(Q4)** A list of at least three media objects (e.g. fake testimonials or a reading list with covers). Include one with a single unbroken long word in the body to prove your `min-width: 0` is doing its job.
5. **(Q5)** Sticky-footer *every* page of your site. Show me a short page (footer glued to viewport bottom) and a long page (footer pushed down past the fold) — same CSS. Explain where the leftover space went on each.
6. **(Q6)** An email-signup form row on your contact page: input grows, button doesn't. Resize the window and narrate who's absorbing the change.
7. **(Q7)** A skills/interests tag list, 10+ pills, wrapping cleanly. Show me there's no spacing hack at the row edges — then say which single property replaced the old margin dance.
8. **(all)** Composition check, out loud: open any real site you admire, and name at least four of the seven patterns on its front page. (They're there.)
