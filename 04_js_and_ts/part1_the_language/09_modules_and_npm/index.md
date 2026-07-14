# Chapter 9 — Modules & npm

Chapter 9 of [Layer 4 — JavaScript & TypeScript · Part 1: The Language](../index.md). The final chapter of Part 1, and the one that stops your programs from living in a single file. Two ideas, tightly linked: **modules** (splitting your *own* code across files that stay sealed from one another) and **npm** (pulling in *other people's* code from a shared registry). Both are about the same thing — code in separate files, wired together on purpose.

This is also the chapter that **collects a debt from the very bottom of the tower.** In [Layer 1 — Packages & package managers](../../../01_machine_and_os/sections/09_packages.md) you learned `apt`: a curated source, automatic dependency resolution, clean install/update/remove — and you were promised, in as many words, that `npm install` would turn out to be *"an old friend wearing new clothes, not a new mystery to decode."* Section 3 makes good on that promise, point for point.

Frameworks, bundlers, and dev servers are **not** taught here — they're Layer 5. This chapter builds the plain-JavaScript floor they all stand on: by the end you'll have a real, correctly-structured Node project that installs a dependency and runs through `npm` scripts — the exact skeleton every Layer 5 tool will later drop you into, except you'll know every file in it because you made them.

## Sections

1. [ES modules](./sections/01_es_modules.md) — splitting code across files with `export`/`import`, named vs default, module scope (the end of global variables), and how a file becomes a module in Node and the browser.
2. [CommonJS awareness](./sections/02_commonjs_awareness.md) — `require`/`module.exports`, the older Node system you'll *read* everywhere; how it differs from ESM, the one honest interop rule, and why the studio writes ESM but you must read CJS.
3. [npm & `package.json`](./sections/03_npm_and_package_json.md) — the manifest, `npm install`, `node_modules`, the lockfile, semantic versioning, and `npx` — with the explicit Layer 1 payoff: **npm is `apt` for code.**
4. [Using a dependency & scripts](./sections/04_using_a_dependency_and_scripts.md) — `npm init` a real project, install and actually *use* a library, write and run `npm` scripts, a sane project layout, and a one-line look ahead at Layer 5.
