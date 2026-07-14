# The prototype chain — how objects borrow from other objects

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 7: Classes & prototypes · reading time ~20–35 min · run every example.*

In Java, the world is split cleanly in two. On one side there are **classes** — blueprints, written once, that exist whether or not you ever make an object. On the other side there are **instances** — the actual objects, stamped out of a class by `new`, each carrying the fields the blueprint declared and answering to the methods the blueprint defined. A class and an instance are different *kinds* of thing. You can't call an instance method on a class or store a value in a blueprint. That two-world split is so deep in Java that it's hard to imagine a language without it.

JavaScript is a language without it. There is only one kind of thing here — the **object** — and the trick that makes objects reusable is not a blueprint at all. It's a link: any object can point at *another* object and quietly borrow everything that other object has. That link, and the chain of links it forms, is the machine underneath every `class` you'll ever write in JS. This section builds it with your bare hands so that when the `class` keyword shows up next section, you'll see straight through it.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. In Java, a class is a blueprint and instances are stamped from it. In JavaScript, what does an object hold *instead* of a blueprint — and what does "delegation" mean?
2. When you read `myUser.greet` and `myUser` has no `greet` of its own, what exactly does the engine do to resolve it?
3. What is the difference between an object's `[[Prototype]]` link (its `__proto__`) and a *function's* `.prototype` property — and how does `new` connect the two?
4. How do you deliberately make one object delegate to another, and how do you tell an object's *own* properties apart from the ones it's borrowing?
5. You'll mostly write `class`, not raw prototypes. So why does the chain still matter in real work?

---

## One kind of thing, and a link

> **Java gives objects behavior by stamping them from a class. JavaScript has no blueprint step. So where does a JS object's behavior come from?**

From another object. Watch:

```js
const animal = {
  describe() {
    return `a ${this.kind} that says ${this.sound}`;
  },
};

const dog = Object.create(animal);
dog.kind = "dog";
dog.sound = "woof";

console.log(dog.describe()); // "a dog that says woof"
```

Look at `dog` carefully. It has exactly two properties of its own: `kind` and `sound`. It has no `describe`. And yet `dog.describe()` runs — and prints *dog*'s values. That's the whole idea in four lines: `Object.create(animal)` made `dog` an object whose secret back-reference points at `animal`. When you asked for `dog.describe`, the engine didn't find it on `dog`, followed the link to `animal`, found it there, and ran it — but ran it *with `this` bound to `dog`*, because `this` is set by how a method is called (`dog.describe()`), not by where it was defined. (That last part is chapter 4's `this` rule doing exactly what it promised.)

This is **delegation**. `dog` doesn't *copy* `describe` the way a Java instance copies its class's method table — there's no copy anywhere. `dog` *delegates* the lookup to `animal` live, at call time. Change `animal.describe` right now and every object delegating to it answers differently on the very next call. Nothing was stamped; everything is borrowed on demand.

That reframes the Java split completely. There is no separate blueprint world. `animal` is an ordinary object you could also use directly (`animal.kind = "thing"; animal.describe()`). It just *happens* to be serving as the thing other objects borrow from. In JavaScript, the "blueprint" is itself an object.

---

## The chain, and how a read walks it

> **`dog` borrows `describe` from `animal`. But `dog.toString()` also works, and you never wrote `toString` anywhere. Where is *that* coming from?**

From the next link up. That hidden back-reference has a name — every object has an internal slot the spec writes as **`[[Prototype]]`**, a pointer to one other object (or to `null`). `dog`'s `[[Prototype]]` is `animal`. And `animal`, being a plain `{}` object, has a `[[Prototype]]` too: the built-in `Object.prototype`, the object every plain object ultimately borrows from. `Object.prototype` is where `toString`, `hasOwnProperty`, and friends actually live. Its own `[[Prototype]]` is `null` — the end of the road.

So the links form a **chain**:

```
dog  ──▶  animal  ──▶  Object.prototype  ──▶  null
(kind,    (describe)    (toString,             (top of
 sound)                  hasOwnProperty…)        the chain)
```

Now the exact rule for reading a property — memorize this, it explains a hundred future mysteries:

> When you read `obj.x`, the engine checks `obj` for an own `x`. If it's there, done. If not, it follows `[[Prototype]]` to the next object and checks there. It keeps walking up the chain until it either finds `x` or reaches `null`, at which point the value is `undefined`.

That single walk explains `dog.describe` (found two links up, on `animal`), `dog.toString` (found three links up, on `Object.prototype`), and `dog.nonsense` (walked the whole chain, hit `null`, so: `undefined` — not an error). You can watch the walk yourself:

```js
Object.getPrototypeOf(dog) === animal;            // true  — first link
Object.getPrototypeOf(animal) === Object.prototype; // true  — second link
Object.getPrototypeOf(Object.prototype);          // null  — the end
```

`Object.getPrototypeOf(x)` is the proper, blessed way to read that hidden link. In your debugger and in old code you'll also see it spelled **`__proto__`** (`dog.__proto__ === animal`) — a legacy accessor for the same slot. It's fine to *read* in the console to see what's going on; prefer `Object.getPrototypeOf` in real code. Just don't confuse `__proto__` with a *function's* `.prototype`, which is a different thing entirely — we untangle that in a moment.

One beautiful consequence: this is why `[1,2,3].map(...)` works. An array's chain is `yourArray ──▶ Array.prototype ──▶ Object.prototype ──▶ null`, and `map`, `filter`, `reduce` — the whole chapter-6 toolkit — live on `Array.prototype`. You were walking prototype chains before you knew the words.

---

## Reads walk up; writes land here

> **If `dog` borrows `describe` from `animal`, what happens when you *assign* `dog.describe = ...`? Does it change `animal` for everyone?**

No — and the asymmetry is the point. **Reads walk up the chain; a plain assignment always lands on the object you assigned to.** `dog.describe = function () { return "just a dog"; }` creates an *own* `describe` on `dog`. It doesn't touch `animal`. From now on, `dog.describe` finds the own copy first and never walks up — the inherited one is still there, just **shadowed**:

```js
dog.describe = () => "just a dog";
dog.describe();    // "just a dog"       — own property wins
animal.describe.call(dog); // "a dog that says woof" — the borrowed one is untouched
```

This is why you can give one object a custom value without disturbing the thing it borrows from, and it's the same reason a Java instance field shadows nothing surprising — except here the "class" is a live object, so the rule has to be spelled out. Reads look up; writes stay put.

Which means you often need to ask: is this property `dog`'s own, or is it borrowed? Two tools:

```js
dog.hasOwnProperty("sound");    // true  — dog set it directly
dog.hasOwnProperty("describe"); // false — it lives up the chain (before we shadowed it)
Object.keys(dog);               // ["kind", "sound"] — OWN, enumerable keys only
"describe" in dog;              // true  — `in` checks the WHOLE chain, own + inherited
```

`Object.keys` and `hasOwnProperty` see only what the object owns; `in` sees everything the object can reach. The gap between those two answers *is* the prototype chain, made visible.

---

## `[[Prototype]]` vs `.prototype`, and what `new` really does

> **You keep seeing `.prototype` on functions — `Array.prototype`, `Object.prototype`. Is that the same link `dog` has to `animal`?**

No, and this is the single most confused pair of words in the language, so here it is slowly. There are two different things wearing similar names:

- **`[[Prototype]]`** (read it with `Object.getPrototypeOf`, or see it as `__proto__`) is the link *every object* has to the one object it borrows from. `dog` has one. `animal` has one. Numbers, arrays, functions — everything.
- **`.prototype`** is an ordinary property that lives *only on functions*. It is **not** that function's own borrowing link. It's a spare object hanging off the function, waiting to be used as the `[[Prototype]]` for objects the function creates with `new`.

`new` is the machine that connects them. When you write `new Animal(...)`, four things happen, and only the middle one is new to you:

```js
function Animal(kind, sound) {
  // 3. `this` is the fresh object; you fill in its own fields
  this.kind = kind;
  this.sound = sound;
}
// a shared method, put where instances will find it:
Animal.prototype.describe = function () {
  return `a ${this.kind} that says ${this.sound}`;
};

const cat = new Animal("cat", "meow");
```

Step by step, `new Animal("cat", "meow")`:

1. creates a fresh empty object;
2. sets that object's **`[[Prototype]]`** to **`Animal.prototype`** — this is the join; the function's `.prototype` becomes the instance's borrowing link;
3. runs `Animal` with `this` bound to the fresh object (so `this.kind = kind` sets own fields);
4. returns the object.

And now you can see the chain `new` built, which is *exactly the shape* of the hand-made one from earlier:

```js
cat.describe();                                   // "a cat that says meow"
Object.getPrototypeOf(cat) === Animal.prototype;  // true — cat borrows from Animal.prototype
cat.hasOwnProperty("kind");                        // true  — own field
cat.hasOwnProperty("describe");                    // false — borrowed from Animal.prototype
```

`kind` and `sound` are the instance's own; `describe` lives once on `Animal.prototype` and every cat borrows it — one function in memory, shared by a thousand instances. That memory win is *why* methods go on `.prototype` instead of being copied into each object.

Hold this thought, because it is the entire trick of the next section: **`class` is a nicer way to write exactly this.** The class body's methods become properties on `.prototype`; the `constructor` becomes the function that sets own fields; `new` behaves identically. Nothing below the syntax changes. If you understand `cat` above, you understand every JS class ever written.

(A footnote on the raw `function` form: it's the *old* way — you'll meet it in pre-2015 code and library internals. You won't write it by choice. It's here only to expose the wiring `class` will hide.)

---

## Why bother, if you'll just write `class`?

> **Fair question. If `class` handles all of this, why spend a section on the plumbing?**

Because the plumbing leaks into daily work in ways that are baffling if you've never seen it, and obvious once you have:

- **The debugger.** Open any object in DevTools or a Node inspector and there's a `[[Prototype]]` (or `__proto__`) node you can expand. That's not junk — it's *where half the object's methods actually are*. Now you know why your object "has" methods that aren't listed among its own keys.
- **"`x.foo is not a function`."** Nine times in ten, the method exists — but on a link that isn't in this object's chain, or the object you're holding isn't what you think. Knowing lookup walks a chain turns this from voodoo into a two-line check: `Object.getPrototypeOf(x)`, and is the method where you think it is?
- **Clean dictionaries.** `Object.create(null)` makes an object with **no** `[[Prototype]]` at all — no inherited `toString`, no `hasOwnProperty`, nothing. It's the safe way to use an object as a pure key/value bag when keys are untrusted (no accidental collision with `"constructor"` or `"toString"`). It only makes sense once you know what you're opting *out* of. (For real key/value work, chapter 6's `Map` is usually the better call — but you'll see `Object.create(null)` in the wild.)
- **`instanceof`, `super`, monkey-patching, shared state bugs.** Every one of these — coming in the next sections — is just "walk the chain" or "share one object." `instanceof myUser` literally asks *"is this constructor's `.prototype` somewhere in the object's chain?"* You already know how to answer that.

So: you'll write `class`. But you'll read stack traces, debugger trees, and other people's clever code — and all of that is prototypes with the lid off. Learn the machine once; drive with the wheel forever.

---

## The mental model to keep

> **A JavaScript object is not stamped from a blueprint — it holds a single live link (`[[Prototype]]`) to one other object and borrows from it. Reading a property walks that chain of links, object to object, until it finds the property or hits `null`; assigning a property always lands on the object itself, shadowing anything above. A function's `.prototype` is just the object that `new` will hand to the instances it builds as their link. `class`, next section, is a clean way to set all of this up — but underneath, it is still only objects delegating to objects.**

Java's two worlds — blueprint and instance — collapse into JavaScript's one world of linked objects. Once that clicks, `class` stops being a translation of Java and becomes what it is: convenient syntax over a chain you can already trace by hand.

---

## Exercises — show me

Do these in a scratch file (`node chain.js`) or a console, and show me the output plus your reasoning. If you can narrate the chain, this rung is yours.

1. **(Q1, Q2)** Recreate `animal` and `dog` from the top of this section using `Object.create`. Then, *without adding a `describe` to `dog`*, make `dog.describe()` return something different — by changing `animal`. Show it, and explain in one sentence why touching `animal` changed `dog`'s behavior.
2. **(Q2)** Build a three-link chain of your own: `base ──▶ mid ──▶ leaf`, where `base` has a method `hello()`, `mid` adds a property, and `leaf = Object.create(mid)`. Call `leaf.hello()`, then walk the chain out loud with three `Object.getPrototypeOf(...)` checks ending at `Object.prototype`. Show me each `=== ` result.
3. **(Q4)** Take your `leaf` object and demonstrate the read/write asymmetry: read an inherited property (walks up), then *assign* that same property name on `leaf` and read it again (now shadowed and own). Prove the base object was untouched. Then show me `leaf.hasOwnProperty(name)`, `Object.keys(leaf)`, and `name in leaf` and explain why the three answers differ.
4. **(Q3)** Write a plain `function User(name)` that sets `this.name`, put a `greet` method on `User.prototype`, and make `myUser = new User("Ada")`. Then prove the four facts of `new`: `myUser.greet()` works, `Object.getPrototypeOf(myUser) === User.prototype`, `myUser.hasOwnProperty("name")` is `true`, and `myUser.hasOwnProperty("greet")` is `false`. Say in one sentence which of the two words `prototype`/`__proto__` names the link and which names the function's spare object.
5. **(Q5)** Make an object with `Object.create(null)` and one with `{}`. Call `.toString()` on each and show me what happens to the first. In one sentence, say when you'd deliberately want the version that throws — and why you now understand the `[[Prototype]]` line you see when you expand an object in the debugger.
