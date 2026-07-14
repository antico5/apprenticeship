# Numbers & math — one type, and its sharp edges

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 2: Values & types · reading time ~20–35 min · run every example.*

Java made you choose: `int`, `long`, `short`, `byte`, `float`, `double`. Six numeric types, each a different box size, each with its own rules about overflow and casting. JavaScript sweeps all of that away and hands you **one** type — `number` — for every number you will ever write: `3`, `-40`, `3.14159`, a count of users, a price, a timestamp. One type. It is genuinely simpler, and about 95% of the time it just works.

The other 5% is where this section lives — because that single type is a *floating-point* number, and floating point has famously sharp edges. The day `0.1 + 0.2` prints `0.30000000000000004`, you'll wonder whether the language is broken. It isn't; it's doing precisely what Java's `double` does too. JavaScript just makes you meet the edge sooner, because you can't dodge it by reaching for a different integer type — there is no other type. So: learn what the one number really is, learn its three strange values (`NaN`, `Infinity`, and the money problem), and learn the small set of conversion and `Math` tools you'll use every day.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why is there only one number type — and what actually is it under the hood?
2. What are `NaN` and `Infinity`, where do they come from, and why is `NaN === NaN` false?
3. Why does `0.1 + 0.2` not equal `0.3`, and what do you do about money?
4. When do you use `Number()` vs `parseInt()`/`parseFloat()` to turn text into a number?
5. What's in `Math`, and how do you round, clamp, and get a random integer?
6. What's the five-minute version of `Date` — and why does everyone reach for a library?

---

## One type, and what it really is

> **Are `5` and `5.0` the same value or different? Type `5 === 5.0`.**

`true`. There is no separate integer and float in JavaScript; `5` and `5.0` are the identical value. Every `number` is a **64-bit floating-point number** — specifically an IEEE 754 "double," the exact same format as Java's `double` or C's. That's the thing to internalize: JavaScript didn't invent a weird number system, it picked the one high-precision format the whole industry already uses and made it the *only* one.

Two consequences fall straight out of "it's a double":

- **Integers are exact — but only up to a point.** A double represents every whole number exactly up to 2⁵³, which the language exposes as `Number.MAX_SAFE_INTEGER` — `9007199254740991`, about nine quadrillion. Below that ceiling, integer math is perfectly reliable. Above it, numbers start skipping — `9007199254740992 + 1` gives `9007199254740992` again, unmoved. That ceiling is exactly *why* `bigint` (last section) exists. For everyday counts, money-in-cents, and array indices, you are nowhere near it.
- **Decimals are approximate.** That's the next heading, and it's the one that ambushes people.

## NaN and Infinity: numbers that aren't quite numbers

Divide by zero in Java and you get an exception. JavaScript doesn't throw — it has *values* for these edges:

```js
1 / 0     // Infinity
-1 / 0    // -Infinity
```

`Infinity` is a legitimate `number` you can compare against (`score < Infinity`), and it's what you get from division by zero or from overflow (`1e308 * 10`).

```js
0 / 0          // NaN
"abc" * 2      // NaN
Number("hi")   // NaN
```

`NaN` — "Not a Number" — is the number type's way of announcing "this arithmetic made no sense." Note the irony from last section: `typeof NaN === "number"` — it's the *error value of the number type*. In practice you'll meet it most often not from wild math but from a failed string-to-number conversion.

`NaN` has one property that trips absolutely everyone, so meet it now:

```js
NaN === NaN    // false
```

**`NaN` is the only value in the language that is not equal to itself.** So you can *never* test for it with `===`. To ask "is this `NaN`?", use `Number.isNaN(x)`:

```js
Number.isNaN(0 / 0)   // true
Number.isNaN(42)      // false
```

(There's an older global `isNaN()` that coerces its argument first, and so lies — `isNaN("hello")` is `true` even though `"hello"` is a string, not `NaN`. Always use the `Number.isNaN` version, which only says `true` for actual `NaN`.)

## The 0.1 + 0.2 problem, and money

> **Type `0.1 + 0.2`. Brace yourself.**

```js
0.1 + 0.2           // 0.30000000000000004
0.1 + 0.2 === 0.3   // false
```

This is the single most-memed fact about JavaScript, and it is not a bug — not in JS, not anywhere. The honest one-paragraph *why*: a double stores numbers as *binary* fractions, and just as *decimal* can't write 1/3 exactly (0.3333… forever), *binary* can't write 0.1 or 0.2 exactly. The machine stores the closest binary approximation it can, and when you add two approximations the tiny errors surface around the 17th digit. Java, Python, C#, Go, Swift — every language using IEEE 754 does this identically. JavaScript just shows it to you right at the prompt.

What you actually *do* about it depends on the job:

- **Money: never store it as a float.** This is a hard studio rule. Represent money as an integer count of the smallest unit — **cents**, not dollars. `$19.99` is `1999`. Add, subtract, and compare *cents* (integers, always exact), and divide by 100 only at the moment you *display*. This one habit sidesteps an entire category of accounting bug. (Heavy financial math sometimes wants a dedicated decimal library, but integer cents covers the vast majority of apps.)
- **Display: round with `toFixed`.** `(0.1 + 0.2).toFixed(2)` → `"0.30"`. Note it returns a *string* — it's for showing a number, not for doing more math with it.
- **Comparing decimals: don't use `===`.** Ask "are these close enough?" instead — `Math.abs(a - b) < 1e-9` — whenever two floats have been through arithmetic and you need to know if they're "the same."

## Turning text into numbers

Input from forms, files, and URLs arrives as *strings*. You have three tools to convert, and they differ in strictness — choosing the right one is the whole skill:

- **`Number(str)`** — strict, whole-string: the *entire* string must be a valid number or you get `NaN`.

  ```js
  Number("42")     // 42
  Number("3.14")   // 3.14
  Number("  7 ")   // 7      (surrounding whitespace is fine)
  Number("42px")   // NaN    (any junk poisons the whole thing)
  Number("")       // 0      ← gotcha: empty string is 0, not NaN
  ```

- **`parseInt(str, 10)`** — lenient, integer: reads digits from the *front* and stops at the first non-digit.

  ```js
  parseInt("42px", 10)   // 42   (stops at "p")
  parseInt("3.14", 10)   // 3    (stops at ".")
  parseInt("hello", 10)  // NaN
  ```

  **Always pass the second argument, `10`.** It's the *radix* — the base. Without it, a string like `"077"` could historically be read in a surprising base; `10` says "base ten, please" and removes all doubt. Passing it is a non-negotiable habit.

- **`parseFloat(str)`** — same front-reading leniency, but keeps decimals: `parseFloat("3.14rem")` → `3.14`.

Rule of thumb: **`Number()` when the whole string should be a clean number** — validating a "quantity" field, where junk *should* become `NaN` so you can reject it — and **`parseInt`/`parseFloat` when you want to peel a number off the front of something messy**, like `"42px"` → `42`. There's also a terse shortcut you'll see everywhere: a leading unary `+` does exactly what `Number()` does — `+"42"` → `42`. Recognize it; it's the same strict conversion in fewer characters.

## Math: the toolbox

`Math` is a built-in object that's really just a namespace of number utilities — the direct analog of Java's `Math` class, so this will feel like home. You never construct it; you call its functions and read its constants:

```js
Math.round(2.5)     // 3     nearest integer
Math.floor(2.9)     // 2     always down
Math.ceil(2.1)      // 3     always up
Math.trunc(-2.9)    // -2    chop the decimal (no rounding either way)
Math.abs(-5)        // 5
Math.max(3, 9, 1)   // 9
Math.min(3, 9, 1)   // 1
Math.sqrt(144)      // 12
2 ** 10             // 1024  the exponent operator; Math.pow(2, 10) is identical
Math.random()       // a fresh float in [0, 1) every call
```

The one recipe worth committing to memory is **a random integer in a range**, because `Math.random()` alone only gives you a fraction:

```js
Math.floor(Math.random() * 6) + 1    // a die: an integer 1..6
```

Read it inside-out: `random()` gives `[0, 1)`, times 6 gives `[0, 6)`, `floor` gives an integer `0..5`, and `+1` shifts it to `1..6`. Generalize the shape to any `min`/`max` and you have the utility every project eventually needs.

## A five-minute, honest word on Date

You'll need "what time is it" and "how long between these two moments," and JavaScript's built-in `Date` will do it — awkwardly. Here's the five-minute version that covers the safe part:

```js
const now = new Date();          // this exact moment, as a Date object
Date.now();                      // milliseconds since Jan 1 1970 (a plain number)
const soon = new Date(Date.now() + 60_000);   // one minute from now
```

Timestamp arithmetic is clean: subtract two `Date`s (or two `Date.now()` numbers) and you get the milliseconds elapsed between them. Use that for timing and "is this older than X" checks and you'll be fine.

Everything *else* about `Date` is a known rough edge, and honesty serves you better than a grand tour:

- **Months are 0-indexed.** `new Date(2026, 0, 1)` is January 1st — `0` is January, `11` is December — while *days* of the month are 1-indexed. This single inconsistency has produced more bugs than any other corner of `Date`.
- **Parsing strings is unreliable** across formats and time zones. `new Date("2026-07-14")` and `new Date("07/14/2026")` do not behave the same, and time-zone handling is a genuine minefield.
- **Formatting** — turning a `Date` into "July 14, 2026" or "3 days ago" — is verbose to hand-roll.

So the studio's guidance is blunt: use `Date` for "now" and for timestamp math, and for anything involving parsing, formatting, or time-zone-correct arithmetic, reach for a library — **`date-fns`** is the common, lightweight choice — instead of hand-rolling it. (A modern built-in replacement, **`Temporal`**, is arriving in the language to fix all of this; when it lands in your runtime, prefer it. Until then, don't try to be a hero with `Date`.)

---

## The mental model to keep

> **There is one `number`, and it's a 64-bit float — *exact* for integers up to about nine quadrillion (`Number.MAX_SAFE_INTEGER`, past which you need `bigint`) and *approximate* for decimals (so store money as integer cents, never floats, and compare decimals with a tolerance, not `===`). `Infinity` and `NaN` are real, number-typed values that fall out of edge arithmetic; `NaN` is never equal to itself, so test it with `Number.isNaN`. Convert text with strict `Number()` for a whole clean value, or lenient `parseInt(s, 10)` / `parseFloat(s)` to peel a number off the front. `Math` is your utility namespace. And `Date` exists, is genuinely awkward — 0-indexed months, flaky parsing — so use it for "now" and timestamps and reach for a library for the rest.**

---

## Exercises — show me

Type these into a `node` REPL or the browser console, predicting each result first.

1. **(Q1)** Predict then run: `5 === 5.0`, `0.5 + 0.5 === 1`, and `Number.MAX_SAFE_INTEGER + 1 === Number.MAX_SAFE_INTEGER + 2`. Explain what that last, strange one proves about having *one* number type.
2. **(Q2)** Produce an `Infinity`, a `-Infinity`, and a `NaN`, each from arithmetic (no typing the words). Then show me why `myVar === NaN` can never work, and the correct test that does.
3. **(Q3)** Run `0.1 + 0.2` and read me the result. Now total a two-item cart of `$19.99 + $19.99` two ways: once in dollars as floats, once in integer cents (divide by 100 only to display). Show me which one you'd trust to the penny, and say why.
4. **(Q4)** Feed the string `"42px"` to `Number()`, `parseInt("42px", 10)`, and `parseFloat("42px")`, then feed `"hello"` to all three. Tell me which tool you'd use to validate a "quantity" form field and which to extract a pixel value — and why.
5. **(Q4)** Show that `Number("")` is `0` while `parseInt("", 10)` is `NaN`. Which behavior is safer for validating "the user left this blank," and why?
6. **(Q5)** Write the one-liner that returns a random integer from 1 to 6 inclusive. Run it ten times to prove the range holds, then read it back to me inside-out.
7. **(Q6)** Using `Date.now()`, measure roughly how many milliseconds a small loop takes (record a start, run the loop, subtract). Then tell me, from memory, what month `new Date(2026, 6, 14)` actually represents — and why that's a trap.
