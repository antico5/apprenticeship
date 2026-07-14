# Strings & template literals — working with text

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 2: Values & types · reading time ~20–35 min · run every example.*

You've already put text on the page with HTML. This section is about *manipulating* it in code: stitching a first and last name together, pulling the domain out of an email, trimming the stray spaces off a form field, checking whether an input even *looks* like a phone number, slicing a URL slug out of a title. That's the daily work of strings, and it's a huge fraction of what any real app does — data arrives as text and leaves as text.

JavaScript gives you three ways to quote a string, a couple dozen methods (you'll live on about ten), one modern feature that finally made string-building pleasant — **template literals** — and, for the "does this text match a pattern?" jobs, a first taste of **regular expressions**. We'll keep regex short and practical: enough to be useful today, with an honest sign pointing at the deeper study for the day you need it.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What are the three ways to quote a string, and when do you escape a character vs. just switch quotes?
2. Strings are immutable — so what does a method like `slice` or `replace` actually give you back?
3. Which handful of string methods cover most of the work?
4. What do template literals give you that `+` concatenation doesn't?
5. What's the minimum regex — `test`, `match`, and a few patterns — to validate and extract text?

---

## Three quotes, and escaping

A string literal comes in three wrappers:

```js
'single quotes'
"double quotes"
`backticks`
```

Single and double quotes are **identical** in meaning — pick one and be consistent (the project's formatter, Prettier, will pick for you and enforce it later in the training, so don't agonize about it now). Backticks are the special one — *template literals* — and get their own heading below.

The reason both `'` and `"` exist is convenience with the *other* quote: a string wrapped in one kind can freely contain the other.

```js
"It's a trap"       // an apostrophe is fine inside double quotes
'She said "hi"'     // double quotes are fine inside single
```

When the string must contain its *own* wrapper character, you **escape** it with a backslash — or, better, just switch to the other wrapper:

```js
'It\'s here'    // escaped: works, but noisy
"It's here"     // switch quotes: cleaner
```

The backslash begins an **escape sequence**, and a few matter beyond quotes:

- `\n` — a newline
- `\t` — a tab
- `\\` — a literal backslash (you need it *because* `\` is the escape character itself)

```js
console.log("line one\nline two");   // prints across two lines
```

## Immutable: methods return *new* strings

Here's the one fact that explains every string method's behavior. Strings are **primitives** ([section 1](./01_the_types.md)), and primitives are **immutable** — you cannot change a string in place. Try to overwrite a single character and JavaScript simply ignores you:

```js
const s = "hello";
s[0] = "H";
s;             // still "hello" — the assignment did nothing
```

So what do `toUpperCase()`, `slice()`, and `replace()` actually do? They **return a brand-new string** and leave the original untouched. Which means the number-one beginner bug with strings is *forgetting to capture the return value*:

```js
let name = "  ada  ";
name.trim();          // returns "ada" — and throws it away
name;                 // still "  ada  "
name = name.trim();   // THIS is what you meant
name;                 // "ada"
```

Burn this in: **a string method is a request for a new value, not an edit.** Every method below obeys it.

## The methods you'll actually use

`.length` first — and note it's a **property, not a method**, so no parentheses:

```js
"hello".length      // 5
```

Reading pieces out:

```js
"hello"[0]          // "h"    index access, 0-based
"hello".at(-1)      // "o"    .at() understands negative "from the end"
"hello".slice(1, 4) // "ell"  from index 1 up to (not including) 4
"hello".slice(-2)   // "lo"   negative indices count from the end
```

Searching:

```js
"hello".includes("ell")   // true    the readable "is it in there?"
"hello".startsWith("he")  // true
"hello".endsWith("lo")    // true
"hello".indexOf("l")      // 2       position, or -1 if absent
```

Prefer `includes` for a yes/no; use `indexOf` only when you actually need the *position*.

Transforming (each returns a new string, remember):

```js
"Ada".toUpperCase()          // "ADA"
"Ada".toLowerCase()          // "ada"
"  hi  ".trim()              // "hi"      strips leading/trailing whitespace
"a-b-a".replace("a", "x")    // "x-b-a"   FIRST match only
"a-b-a".replaceAll("a", "x") // "x-b-x"   every match
"7".padStart(2, "0")         // "07"      the clean way to zero-pad
```

`trim()` is the reflex first move on any user input. And splitting/joining is the pair that bridges strings and arrays:

```js
"a,b,c".split(",")        // ["a", "b", "c"]   string → array
["a", "b", "c"].join("-") // "a-b-c"           array → string (the inverse)
```

A quick worked example — pull the domain from an email, then normalize a messy name:

```js
const email = "Ada.Lovelace@Example.COM";
const domain = email.split("@")[1].toLowerCase();   // "example.com"

const raw = "  ada   lovelace  ";
const clean = raw.trim().split(/\s+/).join(" ");    // "ada lovelace"
```

That second line quietly used a regex — `/\s+/` — which is exactly where we're headed, two headings down.

## Template literals: the end of `+` soup

> **Build the sentence `Hello, NAME! You have COUNT new messages.` with `+`. Count the quotes and the pluses. There has to be a better way.**

```js
const bad = "Hello, " + myUser + "! You have " + count + " new messages.";
```

The backtick string — a **template literal** — replaces that with `${...}` **interpolation**:

```js
const greeting = `Hello, ${myUser}! You have ${count} new messages.`;
```

Inside `${ }` you can put *any expression*, not just a bare variable — arithmetic, a method call, a ternary:

```js
`Total: $${(cents / 100).toFixed(2)}`
`You have ${count} message${count === 1 ? "" : "s"}.`
```

And backticks span **multiple lines** literally — no `\n` needed; the line breaks in your source *are* line breaks in the string:

```js
const note = `Dear ${myUser},
  Thanks for signing up.
  — The team`;
```

Template literals are the default way to build strings in modern JavaScript. Once you have them, you'll reach for `+` on strings almost never. (There's an advanced form, *tagged* templates, where a function processes the pieces — you'll spot it in libraries; it's not something you need to write yet.)

## A practical first look at regular expressions

> **A form field should hold a 4-digit PIN. How do you check that a string is *exactly* four digits — not `"12"`, not `"12ab"`, not `"12345"` — without hand-writing a loop over every character?**

A **regular expression** (regex) is a tiny pattern language for text: you describe the *shape* a string should have, and the engine checks it or extracts the matching part. You write one between slashes, with optional **flags** after: `/pattern/flags`.

**This is a practical taste, not a regex course** — regex is a real sub-skill with genuine depth. The goal here is the 20% you'll use constantly, plus knowing where to go deeper: MDN's regex guide reads well, and the interactive site **regexr.com** is the fastest way to learn by poking at a live pattern.

Two methods do most of the everyday work:

- **`pattern.test(str)`** → `true` / `false` — "does the string match?" The validation workhorse.
- **`str.match(pattern)`** → the matched text (or `null` when nothing matches) — the extraction workhorse.

The pattern pieces worth knowing today:

- `\d` a digit, `\w` a word character (letter/digit/underscore), `\s` whitespace
- `.` any single character
- `[a-z]` a character *class* — any one character in the set; `[^…]` negates it
- `+` one-or-more, `*` zero-or-more, `?` optional, `{4}` exactly four
- `^` start of string, `$` end of string — the *anchors* that force a *whole-string* match
- flags after the closing slash: `i` case-insensitive, `g` global (match/replace *every* occurrence)

Now the PIN, plus three more everyday patterns:

```js
/^\d{4}$/.test("1234")    // true   anchored: exactly four digits, nothing else
/^\d{4}$/.test("12ab")    // false
/^\d{4}$/.test("12345")   // false  — the ^…$ is what rejects the extra digit

"Order #4821 shipped".match(/\d+/)      // ["4821", …]  the first run of digits
"a, b ,c ,  d".split(/\s*,\s*/)         // ["a", "b", "c", "d"]  split on messy commas
"too    many     spaces".replace(/\s+/g, " ")   // "too many spaces"  the g flag hits all
```

One honest caution, because everyone tries it: **do not try to fully validate an email address with regex.** A rough sanity check is fine —

```js
/^\S+@\S+\.\S+$/.test(email)   // "has an @, has a dot, no spaces" — a decent first filter
```

— but "is this a *real, deliverable* email?" is not a regex question. The truly correct pattern is monstrous, and even then it can't tell you the inbox exists. Sanity-check the *shape*, then verify for real by sending a confirmation link. That instinct — **regex for shape, not for truth** — will keep you out of a lot of trouble.

---

## The mental model to keep

> **Strings are immutable primitives, so every method — `slice`, `replace`, `trim`, `toUpperCase` — hands you a *new* string that you must capture; nothing edits in place. There are three quote styles, and backticks are the powerful one: `${…}` interpolation of any expression, plus real multiline strings. About ten methods (`length`, `slice`, `includes`, `split`/`join`, `replace`, `trim`, and case conversion) cover the vast majority of text work. And regex is a small pattern language reached through `test` (does it match?) and `match` (extract the part that does) — use it for the *shape* of text, learn it deeper when a real job demands it, and never trust it to prove an email is real.**

---

## Exercises — show me

Type these into a `node` REPL or the browser console.

1. **(Q1)** Write the string `He said "it's fine"` two ways: once by escaping, once by choosing the quote wrapper that needs no escape at all. Then `console.log("a\tb\nc")` and describe exactly what you see.
2. **(Q2)** Run `const s = "  Hi  "; s.trim(); s`. Explain why `s` is unchanged. Then fix it so `s` actually becomes `"Hi"`, and state the one-sentence rule about what string methods return.
3. **(Q3)** From `"Ada.Lovelace@Example.COM"`, extract the lowercase domain (`"example.com"`) using `split`, indexing, and `toLowerCase`. Then zero-pad the number `7` into the string `"07"`.
4. **(Q4)** Rewrite `"Hi, " + name + " — you have " + n + " items"` as a template literal. Then extend the interpolation to print `"item"` vs `"items"` depending on whether `n === 1`. Show both outputs.
5. **(Q4)** Build a two-line multiline string with a backtick (no `\n`) that interpolates a `myUser` variable. Log it and confirm it spans two lines.
6. **(Q5)** Write `/^\d{4}$/` and use `.test()` to accept `"1234"` and reject `"12"`, `"12ab"`, and `"12345"`. Then remove the `^` and `$` and show how `"12345"` now sneaks through — explain in one line what the anchors were doing.
7. **(Q5)** Use `.replace(/\s+/g, " ")` to collapse the runaway spaces in `"too    many     spaces"`, and `.split(/\s*,\s*/)` to cleanly split `"a, b ,c ,  d"`. Tell me what the `g` flag changed about the replace.
