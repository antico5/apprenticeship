# Linux vs Windows — and why we build on Linux

*Part of Layer 1 — Machine & OS · reading time ~30–60 min · read this around the time you install Ubuntu.*

You have used Windows your whole life. It works. So before we ask you to shrink your disk, dual-boot, and spend the next weeks living inside an unfamiliar system, you deserve a real answer to one question:

> **Why are we doing this at all?**

Not "because real programmers use Linux" — that's a slogan, not a reason. By the end of this read you should be able to explain, in your own words, what an operating system actually is, how Windows and Linux differ in their *philosophy* (not just their looks), and why, for building and running web software, Linux is the right tool. If a friend asks you "why did you switch?", you should have a genuine answer.

Let's earn it.

---

## What is an operating system, actually?

Start with a question you've never had to ask, because Windows never made you:

> **When you double-click an icon, who actually makes that program run?**

Your computer is, physically, a pile of hardware: a CPU that executes instructions, RAM that holds data temporarily, a disk that stores things permanently, plus a screen, keyboard, network card, and so on. A program like a browser is just a file full of instructions. Something has to load that file into memory, hand it to the CPU, give it a slice of RAM, let it draw on the screen, and stop it from trampling on other programs.

That "something" is the **operating system**. It sits between the raw hardware and the programs you run, and it has two jobs:

1. **Manage resources** — decide which program gets the CPU right now, how memory is shared, who can touch which file, how data gets to the disk and the network.
2. **Offer an interface** — give programs (and you) a consistent way to ask for those resources, so a program doesn't need to know the exact model of your disk to save a file.

The core of the OS — the part that talks to hardware and arbitrates everything — is called the **kernel**. Everything else (the windows you see, the terminal, the file manager, the programs) lives in **userland**, on top of the kernel. A rough picture:

```
        YOU
         │
   programs / shell        ← userland
         │
       kernel              ← manages CPU, memory, files, devices
         │
      hardware             ← CPU, RAM, disk, network, screen
```

Both Windows and Linux are operating systems. Both have a kernel and a userland. So the difference isn't *what they are* — it's *how they were designed, and for whom*.

---

## Two different philosophies

Here's the most useful way to hold the difference in your head:

> **Windows is an appliance. Unix (and therefore Linux) is a workshop.**

A microwave is an appliance: sealed, polished, designed so you never think about what's inside. You press "popcorn" and it works. That's wonderful — *until* you need to do something the designer didn't anticipate, at which point you're stuck, because the appliance was built to be used, not understood.

A workshop is the opposite: tools hang on the wall, you can see every one of them, and the power comes from *combining* them in ways nobody planned in advance. It demands more of you, but it has almost no ceiling.

Windows grew up as a **consumer and office product**. Its goal is that a non-technical person can sit down and get work done without understanding the machine. So it hides the machine — deliberately and well.

Linux is a descendant of **Unix**, an OS created in the 1970s by and for the people who *operate* computers — programmers and system administrators. Unix came with a design creed, usually summarized as:

- Write programs that **do one thing well**.
- Make programs that **work together**.
- Make them speak a common language: **text**.

That third point sounds small and is actually enormous. Because every little Unix tool reads text and writes text, you can chain them: the output of one becomes the input of the next. You don't get a thousand features baked into one giant program; you get a hundred tiny sharp tools you **compose** into whatever you need. (You'll feel this directly when you learn pipes — `|` — in this same layer. That's the Unix philosophy in a single character.)

Keep "appliance vs workshop" in mind. Almost every concrete difference below flows from it.

---

## Differences that actually matter to you

Forget desktop wallpapers. Here are the differences that change how you work as an engineer.

### "Where is the setting for this?" — plain text vs the registry

> **If you wanted to change how a program behaves, where would you go?**

On Windows, most configuration lives in the **Registry**: a giant, central, binary database you can't meaningfully read, edited through special tools. It's an appliance's control panel — not meant for you to open.

On Linux, configuration is almost always **plain text files**, mostly under `/etc`. Want to see how the system resolves domain names? Open a text file. Want to change it? Edit the text file. You can read it, copy it, diff it, put it under version control, email it to a teammate. Nothing is hidden in an opaque blob.

This matters because **your entire job will be reading and writing text files** — that's what source code is. An OS where *everything*, including its own configuration, is just text is an OS that teaches you the right instincts.

### "Everything is a file"

Unix took the text idea further with a famous principle: **everything is a file.** Not just your documents — your devices, your running processes, even system information appear *as if* they were files in the tree. Your disk is a file under `/dev`. Information about running programs lives under `/proc`. This sounds abstract now, but it means one small set of skills (reading, writing, listing, searching files) unlocks the *whole system*. You learn one idea and it pays off everywhere.

### "How do I install software?"

> **You need a new tool. Where does it come from, and who checks it's safe?**

On Windows, the classic answer is: open a browser, find a website, download an installer, click Next, Next, Finish — and hope the site was trustworthy.

On Linux, software comes from **repositories**: curated collections of software, managed by a **package manager** (on Ubuntu, `apt`). You type `apt install something` and the system fetches it, *plus everything it depends on*, from a trusted source, and can update all of it with one command.

Hold onto this idea, because it comes back. When you reach the language layer, JavaScript's package manager (`npm`) is the *exact same concept* — a curated remote source plus automatic dependency resolution — just for code libraries instead of programs. Learn the pattern once here, and `npm` later will feel like an old friend instead of a new mystery.

### "Who is allowed to do what?"

Unix was multi-user from day one — built for many people sharing one machine — so **permissions and ownership** are baked into its core. Every file has an owner and rules about who can read, write, or execute it (you'll learn `rwx`, `chmod`, `sudo` in this layer). This isn't bureaucracy; it's the same model that protects real servers from disaster, and understanding it is part of understanding how production systems stay safe.

### "Can I see how it works?"

Windows is **proprietary and closed**: you can use it, but you can't see its source code or change it. Linux is **free and open source**: the entire system, kernel included, is open for anyone to read, modify, and run. You will probably never read the kernel's source — but the *culture* that flows from openness is what matters to you: transparency, vast public documentation, and millions of people online who have hit your exact problem and written down the answer.

---

## So why Linux for *us*, specifically?

The differences above are general. Here are the reasons that apply directly to *this* job — building and operating web software.

### 1. The servers your code will run on are Linux

This is the big one.

> **When your app is finished and a real user in another country opens it — what kind of computer is actually running your code?**

Almost certainly Linux. The overwhelming majority of web servers run Linux. The cloud runs on Linux. Docker containers are Linux. When we deploy to Vercel later, the machines executing your code are Linux. Web infrastructure is, essentially, a Linux world.

So if you **develop** on the same kind of system you **deploy** to, an entire category of pain disappears — the dreaded *"but it works on my machine!"* The closer your laptop is to the server, the fewer nasty surprises at deploy time. Developing on Linux isn't a preference; it's matching your workshop to the factory floor.

### 2. The tooling assumes a Unix world

The modern development toolchain — Node, package managers, build tools, almost everything you'll touch — was born and raised on Unix-like systems. Instructions, tutorials, and error messages assume you have a Unix shell. On Linux (and macOS, which is also Unix underneath — that's not a coincidence) these tools are first-class citizens. On Windows they've historically been the awkward guest who needs special accommodation. Working on Linux means the whole ecosystem fits you instead of fighting you.

### 3. It's a glass box, and you're here to learn

Remember the whole point of your training: **no black boxes.** You're building a mental model of how software stacks up, layer by layer, so that nothing above you is magic.

Windows hides the machine — which is exactly *wrong* for someone trying to learn how the machine works. Linux *reveals* it. You can list every running process and see how heavy each one is. You can watch a program read its input and write its output. You can follow a request from your browser all the way down. Linux is a glass box, and a glass box is the best possible classroom. The very transparency that makes Linux demanding is what makes it teach.

### 4. It's the language of operations

Eventually you'll need to connect to a real server, read its logs, see why something broke, restart a service. That work happens over a terminal, on Linux, using exactly the skills you're about to build. Learning Linux now isn't just for your laptop — it's the lingua franca of *running software in the real world*, which is the business we're in.

---

## Let's be fair to Windows

A quick but important word, because an engineer who can only praise their own tools isn't to be trusted.

Windows is **not bad**. It's superb at what it was built for: a desktop for hundreds of millions of people, gaming, and a huge universe of business and creative software that exists nowhere else. If your goal were to build desktop apps for offices, or to play the latest games, Windows would be the *right* choice and this document would argue the opposite. Tools aren't good or bad in the abstract — only good or bad *for a purpose*.

A few honest footnotes:

- **macOS** is also Unix-based, which is why so many developers use Macs — they get the Unix workshop with a polished consumer shell on top. We're using Linux because it's free, runs on the hardware you already own, and is the closest match to your deploy target.
- **WSL** (Windows Subsystem for Linux) lets you run Linux *inside* Windows. It's genuinely useful — but for *learning*, it quietly hides some of the "this is a real machine" reality we want you to feel. So we're installing the real thing.
- Yes, there's a **learning curve**. The appliance asks nothing of you; the workshop asks you to learn your tools. That cost is real, and it's exactly the investment that pays off for the rest of your career. You'll be slower for a few weeks and then faster forever.

This isn't religion. It's choosing the right tool for *our* job.

---

## Wait — what *is* "Linux," exactly?

A clarification that confuses everyone at first:

> **Is "Linux" one thing you download, like Windows?**

Not quite. Strictly, **Linux is just the kernel** — the core we drew earlier. On its own, a kernel isn't something you can sit down and use. To get a usable system you bundle the kernel together with a shell, core tools, a package manager, and usually a desktop environment. That whole bundle is called a **distribution** (a "distro").

There are many distros — Ubuntu, Debian, Fedora, Arch, and so on — all sharing the same Linux kernel but packaging different tools, defaults, and philosophies around it.

We're using **Ubuntu** because:

- it's **beginner-friendly** with sensible defaults,
- it has an **enormous community**, so when you search an error you'll find an answer,
- it's built on **Debian** and uses **`apt`** — the package manager you'll learn in this layer,
- and it's extremely common on servers, so the skills transfer straight to deployment.

So when we say "install Linux," we really mean "install Ubuntu, a distribution built around the Linux kernel."

---

## The mental model to keep

If you forget everything else, keep this:

> **Windows is a car with the hood welded shut. Linux is a car you can open, inspect, and rebuild.**

For a passenger, the welded hood is fine. For someone learning to be a mechanic — which is what you are now — you need the hood to open. Everything in your training is about opening hoods: seeing the layers, understanding how they stack, making sure nothing above you is magic. Linux is the first hood you're opening, and almost every one after it sits on top of this one.

You're not switching operating systems. You're moving from *using* computers to *understanding* them.

---

## Check yourself

Don't move on until you can answer these *in your own words* (the goal is understanding, not memorizing):

1. What two jobs does an operating system do, and what's the difference between the kernel and userland?
2. Explain "appliance vs workshop." Which is Windows, which is Unix, and why?
3. Why does it help *you specifically* that the servers you deploy to run Linux?
4. Where does software come from on Ubuntu, and what later tool (in the language layer) works the same way?
5. Someone says "Windows is worse than Linux." Why is that the wrong way to put it? Give one thing Windows is genuinely the better choice for.
6. What's the difference between "Linux" and "Ubuntu"?

If any answer is shaky, re-read that section — or better, bring the question to your next session and we'll work through it together.

---

## What's next

Now the words become real: you'll **install Ubuntu as a native dual-boot** alongside Windows, so you can choose either at startup. Then we open the hood for the first time — the filesystem, the shell, and the small sharp tools that make the workshop a workshop.
