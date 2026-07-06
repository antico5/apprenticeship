# Milestone 2 — Style & layout: the stylesheet, in professional order

*Part of Layer 3 — The Web's Materials · Chapter 10: Build — Capstone · working time varies · this is a build, not a read.*

Your site works. Now it gets designed — and the discipline of this milestone is **order**. A beginner opens `styles.css` and starts styling whatever's on screen: a bit of hero, a bit of nav, a color here, a font there, until the file is an archaeology dig. You're going to build the stylesheet the way [chapter 9](../../09_styling_and_polish/sections/06_organizing_css.md) taught you to organize one: **tokens, then base, then layout, then components, then polish** — each layer standing on the one below, exactly like the tower you're climbing.

---

## Questions you'll be able to answer

What you'll prove at this gate:

1. Can you design a token system — colors, type scale, spacing scale — *before* styling anything, and make every later rule draw from it?
2. Can you lay out a real multi-page site with the modern tools: page scaffold, nav, an `auto-fit` card grid, a readable form?
3. Can you build components one at a time, named so a stranger could navigate your stylesheet?
4. Can you ship dark mode as a token swap, and answer "change your primary color" with a one-line edit?

---

## Tokens first — deciding, not defaulting

> **Before any element gets styled: what are this site's colors, sizes, and spaces — as a *system*?**

Create `css/styles.css` at last, link it from every page, run the red-background sanity check from [chapter 5](../../05_css_fundamentals/sections/01_what_css_is_and_how_to_apply_it.md), and then write the token block **before anything else**:

```css
:root {
  /* color system — HSL, one hue to rule them */
  --hue: 215;
  --color-primary:   hsl(var(--hue), 70%, 45%);
  --color-surface:   hsl(var(--hue), 15%, 98%);
  --color-surface-2: hsl(var(--hue), 15%, 93%);
  --color-text:      hsl(var(--hue), 25%, 15%);
  --color-text-soft: hsl(var(--hue), 10%, 40%);

  /* type scale — one ratio, applied */
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.25rem;
  --text-xl: 1.563rem;
  --text-2xl: 1.953rem;

  /* spacing scale */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 1rem;
  --space-4: 1.5rem;
  --space-5: 2.5rem;
  --space-6: 4rem;

  /* elevation */
  --shadow-1: 0 1px 3px hsl(var(--hue) 30% 15% / 0.12);
  --shadow-2: 0 4px 12px hsl(var(--hue) 30% 15% / 0.15);

  --radius: 8px;
}
```

Those values are a *shape*, not your answer — and here's the paragraph that matters: **decide, don't default.** Spend an honest hour choosing. Pick a hue that means something to you and audition it in HSL; pick a type-scale ratio and *look* at the steps together; sketch two or three palettes on a scratch page before committing (this is the personal-brand invitation from [the brief](./01_the_brief.md) becoming pixels). The difference between a site that looks designed and one that looks assembled is rarely talent — it's whether anyone actually *made* these decisions or just accepted whatever came to mind first. The system is cheap to change later precisely because it's tokens; the deciding habit is the expensive, valuable part.

From here on, one law: **no raw values below this block.** Every color, size, space, shadow, and radius in the rest of the file is a `var()`. That law is what the gate's "change your primary color" question tests.

## Base — the ground every page stands on

Next layer down the file — the rules that style *elements*, site-wide:

- The universal `box-sizing: border-box` reset ([chapter 6](../../06_box_model_and_flow/sections/01_everything_is_a_box.md)) and a margin reset.
- `body`: font stack ([chapter 9](../../09_styling_and_polish/sections/01_typography.md)), `--color-text` on `--color-surface`, `line-height: 1.6`.
- The centered content column: `max-width` + `margin-inline: auto` + side padding from the spacing scale — the [chapter 6](../../06_box_model_and_flow/sections/03_sizing_overflow_margins.md) pattern, now permanent.
- Headings on the type scale; links in `--color-primary`; images `max-width: 100%`.

Reload. Enjoy the moment: tokens plus a dozen base rules, and the site already looks 70% intentional. That ratio — most of the win from the cheapest, most systematic layer — is the lesson.

## Layout — the big boxes

Now the structural pass, page by page:

- **Page scaffold**: grid areas or a flex column with a sticky footer ([chapter 7](../../07_flexbox_and_grid/sections/04_flexbox_patterns.md)) — the footer sits at the bottom even on the short `thanks.html`. Test on exactly that page.
- **Nav**: the flex navbar pattern — logo/name left, links right (`justify-content: space-between`, `gap` from the scale). Style the `aria-current` link *now*; the current page should be visible at a glance.
- **The card grid**: `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))` with `gap: var(--space-4)` — [chapter 7](../../07_flexbox_and_grid/sections/06_grid_areas_and_placement.md)'s most-used recipe, earning its keep on your own projects. Resize the window and watch it reflow; you'll formalize that in milestone 3.
- **Form layout**: labels above inputs, a comfortable vertical rhythm from the spacing scale, inputs at a readable width — not full-window-width text fields.

## Components — one at a time, named to be found

With the big boxes placed, style components **one by one**: card, button, form field, table, hero, FAQ. Two disciplines here.

First, **the [chapter 5](../../05_css_fundamentals/sections/06_devtools_for_css.md) protocol**: for each component, prototype *live in DevTools* — tweak the padding, try the shadow, force `:hover` — and only when it's right, commit the winning declarations to the file. Never the guess-save-reload shuffle; you have a better loop, use it.

Second, **BEM-light naming** ([chapter 9](../../09_styling_and_polish/sections/06_organizing_css.md)): `.card`, `.card__title`, `.card--featured`; `.btn`, `.btn--primary`. Flat, readable, greppable. Your stylesheet is about to pass 300 lines; names and the file's layer order are what keep it a document instead of a dig site. Comment the layer boundaries (`/* ===== components ===== */`).

Give the table the readable treatment from [chapter 3](../../03_semantic_html/sections/04_tables.md)'s styling follow-ups: collapsed borders, padded cells from the spacing scale, a distinct header row, maybe zebra stripes via `:nth-child` — data you can scan, not a grid of hairlines.

## Dark mode — the token payoff

If the no-raw-values law held, dark mode is [chapter 9](../../09_styling_and_polish/sections/02_color_systems.md)'s ten-line promise:

```css
@media (prefers-color-scheme: dark) {
  :root {
    --color-surface:   hsl(var(--hue), 15%, 10%);
    --color-surface-2: hsl(var(--hue), 15%, 16%);
    --color-text:      hsl(var(--hue), 15%, 92%);
    --color-text-soft: hsl(var(--hue), 10%, 65%);
    --color-primary:   hsl(var(--hue), 75%, 62%);
  }
}
```

Flip your OS theme (or emulate `prefers-color-scheme` in DevTools) and watch the whole site cross over. If anything stays glaring white or turns unreadable, you've found a raw value that dodged the law — hunt it down and tokenize it. That hunt *is* the exercise.

## Polish — the last five percent that reads as care

The finishing pass, with [chapter 9](../../09_styling_and_polish/sections/04_transitions_and_animations.md)'s restraint: `--radius` on cards, inputs, buttons; elevation levels used consistently (cards at `--shadow-1`, rising to `--shadow-2` on hover); transitions on interactive elements only — `transition: transform 150ms ease, box-shadow 150ms ease` on cards and buttons, color transitions on links. Every hover state deliberate, every focus state visible. Nothing animating for animation's sake.

---

## The mental model to keep

> **A stylesheet is built like the tower: tokens, base, layout, components, polish — and every layer only speaks the vocabulary defined below it.** When that holds, the whole design is steerable from the top of one file: change a token, and the system follows. When it doesn't, every change is a manhunt. The gate question "change your primary color" is really asking: did you build a system, or a pile?

Gate passed → [Milestone 3](./04_milestone_3_responsive_and_a11y.md): the site earns every screen and every user.

---

## Exercises — show me

The milestone gate, demonstrated live at desktop width (small screens are milestone 3's business — but nothing may be *broken* there):

1. **(Q1)** Scroll me through `styles.css` top to bottom: tokens, base, layout, components, polish, in that order, boundaries commented. Then defend two decisions: why this hue, why this type ratio — "I liked it" is a fine *ending* to the answer, but not the whole answer.
2. **(Q4)** I ask: *"Change your primary color."* You make **one edit**, reload, and the whole site follows — buttons, links, nav, focus rings. If you touch two lines, the gate fails and we find the leak together.
3. **(Q1)** Grep-proof the law: search your stylesheet for raw `hsl(`, `px`, and `rem` values *below* the token block and justify every single hit (there are legitimate ones — `1px` borders, media queries; you should know which and why).
4. **(Q2)** Show me the scaffold holding on `thanks.html` — footer at the bottom of a near-empty page. Then the nav: which page am I on, without hovering anything?
5. **(Q2)** Resize the window at the projects page and show me the card grid reflowing on its own — then tell me which two CSS functions make that happen with zero media queries.
6. **(Q3)** Open DevTools on a card and restyle it live — nudge the shadow, the padding — then show me the exact lines in the file where the real version lives, found by its BEM name in under ten seconds.
7. **(Q4)** Flip the OS (or emulated) color scheme in front of me. Whole site crosses cleanly — text readable, surfaces layered, primary still visibly *your* primary. Show me the swap in the code: tokens only.
8. **(Q3)** Tab and hover through every interactive element — links, nav, buttons, inputs, cards, `summary`. Every one responds to hover *and* shows a clear `:focus-visible` state. Anything inert gets fixed before the gate closes.
