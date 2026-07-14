# What Node is — JavaScript, off the page and onto the machine

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 4: JavaScript in Node · reading time ~20–35 min · run every example.*

For all of Part 2 so far, JavaScript has lived inside a web page. It could reach the DOM, listen for clicks, and `fetch` from servers — because the *browser* handed it those powers. But there's a quiet fact we've been leaning on since Part 1 and never named: every time an exercise said "run it with `node`," you started JavaScript with **no browser anywhere in sight**. No page, no tab, no DOM — just a program, running on your machine, printing to your terminal.

So what *is* `node`? What runs your JavaScript when there's no browser to do it? That's this whole section — and the answer reaches all the way back down to Layer 1.

---

## Questions you'll be able to answer

1. What is Node, concretely — what's the difference between the *engine* and the *runtime*?
2. The browser gave JavaScript the DOM and `window`. What does Node give it instead — and what does it take away?
3. People say "Node is JavaScript on the server, on the OS." In Layer 1 terms, what *is* a running Node program?
4. Where does Node actually fit in real work — and why is the studio's whole backend written in it?

---

## JavaScript can't run itself

> **A `.js` file is just text — like every source file since Layer 1. Something has to read it and *do* what it says. What?**

JavaScript is not magic; it's text that needs a program to execute it. That program is a **JavaScript engine**. In the browser the engine is built in — Chrome's is called **V8**, Firefox has its own — and it does one job: parse your JavaScript and run it. Add numbers, loop, build objects, call functions: pure computation.

But an engine, on its own, is sealed in a box. It can compute, and *nothing else*. It cannot open a file, listen on a network port, or read the clock — because none of those are part of the JavaScript language. They're services the surrounding **host** has to provide. In the browser, the host is the browser, and the services it offers are the DOM, `fetch`, `localStorage`, and the rest. The engine runs the language; the host lends it powers.

## Engine + runtime = Node

> **If the browser is one host for the engine, what's the other one — the one with no page?**

**Node is the other host.** Concretely:

> **Node = V8 (the exact same engine Chrome uses) + a *runtime*: a layer wrapped around V8 that hands your JavaScript the *machine's* real capabilities — the filesystem, the network, processes, timers, the environment.**

That's the whole definition. V8 executes the language; the runtime is everything *around* V8 that lets the language touch the world. When someone says "Node is a JavaScript runtime," they mean precisely this: a program that embeds V8 to run your code and surrounds it with doors to the operating system.

Notice the symmetry with the browser. Same engine (V8, in Chrome's case). Different host. Different powers. In the browser, JavaScript's doors open onto a *web page*. In Node, they open onto the *machine*. Same language, different house.

## What's gone, and what's there instead

> **The browser gave you `document`, `window`, `alert`, the DOM. In Node, where did they all go?**

They were never JavaScript. They were the *browser's* offerings, built for driving a page — and Node has no page, so it has none of them. Prove it to yourself. Start Node with no file to get an interactive prompt, and type:

```
node
> typeof window       // 'undefined'
> typeof document     // 'undefined'
```

No error — Node simply never defined them. There is no `window` because there is no window. In their place, Node gives you the globals that make sense off the page:

```
> typeof global       // 'object'  — Node's global object (the browser's was `window`)
> typeof process      // 'object'  — the running program itself
> typeof globalThis   // 'object'  — the portable name for "the global object", works in BOTH homes
```

`global` is Node's answer to the browser's `window` — the top-level object where global things hang. `globalThis` is the *standard* name that means "whatever the global object is in this environment"; reach for it when you want code that runs in either home. And `process` — the object that represents *this running program* — is important enough that the entire next section is about it.

And notice what *didn't* change: `const`, arrays, `.map`, objects, classes, Promises, `async`/`await`, modules — the entire language you learned in Part 1 — behaves identically here, because underneath it's V8, the same engine. Only the *host powers* differ (a page in the browser, the machine in Node). That's why moving from browser to Node feels like walking into another room, not emigrating to another country: same furniture, different view out the window.

## A Node program is a process (hello again, Layer 1)

This is the sentence to carry out of here:

> **Running `node script.js` starts a *process* — the exact same kind of thing Layer 1 taught you `ls` was.**

Walk the chain, all of it Layer 1. You type `node app.js`. The shell finds `node` by searching your `PATH`. It starts `node` as a **child process** of the shell, handing it your file as an argument. From the operating system's point of view, there is nothing exotic about the result: it has a **PID**, it appears in `htop`, it holds memory and CPU like any other process, it **inherits the environment** from the shell that launched it, it returns an **exit code** when it finishes, and you can end it with `Ctrl+C` or `kill`.

"A web server is just a program" (Layer 3) and "a program is a process" (Layer 1) were always pointing at *this*. Node is simply how you write those programs in JavaScript. See it directly:

```
// alive.mjs
console.log('my PID is', process.pid)   // the OS process id — go find it in htop
setInterval(() => {}, 1000)             // do nothing forever, just to stay alive
```

Run `node alive.mjs`; it prints a number and then sits there (a foreground process — Layer 1). Open a second terminal, run `htop` or `ps`, and there it is: a `node` process, yours, at that PID, killable like anything else. Node didn't invent a new universe. It put your JavaScript into the one Layer 1 already showed you.

## Two ways to run JavaScript in Node

- **A file:** `node script.mjs` — runs top to bottom, then the process exits. This is how you'll run everything real.
- **The REPL:** `node` with no file → an interactive prompt (a **R**ead–**E**val–**P**rint **L**oop), the Node cousin of the browser console. Perfect for trying one line. Leave with `.exit` or `Ctrl+D`.

One note on that `.mjs` extension, because you'll see it all chapter. We save scripts as `.mjs` so the `import`/`export` you learned in Part 1 work in Node with **zero setup**. (Node's older default treats a plain `.js` as a different, pre-modules format; real projects flip one switch — `"type": "module"` in `package.json` — and then use plain `.js` everywhere. You'll set that up for real in Layer 5. For now, `.mjs` keeps every example runnable with no ceremony.)

## Is Node the only option? (an honest aside)

Not anymore — and it's worth knowing the landscape so you're not caught off guard. In the last few years two newer runtimes appeared: **Deno** and **Bun**, both also built to run JavaScript and TypeScript directly on the machine, each promising to fix something they felt Node got wrong. You'll see them named in blog posts and the occasional job listing. But Node remains the industry **default** by a wide margin: it's the most battle-tested, carries the deepest ecosystem, and — the fact that settles it for the studio — it's what **Next.js runs on**. Learn Node and you're learning the runtime beneath the studio's actual stack; the core concepts (a process, `process.env`, `fs`, an HTTP server) then carry over to the newcomers almost unchanged anyway. So: know the alternatives exist, and learn Node.

## Where Node fits — and why the studio runs on it

Node shows up in three shapes of work:

- **Servers and backends.** The big one. A Node process listens for HTTP requests and answers them — you'll build exactly that, by hand, in this chapter's last section. This is where an app's data, authentication, and business logic live.
- **Tools.** The entire modern frontend toolchain *is* Node programs: the bundler that packages your code, the linter, the test runner, and `npm` itself. Every `npm install` you ran in Part 1 was you running a Node program.
- **Scripts.** One-off automation — rename five hundred files, call an API and dump the result, seed a database. The quiet glue of real work.

Why the studio's backend is Node in particular comes down to one phrase: **one language for the whole stack.** The front end is TypeScript (React, then Next). With Node, the back end is *the same TypeScript* — the same types, the same tooling, the same mental model, and even shared code between the two ends. A junior who knows the language knows both halves of the product. Layer on the largest package ecosystem in existence (npm) and the fact that Next.js — the studio's framework — is itself a Node program, and the choice makes itself. You are not learning Node as trivia; you're learning the ground your backend will stand on.

---

## The mental model to keep

> **Node is V8 — the very same JavaScript engine as the browser — wrapped in a *runtime* that hands the language the *machine* (files, network, processes, environment) instead of a *web page*. Same language, different house. And in this house, a running program is nothing more exotic than a Layer 1 process: a PID in `htop`, an inheritor of the environment, an exit code on the way out. Everything else in this chapter is just Node handing your JavaScript one more door to the OS.**

---

## Exercises — show me

Run each with `node`. Each maps to a question above.

1. **(Q1)** Show me `node --version`. Then save `console.log('hello from node', process.version)` as `hello.mjs`, run it with `node hello.mjs`, and paste the output. In one sentence: what did `node` actually do with your file?
2. **(Q1)** Start the REPL (`node`, no arguments). Do a little math, make an array, call `.map` on it — then leave with `.exit`. Tell me one way this is like the browser console and one way it's different.
3. **(Q2)** In the REPL, print `typeof window`, `typeof document`, `typeof global`, and `typeof process`. Point out which two come back `'undefined'` and explain *why* they're missing in Node specifically.
4. **(Q3)** Save the `alive.mjs` script above (prints `process.pid`, then stays alive). Run it, find the `node` process in `htop` or with `ps`, show me its line, then stop it with `Ctrl+C`. Confirm the PID in `htop` matches the one the script printed.
5. **(Q4)** In your own words, two sentences max: what's the difference between the *engine* and the *runtime*, and why does "one language across the whole stack" matter for a small studio?
