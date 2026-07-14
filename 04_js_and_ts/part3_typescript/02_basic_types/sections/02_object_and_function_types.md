*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 2: The basic types · reading time ~20–35 min · run every example with tsx.*

Primitives and arrays are the atoms, but almost nothing you build in a real app is a lone number. You move *objects* around — a user, a request body, a config, a row from the database — and you move *functions* around, because JavaScript treats them as values too (that whole callbacks-and-closures thread from Part 1). In plain JavaScript both of these were acts of faith: you passed `myUser` to a function and *hoped* it had the `.email` the function reached for, and you passed a callback and *hoped* its arguments matched what the caller would send. TypeScript replaces the hope with a written contract. This section is how you write the shape of an object and the signature of a function — and, at the end, the one distinction that separates people who sprinkle types from people who use them as leverage: annotating a *variable* versus annotating a *function signature*.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you write the shape of an object as a type, right where you need it?
2. What do `?` (optional) and `readonly` do to a property, and what does each change?
3. How do you type a function's parameters and its return value — and what is `void`?
4. How do you type a *callback* — a function passed as an argument?
5. What's the difference between annotating a *variable* and annotating a *function signature*, and why does the second give you more?

---

## Typing an object's shape, inline

> **You've got a `myUser` with a `name` and an `age`. How do you tell TypeScript "this variable is an object with exactly those two fields, of those two types" — without inventing a class or a separate declaration first?**

You write the shape directly in the annotation, in braces, one `key: type` per field:

```ts
const myUser: { name: string; age: number } = { name: "Ada", age: 36 };
```

That's an **object type**, written *inline*. It reads like an object literal, except the values are *types* instead of data. Separate the fields with `;` (or `,` — both parse; `;` is the house style for type declarations). From here on, every access is checked against the shape:

```ts
myUser.name.toUpperCase();   // fine — name is a string
myUser.emial;                // ERROR: Property 'emial' does not exist on type '...'. (typo caught)
```

And it works in both directions — the *value* must satisfy the *shape*:

```ts
const bad: { name: string; age: number } = { name: "Ada" };
// ERROR: Property 'age' is missing in type '{ name: string; }'.
```

There's a subtle guard worth meeting now, because it catches a real class of bug — the **excess property check**. When you assign a *fresh object literal*, TypeScript rejects unknown properties, on the theory that an extra key in a literal is almost always a typo:

```ts
const u: { name: string; age: number } = { name: "Ada", age: 36, rol: "admin" };
// ERROR: Object literal may only specify known properties, and 'rol' does not exist in type '...'.
```

That fires only on fresh literals — assign *through a variable* and the check relaxes (TypeScript allows a wider object to satisfy a narrower type; more on that structural view in chapter 6). Know the edge: excess-property errors appear on literals, so if you ever "hide" a typo'd key by routing it through a variable first, that's on you.

Writing the shape inline every time gets repetitive fast, and you're already itching to give this shape a *name* — `type User = { ... }` or `interface User`. That's exactly right, and it's the whole of chapter 3. Here we stay inline on purpose: learn to *read and write the shape* before you learn to name it.

## Optional and read-only properties

> **Not every user has a `nickname`, and an `id` should never change once it's set. How do you say "this field might be absent" and "this field can be read but not reassigned" — in the type?**

Two modifiers on a property. A `?` after the key makes it **optional**:

```ts
const myUser: { name: string; age: number; nickname?: string } = { name: "Ada", age: 36 };
```

`nickname` may be present or absent — leaving it out is now legal. But there's a string attached, and it's the good kind: an optional property's type is really `string | undefined`, so TypeScript *forces you to handle the absent case* before you use it:

```ts
myUser.nickname.toUpperCase();   // ERROR: 'myUser.nickname' is possibly 'undefined'.
if (myUser.nickname) {
  myUser.nickname.toUpperCase(); // fine — you've proved it's there
}
```

That check is the whole point. Optional isn't just documentation; it makes "I forgot this might be missing" a compile error instead of a 2am crash.

`readonly` before the key means the property can be set at creation but never reassigned:

```ts
const myUser: { readonly id: number; name: string } = { id: 1, name: "Ada" };
myUser.name = "Grace";   // fine
myUser.id = 2;           // ERROR: Cannot assign to 'id' because it is a read-only property.
```

One honest caveat so you don't over-trust it: `readonly` is a **compile-time-only** promise. It's erased at build like every other type, so it does nothing at runtime — unlike `Object.freeze` from Part 1, which actually freezes the object when the program runs. `readonly` stops *you* (and your teammates) from writing the reassignment in typed code; it does not stop untyped code or a `JSON.parse` result from mutating the object at runtime. It's a guard rail in the editor, not a lock on the object.

## Typing a function: inputs, output, and `void`

> **A function is a contract: give me these inputs, I'll give you that output. In plain JavaScript nothing enforced either half. How do you pin the parameters *and* the return so a caller can't hand you the wrong thing and you can't return the wrong thing?**

Annotate each parameter after its name, and the return type after the parameter list:

```ts
function area(width: number, height: number): number {
  return width * height;
}
```

`width: number, height: number` types the inputs; the `: number` after the `)` types the output. Now both ends are guarded:

```ts
area(4, "tall");   // ERROR: Argument of type 'string' is not assignable to parameter of type 'number'.
```

```ts
function area(width: number, height: number): number {
  return `${width * height}`;   // ERROR: Type 'string' is not assignable to type 'number'.
}
```

The return annotation is optional — inference will read the return type off your `return` statements — but writing it is often the *smartest* annotation in the file, for a reason we'll get to in the last section. Two behaviors that come with it: a function declared to return something *must* return on every path (`A function whose declared type is neither 'undefined', 'void', nor 'any' must return a value`), and arrow functions type identically: `const area = (w: number, h: number): number => w * h`.

**`void`** is the return type for a function that returns *nothing you should use* — it's there for its side effect (logging, saving, updating the DOM), not its value:

```ts
function logLine(msg: string): void {
  console.log(msg);
  // no return, or a bare `return;` — both fine under void
}
```

`void` means "this returns, but ignore whatever comes back." (Contrast it with `never`, the type for a function that *doesn't return at all* — throws or loops forever — which is the next section. And with `undefined`, the specific value. Three different ideas that all feel like "nothing"; the next section lays them side by side.)

## Typing a callback

> **`array.forEach(fn)` takes a *function* as an argument. How do you write "this parameter is a function that takes a number and returns nothing" — and what happens to the callback's own parameter types when you do?**

You write the parameter's type as a *function type* — an arrow with typed inputs and a typed output:

```ts
function repeat(times: number, action: (i: number) => void): void {
  for (let i = 0; i < times; i++) action(i);
}
```

`action: (i: number) => void` says: the second argument is a function taking one `number` and returning nothing. The payoff is **contextual typing** — because the *slot* is typed, the callback you pass doesn't need to re-annotate its own parameters; TypeScript infers them from the slot (this is inference reading a boundary you already declared):

```ts
repeat(3, (i) => console.log(i.toFixed(0)));      // i is inferred as number — no annotation needed
repeat(3, (i) => console.log(i.toUpperCase()));   // ERROR: Property 'toUpperCase' does not exist on type 'number'.
```

That's the whole idea you'll rely on every time you write `.map`, `.filter`, or a React event handler: the library types the callback slot, so your callback arguments come pre-typed and their misuse is caught.

One quirk to file away, because it looks like a bug and isn't: a slot typed `(...) => void` will happily accept a callback that *does* return a value — the `void` just means "I will ignore your return." That's why this is legal even though `.push` returns a number:

```ts
const out: number[] = [];
[1, 2, 3].forEach((n) => out.push(n));   // callback returns number, slot wants void — allowed on purpose
```

"Return type `void` means the caller ignores the return," not "the callback must return nothing." Remember it and you'll skip an afternoon of confusion.

## The one that matters: variable vs signature

> **You can put a type on a `const`, and you can put a type on a function. They look like the same act — writing `: SomeType`. Why is annotating the function's *signature* worth so much more than annotating a variable?**

Annotating a **variable** pins what one value *holds*, and it's checked in one place — the assignment:

```ts
const total: number = computeTotal();   // checks: is computeTotal's result a number? Done.
```

Annotating a **function signature** pins a *contract*, and TypeScript checks it in *two* places at once: the **body** (do you honor what you promised?) and *every* **call site** (does each caller respect it?). One annotation, checked everywhere the function is touched. The return annotation is the sharpest example, and it's worth seeing *where the error lands* with and without it.

Without a return annotation, TypeScript *infers* the return type from the body. So if a bug changes what the body returns, TypeScript doesn't complain *here* — it silently infers the wrong type and the error surfaces somewhere far away, at whatever call site depended on the right type:

```ts
function getScore(u: { points: number }) {
  return `${u.points}`;          // BUG: returns a string; no error here — inferred return is string
}
const doubled = getScore(myUser) * 2;   // error lands HERE, far from the bug: 'string' * number
```

Add the return annotation and the error snaps back onto the buggy line itself, where you can actually fix it:

```ts
function getScore(u: { points: number }): number {
  return `${u.points}`;          // ERROR right here: 'string' is not assignable to 'number'.
}
```

That's the leverage. A return annotation turns the function into a *sealed promise*: the body is checked against the promise, so a bug can't leak out and detonate at a distance. This is the concrete form of the "annotate your boundaries" rule from the last section — a function signature is the most important boundary in your code, because it's the one other code depends on. Annotate parameters always; annotate return types on anything non-trivial or anything others call.

---

## The mental model to keep

> **An object type is the object's shape written in types — `{ name: string; age: number }` — with `?` for "might be absent" (which becomes `| undefined` and forces you to check) and `readonly` for "set once, never reassign" (a compile-time guard rail, not a runtime lock). A function type is its contract: typed parameters in, a typed result out, `void` when the result is nothing to use. Type a callback by typing its *slot* as `(arg: T) => R`, and the callback's own arguments come inferred for free. And the distinction that pays: annotating a *variable* checks one assignment; annotating a *function signature* checks the body **and** every caller — so a return annotation makes a bug land on the broken line instead of exploding at a distant call site.**

---

## Exercises — show me

One scratch `.ts` file per exercise. Same rhythm as last section: **`npx tsx file.ts`** to run, **`npx tsc --noEmit`** to type-check. The wrong-on-purpose lines are there so you watch `tsc` catch what `tsx` runs right past.

1. **(Q1, Q2)** Declare `myUser` with an inline type: `name: string`, `age: number`, an optional `nickname?: string`, and a `readonly id: number`. Assign a valid value. Then add four deliberate errors, run `tsc --noEmit`, and read me each: (a) reassign `myUser.id`; (b) a second user missing `age`; (c) a third user with an extra `rol: "admin"` key; (d) `myUser.nickname.toUpperCase()` with no check. Then fix (d) by guarding with `if (myUser.nickname)` and show me the error clear.
2. **(Q3)** Write `area(width: number, height: number): number`. Call it once correctly, then call it with a string argument and, separately, make the body `return` a template string. Show me both errors. Then write a `logLine(msg: string): void` that only logs, and confirm `tsc` is happy with a function that returns nothing.
3. **(Q4)** Write `repeat(times: number, action: (i: number) => void): void` that calls `action(i)` in a loop. Pass a good callback (`(i) => console.log(i.toFixed(0))`) — note you didn't annotate `i`, and tell me *why you didn't have to*. Then pass `(i) => console.log(i.toUpperCase())`, show me the error, and explain in one line where `i`'s type came from.
4. **(Q5)** Write `getScore(u: { points: number })` with **no** return annotation but a body that returns a template string (a bug). Use the result in arithmetic at a call site (`getScore(...) * 2`) and show me that the error lands at the *call site*, not the function. Now add `: number` to the signature, re-run `tsc --noEmit`, and show me the error jump *onto the return line*. One sentence: why is that jump the whole reason to annotate return types?
