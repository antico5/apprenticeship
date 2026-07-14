# ES6 classes — the wheel bolted onto the chain

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 7: Classes & prototypes · reading time ~20–35 min · run every example.*

Last section you wired objects to other objects by hand: `Object.create` to make the link, a bare `function` plus `.prototype` to share methods, `new` to join them. It worked, and it exposed the machine — but you probably noticed it's *fussy*. The fields get set in one place (the function body), the methods get bolted on somewhere else (`Fn.prototype.method = ...`), and nothing about the shape of the code says "these belong together." A Java programmer looking at it would wince: where's the class?

Here it is. In 2015, JavaScript grew the `class` keyword — and if you've written Java, the first example below will look like a slightly stripped-down version of something you've typed a thousand times. That familiarity is real and you should lean on it. But the whole reason we did the last section first is so you can see what `class` actually *is*: not a new kind of thing, but a tidy way to set up the exact prototype chain you already built by hand. This section proves that, one line at a time — and then flags the one place your Java instincts will lie to you.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does the `class` keyword actually build — and what is `typeof User`?
2. Where do a class's **fields** live versus its **methods** — on each instance, or on `User.prototype`?
3. What does `new User(...)` do, step by step — and how much of it is new versus the `new` you already met?
4. Your Java instinct says `this` always means "this object." In JavaScript, what really determines `this` inside a method — and how does that quietly break your code?
5. Which specific Java habits should you drop the moment you write a JS class?

---

## The syntax, and the thing it builds

> **You know what a class looks like in Java. What does one look like in JavaScript — and what did the engine actually create?**

```js
class User {
  role = "member"; // a public field, with a default value

  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  greet() {
    return `Hi, I'm ${this.name}`;
  }
}

const myUser = new User("Ada", "ada@example.com");
console.log(myUser.greet()); // "Hi, I'm Ada"
console.log(myUser.role);    // "member"
```

That reads almost exactly like Java, minus the type annotations: a named class, a `constructor` (Java would call it `User(...)`), instance fields, methods, and `new` to build one. If that were the whole story, this would be a five-minute section. But run one line that Java would never let you write:

```js
console.log(typeof User); // "function"
```

A class **is a function**. `class User {}` doesn't create some new species of language construct — it creates a function (specifically, the `constructor`), decorates it with the methods, and flips a few switches so you must call it with `new`. This isn't trivia; it's the seam. Everything you learned last section about functions, `.prototype`, and `new` applies directly, because a class is precisely those three things wearing nicer clothes.

---

## Fields on the instance, methods on the prototype

> **In your hand-rolled version, own fields lived on the instance and shared methods lived on `Fn.prototype`. Does `class` keep that split — or does it copy methods onto every object like it looks like it does?**

It keeps the exact split. The `class` syntax is only rearranging *where you type* things; where they *land* is identical to section 1. Prove it on `myUser`:

```js
myUser.hasOwnProperty("name");  // true  — set in the constructor, lives on the instance
myUser.hasOwnProperty("role");  // true  — a field, also per-instance
myUser.hasOwnProperty("greet"); // false — greet is NOT on the instance
Object.getPrototypeOf(myUser) === User.prototype; // true
User.prototype.hasOwnProperty("greet");           // true  — it lives here, shared
```

Read that carefully against last section and the mapping is one-to-one:

- **`constructor(...)`** is the plain function `User` from before. The stuff you assign to `this` inside it (`this.name = name`) becomes the instance's **own** fields — the same `this.kind = kind` you wrote by hand.
- **Class fields** (`role = "member"`) are a newer convenience: shorthand for "set `this.role = "member"` on every instance as it's built." Per-instance, own properties — *not* shared. Each `User` gets its own `role`.
- **Methods** (`greet`) are placed on **`User.prototype`**, exactly where you bolted them by hand — one copy, shared by every instance through the chain. Ten thousand users, one `greet` function in memory.

So the chain `class` builds for `myUser` is the same shape you drew last section:

```
myUser  ──▶  User.prototype  ──▶  Object.prototype  ──▶  null
(name,        (greet)              (toString…)
 email,
 role)
```

There is no magic and no copying. `class` is **syntax sugar** — a friendlier surface over the prototype wiring. This is worth saying plainly because it dissolves a lot of future confusion: when a method "isn't on" your object in the debugger (it's on the prototype), when two instances "share" a method (they borrow the same one), when you wonder why fields and methods behave differently on inheritance (fields are copied per instance, methods are borrowed) — the answer is always "fields are own, methods live on `.prototype`," and you can see it with `hasOwnProperty`.

---

## What `new` does — same four steps

> **You already dissected `new` for a bare function. Does `new User(...)` do anything different?**

No. It's the identical four-step dance from section 1, which is the payoff of having learned it there:

1. create a fresh empty object;
2. set its `[[Prototype]]` to `User.prototype` (so it can borrow `greet`);
3. run the `constructor` with `this` bound to that fresh object — assigning class fields first, then your constructor body, so `this.name = name` sets own fields;
4. return the object.

The only thing `class` adds is a guard rail: you *must* use `new`. Call a class as a plain function and it throws — `User("Ada")` gives `TypeError: Class constructor User cannot be invoked without 'new'`. That's a feature. In the old `function`-based style, forgetting `new` silently did the wrong thing (setting properties on the global object); the class form makes that mistake impossible. One less footgun.

Two smaller Java-adjacent notes while we're here. A class with no `constructor` gets an empty default one, so `class Empty {}; new Empty()` is fine. And `new` always returns the new object for you — you don't `return this`, and in fact you rarely `return` anything from a constructor at all.

---

## The trap Java never taught you: `this` follows the call

> **In Java, `this` inside a method always means the object the method belongs to. It's automatic and it never surprises you. Is that true in JavaScript?**

No, and this is the one place your Java reflexes will actively hurt you, so slow down here. In JavaScript, `this` is **not** fixed to the object where the method was defined. `this` is decided **at the moment of the call**, by *how* the method is called. `myUser.greet()` — called *through* `myUser` — sets `this` to `myUser`, which is why it works. But detach the method from the object and the binding is gone:

```js
const greet = myUser.greet; // pull the function off the object
greet();
// TypeError: Cannot read properties of undefined (reading 'name')
```

Nothing is wrong with `greet` — it's the same function. But now it's called as a bare `greet()`, with no object in front of it, so `this` is `undefined` (class bodies always run in strict mode), and `this.name` blows up on `undefined`. The method didn't remember where it came from, because in JavaScript methods *don't* remember. This is chapter 4's `this` rule — *the value of `this` comes from the call site* — biting through a class.

And it bites in the most ordinary situations, because passing a method somewhere to be called *later* is exactly how the browser and Node work:

```js
// all of these detach the method, so `this` is lost:
setTimeout(myUser.greet, 1000);              // called later as a bare function
button.addEventListener("click", myUser.greet); // the DOM calls it, not myUser
[1, 2].forEach(myUser.greet);                // forEach calls it, not myUser
```

Every one of those hands `greet` off to be called by someone else, who calls it plainly, so `this` is `undefined` when it finally runs. You *will* hit this in Layer 5 the first time you pass a class method as an event handler. Here are the fixes, cleanest first:

```js
// FIX 1 — define the method as an arrow-function field.
// Arrow functions don't have their own `this`; they capture the
// surrounding `this`, which at construction time is the instance.
class User {
  constructor(name) { this.name = name; }
  greet = () => `Hi, I'm ${this.name}`; // bound to this instance, permanently
}
const myUser = new User("Ada");
const g = myUser.greet;
g(); // "Hi, I'm Ada" — survives being detached

// FIX 2 — bind at the point you pass it.
setTimeout(() => myUser.greet(), 1000);      // call it *through* myUser inside an arrow
setTimeout(myUser.greet.bind(myUser), 1000); // or hard-bind a copy
```

Fix 1 (arrow-function field) is the common default for methods you *know* will be passed around as callbacks, because it just works and reads cleanly. The one trade-off, and it's a real one that ties back to last section: an arrow-function field is a **per-instance own property**, not a shared prototype method — every instance gets its own copy of that function. For a handful of handlers, who cares; for a hot path with millions of instances, prefer a normal method plus binding at the call site. Either way, the thing to *keep* is the diagnosis: **a JS method has no permanent `this`; if you detach it, you must re-supply `this`.**

---

## Java habits to drop

> **Most of your class instincts transfer. Which few will lead you wrong?**

Five, quickly, so they don't ambush you:

- **`this` is not automatic** — the whole section above. This is the big one.
- **No types on fields or parameters** — `name` is just `name`, and it'll happily hold a number, a `null`, or an object. That freedom is a bug farm at scale, and it's precisely the ache [TypeScript in Part 3](../../part3_typescript/index.md) exists to cure. For now, feel the missing safety net.
- **No method overloading** — you cannot declare `greet()` and `greet(name)` as two methods; the second definition simply replaces the first. One method per name. You emulate overloading with default parameters and rest args (`greet(name = "friend")`), which chapter 4 covered.
- **Fields are public by default** — there's no `private` keyword here. Everything on the instance is reachable from outside. Real privacy exists (`#fields`, [next-but-one section](./04_encapsulation_and_when_to_use.md)) but it is opt-in, not the default.
- **Classes are not hoisted like Java types** — you can't `new User()` on a line *above* the `class User {}` declaration; the name sits in a "temporal dead zone" until the declaration runs (chapter 3's TDZ, same as `let`). In Java, class order in a file is irrelevant; in JS, define before you use.

Drop those five and every other class instinct you own transfers cleanly. The syntax is Java's; the machine is section 1's; the one genuinely new idea is that `this` travels with the call, not the definition.

---

## The mental model to keep

> **A `class` is syntax sugar over the prototype chain you built by hand: `typeof User` is `"function"`, the `constructor` is that function, fields you assign become the instance's own properties, and methods live once on `User.prototype` to be shared. `new` runs the same four steps as before and forces you to use it. The one idea Java didn't prepare you for: `this` is bound by the call site, not the definition — detach a method and its `this` is gone, so any method you pass as a callback must re-supply `this` (an arrow-function field, or `.bind`).**

Write classes with confidence — they're familiar and they're the right tool often. Just remember you're steering a wheel bolted onto section 1's engine, and that the engine's one surprising rule is `this`.

---

## Exercises — show me

Do these in a scratch file (`node classes.js`) or a console. Show me the code and the output, and narrate what's on the instance versus the prototype.

1. **(Q1, Q2)** Write a `class Product` with a field `currency = "USD"`, a constructor taking `name` and `price`, and a method `label()` returning `` `${this.name}: ${this.price} ${this.currency}` ``. Make `const myUser = new Product("Pen", 3)` (yes, keep the variable name — humor me). Then *prove the split*: show me `myUser.hasOwnProperty("name")`, `myUser.hasOwnProperty("currency")`, `myUser.hasOwnProperty("label")`, and `Object.getPrototypeOf(myUser) === Product.prototype`, and tell me in one sentence which things are own and which are borrowed.
2. **(Q1)** Show me `typeof Product` and explain, in one sentence, why "a class is a function" is not a contradiction with everything you know from Java.
3. **(Q3)** Add a `console.log` inside your constructor and a field initializer, then create an instance and narrate the four steps of `new` from the output order. Separately, call `Product("Pen", 3)` *without* `new` and show me the exact error — then say why the class form throwing there is a good thing.
4. **(Q4)** Reproduce the `this` trap: create an instance, do `const fn = myUser.label; fn();`, and show me the error. Then fix it **two** ways — once by rewriting `label` as an arrow-function field, once by leaving `label` a normal method and calling it via `myUser.label.bind(myUser)` (or an arrow at the call site). For the arrow-field version, prove with `hasOwnProperty("label")` that the method moved *off* the prototype and *onto* the instance, and say in one sentence what that costs.
5. **(Q5)** Demonstrate two dropped Java habits in code: (a) define two methods with the same name in one class and show which one survives; (b) try to `new Product(...)` on a line *above* the class declaration and show the error, then explain which chapter-3 concept that is.
