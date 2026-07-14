# What TypeScript is — a type layer, checked then erased

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 1: Why TypeScript & getting started · reading time ~20–35 min · run every example with tsx.*

You've felt the pain. A typo the language was happy to run, surfacing hours later and files away, sometimes as a crash and sometimes as silent `NaN`-shaped rot. Now here's the shape of the fix — and the good news is that it asks you to throw away almost none of what you spent two parts learning.

The single most important idea in this section is not a feature. It's a mental model about *when* TypeScript exists and *when* it doesn't — and if you get it now, before you learn a single type, everything else about TypeScript will make sense instead of feeling like magic. So we'll build to it deliberately. First: what is this thing?

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. In one sentence, what *is* TypeScript?
2. What does "a superset of JavaScript" mean — and why does it mean you already know most of TypeScript?
3. What are the two things TypeScript does with your types, and which one carries all the value?
4. What does "types are erased" mean, and what can you therefore *never* do with a type at runtime?
5. How does your Java background help here — and what's the one big difference in how TypeScript decides whether two types match?

---

## The one-sentence definition

> **You know the pain. What, in a single sentence, is the thing that fixes it?**

**TypeScript is JavaScript plus a layer of type annotations that a compiler checks before your code runs, and then deletes.**

Read that twice, because every clause earns its place. *Plus* — it adds to JavaScript, it doesn't replace it. *Annotations* — you write down the shapes you already had in your head. *A compiler checks* — a machine reads those shapes and refuses to proceed if the code contradicts them. *Before your code runs* — the catch happens at build time, moved as far left as it can go (exactly the thing the last section said you wanted). *And then deletes* — the types are gone before anything executes. That last clause is the mental model this whole section is really about, and we'll get there. Start with "plus."

---

## "A superset": you already know most of TypeScript

> **You just spent two parts on JavaScript. How much of TypeScript is new?**

Less than you'd fear. TypeScript is a **superset** of JavaScript, and that word is precise: *every valid JavaScript file is already a valid TypeScript file.* Rename `script.js` to `script.ts` and, in the normal case, it just works — TypeScript accepts all of it, because all of it is JavaScript, and JavaScript is a subset of TypeScript.

Picture two nested circles. The inner circle is everything JavaScript can express — every value, function, closure, class, `async`/`await`, and module you learned in Parts 1 and 2. TypeScript is a larger circle drawn *around* that one. Everything inside the inner circle is unchanged. The thin ring TypeScript adds around the edge is the only new material: **the type annotations** — the `: string`, the `interface`, the rest of the vocabulary you'll learn across this part.

The reassuring consequence: you are not learning a new language. You already know the language. You're learning a *notation you can add to it* — a way to write down, in the code itself, the shapes you were already tracking in your head. The runtime behavior, the semantics, the standard library, the `this` rules, the event loop — all of it is the JavaScript you already have. This is why the studio can run entirely on TypeScript without anyone "not knowing JavaScript": TypeScript *is* JavaScript, with the shapes made explicit.

---

## The two jobs: check, then erase

> **You add `: string` to a parameter. What actually happens to that annotation?**

Exactly two things happen to it, in order, and telling them apart is the key to everything.

**Job one — check.** While you (and the compiler) look at the code, TypeScript reads every annotation and every value and verifies they agree. If you declared a parameter `: string` and a caller passes a `number`, the compiler says so — by name, file, and line — and this is the entire payoff, the moved-left catch from the last section. All of TypeScript's value lives in this phase. It is a *conversation with the compiler while you write*, before anything runs.

**Job two — erase.** Once the checking is done, the compiler emits plain JavaScript — and in the process it *strips every type annotation out.* They do not survive into the output. The `.js` that actually runs looks as if you'd written it by hand in Part 1, with no idea types ever existed.

See it directly. Here is a `.ts` file:

```ts
function greet(name: string): string {
  const greeting: string = `Hello, ${name}!`;
  return greeting;
}

console.log(greet("Ada"));
```

Compile it (next section shows you how), and the JavaScript that comes out the other side is:

```js
function greet(name) {
  const greeting = `Hello, ${name}!`;
  return greeting;
}

console.log(greet("Ada"));
```

Every `: string` is *gone*. Not translated, not encoded, not hidden somewhere — deleted. The logic is line-for-line the code you'd have written anyway (the compiler may reindent and add a `"use strict";` line at the top — cosmetic); the types were scaffolding that came down once the building stood. That's why people say TypeScript "compiles to JavaScript," but "compiles" oversells it — mostly it's *erasing the types and lightly adjusting syntax*. The program underneath is yours, untouched.

---

## The mental model: types don't exist at runtime

> **If the types are gone before the code runs, what does that mean you can never do?**

This is the idea to carve into stone: **types are a compile-time-only construct. At runtime, they do not exist.** Node and the browser never see a single annotation — they run the erased `.js`, which has none. The type layer is a thing you and the compiler share *while writing and building*; the program that executes has no memory of it.

Three consequences fall straight out of this, and each one prevents a beginner mistake:

- **You can't check a type at runtime the way you might hope.** There's no operator that asks "is this value a `User`?" at runtime, because at runtime there is no `User` — the type was erased. You can still inspect the *value* with the JavaScript you already know (`typeof x === "string"`, `"name" in obj`, `Array.isArray(x)`), and later you'll learn how TypeScript reads those runtime checks to narrow types (chapter 4). But the *type itself* isn't around to be asked. Hold this — it's the entire reason that data arriving from outside your program (a `fetch` response, JSON, an env var) can't just be *labelled* with a type and trusted. You have to *validate the actual value* at the boundary, which is the pain that motivates Zod in chapter 6. A type is a promise you make to the compiler, not a guard the runtime enforces.
- **Types cost your users nothing.** They add no bytes to the shipped bundle and no work at runtime, because they aren't *in* the shipped code. The tired worry that "types make my app bigger or slower" is answered by erasure: there is nothing there to be slow. The cost of TypeScript is entirely paid at build time, by you, in exchange for the catch.
- **The compiler is advisory about *running*, strict about *checking*.** Because the output is just JavaScript, code with type errors can, by default, still be emitted and still run (you'll see this next section — the compiler flags the error but doesn't necessarily block the emit). The type error is the compiler telling you "this is wrong," not the language physically preventing execution. Keeping that straight — "a type error is a *warning at build*, not a *runtime wall*" — will save you confusion the first time a file with a red squiggle runs anyway.

If you remember one sentence from this entire chapter, make it this: **TypeScript checks your types, then throws them away.** The value is all in the check; the runtime is all JavaScript.

---

## Where your Java brain pays off — and the one big difference

> **You came up in Java, where types were mandatory and the compiler was strict. How much of that instinct transfers?**

Most of it — this is the first time in Layer 4 your Java background is a genuine head start rather than something to unlearn. In Java you couldn't declare a variable without a type; a method's signature was a hard contract; the compiler refused to build when the types didn't line up; the type doubled as documentation of intent. Every one of those instincts is *correct* in TypeScript. When you feel the reflex "the compiler should catch this before I run it" — that reflex is exactly what TypeScript restores to JavaScript. Parts 1 and 2 asked you to set that instinct aside; this part hands it back.

Two differences are worth naming so the familiarity doesn't mislead you. One you already understand from the section above; one is a flag planted for later.

**Difference one — Java's types survive to runtime; TypeScript's don't.** The JVM knows types while your program runs: a bad cast throws `ClassCastException` *at runtime*, reflection can ask an object its class, generics aside. TypeScript is the opposite — erased, gone, as you just saw. So the shape of the safety is the same (a compiler catching mismatches before you ship), but Java enforces at both compile *and* run time, while TypeScript enforces *only* at compile time. Checked like Java; erased unlike Java.

**Difference two — structural, not nominal (a flag for chapter 6).** This one is subtle and genuinely different, so just plant it now. In Java, a value is a `Dog` because it was *declared* `class Dog` (or a subtype) — membership is by *name*, decided when the class is written. That's **nominal** typing. TypeScript decides type membership by *shape*: if a value has all the properties a `Dog` requires, with the right types, then it *fits* where a `Dog` is expected — whether or not anyone ever wrote the word "Dog" near it. That's **structural** typing: *"if it has the right shape, it fits."* It's why TypeScript feels fluid where Java feels rigid, and it changes how you model data — but it's a chapter-6 conversation. For now, one sentence in your pocket: **Java asks "what were you declared as?"; TypeScript asks "what shape are you?"**

---

## The mental model to keep

> **TypeScript is JavaScript plus a type layer that the compiler *checks* and then *erases* — two jobs, and all the value is in the first.** It's a *superset*: every JavaScript file is already TypeScript, so you already know the language and are only adding a notation for the shapes. Because the types are stripped before the code runs, they don't exist at runtime — you can't ask a *value* what its *type* was, types add zero bytes and zero runtime cost, and a type error is a build-time warning, not a runtime wall. Your Java instinct that "the compiler catches shape mistakes before I ship" is exactly right and finally useful — with two twists: TypeScript's types are erased (Java's aren't), and TypeScript decides membership by *shape*, not by *declared name* (structural, not nominal — coming in chapter 6).

Next: enough theory — install the thing, run a `.ts` file, and watch the compiler catch a mistake on purpose.

---

## Exercises — show me

These make the abstract idea *visible*: you'll literally watch the types disappear. You'll need TypeScript installed — the next section walks you through it, so either skim ahead for the two install commands or come back to these after section 3. Show me the files and terminal output.

1. **(Q1, Q2)** Prove the superset claim. Take any small, *working* `.js` program you wrote earlier in Layer 4 (no type annotations, just plain JavaScript), copy it to a `.ts` file, and run it with `npx tsx yourfile.ts`. Show me it runs unchanged. Then say, in one sentence, what "superset" means in light of what you just saw.
2. **(Q3, Q4)** Watch the erasure. Write the `greet` function from this section (with the `: string` annotations) in `greet.ts`, compile it with `npx tsc greet.ts`, and open the emitted `greet.js`. Show me both files side by side and point at every place a type used to be and is now gone. This is the mental model made concrete — describe it back to me in your own words.
3. **(Q4)** Feel the runtime blindness. In a `.ts` file, write a function `describe(x: string)` that returns `x.length`. Now, *inside* the function, add a `console.log(typeof x)` and call it. Run it with `tsx`. Explain: the `: string` is how you talk to the *compiler*; `typeof x` is how you ask the *value* at runtime — why do you need the second one at all if you already told the compiler the first?
4. **(Q5)** No code — answer in your own words. Your Java brain says "the compiler catches type mistakes before I run the program." State clearly which part of that sentence is *the same* in TypeScript and which part (about *when the types exist*) is *different*, and give the one-line version of nominal-vs-structural you're keeping in your pocket for chapter 6.
