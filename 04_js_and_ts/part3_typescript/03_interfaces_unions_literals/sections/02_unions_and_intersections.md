*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 3: Interfaces, unions & literals · reading time ~20–35 min · run every example with tsx.*

Reality does not hand you clean single types. A user's middle name is a `string`, or it's absent. An id arrives as a `number` from the database and as a `string` from the URL. A `fetch` gives you the data you asked for, or an error instead. Every type you've written so far names exactly one shape — `string`, `User`, `number[]` — and each one quietly claims "this value is always precisely this." That claim is often a lie, and a type that lies is worse than no type: it lets you write `middleName.trim()` on a value that's really missing, and TypeScript, believing your annotation, waves it through.

What you're missing is the word **or**. This section is that word — the union type — plus its rarer opposite, the intersection.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you type a value that could be one of several types — `string | null`, `number | string`?
2. What can you actually *do* with a union value before you know which member you're holding?
3. What is an intersection `A & B`, and when do you want "both" instead of "one of"?
4. Why does `|` give you *fewer* capabilities while `&` gives you *more* fields — isn't that backwards?
5. Why are unions the honest way to model optional and multi-shape data?

---

## "One of": the union type

> **Your value is a string, or it's `null`. How do you say "or" in a type?**

A vertical bar between the alternatives:

```ts
let middleName: string | null;      // a string, or explicitly nothing
let id: number | string;            // a DB number or a URL string
let response: User | ApiError;      // the data, or an error
```

`A | B` reads "one of: `A`, or `B`." The value is *exactly one* of the members at any moment — never both, never a blend. You can list as many as you need: `string | number | boolean`. This one operator is, in day-to-day TypeScript, the single most-used tool in the whole language, because almost every interesting value is "one of" something:

```ts
function findUser(id: number): User | null {
  // returns the user if found, or null if there's no such id
}
```

That return type is a small act of honesty. `findUser` sometimes finds nothing, and `User | null` says so at the signature, where every caller must reckon with it — instead of returning a bare `User` that's secretly sometimes `null` and blows up whoever trusted it.

> If you're coming from Java, this is genuinely new. Java has no real union type (until very recent sealed-type machinery), so you reach for `Optional<User>` for the null case, or an `Object` you downcast for the "one of several" case — both heavier and both opt-in. `User | null` and `number | string` say exactly what's possible right in the type, with no wrapper to unwrap.

---

## What a union lets you do (and what it won't, yet)

> **You're holding a `string | number`. Can you call `.toUpperCase()` on it?**

No — and the reason is the whole point of unions. When a value might be a `string` *or* a `number`, the only operations TypeScript will let you do are the ones that are safe for **every** member. `.toString()` exists on both, so it's allowed. `.toUpperCase()` exists only on `string`, so:

```ts
let x: string | number = getValue();
x.toString();      // fine — both string and number have it
x.toUpperCase();   // error: Property 'toUpperCase' does not exist on type 'number'
```

Read that error closely: it complains about `number`, the member that *lacks* the method. TypeScript is protecting you from the case where `x` is a number at runtime and you call a string method on it — exactly the crash a dynamic language would let you walk into. The union is doing its job: it refuses to pretend it knows which one you've got.

To *unlock* the string-only or number-only capabilities, you have to prove which member you're holding — check `typeof x === "string"`, and inside that block TypeScript lets you treat `x` as a `string`. That checking-and-unlocking move is called **narrowing**, and it is the entire next chapter. Don't reach for it in depth yet. For now, just *feel* the constraint, because the constraint is the feature: a union hands you only what's safe until you've earned more.

---

## "Both": the intersection type

> **Sometimes you don't want "one of." You want a value that is a `Person` **and** carries employee fields. That's `&`.**

You met `&` in the last section as the way a `type` alias composes shapes. Here's its real name and meaning — the **intersection** operator, "a value that satisfies both":

```ts
type Person = { name: string; age: number };
type Employee = Person & {
  employeeId: number;
  department: string;
};
```

An `Employee` has *all* of `Person`'s fields (`name`, `age`) *and* the two new ones. To be a valid `Employee`, a value must satisfy both halves at once — miss `age` or miss `department` and it's not an `Employee`. In practice you'll almost always use `&` exactly like this: to **merge object shapes** into a richer one, the `type`-alias counterpart to `interface … extends`.

```ts
const e: Employee = {
  name: "Ada", age: 36,          // the Person half
  employeeId: 7, department: "R&D", // the extra half
};
```

---

## The part that feels backwards

> **Union of types = *fewer* things you can do. Intersection of object types = *more* fields you have. Everyone reads that as backwards once. Here's why it's exactly right.**

Line the two up:

- `A | B` (**union**) — the value might be `A`, might be `B`. So you can only rely on what **both** guarantee → the *common* capabilities → **fewer** operations available.
- `A & B` (**intersection**) — the value is `A` *and also* `B`. So you get **everything** from both → **more** fields available.

The names feel swapped because your brain reads them as operations on *features*, but they're really operations on the **set of possible values**. Think of each type as the set of all values it accepts. `string | number` accepts a *larger* set of values (every string plus every number) — and the larger and vaguer the set of things a variable might be, the *fewer* operations are universally safe on it. `Person & Employee` accepts a *smaller, more specific* set (only objects that have every field of both) — and the more specific you've pinned the value down, the *more* you know you can do with it.

So it's consistent after all: **`|` widens the possibilities and narrows the capabilities; `&` narrows the possibilities and widens the fields.** More options for what a value *is* means less certainty about what you can *do*. Read the two operators that way and they stop fighting your intuition.

---

## Unions are how you tell the truth

> **The everyday power move: a union whose members are specific values or specific shapes — and why that beats the lazy alternatives.**

Two everyday patterns show up constantly. First, unions with literal members — a fixed menu of allowed strings:

```ts
type Status = "loading" | "success" | "error";
```

Each member here (`"loading"`, and so on) is a **literal type** — a type whose only value is that exact string. That's the whole of the next section; for now just notice a union can be built from specific *values*, not only from broad types like `string`.

Second, optionality *is* a union in disguise. When you mark an object field optional with `?`, reading it gives you the value or `undefined`:

```ts
type Contact = { email: string; phone?: string };
// phone is, in effect, string | undefined — you must reckon with the undefined case
```

That's why `?` and `string | undefined` feel so similar: optional fields are unions under the skin (we'll pin down the small differences in the next section).

Now the reason this matters. A union states **exactly** the possibilities and nothing more — and that honesty is what makes it better than the two lazy escapes:

- Reaching for **`any`** ("it could be anything") throws away all checking; the compiler stops helping. A union says "one of *these three*, and I'll hold you to it."
- Making **one big object with everything optional** ("a response might have `data`, might have `error`, might have `loading`, all optional") tells a lie: it claims *any combination* is legal — `data` and `error` both present, or all three missing — when your real system only ever produces a few valid combinations. A union like `Success | Failure | Loading` says precisely which combinations exist and forbids the nonsense ones.

Modeling a value as "`Loading` **or** `Success` **or** `Error`," where each variant carries its own data, is the honest shape of most real state — and it's the direct seed of **discriminated unions**, the safe loading/success/error pattern that's the heart of the next chapter. You're building the raw material here; you'll learn to take it apart there.

---

## The mental model to keep

> **`|` is "one of"; `&` is "both."** A union value is exactly one member, so until you check which (narrowing, next chapter) you may only use what *all* members share — that's the price and the protection. An intersection value is every member at once, so you get all their fields; you'll use it almost entirely to fuse object shapes. Reach for unions constantly: `string | null`, `number | string`, `A | B | C` variants are how you tell the compiler the truth about data that arrives in more than one shape — and the truth is the thing that keeps the checker on your side.

Next section, those `"loading" | "success" | "error"` members get their own chapter: literal types, the fixed menus you build from them, and how to stop TypeScript from quietly widening them back to plain `string`.

---

## Exercises — show me

Scratch `.ts` files again. Run behavior with `tsx file.ts`; surface type errors with `npx tsc --noEmit file.ts`.

1. **(Q1)** Write `function findUser(id: number): User | null` (any small `User` will do) that returns a user for some ids and `null` otherwise. Assign its result to a variable and try to read `.name` immediately. Show me `tsc --noEmit` rejecting it. Then guard with a plain `if (result) { … }`, run it with `tsx`, and show me it works inside the guard. One sentence: what was the union protecting you from?
2. **(Q2, Q4)** Declare `let x: string | number`. On separate lines call `x.toString()` and `x.toUpperCase()`. Show me which one `tsc --noEmit` rejects and read me the exact error — *which member* does it name, and why that one?
3. **(Q3)** Build `type Person = { name: string; age: number }` and `type Employee = Person & { employeeId: number }`. Construct an `Employee` object that's missing `age`. Show me `tsc --noEmit` naming the missing field, and say in one sentence why `&` required it.
4. **(Q4)** In your own words, on paper or in a comment: why does `|` give you *fewer* usable operations while `&` gives you *more* fields? Back it up by showing me one operation `tsc` allows on `Person & Employee` that it forbids on `Person | Employee`.
5. **(Q5)** Model a tiny domain honestly. Write `type Result = Success | Failure` (two small object shapes of your choosing). Construct one valid value of each and one *nonsense* value that mixes fields from both in a way neither shape allows. Show me `tsc --noEmit` accepting the two valid ones and rejecting the nonsense — then tell me what a single "everything optional" object would have failed to catch there.
