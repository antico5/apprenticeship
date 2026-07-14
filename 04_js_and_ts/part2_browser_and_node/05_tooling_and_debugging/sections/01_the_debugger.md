# The debugger — freezing time to look inside

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 5: Tooling & debugging · reading time ~20–35 min · run every example.*

Here's the loop you've been running since your first script. Something's wrong. You add `console.log(myUser)` above the bad line, save, run again, read the output. Not enough — you can't see the other variable, so you add `console.log(taxRate)` too, save, run again. Now the console has two numbers and you're not certain which log printed which. You add a third. You change the code to investigate the code, and every question costs a full save-and-rerun. By the fifth log the terminal is a wall of bare values and you've spent ten minutes learning what the program looked like at five points you *guessed* might matter.

Two things are wrong with that loop, and they're structural, not a skill issue. First, `console.log` only answers questions you thought to ask **before** the program ran — you have to predict the culprit to log it. Second, it flattens a living program into dead text: the moment the value prints, the object, its neighbours, and the entire chain of calls that led there are gone.

There's a tool that removes both limits at once. It **pauses the real program mid-run**, with every variable, every scope, and the whole call stack still alive, and lets you ask *any* question interactively — including ones you didn't know you had. It's the debugger, and it's already installed: it's the same DevTools you've used since Layer 3, plus your editor. This leaf is about making it your first move, not your last resort.

---

## Questions you'll be able to answer

Read with these in mind. By the end you should be able to answer each in your own words — and in the last section, prove it live.

1. What can a breakpoint show you that a `console.log` fundamentally can't?
2. How do you set a breakpoint and pause a running program — in the browser (Sources) *and* in Node?
3. Once paused, how do you move through the code — **step over**, **into**, **out** — and what does each mean?
4. How do you read the **scope**, the variables, and the **call stack** at the moment you're frozen?
5. What are **conditional breakpoints**, **watch expressions**, and the **`debugger`** statement for?

---

## The breakpoint: a pause button for your program

> **`console.log` prints a value and moves on. What if you could stop the program *on* that line, with everything still in memory, and look around?**

That's a **breakpoint**: a marker you put on a line of code that tells the engine *"when you reach here, freeze."* The program runs normally right up to that line and then stops dead — the line hasn't executed yet, nothing past it has happened, and every variable currently in existence is sitting there waiting to be inspected.

Do it in the browser. Put this in a file and load it in a page (a bare `<script>` in an HTML file is enough — you've built plenty):

```js
function priceWithTax(price, taxRate) {
  const tax = price * taxRate;
  return price + taxRate; // a bug hides here
}

const total = priceWithTax(100, 0.21);
console.log(total);
```

You expected `121`; you got `100.21`. With `console.log` you'd start sprinkling. Instead, open DevTools (**F12**) and go to the **Sources** panel — the third of the panels you met in Layer 3, alongside Elements and Network. On the left is a file tree; find your script and click it. Now click in the **line-number gutter** next to `return price + taxRate;`. A blue arrow marker appears. That's a breakpoint.

Reload the page. The program runs, calls `priceWithTax`, and **freezes on that line** — it's highlighted, and DevTools tells you execution is paused. Now look at the right-hand side, which has come alive. In the **Scope** pane you can see `price` is `100`, `taxRate` is `0.21`, and `tax` is `21`. Hover the word `tax` in the source itself and its value pops up inline. The bug is now impossible to miss: the return line adds `taxRate` (`0.21`), not `tax` (`21`). You found it without changing a single line or guessing what to print — you just *looked* at the frozen machine.

That is the whole idea. A breakpoint converts "run it again and hope I logged the right thing" into "stop, and let me look at everything."

---

## The `debugger` statement — a breakpoint you write in code

> **Clicking the gutter is easy on a tiny file. But what about code that's generated, bundled, or buried where you can't easily find the line in Sources?**

JavaScript has a keyword for exactly this: **`debugger`**. Drop it on its own line, and when a debugger is attached (DevTools open in the browser, or Node started in inspect mode), the engine pauses there precisely as if you'd set a breakpoint in the gutter:

```js
function priceWithTax(price, taxRate) {
  const tax = price * taxRate;
  debugger; // pause right here when DevTools is open
  return price + taxRate;
}
```

It's a breakpoint that travels *with the code*, which makes it handy for a specific branch you want to catch, or code that's hard to pin down in the file tree. Two things to know. If **no** debugger is attached — DevTools closed, plain `node script.js` — the statement does nothing at all; it's a silent no-op, not an error. And the important discipline: **`debugger` is for you, never for the repo.** A `debugger` left in committed code will halt the next person's browser mysteriously. Remember this — in [leaf 4](./04_lint_and_format.md) you'll meet an ESLint rule (`no-debugger`) whose entire job is to catch the one you forget to delete. For now, treat it like a sticky note: useful, and you always take it back down.

---

## Stepping — moving through frozen time

> **You're paused on a line. You don't just want this one snapshot — you want to watch the program run forward, one step at a time, and see each value change. How?**

Once paused, a row of step controls appears at the top of the debugger. These are the four you'll use constantly (browser shortcuts in brackets; your editor uses the same icons):

- **Resume** (`F8`) — stop babysitting; run at full speed until the next breakpoint or the program ends.
- **Step over** (`F10`) — execute the current line completely and pause on the **next line in this same function**. If the current line calls a function, that whole function runs *without diving into it*. This is "I trust this line, just do it."
- **Step into** (`F11`) — if the current line calls a function *you* wrote, dive **inside** it and pause on its first line. This is "I suspect that call — take me in there."
- **Step out** (`Shift+F11`) — finish the current function and pause back in whoever **called** it. This is "I've seen enough of this function, get me back up."

The mental model is a machine you're advancing by hand: **step over** to skim a line you trust, **step into** to open up a call you suspect, **step out** when you've seen enough and want to return to the caller. Set a breakpoint at the top of a function that calls a helper, then step *over* the helper once and *into* it the next time — feel the difference. That difference is the entire art of navigating a paused program.

---

## Scope, variables, and the call stack

> **Paused, you can see this line's variables. But how did the program *get* here, and what's alive that isn't local to this exact line?**

Three panes answer this, and together they're everything `console.log` throws away.

**Scope.** This lists the variables visible right now, grouped by where they live — **Local** (this function's own variables and arguments), **Closure** (variables captured from an enclosing function), and **Global**. That Closure group is worth pausing on: it is the closures from Part 1 made *visible*. When a callback "remembers" a variable from the function that created it, the debugger shows you that remembered value sitting in a Closure scope — the abstraction you learned becomes a thing you can point at. Expand any object or array here to walk its contents interactively; nothing is flattened.

**Watch.** Sometimes you keep checking the same expression — `total - tax`, or `myUser.orders.length`. Add it to the **Watch** pane once and it re-evaluates automatically every time you step or hit a breakpoint. It's a live readout you pin to the dashboard instead of recomputing in your head.

**Call Stack.** This is the pane that has no `console.log` equivalent at all. It's the ladder of function calls that led to *right here*: the current function on top, the function that called it beneath, down to the entry point at the bottom. This is the *path that got you here* — the context an error throws away and a lone `console.log` never had. Click any frame lower down and the debugger re-points everything — source, Scope, variables — to *that* function's world at the moment it called downward. So you can stand where the crash happened, then step back up the stack asking "and what were the arguments when *this* caller made the call?" You'll read this exact structure again next leaf, printed as text, in every stack trace — the panel and the error message are two views of the same ladder.

---

## The debugger in Node — same tool, no browser

> **All of that was in a browser page. Your Node scripts and server have no window. Do you lose the debugger?**

Not at all — Node runs on the same V8 engine as Chrome, so it exposes the *same* DevTools. There are two doors, and you'll mostly use the second.

**Door one — `--inspect`.** Start your program in inspect mode:

```
node --inspect script.js        # run, and expose a debugging port
node --inspect-brk script.js    # same, but pause on the very first line
```

Use `--inspect-brk` when you want to set breakpoints *before* any code runs (otherwise a fast script finishes before you can click anything). Then open **`chrome://inspect`** in Chrome and click *inspect* on your Node target — and you're in the identical Sources / Scope / Call Stack DevTools, now pointed at your Node process instead of a page.

**Door two — the editor's debugger (what you'll actually use).** Your editor (VS Code, most likely) has the debugger built in, sitting *beside your code* so there's no window to switch to. Click the gutter to drop a breakpoint (a red dot), then either press the Run-and-Debug key (`F5`) or, simplest of all, open the **JavaScript Debug Terminal** and run `node script.js` in it normally — any breakpoint you've set is automatically respected. The same Variables, Watch, and Call Stack panes appear inside the editor. This is the day-to-day tool: your Node server pauses on a breakpoint, and you inspect `req`, `process.env`, and the request-handling stack right where you wrote them.

The point to carry: **browser code, Node code — it's one debugger wearing two coats.** Sources in the browser for page code, the editor's debugger for Node, the identical mental model for both. And `debugger;` works here too: `node inspect script.js` (the built-in terminal debugger) stops at it.

---

## Conditional breakpoints — the needle in the loop

> **Your bug only shows up on the 4,000th item in a loop, or only when `myUser.id === 42`. A plain breakpoint pauses on *every* pass. Do you really click Resume 3,999 times?**

No. Right-click the gutter and choose **Add conditional breakpoint**, then type an expression — `myUser.id === 42`, or `i > 3999`. The engine now pauses there **only when that expression is true**, and sails through every other iteration at full speed. A loop that would have trapped you thousands of times now stops exactly once, on the case you care about. This single feature is what makes the debugger practical on real, data-heavy code rather than toy examples.

There's a quiet sibling worth knowing: the **logpoint** (right-click the gutter → *Add logpoint*). It prints a message when the line is hit but **doesn't pause** — a `console.log` you add and remove *without editing the source file*. When you truly just want to watch a value stream by, a logpoint gives you the log with none of the "add it, save, run, remove it, save again" churn.

---

## The mental model to keep

> **A breakpoint freezes your program mid-run with every variable, scope, and the whole call stack still alive — so you *ask questions interactively* instead of predicting them in advance with `console.log`.** It's one tool in both homes: **Sources** in browser DevTools, the **editor's debugger** (or `node --inspect`) in Node. **Step over/into/out** to walk through frozen time; **Scope** makes closures visible; the **Call Stack** is the path that got you here (the same ladder you'll read in errors next leaf); **conditional breakpoints** and **`debugger`** aim the pause exactly where you need it. The `console.log` reflex isn't wrong — but for *why is this wrong?*, the debugger is the first move, not the last.

---

## Exercises — show me

Do these live in front of me, or narrate a screen recording — the debugger only shows in motion. Each maps to a question above.

1. **(Q1, Q2)** Browser: load the `priceWithTax` snippet, set a breakpoint on the `return` line, and — **without editing any code** — read me `tax` and `taxRate` from the Scope pane and tell me the bug. Then say, in one sentence, what the breakpoint let you see that a `console.log` on that line would not have.
2. **(Q3)** Write a function that calls a small helper. Set a breakpoint in the caller, then show me **stepping over** the helper on one run and **stepping into** it on the next — narrating what each control did.
3. **(Q4)** While paused inside a callback that closes over an outer variable, show me that variable in the **Closure** section of Scope. Then click a **lower frame in the Call Stack** and read me a variable's value from *that* frame — proving you can see the whole path, not just the top.
4. **(Q2)** Node: debug a script that reads `process.env` or a file. Set a breakpoint using the editor's debugger (or `node --inspect-brk` + `chrome://inspect`), pause, and show me the **Variables** pane with a real value in it.
5. **(Q5)** Put a **conditional breakpoint** inside a loop over an array of objects so it pauses **only** on the item whose `id` matches a value you pick. Show me it firing exactly once.
6. **(Q5)** Drop a `debugger;` statement into a specific branch, trigger it, inspect, then delete it. Then tell me: what happens to that same `debugger;` line if you run the file with plain `node script.js` and no inspector attached — and why that makes it dangerous to leave in a commit?
