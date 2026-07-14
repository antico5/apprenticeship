# Part 3 — TypeScript

Part 3 of [Layer 4 — JavaScript & TypeScript](../index.md). Everything the apprentice learned in Parts 1 & 2 was JavaScript; TypeScript adds a **type layer on top** — the same language, plus a compiler that catches a whole class of bugs before the code ever runs. This is the studio's actual language (Next, Drizzle, and the rest are TypeScript), so this part is what the entire next layer stands on.

His comfort with static types (Java) makes this feel familiar — named where it lands.

## Chapters

1. [Why TypeScript & getting started](./01_why_typescript/index.md) — the dynamic-typing pain, what TS is (types erased at build), running it (`tsc`/`tsx`, minimal `tsconfig`), and inference.
2. [The basic types](./02_basic_types/index.md) — primitives, arrays, tuples, object & function types, `any`/`unknown`/`never`/`void`, annotation vs inference.
3. [Interfaces, unions & literals](./03_interfaces_unions_literals/index.md) — `interface` vs `type`, union/intersection, literal types, optional/`readonly`, modeling your data shapes.
4. [Narrowing & discriminated unions](./04_narrowing_and_discriminated_unions/index.md) — control-flow narrowing, type guards, and discriminated unions for safe loading/success/error state.
5. [Generics & the utility types you'll use](./05_generics_and_utility_types/index.md) — using generics, `Array<T>`/`Promise<T>`/`Record`, and `Partial`/`Pick`/`Omit`/`ReturnType`.
6. [TypeScript in practice](./06_typescript_in_practice/index.md) — typing `fetch`/async, validating `unknown` at the boundary (Zod seed), `strict` mode, structural typing, `as` sparingly, reading errors.
7. [Build — Capstone](./07_build_capstone/index.md) — a typed, framework-free full-stack mini-app (browser UI ↔ hand-rolled Node API, shared types), with a rubric and the bridge to Layer 5.
