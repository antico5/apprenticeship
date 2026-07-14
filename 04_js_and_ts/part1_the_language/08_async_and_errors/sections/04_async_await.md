# `async`/`await` — asynchronous code that reads like synchronous

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 8: Asynchronous JavaScript & error handling · reading time ~25–40 min · run every example.*

Promises flattened the pyramid — a real victory. But look back at that chain and you'll notice something still slightly off: your logic lives *inside* `.then` callbacks, and you're threading each step's result through an arrow function into the next. It reads better than the pyramid, but it still doesn't read like the code you write everywhere else — where you just call a function, get a value, and use it on the next line.

`async`/`await` closes that last gap. It lets you write asynchronous code that reads **top-to-bottom, like ordinary synchronous code** — `const myUser = await getUser(1)` — while staying completely non-blocking underneath. This is the real relief the whole chapter has been climbing toward, and it's where you'll actually live as a working developer. The crucial thing to hold onto: **`async`/`await` is not a new mechanism. It's a nicer syntax over the exact promises you just learned.** Everything from the last section is still true; this is a better way to spell it.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What do the `async` and `await` keywords each do?
2. Why does an `async` function **always** return a promise, no matter what you write inside it?
3. How does `await` turn a `.then` chain into straight-line code — and what does "pause without blocking" mean?
4. What's the difference between **sequential** awaits and **parallel** work — and how does the "accidental serial" bug happen?

---

## `await`: unwrap a promise, on one line

> **A promise is a box that will hold a value. What if you could just say "wait for the box, give me the value" — as a plain expression, mid-function?**

That's `await`. Put it in front of a promise, and the expression *becomes* the promise's fulfilled value — as if the box unwrapped itself onto that line:

```js
const myUser = await getUser(1); // waits for the promise, hands you the value
console.log(myUser.name);        // "Ada" — and myUser is the user object, not a promise
```

Compare that to `getUser(1).then((myUser) => { … })`. Same promise, same result — but instead of diving into a callback, the value lands in a normal `const` and the next line just uses it. Now rewrite the whole chain from last section:

```js
// Promise chain (section 3):
getUser(1)
  .then((myUser)   => getManager(myUser.managerId))
  .then((manager)  => getCalendar(manager.id))
  .then((calendar) => console.log("next meeting:", calendar.next));

// Same logic with async/await:
const myUser   = await getUser(1);
const manager  = await getManager(myUser.managerId);
const calendar = await getCalendar(manager.id);
console.log("next meeting:", calendar.next);
```

Read the second version. It's the code you *wished* you could write back in section 2 — call, get result, use it; call, get result, use it — straight down the page, each step plainly depending on the one above. No nesting, no `.then`, no arrow functions threading values along. Except, unlike the naive synchronous dream, every `await` is **non-blocking**. That distinction is the whole game, so let's be precise about it.

---

## "Pause without blocking" — what `await` really does

> **If `await` makes the code "wait" — didn't section 1 forbid waiting? How is this not the frozen `while` loop all over again?**

Because `await` pauses **your function**, not **the thread**. This is the sharpest idea in the section, so slow down here.

When execution hits an `await`, your function *suspends itself* right at that line and **returns control to the event loop**. The one thread is now free — it goes off and runs other queued work: other requests, timers, clicks, screen repaints. Your function is parked, not running, holding no thread. Later, when the awaited promise settles, your function's continuation is scheduled back onto the queue, the thread picks it up where it left off, and the value flows into your `const`. The function *resumes* from exactly that line.

So the busy-wait from section 1 and an `await` look similar in the code ("wait here") but are opposites in the machine:

```
Blocking (section 1's while loop):     await (this section):
─────────────────────────────────     ────────────────────────────────
thread is PINNED, spinning         vs  function suspends, thread is FREE
nothing else can run                   event loop runs everything else
the queue starves                      the queue keeps draining
UI freezes / requests stall            UI stays live / requests flow
```

Same words, opposite reality. `await` is cooperative: your function steps aside and lets the thread serve everyone else while it waits. That's why it's safe to "wait" thousands of times across a busy server — nobody's actually holding the thread. Under the hood, `await p` is doing precisely what `p.then(continueMyFunction)` did — scheduling the rest of your function as a promise reaction — the compiler just writes that for you and hides it behind a keyword.

---

## The `async` keyword, and why it's mandatory

You can't sprinkle `await` just anywhere — it only works **inside a function marked `async`** (or at the top level of an ES module, which you'll meet in the modules chapter). That's what the `async` keyword unlocks:

```js
async function showNextMeeting(userId) {
  const myUser   = await getUser(userId);
  const manager  = await getManager(myUser.managerId);
  const calendar = await getCalendar(manager.id);
  return calendar.next;                 // ← we'll see what this "returns" in a moment
}
```

Because plain `.js` files run as scripts (not modules) by default, wrap your experiments in an `async` function and call it, or use an async IIFE, so `await` is legal:

```js
async function main() {
  const when = await showNextMeeting(1);
  console.log("meeting:", when);
}
main();
```

Two responsibilities come with `async`, and the second is the one that surprises people.

---

## An `async` function *always* returns a promise

> **`showNextMeeting` has `return calendar.next` — a plain string. So calling it gives you a string, right?**

No — and this is the rule to burn in: **an `async` function always returns a promise. Always.** It doesn't matter what you write inside. The keyword `async` wraps the function's result in a promise for you:

- `return someValue` → the returned promise **fulfills** with `someValue`.
- `throw someError` → the returned promise **rejects** with `someError` (this is the hinge of the next section — async errors become promise rejections).
- return nothing → the promise fulfills with `undefined`.

```js
async function greet() {
  return "hi";                 // a plain string…
}

const result = greet();
console.log(result);           // Promise { 'hi' } — NOT "hi"!
result.then((msg) => console.log(msg)); // "hi"
```

This trips up everyone once: you call an `async` function expecting the value and get a *promise* of the value. That's not a wart — it's what makes the whole thing compose. Because `showNextMeeting` returns a promise, some *other* async function can `await` it: `const when = await showNextMeeting(1)`. Async functions call and await each other all the way up. And it explains the symmetry you've been feeling: **`await` consumes promises; `async` produces them.** They're two ends of the same pipe. You `await` down into the functions you call, and your own `async` function hands a promise up to whoever calls you.

(One consequence for the top of your program: the outermost `main()` isn't awaited by anyone, so an error inside it becomes an *unhandled* rejection. Attach a `.catch` there — `main().catch(console.error)` — a habit the next section makes non-negotiable.)

---

## Sequential vs parallel: the gotcha that costs you seconds

> **Straight-line `await`s read beautifully. But is "one line after another" always what you want — or can it quietly make your code slow?**

Here's the trap, and nearly every developer writes it before they learn to see it. Awaits run **one after another**: execution truly pauses at each line until that promise settles before even *starting* the next. When each step needs the previous step's result — user → manager → calendar — that's exactly right; it's genuinely sequential work. But watch what happens when the steps *don't* depend on each other:

```js
async function loadDashboard() {
  const t = Date.now();
  const posts    = await getPosts();     // takes ~1s… then, only after it's done,
  const comments = await getComments();  // takes ~1s… starts this one,
  const likes    = await getLikes();     // takes ~1s… then this one
  console.log("took", Date.now() - t, "ms"); // ≈ 3000 ms
}
```

Three independent calls, one second each, and you waited **three seconds** — because you told each one to wait for the one before it, even though none of them needed to. This is the **accidental-serial** bug. You didn't ask for sequential; you got it for free by reaching for `await` reflexively on each line. On a real page this is the difference between a dashboard that loads in one second and one that loads in three.

The fix flows straight from the last two sections: *calling* an async function **starts** the work and hands you a promise immediately; **`await` is only the pause.** So kick off all three first (no `await` yet — just collect the promises, all now in flight at once), *then* await them:

```js
async function loadDashboard() {
  const t = Date.now();
  const postsP    = getPosts();      // starts now
  const commentsP = getComments();   // starts now (doesn't wait for posts)
  const likesP    = getLikes();      // starts now
  const posts    = await postsP;     // now wait for the (already-running) work
  const comments = await commentsP;
  const likes    = await likesP;
  console.log("took", Date.now() - t, "ms"); // ≈ 1000 ms — all three overlapped!
}
```

Same three calls, same results, **one second** total, because they ran concurrently instead of in a line. (You'll almost always write this with `Promise.all`, which is section 6 — `const [posts, comments, likes] = await Promise.all([getPosts(), getComments(), getLikes()])` — but do it the manual way *once*, here, so you understand what `Promise.all` is doing for you.)

So the judgment call, every time you write two awaits in a row: **does the second genuinely need the first's result?** If yes — sequential `await` is correct, leave it. If no — you're leaving time on the table; start them together. Section 6 goes deep on running independent work in parallel and the classic version of this bug hiding inside a `for` loop. For now, just install the reflex: *back-to-back `await`s on independent work is a serialization you probably didn't intend.*

---

## The mental model to keep

> **`async`/`await` is a readable skin over promises — no new machinery.** `await p` pauses *the current function* until promise `p` settles and then evaluates to its value (or throws its reason), while the one thread stays free to run everything else — pause without blocking, the opposite of a busy-wait. `await` is legal only inside an `async` function (or a module's top level). An `async` function **always returns a promise**: `return` fulfills it, `throw` rejects it — which is why async functions cleanly `await` each other (`await` consumes promises; `async` produces them). Async code now reads top-to-bottom like synchronous code — the relief the whole chapter was climbing to — but remember the seam: two independent `await`s back-to-back run **serially**; start independent work together and await it together, or you've serialized it by accident.

You can now write async code that reads like a story. The last two sections handle the two things this one has been leaning on: what happens when an awaited promise *rejects* (errors — next), and how to run a whole batch of independent work at once (parallel — section 6).

---

## Exercises — show me

Run each in Node. Wrap your `await`s in an `async main()` and call `main().catch(console.error)`.

1. **(Q1, Q3)** Take your promise `.then` chain from section 3 and rewrite it with `async`/`await` into straight-line code. Put the two side by side and tell me which you'd rather read, and why.
2. **(Q2)** Write `async function greet() { return "hi"; }`. `console.log` the result of calling it *without* `await`. Show me it's a `Promise`, not `"hi"`, then get the string out two ways: with `.then`, and with `await` inside an `async` function.
3. **(Q3)** Build a `delay(ms)` (from section 3). Write an `async` function that logs `"start"`, `await delay(1000)`, logs `"end"`. *While it's waiting*, also fire a `setTimeout(() => console.log("meanwhile"), 300)` from `main`. Show me `"meanwhile"` printing *during* the await — proof the thread wasn't blocked.
4. **(Q4)** Write three fake async calls that each take ~1 second (`delay` + a return value). Load them the accidental-serial way and time it (`Date.now()`). Then start them together and await them, and time it again. Show me both numbers and explain the difference in one sentence.
5. **(Q4)** In two or three sentences, no code: given `const a = await stepA(); const b = await stepB();`, describe the one question you should ask before deciding whether this two-line sequence is correct or accidentally slow.
