# Destructuring and spread — the syntax modern code is soaked in

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 5: Objects · reading time ~20–35 min · run every example.*

Open almost any modern JavaScript file and you'll see two symbols everywhere: `{ }` on the *left* of an `=`, and `...` inside an object. They look like the object literals you already know, used backwards and inside-out, and until someone names them they're just noise you pattern-match past. They are **destructuring** and **spread** — two small pieces of syntax that do the two most common object chores: *pull values out*, and *build a new object from an old one*.

Neither adds new power to the language — you could do all of it the long way. What they add is a *readable shorthand* for operations so frequent that the long way drowns your code in `myUser.this` and `myUser.that`. Learn to read and write these fluently, because when you reach React in Layer 5, this exact syntax is the water it swims in — every component destructures its props, every state update spreads the old state into a new one.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. How do you pull several properties out of an object into their own variables in a single line?
2. How do you rename a destructured variable, and give it a fallback when the property is missing?
3. How do you reach a *nested* property with destructuring — and what surprising thing does that *not* create?
4. What does `...` do when you write it inside an object literal — and how is that copying and merging?
5. When you merge two objects that share a key, which value wins?
6. What is `...rest` in destructuring — how do you grab "everything else" into a new object?

---

## Destructuring — unpacking an object in one line

> **You need three fields off `myUser`. The obvious way is three lines that each say "reach into `myUser` and name a piece." Isn't there a way to say it once?**

The obvious way:

```js
const myUser = { name: "Ada", email: "ada@example.com", age: 36 };

const name = myUser.name;
const email = myUser.email;
const age = myUser.age;
```

Three lines, and `myUser` repeated three times. **Object destructuring** collapses it. You put an object-literal-*shaped* pattern on the left of the `=`, and JavaScript matches keys to variables:

```js
const { name, email, age } = myUser;

console.log(name);   // "Ada"
console.log(email);  // "ada@example.com"
console.log(age);    // 36
```

Read it as "reach into `myUser` and pull out its `name`, `email`, and `age` into variables of the same name." The braces here are *not* an object — they're a pattern that describes which properties you want. The original `myUser` is untouched; you've just created three new variables from its fields. Any properties you don't name are simply ignored.

---

## Renaming and defaults

> **The property is `name`, but you already have a `name` in scope — you want to call this one `userName`. And `role` might be missing — you want it to fall back to `"guest"` instead of `undefined`. Can destructuring do both?**

Both, and they compose. **Rename** with a colon — `key: newVariableName`:

```js
const { name: userName, email: userEmail } = myUser;
console.log(userName);   // "Ada"   (there's no variable called `name` now — you renamed it)
```

Careful: this reads *backwards* from an object literal. In a literal, `name: "Ada"` means "key `name`, value `Ada`." In destructuring, `name: userName` means "take key `name`, put it in a variable called `userName`." Same punctuation, mirror-image meaning — the colon's left side is always the property, its right side is always the target.

**Default** with `=` — used only when the property is missing (`undefined`):

```js
const myUser = { name: "Ada" };   // no `role`
const { role = "guest" } = myUser;
console.log(role);   // "guest" — the default kicked in
```

And you can do both at once — rename *and* default:

```js
const { role: userRole = "guest" } = myUser;
console.log(userRole);   // "guest"
```

One precise detail worth knowing: the default fires only for `undefined` (property absent, or literally `undefined`), **not** for other falsy values. `{ count = 10 }` applied to `{ count: 0 }` gives you `0`, not `10` — `0` is present, so no default. That's usually what you want, and it's the same rule as the `??` operator from [chapter 3](../../03_variables_operators_control_flow/index.md).

---

## Nested destructuring — and the variable it does *not* create

> **Your data is nested: `myUser.address.city`. Can you reach two levels down in the pattern — and what do you end up with?**

Mirror the shape. To reach into `address`, nest another pattern where `address` sits:

```js
const myUser = {
  name: "Ada",
  address: { city: "Rosario", country: "Argentina" },
};

const { address: { city, country } } = myUser;
console.log(city);      // "Rosario"
console.log(country);   // "Argentina"
```

Now the surprise, and it trips people up: **this does not create an `address` variable.** The `address:` part is *navigation*, not extraction — it tells the pattern where to go, then the inner `{ city, country }` says what to pull out. You get `city` and `country`; you do **not** get `address`.

```js
console.log(city);      // "Rosario"
console.log(address);   // ReferenceError: address is not defined
```

If you want both the nested fields *and* the `address` object itself, destructure it in two steps (`const { address } = myUser;` then pull from `address`), or just read `myUser.address` directly. Nested destructuring is handy but easy to overdo — one level deep reads well; three levels deep is usually clearer as plain access. And it has the same landmine as chapter 1's nested access: if `address` is missing, `const { address: { city } } = myUser` *throws*, because it tries to read `city` of `undefined`.

Destructuring also shines in **function parameters** — a pattern you'll use constantly. Instead of taking one `options` object and reaching into it, destructure right in the parameter list:

```js
function createUser({ name, role = "guest" }) {
  return `${name} (${role})`;
}

createUser({ name: "Ada", role: "admin" });   // "Ada (admin)"
createUser({ name: "Grace" });                 // "Grace (guest)" — default kicked in
```

This is the idiomatic way to give a function "named arguments" — the caller passes one object and doesn't have to remember argument order, and the function names exactly the fields it cares about with defaults built in. Hold that thought: a React component is *literally* a function that takes one object (its `props`) and destructures it in the parameter list. You're learning React's function signature right now.

---

## Spread `...` — building a new object from an old one

> **Destructuring takes an object apart. What's the tool that puts a new one *together* from pieces of others — copy this object, or merge two, without a pile of assignments?**

The **spread** operator: `...` used *inside* an object literal. It means "take all the properties of that object and drop them in right here." You met it in the last section as the shallow-copy idiom; now see its full range.

**Copy** — spread one object into a fresh literal:

```js
const myUser = { name: "Ada", role: "user" };
const copy = { ...myUser };            // a new object with the same properties
```

That's the shallow copy from [section 2](./02_references_vs_values.md) — and everything you learned there still holds: the new object is independent at the top level, but nested objects are still shared. Spread copies *one level*.

**Override** — spread, then add a key that replaces one:

```js
const promoted = { ...myUser, role: "admin" };
console.log(promoted);   // { name: "Ada", role: "admin" }
console.log(myUser);     // { name: "Ada", role: "user" } — untouched
```

Read it left to right: pour in all of `myUser`, *then* set `role: "admin"`, which lands on top of the `role` that came from the spread. Crucially, `myUser` is **not** mutated — you built a *new* object with one field changed. This "copy-with-one-change" is the single most important object pattern in modern frontend code; keep reading for why.

**Merge** — spread two (or more) objects into one:

```js
const defaults = { theme: "light", fontSize: 14, role: "guest" };
const overrides = { theme: "dark", role: "admin" };

const settings = { ...defaults, ...overrides };
console.log(settings);
// { theme: "dark", fontSize: 14, role: "admin" }
```

---

## Merge order: last one wins

> **`defaults` and `overrides` both have `theme` and `role`. The merged object can only keep one of each. Which?**

**The last spread wins.** Properties are applied left to right, and a later key overwrites an earlier one with the same name. In `{ ...defaults, ...overrides }`, `overrides` comes second, so its `theme: "dark"` and `role: "admin"` beat the defaults; `fontSize` only exists in `defaults`, so it survives untouched. This is exactly why the pattern is called *defaults and overrides*: spread your defaults first, then the caller's choices, and the caller wins on every key they specify.

Flip the order and you flip the winner:

```js
const settings = { ...overrides, ...defaults };
console.log(settings.theme);   // "light" — defaults came last, so defaults won
```

Same with the override shorthand: `{ ...myUser, role: "admin" }` puts `role` after the spread, so the literal `role` wins. Put it *before* — `{ role: "admin", ...myUser }` — and `myUser`'s `role` overwrites it. **Position is the whole rule: rightmost key with that name wins.**

---

## Rest `...` — "everything else" into a new object

> **You want to peel off one property — say, strip `password` from a user before logging it — and keep *all the rest* in a single object. Destructuring names the ones you want; how do you scoop up the remainder?**

Same three dots, the other side of the `=`. In a destructuring pattern, `...rest` collects every property you *didn't* name into a **new object**:

```js
const myUser = { id: 1, name: "Ada", password: "secret", role: "admin" };

const { password, ...safe } = myUser;
console.log(safe);   // { id: 1, name: "Ada", role: "admin" } — no password
console.log(password); // "secret" — pulled out on its own
```

You named `password` (extracting it), and `...safe` gathered everything else into a fresh object. This is the clean way to say "give me this object *without* field X" — extract X, keep the rest. (The name `rest` isn't special; call it `...safe`, `...others`, whatever reads well.) And note the symmetry that makes `...` easy to remember: **on the left of `=`, `...` gathers the leftovers into an object; on the right, `...` spreads an object out.** Same dots, opposite directions — collect vs distribute.

---

## Why this is everywhere (the one-line foreshadow)

You'll see destructuring and spread on nearly every line of the React you write in Layer 5: a component destructures its props in the parameter list (`function Card({ title, body }) { ... }`), forwards props with spread (`<Card {...props} />`), and — the big one — updates state immutably by spreading the old state into a new object with one field changed (`setUser({ ...user, role: "admin" })`), which is the copy-with-one-change pattern above, load-bearing. None of that will be new syntax when you get there. It's this section, applied.

---

## The mental model to keep

> **Destructuring and spread are the two everyday object chores made short. `const { a, b } = obj` *unpacks* named properties into variables — with `key: newName` to rename, `= value` to default when missing, and nesting to reach deeper (which navigates, and does *not* create the intermediate variable). `{ ...obj }` *spreads* an object's properties into a new literal — copy it, `{ ...obj, x: 1 }` to override, `{ ...a, ...b }` to merge — and when keys collide, the rightmost wins. `const { x, ...rest } = obj` gathers the leftovers into a new object. The unifying picture: `{ }` on the left of `=` takes objects apart, `...` on the right builds them up, and both leave the original untouched — which is exactly why modern immutable-update code (React state above all) is written in this syntax.**

---

## Exercises — show me

Run these in the Node REPL (`node`) or a browser console. Tags point back to the questions above.

1. **(Q1)** Given `const myUser = { name: "Ada", email: "ada@example.com", age: 36 }`, pull `name` and `age` out in a single line of destructuring (ignore `email`). Log both. Then show me the three-line, `myUser.`-repeating version it replaced.
2. **(Q2)** From `const myUser = { name: "Ada" }` (no `role`, no `plan`), destructure so that: `name` is renamed to `userName`, `role` defaults to `"guest"`, and `plan` both renames to `userPlan` *and* defaults to `"free"`. Log all three. Then apply the same pattern to `{ name: "Ada", role: "admin", plan: "pro" }` and show the defaults step aside.
3. **(Q2)** Prove the "only `undefined` triggers a default" rule: destructure `{ count = 10 }` from `{ count: 0 }` and show `count` is `0`, not `10`. Say in one line why, and connect it to `??` from chapter 3.
4. **(Q3)** With `const myUser = { name: "Ada", address: { city: "Rosario", country: "Argentina" } }`, use nested destructuring to get `city` and `country`. Then log `address` — show me the error — and explain what nested destructuring did and did *not* create.
5. **(Q4, Q5)** Build a settings object three ways from `const defaults = { theme: "light", role: "guest" }` and `const chosen = { theme: "dark" }`: (a) `{ ...defaults, ...chosen }`, (b) `{ ...chosen, ...defaults }`, (c) `{ ...defaults, role: "admin" }`. Predict each result *before* running, then check. State the one rule that explains all three.
6. **(Q4)** Show the immutable override: from `const myUser = { name: "Ada", role: "user" }`, make `const promoted = { ...myUser, role: "admin" }`, then log *both* objects. Confirm `myUser` is unchanged. One sentence on why this pattern matters for React state.
7. **(Q6)** From `const record = { id: 1, name: "Ada", password: "secret" }`, use rest to make a `safe` object that has everything except `password`. Log `safe` and the extracted `password`. Then say what the two `...` in this chapter do differently depending on which side of the `=` they're on.
