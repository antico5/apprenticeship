# Chapter 5 — Generics & the utility types you'll use

Part of [Part 3 — TypeScript](../index.md), inside [Layer 4 — JavaScript & TypeScript](../../index.md).

[Chapter 4](../04_narrowing_and_discriminated_unions/index.md) taught you to *narrow* a type you already have. This chapter is the opposite move: writing code that stays honest across types it hasn't met yet. You've already felt the tension — the moment a function should work for "any type" but must *return the same type it got*, your only tool so far was `any`, which forgets everything. **Generics** are the fix: a function or a type parameterized by another type, so the connection between input and output survives.

The scope here is deliberately narrow and practical. You'll learn to **recognize and use** generics — not to build the heavy type-level machinery that powers TypeScript's fanciest libraries. That machinery exists, and section 3 names it in a single line so you're not startled when you meet it, but writing it is a later concern. What you need now — what every junior reaches for weekly — is three things: read a `<T>` signature without flinching, write a simple generic function, and reach for the handful of utility types that stop you re-declaring shapes by hand.

His Java generics (`List<String>`, `Map<K, V>`) transfer almost one-to-one here; named where they land.

## Sections

1. [Generics — one function, honest across every type](./sections/01_generics.md) — the `any` that forgets vs the generic that remembers; `<T>` as a type parameter filled in at the call site; writing `identity`, `firstElement`, and a two-parameter generic; constraining `T` with `extends` so you can assume a little about it.
2. [The generics you already use](./sections/02_generics_you_already_use.md) — you've been reading `<T>` since day one without naming it: `Array<T>`, `Promise<T>` (the box every `await` opens — a `fetch` is `Promise<Response>`), `Map<K, V>` / `Set<T>`, and `Record<K, V>`; how to read a generic signature in a hover tooltip and in library docs.
3. [The utility types you'll actually reach for](./sections/03_utility_types.md) — derive shapes instead of re-typing them: `Partial` / `Required`, `Pick` / `Omit`, `Record`, and `ReturnType`; one source of truth for every variation of a type; a one-line map of the type-level machinery that powers them (awareness only, taught later).

Back to the [Part 3 index](../index.md).
