# Typography — most of the design is the text

*Part of Layer 3 — The Web's Materials · Chapter 9: Styling & Polish · reading time ~30–45 min · build every example in real files.*

Open five sites you think look professional — a documentation site, a newspaper, a product landing page. Now squint. Strip away the logos and the photos in your mind, and ask what's actually *on* the screen. It's text. The web is overwhelmingly text: headings, paragraphs, labels, links, buttons with words on them. Which means something beginners consistently miss: **if you get the text right, the site looks designed — before you've touched a single color or shadow.** Most of what reads as "polish" on a good site is typography quietly doing its job.

Your `~/web/` site currently uses whatever font the browser felt like, at whatever sizes you happened to type. This leaf replaces "happened to" with "chose to" — and gives you a *system* for choosing, so you never pick a font size at random again.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is a **font stack**, why does it end in a *generic family*, and why is a `system-ui` stack a strong default?
2. How does a **web font** actually get to the user, what does `@font-face` do, and what's the tradeoff between a font provider and self-hosting?
3. What is FOUT, and what does `font-display: swap` decide?
4. Why do professionals limit themselves to ~2 font families and a few weights — what does every extra weight *cost*?
5. What is a **type scale**, and why is a ratio-based `rem` scale better than picking sizes one by one?
6. Why must `line-height` be **unitless**, and what are the comfortable ranges for body text vs headings?
7. When does `letter-spacing` help, and why do ALL-CAPS headings need it?
8. What's wrong with `text-align: justify` on the web, and how do you keep line length readable?

---

## The font stack — asking for fonts you can't guarantee

> **You write `font-family: Helvetica` and it looks great on your machine. What happens on a machine that doesn't have Helvetica?**

Here's the uncomfortable truth chapter 1 set up: your CSS runs on *someone else's computer*, and you don't control what fonts are installed there. If you name a font the user doesn't have, the browser shrugs and falls back to its default. That's why `font-family` takes a **list** — a *font stack* — tried left to right until something matches:

```css
body {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
}
```

The last entry is special. `sans-serif` isn't a font — it's a **generic family**, a category: "whatever this system's standard no-serifs font is." The generics are `serif` (little feet on the letters, bookish), `sans-serif` (clean, modern — most UI text), and `monospace` (every character the same width — code). **Every stack must end in a generic family.** It's the safety net that guarantees the browser never falls back to something random.

> **So which fonts *can* you rely on? Is there a stack that just works everywhere?**

Yes, and it's become the professional default for interfaces: the **system stack**. Instead of fighting the platform, it asks for each operating system's own UI font:

```css
body {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
}
```

`system-ui` resolves to San Francisco on a Mac, Segoe UI on Windows, Roboto on Android — whatever the OS itself uses. Three big wins: it costs **zero bytes** to download (the font is already on the machine), it renders **instantly**, and it looks *native* — users have been reading that font all day. GitHub's interface runs on a system stack. For anything that's more *tool* than *brand*, it's not a compromise; it's a strong choice. Set it on your `~/web/` site right now and reload — the whole site sharpens in one line.

---

## Web fonts — shipping the font with the page

> **But what if the design calls for a specific font — a brand font the user definitely doesn't have?**

Then you send the font *file* along with the page, the same way you send images. The mechanism is a CSS rule called `@font-face`: it declares "there exists a family called X, and its file lives at this URL":

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
```

After that declaration, `font-family: "Inter", sans-serif` works like any other stack — except now the browser downloads the file. In practice you rarely write `@font-face` from scratch; you get the font one of two ways:

- **A font provider** (Google Fonts is the big one): you pick a font on their site, they hand you a `<link>` tag for your `<head>`, and their servers host the files and generate the `@font-face` rules for you. This is the practical route while you're learning — use it. One professional caveat to carry with you: loading fonts from a third-party CDN tells that third party who visited your page, and a German court has ruled Google-Fonts-by-CDN a GDPR problem — which is why cautious EU projects self-host.
- **Self-hosting**: download the `.woff2` files, put them in your own `/fonts/` directory, write the `@font-face` rules yourself. Slightly more work, but no third party involved and often faster. You'll do this once in the exercises so it's demystified.

> **The font is downloading. What does the user see in the meantime?**

That's what `font-display` decides, and `swap` is the setting you want: show the text *immediately* in the fallback font, then swap in the web font when it arrives. The visible flicker as the swap happens is called **FOUT** — *flash of unstyled text* — and it's the right tradeoff: a brief flash beats invisible text, because a user staring at a blank page while your font loads on hotel wifi is a user leaving. Google Fonts sets `swap` for you; when you self-host, you set it yourself, as in the rule above.

### The cost discipline

Every font file is a real download standing between your user and your text. Every *weight* is a separate file — regular, bold, italic, semibold: four files. So professionals ration hard, and you should adopt the ration now: **at most two families** (one for headings, one for body — or just one for everything), and **only the weights you actually use** — typically 400 (regular) and 700 (bold), maybe one more. When the Google Fonts picker cheerfully offers you nine weights, that's not a buffet; it's a bill.

---

## Weights and styles

> **You've been typing `font-weight: bold`. What's actually behind that keyword?**

A number scale from 100 to 900. `normal` is 400, `bold` is 700, and the numbers in between name the steps: 300 is light, 500 is medium, 600 is semibold. The numbers only work if a file for that weight exists — ask for 600 when you only loaded 400 and 700, and the browser fakes it (badly) or rounds to the nearest real weight. One more axis: `font-style: italic` — and like weights, true italics are a separate file, distinct from the browser slanting letters artificially. Rule of thumb: pick 2–3 weights, know their numbers, use them consistently — weight contrast (a 700 heading over 400 body) is one of typography's cheapest, strongest tools.

---

## The type scale — stop picking sizes one at a time

> **Your site has font sizes of 13px, 15px, 18px, 22px, and 24px — each chosen the day you wrote that rule, none related to any other. What would a designer do instead?**

Never pick sizes individually. Designers use a **type scale**: one base size, one **ratio**, and every other size derived by multiplying up or down. Sizes generated from a ratio *relate* to each other — that mathematical kinship is a big part of why professional pages feel harmonious and ad-hoc pages feel slightly "off" without you being able to say why.

Build one now. Base `1rem` (which you know from chapter 5 respects the user's browser settings — that's why the scale is rem-based, not px-based), ratio 1.25 (a "major third" — calm and versatile):

```css
:root {
  --text-sm:  0.8rem;     /* 1 ÷ 1.25 */
  --text-base: 1rem;      /* the base  */
  --text-lg:  1.25rem;    /* 1 × 1.25 */
  --text-xl:  1.563rem;   /* × 1.25²  */
  --text-2xl: 1.953rem;   /* × 1.25³  */
  --text-3xl: 2.441rem;   /* × 1.25⁴  */
}

h1 { font-size: var(--text-3xl); }
h2 { font-size: var(--text-2xl); }
h3 { font-size: var(--text-xl); }
small { font-size: var(--text-sm); }
```

Those `--text-*` names and that `var()` syntax are **CSS custom properties** — you're seeing them a leaf early, on purpose. For now, read them as "named values defined once, used everywhere." The next leaf teaches them properly and turns this trick into a full design-token system; here, just feel the payoff: change the ratio in one place and the *entire site's* type hierarchy re-tunes itself, still in perfect proportion. From today, choosing a font size means choosing a step on your scale — never inventing a number.

---

## Line-height, letter-spacing, and measure — the invisible settings

> **Two paragraphs, same font, same size — one feels cramped and hard to read, the other feels airy and effortless. What's the difference?**

Almost always `line-height`: the vertical distance between lines. Browsers default to roughly 1.2, which is too tight for comfortable body reading. The comfort zones: **1.5–1.7 for body text**, **1.1–1.3 for headings** (big text needs less; generous line-height on a two-line `h1` makes it fall apart into separate strips).

And here's the trap that earns this its own warning: **write line-height unitless.**

```css
body { line-height: 1.6; }     /* ✓ multiplier: 1.6 × each element's OWN font-size */
body { line-height: 1.6rem; }  /* ✗ fixed length: inherited as-is — your h1 inherits
                                     a line-height smaller than its own text */
```

A unitless value is inherited as a *recipe* each element applies to its own size. A value with units is inherited as a frozen *result* — and headings inheriting a body-sized line-height overlap their own lines. Classic bug; now you'll never write it.

`letter-spacing` is the horizontal sibling, and its main honest use is one specific case: **uppercase text**. Capitals were designed to start words, not stand shoulder-to-shoulder, so all-caps text looks crushed at normal spacing. The idiomatic pairing — which also introduces `text-transform`, the property that cases text in CSS so your HTML stays normally written:

```css
.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.05em;   /* em: proportional to the font size */
  font-size: var(--text-sm);
  font-weight: 600;
}
```

That's the little label above a heading on every marketing page you've ever seen. Body text, by contrast, almost never wants letter-spacing — the type designer already set it.

> **Full-width paragraphs on a desktop feel exhausting to read. Why — and what's the fix?**

Line length — typographers call it **measure**. Past ~75 characters, your eye loses the return trip to the next line's start. You met the fix in chapter 8; here's the recap as a permanent habit:

```css
p { max-width: 65ch; }   /* ch ≈ width of the '0' character in the current font */
```

45–75 characters is the comfort zone. This is the highest-value single line of typographic CSS you can write.

Two quick closers. `text-align`: left is the default and almost always right for body text; `center` is for short display text like hero headings. Resist `justify` — print justifies because typesetters control hyphenation; browsers mostly don't, so justified web text opens ugly gaps that connect into distracting white "rivers" down the paragraph. And `text-decoration`: you know it as the way to remove link underlines (`none`) — remember from chapter 3 that if you remove the underline, something else (weight, clear color contrast) must still mark the link as a link.

---

## Vertical rhythm — an instinct, not a doctrine

> **Two versions of the same page, same fonts, same sizes — one feels composed, one feels scattered. Nothing is misaligned. What is it?**

Spacing consistency. On the composed page, the whitespace between elements comes from a small set of repeating values; on the scattered one, every margin was eyeballed independently. Classical typography formalizes this as "vertical rhythm" — every space a multiple of one baseline unit. You don't need the strict doctrine; you need the instinct: **space from a scale, not from your gut.** A handful of named steps (0.5rem, 1rem, 1.5rem, 2rem, 3rem) covering every margin and gap on the site is enough — and it's exactly the spacing-token system the next leaf builds. When a gap looks wrong, move it a step on the scale; don't invent 1.35rem.

---

## The mental model to keep

> **Typography is a system, not a series of choices.** One stack ending in a generic family (system stack by default, web fonts rationed and `swap`-loaded when the design demands them); a handful of weights with known numbers; sizes from a ratio-driven rem scale; unitless line-height around 1.6 for body; letter-spacing for caps; measure capped near 65ch; spacing from a scale. Set the system once and every piece of text you ever add lands looking deliberate — because it is.

---

## Exercises — show me

All in your `~/web/` site. Show me the site before/after where asked — the visual delta is the point.

1. **(Q1)** Set a `system-ui` stack on `body` and a `monospace` stack on `code`. Then temporarily misspell the first font in a stack, reload, and explain what the browser did and which part of the stack saved you.
2. **(Q2, Q3)** Add one Google Fonts family (headings only, two weights max) via the `<link>` route. Then, in DevTools' Network tab, throttle to "Slow 3G" and reload: catch the FOUT with your own eyes and tell me what `font-display: swap` decided there. Bonus: tell me in one sentence why a European client might ask you to self-host instead.
3. **(Q2, Q4)** Self-host once: download the same family's `.woff2` for one weight into `~/web/fonts/`, write the `@font-face` rule yourself, and switch the `<head>` link off. Show me the Network tab proving the font now loads from *your* directory. Count the font files your site ships and justify each one to me.
4. **(Q5)** Build your type scale as `--text-*` custom properties (base 1rem, ratio of your choice) and put every heading, paragraph, and small text on it — no orphan font sizes left anywhere. Then change the ratio in one place and show me the whole hierarchy re-tune.
5. **(Q6)** Set unitless `line-height` on body (~1.6) and headings (~1.2). Then deliberately set `line-height: 1.6rem` on `body`, show me what happens to your `h1`, explain why in one sentence, and fix it back.
6. **(Q7)** Add an uppercase "eyebrow" label above your main heading using `text-transform` and `letter-spacing`. Show it with and without the letter-spacing and tell me why caps need it.
7. **(Q8)** Cap your paragraphs at `65ch`, widen the window to full screen, and show me the text staying readable. Then justify one paragraph, find a river, and un-justify it.
