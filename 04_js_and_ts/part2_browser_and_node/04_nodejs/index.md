# Chapter 4 — JavaScript in Node

Part of [Part 2 — JavaScript in the Browser & Node](../index.md). For three chapters JavaScript lived inside a web page, powered by the browser. This chapter takes it out of the page and drops it onto the machine — where it runs as an ordinary OS process (Layer 1), reads the environment for its config and secrets (the Layer 1 env-vars promise, finally paid), touches the filesystem the browser kept locked, and at last *becomes a web server you write by hand* — the literal payoff of Layer 3's "a server is just a program that returns responses." By the end you'll have built the raw HTTP + JSON backend that Layer 5's Next.js route handlers will later hand you for free — so when that relief arrives, it won't be magic.

## Sections

1. [What Node is](./sections/01_what_node_is.md) — Node = V8 (the browser's own engine) + a runtime that hands JavaScript the machine; no DOM or `window`, but `global`/`process` and real access to the OS; a running Node program is just a Layer 1 process — and why the studio's backend is built on it.
2. [`process` and the environment](./sections/02_process_and_env.md) — `process.argv` (command-line arguments), `process.env` (**environment variables** — the explicit Layer 1 payoff for config and secrets), `process.exit` and exit codes, and reading stdin / writing stdout; you build a tiny CLI.
3. [The filesystem](./sections/03_filesystem.md) — the `fs` module: reading and writing files (async/promises vs sync), building paths safely with `path`, and JSON files as your first humble database; the point being that Node can touch the disk the browser could not.
4. [A web server, by hand](./sections/04_http_server.md) — build a tiny HTTP + JSON server with the `http` module: `createServer`, route by method + URL, set status and `Content-Type`, return JSON; test it with `curl` and `fetch`; the payoff of "a server is a program," and an explicit foreshadow of the Next route handlers that replace it all in Layer 5.
