# Functions as values — the idea that unlocks the rest of JS

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 4: Functions & closures · reading time ~20–30 min · run every example.*

This is the section that separates people who *use* JavaScript from people who *understand* it. The idea is small enough to state in one line — **a function is just a value, like `42` or `"hello"`** — but its consequences are enormous. Because a function is a value, you can store it in a variable (you already did — every function expression in section 1), drop it into an array, pass it to another function, and return it from one. Once that clicks, a huge amount of JS that looks like special magic — the array methods coming in chapter 6, event listeners from Layer 3, the `.then()` of `fetch`, every React hook — turns out to be *the same idea* applied over and over. In Java this was awkward until version 8 forced lambdas in through a side door; in JS it was there from day one, and the whole language is shaped around it.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does "functions are first-class values" actually mean, concretely?
2. How do you pass a function as an argument to another function — and what's the number-one mistake when you do?
3. What is a higher-order function?
4. What is a callback, and why is the pattern *everywhere* in JavaScript?
5. What does it mean to *return* a function from a function, and why would you want to?

---

## "First-class" means: a function goes wherever a value goes

> **You already put a function in a variable. What else can you do with one that you can do with a number?**

Everything. That's what "**first-class**" means — functions get no second-class treatment; anywhere the language accepts a value, it accepts a function. Watch a single function move through every place a `42` could go:

```js
const add = (a, b) => a + b;      // stored in a variable
const ops = [add, (a, b) => a - b]; // stored in an array
const toolbox = { plus: add };     // stored as an object property

ops[0](2, 3);      // 5   ← call it out of the array
toolbox.plus(2, 3); // 5   ← call it off the object
```

Nothing special is happening — `add` is a value that lives in `ops[0]` and `toolbox.plus` the same way a number would. This is the mechanical basis of the whole section. In Java, before lambdas, you couldn't hand someone "a method" as a value; you wrapped it in an object implementing an interface (`Comparator`, `Runnable`) because *only objects* were first-class. JS erased that ceremony: the function itself is the value you pass.

That "store functions in an object" trick has an immediate, everyday payoff — the **dispatch table**. Whenever you're tempted to write a long `switch` that picks *which behavior to run* based on a string, you can instead store the behaviors in an object keyed by that string and look one up:

```js
// The switch you'd reach for out of habit:
function apply(op, a, b) {
  switch (op) {
    case "add": return a + b;
    case "sub": return a - b;
    case "mul": return a * b;
    default: throw new Error(`Unknown op: ${op}`);
  }
}

// The same thing as a dispatch table — data, not control flow:
const ops = {
  add: (a, b) => a + b,
  sub: (a, b) => a - b,
  mul: (a, b) => a * b,
};
ops["add"](2, 3); // 5   ← look up the function by name, then call it
```

The table version is shorter, it's *extensible without editing a function* (add a key to grow the set of operations), and the mapping from name to behavior is now plain data you can iterate over. If your OOP training covered the **Strategy pattern** — swapping interchangeable behaviors behind a common interface — this is that pattern with the interface ceremony deleted, because a function is already a first-class value. You'll see dispatch tables constantly in real code: routing a message type to its handler, mapping an event name to a reaction, choosing a formatter by locale.

---

## Passing a function as an argument (and the bug you'll hit first)

> **If a function is a value, I can pass one into another function — so a function can take a function as a parameter?**

Exactly. And this is the move that unlocks everything downstream:

```js
function applyTwice(fn, x) {
  return fn(fn(x)); // call the passed-in function, on its own result
}

const increment = (n) => n + 1;
applyTwice(increment, 5); // 7   ← increment(increment(5))
applyTwice((n) => n * 2, 5); // 20  ← doubled twice: 5 → 10 → 20
```

`applyTwice` doesn't know or care *what* `fn` does; it just calls whatever function you handed it. You supply the behavior at the call site. That's abstraction of a new kind — not "reuse this data," but "reuse this *shape of operation*, plug in the specific step."

Now the bug — and it is genuinely the number-one beginner mistake in JS, so meet it on purpose. **The function's name is the function; the parentheses *call* it.** You pass the name; you do *not* pass the call:

```js
applyTwice(increment, 5);   // ✓ pass the function itself
applyTwice(increment(5), 5); // ✗ you called increment first; you passed 6, a number
```

`increment(5)` runs *right now* and evaluates to `6`; you've handed `applyTwice` the number `6`, not a function, and the moment it tries `fn(...)` you get `TypeError: fn is not a function`. Say it to yourself every time you pass a callback: **name to pass, parens to call.** This exact mistake will bite you again in event listeners (`onClick={handleClick}`, never `handleClick()`) all through React — same rule, learned here.

---

## Higher-order functions and callbacks — one concept, two names

> **Is there a word for "a function that takes a function"?**

Yes: a **higher-order function** is any function that takes a function as an argument, or returns one, or both. `applyTwice` is higher-order because it takes `fn`. That's the whole definition — no deeper magic, just a name for the pattern you just wrote.

The function you *pass in* — the `increment` you handed to `applyTwice` — has its own name: a **callback**. It's called that because you're not running it yourself; you're giving it to another function so *it* can "call you back" at the right moment — for each item, after a delay, when a click happens, once the data arrives. You provide the *what*; the higher-order function controls the *when* and *how many times*. That inversion is the heart of the idiom.

And "at the right moment" is why callbacks are *everywhere* — you've already been promised most of these:

```js
// Run a callback once per array element (chapter 6 lives here):
["a", "b", "c"].forEach((item) => console.log(item));

// Run a callback later, after a delay:
setTimeout(() => console.log("one second passed"), 1000);

// Run a callback when an event happens (Layer 3's promised click handlers):
button.addEventListener("click", () => console.log("clicked!"));
```

Every one of those is the same shape: a higher-order function (`forEach`, `setTimeout`, `addEventListener`) receiving a callback and deciding when to invoke it. This is also the concept the async chapter is built on — the whole "callbacks → callback hell → Promises → `async`/`await`" arc (chapter 8) starts from exactly this idea, and the `map`/`filter`/`reduce` toolkit (chapter 6) is nothing but higher-order functions taking callbacks. Nail the concept here and both of those chapters become variations on a theme you already know rather than new mountains.

---

## Returning a function from a function

> **A function can *take* a function. Can it *make* one — build a function on the fly and hand it back?**

It can, and this is the other half of "higher-order." A function that returns a function lets you **manufacture specialized functions from a general recipe**:

```js
function multiplier(factor) {
  return (n) => n * factor; // build and return a new function
}

const double = multiplier(2); // double is now a function: (n) => n * 2
const triple = multiplier(3); // triple is now a function: (n) => n * 3

double(10); // 20
triple(10); // 30
```

`multiplier` doesn't multiply anything itself — it's a *factory* that stamps out multiplying functions. Call it with `2` and you get back a doubler; call it with `3` and you get a tripler. Each returned function is a real, independent value you can store, pass, and call whenever.

But look closely and something should nag at you. `multiplier(2)` has already **finished and returned** by the time you call `double(10)` — its `factor` parameter should be long gone, its stack frame cleaned up. Yet `double` still knows `factor` is `2`. How does a function returned from a finished function still remember a variable from inside it?

That is not a loose end. It's the single most important mechanism in professional JavaScript, and it's the entire next section. Hold the question — you're about to get the answer, and it has a name: **closure**.

---

## The mental model to keep

> **A function is just another value.** That one fact is the key to most of JS: you can store functions in variables, arrays, and objects; pass them into other functions (a *callback* — you hand over the recipe, and the receiver decides *when* and *how often* to run it); and return them (a *factory* that stamps out specialized functions). A **higher-order function** is any function that takes or returns a function. When you pass a callback, pass its **name**, never call it — `fn` hands over the function, `fn()` hands over its result. Almost every "magical" JS API you'll meet — array methods, event listeners, timers, promises, React hooks — is this one idea wearing a different hat.

---

## Exercises — show me

Run each in Node and predict before you confirm.

1. **(Q1)** Make an array `ops = [add, subtract, multiply]` of three tiny arrow functions, then call each *out of the array* by index on the numbers `6` and `2`. Show me the three results, and say in one sentence why storing a function in an array is possible at all.
2. **(Q2)** Write `applyTwice(fn, x)` that returns `fn(fn(x))`. Call it with an `increment` function and with an inline arrow, on `5`. Then deliberately trigger the beginner bug — pass `increment(5)` instead of `increment` — show me the error and explain in one line what went wrong.
3. **(Q3, Q4)** Write your own `repeat(n, callback)` that calls `callback(i)` for `i` from `0` to `n-1`. Use it to log `0 1 2`. Tell me which parameter is the callback and why `repeat` counts as a higher-order function.
4. **(Q4)** Rewrite exercise 3's loop using the built-in `[0, 1, 2].forEach(...)` instead of your `repeat`. Show me the same output, and name the higher-order function and the callback in that one line.
5. **(Q5)** Write `multiplier(factor)` that returns `(n) => n * factor`. Build `double` and `triple` from it and show me `double(10)` and `triple(10)`. Then answer the cliffhanger in your own words *before* reading section 4: how do you think `double` still remembers that `factor` was `2`?
