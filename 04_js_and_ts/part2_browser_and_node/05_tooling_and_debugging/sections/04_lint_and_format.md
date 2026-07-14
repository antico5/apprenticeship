# ESLint & Prettier — catching bugs before they run

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 5: Tooling & debugging · reading time ~20–35 min · run every example.*

Everything in this chapter so far has been **reactive**. The bug already happened; now you hunt it — freeze it in the debugger, read the stack trace it threw, log your way to it. That's essential, and you'll do it forever. But there's a whole earlier place to fight, and it's cheaper than all of it: what if a class of bugs got caught the *moment you typed them*, before the code ever ran even once? A red squiggle under `if (myUser = null)` that says *"you wrote `=`, did you mean `===`?"* — while you're still looking at the line, not at 11pm chasing why a user got logged in as nobody.

And there's a second, quieter tax this chapter can end. On a team, people burn real minutes — in code review, of all places — arguing about whether the indent is two spaces or four, whether strings use single or double quotes, whether that line needs a semicolon. None of it changes what the code *does*. It's pure friction, and it's beneath everyone involved.

Two tools live in essentially every studio project to kill exactly these two problems. A **linter** (ESLint) reads your code and flags risky patterns before you run it. A **formatter** (Prettier) reprints your code in one consistent style so the style argument never happens. They're the last leaf of Part 2 because they're what turns *"I can write JavaScript"* into *"I can write JavaScript on a team"* — and because they push this whole chapter's theme, *catch it earlier*, to the earliest moment there is.

---

## Questions you'll be able to answer

1. What is a **linter**, what is **ESLint** *for*, and what does it catch that the runtime won't tell you until it's too late?
2. What is **Prettier** for, and why is "a tool that just reformats my code" worth having at all?
3. Why does every studio project ship **both** — and how do they split the work?
4. How do you add them to a project with **npm**, run them, and — the real win — have your **editor run them on every save**?
5. How does this fit the **reproduce → inspect → fix** loop, and where do **types** come in (Part 3)?

---

## The linter: a reader that knows every trap

> **The runtime only complains when a bug actually *executes* — maybe in production, maybe never on your machine. What if a tool read your code cold, without running it, and pointed at the traps?**

That's a **linter**: a program that performs **static analysis** — it reads your source *without executing it* and flags patterns that are legal JavaScript but almost always mistakes or risks. (The name is from an ancient Unix tool, `lint`, that picked fluff off C code.) For JavaScript the standard is **ESLint**, and it earns its place by catching things the language itself will happily let you run:

- `if (myUser = null)` — a single `=` where you meant `===`. This **runs fine** and is silently, dangerously wrong: it *assigns* `null` and then tests it. ESLint's `no-cond-assign` flags it instantly.
- An **unused variable or import** — dead weight, and often a sign you forgot to actually use something. `no-unused-vars`.
- `==` instead of `===` — the coercion trap from Part 1, where `0 == ""` is `true`. `eqeqeq` insists on the strict one.
- A **`debugger` you forgot to remove** (exactly the danger from [leaf 1](./01_the_debugger.md)) — `no-debugger`. A stray **`console.log`** left in the code (the smell from [leaf 3](./03_console_and_techniques.md)) — `no-console`, when the project turns it on.
- **Unreachable code** after a `return`; the **same variable declared twice**; **duplicate keys** in an object literal. Each is a mistake the runtime shrugs at and a user eventually finds.

Say the value in one line: **ESLint moves a whole class of bugs from *"found at runtime, maybe in production, by a user"* to *"found at 2pm on your screen, underlined in red, before you even hit save."*** That's the same shift this entire chapter is about — catching things earlier — pushed to the earliest instant possible: as the characters leave your fingers.

ESLint is **configurable** — rules switch on and off, and presets like `eslint:recommended` bundle the sensible defaults. You'll rarely build a config from scratch: **the studio ships a shared one**, committed to the repo, so every project holds everyone to the same bar. Your job is mostly to *inherit* it and heed it, not to design it. (And with plugins ESLint catches even more — some of it needing type information, which is Part 3's door.)

---

## Prettier: deleting an entire category of argument

> **Two teammates format the same function three different ways. None of it affects behaviour, all of it clutters reviews. What if formatting simply weren't a decision anyone made?**

**Prettier** is an **opinionated formatter**. It doesn't care about bugs at all; it takes your code and **reprints** it in one consistent style — indentation, quotes, line length, semicolons, trailing commas, where the braces sit. You type it fast and sloppy; you save; it comes out immaculate and *identical to how everyone else's code comes out*.

Why that deserves a tool:

- **Style arguments are pure waste.** Tabs versus spaces, single versus double quotes, semicolons or not — none of it changes what the code does, and teams have genuinely burned hours on it. Prettier ends the debate by making it *not a choice*: there is one format, the tool applies it, no opinion is involved. "Opinionated" is the whole feature — you give up a few tiny preferences and get total consistency and zero discussion in return.
- **Diffs stay honest.** When everyone auto-formats the same way, a code review shows only *real* changes — not someone's incidental reflow of whitespace drowning the one line that mattered. (You'll feel the full weight of this at [Layer 6](../../../../index.md), where reviewing code is a daily craft.)
- **You stop spending attention on it.** Type ugly, hit save, it's beautiful. Your focus stays on the logic, where it belongs.

The clean division to hold onto: **ESLint is about correctness and risk; Prettier is about appearance.** They don't overlap — modern setups let Prettier own *formatting* entirely and ESLint own *code quality*. Two jobs, two tools, no fighting.

---

## Getting them into a project — the npm payoff

> **Both tools live on npm. How do they actually get into a project — and why do they land somewhere different from the libraries that ship to users?**

This is where Layer 1 pays off directly. Remember the packages lesson: **`npm` is `apt` for code** — a curated registry, automatic dependency resolution, one command — and, unlike `apt`, it installs into your **project folder** (`node_modules`), not system-wide. ESLint and Prettier are **dev dependencies**: tools you use *while building*, never code that ships to the user. That's what the `--save-dev` (`-D`) flag records:

```
npm install --save-dev eslint prettier
```

Watch the familiar flood of packages scroll into `node_modules` — that's the exact dependency-resolution you first met with `sudo apt install`, now for code. Then run them:

```
npx eslint .              # lint every file here; prints problems as file:line:col
npx prettier --write .    # reformat every file, in place
```

`npx` is worth a beat: it runs a tool from your project's local `node_modules`. Recall Layer 1's warning that a tool installed somewhere *not on your `PATH`* gives `command not found` — project-local binaries are exactly that case, and `npx` is the answer: it knows to look in `node_modules` first. Look at ESLint's output and you'll notice it's shaped like `path/file.js:12:7  error  ...  rulename` — **`file:line:column`, the same coordinates you read in a stack trace last leaf.** You already know how to jump to that spot. Two more conveniences: `eslint . --fix` auto-repairs the mechanical violations and leaves the judgment calls for you; and projects usually wrap these in a `package.json` script so `npm run lint` means "lint the way this project defines it" (you'll lean on scripts properly in Layer 5).

---

## The real win: on every save, in your editor

> **Running a CLI by hand is something you'll forget to do. How do these tools become invisible infrastructure instead of a chore?**

You let the **editor** run them for you. Install the ESLint and Prettier extensions (VS Code has both), and turn on **format on save**. Now two things happen without you thinking about them:

- **As you type**, ESLint underlines problems in red and yellow, right in the code. You fix the bad `==`, the unused import, the leftover `debugger` **in the moment** — you never even run the code to discover them.
- **As you save**, Prettier reformats the whole file. You literally *cannot* save ugly code; it's immaculate the instant you hit the key.

This is the state every studio project quietly assumes: a **shared ESLint config plus Prettier plus format-on-save, committed to the repo**, so every machine behaves identically. Someone clones the project, opens their editor, and is instantly held to the same standard — no onboarding lecture about style, no reviewer playing human linter. The tools disappear into the workflow and just hold the line for everybody.

---

## Where this sits: the loop, and the next net out

> **Debugger, stack traces, console, linter, formatter — how does it all assemble into one way of working? And is red-squiggles-as-you-type the *last* line of defence?**

It assembles into the loop this chapter has named three times, the one seeded in Layer 1 and made visual in Layer 3: **reproduce → inspect → fix.**

- **Reproduce** — get the failure to happen *reliably* first (leaf 3: sometimes a quick log just to confirm it). A bug you can't summon is a bug you can't fix.
- **Inspect** — read the error ([leaf 2](./02_reading_errors.md)), freeze it in the debugger ([leaf 1](./01_the_debugger.md)), look at the *real* values, not the ones you assumed.
- **Fix** — change the code; as you type, the **linter** catches a class of fix-gone-wrong, and the **formatter** keeps the diff clean so the change reviews cleanly.

That's the same *inspect first, then ask* engineer from Layer 1 — read the error, form a hypothesis, bring a sharp question — now fully equipped.

And step back to see the whole defence in depth. The same bug can be caught at four moments, and each is earlier and cheaper than the last:

1. **A user hits it in production.** The worst, most expensive place.
2. **You hit it at runtime** — read the stack, open the debugger, fix it. This chapter's first three leaves.
3. **ESLint flags it as you type** — before you ever run the code. This leaf.
4. **Types catch it before it's even a running thing** — where *"`myUser` might be undefined here"* becomes a red underline the instant you write `.email`, with no execution at all. That's **TypeScript**, and it's [Part 3](../../../part3_typescript/index.md) — the next and strongest net in exactly this line.

Each layer catches things sooner, where they cost less. This chapter installed the first three habits — diagnose at runtime, lint before running. Part 3 adds the fourth and moves the catch earlier still, into the very act of writing.

---

## The mental model to keep

> **A linter (ESLint) reads your code *without running it* and flags legal-but-wrong patterns — `=` for `===`, unused variables, a forgotten `debugger` — turning runtime bugs into red squiggles you fix before you save.** A **formatter (Prettier)** reprints your code in one opinionated style so nobody argues about semicolons and diffs show only real changes. **ESLint owns correctness; Prettier owns appearance** — two jobs, no overlap. You add them with `npm install --save-dev` (they're dev-only tools, straight from Layer 1's package-manager idea), run them with `npx`, and — the real win — let the **editor run them on save**, from a shared config committed to the repo so every machine matches. They're the earliest, cheapest end of the same *catch-it-sooner* spectrum that runs **reproduce → inspect → fix** — and **types (Part 3)** are the next net out.

---

## Exercises — show me

Each maps to a question above. These live at the terminal and in your editor.

1. **(Q1)** In a fresh folder, run `npm init -y`, then install `eslint` and `prettier` as **dev dependencies**. Show me they landed in `node_modules` and appear under `devDependencies` in `package.json` — and tell me, in Layer 1's terms, what just happened (curated source, dependency resolution).
2. **(Q1)** Write a file with three planted problems: `if (x = 1) { ... }`, an unused variable, and a leftover `debugger;`. Run `npx eslint` on it and read me the output — point out that it's `file:line:column` just like a stack trace, and name the rule that caught each one.
3. **(Q2)** Mangle a file's formatting on purpose — random indentation, mixed quotes, missing semicolons. Run `npx prettier --write` on it and show me the before and after. Tell me which changes were **style only** and touched nothing about behaviour.
4. **(Q3)** In one sentence each: give me a bug **ESLint** catches that **Prettier** completely ignores, and a change **Prettier** makes that **ESLint** doesn't care about. Prove you understand the split.
5. **(Q4)** Turn on the editor's ESLint and Prettier extensions with **format on save**. Show me (live, or recorded) a **red squiggle appearing as you type** a bad `==`, and the file **reformatting itself the instant you save**.
6. **(Q5)** Recite the **reproduce → inspect → fix** loop in your own words, then place all **four** safety nets — production, runtime/debugger, ESLint, types — in order from *latest and most expensive* to *earliest and cheapest*, and tell me which one Part 3 adds.
