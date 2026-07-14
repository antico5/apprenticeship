# How your code actually runs

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 1: JavaScript & how it runs · reading time ~20–35 min · run every example.*

You've been told JavaScript is "a real language." Fine — but a file of text does nothing sitting on a disk. Something has to *read* it and *act on it*. That something is an **engine**, and the fifteen minutes you spend understanding the engine now are what separate "JavaScript is spooky and I just try things until it works" from "JavaScript is a machine and I can reason about it." Layer 1 drilled one rule into you above all others: never accept a black box — open it, watch it run, know what it does. Same rule here, one level up.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. What is a JavaScript *engine*, and what is V8?
2. What are the two big phases between your text file and something happening — what do "parse" and "execute" mean?
3. What does "single-threaded" mean — how many things can JavaScript do at the same time?
4. Is JavaScript "interpreted" or "compiled"? (It's a trick question — what's the honest answer?)
5. The surprising one: the JavaScript *language* has no way to print text, read a file, or make a network request. So where does `console.log` actually come from?

---

## The engine: what runs your code

> **You save a `.js` file — plain text, like every file in Layer 1. What turns that inert text into behavior?**

An **engine**: a program whose whole job is to read JavaScript source and run it. You don't usually install an engine on its own; it comes bundled inside something bigger. The one that matters most is **V8** — Google's JavaScript engine, written in C++ — because it powers **both Chrome and Node.js**. One engine, two homes: hold onto that, it's the whole bridge into the next section. (Other engines exist and are perfectly real — **SpiderMonkey** in Firefox, **JavaScriptCore** in Safari — they just implement the same ECMAScript spec, the way different browsers all render the same HTML.)

So when you "run some JavaScript," what's literally happening is: an engine — almost always V8 in this studio's world — takes your text and does two big things to it.

---

## Parse, then execute

> **The engine receives a wall of characters. It can't just "run text." What has to happen first?**

Two phases, and keeping them separate in your head explains a surprising amount.

**Phase one — parse.** The engine reads your source and first *tokenizes* it: chops the stream of characters into meaningful pieces — keywords (`const`, `if`), names (`myUser`), punctuation (`{`, `=`, `;`). Then it assembles those tokens into an **AST** — an *abstract syntax tree* — a structured tree that represents what your code *means*, not just what it says. (This should feel familiar: in Layer 3, the browser took HTML *text* and parsed it into the DOM *tree*. Same fundamental move — source text becomes a tree the machine can walk. Text in, tree out.)

Crucially, if your syntax is broken — a missing bracket, a stray comma — parsing **fails right here**, and **nothing runs at all**. That failure is a **SyntaxError**, and it happens *before* the first line of your program ever executes. This is why a typo on line 40 can stop line 1 from printing: the whole file failed to parse, so nothing got to the "run" stage. (You'll cause one deliberately in section 05.)

**Phase two — execute.** Once there's a valid tree, the engine *walks* it and actually does the work: creates variables, evaluates expressions, calls functions, computes values, produces effects. This is "running your program" in the everyday sense.

Two phases: **understand the whole file, then run it.** Parse errors are "I couldn't even read this"; runtime errors (next chapters) are "I read it fine, but something went wrong while doing it."

---

## Interpreted, compiled… actually both

> **Older books flatly state "JavaScript is an interpreted language." Is that still true?**

Historically, yes. Early engines *interpreted*: they read the code and ran it more or less line by line, translating on the fly. That's flexible and starts instantly, but it's slow, because you re-translate the same code every time it runs.

Modern engines like V8 do something cleverer, called **JIT** — *just-in-time* compilation. V8 **starts by interpreting** (so your program begins running immediately, no long compile step), but it also *watches* which parts run over and over — the "hot" code — and quietly **compiles those hot paths down to optimized machine code** while the program is still running. Cold code stays interpreted; hot code gets the fast treatment.

So the honest answer to "interpreted or compiled?" is **both, automatically, and you don't manage any of it**. The payoff is real: you get the convenience of a scripting language (edit, save, run — no manual build-and-link step to see a change) at something close to compiled-language speed. That's as deep as you need to go today; the internals of JIT optimization are a genuine rabbit hole that only matters when you're doing serious performance work, and it has its own day far from here.

---

## One thread, one thing at a time

> **While your program is running, how many things is JavaScript doing at once?**

**One.** JavaScript is **single-threaded**: there is a single **call stack**, and it does exactly one thing at a time, top to bottom. Line two does not begin until line one has finished. There is no second worker running your code in parallel, quietly fighting over the same variable.

That constraint is mostly a *gift* — it makes JavaScript much easier to reason about than languages where several threads touch the same data at the same instant (a whole category of vicious bugs you simply don't have here). But it raises an obvious, sharp question: *if it can only do one thing at a time, how does a webpage stay responsive while it waits several seconds for a slow server to reply? Why doesn't everything freeze?*

Hold that question — don't answer it yet. It is the entire subject of **Chapter 8** (the event loop, callbacks, Promises, `async`/`await`), and it's one of the most important ideas in the language. For now, carry only the fact: **one thread, one call stack, one thing at a time.** Everything clever about waiting is built *on top of* that fact, not by breaking it.

---

## The keystone: the language has no input or output

> **Here's a claim that sounds flatly wrong: the JavaScript language itself cannot print to the screen, read a file, pop up an alert, or fetch a URL. None of it. How can that possibly be true?**

This is the single most important idea in the chapter, so slow down here.

Open the ECMAScript spec — the rulebook from section 01 — and look at what the *language* actually defines: syntax, types, operators, and a set of built-in objects like `Math`, `JSON`, `Object`, `Array`, string methods, `Date`. With those you can compute, transform, and structure data all day long. What you will **not** find defined anywhere in the language: `console`, `alert`, `document`, `fetch`, `setTimeout`, `process`, `require`, or any way to read a file. Not one of those is part of JavaScript.

So where do they come from? The **host** — the environment the engine is embedded inside. The **browser** hands the engine `document`, `alert`, `fetch`, `setTimeout`, and the rest of the page's powers. **Node** hands it `process`, `fs` (files), `require`, and the machine's powers. Even **`console.log`** — the very first thing you'll type, and something you'll type thousands of times — is *host-provided*, not part of the language. The browser supplies one `console`; Node supplies its own. They look identical and behave almost the same, which is exactly why it's easy to assume `console.log` is "part of JavaScript." It isn't. (Even `setTimeout` — timers! — is the host's, not the language's.)

Here's the test that makes it concrete: `Math.random()` behaves **identically** in the browser and in Node, because it's *the language*. But `document.querySelector(...)` works in the browser and **crashes** in Node, because it's a *host power the browser has and Node doesn't*. That one distinction — **language vs host** — is the whole subject of the next section, and internalizing it now will save you from a hundred baffled "why is this `undefined`?" moments later.

---

## The mental model: engine + runtime

> **Put it together. What are the two layers standing between your text file and something actually happening in the world?**

The **engine** (V8) runs the **language**: it parses your text into a tree and executes it, manages memory, does the arithmetic and the logic. It is the pure computation core — and, as you just saw, that core has no doors to the outside world.

The **runtime environment** — the **host**, either the browser or Node — wraps the engine and *provides those doors*: input, output, timers, and either the DOM (browser) or the filesystem and network (Node). 

> **Engine runs the language. Host provides the world. Together, they're a place where JavaScript can actually *do* something.**

So whenever a piece of JavaScript surprises you, make your very first question: **is this the language, or is this the host?** "Is `.map` a language thing or a host thing?" (Language — works everywhere.) "Is `fetch`?" (Host — provided by the environment.) That single question, asked reflexively, resolves an astonishing share of early confusion — and it's the exact hinge the next section swings on.

---

## The mental model to keep

> A JavaScript **engine** (like **V8**, which powers *both* Chrome and Node) turns your text file into behavior in two phases — **parse** it into a tree, then **execute** the tree — running on a **single thread**, one thing at a time, and using *interpret-then-JIT-compile* for speed. But the engine only runs the *language*, and **the language has no input or output of its own.** Every way JavaScript touches the world — `console.log`, `document`, `fetch`, files, even timers — is handed to it by its **host**. Engine runs the language; host provides the world. Whenever something confuses you, ask first: **language, or host?**

---

## Exercises — show me

1. **(Q2)** In your own words and in order, describe the two phases between a `.js` file and running behavior. Then predict: if line 40 has a stray, unmatched `}`, will line 1 still run? Explain your answer using the word "parse."
2. **(Q2)** Reason about this before you ever run it: a file has `console.log("a")` on line 1, and on line 2 `console.log("b"` — missing closing paren. When you run it, how many lines print — 2, 1, or 0? Answer, then name which phase failed and what the error category will be.
3. **(Q4)** Someone tells you "JavaScript is an interpreted language, that's why it's slow." Give the honest, up-to-date correction in two sentences — the words "interpret" and "JIT" (or "compile") should both appear.
4. **(Q3)** State what "single-threaded" means in one sentence. Then pose the exact question that fact forces on us — the one Chapter 8 exists to answer.
5. **(Q5)** The keystone. Sort these into two piles — **language** (part of ECMAScript, works in any host) vs **host** (handed to the engine by its surroundings): `Math.max`, `document`, `JSON.parse`, `fetch`, `[].map`, `process`, `setTimeout`, `Object.keys`. Then give me the one-line rule you used to sort them.
