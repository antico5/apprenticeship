# Transforming immutably — replace, don't mutate

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 6: Arrays & collections · reading time ~25–35 min · run every example, and try to break each rule to feel why it exists.*

You have the tools. This section is about the *discipline* that turns those tools into code you can trust — the habit that separates a program you can reason about from one that bites you at 2 a.m. It's the most important professional idea in the whole chapter, and it costs you nothing but a change of reflex.

Here's the pain it prevents, and you've already glimpsed it twice. In section 1, `const copy = original` shared one array behind two names, so a `push` through one changed the other. In section 2, `sort` quietly reordered the very array you were still using. Both are the same wound: something **mutated shared data**, and a distant part of the program saw a value it never set. Now multiply that across a real codebase — arrays passed into functions, held in variables, shared between modules — and "who changed this?" becomes a genuinely hard question. The discipline that makes it a *non*-question is simple to state: **don't change arrays; replace them.** Let's earn that rule, and get fluent in the tools that make it painless.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you chain `filter` → `map` → `reduce` into a readable pipeline, and why does chaining beat a nested loop?
2. What does "don't mutate — return a new array" mean in practice, and *why* is the discipline worth it?
3. Why will React specifically **require** this — what breaks if you mutate its state?
4. How do spread `...` and array destructuring make immutable edits ergonomic — clone, combine, add, remove, update, and swap without ever mutating?
5. What is a **shallow** copy, and where exactly does it bite you?

---

## Chaining: pipelines that read like sentences

> **You want the total value of the in-stock products. That's three steps — keep the in-stock ones, pull out each price, sum them. Three separate loops? One tangled loop with an `if` inside? Or something that reads as one sentence?**

Because `filter`, `map`, `slice`, `concat`, and `flatMap` each **return a new array**, you can call the next one straight on the result. Dotted together, they form a **pipeline** you read top to bottom, each line one named stage:

```js
const products = [
  { name: "Keyboard", price: 40, inStock: true },
  { name: "Mug",      price: 12, inStock: false },
  { name: "Monitor",  price: 210, inStock: true },
];

const total = products
  .filter(p => p.inStock)     // 1. keep the in-stock ones
  .map(p => p.price)          // 2. reduce each to its price
  .reduce((sum, p) => sum + p, 0);   // 3. fold to a single number

console.log(total);           // → 250
```

Compare the hand-rolled equivalent — a `for` loop with a running total and a conditional, where the three intentions (filter, extract, sum) are mashed into one body you have to disentangle by reading carefully:

```js
let total = 0;
for (let i = 0; i < products.length; i++) {
  if (products[i].inStock) {
    total += products[i].price;
  }
}
```

The loop isn't *wrong* — it's just mute about its own structure. The pipeline names each stage, so you can read it, edit one stage, or add a stage without re-understanding the whole thing. That readability is worth a lot, and it's only *possible* because each method leaves its input untouched and returns a fresh array for the next link. Chaining is the immutability discipline made visible.

One honest note so you're not surprised later: yes, a chain builds a small throwaway array between each stage, where the single loop builds none. On the array sizes a web app handles — dozens, hundreds, occasionally thousands of items — this is utterly irrelevant, and clarity wins every time. On the rare day it *does* matter, you'll have a profiler telling you so, and you'll optimise that one measured spot. Never trade readable code for a performance guess.

---

## The discipline: replace, don't mutate — and why

The rule in full: **treat any array you didn't just create as read-only. To "change" it, build a new array from the old one and use that instead.** You already own every tool this requires — `map`, `filter`, `slice`, spread — all of which return new arrays and touch nothing. What's left is to *choose* them over the mutators (`push`, `splice`, `sort`, `reverse`) whenever the data is shared.

Why is this worth a deliberate habit? Three concrete payoffs:

**1. No spooky action at a distance.** If you hand `myArray` to three functions and none of them can mutate it, you can read those three calls and *know* `myArray` is unchanged afterward. Shared *mutable* state is one of the largest sources of bugs in all of software; the fix is to make shared state *immutable* — pass copies, return new versions, never edit in place. Your code becomes something you can reason about locally, one function at a time, instead of having to hold the whole program in your head.

**2. Change detection becomes trivial.** If you never mutate, then "did this array change?" is answered by a single cheap reference comparison: `prev !== next`. A different array object means something changed; the same object means nothing did — no need to walk every element and compare. Keep that sentence in mind for thirty seconds; it's the entire reason the next payoff exists.

**3. Old versions survive.** Because you never destroy the previous array, you get undo/redo, history, and caching almost for free — the past states are still sitting there, unharmed.

---

## Why React will *require* this (the foreshadow)

You don't know React yet — it's a Layer 5 topic — but this section is the reason it'll feel natural instead of magical, so let's connect the dots now.

React's job is to keep the screen in sync with your data (its "state"). To stay fast, it must not re-draw everything on every keystroke, so it constantly asks: *did this piece of state actually change since last time?* And it answers that question the cheap way from payoff #2 above — **by comparing references**: is this the *same* array object I had before, or a different one?

Now watch what that means for you. Suppose your state is a list of todos and you add one by mutating:

```js
todos.push(newTodo);          // ❌ mutates — same array object as before
setTodos(todos);              // React compares: prev === next → "nothing changed" → NO re-render
```

You changed the contents, but the array is the *same object*, so React's reference check says "identical, nothing to do," and **your screen silently fails to update**. This is the single most common bug new React developers hit, and now you understand it *before you ever meet it*. The fix is exactly the discipline of this section — build a **new** array:

```js
setTodos([...todos, newTodo]);   // ✅ a new array object → prev !== next → React re-renders
```

That's it. The immutable habit you're building right now, on plain arrays in a REPL, is *precisely* the habit React demands. Learn it here where it's low-stakes, and when you reach React the rule "never mutate state, always replace it" won't be a mysterious framework commandment — it'll be the thing you already do. Pain-before-abstraction, exactly as promised: feel why replacement matters now, and the framework arrives as relief.

---

## The ergonomics: spread and destructuring on arrays

The objection at this point is fair: "isn't rebuilding a whole array to change one thing tedious?" It would be, if you didn't have the two tools that make immutable edits a one-liner. You met both on objects last chapter; here they are on arrays.

### Spread `...` — clone and combine

Spread expands an array's elements into a new array literal. That single move covers clone, combine, and every add:

```js
const a = [1, 2, 3];
const b = [4, 5];

const clone   = [...a];             // → [1, 2, 3]            copy (from section 1)
const joined  = [...a, ...b];       // → [1, 2, 3, 4, 5]      combine (like concat)
const append  = [...a, 99];         // → [1, 2, 3, 99]        add to the end
const prepend = [0, ...a];          // → [0, 1, 2, 3]         add to the front
```

Spread also feeds functions that take many arguments — `Math.max(...a)` passes the elements as separate arguments instead of one array. Handy, and a common sight.

### The five immutable recipes

Here is the whole vocabulary of "changing" an array without mutating it. These five patterns will become muscle memory — and every one maps *directly* onto how you'll update React state in Layer 5, so learning them now is double-credit:

```js
const items = [
  { id: 1, text: "buy milk",  done: false },
  { id: 2, text: "walk dog",  done: false },
  { id: 3, text: "call mum",  done: true  },
];

// ADD (to end)          → spread + new item
const added = [...items, { id: 4, text: "pay rent", done: false }];

// REMOVE (by id)        → filter OUT the one you don't want
const removed = items.filter(item => item.id !== 2);

// UPDATE one (by id)    → map, replacing just the match with a new object
const toggled = items.map(item =>
  item.id === 1 ? { ...item, done: true } : item
);

// INSERT at position i  → slice around the gap and spread
const i = 1;
const inserted = [...items.slice(0, i), { id: 5, text: "new" }, ...items.slice(i)];

// COMBINE two arrays    → spread both
const combined = [...items, ...added];
```

Notice the **update** recipe especially, because it's the subtlest and the one React uses most: `map` walks the array, returns each unchanged item as-is, and for the one that matches returns a **new object** (`{ ...item, done: true }` — object spread, copy-then-override) with the field changed. Nothing in the original is touched; you get a wholly new array in which exactly one element is a new object. That's an immutable update, and once it's in your fingers you'll write it without thinking.

### Destructuring — pull elements out by position

Array destructuring unpacks elements into variables by position (parallel to object destructuring, which used names):

```js
const point = [12, 40];
const [x, y] = point;
console.log(x, y);        // → 12 40

const [first, , third] = [10, 20, 30];   // skip the middle with an empty slot
console.log(first, third);                // → 10 30

const [head, ...tail] = [1, 2, 3, 4];     // rest — grab the first, gather the rest
console.log(head);        // → 1
console.log(tail);        // → [ 2, 3, 4 ]

const [a, b = 99] = [1];  // default when the slot is missing
console.log(a, b);        // → 1 99
```

Destructuring shines with functions that return several values as an array — you name them at the call site instead of juggling indices. And it makes possible the most elegant trick in the language: **swapping two variables with no temporary**:

```js
let m = "left", n = "right";
[m, n] = [n, m];          // build a pair, unpack it back swapped
console.log(m, n);        // → right left
```

Coming from Java, you'd have needed a `temp` variable for that swap. Here the right side builds a throwaway `[n, m]` and destructuring assigns it straight back — one line, no temp, and (of course) no mutation of anything but the two variables themselves.

---

## The shallow-copy trap

One caveat you must carry, because it's the thing that makes people *think* immutability failed them. Spread and `slice` make a **shallow** copy: a new *outer* array, but the elements inside are copied *by reference*. For primitives (numbers, strings, booleans) that's a full copy and you're safe. For arrays-of-objects, the new array's slots still point at the *same* inner objects:

```js
const users = [{ name: "Ana" }, { name: "Beto" }];
const copy = [...users];       // new outer array...

copy[0].name = "CHANGED";      // ...but copy[0] is the SAME object as users[0]
console.log(users[0].name);    // → 'CHANGED'   😱   the "copy" leaked
```

The fix is the discipline you already saw in the update recipe: **don't reach into the copy and mutate an element — replace the element too**, with `map` and object spread:

```js
const safe = users.map(u =>
  u.name === "Ana" ? { ...u, name: "CHANGED" } : u
);
console.log(users[0].name);    // → 'Ana'   — original untouched
```

That is: to change one field of one object inside an array, you build a new array (`map`) containing a new object (`{ ...u, ... }`) for the one you're changing, leaving everything else shared and untouched. Immutability all the way down, one branch rebuilt.

When you genuinely need a full **deep** copy (every nested level independent), modern JavaScript gives you `structuredClone(value)` — one call, correct, use it. You'll also see the old hack `JSON.parse(JSON.stringify(value))` in older code; know that it *works* for plain data but silently drops `undefined`, functions, and `Date` objects (turning dates into strings), so prefer `structuredClone`. In day-to-day React work you'll rarely deep-clone at all — the `map`/spread "rebuild just the changed branch" pattern is both cheaper and the idiomatic move.

---

## The mental model to keep

> **Prefer *replacing* over *mutating*.** Every "change" is a new array built from the old one with `map`, `filter`, and spread — the old array is never harmed, so nobody who shares it is ever surprised, "did it change?" is a one-line reference check, and past versions survive. Chaining (`filter().map().reduce()`) is this discipline made readable: each stage returns a fresh array for the next. Spread and destructuring are the ergonomics that make it painless — learn the five recipes (add, remove, update, insert, combine) and the temp-free swap as reflexes now, because in Layer 5 they *are* how you update React state, and mutating state is the bug the whole habit prevents. Watch only for the **shallow** copy: `[...arr]` copies the outer array, not the objects inside — to change a nested field, rebuild that branch too.

---

## Exercises — show me

Use the `items` todo array from the recipes above. **Predict, then run** — and after each mutation-avoiding edit, log the *original* to prove it's untouched.

1. **(Q1)** Write a single chained pipeline that takes a list of products (`{ name, price, inStock }`) and produces the **average** price of the in-stock items. Then explain, in one sentence, why chaining was possible here — what property of `filter` and `map` makes the dots work?
2. **(Q2)** Take an array of numbers and produce a *sorted* copy **without** mutating the original — show me both arrays afterward, and name which method forced you to copy first and why.
3. **(Q4)** Implement all five immutable recipes on the `items` array: add a todo, remove todo `id: 2`, toggle todo `id: 1`'s `done`, insert a todo at position 1, and combine two todo arrays. After each, log the original `items` and show it never changed.
4. **(Q3)** In your own words (a short paragraph, no code): a React component shows a list and you "add an item" by calling `todos.push(...)`, but the screen doesn't update. What went wrong, in terms of references, and what's the one-line fix?
5. **(Q4)** Swap two variables using destructuring with no temp variable, then use rest-destructuring (`const [first, ...rest] = ...`) to split an array into its head and tail. One sentence: how would you have swapped in Java, and what does the JS version avoid?
6. **(Q5)** Reproduce the shallow-copy trap: `[...]`-copy an array of objects, mutate one object through the copy, and show the original changed. Then fix the same edit the immutable way with `map` + object spread, and show the original stays put. Finish with one sentence defining "shallow copy."
