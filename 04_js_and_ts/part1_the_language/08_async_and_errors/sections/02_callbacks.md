# Callbacks — the original async pattern, and its pain

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 8: Asynchronous JavaScript & error handling · reading time ~25–40 min · run every example.*

Last section left you with a mechanism: hand slow work to the host, and it runs a **callback** when the work is done. That word — callback — is the whole original story of async JavaScript. For years, it was the *only* story. Every network request, every file read, every timer took a function and promised to "call you back" later. It's a genuinely good idea, and you already know the shape of it from the functions chapter (a function passed to another function — a higher-order function).

So why does this chapter spend a whole section building callbacks up only to tear them down? Because callbacks have a ceiling, and you need to *hit it yourself* — feel the exact wall real developers hit for a decade — so that Promises (next section) land as the relief they historically were, not as one more API to memorize. This section is the "pain" in pain-before-abstraction. Write the ugly code on purpose.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What *is* a callback, and how does passing one let you run code "later"?
2. How do timer callbacks and event-style callbacks (`.on(...)`) both use this one pattern?
3. What is "callback hell" — the pyramid of doom — and what specifically causes the code to march to the right?
4. What is **inversion of control**, and why does it make callbacks hard to trust?
5. Why don't nested callbacks *compose* — why can't you cleanly `return`, `try/catch`, or collect their results?

---

## A callback is just "call me when you're done"

> **You have a function that finishes later, not now. How do you tell it what to do with the result the moment it arrives?**

You hand it a function. That's the entire idea. A **callback** is a function you pass as an argument to another function, so that other function can *call it back* at the right time. You've already used this synchronously — `[1,2,3].map(n => n * 2)` passes `map` a callback it runs immediately, once per element. The async version is the same move, except the call happens *later*, from the event-loop queue you drew in the last section:

```js
function afterTwoSeconds(callback) {
  setTimeout(callback, 2000); // the host will call `callback` later
}

console.log("asking…");
afterTwoSeconds(() => console.log("…called back!"));
console.log("asked. carrying on.");
```

Output — and by now you can predict it:

```
asking…
asked. carrying on.
   (… two seconds …)
…called back!
```

The `afterTwoSeconds` call returns *immediately*; your program carries on; the callback fires later off the queue. That's non-blocking async in one tiny function. The callback is how "later" gets a place to put its result.

To make the rest of this section feel like real work rather than toy timers, let's build a **fake data layer** — functions that pretend to talk to a database or network by taking a callback and answering after a short delay. This simulates the async you'll do for real with `fetch` in Part 2, but it runs offline and deterministically so you can watch the shape:

```js
// A pretend "database". Each function answers after 500ms, via a callback.
function getUser(id, callback) {
  setTimeout(() => {
    callback({ id, name: "Ada", managerId: 42 });
  }, 500);
}

function getManager(managerId, callback) {
  setTimeout(() => {
    callback({ id: managerId, name: "Grace" });
  }, 500);
}

getUser(1, (myUser) => {
  console.log("got user:", myUser.name);
});
```

Run it: after half a second, `got user: Ada`. You asked for a user, and told the function what to do once it had one. So far, callbacks are lovely.

---

## The same pattern, everywhere: event callbacks

> **A timer fires once. But what about things that happen again and again — every click, every chunk of a download, every new connection? Same idea?**

Yes — and this is why callbacks were *the* pattern: one shape covers everything asynchronous. **Event-style** APIs let you register a callback that fires *each time* something happens. In the browser you'll write `button.addEventListener("click", callback)` (Part 2). In Node, the same idea wears the name `.on(eventName, callback)`. Here's a runnable Node taste using the built-in events module:

```js
const { EventEmitter } = require("node:events");

const download = new EventEmitter();

// Register callbacks for named events:
download.on("progress", (percent) => console.log(`… ${percent}%`));
download.on("done", (file) => console.log(`finished: ${file}`));

// Now simulate the download emitting those events over time:
let percent = 0;
const timer = setInterval(() => {
  percent += 25;
  download.emit("progress", percent);
  if (percent >= 100) {
    clearInterval(timer);
    download.emit("done", "report.pdf");
  }
}, 300);
```

You'll see `… 25%`, `… 50%`, `… 75%`, `… 100%`, then `finished: report.pdf`. Different API, identical mental model: *you supply a function; the runtime calls it back when there's news.* Timers, clicks, downloads, incoming HTTP requests, database rows streaming in — all the same one pattern. That universality is callbacks' great strength. Now the weakness.

---

## The pyramid of doom (callback hell)

> **Real work is rarely one step. You need the user, *then* their manager, *then* the manager's calendar — each step needing the result of the one before. What does that look like with callbacks?**

Each step is asynchronous, and each depends on the previous step's result — so each call has to happen *inside* the previous callback, because that's the only place the previous result exists. Nest them:

```js
getUser(1, (myUser) => {
  console.log("user:", myUser.name);
  getManager(myUser.managerId, (manager) => {
    console.log("manager:", manager.name);
    getCalendar(manager.id, (calendar) => {
      console.log("next meeting:", calendar.next);
      getAttendees(calendar.next, (people) => {
        console.log("attendees:", people.length);
        // …and if a fifth step is needed, it nests again, in here…
      });
    });
  });
});
```

Look at what's happening to the *shape* of the code. It marches to the right. Four dependent steps and you're four indentation levels deep, with a little pileup of closing `});` at the bottom — the tell-tale tail of callback hell. This is the **pyramid of doom**, and it isn't a style nitpick; it actively hurts:

- **It's hard to read.** The logical order (user → manager → calendar → attendees) is buried inside ever-deeper nesting. The most important line is the most indented.
- **It's hard to change.** Insert a step in the middle and you re-indent everything below it. Reorder steps and you're surgically moving closures.
- **The closing `});` soup** is genuinely error-prone — miscount the parentheses and nothing lines up.

But the indentation is the *cosmetic* problem. The real damage is what nesting does to error handling and control, next.

---

## Errors make it twice as bad

> **Everything above assumed success. What happens to the pyramid when any step can fail — the network drops, the id doesn't exist?**

A callback that runs *later*, off the queue, is on a fresh call stack — the code that started it is long gone. So a plain `try/catch` around the *starting* call catches nothing; there's nothing on the stack to catch (you proved a version of this to yourself in section 1, and you'll nail down exactly why in section 5). The historical fix was a *convention*: pass the error as the callback's **first argument** — the "error-first callback" that all of classic Node used:

```js
getUser(1, (err, myUser) => {
  if (err) return console.error("getUser failed:", err);
  getManager(myUser.managerId, (err, manager) => {
    if (err) return console.error("getManager failed:", err);
    getCalendar(manager.id, (err, calendar) => {
      if (err) return console.error("getCalendar failed:", err);
      // the real work, finally, at the bottom of the well
      console.log(manager.name, "meets at", calendar.next);
    });
  });
});
```

Now the pyramid carries a repeated `if (err) return …` on *every single level* — the same three lines, copied, with no way to share one handler across the steps. Miss one check and an error vanishes silently. The success path is buried under error plumbing. This is the daily reality that made experienced developers dread deeply async code. And it gets worse than ugly — it gets *untrustworthy*.

---

## Inversion of control: why you can't trust a callback

> **When you hand your callback to `getUser`, who is actually in charge of running it — and what if they run it wrong?**

Here's the subtle, serious problem, and it has a name: **inversion of control**. Normally *you* are in control — you call functions and decide what runs when. But when you pass a callback, you hand your continuation — the rest of what you wanted to do — to *someone else's* function, and you *trust* it to call your callback:

- exactly **once** (not zero times, not twice),
- with the **right arguments**,
- at the **right time** (later, asynchronously — not surprise-synchronously),
- and only **after** the work is actually done.

You've inverted control: the other function now drives *your* program's flow. If `getUser` has a bug and calls your callback twice, your "then" code runs twice — maybe charging a card twice. If an edge case makes it never call back, your program just… stops, with no error, forever waiting. If a caching path makes it call back *synchronously* sometimes and *asynchronously* other times, you get the notorious "sometimes it works" heisenbug. When the function is your own, fine. When it's a third-party library, you're trusting code you didn't write with the control flow of code you did. That's a lot of trust to sprinkle across every async call in your app.

---

## Why callbacks don't compose

> **Small pieces are supposed to snap together into bigger pieces. Why won't callbacks?**

"Composition" is the thing good abstractions give you: take two working parts, combine them, get a working whole, cleanly. Callbacks resist it on every front:

- **You can't `return` the result.** An async function can't return its value — the value doesn't exist yet when the function returns. So you can't write `const myUser = getUser(1)`. The result can *only* be reached by going deeper into the callback, which is exactly what builds the pyramid. Values flow *inward and downward*, never back out.
- **You can't wrap it in `try/catch`.** The throw would happen in a later tick, on a stack your `try` no longer guards — so the language's own error mechanism is off the table, forcing the error-first convention as a hand-rolled substitute.
- **You can't easily run several and collect results.** "Fetch these three users, then continue when all three are back" has no clean callback form — you end up with counters and a shared results array and manual bookkeeping to figure out when the last one landed. (Section 6 makes this a one-liner; hold the pain.)
- **You can't hold the pending result as a thing.** There's no *value* representing "the user, still loading" that you can pass around, store, or hand to another function. There's only the callback, buried in place.

Sit with that last one, because it's the seed of the entire fix. Every problem here traces to a single missing idea: **there is no value that represents "the answer, later."** Callbacks jump straight from "not ready" to "here, in this nested function" with nothing in between you can hold. If you *had* such a value — a first-class object standing in for the eventual result, one you could return, chain, and hand around — the pyramid would flatten, `return` would work again, one error handler could cover a whole sequence, and "wait for all three" would be a function call. That object exists. It's called a **Promise**, and it's the next section.

---

## The mental model to keep

> **A callback is "call me when you're done" — a function you hand to an async operation so it can deliver the result later, off the event-loop queue.** One pattern covers everything async: timers, events, network, I/O. But it has a hard ceiling. Dependent steps must nest inside each other's callbacks — the only place the previous result exists — which builds the rightward *pyramid of doom*, doubled by an `if (err)` on every level. Worse, you surrender **control**: you trust someone else's function to call your callback exactly once, correctly, at the right time. And callbacks don't **compose** — you can't `return` the result, can't `try/catch` it, can't cleanly wait for several — because there is no *value* representing "the answer, later." Invent that value and every problem dissolves. That value is a Promise.

---

## Exercises — show me

Run each in Node. The goal here is to *feel the wall*, so build the ugly version deliberately before you're allowed to fix it.

1. **(Q1)** Write `afterTwoSeconds(callback)` and use it to print a message after a delay, with another `console.log` *after* the call. Show me that the second log prints *first*, and say why in one sentence.
2. **(Q2)** Copy the `EventEmitter` download example. Add a third event, `"error"`, that you `emit` if `percent` ever exceeds 100, and register a callback for it. Show me one pattern (register a callback) handling three different events.
3. **(Q3)** Build the fake `getUser`, `getManager`, and a `getCalendar(id, cb)` that all answer via `setTimeout`. Chain all three so you print the manager's next meeting — and let the nesting happen. Show me the pyramid, and point at the pile of `});` at the bottom.
4. **(Q3)** Now add error-first handling (`if (err) return …`) to every level of your pyramid from #3. Count out loud how many times you wrote the same check, and tell me what happens if you *forget* one.
5. **(Q4)** In two or three sentences, no code: `getUser` is from a third-party library and, on a cache hit, it calls your callback *synchronously* instead of via `setTimeout`. Describe a concrete way that inconsistency could break code that assumed it was always async.
6. **(Q5)** Try to write `const myUser = getUser(1);` and `console.log(myUser.name)` with the callback-style `getUser`. Show me what prints, and explain in one sentence why the value can't come back out that way.
