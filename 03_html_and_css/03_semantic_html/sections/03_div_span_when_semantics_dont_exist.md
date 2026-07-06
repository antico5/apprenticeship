# div & span — the unmarked boxes

*Part of Layer 3 — The Web's Materials · Chapter 3: Semantic HTML · reading time ~20–30 min · build every example in real files.*

Two sections ago, `<div>` played the villain: div soup, meaning lost, machines left guessing. So here's the uncomfortable follow-up. Open DevTools on any professionally built site — one with impeccable landmarks and headings — and you'll still find it *full* of divs. Are the professionals cheating?

No. The lesson was never "div bad." The lesson was "div *instead of a meaningful element* bad." HTML's vocabulary is finite — around a hundred elements — and real pages constantly need groupings that no element describes: a card, a wrapper, a badge, a highlighted word. For those, HTML gives you two deliberately meaningless containers, and knowing **when reaching for them is correct** is as much a part of the craft as knowing the semantic vocabulary.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. If semantic elements are the professional standard, what legitimate jobs do `div` and `span` have — and what's the difference between the two?
2. What's the decision order for choosing an element, and where in that order do `div`/`span` sit?
3. What are `class` and `id`, what are the rules for each (uniqueness, reusability), and what do they connect to?
4. Why should a class be named for what something **is**, never for how it **looks**?
5. What are `data-*` attributes (recognize-only for now)?
6. `div` vs `section`: what's the one-question test?

---

## Two boxes with no label

> **You need to group three elements together — but the group isn't a section, an article, a nav, or anything else with a name. What do you use?**

Exactly this case is why `div` and `span` exist. They are **generic containers**: boxes that group content while *deliberately claiming nothing* about what's inside. Think of the semantic elements as labeled boxes in a workshop — "screws," "fuses," "drill bits" — and `div`/`span` as the plain unmarked boxes you use when no label applies. An unmarked box isn't a mistake. A screwdriver thrown in the "fuses" box is. So is relabeling nothing and dumping *everything* into unmarked boxes — that's the soup.

The difference between the two is about *where* they group:

- **`<div>`** groups at the **block** level — whole elements: a heading plus image plus paragraph bundled into a card, a wrapper around a group of cards. On its own line, like `p` or `h2`.
- **`<span>`** groups at the **inline** level — a stretch of text *within* a line, without breaking the flow: one word you'll want highlighted, a price inside a sentence. The inline counterpart, like `a` or `strong`.

(You met block vs inline informally in chapter 2; it becomes a precise, central concept in the box model chapter. For now: `div` wraps paragraphs, `span` wraps words.)

And here's the honest subtlety: their *meaninglessness is the feature*. When a screen reader meets your `div`, it announces nothing — no landmark, no role, just the contents. That's precisely what you want when the grouping exists only for visual arrangement: a wrapper that means nothing *should* be silent. `div` and `span` are how you group things without lying about them.

Which raises the obvious next question: an unmarked box surrounded by other unmarked boxes — how do you refer to *this particular one*?

---

## Naming your boxes: `class` and `id`

> **You have four divs in a file. Next chapter, CSS will need to style *the card ones* differently from *the wrapper*. How do you tell them apart?**

You label them yourself, with two attributes that work on **every** HTML element (not just divs — that's just where you'll use them most):

**`class`** — a reusable label. Any number of elements can share a class, and one element can carry several (space-separated):

```html
<div class="card">
  <h3>Week 3: The Dough Finally Rose</h3>
  <p>After two failed batches...</p>
</div>
<div class="card featured">
  <h3>Week 1: Everything Went Wrong</h3>
  <p>I began with confidence and...</p>
</div>
```

Two cards; the second is *also* featured. Classes are how you say "these things are of the same kind" — and "kind" is exactly what styling attaches to.

**`id`** — a unique name. **At most one element per page** may carry a given id:

```html
<section id="contact">
  <h2>Contact</h2>
  ...
</section>
```

The rules in one line each: **class = category, many-to-many. id = proper name, one per page, exactly once.**

You've already *used* ids, whether you noticed or not: chapter 2's fragment links. `<a href="#contact">` jumps to the element with `id="contact"` — that's the id doing real work today, before CSS even enters. And here's the bridge to next chapter: **CSS selectors will target elements by these names.** `.card` will mean "every element with class card"; `#contact` will mean "the element with that id." The labels you write now are the hooks styling grabs later — which makes *what you name them* suddenly matter a great deal. The professional default: reach for `class` almost always; save `id` for when something genuinely is the-one-and-only (a fragment-link target, and later, form label wiring in chapter 4).

---

## Name by meaning, never by appearance

> **You're adding a class to a paragraph that warns about something, and the design shows warnings in red. `class="red-text"` or `class="warning"`?**

`warning`. Every time. And the reason is a small story you should keep.

You ship the site with `class="red-text"` sprinkled across twenty files. Six months later the client rebrands: warnings are now orange on a dark badge. Your two options are both bad — rename the class in twenty files, or change the style so that everything called `red-text` is now… orange. Real production stylesheets are littered with exactly that lie, and every future reader pays a small tax of confusion. The class named `warning` survives the rebrand untouched: what the content *is* didn't change; only how warnings *look* did — and that's one line in one stylesheet (you'll feel this fully in chapters 5 and 9).

Recognize this? It's the meaning-vs-appearance line from section 1, now applied to **names you invent**. HTML's designers chose `h1` over `big-text`; you're making the same choice at your scale, every time you write a class. And it's the same muscle that section flagged for React: `red-text` people write `<RedBox>`; `warning` people write `<AlertBanner>`. Some quick calibration:

| Appearance-named (avoid) | Meaning-named (do) |
|---|---|
| `red-text` | `warning` |
| `big-box` | `card`, `hero` |
| `left-column` | `sidebar` |
| `green-button` | `confirm-action` |
| `small-gray` | `metadata`, `caption` |

(One honest asterisk for later: utility-CSS systems like Tailwind — Layer 5 — deliberately name by appearance, for reasons that will make sense only after you've written a lot of CSS. Different tool, different tradeoff, *after* this instinct is trained. In your hand-written HTML and CSS: meaning, always.)

A one-paragraph aside while we're on attributes: you'll also meet **`data-*` attributes** in the wild — `data-post-id="42"`, `data-state="open"`. They're the sanctioned way to attach *custom machine-readable data* to an element, invisible to the user; they exist almost entirely for JavaScript to read, so they become useful in Layer 4. Today: recognize them, don't reach for them.

---

## `div` vs `section` — the one-question test

> **You're wrapping a chunk of the page. Generic box or `section`?**

You have both litmus tests already; this just lines them up into the decision you'll actually make daily. **Would this grouping carry a natural heading — is it a named *part* of the content?** Then `section`. **Is it a box that exists only so you can arrange or style things — would a heading on it be absurd?** Then `div`. Nobody writes a heading for "the wrapper that centers the page" — that's a `div` with a class, and correctly so.

Which gives you the full decision order for *any* element choice, the summary of this whole chapter so far:

1. **Is there a semantic element for what this *is*?** (`nav`, `article`, `time`, `table`…) → use it.
2. **Is it a titled part of the content?** → `section` with its heading.
3. **Neither — it's grouping for arrangement's sake?** → `div` (block) or `span` (inline), with a meaning-named class.

Reaching step 3 honestly is professional. Starting at step 3 is soup.

---

## The mental model to keep

> **`div` and `span` are the unmarked boxes: correct exactly when no label applies, silent to machine readers by design.** You tell your boxes apart with `class` (a category — reusable, shareable) and `id` (a proper name — one per page), and those labels are the hooks CSS grabs next chapter. Every name you invent gets the same discipline HTML's own vocabulary follows: say what it **is**, never how it **looks** — looks change, meaning survives.

---

## Exercises — show me

All in `~/web/`, shown live. Each is tagged to the question(s) it proves.

1. **(Q1, Q3)** In your `posts.html`, wrap each article teaser's markup in nothing — but give each `article` a `class="post-teaser"`, and mark one of them as also `featured` (two classes, one element). Then add a `span` inside one paragraph around a single phrase you'll later want to highlight, with a meaning-named class. Tell me: why is the phrase a `span` and not a `div`?
2. **(Q3)** Give the sections of your `about.html` (or equivalent) ids, and build a small "On this page" list of fragment links at the top that jumps to each. Demonstrate the jumps in the browser, and tell me the two rules that make an `id` different from a `class`.
3. **(Q4)** Here are four classes: `blue-banner`, `price`, `bold-small`, `sold-out`. Sort them into appearance-named vs meaning-named, then rename the bad ones for a plausible purpose. Finish with the one-sentence story of what happens to `class="red-text"` when the client rebrands.
4. **(Q2, Q6)** Audit your own `index.html` out loud, element by element, against the three-step decision order: for each wrapper you have (or are tempted to add), say which step it landed on and why. If you find a `div` that should be a `section` — or the reverse — fix it and tell me which test decided it.
5. **(Q5)** Open a big real site, find a `data-*` attribute in the Inspector (they're everywhere), read me its name and value, and tell me in one sentence who that attribute is *for*.
6. **(Q1)** The trap question, answered with files open: your `soup.html` is all divs and it's wrong; a professional page is *full* of divs and it's right. State the difference in one sentence.
