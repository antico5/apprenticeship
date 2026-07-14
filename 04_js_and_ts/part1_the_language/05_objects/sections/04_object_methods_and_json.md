# Object methods and JSON — looping objects and moving them as text

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 5: Objects · reading time ~20–35 min · run every example.*

Two everyday jobs remain, and both hit a wall the moment you try them naïvely. First: you have an object and you want to *loop over its contents* — but `for...of`, your workhorse loop from [chapter 3](../../03_variables_operators_control_flow/index.md), flatly refuses an object. Second: you want to *send* an object somewhere — save it, log it to a file, ship it to an API — but the wire between two machines carries text, not live JavaScript objects, and a click handler across the network can't hand over a reference into your program's memory.

This section is the two tools that solve those, plus a recap of optional chaining now that you have deep objects worth protecting. The `Object.*` helpers turn an object into something you *can* loop. `JSON` turns an object into text and back. And the JSON half comes with a warning you must internalize: JSON is a *text format*, not your object — and the round trip quietly throws some of your data away.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. Why can't you loop an object with `for...of` directly — and what turns it into something you can loop?
2. What do `Object.keys`, `Object.values`, and `Object.entries` each hand you, and when do you reach for which?
3. How do you read `myUser.address.city` when `address` might not exist — without crashing?
4. What *is* JSON, really — and how is a JSON string different from a JavaScript object?
5. What does `JSON.stringify` turn an object into, and what silently vanishes when you do it?
6. What does `JSON.parse` do, and where will you use this pair constantly?

---

## Looping an object — first, why the obvious way fails

> **You have `const scores = { math: 90, cs: 95 }` and you want to loop over it. `for...of` loops arrays and strings beautifully. Point it at an object — what happens?**

```js
const scores = { math: 90, cs: 95 };

for (const s of scores) {          // TypeError: scores is not iterable
  console.log(s);
}
```

It throws. `for...of` works on **iterables** — arrays, strings, `Map`, `Set` — and a plain object is deliberately *not* one. (Why not? Because an object's job is named lookup, not ordered iteration; the language keeps those roles separate.) So you can't loop an object directly. You loop a *list derived from* it — and three built-in functions hand you exactly those lists.

---

## `Object.keys`, `Object.values`, `Object.entries`

> **You need to walk an object's contents. Sometimes you want the names, sometimes the values, sometimes both together. What gives you each?**

Three sibling functions, each returning an **array** you can then loop or map:

```js
const scores = { math: 90, cs: 95, art: 88 };

Object.keys(scores);      // ["math", "cs", "art"]        — the property names
Object.values(scores);    // [90, 95, 88]                 — the values
Object.entries(scores);   // [["math",90], ["cs",95], ["art",88]]  — [key, value] pairs
```

- **`Object.keys(obj)`** → an array of the keys. Reach for it when you care about the names, or just want a count (`Object.keys(obj).length` is how you ask "how many properties?").
- **`Object.values(obj)`** → an array of the values. Reach for it when the keys don't matter — "sum every score," "is any value empty?"
- **`Object.entries(obj)`** → an array of `[key, value]` pairs. Reach for it when you need *both* at once — which is most of the time you're looping.

Now you can loop — and `Object.entries` pairs beautifully with the array destructuring from the last section:

```js
for (const [subject, score] of Object.entries(scores)) {
  console.log(`${subject}: ${score}`);
}
// math: 90
// cs: 95
// art: 88
```

`Object.entries(scores)` gives an iterable array; `for...of` walks it; `const [subject, score]` destructures each `[key, value]` pair into two named variables in the loop head. This one line — `for (const [k, v] of Object.entries(obj))` — is *the* idiom for "do something with every property of an object," and you'll write it constantly. Commit it to muscle memory.

> **There's also a `for...in` loop that iterates keys directly — `for (const key in scores)`. Why isn't that the default?**

You'll see `for...in` in older code, and it *does* loop an object's keys without a helper. Two reasons the studio defaults to `Object.keys`/`entries` instead: `for...in` also walks *inherited* keys up the prototype chain (a concept from chapter 7 you haven't met yet — it can surface properties you never put on the object), and the `Object.*` methods return real arrays, so they chain straight into `.map`/`.filter` and the rest of next chapter's toolkit. **Default to `Object.entries` + `for...of`; recognize `for...in` when you read it.**

---

## Optional chaining, applied — reading deep objects safely

> **From chapter 1 of this chapter: `myUser.address.city` *throws* if `address` is missing, because you tried to read `.city` of `undefined`. You met `?.` back in chapter 3 as syntax. Now you have real nested objects — how does it save you here?**

Optional chaining `?.` reads a property but **short-circuits to `undefined`** the moment the thing on its left is `null` or `undefined`, instead of throwing:

```js
const myUser = { name: "Ada" };   // no address at all

console.log(myUser.address.city);    // ✗ TypeError: Cannot read properties of undefined
console.log(myUser.address?.city);   // ✓ undefined — no crash
```

`myUser.address?.city` reads as "get `address`; if it's `null`/`undefined`, stop the whole chain and yield `undefined`; otherwise carry on to `.city`." One missing link doesn't blow up the whole read. Chain as many as you have doubt about:

```js
console.log(myUser.address?.geo?.lat);   // undefined — safe through two maybe-missing levels
```

Pair it with `??` (the nullish-default from chapter 3) to turn "missing" into a real fallback — a combination you'll write daily:

```js
const city = myUser.address?.city ?? "unknown";
console.log(city);   // "unknown"
```

Two more forms round it out, for when the *thing* that might be missing is a function or a dynamic key:

```js
myUser.save?.();          // call save() only if it exists (otherwise undefined, no crash)
myUser.address?.[field];  // bracket access, guarded the same way
```

One discipline note so you don't over-sprinkle it: use `?.` only where a value *legitimately* might be absent. If `address` is *supposed* to always be there, and it's missing, you want the loud crash — it's a real bug, and silencing it with `?.` just hides the problem one step further down. Guard the genuinely-optional; let the genuinely-required fail loudly.

---

## JSON — your object, flattened into text

> **You want to save `myUser` to a file, drop it in the browser's `localStorage`, or send it to an API. All three carry *text*. An object is a live thing in your program's memory, full of references. How do you turn it into a string you can store or send — and rebuild it on the other side?**

You use **JSON** — *JavaScript Object Notation*. And the first thing to get straight, because it dissolves most JSON confusion, is what it *is*:

> **JSON is a text format. A JSON "object" is a string that happens to look like a JavaScript object literal. It is not an object — it's a photograph of one.**

The notation looks familiar on purpose — it was modeled on JavaScript's object and array literals — but it's a language-neutral text format that Python, Go, Java, and every other language reads too. That's the whole point: it's the lingua franca for moving structured data between programs that share no memory. JSON's rules are stricter than JavaScript's, though:

- Keys **must** be double-quoted strings: `{"name": "Ada"}`, never `{name: "Ada"}` and never single quotes.
- Strings use double quotes only.
- Allowed values are just: objects, arrays, strings, numbers, `true`, `false`, `null`. That's the entire vocabulary.
- No functions, no comments, no trailing commas, no `undefined`.

Two functions move you between live objects and this text:

**`JSON.stringify(value)`** — object → JSON string:

```js
const myUser = { name: "Ada", age: 36, active: true };

const text = JSON.stringify(myUser);
console.log(text);          // '{"name":"Ada","age":36,"active":true}'
console.log(typeof text);   // "string" — it's just text now
```

**`JSON.parse(text)`** — JSON string → a brand-new object:

```js
const back = JSON.parse(text);
console.log(back.name);          // "Ada" — a real object again
console.log(back === myUser);    // false — a NEW object, not the original
```

Note that last line: `JSON.parse` builds a *fresh* object, unrelated to the one you stringified (the identity rule from section 2 — different object, so `!==`). That's expected: the text lost all connection to the original the moment it became a string.

You'll use this pair constantly, often without calling it yourself:

- **`localStorage`** stores strings only, so you `JSON.stringify` on the way in and `JSON.parse` on the way out.
- **`fetch`** — every API response body is a JSON string; `await response.json()` is `JSON.parse` under the hood (Part 2).
- **Config files** (`package.json`, and most others you'll meet) are JSON on disk.
- **Debugging** — `JSON.stringify(obj, null, 2)` pretty-prints an object with 2-space indentation, far more readable than a wall of one-line output.

```js
console.log(JSON.stringify(myUser, null, 2));
// {
//   "name": "Ada",
//   "age": 36,
//   "active": true
// }
```

---

## What survives the round trip — and what doesn't

> **You `JSON.stringify` an object and `JSON.parse` it back. Do you get the same object? Sometimes — and the times you *don't* are a genuine footgun.**

Because JSON's vocabulary is smaller than JavaScript's, `stringify` has to do *something* with values JSON can't express — and mostly it **silently drops or mangles them**. No error; the data just quietly isn't there on the other side. Run this and watch the losses:

```js
const doc = {
  keep: "text and numbers survive",
  n: 42,
  flag: true,
  nothing: null,           // survives — null is valid JSON
  gone: undefined,         // DROPPED — key vanishes entirely
  fn: () => "hi",          // DROPPED — functions aren't JSON
  when: new Date("2026-01-01"),  // MANGLED — becomes a string, not a Date
  bad: NaN,                // becomes null
};

console.log(JSON.stringify(doc));
// {"keep":"text and numbers survive","n":42,"flag":true,"nothing":null,
//  "when":"2026-01-01T00:00:00.000Z","bad":null}
```

Line up the object you put in against the string that came out:

| Value type | What `JSON.stringify` does |
|---|---|
| string, number, boolean, `null` | kept faithfully |
| nested objects & arrays | kept (recursively) |
| `undefined` | **key dropped** from an object; becomes `null` inside an array |
| function, Symbol | **key dropped** (same as `undefined`) |
| `Date` | turned into an ISO **string** — and `parse` gives you a string back, *not* a `Date` |
| `NaN`, `Infinity` | turned into `null` |
| `BigInt` | **throws** — JSON refuses to guess |

The three that bite in practice: `undefined` and functions *disappear* without a peep, and `Date`s come back as strings you must re-parse into `Date`s yourself. So `JSON.parse(JSON.stringify(obj))` — the ancient "deep copy" trick from section 2 — works *only* for plain data, and lies about anything richer. That's precisely why `structuredClone` is the better deep-copy tool: it preserves `Date`s as `Date`s and keeps `Map`/`Set` intact, where the JSON round trip flattens them. **The rule to carry: JSON is a lossy text snapshot of the plain-data parts of your object — never assume the thing that comes back is identical to what you sent.**

One last honest edge: `JSON.parse` on text that isn't valid JSON **throws** a `SyntaxError`. Since most JSON you parse comes from outside your program — a network response, a file, a `localStorage` entry a user could have corrupted — real code wraps `JSON.parse` in the `try`/`catch` you'll meet in [chapter 8](../../08_async_and_errors/index.md). A stray non-JSON string shouldn't crash your whole program.

---

## The mental model to keep

> **A plain object isn't iterable, so to loop it you first turn it into an array of its parts: `Object.keys` (names), `Object.values` (values), or `Object.entries` (`[key, value]` pairs) — and `for (const [k, v] of Object.entries(obj))` is the everyday loop. Read deep, maybe-missing structures with `?.`, which yields `undefined` instead of throwing when a link is absent (pair with `??` for a real default) — but guard only the genuinely-optional. And JSON is a *text format*, not your object: `JSON.stringify` photographs the plain-data parts of an object into a string (silently dropping `undefined`/functions and turning `Date`s into strings), `JSON.parse` rebuilds a fresh object from such a string (and throws on bad input) — the pair you'll lean on for storage, `fetch`, and config, always remembering the photograph is lossy.**

---

## Exercises — show me

Run these in the Node REPL (`node`) or a browser console. Tags point back to the questions above.

1. **(Q1, Q2)** Make `const scores = { math: 90, cs: 95, art: 88 }`. First show me `for (const s of scores)` throwing. Then log `Object.keys`, `Object.values`, and `Object.entries` of it. Say in one line which of the three you'd pick to answer "how many subjects?" and which to answer "what's the highest score?".
2. **(Q2)** Loop `scores` with `for (const [subject, score] of Object.entries(scores))` and print `"subject: score"` for each. Then compute the average score using `Object.values(scores)` (a plain loop is fine — you'll do this with `reduce` next chapter). Tell me what the destructuring in the loop head is doing.
3. **(Q3)** Build `const myUser = { name: "Ada" }` (no `address`). Show me `myUser.address.city` throwing, then `myUser.address?.city` returning `undefined` safely. Then produce a `city` variable that's `"unknown"` when the address is missing, using `?.` and `??` together.
4. **(Q3)** Add `myUser.greet = () => "hi"` but leave `save` off. Show that `myUser.greet?.()` calls it and returns `"hi"`, while `myUser.save?.()` returns `undefined` without crashing. One sentence: when should you *not* reach for `?.`?
5. **(Q4, Q6)** Take a small object, `JSON.stringify` it, and `console.log` both the string and its `typeof`. Then `JSON.parse` it back and confirm with `===` that the parsed object is *not* the same object you started with. Explain why they're not equal (callback to section 2).
6. **(Q5)** Build the lossy demo: an object with a `string`, a `number`, an `undefined`, a `function`, and a `new Date(...)`. Stringify it and show me the output. Point at exactly what happened to the `undefined`, the function, and the Date. Then say why `structuredClone` is a safer deep-copy than `JSON.parse(JSON.stringify(...))`.
7. **(Q6)** Show `JSON.parse("{ not valid json }")` throwing a `SyntaxError`, then wrap it so a bad string yields a fallback like `null` instead of crashing (a `try`/`catch`, even though you meet it properly in chapter 8). Say in one line why parsing outside data unguarded is risky.
