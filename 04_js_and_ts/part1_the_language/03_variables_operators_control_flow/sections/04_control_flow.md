# Control flow — branching & looping with intent

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 3: Variables, operators & control flow · reading time ~20–35 min · run every example.*

You have written `if` and `for` since your first week of Java, so this lesson is emphatically not "here is a loop." It's "here is what JavaScript's control flow does *differently*, and — the part nobody teaches — how to choose the construct that says what you actually mean." Because that's the real skill at this rung. Any of these will *work*; the question is which one a future reader (often you, in six months) can understand at a glance. There are three specific traps to defuse — `switch`'s fall-through, `for...in` on arrays, and the reflex to hand-crank an index loop when a clearer construct exists — and one habit to build: reaching for the loop, or the non-loop, that states your intent.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How does `if`/`else if`/`else` work in JavaScript, and what does *truthiness* have to do with the condition? Why always use braces?
2. What is the `switch` fall-through trap, when is fall-through actually *useful*, and when does `switch` beat a chain of `else if`?
3. What are the loops — `for`, `while`, `for...of`, `for...in` — and which one do you reach for by default?
4. Why is `for...of` the workhorse, and why is `for...in` a trap on arrays specifically?
5. What do `break` and `continue` do, and how do you *choose a loop with intent* — including recognizing when the answer is "don't loop at all"?

---

## `if` / `else if` / `else` — with a truthiness twist

> **`if (condition)` — but in JavaScript the condition doesn't have to be a boolean. What actually happens to whatever you put in the parentheses?**

It gets coerced by the **truthiness** rules from [Chapter 2](../../02_values_and_types/index.md). `if (x)` runs the block when `x` is *truthy* and skips it when `x` is *falsy* — and the falsy set is exactly six values: `false`, `0`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy, including `"0"`, `"false"`, `[]`, and `{}` (empty array and empty object are both truthy — a classic surprise). So these read naturally:

```js
if (myUser.name) { … }      // runs when name is a non-empty string
if (items.length) { … }     // runs when the array isn't empty (length 0 is falsy)
if (!error) { … }           // runs when there's no error
```

The structure itself is ordinary — `if`, then zero or more `else if`, then an optional `else`, evaluated top to bottom, first match wins:

```js
if (score >= 90) {
  grade = "A";
} else if (score >= 80) {
  grade = "B";
} else {
  grade = "C";
}
```

Two habits worth fixing now. First, **always use braces**, even for a one-line body. JavaScript lets you omit them (`if (x) doThing();`), and it's a genuine hazard — the famous "goto fail" security bug in Apple's SSL code came from a stray brace-less line that *looked* guarded but wasn't. The keystrokes you save aren't worth the class of bug you open; brace everything. Second, prefer **guard clauses** — early returns for the exceptional cases — over deep nesting, so the happy path stays flat:

```js
function processUser(myUser) {
  if (!myUser) return;             // bail early…
  if (!myUser.isActive) return;    // …and again, keeping the rest un-nested
  // main logic here, at the top indent level, easy to read
}
```

A wall of nested `if`s marching rightward across the screen is a smell; guard clauses keep the real work at the left margin where you can see it.

---

## `switch` — and the fall-through trap

> **When you're branching on many exact values of *one* variable, a tower of `else if` gets repetitive. `switch` is the tool — but it has a trap that will bite you exactly once. What is it?**

`switch` compares one value against a series of `case` labels using strict `===` (no coercion — good), and runs the matching branch. The trap is what happens when a branch *ends*:

```js
switch (role) {
  case "admin":
    console.log("full access");
  case "editor":
    console.log("can edit");
    break;
  case "viewer":
    console.log("read only");
    break;
  default:
    console.log("no access");
}
```

Run it with `role = "admin"`. It prints **both** `"full access"` *and* `"can edit"`. That's **fall-through**: once a `case` matches, execution keeps running straight down into the *following* cases until it hits a `break` (or the end of the switch). The missing `break` after `"admin"` let it fall into `"editor"`. This is inherited from C — Java does it too — and it's the number-one `switch` bug: forget a `break`, get a branch you didn't ask for. The fix is the discipline of **ending every case with `break`** (or a `return`, if you're inside a function).

> **So fall-through is always a mistake?**

No — and this is the one time it's a feature. *Intentional* fall-through, with empty cases stacked together, is the clean way to say "any of these values, same handling":

```js
switch (day) {
  case "sat":
  case "sun":
    console.log("weekend");
    break;
  default:
    console.log("weekday");
}
```

`"sat"` falls through into `"sun"`'s body because you *meant* it to — grouping labels. That's legitimate and readable. The rule, then: every case either ends in `break`/`return`, or is deliberately empty to group with the next. Anything else is the trap.

When does `switch` beat `else if`? When you're matching one variable against many *constant* values — it's flatter and signals "dispatch on this one thing" clearly. When your conditions are *ranges* or involve different variables (`score >= 90`), `else if` is the honest choice, because `switch` only does equality. (And for pure value-to-value mapping, a plain object lookup — `const label = labels[key]` — is often cleaner than either; you'll feel that once objects land in Chapter 5.)

---

## The loops — and choosing among them

> **JavaScript has four looping constructs. What are they for, and which is your default?**

Here's the whole family at a glance, then each in turn:

- **`for`** — the classic C-style counter loop, for when you need explicit index control.
- **`while`** / **`do...while`** — repeat while a condition holds, when you don't know the count up front.
- **`for...of`** — iterate the *values* of an iterable. **This is your default.**
- **`for...in`** — iterate the *keys* of an object. Narrow, and a trap on arrays.

### `for` and `while` — the ones you already know

The C-style `for` is exactly the Java loop, with one difference you already internalized two lessons ago — the counter is **`let`, never `var`**, so each iteration gets its own binding:

```js
for (let i = 0; i < 5; i++) {
  console.log(i); // 0 1 2 3 4
}
```

Use it when you genuinely need the index, or non-trivial stepping (`i += 2`, counting downward). `while` runs while its condition is truthy; `do...while` is the rare variant that runs the body *once before* checking, for when you need at least one pass:

```js
let n = readSomething();
while (n !== null) {   // stop when the condition goes falsy
  process(n);
  n = readSomething();
}
```

### `for...of` — the one you'll reach for

> **Most of the time you don't care about the index — you just want each *item*. Why write index bookkeeping at all?**

You shouldn't. `for...of` walks the **values** of any iterable — arrays, strings, `Map`s, `Set`s — and hands them to you directly, no index, no `array[i]`:

```js
const names = ["Ada", "Grace", "Linus"];
for (const name of names) {
  console.log(name); // "Ada", "Grace", "Linus" — the values themselves
}

for (const char of "hi") {
  console.log(char); // "h", "i" — strings are iterable too
}
```

Notice `const name` — each pass gets a fresh binding it never reassigns, so `const` is correct and honest. This is the loop you reach for by default, because it says exactly what you mean ("do this for each item") with nothing extra to get wrong — no off-by-one, no `< length`, no `[i]`. When you *do* need the index alongside the value, ask for it explicitly with `.entries()` and destructuring (Chapter 5's tool, previewed):

```js
for (const [i, name] of names.entries()) {
  console.log(`${i}: ${name}`); // "0: Ada", "1: Grace", "2: Linus"
}
```

### `for...in` — the trap

> **There's a loop that *looks* purpose-built for arrays: `for (const i in names)`. Run it. Why is it a bug waiting to happen?**

Because `for...in` doesn't do what its shape suggests. It iterates the **keys** (property names) of an object, and it has three properties that make it wrong for arrays:

```js
const names = ["Ada", "Grace"];
for (const i in names) {
  console.log(i, typeof i); // "0" string, "1" string — KEYS, and they're strings!
}
```

1. It yields **keys, not values** — so you get `"0"`, `"1"`, not `"Ada"`, `"Grace"`.
2. Those keys are **strings**, not numbers — so `i + 1` would give `"01"`, not `1` (the `+` string trap from last lesson, sprung).
3. It walks **inherited enumerable properties** too, and its **order isn't guaranteed** — so a stray property added to the array (or its prototype) shows up in your loop.

`for...in` was designed for iterating the keys of a plain **object**, and even there the modern habit is usually `Object.keys(obj)` (Chapter 5) fed to a `for...of`, which sidesteps the inheritance issue. So the clean division to memorize: **`for...of` for values (arrays, strings, sets); `for...in` only for object keys, and rarely even then; never `for...in` on an array.** If you catch yourself writing `for...in` over an array, you wanted `for...of`.

---

## `break` and `continue`

> **You're mid-loop and you either want to stop entirely or skip just this one. What are the two words?**

`break` exits the loop immediately — done, move on past it. `continue` skips the rest of the *current* iteration and jumps to the next one:

```js
for (const n of numbers) {
  if (n < 0) continue;  // ignore negatives, go to the next n
  if (n > 100) break;   // stop the whole loop once we exceed 100
  console.log(n);
}
```

Both read clearly and both are fine. There's also a rarely-seen feature — **labels** — that let `break`/`continue` target an *outer* loop from inside a nested one (`break outer;`). You'll meet it once a year, and its appearance is usually a hint that the nested loops want to be pulled into a well-named function with an early `return` instead. Recognize labels; reach for them almost never.

---

## Choosing a loop with intent

> **You need to walk a collection. `for`, `while`, `for...of`, and — coming in Chapter 6 — `map`/`filter`/`reduce` could all do it. How do you pick?**

This is the punchline of the whole lesson, so slow down for it. A loop is a *how*; the reader wants the *what*. Pick the construct whose very name announces your intent:

- **Building a new array from an old one?** That's `map` (Chapter 6), not a `for` loop with `push`. `names.map(n => n.toUpperCase())` says "transform each" in a way a hand-rolled loop buries.
- **Keeping only some items?** That's `filter`. **Folding a collection down to one value** (a sum, a max)? That's `reduce`.
- **Just visiting each value for a side effect** (logging, calling something)? That's `for...of`.
- **Genuinely need the index, or custom stepping, or to `break` early**? *Now* the C-style `for` earns its place.
- **Looping an unknown number of times until a condition flips?** `while`.

The reason this matters isn't purity — it's that the intention-revealing choice is *readable*. When a colleague sees `.filter(...)`, they know instantly you're selecting a subset; when they see a `for` loop with an `if` and a `push` inside, they have to *read the body* to reconstruct that you were... selecting a subset. The higher-level construct carries the meaning in its name. You'll learn `map`/`filter`/`reduce` properly in [Chapter 6](../../06_arrays_and_collections/index.md); for now, plant the instinct: **before you write a manual loop, ask whether a named transformation says it better.** Very often the best loop is the one you don't write.

---

## The mental model to keep

> **Branch with `if`/`else if`/`else` (the condition is coerced by truthiness; always brace; prefer guard-clause early returns to deep nesting) or with `switch` for one variable against many constants — minding the fall-through trap, where a missing `break` runs into the next case (and stacking empty cases is the one *good* use of fall-through). For looping, `for...of` is your default — it hands you *values* directly, no index bookkeeping — while the C-style `for` is for real index control, `while` for unknown counts, and `for...in` is reserved strictly for object *keys* (it yields string keys and inherited props, so it's a trap on arrays). `break` stops, `continue` skips. Above all, choose the construct that states your intent — and remember the best loop is often a named transformation (`map`/`filter`/`reduce`, Chapter 6) that you write instead of a loop at all.**

The reflex: *reach for `for...of` by default; drop to C-`for` only when you truly need the index; never loop an array with `for...in`; and ask whether `map`/`filter`/`reduce` says it better before writing any loop.*

---

## Exercises — show me

Do these in a `.js` file run with `node` (or a REPL) and show me the output. Where a trap is involved, predict the result *before* running.

1. **(Q1)** Write an `if`/`else if`/`else` that maps a numeric `score` to a letter grade. Then show me one `if` whose condition is *not* a boolean (e.g. `if (items.length)`) and tell me which values would make it skip — name all six falsy values from memory.
2. **(Q1)** Show me a function that uses two guard-clause early returns to keep its main logic un-nested. Then argue why braces-on-every-`if` is worth the keystrokes.
3. **(Q2)** Reproduce the fall-through bug: a `switch` missing a `break` that prints two branches for one input. Fix it. Then write a *second* switch that *uses* fall-through on purpose (stacked empty cases) to group "sat"/"sun" as "weekend". Explain the difference between the bug and the feature.
4. **(Q3, Q4)** Take an array of names. Print each with `for...of`, then print each *with its index* using `.entries()`. Then loop the same array with `for...in` and show me it yields `"0"`, `"1"` as *strings*. State the one-line rule for when each of the three is appropriate.
5. **(Q5)** Write a `for...of` that uses `continue` to skip negative numbers and `break` to stop once a value exceeds 100. Then take a plain `for` loop that builds an uppercased copy of an array with `push`, and tell me (no code needed yet) which Chapter 6 method would replace it and why that method reads more clearly.
