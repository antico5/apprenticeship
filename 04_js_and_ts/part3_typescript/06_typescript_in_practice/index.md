# Chapter 6 — TypeScript in practice

Part of [Part 3 — TypeScript](../index.md).

Chapters 1–5 taught the type system as a *system* — primitives, interfaces, unions, narrowing, generics — and taught it mostly on data you invented inline: objects you typed by hand, arrays you wrote in the file. That's the right way to learn the machinery, but it hides a truth this chapter drags into the light: **the data your real programs run on doesn't come from inside your file.** It arrives from a network you don't control, a database, a JSON file, a form the user typed into, a `localStorage` key set three releases ago. TypeScript can check every line *you* wrote. It cannot check the world your code *talks to*.

This is the "put it together" chapter before the capstone — the one that points all of Part 3 at the real work. You'll type async code and `fetch`, and hit the exact spot where the compiler's knowledge runs out. You'll learn the one discipline that plugs that hole — validate at the boundary — and meet the problem that a library called Zod (Layer 5) exists to solve, so that when Zod arrives it lands as *relief, not magic*. You'll type the DOM, where TypeScript can't see your HTML. And you'll close the whole TypeScript part on `strict` mode, structural typing, honest casts, and the unglamorous skill of reading a scary error calmly — then name the payoff the entire part was for.

Frameworks are still deferred to [Layer 5](../../../index.md). But this is the chapter that connects the type system to everything Layer 5 will hand you — because the safety Next and Drizzle give you *for free* is exactly the safety you're about to learn to build *by hand*.

## Sections

1. [Typing async & fetch](./sections/01_typing_async_and_fetch.md) — `async` functions return `Promise<T>`, `await` unwraps it; `fetch` resolves to a typed `Response`; and the honest hole where `res.json()` hands you `any` — so the type you write is a *promise you make to the compiler*, not a fact it checked.
2. [`unknown` at the boundary](./sections/02_unknown_at_the_boundary.md) — all external data (fetch, JSON files, user input, `localStorage`) is really `unknown`, not the type you wish it were; validate at the boundary *before* trusting it with a hand-written runtime check; the principle *parse, don't assume* — and the Zod seed.
3. [Typing the DOM](./sections/03_typing_the_dom.md) — `querySelector<HTMLInputElement>` and casting when TS can't infer the element; handling `null` from selectors (the Part-2 callback made mandatory); typing event handlers and `event.target`; the common `as HTMLElement` and when it's justified.
4. [`strict` mode & the habits that pay off](./sections/04_strict_mode_and_habits.md) — `strict` and the flags that matter (`strictNullChecks` above all); *structural* typing vs Java's nominal typing; using `as` sparingly and honestly; type-only imports, `@types/*` and `.d.ts` files; how to read a scary error calmly — and the end-to-end payoff that makes the Layer-5 stack safe.

## What's deliberately *not* here

- **Zod itself** — the section on boundaries *seeds* it (names it, shows the shape, explains the problem it solves) but the library lands in [Layer 5](../../../index.md), next to the frameworks that lean on it. You meet the pain now so the tool is relief later.
- **React's typed props and hooks** — typing components is Layer 5; this chapter types the *raw* DOM you'll build on top of first.
- **The capstone build** — putting all of Part 3 together into a small typed full-stack app by hand is the very next and final chapter, [Build — Capstone](../07_build_capstone/index.md). This chapter is the last of the *teaching*; that one is where you prove it.
