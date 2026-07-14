# Inheritance & static — `extends`, `super`, and things on the class itself

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 7: Classes & prototypes · reading time ~20–35 min · run every example.*

You know inheritance cold from Java: a subclass `extends` a superclass, `super(...)` calls the parent constructor, `super.method()` reaches the parent's version, `@Override` swaps in your own, and `static` members hang off the class rather than any instance. JavaScript spells all of that almost identically — `extends`, `super`, `static` — and it behaves the way you expect often enough that you can lean hard on your instincts here.

But there's a reason we spent two sections on prototypes first. In Java, inheritance is a compiler relationship: the class hierarchy is checked and wired before your program ever runs. In JavaScript, `extends` does something you can *watch happen* — it links one prototype object onto another, extending the very chain you traced by hand in section 1. Once you see that overriding a method is just "the lookup finds the child's version first," and `super` is just "start the lookup one link higher," the whole feature stops being a set of rules to memorize and becomes an obvious consequence of a chain you already understand. This section does the mechanics, then closes with the harder question: when inheritance actually *earns* its place — because in JS, more often than in Java, it doesn't.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What does `extends` do to the prototype chain — mechanically, not just conceptually?
2. What are the two distinct jobs of `super`, and what's the one non-negotiable rule about `super()` in a subclass constructor?
3. When you override a method, *why* does the child's version win — and how does `super.method()` reach past it?
4. What does `static` put where, and what is it actually good for?
5. When does inheritance genuinely earn its place in JavaScript, and when is it a trap?

---

## `extends` links two chains

> **In Java, `class Admin extends User` is a compile-time relationship. In JavaScript, `extends` does something concrete to objects at runtime. What?**

It splices the child's prototype onto the parent's. Build the pair and look:

```js
class User {
  constructor(name) {
    this.name = name;
  }
  greet() {
    return `Hi, I'm ${this.name}`;
  }
}

class Admin extends User {
  constructor(name, level) {
    super(name); // run User's constructor first — see the rule below
    this.level = level;
  }
}

const myUser = new Admin("Ada", 3);
console.log(myUser.greet()); // "Hi, I'm Ada" — inherited from User, works untouched
console.log(myUser.name, myUser.level); // "Ada" 3
```

`Admin` never defines `greet`, yet `myUser.greet()` works — because `extends` put `User.prototype` into `myUser`'s chain. Trace it exactly as in section 1:

```js
Object.getPrototypeOf(myUser) === Admin.prototype;            // true
Object.getPrototypeOf(Admin.prototype) === User.prototype;    // true — extends did this
Object.getPrototypeOf(User.prototype) === Object.prototype;   // true
```

So the chain `extends` built is just one link taller than a plain class:

```
myUser  ──▶  Admin.prototype  ──▶  User.prototype  ──▶  Object.prototype  ──▶  null
(name,       (Admin's own         (greet)              (toString…)
 level)       methods, if any)
```

When you call `myUser.greet()`, the engine checks `myUser` (no `greet`), walks to `Admin.prototype` (no `greet`), walks to `User.prototype` (there it is), and runs it with `this` bound to `myUser`. Inheritance is not a special mechanism — it's the *same* property-lookup walk from section 1, now with a longer chain to walk. That's the whole thing. `extends` = "make the child's prototype borrow from the parent's."

---

## `super` has two jobs, and one hard rule

> **`super` shows up in two very different places — inside the constructor as `super(...)`, and inside a method as `super.something()`. Are those the same thing?**

They're related but do different jobs, so hold them apart:

**Job 1 — `super(...)` in the constructor: run the parent's constructor.** A subclass's own fields are usually built on top of the parent's, so before `Admin` sets `this.level`, `User` needs to set `this.name`. `super(name)` calls `User`'s constructor with `this` pointing at the object under construction. And here is the one rule you cannot break:

> In a subclass constructor, you **must** call `super(...)` before you touch `this` — and before the constructor returns.

Break it and the engine stops you:

```js
class Admin extends User {
  constructor(name, level) {
    this.level = level; // ReferenceError: must call super constructor
    super(name);        //   before accessing 'this' or returning
  }
}
```

The reason is honest and mechanical: in a derived class, it's `super(...)` that actually *produces* the `this` object (by running the parent's construction). Until you've called it, there is no `this` yet to assign to. Java hides this by auto-inserting a `super()` call; JavaScript makes you write it, and punishes you for using `this` too early. If a subclass has *no* constructor at all, JS supplies a default one that forwards its arguments (`super(...args)`) — so you only write a constructor when you have something extra to do.

**Job 2 — `super.method()` in a method: call the parent's version.** This is how you override *and still reuse* the behavior you're overriding, which is the next section's topic — so let's go straight there.

---

## Overriding: the child's version wins, and `super` reaches past it

> **You define `greet()` on both `User` and `Admin`. Which one runs when you call `myUser.greet()` — and how do you get the parent's from inside the child's?**

Override by simply redefining the method on the child; no keyword needed (there's no `@Override`). Because lookup walks child-first, the child's version is the one it finds:

```js
class Admin extends User {
  constructor(name, level) {
    super(name);
    this.level = level;
  }
  greet() {
    // reuse the parent's greeting, then add to it:
    return `${super.greet()} (admin, level ${this.level})`;
  }
}

const myUser = new Admin("Ada", 3);
myUser.greet(); // "Hi, I'm Ada (admin, level 3)"
```

Now name *why* it works, in the vocabulary you already have. `myUser.greet()` starts the lookup at `myUser`, walks to `Admin.prototype`, finds `greet` **there** — one link before `User.prototype` — and stops. The child's method wins not because of a special "override" rule but because **it's found first on the walk up the chain**. This is exactly the shadowing you saw in section 1, applied to methods.

And `super.greet()` is the escape hatch: it means "do the lookup for `greet`, but *start one link above where this method lives*" — i.e., begin at `User.prototype`, skipping `Admin`'s version. Crucially, `super.greet()` still runs with `this` bound to `myUser`, so `this.name` inside `User`'s `greet` is still Ada. You get the parent's *code* with the child's *data* — which is the entire point of calling `super` in an override. (This is called dynamic dispatch, and it matches Java's behavior; the difference is only that in JS you can see it's the chain doing the work.)

---

## `static` — things on the class, not the instances

> **Sometimes a piece of data or a helper belongs to the concept `User`, not to any one user. In Java that's `static`. What does `static` do in JavaScript?**

The same job, and mechanically it's the mirror image of everything above. A normal method goes on `User.prototype` (so instances borrow it). A **`static`** member goes on the **class object `User` itself** (so *the class*, not instances, carries it):

```js
class User {
  static domain = "example.com";       // static field — lives on User
  static count = 0;

  constructor(name) {
    this.name = name;
    User.count++;                      // reach the static via the class name
  }

  // static method: a factory that builds a User a particular way
  static fromEmail(email) {
    const name = email.split("@")[0];
    return new User(name);
  }
}

User.domain;                           // "example.com" — read off the class
const myUser = User.fromEmail("ada@example.com"); // a real User instance
myUser.name;                           // "ada"
myUser.domain;                         // undefined — NOT on instances
User.count;                            // however many you've built
```

Read the last two lines twice: `User.domain` works, `myUser.domain` is `undefined`. Statics live on the class and instances **don't** inherit them the way they inherit prototype methods — they're a genuinely separate home. What are they *for*?

- **Named constructors / factory methods** — `User.fromEmail(...)`, `Array.from(...)`, `Object.keys(...)`. When there's more than one sensible way to build a thing, a well-named `static` factory beats overloading a constructor you can't overload anyway. (Java's static factory methods, same idea.)
- **Constants and shared config** tied to the concept — `static domain`, `static MAX_RETRIES = 3`.
- **Pure utilities** that operate on the type but need no instance — think `Math.max`; `Math` is essentially a bag of statics.

Two footnotes worth having. Inside a `static` method, `this` is **the class itself** (`User`), not an instance — occasionally useful, occasionally a surprise. And statics *are* inherited down the `extends` line, but through a second, parallel chain (the class objects link to each other, so `Admin.fromEmail(...)` works and builds via `Admin`). You rarely need to think about that; just know `Admin.domain` finds `User`'s if `Admin` doesn't define its own.

---

## When inheritance earns its place

> **You can build tall `extends` towers in JavaScript just like in Java. Should you?**

Usually not as tall as your Java training suggests — and this is worth a clear-eyed paragraph, because it's the judgment the syntax can't teach you. Inheritance genuinely earns its keep in a few honest situations: a **real is-a relationship** with meaningfully shared behavior and a stable, shallow hierarchy (`Admin` truly *is* a `User` with more); and, most commonly in practice, **a framework or the platform hands you a base class to extend** — `class AppError extends Error` (you'll build exactly this in [chapter 8](../../part1_the_language/08_async_and_errors/index.md)), a custom DOM element that `extends HTMLElement`, React's old `extends Component`. In those cases the parent is a well-designed, stable contract and extending it is the intended door in. Use it without guilt.

The trap is reaching for inheritance as your *default* tool for sharing code, the way Java culture often does. Deep hierarchies (`A → B → C → D`, each overriding bits of the last) get rigid fast: a change near the root ripples unpredictably to the leaves, and "where does this method actually run?" turns into a chain-walking scavenger hunt. JavaScript's culture — and modern front-end especially — leans the other way, toward **composition**: build behavior by combining small, independent pieces rather than by subclassing. That's a big enough idea, with a direct React payoff, that it gets its own honest treatment in the [next section](./04_encapsulation_and_when_to_use.md), alongside the wider question of when to use a class *at all*. For now, carry a simple heuristic: **inherit when there's a real is-a and the hierarchy stays shallow, or when a framework asks you to — and be suspicious of your instinct to inherit for any other reason.**

---

## The mental model to keep

> **`extends` splices the child's prototype onto the parent's, making the property-lookup walk from section 1 one link taller — so inherited methods, overriding, and dynamic dispatch are all just "the walk finds the nearest version first." `super` has two jobs: `super(...)` runs the parent constructor (and you must call it before touching `this`), and `super.method()` restarts the lookup one link up so an override can reuse what it overrides, still with the child's `this`. `static` puts fields and methods on the class object itself — the home for factories, constants, and utilities — where instances don't inherit them. Reach for inheritance only for a real, shallow is-a or when a framework hands you a base class; default to composition otherwise.**

Inheritance in JS is Java's shape over section 1's engine. You now have the whole set: linking (`extends`), reaching up (`super`), replacing (override), and class-level members (`static`) — every one of them a move on the chain you can already trace.

---

## Exercises — show me

Do these in a scratch file (`node inherit.js`) or a console. Show me the code, the output, and a one-line trace of the chain where asked.

1. **(Q1)** Build `class Animal` with a `speak()` method, and `class Dog extends Animal`. Create `const myUser = new Dog(...)` (keep the name), call the inherited `speak()`, and then *prove the chain `extends` built* with three `Object.getPrototypeOf(...)` checks ending at `Object.prototype`. Say in one sentence what `extends` did to the chain.
2. **(Q2)** Give `Dog` a constructor that adds a `breed` field. First write it with `this.breed = ...` placed *before* `super(...)` and show me the exact error; then fix the order and explain, in one sentence, why `super()` has to come first in a derived constructor.
3. **(Q3)** Override `speak()` on `Dog` so it calls `super.speak()` and appends something, using an instance field in the appended part. Show the output, then explain *why* the child's `speak` wins the lookup and how `super.speak()` reaches the parent's — and confirm that `this` inside the parent's method is still the `Dog` instance (print a field to prove it).
4. **(Q4)** Add a `static` field and a `static` factory method to `Animal` (e.g. `static fromName(name)` returning a new instance). Show me that the factory works, that reading the static field off the *class* works, and that reading it off an *instance* gives `undefined`. In one sentence, say what `this` refers to inside your static method (prove it with a `console.log`).
5. **(Q5)** In two or three sentences of your own: name one situation where you'd genuinely use `extends` in a real project, and one where you'd be tempted to but a flatter design would be better. (You'll defend the flatter design properly after the next section — this is your first draft of the judgment.)
