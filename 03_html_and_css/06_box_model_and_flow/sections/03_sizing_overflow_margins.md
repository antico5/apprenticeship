# Sizing, overflow & the margin mysteries

*Part of Layer 3 — The Web's Materials · Chapter 6: The Box Model & Flow · reading time ~35–50 min · build every example in real files.*

You know what a box is made of and where the browser puts it. Now the working questions of every real page: how big should a box *be*, what happens when its content doesn't fit, and why does vertical spacing sometimes flatly refuse to add up? This lesson holds three of CSS's most famous head-scratchers — the percentage that resolves against the "wrong" thing, the margin that silently vanishes, and the two centerings that beginners forever swap — plus the single most-used layout pattern on the entire web, which you'll build and keep: the centered content column. By the end, boxes will size the way you *meant*, and you'll know exactly which mystery you're looking at when they don't.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. With no `width` or `height` set, how big is a block box? What do `width: auto` and `height: auto` actually mean?
2. What do `min-width`/`max-width` (and their height twins) do — and what is the three-property pattern behind almost every centered content column on the web?
3. `width: 50%` — fifty percent *of what*, exactly?
4. Two stacked paragraphs each have `margin: 20px`. Why is the gap between them 20px, not 40? And where did your child's `margin-top` go on the parent's background? (Margin collapsing.)
5. How do you center a *block* horizontally, how do you center *inline content*, and why does mixing up the two never work?
6. What happens when content is bigger than its box — and what do the four `overflow` values do about it?
7. What makes a layout "breakable," and what's the first habit that protects it (starting with images)?

---

## What `auto` actually means

> **You've never given your paragraphs a width or height, and yet they've always had one. Who's been deciding?**

The defaults — and they're asymmetric in a way worth stating precisely, because everything in this lesson leans on it. For a block box:

- **`width: auto` means "fill the container."** Take the parent's width, subtract this box's own margins (and, since we're sane `border-box` people now, everything else fits inside). It is *not* "shrink to fit the content" — a three-word paragraph still claims the whole row, as you saw with the x-ray. Width flows **down** from the parent.
- **`height: auto` means "grow to fit the content."** As tall as the text inside needs, no more. Height flows **up** from the content.

Width comes from outside; height comes from inside. That asymmetry *is* web layout, and it's why the pros' instinct is: **set widths when you must, and let height alone.** Content changes — translations run longer, users crank up their font size, a client adds a paragraph — and `height: auto` absorbs all of it for free. A fixed `height: 200px` on a text card is a bug waiting for one long sentence: the text won't stop existing, it'll *overflow* (last section of this lesson shows you exactly how that looks). Fixed heights are for things that are genuinely fixed — images, icons, decorative bars — almost never for boxes holding text.

---

## Constraints, and the pattern you'll use forever

> **A hard `width: 700px` looks right on your monitor — and dies on a phone. Full `width: auto` is fine on a phone — and sprawls into unreadable 60cm lines on a desktop. How do you say "be flexible, *within limits*"?**

With constraints instead of fixed sizes. `min-width` and `max-width` (and `min-height`/`max-height`) don't set a size — they set a *fence* around whatever size the box would otherwise be: be flexible, but never wider than this, never narrower than that. A constraint beats the width it fences, every time.

And here is where it pays off. Look at almost any content site — a blog, documentation, a news article — and squint: a comfortable readable column, centered, that shrinks gracefully on narrow windows. That is *the* layout pattern of the web, it's three properties, and you're building it into `~/web/` right now:

```css
.container {
  width: 100%;
  max-width: 720px;
  margin: 0 auto;
}
```

Wrap a page's content in `<div class="container">` (or put the class on your `<main>` — the chapter 3 landmark was born for this) and read the three lines as a sentence:

- `width: 100%` — take all the room you're given… (strictly, blocks already do this via `auto`; saying `100%` makes the intent explicit and keeps working if the element isn't a plain block);
- `max-width: 720px` — …but never more than a readable line length;
- `margin: 0 auto` — and when there *is* leftover space, split it evenly left and right — which centers the column. (There's the `auto` margin the box-model lesson teased; the "why it works" is two sections down.)

Now drag your browser window narrow and wide and watch: on a phone-width window the column takes everything; past 720px it stops growing and floats serenely in the middle. No breakpoints, no media queries, no cleverness — it's *born* flexible. Add side padding (`padding: 0 16px`) so text never kisses the screen edge on mobile, and you have the exact skeleton production sites ship. This is the first pattern in your permanent toolkit: **`width: 100%` + `max-width` + `margin: 0 auto`**. It also happens to embody the whole philosophy of good CSS sizing — declare limits, not dimensions — which chapter 8 will build a worldview on.

---

## Percentages — of *what*?

> **You write `width: 50%` and get something that is visibly not half of what you expected. Fifty percent of what, exactly?**

**Of the parent.** Always the parent — never the screen, never the whole page, never the element itself. A percentage width means "this fraction of my *container's* content width," and forgetting that is the eternal confusion. One worked example, in `box-lab.html`, settles it:

```html
<div class="outer">
  <div class="inner">50% of what?</div>
</div>
```

```css
.outer { width: 400px; background: lightsteelblue; }
.inner { width: 50%;   background: gold; }
```

Your browser window is, say, 1400px wide. Is `.inner` 700px? No — it's **200px**, half of the 400px parent, and the DevTools box diagram will confirm it. Nest another 50% box inside `.inner` and it's 100px: each percentage asks *its own* parent, and the chain walks upward one level at a time until some ancestor has a concrete size (ultimately the viewport, which is why a top-level `width: 100%` does track the window).

So when a percentage "isn't working," the debugging move is always the same: stop staring at the element and go inspect **the parent** — the percentage is behaving perfectly against a parent that isn't the size you assumed. (Percentage *heights* are even more treacherous — since `height: auto` flows up from content, a child asking for "100% of parent height" is often asking a question with no answer, and the browser just ignores it. Don't fight that battle; real vertical layouts arrive with flexbox in chapter 7.)

---

## The case of the vanishing margin

> **Two stacked paragraphs, `margin: 20px` each. Bottom margin of the first: 20. Top margin of the second: 20. The gap between them: 20. Since when is 20 + 20 = 20?**

Since 1996, actually. Welcome to **margin collapsing**: when two *vertical* margins meet in normal flow, they don't add — they merge into a single margin the size of **the larger one**. 20 meets 20, you get 20. A 30 meeting a 20 gives 30, not 50. Horizontal margins never do this; it's a vertical-only, normal-flow-only behavior.

Why would anyone design that? Documents again. Think of your own stylesheet: every `h2` wants space below, every `p` wants space above — if those margins added up, every heading-paragraph seam would double its spacing and rhythm would be a bookkeeping nightmare. Collapsing lets every element state its *need* — "at least this much air" — and adjacent needs overlap instead of stacking. For prose it's genuinely elegant. For anything else, it's an ambush. Two ambushes, and you'll walk into both, so let's spring them deliberately in `box-lab.html`:

**Ambush 1 — siblings.** Two boxes, `margin-bottom: 20px` on the first, `margin-top: 20px` on the second. Measure the gap in DevTools (hover it — orange is margin): 20px, not 40. Your two margins are occupying the *same space*.

**Ambush 2 — parent and child (the "where did my margin GO" classic).** This one bends minds:

```html
<div class="parent">
  <h2 class="child">Hello</h2>
</div>
```

```css
.parent { background: lightsteelblue; }
.child  { margin-top: 40px; }
```

You expect: 40px of blue above the heading, inside the parent. You get: **no gap inside at all** — instead, the whole parent has moved down 40px, blue hugging the heading's hairline. Because the parent has no border, no padding, nothing between its top edge and the child's top edge, the child's margin-top touches the parent's margin-top — so they *collapse into one*, and the merged margin ends up on the parent's outside. The margin didn't vanish; it **leaked out**. Now add either `padding-top: 1px` **or** a `border-top` to the parent — any material at the boundary — and watch the margin snap back inside where you wanted it. (This is also, historically, one more thing people used floats and other hacks to suppress; and it's worth knowing now that inside flexbox and grid containers, margins simply *don't collapse* — chapter 7 quietly retires this whole mystery.)

You don't need the full lawyer's spec of collapsing rules. You need to *recognize* it — gap smaller than the arithmetic says, or spacing appearing outside a parent instead of inside — and you need the two practical defenses the industry actually uses:

1. **Spacing in one direction.** Pick a convention — say, every element only ever gets `margin-bottom` — and margins stop meeting each other, so there's nothing to collapse. Consistent, boring, effective.
2. **Space *inside* a box is padding's job.** Wanting air between a parent's edge and its child *is* the definition of padding, and padding never collapses. Reaching for a child's margin to do a parent's padding job is what triggered Ambush 2 in the first place.

---

## The two centerings

> **"Just center it" — the most common styling request in existence. You try `text-align: center` on the box: the box doesn't budge. Someone says use `margin: auto`; you put it on your heading text: nothing centers. Why are there two, and which is which?**

Because there are two different *things* being centered, one from each world of the display lesson:

**Centering a block box** — moving the whole rectangle to the middle of its container — is margin's job:

```css
.card {
  width: 300px;       /* must be narrower than the container… */
  margin: 0 auto;     /* …then: split the leftover space equally */
}
```

Now the auto-margin teaser pays off in full. `margin-left: auto` and `margin-right: auto` each mean "absorb the leftover horizontal space"; set both and they must split it evenly — which parks the box dead center. That's the mechanism inside your content column. Two things it needs: the box must be **narrower than its container** (a full-width block has no leftover space to split — nothing visibly moves, a classic silent failure), and it only works **horizontally** (`margin: auto auto` does not vertically center anything in normal flow; vertical centering was the running joke of CSS for two decades, and its actual solution is — say it with me — chapter 7).

**Centering inline content** — the text and other word-like boxes *inside* a block — is `text-align`'s job:

```css
.hero { text-align: center; }
```

Set on the **container**, it centers each line of inline content within it: text, links, images, inline-blocks. The container itself doesn't move an inch.

Every "centering doesn't work!" you will ever hit is one mismatch or the other: `text-align: center` aimed at a block box (it'll center the text *inside*, while the box stays put), or `margin: 0 auto` aimed at text or at a full-width box. The question to ask is always: **am I centering the box, or the words inside the box?** Box → auto margins. Words → text-align. Two tools, two jobs, zero overlap.

---

## Overflow — when content doesn't fit

> **You fixed a box's height and the client's text kept going. Where does content go when the box is too small — and who decides?**

It doesn't go anywhere — that's the shock. Make the bug on purpose:

```css
.too-small {
  height: 80px;
  width: 200px;
  border: 2px solid crimson;
}
```

Fill it with a few paragraphs of text and look: the text pours straight out the bottom of the border and keeps rendering, sitting on top of whatever comes after. Nothing clips it, nothing errors. That's the default — CSS treats *visible content* as more important than *tidy boxes*, on the theory that a messy page beats silently swallowed words. The `overflow` property is you choosing a different policy:

- `overflow: visible` — the default you just witnessed: spill out, overlap the neighbors.
- `overflow: hidden` — clip at the border, discard the view of the rest. Tidy, and quietly dangerous: nobody is told the content is gone. Use when you *know* clipping is safe (decorative images, effects).
- `overflow: scroll` — clip, but add scrollbars **always**, even when everything fits — an empty scrollbar track squatting on your design. Rarely what you want.
- `overflow: auto` — the sensible one: scrollbars **only if needed**, no scrollbars when content fits. When you truly need a fixed-size region holding unbounded content (a chat log, a code block, a long table on a narrow screen), `auto` is the answer.

Try all four on the same box and watch the policy change. One surprise to bank now so it doesn't bite later: a scrollbar has *width*, and on many systems it takes it from *inside* the element, so applying `overflow: auto` can make content subtly narrower and shift a "finished" layout. When a layout twitches a few pixels the moment a scrollbar appears — this is why.

---

## A taste of the unbreakable-layout mindset

> **Your layout is perfect — for *your* content, on *your* screen. Then reality arrives: a URL forty characters long with no spaces, a 4000px photo from the client's phone. What breaks first?**

Try both in your column, because these are the two classic grenades. The giant word: text wraps at spaces, so an unbroken `averyveryextremelylongunbrokenword...` can't wrap, and it will shove right through your `max-width` column like it isn't there — your first overflow in the wild. The giant image: an `<img>` defaults to its file's real dimensions, so a 4000px photo simply exits the 720px column and blows the page sideways.

The image grenade has a one-line pin, and it goes into `~/web/` today, right under your box-sizing reset:

```css
img {
  max-width: 100%;
  height: auto;
}
```

Read it with this lesson's eyes: *never wider than your parent* (a constraint, not a size — small images stay small), and *keep your aspect ratio while scaling*. That's the whole fix; images now bow to their container forever. This is the second line of what will grow, in [chapter 8](../../08_responsive_design/index.md), into a full philosophy: **you don't control the content or the screen — so build boxes that can't be broken by either.** Constraints over dimensions, `auto` height over fixed, `overflow` chosen on purpose. You've already started.

---

## The mental model to keep

> **Block width flows down from the parent (`auto` = fill); height flows up from the content (`auto` = fit) — so constrain widths and leave heights alone.** Percentages always ask the parent. Vertical margins in normal flow *merge* instead of adding — and leak out of unpadded, unbordered parents — so space in one direction, and use padding for space inside. Centering is two different jobs: auto margins center a *box*, `text-align` centers the *words inside* one. And when content outgrows a box it spills by default — `overflow` is you picking the policy. The pattern that ties it all together: `width: 100%` + `max-width` + `margin: 0 auto` — the centered, flexible, unbreakable column at the heart of the web.

---

## Exercises — show me

Do these in `~/web/` (the lab file for experiments, your real site for the keepers) and show me the results. Narrate the *why* — that's what proves the rung.

1. **(Q1)** In the DevTools box diagram, show me a paragraph's computed width and height with neither set in CSS. Tell me where each number "came from" — and why setting a fixed height on a text card is asking for trouble.
2. **(Q2)** Build the centered content column on your real site: `width: 100%` + `max-width` + `margin: 0 auto` (+ side padding) on your `<main>` or a `.container`. Drag the window from phone-narrow to full-wide and narrate the three properties as it responds. This one's a keeper — it stays on your site.
3. **(Q3)** Reproduce the percentage demo: a 400px parent, a `width: 50%` child, in a much wider window. Predict the child's width out loud *before* opening DevTools, then prove it. Then nest a second 50% box inside the first and predict again.
4. **(Q4)** Spring both margin ambushes: (a) two siblings with 20px-meets-20px margins — show me in DevTools that the gap is 20, not 40; (b) the leaking `margin-top` on a child inside a background-colored parent — show me the leak, then fix it two ways (padding/border on the parent; then the one-direction-margin convention) and tell me which you'd adopt as a habit.
5. **(Q5)** Two centerings, side by side: center a narrow card with auto margins, and center a heading's text with `text-align`. Then deliberately swap the tools, show me exactly how each one fails, and give me the one-question rule for choosing.
6. **(Q6)** Make a fixed-size box with too much text and cycle it through `visible`, `hidden`, `scroll`, and `auto`, telling me what policy each represents and which one you'd actually ship for a chat-log-style region — and why `scroll` almost never wins over `auto`.
7. **(Q7)** Throw both grenades at your content column: a giant unbroken word and a huge image. Show me the wreckage, then add the `img { max-width: 100%; height: auto }` rule to your site and show the image surrender. (The long word keeps its victory for now — the *Taming text* leaf later this chapter disarms it with `overflow-wrap`.)
