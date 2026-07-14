# Type guards: teaching TypeScript a check it can't read

*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 4: Narrowing & discriminated unions · reading time ~20–35 min · run every example with tsx.*

Section 1 worked because TypeScript could *read* every check — `typeof`, `in`, `instanceof` are all things the compiler understands natively. So here's the wall you hit the moment your checks get real: you write a tidy helper — `isValidUser(x)` — that does five checks and returns `true` or `false`, you call it in an `if`, and… inside the branch, TypeScript has learned nothing. Your logic was correct. The compiler simply couldn't follow it, because it disappeared behind a function call, and all that came back out was a bare `boolean`.

A **type guard** is how you reach back through that function boundary and hand TypeScript the conclusion it couldn't derive on its own. It's the tool that lets you name a check, reuse it, and — most importantly — turn the `unknown` from the network into a real, typed shape.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why does narrowing stop working the instant you move a check into a helper function?
2. What is a user-defined type guard — the `x is Cat` return type — and what exactly does it promise?
3. How do you write one to validate `unknown` down to a real object shape?
4. What does it mean to keep a guard *honest*, and what breaks when it lies?
5. What's an assertion function, in one line?

---

## The boundary problem: a `boolean` throws the type away

> **You refactor a repeated `"meow" in pet` check into a helper, `isCat(pet)`. It returns `true` exactly when it should. Why does `pet.meow()` now light up red inside the `if`?**

Look at what TypeScript actually sees:

```ts
type Cat = { meow: () => void };
type Dog = { bark: () => void };

function isCat(animal: Cat | Dog): boolean {
  return "meow" in animal;
}

function handle(pet: Cat | Dog): void {
  if (isCat(pet)) {
    pet.meow(); // Error: Property 'meow' does not exist on type 'Cat | Dog'.
  }
}
```

The signature says `isCat` returns `boolean`. A boolean carries exactly one bit — true or false — and *nothing about what that truth implies*. The knowledge "if this returns true, `animal` is a `Cat`" lived inside the function body, and the return type threw it away at the door. From the caller's side, `pet` is still `Cat | Dog`; all it learned is that some boolean came back true.

This is the flip side of control-flow analysis from section 1: the built-in checks narrowed only because the check and the use sat in the *same* function, where the compiler could see both. Cross a function boundary and that line of sight is cut.

## The fix: a type predicate, `animal is Cat`

> **The check is right; you just need a way to say so in the signature. What's the syntax?**

Change the return type from `boolean` to a **type predicate** — `parameterName is Type`:

```ts
function isCat(animal: Cat | Dog): animal is Cat {
  return "meow" in animal;
}
```

At runtime nothing changes — it still returns the same `true`/`false`, runs the same code. But the signature now tells the compiler something richer: *"when I return `true`, treat the argument as a `Cat`."* TypeScript takes that promise and applies it to the caller's variable, narrowing on **both** sides of the branch:

```ts
function handle(pet: Cat | Dog): void {
  if (isCat(pet)) {
    pet.meow(); // pet is Cat
  } else {
    pet.bark(); // pet is Dog — the else gets narrowed too
  }
}
```

That's a **user-defined type guard**: a function whose job is to answer "is this value that type?" in a form the compiler can propagate to callers. You've written a check TypeScript couldn't read, and handed it the conclusion as a signed statement.

You've quietly been *using* these since section 1, in fact: `Array.isArray` is declared with the predicate `arg is any[]`, which is exactly why it narrowed `unknown` down to an array. The built-in checks are type guards the language ships with. Now you're writing your own, for the shapes only you know about.

## When you actually reach for one

Built-in narrowing (section 1) already covers a lot, so reach for a custom guard when it runs out:

- **You want to name and reuse a check** across many call sites, instead of repeating the same `typeof`/`in` soup and hoping you get it identical each time.
- **The type is an `interface` or `type`, not a class**, so there's no `instanceof` to lean on.
- **You're validating `unknown`** from the boundary down into a specific shape — the big one, and the reason this whole section matters.

In practice that third case is where you'll write the overwhelming majority of your guards, so it's where the rest of this section lives.

## Guarding `unknown`: the real workhorse

> **`await res.json()` gave you `unknown`. You need it to be a `MyUser` — numeric `id`, string `name` — before you touch it. How do you prove that in one reusable function?**

```ts
type MyUser = { id: number; name: string };

function isMyUser(value: unknown): value is MyUser {
  return (
    typeof value === "object" &&
    value !== null &&                 // remember: typeof null === "object"
    "id" in value &&
    typeof (value as MyUser).id === "number" &&
    "name" in value &&
    typeof (value as MyUser).name === "string"
  );
}
```

Now the boundary reads cleanly, and safely:

```ts
const data: unknown = await res.json();
if (isMyUser(data)) {
  console.log(data.name.toUpperCase()); // data is MyUser
} else {
  throw new Error("API did not return a user");
}
```

Walk the body once: it's nothing but section 1's checks, in sequence — is it a non-null object, does it have each field, is each field the right primitive type. Every clause is load-bearing. Drop the `name` check and objects with no `name` sail straight through, and then `data.name.toUpperCase()` crashes at runtime while the type system smiles and says everything's fine. (That failure mode is the whole point of the next part.)

Order matters as much as coverage: the `value !== null` clause has to come *before* any `"id" in value`, because `in` against `null` throws at runtime. A guard has to be correct as ordinary *code*, not only as a set of types — the compiler checks the signature, but the body still runs like any other function.

And yes — this is verbose, and for a five-field nested object it is genuinely tedious to write and easy to get subtly wrong. **Hold that feeling.** Layer 5's Zod lets you declare the shape once and generates this guard for you — runtime validation and the TypeScript type from a single description. You're hand-rolling it now precisely so that when Zod arrives it reads as relief, not magic. Pain before abstraction, exactly on schedule.

## Keeping guards honest

> **TypeScript believed `isCat` when it said `animal is Cat`. What did it check to make sure that was true?**

Nothing. And this is the one thing you must respect about type guards: **the predicate is trusted, not verified.** TypeScript checks that your *callers* use the guard correctly; it does **not** check that your *body* actually proves what the signature claims. Write this and it compiles without a whisper of complaint:

```ts
function isCat(animal: Cat | Dog): animal is Cat {
  return true; // a lie — and the compiler takes your word for it
}
```

Every caller now believes any pet is a `Cat`. There is no red squiggle anywhere in the project. Then at runtime:

```ts
const pet: Cat | Dog = { bark: () => {} };
if (isCat(pet)) {
  pet.meow(); // TypeError: pet.meow is not a function
}
```

The crash lands at a call site that looked perfectly type-safe. A type guard is a place where you deliberately take responsibility *away* from the compiler and onto yourself — so the honesty of the guard's body becomes the honesty of every type that flows out of it. The rule is simple: **the body must genuinely check every property the type claims.** A guard is the one spot in your code where "it compiles" stops being evidence of correctness — which makes guards exactly the functions to unit-test and to read with extra care in review.

## Assertion functions, in one line

There's a sibling form — an **assertion function**, typed `function assertIsMyUser(v: unknown): asserts v is MyUser` — which *throws* instead of returning a boolean, and narrows everything *after* the call rather than inside an `if`. You'll meet them through Node's `assert` and test helpers. Reach for a plain guard first; just know the word when you see it.

---

## The mental model to keep

> **Built-in narrowing is TypeScript reading checks it already understands. A type guard is you writing a check it *can't* understand — because it lives behind a function call — and handing back the conclusion as a signed contract: `value is T`. The compiler trusts that signature completely and narrows every caller by it, which means the guard's body is a promise only you can keep. Write it to prove every field, because from that line on, the whole type system is standing on your word.**

Guards extend section 1's narrowing to any question you can answer in code — including the most important one, "is this data from outside actually the shape I expect?" Section 3 comes at the same goal from the opposite direction: designing your types so that the *built-in* check narrows them perfectly, and no custom guard is needed at all.

---

## Exercises — show me

Run with `tsx file.ts`; check types with `tsc --strict --noEmit file.ts`.

1. **(Q1)** Write `isCat(animal: Cat | Dog): boolean` (note the `boolean` return) using `"meow" in animal`, call it in an `if`, and show me the error when you try `pet.meow()` inside. One sentence: where did the type information go?
2. **(Q2)** Change *only* the return type to `animal is Cat`. Show me `pet.meow()` in the `if` and `pet.bark()` in the `else` both compiling. Confirm out loud that you changed nothing in the body.
3. **(Q3)** Write `isMyUser(value: unknown): value is MyUser` for `{ id: number; name: string }`. Feed it `JSON.parse('{"id":1,"name":"Ada"}')` and `JSON.parse('{"id":1}')`, and show me one passing and one failing. Then read `.name` off the value inside the passing branch.
4. **(Q4)** Write a lying guard that just does `return true`. Show me that it *compiles clean* under `--strict`, then run it against a `Dog` and capture the runtime `TypeError`. One sentence on why the compiler didn't save you.
5. **(Q2, Q3)** Write `isString(x: unknown): x is string` and use it as `["a", null, "b"].filter(isString)`. Show me — by hovering, or by assigning to a `const result: string[]` — that the result is `string[]`, not `(string | null)[]`. This is guards earning their keep in everyday array code.
