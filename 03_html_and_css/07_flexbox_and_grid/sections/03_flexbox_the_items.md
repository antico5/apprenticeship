# Flexbox: the items — how children negotiate for space

*Part of Layer 3 — The Web's Materials · Chapter 7: Modern Layout — Flexbox & Grid · reading time ~30–45 min · build every example in real files.*

The last leaf put you in the container's chair: policies for direction, distribution, alignment, spacing. But look closely at your equal-height columns from the payoff section — the *heights* match, but the *widths* don't; each column is still sized by its own content. The container can't fix that, because "how big should each child be, and how should leftover space be shared?" is a question the **items** answer. This leaf moves control to the children: three properties that make them grow, shrink, and start from a chosen size — plus a shorthand you'll read in every codebase, one famous gotcha, and two small tools with outsized daily value.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. When a flex row has leftover space, how is it shared out — and how do `flex-grow` ratios actually compute?
2. When items *don't* fit, who gives up space and by how much (`flex-shrink`)?
3. What is `flex-basis`, and how is it different from `width`?
4. What do `flex: 1`, `flex: 0 0 250px`, `flex: auto`, and `flex: none` each mean — and which idiom solves which everyday problem?
5. Why does a flex item sometimes refuse to shrink past its content — the truncated-text classic — and what does `min-width: 0` fix?
6. How do you break *one* item out of the container's cross-axis rule (`align-self`)?
7. How can you visually reorder items without touching the HTML (`order`) — and why must you be careful?
8. What does `margin-left: auto` do inside a flex container, and why is it a one-line answer to "push this item to the far end"?

---

## Sharing the leftovers: `flex-grow`

> **The row is wider than its items. The container knows how to *place* the leftover space — but what if the items should *absorb* it?**

`flex-grow` is an item property: a unitless number saying how many **shares of the leftover space** this item takes. Default is `0` — items don't grow, which is why your playground boxes always sat at content size with space around them.

Work the arithmetic once, by hand, so it's never mystical. A 600px container; three items, each 100px of content; leftover = 600 − 300 = **300px**:

- All three set `flex-grow: 1` → three equal shares → each gets +100px → **200px each**. Equal columns.
- Grows of `1, 1, 2` → four shares, 75px per share → items become **175px, 175px, 250px**.

Two things to be precise about, because they trip everyone: the numbers are **ratios, not sizes** — `1,1,2` and `2,2,4` are identical; and the ratio applies to the **leftover space, not the final widths**. Item 3 above is *not* twice as wide as item 1 (250 vs 175) — it got twice as much of the *extra*. (The `flex: 1` idiom below is popular precisely because it erases that distinction.) Build this exact file, then verify with DevTools: hover each item and read the computed widths against your arithmetic.

---

## Surviving overflow: `flex-shrink`

> **Opposite problem: the items are *wider* than the container. Overflow? No — something quieter happens. What?**

Flex items **shrink by default**: `flex-shrink: 1`. That's why your unwrapped rows squeezed instead of spilling. The number is again a weighting — `flex-shrink: 2` gives up space about twice as readily; `flex-shrink: 0` refuses to shrink at all — and that refusal is the daily use. An avatar, a logo, an icon: things that must never be crushed get `flex-shrink: 0`, and everything flexible around them absorbs the squeeze. You don't need shrink's exact distribution formula (it also weighs item sizes); you need the policy: **by default everyone bends; `flex-shrink: 0` marks who doesn't.**

---

## The starting size: `flex-basis`

> **Grow and shrink both start from "the item's size" — but which size, exactly?**

`flex-basis` is the item's **starting size along the main axis, before growing and shrinking are applied**. The default, `auto`, means "use my `width` (in a row) if I have one, else my content size" — which is why you could ignore basis until now. So what's it *for*, if `width` seems to do the job? Two things: in a flex context **`flex-basis` beats `width`** when both are set, so it's the honest, main-axis-aware way to state a flex item's intended size (in a column it governs *height* — same property, axis-relative, like everything in flexbox); and one special value unlocks the most important idiom in flexbox: `flex-basis: 0` means "start from **nothing** — treat my *entire* size as growable space." With basis 0, there *is* no distinction between "leftover" and "final" — grow ratios divide everything, so `1,1,2` really does produce widths of 1 : 1 : 2 regardless of content. That's the missing piece for truly equal columns, and it's exactly what the shorthand's star idiom bakes in.

---

## The `flex` shorthand — read and write it like a native

> **Real codebases almost never spell out grow/shrink/basis. They write `flex: 1` or `flex: 0 0 250px`. What do these compress?**

`flex: <grow> <shrink> <basis>` — and four idioms cover ~95% of real usage:

| You write | Expands to | Meaning | The idiom |
|---|---|---|---|
| `flex: 1` | `1 1 0` | grow from **zero basis**, shrink allowed | **Equal columns** — all siblings with `flex: 1` end up identical, content be damned. The one-liner. |
| `flex: 0 0 250px` | `0 0 250px` | never grow, never shrink, exactly 250px | **The fixed sidebar / avatar / rail.** Rigid by declaration. |
| `flex: auto` | `1 1 auto` | grow and shrink from **natural size** | Flexible, but bigger content ends bigger. Compare vs `flex: 1`! |
| `flex: none` | `0 0 auto` | rigid at natural size | "Leave me alone." Buttons, icons. |
| *(default)* | `0 1 auto` | won't grow, will shrink | Why untouched items sit at content size but squeeze when tight. |

Build the comparison that makes the table stick: two identical rows of three items with very different amounts of text — `flex: 1` on everything in row one, `flex: auto` in row two. Row one: perfectly equal. Row two: flexible but proportional to content. Now you know which to reach for when a design says "three equal cards" versus "let the long one breathe." Prefer the shorthand over the longhands in your own code — it always sets all three, so you never inherit a surprising leftover value.

---

## The gotcha: the item that won't shrink (`min-width: 0`)

One paragraph, because it will eat an afternoon someday otherwise. You build a flex row with text in it, apply the single-line ellipsis recipe from the box-model chapter's [taming text](../../06_box_model_and_flow/sections/06_taming_text.md) leaf — `overflow: hidden; text-overflow: ellipsis; white-space: nowrap` — and instead the item **blows out the layout**, refusing to get narrower than its longest line. The cause: flex items get an implicit **`min-width: auto`** — "never shrink below my content's minimum size" — a well-intentioned default that overrides `flex-shrink` exactly when you want truncation. The fix is one line on the *item*: **`min-width: 0`** (or any `overflow` other than `visible` on it), which releases the floor and lets shrink and ellipsis work. Memorize the symptom → cause → fix triple: *flex item won't shrink past its text* → *implicit `min-width: auto`* → *`min-width: 0` on the item*. This is the single most-Googled flexbox bug; you now know it in advance.

---

## Three small tools with big mileage

> **One item needs to disobey the cross-axis rule. One needs to appear elsewhere. One needs to be *pushed to the far end*. Item-level answers:**

**`align-self`** — per-item override of the container's `align-items`: same values (`flex-start`, `center`, `stretch`…). The row is `align-items: center`, but one badge should ride the top edge: `align-self: flex-start` on the badge, nobody else affected. (Note the naming logic, which holds through grid too: `*-items` on the container sets the rule for all; `*-self` on one item overrides it.)

**`order`** — an integer (default `0`, lower first) that changes **visual** order without touching the HTML. Powerful, and exactly why it's dangerous: the DOM order — which is reading order for screen readers and Tab order for keyboards (chapter 3) — **does not change**. A keyboard user now tabs in an order that no longer matches what they see. The professional rule: if the order is wrong for everyone, fix the *HTML*; reserve `order` for cases where different presentations genuinely need different arrangements (chapter 8 will show one), and re-run chapter 3's keyboard test whenever you use it.

**`margin-left: auto`** — the push-apart trick. Chapter 6 taught that `margin: 0 auto` centers a block by letting auto margins soak up free space; in a flex container, auto margins on *items* do the same soaking, per item, on either axis. So in a nav where everything sits left but *logout* belongs on the right:

```css
.logout { margin-left: auto; }   /* eats ALL the leftover space to its left */
```

One declaration; the item is pushed hard to the far end and everything before it stays grouped. This beats `justify-content: space-between` whenever you want *groups* — "these five here, that one there" — rather than every gap equalized. It's a daily-driver.

---

## The mental model to keep

> **The container sets policy; the items negotiate size. Every item carries three numbers — grow (my share of leftovers), shrink (my willingness to give), basis (where I start) — compressed into the `flex` shorthand: `1` for equal partners, `0 0 <size>` for rigid fixtures, `auto` for flexible-but-natural, `none` for hands-off. Around that core: `min-width: 0` when text won't shrink, `align-self` for one rebel, `order` with a11y care, and auto margins to push things apart.**

You now hold every flexbox part. Next leaf assembles them into the seven layouts you'll build weekly for the rest of your career.

---

## Exercises — show me

In `~/web/layout-lab/`, then into `~/web/` where noted.

1. **(Q1)** Build the arithmetic file: 600px container, three 100px-basis items, grows `1, 1, 2`. *Before opening it*, tell me the three final widths; then prove them in DevTools. Then explain why item 3 isn't twice item 1's width.
2. **(Q2)** A row with an image (or fixed-size `div`) and two text blocks, container too narrow. Show me the image getting crushed, then fix it with `flex-shrink: 0` and tell me who absorbed the squeeze instead.
3. **(Q3, Q4)** The two-row comparison: identical content, `flex: 1` vs `flex: auto`. Show me the difference live and explain it using the word *basis*. Then recite from memory what `flex: 1`, `flex: 0 0 250px`, and `flex: none` each expand to.
4. **(Q4)** Build a sidebar layout: `flex: 0 0 250px` sidebar, `flex: 1` main. Resize the window: sidebar rigid, main absorbing everything. Two declarations total on the children — show me them.
5. **(Q5)** Reproduce the classic: a flex item containing one long unbroken line (`aaaa…` or a long URL) with `white-space: nowrap; overflow: hidden; text-overflow: ellipsis`. Show it blowing out the row, fix it with `min-width: 0`, and tell me the symptom → cause → fix triple in your own words.
6. **(Q6, Q8)** In your `~/web/` navbar: links grouped left next to the logo, but one "logout" link pushed to the far right with a single declaration — no `space-between`, no wrapper. Then make one badge item sit `flex-start` while the rest stay centered.
7. **(Q7)** Give three items `order` values that reverse them visually. Tab through with the keyboard (chapter 3's test) and show me the focus jumping "backwards." One sentence: when is `order` acceptable, and what's the rule otherwise?
