# The iteration toolkit — naming what your loop means

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 6: Arrays & collections · reading time ~35–45 min · run every example — this is the section you'll use every working day.*

You already know how to loop — the control-flow chapter's `for` and `for...of`. You can solve *any* array problem with a hand-rolled loop and enough patience, so why a whole section of methods that do what a loop already does?

Because a `for` loop hides your intent. Watch:

```js
const total = [];
for (let i = 0; i < prices.length; i++) {
  total.push(prices[i] * 1.21);
}
```

Read that cold and you have to *run it in your head* — step an index, index in, multiply, push — before you realise it's just "apply tax to each price." The loop spends its words on the *machinery of stepping*, none on the *meaning*. Now watch it say what it means:

```js
const total = prices.map(p => p * 1.21);
```

"Map each price through *times 1.21*." No index, no manual push, no off-by-one to get wrong — and the name `map` announces the shape of the operation before you read a single detail. It turns out that **almost every loop you'll ever write is one of five shapes**: transform each item, keep some items, boil the whole thing down to one value, find one item, or check a condition across items. This section gives each shape its own named method. Learn them until they're reflexes — this is the single most-used family of tools in a fullstack developer's day.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why prefer `map`/`filter`/`reduce` over a hand-written `for` loop — what does the named method say that the loop doesn't?
2. What is the exact job of `map`, and why must its callback **return** a value?
3. When do you reach for `filter` versus `find` versus `some`/`every` — the "which items / which one / is there any / are they all" family?
4. What is `reduce`, really — the universal tool the others are special cases of — and how do you read one without fear?
5. What's the one callback signature they all share, and what are the second and third arguments?
6. Why is `sort` a trap straight out of the box, and how does a comparator fix both of its famous gotchas?
7. What do `flat` and `flatMap` do, and when do you actually need them?

---

## The one thing they all have in common: a callback

Every method in this section takes a **function as an argument** — a function you write and hand in, which the method calls once for each element. That's the higher-order-function idea from the functions chapter, now earning its keep. That handed-in function is the **callback**, and across the *entire* toolkit it receives the same three arguments, in the same order:

```js
array.someMethod((element, index, array) => { /* ... */ });
```

- `element` — the current item (you'll use this always).
- `index` — its position, `0`-based (use it sometimes).
- `array` — the whole array being walked (use it rarely).

You're free to accept only what you need — `arr.map(x => ...)` takes just the element, `arr.map((x, i) => ...)` takes element and index. That one uniform shape is why, once you've learned `map`, you've half-learned all the others. Let's take them in order of how often you'll type them.

---

## `forEach` — do something for each (and return nothing)

`forEach` is the closest to a plain loop: it runs your callback for every element, purely for the **side effect**, and hands back `undefined`.

```js
const users = [
  { name: "Ana", active: true },
  { name: "Beto", active: false },
];

users.forEach((u, i) => {
  console.log(`${i}: ${u.name}`);
});
// → 0: Ana
// → 1: Beto
```

Use it when you truly just want to *do* a thing per element — log, send, append — and you're not building a result. But notice the trap that its very convenience sets: because `forEach` returns nothing, the moment you catch yourself declaring an empty array or accumulator *before* a `forEach` and `push`ing into it inside, **you've reached for the wrong tool** — that's a `map`, `filter`, or `reduce` wearing a disguise. Two more limits: you can't `break` out of a `forEach` early, and it doesn't play with `await` — both things a real `for...of` loop handles, and both details that bite later. `forEach` is fine; it's just narrower than it looks.

---

## `map` — transform each item into a new array

> **You have an array of user objects and you need an array of just their names. Or prices, and you need prices-with-tax. Same length, each item passed through the same transformation. What's the shape?**

`map` is the workhorse. It builds a **brand-new array**, the **same length** as the original, each element whatever your callback **returns** for the corresponding input:

```js
const users = [{ name: "Ana" }, { name: "Beto" }, { name: "Carla" }];

const names = users.map(u => u.name);
console.log(names);   // → [ 'Ana', 'Beto', 'Carla' ]

const prices = [30, 45, 12];
const withTax = prices.map(p => Math.round(p * 1.21));
console.log(withTax); // → [ 36, 54, 15 ]
console.log(prices);  // → [ 30, 45, 12 ]   — untouched; map is non-mutating
```

The word to burn in: **return**. `map` collects return values; a callback that doesn't return hands it `undefined`, and you get an array full of them. This is *the* beginner `map` bug, and it hides behind curly braces:

```js
// BROKEN — braces make a function body, and there's no `return`
const bad = prices.map(p => { p * 1.21 });
console.log(bad);   // → [ undefined, undefined, undefined ]

// FIXED — either drop the braces (implicit return)...
const good1 = prices.map(p => p * 1.21);
// ...or keep the braces and return explicitly
const good2 = prices.map(p => { return p * 1.21; });
```

Recall from the functions chapter: an arrow with braces `=> { }` returns nothing unless you say `return`; without braces, `=> expr` returns the expression. `map` cares intensely about the difference.

`map` is your bridge from *data* to *anything shaped like the data*: user objects → names, rows → HTML strings, numbers → formatted strings. In Layer 5, rendering a React list is literally `items.map(item => <Row ... />)` — the same `map`, turning data into UI. It's the single most important method in frontend work.

---

## `filter` — keep the items that pass a test

> **You have all the users, but you want only the active ones. Same items, fewer of them. What's the shape?**

`filter` builds a new array of only the elements for which your callback returns a **truthy** value. That callback is a **predicate** — it answers yes/no. The result is the same *kind* of thing, `0` to `length` of them:

```js
const users = [
  { name: "Ana", active: true },
  { name: "Beto", active: false },
  { name: "Carla", active: true },
];

const activeUsers = users.filter(u => u.active);
console.log(activeUsers.length);          // → 2  (Beto dropped out)

const nums = [4, 9, 15, 22, 7];
console.log(nums.filter(n => n > 10));    // → [ 15, 22 ]
```

`filter` keeps *every* item that passes — the result can be empty, the whole array, or anything between. The next pair is what you want when you're after *one*.

---

## `find` / `findIndex` — the first one that matches

`filter` gives you *all* the matches as an array. Often you want just the **first** match, as the item itself — `find` does exactly that, returning the element or `undefined` if none match:

```js
const users = [
  { id: 1, name: "Ana" },
  { id: 2, name: "Beto" },
];

const beto = users.find(u => u.id === 2);
console.log(beto);          // → { id: 2, name: 'Beto' }

const missing = users.find(u => u.id === 99);
console.log(missing);       // → undefined
```

This is how you look an object up by its contents — which `includes`/`indexOf` couldn't do, since they compare by reference. `find` runs your predicate, so you match on whatever you like (`u.id === 2`, `u.email === wanted`). Its sibling `findIndex` returns the *position* of the first match, or `-1`:

```js
console.log(users.findIndex(u => u.id === 2));   // → 1
console.log(users.findIndex(u => u.id === 99));  // → -1
```

The choice: **`find` when you want the item, `findIndex` when you want its position** (usually to then update or remove it). Both stop at the first hit — they don't scan on once they've found their answer.

---

## `some` / `every` — a yes/no across the whole array

> **Not "which items" but a single true/false about the array as a whole: is *any* cart item out of stock? Are *all* the quiz answers correct?**

`some` returns `true` if **at least one** element passes your predicate; `every` returns `true` only if **all** of them do:

```js
const cart = [
  { name: "Book", inStock: true },
  { name: "Lamp", inStock: false },
];

console.log(cart.some(item => !item.inStock));    // → true  (at least one is out)
console.log(cart.every(item => item.inStock));    // → false (not all are in)

const answers = [true, true, true];
console.log(answers.every(Boolean));              // → true  (all truthy)
```

Both **short-circuit** — `some` stops at the first match, `every` at the first failure. They're the self-documenting way to say "any?" and "all?" — far clearer than the clumsy `filter(...).length > 0` (that's `some`) people too often write instead. Say what you mean.

That's four of the five shapes — transform, keep, find one, test. The fifth is the general engine beneath them all.

---

## `reduce` — boil the whole array down to one value

> **You need the *sum* of the prices — one number out of many. `map` gives an array, `filter` gives an array, `find` gives one item. What gives you a single computed value built from every element?**

`reduce` is the one people find intimidating, then see everywhere once it clicks. It walks the array carrying an **accumulator** — a running result — and each step your callback takes `(accumulator, currentItem)` and returns the *next* accumulator. You seed it with a starting value:

```js
const prices = [30, 45, 12];

const total = prices.reduce((sum, price) => sum + price, 0);
//                          └── callback ──┘          └ initial value
console.log(total);   // → 87
```

Read it as: "start `sum` at `0`; for each `price`, the new `sum` is `old sum + price`." Trace it and the fog lifts:

| step | `sum` coming in | `price` | returns (`sum + price`) |
|---|---|---|---|
| 1 | `0` (initial) | `30` | `30` |
| 2 | `30` | `45` | `75` |
| 3 | `75` | `12` | `87` |

The final returned accumulator, `87`, is the result. That's the whole mechanism.

Two rules to keep you safe. **First: always pass the initial value** (the second argument). Omit it and `reduce` seeds from the first element — subtly different, and worse, it *throws* on an empty array. Passing `0`, `[]`, or `{}` states your intent and never throws. **Second: the accumulator can be any shape you want** — that's `reduce`'s real power. It needn't be a number:

```js
// reduce INTO AN OBJECT — count items per category
const items = [
  { name: "Book", type: "media" },
  { name: "Pen",  type: "office" },
  { name: "DVD",  type: "media" },
];

const counts = items.reduce((acc, item) => {
  acc[item.type] = (acc[item.type] ?? 0) + 1;
  return acc;                       // ← reduce needs the accumulator back each step
}, {});                             // ← seed: an empty object
console.log(counts);                // → { media: 2, office: 1 }
```

Here's the insight that makes `reduce` less scary: **`map`, `filter`, `some`, and `every` are all special cases of `reduce`** — summing is reduce-into-a-number, grouping is reduce-into-an-object. That's also the rule for *when* to use it: **reach for `reduce` only when your result isn't the shape another method already gives you.** "An array the same length"? use `map`. "A shorter array"? `filter`. "One number, object, or other custom thing folded from every element"? — *that's* `reduce`. Forcing a `reduce` where a `map` would do writes code nobody enjoys reading.

---

## `sort` — the tool with two famous traps

> **`[10, 9, 100, 2].sort()` — obviously that gives `[2, 9, 10, 100]`, right?**

No. It gives `[10, 100, 2, 9]`, and the reason is the first of two traps every developer hits exactly once.

**Trap one: the default sort compares as strings.** With no arguments, `sort` converts every element to a string and compares character by character — so `"100"` sorts before `"2"` (it compares the first character, `'1'` vs `'2'`). It's alphabetical, not numerical:

```js
console.log([10, 9, 100, 2].sort());   // → [ 10, 100, 2, 9 ]   😱
```

The fix is a **comparator** — a callback taking two elements `(a, b)` that returns a *number* telling `sort` their relative order: **negative** means "`a` comes first," **positive** means "`b` comes first," **zero** means "leave their order alone." For numbers, subtraction is the whole trick:

```js
console.log([10, 9, 100, 2].sort((a, b) => a - b));   // → [ 2, 9, 10, 100 ]   ascending
console.log([10, 9, 100, 2].sort((a, b) => b - a));   // → [ 100, 10, 9, 2 ]   descending
```

`a - b` is negative when `a < b` (so `a` goes first — ascending), positive when `a > b`, zero when equal. Flip to `b - a` for descending. The same comparator idea sorts objects by a field, which you'll do constantly:

```js
const users = [{ name: "Beto", age: 30 }, { name: "Ana", age: 25 }];
users.sort((a, b) => a.age - b.age);              // youngest first
users.sort((a, b) => a.name.localeCompare(b.name)); // alphabetical, accent-aware
```

For strings, use `localeCompare` (you can't subtract strings); it handles accents and locale rules too, which matters for Spanish names.

**Trap two: `sort` mutates.** It sorts the array **in place** *and* returns that same (now-reordered) array — it does not hand you a sorted copy. So this innocent line quietly wrecks the original:

```js
const scores = [5, 2, 8, 1];
const sorted = scores.sort((a, b) => a - b);
console.log(sorted);   // → [ 1, 2, 5, 8 ]
console.log(scores);   // → [ 1, 2, 5, 8 ]   — the ORIGINAL got reordered too!
```

`sort` and `reverse` are the two mutators hiding in an otherwise non-mutating toolkit — a callback to last section's table. When you must keep the original intact (and the immutability chapter argues you almost always should), **sort a copy**:

```js
const sorted = [...scores].sort((a, b) => a - b);   // spread first, then sort the copy
console.log(scores);   // → [ 5, 2, 8, 1 ]   — safe
```

(Reassurance: modern `sort` is *stable* — equal elements keep their original order — so sorting by one field then another composes predictably.)

---

## `flat` / `flatMap` — when items produce arrays

Sometimes you end up with an array *of arrays* and want it levelled out. `flat` does exactly that, one level deep by default:

```js
console.log([[1, 2], [3, 4], [5]].flat());   // → [ 1, 2, 3, 4, 5 ]
console.log([1, [2, [3, [4]]]].flat(2));     // → [ 1, 2, 3, [4] ]   (depth 2)
```

The more useful sibling is `flatMap` — a `map` whose callback returns an *array* per item, flattened one level automatically. The shape for "each input expands into zero, one, or many outputs":

```js
const sentences = ["hello world", "how are you"];
const words = sentences.flatMap(s => s.split(" "));
console.log(words);   // → [ 'hello', 'world', 'how', 'are', 'you' ]
//   a plain map would give [ ['hello','world'], ['how','are','you'] ] — nested
```

`flatMap` also lets you *drop* items by returning `[]` — a map-and-filter in one pass — but reach for it mainly when your transformation yields a list per element. Both are non-mutating, like the rest of the family.

---

## The mental model to keep

> **Stop writing loops that *step*; start naming what you *mean*.** Transform each item → `map`. Keep some → `filter`. Find one → `find`/`findIndex`. Any? / All? → `some`/`every`. Fold everything down to one custom value → `reduce` (the general engine the others are special cases of). Just do a side effect → `forEach`. They all take the same `(element, index, array)` callback; `map` and `filter` (and `slice`, `concat`, `flat`, `flatMap`) hand you a **new** array and leave the original alone — the two exceptions, `sort` and `reverse`, **mutate in place**, so sort a `[...copy]` when the original matters. Reach for `reduce` only when the answer isn't the shape another method already gives you. Write the method, not the machinery — your code will say *why*, not just *how*.

---

## Exercises — show me

Use this dataset (paste it into your scratch file), and **predict every result as a comment before running**:

```js
const products = [
  { id: 1, name: "Keyboard", price: 40, inStock: true,  tags: ["office", "tech"] },
  { id: 2, name: "Mug",      price: 12, inStock: false, tags: ["kitchen"] },
  { id: 3, name: "Monitor",  price: 210, inStock: true, tags: ["tech"] },
  { id: 4, name: "Notebook", price: 6,  inStock: true,  tags: ["office", "paper"] },
];
```

1. **(Q1, Q2, Q5)** Use `map` for three arrays: just the product names; `"Keyboard — $40"`-style strings; and `"1. Keyboard"`-style numbered strings that use the callback's **second argument** (the index). Then rewrite the first as an old-style `for` loop and tell me, in one sentence, what the `map` version says that the loop doesn't.
2. **(Q2)** Deliberately write the broken `products.map(p => { p.name })` (braces, no return), log it, and explain what you get and the one-word fix.
3. **(Q3)** With `filter`, get the in-stock products; with `find`, get the single product named `"Monitor"`; with `findIndex`, get its position. In one line each: why did you pick `filter` for the first and `find` for the second?
4. **(Q3)** Answer two yes/no questions about the array with `some` and `every`: "is anything out of stock?" and "is everything under $300?" Then rewrite the first one as a `filter(...).length` expression and say which reads better.
5. **(Q4)** With `reduce`, compute the **total price of the in-stock products only** (combine a filter idea with the fold — you can `filter` first then `reduce`, or do it in one `reduce`). Then use `reduce` to build an object counting how many products carry each tag. Show me your trace table for the total, step by step.
6. **(Q6)** Sort the products by price, ascending, **without mutating** `products` — prove the original order is intact afterwards. Then sort a copy by name with `localeCompare`. Finally, show me what `[...products.map(p => p.price)].sort()` gives *without* a comparator, and explain the result.
7. **(Q7)** Use `flatMap` to produce a single flat array of *every* tag across all products (duplicates allowed). Then chain a thought: what would you add to get each tag only *once*? (You'll build that exact move two sections from now.)
