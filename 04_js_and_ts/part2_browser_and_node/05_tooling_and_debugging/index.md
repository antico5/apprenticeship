# Chapter 5 — Tooling & debugging

Part of [Part 2 — JavaScript in the Browser & Node](../index.md).

All of Part 2 was building: the DOM, events, `fetch`, a hand-rolled Node server. And all of Part 2, quietly, was breaking — a handler that fired twice, a `fetch` whose data came back the wrong shape, a `TypeError` at the worst moment. Every time, your instrument was the same: drop in a `console.log`, run it again, squint. That reflex got you here, and it has a ceiling you've probably already felt.

This chapter is about the professional's real toolkit for the two universal experiences of writing code. The first is *it's broken and I don't know why* — and the answer is **debugging**: freezing a running program to look inside it (the debugger), reading the error it already handed you (stack traces), and using the console properly instead of blindly. The second is *it works, but I never want it to break this way again* — and the answer is **tooling**: a linter that catches a whole class of bugs before you even run the code, and a formatter that ends every argument about style. None of this is JavaScript-specific trivia; these are the tools and habits that follow you into React, Next, Postgres — the rest of the tower.

It's also the chapter where a thread that's run since day one finally gets its sharpest form. Layer 1 taught *inspect first, then ask*: read the error, check the manual, bring a specific question. Layer 3 made it visual with DevTools and named the loop **reproduce → inspect → fix**. Here it becomes a full engineering discipline — because now you have the debugger, you can read any stack trace without flinching, and you know how to ask a machine to catch your mistakes for you. This is the leaf where you stop poking code until it works and start *diagnosing* it.

Keep a browser with DevTools open and a terminal ready — this chapter is unusually hands-on, and none of it lands by reading alone.

## Sections

1. [The debugger: freezing time](./sections/01_the_debugger.md) — why a breakpoint beats `console.log`; setting breakpoints in browser DevTools (Sources) and in Node (`--inspect` / the editor debugger); stepping over/into/out, reading scope, variables, and the call stack; watch and conditional breakpoints; the `debugger` statement.
2. [Reading errors without fear](./sections/02_reading_errors.md) — a stack trace read top-down; what `TypeError`, `ReferenceError`, and `SyntaxError` each usually mean; why async traces look cut off; finding the one line that's actually *your* bug; turning an error into a good question (the Layer 1 discipline).
3. [The console, done properly](./sections/03_console_and_techniques.md) — `console` beyond `log`: `table`, `dir`, `group`, `time`, `assert`, `warn`/`error`; logging objects without lying to yourself; the `{ myUser }` shorthand; bisecting a bug with no tools at all; and knowing when to log versus when to open the debugger.
4. [ESLint & Prettier: catch it before it runs](./sections/04_lint_and_format.md) — the linter that flags risky code before runtime and the formatter that ends style arguments; what each is *for*; installing and running them with npm (Layer 1 callback), and editor-on-save; why every studio project ships both; and where types come in (Part 3).

## What's deliberately *not* here

- **TypeScript's tooling** — the type-checker (`tsc`), `tsconfig`, and the typed lint rules that need type information are [Part 3](../../part3_typescript/index.md). This chapter is deliberately JavaScript-general: everything here works on plain `.js`, and everything here still applies once types arrive on top.
- **Testing frameworks** — Vitest/Jest, mocking, and testing *as a discipline* belong to [Layer 6 — Professional Practices](../../../index.md). Debugging is finding a bug you have; testing is proving bugs *aren't* there. Related, but different chapters.
- **CI, pre-commit hooks, and enforcing lint/format on the whole team** — running these tools automatically on every commit and pull request is a Layer 6 concern. Here you learn to run them on *your* machine, by hand and on save; wiring them into the team's pipeline comes later.
