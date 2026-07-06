# The three languages of the web — and why there are exactly three

*Part of Layer 3 — The Web's Materials · Chapter 1: The Web & the Browser · reading time ~20–30 min · keep a terminal and browser open.*

You now know what a browser receives: text, over HTTP. The obvious next question is what that text is *written in* — and the answer has a shape worth pausing on. Out of the thousands of programming languages humanity has produced, the browser natively understands exactly **three**, and they are not interchangeable: each answers a different question about a page. Get this three-way split into your bones now, and the rest of this unit — and the entire frontend stack above it — organizes itself.

---

## Questions you'll be able to answer

1. What are the three languages a browser understands, and which question does each one answer?
2. Why *three* separate languages instead of one that does everything?
3. What does "separation of concerns" mean, and what does it buy you in practice?
4. Where does each language live — how does a page pull its three layers together?
5. Which of the three will this unit teach, and where does the third one begin?

---

## One page, three questions

> **A page has words on it, the words look a certain way, and things happen when you click. Are those the same kind of problem?**

They're not — and the web's architecture takes that seriously. Every page is the answer to three different questions, and each question gets its own language:

| Language | The question it answers | The concern |
|---|---|---|
| **HTML** | *What is this?* | **Structure & meaning** — "this is a heading, this is a paragraph, this is a link to there, this is an image." |
| **CSS** | *How should it look?* | **Presentation** — colors, sizes, spacing, position, typeface. |
| **JavaScript** | *What should it do?* | **Behavior** — react to clicks, change the page, fetch data. |

Two things to notice before we go on.

First: **HTML and CSS are not programming languages**, and that's not an insult — it's a design choice. They're *declarative*: you state what is (HTML) and how it should appear (CSS), and the browser figures out how. There are no loops, no conditions, no variables-and-logic in the Layer-4 sense. That's precisely why they come *before* the language layer in your tower: you can master the web's materials without writing a program.

Second: **JavaScript is named here and taught later.** It's the third language, it answers "what should it do," and it is the entire next layer of your tower. In this unit, every time a page would need behavior, the material will say "this is where JS takes over" and move on. You'll be surprised how far the first two languages go before that line is crossed.

---

## Why not one language?

> **Wouldn't one language for everything be simpler?**

It genuinely sounds like it should be. It isn't — and the reason is a principle you'll meet at every layer of this tower, so let's give it its name here: **separation of concerns**. When a system has distinguishable jobs, giving each job its own home means you can change one without touching — or breaking — the others.

For a page, the payoff is concrete:

- **Restyle without rewriting.** The content of a site and its look change on different schedules, often at the hands of different people. With structure and presentation separated, a redesign touches CSS files and leaves every HTML page alone. One stylesheet, shared by fifty pages, restyles all fifty in one edit.
- **Meaning survives when style is stripped.** Not everything that reads a page has eyes. A screen reader, a search engine crawler, the reader-mode in your browser — they consume the HTML and ignore the CSS entirely. If the *meaning* is in the HTML ("this is the main heading"), all of them work. If the meaning only exists visually ("this text is big, so it must be important"), all of them fail.
- **Graceful degradation.** The three layers load independently — remember, each file is its own HTTP request. If the CSS fails to load, an HTML page is ugly but perfectly readable and usable. The layers stack; they don't hold each other hostage.

Here's the preview of what that looks like in practice — you'll spend all of Chapter 3 on this contrast. Both of these produce a big bold line of text:

```html
<h1>Quarterly report</h1>                          <!-- this IS a heading -->

<div class="big-bold-text">Quarterly report</div>  <!-- this LOOKS like one -->
```

The first says what it *is*; browsers, screen readers, and search engines all understand it, before any CSS exists. The second is a meaningless box dressed up by CSS — strip the style and it's just a line of text with no rank. Markup built entirely out of the second kind has a name in the trade — *div soup* — and learning to write the first kind is half of what "knowing HTML" means. Structure carries meaning; style is only ever *appearance*. Keep the concerns where they belong.

---

## See the layers separate — a two-minute demo

> **Layers are an abstract claim. Can you watch one being added?**

You can, right now, and it's worth the two minutes. In your `~/web` directory, make `layers.html` with this in it (don't worry about understanding every tag — that's Chapter 2; today you're only watching the layers):

```html
<h1>My page</h1>
<p>Same structure, with and without presentation.</p>
```

Serve the directory (`python3 -m http.server 8000`, as you learned) and open `http://localhost:8000/layers.html`. What you see is **pure structure**: black serif text on white, headings bigger than paragraphs. Nobody styled this — those are the browser's built-in *default styles*, its plain way of rendering bare structure.

Now add one line of the second language at the top of the file:

```html
<style>h1 { color: crimson; font-family: sans-serif; }</style>
<h1>My page</h1>
<p>Same structure, with and without presentation.</p>
```

Reload. The heading changed color and typeface; the words didn't change at all. Delete the line, reload: back to defaults. That toggle is the whole thesis of this lesson made visible: **the content lived in one layer, the look in another, and you changed one without touching the other.** The third layer would make the page *react* — say, change that color when clicked — and that is exactly where JavaScript would take over; nothing in this unit will need it.

---

## Where each language lives

> **Three languages, one page. How do they physically come together?**

Each language can live *inline* in the HTML file — like the `<style>` line you just wrote — but the grown-up arrangement, the one that actually delivers separation of concerns, is **separate files, referenced from the HTML**:

```
~/web/
├── index.html      ← structure; the file the browser requests first
├── style.css       ← presentation; the HTML points to it
└── app.js          ← behavior; the HTML points to it (next layer's business)
```

HTML is the entry point and the *hub*: inside it, a `<link>` tag names the CSS file to fetch, and a `<script>` tag names the JS file. The browser reads the HTML, discovers those references, and issues more HTTP requests to fetch them — which is why loading "a page" is never one request. (How those tags are written, and where in the document they go, is Chapter 2's business; the next lesson shows what the browser does upon finding them.)

Notice what the references are: **paths.** Relative paths, usually — `style.css`, `./img/logo.png` — resolved exactly by the rules you learned in Layer 1, just relative to the page's URL instead of a shell's working directory. Your filesystem fluency is about to become web fluency.

---

## The mental model to keep

> **A page is three layers in three languages: HTML says what things *are*, CSS says how they *look*, JavaScript says what they *do*.** The layers live in separate files, joined by references in the HTML, fetched by separate requests, and each can change — or fail — without taking the others down. This unit teaches the first two to mastery; the third begins the next layer of the tower.

When you meet React in Layer 5, notice what it does *not* replace: it generates HTML, applies CSS, and orchestrates behavior — the three concerns never go away, no matter how tall the tooling stacks up.

---

## Check yourself

Answer these in your own words — write them down and bring them to the next session. (Question 5 has something to show.)

1. **(Q1)** The three languages, and the one-line question each answers. No peeking.
2. **(Q2, Q3)** Your teammate asks: "why don't browsers just use one language for everything?" Give the two-minute answer, including at least two concrete things separation of concerns buys you.
3. **(Q3)** What's wrong with `<div class="big-bold-text">` as a heading if it *looks* identical to `<h1>`? Name someone (or something) that reads the page and gets a worse experience.
4. **(Q4)** A browser loads one HTML file, and yet the network shows three requests. Explain where the other two came from and what Layer 1 concept the references are built on.
5. **(Q1, Q4)** Show me your `layers.html` toggle: the page with the `<style>` line and without it, and narrate which layer you're adding and removing.
6. **(Q5)** Where does this unit stop and the next layer begin? Give an example of something a page might do that's out of scope for HTML and CSS.
