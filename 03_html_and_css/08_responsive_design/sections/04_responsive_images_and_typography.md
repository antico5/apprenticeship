# Responsive images & typography — the two specialized fronts

*Part of Layer 3 — The Web's Materials · Chapter 8: Responsive Design · reading time ~30–45 min · build every example in real files.*

Your layout now adapts. But two kinds of content have responsive problems that layout tools can't touch, because they're not really *layout* problems. **Images**: `max-width: 100%` makes a photo *display* at the right size, but the phone still *downloaded* the full 4000-pixel file to show it 350 pixels wide — a bandwidth problem, invisible in DevTools' pretty rendering, painfully visible on a metered data plan. **Typography**: your text *fits* at every width, but fitting isn't the same as being *comfortable to read* — line length, type scale, and spacing each have a range where reading is easy, and screens at opposite ends of the spectrum pull against those ranges in opposite directions.

This section arms both fronts. It's also where responsive design stops being only about looks and becomes about *respect* — for the visitor's data plan, their eyes, and their zoom settings.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why is serving one huge image to every device a real cost, and to whom?
2. How do `srcset` and `sizes` let the browser pick the right image file — who decides what, based on what?
3. When do you need `<picture>` instead — what's the art-direction vs resolution distinction?
4. What's the one-paragraph recap on modern formats and `loading="lazy"`?
5. What line length is comfortable to read, and how does the `ch` unit let you enforce it?
6. How does `clamp()` make type fluid — and what's the accessibility trap in a careless `clamp()`?
7. Why must body text never drop below 16px on mobile?

---

## The 4000-pixel theft

> **Your hero photo is a 2.5 MB, 4000px-wide JPEG. A visitor opens the page on a phone showing it 375px wide. What did you just charge them?**

Real money, in many cases. The phone downloaded all 2.5 MB — over a connection that may be slow, metered, or both — so the browser could *throw away* the overwhelming majority of those pixels scaling the image down to fit. In Argentina, across Latin America, and frankly everywhere, plenty of visitors are on prepaid data where megabytes are literally purchased; a page whose images are ten times heavier than needed is picking their pocket for zero visible benefit. It's also slow: images are usually the heaviest thing on a page, and the biggest image is very often what decides how long the visitor stares at nothing. (One line to file for later layers: web performance has a named metric for this — LCP, Largest Contentful Paint — and oversized images are its most common killer.)

Feel it once so it's real: device mode → throttling dropdown → "Slow 4G" (or 3G) → hard-reload your image-heaviest page and sit through it like your visitor does. Then check the Network panel's transferred bytes. That's the pain. The fix is *not* "use small images" — the desktop visitor on a big screen genuinely benefits from the big file. The fix is serving **different files to different situations**, and HTML has first-class machinery for it.

---

## `srcset` and `sizes` — let the browser choose

> **You can't know the visitor's screen when you write the HTML. Who does know — and how do you hand them the decision?**

The browser knows everything relevant at load time: viewport width, layout, and the device pixel ratio (that DPR number from section 1 — a "375px" phone with DPR 3 genuinely benefits from ~1100 real pixels for a full-width image). So the responsive-images design is a handoff: **you supply the options and one hint; the browser makes the choice.**

First, the options. Export your image at several widths (say 480, 960, and 1600 pixels wide) and list them in `srcset` with **width descriptors** — each file's true pixel width, `w` instead of `px`:

```html
<img
  src="photo-960.jpg"
  srcset="photo-480.jpg 480w,
          photo-960.jpg 960w,
          photo-1600.jpg 1600w"
  sizes="(min-width: 768px) 50vw, 100vw"
  alt="The workshop bench, mid-project"
  width="1600" height="1000">
```

`srcset` reads as a menu: *"this image exists at 480, 960, and 1600 pixels wide — pick whichever suits."* Plain `src` stays as the fallback for ancient browsers (and note the ch. 2 contract still riding along: `alt`, `width`/`height`).

Then the hint — and here's the subtle part. To choose a file, the browser must know **how large the image will display**, but it picks files *before* CSS has laid anything out. `sizes` is you telling it in advance, in media-query-flavored terms it can evaluate instantly: *"from 768px up, this image occupies half the viewport (`50vw`); otherwise the full width (`100vw`)."* Describe the **slot**, not the file. Now the browser computes: viewport 375, slot 100vw, DPR 2 → needs ~750 real pixels → `photo-960.jpg`. A desktop at 1440 with the image at 50vw and DPR 1 → ~720 → also 960. A DPR-2 desktop showing it full-width → the 1600. You never wrote any of those decisions — you wrote the menu and the slot, and every device self-serves the cheapest file that will look sharp *on it*. Verify in the Network panel: narrow viewport + reload → small file; widen + hard-reload → bigger file requested.

Default `sizes` when you're unsure and the image is basically full-column: `sizes="100vw"` is honest enough to start; refine when the layout firms up.

---

## `<picture>` — when the crop should change, not just the size

> **`srcset` serves the *same* photo at different resolutions. What if the phone should get a genuinely *different* image — a tighter crop, a taller framing?**

That's a different problem with a different tool. A wide landscape hero — building, sky, tiny people — scaled honestly to 375px becomes a smear where the subject is four pixels tall. No resolution swap fixes that; the *composition* is wrong for the shape of the screen. What you want on the phone is a different crop: tight on the subject, maybe portrait-oriented. Choosing different *imagery* per context is called **art direction**, and it's what `<picture>` is for:

```html
<picture>
  <source media="(min-width: 768px)" srcset="hero-wide.jpg">
  <img src="hero-tight.jpg" alt="The finished staircase, seen from below"
       width="800" height="1000">
</picture>
```

The browser walks the `<source>` list top-down and uses the first whose `media` matches; the inner `<img>` is both the fallback and the element that actually renders (styling and `alt` live on it). Unlike `srcset`-alone — where the browser has latitude — `<picture>`'s media conditions are *obeyed exactly*, because a crop choice is a design decision, not an optimization the browser may second-guess.

The distinction, as a table you should be able to reproduce from memory:

| | `srcset` + `sizes` | `<picture>` |
|---|---|---|
| Problem | Same image, right **resolution** | Different **crop/composition** per context |
| Files differ in | Pixel dimensions only | Content/framing (can also differ in size) |
| Who decides | The **browser** (viewport, DPR, its own judgment) | **You** — media conditions are followed exactly |
| Name for it | Resolution switching | Art direction |
| How often | Almost every content image | Occasionally — heroes, key banners |

Default to `srcset`; escalate to `<picture>` only when the small-screen version needs to *be a different picture*. (The two compose — each `<source>` can carry its own `srcset` — but that's a refinement for when a real project demands it.)

---

## Formats and lazy loading, one paragraph

> **Chapter 2 covered image formats. What's the responsive-era recap?**

Recap plus one new attribute. Modern formats — **WebP**, and **AVIF** where your tooling supports it — deliver the same visual quality as JPEG at a fraction of the bytes, and they multiply with everything above: a `srcset` of WebPs is cheap squared. And for the images *below* the fold — the gallery the visitor may never scroll to — add `loading="lazy"` to the `<img>`, and the browser simply won't download them until they're about to scroll into view. One attribute, sometimes megabytes saved. The counter-rule: never lazy-load the hero or anything visible at load — you'd be delaying the first thing the visitor looks at. Above the fold eager, below the fold lazy, everything in a modern format, everything in `srcset`: that's the whole images checklist, and it's the difference between a page that costs your visitor 4 MB and one that costs 400 KB while looking identical.

---

## Line length: the `ch` unit and the 45–75 rule

> **Typography's turn. On a wide screen your paragraphs can run 200+ characters per line. Why is that a problem, and what's the measured fix?**

Because reading is a physical act: at the end of each line your eyes carry a return-sweep back to the start of the next, and the longer the line, the more often the sweep lands on the wrong one — that stutter where you re-read a line or skip one. Typographers settled the comfortable range long before screens: roughly **45–75 characters per line**, with the mid-60s as the sweet spot. Under ~45, the eye bounces back and forth exhaustingly; over ~75, the return sweep starts missing. Your unstyled-width paragraphs on a 1440px monitor are running double the ceiling.

CSS has a unit that speaks this language natively — meet **`ch`**: one `ch` is the width of the `0` glyph in the current font, which makes it a serviceable stand-in for "about one character." So the rule writes itself:

```css
p, li {
  max-width: 65ch;
}
```

A ceiling (fluid pattern, section 2 — narrow screens unaffected) expressed in *characters*, so it holds its meaning if the font or its size ever changes — a `max-width` in px would need recomputing; `65ch` is self-updating. Your content column from section 2 probably lands text near this range already; the `ch` ceiling is the precision instrument for text blocks inside wider layouts. Try 55, 65, 75 side by side in a demo and *read* them — this is one of those rules your eyes confirm immediately.

---

## Fluid type: `clamp()`

> **Your hero heading wants to be huge on a desktop and sane on a phone. A media query can jump it between two sizes — but can it *flow*?**

It can, with the one genuinely new CSS function of this section. `clamp(min, preferred, max)` produces a value that tracks `preferred` but never leaves the fence between `min` and `max`:

```css
h1 {
  font-size: clamp(2rem, 1rem + 4vw, 3.5rem);
}
```

Anatomy, term by term. The **preferred** value, `1rem + 4vw`, is the engine: `4vw` scales continuously with the viewport (4% of its width — at 375px that contributes ~15px, at 1280px ~51px), and adding it to a `1rem` base gives a size that *glides* as the screen grows — no breakpoint, no jump, drag the window and watch the heading breathe. The **min** (`2rem`) is the floor so phones never get a shrimpy heading; the **max** (`3.5rem`) is the ceiling so ultrawide monitors don't get a billboard. Floors and ceilings around a fluid middle — the entire chapter's philosophy in one function.

Now the trap, because a careless `clamp()` fails real people. Suppose you wrote the preferred value as *pure* viewport units — `clamp(2rem, 5vw, 3.5rem)`. A low-vision user zooms your page, or raises their default font size (section 2's demo)… and the heading barely responds, because `5vw` is pegged to the screen's *physical* width — so it ignores the user's default-font-size setting and page zoom alike, and that scaling is locked out of your heading. **The `rem` term in the middle is what keeps user scaling wired in**: it grows with their settings while the `vw` term handles the screen. The rule: *always a `rem` term in the preferred value.* Test both axes when you build it — drag the window (should glide), then zoom with `Ctrl` `+` (should also grow). Use `clamp()` where fluid size earns its keep — display headings, hero type, maybe section titles. Body text doesn't need it; body text needs the next two rules.

---

## Spacing that survives, and the 16px floor

> **Two closing rules for text that holds up everywhere — one about air, one a hard floor.**

**Air:** set `line-height` as a *unitless multiplier* — `body { line-height: 1.6; }` — so it scales proportionally with whatever font size results from all the fluidity above (a px line-height that suited 16px text strangles the same text at 20px). Body text likes ~1.5–1.7; big headings want *less* (~1.1–1.2 — at 3.5rem, a 1.6 line-height splits a two-line heading absurdly far apart). Margins between text blocks in `rem` (or `em` to track the element's own size), never px, for the same scaling reason.

**The floor:** **never let body text drop below 16px (1rem) on mobile.** The temptation is real — small screen, so smaller text fits more, right? — but phones are read at arm's length by human eyes, and 14px body text is where visitors start pinch-zooming, which means your layout has already failed. The platforms agree with unusual bluntness: iOS Safari treats form fields with fonts under 16px as too small to type in, and force-zooms the whole page when one is focused — that jarring zoom-jump you've felt in badly built forms is, one line of anecdote, the OS itself vetoing sub-16px text. Keep `body` at `1rem` minimum, form inputs included, and shrink only truly secondary text (captions, fine print) — never below ~0.875rem. If a design "needs" tiny body text to fit, the design needs editing, not shrinking — that's section 1's content honesty coming back around.

---

## The mental model to keep

> **Serve each device only what it can use, and keep text inside the ranges where humans read well.** Images: you provide a menu (`srcset`) and the slot size (`sizes`), and the browser picks the cheapest file that's sharp *on that device* — escalating to `<picture>` only when the crop itself should change; modern formats and lazy loading multiply the savings. Type: line length capped in `ch` (45–75), display sizes gliding inside `clamp()` floors and ceilings with a `rem` term guarding user zoom, unitless line-heights, and a hard 16px floor for body text. Both fronts are the same value in two costumes: respect for the visitor's data, eyes, and settings.

---

## Exercises — show me

Each maps to a question from the top. All in `~/web/` — and for the image ones, the proof lives in the **Network panel**, not the rendering.

1. **(Q1)** Take your heaviest image and show me the crime scene: Network panel, transferred size, at phone width. One sentence: who pays that cost and in what currency?
2. **(Q2)** Fix it: export three widths, write the `srcset` with width descriptors and a `sizes` that honestly describes the slot. Show me the Network panel requesting a *small* file at phone width and a *larger* one after widening + hard reload. Then explain the division of labor: what did you decide, what did the browser decide, and what did it base the decision on?
3. **(Q3)** Reproduce the distinction table from memory — resolution switching vs art direction, who decides, which tool. If your site has a hero that deserves a tighter mobile crop, build the `<picture>` version and show both crops by dragging across the breakpoint.
4. **(Q4)** Add `loading="lazy"` to your below-the-fold images, reload with the Network panel open, and show me the lazy ones *not* downloading until you scroll toward them. One sentence: why must the hero never get this attribute?
5. **(Q5)** Put the `65ch` ceiling on your text blocks. Show me a paragraph at ~1280px before and after, and tell me the comfortable range and why lines beyond it hurt (the return-sweep, in your own words).
6. **(Q6)** Give your site's `h1` a `clamp()` size. Demonstrate both axes: drag the window (glide, no jumps), then `Ctrl` `+` zoom (heading grows too). Point at the term in your `preferred` value that makes the second axis work, and tell me what breaks for whom if it's missing.
7. **(Q7)** Show me your body text at exactly 375px: `font-size` computed at ≥16px (DevTools Computed panel), unitless line-height, inputs included. One line: what does iOS do to pages that ignore this, and what is it telling you?
