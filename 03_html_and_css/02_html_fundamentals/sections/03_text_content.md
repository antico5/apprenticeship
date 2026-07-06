# Text content — headings, paragraphs, lists, and saying what you mean

*Part of Layer 3 — The Web's Materials · Chapter 2: HTML Fundamentals · reading time ~30–40 min · build every example in real files.*

You have a skeleton and one lonely paragraph. Real pages are mostly **text with structure**: titles and subtitles, paragraphs, lists, quotes, the occasional chunk of code. HTML has a purpose-built element for every one of those — and this section is where a core professional instinct gets planted: you'll pick every element by **what the text *is***, never by **what it *looks like***. The payoff for that discipline arrives in two installments: chapter 3 (semantics) and chapter 5 (CSS). The seed goes in today.

---

## Questions you'll be able to answer

1. What are `h1`–`h6` actually for — and why is choosing a heading "because it's the right size" exactly backwards?
2. Why do 20 spaces and 5 newlines in your file render as a single space — and where does that rule *not* apply?
3. When do you use `ul` vs `ol`, how do you nest lists, and what's `dl` for?
4. `em` vs `i`, `strong` vs `b` — what's the real difference, and which should you reach for?
5. How do you mark up a quotation — block-level and inline?
6. How do you put a snippet of code on a page so it survives intact?
7. When are `br` and `hr` legitimate — and what does their abuse look like?
8. What do `abbr`, `mark`, `sup`/`sub`, `del`/`ins`, `kbd`, `s`, and `small` mean — and where does each show up in real work?

---

## Headings — the outline, not the font sizes

> **Open any technical book: title, chapters, sections, subsections. That hierarchy is what makes it navigable. Where's the hierarchy of a web page?**

In its headings. `h1` through `h6` are six levels of **outline** — h1 the page's one top-level subject, h2 its major sections, h3 subsections of those, and so on. Strip away everything but the headings and you should be left with a sensible table of contents; that is the test of good heading structure. Machines run exactly that test: screen reader users jump heading-to-heading to skim your page the way you skim a book (one of the most-used navigation features they have), and search engines read the outline to understand what the page is about.

Three rules of the outline:

- **One `h1` per page** — the page has one subject; say it once.
- **Don't skip levels going down** — an `h4` directly under an `h2` is a hole in the outline. (Coming back up is fine: after an `h3`, a new `h2` just opens the next major section.)
- **Never pick a heading by its size.** This is the big one, so it gets its own paragraph.

Yes, browsers render `h1` huge and `h6` tiny. That's a default *style*, not the meaning. The moment you write `h4` because "h2 looked too big," you've encoded a *presentation* decision into the *structure* — and lied to every machine reading your outline. The size problem has its own entire language: in chapter 5 you'll make any heading any size in one line of CSS. Structure says *what things are*; presentation says *how they look*; keeping them in separate layers is called **separation of concerns**, and it's one of the deepest ideas in this whole tower — you've just met it for the first time.

```html
<h1>Setting up a dev machine</h1>
  <h2>The operating system</h2>
  <h2>The terminal</h2>
    <h3>Choosing a shell</h3>
```

(Indentation added to show the outline — headings are all siblings in the file; their *levels* create the hierarchy.)

---

## Paragraphs, and the whitespace surprise

Body text lives in `<p>` elements — one per paragraph of prose. Simple. But make this experiment before reading on: put twenty spaces and a few blank lines *inside* a paragraph, reload.

> **You typed 20 spaces and 5 newlines. The browser rendered one space. Why?**

Because in HTML, **whitespace collapses**: any run of spaces, tabs, and newlines in the source becomes a single space when rendered. At first this feels like the browser eating your formatting. It's actually the rule that makes readable source *possible*: it's exactly why you can indent your file, wrap long lines, and space things out for human readers (section 2's conventions) without any of it leaking into the page. Source formatting is for developers; rendered spacing is decided by structure — and, from chapter 5 on, by CSS.

The flip side: you *can't* lay out a page by mashing the spacebar or piling up blank lines. The parser will collapse your ASCII-art into soup. When you genuinely need controlled spacing, that's CSS's job (chapters 5–7). When you need *literally preserved* text, HTML has one designated exception — `pre`, coming below.

---

## Lists — when the content *is* a list

> **"Steps to deploy", "tools we use", "things to buy" — half of real content is lists. Marking them as paragraphs loses the structure. What says "this is a list" to the browser?**

Two elements, chosen by one question — *does the order matter?*

```html
<ul>                        <ol>
  <li>keyboard</li>           <li>update the system</li>
  <li>monitor</li>            <li>install the editor</li>
  <li>coffee</li>             <li>clone the repo</li>
</ul>                       </ol>
```

- **`ul`** — *unordered* list: bullets. Shuffling the items loses nothing.
- **`ol`** — *ordered* list: numbers, generated by the browser. Shuffling breaks the meaning — steps, rankings, top-tens. Never type the numbers yourself; renumbering after inserting step 2 is exactly the kind of chore machines exist for.
- Either way, every item is an **`li`**, and `li` elements are the *only* legal children of `ul`/`ol`.

Lists nest — a sub-list goes *inside* the `li` it belongs to (it's a child of the item, not a sibling of it):

```html
<ul>
  <li>Layer 1 — Machine & OS
    <ul>
      <li>the filesystem</li>
      <li>PATH</li>
    </ul>
  </li>
  <li>Layer 3 — HTML & CSS</li>
</ul>
```

And there's a third, rarer list for term–definition pairs — a glossary shape. **`dl`** (description list) holds `dt` (term) / `dd` (description) pairs:

```html
<dl>
  <dt>cwd</dt>
  <dd>The directory your shell is currently standing in.</dd>
  <dt>PATH</dt>
  <dd>The list of directories the shell searches for commands.</dd>
</dl>
```

You'll reach for `dl` a few times a year, not daily — but when the content is term-and-meaning, it's the honest element.

---

## Emphasis — `em` vs `i`, `strong` vs `b`

> **Two elements render italic. Two render bold. Why would a language have duplicates?**

It doesn't — it has two elements that *mean* something and two that merely *look* like something, and the pair renders the same only by default:

- **`em`** means *emphasis* — stress that changes how the sentence reads: "I said the *staging* server." A screen reader can inflect it.
- **`strong`** means *importance* — "**Never** commit secrets."
- **`i`** and **`b`** carry no meaning: "italic" and "bold," relics from when HTML described appearance. (Modern specs retrofitted narrow uses for them — ship names, keywords — but you won't miss anything by not memorizing that.)

Why care, when they look identical? Same logic as headings. Meaning survives restyling — when chapter 5 changes what emphasis *looks like*, `em` still means emphasis. Meaning is machine-readable — screen readers and search engines can use `em`/`strong`; `i`/`b` tell them nothing. And meaning is honest — if you want bold *purely as decoration*, that's a style, and styles belong in CSS, not in the markup. **Default: reach for `em` and `strong`.** This is the second seed of the semantics discipline that chapter 3 grows in full.

---

## The small print of meaning

`em` and `strong` are the big two, but the say-what-it-*is* family has a handful of smaller members. None is a daily driver; each is the honest element the moment your content *is* that thing. One or two sentences each is all they need:

- **`abbr`** — an abbreviation, with its expansion in a `title` attribute: `<abbr title="Command Line Interface">CLI</abbr>`. Mouse users get the expansion on hover; screen readers can announce it. Spell a term out once per page this way and every later mention is covered.
- **`mark`** — highlighted *relevance*: "of everything on this page, this part is why you're looking at it." The canonical use is search results highlighting the words you searched for.
- **`sup` / `sub`** — superscript and subscript that mean it: footnote markers, x<sup>2</sup>, H<sub>2</sub>O. Math, chemistry, footnotes — rare, but nothing else does the job.
- **`del` / `ins`** — content edited *out* and edited *in*, with the edit kept visible: changelogs, corrections, "was → now". File this one especially: you'll meet the exact same idea again in code diffs — removed lines and added lines, side by side — which is how the studio reads every change to every codebase.
- **`kbd`** — keyboard input: press <kbd>Ctrl</kbd>+<kbd>C</kbd>. You'll reach for it every time you write documentation or a README — which, at this studio, is often.
- **`s`** — struck-through, but *not* an edit: content that's simply no longer accurate or relevant (yesterday's price). `del` says "this was edited out of the document"; `s` says "this stopped being true." One line of nuance, occasionally the difference between honest and sloppy.
- **`small`** — the fine-print element: disclaimers, legal lines, copyright footers. That's the whole story.

Together, in the wild:

```html
<p>The <abbr title="World Wide Web Consortium">W3C</abbr> validator
   (section 7) is the referee for this whole chapter.</p>
<p>Workshop price: <s>$50</s> <mark>free for apprentices</mark>.</p>
<p>Since v2: <del>deploy by hand</del> <ins>deploy on every push</ins>.</p>
<p>Copy from the terminal with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> —
   plain <kbd>Ctrl</kbd>+<kbd>C</kbd> kills the process<sup>1</sup>.</p>
<p><small>1. As Layer 1 taught you, the hard way.</small></p>
```

Don't hunt for excuses to use these. Just keep the section's one rule running: when the content *is* an abbreviation, an edit, a key to press — there's an element that says so.

---

## Quoting — `blockquote`, `q`, `cite`

Quoting other people's words is common enough to have dedicated structure:

```html
<blockquote cite="https://wiki.c2.com/?TalkIsCheap">
  <p>Talk is cheap. Show me the code.</p>
</blockquote>
<p>As Torvalds put it in <cite>the linux-kernel mailing list</cite>,
   the point is <q>show me the code</q> — working artifacts over promises.</p>
```

- **`blockquote`** — a quotation standing as its own block. The `cite` *attribute* holds the source URL (for machines; browsers don't display it).
- **`q`** — a short inline quote; the browser adds the quotation marks itself (and gets them right per the page's `lang` — curly for English, «angled» for some languages).
- **`cite`** — the *element*, naming a work: a book, an article, a mailing list. Renders italic by default — one more reason `i`-for-looks is redundant.

---

## Code on a page — `pre` and `code`

> **You're writing exactly this kind of material — pages that teach commands and code. Paste a shell session into a `p` and whitespace collapsing shreds it. How do you put code on a page intact?**

Two elements, usually together:

- **`code`** — inline: *this text is code*. Renders in monospace: `Run <code>ls -a</code> to reveal dotfiles.`
- **`pre`** — *preformatted*: the designated exception to whitespace collapsing. Inside `pre`, every space and newline renders exactly as typed.

For a block of code, the idiom is `pre` wrapping `code` — preserved *and* marked as code:

```html
<pre><code>cd ~/web
python3 -m http.server
# then open http://localhost:8000/</code></pre>
```

Note the opening `<pre><code>` hugs the first line of content — inside `pre`, even your own tidy indentation would render, so the formatting-freedom of the rest of HTML is suspended here. One catch we're deliberately postponing: try to display an HTML *tag* inside your page — `<p>`, say — and the parser eats it as markup. Displaying the language inside the language needs an escape hatch; that's section 7.

---

## `br` and `hr` — legitimate, and abused

Two void elements from section 1, each with a narrow honest use and a famous abuse:

- **`br`** forces a line break *within* text. Legitimate when line breaks are part of the content itself: poems, postal addresses. Abuse: `<br><br>` to fake space between paragraphs. If they're separate paragraphs, they're separate `<p>` elements; if you want more *space*, that's presentation — CSS, chapter 6, one line (`margin`). A page full of `<br><br>` is a page whose author hadn't met the box model yet.
- **`hr`** is a *thematic break* — the printed-book scene-change divider. Legitimate between genuinely distinct parts of the content. Abuse: sprinkled everywhere as a decorative line. Decoration is `border`, in CSS, where it can be styled and changed site-wide.

The pattern in both abuses is the same one from headings-by-size: reaching for markup to solve a *looks* problem. Every time you feel that itch, the answer is almost always "that's CSS's job, and it's coming."

---

## The mental model to keep

> **Choose every element by what the content *is* — an outline level, a paragraph, an ordered list, an emphasis, a quotation, code — and let *looks* remain someone else's job (CSS's, starting chapter 5).** The browser collapses your source whitespace so your file can be formatted for humans; `pre` is the one place formatting *is* the content. When you catch yourself picking markup for its appearance — heading by size, `b` for decoration, `br` for spacing — that's the signal you're in the wrong language.

---

## Exercises — show me

These build the second real page of your site. Serve from `~/web/`, show me files and browser.

1. **(Q1)** Create `~/web/about.html` — full skeleton from memory, title `About myUser`. Give it a real outline: one `h1` (`About me`), at least two `h2` sections (e.g. `Background`, `What I'm learning`), and at least one `h3` under one of them. Then show me the outline test: read me just the headings, top to bottom — does it work as a table of contents?
2. **(Q1)** Tell me in two sentences: why not pick `h4` when `h2` "looks too big" — and which upcoming layer solves the size complaint properly.
3. **(Q2)** In a scratch paragraph in `about.html`, type a sentence containing 20 spaces and a couple of newlines mid-sentence. Reload and show me what renders — then state the rule, and name the element where the rule is suspended. Remove the scratch paragraph.
4. **(Q3)** Add to `about.html`: an *ordered* list of the steps to serve a site locally (from chapter 1), and an *unordered* list of tools you use — with one item containing a nested sub-list. Tell me why one list is `ol` and the other `ul`.
5. **(Q3)** Add a `dl` with three terms from Layer 1 (`cwd`, `PATH`, `sudo` — or your own picks) and one-line descriptions in your own words.
6. **(Q4)** Write two sentences in `about.html` that genuinely need `em` and `strong` respectively. Then tell me: they render like `i` and `b` — so what, concretely, is the difference, and who notices?
7. **(Q5)** Add a `blockquote` of a quote you like (with a `cite` attribute pointing at its source), and one inline `q` in running text. Show me the quotation marks you did *not* type.
8. **(Q6, Q2)** Add a "commands I use daily" section: a `pre><code` block with three shell commands on three lines, plus one inline `code` reference in a sentence. Show me that the line breaks survived — and explain why the same three lines in a `p` would collapse.
9. **(Q7)** Show me one *legitimate* `br` use (a three-line address or short poem) and one *legitimate* `hr` (a thematic break before a final unrelated note). Then tell me what the abuse of each looks like, and what you'd say in review to someone spacing paragraphs with `<br><br>`.
10. **(Q8)** Add a short `Changelog` section to `about.html`: two entries where something about your setup changed (`del`/`ins`), one struck-through no-longer-true fact (`s` — and tell me why `s` and not `del`), one keyboard shortcut you actually use written with `kbd`, and one `abbr` whose expansion appears on hover. Show me the hover working, then read me a `del`/`ins` entry aloud as "what went out, what came in" — you're rehearsing how you'll read code diffs.
