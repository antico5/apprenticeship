# Chapter 8 — Asynchronous JavaScript & error handling

Chapter 8 of [Part 1 — The Language](../index.md). This is the chapter where JavaScript stops being a calculator that runs top-to-bottom and starts being the language of *waiting* — for a network reply, a file, a timer, a click. Almost everything real a program does involves waiting, and JavaScript has a very particular, initially surprising way of handling it. Get this chapter into your bones and the rest of your career gets easier; skip it and you'll write code that mysteriously "does nothing," freezes the page, or logs `undefined` where the data should be.

## The arc — pain, then relief

This chapter is deliberately shaped as one long climb. Each rung exposes the friction the next one removes, so every new tool arrives as **relief, not magic** — the connective tissue of this whole training plan:

- **Callbacks** are the original async pattern. They work — until dependent steps nest into a rightward "pyramid of doom" and you lose control of your own program's flow. *(That's the pain.)*
- **Promises** turn "the answer, later" into a first-class value you can hold and *chain*, flattening the pyramid and giving you one error handler for the whole sequence. *(First relief.)*
- **`async`/`await`** is a readable skin over promises: asynchronous code that reads top-to-bottom like ordinary code. *(The real relief — and where you'll live.)*

Error handling isn't a separate chapter — it lives here, in section 5, because *async and errors are the same problem*. The whole reason `async`/`await` feels like coming home is that it lets `try`/`catch` work again for asynchronous code, which callbacks broke. You can't understand one without the other.

## Sections

1. [Why async? Single-threaded JS and the event loop](./sections/01_why_async.md) — one thread, one call stack; blocking vs non-blocking; the event loop drawn in ASCII; why a blocking call freezes *everything*; `setTimeout` as the first proof.
2. [Callbacks — the original pattern, and its pain](./sections/02_callbacks.md) — callbacks as "call me when you're done"; timer and event-style callbacks; callback hell / the pyramid of doom; inversion of control and why nested callbacks don't compose.
3. [Promises — a value that arrives later](./sections/03_promises.md) — the three states; `.then`/`.catch`/`.finally`; chaining to flatten the pyramid; `new Promise`, `resolve`/`reject`, `Promise.resolve`.
4. [`async`/`await` — asynchronous code that reads like synchronous](./sections/04_async_await.md) — `await` a promise; why an `async` function always returns a promise; sequential awaits vs parallel work, and the accidental-serial gotcha.
5. [Errors — `throw`, `try`/`catch`, and failing usefully](./sections/05_errors.md) — the `Error` family; `try`/`catch`/`finally`; custom error classes; handling async errors; catch-here vs let-it-bubble; messages that actually help.
6. [Running work in parallel — `Promise.all` and friends](./sections/06_parallel_async.md) — `Promise.all` (all-or-first-failure), `allSettled`, `race`; concurrency on purpose; and the classic `await`-in-a-`for`-loop bug with its one-line fix.

## How to read this chapter

Every example runs in Node — save it to a file and run `node file.js`, or paste it into the Node REPL. **Run every one, and change the numbers.** Async is one of the few topics where reading the code genuinely isn't enough: the whole subject is about *when things happen*, and you only build the intuition by watching the output come out in an order that surprises you, then working out why. Predict the output on paper first; let Node correct you.
