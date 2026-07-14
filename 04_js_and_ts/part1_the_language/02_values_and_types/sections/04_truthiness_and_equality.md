# Truthiness & equality — how JavaScript decides what's true

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 2: Values & types · reading time ~20–35 min · run every example.*

Read almost any JavaScript and you'll find conditions with no comparison in them at all:

```js
if (myUser) { /* ... */ }
if (items.length) { /* ... */ }
const name = input || "Anonymous";
```

No `=== true`, no `> 0` — just a value, dropped into a spot that wants a yes/no. That works because JavaScript will quietly convert *any* value into a boolean when a boolean is needed, and it will convert *between* types whenever an operator wants its operands to match. This convenience — **coercion** — is half of what makes JavaScript feel fast to write, and half of what makes it feel treacherous, because the conversions follow rules and the rules have sharp corners: `0 == ""` is `true`, `[] == false` is `true`, and an empty array is "truthy" yet somehow `== false`.

This section is those rules — and, more importantly, the one small discipline that lets you stop memorizing the treacherous half: **always compare with `===`.** Get truthiness and `===` right and the famous "JavaScript is insane" examples turn into trivia you can smile at, instead of bugs you ship.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does it mean for a value to be "truthy" or "falsy," and what is the *complete* list of falsy values?
2. What is implicit coercion, and what are its classic footguns?
3. What's the real difference between `==` and `===`, and why is `===` the rule?
4. Is there ever a defensible use of `==`?
5. When is "falsy" too blunt a test — what does `??` fix that `||` doesn't?

---

## Truthy and falsy: every value has a boolean shadow

> **`if ("")`, `if ("0")`, `if ([])` — which of these run their block? Guess before you read on; at least one will surprise you.**

Whenever a value lands in a boolean context — an `if`, a `while`, the operands of `&&` `||` `!`, a ternary — JavaScript coerces it to `true` or `false`. A value that coerces to `false` is **falsy**; everything else is **truthy**.

The winning move is to memorize the falsy list, because it's *short and closed* — these, and nothing else, are falsy:

- `false`
- `0` (and `-0`)
- `0n` (bigint zero)
- `""` (the empty string)
- `null`
- `undefined`
- `NaN`

**That's the whole list.** Everything *not* on it is truthy — and that "everything" includes several values that *feel* like they should be falsy:

```js
Boolean("0")      // true  — a non-empty string; the character zero
Boolean("false")  // true  — still a non-empty string
Boolean([])       // true  — an empty array is an OBJECT, and objects are truthy
Boolean({})       // true  — an empty object, likewise
Boolean(-1)       // true  — only *zero* is falsy, not "negative"
```

The `[]`-is-truthy one causes real bugs. `if (myArray)` is `true` even for an empty array — so if you meant "does it have any items?", you must ask `if (myArray.length)`. (To *see* any value's boolean shadow, run it through `Boolean(x)`, or the double-bang `!!x`.)

## Implicit coercion: convenient, and full of footguns

Coercion isn't only about booleans. When an operator gets types it didn't expect, JavaScript converts to make the operation work — and those conversions are where the memes come from.

The `+` operator is the ringleader, because it's overloaded: with two numbers it **adds**, but if *either* side is a string it **concatenates**, turning the other side into a string first:

```js
1 + 2        // 3      numbers: addition
1 + "2"      // "12"   a string is present: concatenation
"" + 42      // "42"   the terse "stringify" trick you'll see in the wild
"3" + true   // "3true"
```

Every *other* arithmetic operator (`-`, `*`, `/`, `%`) has no string mode, so it forces both sides to numbers:

```js
"3" * 2      // 6      the string is coerced to a number
"3" - 1      // 2
"abc" - 1    // NaN    the coercion failed, and NaN is the result
```

So `+` is the odd one out, and a string sneaking into a `+` is the usual source of "why is my total the string `"12"` instead of `3`?" Trace that bug back and it's always a string that reached a `+`.

The truly baroque cases — `[] + []` is `""`, `[] + {}` is `"[object Object]"` — are what people mean when they meme about JavaScript. You do *not* need to understand them, and here's the liberating part: **you avoid the entire circus by never *relying* on implicit coercion.** Convert on purpose (`Number(x)`, `String(x)`, from the last two sections), compare with `===`, and these cases simply never arise in your code.

## `==` vs `===`: the one rule that removes the pain

There are two equality operators, and the difference is exactly coercion:

- **`===`** (strict) — "same type *and* same value," with no conversion. If the types differ, the answer is `false`, full stop.
- **`==`** (loose) — coerces the two sides toward a common type *first*, then compares, using a conversion table complicated enough that almost nobody has it fully memorized.

Watch `==` manufacture nonsense:

```js
1 === "1"           // false  — different types, done
1 == "1"            // true   — "1" is coerced to 1
0 == ""             // true
0 == false          // true
"" == false         // true
null == undefined   // true
[] == false         // true   — yes, really
[] == ![]           // true   — the party trick; don't even try to trace it
```

Every one of those `true`s is a lit fuse in real code. The fix is a one-line policy the whole industry has converged on:

**Always use `===` (and `!==`). Never `==`.**

It's the studio default, and your linter will flag `==` for you automatically. The reasoning is simple: `===` has *no* surprising cases — types differ, it's `false`; otherwise it compares the values you can see. You give up nothing (you were converting on purpose anyway) and you delete a whole class of bug. There's no "but sometimes `==` is cleaner" that survives contact with a 2 a.m. debugging session.

## The one `==` some people keep

Honesty, because you *will* see it in real code: there is exactly one `==` idiom with defenders — `x == null`. Because `null == undefined` is `true` and *nothing else* is loosely equal to `null`, the single check `x == null` means precisely "is `x` either `null` or `undefined`?" — a genuinely common question, straight out of [section 1](./01_the_types.md)'s two-flavors-of-nothing.

```js
if (x == null) {
  // runs for null OR undefined, and nothing else
}
```

Know how to *read* it. But you rarely need to *write* it: a strict `x === null || x === undefined` is explicit, and — as the very next heading shows — `??` usually expresses the same intent even better. Plenty of linters forbid even this one exception, which is a defensible call. So: recognize `x == null`, don't reach for it, and let `===` be your reflex everywhere else.

## When falsy is too blunt: a one-line taste of `??`

The `||` operator is the classic way to supply a default:

```js
const name = input || "Anonymous";   // input, unless it's falsy
```

But `||` falls back on *any* falsy value — and that is often wrong. Picture a `qty` that's legitimately `0`, or a note that's legitimately `""`:

```js
const qty = 0;
qty || 10    // 10  ← WRONG: a real, meaningful zero just got replaced
```

The **nullish coalescing** operator `??` fixes exactly this. It falls back *only* when the left side is `null` or `undefined` — not for `0`, `""`, or any other falsy-but-real value:

```js
qty ?? 10    // 0   ← correct: 0 is a real value, so it's kept
```

That distinction — "missing" (`null`/`undefined`) versus merely "falsy" (`0`, `""`, `false`) — is the entire reason `??` exists, and it's the right default when you're supplying a fallback for a value that could legitimately be zero or empty. That's just the teaser; `??` and its cousin `?.` get the full treatment in the [next chapter](../../03_variables_operators_control_flow/index.md).

---

## The mental model to keep

> **In any boolean spot, every value is coerced to `true`/`false` — memorize the short, closed falsy list (`false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`) and treat *everything else* as truthy, empty arrays and objects included. Operators coerce too: `+` concatenates if either side is a string, while other math forces numbers — which is the whole source of the "insane JavaScript" memes, all sidestepped by converting on purpose and never leaning on it. `==` coerces before comparing and its table is a minefield; `===` checks type-and-value with zero surprises, so `===` is the iron rule. The only `==` worth recognizing is `x == null` ("null or undefined"), and `??` is the precise, modern way to say "fall back only when the value is truly missing."**

---

## Exercises — show me

Type these into a `node` REPL or the browser console, predicting each result first.

1. **(Q1)** Run `Boolean(x)` on each of `0`, `""`, `null`, `undefined`, `NaN`, `false`, and then on `"0"`, `"false"`, `[]`, `{}`, `-1`. Sort them into falsy and truthy out loud, then recite the complete falsy list from memory.
2. **(Q1)** With `const items = [];`, show that `if (items)` runs its block but `if (items.length)` does not. Explain in one sentence why "is this array empty?" must ask `.length`.
3. **(Q2)** Predict then run: `1 + "2"`, `"3" * 2`, `"" + 7`, `"abc" - 1`. State the rule that makes `+` behave differently from `-` and `*`.
4. **(Q3)** For each pair, predict *both* `==` and `===` before running: `1` vs `"1"`, `0` vs `""`, `0` vs `false`, `null` vs `undefined`. Tally how many `==` results would have surprised you — that tally *is* the argument for `===`.
5. **(Q3)** Show that `[] == false` is `true` while `[] === false` is `false`. You don't have to explain the coercion path (nobody enjoys it) — just tell me which operator you'll use for the rest of your career, and why.
6. **(Q4)** Write a single `x == null` check and prove it's `true` for both `null` and `undefined` but `false` for `0`, `""`, and `NaN`. Then rewrite the same intent explicitly with `===`.
7. **(Q5)** With `const qty = 0;`, show that `qty || 10` gives `10` but `qty ?? 10` gives `0`. Explain in one line which one you'd want for a "quantity" default, and why `||` is the wrong tool here.
