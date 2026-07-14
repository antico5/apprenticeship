# Errors — `throw`, `try`/`catch`, and failing usefully

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 8: Asynchronous JavaScript & error handling · reading time ~25–40 min · run every example.*

Every example so far has quietly assumed success: the user exists, the network holds, the JSON parses. Real systems do not have that luxury. The network drops mid-request. The id points at a user who was deleted last week. The API returns HTML where you expected JSON. The disk is full. **Failure is not the exceptional case in software you ship — it's a constant, and handling it well is a large part of what separates a junior's code from a professional's.** Code that ignores failure doesn't avoid it; it just fails *badly* — crashing on a stack trace no user can read, or, far worse, silently continuing with `undefined` and corrupting data three functions later.

This chapter folds errors in here, rather than giving them their own home, on purpose: **async and errors are the same subject.** The single best argument for `async`/`await` — the reason the last section felt like relief — is that it makes `try`/`catch` work again for asynchronous code, which callbacks had broken. You genuinely cannot understand modern error handling without understanding async, or vice versa. So this section covers both the timeless mechanics (`throw`, `try`/`catch`, custom errors) *and* how they meet the promises and `await` you just learned.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you signal that something went wrong with `throw`, and what is the `Error` family (`TypeError`, `RangeError`, and friends)?
2. How do `try`, `catch`, and `finally` work, and what does an uncaught error do?
3. How do you make a **custom error class** with `extends Error`, and why is that better than throwing a string?
4. How do you handle errors in async code — `try/catch` around `await`, and `.catch` on a promise — and why does a `throw` inside a bare callback *escape* a `try/catch`?
5. When should you **catch** an error here versus **let it bubble up** to a caller?
6. What makes an error message actually useful to the person debugging at 2am — probably you?

---

## `throw` and the `Error` family

> **A function hits a wall — the input is invalid, the thing doesn't exist. How does it announce "I cannot continue" in a way the rest of the program can't ignore?**

It **throws**. `throw` immediately stops the current function and starts unwinding the call stack, looking for someone prepared to catch it. You *can* throw any value — `throw "nope"`, `throw 404` — but **don't**. Throw an **`Error` object**, because an `Error` carries three things a bare string can't:

- a **`message`** (what went wrong, human-readable),
- a **`name`** (which kind of error), and
- a **`stack`** — a snapshot of the call stack at the throw, so you can see *where* it happened.

```js
function half(n) {
  if (typeof n !== "number") {
    throw new Error("half() needs a number, got " + typeof n);
  }
  return n / 2;
}

half("oops"); // throws; if nothing catches it, the program prints the stack and stops
```

JavaScript ships a family of built-in `Error` subclasses, and the *runtime itself* throws these at you constantly — recognizing them is half of debugging:

| Error type | The runtime throws it when… |
|---|---|
| `TypeError` | you use a value the wrong way — `null.foo`, calling a non-function. **The one you'll see most.** |
| `ReferenceError` | you use a variable that doesn't exist (often a typo). |
| `RangeError` | a value is outside the allowed range — a bad array length, too-deep recursion. |
| `SyntaxError` | the code itself is malformed — often from `JSON.parse` on bad input. |
| `Error` | the generic base — what you throw yourself unless a subclass fits, or you make your own. |

When you read `TypeError: Cannot read properties of undefined (reading 'name')`, that's the runtime telling you precisely what went wrong: you did `something.name` and `something` was `undefined`. The error is a message *to you*; learn to read the family names and they'll point you straight at the cause.

---

## `try` / `catch` / `finally`

> **A throw unwinds the stack looking for a handler. How do you *be* that handler — catch the failure and decide what to do instead of crashing?**

Wrap the risky code in `try`; handle the thrown value in `catch`; put must-run cleanup in `finally`:

```js
function loadSettings(raw) {
  try {
    const settings = JSON.parse(raw);   // throws SyntaxError on bad input
    return settings.theme ?? "light";
  } catch (err) {
    console.error("bad settings, using default:", err.message);
    return "light";                     // recover with a sensible fallback
  } finally {
    console.log("finished attempting to load settings");
  }
}

loadSettings('{"theme":"dark"}'); // → "dark"
loadSettings("not json at all");  // → logs the error, returns "light"
```

The pieces:

- **`try`** — run this; if anything in here throws, jump straight to `catch` (skipping the rest of `try`).
- **`catch (err)`** — `err` is whatever was thrown (an `Error`, if everyone behaved). Here you decide: recover, log, rethrow, translate.
- **`finally`** — runs **no matter what** — whether `try` succeeded, threw, or even `return`ed. It's for cleanup that must happen either way: close the file, release the lock, stop the loading spinner. It's the synchronous cousin of promise `.finally` from section 3.

And the stakes if *nobody* catches: the error unwinds all the way out of your code. **In Node, an uncaught error crashes the process** (the whole program stops). **In the browser, it's logged to the console** and that particular task dies. Either way it's loud — which is good; loud failures get fixed. The failures that hurt are the *silent* ones, which brings us to how you should throw.

---

## Custom error classes: `extends Error`

> **You can `throw new Error("user not found")`. But how does the code that catches it know this is a "not found" (show a 404) versus a "database down" (retry, alert someone)? Reading the message string?**

Matching on message *text* is fragile — reword the message and every check breaks. This is where your OOP background from the classes chapter pays off directly. Make a **custom error class** by extending `Error`, one per *kind* of failure, so callers can branch on the *type*:

```js
class NotFoundError extends Error {
  constructor(message, { id } = {}) {
    super(message);            // let Error set up message + stack
    this.name = "NotFoundError"; // so logs read "NotFoundError: …", not "Error: …"
    this.id = id;              // attach structured data the catcher can use
  }
}

function getUser(id) {
  const found = database.get(id);
  if (!found) throw new NotFoundError("no user with id " + id, { id });
  return found;
}

try {
  getUser(999);
} catch (err) {
  if (err instanceof NotFoundError) {
    console.log("show a friendly 404 for id", err.id); // branch on TYPE, not text
  } else {
    throw err; // not ours to handle — let it keep bubbling (more on this next)
  }
}
```

Three wins, and you'll use all of them constantly:

1. **`instanceof` lets callers branch on kind.** `NotFoundError` → show a 404; a `ValidationError` → show which field; anything else → a generic "something broke." This is the backbone of real error handling in a server.
2. **You attach structured data** (`id`, `statusCode`, a field name) instead of cramming it into the message and re-parsing it later. The catcher gets a real object.
3. **The `name` makes logs self-describing** — `NotFoundError: no user with id 999` tells you the category at a glance.

Always call `super(message)` first (it wires up `message` and the stack), then set `this.name`. This is the professional default: a small vocabulary of error classes for your app's known failure modes.

---

## The heart of it: errors in async code

Now the fold that justifies putting errors in the async chapter. Remember the unанswered question from section 2 — *why* can't a `try/catch` catch a failure inside a callback?

```js
try {
  setTimeout(() => {
    throw new Error("boom");   // thrown LATER, from the queue, on a fresh stack
  }, 100);
} catch (err) {
  console.log("caught it?"); // ← NEVER runs. This does NOT catch the error.
}
```

Run it: `"caught it?"` never prints, and the process crashes with an *uncaught* `boom`. Here's why, straight from section 1: `try/catch` only guards code **on the call stack right now**. The `setTimeout` call itself runs and returns immediately — the `try` block finishes successfully. The callback fires **100ms later, off the event-loop queue, on a brand-new empty stack**, with your `try` long gone. There's nothing above it to catch the throw. *This* is the exact reason callbacks needed the error-first `(err, result)` convention in section 2 — the language's own `try/catch` was structurally unable to reach across the tick boundary. It's a genuine, deep limitation, not an oversight.

Promises fix it by turning a throw into data — a **rejection** — that travels through the chain:

```js
// A throw inside .then becomes a rejection; .catch receives it:
getUser(1)
  .then((myUser) => {
    if (!myUser.email) throw new Error("user has no email"); // becomes a rejection
    return sendWelcome(myUser.email);
  })
  .catch((err) => console.error("failed:", err.message));    // catches it here
```

And `async`/`await` completes the rescue — because `await` **re-throws a rejected promise as a real, synchronous-looking throw, right at the `await` line**, `try/catch` *works again* for async code:

```js
async function welcome(id) {
  try {
    const myUser = await getUser(id);        // if this rejects, it THROWS here
    if (!myUser.email) throw new Error("user has no email"); // your own throw, same spot
    await sendWelcome(myUser.email);          // if this rejects, it throws here too
    console.log("welcomed", myUser.name);
  } catch (err) {
    console.error("welcome(" + id + ") failed:", err.message); // one handler, all of it
  }
}
```

Read what just happened. One ordinary `try/catch` now covers a whole sequence of asynchronous steps *and* your own synchronous throws inside them, catching rejections from any `await` and regular throws alike — with the code still reading top-to-bottom. This is the deepest reason `async`/`await` won: it re-unified error handling. The same `try/catch/finally` you use for synchronous code is the async tool too. (The equivalent from section 4's rule: an `async` function that lets an error escape simply returns a *rejected* promise — so an unhandled one bubbles up to whoever `await`ed you, or, if no one did, becomes an unhandled rejection. In modern Node an unhandled rejection **crashes the process** — treat it as the real bug it is, which is why your top-level `main().catch(…)` matters.)

You'll see both spellings in real code — `try/catch` around `await`, and `.catch()` on a promise. They're the same mechanism; pick per situation. `try/catch` reads best when you're already in `async`/`await` land (almost always); a trailing `.catch` is handy for a fire-and-forget call or a quick fallback (`await getConfig().catch(() => defaultConfig)`).

---

## The judgment call: catch here, or let it bubble?

> **You *can* wrap every risky call in `try/catch`. Should you? When is catching an error right, and when is it exactly wrong?**

This is judgment, not mechanics, and it's what senior review comments are made of. The governing question: **can I actually do something useful about this error, right here?**

**Catch it here when you can act on it** — and "act" means something real:

- **Recover** — fall back to a cached value, a default, retry the request.
- **Add context, then rethrow** — catch, wrap it with what *you* know (`throw new Error("loading dashboard for user " + id + ": " + err.message, { cause: err })`), and rethrow so a higher layer still knows it failed but now has a breadcrumb trail.
- **Translate** — turn a low-level `NotFoundError` into the user-facing thing (an HTTP 404, a friendly message). This happens at the app's **boundary**.

**Let it bubble when you can't** — most of the time, in most functions. A deep utility function that hits a network error usually has no idea what the right recovery is — retry? show the user? fall back? — that's the *caller's* decision. So it should let the error fly up to a layer that has the context to decide. Trying to handle an error where you lack the information to handle it well produces worse outcomes than not catching it at all.

And the cardinal sin, the one to never commit:

```js
try {
  await riskyThing();
} catch (err) {
  // nothing here.
}
```

**The empty catch — swallowing an error — is how bugs hide for weeks.** The failure happened; you erased the evidence; the program limps on in a broken state with no log, no crash, no clue. When you finally notice data is wrong, there's nothing to trace it to. If you catch, you must *do* something — recover, log-and-rethrow, translate. "Catch and ignore" is almost never one of them. A useful mental default: **let errors bubble up to a boundary that owns handling them, and catch only where you can add value.** In the apps you'll build in Layer 5, those boundaries are concrete — a Next.js route handler that turns a thrown error into an HTTP response, a React error boundary that shows a fallback UI. Everything below just throws honestly and lets it rise.

---

## Fail with useful messages

> **Six months from now, at 2am, someone reads your error in a log with zero other context. Does the message tell them what to do — or just that something, somewhere, broke?**

The difference costs minutes versus hours. Compare:

```js
throw new Error("failed");                         // useless. failed at WHAT? with WHAT?
throw new Error("Invalid input");                  // barely better

throw new Error(`getUser(${id}): no such user`);   // WHAT failed + WHICH input
throw new ValidationError(`email "${raw}" is missing @`, { field: "email", value: raw });
```

A good error message names **what operation failed** and **with what inputs** — ideally enough to reproduce it without a debugger. Guidelines that pay off immediately:

- **Include the values.** `no user with id 999` beats `no user`. The id *is* the clue.
- **Name the operation.** Prefix with where it happened: `getUser(999): …`. Now the log line is self-locating.
- **Preserve the original cause when you wrap.** Use the `cause` option so you keep the whole chain: `throw new Error("loading dashboard failed", { cause: err })`. You get your high-level message *and* the low-level detail.
- **Never swallow.** (Yes, again — it's the one that bites hardest.)
- **Don't leak secrets.** Include the id, not the password or the token.

Errors are messages you write to your future self and your teammates. Write them like you'll be the one reading them under pressure — because you will be.

---

## The mental model to keep

> **An error is a thrown value — `throw` an `Error` (or your own `extends Error` subclass), never a bare string, so it carries a `message`, a `name`, and a `stack`.** `try`/`catch`/`finally` handles synchronous throws, with `finally` always running for cleanup; an uncaught error crashes Node or dies in the browser console. Custom error classes let callers branch on *type* (`instanceof`) and carry structured data. In async code, the pivot: a `throw` in a *bare callback* escapes `try/catch` because it fires later on a fresh stack — which is why promises turn throws into **rejections** (`.catch`) and why `await` **re-throws** them at the `await` line, making `try/catch` work for async again (the real reason `async`/`await` won). Catch an error only where you can *act* — recover, add context and rethrow, or translate at a boundary — otherwise let it **bubble** to a layer that can; **never swallow it silently**. And write messages that name what failed and with which inputs, for the person debugging at 2am — probably you.

---

## Exercises — show me

Run each in Node. Throw things on purpose.

1. **(Q1, Q2)** Write `half(n)` that throws an `Error` if `n` isn't a number. Call it with a string *without* a `try/catch` and show me the crash and its stack. Then wrap the call in `try/catch/finally` and show me all three: the catch handling it, and `finally` running. Add a *successful* call and show `finally` runs on that path too.
2. **(Q1)** Trigger three built-in errors deliberately — a `TypeError` (`null.foo`), a `ReferenceError` (use an undeclared variable), and a `SyntaxError` (`JSON.parse("{bad}")`). Read each error's `name` and `message` back to me and say what the runtime was telling you.
3. **(Q3)** Write a `NotFoundError extends Error` that carries an `id`. Throw it from a fake `getUser(999)`, catch it, and branch: `if (err instanceof NotFoundError)` handle it one way, `else throw err`. Show me the `name` in the log and explain why `instanceof` beats matching the message text.
4. **(Q4)** Reproduce the `setTimeout` throw that *escapes* a surrounding `try/catch` — show me `"caught it?"` never prints and the process crashes. Then rewrite the same failing operation as an `async`/`await` version where a `try/catch` around the `await` *does* catch it. This is the whole point of the section — narrate what changed.
5. **(Q4)** Write an `async` function that `throw`s. Call it *without* awaiting or `.catch`. Show me the unhandled-rejection warning/crash. Then add `.catch` and show it handled. One sentence: why did the un-awaited version behave that way (use the rule from section 4)?
6. **(Q5, Q6)** Take a fake `loadDashboard(userId)` that calls a failing `getWidgets()`. First write it the *wrong* way (empty `catch` that swallows). Describe what a user would experience. Then fix it two ways and tell me which layer should own the final handling: (a) add context and rethrow with `{ cause }`, and (b) improve the thrown message to name the operation and the `userId`.
