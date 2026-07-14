# Object basics — named values that belong together

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 5: Objects · reading time ~20–35 min · run every example.*

You've already been making objects. Every time you wrote `{ ... }` in Chapter 2 to hold a couple of related values, that was an object literal — you just weren't calling it a skill. The moment you have *more than one loose value that clearly belongs to the same thing* — a user's name and email and age, a config's host and port and timeout — a pile of separate `const`s is the wrong shape. You want one value with named parts.

That's the object: JavaScript's way of saying *these values belong together, and each one has a name*. It is also, not incidentally, the single most important data structure in the language — arrays are objects, the JSON that flows in from every API is objects, the props React will hand your components are objects. Learn this shape well and half of JavaScript stops being a list of features and starts being variations on one idea.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What is an object literal, and what can you put inside it — just data, or behavior too?
2. When a variable already has the right name, how do you avoid writing `name: name` — and how do you write a method the short way?
3. When the *key* isn't known until the program runs, how do you build a property name from a variable?
4. When can you reach a property with `myUser.name`, and when are you *forced* to write `myUser["name"]`?
5. How do you reach into an object that's nested inside another object?
6. Why is "the object" called JavaScript's fundamental data structure — where are you already using it without noticing?

---

## The object literal — data with names

> **You have a user's name, email, and age. Three separate variables say nothing about the fact that they describe one person. How do you bundle them into a single value?**

You write them between curly braces, each as a `key: value` pair, separated by commas:

```js
const myUser = {
  name: "Ada",
  email: "ada@example.com",
  age: 36,
};
```

That's an **object literal** — "literal" because you're writing the object out directly, spelled in place, the same way `"Ada"` is a string literal and `36` is a number literal. The thing on the left of each colon is a **key** (also called a **property name**); the thing on the right is the **value**. `myUser` now holds one value with three named parts.

A few facts that pay off later:

- **Keys are strings.** Even though you wrote `name` without quotes, the key *is* the string `"name"`. You can quote them yourself — `{ "name": "Ada" }` — and for ordinary keys it makes no difference. (Keys can also be a special type called a Symbol, which you'll meet in chapter 7; for now, think "keys are strings.")
- **Values can be any type** — strings, numbers, booleans, `null`, arrays, other objects, and — the interesting one — functions.
- **The trailing comma is fine.** That comma after `age: 36,` is legal and encouraged; it keeps diffs clean when you add a line later.

To read a value back, you name the object, a dot, and the key:

```js
console.log(myUser.name);   // "Ada"
console.log(myUser.age);    // 36
```

To change one, assign to it. To add a brand-new property, assign to a key that doesn't exist yet — objects grow on demand:

```js
myUser.age = 37;            // change existing
myUser.city = "Rosario";    // add a new property, just by assigning
```

> **Wait — `myUser` is a `const`. How can you change it?**

Because `const` protects the **binding**, not the **contents**. `const` means "the name `myUser` will always point at *this* object" — it forbids `myUser = somethingElse`. It says nothing about the object's insides, which stay fully editable. This distinction is small now and enormous in the next section; file it away. (`const` for objects is the norm precisely because you rarely reassign the variable — you mutate the object it points to.)

---

## Methods — properties that happen to be functions

> **An object can hold data. Can it hold behavior — a `greet()` that knows this user's own name?**

Yes. A property whose value is a function is called a **method**. Nothing new is happening — it's just a function living at a key:

```js
const myUser = {
  name: "Ada",
  greet: function () {
    return `hi, I'm ${this.name}`;
  },
};

console.log(myUser.greet());   // "hi, I'm Ada"
```

Inside a method, `this` refers to the object the method was called *on* — here, `myUser` — which is how `greet` reaches its own `name`. That's the practical rule you met in [chapter 4](../../04_functions_and_closures/index.md): a regular function's `this` is set by *how it's called*, and calling it as `myUser.greet()` sets `this` to `myUser`. (This is also exactly why arrow functions, which don't get their own `this`, are usually the *wrong* choice for a method — an arrow `greet` would not see `myUser`. The full story is chapter 7; the one-line rule is: **methods that need `this` are regular functions, not arrows.**)

---

## Shorthands — the two the language gives you free

> **You have a `const name` and a `const email` already, and you want an object with a `name` and an `email` holding exactly those. Writing `{ name: name, email: email }` feels like stuttering. Is there a shorter way?**

There is, and it's so common you'll read it constantly. When the key you want matches the name of a variable already in scope, write the name once — **property shorthand**:

```js
const name = "Ada";
const email = "ada@example.com";

const myUser = { name, email };
// exactly the same as { name: name, email: email }
console.log(myUser);   // { name: 'Ada', email: 'ada@example.com' }
```

Methods get a shorthand too. Instead of `greet: function () { ... }`, drop the `: function` and write the parentheses right after the key — **method shorthand**:

```js
const myUser = {
  name: "Ada",
  greet() {                 // method shorthand
    return `hi, I'm ${this.name}`;
  },
};
```

Same method, less ceremony. This is the form you'll see in real code and the form you should write. Both shorthands exist for one reason — modern JavaScript builds objects out of variables you already have, constantly, and the language trimmed the boilerplate for it.

---

## Computed keys — when the property name is decided at runtime

> **You're building an object and the *key* isn't a word you can type — it's whatever's in a variable right now. `{ field: value }` gives you a property literally named `field`, not the field's value. How do you make the key dynamic?**

Wrap the key in square brackets. Inside the brackets, JavaScript evaluates the expression and uses the *result* as the property name — a **computed key**:

```js
const field = "role";
const value = "admin";

const myUser = {
  name: "Ada",
  [field]: value,           // the key becomes "role", not "field"
};

console.log(myUser.role);   // "admin"
console.log(myUser);        // { name: 'Ada', role: 'admin' }
```

Without the brackets, `{ field: value }` would produce `{ field: 'admin' }` — a property literally named `field`. The brackets say "don't take this literally; *compute* it." You'll reach for this whenever the key comes from data — a form field's name, an id, a value looping through an array — rather than from you typing it out.

---

## Dot vs bracket — and when bracket is the *only* option

> **You've read properties with a dot: `myUser.name`. You've also just seen bracket syntax used to *write* a key. Can you read with brackets too — and is there ever a case where the dot simply won't work?**

Two ways to reach a property:

```js
myUser.name          // dot access
myUser["name"]       // bracket access — same result
```

For an everyday key they're identical, and you should default to the dot — it's shorter and reads better. But **bracket access is the only option in three situations**, and recognizing them is the point of this section:

**1. The key isn't a valid identifier** — it has a space, a hyphen, or starts with a digit. The dot's right-hand side has to be something you could name a variable; these keys can't be. Bracket (with the key as a string) always works:

```js
const config = { "max-retries": 3, "2fa": true, "full name": "Ada Lovelace" };

// config.max-retries   // ✗ parses as config.max MINUS retries — nonsense
console.log(config["max-retries"]);   // ✓ 3
console.log(config["2fa"]);           // ✓ true
console.log(config["full name"]);     // ✓ "Ada Lovelace"
```

**2. The key is in a variable** — you don't know it while typing; you have it at runtime. The dot can't help, because `myUser.key` looks for a property literally named `"key"`:

```js
const which = "email";
console.log(myUser.which);     // undefined — there's no property called "which"
console.log(myUser[which]);    // "ada@example.com" — reads the "email" property
```

This is the read-side twin of computed keys. When the property name lives in a variable — a column name, a user-chosen field, a loop variable — you *must* use brackets.

**3. The key comes from user input or a loop** — same reason as #2. `row[columnName]`, `data[id]`, `translations[locale]` — anywhere the key is data rather than a word you typed, brackets are how you get in.

The rule to keep: **dot when you know the key and it's a plain word; bracket when the key has odd characters or lives in a variable.** Reading `undefined` back from a property you were *sure* existed is very often this bug — you wrote `.which` when you meant `[which]`.

---

## Nested objects — objects all the way down

> **A user has an address, and an address has a street, city, and country. That's a thing-with-parts inside a thing-with-parts. How do you model it — and how do you reach the city?**

A value can be another object, so objects nest as deep as your data does. You reach in by chaining access, dot after dot (or bracket after bracket):

```js
const myUser = {
  name: "Ada",
  address: {
    city: "Rosario",
    country: "Argentina",
    geo: { lat: -32.95, lng: -60.64 },
  },
};

console.log(myUser.address.city);        // "Rosario"
console.log(myUser.address.geo.lat);     // -32.95
```

Each dot steps one level down. This nesting is exactly the shape of the JSON you'll fetch from APIs, and it's where a real danger lives: if `address` might be missing, `myUser.address.city` doesn't return `undefined` — it *throws*, because you tried to read `.city` of nothing. Reaching into deep, maybe-absent structures safely is what optional chaining (`?.`) is for, and section 4 applies it in earnest.

---

## Why "the fundamental data structure"

> **People call the object JavaScript's fundamental data structure. That sounds like hype. Is it?**

It's literal. Look at what turns out to be an object once you scratch the surface:

- **Arrays are objects** — with integer-like keys (`0`, `1`, `2`) and a length. `["a","b"]` is, underneath, roughly `{ 0: "a", 1: "b", length: 2 }` with array superpowers bolted on (next chapter).
- **JSON is objects as text** — every API response, every config file, every `localStorage` entry is an object serialized to a string and back (section 4).
- **The browser hands you objects** — the `event` in a click handler, the response from `fetch`, the elements you'll pull from the DOM in Part 2 are all objects with properties and methods.
- **Functions can carry properties**, and modules export objects, and — jumping ahead to Layer 5 — a React component's `props` is an object, and its `state` is very often an object you'll copy-and-update all day.

So this isn't one feature among many. The object is the *substrate*. Almost every "how is this data shaped?" answer in JavaScript, from a two-field config to a deeply nested API payload, is: it's an object, or a list of them. Which is exactly why the next section — how objects behave when you copy them and pass them around — is the most important in the chapter.

---

## The mental model to keep

> **An object is a bag of named values written `{ key: value, ... }`, where keys are strings and values are anything — including functions, which become methods that see the object through `this`. Read and write with a dot when the key is a plain word you know; switch to brackets `["..."]` when the key has odd characters or lives in a variable, and use `[expr]` to build a computed key. `const` pins the *name* to one object but leaves the object's contents fully editable. Objects nest to any depth, and — because arrays, JSON, DOM nodes, and React props are all objects — this one shape underlies most of the data you'll ever touch.**

---

## Exercises — show me

Run these in the Node REPL (`node`) or a browser console. Tags point back to the questions above.

1. **(Q1)** Build a `myUser` object literal with at least `name`, `age`, and a nested `address` (with `city` and `country`). Read `myUser.address.city` back. Then *add* a `email` property by assignment after the fact, and show `myUser` now has it. In one sentence, tell me how adding a property differs from adding a key in the literal.
2. **(Q1, Q2)** Add a `greet()` method (method shorthand) that returns `` `hi, I'm ${this.name}` ``. Call it. Then, in a fresh object, write the *same* method as an arrow function (`greet: () => \`hi, I'm ${this.name}\``) and call it — show me what `this.name` comes out as, and say why the arrow version breaks.
3. **(Q2)** You have `const name = "Ada"` and `const age = 36` already. Build `{ name, age }` using property shorthand, log it, and confirm it equals `{ name: "Ada", age: 36 }`. Then tell me what `{ name: name, age: age }` would have produced — same or different?
4. **(Q3)** Given `const field = "status"` and `const value = "active"`, build an object with a computed key so that the object comes out as `{ status: "active" }`. Then show me what `{ field: value }` produces instead, and explain the one-character difference.
5. **(Q4)** Create `const row = { "order-id": 42, total: 99 }`. Read `total` with a dot. Now try to read `order-id` with a dot — show me the error or nonsense — then read it correctly with brackets. Finally, put `"order-id"` in a variable `col` and read `row[col]`. Two different reasons you needed brackets here — name both.
6. **(Q5)** With your nested `myUser` from #1, reach `country` two levels deep. Then set `myUser.address = undefined` and try `myUser.address.city` again — show me the exact error, and say in one line what optional chaining will do about it (you'll fix it for real in section 4).
7. **(Q6)** Prove an array is an object: run `typeof []` (what does it say?), then `const a = ["x","y"]; console.log(a[0], a.length)`, and finally add a *non-index* property `a.note = "hi"` and log `a`. Tell me what this shows about arrays being objects underneath.
