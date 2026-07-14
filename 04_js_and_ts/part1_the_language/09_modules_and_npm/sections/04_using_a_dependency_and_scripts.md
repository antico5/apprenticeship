# Using a dependency & scripts — build a real project from nothing

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 9: Modules & npm · reading time ~25–35 min · run every example.*

You've met every piece now — modules, the manifest, the registry, semver. This section assembles them into the thing you'll do on the first day of every real project: start from an empty folder, pull a real library off the registry, actually *use* it in your code, and wire up the commands your teammates will run. By the end you'll have built a small, correctly-structured Node project from nothing — the exact skeleton every Layer 5 framework will later drop you into, except you'll understand every file in it, because you made them by hand.

Work along in the terminal. This one is meant to be *run*, start to finish, in a single sitting.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you turn an empty folder into a real npm project?
2. How do you install a real dependency and actually *use* it in your code?
3. What are npm `scripts`, and why put commands there instead of retyping them?
4. What does a sane starter layout look like — and which files does git track?
5. How does everything in Layer 5 (bundlers, dev servers, frameworks) build on exactly this?

---

## Start a project — `npm init`

> **You have an empty folder. How does it become a project npm understands?**

With one command that writes the manifest for you:

```bash
mkdir id-demo
cd id-demo
npm init -y
```

`npm init -y` writes a default `package.json` (the `-y` means "yes to all the prompts"; drop it for the interactive version that asks you for name, version, and so on). Open the file — it's the minimal manifest from the last section. Make one deliberate edit so we're writing modern ESM: add **`"type": "module"`**. There's section 1's switch and section 3's field, now living in your *own* project.

---

## Install a dependency, and actually use it

> **Your app needs to label things with unique ids — records, uploads, sessions. Do you write an id generator, or borrow a good one?**

Borrow one. A *good* id generator is deceptively hard: it has to be collision-resistant, URL-safe, and hard to guess. Someone already solved that carefully and published it. Get it:

```bash
npm install nanoid
```

Watch the three changes from last section happen for real: a `dependencies` line appears in `package.json`, `node_modules/` fills up, and `package-lock.json` is written. Now *use* it — create `index.js`:

```js
import { nanoid } from 'nanoid';

const id = nanoid();
console.log(`New id: ${id}`);
```

That first line rewards a pause. It's the **named import** from section 1 — but the specifier is a *bare name*, `'nanoid'`, not a `./` path. That bare name is the signal: *this comes from `node_modules`, not from one of my own files.* When Node sees a specifier with no `./`, it goes looking in `node_modules` for a package by that name. (A `./` or `../` means "my own file"; a bare word means "a dependency.") Run it:

```bash
node index.js
```

A unique id prints. Run it again — a different one. You just pulled a stranger's well-tested code off the registry and called it in three lines. That is the entire value proposition of npm, made concrete: you didn't *write* an id algorithm, you *imported* one.

(Removal is symmetric — `npm uninstall nanoid` strips it from `package.json`, prunes it out of `node_modules`, and updates the lockfile. That's job #3 from Layer 1, clean removal, made literal.)

> A note that ties back to Layer 1: `nanoid` today ships with **zero** dependencies of its own, so `node_modules` stayed small. Install something bigger later — a web framework — and the deep dependency tree from the `apt` lesson will finally scroll past for real, dozens of packages you never named, each one something your one package quietly stands on.

---

## npm scripts — stop retyping commands

> **You'll run `node index.js` a hundred times, and soon commands longer than that. Where do those live so you — and your teammates — never have to memorize them?**

In `package.json`'s **`scripts`**. Edit it:

```json
"scripts": {
  "start": "node index.js"
}
```

Now this works:

```bash
npm start
```

and runs `node index.js` for you. Add more:

```json
"scripts": {
  "start": "node index.js",
  "dev": "node --watch index.js"
}
```

Run any script with `npm run <name>` — for example `npm run dev`, which, thanks to `--watch`, re-runs your program every time you save the file. (That's a first taste of the live-reload loop Layer 5's dev servers automate further — the same edit → save → see-it loop you already ran with F5 in Layer 3, now for JavaScript.) A few things worth knowing:

- **`start` and `test` are special** — they have shortcuts (`npm start`, `npm test`). Every other script needs the full `npm run <name>`.
- **`npm run` with no name lists every script** — instant documentation of "how do I run this project?" This is *why* teams put commands here: the `scripts` block is the canonical, discoverable set of entry points. Clone any studio repo and `npm run` tells you how to start it, test it, and build it — no README archaeology required.
- **Scripts run with `node_modules/.bin` on `PATH`** (the Layer 1 mechanism, again), so a script like `"lint": "eslint ."` finds the *project's own* eslint without you writing a full path to it.

One more habit worth adopting early: teams converge on a **standard set of script names** so every repo feels the same. `start` to run it, `dev` for the watch-mode development loop, `test` to run the tests, `build` to produce a production bundle (Layer 5), `lint` to check style. You don't need all of them today — but when you clone a studio project and see those exact names, you'll know what each one does without asking. That predictability *is* the reason conventions exist.

---

## A sane starter layout

Once a project grows past a single file, give it structure. A clean, conventional Node project:

```
id-demo/
├── package.json         ← manifest: identity, scripts, deps      (commit)
├── package-lock.json    ← exact resolved dependency tree         (commit)
├── .gitignore           ← contains: node_modules/                (commit)
├── node_modules/        ← downloaded deps, rebuildable           (IGNORE)
├── README.md            ← what this is + how to run it           (commit)
└── src/
    ├── index.js         ← entry point
    └── lib/
        └── ids.js       ← your own modules, one job each
```

The principles are all things you already know:

- **Your code lives in `src/`,** split into modules by responsibility (section 1). For example, `src/lib/ids.js` exports a small `newId()` that wraps nanoid, and `src/index.js` imports it — one job per file.
- **`node_modules/` is git-ignored; everything else is committed.** Create `.gitignore` with `node_modules/` in it on day one — this is the Git thread you've carried since Layer 1 meeting npm: track the *recipe* (`package.json` + lockfile + your `src/`), never the rebuildable *result*.
- **`README.md`** says what the project is and — crucially — the `npm run` commands to work with it. Future-you and every teammate start there.

### The split, in code

Here's the restructure the layout implies, so it's concrete rather than a diagram. Your own module wraps the dependency:

```js
// src/lib/ids.js
import { nanoid } from 'nanoid';

export function newId() {
  return nanoid();
}
```

and the entry point imports *your* module, not the library directly:

```js
// src/index.js
import { newId } from './lib/ids.js';

console.log(`New id: ${newId()}`);
```

Notice the two kinds of import sitting side by side: `'nanoid'` (a bare name → a dependency from `node_modules`) and `'./lib/ids.js'` (a `./` path → your own file). Point `"start"` at the new entry point (`"node src/index.js"`), and `npm start` runs the whole thing. The payoff: the day you want to swap nanoid for a different id library, you change *one* file — `src/lib/ids.js` — and nothing else in the project notices.

---

## Where this goes next (one line)

> Everything Layer 5 hands you — bundlers, dev servers, React, Next — arrives through *exactly this*: you `npm install` it, and you `npm run` it. The machinery gets far more powerful; the way you *get* it and *start* it never changes from what you just did here by hand.

---

## The mental model to keep

> **A real project is:** `npm init` to create the manifest → `npm install <pkg>` to pull real libraries from the registry into `node_modules` → `import` them **by bare name** to actually use them → `scripts` in `package.json` as the canonical commands the whole team runs with `npm run`. Structure your *own* code as modules under `src/`; commit the manifest, the lockfile, and your source; git-ignore `node_modules`. Every framework and tool in Layer 5 is just another package installed and run this same way — you now own the skeleton they build on.

That closes Part 1. You can write pure JavaScript, split it into modules, and stand it on the shoulders of the whole npm ecosystem. Part 2 takes this language into its two homes — the browser (the DOM) and Node — for real.

---

## Exercises — show me

Do the whole thing in one sitting, in a real folder, and show me the commands and output at each step. Each maps to a question above.

1. **(Q1)** From an empty folder, run `npm init -y`, then edit the manifest to add `"type": "module"`. Show me the resulting `package.json`.
2. **(Q2)** `npm install nanoid`, write `index.js` that imports `{ nanoid }` and prints a fresh id, and run it with `node index.js` **twice** — show me two different ids. Then explain why the specifier is `'nanoid'` and not `'./nanoid.js'`.
3. **(Q3)** Add `start` and `dev` scripts (`dev` using `node --watch`). Run `npm start`, then run `npm run` with no arguments and show me it lists your scripts. Tell me why the studio keeps commands here rather than in your head.
4. **(Q2)** Add a *second* dependency that uses a **default** import: `npm install chalk`, then `import chalk from 'chalk'` and print your id in color (`chalk.green(...)`). Show me the colored output — then pipe it into a file (`node index.js > out.txt`), open the file, and tell me why the color vanished. (Hint: Layer 1 — stdout, and whether it's attached to a terminal.)
5. **(Q4)** Restructure into the sane layout: create `src/lib/ids.js` exporting a `newId()` that wraps nanoid, import it from `src/index.js`, point `"start"` at `src/index.js`, and add a `.gitignore` containing `node_modules/`. Run `git init && git status` and show me that `node_modules` is ignored while `package.json`, the lockfile, and `src/` are tracked. In one sentence: why commit the lockfile but not `node_modules`?
