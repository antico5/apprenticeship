# Part 2 — JavaScript in the Browser & Node

Part 2 of [Layer 4 — JavaScript & TypeScript](../index.md). The same language from Part 1, now in its two real homes: the **browser** (where it drives the page) and **Node** (where it runs on the OS). This is where the language stops being exercises and starts doing real work — and where the deferred interactions from [Layer 3](../../03_html_and_css/index.md) finally get built.

## Chapters

1. [The DOM: JavaScript meets the page](./01_the_dom/index.md) — the page as a live tree; selecting, reading, changing, creating and removing elements.
2. [Events & interactivity](./02_events_and_interactivity/index.md) — listeners, the event object, bubbling & delegation; building the modal/tabs/hamburger/validation Layer 3 deferred — and feeling why manual UI-syncing hurts (foreshadow React).
3. [Talking to servers: `fetch` & browser APIs](./03_fetch_and_browser_apis/index.md) — `fetch`, JSON, async in practice, CORS, `localStorage`, timers (payoff of Layer 3's request/response & forms).
4. [JavaScript in Node](./04_nodejs/index.md) — the same language on the OS; `process`/`process.env`, the filesystem, and a tiny hand-rolled HTTP server (payoff of "a server is a program"; foreshadow Next).
5. [Tooling & debugging](./05_tooling_and_debugging/index.md) — the debugger over `console.log`, stack traces, ESLint & Prettier, the reproduce→inspect→fix loop.
