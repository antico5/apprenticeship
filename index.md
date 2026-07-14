# Training plan — high-level index

The agreed **form** of the apprenticeship for a [TUTI graduate](../apprentice-baseline.md) on the studio's full-TypeScript stack (Next.js, Tailwind, Drizzle, Postgres, Vercel). This fixes **order and principles**, not depth — depth is a live dial the mentor turns in the room. No deadlines; understanding gates progress. Per-section detail lives in the section files; depth is filled in ad-hoc as we go.

## Operating principles

1. **One tower, climbed bottom-up.** Horizontal foundation first; per-domain verticals (frontend, data) live inside the upper rungs.
2. **Build at every rung** — even something tiny. A rung isn't "climbed" until he's made *something* with it.
3. **Pain before abstraction** (the connective tissue). Each rung's build exposes the friction the next layer removes, so every framework arrives as **relief, not magic**. (Hand-editing the DOM → React. Wiring routing/server by hand → Next. Hand-writing SQL strings → Drizzle. Manual deploys → Vercel.)
4. **Depth is a live dial** the mentor turns in the room — the form fixes the *order*, not the *depth*.
5. **Understanding gates progress, not time.**
6. **Threads, not rungs** — some things run vertically through the whole climb (see below).

## Cross-cutting concept — lead with the question, not the answer

Applies to **every learning resource we write** (exercises, explainers, challenges) at every rung. Any material must **prioritize understanding *why* something is useful**: open with the question or challenge that makes the tool obviously needed — *then* introduce the tool as the answer. Never lead with "here is `htop`, it does X"; lead with the problem and let the tool land as relief.

This is the *micro*-scale version of principle #3 (pain before abstraction): #3 sequences the *layers*; this frames every individual *tool/concept*. The learner should feel the need before they meet the tool.

Examples:

- `~` → *"How can I easily reference a file in my home from anywhere?"*
- `htop` → *"How do I know what's running and how heavy it is?"*
- `stdin` / `stdout` → *"How can I pass params/payload into a program, and capture its output?"*
- pipes `|` → *"I have one tool's output — how do I feed it into the next without a temp file?"*
- `grep` → *"How do I find the one line I care about in a huge file?"*
- `PATH` → *"I typed a command — how did the shell even know where to find it?"*

## Cross-cutting concept — write for a generic reader

All learning material is **reusable across cohorts**, so it never names a specific person. Address the reader as **"you"**, and use a **generic username** in examples (`myUser`, `/home/myUser`, owner/group `myUser myUser`) — never a real apprentice's name. Use `myUser` (not bare `user`) so the placeholder is never confused with the English word "user" in prose. (Project-tracking docs like `apprentice-baseline.md` legitimately name the actual apprentice; this rule is about the *teaching material*.)

## Section doc format

Every written section doc follows the same shape, so the apprentice always knows what they're aiming at and the mentor can verify it fast:

1. **Opens** with *"Questions you'll be able to answer"* — the lesson's goals, framed as questions (per the cross-cutting concept above).
2. **Body** teaches question-first, mental-model over trivia.
3. **Closes** with a check that mirrors the opening questions — in one of two forms, chosen by the nature of the content:
   - **Practical content → *"Exercises — show me"***: the same questions turned into simple, demonstrable terminal tasks the apprentice can **show** the mentor, so a glance tells you whether it landed. Each exercise is tagged to the question(s) it proves.
   - **Conceptual content → *"Check yourself"***: the same questions for the apprentice to answer in their own words (and bring to the next session) — when there's nothing concrete to demonstrate.

Reference examples: `sections/03_filesystem.md` (Exercises) and `sections/02_linux_vs_windows.md` (Check yourself).

## The tower (bottom → top)

```
6. PROFESSIONAL PRACTICES   collaborative git/PRs, code review, tickets,
                            testing as discipline, reading existing code
   ─────────────────────────────────────────────────────────────────
5. FRAMEWORKS & TOOLS       full-stack oriented — frontend & data taught
                            INTERLEAVED, building toward a tiny full-stack thing.
                            each introduced pain-first:
     frontend:  React ──► Next.js
     data:      SQL/Postgres ──► Drizzle
     glue:      package mgr, env/config ──► Vercel (deploy)
   ─────────────────────────────────────────────────────────────────
4. THE LANGUAGE             JavaScript (core) ──► TypeScript (types on top)
                            learned in Node (pure) AND in the browser (DOM)
   ─────────────────────────────────────────────────────────────────
3. THE WEB'S MATERIALS      HTML (structure) ──► CSS (presentation)
   ─────────────────────────────────────────────────────────────────
2. EDITOR & TEXT            code is just text; editor fluency; run a script
   ─────────────────────────────────────────────────────────────────
1. MACHINE & OS             shell, filesystem, processes; how a program runs
```

## Vertical threads (start early, deepen throughout — not their own rung)

- **Git** — saving work from the moment there are files worth saving; the collaborative side (PRs, review) matures at layer 6.
- **Terminal habit**, **English**, and the **ask-good-questions discipline** — present from day one, reinforced at every rung.

## How the axes reconcile

The horizontal foundation (OS → editor → language → frameworks → practices) is the master spine. The frontend vertical (HTML → JS → TS → React → Next) falls out naturally across layers 3→5; the data vertical (Postgres → Drizzle) runs parallel at layer 5. By the time he reaches React, everything it hides — the DOM, events, state, a typed language — is something he's already felt the rawness of. Nothing is a black box.

## Sections

Each maps to a tower layer; section files hold the per-rung table of contents.

- [01 — Machine & OS](./01_machine_and_os/index.md) — ToC + all section docs drafted ✅
- *02 — Editor & Text* — not yet drafted
- [03 — The Web's Materials (HTML & CSS)](./03_html_and_css/index.md) — full tree drafted ✅ (10 chapters, 59 lessons, ~138k words; adversarially reviewed to convergence)
- [04 — The Language (JavaScript & TypeScript)](./04_js_and_ts/index.md) — full tree drafted ✅ (3 parts, 21 chapters, 88 lessons, ~210k words; most examples compiler/runtime-verified)
- *05 — Frameworks & Tools (React/Next + Postgres/Drizzle, interleaved)* — not yet drafted
- *06 — Professional Practices* — not yet drafted

## Status

Form agreed. **Layers 1 (Machine & OS), 3 (HTML & CSS), and 4 (JavaScript & TypeScript)** are fully drafted. Remaining layers (02 Editor & Text, 05 Frameworks & Tools, 06 Professional Practices) and per-rung depth/builds/checkpoints are filled in ad-hoc as we go.
