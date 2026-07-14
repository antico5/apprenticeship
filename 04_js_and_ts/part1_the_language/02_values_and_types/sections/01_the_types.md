# The types — everything is one of eight things

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 2: Values & types · reading time ~20–35 min · run every example.*

In Java, a value's type is bolted to its variable. `String name` can hold a string and nothing else; the compiler stops you if you try to slot an `int` in there. The type lives on the *box*.

JavaScript flips that. The type rides with the *value*, not the box. A variable is just a name you can point at anything — a string now, a number a line later, `undefined` if you read it before you assign. So "what type is this?" stops being something you can read off the declaration (there *is* no declaration type) and becomes a question you ask the *value*, while the program is running.

That sounds like chaos, and sometimes it is — which is exactly why TypeScript, later in this layer, bolts the types back on. But underneath the freedom sits a surprisingly small, knowable system: **every value in JavaScript is exactly one of eight kinds of thing.** Seven are "primitives" — the atoms. The eighth, `object`, is everything built out of atoms. Learn those eight and their one operator, `typeof`, and you can always answer "what am I holding?"

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What are the eight types every JavaScript value is one of — the seven primitives and `object`?
2. What does `typeof` report for each — and the two cases where it lies?
3. What's the difference between a primitive and an object, and why does copying one behave differently from copying the other?
4. `null` vs `undefined`: what does each *mean*, and which one shows up when?
5. Why do `bigint` and `symbol` exist, and when will you actually meet them?

---

## The whole set: seven primitives and object

> **Type `typeof 42` into your REPL. It answers `"number"`. What's the full list of answers it could possibly give?**

Short — which is the good news. Here is every type, with a literal you can type right now:

| Type | Example literal | What it's for |
|---|---|---|
| `string` | `"hello"`, `'hi'`, `` `hey` `` | text |
| `number` | `42`, `3.14`, `-0.5` | every number (next section) |
| `boolean` | `true`, `false` | yes / no |
| `undefined` | `undefined` | "no value has been set" — the language's absence |
| `null` | `null` | "no value, on purpose" — your absence |
| `bigint` | `9007199254740993n` | integers too big for `number` |
| `symbol` | `Symbol("id")` | guaranteed-unique labels |
| `object` | `{}`, `[]`, `function(){}`, `new Date()` | anything with structure |

The first seven are **primitives**: single, indivisible values. The eighth, **object**, is the catch-all for anything with internal structure — plain objects `{...}`, arrays `[...]`, functions, dates, regexes, `Map`s. If it isn't one of the seven primitives, it's an object. (Yes, functions are objects; `typeof` singles them out — hold that thought for one paragraph.)

That's the entire type system. Notice what is *not* on it: no separate `char`, `int`, `float`, `double`, `array`, or `date` type. Those are either folded into the eight above (all numbers are `number`) or built on top of `object` (an array is an object).

## typeof: asking a value what it is — and its two lies

`typeof` is a unary operator: it takes any value and hands back a **string** naming its type. (Parentheses are optional — `typeof 42` and `typeof(42)` are the same — but most people write it without.)

```js
typeof "hello"        // "string"
typeof 42             // "number"
typeof true           // "boolean"
typeof undefined      // "undefined"
typeof 10n            // "bigint"
typeof Symbol("x")    // "symbol"
typeof {}             // "object"
typeof function () {} // "function"
```

That's eight possible return strings. But two of them will trip you, so meet them deliberately:

```js
typeof null           // "object"   ← lie #1
typeof []             // "object"   ← arrays report as object
```

**`typeof null` is `"object"` — and that is a bug.** A genuine one, from JavaScript's first week in 1995, now permanent because fixing it would break too much of the web. `null` is its own primitive type; `typeof` just misreports it. You don't reason about it — you memorize it.

**`typeof []` is `"object"` too**, because arrays genuinely *are* objects. So `typeof` can never tell you "this is an array." When you need that, there's a dedicated check: `Array.isArray([])` → `true`. Note it and move on.

The one *useful* special case:

```js
typeof function () {} // "function"
```

Functions are objects, but `typeof` gives them their own answer — because "is this thing callable?" is a question you ask so often that a shortcut earns its keep. That one's a convenience, not a lie.

So `typeof`'s eight answers are `"string"`, `"number"`, `"boolean"`, `"undefined"`, `"bigint"`, `"symbol"`, `"object"`, `"function"`. The whole gotcha is the two gaps: there is **no `"null"`** and **no `"array"`**.

## Primitive vs object: value vs reference (a first taste)

> **Two variables both hold `"hello"`. Are they "the same"? Two variables both hold `{ name: "Ada" }`. Are *those* the same? The answers differ — and that difference is one of the most important things in the language.**

Primitives compare and copy by their **value**. There's nothing to a string but its contents:

```js
const a = "hello";
const b = "hello";
a === b;   // true — same value, done
```

Objects compare and copy by **reference** — by identity, not by contents:

```js
const x = { name: "Ada" };
const y = { name: "Ada" };
x === y;   // false — two different objects, even with identical contents

const z = x;
z === x;   // true — z is the SAME object, not a copy

z.name = "Grace";
x.name;    // "Grace" — z and x are two names for one object
```

Read that twice. `x` and `y` look identical but are two separate objects sitting at two separate addresses, so `===` is `false`. When you write `const z = x`, you copy the *reference* — the address — not the object; now `z` and `x` point at the one object, and a change through either name is visible through the other.

This is the single biggest "wait, *what*?" for anyone coming from value-thinking, and it explains behavior you'll hit constantly: passing an object into a function lets that function mutate your original, while passing a number never can. The full mechanics — how assignment, function arguments, and equality all flow from this one fact — are [Chapter 5, Objects](../../05_objects/index.md). For now, carry the single sentence: **primitives copy by value, objects copy by reference.**

## null vs undefined: two flavors of "nothing"

Java gave you one `null`. JavaScript has two "empty" values, and the distinction is real once you see it.

- **`undefined`** is the language saying *"nothing has been put here yet."* It appears on its own, automatically:
  - a variable declared but not assigned — `let x;` leaves `x` as `undefined`
  - a property that doesn't exist — `myUser.middleName` is `undefined`
  - a function argument you didn't pass
  - a function that returns nothing (no `return`, or a bare `return`) — the call evaluates to `undefined`
- **`null`** is *you* saying *"nothing here, on purpose."* It essentially never appears unless a programmer — you, or the author of some API — wrote it. It's a deliberate, intentional empty.

A rule of thumb that keeps you sane: **`undefined` is absence by default; `null` is absence on purpose.** When *you* want to mark "no value yet," modern JavaScript mostly just uses `undefined` and reserves `null` for talking to things that speak it. JSON has `null` but no `undefined`; `document.getElementById(...)` returns `null` when nothing matches; a regex `.match(...)` returns `null` on no match. So you'll *read* `null` from the outside world constantly and *write* it rarely. Don't agonize over which to assign — but do learn to hear what each one is telling you when it turns up.

One knot to file away for the last section of this chapter: they are *loosely* equal to each other but strictly different.

```js
null == undefined    // true
null === undefined   // false
```

That's the one place the "always `===`" rule (coming in [section 4](./04_truthiness_and_equality.md)) has a famous, deliberate exception.

## bigint and symbol: the two you'll rarely type

You met all eight for completeness, but two barely surface in everyday work. Recognize them; don't memorize them.

- **`bigint`** exists because the ordinary `number` can only hold integers *exactly* up to about 9 quadrillion (the next section explains why). Past that ceiling you need `bigint`: write an integer with an `n` suffix — `9007199254740993n` — and it stays exact, arbitrarily large. You reach for it for huge IDs (some databases hand back 64-bit integers), high-precision counters, or cryptography. You cannot mix it with `number` in arithmetic — `1n + 1` throws a `TypeError` — and that hard wall is deliberate, so an approximate `number` can never silently corrupt an exact `bigint`. Most apps never need it.
- **`symbol`** is a value whose entire purpose is to be *unique*: every `Symbol()` you create is guaranteed unequal to every other, even `Symbol("id") !== Symbol("id")`. They serve as collision-proof object keys and as the hooks for a few language-level protocols (you'll meet `Symbol.iterator` when [iterables](../../06_arrays_and_collections/index.md) come up). You'll almost never *create* one early on; you'll *see* them in library code. File it under "so that's what that is."

---

## The mental model to keep

> **The type rides the *value*, not the variable. Every value is exactly one of eight things — seven primitive atoms (`string`, `number`, `boolean`, `undefined`, `null`, `bigint`, `symbol`) and `object` for everything with structure. Ask any value what it is with `typeof`, remembering its two gaps: it says `"object"` for `null` and for arrays, and `"function"` for functions. Primitives copy and compare by *value*; objects copy and compare by *reference*, so two identical-looking objects are not equal. And `undefined` is the machine's "nothing yet," while `null` is a human's "nothing on purpose."**

---

## Exercises — show me

Open a `node` REPL (or the browser console) and *type* these. Predicting each answer before you hit Enter is the whole point — a wrong prediction is the most useful thing that can happen here.

1. **(Q1, Q2)** Run `typeof` on one value of each type: a string, a number, `true`, `undefined`, a `10n` bigint, `Symbol("x")`, `null`, `{}`, `[]`, and `function () {}`. Read me the eight distinct strings it can return, and point at the two answers that surprised you.
2. **(Q2)** *Without running them first*, predict `typeof null`, `typeof []`, and `Array.isArray([])`. Then run them. Explain in one sentence why `typeof` alone can't tell you "this is an array."
3. **(Q3)** Type it out: `const x = { n: 1 }; const y = { n: 1 }; x === y`. Then `const z = x; z === x`. Then `z.n = 99; x.n`. Explain out loud why the first is `false`, the second `true`, and why changing `z` changed `x`.
4. **(Q3)** Contrast it with primitives: `const a = "hi"; const b = "hi"; a === b`. Why is this `true` when the object version was `false`? Say the one-sentence rule.
5. **(Q4)** Produce an `undefined` four different ways *without typing the word `undefined`*: an unassigned `let`, a missing object property, a function with no `return`, and a not-passed argument. Then produce a `null` — and explain why you had to *write* it while the `undefined`s appeared on their own.
6. **(Q4)** Predict, then run: `null == undefined` and `null === undefined`. In one line, what does the difference tell you about what each value *means*?
7. **(Q5)** Run `Symbol("id") === Symbol("id")` and `1n + 1`. Explain what each result — a `false`, and a `TypeError` — is protecting you from.
