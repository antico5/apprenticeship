# Milestone 1 — Structure: the site that works before it's styled

*Part of Layer 3 — The Web's Materials · Chapter 10: Build — Capstone · working time varies · this is a build, not a read.*

The temptation right now is to open an empty `index.html` and start typing tags. Resist it. The first milestone has a stricter discipline: **content first, then structure, and no stylesheet at all** — you will not create a single `.css` file until milestone 2. By the end of this pass you'll have every page of your site written, semantic, validated, and *working* — navigable, readable, submittable — while still looking like 1994. That's not a limitation. That's the proof.

---

## Questions you'll be able to answer

Capstone framing — these are things you'll **prove**, not recite:

1. Can you produce real content — your content — before touching markup, and does it show in the result?
2. Can you design a small site's information architecture: what pages exist, what lives on each, how they link?
3. Can you build a complete multi-page site in semantic HTML that a validator, a keyboard, and a heading-outline check all pass — with zero CSS?
4. Can you demonstrate that an unstyled site already *works*, and explain why that's what semantic HTML buys?

---

## Content before tags

> **What goes *inside* all those elements you're about to write?**

Here's the habit that separates professionals from tutorial-followers: **write the actual content first, in a plain text file, before any HTML exists.** Open your editor on `content.txt` and write, in real sentences: your hero line, your about paragraph, the name and two-sentence description of each of your four projects, your skills list, your FAQ questions and answers, the labels of your contact form.

Why this order? Because content written *after* structure is content shaped by boxes — you end up padding out whatever the layout seems to want, and that's exactly how lorem ipsum thinking sneaks in even when the words are technically yours: filler sentences, projects described in vague nothing-speak, an about section that says nothing. Content written *first* forces the real questions — *what do I actually want to say about backup.sh?* — while there's nothing to hide behind. Then the markup's job becomes honest: describe the structure of something that already exists. This is the pro habit on every real project too: when a client hands the studio designs full of placeholder text, the first fight worth picking is "what will it *really* say?", because design shaped around fake content breaks on contact with real content.

Write it all. Bad first drafts are fine — you'll sharpen them across the milestones. Blank spots are not: if you can't describe a project in two sentences now, an `<article>` tag won't fix that later.

---

## Information architecture — deciding the shape

> **Three-plus pages. Which ones, what's on each, and how do they connect?**

Before building, sketch the map — paper is fine:

- **`index.html`** — home/about: the hero (who you are, what you do), a short about section, maybe a teaser of your best project. This is the page a stranger lands on; it earns their next click.
- **`projects.html`** — the card grid (four-plus projects from your `content.txt`), and the skills/tools table lives naturally here (or on the home page — your call, but decide *now*, on the map, not mid-typing).
- **`contact.html`** — the form, plus the FAQ (`details`/`summary`) if it doesn't fit better elsewhere.
- **`thanks.html`** — the form's `action` target. Tiny page, real page: it needs the same landmarks and nav as the others, because someone *lands* on it.

Every page carries the same `nav` linking to all main pages, with the current page marked. That's the whole architecture: shallow, predictable, no page more than one click from any other. Write down which required element from [the brief](./01_the_brief.md) lands on which page, and check nothing's homeless.

## The directory — Layer 1 habits, applied

From the terminal, the way you've built every workspace since Layer 1:

```
mkdir -p ~/web/site/css ~/web/site/images
cd ~/web/site
```

```
~/web/site/
├── index.html
├── projects.html
├── contact.html
├── thanks.html
├── content.txt        # your milestone-0 artifact — keep it
├── css/               # empty until milestone 2 — that's deliberate
└── images/
```

A clean directory, separate from your chapter exercises: this one is the *product*. And this is the moment to start the git thread properly — `git init`, and a commit at least at every milestone gate. Your mentor will ask to see the history.

---

## The build: every page, semantic, no styles

Now write the HTML — all pages, complete. You have every skill this requires; this is assembly, not new material. The checklist per page:

- The full skeleton from [chapter 2](../../02_html_fundamentals/sections/02_document_skeleton.md): doctype, `lang`, `charset`, viewport meta, a real `<title>` (unique per page — "Projects · myUser" not "Untitled").
- Landmarks: one `header` with the `nav`, one `main`, one `footer`. Inside `main`, `section`s with headings; each project card is an `article`.
- A heading outline that reads like a table of contents: one `h1` per page, `h2`s for sections, no levels skipped, **never chosen for size** — there is no size, there is no CSS. Feel how clean that constraint is?
- The nav on every page, with `aria-current="page"` on the link to the page you're on.
- The form built to [chapter 4](../../04_forms/index.md)'s standard: `method="get" action="thanks.html"`, every input named and labeled, validation attributes in place.
- The table with `caption`, `thead`, `scope`. The `figure` with its `figcaption`. Real `alt` text written now, not "later".
- Images copied into `images/` and referenced by relative path — your Layer 1 paths at work.

Serve it the way you've served everything in this unit:

```
cd ~/web/site
python3 -m http.server 8000
```

Open `http://localhost:8000`, and **click every link on every page** — nav links, in-content links, the form's submit. Every click should land somewhere real. A 404 in the terminal log is the server telling you exactly which path you got wrong — read it.

## The mindset moment — the unstyled site must WORK

Look at what you have: black text, white background, blue links, default everything. Now look again, properly. You can read every word. You can navigate to every page. You can Tab through the whole thing and see where you are. You can fill the form, submit it, and land on the thanks page with your data in the URL. You can open reader mode and get a clean article. A screen reader can walk the landmarks and announce the outline ([chapter 3](../../03_semantic_html/sections/05_accessibility_fundamentals.md)'s five-minute test drive — run it again here).

**That is a working website.** Not a draft of one — a working one. This is what semantic HTML buys: the entire *function* of the site exists before a single presentational decision has been made. Every machine that reads structure — browsers, screen readers, search engines, reader modes — is already fully served. CSS, next milestone, will change how it *looks*; it will not, and cannot, be what makes it *work*. Sites built the other way around — divs and styles first, meaning bolted on after — never quite recover. Yours will never have that problem, because you're proving the skeleton before hanging anything on it.

---

## The mental model to keep

> **Milestone 1 is the load-bearing structure, and it stands on its own.** Content decided first, so the markup describes something real; semantics doing every functional job — navigation, forms, outline, accessibility — before presentation exists at all. If the site works ugly, CSS can only make it better. If it only works pretty, it never worked.

Gate passed → [Milestone 2](./03_milestone_2_style_and_layout.md): the stylesheet, in professional order — tokens first.

---

## Exercises — show me

This *is* the milestone gate. Demonstrate each item to your mentor — live, with the server running and the validator open. All green means milestone 1 is passed; anything red gets fixed before a line of CSS is written.

1. **(Q1)** Show me `content.txt` — real sentences, every section of the site present, zero filler. Read me your hero line and your `backup.sh` description out loud.
2. **(Q2)** Walk me through the map: each page, what's on it, and where every required element from the brief lives. One minute, no notes.
3. **(Q3)** Run the W3C validator on **every page** — all clean, live, while I watch.
4. **(Q3)** Put your cursor in the URL bar, then navigate the whole site using **only the keyboard**: Tab through the nav, Enter to follow links, fill and submit the form. Narrate where focus is as you go.
5. **(Q3)** Show me the heading outline of each page (DevTools or a headings bookmarklet) and defend it: why is *this* the `h1`? Why is that an `h2` and not an `h3`?
6. **(Q3)** Click every nav link from every page. Show me `aria-current` moving with you in the inspector.
7. **(Q4)** Submit the form with a required field empty — show me the browser refusing. Then submit it filled — show me `thanks.html` and read me your own data out of the URL, name by name.
8. **(Q4)** With the site still unstyled, tell me in three sentences why this already counts as a working website — and what, precisely, is missing. (The answer to the second half is one word.)
