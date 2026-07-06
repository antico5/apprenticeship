# The brief — your first project, handed to you like a real one

*Part of Layer 3 — The Web's Materials · Chapter 10: Build — Capstone · working time varies · this is a build, not a read.*

Everything until now arrived as lessons: here's the concept, here's the example, here are the exercises. This page arrives as something different — a **brief**. A description of what a client wants built, with requirements, constraints, and room for your judgment. That's deliberate. At the studio, work doesn't come as a tutorial; it comes as a brief (or a ticket, or a half-formed email), and the first professional skill it demands is *reading it properly*: extracting what's required, what's flexible, what's ambiguous enough to ask about. Practicing that skill starts now, on a brief where the client is the easiest one you'll ever have — because the client is you.

---

## Questions you'll be able to answer

This is the capstone, so these aren't things you'll *know* — they're things you'll **prove you can do**, with a real artifact your mentor can open, click through, and inspect:

1. Can you take a written brief and turn it into a working, finished website — without a tutorial holding your hand?
2. Can you restate a brief's requirements in your own words, and spot what's *required* versus what's *your call*?
3. Can you build a complete multi-page site that exercises every chapter of this unit — semantics, forms, layout, responsiveness, tokens, polish, accessibility — in one coherent piece?
4. Can you explain every single line of what you built, under questioning, in review?

---

## The project

**Build your own personal site.** Multi-page, hand-written HTML and CSS, served locally, finished to a standard you'd show a stranger.

Why this project and not a fake pizza shop? Three reasons, and they matter:

- **It's real.** You will actually use this. In a later layer it gets deployed to the live internet under your name, and its content becomes your profile page when the studio presents you to clients. You're not doing homework; you're building an asset.
- **It's yours.** The same reason Layer 1 ended with *your* `~/.bashrc` and not a worksheet: motivation follows ownership. Every color you pick, every sentence you write, is a decision about how you present yourself — and you'll make those decisions with more care than any invented client could extract from you.
- **It exercises everything.** A personal site, done properly, has no gaps: structure, navigation, a form, a table, images, layout, responsive behavior, a design system. The requirements below are engineered so that every chapter of this unit shows up in the final artifact.

---

## Requirements

Read these the way you'll learn to read every brief: slowly, twice, with a pen. Each item below is **required** — the [rubric](./05_rubric_and_show_me.md) checks every one.

### Pages & structure

- **At least three pages** sharing **one external stylesheet**: a home/about page (`index.html`), a projects or work page, and a contact page. More pages are welcome; fewer is a miss.
- **Semantic landmarks on every page**: `header`, `nav`, `main`, `footer` — with a heading outline that reads sensibly when you strip the styles away ([chapter 3](../../03_semantic_html/sections/02_page_landmarks.md)).
- **A real navigation**, present on every page, with the **current page indicated** — visually *and* in the markup (an `aria-current="page"` on the active link is the professional move — see [chapter 3](../../03_semantic_html/sections/02_page_landmarks.md)).
- **A hero section** on the home page: who you are, what you do, in one strong screenful.

### Content elements

- **A project card grid** with **at least four cards**, laid out with `auto-fit` + `minmax()` ([chapter 7](../../07_flexbox_and_grid/sections/06_grid_areas_and_placement.md)) so it reflows on its own. Short on projects? You aren't: your Layer 1 scripts count. `backup.sh` — a CLI tool with argument validation, timestamped output, and logging — is a legitimate project, and describing it as one is good practice for describing all your future work. So are `newnote.sh`, your customized environment, this very site.
- **A contact form** ([chapter 4](../../04_forms/index.md)): every control labeled, `fieldset`/`legend` where grouping makes sense, built-in validation (`required`, sensible `type`s, constraints), submitting via **GET to a `thanks.html` page** — so a submission visibly *does something* and you can read your own data in the URL, no backend needed.
- **At least one data table** ([chapter 3](../../03_semantic_html/sections/04_tables.md)) — a skills/tools matrix is the natural fit: tool, layer, comfort level. Proper `thead`, `th` with `scope`, a `caption`.
- **Images with proper `alt` text** throughout, and **at least one `figure` with a `figcaption`**.
- **An FAQ or similar** built on `details`/`summary` ([chapter 9](../../09_styling_and_polish/sections/05_interactivity_without_js.md)) — "what I'm looking for", "how I work", your call.

### Design system & behavior

- **Design tokens as CSS custom properties** ([chapter 9](../../09_styling_and_polish/sections/02_color_systems.md)): a color system in HSL, a **type scale**, and a **spacing scale** — used everywhere, with raw magic numbers nowhere.
- **Dark mode** via `prefers-color-scheme`, implemented as a token swap, not a rewrite.
- **Fully responsive, mobile-first** ([chapter 8](../../08_responsive_design/index.md)): honest at the three sanity widths — **~360px, ~768px, ~1280px** — on every page.
- **`:focus-visible` styles** on every interactive element, and **`prefers-reduced-motion` respected** for any animation or transition you add.
- **Valid HTML**: every page passes the W3C validator clean ([chapter 2](../../02_html_fundamentals/sections/07_entities_comments_validation.md)'s habit, now enforced).

---

## Constraints

- **No JavaScript.** Not a line. Where you feel the wall — and you will, around the nav — that feeling is the point; [Layer 4](../../../index.md) is the answer.
- **No frameworks, no Tailwind, no CSS copied wholesale** from generators, templates, or AI output. Snippets you found, understood, and rewrote in your own tokens are research; blocks you pasted because they worked are not.
- **Every line understood.** Here's the studio culture you're being inducted into: in review, anyone can point at any line of your work and ask *"why is this here?"* — and "I don't know, but it broke when I removed it" is not an answer that survives. **If you can't explain it in review, it comes out.** This isn't hazing; it's the only known defense against codebases nobody understands. Build accordingly: when you're tempted to keep something that works for reasons you can't articulate, that's your cue to open DevTools and find out — or delete it.

---

## Make it yours

One more thing, and it isn't a requirement — it's an invitation. This site is the seed of your **personal brand**: the first thing a future client, employer, or collaborator will find with your name on it. So don't write it in the voice of a résumé template. What do you actually care about? What's the honest one-liner about who you are? Which of your projects are you genuinely proud of, and why? A personal site with personality — a strong color, a good sentence, a detail that's unmistakably you — beats a polished-but-generic one every time. You've spent nine chapters learning the *materials*; this is your first chance to say something with them.

## The freedom clause

The **content and design are entirely yours** — palette, typography, tone, structure within the requirements, what you include and what you leave out. The brief fixes *coverage*, not *taste*.

And if a personal site genuinely doesn't motivate you, you may propose an alternative to your mentor — a site for a hobby you're serious about, a real local business you know — **provided it covers the same checklist**: three-plus pages, the form, the table, the card grid, the tokens, all of it. The coverage list above is binding; the subject is not. (Know, though, that the personal site is the recommended default for a reason: it's the one you'll keep.)

---

## The mental model to keep

> **A brief is a contract with two halves: the fixed and the free.** Reading one professionally means separating them — knowing exactly what must be true when you're done (the requirements, the constraints) and exactly where your judgment is being paid for (everything else). Deliver the fixed half completely; own the free half boldly. Every project you touch at the studio starts with this same reading.

Next: [Milestone 1](./02_milestone_1_structure.md) — where you write real content before a single tag, and build the whole site's skeleton with no stylesheet at all.

---

## Check yourself

Brief-reading is a skill, and this is its first test. Before you write anything, answer these — out loud or on paper, and bring them to your mentor if any feel shaky:

1. Without looking back at this page: how many pages, minimum? What must every page share? What are the three sanity widths?
2. Restate the full requirements list **in your own words**, grouped however makes sense to you. (This is the professional move on every brief you'll ever receive: restate it, then confirm the restatement. Misread briefs are how projects die.)
3. Which requirements are *fixed*, and where exactly does the freedom clause give you room? Name three decisions the brief leaves entirely to you.
4. What are the three constraints, and in one sentence each — *why* does each one exist?
5. What would you count as your four project cards? (If you're stuck at two, reread the `backup.sh` paragraph.)
6. Is there anything in this brief you find ambiguous? Write the question down. Asking it *before* building is worth ten times asking it after — that's the ask-good-questions thread, applied to the studio's daily reality.
