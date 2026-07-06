# Color systems — from picking colors to naming them

*Part of Layer 3 — The Web's Materials · Chapter 9: Styling & Polish · reading time ~30–45 min · build every example in real files.*

Here's how beginners color a site: a blue that looked nice for the header, a slightly different blue for links (picked on a different day), four almost-identical grays scattered through the file, and a red for errors that clashes with everything. Every color a one-off decision, none of them related, all of them hardcoded in twenty places. Then the client says "can we try it in green?" — and it's an afternoon of find-and-replace and missed spots.

Professionals don't pick colors; they build a **color system**: a small set of related colors, generated from a few decisions, given *names*, and used only by name. This leaf builds yours — and pays it off with the single most satisfying trick in this unit: dark mode for your whole site by swapping about ten lines.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why is **HSL** the format you *work* in, and how does it make a coherent 5-step color scale almost automatic?
2. What are the parts of a real palette — primary, neutrals, semantic colors — and what does the 60-30-10 rule say about using them?
3. What contrast ratios does WCAG AA require, and how do you *check* a pair of colors instead of guessing?
4. What are **CSS custom properties** — where do you declare them, how does `var()` work, and in what ways do they behave like normal properties?
5. What is a **design token**, and why does naming colors by *role* beat naming them by appearance?
6. How does `prefers-color-scheme` + tokens give you dark mode by changing only variable values — and why does that only work if you tokenized first?

---

## HSL — the format you can think in

> **You have your brand blue. Now you need a lighter version for a hover background and a darker one for text. In hex — `#2563eb` — how?**

You can't, not by reading it. Hex is a *storage* format: fine for copy-pasting a color, useless for *reasoning* about one. You learned in chapter 5 that hex is just RGB in disguise — three channels of light, which is how the machine thinks, not how you do. When you look at a color you perceive *what hue it is*, *how vivid*, *how light*. There's a format built exactly on those three axes: **HSL**.

```css
hsl(220, 85%, 55%)
/*   │    │    └─ lightness: 0% black … 50% pure … 100% white */
/*   │    └────── saturation: 0% gray … 100% vivid            */
/*   └─────────── hue: degrees on the color wheel (220 ≈ blue) */
```

Hue is the color wheel in degrees — 0 red, 120 green, 220-ish blue, back to 360 red. Saturation is vividness. Lightness runs black → color → white. And now the question above has a trivial answer: **keep hue and saturation, move lightness.** That one move generates an entire coherent scale from a single decision:

```css
/* one hue (220), one saturation (85%) — five lightness stops */
hsl(220, 85%, 95%)   /* faint tint — backgrounds, hover washes */
hsl(220, 85%, 75%)   /* light — borders, decorations           */
hsl(220, 85%, 55%)   /* the brand color itself                 */
hsl(220, 85%, 40%)   /* dark — hover states, active states     */
hsl(220, 85%, 25%)   /* darkest — text on light backgrounds    */
```

Five colors that *cannot* clash, because they're the same color at five lightnesses. This is why HSL is your working format: it turns "pick five colors that go together" — a design problem — into "pick one hue" — a much smaller one. (Hex doesn't disappear; designers and tools still hand you hex values, and DevTools converts between formats with a shift-click on the color swatch. You *store* whatever; you *think* in HSL.)

---

## A real palette — and how much of each

> **So how many colors does a site actually need?**

Far fewer than beginners use. A working palette has three parts:

- **Primary** — your brand hue, as a scale like the one above. It's the site's identity: links, buttons, active states.
- **Neutrals** — the grays. This is the workhorse most of your pixels will actually be: text colors, backgrounds, borders. Build them as a scale too — near-white, light gray, mid gray, dark gray, near-black. (Pro touch: give your "grays" a whisper of your primary hue — `hsl(220, 15%, 96%)` instead of pure `hsl(0, 0%, 96%)` — and the whole site quietly hangs together.)
- **Semantic colors** — colors that *mean* something by convention: green for **success**, yellow/orange for **warning**, red for **danger**. Users bring these meanings with them; don't fight them, and don't use these hues decoratively where they'd falsely signal state.

For proportions, borrow the interior designers' **60-30-10 rule of thumb**: roughly 60% of the visual field is a neutral background, 30% is a secondary surface/text tone, and only ~10% is the accent — your primary, used *sparingly*, which is exactly what makes it pop. The beginner mistake is inverting this: brand color everywhere, and then nothing stands out because everything shouts.

---

## Contrast — the part that isn't taste

> **That light-gray text on white looks so elegant. Is it okay?**

Probably not, and this is the one place in this chapter where the answer isn't opinion. You learned in chapter 3 that accessibility is a baseline, not a feature — here's its color clause. **WCAG AA**, the standard you build to, requires a contrast ratio of at least **4.5:1** between text and its background, relaxed to **3:1** for large text (roughly 24px, or 19px bold). Trendy gray-on-gray fails constantly; so does white text on your brand color more often than you'd guess.

You never have to guess: DevTools has the answer built in. Inspect any text element, click the color swatch next to its `color` property, and the picker shows the contrast ratio against the resolved background, with AA/AAA checkmarks — and a line drawn *inside the color picker* showing which region passes. Slide along it, stay in the passing zone. Make this a reflex: every text/background pair you create gets the two-second check. It's the cheapest professionalism you'll ever buy, and (as chapter 3 said) low-contrast text isn't excluding some abstract group — it's excluding everyone on a phone in sunlight.

---

## Custom properties — colors become names

> **Your brand blue now appears in fifteen rules. The client wants it darker. What's the professional answer to "change it everywhere"?**

Define it *once*, refer to it by *name*. You glimpsed this with the type scale in leaf 1; now learn the mechanism properly. A **CSS custom property** is a value you declare yourself — any name starting with `--` — and read back anywhere with `var()`:

```css
:root {
  --color-primary: hsl(220, 85%, 55%);
}

a       { color: var(--color-primary); }
button  { background: var(--color-primary); }
.badge  { border: 2px solid var(--color-primary); }
```

Four things make these more interesting than a find-and-replace convenience:

1. **They're declared on a selector, and they cascade and inherit like normal properties.** `:root` (the `<html>` element — you know it from chapter 5) is the convention for globals precisely *because* everything inherits from it. But you can redeclare a custom property on any element, and its descendants see the new value — that scoping is the engine behind the dark-mode trick below.
2. **`var()` takes a fallback**: `var(--color-accent, hsl(220, 85%, 55%))` — used if the property isn't defined. Handy insurance; don't lean on it as a design.
3. **They can hold anything** — colors, lengths, whole shadow definitions. Your `--text-*` scale from leaf 1 was already this.
4. **They respond to media queries.** Redeclare them inside an `@media` block and every `var()` on the page follows. Hold that thought.

Now do the naming for your whole palette, and welcome to the term you'll use for the rest of your career: these named values are **design tokens** — the agreed vocabulary of a design, written down where the code can use it. Colors, your type scale, and (formalizing leaf 1's spacing instinct) a spacing scale:

```css
:root {
  /* color tokens */
  --color-primary:       hsl(220, 85%, 55%);
  --color-primary-dark:  hsl(220, 85%, 40%);
  --color-bg:            hsl(220, 15%, 98%);
  --color-surface:       hsl(0, 0%, 100%);
  --color-text:          hsl(220, 25%, 15%);
  --color-text-muted:    hsl(220, 10%, 45%);
  --color-border:        hsl(220, 15%, 88%);
  --color-danger:        hsl(0, 75%, 45%);
  --color-success:       hsl(145, 65%, 35%);

  /* spacing tokens — leaf 1's rhythm instinct, made official */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 1rem;
  --space-4: 1.5rem;
  --space-5: 2.5rem;
}
```

> **Why `--color-danger` and not `--color-red`? It *is* red.**

Because you name tokens by **role**, not appearance — the exact lesson class naming taught you in chapter 3 (`class="error"`, never `class="red-text"`). `--color-red` is a lie waiting to happen: the day danger becomes orange, or the day dark mode needs a *lighter* red, the name betrays you — you're left with `--color-red: orange`, a tiny absurdity that erodes trust in every other name. `--color-danger` states what the color is *for*, and stays true no matter what value sits behind it. Same rule for spacing: `--space-3`, a step on a scale — not `--space-16px`.

---

## The payoff — dark mode in ten lines

> **Users increasingly expect sites to respect their OS dark-mode setting. How much work is that, honestly?**

If you tokenized: almost none. Chapter 8 taught you media queries that respond to viewport size; `prefers-color-scheme` is the same mechanism responding to a *user preference* the OS reports. Combine it with fact #4 above — custom properties can be redeclared inside media queries — and dark mode is just *the same tokens, different values*:

```css
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg:         hsl(220, 20%, 10%);
    --color-surface:    hsl(220, 18%, 14%);
    --color-text:       hsl(220, 15%, 90%);
    --color-text-muted: hsl(220, 10%, 60%);
    --color-border:     hsl(220, 15%, 25%);
    --color-primary:    hsl(220, 90%, 65%);  /* lighter — dark bg needs it for contrast */
  }
}
```

Not one component rule changes. Every `var(--color-bg)` across your entire stylesheet re-resolves, and the whole site rethemes. Toggle your OS appearance (or force it: DevTools → Rendering panel → "Emulate CSS prefers-color-scheme") and watch. **Ten-ish lines, whole site.** Now imagine attempting this with hardcoded hex values scattered through 400 lines — that contrast, between the afternoon of find-and-replace and the ten-line swap, is the entire argument for tokens, delivered.

Two honest footnotes. First: dark mode isn't inversion — you nudge values, and note the primary got *lighter*, because your AA contrast obligations flipped direction (re-run the DevTools check in dark mode; it's law there too). Second: a user-facing *toggle* — a button that overrides the OS setting — needs JavaScript; that's Layer 4. Respecting the OS preference needs none, and it's the part users notice most.

---

## The mental model to keep

> **A color system is a small set of scales, given role-based names, used only by name.** HSL turns "colors that go together" into "one hue, several lightnesses." The palette is primary + neutrals + semantics, deployed roughly 60-30-10, every text pair passing AA. Custom properties on `:root` turn every value into a token; from then on the stylesheet never says *what* a color is, only *which role* it plays — which is exactly why swapping the values under the names rethemes the world.

---

## Exercises — show me

All in `~/web/`. This is the big one — the tokenization here is the foundation leaf 6 and the capstone build on.

1. **(Q1)** In a scratch page, build a 5-step scale from one hue as five swatches side by side (flexbox — you have chapter 7). Then change *only the hue number* in all five and show me the whole scale shift families while staying coherent. Explain in one sentence why hex couldn't have done this.
2. **(Q2)** Design your site's palette: primary scale, neutral scale (tinted with your hue), and danger/success. Show me the palette page and point out where 60-30-10 shows up in your actual site.
3. **(Q3)** Run the DevTools contrast check on your body text, your muted text, and white-on-primary (your buttons). Show me the ratios; if anything fails AA, fix it *by moving lightness* and show the passing number.
4. **(Q4, Q5)** Tokenize: move every color and every spacing value in your stylesheet into `:root` tokens named by role. The grep test, live: search your CSS for `hsl(` and `#` — outside `:root`, there should be **zero hits**. Then rebrand the whole site to a different hue by editing only tokens, in under a minute, while I watch.
5. **(Q5)** Point at `--color-danger` and tell me why it isn't `--color-red` — and what specific future change would make `--color-red` a lie.
6. **(Q6)** Add the dark theme: one `prefers-color-scheme` block redeclaring only tokens. Demo the flip with DevTools' emulation, show me nothing outside that block changed (git diff if you've been committing — you should be), and re-run one contrast check in dark mode. State in one line which part of this would need JavaScript (the manual toggle) and why you didn't need it today.
