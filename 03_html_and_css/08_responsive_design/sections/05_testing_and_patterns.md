# Testing & responsive patterns — the cookbook and the discipline

*Part of Layer 3 — The Web's Materials · Chapter 8: Responsive Design · reading time ~35–50 min · build every example in real files.*

You now own every responsive tool this unit teaches: the truthful viewport, the fluid foundations, media queries for structure, the specialized image and type techniques. This closing section does what the last section of a chapter should: it **consolidates**. First, a cookbook — the six responsive situations that appear on practically every real project, each stated as *problem → solution → which chapter's tools it runs on*, so you can see that nothing here is new machinery, only owned machinery, composed. Then the other half of professionalism: the **testing discipline** that separates "responsive on my machine" from "responsive," ending in the checklist that defines *done* for any page you ship from now on — including this chapter's build, which is your whole `~/web/` site passing it.

A cookbook is for cooking. Read each pattern, then build it — most drop straight into your site.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you make a side-by-side arrangement stack on mobile — in flexbox and in grid?
2. What's the zero-media-query recipe for a responsive card gallery?
3. How does `grid-template-areas` make a collapsing sidebar layout almost self-documenting?
4. What can a responsive nav honestly do *without* JavaScript — and where exactly is the JS boundary?
5. What's the honest baseline for wide tables on small screens?
6. How do you show or hide something per breakpoint, and what are the two caveats?
7. What's the testing discipline — the habit, the emulator's limits, the three-width pass — and what does "responsive-done" mean?

---

## Pattern 1 — Stack on mobile

**Problem:** two or more things sit side by side on wide screens — image beside text, a pair of feature panels — and side-by-side is exactly wrong at 375px. The mobile answer is almost always the same: stack them.

**Solution, flexbox flavor** — base is a column, the query rotates the axis:

```css
.feature { display: flex; flex-direction: column; gap: 1.5rem; }

@media (min-width: 768px) {
  .feature { flex-direction: row; align-items: center; }
}
```

**Solution, grid flavor** — base is one column, the query adds a second:

```css
.feature { display: grid; grid-template-columns: 1fr; gap: 1.5rem; }

@media (min-width: 768px) {
  .feature { grid-template-columns: 1fr 1fr; }
}
```

**Tools:** chapter 7's axes and tracks, chapter 3's mobile-first query. Note the shape you'll now recognize on sight: the base rule is the *simpler* layout, and the query *adds* the arrangement — one property flipped per breakpoint. Flex when it's two content-sized things sharing a row; grid when you want the columns' proportions stated outright (`2fr 1fr` for image-heavy features). This is the single most-used responsive pattern in existence.

## Pattern 2 — The responsive card gallery

**Problem:** N cards — projects, products, posts — that should show as many per row as fits: one on phones, four on monitors, everything in between correct too.

**Solution:** chapter 7's crown jewel, now recognized as this chapter's ideal — *zero* media queries:

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1.5rem;
}
```

**Tools:** `auto-fit`/`minmax` from chapter 7, nothing else. You state the constraint — cards at least `16rem`, as many as fit, sharing the leftovers — and the browser derives the right count at *every* width, including all the in-betweens a breakpoint version would serve wrongly. When someone asks why you learned grid before responsive design, this is the answer: the best responsive layout was a grid one-liner all along. Reach for this before you reach for queries, every time the content is "repeating cards of similar importance."

## Pattern 3 — Sidebar collapse via `grid-template-areas`

**Problem:** the classic page — header, content, sidebar, footer. Desktop: sidebar beside content. Phone: everything stacked, sidebar *below* the main content (it's secondary; mobile-first honesty says the good stuff goes first).

**Solution:** name the regions once, then just *redraw the map* per breakpoint:

```css
.page { display: grid; gap: 1.5rem;
  grid-template-areas:
    "header"
    "main"
    "sidebar"
    "footer";
}

@media (min-width: 1024px) {
  .page {
    grid-template-columns: 1fr 18rem;
    grid-template-areas:
      "header  header"
      "main    sidebar"
      "footer  footer";
  }
}

.page > header  { grid-area: header; }
.page > main    { grid-area: main; }
.page > aside   { grid-area: sidebar; }
.page > footer  { grid-area: footer; }
```

**Tools:** chapter 7's `grid-template-areas`, chapter 3's semantic landmarks doing double duty as grid children. This is areas' superpower on full display: each breakpoint's layout is an ASCII *picture* of itself — you can read the phone map and the desktop map straight off the stylesheet, and rearranging a whole page is editing a drawing, not shuffling coordinates. The HTML never changes, and its order stays the honest content order.

## Pattern 4 — The responsive nav (honestly)

**Problem:** five nav links fit beautifully in a desktop row. At 375px they're cramped or wrapping ugly. The famous answer is the hamburger menu — and here this unit owes you complete honesty.

**Solution(s), in order of honesty.** Without JavaScript you have three real moves:

- **Wrap** — `flex-wrap: wrap` with sane `gap` on the nav list; links flow onto a second line, compact and centered. Unglamorous, bulletproof, genuinely fine for ≤5 short links — many excellent sites do exactly this and nothing more.
- **Priority + scroll** — keep the 2–3 links that matter most (section 1's content honesty applied to navigation), or let the row scroll horizontally: `overflow-x: auto` on the nav, a common and legitimate mobile idiom (think tab bars in real apps).
- **The checkbox hack** — you may meet CSS-only hamburgers online: a hidden `<input type="checkbox">`, a `<label>` styled as the ☰ icon, and the `:checked` state toggling the menu. It *exists* and it *works*, but know it for what it is: a form control impersonating a button — semantics bent, keyboard and screen-reader behavior wrong by default (chapter 3 taught you to care), and fragile to extend. Recognize it when you see it; don't ship it as your standard.

**The honest line:** the *real* hamburger — a button that opens, closes, animates, traps focus properly — is **interactive behavior**, and interactive behavior is the JavaScript layer's jurisdiction. This is one of this unit's few genuine JS boundaries, and it's worth feeling precisely: CSS took you all the way to "adaptive nav," and the last step is *exactly* the kind of thing the next layer exists for. Pain before abstraction, working as designed — wrap or trim for now; the button waits for Layer 4.

**Tools:** chapter 7 flexbox, chapter 6 overflow, chapter 3's semantics telling you *why* the hack is a hack.

## Pattern 5 — Responsive tables

**Problem:** chapter 3's tables are rows-and-columns by nature, and a 7-column table is simply *wider* than a phone. Columns can't wrap; squeezing makes every cell an unreadable one-word-per-line tower.

**Solution:** the honest baseline — let the table be its natural width, and scroll it *inside its own box*:

```html
<div class="table-scroll">
  <table>…</table>
</div>
```

```css
.table-scroll { overflow-x: auto; }
```

**Tools:** chapter 6's overflow, chapter 3's table markup untouched. The table stays a real, semantic, readable table; the *wrapper* takes the horizontal scroll, so the page itself never gets one (remember the cardinal symptom from section 2 — this pattern is how tables avoid causing it). Fancier transformations exist (cards-per-row on mobile, hiding lesser columns), but they cost complexity and often clarity; the scroll wrapper is correct, cheap, and respectful of the data. Ship it as your default; upgrade only when a design genuinely demands it.

## Pattern 6 — Show/hide by breakpoint

**Problem:** something earns its place on one screen size and not another — a decorative illustration crowding the phone, a "call us" bar that's mobile-only.

**Solution:** `display: none` inside a query — with the mobile-first shape (hidden in base, revealed by query) or the `max-width` one-off from section 3 (`@media (max-width: 767px) { .decoration { display: none; } }`), whichever reads more honestly.

**Tools:** chapter 6's `display: none` (fully removed — no box, invisible to screen readers too, per chapter 6's two-ways-to-hide distinction), section 3's queries. Two caveats, and they're the pattern's real content. **A11y:** `display: none` removes the element for *everyone*, screen readers included — right for decoration; wrong if the information exists nowhere else on that screen size. Hiding *content* on mobile usually means you dodged a design decision — mobile users deserve the information, maybe in a different form. **The download surprise:** hiding is a *rendering* act, not a *loading* act — a `display: none`'d `<img>` still downloads its file on most pages, so a phone can pay full price for an image it never shows. (Section 4's tools are the real fix for media: `loading="lazy"` at minimum, or a `<picture>` whose mobile source is a tiny file.) Use this pattern sparingly and knowingly: last resort, not first reflex.

---

## The testing discipline

> **Every pattern above "works." How do you *know* your actual page works — and when are you allowed to say it's done?**

Four habits, in increasing formality.

**The reflex** — you have it from section 2: drag the edge while you build, every few minutes. This catches most breakage at one-line-old, when it's trivially cheap. It remains the foundation; everything below is layered on top, not instead.

**Know your emulator's limits.** Device mode fakes viewport, DPR, and touch — it does *not* run Safari's actual engine, real thumbs, phone-OS font rendering, the dynamic URL bar (section 2's `dvh` caveat, live), or a real cellular network. So the studio rule, stated once and kept forever: **before any link goes to a client, the page gets opened on a real phone.** Your own phone, thirty seconds, actually scroll it, actually tap the links (are they big enough for a thumb?). This ritual has caught something the emulator missed on approximately every project ever shipped by anyone. The easiest setup: both devices on the same Wi-Fi, run a local server in `~/web/` and visit your machine's IP from the phone — every tool here is Layer 1 material (`python3 -m http.server`, `ip addr`), which is a satisfying full-circle moment.

**The three-width sanity pass.** When a page reaches "I think it's done," check it deliberately at three canonical widths — **~360** (small phone), **~768** (tablet / your first breakpoint), **~1280** (desktop) — chosen to hit both of your breakpoint regimes' interiors plus the tightest realistic squeeze. At each: no horizontal page scroll, layout sensible, text readable, images intact. Three minutes, catches the majority of what the reflex missed. The slow full drag remains the gold standard when structure changed; the three-width pass is the efficient routine for everything else.

**The definition of responsive-done.** For any page you ship, from today through your professional life:

- [ ] Viewport meta tag present.
- [ ] No horizontal page scrollbar at *any* width ≥ 320px (tables & code scroll inside their own wrappers).
- [ ] Three-width pass (≈360 / 768 / 1280) — clean at all three.
- [ ] Slow full drag 360 → 1280: fluid between breakpoints, clean structural shifts at them, nothing broken in between.
- [ ] Images: `srcset` on content images, lazy below the fold, no phone downloading desktop-sized files (Network panel says so).
- [ ] Type: body ≥ 16px on mobile, line lengths ≤ ~75ch, page survives `Ctrl` `+` zoom to 200%.
- [ ] Checked on at least one real phone.

Seven lines, and every one traces to a section of this chapter. When a checklist like this holds, "is it responsive?" stops being an opinion and becomes an inspection.

---

## The mental model to keep

> **Responsive work is a small set of composable patterns plus a verification habit — not a bag of one-off tricks.** Stack-on-mobile, the auto-fit gallery, areas-based collapse, the honest nav, the scrolling table, the careful hide: six recipes, all built from chapters 3–8's tools, covering most of what real pages need — and where a pattern genuinely can't finish the job without JavaScript, you now know *exactly* where that line is and why the next layer exists. Around the patterns, the discipline: drag constantly, distrust the emulator's last mile, run the three-width pass, and let the responsive-done checklist — not your desktop monitor — decide when a page ships.

---

## Exercises — show me

This is the chapter's build: **your entire `~/web/` site, fully responsive, mobile-first, verified.** The patterns drop into your real pages — no scratch files this time. Demonstrate live in device mode, ending with the checklist.

1. **(Q1)** Find (or create) a side-by-side arrangement in your site and make it stack on mobile — flex *or* grid flavor. Drag across the breakpoint and tell me which flavor you picked and why.
2. **(Q2)** Your project/card gallery on the `auto-fit`/`minmax` recipe. Show it renegotiating across the full drag, and tell me how many media queries it needed.
3. **(Q3)** Rebuild your main page scaffold with `grid-template-areas`: stacked map in base, sidebar-beside-content map at your desktop breakpoint. Read both ASCII maps to me straight from the stylesheet, then show the collapse live.
4. **(Q4)** Make your nav honest at phone width — wrap, or trim to priorities, your call. Then tell me: where exactly is the JS boundary in responsive navigation, and what would the checkbox hack cost that makes us not ship it?
5. **(Q5)** Put your widest table (chapter 3's work) in a scroll wrapper. Show me the table scrolling *inside its box* at 360px while the page itself has no horizontal scrollbar — and say why the wrapper takes the overflow rather than the table shrinking.
6. **(Q6)** Show one deliberate per-breakpoint hide in your site and justify it out loud against both caveats: why is it fine that screen readers lose it too, and what did you check about it still downloading?
7. **(Q7)** The graduation pass, narrated: three-width sanity pass at ~360/768/1280, then the slow full drag, then — with the site served over local Wi-Fi (Layer 1 tools) — the real-phone check on an actual device. Finish by walking the responsive-done checklist item by item against your site. All seven boxes, or a named fix-list for what's missing.
