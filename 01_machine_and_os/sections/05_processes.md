# Processes — what's running, and how to control it

*Part of Layer 1 — Machine & OS · reading time ~30–45 min · keep a terminal open and run every example.*

So far you've run commands that finish instantly: `ls`, `cat`, `grep`. But soon you'll run things that *keep going* — a web server, a build that watches your files, a database. When that happens, your terminal seems to "freeze," and you'll need to answer questions like: *what's actually running right now? why is my laptop's fan screaming? how do I stop this thing that won't quit?*

This section is the control panel for everything running on your machine.

---

## Questions you'll be able to answer

1. What is a **process**, and how is it different from the program file sitting on disk?
2. How do you see **what's running** right now, and **how heavy** each thing is (CPU, memory)?
3. You started something long-running and your terminal is "stuck" — how do you get your **prompt back** without killing the program, and how do you bring it back later?
4. How do you **stop** a process — politely first, forcefully if it won't listen — and what's the difference?

---

## What is a process?

> **You typed a command and pressed Enter. What exactly did the operating system just create — and how is it different from the file on disk?**

Remember the difference between a recipe and a cook. A **program** is a file on disk: a set of instructions, sitting there, doing nothing — like a recipe in a book. `/bin/sleep` is just a file.

A **process** is what exists when that program is *running*: the instructions loaded into memory and actively being executed by the CPU — a cook actually following the recipe right now. One program can have many processes (open three terminals and you have three `bash` processes, all from the same one program file).

When you run a command, the OS:

- loads the program into memory,
- gives it a slice of RAM to work in,
- assigns it a unique **PID** (process ID) — its "badge number,"
- and schedules it to take turns on the CPU.

That last point is worth pausing on. You have far more processes than CPU cores, yet everything seems to run at once. The kernel is rapidly switching the CPU between processes — giving each a tiny slice of time — fast enough to create the illusion of simultaneity. This is one of the OS's core jobs from the very first lesson ("manages processes") made concrete.

Every process also has a **parent** — the process that started it. When you run `ls` in your shell, your `bash` process is the *parent* of the `ls` process. This family tree matters later when you stop things.

---

## Seeing what's running

> **How do I know what's running, and how heavy each thing is?**

Two tools answer this — a snapshot and a live monitor.

**`ps`** takes a one-time snapshot of processes. The most common incantation is `ps aux` (all processes, with detail):

```
ps aux
```

It's a lot. Read the columns that matter:

| Column | Meaning |
|---|---|
| `USER` | who owns the process |
| `PID` | its unique ID (you'll need this to control it) |
| `%CPU` | how much CPU it's using |
| `%MEM` | how much memory it's using |
| `COMMAND` | what it is |

That's a wall of text, though. To find one thing, pipe it into `grep` — exactly the skill from the last section:

```
ps aux | grep bash      # find your shell process(es) and their PIDs
```

**`htop`** is the live version — like Windows' Task Manager, but in the terminal: a continuously-updating, sorted, colorful view of every process and your CPU/memory load. It's usually not pre-installed, which is a perfect chance to use the package manager from earlier in this layer:

```
sudo apt install htop
htop                    # press q to quit
```

In `htop` you can instantly see the heaviest processes (it sorts by CPU), watch memory fill up, and even kill processes interactively. When your machine feels slow, this is where you look first.

---

## Foreground, background, and getting your prompt back

> **You ran something long — a server, a big copy — and now the terminal just sits there. You can't type. Did it break? How do you get control back without losing the program?**

Nothing broke. By default a command runs in the **foreground**: the shell starts it and *waits* for it to finish before giving you the prompt back. For quick commands you never notice. For long-running ones, the shell is dutifully waiting.

You have three moves:

**Stop it entirely — `Ctrl+C`.** This interrupts the foreground process and kills it. Your everyday "okay, enough, quit."

```
sleep 300        # the shell hangs here, waiting 300 seconds
# press Ctrl+C → it stops, prompt returns
```

**Pause it and reclaim the prompt — `Ctrl+Z`.** This *suspends* the process (freezes it) and hands you back the prompt. The process still exists, just paused. Then you manage it as a **job**:

```
sleep 300        # running in foreground
# press Ctrl+Z → "[1]+  Stopped   sleep 300", prompt is back
jobs             # list your suspended/background jobs
bg               # resume job in the BACKGROUND (runs, but you keep the prompt)
fg               # bring it back to the FOREGROUND
```

**Start it in the background from the get-go — `&`.** Put `&` at the end and the command runs in the background immediately, printing its PID and leaving you the prompt:

```
sleep 300 &      # → [1] 48213   (the PID), prompt returns right away
jobs             # see it running
```

You'll use this constantly in real work: a dev server in the background while you keep typing, a long build running while you do something else.

---

## Stopping a process: signals and `kill`

> **A program is frozen, or it's a background process with no Ctrl+C to press. How do you make it stop?**

You control processes by sending them **signals** — small messages the kernel delivers. You've already sent two without knowing: `Ctrl+C` sends **SIGINT** ("interrupt"), and `Ctrl+Z` sends **SIGTSTP** ("suspend"). For anything else, you use `kill` *with a PID* (despite the name, `kill` just *sends a signal* — usually a polite one).

```
kill 48213       # sends SIGTERM — "please shut down cleanly"
```

The two signals you must know, and the judgment between them:

- **`SIGTERM`** (what `kill` sends by default) — *polite*. It asks the process to stop, giving it a chance to clean up: finish writing a file, close the database connection, save state. **Always try this first.**
- **`SIGKILL`** (`kill -9`) — *forceful*. The kernel terminates the process instantly, no chance to clean up. It cannot be ignored — but because there's no cleanup, it can leave half-written files or locked resources behind. **Last resort, only when SIGTERM doesn't work.**

```
kill 48213       # try polite first
kill -9 48213    # only if it refuses to die
```

The instinct to build: reach for `SIGTERM`, escalate to `SIGKILL` only when something is truly stuck. Defaulting to `kill -9` is a beginner habit that occasionally corrupts data.

If you'd rather target by *name* than hunt for a PID:

```
pkill sleep      # signal processes by name
killall sleep    # similar — signal all processes with this name
```

(`pkill`/`killall` are convenient but blunt — they hit *every* matching process, so be sure you mean it.)

---

## How this connects forward

This isn't abstract systems trivia — it's daily developer reality:

- When you run a dev server later (`npm run dev`), it runs in the **foreground** and occupies your terminal. `Ctrl+C` stops it. Sometimes you'll background it with `&`. *This exact skill.*
- "Port already in use" — a classic error — means a leftover process is still holding a port. You'll find its PID and `kill` it. *This exact skill.*
- On a real server, when something misbehaves, you'll `ps`/`htop` to find it and signal it. *This exact skill.*

You're not learning processes for a quiz; you're learning the thing you'll do every single working day.

---

## The mental model to keep

> **A program is a recipe on disk; a process is a cook actively following it — with a badge number (PID), a turn-taking slot on the CPU, and a parent who started it. You watch processes with `ps`/`htop`, free your terminal with `Ctrl+Z`/`bg`/`&`, and stop them by sending signals — `SIGTERM` (polite) first, `SIGKILL` (`-9`, forceful) only as a last resort.**

---

## Exercises — show me

Quick terminal tasks; **show me the commands and their output.** Each maps to a question above.

1. **(Q2)** Run `ps aux | head`. Point to the `PID`, `%CPU`, `%MEM`, and `COMMAND` columns and tell me what each means. Then install and open `htop`, and tell me which process is using the most CPU or memory right now.
2. **(Q1)** Run `sleep 200 &` to start a background process. Show me its PID. Then explain, in one sentence, how this running process differs from the file `/bin/sleep` on disk.
3. **(Q3)** Start `sleep 300` in the foreground. Suspend it with `Ctrl+Z` and show me `jobs`. Resume it in the background with `bg`, show `jobs` again, then bring it back with `fg`. Narrate what each step did.
4. **(Q2)** Using a **pipe** (from the last section), find your `bash` process and its PID with a single `ps ... | grep ...` command. Show me the line.
5. **(Q4)** Start `sleep 500 &`, find its PID, and stop it with a **polite** `kill`. Confirm with `ps`/`jobs` that it's gone. Then tell me, in your own words, the difference between `kill` and `kill -9` and when you'd use each.
