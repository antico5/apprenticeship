# Build — your first real script, and a machine that's *yours*

*Part of Layer 1 — Machine & OS · reading time ~30–60 min · keep a terminal open and build as you go.*

This is the capstone of Layer 1. Everything you've met so far — the filesystem tree and its permissions, the execute bit, pipes and redirection, environment variables and `PATH`, processes — has been preparation for this: you're going to **build two things and show them to your mentor**. A real bash script that does a chore for you, and a customized `~/.bashrc` that makes this machine feel like yours instead of a fresh install.

Why a "build" at the end of a layer about the command line? Because the principle of this whole apprenticeship is that a rung isn't *climbed* until you've made something with it. Reading about pipes is not the same as wiring them into a script that saves you two minutes every morning. And there's a bigger reason, which you should feel by the end of this page: **automating repetitive chores with small programs is not a side trick — it's the essence of the entire job.** Every framework, every deploy pipeline, every test runner you'll meet later is this same move, scaled up. You're about to do it for the first time, by hand, where you can see every piece.

---

## Questions you'll be able to answer

1. What *is* a shell script — what's actually in the file?
2. What is the **shebang** (`#!/bin/bash`), and why must it be the first line?
3. How do you turn a text file into a runnable program, and why do you type `./script.sh` to run it?
4. How do you store a value in a **variable** and use it later — and how do you capture the **output of a command** into one?
5. How does a script receive **arguments** from the person running it?
6. How do you make a script **decide** (`if`) and **repeat** (`for`) — just enough to automate a real chore?
7. How do you put **your own** scripts on `PATH` so you can run them by name from anywhere?
8. How do you make `~/.bashrc` changes (aliases, prompt, `PATH`) take effect without reopening the terminal?

---

## What a script actually is

> **You've typed dozens of commands into the shell. What if you want to run the same five of them, in order, every day — without retyping them?**

You put them in a file. That's the entire idea.

A shell script is **a plain text file containing the exact same commands you'd type at the prompt**, one per line, run from top to bottom. There is no separate "script language" to learn here — bash *is* the language, and you already speak some of it. When you run the script, bash reads it line by line and executes each line as if you'd typed it yourself.

Make the smallest possible one:

```
echo 'echo "hello from a file"' > hello.sh
cat hello.sh        # it's just text — one echo command
```

You already did almost exactly this in the filesystem lesson with `greet.sh`. Back then it was a demonstration of the execute bit. Now it's the seed of something useful. Let's grow it properly.

---

## The shebang — the file's first line

> **bash can run this file. But what if you'd written it for a different shell, or in Python? When you hand the file to the system and say "run this," how does it know *what* to run it with?**

By reading the very first line. If a script's first line starts with the two characters `#!` (called a **shebang**, from "hash-bang"), the rest of that line is the **path to the program that should interpret the file**. For a bash script, that's:

```
#!/bin/bash
```

When you execute the file, the kernel peeks at the first line, sees `#!/bin/bash`, and effectively runs `/bin/bash yourscript.sh` for you. (Recognize `/bin`? That's where core programs live — filesystem lesson. The shebang is just an absolute path to one of them.) Without it, the system has to *guess* how to run your file, and the guess isn't always what you want. So the rule is simple and non-negotiable: **a script's first line is its shebang, and it must be the very first line** — no blank lines, no comments above it, nothing. The `#!` only works as the first two bytes of the file.

Notice it begins with `#`, which everywhere *else* in a script means "comment — ignore this line." The shebang is a special case the kernel looks for; bash itself treats it as a comment and skips it. Two birds, one line.

Start your real script:

```
nano backup.sh
```

and type:

```bash
#!/bin/bash
# backup.sh — copy a folder into a timestamped backup
```

The second line is a **comment**: anything after a `#` (except the shebang) is a note for humans, ignored by bash. Comments are how you leave yourself a trail. Use them.

---

## Making it runnable — the callback you've been building toward

> **You wrote the file. You type `./backup.sh`. Linux says `Permission denied`. Why — and you already know the fix.**

Because a fresh text file isn't marked executable. The system refuses to run a file unless its **execute bit (`x`)** is set — exactly the gate you met in the filesystem lesson. So you set it:

```
chmod +x backup.sh      # add the execute bit
./backup.sh             # now it runs
```

And that `./` in front is the other callback. `backup.sh` on its own would send bash hunting through `PATH` for a program called `backup.sh` (PATH lesson) — and your current folder isn't on `PATH`, so it wouldn't find it. `./` means "the file *right here*, in this directory" — a relative path (filesystem lesson). You're telling bash explicitly: don't search PATH, run *this* file. (By the end of this page you'll fix that too, so you *can* run it by name.)

So the lifecycle of every script you'll ever write is three moves: **write it, `chmod +x` it once, run it.** The execute bit sticks with the file, so you only grant it the first time.

---

## The essentials — just enough to automate a chore

We'll learn each piece by *needing* it. The goal is a `backup.sh` that copies a folder into a new folder named with today's date and time — so you can run it before risky changes and always have a dated snapshot to fall back to.

### Variables — naming a value

> **You're going to refer to "the folder I'm backing up" several times. How do you avoid retyping it — and change it in one place?**

Store it in a **variable**: a name that holds a value.

```bash
source_dir="$HOME/notes"
```

Two rules that trip up everyone once:

- **No spaces around the `=`.** `name="value"`, never `name = "value"`. (To bash, spaces would make it look like a command.)
- To **read** the value back, put a `$` in front: `$source_dir`. To **set** it, no `$`.

```bash
source_dir="$HOME/notes"
echo "Backing up: $source_dir"     # → Backing up: /home/myUser/notes
```

That `$` is the same substitution you saw with `$HOME` and `$PATH` in the environment lesson — bash replaces the name with its value before running the line. Wrapping it in double quotes (`"$source_dir"`) is a habit worth building from day one: it keeps the value in one piece even if it contains spaces, which paths sometimes do.

### Command substitution — capturing a command's output

> **You want the backup folder's name to include today's date and time. There's a command, `date`, that prints exactly that. How do you get its *output* into a variable instead of onto the screen?**

With **command substitution**: `$(command)` runs the command and hands you back its output, ready to drop into a string.

```bash
timestamp="$(date +%Y-%m-%d_%H-%M-%S)"
echo "$timestamp"                  # → 2026-06-30_14-22-09
```

`date +%Y-%m-%d_%H-%M-%S` is just `date` told to print year-month-day_hour-minute-second. Wrapping it in `$( )` captures that text. Now build the destination name from it:

```bash
dest="$HOME/backups/notes_$timestamp"
```

Command substitution is one of the most useful things in your whole scripting toolkit, because it's how a script *reacts to the world* — the current date, the current directory (`$(pwd)`), how many files exist (`$(ls | wc -l)`). Anything a command can tell you, you can capture and use.

### Arguments — letting the caller pass values in

> **Right now the folder to back up is hardcoded. What if you want `./backup.sh some-other-folder` to back up whatever you name? How does the script *receive* that?**

Through **positional arguments**. When you run a script, bash hands it whatever you typed after the name, in numbered slots: `$1` is the first, `$2` the second, and so on. (`$0` is the script's own name.)

```bash
source_dir="$1"
```

Now `./backup.sh ~/notes` puts `/home/myUser/notes` into `$1`, and your script uses it. This is the same idea as stdin from the shell lesson — a program is a function that takes input — except arguments are the input you name up front, on the command line.

### Deciding with `if` — guarding against mistakes

> **What if the caller forgets the argument, or names a folder that doesn't exist? Right now the script would charge ahead and fail confusingly. How does it *check* first?**

With an **`if`**. You only need the shape, not the whole theory:

```bash
if [ -z "$1" ]; then
  echo "Usage: backup.sh <folder-to-back-up>"
  exit 1
fi
```

Read it plainly: `[ -z "$1" ]` is a *test* that's true when `$1` is empty (`-z` = "zero length"). If it's true, print how to use the script and `exit 1` — stop, with a non-zero number that signals "something went wrong" (the same exit-code idea behind stderr and `$?` you'll see again everywhere). The `then` … `fi` brackets the block (`fi` is `if` backwards — bash's quirky way of closing it). One more useful test:

```bash
if [ ! -d "$source_dir" ]; then
  echo "Not a directory: $source_dir"
  exit 1
fi
```

`-d` is true when the path is a directory; the `!` flips it to "is *not* a directory." Two small guards, and your script now fails *clearly* instead of mysteriously — which is most of what separates a script you trust from one you don't.

### Doing the work

Now the actual chore — make the destination and copy:

```bash
mkdir -p "$HOME/backups"           # -p: create it only if missing, no error if it exists
cp -r "$source_dir" "$dest"        # -r: copy a directory and everything inside it
echo "Backed up to: $dest"
```

### Repeating with `for` — touching many things

> **Suppose you want a one-line summary of what you just backed up — say, list each file that got copied. How do you do something *once per item* in a list?**

With a **`for`** loop: take a list, and run a block once for each element, with a variable holding the current one.

```bash
echo "Files included:"
for f in "$dest"/*; do
  echo "  - $(basename "$f")"
done
```

`"$dest"/*` expands to every entry in the new backup folder; the loop binds each one to `f` in turn; `basename` trims the long path down to just the filename. `do` … `done` brackets the body, the same way `then` … `fi` bracketed the `if`. That's the whole loop concept — *for each thing in a list, do this* — and it's one of the two or three ideas you'll reuse in every programming language for the rest of your career.

### Using a pipe inside the script

Scripts aren't separate from the shell skills you already have — **everything you learned about pipes and redirection works inside a script unchanged** (shell-composition lesson). Add a final touch that counts and logs:

```bash
count="$(ls "$dest" | wc -l)"      # pipe ls into wc -l, capture the number
echo "$timestamp  $count files  $dest" >> "$HOME/backups/backup.log"
echo "Done: $count files."
```

The first line is a pipe (`ls | wc -l`) wrapped in command substitution — composition and capture together. The second appends one summary line to a running log with `>>` (append, never overwrite — the distinction that bites everyone once). Your script now keeps a history of every backup it's ever made.

### The whole thing

Put together, `backup.sh` reads top to bottom like a recipe — and you can read every line:

```bash
#!/bin/bash
# backup.sh — copy a folder into a timestamped backup, and log it

if [ -z "$1" ]; then
  echo "Usage: backup.sh <folder-to-back-up>"
  exit 1
fi

source_dir="$1"
if [ ! -d "$source_dir" ]; then
  echo "Not a directory: $source_dir"
  exit 1
fi

timestamp="$(date +%Y-%m-%d_%H-%M-%S)"
dest="$HOME/backups/$(basename "$source_dir")_$timestamp"

mkdir -p "$HOME/backups"
cp -r "$source_dir" "$dest"

echo "Files included:"
for f in "$dest"/*; do
  echo "  - $(basename "$f")"
done

count="$(ls "$dest" | wc -l)"
echo "$timestamp  $count files  $dest" >> "$HOME/backups/backup.log"
echo "Backed up to: $dest ($count files)."
```

That's a real program. Shebang, comment, argument, guards, variables, command substitution, a loop, a pipe, redirection. You built it the way you'll build everything from here on: one small piece at a time, each piece tested before the next goes on.

### Pick your own chore

`backup.sh` is the one to build and show. But the *point* is automating **your** repetitive chores, so once it works, build a second one of your own. Good candidates that reuse exactly these pieces:

- **`newnote.sh`** — make a dated note file (`$HOME/notes/$(date +%Y-%m-%d).md`) and open it in your editor (`nano "$file"`). One argument could be the note's title, written as the first line. You'll run this every day.
- **`sysinfo.sh`** — a quick health readout: disk with `df -h`, memory with `free -h`, and the heaviest processes with `ps` (the process lesson) piped into `head`. No arguments; just a dashboard you can glance at.
- **`mkproject.sh`** — take a project name as `$1`, make the folder, drop in a starter `README.md` with the name as a heading, and `cd`-print the path. The seed of a habit you'll lean on once you're building real projects.

Build one. It doesn't have to be clever — it has to save *you* a real keystroke you make often. That's the whole game.

---

## Make the machine *yours* — customizing `~/.bashrc`

You've got a script. But you still run it with the clunky `./backup.sh`, and your shell is still the bare default. Time to make this machine fit your hands — by editing `~/.bashrc`, the file the shell runs every time it starts (environment lesson). Open it:

```
nano ~/.bashrc
```

### Aliases — short names for things you type constantly

> **You type `ls -la` twenty times a day. `cd ..` even more. Why type the long form every time?**

An **alias** is a nickname for a command. Add these to the bottom of `~/.bashrc`:

```bash
alias ll='ls -la'          # long listing, including hidden files
alias la='ls -A'
alias ..='cd ..'           # up one directory
alias ...='cd ../..'       # up two
alias grep='grep --color=auto'
```

From now on, typing `ll` *is* typing `ls -la`. Aliases are the cheapest, highest-return customization there is — every one removes a tiny daily friction, and they add up.

### A prompt tweak — light touch

The prompt (that `myUser@machine:~$` waiting for you) is controlled by an environment variable called **`PS1`**. You can reshape it, and one genuinely useful tweak is to show the current directory clearly and add a newline so your typing always starts at the left margin:

```bash
PS1='\u@\h \w\n\$ '
```

`\u` is your username, `\h` the machine name, `\w` the working directory, `\n` a newline. You don't need to master `PS1` now — just know it's *yours* to shape, and this one line makes long paths much more readable. (Many people eventually add git branch info here; that's a later-layer treat.)

### Put your scripts on `PATH` — the big payoff

> **Your script only runs from its own folder, with `./`. How do you run `backup.sh` by name, from anywhere — like a real command?**

This is the direct callback to the PATH lesson, and it's the moment your own scripts become first-class tools. The convention is a personal `bin` directory in your home:

```
mkdir -p ~/bin
mv backup.sh ~/bin/          # move your script into it
```

Then tell the shell to search `~/bin` by adding this to `~/.bashrc`:

```bash
export PATH="$HOME/bin:$PATH"
```

Read it the way you learned to: set `PATH` to "`$HOME/bin`, followed by the old `PATH`" — prepend your directory, keep everything else (environment lesson, almost word for word). Now when you type `backup.sh ~/notes` from *any* directory, bash searches `PATH`, finds your file in `~/bin`, sees its execute bit is set, and runs it. No `./`, no remembering where you put it. You've extended the system with a command of your own — which is exactly what `apt` does when it drops programs into `/usr/bin`. You just did the same thing, for yourself.

### Apply it without reopening — `source`

> **You edited `~/.bashrc`. Your current terminal doesn't know yet. Reopen it?**

No need. Each shell reads `~/.bashrc` only when it *starts*, so re-run it in the shell you've got:

```
source ~/.bashrc
```

Now your aliases, your prompt, and your `~/bin` on `PATH` are all live in this terminal — and in every new one, automatically. Test it: type `ll`, then run `backup.sh ~/notes` from your home directory with no `./`. If both work, your environment is officially *yours*.

---

## The mental model to keep

> **A script is just the commands you already type, saved in a file with a shebang on top and the execute bit set — and `~/.bashrc` is the script the shell runs for you on every login. Between them they turn a generic machine into a personal toolshop: small programs you wrote, runnable by name from anywhere, plus the aliases and settings that fit your hands.**

That's the real lesson of Layer 1, and it's bigger than the command line. The job you're training for is, at its core, **noticing a chore you do by hand and replacing it with a small program** — then putting that program somewhere it runs itself. You just did it twice. Every layer above this is the same instinct with sharper tools: a test suite is automating "did I break it?"; a deploy pipeline is automating "ship it"; a framework is automating the wiring you'd otherwise type every time. You're not learning a trick. You're learning the shape of the whole job, at the rung where it's small enough to see end to end.

This is the thing you bring to your mentor. Not "I read about bash" — but a script that runs by name and a `.bashrc` that's visibly *yours*. That's how we both know Layer 1 landed.

---

## Exercises — show me

Each maps to a question from the top. Do them in the terminal and **show me** — run them live, or paste the commands and their output. When all of these work cleanly, you've climbed Layer 1.

1. **(Q1–Q3)** Create `hello.sh` with a `#!/bin/bash` shebang and one `echo` line. Try to run it with `./hello.sh` (it should fail), make it executable, run it again (it should work), and show me `ls -l` **before and after** so I can see the `x` appear. Tell me in one sentence what the shebang is for and why `./` is needed.
2. **(Q4)** In a short script, set a variable to a folder path, capture today's date into another variable with `$(date ...)`, and `echo` a line that uses both. Show me the output and point out where command substitution happened.
3. **(Q5)** Write a two-line script that prints `Hello, $1!`. Run it with your own name as the argument and show the result. Then run it with no argument and tell me what `$1` is.
4. **(Q6)** Build and run `backup.sh`. Show me: (a) it refuses with a usage message when you give no argument, (b) it refuses when you name a folder that doesn't exist, and (c) it successfully copies a real folder to a timestamped destination and prints the file list. Then show me the new line it appended to `~/backups/backup.log`.
5. **(Q6)** Point to the `for` loop in your script and explain in one sentence what it does once per file. Point to the pipe and tell me what each side does.
6. **(Q7)** Move `backup.sh` into `~/bin`, add `~/bin` to your `PATH` in `~/.bashrc`, and show me that you can now run `backup.sh` **by name** from a totally different directory (e.g. from `/tmp`), with no `./`.
7. **(Q8)** Add at least three aliases (including `ll`) and the `PATH` line to `~/.bashrc`, run `source ~/.bashrc`, and demonstrate that `ll` works and `echo $PATH` now contains your `~/bin` — all without opening a new terminal. Tell me why `source` was necessary.
8. **(Q1–Q8, your own)** Show me a *second* script you wrote to automate a chore that's actually yours (a `newnote.sh`, `sysinfo.sh`, or anything you repeat), runnable by name from `~/bin`. Tell me what keystrokes it saves you.
