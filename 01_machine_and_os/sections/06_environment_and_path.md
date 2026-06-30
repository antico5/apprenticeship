# Environment & PATH — how the shell carries config and finds commands

*Part of Layer 1 — Machine & OS · reading time ~30–45 min · keep a terminal open and run every example.*

Twice now we've left the same question hanging: you type `ls`, and it runs — but `ls` is just a file in `/usr/bin`. *How does the shell know to look there?* This section answers it, and in doing so introduces one of the most important and least visible mechanisms on your machine: the **environment**. It's also the concept behind how every real app you'll build later receives its configuration and secrets — so this rung quietly reaches a long way up the tower.

---

## Questions you'll be able to answer

1. What is an **environment variable**, and why would a program need one instead of a command-line argument?
2. What's the difference between a plain shell variable and an **exported** one — and why does `export` matter?
3. What is **`PATH`**, and how does it let the shell turn `ls` into "run the file `/usr/bin/ls`"?
4. Why do you sometimes get **`command not found`** even though the program is installed — and how would you fix it?
5. A variable you set vanishes when you close the terminal. How do you make it **stick**?

---

## What is an environment variable?

> **A program often needs a little context — who you are, what language you speak, where your home is, where to find things. How do you hand it those values without typing them as arguments every single time?**

Through the **environment**: a set of named values that every process carries with it. Each one is just a `NAME=value` pair — a labeled note. Your shell has a whole bag of them right now. Peek at a few:

```
echo $HOME       # /home/myUser   — your home directory
echo $USER       # myUser         — your username
echo $SHELL      # /bin/bash      — your shell
echo $LANG       # e.g. en_US.UTF-8 — your language/locale
```

The `$` tells the shell "substitute the *value* of this variable here." To see the whole bag:

```
printenv         # list all environment variables (or: env)
```

These exist so programs can read configuration from a well-known place instead of demanding it as arguments. A program that needs your home directory just reads `$HOME`; one that needs your language reads `$LANG`. It's the OS's shared notepad.

### Setting your own

You can add to the notepad. There are two ways, and the difference is the whole point:

```
GREETING=hello          # a SHELL variable — exists only in THIS shell
echo $GREETING          # hello
```

That works — but it's *private to the current shell*. If a program you launch is a child process, it won't see it. To put a value into the **environment** so child processes inherit it, you `export`:

```
export GREETING=hello   # now it's an ENVIRONMENT variable
```

> **Why does this distinction matter?** Because the programs you run are *child processes* of your shell (remember the parent/child idea from the last section). Children inherit the *environment*, not your private shell variables. So `export` is the difference between "a note to myself" and "a note I hand to everyone I start." You'll prove this to yourself in the exercises — it's the kind of thing that's confusing in words and obvious once you see it.

### Why you'll care later (a lot)

Hold onto this idea, because it's the root of something big. When you build real applications, you do **not** hardcode things like database passwords or API keys into your source code. Instead you put them in **environment variables**, and the app reads them at runtime (in Node you'll read `process.env.SOMETHING`; you'll keep them in a `.env` file; on Vercel you'll set them in a dashboard). That entire, universal practice — config and secrets via the environment — is *this* concept, the one you're learning right now at the shell. Learn it here where it's simple, and it'll already be familiar when it reappears as "how do I give my app its secrets?"

---

## PATH — how the shell finds a command

Now, finally, the hanging question.

> **You type `ls`. The shell somehow turns that into "run the file `/usr/bin/ls`." How does it know where to look?**

There's a special environment variable called **`PATH`**: a list of directories, separated by colons, that the shell searches whenever you type a command. Look at yours:

```
echo $PATH
# /usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin   (something like this)
```

When you type `ls`, the shell walks that list **left to right**, looking in each directory for an executable file named `ls`. The moment it finds one, it stops and runs it. `ls` lives in `/usr/bin`, which is on the list — so it's found. That's the entire mechanism. No magic.

You can see exactly which file won:

```
which ls         # /usr/bin/ls   — the file that gets run
which grep       # /usr/bin/grep
type ls          # similar, a bit more detail
```

(That `which` is the same tool you used back in the filesystem lesson to find where `ls` lived — now you know it's literally searching `PATH` for you.)

And because the search is left-to-right and **first match wins**, the *order* of directories matters: a program in an earlier directory shadows one with the same name later. That's a feature — it's how you can override a system command with your own version — but it's also occasionally a "why is the wrong version running?" puzzle, and now you know where to look.

### Why "command not found" happens

> **You installed a tool, but typing its name gives `command not found`. It's right there — what's wrong?**

Almost always: **its directory isn't in `PATH`.** The shell only knows the directories on that list; a perfectly good program sitting somewhere else is invisible to it. Two common cases:

- **It was installed by `apt`.** Then it landed in `/usr/bin` (already on `PATH`), which is exactly why `sudo apt install htop` followed by plain `htop` just works — the package manager puts programs where the shell already looks. (That's the missing link from the last two lessons.)
- **It was installed somewhere custom** — a tool in `~/bin`, or a language's package directory. Then you have to *tell* the shell about that directory by adding it to `PATH`:

```
export PATH="$HOME/bin:$PATH"    # put ~/bin first, keep everything else
```

Read that carefully: it sets `PATH` to "`$HOME/bin`, followed by the old `PATH`." You're prepending a directory and preserving the rest. You'll do exactly this kind of line later when you install Node-based tools and need their commands on your `PATH`. The dreaded "I installed it but it says command not found" is, nine times out of ten, this.

---

## Making it stick

> **You `export` a variable, then close the terminal — and it's gone. Why, and how do you keep it?**

Because **each shell has its own environment**, built fresh when it starts. Anything you set by hand lives and dies with that one terminal. To make a variable (or a `PATH` addition, or an alias) *permanent*, you put it in a file the shell runs automatically every time it starts: **`~/.bashrc`** — the dotfile you met in the filesystem lesson, and the one you customize in this layer's build step.

Add a line like:

```
export EDITOR=nano
```

to the end of `~/.bashrc`, and every new shell will run it and have `EDITOR` set. To apply it to your *current* shell without opening a new one, re-run the file:

```
source ~/.bashrc       # re-execute .bashrc in the current shell
```

This is why `.bashrc` matters: it's where your personal, permanent environment lives — your `PATH` additions, your aliases, your settings. It's the difference between configuring your machine once and reconfiguring it every morning.

---

## The mental model to keep

> **The environment is a bag of named notes (`NAME=value`) that every process carries and passes down to its children — `export` is what puts a note in the bag. `PATH` is one special note: the list of directories the shell searches, in order, to turn a command you type into a program it runs. Set things by hand for now; put them in `~/.bashrc` to make them permanent.**

That single idea — config via the environment — is the same one that will later feed your applications their secrets. You've now seen the bottom of a ladder that reaches all the way to production.

---

## Exercises — show me

Quick terminal tasks; **show me the commands and their output.** Each maps to a question above.

1. **(Q1)** Show me the values of `$HOME`, `$USER`, and `$SHELL`. Then run `printenv` and point out one variable you didn't set yourself, and guess what it's for.
2. **(Q2)** Set a plain shell variable `GREETING=hola` and `echo` it. Now prove a child process *doesn't* see it: run `bash -c 'echo "child sees: $GREETING"'` (it'll be blank). Then `export GREETING`, run the same child command again, and show that now it *does*. Explain in one sentence what `export` changed.
3. **(Q3)** Print your `$PATH`. Then use `which` to show where `ls` and `grep` actually live, and confirm those directories appear in your `PATH`.
4. **(Q4)** Run a made-up command, `flooberize`, and show the `command not found` error. Explain *why* it happens in terms of `PATH`. Then run `which htop` to show that `htop` works because it's in a `PATH` directory.
5. **(Q5)** Add `export EDITOR=nano` to the end of `~/.bashrc`, run `source ~/.bashrc`, and show that `echo $EDITOR` now returns `nano`. Tell me why putting it in `.bashrc` (rather than just typing `export`) makes it permanent.
