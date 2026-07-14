# Chapter 1 — Why TypeScript & getting started

Part of [Part 3 — TypeScript](../index.md).

Two parts, nine-plus chapters, and you can now write JavaScript that runs in a browser and in Node, closures and classes and `async`/`await` and modules and all. Nothing about the language is a black box to you anymore. So this chapter does something that might feel like a step backwards: it argues that the language you just mastered has a hole in it — one you've probably already fallen into — and then it starts filling that hole.

The hole is types. JavaScript threw them away to feel fast and free, and that trade is genuinely good when a program is small and lives in one head. It stops being good the moment the program is large, or shared, or old enough that you've forgotten how it works. This chapter is the pain-before-abstraction hinge of the whole part: first you'll *feel* why a growing codebase reaches for types (a bug that a compiler would have caught while you typed, instead of at 2am in production), then you'll meet TypeScript as the relief — types layered on top of the JavaScript you already know, checked before your code runs and then erased so the runtime never even sees them. You'll install it, run it, watch the compiler catch a mistake on purpose, and learn the one habit that keeps TypeScript pleasant instead of noisy: type the edges, trust inference in the middle.

Your Java background pays a dividend here that it couldn't in Parts 1 and 2. Static types, a compiler that refuses to build when things don't line up, the type as a contract — you already lived in that world. TypeScript is that instinct, handed back to you, on top of JavaScript. Named as a callback where it lands.

## Sections

1. [The pain: dynamic typing at scale](./sections/01_the_pain.md) — why dynamic typing is freeing at small scale and dangerous at large scale; one concrete bug (a typo'd property) traced from a keystroke to a 2am crash — and to the quieter horror, silent corruption; why teams reach for types exactly as code and headcount grow.
2. [What TypeScript is](./sections/02_what_typescript_is.md) — TS = JavaScript **+** a static type layer that is *checked* at build and then *erased*; "types on top of the language you already know"; why you already know most of TypeScript; where your Java static-typing instinct pays off, and the one big difference (structural, not nominal — teased for later).
3. [Getting started: `tsc`, `tsconfig`, and `tsx`](./sections/03_getting_started.md) — installing TypeScript; `tsc` the compiler and a minimal `tsconfig.json`; the fast run loop with `tsx`; your first `.ts` file with a deliberate type error, so you can *watch* the compiler catch it.
4. [The types you don't write: inference](./sections/04_inference.md) — TypeScript infers most types for you (`let n = 5` is `number`); annotate the boundaries, trust inference inside; how `any` sneaks in when inference fails (teaser for chapter 2); the discipline of typing the edges.

## What's deliberately *not* here

- **The actual type vocabulary** — primitives, arrays, tuples, object/function types, `any`/`unknown`/`never`/`void` are the next chapter, [The basic types](../02_basic_types/index.md). This chapter is *why* and *how to run it*, not the catalogue.
- **Interfaces, unions, narrowing, generics** — the modelling tools are chapters 3–5. Here you'll write one or two annotations by hand and let inference do the rest.
- **`strict` mode in full, structural typing in full, `as`, boundary validation (Zod)** — all named as teasers and all treated properly in [chapter 6](../06_typescript_in_practice/index.md). This chapter plants the flags; it doesn't unpack them.
- **Any framework.** React, Next, Drizzle are Layer 5. TypeScript stands entirely on its own first — which is the whole point of learning it here, before the frameworks that assume it.
