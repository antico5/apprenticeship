# Chapter 7 — Classes & Prototypes

Part of [Part 1 — The Language](../index.md) (Layer 4).

This is the one chapter in the language unit where your background does most of the lifting *and* sets a trap. You already know classes — really know them, from TUTI and Java: a class is a blueprint, `new` stamps out instances, subclasses `extend` superclasses, `static` belongs to the class. JavaScript has a `class` keyword too, it looks almost identical, and nearly everything you know transfers. So we could just show you the syntax, name the three or four differences, and move on.

We're not going to, and the reason is the whole point of this plan. Under JavaScript's `class` keyword there is **no class** — not the way Java means it. There is a stranger, older, and honestly simpler machine: objects that link to other objects and borrow behavior from them. `class` is a comfortable steering wheel bolted on top of that machine in 2015 to make Java people feel at home. Most days you'll drive with the wheel and never think about the engine. But the engine leaks — into your debugger (`__proto__` everywhere), into your bugs (a method that "lost its `this`"), into interview questions, into the difference between `myObj.foo = 1` and inheriting `foo`. Learn the engine first and the wheel becomes obvious; learn only the wheel and you'll be superstitious about the engine forever.

So we do this pain-first, like everything else in the tower. [Section 1](./sections/01_the_prototype_chain.md) builds objects that delegate to other objects **by hand**, no `class` in sight, until the wiring feels tedious — and then [section 2](./sections/02_es6_classes.md) hands you `class` as the relief it was designed to be, and you'll be able to see exactly which knot each piece of syntax is tying. [Section 3](./sections/03_inheritance_and_static.md) does inheritance and `static` the same way. [Section 4](./sections/04_encapsulation_and_when_to_use.md) closes with real privacy (`#fields`), `instanceof`, and the most important judgment call the chapter can teach a Java native: **when a class is the right tool in JavaScript, and when a plain object, a function, or a module is the better call** — because unlike Java, JS does not make you put everything in a class, and the best modern code often doesn't.

Everything here is pure, runtime-agnostic language — run it in Node with `node scratch.js`, or paste it into a console. No DOM, no framework. React's old class components and its move *away* from them will make a lot more sense after this, but that's [Layer 5](../../index.md); here we're just learning the material.

## Sections

1. [The prototype chain](./sections/01_the_prototype_chain.md) — the real model under `class`: objects delegate to other objects. `[[Prototype]]`/`__proto__` vs a function's `.prototype`, how property lookup walks the chain, `Object.create`, and why this still matters when you'll mostly write `class`.
2. [ES6 classes](./sections/02_es6_classes.md) — `class` syntax: fields, `constructor`, methods, `new`, instances — and how every piece of it maps straight onto the prototype chain from section 1. Your Java instincts, reframed, including the `this` trap Java never taught you.
3. [Inheritance & static](./sections/03_inheritance_and_static.md) — `extends` and `super`, overriding methods, `static` members and factory methods, and an honest first pass at when inheritance actually helps.
4. [Encapsulation & when to use a class](./sections/04_encapsulation_and_when_to_use.md) — getters/setters, hard-private `#fields`, `instanceof`, and the judgment call: class vs plain object vs closure vs module, and why modern JS and React lean toward composition over deep inheritance.

## What's deliberately *not* here

- **The full theory of `this` and closures** — that's [chapter 4](../04_functions_and_closures/index.md), which this chapter leans on. We revisit `this` only where classes make it bite.
- **Errors as classes** (`class AppError extends Error`) — the mechanics live here, but the *why* and the `try`/`catch` around them are [chapter 8](../08_async_and_errors/index.md).
- **Frameworks** — React components (class or function) are [Layer 5](../../index.md). This chapter is the language groundwork they stand on.
