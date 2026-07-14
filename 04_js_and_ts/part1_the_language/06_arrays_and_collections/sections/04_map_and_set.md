# Map and Set — the right container for keys and for uniqueness

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 6: Arrays & collections · reading time ~20–30 min · run every example — and try the object version too, to feel what strains.*

Two chapters of data structures in, you have two containers: the **array** (ordered, numbered, many-of-a-kind) and the plain **object** (named fields, `myUser.age`). Between them they cover most of what you'll ever store — but not *quite* everything, and this section is about the two gaps.

You've already used a plain object as a *lookup table* — `const priceOf = { apple: 30, pear: 45 }` — and it works beautifully, right up until it doesn't. What if your keys are numbers, or whole objects, instead of strings? What if a key happens to be called `"constructor"` or `"toString"`? What if you need to know *how many* entries there are, cheaply, or need them to stay in the exact order you inserted them, guaranteed? Plain objects strain at all four. And separately: how do you hold a collection where every value is *unique* — no duplicates, ever — and check membership instantly? An array can't promise that. `Map` and `Set` are the purpose-built collections for exactly these jobs, and knowing when to reach for them (versus the object and array you already have) is a mark of someone who knows the language, not just survives it.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What can a `Map` do that a plain object can't — and when should you actually reach for one instead of `{}`?
2. What's the `Map` API — `set`/`get`/`has`/`delete`/`size` — and why is `map.size` nicer than counting an object's keys?
3. What is a `Set`, and what's the one-line job it makes trivial?
4. How do you iterate a `Map` or `Set`, and how do you convert between them and arrays?

---

## `Map` — a dictionary whose keys can be anything

> **You're counting how many times each user id appears. The ids are numbers. You reach for a plain object as your tally... and something feels off. What?**

A `Map` is an ordered collection of **key → value** pairs — like a plain object used as a dictionary, but without the object's four limitations. You create one and use a small, clean method API:

```js
const ages = new Map();

ages.set("Ana", 25);       // .set(key, value) — add or overwrite
ages.set("Beto", 30);

console.log(ages.get("Ana"));    // → 25            .get(key)
console.log(ages.has("Beto"));   // → true          .has(key)
console.log(ages.size);          // → 2             .size (a property!)

ages.delete("Beto");             // .delete(key)
console.log(ages.size);          // → 1
```

`set` returns the map itself, so calls chain: `new Map().set("a", 1).set("b", 2)`. And you can build one directly from an array of `[key, value]` pairs — remember that shape, it's the bridge to and from arrays:

```js
const prices = new Map([
  ["apple", 30],
  ["pear", 45],
]);
console.log(prices.get("pear"));   // → 45
```

Now the four things a `Map` gives you that a plain object can't:

**1. Keys of any type.** An object's keys are always strings (or symbols) — set `obj[1]` and the `1` is silently coerced to `"1"`. A `Map`'s keys can be *anything*: numbers stay numbers, and you can even key by an **object** or a function:

```js
const seen = new Map();
const userA = { id: 1 };
seen.set(userA, "logged in");
console.log(seen.get(userA));   // → 'logged in'   — keyed by the actual object
console.log(seen.get({ id: 1 })); // → undefined   — a DIFFERENT object (reference identity!)
```

That last line is the reference-vs-value idea from the objects chapter, showing up again: a `Map` keyed by objects matches on *identity*, not contents.

**2. A real `.size`.** A `Map` knows its own count as a property. With a plain object you have to compute it: `Object.keys(obj).length` — a whole array built just to count. `map.size` is instant and honest.

**3. Guaranteed insertion order.** A `Map` iterates its entries in exactly the order you inserted them, promised by the spec. Plain objects *mostly* preserve insertion order too these days, but with a weird exception (integer-like string keys get reordered numerically) — so if order is load-bearing, a `Map` is the one that guarantees it.

**4. No prototype landmines.** A plain object is never truly empty — it inherits keys like `constructor`, `toString`, `hasOwnProperty` from its prototype. So `"toString" in {}` is `true`, and using an object as a dictionary of *user-supplied* keys risks a collision with those inherited names. A `Map` has no such baggage: it only contains what you put in it. (`Object.create(null)` makes a prototype-less object if you must use one as a map, but at that point, just use a `Map`.)

### So when do I use which?

This is the real question, and the answer is a clean rule of thumb:

> **A plain object is a *record*; a `Map` is a *dictionary*.**

- Reach for a **plain object `{}`** when the keys are a **known, fixed set of string-ish field names** — it's a *thing with named parts*: a `myUser` with `name`/`age`/`email`, a config, an API response you'll `JSON.stringify`. This is the common case, and it stays your default. Objects are also what JSON speaks, so anything crossing the wire is an object.
- Reach for a **`Map`** when the collection is a **dictionary you build and query at runtime** — keys unknown when you write the code, or non-string keys, or you're frequently adding/removing entries, or you need `.size` or guaranteed order, or the keys come from *user data* (dodging the prototype hazard). Counting occurrences, indexing records by id, caching results by key, associating metadata with objects — all `Map` jobs.

Said shortest: if you'd write the keys as literal identifiers in your source (`obj.name`), it's a record — use `{}`. If the keys are *data* that flows in at runtime, it's a dictionary — use `Map`.

---

## `Set` — a collection with no duplicates

> **You've gathered every tag across all your products and the list is full of repeats — `["office", "tech", "kitchen", "tech", "office", ...]`. You want each tag exactly once. An array won't stop the duplicates going in. What will?**

A `Set` is a collection of **unique values** — add the same value twice and the second add is simply ignored. Its API mirrors `Map`, minus the key/value split (a Set is just values):

```js
const tags = new Set();

tags.add("office");
tags.add("tech");
tags.add("office");     // ignored — already present

console.log(tags.size);       // → 2
console.log(tags.has("tech")); // → true
tags.delete("tech");
console.log(tags.size);       // → 1
```

Two things make `Set` worth reaching for. **First, uniqueness is enforced for free** — you never write "is it already in here?" guards. **Second, membership is fast**: `set.has(x)` is roughly instant (constant time) regardless of size, where `array.includes(x)` scans from the front and slows down as the array grows. If you're going to ask "is this in the collection?" many times, build a `Set` once and query *that*.

Uniqueness uses the same identity rule as `Map` keys: primitives dedup by value (`1` equals `1`, `"a"` equals `"a"`), but two *different* objects with identical contents are still two distinct members — reference identity, one more time.

### The one-liner everyone reaches for: dedup

The most common reason a `Set` ever appears in real code is to **remove duplicates from an array**, and it's a single, beautiful expression — array into a `Set` (drops the repeats), `Set` back into an array with spread:

```js
const withDupes = ["office", "tech", "kitchen", "tech", "office"];
const unique = [...new Set(withDupes)];
console.log(unique);   // → [ 'office', 'tech', 'kitchen' ]
```

That's the answer to the cliffhanger from section 2's last exercise: `flatMap` gathered every tag *with* repeats; wrapping it in `[...new Set(...)]` gives each tag once. Read the expression right to left: `new Set(withDupes)` builds a set (uniqueness applied), `[...` `]` spreads it back into a fresh array. Insertion order is preserved, so the first occurrence of each value wins its place.

---

## Iterating, and converting to/from arrays

Both `Map` and `Set` are **iterable** (the exact idea the next section makes explicit), so `for...of` walks them directly. A `Set` yields its values; a `Map` yields `[key, value]` pairs you can destructure right in the loop header:

```js
const ages = new Map([["Ana", 25], ["Beto", 30]]);

for (const [name, age] of ages) {
  console.log(`${name} is ${age}`);
}
// → Ana is 25
// → Beto is 30

const tags = new Set(["office", "tech"]);
for (const tag of tags) {
  console.log(tag);      // → office, then tech
}
```

Both also offer `.keys()`, `.values()`, `.entries()`, and a `.forEach()` — but the everyday move is not to iterate them method-by-method; it's to **spread back to an array** and use the whole section-2 toolkit you already know. This is the important mental link: you often reach for a `Map`/`Set` *only* to get its guarantee (order, uniqueness, any-type keys), then convert back to an array the moment you want to `map`/`filter`/`sort`:

```js
// Map → array of [key, value] pairs, then use the toolkit
const entries = [...ages];               // → [ ['Ana', 25], ['Beto', 30] ]
const names   = [...ages.keys()];        // → [ 'Ana', 'Beto' ]
const values  = [...ages.values()];      // → [ 25, 30 ]
const oldest  = [...ages].sort((a, b) => b[1] - a[1])[0];   // sort pairs by age

// Set → array (the dedup pattern)
const unique = [...new Set([1, 2, 2, 3])];   // → [ 1, 2, 3 ]
```

And the bridge to plain **objects**, for when you need to hand a `Map` to something that speaks object/JSON — the `Object.entries`/`Object.fromEntries` pair from the objects chapter runs both directions:

```js
const obj = Object.fromEntries(ages);         // Map → object: { Ana: 25, Beto: 30 }
const backToMap = new Map(Object.entries(obj)); // object → Map again
```

`Object.fromEntries` also happily consumes any array of `[key, value]` pairs — so `Object.fromEntries(someArray.map(x => [x.id, x]))` is a common one-liner to turn a list into an id-keyed lookup object, the object-flavoured cousin of the `reduce`-into-a-lookup you wrote in section 2.

(One awareness note: real *set algebra* — union, intersection, difference — is arriving as built-in `Set` methods in the newest engines, but for now you compose it from what you have: union is `new Set([...a, ...b])`, intersection is `[...a].filter(x => b.has(x))`. Reach for those two spellings and don't wait for the methods.)

---

## The mental model to keep

> **Four containers, each with a job. A plain object is a *record* — a fixed set of named string fields, what you'd write as literal identifiers, and what JSON speaks. A `Map` is a *dictionary* — dynamic keys of any type (including objects, by identity), a real `.size`, guaranteed insertion order, and no prototype landmines; reach for it when the keys are runtime data, not source-code names. A `Set` is a *guest list* — every value present exactly once, with instant `.has` membership; its signature move is the dedup `[...new Set(arr)]`. Both `Map` and `Set` are iterable, and `[...]` spreads either back into an array the instant you want the section-2 toolkit again — you often use them purely for their guarantee, then convert straight back.**

---

## Exercises — show me

Work in the REPL or a scratch file, and where a plain object *could* do the job, try it too so you feel where it strains.

1. **(Q1, Q2)** Build a `Map` that tallies how many times each value appears in `["a", "b", "a", "c", "a", "b"]` (loop the array, `map.set(v, (map.get(v) ?? 0) + 1)`). Log its `.size` and `.get("a")`. Then attempt the *same* tally with a plain object keyed by the values — it'll work here; now change the values to numbers and to the string `"constructor"`, and tell me what goes wrong with the object that the `Map` shrugs off.
2. **(Q1)** Create a `Map` whose **keys are objects** (`const a = {id:1}, b = {id:2}`), associating a note with each. Show that `map.get(a)` finds it but `map.get({id:1})` returns `undefined`, and explain why in one sentence about reference identity.
3. **(Q3)** Dedup an array of your choosing with `[...new Set(arr)]`. Then answer with a quick timing thought (no benchmark needed): if you had to check membership 10,000 times, why would you build a `Set` once and use `.has` rather than calling `array.includes` each time?
4. **(Q4)** Take the tally `Map` from exercise 1 and, using conversion + the section-2 toolkit, produce the **most common value** — spread it to an array of pairs, `sort` by count descending, take the first. Then convert the whole `Map` to a plain object with `Object.fromEntries` and back to a `Map` with `Object.entries`, proving you can round-trip it.
5. **(Q4)** Iterate a `Map` with `for...of` and destructuring in the loop header (`for (const [k, v] of myMap)`), logging `"k → v"` lines. Then get just an array of its keys two ways — `[...myMap.keys()]` and `[...myMap].map(pair => pair[0])` — and confirm they match.
