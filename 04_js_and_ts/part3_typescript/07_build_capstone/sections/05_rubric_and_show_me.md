# The rubric & the show-me

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 7: Build — Capstone · working time varies · this is a build, not a read.*

Three milestone gates are behind you; what's left is the review, run exactly like a studio one — because that's what it's rehearsing. A reviewer with a rubric, your app on the screen, verification instead of vibes, and questions you answer out loud without notes. Same two rules as [Layer 3's review](../../../../03_html_and_css/10_build_capstone/sections/05_rubric_and_show_me.md): everything is **checked, not trusted** (each row carries the exact command that proves it), and the author **defends the work**, because code you can't explain is code that comes out. The difference this time is the surface area — this rubric spans the whole language unit, from closures to discriminated unions, from the event loop to a hand-rolled server. Run it on yourself first, green, before you book the review.

---

## Questions you'll be able to answer

What this final leaf proves:

1. Can your app pass a full rubric spanning the entire unit — JS core, async, DOM, events, `fetch`, Node, types, validation, tooling — each row verified live?
2. Can you defend any line orally: the closure, the event-loop ordering, the narrowing, the route — without notes?
3. Do you understand what you built well enough to say precisely what Layer 5 will automate, and why none of it will be magic?

---

## The rubric

Rows are grouped by **where each skill came from** — the unit, folded into one table. For each: the criterion, how the mentor verifies it (a command, a DevTools step, or a question — no vibes), and the pass bar. Run the whole thing yourself first; walking in green is the professional move.

| # | Criterion | How it's verified | Pass bar |
|---|-----------|-------------------|----------|
| **JS core (Part 1, ch. 1–7)** | | | |
| 1 | References vs values | Read `toggleTask`; "who else sees `task.done` change?" | Explains `.find` returns a reference into the array; mutation is in-place, no write-back |
| 2 | Closures | "How do the click handlers reach `state` without it being passed in?" | Names the module-scope closure the handlers capture |
| 3 | The array toolkit, right tool per job | Read the store + guards | `find`/`findIndex`/`splice`/`every`/`map` each used where it fits; no manual index fiddling where a method exists |
| **Async (Part 1, ch. 8)** | | | |
| 4 | Callbacks turned into a Promise | Read `readBody` | Resolves on `end`, rejects on `error`; explains why it's a Promise the router can `await` |
| 5 | `async`/`await` + event-loop order | "Why does 'Loading…' show before the list?" | Explains the sync `render` runs, `await` yields, the second render follows the response |
| 6 | No floating promises | `npm run lint` (`no-floating-promises`) | Clean; every async call awaited or deliberately `void`-marked |
| **DOM & events (Part 2, ch. 1–2)** | | | |
| 7 | UI is a function of state | Read `render`; look for stray DOM pokes | One `render(state)` rebuilds the list; no handler patches the DOM directly |
| 8 | Event delegation | DevTools listeners on `<ul>`; add 10 rows | Exactly one click listener, not one per row; uses `closest`/`dataset` |
| 9 | Default submit intercepted | Delete `preventDefault`, submit, observe reload; restore | Explains the Layer 3 → JS handoff; form no longer navigates |
| **fetch (Part 2, ch. 3)** | | | |
| 10 | Four typed calls, correct wire | Network tab / `curl` each verb | Right method, URL, headers, body per endpoint |
| 11 | Responses validated, not trusted | Read `api<T>`; break the server's shape | Bad response → error state, never rendered garbage |
| **Node (Part 2, ch. 4)** | | | |
| 12 | Hand-rolled server + routing | Read `index.ts`; hit a wrong method | Method+path dispatch by hand; `404`/`405` are deliberate, not accidental |
| 13 | Honest status codes | `curl -i` each case | `200`/`201`/`400`/`404`/`405`/`500` each correct for its case |
| 14 | Never crashes; safe static serving | Send invalid JSON; request `/../server/index.js` | Outer `try/catch` keeps the process up; traversal refused (`403`) |
| **TS types (Part 3, ch. 2–5)** | | | |
| 15 | One shared contract | Add a field to `Task` in `shared/types.ts`; `tsc` | Compiler flags **both** ends; exactly one definition, imported by both |
| 16 | Discriminated unions | Try reading `.data` on an error result / `.tasks` while loading | Compiler forbids it until the `ok`/`status` check narrows |
| 17 | Generics that earn it | Read `api<T>`, `hasKey<K>`, `must<T>` | Genuinely generic, not `any` wearing a `<T>` |
| 18 | `strict`, zero `any` | `npm run typecheck`; `grep -rn "any" src` | Clean; no `any`, `@ts-ignore`, or narrowing `as` (the two `as unknown` pins allowed) |
| **Validation (Part 3, ch. 6)** | | | |
| 19 | `unknown` at every boundary | Read `readJson`, `api`, the catch clauses | `JSON.parse` and `res.json()` pinned to `unknown`; `catch` is `unknown`, narrowed |
| 20 | Guards reject bad shapes | `curl` a `{title: 42}` body; break a response | Server → `400` and stays up; client → error state |
| **Tooling (Part 2, ch. 5 + Part 3, ch. 1)** | | | |
| 21 | The build is real, types erased | Diff `server/index.ts` vs `dist/server/index.js` | Points at code present in source, gone in output; explains erasure |
| 22 | Lint + format clean | `npm run lint`; `prettier --check .` | Zero errors; formatted |
| 23 | Runs end to end | `npm run build && npm start`; use the app | Add/toggle/delete work live; loading, empty, and error states all reachable |

Optional but encouraged (turn the dial with your mentor): a passing `node --test`, `noUncheckedIndexedAccess`, split server/client tsconfigs. None are required to pass; each is real, and each is a thing you'll meet again.

## The oral — explain it

The rubric checks the artifact; the oral checks **you**. Your mentor picks a handful and invents variants — this list is representative, not exhaustive. Answers come without notes, in your own words, pointed at *your* file, at whatever depth the follow-ups demand:

1. **Closures.** Your click handler reads `state`, but nothing passes it in. Explain the closure that makes that work — and what would break if `state` were declared inside a function instead of at module scope.
2. **The event loop.** Walk me from clicking "Add" to the new task on screen — every `await`, every `render`, in order. Why does the old list (or "Loading…") show first, and where exactly does the code yield?
3. **References vs values.** Toggling calls `.find()` then sets `.done`. Who else sees that change, and why? What would returning new objects with `.map()` change about it?
4. **`unknown` vs `any`.** `res.json()` and `JSON.parse` both hand you data. What type do you pin it to, why not `any`, and what does the compiler force you to do before you can use it?
5. **Discriminated unions.** Point at `ApiResult`. Why can't the client read `.data` before checking `.ok`? Show me the line where the type narrows — and do the same for `ViewState` and `.tasks`.
6. **Why manual DOM hurts.** Every mutation refetches and rebuilds the whole list. Name three specific ways that's wasteful or fragile, and say what React would do instead.
7. **No framework.** There's no Express here. Trace a `DELETE /api/tasks/3` from the raw request to the JSON response — how does it find its handler, and where would a `404` come from?
8. **The boundary.** A client POSTs `{ "title": 42 }`. Trace exactly what happens, and show me the single line that stops it becoming a bad task.
9. **The shared contract.** If I add `dueDate` to `Task` in `shared/types.ts`, what breaks, where, and why is that a feature, not a bug?
10. **The whole picture.** This is roughly 200 lines you wrote by hand. Name the four things Layer 5 automates — and for each, what you now understand that you wouldn't if you'd started with the framework.

There's no trick here. Every question is a mental model from this unit, pointed at your own code. If the milestones were built honestly — every line understood — the oral is a conversation. If lines got pasted, this is where they surface. That's the review working as designed.

## Definition of done

> **This capstone — and Part 3, and the language unit — is done when:** all 23 rubric rows pass, verified live; `strict` is green with zero `any` and no lies to the compiler; the app adds, toggles, and deletes against the live server through its loading, empty, and error states; lint and format are clean; the oral holds up without notes; and your mentor would be comfortable letting you touch a framework now — because you've proven you know what it's hiding. Not "mostly green." Not "green last week." Green, live, defended.

## The bridge — what you hand-built → what Layer 5 hands you

This is the point of the whole exercise. Everything you sweated over has a name one layer up, and you'll meet each as *relief, not magic*, because you built the raw version first:

| What you hand-built here | What Layer 5 hands you | What you now understand that you otherwise wouldn't |
|---|---|---|
| `render(state)` + `ViewState` + refetch-and-rebuild after every change | **React** — you set state, it re-renders and diffs the DOM for you | *Why* React exists and what it costs — you wrote the manual sync it deletes, and felt the state-vs-DOM bug farm firsthand |
| `http.createServer` + hand-matched method/path + regex `:id` + `sendJson` | **Next.js route handlers** — `app/api/tasks/route.ts`, method = an exported function, JSON helpers built in | That a route handler is *just* your dispatch, named and organized — no magic under it |
| `JSON.parse`/`res.json()` → `unknown` → hand-written `hasKey`/`isTask` guards | **Zod** — one schema declaration gives you the type *and* the runtime validator | That "parse, don't assume" is the whole idea; Zod is your tedious guards, declared once instead of written by hand |
| `const tasks: Task[] = []` in memory, gone on restart | **Postgres + Drizzle** — persistent, typed queries; your store functions become typed SQL | That the store is an *interface* (list/create/toggle/delete); swapping the array for a database changes the inside, not the shape |
| `ApiResult<T>` envelope + a shared `types.ts` imported by both ends | A typed client/server contract (route-handler inference, tRPC-style) | That the safety comes from *one shared source of truth*, not from careful coding on each side |
| `tsc && cp` → `node dist/server/index.js`, served by hand | **Vercel** — deploy is a `git push` | What "deploy" actually moves and runs, so the button isn't a mystery |

Read the middle column as a to-do list for Layer 5 and the right column as the reason you'll learn it fast. None of those tools will be a black box, because the box is a thing you already built. That was the plan from the [tower's first rung](../../../../index.md).

---

## The mental model to keep

> **A framework is a pile of decisions someone made so you wouldn't have to — and you can only evaluate a decision you understand.** You just made all of them yourself: how a request finds its handler, how state becomes pixels, where untrusted data gets checked, what a "type" is worth at runtime. When React, Next, Drizzle, and Zod arrive, they won't be spells; they'll be your own hand-built machinery, done better, and you'll know exactly what each one bought and what it cost — because for one small app, you were the framework. That is the difference between a developer who *uses* tools and one who *chooses* them, and it's the whole reason this unit made you build the raw version first.

---

## Check yourself

The rubric above **is** the show-me — run all 23 rows yourself, green, before the review. Then self-test the oral: answer all ten prompts out loud, alone, without notes — actually out loud, because knowing-in-your-head and explaining-in-words are different skills and the review tests the second. Any prompt where you catch yourself hand-waving points at the section of this unit to revisit *before* the review, not after. And do the bridge as its own exercise: cover the right two columns of that table and, for each thing you built, name the Layer 5 tool that replaces it and one sentence on what you understand that a framework-first learner wouldn't. When the table is green, the ten answers come out clean, and you can walk the bridge from memory — book the review. The language unit is one conversation from climbed, and Layer 5 is waiting.
