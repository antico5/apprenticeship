# Milestone 3 — types & validation

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 7: Build — Capstone · working time varies · this is a build, not a read.*

You have a working app with a hole in it: every `fetch` response is a cast, a promise to the compiler you never verified. This milestone closes the hole. You'll build a small reusable validation toolkit, run every byte that crosses the network through it, delete every lie, and turn `strict` green with no `any` anywhere you wrote it. When you're done the two programs won't just *happen* to agree — the compiler will guarantee it, and the runtime will catch it the moment they don't.

---

## Questions you'll be able to answer

What you'll **prove you can do**:

1. Can you seal a boundary — take `unknown` off the wire and narrow it to a real type with a hand-written guard, on both the server and the client?
2. Can you make one shared `types.ts` the single source of truth, such that changing it makes the compiler flag every place both ends must change?
3. Can you get to `strict`-clean with zero `any` you introduced — pinning the library `any`s you can't delete, and lying to the compiler nowhere?
4. Can you run the whole thing end to end and defend the boundary against a hostile client and a broken server?

---

## The three boundaries

Data enters your app in exactly three places, and every one of them hands you `unknown`:

1. **The request body**, server-side — sealed already in Milestone 1 with `readJson` (`→ unknown`) and `isNewTask`.
2. **The `fetch` response**, client-side — *not* sealed; that's the `as ApiResult<…>` debt from Milestone 2.
3. **The catch clause**, everywhere — `err` is `unknown` under `strict`; you've been narrowing it with `instanceof Error` already.

Boundary 2 is the work. Do it with a toolkit, not one-off checks, because you'll reuse the same pieces on both ends — which is itself the lesson (a shared validator is what Zod becomes in Layer 5).

## The guard toolkit

Start with one primitive that removes the ugliest part of hand-validation — proving a key exists on an `unknown` — and keeps you `any`-free:

```typescript
// A reusable guard: after this, TypeScript knows `value` has `key`, typed unknown.
function hasKey<K extends string>(value: unknown, key: K): value is Record<K, unknown> {
  return typeof value === "object" && value !== null && key in value;
}
```

`hasKey` is a [generic](../../05_generics_and_utility_types/index.md) [type guard](../../04_narrowing_and_discriminated_unions/index.md): feed it `unknown`, get back a value the compiler will let you read `key` off — as `unknown`, which you then narrow field by field. No `any`, no casts. Now the shapes, built from it:

```typescript
function isTask(value: unknown): value is Task {
  return (
    hasKey(value, "id") && typeof value.id === "string" &&
    hasKey(value, "title") && typeof value.title === "string" &&
    hasKey(value, "done") && typeof value.done === "boolean" &&
    hasKey(value, "createdAt") && typeof value.createdAt === "number"
  );
}

function isTaskArray(value: unknown): value is Task[] {
  return Array.isArray(value) && value.every(isTask);
}

function isApiResult(value: unknown): value is ApiResult<unknown> {
  if (!hasKey(value, "ok") || typeof value.ok !== "boolean") return false;
  return value.ok ? hasKey(value, "data") : hasKey(value, "error") && typeof value.error === "string";
}

// The delete endpoint returns `data: null` — a one-liner guard for it.
function isNull(value: unknown): value is null {
  return value === null;
}
```

Each is a `value is T` predicate that returns a plain boolean — TypeScript trusts the predicate, so a caller who guards on `isTask(x)` gets `x: Task` inside the branch. `isTaskArray` composes `isTask` with `.every` (an [array method](../../../part1_the_language/06_arrays_and_collections/index.md) that keeps the guard honest for every element). `isApiResult` validates the *envelope* — enough to trust `ok` and reach `data`, which the caller then checks with a `T`-specific guard. Read these and notice: this is tedious, repetitive, and exactly the kind of thing you'd rather *declare once* than write by hand. Hold that thought until the bridge — it's the Zod-shaped hole.

## The validated fetch helper

Now replace every `as` from Milestone 2 with one generic helper that runs the toolkit:

```typescript
async function api<T>(
  path: string,
  init: RequestInit,
  check: (value: unknown) => value is T,
): Promise<T> {
  const res = await fetch(path, init);
  const payload: unknown = await res.json(); // cage the library `any` as unknown
  if (!isApiResult(payload)) throw new Error("Malformed response envelope");
  if (!payload.ok) throw new Error(payload.error);
  if (!check(payload.data)) throw new Error("Response data failed validation");
  return payload.data; // genuinely T — checked, not promised
}
```

Trace the narrowing, because it's the whole milestone in nine lines. `res.json()` is `any`; you assign it to `unknown` immediately, so nothing can touch it yet. `isApiResult` narrows it to the envelope. `!payload.ok` narrows the [discriminated union](../../04_narrowing_and_discriminated_unions/index.md) to the error half, where `payload.error` is a real `string` to throw. Past that guard `payload` is the success half, so `payload.data` exists — as `unknown` — and `check` narrows *that* to `T`. The function's return type `Promise<T>` is now a fact the runtime enforced, not a cast you hoped was right. The four API calls collapse to one line each:

```typescript
const getTasks   = (): Promise<Task[]> => api("/api/tasks", { method: "GET" }, isTaskArray);
const createTask = (input: NewTask): Promise<Task> =>
  api("/api/tasks", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(input) }, isTask);
const toggleTask = (id: string): Promise<Task> => api(`/api/tasks/${id}/toggle`, { method: "POST" }, isTask);
const deleteTask = (id: string): Promise<null> => api(`/api/tasks/${id}`, { method: "DELETE" }, isNull);
```

Every `as ApiResult<…>` from Milestone 2 is gone. If the server ever sends a malformed task, the client throws a clear error and shows the error state — instead of rendering `undefined` into the page and leaving you to debug it three screens later. That is the difference between a promise and a fact, shipped.

## The `strict` / no-`any` sweep

Now make it airtight. Run `npm run typecheck` (`tsc --noEmit`) and get to zero. The rules you're holding yourself to:

- **No `any` you wrote.** `grep -rn "any" server client shared` should turn up nothing but the word inside comments. The two library `any`s you *can't* delete — `JSON.parse` and `res.json()` — are each pinned to `unknown` on the same line they appear. That's the allowed move, and ESLint's `no-explicit-any` won't flag it because you never wrote `any`.
- **No lies.** No `@ts-ignore`, and no `as` except the two `as unknown` pins (which widen, not narrow — the safe direction). Every place you're tempted to cast *down* to a type, there's a guard doing it honestly instead.
- **Catch clauses stay `unknown`.** Every `catch (err)` narrows with `instanceof Error` before reading `.message`.

Two optional hardenings worth knowing, mentioned so you can turn the dial with your mentor rather than reach for them blindly:

> **Stricter still.** `noUncheckedIndexedAccess` makes `array[i]` and `match[1]` come back as `T | undefined`, forcing you to handle the miss — more honest, more paperwork; try it and see the regex-capture code light up. And splitting into two tsconfigs (a server one without `"DOM"` in `lib`, a client one with it) stops the server file from ever *seeing* `document` — the professional setup, which you can adopt now or meet in Layer 5. Neither is required to pass; both are real.

## Lint, format, and one honest test

`npm run lint` and `npm run format` clean — the [Part 2, ch. 5](../../../part2_browser_and_node/05_tooling_and_debugging/index.md) tooling, now enforced. And, optional but recommended: write *one* real test, so the capstone has a green check that isn't your eyeballs. The store is the easy target — pure functions, no network:

```typescript
// server/store.test.ts — run with:  node --test dist/server/store.test.js  (after build)
import { test } from "node:test";
import assert from "node:assert/strict";
import { createTask, toggleTask, listTasks } from "./store.js";

test("create then toggle flips done", () => {
  const created = createTask({ title: "x" });
  assert.equal(created.done, false);
  const toggled = toggleTask(created.id);
  assert.equal(toggled?.done, true);
  assert.ok(listTasks().some((t) => t.id === created.id));
});
```

No framework, no config — Node's built-in test runner, the same "smallest honest version" spirit as the rest of the build. One green test is the seed of the testing discipline that becomes a Layer 6 rung.

## The payoff — prove the contract is shared

Everything above earns you the demonstration that justifies the whole architecture. Open `shared/types.ts` and add a field to `Task`:

```typescript
export interface Task {
  readonly id: string;
  title: string;
  done: boolean;
  readonly createdAt: number;
  priority: "low" | "high"; // ← add this
}
```

Run `npm run typecheck`. The compiler now lights up *both programs at once*: the server's `createTask` won't compile until it sets `priority`; the client's `isTask` guard won't compile until it checks `priority`; `renderTask` can now read it. One edit, in one file, and the type system walked you to every place on both ends of the network that has to change. **That is what a shared contract buys** — and it's the single thing this capstone was designed to make you feel. Then decide: keep `priority` and finish wiring it through (good), or revert it (fine) — either way you've seen the machine work.

---

## The mental model to keep

> **Types are a compile-time promise; validation is the runtime proof.** TypeScript checks every line you wrote and nothing the world sends you — so the type on a `fetch` response or a request body is a *claim*, worth exactly nothing until a runtime guard makes it true. The discipline is a single sentence: **`unknown` at every boundary, narrowed by a real check before you trust it.** Do that and your types stop being decoration and become guarantees. Skip it and `strict` mode is a costume — green all the way to the crash. The shared `types.ts` is where the two programs agree; the guards at each boundary are how each one keeps the agreement honest against a world that didn't sign it.

Next: [the rubric & the show-me](./05_rubric_and_show_me.md) — the studio review, the oral, and the map from what you built by hand to what Layer 5 hands you.

## Exercises — show me

1. **Kill the casts.** `grep -rn " as " client server` and show that the only hits are the two `as unknown` pins. Explain why widening to `unknown` is safe and narrowing with `as` wouldn't be. *(Proves: no lies.)*
2. **Hostile client.** With the app running, `curl -X POST localhost:8787/api/tasks -H 'Content-Type: application/json' -d '{"title": 42}'` and show the server answers `400` and stays up — the title-isn't-a-string case the guard catches. *(Proves: the incoming boundary.)*
3. **Broken server.** Make the server return a deliberately wrong shape for one request (e.g., `data: "oops"` on the list endpoint), reload the client, and show it renders the **error state** instead of crashing or rendering garbage. Revert. *(Proves: the response boundary — the debt from Milestone 2, paid.)*
4. **`strict` green, zero `any`.** Run `npm run typecheck` (clean) and `grep -rn "any" server client shared` (nothing outside comments). *(Proves: the sweep.)*
5. **The shared contract.** Do the `priority` edit above. Show the compiler flagging **both** the server and the client from that one change, and name each location before you fix or revert. *(Proves: one source of truth, enforced across the boundary.)*
6. **Green check.** `npm run lint` clean, and `node --test` shows your store test passing. *(Proves: tooling + the first test.)*
7. **End to end, once more.** `npm run build && npm start`, then add / toggle / delete through the UI, and trigger the empty, loading, and error states. The whole unit, running, in one browser tab talking to one Node process you wrote. *(Proves: it's done.)*
