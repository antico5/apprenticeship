# The multi-device problem — one page, a thousand screens

*Part of Layer 3 — The Web's Materials · Chapter 8: Responsive Design · reading time ~25–40 min · build every example in real files.*

Do this before reading another line. Open your `~/web/` site in the browser, open DevTools, and click the little phone-and-tablet icon in the top-left corner of the DevTools panel (or press `Ctrl+Shift+M`). Pick "iPhone SE" from the dropdown at the top. Look at your site.

If you're like everyone who does this for the first time: it's tiny. The whole desktop layout is there, shrunk down like a photograph of a website — text you'd need a magnifying glass to read, your carefully centered column now a sliver, everything technically *present* and practically *useless*. That miniature disaster is the starting pain of this chapter, and it has a specific, knowable cause that we're going to fix in the next twenty minutes. But first you need to understand why the browser did that — because it turns out the browser is *lying to your page about its own width*, on purpose, for historical reasons that go back to 2007.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why does a page with no special preparation appear zoomed-out and miniature on a phone — what is the browser actually doing?
2. What did the web do about phones *before* responsive design, and why did that approach lose?
3. What does `<meta name="viewport" content="width=device-width, initial-scale=1">` actually tell the browser, piece by piece?
4. What does **mobile-first** mean as a way of *designing and writing CSS* — and why does the desktop-first alternative rot?
5. How do you use DevTools device mode properly: presets, free resizing, and what that "DPR" number is?
6. Why is the phone view the first thing a client will judge — what do the traffic numbers actually say?

---

## A short history of the problem

> **The web worked fine for a decade before smartphones. What broke, and what were the attempts to fix it?**

**Act one: the desktop-only web.** From the 90s through the mid-2000s, web pages were designed for one kind of screen: a monitor, somewhere between 800 and 1280 pixels wide. Designers often just fixed the layout at a set width — `width: 960px`, center it, done. Every visitor had roughly the same window, so nobody had to think about adaptation. The page was a printed poster that happened to be on a screen.

**Act two: the m-dot era.** Then the iPhone (2007) and its successors put a full browser on a 320-pixel-wide screen, and the poster didn't fit. The first industry answer was to build a **second website**: you'd detect a phone and redirect it to `m.example.com` — a separate, stripped-down site with its own HTML, its own CSS, its own bugs. Some of these still exist; you may have been bounced to one. The approach worked, in the way that maintaining two houses "works": every feature built twice, every fix applied twice, content drifting out of sync, links shared from a phone opening the crippled version on desktop. Teams bled time keeping the twins alike. The pain wasn't technical, it was *economic* — double maintenance forever.

**Act three: responsive design.** In 2010 the industry converged on a different idea: **one HTML document, one URL, whose CSS adapts to the space it's given.** Not a mobile site and a desktop site — a single page that *responds*. The same content, restructured by rules you write: a three-column layout that becomes one column when narrow, images that shrink to fit, type that stays readable. That's what "responsive" means, and it's not an optional nicety anymore — it's the baseline definition of a professionally built page. This whole chapter is act three.

---

## The viewport meta tag, finally explained

> **Chapter 2 told you to put `<meta name="viewport" content="width=device-width, initial-scale=1">` in every `<head>` and promised an explanation later. It's later. What does that line do?**

To understand the fix, understand the lie it fixes.

When the iPhone shipped, essentially every page on the web was a fixed-width desktop poster. If Mobile Safari had rendered those pages at the phone's true width (320px), every site on earth would have shattered — a 960px layout crammed into 320px of space. So Apple made a pragmatic choice: the phone browser would *pretend* to be a desktop browser. It renders the page into a **virtual viewport about 980px wide** — an imaginary desktop-sized canvas — and then scales that whole canvas down to fit the physical screen. The page thinks it has 980 pixels; the user gets a shrunken photograph of a desktop site and pinch-zooms around it. Every mobile browser copied this behavior, and it's *still the default today*. That's exactly what you saw in the opening demo: your page was laid out on the imaginary 980px canvas and miniaturized.

This was a decent bridge for old pages, but it's poison for a page you're deliberately designing for small screens — you *want* the browser to tell your CSS the truth. The viewport meta tag is how you opt out of the lie:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Piece by piece:

- `width=device-width` — *"don't use the fake 980px canvas; make the layout viewport as wide as the actual device."* On that iPhone SE, your CSS now sees ~375px of width, which is the truth. Percentages, media queries, viewport units — everything downstream of this chapter depends on the browser reporting real numbers.
- `initial-scale=1` — *"start at 100% zoom, one CSS pixel to one device-independent pixel."* No initial zoom-out, no shrunken poster.

See it flip with your own eyes. In device mode, pick a phone preset and load a bare test page *without* the meta tag: miniature poster. Add the one line to the `<head>`, reload: the text is suddenly *normal-sized*, the page uses the real width, and — if you haven't done the rest of this chapter yet — some things probably overflow horizontally now. **That's correct and expected.** The meta tag doesn't make a page responsive; it makes the browser stop hiding that your page *isn't responsive yet*. It turns the vague "everything is tiny" problem into concrete, fixable problems: *this* image is too wide, *this* fixed-width box overflows. The rest of the chapter fixes them.

One habit to lock in now: this tag goes in **every HTML document you ever create**, first thing, alongside `charset`. It's not a responsive-projects-only tag. A page without it can't be made responsive, because its media queries and percentages would be reasoning about an imaginary canvas.

---

## Mobile-first is a mindset, not a buzzword

> **You'll hear "mobile-first" constantly. Is it a rule about CSS syntax, a design philosophy, or marketing noise?**

It's a working method, and it earns its keep twice — once in design, once in code.

**In design:** start with the narrow screen, because the narrow screen is *honest*. A 375px-wide column has room for a heading, a paragraph, one image, one action. You cannot fit your nav, your sidebar, your three banners and your newsletter box — so you're forced to answer the real question: *what actually matters on this page, in what order?* Content priorities become brutal and explicit. Then, as the screen grows, you **enhance**: the stacked sections spread into columns, the nav unfolds into a row, spacing breathes. Wide layouts designed this way feel calm, because they're a comfortable arrangement of things that already earned their place.

**Desktop-first is the same movie in reverse, and it rots.** You design the spacious version first, cramming in everything because there's room — and then you have to *squeeze*: override widths down, hide things, shrink type, stack what was side-by-side. In CSS terms, your stylesheet becomes a base of desktop rules plus a growing tail of `max-width` queries whose only job is to *undo the base* — override upon override, each breakpoint fighting the styles above it. Six months later nobody can change a base rule without re-testing every override that cancels it. Mobile-first CSS inverts this: the base styles are the simple narrow layout (which is mostly just normal document flow — cheap to write, hard to break), and each `min-width` query *adds* structure for bigger screens instead of subtracting it. Additions compose; subtractions conflict. You'll write this style hands-on in [section 3](./03_media_queries.md) — for now, absorb the direction: **design narrow first, enhance outward.**

---

## Device mode, properly

> **You can't keep twelve phones on your desk. How do you check other screens from the machine you're already on?**

DevTools **device mode** (the phone/tablet icon, `Ctrl+Shift+M`) is your daily simulator, and it's worth two minutes of guided tour:

- **The preset dropdown** gives you real device dimensions — iPhone SE (375px, the honest "small phone" check), a Pixel, an iPad. Presets also apply the device's user-agent string and touch simulation, so pages behave roughly as they would there.
- **"Responsive" mode** — the more important one — lets you *drag* the viewport edge freely to any width. This is how you find where *your* layout breaks, rather than checking three arbitrary devices. The width/height readout at the top is live; you'll be quoting those numbers when you choose breakpoints in section 3.
- **The throttling dropdown** can simulate slow networks — remember it exists for [section 4](./04_responsive_images_and_typography.md), where image weight becomes the topic.
- **DPR** (device pixel ratio), shown in the toolbar: phone screens pack 2–3 physical pixels into each CSS pixel, which is why a "375px" phone can have a 1125-pixel-wide screen — one line to file away until `srcset` in section 4, where it matters.

One honesty note to carry from day one: device mode is an *emulator* — it fakes dimensions and touch, not real rendering engines, real fingers, or real network conditions. It's the right tool for the hundreds of checks you'll do per day; it's not a substitute for opening the site on an actual phone before you call something done. Section 5 turns that into a ritual.

---

## Why this is the first thing clients judge

> **Is mobile really that big a deal, or is this developer perfectionism?**

The numbers settle it: for years now, **more than half of global web traffic comes from phones** — for many consumer sites it's 60–70%, and in most of Latin America the mobile share is *higher* than the global average, because for a lot of people the phone is the primary or only computer. Google indexes and ranks the *mobile* version of sites. And there's a sharper, more commercial version of the fact: when you send a client a link to review, there's an excellent chance they open it **on their phone, from a chat app, within a minute** — before they ever see it on a desktop. The phone view isn't the edge case; it's the first impression. A studio that ships pages that fall apart at 375px is telling clients, in the first five seconds, that it doesn't check its work. That's why this chapter exists, and why its final section ends in a checklist rather than a shrug.

---

## The mental model to keep

> **A web page is not a poster with one true size — it's a liquid that must take the shape of whatever container it's poured into.** By default, mobile browsers hide non-adaptive pages behind a fake 980px canvas; the viewport meta tag switches off the fake and makes the browser tell your CSS the truth about its width. From there, *you* own the adaptation — and you build it narrow-first, because the narrow screen forces honest priorities and produces CSS that adds structure outward instead of subtracting it inward.

Everything else in this chapter is technique in service of that model.

---

## Exercises — show me

Each of these maps to a question from the top. Do them in real files in `~/web/` and show me the results — live in device mode, or as before/after screenshots.

1. **(Q1, Q3)** Create `~/web/viewport-demo.html`: a valid document with a heading and two paragraphs, **deliberately omitting** the viewport meta tag. Open it in device mode on the iPhone SE preset and show me the miniature-poster effect. Then add the meta tag, reload, and show me the difference. Explain in your own words what the browser was doing *before* the tag — including the approximate width it was pretending to have.
2. **(Q3)** Tell me, piece by piece, what `width=device-width` and `initial-scale=1` each instruct the browser to do — and why the tag belongs in every document you ever write, not just "mobile projects."
3. **(Q2)** In two or three sentences: what was the m-dot approach, and what was the cost that killed it? Bonus if you can name what responsive design keeps *single* that m-dot duplicated.
4. **(Q5)** With your main `~/web/` site open in device mode: show me a device preset, then switch to Responsive and drag the width slowly from ~1200px down to ~360px. Narrate what you see — and point out at least two specific places where your current layout breaks or gets ugly. (Don't fix them yet. This is the pain inventory; the next two sections are the relief.)
5. **(Q4)** Explain mobile-first to me as if I were a client who asked "so you design the phone version first? why?" — one answer about design priorities, one about why the CSS stays maintainable.
6. **(Q6)** In one or two sentences: why does the studio treat the phone view as the first thing checked before sending any link to a client?
