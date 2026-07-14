# Chapter 6 — Arrays & collections

Part of [Part 1 — The Language](../index.md).

Every program you'll ever write for a client is, underneath, a program about *lists*. The rows of a table, the items in a cart, the search results, the todos, the users, the orders, the messages — none of them come one at a time. Last chapter you learned to model *one* thing as an object: a `myUser` with a name and an age. This chapter is about the other axis — *many* things, in order, and the tools for working with them without writing the same `for` loop for the thousandth time.

This is the most-used corner of the language in a fullstack developer's day. You will `map` and `filter` more than you do almost anything else. So we go slow and we go deep: first the raw array and its one genuinely tricky idea (does this method *change* my array or *hand me a new one*?), then the iteration toolkit that replaces almost every loop you'd otherwise write, then the *discipline* — never mutate, always replace — that will make the React state you meet in Layer 5 feel like it was designed for how you already think. Then two purpose-built collections (`Map`, `Set`) for the jobs a plain array or object does badly, and finally the single idea — *iterables* — that ties all of it together.

Run every example. Arrays are one of those topics that look obvious on the page and surprise you the moment your fingers touch the keyboard — especially the mutation ones. Keep a Node REPL open, or a scratch `play.js` you run with `node play.js`, and predict each output *before* you hit enter.

## Sections

1. [Array basics](./sections/01_array_basics.md) — creating, indexing, and `length`; adding and removing at both ends (`push`/`pop`/`shift`/`unshift`) and anywhere (`splice` vs `slice`); the one distinction that prevents half of all array bugs — **mutating vs non-mutating** methods; copying an array (and why `const b = a` doesn't); `includes`/`indexOf`/`join`.
2. [The iteration toolkit](./sections/02_the_iteration_toolkit.md) — the daily bread: `map`, `filter`, `reduce`, `forEach`, `find`/`findIndex`, `some`/`every`, `sort` (and its two famous traps), `flat`/`flatMap`. The family of named methods that says what your loop *means* instead of how the machine steps. Go deep here; you'll live in this section for the rest of your career.
3. [Transforming immutably](./sections/03_transforming_immutably.md) — chaining `filter`→`map`→`reduce` into readable pipelines; the immutability discipline (don't mutate — return a new array) and *why* it buys predictability; the explicit React/state foreshadow; spread and destructuring with arrays — clone, combine, insert, remove, update, and the temp-free swap.
4. [Map and Set](./sections/04_map_and_set.md) — `Map` (keys of any type, real `.size`, guaranteed order) versus a plain object, and the honest rule for when to use which; `Set` (unique values) and the one-line dedup everyone reaches for; iterating both; converting to and from arrays.
5. [Iterables and `for...of`](./sections/05_iterables_and_for_of.md) — what `for...of` actually loops over and how it differs from `for...in`; the *iterable* contract that arrays, strings, `Map`, and `Set` all satisfy; a light look at `Symbol.iterator`; generators in one paragraph as awareness; and the mental model that unifies every collection in the chapter.

## What's deliberately *not* here

- **Rendering lists to the screen.** You'll `map` an array into DOM in [Part 2](../../part2_browser_and_node/index.md), and into JSX in Layer 5's React. Here the arrays are just data in the REPL — the transformation habits come first, the pixels later.
- **Typed arrays, `ArrayBuffer`, binary data.** Real, but a specialist's corner you won't touch on a normal web build. Skipped without loss.
- **Authoring generators and custom iterators in anger.** Section 5 shows you *enough* of `Symbol.iterator` and `function*` to recognize them in code you read. Writing your own is a rare need we'll cover if and when a real task demands it.
- **Immutable-data libraries** (Immer, Immutable.js). We build the discipline by hand first, on plain arrays, so that when a tool automates it later it's relief, not magic.
