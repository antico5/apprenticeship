# The types you don't write — inference, and typing the edges

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 1: Why TypeScript & getting started · reading time ~20–35 min · run every example with tsx.*

Here's the fear your Java background might be quietly whispering: *"So now I have to declare a type for everything again. Back to `int this`, `String that`, a type on every variable, ceremony everywhere."* If that were true, TypeScript would be a hard sell — all of Java's paperwork bolted onto JavaScript.

It isn't true, and this section is the good news. TypeScript writes most of your types *for you*, by reading your code and figuring out what the types must be. Your actual job is far smaller than Java trained you to expect: annotate a handful of specific places — the *edges* — and let the compiler infer everything in between. Get this habit right and TypeScript feels less like Java's paperwork and more like a very sharp assistant who already knows what you meant.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and at the end, you'll prove it.

1. If TypeScript knows the type of `let n = 5` without being told, how much do you actually have to annotate?
2. What is type *inference*, and where does it flow — variables, return values, the results of array methods?
3. Which places should you *always* annotate by hand, and why can't inference cover them?
4. Why is annotating everything (the Java reflex) a bad habit in TypeScript, not a virtue?
5. What is `any`, when does it sneak in, and why is `strict` mode the thing that stops it?

---

## Inference: the compiler already knows

> **You write `let n = 5` with no type annotation. Does TypeScript treat `n` as "anything"?**

Not at all — it reads the `5`, sees a number, and gives `n` the type `number`, exactly as if you'd written `let n: number = 5`. This is **type inference**: TypeScript deduces a type from the value you assigned, without you saying a word. Hover over `n` in your editor and it'll tell you: `let n: number`. You didn't type that; the compiler worked it out.

And the inferred type is *real* — it's not a placeholder, it's a full commitment. Try to break it:

```ts
let n = 5;      // inferred: number
n = "hello";    // error: Type 'string' is not assignable to type 'number'.
```

You never wrote `: number` anywhere, yet the compiler enforces it — because inference gave `n` a genuine type the moment you assigned `5`, and reassigning a string violates it. Run that through `npx tsc --noEmit` and you get the error. This is the whole trick: **you get the safety without writing the annotation.**

A small, useful wrinkle to file away (chapter 3 unpacks it): `let` and `const` infer differently. `let x = "hi"` infers the general type `string` — sensible, since `let` means "this may be reassigned to some other string." `const x = "hi"` infers the *literal* type `"hi"` — the exact value — because a `const` can never be anything else. You don't need to act on this yet; just notice that inference is *smart about context*, not a blunt lookup.

---

## Inference flows: return values, array elements, chains

> **Fine, it infers a variable from `5`. Does it stop there, or does it keep going?**

It keeps going — inference *flows through your code*, and this is what makes it powerful rather than a party trick. Three places you'll see it constantly:

**Return types are inferred.** You annotate what goes *in*; the compiler figures out what comes *out*:

```ts
function double(x: number) {
  return x * 2;
}
```

You wrote `x: number` and stopped. TypeScript computes the return type itself: `x` is `number`, `x * 2` is `number`, so `double` returns `number`. Hover it — `function double(x: number): number` — even though you never typed the `: number` after the parentheses. The contract is complete, and you wrote half of it.

**Array element types flow into the methods you call on them.** This is inference at its most satisfying:

```ts
const nums = [1, 2, 3];        // inferred: number[]
const doubled = nums.map((x) => x * 2);   // x is number; doubled is number[]
```

You annotated *nothing*. TypeScript saw `[1, 2, 3]`, inferred `number[]`, and then — because `.map` on a `number[]` calls its function with a `number` — inferred that `x` is `number`, which makes `x * 2` a `number`, which makes `doubled` a `number[]`. If you'd written `x.toUpperCase()` inside that `map`, the compiler would object on the spot: numbers have no `toUpperCase`. All of that safety, zero annotations. The types you learned to write by hand in Java are, here, mostly *consequences the compiler works out* from the few facts you did state.

**Objects infer their shape.** Build a `myUser` and TypeScript reads its shape straight off the literal:

```ts
const myUser = { name: "Ada", age: 36 };   // inferred: { name: string; age: number }
myUser.nmae;   // error: Property 'nmae' does not exist on type '{ name: string; age: number; }'.
```

And there it is — the typo from section 1, the one plain JavaScript ran without complaint, caught at write-time from a type *nobody wrote*. The compiler inferred the shape of `myUser`, and `nmae` isn't in it. This is the moved-left catch, paid for entirely by inference.

---

## The discipline: type the edges, trust the middle

> **If the compiler infers so much, when do you actually reach for an annotation?**

At the **edges** — the boundaries where a value enters your code and inference has nothing to read. Inside, in the middle, you trust inference. That single rule — *type the edges, trust the middle* — is the whole discipline, and it's what keeps TypeScript from turning into Java's paperwork. Three edges are worth naming:

**1. Function parameters — always.** Look back at `double(x)`. TypeScript inferred the *return* from the body, but it could not infer the *parameter*, and the reason is fundamental: a parameter's value comes from whoever *calls* the function, possibly in another file, possibly not written yet. The compiler is reading the function's *definition*; the callers aren't in front of it. There's nothing to infer from, so you must state it. **Parameters are the number-one place you annotate by hand.** Everything else in a function's signature can often be left to inference; the inputs cannot.

**2. External data — always, and with suspicion.** Anything crossing into your program from the outside world — a `fetch` response, parsed JSON, an environment variable, a form submission — arrives with a type TypeScript *cannot* know, because it wasn't produced by code the compiler read. TypeScript's honest label for "a value whose type I genuinely can't know" is `unknown`, and you'll see it land on exactly these boundaries. You can't just *assert* what shape that data is and move on — recall the erasure lesson from section 2: the type is gone at runtime, so a label is a promise, not a check. You have to *validate the real value* at the boundary before you trust it. That validation pain is precisely what motivates Zod in chapter 6; for now, just register that **the untyped outside world is an edge, and the biggest one.**

**3. A function's return type — sometimes, on purpose.** Inference will hand you a return type for free, and inside your own module that's usually fine. But at an important boundary — a function other code depends on, a public API of a module — you may annotate the return type *deliberately*, as a contract you want the compiler to enforce *on you*. If the body accidentally starts returning the wrong shape, you want the error *inside* this function, not scattered across every caller. That's not ceremony; it's pinning down the contract at the seam that matters. Use it with judgment, not reflex.

Everything *between* the edges — local variables, intermediate values, the results of maps and filters, most private return types — you leave to inference. `const total = price * quantity` needs no `: number`; the compiler knows, and it can't drift, because it's computed fresh from the code every build.

---

## Why annotating everything is a *bad* habit here

> **Java made you write a type on every variable and it felt responsible. Why is that same reflex a smell in TypeScript?**

Because a redundant annotation is worse than no annotation — it's noise *and* a maintenance liability. Look at what your Java reflex produces:

```ts
const n: number = 5;                    // the ': number' is pure noise — inference already knew
const name: string = myUser.name;       // redundant; myUser.name is already string
```

Two problems, both real:

- **It's noise that buries the signal.** When *every* line carries a type, the eye stops seeing them — and the few annotations that genuinely matter (the function parameters, the boundary types) drown in a sea of ones that just restate the obvious. Good TypeScript is *sparse* on purpose: the annotations that survive are the ones that carry information, so they stand out.
- **It's a second thing to keep in sync — that can rot.** Write `const total: number = price * quantity`, later change the computation so it returns something else, and now you've got an annotation *lying* about the value — or a spurious error to chase, from a type you pinned by hand for no reason. Inference can't drift, because it's *re-derived from the code on every build*. A hand-written annotation is a claim you now have to maintain. Every redundant one is a small liability with no upside.

This is the rare, genuine place where TypeScript is *nicer* than the Java you came from, not just different: Java made you pay the annotation tax everywhere; TypeScript collects it only at the edges and hands you the safety in the middle for free. The instinct to write `: number` on a local variable is a habit to *un*learn. If the compiler already knows, let it know.

---

## When inference fails: `any` creeps in (teaser for chapter 2)

> **What happens when TypeScript genuinely can't work out a type — does it error, or does it quietly give up?**

Left to itself, it can quietly give up, and the shape of "giving up" is a type called **`any`**. `any` means "turn off type-checking for this value" — it's the escape hatch that opts a value *out* of the whole system. And the dangerous part is how it sneaks in without you asking. The classic route is a function parameter you *forgot* to annotate:

```ts
function greet(name) {     // no annotation — what is `name`?
  return name.toUpperCase();
}
```

TypeScript can't infer `name` (parameters come from callers, remember — nothing to read), so absent any instruction, it would fall back to `name: any` — and now `name.toUpperCase()`, `name.whatever()`, `name * 5`, *anything* goes unchecked, because `any` disables the checking. You've quietly punched a hole in the type system exactly where you meant to be safe. Worse, `any` is *contagious*: values derived from an `any` tend to become `any` too, so one forgotten annotation can bleed checking-off-ness through a whole chain.

This is where `strict` mode — the `tsconfig` line from the last section — earns its keep. With `strict` on, one of the checks it enables (`noImplicitAny`) turns that silent giving-up into a *loud error*: "Parameter 'name' implicitly has an 'any' type." The compiler refuses to let `any` sneak in by accident; if you ever truly want it, you have to write `: any` yourself, out loud, on purpose. That's the entire reason "turn on `strict` and never turn it off" is the rule — it converts inference's silent failures into visible ones you're forced to address.

`any`, and its safer sibling `unknown` (the honest "I don't know this type" you met at the boundary above), and a couple of other special types, are the subject of the next chapter. For now, the one-line version: **inference is a brilliant guesser, but when it can't guess it falls back to `any` and stops protecting you — and `strict` is what makes that fallback loud instead of silent.**

---

## The mental model to keep

> **TypeScript infers most of your types by reading your code — a variable from its value, a return from its body, an array's elements straight into the `.map` you call on them — so a huge share of the safety costs you *zero* annotations, and the inferred types are real and enforced.** Your job shrinks to the **edges**, where inference has nothing to read: function *parameters* (always — they come from callers the compiler can't see), *external data* (always, and validate it — it's `unknown` and the outside world is the biggest edge), and *chosen return types* at boundaries that matter. Everything between the edges you leave to inference — annotating it is noise that buries the real annotations and a claim that can rot. The reflex to type every local, imported from Java, is a habit to drop: here, TypeScript is genuinely *less* paperwork. And when inference can't figure a type out it quietly falls back to `any`, which switches checking *off* — so you run `strict` mode, which turns that silent surrender into a loud error you have to answer.

That closes chapter 1: you know *why* types (the pain), *what* TypeScript is (checked, then erased), *how* to run it (`tsc`, `tsconfig`, `tsx`), and *how little* you actually have to write (inference at the edges). Next chapter opens the vocabulary — the actual basic types, and `any`/`unknown`/`never`/`void` in full.

---

## Exercises — show me

Do these in your `ts-lab` project. Run code with `npx tsx`, and check types with `npx tsc --noEmit` (or watch your editor). Show me the code and the output or errors.

1. **(Q1, Q2)** Prove inference is real. Write `let n = 5;` with **no** annotation, then on the next line `n = "hello";`. Run `npx tsc --noEmit` and show me the error. In one sentence: where did `n`'s type come from, if you never wrote one?
2. **(Q2)** Watch inference flow. Write `const nums = [1, 2, 3];` and `const doubled = nums.map((x) => x * 2);`, then deliberately add `x.toUpperCase()` inside the map. Show me the compiler's complaint, and explain the chain: how did TypeScript know `x` was a number when you never said so?
3. **(Q3)** Type an edge, catch the section-1 bug. Write a function `greet(name: string)` that returns `name.toUpperCase()`, and a `myUser = { name: "Ada" }` object. Then reference `myUser.nmae` (the typo). Run `npx tsc --noEmit` and show me the error — the one plain JavaScript ran silently in section 1, now caught from a type you never wrote.
4. **(Q4)** Feel the noise. Write the same short program twice: once over-annotated in the Java reflex (`: number` / `: string` on every local variable), once with annotations *only* on function parameters and inference everywhere else. Show me both. Which reads better, and which annotation in the first version would actually *lie* if you later changed a computation?
5. **(Q5)** Make `any` loud. In a file with `strict: true`, write `function greet(name) { return name.toUpperCase(); }` with **no** annotation on `name`. Run `npx tsc --noEmit` and show me the `implicitly has an 'any' type` error. Then add `: string`, show it passing, and tell me in one sentence what `strict` just did for you and why you'd never turn it off.
