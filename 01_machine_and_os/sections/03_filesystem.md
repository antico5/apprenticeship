# The filesystem — one big tree, and who's allowed to touch it

*Part of Layer 1 — Machine & OS · reading time ~25–40 min · have a terminal open while you read.*

On Windows you had `C:\` and maybe `D:\`. Your files lived in folders, you double-clicked to open them, and you rarely thought about *where* anything actually was. Linux is going to ask you to think about exactly that — because soon you'll be telling programs precisely which file to use, running scripts, and one day logging into a server with no graphical file manager at all, only a tree of files and the rules that protect them.

This is the map of that world.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why doesn't Linux have drive letters like `C:\` and `D:\` — and what's at the very top instead?
2. What's the difference between an **absolute** path and a **relative** path, and when do you use each?
3. What do `~`, `.`, and `..` mean?
4. How do you find out which directory you're currently in, and how do you refer to your home directory from anywhere?
5. Why does your home directory look almost empty when you know configuration is stored there — and how do you reveal the rest?
6. When you install a program, where does it go? Where would you look for its **configuration**, or for **logs** when something breaks?
7. On a system shared by many users and programs, how does it decide who can **read**, **change**, or **run** a given file?
8. How do you read a file's permissions, and how do you change them — for example, to make a script runnable?
9. What are `root` and `sudo`, and why does the system sometimes refuse you until you use it?

---

## One big tree

> **On Windows you had `C:` and `D:`. Where did the drive letters go?**

They don't exist here. This is one of the first real mental shifts.

Windows gives each disk its own separate tree with its own letter. Linux does something cleaner: there is **one single tree**, and it starts at a directory called the **root**, written as a single slash: `/`. *Everything* — every file, every folder, every program — hangs somewhere off `/`. There is no "second tree."

So what about a second disk, or a USB stick? Instead of getting its own letter, it gets **mounted** into the one tree — it shows up *as a folder* somewhere inside `/` (often under `/mnt` or `/media`). You don't switch trees; you walk into a branch. (You don't need to do any mounting now — just hold the idea: one tree, and storage devices appear as folders inside it.)

Run `ls /` and you'll see the top-level branches. They look cryptic right now. We'll decode them shortly.

```
/
├── home/      ← where users' personal files live
├── etc/       ← system configuration
├── bin, usr/  ← programs
├── var/       ← things that change, like logs
├── tmp/       ← scratch space
└── ...        ← and more
```

---

## Where am I, and how do I name a file?

At any moment, your shell is "standing" in some directory — your **current working directory** (cwd). Ask it where it is:

```
pwd          # print working directory
```

Now, the central skill of this whole section:

> **You have a file. How do you tell the computer *exactly which one*, with zero ambiguity?**

You give it a **path**, and paths come in two flavors.

An **absolute path** starts from the root `/` and spells out the full route, leaving nothing to interpretation:

```
/home/myUser/notes/todo.txt
```

That means the same file no matter where you're standing — like giving someone your full address including the country. Absolute paths are unambiguous; use them when you need to be certain, or when referring to system locations like `/etc` or `/var/log`.

A **relative path** starts from wherever you *currently are*. If your cwd is `/home/myUser`, then:

```
notes/todo.txt          # relative — resolves to /home/myUser/notes/todo.txt
```

It's like giving directions from where you're both standing: "two streets down on the left." Shorter, but only meaningful relative to your current spot. The rule is simple: **starts with `/` → absolute; anything else → relative.**

Three shortcuts make paths much faster:

- `.` means **"here"** (the current directory).
- `..` means **"one level up"** (the parent). So `cd ..` goes up; `../other/file` means "up one, then into `other`."
- `~` means **"my home directory"** — a shortcut for `/home/myUser`. This answers a daily need:

> **Your stuff lives somewhere. How do you get there instantly, from anywhere?**

```
cd ~         # straight home, from wherever you are
cd           # (cd with nothing also goes home)
ls ~         # list your home without going there
cat ~/notes/todo.txt   # reference a file in home, from anywhere
```

You move around with `cd` (change directory) and look around with `ls` (list). Get comfortable here — this is the walking-around-the-house skill you'll use thousands of times.

---

## The hidden half

> **Your home looks nearly empty in the file manager — but you *know* settings are stored there. Where are they?**

Linux hides any file whose name starts with a dot (`.`). These are called **dotfiles**, and they're almost always *configuration*. A plain `ls` won't show them — you have to ask:

```
ls -a ~      # -a = "all", including hidden files
```

Suddenly you'll see things like `.bashrc` (settings for your shell — you'll edit this one yourself in the build step of this layer). They were always there; they're just kept out of the way so your everyday view stays clean. This convention matters because **a huge amount of a developer's configuration lives in dotfiles** — your editor, your git settings, your shell. Knowing they exist, and how to reveal them, is the difference between "where is that setting?!" and just opening the file.

---

## What lives where

> **You installed a program. Where did it actually go? And when it breaks at 2am, where are the logs?**

The big tree isn't random — each top-level directory has a *job*. You don't need to memorize all of them; you need a working map so the system stops being a mystery. The ones that matter to you:

| Path | What lives there |
|---|---|
| `/home/<you>` | Your personal files. You own this; it's where you live. |
| `/etc` | System-wide **configuration**, almost all plain text. "Where's the setting for X?" usually → here. |
| `/bin`, `/usr/bin` | The **programs** themselves — `ls`, `grep`, `cat` are literal files here. |
| `/var/log` | **Logs** — the system and services write what they're doing here. First place to look when something breaks. |
| `/tmp` | **Scratch** space, wiped on reboot. Safe to throw temporary junk. |
| `/usr/local`, `/opt` | Software added outside the package manager. |
| `/dev`, `/proc` | *Virtual* — devices and live system info presented as files (remember "everything is a file"). Light touch for now. |

Here's a connection worth noticing now, because it pays off twice. The commands you type — `ls`, `cat` — are just *files* sitting in `/usr/bin`. When you type `ls`, the shell has to *find* that file. How does it know to look in `/usr/bin`? Through a setting called `PATH`, which is the very next item in this layer. So the directory map you just learned is exactly what makes the next lesson click. Nothing is magic; it's layers.

---

## Who's allowed to touch it

> **Many users and many programs share this machine. What stops you — or a misbehaving program — from reading or wrecking files you shouldn't?**

Unix was built for shared computers from day one, so **every single file has an owner and a set of permissions** baked in. This isn't bureaucracy; it's the exact mechanism that keeps real servers safe. Two questions are always attached to a file: *who owns it?* and *who's allowed to do what with it?*

Look at the answer with the "long" listing:

```
ls -l
```

You'll see lines like:

```
-rwxr-xr--  1  myUser  myUser  42  Jun 28 10:00  greet.sh
```

Read the permission block — `-rwxr-xr--` — in groups of three:

```
 -   rwx        r-x        r--
type owner(u)   group(g)   others(o)
```

- **r** = read, **w** = write (change/delete), **x** = execute (run it as a program).
- The three groups are for: the **owner**, the **group**, and **everyone else**.

So `-rwxr-xr--` means: the owner can read/write/run; the group can read and run; everyone else can only read. (`myUser myUser` tells you the owner and group.) That's the whole model — once you can read those nine letters, you understand file security on Linux.

To **change** permissions, use `chmod`. The friendliest form adds or removes a letter:

```
chmod +x greet.sh     # add the execute bit
chmod -w notes.txt    # remove write (protect from accidental edits)
```

To change *ownership*, there's `chown` (you'll use it rarely as a beginner, so just know it exists):

```
sudo chown myUser somefile
```

---

## The execute bit, and your first script

This is where permissions stop being abstract:

> **You wrote a script. You try to run it. Linux refuses. Why — and how do you fix it?**

By default a new text file isn't marked as runnable. The system won't execute a file unless its **execute bit (`x`)** is set — a safety feature, so random files can't pretend to be programs. So:

```
echo 'echo "hello from my script"' > greet.sh   # create a one-line script
./greet.sh                                  # ✗ Permission denied
chmod +x greet.sh                           # grant execute
./greet.sh                                  # ✓ runs!
```

(That `./` in front means "the file *here*" — a relative path, because for safety the shell doesn't run programs from your current directory unless you say so explicitly.) You'll lean on exactly this when you build this layer's artifact — a real little bash script. The permissions model isn't trivia; it's the gate between "a text file" and "a program."

---

## `root` and `sudo`

> **Sometimes the system flatly refuses you. What's going on, and what does `sudo` do?**

Most of the tree is *not* yours. You own `/home/myUser`, but `/etc`, `/usr/bin`, and the rest belong to the system's all-powerful administrator user, called **`root`**. Try to create a file in `/etc` as yourself and you'll be denied — which is good, because it means a mistake (or a malicious program running as you) can't quietly rewrite the system.

When you genuinely need administrator power — installing software, editing system config — you borrow it for *one command* with **`sudo`** ("do this as the superuser"):

```
touch /etc/probe.txt          # ✗ Permission denied (you're not root)
sudo touch /etc/probe.txt     # ✓ asks your password, runs as root
```

The discipline to absorb: `sudo` is a sharp tool. Used well, it's how you administer your machine; used carelessly, root can delete anything with no "are you sure?". Reach for it deliberately, not reflexively.

---

## The mental model to keep

> **The filesystem is one tree where everything has a place and a set of rules about who may touch it.** Naming a thing precisely is a *path*; the tree's branches each have a job; and every file carries its own little contract of read/write/execute for owner, group, and everyone else.

Once that picture is solid, an enormous amount of the system stops being mysterious — including the very next lesson, where you'll learn how the shell uses this tree to find the commands you type.

---

## Exercises — show me

Each of these maps to a question from the top. They're meant to be quick: do them in the terminal and **show me the result** (live, or paste the commands and their output). If you can do these cleanly, you've got this rung.

1. **(Q1)** Run `ls /`. Pick three of the top-level directories and tell me what each is for.
2. **(Q2–Q4)** From your home, create a file: `echo "hello" > ~/hello.txt`. Then `cd /tmp` and show me its contents using an **absolute** path. Then `cd ~` and show me the same file using a **relative** path. Finally, from `/var/log`, list your home directory's contents in a single command **without** `cd`-ing into it.
3. **(Q5)** Reveal the hidden files in your home, and point out `.bashrc`. Tell me what that file is for.
4. **(Q6)** Using one command, show me **where the `ls` program itself lives** on disk. Then show me what's in `/var/log`, and tell me where you'd look for system-wide configuration.
5. **(Q7–Q8)** Run `ls -l` on `hello.txt` and read its permission block out loud: who can read it, who can write it, who can run it.
6. **(Q8)** Create `greet.sh` containing `echo "hello from my script"`. Try to run it with `./greet.sh` (it should fail). Make it executable, run it again (it should work), and show me `ls -l` **before and after** so I can see the `x` appear.
7. **(Q9)** Show me that `touch /etc/probe.txt` fails as yourself, but `sudo touch /etc/probe.txt` succeeds. Then clean up with `sudo rm /etc/probe.txt`, and explain in one sentence *why* the first one failed.
