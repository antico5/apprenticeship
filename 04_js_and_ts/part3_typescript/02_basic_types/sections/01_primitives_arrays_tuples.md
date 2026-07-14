*Part of Layer 4 — JavaScript & TypeScript · Part 3: TypeScript · Chapter 2: The basic types · reading time ~20–35 min · run every example with tsx.*

You spent two whole parts writing values with no labels on them. `const count = 0`, `const names = []`, `const point = [x, y]` — JavaScript was happy, and so were you, right up until the day `count` held `"0"` from a form field and `+ 1` gave you `"01"`. Chapter 1 showed you TypeScript quietly inferring types and swatting one such bug. Now you learn to *say* the types yourself — because at the edges of a program, where the interesting bugs live, there's nothing for inference to chew on and you have to state your intent out loud.

This section covers the atoms: the primitive types, the two ways to spell "a list of these," and the fixed-shape list called a tuple that most tutorials skip and you shouldn't. It ends with a first taste of the strangest idea in the whole type system — that a single, exact value like `"left"` can itself be a type.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you annotate a variable with a primitive type — and given how good inference is, when should you even bother?
2. What are the primitive type names, and why are `null` and `undefined` each a *type* as well as a value?
3. What are the two spellings of an array type, and are they actually the same?
4. What's a tuple, how is it different from a plain array, and when is that difference worth reaching for?
5. What does it mean that a *single value* like `"left"` can be a type — and why do `let` and `const` disagree about it?

---

## Annotating a primitive: the colon says the type

> **You write `let count = 0` and TypeScript already knows it's a number. So what is there left for you to type — and when is typing it a waste of keystrokes versus the thing that saves you?**

The syntax is one character: a colon after the name, then the type.

```ts
let count: number = 0;
let title: string = "axial";
let ready: boolean = false;
```

Note the lowercase. The primitive types are `string`, `number`, `boolean` — *not* `String`, `Number`, `Boolean`. The capitalized ones exist (they're the wrapper *object* types) and you almost never want them; if you write `let title: String` you'll eventually hit a confusing error, so build the habit now: **lowercase for primitives.**

Two notes for someone coming from Java. First, there's only `number` — no `int`, `long`, `double`, `float`. JavaScript has exactly one number type (a 64-bit float), so `3` and `3.5` are both just `number`. (There's a separate `bigint` for integers too large to hold safely, and a `symbol` type you'll rarely meet — mentioned so the words aren't a surprise, not because you need them today.) Second — and this is the habit to unlearn — in Java you *must* declare a type on every variable. In TypeScript you usually *shouldn't*:

```ts
let count = 0;          // inferred: number. The annotation would be noise.
let count: number = 0;  // redundant — inference already gave you exactly this.
```

Both are `number`. The second just says the same thing twice. So when *do* you annotate? The rule that will serve you for the rest of this part: **annotate the boundaries, let inference handle the interior.** A boundary is anywhere inference has nothing to work from —

```ts
let userInput: string;        // declared now, assigned later — nothing to infer from yet
const scores: number[] = [];  // an empty array — number[] or string[]? Inference can't tell
function area(w: number) {}   // parameters — a function's inputs are always a boundary
```

Inside a function, `const total = a + b`? Don't annotate — inference nails it, and an annotation there is just something extra to keep in sync. The skill isn't *declaring types*; it's knowing the handful of places where inference goes blind.

## `null` and `undefined`: values that are also types

> **You know `null` and `undefined` as *values* from Part 1. But you can also write them where a type goes. How can one word be both — and what does `strict` mode do about them?**

Both are values you already use, and both are also the names of types — types inhabited by exactly one value each:

```ts
let nothing: null = null;
let missing: undefined = undefined;
```

On their own these are near-useless (a variable that can only ever be `null` isn't doing much). You'll almost always meet them *combined* with another type, to mean "a string, or nothing":

```ts
let nickname: string | null = null;   // the | is a union — chapter 3's whole topic
```

That `|` union is chapter 3, so treat this as a teaser — but you need to see *why it matters here*, and the reason is `strict` mode, which you turned on in chapter 1. Under `strictNullChecks` (part of `strict`), `null` and `undefined` are **not** silently assignable to other types. This is the single most valuable safety feature in the language, and it's the opposite of most languages you've seen where any reference can secretly be null:

```ts
let name: string = null;   // ERROR: Type 'null' is not assignable to type 'string'.
```

TypeScript is forcing you to be honest: if a value can be absent, its type has to *say so* (`string | null`), and then it forces you to check for the absence before you use it. That's the mechanism that kills "cannot read property of null" before it ships. You'll lean on it constantly.

## Arrays: two spellings, one type

> **You've got a list of numbers. How do you say "array of number" — and why are there two ways to write it that mean exactly the same thing?**

```ts
let scores: number[] = [90, 82, 71];
let scores: Array<number> = [90, 82, 71];   // identical type
```

`number[]` and `Array<number>` are the *same type* — pick whichever reads better and be consistent. `number[]` is the common house style for simple cases; the `Array<number>` form is your first sighting of the angle-bracket "type-with-a-slot" notation (a *generic* — chapter 5), and it's the same shape you'll see in `Promise<User>` and `Map<string, number>`.

An array type is **homogeneous**: `number[]` is a list where *every* element is a number. If a literal is on the right, inference reads the type straight off it, so you rarely annotate a non-empty array:

```ts
const scores = [90, 82, 71];   // inferred number[] — no annotation needed
scores.push("oops");           // ERROR: 'string' is not assignable to parameter of type 'number'.
```

That second line is the payoff: TypeScript now guards the *whole* array. Every `.push`, every index access, every `.map` callback knows the elements are numbers, so a stray string is caught the moment you write it. Nested lists just stack the brackets — `string[][]` is a list of lists of strings (a grid) — and you can make a list read-only with `readonly number[]`, which drops the mutating methods (`.push`, `.pop`, `.sort`) so a shared array can't be quietly changed under you. (Read-only and immutability get their real treatment alongside object `readonly` in the next section.)

## Tuples: when *position* has meaning

> **An array is "any number of the same type." But what about a pair where the *first* slot is a name and the *second* is an age — two different types, exactly two of them, order matters? A `(string | number)[]` array would let you put them in either order and add a third. How do you pin the shape?**

That's a **tuple**: a fixed-length array where each *position* has its own type.

```ts
let point: [number, number] = [0, 0];       // exactly two numbers: x, y
let entry: [string, number] = ["Ada", 36];  // a name, then an age — in that order
```

The compiler now enforces the shape on all three axes — length, order, and per-position type:

```ts
point = [1, 2, 3];      // ERROR: Source has 3 element(s) but target allows only 2.
point = [1, "two"];     // ERROR: Type 'string' is not assignable to type 'number'.
entry = [36, "Ada"];    // ERROR: the string and number are in the wrong slots.
```

And destructuring keeps every position's type, which is where tuples feel good to *use*:

```ts
const [x, y] = point;         // x: number, y: number
const [name, age] = entry;    // name: string, age: number
```

One honest wart, because you'll hit it and wonder: TypeScript does **not** stop `point.push(99)`. Tuples permit `.push` (a long-standing hole in the type), so the fixed length is enforced on *assignment* but not against every mutation. Don't rely on tuples to be truly immutable — if you need that, `readonly [number, number]`. Know the sharp edge so it doesn't surprise you.

**So when do you reach for a tuple instead of a plain array or an object?** The test is: *do the positions mean different things, is the length fixed, and is a name overkill?* Three honest cases:

- **Coordinates and pairs** — `[number, number]` for a point, `[number, number, number]` for RGB. The positions are conventional; nobody needs `{ x, y }`.
- **Returning two related-but-different values from one function.** This is the big one, and you'll recognize it the instant you meet React: `const [value, setValue] = useState(0)` returns a tuple — a value and its setter — precisely so *you* get to name them at the call site. (React is Layer 5; the *shape* is a tuple, and now you know why the destructuring works.)
- **Key–value entries** — `Object.entries(obj)` hands you `[string, unknown]` pairs.

If the positions would be clearer with *names* (`{ name, age }` beats `[string, number]` the moment there are more than two, or the types are the same and could be confused), use an object — that's the next section. Tuple when position is the meaning; object when names are.

## The teaser: a single value as a type

> **Here's the idea that breaks everyone's brain the first time. `let mode: "dark"` — where `"dark"` is not a value but a *type*. What could a type with one possible value be *for*?**

A **literal type** is a type inhabited by exactly one value. `"dark"` as a type accepts the string `"dark"` and nothing else:

```ts
let mode: "dark" = "dark";
mode = "light";   // ERROR: Type '"light"' is not assignable to type '"dark"'.
```

Useless alone — but combine it with the union `|` from earlier and it becomes one of the most useful tools in the language: a type that is a *fixed menu of allowed values*.

```ts
let direction: "left" | "right" | "up" | "down";
direction = "left";    // fine
direction = "diagonal";  // ERROR: not on the menu — typo caught at compile time
```

That's an enum's worth of safety with no ceremony, and it's why you'll rarely reach for TypeScript's actual `enum`. The full treatment — unions of literals to model status fields, sizes, roles — is chapter 3. Here's the one piece you need *now*, because it explains a behavior you'll otherwise trip over: **`const` and `let` infer literals differently.**

```ts
let mutableMode = "dark";      // inferred type: string  (widened)
const fixedMode = "dark";      // inferred type: "dark"  (the literal)
```

Why the split? A `let` can be reassigned, so TypeScript *widens* the literal to its general type (`string`) — assuming you'll want to put other strings there later. A `const` can never be reassigned, so its type can safely stay the exact value: `"dark"`. This matters the moment you pass values into things that expect a literal union — a widened `string` won't fit a `"left" | "right"` slot even when the actual value is `"left"`:

```ts
let dir = "left";                       // widened to string
let move: "left" | "right" = dir;       // ERROR: 'string' is not assignable to '"left" | "right"'
```

The fix, when you need a whole object's strings frozen to their literals, is `as const`:

```ts
const config = { mode: "dark" } as const;  // mode is "dark", not string
```

File that away — `as const` will come back the moment you build config objects and discriminated unions. For today, just carry the rule: **`const` remembers the exact value; `let` widens to the general type.**

---

## The mental model to keep

> **A type is a *set of allowed values*, and everything in this section is a way to describe that set. A primitive (`string`, `number`, `boolean`) is a big set; a literal (`"dark"`) is a set of one; `null` and `undefined` are one-value sets that `strict` mode refuses to fold into others silently. `number[]` / `Array<number>` is "any length, all one type"; a tuple `[string, number]` is "fixed length, each position its own type." You annotate the *boundaries* — parameters, empty inits, later-assigned variables — and let inference read the *interior* off the values. `const` pins a value to its exact literal type; `let` widens it.**

---

## Exercises — show me

Set up a scratch `.ts` file for each. The rhythm, every time: **`npx tsx file.ts`** to *run* it, and **`npx tsc --noEmit`** (or watch your editor's red underlines) to *type-check* it. Several exercises ask you to write code that's deliberately wrong — the point is to see `tsc` catch it while `tsx` runs the broken version anyway, because `tsx` doesn't type-check.

1. **(Q1, Q2)** Declare `let count: number = 0`, `let title: string`, `let ready: boolean`. Then write `let count2 = 0` with *no* annotation and hover it in your editor — show me it's already `number`, and tell me in one sentence why the annotation on `count` was redundant but the one you'd put on a function parameter isn't. Now add `title = 42;` and `let name: string = null;` — run `tsc --noEmit` and read me the two errors out loud. Then run the file with `tsx` and tell me what happened to the type errors.
2. **(Q3)** Type one list as `number[]` and an identical one as `Array<number>`; confirm your editor shows them as the same type. Add `scores.push("oops")` and show me `tsc` catching it. Then make a `readonly number[]` and try to `.push` to *that* — show me the different error, and say in one line what `readonly` removed.
3. **(Q4)** Write `let point: [number, number] = [0, 0]`. Add three deliberate errors — a three-element assignment, a `[number, string]` swap, and a wrong-order `entry`. Run `tsc --noEmit` and read me all three. Then run the file with `tsx` and show me it executes anyway. Finally, add `point.push(99)` and tell me why `tsc` *doesn't* complain about that one — what's the wart?
4. **(Q4)** Write a function that returns a `[boolean, () => void]` tuple (a flag and a function that flips it), destructure the result into `isOn` and `toggle`, then write `isOn.toUpperCase()`. Show me `tsc` catching it (`isOn` is a boolean), then run the *same file* with `tsx` and show me the runtime `TypeError` — the exact bug the compiler warned you about, now crashing. One sentence: what did `tsx` skip?
5. **(Q5)** Declare `let a = "dark"` and `const b = "dark"`; hover both and tell me why one is `string` and the other is `"dark"`. Then declare `let theme: "dark" | "light"`, assign `"dark"` (fine) and `"blue"` (error — show me), and finally try `let theme2: "dark" | "light" = a` and explain, in your own words, why the widened `let a` won't fit even though its value is literally `"dark"`.
