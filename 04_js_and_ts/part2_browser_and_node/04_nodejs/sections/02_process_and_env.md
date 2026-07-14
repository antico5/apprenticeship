# `process` and the environment — the Layer 1 promise, paid

*Part of Layer 4 — JavaScript & TypeScript · Part 2: The Browser & Node · Chapter 4: JavaScript in Node · reading time ~20–35 min · run every example.*

Back in Layer 1 you learned the **environment** — that bag of `NAME=value` notes every process carries and passes down to its children. And there, in plain sight, was a promise: *"when you build real applications, you won't hardcode database passwords; you'll put them in environment variables, and the app reads them at runtime in Node as `process.env.SOMETHING`."*

That promise comes due right now. `process` is the object where your running JavaScript meets the operating system it lives on — and its `env` is the Layer 1 environment, reachable at last from *inside* the program.

---

## Questions you'll be able to answer

1. Your program was started from the shell, maybe with arguments typed after its name. How does it read what you typed?
2. Layer 1 promised config and secrets arrive through **environment variables**. How does a Node program actually read them?
3. How does a program tell the shell it succeeded or failed — the exit code?
4. How do you read input piped in on **stdin** and write to **stdout**, the way every Unix tool does?

---

## `process`: the bridge to the running program

There's one global object, `process`, that represents *this run* of your program. Everything the OS knows about it — the arguments it was launched with, the environment it inherited, its PID, how to end it, its streams of input and output — hangs off `process`. It isn't imported; it's simply always there (a Node global, the way `window` was always there in the browser).

Think of `process` as your program both looking in a mirror and out a window. It's what the program *is* (its PID, its arguments) and how it *talks to the OS around it* (its environment, its exit code, its streams). Four of its properties carry this whole section.

## `process.argv` — what you were called with

> **You ran `node greet.mjs Ana`. Inside the program, how do you get hold of `"Ana"`?**

Layer 1 framed exactly this need — *how do I pass parameters into a program?* — and answered it from the shell's side: type arguments after the command. Here's the program's side. `process.argv` is an array of the command-line arguments:

```
// argv.mjs
console.log(process.argv)
```

```
node argv.mjs Ana 30
// [ '/usr/.../bin/node', '/home/myUser/argv.mjs', 'Ana', '30' ]
```

Two things to burn in. First, index `0` is the path to `node` itself and index `1` is the path to your script — so *your* arguments start at index `2`. Second, everything in `argv` is a **string**, because it came from the shell as text:

```
const name = process.argv[2]          // 'Ana'
const age  = Number(process.argv[3])  // 30  — argv is always strings; convert if you want a number
```

Real command-line tools parse flags like `--name=Ana` too, and there are npm libraries for that — but every one of them is built on this raw array, and the raw array is all you need today.

## `process.env` — the Layer 1 promise, paid

> **Config and secrets, Layer 1 said, come from the environment. How do you actually read them here?**

`process.env` is an object holding every environment variable your process inherited — the *exact* bag you met at the shell with `printenv`. Read one by name:

```
console.log(process.env.HOME)   // /home/myUser   — the same value `echo $HOME` printed
console.log(process.env.PATH)   // the PATH you learned to search in Layer 1
```

Now the part that underpins every app you'll ever build. You set a variable in the shell; your program reads it:

```
// show-config.mjs
console.log('greeting is:', process.env.GREETING)
```

```
node show-config.mjs                  // greeting is: undefined
GREETING=hola node show-config.mjs    // greeting is: hola
```

That second line *is* the Layer 1 lesson, made concrete: a value placed into the environment, inherited by the child process (your Node program), read back by name. Typing `export GREETING=hola` in your shell first would do the same for every program you launch afterward — the `export`-and-inherit mechanic you proved to yourself at the bottom of the tower.

This is how real applications receive their configuration and their secrets:

```
// A database URL — NEVER hardcode this; read it from the environment.
const dbUrl = process.env.DATABASE_URL
if (!dbUrl) {
  console.error('DATABASE_URL is not set')
  process.exit(1)                 // refuse to run half-configured (exit codes: next section)
}
// ...connect using dbUrl
```

The password is not in your source code — where it would leak into git history and every screen-share. It's in the environment: different in development and production, injected from outside, invisible to the repository. (This is exactly why a project's `.env` file is listed in `.gitignore` — so the secrets never get committed in the first place.) In Layer 5 you'll keep these values in a `.env` file locally and set them in Vercel's dashboard for production — but it is all *this*, the shell concept from the bottom of the tower, now feeding your program. Layer 1 said this ladder "reaches all the way to production." You're standing on the rung where it connects.

## `process.exit` and exit codes — the number you hand back

> **When a program ends, the shell learns whether it *worked*. Where does that verdict come from?**

Every process returns a small integer when it finishes: its **exit code**. By universal convention, `0` means success and any non-zero number means "something went wrong." Your shell keeps the last one in `$?`:

```
node argv.mjs Ana ; echo $?   // ...  then:  0   (ran fine)
```

A Node program exits `0` automatically if it reaches the end with no uncaught error. To stop early and *report failure*, call `process.exit(code)`:

```
// greet.mjs
const name = process.argv[2]
if (!name) {
  console.error('usage: node greet.mjs <name>')
  process.exit(1)                  // non-zero: I did not succeed
}
console.log(`hello, ${name}`)      // only reached with a name; the process then exits 0
```

```
node greet.mjs        // usage: node greet.mjs <name>
echo $?               // 1
node greet.mjs Ana    // hello, Ana
echo $?               // 0
```

This is not decoration. Exit codes are how programs judge one another. Shell scripts branch on them. An `&&` chain stops the instant one command returns non-zero. And — the one you'll meet constantly — a CI pipeline decides "the build passed" or "the build failed" purely on exit codes: a test runner that finds a failing test *exits non-zero*, and that number is literally what turns the check red. You'll feel this the first time a pull request of yours goes red on a failing test — the runner exited `1`, and the whole pipeline is just reading that one number. A well-behaved program tells the truth in its exit code.

### A few more things `process` knows

`argv`, `env`, `exit`, and the streams are the four you'll touch daily, but `process` carries more of the same OS context — and now you can almost guess what each is:

```
console.log(process.pid)        // the PID you hunted down in htop last section
console.log(process.platform)   // 'linux'  ('darwin' on macOS, 'win32' on Windows)
console.log(process.version)    // 'v22.x.x' — which Node is running this
console.log(process.cwd())      // the directory you RAN the program from (not where the script lives)
```

You won't reach for these every day, but when you need "which machine am I on?" or "where was I launched from?", `process` already knows — because it *is* the running process, and the OS told it all of this at startup. That last one, `process.cwd()`, hides a trap you'll meet in the next section: it's your shell's current directory, which is often *not* where your script file sits.

## stdin and stdout — the pipes in and out

> **Layer 1 taught pipes: one tool's output feeding the next (`cmd1 | cmd2`). Where are a Node program's mouth and ears?**

Every process has three standard streams, and you met all three at the shell: **stdout** (normal output), **stderr** (error output), and **stdin** (input). Node exposes them on `process`.

You've been writing to stdout all along — `console.log` is a friendly wrapper over `process.stdout.write`:

```
process.stdout.write('no newline added\n')   // the raw version; console.log adds the \n for you
console.error('this goes to STDERR, not stdout')
```

Why two output streams? So results and diagnostics stay separate. Run `node app.mjs > out.txt` and stdout is redirected into the file while errors *still* print to your screen — because they went to stderr. That separation, straight from Layer 1, is the entire reason `console.error` exists as its own thing: it's your program talking on the error channel.

Reading stdin lets your program become a **filter** — a link in a Layer 1 pipe:

```
// upper.mjs — read all of stdin, upper-case it, write it back out
let input = ''
process.stdin.on('data', chunk => { input += chunk })   // input arrives in chunks (a stream)
process.stdin.on('end', () => {                          // 'end' fires once input is exhausted
  process.stdout.write(input.toUpperCase())
})
```

```
echo 'hello node' | node upper.mjs
// HELLO NODE
```

You just built a Unix filter in JavaScript — a program that reads its input, transforms it, and writes its output, ready to sit in the middle of a pipe. Note the shape: `.on('data', ...)` then `.on('end', ...)`. That's the **stream** pattern — data arriving in pieces over time rather than all at once — and it's the *same* shape you'll use to read an incoming request body in this chapter's last section. File it away.

## Put it together — a tiny CLI

Every idea in this section fits in one small tool:

```
// greet-cli.mjs
const name = process.argv[2]                          // argument in
if (!name) {
  console.error('usage: node greet-cli.mjs <name>')   // diagnostics on stderr
  process.exit(1)                                      // honest failure code out
}
const greeting = process.env.GREETING ?? 'hello'      // config from the environment, with a default
console.log(`${greeting}, ${name}!`)                  // result on stdout
```

```
node greet-cli.mjs Ana                  // hello, Ana!
GREETING=hola node greet-cli.mjs Ana    // hola, Ana!
node greet-cli.mjs ; echo $?            // usage: ...   /   1
```

Forty seconds of code, and every Layer 1 shell concept is in it: arguments in, environment for config, an honest exit code out, the right channels for results and errors. That's a real command-line program.

---

## The mental model to keep

> **`process` is your program's handle on the OS process it *is*. `argv` is what you were called with; `env` is the configuration the environment handed down (secrets included — the Layer 1 promise, finally paid); the exit code is the one number you hand back to say "worked" or "didn't"; and stdin/stdout/stderr are the Layer 1 pipes, now reachable from inside the program. None of this is new OS behavior — it's the shell you already know, seen from the other side.**

---

## Exercises — show me

Run each with `node`. Each maps to a question above.

1. **(Q1)** Write `greet.mjs` that reads `process.argv[2]` and prints `hello, <name>`. Show `node greet.mjs Ana` working. Then run it with no argument and show me how your program handles the missing value.
2. **(Q2)** Print `process.env.HOME` from a script and confirm it matches `echo $HOME` in the shell. Then run `GREETING=hola node yourscript.mjs`, where the script prints `process.env.GREETING`, and explain — in terms of Layer 1's `export` and inheritance — *why* the value arrived.
3. **(Q3)** Make `greet.mjs` call `process.exit(1)` when the name is missing. Run it both ways — with and without a name — and after each run show me `echo $?`. Tell me what each code means and name one place a non-zero exit code actually changes what happens.
4. **(Q4)** Write `upper.mjs` that reads stdin and writes it back upper-cased. Prove it with `echo 'hello node' | node upper.mjs`. Then tell me which stream `console.log` writes to, and why `console.error` deliberately uses a different one.
