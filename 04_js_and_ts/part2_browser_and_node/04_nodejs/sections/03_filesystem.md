# The filesystem — the door the browser kept locked

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 4: JavaScript in Node · reading time ~20–35 min · run every example.*

Through every browser chapter, one thing was flatly impossible: reading a file off your disk. JavaScript in a page is sandboxed — it can't rummage through your machine, and thank goodness, or every website you visited would read your documents. Node stands on the *other side* of that wall. It's a process on the OS (Layer 1), so it can do what any process you run can do: open, read, and write the one big tree of files you mapped at the very bottom of the tower.

The `fs` module is that power, handed to JavaScript. This section is where "Node can touch the machine" stops being a slogan and becomes files appearing on your disk.

---

## Questions you'll be able to answer

1. The browser could never read a file off the disk. Why *can* Node — and which module gives it the power?
2. Reading a file takes real time. How do you do it without freezing the program (async/promises) — and when is the blunt, blocking version fine?
3. Directory separators and filenames are fiddly and differ across machines. How do you build paths safely with `path`?
4. Config and data so often live in JSON files. How do you read one into an object and write an object back out?

---

## Why Node can, and the browser couldn't

Layer 1 handed you the whole tree — `/home/myUser`, owners, groups, read/write/execute. A browser page deliberately can't reach any of it; it runs in a sandbox with no filesystem at all. Node has no such sandbox: your `node` process runs **as you**, with exactly your permissions (Layer 1 again — it can touch what your user can touch, and nothing your user can't). So reading a file in Node isn't a special superpower; it's the ordinary power every program you launch already has. The built-in module that exposes it is called **`fs`** (filesystem).

One setup note before the first `import`. To use the `import` syntax from Part 1, make a folder for this chapter's scripts and save them with the `.mjs` extension — that's this chapter's convention, and it needs no configuration. (Real projects instead add `"type": "module"` to `package.json` once and use plain `.js`; you'll do that for real in Layer 5. Either way, `import` works.)

## Reading and writing, the async way

The modern, promise-based filesystem API lives at `node:fs/promises`. That `node:` prefix says "this is a *built-in* module, not an npm package you installed" — explicit and unmistakable. It hands you `async` functions, so everything you learned about Promises and `await` in Part 1 applies straight away:

```
// read.mjs
import { readFile } from 'node:fs/promises'

const text = await readFile('notes.txt', 'utf8')   // 'utf8' → give me a string, not raw bytes
console.log(text)
```

Two things to notice. First, `await` works at the top level of a `.mjs` module — no wrapping `async function` needed. Second, that `'utf8'`: without it, `readFile` hands you a **Buffer** — Node's raw bytes — because a file is fundamentally bytes, and Node won't *assume* they're text. Pass the encoding and you get a clean string back. (Layer 1's "everything is a file, and a file is bytes" surfacing right here in JavaScript.)

Writing is symmetric:

```
// write.mjs
import { writeFile } from 'node:fs/promises'

await writeFile('greeting.txt', 'hello from node\n')   // creates the file, or OVERWRITES it
console.log('wrote greeting.txt')
```

`writeFile` creates the file if it's missing and *replaces* it whole if it already exists. Now drop to the shell and `cat greeting.txt` — there's your file, on the real disk, written by JavaScript. That single fact is the entire point of this section: the browser could never do that, and Node just did.

## Async vs sync — and why the default is async

Every `fs` function has a blocking twin — `readFileSync`, `writeFileSync` — that returns the value directly instead of a promise:

```
import { readFileSync } from 'node:fs'
const text = readFileSync('notes.txt', 'utf8')   // no await — but it FREEZES the process while it waits
```

Tempting, because it's simpler: no `await`, no promise. So why not always use it? Remember the event loop from the async chapter: a Node process runs your JavaScript on a *single* thread. While `readFileSync` waits for the disk, that one thread does **nothing else** — the whole program is frozen mid-line.

In a throwaway script that reads one file and exits, nobody cares; sync is fine, and honestly a little tidier. But in a **server** (the next section), one process is juggling many requests at once. A single `readFileSync` there freezes *every* request until the disk answers — you've stalled everyone to serve one person. That's the rule, and the reason for it:

> **Async by default; reach for the sync version only in scripts and startup code, where blocking harms no one.**

The promise API isn't ceremony. It's what lets one process keep serving many.

## `path` — never glue paths by hand

> **You need `./data/notes.txt`. Why not just write `'./data/' + name` and move on?**

Because gluing paths by hand is a swamp. Is the separator `/` or `\`? Did you accidentally double a slash, or drop one? Is there a stray `..` that should be resolved away? The built-in **`path`** module handles every bit of that correctly:

```
import path from 'node:path'

const p = path.join('data', 'sub', 'notes.txt')   // 'data/sub/notes.txt' — right separators, tidied
console.log(path.basename(p))   // 'notes.txt'   — just the filename
console.log(path.extname(p))    // '.txt'         — just the extension
```

`path.join` stitches segments together with the correct separator for the machine and cleans up the result. The other daily need is *"where is this script?"* — because a bare relative path like `'notes.txt'` is resolved against **wherever you ran `node` from**, not where the script file lives, and that mismatch bites constantly. In an ES module, the script's own directory is `import.meta.dirname`:

```
const dataFile = path.join(import.meta.dirname, 'data', 'notes.txt')
// an absolute path anchored to the SCRIPT, no matter which directory you ran node from
```

(That's the modern ESM replacement for the old `__dirname` you'll see in tutorials — same idea.) Rule of thumb: build every path with `path.join`, and anchor file locations to `import.meta.dirname`, not to your shell's current directory.

## JSON files — your first, humble database

Here's the pattern you'll reach for most: a `.json` file holding structured data. Reading it is *read-then-parse*; writing it is *stringify-then-write*. Both halves are Part 1 skills (`JSON.parse`, `JSON.stringify`) bolted onto `fs`:

```
import { readFile, writeFile } from 'node:fs/promises'

// read a JSON file into a real object
const raw = await readFile('data.json', 'utf8')
const data = JSON.parse(raw)          // string → object
console.log(data.count)

// write an object back out, human-readable
await writeFile('data.json', JSON.stringify(data, null, 2))   // 2 = indent with 2 spaces
```

The `null, 2` arguments on `stringify` pretty-print the JSON with two-space indentation, so the file is readable when you `cat` it. Put both halves together into the classic **read-modify-write** — a counter that survives between runs of the program:

```
// counter.mjs — increment a number stored on disk
import { readFile, writeFile } from 'node:fs/promises'
import path from 'node:path'

const file = path.join(import.meta.dirname, 'counter.json')

let data
try {
  data = JSON.parse(await readFile(file, 'utf8'))
} catch {
  data = { count: 0 }                 // file doesn't exist yet — start fresh
}

data.count += 1
await writeFile(file, JSON.stringify(data, null, 2))
console.log('count is now', data.count)
```

Run it three times and watch `counter.json` climb: `1`, `2`, `3`. You just built **persistence** — state that outlives the process — with nothing but `fs` and `JSON`. Notice the `try/catch` (straight from the errors chapter): on the very first run there's no file, `readFile` throws an `ENOENT` error (**E**rror, **NO ENT**ry — "no such file"), and you catch it to start from zero. Real code always handles the missing-file case.

This is a genuine technique — plenty of small tools store their config and state in JSON files exactly like this. It is also, on purpose, *painful the moment it grows*: two runs at once can clobber each other, you can't query it, and you rewrite the entire file on every change. Feel that ceiling now. It's the pain that will make a real database (Postgres, Layer 5) arrive as relief rather than as one more thing to memorize.

## More of `fs` you'll reach for

Single files are the bulk of the work, but a few more `fs` functions round out the toolkit — and each is a Layer 1 shell command you already know, now callable from JavaScript:

```
import { mkdir, readdir, appendFile, rm } from 'node:fs/promises'

await mkdir('data', { recursive: true })    // like `mkdir -p` — make it, don't error if it exists
const names = await readdir('data')          // like `ls` — an ARRAY of the entries in a directory
await appendFile('log.txt', 'one more line\n')  // like `>>` — add to the file instead of replacing
await rm('data/old.json')                    // like `rm` — delete a file
```

`readdir` is `ls` handing you a real array you can `.map` and `.filter` over — pair it with `readFile` in a loop and you can process every file in a folder. `mkdir` with `{ recursive: true }` is the `-p` flag from the shell: make the whole path, and don't complain if it already exists. And `appendFile` is Layer 1's `>>` to `writeFile`'s `>` — grow a file line by line instead of overwriting it.

One idiom worth adopting now: to find out whether a file exists, the *right* move is usually **not** a separate "does it exist?" check — it's to just attempt the read or write and `catch` the failure, exactly as the counter did. Between checking and acting, the answer could change; so you attempt, and handle `ENOENT`. "Ask forgiveness, not permission" is the standard posture for filesystem code.

---

## The mental model to keep

> **Node can touch the filesystem because it's just a process on the OS — the same tree, the same owner-and-permission rules from Layer 1, now reachable from JavaScript through `fs`. Default to the async/promises API so you never freeze the one process; build every path with `path.join` (anchored to `import.meta.dirname`, never string-glued); and treat JSON files as your first, humble database — persistence you can hold in your hand — right up until Layer 5 hands you a real one.**

---

## Exercises — show me

Run each with `node`. Each maps to a question above.

1. **(Q1, Q2)** Write a script that `writeFile`s `hello from myUser` into `out.txt`, then `readFile`s it back and prints it. Drop to the shell and `cat out.txt` to confirm it's really on disk. In one sentence: why can Node do this when a browser page cannot?
2. **(Q3)** Using `path.join` and `import.meta.dirname`, build and print an absolute path to `./data/notes.txt` sitting next to your script. Then show what plain string concatenation (`'./data/' + 'notes.txt'`) gives you instead, and name one thing `path.join` protects you from.
3. **(Q2)** Read the same file twice — once with `readFile` (with `await`) and once with `readFileSync` — and print both results. Then explain, in terms of the event loop, why the sync version would be a bad idea inside a server.
4. **(Q4)** Build the `counter.mjs` script above. Run it three times, then `cat counter.json` to prove the number persisted across runs. Delete the file and run it once more to show your missing-file `try/catch` handles a fresh start cleanly.
