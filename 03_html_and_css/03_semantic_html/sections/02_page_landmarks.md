# Page landmarks — the skeleton every page shares

*Part of Layer 3 — The Web's Materials · Chapter 3: Semantic HTML · reading time ~35–45 min · build every example in real files.*

Look at almost any site you use: a strip across the top with the logo and menu, the actual content in the middle, maybe a side column, and a strip at the bottom with the copyright and small links. That layout is so universal you stopped seeing it years ago. Now the question this section answers: your pages *have* those regions too — you can point at them on screen — but does your **markup** say where they are? After the last section you know that "I can see it" and "the page states it" are very different things. HTML has a dedicated vocabulary for exactly these regions. They're called **landmarks**, and together with headings they form the skeleton that every machine reader navigates by.

This is the section where semantic HTML stops being a principle and becomes a concrete set of tools.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What are the landmark elements — `header`, `nav`, `main`, `footer`, `aside` — and what job does each one declare?
2. Why must a page have **exactly one** `main`, and what belongs inside it vs outside it?
3. `section` vs `article`: what are the two litmus tests, and how do you apply them to real content?
4. How do `h1`–`h6` work as the page's **outline**, and what are the rules of a well-formed heading hierarchy?
5. What are `address` and `time` for, and what does the `datetime` attribute give machines that the visible text doesn't?
6. How does a screen-reader user actually *use* landmarks and headings to navigate — what does good structure buy them, concretely?
7. How do you inspect a real site's landmark structure in DevTools?
8. How do you mark the **current page** in a nav so that machines know it too — what attribute does the job, and what does a screen reader do with it?

---

## The five regions

> **Every page has a top strip, a menu, the content, maybe a side column, and a bottom strip. How do you *say that* in markup?**

One element per job. Here they are, top to bottom:

**`<header>`** — the introductory strip of the page: typically the site name or logo, and often the navigation. Careful with a name collision: this is **not** `<head>`. The `<head>` (chapter 2) holds invisible metadata *about* the document; `<header>` is visible content — the banner your visitor sees. They just share an unfortunate root word.

**`<nav>`** — a block of **navigation links**: the site menu, a table of contents, breadcrumbs. Not every group of links deserves a `nav` — the test is whether it's a *navigation block*, a set of links whose job is to move you around the site or page. Three related-article links at the end of a post: just links. The site menu: `nav`. (A footer's small link list usually doesn't need its own `nav` unless it's substantial.)

One `nav` detail that belongs in your hands from day one: **marking the current page**. When the visitor is on the About page, the About link in the menu is special — and by now you know that "special" must be *stated*, not just painted. A CSS class could change how the link looks, but it says nothing a machine can trust; the honest tool is the attribute **`aria-current="page"`** on that one link. A screen reader announces it — *"About, current page, link"* — so the user knows where they are without seeing any highlight; and CSS can style that same link by targeting `[aria-current="page"]` (that's a selector — chapter 5's business), so the visual highlight hangs off the honest claim instead of a parallel class that can drift out of sync. This unit's capstone requires a nav with the current page indicated, and this attribute is exactly how it's done — file it now.

**`<main>`** — the main content: the part that makes *this page* this page. Everything that would survive if you stripped away the shared frame (header, menu, footer) that every page on the site repeats.

**`<footer>`** — the closing strip: copyright, contact links, the small print.

**`<aside>`** — content **related to but separable from** the main content: a sidebar of links, a pull-quote, a "related posts" box, an ad slot. The test: if you deleted it, would the main content still make complete sense? If yes, it's an aside.

A minimal full-page scaffold, then — memorize this shape, because you will type it for the rest of your career:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My Pizza Journey</title>
</head>
<body>
  <header>
    <h1>My Pizza Journey</h1>
    <nav>
      <ul>
        <li><a href="/" aria-current="page">Home</a></li>
        <li><a href="/posts.html">Posts</a></li>
        <li><a href="/about.html">About</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <!-- the content that makes THIS page unique -->
  </main>

  <aside>
    <!-- optional: related links, a side note -->
  </aside>

  <footer>
    <p>© 2026 myUser</p>
  </footer>
</body>
</html>
```

Render it: visually almost nothing changes compared to divs — these elements carry barely any default styling. That's the point of the last section: you're not writing this for the pixels. You're writing it for the readers who see only structure. The payoff arrives at the end of this section, and it's concrete.

---

## Why exactly one `main`

> **The rule says one `main` per page. Why so strict, when you can have several `header`s or `nav`s?**

Because `main` answers a question that must have a single answer: *"where does the actual content start?"*

Think about what a screen-reader user endures without it. Every page on your site begins with the same header and the same fifteen navigation links. Reading top to bottom means re-hearing all of it on *every page load* before reaching anything new. The single `main` landmark is the escape hatch: one keystroke, "jump to main content," done. If there were two `main`s, the question "where's the content?" has two answers — which is no answer. So: **exactly one `main` per page**, it goes directly inside `body`, and it does *not* contain the site-wide header/nav/footer — those frame it from outside.

(`header` and `footer` are allowed to repeat because they can also serve *inner* structures — an `article` can have its own `header` with its title and date, and its own `footer` with tags or author info. The outermost ones are the page's; inner ones belong to their nearest ancestor. Don't overuse this — but don't be surprised when you see it in the wild.)

---

## `section` vs `article` — the two litmus tests

> **Inside `main`, content has parts. Two elements group them — how do you pick?**

This is the classic point of confusion, so get the two tests down precisely.

**`<article>`** is a **self-contained, independently distributable** piece of content. The litmus test: **would it make sense on its own in an RSS feed** — or forwarded in an email, or shown as a card on some other site — *without the rest of the page around it*? A blog post: yes. A news story: yes. A product card, a recipe, a single comment: yes (an article can be small!). The second half of your "About" page: no — it only means something as part of that page.

**`<section>`** is a **thematic grouping of content within something larger** — a chapter, not a book. The litmus test: **does it deserve its own heading?** A `section` should virtually always start with an `h2`–`h6` naming what it is. If you can't say what heading a section would carry, that's the tell that you don't have a *section* — you have either an anonymous styling box (that's a `div` — next lesson) or content that just continues its parent.

They nest in both directions, and both directions are legitimate:

- **Sections inside an article:** a long blog post with an intro, "The method," and "Results" — one `article`, three `section`s inside it.
- **Articles inside a section:** a homepage area titled "Latest posts" containing three post teasers — one `section` (it has a heading, but the *area* isn't independently distributable), three `article`s inside it (each teaser stands alone).

Worked example — a posts page:

```html
<main>
  <h1>All posts</h1>

  <section>
    <h2>2026</h2>
    <article>
      <h3>Week 3: The Dough Finally Rose</h3>
      <p>After two failed batches...</p>
      <a href="/posts/week-3.html">Read more</a>
    </article>
    <article>
      <h3>Week 1: Everything Went Wrong</h3>
      <p>I began with confidence and...</p>
      <a href="/posts/week-1.html">Read more</a>
    </article>
  </section>
</main>
```

When in doubt, run the tests in order: *independently distributable?* → `article`. *Thematic part with a natural heading?* → `section`. *Neither?* → it's probably just a `div`, and that's fine — the next lesson is exactly about that case.

---

## Headings revisited — the outline inside the landmarks

> **You met `h1`–`h6` in chapter 2 as "titles of different sizes." What are they really?**

They're the page's **outline** — the nested table of contents of your document, exactly like the structure of a well-organized paper:

```
h1  The whole page is about this
    h2  First major part
        h3  Sub-part of that
        h3  Another sub-part
    h2  Second major part
```

Landmarks and headings are the two halves of one skeleton: landmarks divide the page into *regions* (where's the nav, where's the content), headings divide the *content* into an outline (what does it say, in what structure). Machine readers use both, and they're the two navigation menus a screen reader offers.

The rules of a well-formed outline — few, and worth being strict about:

1. **One `h1` per page**, stating what the page is about. (HTML technically permits more; professional practice and every audit tool want one.)
2. **Never skip levels going down.** After an `h2` comes `h3`, not `h5`. Going back *up* to any higher level is fine — that's just closing a subsection.
3. **Choose by structure, never by size.** This is the amateur trap: "h4 looks about right here." No — the level states *where this heading sits in the outline*, nothing else. Any heading can be given any size the moment you have CSS (chapter 5). If your h2 looks too big, that's a styling problem with a styling solution — not a reason to lie in the outline.
4. **A heading labels the block that follows it** — everything up to the next heading of the same or higher level. If nothing follows a heading, or it's just a piece of big text with no block to label (a slogan, say), it shouldn't be a heading at all.

Rule 3 deserves one more beat, because the temptation is real and the fix is always the same: **outline first, sizes later**. You're writing the table of contents of a document. Would a book's chapter 2 become "sub-sub-section 2.1.1" because the designer liked smaller chapter titles? Exactly.

---

## Two small precision tools: `address` and `time`

> **"June 29, 2026" — a human reads a date. What does a machine read?**

A string. `"June 29, 2026"`, `"29/06/2026"`, `"yesterday"` — humans parse these effortlessly; machines shouldn't have to guess (is 04/05 April or May?). The **`<time>`** element carries both versions at once: the human text as content, the machine format in the `datetime` attribute:

```html
<p>Published <time datetime="2026-06-29">June 29, 2026</time></p>
<p>The workshop starts at <time datetime="2026-07-15T18:30">6:30 PM on July 15</time></p>
```

The `datetime` format is the international standard — `YYYY-MM-DD`, with an optional `THH:MM` for times — unambiguous, sortable, universal. This is your first meeting with a pattern you'll see everywhere in your career: **the human-readable and the machine-readable versions of the same fact, stored together.** Search engines use it for event and article dates; browsers and agents can offer "add to calendar"; and no reader has to guess what 04/05 means.

**`<address>`** is smaller and commonly misunderstood: it marks up **contact information for the nearest `article` or the page as a whole** — not any postal address that happens to appear in your content. Typical use, in a page footer:

```html
<footer>
  <address>
    Questions? <a href="mailto:hello@myuser.dev">hello@myuser.dev</a>
  </address>
  <p>© 2026 myUser</p>
</footer>
```

A shop's street address in an article about that shop is *content*, not the page's contact info — regular markup, no `address` element. Small tool, precise job.

---

## The payoff, made concrete — how a screen reader walks your page

> **You've now written a dozen structural tags that changed nothing on screen. What exactly did anyone gain?**

Time to cash the check from the last section. Here's how a proficient screen-reader user actually experiences your scaffold — this is real, standard behavior of NVDA, JAWS, VoiceOver, and Orca, not a best case:

They land on your page. One keystroke pulls up the **landmark list**: *"banner, navigation, main, complementary, contentinfo"* — those are the accessibility names your `header`, `nav`, `main`, `aside`, `footer` announce. They jump straight to *main*, skipping your fifteen nav links entirely. Another keystroke pulls up the **headings list** — your `h1`/`h2`/`h3` outline, with levels — and they scan it exactly the way your eyes scan a page's headlines, then jump to the section they came for. Press `H` — next heading. Press `2` — next `h2`. The whole page is *skimmable without sight* — because your markup published the skeleton.

Now the div-soup version of the same page: the landmark list is **empty**. The headings list is **empty**. The only option left is reading linearly through everything, every page, every visit. Same pixels, radically different experience — and the entire difference is the tags you chose. That's what you gained. And per the last section, the same skeleton is serving reader mode, crawlers, and AI agents in the same breath.

---

## Seeing the skeleton in DevTools

> **Can you *look at* a page's landmark structure, on your site or anyone's?**

Yes — and this should join your inspect-first habit. Two ways in Firefox DevTools:

1. **The Inspector itself**: with your scaffold, the tag tree *is* the landmark structure — `header`, `main`, `footer` visible at a glance directly under `body`. On real sites they're often buried in wrapper divs; search the inspector (`Ctrl+F` inside it) for `<main` or `<nav` to find them.
2. **The Accessibility panel** (right-click → Inspect → *Accessibility* tab; enable it if prompted). This shows the **accessibility tree** — the page *as assistive technology receives it*: your `header` appears as `banner`, `nav` as `navigation`, `main` as `main`, `aside` as `complementary`, `footer` as `contentinfo`, and every heading with its level. This panel is the ground truth for "what did I actually publish to machine readers?" — if a region doesn't show up here, it doesn't exist for a screen reader.

Spend ten minutes inspecting sites you respect. You'll quickly notice who builds their skeleton and who ships soup — and you now know exactly what that difference costs.

---

## The mental model to keep

> **Every page is a skeleton with content hung on it — and the skeleton must be *stated*, not just visible.** Landmarks name the regions (one `header`, `nav`, exactly one `main`, `aside`, `footer`); headings `h1`–`h6` form the outline *within* the content, chosen by structure and never by size; `article` is what stands alone (the RSS test), `section` is a titled part of something bigger (the heading test). State the skeleton once, and every machine reader — screen reader, crawler, reader mode, agent — can navigate your page the way sighted eyes do: by skipping to what matters.

---

## Exercises — show me

All in `~/web/`, shown live in the browser and DevTools. Each is tagged to the question(s) it proves.

1. **(Q1, Q2, Q8)** Restructure your site's `index.html` with the full scaffold: `header` (with your site title and a `nav` to your other pages), exactly one `main`, and a `footer`. In every page's nav, put `aria-current="page"` on the link that points to the page you're on. Then tell me, pointing at the file: why does the `nav` live *inside* `header` but `main` doesn't, what's the one question `main` exists to answer — and what does a screen reader announce for the `aria-current` link that it doesn't for the others?
2. **(Q3)** Create or rework a `posts.html`: a `section` titled "Latest posts" (real heading) containing at least two `article` teasers, each with its own heading and a link. Then apply both litmus tests out loud: why is each teaser an `article`, and why is the group a `section` and not an `article`?
3. **(Q4)** On paper or in a comment at the top of one of your pages, write the heading outline of that page as an indented list — then show me the outline and the page side by side, and confirm: one `h1`, no skipped levels, every heading chosen by structure. If you find a violation, fix it and tell me what was wrong.
4. **(Q5)** Add a `<time>` element with a proper `datetime` attribute to each post teaser's date, and an `<address>` with your (fake is fine — `hello@myuser.dev`) contact email in the site footer. Explain: what does `datetime="2026-06-29"` give a machine that the visible text "June 29, 2026" doesn't guarantee?
5. **(Q7)** Open your restructured `index.html` in Firefox, open the **Accessibility panel**, and show me your landmarks in the accessibility tree — point at `banner`, `navigation`, `main`, `contentinfo` and say which of your elements produced each.
6. **(Q6, Q7)** Inspect one big real site (Wikipedia and MDN are good) in the Accessibility panel. Show me its landmark structure and heading outline, and tell me in two sentences how a screen-reader user would get from page load to the section they want — naming the actual jumps they'd make.
7. **(Q2)** Trick question, answered with your files open: your `soup.html` from the last section has zero landmarks. Without fixing it, tell me exactly what a screen-reader user's landmark list and headings list would show for it, and what their only remaining navigation strategy is.
