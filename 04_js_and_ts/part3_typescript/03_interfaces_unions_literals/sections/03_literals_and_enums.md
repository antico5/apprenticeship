*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 3: Interfaces, unions & literals · reading time ~20–35 min · run every example with tsx.*

`string` is a type that accepts any of a near-infinite set of values. But look at the string fields in a real app and most of them aren't "any string" at all — they're one of a tiny, fixed handful. An order is `"pending"`, `"shipped"`, or `"delivered"` — never `"purple"`, never `"shpped"`. A theme is `"light"` or `"dark"`. An HTTP status is `200`, `404`, or `500`, not `999`. Type any of these as `string` (or `number`) and you've thrown away everything you actually know, and invited the exact bug that knowledge would have caught:

```ts
let status: string = "shpped";   // typo. compiles fine. breaks at runtime, elsewhere.
```

That line type-checks perfectly, because `"shpped"` is a perfectly good `string`. The type is too *wide* — it permits a billion values when only three are legal. This section is about types that are **narrower than "any string"**: narrow enough to be a fixed menu that the compiler and your editor police for you.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you say "this value is *exactly* `"red"`" — and why would a type that narrow be useful?
2. How does a union of literals model a fixed set of choices, with autocomplete and typo-checking?
3. What does `as const` do, and why do you sometimes need it?
4. What is an `enum`, and why do many teams reach for a union of literals instead?
5. How do `?` (optional) and `readonly` let a shape say exactly what's true?

---

## The literal type

> **A type usually names a whole set — `string` is *all* strings. Can a type name a single value?**

Yes. A **literal type** is a type whose only legal value is one specific literal:

```ts
type Red = "red";     // the only value this type accepts is the string "red"
type Ok = 200;        // the only value is the number 200

let c: Red = "red";   // fine
let d: Red = "blue";  // error: Type '"blue"' is not assignable to type '"red"'
```

On its own, a one-value type looks pointless — why declare a variable that can only ever hold `"red"`? The power arrives the instant you combine literals with the union from the last section.

---

## Union of literals: the fixed menu

> **One literal is a curiosity. A *union* of literals is one of the most useful types you'll ever write.**

```ts
type Color = "red" | "green" | "blue";

let c: Color = "green";   // fine — one of the three
c = "purple";             // error: Type '"purple"' is not assignable to type 'Color'
c = "gren";               // error — and TypeScript often adds: Did you mean 'green'?
```

`Color` is now a **fixed menu of exactly three choices**, and three things fall out of that for free:

- **Typo-proofing.** `"gren"` isn't a member, so it's a compile error — often with a *"Did you mean 'green'?"* suggestion baked in. The `"shpped"` bug from the top of this section becomes impossible.
- **Autocomplete.** Type `c = "` in your editor and it offers `red`, `green`, `blue`. You stop guessing and stop mistyping, because the type *knows* the options.
- **Safe refactors.** Rename `"green"` to `"olive"` in the type and every use is re-checked; miss one and the compiler finds it.

The same works for numbers — `type StatusCode = 200 | 404 | 500` — and you can mix: `type Answer = "yes" | "no" | 0 | 1`. This is the everyday variant tool from the last section, with its members made concrete: `type OrderState = "pending" | "shipped" | "delivered"` is how you'd type that order field so the typo can never land.

> If you're coming from Java, this is what an `enum` buys you — a closed set of named options — but far lighter. No class, no `Color.RED`, no ceremony: the values *are* the type, and at runtime they're just plain strings.

---

## `as const`: stop TypeScript from widening

> **You put `"red"` into a variable or an object, and TypeScript "forgets" it was `"red"` and calls it `string`. Why — and how do you keep the precise type?**

This is **widening**, and it trips everyone once. Watch:

```ts
const a = "red";   // type is "red"  — a literal
let   b = "red";   // type is string — widened!
```

Why the difference? A `const` primitive can never be reassigned, so `"red"` is the most precise honest type — TypeScript keeps the literal. But `let b` *can* be reassigned to any string next line, so TypeScript widens it to `string` to stay useful. The same widening bites inside objects, which are always mutable:

```ts
const settings = { theme: "dark" };   // type is { theme: string }, NOT { theme: "dark" }
```

Because you could do `settings.theme = "whatever"` on the next line, TypeScript types the property as `string`. Now hand it to something that wants the narrow type and it breaks:

```ts
function applyTheme(t: "light" | "dark") { /* ... */ }
applyTheme(settings.theme);   // error: string is not assignable to "light" | "dark"
```

The fix is `as const` — a suffix that tells TypeScript "treat these literals as literals, and freeze it":

```ts
const settings = { theme: "dark" } as const;   // type is { readonly theme: "dark" }
applyTheme(settings.theme);                     // now fine
```

`as const` does two things: every literal inside keeps its narrow literal type (`"dark"`, not `string`), and every property becomes `readonly`. It works on arrays too — `["red", "green"] as const` becomes a `readonly ["red", "green"]` tuple of literals rather than a `string[]`. That's the standard way to write a **config object** or a fixed list and have TypeScript remember the exact values. (There's an elegant trick where you derive a union *from* such an array — `typeof colors[number]` — so the list and its type never drift; file that away, you'll want it later.)

---

## `enum`: what it is, and why teams often skip it

> **TypeScript ships a dedicated feature for "a fixed set of named constants": the `enum`. If a union of literals already does that, why does `enum` exist — and should you use it?**

An enum names a set of constants under one roof:

```ts
enum Color { Red, Green, Blue }        // numeric: Red = 0, Green = 1, Blue = 2
enum Status { Active = "active", Gone = "gone" }   // string enum: explicit values

let c: Color = Color.Green;   // you refer to members as Color.Green
```

By default members are numbered from 0; you can assign string values instead. Here's the thing that makes enum unusual: it is one of the *very few* TypeScript features that **emits real runtime code**. Nearly everything in this part erases to nothing; an `enum` compiles to an actual JavaScript object that exists at runtime. That cuts both ways — you *can* iterate its members or reverse-map a number back to a name, but you've also added runtime weight and created a value that doesn't exist in plain JSON or in the string your database hands back.

That runtime footprint is exactly why **many teams prefer a union of literals**:

- It's **fully erased** — zero runtime cost, nothing to import to reach a value.
- Its members **are just strings**, so data coming from JSON, a database, or a URL already matches the type with no conversion. An enum forces you to map `"active"` (the wire value) onto `Status.Active` (the enum value) at every boundary.
- It's **simpler to read** — `"active" | "gone"` needs no new concept beyond the two you just learned.

One honest footnote on the variant you'll see people recommend: `const enum` erases and *inlines* its values for zero runtime cost — but it breaks under the single-file transpilers most modern toolchains use (`tsx`, esbuild, and anything with `isolatedModules` on), so it's widely discouraged. Net advice: **default to a union of literals** (with an `as const` object when you also need the values at runtime), and know `enum` well enough to read it in code you inherit — because you will.

---

## Optional and `readonly`: the last two modeling dials

> **Two modifiers you met in chapter 2 are really shape-*modeling* tools. Used well, they make a type tell the exact truth about a field.**

**`?` — the field may be absent.** Mark a property optional when it genuinely might not be there:

```ts
type Contact = {
  email: string;      // always present
  phone?: string;     // may be missing
};
```

Reading `phone` gives you `string | undefined` — the optional marker *is* that union from the last section, which is why you can't use `phone` as a plain string until you've checked it's there. The discipline: mark a field optional only if it's truly sometimes-absent, and mark it required only if it's truly always-there. A shape where everything is `?` "just in case" is a shape that has stopped telling the truth — it permits every field to be missing at once, which your real data never does.

**`readonly` — the field is written once, never changed.** Put it on fields that are set at creation and must not move afterward:

```ts
type User = {
  readonly id: number;    // assigned once; never reassigned
  email: string;          // can change — user updates it
};

const myUser: User = { id: 7, email: "a@x.com" };
myUser.email = "b@x.com";   // fine
myUser.id = 8;              // error: Cannot assign to 'id' because it is a read-only property
```

> If you're coming from Java, `readonly` is `final` on a field — assign once, then locked. Like `final`, it's a **compile-time** guard: it's erased at build, so it stops *you* in the editor, not a stray runtime write from some untyped code. It's a discipline the compiler enforces, not a runtime lock (that's what `Object.freeze` is for). Reach for it on ids, `createdAt` timestamps, and anything conceptually set-once.

Put the three tools of this chapter together and a shape stops being a loose bag and becomes a precise contract: **literals** pin down closed sets, **`?`** marks what may be absent, **`readonly`** marks what's written once.

```ts
type Order = {
  readonly id: number;
  state: "pending" | "shipped" | "delivered";
  note?: string;
};
```

Read that top to bottom and it tells you the exact truth: an order has an id that never changes, a state that's one of exactly three words, and an optional note. No typo can enter `state`, no code can reassign `id`, and every reader knows `note` might not be there.

---

## The mental model to keep

> **Prefer the narrowest type that's still true.** A single **literal type** names one value; a **union of literals** turns a vague `string` into an exact menu with autocomplete and typo-checking — reach for it whenever a field is one of a fixed set. **`as const`** is how you stop TypeScript from widening those literals back to `string` in variables and config objects. **`enum`** exists and you'll read it, but it emits runtime code and fights plain data, so union-of-literals is the default. And **`?`** (may be absent) and **`readonly`** (written once) are the final two dials that make a shape state exactly what's true — no wider, no narrower.

That completes the modeling vocabulary. You can now name a shape, compose shapes, say "one of" and "both," and pin a field down to an exact menu. The next chapter answers the question every union in this chapter left hanging: once a value is `A | B` — or `"loading" | "success" | "error"` — how do you safely *use* it? That's **narrowing**, and it's where these types earn their keep.

---

## Exercises — show me

Scratch `.ts` files. Run behavior with `tsx file.ts`; surface type errors with `npx tsc --noEmit file.ts`. Watch which command answers which question.

1. **(Q1, Q2)** Write `type OrderState = "pending" | "shipped" | "delivered"` and a variable of that type. Assign it a deliberate typo (`"shpped"`). Show me `tsc --noEmit` rejecting it — read me the *"Did you mean…"* suggestion if it appears. Then in your editor, type the opening quote and show me the three autocompletions. Finally run a valid version with `tsx` and confirm at runtime the value is just a plain string.
2. **(Q3)** Write `const cfg = { retries: 3, mode: "fast" }` and a function `run(mode: "fast" | "slow")`. Call `run(cfg.mode)` and show me `tsc --noEmit` rejecting it — then explain, in one sentence, *why* `cfg.mode` is `string` and not `"fast"`. Add `as const` to `cfg`, show the error is gone, and then show me `tsc` *also* now rejecting `cfg.retries = 4` (it went `readonly`).
3. **(Q4)** Write the same three-choice set two ways: once as a string `enum`, once as a union of literals. Run both with `tsx`. Then compile with `npx tsc` (letting it emit `.js`) and show me which one produced runtime JavaScript and which erased to nothing. One sentence: when might you still reach for the enum?
4. **(Q5)** Write `type User = { readonly id: number; email: string; nickname?: string }`. Construct a valid `User`, then show me `tsc --noEmit` catching each of: (a) reassigning `id`, (b) an object that omits `email`, and (c) that reading `nickname` and calling a string method on it without a check is an error because it's `string | undefined`.
5. **(Q2)** Prove the opening bug end to end. Type a `status` field as plain `string`, assign a typo, and run it with `tsx` — show me it *runs* (types are erased; the typo sails through). Now retype `status` as a union of literals and run `npx tsc --noEmit` — show me it's *caught* before the code ever runs. One sentence: what did the narrower type buy you that `string` couldn't?
