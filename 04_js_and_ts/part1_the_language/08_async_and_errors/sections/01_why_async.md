# Why async? Single-threaded JavaScript and the event loop

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 8: Asynchronous JavaScript & error handling · reading time ~25–40 min · run every example.*

Here is a fact that sounds like it can't possibly be true: **JavaScript does exactly one thing at a time.** One. It has no threads you can spawn, no "run these two functions at once." And yet your browser can download a 4 MB image, play a video, and still scroll smoothly the instant you flick the trackpad. A Node server can hold ten thousand open connections while waiting on a slow database. How does a language that does one thing at a time do all of that at once?

The answer is the single most important idea in this chapter, and once it clicks, every strange thing about async JavaScript — why your `console.log` prints in the "wrong" order, why a heavy loop freezes the whole page, why `await` exists at all — stops being strange. This section builds that one idea. Nothing here is optional; the next five sections all stand on it.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does "JavaScript is single-threaded" actually mean, and how is that different from the Java threads you already know?
2. What's the difference between **blocking** and **non-blocking** work — and why is a blocking call a catastrophe in a UI or a server?
3. What are the **call stack**, the **task queue**, and the **event loop**, and how do they cooperate to fake doing many things at once?
4. Why must UIs and servers be asynchronous — what, concretely, happens the moment you block the one thread?
5. What does `setTimeout(fn, 0)` reveal about the order your code runs in?

---

## One thread, one call stack

> **You came from Java, where you can start a `new Thread()` and genuinely run two things in parallel. JavaScript won't let you. What does it give you instead?**

JavaScript runs your code on a **single thread** — a single sequence of steps, executed one after another, with a single **call stack**. You met the call stack implicitly in the functions chapter: when function `a` calls `b`, and `b` calls `c`, the engine stacks up those calls — `c` on top of `b` on top of `a` — runs `c` to completion, pops it off, finishes `b`, pops it, finishes `a`. Last in, first out. That stack is *the* place code runs, and there is only one of it.

The consequence is blunt: **while one thing is running, nothing else can run.** No other function, no timer, no click handler, no screen repaint. They all wait for the stack to empty. In Java you'd reach for a second thread to keep the program responsive while something slow happens. JavaScript deliberately doesn't hand you that hammer — and instead of being a limitation, this turns out to remove an entire category of bugs (two threads stomping on the same variable, locks, race conditions) that you will *not* spend your first year fighting. The trade is that you must never, ever hog the one thread. This whole chapter is about how to wait for slow things *without* hogging it.

Prove the "one thing at a time" claim to yourself:

```js
function slow() {
  // Busy-wait: burn the CPU for ~2 seconds doing nothing useful.
  const stop = Date.now() + 2000;
  while (Date.now() < stop) { /* spin */ }
  return "done";
}

console.log("before");
console.log(slow());
console.log("after");
```

Run it. `"before"` prints, then the program *hangs for two full seconds* — completely frozen — then `"done"` and `"after"` appear together. During those two seconds the thread was pinned inside `slow()`; nothing else could happen. In a script that's merely slow. In a browser or a server it's a disaster, and here's exactly why.

---

## Blocking vs non-blocking, and why blocking is a catastrophe

> **That two-second freeze — why is it fine in a throwaway script but fatal in a real app?**

**Blocking** work holds the thread until it finishes: the `while` loop above, a giant `JSON.parse`, reading a huge file synchronously. **Non-blocking** work is started and then *stepped away from* — the thread is handed back immediately and notified later when the result is ready.

Now picture that two-second `slow()` running inside real software:

- **In a browser:** the page is drawn by the same single thread that runs your JavaScript. Block the thread and the browser cannot repaint, cannot scroll, cannot process a click, cannot even show text you select. The tab is *frozen* — the dreaded "page unresponsive." Your user thinks the app crashed. Every animation stutters to a stop. This is why a slow function isn't a performance nitpick; it's the difference between an app that feels alive and one that feels broken.

- **In a server (Node):** one thread handles *all* incoming requests. Block it for two seconds serving user A, and users B through Z get nothing — not a slow response, *no* response — until A is done. One slow database call written the blocking way, and your whole server serves requests one-at-a-time like a single cashier at a stadium. Written the non-blocking way, that same thread starts A's database call, immediately picks up B's request while the database works, and comes back to A when the data lands.

So the rule that governs all professional JavaScript: **never block the thread.** Anything slow — network, disk, timers, a database — must be non-blocking. The language and its runtime are built from the ground up to make that the natural way to work. But if there's only one thread, and slow work isn't allowed to hold it, *where does the slow work actually happen?*

---

## The event loop: the model that makes it all make sense

Here's the trick. **JavaScript the language is single-threaded, but JavaScript never runs alone.** It always runs inside a *host* — the browser, or Node — and the host has capabilities that live *outside* the JS thread: timers, network sockets, file I/O, and so on. The host can do those slow things in the background (using threads written in C++ that you don't see and can't touch). Your one JS thread doesn't wait on them. It hands the work off and moves on.

When the background work finishes, the host can't just barge into your running code — remember, only one thing runs at a time. Instead it drops a **callback** (a function you supplied) into a **task queue**, a waiting line. And a tiny, tireless coordinator called the **event loop** does exactly one job, forever: *whenever the call stack is empty, take the next callback from the queue and run it.*

Draw it in your head — and on paper — like this:

```
        ┌─────────────────────────────┐
        │          Call Stack         │   ← the ONE place code runs.
        │   (top frame is running)    │      Only one thing at a time.
        └──────────────▲──────────────┘
                       │  the event loop moves a waiting
                       │  callback up here — but ONLY when
                       │  the stack is completely empty
        ┌──────────────┴──────────────┐
        │          Task Queue         │   ← callbacks waiting their turn
        │   [ onTimer ] [ onClick ]   │      (first in, first out)
        └──────────────▲──────────────┘
                       │  the host drops a finished job's
                       │  callback into the queue
   ┌───────────────────┴─────────────────────┐
   │  Host (browser / Node): timers, network,│  ← runs OUTSIDE the JS thread,
   │  file I/O, database … done in background │     in the background
   └─────────────────────────────────────────┘
```

The loop itself is almost embarrassingly simple, roughly:

```
while (true) {
  runEverythingOnTheCallStackToCompletion();
  const nextCallback = taskQueue.takeOldest();   // wait if empty
  if (nextCallback) callStack.push(nextCallback); // then loop repeats
}
```

Two rules fall out of this picture, and they explain almost everything:

1. **One tick at a time, run to completion.** When the loop pulls a callback onto the stack, that callback runs *all the way to the end* before the loop even looks at the queue again. JavaScript never pauses a function halfway to run another. This is why you never get two callbacks half-interleaved — a huge simplification, and the flip side of "no threads."

2. **A blocking function starves the queue.** Now the freeze makes total sense. While `slow()` spins for two seconds, the call stack is *not* empty — so the event loop can't pull anything. Every timer, every click, every network callback piles up in the queue, untouched, until `slow()` returns and the stack finally clears. Blocking doesn't just slow the current task; it holds the entire queue hostage.

That's the whole model. Everything else in this chapter is a nicer way to put callbacks into that queue.

---

## `setTimeout`: watching the loop with your own eyes

> **If you had to prove, in five lines, that your code doesn't simply run top to bottom — that some of it is queued for "later" — how would you do it?**

`setTimeout(callback, ms)` is the simplest window into the machine. It says: *"Host, please run this callback after at least `ms` milliseconds — meanwhile, I'm not waiting."* The host starts a timer in the background; your thread carries straight on. When the timer fires, the callback goes into the queue, and the event loop runs it *once the stack is clear*. Watch:

```js
console.log("1: first");

setTimeout(() => {
  console.log("2: the timeout callback");
}, 0);

console.log("3: last");
```

Even with a delay of **`0`**, the output is:

```
1: first
3: last
2: the timeout callback
```

Read that carefully, because it's the crux of the entire chapter. `setTimeout` did *not* pause for zero milliseconds and then run the callback inline. It handed the callback to the host and returned instantly. The synchronous code — lines 1 and 3 — is what's on the call stack *right now*, so it all runs first, to completion. Only *then* is the stack empty, and only then does the event loop pull the queued callback and run it. `0` doesn't mean "now"; it means "as soon as possible, which is after everything currently running finishes." A `setTimeout` delay is a *minimum*, not a promise of exact timing — if the thread is busy, your callback waits longer.

Push on it one more step to feel the two rules together:

```js
console.log("A: sync start");

setTimeout(() => console.log("B: timeout fires"), 0);

const stop = Date.now() + 1000;
while (Date.now() < stop) { /* block for 1 second */ }

console.log("C: sync end");
```

The timer is set for `0` ms, so it's ready almost immediately — but `B` still prints *last*, after a one-second pause:

```
A: sync start
   (… one full second of nothing …)
C: sync end
B: timeout fires
```

The callback was sitting in the queue, ready to go, the entire second — but the event loop couldn't touch it because the blocking `while` loop was still on the stack. The queue waits for the stack. Always.

*(One refinement you'll meet in section 3, previewed so it doesn't surprise you later: promise callbacks don't sit in this same task queue. They ride a separate, higher-priority **microtask** queue that the event loop fully drains after each task, before touching the next timer or click. So a promise's `.then` runs before a `setTimeout(…, 0)` queued at the same moment. Same event-loop machine, just a faster lane. File it away — it explains an ordering puzzle you'd otherwise trip on.)*

---

## The mental model to keep

> **JavaScript runs your code on one thread with one call stack — one thing at a time, each function run to completion before anything else starts.** Slow work (timers, network, disk) is handed off to the host, which runs it in the background and drops a callback into a queue when it's done. The **event loop** moves a queued callback onto the stack only when the stack is empty. Therefore: never block the thread — a long synchronous function freezes the UI or stalls every request, because it holds the stack and starves the queue. `setTimeout` doesn't run code "later, inline"; it queues a callback that waits for the stack to clear, which is why `setTimeout(…, 0)` still runs after all your synchronous code.

Hold this picture. When callbacks get painful (next section), when promises flatten them (section 3), when `await` makes them read like normal code (section 4) — it's all just different, nicer ways of saying *"put this in the queue and let me get on with things."*

---

## Exercises — show me

Run each in Node (`node file.js`). **Predict the exact output on paper before you run it**, then reconcile.

1. **(Q1, Q2)** Write the `slow()` busy-wait from this section and call it between two `console.log`s. Show me the freeze. Then, in one or two sentences, tell me why the program couldn't print anything during those seconds — using the words *call stack* and *thread*.
2. **(Q5)** Type out the three-line `setTimeout(…, 0)` example and predict the order before running. Were you right? Explain, in your own words, why `0` didn't mean "immediately."
3. **(Q3, Q5)** Predict the output of this, then run it:
   ```js
   console.log("one");
   setTimeout(() => console.log("two"), 0);
   setTimeout(() => console.log("three"), 0);
   console.log("four");
   ```
   Why do `two` and `three` come out in that order, and why are they both last?
4. **(Q3, Q4)** Combine a blocking loop with a `setTimeout(…, 0)` so that the timeout callback is *ready* long before it actually runs. Show the delay, then explain which of the two event-loop rules this demonstrates.
5. **(Q4)** In two or three sentences and no code: a teammate proposes handling a slow database call in a Node server by looping until the data is ready (the busy-wait style). Explain concretely what happens to every *other* user hitting that server, and why.
