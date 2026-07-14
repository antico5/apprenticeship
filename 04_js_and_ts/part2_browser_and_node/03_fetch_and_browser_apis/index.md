# 03 — Talking to servers: `fetch` & browser APIs

Table of contents for chapter 3 of [Part 2 — JavaScript in the Browser & Node](../index.md). This is **coverage/order, not a depth spec** — depth is a live dial turned in the room.

In [Layer 3](../../../03_html_and_css/index.md) you learned that a form submission is just an HTTP request, and that when you press submit the browser **navigates** — it tears down your page and loads the server's reply. That was the honest, original mechanic of the web. This chapter cashes in the other half of the promise made there: **the page can make that same HTTP request itself, in JavaScript, in the background, without leaving.** That tool is `fetch`, and it is how every modern app you use talks to its server.

This is also the big payoff of [Part 1](../../part1_the_language/index.md)'s async chapter. All that work on promises and `async`/`await` was building toward exactly this — because `fetch` returns a promise, and the request/response you learned to read in Layer 3 is finally something you make and inspect from code.

Everything here is raw, framework-free `fetch`. Data-fetching libraries and React's way of managing all this arrive in [Layer 5](../../../index.md) — and they'll arrive as relief, because you'll have felt the friction by hand first.

Work through the sections in order; **run every example** — this is a "hands on the keyboard" chapter. Use a real public test API (a [JSONPlaceholder](https://jsonplaceholder.typicode.com)-style endpoint) or your own local `python3 -m http.server`, both shown in the exercises.

1. 📄 [`fetch` basics — the request you make yourself](./sections/01_fetch_basics.md) — `fetch` returns a promise (the Part 1 payoff); the `Response` object; why reading JSON takes **two** awaits; a GET end-to-end; and how it all maps onto Layer 3's request/response and the DevTools **Network** tab. **The foundational leaf of the chapter.**
2. 📄 [Sending data — POST, PUT, PATCH, DELETE](./sections/02_sending_data.md) — the options object: `method`, `headers` (`Content-Type: application/json`), and `body: JSON.stringify(...)`; sending `FormData`; reading status codes; the shape of a real CRUD interaction — and a first look at what "a REST API" means (Layer 5/backend).
3. 📄 [Errors & loading states — the gotcha that bites everyone](./sections/03_errors_and_loading.md) — the trap: **`fetch` does not reject on 404/500** — you check `res.ok` yourself; network errors vs HTTP errors; `try`/`catch` around fetch; modelling **loading / success / empty / error** in the UI; and **CORS** — why the browser blocks some cross-origin requests and why it's the *server's* job to allow them.
4. 📄 [Storage & timers — the browser's memory and clock](./sections/04_storage_and_timers.md) — `localStorage`/`sessionStorage` (persist across reloads; strings only → `JSON.stringify`); `setTimeout`/`setInterval`/`clearInterval` and why you must clean up; and a one-line tour of the everyday globals `location`, `URL`, and `navigator`.
