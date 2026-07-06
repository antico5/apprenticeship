# Milestone 3 — Responsive & accessibility: earning every screen and every user

*Part of Layer 3 — The Web's Materials · Chapter 10: Build — Capstone · working time varies · this is a build, not a read.*

The site is designed — on your screen. Milestone 3 is where it earns everyone else's: the phone in the taxi, the tablet in bed, the teammate who navigates by keyboard, the visitor who needs 200% zoom, the one whose settings say *please, no motion*. None of this is new material — [chapter 8](../../08_responsive_design/index.md) and the accessibility thread gave you every tool. This is the pass where you run them **systematically, as checklists**, on a real site — which is exactly how responsive-done and accessible-done get verified at the studio, because "I looked and it seemed fine" is how broken sites ship.

---

## Questions you'll be able to answer

What you'll prove at this gate:

1. Can you take a site to honest mobile-first — and refactor your own media queries when they've drifted desktop-ish?
2. Can you run the three-width pass on every page and fix everything it catches — layout, nav, tables, type, images?
3. Can you make images responsible: sized fluidly, served in the right resolution, loaded lazily where it counts, and reasonable on disk?
4. Can you run a full accessibility checklist — contrast, alt, labels, focus, motion, zoom — and get it all green, with evidence?

---

## The mobile-first re-audit

> **Milestone 2 happened at desktop width. Be honest: which way do your media queries point?**

Open `styles.css` and look at every `@media`. If your *layout-bearing* queries are `max-width` — desktop as the default, phone as the exception — you built desktop-first, which is the natural drift when the browser window was wide all milestone (a lone `max-width` one-off for a single show/hide tweak is fine — this is about the queries that carry your layout). Now restructure: base styles describe the **narrow** layout, `min-width` queries **add** complexity as space appears ([chapter 3 of chapter 8](../../08_responsive_design/sections/03_media_queries.md)).

And here's the honest paragraph: this refactor is not punishment for a mistake — **it's one of the most instructive exercises in the unit, and it's half the reason the milestones are ordered this way.** Inverting your own queries forces you to discover, rule by rule, what your *actual* baseline is: how much of the desktop layout was structure, and how much was decoration a phone never needed. Most rules, you'll find, belong in the base — the fluid foundations were doing the work all along, and the queries only ever needed to carry the genuine structural changes: the grid gaining columns, the nav spreading out, the type stepping up. Professionals refactor styling code exactly like this, regularly, on sites they wrote themselves. Feeling the difference between "works at phone width" and "*built from* phone width" in your own file is worth more than ten correct-first-time tutorials.

Set DevTools device mode to 360px and work upward. If milestone 2 was cleaner than you feared — congratulations, verify it and move on. The audit is mandatory; the suffering is optional.

## The three-width pass — every page, no exceptions

The [chapter 8](../../08_responsive_design/sections/05_testing_and_patterns.md) discipline, now formal: **~360px, ~768px, ~1280px — every page, including `thanks.html`.** At each width, on each page, check: no horizontal scrollbar, no overflowing text or images, tap targets that a thumb can hit, line lengths that stay readable, spacing that doesn't collapse or balloon. Fix what each width catches before moving to the next page. Between the named widths, drag the handle slowly across the whole range once per page — breakpoints are where you *chose* them, but content breaks wherever it wants.

Known fronts, with their chapter answers:

- **The nav at 360px.** [Chapter 8](../../08_responsive_design/sections/05_testing_and_patterns.md) was honest with you: the hamburger's open/close is JavaScript's territory, and you're not allowed any. Your no-JS answers: let the links `flex-wrap` onto a second row; or stack the nav vertically below the logo at narrow widths; or trim to icons/short labels. Wrapping is the recommended default — honest, robust, zero cleverness. What's *not* acceptable: a nav that overflows, truncates, or traps focus. When you feel how much you want that hamburger — good. That's [Layer 4](../../../index.md) being set up as relief, one more time.
- **The table.** Wide data doesn't compress; it scrolls — *inside its own box*. Wrap it (`<div class="table-wrap">` with `overflow-x: auto`) so the table pans while the page never grows a horizontal scrollbar. The pattern from chapter 8's cookbook, verbatim.
- **The hero's type.** Fixed sizes that work at 1280px shout at 360px. Give the hero heading fluid type with `clamp()` ([chapter 8](../../08_responsive_design/sections/04_responsive_images_and_typography.md)): `font-size: clamp(var(--text-xl), 5vw + 1rem, 3.5rem)` — floor, flex, ceiling. Body text stays on the rem scale with its 16px floor; `clamp()` is for the display sizes.
- **The card grid** should already be handling itself — `auto-fit`/`minmax` was zero-query responsive from birth. Verify: 1 column at 360, 2-ish at 768, 3–4 at 1280.

## Responsible images

Three duties, then an eyeball:

1. **Fluid always**: `img { max-width: 100%; }` should already be in your base — verify no image can break its container at any width.
2. **The heaviest image earns `srcset`**: your hero (or whatever's biggest) gets 2–3 widths and a `sizes` hint ([chapter 8](../../08_responsive_design/sections/04_responsive_images_and_typography.md)), so a phone downloads phone-sized pixels. Prove it works in the Network tab at 360px vs 1280px.
3. **`loading="lazy"` below the fold**: project card images and anything the visitor must scroll to reach. Never on the hero — it's the first thing seen.

Then the performance-lite sanity: `ls -lh ~/web/site/images/` and *read the numbers*. Remember chapter 8's theft: a 4000-pixel photo squeezed into a 300-pixel card still ships all 4000 pixels — megabytes stolen from a visitor on mobile data, for nothing. Anything suspiciously fat gets resized to roughly its largest display size. No image budget spreadsheets at this rung; just numbers a human looked at and can defend.

## The accessibility sweep — a checklist, run like one

Not "poke around and see" — a list, executed top to bottom, every item producing evidence:

1. **Contrast**: in DevTools, check the contrast ratio on **every text/background token pair** — text on surface, soft text on surface, primary-on-surface links, button text — in **both light and dark mode**. 4.5:1 for body text is the law ([chapter 9](../../09_styling_and_polish/sections/02_color_systems.md)); dark mode is where hand-tuned palettes quietly fail.
2. **Alt review**: read every `alt` out loud with the image hidden. Does it carry the image's *job*? Decorative flourishes get `alt=""` — deliberately, not by omission.
3. **Label review**: click every form label — focus must jump to its control. Every input named, every group legended where grouping exists.
4. **Focus walk**: Tab through every page start to finish. Visible `:focus-visible` on everything interactive, order matching the visual order, nothing unreachable, nothing invisible.
5. **Reduced motion**: emulate `prefers-reduced-motion: reduce` in DevTools and confirm your transitions and animations stand down ([chapter 9](../../09_styling_and_polish/sections/04_transitions_and_animations.md)'s non-negotiable).
6. **200% zoom**: Ctrl/Cmd+`+` to 200%. Everything readable, nothing overlapping or clipped, no horizontal scroll. (Notice this is mostly free — rem-based sizing has been paying this bill since chapter 8.)

Then two closers: re-run the **W3C validator** on every page — markup changed this milestone (`srcset`, wrappers, `loading`), and "validated once in milestone 1" is not "valid now". And open the site in a **second browser** if the machine has one (Firefox next to Chromium, say) — five minutes of clicking. You're not hunting exotic bugs; you're learning the professional reflex that *your* browser is not *the* browser.

## The automated audit — before you ask a human to look

The checklist above is the work. But before you hand a site to a reviewer — mentor now, client later — you run the machine over it first. It's the studio habit: **never make a person find what a tool would have caught in ten seconds.** The tool here is **Lighthouse**, built into Chrome DevTools, no install.

Serve the site (`python3 -m http.server 8000`) and open it in Chromium — audit the *served* page, not a `file://` open, because some checks only make sense over HTTP. DevTools → **Lighthouse** tab → tick **Accessibility** and **Best Practices** (Performance and SEO are welcome, but these two are today's targets) → **Analyze page load**. You get a score out of 100 per category and, below it, the part that actually matters: a list of individual findings, each one an element it flags and a link explaining the rule. Work the list top to bottom exactly like the manual sweep — read the finding, find the element, fix the cause, re-run. Run it on every page, not just the home page; each page has its own markup and its own score. (When you want to go deeper, **axe DevTools** is the dedicated extension the accessibility world leans on — more thorough, same idea; Lighthouse is the always-there floor.)

And the honest limit, because a tool this easy is easy to over-trust: **automated checks catch only about a third of real accessibility issues.** Lighthouse can measure contrast and spot a missing `alt`, but it cannot tell you whether your `alt` text is *true*, whether your Tab order makes sense, or whether a screen reader tells a coherent story — that's what your six-item sweep is for, and it stays mandatory. **A 100 is a floor, not a diploma:** it means you cleared the mechanical bar, nothing more. A site can score 100 and still be miserable to use without a mouse. Green here buys you the right to trust the manual checklist you already ran — it doesn't replace it.

---

## The mental model to keep

> **Responsive and accessible aren't features you add — they're verdicts a checklist hands down.** One site, fluid by default, restructured by `min-width` only where structure genuinely changes; images that cost what they're worth; and every user — keyboard, screen reader, zoomed, motion-sensitive, phone-on-mobile-data — getting the full site, not a degraded one. The checklists you ran today are the same ones that will define "done" on client work; the only difference later is that someone pays for the answer.

Gate passed → [the review](./05_rubric_and_show_me.md). Bring everything.

---

## Exercises — show me

The milestone gate — run live, with DevTools open:

1. **(Q1)** Open your stylesheet and show me the media queries: the layout-bearing ones all `min-width`, narrow-first base. Tell me one concrete thing the re-audit taught you about your own CSS — "nothing, here's why" is acceptable only with the receipts.
2. **(Q2)** The three-width pass, live: every page at 360, 768, 1280 — I'm watching for horizontal scrollbars, overflow, and unreadable lines. Then drag slowly across the full range on the home page.
3. **(Q2)** Show me the nav at 360px and explain your no-JS choice — and tell me exactly what a hamburger menu would need that you don't have yet.
4. **(Q2)** The skills table at 360px: pans inside its wrapper, page scrollbar never appears. Show me the two-line CSS that does it.
5. **(Q3)** Network tab, hero image: reload at 360px and at 1280px, show me different files (or sizes) being fetched. Then scroll a page and show me a lazy image loading on demand. Then `ls -lh images/` — justify your largest file in one sentence.
6. **(Q2)** Hero heading while dragging the viewport: fluid, smooth, never absurd at either extreme. Read me your `clamp()` and name what each of the three values does.
7. **(Q4)** Run the six-item a11y checklist in front of me — contrast pairs (both modes), alt read-aloud, label clicks, the full Tab walk, reduced-motion emulation, 200% zoom. Every item green, every item demonstrated, not asserted.
8. **(Q4)** Validator clean on every page, again, live. Then the second-browser tour, if the machine has one — and tell me one difference you noticed, however small ("none that I could find" is a pass *after* the tour, not instead of it).
9. **(Q4)** Lighthouse on the served site, in front of me, every page: **accessibility ≥ 95, zero contrast errors** — and walk me through any finding you fixed to get there. Then tell me, in your own words, why a 100 still doesn't let you skip the manual sweep.
