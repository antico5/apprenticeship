# Getting help — how to answer your own questions before asking a human

*Part of Layer 1 — Machine & OS · reading time ~30–60 min · keep a terminal open and run every example.*

You've now met a pile of commands — `ls`, `cd`, `chmod`, `grep`, `kill`, `export`. Each of them does far more than the one or two things you've seen. `ls` alone has dozens of options. And there are thousands of commands you *haven't* met. Nobody memorizes all of this. The difference between a junior who's stuck every five minutes and one who quietly keeps moving isn't memory — it's knowing **how to look things up on the spot**, without a person, without a browser tab even.

The machine ships with its own manual. Most beginners never open it. This lesson is about that manual, the faster ways to query it, and a habit that will matter more than any single command: **trying the obvious sources yourself before you interrupt someone.** That habit is one of the vertical threads of this whole apprenticeship — and it starts here.

---

## Questions you'll be able to answer

1. When you hit a command you don't fully understand, where's the **first** place to look — and how is that built-in manual organized?
2. A `man` page fills the whole screen and you can't scroll the normal way. How do you **move around** it, **search** inside it, and **get out**?
3. How do you read a **SYNOPSIS** line — what do the `[brackets]` and the `...` actually mean?
4. When `man` is too much, what's the **quick** way to see just how a command is used?
5. When even `man` is overwhelming and you just want a working **example**, where do you turn?
6. You know *what* you want to do but not *which command* does it. How do you search for the command itself?
7. You try `man cd` and there's no page. Why — and where's the help for commands like that?
8. What is the **"ask-good-questions" discipline**, and what should you always try *before* coming to your mentor?

---

## The manual is already on the machine

> **You're told to use a command you've half-seen — say `chmod` — and you're not sure of the exact syntax. Before you open a browser or ask anyone, what's the fastest authoritative source?**

It's already installed, and it's offline: the **manual pages**, reached with `man`. Every serious command on the system comes with one. Try it on something you already know:

```
man ls
```

Your screen fills with the official documentation for `ls`. This isn't a blog post that might be out of date or wrong for your version — it's the manual that shipped *with this exact `ls`*, on *this exact machine*. That reliability is the whole point: when you read `man ls`, you're reading the truth about the `ls` you're actually running.

Every page is laid out in the same sections, always in the same order, so once you learn the shape you can read any of the thousands of pages on the system. The ones you'll use constantly:

| Section | What it tells you |
|---|---|
| **NAME** | The command and a one-line description of what it's for. |
| **SYNOPSIS** | How to *call* it — the shape of the command line, options and arguments. The most information-dense part. |
| **DESCRIPTION** | The full prose explanation. |
| **OPTIONS** | Every flag (`-l`, `-a`, `--color`, …) and what each does. This is the part you'll scroll to most. |
| **EXAMPLES** | (When present) concrete invocations. Jump here first if it exists. |
| **SEE ALSO** | Related commands — a trail to follow when this isn't quite the tool you needed. |

You don't read a `man` page top to bottom like a novel. You learn its shape, then jump to the part that answers your question — usually OPTIONS or SYNOPSIS. To do that, you need to know how to move around, because a `man` page isn't printed to your terminal and left there. It's *opened*.

---

## Driving the pager (or: why `man` "traps" you)

> **You ran `man ls`, the screen filled up, and now your arrow keys move *the page* but typing doesn't do anything and you can't get your prompt back. What's happening, and how do you get out?**

`man` doesn't dump the whole manual into your terminal — that could be thousands of lines flying past. Instead it hands the text to a **pager**: a little program whose only job is to show you one screenful at a time and let you move through it. On Ubuntu that pager is **`less`** (you'll meet `less` again properly in the next lesson, *Inspecting & searching* — it's the same tool for reading any long file). Knowing how to drive it unlocks not just `man` but a lot of the system.

The moves you actually need:

| Key | What it does |
|---|---|
| `↓` / `j` | Down one line |
| `↑` / `k` | Up one line |
| `Space` / `f` | Forward one full screen |
| `b` | Back one full screen |
| `g` | Jump to the very top |
| `G` | Jump to the very bottom |
| `/word` | **Search forward** for `word`, then `Enter` |
| `n` / `N` | Next / previous search match |
| `q` | **Quit** — back to your prompt |

The two you'll reach for most are `/` and `q`. Say you're in `man chmod` and you only care about how to add the execute bit. Don't scroll the whole thing — search:

```
man chmod
/execute        ← press Enter; jumps to the first match
n               ← next match, if that wasn't the one
q               ← done, back to the prompt
```

That `j`/`k`/`/`/`q` muscle memory is worth burning in now. The same keys steer `less`, the same keys steer the pager that `git log` opens later, and `/`-to-search is the same instinct you'll use in your text editor. Learn it once here; reuse it for years.

> **One thing that traps every beginner at least once:** the first time `man` fills your screen, it *feels* like the terminal is frozen. It isn't. You're just inside `less`. Press **`q`** and you're out. That single fact — "if the screen is full of text and my prompt vanished, try `q`" — will save you a panicked moment more than once.

---

## Reading a SYNOPSIS

> **The SYNOPSIS line is dense and full of brackets and bars. It's the single most useful line on the page — how do you actually read it?**

The SYNOPSIS is a compact grammar for the command: it tells you, at a glance, what's required, what's optional, and what can repeat. There's a small notation, shared across essentially all Unix manuals, and once you know it you can decode any command's usage in seconds. Look at a simplified `ls` synopsis:

```
ls [OPTION]... [FILE]...
```

Read it piece by piece:

- **Plain text** (like `ls`) — type it exactly as written.
- **`[ ... ]` square brackets** — **optional**. You *may* include it, but the command works without it. `[OPTION]` means options are optional; `ls` with no options is perfectly valid.
- **`...` ellipsis** — **repeatable**. The thing before it can appear more than once. `[FILE]...` means you can pass zero, one, or many files: `ls`, `ls a.txt`, `ls a.txt b.txt c.txt` are all fine.
- **`< >` or UPPERCASE** — a **placeholder** you replace with a real value. `FILE` isn't typed literally; you put an actual filename there.
- **`|` a vertical bar** — **"or"**, a choice between alternatives (e.g. `[-a | -A]` means use one or the other, not both).

So `ls [OPTION]... [FILE]...` reads as: *"the word `ls`, then any number of options (optional), then any number of filenames (optional)."* That's why all of `ls`, `ls -l`, `ls -la /etc`, and `ls a.txt b.txt` are legal. Compare a command with a *required* argument, like `chmod`:

```
chmod [OPTION]... MODE FILE...
```

Here `MODE` and `FILE` have **no** brackets — they're required. `chmod` with nothing after it is an error, because you must say *what* permission and *which* file. The brackets are doing real work: they're the difference between "you may" and "you must." Learn to read this line and you can use a command correctly the first time, straight from its own manual.

---

## `--help` — the thirty-second version

> **You don't need the whole manual. You just forgot whether the flag is `-r` or `-R`, or you want a fast reminder of what a command takes. Opening `man` and paging through feels like overkill. Is there something quicker?**

Almost every command answers `--help` (and often the short `-h`) by printing a brief usage summary **right into your terminal** — no pager, no quitting, just a quick reference you can glance at and keep typing:

```
ls --help
grep --help
chmod --help
```

You'll see the same SYNOPSIS grammar you just learned, plus a compact list of the common options. Think of it as the difference between the full reference manual (`man`) and the cheat-card taped to the wall (`--help`):

- **`--help`** — fast, inline, the common cases. Your default when you just need a reminder. It prints and returns you straight to the prompt.
- **`man`** — complete, paged, every detail, exit codes, edge cases, examples. Reach for it when `--help` isn't enough or you want to *understand* the command, not just use it.

In practice you'll hit `--help` ten times for every time you open `man`. Both read the *same* official source; they're just two doors of different sizes into it.

(A small caution you'll occasionally meet: a handful of older commands use `-h` for something else entirely, or don't understand `--help`. If `--help` prints garbage or an error, that's your cue to fall back to `man`.)

---

## `tldr` — just show me an example

> **You open `man tar` and it's a wall of forty options. You don't want a treatise — you just want the *one line* that extracts a `.tar.gz`. Where's the "just show me how people actually use this" version?**

This is the gap `man` famously leaves: it's thorough and precise, which is exactly what makes it overwhelming when all you need is a working example. The community's answer is **`tldr`** — short, practical cheat-sheets that skip the exhaustive reference and show you a handful of the **most common real-world invocations**, with the values filled in.

```
tldr tar
```

instead of forty options, gives you something like:

```
tar          # Archiving utility

- Extract a .tar.gz archive:
    tar xf {{archive.tar.gz}}

- Create a gzipped archive:
    tar czf {{target.tar.gz}} {{file1 file2}}

- List the contents of an archive:
    tar tf {{archive.tar}}
```

That's it — the cases you'll actually need, copy-pasteable. The `{{curly braces}}` mark the parts you swap for your own values. For a huge number of everyday tasks, `tldr` is the fastest path from "what was the incantation again?" to a working command.

One catch: unlike `man` and `--help`, **`tldr` doesn't come pre-installed**. It's a separate tool you add yourself — and you'll do exactly that in the upcoming *Packages & package managers* lesson (it installs via `apt`, or later via `npm` once you have Node). For now, just file it away: when `man` is too much and you only want an example, `tldr` is the tool, and installing it is one command away. Reach for `man`/`--help` to *understand*; reach for `tldr` to *remember*.

---

## When you don't even know the command's name

> **The hard case: you know *what you want to do* — "compare two files", "see how much disk is free" — but you have no idea *which command* does it. You can't `man` something you can't name. Now what?**

You search the manuals by **keyword**. Every `man` page has that one-line NAME description, and you can search across all of them at once with `man -k` (also spelled `apropos`, "things related to"):

```
man -k "disk space"
apropos compare         # same thing, different name
```

You'll get a list of commands whose descriptions mention your keyword — your entry point into pages you didn't know existed. From there you `man` the promising one. It turns "I don't know what tool I need" into "here are five candidates," which is exactly the bridge you need.

And recall a tool from the *Environment & PATH* lesson: once you *have* a command name and want to know *which file actually runs* (or whether it's even installed), that's `type` and `which`:

```
type ls          # is it a real program, a builtin, an alias?
which grep        # the exact file on disk that runs
```

`apropos` finds you a *name*; `type`/`which` tell you *what that name really is*. Together they cover both halves of "what am I even running here?"

---

## The commands with no manual: `help`

> **You try `man cd`. Instead of a page, you get something odd — "No manual entry for cd", or a giant page about *all* shell builtins. Did you break something?**

No — you bumped into a real distinction worth understanding. Some commands aren't separate programs sitting in `/usr/bin`; they're **built into the shell itself** (`bash`). `cd` is the clearest example: it *has* to be a builtin, because changing the shell's own current directory is something only the shell can do to itself. Other builtins include `export` (which you've used), `source`, `alias`, and `pwd`.

Because builtins aren't standalone programs, they don't always have their own `man` page. The shell documents them with its *own* help command, **`help`**:

```
help cd
help export
help            # list all the builtins bash provides
```

So the lookup reflex has two branches, and `type` tells you which you're in:

```
type cd          # → "cd is a shell builtin"   → use: help cd
type grep        # → "grep is /usr/bin/grep"    → use: man grep
```

If `man something` surprises you, run `type something`. "It's a builtin" instantly explains the missing page and points you at `help` instead. No mystery — just two documentation systems for two kinds of command.

---

## The discipline this all serves

Everything above is in service of one habit that will define how you're perceived as a junior — and it's one of the named threads of this whole apprenticeship: the **ask-good-questions discipline**.

Here's the reality. When you're stuck, the instinct is to immediately ask the nearest human. Don't lead with that. Not because asking is bad — asking is essential, and you *will* ask plenty — but because the *first* thing you try shapes everything. The order that works:

1. **Read the error.** It very often tells you exactly what's wrong, in plain English. People skip past errors and ask a question the error already answered.
2. **Try `--help`** on the command. Thirty seconds.
3. **Try `man`** (or `help` for a builtin) — search inside it with `/` for your specific concern.
4. **Try `tldr`** if you just need the usage shape.
5. **Search the web** for the exact error message or the precise thing you're trying to do.
6. **Then** come to your mentor — with a *specific* question and what you already tried.

That last step is the payoff. Compare two messages:

- *"It doesn't work, can you help?"*
- *"`chmod +x deploy.sh` runs fine but `./deploy.sh` still says 'Permission denied'. `ls -l` shows the `x` bit is set. `man chmod` and a search didn't clear it up. I think it might be the directory's permissions — am I looking in the right place?"*

The second person has read the docs, formed a hypothesis, and made your job thirty seconds of work instead of twenty minutes. They will get help faster, every time, and they build a reputation as someone worth helping. **A good question is evidence that you did the work first.** That's the whole discipline: not "never ask," but "try the obvious sources, then ask something sharp."

There's a second thread riding along here, quietly. Every one of these resources — `man`, `--help`, `tldr`, almost every error message, and essentially every search result that helps you — is **in English**. This is not an accident you can route around; it's the working language of the field. The good news is that *this* is the gentlest possible place to build the muscle: `man` pages are terse and technical, not literary, and the vocabulary repeats. Read them in English, deliberately, even when it's slower at first. That's the same English-immersion thread the apprenticeship runs throughout — and reading documentation is the most useful form of it, because it pays you back immediately with a working command.

And the part that should make all of this feel worth it: **this exact instinct never stops paying off, and it never changes shape.** The thing you're practicing now on `man grep` is precisely what you'll do later when you're reading the docs for a React hook, a Drizzle query builder, or a Postgres function — and it's what you'll do when a TypeScript error or a stack trace appears and you reach to read it carefully instead of guessing. The tools get fancier (official docs sites, library READMEs, type signatures), but the move is identical: *the answer is probably written down somewhere close — look there first.* You're not just learning five commands. You're learning the single skill that makes you able to teach yourself everything above this rung.

---

## The mental model to keep

> **The machine and every tool on it come with their own documentation, and your first move when stuck is always to consult it — not a person.** `--help` for the quick reminder, `man` (driven with `j`/`k`/`/`/`q`, and read via its SYNOPSIS grammar of `[optional]` and repeatable `...`) for the full truth, `tldr` for a working example, `man -k`/`apropos` when you don't even know the command's name, and `help` for the shell's own builtins like `cd`. Run those, read the error, search the web — *then* come with a specific question. It's all in English because the field is, and this exact reflex is the one you'll still be using when you're deep in library docs and stack traces years from now.

---

## Exercises — show me

Quick terminal tasks; **show me the commands and what you saw** (live, or paste them). Each maps to a question above.

1. **(Q1)** Open `man ls`. Without reading it all, tell me which **section** you'd jump to to find out what the `-a` flag does, and which section tells you the one-line purpose of the command.
2. **(Q2)** Open `man grep`. Use `/` to search inside the page for the word `recursive`, jump to the first match, then **quit back to your prompt**. Tell me which key got you out.
3. **(Q3)** Show me the SYNOPSIS line of `man cp`. Point at one part that's **optional** and one part that's **required**, and explain how you can tell them apart.
4. **(Q4)** Run `chmod --help` and `man chmod`. In one sentence, tell me when you'd reach for each.
5. **(Q5)** Tell me what `tldr` is for and how it differs from `man` — and, since it's not installed yet, tell me which upcoming lesson you'll install it in and roughly how.
6. **(Q6)** You want a command to "compare two files" but don't know its name. Use `man -k` (or `apropos`) to find a candidate, then `man` that candidate to confirm it's what you'd use.
7. **(Q7)** Run `man cd` and `help cd`. Explain why the first behaves oddly, and use `type cd` to prove *why* `cd` doesn't have its own man page.
8. **(Q8)** Tell me, in your own words, the ordered list of things you'll try **before** asking me a question — and turn *"it doesn't work"* into a good, specific question for some problem you actually hit while doing these exercises.
