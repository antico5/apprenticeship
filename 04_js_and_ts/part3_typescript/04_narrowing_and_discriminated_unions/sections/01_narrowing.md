# Narrowing: how TypeScript reads your `if` statements

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 4: Narrowing & discriminated unions · reading time ~20–35 min · run every example with tsx.*

It'll happen the first afternoon you turn on `strict`. You've got a value typed `string | null` — the name that came back from a lookup — and you write `myUser.toUpperCase()`. Red squiggle: *"'myUser' is possibly 'null'."* You know it's fine; there's a check ten lines up. But TypeScript doesn't trust your memory — it trusts your code. So you wrap the call in `if (myUser) { … }`, and the red vanishes. Inside those braces, TypeScript quietly changed its mind: the type is no longer `string | null`, it's just `string`. It read your `if` the same way the JavaScript engine will at runtime, and crossed `null` off the list of what `myUser` could be.

That move — TypeScript following a runtime check and shrinking a type inside the branch it guards — is **narrowing**, and it is most of what using TypeScript day to day actually feels like. Not writing clever types: writing ordinary `if`s and watching the compiler keep up.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is narrowing, and why does `string | null` become just `string` inside an `if`?
2. Which everyday checks can TypeScript follow — `typeof`, `instanceof`, `in`, truthiness, and equality?
3. How do you take `unknown` — what the network hands you — and get down to a type you can safely use?
4. What is control-flow analysis: how does the compiler know a variable's type differs on each branch, and after an early `return`?
5. Why does narrowing sometimes "forget" what it knew — and which everyday code triggers it?

---

## A union is a set of possibilities; a check crosses some off

> **You proved in Chapter 3 that `string | number` means "one of these." So why won't TypeScript let you call `.toUpperCase()` on it — the value might be a string, after all?**

Because *might* isn't good enough. On a union, you may only touch what's valid for **every** member, because TypeScript won't gamble on which one you're actually holding. `.toUpperCase()` lives on `string` but not on `number`, so it's off-limits until you prove which member you've got. Narrowing is how you prove it.

Every narrowing check is a **runtime test** — real JavaScript that runs — that TypeScript *also* reads at compile time, so that inside the guarded branch the union is smaller. Set of possibilities → check rules some out → smaller type. That's the whole idea. The rest of this section is just the vocabulary of checks the compiler understands.

## `typeof`: narrowing the primitives

> **You have `string | number`. What's the check that tells TypeScript — and the engine — which one you've got?**

```ts
function format(value: string | number): string {
  if (typeof value === "number") {
    return value.toFixed(2); // value is number here
  }
  return value.toUpperCase(); // value is string here
}
```

Inside the `if`, `value` is `number`, so `.toFixed` is allowed. After it, TypeScript reasons that the only surviving possibility is `string`, so `.toUpperCase` is allowed too — with no second `if` needed. `typeof` returns one of a fixed set of strings: `"string" | "number" | "boolean" | "object" | "undefined" | "function" | "symbol" | "bigint"`, and TypeScript knows every one of them.

The one landmine, inherited straight from JavaScript: **`typeof null === "object"`**. So `typeof x === "object"` narrows to "object *or null*", and you'll routinely pair it with an explicit `x !== null`. You'll see exactly that in the `unknown` guard below — it's not a nicety, it's the difference between correct and crashing.

## Truthiness: narrowing `null` and `undefined` away

> **The most common union you'll meet is `something | null` — a value that may or may not be there. What's the check?**

```ts
function greet(myUser: string | null): void {
  if (myUser) {
    console.log(myUser.toUpperCase()); // myUser is string
  }
}
```

This is the opening story. `if (myUser)` tests truthiness, and `null` is falsy, so inside the branch only `string` survives. Clean — and it's how most "the value might be missing" code reads.

One honest sharp edge, because it *will* bite you: truthiness excludes **every** falsy value, not just `null`. For `string | null`, the falsy values include `""` — so `if (myUser)` also skips the empty string, treating `""` the same as "not there." Usually that's exactly what you want. When it isn't — when `""` is a real, meaningful value — test for the thing you actually mean:

```ts
if (myUser != null) { // loose != catches BOTH null and undefined, nothing else
  myUser.toUpperCase(); // still string — but "" now gets through
}
```

`!= null` is the one place loose `!=` earns its keep: it narrows out `null` and `undefined` together and lets `""` and `0` through. Reach for truthiness by default; reach for `!= null` when a falsy value is legitimate data. Choosing between them consciously is a mark of someone who understands their own types.

## Equality: narrowing against literals, and against each other

> **You compared a variable to a literal string — did TypeScript notice?**

It did. `===` and `!==` against a literal narrow a union: `if (status === "loading")` tells TypeScript that inside the branch, `status` is exactly `"loading"`. (That is the entire engine of discriminated unions — section 3.) Comparing two unions to *each other* narrows **both** to their overlap:

```ts
function sameText(x: string | number, y: string | boolean): void {
  if (x === y) {
    // the only way these can be equal is if both are string
    console.log(x.toUpperCase(), y.toUpperCase());
  }
}
```

The only value a `string | number` and a `string | boolean` can share is a `string`, so inside the branch both narrow to `string`. TypeScript worked that out from the types alone.

## `instanceof`: narrowing to a class

> **`typeof` bottoms out at `"object"` for everything class-shaped. So how do you tell one kind of object from another?**

`instanceof` — the same operator from Part 1, now read as a narrowing check:

```ts
function describe(err: Error | string): string {
  if (err instanceof Error) {
    return err.message; // err is Error — .message is safe
  }
  return err;            // err is string
}
```

The one you'll write most is in a `catch`. Recall from Part 1 that a thrown value can be *anything*, so under `strict` TypeScript types the catch variable as `unknown` (Chapter 2's "I don't know what this is; prove it before you touch it"):

```ts
try {
  risky();
} catch (e) { // e: unknown
  if (e instanceof Error) {
    console.error(e.message);
  } else {
    console.error("Non-Error thrown:", e);
  }
}
```

That `instanceof Error` is the ceremony that turns an untouchable `unknown` into something with a `.message` you can read. Skip it and TypeScript won't let you near `e.message` — correctly, because nothing guarantees the thrown thing was an `Error` at all.

## `in`: narrowing by which property exists

> **Two object types, neither one a class — so there's no `instanceof` to lean on. How do you tell them apart?**

Test for a property that only one of them has, with `in`:

```ts
type Dog = { bark: () => void };
type Cat = { meow: () => void };

function speak(pet: Dog | Cat): void {
  if ("bark" in pet) {
    pet.bark(); // pet is Dog
  } else {
    pet.meow(); // pet is Cat
  }
}
```

`in` works, and you'll see it in real code. But notice the faint smell: you're probing for a *feature* to infer an *identity*, and the day the two shapes happen to share a property, the trick gets fragile. Section 3's discriminated unions replace this guesswork with a single, explicit tag — keep the itch in mind; it's about to be scratched.

## Narrowing `unknown`: the fetch boundary

> **`await res.json()` hands you data typed `unknown` — deliberately, per Chapter 2. TypeScript won't let you read a single field off it. How do you get from there to a value you can use?**

You narrow it, step by step, from "anything" down to a known shape:

```ts
function lengthOf(data: unknown): number {
  if (typeof data === "string") return data.length; // data is string
  if (Array.isArray(data)) return data.length;       // data is any[]
  return 0;
}
```

This is the whole reason `unknown` exists. It's the honest type for anything crossing into your program from outside — a network response, `JSON.parse`, a form field, a config file — and the compiler physically stops you from *assuming* its shape. You **must** check. That check is the seam where malformed data becomes a handled case instead of a 2 a.m. crash.

For a single primitive, hand-narrowing like this is fine. For a nested object — "is this really a `MyUser`, with a numeric `id` and a string `name`?" — writing the checks by hand gets long and easy to get subtly wrong (section 2 builds exactly that, so you feel the tedium). Hold on to that feeling: it's the setup for a Layer 5 tool called **Zod**, where you describe the shape once and it generates the check for you. Pain first; relief later.

## Control-flow analysis: the type is a moving picture, not a fixed label

> **In `format` above, `value` was `number` on one line and `string` on the next — same variable, two types. How does TypeScript keep them straight?**

Because TypeScript doesn't give a variable *one* type for its whole life. It tracks the type at **every point in the code**, updating it after every check, every assignment, and every branch that exits. This is **control-flow analysis**, and once you see it you can't unsee it.

The clearest form is the early return:

```ts
function upper(myUser: string | null): string {
  if (myUser === null) {
    return "anonymous"; // the null case leaves the function here
  }
  // no wrapping if: the only way to reach this line is if myUser is NOT null
  return myUser.toUpperCase(); // myUser is string
}
```

There's no `if` around that last line, yet `myUser` is `string`, because TypeScript reasons: the `null` case already `return`ed, so anything below is unreachable *unless* `myUser` is a string. This "guard clause, then fall through" shape is everywhere in real code, and it's control-flow analysis that makes it type-check. Assignments narrow too: assign a plain `string` into a `string | number` variable, and on the very next line TypeScript treats it as `string` — it watched the assignment happen.

**And the part that surprises everyone: narrowing can be forgotten.** TypeScript's whole argument rests on knowing a variable *can't change* between the check and the use. The moment it can't be sure, it plays safe and restores the wider type. The classic trigger is a `let` that gets reassigned somewhere, then read inside a callback:

```ts
function schedule(input: string | null): void {
  let value = input;
  if (value !== null) {
    const okNow: string = value; // fine — string, right here
    setTimeout(() => {
      value.toUpperCase(); // Error: 'value' is possibly 'null'
    });
  }
  value = null; // this reassignment is why TS won't trust the narrowing above
}
```

TypeScript can't know *when* that callback runs relative to `value = null`, so inside the closure it refuses to assume `value` is still a string. The fix doubles as good style — pin the narrowed value in a `const`, which can never be reassigned, so the narrowing is permanent:

```ts
if (value !== null) {
  const name = value; // const: TS knows this can never become null
  setTimeout(() => name.toUpperCase()); // fine
}
```

(There's the Part 1 `const`-over-`let` lesson paying rent again: `const` isn't only safer at runtime, it makes the type-checker smarter. Worth reaching for by default for both reasons.)

---

## The mental model to keep

> **A union is a set of possibilities. Every runtime check you write — `typeof`, `instanceof`, `in`, a truthiness test, an equality — TypeScript reads too, and inside the branch it crosses off the possibilities the check ruled out. A variable doesn't have one type; it has whatever type is still possible at this exact line, recomputed after every check, assignment, and early return. Write ordinary JavaScript control flow, honestly, and the types keep themselves narrow — until you hand the value to a reassigned `let` and a closure, where you pin it in a `const` to make the knowledge stick.**

Everything in the next two sections is this same move, extended: section 2 for when the check is too clever for TypeScript to read on its own, section 3 for when you design the union *so that* one check narrows it perfectly.

---

## Exercises — show me

Work in a scratch folder. Run each with `tsx file.ts`, and where noted, watch the compiler with `tsc --strict --noEmit file.ts`. Hover a variable in your editor to see what TypeScript thinks its type is *at that line* — that's the whole lesson made visible.

1. **(Q1, Q2)** Write `format(value: string | number)` that returns `value.toFixed(2)` for numbers and `value.toUpperCase()` for strings, using one `typeof` check. Then delete the check and show me the two errors that appear. One sentence: why were *both* calls illegal on the bare union?
2. **(Q2)** Write `greet(myUser: string | null)` that upper-cases the name when present. Call it with `"ada"`, `null`, and `""`. Predict which of the three prints a name *before* running it — then run it, explain why `""` behaved as it did, and say how switching to `!= null` would change the outcome.
3. **(Q2)** Write a `try/catch` that throws `new Error("boom")`, and in the `catch` log `.message` — but only after an `instanceof Error` check. Hover the catch variable and tell me its type *before* the check. Then throw a plain string instead and show your `else` branch handling it.
4. **(Q3)** Write `lengthOf(data: unknown)` returning the length of a string or array and `0` otherwise. Feed it `"hello"`, `[1, 2, 3]`, and `42`. Then try to write `data.length` with no check at all and show me the error — that error is `unknown` doing its job.
5. **(Q4)** Write `upper(myUser: string | null)` using an early `return` for the `null` case and *no* wrapping `if` around the final `return myUser.toUpperCase()`. Show me it compiles under `--strict`, and explain in one sentence how TypeScript knows `myUser` is a string on that last line.
6. **(Q5)** Reproduce the reassigned-`let`-in-a-closure error from this section, then fix it by pinning the value in a `const`. Show me both versions under `tsc --strict --noEmit`, and tell me in one sentence what TypeScript was worried about.
