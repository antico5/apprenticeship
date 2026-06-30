# Packages & package managers — getting software safely, and the idea behind `npm`

*Part of Layer 1 — Machine & OS · reading time ~30–60 min · keep a terminal open and run every example.*

Think about how you used to install software on Windows. You wanted a tool — say, a video player — so you searched the web, landed on *some* site, found a "Download" button (hopefully the real one and not the three fake ones around it), ran an `.exe`, clicked Next, Next, Next, and hoped the thing wasn't quietly bundling junk. And if that program needed some other library to run, *that* was your problem too: track it down, install it, repeat.

Two real anxieties hide in that story. **How do you know the software is safe?** And **who deals with everything the program itself depends on?** Linux answers both with one of the most important pieces of infrastructure on the machine — the **package manager** — and the idea behind it is the same idea you'll later meet as `npm`, the tool you'll use every single day as a developer. So this rung is doing double duty: it makes your machine manageable *and* it pre-loads a concept that's central to the rest of the tower.

---

## Questions you'll be able to answer

1. In the Windows world you hunt for installers on random websites. What's the safer model, and what problem does a **package manager** actually solve?
2. What does "**dependency resolution**" mean, and why is it the part that quietly saves you the most pain?
3. What's the real difference between `apt update` and `apt upgrade` — the classic confusion?
4. How do you **install**, **remove**, **search for**, and **inspect** a package with `apt`?
5. When you `sudo apt install` something, *where does the program go* — and why can you then just type its name?
6. What is a **repository**, and why does it matter for security who you get software from?
7. What's the difference between `apt` and `snap`, and when would you reach for each?
8. How is `npm` — the JavaScript package manager — the *exact same idea* as `apt`?

---

## The problem: getting software without the guesswork

> **You need a program you don't have yet. On Windows that meant trawling the web for an installer and trusting it. Is there a way to get software that's both easier *and* safer?**

There is, and it flips the whole model around. Instead of *you* going out to the wild internet to find software, your system already knows about a huge **curated collection** of programs — thousands of them — that have been packaged, checked, and made available from a trusted source. You don't search the web; you ask your machine, "do you have a video player?" and it fetches one from that trusted collection.

The tool that does this is a **package manager**. On Ubuntu it's called **`apt`**. You've actually already used it — back in the processes lesson, you installed `htop` with a single line:

```
sudo apt install htop
```

No website. No "Download" button. No `.exe`. One command, and `htop` was on your machine and ready to run. That command is the whole new model in miniature, and this lesson unpacks what was really happening.

A package manager does three jobs, and it's worth naming them clearly because *these three jobs are the durable concept* — far more important than any individual command:

1. **It's a gateway to a curated source.** A trusted, vetted catalog of software (called a *repository*) that someone responsible maintains — not a random download site.
2. **It resolves dependencies for you.** If the thing you want needs five other libraries to run, the package manager installs *those too*, automatically. You never hunt down a missing piece.
3. **It tracks and manages everything.** It knows exactly what's installed, can update it all to newer versions in one move, and can cleanly remove things — no leftover mess.

Hold onto those three. Every package manager you ever meet — `apt`, `snap`, and especially `npm` later — is some version of *these same three jobs*.

---

## Dependency resolution — the part that quietly saves you

The second job deserves its own moment, because it's the one that hurt the most in the old world and you may not even realize how much.

> **The program you want is itself built on other programs. Who finds and installs all of those?**

Almost no software stands alone. A tool you install probably relies on a handful of shared **libraries**, and *those* libraries might rely on still others. It's a tree of dependencies, sometimes dozens deep. In the manual-installer world, a missing piece somewhere in that tree gave you the dreaded "cannot find such-and-such library" error, and you were sent off to chase it down by hand — only to discover *it* needed something too.

A package manager makes that entire problem vanish. When you say `sudo apt install <something>`, `apt` reads what that package needs, then what *those* need, all the way down, and installs the whole tree in the right order. Watch it happen — install a program with a few dependencies and read the output:

```
sudo apt install neofetch
```

`apt` will often say something like *"The following additional packages will be installed: …"* and list things you never asked for. That's not bloat — that's `apt` doing the dependency math you used to do by hand. You asked for one thing; it quietly assembled everything that one thing stands on.

This is the single most valuable habit a package manager gives you: **you describe *what* you want, and the system figures out *everything that implies*.** Keep that sentence in your head. When you reach `npm` later and type `npm install` and watch a flood of packages appear that you didn't list, you'll recognize it instantly — it's this, exactly this.

---

## `apt` in practice

Time to actually drive it. There's a small handful of commands, and they map directly onto the three jobs above.

### `update` vs `upgrade` — clearing up the classic confusion

These two trip up *everyone* at first, because the names sound like they do the same thing. They do not. Understanding the difference is the single most useful thing in this whole section.

> **You want the newest versions of your software. Which command actually does that?**

The key is that `apt` keeps a **local list** of what's available in the repositories — names, versions, where to fetch them. That list can go stale. So there are two separate steps:

```
sudo apt update     # refresh the LISTS — "what's out there, and at what version?"
sudo apt upgrade    # actually INSTALL newer versions of what you have
```

- **`apt update`** does *not* install or change a single program. It just goes out to the repositories and refreshes `apt`'s local catalog of what exists and what the latest versions are. Think of it as updating the *menu*, not the *meal*.
- **`apt upgrade`** then looks at everything you have installed, compares it against that freshly-updated menu, and downloads and installs the newer versions. This is the step that actually changes your software.

The mnemonic that sticks: **`update` updates the *list*; `upgrade` updates the *programs*.** And because `upgrade` is only as good as the list it reads from, the normal ritual is to run them back-to-back:

```
sudo apt update && sudo apt upgrade
```

(The `&&` means "run the second command only if the first succeeded" — you'll see that little operator constantly.) Run that occasionally and your whole system stays current with one line. Compare that to clicking "check for updates" in a dozen separate Windows programs.

> Notice the `sudo` on every one of these. Refreshing system catalogs and installing system software is administrator work — it touches directories that belong to `root`, not to you (remember `/usr/bin` and friends are *not* in your home). That's exactly the deliberate, borrow-it-for-one-command use of `sudo` from the filesystem lesson. Searching and inspecting, below, *don't* need `sudo` — they only read.

### Installing, removing, and inspecting

The rest of the everyday toolkit:

```
apt search <term>      # find packages whose name/description match <term>
apt show <package>     # detailed info: what it is, version, size, dependencies
sudo apt install <package>   # install it (and its dependencies)
sudo apt remove <package>    # uninstall it, but LEAVE its config files behind
sudo apt purge <package>     # uninstall it AND delete its config files
```

A few things worth internalizing:

- **`search` before you install.** Don't guess the exact package name — ask. `apt search markdown` will show you what's available and how each is described. It's the catalog, searchable.
- **`show` before you commit, when curious.** `apt show htop` tells you what it is, who maintains it, how big it is, and — usefully — what it depends on. It's how you peek before pulling.
- **`remove` vs `purge` is a real distinction.** `remove` takes the program away but leaves its configuration files on disk (handy if you'll reinstall and want your settings back). `purge` wipes the config too — a true clean slate. When you've made a mess and want it *gone*, `purge` is the one.

Try the read-only ones right now (no `sudo` needed, nothing changes):

```
apt search htop
apt show htop
```

You'll see `htop` described, versioned, and sized — the same `htop` you installed two lessons ago, now visible as a managed entry in the catalog rather than a mystery binary.

---

## Where did the program actually go?

Here's the question that closes a loop we deliberately left open in the last two lessons.

> **You ran `sudo apt install htop` and then just typed `htop` and it worked. No path, no clicking an icon — how did the shell even *find* it?**

Recall two things you already know:

- From the **filesystem** lesson: installed programs are just *files*, and the system ones live in directories like `/usr/bin`. `ls`, `cat`, `grep` are literally files sitting there.
- From the **Environment & PATH** lesson: when you type a bare command, the shell searches the directories listed in `PATH`, left to right, for a matching executable — and `/usr/bin` is on `PATH`.

Now put them together. When `apt` installs a system package, it places the program's executable into a directory like **`/usr/bin`** — *which is already on your `PATH`*. That's the entire trick. Prove it to yourself:

```
which htop        # /usr/bin/htop   — apt put it there
```

So the chain is: **`apt install` → file lands in `/usr/bin` → `/usr/bin` is on `PATH` → the shell finds it when you type its name.** This is precisely why, in the PATH lesson, "I installed it with `apt` and it just works" was contrasted with "I installed it somewhere custom and got `command not found`." The package manager's quiet courtesy is that it puts programs *exactly where the shell already looks*. No `PATH` editing, no fuss — that's a big part of what makes `apt` feel effortless.

(File that away too: later, when a language's package manager installs a command-line tool *somewhere else* and you get `command not found`, you'll know the cause immediately — wrong directory, not on `PATH` — and you already know the fix from the last lesson.)

---

## Repositories — *why* curation is the whole point

We've leaned on the word "trusted" a few times. Let's make it concrete, because this is the security half of the opening question.

> **`apt` fetches software from somewhere. Where, exactly — and why should you trust it more than a random download site?**

`apt` doesn't pull from the open web. It pulls from a defined set of **repositories**: servers, maintained by your Linux distribution (Ubuntu) and other vetted parties, holding packages that have been built, reviewed, and **cryptographically signed**. Your system keeps a list of which repositories it trusts (it lives under `/etc/apt/`, in keeping with "system config lives in `/etc`" from the filesystem lesson), and it will refuse packages that aren't properly signed by a source on that list.

Why this matters, stated plainly: in the old model, *you* were the security check — you, eyeballing a website, deciding if a download looked legit. With repositories, that judgment is made once, carefully, by people whose job it is, and then enforced automatically by cryptography on every install. You're not trusting a URL; you're trusting a curated, signed catalog. That's a categorical upgrade in safety, and it's why `sudo apt install` is something you can do casually where double-clicking a random `.exe` was always a small gamble.

The lesson generalizes far beyond Linux: **a package manager is only as trustworthy as the repository behind it.** Hold that thought — it's exactly the lens you'll want when we get to `npm` and the question of trusting code from the internet comes roaring back, bigger than ever.

---

## `apt` vs `snap` — two flavors of "install"

Ubuntu ships a second package manager alongside `apt`, called **`snap`**, and you'll bump into it, so here's a light orientation — just enough to know which is which.

> **If `apt` already installs software, why is there a second tool doing the same job?**

They make different trade-offs:

- **`apt`** installs **system packages** built specifically for your version of the distribution. They're lean and they *share* libraries — if ten apt programs all need the same library, it's installed once and shared. The downside: a package has to be built and packaged for your particular distro, and it leans on the system having compatible libraries.

- **`snap`** installs **self-contained bundles**. A snap ships with *its own copy* of (almost) everything it needs, sealed in and **sandboxed** (isolated from the rest of the system for safety). That makes a snap bigger on disk and slower to start, but it runs the same on any distro and can't easily collide with your system's libraries. It's the "bring your own everything" approach.

```
snap list                    # what snaps are installed
sudo snap install <name>     # install a snap
```

The rough rule of thumb for now: **prefer `apt` for normal system tools** (smaller, faster, the native way), and you'll occasionally use `snap` for big self-contained desktop apps that ship that way. You don't need to agonize over the choice — just don't be surprised that both exist, and understand that they're two answers to the *same* question of "how do I get software safely," trading size against isolation. The underlying *concept* — curated source plus managed install — is identical.

---

## The big payoff: `npm` is this exact idea

Now the part this whole lesson has been quietly building toward — and it's the reason package managers earned a full rung this early.

> **You're going to write JavaScript, and real programs are built from thousands of small reusable libraries written by other people. How will you get those libraries, safely, with all *their* dependencies, into your project?**

You already know the answer. You've known it since the first paragraph. The JavaScript world has a package manager called **`npm`**, and it is the *same three jobs*, point for point:

| The concept | `apt` (system programs) | `npm` (code libraries) |
|---|---|---|
| A curated remote source | Ubuntu **repositories** | the **npm registry** (npmjs.com) |
| Dependency resolution | installs the libraries a program needs | installs the libraries your code needs, all the way down |
| Manage / update / remove | `apt install` / `upgrade` / `remove` | `npm install` / `npm update` / `npm uninstall` |

When you later type:

```
npm install some-library
```

it will reach out to a curated registry, fetch that library *and everything that library depends on*, and drop the whole tree into your project — and you'll watch a list of packages you never explicitly asked for scroll by. If you'd never seen `apt`, that flood would feel like mysterious magic. But you *have* seen `apt`. You'll recognize every part of it: curated source, automatic dependency resolution, one command. **`npm install` will be an old friend wearing new clothes, not a new mystery to decode.**

There are real differences in the details — `npm` installs into your *project folder* rather than system-wide, and the trust question (who vetted these libraries?) is sharper because the registry is more open than a distro's repositories. But the *shape of the idea* is identical, and you're learning that shape right here, at the shell, where it's simplest. That's the entire point of teaching it now: meet the pattern once, recognize it forever.

---

## The mental model to keep

> **A package manager is a curated remote source plus automatic dependency resolution plus clean install/update/remove. You say *what* you want; it figures out *everything that implies* and fetches it safely from a trusted, signed repository — dropping system programs into `/usr/bin`, which is already on your `PATH`, which is why you can then just type their name. `apt update` refreshes the *list*; `apt upgrade` updates the *programs*. And this exact idea — curated registry + dependency resolution — is `npm`, the tool you'll live in as a developer. Learn the pattern here; recognize it everywhere.**

---

## Exercises — show me

Quick terminal tasks; **show me the commands and their output.** Each maps to a question above.

1. **(Q1, Q6)** In one or two sentences, explain to me — in your own words — why installing with `sudo apt install` is *safer* than downloading an installer from a website. Use the word "repository."
2. **(Q3)** Run `sudo apt update`, then `sudo apt upgrade`. Watch the output and tell me, in your own words, what each step did and how they differ. (If `upgrade` says nothing needs updating, that's fine — explain why that's still a meaningful result.)
3. **(Q4)** Use `apt search` to find a command-line tool you don't have yet (try a text tool like `tree` or `ncdu`). Then `apt show` it and tell me what it does and how big it is *before* installing it.
4. **(Q2, Q4)** Install that tool with `sudo apt install`. In the output, point to any **additional packages** `apt` decided to install alongside it, and tell me what that demonstrates about dependency resolution.
5. **(Q5)** For the tool you just installed, run `which <tool>` to show me where its file landed. Then explain the full chain: why can you now type the tool's bare name and have the shell find it? (Name the directory *and* the mechanism.)
6. **(Q4)** Remove the tool again with `sudo apt remove`. Then tell me the difference between what `remove` did and what `purge` would have done.
7. **(Q7)** Run `snap list`. In one sentence each, tell me the core trade-off between an `apt` package and a `snap` package.
8. **(Q8)** Without running anything: explain to me how `npm install` (which you haven't used yet) is the *same idea* as `sudo apt install`. Name the three jobs a package manager does and map each one onto `npm`.
