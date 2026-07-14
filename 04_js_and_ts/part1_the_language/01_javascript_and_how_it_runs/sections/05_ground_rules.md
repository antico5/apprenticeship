# Ground rules: syntax, comments, and reading errors

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 1: JavaScript & how it runs · reading time ~20–35 min · run every example.*

Before the next chapter fills your hands with values and types, install a few ground rules that apply to *every line you will ever write*: what counts as a "statement," whether you actually need semicolons, how to leave notes for humans, one setting that quietly makes the language stricter and safer, and — the skill that will save you more time than anything else in this chapter — how to *read* an error message instead of flinching at it and pasting it into a chat. None of this is glamorous. It's the grammar under everything, and the error-reading part plugs directly into the ask-good-questions discipline you've carried since your first day in Layer 1.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. What's the difference between a *statement* and an *expression* — and why does the distinction matter?
2. Do you actually need semicolons in JavaScript? What's the one honest rule about ASI?
3. How do you write comments, and what are they actually *for*?
4. What is "strict mode," why does it exist, and when is it already on without you asking?
5. When JavaScript throws an error, how do you read the message to learn *what* broke and *where*?

---

## Expressions and statements

> **You'll hear both words constantly, in docs and from your mentor. What is the actual difference between an "expression" and a "statement"?**

An **expression** is any piece of code that **produces a value**. `2 + 2` produces `4`. `"hi"` produces the string. `myUser.name` produces whatever's stored there. `Math.max(3, 9)` produces `9`. The quick test: if you can picture writing it right after `const x = `, it's an expression — it has a value to assign.

A **statement** is a whole instruction that **does something** — a complete step the program takes. `const x = 5;` is a statement. An `if (...) { ... }` block is a statement. A `for` loop, a `return` — statements. Rough rule of thumb: **expressions *are* values; statements *do* things** (and statements very often *contain* expressions — `const x = 2 + 2;` is a statement built around the expression `2 + 2`).

Why bother with the distinction? Because some positions in the language demand an expression (a function argument, the right side of `=`) and some demand a statement, and putting the wrong kind in the wrong slot is a common early syntax error. It also explains the surprise from section 04: the REPL prints because it **evaluates an expression and shows its value** — but a statement like `const x = 5` has no value to show, so the REPL just prints `undefined`. This quiet distinction runs under the entire language.

---

## Semicolons and the one honest rule (ASI)

> **Some code ends every line with a `;`, some has none at all. Which is correct — and can you just leave them off?**

JavaScript uses `;` to mark the end of a statement. *But* it also has a feature called **ASI** — **A**utomatic **S**emicolon **I**nsertion — where the engine, during parsing, quietly inserts the semicolons you left out, in most places. That's why you can leave them off and your code still runs, and why you'll see both styles all over the internet.

Here is the one honest rule, the only one worth memorizing:

> **ASI is a safety net, not a feature. It usually inserts the semicolon you meant — but a few cases bite, so don't *rely* on it blindly.** The classic trap is a line that *starts* with `(` or `[`: ASI can glue it onto the previous line and silently change what your code means.

Two sane responses, both defensible and both common in real codebases:

- **(a)** Always write semicolons, and then never think about ASI again.
- **(b)** Omit them, but let a **formatter/linter** (a tool that auto-fixes style — Layer 6's territory, one line here) enforce a single consistent, ASI-safe style for you.

What you must *not* do is scatter them at random and hope. Pick one approach and be consistent. This training material writes **explicit semicolons** throughout, so that while you're learning, nothing is ever ambiguous about where one statement ends and the next begins.

---

## Comments — notes for humans

> **The engine skips right over them, so what's the point of writing text the computer ignores?**

Comments are **for the humans reading the code** — most often future-you, six months from now, staring at your own work. Two forms:

```js
// a single-line comment: everything after the slashes, on this line, is ignored
const rate = 65; // works at the end of a line too — a note about that value

/* a block comment:
   it spans multiple lines,
   handy for a longer explanation */
```

Use them to explain **why**, not **what**. The code already says *what* it does; a good comment says *why* it does it that particular (maybe odd-looking) way, or what a mysterious value means. `// loop over users` on a line that obviously loops over users is noise; `// clients invoice in USD; store cents to avoid float rounding` earns its keep. (This is a small early taste of the "reading and writing code for other people" thread that matures fully in Layer 6 — a codebase is a conversation with whoever comes next.)

One practical everyday habit: put `//` in front of a line to **temporarily disable it** while you experiment — "comment it out," run, see what changes, then remove the `//`. You'll do this constantly.

---

## Strict mode

> **There's a way to tell JavaScript "be stricter with me." Why on earth would you *ask* for more rules?**

Because the language's rushed 1995 origins (section 01) left a handful of sloppy, bug-hiding behaviors baked in — and the worst of them is that a simple *typo* in an assignment could silently create a brand-new global variable instead of complaining. Your program keeps running, quietly wrong, and you spend an hour hunting a bug that a good language would have shouted about instantly.

**Strict mode** turns those silent foot-guns into loud, immediate errors. You opt in by putting the exact string `"use strict";` at the very top of a file (or a function) — it's written as a plain string literal, an old trick so that ancient engines that didn't understand it would simply ignore it rather than choke. In strict mode, assigning to a variable you never declared **throws** instead of quietly minting a global, plus a set of other sensible tightenings.

Here's the part that matters most in 2026, so you don't over-worry about typing it: **ES modules are always in strict mode, automatically.** And ES modules (Chapter 9) are how all modern code — and everything this studio writes — is organized. So in day-to-day practice you'll be in strict mode **almost all the time without typing a single `"use strict"`**. What you need to carry out of this section: know what strict mode *is*, know it's the safer default, and know that you mostly already have it, for free.

---

## Reading an error message

> **This is the one that pays off every single day. When JavaScript hits an error, it prints a chunk of text. Most beginners flinch, skim it, and paste it into a chat. What is that text actually *telling* you?**

An error is not an insult — it's a **gift**. It usually names, with real precision, *what* broke and *where*. Learning to read its parts is one of the highest-leverage skills in this whole unit. Take a typical Node error. The file `app.js` is:

```js
let myUser;                 // declared, but never given a value — so it's `undefined`
                            //
console.log(myUser.name);   // line 3: try to read `.name` off `undefined`
```

Run it and you get:

```
/home/myUser/scratch/app.js:3
console.log(myUser.name);
                   ^
TypeError: Cannot read properties of undefined (reading 'name')
    at Object.<anonymous> (/home/myUser/scratch/app.js:3:20)
    at ...
```

Read it in this order:

1. **The type** — `TypeError` here, but the big three are `TypeError`, `ReferenceError`, and `SyntaxError`. The type is a *category*, and it's a huge hint on its own:
   - `ReferenceError: x is not defined` → you used a **name that doesn't exist** at all (a typo, or something you never declared).
   - `TypeError` → the value **exists but you used it wrong** — called something that isn't a function, or (as here) tried to read a property off `undefined`.
   - `SyntaxError` → the **parser couldn't even understand the text** (section 02!) — it failed *before* running a single line.
2. **The message** — the plain-English *what*: *"Cannot read properties of undefined (reading 'name')"* means, read literally, *you tried to read `.name` on a value that was `undefined`.* These messages are more precise than they first look; read them word by word. (Here `myUser` was declared but never assigned, so it held `undefined`, and `undefined` has no `.name` — hence a `TypeError`, not a `ReferenceError`.)
3. **The location** — `app.js:3:20` means **file `app.js`, line 3, column 20**. Go *there* first, before anything else. The little caret `^` under the code points at the exact spot.
4. **The stack trace** — those `at ...` lines: the chain of function calls that led to the error, most recent first. Early on, the **top line that points into your own file** is the one you want; the deeper lines are often inside libraries and can wait.

Browser errors in the Console read the *same* way — and they're **clickable**: the `file:line` jumps you straight to the offending code (where you can drop a breakpoint — that "reach for the debugger, not another `console.log`" thread again).

This is the **ask-good-questions discipline** in its native habitat. In Layer 1 it was: read the error, check the `man` page, *then* ask. In Layer 3 it was "inspect first, then ask." Here it's: read the **type**, the **message**, and the **line**, and go look — *before* you ask anyone. Nine times in ten, the error already told you, and you'll fix it before you finish typing the question. And on the tenth, when it genuinely stumps you, you now show up with a **good** question — *"I get `TypeError: Cannot read properties of undefined (reading 'name')` at `app.js:3`, which means `myUser` is `undefined` right there, but I thought I set it on line 1 — here's the code"* — specific, half-solved, and answerable at a glance. That's the difference between "please debug this for me" and a question a busy senior is glad to get.

---

## The mental model to keep

> The grammar under every line: an **expression** produces a value, a **statement** does something. Semicolons end statements, and **ASI** will insert most of the ones you forget — so pick one style (always-on, or a linter) instead of guessing, because a few ASI cases bite. **Comments** (`//` and `/* */`) are notes for humans — explain *why*, not *what*. **Strict mode** turns old silent foot-guns into loud errors, and you get it automatically inside ES modules, so you're almost always in it. And the highest-leverage habit in the whole chapter: **an error message is a map** — read its **type**, its **message**, and its **file:line**, go stand at that spot, and *then*, only if you're still stuck, ask a question that already includes what you found.

---

## Exercises — show me

1. **(Q1)** Sort these into **expression** vs **statement**: `3 * 7`, `const n = 3 * 7;`, `myUser.name`, `if (n > 0) { }`, `Math.max(1, 2)`. Then explain why the Node REPL prints a value for `3 * 7` but prints `undefined` for `const n = 3 * 7;`.
2. **(Q3)** Write a small `.js` file containing a `//` comment, an end-of-line comment, and a `/* */` block comment. Run it and show me the comments produce no output. Then comment out one of your `console.log` lines and show me it stopped printing.
3. **(Q4)** In a file run with `node file.js`, write `myTypo = 5;` with no `const` in front, and run it — note it succeeds silently (a global was born). Now add `"use strict";` as the very first line and run again: show me the error it throws and name its type. Then tell me why, if this were an ES module, you'd get that protection for free.
4. **(Q5)** Break something on purpose: `let myUser;` then `console.log(myUser.name);`. Run it, show me the error, and read it back to me in parts — its **type**, its **message**, and its **file:line** — and tell me, from the message alone, exactly what value was `undefined`.
5. **(Q5)** Cause two different errors: a `SyntaxError` (e.g. `const x = ;`) and a `ReferenceError` (e.g. `console.log(nope)` with no `nope` anywhere). Run each. Tell me the one-line difference in what each category *means*, and — tying back to section 02 — which of the two stops the file from running *at all*, and why.
6. **(Q2)** Take a small working snippet, delete every semicolon, and confirm it still runs. Then recite the one honest rule about ASI, and name the line-starting character that's the classic trap.
