# npm & `package.json` — Layer 1's package manager, now for code

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 9: Modules & npm · reading time ~25–35 min · run every example.*

Back at the very bottom of the tower, in [Layer 1](../../../../01_machine_and_os/sections/09_packages.md), we spent a whole rung on package managers — `apt`, curated repositories, dependency resolution — and I made you a promise. I said that when you finally typed `npm install` and watched a flood of packages you never asked for scroll past, it would be *"an old friend wearing new clothes, not a new mystery to decode."* This is where I make good on it. Everything you learned about `apt` is about to reappear, one-to-one, for code.

Recall the three jobs a package manager does — they were the *durable concept*, more important than any command:

1. **A gateway to a curated source** — a trusted, vetted catalog, not a random download site.
2. **Automatic dependency resolution** — you name what you want; it installs everything that implies.
3. **Manage, update, and remove** — it tracks what's installed and cleans up after itself.

**`npm` is those exact three jobs, for JavaScript libraries instead of system programs.** You already know the *shape*. This section fills in the *specifics*: the manifest file, the install command, the folder it fills, the lockfile that makes it reproducible, and the version syntax.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is `package.json`, and which fields matter (`name`, `version`, `type`, `scripts`, `dependencies` vs `devDependencies`)?
2. What actually happens when you run `npm install` — what is `node_modules`, and why do you never commit it?
3. What is `package-lock.json` for, and why is *it* the file you *do* commit?
4. What do `^` and `~` mean, and what are the three numbers in `1.4.2`?
5. What is `npx`, and how is it different from `npm install`?
6. Concretely, how is npm the *same idea* as `apt` — and what's the one real difference?

---

## `package.json` — the manifest

> **A project needs to record who it is and what it depends on. Where does that live?**

In one file at the project's root: **`package.json`**. It's the project's identity card *and* its shopping list. A minimal, real one:

```json
{
  "name": "my-project",
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "start": "node index.js",
    "test": "node --test"
  },
  "dependencies": {
    "nanoid": "^5.0.7"
  },
  "devDependencies": {
    "eslint": "^9.0.0"
  }
}
```

Field by field:

- **`name` / `version`** — the project's identity. `version` follows semantic versioning (below).
- **`type`** — *there is your switch from section 1.* `"module"` makes every `.js` file in this project an ES module; omit it and they default to CommonJS. This one line is how a real project chooses ESM. (Promise paid.)
- **`scripts`** — named commands you can run with `npm run <name>`. Section 4 puts these to work.
- **`dependencies`** — the libraries your app needs *to run*.
- **`devDependencies`** — libraries needed only while *developing*: test runners, linters, type-checkers, bundlers. They are not shipped to production. You install into this list with `npm install -D <pkg>` (or `--save-dev`). The dividing question is simple: *does the running app need it, or only the developer?*

---

## `npm install` and `node_modules`

> **You run `npm install`. What just happened, and where did everything go?**

This is the Layer 1 moment, made literal. `npm install` reads your `package.json`, contacts the **npm registry** (npmjs.com — the curated remote source, exactly the role Ubuntu's repositories played for `apt`), downloads each dependency, then reads *their* dependencies, and *theirs*, all the way down — **dependency resolution, job #2** — and drops the entire resolved tree into a folder named **`node_modules`**. The first time you install something with dependencies of its own, watch the terminal: a cascade of package names you never listed scrolls by. That's not bloat. That's npm doing the dependency math you'd otherwise do by hand — the *precise* sentence from the `apt` lesson: *you describe what you want, and the system figures out everything that implies.*

Two consequences follow immediately:

- **`node_modules` is huge, generated, and disposable.** It isn't your code; it's downloaded code — often thousands of files. **You never commit it to git.** You add `node_modules/` to `.gitignore` and forget about it, because it can always be rebuilt from your manifest and lockfile by running `npm install` again. (Deleting it and reinstalling is the classic first move when a project starts acting haunted.)
- **Here is the one real difference from `apt`** — and Layer 1 flagged it in advance: `apt` installs *system-wide*, into shared directories like `/usr/bin`. npm installs *into your project folder*. Two projects on the same machine can depend on different versions of the very same library, each keeping its own private `node_modules`, never colliding. **Per-project, not per-machine.** That locality is a big part of why JavaScript's ecosystem can move as fast as it does.

---

## `package-lock.json` — making installs reproducible

> **If `package.json` already lists the dependencies, what's this *second* file, `package-lock.json`?**

Look again at `"nanoid": "^5.0.7"`. That `^` makes it a *range*, not a single version (we're about to unpack it). So `package.json` really says "*some* 5.x of nanoid." Convenient — but not *reproducible*: install today and install again in six months, and you might get different exact versions, which means "works on my machine" and "broken on yours" from the same manifest.

`package-lock.json` closes that gap. When npm resolves the tree, it writes down the **exact** version of every package it installed — the whole tree, all the way down, each entry with an integrity hash — into the lockfile. Now anyone who runs `npm install` against your project gets **byte-for-byte the same tree you had.**

So the rule inverts what beginners expect:

> **Commit `package-lock.json`. Ignore `node_modules`.**

The lockfile is small and it's the reproducible *recipe*; `node_modules` is the large, rebuildable *result*. Track the recipe, throw away the result. (Related: **`npm ci`** — "clean install" — wipes `node_modules` and installs *strictly* from the lockfile, erroring if the lock and manifest disagree. It's what continuous-integration servers and fresh checkouts use; `npm install` is the everyday command, `npm ci` is the reproducible-from-scratch one.)

---

## Semantic versioning — `^`, `~`, and the three numbers

> **What do `1.4.2`, `^`, and `~` actually mean?**

Every published package has a version made of three numbers: **`MAJOR.MINOR.PATCH`**.

- **PATCH** (the last) — backwards-compatible bug fixes. `1.4.2 → 1.4.3`. Safe to take.
- **MINOR** (the middle) — new features, still backwards-compatible. `1.4.2 → 1.5.0`. Safe to adopt.
- **MAJOR** (the first) — **breaking changes**; code written for the old version may stop working. `1.4.2 → 2.0.0`. Read the changelog before you jump.

That's the *contract* semver asks every maintainer to keep, and it's what makes the range prefixes safe to use:

- **`^` (caret)** — "compatible with": allow anything up to, but not including, the next **major**. `^1.4.2` accepts `1.4.3` and `1.9.0`, but never `2.0.0`. This is npm's default and what you'll see most — you opt into bug-fixes and new features automatically, but a breaking major never sneaks in.
- **`~` (tilde)** — "approximately": allow **patch** updates only. `~1.4.2` accepts `1.4.9` but not `1.5.0`. Tighter — bug-fixes without new features.
- **no prefix** — exact. `1.4.2` means only `1.4.2`, nothing else.

(One honest caveat: for `0.x` versions — where a package is declaring its API still unstable — `^` tightens up and only allows patch moves, so `^0.4.2` behaves like `~0.4.2`. Don't memorize it; just know that pre-1.0 packages play by looser rules.)

And tie it back to the lockfile: **ranges decide what npm is *allowed* to pick; the lockfile records what it *actually* picked.** That's how you get both — ranges keep you current enough, and the lockfile keeps every install identical.

---

## `npx` — run a tool without installing a library

> **You want to *run* a tool once — say, a project generator — without installing it permanently. What's `npx`?**

Keep the distinction sharp: `npm install` *adds a library to your project*; `npx` *runs a package's command-line tool*, fetching it just for that run if it isn't already present. Two everyday uses:

- **Run a one-off tool you don't want to keep.** `npx create-something my-app` downloads the generator, runs it once, and leaves nothing installed behind. (You'll do exactly this to scaffold projects in Layer 5.)
- **Run a tool you installed *locally*** (in `devDependencies`). `npx eslint .` runs the project's *own* copy out of `node_modules`.

That second use connects straight back to Layer 1's `PATH` lesson. npm places each package's executables in `node_modules/.bin`, and `npx` (like the npm scripts in the next section) puts that folder on `PATH` for the duration of the run. It's the same mechanism you learned at the shell — the shell finds a command because its directory is on `PATH`. Nothing new here, just a *project-local* `bin` directory.

---

## The trust footnote — Layer 1 warned you

Layer 1 said the trust question gets *sharper* with npm, and it earns one honest paragraph. The npm registry is far more **open** than a Linux distribution's repositories: almost anyone can publish almost anything, almost instantly. That openness is exactly why the ecosystem is enormous and fast — and it's also why supply-chain risks are real: a **typo-squatted** package name one keystroke off a famous one, or a small dependency buried deep in your tree that turns malicious in a new release. `npm audit` scans your installed tree against a database of known vulnerabilities and is worth running. The habit to build: know roughly what you're pulling in, be suspicious of a package with three downloads and a suspiciously familiar name, and prefer well-known, well-maintained libraries. As Layer 1 put it: **a package manager is only ever as trustworthy as the source behind it** — the same lens, now pointed at a bigger, wilder catalog.

---

## The mental model to keep

> **`npm` is Layer 1's package manager, for code:** a **curated registry** (job 1), **automatic dependency resolution** (job 2), and **install / update / remove** (job 3) — the same three jobs as `apt`, with one real difference: it installs **per-project** into `node_modules`, not system-wide. **`package.json`** is your manifest — identity, `scripts`, `dependencies` / `devDependencies`, and the `"type"` switch. **`package-lock.json`** pins the exact resolved tree so installs are reproducible — *commit the lock, ignore `node_modules`.* Versions are **`MAJOR.MINOR.PATCH`**; `^` allows up to the next major, `~` allows only patches, and the lockfile records what was actually chosen. **`npx`** runs a tool rather than installing a library. You met this shape at the shell; here are its specifics.

Next: put every piece together — spin up a real project, install a dependency, and *use* it.

---

## Exercises — show me

Run these in a real folder and show me the commands and output. Each maps to a question above.

1. **(Q6)** Without looking back, tell me the three jobs a package manager does and map each one onto npm — then name the *single* way npm differs from `apt`. (This is the Layer 1 exercise, finally collected.)
2. **(Q1)** In an empty folder, run `npm init -y`, open the generated `package.json`, and walk me through every field. Add `"type": "module"` and tell me what it changes.
3. **(Q2, Q3)** Run `npm install nanoid`. Show me the *three* things that changed: the new `dependencies` entry, the `node_modules/` folder, and the new `package-lock.json`. Tell me which two you'd commit, which one you'd `.gitignore`, and why.
4. **(Q4)** Look at the actual version npm wrote for nanoid (a caret range like `^6.1.0`). In your own words, tell me exactly which future versions that `^` will and won't accept — and what a `~` would have changed.
5. **(Q1)** Install a dev-only tool: `npm install -D prettier`. Show me it landed in `devDependencies`, not `dependencies`, and tell me the difference in one sentence.
6. **(Q5)** Run a tool with `npx` *without* permanently installing it — e.g. `npx prettier --version` (or, for fun, `npx cowsay hello`). Then explain how `npx` found and ran a command you never added to your global `PATH`.
