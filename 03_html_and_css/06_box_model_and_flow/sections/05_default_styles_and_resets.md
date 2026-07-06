# Default styles & resets — the stylesheet you never wrote

*Part of Layer 3 — The Web's Materials · Chapter 6: The Box Model & Flow · reading time ~20–30 min · build every example in real files.*

You've hit this moment several times in this chapter already: the DevTools box diagram shows an element wearing a margin — orange, measurable, undeniably there — and you scan your stylesheet and *you never wrote it*. Headings arrive with air above and below. The whole page keeps a polite gap from the window's edge. Lists indent themselves and grow bullets. You didn't ask for any of it, and neither did chapter 5. Someone else has been styling your pages since your very first `<h1>` back in chapter 2. This lesson catches them in the act — and then teaches you the small professional opening move that keeps their choices from ambushing your layouts: the reset.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. A page with zero CSS still has big bold headings, spaced paragraphs, indented bulleted lists, and margins you never wrote. Where is all of that coming from?
2. Where in DevTools do you *see* the browser's own rules on any element — so "mystery margin" stops being a mystery forever?
3. When the browser's stylesheet and yours set the same property, who wins — and how does that fit into the cascade from chapter 5?
4. What is a CSS reset, and why does nearly every professional stylesheet open with one?
5. Line by line: what does each rule in the minimal reset do, and what classic bug does each prevent — including the mysterious gap that appears under images?
6. When should a list keep its bullets and indentation, and when should you strip them?
7. What are normalize.css and the famous "modern resets" — and what's the case for starting with a reset you can defend line by line instead?

---

## The page that styles itself

> **Delete every line of CSS from a page. What should be left — raw, shapeless text? Look again.**

Make a new file, `~/web/naked.html`, with your usual skeleton but **no stylesheet at all**:

```html
<h1>A completely unstyled page</h1>
<p>This paragraph has a <a href="#">link</a> and some <strong>bold text</strong>.</p>
<h2>A list, for science</h2>
<ul>
  <li>first thing</li>
  <li>second thing</li>
</ul>
<blockquote>And a quote, indented by nobody.</blockquote>
```

Open it. Zero CSS — and yet nothing about it is raw. The `<h1>` is huge and bold. The paragraphs have vertical space between them. The list is indented and wearing bullets. The link is blue and underlined; the `<strong>` is bold; the blockquote has stepped inward from both sides. And the entire page keeps a thin frame of whitespace from the window's edge — a margin, on a page with no stylesheet.

So who wrote that CSS? **The browser did.** Every browser ships with a stylesheet of its own — the **user-agent stylesheet** — and applies it to every page on earth *before* yours gets a say. "Unstyled HTML" doesn't exist; what you've been calling unstyled is simply the browser's house style. Every default you've ever taken for granted — block vs inline itself, from two lessons ago, is literally a `display` value in that stylesheet — is a rule someone wrote, and you can go read it.

Prove it, with the habit this chapter has drilled: inspect the `<h1>` and scroll its Styles panel. Below any author rules you'll find entries labeled **`user agent stylesheet`** — no file link, because it lives inside the browser: a `font-size: 2em`, a `font-weight: bold`, margins above and below. Select the `<body>`: there's `margin: 8px` — *that's* the frame around every page you've ever built. Select the `<ul>`: padding of about `40px` on the start side, `list-style-type: disc`. From today, "where is this margin coming from? I never wrote it" is a five-second DevTools question, not a mystery.

Why do browsers do this? Because HTML is older than CSS, and a document must be readable with no author styles at all. The defaults are **document-flavored** — sensible for a 1995 research paper: prominent headings, spaced paragraphs, indented quotes. And that's exactly the problem: they're tuned for *prose*, and they quietly fight you the moment you build an *interface*.

---

## The third stylesheet in the room

> **If the browser has a stylesheet and you have a stylesheet, and both set `margin` on the `<body>` — who wins?**

You do. Essentially always. Chapter 5's cascade sorted *your* rules against each other — specificity, source order. But there's a coarser sorting that happens first, by **origin**: rules from the **user-agent** stylesheet lose to rules from the **author** (that's you), regardless of selector specificity. One humble `body { margin: 0 }` from you beats the browser's default, no fight, no `!important`, nothing clever.

So overpowering the defaults is never the problem. **Knowing they're there** is the problem — every one of them will happily sit under your layout until it surfaces as a bug: an 8px gap you can't account for, a form that ignores your font, a phantom stripe under an image. Which suggests the professional habit: don't discover the troublesome defaults one afternoon-eating bug at a time. Neutralize the known offenders up front, in the first lines of every stylesheet you ever write. That habit has a name — a **reset** — and you already own its first three lines.

---

## The reset, line by line

> **Which defaults earn a preemptive strike — and why exactly those?**

Not all of them. Most of the user-agent stylesheet is doing honest work you'd only have to rebuild — bold headings, spaced paragraphs, underlined links are *good* defaults. A reset targets the handful that consistently fight interface work. Here is the minimal professional one. It goes at the top of your `~/web/` stylesheet **today**, and at the top of every project you start from now on — and unlike the famous kitchen-sink resets, you'll be able to defend every line of it:

```css
/* ---- reset ---- */

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}

input,
button,
textarea,
select {
  font: inherit;
}
```

Line by line, with the bug each one buries:

**`box-sizing: border-box`, universally.** You wrote this in the first lesson of this chapter, and now you know exactly what kind of thing it is: an author-origin override of a bad default, performed as an opening ritual by the entire industry. Nothing new to add — except that from today it's formally **line one of your reset file**, not a loose habit.

**`body { margin: 0 }`.** There's the 8px frame from `naked.html`, executed. It existed so bare documents wouldn't touch the glass — reasonable for prose, wrong for interfaces, which almost always want to own their edges. See it die properly: give your site's header a background color, notice the white gutter between it and the window on all sides, add the reset line, and watch the header finally reach the edges. Your content's breathing room is already handled the *right* way — by the padded, centered column you built two lessons ago.

**The `img` rule.** The first two lines are old friends — the grenade pin from the sizing lesson, now promoted into the reset where it belongs. The new line is `display: block`, and it kills one of the strangest bugs on the web. Build it: put an image inside a `<div>` with a background color, no padding, no margin — and look closely at the bottom. A gap, a few pixels of background peeking out **under the image**. Check the box diagram: no padding, no margin, nothing. So what is it? Remember the display lesson: an `<img>` is **inline by default** — it obeys the geometry of *text*. It sits on the line's baseline like a giant character, and lines reserve room *below* the baseline for descenders — the tails of y, p, and g. That gap is descender space for letters that don't exist. `display: block` opts the image out of text geometry entirely, which is right for almost every image in an interface: they're layout objects, not words. (For the rare image that genuinely lives inside a sentence — a tiny inline icon — you set it back explicitly, and now you'll know why.)

**`font: inherit` on form controls.** Build this one too: put an `<input>` and a `<button>` next to a styled paragraph. They ignore your beautiful `font-family` and render in some small system font — because form controls are the great exception to the inheritance you learned in chapter 5: **they don't inherit fonts.** The user-agent stylesheet gives them the operating system's own control fonts, for that "why does my input look different from everything else" classic. `font` is a shorthand — family, size, weight, line-height in one word — so this single line makes every control obey your typography like any other element. (Everything *else* about styling forms — borders, focus states, the whole ordeal — is a chapter 9 topic; this one line just removes the daily irritation now.)

And one more rule that belongs in your toolkit but **not** blanket in the reset:

```css
nav ul {
  list-style: none;
  margin: 0;
  padding: 0;
}
```

> **Chapter 3 taught you that navigation menus are lists. But a navbar with bullets and a 40px indent looks ridiculous. Do lists have to look like lists?**

No — bullets and indentation are *prose* defaults, and this rule strips them wherever a list is doing **navigation** duty rather than content duty. The judgment call is the point: a list of steps inside an article should absolutely keep its bullets — readers rely on them — so scope the stripping to where it belongs (here, lists inside `<nav>`) instead of nuking every list on the page. Add it to your site under the reset and watch your nav links stop pretending to be groceries. And keep it warm: **the first build of the next chapter is a real navbar, and it starts from exactly this rule.**

---

## The famous resets — and the honest line

> **Search "CSS reset" and you'll drown: normalize.css, the Meyer reset, assorted "modern resets" a page long. Should you be using one of those instead?**

Know what they are, because you'll meet them in every codebase. The old **Meyer reset** zeroes nearly everything — margins, padding, list styles, the works — scorched earth, then you rebuild. **normalize.css** took the opposite philosophy: keep the useful defaults, but iron out the *differences between browsers* so every browser starts from the same place. The **modern resets** (Andy Bell's and Josh Comeau's are the ones people pass around) are short, opinionated, and — you'll notice with some satisfaction — largely made of the exact lines you just wrote, plus a few conveniences you don't have context for yet.

They're fine tools, and inheriting one in a client's codebase is normal life. But pasting forty lines you can't explain into line one of every project is the opposite of everything this plan stands for — that's not a foundation, it's a lucky charm. So the house rule: **start from the minimal reset you can defend line by line, and let it grow only when a real pain justifies a new line.** By the time yours has grown to resemble the famous ones, you'll understand every line of theirs too — and that's the difference between using a reset and wearing one.

One more calibration, so the reset doesn't become a reflex of contempt: the user-agent stylesheet is mostly your **ally**. It's why a half-finished page is still readable, why forms work before you style them, why the web degrades gracefully. A reset removes the defaults that fight interfaces — not the ones that serve documents.

---

## Aside — the strange names in DevTools

While reading user-agent rules you'll have noticed oddities like `margin-block-start` and `padding-inline-start` where you expected `margin-top` and `padding-left`. These are **logical properties**: the same box model layers, named relative to the *writing direction* instead of the compass — `block` is the direction paragraphs stack, `inline` is the direction text runs. In English, left-to-right, `margin-inline-start` simply *is* `margin-left`. They exist because not every language runs the way English does (Arabic and Hebrew flow right-to-left, and the logical names let one stylesheet serve both), and modern codebases and DevTools increasingly emit them. Nothing new to learn about the box — just recognize them as writing-direction-relative aliases of the names you know, and don't be thrown. The physical names are fine for now.

---

## The mental model to keep

> **There is no unstyled HTML: the browser applies its own user-agent stylesheet to every page before yours, which is why bare pages have bold headings, indented bulleted lists, and margins nobody wrote — and DevTools shows you every one of those rules on demand.** In the cascade, the user-agent origin loses to any author rule, so defaults are trivial to override and dangerous only when unknown — hence the reset: a few opening lines that preemptively neutralize the interface-hostile ones. `border-box` everywhere, `body { margin: 0 }`, images as full-citizen blocks that can't overflow or grow phantom baseline gaps, form controls inheriting your fonts — plus list chrome stripped exactly where a list is navigation, not prose. The big famous resets are industrialized versions of the same idea; use one you understand line by line.

---

## Exercises — show me

Do these in `~/web/` — the reset itself is a keeper and stays at the top of your site's stylesheet. Narrate the *why* of every line; that's what proves the rung.

1. **(Q1, Q2)** Build `naked.html` with no stylesheet and walk me through it: name four styles that are visibly present with zero CSS, then show me each one's actual rule in the `user agent stylesheet` entries in DevTools — including whose `margin: 8px` frames the page.
2. **(Q3)** Override one of those defaults with the plainest selector possible (say, `body { margin: 0 }`) and show me it winning in the Styles panel — the browser's rule struck through. Then tell me in one sentence *why* yours won, using the word "origin."
3. **(Q5)** The frame: give your site's header a background color and show me the white gutter around it, then add `body { margin: 0 }` and show the header owning the edges. Tell me where your text's breathing room comes from instead.
4. **(Q5)** The image gap: put an image in a background-colored div and show me the phantom stripe underneath. Prove with the box diagram that it's neither padding nor margin, explain it in text-geometry terms (what was that space reserved for?), then kill it with `display: block`.
5. **(Q5)** The mismatched controls: an `<input>` and a `<button>` next to a styled paragraph, ignoring your fonts. Explain what form controls refuse to do that every other element does, then fix it with one line.
6. **(Q6)** Strip the list chrome from your site's nav — scoped, not global — and show me a content list elsewhere still wearing its bullets. Give me the one-sentence rule for when bullets stay.
7. **(Q4, Q7)** Assemble the full minimal reset at the top of your site's stylesheet and defend it to me line by line — each line's bug, from memory. Then, in two sentences: what does normalize.css do differently from a scorched-earth reset, and why do we start minimal instead of pasting either one?
