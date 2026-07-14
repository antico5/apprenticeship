# The brief — a small tool, handed to you like a real one

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 7: Build — Capstone · working time varies · this is a build, not a read.*

Back in [Layer 3's capstone](../../../../03_html_and_css/10_build_capstone/sections/01_the_brief.md) you learned to read a brief: separate the fixed from the free, restate it, spot the ambiguity before building. That was your first brief and the client was you. This is your second, and the framing is a notch more real: the studio needs a small internal tool, there's no time or appetite for a framework, and the person writing the ticket wants it *typed, hand-built, and reviewable line by line* — because it doubles as the proof that you own the stack before you're allowed to let a framework hide any of it from you. Same discipline as last time. Read it slowly, twice, with a pen.

---

## Questions you'll be able to answer

This is a capstone, so these aren't facts you'll *recall* — they're things you'll **prove you can do**, with a running app your mentor can open, click, `curl`, and read the source of:

1. Can you build a complete, typed, framework-free full-stack app — client, server, and the wire between them — from a brief, with no tutorial holding your hand?
2. Can you make one set of TypeScript types the **single source of truth** for two programs at once, so the compiler catches a mismatch between client and server before either runs?
3. Can you defend the boundary — take `unknown` data off the network and *validate* it into a real shape, on both ends, with zero `any`?
4. Can you explain every line — the closure, the event-loop ordering, the discriminated union, the hand-rolled route — under questioning, in review?

---

## The ticket

> **From:** studio lead
> **Subject:** tiny task tool — hand-built, typed
>
> We keep needing a dead-simple shared task list for small internal things, and I want a clean reference build of *our* stack done the hard way before anyone reaches for the framework version. Build me a task manager. A person opens a page, sees the list, types a task and adds it, ticks things off, deletes them. That's the whole product.
>
> Constraints are the interesting part. **No framework** — not React, not Express, not anything that routes or renders for you. A Node HTTP server you wrote, a browser page you wired by hand. **All TypeScript, `strict`, no `any`.** The types that describe a task live in *one* file that both the server and the browser import — I don't want the two ends drifting apart. And every byte that crosses the network gets checked before we trust it, because the browser can send us anything and the server can send the browser anything. Ship it clean: lint passes, formatted, and you can stand in front of it and tell me why every line is there.

That's the client speaking. The rest of this page turns it into requirements you can check off.

---

## What you're building

Three source folders and a compiler, wired like this:

```
  BROWSER  (client/main.ts)                   NODE  (server/index.ts)
  ┌──────────────────────────┐   HTTP/JSON    ┌──────────────────────────┐
  │ state: ViewState         │  ───────────►  │ http.createServer()      │
  │ render(state) → DOM      │   requests     │ route by hand (method+url)│
  │ fetch('/api/tasks', …)   │  ◄───────────  │ in-memory  tasks: Task[] │
  │ add / toggle / delete    │   ApiResult<T> │ JSON + honest status codes│
  └────────────┬─────────────┘                └────────────┬─────────────┘
               │                                            │
               └──────────────── import type ──────────────┘
                              shared/types.ts
                     one contract, enforced on both ends
```

The server also serves the client's files, so the page and the API live at the **same origin** — which means no CORS to fight (the thing you met in [Part 2, ch. 3](../../../part2_browser_and_node/03_fetch_and_browser_apis/index.md)). One `npm run build` compiles all three folders; one `npm start` serves the result. The store is an array in memory: restart the server and the list is empty. That's fine — persistence is a Layer 5 concern, and pretending otherwise now would be building the wrong muscle.

---

## Requirements

Each item is **required**. The [rubric](./05_rubric_and_show_me.md) checks every one, grouped by the part of the unit it came from.

### The API — a hand-rolled Node server ([Part 2, ch. 4](../../../part2_browser_and_node/04_nodejs/index.md))

- A Node HTTP server built on the `http` module — **no Express, no router library.** You match method and path yourself.
- Four typed CRUD endpoints over an in-memory store, each returning **JSON**:
  - `GET /api/tasks` — list every task.
  - `POST /api/tasks` — create one from a JSON body `{ title }`; the server assigns the `id`, `done: false`, and `createdAt`.
  - `POST /api/tasks/:id/toggle` — flip one task's `done`.
  - `DELETE /api/tasks/:id` — remove one.
- **Honest HTTP status codes:** `200` on read/toggle/delete, `201` on create, `400` on a bad body, `404` for an unknown id, `405` for a route that exists at a path but not for that method, `500` only for a genuine server fault.
- **Error handling that never crashes the process** ([Part 1, ch. 8](../../../part1_the_language/08_async_and_errors/index.md) errors + [Part 2, ch. 4](../../../part2_browser_and_node/04_nodejs/index.md) Node callbacks): a malformed request gets a clean `4xx`, not an unhandled exception that takes the server down.

### The client — a browser UI ([Part 2, ch. 1–3](../../../part2_browser_and_node/01_the_dom/index.md))

- Renders the task list **from data** — the DOM is rebuilt from your state, not hand-patched element by element.
- Lets the user **add, toggle, and delete**, each firing a `fetch` to the matching endpoint.
- Shows the three states every data screen owes its user: **loading** (before the first list arrives), **empty** (the list came back with nothing in it), and **error** (the request failed) — designed in from the start, not bolted on after.
- Intercepts the form's default submit ([Part 2, ch. 2](../../../part2_browser_and_node/02_events_and_interactivity/index.md)) — this is the "…and that's where JavaScript takes over" moment Layer 3 kept promising.

### The types — one shared contract ([Part 3, ch. 2–6](../../02_basic_types/index.md))

- A **shared `types.ts`** that *both* the client and the server import. A `Task`, the create-body shape, and the response envelope live there once and only once.
- **`strict` mode on, and no `any`** — not in an annotation you wrote, not smuggled in with `@ts-ignore`.
- **Every value that crosses the boundary is `unknown` first, then checked** ([Part 3, ch. 6](../../06_typescript_in_practice/index.md)): the server validates each incoming request body before it becomes a task; the client validates each `fetch` response before it trusts it. *Parse, don't assume* — on both ends.

### Quality — reviewable ([Part 2, ch. 5](../../../part2_browser_and_node/05_tooling_and_debugging/index.md))

- **ESLint and Prettier clean** — `npm run lint` passes, the code is formatted.
- **Every line explainable in review.** Same studio rule as always: if you can't say why a line is there, it comes out.

---

## Constraints

- **No frameworks. That's the entire point.** The moment you feel the wall — routing every request by hand, rebuilding the whole list after every change, writing a type guard for a shape you already declared — *that feeling is the deliverable.* It's the exact friction [Layer 5](../../../../index.md) removes, and you can only appreciate the removal if you've felt the friction. Reaching for a framework here isn't a shortcut; it's skipping the lesson.
- **No `any`, and no lying to the compiler.** No `any`, no `as` used to silence an error you should have handled, no `@ts-ignore`. `unknown` plus a real check is the honest move, and you learned it in [ch. 6](../../06_typescript_in_practice/index.md) for exactly this.
- **No untrusted data trusted.** Anything from `fetch`, `JSON.parse`, `req` bodies, or a catch clause is `unknown` until you prove otherwise. A capstone that assumes the network is well-behaved is a capstone with a hole in it.
- **Every line understood.** You've been inducted into this since Layer 3: in review anyone can point at any line and ask *"why is this here?"*, and "it broke when I removed it" is not an answer that survives. Build accordingly.

---

## The freedom clause

The **domain is yours** — as long as coverage is equal. A task manager is the recommended default because its four operations map cleanly onto the four verbs (create, read, toggle, delete) and its state is small enough to see whole. But if a **notes app**, a **bookmarks list**, a **reading list**, or a **link shortener** motivates you more, propose it — provided it still delivers *the same checklist*: a hand-rolled Node API with list/create/one-boolean-toggle/delete over an in-memory store, a browser client with loading/empty/error states, one shared `types.ts`, `strict` with no `any`, validation at both boundaries. The coverage is binding; the subject is not.

What's *not* negotiable, whatever the domain: the app must have a **list of things**, a way to **add** one, a way to **flip a boolean** on one, and a way to **remove** one. Those four exercise the full CRUD-over-HTTP shape the rubric checks. Pick a domain that has all four honestly, or take the default.

---

## The mental model to keep

> **A full-stack app is two programs that agree on a contract.** The client and the server run in different places, in different processes, and can't see each other's memory — the only thing they share is a set of message shapes and the promise to honor them. In this build that promise is a file: `types.ts`, imported by both, enforced by the compiler. Everything else — the routing, the rendering, the validation — is each side keeping its half of that contract at its own boundary. Get the contract right and shared, and the two programs stay honest with each other even as they drift apart in every other way. That single idea is what React, Next, and the rest are elaborate machines for; you're about to build the machine's smallest honest version by hand.

Next: [Milestone 1](./02_milestone_1_the_api.md) — the server, the store, and the shared types the whole app is built around.

---

## Check yourself

Brief-reading is the skill, and restating is the move. Before you write a line, answer these — out loud or on paper — and bring anything shaky to your mentor:

1. Without looking back: how many endpoints, and what HTTP method + path + status code is each one? What three UI states does the client owe the user?
2. Restate the whole brief **in your own words**, grouped however you like. Then say, in one sentence, what the *one* rule is that ties the client and server together — and what enforces it.
3. Which requirements are *fixed*, and where does the freedom clause actually give you room? Name three decisions the brief leaves entirely to you, and one it only *looks* like it leaves to you but doesn't.
4. What are the four constraints, and — one sentence each — *why* does each exist? For "no frameworks," your answer should mention pain-before-abstraction by name.
5. Point at the single most important design decision in the whole brief. (If you didn't say "one shared `types.ts`," reread the ticket.) Why is a shared contract worth more here than any amount of careful coding on each side alone?
6. Anything ambiguous? Write the question down now. Asking before you build is worth ten times asking after — the ask-good-questions thread, pointed at the studio's daily reality.
