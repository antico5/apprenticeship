# Chapter 1 — JavaScript & how it runs

Chapter 1 of [Part 1 — The Language](../index.md). Before we write real programs, we install the frame everything else hangs on: *what* JavaScript is, *how* a machine turns your text file into behavior, the *two homes* the same language lives in, the *four ways* you'll run code while learning, and the *ground rules* of syntax and error-reading that every later line depends on.

This is the chapter that pays off every "…and that's where JavaScript takes over" note left through the [HTML & CSS unit](../../../03_html_and_css/index.md) — but it earns it slowly. No framework code, no clever tricks: just a clear, honest map of the machine so that nothing above it is ever magic. Read in order; each section sets up the next.

## Sections

1. [What JavaScript is](./sections/01_what_javascript_is.md) — the behavior layer on top of HTML/CSS, a short honest history (Netscape → ECMAScript → servers), and why a fullstack developer builds a career on one language in many hosts.
2. [How your code actually runs](./sections/02_how_code_runs.md) — the engine (V8), parse → execute, single-threaded, interpret-then-JIT, and the keystone idea: the language has no input/output of its own — the host provides it.
3. [The two homes: browser and Node](./sections/03_the_two_homes.md) — same language, different surroundings: the DOM lives only in the browser, the filesystem only in Node, and the studio needs both.
4. [Four ways to run code](./sections/04_running_code.md) — browser console, the Node REPL, a script file (`node file.js`), and a `<script>` in HTML: what each is best for, and your first "hello" from all four.
5. [Ground rules: syntax, comments, and reading errors](./sections/05_ground_rules.md) — statements vs expressions, semicolons & ASI, comments, strict mode (and why modules are always strict), and how to read an error message like a map.
