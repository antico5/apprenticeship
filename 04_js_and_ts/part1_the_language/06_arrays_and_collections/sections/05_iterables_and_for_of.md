# Iterables and `for...of` — the one contract behind every collection

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 6: Arrays & collections · reading time ~20–30 min · run every example, including the tiny custom iterable.*

You've now met four things you can walk through: arrays, strings, `Map`, and `Set`. And you've looped over several of them with `for...of` without ever asking the obvious question — *why does the very same loop work on all four?* An array is numbered slots, a string is text, a `Map` is key-value pairs, a `Set` is a uniqueness guarantee. They have nothing in common structurally. Yet one loop, `for (const x of thing)`, walks every one of them, and so does spread `[...thing]`, and so does destructuring `const [a] = thing`.

That's not luck. It's a **contract** — a single agreement these types all sign — and this last section names it. Naming it does two things: it turns `for...of` from a memorised incantation into something you understand, and it reveals that every collection in this chapter (plus a few you'll meet in Part 2 and beyond) is, underneath one lens, *the same kind of thing*. This is the section that ties the chapter into a single idea.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does `for...of` actually loop over, and how is it different from `for...in` and the old index-`for`?
2. What does it mean for something to be **iterable** — the contract arrays, strings, `Map`, and `Set` all satisfy?
3. What is `Symbol.iterator`, roughly, and why does the *same* `for...of` (and spread, and destructuring) work across all of them?
4. What's a generator, in one breath of awareness?
5. How do all the collection types in this chapter relate to each other?

---

## `for...of` versus its two lookalikes

> **Three loops in JavaScript read almost the same and do genuinely different things. Pick the wrong one and you loop over the wrong stuff. Which walks the *values* of a collection?**

`for...of` walks the **values** of an iterable, in order:

```js
for (const n of [10, 20, 30]) console.log(n);   // → 10, 20, 30   (the values)
for (const ch of "hi") console.log(ch);          // → 'h', 'i'    (each character)
for (const [k, v] of new Map([["a", 1]])) console.log(k, v);   // → a 1
```

Its dangerous lookalike is **`for...in`**, which loops over an object's **keys** (property *names*, always strings) — a different job entirely, and a classic trap when accidentally aimed at an array:

```js
for (const i in [10, 20, 30]) console.log(i);   // → '0', '1', '2'   — the INDEXES, as strings!
```

That's almost never what you want on an array, and it comes with extra hazards (it also visits inherited enumerable properties, and its order isn't guaranteed for integer-ish keys). The rule is clean: **`for...in` for the keys of a plain object** (and even there, `Object.keys(obj)` is usually clearer — objects-chapter callback), **`for...of` for the values of anything iterable**. One letter, opposite jobs; keep them straight.

The third loop is the veteran **index `for`** — `for (let i = 0; i < arr.length; i++)`. It's not obsolete: reach for it when you genuinely need the numeric index, or you're stepping non-linearly (every second element, or backward). But when you just want each value, `for...of` says so with less ceremony — and if you want *both* the value and its index, `for (const [i, value] of arr.entries())` gives you both cleanly, no manual counter.

### Why `for...of` earns its place next to the toolkit

You spent all of section 2 learning `map`/`filter`/`reduce`, and the honest guidance is to prefer those when you're **building a result**. So when *is* `for...of` the right call over both a manual `for` and a `forEach`? Two situations the array methods can't handle:

- **Early exit.** `for...of` supports `break` and `continue` (and `return` from the enclosing function). `forEach` can't stop midway — once it starts, it visits every element. When you want "scan until you find the thing, then stop," `for...of` (or `find`/`some` if a result or boolean is all you need) is the tool.
- **`await` inside the loop.** In the async chapter you'll want to loop and `await` each step in sequence; `for...of` cooperates with `await` naturally, while `forEach` does not. File that away — it's a real, common gotcha you're now inoculated against.

So the honest split, now complete: `map`/`filter`/`reduce` when you're transforming into a new value; **`for...of` when you need to *do* something per item with `break`, `continue`, or `await`**; and `forEach` almost never once you have those two.

---

## What makes something "iterable"

> **Arrays, strings, Map, Set — structurally unrelated, yet the one `for...of` walks them all. What exactly do they share that a plain object lacks?**

They share a **method** — one specific method, under a special key called `Symbol.iterator`. An object is **iterable** if it has that method, and that method, when called, returns an **iterator**: a little object with a single `.next()` that hands back the next value each time you call it, packaged as `{ value, done }` — `done: false` while items remain, `done: true` when they're exhausted.

You almost never call any of this by hand — `for...of`, spread, and destructuring call it *for* you, under the hood. But seeing it once, manually, makes the contract concrete instead of magical:

```js
const arr = ["a", "b"];
const iterator = arr[Symbol.iterator]();   // ask the array for its iterator

console.log(iterator.next());   // → { value: 'a', done: false }
console.log(iterator.next());   // → { value: 'b', done: false }
console.log(iterator.next());   // → { value: undefined, done: true }
```

That's the entire machinery `for...of` runs in a loop: call `.next()`, take the `value`, stop when `done` is `true`. Arrays, strings, `Map`, `Set`, the `arguments` object, and — looking ahead to Part 2 — the DOM `NodeList` you get back from `document.querySelectorAll` all ship with a `Symbol.iterator` method. That single shared method is *why* one `for...of`, one spread `[...x]`, one destructuring `const [first] = x`, and one `Array.from(x)` work uniformly across every one of them. It's the same polymorphism idea you'll meet everywhere in good design: agree on **one method name**, and all the machinery that speaks that name works on your thing for free. (A plain object has *no* `Symbol.iterator`, which is exactly why `for...of` refuses to loop it and you use `Object.keys`/`Object.entries` — which hand you an *array*, which of course is iterable.)

### A tiny custom iterable (so the contract is real)

You'll rarely hand-write `Symbol.iterator`, but writing it once dissolves the mystery. Here's a `range` object that, by implementing the one method, becomes something `for...of` and spread accept as a first-class citizen:

```js
const range = {
  from: 1,
  to: 4,
  [Symbol.iterator]() {          // the one method that makes it iterable
    let current = this.from;
    const last = this.to;
    return {
      next() {                   // the iterator: return { value, done } each call
        return current <= last
          ? { value: current++, done: false }
          : { value: undefined, done: true };
      },
    };
  },
};

for (const n of range) console.log(n);   // → 1, 2, 3, 4
console.log([...range]);                  // → [ 1, 2, 3, 4 ]   spread works too, for free
```

Notice the payoff: you wrote *one* method, and in return the whole language — `for...of`, spread, destructuring, `Array.from` — now speaks to your object. That's the contract paying out. Read this, understand it, and move on; authoring iterators from scratch is a rare need, and there's an easier way to make one when you do need it.

---

## Generators, in one breath

That easier way is a **generator** — and this is your one paragraph of awareness, not a lesson. A generator is a function written `function*` (note the asterisk) that uses `yield` to hand out values one at a time; calling it doesn't run the body, it returns an iterable you can `for...of` over, and each `yield` produces the next value on demand — which means a generator can be lazy, or even infinite. The `range` above collapses to a few lines as a generator, with all the `next()`/`done` bookkeeping handled for you:

```js
function* range(from, to) {
  for (let n = from; n <= to; n++) yield n;
}
console.log([...range(1, 4)]);   // → [ 1, 2, 3, 4 ]
```

That's all you need for now: **recognise `function*` and `yield` as "a convenient way to produce an iterator"** when you read them in someone else's code. Authoring your own is a specialist tool you'll pick up if and when a real task calls for it — we're not teaching it here, just making sure it's never a mystery when it appears.

---

## The idea that ties the chapter together

Step back, because this is the whole point of the chapter arriving at once. Everything you've learned about collections snaps into a single frame:

- The **array** is the rich one — ordered, indexed, and carrying the entire section-2 toolkit (`map`, `filter`, `reduce`, and friends). It's your default working surface.
- **`Map`** and **`Set`** are arrays' specialist cousins: you reach for them to get a *guarantee* the array doesn't offer cheaply — key-value lookup with any-type keys and order (`Map`), or uniqueness with instant membership (`Set`).
- The **string** is a read-only sequence of characters — iterable, but you don't `push` to it.
- And every single one of them is, through one lens, **the same kind of thing: an iterable** — each keeps the `Symbol.iterator` promise, which is why `for...of`, spread, and destructuring serve them all identically.

So the collections aren't four disconnected topics; they're one family with a shared doorway. The practical consequence you'll use constantly: **`[...anyIterable]` converts any of them into an array**, at which point the whole rich toolkit applies — and `new Set(array)`, `new Map(pairs)`, `Object.fromEntries(pairs)` convert back out when you want a different guarantee. You move fluidly between the four containers, picking whichever one's guarantee fits the moment and spreading between them at will. That fluency — *reach for the guarantee you need, convert to the array when you want the tools* — is what the whole chapter was building toward.

Every collection you meet for the rest of this course — Part 2's DOM node lists, the query results in Layer 5, the typed collections in Part 3 — is, underneath, one of these. Learn the family once and nothing after it is a black box.

---

## The mental model to keep

> **`for...of` walks the *values* of anything *iterable* — and "iterable" is just a promise: "I have a `Symbol.iterator`; ask me and I'll hand you my items one at a time, as `{ value, done }`."** Arrays, strings, `Map`, and `Set` all keep that promise, which is why one loop, one spread `[...x]`, and one destructuring pattern serve them all — while `for...in` (keys, not values) and the index-`for` (when you need the number) are different jobs. Reach for `for...of` when you must *act* with `break`/`continue`/`await`, and for the array toolkit when you're *building* a value; convert between collections with `[...]` whenever you want a different guarantee. Generators (`function*`/`yield`) are just a convenient way to produce an iterable — recognise them, don't sweat them. Every collection in this course is, at bottom, one iterable family.

---

## Exercises — show me

Run each one, and **predict before you run**.

1. **(Q1)** Loop the array `["a", "b", "c"]` two ways: once with `for...of` and once with `for...in`, logging the loop variable each time. Show me the different outputs and explain, in one sentence, what each loop actually gave you and why `for...in` is the wrong choice here.
2. **(Q1)** Take an array and print each element *with its index* using `for...of` and `.entries()` (`for (const [i, value] of arr.entries())`). Then say when you'd still prefer the old `for (let i = ...)` loop instead.
3. **(Q2, Q3)** Manually drive an iterator: call `const it = "hi"[Symbol.iterator]()`, then log `it.next()` three times. Explain what the third call returns and how `for...of` uses that to know when to stop.
4. **(Q3)** Type out the `range` custom-iterable object from this section, confirm both `for...of` and `[...range]` work on it, then change `to` and show the loop follows. One sentence: what single thing did you implement that made all the language machinery accept your object?
5. **(Q5)** Demonstrate the "convert between guarantees" fluency in one snippet: start with an array that has duplicates, dedup it through a `Set` (`[...new Set(arr)]`), then `sort` the result — moving array → Set → array → sorted array. In a comment, name which container gave you which guarantee at each step.
6. **(Q4)** Given `function* countdown(n) { while (n > 0) yield n--; }`, predict what `[...countdown(3)]` produces, then run it. Point to the two tokens that mark this as a generator, and say in one line what job `yield` is doing.
