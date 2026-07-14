# CommonJS awareness — the older system you'll read everywhere

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 9: Modules & npm · reading time ~15–25 min · run every example.*

You just learned the modern module system. Now open almost any real Node project from the last decade — or peek at a package's source inside `node_modules`, or read the top-voted answer on Stack Overflow — and you'll see something that looks nothing like `import`:

```js
const fs = require('fs');
module.exports = myThing;
```

This is not a different language, and it's not a mistake. It's **CommonJS** (CJS), the module system Node shipped with for *years* before JavaScript had one of its own. At the studio you will write ES modules. But you will *read* CommonJS constantly — in dependencies, in config files, in older code you're asked to maintain. This section is about recognizing it on sight, understanding how it truly differs from ESM, and knowing the one honest rule for when the two meet.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What do `require` and `module.exports` do, and how do they map onto the `import`/`export` you just learned?
2. What actually differs between CommonJS and ESM — beyond the spelling?
3. Can the two systems mix in one project, and which direction is safe?
4. If ESM is the standard, why must you still be fluent in CommonJS?

---

## The syntax: `require` and `module.exports`

> **You keep seeing `require(...)` and `module.exports = ...`. What are they doing?**

Exactly what `import` and `export` do — sharing values between files — with different spelling. CommonJS has two halves that mirror each other.

**To offer values, you assign to `module.exports`:**

```js
// math.cjs
function add(a, b) { return a + b; }
const PI = 3.14159;

module.exports = { add, PI };   // hand out a bag of named things
```

**To take them, you call `require`:**

```js
// main.cjs
const { add, PI } = require('./math.cjs');   // destructure what you need

console.log(add(2, 3), PI);   // 5 3.14159
```

Run it with `node main.cjs`. Just as `.mjs` forces ESM, the **`.cjs`** extension forces CommonJS — a handy way to run a CJS example without touching any config.

There's a shorthand for a single named value (`exports.add = add`), and the important special case: assigning a *whole single value* with `module.exports = add` makes that value the entire export — the rough equivalent of `export default`. The correspondence is close to one-to-one:

| ESM | CommonJS |
|---|---|
| `export const x = …` | `exports.x = …` / `module.exports = { x }` |
| `export default thing` | `module.exports = thing` |
| `import { x } from './m.js'` | `const { x } = require('./m')` |
| `import thing from './m.js'` | `const thing = require('./m')` |

Read that table until the shapes click. Reading CJS is mostly a translation exercise once you see the mapping.

Why do two systems exist at all? Node launched in 2009 and needed a way to split code across files *immediately* — but JavaScript-the-language had no module system yet, so Node adopted CommonJS from the server-side community. ES modules weren't standardized until 2015, and stable support took years more to land in Node and browsers. So CommonJS isn't a rival to ESM; it's the **predecessor** that held the fort until the language grew its own. That single fact explains the whole landscape: CJS is everywhere *behind* you, ESM everywhere *ahead*.

---

## How it really differs — beyond spelling

The differences that *matter* aren't cosmetic; they're about *when* and *how* modules load.

- **Static vs dynamic.** An `import` is resolved *before* your module's code runs — the engine reads all the imports first (they're effectively hoisted to the top). That up-front knowledge is what lets tools analyze your code and, later, strip out what you never use. A `require`, by contrast, is *just a function call* that happens when execution reaches that line. So in CommonJS you can legally write `if (cond) require('./x')` or `require(someVariable)` — conditional, computed, mid-function. In ESM those aren't allowed at the top level (for genuinely dynamic loading, ESM has a separate `import()` *function*, which returns a Promise).

- **Synchronous vs async-friendly.** `require` reads and runs the target file *synchronously*, right then, top to bottom, blocking until it's done. ESM was designed to also work in the browser, where fetching a file over the network can't be allowed to freeze everything — so its loading model is asynchronous underneath.

- **The free variables differ.** A CommonJS file is handed `require`, `module`, `exports`, and — very handy — `__dirname` and `__filename` (the folder and full path of the current file). **None of those exist in an ES module.** There, you reach for `import.meta.url`, and if you need a real filesystem path you convert it with `fileURLToPath` from the built-in `node:url` module. Practical tell: **if you see `__dirname`, you're reading CommonJS.**

- **Node-only vs universal.** CommonJS is a Node convention the browser never understood. ESM runs natively in both Node and the browser — one more reason the whole ecosystem is standardizing on it.

### Telling the two apart at a glance

When you open an unfamiliar `.js` file, three tells say which system it belongs to:

- **Extension.** `.mjs` is always ESM; `.cjs` is always CommonJS. A plain `.js` depends on the nearest `package.json`: `"type": "module"` makes it ESM, otherwise CommonJS.
- **Keywords.** `import` / `export` at the top level → ESM. `require(...)`, `module.exports`, or `exports.x = …` → CommonJS.
- **The free variables.** `__dirname`, `__filename`, or a bare `require` called mid-function → CommonJS, guaranteed.

Here's the shape you'll meet most often in the wild — a CommonJS file, top to bottom:

```js
// logger.cjs
const path = require('node:path');                 // pull in a built-in module
const fs = require('node:fs');

const logFile = path.join(__dirname, 'app.log');   // __dirname: this file's own folder

function log(message) {
  fs.appendFileSync(logFile, message + '\n');
}

module.exports = { log };                          // offer it to whoever requires us
```

Read it top-to-bottom and every line is obvious — which is the whole point of being fluent in a system you don't write.

---

## Mixing the two — the one honest paragraph

Here is the reliable rule, stated plainly: **ESM can import CommonJS smoothly; CommonJS reaching into ESM is the awkward direction.** From an ES module you can `import thing from 'some-cjs-package'` and Node hands you that package's `module.exports` as the default (named imports also work when Node can statically detect the export names). The reverse — a `require()` of an ES module — for years simply threw an error, and the workaround was the asynchronous `import()` function; newer Node versions have started to allow `require()` of ESM in limited cases, but it remains the rough edge. So the durable habit is: **write new code as ESM and let it consume the older CJS packages beneath it.** That's the direction that always works, and it's exactly what the studio does.

In practice the safe direction looks like this — a modern ESM file pulling in an older CommonJS package without ceremony:

```js
// index.mjs  (ESM)
import express from 'express';   // express is CommonJS; Node hands you its module.exports
```

You import it exactly like any ESM dependency and never think about the seam. It's the *reverse* — a `.cjs` file trying to `require('./something.mjs')` — that makes you stop and reach for the dynamic `import()` function.

Part of why the safe direction is so smooth: well-published packages increasingly ship *both* builds — an ESM version and a CJS version — and let Node pick the right one through `package.json` fields (`exports` / `main`). As a *consumer* you rarely configure any of this; you just `import` the package by name and get a working copy. It's worth knowing the mechanism exists, so that when the same package name imports happily from both an ESM and a CJS file, it isn't a mystery.

---

## Why read CJS if you write ESM?

> **If ESM is the standard and what we write, why spend any time on the old system?**

Because "the standard" and "what exists" are different sets. ESM *is* the future — it's the language's own module system, it runs in the browser and Node alike, and the ecosystem is steadily migrating to it. But "steadily" means "not finished." A full decade of npm packages, tutorials, blog posts, and tooling was written in CommonJS. Plenty of tools *still* expect their config in a `something.config.cjs` file. Existing company codebases are full of it. You will `import` those CJS packages happily; you'll drop into their source when a bug chases you down into `node_modules`; you'll maintain older `.js` files that predate the switch. Fluency in *reading* CommonJS isn't nostalgia — it's a daily skill. **You write the new; you read the old.**

---

## The mental model to keep

> **CommonJS** — `require` / `module.exports`, the `.cjs` extension, and the tell-tale `__dirname` — is Node's original module system: synchronous, dynamic, Node-only, and everywhere in the ecosystem's back catalogue. **ESM** — `import` / `export` — is the standard that replaced it: static, browser-native, the studio default. The two map almost one-to-one, so reading CJS is a quick translation once you see the correspondence. The rule that keeps you out of trouble: **ESM importing CJS is smooth; CJS importing ESM is the rough direction — so keep new code ESM and let it sit on top of the old.**

Next: `npm` and `package.json` — where "other people's modules" come from, and the Layer 1 promise finally paid off.

---

## Exercises — show me

Do these in a real folder and show me the files plus output. Each maps to a question above.

1. **(Q1)** Write `math.cjs` that exports `add` and `PI` via `module.exports`, and `main.cjs` that `require`s it and prints the results. Run it with `node`. Then write the ESM twin (`math.mjs` / `main.mjs`) beside it and show me both producing the same output.
2. **(Q1)** Given `module.exports = { add, PI }`, write — without running — the ESM `export` lines it corresponds to. Then do the reverse: given `import { add } from './math.mjs'`, write the `require` line.
3. **(Q2)** In a `.cjs` file, print `__dirname` and `__filename`. Try the same two in a `.mjs` file and show me the error. Tell me what you'd reach for in ESM instead.
4. **(Q3)** In one sentence, in your own words: which direction of interop is safe, and what habit keeps you out of trouble?
