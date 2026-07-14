# Variables — `const`, `let`, and the `var` you'll only read

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 3: Variables, operators & control flow · reading time ~20–35 min · run every example.*

In Java, declaring a variable was mostly about its *type*: `int count = 0;`, `String name = "Ada";`. The type was the ceremony — the compiler's business — and whether the variable could change was an afterthought you rarely spelled out (`final` existed, but who reached for it?). JavaScript flips that emphasis completely. There are no types in the declaration at all; instead, the one thing you're forced to decide, every single time, is **how changeable this name is allowed to be**. That's what `const` and `let` are — not types, but *promises about change*. Getting this one small choice right, by reflex, is the difference between code that reads clearly and code that hides its bugs. And tangled up in it is the single most common confusion beginners have with `const` — one you may have already half-met in Java without noticing.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. In modern JavaScript, which keyword do you reach for by *default*, and what's the one signal that tells you to switch to the other?
2. What exactly does `const` prevent — and what does it *not* prevent? Why can you still `push` to a `const` array and change a `const` object's fields?
3. What is `var`, and why is the correct amount of `var` in code you write **zero** — even though you'll read plenty of it?
4. What are the naming conventions JavaScript code follows, and why does *consistency* matter more than any single rule?

---

## `const` by default

> **You have three keywords to declare a variable — `const`, `let`, `var`. Which one do you type when you don't yet have a reason to prefer another?**

`const`. Always start there. A `const` binding is one you promise never to *reassign*:

```js
const greeting = "hello";
greeting = "hola"; // TypeError: Assignment to constant variable.
```

Run that and read the error — the engine refuses the second line outright. That refusal is the whole value. When a reader sees `const greeting`, they know, without scrolling, that `greeting` means the same thing on line 200 as it did on line 2. It's a fact they can stop tracking. Most variables in a well-written program are exactly this: named once, used, never reassigned. So `const` isn't a restrictive special case — it's the *common* case, and typing it by default makes the rare reassignments stand out.

> **Then when do you reach for `let`?**

When — and only when — you genuinely need to point the name at a *new value* later. The honest signals are things like a counter, an accumulator you build up, or a value you compute in one branch and a different way in another:

```js
let total = 0;
for (const price of [10, 20, 30]) {
  total = total + price; // total is reassigned each pass — let is correct
}
console.log(total); // 60
```

Here `total` *must* change on every iteration, so `let` is honest. Notice the loop variable in `for (const price of …)` is `const`, though — each pass through a `for...of` gets its own fresh `price`, so it's never reassigned *within* a pass. (That "fresh binding each iteration" is a real mechanic, and the next lesson leans on it hard.)

The rule of thumb, then: **`const` unless a line will reassign the name — then `let`.** You'll write `const` perhaps four times for every `let`. If you find yourself typing `let` reflexively, you're carrying a Java-and-C habit where mutable-by-default was the norm; retrain the reflex. A codebase full of unnecessary `let` reads as "any of these might change at any time," which is exactly the uncertainty `const` was invented to remove.

---

## The classic confusion: a `const` object that still changes

> **`const` means constant. So why does this run without complaint?**

```js
const myUser = { name: "Ada" };
myUser.name = "Grace"; // no error?!
console.log(myUser.name); // "Grace"

const scores = [10, 20];
scores.push(30); // also fine?!
console.log(scores); // [10, 20, 30]
```

Run it. Both mutations succeed, and every beginner does a double-take. Didn't we *just* see `const` throw a TypeError? Is `const` a lie?

No — you've hit the most important distinction in this whole chapter, and it's worth slowing down for. `const` protects the **binding**, not the **value**.

Picture the variable as a labelled box that holds an *arrow* pointing at a value living somewhere in memory. There are two completely different things you could do:

- **Reassign the binding** — make the arrow point at a *different* value. `myUser = somethingElse`. This is what `const` forbids.
- **Mutate the value** — leave the arrow alone, reach *through* it, and change the thing it points at. `myUser.name = "Grace"`. `const` says nothing about this at all.

`const myUser` freezes the arrow, not the object. The arrow still points at the same object it always did — that object just has different contents now. For a primitive (`const x = 5`) the distinction is invisible, because numbers and strings can't be mutated in the first place — there's nothing to reach in and change, so freezing the binding effectively freezes everything. But the moment the value is an object or array, the two ideas split apart, and `const` only ever covered one of them.

Here's the callback that should make this click instantly: **you've seen this exact behavior in Java.** `final List<String> names = new ArrayList<>();` — you cannot reassign `names` to a new list, but `names.add("Ada")` works perfectly. Java's `final` on a reference variable freezes the *reference*, not the object it points to. `const` is that same idea, no more and no less. You already understood it; you just didn't have to think about it because you rarely wrote `final`. Now you write its equivalent every line.

> **So how do you actually make a value unchangeable?**

That's a different tool — `Object.freeze()` — and it's a genuine value-level freeze, not a binding-level one:

```js
const config = Object.freeze({ retries: 3 });
config.retries = 5; // silently ignored (or throws in strict mode)
console.log(config.retries); // 3
```

You'll reach for `Object.freeze` rarely, and you'll meet it properly in [Chapter 5](../../05_objects/index.md). Mentioning it now serves one purpose: to prove that "freeze the binding" and "freeze the value" are two separate switches, and `const` is only the first one. Ninety-nine percent of the time `const` is all you want — you're promising *you* won't rebind the name, not defending the object against the universe.

---

## `var` — read it, never write it

> **There's a third keyword, `var`. You'll see it in older code, in Stack Overflow answers from 2014, in tutorials that haven't been updated. What is it, and where does it belong in code you write?**

Nowhere. `var` is the original — the *only* way to declare a variable until 2015, when `const` and `let` arrived and immediately made it obsolete. It still works, because JavaScript never breaks old pages, so the web is full of it and you must be able to *read* it. But there is no situation in modern code where `var` is the right choice, and treating that as an absolute rule will save you from a whole family of bugs.

For now, the practical instruction is simply: **when you see `var`, mentally translate it to `let` (or `const`) and read on; when you write, never type it.** You don't yet need the full story of *why* it's dangerous — and I'm deliberately not giving it here, because it lands far harder as a demonstration than as a warning. The very next lesson does nothing but take `var` out behind the shed: you'll write some, watch it produce two classic bugs with your own eyes, and then watch `const`/`let` delete both. That's the pain-before-abstraction payoff. Until then, trust the rule and know that it's about to be earned.

Three facts to recognize `var` by when you meet it in the wild:

- it can be **reassigned** freely, like `let`;
- it can even be **redeclared** — `var x = 1; var x = 2;` is legal (and a bug magnet);
- it plays by different **scope and hoisting** rules than `const`/`let` — which is the entire subject of the next lesson, and the entire reason it's dangerous.

---

## Naming conventions

> **`const` and `let` decide how *changeable* a name is. What about the name itself — is there a right way to write it?**

There is, and it's near-universal in JavaScript. These aren't rules the language enforces — the engine doesn't care — they're conventions the *whole community* shares, which is exactly what makes them worth following: consistent names let any JS developer read your code at a glance.

- **`camelCase`** for variables and functions: `userName`, `totalPrice`, `isReady`, `calculateTax`. First word lowercase, each subsequent word capitalized. This is the default for almost everything you'll name. (Java did this too, so it should feel like home.)
- **`PascalCase`** for classes and, later, React components: `class UserAccount`, `function Button()`. Capital first letter. The capital is a *signal* — it tells a reader "this is a type / a thing you instantiate or render," not an ordinary value. Respecting that signal matters more once you reach classes and React.
- **`UPPER_SNAKE_CASE`** for true fixed constants, usually module-level configuration: `const MAX_RETRIES = 3;`, `const API_BASE_URL = "https://…"`. Use this sparingly — for values that are genuinely *hardcoded knobs*, not for every `const` (remember, *most* things are `const`, so `const` alone doesn't earn the shouting).
- **A leading underscore** — `_privateish` — is an old convention for "treat this as internal, don't touch it from outside." It's a hint to humans, not real privacy; JavaScript has real private fields now (`#field`, Chapter 7), but you'll still see the underscore in older code.

Two things JavaScript names never use: **`kebab-case`** (`user-name`) — impossible, because `-` is the minus operator, so `user-name` reads as "user minus name" — and a **leading digit** (`2fast`) — a syntax error. You'll see kebab-case constantly in HTML attributes, CSS classes, and filenames; it just can't appear in a JS identifier.

Beyond the casing, the deeper craft is that **names are the cheapest documentation you will ever write.** `const d = u.a.c;` and `const city = myUser.address.city;` compile to the identical program, but only one of them can be understood without a debugger. Prefer names that say what the value *is* (`activeUsers`, `hasPermission`) over names that say what type it is (`arr`, `str`, `obj`) or nothing at all (`temp`, `data`, `x`). Booleans read best as questions: `isLoading`, `hasError`, `canEdit`. This costs you nothing at typing time and repays you every time you — or a teammate — read the line again.

And the meta-point, the one that outranks every specific rule: **within a single codebase, be consistent.** A project where half the booleans are `isX` and half are `xFlag` is harder to read than one that picked either convention and stuck to it. When you join an existing repo, its conventions beat your preferences — match what's there. Consistency is the actual goal; the specific casing is just the vehicle.

---

## The mental model to keep

> **`const` and `let` are promises about *change*, not *type*. Declare `const` by default and downgrade to `let` only when a line will genuinely reassign the name. `const` freezes the *binding* — the arrow from name to value — not the value itself, which is why a `const` object or array can still be mutated (exactly like Java's `final` on a reference). `var` is the pre-2015 keyword: read it in old code, never write it. Name things in `camelCase` (`PascalCase` for classes, `UPPER_SNAKE` for true constants), and let names do the documentation — consistency across the codebase beating any single rule.**

The one-line reflex to walk away with: *type `const`; reach for `let` only when forced; never type `var`.*

---

## Exercises — show me

Do these in a `.js` file run with `node`, or in a REPL, and show me the output. If you can narrate *why* each one behaves as it does, this rung is yours.

1. **(Q1)** Write a snippet with one `const` and one `let` where the `let` is *justified* — a running total or a counter that's genuinely reassigned. Then tell me, in one sentence, the signal that told you the second one couldn't be `const`.
2. **(Q1)** Take a `const`, try to reassign it, and show me the exact error the engine throws. Read the error message aloud — what is it complaining about?
3. **(Q2)** Reproduce the classic confusion: declare a `const` object and a `const` array, then successfully change a field of the object and `push` to the array *without any error*. Now explain to me — using the box-and-arrow picture — why `const` allowed it, and connect it to something you already knew from Java.
4. **(Q2)** Take that same `const` object and wrap it in `Object.freeze(...)`. Try the mutation again and show me that it no longer takes effect. In one sentence: what did `Object.freeze` freeze that `const` didn't?
5. **(Q3)** Find (or write) a snippet using `var`. Rewrite every `var` as `const` or `let` — choosing correctly between them — so the behavior is identical but modern. Tell me your rule for picking which one replaced each `var`.
6. **(Q4)** I'll give you five things to name: a user's login count, whether a form is currently submitting, a class representing a bank account, a hardcoded maximum upload size, and a function that formats a date. Name all five with the right convention, and say what the casing *signals* to a reader in each case.
