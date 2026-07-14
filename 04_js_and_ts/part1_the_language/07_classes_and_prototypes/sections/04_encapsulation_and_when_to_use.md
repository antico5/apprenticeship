# Encapsulation & when to use a class

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 7: Classes & prototypes · reading time ~20–35 min · run every example.*

Everything on a JavaScript object so far has been wide open. You set `myUser.name`, anyone reads `myUser.name`, anyone overwrites `myUser.name` with `42` or `null` or an emoji, and nothing stops them. Coming from Java — where `private` fields, getters, and setters are the first thing you reach for to protect an object's insides — that openness probably feels reckless, and honestly it *was* one of JS's real weaknesses for two decades. This section closes the gap: JavaScript now has genuine encapsulation — accessor properties, and hard-private fields that are more private than Java's — plus `instanceof`, the type check that turns out to be one more walk up the chain you've been tracing all chapter.

Then the section does the most valuable thing this whole chapter can do for a Java native, which is talk you *out* of classes half the time. Java makes every unit of code a class because it has no other container. JavaScript does — plain objects, functions with closures, modules — and reaching for `class` by reflex is one of the clearest tells of a Java programmer who hasn't yet adjusted. So we'll end on the real skill: not how to write a class, but knowing when *not* to.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What's the difference between a method and a getter/setter, and when do you actually want an accessor?
2. What makes a `#private` field *actually* private — and how is that different from Java's `private` and from the old `_name` convention?
3. What does `instanceof` really check, under the hood? (You already know the answer's shape.)
4. When is a `class` the right tool in JavaScript — and when is a plain object, a factory function, or a module the better call?
5. What does "composition over inheritance" mean, and why do modern JavaScript and React lean that way?

---

## Getters and setters — properties that run code

> **You want `myUser.fullName` to read like a plain field but actually be *computed*, and you want assigning to `myUser.age` to *reject* a negative number. Methods can do the work — but they'd force `myUser.fullName()` and `myUser.setAge(-1)`. Can a plain-looking property run code?**

Yes — that's what a getter/setter (an *accessor property*) is. You mark a method with `get` or `set` and it stops being called with `()` and starts behaving like a field that happens to run your code on read or write:

```js
class User {
  #age = 0;              // a private field (next section) — the real storage

  constructor(first, last) {
    this.first = first;
    this.last = last;
  }

  get fullName() {                 // read like a field: myUser.fullName
    return `${this.first} ${this.last}`;
  }

  get age() {
    return this.#age;
  }
  set age(value) {                 // write like a field: myUser.age = 30
    if (!Number.isInteger(value) || value < 0) {
      throw new RangeError("age must be a non-negative integer");
    }
    this.#age = value;
  }
}

const myUser = new User("Ada", "Lovelace");
myUser.fullName;   // "Ada Lovelace"  — no parentheses; the getter ran
myUser.age = 30;   // the setter ran and validated
myUser.age;        // 30
myUser.age = -5;   // RangeError: age must be a non-negative integer
```

Two things to notice. `fullName` is a **computed, read-only** property — there's no setter, so `myUser.fullName = "x"` silently does nothing (or throws in strict contexts); it's derived from `first`/`last` every time you read it, so it can never go stale. And `age` is a **guarded** property — every write goes through your validation, so the object can't be put into a nonsense state from outside. That's the classic use for accessors: expose a clean, field-like surface while keeping control of what's really stored. Use them when a property needs to be *derived* or *validated*; for plain data with no rules, don't bother — a normal field is simpler, and a getter/setter that just reads and writes a field with no logic is pure ceremony (the thing Java's IDE-generated boilerplate trained you to add reflexively — resist it here).

---

## `#private` — actually private, for real this time

> **Getters and setters guard a field only if outsiders can't reach the field directly. For twenty years JavaScript had no way to hide it — so how do you make `#age` truly unreachable from outside?**

The `#` is the whole answer, and it's newer and stronger than you'd guess. A field or method whose name starts with `#` is **hard-private**: it exists only inside the class body, and any attempt to touch it from outside isn't a runtime `undefined` — it's a **syntax error**, refused before the code even runs:

```js
class Account {
  #balance = 0;                       // private field

  deposit(amount) { this.#balance += amount; }
  get balance() { return this.#balance; }

  #audit() { /* private method */ }   // methods can be private too
}

const acc = new Account();
acc.deposit(100);
acc.balance;      // 100 — via the public getter
acc.#balance;     // SyntaxError: Private field '#balance' must be declared in an enclosing class
```

Sit with how strong that is, because it's stronger than the Java `private` you know. Java's `private` is enforced by the compiler but can be defeated at runtime through reflection; it's a "please don't" the platform can be talked out of. JavaScript's `#` is enforced by the *language syntax* — there is no reflection trick, no bracket access, no `acc["#balance"]` (that's a different, public property named literally `"#balance"`). From outside the class body, the private field is not merely discouraged, it is **unspeakable**. That's the strongest encapsulation JS has ever offered.

It matters for the same reasons it does in Java: an object can enforce its own invariants (`#balance` never goes negative if every path runs through your methods), and consumers can't build code that secretly depends on your internals, so you're free to change them later. Know two neighbors for reading old code, though:

- **The `_name` convention.** Before `#`, teams *simulated* privacy by prefixing a normal (fully public) property with an underscore: `this._balance`. It's a social contract — "treat this as private" — with zero enforcement; anyone can still read and write `obj._balance`. You'll see oceans of it in older code. Recognize it as a *convention*, not a guarantee, and prefer real `#` in new code.
- **Closures.** Chapter 4's closures were JavaScript's *original* real privacy: a variable inside a factory function is genuinely inaccessible from outside, captured only by the functions you choose to return. We'll use exactly that in the next section — it's the pre-`#` way to get hard privacy without a class, and it's still the right tool sometimes.

---

## `instanceof` — one more walk up the chain

> **`myUser instanceof User` looks like a plain type check, the Java kind. Given everything this chapter has taught you, what do you *bet* it actually does?**

Walk the chain — and you'd win the bet. `x instanceof C` doesn't consult some type tag or class registry. It asks a prototype question: **is `C.prototype` anywhere in `x`'s chain?** It literally starts at `Object.getPrototypeOf(x)` and walks up, link by link, checking each against `C.prototype`, until it matches (`true`) or hits `null` (`false`). Which is why, for the `Admin extends User` from last section, all of these are `true`:

```js
class User {}
class Admin extends User {}
const myUser = new Admin();

myUser instanceof Admin;  // true — Admin.prototype is the first link
myUser instanceof User;   // true — User.prototype is the next link up (extends put it there)
myUser instanceof Object; // true — Object.prototype is up there too
myUser instanceof Array;  // false — Array.prototype is nowhere in this chain
```

`instanceof User` is `true` for an `Admin` for the exact reason `myUser.greet()` found `User`'s method last section: `extends` spliced `User.prototype` into the chain, and both operations walk that chain. Same machine, two questions. It matches your Java intuition — a subclass instance *is an* instance of its superclass — and now you can say precisely *why*.

Two honest caveats so it doesn't surprise you later. `instanceof` reflects the **prototype chain, not some notion of "true type,"** so if you reassign prototypes cleverly it can be fooled — rare, but real. And it breaks **across realms** (an iframe, or a Node worker/context): an array made in another window fails `arr instanceof Array` against *your* `Array`, because they're different `Array.prototype` objects. That's why you'll sometimes see `Array.isArray(x)` preferred — it works across realms. File both away; the everyday model is just "is this constructor's prototype in the chain?"

---

## The real skill: when *not* to reach for a class

> **You can now write classes fluently. But in Java everything *has* to be a class. In JavaScript nothing does. So for any given piece of code — when is a class the right container, and when is something lighter better?**

This is the section that matters most for you specifically, because the strongest habit to unlearn from Java is *"new problem → new class."* JavaScript gives you four containers, and a class is only one of them. Match the tool to the shape of the problem:

- **A plain object `{}` — when you just need to group data.** A config, a coordinate, a row from a database, the thing you `JSON.parse` off the network (chapter 5). No behavior, no many-instances, no identity checks — so no class. `const point = { x: 3, y: 4 }` is the whole solution; wrapping it in `class Point` buys you nothing but ceremony. Most of the "objects" in a real codebase are exactly this, and reaching for `class` here is the #1 Java-programmer tell.

- **A factory function — when you want instances with behavior (and maybe privacy) but no inheritance and no `new`.** A function that builds and returns an object, using a closure for real privacy:

  ```js
  function createCounter(start = 0) {
    let count = start;                       // truly private — closure, no `#`, no class
    return {
      increment() { count++; return count; },
      get value() { return count; },
    };
  }
  const c = createCounter();
  c.increment(); // 1
  c.count;       // undefined — unreachable, exactly like a #field
  ```

  No `new`, no `this` pitfalls (nothing to detach), privacy for free. For "I need a few of these with some behavior," this is often *lighter and less error-prone* than a class — and it's why you'll see it everywhere in JS.

- **A module — when there's exactly one of something.** A logger, a config loader, a service that talks to one API. In Java you'd make a class of `static` methods (or a singleton); in JavaScript a **module** — a file that exports functions and holds its own state — *is* the singleton, no class required. A `class` whose members are *all* `static` is a module wearing a costume; just write the module. (Modules are [chapter 9](../../part1_the_language/09_modules_and_npm/index.md); the point here is that "a namespace of related functions" is a module's job, not a class's.)

- **A `class` — when you have many instances that share behavior and identity matters,** or when a framework or the platform asks for one. Genuine many-of-a-kind with shared methods (memory-efficient on the prototype), objects you'll `instanceof`-check or subclass a little, `class AppError extends Error`, a custom element `extends HTMLElement`. When that's the shape, a class is the clearest, most efficient tool — use it without hesitation. The test is simply: *is a class earning its place here, or am I reaching for it out of Java habit?*

### Composition over inheritance — one paragraph to keep

The last piece of judgment, and the one modern front-end feels most strongly: when you *do* need to share and combine behavior, **prefer composition over inheritance** — build objects up from small, independent pieces you combine and pass around, rather than from tall `extends` towers where each layer overrides the last. Deep inheritance couples everything to a rigid family tree: a change near the root ripples to every leaf, one object can have exactly one parent, and "where does this behavior come from?" becomes a scavenger hunt up the chain. Composition stays flexible — you assemble the exact behaviors an object needs by combining functions and plain objects, and swap pieces freely. The clearest evidence is React's own history, which you'll meet in [Layer 5](../../../index.md): it began with class components and deep `extends Component` hierarchies, and the entire ecosystem deliberately moved to **function components plus hooks** — small functions you compose — precisely because the class-and-inheritance model got rigid at scale. Your Java training will whisper "make a base class and extend it"; in JavaScript, reach for composition first and let inheritance prove it's needed.

---

## The mental model to keep

> **JavaScript now has real encapsulation: getters/setters give you field-like properties that are computed or validated (use them only when there's derivation or a rule to enforce), and `#private` fields are hard-private — unspeakable outside the class body, stronger than Java's reflection-defeatable `private`, with `_name` as the old unenforced convention and closures as the pre-`#` real-privacy trick. `instanceof` is one more walk up the prototype chain — "is this constructor's `.prototype` in the object's chain?" But the deeper skill is knowing when *not* to write a class at all: plain objects for data, factory functions (with closures) for lightweight instances, modules for singletons, and a `class` only when many instances genuinely share behavior or a framework demands it — and when you do share behavior, prefer composition over deep inheritance.**

That closes the chapter. You went from "JavaScript has no classes, only linked objects" (section 1) to writing them fluently (sections 2–3) to the judgment that separates a Java programmer who's *transliterating* from one who's *writing JavaScript*: choosing the lightest container that fits, and reaching for `class` only when it earns the reach.

---

## Exercises — show me

Do these in a scratch file (`node encapsulation.js`) or a console. Show me the code, the output, and — for the last one — your reasoning in a sentence or two.

1. **(Q1)** Write a `class Rectangle` with `width` and `height` fields, a **getter** `area` (computed, read-only), and a **setter** `width` that throws on a non-positive value. Show me: reading `area` with no parentheses, a valid `width` assignment, and a rejected one. In one sentence, say why `area` is a getter rather than a method.
2. **(Q2)** Add a `#private` field to a class and prove three things: a public method can read/write it, reading it from outside as `obj.#field` is a **SyntaxError** (show the message), and `obj["#field"]` does *not* reach it. Then, in one sentence each, contrast `#` with Java's `private` and with the `_name` convention.
3. **(Q3)** Using `class Admin extends User` (from last section, or rebuild it), create an `Admin` instance called `myUser` and show me `myUser instanceof Admin`, `myUser instanceof User`, `myUser instanceof Object`, and `myUser instanceof Array`. Explain the `User` result *specifically* in terms of the prototype chain — why is it `true`?
4. **(Q4)** Solve the same tiny problem — "a counter with a private count and increment/value" — **twice**: once as a `class` with a `#count` field, once as a **factory function** using a closure for privacy. Show both working and both hiding the count. Then tell me, in a sentence, which you'd pick for this problem and why.
5. **(Q4, Q5)** Judgment call, in your own words (a few sentences, bring it to the session): given (a) a fixed set of app config values, (b) one logger used everywhere, (c) a `User`/`Admin` pair you'll `instanceof`-check, and (d) "some shared behavior across three unrelated object types" — say for each whether you'd reach for a plain object, a factory/closure, a module, a class, or composition, and one line of why. This is the whole chapter's point; make the calls out loud.
