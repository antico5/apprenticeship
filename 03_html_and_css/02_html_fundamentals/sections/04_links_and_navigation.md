# Links & navigation — the element that makes it a *web*

*Part of Layer 3 — The Web's Materials · Chapter 2: HTML Fundamentals · reading time ~30–40 min · build every example in real files.*

Strip the web of everything but one element and ask which single one you'd keep to still *have* a web — it's `<a>`. Documents existed before 1990. Networks existed. The invention was the **link**: any document, anywhere on Earth, able to point straight into any other, and a reader able to follow that pointer with one click. "Hypertext" is the HT in both HTML and HTTP — the whole stack is named after what this one element does.

This section is where your site stops being isolated pages and becomes a *site*. And it's where Layer 1 pays off hard: an `href` is a **path**, and you already speak paths fluently.

---

## Questions you'll be able to answer

1. What are the three parts of an `<a>` element doing — and why is `<a>` the web's defining feature?
2. What's the difference between an absolute URL, a **root-relative** path, and a **relative** path in `href` — and how do they map onto the absolute/relative paths from Layer 1?
3. How do you link *between* your own pages, including from a page in a subdirectory back up to the home page?
4. How do you link to a specific *place inside* a page — yours or someone else's?
5. What does `target="_blank"` do, what habit goes with it, and when should you actually use it?
6. How do you make a link that opens an email draft or dials a phone?
7. What makes link *text* good — and why is "click here" a small professional embarrassment?
8. How do you make a link *save* a file instead of navigating to it — and rename it on the way to disk?

---

## The anchor

The shape you know, with one crucial attribute:

```html
<p>The best reference is <a href="https://developer.mozilla.org">MDN</a>.</p>
```

- The **content** is what the visitor sees and clicks.
- **`href`** ("hypertext reference") is where clicking goes.
- The element's name, `a`, is for *anchor* — historical, and worth a one-liner: links can be both the pointer *and* the landing point, as you'll see with fragments below.

Everything interesting about links is in what you put in `href`. Which brings us to paths.

---

## Three kinds of `href` — Layer 1, back at work

> **In Layer 1 you learned to name a file with zero ambiguity: absolute paths from `/`, relative paths from where you stand. `href` is the same skill wearing a URL costume. What are the flavors?**

**1. Absolute URLs** — the full address, protocol and all:

```html
<a href="https://developer.mozilla.org/en-US/docs/Web/HTML">the HTML docs</a>
```

Unambiguous from anywhere, like `/home/myUser/notes/todo.txt` was — it even names which *machine* the file lives on. This is how you link to **other sites**. For your own pages it's overkill and brittle (your site's address will change between `localhost:8000` and wherever you deploy — hardcoding it breaks everything).

**2. Relative paths** — resolved from **the directory of the current page**, exactly like relative paths resolved from your cwd:

```html
<a href="about.html">about me</a>          <!-- same directory -->
<a href="notes/setup.html">my setup notes</a>   <!-- into a subdirectory -->
<a href="../index.html">back home</a>       <!-- up one, exactly your Layer-1 .. -->
```

Read that third one out loud the Layer-1 way: "up one directory, then `index.html`." It *is* the same `..`. A page's directory plays the role your shell's cwd played — every relative `href` on a page is resolved from where *that page* lives, not from where the site starts. This is the flavor you'll use for almost every internal link: it keeps the whole site self-contained, so `~/web/` works served on localhost today and deployed anywhere tomorrow, unchanged.

**3. Root-relative paths** — starting with `/`, resolved from the **site root**:

```html
<a href="/about.html">about</a>    <!-- from the root of the SITE, wherever this page is -->
```

The same idea as filesystem-absolute paths, with the site's root standing in for `/`. When you serve `~/web/` with `python3 -m http.server`, the directory you served *is* the root — `/about.html` means `~/web/about.html` no matter how deep the linking page sits. Useful for things referenced from everywhere (you'll use it for the favicon in section 6). One trap worth knowing: if you open a page via `file://` instead of your local server, `/` means your *machine's* filesystem root — and the link breaks. One more reason the chapter-1 habit stands: **always work through the local server.**

The rule compresses beautifully because you already know it: **starts with a protocol → another site; starts with `/` → from the site root; anything else → from right here.**

One attribute rides along with links that point at a *file* rather than a page. Normally clicking a link navigates to whatever the `href` names; add the boolean **`download`** — `<a href="cv.pdf" download>my CV</a>` — and you ask the browser to **save** the file instead of navigating to it. Give the attribute a value to override the saved filename: `<a href="cv.pdf" download="myUser-cv.pdf">` lands on disk as `myUser-cv.pdf` regardless of what it's called on the server.

---

## Fragments — linking to a *place inside* a page

> **A long page has ten sections. You want to send someone to section seven, not to the top. How do you point *inside* a document?**

Two halves. First, the target gets an **`id`** attribute — a name for one specific element, which must be unique in the page:

```html
<h2 id="training">What I'm learning</h2>
```

Then a link points at it with `#`:

```html
<a href="#training">jump to the training section</a>       <!-- same page -->
<a href="about.html#training">what myUser is learning</a>  <!-- other page, straight to the spot -->
```

Clicking scrolls the page to that element; the address bar shows the `#training` **fragment** — this is exactly what's happening in every documentation URL you've ever seen with a `#` in it. Same-page fragments give you tables of contents and "back to top" links with zero machinery; cross-page fragments let you cite a precise spot anywhere on the web. (When the URL and DevTools met in chapter 1, the fragment was the one URL piece that never gets sent to the server — the browser handles it alone.)

---

## `target="_blank"` — new tab, and the habit that rides along

> **Sometimes you want a link to open in a new tab. There's an attribute for it — why do professionals reflexively add a second one next to it?**

```html
<a href="https://news.ycombinator.com" target="_blank" rel="noopener">HN (new tab)</a>
```

`target="_blank"` opens the destination in a new tab. The habit: pair it with `rel="noopener"`. The reason, in one breath: a tab opened this way historically got a JavaScript handle back to *your* page (`window.opener`), which malicious destinations abused to redirect the original tab — plus it cost performance. `rel="noopener"` severs that handle. Modern browsers now sever it by default, but the explicit attribute costs nothing, still communicates intent, and remains the professional reflex you'll see in every codebase — build it now.

When to use `_blank` at all: sparingly. Opening new tabs takes a decision away from the visitor (who could have middle-clicked to choose that themselves), and it breaks the back button — the most-used navigation control in existence. The common defensible case: an external reference from the middle of a flow the user shouldn't lose. Your own internal navigation: never.

---

## `mailto:` and `tel:` — links off the web entirely

The `href` scheme can point outside the web:

```html
<a href="mailto:myUser@example.com">email me</a>
<a href="tel:+5491100000000">call the studio</a>
```

`mailto:` opens the visitor's mail app with a draft addressed to you; `tel:` dials on devices that can. Same anchor element, different protocol in the URL — a nice reminder that `https://` was always just one scheme among several.

One boundary line to file away now, because it saves a whole class of bugs later: **links go, buttons act.** `<a>` navigates somewhere; `<button>` (chapter 4) triggers an action on the page. When you meet forms, resist styling one as the other — assistive tech and keyboards treat them differently.

---

## Link text — the smallest writing skill with the biggest reach

> **Same destination, two links: "Click <a>here</a> for the setup notes" vs "Read the <a>setup notes</a>". Why does everyone competent prefer the second?**

Because link text gets read *out of context*, constantly:

- **Screen reader users** routinely pull up a list of a page's links and navigate from it. A list reading "here, here, here, click here" is unusable; "setup notes, about me, HTML docs" is a map.
- **Scanning readers** — which is all readers — hop between the visually distinct link phrases. The links are the skeleton skimmers actually read.
- **Search engines** treat the words of a link as a description of its destination.

The rule: **link text should say where it goes**, standing alone, without the sentence around it. Write the sentence so the meaningful phrase is the link — never "click here", never a bare "this". It's the third accessibility seed of this chapter (after `lang` and the heading outline), and chapter 3 will harvest all of them.

---

## The mental model to keep

> **A link is a path in a costume, and you already know paths: protocol → another machine; leading `/` → from the site root; anything else → relative to the page you're standing on, `..` and all.** `id` plus `#` extends addressing *inside* documents. And the link's text is part of the interface — it should say where it goes to someone who can't see anything else.

With `<a>` in hand, `~/web/` stops being files that happen to share a directory and becomes a site.

---

## Exercises — show me

These wire your site together. Everything in `~/web/`, served with `python3 -m http.server` — and for exercise 3, that's not optional.

1. **(Q1, Q2)** Add a `Links` section to `index.html` with absolute-URL links to three sites you actually use (MDN should be one — you'll live there this whole unit). Then link `index.html` → `about.html` and back, with relative paths. Click through both directions in the browser.
2. **(Q2, Q3)** Create a subdirectory: `~/web/notes/`, and in it `setup.html` (skeleton from memory) describing your machine setup in a few lines. From `index.html`, link *down* to it (`notes/setup.html`). From `setup.html`, link *up* to home and to the about page using `../`. Before clicking, read each `href` aloud the Layer-1 way ("up one, then…") — then click all three and show me they work.
3. **(Q2)** Change one link in `setup.html` to root-relative (`/about.html`). Show me it works through the local server — then open `setup.html` via `file://` and show me the same link breaking. Explain what `/` meant in each case. (Keep the relative version afterwards.)
4. **(Q4)** `about.html` has an outline from section 3 — give each `h2` an `id`, add a small table of contents of fragment links at the top, and a "back to top" link at the bottom (hint: `id` on the `h1`). Then, from `index.html`, link straight to one *specific section* of the about page. Show me the URL in the address bar after clicking.
5. **(Q5)** Make your three external links from exercise 1 open in new tabs, with the accompanying `rel`. In one sentence: what does `noopener` prevent, and why do we write it even though modern browsers default to the safe behavior? Then tell me why your *internal* links don't get `target="_blank"`.
6. **(Q6, Q8)** Add a contact line to `about.html` with a `mailto:` link (use a placeholder address). Click it and show me what opens. Then drop any small file into `~/web/` (a PDF, an image — whatever) and link to it twice: once plain, once with `download`. Show me the difference — one opens, one saves — and use the `download="new-name.ext"` form to prove you can rename the file on the way to disk.
7. **(Q7)** Write one sentence in `index.html` containing a "click here"-style link, show it to me, then fix it so the link text alone says where it goes. Read me your page's links *out of context* — just the link texts, nothing else — and confirm each one still makes sense.
