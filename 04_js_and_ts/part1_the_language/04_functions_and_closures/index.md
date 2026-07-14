# Chapter 4 — Functions & closures

Part of [Part 1 — The Language](../index.md).

Three chapters in, you have values, variables, and control flow — enough to write a straight-line script that computes something and logs it. This chapter gives you the unit of *reuse and abstraction*: the function. You already called functions (`console.log` is one) and you know the shape from Java. But JS functions are stranger and more powerful than Java methods in three ways that matter every day: there are **three different ways to define one** and they are not interchangeable; a function is an ordinary **value** you can pass around and return; and a function **remembers the scope it was born in** — the idea called *closure* that underpins half of real-world JS. The chapter ends on `this`, the one piece of the language that will reliably ambush you coming from Java, taught at exactly the depth a junior needs and no more.

Everything here is pure, runtime-agnostic JavaScript — run each example in Node (`node file.js` or the REPL) or the browser console; it behaves the same in both.

## Sections

1. [Defining functions](./sections/01_defining_functions.md) — declarations vs expressions vs arrow functions; how they differ (including why a declaration can be called before its own line); what a function returns when you don't say; and when an arrow can drop the word `return`.
2. [Parameters & arguments](./sections/02_parameters.md) — the vocabulary distinction; why JS never checks how many arguments you pass; default, rest (`...args`), and destructured parameters (the pattern you'll write in every React component); and the legacy `arguments` object.
3. [Functions as values](./sections/03_functions_as_values.md) — the idea that unlocks the rest of JS: functions are first-class values you can store, pass, and return. Higher-order functions and callbacks as a *concept* — the setup for both the async chapter and the array-methods chapter.
4. [Closures](./sections/04_closures.md) — the big one. A function bundled with the scope it was defined in; worked examples (a counter, a function factory, private state without a class); why closures are everywhere in real code; and the classic loop gotcha that `let` quietly fixed.
5. [Arrow functions & `this`](./sections/05_arrow_functions_and_this.md) — arrows revisited; the practical, junior-depth truth about `this` (it's set by *how* a function is called, not where it's written); the "callback lost its `this`" bug and how arrows fix it; `bind`/`call`/`apply` in a paragraph each; and where your Java `this` intuition helps and where it betrays you.

## What's deliberately *not* here

- **Array methods (`map`/`filter`/`reduce`)** — they're the biggest payoff of "functions as values," but they belong with arrays; they're [chapter 6](../06_arrays_and_collections/index.md). This chapter builds the *callback* concept they all depend on.
- **`async`/`await` and Promises** — callbacks here are the concept; the asynchronous machinery built on them is [chapter 8](../08_async_and_errors/index.md).
- **Classes and `#private` fields** — closures give you private state *without* a class; the class syntax that does it with a keyword is [chapter 7](../07_classes_and_prototypes/index.md), where your Java OOP finally lands directly.
