# References vs values — the bug that changes "both"

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 5: Objects · reading time ~20–35 min · run every example.*

Here is a bug that every JavaScript developer ships at least once, usually early, and then spends an afternoon disbelieving:

```js
const original = { name: "Ada", role: "user" };
const edited = original;          // "make a copy to edit"
edited.role = "admin";            // change only the copy

console.log(original.role);       // "admin"  ← you changed original too. you didn't touch it.
```

You assigned `original` to `edited`, edited `edited`, and `original` changed. Nothing you can see explains it. You'll re-read those three lines five times. The explanation is the single most important idea in this whole chapter, and once you have it, a large family of "I didn't touch that" bugs simply stops happening to you. This section is that idea, made concrete, plus the tools to copy objects *correctly* so the bug can't form.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. When you assign an object to a variable, what does the variable actually *hold* — the object, or something else?
2. Why does changing `edited` change `original` — and why doesn't the same thing happen with numbers?
3. When you pass an object into a function, can the function change your original from the outside? Why?
4. Does `===` on two objects compare their *contents*? If not, what does it compare?
5. How do you make a *real* copy — and what's the difference between a shallow and a deep one?
6. Why does a shallow copy still let the bug through one level down, and what fixes it?
7. What does `Object.freeze` do — and, just as important, what does it *not* do?

---

## Primitives hold the value; objects hold a reference

> **You already know this works the "obvious" way for numbers. Why?**

```js
let a = 5;
let b = a;      // copy the value 5 into b
b = 6;
console.log(a); // 5 — a is untouched
```

Numbers, strings, booleans, `null`, `undefined` — the **primitives** from Chapter 2 — are copied **by value**. `b = a` puts the actual value `5` into `b`. Two independent boxes, each holding its own `5`. Change one, the other can't possibly notice. This is the behavior your intuition expects, and for primitives it's correct.

Objects are the exact opposite, and this is the whole ballgame:

> **A variable never holds an object. It holds a *reference* — an arrow pointing at an object that lives somewhere else in memory.**

When you write `const original = { name: "Ada" }`, two things exist: the object `{ name: "Ada" }` sitting in memory, and the variable `original` holding an *arrow to it*. The variable is not the object. It's a pointer to the object.

So when you do `const edited = original`, you copy **the arrow**, not the object. Now `original` and `edited` are two arrows aimed at **one single object**:

```
original ──┐
           ├──► { name: "Ada", role: "user" }
edited   ──┘
```

There is only one object. `edited.role = "admin"` follows the arrow to that one object and edits it. `original` follows its arrow to the *same* one object and sees the change. They were never two things. `edited` was a second name for the first object.

```js
const original = { name: "Ada", role: "user" };
const edited = original;          // copies the arrow, not the object
edited.role = "admin";

console.log(original.role);       // "admin"
console.log(edited === original); // true — same object, two names
```

**Assignment copies the reference, not the thing it points to.** Primitives copy the value; objects (and arrays, and functions) copy the arrow. That one sentence is the section.

---

## The same mechanism, now through a function

> **You pass `myUser` into a function that "just formats it." The function tweaks a field. Can it reach back out and change your original?**

Yes — and for the exact same reason. Passing an argument is an assignment: the parameter becomes another arrow to the same object.

```js
function makeAdmin(user) {
  user.role = "admin";     // mutating the object the arrow points to
}

const myUser = { name: "Ada", role: "user" };
makeAdmin(myUser);
console.log(myUser.role);  // "admin" — the function reached your original
```

People say JavaScript is "pass by value," and technically it is — but the *value* passed for an object is the reference. So a function receives its own arrow to your object and can mutate the object through it. This is a superpower and a footgun in one. A function that quietly mutates the object you handed it is a classic source of spooky bugs, which is why a lot of good code treats incoming objects as read-only and *returns a new object* instead of editing the argument. (Reassigning the parameter — `user = { ... }` — does *not* affect your original: that just re-aims the function's local arrow. Only *mutating* the pointed-at object leaks out.)

---

## Equality: identity, not contents

> **Two objects with identical contents — are they equal? Try `{ a: 1 } === { a: 1 }`.**

```js
console.log({ a: 1 } === { a: 1 });   // false
```

`false`, and it surprises everyone the first time. You met `===` in [chapter 2](../../02_values_and_types/index.md) as the strict-equality operator, the one you should always use. Here's the rule it follows for objects: **`===` compares identity, not contents.** It asks "are these two arrows pointing at the *same one object*?" — not "do these two objects look alike?"

```js
const a = { name: "Ada" };
const b = { name: "Ada" };   // a different object that happens to match
const c = a;                 // the same object, second arrow

console.log(a === b);   // false — look identical, but two separate objects
console.log(a === c);   // true  — literally the same object
```

`a` and `b` have the same contents and are *not* equal, because they're two different objects in memory. `a` and `c` *are* equal, because `c` is the same object. Only an object equals itself. (Primitives, by contrast, compare by value: `5 === 5` is `true`, `"Ada" === "Ada"` is `true`. It's objects specifically that compare by identity.)

The practical fallout: you cannot check whether two objects are "the same data" with `===`. Comparing contents means comparing field by field (or, crudely, comparing their JSON strings — section 4). And when you want to know "is this the very same object I had before?" — a question that matters constantly in React — `===` is exactly the right tool.

---

## Copying, part 1: the shallow copy

> **So `const copy = original` doesn't copy — it aliases. How do you get a genuinely separate object you can edit without touching the original?**

You build a *new* object and pour the old one's properties into it. Two idioms, both extremely common:

```js
const myUser = { name: "Ada", role: "user" };

const copy1 = { ...myUser };              // spread — the modern default
const copy2 = Object.assign({}, myUser);  // older, identical effect

copy1.role = "admin";
console.log(myUser.role);   // "user" — untouched. a real copy this time.
console.log(copy1.role);    // "admin"
console.log(copy1 === myUser); // false — genuinely a different object
```

The `...` (spread) inside a new object literal means "copy every property of `myUser` into this new object." `Object.assign({}, myUser)` does the same thing the old way — copy `myUser`'s properties onto a fresh `{}`. Either one gives you a new object with its own arrows, and now editing the copy leaves the original alone. This is a **shallow copy**, and 90% of the time it's exactly what you want.

The other 10% is a genuine trap, so read the next part slowly.

---

## Copying, part 2: why shallow bites

> **You made a real copy with spread. You edit a *nested* field on the copy. Does the original stay safe?**

```js
const myUser = {
  name: "Ada",
  address: { city: "Rosario" },     // a nested object
};

const copy = { ...myUser };         // shallow copy
copy.address.city = "Cordoba";      // edit the copy's nested field

console.log(myUser.address.city);   // "Cordoba"  ← the original changed. AGAIN.
```

The bug is back, one level down. Here's why, and it follows straight from everything above. A shallow copy copies the *top-level* properties. But `address`'s value **is itself a reference** — an arrow to the nested `{ city: "Rosario" }` object. Copying that property copies the *arrow*. So `myUser.address` and `copy.address` are two arrows to the **same** nested object:

```
myUser.address ──┐
                 ├──► { city: "Rosario" }
copy.address   ──┘
```

`copy.address.city = "Cordoba"` follows the shared arrow and edits the one nested object both point at. The top level is independent — `copy.name = "X"` wouldn't touch `myUser` — but everything *nested* is still shared. **"Shallow" means one level deep: the new object is separate, but the objects it points to are the same ones.** This is the single most common way the reference bug survives a "copy," and now you know to expect it.

---

## Copying, part 3: the deep copy

> **You want a copy where nothing — not the top level, not any nested object, nothing — is shared with the original. How?**

You need a **deep copy**: recursively duplicate the object and everything inside it. The modern, built-in answer is `structuredClone`:

```js
const myUser = { name: "Ada", address: { city: "Rosario" } };

const clone = structuredClone(myUser);   // deep copy — nested objects duplicated too
clone.address.city = "Mendoza";

console.log(myUser.address.city);   // "Rosario" — safe, all the way down
console.log(clone.address.city);    // "Mendoza"
```

`structuredClone` is a global function (Node 17+ and every current browser — you have it). It walks the whole tree and makes a fresh, independent copy of every object it finds, so no arrows are shared at any depth. It also handles things the old trick can't: it preserves `Date` objects as real `Date`s, handles `Map`/`Set`, and even copes with an object that refers to itself. Its one restriction: it can't clone functions (you'll get an error if an object holds a method). For plain data — which is most of what you deep-copy — it's the right tool.

You'll also see an ancient idiom in older code: `JSON.parse(JSON.stringify(myUser))`. It *does* produce a deep copy of plain data, but it's lossy — it silently drops functions and `undefined`, and turns `Date`s into strings. Section 4 dissects exactly what JSON mangles. The one-line verdict: **reach for `structuredClone`; recognize the JSON trick when you read it, and know it loses things.**

Here's the whole copying ladder in one place:

| You wrote | You got | Original safe if you edit… |
|---|---|---|
| `const b = a` | a second name for the same object | nothing — it's not a copy |
| `{ ...a }` / `Object.assign({}, a)` | a shallow copy | …a *top-level* field only |
| `structuredClone(a)` | a deep copy | …any field, at any depth |

---

## Object.freeze — make it read-only (one level deep)

> **Sometimes the fix isn't "copy before you edit" — it's "make sure nobody edits this at all." Can you make an object read-only?**

`Object.freeze` makes an object immutable: after freezing, you can't add, remove, or change its properties.

```js
const config = Object.freeze({ host: "localhost", port: 5432 });

config.port = 9999;         // in a plain script: silently does nothing
console.log(config.port);   // 5432 — unchanged

"use strict";               // and in strict mode / modules, that write THROWS a TypeError
```

Two things to hold onto. First, the failure mode is quiet by default: in a loose script, writing to a frozen object just… doesn't happen, no error. In strict mode — which every ES module (chapter 9) and every TypeScript file runs in — the same write throws a `TypeError`, which is what you want, because a silent no-op is a nasty way to lose data.

Second — and this rhymes with the shallow-copy trap — **`Object.freeze` is shallow.** It freezes the top level only. Nested objects are still their own mutable selves:

```js
const state = Object.freeze({
  name: "Ada",
  address: { city: "Rosario" },   // NOT frozen
});

state.name = "Grace";             // ignored — top level is frozen
state.address.city = "Cordoba";   // WORKS — the nested object was never frozen
console.log(state.address.city);  // "Cordoba"
```

If you need true immutability all the way down, you freeze recursively (a "deep freeze" — freeze every nested object too, usually with a small helper). In practice you'll rarely hand-roll that: the discipline the industry actually settled on is *don't mutate in the first place* — treat objects as read-only and always produce a **new** object when something changes (spread-with-overrides, next section). That convention is the beating heart of how React state works, and it exists precisely because the reference semantics in this section make shared mutation so easy to do by accident.

---

## The mental model to keep

> **A variable holding an object holds a *reference* — an arrow to an object that lives elsewhere — not the object itself. Assignment, and passing to a function, copy the *arrow*, so two names can point at one object and mutating through either is visible through both; primitives, by contrast, copy their value. `===` on objects asks "same object?" (identity), never "same contents?". To get an independent object you must build a new one: `{ ...a }` is a *shallow* copy (top level separate, nested objects still shared — the trap), and `structuredClone(a)` is a *deep* copy (independent at every depth). `Object.freeze` makes an object read-only but only one level deep. The whole tangle is one fact wearing many disguises: the variable is not the object.**

---

## Exercises — show me

Run these in the Node REPL (`node`) or a browser console. Tags point back to the questions above.

1. **(Q1, Q2)** Reproduce the opening bug: `const original = { role: "user" }`, `const edited = original`, set `edited.role = "admin"`, then log `original.role`. Now do the number version — `let a = 5; let b = a; b = 6;` — and log `a`. Explain, in your own words, why the object case "leaked" and the number case didn't.
2. **(Q3)** Write `function promote(user) { user.role = "admin"; }`, call it on a `myUser` object, and show that your original changed. Then write `function promoteSafe(user) { return { ...user, role: "admin" }; }`, call it, and show the original is untouched while the *returned* object has the new role. One sentence: what's the difference between the two functions?
3. **(Q4)** Make `const a = { id: 1 }`, `const b = { id: 1 }`, `const c = a`. Predict, then check: `a === b`, `a === c`, `b === c`. Then tell me the one thing `===` is actually asking about objects.
4. **(Q5, Q6)** Build `const myUser = { name: "Ada", address: { city: "Rosario" } }`. Make `const copy = { ...myUser }`. First edit a *top-level* field (`copy.name = "Grace"`) and show `myUser.name` is safe. Then edit the *nested* field (`copy.address.city = "Cordoba"`) and show `myUser.address.city` changed. Draw me (in words) the arrows that explain why the second one leaked.
5. **(Q6)** Fix #4 the right way: replace `{ ...myUser }` with `structuredClone(myUser)`, edit `copy.address.city`, and show the original nested city is now safe. What did `structuredClone` do that spread didn't?
6. **(Q7)** `const cfg = Object.freeze({ port: 5432, db: { name: "prod" } })`. Try `cfg.port = 1` and log `cfg.port`. Then try `cfg.db.name = "hacked"` and log `cfg.db.name`. Explain why one write was ignored and the other went through. Bonus: put `"use strict";` at the very top of the file and rerun the `cfg.port = 1` line — what changes?
