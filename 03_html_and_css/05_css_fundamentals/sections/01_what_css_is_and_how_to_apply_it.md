# What CSS is and how to apply it — the presentation language arrives

*Part of Layer 3 — The Web's Materials · Chapter 5: CSS Fundamentals · reading time ~20–30 min · build every example in real files.*

Open your `~/web/` site right now and look at it honestly. Structurally, it's excellent — you've earned that. Semantic landmarks, a real heading outline, an honest table, labeled forms. A screen reader glides through it. And it looks like it was printed by a fax machine: Times New Roman, black on white, blue underlined links, every element stacked in one narrow column that stretches the full width of your monitor. You've built a beautifully organized library with no paint, no lighting, and no furniture.

Here's the thing you should sit with for a second: **nothing is missing from your HTML.** There is no element you forgot, no attribute that would make it pretty. HTML was never in charge of pretty. What's missing is an entire second language — one whose only job is to describe how structure should *look*. That language is CSS, and this section is about what it is and where it lives.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does CSS actually *do*, and what's the two-step move every piece of CSS makes?
2. What are the three places CSS can be attached to a page, and what is each one for?
3. Why is the inline `style` attribute a last resort, even though it "works"?
4. Why do professionals put CSS in a separate `.css` file — what are the three concrete wins?
5. How do you wire an external stylesheet into a page, and how do you *verify* it's actually loading?
6. What's the edit → save → reload loop, and how do you write a comment in CSS?

---

## The two-step move: select, then declare

> **You want every heading on your site to be dark blue. How do you say that — without touching a single line of HTML?**

Every piece of CSS ever written does the same two things:

1. **Select** — point at some set of elements in the document. *"All `h1` elements."*
2. **Declare** — state how the selected elements should look. *"Color: dark blue."*

That's the entire shape of the language. In code:

```css
h1 {
  color: darkblue;
}
```

Read it out loud: *"Find every `h1`; make its text dark blue."* One rule, and it applies to every `h1` on the page — the one you wrote yesterday and the one you'll write next month. You describe the *look of a category*, not the look of one tag. That's what makes CSS a language rather than a pile of decorations: it's **declarative**, like HTML. You don't give the browser step-by-step instructions; you state facts about appearance and the browser makes them true.

Hold onto the division of labor, because it's the mindset for the next five chapters:

> **HTML says WHAT something is. CSS says HOW IT LOOKS.**

A heading is a heading in HTML whether it ends up blue, huge, sideways, or invisible. When you catch yourself reaching for HTML to change appearance — or reaching for CSS to change meaning — you're holding the wrong tool. (You already met the cautionary tale: table-based layout, in chapter 3. That's what happens when structure gets abused to do presentation's job.)

The next section dissects the rule syntax properly. First: where does this code *live*?

---

## The three attachment points

> **You've written `h1 { color: darkblue; }`. Where do you put it so the browser applies it?**

CSS can attach to a page in three places. All three work. They are not equal.

### 1. Inline — the `style` attribute (last resort)

Any element can carry a `style` attribute with declarations inside:

```html
<h1 style="color: darkblue;">My projects</h1>
```

Try it — it works instantly, and that's exactly its trap. Notice what's *missing*: there's no selector. You didn't say "all `h1`s"; you decorated **one tag, by hand**. Want your other nine headings dark blue? Nine more edits. Want to change the shade next month? Find all ten. Inline styles have three structural problems:

- **They don't scale.** One element per edit, forever.
- **They mix the languages.** Your WHAT-file is now full of HOW — the exact separation you spent chapters building, collapsed.
- **They're tyrants.** Inline styles override almost everything else (you'll see precisely why in the [cascade section](./04_cascade_specificity_inheritance.md)), which makes them the classic source of "why can't I change this from my stylesheet?!"

Legitimate uses exist — quick throwaway tests, and values computed by JavaScript, which you'll meet next layer. As a *hand-written styling strategy*: last resort.

### 2. The `<style>` element in the head (fine for experiments)

Real CSS — selectors and all — can live inside a `<style>` element in the document's `<head>`:

```html
<head>
  <meta charset="utf-8">
  <title>My projects</title>
  <style>
    h1 {
      color: darkblue;
    }
  </style>
</head>
```

Now you have the real language: one rule, every `h1` on *this page*. For a single-file experiment, a quick demo, a scratch page to test an idea — genuinely fine, and you'll use it constantly for exactly that. Its limit is the phrase "this page": your site has several pages, and this `<style>` block helps exactly one of them. Copy it into every page and you're back to editing N files per change.

### 3. External stylesheet via `<link>` — the professional default

Put the CSS in its own file, and *reference* it from each page. Remember `<link>` from chapter 2 — the head element that pulls in external resources like the favicon? Same element, new job:

```
~/web/
├── index.html
├── projects.html
├── contact.html
└── css/
    └── styles.css
```

```css
/* css/styles.css */
h1 {
  color: darkblue;
}
```

```html
<head>
  <meta charset="utf-8">
  <title>My projects</title>
  <link rel="stylesheet" href="css/styles.css">
</head>
```

The `href` is a path — the same relative-path machinery from Layer 1 that already powers your `<a href>` and `<img src>`. `rel="stylesheet"` tells the browser what the linked file *is*; the browser fetches it and applies every rule inside to this page.

> **Why is this the professional default and not just a tidier option?**

Three concrete wins:

- **Separation of concerns.** Structure lives in `.html`, presentation lives in `.css`. You can restyle the whole site without touching markup, and restructure a page without touching styles. Different files, different jobs — the same reason config doesn't live inside programs (Layer 1 again).
- **One stylesheet, many pages.** Every page links the same file, so *one edit restyles the entire site*. Change `darkblue` to `midnightblue` in one place; index, projects, and contact all follow. This is the scaling answer inline styles couldn't give.
- **Caching.** The browser downloads `styles.css` once, keeps a copy, and reuses it for every page that links it. Your visitor pays the download cost on the first page and gets every other page's styling for free. Inline and `<style>` CSS re-travels with every single page.

From here on, this is the rule: **your site's CSS lives in external stylesheets.** `<style>` blocks are for experiments; inline is for emergencies.

---

## Wiring it up, and the loop you'll live in

> **You added the `<link>`, reloaded, and… nothing changed. Is the stylesheet even loading?**

This will happen to you this week, so learn the check now. The usual culprit is the path — `href="css/styles.css"` resolves *relative to the HTML file*, so a typo or a wrong directory means the browser asks for a file that isn't there. And here's the nasty part: **a missing stylesheet is not an error the page shows you.** The page renders fine, just unstyled. Silence, not failure.

So don't guess — inspect (the chapter 1 habit). Two fast checks:

- **Network tab** in DevTools, reload the page: `styles.css` should appear in the list with status `200`. A red `404` means the path is wrong — the browser even shows you the full URL it *tried*, which usually makes the typo obvious.
- **Sanity rule.** While wiring things up, drop in a rule that cannot be missed: `body { background: red; }`. Reload. Red page → the link works, remove the rule. White page → stop writing CSS and fix the path first. Thirty seconds of this saves the classic hour of "why doesn't my CSS work" when the CSS was never arriving at all.

Once it loads, you've entered the loop you'll run thousands of times in this unit:

**Edit the `.css` file → save → F5 in the browser.**

That's the whole development cycle for now. No build step, no compiler, no waiting — the file *is* the product, exactly like your HTML. Editor on one side of the screen, browser on the other, F5 in between. Make the loop tight and comfortable; every later tool (live reload, dev servers) is just this loop with the F5 automated.

One more piece of syntax so your growing stylesheet stays readable — comments:

```css
/* Site-wide text styles */
h1 {
  color: darkblue; /* matches the logo */
}
```

`/* … */` is the only comment form CSS has — no `//`, and note it's different from HTML's `<!-- -->`. Each language, its own comment syntax. Comments are for *why*, not *what*: `/* matches the logo */` earns its place; `/* make h1 blue */` restates the code and helps no one.

---

## The mental model to keep

> **CSS is a second declarative language that points at your structure from the outside and states how it should look.** Every piece of it selects elements and declares appearance. It can live inline (last resort), in a page's head (experiments), or in an external `.css` file linked from every page — the professional default, because it separates concerns, styles the whole site from one place, and downloads once. HTML says *what*; CSS says *how it looks*; the two never trade jobs.

Next: the precise anatomy of a rule, and the selector toolbox that lets you point at *exactly* the elements you mean.

---

## Exercises — show me

These start the stylesheet that the rest of this chapter — and the rest of this unit — will keep growing. Do them in `~/web/`, from the terminal where it makes sense, and show me the results (live, or files plus a screenshot).

1. **(Q1, Q3)** Take one page of your site and give a single heading an inline style: `style="color: darkblue;"`. Reload and confirm it works. Now tell me, in one sentence each: what's missing from an inline style compared to real CSS, and why would styling all your headings this way hurt next month?
2. **(Q2)** Move that same declaration into a `<style>` block in the page's head, as a proper rule targeting the element type — and delete the inline version. Show me that *every* heading of that type on the page changed with one rule.
3. **(Q4, Q5)** Now do it properly: create `~/web/css/styles.css` from the terminal, move the rule into it, delete the `<style>` block, and add the `<link>` to **every page** of your site. Show me one edit in `styles.css` changing all pages at once.
4. **(Q5)** Prove the stylesheet loads: open the Network tab, reload, and show me `styles.css` with status `200`. Then break the `href` on purpose (misspell the filename), reload, and show me what the page looks like and what the Network tab says. Fix it. Tell me why this failure is dangerous compared to a loud error.
5. **(Q6)** Grow the stylesheet: add rules for `body` (pick a background color that isn't white and a text color that isn't pure black) and for links (`a { color: ...; }`). Add a comment above each group saying *why* it's there. Run the edit → save → F5 loop at least five times, tuning colors until the site stops looking like 1996 — then show me before/after screenshots.
