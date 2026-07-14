*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 5: Generics & the utility types you'll use · reading time ~20–35 min · run every example with tsx.*

Since your very first TypeScript file you've treated `any` as a small defeat — the escape hatch that switches the compiler off for one value. Most of the time you can avoid it. But here is a function that, with only the tools you have so far, *forces* it on you: a function that returns the first element of an array.

```ts
function first(arr: any[]): any {
  return arr[0];
}
```

It works on any array — strings, numbers, `myUser` objects — which is exactly what you want. But watch what it costs:

```ts
const name = first(["ana", "beto"]);  // name: any  😞
name.toUpperCase();  // no autocomplete, no checking
name.wobble();       // also fine, apparently — and it crashes at runtime
```

You handed `first` an array of strings and it handed you back `any`. The link between "what went in" and "what comes out" is severed. `name` is a `string` — TypeScript *had* that fact and threw it away the moment it hit the `any[]` parameter. This chapter's first tool keeps the link intact.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one in your own words — and in the last section, you'll prove it.

1. Why does `any` "forget," and what does a generic remember that `any` can't?
2. What does `<T>` actually *mean*, and where does `T` get its value?
3. Do you have to spell out `T` at the call site, or does TypeScript work it out?
4. How do you write a generic that takes *two* independent types?
5. What are constraints (`<T extends …>`) for — how do you assume a little about `T` without going back to `any`?
6. Can a *type* be generic, or only a function?

---

## `<T>`: a parameter, but for types

> **You want one function that works across every type yet keeps each caller's type intact. `any` gives up the second half. What gives you both?**

Think about what a normal parameter does. `function greet(name: string)` has a *value* parameter — a blank labelled `name` that gets filled in when you call `greet("ana")`. A generic adds a second kind of blank: a **type parameter**, written in angle brackets before the value parentheses, that gets filled in with a *type* at the call site.

The tiniest possible example is the "identity" function — it just returns what you give it — and it's the "hello world" of generics precisely because the types are the whole point:

```ts
function identity<T>(x: T): T {
  return x;
}

const a = identity("ana");   // a: string
const b = identity(42);      // b: number
const c = identity(myUser);  // c: the type of myUser
```

Read the signature slowly. `<T>` declares a type parameter named `T`. Then `x: T` says "the argument is of that type," and `: T` says "and I return that same type." `T` is a single placeholder used in three places, so the compiler is now *promising* that whatever type flows in through `x` is exactly the type that flows back out. That promise is the thing `any` couldn't make.

`T` is just a name — a variable that lives in type-space. The convention is single capital letters (`T` for "Type," and you'll see `U`, `K`, `V` as you add more), but `identity<Thing>(x: Thing): Thing` is equally valid and sometimes clearer. Use `T` because everyone else does; know it's nothing magic.

Now fix the opening pain for real:

```ts
function firstElement<T>(arr: T[]): T | undefined {
  return arr[0];
}

const name = firstElement(["ana", "beto"]);  // name: string | undefined
const n = firstElement([1, 2, 3]);           // n: number | undefined
```

`arr: T[]` is "an array of some type `T`," and the return is `T | undefined` — honest, because an empty array has no first element. Compare `name` here (`string | undefined`) with `name` from the `any` version (`any`). The generic *remembered* that you passed strings. And notice the bonus: because the type is now `string | undefined`, TypeScript makes you narrow it before calling `.toUpperCase()` — exactly the [chapter 4](../../04_narrowing_and_discriminated_unions/index.md) discipline, handed to you automatically. `any` protected you from nothing; the generic protects you from the real bug.

*(This is the same idea as Java's `<T> T firstElement(T[] arr)` — a method parameterized by a type. TypeScript infers `T` more aggressively, which is the next point.)*

---

## You rarely write the `<T>` — inference fills it in

> **`identity<string>("ana")` would work. So why did you never type the angle brackets above?**

Because TypeScript **infers** the type argument from the values you pass. When you call `identity("ana")`, the compiler sees a `string` going into the `x: T` slot and concludes `T = string` on its own. You *can* be explicit — `identity<string>("ana")`, `firstElement<number>([1, 2, 3])` — and occasionally you'll need to when there's nothing to infer from (an empty array, say). But the day-to-day experience of using generics is that you don't see them at all: you call the function like any other and the right type just comes out. That invisibility is why the next section can show you that you've been using generics for weeks without knowing.

---

## Two types at once: `<K, V>`

> **One placeholder handles "same type in, same type out." What about a function whose inputs are two *different*, independent types?**

Declare more than one type parameter, comma-separated. A function that bundles a key and a value into a pair needs two:

```ts
function pair<K, V>(key: K, value: V): [K, V] {
  return [key, value];
}

const p = pair("age", 30);       // p: [string, number]
const q = pair(true, ["x"]);     // q: [boolean, string[]]
```

`K` and `V` are inferred independently — `string` and `number` in the first call, `boolean` and `string[]` in the second — and the returned tuple type reflects both exactly. There's nothing deeper here than "you can have two blanks instead of one," but it's worth seeing once, because `<K, V>` (key/value) is the exact shape of `Map` and `Record`, which you'll meet by name next section.

---

## Assuming a little about `T`: constraints

> **A generic `T` could be *anything*, so inside the function you can't touch it — no `.length`, no `.name`. How do you say "`T` can be anything, as long as it has a length"?**

Here's the wall you hit. Try to write "return the longer of two things":

```ts
function longest<T>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
  //       ^^^^^^ Error: Property 'length' does not exist on type 'T'.
}
```

TypeScript is right to complain. `T` might be `number`, which has no `.length`. A fully-open `T` gives you safety but no leverage — you can pass it around, but you can't *use* it. **Constraints** are how you buy back some leverage: `T extends <shape>` means "`T` can still be any type, provided it's assignable to this shape."

```ts
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

longest("hello", "hi");        // ok → T is string, returns string
longest([1, 2, 3], [4, 5]);    // ok → T is number[], returns number[]
longest(10, 20);               // Error: number is not assignable to { length: number }
```

`extends` here does **not** mean class inheritance the way it does in Java or in JS classes — read it as "conforms to" or "is at least." The constraint `{ length: number }` says: whatever `T` is, it must have a numeric `length`. Strings qualify, arrays qualify, `number` doesn't — and the error on `longest(10, 20)` is the compiler catching the mistake before it runs. Crucially, the return type is still `T`, not `{ length: number }`: pass a `string`, get a `string` back, with all its string methods intact. You constrained what goes in without flattening what comes out. That's the whole art of a constraint — assume the minimum you need, preserve everything else.

You'll reach for constraints most often when a generic function pulls a property off its argument. The canonical one, worth recognising because libraries use it everywhere, plucks a property by key:

```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const age = getProp(myUser, "age");  // type is exactly myUser's age field
```

Don't worry about fully decoding `keyof T` and `T[K]` — that's the type-level machinery this chapter deliberately leaves for later (section 3 names it). Just register the *shape*: `K extends keyof T` constrains `K` to "a key that actually exists on `T`," so `getProp(myUser, "nope")` is a compile error, and the return type is precisely the type of that one field. You'll *use* functions like this constantly; you don't need to *write* them yet.

---

## Types can be generic too, not just functions

> **`<T>` parameterized a function. Can a `type` or `interface` take a type argument the same way?**

Yes — and this is the bridge to the whole next section. A generic type is a shape with a blank in it:

```ts
type Box<T> = {
  value: T;
  updatedAt: Date;
};

const stringBox: Box<string> = { value: "ana", updatedAt: new Date() };
const numberBox: Box<number> = { value: 42, updatedAt: new Date() };
```

`Box<T>` is a template: `Box<string>` fills the blank with `string`, so `.value` is a `string`; `Box<number>` makes `.value` a `number`. One declaration, reused for every type of contents, each one type-checked correctly. You write `Box<string>` the same way you'd write `identity<string>` — you're passing a type as an argument, this time to a type instead of a function.

Hold that picture, because here's the punchline of the chapter: `Array<T>`, `Promise<T>`, `Map<K, V>` — the types you've been using since your first file — are exactly this. `string[]` is just a nicer way to write `Array<string>`. You already know generics. Next section only teaches you their names.

---

## The mental model to keep

> **A generic is a function (or a type) that takes a *type* as an argument. `<T>` declares a blank in type-space; it's filled in — almost always automatically, by inference — at the moment you call. Its whole job is to keep the connection between types that `any` throws away: same `T` in the parameter and the return means "what you passed is what you get back." When you need to actually *use* `T` inside the body, constrain it — `T extends { length: number }` — assuming the minimum you need while preserving everything else. You'll write simple ones and read complicated ones; that's the right balance for now.**

The one-sentence test: if you're about to write `any` on a function because "it works for anything," stop and ask whether the output type depends on the input type. If it does, you want a generic, not `any` — because `any` forgets and a generic remembers.

---

## Exercises — show me

Work in a scratch folder; create each `.ts` file and run it with `tsx <file>`. Where an exercise expects a *type error*, run `tsc --noEmit <file>` and show me the red error text rather than the program output.

1. **(Q1)** Write both `first(arr: any[]): any` and `firstElement<T>(arr: T[]): T | undefined`. Call each with `["ana", "beto"]`, assign the result to a `const`, and hover it. Show me the two inferred types side by side and say, in one sentence, what the generic remembered that `any` forgot.
2. **(Q2, Q3)** Write `identity<T>(x: T): T`. Call it three times — with a string, a number, and `myUser` (any object literal) — *without* writing the angle brackets. Hover each result and show me that `T` was inferred differently each time. Then write one call *with* explicit `<…>` and tell me when you'd bother.
3. **(Q4)** Write `pair<K, V>(key: K, value: V): [K, V]`. Call it as `pair("age", 30)` and `pair(true, ["x", "y"])`; show me the two tuple types TypeScript infers.
4. **(Q5)** Write `longest<T extends { length: number }>(a: T, b: T): T`. Show it working on two strings and on two arrays (return types intact), then call `longest(10, 20)` and show me the compile error. One sentence: why does the constraint let you write `a.length` inside the body?
5. **(Q6)** Write `type Box<T> = { value: T }`. Make a `Box<string>` and a `Box<number>`; then try to put a number into the `Box<string>`'s `.value` and show me the error. In your own words: how is `Box<string>` the same idea as `identity<string>`?
