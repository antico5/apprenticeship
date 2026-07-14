# Chapter 5 — Objects

Part of [Part 1 — The Language](../index.md).

You've been making objects since Chapter 2 — every time you wrote `{ ... }` to hold a few named values together. This chapter names the skill and then goes past the syntax into the part that actually bites: what a variable *holds* when you assign it an object, why copying one wrong silently corrupts the other, and the everyday tools (destructuring, spread, `Object.*`, JSON) that modern code is soaked in.

Get the **reference model** in section 2 right and a whole class of "I didn't touch that — why did it change?" bugs stops happening to you. Get it wrong and objects stay what they are for too many developers: a thing that mostly works until, mysteriously, it doesn't. This is the most important chapter in Part 1 for that reason alone.

Everything here is pure, runtime-agnostic JavaScript — run it in the Node REPL (`node`) or a browser console; you don't need files. Objects are the fundamental data structure of the language, so this chapter is load-bearing for everything above it: arrays are objects, JSON is objects as text, and React state is objects you copy-instead-of-mutate all day long.

## Sections

1. [Object basics](./sections/01_object_basics.md) — literals, properties and methods, shorthand and computed keys, dot vs bracket access (and when bracket is the *only* option), nested objects, and why the object is JavaScript's fundamental data structure.
2. [References vs values](./sections/02_references_vs_values.md) — the crown jewel: a variable holds a *reference*, not the object; the shared-mutation bug made vivid; why `===` compares identity, not contents; shallow copy (spread, `Object.assign`) vs deep copy (`structuredClone`), why shallow bites, and `Object.freeze`.
3. [Destructuring and spread](./sections/03_destructuring_and_spread.md) — pulling properties out in one line (renaming, defaults, nested), the `...` spread for copying/merging/overriding, `...rest` for "everything else," and why this syntax is everywhere in modern code (React especially).
4. [Object methods and JSON](./sections/04_object_methods_and_json.md) — iterating with `Object.keys`/`values`/`entries`, optional chaining `?.` applied to nested objects, and `JSON.parse`/`JSON.stringify` — including the truth that JSON is a *text format*, not your object, and exactly what survives the round trip.

## What's deliberately *not* here

- **Arrays** — objects with number-like keys and a huge method toolkit; they get their own chapter next ([Arrays & collections](../06_arrays_and_collections/index.md)). This chapter uses arrays in passing but doesn't teach `map`/`filter`/`reduce`.
- **Classes, `this` in depth, and the prototype chain** — objects with a factory and inheritance. That's [chapter 7](../07_classes_and_prototypes/index.md). You'll meet `this` inside a method here, briefly, as a callback to [chapter 4](../04_functions_and_closures/index.md).
- **`Map` and `Set`** — the other keyed collections, and when they beat a plain object. Also chapter 6.
- **React** — mentioned in one-line foreshadows where the syntax you're learning is the exact syntax React leans on, but React itself is Layer 5.
