# The document skeleton — the frame every real page hangs on

*Part of Layer 3 — The Web's Materials · Chapter 2: HTML Fundamentals · reading time ~20–30 min · build every example in real files.*

At the end of the last section you caught the browser red-handed: you served a bare fragment, and DevTools showed `html`, `head`, and `body` elements you never typed. The parser guessed a skeleton for you. Guessing is for emergencies. A professional page *declares* its skeleton — and the whole thing is five lines you'll memorize by the end of this section, plus two lines whose absence causes bugs so strange they look like haunted hardware: garbled characters and a browser deliberately imitating its own ancient bugs.

---

## Questions you'll be able to answer

1. What is `<!DOCTYPE html>`, and what does the browser do differently without it?
2. What are the jobs of `html`, `head`, and `body` — and how do you decide what goes where?
3. What does `<title>` control?
4. What is a character **encoding**, and why do characters like `ñ` or `—` turn to garbage without `<meta charset="utf-8">`?
5. What is the `lang` attribute for, and who benefits from it?
6. Can you type the minimal valid document from memory?
7. How do we indent and format HTML so a teammate can read it?

---

## The skeleton, whole

Here it is — the minimal valid document. Everything else in this unit hangs off this frame:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>My page</title>
  </head>
  <body>
  </body>
</html>
```

By the end of this section you'll understand every line, and by the exercises you'll type it from memory. That's not busywork: you will start every from-scratch page for the rest of this unit (and the capstone) with these keystrokes, and later tools that generate it for you (your editor can, frameworks do) should feel like *relief from typing*, never like magic you couldn't reproduce.

Now, line by line — each one exists because of a real problem.

---

## `<!DOCTYPE html>` — the "render this properly" switch

> **The first line isn't even an element — no closing tag, not in the DOM tree. What is it?**

It's a declaration to the browser, and it exists for a historical reason worth one paragraph. In the 1990s, browsers disagreed wildly about how to render pages — each had its own bugs, and millions of pages were written *depending on* those bugs. When real standards finally arrived, browsers faced a dilemma: follow the standard and break the old web, or stay bug-compatible and freeze progress. Their answer was to do both, behind a switch. A page that declares a modern doctype gets **standards mode** — the rules as written. A page without one gets **quirks mode**: the browser deliberately *emulates its own ancient bugs* (different box sizing, different height handling — things that will matter a lot in chapter 6) on the assumption it's rendering a page from 1998.

You never want quirks mode. And the switch is cheap: the modern doctype is just `<!DOCTYPE html>` — fifteen characters, first line, before everything, no exceptions. (Old pages had monstrous multi-line doctypes; you'll see them in legacy source. Ours is short precisely because the standards people learned their lesson.) It's conventionally written with `DOCTYPE` in caps — one of the few uppercase things in HTML.

---

## `html`, `head`, `body` — one wrapper, two halves

> **A page carries two kinds of information: things the visitor reads, and things *about the page* that no visitor ever sees. Where does each kind live?**

That split *is* the skeleton:

- **`<html>`** is the root element — the single trunk of the tree, wrapping everything. Every other element is its descendant. (In DOM terms from chapter 1: this is the top node.)
- **`<head>`** holds information **about** the page — metadata, addressed to machines: the browser, search engines, chat apps unfurling your link. Nothing here renders in the page area. The tab title, the character encoding, and later the stylesheet link and social-card data all live here. The head is important enough to get its own section (section 6).
- **`<body>`** holds everything **in** the page — the content, addressed to humans. Every heading, paragraph, link, and image you'll ever write goes here.

The sorting rule when you're unsure: *would a visitor read it on the page?* Body. *Is it information about the page for some machine?* Head.

`<title>` is the head's one mandatory tenant. It's the text on the browser tab — and quite a bit more: it names your bookmarks, your history entries, and it's usually the blue headline in search results. A page with `<title>Untitled</title>` looks broken in all four places at once. Write a real one, every time.

---

## `<meta charset="utf-8">` — the line that keeps text from rotting

> **You write `mañana` in your file. The browser shows `maÃ±ana`. Nothing else changed. What happened?**

Back to Layer 1: a file is **bytes**, nothing else. "Plain text" is an interpretation — an **encoding** is the agreed table that maps bytes to characters. For plain English, virtually every table agrees (one byte per letter, the old ASCII arrangement), which is why the problem hides until your first `ñ`, `é`, `€`, or `—`. Those characters live *outside* the old one-byte table, and different encodings represent them with different byte sequences.

Your editor saves files in **UTF-8** — today's universal encoding, capable of every character of every language (this is almost certainly what "plain text" has meant on every Linux system you've touched). In UTF-8, `ñ` is *two* bytes. Now the browser downloads your file and faces a question: *which table do I read these bytes with?* If nothing tells it, it guesses — and if it guesses an old one-byte encoding, it reads your two bytes of `ñ` as two separate characters: `Ã±`. That's the garbage, and it has a name — *mojibake*. Nothing "corrupted" the file; the bytes are perfect. The *interpretation* is wrong.

`<meta charset="utf-8">` removes the guess: "read this file as UTF-8." That's the whole job of the line, and it's why it must appear **early in the head** — the browser needs the answer before it decodes the rest of the file. Every page, always, no exceptions. (When your browser shows the garbage in the exercise below — or *doesn't*, because it guessed luckily — remember: never rely on the guess.)

---

## `lang` — telling machines what language they're reading

> **Software reads your page aloud, spellchecks it, translates it, indexes it. How does it know what language it's dealing with?**

You tell it, on the root element: `<html lang="en">` — or `lang="es"` for a Spanish page. Three consumers benefit immediately:

- **Screen readers** switch pronunciation engines based on it. An English page read with Spanish pronunciation rules is close to unintelligible — this attribute is a genuine accessibility feature, your first of many in this unit (chapter 3 goes deep).
- **Browsers** use it for spellchecking (in editable areas), for choosing hyphenation rules, and to decide when to offer translation.
- **Search engines** use it to serve your page to the right audience.

One attribute, three wins, zero cost. All the material we write uses `lang="en"` because our pages are in English — the value describes the page's *content* language, not your nationality.

---

## Formatting — indentation as a professional courtesy

> **The browser collapses and repairs whatever you feed it — it plainly doesn't care how your file looks. So who is the formatting for?**

Humans. Your teammate reviewing your work, and you, three weeks from now. HTML's nesting *is* its structure, so the file should make nesting visible at a glance. Our conventions — hold them from day one and they become automatic:

- **Indent one level (2 spaces) per nesting level.** Children sit one step right of their parent; siblings align. Your file's indentation should look like the Elements panel's tree.
- **Structural elements get their own lines** — `head`, `body`, headings, paragraphs, list items. Small inline elements (`em`, `strong`, `a`) stay inside the text flow; nobody wants a line break mid-sentence.
- **Blank lines between logical blocks**, exactly like paragraphs in prose.
- **Lowercase names, double-quoted attributes** — from section 1, now habit.

Misleading indentation is worse than none: a file whose visual tree lies about the actual nesting is a trap for the next reader. When in doubt, make the file look like the tree it builds.

---

## The mental model to keep

> **Every document is one declaration and one tree: `<!DOCTYPE html>` flips the browser into standards mode, then `html` wraps two halves — `head`, information *about* the page for machines; `body`, content *in* the page for humans.** Two head lines protect you from silent weirdness: `charset` fixes how your bytes become characters, `title` names your page everywhere the page is mentioned — and `lang` on the root tells every reading machine what language it's holding.

From here on, every file you create starts as this skeleton, typed cold.

---

## Exercises — show me

All in `~/web/`, served with `python3 -m http.server`.

1. **(Q6)** Close this document. Type the minimal valid skeleton from memory into a scratch file. Compare against the real thing, note what you missed, delete the file, and do it again — until it comes out perfect twice in a row. Show me the final cold-typed version.
2. **(Q1)** In one or two sentences of your own: what is quirks mode, and why does a fifteen-character first line exist at all?
3. **(Q4)** Create `encoding-test.html` with a full skeleton **minus** the `meta charset` line, and a paragraph containing `mañana — café — ¿qué tal?`. Serve it, load it, and show me what renders. Add the charset line, reload, show me again. (If your browser guessed right and it looked fine both times — tell me why "it happened to work" is not the same as "it's correct".) Delete the file afterwards.
4. **(Q2, Q3)** Rebuild `first.html` from section 1 as a proper document: full skeleton, real `<title>`, your existing content moved into the `body`. Show me the tab, and confirm the Elements panel now matches your file instead of showing a fabricated skeleton.
5. **(Q2)** Create the real start of your site: `~/web/index.html` with the full skeleton, title `myUser — home`, an `h1` welcoming visitors, and one paragraph about what this site is (your training site — it will grow for the rest of the unit). Recall from chapter 1 why `index.html` specifically is what `http://localhost:8000/` serves with no filename.
6. **(Q5)** Point at the `lang` attribute in your file and name two concrete things that read it and what they do with it.
7. **(Q7)** Deliberately mis-indent `index.html` (flatten everything to column 0), show it to me, and say out loud who suffers and who doesn't. Then fix it: 2-space indentation matching the tree, blank lines between blocks. This file stays clean from now on.
