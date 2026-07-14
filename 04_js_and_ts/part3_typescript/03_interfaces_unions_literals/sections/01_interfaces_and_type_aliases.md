*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 3: Interfaces, unions & literals · reading time ~20–35 min · run every example with tsx.*

You already know how to describe an object's shape inline: `{ id: number; name: string; email: string }`. That was fine when you wrote it once. Watch what happens when a real program grows, though. The same shape shows up as a function's parameter, as that function's return type, as the element type of an array, and as a variable annotation — the same twelve words, copied four times across three files:

```ts
function sendWelcome(myUser: { id: number; name: string; email: string }) { /* ... */ }
function loadUser(id: number): { id: number; name: string; email: string } { /* ... */ }
const cache: { id: number; name: string; email: string }[] = [];
```

Now the shape changes — you add a `role` field. You're on a hunt through the codebase for every copy, and the copies you miss don't complain today; they complain three weeks from now, at runtime, in a way that's hard to trace back here. An inline object type is a shape with **no name**, and a shape with no name can't be reused, referred to, or changed in one place. This section is where your shapes get names.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What do you gain the moment you give an object shape a name instead of writing it inline every time?
2. What's the difference between `interface` and a `type` alias, and what is each best at?
3. How do you build a bigger shape out of smaller ones — `extends` and `&`?
4. What's the one-line rule most teams follow for choosing between them, and why is *consistency* the real answer?
5. How does a type get shared across a codebase, and what does `import type` mean?

---

## Naming a shape

> **You've been describing objects inline. What changes the instant you give that description a name?**

Give the shape one name and use the name everywhere:

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

function sendWelcome(myUser: User) { /* ... */ }
function loadUser(id: number): User { /* ... */ }
const cache: User[] = [];
```

Three payoffs, immediately. **One source of truth:** add `role: string` to `User` and every one of those call sites is re-checked against the new shape at once — the compiler walks you to each place that now needs updating instead of leaving you to find them. **A word to talk with:** you and I can now say "a `User`" in review, in error messages, in the next type you build. **Readable signatures:** `loadUser(id): User` says what it does; the inline version made you parse twelve words to learn the same thing.

And it's free. A named object type, like everything else in this part, is **erased at build** — `interface User` compiles to *nothing*. Run a file that contains only type declarations with `tsx` and it prints nothing and errors on nothing; the types were never there at runtime. You're adding a design vocabulary, not runtime weight.

---

## Two keywords, one job (mostly): `interface` and `type`

> **TypeScript gives you two ways to name an object shape. Why two, and are they the same?**

Here is the same `User` written both ways:

```ts
interface User {
  id: number;
  name: string;
}

type User = {
  id: number;
  name: string;
};
```

For a plain object shape, these are **all but interchangeable**. Both name the shape, both check the same way, both erase. If that were the whole story there'd be one keyword. The difference is in what *else* each can do.

**A `type` alias can name anything — not just objects.** The word "type" is literal: it aliases *any* type expression. An object, yes, but also a primitive, a function, a tuple, or a union:

```ts
type ID = string | number;              // a union (next section)
type Slug = string;                     // an alias for a primitive
type ClickHandler = (e: string) => void; // a function type
type Pair = [number, number];           // a tuple
```

`interface` cannot express any of those. An interface only ever describes an **object-like shape** (an object, or a callable/constructable thing). Ask an interface to be `string | number` and there's no syntax for it — that's simply not what interfaces are for.

**An `interface` can be re-opened.** Declare the same interface name twice and TypeScript *merges* the two declarations into one:

```ts
interface Window { myFlag: boolean; }   // adds a field to the existing Window
```

That's **declaration merging**. It's the right tool for augmenting a type someone else shipped (adding a property to the global `Window`, say). For your *own* types it's mostly a footgun — two `interface User` blocks in different files silently fusing is rarely what you meant. A `type` alias declared twice is a plain error, which for your own code is the friendlier behavior.

> If you're coming from Java, the word `interface` will tug at old habits — but a TypeScript interface is looser and different. It's a *description of a shape*, not a contract a class must announce it implements. Any object with the right fields satisfies it, no `implements` keyword required. (*Why* that works — structural typing — is chapter 6; take it on faith here.)

---

## Building bigger shapes from smaller ones

> **Real types are built up: an Admin is a User plus a couple of fields. How do you say "everything a User is, and also these"?**

Two ways, matching the two keywords.

With `interface`, you **extend**:

```ts
interface Admin extends User {
  permissions: string[];
}
```

An `Admin` now has `id`, `name`, `email` (inherited from `User`) *and* `permissions`. An interface can extend several at once — `interface Manager extends User, Auditable` fuses all of them.

With a `type` alias, you **intersect** with `&`:

```ts
type Admin = User & {
  permissions: string[];
};
```

Same result: an `Admin` with all of `User`'s fields plus `permissions`. The `&` is the **intersection** operator — "a value that satisfies both" — and it's the whole first half of the next section. For now, read `A & { ... }` as "`A`, extended with these extra fields."

Both approaches compose small, focused shapes into bigger ones instead of copy-pasting fields. That's the same instinct as composing small CSS classes rather than duplicating big ones, or small functions rather than one giant one: define `Timestamps { createdAt: string; updatedAt: string }` once and mix it into every type that needs it.

---

## The rule teams actually use

> **Two tools that overlap this much invite a fresh argument in every code review. How do teams stop bikeshedding it?**

By agreeing on a short rule and moving on. The one most teams land on:

- **Use a `type` alias for anything that isn't a plain object shape** — unions, primitives, functions, tuples. Interface can't express those, so there's no choice to argue about.
- **For object shapes, pick `interface` *or* `type` and use it consistently.** Both work. TypeScript's own handbook leans "reach for `interface` on objects until you need a feature only `type` has"; plenty of strong teams use `type` for *everything* because one keyword is simpler to teach and read. Either is defensible.

The real content of the rule is the second word: **consistently.** The failure mode isn't picking "wrong" — it's a file where `User` is an `interface`, `Admin` is a `type`, and `Session` is an `interface` again, for no reason a reader can reconstruct. That randomness is the cost. Whichever you pick, a reader should be able to predict which keyword they'll see before they scroll to it.

A fine default to adopt and never rethink: **`interface` for object shapes, `type` for everything else.** It maps cleanly onto the tools' actual strengths — but if a codebase you join does it the other way, do it their way. Consistency with the room beats your personal preference every time.

---

## Giving a type one home

> **A `User` used in five files shouldn't be defined five times. Where does it live?**

In one file, exported, and imported everywhere else — exactly like the functions you exported back in the modules chapter:

```ts
// types.ts
export interface User {
  id: number;
  name: string;
  email: string;
}
```

```ts
// mailer.ts
import type { User } from "./types";

function sendWelcome(myUser: User) { /* ... */ }
```

Note the `import type`. A regular `import { User }` also works — but `import type` says out loud, "this import is *only* a type; it disappears at build." That matters because types are erased (chapter 1): there's no `User` object to load at runtime, and `import type` guarantees the compiler emits no `import` statement for it, which keeps your build from accidentally pulling in a whole module just to reference a shape. Same idea inline when you're importing a mix: `import { sendWelcome, type User } from "./mailer"`. Prefer `import type` for type-only imports; it documents intent and prevents surprises.

This is how a real codebase stays coherent: shapes live in one place, get imported by name, and change in one edit. The four-copies-of-twelve-words problem we opened with never comes back.

---

## The mental model to keep

> **A named type is a word in your codebase's vocabulary.** Both `interface` and `type` name an object shape and both erase to nothing; only `type` can *also* name a union, a primitive, a function, or a tuple. Build big shapes from small ones with `extends` (interface) or `&` (type), give every shape a single exported home, import it with `import type` — and whichever keyword you choose for objects, use it consistently enough that a reader never has to wonder why.

Next section, the `&` you just met gets its full story — along with its far more common sibling, the union `|`, which is how you'll model nearly every value that comes in more than one shape.

---

## Exercises — show me

Work in a scratch folder with a couple of `.ts` files. For each, tell me which command answers the question: `tsx file.ts` to *run* it, `npx tsc --noEmit file.ts` to *type-check* it. They are not the same question.

1. **(Q1)** Write a function that takes an inline object `{ id: number; title: string; done: boolean }`, and use that same inline shape in two more spots (a return type and an array). Now add a `dueDate: string` field to the *definition of the shape* — as an inline type, you can't, so first pull it into a named type, then add the field there. Run `tsc --noEmit` and show me the compiler pointing at each call site that's now missing `dueDate`. One sentence: what did the *name* buy you?
2. **(Q2)** Write `interface Point { x: number; y: number }`, use it, then rewrite it as a `type Point = { ... }`. Run both with `tsx` and show me the behavior is identical (both print nothing extra — they're erased). Then write `type ID = string | number` and, below it, try to write the *same thing* as an `interface`. Show me the error, and say in one sentence why interface can't do it.
3. **(Q3)** Define `interface Person { name: string; age: number }`. Build `Admin` two ways in the same file — once as `interface Admin extends Person { role: string }` and once as `type Admin2 = Person & { role: string }`. Construct an object that's missing `age` and annotate it as each. Show me `tsc --noEmit` rejecting both the same way, naming the missing field.
4. **(Q5)** Move a type into its own `types.ts`, `export` it, and `import type` it into two other files that use it. Run the program with `tsx` to prove nothing broke. Then run `npx tsc` (letting it emit `.js`) and show me the compiled output has **no trace** of the type import — explain why in one sentence.
5. **(Q4)** State the interface-vs-type rule you're going to follow, in one sentence. Then show me a three-type file (`User`, `Admin`, some union) where you applied it consistently — and tell me how a teammate could predict which keyword each one uses without reading them.
