# Operators — arithmetic, logic & the modern glue

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 3: Variables, operators & control flow · reading time ~20–35 min · run every example.*

Operators look like the part you can skim. You've added numbers since grade school and written `&&` since your first `if` in Java — what's to learn? More than you'd think, because JavaScript's operators carry meanings the ones you know don't. `+` is secretly two operators wearing a trench coat, and it coerces types out from under you. `&&` and `||` don't return `true`/`false` — they return one of their *operands*, which sounds like trivia until you realize it's the basis of half the idioms in real code. And there's a small family of newer operators — `??`, `?.`, `?:` — that didn't exist when you learned to program and that you'll now type dozens of times a day; they're the glue that holds modern JavaScript together. This is where "I know operators" becomes "I know *JavaScript's* operators."

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What's different about JavaScript arithmetic — division, the string-`+` coercion trap — coming from Java?
2. Beyond `===` (which you met in Chapter 2), what does the rest of the comparison family do, and why is coercion lurking in it too?
3. What do `&&`, `||`, and `!` actually *return* — and why isn't it always a boolean?
4. What is *short-circuit evaluation*, and how do you use it deliberately as control flow?
5. Why does `||` for default values sometimes hand you the wrong answer, and how does `??` fix it? When do you use each?
6. What do optional chaining `?.` and the ternary `?:` do, and what do they let you stop writing?

---

## Arithmetic — familiar, with two traps

> **`+ - * / %` are exactly what you think. So where does JavaScript surprise a Java programmer?**

Two places, and both have bitten everyone.

First, **division is always floating-point.** In Java, `7 / 2` is `3` — integer division truncates. In JavaScript there's only one number type (Chapter 2), so `7 / 2` is `3.5`, always. If you want the Java behavior you ask for it explicitly with `Math.floor(7 / 2)` or `Math.trunc(7 / 2)`. This catches transplants constantly; burn it in now.

```js
console.log(7 / 2);            // 3.5   (not 3)
console.log(Math.floor(7 / 2)); // 3
console.log(7 % 2);           // 1     remainder — the modulo you know
console.log(2 ** 10);         // 1024  exponent (** is "to the power of")
```

Second — and this is the real landmine — **`+` is overloaded onto strings, and it wins.** If *either* operand is a string, `+` becomes concatenation and coerces the other side to a string:

```js
console.log(3 + 4);     // 7    — both numbers, arithmetic
console.log("3" + 4);   // "34" — one string, so concatenation
console.log(3 + "4");   // "34" — same
```

That `"34"` is a bug you *will* ship, most often when a number arrives from an input field or an API as a string and you add to it expecting math. The other arithmetic operators don't do this — they have no string meaning, so they coerce *toward* numbers instead: `"3" * 4` is `12`, `"10" - 1` is `9`. So `+` is the odd one out, and the fix is to coerce on purpose (`Number(value)`) before you do math. `++` and `--` (increment/decrement) work exactly as in Java, including the pre- vs post- distinction, and you'll mostly meet them as loop counters.

---

## Comparison — and the coercion you already agreed to avoid

> **Chapter 2 sold you on `===` over `==`. What about `<`, `>`, `<=`, `>=` — do they have the same coercion problem?**

They do, and you can't opt out of it the way you can with `===`. Chapter 2's rule stands and is worth restating because it's the highest-value habit in the language: **always use `===` and `!==`** (strict, no coercion) and never `==`/`!=` (loose, coerces, full of surprises like `"" == 0` being `true`). If that's hazy, reread [Chapter 2](../../02_values_and_types/index.md) before continuing — everything here assumes it.

The *ordering* comparisons — `<`, `>`, `<=`, `>=` — have no strict variant, and they happily coerce:

```js
console.log(10 > 5);     // true
console.log("10" > 5);   // true  — the string "10" is coerced to a number
console.log("10" > "5"); // false — TWO strings, so it compares alphabetically!
```

Read that last one twice. When both sides are strings, `>` compares them *character by character, like a dictionary* — and `"1"` comes before `"5"` alphabetically, so `"10"` is "less than" `"5"`. This is why a list of "numbers" that are secretly strings sorts as `1, 10, 2, 20, 3`. The lesson isn't a table of coercion rules to memorize — it's: **keep your types honest.** Compare numbers with numbers and strings with strings, coerce deliberately at the boundary where data enters, and these traps never get a chance to fire. (This is a large part of *why* TypeScript exists, and Part 3 will make "keep your types honest" something the compiler enforces for you.)

---

## Logical operators — they return operands, not booleans

> **`&&`, `||`, `!` — logical AND, OR, NOT. In Java these produce `true` or `false`. Run this. What does JavaScript actually give back?**

```js
console.log(true && "hello"); // "hello"  — not `true`?!
console.log("" || "fallback"); // "fallback"
console.log(0 && 99);          // 0
```

Here's the mental shift. `!` behaves as you expect — it always returns a real boolean (`!true` is `false`, `!0` is `true`). The double-bang `!!x` is a common idiom for "coerce anything to its true/false essence" — `!!"hello"` is `true`, `!!0` is `false`, `!!null` is `false`.

But `&&` and `||` do **not** return booleans. They evaluate their operands using the truthy/falsy rules from Chapter 2 and return **one of the operands themselves, unchanged:**

- **`a && b`** — if `a` is *falsy*, stop and return `a`; otherwise return `b`. So `&&` gives you the **first falsy operand, or the last one** if all are truthy.
- **`a || b`** — if `a` is *truthy*, stop and return `a`; otherwise return `b`. So `||` gives you the **first truthy operand, or the last one** if all are falsy.

That "stop and return" is the second half of the idea, and it has its own name.

---

## Short-circuit evaluation — logic as control flow

> **In `a && b`, if `a` is already falsy, does JavaScript bother evaluating `b`?**

No — it stops. That's **short-circuit evaluation**: `&&` and `||` evaluate left to right and quit as soon as the answer is settled. `a && b` never touches `b` if `a` is falsy (the result is already decided). `a || b` never touches `b` if `a` is truthy. And "never touches" is load-bearing — if `b` is a function call with side effects, it simply doesn't happen.

This turns the logical operators into compact control flow, and you'll read these patterns everywhere:

```js
// "if myUser exists, read its name" — the && guard against crashing
const name = myUser && myUser.name;

// "use the provided label, or a default" — the || fallback
const label = providedLabel || "Untitled";

// "run this only when logging is on" — && as a mini-if
isDebug && console.log("state:", state);
```

Coming from Java, this reads as almost too clever at first — an expression that quietly returns different-typed things and doubles as an `if`. It's idiomatic and fine in moderation; just don't nest it into puzzles. And notice the `||` fallback there, because it has a famous flaw we're about to fix.

---

## `??` vs `||` — the default-value bug

> **`providedLabel || "Untitled"` looks perfect. What value of `providedLabel` makes it do the wrong thing?**

Any *legitimate* falsy value. Remember Chapter 2: `0`, `""`, `false`, `NaN` are all falsy — and all sometimes perfectly valid data. The `||` fallback can't tell "the caller gave me nothing" from "the caller gave me a real value that happens to be falsy," so it overrides both:

```js
const count = userCount || 10;
// If userCount is 0 — a completely valid count — you get 10. Wrong.

const label = userLabel || "Untitled";
// If userLabel is "" — maybe an intentional empty label — you get "Untitled". Maybe wrong.
```

This ships as a real bug: a quantity of `0` becomes `10`, a volume slider at `0` jumps to the default, a `false` setting flips itself on. The fix is the **nullish coalescing operator, `??`**. It falls back *only* when the left side is **`null` or `undefined`** — genuinely "absent" — and leaves every other value, including falsy ones, alone:

```js
const count = userCount ?? 10;
// userCount === 0  → 0   (kept — it's a real value)
// userCount === undefined → 10  (defaulted — it was actually absent)
```

So the rule of thumb is clean: **use `??` when you mean "default when the value is absent"** — which is what you mean almost every time you write a default. Reach for `||` only in the narrower case where you genuinely want the fallback for *any* falsy value (an empty string counting as "no label," say). When in doubt, `??` is the safer default, because "absent" is what "default" usually means. There's also `??=` (below) for the in-place version.

---

## Optional chaining `?.` — reaching through maybe-missing structure

> **You read `myUser.address.city`. If `address` happens to be `undefined`, what happens — and how much defensive code did you used to write to prevent it?**

It crashes: `TypeError: Cannot read properties of undefined (reading 'city')`. The old defense was a chain of `&&` guards or nested `if`s: `myUser && myUser.address && myUser.address.city`. **Optional chaining, `?.`**, replaces all of that. It reads the property if the thing on its left exists, and short-circuits to `undefined` — instead of throwing — the moment it hits `null` or `undefined`:

```js
const city = myUser.address?.city;
// address exists → the city
// address is null/undefined → undefined, no crash
```

It comes in three forms for the three ways you reach into things:

```js
myUser.address?.city   // property access that might be missing
myUser.getName?.()     // call a method that might not exist
myUser.tags?.[0]       // index into something that might be absent
```

And it pairs perfectly with `??` — "reach in safely, then supply a default if what you got was absent" — which together read almost like an English sentence:

```js
const city = myUser.address?.city ?? "Unknown";
```

That one line — safe navigation plus a default — is one of the most common shapes in a modern codebase. One caution: `?.` is for *legitimately optional* structure. Don't sprinkle it everywhere to silence errors; a `?.` on something that should *always* be present just hides a real bug behind an `undefined`. Use it where absence is a real, expected possibility.

---

## The ternary `?:` — a choice that's an expression

> **You want to pick between two values based on a condition, inline — where a full `if` statement can't go. What's the tool?**

The **ternary operator, `condition ? whenTrue : whenFalse`.** It's the only operator that takes three operands, and its superpower is that it's an **expression** — it *evaluates to* a value — so it fits in places a statement-level `if` never could: inside a `return`, inside a template literal, later inside JSX:

```js
const fee = isMember ? 0 : 20;
const greeting = `Hello, ${myUser.name ?? "friend"}!`;
return count === 1 ? "1 item" : `${count} items`;
```

Use it for choosing between two *values*. Keep it shallow — a ternary nested inside another ternary is a well-known readability crime; when you feel the urge to nest, reach for an `if`/`else if` (next lesson) or a lookup instead. One level, doing one clear either/or, is the sweet spot.

---

## Assignment operators — including the logical ones

> **`total = total + price` is a mouthful you write constantly. What's the shorthand, and is there one for the logical operators too?**

The compound assignment operators combine an operation with the assignment, exactly as in Java: `+=`, `-=`, `*=`, `/=`, `%=`, `**=`. `total += price` *is* `total = total + price`. (Note `+=` inherits the string trap: `sum += "5"` concatenates if `sum` is a string.)

The newer, JavaScript-specific members of the family are the **logical assignment operators**, `??=`, `||=`, `&&=`, and they're genuinely handy for "set this only under a condition":

```js
config.timeout ??= 3000;  // assign 3000 only if config.timeout is null/undefined
options.name ||= "guest"; // assign "guest" only if options.name is falsy
```

`config.timeout ??= 3000` is the tidy way to say "fill in a default if this knob wasn't set" — the same `??` logic from above, applied in place. You'll reach for `??=` most, for exactly that fill-in-the-default job.

---

## The mental model to keep

> **JavaScript's operators do more than arithmetic. `+` is overloaded onto strings and coerces (`"3" + 4` is `"34"`), while `/` is always floating-point and the other operators coerce toward numbers — so keep your types honest, and always use `===`/`!==`. `&&` and `||` don't return booleans; they *short-circuit* and return one of the operands, which is the basis of the `guard &&` and `value ||` idioms. The modern glue is `??` (default only when `null`/`undefined` — safer than `||`, which triggers on any falsy value like `0` or `""`), `?.` (reach through maybe-missing structure without crashing, pairs with `??`), and the `?:` ternary (an inline either/or *expression*, kept shallow). The logical-assignment `??=`/`||=`/`&&=` apply the same conditional logic in place.**

The reflexes to walk away with: *math on a value from outside? coerce it first. Defaulting? `??`, not `||`. Reaching into optional structure? `?.`.*

---

## Exercises — show me

Do these in a `.js` file run with `node` (or a REPL) and show me the output. Predict each result *before* you run it — the surprises are the lesson.

1. **(Q1)** Show me `7 / 2`, then the Java-style integer version. Then show me `"3" + 4`, `3 + "4"`, and `"3" * 4`, and explain why `+` behaves differently from `*` on a string.
2. **(Q2)** Predict and then show the results of `"10" > 5` and `"10" > "5"`. Explain in one sentence why the second one is `false`, and state the one habit that makes this whole category of bug disappear.
3. **(Q3, Q4)** Show me that `true && "hello"` returns `"hello"` and `"" || "fallback"` returns `"fallback"`. State the return rule for each operator, then use short-circuiting to write a one-liner that calls `console.log` *only* when a `isDebug` variable is truthy — and prove the log doesn't fire when it's false.
4. **(Q5)** Reproduce the default-value bug: write `const count = userCount || 10` and show me it wrongly returns `10` when `userCount` is `0`. Fix it with `??`, show `0` surviving, and tell me the exact difference in what `||` and `??` treat as "use the default."
5. **(Q6)** Build a `myUser` object whose `address` is missing. Show me that `myUser.address.city` throws, that `myUser.address?.city` returns `undefined` instead, and that `myUser.address?.city ?? "Unknown"` returns `"Unknown"`. Narrate what each of the two operators contributed to that final line.
6. **(Q6)** Rewrite `let fee; if (isMember) { fee = 0; } else { fee = 20; }` as a single `const` using a ternary. Then use a ternary inside a template literal to print `"1 item"` vs `"3 items"` correctly for a `count` variable.
