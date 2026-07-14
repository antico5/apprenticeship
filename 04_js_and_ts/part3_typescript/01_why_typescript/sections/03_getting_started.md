# Getting started — `tsc`, a minimal `tsconfig`, and the fast loop with `tsx`

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 1: Why TypeScript & getting started · reading time ~20–35 min · run every example with tsx.*

Enough theory. You know the pain and you know the shape of the fix. Now let's make the compiler yell at you on purpose — because seeing a type error caught at build time, in your own terminal, does more to sell TypeScript than any paragraph can. By the end of this section you'll have a `.ts` file, a compiler that checks it, a config that tells the compiler how to behave, and a fast one-command way to run TypeScript while you learn. Set up a fresh folder to work in — call it `ts-lab` — and follow along in a real terminal.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why can't Node just run a `.ts` file the way it runs a `.js` file?
2. How do you install TypeScript, and what does `tsc` actually *do* when you run it?
3. What's the smallest useful `tsconfig.json`, and what is `strict` doing in it?
4. What's the fast way to run a `.ts` file while you're learning — and what does that fast way pointedly *not* do for you?
5. What's the compile-then-run loop, and which tool actually reports a *type* error?

---

## Why Node can't just run `.ts`

> **Node happily runs your `.js` files. Why does it choke on a `.ts` file with a `: string` in it?**

Because `: string` isn't JavaScript. Node's job is to execute JavaScript, and a type annotation is part of the extra notation TypeScript layers on top — syntax the JavaScript engine has never heard of. Hand Node a file with `function greet(name: string)` in it and, historically, it throws a syntax error on the colon: it's reading what it believes is JavaScript and hitting a token that isn't.

(Modern Node versions have started quietly *stripping* simple type annotations so they can run some `.ts` files directly — but they only strip, they don't *check*, and the support has limits. Don't lean on it while learning; you want the checking, and you want a setup that behaves the same everywhere.)

So there's a step between "the `.ts` file you wrote" and "JavaScript Node can run." That step is TypeScript's whole toolchain, and it's what you're about to install.

---

## Installing it, and what `tsc` does

> **How do you get TypeScript onto the machine — and what have you actually installed?**

TypeScript ships as an npm package (Layer 1 callback: npm is `apt` for code; Part 2 callback: you already used it to pull in packages). Inside your `ts-lab` folder, start a project and install it:

```bash
npm init -y                      # creates package.json
npm install -D typescript tsx    # TypeScript + a fast runner, as dev dependencies
```

The `-D` marks both as **dev dependencies** — tools you need to *build and run during development*, not code that ships to users (which tracks precisely with the erasure model from the last section: the compiler is a build-time tool). Installing locally, into the project, rather than globally, means the project pins its own TypeScript version and anyone who clones it gets the same one — the professional default.

The package you just installed gives you `tsc`: the **TypeScript compiler**. Because it's project-local, you run it through `npx` (which finds the project's copy):

```bash
npx tsc --version   # prints the installed version — confirms it's there
```

**What `tsc` does, in one line: it reads your `.ts` files, checks the types, and emits `.js` files.** That's the check-then-erase from the last section, made into a command. Point it at a file and it produces the plain-JavaScript twin next to it:

```bash
npx tsc greet.ts    # reads greet.ts → writes greet.js
```

The `greet.js` it writes is the erased JavaScript you saw in the previous section — the same logic, with every annotation stripped. `tsc` is the machine that does the stripping, and the checking on the way.

---

## Your first `.ts` file, and watching the compiler catch a mistake

> **How do you actually *see* the moved-left catch happen?**

By causing it on purpose. Create `greet.ts`:

```ts
function greet(name: string): string {
  return `Hello, ${name}!`;
}

console.log(greet("Ada"));
```

The compile-then-run loop is two steps — compile with `tsc`, then run the emitted JavaScript with `node`:

```bash
npx tsc greet.ts    # emits greet.js
node greet.js       # Hello, Ada!
```

That's the baseline: it checks clean, emits, runs. Now break it deliberately. Change the call to pass a number where the function demands a string:

```ts
function greet(name: string): string {
  return `Hello, ${name}!`;
}

console.log(greet(42)); // 42 is a number, but greet wants a string
```

Compile it again:

```bash
npx tsc greet.ts
```

And there's the whole point of TypeScript, in your terminal:

```text
greet.ts:5:19 - error TS2345: Argument of type 'number' is not assignable to parameter of type 'string'.

5 console.log(greet(42));
                    ~~
```

File, line, column, and a plain-English reason — *before you ran anything.* That is the 2am crash from section 1, caught at your desk while you type. Sit with how different this is from JavaScript, where `greet(42)` would have run without a peep (a template string swallows `42` happily and prints "Hello, 42!" — the bug would've been invisible until it *wasn't* one).

One honest wrinkle you should know now so it doesn't confuse you later: by default, `tsc` still *emits* `greet.js` even when it reports that error. It flags the mistake but doesn't refuse to produce output — remember from the last section, a type error is a build-time *warning*, not a physical wall. (You can make `tsc` refuse to emit on error with a config flag, `noEmitOnError`; and in a real setup the editor and CI catch these long before a human ignores them.) For now the lesson is the *message*: the compiler told you, at build time, exactly what's wrong and where.

---

## A minimal `tsconfig.json`

> **Passing filenames to `tsc` one at a time gets old fast. How do you tell the compiler "here's the whole project, and here's how I want you to behave"?**

You write a `tsconfig.json` at the project root. Its presence is what makes a folder "a TypeScript project": run `npx tsc` with *no arguments* and it reads this file, compiles everything the config includes, and applies every setting inside. You can generate a fully-annotated one with `npx tsc --init` (worth doing once, just to see the dozens of available knobs), but here's a minimal, honest starting point — hand-write it as `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "strict": true,
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src"]
}
```

Four options and one list, and you should understand each:

- **`target`** — which version of JavaScript to emit. `ES2022` means "modern Node and modern browsers," so the compiler can output clean, current JavaScript (real `class` fields, `async`/`await`) instead of laboriously rewriting your code down to some ancient dialect. Match it to where your code will run.
- **`strict`** — turn this on and leave it on, forever. It switches on a *family* of the compiler's most valuable checks at once (you'll meet them properly in chapter 6). The one that matters most today: it forbids values from silently becoming the "anything goes" escape-hatch type when you forget to annotate — the leak the next section is about. `strict: true` is the single most important line in this file, and `tsc --init` sets it for you by default precisely because it's the right answer.
- **`outDir`** — where the emitted `.js` goes. `"dist"` keeps the compiled output in its own folder instead of littering `.js` files next to your `.ts` source. (Add `dist` to your `.gitignore` — it's build output, regenerated from source, so it doesn't belong in git. Layer 1 callback: don't commit what you can rebuild.)
- **`rootDir`** — where your `.ts` source lives. Put your code under `src/`, and the compiled tree mirrors it under `dist/`.
- **`include`** — which files this project *owns*. `["src"]` says "everything under `src/`," so a stray `.ts` sitting somewhere else in the folder won't get silently dragged into the build (a real source of confusing errors otherwise).

So the tidy shape of a project is: source in `src/`, config at the root, output in `dist/`, and you build the whole thing with a bare `npx tsc`. That's the professional layout in miniature — and everything Layer 5's frameworks set up for you is a more elaborate version of exactly this.

One quirk of the current `tsc` worth knowing before it bites you: **once a `tsconfig.json` exists, run a *bare* `npx tsc`** — don't also pass a filename. If you give it both a config *and* a file argument, `tsc` stops with an error rather than guess which should win. So the single-file `npx tsc greet.ts` commands earlier were for *before* you had a config; from here on, with a `tsconfig.json` in place, it's always just `npx tsc`.

---

## The fast loop: `tsx`, and the one thing it won't do

> **Compile, find the `.js` in `dist/`, run *that* with `node` — three moving parts just to see a script's output. While you're learning, isn't there something quicker?**

There is, and you already installed it: **`tsx`**. It runs a `.ts` file *directly*, in one command, compiling in memory — no `.js` written to disk, no `dist/` to hunt through:

```bash
npx tsx greet.ts    # Hello, Ada! — straight from the .ts, one step
```

This is the loop you'll live in for the rest of this part (and why every section's meta line says "run every example with tsx"): write `.ts`, `npx tsx file.ts`, read the output, edit, repeat. It's the tight edit-run cycle you had with plain `node` in Part 2, now for TypeScript.

But — and this is the part you must not miss — **`tsx` does not type-check.** It strips the types and runs the result as fast as it can; it never stops to check whether your code *agrees* with those types. Run the broken `greet(42)` version through `tsx` and it prints `Hello, 42!` and exits happily, no error at all — because at runtime `42` in a template string is fine, and `tsx` skipped the check that would've objected. Compare, right there, the two tools on the *same broken file*:

- `npx tsc greet.ts` → **error TS2345** (it *checks*)
- `npx tsx greet.ts` → **Hello, 42!** (it just *runs*)

That contrast is the section in a nutshell. `tsx` is for *running*; it is not your safety net. So where does the checking come from while you use the fast loop? Two places, and you'll use both constantly:

- **Your editor.** A TypeScript-aware editor runs the compiler in the background and underlines errors *as you type* — the furthest-left catch there is, the same red squiggle instinct you had in Java. This is your primary, always-on check.
- **`npx tsc --noEmit`.** This runs the full type-check across the whole project and emits *nothing* — it's the "just tell me if it's correct" command. Run it before you commit, and it's what a project's CI runs to keep broken types from ever merging.

So the honest, complete workflow for this part: **write with the editor catching errors live, run with `tsx` for speed, and treat `tsc --noEmit` as the authoritative check.** `tsx` gives you the fast feedback; `tsc` (via the editor and `--noEmit`) gives you the *correctness*. Don't confuse "it ran under tsx" with "it's type-correct" — those are two different questions answered by two different tools.

---

## The mental model to keep

> **`tsc` is the compiler: it *checks* your types and *emits* JavaScript — and by default it emits even when it found errors, because a type error is a build-time warning, not a wall.** A `tsconfig.json` turns a folder into a project and, above all, holds `strict: true`, the one line you never turn off. For the fast learning loop you run `.ts` files directly with **`tsx`** — one command, no build artifacts — but `tsx` only *runs*, it does *not* check, so your actual type-checking comes from your editor (live) and `tsc --noEmit` (authoritative). The move that sells the whole language: pass a number where a string was declared, run `tsc`, and read the error it hands you at your desk — the 2am crash, caught at write-time.

Next: the pleasant surprise that you don't actually write most of these annotations — TypeScript infers them, and your job shrinks to typing the edges.

---

## Exercises — show me

Do these in a real `ts-lab` project, from the terminal. Show me the commands and their output.

1. **(Q1, Q2)** Set up and confirm. In a fresh folder, run `npm init -y` and `npm install -D typescript tsx`, then `npx tsc --version`. Show me the version. Then, in one sentence, say what you just installed and why Node couldn't run a `.ts` file without it.
2. **(Q2, Q5)** The compile-then-run loop. Write the clean `greet.ts`, compile it with `npx tsc greet.ts`, open the emitted `greet.js` to confirm the annotations are gone, then run it with `node greet.js`. Show me all three: source, emitted JS, output.
3. **(Q5)** Watch the catch. Change the call to `greet(42)`, run `npx tsc greet.ts`, and show me the exact `error TS2345` — file, line, and message. This is the whole point of the language; describe in one sentence what just happened and when.
4. **(Q4)** Prove `tsx` doesn't check. Take that *same broken* file (`greet(42)` still in it) and run it with `npx tsx greet.ts`. Show me that it prints `Hello, 42!` with no error. Then explain, in your own words, the split: which tool *runs* your code, which tool *checks* it, and why you need both.
5. **(Q3)** Add a config. Create the minimal `tsconfig.json` from this section, move `greet.ts` into `src/`, and run a bare `npx tsc` (no filename). Show me the compiled output landing in `dist/`. Then tell me what `strict: true` is for in one sentence, and run `npx tsc --noEmit` to show a check that emits nothing.
