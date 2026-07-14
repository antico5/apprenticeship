# The two homes: browser and Node

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 1: JavaScript & how it runs · reading time ~20–35 min · run every example.*

Last section planted a distinction and named two hosts: the **browser** and **Node**. Now we make them concrete. It's genuinely the same language in both — the same `const`, the same `if`, the same `.map()` — living in two very different neighborhoods, each handing your code a different set of powers. Knowing which neighborhood your code is standing in, at every moment, is a core fullstack skill; getting it wrong is one of the most common beginner tangles ("it works when I run it one way and explodes the other"). This section is a map of the two homes. Part 2 later gives each its own full chapter — here we're just walking the streets.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. It's the same language in both — so what actually *differs* between the browser and Node?
2. What can you do in the browser that Node can't, and what can Node do that the browser can't?
3. How can the very same `.js` file behave differently — or crash — depending on where it runs?
4. Why does the studio, a fullstack shop, deliberately use *both* homes?
5. When you sit down to write code, how do you know which home you're in?

---

## Same language, different neighborhood

> **You'll write `const`, `if`, functions, arrays, `.map()` — and they behave identically in the browser and in Node. So what is actually different?**

The **core is shared**, because both run an engine executing the same ECMAScript — in fact, Chrome and Node run the *literal same engine*, V8 (section 02). Every bit of syntax you learn in Part 1 — variables, operators, functions, objects, classes, async — is **100% portable**: it means the same thing in both homes.

What differs is the **host** and the powers it hands you: the global objects and the APIs sitting in the air around your code. Same language, different surroundings — like the same person, with the same skills, working in two different buildings that stock different tools. The recurring question from section 02 — *language or host?* — is exactly the axis these two homes differ along.

---

## The browser's home: the page

> **What does the browser hand your code that Node never could?**

The browser exists for one purpose: to render a page for a human and let them interact with it. So it hands JavaScript everything about *that page and that person*:

- **`document` and the whole DOM** — the tree you inspected in Layer 3. This is how JS reads and rewrites the page.
- **`window`** — the global object in the browser, and the page's environment (its size, its URL, its history).
- **Events** — clicks, typing, scrolling, submitting — the ways a human touches the page.
- **`fetch`** — asking a server for data without reloading.
- **`localStorage`, `alert`, `prompt`** — small bits of storage and interaction.

Every one of those "…and JavaScript takes over" moments from Layer 3 — the modal opening, the hamburger toggling, live validation turning a field red — is a **browser-host power**: JavaScript reaching into the DOM and reacting to events. None of it is the language; all of it is the browser handing the language a page to drive.

And note what the browser **deliberately withholds**: your filesystem, arbitrary network connections, the ability to launch programs. That's a *safety* decision — a random webpage from a stranger must never be able to read your hard drive or run commands on your machine. The browser is a sandbox on purpose. (The DOM, events, and `fetch` get their real chapter in **Part 2** — here just note the shape of the home.)

---

## Node's home: the machine

> **And Node? If there's no page to render, what's the point — what does it hand your code instead?**

Node took V8 *out* of the browser and dropped it onto the operating system. So instead of a page, it hands JavaScript the **machine** — the very things Layer 1 was all about, now reachable from code:

- **The filesystem** (`fs`) — read and write real files on disk. (Layer 1's `cat`, `ls`, and redirects, but programmatic.)
- **The network, at a low level** — open a port and *be* a server that answers requests.
- **`process`** — the running program's own environment: its command-line arguments, its **environment variables** (your Layer 1 `env` knowledge, now readable from JS), its ability to exit with a status code.
- **The power to run other programs** — spawn commands, like a script orchestrating a shell.

The global object here is **`globalThis`** (a neutral name that works in any host); there is **no `window`, no `document`** — Node has never heard of a page, because there isn't one. This is precisely *why servers are written in Node*: a server's whole job is to read files, talk to databases, and answer network requests — **machine powers, not page powers.** (One line of foreshadowing: later you'll hand-roll a tiny Node HTTP server, feel exactly how tedious the raw version is, and *that ache* is what sets up Next.js in Layer 5 — no framework code here, just the promise that the pain has a purpose.)

---

## The same file, two fates

> **Take one file. Run it in each home. What happens?**

Consider a file whose only line is:

```js
console.log(typeof document);
```

- Run it **in the browser**: it logs `"object"` — `document` exists, it's the page.
- Run it **in Node** (`node file.js`): it logs `"undefined"` — there is no `document`; Node never heard of a page.

And the mirror image — a file that reads a file from disk:

```js
const fs = require("fs");
console.log(fs.readFileSync("notes.txt", "utf8"));
```

- Run it **in Node**: it prints the file's contents. Files are Node's home turf.
- Run it **in the browser**: it fails — there's no `require`, no `fs`, no reaching into your disk.

Same syntax, same engine, same *language* — the **host** decides what's available. This is section 02's rule (language vs host) made physical. Almost every early "it works when I run it as a script but breaks in the page!" is really *"I used a host power that doesn't exist in the home I'm now standing in."* Once you see it that way, the fix is obvious: use the power the *current* home actually provides. (You'll run both of these for real, and watch them diverge, in the next section.)

---

## Why the studio lives in both

> **Why not just pick one home and stay there?**

Because a real product *needs both halves of the wire*:

- The **browser** half is what the user sees and touches — the interface, running on *their* machine.
- The **Node** half is the **server** — running on *your* machine, holding the data, talking to the database, enforcing the rules, and keeping the secrets the browser can never be trusted with (a password check has to happen where the user can't see or tamper with it).

A fullstack developer works *both* sides. And here's the studio's actual bet paying off: because both sides are the **same language**, you carry one skillset across the entire system and can even **share code** between them — the same validation function, the same type describing a "user," running on the server *and* in the browser. That shared-language economy is the whole argument for a JavaScript/TypeScript shop, and it's why this unit teaches the language *first*, then both homes, rather than treating "frontend JS" and "backend JS" as two subjects.

One line of foreshadowing: in Layer 5, **Next.js** deliberately blurs the border — it runs your JavaScript on the server *and* ships some of it to the browser, from a single codebase. But underneath, it's still exactly these two homes, which is precisely why you learn them raw and separate first. When Next hides the seam, you'll know exactly what it's hiding.

---

## Knowing where you are

> **Practically: mid-code, how do you know which home you're standing in?**

Ask **how the code was launched** — the answer is almost always right there:

- Did a `<script>` in an HTML page load it, or did you type it into the **DevTools Console**? → You're in the **browser**. You have `document`; you do *not* have `fs`.
- Did you type `node something.js`, or `node` for the REPL, in a terminal? → You're in **Node**. You have `fs` and `process`; you do *not* have `document`.

It's rarely a mystery — the *way you ran it* picks the home for you. Which is a perfect handoff to the next section, because that's exactly what it's about: the concrete ways to run JavaScript as you learn, each one planting you squarely in one home or the other.

---

## The mental model to keep

> It's **one language in two homes**. The **browser** hosts JavaScript to drive a *page*: `document`, the DOM, events, `window`, `fetch` — but no filesystem, deliberately, for your safety. **Node** hosts the *same* JavaScript to drive a *machine*: files, `process`, low-level networking, servers — but no `document`, because there's no page. The language is identical and portable; only the **host powers** differ, so the same file can thrive in one home and crash in the other. The studio uses both because a product is a browser front *and* a Node back — one language across the whole wire, with code shared between the two. And you always know which home you're in, because it's decided by *how you ran the code.*

---

## Exercises — show me

1. **(Q1)** In one sentence, using the words "language" and "host": what is identical between the two homes, and what differs?
2. **(Q2)** Give me two powers that are **browser-only** and two that are **Node-only**. For each, say *why* that home has it and the other doesn't (hint: pages vs machines, and safety).
3. **(Q3)** Predict the output of the one-line file `console.log(typeof document)` in (a) the browser console and (b) `node`. Write both predictions down now — you'll run them for real next section and check yourself.
4. **(Q5)** I hand you a running piece of JavaScript and ask "which home is this in?" List the two questions you'd ask to figure it out without seeing any `document`- or `fs`-specific code.
5. **(Q4)** In your own words, give the *business* reason the studio wants both homes in one language — the version you'd say out loud to a fellow apprentice over coffee, not a textbook definition.
