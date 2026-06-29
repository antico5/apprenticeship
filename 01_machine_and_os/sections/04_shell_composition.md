# The shell — small tools, composed

*Part of Layer 1 — Machine & OS · reading time ~30–45 min · keep a terminal open and run every example as you go.*

You've been typing commands like `ls` and `cd`. But *what* are you typing them *into*, and why do commands like `ls`, `grep`, and `wc` feel so… small? Each one seems to do almost nothing on its own.

That smallness is the whole point — and this section is where it pays off. You're about to learn the single most powerful idea in the Unix world: tiny tools that each do one thing, snapped together into pipelines that do almost anything. This is the "workshop" from the very first lesson, finally in your hands.

---

## Questions you'll be able to answer

1. What is a **shell**, and how is it different from the terminal window it runs in?
2. What three **streams** does (almost) every program have, and what is each one for?
3. By default, where does a program read its input from, and where do its normal output and its errors go?
4. How do you **save** a command's output to a file instead of the screen — and how do you *append* vs *overwrite*?
5. How do you capture (or hide) a program's **error messages** separately from its normal output?
6. What does a **pipe** (`|`) do, and how is it different from redirecting to a file?
7. Why does Unix prefer **many small tools** over one big program — and what makes that powerful?

---

## What is a shell?

> **You open a terminal and start typing. What's actually reading what you type?**

Two things are easy to confuse, so let's separate them:

- The **terminal** is the *window* — the application that shows text and passes your keystrokes along. It's just a screen and a keyboard, basically.
- The **shell** is the *program running inside it* that actually reads your commands, runs them, and shows you the result. On Ubuntu that shell is usually **bash**.

So when you type `ls` and hit Enter, the terminal hands those keystrokes to **bash**, bash figures out what you meant, finds and runs the `ls` program, and shows you what it produced. The little prompt waiting for you (something like `myUser@machine:~$`) is bash saying "I'm ready for your next command."

You can ask which shell you're in:

```
echo $SHELL        # e.g. /bin/bash
```

The shell is your primary instrument as an engineer. The better you speak it, the faster everything above it becomes.

---

## Three streams every program has

Here's the idea that makes everything else click:

> **When a program produces a result, where does that text actually *go*? And when it fails, why does the error still appear even if you thought you'd sent the output elsewhere?**

Almost every command-line program is connected to **three streams** of text:

| Stream | Name | Number | Default | Purpose |
|---|---|---|---|---|
| Input | **stdin** | 0 | your keyboard | where the program *reads* from |
| Output | **stdout** | 1 | your screen | where it writes its *normal results* |
| Errors | **stderr** | 2 | your screen | where it writes *error messages* |

A program **reads** from standard input (stdin), writes its **results** to standard output (stdout), and writes its **errors** to a *separate* channel, standard error (stderr). By default, stdin is your keyboard and both stdout and stderr show up on your screen — which is why output and errors normally appear together.

The cleanest way to hold this in your head — and a preview of the programming you'll do later:

> **A command-line program is like a function: it takes input (stdin) and returns output (stdout), with a separate side-channel for errors (stderr).**

Why keep results and errors *separate* when they both land on screen anyway? Because soon you'll want to send the results to a file while still *seeing* the errors — and that's only possible because they travel on different channels. Which brings us to the point of all this: you can re-route any of these streams.

---

## Redirection — sending streams somewhere else

> **A command printed something useful. How do I save it to a file instead of just watching it scroll past?**

That's **redirection**: telling the shell to point a stream somewhere other than its default.

**`>` sends stdout to a file** (creating it, or *overwriting* it if it exists):

```
ls ~ > home.txt        # the listing goes into home.txt instead of the screen
cat home.txt           # see what got captured
```

**`>>` appends** instead of overwriting:

```
date >> home.txt       # add the current date to the end, keeping what's there
```

The difference matters and bites everyone once: **`>` wipes the file first; `>>` adds to it.** Mix them up and you'll overwrite something you meant to keep.

**`<` sends a file into stdin** — feeding a program input from a file instead of the keyboard:

```
wc -l < home.txt       # count the lines in home.txt by feeding it as input
```

Now the payoff of separate error channels:

> **A command is failing. How do I save *just* the errors to look at later — or hide them?**

Because stderr is stream **2**, you redirect it with `2>`:

```
ls /nope > out.txt          # the ERROR still prints to screen; out.txt is empty,
                            #   because > only redirected stdout, not stderr
ls /nope 2> err.txt         # now the error goes into err.txt instead
cat err.txt
```

A few more you'll meet:

```
command > out.txt 2>&1      # send BOTH stdout and stderr to out.txt
command &> out.txt          # bash shortcut for the same thing
command 2> /dev/null        # throw errors away (/dev/null is the "trash")
```

(`/dev/null` is a special file that discards anything written to it — remember "everything is a file"? This is that idea being useful.)

---

## Pipes — the composition engine

Redirection connects a program to a *file*. The pipe connects a program to *another program*. This is the big one.

> **I have the output of one tool, and I want to feed it straight into another — without creating a temporary file in between. How?**

The pipe, `|`, takes the **stdout of the program on its left** and wires it directly into the **stdin of the program on its right**:

```
ls /usr/bin | wc -l
```

Read it left to right: `ls /usr/bin` lists every program on your system; the `|` feeds that list into `wc -l`, which counts lines. The result is *how many programs are installed*, computed by two tiny tools that knew nothing about each other. No temp file, no glue code — just two functions, the output of one becoming the input of the next.

And you don't stop at two. Chain as many as you like:

```
ls /etc | grep conf | wc -l
```

Three stages, an assembly line:
1. `ls /etc` — list the configuration directory,
2. `| grep conf` — keep only the lines containing "conf",
3. `| wc -l` — count what survived.

Each stage does one small job and passes its output down the line. *That* is the Unix philosophy in action — and the reason every tool is kept small: small tools combine.

Notice this is the same shape as the pipes idea you'll meet again in programming: data flowing through a sequence of transformations, each step taking the previous step's output. When you later learn to chain operations over a list in JavaScript (`filter` then `map` then `reduce`), you'll recognize it — it's a pipeline. You're learning the concept here, at the OS level, where you can see it plainly.

---

## The Unix philosophy

Now you can feel *why* the system is built the way it is.

> **Why not one giant program with every feature? Why a hundred tiny ones?**

Because a giant program can only do what its author imagined. A hundred small tools that each do one thing and speak a common language (text) can be combined in ways *nobody* planned — and the number of combinations explodes as you add tools. Ten Lego bricks build far more than one molded toy. The creed, again:

- **Do one thing well.** `wc` counts. `sort` sorts. `grep` filters. None of them tries to do the others' job.
- **Work together.** Output of one = input of the next.
- **Speak text.** The universal interface, so anything can connect to anything.

A handful of these small bricks will serve you constantly — keep them in your pocket:

| Tool | Does one thing: |
|---|---|
| `wc` | counts lines/words/characters (`wc -l` = lines) |
| `grep` | keeps only lines that match a pattern |
| `sort` | sorts lines |
| `uniq` | collapses adjacent duplicate lines (`uniq -c` counts them) |
| `head` / `tail` | first / last N lines |

Combined, they're a data-processing toolkit:

```
history | grep cd | tail -5      # the last 5 'cd' commands you ran
```

One language, infinite sentences. That's the workshop.

---

## The mental model to keep

> **Every program is a little function — input on stdin, results on stdout, errors on stderr — and the shell lets you re-route those streams: into files (redirection) or into other programs (pipes).** Master that, and you can assemble small sharp tools into solutions far bigger than any single command.

This also quietly sets up the next lesson: when you type `wc` or `grep`, how does the shell *find* those programs to run? That's `PATH` — and now you have every reason to care.

---

## Exercises — show me

Quick terminal tasks; **show me the commands and their output.** Each maps to a question above.

1. **(Q1)** Show me the name of the shell you're running, and tell me in one sentence how the *terminal* differs from the *shell*.
2. **(Q3–Q4)** Redirect a listing of your home into a file: `ls ~ > list.txt`, and show its contents. Append today's date with `>>`, and show the file grew. Then prove `>` overwrites: run `echo "fresh" > list.txt` and show that only that line remains.
3. **(Q5)** Run a failing command, `ls /nope`, with `> out.txt`. Show me that the error *still appears on screen* and `out.txt` is empty. Then capture the error with `ls /nope 2> err.txt` and show me `err.txt` contains it. Explain why the first attempt didn't catch it.
4. **(Q6)** Without creating any temporary file, use a pipe to count how many programs are in `/usr/bin`. Tell me the number.
5. **(Q6–Q7)** Build a three-stage pipeline that lists `/etc`, keeps only lines containing `conf`, and counts them. Show the pipeline, the result, and tell me what each stage did.
6. **(Q2)** In one sentence each, tell me what stdin, stdout, and stderr are — and state the "a program is like a function" analogy.
7. **(Q7)** Use `ps aux` piped into `grep` to find a running process (try `bash`). Show me the command and the line it found.
