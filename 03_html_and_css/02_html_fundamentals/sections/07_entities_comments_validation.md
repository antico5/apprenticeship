# Entities, comments & validation — writing HTML like a professional

*Part of Layer 3 — The Web's Materials · Chapter 2: HTML Fundamentals · reading time ~25–35 min · build every example in real files.*

Your site works. This closing section is about the difference between *works* and *professional*: how to write the language's own special characters without confusing the parser (a debt owed since the `pre`/`code` section), how to annotate your source — and why those annotations are more public than beginners assume — and, most importantly, how to get your work **checked by a machine**. Remember section 1's uncomfortable truth: the browser never complains; it silently repairs. This section hands you the tool that *does* complain, precisely, with line numbers — and builds the habit of using it.

---

## Questions you'll be able to answer

1. How do you write comments in HTML — and why must a comment never contain anything private?
2. Why can't you just type `<p>` as *text* in a page — and what are entities like `&lt;`, `&amp;`, and `&nbsp;` for?
3. How do you validate an HTML file, and how do you read what the validator tells you?
4. What are the most common beginner errors, and what does each one break?
5. What does baseline professional hygiene look like in an HTML file?

---

## Comments — notes in the source, visible to the world

> **You want to leave a note for your future self — "this section is temporary until the blog exists" — without it rendering on the page. How?**

An HTML comment:

```html
<!-- TODO: replace this section when the blog pages exist -->
```

Everything between `<!--` and `-->` is ignored by the parser: never rendered, spanning as many lines as you like. Two honest uses: notes that explain *why* something is the way it is (the what should be obvious from good markup), and temporarily disabling a chunk of markup while you work — wrap it in a comment instead of deleting it, compare, decide. (Don't *ship* graveyards of commented-out markup, though — that's what version control is for, and the git thread of this apprenticeship exists precisely so you never keep dead code "just in case.")

Now the warning, and it's not theoretical: **"ignored by the parser" is not "hidden."** Chapter 1 taught you the two views — and a comment is right there in **View Source**, byte-for-byte, for every visitor who presses `Ctrl+U`. HTML comments travel with the file to every browser that requests it. Real incidents have leaked credentials, internal hostnames, and unflattering remarks about clients through HTML comments. The rule is absolute: **nothing in a comment that you wouldn't put on the page itself.** No secrets, no keys, no internal URLs, no "the client insisted on this color." When you reach the templating and build tools later in the tower, you'll meet comments that are stripped before shipping — *HTML* comments are not those.

---

## Entities — escaping the language's own characters

> **Section 3 left a debt: put `<p>` in a page — to *display* it, in a code example — and it vanishes. The parser ate it as markup. How do you show the language inside the language?**

This is a problem every language has: some characters *are the syntax*, so writing them *as content* needs an escape hatch. (You've met this before — quoting arguments with special characters in the shell.) In HTML, `<` starts a tag and `&` starts… well, the escape hatch itself. The hatch is called a **character entity**: `&name;` — ampersand, mnemonic name, semicolon — which the parser replaces with the literal character, no interpretation:

| You want | You write | Mnemonic |
|---|---|---|
| `<` | `&lt;` | *less than* |
| `>` | `&gt;` | *greater than* |
| `&` | `&amp;` | *ampersand* |
| `"` | `&quot;` | *quote* |
| non-breaking space | `&nbsp;` | *no-break space* |

So the code example that motivated all this:

```html
<pre><code>&lt;p&gt;Hello&lt;/p&gt;</code></pre>
```

renders as `<p>Hello</p>`, visibly, on the page. Notes on each:

- **`&lt;`** is the one that truly matters — `<` is what makes the parser think "tag coming." Strictly, `>` alone rarely confuses the parser, but escaping both is the professional habit: symmetric, and never wrong.
- **`&amp;`** is the subtle one: since `&` *begins* every entity, a bare `&` in text is the parser's cue to expect one. Browsers usually forgive `fish & chips` — the forgiving parser again — but the validator will flag it, and `&` inside URLs in attributes genuinely bites. Write `fish &amp; chips`.
- **`&quot;`** earns its keep inside attribute values, where a literal `"` would end the value early: `title="He said &quot;show me&quot;"`.
- **`&nbsp;`** is a space that refuses to line-break — legitimately used to keep units glued to numbers (`10&nbsp;km`, `Layer&nbsp;1`) so a line wrap never orphans them. Its famous abuse: chains of `&nbsp;&nbsp;&nbsp;` to fake indentation — the `<br><br>` sin wearing a different costume, and the same verdict applies: spacing is CSS's job.

What about `é`, `ñ`, `—`? Old HTML needed entities for all of them (`&eacute;`, `&ntilde;`, `&mdash;` — you'll see these in legacy source). You don't: your files are UTF-8 and declare it (section 2), so you just *type* the characters. In modern HTML, entities are for exactly one thing — characters that collide with the syntax — plus `&nbsp;`, which has no typeable form.

---

## The validator — the complaint the browser never gives you

> **The browser repairs your mistakes silently. Your eyes skim over your own typos. What actually *checks* your HTML?**

The W3C validator, at **`validator.w3.org`** — the standards body's official checker. Feed it a page and it compares your markup against the actual rules and reports every violation *with line and column numbers*. It's the missing error console for HTML, and using it is a habit, not an event.

Your pages live on `localhost`, which the validator's servers can't reach (same reason chat apps couldn't unfurl you — think back to section 6). So use the other two inputs: **Validate by File Upload**, or **Validate by Direct Input** (paste the source). Ten seconds either way.

Reading the report is a skill of its own, and it transfers directly to every compiler and linter in your future:

- **Errors** are rule violations — fix them all. **Warnings** are advice — read, understand, usually heed.
- Every message carries a **line:column** pointer and an extract. Go to the line, but read the message *carefully* — validator prose is precise and slightly formal ("Unclosed element `p`", "Stray end tag `div`", "Duplicate ID `top`"). Learning to decode terse, exact error messages is half of professional debugging.
- **Errors cascade.** One unclosed tag early can spawn a dozen downstream complaints from a validator that's now confused about structure. Discipline: **fix the first error, revalidate, repeat.** Don't chase error #9 — it often evaporates when error #1 dies. (Burn this into muscle memory now; it's exactly how you'll read compiler output in Layer 4 and beyond.)

When does a professional validate? While learning: constantly — it's your feedback loop. In practice: when a layout misbehaves inexplicably (malformed markup makes CSS land on the browser's *repaired* tree — section 1's trap, now with a diagnostic tool), and before showing work. From today, "done" for an HTML file means **validates clean**.

---

## The classic beginner errors — know them before you make them

The validator will catch all of these; knowing them by name means you'll soon stop writing them at all:

1. **Unclosed elements** — the missing `</div>`, `</a>`, `</li>`. The browser guesses where you meant to close it, and its guess reshapes the tree; CSS applied to that tree then styles the wrong things, far from the typo. (A few elements like `li` and `p` are *allowed* implicit closing by the spec — but "the spec permits it" and "your teammates enjoy parsing it" are different bars. We close everything.)
2. **Mis-nesting** — `<strong><em>…</strong></em>`, section 1's demo. Last opened, first closed, always.
3. **Duplicate `id`s** — an `id` must be unique in the page. Duplicates break fragment links silently (the browser jumps to the *first* match, every time), and will corrupt label wiring in forms (chapter 4) and element lookup in JavaScript (Layer 4). The validator flags them; the browser never will.
4. **Stray end tags** — a `</div>` with no opening partner, usually the fossil of a half-finished edit. Harmless-looking, tree-warping.
5. **Unquoted attribute values** — works until the value grows a space (`title=my notes` — now `notes` parses as a lone boolean attribute), which is why the convention is *always quote* rather than *quote when needed*.
6. **Missing `alt`** — valid-HTML-wise an error on `img`, and you know from section 5 it's an accessibility failure too. The validator is, quietly, your first accessibility checker.

---

## Hygiene — the habits that make your source trustworthy

Everything this chapter has asked of you, gathered as one checklist — this is what "professionally written HTML" means at your rung, and it's the standard your work is reviewed against from here on:

- **Lowercase** element and attribute names, always.
- **Double-quoted** attribute values, always.
- **Every element closed**, in reverse order of opening — including the optional ones.
- **2-space indentation** that mirrors the tree; blank lines between logical blocks; inline elements in the text flow.
- **Meaning over looks** — heading levels by outline, `em`/`strong` over `i`/`b`, no `<br>` spacing, no `&nbsp;` indentation.
- **Every `img` has `alt`**; every page has the full head (charset, viewport, title, description, favicon, stylesheet).
- **Validates clean** before you call it done.

None of this is for the browser — the forgiving parser would swallow the sloppy version too. It's for the *humans*: the reviewer, the teammate, you in six months. Code is read far more often than it's written, and at a studio, your source *is* your professional appearance. A client's technical reviewer who opens your files sees either care or carelessness in the first screenful.

---

## The mental model to keep

> **The browser tells you nothing; the validator tells you everything — so the professional loop is: write by meaning, escape the syntax characters (`&lt;` `&gt;` `&amp;` — plus `&quot;` in attributes and `&nbsp;` to glue), comment as if the whole world reads your source (it can), and validate before calling anything done.** Fix the first error first; the rest often follow it out.

---

## Exercises — show me

The chapter closes by bringing the whole site up to professional standard.

1. **(Q1)** Add one honest comment to `index.html` (a real TODO for a future section). Then prove the warning: open the page in the browser and show me the comment in **View Source**. In one sentence: what may never go in an HTML comment, and why?
2. **(Q2)** Pay section 3's debt: in your "commands I use daily" section of `about.html`, add an HTML example — a `pre><code` block that visibly displays `<p>Hello</p>` (source and rendered page side by side, so I can see `&lt;` doing its work). Add one sentence of prose containing a properly escaped ampersand.
3. **(Q2)** Show me one legitimate `&nbsp;` in your site (a number-unit pair that shouldn't wrap) — and tell me what the *abuse* of `&nbsp;` looks like and where that job actually belongs.
4. **(Q3)** Take this deliberately broken fragment, drop it into a scratch page around your skeleton, and run it through `validator.w3.org` (File Upload or Direct Input — and tell me why validate-by-URL can't work for you):

   ```html
   <h2 id="top">Notes<h2>
   <p>Fish & chips are <strong><em>great</strong></em>
   <ul>
     <li>one thing
     <li id="top">another
   </ul>
   <img src="images/desk.jpg">
   ```

   Fix it **one error at a time, revalidating after each fix**, until it's green. Keep notes: which reported errors disappeared without you touching them, and which first-error caused them?
5. **(Q4)** From memory: name four classic beginner errors and, for each, one concrete thing it breaks (not "it's invalid" — what actually goes wrong).
6. **(Q3, Q5)** The finale: validate **every page** of your site — `index.html`, `about.html`, `notes/setup.html`, and anything else in `~/web/` — and fix until all are clean. Then walk me through one page against the hygiene checklist, item by item. This is the bar every HTML file you write from now on has to clear — and the site you're holding is the one chapter 3 starts from.
