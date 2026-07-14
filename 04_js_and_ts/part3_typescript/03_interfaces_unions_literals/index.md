# Chapter 3 — Interfaces, unions & literals

Part of [Part 3 — TypeScript](../index.md).

Two chapters in, you can annotate a value with any of the basic types — primitives, arrays, tuples, inline object shapes, functions, and the special trio `any`/`unknown`/`never`. That's enough to type one variable at a time. It is not enough to *model your data*: to give a shape a name so it can be reused, to say "this value is one of these things," to say "this string is one of exactly three allowed words." Those three moves — naming, choosing, and narrowing the set of legal values — are what turn TypeScript from a spellchecker for individual variables into a language for describing the actual objects your program pushes around. This chapter is that vocabulary.

Everything here is still just the type layer that gets erased at build (chapter 1's promise holds): none of it costs a byte at runtime except `enum`, and we'll flag that when it comes up. Keep a scratch `.ts` file open and run every example — with `tsx` to see it *run*, with `tsc --noEmit` to see it *checked*. Those are two different questions, and this chapter is where the difference starts to bite.

## Sections

1. [Interfaces and type aliases](./sections/01_interfaces_and_type_aliases.md) — naming your object shapes so you stop retyping them: `interface` vs the `type` alias, what each is best at, composing bigger shapes with `extends` and `&`, the one-line rule teams follow, and giving every shape a single exported home.
2. [Unions and intersections](./sections/02_unions_and_intersections.md) — saying "one of" with `A | B` (the everyday tool for `string | null`, ids that are `number | string`, and variants) and "both" with `A & B`; why `|` gives you *fewer* capabilities while `&` gives you *more* fields; and why unions are how you tell the truth about messy data.
3. [Literals and enums](./sections/03_literals_and_enums.md) — types narrower than "any string": literal types and the union-of-literals that turns a fuzzy `string` into a fixed menu with autocomplete and typo-checking; `as const`; what `enum` is and why most teams reach for union-of-literals instead; and `?`/`readonly` as the last two modeling dials.

## What's deliberately *not* here

- **Narrowing** — you'll build these unions and immediately hit the wall: you can't *use* a `string | number` until you check which one you're holding. Doing that check safely — control-flow narrowing, type guards, and discriminated unions — is the whole of the [next chapter](../04_narrowing_and_discriminated_unions/index.md). This chapter builds the shapes; the next one teaches you how to open them.
- **Generics** — "a type with a hole in it" (`Array<T>`, `Promise<T>`) is [chapter 5](../05_generics_and_utility_types/index.md). Here, every type is concrete.
- **Structural typing and `as`** — *why* an object with the right fields satisfies an interface without saying `implements`, and when casting is legitimate, are [chapter 6](../06_typescript_in_practice/index.md). We lean on the intuition here and pay it off there.
