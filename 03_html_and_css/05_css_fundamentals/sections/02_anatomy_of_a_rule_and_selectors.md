# Anatomy of a rule, and selectors — pointing at exactly what you mean

*Part of Layer 3 — The Web's Materials · Chapter 5: CSS Fundamentals · reading time ~25–35 min · build every example in real files.*

Your stylesheet exists and your site has color. But so far every rule you've written selects by element type — *all* headings, *all* links, the *whole* body. That's a shotgun. Real styling needs a scalpel: *this* button should be red but *that* one shouldn't; the intro paragraph is bigger than the rest; email inputs get a different border than text inputs. Same element type, different looks — element selectors can't say that.

This section gives you the precise grammar of a rule and the core toolbox for pointing at exactly the elements you mean. It's also where a decision you made back in chapter 3 pays off: you've been putting `class` attributes on elements and naming them by meaning. Now you find out what those names were *for*.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What are the named parts of a CSS rule — selector, declaration, property, value, block — and what breaks if you drop a semicolon or a brace?
2. What do the five core selectors target: `h1`, `.card`, `#site-nav`, `*`, and `[type="email"]`?
3. How do you give the same declarations to several selectors without copy-pasting?
4. Why is the class selector the workhorse of professional CSS — and why is styling by `#id` usually avoided even though it works?
5. How do multiple classes on one element work, and why is that a feature and not a hack?
6. What are the rules for valid class names, and does case matter?
7. Modern CSS lets you nest rules inside rules with `&` — how do you *read* a nested rule, and why do this unit's stylesheets stay flat anyway?

---

## The rule, dissected

> **You've been writing rules by imitation. What exactly are the parts, and what are they called?**

You need the names — not for pedantry, but because every error message, every doc, and every conversation with me will use them.

```css
h1 {
  color: darkblue;
  font-size: 32px;
}
```

- **`h1`** is the **selector** — *which* elements this rule touches.
- Everything between `{` and `}` is the **declaration block**.
- **`color: darkblue;`** is one **declaration**: a **property** (`color`), a colon, a **value** (`darkblue`), a semicolon.
- The whole thing — selector plus block — is a **rule** (or "ruleset").

A stylesheet is nothing more than a list of rules, top to bottom. That's the entire file format.

Two syntax habits to build now, because CSS fails *quietly*:

- **Every declaration ends with a semicolon.** Technically the last one before `}` can omit it; never do. The day you add a declaration below it, the missing semicolon merges two declarations into garbage — and CSS doesn't throw an error, it just *ignores what it can't parse* and moves on. Your rule silently half-works.
- **Braces must balance.** One missing `}` and the browser can misread everything after it — sometimes the rest of the file. If "everything below line 40 stopped working," count your braces at line 40.

This forgiving-to-a-fault behavior is the same deal HTML gave you: no crashes, no error dialogs, just quiet skipping. The discipline is the same too — write it cleanly, and when something's ignored, suspect a typo *before* suspecting the universe. (DevTools will help you catch these; that's [section 6](./06_devtools_for_css.md).)

---

## The core selector set

> **"All `h1`s" is easy. How do you say "only these two paragraphs" or "every email field"?**

Five selector forms cover the overwhelming majority of the CSS you'll read and write.

**Element selector** — the one you know. Matches every element of that type:

```css
p { line-height: 1.6; }
```

Right for *site-wide defaults*: base text style on `body`, one look for all links. Wrong the moment two elements of the same type need different looks.

**Class selector** — a dot plus a class name. Matches every element carrying that class, *whatever its type*:

```css
.highlight { background: yellow; }
```

```html
<p class="highlight">This paragraph is marked.</p>
<li class="highlight">So is this list item.</li>
```

This is the connection chapters in the making: `class` (chapter 3) was "a label you attach to elements so they can be found later." *This is later.* You mark the elements in HTML, you style the mark in CSS. Any element, any number of them, opt-in by you.

**Id selector** — a hash plus an id. Matches the single element with that id:

```css
#site-nav { background: darkslategray; }
```

It works — and we'll see in a moment why you'll rarely want it.

**Universal selector** — `*` matches *everything*:

```css
* { box-sizing: border-box; }
```

Blunt by design. You'll use it rarely and deliberately — mostly in "reset" rules that level the field before your real styles (that exact `box-sizing` line will make sense in the next chapter — park it).

**Attribute selector** — square brackets matching elements by their attributes. Remember chapter 4, where one `<input>` element became a dozen different controls purely through its `type` attribute? Element selectors are helpless there — `input` matches all of them. Attribute selectors restore precision:

```css
[type="email"] { border-color: steelblue; }
input[required] { border-left: 3px solid crimson; }
```

The first matches any element whose `type` attribute equals `email`; the second, any `input` that *has* a `required` attribute at all (no value needed). Forms are where you'll use these constantly.

One more piece of grammar — **grouping**. Same declarations for several selectors? Commas, not copy-paste:

```css
h1, h2, h3 {
  font-family: Georgia, serif;
  color: darkslategray;
}
```

One rule, three selectors, zero duplication. When the heading font changes, it changes in one place — the same one-edit-everywhere logic that made the external stylesheet win.

---

## The workhorse decision: class, almost always

> **Both `.card` and `#sidebar` let you target precisely. Professional stylesheets are full of classes and nearly empty of id selectors. Why?**

Line up what each gives you:

| | `.class` | `#id` |
|---|---|---|
| How many elements can carry it? | any number | exactly one per page |
| Reusable across pages? | yes | one element per page, by contract |
| Selector strength in conflicts | moderate | very high |

The reuse row is the obvious half. Styles are *categories* — "this is what a card looks like," "this is what a warning looks like." Categories have members, plural. An id selector styles a category of exactly one; write `#main-card { ... }` today and the day you need a second card, the style can't come with it. The class costs you nothing extra today and scales tomorrow.

The strength row is the subtle half, and the real reason professionals avoid id *selectors*: `#id` doesn't just match narrowly, it **wins conflicts far too hard**. When two rules disagree, the browser weighs the selectors — and an id outweighs any pile of classes. Style something by id and later rules that *should* adjust it mysteriously don't, until you escalate. The full mechanics are [section 4's](./04_cascade_specificity_inheritance.md) whole story; for now, take the practical rule:

> **Style with classes. Ids are for *identifying* — fragment links (`#contact` from chapter 2), form `label for="..."` wiring (chapter 4), and JavaScript later — not for styling.**

The id attribute keeps earning its keep everywhere else. It just doesn't belong after a `#` in your stylesheet.

And classes have one more trick that seals the win — **an element can carry several**:

```html
<button class="btn btn-danger">Delete account</button>
```

```css
.btn        { padding: 8px 16px; font-size: 16px; }
.btn-danger { background: crimson; color: white; }
```

`.btn` holds what all buttons share; `.btn-danger` adds only what makes this one dangerous. Composition instead of repetition: three button variants aren't three full copies of the styling, they're one base plus three thin toppers. This compose-small-classes move is a *huge* idea — it's the seed of every CSS architecture you'll meet, and (much later) the entire premise of Tailwind. Plant it now.

Chapter 3's naming rule carries over whole: **name by meaning, not appearance.** `.warning`, not `.red-text` — because the day warnings become orange, `.red-text { color: orange; }` is an absurdity you have to live with or rename everywhere.

---

## Names, case, and reading without fear

> **What's a legal class name — and is `.Card` the same as `.card`?**

The practical rules:

- Use letters, digits, hyphens, underscores. Don't start with a digit. **No spaces** — a space in a `class` attribute *separates* classes (that's exactly how `class="btn btn-danger"` works).
- **Class and id names are case-sensitive**: `.Card` and `.card` are different selectors, and a mismatch between your HTML and CSS fails *silently* — the rule simply matches nothing. Pick one convention and never think about it again: **all-lowercase, hyphen-separated** (`.site-nav`, `.btn-danger`). That's the dominant CSS convention.
- Property names and values are mostly case-insensitive (`COLOR: DARKBLUE` works) — but nobody writes that. Lowercase everything.

Last thing: open a real stylesheet — yours, or hit *View Page Source* on a live site and click into its `.css` file — and *read* it. You now have every piece: it's a list of rules; each selector is an element, a `.class`, a `#id`, a `[attribute]`, or a comma-group of them; each block is property–value pairs. There are more selector forms coming next section, but no different *kind* of thing. A thousand-line stylesheet is this section, a thousand times. Read top to bottom without fear.

---

## Rules inside rules: nesting

> **Open a stylesheet written in the last couple of years and you'll hit something this section hasn't shown: rules *inside* rules. What is that?**

Modern CSS (native in every major browser since ~2024) allows **nesting** — a rule's declaration block can contain further rules, with `&` standing for "the selector I'm nested inside":

```css
.card {
  border: 1px solid gainsboro;

  .card-title {
    font-size: 20px;
  }

  &:hover {
    border-color: steelblue;
  }
}
```

Unfolded, that's exactly three flat rules: `.card { ... }`, `.card .card-title { ... }`, and `.card:hover { ... }`. Nothing new is happening in the matching — **nested selectors still resolve to ordinary selectors** like the ones you already know. Why it exists: everything about the card lives in one place instead of scattered down the file, and you stop re-typing `.card` at the front of every related rule. Locality and less repetition. (The unfolded forms use pieces from the *next* section — the space between `.card` and `.card-title`, the `:hover` — so for now, just see the shape.)

For you, the *reading* skill matters more than the writing habit: real stylesheets are full of this, so learn to unfold nesting in your head back into flat rules. This unit's materials stay deliberately flat — while you're learning how rules find elements and fight each other, every selector spelled out in full keeps that machinery visible instead of folded into indentation. When nesting helps organization and when it hurts is a [chapter 9](../../09_styling_and_polish/index.md) conversation.

---

## The mental model to keep

> **A stylesheet is a list of rules; each rule is a selector plus declarations; and the selector is the skill.** Element selectors set site-wide defaults, attribute selectors handle forms, `*` is for rare resets — and the class selector does everything else. You mark meaning onto elements with well-named classes in HTML, you style those marks in CSS, and you compose several small classes rather than duplicating big ones. Ids identify; classes style.

Next section, selectors learn about *relationships* — "links inside the nav," "every other table row" — and about *state* — what a button looks like under the cursor.

---

## Exercises — show me

Keep growing `~/web/css/styles.css`. Show me the stylesheet and the pages side by side.

1. **(Q1)** In `styles.css`, deliberately delete a semicolon between two declarations in one rule. Reload, and show me what the browser did with those two declarations. Fix it, then tell me why CSS's silence here is more dangerous than a loud error.
2. **(Q3)** Find styling that's duplicated across your heading rules (or create some), and collapse it into one grouped rule with commas. Same look, fewer lines — show me the diff.
3. **(Q2, Q4)** Your site's pages share repeated things — cards, notes, project entries, whatever you built. Pick one category, give every member a meaningfully named class in the HTML, and style it in the stylesheet. Then tell me: why a class and not an id? Why not an element selector?
4. **(Q5)** Build the button pattern: a `.btn` base class plus two modifiers (e.g. `.btn-primary`, `.btn-danger`) with real visual differences. Put at least three buttons using different combinations on a page. Show me that editing `.btn` alone changes all of them at once.
5. **(Q2)** In your form from chapter 4: using **attribute selectors only** (no new classes), give email inputs one border color and all `required` fields a visible left border. Show me the two selectors and the form.
6. **(Q6)** Add a class in your HTML as `class="Highlight"` but write the CSS as `.highlight`. Reload — show me what happens, and how long it takes you to spot. Fix it, then state your naming convention in one sentence.
7. **(Q7)** Take the nested `.card` example from this section (or write your own), unfold it *by hand* into flat rules, and show me in the browser that both versions render identically. One sentence: why do our stylesheets stay flat for now?
