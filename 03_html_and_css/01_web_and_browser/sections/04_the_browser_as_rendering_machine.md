# The browser as a rendering machine — from text to pixels

*Part of Layer 3 — The Web's Materials · Chapter 1: The Web & the Browser · reading time ~25–35 min · keep a terminal and browser open.*

You've now seen with your own eyes (via `curl`) that what a server sends is text. But you don't *browse* text — you browse pages: laid out, colored, clickable. Somewhere between the response body arriving and the pixels appearing, an enormous transformation happens, and the machine that performs it is the browser. This lesson is a guided tour of that transformation — not to performance-tune it (that's a professional specialty of its own) but because you're about to spend nine chapters writing input for this machine, and you should know what it does with every line you feed it.

---

## Questions you'll be able to answer

1. What are the stages a browser goes through between receiving HTML text and showing pixels?
2. What is the **DOM**, what shape does it have, and how is it different from the HTML file you wrote?
3. Why does loading "one page" trigger a cascade of additional HTTP requests?
4. Why does a page with a broken or misspelled tag still render instead of erroring?
5. Why does DevTools sometimes show you something different from your source file — which one is it showing you?

---

## The pipeline at a glance

> **Text arrives. Pixels appear. What happens in between?**

Five stages, in order. We'll walk each one:

```
HTML text ──► parse ──► DOM tree ──► fetch linked resources
                                          │
              paint ◄── layout ◄── compute styles
```

Hold the shape loosely for now — the point of this lesson is that by the end, each arrow means something concrete to you.

---

## Parse: from characters to a tree

> **The response body is a flat stream of characters. How does a browser make sense of `<h1>Hello</h1>`?**

It **parses** it — reads the text character by character, recognizing tags, and builds a *structure* out of what it finds. This is the same move a human makes reading an outline: the indentation and headers on the page are flat text, but what you build in your head is a hierarchy.

The structure the browser builds is called the **DOM** — the *Document Object Model* — and its shape is a **tree**. Take this fragment of HTML (Chapter 2 explains the tags; today, watch the shape):

```html
<html>
  <body>
    <h1>My page</h1>
    <p>Hello <a href="/about.html">world</a></p>
  </body>
</html>
```

The browser turns it into this:

```
              html
                │
              body
             ┌──┴───────┐
            h1           p
             │       ┌───┴─────┐
          "My page" "Hello "    a
                                │
                             "world"
```

Every element becomes a **node**; nesting in the text becomes parent-and-child in the tree; the text itself hangs off the elements as leaf nodes. The `<a>` is a child of the `<p>`, which is a child of `<body>` — because that's how they were nested in the source.

Stop and appreciate the shape, because you've seen it before and you will never stop seeing it. The filesystem in Layer 1? A tree — one root, branches, leaves, paths that walk from parent to child. The DOM? A tree. Later: your project's directory layout, JSON data, React's component hierarchy, git's commit graph — **you'll meet trees everywhere in this profession.** The vocabulary transfers wholesale: *root*, *parent*, *child*, *sibling*, *leaf*. When Chapter 5 teaches CSS selectors, they'll turn out to be a way of pointing at nodes in this tree ("every `a` inside a `p`") — the same way a path points at a file.

One naming note so nothing downstream confuses you: the HTML file is the *source*; the DOM is the *live structure the browser built from it*. They correspond, but they are not the same thing — a distinction that becomes important two sections from now.

---

## Fetch: one page, many requests

> **While parsing, the browser hits `<link>` to a stylesheet, or an `<img>` naming a picture file. What now?**

More HTTP requests — the previous lesson's promise, kept. The HTML is the entry point, but every stylesheet, image, font, and script it references is a separate resource at its own path, and the browser must go *get* each one: request, response, status code, the whole contract, once per resource. A typical real page fires dozens of requests; big ones fire hundreds.

This is why the server log in lesson 02 surprised you with a `favicon.ico` request you never typed, and it's the missing piece of "what happens when you type a URL": the answer isn't one round trip, it's one round trip *that discovers the need for many more*. In the next lesson, DevTools' Network panel will show you the whole cascade for any page you visit — every request, in order, with its status.

And if one of those requests comes back `404` — a mistyped image path, say? The page doesn't die. You get a broken-image icon where the picture should be, and everything else renders. Layers don't hold each other hostage; each resource fails alone. (You'll diagnose exactly this, in DevTools, in this chapter's exercises.)

---

## Style, layout, paint: from tree to pixels

> **The browser has the tree and the stylesheets. How does that become a picture?**

Three stages, each feeding the next:

**Compute styles.** For every node in the DOM, the browser works out the answer to "so how should *this one* look?" — combining the CSS you wrote, the browser's defaults (you saw them in the last lesson: bare HTML isn't unstyled, it's default-styled), and rules inherited from parent nodes. Every node ends up with a complete set of style decisions. The rules of that combining — which rule wins when several apply — is the *cascade*, and it's the heart of Chapter 5.

**Layout.** Styles decided, the browser does geometry: every element becomes a **rectangular box**, and each box gets a size and a position on the page. Headings full-width, one below the other; that image 300px wide, text flowing beside it. Everything on every page you've ever seen is rectangles inside rectangles — a claim that sounds too simple to be true and is the literal foundation of Chapter 6 (*the box model*) and Chapter 7 (flexbox and grid, which are tools for arranging these boxes). When you resize a window and the content reflows, that's layout running again.

**Paint.** Finally, the browser fills in actual pixels — draws the text, the colors, the borders, the images into the boxes it laid out. Done: text became picture.

You don't need to optimize this pipeline for years yet. You need the *sequence* — structure first, then style, then geometry, then pixels — because it explains cause and effect for everything you're about to learn: CSS can't style what HTML didn't structure, and layout can't place what styles didn't size.

---

## The forgiving parser

> **In Layer 1, a typo'd command just failed. So why does an HTML file with a missing closing tag still render fine?**

Because the HTML parser is, by explicit design, **forgiving**. Feed it imperfect markup — an unclosed `<p>`, a misspelled `<tabel>`, tags closed in the wrong order — and it does not stop and report an error the way a compiler (or your shell) would. It follows standardized recovery rules: closes what you forgot to close, treats tags it doesn't recognize as meaningless-but-harmless, and *always produces a tree*. Something renders, no matter what.

Why build it that way? Because of what the web is: billions of pages, written by everyone, over decades. A browser that refused imperfect pages would show errors instead of the web. Forgiveness is what let the web grow.

But understand what it means for *you*, a professional writing HTML: **no error messages.** Your mistakes don't crash — they silently produce a tree *different from the one you meant*, and then everything downstream (styles, layout) operates on that wrong tree, producing weirdness with no error pointing at the cause. A forgiving parser is kind to readers and treacherous to authors. Two defenses, both coming up: the **validator** (Chapter 2) — a tool that *does* complain, so you find out what the parser silently fixed — and **DevTools**, where you can look at the tree the browser actually built and compare it with what you intended.

---

## Which one is real — your file or the DOM?

> **You open DevTools (next lesson) and the markup shown doesn't quite match your file. Who's lying?**

Nobody — you're looking at two different things, and naming them precisely will save you real confusion:

- **View Source** (right-click → *View Page Source*, or `Ctrl+U`) shows the **text the server sent** — byte for byte, the response body, the same thing `curl` shows you.
- **DevTools' Elements panel** shows the **DOM** — the live tree the browser built, *after* parsing, including every silent repair the forgiving parser made.

For a clean static page the two match closely. They diverge exactly when something intervened between text and tree: the parser fixed your markup (the `<p>` you never closed appears closed in the DOM — the fix, made visible), or — one line of foreshadowing — *JavaScript changed the tree after it was built*. That last one is the future knocking: the DOM isn't just the parser's output, it's a **live structure that can be modified while the page is open**, and manipulating it is what JavaScript (next layer) and ultimately React (Layer 5) are *for*. React's whole job is deciding what this tree should look like and updating it for you. Same tree. The one you just drew in ASCII.

For this unit, the practical rule is simple: **your file is what you wrote; the DOM is what the browser understood.** When a page misbehaves, comparing the two is diagnosis step one — which is exactly what the next lesson's microscope is for.

---

## The mental model to keep

> **The browser is a machine that turns text into pixels through a pipeline: parse the HTML into a tree (the DOM), fetch every resource the tree references, compute each node's style, lay out every box, paint.** The parser forgives broken markup — it always builds *some* tree, just maybe not yours. Your source file and the DOM are related but distinct: you write the former; the browser — and later, JavaScript — shapes the latter; DevTools shows the latter.

Everything in this unit is you learning to speak precisely to the first half of that pipeline.

---

## Exercises — show me

1. **(Q1)** On paper or in a text file: the pipeline, from memory, as five stages in order — one phrase each on what the stage does.
2. **(Q2)** Take this fragment and draw its DOM tree in ASCII (paper or text file is fine):
   ```html
   <body>
     <h1>Menu</h1>
     <ul>
       <li>Coffee</li>
       <li><a href="/tea.html">Tea</a></li>
     </ul>
   </body>
   ```
   Then answer: what is the parent of the `a`? How many children does the `ul` have? Which nodes are leaves?
3. **(Q2)** Name two other tree-shaped things you've already met or will meet in this career, and what "root" and "leaf" are in each.
4. **(Q3)** In `~/web`, make a page that references an image that **doesn't exist** (e.g. `<img src="ghost.png">`), serve the directory, and load it. Show me: the page still renders, the broken-image mark, and — in the server's terminal log — the two requests with their two different status codes. Narrate what each line is.
5. **(Q4)** Make a page with a deliberately broken tag — e.g. a `<p>` you never close, or a misspelled `<tabel>` — and load it. Show me that it renders without any error, and explain in two sentences why the browser lets this pass and why that's dangerous for *you* as an author.
6. **(Q5)** On that same broken page: show me View Source and point at your mistake, still intact in the text. Tell me what the Elements panel will show instead, and why the two differ. (Next lesson you'll open it and check your prediction.)
