# The cascade, specificity, and inheritance — who wins, and why your rule didn't apply

*Part of Layer 3 — The Web's Materials · Chapter 5: CSS Fundamentals · reading time ~35–45 min · build every example in real files — predicting winners on paper first.*

It's going to happen this week, if it hasn't already: you write a rule, save, F5 — and nothing changes. The selector is right; you check it three times. The property is spelled correctly. The stylesheet is loading — you verified in the Network tab like section 1 taught you. The rule is *there*. The browser is simply… not using it.

Nothing is broken. Your rule lost a fight you didn't know was happening. Multiple rules routinely target the same element — your `body` color rule and your `.warning` class and your `nav a` rule can all have opinions about one link — and the *C* in CSS, **cascading**, is the algorithm that resolves every such fight, deterministically, every time. Most developers never learn the algorithm; they cope by adding `!important` and random extra selectors until something sticks. You're going to learn the actual rules of the game. This is the single highest-leverage section in the CSS half of this unit: once the cascade is a machine you can run in your head, "why didn't my rule apply" stops being a mystery and becomes a two-minute lookup.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. When two rules set the same property on the same element, what does the browser compare, in what order, to pick a winner?
2. How do you compute a selector's specificity, and given two selectors, can you predict the winner on paper?
3. Why do over-specific selectors make a stylesheet painful to maintain — and what's the flat-specificity instinct?
4. What does `!important` actually do, and why is it almost always the wrong tool?
5. Which properties inherit from parent to child, which don't, and why does that split make sense?
6. What do the values `inherit`, `initial`, and `unset` mean?
7. How do you use DevTools to see the whole fight — every rule that targeted an element, who won, and who got crossed out?

---

## The fight, and the referee's checklist

First, be precise about what's being fought over. The unit of conflict is not the rule — it's the **declaration**. If one rule sets `color` and another sets `font-size`, there's no conflict; the element gets both. The fight only exists when two declarations set **the same property on the same element**:

```css
p { color: darkslategray; }
.warning { color: crimson; }
```

```html
<p class="warning">Disk almost full.</p>
```

Both rules match this element; both declare `color`. The browser must pick exactly one — rendering can't average them. Its checklist, in strict order, moving to the next step only on a tie:

1. **Origin and importance.** Whose CSS is it — the browser's built-in defaults, the user's, or yours (the author's)? Author styles beat the browser's defaults; that's why your `h1` rule overrides the browser's built-in `h1` styling at all. (`!important` lives at this level — later.) Among your own rules, this step is always a tie, which is why you can mostly forget it.
2. **Specificity.** Compare the *selectors*: the more specific one wins. This is the step that decides most real fights, and the next part of this section.
3. **Source order.** Still tied? **The declaration that comes later wins.** Later in the file, or in a later-linked stylesheet.

Run the checklist on the example: same origin — tie. Specificity: `.warning` is a class selector, `p` is an element selector; the class is more specific. **Crimson wins**, regardless of which rule comes first in the file. Order never even got consulted.

But when specificity ties, order is everything:

```css
.btn { background: steelblue; }
.btn { background: seagreen; }
```

Same selector, same specificity — the later one wins; buttons are green. This is why a stylesheet reads as *general first, exceptions later*: your base rules at the top, refinements below, each later equal-strength rule consciously overriding. Source order is a feature you compose with, not noise.

That's the whole referee. Everything that ever puzzled you about CSS conflicts is inside step 2 — so let's make it computable.

---

## Specificity: the scoring system

> **"More specific wins" — fine. But is `nav a:hover` more specific than `.nav-link`? You need numbers, not vibes.**

The browser literally computes a score for every selector. Count three things and write them as a triple **(ids, classes, elements)**:

- **a — id selectors**: each `#id` in the selector.
- **b — class-level selectors**: each `.class`, each `[attribute]`, each `:pseudo-class`.
- **c — element-level selectors**: each element name, each `::pseudo-element`.

(`*` and combinators — space, `>`, `+`, `~` — count nothing.)

Compare triples **left to right, position by position — they don't add up across positions**: more ids wins outright; tie on ids, more classes wins; tie on both, more elements. Crucially, a single id beats *any* number of classes — (1,0,0) beats (0,99,0) — and a single class beats any number of elements. It's not arithmetic, it's a hierarchy: like comparing version numbers, where 2.0.0 beats 1.99.99.

Score what you've been writing:

| Selector | (ids, classes, elements) | Why |
|---|---|---|
| `p` | (0, 0, 1) | one element |
| `nav a` | (0, 0, 2) | two elements |
| `.warning` | (0, 1, 0) | one class |
| `.btn.btn-danger` | (0, 2, 0) | two classes |
| `[type="email"]` | (0, 1, 0) | attribute counts as class-level |
| `a:hover` | (0, 1, 1) | pseudo-class + element |
| `nav .active > a` | (0, 1, 2) | one class, two elements |
| `#site-nav a` | (1, 0, 1) | the id dominates |
| `p::first-line` | (0, 0, 2) | pseudo-element counts as element-level |

Now the fights resolve on paper. `nav a:hover` (0,1,1) vs `.nav-link` (0,1,0): tie on ids, tie on classes, `nav a:hover` has more elements — it wins. `#site-nav a` (1,0,1) vs `.nav-link.external:hover` (0,3,0): the id wins, and no quantity of classes will ever change that.

And **above the whole triple sits inline `style=""`** — it outranks any selector, effectively a fourth position to the left of ids. Now section 1's warning has its mechanism: an inline style can't be overridden from your stylesheet by any selector at all, which is exactly why hand-written inline styles are a trap. Rank the levels once and keep them:

> **inline > id > class/attribute/pseudo-class > element** — and within each, count; across levels, never.

This is also section 2's "ids are too strong," now with numbers. Style something as `#sidebar a` and every future adjustment must *also* drag an id into its selector just to compete. One id selector in a stylesheet breeds more — strength escalates, it never de-escalates.

### Why over-specific selectors hurt

Specificity you don't need is debt. Consider `div.content ul.menu li a.link` (0,3,4) where `.menu a` (0,1,1) would have matched the same elements. The over-specific version:

- **Locks out future changes.** Every override must now match or beat (0,3,4) — so overrides grow even longer selectors, and the stylesheet ratchets upward until someone reaches for `!important`.
- **Welds styling to structure.** That selector encodes "an `a` with class `link`, inside an `li`, inside a `ul.menu`, inside a `div.content`." Restructure the HTML slightly — the styling silently detaches. Remember chapter 3: markup changes; meaning-named classes endure.
- **Lies about intent.** `.menu a` says *what* you meant. The long chain says *where things happened to be* the day you wrote it.

So professionals develop the **flat-specificity instinct**: keep almost every selector at (0,1,0) — single class — or close to it, and let *source order* (deliberate, readable, top-to-bottom) settle the rest. When everything is one class deep, nothing needs to escalate; overriding is as simple as writing the next rule. File this instinct away carefully: layers from now, you'll meet Tailwind, where *every* selector is a single class and specificity wars are simply impossible by construction. That design will look like magic unless you remember this paragraph — it's just the flat-specificity instinct, enforced.

### `!important`: the nuclear override

> **There's a keyword that makes any declaration win. Why isn't it the answer to everything?**

```css
.warning { color: crimson !important; }
```

`!important` hoists a declaration to step 1 of the checklist — importance — which is evaluated *before* specificity. An important declaration beats any normal one: ids, inline styles, everything. Total victory.

And that's precisely the problem. The cascade is a *conversation* — general rules speak first, specific rules refine them, later rules override earlier ones. `!important` ends the conversation. The next developer (you, in three weeks) writes a correct, well-scoped rule and it inexplicably loses to a shout from another file. Their only recourse: another `!important`, and now the fights are between important declarations — resolved by specificity and order *again*, but with the entire normal cascade dead beneath them and no levels left to escalate to. That's the arms race, and every mature codebase that fell into it carries the scars.

The discipline: **when your rule loses, find out why it lost** — DevTools makes this a two-minute job, see below — **and fix the actual cause**: tighten the selector honestly, move the rule later, or flatten the offending over-specific selector. Legitimate `!important` uses are rare and defensive (overriding third-party CSS you can't edit, certain accessibility user-styles). In your own stylesheet, treat every `!important` as a comment reading *"I didn't understand the cascade here."*

---

## Inheritance: the styles you never wrote

> **You styled `body { color: darkslategray; }` in section 1 — one rule — and every paragraph, heading, and list item on the page turned dark gray. No selector of yours matched those elements. Who styled them?**

Inheritance did — the third mechanism, and it's not a fight at all. Some properties, if you don't set them on an element yourself, **flow down from the parent** through the tree. Your `body` rule set `color` on one element; every descendant without its own `color` inherited it, level by level, all the way down to the deepest `<span>`.

Which properties inherit is not arbitrary — there's a clean logic to the split:

- **Text-ish properties inherit**: `color`, `font-family`, `font-size`, `font-weight`, `line-height`, `text-align`, `list-style`… Imagine they didn't: you'd set the font on `body` and then re-declare it on `p`, `li`, `td`, `span`, `a`, `strong` — every text-bearing element, forever. Text style is an *ambient* property of a document; a `<strong>` inside a paragraph should obviously render in the paragraph's font. Inheritance is the sane default.
- **Box-ish properties don't inherit**: borders, backgrounds*, padding, margin, width, and their kin. Same thought experiment, reversed: put a border on a `<section>` and imagine every paragraph, list, and link inside sprouting its own copy of that border. Layout properties describe *one box*; propagating them would be chaos.

The rule of thumb: **if it's about text, it flows down; if it's about the box, it stays put.** (*Backgrounds don't inherit but usually look like they do — children are transparent by default, so the parent's background shines through. Different mechanism, same visual result; DevTools will show you which is which.)

You can also steer inheritance explicitly — three keyword values every property accepts:

- `inherit` — take the parent's value, *even for properties that normally don't inherit*. E.g. a form control: `button { font: inherit; }` — buttons and inputs don't inherit fonts by default (browsers give them their own), which is why your form controls are ignoring your site font right now. That one line fixes it; it's in the exercises.
- `initial` — reset to the property's specification default, ignoring the parent and everything else.
- `unset` — "be natural": behaves as `inherit` for inheriting properties, `initial` for the rest.

You'll use `inherit` occasionally and the other two rarely — but recognize them when you read real stylesheets.

One boundary to keep crisp: **inheritance is not the cascade.** The cascade picks a winner among *declarations that target an element*. Inheritance fills the gaps when *nothing targets it*. Any matched declaration — however weak its selector — beats inheritance: mark a paragraph `class="note"` with `.note { color: gray; }`, and no amount of `color` on `body` or a wrapping `div` will out-shout it. Inherited values aren't in the fight at all; they're what happens when there is no fight.

---

## DevTools: watching the referee work

> **All of this happens invisibly inside the browser. Where can you actually *see* a fight — every contender, every score, the winner?**

Right-click any element on your site → Inspect (chapter 1's move), and look at the **Styles** panel. It is, literally, the cascade printed out:

- **Every rule that matched this element**, listed **winner-first** — top entry beats the ones below. Each shows which file and line it came from (`styles.css:12`) — your rules — down through to the browser's built-in defaults at the bottom (labeled as the *user agent stylesheet* — that's origin, step 1 of the checklist, visible on screen: your rules always listed above it).
- **Crossed-out declarations.** This is the money feature. A struck-through declaration *matched but lost* — hover it and DevTools tells you it was overridden. Your missing rule from this section's opening story? It's here, crossed out, with the rule that beat it sitting right above. The mystery, dissolved in one glance.
- **Inherited values**, in their own labeled section (*"Inherited from body"*), so you can trace exactly which ancestor a font or color flowed down from.

Then switch to the **Computed** tab: no rules, no fights — just the **final answer** for every property, after the cascade and inheritance have fully run. Search for the property you care about, expand it, and DevTools shows every rule that competed for it and which one won. Styles is the courtroom; Computed is the verdict.

From today, this is your debugging protocol for every "CSS isn't working" moment — the same *inspect first, then ask* discipline from Layer 1:

1. Inspect the element.
2. Find your rule in the Styles panel. **Not there at all?** It's not a cascade problem — the selector doesn't match (typo, case, wrong tree relationship) or the file isn't loading.
3. **There but crossed out?** Read who beat it, score both selectors, and now you *know* the fix: flatten the winner, or move/strengthen yours honestly.

Two minutes, every time, no guessing. Section 6 turns this panel into a full live-editing workflow; for now, master the read.

---

## The mental model to keep

> **Every property on every element gets its value from exactly one place, chosen by a deterministic referee.** If declarations compete: origin/importance, then specificity — inline > id > class > element, compared position by position — then source order, later wins. If nothing targets the element: text-ish properties flow down from the parent, box-ish ones don't. Keep your own selectors flat (one class deep) so order does the work, treat `!important` as a confession, and when anything surprises you, the Styles panel shows the whole fight — contenders, scores, and the crossed-out losers.

Nothing in CSS "randomly works" from here on. It only ever works for one of these reasons.

---

## Exercises — show me

The point of these is *prediction*: commit to an answer on paper **before** the browser shows you. Keep working in `~/web/`.

1. **(Q2)** Score these on paper as (ids, classes, elements): `header nav a`, `.site-nav .active`, `#main .card p`, `a:hover::after`, `input[required]:invalid`. Then, for three pairs of your choice, tell me the winner and why. We'll check them together in DevTools.
2. **(Q1)** In `styles.css`, write two rules with the *same selector* setting different background colors for `.btn`. Predict the winner, verify, then swap their order in the file and verify again. One sentence: which step of the checklist decided this fight?
3. **(Q1, Q2)** Rig a three-way fight: give one element on your site an inline `style="color: ..."`, an id-based rule, and a class-based rule — three different colors. Predict the full ranking before reloading. Then remove the inline style and predict again. Show me the Styles panel at each stage, pointing at the crossed-out losers.
4. **(Q3)** Find (or write) the most over-specific selector in your stylesheet and flatten it to a single meaningful class with identical visual results. Then explain: what future change did the flat version just make easier?
5. **(Q4)** Make a rule win with `!important`, then defeat it *without* using another `!important` — by fixing the actual cause. Walk me through what you changed and which cascade step now decides the fight. Finish with one sentence on why the arms race version would have been worse.
6. **(Q5, Q6)** Predict, then verify in DevTools: which of these flow from `body` down to a nav link — `color`, `font-family`, `border`, `line-height`, `padding`? Then explain why your form's `<button>` ignores the body font, and fix it with `font: inherit`. Show me the button before and after.
7. **(Q7)** Break something on purpose: write a plausible rule for an element on your site that silently fails (bad case in the class name, a child `>` where the tree has an extra level — your choice). Then run the three-step protocol in DevTools out loud for me: is the rule absent or crossed out, what does that distinction tell you, and what's the fix?
