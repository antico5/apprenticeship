# Chapter 7 — Build — Capstone

Part of [Part 3 — TypeScript](../index.md).

Every chapter before this one taught you a piece: values and closures, the event loop, the DOM, `fetch`, a hand-rolled Node server, then the whole type system on top. This chapter asks the only question that matters at the end of a unit — **can you put it together without a tutorial?** You'll build one small, real thing that touches all of it at once: a typed, framework-free full-stack app. A browser client that renders a list and mutates it through user actions; a Node HTTP server you route by hand; a JSON API between them; and a single shared `types.ts` that both ends import, so the contract is enforced by the compiler instead of by hope. Everything in `strict` mode, no `any`, every byte crossing the network validated before you trust it.

This is deliberately the **hand-built version of the Layer 5 stack.** What you assemble here from `http.createServer`, a `render()` function, and hand-written type guards is precisely what React, Next route handlers, Drizzle, and Zod will hand you *for free* one layer up. Building the raw version first is the whole point of the apprenticeship's ordering (*pain before abstraction*): when the frameworks arrive, none of them will be magic, because you'll have already felt the exact friction each one removes. The [rubric](./sections/05_rubric_and_show_me.md) closes with that map, explicitly — what you built by hand, next to what replaces it.

Work it as five leaves: read the brief and restate it; build the API; build the client; then tighten the types and validation across the boundary and run the whole thing end to end; then review it against the rubric like a studio would. This is a build, not a read — budget real hours, and don't skip the gates.

## Sections

1. [The brief](./sections/01_the_brief.md) — the work handed to you the way it arrives at the studio: a brief with requirements, constraints, and a freedom clause. What you're building, what's fixed, what's your call — and the professional skill of restating it before you write a line.
2. [Milestone 1 — the API](./sections/02_milestone_1_the_api.md) — the typed Node server: the shared types, an `http` server you route by hand, an in-memory store, JSON responses with honest status codes, and errors that never crash the process. Gate: every endpoint answers correctly to `curl`.
3. [Milestone 2 — the client](./sections/03_milestone_2_the_client.md) — the browser UI: render the list from data, wire add/toggle/delete through `fetch`, and sync state to the DOM by hand — feeling the exact pain React exists to delete. Loading, empty, and error states included, not bolted on.
4. [Milestone 3 — types & validation](./sections/04_milestone_3_types_and_validation.md) — tighten the whole thing: one shared contract used on both ends, `unknown` narrowed to real shapes at every boundary, `strict` green with zero `any`, lint and format clean. Run it end to end.
5. [The rubric & the show-me](./sections/05_rubric_and_show_me.md) — the studio review: a rubric grouped by where each skill came from, the oral "explain it" prompts, the definition of done, and the bridge — an explicit map from what you hand-built here to what Layer 5 automates.

Back to [Part 3 — TypeScript](../index.md).
