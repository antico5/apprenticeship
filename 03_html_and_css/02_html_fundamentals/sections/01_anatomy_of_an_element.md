# Anatomy of an element — the one shape HTML repeats forever

*Part of Layer 3 — The Web's Materials · Chapter 2: HTML Fundamentals · reading time ~25–35 min · build every example in real files.*

In chapter 1 you served a directory with `python3 -m http.server`, watched the browser request a file, and inspected the result in DevTools: a page on screen, and behind it a **tree** of nodes — the DOM. That file was HTML, and someone else wrote it. From this section on, *you* write it.

Here's the good news that makes HTML learnable in an afternoon and masterable over a career: the entire language is **one repeating shape**. Learn the shape once — its parts, its attributes, the few elements that break the pattern, and how shapes nest inside each other — and every element you ever meet is just a new name on the same anatomy.

---

## Questions you'll be able to answer

Read with these in mind. By the end you should be able to answer each in your own words — and prove it in the exercises.

1. What are the parts of an HTML element, and which part does the visitor actually see?
2. How do you attach extra information to an element — and what's different about a **boolean** attribute?
3. Why do `<img>` and `<br>` have no closing tag, while `<p>` does?
4. How does nesting elements produce the DOM tree you saw in DevTools — and what do **parent**, **child**, and **sibling** mean?
5. Does capitalization matter in tag and attribute names? What's the professional convention?
6. The browser renders even broken HTML without a single complaint — so why does sloppy nesting still come back to bite you?

---

## The shape

> **You want the browser to show the text "Hello" as a paragraph. How do you *tell* it that?**

You wrap the text in an **element**:

```html
<p>Hello</p>
```

Three parts, always the same:

```
<p>          Hello           </p>
opening tag  content         closing tag
```

- The **opening tag**: the element's name inside angle brackets. The name says *what this thing is* — `p` for paragraph.
- The **content**: what the visitor actually sees (or more elements — we'll get there).
- The **closing tag**: same name, with a `/` before it. It marks where the element ends.

The tags themselves never appear on screen. They're instructions *to the browser*, not content *for the human*. Everything you learned about HTML being "just a text file" in chapter 1 holds: an element is nothing more than characters in a file that the browser knows how to interpret.

Swap the name and you get a different meaning, same shape: `<h1>My site</h1>` (a top-level heading), `<em>really</em>` (emphasized text). You'll meet dozens of names in this chapter and the next — but never a new shape.

---

## Attributes — extra information on the tag

> **A link needs to know *where it goes*. A picture needs to know *which file to show*. Where does that information live?**

Not in the content — in the opening tag, as **attributes**:

```html
<a href="https://developer.mozilla.org">the best HTML reference</a>
```

An attribute is a `name="value"` pair, written inside the opening tag, after the element name:

- Separated from the name (and from each other) by spaces.
- The value wrapped in **double quotes** — technically optional for simple values, but *always quote*; it's the professional convention, and it stops breaking the moment a value contains a space.
- Only on the *opening* tag. Never on the closing one.

Multiple attributes just line up:

```html
<a href="https://example.com" title="shown on hover">a link</a>
```

Some attributes break the `name="value"` pattern on purpose. A **boolean attribute** carries no value — its mere *presence* means "yes":

```html
<p hidden>You will not see this paragraph.</p>
```

`hidden` doesn't need `="true"`; being there is the whole message. Remove the word, and the paragraph shows again. You'll meet more of these soon (`disabled`, `required`, `checked` — all in the forms chapter). The rule: if it's a yes/no switch, presence is yes, absence is no.

---

## Elements with nothing inside

> **`<p>` wraps text. But what would a line break *wrap*? What content could an image tag possibly have?**

None — the image *is* the content; the break *is* the point. Elements like these are called **void elements**: they carry everything in their attributes and have no content, so they have **no closing tag at all**:

```html
<img src="cat.jpg" alt="a cat sleeping on a keyboard">
<br>
<input type="text">
<meta charset="utf-8">
```

Writing `</img>` isn't just unnecessary — it's invalid. The void elements you'll use constantly: `img`, `br`, `hr`, `input`, `meta`, `link`. It's a short, closed list; you don't decide which elements are void, the language does.

One thing you *will* see in the wild: a trailing slash, like `<br />` or `<img ... />`. Browsers simply ignore it in HTML. It's a style inherited from XML, and you'll meet it again as a *requirement* when you reach React later in the tower — for now, know that both spellings work and pick one (we write `<br>`, no slash).

---

## Nesting — where the tree comes from

> **In DevTools you saw the page as a tree, nodes inside nodes. You've only written flat lines so far. Where does the *tree* come from?**

From elements containing **other elements** as their content:

```html
<p>The deploy failed because of <em>one missing</em> variable.</p>
```

The `em` lives *inside* the `p`. Stack this a few levels and structure emerges:

```html
<blockquote>
  <p>Talk is cheap. <em>Show me the code.</em></p>
  <p>— Linus Torvalds</p>
</blockquote>
```

Which the browser turns into exactly this tree — the thing you've been looking at in the Elements panel all along:

```
blockquote
├── p
│   ├── "Talk is cheap. "
│   └── em
│       └── "Show me the code."
└── p
    └── "— Linus Torvalds"
```

This deserves a pause: **the DOM is not some separate mystery**. It is your nesting, parsed. Every time you indent an element inside another, you are hand-drawing a branch of that tree.

And trees come with family vocabulary you'll use for the rest of your career — CSS selectors, React components, and code review conversations all speak it:

- The `blockquote` is the **parent** of both `p` elements.
- Each `p` is a **child** of the `blockquote`; the `em` is a child of the first `p`.
- The two `p` elements are **siblings** — same parent, side by side.
- Walking further: the `em` is a **descendant** of the `blockquote`, and the `blockquote` is its **ancestor**.

One iron rule governs nesting: **last opened, first closed.** An element must close *inside* whatever contains it. `<p><em>text</em></p>` — correct. `<p><em>text</p></em>` — the `em` "leaks" out of its parent, and that's malformed. Hold that thought; it matters more than it looks, two sections of scrolling from here.

---

## Case — does `<P>` work?

> **You'll see `<P>` and `<IMG>` in old code. Is HTML case-sensitive?**

Tag and attribute names are case-insensitive: `<P>`, `<p>`, and `<HtMl>` all parse the same. But the professional convention is unanimous: **all lowercase, always**. It's easier to read, it's what every style guide and every teammate expects, and the browser agrees with the convention so hard that it lowercases names for you — write `<P>` in your file and DevTools will show you a `p`. (Attribute *values* are a different story — `src="Cat.JPG"` must match the actual filename, exactly as with paths in Layer 1. Linux filenames are case-sensitive; nothing about the browser changes that.)

---

## The forgiving parser — and why that's a trap

> **Delete a closing tag, mangle the nesting, reload — the page still renders, no error anywhere. If the browser doesn't care, why should you?**

This is one of the strangest design decisions you'll meet, so it's worth understanding rather than just obeying. The web was built so that a page written by an amateur in 1996 still displays today. Browsers therefore **never refuse to render HTML**. Whatever you feed them, they *repair*: close what you forgot to close, rearrange what you mis-nested, and silently build the best tree they can. Compare that to the shell in Layer 1, which stops dead at your first typo.

Sounds friendly. Here's the bite: **the browser renders its repaired tree, not your file.** Try it:

```html
<p><strong>bold and <em>bold-italic</strong> still italic?</em></p>
```

The `strong` closes before the `em` — mis-nested. The browser won't complain; it will quietly restructure. Now look at the two views you learned in chapter 1: **View Source** shows your file, exactly as you wrote it, mistakes included. The **Elements panel** shows the repaired tree the browser actually built. On a broken page, *they disagree* — and everything downstream operates on the repaired version: the CSS you'll write in chapter 5 targets it, the JavaScript you'll write in Layer 4 manipulates it. When the repair isn't what you assumed, styles land on the wrong elements and the symptom appears nowhere near the actual typo. You end up debugging the browser's guess.

So the discipline is: write it correctly *even though nothing forces you to*, and later in this chapter you'll meet the tool that checks your work mechanically (the validator, section 7). The forgiving parser is there to protect *visitors* from broken pages — not to lower the bar for *authors*.

---

## Your first hand-typed page

Time to type one, from the shell, like everything in this tower:

```
mkdir ~/web
cd ~/web
```

Create `first.html` in your editor with just this — deliberately *without* any of the surrounding ceremony you may have seen in other people's source:

```html
<h1>My first hand-written page</h1>
<p>This page was typed by hand by <strong>myUser</strong>, in a plain text editor.</p>
<p>It is just a <em>text file</em>. The browser does the rest.</p>
```

Serve it the chapter-1 way and open it:

```
python3 -m http.server
```

Then visit `http://localhost:8000/first.html`. It renders. Now open DevTools → Elements, and look closely: the browser shows your elements wrapped inside `html`, `head`, and `body` elements **you never wrote**. The forgiving parser fabricated a whole skeleton around your fragment.

That skeleton is not optional decoration — it's the real structure of every proper document, and writing it yourself (instead of letting the parser guess) is exactly what the next section is about.

---

## The mental model to keep

> **HTML is one shape, repeated and nested: a named tag, optional attributes on the opening tag, content between the tags — and content can be more elements, which is where the tree comes from.** The browser will render anything you feed it, silently repairing your mistakes — so the tree it works with is only guaranteed to be the tree *you meant* if you close every element, in reverse order of opening, every time.

---

## Exercises — show me

Do these in `~/web/`, in the terminal and your editor, and show me the results (live, or file + screenshot). Each maps to the questions at the top.

1. **(Q1)** Create `~/web/` and `first.html` as above, serve it with `python3 -m http.server`, and open it in the browser. Point at your file and name the three parts of one element out loud: opening tag, content, closing tag.
2. **(Q2)** Add to `first.html` a link to any site you like, with both an `href` and a `title` attribute. Hover to prove the `title` works. Then add the boolean attribute `hidden` to one paragraph, reload, and show me: gone from the page, still present in the Elements panel. Remove it again.
3. **(Q3)** Add a `<br>` inside a paragraph and an `<img src="nothing.png" alt="not a real image yet">` below it. Tell me in one sentence why neither takes a closing tag — and what would be wrong with writing `</br>`.
4. **(Q4)** Add the Torvalds `blockquote` example to your page. Then, on paper or out loud in front of the Elements panel: name the parent of the `em`, one ancestor that isn't its parent, and one pair of siblings.
5. **(Q5)** Change one tag in your file to UPPERCASE, reload, and show me what the Elements panel displays for it. Change it back — and tell me the convention we follow.
6. **(Q6)** Break the nesting on purpose: `<p><strong>bold and <em>both</strong> italic?</em></p>`. Reload, then show me **View Source** and the **Elements panel** side by side and point at where they disagree. Explain in one sentence why this kind of bug is nasty. Fix the nesting before moving on — this file stays clean.
