*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 2: The basic types · reading time ~20–35 min · run every example with tsx.*

The types so far described *data* — a string, a shape, a list. These four describe the *edges of the type system itself*: the hole you can cut in it (`any`), the safe airlock for values you can't vouch for yet (`unknown`), the value that can't exist (`never`), and the honest "nothing here" (`void`). They feel abstract until you notice that the single most important place in any real app — the boundary where your clean typed code meets messy data from *outside* (a `fetch` response, a `JSON.parse`, a form field, a third-party library) — is exactly where these four decide whether your types are worth anything at all. Get this section right and you know how to hold that boundary. Get it wrong — reach for `any` every time it's inconvenient — and you've paid for a type system and switched it off.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does `any` actually do — and why is reaching for it usually a mistake?
2. What is `unknown`, how is it the *safe* `any`, and why does it force you to narrow before you touch the value?
3. What is `never`, where does it show up, and what's the exhaustiveness trick it powers?
4. What is `void`, and how is it different from `undefined` and `never`?
5. Given a messy value, which of these four do you reach for — a decision guide you can run in your head?

---

## `any`: the escape hatch that turns checking *off*

> **Sometimes you genuinely don't know a value's type and TypeScript is in your way. `any` makes the red line disappear. So why is it the most dangerous word in the language?**

`any` means "stop checking this value — trust me." And TypeScript obeys, completely. Once a value is `any`, *every* operation on it is allowed, no questions asked:

```ts
let x: any = 42;
x.foo.bar();        // no error — TypeScript checks nothing
x();                // no error — call it like a function? sure
const n: number = x;   // no error — assign it to anything at all
```

Not one of those lines is flagged. `any` doesn't *widen* the type — it *disables the checker* for that value. And it's contagious: the moment an `any` flows into another variable, that one goes unchecked too. One `any` at the top of a data flow quietly voids the guarantees on everything downstream.

The reason this matters beyond principle: `any` sneaks in *on its own*, and you have to notice. The biggest source is `JSON.parse`, which is typed to return `any` — so every response body, every `localStorage` read, arrives with checking already off:

```ts
const data = JSON.parse('{"x":1}');   // data: any
const total = data.anything.at.all * 2;   // no error — and a guaranteed runtime crash
```

Other sources: an uninitialized `let x;`, values from untyped `.js` libraries, and — of course — anywhere *you* type `: any` to make an error go away. That last one is the temptation to resist. Silencing a type error with `any` isn't fixing it; it's unplugging the smoke detector because it's beeping. The rule: **treat `any` as a code smell.** You'll need it a handful of times in your career, always isolated to one line with a comment explaining why. Ninety-nine times out of a hundred, the thing you actually want is its safe twin.

## `unknown`: the *safe* `any`

> **You have a value whose type you truly don't know — a `fetch` result, say. `any` lets you do anything with it (and crash). What you want is a box that will *hold* anything but won't let you *use* it until you've proved what's inside. That's `unknown`.**

`unknown` is "I don't know the type" — same as `any` on the *way in*: any value is assignable to an `unknown`. The difference is on the *way out*. Where `any` lets you do everything, `unknown` lets you do **nothing** until you narrow it — until you *prove* to the compiler what it is:

```ts
let value: unknown = JSON.parse('{"name":"Ada"}');
value.name;             // ERROR: 'value' is of type 'unknown'.
const s: string = value;   // ERROR: 'unknown' is not assignable to 'string'.
```

TypeScript blocks both — reaching into it, and assigning it somewhere concrete — because you haven't earned the right yet. You earn it by **narrowing**: a runtime check that proves the type, after which TypeScript trusts the value inside that block:

```ts
if (typeof value === "string") {
  value.toUpperCase();   // fine here — inside the check, value is a string
}
```

This is *the* pattern for the boundary of your app, and it's worth stating as a principle you'll carry into Layer 5: **data crossing into your program is `unknown` until you validate it; once validated, it's typed forever inside.** A `fetch` body, a parsed JSON string, a webhook payload, a form submission — none of them are the type you *wish* they were just because you annotated a variable. `JSON.parse` handing you `any` is the trap; the disciplined move is to catch it as `unknown` and force yourself through a check:

```ts
const raw: unknown = JSON.parse(text);   // deliberately unknown, not any
// ...now you MUST validate before use — the compiler won't let you skip it
```

Doing that validation *by hand* — `typeof` here, `"name" in x` there — is tedious and easy to get wrong, which is the exact pain that makes a validation library land as relief later: **Zod** (Layer 5) turns "prove this `unknown` is a `User`" into one line, and the narrowing tools that make hand-checks bearable are chapter 4. For now, the load-bearing idea is the discipline: **`unknown` at the door, narrow, then trust.**

## `never`: the type with no values

> **`void` is "returns nothing." But what's the type of a function that doesn't return *at all* — one that always throws? And how can a type that can *never hold a value* be the most useful safety net in a `switch`?**

`never` is the empty type — the set of *zero* values, nothing can be one. It shows up in two places, and the second is the one you'll actually deploy.

First, as the return type of a function that never finishes normally — it throws, or loops forever:

```ts
function fail(message: string): never {
  throw new Error(message);
}
```

It returns `never` because control never comes back to the caller — there's no value, not even `undefined`. Fine, mildly interesting. The *useful* use is **exhaustiveness checking**, and it's a genuine superpower for keeping code correct as it grows. The trick: in the `default` branch of a switch over a fixed set of cases, assign the leftover value to a `never`. If you've handled every case, nothing reaches the default and it compiles. If you *add a case later and forget to handle it*, that unhandled value leaks into the `never` assignment and the compiler stops you — pointing at the exact spot:

```ts
type Shape = "circle" | "square";

function area(shape: Shape): number {
  switch (shape) {
    case "circle": return 3.14;
    case "square": return 4;
    default: {
      const _exhaustive: never = shape;   // compiles: nothing reaches here
      return _exhaustive;
    }
  }
}
```

Now imagine the app grows and someone adds `"triangle"` to `Shape` but forgets the new `case`. The `"triangle"` value flows into the default, and:

```ts
type Shape = "circle" | "square" | "triangle";   // added a case...
// ...but forgot to handle it, so in the default:
const _exhaustive: never = shape;
// ERROR: Type '"triangle"' is not assignable to type 'never'.
```

The compiler just found a bug that doesn't exist yet — every place you forgot to update when the data model changed. That's `never` earning its keep, and it's a direct preview of chapter 4's **discriminated unions**, where this exact pattern guards your loading/success/error states. (Notice this only works because those `"circle" | "square"` are *literal types* from the last section — the fixed menu is what makes "did you handle all of it?" a question TypeScript can answer.)

## `void`: the honest "nothing to use"

> **You met `void` last section as a function that returns nothing. Now that `never` and `undefined` are on the table too — three flavors of "nothing" — how do you keep them straight?**

`void` is the return type of a function that *does* return, but hands back nothing worth using — it ran for its side effect:

```ts
function save(record: { id: number }): void {
  localStorage.setItem(String(record.id), "…");   // side effect; nothing useful comes back
}
```

The three "nothings" trip everyone up once, so here they are side by side:

| Type | Means | Where you see it |
|---|---|---|
| `void` | "a function returns, but ignore the value" | side-effect functions (`logLine`, `save`, event handlers) |
| `undefined` | the specific *value* `undefined` | an optional property, a not-yet-assigned variable, a missing lookup |
| `never` | "this point is unreachable / this function never returns" | a function that always throws; the impossible default branch |

The one-line test: `void` is about a *function's return you don't care about*; `undefined` is a *real value* you might hold and check for; `never` is *"this can't happen"* made into a type. (`console.log(...)` returns `undefined` at runtime but its *type* is `void` — a perfect illustration of "returns something, but treat it as nothing.")

## The decision guide

> **A value lands in front of you and you have to give it a type. `any`, `unknown`, `void`, `never` — which one? Run this in your head.**

- **You know the type** (or inference does) → *annotate the real type* (`string`, `{ name: string }`, …). These four are edges; the real type is the default. If you're reaching for one of these, ask "do I actually not know?" first.
- **Data from outside you haven't checked yet** — `fetch`, `JSON.parse`, form input, an untyped library → **`unknown`**, then narrow before use. This is the answer far more often than people think.
- **A function that does a side effect and returns nothing to use** → **`void`** return.
- **A branch or function that genuinely can't produce a value** — always throws, or an exhaustive switch's dead-end default → **`never`**.
- **You want to switch type-checking off** → almost never. What you *feel* you want is `any`; what you *actually* want is nearly always `unknown` plus a narrow, or the ten minutes it takes to write the real type. Keep `any` for genuine emergencies, isolate it to one line, and leave a comment saying why.

The through-line: `any` and `unknown` both mean "I don't know the type," but `any` resolves the doubt by *abandoning safety* and `unknown` resolves it by *demanding proof*. Reach for the one that makes you prove it.

---

## The mental model to keep

> **These four types describe the *edges*, not the data. `any` turns checking **off** — any operation allowed, safety abandoned, contagious to everything it touches; a smell, used rarely and in the open. `unknown` is the **safe** `any`: holds anything, lets you do nothing until you *narrow* and prove the type — the pattern for every boundary where outside data (`fetch`, `JSON.parse`, forms) enters your program. `never` is the **impossible** type, no values — the return of a function that never comes back, and the exhaustiveness net that makes the compiler catch the case you forgot to handle. `void` is a function's **return you ignore**. When a value lands in front of you: know the type → annotate it; came from outside → `unknown`, then narrow; side effect → `void`; can't happen → `never`; want to turn checking off → you almost certainly meant `unknown`.**

---

## Exercises — show me

One scratch `.ts` file each. Same rhythm: **`npx tsx file.ts`** to run, **`npx tsc --noEmit`** to type-check. This section's whole lesson lives in the gap between those two commands, so run *both* every time.

1. **(Q1)** Write `let x: any = 42` and then `x.foo.bar()`, `x()`, and `const n: number = x`. Run `tsc --noEmit` and show me it reports *nothing* — checking is off. Then run the file with `tsx` and show me the runtime crash on `x.foo.bar()`. In one sentence: what did you actually buy by writing `: any`? Then show me the sneaky version: `const data = JSON.parse('{"x":1}')`, hover `data`, and tell me its type and why that's a trap.
2. **(Q2)** Take the same JSON but type it `const raw: unknown = JSON.parse('{"name":"Ada"}')`. Write `raw.name` and `const s: string = raw` and show me `tsc` blocking *both* — read the errors. Then narrow with `if (typeof raw === "object" && raw !== null && "name" in raw)` and use it inside, showing the error clear. One line: state the boundary rule (`unknown` at the door → narrow → trust) in your own words.
3. **(Q3)** Build the exhaustive switch: `type Shape = "circle" | "square"`, a function returning a number per case, and a `default` that assigns `shape` to `const _exhaustive: never`. Show me it compiles. Now add `"triangle"` to `Shape`, *don't* add its case, run `tsc --noEmit`, and show me the error landing on the `never` line. Explain what the compiler just protected you from — and why it only works because those are literal types.
4. **(Q4, Q5)** Rapid fire, one line each, your own words: the difference between `void`, `undefined`, and `never`; why `console.log(...)`'s type is `void`; and — the payoff — for each of these three, say which of `any`/`unknown`/`void`/`never` you'd reach for and why: (a) the body returned by `await fetch(...).then(r => r.json())`; (b) a `handleClick` function wired to a button; (c) a helper `assertNever(x)` you call in a `default` branch that should be unreachable.
