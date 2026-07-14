# Chapter 4 — Narrowing & discriminated unions

Part of [Part 3 — TypeScript](../index.md).

In Chapter 3 you learned to *describe* your data — unions, literals, interfaces. But a union like `string | null`, or "loading | success | error", is a promise you can't cash until you know, at a given moment, *which* member you're holding. This chapter is how you find out — safely, at the point of use. It's the most day-to-day-practical chapter in Part 3: **narrowing** is what using TypeScript actually feels like minute to minute, and the **discriminated union** is the pattern you'll reach for on nearly every screen that loads data. Everything here is built from tools you already own — `if`, `switch`, `typeof`, and Chapter 3's literal types — reassembled into the technique that makes a typed codebase feel less like paperwork and more like a safety net.

The arc is a single idea, widened three times: TypeScript reads the checks you already write (section 1) → you write checks it *can't* read on its own (section 2) → you design your types so that one plain check narrows them perfectly (section 3). By the end you can model loading/success/error state — the thing you'll build in React and Next constantly in Layer 5 — so that touching the wrong field is a compile error, not a production crash.

## Sections

1. [Narrowing](./sections/01_narrowing.md) — how TypeScript follows your runtime checks and shrinks a union inside the branch that guards it: `typeof`, `instanceof`, `in`, truthiness, and equality; going from `string | null` to `string`, and from the fetch boundary's `unknown` down to something usable; and control-flow analysis — the type as a moving picture, recomputed at every line.
2. [Type guards](./sections/02_type_guards.md) — what to do when a check is too clever for the compiler to read: user-defined guards (`function isCat(a): a is Cat`), validating `unknown` into a real shape, keeping a guard honest (it's trusted, not verified), and a one-line look at assertion functions.
3. [Discriminated unions](./sections/03_discriminated_unions.md) — *the* pattern: a shared literal tag across a union (`{ status: "loading" } | { status: "success"; data } | { status: "error"; error }`), switching on the tag for safe field access, modeling loading/success/error UI and API responses, and exhaustiveness checking with `never`.

## What's deliberately *not* here

- **Generics and utility types** — `Partial`, `Pick`, `ReturnType`, and writing your own `<T>` — are [Chapter 5](../05_generics_and_utility_types/index.md). This chapter stays concrete, modeling one specific union at a time, and leaves the reusable `<T>` machinery for next chapter.
- **Validating `unknown` with a library** — the hand-rolled guard in section 2 is the *pain* that motivates **Zod**, which lands in [Chapter 6](../06_typescript_in_practice/index.md) and Layer 5. Feel the tedium here first; the relief arrives later.
- **Deep `never` theory and assertion functions** — named in one line each where they land. The practical face of `never` — exhaustiveness checking — is all you need now.
