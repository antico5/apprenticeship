# Chapter 2 — The basic types

Part of [Part 3 — TypeScript](../index.md).

In [chapter 1](../01_why_typescript/index.md) you met TypeScript as an idea: types are a layer on top of the JavaScript you already know, erased before the code runs, and most of the time the compiler *infers* them so you write almost nothing. You saw it catch a typo you'd have shipped. That was TypeScript working *for* you, silently.

This chapter is where you take the wheel. Inference is generous, but it can only guess from what's in front of it — and at the edges of your program (a function's parameters, an empty array you'll fill later, the shape of a request body) there's nothing to guess from. There you have to *say* what you mean, and to say it you need the vocabulary: the names of the primitive types, the two ways to write "a list of these," the fixed-shape list most people skip and shouldn't, how to write down the shape of an object and the signature of a function, and the four strange types that describe the *edges* of the type system itself. That vocabulary is this chapter. It is small, and everything above it — every interface, every generic, every framework in Layer 5 — is built out of these pieces.

Your Java background is a real advantage here and it lands twice: you already think in `int`/`String`/`boolean`, and you're used to *declaring* things. The one habit to unlearn is declaring *everything* — TypeScript wants you to annotate the boundaries and let inference handle the rest. Where that bites, it's called out.

Run every example with `tsx` as you read (that's the meta line's instruction), but keep one fact from chapter 1 front of mind, because this chapter leans on it hard: **`tsx` runs your code without type-checking it** — it strips the types and hands plain JavaScript to Node. The tool that actually *reports* the errors below is `tsc --noEmit` (and your editor's red underlines, which are the same check running live). So the rhythm for every exercise is: `tsx` to see it *run*, `tsc --noEmit` to see it *checked*. When an exercise says "the compiler should catch this," it means `tsc` — and you'll watch `tsx` cheerfully run the broken version straight into a crash.

## Sections

1. [Primitives, arrays & tuples](./sections/01_primitives_arrays_tuples.md) — annotating the atoms (`string`, `number`, `boolean`, `null`, `undefined`); the two spellings of an array type (`number[]` and `Array<number>`); tuples — fixed-length, position-typed lists — and when the difference earns its keep; a first taste of the idea that a single value can be a type.
2. [Object & function types](./sections/02_object_and_function_types.md) — writing an object's shape inline (`{ name: string; age: number }`); optional (`?`) and `readonly` properties; typing a function's parameters and return value; `void`; typing callbacks; and the difference between annotating a *variable* and annotating a *function signature* — the second is where the leverage is.
3. [`any`, `unknown`, `never` & `void`](./sections/03_any_unknown_never_void.md) — the four types that describe the edges: `any` (the escape hatch that turns checking *off* — why it defeats the purpose), `unknown` (the *safe* `any` that forces you to prove the type before you touch it — the pattern every `fetch` boundary needs), `never` (the impossible type, and the exhaustiveness trick), and `void`; with a decision guide for which to reach for.

## What's deliberately *not* here

- **Naming and reusing shapes** — `interface`, `type`, and the union/intersection operators. You'll write object shapes *inline* here; giving them names and composing them is [chapter 3](../03_interfaces_unions_literals/index.md). Literal types get only a teaser here for the same reason — their real power is unions, which is chapter 3.
- **Narrowing in depth** — you'll narrow an `unknown` once here to make the point, but control-flow narrowing, type guards, and discriminated unions are [chapter 4](../04_narrowing_and_discriminated_unions/index.md). The `never` exhaustiveness trick here is a deliberate seed for it.
- **Generics** — `Array<number>` shows the angle-bracket syntax in passing, but writing your own generic types is [chapter 5](../05_generics_and_utility_types/index.md).
- **The real `fetch`/boundary machinery** — `unknown` sets up the pattern; validating it with Zod and typing async data properly is [chapter 6](../06_typescript_in_practice/index.md), and Zod itself is Layer 5.
