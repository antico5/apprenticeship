# Chapter 2 — Values & types

Part of [Part 1 — The Language](../index.md).

[Chapter 1](../01_javascript_and_how_it_runs/index.md) taught you how JavaScript *runs*; this chapter is about what it runs *on*. Before control flow, before functions, before a single line of a framework, you need the raw material: the small set of things a JavaScript value can *be*, and the sharp edges on the three you'll touch every waking minute — numbers, strings, and the true/false logic that drives every `if`. This is the vocabulary of values. The next chapter — [variables, operators & control flow](../03_variables_operators_control_flow/index.md) — is the grammar that moves them around.

Coming from TUTI, your Java instincts help and mislead in equal measure here, so we'll name both as we go: some things (one number type, immutable strings) are simpler than Java; others (coercion, two kinds of "nothing") are traps Java protected you from.

Keep a REPL open the whole way through — a `node` prompt in your terminal, or the browser console from Chapter 1. Every example in these sections is meant to be *typed and watched*, and predicting each result before you press Enter is the actual exercise.

## Sections

1. [The types](./sections/01_the_types.md) — the seven primitives and `object`; `typeof` and the two places it lies; primitive-vs-object (value vs reference, teased); and the `null`-vs-`undefined` distinction — what each means and when it shows up.
2. [Numbers & math](./sections/02_numbers_and_math.md) — one number type (a 64-bit float), integers vs decimals, `NaN`/`Infinity`, the `0.1 + 0.2` gotcha and the money rule, `Number()`/`parseInt`/`parseFloat`, the `Math` toolbox, and an honest five minutes on `Date`.
3. [Strings & template literals](./sections/03_strings_and_template_literals.md) — the three quotes and escaping, the ten methods that do most of the work, template-literal interpolation and multiline strings, and a practical first look at regular expressions.
4. [Truthiness & equality](./sections/04_truthiness_and_equality.md) — the complete falsy list, implicit coercion's footguns, `==` vs `===` (always `===`, and why), and a one-line teaser of `??`.

## What's deliberately *not* here

- **Variables and operators and control flow** — `const`/`let`/`var`, hoisting, `?.`, and the full `??`, plus conditionals and loops, are the whole [next chapter](../03_variables_operators_control_flow/index.md). This chapter uses `const`/`let` freely but doesn't explain them yet.
- **Objects and arrays in depth** — here we only *name* `object` as one of the eight types and *tease* reference semantics; the real mechanics live in [Objects](../05_objects/index.md) and [Arrays & collections](../06_arrays_and_collections/index.md).
- **A real regex course, and real async** — the strings section gives regex a practical taste and points you at where to go deeper; that's on purpose.
