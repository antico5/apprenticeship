# Images & media — putting pictures on pages, properly

*Part of Layer 3 — The Web's Materials · Chapter 2: HTML Fundamentals · reading time ~30–40 min · build every example in real files.*

Your site is all text. Time to fix that — and to learn that putting an image on a page *properly* involves more decisions than beginners suspect: where the file lives, how the page finds it, what happens when it *can't* be seen (by a person, or by a failed request), which format the file should even be, and how to keep the page from visibly jumping while it loads. Every one of these has a short right answer; this section collects them. Audio, video, and embedded pages ride along at the end.

---

## Questions you'll be able to answer

1. How does `img` find its file — and where should image files live in your project?
2. What is `alt` actually *for*, how do you write a good one — and when is the right value *empty*?
3. Why do professionals put `width` and `height` attributes on images, when CSS handles sizing?
4. jpg, png, webp, svg, gif — which format for which job?
5. SVG is markup you can paste *into* the page, not just a file for `src` — what does inlining an icon buy you that `<img src="icon.svg">` can't?
6. What are `figure` and `figcaption` for?
7. How do you put playable audio or video on a page?
8. What is an `iframe`, how do you embed a YouTube video — and what caution comes with embedding other people's pages?

---

## `img` — a void element and a path

You met the shape in section 1; now it does real work:

```html
<img src="images/desk.jpg" alt="My desk: laptop on a stand, external keyboard, one large monitor">
```

`src` ("source") is a path to the image file — and it follows **exactly the `href` rules from last section**: absolute URL for images on other servers, leading `/` from the site root, anything else relative to the page's own directory. Same Layer-1 skill, third appearance. When an image doesn't show up, the diagnosis is almost always a path bug, and you already own the debugging tools: read the path aloud from the page's directory, check what the server logged (your `python3 -m http.server` terminal prints a `404` for every file it couldn't find — look at it!), and remember Linux filenames are case-sensitive: `Desk.JPG` is not `desk.jpg`.

Which raises the question of where files should live:

> **Ten pages, thirty images, all dumped in one directory — find anything? Where should assets go?**

You learned this instinct in Layer 1: directories exist to give every file a place. The universal convention is a dedicated **`images/`** directory (you'll also see `assets/` or `img/`) at the project root:

```
~/web/
├── index.html
├── about.html
├── images/
│   ├── desk.jpg
│   └── mate-cup.png
└── notes/
    └── setup.html
```

Two habits from Layer 1 carry straight over: **lowercase filenames, hyphens instead of spaces** (`mate-cup.png`, never `Mate Cup.PNG`) — spaces in filenames were a nuisance in the shell and they're a nuisance in URLs, for the same reason. Note the path arithmetic the tree implies: from `index.html` the desk photo is `images/desk.jpg`, but from `notes/setup.html` it's `../images/desk.jpg`. If that's obvious to you, Layer 1 did its job.

---

## `alt` — the attribute that reveals what images are for

> **A blind visitor's screen reader reaches your photo. A visitor on a train has the request fail. A search crawler indexes the page. None of them can see the pixels. What do they get instead?**

Whatever you wrote in **`alt`** — the image's *text alternative*. It is not an optional caption and not decoration; it's the image's content for every consumer that can't consume pixels:

- **Screen readers** speak it in place of the image. With no `alt`, many fall back to reading the *filename* aloud — imagine sitting through "IMG underscore two zero two six zero six one four…".
- **Failed loads** (bad path, dead network) render the alt text where the image would have been — you'll see this constantly while developing.
- **Crawlers** index it; it's how image search knows what's in a picture.

Writing good alt text is a small craft: **describe the content or function, in context, in one phrase.** Don't start with "image of" — everyone already knows it's an image; say what it shows: `alt="Terminal showing ls -l output with the execute bit highlighted"`, not `alt="image"` or `alt="screenshot"`. If the image is a link, describe the *destination* (same rule as link text).

And the counterintuitive rule that separates people who understood from people who memorized: **decorative images get an explicitly empty `alt=""`.** A purely ornamental flourish adds nothing for a listener — empty alt tells the screen reader "skip this, you're missing nothing." *Omitting* the attribute entirely is the worst option: it doesn't mean "skip", it means "unknown", and triggers the filename-reading fallback. So: every `img` carries `alt`, always — the only decision is whether its value is a real description or deliberately empty.

---

## `width` and `height` — the anti-jump attributes

> **You've seen pages where the text visibly lurches downward as images pop in, and the paragraph you were reading escapes your finger. What causes that — and what prevents it?**

The cause: HTML arrives first and images arrive later (each is its own request — you saw this in the Network panel in chapter 1). Until an image arrives, the browser has no idea how tall it will be — so it reserves *zero space*, renders the text, and then shoves everything down when the pixels finally land. The industry calls this **layout shift**, and it's a real quality metric clients complain about.

The fix costs one attribute pair:

```html
<img src="images/desk.jpg" alt="…" width="1200" height="800">
```

Give the image's intrinsic dimensions in pixels (no units in attributes; `file` command or your image viewer will tell you the numbers) and the browser can compute the aspect ratio and **reserve the space before the file arrives**. Nothing jumps. This does *not* fight with CSS: chapter 5 onward, CSS decides the *displayed* size and wins; the attributes' modern job is exactly this space reservation. Habit: real images get real dimensions, every time.

---

## Formats — which file type for which job

> **Export a screenshot as jpg and the text gets fuzzy halos. Save a photo as png and it's 8 MB. Same picture, wrong container. How do you choose?**

Five formats cover the practical web; one paragraph each:

**jpg (jpeg)** — for **photographs**. Lossy compression built for the smooth gradients of the real world: tiny files, imperceptible loss on photos. Terrible at sharp edges — text and UI screenshots grow visible artifacts. No transparency.

**png** — for **screenshots, diagrams, and anything with sharp edges or transparency**. Lossless: pixel-perfect, so crisp text stays crisp — and photo files balloon, which is the sign you wanted jpg. The transparency support is why logos-on-any-background were traditionally png.

**webp** — the **modern do-both** format: photos smaller than jpg *and* lossless-with-transparency smaller than png, universally supported in browsers for years now. What you'll usually *serve* in production; in this unit jpg/png are fine while you learn.

**svg** — the odd one out: not pixels at all, but **vector** — text describing shapes, in XML that looks strikingly like HTML (they're cousins). Scales to any size with zero blur, usually tiny, ideal for **icons, logos, and diagrams**; wrong for photos. Because it's text, Layer 1 applies: `cat` an svg and read it. Do the exercise below — it's a small revelation.

**gif** — the ancient one: 256 colors, chunky animation. Survives purely as meme-culture inertia; its two former jobs are done better by png (stills) and actual video (animation). Recognize it; don't reach for it.

Rule of thumb: **photo → jpg (webp when optimizing) · sharp edges/transparency → png (webp when optimizing) · icon/logo/diagram → svg · gif → almost never.**

---

## SVG is also markup — icons that inherit their color

> **Your navbar needs a little arrow next to a link, and it must be the *same* color as that link — including when the link changes color on hover. You could export a differently-colored image for every case… or you could put the icon's *source* right in the page. What does that buy you?**

Back in the formats list, svg stood out as the odd one — not pixels but text, XML that reads like HTML. That's not just a trick you confirm by `cat`-ing the file; it has a real consequence. Because an svg *is* markup, you can paste it straight **into** your HTML, exactly where the icon should appear — the `<svg>…</svg>` and everything inside it becomes part of your document, not a separate file the page merely points at.

That gives you two genuinely different ways to put the same icon on a page. `<img src="icon.svg">` treats it as an **opaque image**: the browser draws the file into a box and seals it — you can't reach inside, and it renders in whatever colors the file baked in. Inlining the markup instead — `<svg>…</svg>` right in the page — makes the shapes **real elements in your document**, which means your page (and, soon, your CSS) can style them like anything else.

For **icons**, that difference is the whole game, and it turns on one magic value. Give the shape `fill="currentColor"` and the icon paints itself in *the current text color* — whatever the surrounding text happens to be:

```html
<a href="/downloads">
  <svg viewBox="0 0 16 16" width="1em" height="1em" fill="currentColor" aria-hidden="true">
    <path d="M8 13 3 8h3V3h4v5h3z"/>
  </svg>
  Download
</a>
```

Three things earn their place here. `viewBox="0 0 16 16"` is the icon's own little coordinate system — it's what lets the shape scale to any size without blur (the vector promise from the formats section, now doing work). `width="1em" height="1em"` sizes it to the font's height, so the icon grows and shrinks with the text it sits beside instead of being pinned to a pixel count. And `fill="currentColor"` is the payoff: the arrow comes out the *same color as the word "Download"* next to it, for free. (The `aria-hidden="true"` is the same instinct as `alt=""` earlier — a decorative icon beside a text label has nothing new to say to a screen reader, so hide it.)

The hover half of the opening question falls out for free, and it's a forward pointer to CSS: when chapter 5's `:hover` changes the text `color`, an icon filled with `currentColor` recolors *with* it — no separate rule for the icon, ever. One color declaration moves both.

Where do the icons come from? You don't draw them. Reputable icon sets exist precisely so you can find the shape you want and **copy its SVG markup** straight into your page — build the habit of keeping one go-to set and copying from it, rather than hunting stray files. And the honesty line, so you calibrate: *authoring* SVG — hand-writing those `path` coordinates, the curves, the drawing itself — is a deep specialty you can ignore for years. The junior workflow is exactly the one above: copy a good icon, size it in `em`, fill it with `currentColor`, done.

---

## `figure` and `figcaption` — when an image needs a caption

For self-contained content with a caption — the textbook "Figure 3: …" pattern — HTML has the honest structure (versus the dishonest hack: an image with a small paragraph floating nearby, related only in your head):

```html
<figure>
  <img src="images/desk.jpg" alt="Laptop on a stand, external keyboard, one large monitor" width="1200" height="800">
  <figcaption>The home setup — the monitor was the best money-per-productivity spend.</figcaption>
</figure>
```

`figure` binds image and `figcaption` into one unit, machine-readably — same semantics instinct as section 3, and not just for images: a `pre` code block or a `blockquote` with a caption can be a `figure` too.

---

## `audio` and `video` — briefly

Media files embed with the same src-plus-attributes pattern; the attribute that matters is the boolean **`controls`** (section 1!), without which the player has no visible play button:

```html
<audio src="audio/interview-clip.mp3" controls></audio>
<video src="video/demo.mp4" controls width="640" height="360"></video>
```

Note both take a closing tag (fallback content can live inside — they're not void). That's genuinely all you need for now: real-world video hosting is a deep specialty (encodings, bandwidth, players), which is exactly why in practice most sites don't self-host video at all — they embed a player from a host. Which is the perfect segue:

---

## `iframe` — a page inside your page

> **YouTube's player is thousands of hours of someone else's engineering. How does a random blog get it — player, controls and all — with five lines of markup?**

An **`iframe`** ("inline frame") embeds one web page *inside* another: the browser carves out a rectangle and runs a full second page in it. That's how every "embedded" YouTube video, map, or tweet works — you're not embedding a video, you're embedding *YouTube's page around it*. Every embed provider hands you the snippet (YouTube: Share → Embed):

```html
<iframe width="560" height="315" src="https://www.youtube.com/embed/dQw4w9WgXcQ"
        title="YouTube video player" allowfullscreen></iframe>
```

(Notice `title` on the iframe — the screen-reader label for the whole embedded rectangle. Same alt-text instinct, bigger box.)

The caution paragraph, because embedding is not free: an iframe is **someone else's live page running inside yours**. It ships their weight — a single YouTube embed can pull in more data than your entire site — so a page of embeds gets slow. It ships their *tracking*: visitors are observed by the embedded party without ever clicking. You control almost nothing inside the rectangle, and the reverse is policed too — most serious sites send headers forbidding being iframed, so "I'll just embed Google" fails (you'll understand those headers when HTTP gets deeper treatment). Verdict: iframes are the right tool for the occasional deliberate embed from a provider that offers them, and a smell in quantity.

---

## The mental model to keep

> **An image is a separate file that the page *points to* — so everything is paths and directories (Layer 1, again), plus three professional defaults: `alt` on every image (descriptive, or deliberately empty), real `width`/`height` so nothing jumps, and a format chosen for the content (photo → jpg, sharp/transparent → png, icon → svg, optimized → webp).** Audio and video are the same pointing pattern with `controls`; an iframe points at a whole live page, with weight and eyes attached.

---

## Exercises — show me

You'll need two or three actual images: photos you have, screenshots (take one of your terminal), anything from a free-image site — download into place with the browser or with `wget`/`curl` straight from the shell.

1. **(Q1)** Create `~/web/images/` and put at least two images in it, named lowercase-with-hyphens. Add one to `about.html` with proper `src` and `alt`. Then add the *same* image to `notes/setup.html` — write the `src` yourself, no copy-paste, and tell me why the two paths differ.
2. **(Q1)** Break the `src` on purpose (wrong case is a good break: `Desk.jpg`). Reload, and show me the *two* places the failure is visible: what the page renders instead, and the line your `python3 -m http.server` terminal logged. Fix it.
3. **(Q2)** Show me your alt texts and defend them in one sentence each: content or function, in context, no "image of". Then add a small purely decorative image with `alt=""`, and explain why empty-alt beats no-alt.
4. **(Q3)** Add real `width` and `height` to every real image (get the numbers from `file images/desk.jpg` — Layer 1 tool, still delivering). In one sentence: what do these attributes buy, given that CSS will control displayed size later? (Local files load too fast to *see* the jump — DevTools' Network throttling will show it to you in the responsive-design chapter.)
5. **(Q4)** For each: a photo of your desk, a screenshot of terminal output, your future studio's logo, an animated meme — name the format and the one-line reason.
6. **(Q4)** Download any `.svg` (Wikipedia's logos are all svg) into `images/`, then `cat` it in the terminal. Show me the file being readable text, point at something recognizable in it, and tell me why it scales without blurring when a png doesn't.
7. **(Q5)** Copy a real icon's SVG markup from an icon set and inline it right before the text of one nav link or list item in `about.html`, sized at `1em` with `fill="currentColor"`. Show me it comes out the same color as the text beside it. Then change the `color` on the parent element (an inline `style` is fine for now) and reload: show me the icon following the text's new color *without you touching the `<svg>`*. One sentence: why does `currentColor` make that happen?
8. **(Q6)** Upgrade your best image in `about.html` to a `figure` with a real `figcaption`. One sentence: what does `figure` say that image-plus-nearby-paragraph doesn't?
9. **(Q8)** Add a `videos` section to `about.html` (or a new `notes/watching.html` — your call, wire it into the nav) and embed one YouTube video you'd actually recommend, via the Share → Embed snippet, with a sensible `title`. Then open DevTools' Network panel, reload, and tell me roughly how much the embed pulled in compared to your own page. State one more cost of iframes beyond weight.
