# Four ways to run code

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 1: JavaScript & how it runs · reading time ~20–35 min · run every example.*

Enough theory — time to actually run some JavaScript. As you learn, you'll reach for **four different places** to run code, each suited to a different moment: a quick throwaway experiment, a scratch session with no page, a real file you'll keep and grow, or a script wired into an actual web page. Knowing which to grab without thinking is a small fluency that makes you fast. By the end of this section you'll have said "hello" from all four and picked your daily driver for quick experiments. And you already met one of them in Layer 3 without realizing it was a place to *run* code — the DevTools Console.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. What are the four places you'll run JavaScript while learning, and what is each one best for?
2. What is a REPL, how do you start Node's, and how do you leave it?
3. How do you run an entire file at once, and where does its output go?
4. How do you attach JavaScript to an HTML page so it runs when the page loads?
5. Given a task — a quick one-liner vs. building something real — which do you reach for, and why?

---

## First: is Node even here?

> **Two of the four ways need Node installed. Before anything else, is it on this machine?**

In your terminal — Layer 1 muscle memory — ask it:

```
node --version
```

If a version prints (something like `v22.x.x`), you're ready. If instead you get `command not found`, you need Node: install the **LTS** ("long-term support") build from [nodejs.org](https://nodejs.org). It brings **`npm`** along with it — the "`apt` for code" you met as a concept in Layer 1. We are *not* going deep on installing and managing Node versions here; Node gets its own real chapter in Part 2. Right now we just need `node` to answer when we call it.

---

## Way 1 — the browser console (your daily scratchpad)

> **You already opened this in Layer 3 without realizing it was a place to run code. Where is it, and why is it the fastest feedback loop you own?**

Open **DevTools** (F12, or right-click → Inspect) and click the **Console** tab. It's a live JavaScript prompt running in the **browser** home — so `document` is right there if you want it. Type an expression, press Enter, and the value comes straight back:

```
> 2 + 2
4
> [1, 2, 3].map(n => n * n)
▶ (3) [1, 4, 9]
```

**Best for:** quick experiments, checking what a single expression evaluates to, and poking at the DOM of whatever page you're currently on. It's the tightest feedback loop in the whole toolkit, which is why it's most developers' default scratchpad — you'll open it dozens of times a day. (And it's the same panel where you'll later set breakpoints and step through code, per this unit's "inspect first, then reach for the debugger" thread.)

Your first hello:

```js
console.log("hello from the browser");
```

One thing to notice immediately: under your greeting, the console also prints `undefined`. That's not an error — `console.log`'s *job* is the side effect (printing), and it hands back no value, so the console shows the "no value" value, `undefined`. You'll meet `undefined` properly in the next chapter; for now just know that trailing `undefined` is normal and harmless.

---

## Way 2 — the Node REPL (a scratchpad with no page)

> **What if you want to experiment, but you're testing server-side logic and there's no browser in sight?**

Type `node` on its own and press Enter. You get a `>` prompt: Node's **REPL**. That acronym is worth knowing because it describes exactly what's happening — **R**ead, **E**val, **P**rint, **L**oop: it *reads* your line, *evaluates* it, *prints* the result, and *loops* back for the next one. It's the same idea as the browser console, but running in the **Node** home:

```
> 2 + 2
4
> process.version
'v22.x.x'
```

Look at that second line: `process` works here, and would be `undefined` in the browser — you're standing in the *other* home now (section 03, made real). Same language, different powers in the air.

To **leave** the REPL: type `.exit`, or press `Ctrl+D`, or hit `Ctrl+C` twice. **Best for:** trying out a language feature, or something Node-specific, without bothering to make a file.

---

## Way 3 — a script file (`node file.js`) — where real work lives

> **REPLs vanish the moment you close them. How do you write code that lasts — that you can edit, save, re-run, and put under git?**

Put it in a file and run the file. In your editor (Layer 2), create `hello.js`:

```js
console.log("hello from a file");
console.log(2 + 2);
```

Then, in the terminal, from that file's directory:

```
node hello.js
```

Node reads the **whole file**, parses it, executes it top to bottom, prints whatever your `console.log`s asked for, and exits. The output goes to the terminal — **stdout**, straight from Layer 1:

```
hello from a file
4
```

This is where **real** code lives: anything longer than a throwaway line, anything you want to keep, version with git, and re-run tomorrow. Here's the clean split to hold in your head: **the REPLs are for *asking questions*; files are for *building answers*.**

One difference from the REPL trips up *everyone* exactly once, so meet it now: a file does **not** auto-print expression values. A lone line that just says `2 + 2` in a file prints **nothing** — the value is computed and then thrown away, because you never told anyone to show it. In a file, you see only what you *explicitly* `console.log`. (The REPL prints automatically because printing is literally the "P" in its job description; a file has no such loop.)

---

## Way 4 — a `<script>` in HTML (JavaScript driving a page)

> **The console runs code *you* type by hand. How does a real webpage run its JavaScript automatically, on load, the way every site on the internet does?**

With a **`<script>`** tag — the HTML/JavaScript handshake you saw named in Layer 3, now actually doing something. Create `index.html`:

```html
<!doctype html>
<html>
  <body>
    <h1>My page</h1>
    <script>
      console.log("hello from the page");
      document.querySelector("h1").textContent = "Changed by JavaScript";
    </script>
  </body>
</html>
```

Open it in your browser (double-click the file, or serve it as you learned in Layer 3). Two things happen: the `<h1>` on the page now reads **"Changed by JavaScript,"** and **"hello from the page"** appears in the Console.

That `document.querySelector("h1").textContent = ...` line — reaching into the DOM and rewriting the page — is *precisely* the "…and JavaScript takes over" moment Layer 3 kept promising. And it works **only** because you're in the browser home: try that exact line in the Node REPL and it throws, because Node has no `document` (section 03, one more time). 

Two notes for later, not now: real projects put the code in a separate file and link it with `<script src="app.js"></script>` instead of inlining it, and *where* you place the tag (and a keyword called `defer`) affects when it runs relative to the page. Both are Part 2's DOM chapter. Today's single point: a `<script>` is how JavaScript gets *into* a page and runs when the page loads.

---

## Which one, when

> **Four tools. How do you pick the right one without deliberating?**

Sort them along two axes — *scratch vs. keep*, and *which home*:

- **Quick experiment, "what does this evaluate to?"** → a **scratchpad**: the **browser console** or the **Node REPL**. You'll reach here constantly.
- **Poking at the current page's DOM** → the **browser console** (it's already *inside* the page).
- **Trying Node- or server-only logic fast** → the **Node REPL**.
- **Anything you'll keep, grow, re-run, or commit** → a **file**: `node file.js` for standalone logic, or a `<script>`/`src` file for page behavior.

The instinct to install: **scratch → REPL/console; build → file.** In practice you'll spend today mostly ping-ponging between the **browser console** and **`node file.js`**, and that pairing carries you through most of Part 1. Every one of these choices also silently picks your **home** (section 03) — which decides what host powers you'll have — so "how am I running this?" and "what's available to me?" are really the same question.

---

## The mental model to keep

> You have four places to run JavaScript, split two ways. **Scratchpads**, for quick questions: the **browser console** (browser home, has `document`) and the **Node REPL** (`node`; Node home, has `process`) — both are Read-Eval-Print Loops that auto-print each result. **Files**, for real and lasting work: **`node file.js`** (Node) and a **`<script>`** in HTML (browser) — and files *don't* auto-print, so you say what you want to see with `console.log`. Pick by the moment: *scratch → REPL/console; build → file.* And remember each choice also picks your **home**, which decides which host powers are in the air.

---

## Exercises — show me

1. **(Q1)** Run `node --version` and tell me your version. If it's missing, install the LTS and try again — show me the version once it works.
2. **(Q2)** Start the Node REPL, evaluate `40 + 2` and `process.version`, then exit cleanly. Show me all three moments (the prompt, the two results, the exit), and tell me what the letters R-E-P-L stand for.
3. **(Q3)** Create `hello.js` with two `console.log` lines, run it with `node hello.js`, and show me the terminal output. Then add a lone line — just `7 * 6`, no `console.log` — re-run, and prove to me it prints nothing. Explain why.
4. **(Q1, Q2)** Evaluate the *same* expression — `[1, 2, 3].map(n => n * n)` — in **both** the browser console and the Node REPL, and show me that the results match. Say which part of what you just did is "the language" and would match anywhere.
5. **(Q4)** Build the `index.html` above, open it, and show me both effects: (a) the `<h1>` text changed on the page, and (b) the greeting in the Console. Then tell me why the `document` line would throw if you pasted it into the Node REPL.
6. **(Q5)** I give you three tasks: *"check what `0.1 + 0.2` actually equals"*, *"write a 30-line program you'll keep and improve tomorrow"*, and *"make a page's heading change the moment it loads."* Tell me which of the four tools you'd reach for each, and one sentence of why. (And if `0.1 + 0.2` surprises you — good; that's the next chapter's business.)
