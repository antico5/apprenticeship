# Array basics — the ordered list, and the one distinction that prevents half your bugs

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 6: Arrays & collections · reading time ~20–35 min · run every example — predict each output before you hit enter.*

An object groups values by *name*: `myUser.age`, `myUser.name`. That's the right tool when a thing has a fixed set of labelled parts. But most data doesn't arrive as one labelled thing — it arrives as *many of the same kind*, in an order that matters: the three items in a cart, the ten rows the database returned, the words in a sentence. You need a container that says "a sequence, first to last, reachable by position." That container is the **array**, and it's the workhorse data structure of every program you'll write.

You've seen arrays in passing already. This section makes them solid — and spends most of its time on the single idea that trips up every developer at first and quietly causes a shocking fraction of real bugs: some array methods **change the array you already have**, and others **leave it alone and hand you a new one**. Get that split into your bones now and a whole category of "why did that value change, I never touched it" mysteries never happens to you.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you create an array, read and change an item by position, and what *is* `length`, really?
2. How do you add and remove items at the **end** (`push`/`pop`) versus the **front** (`shift`/`unshift`), and what does each hand back?
3. What does `splice` do, and how is it the opposite personality of `slice` — one letter apart?
4. Which array methods **mutate** the original and which **return a new array** — and why is this the single most important thing to know about arrays?
5. Why does `const copy = myArray` *not* copy the array, and how do you actually make a copy?
6. How do you ask "is this value in the array?" and "where is it?", and how do you turn an array into a string?

---

## Making one, and reaching in

> **You have three prices to keep together in order. How do you hold them in one variable, and get at the second one?**

An array literal is square brackets with comma-separated values:

```js
const prices = [30, 45, 12];
const empty = [];
const mixed = ["ready", 3, true, null];   // legal, but a red flag — see below
```

You can hold anything in an array, including other arrays and objects. But an array whose elements have *different shapes* (`mixed`) is almost always a mistake: the whole point of an array is "many of the **same** kind of thing," and every tool in the next section assumes that. Keep them homogeneous.

Reach in by **index**, counting from **zero** — the first element is `[0]`, not `[1]`:

```js
console.log(prices[0]);   // → 30
console.log(prices[1]);   // → 45
```

Assign through the same bracket to change an element in place:

```js
prices[1] = 50;
console.log(prices);      // → [ 30, 50, 12 ]
```

Ask past the end and you get `undefined` — **not** an error:

```js
console.log(prices[99]);  // → undefined
```

Note that, if you're coming from Java. There's no `ArrayIndexOutOfBoundsException` here; an out-of-range read is simply `undefined`, silently. That's convenient and dangerous in equal measure — a typo'd index doesn't crash, it just feeds `undefined` downstream to surface as a weirder bug three functions later. Reach for the *last* element not with a guessed number but with the length:

```js
console.log(prices[prices.length - 1]);   // → 12, the last one
```

### `length` is not what you think

`length` looks like a read-only fact about the array. It's actually a live, **writable** property — the array's "how many slots" counter, and you can assign to it:

```js
const letters = ["a", "b", "c", "d"];
console.log(letters.length);   // → 4

letters.length = 2;
console.log(letters);          // → [ 'a', 'b' ]   — truncated!

letters.length = 0;
console.log(letters);          // → []             — a one-line way to empty an array
```

Under the hood an array is a specialised object whose keys are the numeric indices — `prices` is roughly `{ 0: 30, 1: 50, 2: 12, length: 3 }` with array superpowers bolted on. You'll almost never *use* that fact, but it explains a few oddities (like why `typeof prices` is `"object"`, and why you use `Array.isArray(prices)` — not `typeof` — to check for an array).

You'll also occasionally build arrays without a literal:

```js
const fives = new Array(3).fill(5);       // → [ 5, 5, 5 ]
const zeroToFour = Array.from({ length: 5 }, (_, i) => i);  // → [ 0, 1, 2, 3, 4 ]
```

`new Array(3)` alone makes a spooky array of three *empty holes* — avoid it; reach for `.fill()` or `Array.from` when you need a sized array. Literals cover the other 95% of your days.

---

## Adding and removing: the four ends-methods

> **A cart gains an item, then the user removes the last one. You need to grow and shrink the array. Where — the front or the back — and what do those operations give you back?**

Four methods add and remove at the two ends. The names are worth memorising because you'll type them constantly:

```js
const stack = [1, 2, 3];

stack.push(4);       // add to the END        → stack is [1, 2, 3, 4]; returns 4 (the new length)
stack.pop();         // remove from the END    → stack is [1, 2, 3]; returns 4 (the removed item)

stack.unshift(0);    // add to the FRONT       → stack is [0, 1, 2, 3]; returns 4 (the new length)
stack.shift();       // remove from the FRONT  → stack is [1, 2, 3]; returns 0 (the removed item)
```

Two things to lock in. First, the **return values differ by intent**: the *add* methods (`push`, `unshift`) hand back the new **length**; the *remove* methods (`pop`, `shift`) hand back the **item they removed**. That asymmetry is deliberate — when you remove, what you almost always want next is the thing you removed:

```js
const queue = ["ana", "beto", "carla"];
const next = queue.shift();       // serve the front of the line
console.log(next);                // → 'ana'
console.log(queue);               // → [ 'beto', 'carla' ]
```

Second — and this is the important one — **all four change the array in place.** They don't give you a new array; they edit the one you handed them. `stack` above really was four different arrays over those four lines, same variable, mutated each time. Hold that thought; it's the theme of this section.

(Performance footnote you can mostly ignore: `push`/`pop` at the back are cheap, while `shift`/`unshift` at the front technically have to renumber every remaining element. It never matters at the sizes a web app deals with — reach for whichever end your logic wants and don't think about it.)

---

## `splice` and `slice`: one letter, opposite personalities

These two are constantly confused because they look and sound almost identical. They are opposites in the one way that counts.

**`splice` — the in-place surgeon.** `array.splice(start, deleteCount, ...itemsToInsert)` removes `deleteCount` elements starting at `start`, optionally dropping new ones into the gap. It **mutates** the array and **returns the removed elements** as a new array:

```js
const months = ["Jan", "Feb", "Mar", "Apr"];

months.splice(1, 2);                 // from index 1, remove 2
console.log(months);                 // → [ 'Jan', 'Apr' ]        (mutated)

const colors = ["red", "green", "blue"];
colors.splice(1, 0, "orange", "yellow");   // remove 0, INSERT two at index 1
console.log(colors);                 // → [ 'red', 'orange', 'yellow', 'green', 'blue' ]

const removed = colors.splice(0, 1); // remove the first, capture it
console.log(removed);                // → [ 'red' ]   (splice returns what it removed)
```

It's the swiss-army knife for "change the middle of an array": delete a run, insert a run, or replace a run (delete some, insert some) — all at once, all in place.

**`slice` — the gentle photographer.** `array.slice(start, end)` copies out the elements from `start` up to *but not including* `end`, returns them as a **new array**, and **leaves the original completely untouched**:

```js
const nums = [10, 20, 30, 40, 50];

console.log(nums.slice(1, 3));   // → [ 20, 30 ]     (index 1 and 2; end is exclusive)
console.log(nums.slice(2));      // → [ 30, 40, 50 ] (from 2 to the end)
console.log(nums.slice(-2));     // → [ 40, 50 ]     (negatives count from the back)
console.log(nums);               // → [ 10, 20, 30, 40, 50 ]   — original UNCHANGED
```

Same rough shape, opposite souls. **`splice` mutates and returns the cut-out piece; `slice` doesn't mutate and returns a copied window.** A memory hook: `slice` is what a **sl**ide/photocopier does — a **s**afe copy. `splice` **sp**lits and **sp**lices the real thing. And note the special move that closes this section's loop: `nums.slice()` with no arguments copies the *whole* array — which brings us to the point everything so far has been circling.

---

## The distinction that matters most: mutating vs non-mutating

> **You pass your array to a function, or call one method on it, and later some *other* part of your program sees a value it never set. Nothing is broken. An earlier method mutated the array out from under you. How do you know, before you call a method, whether it will do that?**

You memorise the split. Every array method falls into one of two camps, and knowing which is which is the difference between arrays that behave and arrays that haunt you:

| **Mutating** (changes the original, in place) | **Non-mutating** (leaves original alone, returns a new value) |
|---|---|
| `push`, `pop`, `shift`, `unshift` | `slice`, `concat` |
| `splice` | `map`, `filter`, `reduce` *(next section)* |
| `sort`, `reverse` *(watch out — next section)* | `find`, `some`, `every`, `includes`, `indexOf`, `join` |
| `fill` | `flat`, `flatMap` |

You don't have to memorise the whole table by rote — memorise the *shape* of it: **the methods that add, remove, reorder, or overwrite elements mutate; the methods that inspect, search, or transform-into-something-new don't.** When you're unsure, the tell is the return value in the docs: if MDN says a method "returns a new array," it's non-mutating; if it says "returns the removed element(s)" or "the new length," it mutated. Two seconds on MDN beats an hour chasing a phantom.

Why does this rate as *the* thing to know about arrays? Because mutation acts **at a distance**. A variable in JavaScript that holds an array holds a *reference* — a pointer to one array living in memory (exactly the reference-vs-value idea from the objects chapter, now on arrays). If two variables, or a variable and a function's parameter, point at the *same* array, a mutating method through either name is visible through the other. That shared, silent, action-at-a-distance is the root of the bug — and the whole next chapter (immutability) is the discipline that defuses it. For now: **know which camp every method you call is in.**

---

## Copying an array (and why assignment doesn't)

Here's that reference idea biting immediately. Assigning an array to a new variable does **not** copy it:

```js
const original = [1, 2, 3];
const copy = original;     // NOT a copy — both names point at the SAME array

copy.push(4);
console.log(original);     // → [ 1, 2, 3, 4 ]   — you changed `original` too!
```

`const copy = original` copied the *reference*, not the array. There's still exactly one array; you just gave it a second name. To get a genuinely separate array — one you can mutate without touching the source — make an actual copy. Three idiomatic ways, all equivalent for a flat array:

```js
const a = [1, 2, 3];

const b = a.slice();        // slice with no args = copy the whole thing
const c = [...a];           // spread — the modern default (objects-chapter spread, on arrays)
const d = Array.from(a);    // explicit and readable

b.push(99);
console.log(a);             // → [ 1, 2, 3 ]   — untouched. b, c, d are independent.
```

`[...a]` (spread) is what you'll reach for nine times out of ten; the next chapter leans on it hard. One honest caveat you must carry forward: these are **shallow** copies. They copy the top-level array, but if the elements are themselves objects or arrays, the copy holds the *same* references to those inner things. `[...users]` gives you a new outer array whose slots still point at the original user objects — mutate `copy[0].name` and the original's user changes. Flat arrays of primitives copy cleanly; nested data needs more care, which is exactly a topic of the immutability section. File the word **shallow** away.

---

## Searching and stringifying

Three everyday utilities to close out the raw-array basics.

**"Is it in there?" — `includes`:**

```js
const roles = ["admin", "editor", "viewer"];
console.log(roles.includes("editor"));   // → true
console.log(roles.includes("owner"));    // → false
```

Returns a plain boolean — perfect for an `if`.

**"Where is it?" — `indexOf`** (and `lastIndexOf`): returns the index, or **`-1`** if absent. That `-1` sentinel is a classic — test against it explicitly:

```js
const i = roles.indexOf("viewer");
console.log(i);                    // → 2
console.log(roles.indexOf("god")); // → -1   (not found)

if (roles.indexOf("editor") !== -1) { /* present */ }
// though roles.includes("editor") reads better for a pure yes/no
```

Two sharp edges. First, both `includes` and `indexOf` compare with **strict equality (`===`)**, so they find primitives by value but find objects only by *reference* — `[{id: 1}].includes({id: 1})` is `false`, because those are two different objects (reference semantics again). To find an object by its *contents* you'll use `find` from the next section. Second, a tiny but famous quirk: `indexOf` uses `===`, which considers `NaN !== NaN`, so `[NaN].indexOf(NaN)` is `-1` — but `includes` uses a slightly smarter comparison and *does* find it: `[NaN].includes(NaN)` is `true`. Rarely matters; good to have seen once.

**Array to string — `join`:** glue the elements into a string with a separator of your choosing:

```js
const path = ["home", "myUser", "web"];
console.log(path.join("/"));    // → 'home/myUser/web'
console.log(roles.join(", "));  // → 'admin, editor, viewer'
console.log(roles.join(""));    // → 'admineditorviewer'  (empty separator)
```

`join` is non-mutating (it only reads), and it's your go-to for turning a list into human-readable text — a comma-separated tag line, a breadcrumb, a CSV row.

---

## The mental model to keep

> **An array is an ordered, zero-indexed, growable list of same-kind things — really just an object with numeric keys and a live `length`.** You reach in by position; an out-of-range read is a silent `undefined`, not a crash. Add and remove at the ends with `push`/`pop`/`shift`/`unshift`, anywhere with `splice`. And before you call *any* method, know its camp: does it **mutate** the original (`push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`) or **return something new** and leave the original alone (`slice`, `concat`, `includes`, `join`, and the whole toolkit coming next)? Assignment (`b = a`) copies a *reference*, not the array — to truly copy a flat array, `[...a]`. Every "a value changed and I never touched it" bug lives inside the answer to *which camp*.

---

## Exercises — show me

Work in a scratch file (`node play.js`) or the Node REPL. For each, **write your prediction as a comment first**, then run it and check.

1. **(Q1)** Make an array of five of your favourite foods. Log the first, the last (using `length`, not the number `4`), and element `[10]`. In one sentence: what did `[10]` give you, and why isn't that an error like it would be in Java?
2. **(Q1)** Take a four-element array and set its `.length` to `2`, then log it. Then set `.length` back to `4` and log it — what's in the two slots you "restored"? Explain what `length` really is.
3. **(Q2)** Start with `["b", "c", "d"]`. Using the four ends-methods, turn it into `["a", "b", "c"]` — add an `"a"` at the front and drop the `"d"` from the back. Log the *return value* of each call as you go, and tell me why `unshift` gave you a number but the removal gave you a string.
4. **(Q3)** Given `["Jan", "Feb", "Apr", "May"]`, use one `splice` call to insert `"Mar"` into its correct spot. Then use `slice` to copy out just `["Feb", "Mar", "Apr"]` without disturbing the original. Log the original after each step and show me `splice` changed it while `slice` didn't.
5. **(Q4)** Build a small table in a comment: for `push`, `splice`, `slice`, `sort`, `includes`, `map` — mutating or not? Then verify two of your answers by running them and checking whether the original array changed. (You've not met `sort`/`map` yet — guess from the shape rule, then confirm.)
6. **(Q5)** Reproduce the assignment trap: make an array, "copy" it with `=`, `push` to the copy, and show the original changed too. Then do it *right* three ways (`slice()`, `[...a]`, `Array.from`) and show the original stays put. One sentence on what `const copy = original` actually copied.
7. **(Q6)** Given `["admin", "editor", "viewer"]`: log whether it `includes("editor")`, the `indexOf("viewer")`, and the `indexOf("owner")` — then `join` it into the string `"admin > editor > viewer"`. Finally, explain in one line why `[{id: 1}].includes({id: 1})` is `false`.
