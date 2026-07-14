# Running work in parallel — `Promise.all` and friends

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 8: Asynchronous JavaScript & error handling · reading time ~25–40 min · run every example.*

Section 4 left you with a warning and a hand-rolled fix: two `await`s in a row on *independent* work run one-after-another, wasting time, and you can overlap them by starting the work before you await it. That manual "start them all, then await each" dance works, but it's clumsy — three variables and six lines to run three things at once — and it gets genuinely unwieldy when "three things" becomes "however many users are in this list."

This section gives you the real tools: **`Promise.all`, `Promise.allSettled`, and `Promise.race`** — combinators that take a bunch of promises and give you back a single promise, so you can run whole batches of independent async work *concurrently* and wait for them with one `await`. Then we'll nail the single most common performance bug in real JavaScript — the `await` hiding inside a `for` loop — and its one-line fix. This is the section that turns "my page loads in 8 seconds" into "my page loads in 1."

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you run several independent async operations **concurrently** rather than one at a time?
2. What does `Promise.all` do — and what happens to the whole thing when **one** of its promises rejects?
3. When do you want `Promise.allSettled` instead of `Promise.all`?
4. What is `Promise.race` for?
5. What is the classic "`await` inside a `for` loop" bug, and what's the fix?

---

## The one idea underneath all of it

Before the tools, re-anchor the idea section 4 gave you, because *everything* here depends on it:

> **Calling an async function *starts* the work and hands you a promise immediately. `await` is only the pause.**

So the recipe for concurrency is always the same two beats: **(1) start all the work — collect the promises, now all in flight at once — then (2) wait for them together.** The combinators below are just clean, powerful ways to do beat (2) over a whole collection. If you hold that one sentence, none of this is memorization.

Let's give ourselves a timeable fake:

```js
// Resolves with `label` after `ms` — our stand-in for a slow network call.
function fetchThing(label, ms) {
  return new Promise((resolve) => {
    setTimeout(() => resolve(label), ms);
  });
}
```

---

## `Promise.all` — everything, or the first failure

> **You need three independent things, and you want to continue only when *all* of them are ready. How do you wait for a whole batch as if it were one promise?**

`Promise.all(arrayOfPromises)` takes an array of promises and returns **one promise** that:

- **fulfills** when *every* input promise has fulfilled — with an **array of their results, in the same order** you passed them (order of *results*, not order of *finishing*), and
- **rejects** the instant *any one* input promise rejects — with that first rejection's reason.

The timing is the whole point. Because you start all three before awaiting, they overlap:

```js
async function loadAll() {
  const t = Date.now();
  const [a, b, c] = await Promise.all([
    fetchThing("posts", 1000),
    fetchThing("comments", 1000),
    fetchThing("likes", 1000),
  ]);
  console.log(a, b, c, "in", Date.now() - t, "ms"); // ≈ 1000 ms, not 3000
}
loadAll();
```

Three one-second calls, **one second total** — they ran concurrently, and `await Promise.all` waited for the last one to land. Compare to awaiting them on three separate lines (≈3000 ms from section 4). Same work, a third of the wall-clock time. The array destructuring (`[a, b, c]`) reads out the results positionally, and because the order is guaranteed, `a` is always `posts` even if `likes` happened to finish first.

Now the failure behavior, which you *must* internalize — it's called **fail-fast**:

```js
async function loadAllFailFast() {
  try {
    const results = await Promise.all([
      fetchThing("ok-1", 500),
      Promise.reject(new Error("boom from #2")),
      fetchThing("ok-3", 500),
    ]);
    console.log(results); // never reached
  } catch (err) {
    console.error("Promise.all rejected:", err.message); // "boom from #2"
  }
}
```

The moment #2 rejects, the whole `Promise.all` rejects with *that* error — you don't get partial results, you get the first failure. Two things to be precise about, because they surprise people:

- **You lose the successes.** Even if #1 and #3 fulfilled, `Promise.all` gives you *nothing* but the error. It's all-or-nothing: either the full array of results, or the first rejection.
- **The others aren't cancelled.** JavaScript has no built-in way to cancel a promise, so `ok-1` and `ok-3` keep running to completion in the background — their results are simply discarded. `Promise.all` rejecting means "I'm not waiting for the rest," not "I stopped the rest."

`Promise.all` is the right default when you need *all* the pieces to proceed and any missing piece means the whole operation is a bust — which is most "load everything this page needs" situations. But sometimes one failure *shouldn't* sink the batch. For that, its sibling.

---

## `Promise.allSettled` — every outcome, failures included

> **A dashboard loads ten independent widgets. One widget's API is down. With `Promise.all`, that single failure blanks the entire dashboard. How do you get the nine that worked *and* know the one that didn't?**

`Promise.allSettled(arrayOfPromises)` waits for **every** promise to settle and **never rejects**. It always fulfills, with an array of *result descriptor* objects — one per input, in order — each telling you how that one turned out:

- `{ status: "fulfilled", value: … }` for the ones that succeeded, or
- `{ status: "rejected", reason: … }` for the ones that failed.

```js
async function loadWidgets() {
  const results = await Promise.allSettled([
    fetchThing("weather", 400),
    Promise.reject(new Error("stocks API down")),
    fetchThing("calendar", 600),
  ]);

  for (const r of results) {
    if (r.status === "fulfilled") console.log("✓", r.value);
    else                          console.log("✗ failed:", r.reason.message);
  }
}
loadWidgets();
```

Output:

```
✓ weather
✗ failed: stocks API down
✓ calendar
```

No `try/catch` needed around it — `allSettled` won't reject — and you get to render the nine widgets that loaded while showing a small "couldn't load" state for the one that didn't. **Reach for `allSettled` whenever the items are independent and a partial result is genuinely useful:** dashboards, sending notifications to a list of users (one bad address shouldn't stop the rest), batch imports where you want a report of which rows failed. The rule of thumb: **`all` when you need every piece to go on; `allSettled` when you want every outcome and can tolerate some failing.**

---

## `Promise.race` — first to settle wins

> **You want whichever of several answers arrives first — or you want to give an operation a deadline and give up if it's too slow. How do you act on the *first* promise to finish?**

`Promise.race(arrayOfPromises)` settles as soon as the **first** input settles — fulfilling if that first one fulfilled, rejecting if it rejected — and ignores the rest. The classic, genuinely useful application is a **timeout**: race your real work against a promise that rejects after N milliseconds.

```js
function timeout(ms) {
  return new Promise((_, reject) => {
    setTimeout(() => reject(new Error(`timed out after ${ms}ms`)), ms);
  });
}

async function withDeadline() {
  try {
    const result = await Promise.race([
      fetchThing("slow-server", 3000), // the real work: 3 seconds
      timeout(1000),                   // the deadline: reject at 1 second
    ]);
    console.log("got:", result);
  } catch (err) {
    console.error(err.message); // "timed out after 1000ms" — the timeout won the race
  }
}
withDeadline();
```

The real fetch takes 3 seconds; the timeout rejects at 1; the timeout wins the race, so the whole thing rejects at 1 second and you handle it instead of hanging forever. (As with `Promise.all`, "losing" the race doesn't cancel the slow fetch — it keeps running, ignored. And note: give `race` an empty array and it stays pending forever.) A close cousin worth knowing by name: **`Promise.any`** settles on the first *fulfilled* promise, ignoring rejections until one succeeds (useful for "try three mirrors, take whichever responds"). `race` takes the first to *settle* either way; `any` takes the first to *succeed*.

Here's the quick way to keep the four straight:

| Combinator | Fulfills when… | Rejects when… | Use it for… |
|---|---|---|---|
| `Promise.all` | **all** fulfill (array of results) | **any** rejects (fail-fast) | "I need every piece to continue" |
| `Promise.allSettled` | **all settle** (array of descriptors) | *never* | "give me every outcome, failures included" |
| `Promise.race` | first settles as fulfilled | first settles as rejected | timeouts; first-of-several |
| `Promise.any` | first **fulfills** | *all* reject | "try several, take the first success" |

---

## The bug you will absolutely write: `await` in a `for` loop

> **You have a list of user ids and an async `getUser`. You loop over them, awaiting each, pushing results into an array. It works. It's also the slowest possible way to do it, and it's the single most common async performance bug there is. Why?**

Here it is, and it looks completely innocent:

```js
async function loadUsersSerial(ids) {
  const t = Date.now();
  const users = [];
  for (const id of ids) {
    const myUser = await getUser(id); // ← waits for THIS one before starting the next
    users.push(myUser);
  }
  console.log("serial:", Date.now() - t, "ms");
  return users;
}
// with 5 ids and getUser ≈ 500ms each → ≈ 2500 ms
```

Trace it against section 4's rule. `await` pauses the *whole function* at that line until `getUser(id)` settles — so the loop cannot go around again, cannot start the *next* `getUser`, until the current one is fully done. You've serialized five independent requests into a single-file line: total time is the **sum**, 5 × 500ms ≈ 2.5 seconds. The requests don't depend on each other at all — user #2 doesn't need user #1 — but you told them to wait in line anyway, just by putting `await` inside the loop. Scale that to 50 users and you're staring at a spinner for 25 seconds while the server sits nearly idle.

The fix is the two-beat recipe from the top of this section, expressed with `map` and `Promise.all`: **`map` starts every request at once (it doesn't `await` — it just calls `getUser` and collects the promises), then one `Promise.all` awaits the whole batch together.**

```js
async function loadUsersParallel(ids) {
  const t = Date.now();
  const users = await Promise.all(ids.map((id) => getUser(id)));
  //                              └── starts ALL requests now ──┘
  console.log("parallel:", Date.now() - t, "ms");
  return users;
}
// with 5 ids and getUser ≈ 500ms each → ≈ 500 ms — one round-trip's worth!
```

Run both and watch the numbers: ~2500ms versus ~500ms for identical work and identical results. The key is that `ids.map((id) => getUser(id))` has **no `await` inside** — the callback just *calls* `getUser`, kicking off the request and handing back its promise, so `map` produces an array of five already-running promises. Then `Promise.all` awaits them concurrently. That transformation — **`for`+`await` → `Promise.all(list.map(…))`** — is one you will make hundreds of times; wire it into your fingers.

Two honest caveats so you wield it well:

- **Sometimes serial is *correct*.** If each iteration genuinely depends on the previous one — you're walking a linked list, or step N needs step N-1's result, or the operations must happen strictly in order — then `await` in the loop is exactly right. Parallelize only *independent* iterations. The bug is running independent work serially; it is not "using `await` in a loop," which is sometimes precisely what you mean.
- **Unbounded parallelism can be its own problem.** `Promise.all(tenThousandIds.map(getUser))` fires *ten thousand* requests simultaneously, which can overwhelm the server (or trip its rate limits) as surely as serial is too slow. The real-world answer is a *concurrency limit* — run, say, 10 at a time — which you'll reach for with a small helper or a library once you're building for real. For now: know that "all at once" and "one at a time" are two ends of a dial, and the sweet spot for large batches is usually in the middle.

---

## The mental model to keep

> **Calling an async function *starts* it; `await` is only the pause — so to run independent work concurrently, start it all, then await it together.** `Promise.all` waits for a whole array and gives you all results in order — or **fails fast**, rejecting on the first failure and discarding the rest (which keep running, uncancelled). `Promise.allSettled` never rejects and hands back every outcome, fulfilled and rejected alike — use it when partial results are useful. `Promise.race` settles on the first promise to finish, the backbone of timeouts (`Promise.any`, its cousin, waits for the first *success*). And the bug you'll write and then learn to spot on sight: **`await` inside a `for` loop serializes independent work** — swap it for `await Promise.all(items.map(fn))` when the iterations don't depend on each other, mind that serial is right when they *do*, and that firing thousands at once wants a concurrency limit.

That completes the arc. You climbed from a single thread that can only do one thing at a time (section 1), through callbacks and their pyramid (2), to promises that made "later" a value (3), to `async`/`await` that made async code read like a story (4), through errors that make failure first-class (5), and now to running whole batches at full speed (6). This is the machinery under every `fetch`, every database call, every API route you'll write for the rest of Layer 4 and all of Layer 5 — and none of it is a black box anymore.

---

## Exercises — show me

Run each in Node. Build on `fetchThing(label, ms)` and a fake `getUser(id)` that resolves after ~500ms.

1. **(Q1, Q2)** Use `Promise.all` to fetch three `fetchThing`s of 1000ms each and time the batch with `Date.now()`. Show me it's ≈1000ms, not 3000ms, and explain in one sentence why — using the word *started*.
2. **(Q2)** Put a `Promise.reject(new Error("boom"))` in the middle of a `Promise.all` array with two slow successes. Wrap it in `try/catch` and show me: what you get in `catch`, and what happens to the two successes' results. One sentence on "fail-fast."
3. **(Q3)** Take the same three promises (two succeed, one rejects) and run them through `Promise.allSettled` instead. Print each result's `status`. Explain, in one sentence, a real situation where you'd choose `allSettled` over `all`.
4. **(Q4)** Write `timeout(ms)` that rejects, and `Promise.race` a 3000ms `fetchThing` against a 1000ms timeout. Show me it rejects at ~1 second. Then flip it (timeout longer than the work) and show the work winning.
5. **(Q5)** Write `loadUsersSerial(ids)` with `await` in a `for` loop over five ids, and time it. Then write `loadUsersParallel(ids)` with `Promise.all(ids.map(...))` and time it. Show me both numbers side by side, and point at the exact line that made the difference.
6. **(Q5)** In two or three sentences, no code: give me one scenario where `await` inside a `for` loop is the *correct* choice and switching to `Promise.all` would be a *bug*. What distinguishes it from the loadUsers case?
