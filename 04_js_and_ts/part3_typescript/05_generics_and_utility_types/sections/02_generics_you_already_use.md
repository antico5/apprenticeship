*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 5: Generics & the utility types you'll use · reading time ~20–35 min · run every example with tsx.*

That `<T>` syntax you met last section, the one that looked like a new feature to learn? You've been reading it since your very first TypeScript file. Every `string[]` you typed is sugar for `Array<string>`. Every `Promise` you `await`ed was a `Promise<something>`. The angle brackets in library documentation that you skimmed past — `Map<K, V>`, `Set<T>`, `Response`-returning `fetch` — were generics the whole time. This section doesn't teach you anything new to *do*; it puts names on tools already in your hands, so that from now on you *read* them instead of pattern-matching past them. That fluency is what lets you use an unfamiliar library from its type signatures alone.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. What does `Array<string>` mean, and why is it the same thing as `string[]`?
2. When you `await` a `fetch`, what type comes out — and what does `Promise<T>` promise?
3. How do you type a `Map` or a `Set`, and what are the `K` and `V`?
4. What is `Record<K, V>`, and when do you reach for it over an `interface`?
5. How do you *read* a generic signature — in an editor hover, and in library docs — well enough to use a tool you've never seen?

---

## `Array<T>`: the brackets were sugar

> **You've written `string[]` a hundred times. What is it, underneath?**

`string[]` and `Array<string>` are the exact same type, written two ways. Prove it to yourself:

```ts
const a: string[] = ["ana", "beto"];
const b: Array<string> = ["ana", "beto"];
// a and b have identical types; either annotation is fine.
```

`Array<T>` is a generic type — a shape parameterized by "the type of the elements." `Array<string>` fills the blank with `string`, `Array<number>` with `number`, `Array<User>` with your own type. The `[]` shorthand is what you'll write most of the time (it's shorter), but the `Array<…>` form is the honest one, and you *need* to recognise it because that's how the array's own methods are described.

Here's the payoff of seeing it that way — the type of `.map`. Hover `.map` on any array in your editor and you'll see roughly:

```ts
map<U>(callbackfn: (value: T, index: number, array: T[]) => U): U[]
```

Read it as a sentence. "`.map` on an `Array<T>` takes a callback that turns each `T` into some new type `U`, and returns an `Array<U>`." That single generic signature is *why* `["ana", "beto"].map(s => s.length)` gives you `number[]`: `T` is `string`, your callback returns a `number`, so `U` is `number`, so the result is `number[]`. You didn't annotate anything — the generic threaded `string` in and `number` out. Every time `.map` "just knew" the right result type, this signature was doing the work.

---

## `Promise<T>`: the box `await` opens

> **In Part 1 you learned `async`/`await`. Every `async` function returned a `Promise`. A promise *of what*, exactly?**

`Promise<T>` is a generic type meaning "a value of type `T` that isn't ready yet." The `T` is what you get when it resolves — and `await` is the operation that opens the box and hands you the `T` inside:

```ts
async function loadCount(): Promise<number> {
  return 42;
}

const c = await loadCount();  // c: number  — await unwrapped Promise<number> to number
```

Note the two halves. The function's return type is annotated `Promise<number>` even though the body just `return`s `42` — because an `async` function *always* wraps its return value in a promise; that's the language rule from Part 1, now visible in the type. And `await loadCount()` peels exactly one layer off, turning `Promise<number>` into `number`. `Promise<T>` and `await` are a matched pair: one wraps, the other unwraps.

Now the tie you'll use constantly. `fetch` — the browser/Node API from [Part 2](../../part2_browser_and_node/index.md) — is typed like this:

```ts
const res = await fetch("https://example.com/api");  // res: Response
```

Hover `fetch` and you'll see it returns `Promise<Response>`. So `await fetch(...)` gives you a `Response` — and `res.json()` in turn returns `Promise<any>`, which is exactly the untyped-boundary problem chapter 6 will hand to Zod. For now, just register the shape: **a `fetch` is a `Promise<Response>`, and `await` is what turns it into a `Response`.** You've been relying on that generic since your first network call. *(Network calls are flaky in a "show me," so the runnable exercises below use a local `async` function; hovering `fetch` to confirm `Promise<Response>` is enough.)*

---

## `Map<K, V>` and `Set<T>`: keyed and unique collections

> **A plain object can act as a lookup table, but its keys are stringy and its type is loose. When you reach for a real `Map` or `Set`, how do you tell TypeScript what's inside?**

You pass the type arguments when you construct it. A `Map` has two — the key type and the value type — which is the `<K, V>` shape from last section, made concrete:

```ts
const ages = new Map<string, number>();
ages.set("ana", 30);      // ok
ages.set("beto", "old");  // Error: "old" is not a number
const x = ages.get("ana");  // x: number | undefined  (the key might be missing)
```

`Map<string, number>` locks the keys to `string` and the values to `number`, and every method inherits those types: `.set` rejects a non-number value, `.get` returns `number | undefined` (honest — the key may not be there, so narrow it before use, per chapter 4). A `Set` has just one type argument, the element type:

```ts
const tags = new Set<string>();
tags.add("typescript");
tags.add(42);  // Error: 42 is not a string
```

If you construct with initial data, inference fills the type arguments in for you — `new Map([["ana", 30]])` infers `Map<string, number>` — the same call-site inference from last section, so you often don't write the `<…>` at all. Write them explicitly when you start empty and add later, because there's nothing for TypeScript to infer from.

---

## `Record<K, V>`: the typed object-as-dictionary

> **Sometimes you don't want a `Map` — you want a plain object used as a dictionary, `{ ana: 30, beto: 25 }`, but typed. What names that shape?**

`Record<K, V>` is a generic type for "an object whose keys are of type `K` and whose values are all of type `V`." It's the object-literal counterpart to `Map`:

```ts
const ages: Record<string, number> = {
  ana: 30,
  beto: 25,
};
ages.carla = 40;   // ok — any string key, number value
ages.dani = "old"; // Error: "old" is not a number
```

`Record<string, number>` says "any string key is allowed, and every value must be a number." That's the everyday use — a dictionary keyed by arbitrary strings. But `K` can be narrower than `string`, and that's where `Record` earns its place over a plain `interface`: give it a *literal union* of keys and TypeScript will insist every one is present.

```ts
type Role = "admin" | "editor" | "viewer";

const permissions: Record<Role, boolean> = {
  admin: true,
  editor: true,
  viewer: false,
  // omit any one of the three → compile error: property missing
};
```

Now the object is checked for completeness: forget `viewer` and you get an error, and if someone later adds a fourth `Role`, every `Record<Role, …>` in the codebase lights up until you handle it. That "add a case and the compiler hunts down every place that must change" is the same exhaustiveness win discriminated unions gave you in chapter 4 — here applied to object shapes. `Record` appears again in the next section among the utility types, because it *is* one; you've just met it early since you already use its dictionary form.

---

## Reading a generic signature — the skill that outlasts any one library

> **You'll open a library whose functions you've never seen. Its docs are just type signatures full of angle brackets. How do you read them well enough to use it?**

The grammar is always the same: **`Name<TypeArgs>(valueArgs): ReturnType`**. Angle brackets hold *types*; round brackets hold *values*. Once you see that split, most signatures decode themselves. Three habits make it automatic:

- **Hover everything.** In your editor, hovering a value shows its resolved type (`res: Response`), and hovering a function shows its full generic signature with `T`, `K`, `U` still as letters. When the letters confuse you, hover an *actual call* — the tooltip often shows the resolved version (`map<number>`), the `U` already filled in with your real type.
- **Read the letters as roles, not noise.** `T` is "the type," `K` a key, `V` a value, `U` "some other type" (as in `.map`'s output). They're conventions; the docs pick them so that repeated letters signal repeated types. When you see the same letter twice — `(x: T): T` — that repetition *is* the promise.
- **Substitute a concrete type in your head.** Faced with `get(key: K): V | undefined` on a `Map<string, number>`, mentally replace `K` with `string` and `V` with `number`: "give it a `string`, get back `number | undefined`." Do that substitution and the abstract signature becomes the concrete call you're about to write.

This is the same "read the docs, don't guess" discipline from Layer 3's MDN habit, now pointed at type signatures. You will not memorise every library's API. You *will* get fluent at reading `Something<Type>` — and that fluency is what lets you pick up a new tool from its `.d.ts` alone.

---

## The mental model to keep

> **Generics aren't an exotic feature you switch on — they're the type system's everyday plumbing, and you've been fluent in it since day one. Any time you see `Something<Type>`, read it as "a Something *of* Type": `Array<string>` is an array of strings, `Promise<Response>` is a not-yet-ready Response (which `await` unwraps), `Map<string, number>` is a lookup from strings to numbers, `Record<Role, boolean>` is an object with one boolean per role. The grammar never changes — `Name<Types>(values): Return` — so reading a signature is always: angle brackets are types, round brackets are values, repeated letters are promises, and when in doubt, hover it or substitute a concrete type in your head.**

---

## Exercises — show me

Create each `.ts` file and run it with `tsx <file>`; for the type-error tasks, run `tsc --noEmit <file>` and show me the error text.

1. **(Q1)** Declare the same array once as `string[]` and once as `Array<string>`; show me they type-check identically. Then hover `.map` on it and read me back its signature, saying out loud what `T` and `U` are for `["ana", "beto"].map(s => s.length)` — and what type the result is.
2. **(Q2)** Write `async function loadCount(): Promise<number> { return 42; }`. `await` it into a `const`, hover the const, and show me it's `number`, not `Promise<number>`. One sentence: what does `await` do to a `Promise<T>`? Bonus: hover `fetch` somewhere and tell me its return type.
3. **(Q3)** Build a `Map<string, number>` empty, `.set` two entries, then try to `.set` a string value and show me the error. Hover the result of `.get("ana")` and explain why it's `number | undefined` and not just `number`.
4. **(Q4)** Type `Role = "admin" | "editor" | "viewer"` and a `Record<Role, boolean>`. Fill in all three, then delete one key and show me the compile error. In your own words: what does `Record<Role, boolean>` guarantee that `Record<string, boolean>` doesn't?
5. **(Q5)** Pick any array method you haven't hovered before (`.filter`, `.reduce`, `.find`…), hover it, and read its generic signature back to me — substituting the concrete element type of a real array. Tell me what the return type will be *before* you write the call, then write it and check you were right.
