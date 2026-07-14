# Promises — a value that arrives later

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 8: Asynchronous JavaScript & error handling · reading time ~25–40 min · run every example.*

The last section ended on a diagnosis: every pain of callbacks traces to one missing thing — **there is no value that represents "the answer, later."** You can't return it, hold it, or hand it around, because it doesn't exist as an object. It's just a hole in your code where a nested callback goes.

A **Promise** is that missing value. It's a real object you get *back immediately* — right now, synchronously — that stands in for a result which hasn't arrived yet. Think of it as a claim ticket at a coat check: the coat isn't in your hands, but the ticket is, and the ticket is a thing you can pocket, pass to a friend, and eventually redeem. Once "the answer, later" is a value you can hold, the pyramid flattens, error handling collapses to one place, and control comes back to you. This is the first real relief in the chapter's climb. Let's earn it.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is a Promise — and how is "a value that arrives later" different from a callback?
2. What are a promise's **three states**, and what does "settles once, permanently" mean?
3. What do `.then`, `.catch`, and `.finally` do?
4. How does **chaining** flatten the pyramid of doom, and why does returning a promise inside `.then` matter?
5. How do you *create* a promise with `new Promise` (`resolve`/`reject`), and what is `Promise.resolve` for?

---

## The claim ticket: a value for "not yet"

> **A callback-style function gives you nothing back and calls you later. What if it instead handed you an object *right now* that represents the pending result?**

That object is a Promise. Watch the difference. In Part 2 you'll use the real `fetch`, which is promise-based; here's the shape, using a promise-returning version of our fake data layer (we'll build it ourselves further down):

```js
const userPromise = getUser(1); // returns IMMEDIATELY — a Promise object
console.log(userPromise);       // Promise { <pending> }
```

`getUser(1)` did not block and did not take a callback. It returned a **Promise** synchronously, and right now that promise is *pending* — the user isn't here yet. But you're holding a real value. You can store it in a variable, put it in an array, return it from a function, pass it to another function. That alone is the thing callbacks couldn't give you.

To *read* the eventual result, you attach a reaction with `.then`:

```js
getUser(1).then((myUser) => {
  console.log("got user:", myUser.name); // runs later, when it resolves
});
```

That reads almost like the callback version — and under the hood a promise *uses* callbacks. The difference is **who's in control**. With a raw callback you *shove* your function into someone else's code and hope they call it right (last section's inversion of control). With a promise, *you* hold the object and *you* attach reactions to it, on your terms, as many as you like, whenever you like — even after it's already resolved. Control flipped back to you. That single change is what makes everything below possible.

---

## The three states

A promise is always in exactly one of three states:

```
                    ┌─────────────┐
                    │   PENDING   │   ← the starting state: no result yet
                    └──────┬──────┘
              resolve(v)   │   reject(e)
             ┌─────────────┴─────────────┐
             ▼                           ▼
      ┌─────────────┐             ┌─────────────┐
      │  FULFILLED  │             │  REJECTED   │
      │  value: v   │             │  reason: e  │
      └─────────────┘             └─────────────┘
       (the coat)                  (an apology)
```

- **Pending** — the operation is in flight; no result yet. Every promise starts here.
- **Fulfilled** — it succeeded, and the promise now holds a **value** (the user, the file, the response).
- **Rejected** — it failed, and the promise now holds a **reason** (an error).

"Fulfilled" and "rejected" together are called **settled**. And here's the property that makes promises safe where callbacks were not: **a promise settles exactly once, and then never changes.** Pending → fulfilled, *or* pending → rejected — one transition, permanent. It can't fulfill and later reject; it can't fulfill twice. This directly kills the "what if it calls my callback twice?" fear from the last section. The promise is a one-shot, write-once box. Attach a reaction after it's already settled and you still get called (once) with the stored result — the promise remembers.

---

## `.then`, `.catch`, `.finally`

Three methods let you react to a settled promise:

- **`.then(onFulfilled)`** runs your function with the **value** if the promise fulfills.
- **`.catch(onRejected)`** runs your function with the **reason** if it rejects.
- **`.finally(onDone)`** runs your function when it settles **either way** — no argument — for cleanup (stop a spinner, close a handle) that must happen win or lose.

```js
getUser(1)
  .then((myUser) => console.log("success:", myUser.name))
  .catch((err) => console.error("failed:", err.message))
  .finally(() => console.log("done trying, either way"));
```

Two things worth saying now. First, `.then` can *also* take a second argument for rejections (`.then(onOk, onErr)`), but a separate `.catch` at the end is clearer and — as you'll see — catches errors from the whole chain, not just one step. Prefer `.catch`. Second, `.finally` doesn't receive or change the result; it runs its cleanup and passes the original value or reason straight through to whatever comes next. It's for side-effects, not transformation.

---

## Chaining: flattening the pyramid

Here is the payoff — the move that dissolves callback hell. **`.then` returns a *new* promise.** So you don't nest; you *chain*, one `.then` after another, each on the same flat level. And two rules make the chain carry data cleanly from step to step:

1. **Return a plain value** from a `.then`, and the next `.then` receives it as its argument.
2. **Return a *promise*** from a `.then`, and the chain *waits for it to settle* and unwraps it — the next `.then` receives that promise's fulfilled value, not the promise itself.

Rule 2 is the magic. It means a step that's itself asynchronous slots into the chain without any extra nesting. Put the pyramid from last section side by side with its promise rewrite:

```js
// BEFORE — the pyramid of doom (callbacks):
getUser(1, (myUser) => {
  getManager(myUser.managerId, (manager) => {
    getCalendar(manager.id, (calendar) => {
      console.log("next meeting:", calendar.next);   // buried 3 levels deep
    });
  });
});

// AFTER — a flat promise chain:
getUser(1)
  .then((myUser)   => getManager(myUser.managerId))  // return a promise…
  .then((manager)  => getCalendar(manager.id))       // …chain waits & unwraps it
  .then((calendar) => console.log("next meeting:", calendar.next))
  .catch((err)     => console.error("something failed:", err.message));
```

Read the two. The pyramid grows to the right and its logic runs top-to-*inside*; the chain stays flat and reads top-to-*bottom*, in the exact order the steps happen: user, then manager, then calendar. Adding a fourth step is one more `.then` line, not another level of indentation. The shape of the code finally matches the shape of the work.

And look at the error handling — the second half of last section's pain, gone. **One `.catch` at the end catches a rejection from *any* step in the chain.** A rejection skips past every `.then` between where it happened and the next `.catch`, like an exception unwinding. No more `if (err) return` copied onto every level; no more silent misses. One handler, one place. (You can add more than one `.catch` mid-chain if you want to recover and continue — but the common, correct default is a single `.catch` at the bottom.)

That is the first relief: the pyramid is flat, and error handling is centralized. Sit with how much lighter the "after" version is than everything in the last section.

---

## Creating a promise: `new Promise`

> **You've been *consuming* promises. Where do they come from — and how do you make one when all you have is an old callback-style function?**

Most of the time you *receive* promises: `fetch`, database drivers, and modern libraries hand them to you already made. But you need to know how to *build* one — chiefly to wrap a legacy callback API (or a timer) so it plays in a chain. The constructor takes one function, called the **executor**, which the engine runs immediately and hands two callables: `resolve` and `reject`. Call `resolve(value)` to fulfill the promise; call `reject(error)` to reject it.

```js
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);      // fulfill after ms — resolve is our "done"
  });
}

delay(1000).then(() => console.log("one second later"));
```

That's a promise-returning timer — genuinely useful (a promise-based "sleep"). Now the pattern that matters most: **promisifying** a callback-style function so it returns a promise instead. This is exactly how the `getUser` you've been consuming gets built from last section's callback version:

```js
// The old callback-style function from section 2:
function getUserCB(id, callback) {
  setTimeout(() => callback(null, { id, name: "Ada", managerId: 42 }), 500);
}

// Wrap it once, get a promise-returning function forever after:
function getUser(id) {
  return new Promise((resolve, reject) => {
    getUserCB(id, (err, myUser) => {
      if (err) reject(err);       // failure → reject with the error
      else     resolve(myUser);   // success → fulfill with the value
    });
  });
}

getUser(1).then((myUser) => console.log(myUser.name)); // "Ada"
```

Read what happened: the ugly `if (err)` lives in *one* place — inside the wrapper — instead of on every level of a pyramid. You write it once, and from then on you get a clean promise you can `.then`, chain, and `.catch`. Two rules govern the executor: call `resolve`/`reject` **exactly where the work finishes** (inside the inner callback, not outside it), and remember that resolving or rejecting a *second* time is silently ignored — the promise already settled, and settles-once is enforced for you.

---

## `Promise.resolve` and `Promise.reject`: instant promises

Sometimes you want a promise that's *already settled* — no async work, just a value wrapped in a promise's clothing. `Promise.resolve(value)` gives you an already-fulfilled promise; `Promise.reject(error)` an already-rejected one:

```js
Promise.resolve(42).then((n) => console.log(n)); // 42, on the next tick

const cache = new Map();
function getConfig(key) {
  if (cache.has(key)) {
    return Promise.resolve(cache.get(key)); // already have it → instant promise
  }
  return fetchConfigFromServer(key);        // otherwise → a real async promise
}
```

Why bother? Because it lets a function *always* return a promise, whether the answer was cached (instant) or fetched (slow). The caller writes one code path — `getConfig(k).then(…)` — and never has to ask "is this sync or async this time?" That consistency is precisely the inconsistency that made a callback API dangerous last section (sometimes-sync, sometimes-async). Promises make "always async, always a promise" the easy default. You'll also reach for `Promise.resolve` constantly in tests and to kick off a chain from a plain value.

*(A promise ordering note, closing the loop from section 1: promise reactions run on the **microtask** queue, which the event loop drains completely after the current synchronous run and **before** the next `setTimeout` callback. So `Promise.resolve().then(...)` runs before a `setTimeout(…, 0)` set at the same moment — but still after all your synchronous code. Promises are "later," just a slightly *sooner* later than timers. You'll test this in the exercises.)*

---

## The mental model to keep

> **A Promise is a first-class value — an object you get back *now* — that stands in for a result arriving *later*.** It lives in one of three states: pending, then permanently either fulfilled (holding a value) or rejected (holding a reason) — it settles once and never changes, which is why a promise can't misfire the way a raw callback could. You attach reactions with `.then` (value), `.catch` (error), and `.finally` (cleanup either way). Because `.then` returns a *new* promise, and because returning a promise inside a `.then` makes the chain wait and unwrap it, dependent steps become a **flat chain** read top-to-bottom, with a **single `.catch`** covering the whole thing — the pyramid of doom, flattened. Build promises with `new Promise((resolve, reject) => …)` to wrap callback APIs, and `Promise.resolve(v)` for an already-settled one. Control is back in your hands: you hold the value, and attach to it.

The chain is a huge step up from the pyramid. But you may have noticed you're still writing your logic *inside* `.then` callbacks, threading data through arrow functions. The next section removes even that — letting async code read like plain, straight-line code — and it's built entirely on the promises you just learned.

---

## Exercises — show me

Run each in Node. Build on last section's fake data layer.

1. **(Q1)** Call a promise-returning `getUser(1)` and immediately `console.log` the returned value *before* attaching `.then`. Show me it prints `Promise { <pending> }`, and explain in one sentence what you're holding at that moment.
2. **(Q5)** Write `delay(ms)` with `new Promise` and use it to print two messages one second apart, chained. Then write `getUser(id)` by promisifying a callback-style `getUserCB`. Show me the `if (err) reject / else resolve` living in exactly one place.
3. **(Q4)** Take your three-level callback pyramid from section 2's exercises and rewrite it as a flat `.then` chain ending in one `.catch`. Put the two versions side by side and tell me, in one sentence, what returning a *promise* from a `.then` did for you.
4. **(Q4, Q3)** Make the *middle* step of your chain reject (e.g., `getManager` calls `reject(new Error("no manager"))`). Show me that the final `.catch` catches it and the later `.then`s are skipped. One sentence: how many error handlers did it take to cover three steps?
5. **(Q2)** Attach a `.then` to a promise, then attach *another* `.then` to the *same* promise variable one second later (use `delay`), after it has already settled. Show me both still fire. What does that tell you about "settles once, and remembers"?
6. **(Q3)** Predict, then run:
   ```js
   console.log("A");
   setTimeout(() => console.log("B: timeout"), 0);
   Promise.resolve().then(() => console.log("C: promise"));
   console.log("D");
   ```
   Explain the order using the words *synchronous*, *microtask*, and *timer*.
