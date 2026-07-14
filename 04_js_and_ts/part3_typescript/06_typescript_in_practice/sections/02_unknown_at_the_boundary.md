# `unknown` at the boundary — parse, don't assume

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 6: TypeScript in practice · reading time ~20–35 min · run every example with tsx.*

The last leaf left you holding an IOU. You *can* write `const myUser: User = await res.json()`, but you never checked, so the type is a wish — a promise to the compiler you have no way to keep. This leaf is where you stop wishing.

There's a name for the edge of your program, the place where your clean, typed code touches the messy, untyped world: the **boundary**. And there's a single discipline for that edge that will save you more debugging hours than any other idea in this part — one move, stated once so it sticks: *turn `unknown` into your type once, at the boundary, with a real runtime check — then trust that type everywhere inside.* Everything else here is detail on how.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why is *all* data from outside your program really `unknown`, no matter what type you were hoping for?
2. What's the difference between `unknown` and `any`, and why is `unknown` the *honest* type for the boundary?
3. How do you turn `unknown` into a `User` you can actually trust — what does a hand-written runtime check look like, and why?
4. What does "parse, don't assume" mean — and what does the library called **Zod** do about the tedium you're about to feel in your own fingers?

---

## Where your program touches the world

> **Name every place a value can enter your program that your compiler didn't write. Those places are your boundaries — and they're where bugs move in.**

Here's the list. Every one of these is an edge where typed code meets untyped reality:

- **the network** — `fetch` then `res.json()` hands you `any` (last leaf).
- **the disk** — `readFile(...)` gives you a string, then `JSON.parse(text)` hands you `any`.
- **`localStorage` / `sessionStorage`** — `getItem(key)` returns `string | null`; `JSON.parse` on it hands you `any`.
- **user input** — a form field's `.value` is *always* a `string`. `"42"` is a string; the empty box is `""`; there is no number in sight until you make one.
- **the environment** — `process.env.PORT` is `string | undefined`. Every environment variable is a string or missing, never the number or boolean you're treating it as.
- **third-party code without types**, and honestly *any* `JSON.parse` anywhere in your program.

The common thread — the thing that makes them all boundaries — is this: **your compiler did not write this data, so it has no idea what shape it is.** It might be exactly what you expect. It might be last month's format that nobody migrated. It might be an attacker's hand-crafted payload. The type you *wish* the data had is a hope about the outside world; the type it *honestly* has is "I don't know yet." And TypeScript has a word reserved for precisely that — "a value whose type I don't know, and won't let you touch until you find out": `unknown`.

---

## `unknown` vs `any` — the honest twin

> **You met both back in [Chapter 2](../../02_basic_types/index.md). At the boundary, why is `unknown` the right tool and `any` the trap?**

They look like twins — both can hold a value of any type — but they behave like opposites the instant you try to *use* the value.

**`any` is the off switch.** It lets you do anything to the value with no check — `data.foo.bar()`, `data + 1`, all allowed, all unverified. Worse, it's *contagious*: touch an `any` and the result is `any` too, so it doesn't stay put at the boundary — it **leaks inward**, silently un-typing every variable and function it flows into. An `any` at your network edge can quietly rot the types ten modules deep.

**`unknown` is the honest twin.** It also holds "any value," but it's *sealed*. TypeScript lets you store it and pass it around — but the moment you try to *use* it, it stops you cold:

```ts
const data: unknown = JSON.parse(text);
data.name;   // Error: 'data' is of type 'unknown'.
data + 1;    // Error: 'data' is of type 'unknown'.
```

That refusal is the entire feature. `unknown` *forces* the check that `any` lets you skip. You cannot lay a finger on an `unknown` until you've *proven*, at runtime, what it is.

So the fix for the whole previous leaf is one small move: don't let `res.json()`'s `any` spread — cage it as `unknown` on arrival.

```ts
const data: unknown = await res.json();
```

Now `data.name` is a compile error, which is *good* — the hole is plugged. TS won't let you read a single property until you've established what `data` actually is. Which means you now have to do the work the `any` was letting you skip. That work is the rest of this leaf.

---

## Narrowing `unknown` → `User` by hand

> **TypeScript won't let you touch `data`. So how do you *prove* — to the compiler and to yourself — that it's a `User`?**

You write a **type guard**: a function that inspects the value at runtime and returns a special `value is User` predicate. You built type guards back in [Chapter 4](../../04_narrowing_and_discriminated_unions/index.md); this is where they stop being an exercise and start earning a salary. Here's the careful version — read every line, because the point is to *feel* it:

```ts
type User = { id: number; name: string; email: string };

function isUser(value: unknown): value is User {
  return (
    typeof value === "object" &&
    value !== null &&
    "id" in value &&    typeof (value as Record<string, unknown>).id === "number" &&
    "name" in value &&  typeof (value as Record<string, unknown>).name === "string" &&
    "email" in value && typeof (value as Record<string, unknown>).email === "string"
  );
}
```

Every clause is there for a reason:

- `typeof value === "object"` — it must at least be an object. But `typeof null` is `"object"` too (the ancient JavaScript wart you met back in Part 1), so —
- `value !== null` — rule out `null` explicitly, or the property checks below would crash on it.
- then, for each field: `"x" in value` (the property exists) **and** `typeof ... === "..."` (it's the right primitive). Only if *all* of these pass does the function return `true`.

The `value is User` return type is the magic word: when `isUser(data)` returns `true`, TypeScript **narrows** `data` from `unknown` to `User` for the rest of that branch. So you use it as a gate:

```ts
const data: unknown = await res.json();

if (!isUser(data)) {
  throw new Error("API did not return a User");
}

// from here down, TypeScript KNOWS data is a User —
// because you checked, not because you wished
console.log(data.name); // string — for real this time
```

Now the type is **earned**. `data.name` is a `string` because you *looked at it*, not because you told the compiler to assume so. And notice where a failure surfaces: if the server renamed a field or sent `null`, `isUser` returns `false` and you throw a clear, specific error *right here at the boundary* — exactly where the problem entered — instead of an inexplicable `undefined` detonating three modules downstream with a stack trace that fingers the wrong code entirely.

(That `as Record<string, unknown>` sprinkled through the guard is one small, contained cast so you can index into the object *while you're in the middle of proving its shape*. That's `as` doing its honest job — you're mid-proof, and it's scoped to exactly the spot where you're checking. The next leaf makes the "when is `as` allowed" rule general; this is a textbook legitimate use.)

---

## Parse, don't assume

> **There's a principle hiding inside what you just did. Name it — because it's the whole game.**

**Parse, don't assume.** (You'll also hear it as "parse, don't validate.") The move is: at the boundary, *convert* the `unknown` into a trusted, typed value **once** — and past that line, everything is typed and you never check again. The `isUser` gate doesn't just *check* the data; it *transforms* it, in the type system, from "who knows" into "definitely a `User`," and that transformation is a one-time toll paid at the border.

Contrast the losing pattern, the one you'll be tempted toward: *assume* the type up front with `as User`, then — because deep down you don't actually trust it — sprinkle defensive `if (myUser && myUser.name)` checks all over the codebase, forever, at every use site. That's assuming-plus-paranoia: you get neither real safety (the checks are ad hoc and you'll miss some) nor clean code (they're everywhere), and every check sits *far from the source of the doubt*, so a reader can never tell where the untrusted data actually entered.

Parsing concentrates *all* the doubt in one place — the edge — and buys certainty everywhere else. Picture the boundary as a customs checkpoint: everything is suspect at the border, everything is clean once stamped, and nobody re-inspects luggage that already cleared. A program built this way has a thin, explicit *shell* of validators wrapped around a fully-trusted, typed *core*. That shape is worth deliberately designing toward, and once you see it you'll see its absence everywhere.

Put the two leaves side by side: last time, `const myUser: User = await res.json()` **assumed**. This time, `isUser(data)` before you touch it **parses**. Same destination type, `User`. One is a wish; the other is a fact.

---

## The tedium — and the tool that ends it (the Zod seed)

> **You just wrote fifteen lines to validate three fields. Your real API returns objects with twenty fields, some nested, some optional, some arrays. Feel that weight? Hold onto it — it's important.**

The hand-written guard *works*, and writing a couple of them by hand is exactly how you come to *understand* the boundary in your bones. But be honest about how it scales, because it doesn't: every field is written **twice** — once in the `type`, once in the guard — and those two copies drift apart the very first time someone edits one and forgets the other. Nested objects nest the checks. Arrays need loops. Optional fields fork every branch. And a single forgotten `typeof` is a silent hole that puts you right back to trusting unchecked data.

So name the relief that's coming in [Layer 5](../../../index.md): a library called **Zod**. You declare the shape **once**, as a schema, and it gives you both halves — the runtime check *and* the static type — from that single source:

```ts
import { z } from "zod";

const User = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
});

type User = z.infer<typeof User>;          // the static type, GENERATED from the schema

const myUser = User.parse(await res.json()); // runtime check + typed result — or it throws
```

Look at what Zod collapses. The schema *is* the runtime validator *and* the source of the static type (via `z.infer`), so the two **can never drift** — change the schema and the type changes with it, automatically, because there's only one of them. `User.parse(data)` does precisely what your `isUser` gate did — validate at runtime, narrow to `User`, throw a precise error on mismatch — but for twenty nested fields in a few honest lines instead of a hundred hand-written ones. And `.email()` even checks the string is *shaped* like an email, something a bare `typeof` can never see.

The point of showing you this **now** is *not* to teach Zod — that's Layer 5, deliberately, right next to the frameworks that lean on it. The point is that when Zod arrives, it will arrive as **relief, not magic**. You'll already know exactly what problem it solves, because you'll have felt the hand-written version in your own fingers and cursed at the twentieth field. That's the entire method of this apprenticeship, stated once more: build the raw thing, feel the specific pain, *then* meet the tool that removes it. A tool you reach for because you understand it is worth ten you cargo-cult because a tutorial said so.

---

## The mental model to keep

> **Every value entering your program from outside — the network, the disk, `localStorage`, user input, `process.env`, any `JSON.parse` — is honestly `unknown`, not the type you wish it were. Cage it as `unknown` immediately (never let `any` leak inward and rot your types), then **parse** it into a trusted type *once, at the boundary*, with a real runtime check — a type guard returning `value is User` — and trust that type everywhere inside. Parse, don't assume: concentrate all the doubt at the edge and buy certainty in the core. Hand-writing the guard teaches you the shape of the problem; a library called **Zod** (Layer 5) makes it ergonomic — one schema that is *both* the runtime check and the static type, so they can't drift — and you'll meet it already knowing exactly why it has to exist.**

---

## Exercises — show me

Do these in `.ts` files. Same reminder as last leaf: **`tsx` runs (types stripped, nothing checked); `tsc --noEmit` checks.** The whole subject here is checks that only exist at runtime, so several of these want you to show both the compiler's verdict *and* what actually happens when the code runs.

1. **(Q1, Q2)** Take `const data = await res.json()` and change it to `const data: unknown = await res.json()`. Show me the compile error the second version produces on `data.name`, and explain why the first version stayed silent. Which of the two is *honest*, and what does the honest one force you to do next?
2. **(Q3)** Write `isUser` by hand for a three-field `User`. Feed it four values: (a) a valid object, (b) an object missing `email`, (c) `null`, (d) a plain string. Show the guard returns the right boolean for each — and show that *inside* the `if (isUser(data))` block, `data.name` both type-checks under `tsc` and runs under `tsx`.
3. **(Q3)** Break the contract on purpose: point your guard at data whose `id` is the string `"7"` instead of a number. Show the guard catching it and your boundary throwing a clear error. Then contrast: what would the previous leaf's `as User` have done with that same data, and *where* would that failure have surfaced instead? Name both failure sites.
4. **(Q4)** Feel the motivation for Zod directly. Extend `User` to eight fields, including one nested object (say `address: { city: string; zip: string }`) and one array. Write the hand guard for it — don't hand it in, just *write* it. Then tell me: how many lines did it take, and name the exact spot where it would silently break if you edited the `type` but forgot to update the guard. That answer is your reason to want Zod.
