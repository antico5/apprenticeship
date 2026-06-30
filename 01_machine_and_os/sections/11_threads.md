# Threads switched on now — the habits that run the whole climb

*Part of Layer 1 — Machine & OS · reading time ~30–60 min.*

Everything else in this layer is a **rung** — a thing you climb once and stand on. This section is different. The training plan separates *rungs* from *threads*: a rung is a step you take and leave behind; a thread is something that starts here and then runs **vertically through the entire curriculum**, getting stronger at every rung above. You don't "finish" a thread the way you finish a lesson on `grep`. You switch it on now and keep it on for years.

There are four of them, and this is the moment to turn each one on. One is a five-minute practical setup (git identity). The other three are *disciplines* — professional habits that no single command can give you, only repetition can. They feel small today. They are the difference, two years from now, between someone who can be handed a real client and someone who still needs hand-holding.

So before the list, the honest question:

> **Why bother formalizing "habits"? Can't I just pick them up as I go?**

You could — and most people do, badly. Habits picked up by accident are picked up *slowly* and often *wrong*. Naming them now, on purpose, means every one of the hundreds of small actions you'll take this month is quietly compounding in the right direction instead of a random one. That's the whole bet of this section: **point the compounding at the right target before it starts.**

---

## Questions you'll be able to answer

1. What is git, in one sentence — and why do you set up your **identity** now, long before you learn the actual git workflow?
2. What three commands configure your git identity, and how do you check they took?
3. Why commit to doing daily work in the **terminal** instead of the graphical file manager — even when the GUI feels easier?
4. Why is **English** the working language of this field, and what does "leaning into it" concretely mean?
5. What is the **ask-first-then-ask-me** rule, and why is it the single most valuable professional habit you'll build?
6. What does a **good question** contain that a bad one doesn't — and why does writing one often solve your problem before you even send it?

---

## Thread 1 — Git identity (the practical one)

Start with what git even is, because you'll hear the word constantly from here on.

> **You're about to spend weeks writing files. How do you make sure you never lose work, and can always see how something got the way it is?**

**Git** is a tool that saves **snapshots** of your work over time. Each snapshot is called a **commit** — a frozen picture of all your files at a moment you chose to save. Because git keeps every commit, you can go back to any earlier state, see exactly what changed between two points, and never truly lose anything you committed. Think of it as an infinite, intelligent undo history for an entire project, plus a logbook of *why* each change happened.

That's the one-sentence version, and for now it's all you need. The **full git workflow** — branching, committing in a disciplined way, opening pull requests, reviewing each other's code — is a big topic, and it arrives properly much later, at **Layer 6 (Professional Practices)**, once you actually have code worth collaborating on. We are **not** teaching that here.

So why touch git at all today? Because of one small thing that's annoying to fix retroactively: **attribution.**

> **When you eventually save your first commit, whose name gets stamped on it?**

Every commit records *who made it* — a name and an email. Git reads those from a configuration you set once, globally, on your machine. If you don't set it, your early commits get attributed to nothing, or to some default junk, and cleaning that up later is a chore. So we do the thirty-second setup **now**, while we're already living in the terminal, so that the day you make your first real commit it's correctly signed without you thinking about it. You're not learning git today. You're putting your name in the pen so the pen is ready.

### Setting it up

First, install git. This is a direct callback to the **packages** lesson — git comes from the same `apt` repositories as everything else:

```
sudo apt install git
```

Now tell git who you are. These two commands write your identity into a global config file (`~/.gitconfig`, a dotfile in your home — exactly the kind of plain-text config you met in the filesystem and environment lessons):

```
git config --global user.name "myUser"
git config --global user.email "myUser@example.com"
```

A few notes:

- `--global` means "for every project on this machine," not just one folder. That's what you want for identity — it's *you* everywhere.
- Use your **real name** and the **real email** you'll use professionally (here we show the generic placeholders `myUser` and `myUser@example.com`; swap in yours). The email especially matters — services that host git later match commits to accounts by email.
- The quotes matter for the name because it has a space in it. (Remember from the shell lesson: without quotes, the shell would treat the second word as a separate argument.)

Finally, verify it took. Don't assume — **check**:

```
git config --list
```

You should see your `user.name` and `user.email` in the output, among some defaults. That's the whole thread, switched on. We'll come back to git as a *practice* much later; for now it knows who you are, and that's the job.

---

## Thread 2 — The terminal habit (discipline)

This one is a promise you make to yourself, and it costs you something real today.

> **Ubuntu has a perfectly good graphical file manager. When you need to move a file, why force yourself to type `mv` instead of dragging it?**

Because **fluency comes only from repetition**, and the terminal is where the whole rest of this job happens. Every time you reach for the mouse to do something you *could* do in the shell, you skip a rep. Skip enough reps and, a month from now, the terminal still feels foreign and slow. Take every rep, even the annoying ones, and the commands sink below conscious thought — your fingers just *know*, the way they know how to type without looking at the keys. That state is called muscle memory, and it's the entire goal.

So the commitment is concrete: **for daily work — navigating folders, creating and moving and deleting files, running things, looking at what's there — default to the terminal.** Open the graphical file manager only when you have a genuine reason, not out of reflex.

Three reasons this is worth the early friction:

1. **Speed, eventually.** Right now the GUI is faster *for you* because you're new. But a fluent person does in two seconds, with a typed command, what takes ten seconds of clicking and dragging — and they do it hundreds of times a day. You're trading a slow month for fast years.
2. **It's the only option where you're headed.** When you connect to a real server later — to read logs, restart a service, see why production broke — **there is no graphical file manager.** There's no desktop at all. There's a terminal, and that's it. The fluency you build on your own laptop is the *exact* skill you'll use on machines a thousand kilometres away that you can only reach through text. (This is the "language of operations" point from the very first lesson, now made into a daily practice.)
3. **It keeps the "no black boxes" promise.** The whole curriculum is about *seeing* the machine, not hiding from it. A drag-and-drop hides what's happening; `mv old.txt new/` says it out loud. Living in the terminal keeps you honest about what your machine is actually doing — which is the instinct everything else here is trying to build.

You won't always love it. That's fine. Do it anyway, and one day soon you'll notice you reached for the terminal *without deciding to*. That's the thread paying off.

---

## Thread 3 — English (discipline)

You're reading this document in English. That is not an accident — it's the thread, already running.

> **You'll hit thousands of error messages, man pages, and Stack Overflow answers in your career. What language are they written in?**

English. Overwhelmingly, and not by a little. The `man` pages you just learned to read are English. The official documentation for every tool you'll touch — Node, React, Postgres, every library — is written in English first, and often *only* in English. Error messages print in English. Source code is written in English: keywords, variable names, the comments other engineers leave. The best answers to the problems you'll hit are discussed, by people all over the world, in English as the common tongue. And for **this** studio specifically, your clients will mostly be in the US — you'll read their tickets, their messages, their requirements, and eventually talk to them, in English.

So English isn't a "nice extra" bolted onto being an engineer. For working at the level this studio aims at, **it's part of the job itself.** A brilliant engineer who can't read English documentation is locked out of half the field.

Here's the good news, and the actual instruction: **you don't need to "study English" as a separate task. You need to stop translating.**

The habit to switch on is to **lean in** rather than route around. When you hit an English error, resist the reflex to immediately paste it into a translator — read it in English first and try to understand it as-is. When you read these lesson docs, read them in English (you already are). When you search for a solution, search in English; the results are better and there are vastly more of them. Set your *own* tools — your OS, your editor — to English where you reasonably can, so the vocabulary surrounds you.

Why does this work? Because **immersion compounds and translation doesn't.** Every English sentence you push through makes the next one a little easier, and technical English especially is a small, repetitive vocabulary — the same few hundred words (`file`, `path`, `error`, `expected`, `permission`, `failed`, `return`) appear again and again. Push through the discomfort for a few months and you stop noticing you're reading a second language at all. Translate everything instead, and you stay dependent on the crutch forever, always one step removed from the material. Reading *this* doc, right now, in English, is the immersion. You're already doing the thing.

---

## Thread 4 — The ask-good-questions discipline (the most important one)

If you internalize only one habit from this entire section, make it this one. It will do more for your career than any single tool you learn — because it's the habit that determines how fast you grow *and* how much people want to work with you.

Let's build it from the problem it solves.

> **You're stuck. Something doesn't work and you don't know why. Your mentor is one message away. Should you just ask them?**

Not yet. There's a rule, and it has a name: **ask-first-then-ask-me.** (Some people call it "rubber-duck first" or just "do your homework.") It has two steps, in order.

**Step one — try to answer it yourself.** Before you ask any human, you owe it to yourself to spend a real (but bounded) effort trying first. You already have the tools for this — they were a whole lesson:

- `man <command>` — the full manual for a tool.
- `<command> --help` — the quick version, right there in the terminal.
- `tldr <command>` — practical examples when the man page is overwhelming.
- A **focused web search** — the exact error message, in quotes, in English. Someone has almost certainly hit it before.

This isn't busywork. A large fraction of the time — more than you'd guess — the answer is right there in the first thing you check, and you've solved it yourself in two minutes instead of waiting an hour for a reply. Every problem you solve this way teaches you *how to solve problems*, which is the actual skill. A mentor who hands you every answer is, paradoxically, slowing your growth.

**Step two — if you're still stuck after a real attempt, ask. But ask *well*.** This is where most people, even experienced ones, fall down. There's a difference between a question that wastes everyone's time and a question that gets you unblocked in one reply — and it's a learnable difference.

### The anatomy of a good question

A good question has four parts. Hold this shape in your head every time you're about to ask for help:

1. **What you're trying to accomplish.** The *goal*, not just the symptom. "I'm trying to get my script to run on startup" tells the helper where you're headed, so they can spot if you're even on the right road.
2. **What you tried.** The steps you already took, including the `man`/`--help`/search you did. This proves you did step one, *and* it stops the helper from suggesting the three things you already ruled out.
3. **What you expected vs. what actually happened — with the exact error text.** Not "it broke." The *literal* output, copied and pasted. The exact error is usually the single most useful thing in the whole message; vague paraphrases throw the most valuable clue away.
4. **Your specific ask.** What, precisely, do you want? "Why does this permission error happen even though I used `sudo`?" is answerable. "Help?" is not.

### Bad question vs. good question

Watch the difference. Here's the question almost everyone asks first:

> *"hey, my script doesn't work, what do I do?"*

There is nothing to grab onto. To help, the mentor has to play twenty questions — *what script? what does "doesn't work" mean? what did you try? what's the error?* — which is slower for everyone and faintly exhausting. You've handed them your problem *and* the work of extracting it.

Now the same situation, asked well:

> *"I'm trying to make my backup script (`~/bin/backup.sh`) executable so I can run it as `backup`. I ran `chmod +x ~/bin/backup.sh` and added `~/bin` to my `PATH` in `.bashrc`. I expected typing `backup` to run it, but I get `backup: command not found`. I checked with `which backup` and it finds nothing. I ran `man chmod` and searched the error but I'm stuck. Did I miss a step in getting `~/bin` onto my `PATH`?"*

The second one is *answerable in a single reply*. The helper knows the goal, sees what you tried, has the exact error, and knows precisely what you're asking. Often they'll spot the issue instantly (here: you probably didn't `source ~/.bashrc`, so the current shell never picked up the new `PATH`). You'll notice the good question is longer — that's not a cost, it's the point. **The effort you spend writing the question is effort the helper doesn't have to spend dragging it out of you.**

### Why this is the most valuable habit you have

Three reasons, and they're worth sitting with.

1. **It respects everyone's time — including yours.** A good question gets answered in one round trip instead of five. Multiply that across a career and a team, and the difference is enormous. People remember who's easy to help, and they help those people faster and more gladly. Being easy to unblock is a genuine professional asset.

2. **Writing the question often solves the problem.** This sounds like magic and isn't. The act of laying out, in order, *what you're trying to do, what you tried, and what exactly happened* forces you to think clearly about the problem — and clear thinking is what was missing. Constantly, people start writing a careful question and realize the answer halfway through, before they ever hit send. This is the famous **rubber-duck** effect: explaining your problem out loud (even to a rubber duck on your desk) is often enough to see it. Writing a good question *is* rubber-ducking. The discipline that makes you a good question-asker also makes you a better independent problem-solver. You get both from the same habit.

3. **It's exactly how you'll be expected to operate — forever.** This isn't a training-wheels rule for apprentices. It's how senior engineers talk to each other, how you'll write to teammates, how you'll report an issue to a client. When you eventually message a US client "here's what I'm seeing, here's what I tried, here's my specific question," you'll look like a professional — because asking well *is* professionalism, made visible. You're not learning a classroom rule; you're rehearsing the real thing.

### One last thing — this is encouragement, not a scolding

Read all of the above the right way. The point is **not** "don't bother me." The point is to make you **self-sufficient** — to give you the satisfaction of solving most things yourself, and the skill to get unblocked fast on the rest. Asking for help is **not** a failure; getting stuck is normal and permanent, for everyone, at every level. The most senior engineer alive gets stuck every single day.

The goal is simply to ask for help *well* — and that is a **skill you build, not a personality you're born with.** Early on you'll forget the four parts, ask "it doesn't work," and that's completely fine — you'll get better at it the same way you'll get better at the terminal: rep by rep. When in genuine doubt, *ask* — a question asked imperfectly beats staying silently stuck for a day. We're switching this thread on now precisely so it has the most time to grow.

---

## The mental model to keep

> **Rungs you climb and leave behind; threads you switch on and carry up the whole tower. Today you switch on four: git knows your name (identity now, workflow later); the terminal is your default hands (fluency comes only from reps); English is the field's working language (lean in, don't translate); and you ask-first-then-ask-me (try `man`/`--help`/`tldr`/search, then bring a question with goal, attempt, exact error, and specific ask). None of these is finished today. All of them start today.**

The thread that matters most is the last one, because it's the engine of all the others: a self-sufficient learner who asks good questions will climb every remaining rung in this curriculum faster, with less help, and become someone a real client can trust. That's the whole destination. These four habits are how you walk toward it from day one.

---

## Exercises — show me

The concretely demonstrable part of this section is the git identity setup. **Show me the commands and their output.**

1. **(Q1, Q2)** Install git with `apt`, then set your `user.name` and `user.email` with `git config --global`. Run `git config --list` and show me your identity in the output. Then tell me, in one sentence, *why* we set this up now even though you won't learn the git workflow until much later.
2. **(Q2)** Open the file git actually wrote your config into — `~/.gitconfig` in your home directory — with `cat` or `less`, and show me your name and email sitting there as plain text. (Tie it back: this is the same kind of plain-text dotfile config you've seen all layer.)

---

## Check yourself

The other three threads are disciplines, not commands — so the check is whether you can explain them in your own words and, more importantly, whether you'll *practice* them. Bring your answers to the next session.

1. **(Terminal habit)** Give two real reasons to default to the terminal for daily work, even when the graphical file manager feels easier right now. What does "muscle memory" have to do with it?
2. **(Terminal habit)** When you connect to a real server later, what graphical tools will you have available? What does that tell you about where today's practice pays off?
3. **(English)** Name three kinds of text you'll constantly read in English as an engineer. What does "lean in rather than translate" mean in practice, and why does immersion compound while translating doesn't?
4. **(Ask-good-questions)** What are the two steps of "ask-first-then-ask-me"? List the tools you try in step one.
5. **(Ask-good-questions)** What are the four parts of a good question? Take a real moment you were recently stuck and write the good-question version of it.
6. **(Ask-good-questions)** Explain the "rubber-duck" effect in your own words — why does carefully writing out a question so often solve the problem before you send it? And: is asking for help a failure? Why or why not?
