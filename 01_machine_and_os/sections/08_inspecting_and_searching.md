# Inspecting & searching — reading files, and finding what you're after

*Part of Layer 1 — Machine & OS · reading time ~30–60 min · keep a terminal open and run every example.*

By now you can walk the tree, name any file by its path, and snap small tools together with pipes. But a developer's day isn't mostly *moving* files around — it's *looking inside* them and *hunting* for things. "Where is that error logged?" "Which file sets this value?" "Where in this whole project is that function even defined?" These questions come up dozens of times a day, every day, for the rest of your career.

This section gives you the two halves of that skill. One half is reading what's *inside* a file without drowning in it. The other is searching — and there are two completely different kinds of searching that beginners constantly confuse: searching *inside* files for some text, versus searching *for* files by their name. Get that distinction crisp and a huge amount of "I can't find anything" frustration just evaporates.

---

## Questions you'll be able to answer

1. How do you dump a small file straight to the screen — and why does the same trick become painful the moment the file is large?
2. How do you open a big file and actually *navigate* it — scroll, jump, search inside it — instead of having it all fly past?
3. When you only care about the *start* or the *end* of a file, how do you grab just those lines?
4. You need the one line (or every line) that mentions some word, inside a file or a whole folder of files. How do you find it without reading everything?
5. How do you make a search case-insensitive, show line numbers, match a whole word, or sweep an entire directory tree at once?
6. What's the difference between searching a file's **contents** and searching for a file by its **name**?
7. How do you find files by name, type, size, or age anywhere under a directory?
8. How is *this* — `grep` and `find` — exactly how you'll navigate a real codebase later?

---

## Looking inside a file

> **You have a file. The fastest possible question: just show me what's in it.**

The bluntest tool is `cat`. It reads a file and writes its contents to stdout — straight to your screen:

```
cat ~/.bashrc          # dump the whole file
```

That's it. `cat` is the "just print it" tool, and for a short file it's perfect. (The name is short for *concatenate*, because its actual original job is gluing files together — `cat a.txt b.txt` prints one after the other. You'll mostly use it for the single-file case.)

Notice `cat` is the natural partner of the redirection you learned last section. `>` sends stdout *into* a file; `cat` reads stdout *out of* one. They're two ends of the same pipe:

```
echo "first line"  >  notes.txt    # write a file
echo "second line" >> notes.txt    # append a line
cat notes.txt                      # read the whole thing back
```

And because `cat` writes to stdout, it drops straight into a pipeline:

```
cat notes.txt | wc -l              # how many lines in the file
```

So far, lovely. Now the catch.

> **You run `cat /var/log/syslog` on a 40,000-line log file. What happens — and why is that useless?**

The entire file is flung at your screen in a fraction of a second. The top scrolls away faster than you can read; you're left staring at the *last* page with no way to go back, no way to search, nothing. `cat` doesn't *display* a file, it *dumps* it — and dumping a big file at a terminal is like emptying a filing cabinet off a roof. The need is obvious the instant you feel it: you don't want it all at once, you want to *read* it, a page at a time, under your control.

That tool is a **pager**.

---

## Reading big files with `less`

> **A file is too big to dump. How do you open it and move through it at your own pace — scroll, jump, search — instead of watching it fly by?**

`less` is a **pager**: it opens a file and shows you *one screenful at a time*, and then hands you the controls.

```
less /var/log/syslog
```

Your terminal switches into a full-screen reading mode. The file isn't printed into your scrollback — you're *inside* a little viewer. Here are the keys that matter; learn these six and you're fluent:

| Key | Does |
|---|---|
| `↓` / `↑` (or `j` / `k`) | move down / up one line |
| `Space` / `b` | down / back one full page |
| `/word` then `Enter` | **search forward** for `word` |
| `n` / `N` | jump to the **next** / **previous** match |
| `G` / `g` | jump to the **end** / **start** of the file |
| `q` | **quit** the pager, back to your shell |

The `j`/`k` for down/up and `/` for search aren't random — you'll meet the exact same keys again in editors later, because this style of navigation is everywhere in the Unix world. Learning them here means they're already in your fingers when you get to the editor rung.

Here's the detail that ties a knot you've already half-tied: **`less` is the same pager `man` uses.** When you ran `man ls` in the last section and scrolled with the arrows and quit with `q` — that *was* `less`, opened on the manual page. You already know how to drive it; now you know its name, and you can point it at any file you like.

`less` also sits happily at the end of a pipe, which is how you tame any command that produces too much output to read:

```
ls -l /usr/bin | less       # a huge listing, now scrollable and searchable
```

That pattern — `something-that-spews | less` — is one you'll reach for constantly. Anytime output gushes past, pipe it into `less` and read it like a document.

---

## Just the top or the bottom — `head` and `tail`

You met these briefly in the shell section as two of the small bricks. They earn a second mention here because they're the right tool for a specific, common need:

> **You don't want the whole file — you want just the first few lines, or just the last few. How?**

```
head notes.txt          # first 10 lines (the default)
head -n 5 notes.txt     # first 5 lines
tail -n 20 notes.txt    # last 20 lines
```

`head` is how you peek at the *shape* of a file — the column headers of a data file, the opening of a config — without opening the whole thing. `tail` is how you read the *end* of a log, because the newest events are at the bottom. And `tail` has one flag worth knowing now, because it's a genuine daily move once you're running real software:

```
tail -f /var/log/syslog     # "follow": keep printing new lines as they're added
```

`tail -f` doesn't stop at the end — it *stays open* and prints each new line the moment it's written. That's how you watch a log live while something runs. (Quit it with `Ctrl-C`.) You'll do this all the time later, watching your own app's output as you click around it.

So: `cat` for small files, `less` to read a big one, `head`/`tail` to grab an end. That's the "looking inside" half done. Now the hunting.

---

## Searching *inside* files — `grep`, properly

You've seen `grep` already, casually, as a filter in a pipe — `ls /etc | grep conf`. That casual use is real and important, but `grep` is far more than a pipe filter, and it's about to become one of the two or three tools you touch most often. Time to give it the room it deserves.

> **A file has 2,000 lines. You need the handful that mention `error`. Reading all 2,000 is absurd. How do you make the computer find them for you?**

Point `grep` at a pattern *and a file*, and it prints only the lines that contain that pattern:

```
grep error /var/log/syslog
```

Out of thousands of lines, you get back only the ones with `error` in them. That's the core of it: **`grep` searches the *contents* of files and shows you the matching lines.** This single command turns "somewhere in this haystack" into "here are the three needles."

Now the flags that make it genuinely powerful. You don't need to memorize many — these five carry almost everything:

**`-i` — ignore case.** A search for `error` misses `Error` and `ERROR`. Half the time you don't care about case:

```
grep -i error /var/log/syslog     # error, Error, ERROR — all of them
```

**`-n` — show line numbers.** Knowing a line matched is good; knowing it's *line 412* is what lets you jump straight there in your editor:

```
grep -n error /var/log/syslog     # each match prefixed with its line number
```

**`-w` — whole word only.** Searching `cat` would also match `concatenate`, `category`, `scatter`. `-w` says "only where it stands as its own word":

```
grep -w cat animals.txt           # 'cat', not 'category' or 'scatter'
```

**`-r` — recursive.** This is the big one. So far you've searched *one* file. But usually you don't know *which* file it's in — you just know it's *somewhere in this folder*. `-r` walks an entire directory tree and searches every file underneath it:

```
grep -r "TODO" .                  # find 'TODO' in every file under here
```

That `.` (remember: "here," the current directory) tells `grep` to start at your current folder and descend into every subfolder. Suddenly you're not searching a file, you're searching a whole *project*.

These combine, and the combination you'll type ten thousand times is `-r` plus `-n`:

```
grep -rn "myFunction" .           # every line mentioning myFunction, with file + line number
```

The output looks like `./src/utils.js:42:  return myFunction(x)` — *which file*, *which line*, *the line itself*. Burn `grep -rn` into your muscle memory now. We'll come back to exactly why in a moment.

### A light touch of patterns

The "pattern" you give `grep` isn't only a plain word — it can be a **regular expression**, a tiny language for describing *shapes* of text. You'll go deep on regex much later; for now, just meet three pieces so the idea isn't a mystery when you see it:

- `^` means **start of line**. `grep "^error"` matches lines that *begin* with `error`, not ones that merely contain it.
- `$` means **end of line**. `grep "ed$"` matches lines that *end* in `ed`.
- `.` means **any single character**. `grep "h.t"` matches `hat`, `hot`, `hit` — `h`, then anything, then `t`.

```
grep -n "^From" message.txt       # lines that START with 'From'
grep -n "error$" app.log          # lines that END with 'error'
```

Don't worry about mastering this yet — just register that the search pattern can describe position and shape, not only literal words. That door opens fully later.

### `grep` in a pipe (a recap)

You already know this shape, so just connect it: because `grep` reads from stdin, it filters *any* stream, not only files. Everything to its left becomes the haystack:

```
ls -l /usr/bin | grep zip         # which installed programs have 'zip' in the name
ps aux | grep node                # is anything node-related running right now
history | grep git                # every git command you've typed recently
```

Same `grep`, same flags — sometimes you give it a file to search, sometimes you pipe a stream into it. Both are "filter the lines down to the ones that match."

---

## Searching *for* files — `find`

Here's the distinction that trips up every beginner, so let's make it loud:

> **`grep` searches what's *inside* files. But what if you don't care what's inside — you just need to locate a file by its *name*?**

`grep` is the wrong tool for that. `grep` reads *contents*. To find files by their *name, type, size, or age*, you use **`find`**.

`find` takes a place to start looking, and some conditions to match:

```
find . -name "*.txt"
```

Read it as: *starting here (`.`), find everything whose name matches `*.txt`*. The `*` is a wildcard meaning "any characters," so `*.txt` is "anything ending in `.txt`." `find` descends through every subfolder automatically and lists each match by its path.

The conditions you'll actually use:

**`-name` / `-iname` — match by filename.** `-name` is case-sensitive; `-iname` ignores case:

```
find . -name "README.md"          # exact name, anywhere below here
find ~ -iname "*.pdf"             # every PDF in your home, any capitalization
```

**`-type f` / `-type d` — files vs directories.** Sometimes you want only files, sometimes only folders:

```
find . -type f -name "*.log"      # only regular files ending in .log
find . -type d -name "test*"      # only directories whose name starts with 'test'
```

**`-size` and `-mtime` — by size or age (a light mention).** You won't reach for these often as a beginner, but know they exist, because one day you'll need exactly them:

```
find . -size +10M                 # files bigger than 10 megabytes
find . -mtime -1                  # files modified in the last day
```

That's `find`: not "what's written in the files," but "which files, by their name or properties, exist under here."

---

## The distinction, in one breath

This is the sentence to keep:

> **`grep` searches file *contents*; `find` searches by file *name* and metadata.**

A quick way to never mix them up: if your question has the word *inside* in it — "where *inside* my code is this string?" — that's `grep`. If your question is "where *is* the file called X?" — that's `find`. Two different questions, two different tools.

(There's even a neat division of labor: use `find` to *locate* the files, then `grep` to look *inside* them — and later you'll learn to chain the two so `find` hands its results straight to `grep`. You already have every concept that makes that possible; it's just two tools doing their one job each.)

---

## Why this is a daily developer superpower

Everything in this section was framed with logs and text files, because that's concrete. But here's the payoff, and it's worth selling hard, because it's the real reason this rung exists:

**This is exactly how you navigate a real codebase.**

A software project is just a tree of text files — hundreds or thousands of them. When you join the studio and open a project you've never seen, nobody hands you a map. You find your own way, and you do it with the *exact* tools you just learned:

- *"Where is this function defined? Where is it used?"* → `grep -rn "calculateTotal" .` — and in one second you have every file and line that touches it, across the whole project.
- *"There's a weird label on the screen — where does that text come from?"* → `grep -rn "Welcome back" .` finds the file holding it.
- *"Where's the config file for this tool?"* → `find . -name "*.config.js"`.
- *"What does this file actually contain?"* → `less src/whatever.ts`, search inside it with `/`, quit with `q`.

Professional engineers do this *constantly* — reading code they didn't write, hunting for the one place a behavior lives, before they change a thing. `grep -rn` in particular is something you'll run more times in a week than almost any other command. The fancy editors and IDEs you'll meet later have search built in, and it's lovely — but it's the same idea, and it's running this same machinery underneath. Learning it raw, here, means you'll never be lost in a project, even over a bare SSH connection to a server with no editor at all. This is not a Linux nicety. This is a core, everyday engineering skill, and you're learning it now.

---

## The mental model to keep

> **Reading and searching are two different jobs. To *read*, match the tool to the size: `cat` dumps a small file, `less` lets you navigate a big one, `head`/`tail` grab an end. To *search*, match the tool to the question: `grep` looks *inside* files for matching text (`-rn` to sweep a whole tree); `find` locates files by *name* and properties. Contents → `grep`. Names → `find`.**

Hold that, and a project full of unfamiliar files stops being a wall and becomes something you can interrogate.

---

## Exercises — show me

Quick terminal tasks; **show me the commands and their output.** Each maps to a question above. Set up a little playground first:

```
mkdir -p ~/searchlab/sub && cd ~/searchlab
printf 'apple\nBanana\ncat\ncategory\nerror: disk full\nERROR: panic\n' > fruits.txt
printf 'log line one\nlog line two error\nlog line three\n' > sub/app.log
seq 1 500 > big.txt
```

1. **(Q1)** `cat fruits.txt` to print it. Then run `cat big.txt` and tell me in one sentence *why* that was unpleasant and what you'd use instead.
2. **(Q2)** Open `big.txt` with `less`. Jump to the end (`G`), back to the start (`g`), search for `250` with `/250`, then quit with `q`. Tell me which pager `man` uses.
3. **(Q3)** Show me just the first 3 lines of `big.txt`, then just the last 3 — in two commands.
4. **(Q4)** In `fruits.txt`, find every line containing `error` — first case-sensitively, then with `-i` so you catch `ERROR` too. Show both, and explain the difference in the results.
5. **(Q5)** On `fruits.txt`: use `-n` to find `cat` *with* line numbers, then add `-w` so `category` no longer matches. Show me both outputs and point out what `-w` removed.
6. **(Q4–Q5)** From `~/searchlab`, run one command that finds `error` in **every file under here**, with the filename and line number for each match. (Hint: `-rn`.) Tell me which files it found it in.
7. **(Q6–Q7)** Now the other kind of search: use `find` to list every `*.txt` file under `~/searchlab`, then every `*.log` file. In one sentence, tell me how this is fundamentally different from what exercise 6 did.
8. **(Q7)** Use `find` with `-type d` to show only *directories* under `~/searchlab`, and `-type f` to show only *files*.
9. **(Q8)** In one or two sentences: when you open an unfamiliar codebase later and need to find where a function called `sendEmail` is defined, which exact command do you reach for, and why that one and not `find`?
