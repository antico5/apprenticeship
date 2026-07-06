# DevTools — first contact with your microscope

*Part of Layer 3 — The Web's Materials · Chapter 1: The Web & the Browser · reading time ~25–35 min · keep a terminal and browser open.*

This chapter has made a stack of claims: pages are text, loading one page fires many requests, the browser builds a tree that isn't quite your source file. You've verified pieces from the terminal with `curl` and a server log — the outside of the machine. But the browser will also let you look at the *inside*: it ships with a full instrument panel that shows you the DOM as it stands, every request as it happens, every style as it's computed. It's called **DevTools**, it's free, it's already installed, and it is to this unit what the terminal was to Layer 1 — the place where nothing can hide from you. Time to open it and never really close it again.

---

## Questions you'll be able to answer

1. How do you open DevTools, and what are the two panels you'll live in during this unit?
2. How do you inspect any element on any page and find it in the DOM tree?
3. What happens when you edit the page in the Elements panel — and what does that prove about what you're looking at?
4. How do you watch every request a page makes, and read each one's method, status, and type?
5. What does "inspect first, then ask" mean as a working habit?

---

## Opening the panel

> **All this machinery — DOM, requests, styles — is running inside the browser. Where's the window into it?**

Press **F12**. (Or `Ctrl+Shift+I`, or right-click anywhere on a page and choose **Inspect** — that last one has a superpower we'll get to.) A panel splits off the window — dock it wherever you like; bottom or right are both fine.

The panel has a row of tabs. You will eventually use many; **this unit runs on two**:

- **Elements** — the live DOM tree, plus (in its sidebar) the styles applied to whatever node is selected. The DOM half is today's business; the styles half becomes your main workbench in Chapter 5.
- **Network** — every HTTP request the page makes, live.

You'll also spot a small **device toolbar** icon (a phone-and-tablet, `Ctrl+Shift+M`) that makes the page pretend it's on a phone screen — just register that it exists; it becomes important in Chapter 8 (responsive design). Everything else in the tab row, ignore for now.

Do this on a real page — pick a site you actually use, a news site or Wikipedia — because the instrument is most convincing pointed at the real world.

---

## Elements: the DOM, live

> **Last lesson ended with a claim: DevTools shows the tree the browser built, not the file you wrote. Look for yourself.**

The Elements panel *is* the DOM from last lesson — the actual tree, drawn as collapsible markup. Click the little arrows to fold and unfold nodes: there's `html`, there's `body`, there are the parents and children, exactly the ASCII diagram you drew, but alive.

Hunting for one specific element by unfolding from the root would be miserable on a real page — thousands of nodes. So use the superpower: **right-click the thing you care about on the page → Inspect**, and the Elements panel jumps straight to that node in the tree. (Same trick with the cursor-in-a-box icon at the panel's top-left, then click anything on the page.) Notice the two-way binding: hover a node in the panel and the browser highlights the corresponding box on the page — its rectangle, visible proof of "everything is a box" from last lesson.

Now for the demonstration that makes everything from lesson 04 land at once. Go to any headline on the page, right-click → Inspect, then in the Elements panel **double-click the headline's text and type something else**. Press Enter.

The page changed. You just edited a live webpage — the headline now says whatever you wrote.

> **Did you just hack the news site?**

No — and explaining *why not* is the proof that the whole chapter's mental model sits right. Walk the chain: the server sent text (you could `curl` it right now — unchanged). Your browser parsed that text into a DOM — *your* copy, in *your* machine's memory. The Elements panel edits that copy, and the rendering pipeline dutifully re-paints from it. The server never heard about any of this; press **reload**, the browser re-requests the page, the server sends the same text as ever, a fresh DOM gets built, and your edit is gone.

That reload is the most instructive keystroke of the chapter: it draws the line between *the source* (on the server, yours only if you own the server) and *the DOM* (in the browser, always yours to poke). And a one-line look ahead: making DOM edits like that one happen programmatically, and stick around, is precisely the job of JavaScript — next layer.

Everything about this panel is fair game, by the way: double-click attributes to change them, delete whole nodes (`Del` key — watch the layout close the gap!), drag nodes to reorder them. It's your copy. You cannot break anything a reload won't restore — so be curious in there, not careful.

---

## Network: every request, caught in the act

> **Lesson 01 said a page load is a request. Lesson 04 said it's a request that spawns many more. Watch it happen.**

Switch to the **Network** tab — it starts empty, because it only records while open — and **reload the page**.

The table floods. Every row is one HTTP request, in the order the browser made them, and you can read each one with vocabulary you already own:

- **Name** — the resource, i.e. the path requested.
- **Status** — the server's verdict: a column full of `200`s, the odd `301`, maybe a `404` someone shipped by accident (real sites have them; finding one in the wild is oddly satisfying).
- **Type** — what kind of thing came back: `document` (the HTML itself — usually the first row), `stylesheet`, `script`, `png`/`jpeg`/`webp`, `font`.
- **Size** and **Time** — how big, how long.

Scroll the list. *This* is what "loading a page" actually is — on a big site, easily a couple hundred rows for one Enter keypress: one `document`, then everything the parser discovered it needed, cascading. The timing chart on the right (the "waterfall") even shows the cascade's shape — requests that had to wait for earlier ones to finish, because the browser couldn't know it needed them yet.

Click any single row and a detail pane opens: the full URL, the request method, the response headers — `Content-Type`, everything `curl -v` showed you, but for every one of the page's requests, browsable at leisure. Same machinery, better instrument.

One practical habit to install immediately: the Network panel is where "the page looks wrong" investigations *start*. Image missing? Find its row — is it red, is it a `404`, was it even requested? Styles not applying? Is the stylesheet's row there, did it come back `200`? The panel converts "something's broken, no idea what" into "request #14 failed, here's its path" — a named, specific fact.

---

## The habit: inspect first, then ask

> **You'll get stuck constantly in this unit — a style won't apply, an image won't show, a layout won't hold. What do you do in the first sixty seconds?**

You inspect. *Then* you ask.

This is the ask-good-questions discipline from day one, wearing web clothes. In Layer 1, the move was: read the error, check the `man` page, *then* bring a sharp question. Here, DevTools is your `man` page — and the sixty-second ritual is:

1. **Elements**: is the DOM what I intended? (Or did the forgiving parser build something else from my typo?)
2. **Network**: did everything load? Any non-200 on the resources I care about?
3. Element still selected: what do the styles in the sidebar say about it? (Chapter 5 teaches you to read that sidebar fully — but even now, it's visible.)

Sixty seconds of that transforms the question you bring to your mentor. "My image doesn't show" is a request for someone else to investigate. "The img node is in the DOM, but the Network panel shows its request 404ing, and the path looks right to me — here's the row" is a *good question*: it's specific, it shows your work, it's answerable in one glance, and — you'll find — about half the time you answer it yourself before finishing the sentence. Nobody expects you to know everything; showing up having *looked* is the whole game.

From this lesson forward, every chapter in this unit assumes DevTools is open next to your work. It's not a debugging tool you fetch when things break; it's the bench instrument that's simply always on.

---

## The mental model to keep

> **DevTools is a window into the browser's half of everything this chapter taught: Elements shows the living DOM (your local, editable copy — not the server's source), and Network shows every request/response conversation the page had.** Reload rebuilds the DOM from freshly-requested source, erasing local edits. And the working habit that makes you fast — and makes your questions good — is: *inspect first, then ask.*

---

## Exercises — show me

1. **(Q1)** Open DevTools on any real site. Show me the Elements and Network tabs, and point out where the device toolbar toggle is (just point — it's Chapter 8's business).
2. **(Q2)** On a real site, use right-click → Inspect on some specific element — a button, a headline. Show me the node highlighted in the tree, then name its **parent** and one **sibling**, reading straight from the panel.
3. **(Q3)** Edit a headline on a real news site to say something of your choosing, and show me the page. Then answer, while it's still on screen: did the server's copy change? Prove your answer with one keystroke — and explain what that keystroke did in terms of request, response, and DOM.
4. **(Q3)** Last lesson (exercise 5) you built a page with a deliberately broken tag and predicted what the Elements panel would show. Serve it, open Elements, and check your prediction: show me your typo in **View Source** and the parser's silent repair in the **DOM**, side by side.
5. **(Q4)** With the Network tab open, reload a real site. Tell me: how many requests did one page load fire? Show me the `document` row, one `stylesheet`, one image — and read me one row's status and type. Find the slowest request on the waterfall.
6. **(Q4)** Serve your `~/web` directory and load your broken-image page from last lesson with the Network tab open. Show me the failing request's row in DevTools **and** the matching line in the server's terminal log — same request, seen from both ends of the wire.
7. **(Q5)** Recite the sixty-second ritual from memory — the three inspect steps before you bring a question. Then turn "my image doesn't show" into a *good question*, the kind that includes what you already ruled out.
