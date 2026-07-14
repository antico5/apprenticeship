# Scope & hoisting — why `var` bites

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 3: Variables, operators & control flow · reading time ~20–35 min · run every example.*

Last lesson ended with a promise I asked you to take on trust: *never write `var`.* This lesson is me earning it. We're going to write some `var`, watch it betray us in two classic, ship-a-bug ways, and then watch `const` and `let` quietly close both trapdoors. That's the whole arc — pain first, then the fix, so the fix feels like relief instead of a rule. To get there we need two ideas the previous lesson deliberately left out: **scope** (where a name is visible) and **hoisting** (when a name comes into existence relative to the line that declares it). `var`, `const`, and `let` answer both questions differently, and every one of `var`'s bugs traces back to those differences.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is a *scope*, and what does it mean that `const`/`let` are **block-scoped** while `var` is **function-scoped**?
2. What is *hoisting*, and why can a `var` (or a function) sometimes be used on a line *above* its declaration without an error?
3. Show me the two famous `var` bugs — the variable that leaks out of its block, and the loop that prints the wrong number every time. What causes each?
4. What is the **Temporal Dead Zone**, and why is `const`/`let` throwing a `ReferenceError` a *feature* rather than an annoyance?

---

## Scope — where a name lives

> **You declare a name inside an `if`, or inside a loop body. Can code *outside* those braces see it? Should it be able to?**

A **scope** is simply the region of code where a name is visible. The intuition you want is: a name should live exactly as long as the block that needed it, and no longer. Declare a helper inside an `if`, and once you've left the `if`, that helper should be *gone* — its job is done, and a name that outlives its purpose is just clutter waiting to be misused.

`const` and `let` honor that intuition exactly. They are **block-scoped**: a name they declare is visible only inside the nearest pair of `{ }` — an `if` block, a loop body, a bare `{ }`, a function body — and nowhere else.

```js
if (true) {
  const secret = "only in here";
  console.log(secret); // "only in here"
}
console.log(secret); // ReferenceError: secret is not defined
```

Run it. The second `console.log` *crashes* — and that's correct. You asked for a name that doesn't exist out here, and the engine tells you so, loudly, at the exact line. The block contained the name, just like the braces suggest it should.

Now the same shape with `var`:

```js
if (true) {
  var leaked = "I escaped";
}
console.log(leaked); // "I escaped" — no error, it's just… out here
```

`var` doesn't care about the `if` braces at all. It is **function-scoped**: a `var` is visible throughout the *entire enclosing function* (or the whole file, at top level), no matter how deeply nested the block it was written in. The braces you wrote — the ones that *look* like they contain it — are ignored. `leaked` escaped its block and is now floating in the surrounding scope, available to be read, reassigned, and confused with some other `leaked` fifty lines away. That's leak number one, and it's a direct consequence of function scope.

---

## Hoisting — declarations move to the top

> **This should obviously be an error — you're using `myUser` before you declare it. Run it. Why does it print `undefined` instead of crashing?**

```js
console.log(myUser); // undefined — not an error!
var myUser = "Ada";
console.log(myUser); // "Ada"
```

Welcome to **hoisting**. Before your code runs, the engine does a pass over each scope and "lifts" every declaration to the top of it. With `var`, the *declaration* is hoisted but the *assignment* stays put — so the engine effectively rewrites the snippet above into this:

```js
var myUser;          // hoisted to the top, initialized to undefined
console.log(myUser); // undefined — the name exists, the value doesn't yet
myUser = "Ada";      // the assignment happens here, on its original line
console.log(myUser); // "Ada"
```

So the first `console.log` doesn't crash, because `myUser` genuinely exists by then — it just holds the placeholder `undefined`. And *that* is the second `var` trapdoor: using a variable too early doesn't fail, it silently hands you `undefined`. Silent `undefined` is the worst kind of bug — no error, no stack trace pointing at line 1, just a value that's wrong and a program that limps onward until something downstream breaks in a place that has nothing to do with the actual mistake.

Function *declarations* hoist even more completely — name **and** body — which is genuinely useful and worth knowing:

```js
console.log(add(2, 3)); // 5 — works, even though add is defined below
function add(a, b) {
  return a + b;
}
```

You can call a `function`-declared function before its line in the source, because the whole thing is hoisted. This is the one place hoisting is a feature you'll actually rely on. (Functions declared as `const greet = () => …` do *not* get this — they follow the variable rules below. That distinction is Chapter 4's problem.)

---

## The bug that made the industry switch: the loop

> **Here's the most famous `var` bug in the language. Read it, predict the output, then run it. Did it print what you expected?**

```js
const printers = [];
for (var i = 0; i < 3; i++) {
  printers.push(() => console.log(i));
}
printers[0](); // you'd expect 0…
printers[1](); // …then 1…
printers[2](); // …then 2
```

Run it. It prints **3, 3, 3.**

Every function you stored prints `3`, not `0`, `1`, `2`. Here's why, and it's the two ideas above combined into one disaster. Because `var i` is function-scoped, the *entire loop shares a single `i`* — not one `i` per iteration, but one `i` for the whole loop that gets incremented in place. The three functions you pushed don't capture the *value* of `i`; they capture the *variable* `i` — the one, shared box. By the time you actually call them, the loop has long finished and left `i` sitting at `3`, so all three read the same box and see the same `3`.

(The mechanism by which a function "remembers" a variable from an enclosing scope is called a **closure**, and it's the whole of [Chapter 4](../../04_functions_and_closures/index.md) — so don't worry if the *why* is still hazy. What matters now is the *symptom* and its cure.)

The cure is one keyword. Change `var` to `let`:

```js
const printers = [];
for (let i = 0; i < 3; i++) {
  printers.push(() => console.log(i));
}
printers[0](); // 0
printers[1](); // 1
printers[2](); // 2
```

Now it prints **0, 1, 2** — what any sane person expected. Because `let` is block-scoped, and the loop body is a block, **each iteration gets its own fresh `i`.** There isn't one shared box anymore; there are three, each frozen at the value it had that pass. Each stored function closes over *its own* `i`. Nothing else changed. One keyword turned a baffling bug into correct code — and this exact bug, multiplied across a decade of real programs, is a large part of *why* `let` and `const` were added to the language. You just felt the reason in your hands.

That's also why, all through this chapter, loop counters are `let i` and never `var i`. It isn't style; it's the difference between three boxes and one.

---

## The Temporal Dead Zone — a `let` before its line

> **If `const`/`let` also get hoisted — and they do — then what happens if you use one *before* its declaration line, the way `var` gave you `undefined`?**

You might reasonably expect `const`/`let` to behave like `var` and hand you `undefined`. They don't. They do something far better:

```js
console.log(myUser); // ReferenceError: Cannot access 'myUser' before initialization
const myUser = "Ada";
```

Run it. This time it **crashes**, with a precise, honest message, at the exact line of the mistake. Here's the subtlety worth getting right, because it's widely misremembered: `const` and `let` **are** hoisted — the name `myUser` does exist from the top of the block. But unlike `var`, they are *not* initialized to `undefined` when hoisted. Instead, the name sits in a state the spec calls the **Temporal Dead Zone** (TDZ): it exists, but touching it is an error, from the top of the block until the line that actually declares it runs. Reach into that dead zone and you get an immediate `ReferenceError`.

Read that again, because it inverts your first instinct: the TDZ is not a bug or a limitation — **it is the whole point.** `var` turned "you used this too early" into a silent `undefined` that poisons your program quietly. `const`/`let` turn the identical mistake into a loud crash that points at the exact line, the instant it happens. One of those is a bug you'll hunt for an hour; the other is a bug the language hands you on a plate. The TDZ is `const`/`let` refusing to pretend a not-yet-ready value is ready.

So stack up what `const`/`let` fixed, each fix answering a specific `var` betrayal from this lesson:

| `var` betrayal | `const`/`let` fix |
| --- | --- |
| leaks out of its block (function scope) | block scope — stays where you put it |
| one shared box across a whole loop | a fresh binding per iteration |
| silent `undefined` when used too early | a loud `ReferenceError` (the TDZ) |
| can be redeclared, hiding typos | redeclaration is an error |

Four traps, all closed, by the two keywords you were already told to default to. Last lesson gave you the rule; this lesson gave you the reason. That's the deal this whole curriculum runs on — you never adopt a tool you haven't first felt the need for.

---

## The mental model to keep

> **`const`/`let` are *block-scoped* — a name lives only inside its `{ }` and dies at the closing brace — while `var` is *function-scoped*, ignoring blocks and leaking to the whole function. Every declaration is *hoisted* to the top of its scope, but the kinds differ: `var` hoists initialized to `undefined` (so using it early silently gives `undefined`); `const`/`let` hoist into the Temporal Dead Zone (so using them early *throws*, at the exact line); function declarations hoist name-and-body (so you can call them before they're written). `var`'s function scope and silent-`undefined` hoisting are the source of its two famous bugs — the leaked block variable and the loop that shares one counter — and block scope plus the TDZ are precisely the fixes. That's why the whole industry switched, and why you default to `const`/`let` without thinking.**

---

## Exercises — show me

Do these in a `.js` file run with `node` (or a REPL) and show me the output — several of these only teach their lesson when you watch them misbehave first.

1. **(Q1)** Declare a name with `const` inside an `if (true) { … }` block and try to read it *after* the block. Show me the error. Then do the same shape with `var` and show me that the name survives outside the block. In one sentence: what's the difference between block scope and function scope?
2. **(Q2)** Write three lines: `console.log(x)`, then `var x = 10`, then `console.log(x)`. Predict both outputs before running, then run. Rewrite the engine's hoisted version of your code by hand — where did the declaration go, and where did the assignment stay?
3. **(Q2)** Show me that a `function`-declared function can be called on a line *above* its definition, and that the same code fails if you write the function as `const fn = () => …`. Name what hoisting did differently in the two cases.
4. **(Q3)** Reproduce the loop bug: build an array of three functions with `for (var i …)` that each `console.log(i)`, call all three, and show me `3, 3, 3`. Now change exactly one keyword to make it print `0, 1, 2`, and explain — in terms of "one shared box vs. a fresh box per iteration" — why the single change fixed it.
5. **(Q4)** Trigger the Temporal Dead Zone: read a `const` on the line above its declaration and show me the `ReferenceError`. Then argue the case *for* the TDZ — why is this crash better than the `undefined` that `var` would have handed you? Walk me through what a silent `undefined` would have done to a larger program.
