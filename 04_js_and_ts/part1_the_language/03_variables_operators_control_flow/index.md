# Chapter 3 — Variables, operators & control flow

Part of [Part 1 — The Language](../index.md).

[Chapter 2](../02_values_and_types/index.md) gave you the *nouns* of JavaScript — the values, the types, what's truthy, why `===` beats `==`. This chapter gives you the *grammar*: how you name those values, how you combine them, and how you decide what runs next. None of it is new as a *concept* — you've named variables, added numbers, and written `if`/`for` since your first week of Java. So this chapter is deliberately not "here is a loop." It's "here is what JavaScript does *differently*, and where the differences quietly bite."

And they do bite. JavaScript has three ways to declare a variable where you'll only ever *write* one of them; a `const` that isn't as constant as it sounds; operators that return values you didn't expect; and a `for...in` that looks made for arrays and is a trap on them. This chapter walks each landmine on purpose — feeling the pain first — so that the modern defaults (`const`/`let`, `??`, `?.`, `for...of`) land as the relief they were designed to be, not as arbitrary rules to memorize.

Everything here runs the way [Chapter 1](../01_javascript_and_how_it_runs/index.md) showed you — a `.js` file with `node`, or pasted into a REPL. **Run every example.** Several of them only teach their lesson when you watch them misbehave.

## Sections

1. [Variables — `const`, `let`, and the `var` you'll only read](./sections/01_variables.md) — `const` by default and `let` when you must reassign; the `var` you'll recognize in old code but never write; the classic confusion between *reassigning a binding* and *mutating a value* (why a `const` object can still change); and the naming conventions real code follows.
2. [Scope & hoisting — why `var` bites](./sections/02_scope_and_hoisting.md) — block scope; hoisting; the Temporal Dead Zone; a hands-on demonstration of the two famous `var` bugs (the leaked block variable and the loop that prints the wrong number), and `const`/`let` as the fix that deletes both.
3. [Operators — arithmetic, logic & the modern glue](./sections/03_operators.md) — arithmetic and its coercion traps; comparison beyond `===`; logical `&&`/`||`/`!` and the surprise that they return *operands*, not booleans; short-circuit evaluation; assignment operators; and the modern glue you'll type all day: nullish coalescing `??` (and why it beats `||`), optional chaining `?.`, and the ternary `?:`.
4. [Control flow — branching & looping with intent](./sections/04_control_flow.md) — `if`/`else if`/`else`; `switch` and its fall-through trap; the loops — `for`, `while`, the `for...of` you'll reach for, and the `for...in` you rarely should; `break`/`continue`; and how to choose the construct that states your intent.

## What's deliberately *not* here

- **Functions** — declarations, arrows, and closures are [Chapter 4](../04_functions_and_closures/index.md). Closures are also *why* the `var` loop bug happens, so you'll get a preview here and the full machinery there.
- **`map`/`filter`/`reduce`** — the array toolkit that often replaces a hand-written loop lives in [Chapter 6](../06_arrays_and_collections/index.md). This chapter's loop section points at it, so you learn to reach past a loop when a transformation says your intent better.
- **Types** — `const`/`let` say *how changeable* a binding is; they say nothing about *what kind* of value it holds. That's TypeScript, in [Part 3](../../part3_typescript/index.md).
