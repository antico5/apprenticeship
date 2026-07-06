# The head — the invisible half of every page

*Part of Layer 3 — The Web's Materials · Chapter 2: HTML Fundamentals · reading time ~25–35 min · build every example in real files.*

Everything you've built so far lives in the `body` — the visible half. But run a quick View Source on any professional site and count: the `head` is often *dozens* of lines. None of them render in the page, yet they decide how the page appears in a browser tab, in Google results, in a WhatsApp message, on a phone screen, and how it gets its styles. This section tours everything invisible-but-critical, and ends at the single line that bridges you into the entire second half of this unit: the stylesheet link.

Your head so far holds exactly two lines — `meta charset` and `title`, both from section 2. Time to earn the rest.

---

## Questions you'll be able to answer

1. Where does `<title>` show up beyond the browser tab?
2. What is a `meta description`, and who displays it?
3. What does the **viewport** meta tag do — and why do pages without it look microscopic on a phone?
4. How does a site get its little tab icon (favicon)?
5. How does a page get its CSS — what does the `link` element do?
6. Why does pasting a URL into WhatsApp or Slack produce a card with an image and title — and where does that card's content come from?
7. Where do scripts traditionally go in a document, and why?

---

## `title` and `meta description` — how your page introduces itself

> **Your page appears in a hundred places that aren't your page: tabs, bookmarks, history, search results. What text represents it there?**

Two head lines control nearly all of it.

**`<title>`** you know — but inventory its full reach: the tab label, the bookmark name, the history entry, *and* the blue headline of your search result. That last one makes it marketing copy, not just a label. Professional habit: every page's title is unique and front-loaded — `About — myUser` beats `myUser's site - the page where I talk about myself`, because tabs truncate and searchers skim.

**`meta description`** is its partner:

```html
<meta name="description" content="Notes and projects from myUser — a developer in training, documenting the climb from the terminal up.">
```

This is (usually) the grey snippet under the blue headline in search results. It renders nowhere on the page itself — it exists purely as your page's self-introduction to searchers. One honest sentence or two, unique per page, ~150 characters. (Search engines treat it as a suggestion and sometimes substitute their own extract — write it well anyway; when it's good, they use it.) Note the pattern, because most of the head speaks it: `meta name="…" content="…"` — a name/value pair of page metadata.

---

## The viewport meta — why phones pretend to be desktops

> **Serve your site, open it on a phone (or DevTools' device mode): without one particular line, everything renders comically tiny. Why would a phone browser shrink your page?**

History. When smartphones arrived, the web was designed for ~1000-pixel-wide desktop monitors, and phone screens were ~320 pixels wide. Rendering desktop pages honestly at that width would have shattered every layout — so mobile browsers chose a clever lie: **render the page onto an imaginary ~980px-wide canvas, then zoom the whole canvas out to fit the glass.** Old desktop sites survived; everything was legible-ish after pinch-zooming. That lie is still the default *today* — which is why your page goes microscopic on mobile.

This line asks the browser to drop the pretense:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Read it as: *make the layout canvas the device's real width* (`width=device-width`) *and start at 100% zoom* (`initial-scale=1`). That's the entire meaning. It doesn't make a page mobile-friendly by itself — it makes the phone *stop faking a monitor* so that your page can respond to the true screen size. Designing for that truth is a whole discipline — **responsive design, chapter 8** — and this line is its prerequisite. From today it goes in your skeleton, every page, memorized alongside `charset`.

---

## The favicon — the little icon with the long history

> **Every serious site has an icon on its tab. Where does it come from?**

A `link` in the head pointing at an image:

```html
<link rel="icon" href="/images/favicon.png">
```

Note the root-relative path — section 4's third flavor, used exactly as promised: the favicon is referenced from every page at any depth, so "from the site root" is the honest address. Any small square image works in modern browsers (png or svg; 32×32 or 48×48 px is plenty).

And here's a loose end from chapter 1 you can finally tie off: your `python3 -m http.server` log has probably been printing `GET /favicon.ico … 404` lines *you never asked for*. That's the browser on autopilot — for historical reasons it requests `/favicon.ico` from every site on its own initiative. Declare a favicon and feed it; the mystery 404 disappears. (Nothing on the web log is haunted; every line is somebody's request.)

Meet the pattern before moving on, because the next block is its most important use: **`link`** (a void element, no relation to `<a>`) declares a relationship between this document and another file — `rel` says *what kind* of relationship, `href` says *which file*. `rel="icon"` was the first. Here's the second:

---

## `link rel="stylesheet"` — the bridge to the second half of this unit

> **Every rule of this chapter said "looks are CSS's job — coming soon." Where does a page's CSS physically *live*, and how does the page get it?**

In its own file, connected by one head line:

```html
<link rel="stylesheet" href="styles.css">
```

The browser fetches that file (a separate request — watch it appear in the Network panel) and applies its rules to your page. Prove the wire works with a single borrowed rule — put this in `~/web/styles.css`:

```css
h1 { color: steelblue; }
```

Reload: every `h1` on every page that links the stylesheet turns blue. Don't study the syntax yet — chapter 5 builds it properly. Savor the *architecture* instead, because it's the payoff of this chapter's discipline: content in `.html` files, presentation in a `.css` file, connected by one line. One stylesheet, every page — restyle the whole site by editing a single file. That's separation of concerns made physical, and it's why "never pick a heading by size" was never pedantry: your markup stayed pure *meaning*, so the styling layer can now do anything to it.

---

## Open Graph — why links unfurl into cards

> **Paste a YouTube link into WhatsApp: a card appears — image, title, description. Paste your site's link: nothing. What do they have that you don't?**

When you paste a URL into a chat app, the app's server quietly **fetches the page and reads its head** — the visitor-less machine audience the head was always for. It looks for **Open Graph** tags (a convention started by Facebook, now universal — `property` instead of `name`, but the same meta pattern):

```html
<meta property="og:title" content="myUser — developer in training">
<meta property="og:description" content="Notes and projects from the climb.">
<meta property="og:image" content="https://mysite.example/images/card.png">
```

Title, description, and — the piece that makes cards *cards* — an image, which must be an **absolute URL**, because Facebook's server is doing the fetching and your relative paths mean nothing from over there (section 4's rule, enforced by a third party). Every unfurl you've ever seen — Slack, Discord, Twitter, LinkedIn — is this handshake. For a studio shipping client work, these tags are the difference between a shared link that markets itself and a bare grey URL; you can't fully test unfurling until your site is on the public internet (chat servers can't reach `localhost` — think about why), but the tags cost nothing to write correctly now.

---

## `script` — the one head resident we're leaving alone

For completeness, the head line you'll see everywhere but won't write in this unit: `<script src="app.js"></script>` attaches JavaScript, the behavior layer — that's Layer 4, in Node and in the browser, later in the tower. One habit worth pre-loading now: you'll usually see scripts placed *at the end of the body*, not in the head. The reason is chapter-1 knowledge: the browser reads your file top to bottom and, when it hits a classic script, **stops rendering to fetch and run it**. In the head, that stall happens before the visitor has seen anything — a blank page while code loads. At the end of the body, content renders first and behavior arrives after. (Modern attributes like `defer` solve this more elegantly — Layer 4's problem.) File the principle, skip the language: *content first, behavior last.*

---

## The mental model to keep

> **The head is your page's interface to every machine that isn't the visitor: the browser chrome (`title`, favicon), the phone (`viewport`), search engines (`title` + `description`), chat servers (`og:*`), and the styling layer (`link rel="stylesheet"`).** Nothing in it renders, everything in it matters — and your permanent skeleton just grew: charset, viewport, title, description, favicon, stylesheet.

---

## Exercises — show me

All pages in `~/web/` get the upgrade — that's the point.

1. **(Q1, Q2)** Give every page (`index`, `about`, `notes/setup`, plus anything else) a unique, front-loaded `title` and a unique `meta description`. Show me the titles by cycling through the tabs, and read me one description as you'd want it to appear under a search result.
2. **(Q3)** Open `index.html` in DevTools' device mode (the phone icon — chapter 1) *before* adding the viewport meta. Screenshot. Add the line, reload, screenshot. Explain the difference using the phrase "980-pixel lie" — and say what this line does *not* do by itself.
3. **(Q4)** Make or grab a small square image, save it as `images/favicon.png`, and declare it with `link rel="icon"` (root-relative `href` — tell me why root-relative is the right flavor here) on every page. Show me the tab icons — and show me your server log no longer 404s on `/favicon.ico`.
4. **(Q5)** Create `~/web/styles.css` with the single `h1` rule above and link it from every page. Show me: blue headings on all pages, the `styles.css` request in the Network panel, and then change the color once and reload two different pages. One sentence: what did this chapter's "meaning, not looks" discipline just buy you?
5. **(Q6)** Add the three `og:` tags to `index.html`. Then View Source on a real site you like, find *its* Open Graph tags, and tell me: who fetches these, when, and why must `og:image` be an absolute URL?
6. **(Q6)** In your own words: why can't you fully test link unfurling while your site lives on `localhost:8000`?
7. **(Q7)** No code — just tell me: why do scripts traditionally sit at the end of the body instead of the head, and what chapter-1 fact about how browsers read HTML explains it?
