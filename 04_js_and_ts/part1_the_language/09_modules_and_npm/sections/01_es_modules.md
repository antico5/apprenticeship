# ES modules — splitting your code into sealed files

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 9: Modules & npm · reading time ~20–30 min · run every example.*

By now your programs have a problem you can *feel*. Chapter 8's async code, chapter 7's classes, chapter 5's object helpers — pile them all into a single `app.js` and it becomes a wall where everything can see everything and nothing has edges. Your instinct from every other part of your life is correct: split it into files, one job each. The catch is *how* — because the first thing you'd reach for has a nasty flaw.

In the old browser way, you'd add more script tags: `<script src="a.js">`, `<script src="b.js">`, `<script src="c.js">`. But every one of those dumps its top-level names into a *single shared global bag* (the browser's `window`). Two files both define a helper called `format`? The second silently clobbers the first. Load them in the wrong order and a name is `undefined` because the file that defined it hadn't run yet. There are no real boundaries — just one global room where everyone shouts over each other. That approach doesn't scale past a toy.

**ES modules** are the fix, and they are now simply how JavaScript works. Each file becomes a sealed box that shares *nothing* by default and hands out only what it deliberately offers.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What problem do modules solve that a pile of `<script>` tags — or one giant file — does not?
2. How do you offer a value from one file (`export`) and pull it into another (`import`), and what's the difference between a *named* export and a *default* one?
3. What does "each file is its own scope" mean, and why is it the end of the global-variable soup?
4. How do you make a file run as a module in Node (`.mjs`, or `"type": "module"`) and in the browser (`<script type="module">`)?
5. What is a circular import, and how do you recognize the smell?

---

## Offering and taking: `export` and `import`

> **You've split your math helpers into `math.mjs`. How does `main.mjs` get to use them — without a shared global?**

A module offers values with `export` and takes them with `import`. Start with the most common form, **named exports** — you tag each thing you want to share:

```js
// math.mjs
export function add(a, b) { return a + b; }
export function multiply(a, b) { return a * b; }
export const PI = 3.14159;
```

Another file pulls in exactly what it wants, by name, in braces:

```js
// main.mjs
import { add, PI } from './math.mjs';

console.log(add(2, 3)); // 5
console.log(PI);        // 3.14159
```

Run it with `node main.mjs`. (Why the `.mjs` extension? That's the switch that tells Node "this is a module" — covered below. For now, just use it.)

Three details that trip people up, all worth internalizing now:

- **The path is relative and explicit.** `'./math.mjs'` means "the file next to me" — the same relative-path machinery from Layer 1 that powers `<a href>` and `<img src>`. And unlike the older system you'll meet next section, ES modules **do not guess extensions**: you must write `./math.mjs`, not `./math`.
- **The names in braces must match the exported names exactly.** `import { add }` works; `import { addition }` does not — there's nothing by that name to take.
- **You can rename on the way in** with `as`: `import { add as sum } from './math.mjs'`. And you can grab everything at once as a namespace object: `import * as math from './math.mjs'`, then call `math.add(2, 3)`.

### The default export

A module may also nominate **one** value as its default — "the single main thing this file is":

```js
// greeter.mjs
export default function greet(name) {
  return `Hello, ${name}`;
}
```

You import a default with **no braces**, and you choose the name yourself:

```js
// main.mjs
import greet from './greeter.mjs';   // the name is your call
console.log(greet('myUser'));        // Hello, myUser
```

So the rule of thumb:

- **Braces = named.** Several per file; the name must match.
- **No braces = the default.** One per file at most; you name it whatever reads well at the import site.

A file can have both: one `export default` plus any number of named `export`s. When to use which? A **default** suits "this file *is* one thing" — a single class, or (next layer) a React component. **Named** suits "this file is a toolbox of several things." Studios lean toward named exports because they're easier to grep for and rename across a codebase, but defaults are everywhere in the wild, so read both fluently.

### Two smaller forms you'll meet

Occasionally you'll `import` a file purely for its *side effects*, taking nothing out of it:

```js
import './setup.mjs';   // run this file's top-level code; grab nothing
```

That runs `setup.mjs` once for what it *does* (registering something, wiring something up), not for anything it exports. And one subtlety worth filing away: what you import is a **live, read-only view** of the export, not a copy — if the exporting module later changes the value, importers see the new one, and you can't reassign an imported name yourself. You won't lean on either of these early, but they explain behavior that would otherwise look strange.

---

## Each file is its own scope — the end of globals

> **In the old `<script>` world, every top-level name was global. Inside a module, where does a top-level `const` actually live?**

Inside that module, and nowhere else. This is the heart of the whole feature:

**Every module file is its own private scope.** A top-level `const secret = 42` in `math.mjs` is visible only within `math.mjs`. Nothing leaks *out* unless you `export` it; nothing leaks *in* unless you `import` it. The default is privacy.

That single fact is what dissolves the global soup. There is no shared room anymore — each file is a sealed box with labeled doors (its exports) and labeled sockets (its imports). Define a helper called `format` in ten different modules and they will never collide, because each `format` lives inside its own box and the boxes can't see one another. The name collisions, the order-dependence, the mystery `undefined` — all of it was a symptom of one shared global namespace, and modules simply remove the shared namespace.

(A bonus that rides along: modules run in **strict mode automatically**. The `'use strict'` you met in chapter 3 is always on inside a module — no opt-in needed.)

---

## How a file becomes a module

A `.js` file isn't automatically a module — you have to signal it. There are three signals, one per home.

### In Node

Two ways to tell Node "treat this file as an ES module":

- **Name it `.mjs`.** Always a module, no configuration. This is what we've been doing, and it's the fastest way to run a quick experiment.
- **Keep `.js`, and set `"type": "module"`** in the project's `package.json`. Then *every* `.js` file in that project is an ES module. You'll meet `package.json` two sections from now — that field is the switch real projects actually use. (Its opposite, a `.cjs` extension, forces the *old* system, which is the next section's whole topic.)

Either way you run it the same: `node main.mjs` or `node main.js`.

### In the browser

One attribute on the script tag:

```html
<script type="module" src="main.mjs"></script>
```

That `type="module"` changes everything: the file now has its own scope, runs in strict mode, and `import` works inside it. Three things to know:

- **Module scripts are deferred automatically.** They wait until the HTML is parsed before running, so the DOM is ready when they execute — no more shoving the script tag at the bottom of `<body>`.
- **They run once**, even if the same module is referenced from several places.
- **The browser *fetches* imported files over the network**, which means it needs a real server. Open the page through an `http://…` address — a local static server, the kind you used to preview your Layer 3 site — not a bare `file://` path, or the browser will block the imports.

> One honest note about the browser and *many* small module files: shipping dozens of separate files means dozens of network requests, which is slow. Layer 5's **bundlers** stitch your modules into a few optimized files for exactly this reason. They exist; you'll meet them there. Here, the point is the language feature, not the packaging.

---

## The circular-import smell, in one line

> If `a.mjs` imports from `b.mjs` *and* `b.mjs` imports from `a.mjs`, whichever loads first reaches for the other before it has finished defining its exports — so you hit a `Cannot access '…' before initialization` error (the CommonJS version of the same bug hands you a surprise `undefined` instead) — and the fix is almost always to pull the shared thing into a third module both import.

---

## The mental model to keep

> **A module is a file with a sealed scope.** Nothing is shared by default: you `export` what you choose to offer and `import` what you choose to use, and everything else stays private — which is precisely why the global-variable soup of the old `<script>` era is gone. **Named** exports are a labeled toolbox (braces; names must match); a **default** export is "the one thing this file is" (no braces; you name it at the import site). A file becomes a module by being `.mjs`, by living under `"type": "module"`, or by `<script type="module">` in the browser. Split your code by responsibility; wire the pieces together with imports.

Next: the *older* module system — `require` and `module.exports` — which you'll write less but read constantly.

---

## Exercises — show me

Do these in a real folder from the terminal, and show me the files plus the command output. Each maps to a question above.

1. **(Q2)** Make `math.mjs` that exports `add(a, b)` and a `const PI` (both **named**), and `main.mjs` that imports both, prints `add(2, 3)` and `PI`. Run `node main.mjs` and show me the output.
2. **(Q2)** Add `greeter.mjs` with a **default** export `greet(name)`. Import it into `main.mjs` with *no braces*, then prove the import name is your choice: name it something other than `greet` and show it still works.
3. **(Q3)** In `math.mjs`, add a top-level `const secret = 42` that you do **not** export. Try to use `secret` from `main.mjs`. Show me the error, and tell me in one sentence why the global soup is gone.
4. **(Q4)** Rename both files from `.mjs` to `.js` and run `node main.js`. Show me the complaint. Then make it work, and tell me the *two* ways to fix it (rename back to `.mjs`, or the `package.json` switch you'll formalize soon).
5. **(Q5)** Make `a.mjs` import a value from `b.mjs` and `b.mjs` import a value from `a.mjs`, each trying to *use* the other's value at the top level. Run it, show me what breaks (you'll get a `Cannot access '…' before initialization` error), and describe the fix in one sentence.
