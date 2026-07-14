# Milestone 2 — the client

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 7: Build — Capstone · working time varies · this is a build, not a read.*

The API works; now build the face. A single page that fetches the list, renders it from data, and lets the user add, toggle, and delete — each action a `fetch` to the server you already built. You'll type the DOM, model the screen's state as a discriminated union, and sync that state to the page **by hand**. That last part is the point of this milestone as much as the working app is: you're going to write the `render()` function React exists to write for you, and feel exactly why.

---

## Questions you'll be able to answer

What you'll **prove you can do**:

1. Can you drive a UI from a single state value — model loading/empty/ready/error as one discriminated union, and rebuild the DOM as a pure function of it?
2. Can you wire user actions to `fetch` calls, handle one event for a whole list with delegation, and stop a form's default submit so JavaScript can take over?
3. Can you type the DOM honestly — get real element types out of `querySelector` without lying to the compiler?
4. Can you name the pain — say precisely why hand-syncing state to the DOM is fragile, and what a framework would do instead?

---

## The page

Minimal, semantic, and using every Layer 3 habit you own — a labeled input, a live region for status, one `<script type="module">`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Tasks</title>
    <link rel="stylesheet" href="/styles.css" />
  </head>
  <body>
    <main>
      <h1>Tasks</h1>
      <form id="new-task-form">
        <label for="title">New task</label>
        <input id="title" name="title" required autocomplete="off" />
        <button type="submit">Add</button>
      </form>
      <p id="status" role="status"></p>
      <ul id="task-list"></ul>
    </main>
    <script type="module" src="/main.js"></script>
  </body>
</html>
```

`role="status"` makes the status line a polite live region, so "Loading…" and error text reach a screen reader — the a11y habit from Layer 3, carried forward for free. The stylesheet is your call; a dozen lines is plenty. The whole app is `main.ts`.

## Serve the page from the server

The client can't run until the server hands it out — so finish the `serveStatic` the API left as a stub in Milestone 1. Same-origin (page and API from one server) is the choice that spared you CORS:

```typescript
// server/index.ts — the static handler the router already calls
import { readFile } from "node:fs/promises";
import { fileURLToPath } from "node:url";
import { dirname, join, extname } from "node:path";

const webRoot = join(dirname(fileURLToPath(import.meta.url)), "..", "client"); // dist/client
const TYPES: Record<string, string> = { ".html": "text/html", ".css": "text/css", ".js": "text/javascript" };

async function serveStatic(path: string, res: ServerResponse): Promise<void> {
  const filePath = join(webRoot, path === "/" ? "index.html" : path);
  if (!filePath.startsWith(webRoot)) {
    res.writeHead(403).end("Forbidden"); // a request like /../server/index.js must not escape
    return;
  }
  try {
    res.writeHead(200, { "Content-Type": TYPES[extname(filePath)] ?? "text/plain" });
    res.end(await readFile(filePath));
  } catch {
    res.writeHead(404).end("Not found");
  }
}
```

The one line that isn't obvious is the guard: `join` collapses any `..`, and if the result escapes `webRoot`, you refuse it — otherwise `GET /../server/index.js` would hand a stranger your source. Smallest real security check in the app; be ready to explain it. Now `npm run build && npm start` serves the page and the API from one origin.

## Typing the DOM without lying

`document.querySelector("#title")` returns `Element | null` — TypeScript can't see your HTML, so it won't tell you that's an `<input>` (the exact hole from [ch. 6](../../06_typescript_in_practice/index.md)). The lazy fix is `as HTMLInputElement`. The honest fix is a tiny helper that *checks at runtime* and narrows for real:

```typescript
function must<T extends Element>(selector: string, type: new () => T): T {
  const el = document.querySelector(selector);
  if (!(el instanceof type)) {
    throw new Error(`Expected ${selector} to be a ${type.name}`);
  }
  return el; // narrowed to T by the instanceof check — no `as`, no lie
}

const form = must("#new-task-form", HTMLFormElement);
const input = must("#title", HTMLInputElement);
const list = must("#task-list", HTMLUListElement);
const statusEl = must("#status", HTMLParagraphElement);
```

`must` is a [generic](../../05_generics_and_utility_types/index.md) with an `instanceof` [type guard](../../04_narrowing_and_discriminated_unions/index.md) inside it: pass a DOM class, get an instance of that class back or a thrown error — never `null`, never a wrong type silently sailing through. This is the difference ch. 6 drew between `as` (a promise) and a check (a fact), turned into one reusable tool. Every element reference below is real.

## The state — one discriminated union

Here's the design decision that makes the whole client tractable. The screen is *always* in exactly one of four situations, so model it as one value:

```typescript
import type { ApiResult, Task, NewTask } from "../shared/types.js";

type ViewState =
  | { status: "loading" }
  | { status: "ready"; tasks: Task[] }
  | { status: "error"; message: string };

let state: ViewState = { status: "loading" };
```

This is the exact `{ status: "loading" } | { status: "ready"; … } | { status: "error"; … }` shape [ch. 4](../../04_narrowing_and_discriminated_unions/index.md) taught you — now driving a real screen instead of a textbook example. "Empty" isn't a fourth case; it's `ready` with `tasks: []`, which keeps the union honest (empty *is* a successful load that happened to return nothing). The rule you're committing to: **the UI is a function of `state`, and nothing else.** Change `state`, call `render()`, done. No handler reaches into the DOM to tweak one thing.

## Rendering — state to DOM, by hand

```typescript
function render(): void {
  if (state.status === "loading") {
    statusEl.textContent = "Loading…";
    list.replaceChildren();
    return;
  }
  if (state.status === "error") {
    statusEl.textContent = `Error: ${state.message}`;
    list.replaceChildren();
    return;
  }
  // state.status === "ready" — TypeScript knows `tasks` exists here
  statusEl.textContent = state.tasks.length === 0 ? "No tasks yet." : "";
  list.replaceChildren(...state.tasks.map(renderTask));
}

function renderTask(task: Task): HTMLLIElement {
  const li = document.createElement("li");
  li.dataset.id = task.id;

  const toggle = document.createElement("input");
  toggle.type = "checkbox";
  toggle.checked = task.done;
  toggle.dataset.action = "toggle";

  const label = document.createElement("span");
  label.textContent = task.title;
  if (task.done) label.classList.add("done");

  const del = document.createElement("button");
  del.textContent = "Delete";
  del.dataset.action = "delete";

  li.append(toggle, label, del);
  return li;
}
```

Look at what the discriminated union bought you: inside the `ready` branch, `state.tasks` is *known to exist* — read it in the `loading` branch and the compiler stops you, because there's no `tasks` on `{ status: "loading" }`. Touching the wrong field is a compile error, not a runtime `undefined`. That's the entire promise of ch. 4, cashed. Each `<li>` stamps its task id into `data-id` and each control its verb into `data-action` — you'll see why in one second. `replaceChildren()` wipes the list and rebuilds it whole: crude, correct, and the seed of the pain below.

## Events — one listener for the whole list

You don't add a listener per row. You add *one* to the `<ul>` and read which control was clicked — [event delegation](../../../part2_browser_and_node/02_events_and_interactivity/index.md), because rows come and go but the list stays:

```typescript
list.addEventListener("click", (event) => {
  const el = event.target;
  if (!(el instanceof HTMLElement)) return;
  const li = el.closest("li");
  const id = li?.dataset.id;
  if (id === undefined) return;

  if (el.dataset.action === "toggle") void mutate(() => toggleTask(id));
  if (el.dataset.action === "delete") void mutate(() => deleteTask(id));
});

form.addEventListener("submit", (event) => {
  event.preventDefault(); // stop the browser's default GET navigation
  const title = input.value.trim();
  if (title.length === 0) return;
  input.value = "";
  void mutate(() => createTask({ title }));
});
```

`event.preventDefault()` is the "…and that's where JavaScript takes over" line Layer 3 kept promising: without it the form navigates and the page reloads; with it, you own the submit. The `void` in front of each async call is deliberate too — it tells ESLint's `no-floating-promises` (from [Part 2, ch. 5](../../../part2_browser_and_node/05_tooling_and_debugging/index.md)) "yes, I meant to fire this and not await it here." `event.target` is `EventTarget | null`, so you narrow it with `instanceof HTMLElement` before touching `.dataset` — the boundary discipline, even inside the browser.

## Talking to the API

The `fetch` calls. Note what's honest and what's a promissory note:

```typescript
async function getTasks(): Promise<Task[]> {
  const res = await fetch("/api/tasks");
  const body = (await res.json()) as ApiResult<Task[]>; // a PROMISE, not a checked fact
  if (!body.ok) throw new Error(body.error);
  return body.data;
}

async function createTask(input: NewTask): Promise<void> {
  const res = await fetch("/api/tasks", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(input),
  });
  const body = (await res.json()) as ApiResult<Task>;
  if (!body.ok) throw new Error(body.error);
}

function toggleTask(id: string): Promise<Response> {
  return fetch(`/api/tasks/${id}/toggle`, { method: "POST" });
}
function deleteTask(id: string): Promise<Response> {
  return fetch(`/api/tasks/${id}`, { method: "DELETE" });
}
```

That `as ApiResult<Task[]>` is a **lie you're borrowing against.** `res.json()` is typed `any`; casting it to your envelope tells the compiler "trust me" — exactly [ch. 6's](../../06_typescript_in_practice/index.md) *"a promise you make to the compiler, not a fact it checked."* It works, and breaks silently the day the server sends something else. [Milestone 3](./04_milestone_3_types_and_validation.md) pays this debt off — every cast becomes a real runtime check. Leave them in for now; remember where they are.

## Wiring it together

```typescript
async function load(): Promise<void> {
  state = { status: "loading" };
  render();
  try {
    state = { status: "ready", tasks: await getTasks() };
  } catch (err) {
    state = { status: "error", message: err instanceof Error ? err.message : "Failed" };
  }
  render();
}

// Every mutation: do it, then reload the whole list from the server.
async function mutate(action: () => Promise<unknown>): Promise<void> {
  try {
    await action();
    await load();
  } catch (err) {
    state = { status: "error", message: err instanceof Error ? err.message : "Failed" };
    render();
  }
}

void load(); // boot
```

`load` sets `loading` and renders (so "Loading…" shows *before* the network answers — that ordering is the [event loop](../../../part1_the_language/08_async_and_errors/index.md): the synchronous `render()` runs, `await` yields, the response returns, you render again), then flips to `ready` or `error`. Catch clauses are `unknown` under `strict`, so you narrow `err` with `instanceof Error` before reading `.message` — the boundary again, at the error edge.

## Name the pain

Stop and feel what you just wrote — this is the milestone's real lesson. **After every change you throw the whole list away and rebuild it** — `mutate` refetches, `render` calls `replaceChildren`. Tick one box and all fifty `<li>`s are destroyed and recreated. There's a state-vs-DOM disagreement built in, too: clicking the checkbox flips it in the DOM instantly, but the truth lives on the server, so for a few milliseconds the page shows what the state doesn't yet know — until the refetch corrects it. This is the fragility [Part 2, ch. 2](../../../part2_browser_and_node/02_events_and_interactivity/index.md) warned you about: **manual state-to-DOM sync doesn't scale, and keeping them in agreement is a bug farm.** Both your options were bad — rebuild everything (wasteful) or hand-patch the changed row (fast, but now you track which DOM node maps to which task, and *that's* the bug farm) — and you picked rebuild-everything because it's the only obviously correct one. Hold that feeling: it's the precise problem React was built to delete, and the relief arrives in [Layer 5](../../../../index.md).

---

## The gate

Milestone 2 is done when the built app (`npm run build && npm start`, open `http://localhost:8787`) **adds, toggles, and deletes tasks against the live API**, and visibly shows all three states — loading on first paint, empty when the list is clear, error when the server is down. Prove each below.

## The mental model to keep

> **A UI is a function of state — and without a framework, you are that function.** Every screen reduces to one equation: *given this data, these pixels.* You wrote that mapping by hand as `render(state)`, and you paid for it by hand too — rebuilding the whole list after every change, because keeping the DOM and the state in agreement any cleverer way is a bug farm you just felt the edge of. That equation, `UI = f(state)`, is precisely what React formalizes and optimizes. You now own the raw version, so when React runs it for you, it won't be magic — it'll be the `render()` you already wrote, done faster, with the manual sync deleted.

## Exercises — show me

1. **The happy path.** Load the page, add three tasks, toggle one, delete another. Show the list staying correct through all of it. *(Proves: render-from-state, all three verbs, delegation.)*
2. **The three states, on demand.** Show **empty** (fresh server, "No tasks yet."). Show **loading** (throttle the network in DevTools and reload — "Loading…" appears first). Show **error** (stop the server, then click Add — the error state renders instead of a silent failure). *(Proves: the `ViewState` union driving the screen.)*
3. **Delegation, proven.** Open DevTools and show there is exactly **one** click listener on the `<ul>`, not one per row — add ten tasks and confirm the count doesn't grow. *(Proves: you understood why delegation, not just that it works.)*
4. **`preventDefault`, proven.** Temporarily delete the `event.preventDefault()` line, submit the form, and describe what happens (the page navigates/reloads). Put it back. *(Proves the Layer 3 → Layer 4 handoff.)*
5. **Find the lie.** Point at the `as ApiResult<…>` casts and explain, in one sentence each, what promise you made the compiler and how the app would break if the server broke it. *(Proves you know exactly what Milestone 3 has to fix.)*
6. **The pain, in your words.** Toggle a task and narrate what happens to the DOM, start to finish. Then answer: what would you *rather* have written than `render()` + refetch, and why can't you have it without a framework? *(Proves the pain landed.)*

Next: [Milestone 3](./04_milestone_3_types_and_validation.md) — pay off every `as`, share the contract for real, and make `strict` green end to end.
