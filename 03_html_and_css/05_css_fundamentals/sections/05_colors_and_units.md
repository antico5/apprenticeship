# Colors and units — the vocabulary of values

*Part of Layer 3 — The Web's Materials · Chapter 5: CSS Fundamentals · reading time ~30–40 min · build every example in real files.*

So far you've been writing values on borrowed intuition: `darkblue` because the keyword exists, `32px` because it looked about right. That carries you surprisingly far — and then it stops. You want *your* blue, not one of the named ones. You want a hover state that's "the same blue, slightly darker," and you have no idea how to say *slightly darker* in code. You bump the base font size and nothing else follows, because every size in your stylesheet is a hard-coded pixel count with no relationship to anything.

The properties were never the hard part. The *values* are a vocabulary of their own — several ways to write a color, half a dozen ways to write a length — and each exists because it answers a question the others can't. This section gives you the vocabulary and, more importantly, an opinion about when to use which.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What are the ways to write a color — keywords, hex, `rgb()`, `hsl()` — and how do you read each?
2. Why do designers think in HSL, and what do hue, saturation, and lightness each control?
3. What's the difference between alpha and `opacity`?
4. What is a CSS pixel, actually?
5. What are `em` and `rem` relative *to*, and what's the compounding gotcha that makes `rem` the sane default?
6. `%` is "relative" — relative to *what*? And what are `vw`/`vh`?
7. Given a property — font size, border, layout width — which unit should you reach for, and why does `0` need no unit?
8. What does `calc()` let you express that no single unit can — and when do you reach for `min()` vs `max()`?

---

## Colors: four spellings, one idea

> **`darkblue` isn't your brand's blue. Out of ~16 million colors a screen can show, how do you name the exact one?**

Every color on a screen is a mix of red, green, and blue light. All the CSS color syntaxes are just different spellings of that mix.

**Keywords** — `darkblue`, `crimson`, `whitesmoke`… about 150 predefined names. Great for examples and quick experiments (this chapter uses them on purpose); too coarse for real design. Two special ones matter: `transparent`, and `currentColor` (the element's own text color — handy for borders that match text).

**Hex** — the workhorse spelling you'll see everywhere:

```css
color: #1a3c6e;
```

`#rrggbb`: three pairs of hexadecimal digits — red, green, blue — each pair running `00` (none) to `ff` (full). Hexadecimal is base 16 (digits `0–9` then `a–f`), so each pair covers 0–255. You don't need to *compose* hex in your head — pickers do that — but you should *read* it: `#000000` black, `#ffffff` white, `#ff0000` pure red, `#1a3c6e` low red, some green, strong blue — a deep blue. Grays are any value with all three pairs equal (`#444444`). The short form `#rgb` doubles each digit: `#f00` = `#ff0000`, `#1a5` = `#11aa55`. And a fourth pair adds transparency: `#1a3c6e80` is the same blue at ~50% opacity (that trailing pair is the **alpha** channel — more in a moment).

**`rgb()`** — the same three channels in decimal, with alpha as a slash:

```css
color: rgb(26 60 110);          /* same color as #1a3c6e */
color: rgb(26 60 110 / 0.5);    /* ...at 50% alpha */
```

Nothing hex can't say — it's just easier for humans to read the numbers, and the `/ 0.5` alpha is clearer than a hex `80`. (In older stylesheets you'll constantly see the comma form, `rgba(26, 60, 110, 0.5)` — same meaning, older spelling. Read both, write the modern one.)

**`hsl()`** — the same colors through completely different, *human* coordinates:

> **You have your blue. Now you need it "slightly darker" for the hover state. In hex, what do you change? All six digits, somehow. There has to be a syntax where "darker" is one number.**

```css
color: hsl(216 62% 27%);        /* still that same blue */
```

- **Hue** (0–360): the angle on a color wheel — 0 red, 120 green, 240 blue, back around to 360 red. *Which color.*
- **Saturation** (0–100%): how vivid — 0% is gray, 100% is fully intense. *How much color.*
- **Lightness** (0–100%): 0% is black, 100% is white, 50% is the pure hue. *How bright.*

Now the design moves become arithmetic. Darker on hover? Drop lightness: `hsl(216 62% 20%)`. A softer background tint of your brand color? Same hue, low saturation, high lightness: `hsl(216 30% 95%)`. A complementary accent? Add 180 to the hue. This is *why designers think in HSL* — the three axes match how people actually reason about color ("that, but darker / duller / warmer"), while RGB channels match how monitors emit light. Same 16 million colors, coordinates chosen for the human. When you build real palettes in [chapter 9](../../09_styling_and_polish/index.md), HSL is the tool; today, just get fluent in reading it. (DevTools converts between all these spellings with one click on a color swatch — next section.)

**Alpha vs `opacity`** — two transparency knobs that look interchangeable and aren't:

- **Alpha** is part of *one color value*: `rgb(26 60 110 / 0.5)` makes *that color* half-transparent — the background it's used in, say — while the text on top stays perfectly solid.
- **`opacity`** is a *property on the element*: `opacity: 0.5;` fades the **entire element and everything inside it** — background, borders, text, images, children, all at once.

Want a translucent panel with readable text? Alpha on the background color. Want a whole element ghosted (a disabled look, a fade)? `opacity`. Mixing them up is a classic: "why is my text washed out?" — because `opacity` faded the element when you meant alpha on its background.

---

## Units: what is a length, anyway?

### The absolute one: `px`

> **You've been typing `px` since section 1. What actually is a pixel — one of the little dots on the screen?**

Not quite, and the one-paragraph truth is worth having: a **CSS pixel** is a *unit of measure*, not a hardware dot. Modern screens pack several hardware dots into one CSS pixel (that's what "2x / Retina" means), and the browser keeps the CSS pixel roughly constant in real-world size — about 1/96 of an inch at typical viewing distance — precisely so your `16px` text is comfortably readable on a cheap monitor and a dense phone alike. So: `px` is **absolute** as far as your stylesheet is concerned — it never scales with fonts, parents, or viewports — while the browser quietly maps it to however many hardware dots that takes. Fixed, dependable, and deaf to context. That deafness is exactly what the relative units fix.

### The relative ones: `em`, `rem`

> **You set `font-size: 20px` on `.card` text and now the padding inside looks cramped — it didn't grow with the text. How do you say "1.5× the font size" instead of guessing pixels?**

**`em`** — relative to the element's **own font size** (and, *for `font-size` itself*, relative to the **parent's**, since "my own" would be circular). `padding: 1.5em` on that card = 30px, and if the font later grows, the padding follows. Sizes that *track the text* — that's `em`'s job.

But `em` has a famous trap — **compounding**. Because each element's `em` is measured against its *parent*, nested relative sizes multiply:

```css
li { font-size: 1.2em; }
```

```html
<ul>
  <li>Item                       <!-- 1.2 × 16 ≈ 19px -->
    <ul>
      <li>Sub-item               <!-- 1.2 × 19 ≈ 23px -->
        <ul><li>Sub-sub-item</li></ul>   <!-- ≈ 28px and growing -->
      </li>
    </ul>
  </li>
</ul>
```

One innocent rule, and every nesting level quietly inflates — 19, 23, 28… Nobody asked for that; the tree did it. Build this example (it's in the exercises) — seeing the runaway once inoculates you forever.

**`rem`** — *root em*: relative to the **root element's** font size (`<html>`, 16px by default in every browser) and *only* that. `1rem` = 16px everywhere on the page, whatever the nesting; `1.25rem` = 20px, period. No compounding, ever — and one property (`html { font-size: ... }`) rescales your entire site's type and spacing proportionally. That single point of control is also an accessibility win: users who raise their browser's default font size get a site that actually honors it, because everything is chained to the root. **`rem` is your sane default for font sizes and spacing.** Use `em` deliberately, for the specific "track *this* element's text" cases (that `1.5em` card padding; an icon sized to sit next to its label).

### The contextual ones: `%`, `vw`, `vh`

> **`width: 50%` — fifty percent *of what*?**

The eternal question, and the honest answer is: **it depends on the property.** `%` always means "relative to something," and each property defines its something:

- `width: 50%` → half the **parent's width**. (The common case: percentages of the parent's box — the details arrive with the box model, next chapter.)
- `font-size: 120%` → of the **parent's font size** — same meaning as `1.2em`.
- `line-height: 150%` → of the element's **own font size**.

So never write a `%` without being able to say *of what* out loud. If you can't, look up that property — guessing here is where "CSS is random" feelings come from.

**`vw` / `vh`** — percent of the **viewport** (the browser window itself): `100vh` is exactly the window's height, `50vw` half its width — regardless of any parent. One classic use now: `min-height: 100vh` makes a page section fill the screen. Park the rest: viewport units are a lead actor in [responsive design, chapter 8](../../08_responsive_design/index.md).

### When to use which — the opinionated table

There are defensible other choices, but this is the studio's default; deviate when you can say why.

| You're sizing… | Reach for | Because |
|---|---|---|
| Font sizes | `rem` | scales from one root knob; respects user settings; never compounds |
| Spacing (padding, margin, gaps) | `rem` | keeps spacing proportional to the type scale |
| Spacing that must track *one element's* text | `em` | that's the one thing `em` does better |
| Borders, shadows, fine hairlines | `px` | a 1px line should be a 1px line — scaling it just makes it blurry or fat |
| Layout widths (columns, containers) | `%` (or Flexbox/Grid, chapter 7) | layout should flex with its container |
| Full-screen sections | `vh` / `vw` | only the viewport knows the viewport |

And one grace note that marks stylesheets written by people who know the language: **zero needs no unit.** `margin: 0`, not `margin: 0px` — zero is zero in every unit, so naming one is noise. (Every *other* length value must carry its unit; `margin: 12` is invalid and — CSS being CSS — silently ignored.)

What this section deliberately isn't: color *taste*. You can now spell any color and size anything coherently; choosing palettes with contrast and hierarchy, and building a real type scale, is craft — [chapter 9](../../09_styling_and_polish/index.md) is where the styling becomes *good*. Syntax today, taste later.

---

## Doing math with units: calc()

> **Your layout has a fixed 250px sidebar, and the content column should take "all the rest." What *is* "the rest" — 75%? 80%? It depends on the window width, which you don't know when you write the CSS. You can't spell it as any single number.**

That's the wall every unit hits alone. `%` can't subtract a fixed `250px` from the parent. `px` can't know the parent's width. `vh` knows the viewport but can't shave a `60px` header off it. Each unit answers exactly one question and goes deaf to the others — and real layouts constantly need two answers at once: *this much relative to something, adjusted by that much fixed.*

`calc()` is the bridge. It lets you write arithmetic — `+`, `-`, `*`, `/` — right inside a value, **mixing units that no single unit could combine**:

```css
.content { width: calc(100% - 250px); }   /* the whole parent, minus the fixed sidebar */
.page    { height: calc(100vh - 60px); }  /* the whole viewport, minus the header */
main     { padding: calc(1rem + 2px); }   /* type-scaled spacing, plus a hairline */
```

The browser resolves the mix *at render time*, when it finally knows what `100%` and `100vh` are in actual pixels — and re-resolves it on every resize. You write the relationship once; the browser does the subtraction forever. This is the tool you reach for the instant a size is "something relative, nudged by something fixed."

One gotcha bites everyone exactly once: **the operators need whitespace around them.** `calc(100% - 250px)` works; `calc(100%-250px)` silently fails, because `-250px` parses as a single negative-length token, not a subtraction — so when a `calc()` "does nothing," check the spaces first.

`calc()` truly earns its keep once values stop being literals. When you meet **custom properties** (CSS variables — [chapter 9](../../09_styling_and_polish/index.md)), you'll write `calc(100% - var(--sidebar))` or `calc(var(--gap) * 2)`, and changing one variable reflows a dozen computed sizes at once — that's what turns variables from stored constants into a small layout engine.

Two close relatives solve a different shape of problem — *picking* a value rather than computing one:

> **You want a column that's fluid — `90%` on a phone, so it breathes — but never absurdly wide on a desktop, where `90%` blows past a readable line length. A fixed `60rem` would waste the phone; `90%` would ruin the desktop. You want whichever is smaller.**

```css
.column { width: min(90%, 60rem); }   /* fluid, but capped at 60rem */
```

`min()` returns the **smallest** of its arguments, `max()` the largest — and the intuition is worth pinning down, because the names feel backwards at first. `min(90%, 60rem)` is a *cap*: it stays `90%` until `90%` would exceed `60rem`, then holds at `60rem` — so `min()` sets a **maximum**. `max(50%, 300px)` is a *floor*: never smaller than `300px`. The trick: **`min()` gives you a ceiling, `max()` gives you a floor.** Ask "do I want a limit at the top or the bottom?" and reach for the one whose result can't cross it.

And when you want *both* — a floor and a ceiling with a fluid value in between — that's `clamp(min, preferred, max)`, one function that composes the two. It's the workhorse of fluid typography and gets taught properly in [chapter 8](../../08_responsive_design/index.md); meeting `min()`/`max()` first is deliberate — the primitives before the composite that's built out of them.

---

## The mental model to keep

> **Every color is an RGB mix wearing one of four spellings — keywords for quick talk, hex/`rgb()` matching the machine, `hsl()` matching the human — plus an alpha channel per color, distinct from the element-wide `opacity`. Every length is either absolute (`px`: fixed, context-deaf) or relative to something — and the entire skill is *knowing your reference*: `em` → the font here, `rem` → the root, `%` → per property, `vw/vh` → the window.** Defaults: `rem` for type and spacing, `px` for hairlines, `%`/viewport for layout, no unit on zero.

---

## Exercises — show me

Keep growing `~/web/css/styles.css` — this is the pass where your site's values stop being improvised.

1. **(Q1)** Take your site's main color (from section 1 — probably still a keyword) and write it as six-digit hex, `rgb()`, and `hsl()`. Use DevTools' color swatch to convert, but then *read me each spelling*: which channels are high in the hex, and what hue/saturation/lightness say about it.
2. **(Q2)** In HSL, derive three relatives of that color: a darker hover variant (lightness down), a muted near-gray (saturation down), and a pale background tint (saturation down, lightness up). Wire the hover one into your nav's `:hover` and use the tint as a section background. Tell me which number you moved for each and why HSL made this trivial.
3. **(Q3)** Build a small demo card: first give it a background with `/ 0.5` alpha, then instead give the whole card `opacity: 0.5`. Screenshot both, point at the text, and explain the difference in one sentence.
4. **(Q5)** Build the compounding trap: a three-level nested list with `li { font-size: 1.2em; }`. Show me the runaway growth in the browser and confirm the computed sizes in DevTools' Computed tab. Then switch it to `rem` and show me the fix. Explain *why* `em` compounded and `rem` didn't.
5. **(Q5, Q7)** Convert your stylesheet's font sizes and spacing to `rem` (leave borders in `px` — say why). Then change one property, `html { font-size: 18px; }`, reload, and show me the whole site scaling proportionally. That's the payoff — one knob.
6. **(Q6)** Write down your prediction of what each is relative to, *then* verify in DevTools: `width: 50%` on a paragraph, `font-size: 150%` on a nested span, `min-height: 100vh` on your page's hero/header section. Any prediction you missed: tell me the correct reference.
7. **(Q4, Q7)** Rapid fire, your own words, one line each: what is a CSS pixel; why `rem` over `em` for font sizes; why `px` for a 1px border; why `margin: 0` takes no unit but `margin: 12` is invalid.
8. **(Q8)** Build a full-height shell: a `header` fixed at `60px` and a `main` below it sized `height: calc(100vh - 60px)`, so the two together *exactly* fill the viewport — no page scrollbar, no gap — and prove it holds as you resize the window. Then give a text column `width: min(90%, 60rem)` and show me it's fluid on a narrow window but stops widening past the cap on a wide one. For that `min()`, tell me: did you just set a ceiling or a floor — and why?
