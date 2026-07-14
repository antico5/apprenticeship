# The console, done properly — and when to put it down

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 5: Tooling & debugging · reading time ~20–35 min · run every example.*

Last leaf but one made the case for the debugger, and it's a strong one. But you're not going to open the debugger every single time, and you shouldn't. Sometimes the question is small — *is this function even running? what's the shape of this data? did this fire once or twice?* — and the fastest possible answer is still a log. Logging isn't the beginner's crutch you graduate away from; it's a real tool that stays in the kit forever, alongside the debugger, for a different set of questions.

The catch is that almost everyone uses about five percent of it. `console.log` is one method on a `console` object that has a dozen, several of which will change how you work the day you meet them. And there's a matching judgment skill nobody teaches: knowing *which* instrument fits *which* question — log for the quick and the many, the debugger for the deep and the interactive. This leaf covers both: the console you didn't know you had, a few timeless techniques that need no tools at all, and the rule for choosing.

---

## Questions you'll be able to answer

1. Beyond `log`, what does the **`console`** object give you — and when is each one worth reaching for?
2. How do you log an object so you can actually *read* it — and not get `[object Object]` or a stale snapshot?
3. What's the **`{ myUser }`** shorthand, and why does every log get better with it?
4. What is **bisecting**, and how does it find a bug with no debugger at all?
5. When is logging the right tool, and when should you **put it down and open the debugger**?

---

## `console` is a whole toolbox, not one method

> **You reach for `console.log` on reflex. But the object it hangs off has a dozen methods — which of the others actually earn a place in your hands?**

Here's the working set. A few are situational; three or four will genuinely change your day.

| Method | What it's for |
|---|---|
| `console.log` / `console.info` | the everyday workhorse |
| `console.warn` / `console.error` | same, but styled (yellow / red), **filterable** by level, and `error` prints a stack trace |
| `console.table(rows)` | render an **array of objects** as a real, sortable table |
| `console.dir(obj)` | show a value as an **interactive property tree** (not its default rendering) |
| `console.group` / `console.groupEnd` | **indent and nest** related logs under a heading |
| `console.time(label)` / `console.timeEnd(label)` | quick **timing**: how long did this stretch take? |
| `console.count(label)` | **how many times** did this line run? |
| `console.assert(cond, msg)` | log **only if** `cond` is false — a quiet tripwire |

The three that pay off immediately:

**`console.table`.** When you have list data — a `fetch` result, rows from your Node script, an array of anything object-shaped — `console.table(rows)` prints columns and headers instead of a wall. Try it on `[{ id: 1, name: "Ana" }, { id: 2, name: "Beto" }]` and compare it to logging the array raw. For anything list-shaped, this is night and day.

**`console.dir`.** This one matters most on DOM nodes. In the browser, `console.log(el)` shows the element as **rendered HTML** — great when you want to see the markup. But when you want the element as a *JavaScript object*, with all its properties (`.value`, `.classList`, `.dataset`, the lot) laid out to expand — that's `console.dir(el)`. Same node, two different questions, two methods.

**`console.group`.** Wrap a loop or a phase in `console.group("processing orders")` … `console.groupEnd()` and its logs become an indented, **collapsible** section instead of two hundred flat lines. Structure your output and a long run becomes readable instead of a scroll.

The rest earn their keep in specific moments: `console.time`/`timeEnd` for a rough "is *this* the slow part?" (no setup, unlike the Performance panel); `console.count` to answer "is my event handler firing twice?" without doing arithmetic in your head; `console.assert(x > 0, "x went negative!")` as a tripwire that stays silent while things are fine and shouts the instant they aren't; and `warn`/`error` for messages you want to *survive filtering* and stand out from the everyday `log` noise — use them for real warnings and errors, not decoration.

---

## Logging objects without lying to yourself

> **You log an object and get `[object Object]`, or you expand it later and the numbers are wrong. Why does logging objects betray you, and how do you make it honest?**

Two traps, and both trace straight back to Part 1's value-versus-reference model.

**Trap one: `[object Object]`.** This appears when you **string-concatenate** an object: `console.log("user: " + myUser)`. The `+` forces `myUser` through its default `toString()`, which for a plain object is the useless literal text `[object Object]`. The fix is to pass the object as a **separate argument**, not glued into a string:

```js
console.log("user:", myUser);   // ✅ DevTools renders it, interactive and expandable
console.log("user: " + myUser); // ❌ "user: [object Object]"
```

The comma keeps the object an object; the browser and Node then render it as an inspectable tree. Never `+` an object into a log.

**Trap two: the snapshot lie.** In the browser, `console.log(myArray)` logs a **reference**, not a frozen copy. If code mutates that array *after* the log line runs, and you expand the entry in the console *later*, you may see the **current** contents, not the contents at log time — DevTools even shows a little `ⓘ` warning that the value was "evaluated just now." That's value-vs-reference biting you live: objects and arrays are shared references, so what you're looking at can move under you. When you need the value **at that instant**, log a snapshot:

```js
console.log(structuredClone(myArray));   // a real deep copy, frozen in time
console.log(JSON.stringify(myUser));     // a string — can't change afterward
console.log({ ...myUser });              // a shallow copy of the object right now
```

Primitives — numbers, strings, booleans — never have this problem, because they're copied by value; a logged `total` is the number it was, forever. It's only objects and arrays (references) that can lie. Knowing *which* is which is exactly the Part 1 distinction, now earning its keep at 2pm in front of a confusing log.

---

## The `{ myUser }` shorthand — free labels on every log

> **You log three values at once — `console.log(a, b, c)` — and the console shows three anonymous blobs. Which was which? Is there a one-character fix?**

There is, and it's the single highest-value logging habit. Wrap what you're logging in braces:

```js
console.log({ myUser, total, taxRate });
// { myUser: {…}, total: 121, taxRate: 0.21 }
```

That's the **object shorthand** from Part 1 (`{ myUser }` means `{ myUser: myUser }`), and the payoff is that each value arrives **labelled with its own variable name**. No more guessing which blob is which — every log is self-documenting, and it costs you two keystrokes. Make it a reflex: the moment you're logging more than one thing, brace it. Your future self, reading the console at speed, will thank you.

---

## Bisecting — finding a bug with nothing but the run button

> **You have 200 lines and a bug somewhere in them. No breakpoint feels obvious, the code's got timing in it, and you don't even know which half is guilty. Where do you put your attention?**

You **bisect** — the oldest debugging technique alive, and still one of the best, because it needs *nothing* but the ability to run the code and check a value. Put one log at the **halfway** point, printing something you can verify (a value, a "reached here"). Run. Is the bad state present yet?

- **Yes** → the bug is in the **first** half. Move your log to the middle of *that* half.
- **No** → the bug is in the **second** half. Move your log to the middle of *that* half.

Repeat. Each run **halves** the search space, so 200 lines collapse to the guilty line in about eight checks — it's binary search aimed at code. (Same instinct as commenting out half the code and seeing if the symptom survives.) It works identically in the browser and in Node; it works when the debugger is awkward (build steps, async timing, code you can't easily pause); it works on code you didn't write and don't understand. That's why it's durable: it's a **thinking** skill, not a tool that can go out of date. When you're lost, don't stare — bisect. Cut the problem in half, then in half again.

---

## When to log, when to break

> **Two real tools for "what's going on in here?" — the log and the debugger. How do you know which one a given moment wants?**

Here's the honest rule of thumb the whole chapter has been building toward:

**Reach for a log when** the question is *"is this happening / what's the value here?"*; when you need to watch something **across time or many iterations** (logs scroll past; a breakpoint would pause you on every one); when the bug involves **timing or async** and pausing would change the behaviour (a breakpoint can hide a race by freezing it); when you're on a remote or production-ish environment where you **can't attach** a debugger; or when you're **bisecting**.

**Reach for the debugger when** you don't yet know *what* to inspect (it lets you see **everything**, not just what you predicted); when you need the **call stack** — how you got here; when you want to **change a value and continue**; when you'd otherwise add and remove ten logs to answer one question; or when the state is **deep and nested** and you want to poke it interactively.

The honest correction most people need: they **over-log and under-break**, because logging is the older, more familiar reflex. The upgrade this chapter asks for is small but real — when the question is *"why is this **wrong**?"*, open the debugger **first**; keep logging for *"is this happening / show me the stream."* And whichever you use, **clean up after yourself**: stray `console.log`s left in the code are noise for the next reader and a smell in review — you'll meet a linter rule in [leaf 4](./04_lint_and_format.md) (`no-console`) that exists precisely to nag you about the ones you forget. A log is a question you asked; once it's answered, delete it.

---

## The mental model to keep

> **`console` is a toolbox, not one method: `table` for lists, `dir` for DOM nodes, `group` for structure, `time`/`count`/`assert` for cheap measurement and tripwires, `warn`/`error` for signal that survives filtering.** Log objects as **separate arguments** (never string-concatenated), and **snapshot** them when they'll mutate — the value-vs-reference rule from Part 1, live in the console. **Label everything** with the `{ myUser }` shorthand. **Bisect** to corner any bug with nothing but the run button. And the meta-skill: **log** for *"is it happening / show me the stream,"* **break** for *"why is this wrong"* — and delete your logs when they've served their purpose.

---

## Exercises — show me

Each maps to a question above; do browser ones in DevTools and Node ones in the terminal.

1. **(Q1)** Browser: take an array of at least three objects (build it, or use a `fetch` result) and render it with `console.table`. Then wrap a loop's output in `console.group`/`groupEnd` and show me the collapsible section. Tell me which one you'd actually keep reaching for.
2. **(Q1)** Use `console.time`/`timeEnd` around a deliberately slow loop and read me the duration. Then use `console.count` inside an event handler you suspect fires more than once, and tell me how many times it really fired.
3. **(Q2)** Reproduce `[object Object]` on purpose, then fix it two ways (separate argument, and `JSON.stringify`). Then demonstrate the **snapshot trap**: log an array, mutate it afterward, expand the log, and show me the value changed under you — then fix it with a snapshot so it stays put. Tell me why primitives don't have this problem.
4. **(Q3)** Take three separate `console.log` calls and collapse them into one `{ }`-shorthand log. Show me the before and after, and tell me in one sentence why the after is better.
5. **(Q4)** Node: plant a bug in a ~40-line script, then find it by **bisecting** with logs only — no debugger. Tell me how many runs it took and why that number is roughly log₂ of the line count.
6. **(Q5)** Give me two bugs you actually hit this week (or in these exercises): for each, tell me whether you'd reach for a **log** or the **debugger**, and *why* — naming which signal in the rule of thumb decided it.
