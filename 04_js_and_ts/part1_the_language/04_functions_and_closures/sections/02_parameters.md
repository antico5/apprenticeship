# Parameters & arguments — the flexible, unchecked inputs

*Part of Layer 4 — JavaScript & TypeScript · Part 1: The Language · Chapter 4: Functions & closures · reading time ~25–35 min · run every example.*

Here's a fact that will feel illegal after Java: you can define a function that takes two parameters, call it with **zero** arguments, and JavaScript won't say a word. No compile error, no runtime error — it just runs, with the missing inputs set to `undefined`. Call it with five arguments instead and the three extras are silently accepted and ignored. JS does not check *arity* (how many arguments a function expects) at all. That looseness is the source of some real bugs — but the language gives you a precise, modern toolkit to handle it deliberately: defaults to fill gaps, rest to sweep up overflow, and destructuring to name exactly the fields you want straight out of an object. That last one is the single most common parameter pattern in modern code — you will write it in *every* React component you ever build — so this section spends the most time there.

---

## Questions you'll be able to answer

Read with these in mind. By the end, you should be able to answer each one *in your own words* — and in the last section, you'll prove it.

1. What's the difference between a *parameter* and an *argument*, precisely?
2. What happens when you call a function with too few, or too many, arguments?
3. How do default parameters work — and exactly when does the default kick in?
4. What do rest parameters (`...args`) collect, and how do they differ from the old `arguments` object?
5. How do you destructure an object or array right in the parameter list, and why is that pattern everywhere in modern JS?

---

## Parameter vs argument: worth getting the words right

> **People use these two words interchangeably. They're not the same thing — does the distinction matter?**

It matters enough that using the wrong word in a code review will read as fuzzy thinking, and the distinction makes the rest of this section precise:

- A **parameter** is the name in the *definition* — the placeholder. In `function greet(name)`, `name` is a parameter.
- An **argument** is the actual value you pass at the *call site*. In `greet("Ada")`, `"Ada"` is the argument.

Parameters are the named slots the function declares it wants; arguments are what you actually pour into those slots when you call it. One is the promise, the other is the delivery. Keep them straight and the next question — "what if the delivery doesn't match the promise?" — has a clean answer.

---

## JS does not check how many arguments you pass

> **Two parameters, called with none. Why doesn't this throw?**

```js
function makeRange(start, end) {
  return `${start}..${end}`;
}

makeRange();        // "undefined..undefined"  ← no error
makeRange(1);       // "1..undefined"
makeRange(1, 10);   // "1..10"
makeRange(1, 10, 99); // "1..10"  ← the extra 99 is silently ignored
```

In Java, three of those four calls wouldn't compile — the number and types of arguments must match a method signature. JavaScript has no such contract. **Too few arguments:** the unfilled parameters are simply `undefined`. **Too many arguments:** the extras are accepted and ignored (though still reachable — see rest parameters and `arguments` below). This is a direct consequence of JS being dynamically typed: there's no signature to check against.

This is genuinely a double-edged tool. The upside is flexibility — optional trailing arguments cost nothing. The downside is that a *mistake* (forgetting an argument, passing them in the wrong order) doesn't announce itself; it flows downstream as an `undefined` and blows up somewhere less obvious. Two things defend you: TypeScript later restores the compile-time arity check you're missing (that's a large part of why the studio uses it — Part 3), and, right now, **default parameters** let you state your intent about the gaps.

---

## Default parameters: filling the gaps on purpose

> **If a missing argument becomes `undefined`, can I choose a better fallback than `undefined`?**

Yes — give the parameter a default with `=`:

```js
function greet(name = "friend") {
  return `Hi, ${name}`;
}

greet("Ada"); // "Hi, Ada"
greet();      // "Hi, friend"  ← default used
```

The rule for *when* the default kicks in is precise and worth memorizing, because it's a common gotcha: **the default applies only when the argument is `undefined`** — either omitted entirely, or passed explicitly as `undefined`. It does **not** apply for other "empty-looking" values. `null`, `0`, `""`, and `false` are all real arguments and override the default:

```js
greet(null); // "Hi, null"  ← null is a value; the default does NOT fire
greet("");   // "Hi, "      ← empty string is a value too
```

That surprises people who expect the default to cover "anything falsy." It doesn't — only `undefined` triggers it. Defaults can also be any expression, and can reference parameters defined earlier in the list:

```js
function makeBox(width, height = width) {
  return `${width} x ${height}`;
}
makeBox(5);    // "5 x 5"  ← height defaulted to width
makeBox(5, 8); // "5 x 8"
```

---

## Rest parameters: sweeping up the overflow

> **What if I *want* an unknown number of arguments — a sum of however many numbers you give me?**

Prefix the last parameter with `...` and it becomes a **rest parameter** — it collects every remaining argument into a **real array**:

```js
function sum(...nums) {
  let total = 0;
  for (const n of nums) total += n;
  return total;
}

sum(1, 2, 3);       // 6
sum(1, 2, 3, 4, 5); // 15
sum();              // 0  ← nums is an empty array []
```

Two rules: the rest parameter must be **last** (nothing can come after the thing that means "everything else"), and there can be only one. You can combine it with normal parameters — the named ones fill first, rest gets the remainder:

```js
function tag(label, ...values) {
  return `${label}: ${values.join(", ")}`;
}
tag("scores", 90, 85, 100); // "scores: 90, 85, 100"  ← label="scores", values=[90,85,100]
```

Because `nums` and `values` are genuine arrays, every array method from chapter 6 works on them directly — `.map`, `.filter`, `.reduce`, `.join`. That is exactly what the thing rest replaced could *not* do.

---

## The `arguments` object: the legacy version, and why arrows lack it

> **Before `...rest` existed, how did people write a variadic function? And why does anyone still need to know?**

Every **regular** (non-arrow) function has, automatically, a built-in local variable called `arguments` holding all the arguments it was called with:

```js
function sumOld() {
  let total = 0;
  for (let i = 0; i < arguments.length; i++) total += arguments[i];
  return total;
}
sumOld(1, 2, 3); // 6  ← works, but no parameters were declared
```

You'll meet this in older code, so recognize it — but you should reach for rest parameters instead, for two concrete reasons. First, `arguments` is **array-*like*** but not a real array: it has indices and a `.length`, but **no** `.map`, `.filter`, or `.reduce`, so you're stuck with index loops. Rest gives you a true array. Second, `arguments` is a blunt instrument — it holds *all* arguments with no way to name some and collect the rest, which rest does cleanly (`function tag(label, ...values)`).

And here is the fact section 1 flagged and section 5 will pay off: **arrow functions do not have their own `arguments`** (just as they don't have their own `this`). Reference `arguments` inside an arrow and you don't get that call's arguments — you get whatever `arguments` means in the surrounding scope, which is almost never what you want. So inside an arrow, the *only* way to gather variadic inputs is `...rest`. That's not a limitation to work around; it's another nudge toward rest being the right modern default.

---

## Destructured parameters: the pattern you'll write daily

> **My function needs five fields from a config object. Do I really have to pass five separate arguments in the exact right order — or accept one object and pull them apart line by line?**

Neither. You can **destructure** the object *in the parameter list itself*, naming exactly the fields you want as you receive them. This is the most important pattern in this section because modern JS APIs — and React especially — pass a single "options" or "props" object rather than a long positional argument list.

Compare the painful positional version with the destructured one:

```js
// Positional: the caller must remember the exact order, forever.
function drawUser(name, age, city, isAdmin) { /* ... */ }
drawUser("Ada", 36, "London", true); // which slot was city again?

// Destructured parameter: the caller passes ONE object; you name the fields you need.
function drawUser({ name, age, city }) {
  return `${name}, ${age}, from ${city}`;
}
drawUser({ name: "Ada", age: 36, city: "London", isAdmin: true });
// "Ada, 36, from London"  ← order-independent; isAdmin simply ignored
```

The `{ name, age, city }` in the parameter position means "the argument is an object; pull its `name`, `age`, and `city` properties into local variables of the same name." The wins are immediate: the call is **self-documenting** (each value is labeled at the call site), it's **order-independent** (swap the object's keys around, nothing breaks), and you take only the fields you care about. This is why you'll see it constantly — and when you reach React (Layer 5), *every* component receives its data as one `props` object and destructures it in exactly this way: `function UserCard({ name, avatarUrl }) { … }`. You're learning that pattern now, plain, so it's not magic later.

You can layer defaults onto destructured fields, and give the whole parameter a default so calling with *no* argument doesn't crash:

```js
function drawUser({ name = "friend", age = 0 } = {}) {
  return `${name} (${age})`;
}
drawUser({ name: "Ada" }); // "Ada (0)"    ← age defaulted
drawUser();                // "friend (0)" ← the `= {}` saved you from a crash
```

That trailing `= {}` matters: without it, calling `drawUser()` would try to read `.name` off `undefined` and throw. With it, a missing argument becomes an empty object, and the inner field defaults take over. You'll write this defensive shape often.

Array destructuring works in parameters too, by position rather than by name — handy for functions that receive pairs or coordinates:

```js
function distanceFromOrigin([x, y]) {
  return Math.sqrt(x * x + y * y);
}
distanceFromOrigin([3, 4]); // 5
```

Object destructuring (by name) is the one you'll reach for ninety percent of the time; array destructuring (by position) shows up for tuples and coordinate-like data.

---

## The mental model to keep

> **Parameters are the named slots a function declares; arguments are the values you actually pass.** JS never checks that the counts match — too few leaves parameters `undefined`, too many silently ignores the extras — so you shape the inputs deliberately: `= default` fills a gap (but *only* when the argument is `undefined`, never for `null`/`0`/`""`), `...rest` sweeps trailing arguments into a real array (must be last), and `{ }`/`[ ]` in the parameter list destructures an object (by name) or array (by position) into locals right as they arrive. The old `arguments` object is rest's array-*like* ancestor — and arrows don't have it, just as they don't have their own `this`, which is why rest is the modern default.

---

## Exercises — show me

Run each in Node and predict the output before you look.

1. **(Q1)** Write `function greet(name)` and call it once as `greet("Ada")` and once as `greet()`. Show me both outputs. Then tell me, using the right words, which of `name` and `"Ada"` is the parameter and which is the argument.
2. **(Q2, Q3)** Add a default: `greet(name = "friend")`. Call it four ways — `greet("Ada")`, `greet()`, `greet(null)`, `greet("")` — and show me all four results. One sentence: why did the default fire for exactly one of the last three?
3. **(Q4)** Write `max(...nums)` that returns the largest of however many numbers it's given, using an array method on `nums` (not a hand-written loop). Prove it works for `max(3, 9, 2)` and for `max(3, 9, 2, 15, 1)`. Then explain why you *couldn't* have called that same array method on the `arguments` object.
4. **(Q5)** Write `function describe({ name, role = "member" })` that returns `"<name> — <role>"`. Call it with `{ name: "Ada", role: "admin" }` and with `{ name: "Ada" }`. Show both outputs, then add a trailing `= {}` to the parameter and demonstrate that `describe()` now returns a string instead of throwing.
5. **(Q5)** Write `swap([a, b])` that returns `[b, a]` using array destructuring in the parameter. Show me `swap([1, 2])` gives `[2, 1]`, and say in one sentence when you'd choose array destructuring over object destructuring.
