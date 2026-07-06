# The rubric & the show-me — your first real review

*Part of Layer 3 — The Web's Materials · Chapter 10: Build — Capstone · working time varies · this is a build, not a read.*

Three milestone gates are behind you. What's left is the review — and it's structured **exactly like a studio code review**, on purpose. This is a dress rehearsal for [Layer 6](../../../index.md): a reviewer with a rubric, your work on the screen, verification instead of vibes, and questions you answer out loud. Two things make a review a review rather than a grading: everything is **checked, not trusted** — every criterion comes with the exact command or step that verifies it — and the author **defends the work**, because at the studio, code you can't explain is code that comes out. You've known that since [the brief](./01_the_brief.md). Today it's applied to you, kindly, for the first of many times.

---

## Questions you'll be able to answer

What this final leaf proves:

1. Can your site pass a full rubric — every chapter of the unit, verified line by line, in front of you?
2. Can you defend your work orally: explain any decision, any rule, any trade-off, without notes?
3. Do you know what "done" means here — and what happens to this site next?

---

## The rubric

Rows are grouped by the chapter that taught them — the unit, folded into one table. For each: the criterion, **how the mentor verifies it** (the command, DevTools step, or question — no vibes), and the pass bar. Run the whole table yourself before the review; walking in with it green is the professional move.

| # | Criterion | How it's verified | Pass bar |
|---|-----------|-------------------|----------|
| **Foundations (ch. 1–2)** | | | |
| 1 | Site serves and hangs together | `cd ~/web/site && python3 -m http.server 8000`; click every link on every page | Zero 404s in the server log; every link lands |
| 2 | Valid HTML, every page | W3C validator on all pages, live | Clean — no errors; warnings explained |
| 3 | Head done properly | View source: doctype, `lang`, `charset`, viewport, unique `<title>` per page | All present, titles distinct and sensible |
| **Semantics & a11y structure (ch. 3)** | | | |
| 4 | Landmarks on every page | DevTools: one `header`/`nav`/`main`/`footer` per page | All four, correctly placed, no landmark soup |
| 5 | Heading outline | Inspect outline per page; "why is this the h1?" | One `h1`, no skipped levels, reads like a ToC |
| 6 | Honest data table | Inspect: `caption`, `thead`, `scope` on headers | All present; "why is this a table?" answered |
| 7 | Images carry meaning | Read each `alt` aloud with images hidden; find the `figure` | Every `alt` does the image's job; `figcaption` earns its place |
| **Forms (ch. 4)** | | | |
| 8 | Every control labeled | Click every label — focus must jump | 100% of labels focus their control |
| 9 | Validation & submission | Submit empty (browser blocks), then filled → `thanks.html` | Blocked cleanly; data readable in the URL and explained |
| **Cascade hygiene (ch. 5)** | | | |
| 10 | One stylesheet, no leaks | View source of all pages; grep HTML for `style=` and `<style>` | One linked `styles.css`; zero inline styles, zero style blocks |
| 11 | No specificity warfare | Grep stylesheet for `!important` and id selectors | None — or each one defended convincingly |
| **Layout (ch. 6–7)** | | | |
| 12 | Scaffold holds everywhere | Open `thanks.html` at desktop width | Footer at the bottom of the short page |
| 13 | Card grid is intrinsic | Resize across full range; read the grid rule | `auto-fit`+`minmax`, reflows with zero media queries |
| 14 | Nav shows location | Visit each page; inspect the nav | `aria-current` moves; current page visibly marked |
| **Responsive (ch. 8)** | | | |
| 15 | The three widths | Device mode: 360 / 768 / 1280, every page | No horizontal scroll, no overflow, readable everywhere |
| 16 | Mobile-first queries | Read every `@media` in the stylesheet | Structural queries are `min-width`, base = narrow layout; any `max-width` is a defensible one-off, not layout-bearing |
| 17 | Responsible images | Network tab at 360 vs 1280; `ls -lh images/` | `srcset` on the heaviest image; lazy below fold; sane file sizes |
| 18 | Fluid hero type | Drag viewport; read the `clamp()` | Smooth scaling; all three values explained |
| **Tokens & polish (ch. 9)** | | | |
| 19 | Token system is real | "Change your primary color." | One-line edit; whole site follows |
| 20 | Dark mode | Toggle `prefers-color-scheme` emulation | Clean flip; token swap only; both modes readable |
| 21 | Contrast is law | DevTools contrast check on every token pair, both modes | ≥ 4.5:1 body text everywhere |
| 22 | Interactive states | Hover + Tab every interactive element | Deliberate hover and visible `:focus-visible` on all |
| 23 | Motion with restraint | Emulate `prefers-reduced-motion` | Transitions stand down; nothing essential lost |
| 24 | Automated audit clean | Mentor re-runs Lighthouse on the served site (Accessibility + Best Practices), every page | Accessibility ≥ 95, zero contrast errors; any finding fixed or defended |
| **Organization & process (ch. 9 + threads)** | | | |
| 25 | Stylesheet reads as layers | Scroll the file top to bottom | Tokens → base → layout → components → polish, boundaries commented |
| 26 | Names navigate | "Find the card title's rule" — count seconds | BEM-light names; found in under ten seconds |
| 27 | History exists | `git log --oneline` in `~/web/site` | Commits at least at every milestone gate, messages that say something |
| 28 | Content is real | Read the hero and one project card aloud | Your words, no filler, projects genuinely described |

## The oral — explain it

The rubric checks the artifact; the oral checks **you**. Your mentor picks a handful of these (and invents variants — this list is representative, not exhaustive). Answers come without notes, in your own words, at whatever depth the follow-ups demand:

1. Walk me through what the browser does from `GET /index.html` to pixels on screen — HTML, CSS, requests, rendering, in order.
2. Point at any rule in your stylesheet that *loses* to another somewhere on the site. Why does it lose? Now make it win — without `!important` — and tell me why your fix is the right kind of fix.
3. Why `rem` here and `px` there? Point at one of each in your own file and defend both.
4. Your card grid is grid; your nav is flexbox. Why not the other way around? When would you flip?
5. What would break if this `div` became a `section` — and what wouldn't? And the reverse: this `section` became a `div`?
6. Your form uses GET. What shows up in the URL, why is that fine here, and when would it be unacceptable?
7. What does `box-sizing: border-box` change, exactly — and what would your layout look like this afternoon if you deleted that rule?
8. Pick any media query in your file and argue for its breakpoint value. Why there? What chose it?
9. Your site has zero JavaScript. Name the three places you felt that most — and for each, say precisely what JS would add.
10. If a screen-reader user visits your projects page, what do they experience, in order? What did you do — specifically — to make that experience good?

There is no trick here. Every question is a mental model from this unit, pointed at *your* file. If the milestones were built honestly — every line understood — the oral is a conversation, and even enjoyable. If lines got pasted, this is where they surface. That's the review working as designed.

## Definition of done

> **This capstone — and Layer 3 — is done when: all 28 rubric rows pass, verified live; the automated audit has been run and comes back clean; the oral holds up without notes; and the mentor would be comfortable showing this site, today, to a stranger with your name on it.** Not "mostly green". Not "green last week". Green, live, defended. Understanding gates progress — this is the gate.

## What happens next

Two futures are already attached to this artifact. First: **this exact site goes live.** In [Layer 5](../../../index.md), when you reach the deployment rung, you won't deploy a toy — you'll take `~/web/site/`, feel the pain of manual hosting for a moment, and then put it on the real internet with a real URL. First manually, then with Vercel arriving as relief, like every tool in this apprenticeship. The site you defended today is the site your name points to. Second, the studio tie-in: its content becomes your **bench profile** — when the studio presents its people to clients, the page describing you is seeded from what you wrote here. The two-sentence `backup.sh` description you sweated over in milestone 1? That was your first piece of professional self-presentation. It counted.

And a closing note: **keep it alive.** This site is now your permanent workbench. When Layer 4 teaches JavaScript, the hamburger nav and client-side form polish land *here*. When you learn a new tool at any rung, it's a new row in the skills table and eventually a new card in the grid. When React arrives, rebuilding a piece of this site is how you'll *feel* what it saves you. A portfolio isn't a thing you make once for job hunting — it's the running log of a working developer. Yours started today.

---

## The mental model to keep

> **A review is verification plus defense: every claim checked by a command, every decision explained by its author.** The rubric is not the mentor being difficult — it's the studio's honesty made into a table, and one day soon you'll hold it from the other side. Work you can demonstrate and defend is the only kind that counts; from this rung upward, "done" always means *shown*.

---

## Check yourself

The rubric above **is** the show-me — run it yourself, top to bottom, before the review; every row should be green with you as the verifier first. Then self-test the oral: answer all ten prompts out loud, alone, without notes — actually out loud; knowing-in-your-head and explaining-in-words are different skills, and the review tests the second one. Any prompt where you hear yourself hand-waving is a section of this unit to revisit *before* the review, not after. When the table is green and the ten answers come out clean, book the review. You're ready — and Layer 3 is one conversation from climbed.
